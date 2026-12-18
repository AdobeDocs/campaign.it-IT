---
product: campaign
title: Creare i filtri
description: Scopri come creare filtri per una tabella personalizzata
feature: Profiles, Custom Resources
version: Campaign v8, Campaign Classic v7
role: Developer
exl-id: 6fad3dac-9af0-4796-adcf-d1de4b255aca
TQID: 'https://experienceleague.adobe.com/o8D1KiuODDNW87aki7q7ZaRU0vNITegmsMRCJ08YUzo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: a2002dba-5e37-4dff-8e04-1cc3ec73558c
    internal-label: Custom resources
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '130'
ht-degree: 3%
---
# Creare i filtri{#creating-filters}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come creare un filtro predefinito per la nuova tabella dei destinatari in modo che sia disponibile nella finestra di selezione di destinazione con le stesse funzionalità dei segmenti per i destinatari.

>[!ENDSHADEBOX]

Proprio come la tabella dei destinatari integrata fornita con Adobe Campaign, la nuova tabella dei destinatari potrebbe ricevere un batch di filtri predefiniti.

Questi filtri saranno disponibili nella finestra di selezione del target con le stesse funzionalità dei segmenti per i destinatari (utilizzando moduli di input dei parametri, cartelle, ecc.).

1. Passare al nodo **[!UICONTROL Administration > Configuration > Predefined filters]**.
1. Crea un nuovo filtro.
1. Immettere **[!UICONTROL Label]** del filtro, quindi selezionare lo schema corrispondente alla tabella dei destinatari esterni nel campo **[!UICONTROL Document type]**.
1. Crea **[!UICONTROL filtering conditions]** in base ai campi dello schema.
1. Salva il filtro.
