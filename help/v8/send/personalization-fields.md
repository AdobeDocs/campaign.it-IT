---
title: Aggiungere campi di personalizzazione
description: Scopri come inserire dati di personalizzazione nel contenuto del messaggio
feature: Personalization
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 14a741dd-794e-4760-bfa3-bafbe993a3f7
TQID: 'https://experienceleague.adobe.com/9TZEv5GZwgyl5SJkod5GRaWGgMJMls3iNSVqE09BT7M'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '364'
ht-degree: 4%
---
# Aggiungere campi di personalizzazione{#personalization-fields}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come scrivere la sintassi dei tag di personalizzazione, inserire un campo di personalizzazione e personalizzare un oggetto e un corpo dell&#39;e-mail in modo da poter distribuire contenuti personalizzati singolarmente.

>[!ENDSHADEBOX]

Utilizza i campi di personalizzazione per fornire contenuti personalizzati uno a uno, in base alle regole impostate per ogni destinatario.

Un campo di personalizzazione è un singolo riferimento a un campo dati utilizzato per personalizzare una consegna per un destinatario specifico. Il valore effettivo dei dati viene inserito durante la fase di analisi della consegna.

![esempio di personalizzazione del messaggio](assets/perso-name-sample.png)

## Sintassi

Un tag di personalizzazione utilizza sempre la sintassi seguente: `<%=table.field%>`.

Ad esempio, per inserire il nome del destinatario, memorizzato nella tabella dei destinatari, il campo di personalizzazione utilizza la sintassi `<%= recipient.lastName %>`.

>[!CAUTION]
>
>Il contenuto dei campi di personalizzazione non può superare i 1024 caratteri.

## Inserire un campo di personalizzazione {#insert-a-personalization-field}

Per inserire campi di personalizzazione, fai clic sull’icona a discesa accessibile da qualsiasi campo intestazione, oggetto o corpo del messaggio.

![inserisci un campo di personalizzazione](assets/perso-field-insert.png)

I campi di personalizzazione vengono inseriti e sono pronti per essere interpretati da Adobe Campaign: durante la preparazione dei messaggi, i campi vengono sostituiti dal loro valore per un determinato destinatario.

![campi di personalizzazione in un messaggio e-mail](assets/perso-fields-in-msg.png)

Questa sostituzione può quindi essere testata nella scheda **[!UICONTROL Preview]**.

<!--Learn more about message preview in [this page]().-->

## Caso d’uso: personalizzare l’oggetto dell’e-mail {#personalization-fields-uc}

Nel caso d’uso seguente, scopri come personalizzare un oggetto e un corpo dell’e-mail con i dati dei destinatari:

1. Crea una nuova consegna o apri una consegna e-mail esistente.
1. Passa al collegamento **[!UICONTROL Subject]** per modificare l&#39;oggetto del messaggio.
1. Immetti &quot; **Offerta speciale per**&quot; e utilizza il pulsante nella barra degli strumenti per inserire un campo di personalizzazione. Seleziona **[!UICONTROL Recipients>Title]**.
1. Ripetere l&#39;operazione per inserire il nome del destinatario. Inserisci spazi tra tutti i campi di personalizzazione.
1. Fai clic su **[!UICONTROL OK]** per confermare.
1. Inserisci la personalizzazione nel corpo del messaggio. A questo scopo, fai clic sul contenuto del messaggio e fai clic sul pulsante di inserimento del campo.
1. Seleziona **[!UICONTROL Recipient>Other...]**.
1. Select il campo con le informazioni da visualizzare e fare clic su **[!UICONTROL OK]**.
1. Fare clic sulla scheda **[!UICONTROL Preview]** per visualizzare il risultato della personalizzazione. È necessario selezionare un destinatario per visualizzarne il messaggio.



## Video tutorial {#personalization-field-video}

Scopri come aggiungere un campo di personalizzazione alla riga dell’oggetto e il contenuto di una consegna e-mail nel video seguente.

>[!VIDEO](https://video.tv.adobe.com/v/329894?captions=ita&quality=12)
