---
title: Collaboratore in Adobe Journey Optimizer B2B Edition
description: Scopri come utilizzare CX Enterprise Coworker per trovare, creare e configurare percorsi di account e persone, esaminare le anteprime delle bozze e approvare la creazione di percorsi.
feature: Account Journeys, Person Journeys, Agentic AI
role: User
level: Beginner
autotag-review: '2026-11-24T23:47:29.469Z'
TQID: 'https://experienceleague.adobe.com/gkizS-MB6qEMoG1pMqD3tSCBtcEuv-m-GMD5H6Z4JsY'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: 9b63d357-750f-5558-9208-62fc8a356785
    internal-label: Approval
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
  - id: beb5f4be-cec3-471a-9db6-831a77dd3ac9
    internal-label: Audiences
  - id: c2f21a5c-bae4-56c6-97e3-2fc9a0e6c120
    internal-label: Use Cases
subfeature_v2:
  - id: ba367494-9862-4596-bd6f-299c7e10a46b
    internal-label: Person Journeys
  - id: c31bc6c7-76bc-467b-80c0-7315a4e3f6be
    internal-label: Account Journeys
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 81b4844bc7b333baaa2218639a542fefd512102f
workflow-type: tm+mt
source-wordcount: '780'
ht-degree: 1%
---

# [!DNL CX Enterprise Coworker] in [!DNL Adobe Journey Optimizer B2B Edition] {#coworker-overview}

Utilizza la chat di [!DNL Adobe CX Enterprise Coworker] per completare le attività in [!DNL Adobe Journey Optimizer B2B Edition]. Descrivi un obiettivo in linguaggio semplice. [!DNL Coworker] pianifica il lavoro, lo esegue, convalida i risultati e presenta il lavoro per la tua approvazione.

Trovare percorsi di conti e persone esistenti, creare nuovi percorsi di bozze o aggiornare le bozze salvate. [!DNL Coworker] trasforma il tuo resoconto in un grafico di percorso convalidato e lo visualizza in anteprima prima di creare la bozza. È necessario approvare esplicitamente l&#39;anteprima prima che [!DNL Coworker] crei il percorso.

