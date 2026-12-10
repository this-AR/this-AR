<img src="assets/paper.svg" width="100%" alt="Teaching Machines to Find Things: Retrieval, Grounded Generation and Compression for the Edge. Aditya Rai, Department of AI and ML, NIT Kurukshetra. Abstract: I build systems that retrieve the right evidence and reason over it. Three papers (FIRE 2025, IJCB 2026, ACM RecSys 2026), 2nd place in both tracks of IEEE UERC 2026, and an 88M to 7.2M parameter distillation pipeline for a Raspberry Pi 4."/>

<p align="center"><sub>
<b>Correspondence:</b> <a href="mailto:adityarai735@gmail.com">adityarai735@gmail.com</a> &nbsp;·&nbsp;
<a href="https://aditya-rai-portfolio-616843600343.asia-southeast1.run.app/">portfolio</a> &nbsp;·&nbsp;
<a href="https://linkedin.com/in/aditya-rai">linkedin</a>
</sub></p>

---

### 1 &nbsp; Introduction

Most useful AI comes down to **finding the right thing**: the right passage for a question, the right track for a conversation, the right identity for a face or an ear. I am a B.Tech student in Artificial Intelligence & Machine Learning at NIT Kurukshetra (2023–2027, CGPA 8.85). I work on retrieval and RAG, and on making the models behind them small enough to run on edge devices.

The contributions of this profile are as follows:

1. **Cross-language math retrieval** (Hindi → English) with translation and ColBERT late interaction, placing in the top 6 at FIRE 2025 [P3].
2. **Cascaded distillation and structured pruning** that shrink an ear-recognition model by 91% while placing 2nd in both tracks of IEEE UERC 2026 [P2].
3. **Conversational music recommendation** that fuses CF, audio, visual and lexical retrieval with weighted RRF, at ACM RecSys 2026 [P1].
4. A citation-aware **medical RAG system** with hallucination guardrails, and **research-rigor**, a tool that checks experiments for leakage and misreported metrics (§4).
5. Merged fixes in open-source GPU-programming, ML-education and recommender-system projects (§5).

I was also selected for **Amazon ML Summer School 2026**. Ask me about hybrid retrieval, reranking, knowledge distillation or model pruning.

### 2 &nbsp; Publications

**[P1]** *Dialogue-Aware Conversational Music Recommendation via Multi-Modal Retrieval and Weighted RRF.* ACM RecSys 2026, Music-CRS.<br/>
**[P2]** *System Description: Cascaded Knowledge Distillation and Structured Pruning for Edge Ear Biometrics.* IJCB 2026, in press.<br/>
**[P3]** *Enhancing Multilingual Mathematical Document Retrieval: A Hindi-to-English Translation and ColBERT-based Approach.* FIRE 2025, IIT (BHU) Varanasi.

### 3 &nbsp; Experiments

<p align="center"><sub><b>Table 1.</b> Main results. Each row is a shared task, so the ranking is against other teams.</sub></p>

| Task | Method | Result | |
|---|---|---|:-:|
| **UERC 2026**<br/><sub>edge ear biometrics</sub> | Multi-stage KD: SwinV2 88M → TinyViT 21M → **7.2M**, then Taylor pruning; a second 5.4M model for Raspberry Pi 4 latency | **2nd, both tracks** · AUC 96.8% · EER 8.2% · 91% smaller | [P2] |
| **FIRE 2025 CLMIR**<br/><sub>Hindi → English math IR</sub> | Query translation + ColBERT late-interaction retrieval | **Top 6** · MAP 0.148 · nDCG 0.220 | [P3] |
| **RecSys 2026 Music-CRS**<br/><sub>conversational recsys</sub> | Multi-seed FAISS over CF / audio / visual embeddings + BM25, fused by weighted RRF, with an LLM exact-match extractor | **9th** academic · 25th overall · nDCG@20 0.32 · 47K-track catalog | [P1] |
| **Amazon ML Challenge 2026** | | **AIR 312** | |

### 4 &nbsp; Systems

<p align="center"><sub><b>Table 2.</b> Selected implementations. All code is public.</sub></p>

