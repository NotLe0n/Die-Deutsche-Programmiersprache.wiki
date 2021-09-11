### **DDP stellt einige Funktionen zum lesen und bearbeiten von Dateien zur verfügung.**

## Funktionen:
- ### existiertDatei(Text pfad) : Boolean
  Schaut ob die Datei an dem gegebenen Pfad existiert

- ### leseDatei(Text pfad) : Text
  Gibt den inhalt von der Datei an dem gegebenen Pfad als Text zurück
  Wenn die Datei nicht existiert wird eine Fehlermeldung zurückgegeben

- ### leseBytes(Text pfad) : Zahlen
  Gibt den inhalt von der Datei an dem gegebenen Pfad als Zahlen Array (≥0 und ≤255) zurück

- ### schreibeDatei(Text pfad, Text inhalt)
  Wenn die Datei existiert wird der Inhalt der Datei an dem gegebenen Pfad durch den `inhalt` Argument ersetzt
  Wenn die Datei nicht existiert wird eine neue Datei an dem gegebenen Pfad mit dem Inhalt des `inhalt` Argument erstellt.

- ### schreibeBytes(Text pfad, Zahlen bytes)
  Wenn die Datei existiert wird der Inhalt der Datei an dem gegebenen Pfad durch den `bytes` Argument (≥0 und ≤255) ersetzt
  Wenn die Datei nicht existiert wird eine neue Datei an dem gegebenen Pfad mit dem Inhalt des `bytes` Argument  (≥0 und ≤255) erstellt.

- ### bearbeiteDatei(Text pfad, Text inhalt)
  Wenn die Datei existiert wird der Wert des `inhalt` Arguments am Ende der Datei hinzugefügt.
  Wenn die Datei nicht existiert wird eine Fehlermeldung zurückgegeben

- ### bearbeiteBytes(Text pfad, Zahlen bytes)
  Wenn die Datei existiert wird der Wert des `bytes` Arguments am Ende der Datei hinzugefügt.
  Wenn die Datei nicht existiert wird eine Fehlermeldung zurückgegeben