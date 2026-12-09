---
solution: Real-Time Customer Data Platform
title: Real-Time CDP MCP (Beta)
description: Erfahren Sie, wie Sie Adobe Real-Time CDP mithilfe des MCP-Servers mit MCP-Clients verbinden.
feature: Integrations
topic: Content Management, Artificial Intelligence
badge: label="Beta" type="Informative"
role: User, Developer
level: Beginner, Intermediate
hide: true
hidefromtoc: yes
index: false
source-git-commit: 34af113a5405888db1aa17642cc3771dc3faed90
workflow-type: tm+mt
source-wordcount: '2288'
ht-degree: 15%
---
# Real-Time CDP MCP (Beta) {#rtcdp-mcp}

Sie können die Adobe Real-Time CDP-MCP-Integration verwenden, um Zielgruppen, Ziele und den Aktivierungsstatus mit einfachen Eingabeaufforderungen abzufragen - ohne API-Aufrufe zu schreiben oder durch Produktbildschirme zu navigieren. Diese Integration dient sowohl Kunden von Adobe Real-Time CDP als auch von Adobe Real-Time CDP B2B edition und bietet eine Möglichkeit, unterstützte Real-Time CDP-Daten und -Workflows von MCP-kompatiblen Clients aus zu untersuchen. Lesen Sie dieses Handbuch, um zu erfahren, wie die Integration funktioniert, was Sie damit tun können und wie Sie beginnen.

