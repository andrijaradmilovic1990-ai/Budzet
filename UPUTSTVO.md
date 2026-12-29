# Budžet — uputstvo

**Šta je:** kućni budžet po mesecima: plate, planirane stavke, troškovi, računi sa štikliranjem, rate, štednja. Račun sa iznosom 0 se taj mesec ne plaća. Google prijava, baza Firebase `budzet-f3992`.

**Adresa:** https://andrijaradmilovic1990-ai.github.io/Budzet/

**Fajlovi:**
- `index.html` — cela aplikacija; `manifest.json`, `sw.js` — instalacija na telefonu.
- `helena-budzet-worker/` — konektor kojim asistent čita i piše bazu (`read_budzet`, `write_budzet`, `delete_budzet`); živi na Cloudflare-u kao `helena-budzet`.
- `docs/` — uputstvo za prijavu i pravila baze (`firebase-pravila.json`).
- `skola/` — samo preusmerenje: Škola je u repou **Aplikacije**. Brzi unos je ugašen 29.12.2026.

**Baza (`budzet/`):**

| putanja | šta |
|---|---|
| `budzet/<godina>/<mesec>/…` | jedan mesec; **mesec = broj meseca − 1** (januar = 0); budžetski mesec ide od 6. do 5.: `salaries`, `budget_items`, `transactions/<ts>`, `racuni`, `racuni_iznosi`, `notes`, `preneto` |
| `budzet/tv_rata` | koliko je rata plaćeno; raste samo kad se račun „Rata …" štiklira kao plaćen |
| `budzet/ukupna_stednja` | ukupna štednja i istorija |
| `budzet/razlozi` | razlozi koje su sami dodali (ime → koverta) |

Ista baza nosi i aplikacije iz repoa Aplikacije (`skola/`, `skola_gost/`).

**Popravka / dogradnja:** izmena u `index.html` → proba lokalno (`python3 -m http.server`, `http://localhost:8000/`) → push na `main` → za par minuta na telefonu. Računi su niz `B` u `index.html` (treći član = broj rata), razlozi niz `R`; **iznosi nisu u kodu** — žive samo u bazi (`budzet/<godina>/<mesec>/racuni_iznosi`) i u nov mesec prelaze dugmetom za kopiranje rasporeda. Pazi: pravi podaci su u bazi; probni upis posle obrisati.
