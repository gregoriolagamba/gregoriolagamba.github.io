---
title: "ComboCard: le carte napoletane in tempo reale, ognuno dal proprio telefono"
slug: "combocard-gioco-di-carte-napoletane-in-tempo-reale"
date: 2026-12-02T23:00:00+01:00
draft: false
summary: "Le carte napoletane, un tavolo di amici e un telefono a testa. Ti racconto ComboCard, il mio nuovo gioco multiplayer: come si gioca, come l'ho costruito con l'AI e come installarlo sul telefono. Si gioca con crediti senza valore reale."
author: "Gregorio La Gamba"
description: "Il mio nuovo progetto: un gioco di carte napoletane per più giocatori, con crediti di gioco senza valore reale. Come si gioca, come è fatto, come l'ho costruito con l'AI e come installarlo sul telefono."
tags: ["ComboCard", "carte napoletane", "gioco di carte", "PWA", "AI", "software development"]
categories: ["Progetti"]
cover:
  image: "images/posts/combocard-cover.jpg"
  alt: "Tre schermate di ComboCard: l'accesso, la cartella durante una partita e la lobby con il codice"
  caption: ""
  relative: false
  hidden: false
keywords: ["ComboCard", "gioco di carte napoletane online", "gioco multiplayer", "progressive web app", "sviluppo assistito da AI", "installare PWA"]
ShowToc: true
TocOpen: false
schema: "Article"
weight: 4
---

## Un gioco da tavolo, sul telefono

**ComboCard** è un gioco di carte napoletane per più giocatori, in tempo reale: si estraggono le carte, si completano le combinazioni e si ottengono i crediti in palio. **Si gioca con crediti di gioco, senza valore reale.**

L'idea si spiega in fretta: è parente della tombola, ma al posto dei numeri ci sono le 40 carte del mazzo italiano. Funziona sia quando si è tutti nella stessa stanza, ognuno con il proprio telefono, sia quando si è a distanza.

