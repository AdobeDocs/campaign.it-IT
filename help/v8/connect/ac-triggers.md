---
title: Utilizzare i trigger di Campaign e Adobe Experience Cloud
description: Scopri come utilizzare Campaign e i trigger di Adobe Experience Cloud
feature: Triggers
role: Admin, User
level: Beginner, Intermediate
exl-id: a2ab85c3-ef5f-49fd-a6c4-2fd397c8d21b
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ngfwa9MAOa50OLoM-fqHX890vu4ef2D9P9P8LqsQAL8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: c3bf7e1e-1db5-4c72-9293-e2f0b1ab73d0
    internal-label: Triggers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '426'
ht-degree: 6%
---
# Utilizzare Campaign e Experience Cloud Triggers

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come rivedere l&#39;architettura dei trigger e i prerequisiti, quindi creare un progetto OAuth, aggiungerne le credenziali in Adobe Campaign e configurare la pipeline in modo da poter eseguire azioni di marketing subito dopo un&#39;azione dell&#39;utente.

>[!ENDSHADEBOX]

>[!NOTE]
>
>In qualità di utente di Managed Cloud Services, [contatta Adobe](../start/campaign-faq-comprehensive.md#support) per implementare i trigger di Experience Cloud con Campaign. Questa funzionalità non è disponibile come funzione predefinita del prodotto.

Puoi utilizzare Experience Cloud Triggers per collegare i dati tra Adobe Campaign e Adobe Analytics utilizzando la pipeline. La pipeline recupera le azioni o i trigger degli utenti dal sito web. L’abbandono del carrello è un esempio di trigger. Gli attivatori vengono elaborati in Adobe Campaign per inviare e-mail quasi in tempo reale.

I trigger eseguono azioni di marketing entro un breve intervallo di tempo dopo l’azione di un utente. Il tempo di risposta tipico è inferiore a un&#39;ora. Triggers consente integrazioni più agili, poiché la configurazione è minima e non è coinvolta una terza parte. Supportano inoltre elevati volumi di traffico senza influire sulle prestazioni delle attività di marketing: ad esempio, l’integrazione può elaborare un milione di trigger all’ora.

Scopri come [creare un trigger di Experience Cloud](https://experienceleague.adobe.com/docs/experience-cloud/triggers/create.html?lang=it){target="_blank"} e identificare, definire e monitorare i comportamenti critici dei consumatori.

## Architettura dei trigger {#triggers-architecture}

Il processo pipeline è sempre in esecuzione sul server di marketing Adobe Campaign. Si connette alla pipeline, recupera gli eventi ed li elabora immediatamente.

![](assets/triggers_2.png)

Il processo pipeline accede a Adobe CX Enterprise utilizzando un servizio di autenticazione e invia una chiave privata. Il servizio di autenticazione restituisce un token. Il token viene utilizzato per l’autenticazione durante il recupero degli eventi.

## Prerequisiti {#adobe-io-prerequisites}

Prima di avviare questa implementazione, verifica di disporre di:

* Un **identificatore organizzazione** valido: l&#39;ID organizzazione è l&#39;identificatore univoco all&#39;interno di Adobe CX Enterprise, utilizzato ad esempio per il servizio ID visitatore e il Single Sign-On (SSO) IMS. [Ulteriori informazioni](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=it){target="_blank"}
* **Accesso per sviluppatori** all&#39;organizzazione. L&#39;amministratore di sistema dell&#39;organizzazione deve seguire la procedura **Aggiungi sviluppatori a un singolo profilo di prodotto** dettagliata [in questa pagina](https://helpx.adobe.com/it/enterprise/using/manage-developers.html){target="_blank"} per fornire agli sviluppatori l&#39;accesso al profilo di prodotto `Analytics - {tenantID}` del prodotto Adobe Analytics associato a Triggers.

## Passaggi di implementazione {#implement}

Per implementare Campaign ed Experience Cloud Triggers, crea un progetto OAuth, aggiungi le relative credenziali in Adobe Campaign e configura la pipeline. I passaggi di configurazione sono descritti in [Configura pipeline](../integrations/configuring-pipeline.md).
