# Hi, I'm Ajay

I build developer tools that make AI coding agents cheaper to run and easier to review.

### Building
- [picket](https://github.com/ajvikram/picket): a Rust home-network defender agent that spots devices phoning home and can contain them
- [Caught](https://github.com/ajvikram/caught): a browser add-on that shows which trackers a site still calls after you click "Reject all"
- [TokenSlayer](https://github.com/ajvikram/TokenSlayer): gives Copilot a compact map of your code instead of raw files
- [untangle](https://github.com/ajvikram/untangle): splits tangled AI-generated diffs into small, reviewable PRs
- [spendbench](https://github.com/ajvikram/spendbench): measures what a coding agent costs per solved task
- [forge](https://github.com/ajvikram/forge): a local-first coding agent with a policy check on every tool call

### Contributing
Fixes and features sent to projects I use:
- [OpenTelemetry Rust](https://github.com/open-telemetry/opentelemetry-rust/pull/3937): accept the RATE_LIMITING strategy in the Jaeger remote sampler
- [vLLM](https://github.com/vllm-project/vllm/pull/79053): pass add_special_tokens through the benchmark /tokenize path
- [Kubernetes cloud-provider-azure](https://github.com/kubernetes-sigs/cloud-provider-azure/pull/11596): preserve reused node-IP mapping on node removal
- [Kubernetes inference-perf](https://github.com/kubernetes-sigs/inference-perf/pull/1358): return None for non-finite metric values so Prometheus reports stay valid JSON
- [Argo CD](https://github.com/argoproj/argo-cd/pull/32046): quote command arguments in exec logs and errors
- [Qdrant](https://github.com/qdrant/qdrant/pull/12444): stop answering UUID string matches from numeric indexes
- [MCP Rust SDK](https://github.com/modelcontextprotocol/rust-sdk/pull/1805): accept resource updates for sub-resources
- [verify-rust-std](https://github.com/model-checking/verify-rust-std/pull/902): strengthen Duration arithmetic contracts
- [Gorilla](https://github.com/ShishirPatil/gorilla/pull/1366): a handler for Qwen3.5's XML tool-call format
- [claude-mem](https://github.com/thedotmack/claude-mem/pull/8706): privacy and server fixes for OpenAI-compatible backends
- [Open Rattle](https://github.com/openrattleorg/rattle/pull/1537): a client so servers can call AI models, with streaming

### Models
On-device and tool-calling small models on [Hugging Face](https://huggingface.co/ajvikram):
- [toolcall-2b](https://huggingface.co/ajvikram/toolcall-2b): a tool-calling SLM evaluated on BFCL ([GGUF](https://huggingface.co/ajvikram/toolcall-2b-gguf))
- [cranebear-vlm-4b](https://huggingface.co/ajvikram/cranebear-vlm-4b-gguf) / [cranebear-extraction-4b](https://huggingface.co/ajvikram/cranebear-extraction-4b-gguf): on-device 911 vision and structured-JSON extraction
- [emergency-triage-4b](https://huggingface.co/ajvikram/emergency-triage-4b-gguf): on-device 911 triage
- [network-compliance-auditor-grpo](https://huggingface.co/ajvikram/network-compliance-auditor-grpo): a network-compliance auditor trained with GRPO
- [Qwen2.5-Coder-3B-Network-Eng](https://huggingface.co/ajvikram/Qwen2.5-Coder-3B-Network-Eng-GGUF): a network-engineering coder fine-tune

### Interested in
Local LLMs, agent evaluation, Kubernetes and DevOps automation
