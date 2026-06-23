<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LabPulse — Computer Lab Dashboard</title>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">
<script src="https://cdn.tailwindcss.com"></script>
<style>
  :root {
    --bg: #0c0f14;
    --bg-elevated: #13171e;
    --bg-card: #181d27;
    --bg-card-hover: #1e2433;
    --fg: #e8eaed;
    --fg-muted: #7a8299;
    --fg-dim: #4a5068;
    --accent: #f0a500;
    --accent-dim: rgba(240, 165, 0, 0.15);
    --accent-glow: rgba(240, 165, 0, 0.3);
    --available: #22c55e;
    --available-dim: rgba(34, 197, 94, 0.12);
    --occupied: #ef4444;
    --occupied-dim: rgba(239, 68, 68, 0.12);
    --reserved: #f59e0b;
    --reserved-dim: rgba(245, 158, 11, 0.12);
    --maintenance: #6366f1;
    --maintenance-dim: rgba(99, 102, 241, 0.12);
    --border: #232a3a;
    --border-light: #2d3548;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }
  html { scroll-behavior: smooth; }

  body {
    font-family: 'Space Grotesk', sans-serif;
    background: var(--bg);
    color: var(--fg);
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* Background atmosphere */
  body::before {
    content: '';
    position: fixed;
    top: -30%;
    left: -10%;
    width: 60%;
    height: 60%;
    background: radial-gradient(ellipse, rgba(240,165,0,0.04) 0%, transparent 70%);
    pointer-events: none;
    z-index: 0;
  }
  body::after {
    content: '';
    position: fixed;
    bottom: -20%;
    right: -10%;
    width: 50%;
    height: 50%;
    background: radial-gradient(ellipse, rgba(34,197,94,0.03) 0%, transparent 70%);
    pointer-events: none;
    z-index: 0;
  }

  .mono { font-family: 'JetBrains Mono', monospace; }

  /* Scrollbar */
  ::-webkit-scrollbar { width: 6px; }
  ::-webkit-scrollbar-track { background: var(--bg); }
  ::-webkit-scrollbar-thumb { background: var(--border-light); border-radius: 3px; }
  ::-webkit-scrollbar-thumb:hover { background: var(--fg-dim); }

  /* Status dot pulse */
  @keyframes pulse-green {
    0%, 100% { box-shadow: 0 0 0 0 rgba(34,197,94,0.5); }
    50% { box-shadow: 0 0 0 6px rgba(34,197,94,0); }
  }
  @keyframes pulse-red {
    0%, 100% { box-shadow: 0 0 0 0 rgba(239,68,68,0.4); }
    50% { box-shadow: 0 0 0 5px rgba(239,68,68,0); }
  }
  @keyframes pulse-amber {
    0%, 100% { box-shadow: 0 0 0 0 rgba(245,158,11,0.4); }
    50% { box-shadow: 0 0 0 5px rgba(245,158,11,0); }
  }
  .dot-available { animation: pulse-green 2s infinite; }
  .dot-occupied { animation: pulse-red 2s infinite; }
  .dot-reserved { animation: pulse-amber 2s infinite; }

  /* Card hover lift */
  .pc-card {
    transition: transform 0.25s ease, box-shadow 0.25s ease, border-color 0.25s ease;
  }
  .pc-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 12px 40px rgba(0,0,0,0.4);
    border-color: var(--border-light);
  }

  /* Filter button */
  .filter-btn {
    transition: all 0.2s ease;
    border: 1px solid var(--border);
    background: var(--bg-card);
    color: var(--fg-muted);
    cursor: pointer;
  }
  .filter-btn:hover {
    border-color: var(--border-light);
    color: var(--fg);
    background: var(--bg-card-hover);
  }
  .filter-btn.active {
    border-color: var(--accent);
    color: var(--accent);
    background: var(--accent-dim);
  }

  /* Timeline */
  .timeline-item {
    position: relative;
    padding-left: 28px;
    border-left: 2px solid var(--border);
    margin-left: 8px;
    transition: border-color 0.2s;
  }
  .timeline-item:hover { border-left-color: var(--accent); }
  .timeline-item::before {
    content: '';
    position: absolute;
    left: -7px;
    top: 6px;
    width: 12px;
    height: 12px;
    border-radius: 50%;
    border: 2px solid var(--border-light);
    background: var(--bg-card);
    transition: all 0.2s;
  }
  .timeline-item:hover::before {
    border-color: var(--accent);
    background: var(--accent-dim);
  }
  .timeline-item.active-now {
    border-left-color: var(--accent);
  }
  .timeline-item.active-now::before {
    border-color: var(--accent);
    background: var(--accent);
    box-shadow: 0 0 10px var(--accent-glow);
  }
  .timeline-item.past {
    opacity: 0.45;
    border-left-color: var(--fg-dim);
  }
  .timeline-item.past::before {
    border-color: var(--fg-dim);
    background: var(--fg-dim);
  }

  /* Spec tag */
  .spec-tag {
    background: var(--bg-elevated);
    border: 1px solid var(--border);
    font-size: 0.68rem;
    padding: 2px 7px;
    border-radius: 4px;
    color: var(--fg-muted);
    white-space: nowrap;
  }

  /* Stats card glow */
  .stat-card {
    position: relative;
    overflow: hidden;
  }
  .stat-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0;
    width: 100%; height: 3px;
  }
  .stat-card.green::before { background: linear-gradient(90deg, var(--available), transparent); }
  .stat-card.red::before { background: linear-gradient(90deg, var(--occupied), transparent); }
  .stat-card.amber::before { background: linear-gradient(90deg, var(--reserved), transparent); }
  .stat-card.indigo::before { background: linear-gradient(90deg, var(--maintenance), transparent); }

  /* Modal */
  .modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.7);
    backdrop-filter: blur(6px);
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: center;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.3s ease;
  }
  .modal-overlay.show {
    opacity: 1;
    pointer-events: all;
  }
  .modal-content {
    background: var(--bg-card);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 32px;
    max-width: 520px;
    width: 90%;
    transform: scale(0.92) translateY(20px);
    transition: transform 0.3s ease;
  }
  .modal-overlay.show .modal-content {
    transform: scale(1) translateY(0);
  }

  /* Toast */
  .toast-container {
    position: fixed;
    top: 20px;
    right: 20px;
    z-index: 200;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  .toast {
    background: var(--bg-card);
    border: 1px solid var(--border-light);
    border-radius: 10px;
    padding: 14px 20px;
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 0.88rem;
    box-shadow: 0 10px 40px rgba(0,0,0,0.5);
    transform: translateX(120%);
    transition: transform 0.4s cubic-bezier(0.22, 1, 0.36, 1);
    max-width: 360px;
  }
  .toast.show { transform: translateX(0); }

  /* Search */
  .search-input {
    background: var(--bg-elevated);
    border: 1px solid var(--border);
    color: var(--fg);
    outline: none;
    transition: border-color 0.2s;
  }
  .search-input:focus {
    border-color: var(--accent);
    box-shadow: 0 0 0 3px var(--accent-dim);
  }
  .search-input::placeholder { color: var(--fg-dim); }

  /* Floating particles */
  .particle {
    position: fixed;
    width: 2px;
    height: 2px;
    background: var(--accent);
    border-radius: 50%;
    pointer-events: none;
    opacity: 0;
    z-index: 0;
  }

  @keyframes float-up {
    0% { opacity: 0; transform: translateY(0) scale(1); }
    15% { opacity: 0.6; }
    85% { opacity: 0.3; }
    100% { opacity: 0; transform: translateY(-120vh) scale(0.3); }
  }

  /* Live indicator blink */
  @keyframes blink-live {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.3; }
  }
  .live-blink { animation: blink-live 1.5s infinite; }

  /* Smooth section reveals */
  .reveal-section {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.6s ease, transform 0.6s ease;
  }
  .reveal-section.visible {
    opacity: 1;
    transform: translateY(0);
  }

  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after {
      animation-duration: 0.01ms !important;
      transition-duration: 0.01ms !important;
    }
  }

  @media (max-width: 768px) {
    .pc-grid { grid-template-columns: 1fr !important; }
    .stats-grid { grid-template-columns: repeat(2, 1fr) !important; }
    .main-layout { flex-direction: column !important; }
    .sidebar { width: 100% !important; max-height: 500px; overflow-y: auto; }
  }
