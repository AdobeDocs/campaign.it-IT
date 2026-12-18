---
product: campaign
title: Configurare le regole di controllo
description: Scopri come configurare le regole di controllo
feature: Typology Rules
version: Campaign v8, Campaign Classic v7
exl-id: 79e442ea-f856-41bf-b065-25cb2ad2c65b
TQID: 'https://experienceleague.adobe.com/xluD-4nygREOMWZyFT6OrenJvfvFVWTVf7i6-ZoYfTI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
subfeature_v2:
  - id: e5fb657f-3c0a-4fcc-9980-3589a23ab4de
    internal-label: Typology rules
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '499'
ht-degree: 0%
---
# Regole di controllo{#control-rules}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come eseguire i normali controlli con le regole predefinite, creare una regola di controllo e immettere la formula di controllo in SQL in modo da poter garantire la validità e la qualità dei messaggi prima della consegna.

>[!ENDSHADEBOX]

Le regole di controllo ti consentono di garantire la validità e la qualità dei messaggi prima della consegna: visualizzazione dei caratteri, dimensioni dell’SMS, formato dell’indirizzo, ecc.

Una serie di regole pronte all’uso consente di eseguire i controlli standard. Questi controlli (visualizzati in grassetto nell’interfaccia) sono:

* **[!UICONTROL Object approval]** (e-mail): verifica che l&#39;oggetto e l&#39;indirizzo del mittente non contengano caratteri speciali che potrebbero causare problemi a determinati agenti di posta.
* **[!UICONTROL URL label approval]** (e-mail): verifica che ogni URL di tracciamento presenti un&#39;etichetta.
* **[!UICONTROL URL approval]** (e-mail): verifica gli URL di tracciamento (presenza del carattere &quot;&amp;&quot;).
* **[!UICONTROL Message size approval]** (cellulare): verifica la dimensione dei messaggi SMS.
* **[!UICONTROL Validity period check]** (e-mail): verifica che il periodo di validità della consegna sia sufficientemente lungo da consentire l&#39;invio di tutti i messaggi.
* **[!UICONTROL Proof size check]** (tutti i canali): genera un messaggio di errore se la popolazione target della bozza supera i 100 destinatari.
* **[!UICONTROL Wave scheduling check]** (e-mail): verifica che l&#39;ultimo numero di consegne sia programmato per iniziare prima della fine del periodo di validità, se la consegna è suddivisa in più scaglioni.
* **[!UICONTROL Unsubscription link approval]** (e-mail): verifica la presenza di almeno un URL di annullamento dell&#39;abbonamento (rinuncia) in ogni contenuto (HTML e testo).

## Creare una regola di controllo {#create-a-control-rule}

È possibile creare nuove regole di controllo in base alle tue esigenze. A tale scopo, creare una regola di tipologia **[!UICONTROL Control]** e immettere la formula di controllo in SQL nella scheda **[!UICONTROL Code]**.

**Esempio:**

Nell’esempio seguente verrà creata una regola per impedire l’invio di un’offerta SMS a più di 100 destinatari. Questa regola sarà collegata a una tipologia di campagna, quindi alle consegne di SMS per le quali è disponibile l’offerta in questione.

Applica i seguenti passaggi:

1. Creare una regola di tipologia **[!UICONTROL Control]**. Select ha un livello di avviso **[!UICONTROL Warning]**.

   ![Finestra di dialogo per la creazione della regola di tipologia, scheda Generale: Tipo di regola di controllo, canale SMS, elenco a discesa Livello con Avviso evidenziato.](assets/campaign_opt_create_control_01.png)

1. Nella scheda **[!UICONTROL Code]**, immettere lo script per applicare la soglia desiderata, come illustrato di seguito:

   ![Scheda Codice regola di tipologia con lo script che registra un avviso quando il target di consegna supera i 100 contatti.](assets/campaign_opt_create_control_02.png)

   Questo script attiverà un avviso se il target della consegna supera i 100 contatti:

   ```
   if( delivery.FCP == false && delivery.properties.toDeliver > 100 ) { logWarning("Significant number of SMS to deliver (" + delivery.properties.toDeliver + "). Please make sure the target is correct.") return false; } return true
   ```

1. Collega questa regola a una tipologia di campagna e fai riferimento alla tipologia nell’SMS interessato.

   ![Proprietà di consegna, scheda Tipologia: elenco a discesa Tipologia Mobile (massimo 100) tra le tipologie disponibili.](assets/campaign_opt_create_control_03.png)

1. Durante l’analisi della consegna, la regola viene applicata e viene creato un avviso, se applicabile.

   ![Registro di analisi della consegna con un avviso che indica che la regola +100 messaggi ha rilevato un problema. Conferma consegna disponibile.](assets/campaign_opt_create_control_04.png)

   Tuttavia, la consegna sarà ancora pronta per l’invio.

   Se aumenti il livello di avviso, ciò impedirà l’avvio della consegna.

   ![Scheda Generale della regola di tipologia con l&#39;elenco a discesa Livello aperto e l&#39;opzione Errore selezionata al posto di Avviso.](assets/campaign_opt_create_control_05.png)

   Al termine dell&#39;analisi, il pulsante **[!UICONTROL Confirm delivery]** non sarà disponibile.

   ![Il log di analisi della consegna termina con un errore. Il pulsante Conferma consegna è disabilitato.](assets/campaign_opt_create_control_06.png)
