<p align="center">
  <img src="assets/profile-banner.svg" width="100%" alt="Richard — 音频 DSP · 嵌入式 C · 原生 macOS 工具">
</p>

<h1 align="center">你好，我是 Richard</h1>

<p align="center">
  <strong>音频 DSP · 嵌入式 C · 原生 macOS 工具</strong><br>
  专注于做实用、可靠、可验证的音频算法与开发者工具。
</p>

<p align="center">
  <img src="https://img.shields.io/badge/音频%20DSP-C99%20%2F%20C11-0a1b2e?style=flat-square" alt="音频 DSP C99/C11">
  <img src="https://img.shields.io/badge/嵌入式-FP32%20DSP-113658?style=flat-square" alt="嵌入式 FP32 DSP">
  <img src="https://img.shields.io/badge/macOS-Swift%20%2F%20AppKit-0c2944?style=flat-square" alt="macOS Swift AppKit">
  <img src="https://img.shields.io/badge/Python-自动化与验证-3aa7ea?style=flat-square" alt="Python 自动化与验证">
</p>

---

## 工作方向

| 方向 | 具体内容 |
| :--- | :--- |
| **音频 DSP** | 麦克风处理链、动态控制、均衡、降噪、编解码相关 DSP 与音频效果算法 |
| **嵌入式 C** | 可移植的 ISO C99 / C11 实现，显式状态管理，无隐藏内存分配，主机侧验证与跨平台移植 |
| **音频工程** | 参考模型、数值对比、回归测试、Sanitizer 检查与面向性能的调优 |
| **macOS 工具** | 原生 Swift / AppKit 工具，本地优先的工作流与注重隐私的设计 |

## 精选项目

### [PinSnap](https://github.com/lianeskepple-design/PinSnap)

原生 macOS 截图与贴图工具，支持标注、离线 OCR 与手动滚动长截图。Swift / AppKit，macOS 15.2 及以上，本地处理，MIT 许可。

- 全局快捷键完成截图、原位置贴图与标注
- 基于 Apple Vision 的中英文 OCR
- 手动滚动截图与图像拼接
- 截图仅在本地处理，不上传

## 工程习惯

- **正确性优先**：先写小而确定的测试、边界用例并跑 Sanitizer，再谈调优。
- **接口简洁**：标准 C 模块使用显式状态与清晰的所有权。
- **证据可复现**：每个结论尽量对应一条命令、一次测量或一份参考结果。
- **安静工程**：优先清晰的代码与有用的文档，减少噪音。

<p align="center">
  <a href="https://github.com/lianeskepple-design?tab=repositories"><strong>全部仓库</strong></a> ·
  <a href="https://github.com/lianeskepple-design/PinSnap"><strong>PinSnap</strong></a>
</p>
