# HSP-Changelog – Änderungen zum Übertragen nach »Herbal Space Program«

Diese Datei sammelt **alle Änderungen am LMG Space Program ab dem 8. August 2026**,
damit sie sich später bequem in die englische, schulneutrale Fassung (HSP) übertragen
lassen. HSP steht auf dem Stand der Iteration vom **7. August 2026**.

**Ablauf:** Hier wird fortlaufend angehängt. Wenn Simon HSP aktualisiert hat, sagt er
Bescheid – dann wird diese Datei geleert und fängt wieder bei null an.

**Beim Übertragen beachten:** In HSP heißen Planeten, Rampen, Bauteile und Missionen
anders und die Oberfläche ist englisch. Übernommen wird deshalb immer die **Logik und
die Zahlen**, nicht der Wortlaut; deutsche Meldungstexte müssen übersetzt werden.
Codezeilen unten sind LMG-Bezeichner (`LEIBNIZ`, `padLocal`, …) – in HSP entsprechend
umbenennen.

---

## 2026-08-08 – Booster-Landungen: drei Bugfixes + eine neue Anzeige

Alles in `index.html`. Vier zusammenhängende Bug-Reports von Simon, dazu ein Wunsch.

### 1. `predictImpactRel` – Schrittweite (BUGFIX, hohe Priorität)

**Symptom:** »RTLS landet zumindest bei Rampe Süd nie auf dem X, sondern immer im
Nichts.« Der Booster flog nach der Trennung die volle ballistische Strecke
(gemessen 491 km downrange) und machte den Boostback-Burn gar nicht erst.

**Ursache:** `predictImpactRel` integrierte mit fest 2 s je Schritt und brach nach
700 Schritten (= 1400 s) ab. Ein steil geflogener Aufstieg wirft die Erststufe aber
auf einen Bogen mit **1036 km Scheitelhöhe und 2270 s Flugzeit** – die Funktion
erreichte den Boden nie und lieferte `null`. Und bei `null` bricht der
Boostback-Zweig ab (`if(!err || …) → coast`). Die Vorhersage fehlte also genau in
den Fällen, in denen der Booster sie am dringendsten braucht.

**Fix:** Neue Modulfunktion neben `BB_ERR_REF`:

```js
function ballisticDt(alt){
  return alt > 120000 ? Math.min(24, alt/12000) : (alt > 25000 ? 2 : 0.6);
}
```

`predictImpactRel` benutzt sie statt der festen 2 s und läuft jetzt über
**900 statt 700** Schritte. Der 1036-km-Bogen braucht damit ~240 Schritte.

- ⚠️ Unter 120 km ändert sich **nichts** – nachgemessen an einem Standardprofil
  liefert alt/neu denselben Aufschlagpunkt auf **0,000000 m** genau. Alle bisher
  getesteten Profile bleiben also Punkt für Punkt identisch.
- Genauigkeit auf dem langen Bogen: gegen eine 0,25-s-Referenzintegration
  **11,2 km auf 516 km Strecke** (2,2 %). Der Boostback-Regler rechnet ohnehin
  laufend neu; die gemessene Endgenauigkeit der Landung liegt bei 8 m.
- Der Integrator ist semi-implizit (symplektisch), große Schritte oben driften also
  nicht in der Energie.

### 2. Boostback ohne Aufschlag-Vorhersage (BUGFIX)

Sicherheitsnetz für den Fall, dass `predictImpactRel` trotzdem `null` liefert (fast
orbitale Stufe). Vorher fiel der Boostback dann still auf `coast` zurück. In
`updateBooster`, Zustand `"boostback"`:

```js
let err = null, hard = false;
if(b._imp){
  err = b.tgt.clone().sub(b._imp);
  err.addScaledVector(up, -err.dot(up));
} else {
  // keine Vorhersage = VIEL zu weit, nicht »fertig«: horizontal bremsen
  const hor = airVel.clone().addScaledVector(up, -airVel.dot(up));
  if(hor.lengthSq() > 4){ err = hor.negate(); hard = true; }
}
const errLen = err ? err.length() : 0;
if(!err || (!hard && errLen < (b.site==="catch" ? BB_STOP_CATCH : BB_STOP_LZ)) ||
   b.fuel < b.fuelMax*0.12 || b.stateT > 90){ … coast … }
else {
  b._bbDir = err.normalize();
  b.throttle = nose.dot(b._bbDir) > 0.9
    ? (hard ? 1 : Math.max(0.03, Math.min(1, errLen/BB_ERR_REF))) : 0;
}
```

⚠️ `hard` misst eine **Geschwindigkeit**, keine Strecke – dort wäre
`errLen/BB_ERR_REF` ein Zufallswert, deshalb Vollgas.

### 3. `boosterMustBurn` – Bremsstrecke mit Luftwiderstand (BUGFIX, hohe Priorität)

**Symptom:** »RTLS oder Droneship klappt immer noch nicht zuverlässig – wenn die
Apoapsis zu hoch ist, verbrennt er den Sprit zu früh und crasht.«

**Ursache:** Die Bremsstrecke wurde als `v²/(2·a_net)` geschätzt, also **ohne
Luftwiderstand**. Beim Wiedereintritt bremst die Luft aber ein Vielfaches dessen,
was das Triebwerk kann – nachgemessen an einer 2×XL-Erststufe (13,9 t, cdA 13 m²)
bei 2500 m/s in 20 km Höhe: **99 m/s² Luft gegen 38 m/s² Schub**. Die Rechnung fand
auf der ganzen Restbahn keinen Punkt mehr, an dem es noch reicht, zündete deshalb
in **123 km Höhe** und der Booster schlug mit 0 % Sprit auf.

**Fix:** Neue Modulfunktion neben `BB_ERR_REF` (vor `ballisticDt`):

```js
function brakeDist(v, alt, aNet, m, cdA){
  let h = Math.max(0, alt), u = v*v, s = 0;
  for(let i=0; i<150 && h>0; i++){
    const dh = Math.max(25, Math.min(2500, h/18));
    const rho = h < LEIBNIZ.atmoH ? LEIBNIZ.rho0*Math.exp(-h/LEIBNIZ.scaleH) : 0;
    u -= 2*(aNet + 0.5*rho*u*cdA/m)*dh;
    s += dh; h -= dh;
    if(u <= 0) return s;
  }
  return Infinity;
}
```

und in `boosterMustBurn` die eine Zeile:

```js
// vorher: if(alt - b.catchAlt > sp*sp/(2*aNet)*1.6 + 150) return false;
if(alt - b.catchAlt > brakeDist(sp, alt, aNet, m, cdA)*1.6 + 150) return false;
```

- ⚠️ Integriert wird über die **Höhe** (`d(v²)/dh = 2·a`), weil die Luft beim Bremsen
  immer dichter wird. Eine geschlossene Formel mit dem ρ des Startpunkts war als
  erster Versuch noch zu pessimistisch (eine schwere 4×XL-Stufe zündete weiterhin
  bei 120 km).
- ⚠️ `Infinity` heißt »von hier reicht selbst Vollschub nicht« und ist **kein**
  Zündbefehl: Der Aufrufer läuft die ballistische Bahn weiter ab und fragt tiefer
  erneut. Genau das ist der Unterschied zwischen »ich kann nicht bremsen« und »ich
  muss noch nicht bremsen«.
- ⚠️ Schrittweite bewusst grob, ρ am oberen Ende jedes Schritts abgetastet, Masse
  konstant – alle drei Vereinfachungen zeigen in die **sichere** Richtung
  (zu früh zünden = harte Landung, zu spät = Krater).
- Die **billige Vorprüfung** im `coast`-Zweig (`burnDist*1.6 + 150`) bleibt bewusst
  ohne Luftwiderstand: Sie ist dadurch immer großzügiger als das echte Kriterium
  und blockiert nie eine nötige Zündung.

**A/B gemessen (alte gegen neue Formel, identische Flüge):**

| Profil | Burn-Start alt → neu | Abstand alt → neu |
|---|---|---|
| Superheavy-Catch 30 % / 24 % | 183 / 176 m → **unverändert** | 10 m → 10 m |
| 2×L Droneship 24 % | 345 → 315 m | 10 → 9 m |
| 2×L RTLS 32 % | 385 → 323 m | 6 → 5 m |
| 2×L RTLS 26 % | 306 → 278 m | 1 → 1 m |
| 2×XL, Trennung 80 km / 2500 m/s | **123 251 m → 410 m** | **crash 491 km → 8 m** |
| 2×XL, Trennung 100 km / 2200 m/s | **112 659 m → 680 m** | **crash 299 km → 22 m** |

Der Superheavy ist bitgenau unverändert (bei seinem TWR ist der Luftwiderstand
gegenüber dem Schub vernachlässigbar). Sweep über 54 synthetische Trennzustände:
**vorher 1 Crash / 36 sauber, nachher 0 Crashes / 40 sauber**.

### 4. Startplatz im Booster-Fenster sichtbar (BUGFIX – DAS war die »Optik«)

**Symptom:** »Superheavy wird oft nicht gecatcht in der Cam – meldet aber
erfolgreichen Catch à la Boca Chica, Geld passt auch, nur die Optik ist das
Problem.« Und: RTLS landet »im Nichts«.

**Ursache:** In `frame()` stand

```js
this.padGroup.visible = !this.map && alt<25000;
```

`alt` ist die Höhe des **Schiffs**, und das steht beim Booster-Anflug längst im
Orbit. Landing Zone »LZ-1«, Mechazilla-Turm und die ganze Rampe waren im
Booster-Fenster also **gar nicht gezeichnet** – der Booster setzte optisch auf
leerer Wiese auf, obwohl er die Plattform gemessen auf 1–22 m genau trifft.
Fürs Droneship war genau dieser Fall ein paar Zeilen darüber schon behandelt,
für die Rampe nicht.

**Fix:**

```js
const padForBooster = !!(this.booster &&
  (!this.booster.doneT || performance.now() - this.booster.doneT <= 4000));
this.padGroup.visible = padForBooster || (!this.map && alt<25000);
if(this.padGroup.visible) this.updatePad(alt, 1/60);
```

⚠️ Auch bei offener Karte sichtbar lassen: Beim Booster-Anflug hat man fast immer
die Karte offen, und die PiP rendert dieselbe Szene. In der Karte selbst stört die
Rampe nicht (weit unter einem Pixel) – dieselbe Begründung wie beim Droneship.

### 5. Mechazilla-Arme: Vorzeichen und Klemmgeometrie (BUGFIX)

Beim Nachmessen der Fangszene aufgefallen: Die Arme drehten mit
`rotation.y = side*winkel` nach **innen** und kreuzten sich hinter der Mittelachse.
Nachgemessen im Rampen-Mesh: Das Gelenk des +X-Arms sitzt bei x = +5,2, seine
Spitze landete bei **x = −10,5** – die beiden Arme lagen wie eine geschlossene
Schere übereinander, 6 m auseinander, während der Booster 14 m dick ist. Dazu stand
der Fangpunkt bei z = 20 (fast am Turmfuß), die Arme zeigten bei z ≈ 14 daneben ins
Leere.

**Fix:** Neue Konstanten neben `padHasCatchTower` – **eine Quelle für Mesh und
Physik**:

```js
const MZ_TOWER_Z = 34;
const MZ_PIV_X = 5.2, MZ_PIV_Y = 72, MZ_PIV_Z = 28;
const MZ_ARM_L = 30;
const MZ_CATCH_Z = 10.5;      // hier hängt der Booster ZWISCHEN den Armen
const MZ_CLAMP_X = 9.2;       // Arm-Mitte beim Fangen (r 7 + halbe Armbreite + Luft)
const MZ_FOLD = Math.atan2(MZ_CLAMP_X - MZ_PIV_X, MZ_PIV_Z - MZ_CATCH_Z);
const MZ_OPEN = 0.62;
const MZ_CATCH_D = (MZ_PIV_Z - MZ_CATCH_Z)/Math.cos(MZ_FOLD);
function mzArmAngle(side, fold){ return -side*(MZ_OPEN - (MZ_OPEN - MZ_FOLD)*fold); }
```

Geändert an drei Stellen:

- `buildPad` – Armgruppe aus den Konstanten, `piv.rotation.y = mzArmAngle(side, 0)`,
  dazu ein **oranges Klemmpolster** auf der Innenseite bei `z = -MZ_CATCH_D`
  (`pad.position.set(-side*2.1, 0, -MZ_CATCH_D)`); ohne es schweben zwei nackte
  Balken neben dem Booster.
- `frame()` – `a.rotation.y = mzArmAngle(a.userData.side, this.mzArmFold);`
- `Flight.start` – `catchLocal = padLocal + north*(-MZ_CATCH_Z)` (vorher fest −20).
- `stage()` – `catchAlt: Math.max(10, MZ_PIV_Y - stackHeight(debrisStack) + 6)`
  (vorher fest 72; rechnerisch identisch, nur jetzt an der Konstante).

Nachgemessen im Rampen-Mesh, Arme geschlossen: Gelenk ±5,2 → Arm-Mitte ±8,5 →
Spitze ±11,4 (kein Kreuzen mehr), Klemmpolster ±7,2 bei z = 10 und damit genau auf
der Mantelfläche des Ø-14-Boosters. Offen: Durchlass ~28 m.

### 6. NEU: Booster-Bahn in der Karte (Wunsch Simon)

»Kannst du bei Booster-Landungen die Trajektorie des Boosters mit einblenden im
Map-Modus? Gerne mit anderer Farbe als die 2.-Stufen-Trajektorie.«

- In `init()` eine dritte Bandlinie: `this.boostTrajLine = mkTraj(0x35d6ff, 1);`
  (**cyan** – weit weg von Orange = eigene Bahn, Grün = Planbahn, Magenta = Bahn des
  Reiseziels).
- `put`/`finish` aus `traceOrbit` als Methoden **`trajPut` / `trajFinish`**
  herausgezogen (eine Quelle für alle drei Bänder); `traceOrbit` benutzt jetzt
  `const put = (…)=>this.trajPut(…)` bzw. `finish` analog.
- Neue Methode **`traceBooster()`**: zeichnet die **ballistische** Restbahn
  (Schwerkraft + Luftwiderstand, kein Schub) mit derselben Rechnung wie
  `predictImpactRel`, 300 Punkte, Schrittweite aus `ballisticDt`. Integriert im
  Leibniz-Frame, gezeichnet um Leibniz' Position von **jetzt** (wie `anchorFor`),
  Scheitel relativ zu `Flight.pos`. Heller-nach-dunkel-Verlauf wie bei den anderen
  Bändern.
- Aufruf am Anfang von `predict()` (läuft nur bei offener Karte):
  `this.traceBooster();`
- Ausblenden in `toggleMap()` (Zweig `if(!this.map)`) und in `start()`.

Ein Boostback- oder Landing-Burn biegt die Linie sichtbar zurück – genau das macht
das Zusehen interessant. Kosten gemessen: **0,02 ms je `predict()`** (das selbst
4,4 ms braucht), ohne Booster exakt 0.

---

### Regressionsstand nach allen sechs Punkten

| Test | Ergebnis |
|---|---|
| 2×L Droneship 24 % (eq) | landed, Burn 345 m, 10 m vom Deck |
| 2×L RTLS 32 % / 26 % (eq) | landed, 5 m / 1 m von der LZ |
| 2×L RTLS 32 % (LMG-Startplatz) | landed, 5 m |
| Superheavy+Starship 30 % / 24 % (eq) | caught, 10 m |
| Superheavy+Starship 30 % (Polarstation) | caught, 10 m |
| 2×XL Trennung 80 km / 2500 m/s RTLS | landed, 8 m (vorher Crash) |
| 2×XL Trennung 100 km / 2200 m/s RTLS | landed, 22 m (vorher Crash) |
| Sweep 54 synthetische Trennzustände | 0 Crashes (vorher 1) |
| Konsole (Halle, Rampenbau eq/polar/lmg, Flug, Karte) | fehlerfrei |

---

## 2026-08-09 – Droneship: Rampe ans offene Meer, Korridor-Anzeige, Deck-Bugfix

Alles in `index.html`. Zwei Bug-Reports von Simon (»Droneship-Landung führt zu
Gelände-Notlandung, wenn ich zu weit nach Osten fliege« · »von der Polarstation
kommt er im Wasser runter und sagt Booster gewässert«) plus zwei Wünsche
(Hinweis an der Rampe, Indikator im Aufstieg).

Gemeinsame Wurzel: Die Barge fährt zum vorhergesagten Aufschlagpunkt und braucht
dort Meer. Wo Meer liegt, hängt an Rampe, Kurs und Trennzeitpunkt – und davon war
nichts sichtbar, bis der Booster aufsetzte.

### 1. `wet()`-Saum: Deck fuhr aus gutem Wasser weg (BUGFIX, hohe Priorität)

**Symptom:** Start nach Osten von der Polarstation, Droneship gewählt. Der Booster
kommt sichtbar **im Wasser** nieder, wird aber als »🌊 GEWASSERT« mit 50 % verbucht
statt als Droneship-Landung mit 90 %.

**Ursache:** Die Wassersuche in `updateBooster` verlangte `landH < −0.002`
(≈ 1 km vor der Küste). Der Aufschlagpunkt lag bei `landH = −0.0011` – also im
Meer, nur küstennah. Damit galt er als »nicht nass«, und das Deck wurde **7 km**
weggeschoben. Mitgeschnitten über den ganzen Sinkflug: Abstand Deck ↔ Vorhersage
konstant 7000 m, `landH` an der Vorhersage −0.0011…−0.0005, am Deck −0.0021.
Der Booster kam dem Deck nur bis auf **2 970 m** nach → Urteil »gewässert«.
Das URTEIL beim Aufsetzen (`inWater`) zählt dagegen ab `landH < 0` – Suche und
Urteil waren also verschiedener Meinung.

**Fix:** Zwei getrennte Schwellen, und gar nicht erst verschieben, wenn da schon
Wasser ist:

    const DS_KEEP = -0.0006;   // ~250 m vor der Kueste reicht der Barge
    const DS_FIND = -0.002;    // gesucht wird nur in tieferem Wasser
    if(hAt(p) >= DS_KEEP) for(let k=1; k<=DS_REACH_FAR; k++){ … }

### 2. `DS_REACH_FAR` 8 → 3 km (BUGFIX)

Die alten 8 km stammten aus einer Messung, bei der das Deck ab **60 km** Höhe
versetzt wurde. Unter 25 km ist das Deck aber eingefroren, und dort trägt die
Endanflug-Regelung viel weniger weit. Neu gemessen (Deck bei 24 km künstlich
versetzt, sonst identischer Flug; Zahl = Abweichung beim Aufsetzen):

| Versatz | eq | polar | LMG |
|---|---|---|---|
| 0 km | 11 m | 14 m | 14 m |
| 2 km | 23 m | 23 m | 27 m |
| 4 km | 52 m | 55 m | **195 m** (Deck verfehlt) |
| 6 km | **1 753 m** | **1 846 m** | **2 187 m** |
| 8 km | gar nicht getroffen | dito | dito |

Die Erkennungsschwelle beim Aufsetzen ist 130 m ⇒ `DS_REACH_FAR = DS_REACH_NEAR = 3`.

### 3. Rampensuche: `_padLonAt` sucht jetzt OFFENES MEER (Wunsch Simon)

**Symptom:** Vom Äquator-Raumhafen nach Osten liegen nur 40 km Meer, dann
134 km Kontinent, dann wieder Ozean. Jede Trennung, die den Booster zwischen
40 und 176 km downrange bringt (also der ganze normale Bereich), endete an Land.

**Zwei Ursachen in `_padLonAt`:**

1. Die Meeresbreite wurde nur **90 km weit** und über die **Tangentialebene**
   gemessen (`up*R + east*e`, normalisiert). Bei R = 600 km entspricht e = 600 km
   nur 45° statt der 57° von 600 km Bogen – jenseits weniger Zehner-km ist das
   schlicht falsch. Jetzt: Großkreis-Walk bis `PAD_SEA_SCAN = 600 km`.
2. Der Versatz landeinwärts war fest **1,5 km**. Genau das sortierte die guten
   Küsten aus: 1,5 km hinter der Wasserkante liegt man oft noch auf einer Nehrung,
   und dann ist die Küste über ±10 km Nord ausgefranst. Jetzt wird
   `PAD_INLAND = [1500, 2500, 3500, 5000, 7000, 10000]` mitdurchsucht.

Kriterien neu als `[minSea, minLand, maxSpread, maxShore]`, gestaffelt:
`[[150000,5000,7000,6000], [60000,5000,8000,9000], [25000,2500,10000,12000], [8000,800,16000,16000]]`;
Score `min(sea, PAD_SEA_SCAN) − spread*4 − inl*2` (der Inland-Term hält die Rampe
am Wasser, solange das nichts kostet). Metriken EINMAL je Standort rechnen, nicht
je Stufe – `landH` ist der teure Teil.

**Ergebnis (gemessen):**

| Rampe | Länge vorher → nachher | Ozean nach Osten |
|---|---|---|
| LMG-Startplatz (55° N) | 36,58° (unverändert) | 666 km |
| Äquator-Raumhafen (0°) | **287,98° → 271,81°** | **40 km → 182 km** |
| Polarstation (86° N) | 103,34° (unverändert) | 56 km |

Der Äquator-Raumhafen wandert damit ~170 km nach Osten, an die Ostküste
desselben Kontinents. Nachgemessen: Es gibt am 0°-Breitenkreis überhaupt nur
**6 Ost-Küsten**; ohne die Inland-Suche besteht davon nur die alte den
Qualitätstest. Bei 86° gibt es keinen Standort mit mehr als 56 km – die
Polarstation bleibt deshalb, wo sie ist (dort hilft nur der Korridor, s. u.).

**Kosten & Nebenwirkungen geprüft:** Rampensuche **17 ms** für alle drei
(einmalig beim Laden). Wasserkante am neuen Äquator-Standort 5,1 km statt 1,5 km
östlich; im Bild (Blick nach Osten von der Rampe) ändert das die Meeresfläche von
**35,4 % auf 33,4 %** – zum Vergleich hat der LMG-Startplatz 30,2 %. Küstenlinie
über ±20 km Nord: 5650/4050/5050/3300/5150 m, also **gerader** als an den anderen
beiden Rampen. Startfenster unverändert: Ziel steht beim Start bei **330,2°** (der
dokumentierte Wert) – `padStationAngle` rechnet ja aus `lon`.

### 4. Droneship-Korridor (NEU, Wunsch Simon)

Neue Funktionen direkt nach `padStationAngle`:

- `padGreatCircle(pad, az, s)` – Punkt auf dem Großkreis (az: 0 = Nord, π/2 = Ost).
  ⚠️ Zulässig, weil sich der Boden im Spiel nicht dreht (Rampen inertial fest) –
  eine ballistische Bahn bleibt in ihrer Ebene, die Bodenspur ist ein Großkreis.
- `droneBands(pad, az, step)` – Meeresbänder downrange als `[[von,bis], …]` in m,
  zwischen `DRONE_NEAR = 6 km` und `DRONE_FAR = 600 km`, erst ab `DRONE_BAND = 35 km`
  Breite.
- `droneBestBand(bands)` – Bewertung `Breite − 2·Beginn`, Bänder ab
  `DRONE_START = 300 km` zählen nicht mehr. ⚠️ NICHT einfach das breiteste: Ein
  Band ab 214 km ist schlechter als eines direkt vor der Küste, weil man es
  treffen muss und später trennen = weniger Nutzlast.
- `droneCorridor(pad)` – 36 Kurse à 10°, bester Kurs (Gleichstand → näher an Ost)
  plus der zusammenhängende Bereich darum mit `score ≥ 0.4·bestScore`. Gecacht
  auf `pad._dsCorr`, **7,5 ms** für alle drei Rampen.
  ⚠️ Ohne die 0,4-Schwelle meldete die Polarstation »alle Richtungen«, obwohl
  ausgerechnet nach Osten hinter 48 km Meer 130 km Land liegen.
- `compassName(azDeg)` – Himmelsrichtung in Worten.

**Ergebnis:**

| Rampe | bester Kurs | Korridor | Meer downrange |
|---|---|---|---|
| LMG-Startplatz | 90° Osten | 20°–150° | 6–600 km |
| Äquator-Raumhafen | 90° Osten | 80°–160° | 6–182 km |
| Polarstation | 60° Nordosten | 340°–70° | 6–600 km |

Die Polarstation ist der Fall, in dem der Korridor wirklich etwas rettet: Bei
86° Breite ist die Bahnneigung praktisch kursunabhängig (cos i = cos φ · sin A →
86,0° bei Ost, 86,5° bei Kurs 60°). Man kann dort also gefahrlos nach Nordosten
starten und hat 600 km Ozean statt eines 48-km-Streifens.

### 5. Anzeige in der Halle (`VAB.renderInfo`)

Unter der Droneship-Zeile stehen zwei `stat`-Zeilen (»🧭 Start Richtung« /
»🌊 Meer downrange«) plus Erklärtext mit dem Rampennamen. Gibt es gar keinen
Korridor, steht dort in Rot, dass sich hier die Landing Zone lohnt.

### 6. Peilung im Aufstieg (`Flight.dronePreview` / `dronePanel`, NEU)

Eingehängt in `hudRight` als `${this.dronePanel()}`. Erscheint nur bei
Gitterflossen in der aktiven Stufe **und** `boosterSiteEff() === "ship"`
(geprüft: RTLS, Superheavy, ohne Gitterflossen, Karriere ohne Forschung → alle leer).

- **Auf der Rampe:** Korridor + Meeresband.
- **Im Aufstieg:** `predictImpactRel` mit exakt der Masse, die `stage()` der
  abgeworfenen Stufe geben wird (`dry` + `fuelLeft`) → wo ginge der Booster
  nieder, wenn man JETZT trennt, und ist dort Wasser? Das ist ehrlicher als eine
  bloße Himmelsrichtung: Die Bahn hängt an Kurs UND Geschwindigkeit.

Gemessener Verlauf (Äquator-Raumhafen, Start nach Osten):

| Resttank | Anzeige |
|---|---|
| Rampe | 🚢 Start Richtung Osten (80°–160°) · Meer 6–182 km |
| 90 % | ❌ 0 km – noch LAND. Weiterbrennen bis 6 km. |
| 70 % | ❌ erst 2 km – so dicht vor der Küste liegt keine Barge. |
| 50 % | ✅ Trennung jetzt → Wasser bei 10 km |
| 30 % | ✅ Trennung jetzt → Wasser bei 61 km |
| 10 % | ❌ 289 km – schon wieder LAND. Zu spät: früher trennen! |

Drei Fallen, alle gemessen und behoben:

- Bei `dr < 3 km` gibt es keine Richtung (der Aufschlagpunkt liegt auf der Rampe);
  ein zufälliger Kurs zeigte »Meer 214–600 km« (Blick nach Norden). Unter 3 km
  gilt deshalb der Kurs aus `droneCorridor`.
- Angezeigt wird das Band, in dem man gerade LANDEN würde (`inBand`), erst sonst
  das anzustrebende – vorher stand über einem grünen »Wasser bei 10 km« die Zeile
  »Meer 182–600 km« (die Polarstation hat nach Osten zwei Bänder).
- Wasser allein genügt nicht: Unter `DRONE_NEAR` schiebt der Autopilot das Deck
  ohnehin auf 6 km hinaus, der Booster käme daneben nieder → eigener ❌-Zweig.

Kosten: `predictImpactRel` + ~75 `landH`, Letzteres nur bei Kurswechsel > 0,03 rad,
das Ganze gedrosselt auf 300 ms Echtzeit → **0,053 ms** je Neuberechnung.
Reset von `_dsBands` / `_dsPan` / `dsLocal` in `Flight.start()` (die Bänder gehören
zur RAMPE, die zwischen zwei Flügen gewechselt haben kann).

### Regressionsstand

| Test | Ergebnis |
|---|---|
| Droneship eq, Trennung 30/24/18 % | 🚢 Deck, 18/17/6 m (24 % war vorher Gelände) |
| Droneship eq, Trennung 12 % (293 km) | 🏞 Gelände – ehrlich, HUD warnt vorher |
| Droneship polar, Trennung 30 % | 🚢 Deck, 18 m (**vorher »gewässert«, 50 %**) |
| Droneship polar, Trennung 18/12 % | 🚢 Deck, 14/11 m |
| Droneship polar, Trennung 24 % (126 km) | 🏞 Gelände – ehrlich (Landriegel) |
| Droneship LMG, Trennung 30/24/18/12 % | 🚢 Deck, 18/17/14/11 m |
| RTLS eq + polar, 32 % / 26 % | 🎯 Punktlandung auf der LZ |
| Superheavy+Starship eq / polar, 30 % | 🦾 gecatcht |
| Startfenster-Peilung eq | Ziel bei 330,2° (unverändert) |
| Bodenszene eq/polar/lmg | `coast`, Start 29/103/66 ms, 260/0/260 Bäume |
| Konsole (Halle, Flug, alle drei Rampen) | fehlerfrei |

---

## 2026-08-09 – Halteklammern & RCS · GPS-Satellit · Molnija-Ring · Antenne · ROVER

Sechs Punkte aus einer Wunsch-/Bug-Liste von Simon. Alles in `index.html`.

### 1. Rakete ist auf der Rampe nicht mehr steuerbar (Wunsch)

**Wunsch:** »Rakete ist vor Start schon bewegbar auf der Rampe, das ergibt keinen
Sinn. Soll erst nach Start bewegbar sein.«

**Fix:** In `Flight.step()` im Steuer-Block (`if(warp<=2 && !powerDead && …)`):

```js
const clamped = this.landed && !this.flew;   // steht in den Halteklammern
if(clamped){ /* nur eine Hinweis-Meldung, keine Drehung */ }
else { /* WASD/QE + SAS wie bisher */ }
// Pfeil hoch/runter (Schub vorwählen) bleibt IMMER erreichbar – das ist der Countdown
```

`landed && !flew` ist GENAU »steht auf der Rampe, noch nicht gezündet«: `start()`
setzt `flew=false`, `stage()` beim Zünden sofort `flew=true` + `landed=false`. Ein
Schiff, das später irgendwo LANDET, behält `flew=true` und bleibt drehbar (vor dem
Rückstart richtet man sich aus). Bei Tastendruck einmalige Meldung (`_clampMsg`).

**Gemessen:** Rampe ohne Zündung, 2 s [D] → **0,00°**; nach [Leertaste] → **13,75°**.
Alle Tutorials zünden zuerst und neigen danach – unberührt.

### 2. RCS wirkt nur noch im Vakuum – auch in der PHYSIK (Bug-Report)

**Symptom:** »Die Raketen kommen mir teilweise sehr agil vor unter 70 km. RCS sollte
erst im Vakuum funktionieren.«

**Ursache:** Optik und Ton der Düsenstöße hingen seit Juli an einer Höhenschwelle,
`agility` aber nicht: `0.12 + 0.78*nRcs` galt in JEDER Höhe. Eine Rakete mit einem
Düsenring drehte im dichtesten Fahrtwind mit **0,90 rad/s (51°/s)**.

**Fix:** EINE Größe für Physik, Bild und Klang:

```js
const rcsVac = leibnizAlt(this.pos, this.t) >= LEIBNIZ.atmoH;
const agility = Math.min(1.8, 0.12 + 0.78*(rcsVac ? nRcs : 0)) * (1 + 0.08*crewLvl("pilot"));
…
this._rcsWasRot = nRcs > 0 && rcsVac && !!this._rcsAxis && …;   // vorher eigener leibnizAlt-Aufruf
```

