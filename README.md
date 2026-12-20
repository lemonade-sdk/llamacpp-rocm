# llamacpp-rocm

<a href="https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest" title="Download the latest release">
  <img src="https://img.shields.io/github/v/release/lemonade-sdk/llamacpp-rocm?logo=github&logoColor=white" alt="GitHub release (latest by date)" />
</a>
<a href="https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest" title="View latest release date">
  <img src="https://img.shields.io/github/release-date/lemonade-sdk/llamacpp-rocm?logo=github&logoColor=white" alt="Latest release date" />
</a>
<a href="LICENSE" title="View license">
  <img src="https://img.shields.io/github/license/lemonade-sdk/llamacpp-rocm?logo=opensourceinitiative&logoColor=white&cacheBust=1)" alt="License" />
</a>
<a href="https://github.com/ROCm/TheRock" title="Powered by TheRock ROCm nightly builds">
  <img src="https://img.shields.io/badge/ROCm-TheRock%20nightly-blue?logo=amd&logoColor=white" alt="ROCm: TheRock nightly" />
</a>
<a href="https://github.com/ggerganov/llama.cpp" title="Powered by llama.cpp">
  <img src="https://img.shields.io/badge/🦙Powered%20by-llama.cpp-blue?logo=llama&logoColor=white" alt="Powered by llama.cpp" />
</a>
<a href="#-supported-devices" title="Platform support">
  <img src="https://img.shields.io/badge/OS-Windows%20%7C%20Ubuntu-0078D6?logo=windows&logoColor=white" alt="Platform: Windows | Ubuntu" />
</a>
<a href="#-supported-devices" title="GPU targets">
  <img src="https://img.shields.io/badge/GPU-gfx110X%20%7C%20gfx1150%20%7C%20gfx1151%20%7C%20gfx1152%20%7C%20gfx1153%20%7C%20gfx117X%20%7C%20gfx120X%20%7C%20gfx103X%20%7C%20gfx90c%20%7C%20gfx90a%20%7C%20gfx908%20%7C%20gfx906-00B04F?logo=amd&logoColor=white" alt="GPU Targets" />
</a>


We provide nightly builds of **llama.cpp** with **AMD ROCm™** acceleration from TheRock's nightly builds - delivering the freshest, cutting-edge builds available. Our automated pipeline specifically targets seamless integration with [**🍋 Lemonade**](https://github.com/lemonade-sdk/lemonade) and similar AI applications requiring high-performance GPU inference.

> [!IMPORTANT]  
> **Contribution & Support Notice**: While this project currently focuses on integrating llama.cpp+ROCm in a specific production context, our broader goal is to contribute meaningfully to the llama.cpp+ROCm ecosystem. We're not set up to provide comprehensive technical support, but we welcome collaborations, idea exchanges, or contributions that help advance this space.

## 🎯 Supported Devices

This build specifically targets the following GPU architectures:
- **gfx1151** (RDNA3.5 APU) - Radeon 8065S/8060S/8050S/8040S (e.g. Ryzen AI Max+ 395, Ryzen AI Max 390)
- **gfx1150** (RDNA3.5 APU) - Radeon 890M/880M (e.g. Ryzen AI 9 HX 370, Ryzen AI 9 365)
- **gfx1152** (RDNA3.5 APU) - Radeon 860M/840M (e.g. Ryzen AI 7 350, Ryzen AI 5 340)
- **gfx1153** (RDNA3.5 APU) - Radeon 820M (e.g. Ryzen AI 5 330)
- **gfx117X** (gfx1170, gfx1171)
- **gfx120X** (RDNA4 GPUs: gfx1200, gfx1201) - includes AMD Radeon RX 9070 XT/9070 GRE/9070, RX 9060 XT/9060, RX 9050 and Radeon AI PRO R9700/R9700S/R9600/R9600D
- **gfx110X** (RDNA3 GPUs: gfx1100, gfx1101, gfx1102, gfx1103) - includes AMD Radeon dGPUs: RX 7900 XTX/XT/GRE, RX 7800 XT, RX 7700 XT/7700, RX 7600 XT/7600, PRO W7900/W7800/W7700, PRO V710 and iGPUs: Radeon 780M/760M/740M
- **gfx103X** (RDNA2 GPUs: gfx1030, gfx1031, gfx1032, gfx1034) - includes AMD Radeon dGPUs: RX 6900 XT, RX 6800 XT/6800, RX 6700 XT, PRO W6800, PRO V620. Discrete GPUs only; RDNA2 APUs such as gfx1033, gfx1035 and gfx1036 are not included
- **gfx90c** (GCN5.0 GPU) - AMD Radeon Vega iGPUs on Ryzen 4000/5000/6000 series
- **gfx90a** (CDNA2 GPU) - AMD Instinct MI250X/MI250/MI210
- **gfx908** (CDNA GPU) - AMD Instinct MI100
- **gfx906** (GCN5.1 GPU) - AMD Instinct MI50/MI60, Radeon VII, Radeon Pro VII

