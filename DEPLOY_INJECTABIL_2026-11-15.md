# DEPLOY CORPUS INJECTABIL — 15 nov 2026 · VICTORIE COMPLETA

## Momentul
Deploy executat la pasul 111000 din 400000 (27.75%), dupa ce
ckpt_111000.pt (11.5GB) a fost verificat complet cu torch.load.

## Secventa executata
1. deploy_inject.py — patch pe train_neo_chat_v2.py
   backup automat: .bak-preinject-20261115-113807
2. systemctl --user restart neo-train.service → PID 639220
3. resume ok step=111000 — ZERO pasi pierduti
4. rand test publicat in /data3/datasets/inject/ (atomic .tmp→.jsonl)
5. CONFIRMAT LIVE: [v2] inject: +1 randuri (total=2111232)

## Dovada functionala
- scanarea la fiecare 100 pasi a gasit fisierul instant
- rindul a intrat in rows + row_lens + buckets (rebuild ok)
- loss/continuitate normala: 2.12 @111100, 1321 tok/s
- boost=2 → bucket duplicat pentru sampling mai des

## De aici inainte
Orice .jsonl cu {"text","out","boost"?} in /data3/datasets/inject/
intra in antrenare la urmatoarea scanare (max 100 pasi intarziere).
exclude.txt = hash-uri de randuri de sarit live.
La orice restart, inject/ se re-scaneaza → auto-restore.

## Context
- corectorul NEO (qwen3:8b, GPU0) produce ~131k randuri/zi
- cu injectia, curele curg continuu in antrenare, nu la final
- 400k → 1M pasi e fezabil acum: datele proaspete intra mereu
