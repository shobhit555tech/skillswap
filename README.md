<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SkillSwap — Peer Skill Exchange &amp; Time-Credit Platform (2601070109)</title>
  <style>
    :root {
      --bg: #f6f8fc;
      --surface: #ffffff;
      --surface-alt: #eef2ff;
      --text: #0f172a;
      --muted: #475569;
      --primary: #4338ca;
      --primary-hover: #3730a3;
      --accent: #0d9488;
      --danger: #dc2626;
      --warning: #d97706;
      --success: #15803d;
      --border: #e2e8f0;
      --radius: 12px;
      --shadow: 0 4px 16px rgba(15, 23, 42, 0.06);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
    }

    /* Top Bar & Roll Number Banner */
    header {
      background: var(--surface);
      border-bottom: 1px solid var(--border);
      position: sticky;
      top: 0;
      z-index: 20;
    }

    .topbar {
      max-width: 1160px;
      margin: 0 auto;
      padding: 14px 20px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 700;
      font-size: 1.2rem;
    }

    .roll-pill {
      background: var(--surface-alt);
      color: var(--primary);
      border: 1px solid #c7d2fe;
      padding: 5px 12px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 700;
      letter-spacing: 0.02em;
    }

    .wallet-chip {
      background: #ecfdf5;
      color: var(--success);
      border: 1px solid #a7f3d0;
      padding: 6px 14px;
      border-radius: 999px;
      font-weight: 700;
      font-size: 0.9rem;
    }

    /* Hero / Landing Section */
    .hero {
      max-width: 1160px;
      margin: 24px auto 0;
      padding: 28px;
      background: linear-gradient(135deg, #1e1b4b 0%, #312e81 55%, #0f766e 100%);
      color: #ffffff;
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 20px;
    }

    .hero h1 {
      font-size: 1.75rem;
      margin-bottom: 8px;
    }

    .hero p {
      color: #e0e7ff;
      max-width: 640px;
      font-size: 0.98rem;
    }

    .hero-roll-card {
      background: rgba(255, 255, 255, 0.14);
      border: 1px solid rgba(255, 255, 255, 0.28);
      backdrop-filter: blur(6px);
      padding: 16px 20px;
      border-radius: var(--radius);
      min-width: 220px;
    }

    .hero-roll-card span {
      display: block;
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: #c7d2fe;
    }

    .hero-roll-card strong {
      font-size: 1.4rem;
      font-weight: 800;
    }

    /* Navigation Tabs */
    nav {
      max-width: 1160px;
      margin: 20px auto 0;
      padding: 0 20px;
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .tab-btn {
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      padding: 10px 16px;
      border-radius: 10px;
      font-weight: 600;
      font-size: 0.9rem;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .tab-btn:hover {
      border-color: var(--primary);
    }

    .tab-btn.active {
      background: var(--primary);
      color: #ffffff;
      border-color: var(--primary);
    }

    /* Main Content Container */
    main {
      max-width: 1160px;
      margin: 18px auto 48px;
      padding: 0 20px;
    }

    .module-panel {
      display: none;
      animation: fadeIn 0.2s ease;
    }

    .module-panel.active {
      display: block;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .section-header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 16px;
    }

    .section-header h2 {
      font-size: 1.3rem;
    }

    .controls-row {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 18px;
    }

    input, select, textarea {
      font-family: inherit;
      font-size: 0.92rem;
      padding: 9px 12px;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: var(--surface);
      color: var(--text);
    }

    input:focus, select:focus, textarea:focus {
      outline: 2px solid #c7d2fe;
      border-color: var(--primary);
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(310px, 1fr));
      gap: 16px;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 18px;
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 12px;
    }

    .badge {
      display: inline-block;
      font-size: 0.75rem;
      font-weight: 700;
      padding: 3px 9px;
      border-radius: 999px;
      background: var(--surface-alt);
      color: var(--primary);
    }

    .badge.accent {
      background: #ccfbf1;
      color: #0f766e;
    }

    .meta {
      font-size: 0.85rem;
      color: var(--muted);
    }

    .price-tag {
      font-weight: 700;
      color: var(--text);
      font-size: 0.95rem;
    }

    .btn {
      border: none;
      border-radius: 8px;
      padding: 9px 14px;
      font-weight: 600;
      font-size: 0.88rem;
      cursor: pointer;
      transition: background 0.15s ease;
    }

    .btn-primary {
      background: var(--primary);
      color: #ffffff;
    }

    .btn-primary:hover {
      background: var(--primary-hover);
    }

    .btn-secondary {
      background: #f1f5f9;
      color: var(--text);
      border: 1px solid var(--border);
    }

    .btn-secondary:hover {
      background: #e2e8f0;
    }

    .btn-danger {
      background: #fee2e2;
      color: var(--danger);
      border: 1px solid #fecaca;
    }

    .btn-danger:hover {
      background: #fecaca;
    }

    /* Wallet Summary & Ledger */
    .stats-row {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 14px;
      margin-bottom: 20px;
    }

    .stat-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 16px;
      box-shadow: var(--shadow);
    }

    .stat-box .label {
      font-size: 0.8rem;
      color: var(--muted);
      text-transform: uppercase;
      letter-spacing: 0.04em;
    }

    .stat-box .value {
      font-size: 1.5rem;
      font-weight: 800;
      margin-top: 4px;
    }

    .ledger-list {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      overflow: hidden;
      box-shadow: var(--shadow);
    }

    .ledger-item {
      padding: 12px 16px;
      border-bottom: 1px solid var(--border);
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      font-size: 0.9rem;
    }

    .ledger-item:last-child {
      border-bottom: none;
    }

    .amt-pos { color: var(--success); font-weight: 700; }
    .amt-neg { color: var(--danger); font-weight: 700; }

    /* Feedback Banner */
    #toast-banner {
      position: fixed;
      bottom: 20px;
      right: 20px;
      max-width: 380px;
      padding: 12px 16px;
      border-radius: 10px;
      color: #ffffff;
      font-weight: 600;
      font-size: 0.88rem;
      box-shadow: 0 10px 25px rgba(15, 23, 42, 0.22);
      display: none;
      z-index: 50;
    }

    #toast-banner.info { background: #1e293b; display: block; }
    #toast-banner.success { background: var(--success); display: block; }
    #toast-banner.error { background: var(--danger); display: block; }
    #toast-banner.warn { background: var(--warning); display: block; }

    .form-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 20px;
      box-shadow: var(--shadow);
      max-width: 620px;
    }

    .form-group {
      margin-bottom: 14px;
    }

    .form-group label {
      display: block;
      font-weight: 600;
      font-size: 0.88rem;
      margin-bottom: 6px;
    }

    .form-group input,
    .form-group select,
    .form-group textarea {
      width: 100%;
    }
  </style>
