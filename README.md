# Vast.ai vs Paperspace: is the marketplace really 2–8x cheaper, what a 99% SLA costs you, and which one should run your job? (same-day price table, hidden bandwidth and storage fees)

On December 4, 2026, an A100 80GB on Vast.ai's marketplace floor listed at **$0.87 per GPU-hour**. The same card on Paperspace listed at **$3.18**. An RTX A4000 showed a wider gap: $0.09 against $0.76. Both sets of numbers were read off live pricing pages the same morning, and they describe two different products. Every Vast.ai figure below is a marketplace floor set by an independent host, with no published uptime guarantee. Every Paperspace figure is a dedicated instance backed by a 99% SLA.

The gap also isn't uniform. On the newest silicon it flattens or inverts: an H200 floor on Vast.ai was **$5.73** against **$4.47** on Paperspace's GPU Droplets, and H100 SXM sat at $4.40 versus $4.41, effectively a tie. Whether Vast.ai is "several times cheaper" depends entirely on which card you need, and whether you can live with a host that may disappear mid-run.

> **Quick decision:** interruptible training, batch jobs, rendering, anything that checkpoints and restarts cleanly → Vast.ai, where interruptible instances are advertised at often 50%+ below on-demand. Production inference, a contract that names an SLA, or a security review that asks for SOC 2 → Paperspace.

