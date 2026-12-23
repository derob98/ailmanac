# Deprecazioni e migrazioni

> Source: https://derob98.github.io/ailmanac/it/docs/whats-new/deprecations · AILmanac (CC BY 4.0) · last verified 2026-11-30

Modelli ritirati, flag rinominati e modifiche incompatibili, con note di migrazione.

<LevelBadge level="intermediate" />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/about-claude/model-deprecations">
Le scadenze di deprecazione e i dettagli di migrazione arrivano da Anthropic e cambiano: confronta sempre date e sostituti con la documentazione ufficiale prima di migrare.
</VerifyNote>

I modelli vengono ritirati, i parametri rinominati, i comportamenti cambiano. Questa pagina tiene traccia delle **modifiche incompatibili** così gli aggiornamenti non ti colgono di sorpresa. Se sviluppi sull'API, dalle un'occhiata ogni tanto.

## Perché conta

Un ID di modello fissato prima o poi verrà **deprecato** e poi **rimosso**. Il codice che lo scrive a mano si rompe. Un po' di igiene evita le brutte sorprese alle 2 di notte.

## Regole di sopravvivenza

- **Leggi gli ID dei modelli dalla configurazione**, mai sparsi come valori letterali nel codice: così la migrazione è una modifica di una riga.
- **Segui gli annunci** per date di deprecazione e sostituti consigliati.
- **Rilancia le tue [valutazioni](/docs/foundations/evals)** quando cambi modello: il comportamento può cambiare anche con un modello "più nuovo e migliore".
- **Testa prima della scadenza**, non dopo la rimozione.

## Tipi comuni di cambiamento

| Cambiamento | Esempio | Cosa fare |
|---|---|---|
| Modello ritirato | Un vecchio ID di modello smette di funzionare | Passa al successore consigliato; riesegui le valutazioni |
| Parametro sostituito | Un controllo di ragionamento/budget sostituito da `effort` | Aggiorna le chiamate; vedi [Thinking e Effort](/docs/api/thinking-and-effort) |
| Cambio del default | Un nuovo modello/comportamento predefinito | Fissa la scelta in modo esplicito; verifica che i prompt funzionino ancora |
| Aggiornamento di endpoint/SDK | Nuova versione major dell'SDK | Leggi la guida alla migrazione; aggiorna in modo deliberato |

## Da tenere d'occhio

