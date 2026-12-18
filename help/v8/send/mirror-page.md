---
title: Aggiungere un collegamento alla pagina mirror
description: Scopri come aggiungere e gestire il collegamento alla pagina mirror
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 7bf3937c-484d-4404-8a9b-de7a10f5455a
TQID: 'https://experienceleague.adobe.com/IhK-z4Uj1G3O90YyCAlqdy39qACE6jcMvpjv875OhLc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '525'
ht-degree: 47%
---
# Collegamento alla pagina mirror {#mirror-page}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come aggiungere un collegamento alla pagina speculare, gestirne la generazione e verificare la presenza di un destinatario in modo da consentire agli utenti di visualizzare il messaggio e-mail online in caso di problemi di rendering o immagini danneggiate nella casella in entrata.

>[!ENDSHADEBOX]

## Informazioni sulla pagina mirror {#about-mirror-page}

La pagina mirror è una versione online della tua e-mail.

Mentre la maggior parte dei client e-mail esegue il rendering delle immagini senza alcun problema, alcuni predefiniti possono evitare la visualizzazione delle immagini per motivi di sicurezza. Gli utenti possono passare alla pagina mirror di un’e-mail, ad esempio se riscontrano problemi di rendering o immagini interrotte quando tentano di visualizzarla nella casella in entrata. Si consiglia inoltre di fornire una versione online per motivi di accessibilità o di incoraggiare la condivisione social.

La pagina mirror generata da Adobe Campaign contiene tutti i dati di personalizzazione.

![esempio di collegamento mirror](assets/mirror-page-link.png){width="600"}

## Aggiungere un collegamento alla pagina mirror {#link-to-mirror-page}

È buona prassi inserire un collegamento alla pagina mirror. Questo link può essere ad esempio “Visualizza questa e-mail nel tuo browser” o “Leggi online”. Spesso si trova nell’intestazione o nel piè di pagina dell’e-mail.

In Adobe Campaign, puoi inserire un collegamento alla pagina mirror nel contenuto dell’e-mail utilizzando il **blocco di personalizzazione** dedicato. Il blocco di personalizzazione incorporato **Collegamento a una pagina mirror** inserisce il seguente codice nel contenuto dell’e-mail: `<%@ include view='MirrorPage' %>`.

![Menu di personalizzazione dell&#39;editor e-mail con Includi e quindi Collega a pagina mirror selezionato](assets/mirror-page-insert.png){width="800"}


Per ulteriori informazioni sull&#39;inserimento di blocchi di contenuto di personalizzazione, consulta [Blocchi di personalizzazione](personalization-blocks.md).

## Gestire la generazione della pagina speculare {#mirror-page-generation}

Per impostazione predefinita, la pagina mirror viene generata automaticamente da Adobe Campaign se il contenuto dell’e-mail non è vuoto e se contiene un collegamento alla pagina mirror (detto anche collegamento mirror).

Puoi controllare la modalità di generazione della pagina mirror dell’e-mail. Le opzioni sono disponibili nelle proprietà di consegna. Per accedere a queste opzioni:

1. Passare alla scheda **[!UICONTROL Validity]** delle proprietà e-mail.
1. Nella sezione **Gestione pagine mirror**, selezionare l&#39;elenco a discesa **[!UICONTROL Mode]**.

![Scheda Validità con il menu a discesa Modalità di gestione della pagina mirror, in cui sono elencate quattro opzioni di generazione](assets/mirror-page-generation.png){width="800"}

Oltre alla modalità predefinita, sono disponibili le seguenti opzioni:

* **[!UICONTROL Force the generation of the mirror page]**: utilizzare questa modalità per generare la pagina speculare anche se nella consegna non è inserito alcun collegamento alla pagina speculare.
* **[!UICONTROL Do not generate the mirror page]**: utilizzare questa modalità per evitare di generare una pagina mirror, anche se il collegamento è presente nella consegna.
* **[!UICONTROL Generates a mirror page accessible using only the message identifier]**: quando il collegamento alla pagina speculare non è presente nel contenuto dell&#39;e-mail, utilizza questa opzione per abilitare l&#39;accesso al contenuto della pagina speculare, nella finestra del registro di consegna, come descritto di seguito.

## Controlla la pagina mirror di un destinatario {#mirror-page-access}

Puoi accedere al contenuto della pagina speculare per un destinatario specifico di una consegna, con i dati di personalizzazione.

Per accedere a questa pagina mirror:

1. Una volta inviata la consegna, aprila e passa alla relativa scheda **[!UICONTROL Delivery]**.

1. Select un destinatario e fare clic sul collegamento **[!UICONTROL Display the mirror page for this message...]**.

   ![Registri di consegna con un registro selezionato e il collegamento Visualizza la pagina speculare per questo messaggio in basso a sinistra](assets/mirror-page-display.png){width="800"}

   La pagina speculare viene visualizzata in una schermata dedicata, con i dati di personalizzazione per il destinatario selezionato.
