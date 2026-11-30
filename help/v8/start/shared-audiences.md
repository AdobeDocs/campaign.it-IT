---
title: Condividere tipi di pubblico con le soluzioni Adobe Experience Cloud
description: Scopri come condividere i tipi di pubblico con le soluzioni Adobe Experience Cloud
feature: Audiences
role: User
level: Beginner
hide: true
exl-id: c4d30771-db5e-40be-8af6-50f0fab9f9af
TQID: 'https://experienceleague.adobe.com/Q7eY7lPXlHWEcaj-Hx4Bbqj-hwzMvrlxGGYeN5AxzRE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 7061094293c7c6c0d43219463dd81edf76a9e3fb
workflow-type: tm+mt
source-wordcount: '346'
ht-degree: 40%
---
# Condividi i tipi di pubblico con [!DNL Adobe CX Enterprise] soluzioni{#shared-audiences}


>[!CAUTION]
>
>Per condividere i tipi di pubblico con le soluzioni Adobe CX Enterprise, devi implementare Adobe Identity Management System (IMS). [Ulteriori informazioni sulla connessione a un Adobe ID](connect.md).

Con Adobe Campaign puoi condividere audience e segmenti con i servizi Adobe CX Enterprise. Sono disponibili due opzioni:

* **Opzione 1: origini e destinazioni di Adobe Experience Platform.** Invia i dati dei segmenti di Adobe Experience Platform ad Adobe Campaign. Per implementare questa integrazione, devi collegare il tuo Real-Time Customer Data Platform (RTCDP) a Campaign. [Per ulteriori informazioni, consulta questa sezione](https://experienceleague.adobe.com/docs/experience-platform/destinations/catalog/email-marketing/adobe-campaign.html?lang=it){target="_blank"}
* **Opzione 2: servizio core People di Adobe o Adobe Audience Manager.** Integra **Adobe Campaign** con **il servizio core People** o Adobe Audience Manager. Potrai quindi:

  * Importa tipi di pubblico/segmenti condivisi da diverse soluzioni [!DNL CX Enterprise] in Adobe Campaign. I tipi di pubblico possono essere importati tramite elenchi in Adobe Campaign.
  * Esporta elenchi sotto forma di [!DNL CX Enterprise] tipi di pubblico condivisi. Questi tipi di pubblico possono essere utilizzati nelle diverse soluzioni [!DNL CX Enterprise] utilizzate. I tipi di pubblico possono essere esportati dopo il targeting in un flusso di lavoro, utilizzando un’attività **[!UICONTROL Update shared audience]**.

Questa integrazione supporta due tipi di ID Adobe Experience Cloud:

* **ID visitatore**: questo tipo di identificatore riconcilia i visitatori di Adobe Experience Cloud con i destinatari di Adobe Campaign.
* **ID dichiarato**: questo tipo di identificatore riconcilia tutti i tipi di dati con gli elementi del database Adobe Campaign. In Adobe Campaign è rappresentato come chiave di riconciliazione predefinita.

  >[!NOTE]
  >
  > L’origine dati ID dichiarato ora piò essere utilizzata anche con l’integrazione del servizio core People.
  >
  >Se utilizzi l’integrazione con il servizio core People e desideri aggiungere l’integrazione con Audience Manager, ti servirà l’aiuto di un consulente Adobe Audience Manager per evitare di perdere tutte le sincronizzazioni ID raccolte durante la transizione all’utilizzo dell’origine dati ID dichiarato in un contesto Adobe Audience Manager.

A questo proposito, consulta la sezione:

[Documentazione di Adobe Audience Manager](https://experienceleague.adobe.com/docs/experience-cloud-kcs/kbarticles/KA-16471.html?lang=it){target="_blank"}

[Guida ai componenti dell’interfaccia centrale di Adobe Experience Cloud](https://experienceleague.adobe.com/docs/core-services/interface/services/audiences/audience-library.html?lang=it){target="_blank"}

