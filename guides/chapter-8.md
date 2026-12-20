# Chapter 8 · Measure and compare model routes

Use this guide to compare two model routes that do the same work. Define an attempted task, an accepted task, and what it costs to retry or correct a result. Label hypothetical prices and scores separately from measured ones.

## Build the call ledger

Here is a constructed example, separate from the book's running portfolio, for **100,000 attempted tasks per month**. A quarter of the tasks need the check step, so it runs 25,000 times. All rates are hypothetical, there is no caching, and output includes billed reasoning tokens.

| Step | Calls per task | Input tokens per call | Output tokens per call | Monthly input / output |
|---|---:|---:|---:|---:|
| Route | 1 | 1,000 | 100 | 100M / 10M |
| Draft | 1 | 4,000 | 800 | 400M / 80M |
| Check | 0.25 | 5,000 | 200 | 125M / 5M |

For each row, multiply the attempts by calls per task and then by tokens per call. The check step reads 100,000 × 0.25 × 5,000 = 125 million input tokens. Across all three steps the models consume 625 million input plus 95 million output, or **720 million tokens**.

Suppose routing costs $0.10 per million input tokens and $0.50 per million output tokens. The model that drafts and checks costs $2 and $10 respectively. With token counts in millions, I’d expect to see three charges.

- Route — 100 × $0.10 + 10 × $0.50 = $15.
- Draft — 400 × $2 + 80 × $10 = $1,600.
- Check — 125 × $2 + 5 × $10 = $300.

The model bill is $15 + $1,600 + $300 = **$1,915**. That leaves out subscriptions, tools, hosting and human correction.

Capture task ID, workflow step, attempt, model and deployment version, acceptance, elapsed time, and input and output including separately priced cache and reasoning categories. Count each token once. Use protected identifiers and keep sensitive content out of billing and telemetry exports.

For a Foundry deployment, Azure Monitor exposes `InputTokens`, `OutputTokens` and `ModelRequests`, with dimensions including deployment, model and version. Request counts also distinguish status codes. Those observations let the team separate a change in traffic from a deployment change or a rise in failed calls. Microsoft Cost Management supplies the corresponding consumption charges, which Microsoft says can take about five hours to appear.[^ch08_foundry_metrics] Align the time windows and the billing treatment before reconciling the two; a provisioned deployment's bill cannot be reconstructed by multiplying its tokens by a Standard deployment's rate.

The constructed model subtotal is $1,915. With 90,000 accepted replies, the quotient is $1,915 ÷ 90,000 ≈ $0.0213. The same ledger records 720 million ÷ 90,000 = 8,000 tokens per accepted reply. Track the same fields before and after a change.

## Weight comparable scores as an accounting convention

Suppose two models run the same test under comparable conditions and pass 85 and 45 percent of the cases. Their scores, 0.85 and 0.45, are hypothetical. They belong to that version of the test.

For each model, multiply its token count by that score, then add the products. If model $k$ consumes $T_k$ tokens and scores $b_k$, the index is:

$$
B = \sum_k T_k \times b_k.
$$

One million tokens at 0.85 contribute 850,000 benchmark-weighted tokens, and one million at 0.45 contribute 450,000. I use the weighted sum as an accounting convention to describe the mixture of models.

If the index rises from ten million to twelve million, it grew by (12 − 10) / 10 = **20 percent**. Repeating a prompt unnecessarily can raise it without accomplishing anything. A comparison also depends on the tokenization, benchmark version and task mix, so give the reader those conditions with the number.

Suppose routing moves work to a model with a lower benchmark score. The index falls for the same token count, making that model-mix change visible. It does not establish lost capability on this workload: the cheaper model may pass every task that matters here. Compare acceptance rates, correction effort and total cost before calling the routing change a saving.

Calculate the benchmark intensity as $\varphi = B / T$ for total tokens $T = \sum_k T_k$. The worked example gives $1.3$ million ÷ $2$ million = $0.65$. Record scores and results by work step so the router is evaluated on routing.

Record benchmark version, task and pass rule with the score. Count input and output on all calls, including retries. Keep their subtotals and the pricing treatment of cached input and billed reasoning. Compare the index only within the same choice of denominator, tasks and test conditions.

## Choose evidence and test the route