</head>
<body>
  <header>
    <div class="topbar">
      <div class="brand">
        <span>SkillSwap</span>
        <span class="roll-pill">Roll No: 2601070109</span>
      </div>
      <div style="display: flex; align-items: center; gap: 10px; flex-wrap: wrap;">
        <span id="header-wallet" class="wallet-chip">Balance: 10 Credits</span>
        <button class="btn btn-secondary" id="reset-demo-btn" title="Reset sample state">Reset Data</button>
      </div>
    </div>
  </header>

  <section class="hero" aria-label="Landing Banner">
    <div>
      <h1>Peer Skill Exchange &amp; Time-Credit Platform</h1>
      <p>
        Teach what you know, learn what you need, and trade time credits instead of cash.
        Every new member starts with <strong>10 credits</strong>, up to <strong>3 active bookings</strong>,
        and a <strong>2-hour cancellation rule</strong> (100% refund before 2h, 50% refund within 2h).
      </p>
    </div>
    <div class="hero-roll-card">
      <span>Student Roll Number</span>
      <strong>2601070109</strong>
      <div style="font-size: 0.8rem; color: #cbd5e1; margin-top: 4px;">Landing Page Verified</div>
    </div>
  </section>

  <nav role="tablist" aria-label="SkillSwap Modules">
    <button class="tab-btn active" data-tab="marketplace">1. Skill Marketplace</button>
    <button class="tab-btn" data-tab="wallet">2. Credit Wallet</button>
    <button class="tab-btn" data-tab="booking">3. Session Booking</button>
    <button class="tab-btn" data-tab="sessions">4. My Sessions</button>
    <button class="tab-btn" data-tab="mentor">5. Mentor Desk</button>
  </nav>

  <main>
    <!-- MODULE 1: SKILL MARKETPLACE -->
    <section id="marketplace" class="module-panel active">
      <div class="section-header">
        <h2>Skill Marketplace</h2>
        <span class="meta" id="marketplace-count"></span>
      </div>
      <div class="controls-row">
        <input type="text" id="skill-search" placeholder="Search skill, topic, or peer..." style="min-width: 230px;" />
        <select id="category-filter">
          <option value="ALL">All Categories</option>
          <option value="Programming">Programming</option>
          <option value="Language">Language</option>
          <option value="Music">Music</option>
          <option value="Design &amp; Tools">Design &amp; Tools</option>
        </select>
        <button class="btn btn-secondary" id="clear-filters-btn">Clear Filters</button>
      </div>
      <div class="grid" id="marketplace-grid"></div>
    </section>

    <!-- MODULE 2: CREDIT WALLET -->
    <section id="wallet" class="module-panel">
      <div class="section-header">
        <h2>Credit Wallet</h2>
        <button class="btn btn-primary" id="claim-bonus-btn">+ Earn 2 Credits (Teach/Peer Bonus)</button>
      </div>
      <div class="stats-row">
        <div class="stat-box">
          <div class="label">Current Balance</div>
          <div class="value" id="wallet-balance">10</div>
        </div>
        <div class="stat-box">
          <div class="label">Active Bookings</div>
          <div class="value" id="wallet-active-count">0 / 3</div>
        </div>
        <div class="stat-box">
          <div class="label">Total Earned</div>
          <div class="value" id="wallet-earned">10</div>
        </div>
        <div class="stat-box">
          <div class="label">Total Spent</div>
          <div class="value" id="wallet-spent">0</div>
        </div>
      </div>
      <h3 style="margin-bottom: 10px;">Credit Ledger</h3>
      <div class="ledger-list" id="ledger-container"></div>
    </section>

    <!-- MODULE 3: SESSION BOOKING -->
    <section id="booking" class="module-panel">
      <div class="section-header">
        <h2>Session Booking</h2>
        <span class="meta">Limit: Max 3 active bookings at once</span>
      </div>
      <div class="form-box">
        <div class="form-group">
          <label for="booking-skill-select">Select Skill Listing</label>
          <select id="booking-skill-select"></select>
        </div>
        <div class="form-group">
          <label for="booking-slot-select">Select Time Slot (Relative to Current Time)</label>
          <select id="booking-slot-select">
            <option value="1">In 1 hour (Within 2-hour rule: 50% refund if cancelled)</option>
            <option value="4">In 4 hours (Outside 2-hour rule: 100% refund if cancelled)</option>
            <option value="24">Tomorrow (+24 hours: 100% refund if cancelled)</option>
            <option value="72">In 3 days (+72 hours: 100% refund if cancelled)</option>
          </select>
        </div>
        <div class="form-group">
          <label for="booking-note">Learning Goal / Note (Optional)</label>
          <input type="text" id="booking-note" placeholder="e.g., Practice regex groups and string methods" />
        </div>
        <div id="booking-preview" class="meta" style="margin-bottom: 14px;"></div>
        <button class="btn btn-primary" id="confirm-booking-btn">Confirm Session Booking</button>
      </div>
    </section>

    <!-- MODULE 4: MY SESSIONS -->
    <section id="sessions" class="module-panel">
      <div class="section-header">
        <h2>My Sessions</h2>
        <span class="meta">Cancel &gt;2h before start = 100% refund | Cancel &le;2h before start = 50% refund</span>
      </div>
      <div class="grid" id="sessions-grid"></div>
    </section>

    <!-- MODULE 5: MENTOR DESK -->
    <section id="mentor" class="module-panel">
      <div class="section-header">
        <h2>Mentor Desk — Publish a Skill Offering</h2>
        <span class="meta">Roll No: 2601070109</span>
      </div>
      <div class="form-box">
        <div class="form-group">
          <label for="mentor-title">Skill Title</label>
          <input type="text" id="mentor-title" placeholder="e.g., Java Strings &amp; Regex Crash Course" />
        </div>
        <div class="form-group">
          <label for="mentor-category">Category</label>
          <select id="mentor-category">
            <option value="Programming">Programming</option>
            <option value="Language">Language</option>
            <option value="Music">Music</option>
            <option value="Design &amp; Tools">Design &amp; Tools</option>
          </select>
        </div>
        <div class="form-group">
          <label for="mentor-cost">Credit Cost per Session (1 to 10)</label>
          <input type="number" id="mentor-cost" min="1" max="10" value="2" />
        </div>
        <div class="form-group">
          <label for="mentor-desc">Session Summary</label>
          <textarea id="mentor-desc" rows="3" placeholder="What will your peer learn in this session?"></textarea>
        </div>
        <button class="btn btn-primary" id="publish-skill-btn">Publish to Marketplace</button>
      </div>
    </section>
  </main>

  <div id="toast-banner" role="status" aria-live="polite"></div>

  <script>
    const STORAGE_KEY = "skillswap_state_2601070109_v1";
    const MAX_ACTIVE_BOOKINGS = 3;
    const INITIAL_CREDITS = 10;

    const DEFAULT_SKILLS = [
      {
        id: "sk-1",
        title: "Java Methods, Strings & Regex",
        category: "Programming",
        mentor: "Rohan Verma",
        credits: 2,
        description: "Hands-on practice with String methods, StringBuilder, and pattern matching."
      },
      {
        id: "sk-2",
        title: "Spoken Spanish Conversation",
        category: "Language",
        mentor: "Sofia Alvarez",
        credits: 2,
        description: "Everyday greetings, ordering food, and confidence building for beginners."
      },
      {
        id: "sk-3",
        title: "Acoustic Guitar Chords & Rhythm",
        category: "Music",
        mentor: "Kabir Sen",
        credits: 3,
        description: "Open chords, strumming patterns, and smooth chord transitions."
      },
      {
        id: "sk-4",
        title: "Figma Auto-Layout & Components",
        category: "Design & Tools",
        mentor: "Ananya Rao",
        credits: 2,
        description: "Build responsive UI cards, variants, and clean design handoffs."
      }
    ];

    function getDefaultState() {
      return {
        rollNumber: "2601070109",
        balance: INITIAL_CREDITS,
        earned: INITIAL_CREDITS,
        spent: 0,
        skills: DEFAULT_SKILLS.slice(),
        bookings: [],
        ledger: [
          {
            id: "tx-init",
            label: "Welcome bonus (New Member Roll 2601070109)",
            delta: INITIAL_CREDITS,
            timestamp: new Date().toISOString()
          }
        ]
      };
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return getDefaultState();
        const parsed = JSON.parse(raw);
        if (typeof parsed.balance !== "number" || !Array.isArray(parsed.skills)) {
          return getDefaultState();
        }
        return parsed;
      } catch (err) {
        return getDefaultState();
      }
    }

    let state = loadState();

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }

    function showToast(message, type = "info") {
      const el = document.getElementById("toast-banner");
      el.textContent = message;
      el.className = type;
      clearTimeout(window.__toastTimer);
      window.__toastTimer = setTimeout(() => {
        el.className = "";
        el.textContent = "";
      }, 3600);
    }

    function addLedgerEntry(label, delta) {
      const numericDelta = Number(delta.toFixed(2));
      state.ledger.unshift({
        id: "tx-" + Date.now() + "-" + Math.random().toString(36).slice(2, 6),
        label,
        delta: numericDelta,
        timestamp: new Date().toLocaleString()
      });
      if (numericDelta > 0) {
        state.earned = Number((state.earned + numericDelta).toFixed(2));
      } else if (numericDelta < 0) {
        state.spent = Number((state.spent + Math.abs(numericDelta)).toFixed(2));
      }
    }

    function getActiveBookings() {
      return state.bookings.filter((b) => b.status === "ACTIVE");
    }

    /* Navigation */
    document.querySelectorAll(".tab-btn").forEach((btn) => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".tab-btn").forEach((b) => b.classList.remove("active"));
        document.querySelectorAll(".module-panel").forEach((p) => p.classList.remove("active"));
        btn.classList.add("active");
        document.getElementById(btn.dataset.tab).classList.add("active");
        renderAll();
      });
    });

    /* Module 1: Marketplace */
    function renderMarketplace() {
      const query = document.getElementById("skill-search").value.trim().toLowerCase();
      const cat = document.getElementById("category-filter").value;
      const filtered = state.skills.filter((s) => {
        const matchesCat = cat === "ALL" || s.category === cat;
        const matchesText =
          !query ||
          s.title.toLowerCase().includes(query) ||
          s.mentor.toLowerCase().includes(query) ||
          s.description.toLowerCase().includes(query);
        return matchesCat && matchesText;
      });

      document.getElementById("marketplace-count").textContent =
        `${filtered.length} skill(s) available`;

      const grid = document.getElementById("marketplace-grid");
      if (!filtered.length) {
        grid.innerHTML = `<div class="card"><p class="meta">No skills match your current filter.</p></div>`;
        return;
      }

      grid.innerHTML = filtered
        .map(
          (skill) => `
          <article class="card">
            <div>
              <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:8px;">
                <span class="badge">${escapeHtml(skill.category)}</span>
                <span class="price-tag">${skill.credits} Credits</span>
              </div>
              <h3 style="font-size:1.05rem; margin-bottom:6px;">${escapeHtml(skill.title)}</h3>
              <p class="meta" style="margin-bottom:8px;">Mentor: ${escapeHtml(skill.mentor)}</p>
              <p style="font-size:0.9rem; color:#334155;">${escapeHtml(skill.description)}</p>
            </div>
            <button class="btn btn-primary" onclick="jumpToBooking('${skill.id}')">Book Session</button>
          </article>
        `
        )
        .join("");
    }

    window.jumpToBooking = function (skillId) {
      document.querySelectorAll(".tab-btn").forEach((b) => {
        b.classList.toggle("active", b.dataset.tab === "booking");
      });
      document.querySelectorAll(".module-panel").forEach((p) => {
        p.classList.toggle("active", p.id === "booking");
      });
      renderBookingForm(skillId);
      updateBookingPreview();
    };

    /* Module 2: Credit Wallet */
    function renderWallet() {
      const activeCount = getActiveBookings().length;
      document.getElementById("header-wallet").textContent = `Balance: ${state.balance} Credits`;
      document.getElementById("wallet-balance").textContent = `${state.balance}`;
      document.getElementById("wallet-active-count").textContent = `${activeCount} / ${MAX_ACTIVE_BOOKINGS}`;
      document.getElementById("wallet-earned").textContent = `${state.earned}`;
      document.getElementById("wallet-spent").textContent = `${state.spent}`;

      const ledgerEl = document.getElementById("ledger-container");
      ledgerEl.innerHTML = state.ledger
        .map((item) => {
          const sign = item.delta >= 0 ? "+" : "";
          const cls = item.delta >= 0 ? "amt-pos" : "amt-neg";
          return `
            <div class="ledger-item">
              <div>
                <div>${escapeHtml(item.label)}</div>
                <div class="meta">${escapeHtml(item.timestamp || "")}</div>
              </div>
              <div class="${cls}">${sign}${item.delta} cr</div>
            </div>
          `;
        })
        .join("");
    }

    document.getElementById("claim-bonus-btn").addEventListener("click", () => {
      state.balance = Number((state.balance + 2).toFixed(2));
      addLedgerEntry("Peer teaching / community contribution bonus", 2);
      saveState();
      renderAll();
      showToast("Earned +2 credits!", "success");
    });

    /* Module 3: Session Booking */
    function renderBookingForm(preselectId = null) {
      const sel = document.getElementById("booking-skill-select");
      const currentVal = preselectId || sel.value;
      sel.innerHTML = state.skills
        .map(
          (s) =>
            `<option value="${s.id}">${escapeHtml(s.title)} (${s.credits} cr — ${escapeHtml(s.mentor)})</option>`
        )
        .join("");
      if (currentVal && state.skills.some((s) => s.id === currentVal)) {
        sel.value = currentVal;
      }
      updateBookingPreview();
    }

    function updateBookingPreview() {
      const skillId = document.getElementById("booking-skill-select").value;
      const hoursFromNow = Number(document.getElementById("booking-slot-select").value);
      const skill = state.skills.find((s) => s.id === skillId);
      const activeCount = getActiveBookings().length;
      const preview = document.getElementById("booking-preview");

      if (!skill) return;
      const ruleText =
        hoursFromNow > 2
          ? "100% credit refund if cancelled (>2 hours ahead)"
          : "50% credit refund if cancelled (≤2 hours ahead)";

      preview.innerHTML = `
        Cost: <strong>${skill.credits} credits</strong> | Your Balance: <strong>${state.balance} credits</strong> |
        Active Slots Used: <strong>${activeCount}/${MAX_ACTIVE_BOOKINGS}</strong><br/>
        Cancellation Policy for this slot: <strong>${ruleText}</strong>
      `;
    }

    document.getElementById("booking-skill-select").addEventListener("change", updateBookingPreview);
    document.getElementById("booking-slot-select").addEventListener("change", updateBookingPreview);

    document.getElementById("confirm-booking-btn").addEventListener("click", () => {
      const skillId = document.getElementById("booking-skill-select").value;
      const hoursFromNow = Number(document.getElementById("booking-slot-select").value);
      const note = document.getElementById("booking-note").value.trim();
      const skill = state.skills.find((s) => s.id === skillId);

      if (!skill) {
        showToast("Invalid skill selection.", "error");
        return;
      }

      const activeBookings = getActiveBookings();
      if (activeBookings.length >= MAX_ACTIVE_BOOKINGS) {
        showToast("Booking blocked: maximum 3 active bookings allowed at a time.", "error");
        return;
      }

      const duplicateActive = activeBookings.some((b) => b.skillId === skill.id);
      if (duplicateActive) {
        showToast("You already have an active booking for this skill.", "warn");
        return;
      }

      if (state.balance < skill.credits) {
        showToast(`Insufficient credits: need ${skill.credits}, have ${state.balance}.`, "error");
        return;
      }

      const startTimeMs = Date.now() + hoursFromNow * 60 * 60 * 1000;
      state.balance = Number((state.balance - skill.credits).toFixed(2));
      addLedgerEntry(`Booked "${skill.title}"`, -skill.credits);

      state.bookings.unshift({
        id: "bk-" + Date.now(),
        skillId: skill.id,
        title: skill.title,
        mentor: skill.mentor,
        cost: skill.credits,
        note,
        startTimeMs,
        status: "ACTIVE",
        refundAmount: 0
      });

      document.getElementById("booking-note").value = "";
      saveState();
      renderAll();
      showToast(`Booked "${skill.title}" for ${skill.credits} credits.`, "success");
    });

    /* Module 4: My Sessions & 2-Hour Cancellation Rule */
    function renderSessions() {
      const grid = document.getElementById("sessions-grid");
      if (!state.bookings.length) {
        grid.innerHTML = `<div class="card"><p class="meta">No sessions booked yet. Use Skill Marketplace or Session Booking to get started.</p></div>`;
        return;
      }

      grid.innerHTML = state.bookings
        .map((b) => {
          const hoursRemaining = (b.startTimeMs - Date.now()) / (1000 * 60 * 60);
          const isMoreThanTwoHours = hoursRemaining > 2;
          const estimatedRefund = isMoreThanTwoHours
            ? b.cost
            : Number((b.cost * 0.5).toFixed(2));

          const startLabel = new Date(b.startTimeMs).toLocaleString();
          const statusBadge =
            b.status === "ACTIVE"
              ? `<span class="badge accent">ACTIVE</span>`
              : `<span class="badge" style="background:#fee2e2; color:#b91c1c;">CANCELLED</span>`;

          return `
            <article class="card">
              <div>
                <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:8px;">
                  ${statusBadge}
                  <span class="price-tag">${b.cost} Credits Paid</span>
                </div>
                <h3 style="font-size:1.05rem; margin-bottom:4px;">${escapeHtml(b.title)}</h3>
                <p class="meta">Mentor: ${escapeHtml(b.mentor)}</p>
                <p class="meta">Starts: ${escapeHtml(startLabel)}</p>
                ${b.note ? `<p style="font-size:0.86rem; margin-top:6px;">Note: ${escapeHtml(b.note)}</p>` : ""}
                ${
                  b.status === "ACTIVE"
                    ? `<p class="meta" style="margin-top:8px; color:#0f766e;">
                        Cancel now &rarr; <strong>${estimatedRefund} credits</strong> refund (${isMoreThanTwoHours ? "100% (&gt;2h)" : "50% (&le;2h)"})
                      </p>`
                    : `<p class="meta" style="margin-top:8px;">Refunded: <strong>${b.refundAmount} credits</strong></p>`
                }
              </div>
              ${
                b.status === "ACTIVE"
                  ? `<button class="btn btn-danger" onclick="cancelSession('${b.id}')">Cancel Session</button>`
                  : ""
              }
            </article>
          `;
        })
        .join("");
    }

    window.cancelSession = function (bookingId) {
      const booking = state.bookings.find((b) => b.id === bookingId);
      if (!booking || booking.status !== "ACTIVE") {
        showToast("Session cannot be cancelled.", "error");
        return;
      }

      const hoursUntilStart = (booking.startTimeMs - Date.now()) / (1000 * 60 * 60);
      const fullRefund = hoursUntilStart > 2;
      const refund = fullRefund
        ? booking.cost
        : Number((booking.cost * 0.5).toFixed(2));

      booking.status = "CANCELLED";
      booking.refundAmount = refund;
      state.balance = Number((state.balance + refund).toFixed(2));

      addLedgerEntry(
        `Cancellation refund (${fullRefund ? "100% >2h" : "50% ≤2h"}) for "${booking.title}"`,
        refund
      );

      saveState();
      renderAll();
      showToast(
        `Cancelled "${booking.title}". Refunded ${refund} credit(s) (${fullRefund ? "100%" : "50%"}).`,
        "info"
      );
    };

    /* Module 5: Mentor Desk */
    document.getElementById("publish-skill-btn").addEventListener("click", () => {
      const title = document.getElementById("mentor-title").value.trim();
      const category = document.getElementById("mentor-category").value;
      const cost = Number(document.getElementById("mentor-cost").value);
      const description = document.getElementById("mentor-desc").value.trim();

      if (!title || !description) {
        showToast("Please enter both a skill title and a session summary.", "error");
        return;
      }
      if (!Number.isFinite(cost) || cost < 1 || cost > 10) {
        showToast("Credit cost must be between 1 and 10.", "error");
        return;
      }

      state.skills.unshift({
        id: "sk-" + Date.now(),
        title,
        category,
        mentor: `Peer (Roll ${state.rollNumber})`,
        credits: Math.round(cost),
        description
      });

      document.getElementById("mentor-title").value = "";
      document.getElementById("mentor-desc").value = "";
      saveState();
      renderAll();
      showToast(`Published "${title}" to Skill Marketplace.`, "success");
    });

    /* Filters & Reset */
    document.getElementById("skill-search").addEventListener("input", renderMarketplace);
    document.getElementById("category-filter").addEventListener("change", renderMarketplace);
    document.getElementById("clear-filters-btn").addEventListener("click", () => {
      document.getElementById("skill-search").value = "";
      document.getElementById("category-filter").value = "ALL";
      renderMarketplace();
    });

    document.getElementById("reset-demo-btn").addEventListener("click", () => {
      state = getDefaultState();
      saveState();
      renderAll();
      showToast("Reset to fresh 10-credit state for Roll 2601070109.", "info");
    });

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    function renderAll() {
      renderMarketplace();
      renderWallet();
      renderBookingForm();
      renderSessions();
    }

    renderAll();
  </script>
</body>
</html>
