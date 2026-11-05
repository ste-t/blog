+++
date = '2026-11-05T12:00:00+01:00'
draft = false
title = 'Eseguire un server Openworld in Docker su CPU ARM64'

translationKey = 'openworld-server-arm64-dockerized'
+++

Una guida sperimentale per eseguire il server dedicato Linux di Openworld su un'istanza ARM64, utilizzando Docker e Box64.

## Introduzione

[Openworld](https://play-openworld.com) è ancora un gioco relativamente recente e, al momento, il suo eseguibile per il server Linux è distribuito esclusivamente per x86-64. Volevo hostare un server dedicato personale su una VPS ARM64 basata su Ampere, anziché noleggiare una nuova macchina x86-64.

Fortunatamente, è possibile eseguirlo su ARM64 utilizzando [Box64](https://github.com/ptitSeb/box64), un layer di compatibilità in userspace per x86-64 che utilizza la ricompilazione dinamica.

Questa guida documenta il setup funzionante, compreso un importante problema di configurazione riscontrato durante i test.

## Ambiente testato

| Componente             | Configurazione         |
|------------------------|------------------------|
| CPU                    | Ampere Neoverse-N1     |
| Container runtime      | Docker Compose         |
| Layer di compatibilità | Box64 v0.4.5 (e86a766) |
| Server di gioco        | Openworld a1.1.3       |

## Comprendere l'architettura

L'eseguibile del server dedicato Linux di Openworld è un binario ELF x86-64. Non può essere eseguito nativamente su un sistema ARM64.

Box64 risolve il problema traducendo le istruzioni x86-64 in spazio utente in istruzioni eseguibili dal processore ARM64. Il suo ricompilatore dinamico (dynarec) contribuisce a migliorare le prestazioni.

Docker semplifica il deploy, l'isolamento, l'aggiornamento e la gestione del server, senza disordinare il sistema host.

## Disporre le directory

Il progetto Docker Compose si trova in `/opt/openworld`.

```bash
sudo mkdir /opt/openworld
sudo chown "$USER:$USER" /opt/openworld
chmod 750 /opt/openworld
cd /opt/openworld
```

Il server dedicato viene distribuito tramite il launcher del gioco, che genera una directory denominata `openworld-server-<version>`. È quindi possibile trasferirla sul proprio server e inserirla nella directory del progetto Compose nel modo preferito, ad esempio utilizzando tar ed SFTP. Nella mia configurazione Compose viene montata la directory `server`, che sul mio sistema è un collegamento simbolico alla directory appena menzionata. Questo offre maggiore flessibilità durante i test.

```bash
ln -s openworld-server-a1.1.3 server
sudo chown -R 10001:10001 openworld-server-a1.1.3
sudo chmod 750 openworld-server-a1.1.3
```

La struttura finale delle directory è la seguente:

```bash-session
/opt/openworld
├── compose.yaml
├── Dockerfile
├── openworld-server-a1.1.3
└── server -> openworld-server-a1.1.3/
```

## Creare l'immagine Docker

Ho creato un'immagine Docker basata su Ubuntu 26.04 LTS.

```bash
vim Dockerfile
```

```dockerfile
FROM ubuntu:26.04

ENV DEBIAN_FRONTEND=noninteractive

# Build deps
RUN apt-get update && apt-get install -y \
    git \
    cmake \
    build-essential \
    python3 \
    curl \
    zlib1g-dev \
    libcurl4 \
    libstdc++6 \
    && rm -rf /var/lib/apt/lists/*

# Build Box64
RUN git clone --revision e86a766cbe1e147fd90ff8248e2bf9beb007ff8e \
       --depth 1 https://github.com/ptitSeb/box64.git /tmp/box64 \
    && cmake -S /tmp/box64 -B /tmp/box64/build \
       -D ARM_DYNAREC=ON \
       -D CMAKE_BUILD_TYPE=RelWithDebInfo \
    && cmake --build /tmp/box64/build -j2 \
    && cmake --install /tmp/box64/build \
    && rm -rf /tmp/box64

RUN useradd --uid 10001 --create-home openworld

WORKDIR /opt/openworld
USER 10001:10001

STOPSIGNAL SIGINT

CMD ["box64", "./openworld-server"]
```

Nota che `STOPSIGNAL SIGINT` consente al server di arrestarsi correttamente prima che il container venga fermato.

## Docker Compose

```bash
vim compose.yaml
```

```yaml
services:
  openworld:
    container_name: openworld
    platform: linux/arm64

    build: .

    restart: unless-stopped
    init: true

    stop_signal: SIGINT
    stop_grace_period: 90s

    volumes:
      - ./server:/opt/openworld:Z

    ports:
      - "24710:24710/udp"
      # - "127.0.0.1:24711:24711/tcp"

    security_opt:
      - no-new-privileges:true

    cap_drop:
      - ALL
```

Alcuni dettagli che vale la pena spiegare:

- `:Z` applica un'etichetta SELinux privata alla directory montata.
- `USER 10001:10001` evita di eseguire il server di gioco come root.
- `stop_signal: SIGINT` è importante perché Openworld salva il mondo quando riceve il segnale Ctrl+C.
- `stop_grace_period: 90s` gli concede il tempo necessario per arrestarsi correttamente.
- `ports:` non espone la porta della dashboard; per gestire l'interfaccia web si potrebbe utilizzare una rete bridge di Docker insieme a Caddy.

## Configurazione del server

Il dettaglio di configurazione più importante che ho individuato per la mia macchina si trova in `server/server.json`. Questa è la configurazione performance con cui sono riuscito a far funzionare il server:

```json
"performance": {
  "workerThreads": 2,
  "streamingBudgetBps": 20000000,
  "autosaveSeconds": 300
}
```

La configurazione predefinita includeva `"workerThreads": 0`. Con questo valore, il server si avviava, veniva pubblicizzato, autenticava i giocatori e scambiava pacchetti di rete. Tuttavia, i client rimanevano bloccati sulla schermata "Arriving on the planet...". I log del client contenevano questo errore:

```bash-session
prechargement du voisinage physique du joueur impossible (pool bloque ?)
```

In italiano: "Impossibile precaricare l'area fisica circostante del giocatore (pool bloccato?)".

Il server era in esecuzione su una VPS con due vCPU disponibili. Il processo aveva 77 thread, ma solo uno utilizzava costantemente un intero core della CPU. Modificare quel parametro ha risolto il problema di inizializzazione del giocatore.

Non posso ancora stabilire se si tratti di un problema generale di compatibilità con Box64, di un limite nell'allocazione automatica dei worker o di un bug della versione alpha di Openworld. Tuttavia, sul mio sistema ha funzionato impostare esplicitamente il numero di worker in modo che corrispondesse alle vCPU disponibili.

## Networking e firewall

Per impostazione predefinita, il server di gioco Openworld utilizza la porta UDP 24710.

Assicurati che sia consentita attraverso:

- Il firewall o le regole di sicurezza del provider della VPS.
- Il firewall del sistema operativo.
- Le porte pubblicate da Docker.

La dashboard web utilizza la porta TCP 24711. Ho scelto deliberatamente di non associarla a un'interfaccia di rete.

## Avviare e gestire il server

Compila e avvia il container:

```bash
sudo docker compose up -d --build
```

Segui i log:

```bash
sudo docker compose logs -f openworld
```

Controlla l'utilizzo delle risorse:

```bash
sudo docker stats openworld
```

Arresta il server correttamente:

```bash
sudo docker compose stop
```

## Generazione del mondo e utilizzo della CPU

La generazione iniziale del mondo può richiedere un notevole utilizzo della CPU.

Sulla mia istanza ARM64, inizialmente il server saturava le risorse CPU disponibili. Ho osservato un utilizzo elevato della CPU anche durante la creazione iniziale del mondo sul mio computer desktop.

Per approfondire, ho generato un mondo separatamente sul desktop e ho caricato sul server la directory `owserver_data` risultante, sostituendo i dati del mondo già presenti. In questo modo il consumo di CPU del server è sceso da circa il 100% della CPU dell'host a circa il 50%.

## Limiti attuali e osservazioni

Questo setup funziona, ma ci sono alcuni aspetti da tenere presenti:
- Box64 introduce un overhead CPU rispetto all'esecuzione nativa dell'eseguibile x86-64.
- Openworld è ancora in fase alpha, quindi il comportamento del server e le opzioni di configurazione potrebbero cambiare.
- La configurazione descritta è stata testata soltanto nell'ambiente specifico indicato sopra.
- Il parametro relativo ai thread di lavoro potrebbe richiedere ulteriori verifiche da parte degli sviluppatori di Openworld.

## Conclusioni

È possibile eseguire un server dedicato Openworld su una macchina ARM64 utilizzando Docker e Box64, anche se il binario Linux disponibile è destinato all'architettura x86-64.

La lezione più importante emersa dai miei test è che impostare esplicitamente workerThreads a 2 ha risolto un problema di inizializzazione dei giocatori sulla mia macchina con due vCPU.

Spero che questa guida possa far risparmiare a qualcun altro qualche ora di debug e magari aiutare gli sviluppatori di Openworld a indagare sul comportamento dell'allocazione automatica dei worker.

Se provi questa configurazione su hardware ARM diverso, mi farebbe piacere conoscere i tuoi risultati.
