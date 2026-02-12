# Sprint 2: Ticket-Rabattsystem - Implementierungsdokumentation

## 📋 Übersicht

Diese Erweiterung implementiert ein vollständiges Rabattsystem für die U-Bahn Linie U1 gemäß den Spezifikationen aus SPRINT5_BACKLOG.md (User Story 3.3).

## 🆕 Neue Dateien

### 1. `ticket.py` - Ticket-Rabattsystem (NEU)

**Zweck**: Zentrale Klasse für alle Ticket-bezogenen Berechnungen

**Hauptkomponenten**:

#### Enumerationen
- `TicketKategorie`: KURZ (1-3 Stationen), MITTEL (4-8 Stationen), LANG (9+ Stationen)
- `TicketArt`: EINZEL, MEHRFAHRT (4 Fahrten)
- `Zahlart`: BAR, BARGELDLOS

#### Klasse `Ticketpreis`
Zentrale Datenklasse für Preisberechnungen mit folgenden Attributen:
- `kategorie`: Die Ticket-Kategorie
- `art`: Einzel- oder Mehrfahrtenticket
- `zahlart`: Bar oder bargeldlos
- `hat_sozialrabatt`: Boolean für Sozialrabatt-Berechtigung
- `anzahl_stationen`: Anzahl der zu fahrenden Stationen

**Basispreise (gemäß Spezifikation)**:
```
Einzelticket:       Kurz 1,50 €  |  Mittel 2,00 €  |  Lang 3,00 €
Mehrfahrtenticket:  Kurz 5,00 €  |  Mittel 7,00 €  |  Lang 10,00 €
```

**Berechnungslogik** (in dieser Reihenfolge):
1. Basispreis ermitteln
2. + 10% Einzelticket-Zuschlag (nur bei Einzeltickets)
3. - 20% Sozialrabatt (falls berechtigt)
4. + 15% Barzahlungs-Zuschlag (nur bei Barzahlung)

**Wichtige Methoden**:
- `bestimme_kategorie()`: Statische Methode zur Kategoriebestimmung
- `berechne_basispreis()`: Ermittelt Basispreis basierend auf Kategorie und Art
- `berechne_endpreis()`: Berechnet finalen Preis mit allen Zuschlägen/Rabatten
- `erstelle_preisaufschluesselung()`: Liefert detaillierte Aufschlüsselung

#### Factory-Funktion `erstelle_ticket()`
Vereinfacht die Ticket-Erstellung durch intuitive Parameter.

---

## 🔧 Geänderte Dateien

### 2. `service.py` - Erweiterte Service-Funktionen

**Neue Funktionen**:

#### `eingabe_ja_nein(frage: str) -> bool`
- **Zweck**: Wiederverwendbare Funktion für Ja/Nein-Fragen
- **Validierung**: Akzeptiert nur 'j', 'ja', 'n', 'nein' (case-insensitive)
- **Verwendung**: Für Sozialrabatt-Abfrage

#### `erfasse_ticketdaten(anzahl_stationen: int) -> Ticketpreis`
- **Zweck**: Interaktive Erfassung aller Ticket-Parameter
- **Ablauf**:
  1. Ticketart wählen (Einzel oder Mehrfahrt mit 4 Fahrten)
  2. Sozialrabatt-Berechtigung abfragen
  3. Zahlart wählen (Bargeldlos oder Bar)
- **Rückgabe**: Vollständig konfiguriertes Ticketpreis-Objekt

#### `zeige_preisaufschluesselung(ticket: Ticketpreis) -> None`
- **Zweck**: Transparente Darstellung der Preisberechnung
- **Ausgabe**:
  - Ticket-Kategorie und Anzahl Stationen
  - Basispreis
  - Alle angewandten Zuschläge
  - Alle angewandten Rabatte
  - Endpreis (hervorgehoben)

**Unverändert**:
- `eingabe_station()`
- `eingabe_zeit()`
- `erstelle_fahrplan()`

---

### 3. `main.py` - Hauptprogramm mit Ticketsystem

**Wichtige Änderungen** (alle mit Kommentaren dokumentiert):

#### Schritt 1-3: Datenerfassung (UNVERÄNDERT)
- Startstation
- Zielstation
- Gewünschte Abfahrtszeit

