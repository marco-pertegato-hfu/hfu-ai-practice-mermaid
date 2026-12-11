# Mermaid-Beispiele aus Abend 2

Hier findest du alle Mermaid-Diagramme aus dem Syntax-Teil des Kurses. Sie stehen in derselben Reihenfolge wie auf den Folien.

**So nutzt du die Beispiele:**

- Kopiere einen Codeblock in deine eigene Markdown-Datei. Der Block beginnt mit ```` ```mermaid ```` und endet mit ```` ``` ````.
- Ändere Text, Pfeile oder Richtung und schau dir die Vorschau an.
- Für schnelle Versuche eignet sich [mermaid.live](https://mermaid.live). Links steht der Code, rechts erscheint sofort das Bild.
- In VS Code brauchst du die Erweiterung «Markdown Preview Mermaid Support». GitHub zeigt die Diagramme direkt an.

---

## 1 Ein Mermaid-Diagramm in Markdown

Die erste Zeile nennt den Diagrammtyp (`flowchart`) und die Richtung (`LR`). `S[Ausweis scannen]` gibt dem Kasten eine ID (`S`) und ein Label (den Text im Kasten). Das Label schreibst du einmal, danach genügt die ID.

```mermaid
flowchart LR
    S[Ausweis scannen]
    S --> B[Ausleihe buchen]
```

---

## 2 Die Richtung steuert den Lesefluss

Dieselben drei Schritte einmal untereinander (`TB`) und einmal nebeneinander (`LR`). Abläufe stehen meist untereinander, Systeme oft nebeneinander.

```mermaid
flowchart TB
    S[Ausweis scannen] --> B[Buch scannen]
    B --> A[Ausleihe buchen]
```

```mermaid
flowchart LR
    S[Ausweis scannen] --> B[Buch scannen]
    B --> A[Ausleihe buchen]
```

| Richtung | Bedeutung |
| --- | --- |
| `TB` | von oben nach unten (`TD` geht im Flussdiagramm auch, im Zustandsdiagramm aber nicht) |
| `BT` | von unten nach oben |
| `LR` | von links nach rechts |
| `RL` | von rechts nach links |

---

## 3 Klammern im Text brauchen Anführungszeichen

Stehen im Text Klammern wie `( )`, `[ ]` oder `{ }`, setzt du den Text in Anführungszeichen. Sonst liest Mermaid die Klammer als Form. `<br/>` bricht die Zeile um. Mit ``"` … `"`` kannst du Text **fett** machen.

```mermaid
flowchart LR
    A["Buch einlegen (Exemplar E17)"] --> B[Exemplarnummer lesen<br/>und prüfen]
    B --> C["`Auf Wagen für **Reservierungen** legen`"]
```

---

## 4 Die Entscheidung im Flussdiagramm

Die Frage steht in geschweiften Klammern `{ }` und wird als Raute gezeichnet. Der Text am Pfeil steht zwischen senkrechten Strichen: `-->|Ja|`.

```mermaid
flowchart TB
    V{Buch verfügbar?}
    V -->|Ja| A[Ausleihe buchen]
    V -->|Nein| E[Ohne Ausleihe]
```

---

## 5 Start, Ende und Eingabe haben eigene Formen

Der ganze Ablauf am Rückgabeautomaten, vom Einlegen bis zum Ende.

```mermaid
flowchart TB
    S([Lea legt ein Buch ein]) --> L[/Exemplarnummer lesen/]
    L --> F{Buch reserviert?}
    F -->|Ja| R[Auf Wagen für Reservierungen legen]
    F -->|Nein| G[Auf Regalwagen legen]
    R --> E([Ende])
    G --> E
```

| Schreibweise | Form | Bedeutung |
| --- | --- | --- |
| `([ ])` | abgerundet | Start oder Ende |
| `[ ]` | Rechteck | Schritt |
| `[/ /]` | Parallelogramm | Eingabe oder Ausgabe |
| `{ }` | Raute | Entscheidung |

---

## 6 Weitere Formen im Flussdiagramm

Diese Formen brauchst du seltener. Sie stehen hier zum Nachschlagen.

```mermaid
flowchart TB
    Datenbank[(Datenbank)]
    Vordefiniert[[Vordefinierter Prozess]]
    Vorbereitung{{Vorbereitung}}
    Eingabe[/Eingabe oder Ausgabe/]
    Manuell[\Manuelle Operation/]
    Asymmetrisch>Asymmetrisch]
```

---

## 7 Rückgabe und Reparatur ändern den Buchzustand

Ein Zustandsdiagramm beginnt mit `stateDiagram-v2`.

- `state "Verfügbar" as V` gibt dem Zustand eine ID und ein Label. Das brauchst du, wenn der Name Leerzeichen hat.
- `[*]` ist der Startpunkt.
- Das Ereignis steht nach dem Doppelpunkt.
- Anders als im Flussdiagramm gibt es kein `A[Text]` und nur den Pfeil `-->`.
- Die Zeile mit «In Reparatur» steht absichtlich zuerst. So zeichnet Mermaid das Diagramm ohne Kreuzungen. Die Reihenfolge ändert nur das Bild, nicht die Bedeutung.

```mermaid
stateDiagram-v2
    direction TB
    state "In Reparatur" as R
    state "Verfügbar" as V
    state "Ausgeliehen" as A
    state "In Bearbeitung" as B
    state "Zur Abholung bereit" as Z
    [*] --> V
    V --> A : Ausleihe verbucht
    A --> B : Rückgabe verbucht
    B --> V : intakt, keine Reservierung
    B --> Z : intakt, mit Reservierung
    Z --> A : Abholung und Ausleihe verbucht
    B --> R : Schaden festgestellt
    R --> B : Reparatur beendet
```

Achtung: Schreibst du `V[Verfügbar]`, meldet Mermaid keinen Fehler. Es entsteht einfach ein Zustand mit dem Namen «V[Verfügbar]».

---

## 8 Sechs Diagrammtypen auf einen Blick

Jeder Diagrammtyp beginnt mit seiner eigenen ersten Zeile.

**Flussdiagramm:** `flowchart`

```mermaid
flowchart LR
    S[Ausweis scannen] --> V{Buch<br/>verfügbar?}
    V -->|Ja| A[Ausleihe buchen]
    V -->|Nein| R[Reservieren]
```

**Zustandsdiagramm:** `stateDiagram-v2`

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Verfügbar
    Verfügbar --> Ausgeliehen : Ausleihe
    Ausgeliehen --> Verfügbar : Rückgabe
```

**Systemdiagramm:** `flowchart` mit `subgraph`

```mermaid
flowchart LR
    SC[Scanner] -->|Ausweisnummer| AM
    subgraph BS[Bibliothekssoftware]
        AM[Ausleihmodul]
    end
```

**Sequenzdiagramm:** `sequenceDiagram`

```mermaid
sequenceDiagram
    Scanner->>Software: Ausweisnummer
    Software-->>Scanner: Ausweis gültig
```

**Klassendiagramm:** `classDiagram`

```mermaid
classDiagram
    direction LR
    class Konto {
        offenerBetrag: Geld
        hatOffeneGebühr() Boolean
    }
    class Ausleihe {
        frist: Datum
    }
    Konto "1" -- "*" Ausleihe
```

**ER-Diagramm:** `erDiagram`

```mermaid
erDiagram
    direction LR
    KONTO ||--o{ AUSWEIS : hat
    KONTO {
        string konto_nr PK
    }
    AUSWEIS {
        string ausweis_nr PK
        string konto_nr FK
    }
```

---

## 9 Die Systemgrenze der Bibliothekssoftware

Ein Systemdiagramm ist in Mermaid ein Flussdiagramm mit `subgraph`.

- `subgraph … end` zeichnet die Systemgrenze.
- Knoten innerhalb der Grenze sind Komponenten.
- Knoten ausserhalb der Grenze sind externe Elemente.
- Ein beschrifteter Pfeil über die Grenze ist eine Schnittstelle.

`end` schliesst die Gruppe. Darum darf kein Knoten `end` heissen.

```mermaid
flowchart LR
    RA[Rückgabeautomat]
    subgraph BS[Bibliothekssoftware]
        AM[Ausleihmodul]
        BV[Bestandsverwaltung]
    end
    MD[E-Mail-Dienst]
    RA -->|Exemplarnummer| AM
    AM -->|Status ändern| BV
    AM -->|Wagen wählen| RA
    AM -->|Abholnachricht| MD
```

---

## 10 Buch, Befehl und Information unterscheiden

Mit drei Pfeilarten kannst du zeigen, was über einen Pfeil fliesst.

| Pfeil | Aussehen | Bedeutung in diesem Beispiel |
| --- | --- | --- |
| `==>` | dick | Weg des Buchs |
| `-->` | normal | Befehl |
| `-.->` | gestrichelt | Information |

Mermaid kennt nur das Aussehen der Pfeile. Die Bedeutung legst du selbst fest. Schreibe sie als Legende unter das Diagramm.

```mermaid
flowchart LR
    L[Lea] ==>|Buch| RA[Rückgabeautomat]
    subgraph BS[Bibliothekssoftware]
        AM[Ausleihmodul]
    end
    RA -.->|Exemplarnummer| AM
    AM -->|Wagen wählen| RA
    RA ==>|Buch| W[Wagen für Reservierungen]
```

Legende: dicker Pfeil = Buch, normaler Pfeil = Befehl, gestrichelter Pfeil = Information.

---

## 11 Wer meldet wem was?

Ein Sequenzdiagramm beginnt mit `sequenceDiagram`.

- `actor` zeichnet ein Strichmännchen, `participant` einen Kasten.
- Die Reihenfolge im Code bestimmt die Spalten.
- Die Zeit läuft von oben nach unten.
- `->>` ist ein Aufruf, `-->>` die Antwort. Nach dem Empfänger folgen ein Doppelpunkt und der Text.

```mermaid
sequenceDiagram
    actor L as Lea
    participant RA as Rückgabeautomat
    participant AM as Ausleihmodul
    L->>RA: Buch einlegen
    RA->>AM: Exemplarnummer E17
    AM->>AM: Reservierung prüfen
    AM-->>RA: Wagen für Reservierungen
    RA-->>L: Quittung
```

---

## 12 Warten oder weiterarbeiten

Das Ausleihmodul schickt Lea eine Abholnachricht über den E-Mail-Dienst. Auf eine Antwort wartet es nicht.

| Schreibweise | Bedeutung |
| --- | --- |
| `-` | durchgezogene Linie |
| `--` | gestrichelte Linie |
| `>>` | gefüllte Spitze: synchron, der Sender wartet |
| `)` | offene Spitze: asynchron, der Sender wartet nicht |
| `+` | startet den Aktivierungsbalken |
| `-` am Empfänger | beendet den Aktivierungsbalken |

```mermaid
sequenceDiagram
    actor L as Lea
    participant RA as Rückgabeautomat
    participant AM as Ausleihmodul
    participant MD as E-Mail-Dienst
    L->>RA: Buch einlegen
    RA->>+AM: Exemplarnummer E17
    AM->>AM: Reservierung prüfen
    AM-)MD: Abholnachricht an Lea
    AM-->>-RA: Wagen für Reservierungen
    RA-->>L: Quittung
