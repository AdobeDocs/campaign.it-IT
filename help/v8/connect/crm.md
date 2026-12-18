---
title: Utilizzare Campaign e il CRM
description: Scopri come utilizzare Campaign e il CRM
feature: Salesforce Integration, Microsoft CRM Integration
role: Admin, User
level: Beginner
exl-id: c2d34ee9-4427-48e7-a8cf-0ae02a801d50
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/gYGdySWZC1j2VkvAkL9rVBes7iQvRkRjNjm-dvFsHBM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: f09afca2-2160-4624-bedb-639c4f4c236f
    internal-label: Salesforce integration
  - id: dd99420f-367d-4a14-bbc4-5140615992c2
    internal-label: Microsoft CRM integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
  - id: df401a2a-327d-468c-a5e4-b7b7ccd071a0
    internal-label: Data integration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '383'
ht-degree: 10%
---
# Collegare il CRM con Campaign {#gs-crm}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come collegare Adobe Campaign al tuo sistema di gestione delle relazioni con i clienti con i connettori e sincronizzare i dati con un&#39;attività del flusso di lavoro dedicata, in modo da poter attivare i dati del sistema di gestione delle relazioni con i clienti su qualsiasi canale.

>[!ENDSHADEBOX]

Adobe Campaign fornisce diversi connettori di gestione delle relazioni con i clienti per collegare la piattaforma Adobe Campaign ai sistemi di terze parti. Questi connettori di gestione delle relazioni con i clienti ti consentono di sincronizzare contatti, account, acquisti, ecc. Semplificano l’integrazione dell’applicazione con varie applicazioni di terze parti e aziendali.

Questi connettori consentono un’integrazione rapida e semplice dei dati: Adobe Campaign fornisce un assistente dedicato per la raccolta e la selezione dalle tabelle disponibili nella gestione delle relazioni con i clienti. Ciò garantisce la sincronizzazione bidirezionale per far sì che i dati siano sempre aggiornati in tutti i sistemi.

I principali vantaggi sono:

* Messaggistica coerente tra vendite e marketing: l’integrazione di Adobe Campaign con il CRM offre a entrambi i sistemi l’accesso alla cronologia di marketing del cliente insight e via e-mail, consentendo a tutti i messaggi indirizzati al cliente di condividere lo stesso messaggio coerente.

* Vista olistica di tutti i dati cliente e potenziale: integrando Adobe Campaign con il tuo sistema di gestione delle relazioni con i clienti, è possibile condividere e accedere alla cronologia del marketing e-mail su ogni contatto dall’interno del sistema di gestione delle relazioni con i clienti.

* Attiva i dati CRM su qualsiasi canale: con i dati di contatto sincronizzati con Adobe Campaign, le comunicazioni possono essere inviate su qualsiasi canale online o offline con Campaign, incluso mobile push, in-app, e-mail o direct mail.


>[!NOTE]
>
>Questa funzione è disponibile in Adobe Campaign tramite il pacchetto dedicato **Connettori CRM**.

## Sistemi compatibili {#compatible-crm-systems-and-limitations}

I CRM e le versioni supportati sono descritti in dettaglio nella [Matrice di compatibilità](../start/compatibility-matrix.md) di Campaign.

>[!CAUTION]
>
> I connettori CRM per Campaign funzionano solo con un URL protetto (https).

## Passaggi di implementazione {#crm-implementation-steps}

Scopri la procedura dettagliata per collegare Campaign e Microsoft Dynamics in [Utilizzare Campaign e Microsoft Dynamics](ac-ms-dyn.md).

Scopri la procedura dettagliata per connettere Campaign e Salesforce.com in [Utilizzare Campaign e SFDC](ac-sfdc.md).

La sincronizzazione dei dati tra Adobe Campaign e il sistema CRM viene eseguita tramite un’attività del flusso di lavoro dedicata. Crea i flussi di lavoro per automatizzare la sincronizzazione tra Campaign e il tuo sistema CRM. Puoi creare un flusso di lavoro che importa i contatti tramite Microsoft Dynamics, li sincronizza con i dati esistenti di Adobe Campaign, elimina i contatti duplicati e quindi aggiorna il database di Adobe Campaign. Ulteriori informazioni sono disponibili in [Sincronizzazione dati dei connettori CRM](crm-data-sync.md).
