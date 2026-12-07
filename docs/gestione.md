# Gestione: la sessione mensile di aggiornamento

## In breve

Aggiorno i servizi a mano, una volta al mese. Diun mi avvisa ogni giorno quando esce una versione nuova, e quegli avvisi diventano la lista di cosa aggiornare nella sessione. Perché a mano e perché una volta al mese è spiegato in [Decisioni](decisioni.md).

La sessione ha due regole: un servizio alla volta, in un ordine fisso, e per ognuno un modo pronto per tornare indietro se la versione nuova non funziona.

I comandi qui sotto si lanciano dalla cartella del compose, che chiamo `~/docker`.

## Prima di cominciare

Si cancellano le copie di riserva della sessione precedente, perché in un mese un problema si sarebbe già visto.

```bash
docker images --format '{{.Repository}}:{{.Tag}}' | grep ':rollback$' | xargs -r docker rmi
```

La pulizia mensile automatica delle immagini ([voce 13](controlla.md) di Controlla) non le tocca, perché cancella solo le immagini senza nome. Senza questo passo resterebbero sul disco per sempre.

## Lo schema per ogni servizio

L'esempio è Pi-hole, ma vale per tutti. Si comincia sempre dalla cartella giusta:

```bash
cd ~/docker
```

Il `cd` va ripetuto anche a metà sessione. Se la connessione SSH cade si riparte dalla cartella di casa, e un `docker compose` lanciato da lì non trova il file `.env` con le variabili. Il segnale è una raffica di avvisi come questo:

```
WARN[0000] The "PIHOLE_PASSWORD" variable is not set. Defaulting to a blank string.
```

Se compare, **fermarsi**, perché il servizio verrebbe ricreato con le variabili vuote.

1. **Mettere da parte l'immagine in uso**, dandole un nome con `:rollback`, se quel nome non c'è già:

   ```bash
   docker image inspect pihole/pihole:rollback >/dev/null 2>&1 || docker tag $(docker inspect -f '{{.Image}}' pihole) pihole/pihole:rollback
   ```

   Il controllo in testa serve quando il comando parte una seconda volta. A dicembre 2026 è successo con DuckDNS, rilanciato dopo l'aggiornamento: `:rollback` è passato all'immagine appena scaricata, e la vecchia, rimasta senza nome, non si è più trovata.

2. **Aggiornare:**

   ```bash
   docker compose pull pihole && docker compose up -d pihole
   ```

   `pull` scrive `Pulled` anche quando non c'è niente di nuovo. Se l'aggiornamento è avvenuto lo dice la riga di `up`: `Recreated` vuol dire che il container è ripartito sulla versione nuova, `Running` che era già all'ultima. A dicembre 2026 ho verificato Unbound senza leggere quella riga, e girava ancora la versione vecchia. Lo stesso comando si può lanciare anche sui servizi che Diun non ha segnalato.

3. **Verificare** che il container sia acceso e sano, **e** che il servizio faccia ancora il suo lavoro, con le verifiche della tabella più sotto. Un container `healthy` che non fa più quello che deve è il guasto più difficile da vedere.

4. **Se non va, tornare indietro:** si rimette il vecchio nome sull'immagine di riserva, e il compose la usa.

   ```bash
   docker tag pihole/pihole:rollback pihole/pihole:latest && docker compose up -d pihole
   ```

5. **La copia `:rollback` resta fino alla sessione successiva**, che la cancella come primo passo. Certi problemi si vedono solo dopo qualche giorno.

## Ordine e verifiche

L'ordine va dal servizio meno delicato al più delicato, così i primi errori costano poco. Unbound viene prima di Pi-hole perché Pi-hole dipende da lui.

| # | Servizio | Come verificare |
|---|---|---|
| 1 | Samba | La cartella condivisa si apre dal PC |
| 2 | DuckDNS | L'ultima riga del suo registro riporta l'aggiornamento appena fatto |
| 3 | Proxy di Docker | `curl -s http://127.0.0.1:2375/_ping` dà `OK`. Una scrittura deve essere rifiutata: `curl -s -o /dev/null -w '%{http_code}\n' -X POST http://127.0.0.1:2375/containers/diun/restart` dà `403`. Se dà `204`, il proxy lascia passare le scritture e il container è stato appena riavviato |
| 4 | go2rtc | Dal PC, non dal Pi: `curl.exe -s -o NUL -w "%{http_code}" http://<IP del Pi>:1984/api/streams` dà `401`. Dal Pi risponde `200`, perché go2rtc non chiede la password a chi si collega dalla stessa macchina. Poi il video della camera in Home Assistant |
| 5 | Diun | `docker logs diun --tail 5 2>&1 \| sed 's/\x1b\[[0-9;]*m//g'` mostra `Jobs completed` con `failed=0`. Il `sed` toglie i codici dei colori, senza i quali un `grep` sui nomi dei campi non trova niente |
| 6 | Redis di Immich | Immich si apre e la pagina dei lavori in coda si carica. Gli avvisi `missing 'error' handler on this Redis client` durante il riavvio sono normali |
| 7 | Unbound | `docker exec unbound drill -p 5335 example.com @127.0.0.1` dà `NOERROR`, e lo stesso con `dnssec-failed.org` dà `SERVFAIL`, segno che la verifica delle firme DNSSEC funziona |
| 8 | Pi-hole | Le verifiche 1 e 2 della pagina sul [DNS](dns.md) |
| 9 | Home Assistant | La sezione qui sotto |

