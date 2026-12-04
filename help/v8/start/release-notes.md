---
title: Note sulla versione di Campaign v8
description: Ultima versione di Campaign v8
feature: Release Notes
exl-id: 7cf8111d-9f3a-46a4-813a-d4e43a1d1471
TQID: 'https://experienceleague.adobe.com/Zdo52RLQFbxlRNgE54yLDn3yAMmmOqxKyRhnCJa0Xwg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e5e477db-ebc7-4368-ab0f-4d8fc2aed405
    internal-label: Release notes
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 756c44a41a1e0020f33ea6690189d5b91140e861
workflow-type: tm+mt
source-wordcount: '220'
ht-degree: 23%
---
# Versioni più recenti {#latest-release}

In questa pagina sono elencate le nuove funzionalità, i miglioramenti e le correzioni introdotte con le **versioni più recenti** di Campaign v8 (console). Ulteriori informazioni sulle versioni e gli aggiornamenti di Campaign sono disponibili in [questa pagina](upgrades.md). Altre versioni sono elencate nella sezione Versioni precedenti di questa documentazione.

## Versione 8.10.1 {#release-8-10-1}

>[!NOTE]
>
>La versione 8.10.1 è una versione a disponibilità limitata (LA).

_26 novembre 2026_

### Funzioni {#features-8-10-1}

<!--
* **Secure storage of encryption keys**: The XtkKey and XtkSecretKey encryption keys are now moved out of the Campaign database to a dedicated secure key store, separating encryption keys from the data they protect. Compatibility with existing encrypted data is preserved. This feature is disabled by default. Contact Adobe to enable it. (NEO-98166)
* **Encryption of stored personal data (PII)**: This release adds encryption for supported delivery-related PII, including preparation data, quarantines and real-time event data, across FFDA Marketing, Mid-sourcing and Message Center instances. It uses securely managed encryption keys and works with the encryption you already use for the tables you own. This opt-in feature is disabled by default. Contact Adobe to enable it. It is currently not supported on non-FFDA instances or instances with Dynamic Reporting enabled. (NEO-97802)
-->
* **Filtro lettura schema collegato**: le restrizioni di lettura a livello di schema ora si applicano anche ai dati a cui si accede tramite schemi collegati, incluse le query e gli arricchimenti del flusso di lavoro. In precedenza, questi filtri si applicavano solo quando lo schema protetto era la dimensione di query principale. Questa funzionalità è disabilitata per impostazione predefinita. Per abilitarla in un&#39;istanza, creare l&#39;opzione **FeatureFlag_XtkQuery_ApplySysFilterOnLinks** con il valore 1. (NEO-86385)

### Miglioramenti {#improvements-8-10-1}

* L’utilizzo di memoria per i caricamenti Amazon S3 è stato ridotto. I dati di caricamento in più parti ora vengono inviati direttamente dal disco, invece di essere memorizzati nel buffer, impedendo che l&#39;utilizzo della memoria cresca con le dimensioni del file esportato. (NEO-96666)
* L’esecuzione della campagna è stata migliorata. Le consegne continue già avviate, in fase di nuovo tentativo, in pausa o di annullamento non vengono più conteggiate come processi in esecuzione, evitando inutili ritardi nell’esecuzione della campagna. (NEO-98699)

### Correzioni {#fixes-8-10-1}

* È stato risolto un problema che causava la mancanza di sovrapposizioni nel rapporto Hot click per i collegamenti contenenti riferimenti ai caratteri decimali di HTML. Il tracciamento e il conteggio dei clic effettivi non hanno subito modifiche. (NEO-95898)
