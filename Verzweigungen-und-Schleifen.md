# Verzweigungen
- ## if
  ```
  wenn 4 minus 2 gleich 2 ist, dann:
      <anweisung>.
  ```
    
- ## else
  ```
  wenn 4 minus 2 gleich 2 ist, dann:
      <anweisung>.
  sonst:
      <anweisung>.
  ```

- ## else if
  ```
  wenn 4 minus 2 gleich 2 ist, dann:
      <anweisung>
  wenn aber 1 plus 1 gleich 2 ist, dann:
      <anweisung>.
  sonst:
      <anweisung>.
  ```

- ## switch-case
  ```
  überprüfe x:
    falls 1:
      <anweisung>.
    falls 2:
      <anweisung>.
    falls 3:
      <anweisung>.
    sonst:
      <anweisung>.
  ```

# Schleifen
- ## for
  Alle werte sind inklusiv.
  ### Hochzählende
  ```
  für jede Zahl i von 1 bis 100, mache:
      <anweisung>.
  ```
  ### Runterzählende
  ```
  für jede Zahl i von 100 bis 1 mit schrittgröße -1, mache:
      <anweisung>.
  ```
  ### Eigene Schrittgröße
  ###### `mit Schrittgröße n` ist optional. Standartmäßig ist die Schrittgröße +1. 
  ```
  für jede Zahl i von 1 bis 100 mit schrittgröße 4, mache:
      <anweisung>.
  ```
  - ###### in c#:
    ```
    for (int i = 1; i <= 100; i += 4) {
        <anweisung>;
    }
    ```

- ## while
  ```
  solange i gleich 5 ist, mache:
      <anweisung>.
  ```

- ## do-while
  ```
  mache:
      <anweisung>.
  solange i gleich 5 ist.
  ```