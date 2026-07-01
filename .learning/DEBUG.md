# Debugowanie kopf lokalnie (kind + venv + VSCode)

Zweryfikowane 2026-07-01. Operator działa LOKALNIE (w venv, pod debuggerem VSCode)
i łączy się z klastrem kind przez kubeconfig — NIE jako pod w klastrze.
Dlatego breakpointy w kodzie kopf po prostu działają.

## Setup jednorazowy

**Środowisko Pythona (uv):**
```bash
uv venv --python 3.13
uv pip install -e . --group lint   # grupa lint = wszystkie extras → pełne importy w IDE
```
W VSCode: `Ctrl+Shift+P` → Python: Select Interpreter → `./.venv/bin/python`.

**Klaster kind + CRD:**
```bash
kind create cluster --name kopf-dev
kubectl apply -f examples/crd.yaml
```

**`.vscode/launch.json`** (już w repo):
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "kopf: 01-minimal",
      "type": "debugpy",
      "request": "launch",
      "module": "kopf",
      "args": ["run", "examples/01-minimal/example.py", "--verbose"],
      "console": "integratedTerminal",
      "justMyCode": false
    }
  ]
}
```
- `module: kopf` + args = `python -m kopf run ...` (jak w `DEVELOPMENT.md`).
- `justMyCode: false` → wolno zatrzymać się w środku kodu kopf, nie tylko w `example.py`.

## Przebieg sesji (co dzień)

1. Sprawdź klaster: `kind get clusters` (jeśli brak → odtwórz z sekcji setup).
2. **WAŻNE:** obiekt ma już annotację `last-handled-configuration`, więc samo re-apply
   NIE da `Reason.CREATE`. Aby zobaczyć CREATE od zera — usuń obiekt najpierw:
   ```bash
   kubectl delete -f examples/obj.yaml
   ```
3. Ustaw breakpointy (F9):
   - `examples/01-minimal/example.py:8`      — `create_fn` (Twój kod)
   - `kopf/_core/reactor/processing.py:178`   — `_detect_causes`: old/new/diff
   - `kopf/_core/actions/invocation.py:134`   — `run_in_executor`: granica async→wątek
4. F5 (operator startuje i łączy się z kind), potem w drugim terminalu:
   ```bash
   kubectl apply -f examples/obj.yaml
   ```
5. Trafiasz kolejno w breakpointy. Używaj panelu **CALL STACK** i przełączania wątków
   (MainThread = pętla asyncio; ThreadPoolExecutor = wątek, w którym biegnie sync `create_fn`).

## Sprzątanie

```bash
kubectl delete -f examples/obj.yaml
kind delete cluster --name kopf-dev   # zwalnia CPU/RAM
```
