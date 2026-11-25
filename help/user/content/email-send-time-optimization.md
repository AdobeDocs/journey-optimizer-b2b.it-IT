---
title: Ottimizzazione dell’ora di invio delle e-mail
description: L’ottimizzazione del tempo di invio (STO) in Adobe Journey Optimizer personalizza la consegna e-mail per i percorsi di persone. Scopri come abilitare l’STO e migliorare il coinvolgimento.
feature: Person Journeys, Channels
role: User
exl-id: a0423bdc-f2ad-450b-9dc6-b9f2f7a1ef8c
autotag-review: '2026-04-29T23:21:59.633Z'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: f01b5556-e951-40ba-8625-2e3001864f2b
    internal-label: Communication channels
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
  - id: d77af7eb-afc3-53f3-a50c-dabc0d05ecfd
    internal-label: Channels
subfeature_v2:
  - id: ff0c35fa-aa7e-4050-a37c-198fcacd09e6
    internal-label: Email channel
  - id: af7eab5e-3580-4254-9f56-3c20b4f6ef42
    internal-label: Journey Actions
  - id: ba367494-9862-4596-bd6f-299c7e10a46b
    internal-label: Person Journeys
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 876251dd1b69fc768c790daf0b9b1482015d69af
workflow-type: tm+mt
source-wordcount: '477'
ht-degree: 0%
---
# Ottimizzazione dell’ora di invio delle e-mail

Utilizza la funzione di ottimizzazione del tempo di invio per personalizzare la tempistica di consegna delle e-mail per [percorsi di persone](../journeys/journeys-overview.md) prevedendo quando è più probabile che ogni profilo sia coinvolto. Invece di un tempo di invio fisso, STO utilizza segnali storici di coinvolgimento e-mail per pianificare la consegna al momento ottimale per ogni destinatario, migliorando il coinvolgimento complessivo.

STO analizza il coinvolgimento storico di ciascun profilo utilizzando un modello di linguaggio di grandi dimensioni. Prevede e classifica i potenziali tempi di invio, quindi pianifica la consegna al momento più alto nella finestra di ottimizzazione.

## Disponibilità e ambito correnti

L’ottimizzazione dell’ora di invio è attualmente supportata per:

* **Tipo di Percorso**: Percorsi di persone
* **Canale**: e-mail
* **Configurazione**: _Invia e-mail_ nodo azione
* **Generazione rapporti**: [!DNL Coworker] chat attraverso le abilità di osservabilità del percorso

  Gli approfondimenti sulle prestazioni, come l&#39;utilizzo, l&#39;incremento del coinvolgimento e i confronti STO e non-STO, sono disponibili tramite query in linguaggio naturale nella chat di [!DNL Coworker].

>[!BEGINSHADEBOX]

Ci sono molti **_miglioramenti futuri_** pianificati per STO:

* Supporto per _Percorsi di account_
* Configurazione STO globale nell&#39;area _[!UICONTROL Amministrazione]_
* Abilitazione STO a livello di percorso
* Divisioni di test/controllo configurabili
* Un dashboard dedicato per la generazione di rapporti STO

>[!ENDSHADEBOX]

## Configurazione

Puoi configurare l&#39;ottimizzazione dell&#39;ora di invio quando [aggiungi un _[!UICONTROL Esegui un&#39;azione]_ nodo](../journeys/action-nodes.md) a un percorso di persone.

1. Per _[!UICONTROL Seleziona azione]_, scegli **[!UICONTROL Invia e-mail]**.

1. Utilizza l&#39;interruttore **[!UICONTROL Ottimizzazione dell&#39;ora di invio]** per abilitare la funzione.

1. Per specificare la distribuzione della finestra e del test, impostare le opzioni STO:

   * **[!UICONTROL Invia entro]** - Questo valore determina la finestra di ottimizzazione (in giorni), che è l&#39;intervallo di tempo in cui è possibile recapitare le e-mail. Ad esempio, per un webinar che si svolge in cinque giorni, puoi impostare una finestra di quattro o cinque giorni. STO seleziona il tempo di invio migliore previsto per ciascun profilo all’interno di questa finestra.

   * **STO / Distribuzione fissa** - STO crea automaticamente una _suddivisione test e controllo_ per suddividere i profili idonei tra i tempi di invio ottimizzati e quelli fissi. La suddivisione consente un confronto diretto delle prestazioni. (I miglioramenti futuri sono pianificati per consentire percentuali di suddivisione personalizzate).

   >[!NOTE]
   >
   >I profili con una solida cronologia di coinvolgimento vengono suddivisi in gruppi di controllo e di test in modo uniforme per misurare l’impatto dell’operazione STO. Per garantire risultati statisticamente affidabili, la suddivisione tra STO e non STO è limitata tra il 30% e il 70%. Questo aiuta a evitare che le coorti più piccole distorcano i risultati e garantisce confronti significativi.

   ![Invia nodo del percorso di posta elettronica - Opzioni di ottimizzazione del tempo di invio](./assets/email-node-send-time-optimization.png){width="700" zoomable="no"}

1. Subito dopo il nodo _[!UICONTROL Invia e-mail]_, [aggiungi un nodo _Attendi_](../journeys/wait-nodes.md).

   Un nodo di attesa deve seguire immediatamente un’azione e-mail abilitata per STO. L’aggiunta di questo nodo assicura che i profili rimangano nel percorso fino a quando la finestra di ottimizzazione completa non viene cancellata e tutti gli invii dell’STO non vengono completati. Se si omette questo nodo, il sistema contrassegna la configurazione come non valida.

1. Dopo aver completato il resto del percorso di persone, procedi alla [pubblicazione](../journeys/create-publish-journey.md#publish-a-journey).

## Informazioni su STO

Gli approfondimenti STO vengono distribuiti tramite _[!DNL Coworker]chat_ utilizzando [_abilità di osservabilità di percorso_](../agents/journey-skills.md#journey-observability-skills). Puoi eseguire query sull’utilizzo, sulle metriche di coinvolgimento, sui risultati di test/controlli, sulle prestazioni dei nodi e sull’impatto complessivo del percorso.