A GPU whose gfx target is listed above is covered even if its name is not.

**All builds include ROCm™ built-in** - no separate ROCm™ installation required! The exact TheRock nightly version is listed in each release's notes.

## 🚀 Automated Builds

Our automated GitHub Actions workflow creates nightly builds for:
- **Windows** and **Ubuntu** operating systems
- **Multiple GPU targets**: `gfx1151`, `gfx1152`, `gfx1153`, `gfx1150`, `gfx117X`, `gfx110X`, `gfx120X`, `gfx103X`, `gfx90c`, `gfx90a`, `gfx908`, `gfx906`
- **ROCm™ built-in** - complete runtime libraries included


| GPU Target | Ubuntu | Windows |
|-------------|--------|---------|
| **gfx110X** | [![Download Ubuntu gfx110X](https://img.shields.io/badge/Download-Ubuntu%20gfx110X-blue)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) | [![Download Windows gfx110X](https://img.shields.io/badge/Download-Windows%20gfx110X-green)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) |
| **gfx1150** | [![Download Ubuntu gfx1150](https://img.shields.io/badge/Download-Ubuntu%20gfx1150-blue)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) | [![Download Windows gfx1150](https://img.shields.io/badge/Download-Windows%20gfx1150-green)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) |
| **gfx1151** | [![Download Ubuntu gfx1151](https://img.shields.io/badge/Download-Ubuntu%20gfx1151-blue)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) | [![Download Windows gfx1151](https://img.shields.io/badge/Download-Windows%20gfx1151-green)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) |
| **gfx1152** | [![Download Ubuntu gfx1152](https://img.shields.io/badge/Download-Ubuntu%20gfx1152-blue)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) | [![Download Windows gfx1152](https://img.shields.io/badge/Download-Windows%20gfx1152-green)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) |
| **gfx1153** | [![Download Ubuntu gfx1153](https://img.shields.io/badge/Download-Ubuntu%20gfx1153-blue)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) | [![Download Windows gfx1153](https://img.shields.io/badge/Download-Windows%20gfx1153-green)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) |
| **gfx117X** | [![Download Ubuntu gfx117X](https://img.shields.io/badge/Download-Ubuntu%20gfx117X-blue)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) | [![Download Windows gfx117X](https://img.shields.io/badge/Download-Windows%20gfx117X-green)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) |
| **gfx120X** | [![Download Ubuntu gfx120X](https://img.shields.io/badge/Download-Ubuntu%20gfx120X-blue)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) | [![Download Windows gfx120X](https://img.shields.io/badge/Download-Windows%20gfx120X-green)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) |
| **gfx103X** | [![Download Ubuntu gfx103X](https://img.shields.io/badge/Download-Ubuntu%20gfx103X-blue)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) | [![Download Windows gfx103X](https://img.shields.io/badge/Download-Windows%20gfx103X-green)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) |
| **gfx90c** | [![Download Ubuntu gfx90c](https://img.shields.io/badge/Download-Ubuntu%20gfx90c-blue)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) | [![Download Windows gfx90c](https://img.shields.io/badge/Download-Windows%20gfx90c-green)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) |
| **gfx90a** | [![Download Ubuntu gfx90a](https://img.shields.io/badge/Download-Ubuntu%20gfx90a-blue)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) | [![Download Windows gfx90a](https://img.shields.io/badge/Download-Windows%20gfx90a-green)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) |
| **gfx908** | [![Download Ubuntu gfx908](https://img.shields.io/badge/Download-Ubuntu%20gfx908-blue)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) | [![Download Windows gfx908](https://img.shields.io/badge/Download-Windows%20gfx908-green)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) |
| **gfx906** | [![Download Ubuntu gfx906](https://img.shields.io/badge/Download-Ubuntu%20gfx906-blue)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) | [![Download Windows gfx906](https://img.shields.io/badge/Download-Windows%20gfx906-green)](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest) |

> **⚡ Ready to Run**: All releases include complete ROCm™ runtime libraries - just download and go!

> **Linux (gfx1150/APU):** OOM despite free VRAM? Add `ttm.pages_limit=12582912` (48 GB) to the kernel cmdline (e.g. GRUB), run `update-grub`, then reboot. See [TheRock FAQ](https://github.com/ROCm/TheRock/blob/main/docs/faq.md#gfx1151-strix-halo-specific-questions) for more.

---

## 🧪 Quick Smoketest

To verify your download is working correctly:

1. **Download** the appropriate build for your GPU target from our [latest releases](https://github.com/lemonade-sdk/llamacpp-rocm/releases/latest)
2. **Extract** the archive to your preferred directory
3. **Test** with any GGUF model from Hugging Face:

```bash
llama-server -m YOUR_GGUF_MODEL_PATH -ngl 99
```

> **💡 Tip**: Use `-ngl 99` to offload all layers to GPU for maximum acceleration. The exact number of layers may vary by model, but 99 ensures all available layers are offloaded.

> **🍋 Lemonade Integration**: You can also test these builds directly with [**Lemonade**](https://github.com/lemonade-sdk/lemonade) for a seamless AI application experience *(coming soon!)*

---

## ✅ Release Qualification

A release is published only when every archive in it passes:

- **Static checks on every archive** - the GPU code really covers every gfx target of its family, nothing it needs comes from outside the archive, the Linux binaries start on Ubuntu 22.04 and look for libraries only next to themselves, `llama-server` still accepts the flags Lemonade uses, and every archive was built from the same llama.cpp commit and ROCm nightly.
- **Inference on real hardware** - the gfx1151 archives (Windows and Linux) are run on Strix Halo machines, and the run must prove the GPU did the work, that the GPU is the gfx1151 it was meant to test, and that ROCm was loaded from the archive itself.

If any archive fails, there is no release that night, so every release always contains every GPU target on both Windows and Ubuntu.

Each release also carries:

- `qualification-<archive>.json` for every archive: which gfx targets it contains, which were tested on hardware, the exact ROCm and llama.cpp versions, and the result of every check.
- `checksums.txt`: the SHA-256 of every archive, so you can confirm a download with `sha256sum -c checksums.txt --ignore-missing`.

Details of every check are in [.github/qualify-rocm/README.md](.github/qualify-rocm/README.md).

---

## 📦 Dependencies

This project relies on the following external software and tools:

### Core Dependencies
- **[Llama.cpp](https://github.com/ggerganov/llama.cpp)** - Efficient, cross-platform inference engine for running GGUF models locally.
- **[ROCm SDK (TheRock)](https://github.com/ROCm/TheRock)** - AMD’s open-source platform for GPU-accelerated computing.
- **[HIP](https://github.com/ROCm/HIP)** - C++ API for writing portable GPU code within the ROCm ecosystem.

### Build Tools & Compilers
- **[Visual Studio 2022 Build Tools](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022)** - Microsoft C++ build tools
- **[CMake](https://cmake.org/)** - Cross-platform build system (version 3.31.0)
- **[Ninja](https://ninja-build.org/)** - Small build system with focus on speed
- **[Clang/Clang++](https://clang.llvm.org/)** - C/C++ compiler (bundled with ROCm)

---

## 🏗️ Code and Artifact Structure

> [!NOTE]  
> **Active Development**: This project is under active development. Code and artifact structure are subject to change as we continue to improve and expand functionality.

### Key Components

- **`docs/`** - Contains build documentation and setup guides
- **`utils/`** - Houses utility scripts for build automation and dependency management
- **GitHub Actions Workflows** - Located in `.github/workflows/` (automated build pipeline)
- **Build Artifacts** - Generated during CI/CD and published as releases

The build process is primarily handled through GitHub Actions, with the repository serving as the source for automated compilation and packaging of llama.cpp with ROCm™ support.

---

## 📋 Manual Build Instructions

For detailed manual build instructions, please see: **[docs/manual_instructions.md](docs/manual_instructions.md)**

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
