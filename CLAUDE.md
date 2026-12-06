# Samsons spil

Små browserspil, som Samson (et barn) finder på, og som Claude koder. Siden hostes på samsons.dk via GitHub Pages fra `docs/`.

## Sådan arbejder vi
- Samson beskriver idéen. Vi snakker spillet igennem med korte spørgsmål med a/b/c-valg, før der kodes. Skriv til ham på enkelt dansk.
- Al tekst i spillene er på dansk.
- Der er ingen build, ingen npm og ingen Node på maskinen. Kun ren HTML, CSS og JS.

## Struktur
- `docs/index.html` + `docs/style.css`: forsiden med et banner-link pr. spil. Det nyeste spil skal altid stå **øverst** i `<nav class="banners">`, så nye spil tilføjes som det første banner.
- `docs/<spilnavn>/index.html`: hvert spil i én fil med inline `<style>` og `<script>`. Undtagelsen er `samsonsjulekamp`, som er delt i `game.js` og `style.css`.
- `docs/<spilnavn>/banner.png`: 2400×960. Handlingen skal være i højre side, for forsiden lægger titel og gradient over venstre side.
- `docs/logo/`: favicon og header-logo. Spillene linker til `../logo/...`.
- `tools/serve.ps1`: lokal server på http://localhost:8080 (VS Code-opgaven "serve" / debug-profilen "Spil i Chrome").

## Fælles skabelon for spil (se `docs/monkeytimer2/index.html` eller `docs/popcornspillet/index.html`)
- Fuldskærms-canvas `#gameCanvas` med `#hud` (chips og pause-knap), `#controls` (touch-knapper, skjult ved `(hover: hover) and (pointer: fine)`) og `#overlay` med `.card` (logo-link, titel, tekst, `#howto`-grid, `.primary`-knap, mute-knap, "Tilbage til alle spil").
- `resize()` skalerer en logisk visning (`viewW`/`viewH`) til skærmen, og `renderScale` inkluderer devicePixelRatio (højst 2).
- Løkken `loop()` er låst til cirka 60 fps (`1000 / 61`), så 120 Hz-skærme ikke kører dobbelt så hurtigt. Logikken tælles i frames.
- `mode`-tilstandsmaskine ("menu", "play", "paused" osv.). Spillet pauser ved `blur` og `visibilitychange`, og Escape/P skifter pause.
- Lyd laves med Web Audio og helt uden lydfiler: `initAudio()` (startes fra et klik), `tone()`, `noise()`, `melody()`, `sfx`-objekt og musik, der planlægges lidt forud i `scheduleMusic()`. Mute gemmes i localStorage, og M slår lyden til og fra.
- Figurer er emojis tegnet med `drawEmoji()` eller tegnet med canvas-former. **Sæt `ctx.fillStyle` til en dækkende farve før `fillText` af emojis**, ellers arver de gennemsigtigheden fra den sidste fill.
- localStorage er altid pakket ind i try/catch.

## Test
Der er ingen Node, men Chrome findes: `C:/Program Files/Google/Chrome/Application/chrome.exe`.
- Lav en kopi af spillet i scratchpad, og indsæt et test-script før `</body>` med `awk`. Brug ikke PowerShell `Get-Content`, for det ødelægger UTF-8.
- I headless kører `requestAnimationFrame` ikke, så test-scriptet skal selv kalde `step(); draw();` med `setInterval`.
- `--headless=new --virtual-time-budget=<ms> --dump-dom` til at aflæse tilstand og `--screenshot=<fil> --window-size=W,H` til billeder. Top-level `let`-variabler fra spillet kan læses fra test-scriptet.
- Bannere kan renderes på samme måde med spillets egne tegnefunktioner i et 2400×960-vindue med `--force-device-scale-factor=1 --hide-scrollbars`.

## Spil
- `samsonsjulekamp`: nisse skyder snebolde mod den onde julemand.
- `monkeytimer`: abe-runner med bosser.
- `monkeytimer2`: abe-runner med parallakse, forhindringer, bosser i faser og jungle-musik.
- `popcornspillet`: en historie i 6 baner med 8 fælles liv og små film (`CUTSCENES`, tegnet på en scene på 800×450) før første bane og efter hver bane (`cutsceneAfter`). `LEVELS[i].type` bestemmer, hvilken motor der kører (`stepTopdown`/`stepFight`/`stepHand` og de tilsvarende draw-funktioner). `GOAL_STYLE` siger, om målet kræver et hop.
  1. `topdown`: majskolben i supermarkedet undviger kunder og vogne (`movers`, som træder på en og koster et liv). Købmanden (`grocer`) jager og sætter majskolben tilbage ved start uden at tage et liv. Man skal *hoppe* ned i kurven.
  2. `fight`: kampspil set fra siden mod 3 majskolber (`OPPONENTS`) med slag, spark og majskorn. Bagefter hopper man i majspopperen. `fightRound` bevares, når man dør.
  3. `hand`: popcornen undviger en hånd i en skål 7 gange, bliver så fanget og vrikker sig fri med Hop.
  4. `topdown`: popcornen (5 bomber) løber fra en langsom dreng (10 liv, en bombe tager 2) hen til posen. Drengen og købmanden finder vej med BFS på et gitter på 50 px (`chaseTarget`). Lillesøster (`baby`) går kun langs kanten af et møbel og kravler til et andet. Hun kan kun fange, når hun står.
  5. `topdown`: munden, hvor kindtænder (`chompers`) bider med faste tider, og man skal ned i svælget.
  6. `topdown`: maven med floder og pulserende pøler af mavesyre. Man skal hoppe ned i hullet. Slutfilmen ender i toilettet.
