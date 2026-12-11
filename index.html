--__--!DOCTYPE html
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>MC CHAT • Class Portal</title>

<meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate" />
<meta http-equiv="Pragma" content="no-cache" />
<meta http-equiv="Expires" content="0" />

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  a[href*="netlify.com"] { display: none !important; }
  :root {
    --bg-main: #0f1117;
    --bg-card: #181b24;
    --bg-elevated: #222634;
    --accent: #6366f1;
    --accent-hover: #4f46e5;
    --imp-bg: rgba(245, 158, 11, 0.16);
    --imp-border: #f59e0b;
    --text-main: #f3f4f6;
    --text-muted: #9ca3af;
    --danger: #ef4444;
    --success: #10b981;
    --border: rgba(255,255,255,0.08);
  }
  * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Inter', sans-serif; -webkit-user-select: none; user-select: none; }
  input, textarea, select, .msg-body { -webkit-user-select: text; user-select: text; }
  body { background: var(--bg-main); color: var(--text-main); height: 100dvh; display: flex; flex-direction: column; overflow: hidden; }

  /* DUAL-GATE LOGIN SCREEN */
  #auth-screen { position: fixed; inset: 0; background: radial-gradient(circle at top, #1e1b4b, #0f1117 70%); display: flex; align-items: center; justify-content: center; padding: 20px; z-index: 1000; }
  .auth-box { background: var(--bg-card); border: 1px solid var(--border); border-radius: 20px; padding: 28px; width: 100%; max-width: 400px; box-shadow: 0 20px 50px rgba(0,0,0,0.6); }
  .auth-box h1 { font-size: 24px; font-weight: 700; text-align: center; margin-bottom: 4px; background: linear-gradient(90deg, #818cf8, #c084fc); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
  .auth-box p { text-align: center; color: var(--text-muted); font-size: 13px; margin-bottom: 20px; }
  .field { margin-bottom: 14px; }
  .field label { display: block; font-size: 12px; color: var(--text-muted); margin-bottom: 6px; font-weight: 500; }
  .field input { width: 100%; padding: 12px 14px; border-radius: 12px; border: 1px solid var(--border); background: var(--bg-elevated); color: #fff; font-size: 14px; outline: none; }
  .field input:focus { border-color: var(--accent); }
  .btn { width: 100%; padding: 13px; border: none; border-radius: 12px; background: var(--accent); color: #fff; font-weight: 600; font-size: 14px; cursor: pointer; transition: 0.2s; }
  .btn:hover { background: var(--accent-hover); }
  .btn-sm { padding: 7px 12px; font-size: 12px; border-radius: 8px; width: auto; }
  .btn-danger { background: var(--danger); }

  /* MAIN LAYOUT */
  #app { display: none; flex-direction: column; height: 100dvh; }
  header { background: var(--bg-card); border-bottom: 1px solid var(--border); padding: 10px 14px; display: flex; align-items: center; justify-content: space-between; }
  .brand { display: flex; align-items: center; gap: 10px; }
  .brand-badge { background: var(--accent); font-weight: 700; padding: 6px 10px; border-radius: 10px; font-size: 13px; }
  .online-pill { font-size: 11px; background: rgba(16,185,129,0.15); color: var(--success); padding: 4px 9px; border-radius: 99px; font-weight: 600; }

  /* TOP NAVIGATION TABS */
  .nav-tabs { display: flex; background: var(--bg-card); border-bottom: 1px solid var(--border); overflow-x: auto; scrollbar-width: none; }
  .nav-tabs::-webkit-scrollbar { display: none; }
  .tab { flex: 1; min-width: 78px; text-align: center; padding: 11px 6px; font-size: 12px; font-weight: 600; color: var(--text-muted); cursor: pointer; border-bottom: 2px solid transparent; white-space: nowrap; }
  .tab.active { color: #fff; border-bottom-color: var(--accent); background: rgba(99,102,241,0.08); }

  /* PANELS */
  .panel { display: none; flex: 1; flex-direction: column; overflow: hidden; }
  .panel.active { display: flex; }

  /* CHAT FEED */
  .messages { flex: 1; overflow-y: auto; padding: 14px; display: flex; flex-direction: column; gap: 10px; }
  .sys-msg { align-self: center; font-size: 11px; color: var(--text-muted); background: var(--bg-elevated); padding: 4px 12px; border-radius: 99px; }
  .msg { max-width: 82%; background: var(--bg-card); border: 1px solid var(--border); padding: 10px 13px; border-radius: 16px; position: relative; }
  .msg.me { align-self: flex-end; background: #1e2235; border-color: rgba(99,102,241,0.35); }
  .msg.imp { background: var(--imp-bg); border: 1.5px solid var(--imp-border); }
  .msg-header { display: flex; align-items: center; gap: 7px; margin-bottom: 4px; }
  .avatar { width: 24px; height: 24px; border-radius: 50%; object-fit: cover; background: var(--accent); display: flex; align-items: center; justify-content: center; font-size: 11px; font-weight: 700; overflow: hidden; }
  .sender { font-size: 12px; font-weight: 600; color: #a5b4fc; }
  .admin-tag { background: #ef4444; color: #fff; font-size: 9px; padding: 2px 5px; border-radius: 4px; font-weight: 700; }
  .reply-preview { background: rgba(0,0,0,0.3); border-left: 3px solid var(--accent); padding: 4px 8px; border-radius: 6px; font-size: 11px; color: var(--text-muted); margin-bottom: 6px; }
  .msg-body { font-size: 14px; line-height: 1.45; word-break: break-word; }
  .msg-footer { display: flex; justify-content: space-between; align-items: center; gap: 10px; margin-top: 5px; font-size: 10px; color: var(--text-muted); }
  .msg-actions span { cursor: pointer; margin-left: 7px; opacity: 0.75; }
  .msg-actions span:hover { opacity: 1; color: #fff; }

  /* NO-DOWNLOAD PROTECTED MEDIA */
  .protected-media { position: relative; margin-top: 6px; border-radius: 10px; overflow: hidden; }
  .protected-media img { width: 100%; max-height: 240px; object-fit: cover; display: block; pointer-events: none; }
  .protected-media video { width: 100%; max-height: 240px; display: block; }
  .media-shield { position: absolute; inset: 0; z-index: 5; }
  .file-card { display: flex; align-items: center; justify-content: space-between; background: var(--bg-elevated); padding: 9px 12px; border-radius: 10px; margin-top: 6px; gap: 10px; font-size: 12px; }

  /* COMPOSER */
  .reply-bar { display: none; background: var(--bg-elevated); padding: 7px 14px; font-size: 12px; justify-content: space-between; align-items: center; border-top: 1px solid var(--border); }
  .composer { background: var(--bg-card); border-top: 1px solid var(--border); padding: 10px; display: flex; align-items: center; gap: 8px; }
  .composer input[type="text"] { flex: 1; background: var(--bg-elevated); border: 1px solid var(--border); color: #fff; padding: 11px 14px; border-radius: 99px; font-size: 14px; outline: none; }
  .icon-btn { background: var(--bg-elevated); border: 1px solid var(--border); color: #fff; width: 38px; height: 38px; border-radius: 50%; display: flex; align-items: center; justify-content: center; cursor: pointer; font-size: 16px; flex-shrink: 0; }
  .icon-btn.recording { background: var(--danger); animation: pulse 1s infinite; }
  @keyframes pulse { 50% { opacity: 0.5; } }

  /* GRIDS & LISTS */
  .scroll-area { flex: 1; overflow-y: auto; padding: 16px; }
  .memories-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; }
  .mem-item { aspect-ratio: 1; border-radius: 10px; overflow: hidden; background: var(--bg-elevated); position: relative; }
  .mem-item img, .mem-item video { width: 100%; height: 100%; object-fit: cover; pointer-events: none; }
  .card { background: var(--bg-card); border: 1px solid var(--border); border-radius: 16px; padding: 16px; margin-bottom: 14px; }
  .member-row { display: flex; align-items: center; justify-content: space-between; padding: 10px 0; border-bottom: 1px solid var(--border); }
  .dot { width: 9px; height: 9px; border-radius: 50%; display: inline-block; margin-right: 6px; }
  .dot.on { background: var(--success); }
  .dot.off { background: #6b7280; }
  .voice-room { text-align: center; padding: 30px 16px; }
</style>
</head>
<body oncontextmenu="return false;">

<!-- DM NOTIFICATION TOAST BANNER -->
<div id="dm-toast" style="display:none; position:fixed; top:14px; left:50%; transform:translateX(-50%); width:90%; max-width:400px; background:#1e293b; color:#fff; border-left:4px solid #22c55e; padding:12px 16px; border-radius:10px; box-shadow:0 8px 20px rgba(0,0,0,0.4); z-index:99999; font-family:sans-serif;">
    <div style="font-size:12px; color:#22c55e; font-weight:bold;">New Direct Message</div>
    <div id="dm-toast-text" style="font-size:14px; margin-top:4px; white-space:nowrap; overflow:hidden; text-overflow:ellipsis;"></div>
</div>

<!-- 1. DUAL-GATE LOGIN SCREEN -->
<div id="auth-screen">
  <div class="auth-box">
    <h1>MC CHAT</h1>
    <p>Private Class Portal • 91 Students</p>
    <div class="field">
      <label>1. Class Special Gate Password</label>
      <input type="password" id="gate-pass-input" placeholder="Enter shared class gate password">
    </div>
    <div class="field">
      <label>2. Student Username (ID)</label>
      <input type="text" id="login-user" placeholder="e.g., aryan01 or admin">
    </div>
    <div class="field">
      <label>3. Personal Password</label>
      <input type="password" id="login-pass" placeholder="Enter your personal password">
    </div>
    <button class="btn" onclick="attemptLogin()">Enter Class Chat</button>
    <p id="auth-err" style="color:#ef4444; margin-top:10px; margin-bottom:0;"></p>
  </div>
</div>

<!-- 2. MAIN APPLICATION -->
<div id="app">
  <header>
    <div class="brand">
      <span class="brand-badge">MC CHAT</span>
      <span id="header-user" style="font-size:13px; font-weight:600;"></span>
    </div>
    <div style="display:flex; align-items:center; gap:8px;">
      <span class="online-pill" id="online-counter">0/0 Online</span>
      <button class="btn btn-sm btn-danger" onclick="logoutUser('logged out')">Logout</button>
    </div>
  </header>

  <!-- TOP NAVIGATION TABS -->
  <div class="nav-tabs">
    <div class="tab active" onclick="switchTab('chat', this)">💬 Chat</div>
    <div class="tab" onclick="switchTab('announce', this)">📢 Notice</div>
    <div class="tab" onclick="switchTab('memories', this)">🖼️ Memories</div>
    <div class="tab" id="dm-tab-btn" onclick="switchTab('dms', this)">✉️ DMs</div>
    <div class="tab" onclick="switchTab('voice', this)">🎙️ Voice</div>
    <div class="tab" onclick="joinVideoVC()">📹 Videocall</div>
    <div class="tab" onclick="switchTab('members', this)">👥 List</div>
    <div class="tab" onclick="switchTab('profile', this)">⚙️ Profile</div>
  </div>

  <!-- GENERAL CHAT PANEL -->
  <div id="panel-chat" class="panel active">
    <div class="messages" id="chat-messages"></div>
    <div class="reply-bar" id="reply-bar">
      <span id="reply-text">Replying to...</span>
      <span style="cursor:pointer; color:#ef4444;" onclick="cancelReply()">✕</span>
    </div>
    <div class="composer">
      <button class="icon-btn" title="Photo/Video (View Only)" onclick="document.getElementById('media-input').click()">🖼️</button>
      <button class="icon-btn" title="Document File (Downloadable)" onclick="document.getElementById('doc-input').click()">📎</button>
      <button class="icon-btn" id="mic-btn" title="Voice Note" onclick="toggleVoiceNote()">🎤</button>
      <input type="text" id="msg-input" placeholder="Message... (/imp to highlight)" onkeydown="if(event.key==='Enter') sendMessage('general')">
      <button class="icon-btn" style="background:var(--accent);" onclick="sendMessage('general')">➤</button>
    </div>
  </div>

  <!-- ANNOUNCEMENTS PANEL -->
  <div id="panel-announce" class="panel">
    <div class="messages" id="announce-messages"></div>
    <div class="composer" id="announce-composer" style="display:none;">
      <input type="text" id="announce-input" placeholder="Post official class announcement..." onkeydown="if(event.key==='Enter') sendMessage('announcements')">
      <button class="icon-btn" style="background:var(--accent);" onclick="sendMessage('announcements')">📢</button>
    </div>
  </div>

  <!-- MEMORIES GALLERY PANEL -->
  <div id="panel-memories" class="panel">
    <div class="scroll-area">
      <h3 style="margin-bottom:4px; font-size:16px;">Class Memories</h3>
      <p style="font-size:12px; color:var(--text-muted); margin-bottom:14px;">All photos & videos shared in chat (View-only protection enabled)</p>
      <div class="memories-grid" id="memories-grid"></div>
    </div>
  </div>

  <!-- PERSONAL DMs PANEL -->
  <div id="panel-dms" class="panel">
    <div style="padding:10px; background:var(--bg-card); border-bottom:1px solid var(--border); display:flex; gap:8px;">
      <select id="dm-target" onchange="loadDMThread()" style="flex:1; padding:10px; border-radius:10px; background:var(--bg-elevated); color:#fff; border:1px solid var(--border);">
        <option value="">Select classmate to message privately...</option>
      </select>
    </div>
    <div class="messages" id="dm-messages"></div>
    <div class="composer">
      <input type="text" id="dm-input" placeholder="Send private DM..." onkeydown="if(event.key==='Enter') sendDM()">
      <button class="icon-btn" style="background:var(--accent);" onclick="sendDM()">➤</button>
    </div>
  </div>

  <!-- DISCORD-STYLE VOICE LOUNGE PANEL -->
  <div id="panel-voice" class="panel">
    <div class="scroll-area voice-room">
      <div class="card">
        <div style="font-size:40px; margin-bottom:10px;">🎧</div>
        <h3>Class Study & Hangout VC</h3>
        <p style="font-size:13px; color:var(--text-muted); margin:8px 0 18px;">Join the live voice channel with classmates currently online.</p>
        <div style="display:flex; gap:10px; justify-content:center; flex-wrap:wrap;">
          <button class="btn" id="vc-toggle-btn" onclick="toggleVoiceChannel()" style="max-width:200px;">Join Voice Channel</button>
          <button class="btn" id="vc-mute-btn" onclick="toggleMuteMic()" style="max-width:140px; display:none; background:#374151;">🎙️ Mute Mic</button>
        </div>
        <div id="vc-members" style="margin-top:20px; text-align:left;"></div>
        <div id="vc-audio-streams" style="display:none;"></div>
      </div>
    </div>
  </div>

  <!-- MEMBERS LIST PANEL -->
  <div id="panel-members" class="panel">
    <div class="scroll-area">
      <div class="card">
        <h3 id="member-stats-title" style="font-size:15px; margin-bottom:10px;">Class Roster</h3>
        <div id="members-list"></div>
      </div>
    </div>
  </div>

  <!-- PROFILE & MANUAL ADMIN CONTROL PANEL -->
  <div id="panel-profile" class="panel">
    <div class="scroll-area">
      <div class="card">
        <h3 style="margin-bottom:12px;">My Profile (Name Locked)</h3>
        <p style="font-size:13px; color:var(--text-muted); margin-bottom:12px;">Display Name: <strong id="prof-name" style="color:#fff;"></strong></p>
        <div class="field">
          <label>Change Profile Picture</label>
          <input type="file" accept="image/*" onchange="updateAvatar(this)">
        </div>
        <div class="field">
          <label>Change My Personal Password</label>
          <input type="password" id="new-my-pass" placeholder="New personal password">
        </div>
        <button class="btn btn-sm" onclick="changeMyPassword()">Update Personal Password</button>
      </div>

      <!-- ADMIN ONLY SECTION (MANUAL 91 ACCOUNT CREATOR) -->
      <div class="card" id="admin-panel" style="display:none; border-color: var(--danger);">
        <h3 style="color:#f87171; margin-bottom:6px;">🛡️ Admin Control Center</h3>
        <p style="font-size:12px; color:var(--text-muted); margin-bottom:12px;">Create or update any student account manually (Locked display name + custom password).</p>

        <div class="card">
          <h3 style="margin-bottom:8px;">Shared Class Gate Password</h3>
          <p style="font-size:12px; color:var(--text-muted); margin-bottom:10px;">Only Admin can update the login gate password.</p>
          <div class="field">
            <input type="text" id="new-gate-pass" placeholder="Enter new Class Gate Password">
          </div>
          <button class="btn btn-sm" onclick="updateGatePassword()">Update Class Gate Password</button>
        </div>

        <div class="field">
          <label>1. Login Username (ID)</label>
          <input type="text" id="adm-new-user" placeholder="e.g., aryan01 (no spaces)">
        </div>
        <div class="field">
          <label>2. Student Display Name (Permanent)</label>
          <input type="text" id="adm-new-name" placeholder="e.g., Aryan Sharma">
        </div>
        <div class="field">
          <label>3. Special Initial Password</label>
          <input type="text" id="adm-new-pass" placeholder="e.g., ARYAN@91">
        </div>
        <button class="btn btn-sm" onclick="createManualAccount()" style="margin-bottom:14px;">Save Student Account</button>

        <h4 style="font-size:13px; margin-bottom:8px; color:#f3f4f6;">Created Accounts (<span id="admin-acc-count">0</span>/91)</h4>
        <div id="admin-credentials-box" style="max-height:260px; overflow-y:auto; font-size:12px; background:#0f1117; padding:10px; border-radius:8px;"></div>
      </div>
    </div>
  </div>
</div>

<!-- HIDDEN FILE INPUTS -->
<input type="file" id="media-input" accept="image/*,video/*" hidden onchange="uploadMedia(this)">
<input type="file" id="doc-input" accept=".pdf,.doc,.docx,.txt,.zip,.ppt,.pptx,.xls,.xlsx" hidden onchange="uploadDocument(this)">

<!-- FIREBASE & PEERJS SDK -->
<script src="https://unpkg.com/peerjs@1.5.5/dist/peerjs.min.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-database-compat.js"></script>

<script>
  // ==========================================
  // 0. SINGLE-FILE VIDEOCALL MODE (?vc=1)
  // ==========================================
    // ==========================================
  // 10. VIDEOCALL VC LAUNCHER (DIRECT CHROME)
  // ==========================================
  
  // Safe storage wrapper for mobile HTML editors
  function saveSession(data) {
    try { localStorage.setItem("mc_session", JSON.stringify(data)); } catch (e) {}
  }
  function getSession() {
    try { return JSON.parse(localStorage.getItem("mc_session") || "null"); } catch (e) { return null; }
  }
  function clearSession() {
    try { localStorage.removeItem("mc_session"); } catch (e) {}
  }

  // ==========================================
  // 1. FIREBASE CONFIG
  // ==========================================
  const firebaseConfig = {
    apiKey: "AIzaSyDlxAHwJp89dZepzhUUMa429FUiI5rC-1k",
    authDomain: "class-chat-4a34b.firebaseapp.com",
    databaseURL: "https://class-chat-4a34b-default-rtdb.asia-southeast1.firebasedatabase.app",
    projectId: "class-chat-4a34b",
    storageBucket: "class-chat-4a34b.firebasestorage.app",
    messagingSenderId: "810477316225",
    appId: "1:810477316225:web:08427ba2a1b84b0ee88580"
  };
  firebase.initializeApp(firebaseConfig);
  const db = firebase.database();

  // ==========================================
  // 2. INITIAL SETUP & PROFANITY FILTER
  // ==========================================
  let currentUser = null;
  let replyContext = null;
  let inVoiceChannel = false;
  let mediaRecorder = null;
  let audioChunks = [];

  const BANNED_WORDS = ["madarchod", "bhenchod", "bhosdike", "chutiya", "gandu", "randi", "harami", "fuck", "bitch", "asshole"];
  function filterProfanity(text) {
    let clean = text;
    BANNED_WORDS.forEach(word => {
      const regex = new RegExp(`\\b${word}\\b`, "gi");
      clean = clean.replace(regex, "****");
    });
    return clean;
  }

  db.ref("config").once("value", snap => {
    if (!snap.exists()) {
      db.ref("config").set({ gatePassword: "CLASS2026" });
      db.ref("users/admin").set({
        username: "admin",
        name: "Class Admin",
        password: "admin123",
        role: "admin",
        avatar: "",
        online: false,
        lastActive: 0
      });
    }
  });

  // ==========================================
  // 3. DUAL-GATE LOGIN & 4-MINUTE AUTO-LOGOUT
  // ==========================================
  async function attemptLogin() {
    const gateInput = document.getElementById("gate-pass-input").value.trim();
    const uname = document.getElementById("login-user").value.trim().toLowerCase();
    const upass = document.getElementById("login-pass").value.trim();
    const errEl = document.getElementById("auth-err");

    errEl.innerText = "Checking...";
    try {
      const gateSnap = await db.ref("config/gatePassword").once("value");
      if (gateInput !== gateSnap.val()) {
        errEl.innerText = "Wrong Class Gate Password!";
        return;
      }

      const userSnap = await db.ref("users/" + uname).once("value");
      if (!userSnap.exists() || userSnap.val().password !== upass) {
        errEl.innerText = "Invalid Student ID or Personal Password!";
        return;
      }

      currentUser = userSnap.val();
      saveSession({ username: uname, lastPing: Date.now() });

      await db.ref("users/" + uname).update({ online: true, lastActive: Date.now() });
      sendSystemNotice(`${currentUser.name} joined the chat`);

      document.getElementById("auth-screen").style.display = "none";
      document.getElementById("app").style.display = "flex";
      errEl.innerText = "";
      initAppUI();
    } catch (e) {
      errEl.innerText = "Connection error: " + e.message;
    }
  }

  setInterval(() => {
    if (!currentUser) return;
    const saved = getSession() || {};
    if (saved.lastPing && Date.now() - saved.lastPing > 4 * 60 * 1000) {
      logoutUser("auto-logged out (4 min inactive)");
      return;
    }
    saved.username = currentUser.username;
    saved.lastPing = Date.now();
    saveSession(saved);
    db.ref("users/" + currentUser.username).update({ online: true, lastActive: Date.now() });
  }, 15000);

  window.addEventListener("load", async () => {
    const saved = getSession();
    if (saved && saved.username) {
      if (saved.lastPing && Date.now() - saved.lastPing > 4 * 60 * 1000) {
        await db.ref("users/" + saved.username).update({ online: false });
        clearSession();
      } else {
        const snap = await db.ref("users/" + saved.username).once("value");
        if (snap.exists()) {
          currentUser = snap.val();
          document.getElementById("auth-screen").style.display = "none";
          document.getElementById("app").style.display = "flex";
          initAppUI();
        }
      }
    }
  });

  async function logoutUser(reason = "logged out") {
    if (!currentUser) return;
    await db.ref("users/" + currentUser.username).update({ online: false });
    await db.ref("voiceChannel/" + currentUser.username).remove();
    sendSystemNotice(`${currentUser.name} ${reason}`);
    clearSession();
    location.reload();
  }

  function sendSystemNotice(text) {
    db.ref("messages/general").push({ type: "system", text, time: Date.now() });
  }

  // ==========================================
  // DM NOTIFICATIONS (WITH SENDER TRACKING)
  // ==========================================
  let unreadDms = {};

  function openDmFromToast(senderUser) {
    document.getElementById("dm-toast").style.display = "none";
    const dmTab = document.getElementById("dm-tab-btn");
    switchTab("dms", dmTab);
    const dmSelect = document.getElementById("dm-target");
    dmSelect.value = senderUser;
    loadDMThread();
  }

  function refreshDmDropdownBadges() {
    const dmSelect = document.getElementById("dm-target");
    if (!dmSelect) return;
    Array.from(dmSelect.options).forEach(opt => {
      if (!opt.value) return;
      const baseText = opt.text.replace(/^🔴\s*/, "");
      opt.text = unreadDms[opt.value] ? `🔴 ${baseText}` : baseText;
    });
  }

  function showDmBanner(senderUser, senderName, text) {
    unreadDms[senderUser] = true;
    refreshDmDropdownBadges();

    const toast = document.getElementById("dm-toast");
    document.getElementById("dm-toast-text").textContent = senderName + ": " + text;
    toast.onclick = () => openDmFromToast(senderUser);
    toast.style.display = "block";

    const dmBtn = document.getElementById("dm-tab-btn");
    if (dmBtn && !dmBtn.innerHTML.includes("🔴")) dmBtn.innerHTML += " 🔴";

    try {
      const ctx = new (window.AudioContext || window.webkitAudioContext)();
      const osc = ctx.createOscillator();
      osc.frequency.setValueAtTime(880, ctx.currentTime);
      osc.connect(ctx.destination);
      osc.start();
      osc.stop(ctx.currentTime + 0.15);
    } catch (e) {}

    clearTimeout(window.toastTimer);
    window.toastTimer = setTimeout(() => { toast.style.display = "none"; }, 5000);
  }

  function startDmNotifications(myUsername) {
    const attachedRooms = {};

    function watchRoom(chatSnap) {
      const roomKey = chatSnap.key;
      if (attachedRooms[roomKey] || !roomKey.split("__").includes(myUsername)) return;
      attachedRooms[roomKey] = true;

      let initialLoaded = false;
      chatSnap.ref.once("value", () => { initialLoaded = true; });

      chatSnap.ref.limitToLast(1).on("child_added", (msgSnap) => {
        if (!initialLoaded) return;
        const msg = msgSnap.val();
        if (msg && msg.sender !== myUsername) {
          showDmBanner(msg.sender, msg.senderName || msg.sender, msg.text || "Sent media");
        }
      });
    }

    db.ref("dms").on("child_added", watchRoom);
    db.ref("dms").on("child_changed", watchRoom);
  }

  // ==========================================
  // 4. UI & REALTIME LISTENERS
  // ==========================================
  function initAppUI() {
    document.getElementById("header-user").innerText = currentUser.name;
    document.getElementById("prof-name").innerText = currentUser.name;
    if (currentUser.role === "admin") {
      document.getElementById("announce-composer").style.display = "flex";
      document.getElementById("admin-panel").style.display = "block";
    }
    listenChannel("general", "chat-messages");
    listenChannel("announcements", "announce-messages");
    listenUsers();
    listenVoiceChannel();
    startDmNotifications(currentUser.username);
  }

  function switchTab(tabName, el) {
    document.querySelectorAll(".tab").forEach(t => t.classList.remove("active"));
    document.querySelectorAll(".panel").forEach(p => p.classList.remove("active"));
    el.classList.add("active");
    document.getElementById("panel-" + tabName).classList.add("active");
    if (tabName === "dms") {
      el.innerHTML = "✉️ DMs";
    }
  }

  function formatTime(ts) {
    return new Date(ts).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
  }

  function listenChannel(channel, containerId) {
    const box = document.getElementById(containerId);
    const memGrid = document.getElementById("memories-grid");

    db.ref("messages/" + channel).limitToLast(30).on("value", snap => {
      let chatHtml = "";
      let memHtml = "";

      snap.forEach(child => {
        const id = child.key;
        const m = child.val();

        if (m.type === "system") {
          chatHtml += `<div class="sys-msg">${m.text} • ${formatTime(m.time)}</div>`;
          return;
        }

        if (channel === "general" && (m.mediaType === "image" || m.mediaType === "video")) {
          memHtml += `
            <div class="mem-item">
              ${m.mediaType === "image"
                ? `<img src="${m.mediaData}" loading="lazy">`
                : `<video src="${m.mediaData}" preload="none" muted></video>`}
              <div class="media-shield"></div>
            </div>`;
        }

        const isMe = m.senderUser === currentUser.username;
        const canDelete = isMe || currentUser.role === "admin";
        let mediaHTML = "";

        if (m.mediaType === "image") {
          mediaHTML = `<div class="protected-media"><img src="${m.mediaData}" loading="lazy"><div class="media-shield"></div></div>`;
        } else if (m.mediaType === "video") {
          mediaHTML = `<div class="protected-media"><video src="${m.mediaData}" preload="none" controls controlsList="nodownload"></video></div>`;
        } else if (m.mediaType === "audio") {
          mediaHTML = `<audio controls controlsList="nodownload" preload="none" src="${m.mediaData}" style="width:100%; margin-top:6px; height:34px;"></audio>`;
        } else if (m.mediaType === "file") {
          mediaHTML = `<div class="file-card"><span>📄 ${m.fileName}</span><a href="${m.mediaData}" download="${m.fileName}" class="btn btn-sm">Download</a></div>`;
        }

        chatHtml += `
          <div class="msg ${isMe ? 'me' : ''} ${m.important ? 'imp' : ''}">
            <div class="msg-header">
              <div class="avatar">${m.avatar ? `<img src="${m.avatar}" style="width:100%;height:100%;object-fit:cover;">` : m.senderName[0]}</div>
              <span class="sender">${m.senderName}</span>
              ${m.senderRole === 'admin' ? '<span class="admin-tag">ADMIN</span>' : ''}
            </div>
            ${m.replyTo ? `<div class="reply-preview">↩ ${m.replyTo}</div>` : ''}
            <div class="msg-body">${m.text || ''} ${m.edited ? '<small style="opacity:0.6">(edited)</small>' : ''}</div>
            ${mediaHTML}
            <div class="msg-footer">
              <span>${formatTime(m.time)}</span>
              <div class="msg-actions">
                <span onclick="setReply('${m.senderName.replace(/'/g, "")}: ${(m.text || 'Media').replace(/'/g, "")}')">Reply</span>
                ${m.text ? `<span onclick="navigator.clipboard.writeText('${m.text.replace(/'/g, "")}')">Copy</span>` : ''}
                ${isMe && m.text ? `<span onclick="editMsg('${channel}', '${id}', '${m.text.replace(/'/g, "")}')">Edit</span>` : ''}
                ${canDelete ? `<span style="color:#f87171;" onclick="deleteMsg('${channel}', '${id}')">Delete</span>` : ''}
              </div>
            </div>
          </div>`;
      });

      box.innerHTML = chatHtml;
      if (channel === "general") memGrid.innerHTML = memHtml;
      box.scrollTop = box.scrollHeight;
    });
  }

  // ==========================================
  // 5. MESSAGING, /IMP, EDIT, DELETE, REPLY
  // ==========================================
  function sendMessage(channel) {
    const input = document.getElementById(channel === "general" ? "msg-input" : "announce-input");
    let raw = input.value.trim();
    if (!raw) return;

    let important = false;
    if (raw.toLowerCase().startsWith("/imp ")) {
      important = true;
      raw = raw.slice(5).trim();
    }

    const cleanText = filterProfanity(raw);
    db.ref("messages/" + channel).push({
      type: "text",
      senderUser: currentUser.username,
      senderName: currentUser.name,
      senderRole: currentUser.role,
      avatar: currentUser.avatar || "",
      text: cleanText,
      important,
      replyTo: replyContext,
      time: Date.now()
    });

    input.value = "";
    cancelReply();
  }

  function setReply(preview) {
    replyContext = preview;
    document.getElementById("reply-bar").style.display = "flex";
    document.getElementById("reply-text").innerText = "Replying to: " + preview;
  }
  function cancelReply() {
    replyContext = null;
    document.getElementById("reply-bar").style.display = "none";
  }
  function editMsg(channel, id, oldText) {
    const updated = prompt("Edit message:", oldText);
    if (updated && updated.trim()) {
      db.ref(`messages/${channel}/${id}`).update({ text: filterProfanity(updated.trim()), edited: true });
    }
  }
  function deleteMsg(channel, id) {
    if (confirm("Delete this message?")) db.ref(`messages/${channel}/${id}`).remove();
  }

  // ==========================================
  // 6. MEDIA, DOCUMENTS & VOICE NOTES
  // ==========================================
  function uploadMedia(input) {
    const file = input.files[0];
    if (!file) return;
    const isVideo = file.type.startsWith("video");
    const reader = new FileReader();
    reader.onload = () => {
      db.ref("messages/general").push({
        type: "media",
        mediaType: isVideo ? "video" : "image",
        mediaData: reader.result,
        senderUser: currentUser.username,
        senderName: currentUser.name,
        senderRole: currentUser.role,
        avatar: currentUser.avatar || "",
        time: Date.now()
      });
    };
    reader.readAsDataURL(file);
    input.value = "";
  }

  function uploadDocument(input) {
    const file = input.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = () => {
      db.ref("messages/general").push({
        type: "media",
        mediaType: "file",
        fileName: file.name,
        mediaData: reader.result,
        senderUser: currentUser.username,
        senderName: currentUser.name,
        senderRole: currentUser.role,
        avatar: currentUser.avatar || "",
        time: Date.now()
      });
    };
    reader.readAsDataURL(file);
    input.value = "";
  }

  async function toggleVoiceNote() {
    const btn = document.getElementById("mic-btn");
    if (!mediaRecorder || mediaRecorder.state === "inactive") {
      const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
      mediaRecorder = new MediaRecorder(stream);
      audioChunks = [];
      mediaRecorder.ondataavailable = e => audioChunks.push(e.data);
      mediaRecorder.onstop = () => {
        const blob = new Blob(audioChunks, { type: "audio/webm" });
        const reader = new FileReader();
        reader.onload = () => {
          db.ref("messages/general").push({
            type: "media",
            mediaType: "audio",
            mediaData: reader.result,
            senderUser: currentUser.username,
            senderName: currentUser.name,
            senderRole: currentUser.role,
            avatar: currentUser.avatar || "",
            time: Date.now()
          });
        };
        reader.readAsDataURL(blob);
      };
      mediaRecorder.start();
      btn.classList.add("recording");
    } else {
      mediaRecorder.stop();
      btn.classList.remove("recording");
    }
  }

  // ==========================================
  // 7. DIRECT MESSAGES (1-ON-1 DMs)
  // ==========================================
  function getDMId(u1, u2) {
    return [u1, u2].sort().join("__");
  }
  function loadDMThread() {
    const target = document.getElementById("dm-target").value;
    const box = document.getElementById("dm-messages");
    if (!target) return;
    delete unreadDms[target];
    refreshDmDropdownBadges();
    if (Object.keys(unreadDms).length === 0) {
      document.getElementById("dm-tab-btn").innerHTML = "✉️ DMs";
    }

    const roomId = getDMId(currentUser.username, target);
    db.ref("dms/" + roomId).off();
    db.ref("dms/" + roomId).limitToLast(40).on("value", snap => {
      let dmHtml = "";
      snap.forEach(c => {
        const m = c.val();
        const isMe = m.sender === currentUser.username;
        dmHtml += `
          <div class="msg ${isMe ? 'me' : ''}">
            <div class="sender">${m.senderName}</div>
            <div class="msg-body">${m.text}</div>
            <div class="msg-footer"><span>${formatTime(m.time)}</span></div>
          </div>`;
      });
      box.innerHTML = dmHtml;
      box.scrollTop = box.scrollHeight;
    });
  }
  function sendDM() {
    const target = document.getElementById("dm-target").value;
    const input = document.getElementById("dm-input");
    if (!target || !input.value.trim()) return;
    const roomId = getDMId(currentUser.username, target);
    db.ref("dms/" + roomId).push({
      sender: currentUser.username,
      senderName: currentUser.name,
      text: filterProfanity(input.value.trim()),
      time: Date.now()
    });
    input.value = "";
  }

  // ==========================================
  // 8. MEMBERS LIST, PROFILE & MANUAL ADMIN
  // ==========================================
  function listenUsers() {
    db.ref("users").on("value", snap => {
      let total = 0, online = 0;
      const listEl = document.getElementById("members-list");
      const dmSelect = document.getElementById("dm-target");
      const credBox = document.getElementById("admin-credentials-box");
      let listHtml = "";
      let credHtml = "";
      const currentTarget = dmSelect.value;
      let dmOptions = `<option value="">Select classmate to message privately...</option>`;

      snap.forEach(c => {
        const u = c.val();
        total++;
        const isAlive = u.online && (Date.now() - u.lastActive < 4 * 60 * 1000);
        if (isAlive) online++;

        listHtml += `
          <div class="member-row">
            <div><span class="dot ${isAlive ? 'on' : 'off'}"></span><strong>${u.name}</strong> <small style="color:var(--text-muted)">(@${u.username})</small></div>
            <span style="font-size:11px; color:${isAlive ? 'var(--success)' : 'var(--text-muted)'}">${isAlive ? 'Online' : 'Offline'}</span>
          </div>`;

        if (u.username !== currentUser.username) {
          dmOptions += `<option value="${u.username}">${u.name} (${isAlive ? 'Online' : 'Offline'})</option>`;
        }

        credHtml += `
          <div style="display:flex; justify-content:space-between; align-items:center; padding:6px 0; border-bottom:1px solid rgba(255,255,255,0.06);">
            <div>
              <strong>${u.name}</strong> (@${u.username})<br>
              <span style="color:#9ca3af;">Pass: <strong style="color:#a5b4fc;">${u.password}</strong></span>
            </div>
            <div>
              <button class="btn btn-sm" style="padding:4px 8px; font-size:10px;" onclick="fillEditAccount('${u.username}', '${u.name.replace(/'/g, "")}', '${u.password.replace(/'/g, "")}')">Edit</button>
              ${u.username !== 'admin' ? `<button class="btn btn-sm btn-danger" style="padding:4px 8px; font-size:10px; margin-left:4px;" onclick="deleteAccount('${u.username}')">✕</button>` : ''}
            </div>
          </div>`;
      });

      listEl.innerHTML = listHtml;
      credBox.innerHTML = credHtml;
      dmSelect.innerHTML = dmOptions;
      dmSelect.value = currentTarget;
      refreshDmDropdownBadges();
      document.getElementById("online-counter").innerText = `${online}/${total} Online`;
      document.getElementById("member-stats-title").innerText = `Class Roster (${online} Online / ${total} Total Accounts)`;
      document.getElementById("admin-acc-count").innerText = total;
    });
  }

  function updateAvatar(input) {
    const file = input.files[0];
    if (!file) return;
    const reader = new FileReader();
    reader.onload = () => {
      db.ref("users/" + currentUser.username).update({ avatar: reader.result });
      currentUser.avatar = reader.result;
      alert("Profile picture updated!");
    };
    reader.readAsDataURL(file);
  }

  function changeMyPassword() {
    const p = document.getElementById("new-my-pass").value.trim();
    if (p.length < 4) return alert("Password too short.");
    db.ref("users/" + currentUser.username).update({ password: p });
    alert("Personal password changed!");
  }

  function updateGatePassword() {
    if (currentUser.role !== "admin") return alert("Only Admin can change the Class Gate Password!");
    const g = document.getElementById("new-gate-pass").value.trim();
    if (g.length < 4) return alert("Gate password too short.");
    db.ref("config").update({ gatePassword: g });
    alert("Class Gate Password updated by Admin!");
  }

  function createManualAccount() {
    const username = document.getElementById("adm-new-user").value.trim().toLowerCase().replace(/\s+/g, "");
    const name = document.getElementById("adm-new-name").value.trim();
    const password = document.getElementById("adm-new-pass").value.trim();

    if (!username || !name || !password) {
      alert("Please fill in Username, Display Name, and Password.");
      return;
    }

    db.ref("users/" + username).set({
      username: username,
      name: name,
      password: password,
      role: username === "admin" ? "admin" : "student",
      avatar: "",
      online: false,
      lastActive: 0
    }).then(() => {
      document.getElementById("adm-new-user").value = "";
      document.getElementById("adm-new-name").value = "";
      document.getElementById("adm-new-pass").value = "";
      alert(`Account saved for ${name} (@${username})!`);
    });
  }

  function deleteAccount(username) {
    if (username === "admin") return alert("Cannot delete main admin account.");
    if (confirm(`Delete account @${username}?`)) {
      db.ref("users/" + username).remove();
    }
  }

  function fillEditAccount(username, name, password) {
    document.getElementById("adm-new-user").value = username;
    document.getElementById("adm-new-name").value = name;
    document.getElementById("adm-new-pass").value = password;
  }

  // ==========================================
  // 9. PERMANENT LIVE VOICE CHANNEL (PEERJS)
  // ==========================================
  let peerInstance = null;
  let localVoiceStream = null;
  let activeCalls = {};
  let isMicMuted = false;

  function attachRemoteAudio(peerId, stream) {
    let audioEl = document.getElementById("audio-" + peerId);
    if (!audioEl) {
      audioEl = document.createElement("audio");
      audioEl.id = "audio-" + peerId;
      audioEl.autoplay = true;
      document.getElementById("vc-audio-streams").appendChild(audioEl);
    }
    audioEl.srcObject = stream;
  }

  async function toggleVoiceChannel() {
    const btn = document.getElementById("vc-toggle-btn");
    const muteBtn = document.getElementById("vc-mute-btn");

    if (!inVoiceChannel) {
      try {
        btn.innerText = "Connecting...";
        localVoiceStream = await navigator.mediaDevices.getUserMedia({ audio: true, video: false });

        const myPeerId = "mc_" + currentUser.username + "_" + Math.floor(1000 + Math.random() * 9000);
        peerInstance = new Peer(myPeerId);

        peerInstance.on("open", async (id) => {
          inVoiceChannel = true;
          isMicMuted = false;

          const snap = await db.ref("voiceChannel").once("value");
          snap.forEach(c => {
            const other = c.val();
            if (other.peerId && other.peerId !== id) {
              const call = peerInstance.call(other.peerId, localVoiceStream);
              call.on("stream", remoteStream => attachRemoteAudio(other.peerId, remoteStream));
              activeCalls[other.peerId] = call;
            }
          });

          await db.ref("voiceChannel/" + currentUser.username).set({
            name: currentUser.name,
            peerId: id,
            muted: false
          });

          btn.innerText = "Leave Voice Channel";
          btn.classList.add("btn-danger");
          muteBtn.style.display = "inline-block";
          muteBtn.innerText = "🎙️ Mute Mic";
        });

        peerInstance.on("call", (call) => {
          call.answer(localVoiceStream);
          call.on("stream", remoteStream => attachRemoteAudio(call.peer, remoteStream));
          activeCalls[call.peer] = call;
        });

        peerInstance.on("error", (err) => {
          alert("Voice Connection Error: " + err.type);
        });
      } catch (err) {
        btn.innerText = "Join Voice Channel";
        alert("Microphone Error: " + err.message);
      }
    } else {
      Object.values(activeCalls).forEach(call => call.close());
      activeCalls = {};
      if (localVoiceStream) {
        localVoiceStream.getTracks().forEach(t => t.stop());
        localVoiceStream = null;
      }
      if (peerInstance) {
        peerInstance.destroy();
        peerInstance = null;
      }
      document.getElementById("vc-audio-streams").innerHTML = "";
      await db.ref("voiceChannel/" + currentUser.username).remove();

      inVoiceChannel = false;
      btn.innerText = "Join Voice Channel";
      btn.classList.remove("btn-danger");
      muteBtn.style.display = "none";
    }
  }

  function toggleMuteMic() {
    if (!localVoiceStream) return;
    isMicMuted = !isMicMuted;
    localVoiceStream.getAudioTracks().forEach(track => { track.enabled = !isMicMuted; });
    db.ref("voiceChannel/" + currentUser.username).update({ muted: isMicMuted });
    document.getElementById("vc-mute-btn").innerText = isMicMuted ? "🔇 Unmute Mic" : "🎙️ Mute Mic";
  }

  function listenVoiceChannel() {
    db.ref("voiceChannel").on("value", snap => {
      const box = document.getElementById("vc-members");
      let vcHtml = "<p style='font-size:12px; color:var(--text-muted); margin-bottom:8px;'>Connected in Voice:</p>";
      snap.forEach(c => {
        const m = c.val();
        vcHtml += `
          <div class="member-row">
            <span>${m.muted ? '🔇' : '🎙️'} ${m.name}</span>
            <span style="color:${m.muted ? '#f59e0b' : 'var(--success)'}; font-size:11px;">
              ${m.muted ? 'Muted' : 'Live'}
            </span>
          </div>`;
      });
      box.innerHTML = vcHtml;
    });
  }

  // ==========================================
    // ==========================================
  // 10. VIDEOCALL VC LAUNCHER (UNLIMITED TIME)
  // ==========================================
    // ==========================================
  // 10. VIDEOCALL VC LAUNCHER (DIRECT CHROME)
  // ==========================================
  function joinVideoVC() {
    const displayName = encodeURIComponent((currentUser && currentUser.name) ? currentUser.name : "Student");
    const vcUrl = `https://meet.ffmuc.net/MCCHAT_Class10_General_VC_91#config.prejoinPageEnabled=false&config.startWithAudioMuted=false&config.startWithVideoMuted=false&userInfo.displayName="${displayName}"`;

    if (window.median && median.window && median.window.open) {
      median.window.open(vcUrl, "external");
    } else {
      window.open(vcUrl, "_blank");
    }
  }


</script>
</body>
</html>
