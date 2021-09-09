# basis funktionen
- ## Console.Write()
  `schreibe(x).`

- ## Console.WriteLine()
  `schreibeZeile(x).`

- ## Console.Read()
  `die Zeichenkette x ist lese().`

- ## Console.ReadLine()
  `die Zeichenkette x ist leseZeile().`

- ## (DateTime.UtcNow - Process.GetCurrentProcess().StartTime.ToUniversalTime()).TotalMilliseconds / 1000.0
  `die Kommazahl x ist clock().`

- ## array.Length
  `die Zahl x ist Länge([2; 4]). // 2`

- ## Thread.Sleep((int)(x * 1000));
  `warte(1,0).`

# Funktionen

- ## Deklarieren
  ### ohne parameter
  ```
  die Funktion foo() macht:
    <Anweisungen>.
  ```
  ### mit parameter:
  ```
  die Funktion foo(Zahl x, Zeichenkette y, Boolean z) macht:
    <anweisung>
  ```
  ### mit Rückgabewert
  ```
  die Funktion foo() vom Typ Zahl macht:
    <Anweisungen>.
    gib 2 zurück.
  ```

- ## Aufrufen
  ### ohne parameter
  ```
  foo().
  ```
  ### mit parameter:
  ```
  foo(x, y, z).
  ```