#### Schritt 4: Abfahrtsberechnung (UNVERÄNDERT)
```python
abfahrt = fahrplan.naechste_abfahrt(start, ziel, gewuenscht)
```

#### Schritt 5: Reisedaten berechnen (NEU)
```python
# Weg zwischen Start und Ziel ermitteln
weg = fahrplan.finde_linear_weg(start, ziel)

# Anzahl der Stationen = Anzahl der Verbindungen
anzahl_stationen = len(weg) - 1

# Reisedauer berechnen (berücksichtigt Fahrt- und Haltezeiten)
reisedauer = fahrplan.berechne_reisezeit(weg)

# Ankunftszeit = Abfahrt + Reisedauer
ankunft = abfahrt + reisedauer
```

#### Schritt 6: Ticketdaten erfassen (NEU)
```python
# Erfasst interaktiv: Ticketart, Sozialrabatt, Zahlart
ticket = erfasse_ticketdaten(anzahl_stationen)
```

#### Schritt 7: Preisberechnung anzeigen (NEU)
```python
# Zeigt detaillierte Aufschlüsselung
zeige_preisaufschluesselung(ticket)
```

#### Schritt 8: Reisezusammenfassung (NEU - User Story 3.3)
Vollständige Übersicht mit:
- Start- und Zielstation
- Anzahl Stationen
- Abfahrt und Ankunft
- Reisedauer in Minuten
- Ticket-Details (Kategorie, Art, Zahlart, Sozialrabatt)
- **GESAMTPREIS** (hervorgehoben)

#### Schritt 9: Zeitstempel (NEU - User Story 3.3)
```python
zeitstempel = datetime.now()
print(f"Beratung durchgeführt am: {zeitstempel.strftime('%d.%m.%Y um %H:%M:%S Uhr')}")
```

**Kommentierung**:
- Jeder Hauptschritt ist mit einer Trennlinie und Kommentar dokumentiert
- Alle wichtigen Berechnungen sind erklärt
- Format: Gut lesbar für Teamarbeit

---

## 📁 Unveränderte Dateien

### 4. `adjazenzliste.py` - Streckendaten (UNVERÄNDERT)
- Betriebszeiten
- Stationsreihenfolge
- Bidirektionale Adjazenzliste mit Fahrt- und Haltezeiten

### 5. `classe.py` - Fahrplan-Klasse (UNVERÄNDERT)
- `Fahrplan`-Dataclass
- Wegfindung (linear, bidirektional)
- Reisezeitberechnung
- Abfahrtsberechnung (Hin- und Rückfahrt)

---

## 🎯 Erfüllte Anforderungen

### User Story 3.3: Fahrgast
✅ **"Nach Eingabe meines Ziels sehen, wann ich dort ankomme"**
- Ankunftszeit wird berechnet und angezeigt
- Reisedauer wird in Minuten ausgegeben

✅ **"Was die Fahrt kostet"**
- Endgültiger Ticketpreis wird klar ausgewiesen
- Detaillierte Preisaufschlüsselung mit allen Zuschlägen/Rabatten

✅ **"Zusammenfassung der Reise"**
- Start, Ziel, Abfahrt, Ankunft ✓
- Endpreis ✓
- Zeitstempel ✓

### Ticket-Kategorisierung
✅ Kurzticket: 1-3 Stationen
✅ Mittelticket: 4-8 Stationen  
✅ Langticket: 9+ Stationen

### Ticket-Art
✅ Einzeltickets
✅ Mehrfahrtentickets (4 Fahrten)

### Preisfindung
✅ Alle Basispreise gemäß Spezifikation
✅ Ticketart-Zuschlag: +10% für Einzeltickets
✅ Sozialrabatt: -20% auf den Preis
✅ Zahlart-Zuschlag: +15% bei Barzahlung
✅ Korrekte Berechnungsreihenfolge

---

## 💡 Design-Entscheidungen

### 1. Modulare Architektur
- **ticket.py**: Komplett eigenständig, keine Abhängigkeiten zu anderen Modulen
- **service.py**: Schnittstelle zwischen UI und Geschäftslogik
- **main.py**: Nur Ablaufsteuerung und Benutzerinteraktion

### 2. Verwendung von Enums
- Typ-Sicherheit
- Selbstdokumentierender Code
- Vermeidung von "Magic Strings"

### 3. Dataclass für Ticketpreis
- Klare Datenstruktur
- Automatische `__init__`, `__repr__`, etc.
- Unveränderliche Geschäftslogik in den Methoden

