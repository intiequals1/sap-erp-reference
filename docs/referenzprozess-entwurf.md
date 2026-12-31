# Referenzprozess – Entwurf zur Abgrenzung (Issue #1)

Status: Entwurf, nicht fachlich geprüft. Erstellt mit KI-Unterstützung; alle Aussagen vor Übernahme am Original prüfen.

## Ziel

Genau ein kleiner, nachvollziehbarer ERP-Ablauf von Stammdaten bis Buchung und Reporting. Kein vollständiges Übungssystem, keine Modulbreite.

Der Ablauf ist ERP-neutral beschrieben. Die Zuordnung zu einem Produkt steht getrennt davon: zuerst SAP, danach Microsoft Dynamics 365, eventuell Odoo (siehe „Zuordnung zu ERP-Produkten“).

## Verglichene Optionen

| Kriterium | A: Einkauf bis Rechnungsprüfung (Procure-to-Pay, Ausschnitt) | B: Verkauf bis Faktura (Order-to-Cash, Ausschnitt) |
|---|---|---|
| Beginn / Ende | Bestellung an einen Lieferanten → Rechnung gebucht, offener Posten beim Lieferanten | Kundenauftrag → Faktura gebucht, offener Posten beim Kunden |
| Schritte | Bestellung, Wareneingang, Rechnungsprüfung | Auftrag, Lieferung/Warenausgang, Faktura |
| Buchungsbezug | Wareneingang: Bestand an Wareneingangs-/Rechnungsverrechnung (WE/RE); Rechnung: WE/RE-Verrechnung (netto) und Vorsteuer an Verbindlichkeit (brutto) | Warenausgang: Umsatzkosten an Bestand; Faktura: Forderung an Umsatzerlöse |
| Minimale Stammdaten | 1 Material, 1 Lieferant, 2 Werke, Sachkonten | 1 Material, 1 Kunde, 2 Werke, Preiskondition, Sachkonten |
| Typische Abweichung zum Üben | Preis- oder Mengendifferenz zwischen Bestellung, Wareneingang und Rechnung | Preisfindung, Gutschrift |
| Komplexität | gering bis mittel | mittel (Preisfindung, Versand) |

## Vorschlag

Option A, eng geschnitten: **Bestellung → Wareneingang → Rechnungsprüfung → Reporting**.

Begründung: kleinster Pfad mit beiden Seiten (Logistik und Finanzbuchhaltung), drei Belege, klar prüfbares Soll-Ergebnis (WE/RE-Konto ausgeglichen, Verbindlichkeit offen). Eine bewusst eingebaute Preis- oder Mengendifferenz liefert den Prüffall für Issue #2.

### Rollen

- Einkauf (legt Bestellung an)
- Lager (bucht Wareneingang)
- Kreditorenbuchhaltung (erfasst die Rechnung und vergleicht sie mit Bestellung und Wareneingang)
- Prüfende Person (entscheidet bei einer Differenz und schreibt die Begründung; nicht dieselbe Person, die die Rechnung erfasst hat)
- Controlling/Reporting (liest Ergebnis aus)

### Trennung von Erfassung und Prüfung

Wer eine Rechnung erfasst, entscheidet nicht über deren Differenz. So fällt ein Fehler oder Missbrauch eher auf, weil eine zweite Person hinsieht.

- Die Rechnung hält fest, welche Rolle sie erfasst hat. Die Begründungsnotiz hält fest, welche Rolle geprüft hat.
- Sind beide gleich, gilt der Fall als nicht geprüft und die Rechnung bleibt gesperrt.
- Wer das Beispiel allein durchspielt, übernimmt beide Rollen nacheinander und vermerkt das in der Notiz.

### Zwei Werke

Der Ablauf enthält mindestens zwei Werke derselben Firma mit je einem Lagerort. „Werk“ meint hier einen Standort, an dem Bestand geführt wird.

- Eine Bestellung hat zwei Positionen: dasselbe Material, einmal für Werk A und einmal für Werk B.
- Jedes Werk bucht seinen eigenen Wareneingang. Menge und Bestandswert werden je Werk ausgewertet.
- So zeigt das Beispiel auch den Fall, dass ein Werk vollständig beliefert ist und das andere nicht.
- Umlagerungen zwischen den Werken gehören nicht dazu.

### Preis- und Mengendifferenz

