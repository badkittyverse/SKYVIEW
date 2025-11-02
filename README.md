# SKYVIEW
LIVE SKYVIEW
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Pensacola Beach Sky • Bad Kitty Verse</title>

<style>
  html,body {
    margin:0;
    height:100%;
    overflow:hidden;
    background:black;
    color:white;
    font-family:system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  }
  #sky {
    position:absolute;
    inset:0;
  }
  .overlay-gradient {
    position:absolute;
    inset:0;
    background:radial-gradient(circle at bottom, rgba(0,0,0,0.05), rgba(0,0,0,0.8));
    z-index:2;
    pointer-events:none;
  }
  .content {
    position:absolute;
    top:50%;
    left:50%;
    transform:translate(-50%,-50%);
    text-align:center;
    z-index:4;
    text-shadow:0 0 12px rgba(0,0,0,0.9);
  }
  .content h1 {
    font-size:3rem;
    letter-spacing:2px;
    margin:0;
  }
  .content p {
    margin-top:.6rem;
    opacity:.9;
  }
  .play-btn {
    margin-top:1.2rem;
    background:rgba(0,0,0,.55);
    border:1px solid rgba(255,255,255,.3);
    border-radius:999px;
    padding:.6rem 1.5rem;
    color:white;
    cursor:pointer;
    backdrop-filter:blur(6px);
  }

  /* moon card */
  .moon-card {
    position:absolute;
    top:1rem;
    right:1rem;
    background:rgba(0,0,0,0.55);
    border:1px solid rgba(255,255,255,0.25);
    border-radius:1rem;
    padding:.75rem 1rem;
    z-index:5;
    backdrop-filter:blur(10px);
    min-width:180px;
  }
  .moon-card h2 {
    margin:0;
    font-size:.9rem;
    letter-spacing:.04em;
    text-transform:uppercase;
    opacity:.8;
  }
  .moon-phase-icon {
    width:46px;
    height:46px;
    border-radius:50%;
    background:radial-gradient(circle, #fff 0%, #ddd 40%, #aaa 70%, #0000 71%);
    margin-right:.75rem;
  }
  .moon-row {
    display:flex;
    align-items:center;
    margin-top:.45rem;
  }
  .moon-text small {opacity:.7;}
  @media (max-width: 768px) {
    .content h1 { font-size:2.2rem; }
    .moon-card { top:auto; bottom:1rem; right:1rem; }
  }
</style>
</head>

<body>
  <!-- REAL SKY -->
  <div id="sky"></div>
  <div class="overlay-gradient"></div>

  <!-- MOON PHASE OVERLAY -->
  <div class="moon-card" id="moon-card">
    <h2>Moon over Pensacola</h2>
    <div class="moon-row">
      <div class="moon-phase-icon" id="moon-icon"></div>
      <div class="moon-text">
        <div id="moon-phase-name">Calculating…</div>
        <small id="moon-illum">Illumination …</small>
      </div>
    </div>
  </div>

  <!-- HERO -->
  <div class="content">
    <h1>✧ Enter the Verse ✧</h1>
    <p>Live Constellation Portal • Pensacola Beach, FL</p>
    <button class="play-btn" id="bk-play">🔊 Play AI / Aether Interface</button>
  </div>

  <!-- AUDIO -->
  <audio id="bk-audio" src="https://example.com/audio/ai-aether-interface.mp3" preload="auto"></audio>

  <!-- VIRTUALSKY (astronomy engine) -->
  <script src="https://cdn.jsdelivr.net/gh/slowe/VirtualSky/virtualsky.min.js"></script>
  <script>
    window.addEventListener("load", function () {
      // 1. Render the real sky over Pensacola Beach
      // Some builds of VirtualSky use "constellationart:true", some use "constellationboundaries"
      // We'll enable several visual layers to make it pretty.
      S.virtualsky({
        id: "sky",
        projection: "stereo",
        latitude: 30.3343,
        longitude: -87.1411,
        constellations: true,
        constellationlabels: true,
        // some builds support this:
        constellationart: true,
        showplanets: true,
        showstarlabels: false,
        gradient: true,
        ground: false,
        clock: "now"
      });

      // 2. Audio logic
      const audio = document.getElementById("bk-audio");
      const btn = document.getElementById("bk-play");
      audio.play().then(() => {
        if (btn) btn.style.display = "none";
      }).catch(() => {
        if (btn) {
          btn.style.display = "inline-block";
          btn.addEventListener("click", function () {
            audio.play();
            btn.style.display = "none";
          });
        }
      });

      // 3. Moon phase overlay (simple approximation)
      // Source: simple synodic month calc
      function getMoonPhase(date = new Date()) {
        // reference: 2000-01-06 18:14 was a new moon
        const synodic = 29.53058867; // days
        const ref = Date.UTC(2000, 0, 6, 18, 14, 0); // Jan 6 2000 18:14 UTC
        const now = date.getTime();
        const days = (now - ref) / 86400000;
        const phase = (days % synodic) / synodic; // 0..1
        const illum = Math.round((1 - Math.cos(2 * Math.PI * phase)) * 50) * 2; // 0..100 approx
        // name it
        let name = "";
        if (phase < 0.03 || phase > 0.97) name = "New Moon";
        else if (phase < 0.22) name = "Waxing Crescent";
        else if (phase < 0.28) name = "First Quarter";
        else if (phase < 0.47) name = "Waxing Gibbous";
        else if (phase < 0.53) name = "Full Moon";
        else if (phase < 0.72) name = "Waning Gibbous";
        else if (phase < 0.78) name = "Last Quarter";
        else name = "Waning Crescent";

        return { phase, illum, name };
      }

      const m = getMoonPhase(new Date());
      const phaseNameEl = document.getElementById("moon-phase-name");
      const illumEl = document.getElementById("moon-illum");
      if (phaseNameEl) phaseNameEl.textContent = m.name;
      if (illumEl) illumEl.textContent = "Illumination: " + m.illum + "%";

      // simple visual tweak: adjust icon brightness by illumination
      const icon = document.getElementById("moon-icon");
      if (icon) {
        icon.style.filter = "brightness(" + (0.4 + m.illum / 160) + ")";
      }
    });
  </script>
</body>
</html>
