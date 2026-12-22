<img src="assets/banner.svg?v=3" alt="Phanindra Sai Bollarapu, AI and data engineer" width="100%">

I build the checks around LLM systems: whether retrieval got worse, whether a review agent catches what a reviewer caught, whether an answer cites the line it came from.

### Selected work

**[trueline](https://github.com/phanindrasai27/trueline)** · Python · `pip install trueline-gate`

A retrieval regression gate for CI. It records a baseline of the questions a corpus can answer, re-runs them on every change, and fails the build with the cause when one stops working. No key, no model, no network. A tolerance threshold alone passes a change that quietly broke six questions, so the gate pairs it with McNemar's exact test on the questions that flipped.

**[undone](https://github.com/phanindrasai27/undone)** · Python

68 changes that real projects merged and later reverted, with 54 controls, from 11 Python repositories. The revert is the label, so the ground truth is a fact in git rather than an opinion about what bad code looks like. Point a linter, a test suite or a review agent at it and see whether it would have stopped the change at merge time. CLI and MCP server.

**[github-talker](https://github.com/phanindrasai27/github-talker)** · TypeScript · Next.js

Chat with any public repository. Line-aware chunking with hybrid embedding and symbol retrieval, streamed answers, and citations that open the exact lines.

### Also

**[movienotify](https://github.com/phanindrasai27/movienotify)** — watches Chennai showtimes and emails when a film opens in a chosen format. GitHub Actions, no server.\
**[Vocabulary](https://github.com/phanindrasai27/Vocabulary)** — posts a word to X on a schedule, written by an LLM, run by Actions.\
**[LipNet](https://github.com/phanindrasai27/Lip-read-prediction-using-LIpNet-model)** — lip reading built and trained in TensorFlow, scored by word error rate.

`Python` · `TypeScript` · `SQL` · `TensorFlow` · `Next.js` · `Databricks` · `MCP` · `Docker` · `GitHub Actions`
