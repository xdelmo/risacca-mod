# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Mod per The Binding of Isaac: Repentance dedicata allo YouTuber Risacca, provata su Repentance+. È un regalo da pubblicare sullo Steam Workshop. Comunica con l'utente in italiano. Il codice si scrive su macOS o sul PC Windows, dove la repo è anche la cartella della mod (`...\The Binding of Isaac Rebirth\mods\risacca-mod\`). Le prove in gioco le fa l'utente, e quelle ancora da fare sono in `docs/da-fare-su-windows.md`.

Il design è in `docs/superpowers/specs/2026-11-01-risacca-mod-design.md`, il piano in `docs/superpowers/plans/2026-11-01-risacca-mod.md`. I tormentoni vengono dalle trascrizioni dei video in `docs/trascrizioni/` (i `.txt` sono git-ignored, solo in locale): il riepilogo con conteggi e stato è in `docs/trascrizioni/tormentoni.md`, generato da `tormentoni.txt`.

## Comandi

Lancia tutto dalla root della repo: i path in `dofile`/`include` sono relativi.

```bash
luac -p main.lua logic.lua tests/*.lua # controllo sintassi
lua tests/test_logic.lua              # unit test della logica pura → "OK"
lua tests/smoke.lua                   # main.lua con un'API Isaac finta → "SMOKE OK"
python3 tools/rename.py --selftest    # rinomine degli oggetti vanilla
python3 tools/sprites.py --selftest   # sprite (serve Pillow)
python3 tools/build.py --selftest     # controllo del contenuto dello zip
python3 tools/build.py                # → dist/risacca-mod.zip (da estrarre in ...\mods\)
python3 tools/sprites.py              # rigenera i PNG in resources/
python3 tools/leggibilita.py          # → dist/leggibilita.png e report dei sosia; esce con 1 se una coppia è da rivedere
python3 tools/leggibilita.py --selftest
python3 tools/rename.py extracted     # genera resources-dlc3/ dai file del ResourceExtractor
python3 tools/tormentoni.py           # rigenera docs/trascrizioni/tormentoni.md da tormentoni.txt
bash tools/privacy.sh                 # la repo è pubblica: niente dati privati in file e cronologia → "PRIVACY OK"
```

Non c'è un test runner. I test sono script con `assert`: per provarne uno basta lanciare il file. La GitHub Action in `.github/workflows/test.yml` li lancia tutti, con Lua 5.3, insieme a `tools/privacy.sh` (prima controllato con `shellcheck`), sulle PR, sui push su `main` e `devel` e a mano (`workflow_dispatch`); un run superato da uno nuovo sullo stesso ref viene cancellato. Se cambiano solo docs (`*.md` in radice, `LICENSE`, `.md`/`.png` in `docs/`, `.agents/skills.json`, `.md` e `LICENSE` in `.claude/`, template delle issue) gira solo `tools/privacy.sh`: un file nuovo che i test leggono va tenuto fuori da quella lista nel passo `changes`. Sul PC Windows `lua` e Pillow non sono installati: i test Lua si possono lanciare con il Lua 5.3 del pacchetto Python `lupa`.

## Architettura

- **Lua.** Il gioco gira con Lua 5.3, su macOS è installato Lua 5.5. Il codice deve restare compatibile con la 5.3: niente `<const>`/`<close>`, niente operatori interi nuovi. Si usa solo l'API vanilla di Repentance, senza REPENTOGON né librerie esterne.
- **`logic.lua`.** È la logica pura e non tocca mai `Isaac`/`Game`, così si testa fuori dal gioco. Contiene:
  - le scritte in `L.TEXT`, le priorità in `L.PRIO` e le descrizioni per External Item Descriptions in `L.EID`;
  - le decisioni (`pickupText`, `ansia`, `isFinalBoss`, `deadGodBonus`, …);
  - la coda delle scritte `newQueue`.
