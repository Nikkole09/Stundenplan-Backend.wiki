## 1. Zweck des Datenmodells

Das Datenmodell speichert:

- die offiziellen Studienordnungen StuPO 2024 und StuPO 2014
- die Module der Studienordnungen
- die einzelnen Modulteile
- die Modulvoraussetzungen
- Benutzerkonten
- den persönlichen Fortschritt
- persönliche Semesterpläne
- erlaubte Wahlpflichtoptionen
- persönliche Wahlpflichtauswahlen

## 2. Bedeutung der Abkürzungen

- `1` = genau eine
- `C` = keine oder genau eine
- `N` = mindestens eine oder mehrere
- `NC` = keine, eine oder mehrere
- `PK` = Primärschlüssel
- `FK` = Fremdschlüssel
- `UK` = UNIQUE-Schlüssel

---

# 3. Relationales Schema

## STUDIENORDNUNG

```text
STUDIENORDNUNG(
    id PK,
    kennung UK,
    name,
    standardsemester,
    gesamt_ects
)
```

Die Tabelle speichert eine Studienordnung, zum Beispiel die StuPO 2024
oder die StuPO 2014.

---

## BENUTZERKONTO

```text
BENUTZERKONTO(
    id PK,
    name,
    email UK,
    password_hash,
    rolle,
    studienordnung_id FK -> STUDIENORDNUNG(id),
    aktiv,
    passwort_aendern_pflicht
)
```

`studienordnung_id` ist optional. Ein Benutzerkonto kann also zunächst
ohne Studienordnung gespeichert werden.

---

## MODUL

```text
MODUL(
    id PK,
    studienordnung_id FK -> STUDIENORDNUNG(id),
    nummer,
    name,
    semester,
    modul_typ,
    ects,
    UNIQUE(studienordnung_id, nummer)
)
```

Die Kombination aus `studienordnung_id` und `nummer` ist eindeutig.

Das bedeutet:

- Die Modulnummer `B34` darf in mehreren Studienordnungen vorkommen.
- In derselben Studienordnung darf `B34` aber nicht doppelt vorkommen.

---

## MODUL_TEIL

```text
MODUL_TEIL(
    id PK,
    modul_id FK -> MODUL(id),
    nummer,
    name,
    form,
    sws,
    UNIQUE(modul_id, nummer)
)
```

Die Kombination aus `modul_id` und `nummer` ist eindeutig.

Ein Modulteil mit derselben Nummer darf also nicht zweimal im selben
Modul vorkommen.

---

## MODUL_VORAUSSETZUNG

```text
MODUL_VORAUSSETZUNG(
    modul_id PK, FK -> MODUL(id),
    vorausgesetztes_modul_id PK, FK -> MODUL(id),
    voraussetzung_typ
)
```

`voraussetzung_typ` speichert:

```text
NV = notwendige Voraussetzung
EV = empfohlene Voraussetzung
```

---

## FORTSCHRITT

```text
FORTSCHRITT(
    benutzer_id PK, FK -> BENUTZERKONTO(id),
    modul_id PK, FK -> MODUL(id),
    status,
    note
)
```

Der Primärschlüssel besteht aus:

```text
(benutzer_id, modul_id)
```

Dadurch kann ein Benutzer dasselbe Modul nicht doppelt im Fortschritt
speichern.

---

## SEMESTERPLAN_EINTRAG

```text
SEMESTERPLAN_EINTRAG(
    benutzer_id PK, FK -> BENUTZERKONTO(id),
    modul_id PK, FK -> MODUL(id),
    semester_nr
)
```

Der Primärschlüssel besteht aus:

```text
(benutzer_id, modul_id)
```

Dadurch kann ein Benutzer dasselbe Modul nicht doppelt im Semesterplan
speichern.

---

## WAHLPFLICHT_OPTION

```text
WAHLPFLICHT_OPTION(
    slot_modul_id PK, FK -> MODUL(id),
    wahl_modul_id PK, FK -> MODUL(id)
)
```

Die Tabelle speichert erlaubte Kombinationen aus:

