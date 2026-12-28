---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 14 items, 6 important content pieces were selected

---

**Technology News**
1. [JSON Huang: A Novel GPU-Based Algorithm for Parsing JSON](#item-tech-news-1) ⭐️ 8.0/10
2. [Asahi Linux Releases Progress Report 7.4 Detailing Apple Silicon Reverse Engineering](#item-tech-news-2) ⭐️ 8.0/10
3. [Pulling up the ladder, locking down the future](#item-tech-news-3) ⭐️ 7.0/10
4. [New Collision Attacks on SHA-512](#item-tech-news-4) ⭐️ 7.0/10
5. [Nvidia&\#x27;s EUV lithography capacity share climbs to 6-9%](#item-tech-news-5) ⭐️ 7.0/10
6. [AI debt insurance cost surges to record level](#item-tech-news-6) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [JSON Huang: A Novel GPU-Based Algorithm for Parsing JSON](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

An introduction to JSON Huang, a novel algorithm designed to parse JSON on GPUs with high throughput and energy efficiency. The author shared the underlying approach alongside the pleasant repository to highlight GPU-based parsing techniques and optimization strategies. Community feedback noted that while the algorithm provides an educational look at parallel scans and state machines using monads, performance gains for small documents remain constrained by GPU transfer overhead compared to established CPU parsers like simdjson.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**「Background」** Parsing semi-structured data formats like JSON efficiently has traditionally relied on CPU-bound SIMD instructions, such as those used in simdjson. Adapting these parsing workloads to graphics processing units involves addressing parallel data structures and prefix sum algorithms to handle variable-length tokenization across massive thread counts.

**「Community Discussion」** Commenters debated the practical performance thresholds of GPU JSON parsing relative to CPUs, pointing out that data transfer and kernel launch overheads generally negate advantages on small documents. Others compared the work to existing literature and implementations like cuJSON, while praising the clear explanation of parallel prefix sums and state machine monads.

**Tags**: `#GPU`, `#JSON`, `#Algorithms`, `#Performance`, `#Hardware`

---

<a id="item-tech-news-2"></a>
### [Asahi Linux Releases Progress Report 7.4 Detailing Apple Silicon Reverse Engineering](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

The Asahi Linux project published its 7.4 progress report, detailing extensive reverse engineering efforts and technical milestones for running Linux on Apple Silicon hardware. The report highlights deep hardware investigation into complex subsystems such as trackpad mechanics and audio sample rates. These updates document ongoing technical work required to bring full native Linux support to Apple Silicon machines.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**「Project Background」** Asahi Linux is an ongoing effort to port and maintain the Linux operating system on Apple Silicon-based Mac computers, which require custom open-source drivers and reverse-engineered firmware interfaces for full hardware enablement.

**「Community Discussion」** Commenters expressed strong appreciation for the technical depth of the changelog, specifically highlighting the detailed breakdown of the trackpad&\#x27;s Taptic Engine and audio sample rate reverse engineering as a treasure trove of information. Other users noted lingering hardware feature gaps, such as Touch ID support, that keep them waiting before adopting the OS for daily use.

**Tags**: `#Asahi Linux`, `#Apple Silicon`, `#Operating Systems`, `#Reverse Engineering`, `#Hardware`

---

<a id="item-tech-news-3"></a>
### [Pulling up the ladder, locking down the future](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 7.0/10

An article and heavy community discussion explore concerns about centralized corporate control over advanced AI and the future accessibility of technology for independent researchers.

hackernews · joshstrange · Dec 27, 15:02 · [Discussion](https://news.ycombinator.com/item?id=51074546)

**Tags**: `#artificial intelligence`, `#technology industry`, `#open source`, `#ethics`

---

<a id="item-tech-news-4"></a>
### [New Collision Attacks on SHA-512](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

Researchers published new collision attacks on a 38-step reduced version of SHA-512 with significantly lowered computational costs, though the full 80-step algorithm remains secure.

hackernews · quantumauditlab · Dec 27, 11:10 · [Discussion](https://news.ycombinator.com/item?id=51072633)

**Tags**: `#cryptography`, `#security`, `#sha-512`, `#cryptanalysis`

---

<a id="item-tech-news-5"></a>
### [Nvidia&\#x27;s EUV lithography capacity share climbs to 6-9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Nvidia&\#x27;s AI chips now consume between 6% and 9% of the world&\#x27;s extreme ultraviolet \(EUV\) lithography capacity, marking an increase from 1% in 2023. This growth highlights the expanding semiconductor manufacturing footprint required for modern AI hardware production.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**「Background」** Extreme ultraviolet \(EUV\) lithography is a critical manufacturing process used to print the finest features on advanced semiconductor wafers, utilized by cutting-edge logic and memory producers.

**「Community Discussion」** Commenters noted that a significant portion of EUV capacity is also directed toward high-bandwidth memory \(HBM\) for data centers, potentially limiting the availability of commodity hardware for startup innovation. Others expressed concern over the concentration of critical EUV manufacturing technology in a single Dutch company.

<details><summary>References</summary>
<ul>
<li><a href="https://dzen.ru/b/azFEfXwwMgo1H5tI">Чипы Nvidia занимают растущую долю мировых мощностей EUV ...</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#hardware`, `#semiconductors`, `#supply chain`, `#nvidia`

---

<a id="item-tech-news-6"></a>
### [AI debt insurance cost surges to record level](https://www.ft.com/content/919bc3ef-13a5-41d0-8871-afe4666240de) ⭐️ 7.0/10

The cost of AI debt insurance has surged to record levels, reflecting growing financial risk perceptions and market hedging surrounding artificial intelligence investments.

hackernews · cs702 · Dec 27, 19:28 · [Discussion](https://news.ycombinator.com/item?id=51077249)

**Tags**: `#artificial intelligence`, `#technology industry`, `#infrastructure`, `#finance`

---