Das System vergleicht drei Belege je Position: Bestellung, Wareneingang und Rechnung. Über eine Differenz entscheidet ein Mensch, nicht das System.

1. Preis oder Menge weichen ab: Die Rechnung wird zur Prüfung vorgelegt und bis zur Entscheidung nicht bezahlt.
2. Die prüfende Person klärt die Ursache, zum Beispiel Teillieferung, Preisänderung oder Erfassungsfehler.
3. Sie entscheidet: annehmen, korrigieren lassen oder zurückweisen.
4. Sie hält die Entscheidung in einer Begründungsnotiz fest. Ohne Notiz ist der Fall nicht abgeschlossen.

Im Beispiel gilt keine Toleranz: Jede Differenz wird geprüft. Reale Systeme erlauben meist Toleranzgrenzen.

| Feld der Begründungsnotiz | Inhalt |
|---|---|
| Bezug | Bestellung, Position, Werk, Rechnung |
| Art und Höhe | Preis oder Menge; Soll, Ist, Differenz |
| Ursache | kurzer Text: Warum ist die Differenz entstanden? |
| Entscheidung | angenommen, Korrektur angefordert, zurückgewiesen |
| Geprüft von / am | Rolle (kein Personenname) und Datum |

### Buchungen mit Vorsteuer

Das Beispiel rechnet mit 20 % Umsatzsteuer (Normalsteuersatz in Österreich). Die Firma darf die Vorsteuer abziehen. Vorsteuer ist die Umsatzsteuer, die der Lieferant verrechnet und die das Finanzamt der Firma gutschreibt.

Beispiel ohne Differenz: 10 Stück zu 100,00 EUR netto.

| Schritt | Soll | Haben |
|---|---|---|
| Wareneingang | Bestand 1.000,00 | WE/RE-Verrechnung 1.000,00 |
| Rechnung | WE/RE-Verrechnung 1.000,00; Vorsteuer 200,00 | Verbindlichkeit 1.200,00 |

Danach steht das WE/RE-Konto auf null, und die Verbindlichkeit entspricht dem Rechnungsbetrag. Beim Wareneingang fällt keine Steuerbuchung an. Verglichen werden Bestellung, Wareneingang und Rechnung mit Nettobeträgen.

### Minimales Datenmodell

| Objekt | Pflichtfelder (Entwurf) | Beziehung |
|---|---|---|
| Werk | Nummer, Bezeichnung (fiktiv), Lagerort | führt Bestand; mindestens zwei Werke |
| Material | Nummer, Bezeichnung, Materialart (Handelsware), Basismengeneinheit, Bewertungspreis je Werk | wird bestellt und je Werk bewertet |
| Lieferant | Nummer, Name (fiktiv), Land, Zahlungsbedingung, Abstimmkonto | erhält Bestellung, stellt Rechnung |
| Bestellung | Lieferant; je Position: Material, Menge, Preis, Werk | Basis für Wareneingang und Rechnung |
| Wareneingang | Bestellbezug mit Position, Werk, Menge, Buchungsdatum | erzeugt Bestands- und WE/RE-Buchung |
| Rechnung | Bestellbezug mit Position, Menge, Nettobetrag, Steuersatz, Steuerbetrag, Bruttobetrag, Rechnungsdatum, erfasst von (Rolle), Prüfstatus | gleicht WE/RE aus, erzeugt Verbindlichkeit |
| Begründungsnotiz | siehe Tabelle oben | gehört zu genau einer Differenz |
| Sachkonten | Bestand, WE/RE-Verrechnung, Vorsteuer, Verbindlichkeiten, Preisdifferenz | Ziel der Buchungen |

### Erwartetes Reporting

- Offene Posten je Lieferant nach Rechnungsbuchung (brutto)
- Summe der Vorsteuer aus den gebuchten Rechnungen
- Saldo WE/RE-Verrechnungskonto (Soll: null bei identischen Mengen und Preisen)
- Menge und Bestandswert des Materials je Werk nach Wareneingang
- Liste der Differenzen mit Prüfstatus und Begründungsnotiz

### Zuordnung zu ERP-Produkten

Reihenfolge: SAP zuerst, danach Dynamics 365, eventuell Odoo. Die Tabelle ordnet Begriffe zu, sie ist keine Einrichtungsanleitung.

