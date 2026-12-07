# ChordPro-Befehle

Songbook verwendet eine bewusst begrenzte, lokale ChordPro-Syntax. Die Quelldatei bleibt beim Ansehen und Transponieren unverändert.

## Akkorde

Akkorde stehen in eckigen Klammern unmittelbar vor der Silbe oder dem Wort, über dem sie erscheinen sollen.

```chordpro
[G]Über[Em]all [C]klingt Mu[D]sik
```

- `[C]`, `[G7]`, `[Cmaj7]`, `[D/F#]` und `[Am]` sind typische Akkorde.
- Mehrere Akkorde können nebeneinander stehen, zum Beispiel `[G][D][Em][C]`.
- Akkorde innerhalb eines Wortes werden am ursprünglichen Zeichenanker angezeigt.
- Slash-Akkorde und gebräuchliche Erweiterungen werden beim Transponieren berücksichtigt.
- Unbekannte Symbole bleiben sichtbar. Taktzeichen und Rhythmusangaben wie `[|]`, `[||:]`, `[:||]`, `[.]` oder `[N.C.]` werden nicht als Akkorde transponiert.
- Nashville-Zahlen wie `[1]`, `[4/1]` oder `[6m7]` werden bei bekannter Tonart verarbeitet.

Eine nicht geschlossene Klammer oder eine leere Akkordklammer erzeugt einen Hinweis in der Vorschau.

## Liedinformationen

Direktiven stehen in geschweiften Klammern auf einer eigenen Zeile.

| Langform | Kurzform | Darstellung |
|---|---|---|
| `{title: Titel}` | `{t: Titel}` | Liedüberschrift |
| `{subtitle: Untertitel}` | `{st: Untertitel}` | Untertitel |
| `{artist: Interpret}` | – | Interpret |
| `{composer: Name}` | – | Komponist |
| `{lyricist: Name}` | – | Liedtexter |
| `{key: G}` | – | Tonart; für Transposition und Nashville-Zahlen |
| `{time: 6/8}` | – | Taktangabe |
| `{tempo: 72}` | – | Tempo |
| `{capo: 3}` | – | Capo |
| `{copyright: Text}` | – | Copyright-Hinweis unten |
| `{footer: Text}` | – | Fußzeile unten |
| `{ccli: Nummer}` | – | CCLI-Angabe |
| `{ccli_license: Nummer}` | – | CCLI-Lizenz |
| `{album: Name}` | – | Album |
| `{year: 2026}` | – | Erscheinungsjahr |

Mehrere Angaben desselben Metadatyps werden gesammelt dargestellt.

## Kommentare und Hervorhebungen

```chordpro
{comment: Solo}
{c: Zwischenspiel}
{highlight: Achtung}
```

Unterstützte Namen und Aliase:

- `{comment: ...}`, `{c: ...}`
- `{comment_italic: ...}` und `{comment_box: ...}`
- `{highlight: ...}`
- `{ci: ...}` und `{cb: ...}` werden wie Kommentare behandelt

Normale Kommentarzeilen beginnen mit `#` und werden in der Anzeige ausgelassen.

## Abschnitte

```chordpro
{start_of_chorus}
{soc}
Refraintext
{end_of_chorus}
{eoc}
```

### Unterstützte Abschnittspaare

| Abschnitt | Anfang | Ende |
|---|---|---|
| Refrain | `{start_of_chorus}` oder `{soc}` | `{end_of_chorus}` oder `{eoc}` |
| Strophe | `{start_of_verse}` oder `{sov}` | `{end_of_verse}` oder `{eov}` |
| Bridge | `{start_of_bridge}` oder `{sob}` | `{end_of_bridge}` oder `{eob}` |
| Tabulatur | `{start_of_tab}` oder `{sot}` | `{end_of_tab}` oder `{eot}` |

Ohne eigene Bezeichnung zeigt Songbook die deutschen Überschriften **Refrain**, **Strophe**, **Bridge** oder **Instrumental**.

Eine Abschnittsbezeichnung kann in geschweiften Klammern gesetzt werden:

```chordpro
{soc: Refrain}
{sov: label="Strophe 2"}
```

Im Tabulaturbereich werden Zeilen nicht als normale Liedzeilen interpretiert. Akkordklammern innerhalb von Tabulaturzeilen bleiben als Text erhalten, zum Beispiel `E|--[5]--`.

## Seitenwechsel

```chordpro
{new_page}
{np}
```

Beide Formen erzeugen in der Anzeige einen Abstand. Es gibt keine feste Seitengröße oder Seitennummerierung.

## Nicht unterstützte Direktiven

- Unbekannte Direktiven ohne `x_` werden unverändert als Literalzeile angezeigt und erzeugen einen Hinweis.
- Direktiven, deren Name mit `x_` beginnt, werden beim Anzeigen ausgelassen, zum Beispiel `{x_custom: Wert}`.
- Die vollständige ChordPro-Implementierung mit allen Standard-Direktiven ist nicht eingebunden.
- Nicht geschlossene oder falsch geschachtelte Abschnitte erzeugen Hinweise. Der Quelltext wird trotzdem vollständig erhalten.

## Beispiel

```chordpro
{title: Beispiellied}
{subtitle: Eine kurze Demonstration}
{artist: Meine Band}
{key: G}
{tempo: 96}
{time: 4/4}
{capo: 2}

{sov: label="Strophe"}
[G]Überall [D]klingt die Mu[C]sik

{soc}
[G]Das ist der [D]Refrain
[Em]Sing mit [C]uns
{eoc}

{sot}
e|-----3---2---|
B|---3---3-----|
{eot}

{comment: Ende}
```
