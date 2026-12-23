# Stunt Racer

**🇮🇹 Italiano** · [🇬🇧 English](#english)

> ⚠️ **Progetto in fase embrionale.** Il gioco è appena nato ed è in continuo miglioramento: fisica, difficoltà, grafica e piste sono ancora da rifinire. Aspettati bug e cambiamenti frequenti.

Gioco di corse 3D in stile anni '80, ispirato a *Stunt Car Racer*: piste sopraelevate senza guardrail, salti, turbo e danni al telaio, contro un avversario su tre giri.

**Gioca ora:** https://guitarman344.github.io/stunt-racer/

Un solo file HTML, nessuna dipendenza: puoi anche scaricare `index.html` e aprirlo nel browser.

### Comandi

| Tasto | Azione |
|---|---|
| ↑ / W | accelera |
| ↓ / S | frena |
| ← → / A D | sterza (solo a terra) |
| ↑ + Spazio | turbo (riserva limitata, circa 9 s per gara) |
| P | pausa |
| M | audio on/off |
| C | cambia visuale (abitacolo o esterna) |

Su telefono compaiono i pulsanti a schermo. Il gioco è in italiano e in inglese: la lingua segue quella del browser e si cambia dal menu (ITA / ENG).

### Garage

Dal menu apri il **Garage** e scegli tra tre auto: **Saetta** (equilibrata), **Grillo** (leggera e scattante, telaio delicato) e **Bisonte** (pesante e potente, telaio robustissimo). Puoi regolare cambio (corto, normale, lungo), assetto (morbido, medio, rigido), gomme (dure, medie, morbide) e alettone (basso, medio, alto). Ogni scelta cambia la fisica dell'auto e si vede sul modello 3D che gira sulla pedana.

### Fisica

Ispirata all'originale: ogni ruota ha la sua sospensione (molla, ammortizzatore e tampone di fine corsa), l'aderenza dipende dal carico sulle gomme, in curva le gomme "strisciano" e rallentano l'auto, e in volo l'auto conserva la rotazione che aveva al decollo. Le curve sono sopraelevate: la pista si inclina verso l'interno e aiuta a girare. Gli atterraggi che mandano la sospensione a fine corsa danneggiano il telaio. Alla partenza, e quando si cade, una gru cala l'auto in pista appesa alle catene. Il motore cambia suono col carico, le gomme stridono quando perdono aderenza e il telaio scricchiola nelle curve e nelle compressioni più dure.

Dalla versione di dicembre 2026 anteriore e posteriore hanno ciascuno il proprio angolo di deriva (sottosterzo, sovrasterzo, derapata), ci sono barre antirollio, scia, contatti che dipendono dal peso delle auto, e in volo gas e freno alzano o abbassano il muso. Lo **sterzo assistito** è pensato per la tastiera: i tasti scelgono di quanto spostarsi rispetto alla pista. Si può spegnere dal menu.

### Grafica

Motore 3D scritto in WebGL2 senza librerie: ombre, cielo e nuvole, nebbia, bagliori, scintille, fumo e segni di gomma, specchietto con la scena vera. Se il dispositivo rallenta la risoluzione si abbassa da sola; senza WebGL2 il gioco usa un disegno 2D più semplice.

### Piste

- **Dorso di Mulo** (colline al pomeriggio): gobbe in serie e un dosso enorme poco dopo la partenza.
- **Il Ponte Rotto** (canyon al tramonto): due rampe sul vuoto, servono almeno 30 m/s per passare.
- **Montagne Russe** (montagna innevata di notte): saliscendi ripidi, un trampolino e un tratto finale a dentiera.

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
| ↑ / W | accelerate |
| ↓ / S | brake |
| ← → / A D | steer (only on the ground) |
| ↑ + Space | turbo (limited supply, about 9 s per race) |
| P | pause |
| M | sound on/off |
| C | change view (cockpit or outside) |

On phones, on-screen buttons appear. The game is in Italian and English: it follows your browser language and you can switch from the menu (ITA / ENG).

### Garage

Open the **Garage** from the menu and pick one of three cars: **Saetta** (balanced), **Grillo** (light and nimble, fragile chassis) and **Bisonte** (heavy and powerful, very tough chassis). You can set the gearing (short, normal, long), suspension (soft, medium, stiff), tyres (hard, medium, soft) and rear wing (low, medium, high). Every choice changes the car's physics and shows on the 3D model spinning on the turntable.

### Physics

Inspired by the original: each wheel has its own suspension (spring, damper and bump stop), grip depends on tyre load, tyres scrub and slow the car in corners, and in the air the car keeps the rotation it had at take-off. Corners are banked: the track tilts inwards and helps the car turn. Landings that bottom out the suspension damage the chassis. At the start, and after a fall, a crane lowers the car onto the track on chains. The engine note changes with load, tyres squeal when they lose grip and the chassis creaks in hard corners and compressions.

Since December 2026 the front and rear axles each have their own slip angle (understeer, oversteer, slides), and there are anti-roll bars, slipstreaming, contacts that depend on each car's weight, and in the air throttle and brake lift or lower the nose. **Assisted steering** is designed for the keyboard: the keys choose how far to move relative to the track. You can turn it off in the menu.

### Graphics

A 3D engine written in WebGL2 with no libraries: shadows, sky and clouds, fog, glow, sparks, smoke and skid marks, and a mirror showing the real scene. If the device slows down the resolution drops automatically; without WebGL2 the game falls back to simpler 2D drawing.

### Tracks

- **Hump Back** (*Dorso di Mulo*, hills in the afternoon): a series of bumps and a huge crest just after the start.
- **The Broken Bridge** (*Il Ponte Rotto*, canyon at sunset): two ramps over a gap, you need at least 30 m/s to make it across.
- **Roller Coaster** (*Montagne Russe*, snowy mountain at night): steep climbs and drops, a ski jump and a washboard final section.

---

## Licenza · License

© 2026 guitarman344 · progetto [AlexTech.ai](https://alextech.ai)

🇮🇹 Codice distribuito con licenza [GNU AGPL 3.0](LICENSE): puoi usarlo, studiarlo e modificarlo; se distribuisci o metti online una tua versione devi renderne disponibile il codice con la stessa licenza. Nessuna garanzia.

🇬🇧 Code released under the [GNU AGPL 3.0](LICENSE): you may use, study and modify it; if you distribute or host your own version, you must make its source available under the same license. No warranty.
