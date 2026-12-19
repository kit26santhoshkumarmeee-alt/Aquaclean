<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AQUACLEAN | Smart River Cleaning</title>
<style>
:root{--navy:#082b3a;--blue:#087e8b;--cyan:#20c5c7;--mint:#dff8f3;--ink:#163542;--muted:#617984;--white:#fff;--bg:#f3faf9;--orange:#f2a541}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;font-family:Inter,Segoe UI,Arial,sans-serif;color:var(--ink);background:var(--bg);line-height:1.6}
header{position:sticky;top:0;z-index:10;background:#ffffffed;backdrop-filter:blur(12px);border-bottom:1px solid #dcebe9}
.nav{max-width:1120px;margin:auto;padding:13px 22px;display:flex;align-items:center;justify-content:space-between;gap:18px}
.brand{font-size:1.25rem;font-weight:900;letter-spacing:1px;color:var(--navy)}.brand span{color:var(--blue)}
nav{display:flex;gap:19px;flex-wrap:wrap}nav a{color:var(--ink);text-decoration:none;font-size:.92rem;font-weight:650}nav a:hover{color:var(--blue)}
.hero{background:radial-gradient(circle at 80% 20%,#1e9eaa 0,#0c6678 28%,#082b3a 72%);color:white;padding:86px 22px 76px;overflow:hidden}
.hero-inner{max-width:1120px;margin:auto;display:grid;grid-template-columns:1.2fr .8fr;gap:35px;align-items:center}
.eyebrow{display:inline-block;border:1px solid #8be3df;border-radius:30px;padding:5px 13px;color:#bffaf1;font-size:.82rem;font-weight:700}
h1{font-size:clamp(2.6rem,6vw,4.7rem);line-height:1.02;margin:20px 0 15px;letter-spacing:-2px}
.hero p{font-size:1.08rem;color:#d4eeef;max-width:650px}
.actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:26px}.btn{display:inline-block;border:0;border-radius:10px;padding:12px 19px;font-weight:800;text-decoration:none;cursor:pointer;font-size:.95rem}.primary{background:var(--cyan);color:#052e3b}.secondary{border:1px solid #a6dfe0;color:white;background:transparent}
.robot{min-height:270px;display:grid;place-items:center}.water-art{width:min(100%,360px);height:260px;border:1px solid #a5ece5;border-radius:28px;background:linear-gradient(160deg,#c9fbef22,#ffffff0a);position:relative;overflow:hidden;box-shadow:0 25px 70px #001a2b55}
.wave{position:absolute;left:-10%;width:120%;height:95px;bottom:0;border-radius:50% 50% 0 0;background:#21b7bb55}.wave.two{bottom:25px;background:#74e5d755;transform:rotate(-5deg)}
.boat{position:absolute;left:50%;top:45%;transform:translate(-50%,-50%);width:210px;height:80px}.hull{position:absolute;bottom:0;width:210px;height:45px;background:#d5f6ee;border-radius:8px 8px 45px 45px;clip-path:polygon(0 0,100% 0,82% 100%,18% 100%)}.deck{position:absolute;left:38px;top:10px;width:135px;height:28px;background:#0c5365;border-radius:8px}.belt{position:absolute;left:65px;top:-17px;width:85px;height:48px;border:7px solid #f2c36e;border-radius:7px;transform:rotate(-15deg)}.sensor{position:absolute;right:30px;top:-12px;width:14px;height:14px;background:#20c5c7;border-radius:50%;box-shadow:0 0 0 8px #20c5c733}
.float{position:absolute;font-size:1.35rem;opacity:.9}.f1{left:14%;top:28%}.f2{right:16%;top:20%}.f3{left:25%;bottom:25%}
section{padding:72px 22px}.wrap{max-width:1120px;margin:auto}.section-head{text-align:center;max-width:720px;margin:0 auto 36px}.kicker{color:var(--blue);font-size:.78rem;font-weight:900;letter-spacing:1.7px;text-transform:uppercase}.section-head h2{font-size:clamp(1.8rem,4vw,2.7rem);line-height:1.15;color:var(--navy);margin:8px 0}.section-head p{color:var(--muted);margin:0}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}.card{background:white;border:1px solid #e0eeeb;border-radius:17px;padding:23px;box-shadow:0 8px 24px #0b4a5510}.icon{font-size:1.8rem}.card h3{margin:10px 0 6px;color:var(--navy)}.card p{margin:0;color:var(--muted)}
.split{display:grid;grid-template-columns:1fr 1fr;gap:36px;align-items:center}.panel{background:#e4f7f3;border-radius:22px;padding:28px}.panel h3{color:var(--navy);margin-top:0}.step{display:flex;gap:14px;margin:18px 0}.num{flex:0 0 34px;height:34px;border-radius:50%;display:grid;place-items:center;background:var(--blue);color:white;font-weight:900}.step p{margin:2px 0;color:var(--muted)}
.dark{background:var(--navy);color:white}.dark .section-head h2{color:white}.dark .section-head p{color:#b7d2d6}.dashboard{display:grid;grid-template-columns:repeat(4,1fr);gap:15px}.metric{background:#104354;border:1px solid #286171;border-radius:16px;padding:20px}.metric small{color:#b7d6d9;font-weight:700}.metric strong{display:block;font-size:2rem;margin:8px 0 0;color:white}.metric em{font-style:normal;color:#9be8d9;font-size:.8rem}.meter{height:9px;background:#315e69;border-radius:10px;margin-top:12px;overflow:hidden}.meter span{display:block;height:100%;background:var(--cyan);width:35%;border-radius:10px}
.status{margin-top:18px;padding:15px 18px;border-radius:12px;background:#124c4c;border:1px solid #2a8278;color:#d5fff4}.status.warning{background:#604319;border-color:#b88638;color:#fff0ce}.status.critical{background:#632d35;border-color:#b75d6a;color:#ffe2e5}
.controls{display:flex;gap:10px;flex-wrap:wrap;margin-top:20px}.controls button{background:#e2f8f4;color:#073344}.controls button:hover{background:#bff0e7}
.note{font-size:.85rem;color:#a8cbd0;margin-top:18px}
.sdg{display:flex;align-items:center;gap:22px;background:#e1f6ef;padding:24px;border-radius:18px}.sdg-badge{background:#26a96c;color:white;font-weight:900;font-size:2rem;width:76px;height:76px;border-radius:12px;display:grid;place-items:center;flex-shrink:0}
footer{background:#061f2b;color:#c3d8dc;padding:28px 22px;text-align:center}footer strong{color:white}
@media(max-width:780px){.hero-inner,.split{grid-template-columns:1fr}.robot{min-height:230px}.grid{grid-template-columns:1fr 1fr}.dashboard{grid-template-columns:1fr 1fr}nav{gap:10px}.nav{align-items:flex-start;flex-direction:column}}
@media(max-width:480px){.grid,.dashboard{grid-template-columns:1fr}.hero{padding-top:58px}section{padding:55px 17px}nav a{font-size:.83rem}.sdg{align-items:flex-start;flex-direction:column}}
</style>
</head>
<body>
<header><div class="nav"><div class="brand">AQUA<span>CLEAN</span></div><nav>
<a href="#about">About</a><a href="#working">How it works</a><a href="#components">Components</a><a href="#dashboard">Dashboard</a><a href="#sdg">SDG 6</a>
</nav></div></header>
<main>
<section class="hero">
<div class="hero-inner"><div>
<span class="eyebrow">SDG 6 · CLEAN WATER AND SANITATION</span>
<h1>Cleaner rivers.<br>Smarter future.</h1>
<p>AQUACLEAN is a smart IoT-based river cleaning concept designed to collect floating waste and monitor bin status and water indicators.</p>
<div class="actions"><a class="btn primary" href="#dashboard">Explore Dashboard</a><a class="btn secondary" href="#working">Discover the Prototype</a></div>
<p style="font-size:.88rem;margin-top:22px">Team: <strong>SUSTAIN SPARK</strong> · Project presenter: <strong>Santhosh Kumar .M – EEE</strong></p>
</div>
<div class="robot"><div class="water-art"><span class="float f1">♻️</span><span class="float f2">🧴</span><span class="float f3">🍃</span><div class="boat"><div class="belt"></div><div class="deck"></div><div class="hull"></div><div class="sensor"></div></div><div class="wave two"></div><div class="wave"></div></div></div>
</div></section>
<section id="about"><div class="wrap"><div class="section-head"><span class="kicker">The challenge</span><h2>Why AQUACLEAN?</h2><p>Floating plastic waste affects river ecosystems, aquatic life and riverside communities.</p></div>
<div class="grid">
<div class="card"><div class="icon">🧴</div><h3>River pollution</h3><p>Plastic bottles, bags and wrappers can accumulate on river surfaces.</p></div>
<div class="card"><div class="icon">🧤</div><h3>Manual cleaning</h3><p>Periodic manual cleanup can be labour-intensive, slow and provide limited monitoring data.</p></div>
<div class="card"><div class="icon">📡</div><h3>Our proposed gap</h3><p>A compact, low-cost monitored robot concept that collects waste and alerts operators.</p></div>
</div></div></section>
<section id="working"><div class="wrap"><div class="section-head"><span class="kicker">Methodology</span><h2>How the system works</h2><p>A simple flow from sensing to collection and monitoring.</p></div>
<div class="split"><div class="panel"><h3>System flow</h3>
<div class="step"><span class="num">1</span><p><strong>Detect</strong><br>Sensors monitor bin fill and water indicators.</p></div>
<div class="step"><span class="num">2</span><p><strong>Process</strong><br>ESP32 receives sensor information and controls the system.</p></div>
<div class="step"><span class="num">3</span><p><strong>Collect</strong><br>Motor driver operates movement and conveyor collection.</p></div>
<div class="step"><span class="num">4</span><p><strong>Notify</strong><br>Wi-Fi dashboard displays status and bin alerts.</p></div></div>
<div><h3 style="color:var(--navy)">Key objectives</h3><ul style="padding-left:20px;color:var(--muted)"><li>Collect floating waste automatically.</li><li>Send warning at 90% bin fill and critical alert at 100%.</li><li>Monitor turbidity, temperature and pH.</li><li>Support cleaner rivers and safer cleanup.</li></ul><p style="color:var(--muted)">Design considerations include low cost, waterproofing, safety, battery life and locally available parts.</p></div></div></div></section>
<section id="components"><div class="wrap"><div class="section-head"><span class="kicker">Prototype design</span><h2>Main components</h2><p>The proposed system combines collection hardware with sensing and IoT monitoring.</p></div>
<div class="grid">
<div class="card"><div class="icon">🧠</div><h3>ESP32 + Motor Driver</h3><p>Processes sensor inputs and controls motors and conveyor operation.</p></div>
<div class="card"><div class="icon">🛟</div><h3>Floating Hull + Conveyor</h3><p>Floating pontoons support the platform; conveyor guides waste into the basket.</p></div>
<div class="card"><div class="icon">📏</div><h3>Ultrasonic Sensor</h3><p>Measures the waste-bin fill level for warning and critical alerts.</p></div>
<div class="card"><div class="icon">💧</div><h3>Turbidity Sensor</h3><p>Provides a water-cloudiness indicator for monitoring.</p></div>
<div class="card"><div class="icon">🌡️</div><h3>Temperature / pH</h3><p>Planned water indicators for observing water conditions.</p></div>
<div class="card"><div class="icon">📍</div><h3>GPS + Wi-Fi</h3><p>GPS is listed in the prototype components; Wi-Fi connects ESP32 to the dashboard.</p></div>
</div></div></section>
<section id="dashboard" class="dark"><div class="wrap"><div class="section-head"><span class="kicker" style="color:#8be8df">Interactive demo</span><h2>Monitoring dashboard</h2><p>Sample values demonstrate how the AQUACLEAN dashboard could display system status.</p></div>
<div class="dashboard">
<div class="metric"><small>Waste bin fill</small><strong id="fill">68%</strong><em id="fillLabel">Normal level</em><div class="meter"><span id="fillBar" style="width:68%"></span></div></div>
<div class="metric"><small>Turbidity</small><strong id="turbidity">24 NTU</strong><em>Demo reading</em></div>
<div class="metric"><small>Water temperature</small><strong id="temp">27°C</strong><em>Demo reading</em></div>
<div class="metric"><small>pH indicator</small><strong id="ph">7.1</strong><em>Demo reading</em></div>
</div>
<div id="alert" class="status">● SYSTEM STATUS: Normal — bin level below warning threshold.</div>
<div class="controls"><button class="btn" onclick="setFill(68)">Normal demo</button><button class="btn" onclick="setFill(90)">Test 90% warning</button><button class="btn" onclick="setFill(100)">Test 100% critical</button><button class="btn" onclick="setFill(35)">Reset demo</button></div>
<p class="note">Important: This is a front-end demonstration using simulated values. It is not connected to a physical ESP32 or live sensors. Physical testing, sensor calibration and real-time integration are future work.</p>
</div></section>
<section id="sdg"><div class="wrap"><div class="section-head"><span class="kicker">Sustainable development</span><h2>Aligned with SDG 6</h2><p>Clean Water and Sanitation</p></div>
<div class="sdg"><div class="sdg-badge">6</div><div><h3 style="margin:0;color:var(--navy)">Target 6.3 and 6.6</h3><p style="margin:5px 0 0;color:var(--muted)">AQUACLEAN aims to support pollution reduction and protection of water-related ecosystems. It is also linked to SDG 14 (Life Below Water), SDG 11 and SDG 13.</p></div></div>
<div class="grid" style="margin-top:20px">
<div class="card"><h3>Social impact</h3><p>Cleaner rivers for riverside communities and safer, less manual cleanup.</p></div>
<div class="card"><h3>Environmental impact</h3><p>Less floating waste and better protection of aquatic life.</p></div>
<div class="card"><h3>Economic impact</h3><p>Potential to reduce cleanup labour and scale to more rivers and fleets.</p></div>
</div></div></section>
</main>
<footer><strong>AQUACLEAN</strong> · SUSTAIN SPARK<br>Smart IoT-Based River Cleaning and Waste Monitoring System<br><small>Student digital prototype showcase · All dashboard readings are simulated</small></footer>
<script>
function setFill(value){
 const fill=document.getElementById('fill'),bar=document.getElementById('fillBar'),label=document.getElementById('fillLabel'),alert=document.getElementById('alert');
 fill.textContent=value+'%';bar.style.width=value+'%';
 alert.className='status';
 if(value>=100){label.textContent='Critical level';alert.classList.add('critical');alert.textContent='● CRITICAL ALERT: Bin is 100% full. Operator attention required.'}
 else if(value>=90){label.textContent='Warning level';alert.classList.add('warning');alert.textContent='● WARNING: Bin has reached 90% capacity. Plan to empty the basket.'}
 else{label.textContent='Normal level';alert.textContent='● SYSTEM STATUS: Normal — bin level below warning threshold.'}
}
</script>
</body></html>
