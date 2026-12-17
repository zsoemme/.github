<!-- Org-Standard aus segira/release-management gemeinsam/vorlagen/pull_request_template.md (Stand ce30f41). Dort ändern, nicht hier. -->

## Was und warum

<!-- Was ändert dieser PR, und warum? Ein bis drei Sätze. Verweis auf Issue oder Plan, falls vorhanden. -->

## Wie geprüft

<!-- Lokal gelaufene Tests, Gates, Sichtprobe. Bei UI: Screenshot ohne Personendaten. -->

## Checkliste

- [ ] Tests und Linter laufen lokal grün
- [ ] Neue oder geänderte Funktion: Test dazu
- [ ] Falls zutreffend (Repo mit Neuigkeiten-Prüfung): Neuigkeit zur sichtbaren Neuerung angelegt, sonst Label `ohne-neuigkeit`
- [ ] Falls zutreffend (Repo mit i18n-Katalog): UI-Texte über den Katalog, kein fester Text im Code
- [ ] Keine Geheimnisse, Zugangsdaten oder Personendaten im Diff
- [ ] Den Default-Branch nicht von Hand in diesen Zweig gezogen (macht die Merge-Steuerung)