**Gemessen** (2 s Tastendruck, Drehwinkel): ohne RCS 30 km **13,75°** / 200 km 13,75°
(unverändert) · mit RCS 30 km 13,75° · 69 km 13,75° · **71 km 103,13°** · 200 km 103,13°.

⚠️ Wichtig fürs Balancing: Ohne RCS ändert sich NICHTS – kein Tutorial-Stack hat einen
Ring in der Startstufe, alle flogen den Aufstieg schon immer mit 0,12 rad/s. Gegenprobe
mit dem Tutorial-Stack »In den Orbit« (der HAT einen Ring), Gravity Turn über simulierte
Tastendrücke: **Orbit nach 191 s, Pe 75 km**, maximaler Nachlauf-Fehler des
Pitch-Reglers **2,1°**. 0,12 rad/s reicht also klar.

### 3. Eigener GPS-Satellit »Peilsender« (`satNav`) (Wunsch)

**Wunsch:** »GPS-Konstellation sollte nicht der Lorenz-Sat sein, sondern ein etwas
schwerer, eigener GPS-Satellit – diese Technik ist so fundamental, dass sie einen
eigenen Satelliten verdient hat.«

- Neues Teil `satNav`: `type:"sat"`, **340 kg** (Lorenz 190), Ø 9 × 8, Tech `fine`,
  **520 Münzen**. Eigener Mesh-Zweig in `buildPartMesh` (weißer Thermokasten mit
  Goldfolie = Atomuhr, **Strahler-Feld nach UNTEN** aus 3×3 Helixtöpfen, Kreuzdipol
  oben, zwei Flügel). Eingeordnet in `CATS` (`pay`) hinter `satK`.
- `deploySpecialSat`: eigener Zweig, Bedingung **`isGeoOrbit(o.pe,o.ap)`** (dieselbe
  Quelle wie Mission `geo1`), sonst Klartext-Fehler.
- Asset bekommt `navsat: satId==="satNav"`.
- **`geoSatCount()` zählt nur noch `a.navsat`** – das ist der eigentliche Hebel:
  gps1/gps3 lassen sich damit nicht mehr mit »Lorenz« erfüllen.
- `migrateGame`: Bestands-Saves bekommen `navsat = (body==="LEIBNIZ" && alt im
  GEO-Band)` – wer die Arbeit schon gemacht hat, behält seine Konstellation.
- Missionstexte gps1/gps3 nennen »Peilsender« und erklären, warum es DREI sein müssen.

**Verifiziert:** Lorenz@GEO → geoSats 0 · Peilsender@LEO → abgelehnt, geoSats 0 ·
Peilsender@GEO → geoSats 1, gps1 erfüllt (+50 Wissenschaft, +1300 Münzen) · 3 Stück →
gps3 erfüllt · Migration: alter GEO-Sat `navsat:true`, alter LEO-Sat `false`.

### 4. »Steilpass«: der Zielring war ein KREIS (Bugfix)

**Symptom:** »Mission Steilpass zeigt falschen Zielorbit (nicht hochelliptisch),
Apoapsis ist auf Ellipsenhöhe, aber Periapsis auf der gleichen Höhe. Ich habe die
Mission gelöst, indem ich die Periapsis deutlich tiefer legte – aber das ist
verwirrend.«

**Ursache:** `buildGoalRings` konnte nur Kreise: `const r = b.R + g.alt`. Für die
Molnija-Mission (Pe 70–250 km, Ap > 1500 km) wurde ein Kreis auf 1500 km gemalt –
eine Bahn, die den eigenen Check NICHT erfüllt.

**Fix:** `orbitGoal` darf `peAlt`/`apAlt` tragen; dann Ellipse mit dem Körper im
**Brennpunkt** (Keplers 1. Gesetz wird sichtbar!), parametrisiert über die exzentrische
Anomalie:

```js
const rp = b.R + (g.peAlt !== undefined ? g.peAlt : g.alt);
const ra = b.R + (g.apAlt !== undefined ? g.apAlt : g.alt);
const aSemi=(ra+rp)/2, cOff=(ra-rp)/2, bSemi=Math.sqrt(Math.max(0,aSemi*aSemi-cOff*cOff));
for(let i=0;i<128;i++){
  const E=i/128*2*Math.PI, px=aSemi*Math.cos(E)-cOff, py=bSemi*Math.sin(E);
  pts.push(V3(px, py*st, -py*ct));           // st/ct = Inklinations-Kippung wie bisher
}
```

`satEllip.orbitGoal` bekommt `peAlt:150000, apAlt:1.6e6`. Missionstext ergänzt
(»beides muss stimmen«).

**Gemessen:** Ring jetzt Pe 150 / Ap 1600 km, `orbitGoalMet` auf genau dieser Bahn
**true**; die alte gemalte Kreisbahn 1500/1500 liefert **false**. Kreis-Ziele
unverändert (GEO-Ring 1998/1998 km).

### 5. Antenne »Quassel«: Ring statt Mast (Wunsch)

**Wunsch:** »Sie ergibt strukturell zwischen zwei Modulen keinen Sinn, sieht
merkwürdig aus. Bau sie mehr wie den RCS-Thruster-Ring mit Mini-Funkantennen an der
Seite und versteckbar in einer Servicebucht M. In die Info mitschreiben, dass sie
wichtig ist, um nach Fluchtflug von Leibniz im Sonnenorbit noch Empfang zu haben.«

- Maße **Ø 4 × 5 → Ø 11 × 2,5** (wie RCS-Ring und Scheinwerferring). Ein Ø-4-Mast
  zwischen zwei Ø-10-Teilen sah aus, als sei die Rakete dort durchgebrochen.
- Neuer Mesh-Zweig: weiße Manschette + Goldband, vier per `lookAt` schräg nach AUSSEN
  gerichtete Richtantennen (Ausleger + Schüssel + Erregertöpfchen), zwei Stabantennen.
  Die Schüsseln MÜSSEN nach außen zeigen – nach oben sieht es sofort falsch aus.
- Infotext nennt jetzt ausdrücklich: Pflicht für jede SONDE außerhalb von Leibniz'
  Sphäre, sonst Funkstille (keine Drehung, kein Schub); dazu Relais und Servicebucht M.

**Gemessen (CFD `aero(...).Cd`):** ohne Antenne 0,338 · mit Antenne 0,413 · mit
RCS-Ring 0,413 (also identisch zum Ring statt eines künstlichen Durchmesser-Sprungs) ·
Antenne in Servicebucht M **0,341 statt 0,833**. `BAY_FITS` kannte `antenna` schon.

### 6. NEU: Rover »Krabbe« (Vorbild Curiosity)

Größter Punkt. Ein Rover ist das Gegenstück zum Lander: Der Lander beantwortet
»komme ich heil an?«, der Rover »was ist da eigentlich?«.

**Konstanten** (neben `FOOT_MAX`/`FOOT_STEP`):

```js
const ROVER_SPEED = 2.2;   // Einheiten/s vorwärts, rückwärts halb
const ROVER_TURN  = 1.1;   // rad/s
const ROVER_CLEAR = 0;     // Ursprung des Meshes liegt auf der RADAUFSTANDSFLÄCHE
const ROVER_DRIVE_W = 1.2, ROVER_IDLE_W = 0.15, ROVER_LAMP_W = 0.30, ROVER_SOLAR = 1.0;
const ROVER_SAMPLE_DIST = 250, ROVER_SAMPLES = 3;
```

**Bauteil** `rover`: `type:"rover"`, 900 kg (Curiosity: 899 kg), Ø 9 × 10, Tech
`explore`, `charge:400`, 1500 Münzen. Reist **HOCHKANT** – `buildPartMesh("rover")`
dreht `buildRoverMesh(true)` um `rotation.x = π/2` (Fahrtrichtung +Z wird +Y), dazu
Adapterring und zwei Spanngurte. Mast und Bohrarm klappen für den Transport an
(`stowed`), sonst ragt der 6 Einheiten hohe Mast über den Ø-9-Umriss hinaus.

**`buildRoverMesh(stowed)`**: Ursprung = Fahrzeugmitte auf Radaufstandshöhe,
Fahrtrichtung +Z (gleiche Konvention wie `buildAstronaut`). Flache Wanne, Solardeck,
Goldfolie, **6 Räder als GRUPPEN** (`name:"wheel"`, Reifen + 4 Profilstege als
Kinder – als Geschwister verlören sie beim Drehen ihren Versatz und die Drehung wäre
unsichtbar), Rocker-Schwingen, Mastkopf mit 2 Kameraaugen, Antenne,
Instrumentenkasten, Bohrarm, 2 Scheinwerfer (`name:"roverLens"`).

**Verstauen im Starship:** `satInStarship` → **`cargoInStarship`** umbenannt und auf
`CARGO_TYPES = ["sat","rover"]` erweitert (5 Aufrufstellen). `VAB.bayError` bekommt
eine eigene Rover-Regel: Der Rover belegt den Frachtraum ALLEIN (»das dann voll ist«) –
Rover + Satellit wird abgelehnt, Tanker-Starship ohnehin.

**Flug-Logik** (neu in `Flight`, Muster wie `this.eva`):

| Methode | Zweck |
|---|---|
| `roverTargetOk()` | "" oder Grund: nur gelandet, **nicht auf Leibniz**, nicht auf Gasriesen |
| `deployRover()` | [N] am Boden: Teil aus Stack+Segment, `rebuildRocket`, Mesh + SpotLights, seitlich absetzen |
| `toggleRoverControl()` | **[Umschalt+V]** Schiff ↔ Rover |
| `toggleRoverLamps()` | [Umschalt+L] am Steuer (`toggleLamps` leitet weiter, wie bei EVA) |
| `roverSample()` | [B] am Steuer (`runExperiment` leitet weiter) |
| `stepRover(dt,warp)` | Fahren (W/S) + Lenken (A/D), Strombilanz, Oberflächenklemmung |
| `addRoverTrack(b)` | Reifenspur im selben `footMesh`-Ringpuffer wie die Fußspuren |
| `startFromRover(a)` | geparkten Rover aus dem Hangar übernehmen |

`stepRover` MUSS an ZWEI Stellen laufen – normal UND im `landed`-Zweig von `step()`,
der vorzeitig `return`t (dieselbe Falle wie bei `stepEVA`: dort waren es 312 km
Abstand nach 2 s). Steuer-Block und `_rcsWasRot` bekommen `!this.roverActive`;
`canWarp` deckelt am Steuer auf 2× (der PARKENDE Rover bremst nicht – wer auf
Sonnenlicht wartet, darf vorspulen).

`deployRover` lässt das Schiff **nachsacken**: Es wird um die Rover-Höhe kürzer,
`landedRel` muss auf `b.R + height()/2 + clear` neu gesetzt werden – sonst schwebt es
(gemessen 5 Einheiten). Verifiziert: Schiffsmitte 6,50 → 1,50.

**Strom:** Das Solardeck liefert BEWUSST weniger, als Fahren zieht (1,0 gegen 1,35).
Erster Wurf mit 1,6 → der Balken stand nach einer halben Stunde Fahrt immer noch auf
400, die Batterie war bedeutungslos. Jetzt: Tag ca. 19 min Fahrt, Nachtseite ca. 5 min,
im Stehen +0,85/s. Geladen wird über dieselbe `sunlit()`-Prüfung wie beim Schiff.

**Bodenproben [B]:** `Game.roverSamples` (`"MINZI-1"`, …), max. `ROVER_SAMPLES` = 3 je
Welt, jede weitere braucht `ROVER_SAMPLE_DIST` = 250 Einheiten (ca. 90 m) Fahrstrecke
seit der letzten. Ohne diese Bedingung stünde der Rover neben dem Lander und man
drückte dreimal [B]. Wissenschaft `(R>400 km ? 55 : 40) · (1 − 0,25·have)`, dazu
Wissenschaftler-Bonus und Stationslabor ×1,5. 20 Energie je Bohrung.

**Persistenz:** `settleCrewAndAssets` parkt einen zurückgelassenen Rover als
`{kind:"rover", body, dir:[x,y,z], charge, name, stack:["rover"]}` (Cap 6) –
**körperfest wie Flaggen und Anomalien**, absolute Koordinaten blieben im Sonnensystem
stehen. `assetPos`/`assetVel` bekommen einen Rover-Zweig
(`bodyPos + dir*(R+ROVER_CLEAR)`), `spawnAssets` ein Rover-Mesh, `frame()` richtet es
auf der Oberfläche aus, AdminCam `rebuildAssets` und die Positionierung ebenso,
`pumpToAsset` überspringt Rover. `assetFlyReason` gibt für Rover "" zurück (er fliegt
nicht, er fährt), `ASSET_ICON.rover = "🛻"`, Knopf »Weiterfahren«.

`startFromRover` braucht ein Fahrzeug, weil `Flight` ohne `this.v` nicht läuft:
Träger ist die **Landeplattform** (`["probeS","rover"]`), die sofort abgesetzt wird und
danebenstehen bleibt – wie Pathfinder/Sojourner. `roverSolo` sorgt für den ehrlichen
Hinweis beim Zurückschalten (»kein Triebwerk«).

**Missionen** (persistent über `Game.roverSamples`, NICHT als Flug-Zuwachs – Begründung
wie bei `flagMonti`: ein zweiter Anlauf kostet eine interplanetare Reise):

- `roverMinzi` »Rover »Krabbe« auf Minzi«, 120 Wissenschaft, req `minziLand`
- `roverFar` »Rover am Rand des Systems« (NEWTON), 200 Wissenschaft, req
  `roverMinzi` + `newtonSoi`

State-Feld: `roverBodies:[...new Set(Game.roverSamples.map(x=>x.split("-")[0]))]`.

**HUD:** zwei Zeilen in `hudLeft` (Batterie + »Nächste Bodenprobe in … m«).
**Missionszentrale:** neue Sektion »Bodenproben«. **KEYMAP:** [N], [B], [Umschalt+L],
[Umschalt+V] ergänzt. `newGame()` und `migrateGame()` legen `roverSamples` an.

### Regressionsstand 2026-08-09

| Test | Ergebnis |
|---|---|
| Teile gesamt / `CATS`-Summe | **63 / 63**, keine Dubletten, alle mit Kosten + gültigem Tech-Knoten |
| `buildPartMesh` für alle 63 | fehlerfrei |
| PartIcons alle 63 gerendert | 403–2177 nicht-transparente Pixel (Referenz vorher 432–2500) |
| 15 Tutorial-Stacks | alle bauen, `capError` überall null |
| 60 Missionen | alle `req` auflösbar, kein `check` wirft |
| Halteklammern Rampe / nach Zündung | 0,00° / 13,75° |
| RCS 30/69/71/200 km (mit Ring) | 13,75 / 13,75 / 103,13 / 103,13° |
| Gravity Turn Tutorial-Rakete (mit RCS) | Orbit nach 191 s, Pe 75 km, Reglerfehler 2,1° |
| Steilpass-Ring | Ellipse 150 × 1600 km, erfüllt den eigenen Check |
| GPS-Kette (1 → 3 Peilsender) | gps1 + gps3 erfüllt, Migration korrekt |
| Antenne Cd (frei / in Bucht M) | 0,413 / 0,341 |
| Rover: absetzen, fahren, Probe, parken, Hangar-Wiederaufnahme | vollständig, Batterie 400 → 39 über Nacht |
| Rover-Ursprung über der Kugel | 0,000 (sitzt auf den Rädern) |
| `frame()` mit Rover, in der Karte, nach Umschalten | fehlerfrei |
| Konsole (Halle, Flug, Missionen, Hangar) | fehlerfrei |

---

## 2026-08-09 (2) – Infotext-Formatierung · Rettungsmissionen · Docking-Port am Starship

Nachtrag zum selben Tag. Alles in `index.html`.

### 1. Bauteil-Infotexte: HTML wurde roh angezeigt (Bugfix)

**Symptom:** In den Bauteilkarten standen die Tags im Klartext – »sitzt bündig im Stapel und
passt in eine `<b>`Servicebucht M`</b>`.`<br>`« (Screenshots Simon).

**Ursache:** `VAB.renderParts` setzte den Text mit `d.textContent = p.info`. Die Infotexte
enthalten aber seit jeher Auszeichnung (`<b>` für Tasten und Warnungen, `<br>` für Absätze).

**Fix:** `d.innerHTML = p.info || ""`. Unbedenklich – `info` ist Text aus der Quelldatei,
keine Nutzereingabe.

**Betroffen waren nicht nur die neuen Teile:** auch »Leibniz II« (`<b>Mk2 (Dreifach)</b>`)
und der Scheinwerferring (`<b>[⇧L]</b>`) zeigten das schon vorher.
Verifiziert: In den Rubriken Kommando und Nutzlast **0 Karten mit rohen Tags**, dafür
3 bzw. 3 Karten mit echten `<b>`-Elementen.

### 2. Rettungsmissionen: Wracks als ZIEL + fünf Verschollene

**Bug-Report:** »Bei ›Rettungsmission!‹ keine Ahnung, wo die Crew im Orbit ist. Sollte per
Ziel anwählbar sein wie die ISS.«

**Fix a) Wracks in `targetList()`** (`kind:"wreck"`), analog zu Station und Tankern:

```js
const hereKey = bodyKey(this.landed ? LEIBNIZ : this.body());
for(const d of (Game.assets||[])){
  if(d.kind!=="wreck" || !d.crew || !d.crew.length || d.body!==hereKey) continue;
  const b = BODY_BY_NAME()[d.body] || LEIBNIZ;
  const r = b.R + d.alt, w = Math.sqrt(b.mu/Math.pow(r,3));
  list.push({kind:"wreck", name:d.name||"Wrack", alt:d.alt, ap:d.alt, pe:d.alt,
    crew:d.crew, lost:d.lost, phase0:d.phase, w,
    pos:t=>this.assetPos(d,t), vel:t=>this.assetVel(d,t)});
}
```

Damit greifen rosa Anflug-Assistent, ◆-Marker und HUD-Zielzeile wie bei der Station.
`targetInfo` nennt zusätzlich die Person an Bord und die Bedingung (< 40 m, < 4 m/s).
Nur Wracks um den Körper, in dessen Sphäre man gerade steckt.

**Fix b) `checkRescue` akzeptiert jedes BEMANNTE Schiff** (`isCrewedStack`) statt nur
`type==="pod"` – vorher war ausgerechnet das Starship mit 6 Plätzen kein Rettungsfahrzeug.

**Neu: die Nebenmissionen »Rettungsmissionen«** (Wunsch Simon). Konstante `LOST_CREW`,
fünf Einträge, freigeschaltet mit `rescue1`:

| id | Name | Rolle | XP | Bahn | Prämie |
|---|---|---|---|---|---|
| lost1 | Wanda Kirchhoff | pilot | 25 | 140 km | 1200 |
| lost2 | Baran Yildiz | ing | 25 | 320 km | 1500 |
| lost3 | Marlene Voss | sci | 32 | 700 km | 1900 |
| lost4 | Tomás Ferreira | pilot | 32 | 1400 km | 2400 |
| lost5 | Ingrid Halvorsen | sci | 40 | 2400 km | 3200 |

- Kreisbahnen und äquatorial – `assetPos` kennt nichts anderes. Die Staffelung
  140 → 2400 km IST die Schwierigkeitskurve (der letzte liegt über der Synchronbahn).
- `xp` ist der Grund, warum man sie holt: 25 XP = Veteran*in, 40 = LEGENDE (`XP_LEVELS`).
  So jemanden bekommt man über die Ausbildung sonst nur für 310 Wissenschaft.
- `spawnLostCrew()` legt die Wracks an, **idempotent** über `a.lost`; gerufen in
  `checkMissions` beim Abschluss von `rescue1` (samt `spawnAssets()` und einer erklärenden
  Meldung) und in `migrateGame` für Bestands-Saves, die `rescue1` schon haben.
- ⚠️⚠️ **BEWUSST KEINE `MISSIONS`-Einträge.** Fünf davon würden die 1–3 Vertragsplätze der
  Hauptlinie belegen, und eine Rettung ist Gelegenheitsarbeit: Man fliegt hoch und nimmt mit,
  wen man erreicht. Sie stehen als eigener Abschnitt in der Missionszentrale (wie
  Nebenverdienste und Flaggen) und lösen beim Landen selbst aus.
- ⚠️⚠️ **Geld + sehr erfahrener Mensch im Kader, aber KEINE Wissenschaft.** `onLanded`
  unterscheidet zwei Fälle: eigene gestrandete Crew wie bisher (+3 XP, +25 Wissenschaft je
  Person), Verschollene: `Game.funds += cash`, neuer `Game.roster`-Eintrag mit 25–40 XP,
  0 Wissenschaft. Begründung im Code: Eine Rettung ist kein Experiment – man lernt nichts
  Neues über das Sonnensystem, man holt jemanden nach Hause.
- Neue Save-Felder: `Game.lostRescued` (in `newGame` und `migrateGame`).

**Verifiziert:** vor `rescue1` 0 Wracks · danach 5 (140/320/700/1400/2400 km) · doppeltes
`spawnLostCrew()` + `migrateGame()` erzeugt keine Doppelgänger · `[Z]`-Liste zeigt Station +
5 Wracks · alle fünf nacheinander gerettet → **Kader 6 → 11** (4× Veteran*in, 1× LEGENDE),
**+10 200 Münzen, 0 Wissenschaft**, keine Wiederbelebung beim erneuten Spawn.

### 3. Docking-Port in der Starship-Nase (Wunsch)

**Wunsch:** »Docking-Port bei Starship (Nase klappt ab) für Große Pause einbauen, damit ich
auch mit Starship die Station ausbauen kann.«

**a) Mesh:** Die Nase besteht jetzt aus ZWEI Halbschalen an Scharnieren (`nosePivot`,
`LatheGeometry` mit halbem `phiLength`) plus Koppelring darunter. Geschlossen ergeben sie
exakt dieselbe Ogive wie vorher. Animiert in `frame()` gegen `docked || autoDock`:

```js
const want = (this.docked || this.autoDock) ? NOSE_OPEN : 0;   // NOSE_OPEN = 1.25 rad
this.noseAnim += (want - this.noseAnim)*0.09;
this.rocketGroup.traverse(o=>{
  if(o.name==="nosePivot") o.rotation.z = -o.userData.side * this.noseAnim;
});
```

Reset `noseAnim = 0` in `start()`. Vorbild ist die Bugklappe der Crew Dragon.
Gemessen: geschlossen decken beide Schalen zusammen x ±7 (volle Ogive), offen stehen sie bei
x ±2,3…21,5 und lassen den Ring (r 2,94) im Höhenband komplett frei (engster Abstand zur
Achse dort 6,7).

**b) Logik:** `dockPort:true` an beiden Starships; neue Funktion `hasDockPort(stack)` als EINE
Quelle für den Guard in `toggleDock` und für `dockPortTop()`.

⚠️⚠️ **`starshipNoseFree(stack)`: Der Nasen-Port zählt nur, wenn über dem Starship nichts mehr
steht.** Was darüber sitzt, ragte beim Andocken durch den Koppelring in die Station – anders
als bei einer »Klette«, die immer das oberste Teil ist. Wer dort trotzdem stapeln will, setzt
eine »Klette« obendrauf.

**c) Frachtraum nimmt jetzt auch die Bucht-Teile auf.** `cargoInStarship` deckt neben
Satelliten und Rover alles ab, was in eine Servicebucht passt (`BAY_FITS`: Batterie, Solar,
Sondenkern, Antenne, Labor, Rechner) – also genau die Kleinteile, aus denen die
STATIONSMODULE gebaut werden. Oben auf die Nase gestapelt steckten sie sonst beim Andocken in
der Station. `VAB.bayError` wiegt entsprechend ALLES, was im Rumpf reist, gegen die 2500 kg;
die Frachtraum-Anzeige im VAB listet den Inhalt namentlich auf.

**d) Bugfix nebenbei: `step()` prüft auch ANGEDOCKT die Missionen.** Der `docked`-Zweig kehrt
vorzeitig zurück, der `checkMissions()`-Aufruf am Ende wurde also nie erreicht, solange das
Schiff an der Station hängt – ein mit [I] eingebautes Modul löste seine Mission erst NACH dem
Abdocken aus. Dieselbe Falle wie im `landed`-Zweig; `stepEVA` läuft dort jetzt ebenfalls.

**Verifiziert:** `[starship]` Port ja, `dockPortTop` 52 · `[lab, starship]` Höhe 52 (Labor im
Rumpf), Port ja · `[dock, lab, starship]` Höhe 55, Port ja · `[lab, starshipTank]` Höhe 59,
Port **nein** (Tanker hat `bay:0`, das Labor stapelt) · Anflug mit Starship aus 80 m:
angedockt nach 62 s, Nase auf ±1,22 von 1,25 · `[I]` baut das Labormodul ein, `modLab` löst
noch angedockt aus · Starship rettet Verschollene.

### Regressionsstand 2026-08-09 (2)

| Test | Ergebnis |
|---|---|
| Teile / `CATS`-Summe | 63 / 63, alle Meshes bauen |
| PartIcons alle Rubriken | keine leeren Icons |
| 15 Tutorial-Stacks | `capError` null, Meshes bauen |
| 60 Missionen | kein `check` wirft |
| Bauteilkarten Kommando + Nutzlast | 0 rohe Tags, echte `<b>`-Elemente |
| Fünf Rettungen | Kader 6 → 11, +10 200 Münzen, 0 Wissenschaft |
| Doppeltes `spawnLostCrew` / `migrateGame` | keine Doppelgänger |
| Starship-Docking + Modul-Einbau | angedockt nach 62 s, `modLab` löst angedockt aus |
| Konsole (frischer Tab, alle Screens) | fehlerfrei |

---

## 2026-08-10 – Grafik: Bloom & Flug-Schatten auf »Hoch«, gekrümmter Horizont

Alles in `index.html`. Wunsch Simon nach einer Brainstorming-Runde über CesiumJS
(verworfen: Cesium lädt Worker/Assets per fetch nach und ist damit im
Doppelklick-Betrieb tot, es ist auf die Erde und auf gekachelte Daten gebaut, und
es bringt eine eigene Engine mit – die gesamte Shader-Bildsprache müsste weg).
Stattdessen drei gezielte Eingriffe am eigenen Renderer.

### 1. Bloom (`Bloom` / `BLOOM_*`) – NUR Grafikstufe »Hoch«

Neuer Block direkt vor `const Flight`. Sonne, Abgasstrahl, Plasma, Polarlicht,
Kometenschweif und der Sonnenglanz auf dem Meer hörten an ihrer Silhouette hart
auf; der Lichthof, der in Linse und Auge entsteht, fehlte.

**Warum das jetzt geht, obwohl Postprocessing für Schulrechner verworfen wurde:**
Es gibt inzwischen die GRAFIKSTUFEN. »Niedrig« und »Mittel« rendern weiterhin
Pixel für Pixel wie vorher – nur `high` bezahlt den Effekt. Neue Preset-Felder:
`bloom` (bool) und `flightShadow` (px).

Aufbau (7 Fullscreen-Pässe, kein EffectComposer – der liegt in three unter
examples/js und ist im lokalen UMD-Build gar nicht enthalten):

1. Szene → `rtScene`
2. Schwelle + Viertelung → `rtA`
3. feine Stufe 1/4: `rtA` -H-> `rtB` -V-> `rtA`
4. weite Stufe 1/8: `rtA` -H-> `rtC` -V-> `rtD`
5. Composite (`base + strength*(0.62*fein + 0.38*weit)`) → Bildschirm

- ⚠️⚠️ **LDR-Bloom, kein HDR.** Float-Renderziele brauchen auf WebGL1
  Extensions, die auf Schulrechnern fehlen können (dieselbe Überlegung wie bei der
  bewusst 16-bittigen Küstentextur). Geschwellt wird das fertige 8-Bit-Bild mit
  weichem Knie. Alle »nicht heller als X, sonst brennt es aus«-Deckel behalten
  damit ihren Sinn.
- ⚠️⚠️ **MSAA:** Ein normales Renderziel hat keins. Auf WebGL2 deshalb
  `WebGLMultisampleRenderTarget` (samples 4); nur auf einem reinen
  WebGL1-Treiber fällt die Kantenglättung weg. `Bloom.msaa` sagt, was es wurde.
- ⚠️ Reihenfolge: Composite ZUERST, dann `renderNavball`. Der Navball ist ein
  INSTRUMENT und darf nicht glühen. Das Composite-Viereck schreibt keine Tiefe,
  sonst findet `clearDepth()` im Navball-Ausschnitt eine volle Maske vor.
- ⚠️ In der KARTE ist Bloom aus – Ap/Pe-Marker und die dünnen Bahnbänder sollen
  scharf ablesbar bleiben (dieselbe Überlegung wie beim Kamerawackeln).
- Neue Klammer `Flight.renderScene(w,h)`: EINE Stelle für »Szene zeichnen«, weil
  `savePhoto` im Klick-Handler neu rendern muss. Ohne sie bekäme das PNG kein Bloom.

**Zwei Fehler beim Bau, beide gemessen gefunden – für HSP zum Nachbauen wichtig:**

- ⚠️⚠️ **Uniforms gehören IN den ShaderMaterial-Konstruktor.** three merkt sich
  das uniform-OBJEKT beim ersten Compile in den materialProperties; ein
  `mat.uniforms = {...}` danach wird still ignoriert, die Sampler bleiben
  ungebunden. Symptom: `rtScene` Mittel 206, alle Bloom-Ziele exakt 0.
- ⚠️⚠️ **`src` und `dst` eines Blur-Halbschritts dürfen NIE dasselbe Ziel sein.**
  Der erste Wurf blurte rtA→rtB horizontal und dann rtB→rtB vertikal – in WebGL
  undefiniert, der Treiber liefert Schwarz (und meldet »Feedback loop formed
  between Framebuffer and active Texture«). Die Kette steht deshalb jetzt
  ausgeschrieben in `render()` statt hinter einem Helfer mit vier gleich
  aussehenden Argumenten.

**Schwelle ist GEMESSEN, nicht geschätzt** (`thresh` 0,82 · `strength` 0,80 ·
`knee` 0,20). Der erste Wurf stand auf 0,62 – und weil Leibniz' Taghimmel
großflächig heller ist, glühte er komplett mit: reinweiße Pixel 4,9 % → 11,5 %.
Histogramm der Aufstiegsszene (Anteil des Bildes über der Schwelle):

| Schwelle | 0,62 | 0,70 | 0,80 | 0,86 | 0,90 |
|---|---|---|---|---|---|
| Anteil über Schwelle | 36 % | 29 % | 22 % | 16 % | 8,6 % |
| Zunahme reinweiß (Stärke 0,85) | +3,6 pp | +3,6 pp | +0,8 pp | +0,6 pp | +0,4 pp |

Der Himmel sitzt als Klumpen bei Luminanz 0,50–0,56, die wirklich hellen Dinge im
obersten Sechzehntel. Die Schwelle MUSS also über den Himmel.
Verifiziert per Differenzbild: Der Lichthof sitzt am beleuchteten Rumpf, der
schwarze Hintergrund bekommt exakt 0 (max. Zugewinn +224 an der hellsten Kante).

**Kosten gemessen** (1668×1428, GPU-Sync per `readPixels`, Median aus 3×25 Frames):
Orbitszene 0,36 ms ohne → 1,81 ms mit = **+1,45 ms**. `gl.finish()` taugt dafür
NICHT (misst nur die CPU-Abgabe: es kamen 0,15 ms heraus), und die Bildrate ist
vsync-gedeckelt – beides führt in die Irre.

