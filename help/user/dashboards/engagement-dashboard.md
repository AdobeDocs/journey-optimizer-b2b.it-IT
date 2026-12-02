---
title: Dashboard panoramica del coinvolgimento
description: Scopri in che modo i filtri e le attività determinano i conteggi coinvolti e non coinvolti per account, gruppi di acquisto e persone nel dashboard Panoramica coinvolgimento.
feature: Dashboards, Engagement
role: User
exl-id: 46363ed8-755a-4368-b53c-0b3629b64934
autotag-review: 2026-03-30T22:44:41.871Z
TQID: 'https://experienceleague.adobe.com/kPDEmNYLphx3OIt8Q7LmK3Ofjsj9Gl8giNQ2aTh9H-0'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: afadf741-c5fe-42cd-8013-23bb6ff2d1bc
    internal-label: Buying Groups
  - id: f979fe0e-02fe-4599-b492-7b3df1d4e7dc
    internal-label: Intelligent Insights
  - id: 7da10825-0f0b-5df3-8450-465ae8d76951
    internal-label: Dashboards
subfeature_v2:
  - id: d5e018de-9479-48a8-96a8-176c73166631
    internal-label: Engagement
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
source-git-commit: 0bc88b797fe052d0e103d556c3dbacf1c651f558
workflow-type: tm+mt
source-wordcount: '693'
ht-degree: 5%
---
# Dashboard panoramica del coinvolgimento

Utilizzare il dashboard Panoramica coinvolgimento in [!DNL Adobe Journey Optimizer B2B Edition] per monitorare il coinvolgimento tra account, gruppi di acquisto e persone. I grafici ad anello riepilogano lo stato del coinvolgimento e i grafici a linee mostrano le modifiche nel tempo.

Per accedere al _Dashboard di coinvolgimento_, selezionare l&#39;elemento **[!UICONTROL Dashboard]** nell&#39;area di navigazione a sinistra. Selezionare quindi la scheda **[!UICONTROL Coinvolgimento]** nella parte superiore della pagina.

<!-- To generate a shareable PDF of your current view, click **[!UICONTROL Export]** at the top-right corner of the page. To engage with the data, use the action menu in the top-right corner. -->

![Dashboard di coinvolgimento](./assets/engagement-dashboard.png){width="800" zoomable="yes"}

## Regole di popolamento del dashboard {#dashboard-population}

Il dashboard conta account distinti, gruppi di acquisto e persone con attività che corrispondono all’intervallo di date e ai filtri di attributi selezionati. I conteggi escludono i record eliminati e richiedono le relative relazioni attive.

I record corrispondenti sono classificati come segue:

* **[!UICONTROL Coinvolto]**: record con almeno un&#39;attività di coinvolgimento in entrata qualificata durante il periodo di reporting selezionato.
* **[!UICONTROL Non coinvolto]**: record con attività corrispondente, ma nessuna attività di coinvolgimento in ingresso qualificata durante tale periodo.

Il conteggio [!UICONTROL Non coinvolto] non include tutti i record inattivi nel database. Un record deve avere un’attività corrispondente all’intervallo di date selezionato e i filtri devono essere visualizzati in una delle due categorie.

Queste classificazioni sono separate dai [punteggi di coinvolgimento](../buying-groups/engagement-scores.md), che utilizzano attività e ruoli ponderati per calcolare i punteggi numerici. Il dashboard utilizza attività idonee durante il periodo di reporting, non una soglia di punteggio numerica.

A differenza del [dashboard di coinvolgimento Web](./web-engagement-dashboard.md), che conta le visualizzazioni di pagina, questo dashboard conta record distinti con attività corrispondente. I due dashboard misurano diversi aspetti del coinvolgimento, pertanto i relativi totali non sono direttamente confrontabili.

## Coinvolgimento per account/gruppo di acquisto/persone {#engagement-accounts-buying-groups-people}

I grafici a cerchi dividono gli account, i gruppi di acquisto o le persone corrispondenti in [!UICONTROL categorie Coinvolte] e [!UICONTROL Non coinvolte]. Nella figura centrale viene visualizzato il conteggio totale dei record corrispondenti per il grafico.

![Coinvolgimento per account e persone](assets/engagement-accounts.png){width="500"}

## Account / gruppi di acquisto / persone impegnate nel tempo {#engagement-over-time}

Questi grafici a linee mostrano i conteggi degli account, dei gruppi di acquisto o delle persone corrispondenti nel tempo. Righe separate mostrano [!UICONTROL Record coinvolti] e [!UICONTROL Record non coinvolti]. Passa il cursore del mouse su una riga per visualizzare il conteggio per una determinata data.