- **`main.lua`.** Fa solo da collegamento con le callback del gioco, e ha tre sezioni:
  - **oggetti nuovi:** Ho Rotto il Gioco, -1 al Dead God, Win Streak;
  - **scritte a schermo:** ognuna fa `say(...)` → la coda → `HUD:ShowItemText` dentro `MC_POST_UPDATE`;
  - **oggetti dei tormentoni:** Non Vi Rubo Altro Tempo, Potrebbe Stare Qua, Il Miracolo di San Gennaruzzo, Che Fai, Te Ne Privi?, La Mossa del Pro Player, La Trollata, Fai Così, Fai Così, Mannaggia a Lui, e la trasformazione Tacchino (Tacchinardi, Tacchinibus, Il Tacchino della Domenica: l'effetto dei singoli oggetti è solo negli attributi di `content/items.xml`). Ci sono anche gli oggetti inutili Sono un Idiota e Fermi Tutti (solo la scritta al pickup). Stanno in fondo perché usano anche `say`.

  La stessa callback può essere registrata due volte, una per sezione, ed è voluto.
- **Coda delle scritte.**
  - Mostra una sola scritta per tick: vince la priorità più alta e, a parità, quella aggiunta per prima. Le altre pronte nello stesso tick vengono scartate.
  - Quando esce una scritta, vengono scartate anche quelle con priorità minore che uscirebbero entro i 15 tick successivi.
  - Una scritta con delay N esce al tick N+1.
  - La stessa scritta (stesso titolo) non esce di nuovo prima di `L.REPEAT_COOLDOWN` tick (30 secondi): se è pronta prima, viene scartata.

  Per questo, nello smoke test, gli eventi da distinguere vanno separati da `frames(n)`.
- **Stato della run.** Sta nella tabella `run` di `main.lua` e si salva con `mod:SaveData(json.encode(run))` a inizio run, a ogni nuovo piano, a ogni boss contato da -1 al Dead God, quando compaiono The Beast o Mega Satan e quando si esce dal gioco. In `MC_POST_GAME_STARTED` si ricarica con `pcall(json.decode, ...)`, ma solo se la run è continuata. `roomFlags` invece si azzera a ogni nuova stanza.
- **`tests/smoke.lua`.** Simula un'API Isaac minima:
  - enum finti con id da 10000 e `RegisterMod`;
  - un player finto e un HUD che registra le scritte.
  - gli id finti degli oggetti: le chiavi devono essere i nomi di `content/items.xml`, e un nome sconosciuto in `main.lua` fa fallire il test.

  Alla fine controlla che ogni callback registrata sia stata chiamata. Se aggiungi una callback, aggiungi anche uno scenario che la chiama.
- **Contenuti XML e Sprite.** Gli oggetti nuovi stanno in `content/items.xml` e `content/itempools.xml`. Gli ID dipendono dall'ordine in `items.xml`: si aggiunge solo in fondo, anche in `ORDER` di `tools/build.py`, che altrimenti si ferma. Il selftest di `tools/build.py` controlla anche che `README.md` citi in grassetto ogni oggetto di `ORDER` e il loro numero ("16 oggetti nuovi"). Controlla anche che ogni nome di `content/itempools.xml` sia in `items.xml` e che ogni `gfx` esista in `resources/gfx/items/`. Un oggetto non si toglie mai: al limite si rende inutile e si toglie dalle pool. Gli sprite si generano da griglie di caratteri in `tools/sprites.py`: non modificare i PNG a mano: la CI rilancia `tools/sprites.py` e fallisce se i pixel dei PNG in `resources/` o di `docs/preview.png` cambiano (i byte possono cambiare con la versione di Pillow), quindi dopo una modifica alle griglie va committato anche il PNG rigenerato. Le immagini degli oggetti devono seguire fedelmente lo stile The Binding of Isaac: Repentance+; la guida completa agli standard visivi (palette, proporzioni 32x32, contorno 2px `(8, 0, 0)`, luce in alto a sinistra, riflessi del vetro, checklist e procedura per un'icona nuova) è documentata in `docs/standard-grafici.md` e supportata dalle skill in `.claude/skills/`. Come tavola di riferimento visivo ufficiale di tutti gli item vanilla c'è `docs/PC _ Computer - The Binding of Isaac_ Rebirth - Items - Items (Repentance).png`: è git-ignored, e da dove scaricarla è scritto in `docs/standard-grafici.md`.
- **Rinomine dei vanilla.**
  - Esempi: chiavi → Chiaviz-Chiavoz, boss → Beppe Bossicchio, Bumbo → Bumbazzo. I nomi interi (Eye of Greed → Come Cacchio Si Chiama, Car Battery → Non Si Sa Mai, 0 - The Fool → Col vostro permessico) stanno in `EXACT` e hanno la precedenza sulle regole.
  - Le genera `tools/rename.py` in `resources-dlc3/` (git-ignored, perché contiene i testi del gioco e la repo non deve ridistribuirli), partendo dagli originali messi in `extracted/` (git-ignored).
  - Gli originali sono `items.xml`, `pocketitems.xml`, `info_display.xml` e `stringtable.sta`, presi dal ResourceExtractor dell'utente.
  - "boss" e "treasure room" compaiono solo in `info_display.xml` (la descrizione degli oggetti nel menu di pausa). La `stringtable.sta` serve solo a risolvere i riferimenti `#` e non viene generata.
