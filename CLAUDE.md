# Asta Anime

Gioco web in un solo file HTML: asta di personaggi anime con una ruota, multigiocatore online tra amici.
Questo file riassume la sessione cloud in cui è nato (6-7 dicembre 2026), recuperata il 7 dicembre 2026.

- Sito pubblicato (GitHub Pages): https://astanime.github.io/ (dal 7 dicembre 2026 il repo è astanime/astanime.github.io; il vecchio indirizzo p4stafrollasupport-ctrl.github.io/asta-anime dà 404)
- Repository: `p4stafrollasupport-ctrl/asta-anime`, ramo `main`
- Sessione cloud originale: https://claude.ai/code/session_01EgWvuPd6ABsvfVksANTdGm (serve l'accesso con l'account che l'ha creata)

## Come lavorare con l'utente

- Scrive in italiano, spesso dal telefono e con refusi: rispondere sempre in italiano, in modo semplice.
- Non è un programmatore: spiegare cosa cambia nel gioco, non il codice.
- Manda elenchi numerati di richieste e screenshot. Vanno fatte tutte; quelle saltate le nota.
- Gioca dal telefono in verticale, ma il gioco deve adattarsi anche a tablet e PC.
- Vuole impostazioni attivabili e disattivabili (interruttori), non scelte multiple dove non servono, e nessun valore fisso d'esempio.
- Tiene molto all'aspetto: non deve "sembrare fatto da un'AI" né essere confusionario.
- Chiede di non sprecare token: per i lavori ripetitivi (dati di tutti gli anime) preferisce uno script automatico.
- Quando ha dubbi su chi vince uno scontro usa anche Gemini come giudice.

## Regola essenziale: niente spoiler

Parole dell'utente: «è essenziale che non ci siano immagini spoiler, devono essere immagini che sono avvenute o nell'arco o prima, il più vicine all'arco possibile però, immagini di dopo mai».

Vale per tutto ciò che dipende dall'arco scelto nelle impostazioni:
- personaggi nella ruota: solo quelli comparsi fino a quell'arco;
- immagini: mai un aspetto successivo all'arco;
- forza: quella che il personaggio ha a quell'arco;
- elenchi di nomi nelle impostazioni: solo personaggi fino a quell'arco.

Le immagini devono essere dell'anime, non del manga né fan art, e devono mostrare solo quel personaggio.

## File

| File | Cosa contiene |
|---|---|
| `index.html` | Tutto il gioco (circa 3460 righe: HTML, CSS e JS insieme) |
| `manifest.webmanifest`, `sw.js`, icone | Installazione come app sul telefono (PWA); `sw.js` è network-first, così gli aggiornamenti arrivano a tutti |

Per pubblicare basta aggiornare i file su `main`: GitHub Pages si aggiorna da solo.
Dalla sessione cloud il push era rifiutato (403, app Claude non installata sul repository), quindi i file sono stati caricati a mano («Add files via upload»). Da questo PC il clone funziona; il push va verificato.

## Come funziona

