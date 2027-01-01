<p align="center">
  <a href="https://github.com/lianeskepple-design">
    <img src="assets/profile-banner.svg" width="100%" alt="Richard｜在采样点之间，构建可靠的声音。音频 DSP · 嵌入式 C · 原生 macOS 工具">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/音频%20DSP-113A56?style=flat-square" alt="音频 DSP">
  <img src="https://img.shields.io/badge/C99%20%2F%20C11-113A56?style=flat-square&logo=c&logoColor=9CE8FF" alt="ISO C99 / C11">
  <img src="https://img.shields.io/badge/FP32%20DSP-113A56?style=flat-square" alt="FP32 DSP">
  <img src="https://img.shields.io/badge/Swift%20%2F%20AppKit-113A56?style=flat-square&logo=swift&logoColor=9CE8FF" alt="Swift / AppKit">
  <img src="https://img.shields.io/badge/Python-113A56?style=flat-square&logo=python&logoColor=9CE8FF" alt="Python">
  <img src="https://img.shields.io/badge/macOS-113A56?style=flat-square&logo=apple&logoColor=9CE8FF" alt="macOS">
</p>

## 关于我

我专注于**音频算法**与**开发者工具**：从参考模型、数值验证，到可移植的 C 实现，也做本地优先的原生 macOS 应用。

比起堆叠功能，我更在意一件事：**它是否足够正确、清晰，并且能长期维护。**

## 关注方向

| 方向 | 我在做什么 |
| :--- | :--- |
| **音频 DSP** | 麦克风处理链、动态控制、均衡、降噪、编解码相关 DSP 与音频效果算法。 |
| **嵌入式 C** | 可移植的 ISO C99 / C11 实现：显式状态、无隐藏内存分配，从主机验证到跨平台移植。 |
| **音频工程** | 参考模型、数值对比、回归测试、Sanitizer 检查，以及面向真实性能的调优。 |
| **macOS 工具** | 原生 Swift / AppKit，本地优先的工作流与注重隐私的设计。 |

## 精选项目

<p align="center">
  <a href="https://github.com/lianeskepple-design/PinSnap">
    <img src="assets/pinsnap-showcase.svg" width="100%" alt="PinSnap 功能示意：原生 macOS 截图与悬浮贴图工具，支持全局快捷键、原位置贴图、离线 OCR 与手动滚动长截图">
  </a>
</p>

**PinSnap** 是一个原生 macOS 截图与悬浮贴图工具：截图后可原位置贴图，支持标注、撤销、Apple Vision 中英文离线 OCR，以及手动滚动长截图。Swift / AppKit、macOS 15.2+、本地处理、MIT 许可。

## 工程原则

| 原则 | 做法 |
| :--- | :--- |
| **01 · 正确性优先** | 先用小而确定的测试、边界用例与 Sanitizer 证明行为，再谈性能。 |
| **02 · 接口简洁** | 显式状态、清晰的所有权与最小依赖，让标准 C 模块容易集成和移植。 |
| **03 · 证据可复现** | 每个结论尽量对应一条命令、一次测量或一份可对比的参考结果。 |
| **04 · 安静工程** | 把复杂度留在实现里，把清晰留给使用者。 |

---

<p align="center">
  <sub>把声音变成代码，把工程做得可靠。</sub>
</p>

<p align="center">
  <a href="https://github.com/lianeskepple-design?tab=repositories"><strong>全部仓库</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/lianeskepple-design/PinSnap"><strong>PinSnap</strong></a>
</p>
