# Ollama ROCm/HIP für AMD MI50 (gfx906)

## Status: FUNKTIONIERT ✓

Ollama 0.17.7 auf AMD Instinct MI50 32GB mit echtem ROCm/HIP statt Vulkan.

## Root Cause
Ollama 0.17.7 ships `libggml-hip.so` compiled only for gfx908/gfx90a/gfx940-942.
**gfx906 (MI50) fehlt** → ROCm runner crasht bei GPU discovery.

Zusätzlich: gebündelte rocblas-Kernels enthalten kein gfx906.

## Lösung (2 Fixes)

### Fix 1: libggml-hip.so neu bauen mit gfx906
```bash
git clone --depth 1 --branch v0.17.7 https://github.com/ollama/ollama.git
cd ollama
cmake -Bbuild-gfx906 -S. \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_HIP_PLATFORM=amd \
  -DAMDGPU_TARGETS="gfx906" \
  -DBUILD_SHARED_LIBS=ON -DGGML_SHARED=ON \
  -DGGML_BACKEND_DL=ON -DGGML_BACKEND_SHARED=ON \
  -DGGML_CPU_ALL_VARIANTS=ON \
  -DOLLAMA_RUNNER_DIR=rocm \
  -DCMAKE_PREFIX_PATH="/opt/rocm"
cmake --build build-gfx906 --target ggml-hip -j$(nproc)
sudo cp build-gfx906/lib/ollama/libggml-hip.so /usr/local/lib/ollama/rocm/
```

### Fix 2: System-rocblas statt gebündeltem nutzen
```bash
sudo mv /usr/local/lib/ollama/rocm/rocblas /usr/local/lib/ollama/rocm/rocblas.bak
sudo ln -s /opt/rocm/lib/rocblas /usr/local/lib/ollama/rocm/rocblas
```

### systemd-Override
```ini
[Service]
Environment=OLLAMA_HOST=0.0.0.0:11434
Environment=OLLAMA_LLM_LIBRARY=rocm
Environment=OLLAMA_CONTEXT_LENGTH=128000
Environment=OLLAMA_MAX_LOADED_MODELS=1
Environment=OLLAMA_KEEP_ALIVE=60s
Environment=LD_LIBRARY_PATH=/opt/rocm/lib:/opt/rocm/lib64:/usr/local/lib/ollama/rocm
Environment=OLLAMA_FLASH_ATTENTION=1
Environment=GPU_MAX_HW_QUEUES=2
```

## Ergebnis

| Metrik | Wert |
|--------|------|
| Backend | ROCm (device=ROCm0) |
| GPU Arch | gfx906:sramecc+:xnack- |
| VRAM | 32 GB (87% genutzt bei qwen3.5:35b) |
| GPU Load | 92% während Inference |
| Power Cap | 200W |
| qwen3.5:35b prompt eval | 144.5 tok/s |
| qwen3.5:35b generation | 42.7 tok/s |
| Layers offloaded | 41/41 |

## System
- GPU: AMD Instinct MI50 32GB
- ROCm: 6.2.4
- OS: Ubuntu 24.04
- Ollama: 0.17.7
- hipcc: AMD clang 18.0.0

## Dokumentation
- [docs/01-diagnose.md](docs/01-diagnose.md) — Root Cause Analyse
- [docs/02-build-install.md](docs/02-build-install.md) — Build & Install Schritte
- [docs/03-verifikation.md](docs/03-verifikation.md) — Test-Ergebnisse
- [docs/04-rollback.md](docs/04-rollback.md) — Rollback-Anleitung
