# VRAM GPU Desk 2.0

## Novità della versione 2.0 — pannello Turbo

Il pannello **Turbo** affianca minigrafici agli indicatori di occupazione della VRAM, carico e temperatura della GPU. Ogni ventola ha un’icona e indica la velocità in giri/min.

**Una o due schede NVIDIA.** Puoi confrontare i valori attuali con l’andamento recente e regolare il raffreddamento nella stessa finestra. Ogni scheda ha indicatori e impostazioni indipendenti. I dati di RAM, CPU e alimentatore, se monitorato, compaiono una volta sola.

**Corrente sui connettori dell’alimentatore.** Con alimentatori compatibili come MSI MPG Ai1300TS, il pannello mostra la corrente più alta tra i singoli pin oppure, in assenza di questi dati, il totale del connettore. A **12 A** compare una fiamma arancione. Oltre **12 A** la fiamma e le cifre diventano rosse. Questa indicazione visiva lascia invariati i limiti hardware e le impostazioni di protezione.

_Le schermate mostrano dati simulati._

![Una scheda NVIDIA · Graphite](images/turbo-2.0-graphite.png)

[Una scheda NVIDIA · System](images/turbo-2.0-system.png)

![Due schede NVIDIA · Graphite](images/turbo-2.0-dual.png)

[Windows x64 EXE](downloads/VRAM-GPU-Desk-2.0-Setup-x64.exe) · [ZIP](downloads/VRAM-GPU-Desk-2.0-Installer.zip)

# VRAM GPU Desk 1.29.1

## Novità in 1.29.1 — durata con date reali dei processi Windows

**Corretti i tempi dei processi reali.** Il parser accetta ora il formato data Microsoft/.NET restituito dall’helper Windows, oltre ai timestamp ISO. Prima, una data di creazione Windows valida poteva apparire come **—** nella colonna del tempo.

Le regole restano uguali: i processi già attivi all’avvio di VRAM sono conteggiati da tale avvio; quelli successivi dalla propria creazione. Restano ore e minuti, ordinamento numerico e aggiornamenti senza azzeramento. Formato nativo dell’identità e azioni sui processi sono preservati.

Dimostrazione sintetica della colonna corretta, con potenza dell’alimentatore e correnti dei connettori attive.

**Confrontare istanze della stessa applicazione.** Per quelle avviate nella sessione VRAM corrente, una durata maggiore aiuta a individuare l’istanza avviata prima. Se entrambe erano già attive prima di VRAM, i tempi visualizzati sono uguali e non indicano il reale ordine di avvio.

![Graphite — 1.29.1](images/process-runtime-1.29.1-graphite.png)

[System — 1.29.1](images/process-runtime-1.29.1-system.png)

[Windows x64 EXE](downloads/VRAM-GPU-Desk-1.29.1-Setup-x64.exe) · [ZIP](downloads/VRAM-GPU-Desk-1.29.1-Installer.zip)

# VRAM GPU Desk 1.29

## Novità in 1.29 — tempo di esecuzione nell’elenco dei processi GPU

**Ore e minuti per ogni processo.** Una colonna separata mostra il tempo di ogni applicazione o processo di servizio nella sessione VRAM corrente. I processi già attivi vengono conteggiati dall’avvio di VRAM; quelli successivi dalla propria creazione.

**Identità del processo e ordinamento numerico.** Aggiornamenti, filtri e ordinamento non azzerano il contatore. I PID riutilizzati vengono distinti tramite l’identità del processo; lo stesso processo su più GPU condivide il tempo. Riavviare VRAM avvia un nuovo conteggio. Un’ora di creazione assente o non valida viene mostrata come **—**.

Per i servizi il valore riguarda il processo host, non un timer autonomo del servizio riavviato in un host condiviso. Restano il controller unificato di 1.28, la liberazione forzata di più righe e i pulsanti rapidi configurabili. La chiusura forzata può perdere il lavoro non salvato.

Dimostrazione sintetica: colonna del tempo e scheda alimentatore attiva con potenza e correnti di entrambi i connettori.

![Graphite — 1.29](images/process-runtime-1.29-graphite.png)

[System — 1.29](images/process-runtime-1.29-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.29/VRAM-GPU-Desk-1.29-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.29/VRAM-GPU-Desk-1.29-Installer.zip)

# VRAM GPU Desk 1.28

## Novità di 1.28 — controller unificato e rimozione dei duplicati

**Un controller comune ai moduli.** `VRAM-Desk-Control.exe` gestisce temperatura, ventole, sensori dell’alimentatore e stato locale della licenza. Quattro EXE client separati vengono eliminati; i relativi canali indipendenti passano nel Probe esistente. L’interfaccia Java si avvia senza il processo aggiuntivo del pacchetto (`win.norestart=true`).

