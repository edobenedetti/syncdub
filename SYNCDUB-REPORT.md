# SYNCDUB — Report tecnico di handoff (v3.1)

> Documento di passaggio consegne. Contiene tutto il necessario per capire l'architettura,
> modificare il gioco senza romperlo e proseguire lo sviluppo.
> Il gioco è **un unico file**: `syncdub.html` (~2.616 righe). Si gioca con doppio click, offline, senza dipendenze.

---

## 1. COS'È

**SyncDub** è un RPG 2D in stile Pokémon/Game Boy Advance ambientato in uno studio di doppiaggio fittizio, la **Real Dubbing**. Il giocatore è una "voce nuova" alla settimana di prova: 3 giornate, 4 turni di doppiaggio al giorno, ciascuno è un minigioco diverso. Reputazione e fama determinano uno di 4 finali. Tutto il cast è **fittizio** (nessuna persona reale: vincolo voluto, da mantenere).

Tema portante: il **mestiere vero del doppiaggio** — anelli, sync, brusio, oversound, fonici, sala mix, attacchi, dizione. Ogni meccanica nasce da una pratica reale del settore.

## 2. VINCOLI NON NEGOZIABILI

1. **Un solo file HTML** — niente asset esterni, niente CDN, niente build step.
2. **NIENTE `localStorage` / `sessionStorage`** — non funzionano nel contesto in cui viene aperto. Tutto lo stato vive in memoria (oggetto `G`). Il gioco si resetta con `location.reload()`.
3. Tutta la grafica è **canvas 2D procedurale** (niente immagini), tutto l'audio è **WebAudio sintetizzato** (funzione `tone()`).
4. Lingua: **italiano**, sempre. Tono: caldo, ironico, da "sala vera".
5. Personaggi **inventati**; mai citare doppiatori/attori/registi reali per nome.

## 3. COSTANTI E COORDINATE

```js
const TS=16, VW=480, VH=320, HUD=16;   // tile 16px, viewport 480x320 + barra HUD 16px in alto
// canvas reale: 480x336. CSS lo scala a 960px (image-rendering: pixelated).
// direzioni: 0=su, 1=destra, 2=giù, 3=sinistra
// orologio: G.clock in MINUTI (450 = 7:30). Avanza di 1 minuto ogni 1.2s reali (G.clockAcc nel loop).
```

`P` = giocatore `{x,y,dir,frame,ft,moving,spd:78}` — x,y sono i **piedi**, in pixel mondo.

## 4. STATO GLOBALE `G` (riga ~84)

