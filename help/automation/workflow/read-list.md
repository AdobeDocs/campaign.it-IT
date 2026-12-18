---
product: campaign
title: Lettura di un elenco
description: Ulteriori informazioni sull’attività del flusso di lavoro Read list (Leggi elenco)
feature: Workflows, Targeting Activity
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 91c87f8f-bdd2-4ca1-94c2-ec9e7affc1a0
TQID: 'https://experienceleague.adobe.com/J-3G1xfCNkBVkmO0WqjHtstOGq5LE8ymd2oa8f-VSSE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '663'
ht-degree: 0%
---
# Lettura di un elenco{#read-list}

>[!BEGINSHADEBOX]

**In questa pagina:** Scopri come utilizzare l&#39;attività Leggi elenco per copiare i dati da un elenco nella tabella di lavoro del flusso di lavoro, filtrarli ed escludere gli indirizzi e-mail da un target di consegna in modo da poter utilizzare i dati in tutto il flusso di lavoro.

>[!ENDSHADEBOX]

I dati elaborati in un flusso di lavoro possono provenire da elenchi in cui i dati sono stati preparati o strutturati in precedenza (dopo una precedente segmentazione o caricamento di file).

L&#39;attività **[!UICONTROL Read list]** consente di copiare i dati da un elenco nella tabella di lavoro del flusso di lavoro, come i dati di una query. È quindi accessibile in tutto il flusso di lavoro.

L&#39;elenco da elaborare può essere specificato esplicitamente, calcolato da uno script o localizzato in modo dinamico, in base alle opzioni selezionate e ai parametri definiti in un&#39;attività **[!UICONTROL Read list]**.

![Attività di lettura elenco con l&#39;opzione Specificato selezionato in modo esplicito, un elenco scelto e il collegamento Modifica query in Filtro Source](assets/list_edit_select_option_01.png)

Se l’elenco non è specificato in modo esplicito, devi fornire un elenco da utilizzare come modello per scoprirne la struttura.

![Attività di lettura elenco con nome calcolato da uno script selezionato e il menu a discesa Elenco aperto](assets/s_advuser_list_template_select.png)

Una volta configurata la selezione dell&#39;elenco, è possibile aggiungere un filtro utilizzando l&#39;opzione **[!UICONTROL Edit query]** per mantenere una parte della popolazione per il flusso di lavoro successivo.

![L&#39;attività di lettura dell&#39;elenco con un filtro di query Modifica su Prezzo non è vuota applicata all&#39;elenco selezionato](assets/wf_readlist_1.png)

>[!CAUTION]
>
>Per poter creare un filtro in un’attività di lettura elenco, l’elenco pertinente deve essere di tipo &quot;file&quot;.

Gli elenchi possono essere creati direttamente in Adobe Campaign tramite il collegamento **[!UICONTROL Profiles and Targets > Lists]** della home page. Possono essere create anche in un flusso di lavoro utilizzando l&#39;attività **[!UICONTROL List update]**.

**Esempio: escludere un elenco di indirizzi di invio**

L’esempio seguente ti consente di utilizzare un elenco di indirizzi e-mail da escludere dal target della consegna e-mail.

![Flusso di lavoro con un elenco di lettura e una query del file dei nuovi contatti uniti in un&#39;esclusione, quindi una consegna e un&#39;attesa di 3 giorni](assets/s_advuser_list_read_sample_1.png)

I profili contenuti nella cartella **Nuovi contatti** devono essere interessati da un&#39;azione di consegna. Gli indirizzi e-mail da escludere dal target vengono memorizzati in un elenco esterno. Nel nostro esempio, per l’esclusione sono necessarie solo le informazioni sugli indirizzi e-mail.

1. La query di selezione della cartella **Nuovi contatti** deve consentire di caricare gli indirizzi e-mail dei profili selezionati, per consentire l&#39;allineamento con le informazioni nell&#39;elenco.

   ![Nuova attività di query dei contatti con il campo E-mail aggiunto in Informazioni complementari](assets/s_advuser_list_read_sample_0.png)

1. In questo caso, l&#39;elenco viene archiviato nella cartella **Elenchi** e l&#39;etichetta viene calcolata.

   ![Attività di lettura elenco con la cartella Elenchi ed etichetta calcolata per il file della blacklist](assets/s_advuser_list_read_sample_2.png)

1. Per escludere gli indirizzi di posta elettronica dell&#39;elenco esterno dalla destinazione principale, è necessario configurare l&#39;attività di esclusione e specificare che la cartella **Nuovi contatti** contiene i dati da mantenere. I dati congiunti tra questo set e qualsiasi altro set in entrata dall’attività di esclusione verranno eliminati dal target.

   ![Attività di esclusione con il file dei nuovi contatti impostato come Set primario e la tabella delle regole di esclusione](assets/s_advuser_list_read_sample_3.png)

   Le regole di esclusione sono configurate nella sezione centrale dello strumento di modifica. Fare clic sul pulsante **[!UICONTROL Add]** per definire il tipo di esclusione da applicare.

   Puoi definire diverse esclusioni a seconda del numero di transizioni in entrata dell’attività.

1. Nel campo **[!UICONTROL Exclusion set]**, selezionare l&#39;attività **[!UICONTROL Read list]**: i dati in questa attività devono essere esclusi dal set principale.

   Nel nostro esempio, abbiamo un’esclusione sui join: i dati contenuti nell’elenco verranno riconciliati con i dati del set principale tramite il campo contenente l’indirizzo e-mail. Per configurare il join, selezionare **[!UICONTROL Joins]** nel campo **[!UICONTROL Change dimension]**.

   ![Definizione dell&#39;eccezione con l&#39;elenco di lettura impostato come esclusione e l&#39;opzione Joins nella dimensione Change](assets/s_advuser_list_read_sample_4.png)

1. Quindi seleziona il campo corrispondente all’indirizzo e-mail nei due set (Source e Destinazione). Le colonne verranno quindi collegate e i destinatari il cui indirizzo e-mail si trova nell’elenco degli indirizzi importati verranno esclusi dal target.
