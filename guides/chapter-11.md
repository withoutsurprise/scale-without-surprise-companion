# Chapter 11 · Evaluating emerging hardware

Use the record to decide whether to pay for a research run, buy capacity for a workload, or leave the decision open. Supplier reports and quoted terms describe the dates in the sources.

## Price research access

A quantum-service catalog sells classical computing too. Amazon Braket lists state-vector, density-matrix and tensor-network simulators alongside access to quantum processing units, or QPUs.[^ch11_braket] Simulation is legitimate development work that belongs in the classical capacity forecast.

Real QPU access is charged by device, by task, by repeated circuit execution, called a shot, and by reserved time.[^ch11_braket] A shot on one device is not necessarily comparable with a shot on another, because the circuit, error behavior and repetitions needed for a useful estimate differ.

On Azure Quantum each provider sets its own pricing, from charges per circuit operation and shot to charges for execution time, with Azure infrastructure billed separately.[^ch11_azure_quantum] The experiment record should therefore name the provider, target, pricing plan and circuit rather than report only “quantum usage.”

Take a small run of 2,000 shots. At $0.30 per task and $0.01 per shot, one task costs $0.30 + 2,000 × $0.01 = **$20.30** before classical preparation, retries and any other charges. Those numbers come from Amazon Braket's published rates for QuEra's Aquila. The task charge is the same across Braket's listed QPUs, but the per-shot prices range from $0.000425 to $0.08.[^ch11_braket]

## Write the comparison

1. **Quality**: results that meet the workload's accuracy, latency or answer-quality requirement.
2. **Boundary**: a figure that says whether it covers one operation, a chip, a card or the complete system.
3. **Comparison**: a current measurement against the best conventional alternative, which keeps improving.
4. **Supply**: a price, a delivery date, supported software and a repair process.
5. **Obligations**: supplier concentration, contract terms and an affordable exit.

| Entry and owner | Evidence to keep | Decision it could change |
|---|---|---|
| Quantum experiment (research lead) | Circuit, accuracy, repetitions, classical baseline, access and complete run cost | Whether to fund the next research stage |
| Emerging accelerator or priced specialist service (platform owner) | Quality and latency on a representative workload, full-system power, price and terms, supported software | Whether to pay for a comparison or procure for a named workload |
| New memory or interconnect (hardware specialists) | Supported configuration, measured bottleneck, placement and failure behavior | Whether the next pool should use it |
| Cryptographic migration (Security, with capacity) | Required algorithm and stack, interoperability results, measured resource impact, deadline | When to fund rollout capacity |

## Catalog alternatives

| Candidate | Test or verify |
|---|---|
| RISC-V | Compare a supported implementation and its software with the current processor.[^ch11_riscv] |
| DPUs and smart NICs | Compare performance of the complete instance within network and storage limits.[^ch11_dpu] |
| CXL | Confirm topology, pooling or expansion behavior, bandwidth, and latency.[^ch11_memory] |
| Arm | Compare licenses, application compatibility, and measured performance. Include the full physical core per Cobalt 100 vCPU.[^ch11_arm][^ch11_cobalt] |

## Emerging architectures