- einem Wahlpflicht-Slot
- einem erlaubten Wahlmodul

Beispiel:

```text
B41 erlaubt WP3.
```

---

## WAHLPFLICHT_AUSWAHL

```text
WAHLPFLICHT_AUSWAHL(
    benutzer_id PK, FK -> BENUTZERKONTO(id),
    slot_modul_id PK, FK -> MODUL(id),
    wahl_modul_id FK -> MODUL(id),
    (slot_modul_id, wahl_modul_id)
        FK -> WAHLPFLICHT_OPTION(
            slot_modul_id,
            wahl_modul_id
        )
)
```

Der zusammengesetzte Fremdschlüssel stellt sicher, dass nur eine
vorher erlaubte Wahlpflichtkombination ausgewählt werden kann.

---

# 4. Beziehungserklärungen

## 4.1 STUDIENORDNUNG — MODUL

### Kardinalität: 1 : N

Jede offizielle Studienordnung enthält:

- mindestens ein Modul oder
- mehrere Module.

Jedes Modul gehört genau zu einer Studienordnung.

### Sinn der Beziehung

Dadurch bleiben die Module der StuPO 2024 und der StuPO 2014 getrennt.

### Fremdschlüssel

```text
MODUL.studienordnung_id
    -> STUDIENORDNUNG.id
```

---

## 4.2 STUDIENORDNUNG — BENUTZERKONTO

### Kardinalität: NC : C

Eine Studienordnung kann:

- keinem Benutzerkonto,
- einem Benutzerkonto oder
- mehreren Benutzerkonten

zugeordnet sein.

Ein Benutzerkonto gehört entweder:

- zu keiner Studienordnung oder
- genau zu einer Studienordnung.

### Sinn der Beziehung

Das System kann speichern, nach welcher Studienordnung ein Benutzer
studiert. Die Zuordnung ist am Anfang optional.

### Fremdschlüssel

```text
BENUTZERKONTO.studienordnung_id
    -> STUDIENORDNUNG.id
```

---

## 4.3 MODUL — MODUL_TEIL

### Kardinalität: NC : 1

Ein Modul kann:

- keinen Modulteil,
- einen Modulteil oder
- mehrere Modulteile

besitzen.

Jeder Modulteil gehört genau zu einem Modul.

### Sinn der Beziehung

Ein Modul kann in einzelne Inhalte aufgeteilt werden.

Beispiel:

```text
B34
├── B34.1
└── B34.2
```

### Fremdschlüssel

```text
MODUL_TEIL.modul_id
    -> MODUL.id
```

---

## 4.4 BENUTZERKONTO — FORTSCHRITT

### Kardinalität: NC : 1

Ein Benutzerkonto kann:

- keinen Fortschritt,
- einen Fortschritt oder
- mehrere Fortschritte

haben.

Jeder Fortschritt gehört genau zu einem Benutzerkonto.

### Sinn der Beziehung

Der persönliche Lern- oder Prüfungsstatus eines Benutzers wird gespeichert.

Beispiel:

```text
Benutzer 7 hat das Modul B11 bestanden.
```

### Fremdschlüssel

```text
FORTSCHRITT.benutzer_id
    -> BENUTZERKONTO.id
```

---

## 4.5 MODUL — FORTSCHRITT

### Kardinalität: NC : 1

Ein Modul kann bei:

- keinem Benutzer,
- einem Benutzer oder
- mehreren Benutzern

im Fortschritt vorkommen.

Jeder Fortschritt bezieht sich genau auf ein Modul.

### Sinn der Beziehung

Viele Studierende können dasselbe Modul bearbeiten. Jeder Fortschritt
gehört aber genau zu einem Modul.

### Fremdschlüssel

```text
FORTSCHRITT.modul_id
    -> MODUL.id
```

---

## 4.6 BENUTZERKONTO — SEMESTERPLAN_EINTRAG

### Kardinalität: NC : 1

Ein Benutzerkonto kann:

- keinen Semesterplan-Eintrag,
- einen Semesterplan-Eintrag oder
- mehrere Semesterplan-Einträge

