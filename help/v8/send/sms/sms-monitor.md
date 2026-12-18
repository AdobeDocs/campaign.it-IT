---
title: Monitorare e tenere traccia di un SMS
description: Informazioni sul monitoraggio e il tracciamento di una consegna SMS
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: 42be45db-3a90-4ad0-896d-f082afff1f8e
TQID: 'https://experienceleague.adobe.com/wETwv6lIEctnfT54WQjulzGxeCPo6lZDF-rxlwBtF4I'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '348'
ht-degree: 0%
---
# Monitorare e tenere traccia di un SMS

>[!BEGINSHADEBOX]

**In questa pagina:** scopri come leggere le schede Riepilogo, Consegna, Esclusioni, Tracciamento e Controllo del dashboard di consegna SMS e come comprendere gli errori SMS in modo da poter scoprire cosa accade dopo l&#39;invio della consegna.

>[!ENDSHADEBOX]

È importante monitorare la consegna di SMS per essere sicuri che le campagne di marketing siano efficienti.

Ecco le possibilità che devi sapere cosa accade dopo l’invio della consegna

## Comprendere il dashboard di consegna SMS

Il dashboard di consegna ti fornisce molte informazioni sul tuo SMS.

Per accedere alla dashboard, fai doppio clic sulla consegna nell’elenco di consegna.

Nella scheda **[!UICONTROL Summary]** sono presenti dati principali quali il numero di messaggi elaborati e il numero di operazioni riuscite.

![Scheda Riepilogo dashboard di consegna SMS con messaggi da inviare, tassi di elaborazione e di successo e stato di consegna](assets/sms_summary.png){zoomable="yes"}

Dopo l&#39;invio dell&#39;SMS, la scheda **[!UICONTROL SMS]**, relativa al contenuto della consegna, non è più accessibile per una modifica.

Nella scheda **[!UICONTROL Delivery]** sono disponibili le informazioni sui registri di consegna. Per ogni indirizzo contattato, puoi vedere se l’SMS è stato inviato o meno

![Elenco dei registri delle consegne che mostra, per ogni indirizzo contattato, se l&#39;SMS è stato inviato, con stato e motivo](assets/sms_deliverylogs.png){zoomable="yes"}

Nella scheda **[!UICONTROL Exclusions]** sono disponibili i dettagli sul motivo per cui alcuni indirizzi sono esclusi dalla destinazione.

![Scheda Esclusioni nell&#39;elenco degli indirizzi ignorati con il motivo, ad esempio indirizzo Inserito nell&#39;elenco Bloccati o Doppio](assets/sms_exclusions.png){zoomable="yes"}

La scheda **[!UICONTROL Tracking]** riguarda il tracciamento. Di seguito è riportato l’esempio di un URL tracciato nel contenuto dell’SMS.

![Elenco degli URL della scheda di tracciamento che mostra un URL tracciato dal contenuto SMS con la relativa etichetta, tipo e URL di origine](assets/sms_trackinglogs.png){zoomable="yes"}

Infine, la scheda **[!UICONTROL Audit]** con tutti i dettagli durante l’avvio della consegna:

![Scheda Audit Log con l&#39;elenco dei messaggi registrati durante l&#39;avvio della consegna, con le colonne data e messaggio](assets/sms_audit.png){zoomable="yes"}

## Comprendere gli errori SMS

I tipi di errore e i motivi dell’errore per gli SMS sono gli stessi delle e-mail.

Ulteriori informazioni su [errori di consegna](../delivery-failures.md) e in particolare sulle [quarantene SMS](../delivery-failures.md#sms-quarantines).