</style>
</head>
<body>

<!-- Toast container -->
<div class="toast-container" id="toastContainer"></div>

<!-- Modal -->
<div class="modal-overlay" id="pcModal" role="dialog" aria-modal="true" aria-label="Computer details">
  <div class="modal-content" id="pcModalContent"></div>
</div>

<!-- Floating particles -->
<div id="particles" aria-hidden="true"></div>

<!-- HEADER -->
<header style="background: var(--bg-elevated); border-bottom: 1px solid var(--border); position: sticky; top: 0; z-index: 50; backdrop-filter: blur(12px); background: rgba(19,23,30,0.85);">
  <div style="max-width: 1440px; margin: 0 auto; padding: 14px 28px; display: flex; align-items: center; justify-content: space-between; flex-wrap: wrap; gap: 12px;">
    <div style="display: flex; align-items: center; gap: 14px;">
      <div style="width: 38px; height: 38px; background: var(--accent); border-radius: 10px; display: flex; align-items: center; justify-content: center;">
        <i class="fas fa-microchip" style="color: var(--bg); font-size: 18px;"></i>
      </div>
      <div>
        <h1 style="font-size: 1.15rem; font-weight: 700; letter-spacing: -0.5px;">LabPulse</h1>
        <p style="font-size: 0.7rem; color: var(--fg-muted); margin-top: -1px;">Block A — Computer Lab 201</p>
      </div>
    </div>
    <div style="display: flex; align-items: center; gap: 20px; flex-wrap: wrap;">
      <div style="display: flex; align-items: center; gap: 7px;">
        <span style="width: 7px; height: 7px; background: var(--available); border-radius: 50;" class="live-blink"></span>
        <span style="font-size: 0.75rem; color: var(--available); font-weight: 500;">LIVE</span>
      </div>
      <div class="mono" style="font-size: 0.85rem; color: var(--fg-muted);" id="liveClock">--:--:--</div>
      <div style="font-size: 0.78rem; color: var(--fg-muted);" id="liveDate">---</div>
      <button onclick="refreshData()" style="background: var(--bg-card); border: 1px solid var(--border); color: var(--fg-muted); padding: 7px 14px; border-radius: 8px; cursor: pointer; font-size: 0.78rem; display: flex; align-items: center; gap: 6px; transition: all 0.2s;" onmouseover="this.style.borderColor='var(--accent)';this.style.color='var(--accent)'" onmouseout="this.style.borderColor='var(--border)';this.style.color='var(--fg-muted)'" aria-label="Refresh data">
        <i class="fas fa-sync-alt" id="refreshIcon"></i> Refresh
      </button>
    </div>
  </div>
</header>