Due note:

- **DuckDNS**: se scrive il registro su file (opzione `LOG_FILE=true`), il registro del container resta vuoto, e `docker logs duckdns` non dice niente. Si legge il file: `tail -3 ~/docker/data/duckdns/duck.log`
- **Redis di Immich** sta nel compose di Immich, in una sottocartella, e lì ogni `docker compose` vuole anche `--env-file ../.env`, per leggere le variabili del compose principale

Mentre Pi-hole si riavvia, la casa resta senza DNS per qualche secondo. Se non ripartisse, l'unica via d'uscita è impostare a mano un DNS sul PC da cui si lavora. Perché il router non faccia da riserva è spiegato nella [voce 2](controlla.md) di Controlla.

## Home Assistant

È l'ultimo perché è il più delicato. Esce una versione al mese, e ognuna può modificare il comportamento di un'integrazione.

**Prima**

- Leggere le note di rilascio di **tutte** le versioni saltate, dalla tua all'ultima, nella sezione "Backward-incompatible changes", cercando le integrazioni che usi. Quelle aggiunte dall'interfaccia non compaiono nei file YAML; l'elenco completo, solo i nomi, viene da qui:

  ```bash
  sudo python3 -c 'import json; d=json.load(open("/home/pi/docker/data/homeassistant/.storage/core.config_entries")); print(sorted({e["domain"] for e in d["data"]["entries"]}))'
  ```

  A dicembre 2026 ne è uscita una che avevo dimenticato, quella del router.
- Controllare che il backup della notte esista ([voce 22](controlla.md))
- Annotare gli errori che il registro mostra già adesso, raggruppati per componente, per confrontarli dopo:

  ```bash
  grep -oE '(ERROR|WARNING) \([^)]*\) \[[^]]+\]' ~/docker/data/homeassistant/home-assistant.log | sed -E 's/\([^)]*\) //' | sort | uniq -c | sort -rn | head -15
  ```

Qui il backup conta davvero. Se la versione nuova ha già convertito il database, rimettere la vecchia con `:rollback` può non bastare, perché la vecchia non sa leggere il formato nuovo, e allora si torna indietro solo dal backup.

**Durante**

Al primo avvio dopo un salto di versione, Home Assistant può impiegare qualche minuto a convertire il database. Non riavviarlo mentre lavora.

**Dopo**

- Il container è `healthy` e l'interfaccia si apre
- Gli errori del registro, raggruppati per frequenza, sono gli stessi di prima e non di più
- Una notifica di prova arriva davvero
- I sensori rispondono. In Tools > Template, per ogni integrazione importante, questo conta le entità non disponibili e deve dare `0`:

  ```
  {{ integration_entities('<integrazione>') | select('is_state', 'unavailable') | list | count }}
  ```

- In Settings > Devices & services nessuna integrazione è in "Needs attention", a parte quelle di un dispositivo spento
- Le integrazioni e le card non ufficiali funzionano ancora. Sono le prime a rompersi quando Home Assistant cambia qualcosa. Un'avvertenza nel registro che cita `homeassistant.const` o `config_entries` dice da quale versione una di loro smetterà di caricarsi. A dicembre 2026 una scadeva con la 2027.5, e la sua versione nuova ha risolto. Dalla 2026.11 si aggiornano dal Marketplace, in Settings, che ha preso il posto di HACS. Le aggiorno una alla volta e non insieme a Home Assistant, così se qualcosa si rompe so da cosa dipende

## Riavvio finale

La sessione si chiude riavviando il Pi. È la prova che ogni container aggiornato riparte da solo, e un problema si vede adesso, con la sessione ancora aperta. Finché Pi-hole non riparte, la casa resta senza DNS. Dopo il riavvio:

```bash
docker ps -a --format '{{.Names}}  {{.Status}}' | sort
```

Sono tutti `Up`, a parte i servizi spenti di proposito, e quelli con un controllo di salute sono `healthy`. Qualche minuto dopo arriva anche l'avviso del riavvio ([voce 21](controlla.md)).

## Cosa resta fuori dalla sessione

- **Immich** ha la versione fissata nel `.env`. Diun sorveglia quindi un'etichetta che non cambia mai e non segnala mai una versione nuova. Si aggiorna a parte, come spiegato nella pagina su [Immich](immich.md)
- **WireGuard** (wg-easy) è fissato alla versione principale 14, che è stata abbandonata. Dopo la prima versione non è uscita nessuna correzione, e Diun non ha niente da segnalare. Le parti senza correzioni sono quelle dell'interfaccia web, raggiungibile solo da casa o dalla VPN; la cifratura la fa il modulo WireGuard del kernel. Il passaggio alla 15, che è una riscrittura, lo preparo a parte
- **I servizi spenti** non li sorveglia Diun, che guarda solo i container accesi, e si aggiornano quando li accendo
