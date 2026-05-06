---
layout: default
title: "Horizon Summary: 2026-05-06 (EN)"
date: 2026-05-06
lang: en
---

> From 44 items, 10 important content pieces were selected

---

1. [Zuckerberg Allegedly Authorized Meta's Copyright Infringement for AI Training](#item-1) ⭐️ 9.0/10
2. [SGLang v0.5.11: CUDA 13, Spec Decode V2, Decode Radix Cache](#item-2) ⭐️ 8.0/10
3. [.de TLD Outage Due to DNSSEC Signature Failure](#item-3) ⭐️ 8.0/10
4. [Gemma 4 Speeds Up Inference 3x with Multi-Token Prediction Drafters](#item-4) ⭐️ 8.0/10
5. [Three Inverse Laws of AI Proposed](#item-5) ⭐️ 8.0/10
6. [When everyone has AI and the company still learns nothing](#item-6) ⭐️ 8.0/10
7. [Simon Willison's WASM Playground for Redis Array Data Type](#item-7) ⭐️ 8.0/10
8. [GitHub Apologizes, Details 30x Scaling Plan After Outages](#item-8) ⭐️ 8.0/10
9. [Google DeepMind UK Staff Unionize to Protest Military AI Contracts](#item-9) ⭐️ 8.0/10
10. [Anthropic commits $200B to Google Cloud over 5 years](#item-10) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Zuckerberg Allegedly Authorized Meta's Copyright Infringement for AI Training](https://variety.com/2026/digital/news/meta-ai-mark-zuckerberg-copyright-infringement-lawsuit-publishers-scott-turow-1236738383/) ⭐️ 9.0/10

A lawsuit alleges that Mark Zuckerberg personally authorized and encouraged Meta's use of copyrighted works to train its AI models, directly involving him in the infringement decision-making. This case could establish personal liability for corporate executives in AI copyright disputes, potentially reshaping data collection practices and intensifying the fair-use debate around AI training. The suit follows a precedent-setting case against Anthropic, where a court ruled that while AI training may be transformative, pirating works remains infringing, resulting in a $1.5 billion settlement.

hackernews · spankibalt · May 5, 18:04 · [Discussion](https://news.ycombinator.com/item?id=48026207)

**Background**: AI models like Meta's LLaMA rely on massive datasets often scraped from the internet, which may include copyrighted material. Fair use permits limited use for research, but its application to AI training is legally unsettled. Previous rulings distinguish between transformative training and the act of illegally obtaining copyrighted works.

**Discussion**: Commenters expressed mixed views: some hope for personal liability on Zuckerberg, citing statutory damages; others argue AI training is fair use. Anecdotes of Meta ignoring robots.txt and parallels to Aaron Swartz emerged, with calls for copyright reform if such training is deemed legal.

**Tags**: `#AI`, `#copyright`, `#legal`, `#Meta`, `#fair-use`

---

<a id="item-2"></a>
## [SGLang v0.5.11: CUDA 13, Spec Decode V2, Decode Radix Cache](https://github.com/sgl-project/sglang/releases/tag/v0.5.11) ⭐️ 8.0/10

SGLang v0.5.11 upgrades default CUDA to 13.0 and PyTorch to 2.11, makes Speculative Decoding V2 the default, introduces Decode Radix Cache for prefill-decode disaggregation, and adds support for new models including Gemma 4, GLM-5.1, Qwen3.6, and Kimi-K2.6. The update modernizes the serving infrastructure, reduces per-step CPU overhead with default Spec V2, and improves time-to-first-token and cost efficiency for disaggregated deployments via decode-side prefix caching, directly benefiting high-throughput LLM serving. Spec V2 uses overlap scheduling to hide CPU overhead; Decode Radix Cache recovers radix-cache hit rates for long shared prefixes in disaggregated setups. The release also includes LoRA support for DeepSeek-V3 and Kimi-K2, and a new DFLASH speculative decoding kernel.

github · Kangyan-Zhou · May 5, 21:28

**Background**: SGLang is a high-performance serving framework for large language models. Speculative decoding accelerates generation by using a draft model to propose tokens that the main model verifies. Prefill-decode disaggregation splits the compute-bound prefill phase (processing input prompts) from the memory-bound decode phase (generating tokens) across separate instances for better resource scaling. Radix cache is a prefix tree structure for efficient reuse of KV caches from repeated prompt prefixes.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.sglang.io/advanced_features/speculative_decoding.html">Speculative Decoding — SGLang</a></li>
<li><a href="https://bentoml.com/llm/inference-optimization/prefill-decode-disaggregation">Prefill-decode disaggregation | LLM Inference Handbook</a></li>
<li><a href="https://github.com/sgl-project/sglang">GitHub - sgl-project/sglang: SGLang is a high-performance serving framework for large language models and multimodal models. · GitHub</a></li>

</ul>
</details>

**Tags**: `#LLM serving`, `#SGLang`, `#inference optimization`, `#speculative decoding`, `#model serving`

---

<a id="item-3"></a>
## [.de TLD Outage Due to DNSSEC Signature Failure](https://dnssec-analyzer.verisignlabs.com/nic.de) ⭐️ 8.0/10

The .de top-level domain recently suffered a major outage when a DNSSEC signature validation failure—an invalid RRSIG for an NSEC3 record—caused all validating resolvers to return SERVFAIL, rendering every .de domain unreachable. To restore access, some providers like Cloudflare temporarily disabled DNSSEC validation on their resolvers. This outage underscores the fragility of DNSSEC: a single misconfiguration at a major TLD can disrupt internet access for millions of users. It highlights the operational risks of deploying DNSSEC and the need for robust monitoring and rapid response mechanisms. The failure was traced to an invalid RRSIG for an NSEC3 record using keytag 33834; anycast DNS caused the outage to be intermittent. Cloudflare's 1.1.1.1 and other resolvers mitigated by disabling DNSSEC validation.

hackernews · warpspin · May 5, 20:16 · [Discussion](https://news.ycombinator.com/item?id=48027897)

**Background**: DNSSEC adds cryptographic signatures to DNS records, allowing resolvers to verify their authenticity. If a signature is invalid, validating resolvers refuse to answer queries, returning a SERVFAIL error. TLDs like .de maintain signed zone files, and any mistake in signing can cascade to all second-level domains. NSEC3 records provide authenticated denial of existence, and RRSIGs hold the signatures.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/DNSSEC">DNSSEC</a></li>

</ul>
</details>

**Discussion**: The community quickly diagnosed the issue as a DNSSEC failure, noting the specific keytag and malformed signature. Some humorously referenced the DENIC team attending a party, while others shared workarounds. Cloudflare's decision to disable DNSSEC validation was noted, and there was a remark about a missing typical DNSSEC critique.

**Tags**: `#dnssec`, `#dns`, `#outage`, `#tld`, `#networking`

---

<a id="item-4"></a>
## [Gemma 4 Speeds Up Inference 3x with Multi-Token Prediction Drafters](https://blog.google/innovation-and-ai/technology/developers-tools/multi-token-prediction-gemma-4/) ⭐️ 8.0/10

Google released Multi-Token Prediction (MTP) drafters for the Gemma 4 family, enabling up to 3x faster inference without quality loss by using a lightweight drafter model to predict multiple future tokens in parallel, which are then verified by the main model. This advancement significantly reduces latency and computational cost for deploying large models, making state-of-the-art AI more accessible for real-time applications and resource-constrained environments. The technique relies on speculative decoding, where a small drafter model proposes tokens and the target model verifies them in a single forward pass, preserving the original output distribution. MTP drafters are being integrated into inference frameworks like llama.cpp for local deployment.

hackernews · amrrs · May 5, 16:14 · [Discussion](https://news.ycombinator.com/item?id=48024540)

**Background**: Speculative decoding is an inference optimization that uses a smaller draft model to guess several next tokens, then the large model checks them all at once, avoiding the sequential bottleneck and potentially speeding up text generation 2-3x without changing output quality. Multi-token prediction extends this by having the draft model predict multiple tokens per step.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/developers-tools/multi-token-prediction-gemma-4/">Accelerating Gemma 4: faster inference with multi-token prediction drafters</a></li>
<li><a href="https://aitoolly.com/ai-news/article/2026-05-06-google-boosts-gemma-4-performance-multi-token-prediction-drafters-deliver-3x-faster-inference">Google Gemma 4 MTP Drafters: 3x Faster AI Inference Speed | AIToolly</a></li>

</ul>
</details>

**Discussion**: The community expressed enthusiasm, with one noting speculative decoding's cleverness and zero quality degradation. A user highlighted Gemma's token efficiency compared to Qwen, achieving similar performance faster. Another mentioned ongoing integration into llama.cpp, and some discussed hardware constraints for running the best models with drafters locally. Overall, the discussion reflects optimism and practical considerations.

**Tags**: `#Gemma 4`, `#inference acceleration`, `#multi-token prediction`, `#speculative decoding`, `#AI/ML`

---

<a id="item-5"></a>
## [Three Inverse Laws of AI Proposed](https://susam.net/inverse-laws-of-robotics.html) ⭐️ 8.0/10

An article on susam.net proposes three inverse laws of AI that flip Asimov's robotics laws to focus on human responsibility, aiming to prevent anthropomorphism and ensure accountability, quickly sparking a lively Hacker News discussion with 267 comments. The proposal reframes the AI safety debate by emphasizing that humans, not machines, must be held accountable, countering the dangerous tendency to anthropomorphize AI and delegate decisions to it. This could influence AI governance and design practices, reminding developers and users to maintain human oversight. The three inverse laws are: 1) Non-Anthropomorphism, 2) Non-Delegation, and 3) Non-Abdication of responsibility; they are intended as guidelines for human behavior, not machine constraints, but critics note the first law is unrealistic given human nature.

hackernews · blenderob · May 5, 15:27 · [Discussion](https://news.ycombinator.com/item?id=48023861)

**Background**: Isaac Asimov's Three Laws of Robotics are a fictional set of rules intended to ensure robots do not harm humans. They have influenced many real-world discussions on AI ethics. The inverse laws proposed here flip the perspective, focusing on human behavior instead. Asimov's stories often showed the laws' flaws, inspiring ongoing debate.

<details><summary>References</summary>
<ul>
<li><a href="https://susam.net/inverse-laws-of-robotics.html">Three Inverse Laws of AI and Robotics</a></li>
<li><a href="https://news.ycombinator.com/item?id=48023861">Three Inverse Laws of AI | Hacker News</a></li>

</ul>
</details>

**Discussion**: Commenters debated the practicality of the laws: many argued that humans cannot help but anthropomorphize, making the first law unrealistic, while others supported the emphasis on human accountability and shared historical precedents like IBM's 1979 non-abdication rule.

**Tags**: `#AI ethics`, `#Asimov's laws`, `#AI safety`, `#human-AI interaction`, `#hackernews discussion`

---

<a id="item-6"></a>
## [When everyone has AI and the company still learns nothing](https://www.robert-glaser.de/when-everyone-has-ai-and-the-company-still-learns-nothing/) ⭐️ 8.0/10

AI tools like GitHub Copilot significantly boost individual developer productivity, yet companies fail to convert these gains into organizational learning because knowledge remains siloed and existing process bottlenecks prevent broader adoption. This reveals a critical disconnect: individual AI-driven productivity gains do not automatically translate into organizational learning or competitive advantage, highlighting the need for systemic changes in knowledge sharing and process management. Enterprise developers report that code delivery cycles of 6–12 months are bottlenecked by infrastructure provisioning, testing, and change management, not coding speed; moreover, developers have no incentive to share AI workflows or agent setups, keeping productivity gains private.

hackernews · youngbrioche · May 5, 09:30 · [Discussion](https://news.ycombinator.com/item?id=48020063)

**Background**: AI coding assistants like GitHub Copilot use large language models to generate code from natural language prompts, significantly speeding up individual development tasks. Organizational learning refers to the process by which a company as a whole improves its capabilities and knowledge, often through sharing best practices, tools, and insights across teams. In software engineering, long-established processes such as manual testing, infrastructure provisioning, and change approval boards are common bottlenecks that delay production releases.

**Discussion**: The community largely agrees that AI amplifies individual productivity but fails to improve company-wide learning due to entrenched processes and lack of recognition for sharing. Developers express frustration that their efficiency gains are not matched by organizational changes, and some view AI as a tool for profit extraction rather than genuine innovation. A retired analyst notes initial excitement about AI for legacy code untangling has been tempered by the reality of persistent organizational hurdles.

**Tags**: `#AI adoption`, `#organizational learning`, `#software development`, `#productivity`, `#knowledge sharing`

---

<a id="item-7"></a>
## [Simon Willison's WASM Playground for Redis Array Data Type](https://simonwillison.net/2026/May/4/redis-array/#atom-everything) ⭐️ 8.0/10

Simon Willison created an interactive browser-based playground for Redis's proposed new array data type, using a WASM-compiled Redis build so users can experiment with new commands like ARGREP without installing Redis. This makes bleeding-edge Redis development accessible to a wider audience, enabling early testing and feedback. It also demonstrates the power of combining WebAssembly with modern AI coding tools for rapid prototyping. The playground runs a subset of Redis in the browser via WASM. The command ARGREP stands out by performing server-side regex searches on array values using the newly vendored TRE library. The original array PR was submitted by Salvatore Sanfilippo and developed partly with AI assistance.

rss · Simon Willison · May 4, 15:53

**Background**: Redis is an open-source, in-memory data store used as a database, cache, and message broker. It previously lacked a native array type; developers used workarounds like Redis Lists or the JSON module. Salvatore "antirez" Sanfilippo, the creator of Redis, proposed this array type with commands such as ARSET, ARGET, and ARGREP for efficient array manipulation.

<details><summary>References</summary>
<ul>
<li><a href="https://antirez.com/news/164">Redis array type: short story of a long development</a></li>
<li><a href="https://code.claude.com/docs/en/claude-code-on-the-web">Use Claude Code on the web - Claude Code Docs</a></li>

</ul>
</details>

**Tags**: `#redis`, `#databases`, `#data-structures`, `#wasm`, `#tools`

---

<a id="item-8"></a>
## [GitHub Apologizes, Details 30x Scaling Plan After Outages](https://github.blog/news-insights/company-news/an-update-on-github-availability/) ⭐️ 8.0/10

GitHub CTO Vlad Fedorov detailed two recent outages and announced a 30x scaling initiative, including migrating performance-sensitive code from Ruby to Go, offloading MySQL workloads, and transitioning to a multi-cloud architecture. The scaling plan addresses increasing demand from AI-driven workflows and aims to enhance GitHub's reliability and performance for its millions of developers, signaling a major architectural evolution. The April 23 merge queue bug impacted 658 repositories, producing incorrect commits when squash-merging. The April 27 search outage stemmed from an overloaded Elasticsearch cluster, suspected to be an attack, but Git operations remained stable. GitHub is now adding availability metrics to its status page and will publicly report all major incidents.

telegram · zaihuapd · May 5, 11:42

**Background**: A merge queue batches pull requests and runs CI checks to keep the main branch stable before merging. Squash merging combines multiple commits into one for a cleaner history. Elasticsearch is a distributed search engine that GitHub uses for code search, with a cluster being a group of cooperating nodes.

<details><summary>References</summary>
<ul>
<li><a href="https://developer.aliyun.com/article/765868">Elasticsearch集群模式知多少？ - 阿里云开发者社区</a></li>
<li><a href="https://segmentfault.com/p/1210000046311741">使用合并队列改进 GitHub 部署 - SegmentFault 思否</a></li>
<li><a href="https://blog.csdn.net/coder1994/article/details/80639404">使用git merge --squash，让commit变得优雅-CSDN博客</a></li>

</ul>
</details>

**Tags**: `#GitHub`, `#scalability`, `#infrastructure`, `#Go`, `#cloud migration`

---

<a id="item-9"></a>
## [Google DeepMind UK Staff Unionize to Protest Military AI Contracts](https://www.theverge.com/tech/923918/google-deepmind-union-bid-ai-military-israel) ⭐️ 8.0/10

Over 1,000 Google DeepMind employees in London voted to form a union to protest the company's military AI contracts with the US Department of Defense and Israel. They demand ethical oversight and threaten a research strike affecting Gemini if ignored. This marks a significant escalation in AI worker activism, directly linking unionization to ethical AI deployment. A strike could disrupt development of Gemini, Google's flagship AI product, underscoring growing tensions between tech workers' values and military contracts. The workers's demands include a pledge from Google to not develop weapons or surveillance tech, an independent ethics oversight body, and the right to refuse projects on moral grounds. Google previously fired over 50 employees in 2024 for protesting Project Nimbus, a $1.2 billion cloud and AI contract with Israel.

telegram · zaihuapd · May 5, 12:36

**Background**: Gemini is Google's flagship generative AI system powering chatbots and virtual assistants. Project Nimbus is a $1.2 billion cloud and AI contract between Google, Amazon, and the Israeli government, criticized for enabling military applications. Google has faced employee protests over military contracts before, notably the 2018 Project Maven controversy involving AI for drone warfare.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Gemini_AI">Gemini AI</a></li>
<li><a href="https://en.wikipedia.org/wiki/Project_Nimbus">Project Nimbus - Wikipedia</a></li>
<li><a href="https://www.aljazeera.com/news/2024/4/23/what-is-project-nimbus-and-why-are-google-workers-protesting-israel-deal">What is Project Nimbus, and why are Google workers protesting ... Project Nimbus: Complete Edition on Steam Exclusive: Google Workers Revolt Over $1.2 Billion Israel ... What is Project Nimbus? Google's $1.2bn Israel Deal Explained Google fires 28 workers over Project Nimbus contract with ... The Hidden Ties Between Google and Amazon’s Project Nimbus ...</a></li>

</ul>
</details>

**Tags**: `#AI ethics`, `#worker organization`, `#Google DeepMind`, `#military AI`, `#research strike`

---

<a id="item-10"></a>
## [Anthropic commits $200B to Google Cloud over 5 years](https://www.theinformation.com/articles/anthropic-commits-spending-200-billion-googles-cloud-chips?utm_source=chatgpt.com) ⭐️ 8.0/10

Anthropic has committed to spending $200 billion on Google Cloud services over five years, and has secured multi-gigawatt TPU capacity through a deal with Broadcom. Alphabet also plans to invest up to $40 billion in Anthropic at a $350 billion valuation. This deal cements a strategic partnership between a leading AI safety company and a major cloud provider, signaling a massive scale-up of AI infrastructure and potentially reshaping industry competition. It highlights the enormous capital required for next-generation AI. The $200 billion represents over 40% of Google Cloud's disclosed backlog. The TPU capacity deal with Broadcom targets multiple gigawatts, expected online from 2027. Alphabet's investment values Anthropic at $350 billion.

telegram · zaihuapd · May 6, 03:53

**Background**: Anthropic is an AI company known for the Claude family of large language models and a strong emphasis on AI safety. TPUs (Tensor Processing Units) are Google's custom AI accelerator chips optimized for neural network workloads. Gigawatt-scale data centers are being built to meet the immense power demands of advanced AI training and inference.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anthropic">Anthropic - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Tensor_Processing_Unit">Tensor Processing Unit - Wikipedia</a></li>
<li><a href="https://www.datacenters.com/news/gigawatt-data-center-campuses-are-becoming-the-new-hyperscale-standard">Gigawatt Data Center Campuses Are Becoming the New Hyperscale ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#cloud computing`, `#Anthropic`, `#Google Cloud`, `#business`

---