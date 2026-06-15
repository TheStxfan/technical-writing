# Guida Introduttiva a DataMuncher 3000

DataMuncher 3000 è uno script legacy per il processamento massivo di file CSV.
Questa guida ti aiuterà a configurare l'ambiente ed eseguire il primo test.

## Prerequisiti

Prima di iniziare, assicurati di avere installato:

* **Python 3.8** o superiore.
* Accesso al terminale (PowerShell o Bash).

## Installazione

```bash
git clone https://github.com/tuo-user/corso-tech-writing.git
cd corso-tech-writing
```

## Primo Avvio ("Hello World")

Per verificare che tutto funzioni, prova a lanciare lo script principale.
Attenzione: Senza configurazione, questo comando fallirà (è normale!).

```bash
python3 src/main.py
```

Dovresti vedere un errore relativo alla variabile d'ambiente mancante. Vai alla sezione [Configurazione](../references/config-options.md) per risolvere.