**Da 15 a 4 processi sul sistema installato.** Con una GPU NVIDIA e tutti i moduli sono stati confermati interfaccia, Probe, ControlTask e Control. Un controller unico non significa che l’intera applicazione utilizzi un solo processo Windows. Le quattro vecchie attività vengono verificate e migrate a una sola attività Control.

Sono mantenuti i controlli di percorso, hash, identità del processo e ACL, oltre al ripristino del controllo. Due sessioni GPU e perdite di connessione sono state provate con canali isolati e modelli; il controllo della seconda GPU resta sperimentale. Restano disponibili la selezione multipla e le azioni rapide di 1.27.

Le immagini mostrano l’interfaccia attuale con valori sintetici. Il numero effettivo di processi è stato verificato separatamente sul sistema installato.

![Graphite — 1.28](images/control-processes-1.28-graphite.png)

[System — 1.28](images/control-processes-1.28-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.28/VRAM-GPU-Desk-1.28-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.28/VRAM-GPU-Desk-1.28-Installer.zip)

# VRAM GPU Desk 1.27

## Novità della versione 1.27 — liberare più processi dal menu contestuale

**Più righe, una sola azione.** Selezionare una o più righe con Ctrl/Shift e scegliere «Forza scaricamento dalla memoria» con il clic destro. L’azione inizia subito, senza conferma. Il lavoro non salvato può andare perso.

**Istanze esatte e servizi supportati.** Vengono terminate le istanze di processo selezionate. I servizi supportati con processo dedicato vengono arrestati tramite il gestore servizi di Windows; il successo viene confermato solo dopo la fine dell’istanza originale. I processi di sistema protetti e gli host di servizi condivisi restano protetti. Windows e il driver possono liberare la VRAM successivamente: il valore visualizzato può non diminuire subito.

**Tabella più compatta e risultati visibili.** Rimossi i quattro vecchi pulsanti sotto la tabella; i pulsanti rapidi configurabili restano disponibili. La selezione sopravvive all’aggiornamento se esistono ancora le stesse istanze. Un contatore e i dettagli per riga mostrano le operazioni riuscite.

Dimostrazione con dati sintetici; nessun processo reale è stato terminato per queste immagini.

![Graphite: menu contestuale](images/process-release-1.27-graphite.png)

[System: menu contestuale](images/process-release-1.27-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.27/VRAM-GPU-Desk-1.27-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.27/VRAM-GPU-Desk-1.27-Installer.zip)

# VRAM GPU Desk 1.26

## Novità della versione 1.26 — limite di potenza e controllo termico più stabile

**Limite di potenza indipendente dalla temperatura obiettivo.** Impostare un limite in watt prima della prossima connessione al controllo GPU. **0 = Auto** seleziona l’80% del limite di potenza corrente acquisito alla connessione, rispetta l’intervallo hardware comunicato dalla GPU e conserva un limite già inferiore. Auto usa il limite corrente acquisito, non un profilo RTX 5090 fisso.

**Risposta termica nativa più rapida.** Il regolatore valuta la temperatura ogni **500 ms**, riduce la potenza più rapidamente e limita prima le frequenze supportate, per poi ripristinarle più lentamente. Una lettura obsoleta dell’interfaccia da sola non ricrea più il regolatore. L’attesa RPC è limitata a 3 secondi, l’heartbeat dell’interfaccia avviene ogni 4 secondi e quello nativo scade dopo 20 secondi; alla scadenza vengono mantenuti i limiti esistenti. Questo non garantisce controllo indefinito, recupero di un driver bloccato o protezione dai transitori dell’alimentatore. Il controllo della seconda GPU resta sperimentale.

**Silenziare una volta l’allarme attuale di MSI MPG Ai1300TS.** Una casella esplicita invia un comando singolo tramite la funzione MSI esistente **MSIPSU MUTE**, poi si ripristina. Richiede la DLL MSI Center installata e accettata dalla verifica hash dell’applicazione. Non è un silenziamento permanente; la riattivazione audio non è verificata e un comando dall’esito incerto non viene ripetuto automaticamente. Le protezioni esistenti del dispositivo restano invariate. L’effettivo silenziamento del cicalino non è stato verificato fisicamente.

**Limiti della verifica.** In una risposta a gradino simulata, il modello raggiungeva un minimo di 400 W dopo 10 secondi anziché 40; è un esempio di modello, non una misura su GPU sotto carico. Nella versione 1.26 installata e a riposo, la rilettura ha confermato un limite di 460 W da un limite acquisito di 575 W, mantenendo l’obiettivo salvato di 73 °C. Questo conferma impostazione e rilettura, non l’efficacia del raffreddamento sotto carico reale. Le immagini dell’interfaccia seguenti usano valori sintetici dimostrativi.

