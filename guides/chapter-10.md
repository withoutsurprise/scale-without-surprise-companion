# Chapter 10 · Sizing, testing, and buying accelerator capacity

Use the constructed workload to try the sizing calculation. Treat products, prices, and terms as dated examples to verify for the exact configuration and delivery window.

## Record the purchase unit

| Example | Device memory or topology |
|---|---|
| H100, H200, B200 SXM | 80, 141, 180 GB and 3.35, 4.8, up to 8 TB/s respectively[^ch10_nvidia] |
| MI300X, MI355X | 192, 288 GB respectively[^ch10_amd] |
| Ironwood TPU7x | 192 GiB per chip. Slices above 64 chips use 4 × 4 × 4 cubes. JAX sees two devices per chip. JAX and PyTorch are supported.[^ch10_ironwood] |
| Azure ND H100 v5, ND H200 v5 | Eight connected devices. 640 and 1,128 GB aggregate respectively. Check memory per device and the software that divides the model.[^ch10_azure_gpu] |

## Bound serving memory and bandwidth

Raw weights equal parameters times bytes per parameter. A 70-billion-parameter model takes about 140 GB at 16 bits, 70 GB at eight bits, or 35 GB at four bits. Allow for metadata, scales, and runtime state. Check quality and speed at the chosen precision.[^ch10_quant]

For a conventional transformer attention cache, the bytes per retained token are:

$$
\begin{aligned}
\text{cache bytes per token} &= 2 \times \text{layers} \times \text{key-value heads} \\
&\quad \times \text{head dimension} \times \text{bytes per value}.
\end{aligned}
$$

Count keys and values. Use key-value heads for grouped-query attention and the appropriate formula for other attention designs. Record allocation and sharing for the serving engine.[^ch10_paged]

$$
\text{memory-only concurrency bound} =
\frac{\text{device memory} - \text{weights} - \text{reserve}}
{\text{KV cache per request}}.
$$

With 80 layers, 8 key-value heads, a head dimension of 128, and 2 bytes per value, the cache is 2 × 80 × 8 × 128 × 2 = 327,680 bytes per token, or 2.62144 GB at 8,000 tokens in decimal units. For 141 GB on the device, subtract 70 GB of weights and 14.2 GB of reserve. 56.8 ÷ 2.62144 rounds down to 21 requests. At 64 key-value heads it rounds down to two.

Construct a peak of 4 requests/s, 6,000 input tokens, and 800 output tokens. At 2 seconds to the first token and 50 ms per token thereafter, a full response takes 2 + 799 × 0.05 ≈ 42 seconds. Little’s law gives 4 × 42 = 168 requests in flight on average, or 168 ÷ 21 = 8 devices on memory alone. At 30 ms per token the average is about 104. Compare with the arrival distribution and watch for preemption and recomputation when the cache fills.[^ch10_vllm_tuning]

In ordinary decoding, estimate weights plus resident cache bytes read in one step. At 4.8 TB/s, 70 GB alone implies a floor of 14.6 ms, about 69 tokens/s for one request. A batch of 21 averaging 6,400 tokens needs about 44 GB of additional cache per step, so (70 + 44) GB ÷ 4,800 GB/s ≈ 23.8 ms. That is about 42 tokens/s per request and 880 per device at peak bandwidth. Check whether a measured configuration changes precision, retained context, or the decode algorithm.

## Measure the serving rate

Start with a synthetic smoke test, then replay a representative length mix and cache state. Count rejections and timeouts. Record time to first token (TTFT), time per output token (TPOT), the target share meeting both deadlines, and the highest arrival rate at which that share meets them.[^ch10_distserve]

```sh
vllm bench serve --model <served-model> \
  --dataset-name random --random-input-len 6000 --random-output-len 800 \
  --ignore-eos --num-prompts 1000 --request-rate 0.5 --burstiness 0.5 \
  --percentile-metrics ttft,tpot,e2el --metric-percentiles 50,95,99 \
  --goodput ttft:2000 tpot:50 --save-result
```

At half a request a second, 1,000 prompts buy us about 33 minutes of evidence. Here `--ignore-eos` forces full-length responses, `--burstiness` below 1 makes arrivals burstier than a Poisson stream, and `--goodput` counts only requests that meet both deadlines, in milliseconds.[^ch10_serving]

| Measured qualifying arrival rate per device | Devices for 4 requests/s |
|---|---:|
| 0.5 | 8 |
| 0.4 | 10 |
| 0.3 | 14 |

