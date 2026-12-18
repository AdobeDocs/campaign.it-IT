---
title: Contenuto condizionale
description: Scopri come creare contenuti condizionali
feature: Personalization
version: Campaign v8, Campaign Classic v7
role: User
level: Beginner
exl-id: bcbf3101-d43c-4ed3-ab02-a9936ec55b71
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '457'
ht-degree: 10%
---
# Creare contenuti condizionali{#conditional-content}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come creare contenuto condizionale con if, else e else if espressioni e creare un messaggio e-mail multilingue in modo da poter creare una personalizzazione avanzata.

>[!ENDSHADEBOX]

Configurando i campi di contenuto condizionale puoi creare una personalizzazione avanzata. I blocchi di testo completi e/o le immagini vengono sostituiti quando viene soddisfatta una particolare condizione.


## Condizioni di utilizzo in un messaggio e-mail {#conditions-in-an-email}

Nell’esempio seguente, scopri come creare un messaggio, personalizzato in modo dinamico sulla città e sugli interessi del destinatario.

* Modifica il messaggio a seconda della città del destinatario,
* Personalizza il contenuto dell’offerta in base agli interessi del destinatario.

Per creare contenuto condizionale in base al valore di un campo, effettua le seguenti operazioni:

1. Apri una consegna e-mail esistente o creane una nuova.
1. Nell&#39;editor dei contenuti e-mail, fai clic sull&#39;icona di personalizzazione e seleziona **[!UICONTROL Conditional content > If]**.

   ![Inserisci una condizione](assets/condition-insert.png)

   Gli elementi di personalizzazione vengono inseriti nel corpo del messaggio. Ora devi configurarli.

1. Immettere i parametri dell&#39;espressione **if**.

   * Select il primo elemento dell&#39;espressione, **`<FIELD>`**, e fare clic sull&#39;icona di personalizzazione per sostituirlo con il campo di test.
   * Sostituire **`<VALUE>`** con il valore del campo per il quale verrà soddisfatta la condizione. Questo valore deve essere racchiuso tra virgolette.
   * Specifica il contenuto da inserire quando la condizione viene soddisfatta. Può trattarsi di un testo, un’immagine, un modulo, un collegamento ipertestuale, ecc.

   ![Condizione in un messaggio e-mail](assets/condition-in-email.png)

1. Fare clic sulla scheda **[!UICONTROL Preview]** per visualizzare il contenuto del messaggio in base al destinatario della consegna. Select è un destinatario la cui condizione è true per verificare il contenuto. Quindi seleziona un altro destinatario per il quale è false e controlla di nuovo.

Puoi aggiungere altri casi e definire contenuti diversi in base ai valori di uno o più campi. Per eseguire questa operazione, utilizzare **[!UICONTROL Conditional content > Else]** e **[!UICONTROL Conditional content > Else if]**. Queste espressioni sono configurate nello stesso modo dell&#39;espressione **if**.

>[!CAUTION]
>
>È necessario eliminare i caratteri **%> &lt;%** dopo aver aggiunto **Else** e **Else if** condizioni.


## Caso d’uso: creare un’e-mail multilingue {#creating-multilingual-email}

Nell’esempio seguente, scopri come creare un’e-mail multilingue. Il contenuto viene visualizzato in una lingua o nell’altra, a seconda della lingua preferita del destinatario.

1. Crea un messaggio e-mail e seleziona la popolazione target. In questo esempio, la condizione per visualizzare una versione o l&#39;altra sarà basata sul valore **Lingua** del profilo del destinatario. Questi valori sono impostati su **EN**, **FR**, **ES**.
1. Nel contenuto del HTML e-mail, fare clic sulla scheda **[!UICONTROL Source]** e incollare il seguente codice:

   ```html
   <% if (language == "EN" ) { %>
   <DIV id=en-version>Hello <%= recipient.firstName %>,</DIV>
   <DIV>Discover your new offers!</DIV>
   <DIV><a href="https://www.adobe.com/products/en">www.adobe.com/products/en</A></FONT></DIV><%
    } %>
   <% if (language == "FR" ) { %>
   <DIV id=fr-version>Bonjour <%= recipient.firstName %>,</DIV>
   <DIV>Découvrez nos nouvelles offres !</DIV>
   <DIV><a href="https://www.adobe.com/products/fr">www.adobe.com/products/fr</A></DIV><%
    } %>
    <% if (language == "ES" ) { %>
   <DIV id=es-version><FONT face=Arial>
   <DIV>Olà <%= recipient.firstName %>,</DIV>
   <DIV>Descubra nuestros nuevas ofertas !</DIV>
   <DIV><a href="https://www.adobe.com/products/es">www.adobe.com/products/es</A></DIV>
   <% } %>
   ```

1. Verificare il contenuto delle e-mail nella scheda **[!UICONTROL Preview]** selezionando i destinatari con lingue preferite diverse.

   >[!NOTE]
   >
   >Poiché nel contenuto dell’e-mail non è stata definita alcuna versione alternativa, assicurati di filtrare la popolazione target prima di inviare l’e-mail.

## Video tutorial {#conditionnal-content-video}

Scopri come aggiungere contenuti condizionali a una consegna sull’esempio di una newsletter multilingue.

>[!VIDEO](https://video.tv.adobe.com/v/3446719?captions=ita&quality=12)
