# Home Assistant: il pannello di controllo del Pi

## In breve

Home Assistant tiene insieme sensori, automazioni, notifiche e una dashboard da cui si controlla tutto, anche dal telefono. Nel mio homelab sorveglia anche il Pi, ed è di questo che parla la pagina. Mi avvisa quando qualcosa si rompe, mostra lo stato dei servizi, e da lì accendo e spengo quelli che servono di rado.

Gira in Docker come gli altri servizi, invece che come sistema operativo dedicato (Home Assistant OS). Quindi mancano gli add-on, i programmi aggiuntivi da un clic, e ogni servizio in più è un container nel compose. In cambio il Pi resta un normale computer Linux, con tutto il resto accanto.

## Le notifiche

Gli avvisi arrivano su Telegram e seguono due principi.

**Un avviso che arriva sempre smette di essere letto.** Il firewall del Pi blocca in media circa 78 tentativi l'ora da internet, scansioni automatiche che provano qualsiasi indirizzo pubblico e non vogliono dire niente. L'avviso scatta solo quando si supera la soglia di 100, e solo nel momento in cui la si supera.

**Ogni avviso dice cosa fare.** Chi lo riceve è spesso al telefono e non deve ricordarsi niente. L'avviso di riavvio contiene i comandi per trovarne la causa, quello del firewall il comando per bloccare l'indirizzo.

| Avviso | Quando | Dettagli |
|---|---|---|
| Pi riavviato | Home Assistant parte e il Pi è acceso da meno di mezz'ora | [voce 21](controlla.md) |
| Bluetooth bloccato | I sensori Bluetooth smettono di aggiornarsi, poi il ritorno | [voce 18](controlla.md) |
| Immich irraggiungibile | La porta non risponde da 10 minuti, poi il ritorno | più sotto |
| Aggiornamento di un container | Diun trova una versione nuova | più sotto |
| Aggiornamenti del sistema | `apt` ha pacchetti da aggiornare | |
| Firewall | Troppi tentativi da internet, un indirizzo bloccato da Fail2ban, un accesso SSH da un indirizzo sconosciuto | |

Per il firewall Home Assistant, che sta in un container, non vede i registri del Pi. Uno script sull'host li riassume in un file dentro una cartella montata anche in Home Assistant, e un sensore lo legge.

## Controllare un servizio dalla rete

Docker dice che un container è `healthy` quando il suo controllo interno risponde, ma il controllo gira dentro il container e non sa se la porta arriva alla rete di casa. Immich può essere `healthy` e irraggiungibile da qualsiasi telefono. Il sensore fa quindi quello che fa il telefono:

```yaml
command_line:
  - sensor:
      name: "Immich Raggiungibile"
      command: "curl -s -o /dev/null -w '%{http_code}' --max-time 5 http://<IP del Pi>:2283/api/server/ping || echo 000"
      scan_interval: 300
```

Vale `200` quando Immich risponde. L'avviso di ritorno è legato a quello di guasto con `wait_for_trigger`, come spiegato nella [voce 18](controlla.md).

Per ogni servizio importante conviene un controllo così, fatto dalla rete come lo usa il telefono.

## Diun verso Home Assistant

Diun avvisa Home Assistant con un webhook, una chiamata a un indirizzo di Home Assistant:

```yaml
environment:
  - DIUN_WATCH_SCHEDULE=0 9 * * *
  - DIUN_WATCH_FIRSTCHECKNOTIF=false
  - DIUN_NOTIF_WEBHOOK_ENDPOINT=http://<IP del Pi>:8123/api/webhook/diun_updates
  - DIUN_NOTIF_WEBHOOK_METHOD=POST
  - DIUN_NOTIF_WEBHOOK_HEADERS_CONTENT-TYPE=application/json
```

- **`FIRSTCHECKNOTIF=false`**: senza, il primo controllo manda un avviso per ogni container esistente
- **`CONTENT-TYPE` con il trattino**: Diun ricava il nome dell'intestazione dal nome della variabile, e con `CONTENT_TYPE` Home Assistant riceve il webhook ma con i dati vuoti, senza errori da nessuna parte
- **nell'automazione, `mode: queued`**: Diun manda una chiamata per ogni immagine, e con la modalità predefinita `single` gli aggiornamenti arrivati insieme dopo il primo andrebbero persi