### 2. Schatten in der Flugszene (`setFlightShadows` / `updateFlightShadow`)

Die Montagehalle hatte seit jeher Schatten, die Flugszene nicht – und das fehlte
genau dort am meisten, wo man am längsten hinsieht: auf der Rampe. Ohne
Schlagschatten steht die Rakete nicht auf dem Beton, sie schwebt darüber.
Nur `Settings.q.flightShadow > 0`, also nur »Hoch« (2048 px, PCFSoftShadowMap).

- ⚠️⚠️ **Die Lichtposition MUSS kurz sein.** `sunLight` stand auf
  `groundSunDir · 1e7`. Für die BELEUCHTUNG ist das egal (ein DirectionalLight
  benutzt nur die Richtung, kein Pixel ändert sich), für den SCHATTEN nicht:
  Dessen Kamera sitzt auf der Lichtposition, und bei 1e7 m löst float32 gerade
  noch ganze Meter auf. Neue Konstante `SHADOW_SUN_DIST = 2500`; dieselbe
  Überlegung wie in der Halle, wo die Position auf 900 normiert wird.
- ⚠️⚠️ **`light.castShadow` wird NIE mitten im Flug umgeschaltet.** Die Zahl der
  schattenwerfenden Lichter steckt im Programm-Schlüssel von three: 1→0 übersetzt
  sämtliche Materialien der Szene neu. Stattdessen bleibt das Licht Werfer und der
  PASS wird über `renderer.shadowMap.autoUpdate` abgeschaltet, solange weder
  Gelände noch Rampe sichtbar sind. Verifiziert: Orbit und Karte `autoUpdate`
  false, Rampe true.
- ⚠️ Fenster ±`clamp(max(H·0,85, 130), 130, 460)`, also an die Raketenlänge
  gekoppelt (2048 px auf ±130 = 0,13 m je Texel). Die SEITENlänge muss nur die
  WERFER fassen: Ein senkrechter Stapel belegt quer zur Lichtrichtung H·cos(Höhe),
  und sein Schlagschatten liegt in derselben Projektion – tiefe Sonne braucht
  KEIN breiteres Fenster. Die far-Ebene dagegen schon (der beschattete Boden liegt
  um H/sin(Höhe) weiter am Strahl, bei 9° Sonnenstand gemessen 755 Einheiten für
  einen 119er Stapel), deshalb pauschal +2200 Luft nach hinten – bei
  orthografischer Projektion ist die Tiefe linear, das kostet keine Genauigkeit.
- ⚠️ `normalBias` 0,6 statt reinem bias (Lehre aus der Halle), `bias` −0,00015.
- ⚠️ Werfer: Rakete, Rampe, Droneship – **nicht** Flammen, Kondensstreifen und
  Fallschirm (additive Effekte ohne Körper wären schwarze Klötze). Empfänger:
  Gelände, Strand, Rampe, Droneship. Meer/Himmel/Wolken/Polarlicht sind eigene
  ShaderMaterials und nehmen an three's Schattenrechnung ohnehin nicht teil.
- ⚠️ `markShadowRoles()` muss nach JEDEM `rebuildRocket()` laufen (Stufentrennung,
  Fairing, Aussetzen) – verifiziert: 26 Werfer vor, 6 nach der Trennung.
- ⚠️ Der Kontaktschatten-Blob `shipBlob` ist auf »Hoch« AUS: Er wäre doppelte
  Verdunklung und säße an der falschen Stelle (immer senkrecht unter dem Schiff,
  der echte Schatten wandert mit der Sonne). Gleiche Regel wie `VAB.blobs`.

**Kosten:** Bodenszene an der Rampe 5,36 ms mit Bloom+Schatten gegen 3,79 ms ohne
beides; 10,1 % der Bildpixel ändern sich sichtbar.

### 3. Der »unrunde Horizont« ist behoben (BUGFIX, stand als OFFEN im CLAUDE.md)

**Symptom** (Bug-Report Simon, Screenshot bei 9 km): Beim Aufstieg knickt die
Horizontlinie sichtbar ab – linke Bildhälfte Kugel in 90…121 km, rechte Hälfte
Strand/Meer in 53…64 km.

**Ursache:** Gelände-, Strand- und Meeresscheibe sind EBEN, der Planet krümmt sich
weg. Gemessen stand der Rand des Fern-Meeres **8692 m** über der Kugel und bildete
damit die Silhouette. Strand: 8338 m.

**Fix, drei Teile:**

a) **Ring-Tessellierung statt Fächer** (neue Funktion `ringDiscGeometry(R, rings,
   segs)`, `DISC_RINGS = 8`). Strand und Fern-Meer waren `CircleGeometry` – ein
   Mittelpunkt plus 4000 Randscheitel, mit bis zu 40 km langen Dreiecken. Damit
   lässt sich keine Schüssel darstellen. Ringe LINEAR gestaffelt (nicht
   quadratisch wie `terrainGeometry`): Für die Krümmung zählt gleichmäßiger
   Abstand, der Sehnenfehler ist (Ringabstand)²/(8R) = 5,5 m bei 8 Ringen.

b) **`wobbleRim` zieht jetzt alle Ringe mit** (Faktor `f0 = r/R`): Der äußerste
   Ring landet exakt auf der Uferlinie wie beim alten Fächer, die inneren
   skalieren proportional. Neue Parameter `bend`/`off` backen die Krümmung in die
   Höhe (nur Strand – das Meer krümmt der Ozean-Vertex-Shader, den es sich mit dem
   feinen `seaPatch` teilt).

c) **EXAKTE Absenkung, nicht die Parabel.** Neue Funktion `sphereDrop(d2)` =
   `R − √(R²−d²)`, EINE Quelle für Gelände, Strand und `seaHeight`; im
   Ozean-Vertex-Shader derselbe Term ausgeschrieben.
   ⚠️⚠️ Die naheliegende Näherung `d²/(2R)` senkt zu WENIG ab: Die Differenz
   d⁴/(8R³) sind bei 100 km **61 m**, und damit stand der Scheibenrand immer noch
   über der Kimm und bildete weiter die Silhouette (Raycast: oberhalb der Kimm traf
   der Strahl die Kugel gar nicht mehr, das Meer schon). Gemessen 65 m Rest mit
   Parabel, ~1 m mit der Wurzel.

**⚠️⚠️ Warum das die Physik NICHT anfasst:** Gemessen wird ab dem ANKER, und der
liegt immer unter dem Schiff – `sphereDrop(0) = 0`. Landefläche, Aufsetzpunkt,
Autopiloten, Bäume und Gischt sehen unverändert dieselbe Höhe; gebogen wird nur,
was weiter weg ist (1 km → 0,83 m · 20 km → 333 m · 40 km → 1335 m · 100 km →
8392 m). Verifiziert: `terrainMeshH(0,0)` = 0,000, Höhe auf der Rampe = halbe
Raketenlänge an allen drei Rampen, sanfter Hop landet sauber.

**Messungen (Höhe des Scheibenrands über der Kugel):**

| | vorher | nachher |
|---|---|---|
| Fern-Meer (Rand bei 102 km) | 8692 m | **1 m** |
| Strand (Rand bei 100 km) | 8338 m | **58 m → ~1 m mit exaktem Term** |

**Horizontform, Raycast über 19 Bildspalten, Restfehler nach Abzug der ECHTEN
Krümmung (Parabel-Fit):**

| Höhe | Horizont aus | Entfernung | theoretisch | Restfehler |
|---|---|---|---|---|
| 2 km | Meer | 76–103 km | 49 km | 0,64 px |
| 9 km | Meer | 76–103 km | 104 km | 2,8 px |
| 15,5 km | Meer | 77–104 km | 136 km | 4,4 px |
| 17 km | Kugel | 137–152 km | 143 km | 0,55 px |
| 30 km | Kugel | 186–210 km | 190 km | 0,54 px |

Zum Vergleich stand vorher im CLAUDE.md: Abweichung von der Ausgleichsgeraden
9,5 px, mit sichtbarem Knick zwischen den Bildhälften. Der Knick ist weg.

**Kosten: keine messbaren.** A/B im selben Bild, Median aus 3×25 Frames:
Fächer 4,808 ms · 8 Ringe 4,788 ms · 4 Ringe 4,756 ms. Die 112 000 zusätzlichen
Dreiecke kosten −0,02 ms, also nichts – die Bodenszene ist füllraten-, nicht
vertexgebunden. (Eine frühere Messung von +1,4 ms war ein Artefakt geänderten
Szenenzustands zwischen den Läufen.)

**⚠️ Noch OFFEN – was der Fix NICHT löst:** Unter 16 km bildet weiterhin die
Meeresscheibe den Horizont (bei 76–103 km), darüber die Kugel (137–152 km). Die
Scheibe reicht ab ~9 km Höhe nicht mehr bis zur echten Kimm, und die grobe
`SphereGeometry(R, 128, 64)` sackt an ihrer Silhouette um bis zu 180 m durch – die
Kugel liegt dort also UNTER der korrekt gekrümmten Scheibe und kommt nicht zum
Vorschein. Der Sprung der Horizontentfernung beim 16-km-Wechsel bleibt damit
bestehen; er ist nur nicht mehr von einem 8,7-km-Höhenversatz begleitet. Die
saubere Lösung dafür ist eine Chunked-LOD-Kugel (Cube-Sphere mit prozeduraler
Verfeinerung aus `terrainH`), die Geländescheibe UND grobe Kugel ersetzt – ein
eigenes, großes Stück Arbeit, das den Ozean-Shader mit betrifft.

### 4. Kleinkram

- ⚠️ **Zum zweiten Mal in die dokumentierte Falle getreten:** Ein Backtick in
  einem GLSL-KOMMENTAR im Ozean-Vertex-Shader beendet das JS-Template-Literal.
  Symptom: `SyntaxError: Unexpected identifier 'vXw'`, weißer Bildschirm. Steht
  seit dem Ozean-Rewrite im CLAUDE.md – gilt auch für Kommentare.
- `applyGraphics` gibt die Bloom-Renderziele beim Herunterschalten wirklich frei
  (`Bloom.dispose()`, bei dpr 2 auf 1440p rund 40 MB) und ruft
  `Flight.setFlightShadows()`.

### Regression geprüft

| Test | Ergebnis |
|---|---|
| Alle drei Rampen starten | coast, Höhe = halbe Raketenlänge, `terrainMeshH(0,0)` = 0 |
| Bäume LMG / eq / polar | 330 / 420 / **0** (unverändert) |
| Bodenmodi inland / opensea | Sichtbarkeiten korrekt, opensea 85-km-Scheibe mit 8 Ringen |
| Sanfter Hop mit Regler | landet sauber, kein Crash |
| Wasser-Erkennung + `seaHeight` | 20 km Ost: −329 m gegen erwartete −333 m Absenkung |
| Stufentrennung | Schattenwerfer 26 → 6, Flammen bleiben ausgenommen |
| Orbit / Karte | Schattenpass aus, Bloom in der Karte aus |
| Konsole (frischer Tab) | fehlerfrei |

---

## 2026-08-10 (2) – Sonne mit Bloom, Bloom im Universum-Bildschirm, Andock-Meldung

### 1. Lens-Flare der Sonne (`drawLensflare`) – Vorlage war ein KSP-Bild

Drei Eingriffe, alle in `drawLensflare`:

- **Kern schrumpft, wenn Bloom an ist** (110·S → 66·S, dafür heller). Das ist der
  ganze Trick: Ein Hof, den der Bloom-Pass aus einem WIRKLICH hellen Kern rechnet,
  sieht aus wie Licht – ein von Hand gemalter Verlauf sieht aus wie ein gemalter
  Verlauf. Auf »Niedrig«/»Mittel« bleibt der breite gemalte Kern, sonst wäre die
  Sonne dort plötzlich winzig (`glow = !Bloom.enabled()`).
- **NEU: warmer Schleierstreifen** (»veiling glare«) quer durchs Bild – das
  auffälligste Merkmal der Vorlage und vorher gar nicht vorhanden. Gemacht als
  anisotrop gestauchter Radialverlauf (`scale(1, 0.055)`); ein linearer Verlauf in
  einem Rechteck hätte harte Kanten oben und unten. ⚠️ Sehr niedriges Alpha
  (0,60/0,17) – additiv über den halben Bildschirm summiert sich das sonst zu
  Milchglas.
- **Strahlenkranz: 6 statt 8 Spikes**, unterschiedlich lang (Tabelle
  `[Winkel, relative Länge, Breite]`) mit dominantem waagerechtem Paar, warm
  getönt statt reinweiß. Gleich lange Strahlen lesen sich als Stern-SYMBOL, die
  Unregelmäßigkeit lässt sie nach Optik aussehen.
- **Blendenreflexe halbiert** (Radien und Alpha), harter »Seifenblasen«-Rand nur
  noch an den kleinen. Sie waren mit Radien bis 140·S die auffälligsten Objekte im
  Bild – ein Blendenreflex ist ein NEBENeffekt, sobald man ihn zuerst sieht, ist
  er zu stark.

### 2. Bloom auch im Universum-Bildschirm (`makeBloom` / `AdminCam._bloom`)

⚠️⚠️ `Bloom` ist jetzt eine **FABRIK** (`function makeBloom(){ return {…}; }`,
`const Bloom = makeBloom()`), kein Singleton mehr: Renderziele und Texturen
gehören zu GENAU EINEM WebGL-Kontext, und Flugszene und AdminCam haben eigene
Renderer. Ein geteiltes Objekt hätte den einen die Renderziele des anderen binden
lassen. `AdminCam.frame()` legt sich beim ersten Bild seine eigene Instanz an;
`applyGraphics` gibt beim Herunterschalten BEIDE frei.
Verifiziert: eigene Instanz, eigenes Renderziel, MSAA aktiv, nach dem
Herunterschalten beide `rtScene` null.

### 3. »[I] transferiert das Modul nicht« (BUGFIX – es war die MELDUNG)

**Bug-Report Simon:** Marie-Curie-Modul dabei, angedockt, [I] gedrückt – nichts
passiert.

**Nachgestellt und gemessen:** Die Einbau-Logik ist in Ordnung. Getestet mit dem
Labor offen im Stack, in einer Servicebucht, im Starship-Frachtraum und doppelt –
in allen vier Fällen wird `lab` aus dem Stack entfernt, `modLab` gesetzt, die
Station neu gebaut und (bei aktiver Mission) die Mission abgeschlossen.

**Die Ursache ist der Andock-AUTOPILOT:** Aus 120 m braucht er gemessen
**74 Sekunden** bis `docked` true wird, und in dieser ganzen Zeit antwortete
[I] mit »Erst an der »Großen Pause« andocken [L] – dann einbauen!«. Man DRÜCKT ja
gerade [L], der Autopilot fliegt sichtbar an, und das Spiel sagt trotzdem, man
solle andocken. Fix in `installModule`:

```js
if(!this.docked){
  if(this.autoDock){
    const d = Math.round(this.pos.distanceTo(stationPos(this.t)));
    this.showMsg("🤖 Der Andock-Autopilot fliegt noch an – noch " + d +
                 " m. Sobald »🔗 ANGEDOCKT« steht, baut [I] das Modul ein.", 4);
  } else { …alte Meldung… }
  return;
}
```

⚠️ Der Hinweis »Modul an Bord erkannt – mit [I] einbauen!« gibt es bereits: Ihn
setzt `dockNow()` per `setTimeout(…, 5200)`, also nach der Andock-Meldung.

**Die Station WÄCHST bereits korrekt** (auch nachgemessen, es war kein Bug):

| Ausbaustufe | Spanne | Volumen | Bauteile |
|---|---|---|---|
| 0 Module | 29 × 8,2 × 24 | 5 745 | 7 |
| +modLab | 39,5 × 8,2 × 24 | 7 821 | 11 |
| +modSolar | 39,5 × 8,2 × 46 | 14 991 | 16 |
| +modHab | 39,5 × 20,7 × 46 | 37 696 | 19 |
| komplett (5) | 39,5 × 31 × 46 | **56 489** | **23** |

Also rund das **Zehnfache** an Volumen. `modScope` und `modFunk` ändern die
Hüllbox nicht (Teleskop und Antennen sitzen innerhalb), fügen aber je 2 Bauteile
hinzu.

### 4. Farbtreue geprüft (kein Regress)

Simon: »die Farben wirken minimal verblasster als vorher«. Nachgemessen, alles im
selben Bild, A/B:

| Verdächtiger | Ergebnis |
|---|---|
| Bloom an/aus | 99,27 % der Pixel **bitgenau gleich**, Sättigung **−0,05 %**, Helligkeit +0,16 % |
| `sunLight`-Abstand 1e7 → 2500 | **100 % bitgenau gleich**, größte Abweichung 0 |
| `computeVertexNormals` auf dem gebogenen Strand | 99,78 % gleich, größte Abweichung **1 von 255** |
| Gesamt (Bloom + Schatten, Rampenszene) | Sättigung −0,65 %, helle Bereiche p95 238 → 247 |

Sichtbar verblassen kann davon nichts. Wer es trotzdem dezenter will, dreht
`Bloom.strength` (0,80) herunter – das ist der einzige Regler, der die hellen
Bereiche anhebt.

---

## 2026-08-10 (3) – EINE Oberfläche: Chunked-LOD-Kugel statt Geländescheibe + grober Kugel

Alles in `index.html`. Das ist der offene Punkt aus dem Eintrag »gekrümmter
Horizont« vom selben Tag: Die Scheiben liegen seither korrekt auf der Kugel, es
gab aber weiterhin **zwei** Oberflächen – eine ebene 40-km-Geländescheibe unter
16 km Höhe und darüber eine `SphereGeometry(R,128,64)`. Jetzt trägt eine
Kachelkugel (Cube-Sphere-Quadtree mit prozeduraler Verfeinerung aus `terrainH`)
beides, von der Rampe bis zum Orbit.

### 0. Vorbemerkung zur alten Messung (wichtig fürs Nachmessen in HSP)

Die Tabelle im vorigen Eintrag (»2 km → Meer 76–103 km«) stammt aus einem
**Raycast** gegen `groundSea`. Ein Raycaster sieht den Ozean-VERTEX-SHADER nicht
und trifft deshalb die ungekrümmte CPU-Geometrie. Nachgemessen mit dem
JS-Zwilling `seaHeight` (der die Krümmung enthält), Höhe der gezeichneten
Meeresscheibe über der Kugel:

| Ost | gezeichnet (`seaHeight`) | was ein Raycast sieht |
|---|---|---|
| 20 km | **+1,3 m** | +334 m |
| 40 km | **+1,3 m** | +1 333 m |
| 80 km | **−6,2 m** | +5 311 m |

Die Krümmung war also schon in Ordnung. Wer den Horizont misst, darf **nicht
raycasten**, sondern muss die Oberfläche abtasten (`seaHeight` bzw. die
Kachel-Abfrage) und den größten Höhenwinkel suchen.

### 1. Was wirklich noch fehlte (gemessen)

Die grobe Kugel ist ein Vielflach: Ihre Flächen hängen zwischen den Ecken durch,
gemessen **−25 bis −173 m** unter R (Pfeilhöhe R·(1−cos(π/128)) = 180 m). Damit
war der Horizont oberhalb der Meeresscheibe ein 128-Eck, und jenseits von 40 km
gab es überhaupt kein Relief mehr – Gebirge am Horizont waren gemalte Textur.

**A/B über offenem Wasser** (LMG-Rampe, 19 Bildspalten, 20° Blickfeld, Restfehler
nach Parabel-Fit; ALT = grobe Kugel + Ozean, exakt rekonstruiert über die
Facetten-Ebene, NEU = Kachelkugel + Ozean):

| Höhe | ALT bildet | ALT Entfernung | ALT Fehler | NEU bildet | NEU Entfernung | NEU Fehler | Theorie √(2Rh) |
|---|---|---|---|---|---|---|---|
| 2 km | Ozean | 48,8 km | 0,04 px | Ozean | 48,8 km | 0,04 px | 49,0 km |
| 5 km | Ozean | 76,5 km | 0,06 px | Ozean | 76,5 km | 0,06 px | 77,5 km |
| 9 km | Kugel | 100,5–115 km | **3,47 px** | Kacheln | 103,3–105,3 km | **0,10 px** | 103,9 km |
| 13 km | Kugel | 117–132 km | 2,62 px | Kacheln | 122,8–124,8 km | 0,10 px | 124,9 km |
| 15,5 km | Kugel | 133–148 km | 2,35 px | Kacheln | 134–135,8 km | 0,12 px | 136,4 km |
| 17 km | Kugel | 133,5–149,3 km | 1,88 px | Kacheln | 139,5–141,8 km | 0,13 px | 142,8 km |
| 22 km | Kugel | 150,8–170,3 km | 1,67 px | Kacheln | 159,3–161,3 km | 0,13 px | 162,5 km |
| 30 km | Kugel | 181,8–198,8 km | 1,75 px | Kacheln | 184–187,5 km | 0,16 px | 189,7 km |

Also: Zittern des Horizonts **1,7–3,5 px → 0,10–0,16 px**, Streuung der
Entfernung **±8…15 km → ±1…2 km**, und **kein Sprung mehr bei 16 km**.

⚠️ Über LAND ist der Restfehler nach Parabel-Fit **kein** Qualitätsmaß mehr: Der
Horizont ist jetzt echtes Gebirge. Gemessen bei 30 km Höhe stehen dort Gipfel von
959–3 427 m in 195–234 km Entfernung – bei 3 427 m sagt die Theorie
189,7 + 64,1 = 253,8 km, passt also.

### 2. Aufbau

Neu in `index.html`, direkt hinter `planetMaterial`:

```js
const CHUNK_N = 48, CHUNK_ROOT_D = 2, CHUNK_SPLIT = 1.6;
const CHUNK_TILE_M = 364, CHUNK_SEA_D = 120, CHUNK_LH_D = 0.0075;
const CHUNK_CACHE = 200, CHUNK_BACKDROP = TERRAIN_MAX_H + 600;
const CHUNK_FACES = [ … ];        // (r × u) MUSS n ergeben!
function chunkDisp(aH, aB, d, P){ … }   // JS-Zwilling des Vertex-Shaders
function chunkColor(h, ny, fo, out, o){ … }  // aus shapeTerrain übernommen
function makePlanetChunks(body, mat){ … }
```

- Sechs Würfelseiten, je ein Quadtree. Grundstufe = Tiefe 2 (6·4² = 96 Kacheln à
  235 km), sofort beim Anlegen gebacken – sie ist der Rückfall, solange eine
  feinere Kachel noch fehlt.
- Kachel = 49×49-Gitter + Schürzenring, **ein gemeinsamer Indexpuffer** für alle.
- Attribute: `position` (relativ zum Kachelursprung!), `normal`, `uv`, `color`,
  `aObj` (Objektraum-Punkt), `aHB` (x = Landhöhe, y = Seegrund-Absenkung,
  z = Küstenabstand in m), `aTile` (Nahfeld-Kachel-UV).
- Oktaven an die Tiefe gekoppelt: `oct = clamp(d + 4, 5, TERRAIN_OCT_LOCAL)`.
- Höhenfeld mit **Halo von einer Zelle** abtasten – sonst hat jede Kachelgrenze
  eine Beleuchtungsnaht (die Normalen brauchen die Nachbarn jenseits der Kante).

**Materialvariante:** `planetMaterial(b, {sea, aux, chunk:true})` bzw.
`{share:<pU>}`. Kachelkugel und Rückfall-Kugel teilen sich **dasselbe pU**, sonst
setzt `setViewUniforms` nur einer von beiden Kamera und Dunst.
⚠️ `customProgramCacheKey` muss die chunk-Variante mit aufnehmen.

### 3. Der Physik-Vertrag (das eigentliche Kernstück)

Das Spiel kennt nur die Kugel (`alt = |pos| − R`). Der sichtbare Boden unter dem
Schiff muss also auf R liegen. Das leistet **nicht mehr die gebackene Geometrie**
(so machte es `shapeTerrain` mit `(h − h0)·w`), sondern der **Vertex-Shader**:

```glsl
cUp = normalize(aObj);
float cD  = distance(aObj, uAnchor);
float cW  = 1.0 - uFlatI*(1.0 - smoothstep(uFlat.x, uFlat.y, cD));
float cQ  = 1.0 - smoothstep(uFlat.z, uFlat.w, cD);
float cSf = uSeaI*(1.0 - smoothstep(uSeaF.x, uSeaF.y, cD));
cDsp = (aHB.x - uH0*uFlatI*cQ)*cW - aHB.x + aHB.y*(cSf - 1.0);
transformed += cUp*cDsp;
objectNormal = normalize(mix(cUp, objectNormal, cW));
```

⚠️⚠️ **Der Gewinn ist, dass eine Kachel damit ANKERUNABHÄNGIG ist.** Sie wird nie
neu gebacken, wenn der Anker umzieht – `reanchorGround` schreibt nur noch einen
Uniform (`Flight.setChunkAnchor`), wo vorher 4–71 ms Geometriearbeit standen. Und
weil Kacheln sich nie ändern, überleben sie im Cache über Flüge hinweg.

⚠️ Der Ankerpunkt liegt auf der OBERFLÄCHE (`R + h0`), nicht auf R: Der Shader
misst den räumlichen Abstand, auf einem 3 400-m-Gipfel wäre der Scheitel über dem
Anker sonst 3 400 m »weit weg« und bekäme gar keine ebene Zone.

⚠️ `uFlatI` bleibt **auf 1**. Der naheliegende Gedanke, die ebene Zone mit der
Höhe auszublenden, ist falsch: Der BOOSTER landet, während das Schiff im Orbit
steht, und sein Autopilot rechnet genauso mit |pos| = R.

**Verifiziert** (Abweichung des gezeichneten Bodens unter dem Schiff von der
Kugel): LMG **−0,003 m** · Äquator **+0,017 m** · Polar **−0,010 m**.
Im Abstieg 40 → 0,1 km: ab 14 km ≤ 0,13 m, ab 3 km ≤ 0,03 m.
Höhe auf der Rampe = halbe Raketenlänge (20 m bei H = 40) ✓.

`Flight.terrainMeshH(e,n)` fragt jetzt `makePlanetChunks.columnT` – Schnitt der
**Senkrechten** durch (e,n) mit dem echten Dreieck, inklusive Shader-Verschiebung
(zwei Iterationen). Ein Baum steht an festem Ost/Nord, nicht auf einem Strahl aus
dem Mittelpunkt. Bäume: 330 (LMG) / 420 (eq) / 0 (Polar), Abweichung 0,00 m.

### 4. Vier Fallen, alle erst durch Messen gefunden

1. **`prime` verfeinerte nur EINE Stufe je Durchlauf.** Die Kachel unter der
   Rampe blieb auf Tiefe 2 (4,9 km Scheitelabstand) stehen, der Boden lag
   **14,8 m** neben der Kugel, bis nach ~12 Bildern Tiefe 9 erreicht war.
   Fix: `forceUntil` (im erzwungenen Lauf sofort backen statt einreihen) **plus**
   `ensureUnder(p, ms)`, das die Kette unter dem Schiff IMMER fertig baut –
   inklusive der drei Geschwister je Stufe, denn fehlt eines, zeichnet `visit`
   wieder die Elternkachel.
2. **Kein Kimm-Culling ⇒ der halbe Planet wurde verfeinert.** Bei »Abstand <
   Kachelgröße·K« ist das für 235-km-Grundkacheln ein Radius von 755 km – mehr
   als der Planet groß ist. Gemessen an der Rampe: **672 gezeichnete Kacheln**
   (1,4 Mio. Dreiecke). Fix: `culled()` prüft *vor* dem Teilen gegen
   Kimm(Kamerahöhe) + Kimm(`hMax` DIESER Kachel) + 400 m Aufschlag; ein
   3 400-m-Gipfel steht noch 64 km hinter der Kimm im Bild, ein Ozean nicht.
3. **Der Ozean-Zweig des Kugel-Shaders färbte die Wiese türkis.** `pLand` kommt
   aus `uAux` mit 1,84 km je Texel; an den Rampen liegt das Land nur knapp über
   dem Meeresspiegel (lh ≈ 0,0013), und die grobe Karte macht daraus stellenweise
   Wasser. Aus dem Orbit richtig, im Nahfeld falsch. Fix: Die Kachel backt ihren
   **eigenen** Küstenabstand `sd = lh/|∇lh|` (Meter, + = Land) in `aHB.z`, und im
   Nahfeld entscheidet `smoothstep(-30, 30, vSd)`. Danach `pLand = max(pLand, cN)`,
   damit Rauheit und Bump nachziehen – sonst spiegelt die Wiese wie Wasser.
4. **Die Nahfeld-Blende war zu kurz.** Mit 2,6 → 17 km lag aus 9 km Höhe schon
   der halbe Vordergrund in der 1,84-km-Textur und das Bild wurde sichtbar fahler.
   Die alte Scheibe trug ihre Gras-Kachel bis 40 km. Jetzt `uNear = (18000, 45000)`.

### 5. Ozean, Seegrund, Booster

Der Ozean bleibt **unangetastet** (Gerstner-Wellen, Küstentabelle, Anti-Flimmer-
Regeln, Blick von unten). Die Kacheln liefern ihm nur den Seegrund:

- `CHUNK_SEA_D` = 120 m Absenkung unter Wasser, Rampe über `landH` (voll bei
  lh = −0,0075 ≈ 10 km vor der Küste).
- ⚠️ Mit dem Ankerabstand ausblenden (`uSeaF` 60 → 110 km): Weiter draußen bildet
  der Seegrund selbst den Horizont, und ein um 120 m zu tiefes Meer wäre genau
  der Fehler, den die Kachelkugel beheben soll.
- ⚠️⚠️ `uSeaI` schaltet die Absenkung ganz ab, sobald die Meeresscheibe **nicht**
  gezeichnet wird (über 16 km). Ihr einziger Zweck ist der Tiefenstreit mit deren
  5-km-Dreiecken; ohne Scheibe gibt es keinen, und ein Booster, der downrange
  wassert, versänke sonst sichtbar. Ein Sprung entsteht nicht: Genau wenn die
  Absenkung einsetzt, legt sich die opake Scheibe darüber.
- **Ankerversatz `uFlat.zw` von 25→60 km auf 8→30 km verkürzt.** Gemessen an der
  eq-Rampe (h0 = 48,7 m): Ein Booster, der 30 km östlich wassert, lag mit dem
  alten Wert 51 m unter der Kugel, jetzt 0,03 m.
- **Booster-Anker** (`Flight.frame`): Steht das Schiff über 22 km und landet ein
  Booster, wandert der Anker unter den BOOSTER – aber nur, wenn er über **Land**
  niedergeht UND **weiter als 6 km** vom bisherigen Anker. Sonst kippt die RAMPE
  aus der Ebene: gemessen bei 2 km Versatz Rampengelände R + 10,8 m, bei einem
  Droneship-Anflug 30 km östlich sogar R + 48,8 m.

**Booster-Regression (unverändert gut):** Superheavy ab eq, Trennung bei 30 %
(8,1 km / 1 298 m/s) → **gecatcht, 0 m vom Turm**. Klassische Rakete
(Tutorial-Stack »booster«): Droneship, Trennung bei 24 % (14,9 km / 930 m/s) →
**gelandet, 10 m**; RTLS bei 32 % (12,6 km / 793 m/s) → **gelandet, 5 m**.

### 6. Grafikstufen & Kosten

