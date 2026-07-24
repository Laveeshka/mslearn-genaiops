# Portfolio Project: LLM Observability & Prompt Economics

This repository serves as a documented proof-of-knowledge for my journey into **GenAIOps and AI Engineering**. By building and executing this lab, I transitioned from treating Large Language Models as black boxes to treating them as measurable, deterministic runtime dependencies.

---

## 🛠️ What I Built & Learned

I implemented end-to-end telemetry and distributed tracing for a multi-versioned AI Agent pipeline using **OpenTelemetry** and **Azure Monitor**. This enabled me to run comparative benchmarks across different prompt iterations (`v1` through `v4`) and mathematically audit their performance.

### 1. Production Observability Architecture
I learned that in an enterprise AI system, modifying application logic requires strict telemetry. I configured a distributed tracing pipeline where:
*   **Infrastructure Sinks** asynchronously receive telemetry data via an Application Insights Connection String.
*   **Auto-Instrumentation Shims** intercept native SDK network transport layers to automatically capture low-level metadata.
*   **Local Time-Series Queries** parse column-store logs to print clear, local hierarchical execution trees.

---

## 💻 Technical Implementation Patterns I Mastered

### Automatic SDK Interception & Hooking
Instead of polluting core business code with manual logging statements, I learned about the **monkey-patching/shimming pattern**. By placing this snippet at the application root, the runtime automatically hooks into all downstream `chat.completions` lifecycles:

```python
from azure.monitor.opentelemetry import configure_azure_monitor
from opentelemetry.instrumentation.openai import OpenAIInstrumentor

# Initializing the connection to my cloud analytics engine
configure_azure_monitor(connection_string=insights_string)

# Injecting the OpenTelemetry hook across the OpenAI client interface
OpenAIInstrumentor().instrument()
```
### Contextual Span Nesting
I learned about structuring trace trees to reflect real-world agent actions. By defining explicit Python context managers, high-level business tasks are mapped to lower-level model calls:

```python
# Level 1: Root span tracks the global version architecture
with tracer.start_as_current_span("trail_guide_v3") as root:
    
    # Level 2: Child span isolates an individual user scenario/test prompt
    with tracer.start_as_current_span("v3_trail-difficulty") as child:
        
        # Level 3: The instrumented OpenAI call sits here dynamically under the hood
        response = client.chat.completions.create(...)
```

---

## 📊 Telemetry Profiling & Prompt Economics

By evaluating the trace data captured via `python src/tests/check_traces.py` and the Azure AI Foundry **Resource Usage** dashboard, I mapped out the core mechanics of prompt economics:

| Metric Tracked | Empirical Observation | Engineering Insight Gained |
| :--- | :--- | :--- |
| **`Prompt Tokens`** | Moving from `v1` to `v3` caused input tokens to surge due to expanding system instructions. | Highly descriptive system prompts load a permanent cost premium onto *every single* turn. |
| **`Completion Tokens`** | Looser prompt instructions in `v3` caused the model to produce much longer, conversational responses. | Output generation is the primary engine behind escalating system costs. |
| **`Duration (ms)`** | Latency scaled upward in near-linear alignment with `Completion Tokens`. | Slower user experiences are heavily coupled with the model's verbosity, not just network transit. |

---

## 🔑 Key Engineering Competencies Formed
*   **Infrastructure Management**: Deployed resources via Azure Developer CLI (`azd up`).
*   **Budget Guardrails**: Designed alert conditions inside metric evaluation layers to catch token spikes before they trigger budget overruns.