Choose evidence that resembles the step under review. A coding evaluation and a tool-use evaluation test different behavior; a human preference ranking answers a different question again. Artificial Analysis and Epoch AI publish aggregate measures and methodology, which can help locate candidate models.[^ch08_aamethod][^ch08_epoch] Keep them out of the multiplication. Elo-style ratings and Epoch's index have arbitrary zero points — Epoch sets Claude 3.5 Sonnet at 130 and GPT-5 at 150 — so tokens multiplied by them, or ratios between them, mean nothing. A fraction of test cases passed has a true zero. Shortlist with the composites; put a pass rate from a matched test into the formula.

Epoch cautions that a specialist can rank poorly overall and still do very well in its domain.[^ch08_epoch] If I’m looking for a model to choose tools, I’ll give it a tool-selection test. Keep the coding results separate.

I would read a launch score with the seller’s choices in view. The provider chose the tests, the settings and which results to publish. Read an independent evaluator's methods, funding disclosures and uncertainty estimates with the same care. Look for replication where the decision is consequential, and preserve the model, effort setting, harness and test version. Artificial Analysis released four versions of its Intelligence Index in September 2026 alone, adding, removing and replacing evaluations, refreshing its judge panels and re-anchoring a rating scale.[^ch08_aamethod] A small score difference may be noise, and disagreement between tests may reflect different skills or different methods.

Test the stability of any conclusion by comparing several plausible windows. Zhu’s market-price study found the per-benchmark-task trend changed with the observation window.[^ch08_zhu] For routing experiments, the FrugalGPT and RouteLLM papers distinguish serial escalation after a cheap initial response from picking the destination before making the call.[^ch08_frugal][^ch08_routing] Include all escalations in the cost and wait-time comparison.

For a live comparison, run representative tasks at production traffic and include retry and cache behavior. Keep the full call path and commitments, human correction, latency and accepted work. Express the economic result as total cost ÷ accepted tasks and retain failures in the numerator.

## Try simpler ways to do the work

A February 2026 preprint compared fine-tuned BERT-family encoders with GPT-4o and Claude Sonnet 4.5, prompted zero- and few-shot, on four classification benchmarks: IMDB, SST-2, AG News and DBPedia. The encoders' quality was competitive and often better, at one to two orders of magnitude lower estimated cost and with lower latency.[^ch08_classify] A capacity planner should read the method before the headline. The encoder costs assume a serving instance kept busy, priced at January 2026 rates, and exclude training. At low or bursty volume, a self-hosted encoder either pays for idle capacity or accepts cold-start latency by scaling to zero. The study supports testing a smaller alternative. It does not establish the result for every classification workload, or make the training data, tuning and hosting effort free.

The cheapest candidate may already be in the application. If a step has predictable inputs and a clear rule for deciding what to do, first find out how often ordinary code can handle it. Less predictable work can justify other kinds of models.

BERT-family encoders read tokenized text and produce representations that can feed a classifier or another task-specific output. They are language models too; the distinction here is between an encoder and a large generative model.[^ch08_bert] A self-hosted classifier brings training, deployment and maintenance obligations, and a serving footprint that someone has to size. Include all of them in the comparison with API inference.

An embedding model maps text to numerical vectors for uses such as similarity search. It can support retrieval without generating a rewritten query, although the two operations are not interchangeable. The comparison needs the retrieval results, index cost and maintenance as well as the embedding charge.[^ch08_embed] A simple rule-based router is another candidate where observable properties of the task reliably determine the route; keep an escalation path for cases the rules do not cover.

**Distillation** trains a smaller model using outputs from a more capable one.[^ch08_distill] It can make a repeated task cheaper, but transfers neither every skill nor every safeguard automatically. Evaluate the smaller model and count the training, data and operating costs. Revisit the comparison as products and workload requirements change, without assuming each new small model will lower the total bill.

Some AI work is poorly described by text-token billing at all. Meta's V-JEPA 2 learns representations from video, and its action-conditioned version planned robot-arm movements in labs whose robots had contributed no training data.[^ch08_jepa] The model still turns video into patch tokens and consumes compute; text input and output tokens are simply the wrong accounting unit for the task. A robotics workload needs its own compute, memory, latency and outcome measures.

[^ch08_foundry_metrics]: Microsoft, “Monitor model deployments in Microsoft Foundry Models,” https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/monitor-models, checked October 4, 2026. Vendor documentation of metric names, dimensions, diagnostic settings and Cost Management integration, including the note that cost data can take about five hours to appear. Available measures depend on model and deployment type; service metrics do not establish business acceptance.