Neu in `GFX_PRESETS`: `chunkD` (Teilungstiefe), `chunkK` (Teilungsabstand – der
eigentliche Kostenregler), `chunkMs` (Backbudget je Bild).

| Stufe | chunkD | Scheitelabstand | chunkK | chunkMs |
|---|---|---|---|---|
| Niedrig | 7 | 153 m | 1,1 | 2,5 ms |
| Mittel | 8 | 77 m | 1,5 | 3,5 ms |
| Hoch | 9 | 38 m | 1,9 | 5 ms |

⚠️⚠️ **N und K gehören zusammen:** Der Bildfehler hängt am PRODUKT N·K. Große
Kacheln mit kleinem K zeichnen dasselbe Bild wie kleine mit großem – bei einem
Viertel der Draw-Calls. Gemessen an der Rampe: 32/2,4 → 253 Kacheln und +7,1 ms;
48/1,6 → 63 Kacheln und +1,6 ms bei gleicher Scheiteldichte.

Frametime (1280×820 CSS, interleaved A/B mit `gl.readPixels`-Sync, Median aus 30;
⚠️ `gl.finish()` taugt nicht, es misst nur die CPU-Abgabe):

| Stufe | Ansicht | Kacheln | gesamt | davon Kacheln |
|---|---|---|---|---|
| Niedrig | Rampe | 105 | 3,8 ms | **1,2 ms** |
| Niedrig | 9 km | 152 | 9,6 ms | 2,8 ms |
| Niedrig | Orbit | 60 | 2,0 ms | 0,1 ms |
| Mittel | Rampe | 81 | 10,8 ms | 2,3 ms |
| Mittel | 9 km | 113 | 11,4 ms | 3,0 ms |
| Mittel | Orbit | 84 | 4,2 ms | 0,1 ms |
| Hoch | Rampe | 78 | 20,0 ms | 4,5 ms |
| Hoch | 9 km | 140 | 20,1 ms | 5,0 ms |
| Hoch | Orbit | 90 | 16,7 ms | 0,3 ms |

Dafür entfallen die 11 000 Dreiecke der Geländescheibe samt ihrem eigenen
Material und der Neuformung bei jedem Umsetzen. Flugstart: **398 ms beim ersten
Flug einer Sitzung** (Kacheln kalt), danach 189–245 ms – Kacheln sind
ankerunabhängig und bleiben im Cache (Deckel 200 Stück ≈ 35 MB).

⚠️ Ein echter A/B gegen den alten Build war nicht möglich: `index.html` liegt in
diesem Repo **nicht unter Versionskontrolle**. Die ALT-Spalte der Horizonttabelle
ist deshalb analytisch rekonstruiert (Facetten-Ebene der
`SphereGeometry(R,128,64)` + `seaHeight`), die Frametime-Spalte »ohne Kacheln«
misst die Szene ohne die Kachelgruppe.

### 7. Entfallen

- `terrainGeometry()` und `Flight.shapeTerrain()` – ersatzlos.
- `Flight.groundPlane` (die Geländescheibe) – aus `groundGroup` entfernt; dort
  hängen jetzt nur noch Meer, Strand und Wald, also das wirklich Ankerfeste.
- `Flight.groundHaze` – die Luftperspektive steckt jetzt allein in
  `planetMaterial` (uGHaze/uGHazeK) und gilt damit für Nah- UND Fernbereich.
  Früher waren es zwei Formeln in zwei Materialien, und genau ihre Naht sah man
  am Scheibenrand.
- `GROUND_R` bleibt (Strand- und Meeresscheibe messen weiter in dieser Größe).

### 8. Was NICHT gemacht wurde

- Der Ozean ist **nicht** auf die Kugel gewandert (bewusst; s. oben).
- Die Rückfall-Kugel `Flight.leibnizMesh` bleibt bestehen, jetzt aber
  `TERRAIN_MAX_H + 600` = 4 000 m **unter** R. Sie füllt jedes Loch mit Planet
  statt Weltraum und trägt weiterhin Uniforms, Position und das Polarlicht.
  Sie kann nicht durchstoßen: Die ebene Zone zieht das Gelände höchstens um
  `TERRAIN_MAX_H` nach unten.
- Steht der Anker weit weg (Schiff 30 km entfernt gelandet, Booster-Notlandung
  downrange), liegt das Gelände an der Rampe um h0 daneben – die Plattform sitzt
  auf R. An den Rampen ist h0 = 5,8…48,7 m; sichtbar wäre das nur, wenn man aus
  dieser Entfernung genau dorthin schaut.

---

## 2026-08-10 (4) – Nachlese zur Kachelkugel: Rampendeck, Strand, Hangars

Vier Punkte aus einem Bug-Report von Simon. Die ersten beiden sind **Folgefehler
der Chunked-LOD-Kugel** (Eintrag (3) darüber) und in HSP damit ebenfalls
vorhanden, sobald die Kugel dort eingebaut ist – die beiden anderen sind reine
Bauwerks-Größen. Alles in `index.html`.

### 1. Z-Fighting auf dem Rampendeck (BUGFIX)

**Symptom:** »auf lmg rampe gibt es am startkreis einen grafik bug« – Gras und
Geländeschatten stachen fleckig durch den Beton, das Muster wanderte bei jeder
Kamerabewegung, und der gelb-schwarze Warnring war stellenweise unterbrochen.

**Ursache:** Die Oberkante der Betonplattform lag auf **exakt y = 0**, und die
Kachelkugel zeichnet den Boden unter dem Schiff ebenfalls exakt auf die Kugel
(gemessen R − 0,006 m). Zwei deckungsgleiche Flächen im selben Tiefenpuffer.
Vorher war das kein Problem, weil die alte Geländescheibe im Boden-Frame bei
y = 0 lag und der Boden-Anker selbst 3 m unter der Kugel sitzt (`groundLocal`
= `up · R·0,999995`) – die Scheibe lag also 3 m TIEFER als das Deck.

**Messung** (Deckfläche magenta eingefärbt, Kachelkugel an/aus, LMG-Rampe,
2560×1800): **27 973 Pixel = 4,4 % der Deckfläche** waren Gras statt Beton.

**Fix:** Neue Konstante neben `DIV_VENT_X`:

```js
const PAD_DECK_H = 0.35;
```

In `buildPad` mitheben: `plat.position.y = -1.5 + PAD_DECK_H`, der Warnring
(`hm.position.y = 0.05 + PAD_DECK_H`) und der Brandfleck
(`scorch.position.y = 0.09 + PAD_DECK_H`).

- ⚠️ `polygonOffset` hilft **nicht** – three schreibt bei Log-Z `gl_FragDepth`,
  dann ignoriert die GPU den Offset. Steht genauso beim Strand-Tiefenstreit.
- ⚠️ Die **Physik bleibt unangetastet**: Die Rakete setzt weiter bei |pos| = R
  auf und steckt damit 0,35 m im Beton – 0,7 % einer Starship-Länge, und dort
  ist ohnehin die Flammengrube. Nachgesehen aus 58 m Kameraabstand: nicht
  erkennbar.
- Gemessen genügen **0,02 m**, um den Streit zu beenden; 0,35 ist das 17-fache
  und gleichzeitig eine plausible Betonschürzenhöhe.
- Gilt für alle drei Rampen (eine Quelle in `buildPad`).

### 2. Der Strand verschwand im Nahbereich der Rampe (BUGFIX)

**Symptom:** »die küste verliert da auf einem stück den strand, von der rampe
nach osten direkt« – der Sandstreifen war über mehrere Kilometer weg bzw. in
ausgefranste Querstriche zerlegt, weiter draußen war er wieder vollständig.

**Ursache, zwei Anteile:**

1. **Höhe.** Der Boden-Anker sitzt bei R·0,999995, also **3 m unter der Kugel**;
   alles in `groundGroup` misst ab dort. Die alte Geländescheibe lag in diesem
   Rahmen bei y = 0, der Sand bei y = 2 – zwei Meter Luft. Die Kachelkugel
   zeichnet den Boden dagegen auf die Kugel, also auf **y = +3** (gemessen unter
   dem Schiff: 3,00). Damit lag der Sand 1 m UNTER dem Gras, und zwar überall
   dort, wo das Gelände flach ist: in der ebenen Zone um den Anker.
2. **Sehnendurchhang.** Sichtbar ist von der 40-km-Sandscheibe nur der äußerste
   Saum (Rand bis ~600 m einwärts; der Rest liegt unter dem Meer bzw. wird von
   `beachClipU` verworfen). Die nächste Stützstelle sitzt aber 5 km weiter innen,
   und dazwischen interpoliert das Mesh gerade, während die Kugel wegkrümmt:
   Die Sehne liegt `20,83·f(f−1)` Meter unter der Kugel, bei f = 0,12 sind das
   **2,2 m** – dieselbe Größenordnung wie der Abstand zum Gelände.

**Fix A – Randringe.** `ringDiscGeometry(R, rings, segs, edge)` bekommt einen
optionalen vierten Parameter: zusätzliche Ringe dicht am Rand (Anteile von R).

```js
const BEACH_EDGE_RINGS = [0.985, 0.995, 0.999];
```

Nur der **Strand** bekommt sie (vom Meer ist die ganze Scheibe sichtbar, vom
Sand allein der Saum) – beim Bau des Meshes und in `reanchorGround`s `swap()`.
Durchhang damit < 0,03 m.

**Fix B – Höhe.** `const BEACH_Y = 3.5;` statt der festen 2 in
`groundBeach.position.set(41000, …, 0)`. Nach oben ist der Platz eng: Das
Fern-Meer liegt bei y = 4. 3,5 lässt 0,5 m Luft nach unten UND nach oben.

**Messung** (sichtbare Sandpixel gegen das Maximum bei ausgeblendeter
Kachelkugel, Kamera 4,2 km über der Küste):

| Rampe | vorher | nachher |
|---|---|---|
| LMG-Startplatz | 30,3 % | **99,8 %** |
| Äquator »Schulhof Süd« | 96,3 % | **100 %** |
| Polarstation | 67,3 % | **99,9 %** |

Der Äquator-Hafen war schon vorher fast in Ordnung: Seine Uferlinie liegt 5,1 km
östlich, also außerhalb der ebenen Zone. Gegenprobe, dass kein Sand über dem
Wasser liegt: mit ausgeblendetem Meer werden **20 367 Sandpixel mehr** sichtbar,
der Saum bleibt also unter Wasser.

**Fix C – Kosten zurückholen (Optimierung).** Die drei Randringe sind
3 × 4 000 = 12 000 Scheitel extra, und `wobbleRim` bisektiert je Scheitel:
17,1 → 23,4 ms je Neuverankerung. `wobbleRim(geo, R, wob, extra, bend, off,
segs)` bekommt deshalb einen optionalen `segs`-Parameter (Scheitel pro Ring) und
löst die Bisektion nur noch **einmal je Himmelsrichtung**:

> ρ − R − wob(sin(a)·ρ) − extra = 0, und `sin(a) = y/r` ist für alle Ringe
> derselben Richtung gleich – der Radius kürzt sich heraus.

4 000 statt 44 000 Bisektionen. Gemessen **27 → 7,8 ms**, also schneller als
vorher ohne Randringe. Verifiziert gegen den ungecachten Weg: maximale
Abweichung **0,016 m** (Strand) / **0,023 m** (Meer) – das ist die
float32-Auflösung bei 40 km, nicht Verfahrensfehler.

### 3. + 4. Montagehallen: Maßstab (WUNSCH)

»bitte mach die Hangars an den Startplätzen etwas größer und vor allem etwas
höher, sonst sieht es etwas merkwürdig aus, wenn aus so einem kleinen hangar so
große Raketen kommen« – und an der **Polarstation fehlte die Halle komplett**,
obwohl von dort seit dem Mechazilla-Ausbau derselbe 120-m-Superheavy startet.

Gemessene Raketenhöhen (Einheiten = Meter): Starship allein **52**,
Superheavy-Stapel **120**, klassischer dreistufiger Träger **118–171**,
Extremfall 344. Vorbild fürs Verhältnis ist das echte VAB am Kennedy Space
Center: 218 × 158 × 160 m für eine 111-m-Saturn V, also gut 1,4× die
Raketenhöhe.

| Gebäude | vorher (B×H×T) | nachher |
|---|---|---|
| LMG-Startplatz, Montagehalle | 70 × **30** × 50 @ (−130, 60) | 104 × **72** × 76 @ (−176, 58) |
| Äquator, Integrationshalle | 110 × **58** × 80 @ (−320, 0) | 168 × **132** × 124 @ (−370, 0) |
| Äquator, Kontrollzentrum | 60 × 22 × 40 @ (−180, −120) | 66 × 24 × 44 @ (−180, −140) |
| Äquator, Hangar | 50 × 18 × 36 @ (−90, 150) | 86 × 54 × 64 @ (−110, 190) |
| Äquator, Werkstatt | 44 × 14 × 30 @ (−160, 150) | 66 × 36 × 48 @ (−235, 180) |
| **Polarstation, Montagehalle** | – (gab es nicht) | 112 × 88 × 84 @ (−186, 58) |

Mitgezogen: Crawlerway am Äquator 260 → 300 lang, Mittelpunkt (−170 → −190),
damit er weiterhin in der Halle endet; die Glaskanzel des Kontrollzentrums auf
y = 28 (sie steht auf der Wandkrone, also `ht + 4`).

**⚠️ Dazu gehört zwingend das TOR.** `hallAt` setzte an JEDE Halle dieselbe
6,4 m hohe Tür – ein Scheunentor an einer 60-m-Wand verrät den Maßstab sofort.
Neu in `hallAt` (Konstante `GATE_F = 0.78` = Toröffnung als Anteil der
Wandhöhe): Öffnung `min(w·0,46, 46)` breit, seitlicher Rahmen, Sturz, drei
waagerechte Torsegmente – und die alte Personentür bleibt **daneben** stehen,
als Größenvergleich. Genau daran liest das Auge die Gebäudehöhe ab.

Positionen sind so gewählt, dass die Hallen außerhalb des Sicherheitszauns
(r = 104) liegen und die Zufahrt bzw. der Crawlerway am Tor endet – die Rakete
rollt also sichtbar aus der Halle zur Rampe. An der Polarstation liegt die Halle
in der Flucht der Schneestangen.

---

## 2026-08-11 – Δv-Crewbonus · Warp-Bugfix nach Catch · Frachtraum-Bugfix · Starship-Licht · Weltraumtourismus

Alles in `index.html`. Drei Bug-Reports von Simon, zwei Wünsche.

### 1. Δv-Anzeige weist den Spritbonus der Ingenieur*innen aus (WUNSCH)

»Wenn ich einen Astronauten dabei hab, der dank seines Levels Fuel spart – kannst du
das in der Δv-Anzeige integrieren, sowas wie +X m/s dank Astronaut Y.«

**Warum das überhaupt geht:** Der Bonus regelt den VERBRAUCH
(`s.fuelLeft -= thrust·throttle/(isp·g₀·fuelEff)·dt`). Ein um `fuelEff` kleinerer
Massenstrom bei gleichem Schub IST ein um `fuelEff` größerer spezifischer Impuls –
Ziolkowski skaliert damit **exakt linear** mit, dasselbe Massenverhältnis mit
`isp·eff`. Deshalb lässt sich der Bonus überhaupt als »+X m/s« ausweisen.

**Neue Modulfunktionen** (bei `newRoster`):

```js
function pickCrewFor(stack){ … }          // EINE Quelle für die Crew-Auswahl
function crewRoleLvl(crew, role){ … }     // höchstes Level einer Rolle
function crewFuelEff(crew){ return 1 + 0.04*crewRoleLvl(crew, "ing"); }
function coreFuelEff(eff, liqFuel, liqIsp, srbFuel){ … }
```

- ⚠️⚠️ **`pickCrewFor` ist der eigentliche Kern.** Die Auswahl (VAB-Handverlesene
  zuerst, dann Rollen-Rotation nach wenigsten Flügen) stand vorher NUR in
  `Flight.start`. Die Halle braucht sie jetzt ebenfalls – eine nachgebaute zweite
  Auswahl wäre irgendwann von der echten abgewichen und hätte eine Zahl versprochen,
  die der Flug nicht hält. `Flight.start` ruft jetzt dieselbe Funktion.
- ⚠️⚠️ **`coreFuelEff` gewichtet nach dem IMPULS-Anteil (Treibstoffmasse × Isp),
  NICHT nach dem Schubanteil.** Der Bonus wirkt nur auf den Flüssigtank; Feststoff
  brennt mit fest verdrahteten 220 s ab. `stageDeltaV` fasst beides aber zu EINEM
  Kern mit gemitteltem Isp zusammen, der Faktor muss dort also verwässert werden.
  Der erste Wurf nahm den Schubanteil und lag grob daneben – gemessen an
  Kapsel + Tank M + »Böller« + Vakuumtriebwerk mit einer LEGENDE an Bord:
  echter Brand **+451,6 m/s**, Schubgewichtung **+127,7**, Impulsgewichtung
  **+445,0**. (Grund: Ein Feststoffbooster feuert seinen Schub in kurzer Zeit ab,
  während das Flüssigtriebwerk noch minutenlang weiterbrennt.)
- `VAB.segStats` liefert dafür neu `ispLiq` – den Isp NUR der Flüssigtriebwerke;
  `isp` mittelt seit jeher über Flüssig UND Feststoff.

**Gemessen gegen einen echten Brand** (Δv numerisch als ∫ Schub/m dt, schwerkraftfrei,
Kapsel + Tank M + Vakuumtriebwerk, Ingenieur auf LEGENDE = ×1,20):

| Fall | gemessen | angezeigt |
|---|---|---|
| rein flüssig, ohne Ingenieur | 3234,1 m/s | 3233,9 m/s |
| rein flüssig, mit LEGENDE | 3880,6 m/s | 3880,7 m/s |
| **Bonus** | **+646,5** | **+646,8** |
| flüssig + Feststoff, Bonus | +451,6 | +445,0 |
| reiner Feststoff, Bonus | 0 | 0 |

Brenndauer 158,0 → 189,5 s (+20 %), also genau die −4 %/Level × 5.

**Anzeige.** In der Halle unter dem Δv jeder Stufe:

```
Δv ≈ 1703 m/s · TWR 4.92
🔧 +341 m/s dank Fynn (LEGENDE · −17 % Verbrauch → Δv ≈ 2044 m/s)
```

- Genannt wird nur die BESTE Fachkraft – der Bonus ist das Maximum der Level, keine
  Summe. Beide Namen zu nennen würde behaupten, die zweite Person trage auch etwas bei.
- Die Sternenkette (`⭐⭐⭐⭐⭐`) im Fließtext bricht das 224 px schmale Info-Panel
  zweizeilig um – deshalb steht dort der Stufenname (`LEVEL_NAMES`).
- Die Prozentzahl ist der VERBRAUCH (`1 − 1/eff` = 17 %), nicht der Δv-Zuwachs (20 %).

**Und im HUD** (`Δv (Stufe)`): Die Zeile rechnete mit dem rohen Isp und meldete damit
systematisch ZU WENIG Δv, ausgerechnet für die Crew, die den Bonus mitbringt. Jetzt
enthält sie ihn, und darunter steht eine eigene Zeile `🔧 davon Crew-Bonus +341 m/s`
(gewichtet nach dem RESTvorrat, der Bonus schrumpft also mit dem Flüssigtank).
Verifiziert: Halle und HUD zeigen dieselben Zahlen (2044 / +341 bzw. 1703 ohne).

### 2. Zeitraffer bleibt nach einem geglückten Catch auf 50× (BUGFIX)

**Symptom:** »Hab eben die Mechazilla-Mission erfolgreich gemacht, Booster wurde
gecatcht, aber konnte im All danach nur 50× vorspulen, weil er denkt, der Booster
sei noch unterwegs.« Im Bild stand dauerhaft »⏩ Booster-Landung läuft«.

**Ursache:** In `Flight.step` stand

```js
if(this.booster && this.booster.state!=="landed" && this.booster.state!=="crashed" && …)
```

– eine Liste von Zuständen, und ausgerechnet **`caught`** fehlte darin. Der Deckel
blieb damit für den Rest des Fluges stehen.

**Fix:** `!b.doneT` als einzige Quelle für »noch unterwegs«. `doneT` setzen ALLE drei
Ausgänge (landed, caught, crashed) und sonst nichts – beim Erweitern kann es also
nicht wieder vergessen werden.

```js
if(this.booster && !this.booster.doneT && WARPS[this.warpI] > 50){ … }
```

Dieselbe Korrektur im Guard von `warpToEvent` (dort stand `state!=="landed"`, ein
gecatchter Superheavy sperrte also auch den Zeitsprung ⏭ für den Rest des Fluges).

Verifiziert (Warp auf 100 000 gesetzt, ein `step`): gecatcht **100 000** · gelandet
100 000 · gecrasht 100 000 · noch unterwegs **50** · kein Booster 100 000.
Ein Booster, der sein Ziel aufgegeben hat (`missed`), bremst weiterhin – er landet ja
noch irgendwo.

### 3. Nutzlast im Starship-Frachtraum flog mit dem Booster weg (BUGFIX)

**Symptom:** »Mission Stationsausbau Solarfarm: hatte 2 Solarpanele im Starship dabei,
aber [I] hat sie nicht genommen.«

**Ursache:** `cargoInStarship` prüfte nur, ob IRGENDWO im Stapel ein Starship mit
Frachtraum steckt – die Stapelposition war völlig egal:

```js
function cargoInStarship(stack, id){
  return (CARGO_TYPES.includes(PARTS[id].type) || BAY_FITS.has(PARTS[id].type)) &&
         stack.some(x=>PARTS[x].type==="starship" && PARTS[x].bay > 0);
}
```

Simons beide Panele standen am unteren Ende der Stückliste, also **unter dem
Superheavy und damit in Stufe 1**. Die Halle meldete trotzdem brav »📦 Im Rumpf:
Solarpanele, Solarpanele«, und bei der Stufentrennung flogen sie mit dem Booster
davon. Nachgerechnet an genau seiner Rakete (Screenshot): Gesamtmasse **44,57 t** und
Leergewicht **9,07 t** stimmen aufs Kilo, Stufe 1 wog **29,87 t** = Superheavy 29,60 +
Gitterflossen 0,15 + **2 × Solarpanel 0,06**, Stufe 2 exakt **14,70 t** = das Starship
allein. Der Stapel war `[starship, gridfin, superheavy, solar, solar]`.

**Fix:** `cargoInStarship` wird POSITIONSABHÄNGIG – ein Teil reist nur im Frachtraum,
wenn das Starship in DERSELBEN Stufe steht:

```js
function sameStage(stack, i, j, sep){
  const lo = Math.min(i,j), hi = Math.max(i,j);
  for(let k=lo; k<hi; k++) if(isStageBreak(stack, k, sep)) return false;
  return true;
}
function cargoInStarship(stack, id, idx){ … }   // idx = Stapel-Index
```

- ⚠️ Die Funktion braucht jetzt den **Index**: Bei zwei gleichen Teilen (»solar«,
  »solar«) kann eines im Rumpf reisen und das andere nicht. Alle ~10 Aufrufstellen
  geben ihn mit (`stackHeight`, `stackYBot`, `starshipNoseFree`, `buildRocketGroup`,
  `CFD.profile`, `VAB.bayError`, `VAB.renderInfo`, `dockPortTop`, `rcsPorts`).
- Kein Zyklus: `cargoInStarship` → `isStageBreak` → `autoSepIdx` → `isRadial`.
- Kosten gemessen: `stackHeight` **2,57 µs** auf einem 9-Teile-Stapel gegen **43 µs**
  für einen ganzen `Flight.step` – im Rauschen.

**Dazu ein Warnkasten in der Halle** (`VAB.renderInfo`, unter »Frachtraum«), sonst
sieht man nur, dass der Frachtraum leer ist, aber nicht warum:

> ⚠️ **Solarpanele, Solarpanele** reisen NICHT im Frachtraum! Diese Teile stehen in
> einer anderen Stufe als das Starship – bei der Stufentrennung fliegen sie mit dem
> Booster davon […] In der Stückliste unten direkt ÜBER das Starship ziehen.

**Und eine bessere Meldung von `[I]`.** Sie nannte stur `open[0]`, also das erste
noch offene Modul – wer zwei Solarpanele für die Solarfarm dabeihatte und nur eines
übrig hatte, las »Nächster Ausbau: Labormodul«. Jetzt wird das Modul gesucht, von dem
am MEISTEN schon an Bord ist (Sortierung nach `miss.length − needs.length`, nicht nach
`miss.length` – mit einem von zwei Panelen fehlt der Solarfarm genau ein Teil, dem
Labormodul aber auch), und gesagt, was genau fehlt:

> Fast! Für ☀️ Solarfarm »Sonnendeck« fehlt noch: Solarpanele (ausfahrbar) – hast du
> es vielleicht in einer abgeworfenen Stufe gelassen? […]

Verifiziert: richtig gebaut → Panele überleben die Trennung, `[I]` baut die Solarfarm
ein · falsch gebaut → Warnkasten in der Halle, Panele fliegen ehrlich mit dem Booster
weg · Regression: alle 15 Tutorial-Stacks unverändert, alle 63 Teile ohne `capError`.

### 4. Bordscheinwerfer im Starship, schaltbar mit [⇧L] (WUNSCH)

»Dezentes aber stylisches Detail: aerodynamisch passende, unauffällige Lichter, die
auch per ⇧L angeschaltet werden können und das Schiff im Dunkeln beleuchten.«

Neues Teile-Flag **`lamps:true`** an `starship` und `starshipTank` (wie `solar:<n>`,
`navcomp`, `raptor` auch). Neue Konstante als EINE Quelle für Mesh und Licht:

```js
const SHIP_LAMPS = [
  {u:0.70, a:4.712-0.62, dir:-1},   // oben, leuchtet abwärts
  {u:0.70, a:4.712+0.62, dir:-1},
  {u:0.30, a:4.712-0.62, dir:+1},   // unten, leuchtet aufwärts
  {u:0.30, a:4.712+0.62, dir:+1}
];
```

- ⚠️⚠️ **Alle Leuchten sitzen auf der LEE-Seite (−Z), niemals auf dem gekachelten
  Bauch.** Das ist kein Geschmack: Dort steht beim Wiedereintritt das Plasma an, eine
  Lampe wäre nach dem ersten Mal weg – beim echten Starship wird auf der
  Hitzeschildseite deshalb nichts montiert. Die Kacheln decken +Z ± 0,42π ab, in der
  Azimut-Zählung des Meshes (x = cos a, z = sin a) also a ∈ [−0,79 … 2,89]; die Werte
  oben liegen um 3π/2 und damit sicher außerhalb.
- `u` = Höhe als Anteil der Bauteilhöhe. Gemieden werden die Flaps (Heck 0,01–0,21 ·
  Bug 0,715–0,845) und die Bullaugen (0,52–0,66).
- **Mesh** (`buildPartMesh`, `case "starship"`, nur bei `p.lamps`): flache dunkle
  Blende in der Hülle bei r·0,99, darin die Linse (`name:"lampLens"`, damit
  `setLamps` sie umfärbt). Sie ragt 0,12 Einheiten heraus – rund 4 cm im Maßstab,
  stört also weder Anströmung noch Umriss.
  ⚠️ Das Linsen-Material wird PRO SCHIFF erzeugt, kein Singleton – sonst leuchten
  alle Starships in der Szene mit (dieselbe Falle wie bei der EVA-Stirnlampe).
- **Licht:** `Flight.setLamps` bekam eine Fabrik `spot(rad, y, a, dir, intens)`; der
  Ring »Nachtschicht« und die Bordleuchten laufen jetzt beide durch sie. `hasLamps()`
  prüft zusätzlich `PARTS[id].lamps`. Strom: derselbe Posten (0,4 ⚡/s).

**⚠️⚠️ Intensität 3,5 statt der 4,5 des Rings – gemessen.** Der Ring sitzt an
dunklen Bauteilen, der Starship-Rumpf ist poliertes Blech und steht draußen oft schon
im Sonnenlicht. Gemessen an der gerenderten Silhouette (Magenta-Maske über
`rocketGroup`, Mittelwert der Rumpfpixel / Anteil reinweißer Pixel):

| Intensität | Rampe Mitternacht (Faktor) | Rampe ausgebrannt | Orbit ausgebrannt |
|---|---|---|---|
| 4,5 | 2,91 | 0,002 % | **2,29 %** |
| **3,5** | **2,47** | 0 % | **1,62 %** |
| 2,8 | 2,19 | 0 % | 1,46 % |
| 2,2 | 1,94 | 0 % | 1,27 % |

(Rumpf ohne Licht: Rampe Mittelwert 3,2 · Orbit 55,9 bei 0,13 % weiß.) Die Stufe von
3,5 auf 4,5 kauft 0,44 Punkte Nachtwirkung für 0,67 Prozentpunkte weiße Pixel – ein
schlechtes Geschäft; ohne Tonemapping ist bei 255 Schluss.

**Kosten:** 4 SpotLights, gemessen **−0,14 ms** gegen ohne, also im Rauschen (deckt
sich mit »8 Strahler +0,03 ms« vom Ring). Die ZAHL der Lichter bleibt der einzige
echte Kostenfaktor (`NUM_SPOT_LIGHTS` im Shader-Schlüssel) – deshalb vier statt acht.

⚠️ Die Fehlermeldung von `[⇧L]` heißt jetzt »Kein Licht an Bord!« statt »Kein
Scheinwerferring an Bord!« und nennt das Starship.

### 5. Weltraumtourismus: vierte Rolle im Kader + zwei Missionen (WUNSCH)

»Füge noch 2 Astronauten hinzu: Touristen, geben mehr Geld pro geflogener Mission,
gleiche Logik wie die anderen, mehr XP mehr Geld […] geben keine Wissenschaft, nur
Geld. Crew-Kapazität der Vehikel nicht ändern.«

**Neue Rolle** in `ROLES`:

```js
tourist:{icon:"🧳", name:"Weltraumtourist*in",
         bonus:"+15 % Missionsprämie je Level (zahlender Gast)"}
```

Zwei neue Einträge in `newRoster()`: **Dennis** und **Anousheh** – benannt nach den
echten ersten Weltraumtouristen (Dennis Tito 2001, Anousheh Ansari 2006; beide haben
dafür monatelang im Sternenstädtchen trainiert, deshalb dürfen auch hier Gäste in die
🎓 Ausbildung).

Eigene Stufennamen (`TOURIST_LEVELS`, benutzt über `levelName(a)`): Neukund*in →
Wiederholungsgast → Stammgast → Vielflieger*in → Prominenz → **IKONE**. »Rekrutin«
passt nicht zu jemandem, der für den Flug bezahlt – und die Staffel erzählt zugleich,
warum ein erfahrener Gast mehr einbringt (bekannt, bringt Sponsoren und Publikum mit).

**Die Prämie** (`TOURIST_FEE = 0.15`):

```js
function touristBonus(crew){
  let f = 0;
  for(const a of (crew||[])) if(a.role==="tourist") f += TOURIST_FEE*(1 + crewLevel(a));
  return f;
}
```

- ⚠️ **ADDITIV je Gast**, anders als bei pilot/ing/sci (dort zählt nur das beste
  Level – dort arbeitet ja auch nur eine Person an derselben Aufgabe). Zwei
  Passagiere zahlen zwei Fahrpreise.
- Der Sockel `1+lvl` sorgt dafür, dass sich auch ein brandneuer Gast lohnt – sonst
  wäre der erste Tourismusflug ein reines Verlustgeschäft.