| Campo | Significato |
|---|---|
| `state` | `'title' \| 'intro' \| 'play' \| 'minigame' \| 'summary' \| 'ending'` |
| `vehicle` | `'auto' \| 'moto'` — scelto al titolo (**fix v3.1**: viene impostato in keydown del titolo) |
| `room`, `cam{x,y,snap}` | stanza corrente + camera con lerp (snap=true al cambio stanza) |
| `clock`, `clockAcc` | orologio (minuti dal giorno; parte a 450 = 7:30) |
| `day`, `shifts[]`, `shiftIdx`, `dayDone` | giornata 1-3, lista turni, indice del prossimo turno |
| `rep` | reputazione ♦ (decide i finali) — `badDays` conta giornate con media <40 |
| `fama`, `feed[]`, `feedNew`, `phoneUI` | fama ✦, post VoxPop, notifica ☎!, stato UI telefono |
| `fans` (Set) | direttori conquistati (score≥70) → abilitano le chiamate extra |
| `errand` | commissione attiva `{obj,room,x,y,w,h,dirRoom,ann,found,thanks,carrying}` |
| `tips{room:bool}` | consiglio del fonico attivo per sala (facilita il minigioco) — reset a fine giornata |
| `redoUsed` | riascolto in sala mix già usato oggi |
| `gloss` (Set) | termini del dizionario sbloccati |
| `fp` | modalità prima persona attiva (solo sale) |
| `buff` | +5 dal pranzo di Lina ("voce nutrita"), consumato al prossimo turno |
| `gettone, golden, special, teatroDone, lunch, extrasDone, allScores[]` | varie (easter egg, giacca d'oro, statistiche) |
| `dialog, menu, mg, summary, ending, toast, flags{}` | UI/scene correnti; `flags` per one-shot di trama |

## 5. MAPPE (13 stanze)

`MAPS` è un dizionario `{nome:{name,rows:[stringhe],outdoor?,screen?}}`. Ogni carattere è un tile.

**Legenda tile**: `#` muro · `W` finestra · `E` schermo di sala · `d` porta · `X` scala · `.` parquet · `,` moquette · `t` palco teatro · `g` erba · `a` asfalto · `l` riga lampione · `s` marciapiede · `r/z` strada · `T` tavolo/console/cassa · `K` cucina · `S` divano · `C` sedia · `P` pianta · `V` distributore · `B` bacheca · `M` microfono/leggio · `Y` lampada · `N` pianoforte.
`SOLID='#TKSPVBCMEYWN'` — i tile solidi. `TALL{}` mappa i tile "alti" disegnati in y-sort.

**Stanze**: `parcheggio` (esterno) → `reception` → `corridoio` → `sala1/sala2/sala3/salam` (sale doppiaggio, `salam`=Sala Musica) + `teatro` + `piano2` → `mensa`, `mix` (sala mix), `terrazza` (esterno, via scale) + `magazzino` (dal corridoio, porta a col 30).

**`DOORS`** (riga ~303): per stanza, lista `{x,y,to:[stanza,tx,ty,dir],stair?}`. Le scale (`X`) con coordinate multiple nella stessa stanza vengono risolte **per coordinate esatte** in `tryMove` (fix necessario per piano2 che ha 2 scale: reception e terrazza). **Se aggiungi stanze**: righe della mappa TUTTE della stessa lunghezza, porta `d`/`X` nella mappa **e** voce in `DOORS` in entrambe le direzioni.

## 6. CAST & NPC

`CAST` (riga ~56): ~20 personaggi, tutti fittizi. Chiave→nome (es. `dir1:'Cesare Valenti'`).

**Direttori** (`DIRECTORS`, riga ~327): `cesare` (vecchia scuola, Sala1), `marina` (cartoni, Sala2), `max` (urla/videogiochi, Sala3), `gigi` (trailer), `sofia` (sussurrato), `canto` (musica, Sala Musica). Ognuno ha `react:{hi,mid,lo}` (reazioni post-turno per fascia punteggio), `idle[]` (battute fuori turno, ampliate v3.1 con lore del mestiere) e `call` (frase al telefono).
`ROOM_DIR_DEFAULT` + `DIR_HOME` + `applyDirectors()`: ogni giorno il direttore del turno "occupa" la sala (l'NPC vagante corrispondente viene nascosto con `n.hidden`).

**NPC** (`NPCS`, riga ~476, creati con `npc({...})`): Patrizia (reception), Briga/Tina/Ruggero/Mezzo (fonici delle 4 sale, `static` in cabina), Greta (sala mix), Nino (il timido — ha un arco narrativo), Rina (caffè), il trailer-man, la sussurratrice, Aldo Ferrante (leggenda, piano2 — regala un tip segreto il giorno 3), Lina (cuoca: pranzo=+5 buff), Furio (mensa), Vera Cielo (terrazza), Otto (magazzino), coach (teatro: riscaldamento `breath` 1/giorno → +1 rep).
Pattern: `wander:[x0,y0,x1,y1]` per i vaganti, `static:true` per i fissi, `talk:()=>...` per il dialogo. Molte battute sono **rep/fama-aware** (array costruiti inline con spread condizionali).

## 7. GIORNATE E TURNI — `buildDay(d)` (riga ~371)

4 turni/giorno alle **8:00 / 9:00 / 10:00 / 11:00** (`t`=480/540/600/660). Fabbrica:

```js
const S=(t,room,dirKey,prodotto,mg,cfg,titolo,sub,brief)=>({h:fmtH(t),t,room,sala,dirKey,
  prodotto,mg,cfg,titolo,sub,brief,score:null,special:false});
```

- **G1**: Film (sync) → Cartone (emo) → Videogioco (urlo) → Jingle (ritmo, Sala Musica)
- **G2**: Trailer (**attacco**) → Documentario sussurrato (urlo quiet) → Sigla (ritmo) → Audiolibro (**dizione**)
- **G3**: Protagonista FILM EVENTO se `rep>=8` (flag `special`, sync veloce) altrimenti Film TV → Boss finale (urlo) → Cartone finale (emo 4 round) → **BRUSIO scena di folla** (urlo largo, 14s)

**Flusso turno**: bacheca → si parla col direttore in sala (`salaTalk(room)`, riga ~852):
ordine scaletta rispettato (`idx>G.shiftIdx` → rifiutato) · anticipo >10 min → torna dopo · **ritardo >30 min → `-1 rep` UNA volta** (`s.latePen`) + battuta dura · 10-30 min solo rimprovero. Scelta Sì/No → `startMinigame(s)`.

`finishShift(s,score)` (riga ~963) fa tutto: buff pranzo, rep (`+2/+1/-2`, `+1` extra se turno telefonico ≥70), fama (`+2/+3 extra/+1`), `pushFeed` (post VoxPop), sblocchi dizionario, reazione del direttore, avanzamento `shiftIdx`/`dayDone`. **Gestisce anche il riascolto**: se `s._redoOld!==undefined` tiene il punteggio migliore e ricalcola il delta-rep (ramo separato in testa alla funzione, con dialogo di Greta).

**Fine giornata**: tutti i turni fatti → parcheggio → interagisci col tuo veicolo (`MINE`) → `enterSummary()` → riepilogo → `summaryNext()`. **Ban** se `badDays>=2` o `rep<=-5` → finale `bad` (trombone). Dopo il G3: `good` se `rep>=18`, `mid` se `>=9`, altrimenti `low`. Credits con scroll, cast completo e statistiche (fama, follower, dizionario, easter egg).

## 8. MINIGIOCHI (6 + respiro) — interfaccia comune

```js
G.state='minigame';
G.mg={type, shift, update(dt){...}, key(k){...}, draw(){...}};
// fine: endMinigame(()=>finishShift(this.shift, score));   // score 0-100
// cornice standard: mgFrame(titolo, sottotitolo); schermo: drawScreenScene(sceneForShift(this.shift),90,40,300,84)
```

| mg | Nome | Meccanica | Tip del fonico |
|---|---|---|---|
| `sync` | Sync perfetto | parole scorrono su una linea, SPAZIO sopra la linea | tolleranze ×1.3 |
| `emo` | I colori | simon di 4 emozioni con le frecce | mostra più lenta (.8 vs .62) |
| `urlo` | Zona d'oro | pesta SPAZIO, tieni l'energia nella zona (variante `quiet` per i sussurri) | zona ±.05 |
| `ritmo` | Note (Sala Musica) | 4 corsie di frecce, premi sul cerchio | finestre ×1.35 |
| `attacco` | **NUOVO** L'attacco | semaforo: SPAZIO esattamente al VIA!, anticipo=10 punti | finestra ×1.35 |
| `dizione` | **NUOVO** Le vocali | premi la vocale mostrata (tasti A E I O U) prima che il cerchio si chiuda | tempo ×1.3 |
| `breath` | Respiro (teatro, no score) | tieni/rilascia SPAZIO seguendo la guida → +1 rep 1/giorno | — |

Il **consiglio del fonico** (`fonicoTalk`, riga ~772): parlando col fonico della sala PRIMA del turno si attiva `G.tips[room]` che ammorbidisce il minigioco. I testi del consiglio sono in `tipTxt{}` dentro `fonicoTalk` — **se aggiungi un minigioco, aggiungi la sua voce lì** e l'effetto del tip nel minigioco stesso.

**EXTRAS** (riga ~426): pool di 6 turni extra proposti al telefono (squilla se hai `fans`, max 2/giorno, inseriti a `t=clock+8`). Hanno la stessa forma dei turni.

## 9. SCENE DEGLI SCHERMI (v3.1 — dinamiche)

```js
sceneForShift(s)  // turno → tipo scena, per parole chiave del prodotto, fallback per mg
sceneFor(room)    // turno pendente (o ultimo) della sala → scena; fallback MAPS[room].screen
```

Tipi in `drawScreenScene(type,x,y,w,h)` (tutti animati con `scrT`): `film` (pioggia), `anim` (pallina+gatto), `game` (esplosioni), `music` (pentagramma), **nuovi**: `trailer` (title card), `artico` (aurora+renna), `audiolibro` (libro+draghetto che dorme), `boss` (drago meccanico+lava), `folla` (stadio con la ola), `protagonista` (primissimo piano che parla), `museo`, `mixer` (forma d'onda, schermo della sala mix), default = monoscopio barre colore.
Agganci: schermo `E` delle sale in `drawWorld`, vista FP, e dentro i minigiochi. **Se aggiungi un prodotto nuovo, aggiungi la parola chiave in `sceneForShift`** (o lascia il fallback per `mg`).

## 10. SOCIAL / FAMA / TELEFONO

- `G.fama` cresce coi turni (≥70: +2, extra +3; 40-69: +1). `followers()=12+fama²·7+extrasDone·40`. `fameTitle()` da `FAME_TITLES` (6 livelli fino a "STELLA DEL LEGGIO").
- `pushFeed(s,score)` crea il post: prodotto, sala, stelle (score/20), ♥ likes, 2-3 commenti.
- `makeComments(score,prodotto)` (riga ~908, **riscritta v3.1**): rileva il *tipo* (cartone/film/trailer/gioco/doc/libro/sigla/brusio) e pesca da pool dedicati + generici, **senza ripetizioni** (`shufTake`), utenti unici da `SOCIAL_USERS`.
- **UI telefono** (`openPhone/phoneKey/drawPhoneUI`, tasto **P** o menu): tab VOXPOP (feed scrollabile, **scroll clampato a `phoneUI.max`** calcolato dal contenuto) e PROFILO (avatar, titolo, follower, barra fama, statistiche). `G.feedNew` fa pulsare ☎! nell'HUD.
- Telefono "che squilla" (extra) è un sistema separato: `phoneUpdate/answerPhone`.

## 11. SISTEMI DI CONTORNO

- **Commissioni** (`ERRANDS`, riga ~738): 6 fetch-quest. Assegnate da Patrizia al check-in (`assignErrand`), oggetto raccolto via rect-check in `interact()` (PRIMA degli ITEMS), consegna intercettata in testa a `salaTalk` → +1 rep. La bacheca mostra la commissione attiva.
- **Riascolto** (`gretaTalk`, riga ~1272): in sala mix, 1/giorno, sul turno peggiore <70 non già rifatto: `worst._redoOld=worst.score; worst.score=null; startMinigame(worst)`. Tiene il migliore.
- **Dizionario** (`GLOSS`, 10 termini + `unlockTerm(k)`): sblocchi sparsi (check-in→anello, fonico→pop, Greta→colonna, teatro→appoggio, 100→buona, ecc.). Pannello nel menu.
- **Eventi casuali** (`EVENTS` + `maybeEvent`): 16% al cambio stanza, max 2/giorno, one-shot.
- **Trama**: Ufficio piano2 (G2, rep≥8) → scena della Direzione/Maestrini (mai visibile, annuncia il Film Evento, `flags.dirMeet`); Aldo G3 → tip segreto Sala1 (`flags.aldoGift`); brusio finale G3.
- **Easter egg**: gettone d'oro, pagina 42, scatola "NON APRIRE" (4 interazioni → `flags.box`), secondo Sync d'Oro in magazzino (richiede scatola completata, `flags.sync2`), giacca d'oro nel guardaroba, ecc.

## 12. RENDERING (stile 2.5D)

Ordine in `drawWorld()` (riga ~2168): camera lerp (`a=.18`, snap su `setRoom`) → base tile → **pozze di luce** (lampade `l`, `V`, `Y`, radialGradient) → entità in y-sort (NPC+giocatore+TALL) → **cono di luce dello schermo** con **pulviscolo animato** (sale) → overlay giorno (esterni) → **gradiente di profondità** (scuro in alto/chiaro in basso) → **vignetta** radiale.

- `drawTileBase` (riga ~1898): muri **estrusi** = coperchio illuminato (5px) + faccia frontale a 4 fasce di colore + battiscopa; finestre con riflesso diagonale; parquet a doghe, moquette con fibra, scale a gradini. Le facce sono **a fasce piene, non gradient objects** (performance: ~400 tile/frame).
- `aoPass` (riga ~1886): chiamata in coda a `drawTileBase` per i tile pavimento — **zoccolo** (la parete prosegue 5px sul pavimento sottostante: i muri sembrano alti il doppio) + ombre di contatto sopra/lati. `FLOORS='gaslrz.,t'`.
- `drawPerson` (riga ~1829): ombra doppia, alone di contorno scuro, luce da sinistra/ombra a destra, riflesso capelli.
- **Prima persona** (`drawFP`, riga ~2263, tasto **F** solo in `sala*`/`salam`): vista al leggio — pavimento/pareti prospettici, schermo grande con la scena del turno, cono di luce, cabina regia con LED REC lampeggiante, sagoma del direttore (camicia del dirKey), asta microfono, copione col titolo e le parole del turno, vignetta. In FP: niente movimento (`if(!G.fp)tryMove`), SPAZIO/E/ESC escono. `setRoom` disattiva `fp`.

## 13. INPUT (riga ~2536)

```js
addEventListener('keydown',e=>{ let k=e.key; if(k.length===1)k=k.toLowerCase(); ... });
```
**v3.1: tutti i tasti-lettera vengono normalizzati in minuscolo, anche in keyup** (era un bug: con Shift/CapsLock F e P non funzionavano e i tasti restavano "premuti"). Ordine dei rami: title → intro → summary → ending → minigame (`G.mg.key(k)`) → menu → phoneUI → dialog → ESC/M menu (esce prima da FP) → **P** telefono → **F** prima persona → SPAZIO/E interact → `K[k]=true` per il movimento (frecce+WASD, diagonali normalizzate). Touch: pad virtuale che dispatcha KeyboardEvent (frecce+spazio; la `dizione` con le vocali è pensata per tastiera fisica — limite noto).

## 14. WORKFLOW DI TEST (usato finora, da mantenere)

1) **Sintassi** dopo OGNI blocco di modifiche:
```bash
python3 -c "
import re; html=open('syncdub.html').read()
s=re.findall(r'<script>(.*?)</script>',html,re.S)
open('/tmp/syncdub.js','w').write('\n'.join(s))"
node -e "new Function(require('fs').readFileSync('/tmp/syncdub.js','utf8'));console.log('OK')"
```
2) **Smoke test headless** (191 assert attuali): stub DOM/canvas con Proxy + esecuzione con `new Function(src + 'return {G,MAPS,...}')`. Stub essenziale:
```js
const grad={addColorStop(){}};
const ctxStub=new Proxy({measureText:t=>({width:String(t).length*6}),
  createLinearGradient:()=>grad,createRadialGradient:()=>grad},
  {get:(t,k)=>k in t?t[k]:()=>{},set:()=>true});
const canvas={width:480,height:336,getContext:()=>ctxStub,style:{},addEventListener(){}};
global.document={getElementById:id=>({game:canvas}[id]||{style:{},addEventListener(){},querySelectorAll:()=>[]}),querySelectorAll:()=>[],addEventListener(){}};
global.addEventListener=()=>{}; global.requestAnimationFrame=()=>{};
global.AudioContext=function(){return{createOscillator:()=>({connect(){},start(){},stop(){},frequency:{value:0,setValueAtTime(){},linearRampToValueAtTime(){}}}),createGain:()=>({connect(){},gain:{setValueAtTime(){},linearRampToValueAtTime(){},exponentialRampToValueAtTime(){}}}),destination:{},currentTime:0}};
global.window=global; global.location={reload(){}};
```
Cosa verificano i test: righe mappa uniformi; ogni porta su tile `d`/`X` e destinazione calpestabile; buildDay (4 turni, orari, special, brusio); anti-ripetizione `rndOf`; check-in+errand; ritardo>30 una tantum; tip fonico; finishShift (rep/fama/feed/sblocchi); riascolto migliorato/peggiorato; consegna commissione; telefono (entrambe le tab, maxScroll, chiusura); drawFP per ogni sala; drawWorld per ogni stanza; menu 6 voci+dizionario; bacheca; 4 finali; nuovi minigiochi (attacco/dizione, punteggi); sceneForShift per ogni prodotto; tutte le scene disegnano; commenti unici e vari.
**I dialoghi nei test si avanzano così**: `while(G.dialog&&!G.dialog.choosing){G.dialog.ch=1e9;dlgAdvance();}` poi `G.dialog.sel=N;dlgAdvance();`.

3) **Trappola nota di str_replace**: sostituendo blocchi ancorati ai commenti-sezione (`/* ── X ── */`) il commento è stato cancellato 3 volte per errore → reincludere SEMPRE l'ancora nel testo nuovo.