| Neutraler Begriff | 1. SAP S/4HANA | 2. Dynamics 365 (Finance, Supply Chain Management) | 3. Odoo (eventuell) |
|---|---|---|---|
| Firma | Buchungskreis | Juristische Entität (legal entity) | Unternehmen (company) |
| Werk | Werk (plant) | Standort (site) | Lager (warehouse), nur annähernd |
| Lagerort | Lagerort (storage location) | Lagerort (warehouse) | Lagerplatz (location) |
| Bestellung | Bestellung, Werk je Position | Bestellung, Standort je Position | Bestellung; ob beide Werke in eine Bestellung passen, ist zu prüfen |
| Wareneingang | Wareneingang zur Bestellung | Produktzugang (product receipt) | Wareneingang (receipt) |
| Rechnung | Eingangsrechnung (Logistik-Rechnungsprüfung) | Kreditorenrechnung (vendor invoice) | Lieferantenrechnung (vendor bill) |
| Verhalten bei Differenz | Rechnung außerhalb der Toleranz wird gebucht und zur Zahlung gesperrt, danach freigegeben [1] [2] | Rechnungsabgleich (three-way matching) meldet Preis- oder Mengenabweichungen [3] | Feld „Should Be Paid“ zeigt „Exception“, ohne die Bearbeitung zu sperren [4] |
| Begründungsnotiz | Umsetzung offen | Umsetzung offen | Umsetzung offen |

Quellen, abgerufen am 25.12.2026 über Suchauszüge, noch nicht vollständig am Original geprüft:

1. SAP: [Blocking Invoices](https://help.sap.com/docs/SAP_S4HANA_ON-PREMISE/ed84b70c199d4470ae2e5ccb93b2e45b/7870b6531de6b64ce10000000a174cb4.html)
2. SAP: [Releasing Blocked Invoices](https://learning.sap.com/courses/invoice-verification-in-sap-s-4hana/releasing-blocked-invoices-1)
3. Microsoft: [Accounts payable invoice matching overview](https://learn.microsoft.com/en-us/dynamics365/finance/accounts-payable/accounts-payable-invoice-matching)
4. Odoo: [Bill control policies (17.0)](https://www.odoo.com/documentation/17.0/applications/inventory_and_mrp/purchase/manage_deals/control_bills.html)

Die übrigen Zuordnungen, auch die deutschen Bezeichnungen, sind nicht einzeln belegt und brauchen ein Fachreview.

### Durchlauf ohne Systemzugang

- Der Durchlauf kommt ohne Zugang zu einem ERP-System aus. Er wird **simuliert** dokumentiert, mit Tabellen und erwarteten Buchungen, und als simuliert gekennzeichnet (vgl. Issue #3).
- **Optionales Add-on:** Wer einen eigenen, rechtmäßigen Übungszugang hat, kann den Ablauf im System nachstellen und das Ergebnis mit dem Soll vergleichen. Tatsächlich ausgeführte Schritte werden getrennt gekennzeichnet. Das Projekt stellt keinen Zugang bereit.

## Out of Scope

- Verkauf, Produktion, Disposition, Chargen, Serialnummern
- Umlagerung zwischen Werken, mehrere Firmen
- Steuer-Sonderfälle (z. B. innergemeinschaftlicher Erwerb, Übergang der Steuerschuld, andere Steuersätze), Fremdwährung, Skonto
- Freigabe-Workflows, Automatisierung, KI-gestützte Belegerfassung
- Einrichtungsdetails der ERP-Produkte und echte Systeme, Lizenzen oder Kundendaten

## Festgelegt am 23.12.2026

1. Mindestens zwei Werke.
2. Preis- und Mengendifferenzen prüft ein Mensch und begründet sie in einer Notiz.
3. Durchlauf ohne Systemzugang; Systemzugang nur als optionales Add-on.
4. Ablauf ERP-neutral; Zuordnung zuerst SAP, danach Dynamics 365, eventuell Odoo.

## Offene Fragen

1. Bewertung zu Standardpreis oder gleitendem Durchschnittspreis? Davon hängt ab, wohin eine Preisdifferenz gebucht wird.
2. Stimmen Buchungslogik, Pflichtfelder und Produktzuordnung fachlich?
3. Soll Odoo aufgenommen werden?

## Nächster Schritt

Fachreview dieses Entwurfs, dann Beispieldaten nach Issue #2.