<!-- MAIN CONTENT -->
<main style="max-width: 1440px; margin: 0 auto; padding: 24px 28px 60px; position: relative; z-index: 1;">

  <!-- Stats Row -->
  <section class="reveal-section" style="display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px; margin-bottom: 28px;" class="stats-grid">
    <div class="stat-card green" style="background: var(--bg-card); border: 1px solid var(--border); border-radius: 14px; padding: 20px 22px;">
      <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 10px;">
        <span style="font-size: 0.75rem; color: var(--fg-muted); text-transform: uppercase; letter-spacing: 1px;">Available</span>
        <i class="fas fa-check-circle" style="color: var(--available); font-size: 1rem;"></i>
      </div>
      <div style="font-size: 2rem; font-weight: 700; color: var(--available);" id="statAvailable">--</div>
      <div style="font-size: 0.72rem; color: var(--fg-dim); margin-top: 4px;" id="statAvailablePct">--% of total</div>
    </div>
    <div class="stat-card red" style="background: var(--bg-card); border: 1px solid var(--border); border-radius: 14px; padding: 20px 22px;">
      <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 10px;">
        <span style="font-size: 0.75rem; color: var(--fg-muted); text-transform: uppercase; letter-spacing: 1px;">In Use</span>
        <i class="fas fa-user" style="color: var(--occupied); font-size: 1rem;"></i>
      </div>
      <div style="font-size: 2rem; font-weight: 700; color: var(--occupied);" id="statOccupied">--</div>
      <div style="font-size: 0.72rem; color: var(--fg-dim); margin-top: 4px;" id="statOccupiedPct">--% of total</div>
    </div>
    <div class="stat-card amber" style="background: var(--bg-card); border: 1px solid var(--border); border-radius: 14px; padding: 20px 22px;">
      <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 10px;">
        <span style="font-size: 0.75rem; color: var(--fg-muted); text-transform: uppercase; letter-spacing: 1px;">Reserved</span>
        <i class="fas fa-clock" style="color: var(--reserved); font-size: 1rem;"></i>
      </div>
      <div style="font-size: 2rem; font-weight: 700; color: var(--reserved);" id="statReserved">--</div>
      <div style="font-size: 0.72rem; color: var(--fg-dim); margin-top: 4px;">For upcoming sessions</div>
    </div>
    <div class="stat-card indigo" style="background: var(--bg-card); border: 1px solid var(--border); border-radius: 14px; padding: 20px 22px;">
      <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 10px;">
        <span style="font-size: 0.75rem; color: var(--fg-muted); text-transform: uppercase; letter-spacing: 1px;">Maintenance</span>
        <i class="fas fa-wrench" style="color: var(--maintenance); font-size: 1rem;"></i>
      </div>
      <div style="font-size: 2rem; font-weight: 700; color: var(--maintenance);" id="statMaintenance">--</div>
      <div style="font-size: 0.72rem; color: var(--fg-dim); margin-top: 4px;">Under repair / update</div>
    </div>
  </section>

  <!-- Current Session Banner -->
  <section class="reveal-section" id="currentSessionBanner" style="display: none; background: linear-gradient(135deg, var(--accent-dim), transparent); border: 1px solid rgba(240,165,0,0.2); border-radius: 14px; padding: 18px 24px; margin-bottom: 28px;">
    <div style="display: flex; align-items: center; gap: 14px; flex-wrap: wrap;">
      <div style="width: 40px; height: 40px; background: var(--accent); border-radius: 10px; display: flex; align-items: center; justify-content: center; flex-shrink: 0;">
        <i class="fas fa-broadcast-tower" style="color: var(--bg); font-size: 16px;"></i>
      </div>
      <div style="flex: 1; min-width: 200px;">
        <div style="font-size: 0.68rem; color: var(--accent); text-transform: uppercase; letter-spacing: 1.5px; font-weight: 600; margin-bottom: 2px;">Happening Now</div>
        <div style="font-size: 1rem; font-weight: 600;" id="currentSessionTitle">---</div>
        <div style="font-size: 0.78rem; color: var(--fg-muted); margin-top: 2px;" id="currentSessionDetail">---</div>
      </div>
      <div class="mono" style="font-size: 0.82rem; color: var(--accent); background: var(--accent-dim); padding: 6px 14px; border-radius: 8px;" id="currentSessionTime">--:--</div>
    </div>
  </section>

  <!-- Main Layout: Computers + Sidebar -->
  <div class="main-layout" style="display: flex; gap: 24px;">

    <!-- Computers Section -->
    <div style="flex: 1; min-width: 0;">
      <!-- Toolbar -->
      <div class="reveal-section" style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 18px; flex-wrap: wrap; gap: 12px;">
        <div style="display: flex; align-items: center; gap: 8px; flex-wrap: wrap;">
          <button class="filter-btn active" data-filter="all" onclick="setFilter('all', this)" style="padding: 7px 16px; border-radius: 8px; font-size: 0.8rem; font-family: inherit;">All</button>
          <button class="filter-btn" data-filter="available" onclick="setFilter('available', this)" style="padding: 7px 16px; border-radius: 8px; font-size: 0.8rem; font-family: inherit;">
            <span style="display:inline-block;width:7px;height:7px;background:var(--available);border-radius:50%;margin-right:4px;"></span>Available
          </button>
          <button class="filter-btn" data-filter="occupied" onclick="setFilter('occupied', this)" style="padding: 7px 16px; border-radius: 8px; font-size: 0.8rem; font-family: inherit;">
            <span style="display:inline-block;width:7px;height:7px;background:var(--occupied);border-radius:50%;margin-right:4px;"></span>In Use
          </button>
          <button class="filter-btn" data-filter="reserved" onclick="setFilter('reserved', this)" style="padding: 7px 16px; border-radius: 8px; font-size: 0.8rem; font-family: inherit;">
            <span style="display:inline-block;width:7px;height:7px;background:var(--reserved);border-radius:50%;margin-right:4px;"></span>Reserved
          </button>
          <button class="filter-btn" data-filter="maintenance" onclick="setFilter('maintenance', this)" style="padding: 7px 16px; border-radius: 8px; font-size: 0.8rem; font-family: inherit;">
            <span style="display:inline-block;width:7px;height:7px;background:var(--maintenance);border-radius:50%;margin-right:4px;"></span>Maintenance
          </button>
        </div>
        <div style="position: relative;">
          <i class="fas fa-search" style="position: absolute; left: 12px; top: 50%; transform: translateY(-50%); color: var(--fg-dim); font-size: 0.78rem;"></i>
          <input type="text" class="search-input" id="searchInput" placeholder="Search PC name or spec..." style="padding: 8px 14px 8px 34px; border-radius: 8px; font-size: 0.82rem; font-family: inherit; width: 220px;" oninput="filterComputers()" aria-label="Search computers">
        </div>
      </div>

      <!-- PC Grid -->
      <div class="pc-grid reveal-section" id="pcGrid" style="display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 14px;">
        <!-- Populated by JS -->
      </div>

      <div id="noResults" style="display: none; text-align: center; padding: 60px 20px; color: var(--fg-dim);">
        <i class="fas fa-search" style="font-size: 2rem; margin-bottom: 12px; display: block;"></i>
        <p style="font-size: 0.95rem;">No computers match your criteria</p>
      </div>
    </div>

    <!-- Sidebar: Schedule -->
    <aside class="sidebar reveal-section" style="width: 380px; flex-shrink: 0;">
      <div style="background: var(--bg-card); border: 1px solid var(--border); border-radius: 14px; padding: 22px; position: sticky; top: 80px;">
        <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 20px;">
          <h2 style="font-size: 1.05rem; font-weight: 700;">Today's Schedule</h2>
          <span class="mono" style="font-size: 0.7rem; color: var(--fg-dim);" id="scheduleDate">---</span>
        </div>

        <!-- Schedule Tabs -->
        <div style="display: flex; gap: 6px; margin-bottom: 18px;">
          <button class="filter-btn active" id="tabAll" onclick="setScheduleTab('all')" style="padding: 5px 12px; border-radius: 6px; font-size: 0.73rem; font-family: inherit;">All</button>
          <button class="filter-btn" id="tabClass" onclick="setScheduleTab('class')" style="padding: 5px 12px; border-radius: 6px; font-size: 0.73rem; font-family: inherit;">
            <i class="fas fa-chalkboard-teacher" style="margin-right: 4px; font-size: 0.65rem;"></i>Classes
          </button>
          <button class="filter-btn" id="tabMeeting" onclick="setScheduleTab('meeting')" style="padding: 5px 12px; border-radius: 6px; font-size: 0.73rem; font-family: inherit;">
            <i class="fas fa-users" style="margin-right: 4px; font-size: 0.65rem;"></i>Meetings
          </button>
          <button class="filter-btn" id="tabEvent" onclick="setScheduleTab('event')" style="padding: 5px 12px; border-radius: 6px; font-size: 0.73rem; font-family: inherit;">
            <i class="fas fa-calendar-alt" style="margin-right: 4px; font-size: 0.65rem;"></i>Events
          </button>
        </div>

        <!-- Timeline -->
        <div id="scheduleTimeline" style="display: flex; flex-direction: column; gap: 0;">
          <!-- Populated by JS -->
        </div>

        <!-- Utilization bar -->
        <div style="margin-top: 22px; padding-top: 18px; border-top: 1px solid var(--border);">
          <div style="display: flex; justify-content: space-between; margin-bottom: 8px;">
            <span style="font-size: 0.75rem; color: var(--fg-muted);">Lab Utilization Today</span>
            <span class="mono" style="font-size: 0.75rem; color: var(--accent);" id="utilizationPct">--%</span>
          </div>
          <div style="height: 6px; background: var(--bg-elevated); border-radius: 3px; overflow: hidden;">
            <div id="utilizationBar" style="height: 100%; background: linear-gradient(90deg, var(--accent), #ff6b35); border-radius: 3px; width: 0%; transition: width 1s ease;"></div>
          </div>
          <div style="font-size: 0.68rem; color: var(--fg-dim); margin-top: 6px;" id="utilizationDetail">-- hours booked out of 12</div>
        </div>
      </div>
    </aside>
  </div>

  <!-- Upcoming Next Section -->
  <section class="reveal-section" style="margin-top: 32px;">
    <h2 style="font-size: 1.1rem; font-weight: 700; margin-bottom: 16px;">Upcoming Sessions</h2>
    <div id="upcomingGrid" style="display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 14px;">
      <!-- Populated by JS -->
    </div>
  </section>
</main>

<!-- Footer -->
<footer style="border-top: 1px solid var(--border); padding: 20px 28px; text-align: center; color: var(--fg-dim); font-size: 0.72rem; position: relative; z-index: 1;">
  LabPulse Dashboard — Block A, Computer Lab 201 — Last synced <span id="lastSync" class="mono">--:--</span>
</footer>

<script>
// ==================== DATA ====================

