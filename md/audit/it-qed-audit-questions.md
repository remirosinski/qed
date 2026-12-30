# Fare un audit con il QED

La griglia di audit che segue passa un progetto digitale al vaglio delle 8+1 Leggi. Ogni Legge vi pone alcune domande di diagnosi e propone le sue leve, piste d'azione e non le regolazioni della cabina di pilotaggio. 2 usi, secondo il tempo di cui disponete: la lettura delle sole domande, che basta a far emergere ciò che nessuno aveva guardato, e il punteggio da 0 a 5 su ogni Legge, che dà il profilo del progetto e permette di confrontarlo con sé stesso, 6 mesi più tardi.

Si presta anche all'uso che questo libro rivendica: affidatene il testo a un assistente, con ciò che sapete del vostro progetto, e, dopo avervi risposto voi stessi, chiedetegli di rispondere a sua volta per vedere cosa trova. Voi terrete la decisione, lui terrà la lista. Prima di affidargli il vostro progetto, toglietene i nomi: la sezione «[Interrogare questo libro con un'IA](https://github.com/remirosinski/qed/blob/main/md/it-quantum-expansive-design-qed.md#passage-interroger_ce_livre_avec_une_ia)» dice cosa tenere per voi.

## Legge 0: prima l'intenzione
*Tutto parte da un'intenzione, prima di qualsiasi schermo. La fiducia si progetta fin dall'origine.*

Domande
- L'intenzione è scritta prima del primo mockup?
- Si sa perché il prodotto esiste, e per chi, prima di scegliere la soluzione?
- La fiducia è progettata fin dall'inizio?

Leve
- Formulare l'intenzione e il problema prima di qualsiasi interfaccia.
- Distinguere ciò che si sa da ciò che si suppone.

## Legge 1: la sostanza e la forma, insieme
*La sostanza e la forma sono inseparabili. Anche il design e il codice.*

Domande
- Il design e il codice sono pensati insieme?
- Una decisione d'interfaccia conosce il suo costo di realizzazione, e una scelta di codice il suo effetto sull'interfaccia?
- Il debito d'esperienza è nominato e scelto?

Leve
- Linguaggio comune design ↔ sviluppo (token, sistema condiviso).
- Decidere il debito con cognizione di causa, rimborsarlo a ogni iterazione.
- Rendere il rifiuto, la disiscrizione e la disdetta semplici quanto il consenso, l'iscrizione e l'abbonamento.

## Legge 2: l'influenza del contesto
*Il contesto cambia tutto ciò che si vive di un'interfaccia. Una buona esperienza si adatta, e resta utilizzabile quando le condizioni peggiorano.*

Domande
- L'esperienza risponde al contesto osservabile (luogo, momento, dispositivo, rete, cultura) piuttosto che a un utente medio?
- Il prodotto resta utilizzabile quando la rete è lenta o l'attenzione è altrove?
- Il prodotto si attiene al contesto che può osservare, senza indovinare uno stato interiore?

Leve
- Progettare i casi degradati come casi primari.
- Basarsi sull'osservabile, non sull'inferenza fragile.

## Legge 3: la coerenza a tutte le scale
*Gli stessi motivi si ripetono dal dettaglio al sistema. Alcuni strati evolvono in fretta, altri lentamente.*

Domande
- I pattern sono coerenti dal componente all'intero sistema?
- Si sa cosa può cambiare in fretta e cosa deve restare stabile?
- Un cambiamento locale rispetta l'intero sistema?

Leve
- Coerenza tramite motivi riutilizzabili.
- Separare gli strati rapidi dagli strati lenti, rispettare ogni ritmo.

## Legge 4: l'accesso per tutti
*L'esperienza si rivolge a umani molto diversi, e ormai anche a macchine. Prima gli umani.*

Domande
- Si sa chi questo design esclude (disabilità, contesto, cultura)?
- I motori di ricerca, gli assistenti e gli agenti possono leggere, citare e usare il prodotto?
- Quando un'IA agisce, si sa chi decide e chi ne risponde?

Leve
- Rendete prima il prodotto accessibile alle persone. Ciò che farete poi per le macchine gioverà anche a loro.
- Architettura di responsabilità: reversibilità, tracciabilità, permessi secondo il ruolo dell'IA.

## Legge 5: il ricordo
*Si ricordano il picco e la fine. L'emozione fa la memoria.*

Domande
- Il picco e la fine dell'esperienza sono progettati?
- La risonanza cercata serve l'utente, senza trattenerlo contro il suo interesse?
- La macchina ammette ciò che non sa, piuttosto che lusingare o inventare?

Leve
- Curare i momenti di svolta (onboarding, fine, successo).
- Assumere i propri limiti, prevedere pause, invitare ad andare a vedere altrove.
- Sottoporre ogni procedimento di persuasione alla prova del vetro: funzionerebbe ancora se la persona lo vedesse, e potrebbe allora resistervi?

## Legge 6: l'adattamento continuo
*Un prodotto vivo resta aperto. Impara e si rinnova, senza mai disorientare chi lo usa.*

Domande
- Il prodotto impara senza disorientare chi lo usa?
- L'adattamento segue regole che il team padroneggia?
- L'utente conserva i suoi punti di riferimento quando tutto cambia intorno a lui?

Leve
- Adattamento governato: regole esplicite, punti di riferimento stabili.
- Far evolvere senza rompere la mappa mentale dell'utente.

## Legge 7: la rete vivente
*Nessun prodotto esiste da solo. La sobrietà è un atto di design.*

Domande
- Si conoscono gli effetti del prodotto sul suo ecosistema e sugli altri prodotti?
- Il costo energetico è soppesato, in particolare per le elaborazioni agentiche?
- Ciò che si guadagna in cicli di lavoro è messo a confronto con l'energia che costa?

Leve
- Pensare gli effetti di rete e le esternalità come parte del deliverable.
- Ponderare esplicitamente il costo energetico.

## Legge 8: l'interfaccia che scompare
*Al culmine della sua arte, l'interfaccia scompare. Ma l'invisibile deve restare comprensibile e sotto controllo.*

Domande
- Ciò che scompare resta comprensibile per l'utente?
- L'utente mantiene il controllo su ciò che si decide senza di lui?
- La scomparsa alleggerisce l'esecuzione senza nascondere la decisione?

Leve
- Rendere visibile l'essenziale di ciò che agisce dietro le quinte.
- Preservare il controllo e la possibilità di riprendere in mano la situazione.

---

## Il grafico radar delle 8+1 Leggi

Dare un punteggio a una Legge significa collocarla su una scala da 0 a 5, la stessa per le 8+1 Leggi. Ogni punteggio descrive ciò che il team fa davvero:

- 0: nessuno ci ha pensato.
- 1: se ne parla, non si fa niente.
- 2: si fa, a volte.
- 3: si fa, ed è stato verificato una volta.
- 4: è mantenuto nel tempo.
- 5: è mantenuto, misurato, e la misura ha già cambiato una decisione.

Il punteggio non dice se la risposta è buona. Dice fin dove il team si è occupato della domanda. Per dare un punteggio a una Legge, prendete le sue 3 domande una per una. Per ciascuna, cercate chi se l'è posta, cosa è stato fatto, e cosa lo prova, un documento, uno schermo, una cifra. Collocatela poi sulla scala. La Legge prende il punteggio della sua domanda più debole. Non si fa la media: una domanda a 1 non si recupera con 2 domande a 5. Una domanda che ne pone diverse prende il punteggio della sua parte più debole. Una domanda che non riguarda il vostro prodotto si cancella, e non conta.

**Un esempio, la Legge 0 del portale di prenotazione delle sale** (l'esempio del radar e della pagina di decisione). L'intenzione è scritta prima del primo mockup? Sì, una nota di inquadramento datata, riletta a ogni versione: è mantenuto nel tempo, 4. Si sa perché il prodotto esiste, e per chi, prima di scegliere la soluzione? I reclami dell'accoglienza sono contati ogni mese, e questa cifra ha già fatto abbandonare una funzione: 5. La fiducia è progettata fin dall'inizio? I dati conservati sono elencati fin dall'inizio, e l'elenco è rivisto a ogni versione: 4. La Legge 0 vale quindi 4, il punteggio della sua domanda più debole. Lo si riporta sull'asse della Legge 0 del radar.

Un secondo esempio, la Legge 4 dello stesso portale. Si sa chi esclude il portale? Una prenotazione è fallita da tastiera, se ne parla, niente è corretto, quindi 1. Gli assistenti possono leggere il portale? I tag sono puliti, verificati una volta, quindi 3. Nessuna IA agisce nel portale, e la terza domanda si cancella. La Legge 4 vale 1.

Un'ultima regola mantiene la scala onesta. Ciò che supponete senza poterlo mostrare resta una supposizione, e il punteggio si ferma lì. Un punteggio senza osservazione non supera 2.

**Fate un audit dall'esterno?** Ciò che potete fare e vedere voi stessi nell'applicazione conta come un'osservazione: un gesto riuscito o fallito, un'attesa cronometrata, uno schermo catturato. Ciò che richiede il team resta supposto, e non supera 2. Il radar dice allora ciò che vive l'utente, non ciò che il team ha voluto. I 9 passi di «[Fare un audit senza il team (dall'esterno)](https://github.com/remirosinski/qed/blob/main/md/it-quantum-expansive-design-qed.md#fare-un-audit-senza-il-team-dallesterno)» danno una prova per Legge, e il modo di leggere la scala senza il team.

Riportate poi i 9 punteggi. Sul radar, ogni Legge ha il suo asse: segnate il punteggio sull'asse, poi unite i 9 punti. La forma disegna la firma del progetto, e gli avvallamenti mostrano dove agire per primo. Se un'IA ha aperto il progetto e dato un punteggio per conto suo, tracciate la sua linea con un altro colore: uno scarto di 2 punti o più si discute, e si tiene il più basso dei 2 punteggi finché non si è andati a vedere. Se ha avuto solo la vostra descrizione, tenete le sue obiezioni, non la sua linea. Nell'esempio delle pagine da stampare, l'IA è un agente che ha aperto il codice e gli schermi del portale.

Il radar non è un punteggio globale: 2 progetti dal totale simile possono avere punti di forza e debolezze opposti. Si leggono gli avvallamenti, non la media. Puntare a 5 ovunque non è un obiettivo. Un prodotto sceglie le Leggi che contano per lui, secondo il suo pubblico, il suo costo, le sue scadenze o la normativa: uno strumento interno usato da 10 esperti non ha le esigenze di un servizio pubblico. Ciò che conta è sapere perché un punteggio resta basso, e averlo scelto. Le altre scale del libro non vanno confuse con questa. Le leve della cabina di pilotaggio, come la vostra pratica di un'IA agentica, si collocano a un livello con un nome: si classificano, non ricevono un punteggio. L'Indice di Virtù, su 100, è un indicatore che si misura, non una regolazione.

### **Questo libro, in tutti i suoi formati**

Questa edizione italiana è disponibile liberamente, per gli umani come per i loro assistenti. Il formato più leggero è il Markdown. Eccoli tutti e 3:

* **PDF** (17 MB): https://github.com/remirosinski/qed/blob/main/pdf/it-quantum-expansive-design-qed.pdf

* **EPUB** (3 MB): https://github.com/remirosinski/qed/blob/main/epub/it-quantum-expansive-design-qed.epub

* **Markdown** (0,7 MB), per la lettura e l'interrogazione da parte di un'IA: https://github.com/remirosinski/qed/blob/main/md/it-quantum-expansive-design-qed.md

Riferimento quantistico del libro: **UFE-R-202612292005-QED**

È il numero di questa versione: la sigla dell'equazione del libro, la data e l'ora, poi la sigla del metodo.
