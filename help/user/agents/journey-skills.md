---
title: Abilità di percorso per B2B
description: Scopri come preparare le descrizioni per percorso, esaminare i grafici delle bozze convalidate, configurare le bozze salvate e ispezionare i percorsi di account e persone tramite la chat di Coworker.
feature: Account Journeys, Person Journeys, Agentic AI
role: User
exl-id: 5d2945ab-4f6c-4d9c-b0a1-1a93dc1849f3
autotag-review: '2026-06-05T16:42:46.785Z'
TQID: 'https://experienceleague.adobe.com/SgjavYf2Tp5yO8s3f0DQexRCUILQRsD5bM6UwmbcgyE'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
  - id: bef5003b-cad2-4f40-bdb2-a80426d52ef5
    internal-label: AI Assistant
subfeature_v2:
  - id: ff10f619-348f-47e3-99bf-3ce4c817cf2c
    internal-label: Agentic AI
  - id: c31bc6c7-76bc-467b-80c0-7315a4e3f6be
    internal-label: Account Journeys
  - id: ba367494-9862-4596-bd6f-299c7e10a46b
    internal-label: Person Journeys
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 876251dd1b69fc768c790daf0b9b1482015d69af
workflow-type: tm+mt
source-wordcount: '788'
ht-degree: 0%
---
# Competenze di percorso per il B2B

Utilizzare la chat di [!DNL Adobe CX Enterprise Coworker] per trovare, creare e configurare percorsi in [!DNL Adobe Journey Optimizer B2B Edition]. Crea bozze convalidate da una breve descrizione, modifica i grafici delle bozze salvate e le impostazioni di reinserimento e configura i nodi non configurati. Le modifiche apportate al percorso si applicano alle bozze salvate, non ai percorsi attivi.