const computers = [
  { id: 'PC-01', name: 'Alpha-01', status: 'available', cpu: 'Intel i7-12700', ram: '32GB DDR4', gpu: 'RTX 3060 12GB', storage: '512GB NVMe', os: 'Windows 11 Pro', user: null, session: null },
  { id: 'PC-02', name: 'Alpha-02', status: 'occupied', cpu: 'Intel i7-12700', ram: '32GB DDR4', gpu: 'RTX 3060 12GB', storage: '512GB NVMe', os: 'Windows 11 Pro', user: 'Rahul Sharma', session: 'Personal Work' },
  { id: 'PC-03', name: 'Alpha-03', status: 'available', cpu: 'Intel i5-12400', ram: '16GB DDR4', gpu: 'GTX 1660 6GB', storage: '256GB NVMe', os: 'Ubuntu 22.04', user: null, session: null },
  { id: 'PC-04', name: 'Alpha-04', status: 'reserved', cpu: 'Intel i7-12700', ram: '32GB DDR4', gpu: 'RTX 3060 12GB', storage: '512GB NVMe', os: 'Windows 11 Pro', user: null, session: 'DBMS Lab - 2:00 PM', reservedFor: 'DBMS Lab (Section B)' },
  { id: 'PC-05', name: 'Alpha-05', status: 'available', cpu: 'AMD Ryzen 7 5800X', ram: '32GB DDR4', gpu: 'RTX 3070 8GB', storage: '1TB NVMe', os: 'Windows 11 Pro', user: null, session: null },
  { id: 'PC-06', name: 'Alpha-06', status: 'occupied', cpu: 'AMD Ryzen 7 5800X', ram: '32GB DDR4', gpu: 'RTX 3070 8GB', storage: '1TB NVMe', os: 'Windows 11 Pro', user: 'Priya Patel', session: 'Final Year Project' },
  { id: 'PC-07', name: 'Beta-01', status: 'available', cpu: 'Intel i5-12400', ram: '16GB DDR4', gpu: 'GTX 1660 6GB', storage: '256GB NVMe', os: 'Ubuntu 22.04', user: null, session: null },
  { id: 'PC-08', name: 'Beta-02', status: 'maintenance', cpu: 'Intel i5-12400', ram: '16GB DDR4', gpu: 'GTX 1660 6GB', storage: '256GB NVMe', os: 'Windows 11 Pro', user: null, session: null, maintReason: 'RAM replacement in progress' },
  { id: 'PC-09', name: 'Beta-03', status: 'available', cpu: 'Intel i7-12700', ram: '32GB DDR4', gpu: 'RTX 3060 12GB', storage: '512GB NVMe', os: 'Windows 11 Pro', user: null, session: null },
  { id: 'PC-10', name: 'Beta-04', status: 'occupied', cpu: 'AMD Ryzen 5 5600X', ram: '16GB DDR4', gpu: 'RTX 3060 12GB', storage: '512GB NVMe', os: 'Windows 11 Pro', user: 'Amit Kumar', session: 'Data Structures Lab' },
  { id: 'PC-11', name: 'Beta-05', status: 'available', cpu: 'AMD Ryzen 5 5600X', ram: '16GB DDR4', gpu: 'RTX 3060 12GB', storage: '512GB NVMe', os: 'Ubuntu 22.04', user: null, session: null },
  { id: 'PC-12', name: 'Beta-06', status: 'reserved', cpu: 'Intel i7-12700', ram: '32GB DDR4', gpu: 'RTX 3070 8GB', storage: '1TB NVMe', os: 'Windows 11 Pro', user: null, session: 'Faculty Meeting - 3:30 PM', reservedFor: 'Faculty Meeting' },
  { id: 'PC-13', name: 'Gamma-01', status: 'available', cpu: 'Intel i7-12700K', ram: '64GB DDR5', gpu: 'RTX 4070 12GB', storage: '1TB NVMe', os: 'Windows 11 Pro', user: null, session: null },
  { id: 'PC-14', name: 'Gamma-02', status: 'occupied', cpu: 'Intel i7-12700K', ram: '64GB DDR5', gpu: 'RTX 4070 12GB', storage: '1TB NVMe', os: 'Windows 11 Pro', user: 'Sneha Reddy', session: 'ML Model Training' },
  { id: 'PC-15', name: 'Gamma-03', status: 'available', cpu: 'AMD Ryzen 9 5900X', ram: '64GB DDR4', gpu: 'RTX 4070 12GB', storage: '2TB NVMe', os: 'Ubuntu 22.04', user: null, session: null },
  { id: 'PC-16', name: 'Gamma-04', status: 'available', cpu: 'AMD Ryzen 9 5900X', ram: '64GB DDR4', gpu: 'RTX 4070 12GB', storage: '2TB NVMe', os: 'Windows 11 Pro', user: null, session: null },
  { id: 'PC-17', name: 'Gamma-05', status: 'maintenance', cpu: 'Intel i7-12700K', ram: '64GB DDR5', gpu: 'RTX 4070 12GB', storage: '1TB NVMe', os: 'Windows 11 Pro', user: null, session: null, maintReason: 'GPU driver update & stress test' },
  { id: 'PC-18', name: 'Gamma-06', status: 'available', cpu: 'Intel i7-12700K', ram: '64GB DDR5', gpu: 'RTX 4070 12GB', storage: '1TB NVMe', os: 'Windows 11 Pro', user: null, session: null },
  { id: 'PC-19', name: 'Delta-01', status: 'occupied', cpu: 'Intel i5-12400', ram: '16GB DDR4', gpu: 'Integrated UHD 730', storage: '256GB NVMe', os: 'Ubuntu 22.04', user: 'Vikram Singh', session: 'OS Lab Assignment' },
  { id: 'PC-20', name: 'Delta-02', status: 'available', cpu: 'Intel i5-12400', ram: '16GB DDR4', gpu: 'Integrated UHD 730', storage: '256GB NVMe', os: 'Ubuntu 22.04', user: null, session: null },
  { id: 'PC-21', name: 'Delta-03', status: 'available', cpu: 'Intel i5-12400', ram: '16GB DDR4', gpu: 'Integrated UHD 730', storage: '256GB NVMe', os: 'Windows 11 Pro', user: null, session: null },
  { id: 'PC-22', name: 'Delta-04', status: 'occupied', cpu: 'Intel i5-12400', ram: '16GB DDR4', gpu: 'Integrated UHD 730', storage: '256GB NVMe', os: 'Windows 11 Pro', user: 'Kavya Nair', session: 'Compiler Design Lab' },
  { id: 'PC-23', name: 'Delta-05', status: 'available', cpu: 'Intel i5-12400', ram: '16GB DDR4', gpu: 'GTX 1660 6GB', storage: '256GB NVMe', os: 'Ubuntu 22.04', user: null, session: null },
  { id: 'PC-24', name: 'Delta-06', status: 'reserved', cpu: 'Intel i5-12400', ram: '16GB DDR4', gpu: 'GTX 1660 6GB', storage: '256GB NVMe', os: 'Windows 11 Pro', user: null, session: 'Workshop - 4:00 PM', reservedFor: 'AI/ML Workshop' },
  { id: 'PC-25', name: 'Epsilon-01', status: 'available', cpu: 'AMD Ryzen 7 5800X', ram: '32GB DDR4', gpu: 'RTX 3070 8GB', storage: '1TB NVMe', os: 'Windows 11 Pro', user: null, session: null },
  { id: 'PC-26', name: 'Epsilon-02', status: 'occupied', cpu: 'AMD Ryzen 7 5800X', ram: '32GB DDR4', gpu: 'RTX 3070 8GB', storage: '1TB NVMe', os: 'Windows 11 Pro', user: 'Arjun Menon', session: 'Game Dev Project' },
  { id: 'PC-27', name: 'Epsilon-03', status: 'available', cpu: 'AMD Ryzen 7 5800X', ram: '32GB DDR4', gpu: 'RTX 3070 8GB', storage: '1TB NVMe', os: 'Ubuntu 22.04', user: null, session: null },
  { id: 'PC-28', name: 'Epsilon-04', status: 'available', cpu: 'Intel i7-12700', ram: '32GB DDR4', gpu: 'RTX 3060 12GB', storage: '512GB NVMe', os: 'Windows 11 Pro', user: null, session: null },
  { id: 'PC-29', name: 'Epsilon-05', status: 'maintenance', cpu: 'Intel i7-12700', ram: '32GB DDR4', gpu: 'RTX 3060 12GB', storage: '512GB NVMe', os: 'Windows 11 Pro', user: null, session: null, maintReason: 'Motherboard issue — replacement ordered' },
  { id: 'PC-30', name: 'Epsilon-06', status: 'available', cpu: 'Intel i7-12700', ram: '32GB DDR4', gpu: 'RTX 3060 12GB', storage: '512GB NVMe', os: 'Windows 11 Pro', user: null, session: null },
];