## Lo stato di Docker

Home Assistant legge lo stato dei container con il componente non ufficiale `monitor_docker`, installato dal Marketplace, attraverso un proxy che lascia passare solo le letture. Il socket di Docker gli darebbe il controllo completo del Pi ([voce 11](controlla.md)).

## Accendere e spegnere i servizi dalla dashboard

Il proxy di Docker lascia passare solo le letture, quindi per accendere e spegnere un container Home Assistant passa da un'altra strada. Un `shell_command` apre una connessione SSH verso il Pi stesso, con una chiave dedicata, e lancia `docker start` o `docker stop`:

```yaml
shell_command:
  docker_start_jellyfin: "ssh -i /root/.ssh/<chiave> -o StrictHostKeyChecking=accept-new <utente>@localhost 'docker start jellyfin'"
  docker_stop_jellyfin: "ssh -i /root/.ssh/<chiave> -o StrictHostKeyChecking=accept-new <utente>@localhost 'docker stop jellyfin'"
```

Nel container il file `known_hosts` non sopravvive a una ricreazione, e senza `accept-new` al primo collegamento ssh chiede conferma e, senza un terminale, si ferma con `Host key verification failed`. Con `accept-new` la chiave del Pi si accetta la prima volta e si rifiuta se cambia.

Senza limiti quella chiave esegue qualsiasi comando, con i permessi dell'utente che la accetta. Se l'utente è nel gruppo `docker` vuol dire di fatto root. Per questo in `authorized_keys`, sulla riga della chiave di Home Assistant, ci sono due opzioni davanti alla chiave:

```
command="/usr/local/bin/ha-ssh-gate.sh",restrict ssh-ed25519 AAAA...
```

`command=` esegue sempre lo stesso script, qualunque cosa chieda Home Assistant, e il comando chiesto arriva allo script nella variabile `SSH_ORIGINAL_COMMAND`. `restrict` toglie terminale, inoltro delle porte e agente. Lo script confronta la richiesta con le forme ammesse e lancia lui il comando, con argomenti fissi. Tutto il resto lo rifiuta e lo registra nel journal.

```bash
#!/bin/bash
# Unico comando che la chiave SSH di Home Assistant può eseguire: lo impone command= in
# authorized_keys. Accetta solo le forme elencate qui, tutto il resto è rifiutato e registrato.
set -u
readonly ALLOWED=(dozzle jellyfin)
cmd="${SSH_ORIGINAL_COMMAND:-}"

reject() {
    logger -t ha-ssh-gate "rifiutato: $cmd"
    echo "rifiutato" >&2
    exit 1
}

case "$cmd" in
    "docker start "*|"docker stop "*)
        read -r _ action name extra <<< "$cmd"
        [[ -z "$extra" ]] || reject
        for allowed in "${ALLOWED[@]}"; do
            [[ "$name" == "$allowed" ]] && exec docker "$action" "$name"
        done
        reject
        ;;
    *) reject ;;
esac
```

La richiesta non viene mai eseguita come testo, quindi `docker stop dozzle; id` o `$(id)` vengono rifiutati. Un container nuovo da accendere dalla dashboard va aggiunto in `ALLOWED`. Da me l'elenco ha undici container, più due comandi fissi di manutenzione, il riavvio di tutto e la pulizia delle immagini.

La prova si fa dal container di Home Assistant, con un comando ammesso e uno vietato, poi un interruttore vero dalla dashboard:

```bash
docker exec homeassistant ssh -i /root/.ssh/<chiave> -o StrictHostKeyChecking=accept-new <utente>@localhost 'docker stop dozzle'
docker exec homeassistant ssh -i /root/.ssh/<chiave> -o StrictHostKeyChecking=accept-new <utente>@localhost 'id'   # risponde "rifiutato"
sudo journalctl -t ha-ssh-gate -n 5 --no-pager
```

Mentre si modifica `authorized_keys` conviene tenere aperta una seconda sessione SSH. Se la propria riga viene rovinata, quella sessione resta l'unico accesso al Pi.

Il limite vale per questa chiave. Quello che Home Assistant può fare sul Pi dipende anche da cosa gli dai nel container: le cartelle e i socket condivisi con l'host, la rete dell'host, le capability in più come `NET_ADMIN`. Ognuna va guardata a parte.
