
# Come aggiungere una nuova sorgente dati

!!! warning "Attenzione ai percorsi Windows"
Se stai usando DataMuncher su Windows, ricorda di usare il doppio backslash (`\\`) nei percorsi JSON.

Esempio: `"path": "C:\\Data\\NuoviClienti"`

Questa guida spiega come configurare DataMuncher per ingerire file CSV da una nuova cartella.

## Procedura

1. **Apri** il file di configurazione `config_prod.json`.
2. **Individua** l'array `"sources"`.
3. **Aggiungi** un nuovo oggetto JSON con i seguenti campi:

 ```json
 {
 "path": "/var/data/nuovi_clienti",
 "format": "csv",
 "active": true
 }
 ```

4. **Salva** il file.
5. **Riavvia** il servizio per applicare le modifiche:

```bash
systemctl restart datamuncher
```

## Verifica

Per confermare che la sorgente sia attiva, controlla i log:

```bash
tail -f /var/log/datamuncher.log
```  

Dovresti vedere il messaggio: `[INFO] New source detected: /var/data/nuovi_clienti`.

!!! tip "Performance"
Se aggiungi più di 10 sorgenti contemporaneamente, aumenta la RAM dedicata nel file `.env`.