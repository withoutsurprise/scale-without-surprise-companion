# Chapter 9 · Reviewing an agent workflow

Use this guide to test recovery, compare workflow designs and reconcile the whole cost of an accepted task. Start with representative runs and an approved test environment for tool calls that can change records or move money.

## Test recovery before enabling a side effect

Make the intended action a durable record before sending it. For a refund, record its approval, original payment reference, amount, currency and unique operation ID. The same legitimate refund keeps the same identifier and immutable parameters across attempts. Separate legitimate partial refunds need each their own identifiers. Track the case ID separately so later sessions can find the existing action, and use a trace ID to follow an execution.

Verify what the payment system treats as the same operation, including the account and endpoint scope, parameter checks, concurrency handling and how long it honors the identifier. Test where the actual side effect happens. A local “submitted” record alone leaves a gap if the payment system acts and the worker crashes before recording the result.

| Test case | Evidence and expected handling |
|---|---|
| Failure before first submission | A durable operation exists. If the evidence confirms no submission, continue the approved operation under its original ID, subject to the service’s rules. |
| Response lost after submission | Resolve status against the payment system by operation or provider reference. A completed operation supplies the result. A pending operation stays attached to the case and is followed through to resolution. |
| Same request sent twice or concurrently | In the test account, confirm that repeated requests with the same ID represent one intended action. Examine the payment records and the result each caller can recover. |
| Worker restarts between side effect and local update | Check that the replacement can recover the same operation ID and resolve its status before any retry. |
| Identifier expired, unavailable or sent with changed parameters | Hold the case for reconciliation. Require the responsible owner to establish the payment outcome and any further authorization before issuing a new instruction. |
| Approval pending or rejected | Check that the tool cannot act without the approval, even when the model asks again or the caller reconnects. |

Assign one layer authority to retry. Budget retries within the remaining customer wait, use randomized exponential backoff for eligible errors and stop at the limit.[^ch09_sre] Where the outcome is unknown, retry the side effect only when the service’s protections are established for that original operation. Otherwise, keep the case open, tell the customer that the outcome is being checked and hand it to the named reconciliation owner. Exercise this path with the usual tracing and notifications enabled.

## Count the components the task holds or calls

| Component | Usage to capture | Cost to reconcile |
|---|---|---|
| Model gateway | Attempts, routing and fallbacks by task | Gateway fees or operating cost, plus upstream calls on every route |
| Prompt cache | Prefix reuse, reads, writes and elapsed reuse window | Category rates and effect on quota[^ch09_cache] |
| Session store | Active sessions, checkpoint writes and retention | Storage, reads, recovery and eventual deletion |
| Memory service | Writes, extraction, embeddings, retrieval and retained history | Upstream model calls, storage, index and queries |
| Vector or graph store | Dimensions, replicas, update and search rate, relationships and history | Node or hosted tier, licenses and operations |
| Tool or MCP server | Concurrent clients, calls, retries and downstream state | Server or subscription cost and downstream charges |
| Sandbox | Starts, execution time, time held during pauses and expiry | Metered runtime and the time to re-create a released environment |
| Observability | Traced steps, ingested data, sampling and retention | Ingestion and storage, with enough evidence to reconstruct consequential actions |

Keep the exact runtime and deployment type next to the row. OpenTelemetry’s generative-AI conventions were in development when checked in October 2026. Verify support for agent and tool spans, propagated context and attributes for cache reads and writes in the system you deploy.[^ch09_otel]

**Tool protocol and state.** MCP revision 2026-07-28 removed protocol-level sessions and the initialization handshake. Any handle for cross-call state belongs to the application. With stdio, plan for the subprocess launched by each client and the downstream calls it can make. With Streamable HTTP, count concurrent clients and place shared state in a store available to the servers handling their requests. Check stable ordering of tool descriptions if they go into a cached prefix. Confirm the revision the deployed clients implement.[^ch09_mcp]

**Runtime and recovery.** Include initial instructions and all tool descriptions in the prefix size. Pi advertises a small system prompt and ships without subagents. Claude Code’s custom subagent guidance warns about descriptions beyond 15,000 tokens and describes separate worker context sharing the main usage limits. Hermes can place execution on a local machine, SSH server, Docker container or hosted backend, each with different resources to count.[^ch09_pi][^ch09_claudecode][^ch09_hermes] Find the durable record and test restart. Anthropic describes a managed session log outside the harness and provisioning containers when first needed. The experimental Pi Durable package checkpoints individual steps.[^ch09_managed][^ch09_pi] Verify which state resumes and which steps the runtime will replay.

