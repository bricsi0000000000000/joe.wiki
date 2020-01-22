1. mikro USB kábelen keresztül csatlakoztassuk az esp8266-os kártyát egy számítógéphez.

2. A Thonny programban az Interpretert állítsuk át MicroPython-ra.

![interpreter](https://github.com/bricsi0000000000000/joe/blob/master/images/thonny_interpreter.PNG)
3. Az eszközön található `boot.py` és `main.py` megnyitása.

![boot es main py](https://github.com/bricsi0000000000000/joe/blob/master/images/boot_es_main_megnyitasa.PNG)
4. Kiválasztunk egy wifi access pointot, és ennek az ssid és jelszavát beleírjuk a `boot.py` fájlban
található `ssid` és `password` változókba.
```
ssid='joe'
password = 'Abc123456'
```

5. Először a `boot.py` fájlt kell elindítani, és a Shell-be ki fogja írni ha sikeres a kapcsolat
és annak adatait.

![sikeres kapcsolat](https://github.com/bricsi0000000000000/joe/blob/master/images/boot_py.PNG)

Ha az alábbi hibaüzenetet írja ki, akkor indítsuk el újra.

![hiba üzenet](https://github.com/bricsi0000000000000/joe/blob/master/images/hiba_uzenet_boot_py.PNG)
6. A `main.py` fájlt kell elindítani.
