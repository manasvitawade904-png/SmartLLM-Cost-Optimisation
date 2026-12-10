# SmartLLM-Cost-Optimisation
An LLM Cost Optimisation System using prompt optimisation, response caching, intelligent model selection and token tracking.
# 🚀 SmartLLM – LLM Cost Optimisation System

### AgenticX Internship | Task 3 – LLM Cost Optimisation Study

## 📌 Project Overview

SmartLLM is a Python-based LLM Cost Optimisation System designed to reduce the operational cost of Large Language Model (LLM) applications while maintaining response quality.

The project implements multiple optimisation techniques, including prompt optimisation, response caching, and intelligent model selection. It also tracks token consumption, estimates API costs, and evaluates response quality.

The system compares a baseline LLM application with an optimised LLM application to analyse performance and cost differences.

## 🎯 Project Objectives

- Reduce unnecessary input tokens through prompt optimisation.
- Minimise repeated API calls using response caching.
- Select suitable LLM models based on query complexity.
- Monitor input and output token consumption.
- Estimate API costs using configurable model pricing.
- Evaluate response quality before and after optimisation.
- Visualise performance and cost comparisons.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Gemini API | AI response generation |
| Google Colab | Development environment |
| SQLite | Response caching |
| Pandas | Data analysis |
| Matplotlib | Data visualisation |
| GitHub | Version control and project hosting |

## ✨ Key Features

### 1. Prompt Optimisation
Uses rule-based text transformations to remove unnecessary words and reduce prompt length while attempting to preserve the original meaning.

### 2. Response Caching
Uses SQLite to store previously generated responses and reuse them for repeated prompts, reducing unnecessary API calls.

### 3. Intelligent Model Selection
Uses keyword-based routing to select an appropriate model based on the complexity of the user's question.

### 4. Token Tracking
Tracks input and output token consumption for baseline and optimised LLM requests.

### 5. Cost Calculation
Estimates API expenses using configurable input and output token pricing.

### 6. Quality Evaluation
Compares baseline and optimised responses using a manual quality rating system from 1 to 5.

### 7. Performance Visualisation
Uses Matplotlib to generate comparison charts for:
- API cost
- Input token consumption
- Response quality

## ⚙️ Project Workflow

User Query  
↓  
Prompt Optimisation  
↓  
Cache Checking  
↓  
Model Selection  
↓  
LLM Response Generation  
↓  
Token Tracking  
↓  
Cost Calculation  
↓  
Quality Evaluation  
↓  
Performance Comparison

## 📊 Experimental Evaluation

The project evaluates the baseline and optimised systems using a collection of test questions.

The following metrics are analysed:

- Baseline API cost
- Optimised API cost
- Input and output tokens
- Cache hit and cache miss status
- Selected LLM model
- Baseline response quality
- Optimised response quality

Experimental results are exported into CSV files for further analysis.

## 📁 Project Structure

```text
SmartLLM-Cost-Optimisation/
│
├── SmartLLM_Cost_Optimisation.ipynb
│
├── README.md
│
├── .gitignore
│
├── smartllm_experiment_results.csv
│
└── smartllm_quality_results.csv
```

## 🚀 How to Run the Project

### Step 1: Open Google Colab

Open the project notebook using Google Colab.

### Step 2: Install Dependencies

```python
!pip install google-genai streamlit pandas matplotlib
```

### Step 3: Configure Gemini API

Generate an API key through Google AI Studio and enter it securely when prompted by the notebook.

Never expose your API key publicly.

### Step 4: Execute Notebook Cells

Run the notebook cells sequentially to:

1. Initialise the Gemini API.
2. Create the baseline LLM application.
3. Implement prompt optimisation.
4. Implement response caching.
5. Add intelligent model selection.
6. Track token consumption.
7. Calculate API costs.
8. Evaluate response quality.
9. Generate performance comparison charts.

### Step 5: Analyse Results

Review the generated experimental tables, quality scores, and visualisations.

## 📈 Expected Outcomes

The project aims to demonstrate:

- Reduced unnecessary prompt tokens.
- Fewer repeated API generation requests.
- Better utilisation of available LLM models.
- Improved cost efficiency.
- Measurable response quality.

Actual savings depend on model pricing, query patterns, cache hit rate, and experimental results.

## ⚠️ Limitations

- Prompt optimisation uses predefined text replacement rules.
- Model selection uses keyword-based logic rather than a trained classifier.
- Response caching uses exact normalised prompt matching.
- Response quality is evaluated manually.
- API pricing must be configured according to the selected model and pricing tier.
- Model availability and API limits may affect execution.

## 🔮 Future Enhancements

- Semantic caching using vector embeddings.
- Machine-learning-based model routing.
- Automated response quality evaluation.
- Interactive Streamlit dashboard.
- Advanced prompt compression techniques.
- Real-time API cost monitoring.

## 📚 References

- Google Gemini API: https://ai.google.dev/gemini-api
