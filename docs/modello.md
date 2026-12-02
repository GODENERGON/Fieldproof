# Fieldproof — Il modello

> Versione 0.1 · dicembre 2026 · documento vivo, aggiornato a ogni decisione.

## 1. In una frase

**Fieldproof è un gioco in cui progetti soluzioni per orti veri: le provi nel gemello digitale, e le migliori vengono costruite e messe alla prova nella terra.**

Il gioco è la porta d'ingresso. La terra è il giudice.

## 2. L'idea centrale

Nell'era dell'AI le idee non sono più la risorsa scarsa: un modello ne genera mille in un minuto.
La risorsa scarsa è la **verifica nella realtà**: pochi posti nei campi, una stagione all'anno, dati misurati.

Fieldproof costruisce il suo valore esattamente lì:

- chiunque può proporre, con qualsiasi strumento (AI compresa);
- solo la terra assegna i titoli;
- ogni prova reale rende il gemello digitale più preciso, e quindi il gioco più vero.

## 3. Il ciclo

```
 ┌──────────────┐   ┌─────────────┐   ┌──────────────────┐   ┌────────────┐
 │ 1. PROBLEMA  │──▶│ 2. PROGETTO │──▶│ 3. PROVA VIRTUALE│──▶│ 4. SELEZIONE│
 │ dal campo    │   │ modello+    │   │ controlli,       │   │ posti      │
 │ o generato   │   │ scheda      │   │ simulazione, AI  │   │ limitati   │
 └──────▲───────┘   └─────────────┘   └──────────────────┘   └─────┬──────┘
        │                                                          │
 ┌──────┴───────┐   ┌─────────────┐   ┌──────────────────┐         │
 │ 7. CALIBRA-  │◀──│ 6. VERDETTO │◀──│ 5. PROVA SUL     │◀────────┘
 │ ZIONE + nuovi│   │ misurato vs │   │ CAMPO, con zona  │
 │ problemi     │   │ previsto    │   │ di controllo     │
 └──────────────┘   └─────────────┘   └──────────────────┘
```

1. **Problema.** Nasce dal campo (sensori, osservazioni) o dal motore dei problemi.
2. **Progetto.** Il giocatore crea una soluzione: modello 3D + scheda con le regole.
3. **Prova virtuale.** Tre filtri: controlli automatici → simulazione con previsione numerica → revisione AI.
4. **Selezione.** Ogni campo ha pochi posti per stagione. Sceglie il curatore, la community vota.
5. **Prova sul campo.** L'autore produce e spedisce. Protocollo standard con zona di controllo.
6. **Verdetto.** Misurato contro previsto. Punteggio, badge, scheda pubblica dei risultati.
7. **Calibrazione.** Lo scarto corregge il gemello del campo. Gli effetti collaterali diventano nuovi problemi.

## 4. Le entità

| Entità | Cos'è | Formato |
|---|---|---|
| **Campo** | Un orto reale della rete, con la sua scheda (quota, suolo, esposizione, clima) | `schemas/campo.schema.json` |
| **Cella** | Unità della griglia di simulazione (lato 0,5 m): quota, suolo, umidità, sole | interno al motore |
| **Pianta** | Specie o varietà con fabbisogni (acqua, luce, temperatura, gelo) | catalogo |
| **Attrezzo** | Oggetto del set di base, disponibile a tutti | come Soluzione |
| **Problema** | Sfida con contesto, metrica, valore di partenza, vincoli, posti | `schemas/problema.schema.json` |
| **Soluzione** | Modello 3D (glTF) + scheda regole (effetti, materiali, costo, distinta) | `schemas/soluzione.schema.json` |
| **Prova** | Esecuzione sul campo con protocollo, previsione e misure | `schemas/prova.schema.json` |
| **Lega** | Umani, Macchine, Aziende | campo della Soluzione |

Regola d'oro: **il motore simula la scheda, il modello 3D è solo aspetto.** Così gli oggetti dei giocatori restano gestibili, confrontabili e generabili anche da un modello locale.

## 5. I due orologi

| | Orologio virtuale | Orologio reale |
|---|---|---|
| Durata di una stagione | minuti | mesi |
| Problemi | infiniti, generati | pochi, preziosi |
| Cosa produce | allenamento, classifiche virtuali | titoli, badge, dati veri |
| Ritmo | ogni giorno | eventi rari ("Il verdetto di Costalunga") |

Il virtuale allena, il reale assegna i titoli. La lentezza del campo è ciò che dà valore ai verdetti.

