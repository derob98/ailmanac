# Reflect e Focus

> Source: https://derob98.github.io/ailmanac/it/docs/claude-app/reflect-and-focus · AILmanac (CC BY 4.0) · last verified 2026-12-20

Il riepilogo mensile di Claude, i promemoria per le pause e le ore di silenzio — cosa mostrano, come dipendono dalla memoria e il compromesso sulla privacy da capire.

<LevelBadge level="beginner" />

<VerifyNote lastVerified="2026-12-20" source="https://support.claude.com/en/articles/15672559-see-your-monthly-recap">
Il riepilogo mensile è disponibile a tutti, ma i promemoria per le pause e le ore di silenzio sono ancora in beta e il layout delle Impostazioni sta cambiando. I percorsi esatti, la disponibilità dei piani e ciò che il riepilogo mostra possono cambiare — controlla le Impostazioni e il centro assistenza per il comportamento attuale.
</VerifyNote>

<Callout type="objectives" items={["Capire cosa mostra Claude Reflect nel riepilogo mensile — e cosa no", "Vedere perché dipende dalla memoria attiva", "Configurare i promemoria per le pause e le ore di silenzio in Impostazioni → Benessere (Wellbeing)", "Valutare il reale compromesso sulla privacy prima di attivarlo", "Sapere come leggere le statistiche d'uso senza farsene condizionare"]} />

Il **9 luglio 2026** Claude ha aggiunto in beta due funzioni discretamente personali: **Reflect** (un riepilogo mensile di come usi Claude) e i **promemoria per le pause e le ore di silenzio**. Il riepilogo è diventato disponibile a tutti il **24 novembre 2026**, quando è arrivato anche nelle app per iPhone e Android. Hanno poca superficie, ma conviene capirle, perché poggiano sulla tua **memoria** e determinano quanto del tuo utilizzo Claude analizza.

## Cosa ti mostra Reflect

Reflect si trova in **Impostazioni → Wellbeing → Reflect** (seleziona «Visualizza»); nel vecchio layout delle Impostazioni è **Impostazioni → Reflect**. Una volta al mese mostra:

- gli **argomenti a cui hai dedicato tempo**,
- il tuo **giorno più attivo e l'ora di punta**, e
- **osservazioni su come lavori** con Claude.

È disponibile nei piani **Free, Pro, Max e Ultra** — non Team né Enterprise — su **web, Claude Desktop e app iOS e Android**. Viene distribuito gradualmente, quindi non tutti gli account lo vedono già.

Non tutto ciò che fai viene conteggiato: il lavoro che gira solo sul tuo computer, come le sessioni locali di Claude Code, non è incluso, e nemmeno le chat in incognito o le conversazioni che hanno usato un'integrazione sanitaria.

<Callout type="warning">
Reflect **richiede che la [memoria](/docs/claude-app/memory) sia attiva.** È la dipendenza chiave: il riepilogo è generato da ciò che Claude conserva delle tue conversazioni. Niente memoria, niente riepilogo — e attivare la memoria per ottenerlo significa che Claude porta con sé fatti su di te da una chat all'altra. Decidi prima sul compromesso della memoria; il riepilogo ne è una conseguenza.
</Callout>

## Promemoria per le pause e ore di silenzio

Separatamente, **Impostazioni → Wellbeing** (**Impostazioni → Tempo e concentrazione** nel vecchio layout) ti permette di configurare **promemoria opzionali per le pause** e **ore di silenzio** per gestire i tuoi ritmi di lavoro. Sono **in beta su Free, Pro, Max e Ultra**. Si impostano sul web o in Claude Desktop e valgono su web, Desktop e mobile.

- Un **promemoria per le pause** ti avvisa quando hai raggiunto il tempo giornaliero scelto; puoi fermarlo, rimandarlo o chiuderlo.
- Le **ore di silenzio** coprono i giorni e gli orari di inizio e fine che scegli. Aprendo Claude in quella fascia compare un promemoria che ricorda che hai riservato quel tempo, e puoi scegliere «Continua».

Nessuno dei due è un blocco rigido, ed entrambi sono separati dai limiti d'uso del tuo piano. Disattivare il riepilogo non li cancella.

<Steps items={[{title: "Attiva la memoria (se vuoi Reflect)", body: "Reflect è generato dalla memoria, quindi attivala prima — oppure salta del tutto Reflect e usa solo i promemoria per le pause e le ore di silenzio."}, {title: "Apri Impostazioni → Wellbeing → Reflect", body: "Sul web, in Claude Desktop o nelle app mobile, apri il riepilogo mensile (Impostazioni → Reflect nel vecchio layout)."}, {title: "Leggi il primo riepilogo in modo critico", body: "Considera argomenti, ora di punta e «osservazioni» come uno specchio, non come un tabellone dei punteggi."}, {title: "Imposta promemoria per le pause e ore di silenzio", body: "In Impostazioni → Wellbeing, aggiungi promemoria per le pause e ore di silenzio che corrispondano a come vuoi davvero lavorare."}]} />

