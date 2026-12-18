# LENTILELE DE AUDIT — metodologie pentru NEO/AXEL

Cum auditez un script critic care rulează în bucla de antrenare.
Regula de aur: **fiecare lentilă privește ACELAȘI cod prin altă întrebare.**
Nu cauți "buguri" în general — pui 12-15 întrebări diferite și răspunzi
la fiecare pe rând, linie cu linie.

Scris pentru: Vali + AXEL — aplicabil pe orice cod care atinge producția.

---

## PRINCIPII DE FOND (întâi învață ASTA)

1. **Testele verifică ce ȘTII; bugurile stau în ce NU ȘTII.**
   Un test care trece dovedește doar scenariul imaginated. Lentila îți
   lărgește imaginația — fiecare test nou trebuie să nască dintr-un
   "dar ce se întâmplă DACĂ...?"

2. **Fiecare fix creează suprafață nouă de buguri.**
   Capul de citire din runda 6 a INTRODUS el însuși bugul "consumat"
   (cheie marcată deși fișier trunchiat). După fiecare reparație:
   re-auditezi codul NOU, nu doar cel vechi.

3. **Yield-ul care scade = convergență, nu incompetență.**
   Rundele noastre: 1 → 4-5 → 1-2 → 1 → 3 → 1 → 2. Când dai 2 runde
   consecutive cu 0 buguri reale → e suficient de solid pentru producție.

4. **Documentezi victoriile ȘI eșecurile.** Un bug documentat nu se
   repetă. Ascunzi bugul → îl re-descoperi peste 3 luni în producție.

5. **Defensiv = nicio cale de crash/blocaj/corupere pentru un modul
   auxiliar.** Data-plane nu are dreptul să omoare compute-plane.

---

## CELE 12 LENTILE — cu bugurile reale găsite de fiecare

### 1. MECANISMĂ (logica de bază)
Întrebare: *face codul ce crede că face?*
- Citești fluxul principal linie cu linie, fără presupuneri
- Verifici ordinea operațiilor (încarc înainte sau după scan?)
- BUG găsit: exclude.txt se reîncărca DUPĂ scan → primul ciclu nu
  bloca nimic (fix: reload ÎNAINTE)

### 2. CORECTITUDINE DATELOR (integritate)
Întrebare: *pot rândurile să se piardă, să se dubleze, să se corupă?*
- Offset-uri: ce se întâmplă la rescriere mică? mare? aceeași mărime?
- Linie parțială la EOF — o marchezi consumată? (o PIERZI)
- BUGURI: offset mort la rescriere, linie parțială pierdută definitiv,
  duble ingest după replace

### 3. CONTRACTE (ce promite API-ul / protocolul)
Întrebare: *respectă implementarea contractul pe care îl public?*
- Contractul nostru: "publici atomic cu .tmp→mv" — dar mv produce
  FIȘIER NOU la aceeași cale → trackerul îl vedea ca append →
  PIERDEA HEAD-UL. Cel mai perfid bug din serie.
- FIX: fingerprint pe primele 256 bytes

### 4. CRASH-SAFETY (orice excepție posibilă)
Întrebare: *ce excepții SCAPĂ fiecărui except block?*
- except OSError nu prinde UnicodeDecodeError, TypeError,
  AttributeError, ValueError, ZeroDivisionError
- BUGURI: UTF-8 invalid, JSON non-dict, text non-string, EVERY=0 —
  fiecare omora trainerul. FIX: isinstance + errors=replace +
  plasă finală except Exception

### 5. ENCODING (bytes vs caractere)
Întrebare: *unde se confundă bytes cu caractere?*
- CEL MAI IMPORTANT pentru română: offset-urile erau CARACTERE în
  text mode, seek() cere BYTES → diacriticele (multi-byte) stricau
  fiecare poziție. FIX: open("rb") + decode pe chunk
- BOM UTF-8 → prima linie murea în json.loads → rândul 1 pierdut
- REGULA: orice fișier citit/parțial consumat → BINAR, nu text

### 6. HANG-SAFETY (blocaje, nu crashuri)
Întrebare: *ce poate BLOCA fără să crape?*
- open() pe un FIFO numit *.jsonl → blochează LA INFINIT
- exclude.txt FIFO → același bug pe ALTĂ cale (fixul pe o cale nu
  acoperă automat celelalte!)
- FIX: S_ISREG înainte de orice open()

