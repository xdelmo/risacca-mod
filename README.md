# Risacca Mod

[![test](https://github.com/xdelmo/risacca-mod/actions/workflows/test.yml/badge.svg)](https://github.com/xdelmo/risacca-mod/actions/workflows/test.yml)
[![release](https://img.shields.io/github/v/release/xdelmo/risacca-mod)](https://github.com/xdelmo/risacca-mod/releases/latest)
[![licenza](https://img.shields.io/github/license/xdelmo/risacca-mod)](LICENSE)

Mod per **The Binding of Isaac: Repentance** dedicata a [Risacca](https://www.youtube.com/@Risaacca): i suoi tormentoni compaiono a schermo durante la run, ci sono 16 oggetti nuovi e gli oggetti del gioco prendono nomi alla Risacca.

![Le icone dei 16 oggetti nuovi della mod, in stile Repentance](docs/preview.png)

Per provarla scarica `risacca-mod.zip` dall'[ultima release](https://github.com/xdelmo/risacca-mod/releases/latest) e segui l'[installazione](#installazione).

## Cosa fa

### Scritte a schermo

| Quando | Scritta |
|---|---|
| Ogni nuovo piano | *È XL?*, poi *SÌ, È XL!* oppure *No... non è XL* |
| Oggetto di qualità 3 / 4 | *IL GODOR!* / *GODOR MAXIMOR!* |
| Oggetto preso con un patto col diavolo | *Alla facciazza vostra!* |
| Colpo da un cuore intero | *Tacchino!* |
| Resti a mezzo cuore | *C'ho l'ansia* |
| Compare The Beast / Mega Satan | *IL BEASTY BOY* / *MEGA STANLEY KUBRICK* |
| Boss finale sconfitto | *Un bacione grande*, poi *dal vostro Risacca* |
| Boss ancora vivo dopo 60 secondi nella stanza | *Non muore!* |

### Oggetti nuovi

- **Ho Rotto il Gioco** (attivo, 6 cariche): fa comparire un oggetto glitchato, come con TMTRAINER.
- **-1 al Dead God** (passivo): ogni boss sconfitto dà +0.2 danno, +0.03 velocità, +0.1 gittata e un tiro un po' più rapido. Il bonus arriva al massimo a 10 boss e conta un solo boss per stanza.
- **Win Streak** (trinket): dà +0.5 danno per ogni piano finito senza essere colpiti. Basta un colpo per azzerare la serie.
- **Non Vi Rubo Altro Tempo** (attivo, 4 cariche): congela i nemici della stanza per 3 secondi.
- **La Mossa del Pro Player** (attivo, 3 cariche): +2 danno fino al cambio di stanza. Se ti colpiscono perdi il bonus e compare *Sono un cretino*.
- **La Trollata** (attivo, 4 cariche): fa comparire una troll bomb addosso a ogni nemico della stanza. Se sei vicino, esplode anche su di te.
- **Fai Così, Fai Così** (passivo): una lacrima su due parte doppia. Non ha effetto con le armi che non sparano lacrime, come Brimstone.
- **Mannaggia a Lui** (trinket): quando ti colpiscono, il nemico più vicino subisce 4 volte il tuo danno, con la scritta *Mannaggia a lui!*.
- **Potrebbe Stare Qua** (passivo): a ogni nuovo piano mostra le stanze segrete sulla mappa e dà 2 bombe. Scritta alla prima visita di una stanza segreta: *Potrebbe stare qua!*.
- **Il Miracolo di San Gennaruzzo** (passivo, nelle stanze dell'angelo): +25% di probabilità di una stanza dell'angelo a ogni nuovo piano e un cuore eterno alla prima visita di ognuna, con la scritta *Il miracolo di San Gennaruzzo!*.
- **Che Fai, Te Ne Privi?** (trinket): 25% di probabilità di un pickup in più quando finisci una stanza, con la scritta *Che fai? Te ne privi?*.
- **Tacchinardi** (+1 contenitore cuore), **Tacchinibus** (+2 cuori anima) e **Il Tacchino della Domenica** (cura tutti i cuori), passivi nelle stanze del boss. Con tutti e tre scatta la **trasformazione Tacchino**: +1 danno, -0.1 velocità, la scritta *SEI UN TACCHINO!* e il verso del tacchino ([Turkey Gobble](https://soundbible.com/1737-Turkey-Gobble.html) di bod, pubblico dominio).
- **Sono un Idiota** e **Fermi Tutti** (passivi, qualità 0): non fanno niente. Quando li raccogli compaiono *Sono un idiota!* e *Fermi tutti!*.

Con [External Item Descriptions](https://steamcommunity.com/sharedfiles/filedetails/?id=836319872) attiva, gli oggetti mostrano anche la loro descrizione in italiano. Il riquadro Item Info del menu di pausa li mostra comunque come "Unknown": è un limite dell'API del gioco.

### Nomi alla Risacca

Gli oggetti originali del gioco vengono rinominati nei nomi e nelle descrizioni:

| Originale | Diventa |
|---|---|
| key / keys | Chiaviz-Chiavoz |
| bomb / bombs | Bombiz-Bomboz |
| boss | Beppe Bossicchio |
| bosses | Beppe Bossicchi |
| Treasure Room | Stanza d'Auro |
| Bumbo | Bumbazzo |
| Incubus | Il buddy più forte del gioco |
| Eye of Greed | Come Cacchio Si Chiama |
| Car Battery | Non Si Sa Mai |
| 0 - The Fool | Col vostro permessico |
| BFFS! | Miglior Investimento |
| Stop Watch | Run Vinta |

Anche alcuni boss cambiano nome: Peep diventa **Pippolins** e Bumbino diventa **Bumbazzo**, sia nella schermata VS sia nella scritta a inizio scontro. Mega Satan diventa **Mega Stanley** nella schermata VS e **Mega Stanley Kubrick** nella scritta. The Beast diventa **Il Beasty Boy** nella scritta e nell'immagine del nome.

## Installazione

La mod non è ancora sullo Steam Workshop.

1. Scarica `risacca-mod.zip` dalle [release](https://github.com/xdelmo/risacca-mod/releases), aprilo e trascina la cartella `risacca-mod` dentro `...\steamapps\common\The Binding of Isaac Rebirth\mods\`.
2. Attivala dal menu **Mods** del gioco.

Prima di aggiornare, disattivare o disinstallare la mod, finisci o abbandona la run in corso: una run salvata con gli oggetti della mod non riparte senza la mod e va persa. Il salvataggio del gioco e gli sblocchi restano intatti.

Installi e usi la mod a tuo rischio: l'autore non si assume alcuna responsabilità per errori, salvataggi persi o danneggiati o altri danni. Prima di installarla, fai un backup dei salvataggi.

La guida passo passo per Windows è in [`readme.txt`](readme.txt), che si trova anche dentro lo zip.

Serve Repentance, ed è provata su Repentance+ v1.9.7.17. La mod non ha bisogno di REPENTOGON né di altre mod.

Le prove in gioco ancora da fare sono in [docs/da-fare-su-windows.md](docs/da-fare-su-windows.md).

## Sviluppo

Servono Lua (il codice è compatibile con 5.3) e Python 3 con Pillow. Lancia i comandi dalla root della repo:

```bash
luac -p main.lua logic.lua tests/*.lua   # sintassi
lua tests/test_logic.lua   # test della logica
lua tests/smoke.lua        # test di main.lua con un'API Isaac finta
python3 tools/build.py     # crea dist/risacca-mod.zip
bash tools/privacy.sh      # la repo è pubblica: niente dati privati
```

Gli script Python in `tools/` hanno un controllo interno: `python3 tools/<nome>.py --selftest` (`rename`, `sprites`, `leggibilita`, `tormentoni`, `build`). La CI su GitHub lancia tutto con Lua 5.3, la versione del gioco. Controlla anche che i PNG in `resources/` siano quelli generati da `python3 tools/sprites.py`: dopo una modifica alle griglie vanno committati anche i PNG rigenerati.

Per rigenerare le rinomine:
1. Estrai `items.xml`, `pocketitems.xml`, `info_display.xml` e `stringtable.sta` con il ResourceExtractor del gioco.
2. Mettili in `extracted/`.
3. Lancia `python3 tools/rename.py extracted`.

Va rifatto a ogni patch del gioco, aggiornando `GAME_VERSION` e `VANILLA_COUNTS` in `tools/build.py`. La versione è nel `log.txt` del gioco.

Le immagini degli oggetti devono essere in pieno stile The Binding of Isaac: Repentance+. Si generano da griglie di caratteri con `python3 tools/sprites.py`, e per disegnarle si usano le skill in `.claude/skills/`.

I dettagli sull'architettura sono in [CLAUDE.md](CLAUDE.md).

## Crediti

Mod creata da [xdelmo](https://github.com/xdelmo).

## Licenza

Il codice e la grafica degli oggetti della mod sono originali e rilasciati con licenza [MIT](LICENSE). Nomi, tormentoni e personaggio appartengono a Risacca. The Binding of Isaac è di Edmund McMillen e Nicalis. Le skill in `.claude/skills/` vengono da [omer-metin/skills-for-antigravity](https://github.com/omer-metin/skills-for-antigravity), con licenza [Apache 2.0](.claude/skills/LICENSE).