👉 [See what Vast.ai's marketplace lists for your GPU right now](https://cloud.vast.ai/?ref_id=893641)

## What you're actually buying on Vast.ai

Vast.ai is a peer-to-peer marketplace, not a fixed-price cloud. Hosts set their own rates and compete, so the price for the same GPU varies by host, region, reliability score and demand on the day you look. That produces four distinct ways to rent, and they behave very differently under load.

| Rental type | Interruption risk | Best for | How the price drops | Start here |
| --- | --- | --- | --- | --- |
| On-demand | Low, but depends on the host you pick | production and time-sensitive runs once you've filtered for reliability | hosts undercut each other; you choose the offer | [ Browse on-demand offers](https://cloud.vast.ai/?ref_id=893641) |
| Reserved | Low | long projects with predictable usage | up to 50% off by prepaying | [ Compare reserved pricing](https://cloud.vast.ai/?ref_id=893641) |
| Interruptible | High: bid-based, may be paused when outbid | checkpointed training, batch, rendering | often 50%+ cheaper than on-demand | [ Look at current interruptible bids](https://cloud.vast.ai/?ref_id=893641) |
| Serverless | Managed | bursty inference with variable demand | autoscaler recruits workers; no surcharge on top of worker cost | [ Check serverless worker pricing](https://cloud.vast.ai/?ref_id=893641) |

The "interruptible" row is the one people mean when they say Vast.ai is cheap. It's a bid: you name a price, and if someone outbids you, your instance can be paused. Nothing in Vast.ai's documentation promises it won't happen.

## The same GPU on both sides, one snapshot

Nine GPUs appear on both platforms. On none of them do both sides publish an on-demand rate at the same time, so the table below mixes a marketplace floor with a dedicated rate. Read it as a snapshot taken at 00:40 UTC on December 4, 2026, not as a quote.

| GPU | Memory | Vast.ai floor | Paperspace on-demand | Rent on Vast.ai |
| --- | --- | --- | --- | --- |
| NVIDIA H200 | 141GB | $5.73 | $4.47 | [ Rent](https://cloud.vast.ai/?ref_id=893641) |
| NVIDIA H100 SXM | 80GB | $4.40 | $4.41 | [ Rent](https://cloud.vast.ai/?ref_id=893641) |
| NVIDIA A100 80GB | 80GB | $0.87 | $3.18 | [ Rent](https://cloud.vast.ai/?ref_id=893641) |
| NVIDIA A100 40GB | 40GB | $0.54 | $3.09 | [ Rent](https://cloud.vast.ai/?ref_id=893641) |
| NVIDIA RTX 6000 Ada | 48GB | $0.65 | $1.57 | [ Rent](https://cloud.vast.ai/?ref_id=893641) |
| NVIDIA RTX A5000 | 24GB | $0.23 | $1.38 | [ Rent](https://cloud.vast.ai/?ref_id=893641) |
| NVIDIA RTX A6000 | 48GB | $0.46 | $0.94 | [ Rent](https://cloud.vast.ai/?ref_id=893641) |
| NVIDIA RTX 4000 Ada | 20GB | $0.23 | $0.76 | [ Rent](https://cloud.vast.ai/?ref_id=893641) |
| NVIDIA RTX A4000 | 16GB | $0.09 | $0.76 | [ Rent](https://cloud.vast.ai/?ref_id=893641) |

Three things in that table deserve more attention than the headline ratios.

**The cheap cards are where the discount lives.** The A4000 floor is roughly one-eighth of Paperspace's rate, the A5000 about one-sixth, the A100 80GB about one-third. The A6000 is only half. On H100 SXM the two platforms converge, and on H200 the marketplace floor was actually 28% *above* Paperspace. Supply for the newest cards is tight enough that the "community hosts undercut everyone" story stops working.

**The floor is below the rest of the market, not just below Paperspace.** The market median for an A100 80GB that day was $2.04 across 52 providers, with the cheapest non-Vast listing at $1.07. Paperspace's $3.18 sits well above that median, and Vast.ai's $0.87 sits below even the cheapest fixed-price competitor. Neither number is "the normal price."

**Paperspace's A100 price depends on which product line you're looking at.** Classic Paperspace machines have been quoted at $1.15/hr for an A100 80GB; the GPU Droplets line, now sold under DigitalOcean's pricing pages, quoted $3.18/hr on the same day. Treat anything between $1.15 and $3.18 as plausible and confirm in the console before you budget. Vast.ai's side needs no such caveat: the rate is whatever the host you pick is charging at that minute, and it changes with supply.

## Paperspace's side of the ledger

Four cards carry Paperspace's published pricing in most comparisons: T4 16GB and RTX A4000 16GB at $0.76/hr, RTX A5000 24GB at $1.38/hr, RTX A6000 at $0.94/hr, with A100 80GB at $1.15–$3.18 depending on the line. The T4 isn't among the nine shared cards, so it's the one common choice where Paperspace is the only option of the two.

The billed extras matter more than the rate card. Paperspace charges **$0.12/GB for egress**. Compute billing stops when you power a machine off, which is friendlier than a DigitalOcean Droplet, but attached storage and public IPs keep billing hourly until you destroy them. A machine you "shut down" over a long weekend is not free.

On availability, Paperspace publishes a **99% uptime SLA** on dedicated instances. It's also the only one of the two stating SOC 2 alongside GDPR compliance. Those two facts are the entire case for paying three to eight times the floor price, and for a service with users on it, they're usually worth it.

The GPU Droplets line now lists spot and 12-month reserved rates as well, so the old "Paperspace has no spot market" line in comparison posts is out of date. An H200 shows $4.47 on-demand against $3.40 reserved for a 12-month commitment; the B300 shows $11.19 on-demand, $6.17 spot, $7.94 reserved. Reserved pricing is where Paperspace closes some of the gap for steady workloads.

## Where "cheap" comes from, and what it costs you

A floor price is the lowest offer available at that moment from any host on the network. It is not a rate you can lock, and it is not the average. Filters for GPU model, price, reliability and location are how you find it, and the offer at the top of the list when you look may be gone by the time you've read the next paragraph.

Interruption is the real cost, and it's worth doing the arithmetic rather than trusting the percentage. On an A100 80GB, Paperspace's $3.18 buys about 3.7 hours of Vast.ai floor time for the same money. If your job checkpoints properly, you can lose more than two-thirds of your wall-clock time to preemption and still spend less than you would on the dedicated instance. Where the ratio is 1:1, as on H100 SXM, an interruption is pure loss: nothing saved, hours gone.

So the question isn't "is Vast.ai cheaper." It's "how much of my job can I afford to lose." A run that restarts from the last checkpoint in four minutes is a fine candidate for an interruptible bid. A hyperparameter sweep you can resubmit is even better. A six-hour fine-tune that keeps its state only in GPU memory is a bad one, no matter what the hourly rate says.

## The line items that never appear in a $/hr comparison

Vast.ai's own billing documentation is blunt about this: compute is charged per second while an instance is active, **storage is charged continuously for every second the instance exists, including while it is stopped**, and bandwidth is charged per byte in both directions at host-set rates. Deleting the instance is the only way to stop storage billing. The $/hr figure on an offer card does not include any of it.

That has two practical consequences. A cheap stopped instance with a large disk attached keeps costing money indefinitely. And a data-heavy job, uploading a dataset and downloading checkpoints, can spend more on bandwidth than on the GPU, because ingress is billed too and every host sets its own rate. Vast.ai's console shows those rates when you hover the price on an offer, before you rent.

Paperspace's version of the same trap is the $0.12/GB egress charge plus storage and IP billing on powered-off machines. Neither platform is hiding anything; both simply price things that a per-hour comparison ignores.

👉 [Check a host's storage and bandwidth rates before you rent](https://cloud.vast.ai/?ref_id=893641)

## Compliance, tooling and automation

If a security questionnaire is in your future, the choice is made for you: Paperspace states SOC 2 and GDPR, Vast.ai states GDPR. Both support SSH, Jupyter notebooks, web terminals, containers and Docker images. Neither offers native Kubernetes support, so a team that needs a cluster API is looking at a different category of provider entirely.

The tooling split is about who does the work. Paperspace's Gradient platform bundles notebooks, experiment tracking and one-click deployment, which removes a lot of glue code for a small team shipping a model. Vast.ai exposes a fuller API and CLI, including `vastai search offers`, which returns matching offers as JSON and lets you pick hosts programmatically by price and reliability. That's better for infrastructure-as-code and worse for anyone who wanted a dashboard.

👉 [Search Vast.ai offers from the CLI or API](https://cloud.vast.ai/?ref_id=893641)

## Who should not rent on Vast.ai

Skip the marketplace if any of these describe you: you're serving latency-sensitive inference with an uptime commitment; a customer contract requires a named SLA; nobody on the team has written checkpoint and resume logic; or your compliance review needs SOC 2. In those cases the three-to-eight-times premium on Paperspace is buying something specific, and the arithmetic above doesn't apply.

If you want a fixed price without the marketplace, RunPod and Lambda are the other names that come up repeatedly in this bracket, and Paperspace's own reserved rates are the closest thing to a middle path. All three quote per-hour rates you can budget against, which is the property a floor price never has.

## FAQ

**Is Vast.ai actually cheaper than Paperspace?**
Per card, on December 4, 2026: A100 80GB $0.87 vs $3.18, A100 40GB $0.54 vs $3.09, RTX A4000 $0.09 vs $0.76. On H100 SXM it was a tie, and on H200 the Vast.ai floor was higher. The blanket claim holds for mid-range and older cards, not for the newest ones.

**What happens when an interruptible instance gets outbid?**
It can be paused. Vast.ai's documentation describes interruptible as low-priority, bid-based capacity that may be paused when outbid, aimed at fault-tolerant or checkpointed workloads. Storage keeps billing while it sits there.

**Does Vast.ai bill by the hour or the second?**
Per second for compute, per its billing documentation. Several comparison articles still say hourly billing, which was true of older behaviour or simply repeated from other write-ups. The bigger cost difference is that storage and bandwidth bill independently of compute.

**Can I run production inference on Vast.ai?**
You can rent on-demand instances with reliability filters and no bidding, and plenty of people do. What you don't get is a published uptime SLA. Paperspace's 99% figure is the reason to pay more when a service is on the line.

**Which platform has H100 and H200?**
Both. H100 SXM was $4.40 on Vast.ai's floor against $4.41 on Paperspace GPU Droplets; H200 was $5.73 against $4.47. On the top-end cards, compare rather than assume.

## How to decide

Match the workload to the guarantee it needs.

- Multi-day training that checkpoints, batch inference, rendering, research sweeps → Vast.ai interruptible, where the discount is largest and a restart costs minutes.
- Anything serving live traffic, or anything a contract mentions → Paperspace, for the 99% SLA and dedicated hardware.
- SOC 2 in the requirements → Paperspace, full stop.
- H100 or H200 → compare the two numbers on the day; the marketplace advantage disappears at the top of the range.
- Jobs that move a lot of data in or out → price the bandwidth first, on either platform.

Before you commit, confirm two things: the live rate for your exact GPU and region right now (floor prices move hourly), and the specific host's storage, ingress and egress rates plus its reliability score. Those three numbers decide whether the cheap hour stays cheap.

👉 [Compare live Vast.ai offers against your Paperspace quote](https://cloud.vast.ai/?ref_id=893641)