![Coinvolgimento da parte di account e persone nel tempo](assets/engagement-accounts-over-time.png){width="500"}

## Filtrare i dati {#filter-data}

Puoi filtrare i dati visualizzati per intervallo di date e attributi.

### Filtro intervallo di date {#date-range-filter}

Utilizza il filtro _[!UICONTROL Intervallo date]_ in alto a destra per filtrare i dati in base all&#39;intervallo di date.

![Filtra i dati visualizzati per intervallo di date](./assets/engagement-date-filter.png){width="380"}

Per l&#39;intervallo **[!UICONTROL Personalizzato]**, fare clic sull&#39;icona _Calendario_ ( ![Icona Calendario](../assets/do-not-localize/icon-calendar.svg) ) per specificare una data di inizio e una data di fine. Per impostazione predefinita, la data di fine corrisponde al giorno corrente.

![Filtra i dati visualizzati per attributi](./assets/engagement-date-filter-custom.png){width="380"}

### Filtro attributi {#attribute-filter}

Fai clic sull&#39;icona _Filtro_ ( ![Icona Filtro](../assets/do-not-localize/icon-filter.svg) ) in alto a sinistra per filtrare i dati visualizzati utilizzando uno dei seguenti attributi:

* Soluzione di interesse
* Tipo di coinvolgimento
* Area geografica
* Settore
* Ruolo membro del gruppo acquisti

![Filtra i dati visualizzati per attributi](./assets/engagement-dashboard-filters.png){width="500"}

Select tutti i valori per ogni attributo che si desidera utilizzare per filtrare i dati e fare clic su **[!UICONTROL Applica]**.

## Coinvolgi i dati {#engage-with-data}

Per interagire con i dati, utilizza il menu _Altro_ ( **...** ) in alto a destra di ciascun grafico.

![Dati dashboard coinvolgimento - menu azioni](assets/engagement-action-menu.png){width="300"}

### Drill-through {#drill-through}

Per un grafico a cerchi, scegliere **[!UICONTROL Esegui drill-through]** per un&#39;analisi approfondita dei dati di coinvolgimento dei singoli gruppi.

Vengono riportati i filtri globali (intervallo di date e attributi) applicati al dashboard. Fai clic sull&#39;icona _Filtro_ ( ![Icona filtro](../assets/do-not-localize/icon-filter.svg) ) in alto a sinistra per [modificare i filtri attributo](#filter-data) per la visualizzazione drill-through. Utilizza il selettore dell&#39;intervallo di date in alto a destra per [modificare l&#39;intervallo di date](#date-range-filter) per la visualizzazione drill-through.

![Eseguire il drill-through per accedere ai dati del grafico](./assets/engagement-buying-groups-drill-through.png){width="700" zoomable="yes"}

| Coinvolgimento per account | Coinvolgimento per gruppi acquisti | Coinvolgimento per persone |
| ---------------------- | --------------------------- | -------------------- |
| <li>Nome account <li>Stato <li>Persone impegnate (numero)<li>Attività di coinvolgimento (numero) <li>Ultimo coinvolgimento (data) | <li>Gruppo acquisti <li>Account <li>Soluzione di interesse <li>Stato <li>Attività di coinvolgimento (numero) | <li>Nome <li>Stato <li>E-mail (indirizzo) <li>Attività di coinvolgimento (numero) <li>Ultimo impegno (data) |

Puoi fare clic sull&#39;icona del menu _Altro_ ( **...** ) in alto a destra e scegliere **[!UICONTROL Visualizza altro]** per [visualizzare dati e approfondimenti estesi](#view-more).

### Visualizza altro {#view-more}

Scegli **[!UICONTROL Visualizza altri]** per dati e approfondimenti estesi.

![Coinvolgimento per account e persone](./assets/engagement-buying-groups-time-view-more.png){width="700" zoomable="yes"}

A seconda del grafico, sono disponibili dati estesi per i seguenti elementi:

| Coinvolgimento per account/gruppi di acquisto/persone | Account/gruppi di acquisto/persone coinvolte nel tempo |
| ----------------------------------------------- | -------------------------------------------------- |
| <li>Coinvolti <li>Non coinvolto | <li>Data <li>Account / Gruppi di acquisto / Persone (numero) <li>Coinvolto/Non coinvolto |

Per copiare i dati estesi, fai clic su **[!UICONTROL Scarica CSV]** in alto a destra.