// Schedule data — time in 24h format
const today = new Date();
const dayNames = ['Sunday','Monday','Tuesday','Wednesday','Thursday','Friday','Saturday'];
const dayName = dayNames[today.getDay()];

// Use weekday schedule, fallback to a generic one on weekends
const scheduleWeekday = [
  { time: '08:00', end: '09:30', title: 'Data Structures Lab', type: 'class', section: 'CS - Section A', instructor: 'Dr. Mehta', pcs: ['PC-10','PC-19','PC-22','PC-02','PC-06'], room: 'Lab 201' },
  { time: '09:45', end: '11:15', title: 'Operating Systems Lab', type: 'class', section: 'CS - Section B', instructor: 'Prof. Gupta', pcs: ['PC-03','PC-07','PC-11','PC-20','PC-21'], room: 'Lab 201' },
  { time: '11:30', end: '12:30', title: 'CS Department Meeting', type: 'meeting', section: 'Faculty Only', instructor: 'HOD — Dr. Rao', pcs: ['PC-12','PC-04'], room: 'Lab 201' },
  { time: '13:00', end: '14:30', title: 'DBMS Lab', type: 'class', section: 'CS - Section B', instructor: 'Dr. Sharma', pcs: ['PC-04','PC-01','PC-05','PC-09','PC-12'], room: 'Lab 201' },
  { time: '14:45', end: '16:15', title: 'Compiler Design Lab', type: 'class', section: 'CS - Section A', instructor: 'Prof. Iyer', pcs: ['PC-22','PC-19','PC-02','PC-06','PC-10'], room: 'Lab 201' },
  { time: '16:30', end: '18:00', title: 'AI/ML Workshop', type: 'event', section: 'Open for All Students', instructor: 'Guest Speaker — Prof. Desai', pcs: ['PC-24','PC-13','PC-14','PC-15','PC-16','PC-18'], room: 'Lab 201' },
  { time: '18:15', end: '19:45', title: 'Web Development Club', type: 'event', section: 'Club Activity', instructor: 'Student Coordinator — Ankit', pcs: ['PC-25','PC-26','PC-27','PC-28','PC-30'], room: 'Lab 201' },
];

const scheduleWeekend = [
  { time: '10:00', end: '13:00', title: 'Open Lab Hours', type: 'event', section: 'All Students', instructor: 'Lab Assistant on Duty', pcs: [], room: 'Lab 201' },
  { time: '14:00', end: '17:00', title: 'Hackathon Prep Session', type: 'event', section: 'Registered Teams', instructor: 'Prof. Nair', pcs: ['PC-13','PC-14','PC-15','PC-16','PC-18','PC-25','PC-26','PC-27'], room: 'Lab 201' },
];

const schedule = (today.getDay() === 0 || today.getDay() === 6) ? scheduleWeekend : scheduleWeekday;


// ==================== STATE ====================
let currentFilter = 'all';
let currentScheduleTab = 'all';
let searchQuery = '';


// ==================== HELPERS ====================

function timeToMinutes(t) {
  const [h, m] = t.split(':').map(Number);
  return h * 60 + m;
}

function getCurrentMinutes() {
  const n = new Date();
  return n.getHours() * 60 + n.getMinutes();
}

function getStatusColor(status) {
  const map = { available: 'var(--available)', occupied: 'var(--occupied)', reserved: 'var(--reserved)', maintenance: 'var(--maintenance)' };
  return map[status] || 'var(--fg-dim)';
}

function getStatusBg(status) {
  const map = { available: 'var(--available-dim)', occupied: 'var(--occupied-dim)', reserved: 'var(--reserved-dim)', maintenance: 'var(--maintenance-dim)' };
  return map[status] || 'transparent';
}

function getStatusLabel(status) {
  const map = { available: 'Available', occupied: 'In Use', reserved: 'Reserved', maintenance: 'Maintenance' };
  return map[status] || status;
}

function getDotClass(status) {
  const map = { available: 'dot-available', occupied: 'dot-occupied', reserved: 'dot-reserved' };
  return map[status] || '';
}

function getTypeIcon(type) {
  const map = { class: 'fa-chalkboard-teacher', meeting: 'fa-users', event: 'fa-calendar-alt' };
  return map[type] || 'fa-clock';
}

function getTypeColor(type) {
  const map = { class: '#22c55e', meeting: '#f0a500', event: '#6366f1' };
  return map[type] || 'var(--fg-muted)';
}


// ==================== RENDER ====================

function renderStats() {
  const counts = { available: 0, occupied: 0, reserved: 0, maintenance: 0 };
  computers.forEach(c => counts[c.status]++);
  const total = computers.length;

  document.getElementById('statAvailable').textContent = counts.available;
  document.getElementById('statOccupied').textContent = counts.occupied;
  document.getElementById('statReserved').textContent = counts.reserved;
  document.getElementById('statMaintenance').textContent = counts.maintenance;

  document.getElementById('statAvailablePct').textContent = Math.round(counts.available / total * 100) + '% of total';
  document.getElementById('statOccupiedPct').textContent = Math.round(counts.occupied / total * 100) + '% of total';
}

function renderComputers() {
  const grid = document.getElementById('pcGrid');
  const noResults = document.getElementById('noResults');
  grid.innerHTML = '';

  let filtered = computers;

  // Apply status filter
  if (currentFilter !== 'all') {
    filtered = filtered.filter(c => c.status === currentFilter);
  }

  // Apply search
  if (searchQuery) {
    const q = searchQuery.toLowerCase();
    filtered = filtered.filter(c =>
      c.name.toLowerCase().includes(q) ||
      c.id.toLowerCase().includes(q) ||
      c.cpu.toLowerCase().includes(q) ||
      c.ram.toLowerCase().includes(q) ||
      c.gpu.toLowerCase().includes(q) ||
      c.os.toLowerCase().includes(q)
    );
  }

  if (filtered.length === 0) {
    noResults.style.display = 'block';
    return;
  }
  noResults.style.display = 'none';

  filtered.forEach(pc => {
    const card = document.createElement('div');
    card.className = 'pc-card';
    card.setAttribute('role', 'button');
    card.setAttribute('tabindex', '0');
    card.setAttribute('aria-label', `${pc.name} - ${getStatusLabel(pc.status)}`);
    card.style.cssText = `background: var(--bg-card); border: 1px solid var(--border); border-radius: 12px; padding: 18px; cursor: pointer;`;

    const statusDot = `<span style="display:inline-block;width:8px;height:8px;border-radius:50%;background:${getStatusColor(pc.status)};" class="${getDotClass(pc.status)}"></span>`;

    let detailHTML = '';
    if (pc.status === 'occupied' && pc.user) {
      detailHTML = `<div style="margin-top: 10px; padding: 8px 10px; background: var(--occupied-dim); border-radius: 8px; border: 1px solid rgba(239,68,68,0.15);">
        <div style="font-size: 0.72rem; color: var(--occupied); font-weight: 600; margin-bottom: 2px;"><i class="fas fa-user" style="margin-right: 4px;"></i>${pc.user}</div>
        <div style="font-size: 0.65rem; color: var(--fg-muted);">${pc.session}</div>
      </div>`;
    } else if (pc.status === 'reserved') {
      detailHTML = `<div style="margin-top: 10px; padding: 8px 10px; background: var(--reserved-dim); border-radius: 8px; border: 1px solid rgba(245,158,11,0.15);">
        <div style="font-size: 0.72rem; color: var(--reserved); font-weight: 600;"><i class="fas fa-lock" style="margin-right: 4px;"></i>${pc.reservedFor}</div>
      </div>`;
    } else if (pc.status === 'maintenance') {
      detailHTML = `<div style="margin-top: 10px; padding: 8px 10px; background: var(--maintenance-dim); border-radius: 8px; border: 1px solid rgba(99,102,241,0.15);">
        <div style="font-size: 0.72rem; color: var(--maintenance); font-weight: 600;"><i class="fas fa-wrench" style="margin-right: 4px;"></i>${pc.maintReason}</div>
      </div>`;
    }

    card.innerHTML = `
      <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 12px;">
        <div style="display: flex; align-items: center; gap: 8px;">
          <i class="fas fa-desktop" style="color: var(--fg-dim); font-size: 0.9rem;"></i>
          <span style="font-weight: 600; font-size: 0.92rem;">${pc.name}</span>
          <span class="mono" style="font-size: 0.65rem; color: var(--fg-dim);">${pc.id}</span>
        </div>
        <div style="display: flex; align-items: center; gap: 6px; padding: 3px 10px; background: ${getStatusBg(pc.status)}; border-radius: 20px;">
          ${statusDot}
          <span style="font-size: 0.68rem; color: ${getStatusColor(pc.status)}; font-weight: 500;">${getStatusLabel(pc.status)}</span>
        </div>
      </div>
      <div style="display: flex; flex-wrap: wrap; gap: 5px;">
        <span class="spec-tag"><i class="fas fa-microchip" style="margin-right:3px;font-size:0.6rem;"></i>${pc.cpu}</span>
        <span class="spec-tag"><i class="fas fa-memory" style="margin-right:3px;font-size:0.6rem;"></i>${pc.ram}</span>
        <span class="spec-tag"><i class="fas fa-tv" style="margin-right:3px;font-size:0.6rem;"></i>${pc.gpu}</span>
        <span class="spec-tag"><i class="fas fa-hdd" style="margin-right:3px;font-size:0.6rem;"></i>${pc.storage}</span>
        <span class="spec-tag"><i class="fas fa-window-maximize" style="margin-right:3px;font-size:0.6rem;"></i>${pc.os}</span>
      </div>
      ${detailHTML}
    `;

    card.addEventListener('click', () => openPCModal(pc));
    card.addEventListener('keydown', (e) => { if (e.key === 'Enter') openPCModal(pc); });
    grid.appendChild(card);
  });
}

