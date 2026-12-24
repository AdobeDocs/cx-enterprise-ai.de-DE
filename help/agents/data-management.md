---
title: Daten-Management - Agentenfertigkeiten
description: Erfahren Sie, wie Sie die Fähigkeiten von Data Management-Agenten in CX Coworker nutzen können, um Adobe Experience Platform-Datensätze zu finden und zu analysieren und Data-Lake-Aufbewahrungsrichtlinien zu verwalten.
source-git-commit: 10195f0a847f11c0c4f7240a0f232c1d1cbe4968
workflow-type: tm+mt
source-wordcount: '1032'
ht-degree: 3%
---
# Daten-Management - Agentenfertigkeiten {#data-management-agent}

>[!AVAILABILITY]
>
>Daten-Management-Agent-Kenntnisse stehen allen Kunden mit Zugriff auf Adobe CX Enterprise Coworker zur Verfügung.

Um die Data Lake-Aufbewahrung für Ihre Erlebnisereignis-Datensätze zu verstehen und zu verwalten, verwenden Sie in CX Coworker die Fähigkeiten von Data Management-Agenten. Da die Anzahl der Erlebnisereignis-Datensätze in Ihrem Adobe Experience Platform Data Lake wächst, kann es länger dauern, bis Abfragen und nachgelagerte Prozesse abgeschlossen sind, während die Aufbewahrungsanforderungen schwieriger zu verwalten sind. Beschreiben Sie in natürlicher Sprache, was Sie erreichen möchten. Die Fähigkeiten ermitteln die relevanten Erlebnisereignis-Datensätze, analysieren, wie aktiv sie verwendet werden, und modellieren, wie viele Daten eine vorgeschlagene Aufbewahrungsfrist beeinflussen würde. Wenn Sie bereit sind zu handeln, helfen sie Ihnen beim Festlegen, Ändern oder Entfernen einer Aufbewahrungsrichtlinie und bitten Sie um Ihre Bestätigung, bevor sich etwas ändert.

## Was Data Management Agent-Fähigkeiten tun können {#what-the-data-management-agent-can-do}

Die folgenden vier Data Management-Agentenfähigkeiten sind verfügbar.

>[!NOTE]
>
>Die Felder Datensätze auflisten, Datensatznutzung analysieren und Datensatzaufbewahrung analysieren sind schreibgeschützt. Nur die Fähigkeit zur Verwaltung der Datensatzaufbewahrung kann eine Data-Lake-Aufbewahrungsrichtlinie ändern. Vor der Anwendung einer Änderung ist eine ausdrückliche Bestätigung erforderlich.

| Skill | Beschreibung |
|---|---|
| **Datensätze auflisten** | Verwenden Sie diese Option, wenn Sie entscheiden, wo eine Aufbewahrungsüberprüfung gestartet werden soll. Listet Ihre Erlebnisereignis-Datensätze mit Speichergröße, Zeilenanzahl, vorhandenen Aufbewahrungseinstellungen und Profilaktivierung auf, damit Sie schnell Datensätze identifizieren können, die für eine Data-Lake-Aufbewahrungsrichtlinie infrage kommen |
| **Datasetnutzung analysieren** | Verwenden Sie , bevor Sie entscheiden, ob ein Datensatz ein guter Kandidat für eine Data-Lake-Aufbewahrungsrichtlinie ist. Klassifiziert anhand von Signalen wie „Zuletzt aufgenommen“, „Abfrageaktivität“ und „Nutzung nachgelagerter Anwendungen“, wie aktiv ein bestimmter Datensatz verwendet wird. |
| **Datensatz-Aufbewahrung analysieren** | Verwenden Sie , bevor Sie eine Aufbewahrungsfrist festlegen. Zeigt die Speichermetriken eines Datensatzes und das Alter seiner Daten an und verwendet diese Altersverteilung dann, um abzuschätzen, wie viele Daten eine potenzielle Aufbewahrungsfrist beibehalten oder entfernen würde. |
| **Verwalten der Datensatzaufbewahrung** | Verwende, wenn du bereit bist zu handeln. Legt eine Data-Lake-Aufbewahrungsrichtlinie für einen Datensatz fest, ändert sie oder entfernt sie, wobei eine Vorschau und Bestätigung der Auswirkungen angezeigt wird, bevor sich etwas ändert. |

## Umfang: Data-Lake-Aufbewahrung im Vergleich zu anderen Data-Management-Tools {#scope}

Verwenden Sie die Fähigkeiten von Data Management-Agenten, wenn Sie Erlebnisereignis-Datensätze finden und analysieren und eine Data-Lake-Aufbewahrungsrichtlinie festlegen, ändern oder entfernen müssen.