### 4. Detaillierte Kommentierung
- Jeder Schritt in main.py ist dokumentiert
- Wichtig für Teamarbeit an verschiedenen Modulen
- Einfache Nachvollziehbarkeit der Logik

### 5. Benutzerfreundliche Ausgabe
- Klare visuelle Trennung mit Trennlinien
- Strukturierte Darstellung der Preisberechnung
- Hervorhebung des Endpreises

---

## 🚀 Verwendung

### Installation
Alle Dateien müssen im selben Verzeichnis liegen:
```
Sprint_2/
├── adjazenzliste.py
├── classe.py
├── service.py
├── ticket.py         # NEU
└── main.py
```

### Ausführung
```bash
python main.py
```

### Beispiel-Ablauf
```
1. Starthaltestelle eingeben: HAUPTBAHNHOF
2. Zielhaltestelle eingeben: FÜRTH HBF
3. Gewünschte Zeit: 10:00
4. Ticketart wählen: [1] Einzel oder [2] Mehrfahrt
5. Sozialrabatt: j/n
6. Zahlart: [1] Bargeldlos oder [2] Bar
→ Ausgabe: Preisberechnung + Reisezusammenfassung + Zeitstempel
```

---

## 🧪 Test-Szenarien

### Szenario 1: Kurzstrecke, Sozialrabatt, Bargeldlos
- **Route**: Hauptbahnhof → Weisser Turm (2 Stationen)
- **Ticket**: Einzelticket, mit Sozialrabatt, bargeldlos
- **Berechnung**: 1,50 € + 10% - 20% = **1,32 €**

### Szenario 2: Mittelstrecke, Bar, Mehrfahrt
- **Route**: Langwasser Süd → Hauptbahnhof (11 Stationen → Lang!)
- **Ticket**: Mehrfahrtenticket, kein Rabatt, bar
- **Berechnung**: 10,00 € + 15% = **11,50 €**

### Szenario 3: Langstrecke, alle Zuschläge
- **Route**: Langwasser Süd → Fürth Hbf (22 Stationen)
- **Ticket**: Einzelticket, kein Rabatt, bar
- **Berechnung**: 3,00 € + 10% + 15% = **3,80 €**

---

## 📊 Zusammenfassung der Änderungen

| Datei | Status | Änderungen |
|-------|--------|------------|
| `ticket.py` | **NEU** | Komplettes Rabattsystem mit Enums und Ticketpreis-Klasse |
| `service.py` | **ERWEITERT** | + 3 neue Funktionen für Ticket-Erfassung und -Anzeige |
| `main.py` | **ERWEITERT** | + Schritte 5-9 mit Ankunftsberechnung, Ticket-Erfassung, Zusammenfassung |
| `adjazenzliste.py` | Unverändert | - |
| `classe.py` | Unverändert | - |

**Zeilen Code (neu/geändert)**: ~380 Zeilen
**Kommentare**: Umfassend in allen geänderten Bereichen
**Team-Kompatibilität**: ✅ Alle Änderungen dokumentiert und isoliert

---

## 🎓 Lernziele erfüllt

✅ Objektorientierte Programmierung (OOP)
✅ Dataclasses und Enums
✅ Modularisierung und Trennung von Verantwortlichkeiten
✅ Komplexe Geschäftslogik (Preisberechnung mit mehreren Faktoren)
✅ Benutzerinteraktion und Eingabevalidierung
✅ Code-Dokumentation für Teamarbeit

---

## ✅ Checkliste

- [x] Ticket-Kategorisierung implementiert
- [x] Ticket-Art (Einzel/Mehrfahrt) implementiert
- [x] Alle Basispreise korrekt
- [x] Einzelticket-Zuschlag (+10%)
- [x] Sozialrabatt (-20%)
- [x] Barzahlungs-Zuschlag (+15%)
- [x] Ankunftszeit berechnet und angezeigt
- [x] Ticketpreis klar ausgewiesen
- [x] Reisezusammenfassung mit allen Daten
- [x] Zeitstempel implementiert
- [x] Code gut kommentiert
- [x] Modular und wartbar

---

**Stand**: Sprint 2 - Ticket-Rabattsystem
**Entwickler**: Team Sprint 2
**Datum**: 2026-02-12