## 6. Le tre leghe

| Lega | Chi propone | Cosa dimostra |
|---|---|---|
| **Umani** | Giocatori e maker, con qualsiasi strumento (AI compresa) | Il valore del giudizio e della conoscenza locale |
| **Macchine** | Modelli AI in loop autonomo (arena) | Quanto arriva l'AI da sola nel mondo fisico |
| **Aziende** *(dalla stagione 2)* | Prototipi e campioni commerciali | Se il prodotto funziona davvero, con dati pubblici |

Domanda guida, e notizia di ogni stagione: **chi coltiva meglio, le persone aiutate dall'AI o l'AI da sola?**

## 7. Il motore dei problemi

Un problema è una combinazione:

**problema = campo × coltura × periodo × obiettivo × vincolo**

Esempio: *Costalunga × fagioli × luglio × zero giorni di stress idrico × solo materiali di recupero.*

Fonti, in ordine di importanza:

1. **Anomalie dei sensori** — zone secche, ristagni, sbalzi termici, rilevati in automatico.
2. **Regole agronomiche** — fabbisogni delle piante confrontati con le condizioni del campo.
3. **Effetti collaterali** — ogni soluzione testata genera problemi nuovi (intasamento, costo, durata, ombra).
4. **Community e aziende** — problemi proposti, votati o sponsorizzati.
5. **Varianti AI** — combinazioni nuove proposte a partire dai modelli, filtrate dal curatore.

I problemi **reali** richiedono un valore di partenza misurato sul campo. I problemi **virtuali** possono usare campi immaginari.

## 8. La validazione

**Virtuale** (automatica, per tutti):

1. *Controlli* — dimensioni, stampabilità, materiali ammessi, ingombro, coerenza della scheda.
2. *Simulazione* — previsione numerica sulla metrica del problema, con intervallo di incertezza.
3. *Revisione AI* — critica, rischi, casi limite. **L'AI fa da revisore, non da giudice.**

**Reale** (per i selezionati):

- zona con la soluzione + **zona di controllo identica senza**;
- stessa durata e stesse misure per tutti, definite nel problema;
- sensori standard della rete, foto a intervalli regolari;
- sopralluogo finale del curatore (stato, durata, effetti collaterali).

## 9. Il punteggio

Per ogni prova reale:

| Componente | Peso indicativo | Cosa misura |
|---|---|---|
| Efficacia | 50% | Miglioramento misurato rispetto alla zona di controllo |
| Precisione della previsione | 20% | Quanto la previsione dell'autore era vicina al misurato |
| Costo e materiali | 15% | Costo, peso di materiale, recupero |
| Durata ed effetti collaterali | 15% | Stato a fine prova, danni o benefici collaterali |

La precisione della previsione premia chi capisce davvero il problema, non solo chi azzecca.

**Badge**: `Fieldproof n/N` = superata in n campi su N in cui è stata provata. Es. *Fieldproof 2/2* nella stagione 1.

## 10. La rete dei campi

| Campo | Quota | Attivazione | Note |
|---|---|---|---|
| Costalunga (Faedis) | ~600 m | Stagione 1 (2027) | Terrazzamenti, campo principale |
| Faedis | ~127 m | Stagione 1 (2027) | Pianura/collina, contrasto con Costalunga |
| OrtoDIo, Ronchi dei Legionari | da rilevare | Stagione 2 | **Orto fondatore**, semi antichi |
| Orto di Fabio e Sara, Ronchi dei Legionari | da rilevare | Stagione 2 | |
| Laboratorio 4, Vito d'Asio | da rilevare | Stagione 2 | Prealpi |
| Casa di Fabio Tommasino, Tarcento | da rilevare | Stagione 2 | |

Ogni campo ha: scheda compilata, rilievo del terreno, kit sensori standard, accordo scritto con chi ospita, posti dichiarati per stagione.

## 11. Il loop di progettazione: cosa abbiamo tenuto e cosa abbiamo tagliato

Abbiamo prima allargato l'idea il più possibile, poi tenuto solo ciò che serve al ciclo.

