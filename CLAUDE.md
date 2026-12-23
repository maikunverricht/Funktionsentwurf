# Funktionsentwurf

> Gemeinsame Regeln aller Werkzeuge stehen in `.claude/rules/` (Kette L1–L4, Schritte 1–11, gemeinsame Blöcke, Beispielmodus, Arbeitsweise). Werkzeug mit Maik durchgehen: Skill `werkzeug-durchgehen`. Ruhiger Aufbau, Bewegung und Lesbarkeit: Skill `usability`.

## Was es ist

Schritt **7 (Feinentwurf, SWE.3)**; Review dazu im CodeCompare. Zeigt je Funktion Rahmen, Datenblatt und Wirkkette, weist auf fehlenden Code aus den `fn`-Tags der L4 hin.

## Wichtige Stellen

- Liest: `wb-anforderungsbuch-data`, `wb-schaltplan-data.funktionen`, `wb-wirkkette-ergebnis`.
- Schreibt: `wb-funktionsentwurf-stand` (mit `umsetzung`), IndexedDB `wb-funktionsentwurf`.
- „L4 zuordnen/lösen“ schreibt den Funktions-Tag über den Eingang `wb-anf-fn` und sofort in die Lesekopie `wb-anforderungsbuch-data`.
- Teilen über `WBAblage`.

## Immer

- Gemergt wird erst nach Maiks ausdrücklichem „Merge“.
- Allein geöffnet und im Arbeitsplatz (`?im=arbeitsplatz`) prüfen, mit Beispieldaten und mit echten Daten.
