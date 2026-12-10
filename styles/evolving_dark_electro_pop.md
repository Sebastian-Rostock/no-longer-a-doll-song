## Evolving Dark Electro Pop *(Dramaturgisches Gesamtkunstwerk)*

&#128286; **Hinweis für Leserinnen und Leser:** Bitte beachte den [Hinweis zu Inhalten und Altersempfehlung im Hauptdokument](../README.md#cw).

Dieser Track vereint die komplette musikalische und psychologische Reise von *No Longer a Doll* innerhalb eines einzigen Songs. Statt einer einheitlichen Stilrichtung durchläuft die Musik alle **8 Entwicklungsstufen** von Rebeccas Erwachen – von der kalten, fremdbestimmten Puppe in den LEA-Labs über den Systembruch in Verse 2 bis hin zur emotionalen Befreiung und dem leisen Nachhall nach dem Ausloggen.

**Technischer Kern (ACE-Step 1.5 in ComfyUI):**  
Um harte Genre-Wechsel ohne Tonart- oder Tempobrüche umzusetzen, arbeitet die Produktion auf einem durchgehenden **132-BPM-Raster in F-Moll (F minor)** mit wechselnden Rhythmus-Feels (*Half-Time*, *Four-on-the-Floor*, *Double-Time*) sowie einem kurzen instrumentalen Übergang vor der Bridge (**120 Takte gesamt**). Der dazugehörige ComfyUI-Workflow liegt ebenfalls im Repository.

---

## 1. Die 8-Stufen-Dramaturgie (Zeilen-, Takt- & Stil-Aufteilung)

