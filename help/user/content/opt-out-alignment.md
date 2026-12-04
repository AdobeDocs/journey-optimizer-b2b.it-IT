---
title: Allinea rinunce e-mail con [!DNL Marketo Engage]
description: Scopri come mantenere allineati gli annullamenti degli abbonamenti alle e-mail in [!DNL Journey Optimizer B2B Edition], [!DNL Experience Platform] e un’istanza di produzione [!DNL Marketo Engage].
feature: Setup, Channels
role: Admin, User
autotag-review: '2026-10-06T17:03:28.864Z'
TQID: 'https://experienceleague.adobe.com/u8z1-RuRtIAz1Ejr2hE5hT7-h4BziipgnhVYar50Bzo'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: 4515ee43-e3ce-55db-9ba1-60b2b42b9d75
    internal-label: Privacy
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
  - id: d77af7eb-afc3-53f3-a50c-dabc0d05ecfd
    internal-label: Channels
  - id: f01b5556-e951-40ba-8625-2e3001864f2b
    internal-label: Communication channels
subfeature_v2:
  - id: ff0c35fa-aa7e-4050-a37c-198fcacd09e6
    internal-label: Email channel
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: bf630917cb9c6c5542dcbde3f9fd5707c87ca636
workflow-type: tm+mt
source-wordcount: '1219'
ht-degree: 1%
---
# Allinea le rinunce e-mail con [!DNL Marketo Engage] {#align-opt-outs}

Se utilizzi anche un&#39;istanza di [!DNL Marketo Engage] di produzione, puoi mantenere allineate le rinunce e-mail (annullamenti iscrizione) per [!DNL Journey Optimizer B2B Edition], [!DNL Experience Platform] e [!DNL Marketo Engage]. Una persona che annulla l’abbonamento a un sistema viene quindi soppressa in tutti i sistemi. Un&#39;istanza [!DNL Marketo Engage] di produzione è facoltativa, pertanto questa pagina si applica solo se ne utilizzi una. Per informazioni su come [!DNL Journey Optimizer B2B Edition] valuta il consenso durante l&#39;invio, consulta [Preferenze di consenso](./channels-consent-preferences.md).

## Sistemi interessati {#align-systems}

| Sistema | Ruolo nell’allineamento della rinuncia |
| --- | --- |
| [!DNL Experience Platform] ([!DNL Real-Time CDP]) | Archivio profili e origine di verità per [!DNL Journey Optimizer B2B Edition]. Contiene l’attributo di consenso che tutte le origini aggiornano. |
| [!DNL Journey Optimizer B2B Edition] | Invia e-mail e acquisisce gli annullamenti dell’abbonamento tramite un evento di annullamento dell’abbonamento e-mail. |
| Provisioning dell&#39;istanza [!DNL Marketo Engage] eseguito per [!DNL Journey Optimizer B2B Edition] | Istanza in background che attiva la consegna e i flussi di lavoro e-mail per [!DNL Journey Optimizer B2B Edition]. Non è rivolto ai clienti e non viene utilizzato direttamente. |
| Istanza [!DNL Marketo Engage] di produzione | Istanza [!DNL Marketo Engage] primaria. Può eseguire azioni attivate da [!DNL Journey Optimizer B2B Edition], ma non condivide dati con [!DNL Journey Optimizer B2B Edition]. I relativi dati raggiungono [!DNL Experience Platform] solo quando è stata impostata come connessione di origine. |

Il diagramma seguente mostra il modo in cui le rinunce si spostano tra questi sistemi per ciascuna opzione di allineamento descritta più avanti in questa pagina.

![Tre opzioni allineano il consenso e-mail tra le e-mail del percorso, [!DNL Marketo Engage] e [!DNL Experience Platform].](./assets/opt-out-alignment-overview.svg){width="800" zoomable="yes"}

## Come viene memorizzato il consenso {#align-consent-storage}

Tutte le origini aggiornano un singolo attributo di consenso (consenso o rinuncia) sul profilo [!DNL Experience Platform]. [!DNL Journey Optimizer B2B Edition] e [!DNL Marketo Engage] scrivono entrambi nello stesso attributo. Un evento per l&#39;annullamento dell&#39;iscrizione viene generato separatamente quando una persona rinuncia tramite un&#39;e-mail, sia in [!DNL Journey Optimizer B2B Edition] che in [!DNL Marketo Engage].