| Idea | Decisione | Perché |
|---|---|---|
| Ciclo problema → campo → calibrazione | **Tenuta, è il cuore** | È ciò che nessun altro può copiare |
| Validazione a tre filtri | **Tenuta** | L'AI da sola non è affidabile sulla fisica |
| Zona di controllo | **Tenuta** | Senza controllo il risultato non dice nulla |
| Leghe Umani + Macchine | **Tenuta dalla stagione 1** | L'arena AI costa poco e genera contenuto e notizia |
| Primo dominio: **acqua** | **Tenuta** | Misurabile, legata ai terrazzamenti, risultati in una stagione |
| Simulazione a griglia 2D | **Tenuta** | Il valore è nelle regole, non nella grafica |
| Pronostici sui verdetti (punti reputazione) | **Rinviata a v1.5** | Ottima per l'attesa tra i verdetti, non indispensabile |
| Lega Aziende | **Rinviata a stagione 2** | Serve prima credibilità del campo |
| Vista 3D, import glTF completo | **Rinviata a stagione 2** | Costosa; la scheda basta per simulare |
| Kit sensori per test a casa dei giocatori | **Rinviato** | Potente ma è un prodotto hardware a sé |
| Albero dei remix con crediti condivisi | **Rinviato** | Utile quando ci sarà volume |
| Realtà aumentata nell'orto vero | **Rinviata** | Bella, non necessaria al ciclo |
| Valuta di gioco, economia interna | **Tagliata** | Complessità senza valore per il ciclo |
| Token / blockchain | **Tagliata** | Aggiunge attrito e sfiducia |
| Altri domini (gelo, parassiti, suolo) | **Dopo l'acqua** | Uno alla volta, con metriche chiare |

## 12. Architettura tecnica (proposta)

- **Nucleo di simulazione** separato dalla grafica, deterministico, in **TypeScript**: gira nel browser per i giocatori e in Node da riga di comando per l'arena AI e i test. Un solo codice, nessuna duplicazione.
- **Client** web: griglia 2D su canvas nella v1; 3D con Three.js (glTF nativo) dalla stagione 2. Nessuna installazione, si condivide con un link.
- **Dati campo**: sensori della rete (scheda per l'orto, NUC) → serie storiche → file campo JSON.
- **Arena AI**: agenti che leggono il problema in JSON, propongono una soluzione JSON, la sottopongono al simulatore in modalità headless. Può usare modelli in cloud e il modello locale.
- **Formati**: tutto ciò che conta è JSON validato dagli schemi in `schemas/`. Il modello 3D è un allegato.

Sviluppo: architettura e specifiche con Claude; compiti piccoli e ben definiti delegabili al modello locale (dati, test, componenti ripetitivi).

## 13. Roadmap

| Fase | Periodo | Obiettivo | Prova di successo |
|---|---|---|---|
| **Stagione 0** | inverno 2026-27 | Schede di Costalunga e Faedis, sensori, prototipo del simulatore dell'acqua | L'acqua scorre tra le terrazze in modo credibile e divertente |
| **Sfida zero** | primavera 2027 | Prima sfida pubblica *senza gioco*: pagina, regole, scheda, premio | Almeno 10 proposte serie da sconosciuti |
| **Stagione 1** | 2027 | Gioco v1 (2D), leghe Umani e Macchine, posti sul campo nei 2 orti | Primi verdetti pubblicati, precisione del gemello misurata |
| **Stagione 2** | 2028 | 4 nuovi campi, lega Aziende, vista 3D, pronostici | Soluzioni Fieldproof n/6 |

## 14. Decisioni aperte

- Licenza dei progetti inviati (proposta: CC BY-SA).
- Numero di posti per campo nella stagione 1 (proposta: 3-4).
- Standard del kit sensori da replicare in tutti i campi.
- Accordo tipo con chi ospita un campo.
- Verifica disponibilità marchio e dominio "Fieldproof".
- Conferma tecnologia del client (TypeScript web proposto al posto di Godot).

## 15. Rischi principali

| Rischio | Mitigazione |
|---|---|
| Pochi partecipanti | Sfida zero prima del gioco; arena AI che produce contenuto anche senza pubblico |
| Una sola stagione è rumorosa (meteo dell'anno) | Zona di controllo, più campi, ripetizione negli anni |
| Gemello impreciso all'inizio | Precisione pubblica che migliora: diventa parte del racconto |
| Carico di lavoro sul curatore | Posti limitati, protocollo standard, sensori automatici |
| Credibilità con le aziende | Risultati sempre pubblicati, anche negativi; prove sponsorizzate etichettate |

## 16. Marchio

- **Fieldproof**: piattaforma e rete dei campi.
- **OrtoDIo**: orto fondatore e linea dei semi antichi ("tutto è nato a OrtoDIo").
- Badge: *Fieldproof n/N*.
