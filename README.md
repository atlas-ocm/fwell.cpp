![FWell.cpp • Download More GPU. Three memory chips download into a GTX 1080 Ti. Progress 100%.](download-more-gpu.png)

# FWell.cpp — Pascal Edition

**Because buying a new graphics card is a hardware solution to a software problem.**

We tried downloading more VRAM. Windows still says 11 GB.

So we rewrote a few CUDA kernels. On a **GTX 1080 Ti**, Comet 12B went from **28.52 to 37.13 tokens/s** in a paired benchmark. Then we pushed a separate experimental build to **163,840 tokens** with **all 49 layers on the GPU**.

**Windows alpha** · [Install with screenshots](LM-STUDIO.md) · [Verify SHA-256](SHA256SUMS)

[![Download More GPU](download.svg)](https://github.com/atlas-ocm/fwell.cpp/releases)

**Windows x64 · v0.1.1-alpha · NVIDIA Pascal SM 6.1** · [Quick start](#quick-start) · [Benchmarks](#benchmarks) · [The 160K experiment](#the-160k-experiment)

FWell.cpp is a Pascal-tuned build of [llama.cpp](https://github.com/ggml-org/llama.cpp) for local GGUF inference. Pick it as your engine in LM Studio, keep your models and chat history, and use SillyTavern as usual. A standalone server is included too.

> **What does 40.80 tokens/s mean?** That's what LM Studio reported for one 61-token Comet reply in a live chat on 0.1.0. At 160K, the experimental build decoded at **11.05 tokens/s**. Same card, very different workloads.

## Quick start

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

**One GTX 1080 Ti. Same prompts. Same weights. Same GPU placement.**

The first four rows won in both run orders. The last two are single-pair observations. Speeds are generated tokens per second, higher is better.

| Model | GGUF | Stock CUDA | FWell R3 | Decode gain | GPU layers |
|---|---|---:|---:|---:|---:|
| Comet 12B v7 | Q4_K_S | 28.52 | **37.13** | **+30.19%** | 49/49 |
| Captain Eris Nebula 12B | Q4_K_S | 33.31 | **40.44** | +21.40% | 41/41 |
| Captain Eris Nebula 12B | Q5_K_M | 27.26 | **33.08** | +21.35% | 41/41 |
| François Huali 12B | Q5_K_M | 28.52 | **34.53** | +21.07% | 41/41 |
| Ethereal Aurora 12B | Q5_K_M | 27.58 | **33.75** | +22.37% | 41/41 |
| Mistral Nemo Instruct 2407 12B | Q5_K_M | 27.88 | **33.96** | +21.81% | 41/41 |

**The trade-off is prompt processing.** On Comet Q4_K_S, prefill fell from 647.87 to 588.73 tokens/s. FWell helps most when you spend more time reading generated replies than feeding the model fresh text.

### v0.1.1-alpha against v0.1.0-alpha

Both released packages, installed as standalone servers with the CUDA 12 backend, default settings, no MTP. Same inputs and settings as the table above. Every model ran four pairs in both orders. The first two pairs ran on a busy desktop and scattered from −6.5% to +10.0%, so we repeated each model while the machine was quiet. In the first Ethereal pair an outside load roughly halved the speed of both versions. Token IDs matched in all 48 runs. GPU layers matched and peak dedicated VRAM agreed within 2 MiB. Speeds and percentages are medians.

| Model | GGUF | 0.1.0 tokens/s | 0.1.1 tokens/s | Decode change, four pairs | Decode change, two quiet pairs | Prefill change | GPU layers |
|---|---|---:|---:|---:|---:|---:|---:|
| Comet 12B v7 | Q4_K_S | 36.65 | 36.39 | +0.1% | +0.5% / −0.4% | +0.2% | 49/49 |
| Captain Eris Nebula 12B | Q4_K_S | 39.05 | 39.20 | 0.0% | +0.4% / +0.4% | −0.3% | 41/41 |
| Captain Eris Nebula 12B | Q5_K_M | 31.89 | 32.02 | +0.1% | +0.1% / +0.7% | +0.1% | 41/41 |
| François Huali 12B | Q5_K_M | 32.27 | 32.22 | −0.4% | −1.1% / 0.0% | −0.2% | 41/41 |
| Ethereal Aurora 12B | Q5_K_M | 30.53 | 31.95 | +3.6% | +3.2% / 0.0% | −0.3% | 41/41 |
| Mistral Nemo Instruct 2407 12B | Q5_K_M | 32.62 | 32.73 | +0.3% | +0.9% / −0.2% | 0.0% | 41/41 |

<details>
<summary>How we measured it and what we checked for correctness</summary>

RP05 compared the stock Windows CUDA 2.90.0 server with frozen FWell R3 2.32.0 outside the GUI. Both used 4,096 actual input token IDs, a 4,608-token capacity, 128 greedy decode steps, EOS suppressed, seed 19, FP16 K/V, Flash Attention requested, batch and microbatch 256, six CPU threads and a three-token warm-up. Values come from the original paired report before rounding. Both engines used the same Gemma chat template.

In a separate diagnostic, the optimization toggle and the unmodified R3 control agreed on 6,291,472 finite logits over 16 steps per model for Comet Q4_K_S and Captain Q5_K_M. This checks those inputs only.

**CUDA 11 vs. 12.8** · In RP06-A1 all 13 measured pairs matched on full logits. Comet 32K Q8 reached 29.32 vs. 27.95 tokens/s in one pair. Captain 16K Q8 showed a median paired change of −1.31% over four pairs. These runs used a separate harness. They don't establish a universal winner.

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

The mixed-cache tests used research builds and settings. Selecting 160K in the alpha GUI alone won't reproduce them. The stock versus R3 benchmarks above predate the combined installer.

## Bushido, experimental

Bushido is a set of Pascal kernels for models that carry their own MTP draft layer. It is **off by default** and works in the **standalone server with the CUDA 12 backend** only.

It was built and tested on one model, **Qwen3.5-9B IQ4_XS** with its built-in MTP head. The kernels accept only that model's IQ4_XS and Q6_K matrix shapes. Other models keep the regular path. The RP models we benchmark have no MTP layer, so Bushido does nothing for them.

```powershell
$env:FWELL_STRATA_MMVQ='14'
$env:FWELL_CUDA_GRAPH_N4='1'
$env:FWELL_BUSHIDO='3'
& "$env:LOCALAPPDATA\FWell-Standalone\server\llama-server.exe" -m "C:\Models\Qwen3.5-9B-IQ4_XS.gguf" --host 127.0.0.1 --port 8080 -ngl 99 -c 8192 -np 1 -fa on --spec-type draft-mtp --spec-draft-n-max 3
```

| FWELL_BUSHIDO | Repacked weights | Extra VRAM |
|---:|---|---:|
| 0 or unset | none | 0 |
| 1 | IQ4_XS | 2,992 MiB |
| 2 | Q6_K output head | 796 MiB |
| 3 | both | 3,788 MiB |

The server repacks the weights at load time, which usually took 8 to 11 seconds here and up to 19 seconds when we reloaded the model in one process. It does so only with one slot, `draft-mtp` as the only speculative type and `--spec-draft-n-max 3`. In any other setup it prints a notice, allocates nothing extra and runs normally. An invalid value stops the server with a message. The CUDA 11 backend refuses values 1 to 3 and says so.

On our GTX 1080 Ti this package generated **61.5 tokens/s** with these three variables and **53.0 tokens/s** with the same MTP setup without them (8K context, FP16 K/V, batch 512, median over four Russian test prompts, 256 tokens each, greedy, six paired runs). The average over the four prompts rose in every pair, by 12.7 to 18.3 %. The coding prompt alone went from 70.9 to 80.6 tokens/s. To turn it off, close the server and that PowerShell window, or run `Remove-Item Env:FWELL_BUSHIDO,Env:FWELL_STRATA_MMVQ,Env:FWELL_CUDA_GRAPH_N4`.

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
