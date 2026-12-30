# FWell.cpp — Pascal Edition

## 80.6 tokens/s on Qwen3.5-9B. On a GTX 1080 Ti.

**IQ4_XS · coding benchmark · MTP-3 · Bushido on · standalone CUDA 12 server · 11 GB VRAM.** The same server without Bushido made 70.9. The other three test prompts ran at 55.5 to 63.7. Bushido is not available in LM Studio. [Full table](#bushido-benchmarks-qwen35-9b-iq4_xs) · [Turn it on](#bushido-setup)

FWell.cpp is a Pascal-optimized GGUF inference runtime for coding, general-purpose inference and roleplay. It is built on [llama.cpp](https://github.com/ggml-org/llama.cpp) and runs as an LM Studio engine or a standalone server.

| Result | Measured on | Conditions |
|---|---|---|
| **80.6 tokens/s**, coding | Qwen3.5-9B IQ4_XS | v0.1.1-alpha, standalone CUDA 12, MTP-3 with Bushido. [Details](#bushido-benchmarks-qwen35-9b-iq4_xs) |
| **+30.19%** decode, 28.52 → 37.13 tokens/s | Comet 12B Q4_K_S | Against stock CUDA. Earlier FWell R3 build, no MTP. [Details](#12b-models-against-stock-cuda) |
| **163,840-token** context on 11 GB | Comet 12B Q4_K_S | Experimental research build, 11.05 tokens/s, beyond the model's native window. [Details](#the-160k-experiment) |

[How much context actually fits?](#speed-and-context-on-11-gb) · The three results above come from separate tests.

**Planned for the next build** · We're optimizing selected models and working on automatic profile selection at model load. FWell will use the model, quantization, requested context and available VRAM to choose a compatible profile. We're testing whether Auto can also select the full Bushido H profile for MTP-3 when it fits. The current release still requires manual setup for Bushido.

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

Can stock llama.cpp run the same model at the same context length and speed? Our short coding test answers only part of that question. Both engines loaded Qwen3.5-9B IQ4_XS with an 8,192-token window in our STRATA-05 research comparison. The Python request used **121 input tokens and 256 generated tokens**. It measured 71.60 tokens/s on upstream llama.cpp and 84.12 on the FWell H research build.

The [160K experiment](#the-160k-experiment) used a different model, Comet 12B, and an experimental cache layout. It did not measure stock llama.cpp at 160K.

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

LM Studio starts its own server process and does not expose these variables. Bushido was not tested there and brings no speedup in LM Studio.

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