Wenn Sie sich nicht sicher sind, ob eine Data-Lake-Aufbewahrungsrichtlinie die richtige Option für Ihr Ziel ist, lesen Sie [Auswählen der richtigen Data-Lifecycle-Management-Funktion](https://experienceleague.adobe.com/en/docs/experience-platform/data-lifecycle/choose-a-capability), um die verfügbaren Aufbewahrungs- und Löschoptionen zu vergleichen.

Diese Fähigkeiten verwalten nicht die folgenden zugehörigen Funktionen:

- **Aufbewahrungsrichtlinie für Profilspeicher.** Um zu verwalten, wie lange Erlebnisereignisse im Profilspeicher verbleiben, konfigurieren Sie eine Gültigkeitsrichtlinie für Erlebnisereignisse in profilaktivierten Erlebnisereignis-Datensätzen. Siehe Ablauf von [Erlebnisereignissen](https://experienceleague.adobe.com/de/docs/experience-platform/profile/event-expirations).
- Ablauf von **Sandbox-weiten Daten pseudonymer Profile.** Informationen zum automatischen Löschen pseudonymer Profildaten in einer Sandbox, sobald sie die konfigurierten Bedingungen erfüllen, finden Sie unter [Pseudonyme Profile](https://experienceleague.adobe.com/de/docs/experience-platform/profile/pseudonymous-profiles).
- **Datensatzgültigkeit.** Informationen zum Planen des Löschens eines gesamten Datensatzes für ein künftiges Datum finden Sie unter [Datensatzgültigkeit](https://experienceleague.adobe.com/en/docs/experience-platform/data-lifecycle/ui/dataset-expiration).
- **Datensatz löschen.** Informationen zum Entfernen einzelner Profildatensätze aus Datenschutz- oder Hygienegründen finden Sie unter [Löschen von Datensätzen](https://experienceleague.adobe.com/en/docs/experience-platform/data-lifecycle/ui/record-delete).

## Voraussetzungen {#prerequisites}

Bevor Sie beginnen, stellen Sie Folgendes sicher:

- Zugriff auf Adobe Experience Platform und die Sandbox, die die Datensätze enthält, die Sie überprüfen möchten.
- Die Adobe Experience Platform-Berechtigungen, die für die Datensätze und Aufbewahrungsaktionen erforderlich sind, die Sie verwenden möchten. Data Management-Agent-Kenntnisse verwenden Ihre bestehenden Experience Platform-Berechtigungen und gewähren keinen zusätzlichen Zugriff. In der [Übersicht über die Zugriffskontrolle](https://experienceleague.adobe.com/de/docs/experience-platform/access-control/home) finden Sie Informationen zur Funktionsweise von Adobe Experience Platform-Berechtigungen und -Rollen.
- Das in CX Coworker installierte CRX-Plug-in für Adobe.

Anweisungen zum Installieren von Plug-ins finden Sie im [Handbuch für die Coworker-Benutzeroberfläche](https://experienceleague.adobe.com/en/docs/coworker/content/chat/ui-guide).

## Verwenden von Daten-Management-Agent-Kenntnissen {#use-the-data-management-agent}

Interagieren Sie über CX Coworker mit Daten-Management-Agent-Kenntnissen in natürlicher Sprache. Beschreiben Sie Ihr Ziel und verfeinern Sie dann die Ergebnisse mit Folgefragen.

>[!NOTE]
>
>Bevor Sie beginnen, stellen Sie sicher, dass Sie in der Sandbox arbeiten, die die Datensätze enthält, die Sie überprüfen möchten.

So verwenden Sie Daten-Management-agentische Fähigkeiten:

1. Navigieren Sie zu **[!UICONTROL CX Coworker]**. Weitere Informationen zum Zugriff finden Sie im Handbuch zur [Benutzeroberfläche für Mitarbeiter](https://experienceleague.adobe.com/en/docs/coworker/content/chat/ui-guide).
1. Geben Sie eine Anforderung ein, die beschreibt, was Sie erreichen möchten.
1. Überprüfen Sie die Ergebnisse und verwenden Sie Folgefragen, um Ihre Untersuchung fortzusetzen.

Wenn eine Anfrage eine Data-Lake-Aufbewahrungsrichtlinie ändert, zeigen die Fähigkeiten die vorgeschlagene Auswirkung an und benötigen Ihre Bestätigung, bevor Sie die Änderung anwenden.

Einen End-to-End-Workflow zum Identifizieren von Datensätzen, Analysieren der Auswirkungen auf Nutzung und Aufbewahrung und Verwalten von Data Lake-Aufbewahrungsrichtlinien finden Sie unter [Verwalten der Data Lake-Aufbewahrung](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/data-management/manage-data-lake-retention).

## Funktionsweise von Daten-Management-agenten {#how-the-data-management-agent-works}

Data Management-Agent-Fähigkeiten verwenden deterministische Berechnungen, um die Datensatznutzung zu analysieren, sodass dieselben Eingaben dieselbe Nutzungsstufe ergeben. Außerdem berechnen sie die Auswirkungen auf die Kundenbindung programmgesteuert, anstatt sich auf KI-generierte Schätzungen zu verlassen. Die Auswirkungen der Datenspeicherung bleiben Näherungswerte, da sie auf der Altersverteilung der Daten basieren. Die Kenntnisse rufen Daten direkt aus Adobe Experience Platform-Services ab, um aktuelle Informationen zu Ihren Datensätzen bereitzustellen.

## Einschränkungen {#limitations}

Daten-Management-Agent-Fähigkeiten können Datensätze identifizieren, die sich gut für eine Data-Lake-Aufbewahrungsrichtlinie eignen, sie entscheiden jedoch nicht, ob ein Datensatz einen erfordert. Sie wenden eine Aufbewahrungsrichtlinie ohne Ihre ausdrückliche Bestätigung nicht an, ändern oder entfernen sie nicht.

## Nächste Schritte {#next-steps}

Anleitungen dazu, wie Sie mit den einzelnen Fähigkeiten die Data-Lake-Aufbewahrung in Ihren Experience-Ereignis-Datensätzen finden, analysieren und verwalten können, finden Sie unter [Verwalten der Data-Lake-Aufbewahrung](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/data-management/manage-data-lake-retention).

Weitere Informationen zur Funktionsweise von Data-Lake-Aufbewahrungsrichtlinien in Adobe Experience Platform, einschließlich Aufbewahrungsverhalten und Konfiguration, finden Sie im [Handbuch zur Erlebnisereignis-Datensatzaufbewahrung (TTL)](https://experienceleague.adobe.com/en/docs/experience-platform/catalog/datasets/experience-event-dataset-retention-ttl-guide).
