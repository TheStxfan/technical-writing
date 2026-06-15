# Risoluzione Problemi Comuni

Se DataMuncher non si avvia o si comporta in modo strano, controlla questa lista prima di aprire un ticket.

## Tabella Errori Rapida

| Codice Errore | Messaggio Log | Possibile Causa | Soluzione Rapida |
| :--- | :--- | :--- | :--- |
| **101** | `File not found` | Percorso errato nel JSON. | Controlla i path assoluti. |
| **500** | `Memory Error` | File CSV troppo grande (> 1GB). | Usa lo script `split_csv.py`. |  

## Focus: Errore 99 (Flusso Canalizzatore)

### Sintomo

Il programma si avvia, processa le prime righe, poi crasha con:

> `ValueError: Errore 99: Il flusso canalizzatore è scarico`

### Causa Principale  

Questo errore si verifica quando la variabile d'ambiente `API_KEY_SECRET_V2` non è impostata o è scaduta. Il "Flusso" è una metafora per la connessione API autenticata.

### Soluzione

1. Verifica che la variabile sia presente:

 ```powershell
 echo $env:API_KEY_SECRET_V2
 ```

2. Se è vuota, impostala nuovamente (vedi [Configurazione](config-options.md)).
3. Se è piena, contatta l'amministratore per rinnovare il token.