**Online**
- MQTT su broker pubblici WSS. Topic `astaanime/v2/CODE/down` (stato dell'host, retained) e `/up` (azioni dei giocatori).
- L'host è autoritativo: `doAct(pid,d)` gestisce tutte le azioni, `broadcast` pubblica lo stato (`pubState` lo alleggerisce).

**Dati dei personaggi**
- 19 anime curati a mano. Ogni riga: `Titolo|nome;debutto;potenza arco:potenza;flag`.
- Flag: `p` = ha un aspetto pre-timeskip; `sN` = forza mostrata dall'arco N (99 = mai); `nA:Nome` = alias.
- `ts` = arco del salto temporale dell'anime. Mappa `ERA`: One Piece (21) 23, Bleach (269) 6, Attack on Titan (16498) 6, Black Clover (34572) 6, Fairy Tail (6702) 9, Vinland Saga (37521) 2.
- Filtro della ruota: `c.deb<=o.arc&&(!cfg.shown||c.s<=o.arc)`.
- Anime aggiunti dalla ricerca: dati automatici (personaggi AniList, livelli VS Battles), senza informazioni sugli archi. Sono segnati col badge «AUTO» e i valori vanno dichiarati non attendibili.

**Immagini**
- Wiki Fandom (`https://<wiki>.fandom.com/api.php`), cache `asta-img2-<wiki>`, con `im[title]` e `im['p:'+title]` per l'aspetto pre-timeskip.
- `dbImg(id,c,arc)` sceglie l'immagine in base all'arco; `postOf(c,ts)` è il primo arco in cui vale l'aspetto nuovo.
- Copertine degli anime: AniList (`alQuery`), Jikan di riserva, cache `asta-covers2`, più `COVER0` incorporata (le 19 copertine, per non mostrare immagini sbagliate alla prima apertura).

**Ricerca anime**
- Indice locale `asta-anime-idx` (titoli popolari AniList) con somiglianza Damerau-Levenshtein: «dangaronpa» deve trovare Danganronpa. Risultati mentre si scrive.

**Link**
- `#s=` impostazioni, `#r=` replay, `#j=CODICE` invito. Codifica deflate-raw + base64url con prefisso `z`.
- Funzionano solo dal sito pubblicato, non da `file://`.

**Salvataggi (localStorage)**
- `asta-games` e `asta-game-<id>` (replay: si tengono i 3 più recenti più quelli fissati con «Salva»), `asta-presets`, `asta-view`, `asta-lens`, `asta-col`, `asta-used-anime`, `asta-played-anime`.

**Debug**
- `window.__asta` espone: `st`, `end`, `judgePrompt`, `doAct`, `spin`, `broadcast`, `storeGame`, `gamesIdx`, `downloadGame`, `loadGame`, `dbImg`, `DB`, `simScore`.

## Cosa c'è già nel gioco

- Stanza online con codice e link d'invito; di base 100 crediti a testa.
- Impostazioni: arco limite per anime, forza minima e massima (mostrate col nome e la foto di un personaggio riconoscibile di quel livello, calcolato sull'arco), niente ripetizioni (attiva di base), esclusione di chi non ha ancora mostrato la forza (attiva di base, es. Shanks fino all'Isola degli Uomini-Pesce), esclusione di chi non combatte, tempo per offrire (infinito di base), livello di potenza nascosto di base.
- Skip: solo al primo turno, per chi ha girato; gratuiti limitati e poi a pagamento, col prezzo scritto sul pulsante e costo crescente facoltativo.
- Crediti: riserva obbligatoria facoltativa (`reserve`); senza crediti si riceve quel che capita (`broke:'gift'`) oppure si resta con posti vuoti (`'empty'`).
- Ruoli per posizione (es. haki, velocità, forza, frutto, stile, difesa) con icone e colori automatici e scelta del posto.
- Scambi a fine partita (fase `swap`), con le stesse regole degli skip; si dichiara quando si è finito.
- Ruota: modalità `groups` (predefinita), `ten`, `all`; spinta a mano proporzionale alla forza con un minimo; rallentamento finale lungo («brividino»); mai assegnazione automatica.
- Vista scelta da ogni giocatore: ruota normale, ruota con zoom, carte che scorrono. Zoom: zona di circa 150° in alto in cui gli spicchi crescono in modo esponenziale e fluido, massimo dritto in alto. Lente (pillola con foto e nome) attivabile.
- Spicchi piccoli colorati col colore dominante dell'immagine; le immagini riempiono tutto lo spicchio.
- Lobby: riquadri grandi solo per gli anime già usati (con X grigia per toglierli), piccoli gli altri.
- Pannello squadre sempre leggibile anche ridotto; pulsanti offerta `+1 +2 +5 +10`; cronologia completa della partita.
- Replay con velocità 1-16× e «salta le attese»; salvataggi eliminabili e inviabili.
- Impostazioni salvabili, modificabili (crea una copia), inviabili anche mentre si crea la stanza.
- Layout per telefono, tablet e PC; installabile come app (anche su iPhone).

## Lavoro in sospeso

Ultima richiesta dell'utente (7 dicembre, pomeriggio). La sessione cloud si è fermata per il limite settimanale mentre ci lavorava.

**Stato al 7 dicembre sera** (ramo `regole-e-immagini`, non ancora pubblicato): `index.html` è la versione in lavorazione recuperata dalla sessione cloud, che conteneva già quasi tutti i punti qui sotto, più due correzioni fatte dopo:
- `postOf`: se i dati non dicono quando un personaggio ricompare dopo il salto temporale, resta l'aspetto vecchio (prima passava a quello nuovo già all'arco del salto);
- ruota: uno spicchio che attraversa il fondo veniva disegnato in due pezzi, uno senza foto e con una linea verticale fissa; ora la foto copre tutto lo spicchio (`pics` in `drawWheel`).

