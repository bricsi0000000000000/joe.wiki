Ezen a hardware-en egy webszerver fut.

A kártya Wi-Fi-n keresztül kapcsolódik egy routerhez.

Ahhoz hogy el tudjuk érni a webszerveren futó weblapot, nekünk is ugyan arra a wifire kell kapcsolódnunk.

Ez után ha beírjuk a kártya IP címét a böngészőbe, látni fogjuk a rajta futó honlapot.

A kártya állomásként van beállítva, nem pedig hozzáférési pontként.

---

### boot.py

A boot.py fájl olyan információkat tartalmaz, amelyeket csak egyszer kell futtatni a rendszerindításkor.
Ez magában foglalja a könyvtárak, hálózati hitelesítő adatok, és tűbeállítások, valamint a hálózathoz való csatlakozási és egyéb konfigurációkat.

Beállítjuk annak a wifinek az ssid és jelszavát, amihez csatlakozni fogunk.

```
ssid = 'joe'
password = 'Abc123456'
```

Ezután a script kapcsolódik a wifihez. Ha sikeres volt a kapcsolat, kiírja hogy *Sikeres kapcsolat* és a kapcsolat adatait.

```
station = network.WLAN(network.STA_IF)
station.active(True)
station.connect(ssid, password)
while station.isconnected() == False:
    pass
print('Sikeres kapcsolat')
print(station.ifconfig())
```

