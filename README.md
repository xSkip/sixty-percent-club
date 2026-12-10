# Büro-Anwesenheitsquote

Rechner für die Office-Quote pro Quartal (Ziel: mind. 60 % Office).

- Quote = Office ÷ (Office + Telearbeit); Urlaub, Krankheit und Feiertage zählen nicht mit
- Soll-Arbeitstage automatisch aus dem Kalender (Mo–Fr minus österreichische Feiertage), optional 24.12./31.12. frei
- Prognose: wie viele Telearbeitstage bis Quartalsende noch möglich sind
- Daten bleiben im Browser (localStorage), kein Server

## Hosting

Statische Seite, keine Build-Schritte. In GitHub unter *Settings → Pages* „Deploy from a branch“, Branch `main`, Ordner `/ (root)` wählen.
