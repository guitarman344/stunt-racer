# Saltapista

**🇮🇹 Italiano** · [🇬🇧 English](#english)

> ⚠️ **Progetto in fase embrionale.** Il gioco è appena nato ed è in continuo miglioramento: fisica, difficoltà, grafica e piste sono ancora da rifinire. Aspettati bug e cambiamenti frequenti.

Gioco di corse 3D in stile anni '80, ispirato a *Stunt Car Racer*: piste sopraelevate senza guardrail, salti, turbo e danni al telaio, contro un avversario su tre giri.

**Gioca ora:** https://guitarman344.github.io/stunt-racer/

Un solo file HTML, nessuna dipendenza: puoi anche scaricare `index.html` e aprirlo nel browser.

### Comandi

| Tasto | Azione |
|---|---|
| ↑ / W | accelera (resta inserito) |
| ↓ / S | frena; da fermo, retromarcia |
| ← → / A D | sterza (solo a terra) |
| ↑ + Spazio | turbo (riserva limitata, circa 9 s per gara) |
| P | pausa |
| M | audio on/off |
| C | cambia visuale (abitacolo o esterna) |

Su telefono compaiono i pulsanti a schermo. Il gioco è in italiano e in inglese: la lingua segue quella del browser e si cambia dal menu (ITA / ENG).

### Garage

Dal menu apri il **Garage** e scegli tra tre auto: **Saetta** (equilibrata), **Grillo** (leggera e scattante, telaio delicato) e **Bisonte** (pesante e potente, telaio robustissimo). Puoi regolare cambio (corto, normale, lungo), assetto (morbido, medio, rigido), gomme (dure, medie, morbide) e alettone (basso, medio, alto). Ogni scelta cambia la fisica dell'auto e si vede sul modello 3D che gira sulla pedana.

### Fisica

Segue il comportamento di *Stunt Car Racer* per come è documentato, con codice scritto da zero:

- **Tre punti di sospensione**, due davanti e uno al centro dietro, morbidi e con fine corsa.
- **Una sola riserva di presa**, proporzionale al peso sulle gomme: finché basta l'auto va dove punta, oltre scivola. In curva le gomme frenano l'auto.
- **In volo non si corregge**: niente sterzo, gas o freno. Conta come stacchi.
- **Curve sopraelevate**, che aiutano a girare.
- **Grandi voli**: ogni rampa d'arrivo segue la traiettoria del salto. Alla velocità giusta atterri morbido in discesa, piano cadi nel vuoto, troppo forte finisci sul piatto e il telaio soffre.
- **Danni** dalle botte in atterraggio e dalle curve prese troppo al limite.
- **Acceleratore inserito**: basta un tocco. Il freno, da fermo, fa da retromarcia.
- **Gru**: cala l'auto alla partenza e dopo una caduta; in quel caso ti sganci con il turbo.

Lo **sterzo assistito** è un'aggiunta nostra per la tastiera; si può spegnere dal menu, come l'acceleratore inserito.

### Grafica

Motore 3D scritto in WebGL2 senza librerie: ombre, cielo e nuvole, nebbia, bagliori, scintille, fumo e segni di gomma, specchietto con la scena vera. Se il dispositivo rallenta la risoluzione si abbassa da sola; senza WebGL2 il gioco usa un disegno 2D più semplice.

### Piste

Tutte disegnate per questo gioco.

- **Vigna Alta** (colline al pomeriggio): gobbe in serie, un dosso enorme e una strada che si torce a destra e a sinistra.
- **Il Ponte Rotto** (canyon al tramonto): due voli sul vuoto; il buco più grande è di 130 metri e si salta solo a tutto gas (almeno 150 km/h).
- **Notte Polare** (montagna innevata di notte): saliscendi, uno stacco nel buio e ondulazioni fitte.
- **La Frana** (altipiani di roccia): una lunga salita, un gran volo e una esse stretta.
- **Il Faro** (sul mare): onde lunghe e un molo spezzato da saltare.
- **La Gola del Vento** (dentro la montagna): pareti di roccia ai lati e due tunnel; dal primo si esce dritti su un grande volo.

---

<a id="english"></a>

## English

> ⚠️ **Early-stage project.** The game has only just been started and is being actively improved: physics, difficulty, graphics and tracks all still need work. Expect bugs and frequent changes.

An '80s-style 3D racing game inspired by *Stunt Car Racer*: elevated tracks with no guardrails, jumps, turbo boost and chassis damage, racing one opponent over three laps.

**Play now:** https://guitarman344.github.io/stunt-racer/

A single HTML file with no dependencies: you can also download `index.html` and open it in your browser.

### Controls

| Key | Action |
|---|---|
| ↑ / W | accelerate (stays on) |
| ↓ / S | brake; reverse when stopped |
| ← → / A D | steer (only on the ground) |
| ↑ + Space | turbo (limited supply, about 9 s per race) |
| P | pause |
| M | sound on/off |
| C | change view (cockpit or outside) |

On phones, on-screen buttons appear. The game is in Italian and English: it follows your browser language and you can switch from the menu (ITA / ENG).

### Garage

Open the **Garage** from the menu and pick one of three cars: **Saetta** (balanced), **Grillo** (light and nimble, fragile chassis) and **Bisonte** (heavy and powerful, very tough chassis). You can set the gearing (short, normal, long), suspension (soft, medium, stiff), tyres (hard, medium, soft) and rear wing (low, medium, high). Every choice changes the car's physics and shows on the 3D model spinning on the turntable.

### Physics

It follows the documented behaviour of *Stunt Car Racer*, with code written from scratch:

- **Three suspension points**, two at the front and one in the middle at the rear, soft and with bump stops.
- **A single grip budget**, proportional to the weight on the tyres: while it lasts the car goes where it points, beyond it the car slides. Tyres slow the car in corners.
- **No corrections in the air**: no steering, throttle or brake. How you take off is what counts.
- **Banked corners** that help the car turn.
- **Big flights**: each landing ramp follows the path of the jump. At the right speed you land softly on the downslope, too slow and you drop into the gap, too fast and you hit the flat and the chassis suffers.
- **Damage** from hard landings and from corners taken too close to the limit.
- **Latched throttle**: one tap is enough. When stopped, the brake works as reverse.
- **Crane**: it lowers the car at the start and after a fall; in that case you release yourself with the turbo.

**Assisted steering** is our own addition for the keyboard; it can be turned off in the menu, and so can the latched throttle.

### Graphics

A 3D engine written in WebGL2 with no libraries: shadows, sky and clouds, fog, glow, sparks, smoke and skid marks, and a mirror showing the real scene. If the device slows down the resolution drops automatically; without WebGL2 the game falls back to simpler 2D drawing.

### Tracks

All designed for this game.

- **High Vineyard** (*Vigna Alta*, hills in the afternoon): a series of bumps, a huge crest and a road that twists left and right.
- **The Broken Bridge** (*Il Ponte Rotto*, canyon at sunset): two flights over the void; the biggest gap is 130 metres and you only clear it flat out (at least 150 km/h).
- **Polar Night** (*Notte Polare*, snowy mountain at night): climbs and drops, a take-off into the dark and tight twists.
- **The Landslide** (*La Frana*, rock plateaus): a long climb, a huge flight and a tight S-bend.
- **The Lighthouse** (*Il Faro*, over the sea): long swells and a snapped pier to jump.
- **Windy Gorge** (*La Gola del Vento*, inside the mountain): rock walls on both sides and two tunnels; the first one leads straight onto a huge flight.

---

## Licenza · License

© 2026 guitarman344 · progetto [AlexTech.ai](https://alextech.ai)

🇮🇹 Codice distribuito con licenza [GNU AGPL 3.0](LICENSE): puoi usarlo, studiarlo e modificarlo; se distribuisci o metti online una tua versione devi renderne disponibile il codice con la stessa licenza. Nessuna garanzia.

🇬🇧 Code released under the [GNU AGPL 3.0](LICENSE): you may use, study and modify it; if you distribute or host your own version, you must make its source available under the same license. No warranty.
