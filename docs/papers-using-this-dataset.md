# Works Using This Dataset

The tables list papers that use at least one [public Qwen-Bailian trace](../README.md) for analysis or evaluation. A citation alone does not qualify. The four traces are Trace A (To-C), Trace B (To-B), Coder and Thinking.

## Prefix Caching & Eviction Policies

| Paper | Venue / Date | Authors | Trace use |
| --- | --- | --- | --- |
| [Not All Tokens Are Worth Caching: Learning Semantic-Aware Eviction for LLM Prefix Caches](https://arxiv.org/abs/2605.18825) (SAECache) | arXiv (2026.05) | Shaoke Fang et al. (PKU, FirestAI, Tsinghua, UMass Amherst, SEU) | Fits a distribution to the time between chat turns ([Appendix E](https://arxiv.org/pdf/2605.18825v1#page=16)). |
| [Recency/Frequency Adaptive KV Caching for Large Language Model Serving](https://arxiv.org/abs/2606.21238) | AdaptFM Workshop at ICML '26 | Yang Shen et al. (JHU, Parasail, Argonne) | Measures cache hit rate and TTFT on Trace A ([§4.2](https://arxiv.org/pdf/2606.21238v1#page=5)). |
| [When Fancy Eviction Fails: Rethinking Cache Replacement For LLM Prefix Reuse](https://arxiv.org/abs/2609.28870) | arXiv (2026.09) | Yiyu Liu, Minlan Yu, Juncheng Yang (Harvard) | Compares eviction policies on all four traces ([Fig. 15](https://arxiv.org/pdf/2609.28870v3#page=18)). |
| [KVCompass: A Discovery Plane for Internet-Scale Prefix Cache Sharing in LLM Serving](https://arxiv.org/abs/2610.24179) | ACM POMACS '26 | Shiyi Ling, Fei Fang, Chen Qian (UCSC) | Estimates cross-region reuse on all four traces with simulated user locations ([Appendix D](https://arxiv.org/pdf/2610.24179v1#page=26)). |

## KV Cache Storage, Flash/HBF & Offloading

| Paper | Venue / Date | Authors | Trace use |
| --- | --- | --- | --- |
| [HBF Sucks? A Full-Stack Characterization of High-Bandwidth Flash for KV-Centric LLM Serving](https://arxiv.org/abs/2608.11668) | arXiv (2026.08) | Zhuoran Li et al. (PKU, Fudan) | Simulates KV cache offloading on all four traces ([§4.2](https://arxiv.org/pdf/2608.11668v5#page=4)). |
| [Gandalf: Flash Shall Not Die! Increasing Flash Storage Lifetime for KV Cache Offloading in LLM Serving](https://arxiv.org/abs/2610.30791) | arXiv (2026.10) | Maharani A. P. Irawan et al. (UChicago, TensorMesh, Samsung) | Evaluates flash offloading on Trace A ([§5.1](https://arxiv.org/pdf/2610.30791v1#page=8)). |
| [A Flat KV Cache Storage Architecture for LLM Serving](https://arxiv.org/abs/2610.38355) (FlatCake) | arXiv (2026.10) | Xin Huang et al. (Fudan, Beijing Tongming Lake Center, PKU, MetaX Technology, ICT CAS) | Analyzes reuse on all four traces and replays Coder ([Table 1](https://arxiv.org/pdf/2610.38355v2#page=3), [Fig. 7(b)](https://arxiv.org/pdf/2610.38355v2#page=8)). |
| [The Storage View Of KV Cache: Characterizing Cache Behavior Across LLM Workloads](https://arxiv.org/abs/2611.10178) | arXiv (2026.11) | Talia Q. Chen et al. (UT Austin, IBM Research) | Studies KV block reuse on To-C, To-B and Coder ([§3.2](https://arxiv.org/pdf/2611.10178v1#page=5)). |
| [KFC: A Language and Compiler for Overlapping Compute and I/O on Hybrid HBM–HBF GPUs](https://arxiv.org/abs/2612.15049) | arXiv (2026.12) | Zhuoran Li et al. (PKU, Tsinghua) | Simulates serving on Coder, To-C and Thinking ([Table 2](https://arxiv.org/pdf/2612.15049v1#page=8)). |
| [NexKV: Cost-Efficient Long-Context LLM Serving with SmartNIC-Based Context Memory Storage](https://arxiv.org/abs/2612.33383) | arXiv (2026.12) | Benjamin Reidys et al. (UIUC) | Measures storage waste on Trace A, Coder and Thinking ([Table 5](https://arxiv.org/pdf/2612.33383v1#page=15)). |

## Request Scheduling, Batching, Disaggregation & Networking

| Paper | Venue / Date | Authors | Trace use |
| --- | --- | --- | --- |
| [FairBatching: Fairness-Aware Batch Formation for LLM Inference](https://arxiv.org/abs/2510.14392) | arXiv (2025.10) | Hongtao Lyu et al. (SJTU) | Evaluates batching on Qwen-Bailian and reports goodput ([§5.1](https://arxiv.org/pdf/2510.14392v1#page=8), [Table 3](https://arxiv.org/pdf/2510.14392v1#page=9)). |
| [Simple is Better: Multiplication May Be All You Need for LLM Request Scheduling](https://arxiv.org/abs/2603.15202) (LMetric) | USENIX OSDI '26 | Dingyan Zhang et al. (SJTU, Alibaba) | Evaluates scheduling on the public ChatBot and Agent traces ([§4.1](https://arxiv.org/pdf/2603.15202v3#page=4)). |
| [Stage-Aware Communication Scheduling for Disaggregated LLM Serving](https://arxiv.org/abs/2603.17456) (Nuska) | arXiv (2026.03) | Yijun Sun et al. (HKUST, SJTU, USTC) | Tests communication scheduling on QwenA-Conv and QwenB-agent ([§6.2](https://arxiv.org/pdf/2603.17456v2#page=9)). |
| [ConfluxServe: Reconciling Resource Utilization and Parallelism Efficiency across Prefill and Decode in LLM Serving](https://arxiv.org/abs/2610.37810) | arXiv (2026.10) | Wenhao Chen, Hong Zhang (Waterloo) | Tests sensitivity to workload using a subsample of Trace A ([Fig. 16(b)](https://arxiv.org/pdf/2610.37810v1#page=12)). |
| [JS²: Joint Scheduling and Speculative Decoding for Efficient Agentic LLM Inference](https://arxiv.org/abs/2611.38629) | arXiv (2026.11) | Zijian Wen et al. (SYSU, Alibaba) | Uses request arrival timestamps to drive online experiments ([§4.1](https://arxiv.org/pdf/2611.38629v2#page=6)). |

## Trace Replay & Methodology

| Paper | Venue / Date | Authors | Trace use |
| --- | --- | --- | --- |
| [What a KV-Cache Trace Must Preserve for Replay](https://arxiv.org/abs/2612.07778) | arXiv (2026.12) | Zixin Jia et al. (PKU, CUFE, UC Berkeley, Tongji) | Checks replay fidelity on all four traces ([Table 3](https://arxiv.org/pdf/2612.07778v2#page=4)). |