| Candidate | Starting evidence | Compare next |
|---|---|---|
| Neuromorphic sensors and processors | Intel reports 1,152 Loihi 2 processors and about 1.15 billion neurons for Hala Point at a stated maximum of 2,600 W. Manchester’s SpiNNaker uses over one million Arm cores. Sparxity claims eighteenfold GPU-relative efficiency. Prophesee, SynSense, BrainChip, and Innatera offer devices for processing sparse events.[^ch11_loihi][^ch11_spinnaker][^ch11_prophesee][^ch11_synsense][^ch11_brainchip][^ch11_innatera] | Measure complete camera or sensor energy at the same accuracy and input conditions, including data conversion. |
| Photonic links | Distinguish Lightmatter Passage, Ayar Labs in-package links, and memory links from Celestial AI and Lightelligence. Salience and Black Semiconductor have development projects. Volantis described plans for 2027. Avicena reported evaluation-kit shipments in August 2026. Lumilens reports shipping pluggable transceivers in volume. NTT Innovative Devices leads a manufacturing program for chiplets.[^ch11_photonic][^ch11_ayarlabs][^ch11_celestial][^ch11_lightelligence][^ch11_salience][^ch11_volantis][^ch11_avicena][^ch11_lumilens][^ch11_ntt] | Compare bandwidth, latency, energy per bit, repair and supply with the specific link being replaced. |
| Optical computation | Q.ANT measured its second-generation device against its first and opened a pilot with IONOS in November 2026.[^ch11_opticalcompute][^ch11_qant] | Compare against the conventional processor at the full-system boundary, including conversion and control.[^ch11_lightmatter_nature] |
| Analog compute-in-memory | Mythic reports analog operations in flash arrays. Weebit Nano reports embedded storage qualification on DB HiTek’s 130-nanometer process with a further 12–18 months possible for a customer design to qualify. Its 32 × 32 cell arithmetic array is a research kit.[^ch11_mythic][^ch11_weebit] | Check quality at deployed precision and temperature, including conversion and calibration. |
| Thermodynamic sampling | Normal Computing reported CN101 tape-out in August 2025 and invites Kelvin capacity reservations. Extropic signed a nonbinding research-funding letter of intent in July 2026 and advertised early hardware access in 2027.[^ch11_normal][^ch11_normal_kelvin][^ch11_extropic][^ch11_extropic_hw] | Quote and test a complete workload whose useful result depends on random sampling. |
| Reversible computing | Vaire’s 22 nm Ice River test chip reported about 71 percent of conventional energy dissipation for a shift register and about 56 percent for a capacitor array.[^ch11_landauer][^ch11_vaire] | Check a named workload including resonator losses. |
| Quantum annealing | The dated AWS Marketplace listing offered twelve months of D-Wave Leap for $70,000, non-cancellable and non-refundable. D-Wave opened a separate gate-model simulator beta in October 2026 and extended its foundry agreement with IonQ-owned SkyWater.[^ch11_dwave][^ch11_dwave_gate][^ch11_skywater] | Compare the optimization result with a conventional solver and include the classical part of the hybrid bill. |
| Wafer-scale | Cerebras connects across ordinary lithography fields and routes around manufacturing defects. The CS-4 combines three wafer-scale processors. The CS-3 uses a full 42U rack, weighs 800 kg, and calls for 34 kW of provisioned power plus facility water or liquid-to-air cooling. OpenAI announced an agreement for up to 750 MW through 2028.[^ch11_reticle][^ch11_cerebras][^ch11_cs4][^ch11_nexus][^ch11_cerebras_cs3][^ch11_openai] | Check the exact processor mix for prompt processing and generation, external memory, replacement modules, and facility commitments.[^ch11_cerebras_disagg][^ch11_cerebras_nvidia] |

## Where to look next

These links go to the sources for the products and tools discussed here. Use them to find a price, test a workload or see what a supplier is claiming as evidence. Links checked December 7, 2026.[^ch11_links]

**Quantum services**

