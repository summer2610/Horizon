---
layout: default
title: "Horizon Summary: 2026-05-06 (ZH)"
date: 2026-05-06
lang: zh
---

> From 45 items, 14 important content pieces were selected

---

1. [扎克伯格被控 AI 训练侵权主使](#item-1) ⭐️ 9.0/10
2. [SGLang v0.5.11 发布：CUDA 13、推测解码 V2、分离式基数缓存](#item-2) ⭐️ 8.0/10
3. [.de 顶级域名因 DNSSEC 签名故障中断](#item-3) ⭐️ 8.0/10
4. [Gemma 4 借助多 token 预测草稿器实现 3 倍推理加速](#item-4) ⭐️ 8.0/10
5. [Computer Use 成本是结构化 API 的 45 倍](#item-5) ⭐️ 8.0/10
6. [提出 AI 三项逆定律以指导人类责任](#item-6) ⭐️ 8.0/10
7. [Chrome 悄无声息安装 4GB AI 模型，用户未同意](#item-7) ⭐️ 8.0/10
8. [企业 AI 加速编码却未能促进组织学习](#item-8) ⭐️ 8.0/10
9. [iOS 27 为 Apple 钱包带来“创建凭证”按钮](#item-9) ⭐️ 8.0/10
10. [WebAssembly 驱动的 Redis 数组交互式实验场](#item-10) ⭐️ 8.0/10
11. [欧盟财长要求访问 Anthropic 的 Mythos AI 模型](#item-11) ⭐️ 8.0/10
12. [GitHub 就近期故障致歉并披露 30 倍扩容计划](#item-12) ⭐️ 8.0/10
13. [OpenAI 发布 GPT-5.3 Instant，幻觉率最高降 26.8%](#item-13) ⭐️ 8.0/10
14. [Edge 在会话期间于内存中明文保存所有密码](#item-14) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [扎克伯格被控 AI 训练侵权主使](https://variety.com/2026/digital/news/meta-ai-mark-zuckerberg-copyright-infringement-lawsuit-publishers-scott-turow-1236738383/) ⭐️ 9.0/10

Meta 公司 CEO 马克·扎克伯格被个人指控亲自授权并鼓励使用盗版书籍训练 AI 模型，涉嫌侵犯版权。 此案可能确立企业高管在 AI 版权侵权中是否需要承担个人责任的法律先例，或将重塑整个科技行业的数据收集与模型训练规范。 法庭文件称扎克伯格“亲自批准并鼓励”使用侵权材料；社区反馈指出 Meta 无视 robots.txt 协议并以多 IP 段规避限制。此前 Anthropic 因类似盗版行为以 15 亿美元和解。

hackernews · spankibalt · May 5, 18:04 · [社区讨论](https://news.ycombinator.com/item?id=48026207)

**背景**: 训练大模型需海量数据，出版商指控未经许可使用版权书籍属侵权。AI 公司通常以“合理使用”抗辩，主张训练属转换性目的。Anthropic 案以 15 亿美元和解，确认即使用于 AI 训练的盗版行为亦构成侵权。

**社区讨论**: 社区评论分歧明显：有人期待扎克伯格个人担责并类比 Anthropic 和解案；也有观点坚持 AI 训练属合理使用。技术用户揭露 Meta 无视 robots.txt 大肆抓取个人服务器数据。讨论还延伸至 Aaron Swartz 案与知识产权开放争议。

**标签**: `#copyright`, `#ai-training`, `#legal`, `#meta`, `#lawsuit`

---

<a id="item-2"></a>
## [SGLang v0.5.11 发布：CUDA 13、推测解码 V2、分离式基数缓存](https://github.com/sgl-project/sglang/releases/tag/v0.5.11) ⭐️ 8.0/10

SGLang v0.5.11 升级至 CUDA 13.0 和 PyTorch 2.11，默认启用推测解码 V2 以降低 CPU 开销，并为 prefill/decode 分离部署引入 Decode Radix Cache，恢复长共享前缀的 TTFT 优势，同时支持 Gemma 4、GLM-5.1、Qwen3.6 等新模型。 这些升级和优化显著提升了 LLM 服务的吞吐量和延迟表现，尤其对于利用分离部署和推测解码的大规模场景，使 SGLang 成为更具竞争力的开源推理引擎。 推测解码 V2 通过重叠调度隐藏 CPU 开销；分离式基数缓存使得在 prefill/decode 分离架构下 decode 端也能利用前缀缓存；对 DeepSeek-V3 和 Kimi-K2 的 LoRA 支持需要通过环境变量手工启用。

github · Kangyan-Zhou · May 5, 21:28

**背景**: 推测解码是一种推理优化技术，利用小型 draft 模型生成多个候选 token，然后由大模型并行验证，从而减少延迟。Radix 缓存将计算好的前缀激活值以基数树结构存储，供不同请求复用，节省计算。Prefill/decode 分离将提示词处理（prefill）和 token 生成（decode）分配到不同 GPU 上，提升资源利用率。CUDA 和 PyTorch 的升级为新的 GPU 内核优化提供了条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Speculative_decoding">Speculative decoding</a></li>
<li><a href="https://www.lmsys.org/blog/2024-12-04-sglang-v0-4/">SGLang v0.4: Zero-Overhead Batch Scheduler, Cache-Aware Load Balancer, Faster Structured Outputs - LMSYS Blog | LMSYS Org</a></li>
<li><a href="https://docs.ray.io/en/latest/serve/llm/architecture/serving-patterns/prefill-decode.html">Prefill-decode disaggregation — Ray 2.55.1</a></li>

</ul>
</details>

**标签**: `#LLM`, `#inference`, `#SGLang`, `#release`, `#performance`

---

<a id="item-3"></a>
## [.de 顶级域名因 DNSSEC 签名故障中断](https://dnssec-analyzer.verisignlabs.com/nic.de) ⭐️ 8.0/10

.de 顶级域名因 DENIC 发布了一个无效的 DNSSEC RRSIG 签名（针对 NSEC3 记录，密钥标签为 33834）而发生大面积中断，导致所有启用 DNSSEC 验证的解析器为.de 域名返回 SERVFAIL 错误。 这次中断凸显了 DNSSEC 配置错误可使数百万个域名无法访问，体现了安全与可用性之间的脆弱平衡。 问题签名覆盖一个特定 NSEC3 记录，密钥标签 33834，验证器通过扩展 DNS 错误报告签名畸形。Cloudflare 在 1.1.1.1 上暂时禁用了 DNSSEC 验证。

hackernews · warpspin · May 5, 20:16 · [社区讨论](https://news.ycombinator.com/item?id=48027897)

**背景**: DNSSEC 为 DNS 记录添加数字签名以防止欺骗。验证解析器检查签名，若无效则返回 SERVFAIL。NSEC3 记录用于证明域名不存在，RRSIG 记录存放签名。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/DNSSEC">DNSSEC</a></li>
<li><a href="https://www.cloudflare.com/learning/dns/dnssec/how-dnssec-works/">How does DNSSEC work? - Cloudflare</a></li>

</ul>
</details>

**社区讨论**: 评论者迅速诊断出 DNSSEC 签名错误，并注意到 DENIC 团队聚会的社交帖子和 Cloudflare 禁用验证。还提到典型的“tptacek DNSSEC 批判”缺失。

**标签**: `#DNSSEC`, `#DNS`, `#outage`, `#TLD`, `#networking`

---

<a id="item-4"></a>
## [Gemma 4 借助多 token 预测草稿器实现 3 倍推理加速](https://blog.google/innovation-and-ai/technology/developers-tools/multi-token-prediction-gemma-4/) ⭐️ 8.0/10

谷歌为开源的 Gemma 4 模型系列发布了多 token 预测（MTP）草稿器，在保持有竞争力的基准性能的同时，将推理速度提升了最多 3 倍。 这一优化大幅降低了本地和自托管模型的延迟，使得高性能 AI 在消费级硬件上更加易于使用，并降低了部署成本。 MTP 草稿器利用推测解码并行预测多个未来 token，大幅减少了自回归生成的开销。将其集成到 llama.cpp 等工具的工作正在进行中，但将较大的 Gemma 变体连同视觉模型和草稿器放入单个 24GB GPU 中仍然具有挑战性。

hackernews · amrrs · May 5, 16:14 · [社区讨论](https://news.ycombinator.com/item?id=48024540)

**背景**: 多 token 预测是一种推测解码技术，通过轻量级草稿器模型提前生成多个候选 token，再由主模型一次性验证，从而减少串行计算。Gemma 4 是谷歌最新的开源大语言模型系列，llama.cpp 则是一个广泛使用的 C/C++ 库，可在多种硬件上实现高效的本地 LLM 推理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/developers-tools/multi-token-prediction-gemma-4/">Multi-token-prediction in Gemma 4 - The Keyword</a></li>
<li><a href="https://claypier.com/en/gemma-4-mtp-drafter-launch/">Google Releases MTP Drafters for Gemma 4, Boosting Inference ...</a></li>
<li><a href="https://github.com/ggml-org/llama.cpp">GitHub - ggml-org/llama.cpp: LLM inference in C/C++</a></li>

</ul>
</details>

**社区讨论**: 用户们称赞了 Gemma 的 token 效率和速度，经常在延迟敏感的任务中将其与 Qwen 等模型进行有利比较。担忧主要集中在将较大模型放入 24GB VRAM 内，尤其是在加入视觉和草稿器组件后。性能的飞跃被比作从 300 波特到 1200 波特调制解调器的升级，激起了对快速进步的感慨。

**标签**: `#multi-token-prediction`, `#gemma-4`, `#inference-acceleration`, `#open-source-models`, `#llama.cpp`

---

<a id="item-5"></a>
## [Computer Use 成本是结构化 API 的 45 倍](https://reflex.dev/blog/computer-use-is-45x-more-expensive-than-structured-apis/) ⭐️ 8.0/10

reflex.dev 的一项新分析显示，使用基于计算机视觉的浏览器自动化（如 Anthropic 的 Computer Use）的 AI 代理，其成本是使用等效结构化 API 进行网络交互的 45 倍。 这一巨大成本差异可能推动行业转向 API 优先的代理开发，从而节省大量运营成本，并凸显了可访问的结构化数据对于高效人工智能交互的重要性。 45 倍的成本差距很可能源于计算机使用中图像处理和模拟输入的开销，这需要更多的 API 调用和令牌，而结构化 API 则通过轻量级 HTTP 请求直接获取数据。

hackernews · palashawas · May 5, 16:34 · [社区讨论](https://news.ycombinator.com/item?id=48024859)

**背景**: Computer Use 由 Anthropic 为 Claude 模型首创，通过视觉解读屏幕截图并模拟鼠标/键盘操作来控制计算机。REST 等结构化 API 则直接提供机器可读的数据。Computer Use 灵活但计算成本高，通常在没有 API 可用时才作为最后手段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/3-5-models-and-computer-use">Introducing computer use, a new Claude 3.5 Sonnet, and ...</a></li>
<li><a href="https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool">Computer use tool - Claude API Docs</a></li>
<li><a href="https://medium.com/@shuvro_25220/understanding-the-anthropic-computer-use-model-76f84022ee4f">Understanding the Anthropic ‘Computer Use’ model | by Shuvro @ Nimesa | Medium</a></li>

</ul>
</details>

**社区讨论**: 社区普遍认同 45 倍的说法，强调计算机使用应作为最后手段。一些人指出反代理技术（随机化元素、强制滚动）会加剧差距，另一些人则提出将可访问性 API 作为更便宜的替代方案。少数人回忆起 HATEOAS 等过去旨在让 API 易于人类使用的努力。

**标签**: `#AI agents`, `#web automation`, `#cost analysis`, `#structured APIs`, `#accessibility`

---

<a id="item-6"></a>
## [提出 AI 三项逆定律以指导人类责任](https://susam.net/inverse-laws-of-robotics.html) ⭐️ 8.0/10

2026 年 1 月 12 日，Susam Pal 发表文章提出了三项“AI 逆定律”，将焦点从约束 AI 系统转移到指导人类行为：人类不得将 AI 拟人化，不得盲目信任 AI 输出，不得将责任推卸给 AI。 这一框架直指人机交互中人类责任的关键需求，对抗行业内设计 AI 时鼓励情感依赖和过度信任的趋势，推动了必要的文化转向，即负责任地使用 AI。 这些定律明确与阿西莫夫著名的机器人定律相逆，针对的是人类行为而非机器编程。它们承认没有有限规则集能确保 AI 安全，且拟人化不可避免，因此设计必须预见到人类倾向。

hackernews · blenderob · May 5, 15:27 · [社区讨论](https://news.ycombinator.com/item?id=48023861)

**背景**: 该概念借鉴了艾萨克·阿西莫夫的机器人三定律，这些定律虚构了内置在机器人中的约束。然而，现代 AI 系统如 LLM 表现出类人文本却缺乏理解，导致拟人化和误用。这种“逆”方法呼应了 1979 年 IBM 培训原则：“计算机永远不能承担责任，因此计算机绝不能做管理决策。”

<details><summary>参考链接</summary>
<ul>
<li><a href="https://susam.net/inverse-laws-of-robotics.html">Three Inverse Laws of AI and Robotics</a></li>
<li><a href="https://news.ycombinator.com/item?id=48023861">Three Inverse Laws of AI | Hacker News</a></li>

</ul>
</details>

**社区讨论**: 社区反应两极分化：许多人认为拟人化 AI 是人类固有特性，无法抑制，使第一项定律不切实际；另有人指出提供商在设计 AI 时鼓励类人行为，因此设计者也应承担部分责任。还有评论者断言 AI 安全可能本质上不可实现，与文章承认规则局限性相呼应。

**标签**: `#AI Ethics`, `#Human-AI Interaction`, `#Anthropomorphism`, `#AI Safety`, `#Asimov's Laws`

---

<a id="item-7"></a>
## [Chrome 悄无声息安装 4GB AI 模型，用户未同意](https://www.thatprivacyguy.com/blog/chrome-silent-nano-install/) ⭐️ 8.0/10

谷歌 Chrome 更新时悄无声息地安装约 4 GB 的设备端 AI 模型 Gemini Nano，用于本地 AI 功能（如文本翻译和 Prompt API），但未经用户明确同意。 缺乏透明度引发严重的隐私和同意问题，用户期望更新尊重其控制权。大规模静默安装浪费磁盘空间和带宽，尤其影响管理环境，并开创了隐藏式部署 AI 的危险先例。 模型下载到 AppData/Local/Google/Chrome/UserData/OptGuideOnDeviceModel（CPU 约 2.7 GB，GPU 约 4.0 GB），删除后 Chrome 会自动重新下载。Prompt API 标志允许网页触发下载，存在滥用风险。

hackernews · john-doe · May 5, 07:34 · [社区讨论](https://news.ycombinator.com/item?id=48019219)

**背景**: Gemini Nano 是谷歌最小的设备端 AI 模型，专为翻译和文本生成等离线任务设计，最初集成在安卓和 Pixel 设备中。Chrome 的内置 AI 功能利用此类模型在本地处理数据，避免云端传输以保护隐私。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.thatprivacyguy.com/blog/chrome-silent-nano-install/">Google Chrome silently installs a 4 GB AI model on your device without consent. At a billion-device scale the climate costs are insane. — That Privacy Guy!</a></li>
<li><a href="https://www.reddit.com/r/browsers/comments/1t4d0g7/google_chrome_silently_installs_a_4_gb_ai_model/">r/browsers on Reddit: Google Chrome silently installs a 4 GB AI model on your device without user consent & Re-downloads it if the user removes it manually.</a></li>
<li><a href="https://developer.chrome.com/docs/ai/built-in">Built-in AI | AI on Chrome | Chrome for Developers</a></li>

</ul>
</details>

**社区讨论**: 观点分歧：有人认为像拼写检查字典一样是正常软件组件，另一些人批评下载量过大，担心系统管理员负担。许多人视其为谷歌越权的又一例证，呼吁放弃 Chrome。

**标签**: `#privacy`, `#chrome`, `#ai`, `#user-consent`, `#browser`

---

<a id="item-8"></a>
## [企业 AI 加速编码却未能促进组织学习](https://www.robert-glaser.de/when-everyone-has-ai-and-the-company-still-learns-nothing/) ⭐️ 8.0/10

文章指出，像 GitHub Copilot 这样的企业 AI 工具提高了个人开发者的效率，但由于开发后的流程缓慢以及缺乏分享知识的激励机制，组织学习并未得到改善。 这揭示了个人效率提升与系统性改进之间的关键差距，表明若不解决瓶颈和激励结构问题，AI 的应用可能无法转化为更广泛的组织效益。 具体瓶颈包括基础设施配置、测试、审批、变更管理和部署调度，导致代码需要 6 到 12 个月才能上线，AI 通过增加排队变更的数量而加剧了这些问题。

hackernews · youngbrioche · May 5, 09:30 · [社区讨论](https://news.ycombinator.com/item?id=48020063)

**背景**: 在大型企业中，软件开发不仅包括编写代码，还包括测试、安全审查和部署等阶段，通常由严格的流程管理以确保可靠性和合规性。这些流程可能耗时很长，仅加速编码阶段可能会导致下游排队。组织学习指集体获取和重用知识的能力，当个人收益被隔离时，这种能力就会受到阻碍。

**社区讨论**: 社区评论普遍认同，指出 AI 工具主要让开发者受益，但可能使下游流程不堪重负，而且工程师因缺乏认可和害怕被压榨更多产出，几乎没有动力分享效率提升的技巧。一些人持悲观态度，认为 AI 是利润驱动的工具而非真正的创新。

**标签**: `#AI`, `#enterprise-software`, `#developer-productivity`, `#organizational-learning`, `#hackernews-discussion`

---

<a id="item-9"></a>
## [iOS 27 为 Apple 钱包带来“创建凭证”按钮](https://walletwallet.alen.ro/blog/ios-27-wallet-create-pass/) ⭐️ 8.0/10

iOS 27 在 Apple 钱包中加入了“创建凭证”按钮，让用户无需第三方应用即可轻松创建并添加健身会员卡或图书馆卡等自定义凭证。 这解决了存在 14 年之久的可用性缺口，通过让用户和小商家无需专门开发应用即可直接创建凭证，有望推动数字凭证的普及。 该功能仅限于 iPhone，而 Google 钱包多年前已提供类似凭证创建功能；能否克服 Apple 钱包长期以来的开发者采用障碍仍有待观察。

hackernews · alentodorov · May 5, 12:28 · [社区讨论](https://news.ycombinator.com/item?id=48021561)

**背景**: Apple 钱包凭证（Pass）是物理卡片、门票和优惠券等的数字形态，通过 PassKit 创建。自 2012 年推出以来，创建凭证需由开发者设计并签名，通常需要配套应用。这项新功能旨在让最终用户能在钱包内直接简化创建流程。

**社区讨论**: 社区反应不一：许多用户称赞这是迟来的修复，但也有人批评 Apple 钱包界面在多卡处理上的不足，并指出 Google 钱包早已提供此功能；还有人回忆起苹果曾下架一款凭证创建应用，对其诚意提出质疑。

**标签**: `#iOS`, `#Apple Wallet`, `#user experience`, `#mobile payments`, `#developer adoption`

---

<a id="item-10"></a>
## [WebAssembly 驱动的 Redis 数组交互式实验场](https://simonwillison.net/2026/May/4/redis-array/#atom-everything) ⭐️ 8.0/10

Simon Willison 创建了一个交互式实验场，利用 WebAssembly 在浏览器中运行 Redis 实例，让用户能够试用 Salvatore Sanfilippo 在 PR #15162 中提出的新数组数据类型。 这个新的原生数组类型带有丰富的命令集，包括通过 ARGREP 实现的服务端正则搜索，能扩展 Redis 在复杂数据操作上的用途；该实验场为开发者提供了即时动手体验，有助于评估和反馈。 该实验场展示了 ARGREP、ARSET、ARGETRANGE 等命令，使用了 Salvatore 分支编译为 WebAssembly 的 Redis。ARGREP 命令利用 TRE 正则库实现高效服务端模式匹配。实验场使用 Claude Code for web 构建。

rss · Simon Willison · May 4, 15:53

**背景**: Redis 是一个内存数据结构存储，常被用作数据库、缓存和消息代理，提供字符串、列表等内置类型。Redis 的原创始人 Salvatore Sanfilippo 现提议增加原生数组类型，具备高级操作。WebAssembly（WASM）是一种二进制指令格式，允许编译后的代码在网页浏览器中以接近原生的速度运行，使得此类交互式演示成为可能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://redis.io/docs/latest/develop/data-types/">Redis data types | Docs</a></li>
<li><a href="https://en.wikipedia.org/wiki/WebAssembly">WebAssembly</a></li>

</ul>
</details>

**标签**: `#Redis`, `#array`, `#playground`, `#WebAssembly`, `#data structures`

---

<a id="item-11"></a>
## [欧盟财长要求访问 Anthropic 的 Mythos AI 模型](https://www.bloomberg.com/news/articles/2026-05-04/euro-finance-chiefs-want-mythos-ai-access-to-prepare-defenses) ⭐️ 8.0/10

2026 年 5 月 4 日，欧元区财长敦促 Anthropic 向欧洲企业开放其尚未发布的 Mythos AI 模型，以便进行安全风险评估。 这凸显了围绕强大 AI 系统日益加剧的地缘政治紧张局势，欧洲试图在应对 AI 驱动的网络威胁方面避免落后于美国。 据报道，Mythos 能够发现机构系统中的漏洞和后门，而白宫此前曾反对扩大该模型的访问范围。

telegram · zaihuapd · May 5, 03:30

**背景**: Mythos 是 Anthropic 开发的一款未发布 AI 模型，因其先进能力被认为过于危险而无法公开发布。它已在全球引发中央银行和情报机构的紧急响应，因为它可能发现并利用关键系统中的安全漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.scientificamerican.com/article/what-is-mythos-and-why-are-experts-worried-about-anthropics-ai-model/">What is Mythos, Anthropic’s unreleased AI model, and how ...</a></li>
<li><a href="https://www.nytimes.com/2026/04/22/technology/anthropics-mythos-ai.html">Anthropic’s New Mythos A.I. Model Sets Off Global Alarms ...</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#AI safety`, `#Mythos AI`, `#Anthropic`, `#EU regulation`

---

<a id="item-12"></a>
## [GitHub 就近期故障致歉并披露 30 倍扩容计划](https://github.blog/news-insights/company-news/an-update-on-github-availability/) ⭐️ 8.0/10

GitHub 首席技术官 Vlad Fedorov 为 4 月 23 日的合并队列故障和 4 月 27 日的搜索中断致歉，并宣布了一项 30 倍扩容计划，该计划将性能敏感代码从 Ruby 迁移至 Go，并将数据库和基础设施转移到 Azure 多云架构。 该扩容计划表明了 GitHub 在 AI 工作负载增长下对可靠性的承诺，向 Go 和 Azure 的迁移符合现代云原生实践，可能为数百万开发者提升性能和弹性。 合并队列事件影响了 658 个仓库，导致错误的 squash 合并提交但无数据丢失；搜索中断与 Elasticsearch 过载有关，可能是由于攻击，但核心 Git 操作保持稳定。GitHub 现在将发布可用性指标并报告所有事件。

telegram · zaihuapd · May 5, 11:42

**背景**: GitHub 最初的应用程序是 Ruby on Rails 单体架构，所有组件紧密耦合。Go（Golang）是一种编译型语言，提供更好的性能和并发性，非常适合扩展。Elasticsearch 是一个分布式搜索引擎，用于代码搜索。Squash 合并将多个提交压缩为一个，此次事件中一个错误导致了错误的结果。Azure 多云策略涉及利用 Microsoft Azure 和其他提供商来增强可靠性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://graphite.com/guides/git-merge-squash">Git merge squash - Graphite</a></li>
<li><a href="https://en.wikipedia.org/wiki/Elasticsearch">Elasticsearch</a></li>
<li><a href="https://www.geeksforgeeks.org/system-design/monolithic-architecture-system-design/">Monolithic Architecture - GeeksforGeeks</a></li>

</ul>
</details>

**标签**: `#github`, `#infrastructure`, `#scaling`, `#go`, `#multicloud`

---

<a id="item-13"></a>
## [OpenAI 发布 GPT-5.3 Instant，幻觉率最高降 26.8%](https://t.me/zaihuapd/41231) ⭐️ 8.0/10

OpenAI 推出了 GPT-5.3 Instant，这是对 ChatGPT 日常对话模型的更新，减少了不必要的拒绝回答、提升了网络搜索结果质量，并降低了幻觉率。内部评测显示，在医疗、法律、金融等高风险领域启用网络搜索时，幻觉率较前代降低高达 26.8%。 幻觉率的降低使得人工智能在事实准确性至关重要的关键领域更加可靠，可能会增加专业场景中的信任度和采用率，解决了大语言模型在高风险应用中部署的一大障碍。 该模型在仅依赖内部知识时也将幻觉率降低了 19.7%。基于用户反馈标注的评测中，启用网络搜索时降低 22.5%，不使用时降低 9.6%。GPT-5.3 Instant 即日起向所有 ChatGPT 用户提供。

telegram · zaihuapd · May 5, 17:06

**背景**: GPT-5.3 Instant 是 OpenAI GPT-5.3 系列的一部分，接替了 GPT-5.2 Instant。AI 幻觉是指生成文本中包含虚假或误导性信息，这是大语言模型面临的一项已知挑战。减少幻觉对于在医学、法律等领域安全部署至关重要。此次改进结合了更好的网络搜索集成和精炼的训练方法，以尽量减少事实错误。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/gpt-5-3-instant/">GPT-5.3 Instant: Smoother, more useful everyday conversations</a></li>
<li><a href="https://en.wikipedia.org/wiki/AI_hallucination">AI hallucination</a></li>

</ul>
</details>

**标签**: `#AI`, `#OpenAI`, `#GPT-5`, `#hallucination`, `#natural language processing`

---

<a id="item-14"></a>
## [Edge 在会话期间于内存中明文保存所有密码](https://cybernews.com/security/microsoft-edge-loads-cleartext-passwords-to-memory/) ⭐️ 8.0/10

安全研究员 Tom Jøran Sønstebyseter Rønning 发现，Microsoft Edge 在整个会话期间将所有已保存的密码解密并以明文形式加载到内存中，即使用户从未访问这些站点。与其他使用应用绑定加密并按需解密密码的 Chromium 浏览器（如 Chrome）不同，Edge 会在整个会话期间暴露凭据。 这一设计缺陷显著增加了凭据盗窃的风险，因为具有管理员权限的攻击者可以转储内存并提取所有存储的密码。它尤其危及使用终端服务器的企业环境，因为多个用户的会话和密码可能同时遭到泄露。 Edge 即使在用户从未访问相关网站的情况下也会以明文形式保留密码，微软已确认此行为是有意为之。一个概念验证工具已发布，可从 Edge 的进程内存中提取这些明文凭据。

telegram · zaihuapd · May 5, 23:31

**背景**: 应用绑定加密（ABE）是 Chrome 的一项安全功能，它将加密密钥绑定到特定应用程序，防止其他进程获取这些密钥。Chrome 仅在用户访问登录页面时解密保存的密码，并在之后立即重新加密。Edge 没有实现 ABE，并将所有密码保留在明文内存中，使得恶意软件或拥有提升权限的攻击者能够轻易收集凭据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cybernews.com/security/microsoft-edge-loads-cleartext-passwords-to-memory/">Edge keeps unencrypted passwords in memory | Cybernews</a></li>
<li><a href="https://www.darkreading.com/cyber-risk/microsoft-edge-passwords-enterprise-risk">Microsoft Edge Stores Passwords in Process Memory, Posing Risk</a></li>
<li><a href="https://cyberinsider.com/poc-tool-extracts-cleartext-passwords-from-microsoft-edge-memory/">PoC tool extracts cleartext passwords from Microsoft Edge memory</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#browser-security`, `#microsoft-edge`, `#password-security`, `#vulnerability`

---