![kapcsolat adatai](https://github.com/bricsi0000000000000/joe/blob/master/images/boot_py.PNG)

---

### main.py

A main.py fájl tartalmazza azt a kódot, amely a webkiszolgálót futtatja a fájlok kiszolgálásához az ügyféltől kapott kérések alapján.

Ebben a fájlban először definiálom a pin-eket.

```
DIN = Pin(4, Pin.OUT) #D2 - szürke
CLK = Pin(2, Pin.OUT) #D4 - fekete
CS = Pin(0, Pin.OUT)  #D3 - fehér

MOZOG = Pin(14, Pin.IN) #D5
HANG = Pin(12, Pin.OUT) #D6
```

A D2, D3... az esp-n lévő pinek.
A MicroPython máshogy kezeli a pin-eket, ezért vannak odakommentelve hogy fizikálisan melyik pin melyik.
A szín ami a pin-ek mellé van írva az pedig annak a drótnak a színe ami oda van bekötve.

Utána a ledmátrixon megjelenő képek vannak definiálva.
Minden ilyen kép egy byte tömbben van eltárolva, amiben 8 darab hexadecimális szám található.
Minden ilyen szám az adott sornak az értéke.

```
mosoly = bytes([0x00, 0x40, 0x8c, 0x9e, 0x9e, 0x8c, 0x40, 0x00])
szomor = bytes([0x00, 0x80, 0x4c, 0x5e, 0x5e, 0x4c, 0x80, 0x00])
ehesseg = bytes([0x00, 0x40, 0x4c, 0x5e, 0x5e, 0x4c, 0x40, 0x00])
szomlyassag = bytes([0x00, 0x40, 0xe6, 0xaf, 0xaf, 0xe6, 0x40, 0x00])
death = bytes([0x00, 0x42, 0x24, 0x18, 0x18, 0x24, 0x42, 0x00])
gonosz = bytes([0x00, 0x81, 0x9a, 0xbc, 0xbc, 0x9a, 0x81, 0x00])
```

Alatta van implementálva a ledmátrix vezérlője, amit a `writeByte(DATA)` és a `write(address, dat)` függvények valósítanak meg.
Az `init()` függvény pedig beállítja a ledmátrixot alaphelyzetbe.

Ahhoz hogy a korábban definiált képeket meg lehessen jeleníteni, végig kell menni mind a 8 soron és kirajzolni az adott sort.
Ezért minden képhez definiálva van egy függvény ami ezt megteszi.

```
def mosolyog():
     for i in range(1, 9):
        write(i, mosoly[i - 1])
```

A `web_page()` függvény egy html kódot ad vissza, ami maga a honlap.
Itt azért van egy sorban az egész kód, mert máshogy nem engedte az eszköz. Fájlból beolvasni se engedi.

A következő 3 sor felelős a kliens szerver kapcsolat kiépítéséért.

```
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.bind(('',80))
s.listen(5)
```

Végül, egy végtelen ciklus kezeli a honlap és az esp közötti adatok forgalmának lebonyolítását.

Az elején az alábbi 3 sor lekéri a honlaptól a kérést

```
conn, addr = s.accept()
#print('Kliens IP: %s' % str(addr))
request = conn.recv(1024)
request = str(request)
```

És a ciklus legvégén pedig elküli azt

```
response = web_page()
conn.send('HTTP/1.1 200 OK\n')
conn.send('Content-Type: text/html\n')
conn.send('Connection: close\n\n')
conn.sendall(response)
conn.close()
```

A ciklus közepében található a szenzorok kezelése és a honlapról átadott adatok feldolgozása.
A javascript kódban egy `XMLHttpRequest` segítségével küldi el a kedv, éhség, szomjúság, fáradtság és az alvás értékét.
```
var xhr = new XMLHttpRequest();
xhr.open("GET", act_vibe + ";" + act_hunger + ";" + act_thirst + ";" + act_tired + ";" + is_sleeping, true);
xhr.send();
```

Ezeket dolgozza fel az alábbi pár sor.

```
splitted_by_space = request.split(' ')
datas = splitted_by_space[1][1:].split(';')

act_vibe = datas[0]
act_hunger = datas[1]
act_thirst = datas[2]
act_tired = datas[3]
```

Utána látható ezeknek az adatoknak a kiértékelése, és a szenzorok működtetése.

A ledmátrixon megjelenő képek az űrlény kedvétől, éhségétől és szomlyúságától függően változik.
Ha a kedve lement 0-ra akkor meghalt.
```
if(int(act_vibe) <= 0):
    dead()
```
Ha eldöntik Joe-t, akkor a passive buzzer szólal meg. Ezt a tilt switch érzékeli.
Ilyenkor az Arduino-nak küld jelet az esp, és a buzzer megszólaltatása ott történik.

```
 if(MOZOG.value() == 1):
    merges()
    HANG.value(1)
else:
    HANG.value(0)
```

Ha ezek egyike se történik meg, akkor történik a honlapról érkező adatok kiértékelése.
Ha a jés az éhség is a `max_stat` felénél több, akkor megnézi hogy a kedv értéke több e mint a
`max_stat` 2/3-a. Ha igen akkor mosolyog. Ha az 1/3-a és a 2/3-a között van, akkor szomorú. Ha az 1/3-a alatt van
akkor mérges lesz.

```
if(int(act_thirst) >= 200 and int(act_hunger) >= 200):
    if(int(act_vibe) >= 266):
        mosolyog()
    elif (int(act_vibe) < 266 and int(act_vibe) >= 133):
        szomoru()
    else:
        merges()
```

Ha a jértéke a `max_stat` felénél kisebb és az éhség értéke a `max_stat` felénél több, akkor szomlyas.
Ha ez fordítva van akkor éhes.
Ha pedig mind a 2 a `max_stat` felénél kevesebb, akkor merges.

```
elif(int(act_thirst) < 200 and int(act_hunger) >= 200):
    szomlyas()
elif(int(act_hunger) < 200 and int(act_thirst) >= 200):
    ehes()
elif(int(act_hunger) < 200 and int(act_thirst) < 200):
    merges()
```

A `max_stat` értéke 400. Erre a javascript részben térek ki részletesebben.

Ez az egész egy try-catch blokkba van rakva, mivel a honlaphoz való csatlakozáskor nem kap rögtön adatot az eszköz és ilyenkor
nem tud a kód semmilyen adattal számolni.

![try-catch blokk](https://github.com/bricsi0000000000000/joe/blob/master/images/main_py_0.PNG)
