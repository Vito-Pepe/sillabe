# Infrastruttura del Raspberry Pi: cosa è già occupato

Ultimo aggiornamento: 2026-12-02.

> **Per una nuova sessione di Claude (o chiunque aggiunga un progetto al Pi): leggi tutto questo file prima di scegliere porte, nomi o configurazioni.**
> Sul Pi girano già diverse app. Porte, nomi di container, reti, volumi, nomi Tailscale, percorsi pubblici e cookie elencati qui sotto **sono occupati**: non darli per liberi. In caso di dubbio non indovinare, ma chiedi all'utente di lanciare i comandi della sezione 9 e lavora sul loro output.
> Questo file può essere rimasto indietro rispetto al Pi: lo stato vero è quello che dicono quei comandi.

**Ogni sessione che aggiunge, cambia o toglie qualcosa di infrastrutturale sul Pi aggiorna questo file con una PR sulla repo `Vito-Pepe/sillabe`, nello stesso lavoro.** Come viene letto in automatico: sezione 11.

Storia e dettagli del progetto: `STATO-PROGETTO.md` (stessa repo). Link diretto a questo file: `https://raw.githubusercontent.com/Vito-Pepe/sillabe/main/INFRASTRUTTURA-PI.md`.

---

## 1. La macchina

| | |
|---|---|
| Hardware | Raspberry Pi 5, **solo Wi-Fi** (il cavo Ethernet è stato provato e poi staccato) |
| Sistema | Raspberry Pi OS Lite 64-bit (arm64): le immagini Docker devono essere multi-arch o arm64 |
| Hostname | `vito` |
| Utente | `pepe` (nel gruppo `docker`: `docker` senza `sudo`) |
| IP in LAN | **`192.168.1.22`** sul Wi-Fi (`wlan0`, fisso dal router). Rete gestita da NetworkManager con netplan (`nmcli device status`). La connessione via cavo (`eth0`, MAC `2c:cf:67:63:4f:f6`) resta configurata: se si riattacca il cavo il Pi la preferisce da solo e prende `192.168.1.20` in automatico (non prenotato nel router) |
| IP Tailscale | `100.96.58.127` |
| Tailscale | installato **sull'host** (non in un container), dispositivo `vito` |
| Docker | Docker Engine + plugin compose (`docker compose`, non `docker-compose`) |
| Limiti di memoria | **non applicati**: il kernel non ha il cgroup memory attivo, `mem_limit` nel compose dà solo un avviso |
| `/dev/shm` | in memoria, ma **i file di `pepe` spariscono quando `pepe` esce dall'ultima sessione SSH** (systemd-logind, `RemoveIPC=yes` predefinito in Debian; `pepe` non ha il «linger»). Un container con un bind mount di una cartella lì resta legato a quella cancellata anche quando viene rifatta: serve un controllo, come fa il guardiano (sezione 7) |

**Accesso:** l'utente lavora via SSH, anche da iPhone con Termius, verso `100.96.58.127` (Tailscale) o `192.168.1.22` (Wi-Fi). **Claude non può fare SSH sul Pi** da una sessione cloud: prepara i comandi e l'utente li incolla. Comandi a blocchi, uno per passaggio, con l'output atteso.

---

## 2. Porte occupate sul Pi (host)

| Porta | Interfaccia | Chi | Note |
|---|---|---|---|
| 22 | tutte | SSH | |
| 8080 | 0.0.0.0 | Sillabe (nginx) | |
| 8081 | 0.0.0.0 | Homepage (nginx) | |
| 8082 | 0.0.0.0 | Parole, app privata (Node) | |
| 8083 | 0.0.0.0 | Parole, esercizi pubblici (Node) | esce su Internet dal funnel di `parole-esercizi` |
| 8084 | 127.0.0.1 | Homepage, servizio `giochi` (link pubblici) | esce su Internet dal funnel, percorso `/g/` |
| 8085 | 0.0.0.0 | Chess (`chess-web`) | |
| 8086 | 127.0.0.1 | Minigiochi, servizio `giochi` (link pubblici) | esce su Internet dal funnel, percorso `/m/` |
| 8087 | 0.0.0.0 | Minigiochi (nginx) | |
| 8088 | 0.0.0.0 | onlineEmu (RomM, giochi retro) | |
| 8089 | 0.0.0.0 | Impostore (nginx) | |
| 8090 | 0.0.0.0 | Impasti e ImpastiPLUS, repo `pizzapp` (Node) | |
| 8091 | 127.0.0.1 | Infernotuffatori (Node) | solo per le prove dal Pi: l'ingresso HTTPS arriva all'app dalla rete Docker `ingresso-infernotuffatori` (sezione 5) |
| 8092 | 127.0.0.1 | LogoApp (Node) | solo per l'ingresso HTTPS (dispositivo `logoapp` di `ingressi-https`): l'app si apre solo dalla tailnet, niente LAN |
| 8093 | 127.0.0.1 | Guardiano, pagina di stato (Node) | solo per l'ingresso HTTPS (dispositivo `guardiano` di `ingressi-https`): solo tailnet, niente LAN |
| 8094 | 127.0.0.1 | LogoApp **collaudo** (Node) | dal 2026-11-10: le modifiche di LogoApp si provano qui prima della produzione; solo per l'ingresso HTTPS (dispositivo `logoapp-collaudo` di `ingressi-https`), solo tailnet |
| 8095 | 0.0.0.0 | Morse (nginx) | dal 2026-11-20: tasto del telegrafo e traduttore, pagina statica |
| 8096 | 0.0.0.0 | Selvaggi Esterni, repo `selvaggiesterni` (Node) | dal 2026-11-27: copia privata della wiki di Outer Wilds. Aperta alla LAN; l'ingresso HTTPS (condivisibile) arriva all'app dalla rete Docker `ingresso-selvaggiesterni` (sezione 5) |
| 8097 | 127.0.0.1 | Albero di Natale, repo `natale` (nginx) | dal 2026-12-01: CAA «Decoriamo l'albero» con i pittogrammi ARASAAC; solo per l'ingresso HTTPS (dispositivo `natale` di `ingressi-https`), solo tailnet, niente LAN |
| 8098 | 0.0.0.0 | Appartamento in 3D, repo `appartamento` (nginx) | dal 2026-12-02: la casa della planimetria in 3D (three.js), pagina statica; aperta alla LAN, in https dal dispositivo `appartamento` di `ingressi-https` |
| 8765 | 0.0.0.0 | Meteo | repo `meteo`, cartella `~/parole/meteo` (aperta anche alla LAN: sezione 10) |
| 41641/udp | tutte | Tailscale dell'host | i container Tailscale usano `--port=0` (porta UDP casuale) |

