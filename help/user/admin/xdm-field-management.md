---
title: Gestione campi XDM
description: Utilizza la gestione dei campi XDM per controllare i dati disponibili per Journey Optimizer B2B edition.
feature: Data Management, Integrations
role: User
exl-id: 4f0f2c79-3831-47ab-b5ed-d5534be000d5
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: c8f3fb27-3167-48ac-a66a-fa4bc3f58dda
    internal-label: Integrations
  - id: f2da1b69-6919-4386-a5d2-9c7b5c9033db
    internal-label: Data management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b23e006f-0a29-4f1d-8fd0-77aa56f3d12b
    internal-label: Data modeling
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
autotag-review: 2026-03-27T22:30:01.860Z
TQID: https://experienceleague.adobe.com/csxH8-xWFB4SJT7s5Omra8tNnz4VsiJuNr3Ujzt-YC4
source-git-commit: d2a9548d3dd6c9b5e7b372399585d9586afe2091
workflow-type: tm+mt
source-wordcount: '1327'
ht-degree: 61%
---
# Gestione dei campi XDM

I campi Experience Data Model (XDM) sono elementi dello schema che forniscono dati all&#39;applicazione [!DNL Journey Optimizer B2B Edition]. Utilizza i campi XDM come filtri e vincoli nei nodi di percorso, nei gruppi di acquisto e per le funzioni di contenuto, come la personalizzazione delle e-mail e il contenuto condizionale.

Gli schemi definiscono i campi in base ai profili XDM standard. Le configurazioni XDM standard includono Profilo individuale, Account aziendale ed Evento esperienza. Gli schemi relazionali definiscono inoltre campi che consentono di modellare i dati strutturati in modo simile ai database relazionali tradizionali.

Gli schemi di Adobe Experience Platform (AEP) in genere contengono molti campi in gerarchie complesse. L’attraversamento degli alberi dello schema XDM richiede tempo. La gestione dei campi XDM semplifica la selezione dei campi visualizzando solo i campi rilevanti per i percorsi, i gruppi di acquisto e la personalizzazione.  Gli amministratori abilitano questi campi per l’utilizzo in Journey Optimizer B2B edition, inclusi quelli di sola lettura o modificabili.

Gli amministratori che conoscono XDM e collaborano con data engineer o con le parti interessate alla modellazione dati di Customer Data Platform (CDP) B2B utilizzano i seguenti passaggi per configurare i campi XDM per [!DNL Journey Optimizer B2B Edition].

## Accedere alle configurazioni XDM

1. Nel menu di navigazione a sinistra, scegli **[!UICONTROL Amministrazione]** > **[!UICONTROL Configurazione]**.

1. Fai clic su **[!UICONTROL Configurazioni XDM]** nel pannello intermedio.

   * Utilizza le schede **[!UICONTROL Standard]** e **[!UICONTROL Relazionale]** per aggiungere nuovi campi e renderli disponibili in Journey Optimizer B2B edition.

   * Utilizza la scheda **[!UICONTROL Eventi]** per [selezionare eventi esperienza AEP specifici e i campi associati](./configure-aep-events.md) da utilizzare per i nodi evento di percorso.

## Tipi di campi supportati e limiti {#field-types-limits}

[!DNL Journey Optimizer B2B Edition] associa ogni campo XDM selezionato a un tipo di campo compatibile. Il tipo di destinazione può avere un limite più stretto rispetto allo schema XDM. Ad esempio, un campo stringa XDM non ha un limite di lunghezza predefinito, ma [!DNL Journey Optimizer B2B Edition] limita i valori stringa a 255 o 2.000 caratteri.

Nella tabella seguente sono elencati i tipi XDM supportati e i limiti che si applicano ai relativi valori:

| Tipo XDM | Tipo di Journey Optimizer B2B Edition | Limite |
| --- | --- | --- |
| Stringa | Stringa | 255 caratteri per [campi XDM predefiniti](./field-mapping.md). 2.000 caratteri per altri campi gestiti. |
| Numero (doppio) | Mobile | I valori decimali potrebbero essere arrotondati. |
| Intero, lungo, breve, byte | Intero | da -2.147.483.648 a 2.147.483.647 |
| Booleano | Booleano | `true` o `false` |
| Data | Data | Da 1000 a 9999 anni |
| Data e ora | Data e ora | Da 1000 a 9999 anni |

I tipi di oggetto, mappa e array non sono supportati. I campi enum utilizzano il limite del relativo tipo sottostante. Ad esempio, un campo enum stringa utilizza il limite stringa.

Per gli attributi di stringa personalizzati di una persona, vengono tagliati valori superiori a 2.000 caratteri. La sincronizzazione di account e opportunità rifiuta i valori oltre il limite con errore 610.

## Selezioni campi