### 7. MEMORIE / RESURSE
Întrebare: *ce crește nelimitat? ce încarcă prea mult o dată?*
- f.read() fără cap → fișier de 5GB = spike RAM lângă trainer
- seen/exclude cresc la infinit — acceptat dacă e documentat
- Handle-uri deschise la excepții → "with" garantat
- FIX: cap 64MB/scan + sentinel "neconsumat" (și cap-ul a născut
  bugul consumat-key — vezi principiul 2!)

### 8. ADVERSARIAL (input rău intenționat sau absurd)
Întrebare: *ce se întâmplă cu cel mai prost input imaginabil?*
- boost=inf → OverflowError (ArithmeticError, NU ValueError!)
  scapă catch-ului → fisier re-eșua la infinit = LIVELOCK
- boost=nan → ValueError; boost={} → TypeError
- REGULA: catch pe conversii = Exception, nu tipuri ghicite

### 9. CONTRACT CU TRAINERUL (integrarea reală)
Întrebare: *codul se lipește EXACT pe structurile trainerului?*
- Verifici formula row_lens din trainer, nu din cap
- bucket key = len//64 — identic, nu aproximativ
- BUG: cumulativii _bk/_bs/_cum/_tot nu erau refăcuți → rândurile
  noi existau dar erau NEVER reached de sampler (invizibile!)

### 10. UNICODE FRAMING (caractere exotice)
Întrebare: *ce caractere speciale rupe framingul?*
- splitlines() taie la \u2028/\u2029/\x85/\v/\f/\r — TOATE valide
  neescapate într-un string JSON → rând spart → pierdut
- FIX: split pe bytes doar la b"\n" (0x0A nu e byte de continuare
  UTF-8 — garanție matematică)

### 11. I/O PERIFERIC (stdout, stderr, loguri)
Întrebare: *ce se întâmplă când perifericele mor?*
- print() cu stdout închis (journald restart) → BrokenPipeError →
  putea omori trainerul. FIX: try/except pe print

### 12. RESTART / CICLU DE VIAȚĂ (proprietăți emergente)
Întrebare: *ce se întâmplă la restart/reload/rezumare?*
- Starea in-memory = la restart, inject/ se re-scanează → corpusul
  injectat se RESTAUREAZĂ singur → proprietate BUNĂ de documentat
- Dacă ai fi persistat seen → după restart blocai re-ingestia
  (rândurile nu erau în rows!) → persistența ar fi fost BUG

---

## CHECKLIST-UL DE AUDIT (versiunea executabilă)

Pe orice funcție care atinge producția, întrebi în ordine:

```
1.  [mecanismă]  Ordinea operațiilor e corectă? Citez înainte de proces?
2.  [integritate] Pot pierde/dubla/corupe un item? Parțial? Complet?
3.  [contract]   API-ul extern face ce promite? Căile atomice sunt atomice?
4.  [crash]      Ce excepții scapă fiecărui except? (listează-le pe toate)
5.  [encoding]   Unde se confundă bytes cu char? BOM? Encodinguri vechi?
6.  [hang]       open()/read()/write() poate bloca? FIFO? Rețea? Lock?
7.  [memorie]    Ce crește nelimitat? Ce se încarcă o dată în RAM?
8.  [adversarial]Input absurd: 0, -1, inf, nan, {}, "", gigant, unicode rău
9.  [integrare]  Formulele/cheiile = IDENTICE cu codul gazdă (citezi, nu ghici)
10. [framing]    Ce caractere speciale rupe delimitarea? \r? LS? NEL?
11. [i/o]        print/log poate omori? Stdout/stderr closed?
12. [restart]    La restart/reload ce se pierde/ce se dublează/ce se reia?
```

Și după fiecare rundă de fixuri: **re-auditezi codul NOU** — fixul e
și el cod nou cu propriile buguri.

---

## SEMNELE CĂ AI TERMINAT

- 2 runde consecutive cu yield 0 (doar edge-uri acceptate, documentate)
- Fiecare limită cunoscută e SCRISĂ în README — nu în capul tău
- Suitele de test acoperă: mecanism + edge cases + crash + adversarial
- Codul e defensiv: "indiferent ce cade în director, trainerul trăiește"

Nostru: 10 runde, 19 buguri, 26 teste — yield a ajuns la 1-2 edge-uri/
rundă → convergit. inject.py v8.
