# FWell.cpp v0.1.1-alpha on Windows

Use this guide to run GGUF models in LM Studio or connect SillyTavern to its local server. FWell.cpp is an independent build of [llama.cpp](https://github.com/ggml-org/llama.cpp/tree/957aeb2e512bf105175ef5992d61d4e1842c9755). The package includes a standalone server and experimental LM Studio integration.

**Tested on** a GeForce GTX 1080 Ti 11 GB, Windows x64, LM Studio 0.4.32 build 3 and the stock CUDA llama.cpp runtime 2.90.0. Other SM 6.1 GPUs, other LM Studio releases and multi-GPU systems are unverified.

## 1. Download and check the package

Use the [GitHub Releases page](https://github.com/atlas-ocm/fwell.cpp/releases). Choose **`fwell-v0.1.1-alpha-windows-x64-sm61.zip`** under Assets. The automatic GitHub source archives do not contain the Windows installer.

Open PowerShell in your download folder and run

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\fwell-v0.1.1-alpha-windows-x64-sm61.zip' | Format-List
```

Compare all 64 characters with [SHA256SUMS](SHA256SUMS). Letter case does not matter. If they differ, discard the download and get a fresh copy.

## 2. Install and select the engine

1. Use Windows x64 with an AVX2 CPU, the Microsoft Visual C++ x64 runtime, a compatible NVIDIA driver and a local NTFS profile.
2. In LM Studio press **Ctrl+Shift+R**. Install the standard **CUDA llama.cpp (Windows)** runtime if needed. Keep it installed.
3. In File Explorer right-click the downloaded ZIP, choose **Extract All**, then open the extracted folder. Double-click **Download More GPU.cmd**. Read the final status and log location before closing the console.
4. Open LM Studio and press **Ctrl+Shift+R** again. In **Runtime Selections → GGUF**, choose **FWell.cpp v0.1.1**. If the entry is missing, exit LM Studio from the tray, reopen it and check the selector again.

![The GGUF selector at the top of Runtime settings shows FWell.cpp v0.1.0](screenshots/01-runtime.png)

The screenshots were taken with 0.1.0. The entry now reads 0.1.1. The selector at the top is the important control. The list below can still show the stock CPU, CUDA and Vulkan engines. The runtime identifier is `Pascal@0.1.1`.

Setup chooses a matching CUDA 11 or CUDA 12 backend. It can reuse local libraries or verified cached archives. If needed, it downloads up to about 551 MiB from NVIDIA. It does not install a driver or toolkit. The ZIP excludes models, NVIDIA runtime DLLs and proprietary LM Studio binaries.

LM Studio integration uses local hard links to stock components. **Do not edit the linked files.** Rerun setup after replacing the stock runtime or its vendor package. Setup may start LM Studio while checking registration.

### Update or go back

**Updating from 0.1.0.** Run **Download More GPU.cmd** from the new folder. In LM Studio, 0.1.1 installs next to 0.1.0 and both stay in the runtime list. To go back, select **FWell.cpp v0.1.0** again, then run **Uninstall FWell.cmd** from the 0.1.1 folder if you no longer want it. The eight presets are shared and stay while either version is installed. If you remove 0.1.0 with its own uninstaller, it also removes unmodified presets. Run the 0.1.1 setup again to restore them. The standalone server is replaced in place. To go back, run the 0.1.0 installer with `-Standalone`.

## 3. Load a model

Open **Library**, select the exact GGUF quantization you want, then open **Load**. Check **Engine Override** before loading. **Automatic** follows the global engine. An explicit per-model choice takes priority. Changing the override can unload existing instances of that model.

| Follow the global default | Choose FWell.cpp for one model |
|---|---|
| ![Automatic points to FWell.cpp and exposes context, GPU offload, batch and Flash Attention settings](screenshots/03-load.png) | ![Engine Override set explicitly to FWell.cpp 0.1.0](screenshots/04-override.png) |

For a first test, set **Context Length** to **4096**, **Max Concurrent Predictions** to **1** and **Flash Attention** to **On**. Set **GPU Offload** to fit your card. The layer count and 32K context in the screenshots are examples. Click **Load Model**, wait for **Ready** and try a short prompt.

## 4. Apply a context preset

> [!IMPORTANT]
> Hold **Alt** while clicking a preset to apply its **load-time** settings. Then **reload the model**. A normal click can leave the existing context and KV cache in use.

1. In **Model Server**, select the loaded model. Open **Inference → Preset**.
2. Hover over a preset. Check the **Load-time Configuration** section of the tooltip. The message “No fields of this preset apply in this context” refers to the empty inference settings.
3. Hold **Alt** and click the preset. If **Reload Needed** appears, use the reload control and wait for **Ready**.
4. In **Load**, verify the context length, K and V cache types and parallel count. You can also edit these manually. If load-time settings are missing, check LM Studio's experimental support for model load configuration in presets.

![The preset tooltip shows Hold Alt and the context, parallel, batch and cache values](screenshots/06-alt-detail.png)

![The model indicates Reload Needed after a load configuration change](screenshots/05-alt.png)

The screenshots show the original six presets. This release also includes **07 LIGHT** and **08 LIGHT**.

| Preset | Context tokens | Requested K / V |
|---|---:|---|
| 01 FAST | 16,384 | F16 |
| 02 BALANCED | 32,768 | Q8_0 |
| 03 LONG | 49,152 | Q8_0 |
| 04 EXTENDED | 65,536 | Q4_0 |
| 05 ULTRA | 98,304 | Q4_0 |
| 06 ELASTIC | 131,072 | Q4_0 |
| 07 LIGHT | 16,384 | Q8_0 |
| 08 LIGHT | 24,576 | Q8_0 |

Each preset requests Flash Attention, one parallel prediction, evaluation and physical batches of 256 and AutoFit off. Presets do not set GPU offload or sampling. The model's supported context and available VRAM still matter.

**If prompt processing and generation both slow down**, check dedicated and shared GPU memory in Task Manager. Reduce the context and reload. On our 11 GB card, Captain 12B Q5_K_M left about 200 MiB free at 32K Q8_0. At 16K Q8_0 it left about 960 MiB free. Try **07 LIGHT** first for a model near the memory limit.

If a preset is missing, rerun **Download More GPU.cmd**. The installer checks presets even when it reports **Already installed**. It preserves existing files with conflicting names or identifiers. Check their values before use. Reopen the preset menu or restart LM Studio if necessary.

## 5. Connect SillyTavern

In **Model Server**, start the server and check the address displayed by LM Studio.

![LM Studio Model Server is running locally on port 1234](screenshots/02-server.png)

In SillyTavern choose an OpenAI-compatible chat completion connection. For the default local port use `http://127.0.0.1:1234/v1` as the base URL. Select your model and try a short streaming reply. If LM Studio requires authentication, use its local credentials.

For automatic loading, check **Runtime Selections → GGUF**, the model's **Engine Override** and saved load defaults. After the first JIT request, verify the actual context, KV types and parallel settings again. A previous manual load may have used different settings.

## 6. Verify, switch back or remove

Run these commands separately in Windows PowerShell from the extracted folder.

| Task | Command or action |
|---|---|
| Check prerequisites | `.\Install-FWell.ps1 -CheckOnly` |
| Verify installed files and registration | `.\Install-FWell.ps1 -Verify` |
| Switch back | Eject the model, clear its FWell override and select the stock CUDA runtime under **Ctrl+Shift+R → GGUF**. |
| Uninstall | After switching back, double-click **Uninstall FWell.cmd**. Keep any backups you still need. |
| Standalone installation | `.\Install-FWell.ps1 -Standalone` |
| Remove standalone installation | `.\Install-FWell.ps1 -Standalone -Uninstall` |

The standalone executable is `%LOCALAPPDATA%\FWell-Standalone\server\llama-server.exe`. Supply your own GGUF and model options. Standalone mode does not require LM Studio.

## Test scope and licenses

For 0.1.1, setup ran on a live LM Studio 0.4.32 profile with the CUDA 11 libraries of the stock runtime. The app listed the engine as compatible. Comet 12B Q4_K_S loaded at 4,096 tokens and gave the same reply on 0.1.1 and 0.1.0. Switching to 0.1.0 and back worked, and uninstalling restored the previous engine. We did not repeat the preset menu, SillyTavern and long-context checks from 0.1.0.

For 0.1.0, the installer added all eight presets in an isolated profile and restored two missing presets on repeat installation. On the existing LM Studio profile, all eight definitions matched and all eight files retained their hashes, timestamps and file IDs. The user confirmed visibility in the menu. The empty-directory test on that live profile was skipped because a process remained active.

FWell's original changes are [MIT licensed](LICENSE). The ZIP includes the upstream license, third-party notices and dependency terms. LM Studio and NVIDIA components remain subject to their respective terms. This is an independent community project.
