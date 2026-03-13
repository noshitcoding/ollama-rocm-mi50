# Rollback-Anleitung

## Schnelles Rollback auf Vulkan-Betrieb

```bash
# 1. Ollama stoppen
sudo systemctl stop ollama

# 2. Original libggml-hip.so wiederherstellen
sudo cp /usr/local/lib/ollama/rocm/libggml-hip.so.bak.vulkan \
       /usr/local/lib/ollama/rocm/libggml-hip.so

# 3. Original rocblas wiederherstellen
sudo rm /usr/local/lib/ollama/rocm/rocblas
sudo mv /usr/local/lib/ollama/rocm/rocblas.bak.bundled \
       /usr/local/lib/ollama/rocm/rocblas

# 4. systemd-Override auf Vulkan zurücksetzen
sudo bash -c 'cat > /etc/systemd/system/ollama.service.d/override.conf << EOF
[Service]
Environment=OLLAMA_HOST=0.0.0.0:11434
Environment=OLLAMA_VULKAN=1
Environment=GGML_VK_VISIBLE_DEVICES=1
Environment=OLLAMA_CONTEXT_LENGTH=128000
Environment=OLLAMA_MAX_LOADED_MODELS=1
Environment=OLLAMA_KEEP_ALIVE=60s
Environment=LD_LIBRARY_PATH=/opt/rocm/lib:/opt/rocm/lib64
EOF'

# 5. Neu starten
sudo systemctl daemon-reload
sudo systemctl start ollama
```

## Backup-Dateien
- `/usr/local/bin/ollama.bak.vulkan` — Original Binary (unverändert)
- `/usr/local/lib/ollama/rocm/libggml-hip.so.bak.vulkan` — Original HIP-Lib (ohne gfx906)
- `/usr/local/lib/ollama/rocm/rocblas.bak.bundled/` — Original gebündelte rocblas-Kernels
- `/etc/systemd/system/ollama.service.bak.vulkan` — Original systemd-Service

## Modelle
Modelle unter `/usr/share/ollama/.ollama/models/` wurden NICHT verändert.