EXE Windows x64 (`VRAM-GPU-Desk-1.26-Setup-x64.exe`) · ZIP del programma di installazione (`VRAM-GPU-Desk-1.26-Installer.zip`)

![Controlli Graphite](images/control-1.26-graphite.png)

[Controlli System](images/control-1.26-system.png)

# VRAM GPU Desk 1.25

## Novità della versione 1.25 — CPU e RAM nell’overlay trasparente

**Cinque indicatori in un overlay compatto.** Dopo i tre indicatori GPU, con un piccolo spazio di separazione, compaiono l’utilizzo della CPU e della RAM fisica di sistema in percentuale. **COMP** è centrato sopra CPU e RAM. Il riempimento CPU è verde acqua e quello RAM è verde lime. Dimensioni e caratteri degli indicatori GPU esistenti sono mantenuti.

**Le stesse letture convalidate del pannello principale.** I nuovi indicatori riutilizzano la telemetria CPU/RAM esistente, senza aggiungere un altro processo di interrogazione hardware. I dati mancanti, non validi o non aggiornati mostrano **—**, anziché uno zero errato.

**Un solo gruppo computer condiviso con due GPU.** Con due schede NVIDIA, COMP appare una sola volta accanto all’overlay della prima GPU. La seconda scheda mantiene il proprio overlay a tre indicatori e la posizione indipendente. Il controllo della seconda GPU resta sperimentale.

Restano disponibili sfondo trasparente, contrasto automatico del testo chiaro/scuro, ridimensionamento in base all’altezza dello schermo, posizioni salvate, trascinamento e doppio clic per aprire l’applicazione. Gli esempi seguenti utilizzano valori sintetici dimostrativi.


| Overlay su sfondo scuro | Overlay su sfondo chiaro |
| --- | --- |
| ![Overlay su sfondo scuro](images/overlay-cpu-ram-dark.png) | ![Overlay su sfondo chiaro](images/overlay-cpu-ram-light.png) |

[Due overlay GPU con un solo gruppo COMP condiviso](images/overlay-two-gpus-1.25.png)

# VRAM GPU Desk 1.24

## Novità della 1.24 — avvio del controllo GPU

Corretto un problema di percorso dei dati protetti e autorizzazioni che poteva impedire l’avvio del controllo GPU nativo tramite Utilità di pianificazione di Windows con un ambiente minimo. Restano attive le verifiche di proprietario, accesso e ripristino.


# VRAM GPU Desk 1.23

## Novità della versione 1.23 — campi numerici compatti e contrasto coerente

**Sette campi numerici con pulsanti orizzontali −/+.** Temperatura obiettivo, soglia di avviso di surriscaldamento, obiettivo di raffreddamento in inattività, percentuale minima delle ventole, soglia di carico GPU di emergenza, intervallo di aggiornamento e scala dell’overlay usano campi compatti con unità integrate e un sottile accento di colore. Restano disponibili l’inserimento da tastiera e i limiti dinamici del modello, compresi i limiti hardware comunicati.

**Campi coerenti in entrambi i temi.** I selettori di lingua, tema e GPU, la ricerca e l’editor dei pulsanti rapidi seguono lo stesso stile. System usa campi bianchi con testo scuro; Graphite campi scuri con testo chiaro. Gli stati attivo, selezionato e disabilitato, nonché gli elenchi a discesa, seguono il tema corrente.

**Le soglie configurate più alte risaltano.** La temperatura obiettivo della regolazione graduale appare in rosso **oltre 80 °C, quindi da 81 °C**; la soglia di avviso di surriscaldamento, **da 86 °C**. Il colore descrive la **soglia configurata**, non la temperatura attuale della GPU o un allarme termico in corso. Algoritmi di controllo, valori predefiniti obiettivo/avviso di 78/85 °C e preferenze salvate rimangono invariati. Sono mantenuti il ripristino continuo, il registro e le etichette della corrente massima del contatto o totale del connettore introdotti in 1.22.

[System — campi chiari](images/temperature-fields-light.png) · [Graphite — campi scuri](images/temperature-fields-dark.png)

Windows x64 EXE — `VRAM-GPU-Desk-1.23-Setup-x64.exe` · Installer ZIP — `VRAM-GPU-Desk-1.23-Installer.zip`

# VRAM GPU Desk 1.22

## Novità della versione 1.22 — ripristino continuo, registro e correnti dell’alimentatore più chiare

**Ripristino continuo del controllo.** Finché il ripristino forzato è attivo, i tentativi verificati continuano senza limite di numero: dopo 5, 10, 30 e poi ogni 60 secondi. L’ultima scelta ATTIVO/DISATTIVO viene conservata durante l’arresto e il riavvio del controller. L’avviso non modale di perdita del controllo si chiude automaticamente solo dopo la conferma da telemetria recente. Restano attivi i controlli di proprietà, arresto completo del client precedente e limiti hardware; ciò non fornisce controllo esclusivo rispetto a MSI Afterburner o altri regolatori.