>[!IMPORTANT]
>
>Die Beta von [!DNL Real-Time CDP] MCP endet am 31. Januar 2027. Nach diesem Datum können Sie keine MCP-Clients mehr mit dem Beta-Server verbinden.
>
>Verwenden Sie [Adobe CX Enterprise Coworker für KI-Plattformen](https://experienceleague.adobe.com/de/docs/coworker/content/ai-platforms){target="_blank"}, um mit [!DNL Real-Time CDP] weiter zu arbeiten.
>Überprüfen Sie die Voraussetzungen und Setup-Anweisungen für [!DNL Claude], [!DNL ChatGPT] oder [!DNL Microsoft Copilot].

>[!AVAILABILITY]
>
>[!DNL Real-Time CDP] MCP ist bis zum 31. Januar 2027 in Beta. Die Funktion und die Dokumentation können sich ändern. Verwenden Sie diese Anweisungen nur, wenn Sie bereits Zugriff auf den Beta-Server haben. Sie stellen eine Verbindung über HTTP-Remote-Transport her und melden sich mit Ihren Adobe-Anmeldeinformationen in Ihrem Browser an.

## Beta, Sicherheit und rechtliche Hinweise {#mcp-notices}

**Hinweis zur Beta-Dokumentation:** Diese Dokumentation behandelt eine Beta-Funktion und stellt keine endgültige Dokumentation dar. Der hier beschriebene Inhalt bezieht sich auf eine Beta-Version und kann sich vor der allgemeinen Verfügbarkeit ändern. Adobe übernimmt keine Gewähr für die Vollständigkeit oder Richtigkeit dieser Dokumentation.

Durch die Verwendung des Adobe Real-Time CDP MCP Servers (Beta) (“Beta„) erkennen Sie hiermit an, dass der Beta **ohne Mängelgewähr und ohne Gewährleistung jeglicher Art bereitgestellt wird**. Adobe ist nicht verpflichtet, die Beta-Version zu pflegen, zu korrigieren, zu aktualisieren, zu ändern oder anderweitig zu unterstützen. Wir empfehlen Ihnen, Vorsicht walten zu lassen und sich nicht auf die ordnungsgemäße Funktionsweise oder Leistung solcher Beta-Versionen und/oder Begleitmaterialien zu verlassen. Die Beta-Version wird als vertrauliche Information von Adobe betrachtet. Jedes „Feedback“ (Informationen zur Beta-Version, einschließlich, aber nicht beschränkt auf Probleme oder Mängel, auf die Sie bei der Verwendung der Beta-Version stoßen, Vorschläge, Verbesserungen und Empfehlungen), das Sie Adobe übermitteln, wird hiermit an Adobe übertragen, einschließlich aller Rechte, Titel und Interessen an diesem Feedback.

>[!WARNING]
>
>Das Model Context Protocol (MCP) ist ein aufstrebender Open-Source-Standard, der Sicherheits- oder Zuverlässigkeitsrisiken mit sich bringen kann. Adobe MCP-Server-Integrationen und die zugehörige Dokumentation werden ohne Mängelgewähr und ohne Gewährleistung jeglicher Art bereitgestellt.
>
>Die Verbindung von MCP-Clients oder -Servern mit Adobe-Produkten ist eine von der Kundin oder dem Kunden gewählte Konfiguration. Die Kundinnen und Kunden sind dafür verantwortlich, die Sicherheit und Eignung jeder MCP-Integration zu bewerten. Adobe übernimmt keine Verantwortung für Probleme, die sich aus einer Fehlkonfiguration, einer fehlerhaften Verwendung des MCP, Sicherheitslücken in Drittanbieterimplementierungen oder unbeabsichtigten Aktionen ergeben, die über MCP-fähige Workflows ausgeführt werden.
>
>Um Risiken zu reduzieren, empfiehlt Adobe, Integrationen vor der Verwendung in der Produktion in einer Sandbox-Umgebung zu testen und alle MCP-initiierten Aktionen und Antworten sorgfältig zu prüfen und zu validieren, bevor sie bestätigt oder als zuverlässig eingestuft werden.

## Was ist das Model Context Protocol? {#mcp-overview}

Marketing-, Daten- und Kundenerlebnis-Teams verlassen sich zunehmend auf Chat-basierte Anwendungen und Entwickler-Tools - wie Anthropic Claude, OpenAI ChatGPT, Cursor und Microsoft Copilot Studio -, um ihre tägliche Arbeit zu optimieren. Diese Anwendungen unterstützen das **Model Context Protocol (MCP)**, einen offenen Standard, der es Anwendungen ermöglicht, Backend-Tools auf einheitliche Weise für Large Language Models (LLMs) verfügbar zu machen.

Real-Time CDP bietet jetzt einen MCP-Server, der Zielgruppen-, Ziel- und Aktivierungsvorgänge direkt in jeder MCP-kompatiblen Anwendung aufzeigt. Mit der Real-Time CDP MCP-Integration können verschiedene Benutzertypen um dieselben Segmentierungs- und Aktivierungsdaten zusammenarbeiten, ohne Abfragen an den Adobe Experience Platform REST-APIs zu schreiben oder durch mehrere Bildschirme der Benutzeroberfläche zu navigieren. Kundinnen und Kunden können ihre Absichten in Dialogform beschreiben und das LLM die entsprechenden MCP-Tools aufrufen lassen.

## Wichtigste Funktionen {#mcp-capabilities}

Der Real-Time CDP-MCP-Server ist eine **schreibgeschützte** Überwachungs- und Triage-Oberfläche. Es stellt APIs für das Abrufen von Zielgruppen, Zielen, Quellen, Identität und Profilauflösung als Klarsprachenantworten innerhalb Ihres KI-Assistenten bereit - ohne Abfragen zu schreiben oder durch Produktbildschirme zu navigieren. Es können keine Daten über den MCP-Server erstellt, geändert oder gelöscht werden.

>[!IMPORTANT]
>
>Alle Tools in der aktuellen Beta sind **schreibgeschützt**. Schreibvorgänge - einschließlich Erstellen, Aktivieren, Aktualisieren oder Löschen von Zielgruppen, Zielen oder Datenflüssen - werden nicht unterstützt.

## Anwendungsszenarien {#mcp-use-cases}

Der Real-Time CDP MCP-Server ist für die **Überwachung und Klassifizierung** ausgelegt. Da der Server mit IDs statt mit Namen arbeitet, beginnt ein typischer Workflow mit einer Liste - Bitten Sie Claude, Ihnen zu zeigen, was verfügbar ist, wählen Sie das gewünschte Element aus und stellen Sie dann anhand der zurückgegebenen ID Folgefragen.

| Ziel | Prompt-Beispiel |
| --- | --- |
| **Audiences auflisten** | „Listen Sie meine Zielgruppen in der Sandbox `prod` auf.“ |
| **Untersuchen einer bestimmten Zielgruppe** | „Zeigen Sie mir die Details und den Lebenszyklusstatus für die Zielgruppen-ID `abc123`.“ |
| **Diagnose eines Auswertungsfehlers** | „Zeigen Sie mir die neuesten Auswertungsaufträge, und markieren Sie etwaige Fehler.“ |
| **Exportvorgang überprüfen** | „Listen Sie die letzten Audience-Exportaufträge auf und zeigen Sie mir den Status der einzelnen Aufträge an.“ |
| **Zielgruppengröße schätzen** | „Schätzen Sie die Größe dieses PQL-Ausdrucks, bevor ich ihn speichere: `homeAddress.country = 'US'`.“ |
| **Ziel-Connector-Typen auflisten** | „Welche Ziel-Connector-Typen sind in meiner Sandbox verfügbar?“ |
| **Konfigurierte Zielkonten auflisten** | „Listen Sie meine Zielkonten und deren Verbindungsstatus auf.“ |
| **Zielflüsse auflisten** | „Listen Sie meine Zielaktivierungsflüsse auf und zeigen Sie an, welche aktiviert oder deaktiviert sind.“ |
| **Überprüfen eines Zielflusses** | „Anzeigen der vollständigen Konfiguration für die Ziel-Fluss-ID `xyz789`&quot; |
| **Konsistenz des Zielkontos überprüfen** | „Listen Sie meine Zielkonten auf und markieren Sie alle , die sich in einem Fehlerstatus befinden.“ |
| **Aktuelle Aktivierungsdurchgänge überwachen** | „Fluss anzeigen läuft in den letzten 24 Stunden und kennzeichnet Fehler.“ |
| **Fehlgeschlagenen Durchlauf untersuchen** | „Anzeigen des Ausführungsverlaufs für Fluss-ID `xyz789` und Zusammenfassen etwaiger Fehler.“ |
| **Quellflüsse auflisten** | „Auflisten der Aufnahme-Flüsse meiner Quelle und Anzeigen ihres aktuellen Status.“ |
| **Quellfluss überprüfen** | „Zeigen Sie mir die Konfiguration für die Quellfluss-ID `src456` - was wird aufgenommen und wo wird sie landen?“ |
| **Zustand des Aufnahmedurchgangs überprüfen** | „Aktuelle Ausführungsverläufe für Quellfluss-ID `src456` und Markierungsfehler anzeigen.“ |
| **Identity-Namespaces auflisten** | „Welche Identity-Namespaces werden in meiner Sandbox konfiguriert?“ |
| **Zusammenführungsrichtlinien auflisten** | „Listen Sie meine Zusammenführungsrichtlinien auf und zeigen Sie an, welche die Standardeinstellung ist.“ |
| **Organisations-ID suchen** | „Listen Sie die Adobe-Organisationen auf, auf die ich Zugriff habe.“ |

## Beta-Verfügbarkeit {#mcp-access}

Die Beta von [!DNL Real-Time CDP] MCP endet am 31. Januar 2027. Diese Verbindungsanweisungen gelten für Organisationen, die bereits Zugriff auf Beta haben.

Um mit [!DNL Real-Time CDP] weiter arbeiten zu können, lesen Sie die [Voraussetzungen für Mitarbeiter und Einrichtungsanweisungen](https://experienceleague.adobe.com/de/docs/coworker/content/ai-platforms){target="_blank"}.

## Voraussetzungen {#mcp-prerequisites}

Stellen Sie vor dem Verbinden des Real-Time CDP-MCP-Servers mit dem MCP-Client Folgendes sicher:

* Sie besitzen eine aktive Real-Time CDP-Lizenz.
* Sie haben bereits Zugriff auf die [!DNL Real-Time CDP] MCP-Beta (siehe [Beta-Verfügbarkeit](#mcp-access)).
* Sie haben Zugriff auf einen unterstützten MCP-Client wie [!DNL Claude], [!DNL ChatGPT], [!DNL Claude Code], [!DNL Codex], [!DNL Cursor] oder [!DNL VS Code].
* Sie haben Ihre Organisations-ID und den Namen der Sandbox, die Sie abfragen möchten.
* Sie verfügen in Adobe Experience Platform über die erforderlichen Berechtigungen zum Anzeigen von Zielgruppen, Zielen und Flow Service-Entitäten.

## Real-Time CDP MCP-Server verbinden {#mcp-connect}

Der Real-Time CDP MCP-Server-Endpunkt ist:

```
https://rtcdp-mcp.adobe.io/mcp
```

Der Server verwendet einen **Remote-HTTP (Streamable HTTP)-Transport** mit einem **Browser-basierten Adobe-Anmeldefluss**. In jedem Client ist das Setup-Muster gleich:

1. Server-URL hinzufügen: `https://rtcdp-mcp.adobe.io/mcp`
2. Speichern oder aktivieren Sie die Verbindung.
3. Schließen Sie die **Browser-basierte Adobe-Anmeldung** ab, wenn der Client zum ersten Mal ein Tool aufruft.
4. Geben Sie `imsOrgId` und `sandboxName` zu Beginn jeder Sitzung an.

### Allgemeine JSON-Konfiguration {#mcp-connect-json}

Für Clients, die eine JSON-basierte MCP-Server-Konfiguration akzeptieren - wie Claude Desktop (`claude_desktop_config.json`), VS Code oder jeder Client, der eine `mcp.json`-Datei liest - verwenden Sie eines der folgenden Formate, je nachdem, ob Ihr Client natives Remote-HTTP unterstützt oder eine lokale Brücke benötigt:

**Über `mcp-remote` Bridge (Claude Desktop und andere Clients, die eine lokale Bridge benötigen)**

```json
{
  "mcpServers": {
    "rtcdp": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://rtcdp-mcp.adobe.io/mcp"
      ]
    }
  }
}
```

**Natives Remote-HTTP (Clients, die es direkt unterstützen)**

```json
{
  "mcpServers": {
    "rtcdp": {
      "url": "https://rtcdp-mcp.adobe.io/mcp",
      "transport": "http"
    }
  }
}
```

>[!NOTE]
>
>In der Konfiguration sind keine API-Schlüssel, Bearer-Token oder zusätzlichen Header erforderlich. Die Authentifizierung wird bei der ersten Verwendung vollständig über den Browser-basierten Adobe-Anmeldefluss durchgeführt.

### Installieren in benutzeroberflächenbasierten Clients {#mcp-connect-ui}

#### Claude

Fügen Sie für `claude.ai` und Claude Desktop den Real-Time CDP-MCP-Server als **benutzerdefinierten Connector** mithilfe der Server-URL `https://rtcdp-mcp.adobe.io/mcp` hinzu.

* **Individuelle Pläne** — Navigieren Sie in Claude zu **Anpassen → Connectoren**, wählen Sie **Connector hinzufügen** aus und geben Sie die Server-URL ein.
* **Team- und Unternehmenspläne** - Ein **Arbeitsbereichsinhaber** oder **Primärer Eigentümer** fügt den Connector unter **Organisationseinstellungen → Connectoren** hinzu. Nach dem Hinzufügen aktiviert jeder Benutzer sie in seinen eigenen Claude-Einstellungen.

Nachdem der Connector hinzugefügt wurde, aktivieren Sie ihn in einer Konversation und schließen Sie die Adobe-Browser-Anmeldung bei der ersten Verwendung ab. Claude erkennt den Adobe-Autorisierungsserver automatisch - es ist keine Client-ID oder kein Client-Geheimnis erforderlich.

#### ChatGPT

Fügen Sie in [!DNL ChatGPT] den Real-Time CDP-MCP-Server als **benutzerdefinierten Connector hinzu**:

1. Navigieren Sie zu **Einstellungen → Connectoren** (oder **Einstellungen → Apps und Connectoren**, je nach Plan).
2. Select **Connector hinzufügen** und `https://rtcdp-mcp.adobe.io/mcp` als Server-URL eingeben.
3. Speichern Sie den Connector. Abhängig von Ihrem [!DNL ChatGPT]-Plan kann dieser Schritt die Genehmigung des **Entwicklermodus** oder des Arbeitsbereich-Administrators erfordern.
4. Sobald der Connector aktiviert ist, authentifizieren Sie sich über die Adobe-Browser-Anmeldung, wenn Sie bei der ersten Verwendung dazu aufgefordert werden.

#### Cursor

Fügen Sie in Cursor den Real-Time CDP MCP-Server als Remote-MCP-Server hinzu:

1. Öffnen Sie **Einstellungen → MCP**.
2. Select **Neuen Server hinzufügen** und `https://rtcdp-mcp.adobe.io/mcp` als Server-URL eingeben.
3. Select **Verbinden** mit dem Trigger, um die browserbasierte Anmeldung bei Adobe durchzuführen und sich zu authentifizieren.

Sobald die Verbindung hergestellt ist, sind die Real-Time CDP-Tools im Cursor-Composer- und Agenten-Modus verfügbar.

#### Andere benutzeroberflächenbasierte Clients

Fügen Sie für Clients wie VS Code oder andere Desktop- und Web-Anwendungen mit Remote-MCP-Unterstützung den Real-Time CDP MCP-Server als **Remote-HTTP**-Server mit `https://rtcdp-mcp.adobe.io/mcp` hinzu. Wenn der Client optionale Kopfzeilen oder Bearer-Token unterstützt, lassen Sie diese leer - die Authentifizierung wird bei der ersten Verwendung über den browserbasierten Adobe-Anmeldefluss durchgeführt.

### Installation in technischen Clients {#mcp-connect-technical}

#### Claude Code

Fügen Sie den Server vom Terminal aus hinzu:

```bash
claude mcp add --transport http rtcdp https://rtcdp-mcp.adobe.io/mcp
```

Starten Sie dann Claude Code und führen Sie Folgendes aus:

```text
/mcp
```

Select verwendet den `rtcdp`-Server und schließt den Adobe-Anmeldefluss in Ihrem Browser ab. Wenn Sie den Server bereits in `claude.ai` hinzugefügt haben, wird er möglicherweise automatisch im Claude-Code angezeigt, wenn beide bei demselben Konto angemeldet sind.

#### Codex

Fügen Sie den Server vom Terminal aus hinzu:

```bash
codex mcp add rtcdp --url https://rtcdp-mcp.adobe.io/mcp
```

Server authentifizieren:

```bash
codex mcp login rtcdp
```

Überprüfen Sie die Konfiguration:

```bash
codex mcp list
```

Sie können den Server auch direkt zu `~/.codex/config.toml` hinzufügen:

```toml
[mcp_servers.rtcdp]
url = "https://rtcdp-mcp.adobe.io/mcp"
```

### Erforderliche Anfrageparameter {#mcp-connect-params}

Jeder Tool-Aufruf erfordert zwei Parameter, die die Anfrage an Ihren Adobe Experience Platform-Mandanten ausrichten:

* `imsOrgId` - Ihre Organisations-ID, der Kopfzeile `x-gw-ims-org-id` bei nachgelagerten Experience Platform-API-Aufrufen zugeordnet.
* `sandboxName` - Der Experience Platform-Sandbox-Name, der der Kopfzeile `x-sandbox-name` zugeordnet ist.

Stellen Sie diese zu Beginn jeder Sitzung bereit. Beispiel:

> „Verwenden Sie Organisation `1234ABCD@AdobeOrg` und Sandbox `prod` für diese Sitzung.“

Wenn Sie Ihre Organisations-ID nicht kennen, bitten Sie Ihren KI-Assistenten, `search_organizations` anzurufen. Daraufhin wird jede Organisation zurückgegeben, auf die Ihre Adobe-Anmeldeinformationen zugreifen können.

## Bekannte Einschränkungen (Beta) {#mcp-limitations}

Die folgenden Einschränkungen gelten für die aktuelle Beta-Version des MCP-Servers [!DNL Adobe Real-Time CDP]:

| Einschränkung | Beschreibung | Problemumgehung |
| --- | --- | --- |
| **Schreibgeschützte Oberfläche** | Der MCP-Server stellt nur APIs zum Abrufen bereit. Zielgruppen, Ziele oder Datenflüsse können nicht erstellt, aktualisiert, aktiviert oder gelöscht werden. | Verwenden Sie die Real-Time CDP-Benutzeroberfläche oder die Experience Platform-REST-APIs für Schreibvorgänge. |
| **Keine Interaktion oder Versandmetriken** | Der MCP-Server gibt keine nachgelagerten Versandstatistiken, Interaktions- oder Konversionsmetriken von Zielplattformen zurück. | Verwenden Sie die eigenen Berichte der Zielplattform, Customer Journey Analytics MCP oder Adobe Analytics MCP für Interaktions- und Konversionsdaten. |
| **Segmentabfrage muss extern erstellt werden** | Für `Preview Audience Membership` ist ein gültiger PQL- oder SDD-Ausdruck als Eingabe erforderlich. Der MCP-Server erstellt die Abfrage nicht für Sie. | Erstellen Sie den PQL/SDD-Ausdruck in der Segment Builder-Benutzeroberfläche oder über die Segmentierungs-Service-API und fügen Sie ihn dann in die MCP-Eingabeaufforderung ein. |
| **Paginierung über Fortsetzungs-Token** | Listen-Tools geben paginierte Ergebnisse zurück. Für die vollständige Auflistung über sehr große Sandboxes müssen `continuationToken` Aufrufe verkettet werden. | Engen Sie Abfragen mithilfe von Filtern (Name, Status, Verbindungsspezifikation, Zeitraum) ein, anstatt die vollständige Liste aufzuzählen. |
| **Die Filterung des Aktivierungsdurchgangs ist nur zeitbasiert** | `Inspect Activation Runs` unterstützt das Filtern nach Status und Abschlusszeitstempel (Epoche ms UTC), aber nicht direkt nach Fehlertyp oder Zielplattform. | Filtern Sie nach `flowId` zuerst (bezogen von `List Configured Destinations`), damit der Umfang zu einem bestimmten Ziel ausgeführt wird. |
| **Organisations-ID erforderlich beim Sitzungsstart** | Für jeden Tool-Aufruf (außer `search_organizations`) sind `imsOrgId` und `sandboxName` als explizite Parameter erforderlich. Wenn diese nicht angegeben werden, schlagen Tool-Aufrufe fehl. | Sagen Sie am Anfang jeder Sitzung Ihrem KI-Assistenten: „Verwenden Sie die Organisation `<YOUR_ORG_ID>` und Sandbox `<SANDBOX_NAME>` für diese Sitzung.“ Wenn Sie Ihre Organisations-ID nicht kennen, rufen Sie zuerst `search_organizations` auf. Es werden die Organisationen zurückgegeben, auf die Ihre Anmeldeinformationen zugreifen können. |

## Häufig gestellte Fragen {#mcp-faq}

+++Welche MCP-Clients werden unterstützt?

Der Real-Time CDP-MCP-Server funktioniert mit jedem Client, der Remote-MCP-Server oder benutzerdefinierte Connectoren unterstützt - einschließlich [!DNL Claude], [!DNL ChatGPT], [!DNL Claude Code], [!DNL Codex], [!DNL Cursor] und [!DNL VS Code]. Der Einrichtungsfluss hängt vom Client ab: Benutzeroberflächenbasierte Clients fügen den Server normalerweise über ein Einstellungen- oder Connectoren-Bedienfeld hinzu, während technische Clients wie Claude Code und Codex ihn über die Befehlszeile oder Konfigurationsdateien hinzufügen können.
+++

+++Wie erhalte ich Zugriff?

Verwenden Sie [Adobe CX Enterprise Coworker für KI-Plattformen](https://experienceleague.adobe.com/de/docs/coworker/content/ai-platforms){target="_blank"}, um mit [!DNL Real-Time CDP] weiter zu arbeiten. Überprüfen Sie die Voraussetzungen und Setup-Anweisungen. Das MCP Beta endet am 31. Januar 2027.
+++

+++Wie funktioniert die Authentifizierung?

Die Authentifizierung erfolgt über eine **Browser-basierte Anmeldung**. Wenn Ihr MCP-Client zum ersten Mal ein Tool aufruft, wird Ihr Standardbrowser auf einer Adobe-Anmeldeseite geöffnet. Nachdem Sie sich authentifiziert und den Client autorisiert haben, wird die Sitzung eingerichtet und die nachfolgenden Tool-Aufrufe verwenden sie erneut. In Ihrer Client-Konfiguration müssen keine API-Schlüssel oder langlebigen Anmeldedaten gespeichert werden.
+++

+++Auf welche Real-Time CDP-Objekte kann ich über MCP zugreifen?

Sie können auf Zielgruppen, Zieltypen, konfigurierte Zielkonten, Zieldatenflüsse, Quell- und Zielverbindungen und den Ausführungsverlauf der Aktivierung zugreifen. Vorgänge sind schreibgeschützt (rufen APIs ab); Schreibvorgänge werden in der aktuellen Version nicht unterstützt.
+++

+++Benötige ich Entwicklerzugriff, um den Real-Time CDP MCP-Server zu verwenden?

Nein. Der MCP-Server ist sowohl für Marketing- als auch für technische Personas konzipiert. Marketing-Experten können mit ihr über natürliche Spracheingaben in jedem unterstützten MCP-Client interagieren, während Dateningenieure und Entwickler sie in Entwickler-Tools verwenden können, die MCP unterstützen.
+++