- `missionCash(m, crew)` nimmt die Crew jetzt optional entgegen und kennt zusätzlich
  ein Feld **`m.cash`**, das die Formel `300 + sci·20` überschreibt: Die
  Tourismus-Missionen bringen keine Wissenschaft und wären sonst mit 300 🪙 bezahlt.
- ⚠️ Die Missionskarte in der Zentrale kennt die Mannschaft noch nicht und zeigt den
  Grundpreis; die Auszahlung im Flug rechnet mit den Gästen und weist den Aufschlag
  **getrennt** aus (Toast »davon 🧳 +135 Gastprämie«, eigene Zeile im Flugbericht).

**⚠️⚠️ Ein Gast wird NIE automatisch mitgeschickt.** `pickCrewFor` füllt freie Plätze
weiterhin nur mit pilot/sci/ing auf – wer einen Gast mitnimmt, klickt ihn in der Halle
bewusst an und gibt dafür einen Arbeitsplatz her. Automatisch mitgeschickt würde er
jeden Flug verteuern und der Crew die Plätze wegnehmen. **`crewCapacity` bleibt
unangetastet** (verifiziert: Leibniz I = 1, +Labor 2, Leibniz II = 3, +Labor 4,
Starship = 6, Tanker/Sonde = 0).

**Zwei neue Missionen** (`MISSIONS`, beide `sci:0`):

| id | Name | cash | req | check |
|---|---|---|---|---|
| `tourist1` | Weltraumtourismus: der erste Gast | 900 | `land` | Gast an Bord + stabiler Leibniz-Orbit |
| `tourist2` | Mondreise für Zahlende | 2600 | `tourist1`, `montiOrb` | Gast an Bord + Monti-Orbit |

- ⚠️ Freigeschaltet erst nach »Sichere Rückkehr«: Wer Gäste mitnimmt, muss vorher
  bewiesen haben, dass er Menschen auch wieder herunterbringt. Das verhindert, dass
  die AG ihren ersten bemannten Flug ausgerechnet mit einem zahlenden Gast macht.
- Neues Feld im Zustandsobjekt von `checkMissions`: `tourists: touristsAboard(this.crewObjs)`.
- `tourist1` trägt einen `orbitGoal`-Ring (blau → grün wie überall).

**`migrateGame`** reicht Bestands-Saves die beiden Gäste nach – über den NAMEN, nicht
über die Kaderlänge (die wächst auch durch gerettete Verschollene). Ohne das ließen
sich die Missionen in einer laufenden Karriere gar nicht erfüllen.

**Gemessen** (Grundpreis 900 🪙):

| Besetzung | Prämie |
|---|---|
| ohne Gast (auch mit LEGENDE-Pilot) | 900 |
| 1 Neukund*in | 1 035 |
| 1 IKONE | 1 710 |
| 2 Neukund*innen | 1 170 |
| 2 IKONEN | 2 520 |

Verifiziert: ohne Gast löst `tourist1` **nicht** aus (0 🪙) · mit Gast im
Leibniz-Orbit ja · `tourist2` nur im MONTI-Orbit und nur mit Gast (2 990 🪙 = 2600 ×
1,15) · Gäste sammeln XP wie alle anderen (nach einem Orbitflug 0 → 3 XP,
»Wiederholungsgast«) und lassen sich für dieselben 310 🧪 bis zur IKONE ausbilden ·
die Rollen-Rotation füllt ein Starship (6 Plätze) weiterhin mit pilot/sci/ing.

**Kleinkram mitgezogen:** Die Missionskarte blendet die Wissenschaftszeile bei
`sci:0` aus und zeigt stattdessen »+ 🧳 Gast«; der Toast nennt 🧪 nur, wenn es welche
gibt; die Erklärzeile unter der Crew-Auswahl beschreibt die neue Rolle.

---

## 2026-08-11 (2) – Angedockte Schiffe bleiben im All (BUGFIX, Datenverlust)

Alles in `index.html`. Bug-Report Simon.

**Symptom:** »Hab gerade mit Starship an Große Pause angedockt, aber hatte im Starship
kein Sprit mehr übrig. Jetzt wollte ich mit Tanker hinfliegen, aber das Schiff ist laut
Objekte im All nicht oben. Es saßen 6 Astronauten drin, die sind auf einmal alle wieder
unten da.«

**Ursache:** In `settleCrewAndAssets` hingen BEIDE Blöcke – Crew-Status und
Orbit-Inventar – an `!this.docked`:

```js
if(inSpace && !this.docked) a.status = "gestrandet";
else a.status = "bereit";
…
if(inSpace && !this.docked){ …Game.assets.push(…)… }
```

Ein an der Station angedocktes Schiff wurde also **weder gespeichert noch seine Crew
oben gelassen**: Das Fahrzeug verschwand spurlos, die sechs Leute standen im nächsten
Moment wieder im Kader. Ausgerechnet der Fall, für den das Orbit-Inventar da ist – leer
angekommen, Tanker holen, weiterfliegen – war der einzige, den es nicht abdeckte. Es
ist außerdem der einzige Fall, in dem ein Schiff ohne einen Tropfen Sprit sicher stehen
bleibt: Es hängt ja am Port.

### Fix 1 – Angedockt ist ein eigener Ausgang (nicht »zu Hause«)

`inSpace` bleibt `!landed && !crashed`; der Block läuft jetzt für ALLES im All und
verzweigt intern:

```js
if(inSpace){
  …
  if(this.docked){                      // NEU
    const isTank = this.v.stack.includes("starshipTank");
    Game.assets.push(Object.assign({
      kind: isTank ? "tanker" : "ship", docked: true,
      body:"LEIBNIZ", alt:STATION.alt, phase:STATION.phase,
      dockOff:this.dockOffset.x, dockZ:this.dockOffset.z,
      name:(isTank ? nextTankerName() : assetShipName(this.v.stack)) + " 🔗 " + STATION.name,
      crew: crewNames.length ? crewNames : undefined}, snap));
  }
  else if(crew…) …wreck…  else if(tanker) …  else if(stable) …ship…
}
```

- ⚠️ **Ein Tanker bleibt ein TANKER** (`kind`), auch angedockt: Nur an dieser Sorte
  dürfen sich andere bedienen (s. `checkTanker`). Ein Tanker am Stationsport ist damit
  ein echtes Treibstoffdepot – eine hübsche neue Möglichkeit, die vorher gar nicht
  existierte.
- Der 8er-Deckel für `kind:"ship"` gilt weiter.

### Fix 2 – Crew-Status: DREI Ausgänge statt zwei

```js
if(inSpace && this.docked) a.status = "an Bord";
else if(inSpace)           a.status = "gestrandet";
else                       a.status = "bereit";
```

- ⚠️⚠️ **»an Bord« ist bewusst NICHT »gestrandet«.** Wer an einer Station parkt, hat
  Luft, Strom und Vorräte – er ist kein Rettungsfall. »gestrandet« hieße 🆘 in der
  Missionszentrale und würde die Rettungsmission `rescue1` auslösen.
- Der Status ist nicht `"bereit"` und fällt damit **von selbst** aus Crew-Auswahl
  (`pickCrewFor`), VAB-Picker und Ausbildung (`trainCrew`) heraus – alle drei prüfen
  ohnehin auf `"bereit"`. Ergänzt wurde nur die ANZEIGE (s. unten).

### Fix 3 – Position: das Schiff hängt an der Station, nicht auf einer eigenen Bahn

`assetPos`/`assetVel` bekommen einen Zweig ganz oben:

```js
if(d.docked) return stationPos(t).add(V3(d.dockOff||0, 0, d.dockZ||0));
if(d.docked) return stationVel(t);
```

Rechnerisch wäre die normale Kreisbahn-Formel identisch (gleiche Höhe, gleiche Phase) –
so folgt das Schiff der Station aber auch dann noch, wenn jemand an `STATION.alt` oder
`.phase` dreht. In `frame()` wird das Mesh zusätzlich ausgerichtet (Nase zur Station,
`+Y → −X`, genau wie `dockNow`), sonst schwebt es senkrecht daneben.

### Fix 4 – Liegeplätze: zwei Schiffe stecken nicht mehr ineinander

Die Station hat EINEN Port, und `dockOff` hängt nur an der Bauform – zwei Starships
bekämen denselben Versatz. Neu:

```js
const DOCK_BERTH = 34;                                  // ~2 Rumpfdurchmesser
dockBerthZ(){ return (Game.assets||[]).filter(a=>a.docked).length * DOCK_BERTH; }
```

benutzt von `dockNow` (`this.dockOffset.z = this.dockBerthZ()`) **und** vom
Anflugpunkt des Docking-Autopiloten (`updateAutoDock`: `aim`/`toPort` bekommen dasselbe
`bz`). ⚠️ Beides aus EINER Quelle, sonst zielt der Autopilot auf den Port und das
Schiff schnappt beim Andocken sichtbar zur Seite.

Gemessen: Autopilot dockt am freien Port bei z = 0 (67 s), neben einem geparkten Schiff
bei z = 34 (52 s) und hält dabei **34 Einheiten Abstand** zum Nachbarn.

### Fix 5 – Tanken am Stationsport war eine Sackgasse

`checkTanker` stieg bei `this.docked` sofort aus. Seit ein Schiff dort parken kann, ist
der Port aber genau der Ort, an dem man tanken will: Man fliegt mit dem Tanker hin,
dockt an – und steht 34 m neben dem leeren Schiff. Der Guard ist raus:

```js
if(!this.v || this.landed || this.crashed || this.ended) return;   // ohne || this.docked
```

### Fix 6 – Übernehmen: angedockt bleibt angedockt, und es ist keine Rettung

In `startFromAsset`:

```js
this.rescued = this.crewObjs.filter(x=>x.status==="gestrandet").map(x=>x.name);
if(a.docked){ this.docked = true; this.dockOffset = V3(a.dockOff||0,0,a.dockZ||0); … }
```

- ⚠️⚠️ Vorher stand dort `this.rescued = [...a.crew]`. Für ein geparktes Schiff wäre das
  ein geschenktes `rescueLanded` samt Mission `rescue1` und **+25 🧪 je Kopf**, nur weil
  man sein eigenes Schiff wieder besteigt. Verifiziert: echt gestrandet → 6 markiert,
  **+150 🧪**; an der Station geparkt → 0 markiert, **0 🧪**, `rescue1` bleibt offen.
- Angedockt übernommen bleibt das Schiff am Port – sonst stünde es plötzlich frei
  daneben und `[I]` (Modul einbauen) ginge nicht mehr. `[L]` dockt wie gewohnt ab.

### Anzeige

- **Missionszentrale, Kader:** `an Bord: Starship 🔗 Große Pause` in Blau, dazu der
  Hinweis, im 📂 Hangar weiterzufliegen (und bei leerem Tank erst einen Tanker zu
  schicken). Der 🎓-Ausbildungsknopf ist für sie aus.
- **VAB-Crew-Auswahl:** `🚫 an Bord` (fällt über `status!=="bereit"` von selbst raus).
- **Hangar → 🛰️ Objekte im All:** `🔗 angedockt an der »Große Pause« (100 km)` statt
  »100-km-Bahn um Leibniz«.

### Verifiziert

Kompletter Kreislauf, genau Simons Fall: Starship mit 6 Leuten und **0 kg** Sprit
andocken → Flug beenden → Objekt bleibt (`ship/angedockt +6 Crew`, Kader »an Bord«) →
Tanker hoch, andocken, `checkTanker` pumpt **0 → 9 500 kg** (Tanker behält 6 500) →
Tanker landet, ist wieder verfügbar → geparktes Schiff übernehmen (Crew wieder an Bord,
angedockt, 9 500 kg) → landen → **alle 6 wieder »bereit«, kein Objekt mehr im All,
0 🧪 und 0 Missionen geschenkt**.

Regression über sieben Flugenden (nur der `docked`-Fall ändert sich):

| Fall | Objekt | Kader |
|---|---|---|
| bemannt frei im Orbit | `wreck` +6 Crew | gestrandet |
| **bemannt ANGEDOCKT** | **`ship/angedockt` +6 Crew** | **an Bord** |
| bemannt gelandet | – | bereit |
| Tanker frei | `tanker` | bereit |
| **Tanker ANGEDOCKT** | **`tanker/angedockt`** | bereit |
| unbemannt frei | `ship` | bereit |
| **unbemannt ANGEDOCKT** | **`ship/angedockt`** | bereit |

---

## 2026-08-11 (3) – Crew im All: »heimflugfähig« statt pauschal »gestrandet«

Alles in `index.html`. Rückfrage Simon zum vorigen Eintrag: »Wenn die Crew auf einem
Starship oder einer Leibniz-Kapsel im Orbit ist, aber nicht angedockt – hat sie dann
auch den Status ›an Bord von X‹?«

**Nein, hatte sie nicht** – und das war die eigentliche Ungereimtheit. Nachgemessen vor
der Änderung: Ein Starship mit **9 500 kg Sprit** in einer 300-km-Parkbahn hieß »Wrack
(Alex, Gül, …)«, trug 🆘 und seine sechs Leute galten als »gestrandet«. Dasselbe für
eine Leibniz-Kapsel mit vollem Tank. Nur der Andock-Fall bekam den freundlichen Status.

**Der Maßstab ist weder ›gelandet‹ noch ›angedockt‹, sondern: Kommt die Crew allein
wieder runter?** Genau das ist jetzt die einzige Frage.

### Neue Modulfunktionen (bei `assetFuel`)

```js
function deorbitDv(b, alt){            // Δv, um die Periapsis auf atmoH zu ziehen
  const r = b.R + alt, rp = b.R + (b.atmoH || 0);
  if(!(r > rp)) return 0;
  const a = (r + rp)/2;
  return Math.sqrt(b.mu/r) - Math.sqrt(b.mu*(2/r - 1/a));   // Vis-Viva
}
function assetDeltaV(a){ … }           // Rest-Δv aus dem Schnappschuss, Stufe für Stufe
function assetCanGetHome(a){           // Kommandoeinheit + Triebwerk + genug Δv
  if(!a || a.kind==="rover" || a.kind==="sat") return false;
  if(assetFlyReason(a)) return false;
  const b = BODY_BY_NAME()[a.body] || LEIBNIZ;
  return assetDeltaV(a) >= deorbitDv(b, a.alt||0) * 1.05;
}
function refreshAssetCrew(a){ … }      // setzt "heimflugfähig" | "gestrandet"
```

- **Deorbit statt Rückkehr-Δv:** Es reicht, die Periapsis unter die Atmosphärengrenze
  zu ziehen – danach bremst die Luft, den Rest macht der Hitzeschild. Gemessener Bedarf:
  aus 300 km **151 m/s**, aus dem 100-km-Stationsorbit **25 m/s**.
- ⚠️ `assetDeltaV` rechnet mit **derselben `VAB.stageDeltaV`** wie die Halle – sonst
  nennt das Inventar eine andere Zahl als der Bauplan.
- ⚠️ **5 % Aufschlag** auf den Bedarf: Ein Deorbit-Burn wird nie perfekt retrograd
  geflogen, und ohne Reserve stünde »heimflugfähig« bei einem Schiff, das es
  rechnerisch auf den Meter schafft.
- ⚠️⚠️ **NUR für bemannte Fahrzeuge.** Ein unbemanntes Objekt im All rührt keinen
  Crew-Status an – es steht schlicht als »300-km-Bahn um Leibniz« im Inventar.
  `refreshAssetCrew` greift nur bei gefülltem `a.crew`.

### Was sich in `settleCrewAndAssets` ändert

Der Status wird **nicht mehr in der Crew-Schleife** gesetzt (dort steht nur noch
`if(!inSpace) a.status = "bereit"`), sondern **nach** dem Anlegen des Objekts aus dem
fertigen Objekt heraus – vorher kennt man den Tankinhalt ja gar nicht:

```js
if(created){ Game.assets.push(created); refreshAssetCrew(created); }
```

Dazu entscheidet `assetCanGetHome` beim nicht angedockten bemannten Schiff über **Art
und Namen**: heimflugfähig → `kind:"ship"` mit dem echten Schiffsnamen (🚀), sonst
`kind:"wreck"` mit »Wrack (…)« (🆘). Damit bleiben `checkRescue` und der [Z]-Wähler
unverändert – sie zielen weiter auf `wreck`, und das sind jetzt genau die, die wirklich
Hilfe brauchen. Der Status »an Bord« aus dem vorigen Eintrag entfällt ersatzlos.

⚠️⚠️ **`capShips()`: Der 8er-Deckel löscht NIE ein Schiff mit Crew.** Bisher flog
stumpf `ships[0]` raus – mit der neuen Regel können dort jetzt Schiffe MIT Menschen
stehen, und ein überlaufender Zähler hätte sechs Astronaut*innen still getötet.

### Status wird nach dem Tanken neu bestimmt

`pumpToAsset` ruft am Ende `refreshAssetCrew(a)`. Wer eben noch gestrandet war, ist nach
der Tanker-Lieferung heimflugfähig – genau dafür fliegt man ja hin. ⚠️ Nebeneffekt: Das
schließt die Wissenschafts-Farm (stranden → betanken → »retten«), denn `startFromAsset`
zählt nur `status==="gestrandet"` als Rettung. Verifiziert: gestrandet übernehmen und
landen → **+25 🧪**, heimflugfähig übernehmen und landen → **0 🧪**.

### `migrateGame`

```js
for(const a of (Game.assets||[])) refreshAssetCrew(a);
const imAll = new Set((Game.assets||[]).flatMap(a=>a.crew||[]));
for(const p of Game.roster)
  if(p.status!=="bereit" && p.status!=="verschollen" && !imAll.has(p.name)) p.status = "bereit";
```

Heilt Alt-Saves, in denen eine Crew mit vollen Tanks als »gestrandet« geführt wurde
(früher war das JEDE im Orbit zurückgelassene Mannschaft), und befreit verwaiste Status
– wer in keinem Objekt sitzt und trotzdem nicht »bereit« ist, wäre sonst für immer
gesperrt. Verifiziert: Alt-Save mit 8× »gestrandet« und einem betankten Wrack für zwei
Personen → die zwei »heimflugfähig«, die übrigen sechs »bereit«.

### Anzeige

- **Kader:** `🏠 heimflugfähig – ⟨Schiffsname⟩` (blau) bzw. `🆘 GESTRANDET – ⟨Name⟩`
  (rot), beide mit dem nächsten Schritt im Kleingedruckten (übernehmen bzw. Tanker
  schicken / abholen). Der 🎓-Knopf ist in beiden Fällen aus.
- **VAB-Crew-Auswahl:** `🛰️ im All` bzw. `🚫 gestrandet` – »🚫 heimflugfähig« läse sich
  widersprüchlich.
- **Hangar:** unverändert; ein heimflugfähiges Schiff heißt jetzt eben nach seinem
  Bauteil (»🚀 Starship«) statt »🆘 Wrack (…)«.

### Verifiziert (Δv vorhanden / nötig)

| Fall | Objekt | Status |
|---|---|---|
| Starship voll, 300 km | `ship` »Starship« | **heimflugfähig** (3721/151) |
| Starship leer, 300 km | `wreck` | gestrandet (0/151) |
| Starship voll, angedockt | `ship`/angedockt | **heimflugfähig** (3721/25) |
| Starship leer, angedockt | `ship`/angedockt | gestrandet (0/25) ← Simons Fall |
| Leibniz-Kapsel + Tank voll | `ship` »Leibniz I« | **heimflugfähig** (2914/151) |
| Kapsel, nur 20 kg Sprit | `wreck` | gestrandet (33/151) |
| Kapsel ohne Triebwerk | `wreck` | gestrandet |
| unbemannte Sonde (voll ODER leer) | `ship` | **Crew-Status unberührt** |

Dazu: Tanken flippt gestrandet → heimflugfähig (0 → 9 500 kg) · 8er-Deckel löscht das
crewlose »Alt 0« und lässt das bemannte Schiff stehen · Kader-Auswahl bietet nur die
drei übrigen an.

---

## 2026-08-11 (4) – Obergrenzen für Objekte im All ersatzlos gestrichen

Alles in `index.html`. Rückfrage Simon: »Äh warum haben wir nen 8er Deckel für Schiffe
im Orbit?« – Entscheidung nach der Messung: »Weg mit dem Deckel, auch z. B. wegen der
Kommerz-Sats! Wenn es später zu Performance-Problemen kommt, bessere ich das nach.«

### Was da war

Drei Grenzen, alle nach demselben Muster (ältestes Objekt beim Überlaufen aus
`Game.assets` splicen):

| Sorte | Deckel | Stelle |
|---|---|---|
| Satelliten | 12 | `deploySat` **und** `deploySpecialSat` |
| Schiffe | 8 | `settleCrewAndAssets` |
| Rover | 6 | `settleCrewAndAssets` |

Das Löschen passierte **kommentarlos** – samt Bauteilen, Tankfüllung und, seit Crew im
All bleiben kann, samt Menschen. Bei den **Kommerz-Satelliten** war es am schlimmsten:
Sie zahlen dauerhaft (`COM_INCOME`, 200 🪙 je Sat nach jedem Flug über 70 km). Der 13.
Start hat also eine EINNAHMEQUELLE vernichtet, und niemand konnte sich erklären, warum
die Werbeeinnahmen nicht mehr steigen.

### Die Begründung war Rechenleistung – sie trägt nicht

Gemessen mit dicken Schiffen (Starship + Superheavy + Fracht = 47 Meshes je Stück),
`frame()` im 200-km-Orbit über 60 Bilder, `renderer.info` mit `autoReset=false`:

| Objekte | frame | Flugstart (`spawnAssets`) | Meshes | Dreiecke | ~VRAM |
|---|---|---|---|---|---|
| 0 | – | – | 0 | 0 | – |
| **8 Schiffe + 12 Sats** (alte Deckel) | **0,68 ms** | +8 ms | 424 | 62 320 | ~6 MB |
| 20 + 30 | 0,89 ms | +23 ms | 1 060 | 155 800 | ~15 MB |
| 40 + 60 | 1,06 ms | +35 ms | 2 120 | 311 600 | ~30 MB |
| **80 + 120** | **1,65 ms** | +74 ms | 4 240 | 623 200 | ~60 MB |

Selbst der letzte Fall liegt bei 1,65 von 16 ms Bildbudget. Die Draw-Calls laufen dank
Frustum-Culling ins Plateau (246 mit allem im Bild, 72 über den Orbit verteilt) – die
Objekte sind ja über die Bahn gestreut. **Die echte Grenze ist VRAM und Flugstartzeit,
nicht die Bildrate**, und sie liegt jenseits von allem, was eine AG-Karriere erreicht.

### Änderung

Alle drei Deckel und die zugehörigen `splice`-Aufrufe sind raus (inklusive der
`capShips()`-Hilfsfunktion aus dem vorigen Eintrag – sie hatte nur noch die Aufgabe,
bemannte Schiffe vom Löschen auszunehmen, und ohne Löschen braucht es sie nicht).
Die Messwerte stehen als Kommentar an `settleCrewAndAssets` bzw. `deploySat`, damit
ein späteres Nachbessern nicht wieder bei null anfängt.

⚠️ Gegen **Karten-Unordnung** ist ohnehin schon vorgesorgt: **[⇧O]** blendet die
Objektnamen aus (der farbige Punkt bleibt), **[⇧M]** zeigt nur noch das Ziel. Das ist
der richtige Hebel – nicht das Löschen von Spielerbesitz.

### Verifiziert

15 Schiffe hintereinander im Orbit geparkt → **alle 15 bleiben** (vorher 8) · 20
Kommerz-Satelliten → **alle 20**, macht 4 000 🪙 Werbeeinnahmen je Flug (vorher bei 12
gedeckelt = 2 400) · 10 Rover abgestellt → alle 10 (vorher 6) · **20 bemannte Schiffe
geparkt → 20 Objekte, alle 20 mit Crew** · Statusmatrix aus Eintrag (3) unverändert
(heimflugfähig / gestrandet / unbemannt) · 63 Teile, 62 Missionen, alle Tutorials,
keine Konsolenfehler.

---

## 2026-08-12 – Wiedereintrittshitze komplett neu: Hauttemperatur statt Blackbox, Zerfall statt Verpuffen

Alles in `index.html`. Zwei Bug-Reports von Simon in einem:

> »starship verglüht bei wiedereintritt trotz richtiger orientierung wenn man nicht C vor
> eintritt drückt, das sollte so nicht sein. wenn das schiff richtig orientiert ist sollte
> es reichen wenn man später C drückt. generell »verpuffen« gerade einfach die vehikel bei
> wiedereintritt instant wenn sie kein hitzeschild haben. bekommst du das hin das die
> richtig in der atmosphäre verglühen, das gibt dem ganzen etwas mehr realismus?«

### Die Ursache: zwei Rechnungen, die nichts voneinander wussten

`updateTemps` zeigte im HUD eine mit der Luftdichte gedämpfte **Staupunkt-Temperatur**,
und `step()` sammelte parallel dazu einen abstrakten `heatDmg` aus `rho·v³`. Beide Größen
hatten keinerlei Bezug zueinander. Gemessen am Starship aus einem 200-km-Orbit
(Pe 30 km, SAS prograde, altes Modell):

| Höhe | v | `rho·v³` | `heatDmg` | angezeigte Temp. |
|---|---|---|---|---|
| 63,3 km | 2 388 m/s | 2,0e5 | 0,00 → Schaden beginnt | **−131 °C** |
| 55,4 km | 2 410 m/s | 8,5e5 | 0,17 | −136 °C |
| 49,4 km | 2 416 m/s | 2,5e6 | 0,64 | −39 °C |
| **47,4 km** | 2 414 m/s | **3,6e6** | **1,00 → TOD** | **+23 °C** |

Das Schiff nahm also **tödlichen Hitzeschaden, während es eiskalt war**. Die Warnung hing
an `rho·v³ > 1,5e7` – ein Wert, der auf dieser Bahn (Maximum 3,6e6) **nie** erreicht wurde;
das Plasma-Glühen beginnt bei 600 °C und war ebenfalls nie zu sehen. Für den Spieler
passierte bis zur Todesmeldung sichtbar **überhaupt nichts** – daher »verpufft einfach«.

Dazu der zweite Teil: Der Kachelschutz verlangte `Bauch·Wind > 0,5` **oder** einen laufenden
Bellyflop-Autopiloten. Wer sein Schiff von Hand richtig hinlegte, war also nicht geschützt,
und es gab **keinerlei Erholung**: Einmal gesammelter Schaden blieb für immer stehen
(gemessen: [C] bei 50 km → `heatDmg` bleibt bis zur Landung auf 0,569).

### Das neue Modell: EINE Größe entscheidet – die Temperatur der Außenhaut

Neuer Konstantenblock `HEAT` (bei `PANEL_SAFE_ALT`), neue Methode `Flight.heatState(wDir)`,
`updateTemps` umgebaut, Schadensblock in `step()` ersetzt.

1. **Heizrate nach Sutton-Graves** `q̇ = 1,74e-4·√(ρ/Rn)·v³` [W/m²] – **exakt die Formel,
   die der Windkanal (`CFD.aero`, Modus »reentry«) seit jeher anzeigt.** Damit sagen
   Windkanal und Flug endlich dasselbe.
2. **Gleichgewichtstemperatur aus der Abstrahlung** `T = (q̇/(σ·ε))^¼`, ε = 0,85.
3. **Die Haut folgt mit echter Wärmebilanz**: `dT/dt = (σε/C)·(T_eq⁴ − T⁴)` mit
   `HEAT.k = σε/C = 1,15e-11` (entspricht C ≈ 4,2 kJ/(m²K), also gut 8 kg/m² Blech).
   Die T⁴-Rückkopplung sorgt von selbst dafür, dass Abkühlen bei Rotglut schnell und knapp
   über Umgebungstemperatur langsam geht. **Das ist der Grund, warum spätes [C] rettet.**
   ⚠️ Der Schritt wird auf das Gleichgewicht geklemmt (`if(|dT| > |gap|) dT = gap`), sonst
   schwingt er im Zeitraffer darüber hinaus.
4. **Schaden nur über der Materialgrenze**, proportional zur Überschreitung:
   `heatDmg += (T − limit)/HEAT.dmgK·dt` mit `dmgK = 9000`. Also 100 °C zu heiß = 90 s bis
   zum Zerfall, 300 °C = 30 s, 500 °C = 18 s.

**Die Grenzen sind echte Werkstoffwerte**, keine Spielbalance-Zahlen:

| `HEAT.` | Wert | Material |
|---|---|---|
| `bare` | 550 °C | nackte Leichtbaustruktur (Aluminium) |
| `steel` | 820 °C | Starship-Edelstahl, Kacheln nicht im Wind |
| `tiles` | 1500 °C | Keramikkacheln (nur am Bauch!) |
| `shield` | 2400 °C | ablativer Hitzeschild |

### Der Nasenradius trägt die Orientierung – kein Autopilot-Sonderfall mehr

`heatState(wDir)` rechnet `Rn` aus der **Anströmrichtung**:

```js
const along = Math.abs(nose.dot(wDir));          // 1 = längs, 0 = quer
const Rn = Math.max(0.4, rmax*(0.25 + 1.25*(1-along*along))*(hasShield?1.8:1));
```

Ein quer liegender Rumpf ist stumpf (Stoßfront steht weit vor ihm, die Hitze bleibt in der
Luft), ein längs angeströmter spitz. Genau deshalb legt sich das echte Starship quer und
hat jede Kapsel einen flachen Boden. Die Kachel-Grenze läuft stetig mit der Bauchlage:

```js
const belly = V3(0,0,1).applyQuaternion(this.q).dot(wDir);
const f = THREE.MathUtils.smoothstep(belly, -0.05, 0.35);
limit = HEAT.steel + (HEAT.tiles-HEAT.steel)*f;
```

⚠️⚠️ **Der Sonderfall »`belly.state==="flop"` zählt auch« ist damit ERSATZLOS WEG** – die
Bauchlage wirkt jetzt über die Geometrie. Das war genau Simons Wunsch: Wer von Hand richtig
hinlegt, ist genauso geschützt wie der Autopilot.

### Verglühen ist ein Vorgang: `burnUp()` / `stepBurnUp()` statt `explode()`

Neben `explode()` (das für Aufschlag, Gasriese und Sonne unverändert bleibt):

1. Der Stapel **reißt an den Bauteilfugen** auseinander – echte Teilstapel aus
   `buildRocketGroup`, man erkennt seinen Tank wieder.
   ⚠️⚠️ **Ein Stack mit nur EINEM Bauteil** (das häufigste Verglüh-Objekt: ein Starship
   fliegt allein zurück) hat keine Fuge. Dann bricht der **Rumpf** selbst: drei geborstene
   Rohrsektionen im Schiffsdurchmesser, `DoubleSide`, sodass man in die Bruchstelle
   hineinsieht. Ohne diesen Zweig entstanden nur die neun kleinen Fetzen und der »Zerfall«
   sah aus wie das alte Verpuffen mit Funken.
2. Dazu 9 kleine, weißglühende Bruchstücke.
3. Alles taumelt, glüht von hellorange über rot nach dunkelrot ab, zieht Funken und
   zerplatzt gestaffelt (kleine 2–6 s, große 4,5–10 s).

⚠️⚠️ **Materialien werden GEKLONT**, bevor sie zum Glühen gebracht werden.
`buildRocketGroup` verteilt die `MAT.*`-Singletons, die auch in Halle, Rampe und Station
hängen – wer sie hier mutiert, lässt die halbe Montagehalle rotglühen. (Dieselbe Falle wie
bei den Teile-Icons.)