[!DNL Coworker] rispetta le [autorizzazioni prodotto](../admin/user-management.md#b2b-product-permissions) esistenti della tua organizzazione. È possibile eseguire solo le azioni che sono già consentite. Gli amministratori controllano quando si dispone dell&#39;accesso in scrittura. Per i requisiti di accesso, vedere [Abilitare l&#39;accesso AI](../ai-coworker/enable-ai-access.md).

[!DNL Coworker] funziona nell&#39;ecosistema Adobe, non solo in [!DNL Journey Optimizer B2B Edition]. Per informazioni sulle funzionalità più ampie, vedere [Panoramica di Adobe CX Enterprise Coworker Chat](https://experienceleague.adobe.com/it/docs/coworker/content/chat/overview){target="_blank"}. Per istruzioni sull&#39;apertura dell&#39;app e l&#39;avvio delle conversazioni, utilizzare la [Guida all&#39;interfaccia di Collaborator](https://experienceleague.adobe.com/it/docs/coworker/content/chat/ui-guide){target="_blank"}.

## abilità percorso {#skills}

Utilizza queste tre competenze per ispezionare i percorsi, creare grafici dei percorsi e configurare i nodi. Gli identificatori delle abilità sono nomi tecnici esatti.

| Competenza | Cosa ti aiuta a fare | Al di fuori dell’ambito dell’abilità |
| --- | --- | --- |
| `journey-lookup-ajob2b` | Elenca, conta, trova e spiega i percorsi di account e persone. Controlla i nodi, le impostazioni di reinserimento e le attività, gli attributi o il pubblico di eventi utilizzati da un percorso. Questa abilità non cambia i percorsi. | Crea o modifica percorsi, configura regole, crea copia dei messaggi, gestisci modelli di gruppi di acquisto, pubblica o elimina. |
| `journey-creation-ajob2b` | Trasforma un breve in un percorso. Seleziona il tipo di percorso, risolvi il pubblico con il relativo ID pubblico [!DNL Adobe Experience Platform], convalida il grafico e visualizzalo in anteprima. Crea la bozza dopo l’approvazione esplicita. Modificate il grafico di una bozza salvata e le impostazioni di reinserimento. | Cerca i percorsi esistenti, configura le regole, crea la copia dei messaggi, gestisci i modelli dei gruppi di acquisto, individua i tipi di pubblico, pubblica o elimina. |
| `journey-rules-ajob2b` | Configura le condizioni di suddivisione, le azioni, gli eventi e il pubblico dell’elenco dinamico sui nodi non configurati di un percorso salvato. | Modifica il grafico, cerca percorsi, crea copia di e-mail o SMS, scopri tipi di pubblico o pubblica. |

Per ulteriori indicazioni sui prompt, vedere [Percorsi di abilità per B2B](./journey-skills.md). Per utilizzare i tipi di pubblico per account e persone, consulta [Competenze per il pubblico per account B2B e persone](./audience-skills-b2b.md).

## Casi d’uso di esempio {#use-cases}

Utilizza richieste separate per creare una bozza, configurarne i nodi e ispezionare i percorsi esistenti.

### Creare un percorso di account {#build-account-journey}

Crea un percorso di sviluppo account da una breve descrizione, quindi configurane i nodi.

Prompt di esempio: _Crea un percorso di account per il pubblico degli account di Enterprise Target che invia un&#39;e-mail di benvenuto, attende tre giorni e invia un&#39;e-mail di studio del caso._

1. Descrivi il pubblico e il flusso di percorso nella chat di [!DNL Coworker].
1. Esamina il grafico del percorso convalidato e visualizza l’anteprima. [!DNL Coworker] risolve il pubblico denominato nel relativo ID pubblico [!DNL Experience Platform].
1. Approva esplicitamente l’anteprima. [!DNL Coworker] crea la bozza e restituisce il relativo collegamento.
1. Chiedere a [!DNL Coworker] di configurare i nodi non configurati della bozza.
1. Aprire la bozza in [!DNL Journey Optimizer B2B Edition] per aggiungere la copia del messaggio ed esaminare il percorso.

Il risultato è una bozza di percorso, non un percorso pubblicato. Completa i [passaggi percorsi di revisione e pubblicazione](../journeys/create-publish-journey.md) nell&#39;applicazione.

### Verifica e aggiorna percorsi {#inspect-update-journeys}

Rivedi l’inventario di percorso, quindi perfeziona le condizioni di suddivisione di una bozza salvata e le impostazioni di reinserimento.

Esempio di richiesta di ricerca: _Quanti percorsi di account sono attivi? Mostra dove il percorso 14251 ha account in attesa._

1. Chiedere a [!DNL Coworker] i conteggi dei percorsi per stato oppure trovare un percorso per nome o ID.
1. Esamina i dettagli del percorso e i conteggi dei conti in ogni nodo.
1. Identifica la bozza salvata da aggiornare.
1. Chiedere a [!DNL Coworker] di configurare la condizione di suddivisione. Ad esempio: _Per le 14252 di percorso bozza, impostare il ramo con intento elevato su una visita alla pagina di determinazione prezzi._
1. Richiedi la modifica per il reinserimento. Ad esempio: _Per la bozza di 14252 di percorso, impedisce agli account di rientrare per 30 giorni._

Le modifiche vengono applicate alla bozza salvata. La pubblicazione è un passaggio separato. Per informazioni dettagliate sulla configurazione, vedere [Dividere e unire i percorsi](../journeys/split-merge-paths-nodes.md) e [reinserire il Percorso](../journeys/journey-re-entry.md).

## Strumenti MCP {#mcp-tools}

[!DNL Coworker] utilizza i seguenti strumenti MCP (Model Context Protocol) per le attività di percorso. Gli strumenti di lettura controllano le informazioni esistenti, lo strumento di controllo convalida un grafico e gli strumenti di scrittura modificano le impostazioni di percorso o le bozze.

| Strumento | Azione supportata | Tipo |
| --- | --- | --- |
| `list_account_journeys` | Restituisce un elenco impaginato di percorsi di account. | Lettura |
| `list_person_journeys` | Restituisce un elenco impaginato di percorsi di persone. | Lettura |
| `count_account_journeys` | Conta percorsi di account per stato. | Lettura |
| `count_person_journeys` | Conta percorsi persona per stato. | Lettura |
| `get_journey` | Leggi i nodi di percorso e le impostazioni di rientro. | Lettura |
| `get_journey_rules` | Leggi le destinazioni di configurazione dei nodi non configurati di un percorso. | Lettura |
| `get_journey_node_catalog` | Restituisce `ruleset_types`, che sono input validi per i dati della regola. | Lettura |
| `validate_journey_graph` | Convalidare un grafico in stato di bozza creato. | Verifica |
| `create_journey` | Anteprima del percorso con `confirm=false`. Dopo l’approvazione esplicita, crea la bozza e restituisce il relativo collegamento. | Scrittura |
| `update_journey` | Modificate il grafico di un percorso 2D salvato. | Scrittura |
| `set_journey_reentry` | Modificare le impostazioni di reinserimento. | Scrittura |
| `set_journey_split_conditions` | Imposta le condizioni di diramazione divisa. | Scrittura |
| `apply_journey_rules` | Applica `rule_data` a un percorso per condizioni, azioni, eventi e il pubblico dell&#39;elenco dinamico. | Scrittura |