Provato in una partita vera in locale (One Piece fino all'arco 23 + One Punch Man, 3 giocatori): punti 4, 5, 6, 8, 9, 11 funzionano; Tamago e Shanks non escono; Buggy ha l'immagine pre-salto. **Non ancora provati**: ruota condivisa tra due dispositivi (10), permessi dell'host con giocatori veri collegati (7), immagine di Kite (2), il «cornuto» dell'arco 23 (3). L'utente ha segnalato che scritte e zoom della ruota «sembrano rotti»: da chiarire con lui cosa vede.

**Aggiunte del 7 dicembre notte** (decise con l'utente guardando l'anteprima, tutte in `index.html`, non pubblicate):
- **«Taglia» si chiama «Incentivo»** nelle scritte (nel codice resta `bounty`).
- **Avviso «fuori dalla pagina»**: l'host manda un battito ogni 2,5 s su `/live` (`pubHb`); se manca per 8 s gli ospiti vedono una schermata fissa «Partita in pausa» finché non torna. Per gli altri giocatori usciti: barra gialla in alto per tutti (`hostAwayUI`). Voluto dall'utente: visibile a tutti e permanente fino al ritorno.
- **Ruota**: la tocca solo chi è di turno; l'impostazione `freeDrag` («Tutti possono muovere la ruota») permette agli altri di spostarla, ma la lancia solo chi è di turno. Il trascinamento si vede dal vivo in entrambe le direzioni. Foto, scritta e bordi di uno spicchio a cavallo del fondo si disegnano una volta sola (`pics`).
- **Potenza: un solo numero, assoluto.** L'utente non vuole proporzioni tra gli anime in partita né due valori diversi. Ogni personaggio ha un valore fisso: livello nell'anime in quell'arco → scala comune 1-100 con `curveG` (tabella `CURVE`, una curva per anime) → punti con `powPts` (100.000 = Saitama, messo apposta fuori scala a livello 115 perché l'utente non vuole che due o tre personaggi di vertice lo battano; i più forti degli altri anime, livello 99, valgono circa 33.000; 10 livelli in meno = metà punti, così tanti deboli non battono un fortissimo). È il numero mostrato sulla scheda e sommato nel calcolo automatico.
- **Il vincitore non è più la somma semplice.** L'utente ha fatto notare che sommando «387 Buggy valgono Saitama», mentre non gli farebbero nulla. Ora `calcHTML` fa affrontare ogni squadra con tutte le altre (`duel`): un personaggio conta per intero solo se è forte almeno quanto il più forte degli avversari, altrimenti conta col quadrato del rapporto (1/10 della potenza = 1/100). Classifica per scontri vinti; la somma semplice resta a destra solo per confronto.
- **`CURVE` è tarata sulla VS Battles Wiki**: letti i livelli di circa 800 personaggi dei 19 anime e confrontati fascia per fascia; smorzata dove la wiki mette tutto il cast allo stesso livello o è gonfiata (Fairy Tail, Dragon Ball Super, vertici di Bleach). Restano stime da fan: dirlo sempre all'utente, non venderle come esatte. Se contesta un confronto tra due anime si ritoccano i punti della curva di quell'anime.
- **Anime cercati**: la potenza si calcola da sola all'avvio della partita (`vsbLoad`/`vsbOne`/`vsbParse`): scheda VS Battles di ogni personaggio, livello più alto «certo» della riga Tier, portato sulla stessa scala con `vsbG`. 3 richieste alla volta con pausa e nuovi tentativi: la wiki blocca chi chiede troppo in fretta (successo durante la taratura). Chi non ha scheda resta senza potenza («senza dati» nel calcolo).
- **Potenza precisa o voto da 1 a 10**: `cfg.lvRel` (visibile solo con «Mostra la potenza»). Il voto è relativo ai personaggi in partita (`st.pr` = minimo e massimo, `relPow`); il calcolo finale usa sempre i punti precisi.
- **Impostazioni**: «Personaggi per squadra» sta in fondo a «Partita», nel blocco «Squadra, ruoli e scambi» insieme a ruoli e scambi (la sezione separata «Ruoli e scambi» non c'è più): con i ruoli attivi il numero di posti è il numero di ruoli.

- **Anime in grande solo se scelti**: di base nessun anime è scelto (`DEF.anime=[]`) e tutti sono etichette piccole; diventano riquadri grandi quando l'host li tocca.
- **Non solo anime** (richiesta dell'utente: «di tutto», film, serie TV, cantanti): la ricerca interroga anche Wikidata (`wdSearch`). Un'opera (film, serie, saga, libri) ha id `-(1e9+Q)`, un mestiere (cantante, calciatore: le persone più famose) ha id `-(2e9+Q)`; `fromWikidata` scarica fino a 30 nomi con foto (per le opere: nome del personaggio e foto dell'attore; per le saghe unisce le opere collegate). Provato con Avengers: Endgame, Hunger Games (romanzi) e «cantante». Limiti noti: i «più famosi» sono ordinati per numero di lingue di Wikipedia, quindi tra i cantanti escono anche Chaplin o Marilyn Monroe; niente filtro per nazione o periodo; la potenza automatica per film e serie funziona solo se la VS Battles Wiki ha una scheda con lo stesso nome, e non si calcola per le persone vere. Wikidata limita chi fa troppe richieste di fila.

Ancora da guardare: immagine di Kite (2), il «cornuto» dell'arco 23 (3), Zombieman (One Punch Man) mostra un'immagine in bianco e nero del manga, avvisi di uscita su un telefono vero. I punti 4-11 qui sotto sono fatti; il punto 11 è stato sostituito dalla potenza assoluta descritta sopra.

Copie di confronto: `main` = versione pubblicata la mattina del 7 dicembre; `recuperati/asta-v18b.html` = copia di sicurezza della sessione cloud; `recuperati/asta-anime-in-lavorazione.html` = file com'era all'interruzione.

Anteprima locale: `python -m http.server 8765 --directory asta-anime` e aprire `http://localhost:8765/`. I giocatori «locali» (aggiunti dalla lobby) permettono di provare una partita da soli; `window.__asta.doAct(pid,{t:'bid',v:1})` ecc. per pilotarla.

1. **Immagini spoiler** (essenziale). Buggy all'arco 23 mostrava l'aspetto post-timeskip: le immagini «pre» non venivano scaricate quando l'arco è uguale a `ts`, e una `im['p:'+t]` vuota restava in cache per sempre. Vanno scaricate per ogni personaggio con `arc<postOf(c,ts)`.
2. **Immagine di Kite** (Hunter x Hunter): usciva la testa mozzata tenuta da Neferpitou. File corretto sulla wiki: «Kite 2011 Design.png». Scelta dei file: escludere quelli con più personaggi («with», «and», «vs», «'s head», nomi di altri), giochi, live action, merchandising; preferire design, portrait, profile, infobox.
3. **Isola degli Uomini-Pesce** (arco 23): è uscito Tamago, che lì non combatte (nei dati ha già `s27`: verificare che il filtro lavori); c'era anche «uno cornuto» che all'utente sembrava della ciurma di Kaido: controllare tutto il gruppo dell'arco 23.
4. **Calcolo automatico del vincitore** a fine partita, attivabile, in base alla somma delle potenze; deve funzionare anche se la potenza è nascosta.
5. **Contatore** dei personaggi rimasti nella ruota, esclusi quelli già usciti.
6. **Prima offerta solo per chi gira**, di base. «Tutti possono offrire subito» diventa un'impostazione da attivare.
7. **Permessi dell'host**: non deve poter girare la ruota né passare al posto degli altri; rivedere «Scarta (host)» e «Aggiudica ora».
8. **«Passo»**: solo dopo che qualcuno ha offerto. Oggi a zero offerte è uno skip gratis.
9. **Taglia** (opzione da attivare): pago X per far prendere il personaggio a un altro; chi lo prende riceve personaggio e crediti.
10. **Ruota condivisa**: se uno la trascina a mano, tutti vedono lo stesso movimento anche quando non sta girando.
11. **Potenza riproporzionata tra anime diversi**: il massimo è 100, quindi con One Punch Man in partita Saitama è 100 e Shanks deve risultare più basso; tutto va riscalato in base agli anime inseriti, oltre che all'arco.

## Altri programmi della stessa sessione

- **Capisco al volo** (`capisco-al-volo.html`): app di cultura generale nata all'inizio della sessione. Scrivi un argomento e ricevi le basi e cosa ne pensa la gente; puoi approfondire un punto; cronologia salvata da sola; «Sorprendimi» con schede da scorrere a destra e sinistra come nelle app di incontri (con ritorno indietro), temi e sottoclassi selezionabili o escludibili, argomenti infiniti, immagine sulla scheda. Considerata finita (ultima versione del 6 dicembre: schede leggibili, più fluide, più temi insieme); l'utente voleva riprenderla più avanti per altre modifiche. Recuperata in `recuperati/capisco-al-volo.html`, identica all'ultima versione inviata dalla sessione cloud.
- **Brief per Codex** sulla ruota con zoom (`brief-codex-ruota.md`): solo nella sessione cloud, non più necessario.

## Conversazione originale

`recuperati/CONVERSAZIONE-CLOUD.md` contiene tutta la chat della sessione cloud: messaggi dell'utente, risposte di Claude, riassunti automatici e titolo di ogni azione (circa 290.000 caratteri). È lunga: cercarci dentro con Grep quando serve un dettaglio, non leggerla per intero.

La cartella `recuperati/` non fa parte del sito: non va pubblicata su GitHub Pages (la chat contiene anche cose personali).

## Limiti noti

- Gli artefatti di claude.ai non possono ospitare il gioco: bloccano connessioni e immagini esterne. Serve un sito vero (GitHub Pages).
- Nella sessione cloud i test erano fatti con Playwright e un broker MQTT locale (aedes); quegli script non sono nel repository.

## Avviso di aggiornamento (7 dicembre 2026)
- In `index.html` c'è `const BUILD='…'`: **va cambiato a ogni pubblicazione** (es. data + lettera). Il gioco riscarica la pagina ogni 5 minuti (e quando torna visibile), confronta BUILD e, se diverso, mostra in basso «C'è un aggiornamento del gioco» con il pulsante «Aggiorna». L'avviso compare solo fuori dall'asta (home, lobby, fine partita).
- Chi ha una versione pubblicata prima di questo avviso non lo vede: deve ricaricare una volta a mano.

## Aggiunte dell'8 dicembre 2026 (provate in anteprima; vedi sotto cosa NON è provato)
- **Fonti per gli anime cercati**: AniList → (solo id positivi) MyAnimeList/Jikan → **Kitsu** (`fromKitsu`, `kitsuSearch`). L'8 dicembre AniList rispondeva «API temporarily disabled» e Jikan non rispondeva: era questo a rimandare tutti in lobby con Akame ga Kill. Gli anime trovati cercando su Kitsu hanno id `-(5e8+idKitsu)` (`isKi`). `alDownT` evita di riprovare AniList per 3 minuti dopo un errore. Da AniList ora si prendono 2 pagine (fino a 48 personaggi). Le liste salvate sul telefono per id negativi valgono solo se hanno `v:2`.
- **Errori di avvio** visibili a tutti: `st.err` (mostrato in lobby); `startGame` è un involucro con try/catch attorno a `startGame0`.
- **Annulla ultima azione (host)**: `doAct` salva una copia di `st` prima di ogni mossa di un giocatore umano (`undoStack`, max 15, solo in memoria); `undoLast()` la rimette. `gen` invalida i timer rimasti in sospeso (startBid, end, giro automatico). Le mosse dei bot non creano copie. Pulsante `.undoB` (due tocchi) accanto a «Termina l'asta», negli scambi e a fine partita.
- **Bot**: giocatori con `local:true, bot:1|2|3` (facile/medio/difficile), id che inizia per `lb`; li muove `botTick()` dentro il timer dell'host (girano, offrono, passano, usano lo skip, piazzano, votano). `botVal` = prezzo massimo in base alla potenza rispetto ai rimasti.
- **«Chi è?»** sulla scheda in asta (`openWho`, `whoHTML`): per gli anime preparati solo dati fino all'arco scelto (debutto, archi in cui è cresciuto, posizione se la potenza è visibile). NON c'è un riassunto scritto: andrebbe scritto a mano personaggio per personaggio. Per gli anime cercati: descrizione AniList con gli spoiler segnati tolti (in inglese).
- **Persone famose**: modulo in lobby (`pplHTML`, `ppl`): mestiere (`WD_JOBS`), nazione (`WD_CTRY`), periodo (`WD_PER`), quanti. Voce in `cfg.extra` con `wd:{o,c,p,k}`. `wdPeople` usa la ricerca veloce di Wikidata (`haswbstatement`, ordinata per collegamenti) e poi una sola query per nome/foto/anni; tiene prima quelli la cui descrizione contiene il mestiere.
- **Film e serie**: immagine del personaggio dalla pagina inglese di Wikipedia (`wikiCharImgs`, `pilicense=any`), foto dell'attore solo come riserva. Niente potenza per film/serie (la VS Battles Wiki dava la versione a fumetti).
- **Ruota live**: l'inseguimento si ferma quando parte il giro o cambia fase, i messaggi hanno un numero progressivo, `myDrag` si azzera a ogni ridisegno. NON riprodotto il difetto originale: correzione fatta leggendo il codice.
- Non provato: ruota live con due dispositivi veri, bot con ruoli/scambi, annulla visto da un ospite.
- **Offerte a turno** (`cfg.bidMode`: `'turn'` di base, `'free'` = chi arriva prima): `st.cur.turn` = a chi tocca; parte chi ha girato, poi in ordine di posto tra chi può ancora rilanciare (`nextTurn`, `setTurn`). A turno «Passo» vale anche a prezzo 0; col timer, tempo scaduto = passa. Con più persone sul telefono dell'host «Offri per» passa da solo a chi tocca (`updateBid`). «Tutti possono fare la prima offerta» si vede solo in modalità libera. Non provato: turni col timer acceso e con ospiti veri.
- **One Piece, aspetto prima del salto temporale**: si usa solo se l'arco scelto viene prima del ritorno del personaggio e MAI se è scelto l'ultimo arco (prima chi non aveva potenziamenti dopo il salto restava «vecchio» per sempre e il gioco li ricercava a ogni avvio). I non trovati si ricordano in `asta-premiss`.
- Il «cornuto» all'Isola degli Uomini-Pesce è **Avalo Pizarro**: nei dati debutta a Impel Down (arco 20) e si vede a Marineford (21), quindi per regola c'è. L'utente non se l'aspettava: da chiarire se vuole escludere chi si è visto solo di sfuggita.
- **REGOLA DELLE IMMAGINI (richiesta dell'utente l'8 dicembre 2026, «essenziale», vale per TUTTI gli anime)**: mostrare sempre l'aspetto più recente disponibile che NON venga dopo l'arco scelto; mai niente di dopo. Nel codice: `isLate(id,url,arc)` riconosce dal nome del file le immagini successive (`POSTG`, `POSTX` per anime con salto temporale, `LOOK` = [arco, parole] per archi/seguiti); `dbImg` non restituisce mai un'immagine «late»: usa quella «di prima» (`p:`), poi un'alternativa della pagina (`q<arco>:`), altrimenti niente (iniziale). Provato solo su One Piece (Marineford: 220 personaggi, 0 immagini post salto). Limiti noti: un'immagine senza indicazioni nel nome non si può verificare da sola; agli archi intermedi dopo il salto chi non ha potenziamenti successivi resta con l'aspetto vecchio (prudente, ma non «il più recente»): servirebbe nei dati l'arco in cui ognuno ricompare.

## Descrizione sulla scheda (8 dic, sera)
- Il pulsante «Chi è?» non c'è più (all'utente non piaceva e il testo era inutile). Ora la descrizione sta SOPRA l'immagine, in basso nella scheda, come nelle schede profilo: nascosta finché non si tocca la scheda (`.card.open`).
- I testi sono scritti a mano in `BIO[idAnime][title]`: una frase, oppure `[[arco, frase], …]` e si mostrano solo la prima frase (chi è) e l'ultima con arco <= arco scelto: corta e senza spoiler. La descrizione è nascosta: sulla scheda c'è un tondino con la «i» in basso a destra, accanto al nome (diventa una ✕ in alto a destra quando è aperta) e compare solo toccando. `bioOf(c)`, `bioHTML(c)`.
- Per ora esiste solo One Piece (355 personaggi). Gli altri 18 anime non hanno descrizione: la scheda resta senza testo. Film/serie mostrano «Interpretato da …», le persone la descrizione breve di Wikidata.
- `IMGFIX[wiki][title]='File:…'`: immagine fissata a mano quando la wiki porta all'aspetto sbagliato (Ryuma → versione zombie). Si applica all'inizio di `dbLoadImgs`.
- Nelle descrizioni i NOMI vanno sempre scritti in originale, mai tradotti (Luffy, Whitebeard, Blackbeard, Usopp, Gomu Gomu): richiesta dell'utente dell'8 dic.

## 8 dic, notte: turni, lista giocatori, descrizioni per tutti
- `forcedTurn()`: con 2 soli giocatori tutti sullo stesso telefono (host + locale/bot) le offerte sono SEMPRE a turno, anche se l'impostazione dice «libere»; in lobby l'interruttore è acceso e bloccato.
- `turnBig(p,cosa)`: fascia grande col colore del giocatore («Tocca a X · gira la ruota / rilancia o passa»), sopra la ruota e in cima al riquadro offerte. Nella lista in basso (`drawerHead`): riga evidenziata per chi tocca, «ha passato» (barrato) per chi è uscito dall'asta, «in testa» per chi guida.
- `BIO` ora copre tutti i 19 anime (1290 personaggi). Formato: `[arco, frase]` oppure `[arco, frase, 1]`: con l'1 la frase diventa il nuovo «chi è» da quell'arco (es. Aokiji «ex ammiraglio» da Punk Hazard). `bioOf` mostra l'ultimo «chi è» valido + l'ultima frase valida. Gli archi partono da 0. Nomi sempre in originale.
- Controllo descrizioni (8 dic notte): verifica automatica «nessuna descrizione nomina un personaggio che compare dopo l'arco scelto» + rilettura a mano; corrette 23 voci. L'utente le vuole perfette: ogni nuova descrizione va controllata arco per arco.
- Anime cercati (`al…`, `ki…`, `mal…`): `bioFetch(c)` scarica la scheda dalla fonte quando la carta compare, `bioClean` toglie dati tecnici e spoiler segnati, tiene le prime 1-2 frasi senza parole da spoiler (`SPOIL`), `toIt` traduce (Google, poi MyMemory, altrimenti resta inglese). Memoria in `localStorage['asta-biox']`. Qui NON c'è limite di arco: la fonte non dice in che arco succede una cosa.
- La scheda aperta resta aperta anche quando lo schermo si aggiorna (`window.__bioOpen`).
- Copertina di film e serie cercati: `wdCovers(ids)` prende l'immagine principale della pagina Wikipedia inglese (di solito la locandina), altrimenti P18; se è un logo (`tLogo`) si mostra intero su fondo chiaro. Le liste di persone restano con la lettera.
- Liste di persone: niente copertina ma simbolo del mestiere (`JOB_ICO`, `pplIcon(a)`): microfono per i cantanti ecc. Richiesta dell'utente.

## Pubblicazione (8 dic 2026)
- Richiesta dell'utente, alla lettera: «senti aggiorna il sito e basta». Pubblicato su `main` senza la prova con due telefoni (ruota condivisa, offerte a turno col timer, Annulla visto da un ospite, pausa, bot con ruoli/scambi restano NON provati con dispositivi veri). BUILD `2026-12-08t`.
- L'avviso di aggiornamento era già pubblicato dal 7 dic (`2026-12-07c`).