## 15. DETTAGLI CHE MORDONO (gotcha)

- `rndOf` ha anti-ripetizione globale (chiave = primi 28 char del primo elemento + length): mai la stessa battuta 2 volte di fila. Array di 1 elemento: ok.
- `'salam'.startsWith('sala') === true` → le condizioni "è una sala" usano solo `startsWith('sala')`.
- I turni extra del telefono vengono **inseriti** in `G.shifts` a `shiftIdx` con `t=clock+8` → ogni codice che itera i turni deve tollerare lunghezza variabile e `extra:true`.
- `finishShift` con `s._redoOld` è il ramo riascolto: NON aggiunge a `allScores`, dialoga come Greta, ricalcola `shiftIdx/dayDone`.
- `G.cam.snap=true` va impostato a ogni teleport (lo fa `setRoom`), altrimenti la camera "vola".
- Il nome del giocatore arriva da un input HTML (`nameBox`): mentre è aperto il keydown globale ritorna subito.
- `drawTileBase` per i tile sotto i `TALL` disegna prima la base giusta (moquette nelle sale a y≥6, reception y≥5).
- Pannello `dizionario` nel menu usa `wrap()` e tronca a 2 righe per termine.

## 16. BUG NOTI / LIMITI ATTUALI

- La `dizione` (vocali) non è giocabile da touch pad (solo frecce+spazio sul pad virtuale).
- I fonici statici nelle sale sono alla stessa posizione (14.5,3.6 in tile): se si ridisegnano le sale, spostarli.
- `aoPass` viene applicata due volte sui tile `l` (ricorsione `l`→`a`): leggero doppio scurimento, innocuo.
- Il riepilogo giornata non mostra le commissioni completate (solo rep/medie).
- Nessun salvataggio: una run completa dura ~20-30 min, accettato per design (no localStorage).

