# Neuner

Der in Japan berühmt gewordene Zahlenrätsel-Klassiker im Gewand einer alten Tageszeitung – als einzelnes HTML-Dokument, ohne Server, ohne Tracking, ohne externe Abhängigkeiten.

**Live:** https://www.btm404.de/Neuner/

---

## Was das Spiel kann

| Bereich | Funktion |
|---------|----------|
| **Rätsel** | 9 × 9 Felder, jede Ziffer von 1 bis 9 genau einmal je Zeile, Spalte und Block; jedes Rätsel hat genau eine Lösung und ist ohne Raten lösbar |
| **Stufen** | leicht (nur Einer), mittel (dazu Paare und Block-Linie), schwer (dazu Tripel und X-Wing) |
| **Kuli und Bleistift** | Ziffern eintragen oder Notizen machen; gesetzte Ziffern entfernen dieselbe Notiz aus Zeile, Spalte und Block |
| **Hilfen** | Hervorhebung von Zeile, Spalte, Block und gleichen Ziffern, Restanzahl je Ziffer, Rückgängig, Tipp mit Technik, „Fehler zeigen“ (Schalter) |
| **Auflösung** | erst nach Rückfrage, klein und auf dem Kopf – wie in der Zeitung |
| **Teilen** | Link mit dem Rätsel, damit andere dasselbe lösen können |
| **Darstellung** | Tageszeitung auf Recyclingpapier, nachts dunkles Papier; folgt der Geräteeinstellung, im Zahnrad umschaltbar |
| **Chef kommt!** | Roter Knopf: sofort eine Tabelle statt des Spiels, das Spiel steht still; zurück mit „Zurück“ oder Esc |

---

## Bedienung

Feld antippen, dann Ziffer wählen; dieselbe Ziffer noch einmal oder der Radierer löscht. Steht eine Ziffer schon neunmal, ist sie mit dem Kuli gesperrt, bis eine davon gelöscht ist; Notizen mit dem Bleistift bleiben möglich. „Bleistift“ schaltet auf Notizen um.
Tastatur: Pfeiltasten wählen ein Feld, 1–9 schreiben, Entf oder Rücktaste löschen, N oder Enter wechseln zwischen Kuli und Bleistift, Strg+Z macht rückgängig.
„Teilen“ erzeugt einen Link mit dem Rätsel hinter „#“ – nie mit Ihren Eingaben oder der Lösung. Dieser Teil wird nicht an einen Server übertragen.
Das Spiel läuft ausschließlich im Browser; es wird nichts gespeichert und nichts übertragen. Lädt die Seite neu, ist der Fortschritt weg.

---

## Annahmen & Grenzen

- Die Rätsel entstehen im Browser: ein volles Gitter per Rückverfolgung mit Zufall, dann werden Vorgaben paarweise punktsymmetrisch entfernt, solange genau eine Lösung bleibt.
- Die Stufe richtet sich nach der schwersten Technik, die ein Mensch braucht – nicht nach der Zahl der Vorgaben. Ein Bewerter löst jedes Rätsel Schritt für Schritt; passt die Stufe nicht, entsteht ein neues.
- Richtwerte: leicht 36–41 Vorgaben, mittel 28–38, schwer 22–40.
- „Schwer“ braucht auf langsamen Geräten beim ersten Mal einige Sekunden; danach liegt je Stufe ein Rätsel im Hintergrund bereit.
- Zufallsquelle: `crypto.getRandomValues` mit Verwerfungsverfahren, Mischen nach Fisher–Yates.
- Bewusst ohne Uhr, Bestzeiten und Bestenliste.
- Privates, nicht kommerzielles Angebot.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Papierstruktur als SVG-Filter, Gitter und Symbole selbst gezeichnet; Kernfunktion vollständig offline lauffähig.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- Strenge Content Security Policy: Die Seite darf nichts von außen nachladen.
- Hell- und Dunkelmodus (folgt der Geräteeinstellung, im Zahnrad umschaltbar).
- `index.html` ist minifiziert.

---

## Schriften

Grenze Gotisch – © 2020 The Grenze Gotisch Project Authors; Old Standard TT – © 2011 The Old Standard Project Authors; Kalam – © 2014 Indian Type Foundry. Alle unter der SIL Open Font License 1.1.
Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten – auch an Logo, Favicon, Grafiken, Texten und Gestaltung sowie an den Zeichen „btm404“ und „tangomike“; jede Verwendung, auch auszugsweise oder zum Training von Software, nur mit schriftlicher Genehmigung. Siehe [LICENSE](LICENSE).
Kontakt, Lob und Tadel: operator@btm404.de
[Übersicht & Datenschutz](https://www.btm404.de/)