| System | Description | Notes | Stack |
|---|---|---|---|
| [**QAMed**](https://github.com/this-AR/QAMED) | Citation-aware medical RAG over MBBS textbooks: hybrid BM25 + dense retrieval, CrossEncoder reranking, multi-hop routing, two-tier hallucination guardrails | 86%+ faithfulness · ≥75% grounded · ~1s generation · Redis + Qdrant semantic cache | LLaMA-3.1, LangChain, Qdrant, PubMedBERT, Langfuse |
| [**research-rigor**](https://github.com/this-AR/research-rigor) | Agent skill + CLI that checks a result against its task, data and run: leakage probes, split overlap, and recomputed Recall@k / nDCG@k, F1, MAE, FMR/FNMR | alpha · zero dependencies | Python |
| [**sargam-music-crs**](https://github.com/this-AR/sargam-music-crs) | Code for [P1] | 9th academic track | FAISS, BM25, Gemini |
| [**neetcode-gpt**](https://github.com/this-AR/neetcode-gpt) | A GPT from scratch: gradient descent → self-attention → multi-head attention → transformer blocks → language model | no frameworks | Python, NumPy |
| [**AI_RESEARCHAGENT**](https://github.com/this-AR/AI_RESEARCHAGENT) | Four-agent pipeline: lead discovery → email generation → workflow review → quality validation | being rebuilt as an evidence-grounded app | CrewAI |
| [**eeg_stress_detection**](https://github.com/this-AR/eeg_stress_detection) | Replication and extension of a stress-detection paper on SAM40 EEG (40 subjects, 14 channels, 4s windows) | paper replication | scikit-learn, XGBoost, PyTorch |
| [**Music_genre_class**](https://github.com/this-AR/Music_genre_class) | An IEEE paper's modified CNN on MFCC features, GTZAN, 10 genres | 85.62% test accuracy | TensorFlow, Librosa |

<p align="center">
  <img src="assets/transformer.svg" width="82%" alt="Animated transformer encoder: a forward pass flows up through embedding, multi-head self-attention, layer norm and feed-forward blocks, beside a live attention heatmap over the tokens query, retrieve, rerank, ground, generate, distill, deploy"/>
</p>
<p align="center"><sub>
<b>Figure 1.</b> A transformer encoder attending over the stages of my own work. <i>query → retrieve → rerank → ground → generate</i> is the <a href="https://github.com/this-AR/QAMED">QAMed</a> pipeline; <i>distill → deploy</i> is how the UERC model went from 88M to 7.2M parameters [P2]. The attention mechanism is the one built from scratch in <a href="https://github.com/this-AR/neetcode-gpt">neetcode-gpt</a>.
</sub></p>

### 5 &nbsp; Related work

Upstream contributions. ● merged &nbsp; ○ open

- **[AlphaGPU/leetgpu-challenges](https://github.com/AlphaGPU/leetgpu-challenges)** <sub>★ 1.3k · GPU programming challenges</sub>
  - ● [Make Top-p Sampling deterministic and reproducible](https://github.com/AlphaGPU/leetgpu-challenges/pull/374)
  - ● [Fix JAX reference crash in Speculative Decoding Verification](https://github.com/AlphaGPU/leetgpu-challenges/pull/368)
  - ● [Add challenge structure validator](https://github.com/AlphaGPU/leetgpu-challenges/pull/311)
  - ● [Fix stale `run_challenge.py` flag in docs](https://github.com/AlphaGPU/leetgpu-challenges/pull/367)
  - ○ [Replace the degenerate OLS performance test](https://github.com/AlphaGPU/leetgpu-challenges/pull/377)
  - ○ [Fix Count Array Element perf test range](https://github.com/AlphaGPU/leetgpu-challenges/pull/378)
  - ○ [Pass a row-major Pi in TurboQuant KV Cache Attention](https://github.com/AlphaGPU/leetgpu-challenges/pull/381)
- **[TrenTorch/TrenTorch](https://github.com/TrenTorch/TrenTorch)** <sub>★ 971 · ML from first principles: inference, CUDA, deep learning</sub>
  - ● [Make the prefix-cache question solvable from its starter](https://github.com/TrenTorch/TrenTorch/pull/763)
  - ● [Let `tren serve --host 0.0.0.0` answer other machines](https://github.com/TrenTorch/TrenTorch/pull/764)
- **[sb-ai-lab/RePlay](https://github.com/sb-ai-lab/RePlay)** <sub>★ 416 · end-to-end recommender systems framework</sub>
  - ○ [Preserve tensor feature `padding_value` during serialization](https://github.com/sb-ai-lab/RePlay/pull/92)
- **[Venkatesh-Shukla/The_small_coder](https://github.com/Venkatesh-Shukla/The_small_coder)** <sub>collaborative ML project</sub>
  - ● [Add RAG implementation](https://github.com/Venkatesh-Shukla/The_small_coder/pull/5), plus 2 report PRs

### 6 &nbsp; Conclusion

Retrieval decides what a model gets to see, and compression decides where it gets to run. I want to keep working on both. If you are working on IR, RAG or efficient models, [write to me](mailto:adityarai735@gmail.com).

---

<details>
<summary><b>Appendix A &nbsp; Toolbox</b></summary>
<br/>

| | |
|---|---|
| Languages | Python, Java, SQL, Kotlin, TypeScript |
| Deep learning | PyTorch, TensorFlow / Keras, Hugging Face, scikit-learn, XGBoost |
| Retrieval & LLMs | LangChain, CrewAI, Qdrant, FAISS, ColBERT, BM25, Langfuse |
| Serving & data | FastAPI, Streamlit, Redis, SQLite, Pandas, NumPy |
| Apps | Jetpack Compose, Room, Expo / React Native, Gemini API |
| Tools | Git, Linux, VS Code |

</details>

<details>
<summary><b>Appendix B &nbsp; Other work</b></summary>
<br/>

- [**ascend-fitness**](https://github.com/this-AR/ascend-fitness): offline Android strength tracker with per-exercise ranks, 1,700+ exercises, auto-progression and an optional Gemini coach (Kotlin, Compose)
- [**caltrack**](https://github.com/this-AR/caltrack): offline calorie and nutrition tracker for Indian food, 1,588 foods from INDB and IFCT, with Gemini photo logging (TypeScript, Expo)
- [**Deepphenotree-CVPPA**](https://github.com/this-AR/Deepphenotree-CVPPA): plant phenotyping for the CVPPA workshop
- [**neetcode-practice**](https://github.com/this-AR/neetcode-practice): NeetCode solutions in Java
- [**FIFA-Player-Analysis**](https://github.com/this-AR/FIFA-Player-Analysis) · [**Stock_analysis**](https://github.com/this-AR/Stock_analysis): data analysis notebooks

</details>