function renderSchedule() {
  const container = document.getElementById('scheduleTimeline');
  container.innerHTML = '';

  const now = getCurrentMinutes();
  let filteredSchedule = schedule;

  if (currentScheduleTab !== 'all') {
    filteredSchedule = schedule.filter(s => s.type === currentScheduleTab);
  }

  if (filteredSchedule.length === 0) {
    container.innerHTML = `<div style="text-align: center; padding: 30px; color: var(--fg-dim); font-size: 0.82rem;">No sessions of this type today</div>`;
    return;
  }

  filteredSchedule.forEach(s => {
    const startMin = timeToMinutes(s.time);
    const endMin = timeToMinutes(s.end);
    const isPast = endMin <= now;
    const isNow = startMin <= now && endMin > now;
    const isFuture = startMin > now;

    const item = document.createElement('div');
    item.className = `timeline-item ${isNow ? 'active-now' : ''} ${isPast ? 'past' : ''}`;
    item.style.cssText = 'padding-bottom: 22px;';

    const typeColor = getTypeColor(s.type);
    const typeIcon = getTypeIcon(s.type);

    item.innerHTML = `
      <div style="display: flex; align-items: flex-start; justify-content: space-between; gap: 8px;">
        <div style="min-width: 0;">
          <div style="display: flex; align-items: center; gap: 6px; margin-bottom: 3px;">
            <span style="font-size: 0.6rem; text-transform: uppercase; letter-spacing: 1px; color: ${typeColor}; font-weight: 600; background: ${typeColor}15; padding: 1px 6px; border-radius: 3px;">
              <i class="fas ${typeIcon}" style="margin-right: 2px;"></i>${s.type}
            </span>
            ${isNow ? '<span style="font-size:0.58rem;color:var(--accent);font-weight:700;letter-spacing:0.5px;">LIVE</span>' : ''}
          </div>
          <div style="font-size: 0.88rem; font-weight: 600; margin-bottom: 3px; ${isPast ? 'text-decoration: line-through; text-decoration-color: var(--fg-dim);' : ''}">${s.title}</div>
          <div style="font-size: 0.72rem; color: var(--fg-muted);">${s.section}</div>
          <div style="font-size: 0.68rem; color: var(--fg-dim); margin-top: 2px;"><i class="fas fa-user-tie" style="margin-right: 4px; font-size: 0.6rem;"></i>${s.instructor}</div>
          ${s.pcs.length > 0 ? `<div style="font-size: 0.63rem; color: var(--fg-dim); margin-top: 3px;"><i class="fas fa-desktop" style="margin-right: 4px;"></i>${s.pcs.length} PCs allocated</div>` : '<div style="font-size:0.63rem;color:var(--fg-dim);margin-top:3px;"><i class="fas fa-desktop" style="margin-right:4px;"></i>All available PCs</div>'}
        </div>
        <div class="mono" style="font-size: 0.72rem; color: ${isNow ? 'var(--accent)' : isPast ? 'var(--fg-dim)' : 'var(--fg-muted)'}; white-space: nowrap; flex-shrink: 0; padding-top: 2px;">
          ${s.time} – ${s.end}
        </div>
      </div>
    `;

    container.appendChild(item);
  });

  // Utilization
  let bookedMinutes = 0;
  schedule.forEach(s => {
    bookedMinutes += (timeToMinutes(s.end) - timeToMinutes(s.time));
  });
  const totalLabMinutes = 12 * 60; // 8 AM to 8 PM
  const utilPct = Math.min(100, Math.round(bookedMinutes / totalLabMinutes * 100));
  document.getElementById('utilizationPct').textContent = utilPct + '%';
  document.getElementById('utilizationBar').style.width = utilPct + '%';
  document.getElementById('utilizationDetail').textContent = `${(bookedMinutes / 60).toFixed(1)} hours booked out of 12`;
}

function renderCurrentSession() {
  const banner = document.getElementById('currentSessionBanner');
  const now = getCurrentMinutes();

  const active = schedule.find(s => {
    const start = timeToMinutes(s.time);
    const end = timeToMinutes(s.end);
    return start <= now && end > now;
  });

  if (active) {
    banner.style.display = 'block';
    document.getElementById('currentSessionTitle').textContent = active.title;
    document.getElementById('currentSessionDetail').textContent = `${active.section} — ${active.instructor} — ${active.pcs.length > 0 ? active.pcs.length + ' PCs in use' : 'Open access'}`;
    document.getElementById('currentSessionTime').textContent = `${active.time} – ${active.end}`;
  } else {
    banner.style.display = 'none';
  }
}

