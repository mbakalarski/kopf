# Nauka kopf — dziennik postępu

Użytkownik: programista Python, kubestronaut, uczy się kopf do poziomu kontrybucji.
Metodyka: jedna rzecz naraz, głęboko, bez generowania kodu bez zgody (patrz `CLAUDE.md`).
Przepis na debugowanie: patrz `.learning/DEBUG.md`.

## Plan lekcji

- [ ] **Lekcja 2** — Operator oczami użytkownika (`examples/01-minimal`) ← *w toku*
- [ ] **Lekcja 1** — Orientacja w architekturze (`_cogs`/`_core`/`_kits`, `.importlinter`)
- [ ] **Lekcja 3** — Publiczne API (`kopf/__init__.py`)
- [ ] **Lekcja 4** — Rejestracja handlerów (`_core/intents`)
- [ ] **Lekcja 5** — Pętla reaktora (`_core/reactor`)
- [ ] **Lekcja 6** — Wywołanie handlera + wstrzykiwanie `kwargs` (`_core/actions`)
- [ ] **Lekcja 7** — Struktury danych: bodies, patches, diffs (`_cogs/structs`)
- [ ] **Lekcja 8** — Silniki: peering, probing, admission (`_core/engines`)
- [ ] **Lekcja 9** — Klienci K8s (`_cogs/clients`)
- [ ] **Lekcja 10** — Kontrybucja: testy, pre-commit, importlinter, PR

## Notatki

### Lekcja 2 — Operator oczami użytkownika
- `examples/01-minimal/example.py` = kompletny operator w 8 liniach.
- `kopf run` importuje moduł → dekorator `@kopf.on.create` REJESTRUJE handler (nie wywołuje).
- `kopf/on.py` = rodzina ~20 dekoratorów: create/update/delete/resume/field, event,
  startup/cleanup/login/probe, validate/mutate, daemon/timer, index, subhandler/register.
- KLUCZ: create/update/delete to "causes" liczone przez kopf (diff), nie surowe verby K8s.

**Diffbase (jak kopf wie, że to "create"):**
- Kopf zapisuje esencję obiektu w annotacji `kopf.zalando.org/last-handled-configuration`
  (`_cogs/configs/diffbase.py`). To NIE to samo co kubectl `last-applied-configuration`.
- Esencja = spec + metadata, BEZ status (żeby zapis handlera do statusu nie robił pętli).
- Przy zdarzeniu: fetch(old) vs build(new) → diff → cause. Brak annotacji ⇒ old=None ⇒ CREATE.

**Przepływ kontroli prześledzony w debuggerze (stos od dołu):**
```
cli.py:99 run → running.py:79 run (pętla asyncio)
  → queueing.py:338 worker            (bierze zdarzenie z KOLEJKI per-obiekt)
  → processing.py:115 process_resource_event
  → processing.py:241 process_resource_causes
  → processing.py:158 _detect_causes  (linie 178-182: old=fetch, new=build, diff)
  → ...changing_cause.reason = Reason.CREATE
  → process_changing_cause (440)
  → invocation.py:134 loop.run_in_executor(executor, real_fn)  ← granica async→wątek
  → create_fn w OSOBNYM WĄTKU (ThreadPoolExecutor)
```
- Kolejka+worker rozdziela "słuchanie API" od "przetwarzania" (wolny handler nie blokuje streamu).
- `invocation.py:113`: async handler → `await fn()` w pętli; sync `def` → `run_in_executor` (wątek).
- Zawieszona korutyna (`await asyncio.shield(future)`, inv.py:138) NIE jest na stosie wątku —
  dlatego w Call Stack `create_fn` nie miał nad sobą `process_changing_cause`.
- Do zbadania później (Lekcja 6): `sync_kwargs` vs `async_kwargs` (inv.py:114 vs 117) = skąd `spec`.

**Następny krok:** prześledzić całość od nowa w debuggerze (przepis w `.learning/DEBUG.md`),
potem domknąć Lekcję 2 i przejść do Lekcji 1 (architektura jako mapa lokalizująca to, co widzieliśmy).