⚠️⚠️ **`step()` braucht einen eigenen Zweig**, sonst ist vom Zerfall nichts zu sehen:

```js
if(this.crashed||this.ended){ if(this.burnT!==undefined) this.stepBurnUp(dt); return; }
```

⚠️⚠️ **Und die Kamera muss mit.** `world` wird pro Frame um −`Flight.pos` verschoben; ein
eingefrorener Ursprung ließe die mit 2,4 km/s weiterfliegende Wolke in einem Wimpernschlag
aus dem Bild rasen. `this.pos` zieht deshalb dem **Schwerpunkt der Trümmer** nach, und
`camDist` zieht auf (`far*2,2 + H*1,4`, gedeckelt bei 2600, **nur nach außen**). Ohne das
war nach gemessenen 3 s nur noch leerer Himmel zu sehen.

⚠️⚠️ **`kA` (= cdA/m) der Bruchstücke ist gemessen, nicht geschätzt.** Der erste Wurf stand
bei 0,010…0,030 – für ein Blechstück nicht abwegig, im Bild aber unbrauchbar: Bei 23 km und
2 070 m/s sind das über 200 g Bremsverzögerung, die Stücke standen quasi sofort still und
lagen nach 1,4 s bereits **273 m** auseinander. Jetzt das 2- bis 3-fache des Schiffswerts
(Schiff ≈ 2,7e-4): große Stücke 3e-4…5e-4, kleine 5e-4…9e-4. Damit zieht die Wolke über
einige Sekunden auf gut 150 m auf (gemessen 25 m nach 1,5 s, 58 m nach 3,5 s).

### Sichtbarkeit: Der Spieler sieht jetzt, was passiert

- **HUD**: »Temp. Schiff« zeigt ab 72 % der Grenze zusätzlich `/ 820 °C max`. Eine neue
  Zeile **»🔥 Struktur – 46 % verbrannt«** erscheint, sobald Schaden entsteht.
- **Warnstufen** bei 20/50/80 % Strukturschaden (`HEAT.warn`) mit eskalierendem Text.
- **Abbrand-Funken** (`frame()`) hängen jetzt an der Hauttemperatur (`HEAT.glow` = 600 °C,
  dieselbe Schwelle, ab der die HUD-Zeile rot wird) statt an einer eigenen
  `rho·v³ > 3e7`-Schwelle, die auf einem normalen Leibniz-Wiedereintritt (Spitzenwert
  ~3,6e6) **nie** erreicht wurde. Ein ablativer Schild sprüht mit – das ist seine
  Funktionsweise. Ab echtem Schaden kommen dunkle Materialbrocken dazu.
- **Plasma-Fenster nachgezogen**: `(shipTemp−460)/620` statt `(shipTemp−600)/900`. Die alte
  Skala war eine gedämpfte Staupunkt-Temperatur und lief tief unten auf über 1100 °C; die
  neue Hauttemperatur erreicht in Bauchlage 636 °C – mit dem alten Fenster wäre ein
  KORREKT geflogener Wiedereintritt mit gI = 0,04 praktisch unsichtbar geblieben.

### Windkanal an dieselbe Quelle gehängt

`CFD.aero` liefert zusätzlich `limit` (aus `HEAT`) und `tiles`; die Panel-Zeile
»Struktur hält bis X °C« steht jetzt neben der Staupunkt-Temperatur, und ein Starship
bekommt den Kachel-Hinweis statt eines pauschalen »Hitzeschutz ✅«.
⚠️ **Bewusst OHNE ✅/☠️-Urteil an der Referenzzahl**: Der Kanal rechnet eine feste
Referenzlage (2300 m/s in 40 km, Heck voran), der echte Flug taucht tiefer ein. Gemessen
kommt dieselbe ungeschützte Kapsel im Kanal auf 548 °C und im Flug auf 821 °C – ein Häkchen
hätte also »hält« behauptet, wo der Flug zerfällt. Das Urteil steht im Tipp darunter und
hängt an den BAUTEILEN.

### Gemessen (alle Werte neu; »zerfällt« = `burnUp`)

**Starship, Nase voran (SAS prograde), 200-km-Orbit, verschiedene Periapsen:**

| Pe | Spitzentemperatur | Ergebnis |
|---|---|---|
| 50 km | 1 021 °C | zerfällt |
| 40 km | 1 003 °C | zerfällt |
| 30 km | 1 030 °C | zerfällt |
| 15 km | 1 105 °C | zerfällt |
| 0 km | 1 146 °C | zerfällt |

**Starship, Bauch im Wind – VON HAND, ohne [C]** (der gemeldete Fall): Pe 40/30/15 km →
Spitzentemperatur 737/769/810 °C, **Schaden 0,00, alle heil**.

**Bellyflop-Autopilot, [C] zu verschiedenen Höhen** (200 × 30 km): 70/60/50/40/32 km →
alle `heatDmg` **0,00**; bei [C] erst in 32 km stand die Haut schon auf 920 °C und kühlte
danach ab. Kompletter Flug bis zur Landung: [C] bei 65 km und 50 km → **gelandet**.

**Reaktionsfenster** (Ap 133 km / Pe 20 km, Nase voran, [C] erst X Sekunden nachdem die
Haut die Grenze reißt – bei 33,3 km / 849 °C):

| [C] nach | Endschaden | Ergebnis |
|---|---|---|
| 0 s | 0,00 | gerettet |
| 20 s | 0,16 | gerettet |
| 45 s | 0,59 | gerettet |
| 60 s | 0,91 | gerettet (knapp) |
| 90 s | 1,00 | zerfällt |

Also **rund 75 Sekunden Reaktionszeit** ab der ersten sichtbaren Warnung.

**Regression der dokumentierten Aussagen:**

| Fall | Spitzentemp. | Ergebnis | erwartet |
|---|---|---|---|
| Kapsel + Hitzeschild, 200 × 30 km | 640 °C | heil | ✅ |
| Kapsel ohne Schild, 200 × 30 km | 821 °C | zerfällt | ✅ |
| leichte Sonde (2,15 t) ohne Schild, 500 km | 885 °C | zerfällt | ✅ (der alte »kam heil durch«-Bug bleibt gefixt) |
| Rückkehr aus 5 000 km Apogäum, mit Schild | 829 °C | heil | ✅ |
| Aerobraking Pe 55 km ohne Schild | 738 °C | zerfällt | ✅ |
| Aerobraking Pe 65 km ohne Schild | 750 °C | zerfällt nach 13 h Spielzeit | ✅ (Schlupfloch bleibt zu) |
| suborbitaler Hüpfer (Apogäum 6 km, 381 m/s) | 27 °C | Schaden 0,00 | ✅ |
| **normaler Aufstieg in den Orbit** (Gravity Turn, 10-Teile-Rakete) | **116 °C** | Schaden 0,00 | ✅ |
| Tutorial »starship« (75 × 22 km) mit [C] | 610 °C | **gelandet** | ✅ |
| Tutorial »starship« ohne [C] | 1 037 °C | zerfällt | ✅ (so steht es im Tutorialtext) |
| Kapsel-Rückkehr mit Schild + Schirm | 605 °C | gelandet mit 6 m/s | ✅ |

**Zeitraffer-Stabilität** (identischer Flug, nur die Schrittweite variiert):

| dt | Starship Nase voran | Kapsel + Schild |
|---|---|---|
| 0,05 s | 1 030 °C, zerfällt | 640 °C, heil |
| 0,5 s | 1 030 °C, zerfällt | 643 °C, heil |
| 1,0 s | 1 031 °C, zerfällt | 645 °C, heil |
| 1,3 s (Warp-Maximum) | 1 031 °C, zerfällt | 647 °C, heil |

**Kosten:** `updateTemps` **0,70 µs** je `step` (davon `heatState` 0,42 µs) gegen **9,06 µs**
für den ganzen `step` – 7,8 %. Der Zerfall selbst kostet nur, solange er läuft (12 Meshes,
~6 s).

**Gegenprobe insgesamt:** 63 Bauteile bauen fehlerfrei, `CATS` deckt alle 63 ab, alle 15
Tutorials starten und laufen, Windkanal (ascent + reentry) für alle Tutorial-Stacks ohne
Fehler, 62 Missionen, keine Konsolenfehler.

### Beim Übertragen nach HSP beachten

- Der Konstantenblock `HEAT`, `Flight.heatState`, `updateTemps`, der Schadensblock in
  `step()`, `burnUp`/`stepBurnUp` und der `step()`-Guard gehören zusammen – einzeln
  übernommen ergibt keines davon Sinn.
- `HEAT.dmgK`, `HEAT.k` und die vier Materialgrenzen sind auf **Leibniz'** Verhältnisse
  kalibriert (Orbitalgeschwindigkeit ~2 400 m/s, `rho0` 1,2, `scaleH` 5 600 m). Hat der
  HSP-Heimatplanet andere Werte, muss die Tabelle oben **neu gemessen** werden – v³ in der
  Sutton-Graves-Formel reagiert extrem empfindlich auf die Orbitalgeschwindigkeit.
- Alle Meldungstexte sind deutsch und müssen übersetzt werden.

---

## 2026-08-12 (2) – »Rettungsmission!« hatte kein Ziel (BUGFIX, Mission unspielbar)

Alles in `index.html`. Bug-Report Simon:

> »ich wollte gerade die erste Rettungsmission spielen (die, die die anderen dann
> freischaltet). ich kann kein Wrack per Z anwählen. weder von leibniz startrampe noch
> vom orbit.«

### Ursache: ein Henne-Ei-Problem

`rescue1` prüft `s.rescueLanded` und hat `req:["dock1"]` – aber **es wurde nie ein Ziel
angelegt**:

- Die fünf Verschollenen (`LOST_CREW`) entstehen erst **nach** ihrem Abschluss:
  `spawnLostCrew()` stieg mit `if(!rescueUnlocked()) return;` aus, und
  `rescueUnlocked()` ist `Game.done.includes("rescue1")`.
- Das einzige andere mögliche Ziel wäre **eigene** gestrandete Crew – die hat nur, wer
  vorher aus Versehen eine Mannschaft ohne Rückflug-Δv im All zurückgelassen hat.

Die Mission ließ sich also annehmen, ihr Text sagte »Wähle das Wrack im Flug mit **[Z]**
als Ziel«, und dann gab es nichts anzuwählen. Verifiziert: `targetList()` liefert das
Wrack korrekt, sobald eines existiert – der Anwähl-Mechanismus war nie kaputt, es fehlte
schlicht das Objekt.

### Fix: die Mission bekommt ein Ziel

**Neuer LOST_CREW-Eintrag `lost0` mit Flag `first:true`** – Anja Lehmann,
Wissenschaftlerin, 28 XP, **180-km-Kreisbahn**, Prämie 1000 🪙.
(⚠️ Name und Rolle sind am 12.8. geändert worden, s. Eintrag »Freie Plätze …« unten –
hier steht schon der aktuelle Stand.) Sie ist das Ziel von `rescue1` selbst und
deshalb der einzige Eintrag, der schon **vor** der Mission im Orbit treibt.

⚠️ Die 180 km liegen bewusst dicht über der Station (100 km): Wer `dock1` geschafft hat –
die Voraussetzung von `rescue1` –, kann genau dieses Rendezvous bereits fliegen. Die
Mission ist damit die Belohnung fürs Gelernte, kein neues Kunststück.

```js
function rescue1Pending(){
  const m = MISSIONS.find(x=>x.id==="rescue1");
  return !!m && missionAvailable(m);
}
function spawnLostCrew(){
  Game.assets = Game.assets||[];
  for(const l of LOST_CREW){
    if(!(l.first ? (rescue1Pending() || rescueUnlocked()) : rescueUnlocked())) continue;
    if(lostRescued(l.id)) continue;
    if(Game.assets.some(a=>a.lost===l.id)) continue;
    Game.assets.push({kind:"wreck", lost:l.id, body:"LEIBNIZ", alt:l.alt,
      phase:Math.random()*Math.PI*2, name:"🆘 "+l.name, crew:[l.name]});
  }
}
```

⚠️ `spawnLostCrew` steigt nicht mehr global aus, sondern **pro Eintrag** – die Funktion ist
weiterhin idempotent (`Game.assets.some(a=>a.lost===l.id)`) und darf deshalb überall hängen,
wo sich der Missionsstand ändert. Aufgerufen wird sie jetzt an drei Stellen:

- `checkMissions`, beim Abschluss von **`dock1`** (legt `lost0` an) **und** von `rescue1`
  (legt die fünf übrigen an) – jeweils gefolgt von `this.spawnAssets()`, damit das Wrack
  sofort in Karte und [Z] auftaucht und nicht erst beim nächsten Flug.
- `migrateGame()` – ⚠️⚠️ **das ist der wichtige Teil für laufende Spielstände.** Ein Save,
  in dem `rescue1` gerade offen ist, hätte sonst weiterhin nichts anzufliegen: `dock1` steht
  schon in `Game.done` und kann nicht noch einmal erfüllt werden.

Dazu ein Funkspruch beim Abschluss von `dock1` (5,6 s verzögert, wie die
Nebenmissions-Meldung), der erklärt, wer da oben ist und wo.

### Weitere Anpassungen

- **Missionstext `rescue1`** nennt jetzt Name, Bahnhöhe und den Bezug zur Station, dazu den
  Hinweis, dass eigene gestrandete Crew genauso zählt.
- **Missionszentrale**: Der `first`-Eintrag wird in der Sektion »🆘 Rettungsmissionen« nicht
  doppelt geführt – solange `rescue1` offen ist, steht er ja als Mission darüber; die
  Sektion selbst geht ohnehin erst mit `rescueUnlocked()` auf. Danach zählt er normal mit
  (»Gerettet: 1 / 6«).
- **`cycleTarget`** erklärt am Ende der Liste, *warum* kein Wrack dabei ist – zwei Fälle,
  beide gemeldet: Es umkreist einen anderen Körper (dann wird es bewusst nicht angeboten),
  oder es gibt gerade keinen Rettungsfall. Vorher stand dort nur »Ziel abgewählt – freier
  Flug«, und man suchte auf der Rampe wie im Orbit vergeblich weiter.

### Verifiziert

- **Simons Lage nachgestellt** (laufende Karriere, `dock1` erledigt, `rescue1` aktiv, keine
  eigenen Assets): `migrateGame()` legt das Wrack an, `targetList()` liefert es **auf der
  Rampe UND im Orbit**, [Z] wählt es durch (Station → 🆘 Nele Brandt → kein Ziel).
- **Komplette Rettung:** heranfliegen (< 40 m / < 4 m/s) → Crew steigt um → landen →
  `rescueLanded`, **+1000 🪙**, Nele Brandt als Ingenieurin mit 28 XP im Kader, `rescue1`
  erfüllt, danach erscheinen die **fünf** weiteren Verschollenen.
- **Idempotenz:** 5× `spawnLostCrew()` + 5× `migrateGame()` → genau 1 Asset. Bereits
  gerettet → kein Neuspawn. Vor `dock1` → 0 Assets. Frische Karriere → 0 Assets.
- **`dock1` im Flug erfüllt** → Wrack entsteht sofort (ohne Neustart).
- **Der alte Weg bleibt offen:** `rescue1` mit EIGENER gestrandeter Crew erfüllt → Mission
  zählt, Nele bleibt oben und taucht danach in den Nebenmissionen auf (6 Wracks, alle über
  [Z] anwählbar, keine Duplikate).
- **[Z]-Hinweise** in beiden Fällen korrekt (kein Rettungsfall / Wrack umkreist Monti).
- 63 Bauteile, 15 Tutorials, 62 Missionen (unverändert), alle `req`-Ketten intakt, alle
  Screens rendern, keine Konsolenfehler.

### Beim Übertragen nach HSP beachten

- Der Eintrag `lost0` braucht in HSP einen eigenen Namen und eine eigene Geschichte; die
  Bahnhöhe sollte wieder **knapp über der dortigen Station** liegen – das ist der Kern der
  Auslegung, nicht die absolute Zahl.
- `rescue1Pending()`, die pro-Eintrag-Bedingung in `spawnLostCrew()`, der `dock1`-Zweig in
  `checkMissions`, der `migrateGame`-Aufruf und der Ausschluss in der Missionszentrale
  gehören zusammen.

---

## 2026-08-12 (3) – Der Hitzeschild muss im WIND stehen (Wiedereintritts-Tutorial war folgenlos)

Alles in `index.html`. Bug-Report Simon:

> »kleiner regressionsbug wegen wiedereintritt: wollte gerade das mit wiedereintritt
> ausprobieren. hab das tutorial zum wiedereintritt gemacht und konnte einfach
> »durchfliegen«, schiff wurde heiß aber es ist nix passiert. kanns sein dass du mit dem
> adjustment vorher den trigger für die zerströrung verschoben hast?«

### ⚠️ Es war KEINE Regression – nachgemessen

Der alte Algorithmus wurde auf derselben Bahn parallel mitintegriert (`heatDmg`
beeinflusst die Flugbahn nicht, man kann also beide Formeln gleichzeitig führen).
Ergebnis am Tutorial-Stack `["chute","pod","shield","rcs","decoupler","fin","tankM","engVac"]`:

| Spielweise | ALT `heatDmg` | NEU `heatDmg` |
|---|---|---|
| Stufe dran, prograde (der gemeldete Fall) | **0,00** | 0,00 |
| Stufe dran, retrograde | **0,00** | 0,00 |
| getrennt, retrograde (Soll-Lösung) | 0,00 | 0,00 |
| getrennt, prograde | **0,00** | 0,00 |

Beide Modelle prüften nur, **ob** irgendwo im Stapel ein `shield`-Teil steckt – nicht, ob er
im Wind steht. Das Verhalten war also seit jeher so; der Umbau hat es weder verschoben noch
verschlimmert.

### Der echte Fehler: Das Tutorial verspricht Konsequenzen, die es nie gab

Der Text sagt in Schritt 1 »Die verbrauchte Antriebsstufe … hat **keinen Hitzeschutz**.
Trenne sie ab mit der [Leertaste]!«, in Schritt 2 »Der Hitzeschild zeigt nach unten – also
muss die Kapsel **gegen die Flugrichtung** zeigen« und im Abschluss »ohne Retrograde-
Ausrichtung riskierst du die Crew«. Man konnte aber mit voller Stufe und Nase voran einfach
durchfliegen. Die Tutorial-TEXTE waren immer richtig – es fehlte die Mechanik dahinter.

### Fix: `Flight.heatState` prüft, was tatsächlich angeströmt wird

```js
const nd = nose.dot(wDir);                    // >0: Nase voran, <0: Heck voran
const iShield = stack.findIndex(id=>PARTS[id].type==="shield");
let ahead = 0, shieldOk = iShield >= 0;
if(shieldOk){
  const hOf = i => (isRadial(stack[i]) || cargoInStarship(stack, stack[i], i))
    ? 0 : PARTS[stack[i]].h;
  if(nd >= 0) for(let i=0; i<iShield; i++) ahead += hOf(i);
  else        for(let i=stack.length-1; i>iShield; i--) ahead += hOf(i);
  if(along < 0.35) ahead = HEAT.shadow + 1;   // quer angeströmt deckt er nichts ab
  shieldOk = ahead <= HEAT.shadow;
}
```

Der Stumpfheits-Bonus (`hasShield ? 1.8 : 1` im Nasenradius) hängt jetzt ebenfalls an
`shieldOk` – ein abgeschatteter Schild formt die Stoßfront nicht.

**Neue Konstante `HEAT.shadow` = 8 m.** Gemessen am Tutorial-Stack (Bauhöhe zwischen dem
angeströmten Ende und dem Schild): korrekt getrennt und retrograd **2,5 m** (der RCS-Ring
unter dem Schild), Stufe noch dran **42 m**, Nase voran **19 m**.
⚠️ 8 statt der zuerst gesetzten 5: Unter einem Schild darf durchaus Kleinkram sitzen
(RCS-Ring 2,5 · Batterie 5 · Andockring 3 · Trenner 2,5) – zwei davon rissen die 5-m-Grenze
schon. 8 lässt ein bis zwei Kleinteile durch und trennt trotzdem klar von einer Stufe.

### `HEAT.bare` 550 → 500 °C

Alu-Legierungen verlieren ab 200 °C rapide an Festigkeit und haben bei 500 °C unter Last
praktisch nichts mehr (Schmelzpunkt ~640 °C) – 500 ist die ehrlichere Zahl. **Ausschlaggebend
war die Messung:** Eine Kapsel, die MIT Schild, aber verkehrt herum einträgt (Spieler hält
aktiv SAS prograde), landete bei 550 °C auf `heatDmg` **0,91…0,97** – sie überlebte mit 97 %
verbrannter Struktur, und zwar rein zufällig. Ein didaktisch wichtiger Fall darf nicht an
einer 3-%-Marge hängen; mit 500 °C endet er eindeutig.

### Sichtbarkeit: neuer Zustand `shieldWrong`

Sonst wäre es wieder unsichtbar tödlich – genau der Fehler, der zwei Einträge weiter oben
behoben wurde. »Kein Hitzeschild« wäre hier zudem gelogen, es steht ja einer im Bauplan:

- **Flug-Warnung** nennt den Grund und die Abhilfe – und unterscheidet dabei, ob noch eine
  Stufe hängt (`this.v.segs.length>1` → »[Leertaste] abtrennen«) oder ob nur die Fluglage
  falsch ist (»[T] bis RETROGRADE«).
- **HUD-Zeile** »🛡️ Hitzeschild – nicht im Wind!« (rot), sobald es ernst wird.
- **Zerfalls-Meldung** erklärt beides in einem Satz.

### ⚠️⚠️ Und ein Warnkasten in der MONTAGEHALLE (`VAB.renderInfo`)

Ohne ihn wäre die Regel eine **Sackgasse**: Wer keinen Stufentrenner unter dem Schild hat,
kann die Stufe im Flug gar nicht abwerfen und merkt das erst beim Wiedereintritt. Gerechnet
wird, was nach dem letzten Abwurf unter dem Schild übrig bleibt – bis zur nächsten
Stufengrenze (`isStageBreak`), denn alles darunter fliegt ohnehin weg:

| Stapel | Warnung |
|---|---|
| `chute+pod+shield+decoupler+fin+tankM+engVac` (richtig) | keine |
| dito **mit RCS unter dem Schild** | keine |
| `chute+pod+shield+rcs+fin+tankM+engVac` (Schild über eigener Stufe) | **verdeckt (40 m)** |
| Tutorial-Stack `orbit` | **verdeckt (40 m)** |
| `chute3+pod+shield` | keine |
| ohne Schild | keine |

⚠️ Die Tutorial-Szenarien `orbit`, `burns` und `evatut` tragen den Schild tatsächlich über
ihrer eigenen Oberstufe – **bewusst NICHT geändert**: Keines davon verlangt eine Rückkehr
(nachgeprüft: nur `first`, `land`, `reentry`, `launchwindow` und `starship` haben `landed`
im Check), und ein Umbau der Stacks würde Masse, Δv und Stufenzahl verschieben.

> ⚠️⚠️ **ÜBERHOLT vom Eintrag 2026-08-12 (4) unten**: Die vier Tutorial-Stacks mit Schild
> sind inzwischen doch umgebaut worden (Wunsch Simon). Beim Übertragen nach HSP gleich
> die neuen Stacks nehmen – dieser Absatz ist nur noch Begründungshistorie.

### Gemessen (nachher)

**Wiedereintritts-Tutorial, alle Spielweisen:**

| Spielweise | Spitzentemp. | Zustand | Ergebnis |
|---|---|---|---|
| Stufe dran, prograde (der gemeldete Fall) | 721 °C | `shieldWrong` | **zerfällt** |
| Stufe dran, retrograde | 715 °C | `shieldWrong` | **zerfällt** |
| getrennt + retrograde (Soll) | 597 °C | `shield` | heil |
| getrennt + SAS aus (passive Stabilisierung) | 597 °C | `shield` | heil |
| getrennt, aber AKTIV falsch herum gehalten | 679 °C | `shieldWrong` | **zerfällt** |
| spät gerettet: trennen + retrograde bei 45 km | 617 °C | `shield` | heil |

⚠️ »SAS aus« rettet, weil die passive Aero-Stabilisierung die Kapsel schildvoraus dreht –
das ist gewollt und physikalisch richtig (eine Kapsel IST so stabil). Gefährlich wird es nur,
wenn man aktiv dagegenhält. (Im Test zeigte sich nebenbei: Ohne Eingriff geht irgendwann die
Batterie leer, SAS schaltet ab und die Kapsel dreht sich von selbst richtig.)

**Regression – alle bisherigen Aussagen halten:**

| Fall | Spitzentemp. | Ergebnis |
|---|---|---|
| Kapsel + Schild, 200 × 30 km | 640 °C | heil |
| Kapsel ohne Schild, 200 × 30 km | 797 °C | zerfällt |
| leichte Sonde ohne Schild, 500 km | 881 °C | zerfällt |
| Rückkehr aus 5 000 km mit Schild | 829 °C | heil |
| Aerobraking Pe 55 km ohne Schild | 673 °C | zerfällt |
| Starship Nase voran | 1 030 °C | zerfällt |
| **Starship Bauchlage** | 637 °C | **gelandet** |
| suborbitaler Hüpfer (Apogäum 6 km) | 27 °C | Schaden 0,00 |
| normaler Aufstieg in den Orbit | 116 °C | Schaden 0,00 |

63 Bauteile, 15 Tutorials (alle starten und laufen), Windkanal + VAB-Infopanel für alle
Tutorial-Stacks ohne Fehler, 62 Missionen, keine Konsolenfehler.

### Beim Übertragen nach HSP beachten

- `HEAT.shadow`, der `shieldOk`-Block in `heatState`, der `shieldWrong`-Zweig in den drei
  Meldungen und der VAB-Warnkasten gehören zusammen. Ohne den Warnkasten wird die Regel zur
  Sackgasse.
- Die 8 m sind aus den BAUTEILHÖHEN abgeleitet – bei anderen Teilemaßen neu messen: Sie muss
  über »ein bis zwei Kleinteile« und deutlich unter »eine Stufe« liegen.

---

## 2026-08-12 (4) – Freie Plätze auf bemannten Schiffen · Anja Lehmann · Tutorial-Bauten mit Schild

Drei Punkte aus einem Bug-Report von Simon (der dritte mit Screenshot aus dem
Wiedereintritts-Tutorial). Alles in `index.html`, Punkt 3 zusätzlich in `tutorials.js`.

### 1. 🚪 Freie Sitzplätze bleiben frei (`Game.crewAuto`) – BUGFIX

**Symptom:** »Man kann gerade keine Plätze auf Crew-Schiffen freilassen. Wenn ich alle
Astronauten im Hangar abwähle oder weniger als max capacity, dann füllt er die Plätze
automatisch auf.«

**Ursache:** `pickCrewFor(stack)` nahm erst die handverlesenen Namen aus `Game.crewPick`
und füllte danach **immer** über die Rollen-Rotation bis `crewCapacity` auf. Es gab keinen
Weg, einen Sitz frei zu halten – ausgerechnet für die **Rettungsmission**, bei der man ja
hinfliegt, um jemanden mitzunehmen. Genauso wenig ging der unbemannte Testflug einer
bemannten Rakete (bei SpaceX der Normalfall).

**Fix:** neues Spielstand-Feld **`Game.crewAuto`** (Default `true`).

```js
// pickCrewFor(), direkt NACH der Schleife über Game.crewPick und VOR der Rollen-Rotation:
if(Game.crewAuto === false) return out;
```

Dazu:

- `newGame()`: `crewAuto:true` · `migrateGame()`:
  `if(typeof Game.crewAuto !== "boolean") Game.crewAuto = true;`
  (Bestands-Saves kannten nur das automatische Auffüllen – das bleibt ihr Verhalten.)
- **`VAB.toggleCrewAuto()`** + eine anklickbare Zeile »🚪 Freie Plätze auffüllen —
  automatisch / NEIN – frei lassen« direkt unter der Namensliste in `VAB.renderInfo()`.
  Überschrift zeigt bei »NEIN« zusätzlich die Zahl der freien Sitze: `(1/3 – 2 frei)`.
- Der Hilfetext darunter wechselt mit dem Schalter und nennt bei »automatisch« den Grund,
  warum man ihn ausschalten will (🆘 Rettung / unbemannter Testflug).
- ⚠️ **`Flight.start`:** Der Notnagel `if(!this.crew.length) this.crew =
  ["🧑‍🚀 Gast (Kader erschöpft!)"]` gilt jetzt nur noch bei `Game.crewAuto !== false` –
  bei »frei lassen« ist die leere Kabine die ABSICHT, ein herbeigezauberter Gast würde sie
  wieder zunageln.
- Missionstext `rescue1` weist auf den Schalter hin.

**Verifiziert** (Kapsel »Leibniz II«, 3 Sitze, Karriere):

| Schalter | angeklickt | fliegt mit |
|---|---|---|
| automatisch | – | 3/3 (Alex, Gül, Fynn) |
| automatisch | Gül | 3/3 (Gül, Ilias, Fynn) |
| **frei lassen** | – | **0/3 – Start unbemannt** |
| **frei lassen** | Gül | **1/3** |
| **frei lassen** | 4 Namen | 3/3 (Kapazitätsdeckel hält) |
| automatisch, Kader erschöpft | – | weiterhin »Gast (Kader erschöpft!)« |

Ganze Rettungskette gegengeprüft: Start mit 1 von 3 Sitzen → Wrack auf 20 m → Crew
danach `[🧑‍✈️ Alex, 🆘 Anja Lehmann]`.

⚠️ **Bewusst NICHT geändert:** `checkRescue()` prüft weiterhin keine freien Sitze. Sonst
wäre eine Einsitzer-Kapsel nie ein Rettungsfahrzeug, und ein langer Anflug endete
kommentarlos an einer Zahl. Der freie Platz ist eine Entscheidung fürs Rollenspiel, kein Tor.

### 2. `lost0` heißt jetzt Anja Lehmann und ist Wissenschaftlerin

Umbenennung auf Wunsch von Simon (`LOST_CREW`, Eintrag `first:true`):
`name:"Nele Brandt", role:"ing"` → **`name:"Anja Lehmann", role:"sci"`**, `xp` bleibt 28
(= Veteran*in, Level 4). Story von »Flugingenieurin« auf »Forschungsleiterin« umgeschrieben,
Name auch im Missionstext `rescue1` ersetzt.

⚠️⚠️ **Damit ist es NICHT getan – ein Verschollener wird an zwei Stellen konserviert**
(Nachtrag, Bug-Report Simon mit Screenshot: im HUD trieb weiter »🆘 Nele Brandt«):

- `spawnLostCrew()` schreibt Name und Crew **einmal** ins Wrack (`name:"🆘 "+l.name`,
  `crew:[l.name]`) – danach lebt der Name im Spielstand weiter, nicht in `LOST_CREW`.
- Nach der Rettung steht er zusätzlich im Kader.
- **Der stille Teil:** `onLanded` suchte den Eintrag mit `LOST_CREW.find(l=>l.name===n)`.
  Mit einem Wrack aus einem älteren Spielstand wäre die Rettung als *eigene gestrandete
  Crew* verbucht worden: **0 statt 1000 🪙, kein Kaderplatz, kein `Game.lostRescued`.**

**Fix, zwei Hälften.** (a) Migration:

