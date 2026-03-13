# Diagnose: Ollama ROCm auf MI50 (gfx906)

## Datum: 2026-03-13

## Ist-Zustand
- Ollama 0.17.7 installiert unter `/usr/local/bin/ollama`
- Libs unter `/usr/local/lib/ollama/`
- ROCm-Libs (gebündelt) unter `/usr/local/lib/ollama/rocm/`
- Modelle unter `/usr/share/ollama/.ollama/models/` (20+ Modelle, NICHT anfassen!)
- Ollama läuft aktuell stabil über Vulkan-Backend

## Root Cause Analyse

### GPU wird von System-ROCm erkannt
```
rocminfo → gfx906 (MI50 32GB)
rocm-smi → 225W TDP, 32GB VRAM
```

### Gebündelte libggml-hip.so enthält kein gfx906
```bash
$ strings /usr/local/lib/ollama/rocm/libggml-hip.so | grep gfx9
amdgcn-amd-amdhsa--gfx908:xnack-
amdgcn-amd-amdhsa--gfx90a:xnack+
amdgcn-amd-amdhsa--gfx90a:xnack-
amdgcn-amd-amdhsa--gfx940
amdgcn-amd-amdhsa--gfx941
amdgcn-amd-amdhsa--gfx942
```

**gfx906 fehlt komplett** → Runner crasht bei erzwungenem `OLLAMA_LLM_LIBRARY=rocm`

### Gebündeltes ROCm ist 6.x (60303)
Die gebündelten Libs (libamdhip64.so.6.3.60303 etc.) stammen aus ROCm 6.x.
Das System-ROCm ist 6.2.4 → kompatibel.

## Lösungsentscheidung

### Option A: Full Ollama Build (Go + CMake)
- Braucht Go-Compiler
- Baut alles neu
- Overkill wenn nur libggml-hip.so das Problem ist

### Option B: Nur libggml-hip.so rebuild ← GEWÄHLT
- Nutzt die ggml-Quellen aus dem Ollama-Repo (Submodul)
- Baut nur die HIP-Bibliothek mit gfx906-Target
- Ersetzt nur die eine .so-Datei
- Minimaler Eingriff, maximale Kompatibilität
- Die restlichen gebündelten ROCm-Libs können bleiben ODER System-ROCm nutzen

### Option C: System-ROCm-Libs statt gebündelte nutzen
- Möglich als Ergänzung zu Option B
- Könnte Kompatibilitätsprobleme vermeiden
- System-ROCm 6.2.4 ≈ gebündeltes 6.x

## Nächste Schritte
1. Ollama-Source klonen (Tag v0.17.7)
2. ggml/HIP-Build-System analysieren
3. libggml-hip.so mit gfx906-Target bauen
4. Backup der alten Dateien
5. Neue .so installieren
6. systemd-Service für ROCm konfigurieren
7. Testen
