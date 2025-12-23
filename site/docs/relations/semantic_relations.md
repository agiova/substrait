# Semantic Relations

Semantic relations extend the traditional relational model to handle unstructured data processing with AI/LLM capabilities. These operators are parameterized by **natural language expressions (langex)** that define operation semantics.

## Overview

Semantic operators are based on the [LOTUS semantic operator model](https://arxiv.org/abs/2407.11418), which introduces declarative transformations over datasets parameterized by natural language. These operators seamlessly extend relational operators to handle both structured and unstructured data.

### Key Concepts

| Concept | Description |
|---------|-------------|
| **Natural Language Expression (langex)** | A string with natural language instructions and column references in `{brackets}` |
| **Language Model (LM)** | The AI model used for semantic understanding and generation |
| **Reasoning Strategy** | Optional chain-of-thought modes (NONE, COT, ZS_COT) |
| **Cascade Optimization** | Cost reduction by using cheaper models for high-confidence cases |

### Langex Examples

```
"{review_text} expresses positive sentiment"
"{feedback} is discussing the product {product_name}"
"Summarize the key issues in {complaint_text}"
```

---

## SemanticFilterRel

Filters rows based on a natural language predicate evaluated by an LLM. Analogous to `FilterRel` but with an LLM-evaluated condition.

### Signature

```
SemanticFilterRel(input, predicate, config, [options])
```

### Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `input` | `Rel` | Yes | The input relation to filter |
| `predicate` | `NaturalLanguageExpression` | Yes | Natural language filter condition |
| `config` | `SemanticOperatorConfig` | Yes | LLM configuration, examples, strategy |
| `default_value` | `bool` | No | Default when parsing fails (default: false) |
| `return_all` | `bool` | No | Return all rows with labels instead of filtering |
| `return_explanations` | `bool` | No | Include explanation column |
| `cascade_config` | `CascadeConfig` | No | Cascade optimization settings |

### Example

**Input Table: `feedback`**
| id | text |
|----|------|
| 1 | "Great product, love it!" |
| 2 | "Terrible, broke after one day" |
| 3 | "Works as expected" |

**Operation:**
```json
{
  "semanticFilter": {
    "input": {"read": {"namedTable": {"names": ["feedback"]}}},
    "predicate": {
      "expression": "{text} expresses negative sentiment or complaint",
      "referencedColumns": ["text"]
    },
    "config": {
      "lmConfig": {"modelId": "gpt-4o-mini", "temperature": 0.0}
    }
  }
}
```

**Output:**
| id | text |
|----|------|
| 2 | "Terrible, broke after one day" |

---

## SemanticJoinRel

Joins two relations based on a natural language predicate evaluated by an LLM. Analogous to `JoinRel` but with an LLM-evaluated join condition.

### Signature

```
SemanticJoinRel(left, right, predicate, left_column, right_column, config, [options])
```

### Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `left` | `Rel` | Yes | Left input relation |
| `right` | `Rel` | Yes | Right input relation |
| `predicate` | `NaturalLanguageExpression` | Yes | Natural language join condition |
| `left_column` | `string` | Yes | Column from left relation in predicate |
| `right_column` | `string` | Yes | Column from right relation in predicate |
| `config` | `SemanticOperatorConfig` | Yes | LLM configuration |
| `type` | `SemanticJoinType` | No | INNER, LEFT, RIGHT, OUTER (default: INNER) |
| `default_value` | `bool` | No | Default when parsing fails |
| `cascade_config` | `CascadeConfig` | No | Cascade optimization settings |

### Example

**Left Table: `feedback`**
| id | text |
|----|------|
| 1 | "The XPhone battery dies quickly" |
| 2 | "Love my new ProBook laptop" |

**Right Table: `products`**
| product_id | name | category |
|------------|------|----------|
| P1 | XPhone | Phones |
| P2 | ProBook | Laptops |
| P3 | TabletX | Tablets |

**Operation:**
```json
{
  "semanticJoin": {
    "left": {"read": {"namedTable": {"names": ["feedback"]}}},
    "right": {"read": {"namedTable": {"names": ["products"]}}},
    "predicate": {
      "expression": "{text} is discussing or complaining about {name}",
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

**Output:**
| id | text | product_id | name | category |
|----|------|------------|------|----------|
| 1 | "The XPhone battery dies quickly" | P1 | XPhone | Phones |
| 2 | "Love my new ProBook laptop" | P2 | ProBook | Laptops |

---

## SemanticAggRel

Aggregates records using natural language instructions, typically for summarization. Analogous to `AggregateRel` but with LLM-based text aggregation.

### Signature

```
SemanticAggRel(input, user_instruction, config, [grouping_expressions])
```

### Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `input` | `Rel` | Yes | Input relation to aggregate |
| `user_instruction` | `NaturalLanguageExpression` | Yes | Instruction for aggregation/summarization |
| `config` | `SemanticOperatorConfig` | Yes | LLM configuration |
| `grouping_expressions` | `Expression[]` | No | GROUP BY expressions |
| `output_column` | `string` | No | Name for output column (default: "summary") |

### Example

**Input Table: `complaints`**
| category | text |
|----------|------|
| Phones | "Battery dies after 2 hours" |
| Phones | "Phone overheats during calls" |
| Laptops | "Screen flickered then went black" |

**Operation:**
```json
{
  "semanticAgg": {
    "input": {"read": {"namedTable": {"names": ["complaints"]}}},
    "userInstruction": {
      "expression": "Summarize the customer complaints in {text}, identifying common issues",
      "referencedColumns": ["text"]
    },
    "groupingExpressions": [
      {"selection": {"directReference": {"structField": {"field": 0}}}}
    ],
    "config": {
      "lmConfig": {"modelId": "gpt-4o", "maxTokens": 200}
    }
  }
}
```

**Output:**
| category | summary |
|----------|---------|
| Phones | "Customers report battery drain (2 hour life) and overheating issues during phone calls." |
| Laptops | "Customer experienced screen failure with flickering followed by complete display blackout." |

---

## Configuration

### LanguageModelConfig

| Field | Type | Description |
|-------|------|-------------|
| `model_id` | `string` | Model identifier (e.g., "gpt-4o", "gpt-4o-mini", "llama3.2") |
| `api_base` | `string` | Optional custom API endpoint |
| `max_tokens` | `uint32` | Maximum tokens to generate |
| `temperature` | `float` | Sampling temperature (0.0-1.0) |

### SemanticOperatorConfig

| Field | Type | Description |
|-------|------|-------------|
| `lm_config` | `LanguageModelConfig` | Primary language model |
| `helper_lm_config` | `LanguageModelConfig` | Optional helper model for cascade |
| `strategy` | `ReasoningStrategy` | NONE, COT, or ZS_COT |
| `examples` | `SemanticExample[]` | Few-shot examples |
| `system_prompt` | `string` | Optional custom system prompt |

### ReasoningStrategy

| Value | Description |
|-------|-------------|
| `REASONING_STRATEGY_NONE` | Direct inference |
| `REASONING_STRATEGY_COT` | Chain-of-thought with examples |
| `REASONING_STRATEGY_ZS_COT` | Zero-shot chain-of-thought |

### CascadeConfig

Cascade optimization reduces cost by using a cheaper model for high-confidence cases:

| Field | Type | Description |
|-------|------|-------------|
| `recall_target` | `float` | Target recall (0.0-1.0) |
| `precision_target` | `float` | Target precision (0.0-1.0) |
| `sampling_percentage` | `float` | Sample size for threshold learning |
| `failure_probability` | `float` | Acceptable failure probability |
| `proxy_model` | `ProxyModel` | HELPER_LM or EMBEDDING |

---

## Comparison with Standard Relations

| Standard Relation | Semantic Relation | Key Difference |
|-------------------|-------------------|----------------|
| `FilterRel` | `SemanticFilterRel` | LLM-evaluated predicate instead of boolean expression |
| `JoinRel` | `SemanticJoinRel` | LLM-evaluated join condition instead of equality/comparison |
| `AggregateRel` | `SemanticAggRel` | LLM text synthesis instead of SUM/AVG/COUNT |

---

## References

- [LOTUS Paper](https://arxiv.org/abs/2407.11418) - Semantic Operators: A Declarative Model for Rich, AI-based Analytics Over Text Data
- [LOTUS GitHub](https://github.com/lotus-data/lotus) - Reference implementation