Il calendario ufficiale è sulla [pagina ufficiale delle deprecazioni dei modelli](https://platform.claude.com/docs/en/about-claude/model-deprecations): conferma lì le date prima di migrare. Anthropic dà almeno 60 giorni di preavviso prima di ritirare un modello rilasciato pubblicamente.

### Modelli deprecati

Due modelli Claude rilasciati pubblicamente hanno una data di ritiro in calendario (verificato il 30 novembre 2026):

| ID del modello | Deprecato | Ritiro | Sostituto consigliato da Anthropic |
|---|---|---|---|
| `claude-sonnet-4-5-20250929` | 30 settembre 2026 | **30 novembre 2026** | `claude-sonnet-5-5` |
| `claude-opus-4-5-20251101` | 23 novembre 2026 | **22 gennaio 2027** | `claude-opus-5-5` |

Due dettagli facili da perdere:

- **Anche i nomi brevi spariscono.** Gli avvisi di Anthropic dicono che ogni ritiro include l'ID dello stesso modello senza data, quindi `claude-sonnet-4-5` e `claude-opus-4-5` non sono una via d'uscita.
- **La data di Sonnet 4.5 è proprio il 30 novembre 2026.** Quando questa pagina è stata controllata quel giorno, la tabella di stato diceva ancora *Deprecated*. Considera rotto qualsiasi ID ancora fissato, senza aspettare che l'etichetta cambi. Queste date riguardano le piattaforme gestite da Anthropic; [le piattaforme dei partner stabiliscono le proprie](https://platform.claude.com/docs/en/about-claude/model-deprecations#overview).

Nessuno dei due passaggi è una semplice sostituzione dell'ID: i sostituti rifiutano diverse cose che i modelli 4.5 accettavano. Segui le guide ufficiali per [Opus 4.5 → Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide#migrating-from-claude-opus-45) e [Sonnet 4.5 → Sonnet 5.5](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide#migrating-from-sonnet-45).

Deprecato anche `claude-mythos-preview`, disponibile solo su invito (deprecato il 9 giugno 2026, data di ritiro ancora da annunciare): passa al modello attuale con verifica obbligatoria, che dal 9 novembre 2026 è `claude-mythos-5-2`. (`claude-mythos-5` e `claude-mythos-5-1` sono entrambi ancora Active, ma ciascuno ha una propria guida alla migrazione che rimanda più avanti nella catena, quindi migrare due volte è lavoro sprecato.)

### Appena superati: Fable 5.1 e Mythos 5.1

**Il 9 novembre 2026 sono usciti `claude-fable-5-2` e `claude-mythos-5-2`**, e le due pagine ufficiali ora descrivono i predecessori in modo diverso. La [panoramica dei modelli](https://platform.claude.com/docs/en/models/overview) elenca `claude-fable-5-1` tra i **"Legacy models (still available)"**; la [tabella di stato](https://platform.claude.com/docs/en/about-claude/model-deprecations#model-status) lo elenca ancora come **Active**, senza deprecazione annunciata e con un limite minimo di ritiro non prima del 1° settembre 2027. Entrambe le letture sono coerenti con il vocabolario di Anthropic — *Legacy* significa "non riceve più aggiornamenti e potrebbe essere deprecato in futuro", un gradino prima di *Deprecated* — ma le pagine non dicono la stessa cosa, quindi cita la tabella di stato quando una data conta.

Caso insolito: non c'è alcun motivo di costo per aspettare. **Fable 5.2 costa meno di Fable 5.1** (8/40 $ contro 10/50 $), il primo rilascio intermedio di un modello di punta Claude in cui succede. Inoltre non è una semplice sostituzione dell'ID: il controllo sul prefisso dei blocchi di thinking, che con Fable 5.1 dava errore solo sugli account creati dal 31 agosto 2026 in poi, ora restituisce un **400 su ogni account**, quindi un harness che modifica la cronologia della conversazione può funzionare senza problemi oggi e rompersi subito dopo il cambio. Vedi [Claude Fable 5.2: guida alla migrazione](/docs/models/fable-5-2-field-guide) per tutte e quattro le modifiche incompatibili e l'ordine di migrazione.

`claude-haiku-4-5-20251001` è il prossimo ID da tenere d'occhio, ed è l'unico modello ancora **Active** **oltre** la prima data possibile di ritiro: quel limite era il **15 ottobre 2026** ed è passato. Haiku 4.5 compare anche tra i **modelli legacy** nella panoramica dei modelli, con un successore diretto in `claude-haiku-5-5` (rilasciato il 7 ottobre 2026). Al 30 novembre 2026 la tabella di stato ufficiale lo elenca ancora come **Active**, senza deprecazione annunciata, quindi le due letture non sono in conflitto: "legacy", nel vocabolario del ciclo di vita di Anthropic, significa *non riceve più aggiornamenti e può essere deprecato in futuro*, un gradino prima di "deprecated". Una data "non prima del" che arriva è un segnale per pianificare, non un'interruzione: Anthropic si impegna a un preavviso di almeno 60 giorni, e quel conto parte quando l'avviso viene pubblicato, non quando passa la data limite. I due modelli 4.5 sono gli esempi concreti: il limite di Sonnet 4.5 era il 29 settembre 2026, l'avviso è uscito il 30 settembre e il ritiro è arrivato due mesi dopo; l'avviso di Opus 4.5 è uscito il 23 novembre, un giorno *prima* del limite del 24 novembre, con ritiro 60 giorni dopo l'avviso. Se fissi questo ID, la migrazione ora va pianificata più che osservata — e non è una semplice sostituzione dell'ID: vedi [Claude Haiku 5.5: la soglia di prezzo dei 100K](/docs/models/haiku-5-5-the-100k-price-cliff) per le cinque modifiche che restituiscono 400 e le sei che restituiscono 200. Confronta con la [tabella ufficiale di stato dei modelli](https://platform.claude.com/docs/en/about-claude/model-deprecations#model-status) prima di migrare.

### Ritirati di recente

- `claude-opus-4-1-20250805` (Opus 4.1) è stato **ritirato il 5 agosto 2026**: passa a `claude-opus-4-8` (o direttamente a `claude-opus-5`).
- `claude-opus-4-20250514` (Opus 4) e `claude-sonnet-4-20250514` (Sonnet 4) sono stati **ritirati il 15 giugno 2026**: i sostituti indicati da Anthropic sono ora rispettivamente `claude-opus-4-8` e `claude-sonnet-5-5`. La colonna dei sostituti nella pagina ufficiale viene aggiornata a ogni nuovo modello, quindi rileggila invece di fidarti di un sostituto annotato mesi fa.

Le chiamate a un ID ritirato ora restituiscono un errore API. Se il tuo codice ne fissa ancora uno, è la prima cosa da sistemare.

### Deprecazioni di parametri

I parametri di campionamento `temperature`, `top_p` e `top_k` stanno per sparire, e **ora ci sono due regole diverse a seconda della versione dell'API che invii.**

- **Con `anthropic-version: 2023-06-01`** (quella inviata da ogni SDK major rilasciato prima del 21 ottobre 2026): sui **modelli della generazione Claude 4.7 e successivi** — Opus 4.7, Opus 4.8, Opus 5, Opus 5.5, Sonnet 5, Sonnet 5.5, Haiku 5.5, Fable 5, Fable 5.1, Fable 5.2, Mythos 5, Mythos 5.1, Mythos 5.2 — **e su Claude Mythos Preview**, impostarne uno a un valore **non predefinito** restituisce un **errore 400**. I valori predefiniti sono accettati e i modelli più vecchi accettano ancora valori non predefiniti. Guarda i numeri di versione, non i nomi: **Haiku 5.5 rifiuta** i valori di campionamento non predefiniti, mentre il più vecchio **Haiku 4.5 li accetta ancora**, come Opus 4.6 e Sonnet 4.6.
- **Con `anthropic-version: 2026-10-21`**: i tre parametri sono **rimossi**. Inviarne uno restituisce un **400 su ogni modello, anche con il valore predefinito del parametro**. Le ultime major degli SDK e la CLI `ant` li hanno tolti dai tipi di richiesta e dai flag.

In ogni caso la soluzione è la stessa: ometti tutti e tre e orienta il comportamento con il [prompting](/docs/prompting/prompting-claude) e con [Thinking e Effort](/docs/api/thinking-and-effort). L'unico caso senza sostituto è una temperatura *volutamente abbassata* su un modello più vecchio che la rispetta ancora: le opzioni documentate da Anthropic sono smettere di inviare il parametro oppure tenere quella richiesta su `2023-06-01`. Il quadro completo su quale versione stai usando e cosa cambia con essa: [API Version 2026-10-21](/docs/api/api-version-2026-10-21).

Confronta sempre gli ID dei modelli con la tabella [Modelli e prezzi attuali](/docs/whats-new/models-and-pricing); se usi un ID più vecchio, pianifica una migrazione.

## Prossimi passi

- [Errori, rate limit e affidabilità](/docs/api/errors-and-rate-limits)
- [Modelli e prezzi attuali](/docs/whats-new/models-and-pricing)
- [Valutare la qualità dell'IA (Evals)](/docs/foundations/evals)