function renderUpcoming() {
  const container = document.getElementById('upcomingGrid');
  container.innerHTML = '';
  const now = getCurrentMinutes();

  const upcoming = schedule.filter(s => timeToMinutes(s.time) > now).slice(0, 4);

  if (upcoming.length === 0) {
    container.innerHTML = `<div style="grid-column: 1/-1; text-align: center; padding: 40px; color: var(--fg-dim); font-size: 0.88rem;"><i class="fas fa-check-double" style="display:block;font-size:1.5rem;margin-bottom:10px;color:var(--available);"></i>No more sessions scheduled for today</div>`;
    return;
  }

  upcoming.forEach(s => {
    const startMin = timeToMinutes(s.time);
    const diff = startMin - now;
    const hours = Math.floor(diff / 60);
    const mins = diff % 60;
    const timeUntil = hours > 0 ? `${hours}h ${mins}m` : `${mins}m`;

    const typeColor = getTypeColor(s.type);
    const typeIcon = getTypeIcon(s.type);

    const card = document.createElement('div');
    card.style.cssText = `background: var(--bg-card); border: 1px solid var(--border); border-radius: 12px; padding: 18px; border-left: 3px solid ${typeColor}; transition: border-color 0.2s, transform 0.2s; cursor: default;`;
    card.onmouseover = function() { this.style.transform = 'translateY(-2px)'; };
    card.onmouseout = function() { this.style.transform = 'translateY(0)'; };

    card.innerHTML = `
      <div style="display: flex; align-items: center; gap: 8px; margin-bottom: 10px;">
        <div style="width: 32px; height: 32px; background: ${typeColor}18; border-radius: 8px; display: flex; align-items: center; justify-content: center;">
          <i class="fas ${typeIcon}" style="color: ${typeColor}; font-size: 0.82rem;"></i>
        </div>
        <span style="font-size: 0.62rem; text-transform: uppercase; letter-spacing: 1px; color: ${typeColor}; font-weight: 600;">${s.type}</span>
        <span style="margin-left: auto;" class="mono" style="font-size: 0.75rem; color: var(--fg-muted);">${s.time} – ${s.end}</span>
      </div>
      <div style="font-size: 0.95rem; font-weight: 600; margin-bottom: 4px;">${s.title}</div>
      <div style="font-size: 0.75rem; color: var(--fg-muted); margin-bottom: 10px;">${s.section} — ${s.instructor}</div>
      <div style="display: flex; align-items: center; justify-content: space-between;">
        <span style="font-size: 0.7rem; color: var(--fg-dim);"><i class="fas fa-desktop" style="margin-right: 4px;"></i>${s.pcs.length > 0 ? s.pcs.length + ' PCs' : 'All PCs'}</span>
        <span style="font-size: 0.7rem; color: var(--accent); font-weight: 600;">in ${timeUntil}</span>
      </div>
    `;

    container.appendChild(card);
  });
}


// ==================== MODAL ====================

function openPCModal(pc) {
  const modal = document.getElementById('pcModal');
  const content = document.getElementById('pcModalContent');

  const statusColor = getStatusColor(pc.status);
  const statusBg = getStatusBg(pc.status);

  let actionHTML = '';
  if (pc.status === 'available') {
    actionHTML = `<button onclick="claimPC('${pc.id}')" style="width:100%;padding:12px;background:var(--available);color:#000;border:none;border-radius:10px;font-size:0.88rem;font-weight:600;cursor:pointer;font-family:inherit;transition:opacity 0.2s;" onmouseover="this.style.opacity='0.85'" onmouseout="this.style.opacity='1'">
      <i class="fas fa-sign-in-alt" style="margin-right:6px;"></i>Start Using This PC
    </button>`;
  } else if (pc.status === 'occupied') {
    actionHTML = `<button onclick="releasePC('${pc.id}')" style="width:100%;padding:12px;background:var(--occupied-dim);color:var(--occupied);border:1px solid rgba(239,68,68,0.3);border-radius:10px;font-size:0.88rem;font-weight:600;cursor:pointer;font-family:inherit;transition:all 0.2s;" onmouseover="this.style.background='var(--occupied)';this.style.color='#fff'" onmouseout="this.style.background='var(--occupied-dim)';this.style.color='var(--occupied)'">
      <i class="fas fa-sign-out-alt" style="margin-right:6px;"></i>Release This PC
    </button>`;
  } else if (pc.status === 'reserved') {
    actionHTML = `<div style="width:100%;padding:12px;background:var(--reserved-dim);color:var(--reserved);border:1px solid rgba(245,158,11,0.2);border-radius:10px;font-size:0.82rem;text-align:center;">
      <i class="fas fa-lock" style="margin-right:6px;"></i>Reserved — ${pc.reservedFor}
    </div>`;
  } else {
    actionHTML = `<div style="width:100%;padding:12px;background:var(--maintenance-dim);color:var(--maintenance);border:1px solid rgba(99,102,241,0.2);border-radius:10px;font-size:0.82rem;text-align:center;">
      <i class="fas fa-wrench" style="margin-right:6px;"></i>${pc.maintReason}
    </div>`;
  }

  // Check if this PC is in any scheduled session
  const pcSessions = schedule.filter(s => s.pcs.includes(pc.id));

  let sessionListHTML = '';
  if (pcSessions.length > 0) {
    sessionListHTML = `<div style="margin-top: 16px; padding-top: 14px; border-top: 1px solid var(--border);">
      <div style="font-size: 0.75rem; color: var(--fg-muted); margin-bottom: 8px; font-weight: 500;">Scheduled Sessions Today</div>
      ${pcSessions.map(s => `
        <div style="display:flex;align-items:center;gap:8px;padding:6px 0;font-size:0.78rem;">
          <span class="mono" style="font-size:0.7rem;color:var(--fg-dim);white-space:nowrap;">${s.time}–${s.end}</span>
          <span style="color:var(--fg);">${s.title}</span>
        </div>
      `).join('')}
    </div>`;
  }

  content.innerHTML = `
    <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 20px;">
      <div style="display: flex; align-items: center; gap: 12px;">
        <div style="width: 44px; height: 44px; background: ${statusBg}; border-radius: 12px; display: flex; align-items: center; justify-content: center;">
          <i class="fas fa-desktop" style="color: ${statusColor}; font-size: 1.1rem;"></i>
        </div>
        <div>
          <div style="font-size: 1.15rem; font-weight: 700;">${pc.name}</div>
          <div class="mono" style="font-size: 0.72rem; color: var(--fg-dim);">${pc.id}</div>
        </div>
      </div>
      <button onclick="closeModal()" style="background:none;border:none;color:var(--fg-muted);cursor:pointer;font-size:1.2rem;padding:4px 8px;transition:color 0.2s;" onmouseover="this.style.color='var(--fg)'" onmouseout="this.style.color='var(--fg-muted)'" aria-label="Close modal">
        <i class="fas fa-times"></i>
      </button>
    </div>

    <div style="display: flex; align-items: center; gap: 6px; margin-bottom: 18px; padding: 6px 12px; background: ${statusBg}; border-radius: 8px; width: fit-content;">
      <span style="width:8px;height:8px;border-radius:50%;background:${statusColor};" class="${getDotClass(pc.status)}"></span>
      <span style="font-size: 0.8rem; color: ${statusColor}; font-weight: 600;">${getStatusLabel(pc.status)}</span>
    </div>

    <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 18px;">
      <div style="background: var(--bg-elevated); border: 1px solid var(--border); border-radius: 10px; padding: 12px;">
        <div style="font-size: 0.65rem; color: var(--fg-dim); text-transform: uppercase; letter-spacing: 0.8px; margin-bottom: 4px;">Processor</div>
        <div style="font-size: 0.82rem; font-weight: 500;"><i class="fas fa-microchip" style="color:var(--accent);margin-right:4px;font-size:0.72rem;"></i>${pc.cpu}</div>
      </div>
      <div style="background: var(--bg-elevated); border: 1px solid var(--border); border-radius: 10px; padding: 12px;">
        <div style="font-size: 0.65rem; color: var(--fg-dim); text-transform: uppercase; letter-spacing: 0.8px; margin-bottom: 4px;">Memory</div>
        <div style="font-size: 0.82rem; font-weight: 500;"><i class="fas fa-memory" style="color:var(--accent);margin-right:4px;font-size:0.72rem;"></i>${pc.ram}</div>
      </div>
      <div style="background: var(--bg-elevated); border: 1px solid var(--border); border-radius: 10px; padding: 12px;">
        <div style="font-size: 0.65rem; color: var(--fg-dim); text-transform: uppercase; letter-spacing: 0.8px; margin-bottom: 4px;">Graphics</div>
        <div style="font-size: 0.82rem; font-weight: 500;"><i class="fas fa-tv" style="color:var(--accent);margin-right:4px;font-size:0.72rem;"></i>${pc.gpu}</div>
      </div>
      <div style="background: var(--bg-elevated); border: 1px solid var(--border); border-radius: 10px; padding: 12px;">
        <div style="font-size: 0.65rem; color: var(--fg-dim); text-transform: uppercase; letter-spacing: 0.8px; margin-bottom: 4px;">Storage</div>
        <div style="font-size: 0.82rem; font-weight: 500;"><i class="fas fa-hdd" style="color:var(--accent);margin-right:4px;font-size:0.72rem;"></i>${pc.storage}</div>
      </div>
    </div>

    <div style="background: var(--bg-elevated); border: 1px solid var(--border); border-radius: 10px; padding: 12px; margin-bottom: 18px;">
      <div style="font-size: 0.65rem; color: var(--fg-dim); text-transform: uppercase; letter-spacing: 0.8px; margin-bottom: 4px;">Operating System</div>
      <div style="font-size: 0.82rem; font-weight: 500;"><i class="fas fa-window-maximize" style="color:var(--accent);margin-right:4px;font-size:0.72rem;"></i>${pc.os}</div>
    </div>

    ${pc.status === 'occupied' ? `
    <div style="background: var(--occupied-dim); border: 1px solid rgba(239,68,68,0.15); border-radius: 10px; padding: 14px; margin-bottom: 18px;">
      <div style="font-size: 0.65rem; color: var(--occupied); text-transform: uppercase; letter-spacing: 0.8px; margin-bottom: 6px;">Current User</div>
      <div style="font-size: 0.92rem; font-weight: 600; color: var(--fg);">${pc.user}</div>
      <div style="font-size: 0.78rem; color: var(--fg-muted); margin-top: 2px;">${pc.session}</div>
    </div>` : ''}

    ${sessionListHTML}

    <div style="margin-top: 18px;">
      ${actionHTML}
    </div>
  `;

  modal.classList.add('show');
  document.body.style.overflow = 'hidden';
}

