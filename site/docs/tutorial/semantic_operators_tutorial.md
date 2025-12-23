# Semantic Operators Tutorial

This tutorial introduces **semantic operators**—Substrait relations that use Large Language Models (LLMs) to process unstructured data. We'll build a complete data integration pipeline that demonstrates the three core semantic relations.

!!! note
    Semantic operators extend traditional relational operations with AI capabilities.
    They are parameterized by **natural language expressions** instead of SQL predicates.

## Problem Setup

A retail company wants to analyze customer feedback and correlate it with their product catalog. The data involves:

**Unstructured data**: Customer feedback (text)
```
| id | text                                          | source  |
|----|-----------------------------------------------|---------|
| 1  | "The XPhone battery dies after 2 hours"       | support |
| 2  | "Love the camera on my new XPhone Pro"        | review  |
| 3  | "Laptop screen flickered then went black"     | support |
```

**Structured data**: Product catalog
```
| product_id | name       | category |
|------------|------------|----------|
| P1         | XPhone     | Phones   |
| P2         | XPhone Pro | Phones   |
| P3         | ProBook    | Laptops  |
```

**Goal**: Filter to complaints, match them to products, and summarize issues by category.

The pipeline looks like:

```
Feedback → SemanticFilter → SemanticJoin → SemanticAgg → Insights
              (complaints)    (+ products)   (by category)
```

## Natural Language Expressions (Langex)

Semantic operators use **langex**—natural language strings with column references in curly braces:

```
"{text} expresses a complaint or negative experience"
"{text} is discussing the product {name}"
"Summarize the issues in {text}"
```

In Substrait, a langex is represented as:

```json
{
  "expression": "{text} expresses a complaint",
  "referencedColumns": ["text"]
}
```

## Step 1: SemanticFilterRel

First, we filter to only negative feedback using `SemanticFilterRel`:

```json
{
  "semanticFilter": {
    "input": {
      "read": {
        "baseSchema": {
          "names": ["id", "text", "source"],
          "struct": {
            "types": [
              {"i64": {"nullability": "NULLABILITY_REQUIRED"}},
              {"string": {"nullability": "NULLABILITY_REQUIRED"}},
              {"string": {"nullability": "NULLABILITY_NULLABLE"}}
            ]
          }
        },
        "namedTable": {"names": ["feedback"]}
      }
    },
    "predicate": {
      "expression": "{text} expresses a complaint, negative experience, or dissatisfaction",
      "referencedColumns": ["text"]
    },
    "config": {
      "lmConfig": {
        "modelId": "gpt-4o-mini",
        "temperature": 0.0
      }
    },
    "defaultValue": false
  }
}
```

**Key fields:**

| Field | Description |
|-------|-------------|
| `predicate` | Natural language condition (must evaluate to true/false) |
| `config.lmConfig` | Language model configuration |
| `defaultValue` | Fallback when LLM output cannot be parsed |

**Output** (rows where predicate is true):
```
| id | text                                      | source  |
|----|-------------------------------------------|---------|
| 1  | "The XPhone battery dies after 2 hours"   | support |
| 3  | "Laptop screen flickered then went black" | support |
```

## Step 2: SemanticJoinRel

Next, we join filtered feedback with products using `SemanticJoinRel`:

```json
{
  "semanticJoin": {
    "left": {
      "semanticFilter": { "...": "previous step" }
    },
    "right": {
      "read": {
        "baseSchema": {
          "names": ["product_id", "name", "category"],
          "struct": {
            "types": [
              {"string": {"nullability": "NULLABILITY_REQUIRED"}},
              {"string": {"nullability": "NULLABILITY_REQUIRED"}},
              {"string": {"nullability": "NULLABILITY_REQUIRED"}}
            ]
          }
        },
        "namedTable": {"names": ["products"]}
      }
    },
    "predicate": {
      "expression": "{text} is discussing or complaining about the product {name}",
      "referencedColumns": ["text", "name"]
    },
    "leftColumn": "text",
    "rightColumn": "name",
    "type": "SEMANTIC_JOIN_TYPE_INNER",
    "config": {
      "lmConfig": {"modelId": "gpt-4o-mini"}
    }
  }
}
```

**Key differences from standard JoinRel:**

| Standard JoinRel | SemanticJoinRel |
|------------------|-----------------|
| `expression`: equality/comparison | `predicate`: natural language |
| Exact matching | Semantic understanding |
| `orders.id = products.id` | `"{feedback} is about {product}"` |

**Output** (semantic matches):
```
| id | text                                      | source  | product_id | name    | category |
|----|-------------------------------------------|---------|------------|---------|----------|
| 1  | "The XPhone battery dies after 2 hours"   | support | P1         | XPhone  | Phones   |
| 3  | "Laptop screen flickered then went black" | support | P3         | ProBook | Laptops  |
```