haben.

Jeder Semesterplan-Eintrag gehört genau zu einem Benutzerkonto.

### Sinn der Beziehung

Jeder Benutzer kann seinen eigenen persönlichen Semesterplan erstellen.

### Fremdschlüssel

```text
SEMESTERPLAN_EINTRAG.benutzer_id
    -> BENUTZERKONTO.id
```

---

## 4.7 MODUL — SEMESTERPLAN_EINTRAG

### Kardinalität: NC : 1

Ein Modul kann in:

- keinem Semesterplan,
- einem Semesterplan oder
- mehreren Semesterplänen

vorkommen.

Jeder Semesterplan-Eintrag bezieht sich genau auf ein Modul.

### Sinn der Beziehung

Dasselbe Modul kann von vielen Studierenden individuell geplant werden.

### Fremdschlüssel

```text
SEMESTERPLAN_EINTRAG.modul_id
    -> MODUL.id
```

---

## 4.8 MODUL — MODUL_VORAUSSETZUNG

### Kardinalität je Rolle: NC : 1

Ein Modul kann als abhängiges Modul in:

- keiner Voraussetzung,
- einer Voraussetzung oder
- mehreren Voraussetzungen

vorkommen.

Ein Modul kann als vorausgesetztes Modul ebenfalls in:

- keiner Voraussetzung,
- einer Voraussetzung oder
- mehreren Voraussetzungen

vorkommen.

Jede Zeile verbindet genau zwei Module:

- das Modul, das eine Voraussetzung benötigt
- das Modul, das die Voraussetzung ist

### Sinn der Beziehung

Die Tabelle speichert die Voraussetzungen zwischen Modulen.

Beispiel:

```text
B21 benötigt B11.
```

### Fremdschlüssel

```text
MODUL_VORAUSSETZUNG.modul_id
    -> MODUL.id

MODUL_VORAUSSETZUNG.vorausgesetztes_modul_id
    -> MODUL.id
```

---

## 4.9 MODUL — WAHLPFLICHT_OPTION

### Kardinalität je Rolle: NC : 1

Ein Modul kann als Slot-Modul in:

- keiner Wahlpflichtoption,
- einer Wahlpflichtoption oder
- mehreren Wahlpflichtoptionen

vorkommen.

Ein Modul kann als Wahl-Modul ebenfalls in:

- keiner Wahlpflichtoption,
- einer Wahlpflichtoption oder
- mehreren Wahlpflichtoptionen

vorkommen.

Jede Wahlpflichtoption verweist genau auf:

- einen Wahlpflicht-Slot
- ein erlaubtes Wahlmodul

### Sinn der Beziehung

Die Tabelle speichert, welche Wahlmodule für einen bestimmten
Wahlpflicht-Slot erlaubt sind.

Beispiel:

```text
B41 erlaubt WP3.
```

### Fremdschlüssel

```text
WAHLPFLICHT_OPTION.slot_modul_id
    -> MODUL.id

WAHLPFLICHT_OPTION.wahl_modul_id
    -> MODUL.id
```

---

## 4.10 BENUTZERKONTO — WAHLPFLICHT_AUSWAHL

### Kardinalität: NC : 1

Ein Benutzerkonto kann:

- keine Wahlpflichtauswahl,
- eine Wahlpflichtauswahl oder
- mehrere Wahlpflichtauswahlen

haben.

Jede Wahlpflichtauswahl gehört genau zu einem Benutzerkonto.

### Sinn der Beziehung

Die persönliche Wahl eines Benutzers wird gespeichert.

Beispiel:

```text
Benutzer 7 wählt WP3.
```

### Fremdschlüssel

```text
WAHLPFLICHT_AUSWAHL.benutzer_id
    -> BENUTZERKONTO.id
```

---

## 4.11 MODUL — WAHLPFLICHT_AUSWAHL

### Kardinalität je Rolle: NC : 1

Ein Modul kann als Slot-Modul in:

- keiner Auswahl,
- einer Auswahl oder
- mehreren Auswahlen

vorkommen.

Ein Modul kann als gewähltes Modul in:

