

Please use this wiki to add related papers, articles, blogs, jupyter notebooks etc related to the weekly study sessions.
### Paper/topic suggestions

#### Agent memory & context management
* [Memory Tax: Dissecting the Net Value of Agent Memory](https://arxiv.org/abs/2610.34073) (He et al.) · [project page](https://hexuan21.github.io/MemoryTax/)
  * Many dedicated agent memory systems do worse than plain RAG over the raw history, because restructuring memory can drop or hide evidence.
* [Agentic Memory Management Is the Next Frontier of Information Retrieval](https://arxiv.org/abs/2610.32464) (Qingyao Ai)
  * Position paper arguing that managing an agent's memory is an information-retrieval problem, with a taxonomy of memory objects and a research agenda.
* [MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution](https://arxiv.org/abs/2611.36706) (Meta et al.) · [post](https://lnkd.in/p/gNUSxdC9)
  * A memory-manager agent trained with SFT + GRPO diagnoses its own failures, edits its training harness and retrains, keeping changes only if memory utility improves; +8.6 points over the best baseline on multimodal long-term memory benchmarks.
* [Letting Models Manage Their Own Context: Where We Stand](https://arxiv.org/abs/2611.34147) (NVIDIA tech report) · [post](https://lnkd.in/p/g64GCtzZ)
  * Compares harness-driven compaction with letting the model call a context API to compact or restore its own history; GPT 6.1 nearly triples its score at a 32K budget (21% → 56% on OfficeQA Pro v2).

#### Self-improving agents & harnesses
* [Self-Evolving Coding Agents via Harness-Policy Optimization](https://arxiv.org/abs/2610.22791) (Microsoft et al.) · [post](https://lnkd.in/p/gzUYgnk7)
  * The agent alternately rewrites its own harness and trains its policy with RL, raising coding resolve rates from 57.8% to 64.8%.
* [On-Policy Self-Training: Data-Free Self-Improvement in Large Language Models](https://arxiv.org/abs/2610.32770) (Sick et al.)
  * Given only high-level topic descriptions, a model writes its own questions and reasoning traces, then self-distills on them to improve without human data.

#### Alignment & personalization
* [Consistency Is Not Validity: Self-Rewarded Moral Argumentation Makes Language Models Decisive but Pliable](https://arxiv.org/abs/2610.30349) (Google DeepMind) · [post](https://lnkd.in/p/gbMXfpnM)
  * RL on self-judged moral arguments makes models more consistent, but they still cave to user pushback.
* [Aligning Language Models from User Interactions (SDPO)](https://arxiv.org/abs/2603.12273) (Kleine Buening et al.)
  * Self-distillation from real multi-turn chats: the model is conditioned on the user's follow-up message, and that "hindsight" token distribution is distilled back into the policy. Trained on WildChat, it improves alignment and instruction-following benchmarks and supports personalizing a model to its users.
* Context adherence via a decoding framework · [report (PDF, Google Drive)](https://drive.google.com/file/d/16IeNo-RnoaluevTzF_q5XMWBlc_tQC3v/view?usp=sharing) (IFT6167 course report)
  * Addresses reasoning models answering in a language other than the user's: a decoding-time correction keeps the final answer (after thinking) in the user's language. Relevant to personalization.

#### Weight-space editing & transfer
* [You Can Move Weight Edits from a Tiny LLM to Models up to 64× Bigger](https://kohsukeide.github.io/blog/posts/weight-edit-files/) (Kohsuke Ide et al., blog) · [code](https://github.com/KohsukeIde/next-token-diffs)
  * Make an edit on a small model, then move it to a bigger one, either as a "rotation edit" with zero gradient steps or as a "next-token diff" learned in a short training run (e.g. 0.5B → 32B in the same family). Suggested as more evidence for the "Plato's key" idea from an earlier session.
* [Weight-Space Micromachines: Brain Implants for LLMs](https://papail.io/papers/wsm/) · [code](https://github.com/anadim/weight-space-micromachines)
  * An agent writes small, trigger-activated "implants" directly into a frozen LLM's weights. On Qwen3-0.6B-Base, implants alone lift BBH from 41% to 55% and IFEval from 13% to 35%.
* Analysis of weight-space programming (topic idea, no paper picked yet)

#### Data selection & curriculum learning
* [Dynamic Data Selection for Curriculum Learning via Ability Estimation](https://aclanthology.org/2020.findings-emnlp.48/) (Lalor & Yu, Findings of EMNLP 2020)
  * Replaces heuristic difficulty scores with learned (IRT-style) difficulty, and picks training examples each epoch based on the model's estimated ability (DDaCLAE). Beats heuristic curricula on GLUE.

#### Tool use
* [ToolkenGPT: Augmenting Frozen Language Models with Massive Tools via Tool Embeddings](https://arxiv.org/abs/2305.11554) (Hao et al., NeurIPS 2023)
  * Each tool becomes a learned token ("toolken"), so a frozen LLM calls a tool by generating that token like a word. Could be a short (~15 min) topic.
* Capability extraction (topic idea, waiting on the author to confirm; no link yet)

### Presentation Chronology

### Nov 14: X algorithm and use of decision models
* Speaker: Yatharth
* Slides: [pdf slides](https://github.com/arunesh/lasg26/blob/main/docs/yatharth_x_algo_reco.pdf)


### Oct 24 and Oct 17 (Sat): InstructGPT paper
* Speaker: Arun/Yatharth
* Links [InstructGPT](https://arxiv.org/abs/2203.02155)

#### Oct 16 (Friday): FlashAttention paper
* Speaker: Arun
* Links: [FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness](https://arxiv.org/abs/2205.14135)

#### Oct 10: Attention is all you need
* Speaker: Jagrut
* Links: [Attention paper](https://arxiv.org/abs/1706.03762)



#### Oct 3: "Language models are compositional generalisers”
* Speaker: Yatharth
* Links:
  1.  [https://alexzhang13.github.io/blog/2026/harness/](https://alexzhang13.github.io/blog/2026/harness/)
  2. [https://compositional-harnesses-yatharth.netlify.app/](https://compositional-harnesses-yatharth.netlify.app/)

* Related links:
  1. https://alexzhang13.github.io/blog/2026/harness/
  2. https://alexzhang13.github.io/blog/2026/mgh/
  3. https://lilianweng.github.io/posts/2026-07-04-harness/
  4. https://docs.google.com/document/d/1G61uUB0FifUnmmrPzFQojZ3KpczYKmXGpgEXDJ2l_Zg/edit?tab=t.0 (Jev's guide on coding harnesses, super interesting read)
  5. https://arxiv.org/pdf/2609.37725 (Context Language models)
  6. https://gist.github.com/rileyseaburg/9ef91a35862c403228ab04a4e6438a0c (Qwen 4B - RLM tuning)
  7. https://arxiv.org/abs/2609.36585 (Transformers stop thinking too early, and tiny lora fixes it)
  8. https://lunamos.github.io/stop-thinking-too-early/ (Code for the paper mentioned in 7)
  9. https://github.com/deepseek-ai/deepseek-harness (Deepseek harness)

#### Sep 26: SGLang: Efficient Execution of Structured Language Model Programs
* Speaker: Pritam
* Links: [SGLang](https://arxiv.org/abs/2312.07104)

#### Sep 19: "Efficient Memory Management for Large Language Model Serving with PagedAttention."
* Speaker: Jagrut
* Links [https://arxiv.org/abs/2309.06180](https://arxiv.org/abs/2309.06180)


#### Sep 12: "Language Models can control their own attention."
* Speaker: Arun
* Links: [https://arxiv.org/pdf/2609.02737](https://arxiv.org/pdf/2609.02737)