Note: The LLM understood that "Laptop" refers to "ProBook" even without exact string matching.

## Step 3: SemanticAggRel

Finally, we summarize complaints by category using `SemanticAggRel`:

```json
{
  "semanticAgg": {
    "input": {
      "semanticJoin": { "...": "previous step" }
    },
    "userInstruction": {
      "expression": "Summarize the customer complaints in {text}, identifying common issues",
      "referencedColumns": ["text"]
    },
    "groupingExpressions": [
      {
        "selection": {
          "directReference": {"structField": {"field": 5}},
          "rootReference": {}
        }
      }
    ],
    "config": {
      "lmConfig": {
        "modelId": "gpt-4o",
        "temperature": 0.3,
        "maxTokens": 200
      }
    },
    "outputColumn": "issue_summary"
  }
}
```

**Key differences from standard AggregateRel:**

| Standard AggregateRel | SemanticAggRel |
|-----------------------|----------------|
| `measures`: SUM, AVG, COUNT | `userInstruction`: natural language |
| Numeric aggregation | Text summarization |
| Exact computation | LLM synthesis |

**Output**:
```
| category | issue_summary                                                |
|----------|--------------------------------------------------------------|
| Phones   | "Customer reports severe battery drain on XPhone (2 hours)" |
| Laptops  | "Customer experienced display failure on ProBook laptop"    |
```

## Complete Plan

The full Substrait plan combines all three relations:

```json
{
  "version": {"majorNumber": 0, "minorNumber": 1},
  "relations": [
    {
      "root": {
        "input": {
          "semanticAgg": {
            "input": {
              "semanticJoin": {
                "left": {
                  "semanticFilter": {
                    "input": {"read": {"namedTable": {"names": ["feedback"]}}},
                    "predicate": {"expression": "{text} expresses a complaint"},
                    "config": {"lmConfig": {"modelId": "gpt-4o-mini"}}
                  }
                },
                "right": {"read": {"namedTable": {"names": ["products"]}}},
                "predicate": {"expression": "{text} is about {name}"},
                "type": "SEMANTIC_JOIN_TYPE_INNER",
                "config": {"lmConfig": {"modelId": "gpt-4o-mini"}}
              }
            },
            "userInstruction": {"expression": "Summarize complaints in {text}"},
            "groupingExpressions": [{"selection": {"directReference": {"structField": {"field": 5}}}}],
            "config": {"lmConfig": {"modelId": "gpt-4o"}}
          }
        },
        "names": ["category", "issue_summary"]
      }
    }
  ]
}
```

## Configuration Options

### Language Model Config

```json
{
  "lmConfig": {
    "modelId": "gpt-4o-mini",
    "apiBase": "https://custom-endpoint.com/v1",
    "temperature": 0.0,
    "maxTokens": 100
  }
}
```

| Field | Description | Recommended |
|-------|-------------|-------------|
| `modelId` | LiteLLM-compatible model ID | `gpt-4o-mini` for filter/join |
| `temperature` | Randomness (0.0-1.0) | `0.0` for classification |
| `maxTokens` | Max output tokens | `10` for boolean, `500` for summaries |

### Reasoning Strategies

```json
{
  "config": {
    "strategy": "REASONING_STRATEGY_ZS_COT"
  }
}
```

| Strategy | Description | Use Case |
|----------|-------------|----------|
| `NONE` | Direct answer | Simple predicates |
| `COT` | Chain-of-thought with examples | Complex reasoning |
| `ZS_COT` | Zero-shot chain-of-thought | Improved accuracy |

### Cascade Optimization

Reduce costs by using a cheaper model for confident predictions:

```json
{
  "config": {
    "lmConfig": {"modelId": "gpt-4o"},
    "helperLmConfig": {"modelId": "gpt-4o-mini"}
  },
  "cascadeConfig": {
    "recallTarget": 0.95,
    "precisionTarget": 0.90,
    "proxyModel": "PROXY_MODEL_HELPER_LM"
  }
}
```

## Comparison to SQL

The semantic pipeline handles cases that are difficult or impossible in SQL:

| Task | SQL | Semantic |
|------|-----|----------|
| Filter complaints | `WHERE text LIKE '%terrible%'` | `"{text} is a complaint"` |
| Match products | `WHERE feedback.product_id = products.id` | `"{text} is about {name}"` |
| Summarize text | Not possible | `"Summarize {text}"` |

## Next Steps

- See the [semantic relations reference](../relations/semantic_relations.md) for full field documentation
- Download the [complete example plan](../../docs/examples/customer_feedback_pipeline.json)
- Try the [LOTUS](https://github.com/stanford-futuredata/lotus) reference implementation

## References

- [LOTUS Paper](https://arxiv.org/abs/2407.11418) - Semantic Operators: A Declarative Model for Rich, AI-based Analytics Over Text Data
- [Semantic Relations Reference](../relations/semantic_relations.md)