Porte **interne** ai container, non pubblicate sull'host: `3000` e `3001` dei servizi Node, `8000` di `chess-stockfish`, `3306` di `onlineemu-db-1` (MariaDB), `6379` di Valkey dentro `onlineemu-romm-1`. Dentro un container nuovo si può usare qualsiasi porta; conta solo quella pubblicata sull'host.

**Prima porta libera consigliata per un'app nuova: 8099**, poi 8100, ... Verificare sempre prima (sezione 9).

**Regola:** pubblica su `0.0.0.0` solo ciò che deve essere raggiungibile dalla LAN; ciò che serve solo a un proxy sul Pi (Tailscale, funnel) va su `127.0.0.1:<porta>`.

---

## 3. App, repo, cartelle e indirizzi

Tutte le repo sono su GitHub sotto `Vito-Pepe`, clonate in `~/<nome>` sul Pi (tranne Meteo, in `~/parole/meteo`), che segue `main`. Sono **pubbliche**, tranne **`logoapp` e `infernotuffatori`, private dal 2026-11-02**, e **`appartamento`, privata dalla nascita (2026-12-02: c'è la pianta di casa)**: il Pi le scarica con una deploy key (sezione 7).

| App | Repo | Cartella sul Pi | Progetto compose | LAN | Tailnet (HTTPS, senza porta) |
|---|---|---|---|---|---|
| Homepage (+ sezione Giochi) | `homepage` | `~/homepage` | `homepage` | `http://192.168.1.22:8081` | `https://vito.<tailnet>.ts.net` |
| Sillabe | `sillabe` | `~/sillabe` | `sillabe` | `:8080` | `https://sillabe.<tailnet>.ts.net` |
| Parole | `parole` | `~/parole` | `parole` | `:8082` | `https://parole.<tailnet>.ts.net` |
| Chess | `Chess` | `~/Chess` | `chess` | `:8085` | `https://chess.<tailnet>.ts.net` |
| Minigiochi | `minigiochi` | `~/minigiochi` | `minigiochi` | `:8087` | `https://minigiochi.<tailnet>.ts.net` |
| onlineEmu (giochi retro, RomM) | `onlineEmu` | `~/onlineEmu` | `onlineemu` | `:8088` | `https://retro.<tailnet>.ts.net` |
| Impostore (gioco) | `impostore` | `~/impostore` | `impostore` | `:8089` | `https://impostore.<tailnet>.ts.net` |
| Impasti e ImpastiPLUS (impasti per la pizza, pagina di scelta in `/`) | `pizzapp` | `~/pizzapp` | `pizzapp` | `:8090` | `https://pizzapp.<tailnet>.ts.net` |
| Infernotuffatori (build di Helldivers 2, **condivisa con un amico**, repo **privata**) | `infernotuffatori` | `~/infernotuffatori` | `infernotuffatori` | – (solo `127.0.0.1`) | `https://infernotuffatori.<tailnet>.ts.net` |
| LogoApp (giochi logopedici, **solo tailnet**, repo **privata**; uso non commerciale: pittogrammi ARASAAC) | `logoapp` | `~/logoapp` | `logoapp` | – (solo `127.0.0.1`) | `https://logoapp.<tailnet>.ts.net` |
| LogoApp **collaudo** (stessa repo, branch **`collaudo`**: le modifiche si provano qui prima della produzione) | `logoapp` | `~/logoapp-collaudo` | `logoapp-collaudo` | – (solo `127.0.0.1`) | `https://logoapp-collaudo.<tailnet>.ts.net` |
| Morse (tasto del telegrafo con l'albero delle lettere, traduttore italiano ↔ morse) | `morse` | `~/morse` | `morse` | `:8095` | `https://morse.<tailnet>.ts.net` |
| Selvaggi Esterni (copia privata della wiki di Outer Wilds, aggiornata ogni giorno, **da condividere** con chi è fuori dalla tailnet; **niente funnel**: le immagini sono schermate del gioco) | `selvaggiesterni` | `~/selvaggiesterni` | `selvaggiesterni` | `:8096` | `https://selvaggiesterni.<tailnet>.ts.net` |
| Albero di Natale («Decoriamo l'albero», CAA con i pittogrammi ARASAAC, **solo tailnet**; uso non commerciale. Funziona anche senza rete dalla schermata Home) | `natale` | `~/natale` | `natale` | – (solo `127.0.0.1`) | `https://natale.<tailnet>.ts.net` |
| Appartamento in 3D (la casa della planimetria «layout arredi sol. 02», da girare a piedi o dall'alto; funziona anche senza rete dalla schermata Home; repo **privata**) | `appartamento` | `~/appartamento` | `appartamento` | `:8098` | `https://appartamento.<tailnet>.ts.net` |
| Meteo | `meteo` | `~/parole/meteo` (dentro la clone di Parole, sezione 10) | `meteo` | `:8765` | `https://meteo.<tailnet>.ts.net` |
| Ingressi HTTPS | `ingressi-https` | `~/ingressi-https` | `ingressi-https` | – | (crea gli indirizzi qui sopra) |
| Guardiano (tiene accese le app: riavvia i container fermi o bloccati; pagina di stato con log e pulsanti; sezione 7) | `guardiano` | `~/guardiano` | `guardiano` (solo la pagina: lo script gira dal cron) | – (solo `127.0.0.1`) | `https://guardiano.<tailnet>.ts.net` |

`<tailnet>` è il nome della tailnet dell'utente (si legge con `tailscale status` o nel pannello Tailscale). Gli indirizzi `http://vito:<porta>` (nome breve) funzionano dalla tailnet come riserva.

**Il nome della cartella decide il nome del progetto compose**, e quindi i nomi di container (`<progetto>-<servizio>-1`), reti (`<progetto>_default`) e volumi (`<progetto>_<volume>`). Un progetto nuovo deve avere una cartella con un nome **non** in questa tabella, altrimenti `docker compose` lo mescola con quello esistente.

### Container in esecuzione

```
sillabe-sillabe-1
homepage-homepage-1, homepage-giochi-1
parole-parole-1, parole-tailscale-public-1
chess-web-1, chess-stockfish-1
minigiochi-minigiochi-1, minigiochi-giochi-1
onlineemu-romm-1, onlineemu-db-1
impostore-impostore-1
morse-morse-1
natale-natale-1
appartamento-appartamento-1
selvaggiesterni-selvaggiesterni-1
pizzapp-pizzapp-1
infernotuffatori-infernotuffatori-1
logoapp-logoapp-1
logoapp-collaudo-logoapp-1
guardiano-web-1
meteo (nome fisso: container_name nel compose)
ingressi-https-{sillabe,parole,minigiochi,chess,meteo,retro,impostore,pizzapp,logoapp,logoapp-collaudo,morse,natale,appartamento,selvaggiesterni,guardiano,infernotuffatori}-1
```

---

## 4. Tailscale

### Dispositivi (nomi già presi nella tailnet)

| Nome | Cos'è | Cosa espone |
|---|---|---|
| `vito` | il Pi (Tailscale sull'host) | `tailscale serve` **solo** `443 -> http://127.0.0.1:8081` (homepage). Niente funnel |
| `parole-esercizi` | container `parole-tailscale-public-1` (repo parole) | **funnel su Internet**, vedi sotto |
| `sillabe`, `parole`, `minigiochi`, `chess`, `meteo`, `retro`, `impostore`, `pizzapp`, `logoapp`, `logoapp-collaudo`, `morse`, `natale`, `appartamento`, `guardiano` | container di `ingressi-https` (`network_mode: host`) | solo tailnet, `443 -> 127.0.0.1:<porta dell'app>`. **`guardiano` mai condiviso**: dai suoi pulsanti si fermano e riavviano i container |
| `infernotuffatori` | container di `ingressi-https` con **rete sua** (`ingresso-infernotuffatori`, niente `network_mode: host`) | **condiviso con un amico** (Machines → Share); `443 -> http://infernotuffatori-app:3000`. L'app riconosce chi entra dalle intestazioni `Tailscale-User-*` di `tailscale serve` |
| `selvaggiesterni` | container di `ingressi-https` con **rete sua** (`ingresso-selvaggiesterni`, niente `network_mode: host`) | **da condividere** (Machines → Share) con chi è fuori dalla tailnet; `443 -> http://selvaggiesterni-app:3000`. L'app non usa l'identità di Tailscale: è una wiki da leggere |

Un nome nuovo (es. `nuovaapp`) non deve coincidere con questi; se è già preso Tailscale aggiunge un numero (`parole-1`), da evitare.

### Regole importanti

- **Non lanciare `tailscale serve` sull'host per una nuova app.** Un `tailscale serve --https=<porta>` su una porta già usata **sostituisce** la regola esistente: è già successo che la homepage sparisse dalla 443. Il modo giusto per dare a un'app un indirizzo HTTPS senza porta è la repo `ingressi-https` (sezione 8).
- Le vecchie regole `8443` (Meteo) e `10000` (Sillabe) sull'host sono state sostituite da `ingressi-https` e vanno spente o sono già spente: `tailscale serve status` deve mostrare solo la 443.
- I container Tailscale girano in **modalità utente** (`TS_USERSPACE=true`) con `network_mode: host` e `TS_TAILSCALED_EXTRA_ARGS=--port=0`, per non scontrarsi con il Tailscale dell'host. Identità nel volume: la auth key serve solo al primo avvio, poi si toglie dal `.env` e si revoca. Su ogni nuovo dispositivo: **Disable key expiry** nel pannello.
- **Mai condividere (Machines → Share) un dispositivo in `network_mode: host`.** In modalità utente Tailscale gira ogni connessione all'IP del dispositivo, su una porta che `serve` non gestisce, a `127.0.0.1:<stessa porta>` (`wgengine/netstack` di Tailscale), e con `network_mode: host` quel `127.0.0.1` è il Pi. Da ognuno di quei dispositivi si arriva quindi a **tutte** le porte del Pi: SSH, ogni app, anche quelle solo su `127.0.0.1` (e Parole ha il login disattivato). Per i propri dispositivi non cambia niente; per chi riceve una condivisione sì. Un dispositivo da condividere ha una rete Docker sua insieme solo all'app, come `infernotuffatori` e `selvaggiesterni` (README di `ingressi-https`, sezione "Dispositivi da condividere").
- **`;` nelle query vietato** (non codificato): `tailscale serve` usa il proxy di Go, che toglie dalla query i parametri con un `;`, quindi all'app arriva la richiesta senza quel parametro. Nelle pagine codificare i valori con `encodeURIComponent` (`;` → `%3B`). È successo il 2026-10-30 con la mappa del meteo ("Servono da 1 a 100 punti validi").
- **HSTS vietato** su questi nomi: un header `Strict-Transport-Security` vale per tutto il nome host, porte comprese, e rompe le app in http. Il lato pubblico di Parole manda `max-age=0` apposta.
- iPhone con **Relay privato di iCloud**: può non risolvere i nomi `*.ts.net`. Riserva: `http://vito:<porta>`.

### Ingresso pubblico (Internet): `parole-esercizi`

Unico punto esposto su Internet. Funnel sulla 443, configurato in `parole/tailscale/serve.json`:

| Percorso | Va a | Cosa |
|---|---|---|
| `/` (tutto il resto) | `127.0.0.1:8083` | esercizi pubblici di Parole (`/e/<codice>`, `/api/e/...`, `/img/...`) |
| `/g/` | `127.0.0.1:8084` | gruppi di giochi della homepage |
| `/m/` | `127.0.0.1:8086` | gruppi di Minigiochi |

Percorsi **occupati**: `/`, `/e/`, `/api/`, `/img/`, `/g/`, `/m/`. Una nuova parte pubblica prende un prefisso nuovo (es. `/x/`), aggiunto a `serve.json` della repo parole. Il file è montato come file singolo e letto all'avvio: dopo il merge serve `cd ~/parole && docker compose up -d --force-recreate tailscale-public`.

Tutto ciò che è pubblico deve: rispondere solo a codici casuali (≥128 bit), non avere login né scritture, non avere elenchi, mandare `X-Robots-Tag: noindex`, `Referrer-Policy: no-referrer`, mai HSTS. Nessun dato personale dei pazienti.

---

## 5. Reti Docker e firewall

Le app con una parte pubblica stanno su reti con **bridge dal nome fisso**, isolate da regole iptables (catene `DOCKER-USER` e `INPUT`): nessuna connessione nuova dal container verso LAN, tailnet, Internet o il Pi stesso. Restano le risposte alle richieste in arrivo e il traffico tra container dello stesso bridge.

| Bridge | Rete compose | Repo | Script (`/usr/local/sbin/`) | Servizio systemd |
|---|---|---|---|---|
| `br-parole` | `parole-net` | parole | `parole-firewall.sh` | `parole-firewall.service` |
| `br-giochi` | `giochi-net` | homepage | `giochi-firewall.sh` | `giochi-firewall.service` |
| `br-minigiochi` | `giochi-net` | minigiochi | `minigiochi-firewall.sh` | `minigiochi-firewall.service` |

Gli altri progetti (sillabe, chess, onlineemu, impostore, morse, natale, appartamento, selvaggiesterni, pizzapp, infernotuffatori, meteo, logoapp, logoapp-collaudo) usano la rete predefinita del loro progetto. Morse, l'albero di Natale (`natale`) e l'appartamento in 3D (`appartamento`) sono pagine statiche: non escono su Internet e non ricevono niente da Internet (l'appartamento scarica three.js ed esbuild da `registry.npmjs.org` solo quando si costruisce l'immagine, nel primo stadio del `Dockerfile`). Selvaggi Esterni esce su Internet una volta al giorno (e con il pulsante «Aggiorna adesso», al massimo ogni 10 minuti) per leggere la wiki di Outer Wilds (`outerwilds.fandom.com`) e le sue immagini (`static.wikia.nocookie.net`, una ogni 2 secondi); solo letture, non riceve niente da Internet. **Dal Pi `static.wikia.nocookie.net` passa da Cloudflare, che lo blocca** (403 «Just a moment...», verifica da browser, anche con `curl`; dal 2026-11-27): l'app non lo aggira, si ferma alla prima risposta 403 e riprova solo con una richiesta dopo 1 ora, poi 2, 4, 8, fino a 12 ore. Intanto le immagini che mancano le carica il browser di chi guarda direttamente da Fandom (unica origine esterna nella sua CSP). Il **collaudo di LogoApp** esce su Internet solo verso `api.github.com`, quando si tocca «Porta in produzione» o si apre la sua pagina «Collaudo» (con il token del suo `.env`, sezione 7); non riceve niente da Internet. Impasti (`pizzapp`) esce su Internet solo per leggere le farine dal codice a barre su `world.openfoodfacts.org`; non riceve niente da Internet. Infernotuffatori esce su Internet una volta al giorno per aggiornare il catalogo dalla wiki di Helldivers 2 (`helldivers.wiki.gg`) e le icone degli stratagemmi e i nomi dei pianeti (`raw.githubusercontent.com`), e ogni 30 minuti per il Major Order dall'API del gioco (`api.live.prod.thehelldiversgame.com`, senza account); solo letture, non riceve niente da Internet. Meteo esce su Internet per le previsioni (`api.open-meteo.com`, `geocoding-api.open-meteo.com`), il nome dei luoghi (`nominatim.openstreetmap.org`) e, dal 2026-10-30, le mappe della scheda Mappa (`tile.openstreetmap.org`, scaricate dal server con cache in memoria); solo letture, non riceve niente da Internet.

| Rete | Chi la crea | Chi la usa | A cosa serve |
|---|---|---|---|
| `ingresso-infernotuffatori` | `ingressi-https` (servizio `infernotuffatori`, nome fisso, bridge e sottorete automatici) | `infernotuffatori` (`external: true`, alias `infernotuffatori-app`) | l'ingresso HTTPS condiviso con l'amico arriva all'app senza usare la rete del Pi (sezione 4). Va creata prima di avviare l'app |
| `ingresso-selvaggiesterni` | `ingressi-https` (servizio `selvaggiesterni`, nome fisso, bridge e sottorete automatici) | `selvaggiesterni` (`external: true`, alias `selvaggiesterni-app`) | come sopra, per l'ingresso condivisibile di Selvaggi Esterni. Va creata prima di avviare l'app |

Le sottoreti le assegna Docker in automatico (`172.x`): **non fissare sottoreti a mano**, si rischia di scontrarsi con quelle esistenti.

Per un'app nuova con una parte pubblica: copiare lo schema di `minigiochi/firewall/`, con un bridge nuovo (nome di **massimo 15 caratteri**, non in tabella) e script e servizio con nomi nuovi. Verifica: `docker compose exec <servizio> wget -q -T 3 -O /dev/null http://192.168.1.1 && echo RAGGIUNTO || echo BLOCCATO` deve dire `BLOCCATO`. Le regole valgono per nome di bridge: per servizi su `network_mode: host` (container Tailscale) non si applicano.

---

## 6. Volumi Docker (dati da non perdere)

| Volume | Contenuto |
|---|---|
| `parole_parole-data` | parole, foto, esercizi, gruppi, impostazioni di Parole |
| `parole_tailscale-public-state` | identità del dispositivo `parole-esercizi` |
| `homepage_giochi-caricati`, `homepage_giochi-stato` | giochi caricati e gruppi della homepage |
| `minigiochi_giochi-caricati`, `minigiochi_giochi-stato` | giochi caricati e gruppi di Minigiochi |
| `onlineemu_db-data` | database di RomM (onlineEmu): libreria, utenti, salvataggi registrati |
| `onlineemu_cache` | cache di RomM, si può ricreare |
| cartella `~/onlineEmu/dati/` (bind mount, non un volume) | giochi, BIOS, salvataggi, copertine di onlineEmu: da includere nei backup |
| `pizzapp_dati` | ricette di Impasti e ImpastiPLUS, farine, lievito madre e impostazioni (`impasti.json`), con una copia al giorno in `backup/` (ultime 14); foto delle ricette di ImpastiPLUS in `foto/` (non sono in `impasti.json`: per salvarle serve il backup con tar del volume) |
| `infernotuffatori_dati` | build di Infernotuffatori (`build.json`, con una copia al giorno in `backup/`, ultime 14), catalogo aggiornato dalla wiki con le icone (`catalogo/`), ordini di gioco con il loro storico (`ordini/`) e classifica del gioco Codici a raffica (`classifica.json`, i 10 migliori, con nome e login Tailscale di chi ha giocato) |
| `selvaggiesterni_dati` | copia della wiki di Outer Wilds (`copia/wiki.json`), immagini scaricate (`copia/immagini/`, circa 65 MB), novità e stato degli aggiornamenti. Si può perdere: il server riscarica tutto da solo (i testi in qualche minuto, le immagini in una ventina di minuti) |
| `ingressi-https_<app>-state` (16) | identità dei dispositivi Tailscale per app |
| `logoapp_dati` | parole caricate nella Libreria di LogoApp, con le immagini dentro `logoapp.json`, e correzioni alle parole incluse; una copia al giorno in `backup/` (ultime 14); dal 2026-11-07 il codice delle ultime 50 stampe in `stampe/` (pagine HTML, si possono perdere); dal 2026-11-10 le registrazioni con la voce dell'utente (parole e sillabe) in `audio/` (un file WAV per registrazione, `logoapp.json` ne tiene l'elenco), e nella copia del giorno anche `backup/audio-<giorno>/` (hard link agli stessi file: non occupano spazio doppio; ultime 14). Quello che succede nell'app (parole, partite con le parole in gioco, stampe) va nei log del container: `docker logs logoapp-logoapp-1` o la pagina del guardiano. Dal 2026-11-10 è montato **in sola lettura** anche nel collaudo (`/produzione` di `logoapp-collaudo-logoapp-1`), per «Ricopia i dati di produzione»: il collaudo non lo può cambiare |
| `logoapp-collaudo_dati` | dati della LogoApp di **collaudo**, stesso formato di `logoapp_dati` (copia del giorno, stampe, registrazioni): prove, si possono perdere; si rifanno con «Ricopia i dati di produzione» |
| volumi di Chess | non gestiti qui (Meteo non ne ha: tiene solo una cache in memoria) |

Mai `docker compose down -v` né `docker volume prune` su questo Pi. Gli `update.sh` fanno solo `docker image prune -f` (immagini, non volumi).

---

## 7. Aggiornamenti automatici e flusso di lavoro

- Il Pi segue **`main`** in tutte le repo. **Eccezione, LogoApp** (dal 2026-11-10): la produzione `~/logoapp` segue `main`, il **collaudo** `~/logoapp-collaudo` segue `collaudo` (branch predefinito della repo). Le PR di LogoApp vanno verso `collaudo` (le unisce Claude, scelta dell'utente); `main` si muove solo con «Porta in produzione» nella pagina «Collaudo», che lo sposta in avanti al commit provato con un **token fine-grained** di GitHub (solo repo `logoapp`, «Contents: Read and write») in `~/logoapp-collaudo/.env`. La produzione non ha token. Il collaudo è una seconda clone della stessa repo con la stessa deploy key (host `github-logoapp`), e il suo `.env` dice anche `COMPOSE_FILE=docker-compose.yml:docker-compose.collaudo.yml` e `PORTA=8094`. Si lavora su un branch, si apre una PR verso `main`, l'utente la unisce su GitHub con **"Create a merge commit"** e **non cancella il branch**. Quando chiedi di unire una PR, dai il **link diretto** e verifica prima che sia ancora aperta.
- Ogni repo ha un `update.sh`: `git fetch`, e solo se ci sono commit nuovi `git pull --ff-only` + `docker compose up -d --build` (+ `docker image prune -f`). Gira da cron ogni 5 minuti, **senza `sudo`** (con sudo `.git` diventa di root e i pull si rompono).
- **Repo privata** (oggi `logoapp`, `infernotuffatori` e `appartamento`): senza credenziali `git fetch` fallisce e il cron smette di aggiornare senza avvisare. Il Pi la scarica con una **deploy key** di sola lettura, una per repo (GitHub non accetta la stessa chiave su due repo):
  - chiave `~/.ssh/<nome>_deploy` (ed25519, senza passphrase), aggiunta in repo → Settings → Deploy keys **senza** «Allow write access»;
  - in `~/.ssh/config` un nome host proprio della repo, così le altre restano su https senza chiave:

    ```
    Host github-logoapp
        HostName github.com
        User git
        IdentityFile ~/.ssh/logoapp_deploy
        IdentitiesOnly yes
    ```
  - remote della clone: `git@github-<nome>:Vito-Pepe/<nome>.git` (`git -C ~/<nome> remote -v` per controllare);
  - la prima connessione va fatta a mano (`ssh -T github-<nome>`) per accettare l'impronta di GitHub, che il cron non può confermare: ed25519 `SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU`, ora in `~/.ssh/known_hosts`. Risposta attesa: `Hi Vito-Pepe/<nome>! You've successfully authenticated…`;
  - in uso: `logoapp` (`~/.ssh/logoapp_deploy`, host `github-logoapp`), `infernotuffatori` (`~/.ssh/infernotuffatori_deploy`, host `github-infernotuffatori`) e `appartamento` (`~/.ssh/appartamento_deploy`, host `github-appartamento`), tutte con deploy key «Raspberry Pi».
- Crontab dell'utente `pepe` (le due righe di `ingressi-https` vanno aggiunte a mano dopo l'installazione: controllare con `crontab -l`):

  ```
  */5 * * * * cd /home/pepe/sillabe && ./update.sh >> /home/pepe/sillabe/update.log 2>&1
  */5 * * * * cd /home/pepe/homepage && ./update.sh >> /home/pepe/homepage/update.log 2>&1
  */5 * * * * cd /home/pepe/parole && ./update.sh >> /home/pepe/parole/update.log 2>&1
  30 4 * * 1 cd /home/pepe/parole && docker compose pull -q --ignore-buildable && docker compose build --pull -q && docker compose up -d >> /home/pepe/parole/update.log 2>&1
  */5 * * * * cd /home/pepe/Chess && ./update.sh >> /home/pepe/Chess/update.log 2>&1
  */5 * * * * cd /home/pepe/minigiochi && ./update.sh >> /home/pepe/minigiochi/update.log 2>&1
  */5 * * * * cd /home/pepe/ingressi-https && ./update.sh >> /home/pepe/ingressi-https/update.log 2>&1
  */5 * * * * cd /home/pepe/onlineEmu && ./update.sh >> /home/pepe/onlineEmu/update.log 2>&1
  */5 * * * * cd /home/pepe/impostore && ./update.sh >> /home/pepe/impostore/update.log 2>&1
  */5 * * * * cd /home/pepe/morse && ./update.sh >> /home/pepe/morse/update.log 2>&1
  */5 * * * * cd /home/pepe/natale && ./update.sh >> /home/pepe/natale/update.log 2>&1
  */5 * * * * cd /home/pepe/appartamento && ./update.sh >> /home/pepe/appartamento/update.log 2>&1
  */5 * * * * cd /home/pepe/selvaggiesterni && ./update.sh >> /home/pepe/selvaggiesterni/update.log 2>&1
  */5 * * * * cd /home/pepe/pizzapp && ./update.sh >> /home/pepe/pizzapp/update.log 2>&1
  */5 * * * * cd /home/pepe/infernotuffatori && ./update.sh >> /home/pepe/infernotuffatori/update.log 2>&1
  */5 * * * * cd /home/pepe/parole/meteo && ./update.sh >> /home/pepe/parole/meteo/update.log 2>&1
  */5 * * * * cd /home/pepe/logoapp && ./update.sh >> /home/pepe/logoapp/update.log 2>&1
  */5 * * * * cd /home/pepe/logoapp-collaudo && ./update.sh >> /home/pepe/logoapp-collaudo/update.log 2>&1
  45 4 * * 1 cd /home/pepe/ingressi-https && docker compose pull -q && docker compose up -d >> /home/pepe/ingressi-https/update.log 2>&1
  */5 * * * * cd /home/pepe/guardiano && ./update.sh >> /home/pepe/guardiano/update.log 2>&1
  2-59/5 * * * * cd /home/pepe/guardiano && ./guardiano.sh >> /home/pepe/guardiano/guardiano.log 2>&1
  * * * * * cd /home/pepe/guardiano && ./guardiano.sh pagina >> /home/pepe/guardiano/guardiano.log 2>&1
  ```

  Gli orari settimanali già usati: lunedì 4:30 e 4:45. Per un job settimanale nuovo scegliere un altro orario.
- **Guardiano** (repo `guardiano`, cartella `~/guardiano`, dal 2026-11-07): `guardiano.sh` gira dal cron ai minuti 2, 7, 12… (sfasato rispetto agli `update.sh`) e, per ogni cartella del suo `app.conf`, avvia con `docker compose up -d` i servizi fermi o spariti e fa `docker restart` dei container `unhealthy` (Docker li segna ma non li riavvia). Al massimo 3 interventi in un'ora per app; salta il giro mentre un `update.sh` o un build/pull di compose è in corso; scrive in `~/guardiano/guardiano.log` solo quando interviene o qualcosa cambia. Niente sudo. `update.sh` fa `git pull` e ricostruisce la pagina di stato (sotto).
  - **Per fermare un'app apposta** (`docker compose stop`/`down`, manutenzione): prima `~/guardiano/guardiano.sh pausa <app>` (o `pausa tutto`), poi `riprendi <app>`. Altrimenti entro 5 minuti il guardiano la riaccende. `<app>` è l'ultima parte della cartella (`logoapp`, `meteo`, `Chess`…).
  - Riepilogo per app e container: `~/guardiano/guardiano.sh stato`. Cosa farebbe adesso, senza toccare niente: `~/guardiano/guardiano.sh prova`.
  - **Pagina di stato** (dal 2026-11-07): `https://guardiano.<tailnet>.ts.net`, riquadro «Guardiano» della homepage in https. Container `guardiano-web-1` (Node, `127.0.0.1:8093`), **senza accesso a Docker**. Ogni minuto `guardiano.sh pagina` (cron) scrive una fotografia di stato e ultime 200 righe di log di ogni container in `/dev/shm/guardiano` (in memoria, non sulla SD; il container la legge in sola lettura). Poi resta in ascolto dei pulsanti **Riavvia / Ferma / Avvia**: la pagina lascia una richiesta in `/dev/shm/guardiano-richieste` (l'unica cartella in cui il container scrive, `chmod 777`); il guardiano la ricontrolla (app e container di `app.conf`, azione ammessa, al massimo 30 all'ora), la esegue e la scrive nel registro. **Ferma** mette anche l'app in pausa (riga `pagina<TAB><container>` in `~/guardiano/pausa/<app>`), così il giro non la riaccende; **Avvia** la toglie. La pagina non può fermare `guardiano-web-1` né `ingressi-https-guardiano-1`. Le due cartelle in `/dev/shm` spariscono a ogni riavvio del Pi: le ricrea `guardiano.sh pagina` entro un minuto, e il container (montate con `create_host_path: false`, così Docker non le crea di root) riparte al giro successivo del guardiano. Spariscono anche **quando `pepe` esce dall'ultima sessione SSH** (systemd-logind, sezione 1): `guardiano.sh pagina` le ricrea e, se il container è rimasto legato a quelle cancellate (inode diversi), lo riavvia entro un minuto o due; nel registro «la pagina vedeva cartelle vecchie di /dev/shm».
  - Si accorge di un'app **bloccata** (accesa ma che non risponde) solo se il container ha un `healthcheck` (nel compose o nel `Dockerfile`). Dal 2026-11-07 ce l'hanno **tutti i container delle app**; lo stato si legge in `docker ps` (`healthy`, `unhealthy`, `health: starting`). Ogni controllo è una richiesta leggera fatta dentro il container verso la sua porta interna: niente login, niente scritture, niente Internet. Dopo 3 errori di fila il container diventa `unhealthy`:
    - nginx (`sillabe-sillabe-1`, `homepage-homepage-1`, `chess-web-1`, `minigiochi-minigiochi-1`, `impostore-impostore-1`, `morse-morse-1`): `wget` di `http://127.0.0.1/`, ogni 60 s (compose);
    - `natale-natale-1` e `appartamento-appartamento-1` (nginx **senza root**, porta interna 8080, container in sola lettura): `wget` di `http://127.0.0.1:8080/`, ogni 60 s (compose);
    - `homepage-giochi-1` e `minigiochi-giochi-1`: `wget` di `http://127.0.0.1:3000/giochi/api/session` e `…:3000/api/session`, ogni 60 s (compose);
    - `chess-stockfish-1`: `GET http://127.0.0.1:8000/api/health` con Python (l'immagine `python:slim` non ha `wget`), ogni 60 s (compose);
    - `onlineemu-romm-1`: `wget` di `http://127.0.0.1:8080/api/heartbeat`, ogni 60 s, timeout 10 s; nei primi 5 minuti dopo l'avvio gli errori non contano, perché dopo un aggiornamento RomM migra il database (compose). `onlineemu-db-1`: `healthcheck.sh` di MariaDB, ogni 10 s (compose);
    - `pizzapp-pizzapp-1`, `infernotuffatori-infernotuffatori-1`, `selvaggiesterni-selvaggiesterni-1`, `logoapp-logoapp-1`, `logoapp-collaudo-logoapp-1`: `wget` di `http://127.0.0.1:3000/api/salute`, ogni 60 s (compose);
    - `parole-parole-1`: `wget` di `http://127.0.0.1:3000/`, ogni 30 s (`Dockerfile`); `meteo`: `wget` di `http://127.0.0.1:8765/healthz`, ogni 60 s (`Dockerfile`);
    - **senza healthcheck, apposta**: i container Tailscale (`ingressi-https-*-1` e `parole-tailscale-public-1`). Reggono gli indirizzi HTTPS e il funnel, quasi tutti in `network_mode: host`: un controllo sbagliato li farebbe riavviare a vuoto e cadere gli indirizzi. Il guardiano li riaccende solo se si fermano.
- Segreti (password, auth key) solo nel `.env` della repo sul Pi, **mai su git** (`.env` è in `.gitignore`). Per inserirli senza lasciarli nella cronologia: riga che inizia con uno spazio, ` read -rsp "Password: " P && echo "NOME=$P" >> .env && unset P && echo`.
- **Claude non può creare repo su GitHub** (errore 403): l'utente la crea a mano (Public, con "Add a README file" per avere `main`), poi Claude la collega con accesso in scrittura.
- Un file montato singolarmente (`./file:/percorso`) non vede gli aggiornamenti di `git pull`: montare la cartella, o ricreare il container (`--force-recreate`).

---

## 8. Checklist per un progetto nuovo

1. **Nome**: repo, cartella sul Pi e progetto compose con un nome nuovo (non in sezione 3).
2. **Porta**: la prima libera indicata in sezione 2 (oggi 8099), dopo averla verificata con `ss -ltn` (sezione 9). Pubblicare `"<porta>:<porta interna>"`, oppure `"127.0.0.1:<porta>:..."` se serve solo a un proxy.
3. **Immagini**: multi-arch o arm64 (es. `nginx:alpine`, `node:22-alpine`).
4. **Sicurezza** (come le altre app): `read_only: true` dove possibile, `cap_drop: [ALL]`, `security_opt: [no-new-privileges:true]`, `pids_limit`, `restart: unless-stopped`, e un `healthcheck` (come le altre app: richiesta leggera alla porta interna, senza login né scritture, elenco in sezione 7), così il guardiano la riavvia se si blocca. Se ha una parte pubblica: bridge con nome fisso e firewall come in sezione 5.
5. **Cookie**: i cookie del browser **non distinguono le porte**, quindi le app su `vito:<porta>` condividono i cookie. Nomi già usati: `s` (Parole, Path `/`), `giochi` (homepage, Path `/giochi/`), `minigiochi` (Minigiochi, Path `/api/`), `romm_session` e `romm_csrftoken` (onlineEmu, Path `/`). Usare un nome nuovo e specifico (es. `nomeapp_sess`).
6. **File statici**: dare nomi propri a CSS e JS (es. `nomeapp.css`), non `style.css` o `app.js`: Sillabe mette in cache CSS e JS per un giorno, e app sullo stesso nome host possono prendersi lo stile a vicenda.
7. **`update.sh`**: copiarlo da `homepage` o `minigiochi`, e aggiungere la riga di cron (sezione 7). Aggiungere la cartella anche ad `app.conf` della repo `guardiano`, con una PR: altrimenti il guardiano non la tiene accesa (e nel suo registro la segnala come "progetto compose che non controllo").
8. **HTTPS senza porta**: nella repo `ingressi-https` aggiungere `serve/<nome>.json` (copiandone uno e cambiando la porta) e un servizio nel compose con `TS_HOSTNAME: <nome>` e il suo volume. Al primo avvio serve una auth key (Reusable o monouso, non Ephemeral), poi Disable key expiry e revoca della chiave. **Mai** `tailscale serve` sull'host. Se il dispositivo andrà condiviso con qualcuno fuori dalla tailnet: rete sua, non `network_mode: host` (sezione 4).
9. **Homepage**: una riga in `homepage/app/apps.js` con `lanPort` e `tsHost: "<nome>"`.
10. **Parte pubblica** (se serve): prefisso nuovo in `parole/tailscale/serve.json` verso `127.0.0.1:<porta>`, poi ricreare `tailscale-public` (sezione 4).
11. **`CLAUDE.md`** nella repo nuova, copiato da una delle repo esistenti (sezione 11).
12. **Aggiornare questo file** (porte, nomi, volumi, cron) con una PR sulla repo `sillabe`, nello stesso lavoro.

---

## 9. Verificare lo stato reale prima di scegliere

Far lanciare all'utente sul Pi e lavorare sull'output, non su questo file:

```bash
docker ps --format 'table {{.Names}}\t{{.Ports}}'
sudo ss -ltnup | grep -v '127.0.0.53'
tailscale serve status
docker network ls
docker volume ls
crontab -l
systemctl list-units --all '*firewall*'
```

Note:
- `sudo` chiede la password di `pepe`.
- Stato di app e container, con le pause e gli ultimi interventi del guardiano: `~/guardiano/guardiano.sh stato`, o dal browser `https://guardiano.<tailnet>.ts.net` (con i log).
- Una porta è libera solo se **non** compare in `ss`: anche una porta su `127.0.0.1` è occupata.
- `docker compose up` stampa `Your kernel does not support memory limit...`: è normale (sezione 1).
- Subito dopo `docker compose up`, un `curl` può dare "Connection reset by peer": nginx non è ancora pronto, riprovare dopo qualche secondo.
- L'avviso nginx `duplicate MIME type "text/html"` è innocuo.

---

## 10. Cose aperte (da sapere)

- Parole ha il login **disattivato** (`DISABLE_LOGIN=1` nel `~/parole/.env`), in via temporanea.
- `vito` risulta ancora pubblicato nel DNS pubblico (residuo del vecchio funnel). Per toglierlo andrebbe ristretto il permesso funnel con un tag su `parole-esercizi` nelle regole del pannello Tailscale: rimandato dall'utente.
- La cartella `~/parole/meteo` sta dentro la clone di Parole: non dà problemi (non entra nell'immagine, git la ignora), ma un progetto nuovo va messo in `~/<nome>`, non dentro un'altra repo. Fino al 2026-10-30 seguiva il branch `claude/meteo-app` invece di `main`: va tenuta su `main`, come le altre.
- Meteo pubblica la 8765 su tutte le interfacce (`0.0.0.0` e `[::]`), anche se la homepage lo apre solo dalla tailnet. Per chiuderla alla LAN basterebbe `"127.0.0.1:8765:8765"` nel suo `docker-compose.yml`: da decidere con l'utente.
- Chess non è stato sviluppato in queste sessioni: per i dettagli guardare la sua repo o chiedere all'utente. Nemmeno Meteo, che dal 2026-10-30 ha però `CLAUDE.md` e `update.sh` come le altre app.

---

## 11. Come le sessioni di Claude leggono e aggiornano questo file

Due livelli, perché nessuna sessione parta senza saperlo:

1. **`CLAUDE.md` in ogni repo del Pi** (sillabe, homepage, parole, minigiochi, ingressi-https, onlineEmu, impostore, pizzapp, infernotuffatori, meteo, logoapp, guardiano, morse, selvaggiesterni, natale, appartamento): Claude Code lo legge in automatico. Dice di rispondere in italiano, di leggere questo file prima di toccare l'infrastruttura, di aggiornarlo con una PR e come lavorare con l'utente. Una repo nuova deve averne uno uguale.
2. **Script di setup dell'ambiente cloud** (Claude Code sul web): per le sessioni su repo che non hanno ancora un `CLAUDE.md`. Le istruzioni stanno in **`claude-utente.md`** (questa repo); lo script le scarica a ogni nuova sessione e le mette tra le impostazioni personali di Claude Code (`~/.claude/CLAUDE.md`), così una modifica a `claude-utente.md` vale da sola per le sessioni successive. Nelle impostazioni dell'ambiente (menu dell'ambiente nella barra del titolo della sessione → Edit → **Setup script**) va questa riga; se si usano più ambienti, va messa in ognuno:

```bash
mkdir -p ~/.claude && curl -fsSL https://raw.githubusercontent.com/Vito-Pepe/sillabe/main/claude-utente.md -o ~/.claude/CLAUDE.md || true
```

`|| true`: se il download non riesce, la sessione parte lo stesso (senza istruzioni personali, ma con il `CLAUDE.md` della repo se c'è). Su un Mac con Claude Code installato: copiare `claude-utente.md` in `~/.claude/CLAUDE.md`.

`claude-utente.md` e i `CLAUDE.md` delle repo dicono le stesse cose: se si cambia una regola, cambiarla in tutti.
