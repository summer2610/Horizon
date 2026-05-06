---
layout: default
title: "Horizon Summary: 2026-05-06 (EN)"
date: 2026-05-06
lang: en
---

> From 45 items, 14 important content pieces were selected

---

1. [Zuckerberg Personally Authorized Meta's AI Copyright Infringement](#item-1) ⭐️ 9.0/10
2. [SGLang v0.5.11: CUDA 13, Spec Decode V2, Radix Cache for Disaggregation](#item-2) ⭐️ 8.0/10
3. [.de TLD Outage Caused by DNSSEC Signature Failure](#item-3) ⭐️ 8.0/10
4. [Gemma 4 Gains Multi-Token Prediction Drafters for 3x Faster Inference](#item-4) ⭐️ 8.0/10
5. [Computer Use is 45x more expensive than structured APIs](#item-5) ⭐️ 8.0/10
6. [Three Inverse Laws of AI Proposed to Guide Human Responsibility](#item-6) ⭐️ 8.0/10
7. [Chrome Silently Installs 4GB Gemini Nano AI Model](#item-7) ⭐️ 8.0/10
8. [Enterprise AI Accelerates Coding but Fails at Organizational Learning](#item-8) ⭐️ 8.0/10
9. [iOS 27 Introduces 'Create a Pass' Button in Apple Wallet](#item-9) ⭐️ 8.0/10
10. [Interactive Redis Array Playground in WebAssembly](#item-10) ⭐️ 8.0/10
11. [EU Finance Ministers Demand Access to Anthropic's Mythos AI](#item-11) ⭐️ 8.0/10
12. [GitHub Apologizes for Outages, Reveals 30x Scaling Plan](#item-12) ⭐️ 8.0/10
13. [OpenAI Releases GPT-5.3 Instant, Cuts Hallucination Up to 26.8%](#item-13) ⭐️ 8.0/10
14. [Edge stores all passwords in cleartext in memory during sessions](#item-14) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Zuckerberg Personally Authorized Meta's AI Copyright Infringement](https://variety.com/2026/digital/news/meta-ai-mark-zuckerberg-copyright-infringement-lawsuit-publishers-scott-turow-1236738383/) ⭐️ 9.0/10

Meta CEO Mark Zuckerberg has been personally accused in a lawsuit of authorizing and encouraging the use of copyrighted books to train Meta's AI models without permission. This case could set a legal precedent on whether corporate executives bear personal liability for AI copyright infringement, potentially reshaping data collection and model training practices across the tech industry. Court documents allege Zuckerberg 'personally authorized and encouraged' the use of infringing content. Community reports indicate Meta ignored robots.txt and used multiple IP blocks to evade detection. The case echoes Anthropic's $1.5 billion settlement for similar piracy.

hackernews · spankibalt · May 5, 18:04 · [Discussion](https://news.ycombinator.com/item?id=48026207)

**Background**: Training large AI models requires massive datasets, and publishers allege that using copyrighted books without licenses is infringement. AI companies often argue fair use, claiming training is transformative. The Anthropic case, which settled for $1.5 billion, established that pirating works for AI training is still infringement even if the resulting model is transformative.

**Discussion**: Comments are split: some hope for personal liability and cite the Anthropic settlement as precedent; others argue AI training is fair use. A user reported Meta aggressively scraping a personal server while ignoring robots.txt. Broader debates touched on Aaron Swartz and the balance between copyright and open access.

**Tags**: `#copyright`, `#ai-training`, `#legal`, `#meta`, `#lawsuit`

---

<a id="item-2"></a>
## [SGLang v0.5.11: CUDA 13, Spec Decode V2, Radix Cache for Disaggregation](https://github.com/sgl-project/sglang/releases/tag/v0.5.11) ⭐️ 8.0/10

SGLang v0.5.11 upgrades to CUDA 13.0 and PyTorch 2.11, enables Speculative Decoding V2 by default for reduced CPU overhead, introduces Decode Radix Cache for prefill/decode disaggregation to recover TTFT savings, and adds support for new models like Gemma 4, GLM-5.1, and Qwen3.6. These upgrades and optimizations substantially improve LLM serving throughput and latency, especially for large-scale deployments leveraging disaggregation and speculative decoding, making SGLang a more competitive open-source inference engine. Speculative Decoding V2 uses overlap scheduling to hide CPU overhead; the decode radix cache enables prefix caching on the decode side under prefill/decode disaggregation; and new LoRA support for DeepSeek-V3 and Kimi-K2 requires manual enabling via environment variables.

github · Kangyan-Zhou · May 5, 21:28

**Background**: Speculative decoding is an inference optimization that uses a small draft model to propose multiple tokens, which are then verified in parallel by the large model, reducing latency. Radix caching stores computed prefix activations in a trie structure for reuse across requests, saving computation. Prefill/decode disaggregation separates the prompt processing (prefill) from token generation (decode) stages across different GPUs for better resource utilization. CUDA and PyTorch upgrades unlock new GPU kernel optimizations.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Speculative_decoding">Speculative decoding</a></li>
<li><a href="https://www.lmsys.org/blog/2024-12-04-sglang-v0-4/">SGLang v0.4: Zero-Overhead Batch Scheduler, Cache-Aware Load Balancer, Faster Structured Outputs - LMSYS Blog | LMSYS Org</a></li>
<li><a href="https://docs.ray.io/en/latest/serve/llm/architecture/serving-patterns/prefill-decode.html">Prefill-decode disaggregation — Ray 2.55.1</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#inference`, `#SGLang`, `#release`, `#performance`

---

<a id="item-3"></a>
## [.de TLD Outage Caused by DNSSEC Signature Failure](https://dnssec-analyzer.verisignlabs.com/nic.de) ⭐️ 8.0/10

The .de top-level domain experienced a widespread outage due to an invalid DNSSEC RRSIG signature for an NSEC3 record, causing all validating resolvers to return SERVFAIL for .de domains. This outage highlights how a single DNSSEC misconfiguration can make millions of domains unreachable for security-conscious users, demonstrating the fragility and trade-offs between security and availability. The broken signature covered a specific NSEC3 record with key tag 33834; validators reported a malformed signature via Extended DNS Error. Cloudflare disabled validation on 1.1.1.1 until the issue was resolved.

hackernews · warpspin · May 5, 20:16 · [Discussion](https://news.ycombinator.com/item?id=48027897)

**Background**: DNSSEC adds cryptographic signatures to DNS records to prevent spoofing. Validating resolvers check these signatures; if invalid, they return SERVFAIL. NSEC3 records prove that a domain does not exist, and RRSIG records hold the signatures.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/DNSSEC">DNSSEC</a></li>
<li><a href="https://www.cloudflare.com/learning/dns/dnssec/how-dnssec-works/">How does DNSSEC work? - Cloudflare</a></li>

</ul>
</details>

**Discussion**: Commenters quickly diagnosed the DNSSEC signature error, noting DENIC's social post about a team party and Cloudflare's disabling of validation. The absence of the usual 'tptacek DNSSEC rant' was also remarked upon.

**Tags**: `#DNSSEC`, `#DNS`, `#outage`, `#TLD`, `#networking`

---

<a id="item-4"></a>
## [Gemma 4 Gains Multi-Token Prediction Drafters for 3x Faster Inference](https://blog.google/innovation-and-ai/technology/developers-tools/multi-token-prediction-gemma-4/) ⭐️ 8.0/10

Google has released multi-token prediction (MTP) drafters for the open-weight Gemma 4 model family, delivering up to 3x faster inference while maintaining competitive benchmark performance. This optimization substantially reduces latency for local and self-hosted models, making high-performance AI more accessible on consumer-grade hardware and lowering the cost of deployment. The MTP drafters employ speculative decoding to predict multiple future tokens in parallel, slashing autoregressive overhead. Integration into toolkits like llama.cpp is underway, though fitting larger Gemma variants with vision and drafter models into a single 24GB GPU remains challenging.

hackernews · amrrs · May 5, 16:14 · [Discussion](https://news.ycombinator.com/item?id=48024540)

**Background**: Multi-token prediction is a speculative decoding technique where a lightweight drafter model proposes several tokens, and the main model verifies them in one go, reducing sequential computation. Gemma 4 is Google's latest open-weight large language model, and llama.cpp is a widely used C/C++ library for efficient local LLM inference across diverse hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/developers-tools/multi-token-prediction-gemma-4/">Multi-token-prediction in Gemma 4 - The Keyword</a></li>
<li><a href="https://claypier.com/en/gemma-4-mtp-drafter-launch/">Google Releases MTP Drafters for Gemma 4, Boosting Inference ...</a></li>
<li><a href="https://github.com/ggml-org/llama.cpp">GitHub - ggml-org/llama.cpp: LLM inference in C/C++</a></li>

</ul>
</details>

**Discussion**: Users praised Gemma's token efficiency and speed, often comparing it favorably to models like Qwen in latency-sensitive tasks. Concerns centered on fitting larger models within 24GB VRAM, especially with added components like vision and drafters. The performance leap was likened to the jump from 300 baud to 1200 baud modems, evoking a sense of rapid progress.

**Tags**: `#multi-token-prediction`, `#gemma-4`, `#inference-acceleration`, `#open-source-models`, `#llama.cpp`

---

<a id="item-5"></a>
## [Computer Use is 45x more expensive than structured APIs](https://reflex.dev/blog/computer-use-is-45x-more-expensive-than-structured-apis/) ⭐️ 8.0/10

A new analysis from reflex.dev reveals that using computer vision-based browser automation (like Anthropic's Computer Use) for AI agents costs 45 times more than leveraging structured APIs for web interactions. This stark cost differential could shift industry practices toward API-first agent development, saving significant operational costs, and underscores the importance of accessible structured data for efficient AI interactions. The 45x figure likely accounts for the overhead of image processing and simulated input in computer use, which requires many more API calls and tokens, while structured APIs fetch data directly via lightweight HTTP requests.

hackernews · palashawas · May 5, 16:34 · [Discussion](https://news.ycombinator.com/item?id=48024859)

**Background**: Computer Use, pioneered by Anthropic for Claude models, allows AI agents to control computers by visually interpreting screenshots and simulating mouse/keyboard actions. Structured APIs, such as REST, provide machine-readable data directly. Computer use is flexible but computationally expensive, making it a last resort when no API exists.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/3-5-models-and-computer-use">Introducing computer use, a new Claude 3.5 Sonnet, and ...</a></li>
<li><a href="https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool">Computer use tool - Claude API Docs</a></li>
<li><a href="https://medium.com/@shuvro_25220/understanding-the-anthropic-computer-use-model-76f84022ee4f">Understanding the Anthropic ‘Computer Use’ model | by Shuvro @ Nimesa | Medium</a></li>

</ul>
</details>

**Discussion**: Community members broadly agree with the 45x claim, emphasizing that computer use should be a last resort. Some note that anti-agent techniques (randomized elements, forced scrolling) worsen the gap, while others propose accessibility APIs as cheaper alternatives. A few recall past efforts like HATEOAS that aimed to make APIs human-usable.

**Tags**: `#AI agents`, `#web automation`, `#cost analysis`, `#structured APIs`, `#accessibility`

---

<a id="item-6"></a>
## [Three Inverse Laws of AI Proposed to Guide Human Responsibility](https://susam.net/inverse-laws-of-robotics.html) ⭐️ 8.0/10

On January 12, 2026, Susam Pal published an article proposing three 'Inverse Laws of AI' that shift the focus from constraining AI systems to guiding human conduct: humans must not anthropomorphize AI, must not blindly trust AI outputs, and must not abdicate responsibility to AI. This framing addresses the critical need for human accountability in AI interactions, countering the industry trend of designing AI that encourages emotional dependence and over-trust. It promotes a necessary cultural shift toward responsible AI use. The laws are explicitly inverse to Asimov's famous robot laws, targeting human behavior rather than machine programming. They concede that no finite set of rules can ensure AI safety and that anthropomorphism is inevitable, so design must anticipate human tendencies.

hackernews · blenderob · May 5, 15:27 · [Discussion](https://news.ycombinator.com/item?id=48023861)

**Background**: The concept draws upon Isaac Asimov's Three Laws of Robotics, which fictionalized embedded constraints in robots. However, modern AI systems like LLMs exhibit human-like text but lack understanding, leading to anthropomorphism and misuse. The 'inverse' approach echoes an early IBM training principle from 1979: 'A computer can never be held accountable, therefore a computer must never make a management decision.'

<details><summary>References</summary>
<ul>
<li><a href="https://susam.net/inverse-laws-of-robotics.html">Three Inverse Laws of AI and Robotics</a></li>
<li><a href="https://news.ycombinator.com/item?id=48023861">Three Inverse Laws of AI | Hacker News</a></li>

</ul>
</details>

**Discussion**: Community reaction was divided: many argued that anthropomorphizing AI is an inherent human trait that cannot be suppressed, making the first law impractical. Others pointed out that providers incentivize human-like behavior in AI, so the responsibility partly lies with designers. Some commenters also asserted that AI safety may be inherently impossible, echoing the article's acknowledgment of rules' limitations.

**Tags**: `#AI Ethics`, `#Human-AI Interaction`, `#Anthropomorphism`, `#AI Safety`, `#Asimov's Laws`

---

<a id="item-7"></a>
## [Chrome Silently Installs 4GB Gemini Nano AI Model](https://www.thatprivacyguy.com/blog/chrome-silent-nano-install/) ⭐️ 8.0/10

Google Chrome is silently installing a roughly 4 GB on-device AI model, Gemini Nano, as part of its update. This model enables local AI features such as text translation and the Prompt API, but without explicit user consent. The lack of transparency raises serious privacy and consent issues, as users expect updates to respect their control. At scale, it wastes disk space and bandwidth, especially in managed environments, and sets a dangerous precedent for hidden AI deployment. The model lands in AppData/Local/Google/Chrome/UserData/OptGuideOnDeviceModel (CPU ~2.7 GB, GPU ~4.0 GB), and Chrome re-downloads it automatically if deleted. The Prompt API flag allows web pages to trigger the download, introducing potential for abuse.

hackernews · john-doe · May 5, 07:34 · [Discussion](https://news.ycombinator.com/item?id=48019219)

**Background**: Gemini Nano is Google's smallest on-device AI model, designed for offline tasks like translation and text generation, originally integrated into Android and Pixel devices. Chrome's built-in AI features use such models to process data locally, avoiding cloud transmissions for privacy.

<details><summary>References</summary>
<ul>
<li><a href="https://www.thatprivacyguy.com/blog/chrome-silent-nano-install/">Google Chrome silently installs a 4 GB AI model on your device without consent. At a billion-device scale the climate costs are insane. — That Privacy Guy!</a></li>
<li><a href="https://www.reddit.com/r/browsers/comments/1t4d0g7/google_chrome_silently_installs_a_4_gb_ai_model/">r/browsers on Reddit: Google Chrome silently installs a 4 GB AI model on your device without user consent & Re-downloads it if the user removes it manually.</a></li>
<li><a href="https://developer.chrome.com/docs/ai/built-in">Built-in AI | AI on Chrome | Chrome for Developers</a></li>

</ul>
</details>

**Discussion**: Opinions are split: some see it as a normal software component like a spellcheck dictionary, while others criticize the large download and worry about system admin burdens. Many view it as another example of Google overreach, urging users to drop Chrome.

**Tags**: `#privacy`, `#chrome`, `#ai`, `#user-consent`, `#browser`

---

<a id="item-8"></a>
## [Enterprise AI Accelerates Coding but Fails at Organizational Learning](https://www.robert-glaser.de/when-everyone-has-ai-and-the-company-still-learns-nothing/) ⭐️ 8.0/10

The article argues that enterprise AI tools like GitHub Copilot boost individual developer productivity, but organizational learning is stifled by slow post-development processes and a lack of incentives for sharing knowledge. This highlights a critical gap between individual productivity gains and systemic improvement, suggesting that without addressing bottlenecks and incentive structures, AI adoption may not translate into broader organizational benefits. Specific bottlenecks include infrastructure provisioning, testing, sign-offs, change management, and deployment scheduling, which cause code to take 6-12 months to reach production, and AI exacerbates these by increasing the volume of changes queued.

hackernews · youngbrioche · May 5, 09:30 · [Discussion](https://news.ycombinator.com/item?id=48020063)

**Background**: In large enterprises, software development involves not just writing code but also stages like testing, security review, and deployment, often governed by strict processes to ensure reliability and compliance. These processes can be time-consuming, and accelerating only the coding phase may create downstream queues. Organizational learning refers to the collective ability to capture and reuse knowledge, which can be hindered when individual gains remain siloed.

**Discussion**: Community comments largely agree, noting that AI tools primarily benefit developers but can overwhelm downstream processes, and that engineers have little incentive to share their productivity hacks due to lack of recognition and fear of being 'squeezed' for more output. Some express pessimism, viewing AI as a profit-driven tool rather than genuine innovation.

**Tags**: `#AI`, `#enterprise-software`, `#developer-productivity`, `#organizational-learning`, `#hackernews-discussion`

---

<a id="item-9"></a>
## [iOS 27 Introduces 'Create a Pass' Button in Apple Wallet](https://walletwallet.alen.ro/blog/ios-27-wallet-create-pass/) ⭐️ 8.0/10

iOS 27 adds a 'Create a Pass' button to Apple Wallet, enabling users to easily create and add custom passes such as gym memberships or library cards without needing a third-party app. This addresses a 14-year usability gap, potentially boosting digital pass adoption by empowering users and small businesses to create passes directly, without requiring dedicated app development. The feature is limited to iPhone, and while Google Wallet has offered similar pass creation for years, it remains to be seen whether this will overcome longstanding developer adoption barriers for Apple Wallet passes.

hackernews · alentodorov · May 5, 12:28 · [Discussion](https://news.ycombinator.com/item?id=48021561)

**Background**: Apple Wallet passes are digital representations of physical cards, tickets, and coupons, created using PassKit. Since their introduction in 2012, creating a pass required a developer to design and sign it, often necessitating a companion app. This new feature aims to simplify creation for end-users directly within Wallet.

**Discussion**: Community reactions are mixed: many praise the addition as a long-overdue fix, but others criticize the Wallet UI for poor multi-card handling and note that Google Wallet already offered this. Some recall Apple previously removed a Pass Creator app, questioning its commitment.

**Tags**: `#iOS`, `#Apple Wallet`, `#user experience`, `#mobile payments`, `#developer adoption`

---

<a id="item-10"></a>
## [Interactive Redis Array Playground in WebAssembly](https://simonwillison.net/2026/May/4/redis-array/#atom-everything) ⭐️ 8.0/10

Simon Willison created an interactive playground that runs a WebAssembly-compiled Redis instance in the browser, allowing users to explore the new array data type proposed in Salvatore Sanfilippo's PR #15162. This new native array type, with its rich command set including server-side regex search via ARGREP, could expand Redis's utility for complex data operations, and the playground provides immediate hands-on access for developers to evaluate and provide feedback. The playground showcases commands like ARGREP, ARSET, and ARGETRANGE, using Salvatore's branch compiled to WebAssembly. ARGREP leverages the TRE regex library for efficient server-side pattern matching. The playground was built using Claude Code for web.

rss · Simon Willison · May 4, 15:53

**Background**: Redis is an in-memory data structure store often used as a database, cache, and message broker, offering built-in types like strings and lists. Salvatore Sanfilippo, Redis's original creator, now proposes a native array type with advanced operations. WebAssembly (WASM) is a binary instruction format that allows compiled code to run in web browsers at near-native speeds, enabling interactive demos like this.

<details><summary>References</summary>
<ul>
<li><a href="https://redis.io/docs/latest/develop/data-types/">Redis data types | Docs</a></li>
<li><a href="https://en.wikipedia.org/wiki/WebAssembly">WebAssembly</a></li>

</ul>
</details>

**Tags**: `#Redis`, `#array`, `#playground`, `#WebAssembly`, `#data structures`

---

<a id="item-11"></a>
## [EU Finance Ministers Demand Access to Anthropic's Mythos AI](https://www.bloomberg.com/news/articles/2026-05-04/euro-finance-chiefs-want-mythos-ai-access-to-prepare-defenses) ⭐️ 8.0/10

On May 4, 2026, Eurozone finance ministers urged Anthropic to provide European companies with access to its unreleased Mythos AI model for security risk assessment. This highlights the growing geopolitical tension over powerful AI systems, as Europe seeks to avoid falling behind the US in defensive capabilities against AI-driven cyber threats. Mythos is reportedly capable of discovering vulnerabilities and backdoors in institutional systems, and the White House has previously opposed expanding access beyond a limited group.

telegram · zaihuapd · May 5, 03:30

**Background**: Mythos is an unreleased AI model developed by Anthropic, considered too dangerous for public release due to its advanced capabilities. It has triggered emergency responses from central banks and intelligence agencies globally, as it can potentially identify and exploit security flaws in critical systems.

<details><summary>References</summary>
<ul>
<li><a href="https://www.scientificamerican.com/article/what-is-mythos-and-why-are-experts-worried-about-anthropics-ai-model/">What is Mythos, Anthropic’s unreleased AI model, and how ...</a></li>
<li><a href="https://www.nytimes.com/2026/04/22/technology/anthropics-mythos-ai.html">Anthropic’s New Mythos A.I. Model Sets Off Global Alarms ...</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#AI safety`, `#Mythos AI`, `#Anthropic`, `#EU regulation`

---

<a id="item-12"></a>
## [GitHub Apologizes for Outages, Reveals 30x Scaling Plan](https://github.blog/news-insights/company-news/an-update-on-github-availability/) ⭐️ 8.0/10

GitHub CTO Vlad Fedorov apologized for the April 23 merge queue bug and April 27 search outage, and announced a 30x scaling plan migrating performance-sensitive code from Ruby to Go and shifting database and infrastructure to Azure multi-cloud. This scaling plan signals GitHub's commitment to reliability as AI workloads grow, and the migration to Go and Azure aligns with modern cloud-native practices, potentially improving performance and resilience for millions of developers. The merge queue incident affected 658 repositories and caused erroneous squash merge commits without data loss; the search outage was linked to an Elasticsearch overload potentially from an attack, but core Git operations remained stable. GitHub will now publish availability metrics and report all incidents.

telegram · zaihuapd · May 5, 11:42

**Background**: GitHub's original application is a Ruby on Rails monolithic architecture, where all components are tightly coupled. Go (Golang) is a compiled language offering better performance and concurrency, making it ideal for scaling. Elasticsearch is a distributed search engine used for repository search. Squash merge combines multiple commits into one, and a bug caused incorrect results during the incident. Azure multi-cloud strategy involves leveraging Microsoft Azure alongside other providers to enhance reliability.

<details><summary>References</summary>
<ul>
<li><a href="https://graphite.com/guides/git-merge-squash">Git merge squash - Graphite</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elasticsearch">Elasticsearch</a></li>
<li><a href="https://www.geeksforgeeks.org/system-design/monolithic-architecture-system-design/">Monolithic Architecture - GeeksforGeeks</a></li>

</ul>
</details>

**Tags**: `#github`, `#infrastructure`, `#scaling`, `#go`, `#multicloud`

---

<a id="item-13"></a>
## [OpenAI Releases GPT-5.3 Instant, Cuts Hallucination Up to 26.8%](https://t.me/zaihuapd/41231) ⭐️ 8.0/10

OpenAI has launched GPT-5.3 Instant, an update to ChatGPT's everyday conversation model, which reduces unnecessary refusals, improves web search result quality, and lowers hallucination rates. Internal evaluations show hallucination reductions of up to 26.8% in high-risk domains like healthcare, law, and finance when web search is enabled, compared to the previous generation. This reduction in hallucination rates makes AI more reliable for critical fields where factual accuracy is essential, potentially increasing trust and adoption in professional settings. It addresses a major barrier to deploying LLMs in high-stakes applications. The model also improves without web search, reducing hallucinations by 19.7% using internal knowledge. In user feedback-based evaluations, reductions were 22.5% with web search and 9.6% without. GPT-5.3 Instant is available starting today to all ChatGPT users.

telegram · zaihuapd · May 5, 17:06

**Background**: GPT-5.3 Instant is part of OpenAI's GPT-5.3 family, succeeding GPT-5.2 Instant. AI hallucination refers to generated text that is false or misleading, a known challenge in large language models. Reducing hallucinations is crucial for safe deployment in domains like medicine and law. The improvements incorporate better web search integration and refined training to minimize factual errors.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/gpt-5-3-instant/">GPT-5.3 Instant: Smoother, more useful everyday conversations</a></li>
<li><a href="https://en.wikipedia.org/wiki/AI_hallucination">AI hallucination</a></li>

</ul>
</details>

**Tags**: `#AI`, `#OpenAI`, `#GPT-5`, `#hallucination`, `#natural language processing`

---

<a id="item-14"></a>
## [Edge stores all passwords in cleartext in memory during sessions](https://cybernews.com/security/microsoft-edge-loads-cleartext-passwords-to-memory/) ⭐️ 8.0/10

Security researcher Tom Jøran Sønstebyseter Rønning discovered that Microsoft Edge decrypts and loads all saved passwords into memory in cleartext for the entire session, even if the user never visits those sites. Unlike other Chromium browsers such as Chrome, which use application-bound encryption and only decrypt passwords on demand, Edge exposes credentials throughout the session. This design flaw significantly raises the risk of credential theft, as attackers with administrative privileges can dump memory and extract all stored passwords. It particularly endangers enterprise environments using terminal servers, where multiple users' sessions and passwords could be compromised at once. Edge keeps passwords in cleartext even if the user never visits the associated websites, and Microsoft has confirmed this behavior is by design. A proof-of-concept tool has been released that can extract these cleartext credentials from Edge's process memory.

telegram · zaihuapd · May 5, 23:31

**Background**: Application-bound encryption (ABE) is a security feature in Chrome that ties encryption keys to the specific application, preventing other processes from retrieving them. Chrome decrypts a saved password only when the user visits a login page and re-encrypts it immediately afterward. By not implementing ABE and keeping all passwords in cleartext memory, Edge makes it trivial for malware or attackers with elevated privileges to harvest credentials.

<details><summary>References</summary>
<ul>
<li><a href="https://cybernews.com/security/microsoft-edge-loads-cleartext-passwords-to-memory/">Edge keeps unencrypted passwords in memory | Cybernews</a></li>
<li><a href="https://www.darkreading.com/cyber-risk/microsoft-edge-passwords-enterprise-risk">Microsoft Edge Stores Passwords in Process Memory, Posing Risk</a></li>
<li><a href="https://cyberinsider.com/poc-tool-extracts-cleartext-passwords-from-microsoft-edge-memory/">PoC tool extracts cleartext passwords from Microsoft Edge memory</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#browser-security`, `#microsoft-edge`, `#password-security`, `#vulnerability`

---