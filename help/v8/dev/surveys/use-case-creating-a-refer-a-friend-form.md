---
product: campaign
title: Creare un sondaggio per invitare un amico
description: Scopri come creare un modulo per invitare un amico
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: bd94c41a-813a-4ddb-a2bd-c3deab022482
TQID: 'https://experienceleague.adobe.com/n0qp8Q0p18fMbRYxAOu5Qj-0TCf8YgL5vF71F-ZGjbM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: 71b1c383-45b9-57e0-b8cd-ea2e98a01a26
    internal-label: Surveys
subfeature_v2:
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '862'
ht-degree: 0%
---
# Caso d’uso: creare un modulo di riferimento{#use-case-creating-a-refer-a-friend-form}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come creare un modulo Web con un blocco di riferimento, collegare il referente all&#39;arbitro in uno script e inviare un messaggio all&#39;arbitro in modo da consentire ai destinatari di fare riferimento a un amico per indirizzo e-mail.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>I sondaggi non sono disponibili per [distribuzioni FFDA di Campaign](../../architecture/enterprise-deployment.md).



In questo esempio, vogliamo offrire un concorso ai destinatari nel database. Nel modulo Web sarà presente una sezione per l&#39;immissione delle risposte e un&#39;altra per l&#39;invio di un messaggio a un amico immettendo il proprio indirizzo di posta elettronica.