| Sistema | Campo | Valori |
| --- | --- | --- |
| [!DNL Experience Platform] (origine della verità per [!DNL Journey Optimizer B2B Edition]) | `consents.marketing.email.val` | `n` (rinuncia) o nessun valore |
| [!DNL Marketo Engage] | `unsubscribed` | `TRUE` / `FALSE` |

La connessione di origine [!DNL Marketo Engage] mappa `unsubscribed` a `consents.marketing.email.val`. `TRUE` diventa `n`. `FALSE` non genera alcun valore, che [!DNL Journey Optimizer B2B Edition] considera come acconsentito.

>[!CAUTION]
>
>I campi utilizzano diversi formati di valore e significati. Ad esempio, in [!DNL Marketo Engage] `unsubscribed = TRUE` significa che la persona ha rinunciato, mentre in [!DNL Experience Platform] `val = n` significa che ha rinunciato. Mappa attentamente i valori.
>
>Poiché [!DNL Journey Optimizer B2B Edition] e [!DNL Marketo Engage] scrivono nello stesso attributo di consenso, la sincronizzazione solo sull&#39;attributo può causare la sovrascrittura di quelli precedenti da parte dell&#39;ultimo aggiornamento e la creazione di cicli di feedback. Le seguenti opzioni evitano questo problema eseguendo la sincronizzazione dall’evento unsubscribe o da una singola origine.

## Pianificazione di sincronizzazione {#align-sync-schedule}

[!DNL Journey Optimizer B2B Edition] e [!DNL Experience Platform] sincronizzano il consenso in background secondo una pianificazione asimmetrica:

* Da [!DNL Journey Optimizer B2B Edition] a [!DNL Experience Platform]: circa ogni 4 ore
* Da [!DNL Experience Platform] a [!DNL Journey Optimizer B2B Edition]: circa ogni 24 ore

[!DNL Marketo Engage] dati che immettono [!DNL Experience Platform] tramite flussi di connessione di origine in circa ogni 15 minuti.

>[!NOTE]
>
>Le latenze in questa pagina sono valori approssimativi osservati durante il test. Non si tratta di impegni relativi ai livelli di servizio.

## Opzioni di allineamento {#align-options}

Le opzioni seguenti descrivono entrambe le direzioni di sincronizzazione. Le opzioni 1 e 2 inviano rinunce da [!DNL Journey Optimizer B2B Edition] a [!DNL Marketo Engage]. L&#39;opzione 3 invia le rinunce da [!DNL Marketo Engage] a [!DNL Journey Optimizer B2B Edition] e supporta anche la rinuncia.

| | Opzione 1: azione del Percorso | Opzione 2: attivazione del pubblico | Opzione 3: pagina per annullare l&#39;abbonamento di [!DNL Marketo Engage] |
| --- | --- | --- | --- |
| Direzione | Da [!DNL Journey Optimizer B2B Edition] a [!DNL Marketo Engage] | Da [!DNL Journey Optimizer B2B Edition] a [!DNL Marketo Engage] | Da [!DNL Marketo Engage] a [!DNL Journey Optimizer B2B Edition] |
| Acquisizione dell’annullamento dell’abbonamento | [!DNL Journey Optimizer B2B Edition] | [!DNL Journey Optimizer B2B Edition] | [!DNL Marketo Engage] |
| Latenza approssimativa | Circa 30 minuti | Circa 24-48 ore | Circa 24 ore |

### Opzione 1: azione del Percorso {#align-option-journey}

Un percorso di persone [!DNL Journey Optimizer B2B Edition] ascolta l&#39;evento di annullamento dell&#39;abbonamento e chiama direttamente una campagna [!DNL Marketo Engage]. Questa opzione è la più veloce e fornisce una soppressione quasi in tempo reale. La modifica torna a [!DNL Experience Platform] tramite la connessione di origine [!DNL Marketo Engage] esistente.

