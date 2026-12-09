# Heizungsanlage (S7 / AWL)

Übungsprogramm in WinSPS-S7 V6 für eine einfache Heizungsregelung.

## Bausteine
- **OB1** – Hauptprogramm (4 Netzwerke)
  1. Analogwert von EW4 einlesen und mit FC22 in °C umrechnen
  2. Zweipunktregelung mit Hysterese: Heizen EIN unter 40 °C, AUS über 60 °C; Störlampe über 80 °C
  3. Temperatur gerundet als BCD auf AW4 ausgeben
  4. Anlage EIN mit Ein-Schalter und Not-Aus (Öffner); bei Not-Aus oder Anlage AUS wird Heizen zurückgesetzt
- **FC22** – Skaliert den INT-Rohwert über FC105 (SCALE) auf 0 – 100 °C (REAL)
- **FC105** – SCALE aus der Siemens-Standardbibliothek (nicht hier abgelegt)

Siehe [Symboltabelle.md](Symboltabelle.md) für die Belegung.

Hinweis: Der Code wurde vom Bildschirm abgeschrieben (keine Export-Datei aus WinSPS).
