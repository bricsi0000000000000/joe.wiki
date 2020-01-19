### index.html

A html 2 részre bontható.
**az első rész maga a játék**

![első rész](https://github.com/bricsi0000000000000/joe/blob/master/images/html_eslo_resz.PNG)

Ez a rész egy `div`-ben található, mivel amikor vége a játéknak, ez a rész elszürkül.
`<div id="joe" class="">`

Ez rész további 2 részre bontható.

- státusz bárok

![státusz bárok](https://github.com/bricsi0000000000000/joe/blob/master/images/html_elso_resz_elso_resze.PNG)

Ez a rész a következő `div`-ben található: `<div class="bars">`

Ezen belül minden státusz bár a következő struktúra szerint épül fel.
```
<span class="text">Kedv</span>
<div class="stat, stat_outside">
    <div id="vibe_stat_inside" class="stat">100%</div>
</div>
```
Először is a cím egy `span`-ban található, aminek `text` az osztály azanosítója.
Alatta található maga a státusz bár, ami 2 részből áll. Egy külső és egy belső részből.

![státusz bár](https://github.com/bricsi0000000000000/joe/blob/master/images/st%C3%A1tusz_b%C3%A1r.PNG)

A belső részben található a státusz bár értéke %-os értékben megadva.

- menü

![menü](https://github.com/bricsi0000000000000/joe/blob/master/images/html_elso_resz_masodik_resze.PNG)

A menüben található a pénztárca, az ételek, italok, szórakozási lehetőségek és az alvás.
A pénztárca az alábbi képpen néz ki:
```
<div class="datas">
    <span class="text" id="wallet"></span>
</div>
```
A maradék 4 kategóri ugyan azon a séma szerint épül fel.
Először is ki van írva a kategória neve: `<span class="text">Ételek</span>`. Ez ugyan úgy van mint a státusz bároknál.

Alatta pedig található az inventory: `<div class="inventory">`.
Az inventory-ban találhatóak a tárgyak. (ételek, italok...)
Egy ilyen tárgy az alábbi képpen néz ki.
`<img class="item" onclick="eat(60, 'croissant')" onmouseover="showInfo('croissant')" onmouseleave="showInfo('')" src="http://richard.bolya.eu/images/joe/croasan.png" alt="">`
Először is az `item` osztály azonosító van megadva rá.
Az `onclick` eseményben van megadva az adott kategória eseménye.

- Ételeknék `eat`
- Italoknál `drink`
- Szórakozásoknál `play`
- Alvásnál `sleep`

Utána az `onmouseove` esemény található, ami a `showInfo` függvényt hívja meg.
Ez teszi lehetővé az adott tárgy nevének és információjának kiírását a képernyőre.
Ez az alábbi `span`-ba történik. `<span class="text" id="food-info">&nbsp</span>`

Az `onmouseleave` esemény azért szükséges, mert különben mindaddig ottmaradna a képernyőn az adott tárgy neve és információja,
amíg másik fölé nem vinnénk az egeret. Ez tulajdonképpen egy üres szövegre cseréli ki a az előbbi `span` `innerHTML`-ét.

Végül pedig a tárgy képe van beszúrva.

- a második rész a játék végén található adatok

![második rész](https://github.com/bricsi0000000000000/joe/blob/master/images/html_masodik_resz.PNG)

Új játék gomb
```
div id="new-game" class="secret">
    <button onclick="new_game()">Újra</button>
</div>
```

és a diagram
```
<div id="footer">
    <div id="chart"></div>
</div>
```

Ezen a diagrammon az egész játék tartalma 5 másodperces lebontásban látható.

### style.css

---

Ebben a stylesheet-ben találhatóak az `index.html` tartalmának formázása.

---

### script.js

Ez a script az egész rendszer lelke. Ez üzemelteti a weblapot, és itt történik az esp-vel való kommunikáció is.

Az elején található `max_stat` változó fontos szerepet játszik, mivel ez aitt megadott érték lesz a státuszoknak a maximális értéke.
Ez az érték itt 400.

**`spawn()`**

A script futása ennek a függvénynek a meghívásával kezdődik, ami az utolsó (560.) sorban található.

Ez a függvény hívódik meg minden játék elején.

Először az adatbázisban található adatokat törli ki, amit a `deleteDatas()` függvény végzi.
Utána a változókat alapértelmezettre állítja, majd meghívja a `life()`, `addMoney()` és `saveDatas()` függvényeket.
Mind a három függvény bizonyos időközönként hívódik meg.

| függvény | idő másodpercben |
| --- | ----------- |
| `life()` | 1 |
| `addMoney()` | 60 |
| `saveDatas()` | 5 |

**`setStat(id, act_stat)`**

Ez a függvény méretezi a státusz bár belsejét az `index.html`-ben.

`document.getElementById(id).style.width = act_stat + "px";`

**`changeStatColor(id, act_stat)`**

Ez a függvény változtatja a megkapott id-val rendelkező státusz bár belsejének a színét.

`document.getElementById(id).style.backgroundColor = happy_color;`

**`setStatValue(id, act_stat)`**

Ez a függvény írja ki a megkapott id-val rendelkező státusz bár értékét.

`document.getElementById(id).innerHTML = ((act_stat / max_stat) * 100).toFixed(0) + "%";`

**`buy(item, eatable, food)`**

Ez a függvény végzi a tárgyak megvásárlását.
Le van kezelve hogy van e a játékosnak elég pénze a vásárlásra, vagy nincs.

**`eat(food, name)`**

Ez a függvény hívódik meg az `index.html`-ben az ételeknél az `onclick` esemény hatására.

A függvény kap egy tárgyat, és azzal a tárgyal meghívja a `buy` függvényt, ami eldönti hogy a vásárlás sikeres volt e.

**`drink(d, name)`**

Ez a függvény hívódik meg az `index.html`-ben az italoknál az `onclick` esemény hatására.

A függvény kap egy tárgyat, és azzal a tárgyal meghívja a `buy` függvényt, ami eldönti hogy a vásárlás sikeres volt e.

**`play(name, n)`**

Ez a függvény hívódik meg az `index.html`-ben a szórakozási lehetőségeknél az `onclick` esemény hatására.

A függvény eldönti, hogy az adott szórakozási lehetőségre van e elég pénze a játékosnak, vagy van e elég ereje Joe-nak.

**`sleep()`**

Ez a függvény hívódik meg az `index.html`-ben az alvás `onclick` eseményén.

Ez a függvény 10 másodpercig szünetelteti a program futását, ezzel az alvást imitálva.

Ilyenkor az `is_sleeping` értéke 1 lesz, ezzel jelezve a program többi részének hogy jelenleg alszik Joe.

A kedv és a fáradtság a `max_stat` értéke lesz, tehát 400.
Az éhség és a jértéke pedig 100.

```
act_vibe = max_stat;
act_tired = max_stat;
act_hunger = 100;
act_thirst = 100;
```

**`changeVibe(n)`**

Ez a függvény akkor hívódik meg, amikor a kedv értéke változik, és a kedv értékét változtatja.

**`hunger(n)`**

Ez a függvény akkor hívódik meg, amikor az éhség értéke változik, és az éhség értékét változtatja.

**`thirst(n)`**

Ez a függvény akkor hívódik meg, amikor a jértéke változik, és a jértékét változtatja.

**`tired(n)`**

Ez a függvény akkor hívódik meg, amikor a fáradtásg értéke változik, és a fáradtság értékét változtatja.

**`setVibe()`**

Ez a függvény beállítja a kedv státusz bárt az `index.html`-ben.

**`setHunger()`**

Ez a függvény beállítja az éhesség státusz bárt az `index.html`-ben.

**`setThirst()`**

Ez a függvény beállítja a jstátusz bárt az `index.html`-ben.

**`setTired()`**

Ez a függvény beállítja a fáradtság státusz bárt az `index.html`-ben.

**`life()`**

Ez a függvény addig fut amíg Joe meg nem hal. `while (!dead)`

Itt fogy folyamatosan az éhesség és a j

Illetve itt küldi el az esp-nek a már említett 5 változó értékét.
```
var xhr = new XMLHttpRequest();
xhr.open("GET", act_vibe + ";" + act_hunger + ";" + act_thirst + ";" + act_tired + ";" + is_sleeping, true);
xhr.send();
```

**`addMoney()`**

Ez a függvény minden percben 10$-t ad a pénztárcába. `money += plusz_money;`

**`checkVibe()`**

Ez a függvény a `life()` függvény-ben hívódik meg minden másodpercben. Ez ellenőrzi az éhség, jés
fáradtság értékét, és ha ezek kevesebbek mint a `max_stat` fele, akkor a kedv értékét elkezdi csökkenteni.
Ha a kedv értéke lemegy 0-ra, vége a játéknak.

**`gameOver()`**

Ez a függvény akkor hívódik meg, amikor véget ér a játék.

Elszürkíti az `index.html` első részét (lsd.: az `index.html` részletes tárgyalásában).

Küld egy emailt a `bolya.richard@gmail.com` email címre.

Megjeleníti a játék során elmentett adatokat vonal diagram formályában.

![játék vége](https://github.com/bricsi0000000000000/joe/blob/master/images/jatek_vege.PNG)

**`waitForSec(ms)`**

Ez a függvény állítja meg a program futását annyi tizedmásodpercre, amennyivel meghívják.

**`showInfo(text)`**

Ez a függvény írja ki a képernyőre a paraméterként megkapott szöveget az adott tárgyról.

`document.getElementById("food-info").innerHTML = info;`

**`newGame()`**

Ez a függvény hívódik meg az `index.html`-ben található Újra gomb `onclick` eseményére.
Ez hívja meg a `spawn()` függvényt és kikapcsolja az `index.html` első részének leszürkítését.

**`saveDatas()`**

Ez a függvény elmenti 5 másodpercenként a játék aktuális állását egy sql adatbázisba. Ezt a `backend.php` script segítségével teszi meg.
Az adatokat egy `XMLHttpRequest` kéréssel teszi meg.
```
var xmlhttp = new XMLHttpRequest();
while (!dead) {
    xmlhttp.open("GET", "backend.php?action=save_datas&act_vibe=" + act_vibe + "&act_hunger=" + act_hunger + "&act_thirst=" + act_thirst + "&act_tired=" + act_tired, true);
    xmlhttp.send();

    await waitForSec(save_data_time);
}
```

![adatbázis](https://github.com/bricsi0000000000000/joe/blob/master/images/sql.PNG)

**`sendMail()`**

Ez a függvény a játék végén emailt küld a `bolya.richard@gmail.com` email címre. Az emailben a játék ideje és az elköltött pénz található.
```
var formated_time = Math.floor(+time / 60) + ":" + (time % 60);

var xmlhttp = new XMLHttpRequest();
xmlhttp.open("GET", "backend.php?action=send_mail&time=" + formated_time + "&money=" + alltime_money, true);
xmlhttp.send();
```

**`deleteDatas()`**

Ez a függvény az sql adatbázis tartalmát üríti ki.

**`drawChart()`**

Ez a függvény rajzolja ki a játék végén a játék menetét vonaldiagram formájában.

A diagram rajzoló program amit használok a [Google Charts](https://developers.google.com/chart/).

Először is lekérem az sql adatbázis tartalmát egy `XMLHttpRequest` használatával a `backend.php` scripten keresztül.

Az adatokat JSON formátumban kéri le a program. `var datas = JSON.parse(this.responseText);`

Ezeket az adatokat szétszedi olyan formátumba, hogy a [Google Charts](https://developers.google.com/chart/)
diagram kezelője értelmezni tudja azokat.

```
var all_data = [];
var i = 0;
datas.forEach(data => {
    all_data.push([+i, +data.vibe, +data.hunger, +data.thirst, +data.tired]);
    i+= 5;
});
```

Majd előkészíti a diagrammot.

```
google.charts.load('current', {'packages':['line']});
google.charts.setOnLoadCallback(draw);
```

Itt meghívódik egy `draw` függvény, ami a diagrammot tölti fel adatokkal, és a végén ki is rajzolja ezt.
A `draw` függvényben hozzáadom a vízszintes tengelyt (Idő), és a 4 értéket(kedv, éhség, szomjúság, fáradtság).
```
var data = new google.visualization.DataTable();
data.addColumn('number', 'Idő (másodpercben)');
data.addColumn('number', 'Kedv');
data.addColumn('number', 'Éhség');
data.addColumn('number', 'Szomjúság');
data.addColumn('number', 'Fáradtság');
```

Utána pedig az előbb előkészített adatokat.

`data.addRows(all_data);`

Végül beállítom a diagramm címét és méreteit és ezután kirajzolódik a diagram.
```
var options = {
    chart: {
    title: 'Játék menete',
    },
    width: 900,
    height: 500
};

var chart = new google.charts.Line(document.getElementById('chart'));  
chart.draw(data, google.charts.Line.convertOptions(options));
```