Puoi provarlo su **[combocard.it](https://combocard.it/)**. È un progetto giovane: se qualcosa non ti torna, scrivi a [info@combocard.it](mailto:info@combocard.it).

> 😴 **Se vedi uno schermo nero, niente paura: il gioco stava facendo un pisolino.**
> Quando per mezz'ora non gioca nessuno, ComboCard si addormenta. Il primo che arriva lo sveglia: compare una schermata nera con delle scritte in inglese. Non si è rotto niente e non devi fare nulla. Aspetta circa un minuto e il gioco arriva.

## Come si gioca

Ogni giocatore riceve una **cartella di 25 carte**, ordinata per valore (le righe) e per seme (le colonne). All'avvio della partita le cartelle vengono assegnate in ordine casuale e fatte il più possibile **diverse tra loro**, così è meno probabile che due giocatori completino la stessa combinazione con la stessa estrazione e si dividano il premio. Quando esce una carta che hai, si copre da sola: non devi segnare niente. In cima alla schermata, la striscia **«A un passo»** ti dice quali combinazioni ti mancano di una sola carta e quale carta ti serve.

{{< img src="/images/posts/combocard/partita.jpg" alt="La cartella di un giocatore durante la partita, con le carte già uscite coperte da un sigillo e la striscia «A un passo» in alto" width="320px" align="center" >}}

Al primo accesso parte un **breve tutorial** di dieci passi, sulla schermata vera di gioco e con una cartella di prova: puoi saltarlo, e riaprirlo quando vuoi dal pulsante **Tutorial** della Hall.

Chi completa per primo una combinazione ottiene una quota dei crediti in palio. Le quote qui sotto sono quelle predefinite:

| Combinazione | Cosa serve | Quota |
|---|---|---|
| **Tris** | 3 carte dello stesso valore | 10% |
| **Sequenza** | 4 valori consecutivi, di qualsiasi seme | 15% |
| **Scopa** | 5 carte dello stesso seme | 20% |
| **Napola** | 3 carte di un valore e 2 di un altro | 25% |
| **Combocard Reale** | 4 valori consecutivi dello stesso seme | 30%, e chiude la partita |

Ci sono poi alcune regole che rendono la partita più interessante:

- **Il Jolly.** Ne hai uno a partita: quando ti manca una sola carta, trasforma una carta della cartella in quella che serve. Non vale per la Combocard Reale e non può mai chiudere la partita.
- **L'estrazione a turno.** Chi crea la partita può far estrarre tutti, uno alla volta. Se non estrai in tempo la carta esce da sola e ricevi un cartellino giallo, poi rosso.
- **Il ritmo.** Chi crea la partita sceglie se giocarla in modo **Tranquillo**, **Normale** o **Veloce**: cambiano l'attesa tra una carta e l'altra e il tempo a disposizione per estrarre. Nel ritmo Tranquillo non ci sono i cartellini.
- **La pausa.** Chi crea la partita può metterla in pausa, per esempio per spiegare le regole a chi gioca per la prima volta: finché dura non escono carte e il tempo del turno si ferma.
- **Partite pubbliche o private.** Puoi creare una partita pubblica, aperta a tutti gli utenti online del gioco, oppure una partita privata, a cui gli amici accedono con un codice breve da copiare o condividere.
- **Rigioca.** A fine partita, con un tocco su **Rigioca con gli stessi**, si crea una nuova partita privata con gli stessi giocatori e le stesse regole: gli invitati hanno 10 minuti per entrare.
- **L'uscita anticipata.** Se lasci una partita già iniziata, perdi i crediti d'ingresso.

Questa è una sintesi: il **regolamento completo e preciso si trova dentro l'applicazione**, alla voce **Le regole**.

{{< img src="/images/posts/combocard/lobby.jpg" alt="La lobby di una partita con il codice da condividere e l'elenco dei giocatori" width="320px" align="center" >}}

Le carte meritano due parole: le illustrazioni derivano da un **mazzo napoletano stampato a Napoli nel 1875** da Luigi Pignalosa, oggi nella collezione del [British Museum](https://www.britishmuseum.org/collection/object/P_1875-1211-172-211), nelle fotografie disponibili su Wikimedia Commons.

## Installarlo sul telefono

ComboCard è una **PWA** (*Progressive Web App*): un sito che puoi aggiungere alla schermata Home e usare come un'app, a schermo intero e con la sua icona. Non serve passare da uno store. Per giocare serve comunque la connessione.

Il punto di partenza è lo stesso per tutti: apri [combocard.it](https://combocard.it/) dal telefono e tocca **Info e contatti**, in fondo alla schermata di accesso. Dopo l'accesso trovi lo stesso invito anche nella Hall, con il link **Installa**, che apre la stessa finestra.

{{< img src="/images/posts/combocard/accesso.jpg" alt="La schermata di accesso di ComboCard con il collegamento Info e contatti in basso" width="320px" align="center" >}}

### Android (Chrome)

1. In **Info e contatti**, cerca la sezione **Installa l'app**.
2. Tocca il pulsante **Installa l'app** e conferma la richiesta del browser.
3. Trovi l'icona di ComboCard tra le tue app.

Se il pulsante non compare, controlla di non averla già installata, oppure usa il menu di Chrome (i tre puntini) e cerca la voce per installare l'app o aggiungerla alla schermata Home.

{{< img src="/images/posts/combocard/installa-android.jpg" alt="Il pulsante Installa l'app nella finestra Info e contatti su Android" width="320px" align="center" >}}

### iPhone e iPad (Safari)

1. Apri il sito con **Safari**.
2. Tocca **Condividi** (il quadrato con la freccia in su).
3. Scorri e tocca **Aggiungi a Home**.
4. Tocca **Aggiungi**: l'icona di ComboCard compare sulla Home.

Gli stessi passi sono riportati anche dentro l'app. Per portare gli amici a giocare, nella Hall c'è l'icona di **condivisione** accanto a quella di uscita: prepara un breve messaggio con il link, da condividere o copiare.

{{< img src="/images/posts/combocard/hall.jpg" alt="La Hall di ComboCard con l'icona di condivisione in alto, il link Installa e la versione 3.9.1 in fondo" width="320px" align="center" >}}

{{< img src="/images/posts/combocard/installa-ios.jpg" alt="I passi per aggiungere ComboCard alla Home nella finestra Info e contatti su iPhone" width="320px" align="center" >}}

Quando esce una nuova versione, l'app te la propone e non la applica nel mezzo di una partita. Se durante la partita il collegamento va in ritardo, l'app se ne accorge da sola e te lo dice: con un tocco su **Segnala** puoi inviare i dettagli al supporto, dopo averli letti.

## Com'è fatto

Per chi è curioso, in breve:

- **Frontend:** React 19, Redux Toolkit, Tailwind CSS, build con Vite.
- **Backend:** Node.js ed Express, con **Socket.IO** per gli aggiornamenti in tempo reale.
- **Dati:** PostgreSQL.
- **Qualità:** test automatici su backend e frontend, test end-to-end con Playwright e controlli in CI. Prima di ogni push e di ogni pull request una verifica controlla che lint e test passino e che le righe modificate siano coperte dai test al 100%.

Ogni dispositivo riceve solo ciò che il suo giocatore può vedere. Il mazzo e le cartelle degli altri non arrivano mai al browser. Estrazioni, vincoli di tempo e assegnazione delle quote sono tutte **decise dal server**.

## Costruirlo con l'AI, con delle regole

ComboCard è stato per me anche un banco di prova per lo sviluppo assistito da AI. Ho lavorato con **Claude**, l'assistente di Anthropic: circa 9 commit su 10 del repository lo riportano come coautore.

Quello che ho trovato utile non è semplicemente "far scrivere il codice all'AI", ma darle un contesto e dei confini:

- **Istruzioni di progetto** scritte nel repository: come salvare i dati, come autenticare, cosa un giocatore può vedere e cosa no.
- **Specifiche e piani** prima delle modifiche più grandi.
- **Protezioni automatiche** che bloccano, per esempio, la modifica dei file con i segreti, il push diretto sui rami principali e i push senza la verifica completa.
- **Test** che controllano anche le regole di prodotto (semplicità e pulizia della user interface, user experience ottimale, ..), non solo il codice.

L'AI ovviamente ha accelerato molto il tempo di realizzazione, ma le decisioni su cosa costruire, cosa non costruire e cosa accettare sono rimaste una responsabilità mia, umana.

## Le scelte che tutelano tutti

Un gioco con estrazioni casuali e "premi" va progettato tenendo conto di alcune considerazioni. Queste sono le linee guida che mi sono dato:

- **Crediti senza valore reale.** Si prendono gratis, non si comprano, non si convertono in denaro o beni e non si rimborsano. Un test automatico fallisce se nel codice compaiono, per esempio, una libreria di pagamento o simboli di valuta nelle schermate.
- **Solo utenti maggiorenni.** Alla registrazione si dichiara di avere almeno 18 anni.
- **Chiarezza sui dati.** Informativa sulla privacy e termini d'uso si accettano alla registrazione, e dall'app puoi eliminare il tuo account.

L'obiettivo è farlo diventare un passatempo tra amici, non un gioco che preveda scommesse o premi in denaro.

## Link utili

- 🎴 [Gioca su combocard.it](https://combocard.it/)
- 💻 [Codice sorgente su GitHub](https://github.com/org-gregoriolagamba-projects/combocard-game): consultabile e utilizzabile per scopi personali ed educativi, secondo la [licenza del progetto](https://github.com/org-gregoriolagamba-projects/combocard-game/blob/main/LICENSE)

Se lo provi, mi interessa sapere soprattutto **cosa ti è piaciuto e cosa miglioreresti** [Fammi sapere](/contact/).