```js
const CREW_RENAMES = {"Nele Brandt":"Anja Lehmann"};   // eine Zeile je Umbenennung
function renameLostCrew(){ /* Wrack-name+crew, Kader (inkl. Rolle), Game.crewPick */ }
// migrateGame(): renameLostCrew() VOR spawnLostCrew()
```

⚠️ `a.name` nur überschreiben, wenn `a.lost` gesetzt ist – bei einem Schiff ist `name` der
SCHIFFsname. (b) Zuordnung im Flug über die ID statt über den Namen: `checkRescue` legt
`Flight.rescuedLost[name] = o.d.lost` ab (Reset in `start()`), `onLanded` sucht
`LOST_CREW.find(l=>l.id===(this.rescuedLost||{})[n]) || LOST_CREW.find(l=>l.name===n)`.
Damit übersteht jede künftige Umbenennung auch einen laufenden Flug.

**Verifiziert:** Alt-Wrack im Spielstand → nach dem Laden »🆘 Anja Lehmann« (genau 1 Wrack,
kein Doppelgänger), `Game.crewPick` mitgezogen · schon gerettete »Nele Brandt« im Kader →
Anja Lehmann, Rolle auf `sci` korrigiert, alter Name weg · Rettung mit absichtlich
UNmigriertem Wrack → **1000 🪙, 0 🧪, `lostRescued:["lost0"]`, im Kader »Anja Lehmann
(Wissenschaftler*in, 28 XP)«**.

(In HSP heißen die Verschollenen ohnehin anders; zu übernehmen sind die **Mechanik**
`CREW_RENAMES`/`renameLostCrew` + die ID-Zuordnung und die Rolle `sci` für `lost0`.)

### 3. Der Hitzeschild gehört ganz nach unten – vier Tutorial-Bauten

**Symptom:** »Bei Wiedereintritt sitzt zwischen Trenner und Schild noch ein Licht 😃 – das
ergibt alles nicht so viel Sinn, weil das mit dem Build eigentlich nicht überleben sollte,
tut es aber.« (Gemeint war der RCS-Ring.)

**Ursache:** `VAB.segments()` teilt **nach** dem Stufentrenner, der Trenner gehört also zur
UNTEREN Stufe. Im Stack `chute,pod,shield,rcs,decoupler,…` blieb nach der Trennung
`chute+pod+shield+rcs` übrig – der Ring hing damit **unter** dem Schild. 2,5 m liegen unter
`HEAT.shadow` (8 m), es überlebte also korrekt, sah aber falsch aus.

**Fix – Regel für jeden Szenario-Stack: unter dem `shield` folgt sofort die Stufengrenze.**

| Tutorial | vorher | nachher |
|---|---|---|
| `orbit` | `chute,pod,`**`shield,rcs`**`,tankM,engVac,decoupler,inter,fin,tankL,tankL,engMain` | `chute,pod,`**`rcs,shield,decoupler`**`,tankM,engVac,decoupler,inter,fin,tankL,tankL,engMain` |
| `reentry` | `chute,pod,`**`shield,rcs`**`,decoupler,fin,tankM,engVac` | `chute,pod,`**`rcs,shield`**`,decoupler,fin,tankM,engVac` |
| `burns` | `chute,pod,`**`shield,rcs`**`,fin,tankM,tankM,engVac` | `chute,pod,`**`rcs,shield,decoupler`**`,fin,tankM,tankM,engVac` |
| `evatut` | `chute,pod,`**`shield,rcs`**`,fin,tankM,engVac` | `chute,pod,`**`rcs,shield,decoupler`**`,fin,tankM,engVac` |

⚠️⚠️ **Bei `orbit` war es ein ECHTER Fehler, nicht nur Optik:** Sein `done`-Text verspricht
den Heimweg (»dein Hitzeschild übersteht das Feuer des Wiedereintritts«), der Schild saß aber
über Tank UND Triebwerk **ohne Trenner dazwischen** – die Stufe ließ sich gar nicht abwerfen.
Gemessen auf derselben Bahn (75 km, Pe 28 km, SAS retrograde):

| Bau | Zustand | Spitzentemp. | Schaden | Ergebnis |
|---|---|---|---|---|
| `orbit` vorher (Stufe hängt unter dem Schild) | `shieldWrong` | 715 °C | **1,00** | **zerfällt** |
| `orbit` nachher (beide Stufen abgeworfen) | `shield` | 597 °C | 0,00 | **gelandet** |
| `reentry` vorher / nachher | `shield` | 597 °C | 0,00 | identisch heil |
| `burns` / `evatut` nachher | `shield` | 597 °C | 0,00 | gelandet |

Kosten: ein Stufentrenner (50 kg) je Bau. Bei `orbit` gemessen 19,37 → 19,42 t,
Δv 2456 + 2849 = **5305** → 2446 + 2805 = **5251 m/s** (Orbit braucht ~3400), TWR 3,16 → 3,15;
formal drei statt zwei Stufen (die dritte ist die antriebslose Rückkehrkapsel).

**Texte mitgezogen:** Einstiegstext von `orbit` (nennt Schild + eigenen Trennring),
`done` von `orbit` (Stufenabwurf ist jetzt der erste Schritt des Heimwegs), Schritt 2 von
`reentry` (»Kapsel + Steuerdüsen + Hitzeschild + Fallschirm«, Schild sitzt ganz unten).

**Die didaktische Tabelle von `reentry` steht unverändert:** Stufe dran + prograde 713 °C
`shieldWrong` zerfällt · Stufe dran + retrograde 713 °C zerfällt · getrennt + retrograde
597 °C `shield` heil · getrennt + SAS AUS 597 °C heil (passive Aero-Stabilisierung dreht die
Kapsel schildvoraus) · getrennt, aber aktiv falsch herum gehalten 679 °C zerfällt.

### Beim Übertragen nach HSP beachten

- Punkt 1 ist reine Logik + UI-Text: `crewAuto`-Guard in `pickCrewFor`, Default in
  `newGame`/`migrateGame`, Schalter im VAB, Guard am »Kader erschöpft«-Notnagel.
- Punkt 3 hängt an der Frage, auf welcher Seite der Stufentrenner steht. Wenn HSP
  `segments()` gleich geblieben ist (Teilung NACH dem Trenner), gelten die Stacks 1:1;
  sonst prüfen, was nach `stage()` wirklich übrig bleibt.
- Alle 15 Tutorial-Stacks nach der Änderung gegengeprüft: `capError` überall null,
  keine unbekannten Bauteil-IDs, Schild-Verdeckung in allen vier Bauten **0 m**.

---

## 2026-08-12 (5) – [L] gilt für das GEWÄHLTE ZIEL, nicht immer für die Station (BUGFIX)

Alles in `index.html`. Bug-Report Simon: »Ich kann mit L nicht docken, wenn ich nah an der
zu rettenden Kapsel bin.«

**Symptom (Screenshot):** 105 m vor dem Wrack, 12,6 m/s relativ. Das HUD schreibt
»💡 **[L] – der Docking-Autopilot übernimmt!**«, [L] antwortet
»**Zu weit weg zum Andocken: 1479,5 km** – unter 200 m ranfliegen«.

**Ursache:** Zwei Stellen maßen gegen verschiedene Objekte. Der HUD-Tipp hing am Abstand
zum **gewählten Ziel** (`d < 200`), `toggleDock()` und `updateAutoDock()` rechneten dagegen
fest mit `stationPos()`/`stationVel()`. Der Autopilot konnte also ausschließlich die
Raumstation anfliegen – ausgerechnet bei der Rettung, wo der Feinanflug (unter 40 m und
4 m/s) genau die Stelle ist, für die es ihn gibt.

**Fix:**

```js
const AUTODOCK_RANGE = 200;   // EINE Quelle für Tipp, Guard und Fehlermeldung
const AUTODOCK_HOLD  = 24;    // Halteabstand an Objekten OHNE Port
dockTarget(){                 // Ziel schlägt Station – aber nur in Reichweite
  const t = this.target;
  const station = {kind:"station", name:"…", pos:tt=>stationPos(tt), vel:tt=>stationVel(tt)};
  if(!t || (t.kind!=="wreck" && t.kind!=="tanker")) return station;
  if(this.pos.distanceTo(t.pos(this.t)) <= AUTODOCK_RANGE) return t;
  if(this.pos.distanceTo(stationPos(this.t)) <= AUTODOCK_RANGE) return station;
  return t;
}
```

- `this.autoDock` ist jetzt das **Zielobjekt** statt `true` (alle bisherigen Stellen prüfen
  nur auf truthy – der Typwechsel ist unkritisch, `kind` steuert die Verzweigungen).
- `updateAutoDock` bekommt einen Zweig für **Wrack/Tanker**: kein Andockpunkt, kein
  `dockNow()`, sondern Ausbremsen auf `AUTODOCK_HOLD`. Weil 24 m unter den Schwellen von
  `checkRescue` (40 m / 4 m/s) und `checkTanker` (60 m / 4 m/s) liegt, **löst der Anflug die
  Aktion selbst aus**. Ende, sobald das Objekt aus `Game.assets` verschwunden ist ODER die
  Relativgeschwindigkeit unter 1 m/s liegt – danach gibt der Autopilot das Steuer zurück
  (solange er läuft, ist die Handsteuerung gesperrt; ein ewig haltender Anflug fühlt sich
  wie ein Hänger an). Abbruchdistanz 500 m (Station) bzw. 800 m.
- ⚠️ **Docking-Port nur an der Station verlangen** – am Wrack klettert die Crew außen um,
  am Tanker wird über die Nähe umgepumpt. Am Wrack prüft [L] stattdessen `isCrewedStack`
  (eine Sonde kann niemanden aufnehmen). Die Starship-Bugklappe (`NOSE_OPEN`) öffnet
  weiterhin nur für die Station, ebenso die »Autopilot fliegt noch an«-Meldung von `[I]`.
- HUD-Texte sagen jetzt, was [L] beim jeweiligen Ziel wirklich tut: »der Autopilot fliegt
  die Rettung an!« / »fliegt ran und tankt!« / »der Docking-Autopilot übernimmt!«, und die
  Statuszeile heißt »🤖 Rettungs-Anflug läuft« bzw. »Anflug auf den Tanker läuft«.
- `targetList()` gibt Wrack- und Tanker-Einträgen zusätzlich `asset:d` mit (damit der
  Autopilot merkt, wann das Objekt verbraucht ist).

**Verifiziert** (jeweils programmgesteuert geflogen):

| Fall | Ergebnis |
|---|---|
| Wrack 105 m / 12,6 m/s (der gemeldete Fall) | 🤖 Rettungs-Anflug → **nach 31 s an Bord**, Autopilot beendet |
| Tanker 160 m, Tanks bei 10 % | **nach 49 s alle Tanks voll**, Autopilot beendet |
| Wrack, Schiff OHNE Docking-Port | erlaubt (kein Port nötig) |
| Wrack, unbemannte Sonde | Absage: »Für eine Rettung braucht es ein BEMANNTES Schiff« |
| Wrack 120 m, 40 m/s relativ | Absage: »Zu schnell … erst grob abbremsen« |
| Wrack 350 m | Absage: »unter 200 m ranfliegen« |
| Wrack weit gewählt, Station 150 m | → Station, ganz normal angedockt |
| Station 200 / 150 / 60 m | unverändert 🔗 nach 74 / 58 / 10 s |
| Station 20 m / 1 m/s | unverändert sofort 🔗 |
| Tutorial »Rendezvous & Docking« | unverändert 🔗 |

### Beim Übertragen nach HSP beachten

Der Kern ist die Trennung »Andocken (Station, mit Port)« ↔ »Rendezvous (Objekt ohne Port)«.
Wenn HSP andere Schwellen für Rettung/Umpumpen hat, muss `AUTODOCK_HOLD` **darunter** liegen –
sonst hält der Autopilot kurz vor der Auslösung an und es passiert gar nichts.

---

## 2026-08-17 – Bahnneigung wird bei Missionen genauso geprüft wie die Höhe (BUGFIX)

Alles in `index.html`. Bug-Report Simon: »architektur checkt nur ob orbit apoapsis und
periapsis stimmen, aber inklination fehlt. orbit wird premature grün.«

### Was tatsächlich kaputt war

Der Ring-Check `orbitGoalMet` prüft `incMin`/`incMax` korrekt – gemessen 44° blau,
45–65° grün, 66° blau. Die Lücke saß in der **Synchronbahn-Familie**, die gar keine
Inklinationsbedingung hatte:

| Bahnneigung bei 1998 km | `isGeoOrbit` | Ring | Mission »Synchroner Orbit« |
|---|---|---|---|
| 0° | ✓ | grün | erfüllt |
| 60° | ✓ | grün | erfüllt |
| **90° (polar)** | ✓ | **grün** | **erfüllt** |

Ein polarer Satellit steht gerade NICHT still am Himmel – genau die Aussage, die die
Mission didaktisch verkauft, war widerlegbar. Betroffen: `geo1`, `gps1`, `gps3` und die
GEO-Satellitenaufträge.

**Architektonische Wurzel:** `Game.assets` speicherte **gar keine Inklination**, nur
`alt`. `satDeploys` (pro Flug) hat `inc`, das persistente Inventar nicht – deshalb
*konnte* `geoSatCount()` sie nie prüfen. Dazu zwei Folgefehler:
* `navsat: satId==="satNav"` wurde **bedingungslos** gesetzt, obwohl die Meldung eine
  Zeile vorher »⚠️ Falsche Bahn!« ausgab.
* `this.navSat = true` wurde gesetzt und **nirgends gelesen** – tote Flagge. Die Absicht
  war da, sie war nur nie verdrahtet.

### Fix

```js
const GEO_INC_MAX = 5;
function isGeoOrbit(pe, ap, inc){
  if(!(pe>GEO_MIN && ap>0 && ap<GEO_MAX)) return false;
  return inc===undefined || inc<=GEO_INC_MAX;      // inc OPTIONAL – s. Bestands-Saves
}
```

* Alle Aufrufer reichen `inc` durch (`geo1`, `satContractMet`, beide Aussetz-Pfade).
  EINE Ausnahme bewusst ohne `inc`: der Zweig, der »Höhe stimmt, Neigung nicht«
  von »Bahn ganz falsch« unterscheidet.
* `deploySat`/`deploySpecialSat` schreiben **`inc:Math.round(this.orbitInc())`** ins Asset.
* `navsat` hängt jetzt an der (vorher toten) Flagge: `satId==="satNav" && !!this.navSat`.
  ⚠️ Die `satId`-Prüfung MUSS dazu – `navSat` bleibt nach einem Peilsender im selben Flug
  stehen und würde sonst den nächsten Wettersatelliten zum Navi-Sat machen.
* `geoSatCount()`: `(a.inc===undefined || a.inc<=GEO_INC_MAX)`.
  ⚠️⚠️ **Bestands-Spielstände behalten ihre Konstellation** (Entscheidung Simon: dort ging
  es um die Höhe, nicht um die Neigung). `migrateGame` bleibt deshalb unverändert bei der
  reinen Höhen-Ableitung.
* Neue erklärende Meldung beim Aussetzen (Vorbild: `scope2`), die Neigung UND Abhilfe nennt.

### Zielring: Mitte des Bandes statt `incMin`

`buildGoalRings` malte »Schräglage 55°« (Band 45–65°) bei **45°** – ausgerechnet am Rand,
an dem die Prüfung gerade noch anschlägt, obwohl das Label 55° sagt.

```js
const tilt = (g.incMin!==undefined
  ? (g.incMax!==undefined ? (g.incMin+g.incMax)/2 : g.incMin)
  : 0)*Math.PI/180;
```

Nur `incMin` (Polarorbit > 75°) bleibt Mindestwert, nur `incMax` (Synchronbahn) heißt
äquatorial. Gemessene Ringneigung danach: **55,0°**.

### Verifiziert

| Fall | vorher | nachher |
|---|---|---|
| `geo1` bei 0° / 3° | erfüllt | erfüllt (unverändert) |
| `geo1` bei 30° / 60° / **90°** | **erfüllt** | abgelehnt |
| `satIncl` 44 / 45 / 55 / 60 / 65 / 66° | blau/grün/grün/grün/grün/blau | **unverändert** |
| `geoSatCount`, Alt-Save ohne `inc` | zählt | **zählt weiter** |
| `geoSatCount`, neu bei 60° / 90° | zählt | zählt nicht |
| Peilsender ab Äquator-Rampe (0°) | navsat | navsat + »hängt fest über einer Stelle« |
| Peilsender ab LMG (55°) | **navsat** | kein navsat + Erklärung, warum |

Grenzverhalten bei exakt 5° ist reines Float-Rauschen (6,5e-14 Grad) – die Schwelle sitzt
sauber auf 5°.

### Beim Übertragen nach HSP beachten

Der Kern ist: **Inklination gehört ins persistente Inventar**, sonst kann keine Mission,
die aus dem Inventar zählt, sie je prüfen. Wenn HSP dort ebenfalls nur `alt` speichert,
muss das Feld zuerst dazu – und der Alt-Save-Fallback (`inc===undefined` zählt) mit, sonst
verlieren laufende Spielstände ihre fertige GPS-Konstellation.

### NICHT geändert (offene Frage an Simon)

Leibniz **rotiert gar nicht** (`padDir` ist zeitunabhängig): Der Sonnenwinkel über der Rampe
wandert nur um 0,2° je `dayT` und braucht ein ganzes Leibniz-Jahr (9,2e6 s) für einen Umlauf;
Sonnenauf- und -untergang auf der Rampe macht allein die Spieluhr (86 400 s). `GEO_ALT` ist
aber aus `dayT = 14 000 s` abgeleitet – einer Rotationsperiode, die der Planet nicht hat
(sie dreht nur die Wolken). Eine wirklich ortsfeste Bahn bräuchte 196 419 km = **2,3 × SOI**,
ist also unmöglich. Der Missionstext von `geo1` nennt außerdem 14 000 s als »Leibniz-Tag«,
während die Uhr 86 400 s zeigt (Faktor 6,17). Das ist eine Design-Entscheidung, keine
Codezeile – hier bewusst offen gelassen.

---

## 2026-08-17 – Spieluhr läuft jetzt über `dayT`: EINE Tageslänge im ganzen Spiel

`index.html`. Folgebefund aus der Inklinations-Sitzung (Beobachtung Simon: »leibniz ist
tidal locked … auf leibniz selbst geht die sonne aber auf und unter wenn ich auf der rampe
vorspule«). Entscheidung Simon: **billige Variante** – Uhr an `dayT` ziehen, den Planeten
NICHT rotieren lassen.

### Das Problem

Auf demselben Bildschirm standen **zwei verschiedene Tageslängen**:

| Größe | vorher | Quelle |
|---|---|---|
| Spieluhr / Sonnenauf- und -untergang | 86.400 s | fest verdrahtet in `clockStr` + `dayFrac` |
| »Leibniz-Tag« im Missionstext von `geo1` | 14.000 s | `LEIBNIZ.dayT` |
| Wolkendrehung | 14.000 s | fest verdrahtete `14000` in `frame()` |
| Synchronbahn (`GEO_ALT` ≈ 1998 km) | 14.000 s | `LEIBNIZ.dayT` |

Faktor **6,17**. Dazu dauerte ein voller Tag/Nacht-Zyklus bei 1× **24 echte Stunden** – der
Satz »in ≈2000 km Höhe braucht ein Umlauf genau so lange wie ein Leibniz-Tag« war also
nicht nachprüfbar.

### Fix

```js
function dayFracAt(t){
  return ((t/LEIBNIZ.dayT + 8/24) % 1 + 1) % 1;   // Start 08:00
}
```

* `clockStr` und der `dayFrac` in `frame()` gehen beide durch `dayFracAt` – EINE Quelle.
* Die hartkodierte `14000` der Wolkendrehung ist jetzt ebenfalls `LEIBNIZ.dayT`.
* **Zifferblatt bleibt 24-stündig**, eine Leibniz-Stunde ist `dayT/24` = 583 s. »06:00
  Sonnenaufgang, 12:00 Zenit, 18:00 Untergang« bleibt also die vertraute Intuition.
* ⚠️ Anzeige nur noch **hh:mm**: Eine Leibniz-Sekunde wären 0,16 echte Sekunden, die
  Sekundenstelle war ein Flackern. Die Minute springt alle 9,7 s.
* ⚠️ Auf die Minute **runden, nicht abschneiden**: `dayFracAt(0)` ist 0,33333…, mal 1440
  ergibt 479,99999… – abgeschnitten stand beim Start `07:59` statt der versprochenen 08:00,
  und dasselbe an jeder vollen Stunde.

### Verifiziert

| Uhr | Sonnenhöhe über der LMG-Rampe | Richtung | dayLight |
|---|---|---|---|
| 00:00 | −79,8° | – | 0,00 |
| 06:00 | **0,0°** | Ost | 0,12 |
| 08:00 | +29,5° | Ost | 0,96 |
| 12:00 | **+79,8°** | – | 1,00 |
| 18:00 | **0,0°** | West | 0,12 |

Uhr bei t=0 exakt `08:00`, nach genau `dayT` wieder `08:00`, Tag = Synchronumlauf = 14.000 s
(auf die Sekunde). Keine Konsolenfehler.

### Was NICHT mitgezogen wurde

* `fmtDur` bleibt bei **Erd-Tagen à 86.400 s** und 365-Tage-Jahren. Reise- und Wartezeiten
  sind Größenordnungen, die niemand in Leibniz-Tagen im Kopf hat (ein Leibniz-Jahr wären
  657 Leibniz-Tage). ⚠️ Nicht an die Spieluhr koppeln.
* Die Zeitraffer-Stufen der Admin-Cam (`1 Tag/s` = 86.400 s) bleiben ebenfalls Erd-Tage.
* ⚠️⚠️ **Die Physik ist unberührt:** Die Rampen stehen weiter inertial fest (`padDir` ist
  zeitunabhängig), Leibniz rotiert nach wie vor nicht. Ein Satellit auf der Synchronbahn
  steht also weiterhin nicht wirklich über einer Stelle – die Uhr erzählt jetzt nur
  dieselbe Geschichte wie die Missionstexte. Der ehrliche Weg (Rampen mitdrehen lassen)
  wurde verworfen, weil Startfenster, `padStationAngle`, die Droneship-Korridore, `_padLonAt`,
  der Boden-Anker und die Sonnen-Behandlung alle an den festen Rampen hängen.

### Beim Übertragen nach HSP beachten

`SUN_SLEW` begrenzt nur den **Blend** zwischen Uhr-Sonne und echter Sonne, nicht die Uhr-Sonne
selbst – die schnellere Uhr läuft deshalb ungebremst. Falls HSP dort anders gebaut ist, prüfen,
ob die Sonne bei hohem Warp hinterherhinkt.

---

## 2026-08-17 – Zielring: aufsteigender Knoten aus der Startrampe (BUGFIX)

`index.html`, `buildGoalRings`. Bug-Report Simon mit Screenshot (»Schräglage 55°«):
»ich bin von lmg startplatz einfach stur nach osten geflogen. wenn ich das mache, dann
bin ich quasi orthogonal zum gewünschten orbit in blau. hab ich nen denkfehler?«

Nein. **Eine Bahnneigung legt die Bahnebene nicht fest.** Sie sagt nur, wie stark die
Ebene gegen den Äquator kippt – nicht, um WELCHE Achse. Der Ring wurde mit aufsteigendem
Knoten fest auf **+x** gezeichnet, die LMG-Rampe liegt aber bei **36,6° Länge**.

Gemessen, beide mit **identischen 55° Inklination**:

| | Bahnnormale |
|---|---|
| Ost-Start ab LMG | (−0,658 · 0,574 · −0,488) |
| gezeichneter Ring | (0 · 0,574 · 0,819) |
| **Winkel zwischen den Ebenen** | **85,9°** |

Der Ring wurde also völlig korrekt grün (die Prüfung schaut nur auf die Neigung), war als
FLUGZIEL aber unerreichbar: Wer ihn wörtlich nimmt, fliegt einen Ebenenwechsel von ~1700 m/s,
den die Mission gar nicht verlangt. Genau das hat Simon zweimal versucht.

### Fix

Knoten dorthin legen, wo ihn ein Ost-Start von der aktuellen Rampe hinlegt:

```js
const yAx = V3(0,1,0);
const pUp   = this.pad ? padDir(this.pad) : V3(1,0,0);
const pEast = new THREE.Vector3().crossVectors(yAx, pUp).normalize();
const pN    = new THREE.Vector3().crossVectors(pUp, pEast).normalize();  // Bahnnormale Ost-Start
let node    = new THREE.Vector3().crossVectors(yAx, pN);
node = node.lengthSq() > 1e-9 ? node.normalize()
     : V3(pUp.x, 0, pUp.z).normalize();        // äquatoriale Rampe: Knoten über der Rampe
const perp  = new THREE.Vector3().crossVectors(yAx, node).normalize();
const e2    = perp.multiplyScalar(ct).addScaledVector(yAx, st);
// Punkt: node*px + e2*py   (statt V3(px, py*st, -py*ct))
```

⚠️ Für `node = +x` ergibt das **exakt** das frühere `(px, py·sin i, −py·cos i)` – die alte
Geometrie ist der Sonderfall, nicht ein Spezialpfad.
⚠️ Äquatoriale Ziele (Neigung 0 – Station, Synchronbahn) sind unberührt: Ein Kreis in der
Äquatorebene ist derselbe Kreis, egal wo sein Knoten sitzt.
⚠️ Der Knoten muss aus `padDir(this.pad)` kommen, NICHT aus `this.padUpV` – `buildGoalRings`
läuft in `start()` rund 20 Zeilen VOR dem Setzen der Pad-Vektoren.

### Verifiziert

| Rampe → Mission | Winkel Ring ↔ erreichbare Ost-Bahn |
|---|---|
| **LMG → satIncl (der gemeldete Fall)** | 85,9° → **0,0°** |
| LMG → polar1 | 20° (ehrlich: dort fehlt wirklich Bahnneigung) |
| Polarstation → polar1 | 11° |
| Äquator → dock1 / geo1 | 0,0° |

Kompletter Flug ab LMG, stur nach Osten, in derselben Ebene zirkularisiert:
Inklination 55°, Bahn 140 × 140 km, **Ring GRÜN, 0,00° zwischen Bahn und Ring**.

Regression unverändert: satIncl-Band 44/45/55/60/65/66 → blau/grün/grün/grün/grün/blau ·
geo1 0°/3° grün, 30°/90° blau · Ringradien satIncl 120×120, geo1 1998×1998,
**satEllip 150×1600** (Ellipse erhalten), dock1 100×100 · `geoSatCount` 2 von 3 ·
Uhr 08:00 → nach einem Tag 08:00. Keine Konsolenfehler.

### Beim Übertragen nach HSP beachten

Falls HSP die Rampen NICHT inertial fest hat, wandert der aufsteigende Knoten einer
Ost-Bahn mit der Zeit – dann muss der Ring entweder pro Frame nachgeführt oder auf den
Knoten ZUM STARTZEITPUNKT gelegt werden.

---

## 2026-09-06 – Technik-Messung: FPS-Anzeige [F2] und Leistungsbericht [F4] (NEU)

Alles in `index.html`, Modul **`Perf`** (rund 480 Zeilen, direkt vor `VAB.init()`)
plus ein HTML-Block (Overlay `#perfHud` + Bericht-Fenster `#perfModal`), eine
Optionen-Karte und eine KEYMAP-Gruppe.

**Anlass** (Wunsch Simon, Live-Testwoche an den Schulrechnern): »Die ersten Versuche
waren recht flüssig, aber da geht noch mehr.« Für eine Optimierung fehlten schlicht die
Daten – welche Situation langsam ist, ob Prozessor oder Grafikkarte bremst, und was die
Ruckler auslöst.

### Was es kann

- **[F2]** schaltet die Anzeige durch: **aus → FPS-Zeile oben Mitte → ausführliches
  Panel oben links** (Rechenzeit je Teilbereich, Zeichenaufrufe, Dreiecke, Texturen,
  Geometrien, Grafikstufe, Auflösung, Heap, Situation, Verlaufskurve der letzten
  250 Bilder mit Marken bei 16,7 und 33,3 ms).
- **[F4]** startet und beendet eine **Aufzeichnung**; am Ende erscheint eine
  Zusammenfassung samt Tabelle je Situation, dazu eine JSON-Datei zum Weitergeben.
  **[⇧F4]** öffnet den letzten Bericht erneut (er liegt auch in
  `localStorage["lmgPerfLast"]`, falls das Fenster versehentlich geschlossen wird).
- Dieselben Schalter stehen in den **⚙️ Optionen** – auf Notebooks liegen die F-Tasten
  oft hinter der Fn-Taste, dort wäre das Werkzeug sonst unerreichbar.

### Entwurfsentscheidungen (die beim Übertragen wichtig sind)

1. **⚠️⚠️ KEINE Messpunkte im Spielcode.** Gemessen wird über Wrapper, die sich beim
   Einschalten um die vorhandenen Methoden legen (`Perf.wrap`, `Perf.patch`). Solange
   nichts läuft, ist der Zusatzaufwand ein `if(!Perf.on)` je Aufruf. Fest verdrahtete
   Messpunkte veralten und laufen mit dem gemessenen Code auseinander – so kann das
   nicht passieren. Gemessen werden `Flight.frame` (Gesamt-CPU), `step` (Physik),
   `renderScene`, `renderNavball`/`drawNavball`, `drawHUD`, `drawLensflare`, `drawCrew`,
   `predict`, `updateBoosterCam`, `VAB.frame`, `PartIcons.frame`, `AdminCam.frame`,
   `CFD.frame` und – nachträglich, weil sie erst im Flug entsteht –
   `Flight.planetChunks.update` (`patchLate`).
2. **⚠️ Die Bildrate misst ein EIGENER `requestAnimationFrame`**, kein Haken in
   `Flight.frame`/`VAB.frame`: Nur so wird auf JEDEM Bildschirm gemessen und auch dort,
   wo das Spiel gerade nichts zeichnet – ein stehendes Bild ist beim Suchen nach
   Hängern die interessanteste Messung überhaupt.
3. **⚠️⚠️ Perzentile über ein HISTOGRAMM** (540 Klassen, 0,25 ms fein bis 60 ms, dann
   1 ms bis 300 ms), nicht über eine Liste aller Bildzeiten: Eine Doppelstunde sind
   200 000 Bilder. Speicherbedarf konstant, Bericht klein (gemessen **7 KB** für
   655 Bilder über 103 s). Verifiziert gegen eine unabhängige Sortierung derselben
   600 Werte: Median 18,5 gegen 18,4 · p95 18,5 gegen 18,4 · p99 120,0 gegen 120,0
   (Abweichung = halbe Klassenbreite, wie erwartet).
4. **⚠️⚠️ `cpuAnteil` ist die wichtigste Zahl im Bericht.** Anteil der Bilder, in denen
   die JS-Zeit über 70 % der Bildzeit lag. Hoch = prozessorgebunden (⇒ Draw-Calls, DOM,
   Physik angehen), niedrig = Grafikkarte oder 60-Hz-Takt (⇒ Auflösung, Füllrate,
   Shader). Ohne diese Unterscheidung optimiert man die falsche Hälfte.
5. **⚠️ `renderer.info.autoReset = false`** solange gemessen wird, mit eigenem `reset()`
   am Bildende. Sonst zählt `info` nur den LETZTEN `render()`-Aufruf – bei Bloom sind
   das sieben Pässe plus Navball plus Booster-PiP. Beim Ausschalten zurückgestellt.
