# Hallo Welt!
```
schreibeZeile("Hallo Welt!").
lese().
```

# Fizzbuzz
```
für jede Zahl i von 1 bis 100, mache:
    wenn i modulo 3 gleich 0 ist und i modulo 5 gleich 0 ist, dann:
        schreibeZeile("FizzBuzz").
    sonst:
        wenn i modulo 3 gleich 0 ist, dann:
            schreibeZeile("Fizz").
        wenn aber i modulo 5 gleich 0 ist, dann:
            schreibeZeile("Buzz").
        sonst:
            schreibeZeile(i).
lese().
```

# Consolen Eingabe
```
schreibeZeile("Wie heißt du?").
die Zeichenkette Name ist leseZeile().

schreibeZeile("Wie alt bist du?").
die Zeichenkette Alter ist leseZeile().

schreibeZeile("Was ist deine Lieblingsfarbe?").
die Zeichenkette Lieblingsfarbe ist leseZeile().

schreibeZeile("____PROFIL____").
schreibeZeile(Name).
schreibeZeile(Alter).
schreibeZeile(Lieblingsfarbe).
lese().
```

# Fibonacci
```
die Funktion fib(Zahl n) vom Typ Zahl macht:
    wenn n kleiner als, oder 1 ist, dann:
        gib n zurück.

    gib (fib(n minus 2) plus fib(n minus 1)) zurück.

die Kommazahl bevor ist clock().
schreibeZeile(fib(40)).
die Kommazahl danach ist clock().

schreibeZeile("laufzeit: " plus (danach minus bevor)).
lese().
```

# Fibonacci schnell
```
die Funktion fib(Zahl n) vom Typ Zahl macht:
    gib zuZahl((phi hoch (n plus 1) plus phi) durch (phi hoch 2 plus 1)) zurück.

für jede Zahl i von 1 bis 40, mache:
    schreibeZeile(fib(i)).

schreibeZeile(clock()).
lese().
```

# Fakultät
```
die Funktion fakultät(Zahl n) vom Typ Zahl macht:
    wenn n kleiner als, oder 1 ist, dann:
        gib 1 zurück.
    sonst:
        gib (n mal fakultät(n minus 1)) zurück.
    gib 0 zurück.

die Kommazahl bevor ist clock().
schreibeZeile(fakultät(12)).
die Kommazahl danach ist clock().
schreibeZeile("laufzeit: " plus (danach minus bevor)).
lese().
```

# Netzwerk-Adresse ausrechnen
```
// _________________________ DDP ____________________________ // ________________________ C# ______________________
die Zeichenketten eingang1 sind Spalten(leseZeile(), '.').    // string eingang1 = Console.ReadLine().Split('.');
die Zeichenketten eingang2 sind Spalten(leseZeile(), '.').    // string eingang2 = Console.ReadLine().Split('.');

für jede Zahl i von 0 bis Länge(eingang1) minus 1, mache:     // for (int i = 0; i <= eingang1.Length - 1; i++) {
    die Zahl ip ist zuZahl(eingang1 an der Stelle i).         //   int ip = int.Parse(eingang1[i], NumberStyles.Integer, new CultureInfo("de-DE"));
    die Zahl sub ist zuZahl(eingang2 an der Stelle i).        //   int sub = int.Parse(eingang2[i], NumberStyles.Integer, new CultureInfo("de-DE"));

    schreibe(logisch ip und sub).                             //   Console.Write(ip & sub);

    wenn i kleiner als Länge(eingang1) minus 1 ist, dann:     //   if (i < eingang1.Length - 1) {
        schreibe(".").                                        //     Console.Write(".");
                                                              // } }
```