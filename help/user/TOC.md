---
user-guide-title: Documentazione di Journey Optimizer B2B Edition
user-guide-description: Scopri Adobe Journey Optimizer B2B Edition e come utilizzarlo per orchestrare account e percorsi di gruppo acquisti utilizzando le funzioni di IA generativa incorporata e l’automazione leader del settore.
source-git-commit: d6d06ea60fad744b200e8c6ab19c16efe8a23d24
workflow-type: tm+mt
source-wordcount: '480'
ht-degree: 77%
---

# Guida utente di Journey Optimizer B2B Edition {#user}

+ [Documentazione di Adobe Journey Optimizer B2B Edition](guide-overview.md)
+ [Note sulla versione](./release-notes/release-notes.md)
+ Introduzione {#get-started}
  + [Panoramica su Journey Optimizer B2B Edition](about-journey-optimizer-b2b-edition.md)
  + Configurazione dell’ambiente {#admin-setup}
    + [Elenco di controllo per l’installazione](./setup-ultimate.md)
    + [Spazi dei nomi e schemi](./data/namespaces-schemas.md)
    + [Selezione campo XDM](./admin/xdm-field-management.md)
    + [Eventi e campi dell’esperienza](./admin/configure-aep-events.md)
    + [Domini di branding](./start/branding-domains.md)
    + [Tracciamento e consegna e-mail](./start/email-protocols.md)
    + [Configurazione e-mail](./start/email-setup.md)
    + [Azioni del percorso Marketo Engage](./admin/marketo-actions-connect.md)
    + [Gestione degli utenti](./admin/user-management.md)
  + [Onboarding degli utenti](./start/get-started.md)
  + [Accesso e pagina Home](home-page.md)
+ Dati {#data}
  + [Disponibilità dei dati e tempistica di sincronizzazione](./data/data-availability-timing.md)
  + [Set di dati esportati](./data/aep-exported-datasets.md)
  + [Query set di dati](./data/aep-query-examples.md)
+ Funzionalità AI {#ai-capabilities}
  + [Panoramica](./ai-coworker/ai-overview.md)
  + [Abilita accesso](./ai-coworker/enable-ai-access.md)
  + [Guida alle domande](./ai-coworker/question-guidance.md)
  + [Punteggi intento](./ai-coworker/intent-scores.md)
  + CX Enterprise Coworker {#coworker-skills}
    + [Panoramica](./agents/coworker-overview.md)
    + [Competenze del pubblico per account e persone B2B](./agents/audience-skills-b2b.md)
    + [Competenze di percorso per il B2B](./agents/journey-skills.md)
+ Dashboard intelligenti {#dashboards}
  + [Dashboard approfondimenti](./dashboards/intelligent-dashboard.md)
  + [Dashboard di coinvolgimento](./dashboards/engagement-dashboard.md)
  + [Dashboard di coinvolgimento web](./dashboards/web-engagement-dashboard.md)
  + [Rapporto sulle prestazioni delle e-mail](./dashboards/email-performance-dashboard.md)
  + [Dashboard dei gruppi di acquisto](./dashboards/buying-groups-dashboard.md)
  + [dashboard percorsi](./dashboards/journeys-dashboard.md)
+ Gestione dei percorsi {#journeys}
  + [Percorsi di account e persone](./journeys/journeys-overview.md)
  + [Creare e pubblicare un percorso](./journeys/create-publish-journey.md)
  + {hide-from-toc}[Controllo del traffico di Percorso](./journeys/journey-traffic-control.md)
  + [Reinserimento percorso](./journeys/journey-re-entry.md)
  + {hide-from-toc}[nodi Percorso](./journeys/journey-nodes.md)
  + Nodi del percorso {#journey-nodes}
    + [Pubblico di account](./journeys/account-audience-nodes.md)
    + [Pubblico persona](./journeys/person-audience-nodes.md)
    + [Intraprendere un’azione](./journeys/action-nodes.md)
    + [Ascoltare un evento](./journeys/listen-for-event-nodes.md)
    + [Dividere e unire i percorsi](./journeys/split-merge-paths-nodes.md)
    + [Percorsi suddivisi per variante](./journeys/variant-split-paths-nodes.md)
    + [Prossimo percorso migliore](./journeys/next-best-path-node.md)
    + [Attendere](./journeys/wait-nodes.md)
    + [Nodi esterni](./journeys/external-nodes.md)
  + [Dettagli del percorso](./journeys/journey-details.md)
+ Contenuto del percorso {#journey-content}
  + Gestione marketing dei canali {#channel-marketing}
    + [Panoramica sul consenso](./content/channels-consent-preferences.md)
    + [Allineamento rinuncia e-mail](./content/opt-out-alignment.md)
  + [Canale SMS](./content/sms-authoring.md)
  + [Canale WhatsApp](./content/whatsapp-authoring.md)
  + Canale e-mail {#email-channel}
    + [Aggiungere un’e-mail](./content/add-email.md)
    + [Ottimizzazione dell’ora di invio](./content/email-send-time-optimization.md)
    + [Authoring di e-mail](./content/email-authoring.md)
    + [Generare contenuti e-mail](./content/generate-content-emails.md)
    + [Flussi di lavoro GenStudio](./content/genstudio-email-workflow.md)
    + [Modalità scura per la progettazione di e-mail](./content/email-dark-mode.md)
    + [Modelli gestiti](./content/email-authoring-governance.md)
    + [Deduplicazione e-mail](./content/email-deduplication.md)
    + [Tracciamento e-mail](./content/email-tracking-manage.md)
  + Canale web {#web-channel}
    + [Panoramica](./content/web-experiences.md)
    + [Progettazione esperienza web](./content/web-experience-design.md)
    + [Applicazioni a pagina singola](./content/web-single-page-applications.md)
  + [Token di personalizzazione personalizzati](./content/personalization-my-tokens.md)
+ Tipi di pubblico {#audiences}
  + [Tipi di pubblico di Experience Platform](./audiences/account-audience-overview.md)
  + [Destinazione di tipi di pubblico esterni](./audiences/target-external-audience.md)
  + [Tipi di pubblico associati all&#39;account LinkedIn](./data/linkedin-account-matched-audiences.md)
  + [Campi XDM predefiniti](./admin/field-mapping.md)
  + [Profili di test](./audiences/test-profiles.md)
+ Account {#accounts}
  + Gruppi acquisti {#buying-groups}
    + [Panoramica](./buying-groups/buying-groups-overview.md)
    + [Soluzioni di interesse](./buying-groups/solution-interests.md)
    + [Modelli di ruoli](./buying-groups/buying-groups-role-templates.md)
    + [Ruoli predefiniti e personalizzati](./buying-groups/default-custom-roles.md)
    + [Insight sui ruoli](./buying-groups/buying-group-role-insights.md)
    + Punteggio del gruppo acquisti {#scoring}
      + [Punteggi di coinvolgimento](./buying-groups/engagement-scores.md)
      + [Punteggio di completezza](./buying-groups/completeness-scores.md)
    + [Fasi del gruppo acquisti](./buying-groups/buying-group-stages.md)
    + [Creare gruppi acquisti](./buying-groups/buying-groups-create.md)
    + [Esportazione di account](./audiences/account-list-export.md)
    + [Informazioni in-CRM](./buying-groups/incrm-insights.md)
  + Elenchi account {#account-lists}
    + [Panoramica](./accounts/account-lists.md)
    + [Uso in percorsi](./accounts/account-lists-journeys.md)
  + Elenchi di persone {#people-lists}
    + [Panoramica](./audiences/people-lists.md)
    + [Elenchi di persone statiche](./audiences/people-lists-static.md)
    + [Elenchi di persone dinamiche](./audiences/people-lists-dynamic.md)
    + [Uso in percorsi](./audiences/people-lists-journeys.md)
  + Esperienza di vendita {#sales-experience}
    + [Dettagli dell’account](./accounts/account-details.md)
    + [Dettagli del gruppo acquisti](./buying-groups/buying-group-details.md)
    + [Dettagli delle persone](./accounts/person-details.md)
    + [Collegamento con CRM](./accounts/crm-linking.md)
+ Gestione dei contenuti {#content-management}
  + E-mail {#emails}
    + [Utilizzare il contenuto dell’e-mail](./content/emails-list.md)
    + Anteprima e convalida {#preview}
      + [Simulare contenuti](./content/email-simulate-content.md)
      + [Testare il rendering delle e-mail](./content/email-test-rendering.md)
      + [Rapporto spam](./content/email-spam-report.md)
    + [Collaborazione e-mail](./content/email-collaboration-tools.md)
  + Risorse {#assets}
    + [Panoramica](./content/assets-overview.md)
    + [Metadati C2PA](./content/c2pa-metadata.md)
    + Risorse interne {#internal-dam}
      + [Utilizzare risorse interne](./content/internal-image-assets.md)
      + [Modificare le immagini con Adobe Express](./content/image-edit-adobe-express.md)
    + [Risorse immagine in Experience Manager](./content/aem-assets.md)
  + Modelli {#templates}
    + [Governance dei contenuti](./content/template-content-governance.md)
    + Modelli e-mail {#email-templates}
      + [Panoramica](./content/email-templates.md)
      + [Authoring di modelli e-mail](./content/email-template-authoring.md)
      + [Modifica avanzata di HTML](./content/email-template-advanced-html.md)
      + [Convertire l’immagine in un modello](./content/email-template-image-convert.md)
    + Modelli pagina di destinazione (Beta) {#landing-page-templates}
      + [Panoramica](./content/landing-page-templates.md)
      + [Progettazione modello pagina di destinazione](./content/landing-page-template-design.md)
  + Frammenti {#visual-fragments}
    + [Panoramica](./content/fragments.md)
    + [Authoring dei frammenti](./content/fragment-authoring.md)
  + Moduli {#forms}
    + [Panoramica](./content/forms.md)
    + [Progettazione del modulo](./content/form-design.md)
  + Pagine di destinazione {#landing-pages}
    + [Panoramica](./content/landing-pages.md)
    + [Creare e pubblicare](./content/landing-pages-create-publish.md)
    + [Progettazione pagina di destinazione](./content/landing-page-design.md)
    + [Genera contenuto pagina di destinazione](./content/generate-content-landing-pages.md)
  + Strumenti di progettazione dei contenuti {#content-design}
    + [Moduli di contenuto](./content/content-modules.md)
    + [Componenti della struttura](./content/structure-components.md)
    + [Componenti per contenuti](./content/content-components.md)
    + [CSS personalizzato](./content/design-custom-css.md)
  + Brand (Beta) {#brands}
    + [Panoramica](./content/brands-overview.md)
    + [Gestire e creare](./content/brands-manage-create.md)
    + [Modelli di intelligenza artificiale generativi](./content/generative-ai-models.md)
  + [Temi del brand](./content/brand-themes.md)
  + [IA generativa per i contenuti](./content/generative-ai-content.md)
  + [Valutazione dei contenuti](./content/content-evaluation.md)
  + [Contenuto condizionale](./content/conditional-content.md)
  + [Accessibilità dei contenuti](./content/accessible-content.md)
  + Personalizzazione {#personalization}
    + [Panoramica](./content/personalization.md)
    + [Sintassi di personalizzazione](./content/personalization-syntax.md)
    + [Elenco funzioni Helper](./content/personalization-helper-functions.md)
    + [Generatore di script (Beta)](./content/script-builder.md)
+ Amministrazione {#admin}
  + [Governance](./admin/governance.md)
  + [Gestione della privacy](./admin/privacy-management.md)
  + [Mappatura utente tipo](./admin/persona-mapping.md)
  + Configurazioni {#configurations}
    + [Archivi AEM Assets](./admin/configure-aem-repositories.md)
    + [Dati di intento](./admin/intent-data.md)
    + [Ponderazione del punteggio di coinvolgimento](./admin/engagement-score-weighting.md)
    + [Azioni esterne](./admin/configure-external-actions.md)
    + {hide-from-toc}[Configurare gli stream di dati per la raccolta eventi](./data/aep-event-collection.md)
  + Canali {#channels}
    + [Configurazioni e-mail](./admin/configure-channels-emails.md)
    + [Configurazioni SMS](./admin/configure-channels-sms.md)
    + [Configurazioni WhatsApp](./admin/configure-channels-whatsapp.md)
    + [Configurazioni del canale web](./admin/configure-channels-web.md)
    + [Configurazioni delle pagine di destinazione](./admin/configure-channels-landing-pages.md)
    + [Configurazioni Forms](./admin/configure-channels-forms.md)