**Registro dell’applicazione.** Un pulsante dedicato apre gli eventi di perdita, ripristino e nuovo tentativo per ogni GPU, oltre agli stati iniziali e alle modifiche di tutte le caselle relative al controllo. Ogni voce contiene ora UTC e locale. La temperatura viene registrata da **78 °C**, con le successive variazioni in gradi interi e il ritorno sotto 78 °C. Il visualizzatore mostra fino a 500 eventi della sessione corrente. I file UTF-8 restano locali in `%LOCALAPPDATA%/VRAMDeskJava/logs/application.log`, con rotazione a 2 MiB e cinque archivi.

**Corrente massima del contatto o totale del connettore.** Per ciascuna delle due porte fisiche di alimentazione GPU al massimo, la scheda mostra la maggiore corrente individuale disponibile se almeno una lettura è nota, anche con dati parziali. In assenza di letture individuali mostra invece la corrente totale misurata del connettore. Le etichette distinguono esplicitamente **massimo** e **totale**. I sensori sconosciuti restano —; uno zero misurato resta zero. Le descrizioni conservano le letture dei contatti e il totale disponibili. La corrente di un rail non sostituisce una misura del connettore.

**Aggiornamento da una vecchia installazione 1.9.** Una copia in LocalAppData può restare in esecuzione anche se 1.22 è correttamente installata in Program Files, mostrando l’interfaccia precedente senza le nuove opzioni. Prima dell’installazione, esci dalla vecchia copia tramite il menu nell’area di notifica; dopo usa il collegamento attuale del menu Start e verifica **v1.22**. Se un collegamento punta ancora alla vecchia cartella, apri la copia installata in Program Files e correggilo. Una vecchia finestra ancora aperta non significa che le nuove impostazioni siano state eliminate.

Windows x64 EXE — `VRAM-GPU-Desk-1.22-Setup-x64.exe` · Installer ZIP — `VRAM-GPU-Desk-1.22-Installer.zip`

# VRAM GPU Desk 1.21

## Novità 1.21 — alimentatore opzionale e contrasto automatico

**Disposizione opzionale.** Se il monitoraggio è disattivato o non viene rilevato un alimentatore compatibile, la sua scheda è nascosta e le altre sfruttano la larghezza disponibile, senza spazi vuoti. Dopo il rilevamento, se le letture sono temporaneamente indisponibili, la scheda rimane visibile con trattini.

**Pannello più compatto.** La scheda «Tempo con VRAM > 50%» è stata rimossa dalle viste con una e due GPU. Restano la classifica delle applicazioni su 30 giorni e la cronologia salvata.

**Il monitoraggio dell’alimentatore è disattivato per impostazione predefinita.** Una casella separata aggiunge una scheda con la potenza di uscita disponibile e le correnti di un massimo di due connettori GPU reali. Valori mancanti o obsoleti mostrano —; le correnti delle linee non vengono presentate come correnti di singoli connettori. Il componente protetto di sola lettura viene installato con l’unica configurazione UAC e non acquisisce il controllo GPU.

**La compatibilità dipende dal modello.** La lettura è stata verificata su MSI MPG Ai1300TS. Ai1600TS è qualificato a livello di protocollo. Alcuni Corsair HXi/RMi, Thermaltake DPS G/iRGB PLUS e, inoltre, NZXT E hanno superato test sintetici; manca la verifica fisica. Corsair fornisce watt misurati, il totale Thermaltake è indicato come calcolato; NZXT fornisce le linee senza inventare un totale. be quiet! Dark Power Pro 14 IO è stato studiato; nessun lettore è qualificato per Seasonic OptiGuard o ASUS. Non si dichiara supporto universale per sei marchi. Vedere [compatibilità degli alimentatori](docs/psu-compatibility.md).

**Il contrasto automatico del testo è attivo per impostazione predefinita.** Il testo si adatta allo sfondo; disattivare l’opzione per scegliere manualmente testo chiaro o scuro. Restano trasparenza, indicatori compatti, due overlay NVIDIA separati, doppio clic verso la finestra, posizioni e colori/suoni della temperatura.

Le immagini in grafite usano dati dimostrativi sintetici, alimentatore incluso. Restano invariati impostazioni GPU, azioni sui processi, modalità di emergenza e preferenze salvate.

Windows x64 EXE — `VRAM-GPU-Desk-1.21-Setup-x64.exe` · Installer ZIP — `VRAM-GPU-Desk-1.21-Installer.zip`
