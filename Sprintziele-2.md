2.Sprintziel:
Die Datenbank für unsere Studienplaner-Anwendung einrichten, beide Studienordnungen hinterlegen und die Anmeldung ermöglichen.

1. Datenbank einrichten
- Eine PostgreSQL-Datenbank erstellen

2. Studienordnungen hinterlegen
- Die Studien- und Prüfungsordnungen (StuPO) von 2024 und 2014 in der Datenbank speichern
- Für beide Studienordnungen erfassen, welche Module dazugehören  und welche Voraussetzungen gelten
3. Registrierung und Anmeldung ermöglichen
- Nutzer ermöglichen, ein Konto zu erstellen und sich anzumelden
- Bei der Anmeldung ein digitales Zugangstoken (JWT) ausstellen
- Über Rollen festlegen, wer welche Funktionen nutzen darf
4. Den passenden Modulkatalog bereitstellen
- Den Modulkatalog über die API abrufbar machen
- Je nach Studienordnung die passenden Module zurückgeben
5. Konten für Professor anlegen
- Admins ermöglichen, Konten für Professor zu erstellen
- Ein Passwort für die erste Anmeldung vergeben


Erwartetes Ergebnis:
Die Anwendung ist mit der Datenbank verbunden und kann für beide Studienordnungen den passenden Modulkatalog liefern. Nutzer können sich registrieren und anmelden. Admins können Konten für Professor mit einem Passwort für die erste Anmeldung anlegen.