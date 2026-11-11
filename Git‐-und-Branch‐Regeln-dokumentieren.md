# Stundenplan-Backend
Für Stundenplanprojekt

## Git- und Branch-Regeln

### Branch-Regeln

- main enthält den freigegebenen Projektstand.
- Für jede User Story wird ein eigener Branch erstellt.
- Branch-Namen enthalten die Nummer und eine kurze Beschreibung der User Story.
- Änderungen werden über Pull Requests in main übernommen.

### Branch-Namenskonvention

Jeder Branch enthält die GitHub-Issue-Nummer und eine kurze Beschreibung der User Story.

Format:
`Issue Nummer-kurze-beschreibung`

**Beispiel:**

`213-klare-anleitung-fuer-die-entwicklungsumgebung`

### Wichtige Git-Befehle

| Befehl | Beschreibung |
|---|---|
| `git clone URL` | Repository von GitHub herunterladen |
| `git status` | Aktuelle Änderungen anzeigen |
| `git switch main` | Zum Hauptbranch wechseln |
| `git pull origin main` | Aktuelle Änderungen von main herunterladen |
| `git switch -c BRANCHNAME` | Neuen Branch erstellen |
| `git add DATEINAME` | Datei für einen Commit vormerken |
| `git commit -m "Nachricht"` | Änderungen lokal speichern |
| `git push` | Commits auf GitHub hochladen |

### Commit-Regeln

- Jeder Commit hat eine verständliche Nachricht im Format 
`<typ>: <Beschreibung> (#<issue-nummer>)` 
(z. B. `docs: Git- und Branch-Regeln dokumentieren (#121)`).
- Ein Commit enthält zusammengehörige Änderungen.
- Änderungen werden auf dem eigenen User-Story- bzw. Feature-Branch vorgenommen.

**Gebräuchliche Typen:**
- feat (neue Funktionalität),
- fix (Fehlerbehebung),
- style (rein optische/gestalterische Änderung ohne Funktionsänderung),
- test,
- docs,
- refactor.


### Pull-Request-Regeln

- Nach Abschluss der Arbeit wird ein Pull Request vom Feature-Branch nach main erstellt.
- In der Beschreibung des Pull Requests wird durch ein Closing Keyword 
(`Closes`, `Fixes` oder `Resolves`, gefolgt von der Issue-Nummer)
(z.B. `Closes #121`) 
eine  Verknüpfung zum Issue hergestellt, damit dieses nach dem Merge automatisch schließt.
- Die Änderungen werden vor dem Merge überprüft.
- Der Merge erfolgt als normaler Merge-Commit (ohne Squash oder Rebase), damit die einzelnen Commit-Historien erhalten bleiben.