Use `nvidia-smi` to see when kernels run. Use DCGM (`dcgmi dmon -e 1001,1002,1004,1005`) to inspect engine, multiprocessor, tensor, and memory activity. Check sampling intervals and use Nsight Systems or PyTorch Profiler when you need individual kernels.[^ch10_profiling]

## Test the failure and training assumptions

| Condition | Test |
|---|---|
| Placement | Ask for the exact interconnected shape and compare queue time with synchronization time.[^ch10_philly][^ch10_ironwood] |
| Lost VM | For eight needed devices in one eight-device VM, carry a second VM for a one-VM failure. At forty devices, the same spare adds 8 ÷ 40 = 20 percent. |
| Maintenance | Check the applicable self-maintenance window and exposure during the reboot. For Azure GPU VMs, verify the applicable exception to live migration and whether the usual 35- or 14-day window applies.[^ch10_azure_maint] |
| Supplier spares | In Google’s managed mode, account for the portion held back for restart. In all-capacity mode, budget customer repair and maintenance.[^ch10_google_modes] |
| Lost rack tray | An NVL72 rack loses four devices on failure of one tray. Test a job size the remaining 68 can run, or account for repair delay.[^ch10_power] |

Measure scheduling delays, effective training time, and model FLOPs utilization (model arithmetic throughput divided by peak hardware throughput). Meta reported 38–43 percent BF16 MFU for Llama 3 405B and a decline from 43 to 41 percent moving from 8K to 16K GPUs. It reported 466 interruptions over 54 days, 419 unexpected, and over 90 percent effective training time. If the time share described the same interval, this implies at most about 17 minutes per interruption on average. Use your own restore and restart measurements to budget a run. Include the input and checkpoint pipeline. MLPerf Training and Storage provide controlled benchmarks for these separate components.[^ch10_meta][^ch10_google_goodput][^ch10_mlperf]

## Choose the shortest suitable experiment

For interventions on a hosted model, see NDIF and NNsight’s `remote=True` option. Verify the queue, model list, and one-hour request limit.[^ch10_ndif] Rent a Runpod GPU pod for a custom environment, including storage while stopped, or use Modal for metered container execution. Check the GPU, CPU, storage, and memory charges.[^ch10_runpod][^ch10_modal] On October 14, 2026, Modal listed $0.001097 per H100 GPU second, around $95 per GPU day. Runpod H100 offers started around $2.89 to $3.49 an hour by variant. An H100 PCIe card was estimated at $25,000 to $30,000 through authorized resellers.[^ch10_gpurate][^ch10_h100price]

## Compare supply and terms

On-demand GPU instances charge for use, but the required type may be unavailable when requested. AWS Capacity Blocks reserve supported accelerated instances for a future window, and their terms shape the plan as much as their price. A block runs in one-day increments up to 14 days or seven-day increments up to 182, holds up to 64 instances, can start up to eight weeks out, is paid up front at a price set by supply and demand, and can't be cancelled, moved or split. Its instances are placed close together in an EC2 UltraCluster, which places communicating instances close together. A block ends at 11:30 UTC, and AWS begins terminating its instances at 11:00 UTC on the final day, so the last checkpoint has to land before 11:00, not at 11:29.[^ch10_aws]

In Azure, check the regional vCPU quota and the selected VM-family quota before planning a GPU deployment; as Chapter 6 showed, quota and physical supply are separate checks.[^ch10_azure_quota] Two commands cover the permission side for a candidate size and region:

```sh
az vm list-skus --location <region> --size Standard_ND96isr_H200_v5 --all --output table
az vm list-usage --location <region> --output table
```

The first shows whether the size is offered in that region, in which zones, and with what restriction for this subscription; the second lists regional and per-family vCPU quota against current use.[^ch10_azure_cli] Neither shows whether the hardware will be there when we deploy. A capacity reservation would hold the size once Azure accepted the request, but as Chapter 2 noted, support is SKU-specific: the documentation lists several NC and NV families and excludes ND-series and NCads H100 v5.[^ch10_azure_reservation] For an ND-series plan, then, establish the supply arrangement for that exact deployment, and keep a tested alternative in case the required allocation is unavailable.

