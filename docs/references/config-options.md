# Configurazione Avanzata

Il sistema utilizza variabili d'ambiente per gestire i segreti.

## Variabili d'Ambiente

| Variabile | Obbligatoria | Descrizione | Default |
| :--- | :---: | :--- | :--- |
| `API_KEY_SECRET_V2` | **Sì** | La chiave segreta per sbloccare il flusso canalizzatore. | N/A |
| `DEBUG_MODE` | No | Se impostato a `true`, stampa log prolissi. | `false` |
| `MAX_RETRIES` | No | Numero di tentativi in caso di errore 99. | `3` |

  
> **ATTENZIONE:** Non committare mai la tua `API_KEY_SECRET_V2` nel repository git!
> Usa un file `.env` locale o le variabili del tuo sistema operativo.

## Codici di Errore

| Errore | Descrizione | Soluzione |
| :---: | :--- | :--- |
| `99` | Il flusso canalizzatore è scarico | Ricaricare il condensatore di flusso |