**Managed resources.** Find the external services the chosen tier requires. The cited Foundry basic setup keeps agent data in Microsoft-managed storage. The standard setup uses the customer’s Azure Storage, Cosmos DB and Azure AI Search, with a documented Cosmos DB minimum of 3,000 RU/s per project. Provisioned throughput bills hourly while serverless bills for consumption in one region. Inspect the deployed runtime version and inventory.[^ch09_foundry] Keep recoverable copies of business records the application needs under the appropriate retention rules. OpenAI’s August 2026 Assistants API migration guide required stored messages to reconstruct earlier conversations.[^ch09_openai]

## Test what memory does to latency, cost and retention

Compare full context against retrieval on the same tasks. Measure acceptance, latency, retrieved and repeated input, ingestion/model calls and storage. Include tasks that change a fact or need an older one. Mem0’s paper reported that retrieval used about 1,800 tokens versus 26,000 with full context on a long-conversation benchmark, with 1.4 versus 17 seconds at p95 and lower judged accuracy. The vendor comparison is disputed.[^ch09_mem0] Separate ingestion from the response path where the work permits it and test contention if ingestion and interactive calls share rate limits. Graphiti defaults ingestion concurrency to ten.[^ch09_langmem][^ch09_zep]

Follow deletion through the original events, extracts, indexes and retained history. Mem0’s memory decay changes ranking, while its update operation can remove contradicted facts. Graphiti invalidates superseded facts and keeps them. Letta, related to the earlier MemGPT research, announced Git-backed memory files with committed edits and root files loaded each turn.[^ch09_mem0_decay][^ch09_mem0][^ch09_zep][^ch09_memgpt][^ch09_letta] Check what each retention choice adds to billable storage and how you can demonstrate that the deletion took effect.

Qdrant’s dense-vector and HNSW sizing guide gives a starting calculation for its own engine.[^ch09_qdrant] At one million points a month, one year gives 12 million points. Two replicas at 1,536 dimensions and four bytes per value use 12,000,000 × 2 × 1,536 × 4 ≈ 147 GB for vectors. The illustrated graph estimate at 16 links is 24,000,000 × 16 × 2 × 4 × 1.2 ≈ 3.7 GB, for roughly 151 GB before other overheads and headroom. Keeping three years triples that estimate at the same ingestion rate. Add payloads and other overhead, then test search quality before adopting a smaller representation.

## Compare the designs by accepted work

Run a single agent with tools, a staged workflow and a parallel arrangement on the same task classes where each makes sense. Record the completion threshold, accepted tasks, p95 latency, escalations, first-call and retry counts, batch concurrency and total cost. Include all attempts in spend. Anthropic’s one research-system account reported about 4× chat tokens for agents and 15× for its multi-agent research workflow, with early simple queries that launched 50 workers. Cognition argues for sharing prior decisions in a single compressed history when parallel work would conflict. Use these as test questions for your own designs.[^ch09_anthropic][^ch09_cognition]

For a growing uncached history, a prefix of $P$ tokens, $\Delta$ tokens added per turn and $n$ turns use $nP + \Delta n(n-1)/2$ input tokens. With $P = 10{,}000$ and $\Delta = 2{,}000$, that is 190,000 for 10 turns, 580,000 for 20, 1,170,000 for 30 and 1,960,000 for 40. Turns 11–20 alone use 580,000 − 190,000 = 390,000. Restarting at turn 30 adds 1,170,000 tokens before returning to new work. Test checkpoint recovery and cache expiration separately.

Under the five-minute Anthropic rates cited for this example, a write costs 1.25× and a read costs 0.1× base input. If this 40-turn run hits an identical prefix every time and writes only new tokens, price the 1,872,000 reads and 88,000 writes as 1,872,000 × 0.1 + 88,000 × 1.25 = 297,200 base-rate tokens, about 15 percent of the uncached input price. If the cache expires before turn 30, rewriting the 68,000-token history costs 85,000 base-rate tokens. A hit would cost 66,000 × 0.1 + 2,000 × 1.25 = 9,100. Test cache hits across the pauses you observe and check how cached reads affect the quota for that model.[^ch09_cache]

