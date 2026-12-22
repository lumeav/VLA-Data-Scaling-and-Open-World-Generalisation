# Review-Vorlage – MSI-Seminar „Vision-Language-Action-Modelle in der Robotik“

HTWG Konstanz, Wintersemester 2026/27

Jedes Team begutachtet die Ausarbeitung eines anderen Teams, so wie es bei einer
Konferenz üblich ist. Dieser Ordner `review/` enthält die LaTeX-Vorlage für dieses Review;
hier legt das Review-Team auch sein ausgefülltes Review ab.

| Datei | Inhalt |
|---|---|
| `review_vorlage.tex` | Vorlage zum Ausfüllen (ca. 2–3 Seiten) |

Das PDF ist nicht im Repository. Die CI baut es (Job `build-review`), lokal geht es mit:

```
latexmk -pdf review_vorlage.tex
```

**Abgabe: Freitag, 08.01.2027**

## Wer begutachtet wen?

| Review-Team | begutachtet | Repository |
|---|---|---|
| Team 1 | Team 2 | `msi-ws27-team2-flow-matching` |
| Team 2 | Team 3 | `msi-ws27-team3-data-generalization` |
| Team 3 | Team 4 | `msi-ws27-team4-reasoning` |
| Team 4 | Team 5 | `msi-ws27-team5-rl-memory` |
| Team 5 | Team 6 | `msi-ws27-team6-world-models` |
| Team 6 | Team 1 | `msi-ws27-team1-action-tokens` |

Ihr habt im Repository des begutachteten Teams Developer-Rechte und könnt dort auf den
Branch `review` pushen. Die Branches `main` und `submission` sind für euch gesperrt.

## Was ihr begutachtet

Begutachtet wird der Stand im Branch **`submission`**. Er wurde am Abgabetermin der
Reviewfassung eingefroren und ändert sich nicht mehr. Der Branch `review` kann sich
inzwischen weiterentwickelt haben.

So bekommt ihr das PDF:

- **Download aus GitLab:** Im Repository unter *Build → Pipelines* die Pipeline öffnen,
  deren Commit dem Commit von `submission` entspricht, und im Job `build-pdf` das
  Artefakt herunterladen. Neuere Pipelines auf `review` zeigen einen späteren Stand.
- **Selbst bauen:**
  ```
  git clone <repo-url>
  cd <repo>
  git checkout submission
  make            # PDF liegt danach in build/main.pdf
  ```

## Vorgehen

1. Die Ausarbeitung vollständig lesen. Wichtige Aussagen stichprobenartig an den zitierten
   Originalpapern prüfen.
2. Im Branch `review` dieses Repositorys die Vorlage kopieren. Dabei ist `<N>` die Nummer
   eures eigenen Teams:
   ```
   git checkout review
   cp review/review_vorlage.tex review/review_team<N>.tex
   ```
   Die Vorlage `review_vorlage.tex` selbst bitte nicht verändern.
3. Die Vorlage ausfüllen:
   - die Kopfdaten im Block `AUSFUELLEN` (Titel, Teams, Namen, Datum),
   - die Bewertungen als Zahlen (`0` bedeutet „noch nicht bewertet“),
   - die grauen `[Platzhalter]` durch euren Text ersetzen.
4. Vor der Abgabe `\hinweisetrue` auf `\hinweisefalse` setzen. Damit verschwinden die
   grauen Ausfüllhinweise aus dem PDF.
5. Nur die `.tex`-Datei committen und pushen. Die PDFs werden nicht eingecheckt
   (`review/*.pdf` steht in der `.gitignore`):
   ```
   git add review/review_team<N>.tex
   git commit -m "Review von Team <N>"
   git push origin review
   ```
6. Die CI baut das Review-PDF bei jedem Push auf `review` (Job `build-review`). Prüft in
   GitLab unter *Build → Pipelines*, dass der Job grün ist, und schaut euch das PDF im
   Artefakt an. Schlägt der Build fehl, steht der Fehler in `review/review_team<N>.log`
   im Artefakt. Zum Testen könnt ihr lokal mit `latexmk -pdf review_team<N>.tex` bauen.

## Aufbau des Reviews

| Abschnitt | Inhalt |
|---|---|
| Zusammenfassung | 3–5 Sätze in eigenen Worten, ohne Kritik |
| Stärken | was gut gelungen ist, mit Begründung |
| Schwächen (major) | Probleme, die die Aussage betreffen: Stelle, Problem, Begründung, Vorschlag |
| Schwächen (minor) | Darstellung, Struktur, Abbildungen, fehlende Quellen |
| Fragen an die Autor:innen | 3–5 Fragen; Fragen markieren, deren Antwort die Bewertung ändern könnte |
| Kleinigkeiten | Tippfehler, Formatierung, Zitierstil |
| Bewertung | 7 Kriterien (1–4), Gesamtbewertung (1–5), Begründung, Sicherheit der Einschätzung (1–5) |
| Erklärungen | Vertraulichkeit, eigenes Urteil, genutzte KI-Hilfsmittel |

Die Kriterien entsprechen der Folie „Bewertung im Seminar“: Leitfrage, Einordnung, Vorgehen,
Wiedergabe, Evaluation, Kontext und Klarheit.

## Regeln

- **Konkret statt pauschal.** Jede Anmerkung braucht eine Stelle (Abschnitt, Seite,
  Abbildung). Schreibt so, wie ihr selbst ein Review erhalten möchtet.
- **Vertraulichkeit.** Die begutachtete Arbeit wird nicht weitergegeben und **nicht in
  KI-Werkzeuge hochgeladen**. Wenn ihr KI für Sprachkorrektur oder Übersetzung eures
  eigenen Texts nutzt, gebt das im Abschnitt „Erklärungen“ an.
- **Auffälligkeiten.** Einen Verdacht auf ungekennzeichnete Übernahmen nicht ins Review
  schreiben, sondern per E-Mail an die Betreuung melden.
- **Nur im eigenen Ordner arbeiten.** Im Repository des anderen Teams nur `review/`
  anlegen bzw. ändern und keine Dateien der Autor:innen bearbeiten.