Per gli identificatori di abilità di ricerca, creazione e regole e le relative azioni supportate, vedere [Riferimento abilità percorso collaboratori](./coworker-overview.md#skills). Questo articolo fornisce brevi esempi di preparazione e di osservabilità dei percorsi:

* [Indicazioni per la creazione del Percorso](#journey-creation-skills): prepara una bozza e rivedi una bozza prima della creazione.
* [Indicazioni sull&#39;osservabilità dei Percorsi](#journey-observability-skills): porre domande su come gli account e le persone passano da un percorso attivo all&#39;altro.

Per istruzioni sull&#39;apertura dell&#39;app e l&#39;avvio delle conversazioni, utilizzare la [Guida all&#39;interfaccia di Collaborator](https://experienceleague.adobe.com/it/docs/coworker/content/chat/ui-guide){target="_blank"}.

## abilità di creazione percorso {#journey-creation-skills}

L’abilità di creazione del percorso trasforma una breve descrizione in un grafico convalidato del percorso di conti o persone. Risolve il pubblico denominato nel relativo ID pubblico [!DNL Adobe Experience Platform] e visualizza l&#39;anteprima del grafico prima di creare una bozza.

È necessario approvare esplicitamente l&#39;anteprima prima che [!DNL Coworker] crei la bozza. L’abilità di creazione non individua tipi di pubblico, non configura regole di nodo, non crea, copia di messaggi, non pubblica o non elimina percorsi.

### Prepara un breve {#basic-usage}

Descrivere il percorso 2D desiderato nel linguaggio naturale. Includi i seguenti dettagli:

* Tipo di percorso: account o persona.
* Pubblico esistente: nome o ID del pubblico da utilizzare.
* Flusso percorso: azioni, attese e rami da includere.
* Impostazioni di reinserimento: indica se e quando gli account o le persone possono reinserire.

Includi i dettagli rilevanti nella descrizione della campagna in modo che [!DNL Coworker] possa interpretare l&#39;obiettivo. Affina la richiesta se l’anteprima non corrisponde al flusso previsto.

![Prompt di creazione Percorso in Chat di Coworker.](./assets/coworker-chat-b2b-journey-prompt.png){width="800" zoomable="yes"}

### Rivedi e crea una bozza {#end-to-end-b2b-journey-creation}

Rivedi il tipo di percorso, il pubblico risolto, i nodi e i percorsi nell’anteprima convalidata. Approva la creazione solo quando il grafico corrisponde alla descrizione.

Dopo l&#39;approvazione, [!DNL Coworker] crea la bozza e restituisce il relativo collegamento. Utilizza una richiesta di follow-up per configurare i relativi nodi non configurati tramite l’abilità delle regole. Aggiungi la copia del messaggio nell&#39;applicazione, quindi completa i [passaggi di revisione e pubblicazione del percorso](../journeys/create-publish-journey.md).

Per un esempio completo, vedere [Creare un percorso di account](./coworker-overview.md#build-account-journey).

### Percorsi multi-stage

Per un percorso con più stadi, descrivi le azioni, le attese e i rami di ogni stadio nel breve. Distingue la struttura del grafico dalle regole e dalla copia del messaggio configurate dopo la creazione della bozza.

Per modificare una bozza salvata, è necessario apportare modifiche al grafico delle richieste o alla reimmissione mediante l&#39;abilità di creazione. Utilizza l’abilità delle regole per dividere condizioni, azioni, eventi e il pubblico dell’elenco dinamico su nodi non configurati.

## abilità di osservabilità percorso {#journey-observability-skills}

Le competenze di osservabilità del percorso consentono di porre domande in linguaggio naturale sul modo in cui gli account e le persone si spostano nei percorsi B2B, senza scavare tra mappe di percorso, registri o dashboard. Coprono due aree principali: progressione del percorso e osservabilità della sincronizzazione dei dati.

![Richiesta di osservabilità Percorso e risposta in [!DNL CX Coworker]](./assets/journey-observability-prompt-response.png){width="800" zoomable="yes"}

### Percorsi insight a livello di account

Traccia il flusso di un account specifico in un percorso ponendo domande come:

* &quot;Datemi informazioni di base sugli account Bodea Cloud.&quot;
* &quot;Dimmi in che modo l&#39;account Northstar Services ha adottato la strategia ABM Nurture del percorso.&quot;
* &quot;Quando è iniziato questo percorso l’account Contoso LLC?&quot;

### Ragionamento e conteggi del percorso diviso

Scopri perché è stato acquisito un ramo e quante persone o account hanno seguito ciascun percorso:

* &quot;Perché l’account QiDemoAccount24 è passato al percorso tecnologico della California a split node c764a9?&quot;
* &quot;Assegnami il conteggio delle persone per ogni percorso in split node-459c7c.&quot;
* &quot;Mostrami le persone nel percorso di San Jose per Account8.&quot;

Le abilità di osservabilità di percorso analizzano la logica di suddivisione, gli attributi del conto e le attività per spiegare le decisioni di instradamento e restituire i conteggi per percorso o gli elenchi di persone.

### Risultati di percorso a livello di persone

Analizza i singoli risultati all’interno di un account o in un intero percorso, utile soprattutto per l’analisi di gruppo e per tenere traccia del comportamento del responsabile delle decisioni rispetto a quello dell’influencer:

* &quot;Consentimi di contare le persone in ogni percorso suddiviso per il prossimo percorso di Coinvolgimento Web di Bodea.&quot;
* &quot;Elenca le persone nel percorso di salto nascosto.&quot;
* &quot;Visualizza persone nel percorso di San Diego per questo account&quot;.

### Ciclo di vita e tempistica del percorso

Recupera le marche temporali chiave per un percorso o per account specifici:

* &quot;Quando è nato questo percorso?&quot;
* &quot;Quando è entrato il primo account in questo percorso?&quot;
* &quot;Quando è iniziato questo percorso l’account QiDemoAccount50?&quot;

### Pubblico esterno e visibilità dell’attivazione

Per i percorsi che inviano messaggi push a canali esterni, come LinkedIn, puoi controllare lo stato di attivazione:

* &quot;bsmith@acme.com è nel pubblico esterno?&quot;
* &quot;Elenca tutte le persone attivate in LinkedIn tramite ObservabilityExtAudience01.&quot;

### Sincronizzazione dei dati e osservabilità della pipeline

Le abilità di osservabilità del percorso possono inoltre rendere visibili le informazioni di integrità della sincronizzazione dei dati per facilitare la risoluzione dei problemi relativi al motivo per cui un account o un lead non è stato incluso in un percorso:

* Metriche e stato del processo di esportazione del pubblico esterno
* Programmi di segmentazione batch e tempi di completamento
* Pianificazione della manutenzione del gruppo di acquisto
* Statistiche gestione processi (completato/non riuscito)