- **Boss rinominati.** Pippolins (Peep), Mega Stanley (Mega Satan), Il Beasty Boy (The Beast) e Bumbazzo (Bumbino) non passano da `tools/rename.py`: il nome nella schermata VS è un'immagine. `tools/sprites.py` genera `resources/gfx/ui/boss/bossname_*.png` con lo stesso nome dei file vanilla, disegnando le lettere con i tratti di `GLYPHS`. Per un altro boss basta aggiungerlo a `BOSS_NAMES`, con le eventuali lettere mancanti.
- **Suoni.** Si dichiarano in `content/sounds.xml` e i file stanno in `resources/sfx/`: `.wav` a 16 bit, altrimenti il gioco li riproduce come rumore. Il selftest di `tools/build.py` controlla che ogni `path` esista e sia a 16 bit.
- **Pacchetto.** `tools/build.py` mette nello zip solo `metadata.xml`, `main.lua`, `logic.lua`, `content/`, `resources/` e `resources-dlc3/`, sotto `risacca-mod/`, più `readme.txt` (la guida all'installazione) alla radice dello zip. Esclude `docs/`, `tools/`, `tests/`, `extracted/` e i file nascosti.
- **Pubblicazione.** In `metadata.xml` la visibilità resta `Private` finché l'utente non dà l'ok alla pubblicazione.
- **Repo e release.** Le PR puntano a `devel`, non a `main`. La repo GitHub è pubblica e per ora la mod si scarica dallo zip delle release, che contiene `resources-dlc3/` (i testi del gioco modificati, come in ogni mod che rinomina gli oggetti). Non committare contenuti di terzi: le trascrizioni e la tavola vanilla restano in locale (`.gitignore`), le skill in `.claude/skills/` (esposte ad agy da `.agents/skills.json`) sono Apache-2.0 con la loro `LICENSE`.

## Testi

- Le scritte a schermo usano lettere accentate, come "È XL?". Se in gioco il font non le mostra, la soluzione prevista è usare `"E' XL?"` in `L.TEXT`, aggiornando anche gli `assert` nei test.
- I commit finiscono con `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.

## Prove in gioco

Come pilotare il gioco aperto (console, tasti, screenshot) e gli script in `tools/gioco/`: `docs/testare-in-gioco.md`.

## Agent skills

### Issue tracker

Le issue stanno nelle GitHub Issues di `xdelmo/risacca-mod`, tramite `gh`. Vedi `docs/agents/issue-tracker.md`.

### Triage labels

Le cinque etichette predefinite: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. Vedi `docs/agents/triage-labels.md`.

### Domain docs

Un solo contesto: `GLOSSARY.md` e `docs/adr/` alla radice. Vedi `docs/agents/domain.md`.