![Un percorso di persone richiede a una campagna [!DNL Marketo Engage] di registrare l&#39;annullamento dell&#39;iscrizione a un&#39;e-mail e di sincronizzare il consenso.](./assets/opt-out-option-1-journey-action.svg){width="800" zoomable="yes"}

**Flusso di dati:**

1. Una persona annulla l&#39;iscrizione tramite un&#39;e-mail di [!DNL Journey Optimizer B2B Edition]. Viene generato l&#39;evento `directMarketing.emailUnsubscribed`, con ambito `mailingKey.sourceType`.
1. Un percorso di persone ascolta l&#39;evento ed esegue l&#39;azione **Richiedi campagna**.
1. Una campagna trigger nell&#39;istanza di produzione [!DNL Marketo Engage] esegue un passaggio di flusso **Modifica valore dati** che imposta `unsubscribed` su `TRUE`.
1. L&#39;aggiornamento torna a [!DNL Experience Platform] tramite la connessione di origine [!DNL Marketo Engage].

L&#39;annullamento dell&#39;abbonamento raggiunge anche [!DNL Experience Platform] direttamente tramite la sincronizzazione in background da [!DNL Journey Optimizer B2B Edition] (circa 4 ore).

**Latenza:** Circa 30 minuti. Sono inclusi da [!DNL Journey Optimizer B2B Edition] a [!DNL Marketo Engage] (quasi in tempo reale), la campagna avanzata [!DNL Marketo Engage] e da [!DNL Marketo Engage] a [!DNL Experience Platform] (circa 15 minuti).

**Configurazione effettuata:**

* In [!DNL Journey Optimizer B2B Edition]: integrazione con l&#39;istanza di produzione [!DNL Marketo Engage], configurazione dell&#39;evento XDM per `emailUnsubscribed` (incluso `mailingKey.sourceType`) e un percorso di persone con l&#39;azione **Richiedi campagna**.
* In [!DNL Marketo Engage]: programma operativo con una campagna trigger in **Richiedi campagna** che esegue **Modifica valore dati**.

**Vantaggi:**

* La più veloce delle tre opzioni.
* Con ambito `sourceType`, solo gli annullamenti dell&#39;iscrizione che hanno origine in [!DNL Journey Optimizer B2B Edition] si propagano.

**Considerazioni:** è necessario generare e gestire un&#39;azione di percorso e una campagna smart ricevente.

### Opzione 2: attivazione del pubblico {#align-option-audience}

[!DNL Experience Platform] crea un pubblico dall&#39;evento di annullamento dell&#39;abbonamento e lo attiva in [!DNL Marketo Engage]. La logica risiede in [!DNL Experience Platform]. Per supportare l’opt-in è necessario un criterio basato sul tempo.

![[!DNL Experience Platform] attiva un pubblico per cui è stato annullato l&#39;abbonamento a [!DNL Marketo Engage], in cui una campagna registra le rinunce.](./assets/opt-out-option-2-audience-activation.svg){width="800" zoomable="yes"}

**Flusso di dati:**

1. Una persona annulla l&#39;iscrizione tramite un&#39;e-mail di [!DNL Journey Optimizer B2B Edition] e l&#39;evento di annullamento dell&#39;iscrizione viene inviato a [!DNL Experience Platform].
1. In [!DNL Experience Platform], un pubblico è basato sull&#39;evento di annullamento dell&#39;abbonamento, utilizzando un criterio basato sul tempo per l&#39;opt-in.
1. Il pubblico è attivato in [!DNL Marketo Engage] tramite la destinazione [!DNL Marketo Engage].
1. Una campagna Smart [!DNL Marketo Engage] legge l&#39;appartenenza al pubblico e imposta `unsubscribed` su `TRUE`.

**Latenza:** Circa 24-48 ore. Ciò include da [!DNL Journey Optimizer B2B Edition] a [!DNL Experience Platform] (circa 4 ore), segmentazione batch [!DNL Experience Platform] (ogni 24 ore), attivazione (circa 2 ore), la campagna avanzata [!DNL Marketo Engage] e da [!DNL Marketo Engage] a [!DNL Experience Platform] (circa 15 minuti).

**Configurazione effettuata:**

* In [!DNL Experience Platform]: un pubblico basato sull&#39;evento di annullamento dell&#39;abbonamento (non l&#39;attributo di consenso condiviso), un criterio basato sul tempo per l&#39;opt-in e una destinazione [!DNL Marketo Engage] con attivazione.
* In [!DNL Marketo Engage]: una campagna avanzata che legge l&#39;iscrizione al pubblico ed esegue **Modifica valore dati**.

**Vantaggi:**

* È basato sull’evento anziché sull’attributo condiviso, il che evita i cicli di feedback.
* Il criterio basato sul tempo rimuove le persone dal pubblico a cui viene annullato l’abbonamento quando rinunciano.

**Considerazioni:**

* Più lenta rispetto alle altre opzioni, perché dipende dalla pianificazione della segmentazione batch.
* Altri sistemi da allineare ([!DNL Journey Optimizer B2B Edition] a [!DNL Experience Platform], [!DNL Experience Platform] a [!DNL Marketo Engage] e [!DNL Marketo Engage] a [!DNL Experience Platform]).

### Opzione 3: pagina per annullare l&#39;abbonamento di [!DNL Marketo Engage] {#align-option-marketo-page}

Anziché utilizzare una pagina per l&#39;annullamento dell&#39;iscrizione di [!DNL Journey Optimizer B2B Edition], utilizzare la pagina per l&#39;annullamento dell&#39;iscrizione di [!DNL Marketo Engage] nell&#39;istanza di produzione. Quando una persona annulla l&#39;iscrizione, [!DNL Marketo Engage] imposta il campo `unsubscribed` della persona su `TRUE`. La connessione di origine [!DNL Marketo Engage] sincronizza il record persona in [!DNL Experience Platform] e mappa il campo sull&#39;attributo di consenso. La sincronizzazione in background passa quindi la modifica a [!DNL Journey Optimizer B2B Edition].

![[!DNL Marketo Engage] annulla l&#39;iscrizione all&#39;aggiornamento di [!DNL Experience Platform] profili per eliminare le e-mail di percorso.](./assets/opt-out-option-3-marketo-unsubscribe-page.svg){width="800" zoomable="yes"}

**Flusso di dati:**

1. Una persona annulla l&#39;abbonamento tramite la pagina di annullamento dell&#39;abbonamento [!DNL Marketo Engage] (o tramite un modulo web o un aggiornamento del CRM). [!DNL Marketo Engage] imposta `unsubscribed` su `TRUE` nel record persona.
1. La connessione di origine [!DNL Marketo Engage] sincronizza il record persona in [!DNL Experience Platform] e mappa `unsubscribed` in `consents.marketing.email.val` (impostato su `n`).
1. La sincronizzazione in background passa l&#39;attributo di consenso aggiornato da [!DNL Experience Platform] a [!DNL Journey Optimizer B2B Edition].
1. Persona eliminata in [!DNL Journey Optimizer B2B Edition].

**Latenza:** Circa 24 ore. Ciò include da [!DNL Marketo Engage] a [!DNL Experience Platform] (circa 15 minuti) e da [!DNL Experience Platform] a [!DNL Journey Optimizer B2B Edition] (circa 24 ore).

**Configurazione effettuata:** Le opzioni esistenti per l&#39;annullamento dell&#39;iscrizione di [!DNL Marketo Engage] (e-mail, modulo Web o CRM) e la connessione di origine di [!DNL Marketo Engage] in [!DNL Experience Platform].

**Vantaggi:**

* Riutilizza la connessione di origine esistente, quindi sono necessarie poche nuove impostazioni.
* Fornisce un percorso sia per gli annullamenti dell’abbonamento che per il consenso.

**Considerazioni:**

* Gli annullamenti degli abbonamenti che si verificano nella pagina di annullamento degli abbonamenti [!DNL Marketo Engage] non sono inclusi nei report e-mail di [!DNL Journey Optimizer B2B Edition].
* L&#39;imposizione in [!DNL Journey Optimizer B2B Edition] richiede circa 24 ore, a causa della sincronizzazione in background da [!DNL Experience Platform].

## Raccomandazione di Opt-in {#align-opt-in}

Mantenere il consenso sulla route [!DNL Marketo Engage]. Il nuovo consenso ha origine in [!DNL Marketo Engage] e passa attraverso lo stesso percorso di connessione di origine dell&#39;opzione 3, anziché attraverso un centro preferenze separato incorporato in [!DNL Journey Optimizer B2B Edition].

![[!DNL Marketo Engage] profili opt-in aggiornati [!DNL Experience Platform] per ripristinare l&#39;idoneità per le e-mail di percorso.](./assets/opt-in-marketo-route.svg){width="700" zoomable="yes"}

1. Una persona acconsente tramite un modulo web [!DNL Marketo Engage] o un rappresentante commerciale aggiorna il record nel CRM.
1. La connessione di origine [!DNL Marketo Engage] sincronizza il record persona in [!DNL Experience Platform]. Con `unsubscribed` impostato su `FALSE`, l&#39;attributo di consenso viene cancellato e la persona viene trattata come acconsentito.
1. La persona è idonea a ricevere di nuovo l&#39;e-mail da [!DNL Journey Optimizer B2B Edition].

Questa route riutilizza la configurazione esistente, mantiene un&#39;unica origine per il consenso ripetuto ed evita di scrivere l&#39;attributo di consenso condiviso da più sistemi, che è il luogo in cui si verificano rischi di sovrascrittura e ciclo di feedback. Se utilizzi l’opzione 2, utilizza anche il criterio basato sul tempo relativo al pubblico in modo che le persone che rinunciano ritirandosi abbandonino il pubblico per cui viene annullato l’abbonamento.
