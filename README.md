<img src="assets/hero-dots-connect-backwards.jpg" alt="Steve Jobs seen from behind, looking up at a glowing Apple logo at the end of a trail of Apple products, with the line: Dots only connect backwards." width="100%">

<h1>Phanindra Sai Bollarapu</h1>

<h6>AI product builder and engineer: agents, data pipelines, dashboards.</h6>

I build AI products end to end: the PRD, the agent, the pipeline behind it, and the dashboard that shows whether it worked. Most of my work sits where a model has to survive contact with a field organisation of 1,000-plus dealers.

### What I have shipped

**A multi-agent field visit system.** Built in Microsoft Copilot Studio for the area sales managers of a vehicle manufacturer: an orchestrator agent coordinating field-sales and field-service data agents over MCP, minutes-of-meeting capture through Dataverse, HTML email dispatch, and document intelligence in AI Builder.

**A dealer intelligence agent.** Natural language querying over Power BI semantic models, covering the full sales funnel (enquiry to booking to retail), inventory ageing, targets, scorecards and finance tables, for 1,000-plus dealers pan-India.

**Registration and warranty products, UK and Germany.** Led product management end to end: requirements from stakeholders, PRDs and BRDs, user flows, API evaluation, Postman testing, launch and post-launch fixes. The UK vehicle registration flow integrates DVLA APIs through Azure APIM into PowerApps; I wrote the API contracts and validated the general and private registration flows across 8 VINs against DVLA data standards.

**Data and analytics.** Databricks pipelines in Python and SQL with validation scripts, anomaly detection, leakage mitigation and quality monitoring. Product analytics on DAU/MAU, churn, funnels and event telemetry. 25-plus Power BI dashboards on 25-plus KPIs, used daily by 1,000-plus dealers.

### Selected work

**[trueline](https://github.com/phanindrasai27/trueline)** · Python · `pip install trueline-gate`

A retrieval regression gate for CI. It records a baseline of the questions a corpus can answer, re-runs them on every change, and fails the build with the cause when one stops working. No key, no model, no network. A tolerance threshold alone passes a change that quietly broke six questions, so the gate pairs it with McNemar's exact test on the questions that flipped.

**[github-talker](https://github.com/phanindrasai27/github-talker)** · TypeScript · Next.js

Chat with any public repository. Line-aware chunking with hybrid embedding and symbol retrieval, streamed answers, and citations that open the exact lines.

**[undone](https://github.com/phanindrasai27/undone)** · Python

68 changes that real projects merged and later reverted, with 54 controls, from 11 Python repositories. The revert is the label, so the ground truth is a fact in git rather than an opinion about what bad code looks like. CLI and MCP server.

### Also

**[employee-churn-prediction](https://github.com/phanindrasai27/employee-churn-prediction)** — a churn model taken past the notebook: training script, FastAPI service, Streamlit app, both containerised.\
**[movienotify](https://github.com/phanindrasai27/movienotify)** — watches cinema showtimes and emails when a film opens in a chosen format. GitHub Actions, no server.\
**[LipNet](https://github.com/phanindrasai27/Lip-read-prediction-using-LIpNet-model)** — lip reading built and trained in TensorFlow, scored by word error rate.

`Python` · `TypeScript` · `SQL` · `Power BI` · `Databricks` · `Copilot Studio` · `MCP` · `LangGraph` · `TensorFlow` · `Docker` · `GitHub Actions`
