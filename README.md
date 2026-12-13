# Freienbach SZ – Zonenplan-Vergleich, Ausnützung & Mehrwertabgabe (Entwurf 2026/27)

Interaktive Webkarte zum Vergleich zwischen dem **aktuell rechtsgültigen Zonenplan** (live eingebunden via offiziellem WMS des Kantons Schwyz) und dem **Entwurf der Teilrevision «Nachführungen Nutzungsplanung»** (Traktandum 4, Gemeindeversammlung 11.12.2026 / Urnenabstimmung 28.02.2027).

## Inhalt der Web-App (`docs/`)
- **Direktvergleich Aktuell vs. Neu:** Umschalter zwischen *Vergleich (Alt + Neu)*, *Aktuell (rechtsgültig, WMS Kanton SZ)* und *Neu (Zonenfarben)* sowie Deckkraft-Regler und swisstopo Grau / Luftbild.
- **48 relevante Einzelfälle & 104 Grundbuchparzellen:**
  - **23 Neueinzonungen > CHF 30'000** (4'554 m², mind. +1'532 m² BGF + G/I frei) – voraussichtlich mehrwertabgabepflichtig nach § 36d ff. PBG SZ.
  - **7 abgabepflichtige Kleinfälle < CHF 30'000** (953 m², mind. +176 m² BGF).
  - **18 Kat.-E-Waldgrenz-Wiederherstellungen ≥ 50 m²** (2'200 m², mind. +934 m² BGF) – abgabefrei gemäss Gemeinde (1983er-Plan), aber im digitalen ÖREB-Zonenplan 2002 als `UeG` (weiss) eingetragen.
- **Parzellen-Inspektor:** Klick auf jede betroffene Parzelle oder Änderungsfläche zeigt Alt → Neu, Grund der Änderung, Auswirkung auf Ausnützung (AZ / Zusatz-BGF), Mehrwertabgabepflicht, Fundstellen in den offiziellen Berichten sowie Direktlinks zum ÖREB-Auszug (PDF) und WebGIS Kanton SZ.
- **PDF-Bericht:** `docs/bericht_mehrwert_und_ausnuetzung_freienbach.pdf` direkt in der Web-App verlinkt.

## GitHub Pages aktivieren
1. Neues Repository auf GitHub erstellen (z. B. `freienbach-zonenplan-mehrwert`).
2. Remote hinzufügen und pushen:
   ```bash
   git remote add origin https://github.com/<DEIN-USER>/freienbach-zonenplan-mehrwert.git
   git push -u origin main
   ```
3. In den GitHub Repository Settings unter **Pages → Source**: Branch `main` und Ordner `/docs` wählen.

## Amtliche Datenquellen
- **Rechtsgültiger Zonenplan (WMS):** Amt für Geoinformation Kanton Schwyz (`map.geo.sz.ch/mapserv_proxy`, Layer `ch.sz.a005c.nutzungsplanung_kommunal.freienbach.grundnutzung`)
- **Entwurf & Einzelfall-Bewertungen:** Gemeinde Freienbach, Dossier 32900 (`Beilage G`, `Beilage L` Stand 17.06.2026, `Beilage M`, `Erläuterungsbericht`, 5 GeoPDF-Änderungspläne `c_*_Änderungsplan.pdf`, Baureglement Art. 24 Abs. 4)
- **Amtliche Vermessung & Hintergrundkarten:** AGI Kanton SZ / swisstopo
