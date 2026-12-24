# injection-molding-machine-iot-dashboard-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Injection Molding IoT Dashboard</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <style>
    :root {
      --bg-deep: #061525;
      --bg-panel: #0a2138;
      --bg-card: #0c2742;
      --border-cyan: #1b7b9c;
      --border-glow: #00e5ff;
      --cyan: #00e5ff;
      --teal: #16d6c5;
      --orange: #ff9d1e;
      --amber: #ffb84d;
      --text-main: #e6f7ff;
      --text-dim: #6ea8c4;
      --danger: #ff5c33;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", "Inter", system-ui, sans-serif;
    }

    body {
      background: radial-gradient(circle at 50% 0%, #0d2f4f 0%, #061525 65%);
      color: var(--text-main);
      min-height: 100vh;
      overflow-x: hidden;
    }

    /* App Shell */
    .app {
      display: grid;
      grid-template-columns: 72px 1fr;
      grid-template-rows: 64px 1fr;
      min-height: 100vh;
    }

    /* Sidebar */
    .sidebar {
      grid-row: 1 / -1;
      background: #071b2e;
      border-right: 1px solid #16415f;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 16px 0;
      gap: 14px;
      z-index: 10;
    }

    .logo {
      width: 38px;
      height: 38px;
      border-radius: 8px;
      background: linear-gradient(135deg, #00e5ff, #0b6e8a);
      display: grid;
      place-items: center;
      font-weight: 900;
      color: #04121f;
      box-shadow: 0 0 14px rgba(0, 229, 255, 0.5);
      margin-bottom: 10px;
    }

    .nav-btn {
      width: 44px;
      height: 44px;
      border-radius: 8px;
      border: 1px solid #1b4f70;
      background: #0a243b;
      color: #6ea8c4;
      display: grid;
      place-items: center;
      cursor: pointer;
      font-size: 18px;
      transition: 0.2s;
    }

    .nav-btn.active {
      background: linear-gradient(135deg, #00e5ff, #00b8d4);
      color: #04121f;
      border-color: #7af2ff;
      box-shadow: 0 0 14px rgba(0, 229, 255, 0.55);
    }

    .nav-btn.orange-outline {
      border-color: var(--orange);
      color: var(--orange);
    }

    /* Header */
    .header {
      grid-column: 2;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 22px;
      background: linear-gradient(180deg, #0b2a45 0%, #071c30 100%);
      border-bottom: 1px solid #1a557a;
      position: relative;
    }

    .header::after {
      content: "";
      position: absolute;
      bottom: -1px;
      left: 25%;
      width: 50%;
      height: 2px;
      background: linear-gradient(90deg, transparent, var(--cyan), transparent);
      box-shadow: 0 0 12px var(--cyan);
    }

    .header-left {
      font-weight: 700;
      letter-spacing: 1.2px;
      font-size: 15px;
      color: #bfefff;
    }

    .header-center {
      font-size: 20px;
      font-weight: 800;
      letter-spacing: 2px;
      color: #fff;
      text-shadow: 0 0 12px rgba(0, 229, 255, 0.6);
    }

    .header-right {
      display: flex;
      align-items: center;
      gap: 16px;
      font-size: 13px;
      color: #9ad9ef;
    }

    .live-dot {
      display: inline-block;
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--cyan);
      box-shadow: 0 0 8px var(--cyan);
      margin-right: 6px;
      animation: pulse 1.4s infinite;
    }

    @keyframes pulse {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.35; transform: scale(0.75); }
    }

    /* Main Grid */
    .main {
      grid-column: 2;
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 14px;
      background-image: 
        linear-gradient(rgba(0, 229, 255, 0.025) 1px, transparent 1px),
        linear-gradient(90deg, rgba(0, 229, 255, 0.025) 1px, transparent 1px);
      background-size: 28px 28px;
    }

    /* Shared Panel Styling */
    .panel {
      background: linear-gradient(180deg, rgba(12, 39, 66, 0.95), rgba(7, 25, 44, 0.96));
      border: 1px solid #1b5a7d;
      border-radius: 8px;
      padding: 12px 14px;
      position: relative;
      box-shadow: inset 0 0 18px rgba(0, 180, 230, 0.08);
    }

    .panel::before {
      content: "";
      position: absolute;
      top: -1px;
      left: 14px;
      width: 38px;
      height: 2px;
      background: var(--cyan);
      box-shadow: 0 0 8px var(--cyan);
    }

    .panel.orange-accent::before {
      background: var(--orange);
      box-shadow: 0 0 8px var(--orange);
    }

    /* Top KPI Row */
    .kpi-row {
      display: grid;
      grid-template-columns: 1.15fr repeat(5, 1fr);
      gap: 12px;
    }

    .kpi-card {
      min-height: 132px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .kpi-title {
      font-size: 12px;
      letter-spacing: 0.8px;
      color: #b9e8f7;
      display: flex;
      justify-content: space-between;
      align-items: center;
      text-transform: uppercase;
      font-weight: 700;
    }

    .kpi-title span:last-child {
      color: var(--text-dim);
      font-weight: 500;
    }

    .kpi-main {
      display: flex;
      align-items: center;
      gap: 12px;
      margin: 6px 0;
    }

    .ring {
      width: 52px;
      height: 52px;
      border-radius: 50%;
      border: 4px solid #133e5c;
      border-top-color: var(--cyan);
      border-right-color: var(--cyan);
      border-bottom-color: var(--orange);
      display: grid;
      place-items: center;
      font-size: 18px;
      color: var(--cyan);
      box-shadow: 0 0 10px rgba(0, 229, 255, 0.25);
      flex-shrink: 0;
    }

    .kpi-value {
      font-size: 28px;
      font-weight: 800;
      letter-spacing: 0.5px;
      color: #fff;
      line-height: 1;
    }

    .kpi-value small {
      font-size: 16px;
      color: var(--cyan);
      margin-left: 2px;
    }

    .kpi-status {
      font-size: 13px;
      font-weight: 700;
      color: var(--cyan);
      letter-spacing: 1px;
    }

    /* Segmented progress / bars */
    .bar-track {
      height: 6px;
      background: #123551;
      border-radius: 4px;
      overflow: hidden;
      margin-top: 4px;
    }

    .bar-fill {
      height: 100%;
      border-radius: 4px;
      background: linear-gradient(90deg, #00b8d4, var(--cyan));
      box-shadow: 0 0 8px var(--cyan);
      transition: width 0.6s ease;
    }

    .bar-fill.orange {
      background: linear-gradient(90deg, #d97706, var(--orange));
      box-shadow: 0 0 8px var(--orange);
    }

    .segments {
      display: flex;
      gap: 4px;
      margin-top: 4px;
    }

    .segments i {
      flex: 1;
      height: 7px;
      border-radius: 2px;
      background: #143b58;
    }

    .segments i.on {
      background: var(--cyan);
      box-shadow: 0 0 6px var(--cyan);
    }

    .segments i.on.orange {
      background: var(--orange);
      box-shadow: 0 0 6px var(--orange);
    }

    .kpi-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: 6px;
    }

    .mini-label {
      font-size: 9px;
      color: var(--text-dim);
      line-height: 1.35;
      letter-spacing: 0.5px;
    }

    .pill {
      font-size: 9px;
      font-weight: 800;
      padding: 5px 9px;
      border-radius: 4px;
      background: var(--cyan);
      color: #04121f;
      letter-spacing: 0.6px;
    }

    .pill.outline {
      background: transparent;
      border: 1px solid #2b6d91;
      color: #8fd4ec;
    }

    /* Middle Row: Gauges + Pressure Panel */
    .middle-row {
      display: grid;
      grid-template-columns: repeat(4, 1fr) 1.35fr;
      gap: 12px;
    }

    .gauge-card {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      min-height: 188px;
    }

    .card-heading {
      width: 100%;
      font-size: 12px;
      font-weight: 700;
      letter-spacing: 0.8px;
      color: #c7eefb;
      text-transform: uppercase;
      margin-bottom: 4px;
    }

    .gauge-wrap {
      position: relative;
      width: 155px;
      height: 115px;
      display: grid;
      place-items: center;
    }

    .gauge-svg {
      width: 100%;
      height: 100%;
      overflow: visible;
    }

    .gauge-center {
      position: absolute;
      bottom: 6px;
      text-align: center;
    }

    .gauge-center .num {
      font-size: 27px;
      font-weight: 800;
      color: #fff;
      line-height: 1;
    }

    .gauge-center .unit {
      font-size: 12px;
      color: var(--text-dim);
      margin-top: 2px;
    }

    /* Pressure right panel */
    .pressure-panel {
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 10px;
    }

    .pressure-top {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
    }

    .mini-circle {
      background: rgba(8, 30, 52, 0.8);
      border: 1px solid #184a69;
      border-radius: 8px;
      padding: 6px 4px;
      text-align: center;
      font-size: 11px;
    }

    .mini-circle strong {
      display: block;
      font-size: 14px;
      color: var(--cyan);
      margin-top: 3px;
    }

    .pressure-controls {
      display: grid;
      grid-template-columns: 1fr 2fr 1.2fr;
      gap: 8px;
      align-items: center;
    }

    .control-btn {
      background: #0e3250;
      border: 1px solid #24739b;
      color: #9cdcf3;
      border-radius: 5px;
      padding: 9px 8px;
      font-size: 11px;
      font-weight: 700;
      text-align: center;
      cursor: pointer;
    }

    .control-btn.orange {
      background: linear-gradient(135deg, #ff9d1e, #e07800);
      color: #161000;
      border: none;
      box-shadow: 0 0 10px rgba(255, 157, 30, 0.4);
    }

    /* Bottom Row: Charts + Alarm */
    .bottom-row {
      display: grid;
      grid-template-columns: 1.35fr 1.25fr 0.72fr;
      gap: 12px;
      flex: 1;
      min-height: 235px;
    }

    .chart-panel {
      display: flex;
      flex-direction: column;
      min-height: 230px;
    }

    .chart-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 6px;
      font-size: 12px;
      font-weight: 700;
      letter-spacing: 0.8px;
    }

    .legend {
      display: flex;
      gap: 12px;
      font-size: 10px;
      color: var(--text-dim);
      align-items: center;
    }

    .legend i {
      display: inline-block;
      width: 14px;
      height: 4px;
      border-radius: 2px;
      margin-right: 4px;
      vertical-align: middle;
    }

    .chart-container {
      position: relative;
      flex: 1;
      width: 100%;
      min-height: 165px;
    }

    /* Alarm Side Panel */
    .alarm-panel {
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      border-color: #2a5c7c;
    }

    .alarm-title {
      color: var(--orange);
      font-size: 14px;
      font-weight: 800;
      letter-spacing: 1px;
      display: flex;
      align-items: center;
      gap: 6px;
      margin-bottom: 10px;
    }

    .alarm-item {
      display: flex;
      align-items: center;
      gap: 8px;
      padding: 9px 0;
      border-bottom: 1px dashed rgba(110, 168, 196, 0.25);
      font-size: 11px;
      letter-spacing: 0.6px;
      color: #bfe9f8;
      font-weight: 600;
    }

    .alarm-item:last-child {
      border-bottom: none;
    }

    .alarm-icon {
      width: 20px;
      height: 20px;
      border-radius: 50%;
      border: 1px solid var(--orange);
      color: var(--orange);
      display: grid;
      place-items: center;
      font-size: 11px;
      flex-shrink: 0;
    }

    .watermark {
      text-align: right;
      font-size: 19px;
      font-weight: 800;
      color: rgba(160, 215, 235, 0.35);
      letter-spacing: 1px;
      margin-top: 6px;
    }

    /* Responsive */
    @media (max-width: 1200px) {
      .kpi-row { grid-template-columns: repeat(3, 1fr); }
      .middle-row { grid-template-columns: repeat(2, 1fr); }
      .bottom-row { grid-template-columns: 1fr; }
    }

    @media (max-width: 780px) {
      .app { grid-template-columns: 1fr; grid-template-rows: auto auto 1fr; }
      .sidebar { flex-direction: row; grid-row: 1; grid-column: 1; padding: 8px; overflow-x: auto; }
      .header { grid-column: 1; flex-wrap: wrap; height: auto; padding: 10px; gap: 6px; }
      .main { grid-column: 1; }
      .kpi-row, .middle-row { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <div class="app">
    <!-- Left Sidebar -->
    <aside class="sidebar">
      <div class="logo">⬢</div>
      <button class="nav-btn active" title="Dashboard">⌂</button>
      <button class="nav-btn" title="Machines">◈</button>
      <button class="nav-btn" title="Quality">✓</button>
      <button class="nav-btn" title="Layers">◉</button>
      <button class="nav-btn" title="Settings">⚙</button>
      <button class="nav-btn orange-outline" title="Alerts">⚠</button>
    </aside>

    <!-- Top Header -->
    <header class="header">
      <div class="header-left">⚙ MACHINE STATUS</div>
      <div class="header-center">INJECTION MOLDING IOT DASHBOARD</div>
      <div class="header-right">
        <span><i class="live-dot"></i>LIVE</span>
        <span>LIVE ▾</span>
      </div>
    </header>

    <!-- Main Dashboard Content -->
    <main class="main">
      <!-- Top KPI Row -->
      <section class="kpi-row">
        <!-- Machine Status -->
        <div class="panel orange-accent kpi-card">
          <div class="kpi-title">
            <span>◆ MACHINE STATUS:</span>
          </div>
          <div class="kpi-main">
            <div class="ring">⚡</div>
            <div>
              <div class="kpi-value" id="cycleSec">28.5<small>s</small></div>
              <div class="kpi-status">RUNNING</div>
            </div>
          </div>
          <div class="bar-track">
            <div class="bar-fill orange" style="width: 78%"></div>
          </div>
        </div>

        <!-- Cycle Time -->
        <div class="panel kpi-card">
          <div class="kpi-title">
            <span>◉ CYCLE TIME</span>
            <span>1</span>
          </div>
          <div class="kpi-main">
            <div class="ring">⏱</div>
            <div class="kpi-value" id="shotCount">12480</div>
          </div>
          <div class="bar-track">
            <div class="bar-fill" style="width: 72%"></div>
          </div>
          <div class="kpi-footer">
            <div class="mini-label">SHOT COUNT<br>STABLE</div>
            <span class="pill">PRESSURE</span>
          </div>
        </div>

        <!-- Barrel Zone 1 -->
        <div class="panel kpi-card">
          <div class="kpi-title">
            <span>◈ BARREL ZONE</span>
            <span>1</span>
          </div>
          <div class="kpi-main">
            <div class="ring">🌡</div>
            <div class="kpi-value" id="zone1">180<small>°C</small></div>
          </div>
          <div class="bar-track">
            <div class="bar-fill" style="width: 64%"></div>
          </div>
          <div class="kpi-footer">
            <div class="mini-label">HEAT ZONE<br>NORMAL</div>
            <span class="pill outline">STATUS</span>
          </div>
        </div>

        <!-- Zone 2 -->
        <div class="panel orange-accent kpi-card">
          <div class="kpi-title">
            <span>◈ ZONE 2</span>
            <span>⌄</span>
          </div>
          <div class="kpi-main">
            <div class="ring">💧</div>
            <div class="kpi-value" id="zone2">195<small>°C</small></div>
          </div>
          <div class="segments" id="zoneSegments">
            <i class="on"></i><i class="on"></i><i class="on"></i><i class="on"></i>
            <i class="on orange"></i><i></i><i></i><i></i>
          </div>
          <div class="kpi-footer">
            <div class="mini-label">BARREL TEMP<br>ACTIVE</div>
            <span class="pill outline">ZONE</span>
          </div>
        </div>

        <!-- Good Parts -->
        <div class="panel kpi-card">
          <div class="kpi-title">
            <span>◉ GOOD PART</span>
            <span>⌄</span>
          </div>
          <div class="kpi-main">
            <div class="ring">📦</div>
            <div class="kpi-value" id="goodParts">12100</div>
          </div>
          <div class="bar-track">
            <div class="bar-fill" style="width: 84%"></div>
          </div>
          <div class="kpi-footer">
            <div class="mini-label">QUALITY RATE<br>99.2%</div>
            <span class="pill">GOOD</span>
          </div>
        </div>

        <!-- Nozzle Temp -->
        <div class="panel kpi-card">
          <div class="kpi-title">
            <span>◉ NOZZLE</span>
            <span>⌄</span>
          </div>
          <div class="kpi-main">
            <div class="ring">♨</div>
            <div class="kpi-value" id="nozzle">380<small>°C</small></div>
          </div>
          <div class="bar-track">
            <div class="bar-fill orange" style="width: 80%"></div>
          </div>
          <div class="kpi-footer">
            <div class="mini-label">NOZZLE TEMP<br>HEATED</div>
            <span class="pill">HEAT</span>
          </div>
        </div>
      </section>

      <!-- Middle Row: Gauges -->
      <section class="middle-row">
        <!-- Injection Pressure 1 -->
        <div class="panel gauge-card">
          <div class="card-heading">INJECTION PRESSURE</div>
          <div class="gauge-wrap">
            <svg class="gauge-svg" viewBox="0 0 160 120">
              <path d="M 25 100 A 60 60 0 1 1 135 100" fill="none" stroke="#143b58" stroke-width="12" stroke-linecap="round"/>
              <path d="M 25 100 A 60 60 0 1 1 135 100" fill="none" stroke="url(#gradCyanOrange)" stroke-width="12" stroke-linecap="round" stroke-dasharray="210" stroke-dashoffset="40"/>
              <defs>
                <linearGradient id="gradCyanOrange" x1="0%" y1="0%" x2="100%" y2="0%">
                  <stop offset="0%" stop-color="#00e5ff"/>
                  <stop offset="65%" stop-color="#16d6c5"/>
                  <stop offset="100%" stop-color="#ff9d1e"/>
                </linearGradient>
              </defs>
              <circle cx="80" cy="68" r="5" fill="#ff9d1e"/>
              <line x1="80" y1="68" x2="118" y2="44" stroke="#ff9d1e" stroke-width="3" stroke-linecap="round"/>
            </svg>
            <div class="gauge-center">
              <div class="num" id="gauge1">1250</div>
              <div class="unit">bar</div>
            </div>
          </div>
        </div>

        <!-- Injection Pressure 2 -->
        <div class="panel gauge-card">
          <div class="card-heading">INJECTION PRESSURE</div>
          <div class="gauge-wrap">
            <svg class="gauge-svg" viewBox="0 0 160 120">
              <path d="M 25 100 A 60 60 0 1 1 135 100" fill="none" stroke="#143b58" stroke-width="10" stroke-dasharray="4 4"/>
              <path d="M 25 100 A 60 60 0 1 1 135 100" fill="none" stroke="#ffb84d" stroke-width="4" stroke-dasharray="2 8"/>
              <circle cx="80" cy="70" r="5" fill="#fff"/>
              <line x1="80" y1="70" x2="112" y2="40" stroke="#ffb84d" stroke-width="3" stroke-linecap="round"/>
            </svg>
            <div class="gauge-center">
              <div class="num" id="gauge2">1250</div>
              <div class="unit">bar</div>
            </div>
          </div>
        </div>

        <!-- Holding Pressure -->
        <div class="panel gauge-card">
          <div class="card-heading">HOLDING PRESSURE</div>
          <div class="gauge-wrap">
            <svg class="gauge-svg" viewBox="0 0 160 120">
              <path d="M 25 100 A 60 60 0 1 1 135 100" fill="none" stroke="#143b58" stroke-width="13" stroke-linecap="round"/>
              <path d="M 25 100 A 60 60 0 0 1 75 9" fill="none" stroke="#00e5ff" stroke-width="13" stroke-linecap="round"/>
              <circle cx="80" cy="68" r="4" fill="#00e5ff"/>
            </svg>
            <div class="gauge-center">
              <div class="num" id="gauge3">850</div>
              <div class="unit">bar</div>
            </div>
          </div>
        </div>

        <!-- Back Pressure -->
        <div class="panel gauge-card">
          <div class="card-heading">⚡ BACK PRESSURE</div>
          <div class="gauge-wrap">
            <svg class="gauge-svg" viewBox="0 0 160 120">
              <path d="M 25 100 A 60 60 0 1 1 135 100" fill="none" stroke="#143b58" stroke-width="11" stroke-linecap="round"/>
              <path d="M 25 100 A 60 60 0 1 1 135 100" fill="none" stroke="url(#gradCyanOrange)" stroke-width="11" stroke-linecap="round" stroke-dasharray="185" stroke-dashoffset="55"/>
              <circle cx="80" cy="70" r="5" fill="#fff"/>
              <line x1="80" y1="70" x2="102" y2="35" stroke="#fff" stroke-width="3" stroke-linecap="round"/>
            </svg>
            <div class="gauge-center">
              <div class="num" id="gauge4">120</div>
              <div class="unit">bar</div>
            </div>
          </div>
        </div>

        <!-- Right Pressure Overview Panel -->
        <div class="panel pressure-panel">
          <div class="card-heading">PRESSURE</div>
          <div class="pressure-top">
            <div class="mini-circle">P1<strong>80%</strong></div>
            <div class="mini-circle">P2<strong>70%</strong></div>
            <div class="mini-circle">P3<strong>60%</strong></div>
            <div class="mini-circle">P4<strong>85%</strong></div>
          </div>
          <div class="bar-track">
            <div class="bar-fill" style="width: 74%"></div>
          </div>
          <div class="pressure-controls">
            <div class="control-btn">STANDBY</div>
            <div class="control-btn">AUTO MODE ▾</div>
            <div class="control-btn orange">⏻ ON</div>
          </div>
        </div>
      </section>

      <!-- Bottom Row: Charts & Alarm -->
      <section class="bottom-row">
        <!-- Temperatures Bar/Line Chart -->
        <div class="panel chart-panel">
          <div class="chart-header">
            <span>TEMPERATURES</span>
            <div class="legend">
              <span><i style="background: var(--orange)"></i>ZONE A</span>
              <span><i style="background: var(--cyan)"></i>ZONE B</span>
            </div>
          </div>
          <div class="chart-container">
            <canvas id="tempChart"></canvas>
          </div>
        </div>

        <!-- Alarm Trend Chart -->
        <div class="panel chart-panel">
          <div class="chart-header">
            <span style="color: var(--orange)">⚠ ALARM</span>
            <div class="legend">
              <span><i style="background: var(--cyan)"></i>TREND</span>
              <span><i style="background: var(--orange)"></i>LIMIT</span>
            </div>
          </div>
          <div class="chart-container">
            <canvas id="alarmChart"></canvas>
          </div>
        </div>

        <!-- Alarm List -->
        <div class="panel alarm-panel">
          <div>
            <div class="alarm-title">⚠ ALARM LIST</div>
            <div class="alarm-item"><span class="alarm-icon">✓</span> OVER TEMP ALERT</div>
            <div class="alarm-item"><span class="alarm-icon">✓</span> CYCLE TIME ALERT</div>
            <div class="alarm-item"><span class="alarm-icon">◇</span> CYCLE TIMEOUT</div>
          </div>
          <div class="watermark">Dola AI</div>
        </div>
      </section>
    </main>
  </div>

  <script>
    // Common Chart Defaults
    Chart.defaults.color = '#7db9d4';
    Chart.defaults.font.family = "'Segoe UI', sans-serif";
    Chart.defaults.font.size = 10;

    // 1. Temperatures Chart
    const tempCtx = document.getElementById('tempChart').getContext('2d');
    const tempChart = new Chart(tempCtx, {
      type: 'bar',
      data: {
        labels: ['10', '20', '30', '40', '50', '60', '70', '80'],
        datasets: [
          {
            type: 'line',
            label: 'Zone A',
            data: [280, 320, 520, 310, 450, 340, 720, 730],
            borderColor: '#ff9d1e',
            backgroundColor: 'rgba(255, 157, 30, 0.12)',
            borderWidth: 2,
            tension: 0.35,
            pointRadius: 2,
            fill: false
          },
          {
            type: 'bar',
            label: 'Zone B',
            data: [240, 330, 320, 540, 290, 510, 590, 500],
            backgroundColor: '#16d6c5',
            borderRadius: 3,
            barPercentage: 0.45,
            categoryPercentage: 0.7
          },
          {
            type: 'bar',
            label: 'Zone C',
            data: [0, 0, 350, 0, 470, 300, 390, 0],
            backgroundColor: '#ff9d1e',
            borderRadius: 3,
            barPercentage: 0.45,
            categoryPercentage: 0.7
          }
        ]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        plugins: { legend: { display: false } },
        scales: {
          x: { grid: { color: 'rgba(27, 90, 125, 0.22)' } },
          y: {
            min: 0,
            max: 800,
            ticks: { stepSize: 200 },
            grid: { color: 'rgba(27, 90, 125, 0.25)' }
          }
        }
      }
    });

    // 2. Alarm Trend Chart
    const alarmCtx = document.getElementById('alarmChart').getContext('2d');
    const alarmChart = new Chart(alarmCtx, {
      type: 'line',
      data: {
        labels: ['0%', '20%', '40%', '60%', '70%', '80%', '90%', '100%'],
        datasets: [
          {
            label: 'Trend',
            data: [180, 420, 380, 620, 1350, 720, 840, 1480],
            borderColor: '#00e5ff',
            backgroundColor: 'rgba(0, 229, 255, 0.16)',
            borderWidth: 2.5,
            fill: true,
            tension: 0.35,
            pointRadius: 3,
            pointBackgroundColor: '#00e5ff'
          },
          {
            label: 'Limit',
            data: [220, 480, 520, 500, 720, 650, 420, 680],
            borderColor: '#ff9d1e',
            backgroundColor: 'transparent',
            borderWidth: 2,
            tension: 0.35,
            pointRadius: 2
          }
        ]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        plugins: { legend: { display: false } },
        scales: {
          x: { grid: { color: 'rgba(27, 90, 125, 0.22)' } },
          y: {
            min: 0,
            max: 1800,
            ticks: { stepSize: 400 },
            grid: { color: 'rgba(27, 90, 125, 0.25)' }
          }
        }
      }
    });

    // 3. Sim
