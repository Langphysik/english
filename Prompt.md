# Prompt-Baustein für die English-App

Am Ende eines Englischgesprächs mit Claude diesen Text in den Chat kopieren. Die Antwort komplett markieren, kopieren und in der App unter **Import** einfügen.

```
Bitte fasse unser Englischgespräch für meine Lern-App zusammen. Antworte NUR mit dem Block unten, ohne weiteren Text davor oder danach, genau in diesem Format:

=== ENGLISH-SESSION ===
Datum: JJJJ-MM-TT
Dauer: <Minuten als Zahl, geschätzt>
Themen: <Thema 1>, <Thema 2>
Niveau: <geschätztes Niveau A1–C2>
Highlight: <ein motivierender Satz auf Deutsch, was heute gut lief>

[Wörter]
<englisches Wort oder Ausdruck> | <deutsche Bedeutung> | <kurzer englischer Beispielsatz>

[Fehler]
<mein fehlerhafter Satz> | <korrigierter Satz> | <kurze Erklärung auf Deutsch> | <Kategorie>
=== ENDE ===

Regeln:
- [Wörter]: 5 bis 15 Wörter oder Redewendungen, die im Gespräch neu für mich waren, die ich gesucht habe oder die mir weiterhelfen. Keine Grundwörter.
- [Fehler]: alle echten Fehler, die ich gemacht habe, jeweils mein Originalsatz und die Korrektur. Höchstens 15.
- Kategorie ist genau eine von: Zeitformen, Präpositionen, Artikel, Wortstellung, Wortwahl, Grammatik, Aussprache, Rechtschreibung, Sonstiges.
- Jeder Eintrag steht in einer eigenen Zeile, die Teile werden mit | getrennt. Kein | innerhalb der Texte.
- Wenn es keine Fehler gab, lass den Abschnitt [Fehler] leer.
```

Tipp: Den Prompt gibt es auch direkt in der App (Import-Tab, Knopf „Prompt kopieren“).
