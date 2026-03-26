## **Issue: Claude 4.6 Hallucinations with Geospatial Data**
> Hallucinations with Claude Sonnet 4.6, exploring alternatives.

### **Root Causes**

- Limited geospatial data in training corpus
- Complex domain-specific terminology
- Coordinate systems and spatial relationships requiring precise reasoning
- Model attempting to fill knowledge gaps with plausible but incorrect information

### **Solution 1: Adaptive Thinking**

Adaptive thinking is the recommended way to use Claude Opus 4.6 and Claude Sonnet 4.6 on Bedrock. Instead of manually setting a thinking token budget, adaptive thinking lets Claude dynamically decide when and how much to think based on request complexity.
#### **Effort Parameter**

You can combine adaptive thinking with the `effort` parameter in the `output_config` to guide thinking depth:

| Effort Level     | Behavior                                          | Use Case                         |
| ---------------- | ------------------------------------------------- | -------------------------------- |
| `max`            | Always thinks with no constraints (Opus 4.6 only) | Most complex geospatial analysis |
| `high` (default) | Almost always thinks, deep reasoning              | Complex spatial queries          |
| `medium`         | Moderate thinking, may skip simple queries        | Balanced performance             |
| `low`            | Minimizes thinking for speed                      | Simple lookups                   |

**Documentation:** [Adaptive thinking - Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-messages-adaptive-thinking.html) -> Includes CLI and code examples
### **Solution 2: Amazon Bedrock Guardrails - Contextual Grounding**

Amazon Bedrock Guardrails supports contextual grounding checks to detect and filter hallucinations in model responses when a reference source and user query are provided.
#### **Two Types of Checks**

1. **Grounding Check** - Verifies the model response is factually accurate based on the source. Any new information introduced in the response will be considered un-grounded.
2. **Relevance Check** - Verifies the model response is relevant to the user query.

**Documentation:**