- keiner Auswahl,
- einer Auswahl oder
- mehreren Auswahlen

vorkommen.

Jede Auswahl verweist genau auf:

- einen Wahlpflicht-Slot
- ein gewähltes Modul

### Sinn der Beziehung

Die Tabelle speichert, welches Modul ein Benutzer für einen bestimmten
Wahlpflicht-Slot ausgewählt hat.

Beispiel:

```text
Benutzer 7 wählt WP3 für den Slot B41.
```

### Fremdschlüssel

```text
WAHLPFLICHT_AUSWAHL.slot_modul_id
    -> MODUL.id

WAHLPFLICHT_AUSWAHL.wahl_modul_id
    -> MODUL.id
```

---

## 4.12 WAHLPFLICHT_OPTION — WAHLPFLICHT_AUSWAHL

### Kardinalität: NC : 1

Eine Wahlpflichtoption kann von:

- keinem Benutzer,
- einem Benutzer oder
- mehreren Benutzern

ausgewählt werden.

Jede Wahlpflichtauswahl muss genau auf eine erlaubte
Wahlpflichtoption zeigen.

### Sinn der Beziehung

Ein Benutzer darf keine beliebige Kombination speichern. Nur eine
Kombination, die vorher in `WAHLPFLICHT_OPTION` gespeichert wurde, ist
gültig.

### Zusammengesetzter Fremdschlüssel

```text
(
    WAHLPFLICHT_AUSWAHL.slot_modul_id,
    WAHLPFLICHT_AUSWAHL.wahl_modul_id
)
->
(
    WAHLPFLICHT_OPTION.slot_modul_id,
    WAHLPFLICHT_OPTION.wahl_modul_id
)
```

---

# 5. Integritätsregeln

- `STUDIENORDNUNG.kennung` ist eindeutig.
- `BENUTZERKONTO.email` ist eindeutig.
- `(studienordnung_id, nummer)` ist bei `MODUL` eindeutig.
- `(modul_id, nummer)` ist bei `MODUL_TEIL` eindeutig.
- Zusammengesetzte Primärschlüssel verhindern doppelte Fortschritte.
- Zusammengesetzte Primärschlüssel verhindern doppelte Semesterplan-Einträge.
- Zusammengesetzte Primärschlüssel verhindern doppelte Wahlpflichtauswahlen.
- Fremdschlüssel verhindern Verweise auf nicht vorhandene Datensätze.
- Der zusammengesetzte Fremdschlüssel verhindert ungültige
  Wahlpflichtkombinationen.
- `Rolle`, `FortschrittStatus` und `VoraussetzungTyp` sind Enums.
- Die Enums werden als Textwerte gespeichert und sind keine eigenen Tabellen.

# 6. Kurzfazit

Das Datenmodell speichert sowohl die offiziellen Studiendaten als auch
die persönlichen Daten der Studierenden.

Die wichtigsten Beziehungen sind:

```text
STUDIENORDNUNG enthält MODUL

MODUL besteht aus MODUL_TEIL

MODUL kann MODUL_VORAUSSETZUNGEN besitzen

BENUTZERKONTO hat FORTSCHRITT

BENUTZERKONTO erstellt einen SEMESTERPLAN

BENUTZERKONTO trifft WAHLPFLICHT_AUSWAHL

WAHLPFLICHT_OPTION bestimmt erlaubte Wahlmöglichkeiten
```

Damit werden Studienordnungen, Module, Voraussetzungen und persönliche
Studienpläne sauber und konsistent in PostgreSQL gespeichert.

---
# 7. Beispielhafte Datenbankeinträge

Die folgende Abbildung zeigt beispielhafte Datensätze aus den wichtigsten
Tabellen des Datenbankschemas.

Die dargestellten Datensätze dienen nur zur Veranschaulichung der
Tabellenstruktur und der Beziehungen zwischen den Tabellen.

<img width="1536" height="1024" alt="Datenbankschema" src="https://github.com/user-attachments/assets/f56e13fb-19ab-41b6-bcc0-f7f991963704" />

