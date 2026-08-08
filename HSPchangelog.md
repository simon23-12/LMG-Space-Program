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
