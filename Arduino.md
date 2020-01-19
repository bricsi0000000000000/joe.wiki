## Arduino UNO

### buzzer.ino

Ez a fájl kezeli a passive buzzert.

A 7-es pin-en kommunikál kifele (`buzzer_pin`) és a 9-es pin-en befele (`buzzer_in`).

A `setup()` függvényben beállítom a 2 pin-t.

A `loop()` függvényben pedig amíg jel érkezik a `buzzer_in`-re, megszólaltatja a buzzert.