## 17. BACKLOG (idee discusse o naturali estensioni)

1. La corsa di Rina: minigioco di movimento (consegna caffè a tempo tra le stanze).
2. Ripasso vocale con Nino (mini-simon A-E-I-O-U) che cementa il suo arco — la base c'è già con `dizione`.
3. Riepilogo giornata arricchito (commissioni, termini sbloccati, post migliori di VoxPop).
4. Più eventi casuali per stanza (il pool attuale è 6) e più ERRANDS (pool 6, `used` one-shot per run).
5. Scena finale del Film Evento più lunga se `special` riuscito ≥90.
6. NPC che commentano i tuoi post VoxPop citando un commento reale del feed.
7. Difficoltà nelle Impostazioni (moltiplicatore tolleranze).
8. Audio: tema musicale del titolo con sequencer su `tone()`.

## 18. COME LAVORARE SUL FILE (procedura consigliata)

1. Modifica a **blocchi piccoli**; dopo ogni blocco: estrazione script + `new Function` (sintassi).
2. Ogni feature nuova: aggiungi assert allo smoke test e fallo girare (deve restare verde al 100%).
3. Nuova stanza: mappa (righe uniformi!) → `DOORS` bidirezionali → NPC/ITEMS → test porte.
4. Nuovo minigioco: funzione `startXxxMG(shift)` con `{update,key,draw}` → dispatch in `startMinigame` → voce in `tipTxt` (fonicoTalk) → eventuale scena in `sceneForShift` → turno in `buildDay` o `EXTRAS` → 3-4 assert.
5. Mantieni i vincoli della sezione 2. Sempre.

---
*Versione attuale: v3.1 — 2.616 righe, 191/191 test verdi. Progetto di Edo, costruito in italiano, un anello alla volta.*
