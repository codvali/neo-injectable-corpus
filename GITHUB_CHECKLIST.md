# CHECKLIST PUBLICARE GITHUB — neo-injectable-corpus
# (pregatit 15 nov 2026 — repo-ul asteapta deciziile tale)

## CE EXISTA DEJA (local devin2 + server danemarca)
  [x] inject.py — v8, 10 runde audit, production-proven
  [x] tests/ — 26 teste, toate PASS
  [x] README.md — complet, cu prior-art disclosure
  [x] AUDIT_LENSILE.md — metodologia de audit (12 lentile)
  [x] CUM_FUNCTIONEAZA_INJECTIA.md — manualul mecanismului
  [x] DEPLOY_INJECTABIL_2026-11-15.md — dovada live
  [x] SESION_2026-11-15_INJECTABIL_LIVE.md — istoricul zilei
  [x] .gitignore

## CE LIPSESTE
  [ ] git init + primul commit
  [ ] LICENSE — propunere: MIT (standard pt contributii open)
  [ ] gh CLI / credentiale GitHub — nu exista nici local,
      nici pe server. Trebuie: 'gh auth login' SAU
      Personal Access Token (repo scope)
  [ ] numele repo-ului — propunere: neo-injectable-corpus
  [ ] public sau privat — decizia ta

## CURATENIE INAINTE DE PUBLICARE
  [ ] sterge __pycache__/ (e in .gitignore oricum)
  [ ] scoate AXEL_GENERAL_METHODS.md din repo —
      nu tine de corpus (ramane in axel-ui/docs)
  [ ] verifica deploy/ — nu trebuie nimic intern/cale absoluta
  [ ] ultima trecere: niciun secret, IP intern, cale
      /home/condvali hardcodata fara context in README

## COMENZILE (cand avem credentialele)
  git init -b main
  git add -A && git commit -m 'Injectable training corpus...'
  gh repo create neo-injectable-corpus --public --source=. --push
  # sau: git remote add origin <url> && git push -u origin main

## DECIZII DE LUAT (astept raspunsul tau)
  1. nume repo: neo-injectable-corpus ?
  2. public sau privat ?
  3. licenta: MIT ?
  4. autentificare: gh auth login sau token ?
