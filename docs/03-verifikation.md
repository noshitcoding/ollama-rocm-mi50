# Verifikation: ROCm/HIP auf MI50 (gfx906)

## Datum: 2026-03-13

## Ergebnis: ERFOLG ✓

### GPU Discovery (kein Crash)
```
library=ROCm compute=gfx906 name=ROCm0 description="AMD Radeon Graphics"
total="32.0 GiB" available="32.0 GiB"
```

### qwen3.5:35b — ROCm Inference
```
Device 0: AMD Radeon Graphics, gfx906:sramecc+:xnack- (0x906)
offloaded 41/41 layers to GPU
model weights: device=ROCm0 size="21.9 GiB"
kv cache:      device=ROCm0 size="4.0 GiB"
compute graph: device=ROCm0 size="1.8 GiB"

prompt eval rate:  144.50 tokens/s
eval rate:          42.68 tokens/s
```

### rocm-smi während Inference
```
Device 0  |  60.0°C  |  52.0W / 200.0W  |  1725Mhz  |  1000Mhz  |  VRAM 87%  |  GPU 92%
```

### Checkliste
- [x] `OLLAMA_LLM_LIBRARY=rocm` aktiv
- [x] Logs zeigen ROCm/HIP als Backend (device=ROCm0)
- [x] Kein Crash bei GPU discovery
- [x] Kein CPU-only-Fallback
- [x] qwen3.5:35b antwortet erfolgreich
- [x] GPU-Load nachweisbar (92% GPU, VRAM 87%)
- [x] Alle 22 bestehenden Modelle vorhanden
- [x] Power Cap auf 200W gesetzt

### qwen3:4b — Mini-Test (ebenfalls ROCm)
```
Device 0: AMD Radeon Graphics, gfx906:sramecc+:xnack- (0x906)
offloaded 37/37 layers to GPU
device=ROCm0 size="2.3 GiB"

prompt eval rate:  242.07 tokens/s
eval rate:          87.76 tokens/s
```
