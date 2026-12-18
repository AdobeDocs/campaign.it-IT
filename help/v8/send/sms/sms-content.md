---
title: Definire e personalizzare il contenuto degli SMS
description: Scopri come definire e personalizzare il contenuto di una consegna SMS
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: 71d9376c-86e8-41ec-92dc-863455d40c7a
TQID: 'https://experienceleague.adobe.com/N4C8Rkg-Kl-82FCZAvJ12KofuRObW170ySJaCHgW5wM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '362'
ht-degree: 1%
---
# Definire il contenuto dell’SMS {#sms-content}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come immettere testo SMS, inserire campi di personalizzazione e visualizzare in anteprima il messaggio selezionando un destinatario in modo da poter controllare le impostazioni di personalizzazione.

>[!ENDSHADEBOX]

Per configurare il contenuto della consegna SMS:

1. Immettere il contenuto del messaggio nella scheda **[!UICONTROL Text content]**.

   ![Scheda Contenuto testo della consegna SMS con il testo del messaggio immesso](assets/sms_content.png){zoomable="yes"}

1. Puoi personalizzare il messaggio inserendo campi di personalizzazione (ad esempio, aggiungendo il nome) o blocchi di personalizzazione predefiniti (ad esempio, aggiungendo i saluti). Fai clic sul pulsante di personalizzazione per aggiungere questi:

   ![Il menu Personalization è aperto nel sottomenu Testo SMS con Destinatario che mostra il nome e altri campi](assets/sms_perso.png){zoomable="yes"}

   Ad esempio, dopo aver fatto clic su **[!UICONTROL Recipient]** > **[!UICONTROL First name]**, il contenuto dell&#39;SMS viene aggiornato con il campo di personalizzazione, come segue:

   ![Contenuto testo SMS con il campo di personalizzazione nome inserito nel messaggio](assets/sms_perso_recipient.png){zoomable="yes"}

   Ulteriori informazioni sulla personalizzazione in Adobe Campaign in [Introduzione alla personalizzazione](../personalize.md).

1. Puoi visualizzare in anteprima il contenuto della consegna dalla scheda **[!UICONTROL Preview]**. Per verificare le impostazioni di personalizzazione, fare clic sull&#39;elenco a discesa **[!UICONTROL Test personalization]** e selezionare un destinatario.

   ![Scheda Anteprima dell&#39;SMS con il menu a discesa Test personalization aperto per selezionare un destinatario](assets/sms_preview.png){zoomable="yes"}

   Puoi controllare l’anteprima del tuo SMS con la personalizzazione:

   ![Anteprima SMS con il nome sostituito dal valore del destinatario, visualizzato come testo e in un modello di telefono](assets/sms_preview_phone.png){zoomable="yes"}

>[!NOTE]
>
>* I messaggi SMS sono limitati a una lunghezza di 160 caratteri se viene utilizzata la tabella codici Latin-1 (ISO-8859-1). Se il messaggio è scritto in Unicode, non deve superare i 70 caratteri. Alcuni caratteri speciali possono influenzare la lunghezza del messaggio. Per ulteriori informazioni sulla lunghezza del messaggio, consulta la sezione [Traslitterazione caratteri SMS](smpp-external-account.md#smpp-channel-settings).
>
>* Quando sono presenti campi di personalizzazione o campi di contenuto condizionale, la dimensione del messaggio varia da un destinatario all’altro. La lunghezza del messaggio deve essere valutata una volta eseguita la personalizzazione.
>
>*Quando si avvia l&#39;analisi, viene controllata la lunghezza dei messaggi e viene visualizzato un avviso in caso di overflow.

Dopo aver creato il contenuto della consegna, puoi [selezionare il pubblico](sms-audience.md).
