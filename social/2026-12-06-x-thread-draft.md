# X Thread Draft — 2026-12-06 Wave 2 Qwen4-35B-A3B Deep Dive

Verified handles: `@Alibaba_Qwen`, `@ggml_org`, `@SergiiioBS`, `@turboderp_`, `@UnslothAI`, `@ashxhart`, `@NVIDIAAI`, `@IntelAI`. (`jesdga95` / `Basalt` and `Mia-AiLab` have no verified X handle listed.)

---

## Option 1 — Single Post with GitHub Link & Handles (<=280 X-weighted chars)

### Main Post
```text
Wave 2 @Alibaba_Qwen Qwen4-35B-A3B lab drop: @turboderp_ ExLlamaV3 on 6 @NVIDIAAI tiers, @SergiiioBS xe-serve v0.7.1 async cache (unbenched), @ggml_org llama.cpp SYCL/CUDA root causes, Win11 Basalt. Receipts: https://github.com/jds1-ai/Lab-report-2026-12-06 @IntelAI @UnslothAI @ashxhart
```

### Optional Reply 1 (Rendered Pages Report + Lab Attribution)
```text
Rendered report & JSON/CSV receipts: https://jds1-ai.github.io/Lab-report-2026-12-06/posts/2026-12-06-qwen4-35b-a3b-exl3-xeserve-llamacpp-deep-dive/
Shared lab notes by jds1-ai with Claude, Google Antigravity (AGY) & Hermes agents.
```

---

## Option 2 — Reach-Optimized 2-Post Drop (<=280 X-weighted chars, links in Reply 1)

### Post 1 (Attach summary table/chart screenshot)
```text
@Alibaba_Qwen Qwen4-35B-A3B Wave 2 (@NVIDIAAI & @IntelAI):
- @turboderp_ ExLlamaV3: 91.4 2x5060Ti, 83.8 mixed, 61.9 1x3060 SATA
- @SergiiioBS xe-serve v0.4.2: 285.8 t/s (v0.7.1 async cache landed, unbenched)
- @ggml_org llama.cpp: SYCL BF16 + CUDA q8_0 +21.9% @64K
```

### Reply 1 (Links + Remaining Handles + Attribution)
```text
Basalt Win11 sm_120 (106.5 t/s), @ashxhart TensorFold #6085 READY on ce332605cd (rebased, awaiting re-check), @UnslothAI receipts & 16 public targets (+2 local evals):
Report: https://jds1-ai.github.io/Lab-report-2026-12-06/posts/2026-12-06-qwen4-35b-a3b-exl3-xeserve-llamacpp-deep-dive/
Repo: https://github.com/jds1-ai/Lab-report-2026-12-06
By jds1-ai with Claude, AGY & Hermes.
```

---

## Option 3 — X Premium Single Long-Form Post

```text
Shared lab report (Wave 2): we followed up Lab-report-2026-12-04 with 10 Linux/Windows @NVIDIAAI & @IntelAI testbeds on @Alibaba_Qwen Qwen4-35B-A3B, paired with kernel-level localizations and 16 public upstream targets (+2 local PR evals):

- @turboderp_ ExLlamaV3 1.7.0 across 6 NVIDIA tiers (12-32 GB VRAM): in-memory GatedResidual EXL3 shim (14/14 greedy byte-identical) unlocked 91.39 t/s on 2x 5060 Ti -tp, 71.31 t/s on 2x 3060 -tp (+6.0% long@32.7k vs llama.cpp), 83.83 t/s on mixed 3060+5060 Ti -tp (0.998x 1x 5060 Ti), and 61.85 t/s on 1x 3060 2.0bpw SATA. Also documented 2.0bpw failing math_canonical across golden hosts, filed #693 (-dm mtp 0.76-0.91x & 1.79x PLE reads), and showed 3.0bpw OOMs single 16 GB cards at 1,387 prompt tokens.
- @SergiiioBS xe-serve v0.4.0 -> v0.4.2 -> v0.5.0 -> v0.7.1 on Arc Pro B70/B60: verified mlock=partial (#6 closed), Tier-1 41-122x (1c; 125.5x B60 TP=2+DFlash) & Tier-2 23-57x hybrid prefix-cache TTFT speedups (up to 285.8 t/s B70 TP=2 DFlash on v0.4.2), 15-34% faster multi-turn tool sessions on v0.5.0 (-16.1% B70 / -7.3% B60 cross-pack decode vs v0.4.2), and saw @harpsychord's PR #30 (77431b6c) close #34 before async capture shipped in v0.7.1 (7d05cbe, unbenched).
- @ggml_org llama.cpp master deep dive: filed SYCL BF16 issues #33940 (13x Q4_K_M slowdown from 8,192 per-slice oneDNN calls/tok) & #33941 (oneDNN non-determinism, self-KLD 0.008 -> 0 with DNN=0), verified CUDA sparse q8_0 KV PR #33682 (+21.93% @64K on 5060 Ti, +7.63% @32K on 3070), and #33751 -ub KLD (11.4-13.3x over MoE control; first differing carried state: blk.0 GDN cache_s_l0).
- Windows 11 Basalt v0.6.2 on RTX 5060 Ti 16GB (#1408): 106.52 t/s client (104.8 engine), 3/3 8K needles, plus @ashxhart TensorFold #6085 READY on ce332605cd (rebased since, awaiting re-check).

Full sanitized notes, CSV/JSON receipts, and methodology gotchas (orchestrated by jds1-ai with Claude, Google Antigravity, and Hermes agents):
Article: https://jds1-ai.github.io/Lab-report-2026-12-06/posts/2026-12-06-qwen4-35b-a3b-exl3-xeserve-llamacpp-deep-dive/
Repo: https://github.com/jds1-ai/Lab-report-2026-12-06
```
