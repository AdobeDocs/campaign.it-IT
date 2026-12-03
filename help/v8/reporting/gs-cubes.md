---
title: Introduzione ai rapporti di Adobe Campaign Analytics
description: Scopri come creare i cubi
feature: Reporting
role: Developer
level: Beginner
exl-id: f57f3074-981f-4bcf-9274-7908cd00a4a2
TQID: 'https://experienceleague.adobe.com/rWE0PPnY4uRgpGy9a-cucZFSGnRyaI9IwwjJFmvYY9s'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 12916e1a607c3026f5938a301fcfb634fcb5c5cb
workflow-type: tm+mt
source-wordcount: '565'
ht-degree: 12%
---
# Introduzione ai rapporti di analisi di Campaign {#gs-cube}

Adobe Campaign viene fornito con uno strumento di esplorazione dei dati intuitivo per la creazione di rapporti dinamici.

Utilizza le funzionalità di analisi marketing per analizzare e misurare i dati, calcolare le statistiche, semplificare e ottimizzare la creazione e il calcolo dei rapporti. Puoi creare rapporti e creare popolazioni target e memorizzarle in elenchi che possono essere utilizzati in Adobe Campaign per attività di targeting o segmentazione.

Puoi estendere le capacità di esplorazione e di analisi del database e semplificare la configurazione di rapporti e tabelle da parte dell’utente finale: per elaborare calcoli, misure e statistiche, sarà sufficiente selezionare un cubo esistente (completamente configurato) durante la creazione del rapporto o della tabella .

I cubi vengono utilizzati per generare alcuni rapporti incorporati, tra cui [rapporti di consegna](delivery-reports.md) (tracciamento della consegna, clic, aperture, ecc.).

>[!NOTE]
>
>A seconda della topologia dei dati (FDA o FFDA), un cubo può essere memorizzato in Snowflake, il che può migliorare le prestazioni delle query analitiche. Un singolo cubo non può combinare i dati provenienti dal database locale e da Snowflake.


Una volta creati e configurati, i cubi vengono utilizzati nelle caselle di query dei report e nelle applicazioni web. Possono essere utilizzati e manipolati all’interno di tabelle pivot.

Utilizza il modulo Marketing Analytics di Campaign per:

1. Creare cubi e indicatori

   * aggregare e memorizzare i dati in una tabella di lavoro per precalcolare gli indicatori in base alle esigenze degli utenti,
   * ridurre il volume dei dati coinvolti nei vari calcoli utilizzati per le relazioni e le query, ottimizzando in modo significativo i tempi di calcolo degli indicatori,
   * semplifica l’accesso ai dati, consentendo agli utenti di manipolarli (preaggregati o meno) a seconda delle varie dimensioni.

   Per ulteriori informazioni, consulta [Creare indicatori](cube-indicators.md).

1. Creare tabelle pivot ed esplorare i dati

   * esplorare i dati calcolati, le misure configurate,
   * selezionare i dati da visualizzare e la relativa modalità di visualizzazione,
   * personalizzare le misure e gli indicatori utilizzati,
   * offre strumenti di analisi interattiva agli utenti con background non tecnico.

   Per ulteriori informazioni, consulta [Utilizzare i cubi per esplorare i dati](cube-tables.md).

1. Creare una query utilizzando i dati calcolati e aggregati in un cubo.
1. Identificare le popolazioni e farvi riferimento negli elenchi.

## Terminologia {#terminology}

Di seguito sono elencati i termini specifici per l&#39;utilizzo dei cubi.

* **Cubo** - Un cubo è una rappresentazione di informazioni multidimensionali: fornisce agli utenti finali strutture progettate per l&#39;analisi dei dati interattivi.

* **Tabella dei fatti/schema** - La tabella dei fatti (o schema dei fatti) contiene i dati non elaborati o elementari su cui verranno basate le analisi. Si tratta principalmente di tabelle di volumi di grandi dimensioni (eventualmente con tabelle collegate) con calcoli potenzialmente lunghi. Ad esempio, una fact table può essere: la tabella broadlog, la tabella purchase e così via.

* **Dimension** - Le dimensioni consentono di segmentare i dati in gruppi: una volta create, le dimensioni fungono da assi di analisi. Nella maggior parte dei casi, per una determinata dimensione, vengono definiti diversi livelli. Ad esempio, per una dimensione temporale, i livelli saranno mesi, giorni, ore, minuti e così via. Questo set di livelli rappresenta la gerarchia delle dimensioni e abilita vari livelli di analisi dei dati.

* **Binning** - Per alcuni campi è possibile definire il binning per raggruppare i valori e semplificare la lettura delle informazioni. Binning applicato ai livelli. Si consiglia di definire il binning quando esiste la possibilità di molti valori diversi.

* **Misura** - Le misure più frequenti sono somma, media, massima, minima, deviazione standard e così via. Le misure possono essere calcolate: ad esempio, il tasso di accettazione di un’offerta è il rapporto tra il numero di volte in cui è stata presentata e il numero di volte in cui è stata accettata.
