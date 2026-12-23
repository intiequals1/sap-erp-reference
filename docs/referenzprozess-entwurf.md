# Referenzprozess – Entwurf zur Abgrenzung (Issue #1)

Status: Entwurf, nicht fachlich geprüft. Erstellt mit KI-Unterstützung; alle Aussagen vor Übernahme am Original prüfen.

## Ziel

Genau ein kleiner, nachvollziehbarer ERP-Ablauf von Stammdaten bis Buchung und Reporting. Kein vollständiges Übungssystem, keine Modulbreite.

## Verglichene Optionen

| Kriterium | A: Einkauf bis Rechnungsprüfung (Procure-to-Pay, Ausschnitt) | B: Verkauf bis Faktura (Order-to-Cash, Ausschnitt) |
|---|---|---|
| Beginn / Ende | Bestellung an einen Lieferanten → Rechnung gebucht, offener Posten beim Lieferanten | Kundenauftrag → Faktura gebucht, offener Posten beim Kunden |
| Schritte | Bestellung, Wareneingang, Rechnungsprüfung | Auftrag, Lieferung/Warenausgang, Faktura |
| Buchungsbezug | Wareneingang: Bestand an WE/RE-Verrechnung; Rechnung: WE/RE-Verrechnung an Verbindlichkeit | Warenausgang: Umsatzkosten an Bestand; Faktura: Forderung an Umsatzerlöse |
| Minimale Stammdaten | 1 Material, 1 Lieferant, Sachkonten | 1 Material, 1 Kunde, Preiskondition, Sachkonten |
| Typische Abweichung zum Üben | Preis- oder Mengendifferenz zwischen Bestellung, Wareneingang und Rechnung | Preisfindung, Gutschrift |
| Komplexität | gering bis mittel | mittel (Preisfindung, Versand) |

## Vorschlag

Option A, eng geschnitten: **Bestellung → Wareneingang → Rechnungsprüfung → Reporting**.

Begründung: kleinster Pfad mit beiden Seiten (Logistik und Finanzbuchhaltung), drei Belege, klar prüfbares Soll-Ergebnis (WE/RE-Konto ausgeglichen, Verbindlichkeit offen). Eine bewusst eingebaute Preisdifferenz liefert den fehlerhaften Beispielfall für Issue #2.

### Rollen

- Einkauf (legt Bestellung an)
- Lager (bucht Wareneingang)
- Kreditorenbuchhaltung (prüft und bucht Rechnung)
- Controlling/Reporting (liest Ergebnis aus)

### Minimales Datenmodell

| Objekt | Pflichtfelder (Entwurf) | Beziehung |
|---|---|---|
| Material | Nummer, Bezeichnung, Materialart (Handelsware), Basismengeneinheit, Bewertungspreis | wird bestellt und bewertet |
| Lieferant | Nummer, Name (fiktiv), Land, Zahlungsbedingung, Abstimmkonto | erhält Bestellung, stellt Rechnung |
| Bestellung | Lieferant, Material, Menge, Preis, Werk | Basis für Wareneingang und Rechnung |
| Wareneingang | Bestellbezug, Menge, Buchungsdatum | erzeugt Bestands- und WE/RE-Buchung |
| Rechnung | Bestellbezug, Betrag, Menge, Rechnungsdatum | gleicht WE/RE aus, erzeugt Verbindlichkeit |
| Sachkonten | Bestand, WE/RE-Verrechnung, Verbindlichkeiten, Preisdifferenz | Ziel der Buchungen |

### Erwartetes Reporting

- Offene Posten je Lieferant nach Rechnungsbuchung
- Saldo WE/RE-Verrechnungskonto (Soll: null bei identischen Mengen und Preisen)
- Bestandswert des Materials nach Wareneingang

### System- und Versionsannahmen

- Fachlich orientiert an einem aktuellen ERP-Release mit Materialwirtschaft und Finanzbuchhaltung.
- Ein frei verfügbares ABAP-Trial-System enthält keinen betriebswirtschaftlichen Inhalt für diesen Ablauf. Bis ein Übungszugang geklärt ist, wird der Ablauf **simuliert** dokumentiert und als simuliert gekennzeichnet (vgl. Issue #3).

## Out of Scope

- Verkauf, Produktion, Disposition, Chargen, Serialnummern
- Steuer-Sonderfälle, Fremdwährung, Skonto
- Freigabe-Workflows, Automatisierung, KI-gestützte Belegerfassung
- Customizing-Details und echte Systeme, Lizenzen oder Kundendaten

## Offene Fragen

1. Reicht ein Werk mit einem Lagerort?
2. Preisdifferenz oder Mengendifferenz als fehlerhafter Beispielfall?
3. Welcher Übungszugang ist realistisch, oder bleibt der Durchlauf simuliert?

## Nächster Schritt

Fachreview dieses Entwurfs, dann Beispieldaten nach Issue #2.
