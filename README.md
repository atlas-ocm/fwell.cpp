# FWell.cpp — Pascal Edition

## 80.6 tokens/s on Qwen3.5-9B. On a GTX 1080 Ti.

**IQ4_XS · coding benchmark · MTP-3 · Bushido on · standalone CUDA 12 server · 11 GB VRAM.** The same server without Bushido made 70.9. The other three test prompts ran at 55.5 to 63.7. The released Bushido does not work in LM Studio. [A test build does](#fwell-in-lm-studio-test-build). [Full table](#bushido-benchmarks-qwen35-9b-iq4_xs) · [Turn it on](#bushido-setup)

FWell.cpp is a Pascal-optimized GGUF inference runtime for coding, general-purpose inference and roleplay. It is built on [llama.cpp](https://github.com/ggml-org/llama.cpp) and runs as an LM Studio engine or a standalone server.

| Result | Measured on | Conditions |
|---|---|---|
| **80.6 tokens/s**, coding | Qwen3.5-9B IQ4_XS | v0.1.1-alpha, standalone CUDA 12, MTP-3 with Bushido. [Details](#bushido-benchmarks-qwen35-9b-iq4_xs) |
| **+30.19%** decode, 28.52 → 37.13 tokens/s | Comet 12B Q4_K_S | Against stock CUDA. Earlier FWell R3 build, no MTP. [Details](#12b-models-against-stock-cuda) |
| **163,840-token** context on 11 GB | Comet 12B Q4_K_S | Experimental research build, 11.05 tokens/s, beyond the model's native window. Stock llama.cpp later reached the same length. [Details](#the-160k-experiment) |

[How much context actually fits?](#speed-and-context-on-11-gb) · The three results above come from separate tests.

**Planned for the next build** · Automatic profile selection at model load, and Bushido in LM Studio. Both already work in our [local test build](#fwell-in-lm-studio-test-build). It picks the full H profile, the lighter Q or the regular path from the model, the requested context and the free VRAM. So far that covers one model, Qwen3.5-9B IQ4_XS, on one GTX 1080 Ti. The current release still requires manual setup for Bushido.

[![Download More GPU](download.svg)](https://github.com/atlas-ocm/fwell.cpp/releases)

**Windows x64 · v0.1.1-alpha · NVIDIA Pascal SM 6.1** · [Quick start](#quick-start) · [Install with screenshots](LM-STUDIO.md) · [Benchmarks](#benchmarks) · [Verify SHA-256](SHA256SUMS)

![FWell.cpp • Download More GPU. Three memory chips download into a GTX 1080 Ti. Progress 100%.](download-more-gpu.png)

**Because buying a new graphics card is a hardware solution to a software problem.**

We tried downloading more VRAM. Windows still says 11 GB. So we rewrote a few CUDA kernels.

## Quick start

These steps set up the LM Studio engine. For Qwen3.5-9B with Bushido, use the [standalone setup](#bushido-setup).

Choose the Windows x64 SM61 ZIP under **Assets**. GitHub's automatic source archives do not include the installer.

1. Install LM Studio and its stock NVIDIA CUDA llama.cpp runtime. Keep the stock runtime installed.
2. Download the [Windows ZIP](https://github.com/atlas-ocm/fwell.cpp/releases), choose **Extract All**, then double-click **`Download More GPU.cmd`**.
3. In LM Studio, press **Ctrl+Shift+R** and check the GGUF runtime. If prompted, restart LM Studio and select **FWell.cpp (Pascal) 0.1.1**.
4. Open **Library → Load**, choose your GGUF and check **Engine Override**. Start with 4,096 tokens, Flash Attention on and one parallel request. Load the model.

> [!TIP]
> **Hold Alt and click** a preset under **Inference → Preset**, then reload the model when **Reload Needed** appears. Start with **07 LIGHT 16K Q8_0** if VRAM is tight. [See all eight presets and the illustrated guide](LM-STUDIO.md#4-apply-a-context-preset).

**SillyTavern** users can keep their LM Studio connection, typically `http://127.0.0.1:1234/v1`. A saved per-model override takes priority over the global engine. If JIT loads a larger context than you expected, check that model's saved settings.

**To uninstall**, unload the model, switch back to your previous engine, clear any FWell-specific override and run **`Uninstall FWell.cmd`** from the extracted folder.

### Updating from 0.1.0

Run **Download More GPU.cmd** from the new folder. In LM Studio, 0.1.1 installs next to 0.1.0 and both stay in the runtime list. To go back, select **FWell.cpp v0.1.0** again, then run **Uninstall FWell.cmd** from the 0.1.1 folder if you no longer want it. The eight presets are shared and stay while either version is installed. If you remove 0.1.0 with its own uninstaller, it also removes unmodified presets. Run the 0.1.1 setup again to restore them. The standalone server is replaced in place. To go back, run the 0.1.0 installer with `-Standalone`.

### What actually gets downloaded?

The installer looks for a compatible local CUDA 11 or 12 library set. With the stock CUDA 11 libraries on our test PC, the installer downloaded **0 bytes of additional CUDA libraries**. If no compatible set or verified cache is available, setup can fetch about **551 MiB** from NVIDIA and verify the archives against pinned SHA-256 hashes.

The Windows ZIP contains FWell binaries. Models, NVIDIA drivers, NVIDIA runtime DLLs and proprietary LM Studio binaries are excluded. Setup uses local NTFS hard links for LM Studio components. Run setup again after replacing the stock runtime.

**Requirements** · Windows x64, AVX2 CPU, Microsoft VC++ x64 runtime, compatible NVIDIA driver and a local NTFS profile for LM Studio integration. GPU testing has been limited to one GTX 1080 Ti 11 GB. Other GPUs and multi-GPU setups are unverified.

<details>
<summary>Standalone server and installation checks</summary>

From the extracted folder in Windows PowerShell, run `./Install-FWell.ps1 -CheckOnly` to check prerequisites or `./Install-FWell.ps1 -Verify` to inspect the installed runtime. For standalone use, run `./Install-FWell.ps1 -Standalone` and launch `%LOCALAPPDATA%\FWell-Standalone\server\llama-server.exe` with your own GGUF. Remove it with `./Install-FWell.ps1 -Standalone -Uninstall`.

</details>

## Benchmarks

All results come from one GTX 1080 Ti 11 GB on Windows. Speeds are generated tokens per second, higher is better.

**How percentages work here.** Speeds are medians of the raw measurements, shown with two decimals. A row with a single pair shows that pair. Every change is (New / Baseline − 1) × 100%, calculated from the numbers shown, so you can check it with a calculator. Compare speeds only within one table, because the tables use different builds and test series.

### Speed and context on 11 GB

**Can stock llama.cpp run the same models at the same length? In these tests, yes.** At every length that fit in VRAM, it finished with the same cache settings and all layers assigned to the GPU. FWell usually generated faster, but it did not unlock a context length that stock could not reach.

We filled the context with a synthetic journal and generated 248 tokens. The llama.cpp column shows the **faster** of two clean builds, [957aeb2](https://github.com/ggml-org/llama.cpp/tree/957aeb2e512bf105175ef5992d61d4e1842c9755), which FWell is based on, and [f72d445](https://github.com/ggml-org/llama.cpp/tree/f72d445ad04e8637cc9c0b1a91f8ddf5bd154cdf) from December 30, 2026. FWell is the released v0.1.1-alpha standalone server with the CUDA 12 backend. All layers were assigned to the GPU (`-ngl 99`, automatic fitting off).

| GGUF | Input tokens | K/V cache, MTP | llama.cpp tokens/s | Build | FWell 0.1.1 tokens/s | Decode change | Runs per side | Note |
|---|---:|---|---:|---|---:|---:|---:|---|
| Qwen3.5-9B IQ4_XS | 7,936 | F16, MTP-3 | 81.13 | 957aeb2 | 94.70 | +16.73% | 4 | Bushido H |
| Qwen3.5-9B IQ4_XS | 32,512 | F16, MTP-3 | 73.77 | f72d445 | 82.10 | +11.29% | 4 | Bushido Q |
| Qwen3.5-9B IQ4_XS | 130,816 | Q8_0, MTP-3 | 47.44 | f72d445 | 51.13 | +7.78% | 4 | Bushido Q |
| Qwen3.5-9B IQ4_XS | 130,816 | F16, MTP-3 | 49.11 | f72d445 | 46.15 | **−6.03%** | 2 | Bushido off, no room for it |
| Comet 12B v7 Q4_K_S | 32,512 | Q8_0 | 23.52 | 957aeb2 | 27.49 | +16.88% | 4 |  |
| Comet 12B v7 Q4_K_S | 130,816 | Q4_0 | 11.61 | f72d445 | 11.83 | +1.89% | 2 |  |
| Comet 12B v7 Q4_K_S | 163,584 | Q4_0 | 9.52 | f72d445 | 10.14 | +6.51% | 2 | beyond the trained window |
| Captain Eris Nebula 12B Q5_K_M | 16,128 | Q8_0 | 21.05 | f72d445 | 24.24 | +15.15% | 4 |  |
| Captain Eris Nebula 12B Q5_K_M | 32,512 | Q4_0 | 16.71 | f72d445 | 18.81 | +12.57% | 2 |  |
| Captain Eris Nebula 12B Q4_K_S | 16,128 | Q8_0 | 22.14 | f72d445 | 26.29 | +18.74% | 2 |  |
| François Huali 12B Q5_K_M | 16,128 | Q8_0 | 20.97 | f72d445 | 24.30 | +15.88% | 2 |  |
| Ethereal Aurora 12B Q5_K_M | 16,128 | Q8_0 | 21.11 | f72d445 | 23.90 | +13.22% | 2 |  |
| Mistral Nemo Instruct 2407 12B Q5_K_M | 16,128 | Q8_0 | 20.86 | f72d445 | 24.28 | +16.40% | 2 |  |

**Long prompts change the picture.** With a full context and a short answer, most of the time goes into reading the prompt, and FWell reads it slightly slower in most rows. The whole request took about as long as on stock, and up to 5.99% longer on Comet. The faster generation pays off in longer answers.

**Our loss is the most useful row.** At 128K, Bushido does not fit next to an F16 cache. Stock llama.cpp with F16 generated 49.11 tokens/s there and finished the request sooner than either FWell setup.

<details>
<summary>Prefill, full request time and other limits</summary>

| GGUF | Input tokens | llama.cpp prefill tokens/s | FWell prefill tokens/s | Prefill change | llama.cpp request, s | FWell request, s | Request change |
|---|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B IQ4_XS | 7,936 | 916.55 | 940.35 | +2.60% | 11.67 | 11.11 | −4.80% |
| Qwen3.5-9B IQ4_XS | 32,512 | 673.33 | 660.73 | −1.87% | 51.64 | 52.23 | +1.14% |
| Qwen3.5-9B IQ4_XS, Q8_0 cache | 130,816 | 270.86 | 264.85 | −2.22% | 488.26 | 498.88 | +2.18% |
| Qwen3.5-9B IQ4_XS, F16 cache | 130,816 | 308.26 | 305.25 | −0.98% | 429.48 | 434.03 | +1.06% |
| Comet 12B v7 Q4_K_S | 32,512 | 419.12 | 388.29 | −7.36% | 88.11 | 93.39 | +5.99% |
| Comet 12B v7 Q4_K_S | 130,816 | 230.19 | 219.94 | −4.45% | 589.76 | 615.95 | +4.44% |
| Comet 12B v7 Q4_K_S | 163,584 | 202.67 | 193.04 | −4.75% | 833.55 | 871.92 | +4.60% |
| Captain Eris Nebula 12B Q5_K_M | 16,128 | 359.76 | 347.05 | −3.53% | 56.65 | 56.70 | +0.09% |
| Captain Eris Nebula 12B Q5_K_M, Q4_0 cache | 32,512 | 226.79 | 226.89 | +0.04% | 158.18 | 156.45 | −1.09% |
| Captain Eris Nebula 12B Q4_K_S | 16,128 | 369.67 | 354.25 | −4.17% | 54.84 | 54.99 | +0.27% |
| François Huali 12B Q5_K_M | 16,128 | 359.96 | 348.54 | −3.17% | 56.60 | 56.46 | −0.25% |
| Ethereal Aurora 12B Q5_K_M | 16,128 | 362.26 | 345.71 | −4.57% | 56.24 | 57.01 | +1.37% |
| Mistral Nemo Instruct 2407 12B Q5_K_M | 16,128 | 358.77 | 343.91 | −4.14% | 56.81 | 57.12 | +0.55% |

A lower request time is better.

**Longest lengths we tested.** These are not hard limits. Nothing longer was tried on Qwen or Captain in this series.

| GGUF | Engine | Input + output tokens | K/V cache | Peak process VRAM, MiB | Tokens/s there | Facts recalled |
|---|---|---:|---|---:|---:|---:|
| Qwen3.5-9B IQ4_XS | llama.cpp f72d445 | 130,816 + 248 | F16 | 9,753 | 49.11 | 7 of 7 |
| Qwen3.5-9B IQ4_XS | FWell 0.1.1 | 130,816 + 248 | F16 | 9,777 | 46.15 | 7 of 7 |
| Qwen3.5-9B IQ4_XS | FWell 0.1.1 | 130,816 + 248 | Q8_0 | 8,423 | 51.13 | 7 of 7 |
| Comet 12B v7 Q4_K_S | llama.cpp f72d445 | 163,584 + 248 | Q4_0 | 9,907 | 9.52 | not measured |
| Comet 12B v7 Q4_K_S | FWell 0.1.1 | 163,584 + 248 | Q4_0 | 9,931 | 10.14 | not measured |
| Captain Eris Nebula 12B Q5_K_M | llama.cpp f72d445 | 32,512 + 248 | Q4_0 | 9,551 | 16.71 | 2 of 7 |
| Captain Eris Nebula 12B Q5_K_M | FWell 0.1.1 | 32,512 + 248 | Q4_0 | 9,571 | 18.81 | 2 of 7 |

- **Recall.** Qwen returned all seven planted facts at every length, on both engines. This series says nothing about Comet's recall, because the chat template stored in its GGUF uses markers the model reads as plain text. That does not affect the speeds, since both engines got the same tokens. In the [LM Studio test](#fwell-in-lm-studio-test-build) Comet had a Gemma template. At 32K it returned all seven facts on both engines, at 128K one complete fact on stock and none on the test build. The Nemo-based models returned anywhere from one to all seven, sometimes differently on the two engines. Fitting a long context is not the same as using it well.
- **Build 957aeb2 crashed** when loading the five Nemo-based GGUF files (Captain, François, Ethereal, Mistral Nemo) with "too many resources requested for launch". It ran once we set `GGML_CUDA_DISABLE_FUSION=1`. The newer f72d445 build loaded them normally.
- **Captain Q5_K_M at 32K with a Q8_0 cache** did not fit. The driver moved about 1.2 GB to system memory and both engines dropped below 1 token/s. Use Q4_0 there, or keep fewer layers on the GPU.
- **Settings.** One slot, Flash Attention on, no prompt cache, no context shift, greedy sampling, a fresh server for every run. Batch and microbatch were 512 for Qwen and 256 for the 12B models. Rows with two runs per side show what is possible, not a stable lead.

</details>

### FWell in LM Studio, test build

**This is a local test build, not a download.** In v0.1.1-alpha, Bushido still works only in the standalone server. The test build runs MTP-3 with the full Bushido H in an ordinary LM Studio chat. We checked LM Studio 0.4.32 build 3 with CUDA 12 on the GTX 1080 Ti.

| Ordinary chat reply, Qwen3.5-9B IQ4_XS | Generated tokens | Shown by LM Studio |
|---|---:|---:|
| First reply | 5,833 | 79.77 tokens/s |
| Second reply, after a full app restart | 4,112 | 86.65 tokens/s |

These are two single replies to different prompts, not a benchmark. The engine log showed profile H both times.

**Against LM Studio's own CUDA engine.** Same app, same local API, same model settings, alternating order. Stock is LM Studio's CUDA engine 2.90.0.

| GGUF | Task | Input tokens | K/V cache, MTP | Stock 2.90.0 tokens/s | Test build tokens/s | Decode change | Auto chose | Runs per side |
|---|---|---:|---|---:|---:|---:|---|---:|
| Qwen3.5-9B IQ4_XS | Python coding | 121 | F16, MTP-3 | 68.75 | 80.61 | +17.25% | H | 4 |
| Qwen3.5-9B IQ4_XS | Russian prose | 121 | F16, MTP-3 | 47.86 | 54.89 | +14.69% | H | 4 |
| Qwen3.5-9B IQ4_XS | Roleplay scene | 174 | F16, MTP-3 | 52.40 | 59.78 | +14.08% | H | 4 |
| Qwen3.5-9B IQ4_XS | Ukrainian calculation | 202 | F16, MTP-3 | 59.42 | 63.93 | +7.59% | H | 4 |
| Qwen3.5-9B IQ4_XS | Journal | 32,512 | F16, MTP-3 | 73.37 | 75.71 | +3.19% | Q | 4 |
| Qwen3.5-9B IQ4_XS | Journal | 130,816 | F16, MTP-3 | 47.96 | 47.01 | **−1.98%** | off | 2 |
| Comet 12B v7 Q4_K_S | Journal | 32,495 | Q8_0 | 23.91 | 29.14 | +21.87% | off | 4 |
| Comet 12B v7 Q4_K_S | Journal | 130,799 | Q4_0 | 10.80 | 11.47 | +6.20% | off | 2 |
| Captain Eris Nebula 12B Q5_K_M | Journal | 16,128 | Q8_0 | 21.13 | 24.70 | +16.90% | off | 4 |
| Captain Eris Nebula 12B Q5_K_M | Journal | 32,512 | Q4_0 | 17.56 | 19.71 | +12.24% | off | 2 |

The test build generated faster in every row except Qwen at 128K. At 32K on Qwen the runs of both engines overlap, so treat that gain as unproven. Bushido needs Qwen's MTP layer. Gains on Comet and Captain come from the regular FWell kernels. The Auto column follows from VRAM use: the test build took about 3,790 MiB more than stock with H and about 800 MiB more with Q.

**Reading a long prompt is still slower.** With a full context and a short answer, the whole request took longer on the test build in every Journal row.

<details>
<summary>Request times, LM Studio overhead, Auto and switching back</summary>

| GGUF | Task | Input tokens | Output, stock / test | Stock request, s | Test build request, s | Request change |
|---|---|---:|---:|---:|---:|---:|
| Qwen3.5-9B IQ4_XS | Python coding | 121 | 256 / 256 | 3.94 | 3.39 | −13.96% |
| Qwen3.5-9B IQ4_XS | Russian prose | 121 | 256 / 256 | 5.54 | 4.86 | −12.27% |
| Qwen3.5-9B IQ4_XS | Roleplay scene | 174 | 256 / 256 | 5.12 | 4.53 | −11.52% |
| Qwen3.5-9B IQ4_XS | Ukrainian calculation | 202 | 256 / 256 | 4.60 | 4.31 | −6.30% |
| Qwen3.5-9B IQ4_XS | Journal | 32,512 | 91 / 91 | 47.06 | 49.22 | +4.59% |
| Qwen3.5-9B IQ4_XS | Journal | 130,816 | 91 / 91 | 399.04 | 420.43 | +5.36% |
| Comet 12B v7 Q4_K_S | Journal | 32,495 | 82 / 82 | 73.81 | 78.86 | +6.84% |
| Comet 12B v7 Q4_K_S | Journal | 130,799 | 82 / 72 | 560.26 | 580.91 | +3.69% |
| Captain Eris Nebula 12B Q5_K_M | Journal | 16,128 | 110 / 119 | 48.53 | 50.05 | +3.13% |
| Captain Eris Nebula 12B Q5_K_M | Journal | 32,512 | 115 / 115 | 144.37 | 146.57 | +1.52% |

A lower request time is better. The answers were identical on the Qwen Journal rows and on Comet at 32K. In the other rows the wording differs between engines, and where the output lengths differ, the request times are not strictly comparable.

**What LM Studio costs.** The same test build, started standalone and from LM Studio, 16 pairs with an 8,192-token window. All answers matched. These pairs and the two chat replies used our first test build. The final one, used everywhere else in this section, differs only in the free-VRAM rule for H.

| Workload | Standalone tokens/s | In LM Studio tokens/s | Decode change | Standalone request, ms | LM Studio request, ms | Request change |
|---|---:|---:|---:|---:|---:|---:|
| Python coding | 85.57 | 84.07 | −1.75% | 3,201.05 | 3,255.94 | +1.71% |
| Russian prose | 57.86 | 57.32 | −0.93% | 4,630.14 | 4,672.45 | +0.91% |
| Roleplay scene | 63.39 | 63.15 | −0.38% | 4,295.05 | 4,308.30 | +0.31% |
| Ukrainian calculation | 66.51 | 66.57 | +0.09% | 4,159.14 | 4,155.14 | −0.10% |

**What Auto chose.** Auto decides once, when the model loads, and never shortens the context you asked for. On this card with 10,439 MiB free, Qwen3.5-9B IQ4_XS with MTP-3 and one slot got:

| Context window | K/V cache | Auto chose | Why |
|---:|---|---|---|
| 8,192 and 16,384 | F16 | H | Fits with at least 1,024 MiB to spare |
| 24,576 and 32,768 | F16 | Q | H would leave too little free VRAM |
| 65,536 and 98,304 | F16 | Q | H does not fit |
| 131,072 | F16 | off | Not even Q fits with the reserve |
| 131,072 | Q8_0 | Q | H does not fit |

At 16K the margin for H is small. If other programs take a little more VRAM, Auto picks Q. It also stays on the regular path without MTP, with more than one slot and on models without a matching MTP layer, such as Comet.

We set this rule after measuring H and Q on the released build. H was faster at 8K (93.68 against 89.26 tokens/s) and at 16K (89.76 against 84.50 tokens/s), four runs each, though single runs overlapped. At 32K it gave no gain (81.46 against 82.10 tokens/s) and left only 167 MiB free.

**How to see the choice.** Run `lms log stream --source runtime` in a terminal, then load the model. The test build prints one line:

```text
FWELL profile requested=auto selected=h reason=h_fits free_mib=5064 reserve_mib=384 h_extra_mib=640 i_mib=2873 q_mib=795
```

`selected` is `h`, `q` or `off`, and `reason` says why.

**Switching back.** Press **Ctrl+Shift+R** and select the stock CUDA engine. If the model has its own **Engine Override**, change it too, because it takes priority over the global choice. Then reload the model.

</details>

### Bushido benchmarks, Qwen3.5-9B IQ4_XS

**Released v0.1.1-alpha package.** Both columns are the same standalone CUDA 12 server with MTP-3 running. The only difference is the three [Bushido variables](#bushido-setup), unset or set.

| Workload | Baseline MTP-3 tokens/s | FWell Bushido tokens/s | Decode gain |
|---|---:|---:|---:|
| Python coding, English prompt (`code`) | 70.93 | **80.59** | **+13.62%** |
| Short story, Russian (`prose`) | 48.15 | **55.46** | +15.18% |
| Roleplay scene, Russian (`rp`) | 51.22 | **59.45** | +16.07% |
| Stock calculation, Ukrainian (`audit`) | 55.25 | **63.66** | +15.22% |
| **All four prompts** | **52.94** | **61.48** | **+16.13%** |

Six pairs, a fresh server for every run, alternating order. Each speed is the median of six runs. For the last row we first take the median of the four prompts in each run. Bushido was faster in all 24 prompt comparisons. Token IDs matched in all 12 runs.

| Mode | `FWELL_BUSHIDO` | Accelerated matrices | Extra VRAM |
|---|---:|---|---:|
| 0 | 0 or unset | none | 0 |
| I | 1 | 144 IQ4_XS weight matrices | 2,992 MiB |
| Q | 2 | Q6_K output head | 796 MiB |
| **H** | 3 | both, used in the table above | 3,788 MiB |

We have no paired speed series for modes I and Q on the released package, so this table lists memory only.

<details>
<summary>Bushido test settings</summary>

8,192-token context, FP16 K/V, batch and microbatch 512, Flash Attention on, one slot, one CPU thread, temperature 0. Each prompt generated 256 tokens after two 64-token warm-ups. Prompts had 121 to 202 tokens. Decode speed excludes prompt processing and comes from the server's own timings. Each run started after average CPU load dropped to 40% or below. The files matched the binaries in the published ZIP. The [setup command](#bushido-setup) leaves CPU threads, batch sizes and sampling at the server defaults, so your numbers can differ.

</details>

### Research benchmark — STRATA-05 Bushido Edition

**Research build, not the released package and not LM Studio.** This is a direct comparison with unmodified llama.cpp at commit [957aeb2](https://github.com/ggml-org/llama.cpp/tree/957aeb2e512bf105175ef5992d61d4e1842c9755), the version FWell is based on. Same GTX 1080 Ti, native Windows, Qwen3.5-9B IQ4_XS. Both sides used MTP-3.

| Workload | llama.cpp 957aeb2 tokens/s | FWell H, research tokens/s | Decode gain |
|---|---:|---:|---:|
| Python coding | 71.60 | **84.12** | +17.49% |
| Russian prose | 48.34 | **57.08** | +18.08% |
| Ukrainian calculation | 55.70 | **65.70** | +17.95% |
| Roleplay scene | 52.76 | **62.28** | +18.04% |
| **All four prompts** | **56.35** | **66.45** | **+17.92%** |

FWell H won all 16 blocks and all 64 prompt comparisons. Full request time, prompt processing included, fell from 4,765.49 to 4,073.41 ms (−14.52%). Token IDs matched for every prompt.

Protocol: 16 blocks, a fresh server for each side of a block, alternating order, 256 generated tokens per answer, greedy. Each speed is the median of 16 answers. The last row and the request time first take the geometric mean of the four prompts in each run, as the test protocol specified.

**Is the release slower than the research build? We found no sign of it.** The tables above show 80.59 and 84.12 tokens/s on Python, but they come from different test series. We ran both builds again in 16 alternating pairs with Bushido H:

| Workload | Research H tokens/s | Released 0.1.1 tokens/s | Decode change |
|---|---:|---:|---:|
| Python coding | 83.81 | 83.65 | −0.19% |
| Russian prose | 57.04 | 56.92 | −0.21% |
| Roleplay scene | 62.10 | 61.80 | −0.48% |
| Ukrainian calculation | 65.44 | 65.25 | −0.29% |

Token IDs matched. The runs vary too much to prove the builds equal within 2%, or to show a gap larger than 2%.

### 12B models against stock CUDA

**Same prompts. Same weights. Same GPU placement.** No MTP and no Bushido. These are historical results of the earlier FWell R3 build, measured before the combined installer.

The first four rows won in both run orders. The last two are single-pair observations.

| Model | GGUF | Stock CUDA | FWell R3 | Decode gain | GPU layers |
|---|---|---:|---:|---:|---:|
| Comet 12B v7 | Q4_K_S | 28.52 | **37.13** | **+30.19%** | 49/49 |
| Captain Eris Nebula 12B | Q4_K_S | 33.31 | **40.44** | +21.40% | 41/41 |
| Captain Eris Nebula 12B | Q5_K_M | 27.26 | **33.08** | +21.35% | 41/41 |
| François Huali 12B | Q5_K_M | 28.52 | **34.53** | +21.07% | 41/41 |
| Ethereal Aurora 12B | Q5_K_M | 27.58 | **33.75** | +22.37% | 41/41 |
| Mistral Nemo Instruct 2407 12B | Q5_K_M | 27.88 | **33.96** | +21.81% | 41/41 |

**The trade-off is prompt processing.** On Comet Q4_K_S, prefill fell from 647.87 to 588.73 tokens/s. FWell helps most when you spend more time reading generated replies than feeding the model fresh text.

In a live LM Studio chat on 0.1.0, one 61-token Comet reply was reported at **40.80 tokens/s**. That is a single observation, not a benchmark.

### Gemma 4 12B, research results

**Research builds only. None of this is in v0.1.1-alpha.** We tried further kernel changes on Gemma 4 12B with its separate MTP head and also ran a duel against PascaLLM. The two tests used different graphics cards, GGUF files and settings, so read them separately. They include the results we lost.

#### GTX 1080 Ti, G4-MTP-03

"Stock" is LM Studio's CUDA engine 2.90.0. "FWell 0.1.0" is our first release. "Research Plus" is an unreleased build. Prompts had about 4,090 tokens, each answer had 256. Every speed is the median of eight runs.

| GGUF | Task | MTP | Stock tokens/s | FWell 0.1.0 tokens/s | 0.1.0 vs. stock | Research Plus tokens/s | Plus vs. stock |
|---|---|---|---:|---:|---:|---:|---:|
| Gemma 4 12B QAT Q4_0 | Coding | off | 29.46 | 30.20 | +2.51% | 32.43 | +10.08% |
| Gemma 4 12B QAT Q4_0 | Coding | MTP-3 | 69.55 | 68.51 | **−1.50%** | 75.03 | +7.88% |
| Gemma 4 12B QAT Q4_0 | Roleplay | off | 29.36 | 30.03 | +2.28% | 32.41 | +10.39% |
| Gemma 4 12B QAT Q4_0 | Roleplay | MTP-3 | 46.28 | 45.64 | **−1.38%** | 50.13 | +8.32% |
| HauhauCS Balanced Q4_K_M | Coding | off | 25.49 | 30.53 | +19.77% | 30.27 | +18.75% |
| HauhauCS Balanced Q4_K_M | Coding | MTP-3 | 57.56 | 56.39 | **−2.03%** | 59.13 | +2.73% |
| HauhauCS Balanced Q4_K_M | Roleplay | off | 25.74 | 30.79 | +19.62% | 30.37 | +17.99% |
| HauhauCS Balanced Q4_K_M | Roleplay | MTP-3 | 36.95 | 35.90 | **−2.84%** | 37.68 | +1.98% |

**With MTP-3, our released 0.1.0 was slower than stock in all four rows.** Stock also reads prompts faster than Plus in every row, so on HauhauCS with MTP-3 the full request took longer on Plus despite the faster generation.

<details>
<summary>Prefill and full request time</summary>

| GGUF | Task | MTP | Stock prefill tokens/s | Plus prefill tokens/s | Change | Stock request, s | Plus request, s | Change |
|---|---|---|---:|---:|---:|---:|---:|---:|
| Gemma 4 12B QAT Q4_0 | Coding | off | 595.22 | 579.68 | −2.61% | 15.62 | 15.03 | −3.78% |
| Gemma 4 12B QAT Q4_0 | Coding | MTP-3 | 592.27 | 583.43 | −1.49% | 10.66 | 10.50 | −1.50% |
| Gemma 4 12B QAT Q4_0 | Roleplay | off | 590.93 | 580.89 | −1.70% | 15.89 | 15.19 | −4.41% |
| Gemma 4 12B QAT Q4_0 | Roleplay | MTP-3 | 597.23 | 582.56 | −2.46% | 12.63 | 12.39 | −1.90% |
| HauhauCS Balanced Q4_K_M | Coding | off | 498.66 | 469.25 | −5.90% | 18.31 | 17.23 | −5.90% |
| HauhauCS Balanced Q4_K_M | Coding | MTP-3 | 497.48 | 475.76 | −4.37% | 12.74 | 12.99 | **+1.96%** |
| HauhauCS Balanced Q4_K_M | Roleplay | off | 501.30 | 470.20 | −6.20% | 18.34 | 17.39 | −5.18% |
| HauhauCS Balanced Q4_K_M | Roleplay | MTP-3 | 501.76 | 474.28 | −5.48% | 15.31 | 15.66 | **+2.29%** |

A lower request time is better.

</details>

**Journal, a complete coding answer.** Q4_0 with MTP-3, 4,093 input and 1,602 output tokens, four pairs. Stock was not part of this series.

| Metric | FWell 0.1.0 | Research Plus | Change |
|---|---:|---:|---:|
| Decode, tokens/s | 68.05 | 74.65 | +9.70% |
| Prefill, tokens/s | 566.33 | 573.38 | +1.24% |
| Full request, s | 30.70 | 28.64 | −6.71% |

In an earlier series of four runs, stock finished the same Journal request slightly ahead of FWell 0.1.0: 64.75 against 64.21 tokens/s (−0.83%) and 31.98 against 32.31 s (+1.03%).

Later control runs were mixed. On HauhauCS Q4_K_M without MTP, Plus fell behind a rebuilt control, 27.06 against 29.28 tokens/s (−7.58%). Other programs were loading the CPU during that series, more so on the Plus side. That risk is still open, which is one reason Plus is not released.

#### Tesla T4, FWell Plus against PascaLLM

BUSHIDO-DUEL-T4 ran on one Colab Tesla T4 (SM 7.5), not on a Pascal card. Gemma 4 12B QAT UD-Q4_K_XL with the same MTP head on both sides, FWell research Plus and [PascaLLM 8c0178b](https://github.com/cardy0828/pascallm/tree/8c0178b292d18ba5df915ced2929b47730141bc7), four pairs in alternating order.

| Test | MTP | Metric | PascaLLM | FWell Plus | FWell vs. PascaLLM |
|---|---|---|---:|---:|---:|
| Go, 32 in, 128 out | off | Decode, tokens/s | **31.17** | 24.78 | −20.50% |
| | | Prefill, tokens/s | 99.58 | **181.26** | +82.02% |
| | | Full request, s | **4.40** | 5.30 | +20.45% |
| Go, 32 in, 128 out | MTP-3 | Decode, tokens/s | **60.26** | 43.97 | −27.03% |
| | | Prefill, tokens/s | 99.13 | **189.65** | +91.31% |
| | | Full request, s | **2.43** | 3.06 | +25.93% |
| Journal, 4,093 in | off | Decode, tokens/s | **27.86** | 23.58 | −15.36% |
| | | Prefill, tokens/s | 240.74 | **638.13** | +165.07% |
| | | Full request, s | **68.49** | 76.32 | +11.43% |
| Journal, 4,093 in | MTP-3 | Decode, tokens/s | **56.16** | 46.55 | −17.11% |
| | | Prefill, tokens/s | 242.84 | **632.73** | +160.55% |
| | | Full request, s | 42.40 | **39.17** | −7.62% |

**PascaLLM generated faster in every test here.** FWell processed the prompt faster. Only on Journal with MTP-3 did that outweigh the slower generation and let FWell finish first. The Journal answers differ in text and length: PascaLLM wrote 1,434 tokens, FWell 1,650 without MTP and 1,522 with it. We did not grade the answers. On Go, output token IDs matched in all pairs.

### v0.1.1-alpha against v0.1.0-alpha

**No proven speed change without Bushido.** Both released packages ran as standalone servers with the CUDA 12 backend, default settings and no MTP, on the same inputs and settings as the 12B table above. Every model ran four pairs, two in each order, 48 runs in total.

| Model | GGUF | 0.1.0 tokens/s | 0.1.1 tokens/s | Decode change | GPU layers |
|---|---|---:|---:|---:|---:|
| Comet 12B v7 | Q4_K_S | 36.65 | 36.39 | −0.71% | 49/49 |
| Captain Eris Nebula 12B | Q4_K_S | 39.05 | 39.20 | +0.38% | 41/41 |
| Captain Eris Nebula 12B | Q5_K_M | 31.89 | 32.02 | +0.41% | 41/41 |
| François Huali 12B | Q5_K_M | 32.27 | 32.22 | −0.15% | 41/41 |
| Ethereal Aurora 12B | Q5_K_M | 30.53 | 31.95 | +4.65% | 41/41 |
| Mistral Nemo Instruct 2407 12B | Q5_K_M | 32.62 | 32.73 | +0.34% | 41/41 |

Each speed is the median of four runs. The changes are small next to the variation between runs of the same version, so we don't read them as a speedup or a slowdown. Comet on 0.1.0, for example, ranged from 32.67 to 36.99 tokens/s. In the first Ethereal pair an outside load roughly halved the speed of both versions, so treat that row with extra caution.

Output token ID hashes agreed within each model configuration across all 48 runs. GPU layer counts matched. Dedicated VRAM readings differed by at most 1.30 MiB across the 23 pairs with both readings available. One reading was missing for François Huali on 0.1.0.

Comet appears twice in this README. **37.13** tokens/s is the historical R3 result against stock CUDA. **36.65** is the later repeat measurement of the released 0.1.0 package.

<details>
<summary>Prefill speeds and how the 48 runs were made</summary>

Two pairs per model ran on a busy desktop. We then repeated two more pairs per model while the machine was quiet. All four pairs count in every median.

| Model | GGUF | 0.1.0 prefill tokens/s | 0.1.1 prefill tokens/s | Prefill change |
|---|---|---:|---:|---:|
| Comet 12B v7 | Q4_K_S | 566.74 | 572.78 | +1.07% |
| Captain Eris Nebula 12B | Q4_K_S | 582.62 | 583.58 | +0.16% |
| Captain Eris Nebula 12B | Q5_K_M | 539.86 | 541.50 | +0.30% |
| François Huali 12B | Q5_K_M | 541.11 | 539.14 | −0.36% |
| Ethereal Aurora 12B | Q5_K_M | 538.10 | 534.46 | −0.68% |
| Mistral Nemo Instruct 2407 12B | Q5_K_M | 536.85 | 539.27 | +0.45% |

</details>

<details>
<summary>How we measured the 12B models and what we checked for correctness</summary>

RP05 compared the stock Windows CUDA 2.90.0 server with frozen FWell R3 2.32.0 outside the GUI. Both used 4,096 actual input token IDs, a 4,608-token capacity, 128 greedy decode steps, EOS suppressed, seed 19, FP16 K/V, Flash Attention requested, batch and microbatch 256, six CPU threads and a three-token warm-up. Speeds are medians of the original records, one or two pairs per model. Both engines used the same Gemma chat template.

In a separate diagnostic, the optimization toggle and the unmodified R3 control agreed on 6,291,472 finite logits over 16 steps per model for Comet Q4_K_S and Captain Q5_K_M. This checks those inputs only.

**CUDA 11 vs. 12.8** · In RP06-A1 all 13 measured pairs matched on full logits. Comet 32K Q8 reached 29.32 vs. 27.95 tokens/s in one pair. Captain 16K Q8 reached 23.80 vs. 24.12 tokens/s, medians of four pairs (−1.33%). These runs used a separate harness. They don't establish a universal winner.

</details>

## The 160K experiment

**The card still had 11 GB. The first token was still there.**

Comet 12B Q4_K_S uses sliding-window attention in most layers. We kept a compact FP16 cache for local attention and used Q4_0 for global keys and values. At 160K, the global cache occupied **2,880 MiB** and the local cache **400 MiB**. The global cache retained positions 0 through 163,839.

| Test | Input tokens | Generated | Decode | GPU layers |
|---|---:|---:|---:|---:|
| 128K story recall · RP03-A10-B | 130,816 | 99 | 11.79 t/s | 49/49 |
| **160K stress test · RP03-A2** | **163,584** | **256** | **11.05 t/s** | **49/49** |
| 176K stress test · RP03-A2 | 179,968 | 256 | 7.58 t/s | 49/49 |

At 128K, Comet recovered all three planted codes and scored **14/17** on one synthetic story. It also mixed up events involving two different objects. First-token latency was about ten minutes.

**160K exceeds Comet's native 128K window.** The run proves capacity on an experimental build. It gives no guarantee of reliable recall at that depth. At 176K, PCIe traffic rose sharply. We stopped both 192K attempts before generation.

**Stock llama.cpp can do this too.** In a later test, build f72d445 also processed 163,584 input tokens on this card with a Q4_0 cache, at 9.52 tokens/s. Both engines needed the model's context cap raised with `--override-kv gemma3.context_length=int:163840`. FWell 0.1.1 reached 10.14 in the same test. That run measured capacity and speed, not recall. [Details](#speed-and-context-on-11-gb)

The mixed-cache tests used research builds and settings. Selecting 160K in the alpha GUI alone won't reproduce them.

## Bushido setup

Bushido is an experimental set of Pascal kernels for models that carry their own MTP draft layer. It is **off by default** and works in the **standalone server with the CUDA 12 backend** only.

It was built and tested on one model, **Qwen3.5-9B IQ4_XS** with its built-in MTP head. The kernels accept only that model's IQ4_XS and Q6_K matrix shapes. Other models keep the regular path. The 12B models we benchmark have no MTP layer, so Bushido does nothing for them.

1. In the extracted FWell folder, open Windows PowerShell and run `./Install-FWell.ps1 -Standalone`. The output must say **Detected CUDA runtime: 12.x**.
2. Download [Qwen3.5-9B-IQ4_XS.gguf](https://huggingface.co/unsloth/Qwen3.5-9B-MTP-GGUF) (5.5 GB).
3. Set the model path below and run the block in one PowerShell window. For coding tools, use `http://127.0.0.1:8080/v1` as the API base URL.

```powershell
$env:FWELL_STRATA_MMVQ='14'
$env:FWELL_CUDA_GRAPH_N4='1'
$env:FWELL_BUSHIDO='3'
& "$env:LOCALAPPDATA\FWell-Standalone\server\llama-server.exe" -m "C:\Models\Qwen3.5-9B-IQ4_XS.gguf" --host 127.0.0.1 --port 8080 -ngl 99 -c 8192 -np 1 -fa on --spec-type draft-mtp --spec-draft-n-max 3
```

The server repacks the weights at load time, which usually took 8 to 11 seconds here and up to 19 seconds when we reloaded the model in one process. It does so only with one slot, `draft-mtp` as the only speculative type and `--spec-draft-n-max 3`. In any other setup it prints a notice, allocates nothing extra and runs normally. An invalid value stops the server with a message. The CUDA 11 backend refuses values 1 to 3 and says so.

To turn it off, close the server and that PowerShell window, or run `Remove-Item Env:FWELL_BUSHIDO,Env:FWELL_STRATA_MMVQ,Env:FWELL_CUDA_GRAPH_N4`.

`FWELL_BUSHIDO=3` needs 3,788 MiB of extra VRAM. If that is too much, `2` needs 796 MiB. [All modes](#bushido-benchmarks-qwen35-9b-iq4_xs).

LM Studio starts its own server process and does not expose these variables. It also turns on MTP only for llama.cpp engines numbered 2.15.0 or higher, and FWell is still at 0.1.1. So the released Bushido brings no speedup there. Our [local test build](#fwell-in-lm-studio-test-build) solves this but is not released yet.

## Under the hood

- **Exact Tile** reuses quantized activations across output rows in Pascal DP4A kernels.
- **Fused Gate + Up** combines two feed-forward projections during decode.
- **Sandwich RMSNorm** reduces the number of separate operations between layers.
- **Attention epilogue** combines work on Q/K/V and cache writes. In one Comet experiment, CUDA launches fell from 918 to 726 per token.
- **CUDA Graphs** replay compatible decode work to reduce launch overhead.

The hardware stayed exactly where it was. We just gave it less work to do per token.

## Show us your Pascal

Got a GTX 1070, a Titan Xp or a Tesla P40? We'd love a second data point. Include your GPU, driver, LM Studio version, selected CUDA libraries, exact GGUF, **actual prompt length**, cache types, GPU offload and generation length. Run stock and FWell in both orders. Report prefill and decode separately. A slowdown is useful too.

Please keep private chats, model weights, credentials and personal paths out of reports.

---

Built on [llama.cpp](https://github.com/ggml-org/llama.cpp). Bushido uses kernels from [Strata](https://github.com/Niko1221/Strata) and a geometry idea from [PascaLLM](https://github.com/cardy0828/pascallm). Independent community project. No affiliation with NVIDIA or LM Studio.

**Made in Ukraine 🇺🇦** · **$0** spent on a new graphics card.