Use an attempt limit test where the denominator can change. In 10,000 constructed runs, 9,000 accepted at 20 turns use 5.22 billion input tokens and 1,000 failures at 40 turns use 1.96 billion. Failures account for 1.96 ÷ 7.18 ≈ 27 percent of the input. The input cost in tokens per acceptance is 7.18 billion ÷ 9,000 ≈ 798,000. Stopping failures at 30 turns changes that estimate to (5.22 billion + 1.17 billion) ÷ 9,000 = 710,000, about 11 percent less. Verify how many accepted runs in the real distribution needed more than 30 turns before lowering the limit.

## Calculate time held while working and waiting

For a stable flow, Little’s law gives average occupancy as the arrival rate times the time held.[^ch09_little] At 120 tasks an hour and 0.25 hours per active sandbox, an average of 120 × 0.25 = 30 sandboxes are doing work. If a fifth of the tasks hold a sandbox for two more hours awaiting approval, that adds 24 × 2 = 48. Plan burst headroom separately and measure both environments recreated after approval and those held during the pause. Use the expected pause distribution when pricing that choice, including startup time, restored state and catch-up work.

Bring the next review one accepted task and one failed task with the component charges reconciled, the decision about where to retry or release resources, the change you would make and the owner who will follow it through.

---

[^ch09_otel]: OpenTelemetry, [GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai), checked October 3, 2026; formerly published under opentelemetry.io. Status: Development. Defines agent, tool and memory operations and token attributes for cache reads and writes; support varies by product.