![Modulo di concorso con un&#39;area di identificazione, un&#39;area quiz con domande casuali e un&#39;area di invito per segnalare un amico](assets/s_ncs_admin_survey_viral_sample_0.png)

I blocchi di identificazione e di concorrenza vengono creati utilizzando i processi descritti in precedenza.

Per configurare e creare il blocco di riferimento, attieniti alla seguente procedura:

1. Creare un modulo Web per la concorrenza con domande e un campo per l&#39;immissione delle informazioni di contatto di un amico come illustrato di seguito:

   ![Struttura del modulo per la concorrenza con identificazione, gioco e sezione di riferimento con campi per i contatti dei tuoi amici](assets/s_ncs_admin_survey_viral_sample_2.png)

   Il campo **Messaggio** consente di immettere un messaggio per l&#39;arbitro. Il referente deve inoltre immettere **Cognome**, **Nome** e **E-mail**.

   Le informazioni immesse nei campi vengono memorizzate in una tabella specifica nota come tabella dei visitatori.

   >[!NOTE]
   >
   >Se il destinatario non ha dato il proprio consenso, non è possibile memorizzarlo con i destinatari nel database. Verranno archiviati temporaneamente nella tabella **visitor** (**nms:visitor**) progettata per le campagne di marketing virale. Questa tabella viene eliminata regolarmente grazie alle **operazioni di pulizia**.
   >
   >In questo esempio, vogliamo indirizzare i destinatari affinché suggeriscano di partecipare al concorso raccomandato dal loro referrer. Tuttavia, in questo messaggio vogliamo offrire loro anche un abbonamento a uno dei nostri servizi informativi. Se si iscrivono, possono essere memorizzati nel database.

   ![Struttura del modulo con il campo Cognome nella sezione Riferimento a un amico selezionata](assets/s_ncs_admin_survey_viral_sample_5.png)

   Il contenuto dei campi che riguardano l’arbitro verrà utilizzato nello script di creazione del profilo e nel messaggio a loro inviato.

1. Inizia creando uno script per collegare il referente all’arbitro.

   Contiene le seguenti istruzioni:

   ![Diagramma del modulo con la casella di script Informazioni referente aperta, impostazione dell&#39;ID visitatore, dell&#39;URL di inoltro e dei campi referente](assets/s_ncs_admin_survey_viral_sample_4.png)

   ```javascript
   ctx.recipient.visitor.@id = xtk.session.GetNewIds(1)
   ctx.recipient.visitor.@forwardUrl = "APP5"
   ctx.recipient.visitor.@referrerEmail = ctx.recipient.@email
   ctx.recipient.visitor.@referrerFirstName = ctx.recipient.@firstName
   ctx.recipient.visitor.@referrerLastName = ctx.recipient.@lastName
   ```

   Il cognome, il nome e l’indirizzo e-mail immessi nel blocco di identificazione della pagina sono identificati come cognome, nome e indirizzo e-mail del referente. Questi campi verranno reinseriti nel corpo del messaggio inviato all&#39;arbitro.

   Il valore APP5 corrisponde al nome interno del modulo Web: queste informazioni consentono di individuare l&#39;origine dell&#39;arbitro, ovvero di collegare il visitatore al modulo Web in base al quale è stato creato.

1. La casella di memorizzazione consente di raccogliere le informazioni e di memorizzarle nel database.

   ![Finestra di dialogo Archiviazione con l&#39;elemento Visitatore selezionato nelle opzioni di riconciliazione per memorizzare l&#39;arbitro](assets/s_ncs_admin_survey_viral_sample_4b.png)

1. Quindi crea il modello di consegna collegato al servizio informazioni creato durante il passaggio 1. Verrà selezionato nel campo **[!UICONTROL Choose scenario]** del servizio informazioni.

   Il modello di consegna utilizzato per creare il messaggio di offerta di riferimento contiene le seguenti informazioni:

   ![Invita un modello di consegna amico con un oggetto e un contenuto HTML che utilizza campi di personalizzazione](assets/s_ncs_admin_survey_viral_sample_7.png)

   Questo modello presenta le seguenti caratteristiche:

   * Select la tabella dei visitatori come mappatura di destinazione.

     ![Finestra di dialogo di destinazione di Select con i visitatori (nms:visitor) selezionati come mappatura di destinazione della consegna](assets/s_ncs_admin_survey_viral_sample_7b.png)

   * Le informazioni di contatto dell’arbitro e quelle sul referente vengono ricavate dalla tabella dei visitatori. Viene inserito utilizzando il pulsante di personalizzazione.

     ![Menu Personalization nel contenuto della consegna, sottomenu Visitatore che elenca i campi Cognome, Nome, E-mail e Referrer](assets/s_ncs_admin_survey_viral_sample_7a.png)

   * Questo modello contiene un collegamento al modulo del concorso e il collegamento di abbonamento per l&#39;abbonamento alla newsletter da parte dell&#39;arbitro.

     Il collegamento di abbonamento viene inserito tramite un blocco di personalizzazione. Per impostazione predefinita, ti consente di abbonare i profili al servizio **newsletter**. Questo blocco di personalizzazione può essere modificato in base alle tue esigenze, ad esempio per abbonare il destinatario a un servizio diverso.

   * Il nome interno (&quot;referrer&quot; qui) verrà utilizzato nello script di consegna del messaggio come mostrato di seguito.

   >[!NOTE]
   >
   >Per ulteriori informazioni sui modelli di consegna, consulta la [documentazione di Campaign v8](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/create-templates.html?lang=it){target="_blank"}.

1. Crea il secondo script per la consegna dei messaggi di abbonamento.

   ![Casella di script Archiviazione referee e invio di messaggi, con codice che accoda la notifica e-mail di riferimento all&#39;arbitro](assets/s_ncs_admin_survey_viral_sample_7c.png)

   ```javascript
   // Updtate visitor to have a link to the referrer recipient
   ctx.recipient.visitor.@referrerId = ctx.recipient.@id
   ctx.recipient.visitor.@xtkschema = "nms:visitor"
   ctx.recipient.visitor.@_operation = "update" 
   ctx.recipient.visitor.@_key = "@id" 
   xtk.session.Write(ctx.recipient.visitor)
   
   // Send email to friend
   nms.delivery.QueueNotification("referrer",
   <delivery>
   <targets>
     <deliveryTarget>
       <targetPart type='query' exclusion='false' ignoreDeleteStatus='false'>
         <where>
           <condition expr={'@id IN ('+ ctx.recipient.visitor.@id +')' }/>
         </where>
       </targetPart>
      </deliveryTarget>
     </targets>
    </delivery>)
   ```

1. Pubblica il modulo di concorso e invia un invito ai destinatari del target iniziale. Quando uno di loro invita un amico, viene creata una consegna basata sul modello **Offerta di riferimento**.

   ![Pagina quiz completata con una sezione Invite a friend e l&#39;elenco Consegne che mostra la consegna in corso](assets/s_ncs_admin_survey_viral_sample_8.png)

   L&#39;arbitro viene aggiunto alla cartella dei visitatori in **[!UICONTROL Administration > Visitors node]**:

   ![Cartella Visitatori che elenca l&#39;arbitro, con la scheda Generale visitatore che mostra nome, e-mail e referrer](assets/s_ncs_admin_survey_viral_sample_9.png)

   Il loro profilo contiene le informazioni inserite dal referente. Viene memorizzato in base alle configurazioni immesse nello script del modulo. Se decidono di abbonarsi alla newsletter, verranno salvati nella tabella dei destinatari.
