# Build & Install: libggml-hip.so mit gfx906

## Datum: 2026-03-13

## Build

### Quelle
- Ollama v0.17.7 Source (Tag `v0.17.7`)
- ggml-hip wird aus `ml/backend/ggml/ggml/src/ggml-hip/` gebaut

### CMake-Konfiguration
```bash
cmake -Bbuild-gfx906 -S. \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_HIP_PLATFORM=amd \
  -DCMAKE_HIP_FLAGS="-parallel-jobs=4" \
  -DAMDGPU_TARGETS="gfx906" \
  -DBUILD_SHARED_LIBS=ON \
  -DGGML_SHARED=ON \
  -DGGML_BACKEND_DL=ON \
  -DGGML_BACKEND_SHARED=ON \
  -DGGML_SCHED_MAX_COPIES=4 \
  -DGGML_LLAMAFILE=ON \
  -DGGML_CPU_ALL_VARIANTS=ON \
  -DOLLAMA_RUNNER_DIR=rocm \
  -DCMAKE_PREFIX_PATH="/opt/rocm"
```

### Build-Kommando
```bash
cmake --build build-gfx906 --target ggml-hip -j$(nproc)
```

### Ergebnis
- **Alt**: 623 MB, enthält gfx908/gfx90a/gfx940-942 (KEIN gfx906)
- **Neu**: 47 MB, enthält gfx906
- Linkt gegen System-ROCm 6.2.4 (`/opt/rocm-6.2.4/lib/`)

### Verifikation
```
$ strings libggml-hip.so | grep gfx9
amdgcn-amd-amdhsa--gfx906
hipv4-amdgcn-amd-amdhsa--gfx906
```

## Install

### Backup (erstellt BEVOR etwas geändert wird)
```
/usr/local/bin/ollama.bak.vulkan           # Ollama binary
/usr/local/lib/ollama/rocm/libggml-hip.so.bak.vulkan  # Original HIP lib
/etc/systemd/system/ollama.service.bak.vulkan          # Original systemd
```

### Rollback-Befehle
```bash
sudo cp /usr/local/lib/ollama/rocm/libggml-hip.so.bak.vulkan /usr/local/lib/ollama/rocm/libggml-hip.so
sudo cp /etc/systemd/system/ollama.service.bak.vulkan /etc/systemd/system/ollama.service
sudo rm /etc/systemd/system/ollama.service.d/override.conf  # oder alten override wiederherstellen
sudo systemctl daemon-reload && sudo systemctl restart ollama
```

### Strategie: System-ROCm statt gebündelte Libs
Da die neue libggml-hip.so gegen System-ROCm 6.2.4 linkt (nicht gegen die
gebündelten Libs in `/usr/local/lib/ollama/rocm/`), wird der systemd-Service
so konfiguriert, dass `LD_LIBRARY_PATH` auf `/opt/rocm/lib` zeigt.
Die gebündelten ROCm-Libs werden nicht gelöscht (Rollback-Sicherheit).
