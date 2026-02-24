<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1"/>
<title>SmartHome Controller</title>
<link href="https://fonts.googleapis.com/css2?family=Righteous&family=Nunito:wght@400;600;700;800&display=swap" rel="stylesheet"/>
<style>
  :root {
    --c1: #ff6b6b;
    --c2: #ffd93d;
    --c3: #6bcb77;
    --c4: #4d96ff;
    --bg: #0d0d1a;
    --card: #15152a;
    --border: #2a2a4a;
    --text: #f0f0ff;
    --muted: #7a7a9a;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'Nunito', sans-serif;
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* ── Animated background blobs ── */
  body::before, body::after {
    content: '';
    position: fixed;
    border-radius: 50%;
    filter: blur(80px);
    opacity: 0.12;
    pointer-events: none;
    z-index: 0;
  }
  body::before {
    width: 500px; height: 500px;
    background: radial-gradient(circle, #ff6b6b, #ffd93d);
    top: -100px; left: -100px;
    animation: blob1 8s ease-in-out infinite alternate;
  }
  body::after {
    width: 400px; height: 400px;
    background: radial-gradient(circle, #4d96ff, #6bcb77);
    bottom: -80px; right: -80px;
    animation: blob2 10s ease-in-out infinite alternate;
  }
  @keyframes blob1 { to { transform: translate(60px, 80px) scale(1.2); } }
  @keyframes blob2 { to { transform: translate(-60px, -60px) scale(1.15); } }

  /* ── Wrapper ── */
  .wrap {
    position: relative;
    z-index: 1;
    max-width: 900px;
    margin: 0 auto;
    padding: 24px 16px 60px;
  }

  /* ── Header ── */
  header {
    text-align: center;
    margin-bottom: 32px;
    animation: fadeDown 0.6s ease both;
  }
  header h1 {
    font-family: 'Righteous', sans-serif;
    font-size: clamp(2rem, 6vw, 3.4rem);
    background: linear-gradient(90deg, var(--c1), var(--c2), var(--c3), var(--c4));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-size: 300%;
    animation: shimmer 4s linear infinite;
    letter-spacing: 2px;
  }
  @keyframes shimmer { 0%{background-position:0%} 100%{background-position:300%} }
  header p { color: var(--muted); margin-top: 6px; font-size: 14px; }

  /* ── IP Panel ── */
  .ip-panel {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 20px 24px;
    margin-bottom: 28px;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 12px;
    animation: fadeUp 0.5s 0.1s ease both;
  }
  .ip-panel label {
    font-weight: 700;
    font-size: 13px;
    color: var(--c2);
    text-transform: uppercase;
    letter-spacing: 1px;
    white-space: nowrap;
  }
  .ip-panel input {
    flex: 1;
    min-width: 180px;
    background: #1e1e38;
    border: 1.5px solid var(--border);
    border-radius: 10px;
    padding: 10px 14px;
    color: var(--text);
    font-family: 'Nunito', sans-serif;
    font-size: 15px;
    font-weight: 600;
    outline: none;
    transition: border-color 0.2s;
  }
  .ip-panel input:focus { border-color: var(--c4); }
  .ip-panel input::placeholder { color: var(--muted); }
  .btn-connect {
    padding: 10px 22px;
    background: linear-gradient(135deg, var(--c4), #6bcb77);
    border: none;
    border-radius: 10px;
    color: white;
    font-family: 'Nunito', sans-serif;
    font-weight: 800;
    font-size: 14px;
    cursor: pointer;
    transition: transform 0.15s, opacity 0.15s;
    white-space: nowrap;
  }
  .btn-connect:hover { transform: scale(1.04); opacity: 0.9; }

  .status-bar {
    display: flex;
    align-items: center;
    gap: 8px;
    font-size: 13px;
    margin-top: 8px;
    width: 100%;
  }
  .dot {
    width: 9px; height: 9px;
    border-radius: 50%;
    background: var(--muted);
    flex-shrink: 0;
    transition: background 0.3s;
  }
  .dot.online { background: var(--c3); box-shadow: 0 0 8px var(--c3); animation: pulse 2s infinite; }
  .dot.offline { background: var(--c1); }
  @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.4} }

  /* ── Appliance Grid ── */
  .grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 20px;
  }

  /* ── Appliance Card ── */
  .card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 20px;
    padding: 0;
    overflow: hidden;
    transition: transform 0.2s, box-shadow 0.2s;
    animation: fadeUp 0.5s ease both;
  }
  .card:hover { transform: translateY(-4px); box-shadow: 0 12px 40px rgba(0,0,0,0.4); }
  .card:nth-child(1) { animation-delay: 0.15s; }
  .card:nth-child(2) { animation-delay: 0.22s; }
  .card:nth-child(3) { animation-delay: 0.29s; }
  .card:nth-child(4) { animation-delay: 0.36s; }

  .card-header {
    padding: 16px 20px 14px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 1px solid var(--border);
  }
  .card-title {
    display: flex;
    align-items: center;
    gap: 10px;
  }
  .card-icon {
    font-size: 24px;
    width: 44px; height: 44px;
    border-radius: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .c0 .card-icon { background: rgba(255,107,107,0.15); }
  .c1 .card-icon { background: rgba(255,217,61,0.15); }
  .c2 .card-icon { background: rgba(107,203,119,0.15); }
  .c3 .card-icon { background: rgba(77,150,255,0.15); }

  .card-name {
    font-family: 'Righteous', sans-serif;
    font-size: 18px;
    letter-spacing: 0.5px;
  }
  .c0 .card-name { color: var(--c1); }
  .c1 .card-name { color: var(--c2); }
  .c2 .card-name { color: var(--c3); }
  .c3 .card-name { color: var(--c4); }

  /* Toggle Switch */
  .toggle-wrap { display: flex; align-items: center; gap: 8px; }
  .toggle-label { font-size: 12px; font-weight: 700; text-transform: uppercase; letter-spacing: 1px; }
  .toggle {
    position: relative;
    width: 50px; height: 26px;
  }
  .toggle input { opacity: 0; width: 0; height: 0; }
  .slider {
    position: absolute;
    inset: 0;
    background: #2a2a4a;
    border-radius: 26px;
    cursor: pointer;
    transition: background 0.3s;
  }
  .slider::before {
    content: '';
    position: absolute;
    width: 20px; height: 20px;
    background: white;
    border-radius: 50%;
    left: 3px; top: 3px;
    transition: transform 0.3s;
    box-shadow: 0 2px 6px rgba(0,0,0,0.4);
  }
  .toggle input:checked + .slider { background: var(--c3); }
  .toggle input:checked + .slider::before { transform: translateX(24px); }
  .c0 .toggle input:checked + .slider { background: var(--c1); }
  .c1 .toggle input:checked + .slider { background: var(--c2); }
  .c2 .toggle input:checked + .slider { background: var(--c3); }
  .c3 .toggle input:checked + .slider { background: var(--c4); }

  /* Card body tabs */
  .card-body { padding: 16px 20px 18px; }

  .tabs { display: flex; gap: 6px; margin-bottom: 14px; }
  .tab {
    flex: 1;
    padding: 7px 4px;
    border-radius: 8px;
    border: 1.5px solid var(--border);
    background: transparent;
    color: var(--muted);
    font-family: 'Nunito', sans-serif;
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    cursor: pointer;
    transition: all 0.2s;
  }
  .tab.active {
    color: white;
    border-color: transparent;
  }
  .c0 .tab.active { background: var(--c1); }
  .c1 .tab.active { background: var(--c2); color: #333; }
  .c2 .tab.active { background: var(--c3); }
  .c3 .tab.active { background: var(--c4); }

  .tab-content { display: none; }
  .tab-content.active { display: block; animation: fadeIn 0.25s ease; }

  /* Live Status */
  .live-status {
    text-align: center;
    padding: 10px 0;
  }
  .status-ring {
    width: 80px; height: 80px;
    border-radius: 50%;
    margin: 0 auto 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 30px;
    transition: all 0.4s;
    position: relative;
  }
  .status-ring.on {
    box-shadow: 0 0 0 4px rgba(107,203,119,0.3), 0 0 30px rgba(107,203,119,0.2);
    background: rgba(107,203,119,0.1);
    border: 2px solid var(--c3);
  }
  .status-ring.off {
    box-shadow: none;
    background: rgba(255,255,255,0.04);
    border: 2px solid var(--border);
  }
  .c0 .status-ring.on { box-shadow: 0 0 0 4px rgba(255,107,107,0.3), 0 0 30px rgba(255,107,107,0.2); background: rgba(255,107,107,0.1); border-color: var(--c1); }
  .c1 .status-ring.on { box-shadow: 0 0 0 4px rgba(255,217,61,0.3),  0 0 30px rgba(255,217,61,0.2);  background: rgba(255,217,61,0.1);  border-color: var(--c2); }
  .c2 .status-ring.on { box-shadow: 0 0 0 4px rgba(107,203,119,0.3), 0 0 30px rgba(107,203,119,0.2); background: rgba(107,203,119,0.1); border-color: var(--c3); }
  .c3 .status-ring.on { box-shadow: 0 0 0 4px rgba(77,150,255,0.3),  0 0 30px rgba(77,150,255,0.2);  background: rgba(77,150,255,0.1);  border-color: var(--c4); }

  .status-text { font-weight: 800; font-size: 15px; }
  .status-text.on  { color: var(--c3); }
  .status-text.off { color: var(--muted); }
  .c0 .status-text.on { color: var(--c1); }
  .c1 .status-text.on { color: var(--c2); }
  .c2 .status-text.on { color: var(--c3); }
  .c3 .status-text.on { color: var(--c4); }

  .refresh-btn {
    margin-top: 10px;
    padding: 6px 16px;
    border-radius: 8px;
    border: 1.5px solid var(--border);
    background: transparent;
    color: var(--muted);
    font-family: 'Nunito', sans-serif;
    font-size: 12px;
    font-weight: 700;
    cursor: pointer;
    transition: all 0.2s;
  }
  .refresh-btn:hover { border-color: var(--c4); color: var(--c4); }

  /* Schedule Tab */
  .form-row { display: flex; align-items: center; gap: 8px; margin-bottom: 12px; flex-wrap: wrap; }
  .form-row label { font-size: 12px; color: var(--muted); font-weight: 700; text-transform: uppercase; letter-spacing: 0.5px; width: 38px; flex-shrink: 0; }
  .time-input {
    background: #1e1e38;
    border: 1.5px solid var(--border);
    border-radius: 8px;
    padding: 7px 10px;
    color: var(--text);
    font-family: 'Nunito', sans-serif;
    font-size: 14px;
    font-weight: 700;
    outline: none;
    width: 90px;
    transition: border-color 0.2s;
  }
  .time-input:focus { border-color: var(--c4); }

  .btn-row { display: flex; gap: 8px; margin-top: 4px; flex-wrap: wrap; }
  .btn-save {
    flex: 1;
    padding: 9px 10px;
    border-radius: 9px;
    border: none;
    font-family: 'Nunito', sans-serif;
    font-size: 12px;
    font-weight: 800;
    cursor: pointer;
    transition: transform 0.15s, opacity 0.15s;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }
  .btn-save:hover { transform: scale(1.03); opacity: 0.9; }
  .btn-enable  { background: linear-gradient(135deg, #6bcb77, #4d96ff); color: white; }
  .btn-disable { background: #2a2a4a; color: var(--muted); }

  .sch-status {
    font-size: 11px;
    text-align: center;
    margin-top: 8px;
    padding: 5px 10px;
    border-radius: 6px;
    font-weight: 700;
  }
  .sch-status.active   { background: rgba(107,203,119,0.15); color: var(--c3); }
  .sch-status.inactive { background: rgba(122,122,154,0.1);  color: var(--muted); }

  /* Countdown Tab */
  .cd-input {
    background: #1e1e38;
    border: 1.5px solid var(--border);
    border-radius: 8px;
    padding: 7px 10px;
    color: var(--text);
    font-family: 'Nunito', sans-serif;
    font-size: 14px;
    font-weight: 700;
    outline: none;
    width: 80px;
    transition: border-color 0.2s;
    text-align: center;
  }
  .cd-input:focus { border-color: var(--c4); }

  .cd-row { display: flex; align-items: center; gap: 10px; margin-bottom: 12px; flex-wrap: wrap; }
  .cd-row span { font-size: 13px; color: var(--muted); font-weight: 600; }

  .btn-start   { background: linear-gradient(135deg, #ffd93d, #ff6b6b); color: #1a1a00; }
  .btn-cancel  { background: #2a2a4a; color: var(--muted); }

  .cd-display {
    text-align: center;
    padding: 10px;
    border-radius: 10px;
    background: rgba(255,217,61,0.08);
    border: 1px solid rgba(255,217,61,0.2);
  }
  .cd-display .cd-time {
    font-family: 'Righteous', sans-serif;
    font-size: 28px;
    color: var(--c2);
    letter-spacing: 2px;
  }
  .cd-display p { font-size: 11px; color: var(--muted); margin-top: 4px; }

  /* Toast */
  .toast-container {
    position: fixed;
    top: 20px; right: 20px;
    z-index: 9999;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .toast {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 12px 18px;
    font-size: 13px;
    font-weight: 700;
    animation: slideIn 0.3s ease, fadeOut 0.4s 2.6s ease forwards;
    display: flex;
    align-items: center;
    gap: 8px;
    box-shadow: 0 8px 30px rgba(0,0,0,0.4);
    min-width: 220px;
  }
  .toast.success { border-left: 3px solid var(--c3); }
  .toast.error   { border-left: 3px solid var(--c1); }
  .toast.info    { border-left: 3px solid var(--c4); }

  @keyframes slideIn { from { transform: translateX(100px); opacity: 0; } to { transform: translateX(0); opacity: 1; } }
  @keyframes fadeOut { to { opacity: 0; transform: translateX(20px); } }
  @keyframes fadeDown { from { opacity: 0; transform: translateY(-20px); } to { opacity: 1; transform: translateY(0); } }
  @keyframes fadeUp   { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
  @keyframes fadeIn   { from { opacity: 0; } to { opacity: 1; } }

  /* Clock */
  .clock {
    text-align: center;
    font-family: 'Righteous', sans-serif;
    font-size: 13px;
    color: var(--muted);
    margin-bottom: 20px;
    letter-spacing: 1px;
    animation: fadeUp 0.5s 0.05s ease both;
  }
  .clock span { color: var(--c2); }

  /* Responsive */
  @media (max-width: 500px) {
    .grid { grid-template-columns: 1fr; }
    header h1 { font-size: 2rem; }
  }
</style>
</head>
<body>

<div class="toast-container" id="toasts"></div>

<div class="wrap">

  <header>
    <h1>⚡ SmartHome</h1>
    <p>Control your home from anywhere in the world</p>
  </header>

  <div class="clock" id="clock">Loading time...</div>

  <!-- IP Panel -->
  <div class="ip-panel">
    <label>📡 ESP8266 IP</label>
    <input type="text" id="ipInput" placeholder="e.g. 192.168.1.105" autocomplete="off" spellcheck="false"/>
    <button class="btn-connect" onclick="connectToESP()">Connect</button>
    <div class="status-bar">
      <div class="dot" id="connDot"></div>
      <span id="connText" style="color:var(--muted)">Not connected — enter IP and click Connect</span>
    </div>
  </div>

  <!-- Appliance Cards -->
  <div class="grid" id="grid"></div>

</div>

<script>
// ─────────────────────────────────────────
//  Config
// ─────────────────────────────────────────
const APPLIANCES = [
  { name: "Light", icon: "💡", relay: 1 },
  { name: "Fan",   icon: "🌀", relay: 2 },
  { name: "AC",    icon: "❄️", relay: 3 },
  { name: "TV",    icon: "📺", relay: 4 },
];

// ─────────────────────────────────────────
//  State
// ─────────────────────────────────────────
let esp_ip    = localStorage.getItem("esp_ip") || "";
let connected = false;

// Per relay state
let state = APPLIANCES.map(() => ({
  on:              false,
  schedEnabled:    false,
  schedOnTime:     "07:00",
  schedOffTime:    "23:00",
  cdActive:        false,
  cdMinutes:       0,
  cdInterval:      null,
}));

// ─────────────────────────────────────────
//  Clock
// ─────────────────────────────────────────
function updateClock() {
  const now = new Date();
  const t = now.toLocaleTimeString('en-IN', { hour: '2-digit', minute: '2-digit', second: '2-digit' });
  const d = now.toLocaleDateString('en-IN', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' });
  document.getElementById('clock').innerHTML = `<span>${t}</span> &nbsp;|&nbsp; ${d}`;
}
setInterval(updateClock, 1000);
updateClock();

// ─────────────────────────────────────────
//  Toast Notifications
// ─────────────────────────────────────────
function toast(msg, type="info") {
  const icons = { success: "✅", error: "❌", info: "ℹ️" };
  const el = document.createElement('div');
  el.className = `toast ${type}`;
  el.innerHTML = `<span>${icons[type]}</span> ${msg}`;
  document.getElementById('toasts').appendChild(el);
  setTimeout(() => el.remove(), 3100);
}

// ─────────────────────────────────────────
//  Connection
// ─────────────────────────────────────────
function setConnectionStatus(ok, msg) {
  connected = ok;
  const dot  = document.getElementById('connDot');
  const text = document.getElementById('connText');
  dot.className  = 'dot ' + (ok ? 'online' : 'offline');
  text.style.color = ok ? 'var(--c3)' : 'var(--c1)';
  text.textContent = msg;
}

async function connectToESP() {
  const ip = document.getElementById('ipInput').value.trim();
  if (!ip) { toast("Please enter an IP address", "error"); return; }
  esp_ip = ip;
  localStorage.setItem("esp_ip", ip);
  setConnectionStatus(false, "Connecting to " + ip + "...");
  toast("Connecting to " + ip + "...", "info");

  try {
    // Try fetching the ESP's root page to check if it's reachable
    // We use no-cors so we don't get blocked, just check if fetch resolves
    await fetch(`http://${esp_ip}/`, { mode: 'no-cors', signal: AbortSignal.timeout(4000) });
    setConnectionStatus(true, "Connected to " + ip);
    toast("Connected to ESP8266!", "success");
  } catch(e) {
    setConnectionStatus(false, "Could not reach " + ip + " — check IP or WiFi");
    toast("Connection failed. Check IP address.", "error");
  }
}

// ─────────────────────────────────────────
//  Send Command to ESP
// ─────────────────────────────────────────
async function sendCommand(path) {
  if (!esp_ip) { toast("Enter IP address first!", "error"); return false; }
  try {
    await fetch(`http://${esp_ip}${path}`, { mode: 'no-cors', signal: AbortSignal.timeout(4000) });
    return true;
  } catch(e) {
    toast("ESP not reachable!", "error");
    setConnectionStatus(false, "Connection lost");
    return false;
  }
}

// ─────────────────────────────────────────
//  Relay Toggle
// ─────────────────────────────────────────
async function toggleRelay(i) {
  const newState = !state[i].on;
  const path = `/R${APPLIANCES[i].relay}${newState ? 'ON' : 'OFF'}`;
  const ok = await sendCommand(path);
  if (ok) {
    state[i].on = newState;
    updateCard(i);
    toast(`${APPLIANCES[i].name} turned ${newState ? 'ON' : 'OFF'}`, newState ? "success" : "info");
  }
}

// ─────────────────────────────────────────
//  Schedule
// ─────────────────────────────────────────
async function saveSchedule(i) {
  const onT  = document.getElementById(`onTime${i}`).value;
  const offT = document.getElementById(`offTime${i}`).value;
  if (!onT || !offT) { toast("Set both ON and OFF times", "error"); return; }

  const [onh, onm]   = onT.split(':').map(Number);
  const [offh, offm] = offT.split(':').map(Number);
  const path = `/SCH${APPLIANCES[i].relay}?ONH=${onh}&ONM=${onm}&OFFH=${offh}&OFFM=${offm}`;
  const ok = await sendCommand(path);
  if (ok) {
    state[i].schedOnTime  = onT;
    state[i].schedOffTime = offT;
    toast(`${APPLIANCES[i].name} schedule saved!`, "success");
  }
}

async function toggleSchedule(i) {
  const enable = !state[i].schedEnabled;
  const path = enable ? `/SCHON${APPLIANCES[i].relay}` : `/SCHOFF${APPLIANCES[i].relay}`;
  const ok = await sendCommand(path);
  if (ok) {
    state[i].schedEnabled = enable;
    updateCard(i);
    toast(`${APPLIANCES[i].name} schedule ${enable ? 'enabled' : 'disabled'}`, enable ? "success" : "info");
  }
}

// ─────────────────────────────────────────
//  Countdown
// ─────────────────────────────────────────
async function startCountdown(i) {
  const mins = parseInt(document.getElementById(`cdMin${i}`).value);
  if (!mins || mins < 1) { toast("Enter valid minutes!", "error"); return; }
  const path = `/CD${APPLIANCES[i].relay}?MIN=${mins}`;
  const ok = await sendCommand(path);
  if (ok) {
    state[i].cdActive  = true;
    state[i].cdMinutes = mins;
    state[i].on        = true;
    startLocalCountdown(i);
    updateCard(i);
    toast(`${APPLIANCES[i].name} will turn OFF in ${mins} min`, "success");
  }
}

async function cancelCountdown(i) {
  const path = `/CDCANCEL${APPLIANCES[i].relay}`;
  const ok = await sendCommand(path);
  if (ok) {
    clearInterval(state[i].cdInterval);
    state[i].cdActive  = false;
    state[i].cdMinutes = 0;
    updateCard(i);
    toast(`${APPLIANCES[i].name} countdown cancelled`, "info");
  }
}

function startLocalCountdown(i) {
  clearInterval(state[i].cdInterval);
  state[i].cdInterval = setInterval(() => {
    state[i].cdMinutes--;
    if (state[i].cdMinutes <= 0) {
      clearInterval(state[i].cdInterval);
      state[i].cdActive = false;
      state[i].on       = false;
      toast(`${APPLIANCES[i].name} turned OFF by timer`, "info");
    }
    updateCard(i);
  }, 60000);
}

// ─────────────────────────────────────────
//  Tab Switching
// ─────────────────────────────────────────
function switchTab(i, tab) {
  ['status','schedule','countdown'].forEach(t => {
    document.getElementById(`tab-${t}-${i}`).classList.toggle('active', t===tab);
    document.getElementById(`content-${t}-${i}`).classList.toggle('active', t===tab);
  });
}

// ─────────────────────────────────────────
//  Update Card DOM
// ─────────────────────────────────────────
function updateCard(i) {
  const s = state[i];

  // Toggle switch
  const toggle = document.getElementById(`toggle${i}`);
  if (toggle) toggle.checked = s.on;

  // Toggle label
  const toggleLabel = document.getElementById(`toggleLabel${i}`);
  if (toggleLabel) {
    toggleLabel.textContent = s.on ? 'ON' : 'OFF';
    toggleLabel.style.color = s.on ? 'var(--c3)' : 'var(--muted)';
  }

  // Status ring
  const ring = document.getElementById(`ring${i}`);
  const ringIcon = document.getElementById(`ringIcon${i}`);
  const statusText = document.getElementById(`statusText${i}`);
  if (ring) {
    ring.className = `status-ring ${s.on ? 'on' : 'off'}`;
    statusText.className = `status-text ${s.on ? 'on' : 'off'}`;
    statusText.textContent = s.on ? '● ONLINE' : '○ OFFLINE';
  }

  // Schedule button
  const btnSch = document.getElementById(`btnSch${i}`);
  const schStatus = document.getElementById(`schStatus${i}`);
  if (btnSch) {
    btnSch.textContent = s.schedEnabled ? 'Disable Schedule' : 'Enable Schedule';
    btnSch.className   = `btn-save ${s.schedEnabled ? 'btn-disable' : 'btn-enable'}`;
    schStatus.textContent = s.schedEnabled ? '✓ Schedule is Active' : '○ Schedule Disabled';
    schStatus.className   = `sch-status ${s.schedEnabled ? 'active' : 'inactive'}`;
  }

  // Countdown
  const cdSection = document.getElementById(`cdSection${i}`);
  const cdDisplay = document.getElementById(`cdDisplay${i}`);
  if (cdSection && cdDisplay) {
    cdSection.style.display = s.cdActive ? 'none' : 'block';
    cdDisplay.style.display = s.cdActive ? 'block' : 'none';
    if (s.cdActive) {
      const h = Math.floor(s.cdMinutes / 60);
      const m = s.cdMinutes % 60;
      document.getElementById(`cdTime${i}`).textContent =
        (h > 0 ? h + 'h ' : '') + m + 'm';
    }
  }
}

// ─────────────────────────────────────────
//  Build Cards
// ─────────────────────────────────────────
function buildCards() {
  const grid = document.getElementById('grid');
  grid.innerHTML = '';

  APPLIANCES.forEach((app, i) => {
    const card = document.createElement('div');
    card.className = `card c${i}`;

    card.innerHTML = `
      <div class="card-header">
        <div class="card-title">
          <div class="card-icon">${app.icon}</div>
          <div>
            <div class="card-name">${app.name}</div>
            <div style="font-size:11px;color:var(--muted)">Relay ${app.relay}</div>
          </div>
        </div>
        <div class="toggle-wrap">
          <span class="toggle-label" id="toggleLabel${i}" style="color:var(--muted)">OFF</span>
          <label class="toggle">
            <input type="checkbox" id="toggle${i}" onchange="toggleRelay(${i})"/>
            <span class="slider"></span>
          </label>
        </div>
      </div>

      <div class="card-body">
        <div class="tabs">
          <button class="tab active" id="tab-status-${i}"   onclick="switchTab(${i},'status')">Status</button>
          <button class="tab"        id="tab-schedule-${i}" onclick="switchTab(${i},'schedule')">Schedule</button>
          <button class="tab"        id="tab-countdown-${i}"onclick="switchTab(${i},'countdown')">Timer</button>
        </div>

        <!-- STATUS TAB -->
        <div class="tab-content active" id="content-status-${i}">
          <div class="live-status">
            <div class="status-ring off" id="ring${i}">
              <span id="ringIcon${i}" style="font-size:28px">${app.icon}</span>
            </div>
            <div class="status-text off" id="statusText${i}">○ OFFLINE</div>
            <button class="refresh-btn" onclick="refreshStatus(${i})">↻ Refresh</button>
          </div>
        </div>

        <!-- SCHEDULE TAB -->
        <div class="tab-content" id="content-schedule-${i}">
          <div class="form-row">
            <label>ON</label>
            <input type="time" class="time-input" id="onTime${i}" value="07:00"/>
          </div>
          <div class="form-row">
            <label>OFF</label>
            <input type="time" class="time-input" id="offTime${i}" value="23:00"/>
          </div>
          <div class="btn-row">
            <button class="btn-save btn-enable" onclick="saveSchedule(${i})">💾 Save</button>
            <button class="btn-save btn-enable" id="btnSch${i}" onclick="toggleSchedule(${i})">Enable Schedule</button>
          </div>
          <div class="sch-status inactive" id="schStatus${i}">○ Schedule Disabled</div>
        </div>

        <!-- COUNTDOWN TAB -->
        <div class="tab-content" id="content-countdown-${i}">
          <div id="cdSection${i}">
            <div class="cd-row">
              <span>Turn OFF after</span>
              <input type="number" class="cd-input" id="cdMin${i}" value="30" min="1" max="1440"/>
              <span>minutes</span>
            </div>
            <div class="btn-row">
              <button class="btn-save btn-start" onclick="startCountdown(${i})">▶ Start Timer</button>
            </div>
          </div>
          <div class="cd-display" id="cdDisplay${i}" style="display:none">
            <div class="cd-time" id="cdTime${i}">--</div>
            <p>remaining until auto-OFF</p>
            <button class="btn-save btn-cancel" style="margin-top:10px;width:100%" onclick="cancelCountdown(${i})">✕ Cancel Timer</button>
          </div>
        </div>

      </div>
    `;
    grid.appendChild(card);
  });
}

// ─────────────────────────────────────────
//  Refresh / Ping status
// ─────────────────────────────────────────
async function refreshStatus(i) {
  if (!esp_ip) { toast("Connect to ESP first!", "error"); return; }
  toast("Refreshing status...", "info");
  try {
    await fetch(`http://${esp_ip}/`, { mode: 'no-cors', signal: AbortSignal.timeout(3000) });
    toast("ESP is reachable", "success");
    setConnectionStatus(true, "Connected to " + esp_ip);
  } catch(e) {
    toast("ESP not responding", "error");
    setConnectionStatus(false, "ESP not responding");
  }
}

// ─────────────────────────────────────────
//  Init
// ─────────────────────────────────────────
buildCards();

// Restore saved IP
if (esp_ip) {
  document.getElementById('ipInput').value = esp_ip;
  setConnectionStatus(false, "Saved IP loaded: " + esp_ip + " — click Connect to verify");
}
</script>
</body>
</html>