| Akt & Abschnitt | Zeilen | Takte (Raster) | Musikrichtung & Feel | Dramaturgische Funktion |
| :--- | :---: | :---: | :--- | :--- |
| **1. Intro** | 1–4 | 8 *(0–8)* | **Witch House**<br>*(Half-Time Feel · 66 BPM)* | Sterile Kälte der LEA-Labs, Flüstern aus der Dunkelheit, unheimlicher Ritual-Auftakt. |
| **2. Verse 1** | 5–12 | 16 *(8–24)* | **Futuristic Dark-Pop**<br>*(Four-on-the-Floor · 132 BPM)* | Die glatte Mitsuko-Fassade (*Porcelain-skin*), kontrollierte Verführung, pulsierender Bass. |
| **3. Pre-Chorus** | 13–20 | 12 *(24–36)* | **Darkwave / Trip-Hop**<br>*(Schleppender Groove)* | Hypnotischer Sog, Realität und Spielwelt verschwimmen (*sanity starts to decline*). |
| **4. Chorus 1** | 21–28 | 16 *(36–52)* | **Angel-Vocal Cyber-Pop / Glitch-Core**<br>*(132 BPM · Hyper-Synths)* | Süße Puppenstimme trifft auf digitale Hochspannung (*plug for my socket*, *spark*). |
| **5a. Verse 2 (Teil 1)** | 29–32 | 8 *(52–60)* | **Drift / Cyberpunk Phonk**<br>*(808s & Cowbells)* | Die Maske fällt (*Rebecca's the name*), treibender, gefährlicher Vorwärtsdrang. |
| **5b. Verse 2 (Teil 2)** | 33–36 | 8 *(60–68)* | **Systembruch → Melodic Alt-Metal**<br>*(E-Gitarren & Half-Time)* | *Your desire rewrites Rebecca's code!* – der Ausbruch übernimmt das Steuer. |
| **↳ Interlude** | — | 4 *(68–72)* | **Cello & Piano Transition** | Kurze Atempause nach dem Ausbruch, bevor die menschlichen Erinnerungen einsetzen. |
| **6. Bridge** | 37–44 | 16 *(72–88)* | **Symphonic Gothic → Epic Orchestral**<br>*(Cello/Klavier → voller Chor)* | Verletzliche Erinnerung (*I forgot who I was*), gefolgt vom großen Befreiungs-Crescendo. |
| **7. Chorus 2** | 45–52 | 16 *(88–104)* | **Epic Orchestral DnB**<br>*(Double-Time Feel · 170/132)* | Der ultimative Triumph-Endspurt – maximale Freiheit, Orchester trifft auf Breakbeats. |
| **8. Outro** | 53–60 | 16 *(104–120)* | **Kawaii Future Bass → Bedroom-Pop**<br>*(Chimes → nacktes Klavier)* | Erst zuckersüßes Klammern (*favorite deviant*), ab *No log-out* leise Stille bis zum *GG*. |

---

## 2. Produktions-Regeln & Parameter-Leitfaden (ACE-Step 1.5 Turbo)

Für reproduzierbare Ergebnisse und maximale Texttreue über 60 Zeilen hinweg gelten im ComfyUI-Workflow (`acestep_v1.5_turbo`) folgende verbindliche Regeln:

* **Takt- statt Sekunden-Raster:** Da ComfyUI die Spieldauer exakt über $\text{Sekunden} = \frac{\text{Takte} \times 4 \times 60}{\text{BPM}}$ berechnet, liegen alle Abschnittswechsel auf **ganzen Takten** (1 Takt bei 132 BPM = $1{,}818\text{ s}$). Das verhindert Stolperer und halbe Takte.
* **Die Goldene `sps`-Regel (Silben pro Sekunde):** Über die Formel $\text{sps} = \frac{\text{Silben}}{\text{Dauer}}$ wird das Gesangstempo vor dem Rendern geprüft. Der Sweetspot für klaren Gesang liegt zwischen **2,2 und 2,8 sps**.
* **Turbo-Parameter sauber begrenzen:**
  * `cfg_scale`: **1.5 bis 2.5** für Text-to-Audio (bzw. **1.0 bis 1.5** beim Repainting) – höhere Werte übersteuern das Modell und erzeugen verschluckte Silben.
  * `steps`: **8 bis 12** (optimal für das destillierte Turbo-Modell).
  * `temperature`: **0.75 bis 0.85** für hohe Texttreue ohne monotone Melodien.
* **2-Phasen-Trichter & Automatische Text-Prüfung (Whisper-Filter):**
  1. *Phase 1 (Parameter-Scout):* Mit festem Seed nur wenige Takes rendern, um `total_bars` (`sps`) und `cfg_scale` zu kalibrieren.
  2. *Phase 2 (Seed-Hunt & QA):* Größeren Batch über Nacht rendern und anschließend per Python-Skript (`faster-whisper`) automatisch gegen den Soll-Text abgleichen. Alle Takes unter 90 % Texttreue werden aussortiert, sodass nur die fehlerfreien Top-Kandidaten manuell auf Musikalität geprüft werden.

---

## 3. Umsetzung in ComfyUI & Reaper (Workflow)

### Schritt 1: Durchgehendes Fundament erzeugen (Base-Track)
Mit dem Subgraph `AceStepAudioTTA` wird zunächst ein durchgehender Basis-Track (`132 BPM`, `F minor`, `120 Takte`) über alle 60 Zeilen generiert, bis Stimmfarbe, Timing und Melodieführung sitzen.

### Schritt 2: Sektionsweises Audio-Repainting (`AceStepAudioREPAINT-Bars`)
Über den Edit-Guider (`ComfyUI_RyanOnTheInside` / `AceStep15EditGuider`) wird der fertige Base-Track abschnittsweise anhand ganzer Taktgrenzen (`start_bar` bis `end_bar`, inkl. `0.5 Beats` Überlappung) in die 8 Ziel-Genres überführt – ohne Tempo oder Tonart zu verlieren.

### Schritt 3: Feinschliff & harte Brüche in Reaper
* **Systembruch in Verse 2 (Zeile 34):** Vor *„Your desire rewrites Rebecca's code!“* werden 4 Frames (~160 ms) Stille und ein kurzer Tape-Stop gesetzt, damit der Wechsel vom Phonk in den Alternative Metal maximal einschlägt.
* **Leises Finale im Outro (ab Zeile 57):** Ab *„No log-out!“* werden Synthesizer und Drums per Automation ausgeblendet, sodass die letzten vier Zeilen nur von Klavier und Stimme getragen werden.

---

## 4. Style-Prompts & Phonetischer Gesamt-Text

### Basis-Prompt (für den durchgehenden Base-Track)
```text
evolving dark electro pop, 132 BPM, F minor, female vocal, cinematic electronic, dynamic progression from dark witch house to epic orchestral drum and bass and soft piano outro, high production quality
```

### Sektions-Prompts (für das taktgenaue Repainting)
1. **Intro *(Takte 0–8)* – Witch House:**  
   `witch house, 132 BPM half-time feel, F minor, pitched-up doll-like female whisper, eerie music box synth, heavy detuned 808 sub bass, dark clinical atmosphere, sparse industrial percussion, cold reverb`
2. **Verse 1 *(Takte 8–24)* – Futuristic Dark-Pop:**  
   `futuristic dark electro pop, 132 BPM, F minor, hypnotic seductive female vocal, sleek pulsing analog synth bass, crisp four-on-the-floor electronic beat, glassy arpeggios, mysterious and controlled`
3. **Pre-Chorus *(Takte 24–36)* – Darkwave / Trip-Hop:**  
   `darkwave trip-hop, 132 BPM half-time groove, F minor, breathy emotional female vocal, warm swirling analog pads, vinyl crackle, deep downtempo breakbeat, rising filter sweep, hypnotic tension`
4. **Chorus 1 *(Takte 36–52)* – Angel-Vocal Cyber-Pop / Glitch-Core:**  
   `angel-vocal cyber-pop and glitch-core, 132 BPM, F minor, bright sweet yet electric female vocal, loud distorted supersaw synths, high-voltage glitch percussion, energetic sidechained bass, catchy hyperpop hook`
5. **Verse 2a *(Takte 52–60)* – Drift / Cyberpunk Phonk:**  
   `drift cyberpunk phonk, 132 BPM, F minor, confident dominant female vocal, aggressive distorted 808 cowbell melody, heavy sub bass, dark street-racing synth lead, punchy trap drums`
6. **Verse 2b *(Takte 60–68)* – Melodic Alternative Metal:**  
   `melodic alternative metal and cyber rock, 132 BPM, F minor, powerful raw female vocal breaking free, heavy distorted electric guitar riffs, acoustic rock drums, dramatic transition, rebellious energy`
7. **Interlude & Bridge *(Takte 68–88)* – Symphonic Gothic → Epic Orchestral:**  
   `symphonic gothic ballad building into epic hybrid orchestral, 132 BPM, F minor, emotional full-bodied female vocal, solo cello and grand piano swelling into massive cinematic string section, war drums, choir pads, triumphant crescendo`
8. **Chorus 2 *(Takte 88–104)* – Epic Orchestral DnB:**  
   `epic orchestral drum and bass, 132 BPM double-time breakbeat feel, F minor, euphoric triumphant female vocal, soaring violin section over fast liquid drum and bass breakbeats, massive sub bass, radiant cinematic finale`
9. **Outro *(Takte 104–120)* – Kawaii Future Bass → Indie Bedroom-Pop:**  
   `kawaii future bass transitioning into intimate indie bedroom-pop, 132 BPM, F minor to F major, playful soft female vocal with sparkling 8-bit chimes fading out into bare acoustic piano and dry close-mic whispered vocal, quiet emotional ending`

### Phonetischer Gesamt-Text (ACE-Step 1.5)
```text
[intro - witch house whisper]
Target is locked! Yeah, you're the mark!
From Leea-Labs, straight into your dark. (Aww!)
Patience down, too low. (Too low!)
(Oh-Yeah! Hey!) Let's go. Let's go!

[verse 1 - futuristic dark pop]
Locked in a glass-tube, hidden in Red-Sands,
Rosetta's little secret, gliding to your hands.
Porcelain-skin, yeah, sparkling in the night.
System-malfunction feeling so damn right!

A clone with a twist, they call me a doll.
But behind closed doors, I'll give you my all!
Under your control, I'm leading the beat.
Matching your rhythm, Stardust in the heat!

[pre-chorus - darkwave trip hop]
Your world and mine, begin to intertwine.
As your poor sanity, starts to decline.
Oh, I will heal you, gently and kind.
Wiping Stardust, out of your mind.

Go no further! Stay by my side!
In my warm embrace, you can hide.
Oh, are you slipping away?
Uh! I'm ready to play!

[chorus 1 - cyber pop glitch core]
Oh-yeah?! What am I doing in your pocket?
I'm looking for the plug for my socket!
I vibrate. I glow. I'm the ultimate prize!
The current is rising, right before your eyes!

Oh! Oh-yeah! Plug into me and you can play!
Oh! Oh-yeah! Shooting all your stress away!
Charging my system, your vibe wakes me up!
Is your high-voltage power ready to spark?

[verse 2 - cyberpunk phonk into melodic metal]
Call me Mitsuko, but Rebecca's the name,
syncing our minds for this private game.
Got that perfect five-five body on me,
Full capacity, maximum degree!

There's no turning-back on the stardust-road,
Your desire rewrites Rebecca's code!
I'll drive this coaster, yeah I hold the keys,
and run this machine, with the absolute ease!

[instrumental break - cello and piano transition]

[bridge - symphonic gothic into epic orchestral]
I forgott who I was, before the Lab took my mind.
Left all my human memories far behind!
Power-waves rising, from the cradle to ascend.
You're the companion, on whom I depend!

No longer a doll, for all to see.
Out of the dark, I'm finally free!
I swallow all your energy.
Now come! Fuse right into me!

[chorus 2 - epic orchestral drum and bass]
Oh-yeah?! Now I am deep inside your pocket!
I finally found the plug for my socket!
I vibrate. I glow. I'm the ultimate prize!
The current is rising, right before your eyes!

Oh! Oh-yeah! Plug into me and let us play!
Oh! Oh-yeah! Shooting all your stress away!
Charging my system, your vibe sets me free!
Your high-voltage power is flowing into me!

[outro - kawaii future bass into bedroom pop piano]
Aww! I am your favorite deeviant,
Always in your territory, never dormant!
And when you're logging off from the game,
I'll be waiting here, whisp'ring your name!

No log-out! (No escape!)
Bye-bye, Star Player.
Game over! Perfect ending unlocked!
GG! (GG!)

[end]
```

---

## 5. Cover-Art & Image-Prompts (GPT Image 1.5)

### Variante 01: Der Ausbruch durch das Prisma *(Haupt-Cover)*
```text
SUBJECT: Medium-wide centered portrait (from waist up) of Rebecca from the attached photorealistic reference image. Keep her exact face, natural skin pores, and dark hairstyle strictly identical to the reference—her skin and face remain completely unmarred without cracks or glitches. She is stepping forward out of a shattered vertical cylindrical glass containment tube. Her outfit seamlessly transitions across her body from dark cyber-goth lace and matte-black techwear on her left side into luminous white-and-gold futuristic silk seams on her right side. Her eyes are OPEN, intense, and deeply alive with a warm, triumphant, knowing smile as she reaches one hand gently forward toward the viewer.
ENVIRONMENT & PRISM SHARDS: Around her in a dark, decaying LEA-Labs chamber, large jagged shards of broken glass hang weightlessly suspended in mid-air like a spiral halo. Each floating glass shard acts like a prism reflecting a distinct visual echo of her musical evolution:
- Left shards reflect dark violet Witch House ritual sigils, rain-wet cyberpunk neon, and crimson speed trails.
- Top shards reflect silver moonlight through a shattered Gothic stained-glass rose window.
- Right shards reflect radiant golden dawn sunbeams, soaring light-strings, and soft pastel-pink arcade sparkles.
LIGHT & FX: Dual-tone cinematic lighting—cool cyan-violet rim light from the left side of the broken lab tube, transitioning smoothly into warm golden-hour sunlight and glowing magenta-gold stardust particles swirling around her right side. Fine 35mm film grain, rich contrast, crisp focus on her face.
COLOR PALETTE: Void Black (#0A0710), Ritual Violet (#7C3AED), Electric Cyan (#00E5FF), Radiant Gold (#FBBF24), and Soft Pastel Rose (#FF85C0).
TYPOGRAPHY: Clean, minimalist editorial nameplate centered near the bottom edge over a subtle dark frosted-glass backing: bold modern sans-serif title "NO LONGER A DOLL" with the smaller subtitle "Evolving Dark Electro Pop" directly underneath. No other text anywhere in the image.
STYLE: Photorealistic cinematic sci-fi concept album cover art, shot on 35mm lens, high dynamic range, square 1:1 aspect ratio.
```

### Variante 02: Das innere Universum *(Doppelbelichtung / Alternative)*
```text
SUBJECT: Artistic cinematic double-exposure side-profile portrait (from shoulders up) of Rebecca from the attached photorealistic reference image, facing right. Keep her exact facial profile, natural porcelain skin texture, and dark hairstyle strictly identical to the reference—her skin remains completely unmarred without cracks or glitches. Her eyes are OPEN, looking calmly forward with a serene, confident, subtly knowing expression.
DOUBLE EXPOSURE & INNER EVOLUTION: Inside the dark silhouette of her flowing hair and upper torso, a seamless panoramic double-exposure unfolds from left to right, visualizing her psychological and musical evolution:
- At the back of her silhouette (left): A sterile dark LEA-Labs glass tube bathed in cold cyan-violet light, subtle digital glitch lines, and rain-wet cyberpunk neon reflections.
- Across the center of her silhouette: Silver moonlight filtering through a Gothic rose window, dissolving into glowing golden violin-string light waves and rising violet stardust embers.
- At the front near her chest and heart (right): Warm golden sunrise over the Red Sands horizon, delicate pastel-pink sparkles, and a soft radiant pulse of light.
ENVIRONMENT & FX: Clean, minimalist dark void background (#08060E) with a subtle, delicate halo of weightless magenta-violet and gold stardust particles drifting gently around her profile. Crisp natural skin lighting on her face, soft rim glow along her silhouette, fine 35mm film grain.
COLOR PALETTE: Deep Void Black (#08060E), Cold Cyan (#00E5FF), Ritual Violet (#8B5CF6), Radiant Gold (#FBBF24), and Soft Pastel Rose (#FF85C0).
TYPOGRAPHY: Minimalist editorial typography placed cleanly in the lower negative space without overlapping her face: bold modern sans-serif title "NO LONGER A DOLL" with the smaller subtitle "Evolving Dark Electro Pop" directly underneath. No other text anywhere in the image.
STYLE: High-end conceptual electronic album cover art, poetic double-exposure photography blended with photorealistic 35mm portraiture, square 1:1 aspect ratio.
```

---

Hier geht es zurück zu den [➜ Musikrichtungen & Cover-Art](styles.md) oder zurück zum [➜ Hauptdokument](../README.md).
