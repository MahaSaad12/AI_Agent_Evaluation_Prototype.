
# AI Agent Evaluation and Benchmarking for Mechanical Engineering

## Overview

This project develops a reproducible benchmarking framework for evaluating Large Language Model (LLM)-based agents and multi-stage workflows in mechanical engineering.

The prototype focuses on Text-to-CAD generation, structured tool calling, geometric validation, performance evaluation, and systematic error analysis.

## Research Objectives

- Develop a scalable evaluation methodology for AI agents.
- Compare different agent-based approaches.
- Evaluate planning accuracy and tool-calling reliability.
- Investigate automated Text-to-CAD generation.
- Identify common execution and geometric errors.
- Ensure transparent and reproducible experimental results.

## System Architecture

```mermaid
flowchart TD
    A[Natural Language Engineering Task] --> B[AI Agent]
    B --> C[Planning and Tool Calling]
    C --> D[CAD Geometry Generation]
    D --> E[Geometry Validation]
    E --> F[Performance Evaluation]
    F --> G[Error Analysis]
    G --> H[Benchmark Dashboard]
```

## Benchmarking Approaches

| Approach | Description |
|---|---|
| Rule-Based Baseline | Deterministic generation using predefined rules |
| LLM Single-Shot Agent | Generates structured CAD tool calls in a single attempt |
| LLM Agent with Feedback | Allows error correction following execution failure |

## Evaluation Metrics

| Metric | Purpose |
|---|---|
| Task Success Rate | Measures successful completion of engineering tasks |
| Planning Quality | Evaluates tool selection and execution sequence |
| Tool-Calling Reliability | Measures valid tool executions |
| Geometric Accuracy | Compares generated and reference geometry |
| Volume Error | Measures differences in geometric volume |
| Execution Latency | Measures processing and execution time |
| Error Classification | Identifies common failure patterns |

## Initial Experimental Results

The rule-based baseline was evaluated using eight synthetic mechanical engineering tasks.

| Metric | Result |
|---|---:|
| Test Cases | 8 |
| Successful Tasks | 7 |
| Task Success Rate | 87.5% |
| Plan Match Rate | 100% |
| Tool-Calling Reliability | 100% |
| Mean Volume Error | 0.356% |

Despite achieving 100% tool-calling reliability, one task generated an incorrect hole diameter. This demonstrates that successful tool execution does not necessarily guarantee correct engineering results.

LLM-based comparative experiments are currently pending.

## Technologies

- Python
- Large Language Models
- AI Agents
- NumPy
- Pandas
- Matplotlib
- JSON-based Tool Calling
- Google Colab
- Hugging Face Transformers (optional)
- PyTorch (optional)
- CadQuery (optional CAD export)

## Getting Started

1. Download the Jupyter notebook.
2. Open Google Colab.
3. Upload the notebook.
4. Run all cells to execute the baseline experiment.

To enable LLM-based evaluation, select a GPU runtime and update the configuration:

```python
RUN_LLM = True
MODEL_ID = "Qwen/Qwen2.5-1.5B-Instruct"
```

## Industrial Applications

- AI-assisted mechanical design
- Automated CAD generation
- Engineering workflow evaluation
- Agent-based engineering automation
- Technical quality assurance
- Comparative evaluation of AI solutions

## Future Work

- Extend the benchmark dataset with complex CAD components.
- Investigate DeepCAD, Text2CAD and CADPrompt benchmarks.
- Evaluate multiple LLM architectures.
- Improve agent planning and error recovery.
- Integrate expert assessments with quantitative metrics.
- Validate generated CAD models using industrial reference cases.
- Develop a scalable benchmark collection for long-term model comparison.

## Project Status

Ongoing research prototype.

The baseline evaluation pipeline has been implemented and tested. LLM comparison, advanced CAD validation and industrial-scale benchmarking are planned extensions.

## Author

**Maha Saad**

MSc Artificial Intelligence  
Friedrich-Alexander-Universität Erlangen-Nürnberg (FAU), Germany

- [GitHub](https://github.com/MahaSaad12)
- [LinkedIn](https://www.linkedin.com/in/mahasaad91/)
- [Portfolio](https://mahasaad12.github.io/My_portfolio_234/)

