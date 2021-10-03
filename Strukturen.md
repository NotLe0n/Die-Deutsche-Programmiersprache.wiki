# Strukturen
Die Deutsche Programmiersprache unterstützt simple Benutzerdefinierte Strukturen um Daten sinnvoll zusammenzufassen.

Eine Strukturdefinition sieht so aus:
```
die Struktur Vektor2 beschreibt:
    Zahl x ist 0,
    Zahl y ist 0
```
Die einzelnen Felder einer Strukturdefinition werden durch Kommas getrennt.
Sobald kein Komma mehr folgt oder die Einrückung wieder niedriger wird endet die Strukturdefinition.
Nach dem letzten Feld darf kein Komma folgen.
Artikel sind nicht nötig, jedoch ein Standardwert für jedes Feld.

Ein Strukturliteral sieht so aus:
```
die Vektor2 Struktur vektor1 ist Vektor{}. //x = 0, y = 0
die Vektor2 Struktur vektor2 ist Vektor{x: 69; y: 420}. //x = 69, y = 420
die Vektor2 Struktur vektor3 ist Vektor{y: 20}. //x = 0, y = 20 
```
Wenn das Literal leer ist werden die Standardwerte der Struktur verwendet.
Optional kann man auch für jedes Feld (oder nur für einige) einen Wert angeben.

Auf die einzelnen Felder wird so zugegriffen:
```
die Vektor2 Struktur vektor ist Vektor2{}.
die Zahl z ist x von vektor. //z = 0
```
Und sie können so verändert werden:
```
die Vektor2 Struktur vektor ist Vektor2{}.
x von vektor ist 7. //x = 7, y = 0
```

Es sind auch geschachtelte Strukturen möglich:
```
die Struktur Vektor2 beschreibt:
    Zahl x ist 0,
    Zahl y ist 0

die Struktur Rechteck beschreibt:
    Vektor2 position ist Vektor2{},
    Vektor2 größe ist Vektor2{x: 10; y: 10}
```
Aber Strukturen dürfen sich nicht selbst enthalten:
```
die Struktur Vektor2 beschreibt:
    Zahl x ist 0,
    Zahl y ist 0,
    Vektor2 v ist Vektor2{} //Fehler: die Struktur 'Vektor2' existiert noch nicht
```

Wenn man Arrays aus Strukturen erstellen möchte verwendet man einfach den Plural:
```
die Vektor Strukturen vektoren sind [Vektor2{}; Vektor2{x: 69}].
```