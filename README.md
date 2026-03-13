# Ollama ROCm/HIP für AMD MI50 (gfx906)

## Problem
Ollama 0.17.7 ships `libggml-hip.so` compiled only for:
- gfx908, gfx90a, gfx940, gfx941, gfx942

**gfx906 (MI50) is missing** → ROCm runner crashes at GPU discovery.
Ollama falls back to Vulkan.

## Solution
Rebuild `libggml-hip.so` from Ollama's vendored ggml/llama.cpp source
with `AMDGPU_TARGETS=gfx906` and replace the bundled library.

## System
- GPU: AMD Instinct MI50 32GB (`gfx906:sramecc+:xnack-`)
- ROCm: 6.2.4
- OS: Ubuntu 24.04
- Ollama: 0.17.7
- hipcc: AMD clang 18.0.0 (ROCm 6.2.4)

## Progress
See git log and branches for step-by-step documentation.