[^ch09_mcp]: Model Context Protocol, revision 2026-07-28: [key changes](https://modelcontextprotocol.io/specification/2026-07-28/changelog), [transports](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports) and [tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools); and [the MCP Registry](https://modelcontextprotocol.io/registry/about), in preview; all checked October 3, 2026. Source for the protocol behavior described in this chapter. Implementations adopt revisions at different speeds.

[^ch09_langmem]: LangChain, [“Memory overview”](https://docs.langchain.com/oss/python/concepts/memory), checked October 3, 2026. The memory taxonomy, following Theodore R. Sumers and colleagues' [“Cognitive Architectures for Language Agents”](https://arxiv.org/abs/2309.02427) (2023), and the trade-off between writing memories in the hot path and in the background. Framework documentation, not a measurement.

[^ch09_mem0]: Prateek Chhikara and colleagues, [“Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory”](https://arxiv.org/abs/2504.19413), arXiv, April 2025. LOCOMO results (full context: 26,031 tokens, 72.90 percent judged accuracy, 17.117 s at p95; Mem0: 1,764 tokens, 66.88 percent, 1.440 s) and the add, update and delete operations. Vendor-authored; Zep disputes the evaluation in [“Is Mem0 Really SOTA in Agent Memory?”](https://blog.getzep.com/lies-damn-lies-statistics-is-mem0-really-sota-in-agent-memory/), May 6, 2025, updated June 3, 2026.

[^ch09_zep]: Zep, [Graphiti](https://github.com/getzep/graphiti), checked October 4, 2026. LLM extraction into a bi-temporal graph; superseded facts are invalidated, not deleted; ingestion concurrency defaults to 10 to avoid provider rate-limit errors; Zep's managed service runs on its own proprietary graph database. Vendor documentation of an open-source framework.

[^ch09_mem0_decay]: Mem0, [platform changelog](https://docs.mem0.ai/changelog/platform), entry of May 4, 2026, checked October 3, 2026. Describes Memory Decay as a search-time ranking bias that “never filters a candidate out.” Vendor documentation.

[^ch09_memgpt]: Charles Packer and colleagues, [“MemGPT: Towards LLMs as Operating Systems”](https://arxiv.org/abs/2310.08560), arXiv, 2023. An agent-managed memory hierarchy modeled on virtual memory; the research origin of Letta, whose current design differs.

[^ch09_letta]: Letta, [“Letta's Next Phase”](https://www.letta.com/blog/our-next-phase/), March 16, 2026, and [MemFS documentation](https://docs.letta.com/concepts/memfs/), checked October 4, 2026. Git-backed memory files; root files load into the system prompt every turn, and every edit is committed. Vendor documentation.

[^ch09_qdrant]: Qdrant, [“Capacity Planning”](https://qdrant.tech/documentation/capacity-planning/), checked October 4, 2026. Source of the dense-vector and HNSW sizing formulas (m = 16 by default), the default RAM tier, and the advice to quantize “only if the resulting search quality is acceptable.” The guide also adds an ID-tracker term and recommends spare headroom, both left out of the illustration. One engine's formulas.

[^ch09_pi]: Earendil, [Pi](https://pi.dev), checked October 3, 2026, and [“Pi Durable”](https://earendil.com/posts/pi-durable/), October 1, 2026. A minimal harness without subagents, described as token-efficient because of its small system prompt (vendor claim); the experimental Pi Durable package checkpoints each step and resumes after a crash.

[^ch09_claudecode]: Anthropic, [“Create custom subagents”](https://code.claude.com/docs/en/sub-agents), Claude Code documentation, checked October 4, 2026. Separate context windows and tool access, shared usage limits, routing to cheaper models, and the 15,000-token description warning. Vendor documentation; limits change between releases.

[^ch09_hermes]: Nous Research, [Hermes Agent](https://github.com/NousResearch/hermes-agent), checked October 4, 2026. Open-source harness with local, Docker, SSH and hosted terminal backends; the Daytona and Modal backends hibernate when idle (vendor description). The description is documented capability, not an endorsement of fitness for another organization.

[^ch09_managed]: Lance Martin, Gabe Cemaj and Michael Cohen, [“Scaling Managed Agents: Decoupling the brain from the hands”](https://www.anthropic.com/engineering/managed-agents), Anthropic, April 8, 2026. The session log sits outside the harness, so a replacement resumes from the last event, and containers are provisioned only when a task needs one. Vendor description of its own service; the [Claude Managed Agents overview](https://platform.claude.com/docs/en/managed-agents/overview), checked October 4, 2026, lists the service as in beta.

[^ch09_foundry]: Microsoft, [“Set up standard agent resources”](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/standard-agent-setup), updated July 9, 2026, and [“Foundry Agent Service frequently asked questions”](https://learn.microsoft.com/en-us/azure/foundry/agents/faq), checked October 3, 2026; and [“Compare Provisioned Throughput and Serverless”](https://learn.microsoft.com/en-us/azure/cosmos-db/throughput-serverless), Azure Cosmos DB documentation, updated April 27, 2026. Basic and standard setups place agent data in different resource arrangements; the standard setup needs at least 3,000 RU/s, multiplied by the number of projects; provisioned throughput is billed hourly regardless of use, serverless by consumption in one region. Classic and new runtimes use different containers; inventory the deployed version rather than copying a fixed resource count.

[^ch09_openai]: OpenAI, [“Assistants migration guide”](https://developers.openai.com/api/docs/assistants/migration), checked October 4, 2026. The Assistants API was sunset on August 26, 2026; earlier history is to be rebuilt from messages the application stored. Vendor documentation.

[^ch09_cache]: Anthropic, [“Prompt caching”](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) and [“Rate limits”](https://platform.claude.com/docs/en/api/rate-limits), checked October 4, 2026. Five-minute writes at 1.25 times the base input price, one-hour writes at 2 times, reads at 0.1 times (less on some newer models); hits need identical prefixes; on most models, cached reads do not count toward input-tokens-per-minute limits. Provider-specific and subject to change.

[^ch09_anthropic]: Jeremy Hadfield and colleagues, [“How we built our multi-agent research system”](https://www.anthropic.com/engineering/multi-agent-research-system), Anthropic, June 13, 2025. Source of the 4× and 15× comparisons with chat in Anthropic's data, the 50-subagent failure and its scaling rules, the remark on coding tasks, and the value condition. Vendor-published account of one system, not a universal constant.

[^ch09_cognition]: Walden Yan, [“Don't Build Multi-Agents”](https://cognition.ai/blog/dont-build-multi-agents), Cognition, June 12, 2025. The case for sharing full context and running a single-threaded agent with history compression; a practitioner's position, not a controlled result.

[^ch09_little]: John D. C. Little, “A Proof for the Queuing Formula: $L = \lambda W$,” *Operations Research* 9, no. 3 (1961): 383–387, [doi:10.1287/opre.9.3.383](https://doi.org/10.1287/opre.9.3.383). Holds for long-run averages in a stable system; it says nothing about peaks.

[^ch09_sre]: Mike Ulrich, in Betsy Beyer, Chris Jones, Jennifer Petoff, and Niall Richard Murphy, eds., *Site Reliability Engineering* (O'Reilly, 2016), [Chapter 22, “Addressing Cascading Failures”](https://sre.google/sre-book/addressing-cascading-failures/), checked October 3, 2026. Source of the 4³ = 64 example, the advice against retrying at multiple levels, and the retry budget. Written about serving systems; applying it to agent loops is the author's reasoning.
