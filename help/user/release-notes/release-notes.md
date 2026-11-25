---
title: Note sulla versione di Journey Optimizer B2B Edition
description: Scopri le funzioni, i miglioramenti e le correzioni di bug più recenti in Adobe Journey Optimizer B2B Edition. Ricevi gli aggiornamenti di nuove funzionalità e miglioramenti al prodotto.
role: User, Admin
exl-id: 7d3f1c26-d8a6-4065-a70f-5b30cb975dc8
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: f467931a-9b22-4ca8-869f-adfbd64061ce
    internal-label: Onboarding
  - id: d6e625c1-468f-4d73-9f32-fd1edb87f96b
    internal-label: Administration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
autotag-review: 2026-03-30T22:58:45.043Z
TQID: https://experienceleague.adobe.com/l-vflrFipj9LP8xYNOQP8C1ZPJUu1XoQpUT5uV0uDEM
source-git-commit: 81b4844bc7b333baaa2218639a542fefd512102f
workflow-type: tm+mt
source-wordcount: '5901'
ht-degree: 58%
---
# Note sulla versione di Journey Optimizer B2B Edition

Adobe Journey Optimizer B2B Edition fornisce continuamente nuove funzioni, miglioramenti a quelle esistenti e correzioni di bug.

Journey Optimizer B2B Edition è costruito nativamente su [!DNL Adobe Experience Platform] e ne eredita le innovazioni e i miglioramenti più recenti. Ulteriori informazioni su queste modifiche sono disponibili nelle [note sulla versione di Adobe Experience Platform](https://experienceleague.adobe.com/it/docs/experience-platform/release-notes/latest){target="_blank"}.

Rivedi la [descrizione del prodotto](https://helpx.adobe.com/it/legal/product-descriptions/adobe-journey-optimizer-b2b.html){target="_blank"} per informazioni su diritti, guardrail delle prestazioni e limitazioni.

## Note sulla versione 2026.10 {#rel-2026-10}

**Data di distribuzione**: 6 novembre 2026

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Funzione | Elenchi di persone | Utilizza elenchi di persone statici e dinamici per eseguire il targeting dei profili in base a criteri definiti, ad esempio attributi demografici e cronologia degli eventi di esperienza. [Ulteriori informazioni](../audiences/people-lists.md) |
| Funzione | Etichette nodo percorso | Aggiungi etichette ai nodi del percorso per identificarli nell’area di lavoro del percorso. [Ulteriori informazioni](../journeys/create-publish-journey.md#label-a-node). |
| Miglioramento | Filtri per elenco utenti | Utilizzare i filtri _[!UICONTROL Elenco membri della persona]_ per includere o escludere profili in base all&#39;appartenenza statica o dinamica all&#39;elenco persone. [Ulteriori informazioni](../journeys/split-merge-paths-nodes.md#membership-filtering) |
| Miglioramento | Elenco persone azioni del percorso | Aggiungere o rimuovere persone da elenchi di persone statici tramite percorsi di persone e account. [Ulteriori informazioni](../journeys/action-nodes.md#people-actions) |

>[!NOTE]
>Queste modifiche alla versione iniziano il 6 novembre 2026, con un rollout graduale di ogni funzione e miglioramento. Le date di rilascio di funzioni e miglioramenti sono soggette a modifiche.

## Note sulla versione 2026.9 {#rel-2026-9}

**Data di distribuzione**: 25 settembre 2026

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Miglioramento | Integrità dell’azione esterna | Gli amministratori ora possono monitorare le prestazioni delle azioni esterne in un dashboard che mostra il conteggio delle richieste, il conteggio degli errori e i tassi di errore. [Ulteriori informazioni](../admin/configure-external-actions.md#monitor-health) |
| Miglioramento | Membro del filtro Pubblico profilo | Questo filtro è ora disponibile per le condizioni del percorso diviso del percorso di persone, per le condizioni del percorso diviso della persona del percorso di account e per i filtri del nodo _Ascolta un evento_ per includere o escludere profili in base alla loro appartenenza al pubblico. [Ulteriori informazioni](../journeys/split-merge-paths-nodes.md#membership-filtering) |
| Miglioramento | Filtro Membro del gruppo di acquisto - Rimosso predefinito | Nelle condizioni _split path by people_ e _Listen for an event_ node filters (Ascolta i filtri di un nodo evento), il vincolo _[!UICONTROL Is Removed]_ è ora selezionato per impostazione predefinita e impostato su `false` quando si aggiunge il filtro _[!UICONTROL Member of Buying Group]_. Il filtro restituisce solo i membri del gruppo di acquisto corrente a meno che non si modifichi o rimuova il vincolo. [Ulteriori informazioni](../journeys/split-merge-paths-nodes.md#membership-filtering) |
| Miglioramento | Rientro percorso - percorsi di persone | Il supporto per il reinserimento nel percorso è ora disponibile per i percorsi di persone. |

>[!NOTE]
>
>Queste modifiche alla versione iniziano il 25 settembre 2026, con un rollout graduale di ogni funzione e miglioramento. Le date di rilascio di funzioni e miglioramenti sono soggette a modifiche.

## Note sulla versione 2026.8 {#rel-2026-8}

**Data di distribuzione**: 14 agosto 2026

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Funzione | Percorsi di persone | (In precedenza Beta, distribuzione anticipata per la disponibilità generale) Ora puoi creare percorsi per orchestrare attività di marketing basate sui lead utilizzando i dati e i tipi di pubblico di Experience Platform. [Ulteriori informazioni](../journeys/journeys-overview.md) |
| Funzione | _Percorsi suddivisi varianti_ nodi percorso | (In precedenza Beta per percorsi di account) Gli addetti al marketing ora possono testare le varianti all’interno di un percorso di account o persone assegnando account o persone a percorsi di percorso diversi in base a percentuali definite. [Ulteriori informazioni](../journeys/variant-split-paths-nodes.md) |
| Funzione | Metadati C2PA | Le immagini generate o modificate con strumenti di intelligenza artificiale generativi ora sono firmate automaticamente con i metadati C2PA, aiutandoti a soddisfare i requisiti di trasparenza dei contenuti e divulgazione di intelligenza artificiale. [Ulteriori informazioni](../content/c2pa-metadata.md) |
| Miglioramento | Ascoltare i trigger di evento e i filtri - percorsi di account | Per i percorsi di account, è ora disponibile il supporto per più trigger e filtri in un nodo _Ascolta un evento_ con tipo di evento _Persone_. [Ulteriori informazioni](../journeys/listen-for-event-nodes.md) |
| Miglioramento | Nodi di percorsi suddivisi esterni - percorsi di persone | Il supporto per _percorsi di suddivisione esterni_ nodi è ora disponibile per i percorsi di persone. [Ulteriori informazioni](../journeys/external-nodes.md#external-action) |
| Miglioramento | Nodi azione esterna - percorsi di persone | Il supporto per i nodi _Azione esterna_ è ora disponibile per i percorsi di persone. [Ulteriori informazioni](../journeys/external-nodes.md#external-split-paths) |
| Miglioramento | Set di dati relazionali di AEP | Ora vengono visualizzati nuovi set di dati relazionali nella sandbox di AEP, insieme ai set di dati esistenti. |
| Miglioramento | Autorizzazioni prodotto - Canale WhatsApp | Gli amministratori di prodotto ora possono impostare le autorizzazioni `Manage B2B WhatsApp Settings` e `Manage B2B WhatsApp Presets` per _[!UICONTROL Configurazioni canale B2B]_. |

>[!NOTE]
>
>L’implementazione di queste modifiche alla versione inizia il 14 agosto 2026, con un rollout graduale di ciascuna funzione e miglioramento. Le date di rilascio di funzioni e miglioramenti sono soggette a modifiche.

## Note sulla versione 2026.6 {#rel-2026-6}

**Data di distribuzione**: 10 luglio 2026

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Funzione | _Percorsi di suddivisione varianti_ nodi di percorso - percorsi di account | (Beta) Gli addetti al marketing possono ora testare le varianti all’interno di un percorso assegnando account o persone a percorsi di percorso diversi in base a percentuali definite. [Ulteriori informazioni](../journeys/variant-split-paths-nodes.md) |
| Miglioramento | _Ascolta un evento_ nodi di percorso | Nei percorsi di persone, i nodi del listener di eventi possono ora essere configurati con più eventi da attivare. Il primo evento qualificante fa avanzare il record nel percorso. (Supporto pianificato nei percorsi di account per la prossima versione). [Ulteriori informazioni](../journeys/listen-for-event-nodes.md#person-journeys) |
| Miglioramento | _Ascolta un evento_ nodi di percorso | La scheda _[!UICONTROL Filtri]_ per eventi persone/persone è stata modificata da un selettore di azione singola a un&#39;interfaccia del generatore di regole. Questo fornisce supporto per più configurazioni di attività utilizzando eventi di esperienza configurati. [Ulteriori informazioni](../journeys/listen-for-event-nodes.md#filters-people-event) |
| Miglioramento | _Azione_ nodi di percorso | Sono ora disponibili azioni aggiuntive per il contesto persone del percorso account e da un percorso di persone: _Aggiungi al percorso di persone_ e _Rimuovi dal percorso di persone_. [Ulteriori informazioni](../journeys/action-nodes.md#people-actions) |

>[!NOTE]
>
>Queste modifiche alla versione iniziano il 10 luglio 2026, con un rollout graduale di ogni funzione e miglioramento. Le date di rilascio di funzioni e miglioramenti sono soggette a modifiche.

## Note sulla versione 2026.5 {#rel-2026-5}

**Data di distribuzione**: 22 maggio 2026

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Funzione | Pagine di destinazione | Le pagine di destinazione sono disponibili in Journey Optimizer B2B Edition per supportare percorsi e programmi _(in precedenza funzionalità di un programma Beta)_. <ul><li>Gli amministratori possono configurare i sottodomini e i predefiniti della pagina di destinazione per abilitarne la pubblicazione. [Ulteriori informazioni](../admin/configure-channels-landing-pages.md)</li><li>Gli addetti al marketing possono creare, progettare e pubblicare pagine di destinazione per supportare i loro percorsi con contenuti web personalizzati. [Ulteriori informazioni](../content/landing-pages.md)</li></ul> |
| Funzione | Moduli | Journey Optimizer B2B Edition ora supporta componenti modulo riutilizzabili per abilitare l&#39;invio di dati dalle pagine di destinazione _(in precedenza funzionalità di un programma Beta)_. <ul><li>Gli amministratori possono configurare più predefiniti di modulo utilizzando diverse combinazioni di set di dati e connessioni in streaming. [Ulteriori informazioni](../admin/configure-channels-forms.md)</li><li>Gli addetti al marketing possono ora definire componenti di moduli riutilizzabili per acquisire informazioni dai visitatori delle pagine web. [Ulteriori informazioni](../content/forms.md)</li></ul> |
| Funzione | Membro del filtro relativo a elenchi di account | Utilizzare l&#39;appartenenza all&#39;elenco degli account come punto di orchestrazione nei percorsi di account. Gli addetti al marketing possono creare elenchi Bloccati di account, elenchi di priorità o qualsiasi altro tipo di sottoinsieme del pubblico e fornire esperienze univoche di account in percorsi in base alla loro appartenenza. [Ulteriori informazioni](../accounts/account-lists-journeys.md#split-paths-member-of-account-list) |
| Funzione | Filtro relativo alla cronologia di eventi esperienza | Questa funzione consente all’orchestrazione di percorso B2B di utilizzare il coinvolgimento storico per indirizzare le decisioni basate sul comportamento per i membri del pubblico. [Ulteriori informazioni](../journeys/split-merge-paths-nodes.md#experience-event-history-filtering) |
| Funzione | Nodi del percorso migliore successivo | Puoi ottimizzare il split path decisioning per i percorsi di persone, perfezionando il modo in cui i tipi di pubblico vengono instradati tra i percorsi prima dell’attivazione del percorso o in fase di runtime. [Ulteriori informazioni](../journeys/next-best-path-node.md) |
| Funzione | Dashboard delle prestazioni delle e-mail | La dashboard Prestazioni e-mail offre agli addetti al marketing una visualizzazione unificata delle attività e-mail in tutti i percorsi in Adobe Journey Optimizer B2B Edition. [Ulteriori informazioni](../dashboards/email-performance-dashboard.md) |
| Miglioramento | Competenze B2B in Audience Agent | Vengono aggiornate le competenze B2B di Audience Agent, inclusa la creazione di modelli di gruppi di acquisto basati sull’intelligenza artificiale. Utilizza la mappatura intento e utente tipo di prima parte per generare modelli di gruppi di acquisto, esaminare le mappature da ruolo a utente consigliate dall’intelligenza artificiale e perfezionare i modelli con linguaggio naturale prima di pubblicarli. [Ulteriori informazioni](../agents/audience-skills-b2b.md) |
| Miglioramento | Dashboard panoramica percorsi - percorsi di persone | I percorsi di persone (Beta) ora includono una scheda _[!UICONTROL Panoramica]_ con le stesse analisi dei percorsi di account, inclusa la distribuzione del tasso di completamento dei percorsi, i percorsi per tipo di coinvolgimento e le azioni di drill-through ed esportazione. [Ulteriori informazioni](../dashboards/journeys-dashboard.md) |
| Miglioramento | Supporto per set di dati relazionali di AEP | Ora vengono visualizzati nuovi set di dati relazionali nella sandbox di AEP, insieme ai set di dati esistenti. |

>[!NOTE]
>
>Queste modifiche alla versione iniziano il 22 maggio 2026, con un rollout graduale di ogni funzione e miglioramento. Le date di rilascio di funzioni e miglioramenti sono soggette a modifiche.

## Note sulla versione 2026.3 {#rel-2026-3}

**Data di distribuzione**: 27 marzo 2026

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Funzione | Canale WhatsApp | Gli addetti al marketing possono ora inviare messaggi WhatsApp direttamente dai percorsi di account tramite [!DNL Meta Cloud API]. Questa funzione consente l’integrazione diretta della messaggistica WhatsApp per supportare i canali di contenuti di percorso. [Ulteriori informazioni](../admin/configure-channels-whatsapp.md) |
| Funzione | Supporto per [!DNL Firefly] e modelli di IA generativa personalizzati | I team di marketing possono ora abilitare l&#39;integrazione dei modelli [!DNL Firefly] standard e personalizzati, insieme ai modelli di immagini di terze parti approvati (ad esempio [!DNL NanoBanana]). I progettisti di e-mail possono selezionare il modello migliore per ogni caso d&#39;uso: [!DNL Firefly] standard per esigenze generali, [!DNL Firefly] personalizzato per la generazione on-brand o modelli di terze parti approvati per scenari specializzati o sperimentali. [Ulteriori informazioni](../content/generative-ai-models.md) |
| Funzione | Azioni esterne personalizzate per i percorsi | Gli sviluppatori possono ora utilizzare le API per creare integrazioni con i loro sistemi di prime parti. Con queste integrazioni personalizzate, gli addetti al marketing possono aggiungere _nodi Azione esterna_ e _Percorso suddiviso esterno_ per effettuare richieste in uscita ai servizi esterni durante l&#39;esecuzione del percorso di account. [Ulteriori informazioni](../admin/configure-external-actions.md) |
| Funzione | Brand | (Beta) I team di marketing possono mantenere la coerenza del brand tra le risorse dei contenuti e-mail archiviando e gestendo i profili del brand. Aggiungendo risorse quali colori, font, loghi, temi, contenuti visivi e linee guida di conformità, è possibile utilizzare il profilo del marchio per la creazione di contenuti di intelligenza artificiale generativi. Possono anche misurare l’allineamento del brand per garantire la conformità. [Ulteriori informazioni](../content/brands-overview.md) |
| Miglioramento | Invia e-mail - Ottimizzazione dell’ora di invio | Per i nodi di azione _Invia e-mail_ in percorsi di persone, è possibile utilizzare le opzioni di _Ottimizzazione del tempo di invio_ per personalizzare la tempistica di consegna delle e-mail prevedendo quando è più probabile che ogni profilo sia coinvolto. [Ulteriori informazioni](../content/email-send-time-optimization.md) |
| Miglioramento | Strumenti di progettazione dei modelli e-mail - Modalità HTML avanzata | Con la _modalità HTML avanzata_ nello spazio di progettazione del modello e-mail, gli utenti possono apportare modifiche minori a HTML/CSS e aggiungere tag script a un modello e-mail per risolvere i problemi di rendering. [Ulteriori informazioni](../content/email-template-advanced-html.md) |
| Miglioramento | Oggetti personalizzati della persona - acquisto di modelli di ruoli del gruppo | Quando gli amministratori configurano oggetti personalizzati correlati a un profilo di persona aziendale, gli addetti al marketing possono ora definire ruoli del gruppo di acquisto utilizzando tali oggetti personalizzati. [Ulteriori informazioni](../buying-groups/buying-groups-role-templates.md#add-the-template-roles) |
| Miglioramento | Punteggio del contenuto dell’e-mail - Valutazione della qualità del contenuto | Oltre all’allineamento del brand, puoi valutare la qualità complessiva dei contenuti per individuare potenziali problemi di leggibilità, coesione ed efficacia (indipendentemente dalle linee guida del brand). Questi controlli automatizzati consentono di individuare messaggi poco chiari, toni incoerenti o lacune strutturali. [Ulteriori informazioni](../content/content-evaluation.md) |

>[!NOTE]
>
>Queste modifiche alla versione iniziano il 27 marzo 2026, con un rollout graduale di ogni funzione e miglioramento. Le date di rilascio di funzioni e miglioramenti sono soggette a modifiche.


## Note sulla versione 2026.2 {#rel-2026-2}

**Data di distribuzione**: 20 febbraio 2026

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Funzione | Campi XDM/schemi relazionali: supporto per oggetti personalizzati della persona | (Beta) Gli amministratori ora possono selezionare oggetti personalizzati correlati a una persona utilizzando una relazione uno-a-uno a livello singolo con un account. Questa funzionalità consente all’organizzazione di marketing di rappresentare una visualizzazione più ricca dei dati aziendali reali per eseguire il targeting, personalizzare e creare rapporti su entità oltre il livello di persona o account. [Ulteriori informazioni](../admin/xdm-field-management.md#relational-schemas) |
| Funzione | Reinserimento percorso | Ora puoi inviare account/persone più volte tramite un flusso di lavoro di percorso. Il reinserimento prevede più scenari, ad esempio la rivalutazione dei criteri di qualificazione e dei flussi di lavoro di sviluppo riutilizzabili. [Ulteriori informazioni](../journeys/journey-re-entry.md) |
| Miglioramento | Percorsi di account e persone: supporto per oggetti personalizzati della persona | (Beta) Sfrutta i dati relazionali collegati agli account per filtrare le persone all’interno di un account o di un percorso di persone. [Ulteriori informazioni](../journeys/split-merge-paths-nodes.md#custom-data-filtering) |
| Miglioramento | (Beta) Personalizzazione dei contenuti: supporto per oggetti personalizzati della persona | Quando gli addetti al marketing definiscono la personalizzazione del contenuto utilizzando gli oggetti personalizzati, possono accedere alle variabili per gli oggetti personalizzati della classe basati sul modello (schemi relazionali). [Ulteriori informazioni](../content/personalization.md#custom-datasets) |

>[!NOTE]
>
>Queste modifiche alla versione iniziano il 20 febbraio 2026, con un rollout graduale di ogni funzione e miglioramento. Le date di rilascio di funzioni e miglioramenti sono soggette a modifiche.

## Note sulla versione 2026.1 {#rel-2026-1}

**Data di distribuzione**: 3 febbraio 2026

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Funzione | Kit per marchi | (Beta) Definisci un marchio in Journey Optimizer B2B Edition per fornire al team creativo la fonte di verità da utilizzare per la creazione di contenuti visivi o scritti. Quando queste linee guida vengono compilate e le risorse del brand condivise, qualsiasi membro del team o collaboratore può creare contenuti sul brand per il tuo prodotto. [Ulteriori informazioni](../content/brands-overview.md) |
| Funzione | Marchi per la generazione di contenuti e-mail | Puoi definire le linee guida per il tuo marchio e utilizzare queste informazioni per generare contenuti e-mail. Con questa funzione, il contenuto delle e-mail è allineato con le linee guida, gli stili e il tono specifici del tuo marchio. [Ulteriori informazioni](../content/generate-content-emails.md) |
| Miglioramento | Nodo percorso _Attendi_ - Impostazioni avanzate | Per un nodo _Attendi_ in un percorso, gli addetti al marketing possono ora specificare i giorni e gli orari di uscita e selezionare i fusi orari. Questo miglioramento consente un migliore controllo dell’orchestrazione del percorso e della tempistica delle campagne. [Ulteriori informazioni](../journeys/wait-nodes.md#advanced-wait-settings) |
| Miglioramento | Filtro Membro del gruppo di acquisto - Rimosso | Per un nodo _split path by people_, il filtro _[!UICONTROL Member of Buying Group]_ ora include il vincolo _Is Removed_. Selezionando questa opzione, il filtro può includere o escludere il membro del gruppo di acquisto rimosso. È supportato anche negli elenchi avanzati di Marketo Engage, dove è possibile utilizzare questo nuovo vincolo nel filtro _[!UICONTROL Membro del gruppo di acquisto]_. |
| Miglioramento | Progettazione delle e-mail: punti elenco a più livelli | Gli strumenti per lo spazio di progettazione del contenuto dell’e-mail ora supportano i sub-punti elenco (livelli di punto elenco). |

>[!NOTE]
>
>Queste modifiche alla versione iniziano il 3 febbraio 2026, con un rollout graduale di ciascuna funzione. Le date di rilascio di funzioni e miglioramenti sono soggette a modifiche.

## Funzionalità di IA agentica {#rel-agents}

Nell’interfaccia di chat sono ora disponibili le seguenti funzionalità di IA per l’agente:

| Agente | Aggiornamento | Descrizione |
| ----- | ------ | ----------- |
| Journey Build Agent | Nuovo e aggiornato | Il Journey Build Agent analizza, progetta e collabora sui percorsi in tempo reale, consentendo ai marketer di avviare più rapidamente, migliorare il coinvolgimento e aumentare i tassi di conversione. [Ulteriori informazioni](../agents/journey-skills.md) |
| Agente Audience | Nuovo | L’Agente Audience identifica e crea automaticamente i gruppi acquisti utilizzando dati strutturati e non strutturati. Aiuta i marketer a mirare le persone giuste in modo più rapido e preciso. [Ulteriori informazioni](../agents/audience-skills-b2b.md) |
| [!DNL Marketo Qualifier] | Nuovo | [!DNL Adobe Marketo Qualifier] è un&#39;applicazione basata su IA che si integra con [!DNL Journey Optimizer B2B Edition]. Implementa Account Qualification Agent ed è progettato per semplificare i flussi di lavoro per i rappresentanti di sviluppo aziendale (BDR, Business Development Representative). Automatizza i flussi di lavoro di qualificazione dei potenziali clienti, coinvolgimento degli acquirenti e coinvolgimento degli acquirenti nei vari canali. [Ulteriori informazioni](https://experienceleague.adobe.com/it/docs/marketo-qualifier/using/home){target="_blank"} |

## Note sulla versione 2025.10 {#rel-2025-10}

**Data di distribuzione**: 31 ottobre 2025

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Funzione | Attiva nella destinazione per percorsi | Utilizza la nuova azione per gli account aziendali _Attiva nella destinazione_ per eseguire l’attivazione direttamente per le aziende, anziché per i singoli individui. (Limitato alle società LinkedIn per questa versione). [Ulteriori informazioni](../journeys/action-nodes.md#activate-deactivate-destination) |
| Funzione | Temi del brand | Con i temi del brand, gli utenti non tecnici ora hanno la possibilità di creare contenuti riutilizzabili che si adattano a un brand e a un linguaggio di progettazione specifici aggiungendo stili personalizzati ai modelli standard. [Ulteriori informazioni](../content/brand-themes.md) |
| Funzione | Modelli e-mail - Converti immagine in HTML | Ora puoi utilizzare i file di progettazione archiviati come file di immagine JPG o PNG e generare automaticamente modelli e-mail. [Ulteriori informazioni](../content/email-template-image-convert.md) |
| Funzione | Mappatura utente tipo | Associa i membri dell’account agli utenti tipo stabiliti con la mappatura degli attributi. [Ulteriori informazioni](../admin/persona-mapping.md) |
| Funzione | Sale Insights per Salesforce e Dynamics | I membri del team di vendita possono ora visualizzare i gruppi acquisti in fase di maturazione e gli insight correlati all’interno di un’integrazione Salesforce o Dynamics per identificare nuove opportunità. Sono inclusi i dettagli del gruppo acquisti come fase, punteggio e membri correlati. [Ulteriori informazioni](../buying-groups/incrm-insights.md) |
| Funzione | Attiva pubblico in [!DNL Adobe Target] | Ora puoi attivare un pubblico da un percorso di account a un pubblico di clienti esterno e inviarlo a [!DNL Adobe Target]. Con questa integrazione, puoi fornire un pubblico qualificato tramite una sequenza di percorsi per un&#39;esperienza web progettata in [!DNL Target]. [Ulteriori informazioni](../audiences/target-external-audience.md) |
| Funzione | Dashboard di coinvolgimento web | Una nuova dashboard che fornisce approfondimenti sul modo in cui i visitatori web interagiscono con i contenuti chiave. Segmenta i dati tra i settori e le aree geografiche degli account per aiutarti a comprendere le tendenze di coinvolgimento. [Ulteriori informazioni](../dashboards/web-engagement-dashboard.md) |
| Funzione | Dashboard informazioni sul ruolo | Il nuovo dashboard _[!UICONTROL Role Insights]_ fornisce informazioni sul modo in cui le campagne e i percorsi influiscono sull&#39;acquisizione e sul coinvolgimento dei ruoli dei gruppi di acquisto. [Ulteriori informazioni](../buying-groups/buying-group-role-insights.md) |
| Miglioramento | Miglioramento del punteggio di completezza del gruppo acquisti | Ora puoi assicurarti che i gruppi acquisti riflettano l’effettivo processo decisionale, impostando per i membri dei vari ruoli delle soglie personalizzabili da utilizzare nel punteggio di completezza.  [Ulteriori informazioni](../buying-groups/completeness-scores.md) |
| Miglioramento | Processi di manutenzione del gruppo acquisti | La frequenza del processo di manutenzione del gruppo acquisti è stata aggiornata da settimanale a giornaliera. |
| Miglioramento | Avanzamento del percorso account | Per un percorso pubblicato che si trova nello stato _Live_, _Chiuso a nuovi ingressi_, _Interrotto_ o _Completato_, puoi aprire la mappa del percorso per rivedere un elenco di account per ogni nodo del percorso. |

>[!NOTE]
>
>Queste modifiche alla versione iniziano il 31 ottobre 2025, con un rollout graduale di ciascuna funzione. Le date di rilascio di funzioni e miglioramenti sono soggette a modifiche.

### Architettura aggiornata

Con l’architettura aggiornata, Journey Optimizer B2B Edition e Marketo Engage non si trovano più nello stesso sistema e nello stesso archivio dati. Journey Optimizer B2B Edition riceve dati da Adobe Experience Platform. Tuttavia, continua a fare affidamento su diritti di Marketo Engage e su alcune funzioni di configurazione per il provisioning e la configurazione del sistema.

>[!NOTE]
>
>Le note sulla versione precedenti facevano riferimento a questa distribuzione come *architettura semplificata*. Tale modello è ora l’implementazione predefinita di Journey Optimizer B2B Edition.

Questa implementazione offre diversi vantaggi:

* **Unifica e scala facilmente i dati**: la piattaforma aggiornata supporta modelli di dati complessi, inclusi oggetti personalizzati, gruppi acquisti ed eventi account.
* **Collega più istanze di Adobe Marketo Engage**: gestisci e unifica i dati da più ambienti Adobe Marketo Engage in un’unica posizione.
* **Protezione dei dati**: le funzionalità avanzate di privacy e sicurezza consentono di proteggere le informazioni dei clienti.
* **Progettato per la scalabilità a lungo termine**: questo aggiornamento prepara la tua organizzazione a continui miglioramenti e innovazioni.

>[!NOTE]
>
>Esaminare l&#39;[elenco di controllo installazione](../setup-ultimate.md) per informazioni sulla configurazione.

Le seguenti nuove funzioni e miglioramenti sono disponibili nella versione 2025.10 con l’architettura aggiornata:

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Funzione | Modello dati relazionali | Sfrutta i dati relazionali collegati agli account B2B per filtrare gli account all’interno di un percorso di account o personalizzare il contenuto delle e-mail. Questi dati relazionali possono rappresentare entità aziendali reali come record di acquisto, registrazioni di eventi, licenze software, abbonamenti a servizi o prenotazioni. [Ulteriori informazioni](../admin/xdm-field-management.md#relational-schemas) |
| Funzione | Attivazioni di più Marketo Engage | Configura le connessioni alle istanze Marketo Engage remote e utilizza tali connessioni per configurare le azioni Marketo Engage per i percorsi. Queste azioni, come l’aggiunta/rimozione di persone dagli elenchi o l’aggiunta di persone a una campagna di richieste, si applicano all’istanza di Marketo Engage designata. [Ulteriori informazioni](../admin/marketo-actions-connect.md) |
| Funzione | Deduplica per sovraccarico e-mail | Ora puoi abilitare la deduplica delle e-mail per garantire che la stessa e-mail non venga inviata più volte allo stesso indirizzo in un percorso. Gli indirizzi duplicati vengono bloccati finché il primo record con tale indirizzo e-mail non completa il percorso.  [Ulteriori informazioni](../content/email-deduplication.md) |
| Miglioramento | Ponderazione del punteggio di coinvolgimento - Eventi AEP | La ponderazione del punteggio di coinvolgimento può ora includere uno qualsiasi degli eventi Experience Platform standard o personalizzati e ponderati in base alle tue esigenze. [Ulteriori informazioni](../admin/engagement-score-weighting.md) |
| Miglioramento | Limiti di comunicazione | Il sistema ora rispetta i limiti di comunicazione combinati di Marketo Engage e Journey Optimizer B2B Edition. [Ulteriori informazioni](../admin/configure-channels-emails.md#communication-limits) |

## Note sulla versione 2025.9 {#rel-2025-9}

**Data di distribuzione**: 30 settembre 2025

Questa versione include le seguenti nuove funzionalità e miglioramenti:

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Funzione | Collaborazione sui contenuti delle e-mail | I team di marketing possono ora commentare e collaborare con gli altri utenti di Journey Optimizer B2B Edition, nel contesto di una risorsa e-mail. Possono assegnare ai membri del gruppo un tag per ricevere una notifica e-mail con i dettagli del commento. La notifica è disponibile anche come notifica Pulse. [Ulteriori informazioni](../content/email-collaboration-tools.md) |
| Funzione | Modalità scura per la progettazione di e-mail | Lo spazio di progettazione delle e-mail ora include la possibilità di passare alla _modalità scura_. In modalità scura, puoi visualizzare in anteprima il contenuto dell’e-mail e definire impostazioni personalizzate da mostrare specificamente ai destinatari che visualizzano le e-mail in modalità scura. [Ulteriori informazioni](../content/email-dark-mode.md) |
| Miglioramento | Percorsi - Dividere un percorso per numero di persone nel ruolo | Utilizza un percorso diviso per nodo di account per eseguire il targeting di un account con il numero di persone in uno o più ruoli del gruppo acquisti. Nel percorso puoi valutare la preparazione del gruppo acquisti per avvisi commerciali e altri tipi di coinvolgimento in base alla profondità del ruolo. [Ulteriori informazioni](../journeys/split-merge-paths-nodes.md#buying-group-filtering-accounts) |
| Miglioramento | Percorsi - Filtri persona per eventi | Utilizza i filtri persone per cogliere eventi relativi alle persone. Questi filtri includono la possibilità di eseguire il targeting per un ruolo specifico per un gruppo acquisti corrispondente. [Ulteriori informazioni](../journeys/listen-for-event-nodes.md#filters-people-event) |

>[!NOTE]
>
>Queste modifiche alla versione iniziano il 30 settembre 2025, con un rollout graduale di ciascuna funzione. Le date di rilascio di funzioni e miglioramenti sono soggette a modifiche.

## Note sulla versione 2025.8 {#rel-2025-8}

**Data di distribuzione**: 26 agosto 2025

Questa versione include le seguenti nuove funzionalità e miglioramenti:

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Funzione | Filtri del punteggio di coinvolgimento della persona per modelli di ruolo e percorsi | È ora possibile utilizzare il _Punteggio di coinvolgimento della persona_ come filtro nei modelli di Ruoli utilizzati per la creazione di gruppi acquisti e nei nodi di percorso con percorso suddiviso. [Ulteriori informazioni](../buying-groups/buying-groups-role-templates.md#add-the-template-roles) |
| Funzione | Configurazione dei ruoli personalizzati dei gruppi acquisti | Ora disponi della flessibilità di configurare ruoli personalizzati per i gruppi acquisti, per definire i ruoli specifici nei tuoi casi d’uso. [Ulteriori informazioni](../buying-groups/default-custom-roles.md) |
| Funzione | Configurazione della ponderazione del punteggio di coinvolgimento | Ora puoi assegnare pesi alle attività che influenzano il punteggio di coinvolgimento del gruppo acquisti. Questa funzione include la definizione di modelli di punteggio personalizzati e la modifica del modello attivo che influenza i calcoli del punteggio di coinvolgimento. [Ulteriori informazioni](../admin/engagement-score-weighting.md) |
| Miglioramento | Contenuto condizionale per frammenti | Ora puoi utilizzare gli strumenti del contenuto condizionale per la progettazione di frammenti visivi. [Ulteriori informazioni](../content/conditional-content.md) |
| Miglioramento | Aggiornamento del punteggio di coinvolgimento | La logica del punteggio di coinvolgimento del gruppo acquisti viene aggiornata per normalizzare i punteggi. Inoltre, puoi utilizzare i punteggi di coinvolgimento a livello di membro, nonché i punteggi di coinvolgimento collettivo per l’intero gruppo acquisti. [Ulteriori informazioni](../buying-groups/engagement-scores.md) |
| Miglioramento | Osservabilità attiva del percorso: account in ciascun nodo | Per un percorso di account attivo, puoi accedere a un elenco degli account che hanno raggiunto ciascun nodo account nel percorso. |

## Note sulla versione 2025.6 {#rel-2025-6}

**Data di distribuzione**: 15 luglio 2025

Questa versione include le seguenti nuove funzionalità e miglioramenti:

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Funzione | Integrazione con GenStudio for Performance Marketing | (Disponibilità limitata) Ora puoi integrare le esperienze e-mail di GenStudio for Performance Marketing con Journey Optimizer B2B Edition per migliorare l’efficienza del marketing e mantenere la coerenza del brand. Con questa integrazione, puoi combinare la creazione di contenuti basata sull’intelligenza artificiale di GenStudio con le funzionalità di orchestrazione avanzate di Journey Optimizer B2B Edition. [Ulteriori informazioni](../content/genstudio-email-workflow.md) |
| Funzione | Reporting sul rilevamento di spam | Per evitare i filtri anti-spam e assicurarti che i messaggi vengano recapitati alle caselle in entrata del pubblico, puoi generare un _rapporto spam_ direttamente nello spazio di progettazione delle e-mail. [Ulteriori informazioni](../content/email-spam-report.md) |
| Funzione | Pagina di dettagli sulle persone | Gli utenti possono ora fare clic sul nome di una persona quando viene visualizzato (come collegamento ipertestuale) nella pagina Dashboard intelligente, dettagli gruppo di acquisto e dettagli account. Questa azione apre la pagina dei dettagli della persona associata, con le informazioni per il contatto, la sua attività e i gruppi di acquisto principali coinvolti. [Ulteriori informazioni](../accounts/person-details.md) |
| Funzione | Azioni per account e gruppi acquisti | Intraprendi azioni direttamente dalle pagine dei dettagli dell’account e del gruppo acquisti per un coinvolgimento puntuale e intenzionale. <li>Utilizza l’azione _Invia e-mail_ per inviare un’e-mail di Marketo Engage approvata ai contatti dell’account o ai membri del gruppo acquisti selezionati. [Ulteriori informazioni](../accounts/account-details.md#send-email) <li>Dai dettagli del gruppo acquisti, le azioni includono anche _Assegna un nuovo membro_, _Rimuovi un membro_ e _Modifica un ruolo_. [Ulteriori informazioni](../buying-groups/buying-group-details.md#members-tab) |
| Funzione | Accesso dal CRM alle pagine dei dettagli | Ora puoi configurare collegamenti diretti alle pagine dei dettagli di Journey Optimizer B2B Edition per account, contatti e lead nel tuo strumento di gestione delle relazioni con i clienti (CRM), come Salesforce o Microsoft Dynamics. [Ulteriori informazioni](../accounts/crm-linking.md) |
| Funzione | Supporto per CSS personalizzati nella progettazione dei contenuti | Ora, nello spazio di progettazione, puoi aggiungere un CSS personalizzato durante l’authoring dei contenuti per e-mail e pagine di destinazione. [Ulteriori informazioni](../content/design-custom-css.md) |
| Funzione | Configurazione della mappatura delle parole chiave di intento | Per attivare e gestire il modello di rilevamento intento, gli amministratori ora possono caricare un foglio di calcolo per definire una categoria di mappatura dei dati intento. [Ulteriori informazioni](../admin/intent-data.md) |
| Miglioramento | Simulare il contenuto da riepilogo e-mail | È ora possibile accedere agli strumenti _Simula contenuto_ dal riepilogo dell’e-mail (dettagli e proprietà) quando viene aperto un messaggio dall’elenco E-mail. Questo si aggiunge alla possibilità di accedere a tali strumenti dallo spazio di progettazione delle e-mail. [Ulteriori informazioni](../content/email-simulate-content.md#display-preview) |
| Miglioramento | Visualizzazione del conteggio totale nell’elenco dei modelli di ruoli | La pagina dell’elenco _[!UICONTROL Modelli ruoli]_ è stata migliorata con la visualizzazione del conteggio totale accanto alla barra di ricerca. |

## Note sulla versione 2025.5 {#rel-2025-5}

**Data di distribuzione**: 3 giugno 2025

Questa versione include le seguenti nuove funzionalità e miglioramenti:

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Funzione | Test delle e-mail con Litmus | Con un [account Litmus Enterprise](https://www.litmus.com/email-testing){target="_blank"}, ora puoi visualizzare in anteprima il rendering delle e-mail provenienti da Journey Optimizer B2B Edition nei client e-mail più diffusi. Questa integrazione ti consente di garantire che il contenuto delle e-mail si presenti in modo ottimale e funzioni come previsto in ogni casella in entrata dell’e-mail. [Ulteriori informazioni](../content/email-test-rendering.md) |
| Miglioramento | E-mail duplicata | Quando aggiungi un’e-mail per un nodo di percorso, ora puoi duplicare un’e-mail esistente. Modifica l’impostazione o il contenuto dell’e-mail duplicata oppure lasciala intatta.  [Ulteriori informazioni](../content/add-email.md#add-an-email-to-your-journey) |
| Miglioramento | Formato token Handlebar per e-mail | I token di personalizzazione per il contenuto delle e-mail ora utilizzano un formato aggiornato completamente compatibile con gli script Handlebar. Questo formato utilizza _camel case_ o trattini bassi, eliminando gli spazi. [Ulteriori informazioni](../content/email-authoring.md#personalize-content) |
| Miglioramento | Visualizzazione del conteggio totale per elenchi | Le pagine di elenco _[!UICONTROL Soluzioni di interesse]_ e _[!UICONTROL Percorsi account]_ sono state migliorate con la visualizzazione del conteggio totale accanto alla barra di ricerca. |

## Note sulla versione 2025.4 {#rel-2025-4}

**Data di distribuzione**: 29 aprile 2025

Questa versione include le seguenti nuove funzionalità e miglioramenti:

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Funzione | Elenchi account | Ora puoi creare un elenco account statico o dinamico per eseguire il targeting di account denominati in base a criteri definiti, ad esempio settore, posizione o dimensioni dell’azienda. <a href="../accounts/account-lists.md">Ulteriori informazioni</a> |
| Funzione | Orchestrazione dei percorsi dell’elenco account | Utilizza i nodi delle azioni di percorso per aggiungere e rimuovere account per gli elenchi di account statici. <a href="../accounts/account-lists-journeys.md#take-an-action-node---add-to-account">Ulteriori informazioni</a> |
| Miglioramento | Filtrare l’iscrizione al percorso in Marketo Engage | Utilizza gli elenchi account di Adobe Journey Optimizer B2B Edition per il pubblico del percorso, quindi utilizza il filtro _Membro di un elenco account_ negli elenchi avanzati di Marketo Engage. |
| Funzione | Filtri di inattività | Orchestra i percorsi in base all’inattività nelle campagne e nei programmi di Marketo Engage, inclusi inattività delle e-mail, momenti interessanti, modifiche al valore dei dati e pagine web visitate. |
| Miglioramento | Filtro pagina web visitata | Orchestra i percorsi in base all’attività per le pagine web visitate associate a campagne e programmi di Marketo Engage. |
| Miglioramento | Elenco di e-mail | Visualizza un elenco globale di e-mail attive e bozze per eseguirne la ricerca, la revisione e l’aggiornamento nei percorsi di account associati. <a href="../content/emails-list.md">Ulteriori informazioni</a> |

## Note sulla versione 2025.3 {#rel-2025-3}

**Data di distribuzione**: 1 aprile 2025

Questa versione include le seguenti nuove funzionalità e miglioramenti:

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Funzione | Duplicare i percorsi dell’account | È ora disponibile un’azione di duplica per i percorsi degli account. Puoi duplicare i dettagli per il percorso account o solo un semplice schema della struttura del flusso e del percorso. <a href="../journeys/journeys-overview.md#duplicate-journey">Ulteriori informazioni</a> |
| Funzione | I miei token per percorsi account | Ora puoi definire un set di token personalizzati con valori specifici del percorso account. Questo set di token personalizzati si chiama _I miei token_ e uno qualsiasi di questi token personalizzati è destinato alla personalizzazione durante l’authoring e-mail del percorso. <a href="../content/personalization-my-tokens.md">Ulteriori informazioni</a> |
| Funzione | Elimina fasi del gruppo acquisti | È possibile eliminare il modello delle fasi del gruppo acquisti quando si trova nello stato Bozza o Pubblicato. Se è pubblicato (live), puoi eliminarlo solo se non è associato a una soluzione di interesse. <a href="../buying-groups/buying-group-stages.md#delete-the-buying-group-stages-model">Ulteriori informazioni</a> |
| Miglioramento | Conteggi nodi percorso | È stata migliorata la visibilità dei conteggi a livello di nodo per l’appartenenza a percorsi pubblicati. Nella _mappa del percorso_, i nodi mostrano il _[!UICONTROL Totale account inseriti]_. Quando un addetto al marketing seleziona un nodo di azione, i dettagli a destra includono anche _[!UICONTROL account non ancora attivi su]_. E i dettagli dei nodi _Ascolta un evento_ includono _[!UICONTROL Account in questo passaggio]_. Queste informazioni sono utili per convalidare la progressione dell’account in percorsi live, completati e interrotti. |

## Note sulla versione 2025.2 {#rel-2025-2}

**Data di distribuzione**: 11 marzo 2025

Questa versione include le seguenti nuove funzionalità e miglioramenti:

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Funzione | Campi personalizzabili: frammenti di contenuto | Durante la progettazione di frammenti visivi, puoi designare parametri per un componente nel frammento come modificabili. Questa funzione consente all’autore del messaggio e-mail o del modello di specificare un valore di campo personalizzato che sia specifico per le proprie esigenze. Questo flag di personalizzazione è limitato ai componenti visivi immagine, testo e pulsante. <a href="../content/fragment-authoring.md#enable-fragment-customization">Ulteriori informazioni</a> |
| Funzione | Tipi di duplicazione di percorso | Quando duplichi un percorso account, puoi includere i dettagli del nodo, escluse le e-mail e i messaggi SMS creati in Journey Optimizer B2B Edition. In alternativa, puoi creare una copia semplificata della struttura e dei flussi di tracciato, senza specificare i dettagli e le impostazioni del nodo. <a href="../journeys/journeys-overview.md#duplicate-journey">Ulteriori informazioni</a> |
| Miglioramento | Altri quattro modelli e-mail di esempio | La libreria dei modelli e-mail di esempio ora include quattro modelli _SecurFinancial_ come esempi di contenuto per coinvolgere di nuovo, informare, sviluppare e fornire feedback. |

<!-- | Feature | B2B built-in roles and product permissions | Experience Platform now includes a set of built-in (default) roles that you can use to manage access to the B2B product capabilities. <a href="../admin/user-management.md#b2b-built-in-roles">Learn more</a> <br/>Administrators can now define custom roles in Adobe Experience Platform to include Journey Optimizer B2B Edition product permissions.  <a href="../admin/user-management.md#b2b-product-permissions">Learn more</a> | -->

## Note sulla versione 2025.1 {#Jan-2025}

**Data di distribuzione**: 6 febbraio 2025

Questa versione include le seguenti nuove funzionalità e miglioramenti:

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Funzione | Inoltro degli eventi esperienza | Gli amministratori possono configurare definizioni di eventi basate su Adobe Experience Platform (AEP). Queste configurazioni consentono ai marketer di creare percorsi account che reagiscono agli eventi esperienza di AEP.  <a href="../admin/configure-aep-events.md">Ulteriori informazioni</a> |
| Funzione | Destinazioni dei paid media | Rendi idonee le persone note per le campagne di paid media da un percorso di account in modo da poterle coinvolgere ulteriormente su piattaforme pubblicitarie, come LinkedIn. Utilizza un nodo di percorso suddiviso per segmentare i tipi di pubblico di account in base a un comportamento specifico e identificare gli account che richiedono un ulteriore coinvolgimento. In seguito, aggiungi le persone da tali account a un pubblico di clientela esterna tramite Real-time CDP a una destinazione di paid media supportata. <a href="../journeys/action-nodes.md#journey-optimizer-b2b-actions">Ulteriori informazioni</a> |
| Funzione | Dashboard intelligente | Visualizza il progresso dei gruppi acquisti attraverso i loro percorsi di account, comprese le informazioni generate dall’IA per un’analisi più intelligente e una definizione precisa delle priorità degli account. <a href="../dashboards/intelligent-dashboard.md">Ulteriori informazioni</a> |
| Funzione | Dettagli del gruppo acquisti e dell’account | Visualizza informazioni a livello di gruppo acquisti e di account per disporre di più dati contestuali e storici quando inizi a coinvolgere un cliente.<p>I dettagli del gruppo acquisti includono eventuali intenti di prime parti rilevati. <a href="../buying-groups/buying-group-details.md">Ulteriori informazioni</a><p>La pagina dei dettagli dell’account evidenzia l’aumento del coinvolgimento rilevato come intento, in modo che gli esperti di marketing possano avvisare le vendite in merito agli account pronti per un coinvolgimento incentrato sulle vendite personalizzato.  <a href="../accounts/account-details.md">Ulteriori informazioni</a> |
| Funzione | Dashboard panoramica dei percorsi | Per i percorsi di account, la scheda **[!UICONTROL Panoramica]** fornisce un&#39;istantanea completa dei percorsi attivi, con grafici a cerchi e a barre che categorizzano e quantificano i completamenti e le attività di coinvolgimento. <a href="../dashboards/journeys-dashboard.md">Ulteriori informazioni</a> |
| Funzione | Modifica delle immagini di Adobe Express | Le azioni rapide di Adobe Express consentono di apportare semplici modifiche (ad esempio ritagliare e ridimensionare) alle immagini per conferire un aspetto più curato al contenuto. <a href="../content/image-edit-adobe-express.md#quick-actions-in-adobe-express">Ulteriori informazioni</a>  <p>Per un set più completo di strumenti di progettazione, questa integrazione consente di ottenere una licenza Adobe Express completa in Journey Optimizer B2B Edition. Con questa configurazione, l’interfaccia utente completa di Adobe Express diventa accessibile all’interno dell’area di lavoro locale delle risorse. <a href="../content/image-edit-adobe-express.md#adobe-express-enterprise-license">Ulteriori informazioni</a> |
| Funzione | Filtri intento per ruoli di gruppi acquisti | Nell’invio di parole chiave di intento, il modello di rilevamento intento prevede una soluzione o un prodotto di interesse con sufficiente affidabilità in base all’attività di un lead. <a href="../admin/intent-data.md">Ulteriori informazioni</a> <p>Questi dati di intento sono disponibili per definire le condizioni dei ruoli del gruppo acquisti <a href="../buying-groups/buying-groups-role-templates.md#add-the-template-roles">Ulteriori informazioni</a> |
| Miglioramento | Supporto di eventi Marketo Engage nei percorsi | Il nodo di percorso _Ascolta evento_ ora supporta due eventi Marketo Engage a livello di persone: _Visite alla pagina Web_ e _Compila modulo_. <a href="../journeys/listen-for-event-nodes.md#listen-for-marketo-engage-event">Ulteriori informazioni</a> |
| Miglioramento | Filtri del gruppo acquisti per elenchi avanzati di Marketo Engage | Visualizza e crea elenchi avanzati con filtri del gruppo acquisti in Marketo Engage. Questi filtri aggiunti consentono di eliminare e includere i membri del gruppo acquisti in campagne e programmi Marketo Engage da percorsi di account in Journey Optimizer B2B Edition. _Funzione obsoleta_ |
| Miglioramento | Filtro di iscrizione all’elenco Marketo Engage per percorsi e ruoli | In Journey Optimizer B2B, verifica l’iscrizione all’elenco Marketo Engage come condizione per un nodo di _percorso suddiviso da persone_ per eliminare la duplicazione nelle attività di percorso. <a href="../journeys/split-merge-paths-nodes.md#add-a-split-path-by-people-node">Ulteriori informazioni</a> <p> Per i modelli dei ruoli del gruppo acquisti, utilizza l’iscrizione all’elenco come condizione del ruolo. <a href="../buying-groups/buying-groups-role-templates.md#add-the-template-roles">Ulteriori informazioni</a> |
| Miglioramento | Dashboard panoramica del coinvolgimento | Questa dashboard viene aggiornata per fornire una visione completa del coinvolgimento. Mostra metriche in tempo reale di interazioni tra account e singoli individui tramite grafici a cerchi istantanei e grafici a linee che rivelano le tendenze nel tempo. <a href="../dashboards/engagement-dashboard.md">Ulteriori informazioni</a> |

## Versioni del 2024 {#2024-releases}

Espandi i seguenti elenchi per le funzioni e i miglioramenti di Journey Optimizer B2B Edition rilasciati nel 2024.

+++Note sulla versione di ottobre 2024

**Data di distribuzione**: 29 ottobre 2024

Questa versione include le seguenti nuove funzionalità e miglioramenti:

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Funzione | Contenuto condizionale nelle e-mail | Personalizza il contenuto delle e-mail in base al comportamento del destinatario e alle caratteristiche del profilo, sia a livello di account che di lead. <p>Quando crei un’e-mail per il percorso dell’account nello spazio di progettazione visiva dell’e-mail, utilizza le regole condizionali per definire più varianti per qualsiasi componente di contenuto. <a href="../content/conditional-content.md">Ulteriori informazioni</a> |
| Funzione | Azioni delle persone _Aggiungi all’elenco_ e _Rimuovi dall’elenco_ in percorsi | Utilizzare le azioni di percorso per aggiungere o rimuovere utenti da un elenco statico in un&#39;istanza di Marketo Engage connessa, in coordinamento con l&#39;orchestrazione del percorso di account. <a href="../journeys/action-nodes.md">Ulteriori informazioni</a> |
| Funzione | Governance dei contenuti e blocco dei componenti | Per garantire il rispetto delle progettazioni di contenuti approvate, utilizza le funzioni di governance dei contenuti per bloccare i componenti di contenuto dei modelli e-mail. Attivando la governance dei contenuti nel modello e-mail, i marketer possono modificare solo gli elementi consentiti per mantenerli allineati alla strategia dei contenuti. <a href="../content/template-content-governance.md">Ulteriori informazioni</a> |
| Funzione | Fasi del gruppo acquisti | Quando definisci e pubblichi un modello di staging personalizzato per gruppi acquisti, puoi tenere traccia della progressione del gruppo acquisti attraverso le sue fasi del ciclo di vita. Utilizza queste fasi per identificare le prossime azioni migliori per i membri del gruppo acquisti. Puoi configurare le regole di transizione e i nodi del percorso che determinano la progressione delle fasi e attivano le azioni in base alle modifiche. <a href="../buying-groups/buying-group-stages.md">Ulteriori informazioni</a> |
| Miglioramento | Nuovi modelli e-mail pronti all’uso | La libreria dei modelli di esempio ora include ulteriori modelli e-mail progettati per i marketer B2B. Utilizza questi modelli di esempio come punto di partenza e aggiungi il branding e la messaggistica. <a href="../content/email-templates.md#select-a-design-template">Ulteriori informazioni</a> |
| Miglioramento | Campi personalizzati come attributi persona | Se hai dei campi persona personalizzati definiti nello schema del pubblico di account in Experience Platform, questi campi sono disponibili per l’utilizzo come attributi persona in determinate condizioni. Utilizza questi attributi personalizzati in: <li>Modelli di ruoli: <a href="../buying-groups/buying-groups-role-templates.md#add-the-template-roles">ulteriori informazioni</a></li><li>Dividi percorsi per nodi percorso persone: <a href="../journeys/split-merge-paths-nodes.md#add-a-split-path-by-people-node">ulteriori informazioni</a></li> |
| Miglioramento | Impostazioni del canale e-mail | Le impostazioni delle e-mail sono ora visibili nell’interfaccia di Journey Optimizer B2B Edition. Puoi rivedere rapidamente le configurazioni correnti e gli amministratori possono fare clic su _[!UICONTROL Modifica impostazioni]_ per passare direttamente alle impostazioni in Marketo Engage e aggiornarle in base ai requisiti dell’organizzazione. <a href="../admin/configure-channels-emails.md">Ulteriori informazioni</a> |

+++

+++Note sulla versione di settembre 2024

**Data di distribuzione**: 7 ottobre 2024

Questa versione include le seguenti nuove funzionalità e miglioramenti:

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Miglioramento | Libreria di risorse centrale | La _libreria di risorse centrale_ avanzata consente di utilizzare tutte le risorse immagine nell’istanza di Marketo Engage, nelle aree di lavoro di Design Studio. Esistono guardrail incorporati che impediscono le modifiche alle risorse Marketo Engage da Journey Optimizer B2B Edition, nonché le operazioni di eliminazione e spostamento. Queste protezioni garantiscono la conservazione delle risorse di origine (Marketo Engage Design Studio) consentendo al tempo stesso la lettura e il riutilizzo senza interruzioni in Journey Optimizer B2B Edition.<p>Per le risorse da utilizzare esclusivamente in Journey Optimizer B2B Edition, un’area di lavoro specifica fornisce funzioni di gestione risorse complete. <a href="../content/internal-image-assets.md">Ulteriori informazioni</a> |
| Funzione | Risorse con accesso recente | La pagina Home dell’app Journey Optimizer B2B Edition ora include la sezione _[!UICONTROL Accesso recente]_, che fornisce un elenco delle risorse utilizzate più di recente dall’addetto marketing o dall’amministratore. Puoi utilizzare questo elenco per passare direttamente alla risorsa su cui hai lavorato di recente senza passare attraverso una serie di pagine di risorse e di ricerche. <p>L’elenco fornisce informazioni aggiuntive relative alla modifica, in modo da poter decidere quale delle risorse deve essere ulteriormente modificata dall’ultima sessione. Per le risorse e-mail, l’elenco visualizza il percorso dell’account in cui viene utilizzata la risorsa e-mail. <a href="../home-page.md">Ulteriori informazioni</a> |
| Miglioramento | Nodo del percorso suddiviso: riordinare percorsi | Nei nodi del percorso suddivisi, il filtro dei percorsi viene valutato in ordine decrescente. Ogni persona o account procede lungo il primo percorso corrispondente. Per riordinare i percorsi definiti, fai clic sulle frecce su e giù, in alto a destra di ciascuna scheda del percorso, per spostarlo in alto o in basso nell’elenco. <a href="../journeys/split-merge-paths-nodes.md#split-paths">Ulteriori informazioni</a> |
| Miglioramento | Nodo del percorso suddiviso: attributi di condizione della cronologia dell’attività aggiuntiva | Quando si utilizzano le condizioni per definire il filtro del percorso di un nodo suddiviso secondo le persone, sono disponibili due attributi aggiuntivi: _E-mail aperta_ e _E-mail consegnata_. Queste aggiunte forniscono maggiore flessibilità per filtrare le persone nel percorso in base all’attività e-mail. <a href="../journeys/split-merge-paths-nodes.md#split-paths-by-accounts">Ulteriori informazioni</a> |

+++

+++Note sulla versione di agosto 2024

**Data di distribuzione**: 29 agosto 2024

Questa versione include le seguenti nuove funzionalità e miglioramenti:

| Tipo | Elemento | Descrizione |
| ---- | ---- | ----------- |
| Funzione | Tipi di pubblico associati all’account LinkedIn | Genera tipi di pubblico LinkedIn Ad tramite tipi di pubblico associati all’account, per aiutarti a riempire ruoli vuoti nei gruppi acquisti. Definendo un set di filtri di gruppi acquisti, puoi mantenere un pubblico associato a LinkedIn per eseguire il targeting dei potenziali clienti che corrispondono ai parametri del gruppo acquisti. <p>Questa funzione sfrutta le destinazioni di Experience Platform per gestire alcuni aspetti dell’integrazione. <a href="../data/linkedin-account-matched-audiences.md">Ulteriori informazioni</a> |
| Miglioramento | Ciclo di vita dello stato per i frammenti di contenuto visivo | I frammenti visivi vengono ora gestiti tramite un ciclo di vita dello stato. Lo stato del frammento determina la sua disponibilità per l’utilizzo in un messaggio o in un modello e-mail e le modifiche che puoi apportarvi. <p>Questo flusso di lavoro ottimizzato permette di gestire facilmente i contenuti riutilizzati in base al calendario delle comunicazioni e delle promozioni. <a href="../content/fragments.md#fragment-status-and-lifecycle">Ulteriori informazioni</a> |

+++