[^ch08_aamethod]: Artificial Analysis, "Intelligence Benchmarking," https://artificialanalysis.ai/methodology/intelligence-benchmarking, checked October 4, 2026. Independent evaluator's methodology for Intelligence Index v4.3.2: ten evaluations in four weighted categories, language-model graders for some tests, and a stated 95 percent confidence interval below ±1 percent. The page says the index "may not apply directly to every use case." Versions 4.2 through 4.3.2 are all dated September 2026; they added, removed and replaced evaluations, refreshed pairwise judge panels and re-anchored the GDPval-AA rating. Keep the version with any score used in a comparison.

[^ch08_epoch]: Epoch AI, “Epoch Capabilities Index,” https://epoch.ai/eci, checked October 4, 2026. Methodology, confidence intervals and CC BY data for a composite of more than fifty benchmarks. The scale is arbitrary, set so that Claude 3.5 Sonnet scores 130 and GPT-5 scores 150; models need at least four benchmark results, values shift as results are added, and highly specialized models may score low despite strong domain capability.

[^ch08_zhu]: Louis Yiven Zhu, “The Price of Intelligence: A Quality-Adjusted Price Index for AI Services,” August 30, 2026, https://arxiv.org/abs/2608.29843. Working paper: 21,024 posted-price observations across 3,208 models and 86 providers, February 2024 to August 2026, joined to 4,605 benchmark scores through a latent capability index. Per-task prices use token consumption measured once per model on a fixed benchmark suite. On the seven-month window the per-token index fell about 0.51 log points a year while the per-task point estimate rose 0.47; the 0.98 gap has an interval of +0.02 to +1.95, and the per-task sign itself is not established. The contamination exclusions come from the author's own audit and measure dependence on those benchmarks, not proven contamination. Related measurement research, not validation of this chapter's proposal.

[^ch08_frugal]: Lingjiao Chen, Matei Zaharia and James Zou, "FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance," Transactions on Machine Learning Research, 2024, https://arxiv.org/abs/2305.05176. LLM cascade with a learned answer scorer; the up-to-98-percent saving is measured against GPT-4 on the paper's datasets and API prices at the time, not on another workload.

[^ch08_routing]: Isaac Ong, Amjad Almahairi and colleagues, "RouteLLM: Learning to Route LLMs with Preference Data," ICLR 2025, https://arxiv.org/abs/2406.18665. Routers trained mainly on Chatbot Arena preference data, evaluated chiefly between GPT-4 and Mixtral-8x7B on MT Bench, MMLU and GSM8K. The paper contrasts single-model routing with cascades that query several models. Reported savings do not establish another workload's acceptance rate.

[^ch08_classify]: Alberto Andres Valdes Gonzalez, “Cost-Aware Model Selection for Text Classification: Multi-Objective Trade-offs Between Fine-Tuned Encoders and LLM Prompting in Production,” February 2026, https://arxiv.org/abs/2602.06370. Preprint comparing BERT, RoBERTa and DistilBERT with GPT-4o and Claude Sonnet 4.5 on IMDB, SST-2, AG News and DBPedia. API prices are a January 22, 2026 snapshot. Encoder costs are estimated from median latency on Google Cloud Run under sustained utilization, and training cost is excluded, so idle capacity and cold starts are not represented.

[^ch08_bert]: Jacob Devlin and colleagues, “BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding,” 2018, https://arxiv.org/abs/1810.04805. Introduces a Transformer encoder pre-trained as a masked language model and then fine-tuned for tasks such as classification.

[^ch08_embed]: OpenAI, "Vector embeddings," https://developers.openai.com/api/docs/guides/embeddings, checked September 29, 2026. Vendor documentation: embeddings represent text as numerical vectors for similarity search and related uses; it does not establish retrieval quality on another corpus.

[^ch08_distill]: OpenAI, "Model Distillation in the API," October 1, 2024, https://openai.com/index/api-model-distillation/. Vendor product announcement describing the use of a larger model's outputs to fine-tune a smaller model for specific tasks; a particular deployment still requires evaluation.

[^ch08_jepa]: Mido Assran and colleagues, “V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning,” June 2025, https://arxiv.org/abs/2506.09985. Video representation learning and V-JEPA 2-AC robotic planning; does not establish a token-free computation model.