## Il compromesso da nominare

Le funzioni di statistiche d'uso sono utili e anche, per progetto, **orientate al coinvolgimento**: un riepilogo che celebra il tuo «giorno più attivo» è uno specchio, ma può anche essere uno stimolo a tornare. I resoconti sul lancio di Reflect lo hanno descritto come un modo per incoraggiare *discretamente* un uso maggiore dell'IA. Non è un motivo per evitarlo — è un motivo per leggerlo con attenzione.

<Callout type="tip">
Un buon modo di usare Reflect: scorri gli *argomenti* per notare dove è andata davvero la tua attenzione, ignora la cornice di serie e picchi, e lascia che siano le ore di silenzio — non un riepilogo — a decidere quando staccare. Il valore è nell'intuizione; la gamification è facoltativa.
</Callout>

## Come si collega alle altre funzioni di memoria

Non confondere le diverse cose che Claude chiama «vicine alla memoria»:

| Funzione | Cosa fa | Richiede la memoria attiva? |
|---|---|---|
| [Memoria](/docs/claude-app/memory) | Porta fatti su di te da una chat all'altra | — (è la memoria) |
| **Reflect** | Riepilogo mensile di argomenti, ora di punta, osservazioni di lavoro | **Sì** |
| **Promemoria per le pause e ore di silenzio** | Promemoria opzionali, impostati in Impostazioni → Wellbeing | No |
| [Progetti](/docs/claude-app/projects) | Contesto circoscritto per un insieme di lavoro | No |

<Quiz title="Verifica te stesso" questions={[{q: "Perché Claude Reflect richiede che la memoria sia attiva?", options: ["La memoria rende l'app più veloce", "Il riepilogo è generato da ciò che Claude conserva delle tue conversazioni", "È una restrizione arbitraria"], answer: 1, explain: "Reflect riassume argomenti, orari di punta e schemi di lavoro — tutto ricavato dalla memoria. Con la memoria disattivata non c'è nulla da analizzare."}, {q: "Quale funzione NON dipende dalla memoria attiva?", options: ["Il riepilogo mensile di Reflect", "I promemoria per le pause e le ore di silenzio", "Dipendono entrambe dalla memoria"], answer: 1, explain: "I promemoria per le pause e le ore di silenzio sono semplici avvisi opzionali; solo il riepilogo di Reflect è generato dalla memoria."}, {q: "Qual è il modo equilibrato di leggere un riepilogo di Reflect?", options: ["Trattare il «giorno più attivo» come un obiettivo da battere", "Usare gli argomenti come specchio della tua attenzione e ignorare la cornice in stile serie", "Disattivare tutte le statistiche"], answer: 1, explain: "La ripartizione per argomenti è davvero informativa; la cornice di picchi e serie è orientata al coinvolgimento. Prendi l'intuizione, salta la gamification."}]} />

<Callout type="takeaways" items={["Reflect (Impostazioni → Wellbeing → Reflect) offre un riepilogo mensile di argomenti, giorno più attivo, ora di punta e osservazioni di lavoro — disponibile a tutti su Free, Pro, Max e Ultra su web, Desktop e mobile.", "Richiede che la memoria sia attiva, perché il riepilogo è costruito da ciò che Claude conserva di te.", "I promemoria per le pause e le ore di silenzio (ancora in beta) sono separati e non richiedono la memoria.", "I riepiloghi d'uso sono orientati al coinvolgimento per progetto — leggi gli argomenti come uno specchio e lascia che siano le ore di silenzio, non le serie, a governare le tue pause."]} />

## Fonti e letture di approfondimento

- [See your monthly recap — Claude Help Center](https://support.claude.com/en/articles/15672559-see-your-monthly-recap) — dove si trova il riepilogo, disponibilità dei piani e cosa mostra.
- [Set break reminders and quiet hours — Claude Help Center](https://support.claude.com/en/articles/15672868-set-break-reminders-and-quiet-hours) — le impostazioni Wellbeing, passo dopo passo.
- [Monthly recap is now available on mobile — Claude changelog](https://claude.com/changelog/monthly-recap-comes-to-phones) — la voce di disponibilità generale del 24 novembre 2026.
- [See a monthly recap of how you use Claude — Claude changelog](https://claude.com/changelog/monthly-recap-and-break-reminders) — il lancio beta del 9 luglio 2026.
- [Anthropic's new Claude feature is quietly selling you on AI — TechCrunch](https://techcrunch.com/2026/07/09/anthropics-new-claude-feature-is-quietly-selling-you-on-ai/) — il reportage che ha inquadrato l'aspetto di coinvolgimento di Reflect.
- Correlati su AILmanac: [Memory Across Chats](/docs/claude-app/memory), [Projects](/docs/claude-app/projects) e [Privacy](/docs/foundations/privacy).


## Next

- [Artifacts: Live, Runnable Outputs](/docs/claude-app/artifacts)
