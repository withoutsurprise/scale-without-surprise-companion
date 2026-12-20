# Chapter 24 · Compare a compute renewal

Start with one proposed purchase and the work it needs to complete. The operating plan establishes who will supply usable capacity and when. The price comparison establishes what each agreement costs and which changes in price, volume and payment timing the buyer bears.

## Put offers on the same page

Fill in one column per offer, including the closest independent quote or index that Procurement can obtain for the same period. Keep distinctions that would change the value of the offer.

| Field | Evidence to collect |
|---|---|
| Work and delivery window | Job or service, quantity and work unit, demand range, start and end dates, and the consequence of delay |
| Technical fit | SKU, memory, cluster size, interconnect, throughput at the required quality, region, and allowed data placement |
| Price and timing | Meter, rate, minimum spend or usage, upfront and recurring payments, discounts, transfer charges, and the dates cash is due |
| Delivery promise | Counterparty, amount and location held, activation time, conditions during a shortage, and remedies |
| Flexibility | Cancellation, interruptibility, transfer or resale, notice, approval, substitution terms, and the cost of leaving |
| Readiness | Data movement, credentials, quotas, operating support, test result, and time and cost to start the work |
| Price reference | Index or comparable quote, observation date, products and markets covered, trade versus posted price, and relevant methodology changes |

Summarize the premium for the preferred deal and which right or service it buys. Work out the effect of losing that right in a scenario the business recognizes, such as ending the project early or needing to replace a late delivery. Ask the operators to qualify the alternative before treating its lower quote as available savings.

## Identify the obligation

The examples below describe terms or status checked in October or November 2026. Confirm the dated filing, terms, and actual trading availability when evaluating a deal.

| Instrument | Obligation or exposure | Example from the manuscript research |
|---|---|---|
| Provider spot | Interruptible capacity at a provider-set price | EC2 Spot, operating.[^ch24_spot] |
| Prepaid capacity block | Named capacity in a reserved future window, at the price at booking | AWS Capacity Blocks, operating. Check the timing of the prepayment and which discounts apply.[^ch24_aws] |
| Spending or usage commitment | Discount in return for the contract's spending or usage obligation | Check capacity reservation terms separately, as Chapter 20 describes. |
| Procurement marketplace | Quotes that lead to a contract with the chosen supplier | Compute Exchange, operating according to the marketplace operator.[^ch24_computeexchange] |
| Physical forward | A specific supplier owes future delivery under a bilateral agreement | Compute Exchange offered forwards. OneChronos and Auctionomics had announced a market for bilateral forwards.[^ch24_computeexchange][^ch24_auctionomics] |
| Resale or sublease rights | Permission to transfer unused time under stated conditions | SF Compute described contracts with sublease rights.[^ch24_sfcompute] |
| Prepaid token lot | Settlement of an upfront purchase through future inference use | The New York Token Exchange offered lots of a billion tokens of one grade for 2027. Its refund window was 30 days, with a sole buyer and capped proceeds under its later resale program.[^ch24_nyte_terms] |
| Cash-settled index future | Cash gains or losses against a specified index and settlement period | NYMEX H100 and B200 filings showed approval pending on November 29. ICE published specifications and announced hypothetical daily settlements, while its index partner expected a 2027 launch subject to approval. Nodal and Compute Desk also announced contracts.[^ch24_cftc_extension][^ch24_ice][^ch24_nodal] |
| Perpetual future | Index-price exposure without a fixed expiry under the venue's rules | A third-party aggregator showed trading in H100 perpetuals on seven crypto venues in its October 4 snapshot. Volume was concentrated and outstanding positions were small.[^ch24_perps] |

Ask who owes what when the supplier defaults, the buyer cancels, the specified hardware becomes unavailable, or the index rises. A bilateral physical forward leaves delivery with the counterparty. A clearinghouse supports settlement of an exchange-traded cash future, while delivery requires a separate arrangement.

## Test an index against the bill

Use the actual rate for comparable work, with matched months and geography. Save the version of the index that produced each comparison. Read how the index collects prices, which trades or quotes it excludes, how it standardizes configurations, who can change the inputs, and how it handles later revisions. Silicon Data described a modeled index and separate readings for hyperscaler and neocloud supply. Ornn described an index built from printed transactions. Compute Desk described blended private transactions. The CFTC asked about the effect a provider might have on settlement when an index uses that provider's posted prices.[^ch24_sd_index][^ch24_ice][^ch24_nodal][^ch24_cftc]

To see the effect of a changing basis, use this constructed long-hedge example. The workload needs 512 H100s continuously for April, or 512 × 30 × 24 = 368,640 GPU-hours. The proposed NYMEX H100 unit is 730 GPU-hours. A position of 505 contracts covers 368,650 GPU-hours. The ten-hour difference has little effect in these examples, but keep it or any deliberately smaller coverage in the calculation.[^ch24_nymex]

