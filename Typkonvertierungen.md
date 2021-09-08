# Typkonvertierungs-Funktionen
wandeln Variablen oder Literale eines Typs in einen anderen um (z.B. Zahl zu Kommazahl).
In der Deutschen Programmiersprache gibt es keine impliziten Typkonvertierungen, es ist also unmöglich so etwas zu tun:

`die Zahl x ist 1,0. //Fehler: die Typen 'Zahl' und 'Kommazahl' stimmen nicht überein`

Stattdessen müssen Variablen und Literale explizit durch eingebaute Funktionen konvertiert werden:

`die Zahl x ist zuZahl(1,0). //ok`

Die eingebauten Funktionen zur Typkonvertierung sind benannt nach dem Schema zu<Typ>.
Typkonvertierungen zu Arrays sind nicht gegeben, da es keinen Sinn macht etwas zu einem Array zu machen, was noch keiner ist.

Alle Typkonvertierungs-Funktionen sowie ihre Sonderfälle (recht viele) sind hier aufgeführt:


- ## zuZahl
<pre>
die Zahl x ist zuZahl(15). //Zahl zu Zahl verändert nichts
die Zahl x ist zuZahl(15,69). //x ist 15. Alle Nachkommastellen werden abgeschnitten      
die Zahl x ist zuZahl('E'). //x ist 69. Buchstaben werden zu der ihnen entsprechenden utf-8 Zahl (nachzulesen <a href="https://www.utf8-chartable.de/">hier</a>)
die Zahl x ist zuZahl(wahr). //x ist 1
die Zahl x ist zuZahl(falsch). //x ist 0
die Zahl x ist zuZahl("420"). //x ist 420. Wenn der Text nicht in eine Zahl umgewandelt werden kann (z.B. "hi") gibt es einen Laufzeitfehler
die Zahl x ist zuZahl(["amogus"; "Hallo"; "Hurensohn"]). //x ist 3. Arrays werden zu ihrer Länge.  Das gilt für Arrays jeden Typs.
</pre>  

- ## zuKommazahl
<pre>
die Kommazahl x ist zuKommazahl(15). //x ist 15,0
die Kommazahl x ist zuKommazahl(15,69). //x ist 15,69. Kommazahl zu Kommazahl verändert nichts      
die Kommazahl x ist zuKommazahl('E'). //x ist 69,0. Buchstaben werden zu der ihnen entsprechenden utf-8 Zahl (nachzulesen <a href="https://www.utf8-chartable.de/">hier</a>)
die Kommazahl x ist zuKommazahl(wahr). //x ist 1,0
die Kommazahl x ist zuKommazahl(falsch). //x ist 0,0
die Kommazahl x ist zuKommazahl("420,69"). //x ist 420,69. Wenn der Text nicht in eine Kommazahl umgewandelt werden kann (z.B. "amogus") gibt es einen Laufzeitfehler
die Kommazahl x ist zuKommazahl(["amogus"; "Hallo"; "Hurensohn"]). //x ist 3,0. Arrays werden zu ihrer Länge.  Das gilt für Arrays jeden Typs.
</pre>  

- ## zuBoolean
<pre>
der Boolean x ist zuBoolean(0). //x ist falsch. 0 wird zu falsch, alles andere zu wahr
der Boolean x ist zuBoolean(0,0001). //x ist wahr. Jede Kommazahl außer 0,0 wird zu wahr       
der Boolean x ist zuBoolean('E'). //x ist falsch. 'w' wird zu wahr, alles andere zu falsch
der Boolean x ist zuBoolean(wahr). //x ist wahr. Boolean zu Boolean verändert nichts
der Boolean x ist zuBoolean("wahr"). //x ist wahr. Alles außer "wahr" und "falsch" führt zu einem Laufzeitfehler
der Boolean x ist zuBoolean("falsch"). //x ist falsch. Alles außer "wahr" und "falsch" führt zu einem Laufzeitfehler
</pre>

- ## zuBuchstabe
<pre>
der Buchstabe x ist zuBuchstabe(69). //x ist 'E'. Zahlen werden zu dem ihnen entsprechenden utf-8 Zeichen (nachzulesen <a href="https://www.utf8-chartable.de/">hier</a>)
der Buchstabe x ist zuBuchstabe(69,5737). //x ist 'E'. Kommazahlen werden zur Zahl und dann zu dem ihnen entsprechenden utf-8 Zeichen (nachzulesen <a href="https://www.utf8-chartable.de/">hier</a>)       
der Buchstabe x ist zuBuchstabe('E'). //x ist 'E'. Buchstabe zu Buchstabe ändert nichts
der Buchstabe x ist zuBuchstabe(wahr). //x ist 'w'. Es macht Sinn, egal was manche einem erzählen wollen (Ich sehe dich an, Leon!)
der Buchstabe x ist zuBuchstabe(falsch). //x ist 'f'.
der Buchstabe x ist zuBuchstabe("Hallo"). //x ist 'H'. Von Text wird immer der erste Buchstabe genommen
</pre>

- ## zuText
<pre>
der Text x ist zuText(69). //x ist "69".
der Text x ist zuText(69,5737). //x ist "69,5737"     
der Text x ist zuText('E'). //x ist "E"
der Text x ist zuText(wahr). //x ist "wahr". Es macht Sinn, egal was manche einem erzählen wollen (Ich sehe dich an, Leon!)
der Text x ist zuText(falsch). //x ist "falsch".
der Text x ist zuText("Hallo"). //x ist "Hallo". Text zu Text ändert nichts
der Text x ist zuText(["amogus"; "Hallo"; "Hurensohn"]). //x ist "["amogus"; "Hallo"; "Hurensohn"]". Das gilt für Arrays jeden Typs.
</pre>