Compare four options on the same working configuration. On demand needs a credible delivery fallback. A block needs enough elapsed time for checkpoints and failures. Dedicated rental needs a price and a repair and spares agreement. Ownership needs power, cooling, staffing, lead time, and a replacement schedule. Check qualified alternative parts and replacement inventory. NVIDIA lists about 120 kW for its DGX NVL72 rack, with liquid cooling. Meta reports large synchronized load swings during checkpoints or collective communication. In November 2026 Furukawa said demand for its low-roughness copper foil exceeded supply and planned about twice the FY2026 capacity by the end of FY2029. Amazon extended its accounting life for servers from five to six years in 2024, then reverted to five years for a subset in 2025.[^ch10_power][^ch10_meta][^ch10_foil][^ch10_amazon_life]

At 85 percent effective training time, 20 useful days require 20 ÷ 0.85 ≈ 23.5 elapsed days. With the AWS schedule described here, a single block that long costs 28 days. Put the latest safe checkpoint time on the record.

## Carry the test into a decision

- **Workload:** peak arrival rate, prompt and output lengths, TTFT and TPOT objectives and the share that must meet them.
- **Configuration:** model, precision, engine version, device, VM size, devices per replica.
- **Evidence:** benchmark command and date, goodput per device, memory bound, bandwidth floor.
- **Failure and supply:** purchase unit, failure allowance, maintenance plan, supply arrangement, lead time, fallback.
- **Revisit when:** the model, precision or prompt lengths change, goodput falls, or a contract date nears.

[^ch10_nvidia]: NVIDIA, HGX AI Factory reference architecture, “Components,” Table 1, https://docs.nvidia.com/enterprise-reference-architectures/hgx-ai-factory-h100-h200-b200/latest/components.html, checked October 3, 2026. Vendor specifications for H100, H200 and B200 SXM memory and bandwidth, not measured serving throughput.

