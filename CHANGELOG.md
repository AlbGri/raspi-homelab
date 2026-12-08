# Modifiche

## Dicembre 2026

Controlla il tuo homelab passa a venticinque voci. Quelle nuove riguardano Diun che tace quando la versione fissata di un'immagine è stata abbandonata, i container dimenticati o malati, i container senza un tetto di memoria, i sensori che ripetono l'ultimo valore quando la fonte si ferma, la chiave pre-condivisa della VPN, e SSH che deve accettare solo la chiave, verificato con la configurazione effettiva e una prova senza chiave. La voce sulla VPN spiega anche come revocare un dispositivo perso fuori casa. Le due voci sulle notifiche perse sono diventate una. La voce sul firewall copre anche il DNS delle build, e quella sul Pi bloccato spiega come riconoscere un blocco nel journal e per quanto tempo il journal lo ricorda. Dalla 14 in poi i numeri delle voci sono cambiati. Le voci sul disco USB e sui tetti di memoria leggono il journal di tutti gli avvii: con `journalctl -k`, che vede solo l'avvio in corso, un reset o un'uccisione prima di un blocco non comparivano.

Lo script di controllo conta in modo corretto le immagini senza nome anche con Docker 29, dove prima l'avviso scattava a vuoto. Controlla anche i container fuori da ogni compose, malati o in riavvio continuo, i riavvii non ordinati, i tetti di memoria dei container di Immich, i container uccisi per memoria esaurita e se SSH accetta altro oltre alla chiave.

La sessione mensile di aggiornamento ha i passi imparati a dicembre: una copia di riserva che non si sovrascrive, come capire se l'aggiornamento è avvenuto davvero, le verifiche del proxy di Docker, di go2rtc e di Diun, e un riavvio finale. La riga su WireGuard era sbagliata, perché la versione fissata non riceve più correzioni. HACS è diventato il Marketplace di Home Assistant.

La pagina su Home Assistant spiega come accendo e spengo i servizi dalla dashboard, con una chiave SSH che può lanciare un solo script e solo i comandi che quello ammette.

## Novembre 2026

Testi riletti in tutte le pagine: frasi più piane, meno formule ripetute, e il percorso di una richiesta DNS come elenco numerato invece che come schema.

La pagina sul DNS dice anche cosa Pi-hole non blocca (gli spot di YouTube, i dispositivi con un DNS loro) e cosa chiede in cambio, con l'elenco delle liste di blocco che uso. La pagina iniziale parla di meno pubblicità e telemetria, invece di promettere niente pubblicità.

Nuovo aspetto, lo stesso degli altri siti di AlbGri: una mappa del sito sempre a portata di mano (sul telefono dal pulsante "Mappa"), che nelle pagine lunghe mostra anche le sezioni; la pagina iniziale a riquadri; il tema chiaro o scuro a scelta. Caratteri e programmi sono serviti dal sito stesso: aprire una pagina non fa più richieste ad altri siti.

Prima pubblicazione: pagina iniziale, nove pagine (Controlla il tuo homelab, Servizi, Hardware, Decisioni, DNS, Home Assistant, Immich, Gestione, lo script di controllo), lo script `controlla-homelab.sh` e la configurazione di Unbound.
