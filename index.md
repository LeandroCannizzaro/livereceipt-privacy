---
title: LiveReceipt - Privacy
---

[English version](en.html)

# Informativa sulla privacy di LiveReceipt

Ultimo aggiornamento: 1 dicembre 2026

Questa informativa riguarda l'app Android LiveReceipt (`com.livereceipt.app`), distribuita in versione di test, gratuita.
Titolare del trattamento: Leandro Cannizzaro. Contatto: leandro.cannizzaro@gmail.com.

## Dati che restano sul dispositivo

L'app fotografa scontrini e ne ricava importo, data, esercente, partita IVA e, se richiesto, articoli e categorie.
Immagini, dati letti, PDF, impostazioni e archivio delle sessioni sono salvati sul dispositivo. Password, chiavi API
e token di accesso sono salvati cifrati. LiveReceipt non ha un proprio server e non ha account utente.

Uno scontrino può contenere dati delicati, per esempio il codice fiscale o acquisti in farmacia.

Se il backup di Android è attivo, il sistema può copiare i dati dell'app nel tuo account Google.

## Permessi

- **Fotocamera:** per inquadrare e fotografare gli scontrini.
- **Rete:** per il riconoscimento nel cloud, l'invio di e-mail, gli accessi e i dati tecnici descritti sotto.

## Dati che possono uscire dal dispositivo

### Riconoscimento AI nel cloud

Il riconoscimento di base avviene sul dispositivo. L'immagine dello scontrino viene inviata a un provider AI quando
chiedi di rileggerla con l'AI, quando provi la configurazione (con un'immagine di esempio) oppure in automatico se hai
scelto una modalità che usa l'AI sugli scontrini incerti o sempre.

I provider selezionabili sono DeepSeek, Google Gemini, Anthropic, OpenAI, xAI, Mistral, OpenRouter o un server
indicato da te.

L'app non contiene chiavi API: il riconoscimento nel cloud funziona solo con una chiave che inserisci tu (o con un tuo
server). Se il provider selezionato non ha una chiave ma hai salvato una chiave Google Gemini, l'immagine va a Google
Gemini. Alcuni provider, per esempio DeepSeek, possono trattare i dati fuori dallo Spazio economico europeo.

Il provider tratta i dati secondo la propria informativa.

### Invio per e-mail e condivisione

Quando invii o condividi uno scontrino, PDF, testo e indirizzi passano al servizio che scegli (il tuo server di posta,
Microsoft, Google o un'altra app) e al destinatario.

### Accesso Microsoft o Google

I dati di accesso si inseriscono nelle pagine di Microsoft o Google. L'app conserva sul dispositivo i token necessari.

### Dati tecnici raccolti dai componenti inclusi

- **Google ML Kit** (lettura del testo): il testo viene riconosciuto sul dispositivo, ma il componente invia a Google
  informazioni sul dispositivo e sull'app, prestazioni e diagnostica
  ([dettagli](https://developers.google.com/ml-kit/android-data-disclosure)).
- **Microsoft ONNX Runtime** (modelli di riconoscimento): può inviare a Microsoft dati tecnici di utilizzo
  (telemetria).

L'app non contiene pubblicità. Lo sviluppatore non vende i dati e non riceve statistiche proprie sul tuo utilizzo;
Google Play può mostrargli dati aggregati su installazioni e arresti anomali.

## Finalità

I dati servono solo al funzionamento delle funzioni descritte, che scegli tu di usare.

## Conservazione e cancellazione

I dati sul dispositivo restano finché non li cancelli. Eliminando uno scontrino nell'app si cancellano le sue immagini,
il suo PDF e le sue copie nell'archivio delle sessioni; con l'ultimo scontrino di una sessione già chiusa si cancella
l'intera cartella della sessione. All'avvio l'app rimuove anche i file rimasti senza scontrino (per esempio dopo
eliminazioni fatte con versioni precedenti o acquisizioni annullate), se non sono stati modificati da almeno un'ora.

**Possono invece restare:** i PDF che riuniscono più scontrini, i file .zip già esportati, i dati diagnostici di una
sessione che ha ancora altri scontrini o che non ne ha mai salvato uno, e ciò che hai inviato o condiviso. Le versioni
di test precedenti non cancellavano i file: aggiorna l'app.

Per cancellare tutto ciò che l'app conserva sul dispositivo usa Impostazioni di Android › App › LiveReceipt ›
Spazio di archiviazione › Cancella dati, oppure disinstalla l'app. Eventuali copie di backup si gestiscono dal tuo
account Google; per le copie inviate a terzi rivolgiti a loro.

## Sicurezza

Le connessioni ai provider AI, Microsoft e Google sono cifrate. La cifratura verso un server di posta dipende dalle
impostazioni che scegli.

## Minori

L'app è destinata a maggiorenni.

## I tuoi diritti

Puoi scrivere a leandro.cannizzaro@gmail.com per accesso, rettifica, cancellazione, limitazione od opposizione. Lo sviluppatore
non possiede copie dei tuoi scontrini, salvo quelle che gli invii tu. Puoi rivolgerti al Garante per la protezione
dei dati personali.

## Modifiche

Le modifiche a questa informativa sono pubblicate in questa pagina, con la nuova data.