```

Statt `+` und `-` kannst du auch `activate AM` und `deactivate AM` schreiben.

---

## 13 Wenn die Vorschau einen Fehler zeigt

Diese Zeilen sind falsch. Mermaid zeigt dann zum Beispiel «Parse error on line 2» statt des Diagramms.

```text
R --> end
A[Buch einlegen (Exemplar E17)]
A -> L
A --> L %% Start
```

| Falsch | Richtig | Warum |
| --- | --- | --- |
| `R --> end` | `R --> E([Ende])` | `end` schliesst einen `subgraph` und darf keine ID sein. |
| `A[Buch einlegen (Exemplar E17)]` | `A["Buch einlegen (Exemplar E17)"]` | Klammern im Text brauchen Anführungszeichen. |
| `A -> L` | `A --> L` | Ein Pfeil hat mindestens zwei Striche. |
| `A --> L %% Start` | `%% Start` auf eine eigene Zeile | Ein Kommentar mit `%%` braucht eine eigene Zeile. |

So sieht es richtig aus:

```mermaid
flowchart LR
    %% Start
    A["Buch einlegen (Exemplar E17)"] --> L[/Exemplarnummer lesen/]
    L --> R[Rückgabe buchen]
    R --> E([Ende])
```

**So findest du einen Fehler:**

1. Lies, in welcher Zeile der Fehler liegt.
2. Vergleiche diese Zeile mit der Tabelle.
3. Wenn es unklar bleibt: Schalte Zeilen mit `%%` aus, bis das Bild wieder erscheint.

Weitere häufige Fehler:

- Der Codeblock ist nicht geschlossen. Dann erscheint kein Bild und keine Meldung.
- Im Sequenzdiagramm fehlt der Doppelpunkt vor dem Text.
- Im Zustandsdiagramm steht `V[Verfügbar]` statt `state "Verfügbar" as V`.

---

## Zum Nachschlagen

- Einstieg: https://mermaid.js.org/intro/
- Flussdiagramm und Systemdiagramm: https://mermaid.js.org/syntax/flowchart.html
- Zustandsdiagramm: https://mermaid.js.org/syntax/stateDiagram.html
- Sequenzdiagramm: https://mermaid.js.org/syntax/sequenceDiagram.html
- Klassendiagramm: https://mermaid.js.org/syntax/classDiagram.html
- ER-Diagramm: https://mermaid.js.org/syntax/entityRelationshipDiagram.html
- Live-Editor zum Ausprobieren: https://mermaid.live