| April with a $2.80 entry price | Settlement index | Supplier rate | Futures gain per covered hour | Net per purchased hour, rounded |
|---|---:|---:|---:|---:|
| Index rises and basis holds | $3.40 | $3.80 | $0.60 | $3.20 |
| Index rises and supplier rate outpaces it | $3.40 | $4.10 | $0.60 | $3.50 |
| Index falls and basis holds | $2.30 | $2.70 | −$0.50 | $3.20 |

For each row, multiply the supplier rate by purchased hours. Subtract the futures gain per covered hour multiplied by covered hours. Divide by purchased hours for the net unit price. Include fees and the buyer's actual margin and settlement terms in a real comparison. The second row adds about $111,000 to the first (368,640 × $0.30). In the last row, about $184,000 (368,650 × $0.50) may have gone out in variation margin by the time the cheaper supplier invoice arrives. Have Treasury stress the path of cash calls as well as the eventual net cost.[^ch24_hedging]

As another constructed sensitivity, a purchased $3.00 call and a sold $3.60 call cap the gross payout of the resulting spread at $0.60 per covered hour ($3.60 − $3.00), before premiums and fees. If the index reaches $4.20, the index movement above $3.60 adds to the underlying exposure with no further gain from the spread.[^ch24_options] Size any evaluation against dated procurement needs and include a case where the work moves or the planned purchase never happens.

Before relying on a traded reference, record the active months, bid and ask, near-term executable quantity, fees, and the basis evidence. Treasury needs a responsible approver, authority to place and close a position, cash for margin under stress, and an agreed exposure limit. Keep a separate supply decision with an operator responsible for qualification. A maturity with an announced specification or a hypothetical settlement price still needs evidence of tradability.

## Try allocation changes on one shared pool

Protect essential work first. Give each reserve an owner, tested purpose, release trigger, return notice, and escalation path. Then replay a set of competing requests using the evidence the allocator would have had at the time.

| Approach | Minimum needed for a useful comparison |
|---|---|
| Negotiated allocation | Agreed priorities, supplier facts, and an escalation owner |
| Quotas and a queue | Admission rules, a stated ordering policy, and authority to handle exceptions |
| Chargeback at cost | Reconciled ledger and a clear rule for who pays for idle or borrowed capacity |
| Market-referenced rate | Comparable reference and an explicit treatment of internal differences |
| Auction or package clearing | Bids the teams can express, eligibility and budget rules, and an allocator able to handle jobs requiring an entire cluster or time window |

Record whose workload would have run earlier or later, which reservations the team would have released, and whether operators could honor the return dates under competing demand. Ask teams whether they could have acted on that result with the budgets and agreements they actually had. Compare the outcome with the existing method before introducing a charge or changing how work is admitted.

