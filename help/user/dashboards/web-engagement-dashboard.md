---
title: Dashboard di Web Engagement
description: Analizza il comportamento dei visitatori web con analisi di visualizzazione delle pagine, approfondimenti regionali e segmentazione del settore per orientare la tua strategia dei contenuti.
feature: Dashboards, Landing Pages
level: Beginner
role: User
exl-id: 9d067d68-fd35-4b1e-9f23-7fbb6c33ad75
autotag-review: 2026-03-30T22:41:52.137Z
TQID: 'https://experienceleague.adobe.com/Uq-9dwXH-k9Y0jmVDXoSfI29i-8gw384J8dXTG07EZk'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: f979fe0e-02fe-4599-b492-7b3df1d4e7dc
    internal-label: Intelligent Insights
  - id: 7da10825-0f0b-5df3-8450-465ae8d76951
    internal-label: Dashboards
  - id: e666e996-b2cf-4c45-8fc2-1c625212abab
    internal-label: Content management
subfeature_v2:
  - id: a96755d6-1f54-4f3f-a971-d31f83705ab7
    internal-label: Landing pages
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 33d5362f38ad8230c124c787ec99f70ce63447c4
workflow-type: tm+mt
source-wordcount: '605'
ht-degree: 9%
---
# Dashboard di coinvolgimento web

Utilizza il dashboard di coinvolgimento Web in [!DNL Adobe Journey Optimizer B2B Edition] per comprendere in che modo i visitatori interagiscono con le tue pagine Web. Esamina le visualizzazioni di pagina, la condivisione di visualizzazioni da visitatori noti e sconosciuti e l’attività per area geografica dell’account e settore.

Per accedere al _dashboard di Web Engagement_, seleziona l&#39;elemento **[!UICONTROL Dashboard]** nell&#39;area di navigazione a sinistra. Quindi seleziona la scheda **[!UICONTROL Coinvolgimento Web]** nella parte superiore della pagina.

![Dashboard di coinvolgimento Web](./assets/web-engagement-dashboard.png){width="700" zoomable="yes"}

## Popolazione dashboard {#dashboard-population}

La dashboard conta le visualizzazioni di pagina, comprese le visualizzazioni ripetute dallo stesso visitatore. I totali delle visualizzazioni di pagina sono conteggi di attività, non di visitatori univoci. Le percentuali di visitatori noti e sconosciuti rappresentano la condivisione di visualizzazioni di pagina di ogni gruppo.

I grafici per area e settore dell&#39;account richiedono un&#39;associazione account attiva. Potrebbero non includere tutte le visualizzazioni mostrate in [Visualizzazioni pagine principali](#top-page-views).

A differenza del dashboard [Panoramica coinvolgimento](./engagement-dashboard.md), che conta account distinti, gruppi di acquisto e persone con attività corrispondente, questo dashboard misura il volume delle attività Web. I due dashboard misurano diversi aspetti del coinvolgimento, pertanto i relativi totali non sono direttamente confrontabili.

## Filtrare i dati {#filter-data}

Fai clic sull&#39;icona _Filtro_ ( ![Icona Filtro](../assets/do-not-localize/icon-filter.svg) ) in alto a sinistra per filtrare i dati visualizzati utilizzando uno dei seguenti attributi:

* **[!UICONTROL Area account]** - Filtra i dati in base a una o più aree geografiche selezionate associate agli account.
* **[!UICONTROL Settore account]** - Filtra i dati in base a una o più classificazioni di settore selezionate associate agli account.
* **[!UICONTROL Intervallo date]** - Filtra i dati in base all&#39;intervallo date selezionato. L&#39;intervallo predefinito è la data corrente.

![Filtra i dati visualizzati per attributi](./assets/web-engagement-dashboard-filters-dialog.png){width="500"}

Select tutti i valori per ogni attributo che si desidera utilizzare per filtrare i dati e fare clic su **[!UICONTROL Applica]**.

## [!UICONTROL Visualizzazioni pagina principali] {#top-page-views}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_top_page_views"
>title="Visualizzazioni pagina principali"
>abstract="Pagine visualizzate più di frequente sul sito web, che consentono di individuare i contenuti che generano più traffico."

Questa tabella mostra le prime 10 pagine web più visualizzate, per aiutarti a identificare quale contenuto è più popolare tra i visitatori. I dati includono:

| Colonna | Descrizione |
| ------ | ----------- |
| Nome pagina | Nome o titolo della pagina web. |
| Visualizzazioni totali | Il numero totale di volte in cui la pagina è stata visualizzata, incluse le visualizzazioni ripetute dallo stesso visitatore. |
| Visitatori noti (%) | La percentuale di visualizzazioni di pagina attribuite a visitatori noti (identificati). |
| Visitatori sconosciuti (%) | La percentuale di visualizzazioni di pagina attribuite a visitatori sconosciuti (anonimi). |

![Tabella visualizzazioni pagine principali](./assets/web-engagement-dashboard-top-page-views.png){width="650" zoomable="yes"}

## [!UICONTROL Visualizzazioni pagina per area geografica dell’account] {#page-views-by-region}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_page_views_by_region"
>title="Visualizzazioni pagina per area geografica dell’account"
>abstract="I conteggi delle visualizzazioni di pagina per area geografica degli account associati attivamente."

Questa visualizzazione mostra i conteggi delle visualizzazioni di pagina per area conto per le visualizzazioni con un’associazione di account attiva. Utilizzala per confrontare le attività web tra aree geografiche. Passa il puntatore del mouse su una barra del grafico per visualizzare i dettagli seguenti:

* Nome dell’area del conto
* Numero di visualizzazioni di pagina

![Visualizzazioni pagina per area geografica dell’account](./assets/web-engagement-dashboard-page-views-by-account-region.png){width="500" zoomable="yes"}

## [!UICONTROL Visualizzazioni pagina per settore account] {#page-views-by-industry}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_page_views_by_industry"
>title="Visualizzazioni pagina per settore account"
>abstract="I conteggi delle visualizzazioni di pagina in base alla classificazione di settore degli account associati attivamente."

Questa visualizzazione mostra i conteggi delle visualizzazioni di pagina per settore di account per le visualizzazioni con un’associazione di account attiva. Utilizzala per confrontare le attività web tra i vari settori. Passa il puntatore del mouse su una barra del grafico per visualizzare i dettagli seguenti:

* Nome del settore dell’account
* Numero di visualizzazioni di pagina

![Visualizzazioni pagina per settore account](./assets/web-engagement-dashboard-page-views-by-account-industry.png){width="500" zoomable="yes"}

## Coinvolgi i dati {#engage-with-data}

Per interagire con i dati, utilizzare _Altro_ (**...**) menu in alto a destra di ogni grafico e scegli **[!UICONTROL Visualizza altro]** per visualizzare dati e approfondimenti estesi.

Il pop-up visualizzato include un grafico e una tabella che mostrano la suddivisione dei dati.

Per scaricare i dati, fai clic su **[!UICONTROL Scarica CSV]** in alto a destra nella tabella dei dati.

![Tabella visualizzazioni pagine principali Visualizza altro popup - Fai clic su Scarica CSV](./assets/web-engagement-dashboard-top-page-views-view-more.png){width="700" zoomable="yes"}
