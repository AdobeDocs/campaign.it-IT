---
product: campaign
title: Presentare offerte a profili anonimi (interazione in entrata)
description: Scopri come presentare le offerte ai profili anonimi
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
role: User, Admin
exl-id: b7a04360-f8c6-4c69-9594-2b44d3f819b7
TQID: 'https://experienceleague.adobe.com/rl7SIcS-OkMmLnxvPiEfjs51xouGSSyLJV4in-vsoCE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '483'
ht-degree: 0%
---
# Interazioni anonime {#anonymous-interactions}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come creare un ambiente anonimo, identificare i visitatori dalla cronologia del browser e archiviare i dati di visitatori non identificati in modo da poter suggerire offerte specifiche per questo tipo di visitatori.

>[!ENDSHADEBOX]

## Ambiente per interazioni anonime {#environment-for-anonymous-interactions}

Per impostazione predefinita, il modulo **Interazione** di Campaign viene fornito con un ambiente preconfigurato per eseguire il targeting della tabella dei destinatari incorporata (offerte identificate). Se ad esempio devi eseguire il targeting per un’altra tabella, una tabella dei visitatori per le offerte anonime o una tabella dei destinatari personalizzata, utilizza la procedura guidata di mappatura di destinazione per creare l’ambiente. [Ulteriori informazioni sugli ambienti](interaction-env.md).

Quando si crea un ambiente anonimo tramite la procedura guidata di creazione della mappatura, la casella **[!UICONTROL Environment dedicated to incoming anonymous interactions]** viene selezionata automaticamente nella scheda **[!UICONTROL General]** dell&#39;ambiente.

**[!UICONTROL Targeting dimension]** è completato automaticamente. Per impostazione predefinita, si collega alla tabella dei visitatori.

Viene visualizzato il campo **[!UICONTROL Visitor folder]**. Il collegamento alla cartella **[!UICONTROL Visitors]** viene completato automaticamente. Questo campo consente di scegliere dove memorizzare i profili dei visitatori.

![Ambiente di offerta con ambiente dedicato alle interazioni anonime in arrivo selezionate e campi della cartella del visitatore](assets/anonymous_environment_option.png)

>[!NOTE]
>
>Se desideri filtrare diversi tipi di visitatori, ad esempio nel caso di offerte anonime presentate per uno o più marchi, devi creare un ambiente per ogni marchio e una cartella di tipo **[!UICONTROL Visitors]** per ogni ambiente.

## Catalogo delle offerte per interazioni anonime {#offer-catalog-for-anonymous-interactions}

Proprio come le interazioni in uscita, le interazioni in entrata sono organizzate in un catalogo di offerte composto da categorie e offerte.

Per creare categorie e spazi, applica lo stesso processo utilizzato per i visitatori identificati. Consulta [Creare una categoria di offerte](interaction-offer-catalog.md#creating-offer-categories) e [Creare un ambiente di offerte](interaction-env.md#create-an-offer-environment).

## Visitatori anonimi {#anonymous-visitors}

I visitatori anonimi possono essere sottoposti a un processo di identificazione dei cookie durante la connessione. Questo riconoscimento implicito si basa sulla cronologia del browser del visitatore.

Durante questo passaggio, viene effettuato un confronto tra i dati recuperati dai cookie e quelli presenti nel database. In alcuni casi, i visitatori vengono riconosciuti (vengono quindi implicitamente identificati), in altri, non vengono riconosciuti (e quindi rimangono anonimi).

Per eseguire questa analisi, per lo spazio dell&#39;offerta selezionare l&#39;opzione **[!UICONTROL Implicitly identify the individual based on their browser history]**.

![Spazio dell&#39;offerta con l&#39;opzione Identifica in modo implicito l&#39;utente in base alla cronologia del browser selezionata](assets/identification_anonymous_visitors.png)

## Elaborazione di visitatori anonimi non identificati {#processing-unidentified-anonymous-visitors}

Dopo l’analisi, se un visitatore anonimo non viene identificato, puoi memorizzarne i dati in un determinato spazio. Questo ti consentirà di suggerire offerte specifiche per questo tipo di visitatore, che corrispondono alle regole di tipologia specificate.

Se non esiste alcun elemento che ti consenta di identificare un contatto o se non desideri suggerire un’offerta identificata a un contatto che possa essere identificato implicitamente, puoi scegliere di eseguire un fallback in un ambiente anonimo.

A questo scopo, controlla **[!UICONTROL Fall back on an anonymous environment if no individuals were identified]**, quindi specifica l&#39;ambiente dedicato a questi visitatori non identificati in **[!UICONTROL Linked anonymous space]** quando specifichi uno spazio dell&#39;offerta.

![Spazio dell&#39;offerta con l&#39;opzione Riprova in un ambiente anonimo selezionata e un campo Spazio anonimo collegato](assets/anonymous_to_anonymous_environment.png)