- [Amazon Braket](https://aws.amazon.com/braket/): simulators and QPU access from several providers.
- [Azure Quantum](https://azure.microsoft.com/en-us/products/quantum): providers with their own pricing plans.
- [IBM Quantum](https://www.ibm.com/quantum): hardware and the roadmap to Starling.
- [Quantinuum](https://www.quantinuum.com/): trapped-ion systems, available directly and through Azure Quantum.

**Open-source projects**

- [Qiskit](https://github.com/Qiskit/qiskit): IBM's quantum development kit and simulators.
- [Cirq](https://quantumai.google/cirq): Google's Python framework for quantum circuits.
- [PennyLane](https://pennylane.ai): Xanadu's hybrid quantum-classical library.
- [Strawberry Fields](https://strawberryfields.ai): Xanadu's photonic quantum library.
- [Quantum Development Kit (Q#)](https://github.com/microsoft/qsharp): Microsoft's toolchain, including the resource estimator.
- [Lava](https://github.com/lava-nc/lava): Intel's neuromorphic framework.

**Post-quantum cryptography**

- [NIST Post-Quantum Cryptography project](https://csrc.nist.gov/projects/post-quantum-cryptography): the ML-KEM, ML-DSA and SLH-DSA standards and migration guidance.
- [Open Quantum Safe project](https://openquantumsafe.org/): the [liboqs](https://github.com/open-quantum-safe/liboqs) library and other prototypes, for testing rather than production.

**Research neuromorphic systems**

- [Intel Hala Point and Loihi 2](https://www.intel.com/content/www/us/en/newsroom/news/intel-builds-worlds-largest-neuromorphic-system.html): the 1.15-billion-neuron research system.
- [SpiNNaker at Manchester](https://www.scieng.manchester.ac.uk/tomorrowlabs/spinnaker/): the million-core platform, with the open-source [sPyNNaker toolchain](https://github.com/SpiNNakerManchester/sPyNNaker).
- [Sparxity](https://sparxity.ai/) (formerly SpiNNcloud): sparse-native computing systems built on SpiNNaker2.

**Commercial neuromorphic products**

- [BrainChip](https://brainchip.com/): the Akida processor, as chips and licensed IP.
- [SynSense](https://www.synsense.ai/): the Speck sensor-and-processor chip.
- [Innatera](https://www.innatera.com/): the Pulsar neuromorphic microcontroller.
- [Prophesee](https://www.prophesee.ai/): Metavision event-based sensors.

**Photonic interconnect and computing**

- [Lightmatter](https://lightmatter.co/products/passage/): Passage photonic interconnect.
- [Ayar Labs](https://ayarlabs.com/): in-package optical I/O chiplets and light sources.
- [Celestial AI](https://www.celestial.ai/): the Photonic Fabric, now part of Marvell.
- [Lightelligence](https://www.lightelligence.ai/): Photowave optical links and optical-computing boards.
- [Q.ANT](https://qant.com/): photonic co-processors.
- [Salience Labs](https://www.saliencelabs.ai/): photonic optical circuit switches.
- [Black Semiconductor](https://www.blacksemi.com/): graphene-based photonic chip-to-chip links.
- [Volantis](https://volantissemi.ai/): chip-to-memory photonic interconnect for AI inference systems.
- [Avicena](https://avicena.tech/): laser-free microLED optical interconnects.
- [Lumilens](https://lumilens.com/): scale-up and scale-out optical interconnects for AI data centers.
- [NTT Innovative Devices](https://www.ntt-innovative-devices.com/en/): optical chiplet manufacturing and photonics-electronics convergence devices.

**Thermodynamic, reversible and annealing hardware**

- [Normal Computing](https://www.normalcomputing.com/): the CN101 thermodynamic chip.
- [Extropic](https://extropic.ai/): thermodynamic sampling units.
- [Vaire Computing](https://vaire.co/): reversible computing test chips.
- [D-Wave](https://www.dwavequantum.com/): quantum annealing systems and the [Leap](https://cloud.dwavesys.com/leap/) cloud service.

**Other emerging hardware and interconnect**

- [Mythic](https://www.mythic.ai/technology/): analog compute-in-memory in flash arrays.
- [Weebit Nano](https://www.weebit-nano.com/): embedded ReRAM for foundries and chipmakers.
- [Cerebras](https://www.cerebras.ai/chip): wafer-scale processors and an inference service.
- [RISC-V International](https://riscv.org/about/): the open instruction-set specification.
- [Compute Express Link Consortium](https://computeexpresslink.org): coherent-interconnect specifications.

[^ch11_braket]: Amazon Web Services, Amazon Braket pricing, https://aws.amazon.com/braket/pricing/, checked December 7, 2026. Simulator and QPU charging structures. On the checked date the published per-task fee was $0.30 on all listed QPUs — AQT, IonQ, IQM, QuEra and Rigetti devices — and per-shot prices ranged from $0.000425 (Rigetti Cepheus) to $0.08 (IonQ Forte), with QuEra's Aquila at $0.01 — the pair used in the text's calculation; hourly reservation rates were also published, from $2,500 (Aquila) to $7,000 (Forte). The rates matched the November 30, 2026 check. Prices are the provider's published list at a point in time and must be re-checked when budgeting an experiment.

[^ch11_azure_quantum]: Microsoft, “Pricing plans for Azure Quantum providers,” https://learn.microsoft.com/en-us/azure/quantum/pricing, checked December 7, 2026. Provider-specific operation/shot and execution-time charging, plus infrastructure charges; on the checked date the page listed IonQ (a token-based plan), Pasqal and Rigetti (job execution time) and Quantinuum (per operation and shot, with monthly subscription plans). Confirm the current plan in the workspace before funding an experiment; no common rate or performance equivalence is inferred.

[^ch11_riscv]: RISC-V International, “About RISC-V,” https://riscv.org/about/. Open instruction-set architecture; implementation and operating economics remain product-specific.

[^ch11_dpu]: Amazon Web Services, “AWS Nitro System,” https://aws.amazon.com/ec2/nitro/. Describes offloading infrastructure functions from the main processors; no cross-generation performance result is inferred.

[^ch11_memory]: CXL Consortium, “About CXL,” https://computeexpresslink.org/about-cxl/. Coherent connectivity, memory expansion and pooling capabilities; deployed products support particular subsets and topologies.

[^ch11_arm]: Amazon Web Services, “AWS Graviton Processors,” https://aws.amazon.com/ec2/graviton/. Provider-designed Arm processors; product claims require workload validation.

[^ch11_cobalt]: Microsoft, “Azure Cobalt processor-based Virtual Machines,” https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/cobalt-overview, checked October 3, 2026. Cobalt 100 architecture and physical-core-per-vCPU allocation; workload performance requires measurement.

[^ch11_loihi]: Intel, “Intel Builds World's Largest Neuromorphic System to Enable More Sustainable AI,” April 2024, https://www.intel.com/content/www/us/en/newsroom/news/intel-builds-worlds-largest-neuromorphic-system.html. Hala Point specifications and research purpose; energy comparisons need matched tasks and full-system boundaries.

[^ch11_spinnaker]: University of Manchester, "SpiNNaker — Tomorrow's computing today," https://www.scieng.manchester.ac.uk/tomorrowlabs/spinnaker/; SpiNNaker2 architecture overview, https://arxiv.org/abs/2401.04491; TU Dresden, “Milestone for energy-efficient AI systems: TUD launches SpiNNcloud supercomputer,” April 2025, https://tu-dresden.de/tu-dresden/newsportal/news/milestone-for-energy-efficient-ai-systems-tud-launches-spinncloud-supercomputer, for the 35,000-chip system and the spin-off; SpiNNcloud, https://spinncloud.com/, checked October 3, 2026, for the eighteenfold GPU figure, a vendor claim. In October 2026 the spin-off rebranded as Sparxity, https://sparxity.ai/, describing full-stack sparse-native computing systems and announcing a rack-scale installation, JUBIS, at the Jülich Supercomputing Centre, https://www.hpcwire.com/off-the-wire/spinncloud-rebrands-as-sparxity-as-it-deploys-new-system-at-julich/. The rebrand, the installation and the JUBIS efficiency and speed figures are the company's claims. In November 2026 the company closed a Series A round bringing its total funding to $90 million, led by the ICM HPQC Fund with Lockheed Martin Ventures and GlobalFoundries among the participants, https://www.sparxity.ai/blog/sparxity-closes-series-a-total-funding-90m — the funding amounts are the company's announcement.

[^ch11_prophesee]: Prophesee, "Metavision event-based sensors," https://www.prophesee.ai/event-based-sensors. Vendor description of event-driven imaging; data-reduction ratios are workload-dependent.

[^ch11_synsense]: SynSense, "Speck: Event-Driven Neuromorphic Vision SoC," https://www.synsense.ai/products/speck-2. Vendor description of an integrated sensor-processor chip; vendor power claims apply to stated operating modes.

[^ch11_brainchip]: BrainChip, "Akida Neuromorphic Processor," https://brainchip.com/ip. Vendor description of a commercially licensed event-based processor; energy and accuracy claims require workload measurement.

[^ch11_innatera]: Innatera, "Pulsar," https://www.innatera.com/product. Vendor description of a spiking microcontroller combining SNN, CNN and RISC-V elements.

[^ch11_photonic]: Lightmatter, “Passage,” https://lightmatter.co/products/passage/. Vendor description of photonic interconnect; does not establish all-optical general computation.

[^ch11_ayarlabs]: Ayar Labs, "TeraPHY optical I/O chiplet," https://ayarlabs.com/products. Vendor description of in-package optical interconnect; bandwidth, latency and power figures are vendor claims requiring system measurement. In 2026 the company reported its funding expanded to a $650 million total, https://ayarlabs.com/news/ayar-labs-expands-2026-funding-to-650-million/, and joined NVIDIA's NVLink Fusion ecosystem for co-packaged optics, https://ayarlabs.com/news/ayar-labs-joins-nvidia-nvlink-fusion-ecosystem-to-bring-co-packaged-optics-to-rack-scale-ai-infrastructure/. Funding and ecosystem membership are not workload measurements.

[^ch11_celestial]: Marvell, "Marvell Completes Acquisition of Celestial AI," February 2, 2026, https://investor.marvell.com/news-events/press-releases/detail/1005/marvell-completes-acquisition-of-celestial-ai. Ownership of the Photonic Fabric technology; performance claims are vendor claims. Marvell and Penguin Solutions, "Marvell and Penguin Solutions Collaborate to Address Data Center AI Memory and Accelerate Inference at Scale," November 16, 2026, https://www.marvell.com/company/newsroom/marvell-penguin-solutions-data-center-ai-memory-inference.html, apply the acquired technology to a photonic memory fabric for shared DRAM and HBM across hosts; the collaboration's module and appliance figures are vendor claims, pre-silicon.

[^ch11_lightelligence]: Lightelligence, https://www.lightelligence.ai/, checked October 3, 2026. Vendor descriptions of Photowave optical hardware for PCIe and CXL memory disaggregation and of its optical-computing boards.

[^ch11_salience]: Salience Labs, https://www.saliencelabs.ai/, and Tower Semiconductor manufacturing partnership, February 2026, https://towersemi.com/2026/02/25/02252026; Black Semiconductor, https://www.blacksemi.com/, checked October 3, 2026, for graphene photonics integrated on electronic chips, with a pilot fab under construction. Vendor descriptions of products in development. Salience Labs announced a $125 million Series B funding round on October 14, 2026, https://www.saliencelabs.ai/salience-labs-125-million-series-b-funding/, and demonstrated a 64-port all-optical circuit switch at the ECOC exhibition in September 2026, https://www.saliencelabs.ai/salience-labs-showcases-64-port-all-optical-circuit-switch-at-ecoc-2026/.

[^ch11_volantis]: PR Newswire, "Volantis Raises $88M Series A to Demolish the AI Memory Wall With Photonics," October 1, 2026, https://www.prnewswire.com/news-releases/volantis-raises-88m-series-a-to-demolish-the-ai-memory-wall-with-photonics-302895940.html; company site, https://volantissemi.ai/, checked October 19, 2026. Vendor descriptions: a photonic interconnect designed to connect compute chips to memory, built on micro-VCSEL light sources, with efficiency and capacity claims the company has not yet measured on a customer workload and first integrated inference engines planned for 2027.

[^ch11_avicena]: Avicena, "Avicena Raises $100 Million Series C to Accelerate Commercialization of microLED Optical Interconnects for AI Infrastructure," November 24, 2026, https://avicena.tech/avicena-raises-100-million-series-c-to-accelerate-commercialization-of-microled-optical-interconnects-for-ai-infrastructure/. Vendor announcement: the laser-free LightBundle platform pairs dense microLED transmitters with silicon photodetectors and multicore fiber for links inside and between packages; the release reports one-terabit-per-second evaluation kits shipping since August 2026, a connectorized version announced in September, and a first product planned for 2027. Funding, evaluation kits and the product date are the company's own milestones, not workload measurements.

[^ch11_lumilens]: Lumilens, "Lumilens Emerges from Stealth with More Than $900 Million in Funding to Break AI's Connectivity Constraint," August 6, 2026, https://lumilens.com/news-insights/lumilens-emerges-with-900m-in-funding. Vendor announcement: more than $700 million in Series C financing, total funding over $900 million at a stated $5.51 billion valuation, and commercial shipment of pluggable 800G and 1.6T optical transceivers into one hyperscaler's production data centers under what the company describes as a multi-billion-dollar customer agreement, with near-package and co-packaged optics for scale-up networks on its roadmap. The customer's identity, the order values and the product status are the company's own account.

[^ch11_ntt]: NTT, NTT Innovative Devices, Japan Semiconductor, Furukawa Electric and Shinko Electric Industries, "Accelerating Development of Mass-Production Technologies for Photonics-Electronics Convergence Devices to Support Next-Generation AI Computing," October 20, 2026, https://www.ntt-innovative-devices.com/en/news/2026/10/nedo.html. A four-company joint R&D proposal led by NTT Innovative Devices, with NTT as advisor, selected under NEDO's Post-5G infrastructure and advanced-semiconductor manufacturing program to develop mass-production technologies for optical chiplets, targeting more than a tenfold increase in manufacturing productivity over research-stage processes and a pilot production line for future commercial manufacturing. A government-funded development program, not a product or a price.

[^ch11_opticalcompute]: Yichen Shen and colleagues, “Deep learning with coherent nanophotonic circuits,” *Nature Photonics* 11, 441–446, 2017, https://www.nature.com/articles/nphoton.2017.93. Experimental programmable photonic processor; the chapter makes no whole-system efficiency claim.

[^ch11_qant]: Q.ANT, "Native Processing Server," https://qant.com/, and the company's report of second-generation photonic processor deployments at the Leibniz Supercomputing Centre, March 17, 2026, https://qant.com/press-releases/higher-performance-less-energy-q-ant-deploys-second-generation-photonic-processors-at-supercomputing-center-lrz; DatacenterDynamics, March 18, 2026, https://www.datacenterdynamics.com/en/news/photonic-chip-company-qant-deploys-second-gen-photonic-processors-at-germanys-lrz/, for the 2018 TRUMPF spin-off. Q.ANT and IONOS, "Q.ANT and IONOS Launch Photonic Computing Pilot," November 9, 2026, https://qant.com/news/ and https://qant.com/ionos-pilot/: selected developers run their own workloads on physical second-generation photonic processors through IONOS bare-metal servers hosted in Germany, following the open-source SDK released in September 2026. Vendor descriptions of a thin-film lithium-niobate photonic processor; efficiency claims are vendor claims and require end-to-end comparison.

[^ch11_lightmatter_nature]: Sufi R. Ahmed and colleagues (Lightmatter), “Universal photonic artificial intelligence acceleration,” *Nature* 640, 368–374, April 9, 2025, https://www.nature.com/articles/s41586-025-08854-x. Supplementary Information, Table S4 and text: 262 TOPS/W for the tensor core's encoding energy alone; 0.81 TOPS/W average and 1.75 at peak for the complete processor, against 0.42 to 1.41 for five NVIDIA GPUs. The ratio 262 ÷ 0.81 ≈ 323 is calculated here.

[^ch11_mythic]: Mythic, “How it Works,” https://www.mythic.ai/technology/, and “Vanguard,” https://www.mythic.ai/vanguard, checked October 3, 2026, for its flash-based analog die with 4,096 converters and digital control die. Vendor claims; efficiency and quality must be evaluated on the intended workload.

[^ch11_weebit]: Weebit Nano, “Weebit Nano expands licensing agreements with key customers; three customer chip designs taped-out to-date,” July 31, 2026, https://www.weebit-nano.com/news/press-releases/weebit-nano-expands-licensing-agreements-with-key-customers-three-customer-chip-designs-taped-out-to-date/, and “Weebit Nano reports on 2025 targets achievement,” January 2026, https://www.weebit-nano.com/news/press-releases/weebit-nano-reports-on-2025-targets-achievement/. Company announcements of tape-outs, the qualification estimate, DB HiTek qualification and licensees. Weebit's ReRAM was also fully qualified for SkyWater Technology's 130 nm S130 process in June 2023, https://www.weebit-nano.com/news/press-releases/weebit-nanos-reram-ip-now-fully-qualified-in-skywater-technologys-s130-process/. In November 2026 Weebit launched the Matrix In-Memory Compute Research Program, supplying qualified researchers with an evaluation or quick-start package built on a 32 × 32 crossbar array designed for multiply-accumulate and spiking-network experiments, https://www.weebit-nano.com/news/press-releases/weebit-nano-launches-weebit-matrix-in-memory-compute-research-program/ — a research kit, not a product; the release relays one evaluator's projection of roughly eighty-fold lower power than a GPU implementation for an inference workload, a vendor-relayed claim, not a published measurement.

[^ch11_normal]: Normal Computing, "Normal Computing Announces Tape-Out of World's First Thermodynamic Computing Chip," August 12, 2025, https://www.normalcomputing.com/blog/normal-computing-announces-tape-out-of-worlds-first-thermodynamic-computing-chip, including the CN201 and CN301 roadmap; experimental system in Nature Communications, https://www.nature.com/articles/s41467-025-59011-x. A tape-out is a fabrication milestone, not a product; the claim to be first and the efficiency targets are vendor claims.

[^ch11_normal_kelvin]: Normal Computing, "Inference Systems," https://www.normalcomputing.com/inference-systems, checked November 23, 2026. Vendor product pages for Kelvin inference servers and rack-scale systems built on the company's thermodynamic compute-in-memory architecture, offered for capacity reservation, with no published prices, delivery dates or workload measurements.

[^ch11_extropic]: Extropic, "Extropic Signs $75 Million Letter of Intent with U.S. Department of Commerce to Scale and Onshore Thermodynamic Computing," July 29, 2026, https://extropic.ai/writing/thermodynamic-computing-chips-in-america. The release states that the letter is non-binding and that funding depends on definitive agreements and milestones. Performance claims are vendor claims.

[^ch11_extropic_hw]: Extropic, "Hardware," https://extropic.ai/hardware, checked October 19, 2026. Vendor descriptions: X0, a silicon prototype (first quarter 2025), and XTR-0, an experimental research platform (third quarter 2025); Z1 Stick, an M.2 module carrying over half a million probabilistic bits, and Z1 Card, a PCIe card carrying over four million, both listed as early access 2027. Product status is the company's own account; no workload measurements are published.

[^ch11_landauer]: Dina Genkina, “Reversible Computing Escapes the Lab,” *IEEE Spectrum*, January 2, 2025, updated May 22, 2025, https://spectrum.ieee.org/reversible-computing. Landauer's limit, adiabatic switching and resonant recovery; CMOS uses more than a thousand times the minimum energy per erased bit.

[^ch11_vaire]: EE Times, “Vaire Demos Energy Recovery With Reversible Computing Test Chip,” 2025, corrected September 4, 2025, https://www.eetimes.com/vaire-demos-energy-recovery-with-reversible-computing-test-chip/, reporting recovery factors of 1.77 (capacitor array) and 1.41 (shift register) against square-wave drive; Science News, September 23, 2025, https://www.sciencenews.org/article/computer-chip-reuses-energy; Vaire Computing, https://vaire.co/. Test structures, not a product benchmark.

[^ch11_dwave]: D-Wave, "The Leap Quantum Cloud Service," https://www.dwavequantum.com/solutions-and-products/cloud-platform; SLA announcement, October 3, 2024, https://www.dwavequantum.com/company/newsroom/press-release/d-wave-introduces-service-level-agreements-for-leap-quantum-cloud-customers-in-production; AWS Marketplace listing, https://aws.amazon.com/marketplace/pp/prodview-swm25ss53l2ss, checked October 26, 2026, where private offers are also available. The availability figure is the vendor's monitoring data; the announcement does not publish the SLA's terms.

[^ch11_dwave_gate]: D-Wave, “D-Wave Launches Gate-Model Simulator Beta Program, Advancing Error-Aware Programming Capabilities,” October 1, 2026, https://www.dwavequantum.com/company/newsroom/press-release/d-wave-launches-gate-model-simulator-beta-program-advancing-error-aware-programming-capabilities. Vendor announcement of a simulator beta accessed through Leap and the Ocean SDK; names BBVA, FirstQFM, Florida Atlantic University and the Jülich Supercomputing Centre as beta participants, and cites peer-reviewed validation of the dual-rail architecture's two-qubit entangling gate in *Nature*. The dual-platform framing and the error-correction efficiency claims are vendor claims; the gate-model systems are forward-looking.

[^ch11_skywater]: D-Wave and SkyWater, "SkyWater and D-Wave Extend Quantum Manufacturing Collaboration Through Multi-Year Agreement," October 13, 2026, https://www.dwavequantum.com/company/newsroom/press-release/skywater-and-d-wave-extend-quantum-manufacturing-collaboration-through-multi-year-agreement: a multi-year extension of a Minnesota-fab relationship spanning more than a decade, including fabrication of Advantage2 processors. IonQ announced an agreement to buy SkyWater in January 2026, https://www.wsj.com/business/deals/quantum-computing-company-ionq-to-buy-chip-maker-skywater-for-1-8-billion-08916998, completed the acquisition on July 31, 2026, https://www.ionq.com/news/ionq-completes-acquisition-of-skywater-technology, and describes SkyWater as part of IonQ's chip design, fabrication and packaging capabilities; it also completed the acquisition of photonics manufacturer Nexus Photonics in September 2026, https://ionq.com/news/ionq-completes-acquisition-of-nexus-photonics-securing-scalable-manufacturing-for-quantum-systems; it announced the acquisition of cybersecurity firm Elisity in October 2026 and completed the all-stock deal on November 4, 2026 at a stated $1.15 billion, https://www.ionq.com/news/ionq-completes-acquisition-of-elisity-extending-quantum-security-for-enterprises-and-government. Company announcements; both D-Wave and SkyWater describe the manufacturing collaboration as continuing.

[^ch11_reticle]: ASML, “TWINSCAN NXT:1965Ci,” https://www.asml.com/en/products/duv-lithography-systems/twinscan-nxt-1965ci. Documents a 26 × 33 mm full exposure field; field size varies with lithography system.

[^ch11_cerebras]: Cerebras, wafer-scale chip and systems description, https://www.cerebras.ai/chip, and inference service, https://www.cerebras.ai/inference. Commercial vendor descriptions; no universal performance or economic advantage is inferred.

[^ch11_cs4]: Cerebras, “Cerebras Unveils CS-4: Up to 30 Times Faster than GPU-based Solutions,” August 18, 2026, https://investors.cerebras.ai/news-releases/news-release-details/cerebras-unveils-cs-4-30-times-faster-gpu-based-solutions. Vendor announcement of a rack-scale system built from three Wafer-Scale Engine 3 Turbo processors; the speed and throughput-per-watt comparisons are vendor benchmarking claims requiring workload measurement. The CS-3 facility figures quoted in the text describe the prior-generation datasheet.

[^ch11_nexus]: Cerebras, "Ultrafast Frontier Inference | Cerebras Hot Chips 2026," August 27, 2026, https://www.cerebras.ai/blog/ultrafast-frontier-inference-cerebras-deep-dive-at-hot-chips-2026. Vendor account of the Nexus rack platform — modular compute modules, each carrying a wafer-scale engine with dedicated power, cooling and I/O, so future engines can replace the present ones without exchanging the rack — and a roadmap beyond it: a CS-5 with a next-generation wafer targeted for 2027 and a CS-6 designed to integrate 3D-stacked DRAM with the wafer-scale logic because the wafer already fills the available area. All dates and performance targets are the company's own; the post carries an explicit forward-looking-statements notice.

[^ch11_cerebras_cs3]: Cerebras, Wafer-Scale Cluster datasheet (CS-3 system), https://www.cerebras.ai/product-cluster, checked October 3, 2026. Per node, a CS-3 listed with supporting servers and switches: 42U rack, 800 kg, 34 kW provisioned, facility water or liquid-to-air cooling. Cerebras described the CS-3 alone as 15U and up to 23 kW in 2024, https://www.cerebras.ai/blog/cerebras-cs-3-vs-nvidia-b200-2024-ai-accelerators-compared, and lists it at 16U today, https://www.cerebras.ai/cs3; confirm the purchased configuration's requirements.

[^ch11_openai]: OpenAI, “OpenAI partners with Cerebras,” January 14, 2026, https://openai.com/index/cerebras-partnership, announcing 750 megawatts of Cerebras systems for OpenAI's platform in tranches through 2028; CNBC reported the arrangement as worth more than $10 billion, attributing the figure to people close to the companies, https://www.cnbc.com/2026/01/14/cerebras-scores-openai-deal-worth-over-10-billion.html. Cerebras, “Cerebras Powers Ultrafast Mode for OpenAI's GPT-5.6 Sol,” August 13, 2026, https://investors.cerebras.ai/news-releases/news-release-details/cerebras-powers-ultrafast-mode-openais-gpt-56-sol, describing a limited-preview service tier running at a claimed 750 output tokens per second. Partner and vendor announcements: the deployment schedule and performance figures are the parties' claims, to be re-verified as tranches and tiers reach general availability.

[^ch11_cerebras_disagg]: Cerebras, "Cerebras Launches Disaggregated Inference," November 17, 2026, https://www.cerebras.ai/blog/cerebras-launches-disaggregated-inference. Vendor announcement: AMD Instinct processors handle prompt processing and CS-3 systems handle response generation in a production deployment on the company's inference cloud, reported as five times the throughput per megawatt of a CS-3-only configuration at unchanged token-generation speed, measured on one shared GPT-OSS-120B endpoint, with early access for named infrastructure partners. The fivefold figure and the partner list are the company's claims about its own deployment.

[^ch11_cerebras_nvidia]: NVIDIA, "Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference," December 1, 2026, https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference. Vendor announcements of both parties: a multiyear collaboration whose initial deployment pairs NVIDIA GB300 NVL72 racks for prompt processing with Cerebras CS-3 systems for token generation, coordinated by the open-source NVIDIA Dynamo inference framework, with Cerebras KVPortal moving key-value cache between the systems; the companies say the solution will be available in Cerebras Cloud in 2026 and that the 2027 roadmap extends the design to NVIDIA Vera Rubin NVL72 and Cerebras CS-4 and CS-5 systems. Deployment schedules and any throughput claims are the parties' own, to be re-verified as the offering reaches general availability.

[^ch11_links]: Vendor and project pages are each organization's own description of its products; links checked December 7, 2026. A link locates the evidence this chapter asks for; it is not an endorsement or an independent verification of the claims on the page.
