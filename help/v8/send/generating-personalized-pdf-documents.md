---
product: campaign
title: Generare documenti PDF personalizzati
description: Scopri come generare documenti PDF personalizzati
feature: Personalization
role: User
version: Campaign v8, Campaign Classic v7
exl-id: f4a329e3-70d2-43cd-a04a-0bbd5e3ca390
TQID: 'https://experienceleague.adobe.com/qfSKBHeQUkAYJb-PSeTxYMxGp-WicmITitT9qh8tHBs'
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
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '552'
ht-degree: 4%
---
# Generare documenti PDF personalizzati{#generating-personalized-pdf-documents}

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come generare documenti PDF variabili per allegati e-mail, creare tabelle dinamiche e inserire immagini esterne in modo da poter personalizzare documenti con le stesse funzionalità di JavaScript utilizzate per la personalizzazione e-mail.

>[!ENDSHADEBOX]

## Informazioni sui documenti PDF variabili {#about-variable-pdf-documents}

Adobe Campaign consente di generare documenti PDF variabili per allegati e-mail da documenti LibreOffice o Microsoft Word.

Sono supportate le seguenti estensioni: &quot;.docx&quot;, &quot;.doc&quot; e &quot;.odt&quot;.

Per personalizzare i documenti, sono disponibili le stesse funzionalità di JavaScript disponibili per la personalizzazione delle e-mail.

È necessario attivare l&#39;opzione **[!UICONTROL "The content of the file is personalized and converted to PDF during the delivery of each message"]**. Questa opzione è accessibile quando alleghi il file all’e-mail di consegna. Per ulteriori informazioni su come allegare un file calcolato, consulta la [documentazione di Campaign v8](attaching-files.md).

Per generare tabelle dinamiche o includere immagini tramite un URL, devi seguire un processo specifico.

## Generare tabelle dinamiche {#generating-dynamic-tables}

La procedura per la generazione di tabelle dinamiche è la seguente:

* Crea una tabella con tre righe e tutte le colonne necessarie, quindi configurane il layout (bordi, ecc.).
* Posizionare il cursore sulla tabella e fare clic sul menu **[!UICONTROL Table > Table properties]**. Vai alla scheda **[!UICONTROL Table]** e immetti un nome che inizia con **NlJsTable**.
* Nella prima cella della prima riga, definisci un loop (&quot;for&quot;, ad esempio) che consenta l’iterazione dei valori che desideri visualizzare nella tabella.
* In ogni cella della seconda riga della tabella, inserire gli script che restituiscono i valori da visualizzare.
* Chiudete il loop nella terza e ultima riga della tabella.

## Inserisci immagini esterne {#inserting-external-images}

>[!IMPORTANT]
>
>La versione 8.9.3 include un aggiornamento dell’elenco consentiti dell’URL esterno. Accertati che i domini utilizzati per le immagini esterne negli allegati vengano aggiunti all’elenco consentiti approvato dell’istanza in modo che le risorse continuino a caricarsi senza interruzioni. In qualità di amministratore di Campaign, utilizza il Pannello di controllo Campaign per aggiungere e gestire gli URL inseriti nell’elenco Consentiti. Consulta [Aggiungi autorizzazioni URL](https://experienceleague.adobe.com/it/docs/control-panel/using/instances-settings/url-permissions){target="_blank"} per i passaggi.

L’inserimento di immagini esterne è utile, ad esempio, se desideri personalizzare un documento con un’immagine il cui URL viene inserito in un campo del destinatario.

A questo scopo, devi configurare un blocco di personalizzazione, quindi includere nell’allegato una chiamata al blocco di personalizzazione.

**Esempio: inserisci un logo personalizzato a seconda del paese del destinatario**

**Passaggio 1: creare l&#39;allegato:**

* Inserire la chiamata al blocco di personalizzazione: **&lt;%@ include view=&quot;blockname&quot; %>**.
* Inserisci il contenuto (personalizzato o meno) nel corpo del file.

**Passaggio 2: creare il blocco di personalizzazione:**

* Passa al menu **[!UICONTROL Resources > Campaign management > Personalization blocks]** della console Adobe Campaign.
* Crea un nuovo blocco di personalizzazione &quot;Il mio logo&quot; con &quot;Il mio_logo&quot; come nome interno.
* Fai clic sul collegamento **[!UICONTROL Advanced parameters...]**, quindi seleziona l&#39;opzione **[!UICONTROL "The content of the block is included in an attachment"]**. Questo consente di copiare la definizione del blocco di personalizzazione direttamente nel contenuto del file OpenOffice.

  ![Blocco di personalizzazione Logo con il relativo tipo di contenuto e la definizione XML OpenOffice nell&#39;editor](assets/s_ncs_pdf_bloc_option.png)

  Devi distinguere due tipi di dichiarazioni all’interno del blocco di personalizzazione:

  * Il codice Adobe Campaign dei campi di personalizzazione per i quali le virgolette &quot;aperta&quot; e &quot;chiusa&quot; devono essere sostituite con caratteri di escape (rispettivamente `&lt;` e `&gt;`).
  * L&#39;intero codice XML OpenOffice verrà copiato nel documento OpenOffice.

Nell’esempio, il blocco di personalizzazione si presenta così:

```html
<% if (recipient.country.label == "Germany") { %>
<draw:frame svg:width="4cm" svg:height="3cm">
<draw:image xlink:href=https://..../logo_germany.png />
</draw:frame>
<% } else
if (recipient.country.label == "USA")
{ %>
<draw:frame svg:width="4cm" svg:height="3cm">
<draw:image xlink:href=https://..../logo_USA.png />
</draw:frame>
<% } %>
```

A seconda del paese del destinatario, la personalizzazione è visibile nel documento collegato alla consegna:
