## 1. Ziel

Diese Anleitung beschreibt, wie alle Projektbeteiligten die Entwicklungsumgebung für das Stundenplan-Projekt lokal einrichten können.

Ziel ist es, sicherzustellen, dass alle Teammitglieder das Backend und Frontend herunterladen, in ihrer Entwicklungsumgebung öffnen und erfolgreich starten können.

## 2. Voraussetzungen

Für die lokale Entwicklung werden folgende Programme benötigt:

- **Git:** Zum Herunterladen und Aktualisieren der Repositories.
- **Java JDK:** Für das Spring-Boot-Backend (Version gemäß `pom.xml`).
- **Node.js und npm:** Für das Angular-Frontend (kompatible Versionen).
- **Visual Studio Code oder IntelliJ IDEA:** Als Entwicklungsumgebung.

Die benötigten Programme müssen auf dem jeweiligen Computer installiert sein.

## 3. Projekt lokal einrichten

Das Stundenplan-Projekt besteht aus zwei getrennten GitHub-Repositories:

**Backend (Spring Boot):**

https://github.com/Nikkole09/Stundenplan-Backend

**Frontend (Angular):**

https://github.com/Nikkole09/Stundenplan-Frontend

### Schritt 1: Projekt herunterladen

Einen Projektordner auf dem Computer erstellen und im Terminal öffnen.

Anschließend beide Repositories klonen:

`git clone https://github.com/Nikkole09/Stundenplan-Backend.git`

`git clone https://github.com/Nikkole09/Stundenplan-Frontend.git`

### Schritt 2: Projekt in der Entwicklungsumgebung öffnen

Den Projektordner in Visual Studio Code öffnen.

Darin befinden sich die beiden Ordner:

- `Stundenplan-Backend`
- `Stundenplan-Frontend`

### Schritt 3: Backend starten

Im Terminal in den Ordner `Stundenplan-Backend` wechseln.

Unter Windows das Backend starten:

`./mvnw.cmd spring-boot:run`

Bei erfolgreichem Start läuft Spring Boot standardmäßig auf Port 8080, sofern kein anderer Port konfiguriert wurde.

### Schritt 4: Frontend starten

Ein zweites Terminal öffnen und in den Ordner `Stundenplan-Frontend` wechseln.

Abhängigkeiten installieren:

`npm install`

Angular starten:

`npx ng serve`

Nach erfolgreichem Start ist das Frontend normalerweise unter folgender Adresse erreichbar:

http://localhost:4200/

## 4. Weiterführende Dokumentation

Die ausführlichen Startanleitungen befinden sich in den jeweiligen README-Dateien.

**Backend:** [[README.md – Spring Boot](https://github.com/Nikkole09/Stundenplan-Backend/blob/US-1.3-klare-anleitung-fuer-die-entwicklungsumgebung/README.md)](https://github.com/Nikkole09/Stundenplan-Backend/blob/US-1.3-klare-anleitung-fuer-die-entwicklungsumgebung/README.md)

**Frontend:** [[README.md – Angular](https://github.com/Nikkole09/Stundenplan-Frontend/blob/US-1.3-klare-anleitung-fuer-die-entwicklungsumgebung/README.md)](https://github.com/Nikkole09/Stundenplan-Frontend/blob/US-1.3-klare-anleitung-fuer-die-entwicklungsumgebung/README.md)

## 5. Überprüfung der lokalen Einrichtung

Alle Projektbeteiligten sollen überprüfen, ob die lokale Entwicklungsumgebung funktioniert.

Folgende Punkte werden geprüft:

- Beide Repositories wurden erfolgreich heruntergeladen.
- Backend und Frontend lassen sich in der Entwicklungsumgebung öffnen.
- Das Spring-Boot-Backend startet ohne Fehler.
- Der Angular-Entwicklungsserver startet erfolgreich.
- Das Frontend lässt sich im Browser öffnen.
- Eventuell auftretende Probleme werden gemeinsam besprochen und behoben.

## 6. Zusammenarbeit im Team

Die Einrichtung wird den Projektbeteiligten gemeinsam erklärt.

Alle Teammitglieder erhalten die Möglichkeit, Backend und Frontend auf ihrem eigenen Computer einzurichten und zu starten.

Falls bei der Einrichtung Probleme auftreten, werden diese dokumentiert und gemeinsam geklärt.

Die erfolgreiche Einrichtung wird anschließend im zugehörigen GitHub-Task festgehalten.