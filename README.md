
# Statistik II Projekt – Analyse von Luxusuhrenpreisen

Dieses Projekt untersucht, welche Faktoren den Preis von Luxusuhren auf dem Sekundärmarkt beeinflussen.  
Dabei werden insbesondere markenspezifische Unterschiede analysiert.

---

## 📊 Inhalt

- Datensatz: rund 280'000 Uhren von [Chrono24 über Kaggle](https://www.kaggle.com/datasets/mathewkouch/a-dataset-of-watches)
- Merkmale: Marke, Zustand, Alter, Größe, Gehäusematerial
- Ziel: Einflussfaktoren auf den Preis herausfinden und je Marke vergleichen

## ⚠️ Problem

Bei der finalen Version des Notebooks kam es leider zu technischen Problemen mit der Darstellung der Visualisierungen (Plots).
Trotz identischem Datensatz und gleicher Codebasis konnten einige zentrale Plots, die in der PowerPoint-Präsentation gezeigt wurden, nicht erneut korrekt ausgegeben werden.

Ursache:
Die Ursache liegt in einer Umstrukturierung der Spaltennamen (z. B. Condition statt condition, price_num fehlte etc.) sowie in der Zwischenspeicherung des DataFrames, wodurch vorher funktionierende Visualisierungen im Notebook nicht mehr geladen oder korrekt berechnet werden konnten.

Lösung / Nachvollziehbarkeit:
Zur Sicherstellung der Transparenz und Nachvollziehbarkeit wurde das ursprüngliche Notebook samt aller korrekten Plots, Visualisierungen und dem zugehörigen Code als PDF gespeichert:

👉 Siehe Datei Sicherung_Plots.pdf im Projektordner
Darin sind alle zentralen Plots exakt so enthalten, wie sie in der Präsentation verwendet wurden – mit dem ursprünglichen Stand des funktionierenden Codes.

Die finale Analyse basiert weiterhin auf exakt demselben Datensatz (Watches.csv), und die Inhalte wurden im Verlauf nicht verändert – lediglich die Visualisierungsfunktionen schlugen in der letzten Version fehl.
---

## 🔍 Vorgehen

- **Datenbereinigung**: Umwandlung von Preisen, Berechnung von Alter, Filterung nach Plausibilität
- **Datenvisualisierung**: Preisverteilung nach Merkmalen, geglättete Regressionslinien je Marke
- **Modellierung**: Lineares Regressionsmodell mit Interaktionseffekten (Marke × Merkmal)
- **Hypothesentestung**: Für Zustand, Alter, Material, Größe – mit Modellunterstützung

---

## 📁 Dateien

- `Uhren Auswertung.ipynb` – Jupyter Notebook mit der gesamten Analyse (kommentiert in Deutsch)
- `Watches.csv` – Originaldatensatz (lokale Kopie von Kaggle)
- `README.md` – dieses Dokument

---

## ⚙️ Nutzung

1. Notebook öffnen mit Jupyter
2. Sicherstellen, dass `Watches.csv` im gleichen Ordner liegt
3. Notebook vollständig durchlaufen lassen (`Run All`)

---

## 📎 Quelle

Datensatz stammt von Kaggle:  
[https://www.kaggle.com/datasets/mathewkouch/a-dataset-of-watches](https://www.kaggle.com/datasets/mathewkouch/a-dataset-of-watches)

---
## 🤖 Unterstützung durch KI / KI Disclaimer

Teile dieses Projekts wurden mit Unterstützung von ChatGPT (GPT-4) entwickelt:
- Unterstützung bei Code-Entwicklung und Debugging in Python & Pandas
- Hilfe beim Strukturieren und Interpretieren des Regressionsmodells
- Formulierung von Hypothesen und Sprechtexten für die Präsentation
- Beratung zum Aufbau des Notebooks, Visualisierungen und Datenaufbereitung
- Die inhaltliche Verantwortung und finale Umsetzung liegen vollständig bei mir.