>[!IMPORTANT]
>
>È possibile aggiornare la selezione dei campi in qualsiasi momento selezionando nuovi campi o deselezionando i campi non più necessari. Quando pubblichi un percorso utilizzando questo schema, blocchi la struttura dello schema. L’eliminazione o la ridenominazione dello schema, l’aggiunta di nuovi campi o la modifica dei tipi di campo non sono supportate e potrebbero verificarsi errori di percorso.

Per effettuare le selezioni dei campi, attenersi alla seguente linea guida:

* Solo i campi di Select con [tipi di campo supportati](#field-types-limits) e accertati che i relativi valori rimangano entro i limiti per ogni tipo.
* Puoi aggiungere nuovi campi solo dopo che uno schema è utilizzato in un percorso.
* L’eliminazione, la ridenominazione o la modifica dei tipi di campo possono causare problemi di funzionalità del percorso. Presta attenzione durante la manipolazione degli schemi.
* Non rinominare o eliminare schemi o modificare le chiavi negli schemi relazionali.

### Schemi standard

Nella scheda _[!UICONTROL Standard]_ è possibile modificare _Campi gestiti_ e _Campi aggiornabili_ per le classi standard:

* I campi gestiti vengono visualizzati in percorsi, gruppi di acquisto e funzioni di personalizzazione.
* I campi aggiornabili fungono da vincoli per i nodi di percorso _Aggiorna profilo account_ e _Aggiorna profilo persona_.

![Scheda Classi standard con la configurazione XDM](./assets/xdm-standard.png){width="600" zoomable="yes"}

L’elenco include due classi:

* **[!UICONTROL Profilo individuale XDM]**
* **[!UICONTROL Account aziendale XDM]**

Le informazioni sulla classe visualizzate includono:

* Numero di campi gestiti
* Numero di campi aggiornabili
* Ora ultimo aggiornamento

Per selezionare i campi dallo schema di unione, fai clic sul nome della classe per aprire la finestra di dialogo di selezione dei campi gestiti. In alternativa, fare clic sul _menu Altro_ (**...**) e scegliere tra i campi gestiti e aggiornabili.

![Fare clic sull&#39;icona Altro per scegliere tra campi gestiti e campi aggiornabili](./assets/xdm-classes-standard-more-menu.png){width="550" zoomable="yes"}

>[!NOTE]
>
>Un campo deve essere _Gestito_ prima di poter essere _Aggiornabile_. I _campi aggiornabili_ selezionati devono esistere nello schema fornito dall&#39;utente. Lo schema potrebbe non includere campi obbligatori, ad eccezione dei campi definiti dal sistema.

#### Campi gestiti

Quando si sceglie **[!UICONTROL Campi gestiti]**, nella finestra di dialogo _Seleziona campi_ sono elencati tutti i campi configurabili.

1. Select fino a 100 campi per ogni schema XDM.

   Utilizza il campo _[!UICONTROL Ricerca]_ per filtrare l&#39;elenco visualizzato in base al nome. Utilizza il cursore **[!UICONTROL Mostra solo campi selezionati]** per rivedere le selezioni correnti.

   ![Finestra di dialogo per la selezione dei campi gestiti per gli schemi XDM standard che visualizzano le opzioni dei campi configurabili](assets/xdm-standard-managed-fields.png){width="450" zoomable="yes"}

1. Fai clic su **[!UICONTROL Salva]** per confermare le tue selezioni.

#### Campi aggiornabili

Per scegliere quali campi modificare tramite **[!UICONTROL Aggiorna profilo account]** o **[!UICONTROL Aggiorna profilo persona]** azioni di percorso, impostare i campi aggiornabili.

Prima di configurare i campi aggiornabili, questi devono trovarsi in un set di dati personalizzato. Per una descrizione dettagliata del flusso di lavoro del set di dati personalizzato, consulta [Creare set di dati e acquisire dati](https://experienceleague.adobe.com/it/docs/journey-optimizer-learn/tutorials/data-management/create-datasets-and-ingest-data#){target="_blank"} e utilizzare l&#39;opzione **[!UICONTROL Creare set di dati dallo schema]**. Questo set di dati viene utilizzato per isolare i campi aggiornabili. Tutti i campi aggiornabili devono essere in questo set di dati.

>[!IMPORTANT]
>
>Guardrail per campi aggiornabili:
>
>* Schemi - Lo schema deve utilizzare l&#39;identità primaria della persona B2B (`b2b.personKey.sourceKey`). Nella classe XDM Individual Profile, tutti i campi obbligatori nello schema devono essere definiti dal sistema, ad esempio `identityMap` o `personID`.
>* Set di dati: non utilizzare un set di dati già in uso per un altro scopo. Come best practice, crea set di dati dedicati per l’archiviazione di campi aggiornabili. Utilizza un set di dati separato per ogni schema XDM.

Crea un set di dati per Profilo individuale e un altro per Account aziendale. Seleziona ogni nuovo set di dati durante il processo di configurazione:

1. Per **[!UICONTROL Set di dati]**, selezionare la nuova origine dati creata.

1. Scegli i campi dal set di dati selezionato.

   ![Finestra di dialogo per selezionare campi aggiornabili dai set di dati nella configurazione dello schema XDM](./assets/xdm-select-updateable.png){width="450" zoomable="yes"}

1. Fai clic su **[!UICONTROL Salva]** per applicare le modifiche.

### Schemi relazionali

Gli schemi relazionali consentono di creare classi di dati personalizzate. Con l’accesso a più set di dati, puoi creare classi personalizzate in base alle tue esigenze di dati. Utilizza [schemi relazionali](https://experienceleague.adobe.com/it/docs/experience-platform/xdm/schema/relational#) per le entità aziendali, ad esempio acquisti, licenze e registrazioni di eventi, nelle decisioni di percorso e nella personalizzazione delle e-mail. Puoi selezionare fino a 20 schemi e fino a 50 campi per schema.

Sono disponibili diverse funzioni che supportano l’utilizzo degli schemi e dei campi relazionali configurati:

* [Personalizzazione dei contenuti](../content/personalization.md#custom-datasets)
* [Decisioning del percorso (percorsi suddivisi)](../journeys/split-merge-paths-nodes.md#custom-data-filtering)
* [Acquisto di ruoli gruppo](../buying-groups/buying-groups-role-templates.md#add-the-template-roles) (solo persona B2B)

>[!NOTE]
>
>Questa funzione supporta attualmente casi di utilizzo di oggetti personalizzati relativi all’account e alle persone, con l’intenzione di supportare in futuro casi di utilizzo di oggetti più standard.

Puoi creare schemi relazionali utilizzando l&#39;editor schema (vai a **[!UICONTROL Gestione dati]** > **[!UICONTROL Schemi]** nel menu di navigazione a sinistra).

>[!BEGINSHADEBOX]

**Requisiti dello schema**

Quando [si crea uno schema da utilizzare con [!DNL Journey Optimizer B2B Edition]](https://experienceleague.adobe.com/it/docs/platform-learn/tutorials/schemas/create-schemas-for-b2b-data), sono necessari i seguenti valori di configurazione:

* Comportamento: record
* Segmentazione: abilitata
* Tipo di relazione: molti-a-uno
* Schema di riferimento: account B2B o persona B2B
* Campi obbligatori: chiave primaria, chiave esterna e descrittore di versione
* Set di dati associato: definito e mappato allo schema

>[!ENDSHADEBOX]

Per selezionare i campi dello schema relazionale da utilizzare in [!DNL Journey Optimizer B2B Edition]:

1. Seleziona la scheda **[!UICONTROL Relazionale]** per visualizzare gli schemi.

   ![Scheda Schemi relazionali nell&#39;Editor schema che mostra i campi dell&#39;entità business per Adobe Journey Optimizer B2B edition](assets/xdm-relational.png){width="600" zoomable="yes"}

1. Fai clic su **[!UICONTROL Seleziona schema XDM relazionale]**.

   >[!NOTE]
   >
   >In questa versione beta sono supportati solo gli oggetti personalizzati _Account e Persone_.

1. Seleziona uno schema relazionale e fai clic su **[!UICONTROL Avanti]**.

   ![Selezionare uno schema relazionale nella finestra di dialogo](./assets/xdm-classes-relational-select-schema-dialog.png){width="500" zoomable="yes"}

1. Inserisci uno spazio dei nomi o utilizza lo spazio dei nomi predefinito. Fai clic su **[!UICONTROL Avanti]**.

   È possibile impostare lo spazio dei nomi una sola volta e non è possibile annullare questa azione.

   ![Spazio dei nomi predefinito nella finestra di dialogo Crea spazio dei nomi](./assets/xdm-classes-relational-create-namespace.png){width="400" zoomable="yes"}

1. Esamina i campi dello schema relazionale.

   Fai clic sull&#39;icona _Info_ ![Info](../assets/do-not-localize/icon-info-light.svg) per visualizzare i metadati del campo.

1. Seleziona i campi da abilitare per percorsi e personalizzazione.

   La piattaforma seleziona automaticamente i seguenti campi obbligatori:

   * Chiave esterna
   * Chiave primaria
   * Descrittore versione

   Utilizza il campo _[!UICONTROL Ricerca]_ per filtrare l&#39;elenco visualizzato in base al nome. Utilizza il cursore **[!UICONTROL Mostra solo campi selezionati]** per rivedere le selezioni correnti.

   ![Selezionare i campi per lo schema relazionale nella finestra di dialogo](./assets/xdm-classes-relational-select-schema-fields.png){width="500" zoomable="yes"}

1. Fai clic su **[!UICONTROL Salva]**.
