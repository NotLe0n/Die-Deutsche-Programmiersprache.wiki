# Typen

## Variablen Deklaration
Durch die Variablen Deklaration können Werte gespeichert und durch ihren Namen manipuliert und zurückgegeben werden.
Eine Variablen Deklaration sieht so aus:

`<Artikel> <Typname> <Variablen Name> ist <Wert>.`

## Einfache Datentypen

| Artikel | Typname | Wertebereich | Beispiel |
| ------- | ------- | ------------ | -------- |
| die | Zahl | *-2.147.483.648* bis *2.147.483.648* | `die Zahl x ist 69.` |
| die | Kommazahl | *-1,79769313486232x10^308* bis *1,79769313486232x10^308* mit 16 Dezimalstellen | `die Kommazahl x ist 6,5.` |
| der | Boolean | *wahr* oder *falsch* | `der Boolean x ist wahr.`<br><br>`der Boolean x ist wahr wenn y größer als 2 ist.`<br><br>`der Boolean x ist falsch wenn y größer als 2 ist.` |
| der | Text | *beliebig groß* | `der Text x ist "abc".` |
| der | Buchstabe | *0* - *65535* | `der Buchstabe x ist 'd'.` |

**Achtung: Das Dezimaltrennzeichen ist kein Punkt, sondern ein Komma!**

**Es gibt keinen null/nil Typ**
***
## Arrays

Die Größe eines Arrays wird bei der deklaration festgelegt und kann nicht verändert werden. Die einzelnen Werte eines Arrays werden durch Strichpunke getrennt. Indexierung erfolgt durch den `an der Stelle` operator:\
 `die Zahl y ist array an der Stelle 3.`

| Artikel | Typname | Beispiel |
| ------- | ------- | -------- |
| die | Zahlen | `die Zahlen x sind [3; 1; 4].` |
| die | Kommazahlen | `die Kommazahlen x sind [6,5; 3,4; 0,0].` |
| die | Booleans | `die Booleans x sind [wahr; falsch; wahr].` |
| die | Texte | `die Texte x sind ["hi"; "coole Programmiersprache"; "foo"].` |
| die | Buchstaben | `die Buchstaben x sind ['g'; '⊻'; '3'].` |

Man kann auch Arrays mit einer bestimmten Anzahl von Standartwerten initialisieren: `die Zahlen x sind 10 Stück.` (=> [0; 0; 0; 0; 0; 0; 0; 0; 0; 0])