- [Use contextual grounding check to filter hallucinations](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-contextual-grounding-check.html) -> Includes configuration example from the console and code examples
- [Amazon Bedrock Guardrails](https://aws.amazon.com/bedrock/guardrails/) -> General information and use of Amazon Bedrock Guardrails

### **Solution 3: Prompt Engineering for Anthropic models**

#### **A. System Prompts with Domain Context**

Provide explicit geospatial context in the system prompt. Example:

> You are a geospatial data analyst. You work with:
>- Coordinate systems: WGS84, UTM, State Plane
>- Data formats: GeoJSON, Shapefiles, GeoTIFF
>- Spatial operations: buffering, intersection, union
>
>CRITICAL: Only make claims based on data you have examined.
>If you don't have specific geospatial information, say so explicitly.
>Never speculate about coordinate systems, projections, or spatial relationships.

#### **B. Use XML Tags for Structure**

Anthropic models rely on XML tags to manage context. To get best results with Claude models, structure your prompts with XML tags for clarity:

```xml
<geospatial_context>
  <coordinate_system>WGS84 (EPSG:4326)</coordinate_system>
  <data_type>Satellite imagery, 10m resolution</data_type>
  <coverage_area>Central Europe, 45°N to 55°N</coverage_area>
</geospatial_context>

<instructions>
Analyze the provided geospatial data.
Only make claims based on the data provided.
If information is missing, state what additional data you need.
</instructions>

<data>
[Your geospatial data here]
</data>
```

#### **C. Few-Shot Examples**

Include 3-5 examples of correct geospatial analysis in your prompt to guide the model's behavior.

#### **D. Prefilling Responses**

Use the assistant role to prefill the beginning of Claude's response:

```python
messages = [
    {
        "role": "user",
        "content": "Analyze the coordinate system used in this dataset"
    },
    {
        "role": "assistant",
        "content": "Based on the data provided, I can see that"
    }
]
```

This constrains Claude to continue from your prefilled text, helping ensure grounded responses.

**Documentation:** [Anthropic Claude Messages API - Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/model-parameters-anthropic-claude-messages.html) -> includes usage and code examples
### **Solution 4: Multimodal Prompts for Geospatial Images**

When working with satellite imagery or maps, you can use multimodal prompts. When working with satellite imagery or maps, A multimodal prompt combines multiple modalities (images and text) in a single prompt. You specify the modalities in the `content` input field.use multimodal prompts.

**Note:** Each image counts towards token usage.

**Documentation:** [Anthropic Claude Messages API - Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/model-parameters-anthropic-claude-messages.html) -> includes prompt and code examples


## **Issue: Data cleaning, feature engineering, model bias**
> Taxonomic data is messy. Species concept, synonyms, power-law distributions, and sampling bias make this data difficult to work with. We have an initial dataset but continue to discover data quality issues that need patching.

### **Solution 1: Data Preparation & Feature Engineering**

#### **A. Amazon SageMaker Data Wrangler**
**Purpose:** Visual data preparation tool for exploring, cleaning, and transforming data without writing code.

**Key Capabilities:**
- **Visual Interface:** Drag-and-drop transformations with automatic code generation (Python, PySpark, or SQL)
- **300+ Built-in Transformations:** Including deduplication, missing value handling, and text pattern detection
- **Natural Language Interface:** New capability to explore and transform data using conversational commands
- **Integration with SageMaker Clarify:** Detect bias during data preparation

**Use Cases for Taxonomy Data:**
- Standardize species naming conventions
- Handle missing taxonomic ranks
- Detect and merge duplicate species entries
- Transform categorical variables (taxonomic hierarchy levels)
- Identify text patterns in species names

**Documentation:**

- [Prepare ML Data with Amazon SageMaker Data Wrangler](https://docs.aws.amazon.com/sagemaker/latest/dg/data-wrangler.html) -> workflow examples
- [Detect patterns in text data](https://aws.amazon.com/blogs/machine-learning/detect-patterns-in-text-data-with-amazon-sagemaker-data-wrangler) -> workflow examples

#### **B. Amazon SageMaker Processing Jobs**

**Purpose:** Run custom data cleaning scripts on fully managed infrastructure.

**Key Capabilities:**
- Offload preprocessing to managed compute instances
- Automatically spin up resources, run scripts, and shut down when complete
- Support for custom Python/R scripts with your own logic
- Integration with S3 for input/output data

**Use Cases for Taxonomy Data:**
- Custom deduplication logic for species synonyms
- Complex taxonomic hierarchy validation
- Sampling bias correction algorithms
- Batch processing of large taxonomic databases

**Documentation:**

- [Amazon SageMaker Processing – Fully Managed Data Processing](https://aws.amazon.com/blogs/aws/amazon-sagemaker-processing-fully-managed-data-processing-and-model-evaluation/) -> Python examples
- [Data transformation workloads with SageMaker Processing](https://docs.aws.amazon.com/sagemaker/latest/dg/processing-job.html) -> general documentation


### **Solution 2: Data Quality Monitoring & Bias Detection**

#### **A. Amazon SageMaker Clarify**

**Purpose:** Detect and measure bias in data before training, after training, and in production.

**Key Capabilities:**

- **Pre-training Bias Detection:** Identify bias in raw data
- **Integration with Data Wrangler:** Visual bias reports without writing code
- **Multiple Bias Metrics:** Class imbalance, label imbalance, demographic parity
- **Automated Reporting:** Generate governance reports for compliance

**Use Cases for Taxonomy Data:**

- **Sampling Bias Detection:** Identify over-represented or under-represented species
- **Geographic Bias:** Detect regional sampling imbalances
- **Taxonomic Rank Bias:** Identify if certain taxonomic groups are over/under-sampled
- **Power-law Distribution Analysis:** Measure and report on long-tail species distributions

**Documentation:**

- [Pre-training Data Bias](https://docs.aws.amazon.com/sagemaker/latest/dg/clarify-detect-data-bias.html) -> capabilities of SageMaker Clarify
- [Generate Reports for Bias in Pre-training Data](https://docs.aws.amazon.com/sagemaker/latest/dg/clarify-data-bias-reports-ui.html) -> workflow example

#### **B. Amazon SageMaker Model Monitor - Data quality**

**Purpose:** Continuously monitor data quality and detect drift over time.

**Key Capabilities:**

- **Baseline Profiling:** Establish data quality baseline from training data
- **Drift Detection:** Automatically detect deviations from baseline
- **Statistical Rules:** Built-in analysis for anomalous data types, null values, distribution changes
- **CloudWatch Integration:** Automated alerts when quality issues are detected

**Use Cases for Taxonomy Data:**

- **Concept Drift Detection:** Identify when new species concepts emerge
- **Data Distribution Monitoring:** Track changes in taxonomic composition over time
- **Missing Data Alerts:** Detect increases in incomplete taxonomic records
- **Synonym Evolution Tracking:** Monitor changes in species naming conventions

**Documentation:**
- [Data and model quality monitoring with Amazon SageMaker Model Monitor](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor.html) -> General information
- [Detecting data drift using Amazon SageMaker](https://aws.amazon.com/blogs/architecture/detecting-data-drift-using-amazon-sagemaker/) -> architecture example