function closeModal() {
  document.getElementById('pcModal').classList.remove('show');
  document.body.style.overflow = '';
}

document.getElementById('pcModal').addEventListener('click', function(e) {
  if (e.target === this) closeModal();
});
document.addEventListener('keydown', function(e) {
  if (e.key === 'Escape') closeModal();
});


// ==================== ACTIONS ====================

function claimPC(id) {
  const pc = computers.find(c => c.id === id);
  if (!pc || pc.status !== 'available') return;
  pc.status = 'occupied';
  pc.user = 'You';
  pc.session = 'Personal Session';
  closeModal();
  renderAll();
  showToast('success', `${pc.name} is now yours! Session started.`);
}

function releasePC(id) {
  const pc = computers.find(c => c.id === id);
  if (!pc || pc.status !== 'occupied') return;
  pc.status = 'available';
  pc.user = null;
  pc.session = null;
  closeModal();
  renderAll();
  showToast('info', `${pc.name} has been released.`);
}

function setFilter(filter, btn) {
  currentFilter = filter;
  document.querySelectorAll('.filter-btn[data-filter]').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  renderComputers();
}

function setScheduleTab(tab) {
  currentScheduleTab = tab;
  document.getElementById('tabAll').classList.toggle('active', tab === 'all');
  document.getElementById('tabClass').classList.toggle('active', tab === 'class');
  document.getElementById('tabMeeting').classList.toggle('active', tab === 'meeting');
  document.getElementById('tabEvent').classList.toggle('active', tab === 'event');
  renderSchedule();
}

function filterComputers() {
  searchQuery = document.getElementById('searchInput').value.trim();
  renderComputers();
}

function refreshData() {
  const icon = document.getElementById('refreshIcon');
  icon.style.transition = 'transform 0.6s ease';
  icon.style.transform = 'rotate(360deg)';
  setTimeout(() => { icon.style.transition = 'none'; icon.style.transform = 'rotate(0)'; }, 650);

  // Simulate random status changes
  const availablePCs = computers.filter(c => c.status === 'available');
  const occupiedPCs = computers.filter(c => c.status === 'occupied');

  // Randomly toggle 1-2 PCs
  if (availablePCs.length > 5 && Math.random() > 0.4) {
    const randomPC = availablePCs[Math.floor(Math.random() * availablePCs.length)];
    randomPC.status = 'occupied';
    randomPC.user = 'Walk-in Student';
    randomPC.session = 'Personal Work';
  }
  if (occupiedPCs.length > 3 && Math.random() > 0.5) {
    const randomPC = occupiedPCs[Math.floor(Math.random() * occupiedPCs.length)];
    if (randomPC.user === 'Walk-in Student') {
      randomPC.status = 'available';
      randomPC.user = null;
      randomPC.session = null;
    }
  }

  renderAll();
  showToast('success', 'Dashboard refreshed with latest data.');
}


// ==================== TOAST ====================

function showToast(type, message) {
  const container = document.getElementById('toastContainer');
  const toast = document.createElement('div');
  toast.className = 'toast';

  const iconMap = { success: 'fa-check-circle', info: 'fa-info-circle', warning: 'fa-exclamation-triangle' };
  const colorMap = { success: 'var(--available)', info: 'var(--accent)', warning: 'var(--reserved)' };

  toast.innerHTML = `
    <i class="fas ${iconMap[type] || iconMap.info}" style="color: ${colorMap[type] || colorMap.info}; font-size: 1rem;"></i>
    <span>${message}</span>
  `;

  container.appendChild(toast);
  requestAnimationFrame(() => {
    requestAnimationFrame(() => toast.classList.add('show'));
  });

  setTimeout(() => {
    toast.classList.remove('show');
    setTimeout(() => toast.remove(), 400);
  }, 3500);
}


// ==================== CLOCK ====================

function updateClock() {
  const now = new Date();
  const h = String(now.getHours()).padStart(2, '0');
  const m = String(now.getMinutes()).padStart(2, '0');
  const s = String(now.getSeconds()).padStart(2, '0');
  document.getElementById('liveClock').textContent = `${h}:${m}:${s}`;

  const options = { weekday: 'long', month: 'short', day: 'numeric' };
  document.getElementById('liveDate').textContent = now.toLocaleDateString('en-US', options);
  document.getElementById('scheduleDate').textContent = now.toLocaleDateString('en-US', { month: 'short', day: 'numeric' });
  document.getElementById('lastSync').textContent = `${h}:${m}`;
}


// ==================== PARTICLES ====================

function createParticles() {
  const container = document.getElementById('particles');
  for (let i = 0; i < 15; i++) {
    const p = document.createElement('div');
    p.className = 'particle';
    p.style.left = Math.random() * 100 + 'vw';
    p.style.top = (80 + Math.random() * 20) + 'vh';
    p.style.width = (1 + Math.random() * 2) + 'px';
    p.style.height = p.style.width;
    p.style.animation = `float-up ${12 + Math.random() * 18}s linear ${Math.random() * 15}s infinite`;
    p.style.opacity = '0';
    container.appendChild(p);
  }
}


// ==================== SCROLL REVEAL ====================

function initReveal() {
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
      }
    });
  }, { threshold: 0.1 });

  document.querySelectorAll('.reveal-section').forEach(el => observer.observe(el));
}


// ==================== RENDER ALL ====================

function renderAll() {
  renderStats();
  renderComputers();
  renderSchedule();
  renderCurrentSession();
  renderUpcoming();
  updateClock();
}


// ==================== INIT ====================

document.addEventListener('DOMContentLoaded', () => {
  renderAll();
  createParticles();
  initReveal();

  // Update clock every second
  setInterval(updateClock, 1000);

  // Re-check session status every 30s
  setInterval(() => {
    renderCurrentSession();
    renderSchedule();
    renderUpcoming();
  }, 30000);
});
</script>
</body>
</html>
