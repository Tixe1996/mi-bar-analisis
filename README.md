<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Duelo del Mes — Pygmy 25 vs Mr Barbot</title>
<link href="https://fonts.googleapis.com/css2?family=Black+Han+Sans&family=IBM+Plex+Mono:wght@300;400;600;700&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #0d0d0d;
  --s1: #111;
  --s2: #1a1a1a;
  --border: #2a2a2a;
  --gold: #f5a623;
  --gold2: #ffd060;
  --ice: #4fc3f7;
  --ice2: #b3e5fc;
  --red: #ff4444;
  --green: #00e676;
  --muted: #666;
  --text: #f0f0f0;
}
* { margin:0; padding:0; box-sizing:border-box; }
body { background:var(--bg); color:var(--text); font-family:'IBM Plex Mono',monospace; }

/* HERO */
.hero {
  position:relative;
  overflow:hidden;
  padding:60px 24px 40px;
  text-align:center;
  border-bottom:1px solid var(--border);
}
.hero::before {
  content:'';
  position:absolute;
  inset:0;
  background: radial-gradient(ellipse 60% 50% at 30% 50%, rgba(245,166,35,0.08), transparent),
              radial-gradient(ellipse 60% 50% at 70% 50%, rgba(79,195,247,0.08), transparent);
  pointer-events:none;
}
.vs-badge {
  display:inline-block;
  font-size:11px;
  letter-spacing:4px;
  text-transform:uppercase;
  color:var(--muted);
  margin-bottom:16px;
}
.hero-title {
  font-family:'Black Han Sans', sans-serif;
  font-size:clamp(36px,8vw,90px);
  line-height:1;
  margin-bottom:8px;
  letter-spacing:-1px;
}
.hero-title .t-gold { color:var(--gold); }
.hero-title .t-vs { color:#333; font-size:0.5em; vertical-align:middle; margin:0 8px; }
.hero-title .t-ice { color:var(--ice); }

.hero-sub { font-size:12px; color:var(--muted); letter-spacing:2px; text-transform:uppercase; margin-bottom:30px; }

/* CONFIG */
.config {
  display:flex;
  justify-content:center;
  flex-wrap:wrap;
  gap:16px;
  padding:24px;
  background:var(--s1);
  border-bottom:1px solid var(--border);
}
.cfg { display:flex; align-items:center; gap:10px; }
.cfg label { font-size:10px; letter-spacing:2px; text-transform:uppercase; color:var(--muted); }
.cfg input {
  background:var(--s2);
  border:1px solid var(--border);
  border-radius:4px;
  color:var(--text);
  font-family:'IBM Plex Mono',monospace;
  font-size:13px;
  padding:6px 10px;
  width:100px;
  outline:none;
}
.cfg input:focus { border-color:var(--gold); }
.btn {
  background:var(--gold);
  border:none;
  color:#000;
  padding:8px 20px;
  border-radius:4px;
  font-family:'IBM Plex Mono',monospace;
  font-size:11px;
  font-weight:700;
  letter-spacing:2px;
  text-transform:uppercase;
  cursor:pointer;
}
.btn:hover { background:var(--gold2); }

/* LAYOUT */
.main { max-width:1200px; margin:0 auto; padding:40px 24px; }

/* DUEL HEADER */
.duel-row {
  display:grid;
  grid-template-columns:1fr auto 1fr;
  gap:0;
  margin-bottom:32px;
  border:1px solid var(--border);
  border-radius:12px;
  overflow:hidden;
}
.duel-side {
  padding:28px;
}
.duel-side.left { border-right:1px solid var(--border); }
.duel-side.right { border-left:1px solid var(--border); }
.duel-center {
  display:flex;
  align-items:center;
  justify-content:center;
  padding:0 20px;
  background:var(--s1);
  font-family:'Black Han Sans',sans-serif;
  font-size:22px;
  color:var(--muted);
}
.machine-name {
  font-family:'Black Han Sans',sans-serif;
  font-size:clamp(18px,3vw,28px);
  margin-bottom:4px;
}
.machine-ref { font-size:10px; color:var(--muted); letter-spacing:2px; margin-bottom:16px; }
.machine-type {
  font-size:10px;
  letter-spacing:2px;
  text-transform:uppercase;
  padding:4px 10px;
  border-radius:3px;
  display:inline-block;
  margin-bottom:16px;
}
.type-gold { background:rgba(245,166,35,.15); color:var(--gold); border:1px solid rgba(245,166,35,.3); }
.type-ice { background:rgba(79,195,247,.15); color:var(--ice); border:1px solid rgba(79,195,247,.3); }

.spec-row { display:flex; justify-content:space-between; padding:7px 0; border-bottom:1px solid var(--border); font-size:12px; }
.spec-row:last-child { border-bottom:none; }
.spec-key { color:var(--muted); }
.spec-val-gold { color:var(--gold); font-weight:600; }
.spec-val-ice { color:var(--ice); font-weight:600; }

/* SECTION */
.sec { margin-bottom:40px; }
.sec-label {
  font-size:10px;
  letter-spacing:4px;
  text-transform:uppercase;
  color:var(--muted);
  margin-bottom:20px;
  display:flex;
  align-items:center;
  gap:12px;
}
.sec-label::after { content:''; flex:1; height:1px; background:var(--border); }

/* BATTLE BARS */
.battle-item {
  display:grid;
  grid-template-columns:180px 1fr auto 1fr 180px;
  align-items:center;
  gap:12px;
  margin-bottom:16px;
}
@media(max-width:700px) {
  .battle-item { grid-template-columns:1fr; text-align:center; }
  .bar-left, .bar-right { display:none; }
}
.battle-label { font-size:11px; letter-spacing:1px; text-transform:uppercase; color:var(--muted); }
.battle-label.right { text-align:right; }
.battle-val-gold { font-size:18px; font-weight:700; color:var(--gold); }
.battle-val-ice { font-size:18px; font-weight:700; color:var(--ice); }
.battle-center-label {
  font-size:9px;
  letter-spacing:2px;
  text-transform:uppercase;
  color:#444;
  text-align:center;
  white-space:nowrap;
}

.bar-track {
  height:10px;
  background:var(--s2);
  border-radius:5px;
  overflow:hidden;
  position:relative;
}
.bar-fill-gold {
  height:100%;
  background:linear-gradient(90deg, rgba(245,166,35,.4), var(--gold));
  border-radius:5px;
  float:right;
  transition:width 1s ease;
}
.bar-fill-ice {
  height:100%;
  background:linear-gradient(90deg, var(--ice), rgba(79,195,247,.4));
  border-radius:5px;
  transition:width 1s ease;
}

/* MONTH TABLE */
.month-grid {
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:20px;
  margin-bottom:32px;
}
@media(max-width:640px) { .month-grid { grid-template-columns:1fr; } }

.month-card {
  border:1px solid var(--border);
  border-radius:10px;
  overflow:hidden;
}
.month-card-header {
  padding:16px 20px;
  display:flex;
  align-items:center;
  gap:12px;
}
.mch-gold { background:rgba(245,166,35,.08); border-bottom:1px solid rgba(245,166,35,.2); }
.mch-ice { background:rgba(79,195,247,.08); border-bottom:1px solid rgba(79,195,247,.2); }
.month-card-name { font-family:'Black Han Sans',sans-serif; font-size:18px; }
.month-card-role { font-size:10px; letter-spacing:2px; color:var(--muted); text-transform:uppercase; }

.month-card table { width:100%; border-collapse:collapse; }
.month-card th {
  font-size:9px; letter-spacing:2px; text-transform:uppercase;
  color:var(--muted); padding:8px 16px; text-align:left;
  border-bottom:1px solid var(--border); background:var(--s1);
}
.month-card td { padding:10px 16px; font-size:12px; border-bottom:1px solid rgba(255,255,255,.04); }
.month-card tr:hover td { background:rgba(255,255,255,.02); }
.val-gold { color:var(--gold); font-weight:600; }
.val-ice { color:var(--ice); font-weight:600; }
.val-green { color:var(--green); font-weight:600; }
.val-red { color:var(--red); font-weight:600; }
.val-muted { color:var(--muted); }

/* WINNER BANNER */
.winner-banner {
  border-radius:12px;
  padding:40px;
  text-align:center;
  position:relative;
  overflow:hidden;
  margin-bottom:32px;
}
.winner-banner::before {
  content:'';
  position:absolute; inset:0;
  background:radial-gradient(ellipse 80% 60% at 50% 50%, rgba(0,230,118,.06), transparent);
  pointer-events:none;
}
.winner-banner { border:1px solid rgba(0,230,118,.2); background:var(--s1); }
.winner-crown { font-size:52px; margin-bottom:12px; }
.winner-title { font-family:'Black Han Sans',sans-serif; font-size:clamp(20px,4vw,36px); color:var(--green); margin-bottom:8px; }
.winner-sub { font-size:12px; color:var(--muted); max-width:600px; margin:0 auto 24px; line-height:1.8; }

.kpi-row { display:flex; justify-content:center; gap:40px; flex-wrap:wrap; }
.kpi { text-align:center; }
.kpi-val { font-family:'Black Han Sans',sans-serif; font-size:32px; }
.kpi-gold { color:var(--gold); }
.kpi-ice { color:var(--ice); }
.kpi-green { color:var(--green); }
.kpi-label { font-size:9px; letter-spacing:2px; text-transform:uppercase; color:var(--muted); margin-top:4px; }

/* USAR JUNTOS */
.combo-card {
  background:linear-gradient(135deg, rgba(245,166,35,.05), rgba(79,195,247,.05));
  border:1px solid var(--border);
  border-radius:12px;
  padding:32px;
}
.combo-title { font-family:'Black Han Sans',sans-serif; font-size:24px; margin-bottom:8px; }
.combo-title span:first-child { color:var(--gold); }
.combo-title span:last-child { color:var(--ice); }

.combo-steps {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
  gap:16px;
  margin-top:20px;
}
.combo-step {
  background:var(--s2);
  border-radius:8px;
  padding:16px;
}
.combo-step-num { font-size:28px; font-weight:700; color:#333; margin-bottom:8px; }
.combo-step-title { font-size:13px; font-weight:600; margin-bottom:4px; }
.combo-step-desc { font-size:11px; color:var(--muted); line-height:1.6; }

@keyframes fadeUp {
  from { opacity:0; transform:translateY(20px); }
  to { opacity:1; transform:translateY(0); }
}
.animate { animation:fadeUp .6s ease both; }
.d1{animation-delay:.1s} .d2{animation-delay:.2s} .d3{animation-delay:.3s} .d4{animation-delay:.4s} .d5{animation-delay:.5s}
</style>
</head>
<body>

<!-- HERO -->
<div class="hero">
  <p class="vs-badge">⚡ Duelo del mes — Bar/Pub Fijo · Barriles 16L</p>
  <div class="hero-title">
    <span class="t-gold">PYGMY 25</span>
    <span class="t-vs">VS</span>
    <span class="t-ice">MR BARBOT</span>
  </div>
  <p class="hero-sub">Máquina de frío activo · vs · Nevera vitrina pasiva</p>
</div>

<!-- CONFIG -->
<div class="config">
  <div class="cfg"><label>€/kWh</label><input type="number" id="kwh" value="0.18" step="0.01" min="0.05"></div>
  <div class="cfg"><label>Horas/día</label><input type="number" id="hours" value="12" step="1" min="1" max="24"></div>
  <div class="cfg"><label>Barriles/sem</label><input type="number" id="bweek" value="5" step="1" min="1"></div>
  <div class="cfg"><label>Coste barril €</label><input type="number" id="bcost" value="55" step="5"></div>
  <div class="cfg"><label>Precio pinta €</label><input type="number" id="pprice" value="3.50" step="0.25"></div>
  <button class="btn" onclick="go()">↻ Calcular</button>
</div>

<div class="main">

  <!-- DUEL HEADER SPECS -->
  <div class="duel-row animate d1">
    <div class="duel-side left">
      <div class="machine-type type-gold">🍺 Bloque Térmico Activo</div>
      <div class="machine-name" style="color:var(--gold)">Lindr Pygmy 25</div>
      <div class="machine-ref">PK0166 · 437,41€ (sin IVA) · 529,27€ (con IVA)</div>
      <div class="spec-row"><span class="spec-key">Potencia</span><span class="spec-val-gold">~130 W</span></div>
      <div class="spec-row"><span class="spec-key">Función</span><span class="spec-val-gold">Enfría EN flujo</span></div>
      <div class="spec-row"><span class="spec-key">Caudal</span><span class="spec-val-gold">25–35 L/h</span></div>
      <div class="spec-row"><span class="spec-key">Temp. servicio</span><span class="spec-val-gold">3–5°C exactos</span></div>
      <div class="spec-row"><span class="spec-key">Eficiencia</span><span class="spec-val-gold">+45% vs entrada</span></div>
      <div class="spec-row"><span class="spec-key">Tiempo listo</span><span class="spec-val-gold">5–8 min</span></div>
    </div>
    <div class="duel-center">VS</div>
    <div class="duel-side right">
      <div class="machine-type type-ice">🧊 Nevera Vitrina Pasiva</div>
      <div class="machine-name" style="color:var(--ice)">Mr Barbot 62cm</div>
      <div class="machine-ref">30L · 294,99€ (IVA incl.) · Éco-part. 12,23€</div>
      <div class="spec-row"><span class="spec-key">Potencia</span><span class="spec-val-ice">~65 W</span></div>
      <div class="spec-row"><span class="spec-key">Función</span><span class="spec-val-ice">Enfría en estático</span></div>
      <div class="spec-row"><span class="spec-key">Capacidad</span><span class="spec-val-ice">30L (1 barril 16L)</span></div>
      <div class="spec-row"><span class="spec-key">Temp. interior</span><span class="spec-val-ice">4–8°C</span></div>
      <div class="spec-row"><span class="spec-key">Potencia frío</span><span class="spec-val-ice">Convección aire</span></div>
      <div class="spec-row"><span class="spec-key">Tiempo listo</span><span class="spec-val-ice">10–14h barril</span></div>
    </div>
  </div>

  <!-- BATTLE BARS -->
  <div class="sec animate d2">
    <div class="sec-label">⚔️ Comparativa directa — 1 mes</div>
    <div id="battleBars"></div>
  </div>

  <!-- MONTH DETAIL TABLES -->
  <div class="sec animate d3">
    <div class="sec-label">📊 Detalle mensual completo (30 días)</div>
    <div class="month-grid">
      <div class="month-card">
        <div class="month-card-header mch-gold">
          <span style="font-size:28px">🔥</span>
          <div>
            <div class="month-card-name" style="color:var(--gold)">Pygmy 25</div>
            <div class="month-card-role">Máquina de frío activo</div>
          </div>
        </div>
        <table><thead><tr><th>Concepto</th><th>Valor</th></tr></thead>
        <tbody id="pygmyTable"></tbody></table>
      </div>
      <div class="month-card">
        <div class="month-card-header mch-ice">
          <span style="font-size:28px">❄️</span>
          <div>
            <div class="month-card-name" style="color:var(--ice)">Mr Barbot</div>
            <div class="month-card-role">Nevera vitrina pasiva</div>
          </div>
        </div>
        <table><thead><tr><th>Concepto</th><th>Valor</th></tr></thead>
        <tbody id="barbotTable"></tbody></table>
      </div>
    </div>
  </div>

  <!-- WINNER -->
  <div class="winner-banner animate d4" id="winnerBanner"></div>

  <!-- USAR JUNTOS -->
  <div class="combo-card animate d5">
    <div class="combo-title">
      <span>PYGMY 25</span> <span style="color:#555">+</span> <span>MR BARBOT</span>
      <span style="font-family:'IBM Plex Mono',monospace;font-size:14px;color:var(--muted);font-weight:400"> — Setup profesional ideal</span>
    </div>
    <p style="font-size:12px;color:var(--muted);line-height:1.7">Los dos juntos no se compiten — se <strong style="color:var(--text)">complementan perfectamente</strong> para un bar con 4–6 barriles/semana.</p>
    <div class="combo-steps">
      <div class="combo-step">
        <div class="combo-step-num" style="color:rgba(79,195,247,.3)">01</div>
        <div class="combo-step-title" style="color:var(--ice)">Mr Barbot — Pre-enfriado</div>
        <div class="combo-step-desc">El barril siguiente (y el actual de reserva) se mantienen a 5–7°C dentro de la nevera. Rotación continua sin cortes de servicio.</div>
      </div>
      <div class="combo-step">
        <div class="combo-step-num" style="color:rgba(245,166,35,.3)">02</div>
        <div class="combo-step-title" style="color:var(--gold)">Pygmy 25 — Servicio perfecto</div>
        <div class="combo-step-desc">La cerveza pasa por el bloque térmico justo antes de ser servida. Temperatura exacta 3°C, espuma controlada, calidad profesional.</div>
      </div>
      <div class="combo-step">
        <div class="combo-step-num" style="color:rgba(0,230,118,.3)">03</div>
        <div class="combo-step-title" style="color:var(--green)">Resultado</div>
        <div class="combo-step-desc">Servicio continuo 12–16h/día sin interrupciones. Temperatura perfecta en cada pinta. Mínimo consumo eléctrico total.</div>
      </div>
      <div class="combo-step">
        <div class="combo-step-num" style="color:rgba(255,68,68,.3)">04</div>
        <div class="combo-step-title" style="color:#ff8a65">Coste combo/mes</div>
        <div class="combo-step-desc" id="comboCost">Calculando...</div>
      </div>
    </div>
  </div>

</div>

<div style="text-align:center;padding:30px;font-size:10px;color:#333;letter-spacing:1px">
  Pygmy 25 ~130W estimado · Mr Barbot ~65W estimado · Barril 16L = 106 pintas 150ml
</div>

<script>
const PW = 130, BW = 65;
const fmt = (n,d=2) => n.toFixed(d).replace('.',',');

function row(label, val, cls) {
  return `<tr><td class="val-muted" style="font-size:11px">${label}</td><td class="${cls}">${val}</td></tr>`;
}

function battleBar(label, pygmyVal, barbotVal, unit, lowerIsBetter=false) {
  const max = Math.max(pygmyVal, barbotVal);
  const pw = Math.round((pygmyVal/max)*100);
  const bw = Math.round((barbotVal/max)*100);
  const pWinner = lowerIsBetter ? pygmyVal <= barbotVal : pygmyVal >= barbotVal;
  return `
  <div class="battle-item" style="margin-bottom:20px">
    <div>
      <div class="battle-val-gold">${fmt(pygmyVal)} ${unit}</div>
      <div class="battle-label">${pWinner?'🏆':''} Pygmy 25</div>
    </div>
    <div class="bar-track"><div class="bar-fill-gold" style="width:${pw}%"></div></div>
    <div class="battle-center-label">${label}</div>
    <div class="bar-track"><div class="bar-fill-ice" style="width:${bw}%"></div></div>
    <div style="text-align:right">
      <div class="battle-val-ice">${fmt(barbotVal)} ${unit}</div>
      <div class="battle-label right">${!pWinner?'🏆':''} Mr Barbot</div>
    </div>
  </div>`;
}

function go() {
  const kwh = parseFloat(document.getElementById('kwh').value)||0.18;
  const hours = parseFloat(document.getElementById('hours').value)||12;
  const bweek = parseFloat(document.getElementById('bweek').value)||5;
  const bcost = parseFloat(document.getElementById('bcost').value)||55;
  const pprice = parseFloat(document.getElementById('pprice').value)||3.5;

  const days = 30;
  const pintasPerBarrel = Math.floor(16000/150);
  const revenuePerBarrel = pintasPerBarrel * pprice;
  const barrelMargin = revenuePerBarrel - bcost;
  const barrelsMonth = bweek / 7 * days;

  // Monthly kWh
  const pKwh = (PW * hours * days) / 1000;
  const bKwh = (BW * hours * days) / 1000;
  const pCost = pKwh * kwh;
  const bCost = bKwh * kwh;

  const totalRevenue = barrelsMonth * revenuePerBarrel;
  const totalBarrelCost = barrelsMonth * bcost;
  const pProfit = totalRevenue - totalBarrelCost - pCost;
  const bProfit = totalRevenue - totalBarrelCost - bCost;
  const costDiff = pCost - bCost;
  const profitDiff = pProfit - bProfit;

  // ROI months
  const pRoi = 529.27 / (pProfit / 1); // months
  const bRoi = 294.99 / (bProfit / 1);

  // Battle bars
  document.getElementById('battleBars').innerHTML = 
    battleBar('CONSUMO MENSUAL kWh', pKwh, bKwh, 'kWh', true) +
    battleBar('COSTE ELÉCTRICO €/mes', pCost, bCost, '€', true) +
    battleBar('POTENCIA W', PW, BW, 'W', true) +
    battleBar('PRECIO EQUIPO €', 529.27, 294.99, '€', true) +
    battleBar('TEMP. SERVICIO (°C min)', 3, 4, '°C', true) +
    battleBar('TIEMPO ARRANQUE (min)', 7, 720, 'min', true);

  // Pygmy table
  document.getElementById('pygmyTable').innerHTML =
    row('Potencia consumida', '~130 W', 'val-gold') +
    row('kWh en 30 días', fmt(pKwh)+' kWh', 'val-gold') +
    row('Coste electricidad/mes', fmt(pCost)+' €', 'val-gold') +
    row('Precio equipo (IVA)', '529,27 €', 'val-muted') +
    row('Función principal', 'Enfría en flujo al servir', 'val-muted') +
    row('Temperatura servicio', '3°C exactos', 'val-gold') +
    row('Tiempo listo', '5–8 minutos', 'val-gold') +
    row('Nº barriles simultáneos', 'Ilimitado (flujo)', 'val-gold') +
    row('Barriles/mes servidos', fmt(barrelsMonth,1), 'val-muted') +
    row('Ingresos brutos/mes', fmt(totalRevenue,0)+' €', 'val-green') +
    row('Costes barriles/mes', fmt(totalBarrelCost,0)+' €', 'val-red') +
    row('Beneficio bruto/mes', fmt(pProfit,0)+' €', 'val-green') +
    row('ROI equipo estimado', fmt(pRoi,1)+' meses', 'val-muted') +
    row('✓ Ideal para', 'Servicio perfecto 3°C', 'val-gold');

  // Barbot table
  document.getElementById('barbotTable').innerHTML =
    row('Potencia consumida', '~65 W', 'val-ice') +
    row('kWh en 30 días', fmt(bKwh)+' kWh', 'val-ice') +
    row('Coste electricidad/mes', fmt(bCost)+' €', 'val-ice') +
    row('Precio equipo (IVA)', '294,99 €', 'val-muted') +
    row('Función principal', 'Almacena barril frío', 'val-muted') +
    row('Temperatura interior', '4–8°C', 'val-ice') +
    row('Tiempo enfriar barril', '10–14 horas', 'val-red') +
    row('Nº barriles simultáneos', '1 barril (16L)', 'val-red') +
    row('Barriles/mes servidos', fmt(barrelsMonth,1), 'val-muted') +
    row('Ingresos brutos/mes', fmt(totalRevenue,0)+' €', 'val-green') +
    row('Costes barriles/mes', fmt(totalBarrelCost,0)+' €', 'val-red') +
    row('Beneficio bruto/mes', fmt(bProfit,0)+' €', 'val-green') +
    row('ROI equipo estimado', fmt(bRoi,1)+' meses', 'val-muted') +
    row('✓ Ideal para', 'Pre-enfriar + guardar', 'val-ice');

  // Winner
  const elecWinner = bCost < pCost ? 'MR BARBOT gana en consumo' : 'PYGMY 25 gana en consumo';
  document.getElementById('winnerBanner').innerHTML = `
    <div class="winner-crown">🏆</div>
    <div class="winner-title">Conclusión del duelo</div>
    <div class="winner-sub">
      El <strong style="color:var(--ice)">Mr Barbot consume un 50% menos</strong> de electricidad (${fmt(bCost)}€/mes vs ${fmt(pCost)}€/mes).
      Pero el <strong style="color:var(--gold)">Pygmy 25 sirve cerveza a 3°C perfectos</strong> sin pre-enfriar 14 horas y sin límite de barriles simultáneos.
      La diferencia de coste eléctrico es solo <strong style="color:#fff">${fmt(costDiff)}€/mes</strong> — irrelevante frente al margen de 
      <strong style="color:var(--green)">${fmt(barrelMargin,0)}€ por barril</strong>.
      <br><br>
      <strong style="color:#fff">Veredicto: para un bar profesional con ${Math.round(barrelsMonth)} barriles/mes, ninguno es "mejor" — son herramientas distintas.</strong>
    </div>
    <div class="kpi-row">
      <div class="kpi"><div class="kpi-val kpi-ice">${fmt(bCost)}€</div><div class="kpi-label">Elec/mes Barbot</div></div>
      <div class="kpi"><div class="kpi-val kpi-gold">${fmt(pCost)}€</div><div class="kpi-label">Elec/mes Pygmy</div></div>
      <div class="kpi"><div class="kpi-val" style="color:#fff">${fmt(costDiff)}€</div><div class="kpi-label">Diferencia/mes</div></div>
      <div class="kpi"><div class="kpi-val kpi-green">${fmt(barrelMargin,0)}€</div><div class="kpi-label">Margen/barril</div></div>
      <div class="kpi"><div class="kpi-val kpi-green">${fmt(bProfit,0)}€</div><div class="kpi-label">Beneficio bruto/mes</div></div>
    </div>
  `;

  // Combo cost
  const comboCostMonth = pCost + bCost;
  document.getElementById('comboCost').innerHTML =
    `Electricidad total: <strong style="color:var(--gold)">${fmt(pCost)}€</strong> + <strong style="color:var(--ice)">${fmt(bCost)}€</strong> = <strong style="color:#fff">${fmt(comboCostMonth)}€/mes</strong>. Representa el <strong style="color:var(--green)">${fmt(comboCostMonth/(totalRevenue)*100,2)}%</strong> de los ingresos totales. Prácticamente nada.`;
}

go();
</script>
</body>
</html>
