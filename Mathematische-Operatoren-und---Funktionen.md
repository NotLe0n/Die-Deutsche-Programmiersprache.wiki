# Mathematische Operatoren

## Grundrechenoperatoren
| Operator | Bedeutung | Beispiel |
| -------- | --------- | -------- |
| `plus` | Addition<br>Text Konkatenation | `num plus 1.`<br>`str plus "hi".` |
| `minus` | Subtraktion | `num minus 1.` |
| `mal` | Multiplikation | `num mal 2.` |
| `durch` | Division | `num durch 2.` |
| `modulo` | Rest | `num modulo 4.` |
| `hoch` | Potenz | `num hoch 2.` |
| `wurzel von` | Wurzelziehen | `2. Wurzel von num.` |
| `ln` | Natürlicher Logarithmus | `ln num.` |
| `Betrag von` | Betrag/Absolutwert/abs | `Betrag von num.` 

## Bitweise Operatoren
| Operator | Bedeutung | Beispiel |
| -------- | --------- | -------- |
| `nach links verschoben` | Bitshift nach links | `num um 1 bit nach links verschoben.` |
| `nach rechts verschoben` | Bitshift nach recht | `num um 1 bit nach rechts verschoben.` |
| `logisch und` | Logische UND Verknüpfung | `logisch num und 5.` |
| `logisch oder` | Logische ODER Verknüpfung | `logisch num oder 5.` |
| `logisch kontra` | Logische XOR Verknüpfung | `logisch num kontra 5.` |
| `logisch nicht` | Logische NICHT Verknüpfung | `logisch nicht num.` |

## Mathematische Konstanten
| Bezeichnung | Wert |
| -------- | --------- |
| pi | 3,141592653589793 |
| e | 2,718281828459045 |
| tau | 6,283185307179586 |
| phi | 1,6180339887 | 


## Mathematische Funktionen

| Bezeichnung | Parameter | Rückgabetyp | Funktion |
| ----------- | --------- | ----------- | -------- |
| `Min(Zahl a, Zahl b)` | `a`: Erste Zahl<br>`b`: Zweite Zahl | Zahl | Gibt die kleinere Zahl zurück. |
| `Min(Kommazahl a, Kommazahl b)` | `a`: Erste Zahl<br>`b`: Zweite Zahl | Kommazahl | Gibt die kleinere Kommazahl zurück. |
| `Max(Zahl a, Zahl b)` | `a`: Erste Zahl<br>`b`: Zweite Zahl | Zahl | Gibt die größere Zahl zurück. |
| `Max(Kommazahl a, Kommazahl b)` | `a`: Erste Zahl<br>`b`: Zweite Zahl | Kommazahl | Gibt die größere Kommazahl zurück. |
| `Clamp(Zahl a, Zahl b, Zahl c)` | `a`: Eingabe Wert<br>`b`: Der minimale Wert <br>`c`: Der maximale Wert| Zahl | Wenn `a` kleiner als `b` ist wird `b` zurückgegeben.<br>Wenn `a` größer als `c` ist wird `c` zurückgegeben.<br>Wenn `a` zwischen `b` und `c` liegt wird `a` zurückgegeben |
| `Clamp(Kommazahl a, Kommazahl b, Kommazahl c)` | `a`: Eingabe Wert<br>`b`: Der minimale Wert <br>`c`: Der maximale Wert| Kommazahl | Wenn `a` kleiner als `b` ist wird `b` zurückgegeben.<br>Wenn `a` größer als `c` ist wird `c` zurückgegeben.<br>Wenn `a` zwischen `b` und `c` liegt wird `a` zurückgegeben |
| `Trunkiert(Kommazahl a)` | `a`: Die Zahl die Trunkiert werden soll| Kommazahl | Entfernt alle Nachkommastellen |
| `Rund(Kommazahl a, Zahl b)` | `a`: Die Zahl die gerundet werden soll <br>`b`: Auf wie viele Stellen gerudet werden soll| Kommazahl | Rundet die Kommazahl |
| `Decke(Kommazahl a)` | `a`: Die Zahl die gerundet werden soll | Kommazahl | Rundet die Kommazahl auf |
| `Boden(Kommazahl a)` | `a`: Die Zahl die gerundet werden soll | Kommazahl | Rundet die Kommazahl ab |


## Trigonometrische Funktionen
- `Sinus von num`
- `Kosinus von num`
- `Tangens von num`
- `Arkussinus von num`
- `Arkuskosinus von num`
- `Arkustangens von num`
- `Hyperbelsinus von num`
- `Hyperbelkosinus von num`
- `Hyperbeltangens von num`