6. **⚠️ Bildabstände über 700 ms werden als »Unterbrechung« gezählt und aus der
   Statistik genommen** (Tabwechsel, Alt-Tab, offenes Menü). Als Ruckler gezählt wären
   sie eine glatte Lüge.
7. **⚠️ `recT()` läuft über `performance.now()`, nicht über die Zeit des letzten
   Bildes.** Ereignisse werden auch zwischen zwei Bildern ausgelöst; im Test standen
   sonst NEGATIVE Zeitstempel im Bericht (Tab im Hintergrund, Bildschleife angehalten).
8. **⚠️ Die Situation wird nur alle 500 ms neu bestimmt** (`context()`): Halle · Rampe ·
   bodennah · Atmosphäre · Orbit · Karte · EVA · Rover · gelandet · Fotomodus ·
   Admin-Cam · Windkanal, jeweils mit Körper (»bei Monti«) und Zusatz
   »+Booster-Cam«. Das kostet nichts und trennt die Abschnitte sauber.
9. **⚠️ Seltene, teure Aktionen werden als EREIGNIS gebucht** und dem Ruckler
   zugeordnet, in dessen Bild sie liefen: Flugstart, Boden verankern, Rakete neu,
   Stufe, Bäume setzen, Zielringe, Umgebungskarte, Objekte im All, Halle-Neubau. Ohne
   diese Zuordnung steht im Bericht nur »400-ms-Hänger« und niemand weiß, woher.

### Inhalt des Berichts (JSON)

`system` (GPU-Name über `WEBGL_debug_renderer_info`, Kerne, Speicher, Bildschirm,
Fenster, Zeichenfläche, dpr, Browser, Protokoll, Heap) · `einstellungen` (Grafikstufe
und alle Regler dahinter) · `spielstand` · `gesamt` und `abschnitte` je Situation
(fps Median und 1 %-Tief, ms-Perzentile, cpuMittel, cpuAnteil, Draw-Calls, Dreiecke,
Phasen in ms) · `spitzen` (bis 120 Ruckler einzeln, mit Phasen und auslösender Aktion) ·
`ereignisse` · `verlauf` (eine Zeile je Sekunde: fps, ms, CPU, Draw-Calls, Dreiecke,
Texturen, Geometrien, Heap, Situation – daran sieht man Einbrüche über die ZEIT, also
Überhitzung, wachsende Szene oder volllaufenden Speicher).

### Verifiziert

Tastenzyklus 2→0→1→2→0 · Aufzeichnung starten/stoppen/erneut öffnen · Escape schließt ·
Situationserkennung Halle/Menü/Rampe/bodennah/Karte/Fotomodus je korrekt · Panel
verschwindet im Fotomodus (es hängt am `<body>`, die CSS-Regel `#flight.photo > *`
erfasst es nicht) · Modus überlebt den Neustart (localStorage) · Download über
`data:`-URL bei `file://` und Blob über den Webserver (dieselbe Regel wie bei
`savePhoto`) · GPU korrekt erkannt (»ANGLE (AMD, AMD Radeon RX 5700 XT …, D3D11)«) ·
JSON 7 KB · keine Konsolenfehler · Spiel mit ausgeschalteter Anzeige unverändert.

**Erste Messung nebenbei** (Mittel, 649×1068 @dpr 1,4, RX 5700 XT, an der Rampe):
Render 2,0 ms · HUD 0,5 ms · Physik 0,1 ms · Navball 0,2 ms · **Kachelkugel 9,5 ms in
einem Bild** (`chunkMs` steht auf 3,5 – das Backbudget wird also deutlich gerissen,
sobald viele Kacheln gleichzeitig fällig sind). 289 Draw-Calls, 456k Dreiecke.

### Beim Übertragen nach HSP beachten

Reines Werkzeug, keine Spielmechanik – die Logik ist 1:1 übertragbar. Zu übersetzen
sind die Oberflächentexte (Overlay, Bericht-Fenster, Optionen-Karte, KEYMAP) und die
Feldnamen im JSON, falls der Bericht englisch sein soll. Die gemessenen Methodennamen
in `Perf.patch` müssen auf die HSP-Namen gezogen werden; `wrap` prüft mit
`typeof obj[name] !== "function"` und überspringt still, was es nicht gibt – ein
vergessener Name fällt also nur dadurch auf, dass die Phase im Bericht 0 bleibt.

---

## 2026-09-08 – Bildrate auf Schulrechnern: Renderskala-Regler + schnellere Küstensuche

Alles in `index.html`. Grundlage sind drei Messläufe von Simon (Schul-PC auf »Mittel«
und »Niedrig«, Laptop auf »Niedrig«), nicht ein Bug-Report: »ist schon etwas ruckelig«.

### Befund aus den Messdaten (gilt für HSP unverändert)

| | Schul-PC »Mittel« | Schul-PC »Niedrig« | Laptop »Niedrig« |
|---|---|---|---|
| Grafik | Intel UHD 630 | Intel UHD 630 | Intel HD Graphics |
| Auflösung | 1912×948 (dpr 1) | 1912×948 (dpr 1) | 1536×684 (dpr 1) |
| fps Median | 29,4 | 30,5 | **38,5** |
| fps schlechteste 1 % | 8,8 | 8,6 | 16,7 |
| Skriptzeit je Bild | 8,22 ms | 7,55 ms | 14,89 ms |
| prozessorgebundene Bilder | 1 % | 5 % | 27 % |

Zwei Schlüsse, beide für HSP relevant:

1. **Die Grafikstufe war auf einem dpr-1-Schirm fast wirkungslos** – »Mittel« gegen
   »Niedrig« sind vier Prozent, obwohl Schatten aus, Bäume 260→110 und eine
   Kachelstufe weniger. Grund: `gfxPixelRatio()` deckelt mit
   `Math.min(devicePixelRatio, q.dpr)`, und bei devicePixelRatio 1 ist das auf jeder
   Stufe 1. Der teuerste Regler des Spiels war dort gar nicht angeschlossen.
2. **Es klemmt die Füllrate, nicht der Prozessor.** 7,5–8,2 ms Skript bei 33–34 ms
   Bildzeit ⇒ rund 25 ms in der Grafikkarte. Der Gegenbeweis steht in derselben
   Tabelle: Der Laptop hat die schwächere Grafik, den langsameren Browser und die
   doppelte Skriptzeit – und liegt trotzdem 8 fps vorn, bei 1,05 statt 1,81 Megapixeln.

### 1. Neuer Regler »🔎 Auflösung« (`Settings.res`)

Prozent-Regler 50–100 %, Standard 100, **eigener Regler wie das Kamerawackeln** – nicht
Teil der Grafikstufe (jeder Rechner der AG hat einen anderen Schirm, und die übrigen
Stufen-Schrauben soll dabei niemand mit aufgeben müssen).

```js
// Settings: res:1, in load()/save() mit, dazu
setRes(v){ this.res = Math.max(0.5, Math.min(1, v)); this.save();
           applyGraphics(); renderOptions(); },

function gfxPixelRatio(){
  return Math.min(window.devicePixelRatio || 1, Settings.q.dpr) * (Settings.res || 1);
}
```

Dazu ein `<input type="range" min="50" max="100" step="5">` in der Grafik-Karte des
Optionen-Screens plus eine Notiz, die die tatsächliche Pixelzahl nennt (»1434 × 711
statt 1912 × 948 – das sind 44 % weniger Arbeit für die Grafikkarte«); »75 %« allein
sagt niemandem etwas.

**Wirkung gemessen** (Bodenszene an der Küste, 1912×948, Median aus 3×12 Bildern,
interleaved A/B mit `gl.readPixels`-Sync – `gl.finish()` taugt dafür nicht):
**100 % → 13,4 ms · 75 % → 8,4 ms (−37 %) · 50 % → 5,0 ms (−63 %)** reine Renderzeit.
Mittlere Bildhelligkeit in allen drei Fällen identisch 31,0 von 255.

**Kein zusätzliches Resize nötig:** Beide Bildschleifen rufen in jedem Bild
`setSize(w, h, false)`, das rechnet mit dem gerade gesetzten Pixelverhältnis. Die
CSS-Größe bleibt bei 100 %, der kleinere Puffer wird hochskaliert. `Bloom.ensure` liest
`renderer.getPixelRatio()` selbst und zieht mit.

### 2. ⚠️ Pflicht-Beifang: `setViewUniforms` muss die Skala kennen

Der dort gesetzte Wert `2·tan(fov/2)/h` ist der **Winkel, den ein Pixel abdeckt** – die
Grundlage des Wellen- und Detail-LOD (»Anti-Flimmer-Regeln«). `h` kommt in CSS-Pixeln
herein; bei halber Renderskala deckt ein Pixel aber den doppelten Winkel ab.
Ungerechnet blendet das LOD zu wenig aus und holt genau das Specular-Moiré zurück,
gegen das die Regeln gebaut sind.

```js
const hp = Math.max(1, h * (Settings.res || 1));   // statt Math.max(1, h)
P.uPx.value            = 2*Math.tan(cam.fov*Math.PI/360)/hp;
this.oceanU.uPixel.value = 2*Math.tan(cam.fov*Math.PI/360)/hp;
```

⚠️ **Bewusst nur die Renderskala, nicht `gfxPixelRatio()`.** Auf einem HiDPI-Schirm
überschätzt die Formel den Fußabdruck seit jeher (dpr 1,75 ⇒ Faktor 1,75 zu grob), und
das Meer ist auf diese vorsichtige Seite hin abgestimmt. So bleibt bei res = 1 alles
bitgleich. Verifiziert: `uPixel` 0,001098 → 0,001464 → 0,002196 bei 100/75/50 %, also
exakt ∝ 1/Skala.

### 3. Küstentabelle: enges Suchfenster vorschalten (`SHORE_NEAR` = 600)

**Symptom:** »Boden verankern« ist der teuerste Einzel-Ruckler im Spiel – gemessen
141 und 151 ms (Schul-PC), 172 und 154 ms (Laptop), jeweils zweimal pro Flug im
Abstieg. Das ist ein Standbild von fünf bis zehn Bildern.

**Ursache:** `buildShoreTable` sucht die Wasserkante für 1024 Zeilen und tastet dafür
je Zeile ±3 km in 60-m-Schritten ab – 100 Stützstellen, plus je 20 Bisektionsschritte.
Gemessen 121 (LMG) / 165 (Äquator) / 215 (Polarstation) `landH`-Aufrufe je Zeile, und
`landH` ist mit 12 Oktaven der teuerste Ausdruck der Datei. Bezahlt wurde das für
nichts: `guess` ist die Wasserkante der Nachbarzeile (82 m weiter), und weiter als
`SLEW` = 300 m darf die Küste je Zeile ohnehin nicht wandern. Gemessen springt sie im
Median 30–48 m und in 100 % der Zeilen aller drei Rampen unter 480 m.

**Fix:** eine vierte, ENGE Stufe vor der Kaskade in `findShore`:

```js
const SHORE_NEAR = 600;   // neben SHORE_N
/* [Fensterbreite, Schrittweite, GITTER-Weite] */
for(const [span, step, grid] of [[SHORE_NEAR, 60, 3000], [3000, 60, 3000],
                                 [12000, 150, 12000], [E_MAX-E_MIN, 250, E_MAX-E_MIN]]){
  const a0 = Math.max(E_MIN, guess-grid);            // Nullpunkt des Rasters
  const lo = Math.max(E_MIN, guess-span-step), hi = Math.min(E_MAX, guess+span+step);
  let a = a0 + Math.max(0, Math.ceil((lo-a0)/step))*step;
  const b = Math.min(Math.min(E_MAX, guess+grid), hi);
  let best = null, prev = H(a,n), pe = a;
  for(let e=a+step; e<=b; e+=step){ /* unverändert */ }
  if(best !== null) return best;
}
```

⚠️⚠️ **Die dritte Spalte (`grid`) ist der Kern und darf nicht wegfallen.** Die Vorstufe
rastert nicht ab ihrem eigenen Fensteranfang, sondern auf demselben 60-m-Raster wie die
Stufe darunter (Nullpunkt `guess − 3000`). Sie prüft damit eine Teilmenge genau der
Paare, die die weite Stufe auch prüfen würde. Ein eigener Fensteranfang hätte das Raster
verschoben – und dann wird eine schmale Landzunge zwischen zwei Stützstellen mal
getroffen und mal verfehlt; aus solchen Wackelkontakten entstehen die Zacken, gegen die
die »nächstgelegene Nullstelle«-Regel überhaupt gebaut wurde. Die Aufweitung um je einen
Schritt (`-span-step` / `+span+step`) fängt Übergänge, die näher als SHORE_NEAR liegen,
aber in einem Paar knapp außerhalb stecken.

**Verifiziert gegen die alte Fassung** (3 Rampen + 6 zufällige Küstenanker): Tabelle
Scheitel für Scheitel identisch, **maximale Abweichung 0,000 m** in Ufer- und
Strandlinie. Zeit (Median aus 3 Läufen): LMG **19,5 → 7,6 ms** · Äquator 26,5 → 16,8 ·
Polar 33,6 → 27,3 · über 8 Anker **223,2 → 158,1 ms**.

⚠️ **600 ist gemessen:** dieselbe Summe mit 1200 → 179,8 ms, mit 2000 → 207,6 ms. Ein
weiteres Fenster fängt mehr Zeilen ab, kostet aber jede einzelne mehr.

⚠️ **Ehrliche Grenze:** Wo die Küste stark schräg verläuft, hinkt `guess` an der
SLEW-Grenze hinterher, der Treffer liegt außerhalb des engen Fensters und die weite
Stufe läuft zusätzlich (ein Anker: 46,7 → 46,0 ms, also nichts gewonnen und nichts
verloren). Der Ruckler ist damit **kleiner, aber nicht weg** – überschlagen auf dem
Schul-PC 141 → rund 100 ms. Wer ihn ganz loswerden will, muss an den 1024 Zeilen
ansetzen (Auflösung an die Flughöhe koppeln) oder den Bau über mehrere Bilder verteilen
und die alte Tabelle so lange stehen lassen; beides ist ein echter Umbau.

### Regression geprüft

Alle 15 Tutorial-Stacks bauen fehlerfrei (`vesselFrom` + `capError`), Aufstieg mit
Gravity Turn ohne Ausnahmen, `reanchorGround` an allen drei Rampen liefert weiterhin
`mode:"coast"`, Renderskala überlebt einen Neustart (`lmgSettings`), Optionen-Screen
ohne Fehler.

---

## 2026-09-10 – ⛶ Vollbildmodus

Wunsch Simon: »füg mal bitte einen Vollbildmodus hinzu der aktivierbar ist«.
Alles in `index.html`, rein additiv – kein bestehendes Verhalten geändert.

### Was es tut

Drei Wege in den Vollbildmodus, alle auf denselben Schalter:

1. Knopf **⛶ Vollbild** im Hauptmenü, oben **links** (oben rechts sitzt schon die Musik).
2. Eigene Karte **⛶ Vollbild** in den ⚙️ Optionen – damit auch **mitten im Flug**
   erreichbar (über den ⚙️-Knopf) und aus der Montagehalle heraus.
3. Taste **[F11]**.

### Neues Modul `Fullscreen` (direkt nach `Settings.load()`)

```js
const Fullscreen = {
  el(){ return document.fullscreenElement || document.webkitFullscreenElement || null; },
  on(){ return !!this.el(); },
  supported(){ … requestFullscreen || webkitRequestFullscreen, document.fullscreenEnabled },
  _leftAt: -1e9,
  justLeft(){ return performance.now() - this._leftAt < 350; },
  toggle(){ … }, fail(msg){ … }, sync(){ … }, init(){ … }
};
Fullscreen.init();
```

### Die Entscheidungen, die beim Übertragen zählen

⚠️⚠️ **Vollbild geht auf `document.documentElement`, NICHT auf `#flight3d`.**
HUD, Navball, Booster-PiP und der Lens-Flare-Canvas sind eigene DOM-Elemente NEBEN dem
3D-Canvas – mit dem Canvas allein wäre der halbe Bildschirm schwarz und sämtliche
Anzeigen weg. Nebeneffekt und erwünscht: Es wirkt auf **jedem** Bildschirm gleich
(Menü, Halle, Flug, Karte, Admin-Cam, Windkanal).

⚠️⚠️ **Kein Eintrag in `lmgSettings`, und das ist Absicht.** Ein Browser lässt Vollbild
ausschließlich aus einer echten Nutzergeste heraus zu. Ein gespeichertes »war letztes
Mal an« ließe sich beim Laden gar nicht wiederherstellen: Der Aufruf würde still
abgelehnt und der Knopf zeigte einen Zustand, den es nicht gibt.

⚠️⚠️ **[F11] wird ABGEFANGEN** (`e.preventDefault()`), das Spiel schaltet selbst. Grund
ist der Zustand, nicht die Optik: Das Browser-eigene Vollbild aus [F11] setzt
`document.fullscreenElement` **nicht** und meldet auch kein `fullscreenchange` – der
Knopf im Menü zeigte danach »⛶ Vollbild«, obwohl längst eines läuft.
⚠️ Verhindern lässt sich [F11] nicht überall (manche Browser/Betriebssysteme greifen
sie vorher ab). Das ist der freundliche Fehlerfall: Dann macht eben der Browser das
Vollbild, und das Spiel füllt den Schirm trotzdem – nur die Knopfbeschriftung hinkt.

⚠️⚠️ **`justLeft()` schützt [Esc].** Mit [Esc] verlässt der Browser das Vollbild selbst,
und **je nach Browser kommt dieselbe Taste zusätzlich im Spiel an** (Firefox liefert sie
aus, Chrome schluckt sie). Ohne Sperre pausiert also auf dem einen Rechner das Spiel,
wenn man nur das Vollbild beenden wollte, und auf dem anderen nicht – ein Unterschied,
den in der AG niemand erklären kann. Zwei Stellen im keydown-Handler von `Flight.init`
haben deshalb den Zusatz `&& !Fullscreen.justLeft()`:

```js
if(e.key==="Escape" && !Fullscreen.justLeft()){ this.paused = !this.paused; … }
// und im Fotomodus-Zweig:
else if(e.key==="Escape" && !Fullscreen.justLeft()) this.togglePhoto();
```

Das Fenster ist 350 ms, gesetzt im `fullscreenchange`-Zuhörer, sobald `on()` false wird.

⚠️ **`requestFullscreen()` liefert ein Promise, das WIRKLICH ablehnen kann** – ohne
Nutzergeste, in einem `<iframe>` ohne `allowfullscreen` oder wenn die Erlaubnis in den
Browsereinstellungen fehlt. Ohne `catch` bliebe davon nur ein roter Konsolenfehler
übrig, den in der AG niemand sieht. `fail()` schreibt die Meldung stattdessen in die
Optionen-Karte und – wenn der Flug-Bildschirm aktiv ist – zusätzlich per
`Flight.showMsg` auf den Schirm.

⚠️ **Safari braucht die Prefixe** (`webkitRequestFullscreen` / `webkitExitFullscreen` /
`webkitfullscreenchange`), Mac wie iPad. Ist gar nichts davon da, sperrt `sync()` alle
Knöpfe (`disabled`) und die Notiz sagt im Klartext, dass dieser Browser kein Vollbild
kann – statt eines Knopfs, der einfach nichts tut.

⚠️ **Beschriftung nur über `fullscreenchange` nachziehen**, nie im Klick-Handler: Nur so
stimmt sie auch, wenn der Nutzer per [Esc] oder über den Browser-Hinweis
(»Zum Beenden Esc drücken«) aussteigt. `renderOptions()` ruft `Fullscreen.sync()`
zusätzlich am Anfang auf, damit die Karte beim Öffnen der Optionen stimmt.

⚠️ **KEIN Knopf in der Werkzeugleiste der Montagehalle.** `#vabTop` braucht bei 1280 px
schon 853 von 858 px und bricht mit einem weiteren Knopf zweizeilig um (s. »Layout« in
CLAUDE.md). Von der Halle aus führt das ⚙️ in die Optionen, und dort steht der Schalter.
`sync()` bedient deshalb nur `fullBtn` (Menü) und `optFullBtn` (Optionen).

### Kein Resize nötig

Der Zeichenpuffer folgt von selbst: VAB, Flug und Admin-Cam rufen in **jedem** Bild
`setSize(w, h, false)` mit der aktuellen Elementgröße – dieselbe Eigenschaft, die schon
die Renderskala trägt. Der Windkanal hat als einziger einen eigenen `resize`-Zuhörer,
und `fullscreenchange` löst ohnehin ein Fenster-`resize` aus.

### Text in der Tastenbelegung

Neuer Eintrag in `KEYMAP`, Gruppe »Ansicht«, direkt vor `⇧ F`:

```js
["F11", "<b>⛶ Vollbild</b> ein/aus – das Spiel füllt den ganzen Bildschirm. "+
        "Beenden mit [F11] oder [Esc]. Derselbe Schalter steht im Hauptmenü "+
        "und in den ⚙️ Optionen"],
```

⚠️ Der Kommentar über dem Tastenzuhörer von `Perf` behauptete, F11 gehöre dem Browser
(»F1 Hilfe, F3 Suchen, … F11 Vollbild, F12 Entwicklerwerkzeuge«) – dort ist F11 jetzt
aus der Liste genommen und auf `Fullscreen` verwiesen. F2/F4 bleiben unberührt.

### Hinweis in der Optionen-Karte

Die Karte sagt ausdrücklich, dass mehr Bildfläche **mehr zu rechnende Bildpunkte**
bedeutet, und verweist auf den Regler 🔎 Auflösung als Ausgleich: 75 % im Vollbild sind
immer noch ein größeres und schärferes Bild als 100 % im Fenster. Genau der Zusammenhang
ist auf den Schulrechnern die Falle – das Vollbild ist dort ein spürbarer
Füllraten-Aufschlag (s. Renderskala-Messung vom 8.9.2026).

### Verifiziert

Skript parst (`node --check` über den gesamten Inline-Block), Seite lädt ohne
Konsolenfehler, `Fullscreen.supported()` true. [F11] erreicht `toggle()` (Zähler im
Zuhörer). `sync()` im Zustand »an« → beide Knöpfe »⛶ Vollbild aus«, Optionen-Knopf mit
Klasse `on`, Notiz »Vollbild läuft …«; im Zustand »aus« → »⛶ Vollbild« / »Gerade im
Fenster.«. `justLeft()` true bei 0 ms, false bei 400 ms. `renderOptions()` läuft
fehlerfrei. Klick auf den Menüknopf ruft `toggle()` (Sonde im Klick-Pfad).

⚠️ **Ehrliche Grenze der Prüfung:** Der Browser-Bereich der Entwicklungsumgebung
präsentiert kein echtes Vollbild – die Anfrage bleibt dort unbeantwortet liegen
(`document.fullscreenElement` bleibt null, kein Fehler). Das eigentliche
Umschalten muss deshalb einmal in einem normalen Browserfenster gegengeprüft werden.

---

## 2026-09-17 – Startbudget 3500 → 13500 (Wunsch Simon)

Alles in `index.html`.

**Anlass (kein Bug, eine Praxiserfahrung):** »Ich hab ziemlich unterschätzt, wie
explosionsanfällig die Raketen bei Sechstklässlern sind.« Das Geld-Balancing war
darauf ausgelegt, dass eine gelandete Rakete voll erstattet wird – ein Crash ist
aber Totalverlust (`settleCrewAndAssets` erstattet nur den heil gelandeten
Reststack). Mit 3500 🪙 war nach zwei bis drei missglückten Starts Schluss, und
wer pleite ist, kann nicht mehr üben – genau das Üben ist aber der Sinn.

### Die Zahlen

Zwei neue Konstanten direkt über `newGame()`, die EINE Quelle für alles:

```js
const START_FUNDS = 13500;   // frische Karriere
const START_BONUS = 10000;   // Differenz zum alten Wert, einmalig für Alt-Saves
```

Angefasste Stellen: `newGame()` (`funds: START_FUNDS`, dazu neu `fundsBoost:true`),
`migrateGame()` (Notwert `START_FUNDS` statt 3500 + die Gutschrift), der
Balancing-Kommentar über `PART_COSTS` und der Intro-Text von Flugleiterin Lotte
(»Dein Startbudget: 🪙 13500«).

### Einmalige Gutschrift für laufende Spielstände

```js
if(Game.fundsBoost !== true){
  Game.funds += START_BONUS; Game.fundsBoost = true; autoSave();
}
```

Wer vor der Anhebung angefangen hat, bekommt die 10.000 obendrauf – sonst stünde
ein laufender Spielstand schlechter da als jede frisch angelegte Karriere.

⚠️⚠️ **Das Flag muss an BEIDEN Ladestellen ausdrücklich aus der Datei übernommen
werden**, sonst kommt die Gutschrift NIE an:

```js
Game = Object.assign(newGame(), d);
Game.fundsBoost = d.fundsBoost === true;
```

Grund: Beide Ladewege (Autosave aus dem localStorage und `UI.loadGame` aus der
JSON-Datei) mischen den Spielstand per `Object.assign(newGame(), d)` auf ein
frisches Spiel. Ein Feld, das der ALTE Spielstand gar nicht kennt, wird dabei
nicht überschrieben – `fundsBoost` behielte also das `true` aus `newGame()`, und
`migrateGame` hielte den Alt-Save für längst migriert. Wer in HSP eine ähnliche
Migration baut, tritt in dieselbe Falle, sobald der Marker auch im frischen
Spiel gesetzt ist.

⚠️ **`autoSave()` direkt nach der Gutschrift** ist ebenfalls Pflicht: Ohne das
steht das Flag nur im Arbeitsspeicher, und wer die Seite neu lädt, bevor
irgendetwas anderes gespeichert hat, bekommt die 10.000 bei JEDEM Laden noch
einmal (gemessen: 2140 → 12140 → 22140 → …). Ein frisches Spiel kommt an dieser
Stelle nie vorbei (`newGame` setzt das Flag), es entsteht also auch kein
Spielstand, wo vorher keiner war.

### Verifiziert

| Fall | Ergebnis |
|---|---|
| frische Karriere | 🪙 **13500**, `fundsBoost:true`, Intro nennt 13500 |
| Alt-Autosave mit 2140 🪙 | → **12140**, sofort im localStorage |
| derselbe Save, 2 weitere Reloads | bleibt **12140** (keine Doppel-Gutschrift) |
| alte JSON-Datei mit 900 🪙 (`UI.loadGame`) | → **10900** |
| dieselbe Datei zweimal geladen | bleibt **10900** |
| neue JSON-Datei mit Flag, 12345 🪙 | unverändert **12345** |
| `resetProgress()` / `newGame()` | 🪙 **13500** |

Keine Konsolenfehler.

---

## 🪙 Startbudget nochmal +10.000: 13500 → 23500 (Dezember 2026)

**Anlass:** wie oben – die Schüler*innen gehen in der Karriere immer noch zu schnell
pleite (Wunsch Simon). Frische Karriere UND geladene Spielstände bekommen 10.000 mehr.

### Umbau: Bool-Flag → Stufenzähler

Das Bool `fundsBoost` reicht für eine zweite Anhebung nicht (Saves mit `true` haben
die erste schon, aber nicht die zweite). Ersetzt durch:

```js
const START_FUNDS = 23500;
const FUNDS_BOOSTS = [10000, 10000];   // Differenzen der Anhebungen, in Reihenfolge
function fundsLevelOf(d){              // alte Saves: Bool fundsBoost = Stufe 1
  if(typeof d.fundsLevel === "number") return d.fundsLevel;
  return d.fundsBoost === true ? 1 : 0;
}
// newGame():  fundsLevel: FUNDS_BOOSTS.length   (statt fundsBoost:true)
// migrateGame():
if(!(Game.fundsLevel >= FUNDS_BOOSTS.length)){
  let lvl = Math.max(0, Game.fundsLevel|0);
  while(lvl < FUNDS_BOOSTS.length) Game.funds += FUNDS_BOOSTS[lvl++];
  Game.fundsLevel = lvl; delete Game.fundsBoost; autoSave();
}
// beide Ladestellen:  Game.fundsLevel = fundsLevelOf(d);
```

Die Falle von oben gilt unverändert (Stufe ausdrücklich aus der Datei übernehmen,
sonst behält `Object.assign(newGame(), d)` den Höchstwert und nichts wird
gutgeschrieben; `autoSave()` direkt danach). Der Intro-Text von Lotte liest die Zahl
jetzt aus `${START_FUNDS}` statt sie hart zu nennen. Für HSP (Stand 7.8.2026 =
3500 🪙, kein Flag): Ein Save ohne Marker bekommt hier beide Stufen = +20.000.

### Verifiziert

| Fall | Ergebnis |
|---|---|
| frische Karriere | 🪙 **23500**, `fundsLevel:2`, Intro nennt 23500 |
| Save ohne Flag, 2140 🪙 | → **22140**, erneutes Laden bleibt 22140 |
| Save mit `fundsBoost:true`, 2140 🪙 | → **12140**, erneutes Laden bleibt 12140 |
| Save mit `fundsLevel:2`, 2140 🪙 | unverändert **2140** |

Keine Konsolenfehler.

---

## 💾 Gesamten Spielstand auch aus dem Hangar sichern (Dezember 2026)

**Anlass (Wunsch Simon):** Im 📂-Hangar-Modal sicherte »⬇ Als Datei sichern« nur die
Bauplaene; wer in der Halle sitzt, sucht dort aber auch den ganzen Spielstand.
Neue Zeile über »Schließen«, außerhalb von `#hangarFiles` (also in beiden Reitern
sichtbar):

```html
<button class="btn orange" style="flex:1" onclick="UI.saveGame()">💾 Gesamten Spielstand sichern</button>
```

Keine neue Logik – exakt dieselbe Funktion wie der Knopf im Hauptmenü (Fortschritt +
Hangar-Raketen in einer Datei, mit der Rückmeldung, was drinsteckt). Verifiziert:
Download `lmg-space-program-spielstand.json`, Rückmeldung erscheint, keine Fehler.

---

## 🛰️ Satellit »Lorenz« schon mit »Überleben & Forschung« (Dezember 2026)

**Wunsch Simon:** Der Allzweck-Satellit (`satStd`) soll früher im Tech-Baum kommen.
Änderung: `PARTS.satStd.tech` von `"payload"` (Satellitentechnik, 45 🧪, braucht
Flüssigtriebwerke II) auf `"surv"` (Überleben & Forschung, 18 🧪, braucht nur
`basic`). Beschreibung von `surv` endet jetzt mit »Und dein erster Satellit: »Lorenz«!«.

Begründung: »Lorenz« ist die Antwort auf die Mission »Erster Satellit« (`sat1`) und
ist ein Komplettteil mit eigener Batterie, Solarflügeln und Antenne, braucht also
nichts aus `payload`. Spezial-Satelliten (Wetter, Kommerz, Navi …) bleiben, wo sie sind.
Verifiziert: mit `unlocked = [start, basic, surv]` ist `satStd` freigeschaltet.

---

## 🛰️ Sondenbus »Teller« ebenfalls mit »Überleben & Forschung« (Dezember 2026)

**Wunsch Simon:** Folgeänderung zum »Lorenz«-Eintrag oben. Der Satellit war früh
freigeschaltet, aber der Sondenbus, auf den man ihn an der Rakete setzt, hing noch an
`payload`. Änderung: `PARTS.probeS.tech` von `"payload"` auf `"surv"`; `surv`-Beschreibung
nennt jetzt »Lorenz« samt Sondenbus »Teller« als Träger. Sondenkern `probe`, Batterie,
Buchten und Fairing bleiben bei `payload`.
