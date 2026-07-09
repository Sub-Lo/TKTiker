<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Interaction Overlay</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@600;800&family=JetBrains+Mono:wght@500;700&display=swap');

  :root{
    --void: #0a0118;
    --violet: #7b2ff7;
    --cyan: #00f0ff;
    --magenta: #ff2fb0;
    --amber: #ffb800;
    --ink: #f5f2ff;
  }

  html,body{
    margin:0; padding:0;
    background: transparent;
    width:100%; height:100%;
    overflow:hidden;
    font-family:'JetBrains Mono', monospace;
  }

  .stage{
    position:fixed;
    left:50%; bottom:36px;
    transform:translateX(-50%);
    width:1180px;
    display:flex;
    align-items:stretch;
    filter:drop-shadow(0 10px 30px rgba(0,0,0,0.55));
  }

  /* --- equalizer edge --- */
  .eq{
    width:64px;
    background:linear-gradient(180deg, var(--violet), var(--magenta));
    display:flex;
    align-items:flex-end;
    justify-content:center;
    gap:5px;
    padding:14px 10px;
    border-radius:14px 0 0 14px;
    box-sizing:border-box;
  }
  .eq span{
    width:6px;
    background: rgba(255,255,255,0.9);
    border-radius:3px;
    animation: bounce 1.1s ease-in-out infinite;
  }
  .eq span:nth-child(1){ animation-delay:-0.9s; }
  .eq span:nth-child(2){ animation-delay:-0.4s; }
  .eq span:nth-child(3){ animation-delay:-1.2s; }
  .eq span:nth-child(4){ animation-delay:-0.1s; }
  .eq span:nth-child(5){ animation-delay:-0.7s; }
  @keyframes bounce{
    0%,100%{ height:10px; }
    50%{ height:44px; }
  }

  /* --- main card --- */
  .card{
    flex:1;
    background: rgba(10,1,24,0.86);
    border-top:1px solid rgba(255,255,255,0.08);
    border-bottom:1px solid rgba(255,255,255,0.08);
    padding:14px 30px;
    box-sizing:border-box;
    color:var(--ink);
    display:flex;
    flex-direction:column;
    justify-content:center;
    gap:8px;
    min-height:102px;
  }

  .eyebrow{
    font-family:'Orbitron', sans-serif;
    font-weight:800;
    font-size:13px;
    letter-spacing:0.22em;
    color:var(--cyan);
    display:flex;
    align-items:center;
    gap:10px;
  }
  .eyebrow .dot{
    width:8px; height:8px; border-radius:50%;
    background:var(--magenta);
    animation:pulse 1.4s ease-in-out infinite;
  }
  @keyframes pulse{
    0%,100%{ opacity:1; box-shadow:0 0 0 0 rgba(255,47,176,0.6); }
    50%{ opacity:0.5; box-shadow:0 0 0 6px rgba(255,47,176,0); }
  }

  .rows{
    display:flex;
    gap:34px;
    flex-wrap:wrap;
  }
  .row{
    display:flex;
    align-items:baseline;
    gap:10px;
  }
  .tag{
    font-family:'JetBrains Mono', monospace;
    font-weight:700;
    font-size:19px;
    padding:2px 10px;
    border-radius:6px;
    background:rgba(255,255,255,0.06);
    border:1px solid rgba(255,255,255,0.15);
  }
  .tag.cmd{ color:var(--cyan); border-color:rgba(0,240,255,0.4); }
  .tag.gift{ color:var(--magenta); border-color:rgba(255,47,176,0.4); }
  .tag.mega{ color:var(--amber); border-color:rgba(255,184,0,0.5); }
  .desc{
    font-size:15px;
    color:rgba(245,242,255,0.75);
  }

  /* --- panel crossfade --- */
  .panel{
    position:absolute;
    inset:0;
    opacity:0;
    transform:translateY(6px);
    transition:opacity .5s ease, transform .5s ease;
    display:flex;
    flex-direction:column;
    justify-content:center;
    gap:8px;
  }
  .panel.active{
    position:relative;
    opacity:1;
    transform:translateY(0);
  }
  .panel-wrap{ position:relative; min-height:60px; }

</style>
</head>
<body>

<div class="stage">
  <div class="eq">
    <span></span><span></span><span></span><span></span><span></span>
  </div>

  <div class="card">
    <div class="eyebrow"><span class="dot"></span> HOW TO JOIN THE SET</div>

    <div class="panel-wrap">
      <!-- Panel 1: chat commands -->
      <div class="panel" data-panel>
        <div class="rows">
          <div class="row"><span class="tag cmd">!vibe</span><span class="desc">vote chill or energetic</span></div>
          <div class="row"><span class="tag cmd">!genre</span><span class="desc">pick the next genre switch</span></div>
          <div class="row"><span class="tag cmd">!drop</span><span class="desc">start the hype countdown</span></div>
        </div>
      </div>

      <!-- Panel 2: gift triggers small/mid -->
      <div class="panel" data-panel>
        <div class="rows">
          <div class="row"><span class="tag gift">🌹 Rose</span><span class="desc">stab &amp; overlay pop</span></div>
          <div class="row"><span class="tag gift">🕶️ Sunglasses</span><span class="desc">riser + lighting shift</span></div>
          <div class="row"><span class="tag gift">🚀 Rocket</span><span class="desc">drop cue + shoutout</span></div>
        </div>
      </div>

      <!-- Panel 3: mega gift -->
      <div class="panel" data-panel>
        <div class="rows">
          <div class="row"><span class="tag mega">🌌 Universe</span><span class="desc">full track drop + your name on screen</span></div>
        </div>
      </div>
    </div>
  </div>
</div>

<script>
  const panels = document.querySelectorAll('[data-panel]');
  let i = 0;
  panels[0].classList.add('active');
  setInterval(() => {
    panels[i].classList.remove('active');
    i = (i + 1) % panels.length;
    panels[i].classList.add('active');
  }, 6000);
</script>

</body>
</html>****