[^ch10_amd]: AMD, [Instinct accelerator product pages](https://www.amd.com/en/products/accelerators/instinct.html), accessed September 26, 2026, and [ROCm GPU hardware specifications](https://rocm.docs.amd.com/en/latest/reference/gpu-specs.html), checked October 3, 2026. 192 GB HBM3 (MI300X) and 288 GB HBM3E (MI355X); the ROCm table gives the same capacities in GiB. Vendor specifications; rental rates cited by aggregators change frequently and are not quoted here.

[^ch10_ironwood]: Google, [“Ironwood: The first Google TPU for the age of inference”](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/ironwood-tpu-age-of-inference/), 2025, and Google Cloud, [“TPU7x (Ironwood)”](https://docs.cloud.google.com/tpu/docs/tpu7x), last updated October 2, 2026, checked October 3, 2026. Vendor documentation: 192 GiB of HBM per chip in the specification table (the page's prose says 192 GB); 9,216-chip pods; supported slice shapes from 2 × 2 × 1 to 8 × 16 × 16, with slices above 64 chips built from 4 × 4 × 4 cubes; JAX and PyTorch supported, TensorFlow not; each chip exposed to JAX as two devices.

[^ch10_azure_gpu]: Microsoft Learn, [“ND-H100-v5 sizes series”](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/ndh100v5-series) and [“ND-H200-v5 size series”](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/gpu-accelerated/nd-h200-v5-series), checked October 3, 2026. Eight GPUs per VM with intra-VM NVLink; specifications do not establish serving throughput or transparent pooling of device memory.

[^ch10_quant]: vLLM, [“Quantization”](https://docs.vllm.ai/en/latest/features/quantization/), checked October 3, 2026. Methods and supported hardware differ by release. Raw weight arithmetic excludes scales, metadata and runtime allocations.

[^ch10_paged]: Woosuk Kwon and colleagues, “Efficient Memory Management for Large Language Model Serving with PagedAttention,” SOSP 2023, https://arxiv.org/abs/2309.06180. Describes the cache memory lost to reservation and fragmentation under contiguous allocation, and paged allocation as the remedy. Its OPT-13B example applies the same per-token formula: 2 × 5,120 × 40 layers × 2 bytes, about 800 KB.

[^ch10_vllm_tuning]: vLLM, [“Optimization and Tuning”](https://docs.vllm.ai/en/latest/configuration/optimization/), checked October 3, 2026. Preemption and recomputation when KV-cache space runs out; chunked prefill enabled by default in V1, with `max_num_batched_tokens` trading inter-token latency against time to first token. Engine documentation, not a measurement of the hypothetical configuration.

[^ch10_distserve]: Yinmin Zhong and colleagues, “DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving,” OSDI 2024, https://arxiv.org/abs/2401.09670. Defines TTFT, TPOT, SLO attainment and per-GPU goodput; the 90 percent attainment goal is the paper's example, not a standard.

[^ch10_serving]: vLLM, [“bench serve”](https://docs.vllm.ai/en/latest/cli/bench/serve/), with flag behavior checked against `vllm/benchmarks/serve.py` and `vllm/benchmarks/datasets/datasets.py` on the project's main branch, October 3, 2026, and the flags rechecked there October 4, 2026; GuideLLM, https://github.com/vllm-project/guidellm; AIPerf, https://github.com/ai-dynamo/aiperf. The command was not run for this book, and the harnesses were not comparatively benchmarked. Flags change between releases; check `vllm bench serve --help` for the installed version.

[^ch10_profiling]: NVIDIA, [nvidia-smi documentation](https://docs.nvidia.com/deploy/nvidia-smi/index.html), for the definition of GPU utilization; NVIDIA, [DCGM Feature Overview](https://docs.nvidia.com/datacenter/dcgm/latest/user-guide/feature-overview.html), for profiling fields 1001, 1002, 1004 and 1005 and metric multiplexing; NVIDIA, [Nsight Systems User Guide](https://docs.nvidia.com/nsight-systems/UserGuide/index.html); PyTorch, [Profiler recipe](https://docs.pytorch.org/tutorials/recipes/recipes/profiler_recipe.html). Checked October 3, 2026; documented capabilities, not measurements of a constructed deployment.

[^ch10_philly]: Myeongjae Jeon, Shivaram Venkataraman, Amar Phanishayee, Junjie Qian, Wencong Xiao and Fan Yang, “Analysis of Large-Scale Multi-Tenant GPU Clusters for DNN Training Workloads,” USENIX ATC 2019, https://www.usenix.org/system/files/atc19-jeon.pdf. A two-month trace from one cluster of an earlier GPU generation; the mechanisms transfer more readily than the percentages.

[^ch10_azure_maint]: Microsoft Learn, [“Maintenance and updates for virtual machines in Azure”](https://learn.microsoft.com/en-us/azure/virtual-machines/maintenance-and-updates), checked October 3, 2026. Live migration excludes the G, L, N and H series; reboot-requiring maintenance comes with self-maintenance windows that are typical, not guaranteed, and urgent maintenance can be shorter.

[^ch10_google_modes]: Google Cloud, [“Cluster management capabilities”](https://docs.cloud.google.com/ai-hypercomputer/docs/cluster-capabilities), last updated September 30, 2026, checked October 3, 2026. Vendor documentation; the size of the managed-mode hold-back is not published there. TPU reservations offer a similar choice under [“TPU capacity modes”](https://docs.cloud.google.com/tpu/docs/capacity-modes).

[^ch10_power]: NVIDIA, [DGX GB200 and GB300 rack system user guide, “Hardware”](https://docs.nvidia.com/dgx/dgxgb200-user-guide/hardware.html), checked October 3, 2026. NVL72 rack composition, power shelves and bus bar, liquid cooling through manifolds and cold plates, and rack power consumption of approximately 120 kW. Vendor documentation; site requirements depend on the configuration ordered and the facility's design.

[^ch10_meta]: Aaron Grattafiori and colleagues, “The Llama 3 Herd of Models,” 2024, https://arxiv.org/abs/2407.21783, section 3.3. Up to 16K H100 GPUs; BF16 MFU of 38–43 percent; a 54-day snapshot with 466 job interruptions (47 planned, 419 unexpected, about 78 percent of those attributed to confirmed or suspected hardware issues, GPU issues 58.7 percent); more than 90 percent effective training time; power swings on the order of tens of megawatts. One organization's run, not a failure-rate forecast. The per-interruption bound in the text is the author's arithmetic and assumes the snapshot matched the run-level 90 percent.

[^ch10_google_goodput]: Vaibhav Singh and Daniel Herrington, Google Cloud, [“Goodput metric as measure of ML productivity”](https://cloud.google.com/blog/products/ai-machine-learning/goodput-metric-as-measure-of-ml-productivity), April 10, 2024. Vendor framing of scheduling, runtime and program goodput for training, with a recommendation to reserve resources and keep hot spares.

[^ch10_mlperf]: MLCommons, [MLPerf Training](https://mlcommons.org/benchmarks/training/) and [MLPerf Storage](https://mlcommons.org/benchmarks/storage/), checked October 3, 2026. Results are vendor submissions under benchmark conditions; version differences matter and are documented per release.

[^ch10_ndif]: NDIF (National Deep Inference Fabric), [ndif.us](https://ndif.us), accessed October 14, 2026, and NNsight, [“Remote Execution”](https://nnsight.net/features/15_remote_execution/), accessed October 14, 2026. Free account registration; models are served on shared GPU pods (NCSA Delta, including H200 nodes) for research use; each request carries a one-hour time limit and the fairness policy is described as still evolving; remote requests run only against models currently deployed on the service, so check the status page before submitting. A research service's terms, not a commercial product; commercial terms should be verified before any production use.

[^ch10_runpod]: Runpod, [“Connection options”](https://docs.runpod.io/pods/connect-to-a-pod) and [“Pricing”](https://docs.runpod.io/pods/pricing), accessed October 14, 2026. Pods are billed by the second for compute and storage with no ingress or egress fees; a default spend limit of $80 per hour across all resources applies to new accounts, and account balances reaching $0 stop the pods. Vendor terms; verify current rates in the deployment console.

[^ch10_modal]: Modal, [“GPU acceleration”](https://modal.com/docs/guide/gpu) and [“Pricing”](https://modal.com/pricing), accessed October 14, 2026. GPU types from T4 through B300, up to eight per container; billing is per second for GPU, CPU and memory, with no charge for idle resources. Vendor documentation and list pricing; regional selection and non-preemptible execution carry multipliers of 1.15–1.75x and 3x respectively.

[^ch10_gpurate]: Modal's published rate of $0.001097 per second for an H100 equals $3.95 per hour (0.001097 × 3,600); Runpod lists H100 rates from about $2.89 (PCIe, Secure Cloud) to $3.49 (SXM, Secure Cloud) per hour. Rates read October 14, 2026 from each vendor's published pages and third-party comparisons of them; rental prices change frequently, which is the reason this book quotes them only with dates.

[^ch10_h100price]: Runpod, [“NVIDIA H100 Price”](https://www.runpod.io/articles/guides/nvidia-h100), accessed October 14, 2026, for authorized-reseller pricing of approximately $25,000–$30,000 for a standalone H100 PCIe card. Reseller market estimates, not a quotation; Chapter 2 carries the buy-versus-rent arithmetic and its commitment terms.

[^ch10_aws]: Amazon Web Services, [“Capacity Blocks for ML”](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-capacity-blocks.html), checked October 4, 2026, for instance limits, start window, placement, cancellation and termination times; [“Find and purchase Capacity Blocks”](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/capacity-blocks-purchase.html) and [“Capacity Blocks pricing and billing”](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/capacity-blocks-pricing-billing.html), checked October 3, 2026, for durations and pricing. Vendor terms for supported instance types; availability and 64-instance blocks vary by type and Region.

[^ch10_azure_quota]: Microsoft, “Check vCPU quotas,” https://learn.microsoft.com/en-us/azure/virtual-machines/quotas, checked September 30, 2026. Regional and VM-family quota checks are separate from available infrastructure.

[^ch10_azure_cli]: Microsoft Learn, [“az vm” command reference](https://learn.microsoft.com/en-us/cli/azure/vm), entries for `az vm list-skus` and `az vm list-usage`, checked October 3, 2026. `list-skus` applies subscription-level restrictions; `--all` includes sizes not available to the subscription, and `--size` accepts a partial name.

[^ch10_azure_reservation]: Microsoft, “On-demand capacity reservation,” https://learn.microsoft.com/en-us/azure/virtual-machines/capacity-reservation-overview, checked October 4, 2026. Supply reservation versus Reserved Instance discount, acceptance conditions and supported and excluded VM families. Recheck support for the specific SKU and location when procuring.

[^ch10_foil]: Furukawa Electric, [“Expansion of Supply Capacity for HVLP 4 Copper Foil Used in High-Frequency Circuit Boards for AI Servers”](https://www.furukawaelectric.com/en/release/2026/comp_20261109.html), November 9, 2026. Manufacturer’s account of demand and planned production capacity for its HVLP 4 foil, without an estimate of finished server deliveries.

[^ch10_amazon_life]: Amazon.com, Inc., [Form 10-K for the fiscal year ended December 31, 2024](https://www.sec.gov/Archives/edgar/data/1018724/000101872425000004/amzn-20241231.htm), filed February 2025, critical accounting estimates. Useful-life changes effective January 1, 2024 (five to six years) and January 1, 2025 (six to five years for a subset), early retirements with about $920 million of accelerated depreciation and related charges in the fourth quarter of 2024, and the stated reason. One company's accounting estimates, not a forecast for any other fleet.
