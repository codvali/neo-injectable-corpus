# CUM FUNCTIONEAZA CORPUSUL INJECTABIL — ghid complet
# (scris 15 nov 2026, dupa deploy-ul live la pasul 111000)

## 1. IDEEA IN 3 FRAZE
Trainerul antreneaza din lista  in RAM. inject.py e un
modul care, la fiecare 100 pasi, scaneaza directorul
/data3/datasets/inject/ si ADAUGA randurile noi in aceeasi lista rows
lista — fara restart, fara oprire, fara sa piarda nimic.

## 2. FLUXUL COMPLET AL UNUI RAND INJECTAT

  TU scrii fisier    →   atomics: x.jsonl.tmp apoi mv → x.jsonl
  (NU scrie direct .jsonl! altfel trainerul poate citi
   un fisier pe jumatate scris)

  La fiecare multiplu de 100 pasi (V2_INJECT_EVERY):
    trainerul cheama maybe_inject(step, rows, row_lens, buckets)

    pentru fiecare *.jsonl din director:
      a) deschide BINARY (rb) — offsets in BYTES nu caractere
         (asa diacriticele a-i-s-t-a nu se corup: UTF-8 multi-byte)
      b) verifica fingerprint: primii 256 BYTES ai fisierului
         - identici cu ultima scanare = fisier APPEND →
           continua de la offsetul salvat (citeste doar ce e nou)
         - diferit = fisier INLOCUIT → reset la 0, re-citeste tot
      c) citeste max 64MB pe scanare (cap anti-RAM-spike)
      d) taie chunk-ul DOAR la ultimul b'\n' —
         linia partiala de la final ramane pentru scanarea
         urmatoare (rand scris pe jumatate = ignorat, nu pierdut)
      e) split pe bytes la b'\n' (NU splitlines! — \u2028/\x85
         ar rupe randuri valide)
      f) decode UTF-8 (errors=replace = plasa de siguranta)
      g) pentru fiecare linie: json.loads → validari:
         - e dict? are 'text' string? → altfel SKIP
         - hash-ul e in 'seen'? → SKIP (dedup, vezi §3)
         - hash-ul e in exclude.txt? → SKIP
         - boost: int valid 1..3, altfel fallback 1
      h) rand valid → rows.append(dict) + row_lens.append(
         min((len(text)+len(out))//3 + 2, ctx)) +
         buckets[len//64].append(index) x boost

    dupa scanare: rebuild_buckets() → _bk,_bs,_bsz,_cum,_tot
    (fara asta, bucketurile noi nu erau NICIODATA esantionate —
     bugul #2 gasit in audit)

    print('[v2] inject: +N randuri (total=M)') — protejat cu
    try/except (stdout mort nu poate omori trainerul)

## 3. ANTI-DUBLURI — 3 NIVELURI INDEPENDENTE

  NIVEL 1 — dedup global prin hash:
    _h(text, out) = md5( str(text) + str(out) ).hexdigest()
    fiecare rand nou e verificat contra _state['seen'] —
    acelasi (text,out) nu intra DE DOUA ORI, indiferent
    de cate ori e re-citit. Seen-ul e populat la pornire
    si cu hash-urile TUTUROR randurilor din corpusul de
    baza (2111231) + fiecare inject.

  NIVEL 2 — offsets per fisier:
    _state['files'][nume] = (offset_byte, fingerprint)
    un fisier append-only e citit DOAR de la pozitia noua —
    nimic re-citit = nimic de deduplicat.

  NIVEL 3 — fingerprint anti-inlocuire:
    daca fisierul e RESCRIS de la zero (mv atomic cu continut
    nou), primii 256 bytes difera → offset reset la 0 →
    re-citire completa → nivelul 1 (dedup) prinde ce s-a
    repetat. Nivelul 2 e pentru eficienta, nivelul 1 e
    garantia finala.

  + exclude.txt: hash-uri _h(text,out) de sarit LIVE —
    se re-incarca la fiecare scanare (cheie = size+mtime,
    nu doar mtime — append-uri in acelasi tick prinse).

## 4. STARILE DEFENSIVE (de ce nu poate crapa)
  - FIFO/device numit *.jsonl → S_ISREG → skip (anti-hang)
  - exclude.txt FIFO → acelasi gard
  - open/read/json/TypeError/... → try/except per fisier
  - V2_INJECT_EVERY invalid/0 → fallback 100, min 1
  - boost inf/NaN/string → fallback 1 (OverflowError prins)
  - BOM UTF-8 → strip la inceput de chunk
  - print() stdout inchis → try/except
  - memorie 'seen' creste nelimitat — documentat, acceptat
    (~100B/rand; la 2M randuri ≈ 200MB, ok)

## 5. CONTRACTE — ce TREBUIE sa respecte publisherul
  1) scriere atomica: .tmp → mv la .jsonl (rename = atomic
     in POSIX — trainerul vede ori vechiul ori noul fisier)
  2) UTF-8 obligatoriu — cp1252/UTF-16 iese cu diacritice
     garbaj (nu crapa, dar strica datele)
  3) o linie = un JSON complet: {"text": "...NEO:",
     "out": "...", "boost": 1-3 (optional)}
  4) 'text' = prompt complet inclusiv 'NEO:', 'out' = raspuns
  5) fara \n raw in text (JSON il escapeaza corect)
  6) la restart al trainerului: directorul se re-scaneaza →
     corpusul injectat se RESTAUREAZA singur (feature)

## 6. DOVADA LIVE (15 nov 2026)
  resume ok step=111000 → inject: +1 randuri →
  step 111100 loss=2.1238 → step 111200 loss=2.6982
  Antrenarea a continuat netedata. Zero pasi pierduti.

## 7. CE NU FACE (limitele oneste)
  - NU sterge randuri deja antrenate (exclude.txt previne
    doar FUTURELE esantionari — istoria e istorie)
  - NU e thread-safe (inutil — trainerul e single-thread
    la nivelul loop-ului)
  - seen = doar in RAM + reconstruit la restart
  - bucketurile = cheie len//64 → randurile foarte lungi
    cad in acelasi bucket, e ok
  - randurile >64MB linie continua raman blocate —
    documentat, cale de upgrade: resume de cap