[^ch24_spot]: AWS, [“Amazon EC2 Update — Streamlined Access to Spot Capacity, Smooth Price Changes, Instance Hibernation”](https://aws.amazon.com/blogs/aws/amazon-ec2-update-streamlined-access-to-spot-capacity-smooth-price-changes-instance-hibernation/), November 28, 2017, on the change from bidding to smoother provider-set prices.

[^ch24_aws]: AWS, [Capacity Blocks](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-capacity-blocks.html) and [pricing and billing](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/capacity-blocks-pricing-billing.html) documentation, checked October 3, 2026, for the discount and billing rules described.

[^ch24_computeexchange]: Compute Exchange, [marketplace site](https://compute.exchange/), checked October 3, 2026: quotes through a “live auction across verified providers,” a services agreement signed directly with the chosen provider, and forward contracts on bilateral terms. Vendor descriptions.

[^ch24_auctionomics]: Auctionomics and OCX Group, [“Auctionomics and OneChronos Partner on First Tradable Financial Market for GPU Compute”](https://www.businesswire.com/news/home/20250729678918/en/Auctionomics-and-OneChronos-Partner-on-First-Tradable-Financial-Market-for-GPU-Compute), Business Wire, July 29, 2025: price discovery “through bi-lateral forwards”; “first” is the companies' claim. OneChronos, [“Compute Markets”](https://www.onechronos.com/products/compute/), checked October 4, 2026: “Coming soon.”

[^ch24_sfcompute]: San Francisco Compute Company, [“About”](https://sfcompute.com/about), checked October 3, 2026: clusters leased “on contracts that let our customers sublease.” Vendor description.

[^ch24_nyte_terms]: New York Token Exchange, [“Reserved tokens terms”](https://nytokenexchange.com/reserved-tokens-terms), terms version 2026-10-28-v6, and [“Reserved tokens”](https://nytokenexchange.com/buy), checked November 11, 2026: one lot is one billion tokens of one index grade, usable January 1 through December 31, 2027; “Your price is locked at purchase”; a full refund within 30 days, then exit only through the resale program, where “NYTE is the only buyer of listed lots” and proceeds are “capped at what the holder paid for those lots”; “Capacity futures and derivatives are planned offerings, not live products.” The terms call the purchase “a prepaid inference service, not a security or investment.”

[^ch24_cftc_extension]: CFTC, product records [62544 (H100)](https://www.cftc.gov/IndustryOversight/IndustryFilings/TradingOrganizationProducts/62544) and [62545 (B200)](https://www.cftc.gov/IndustryOversight/IndustryFilings/TradingOrganizationProducts/62545), both “Approval Pending (90),” checked November 29, 2026. The Division of Market Oversight's [September 21 letter](https://www.cftc.gov/filings/documents/2026/orgdcmnymexcompcontr260921.pdf) extended review to November 9 for “novel or complex issues.” In its [November 4 letter](https://www.cftc.gov/filings/documents/2026/orgdcmnymexvolexten261105.pdf), NYMEX consented to a further extension through January 8, 2027. The consent allows a shorter period if the CFTC agrees or if another registrant self-certifies, obtains approval for, or lists comparable contracts.

[^ch24_ice]: Intercontinental Exchange, [“ICE and Ornn to Launch GPU Compute Futures Contracts”](https://ir.theice.com/press/news-details/2026/ICE-and-Ornn-to-Launch-GPU-Compute-Futures-Contracts/default.aspx), May 19, 2026. The companies describe Ornn's Compute Price Index as built “only from printed transactions.” ICE Futures U.S. published the contract specifications and announced hypothetical daily settlement prices in a [September 29 exchange notice](https://www.ice.com/publicdocs/futures_us/exchange_notices/ICE_Futures_US_Exchange_Notice_ORNN_Compute_4Q2026_20260929.pdf). Charlie Sheiner and Shubham Dixit, [“Introduction to Compute Markets #2: The Secondary Market”](https://data.ornn.com/publications/introduction-to-compute-markets-2), Ornn, November 24, 2026, give a first-quarter 2027 target subject to approval.

[^ch24_nodal]: Nodal Exchange, [“Nodal Exchange and Compute Desk to launch Compute Futures Contracts”](https://www.nodalexchange.com/nodal-exchange-and-compute-desk-to-launch-compute-futures-contracts), September 3, 2026: contracts to settle against “Compute Desk's daily, blended GPU price indexes,” described as based on “exclusive coverage of private compute transactions” (vendor description), “scheduled to be available this year, subject to regulatory compliance.” Checked October 4, 2026.

[^ch24_perps]: Loris Tools, [“H100 Perpetual Futures”](https://loris.tools/markets/perps/h100), checked October 4, 2026, 21:41 UTC: seven venues, $1.51 million of 24-hour volume, $80,800 of open interest, a $2.647 reference price, and 84.0% of volume on one venue. A third-party, unaudited aggregation of crypto-venue data; an order of magnitude only.

[^ch24_sd_index]: Silicon Data, [GPU Rental Index Methodology Overview](https://www.silicondata.com/documents/silicon-data-index-methodology.pdf), updated August 27, 2026; [index announcements](https://docs.silicondata.com/products/gpu-index-announcements) 251203-1, December 3, 2025, restating H100 history from September 1, 2024 (estimated impact −6% to −4%), and 260911-1, an H100 baseline change effective September 25, 2026 (up to +4%, no restatement); [H100 index page](https://www.silicondata.com/products/silicon-index/h100), checked October 4, 2026, with separate neocloud and hyperscaler readings. Vendor documentation.

[^ch24_cftc]: CFTC, [Release 9286-26](https://www.cftc.gov/PressRoom/PressReleases/9286-26), August 19, 2026, and [“Request for Comment on the Listing of Compute Derivatives Contracts”](https://www.federalregister.gov/documents/2026/08/21/2026-17163/request-for-comment-on-the-listing-of-compute-derivatives-contracts), 91 FR 54259, August 21, 2026, comments due October 20, 2026; quotations from its discussion of challenges; the posted-rate question is 2(b). The views are preliminary, and the request approves nothing.

[^ch24_nymex]: NYMEX, [Submission No. 26-370](https://www.cftc.gov/filings/ptc/ptc08112615405.pdf), August 11, 2026, a Regulation 40.3 request for approval: 730 GPU-hours per contract, cash-settled on the average of SD-H100 on-demand settlement prices over the contract month's business days; U.S. index geography.

[^ch24_hedging]: CME Group, [“Learn about Basis: Grains”](https://www.cmegroup.com/education/courses/introduction-to-grains-and-oilseeds/learn-about-basis-grains), checked October 3, 2026, and [*Self-Study Guide to Hedging with Grain and Oilseed Futures and Options*](https://www.cmegroup.com/trading/agricultural/files/pm255_self-study-guide_hedging_en_2019.pdf), on basis (cash minus futures), long hedges, and margin. Applying grain mechanics to compute still requires checking the actual contract.

[^ch24_options]: Options Industry Council, [“Bull Call Spread (Debit Call Spread)”](https://www.optionseducation.org/strategies/all-strategies/bull-call-spread-debit-call-spread), checked October 3, 2026: the payout at expiry is capped at the difference between the strikes.
