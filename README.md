Meet MORTEX.

An open-source AI robot built to be more than just a machine.

MORTEX can avoid obstacles using onboard sensors, understand voice commands, hold conversations with its own AI, express emotions, tell you the weather, play games, and much more. But this is only the beginning.

Every part of this project is open source, allowing anyone to explore the code, improve it, create new features, and help shape its future. Whether you're a developer, maker, engineer, or simply passionate about AI and robotics, you're invited to be part of the journey.

The only problem is that it doesn't completely live jet, that's were I need your help! make code so it can drive around autonomously, add another sensor like an IR sensor in the bottom so it can detect the edge of a table so it doesn't fall of,...

This isn't just another robot project—it's where AI meets the physical world.

Build it. Improve it. Make it yours.

Here is the code for the eyes: <!DOCTYPE html>
<html lang="nl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Robot Face - Mortex</title>
    <style>
        *{margin:0;padding:0;box-sizing:border-box;}
        html,body{width:100%;height:100%;background:#000;overflow:hidden;cursor:none;}
        canvas{display:block;width:100%;height:100%;}
        #zcanvas{position:fixed;top:0;left:0;width:100%;height:100%;pointer-events:none;}
        #hint{
            position:fixed;bottom:14px;left:50%;transform:translateX(-50%);
            font-family:'Courier New',monospace;font-size:10px;
            color:rgba(0,200,220,0.14);letter-spacing:.13em;
            text-transform:uppercase;pointer-events:none;white-space:nowrap;
        }

        /* ── VOICE UI ──────────────────────────────────────────── */
        #voice-indicator{
            position:fixed;bottom:50px;left:50%;transform:translateX(-50%);
            font-family:'Courier New',monospace;font-size:11px;
            color:rgba(0,220,240,0.7);text-align:center;
            pointer-events:none;z-index:100;
        }
        #voice-indicator.listening{
            color:#0f8;text-shadow:0 0 20px rgba(0,255,136,0.5);
            animation:pulse-voice .8s infinite;
        }
        #voice-indicator.processing{
            color:#fa0;text-shadow:0 0 20px rgba(255,160,0,0.5);
            animation:pulse-voice .4s infinite;
        }
        #voice-indicator.error{
            color:#f88;text-shadow:0 0 20px rgba(255,100,100,0.5);
        }
        @keyframes pulse-voice{0%,100%{opacity:1;}50%{opacity:.4;}}

        #voice-transcript{
            position:fixed;bottom:25px;left:50%;transform:translateX(-50%);
            font-family:'Courier New',monospace;font-size:10px;
            color:rgba(0,220,240,0.55);text-align:center;
            pointer-events:none;z-index:100;max-width:400px;
            background:rgba(0,0,0,0.7);padding:4px 12px;
            border-radius:4px;
            min-height:14px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;
        }

        #voice-toggle-btn{
            position:fixed;bottom:12px;right:14px;z-index:50;
            font-family:'Courier New',monospace;font-size:11px;
            background:rgba(0,200,240,0.12);border:1px solid rgba(0,220,255,0.35);
            border-radius:5px;padding:6px 10px;color:#0df;
            cursor:pointer;transition:all .2s;
            user-select:none;
        }
        #voice-toggle-btn:hover{background:rgba(0,200,240,0.22);border-color:rgba(0,220,255,0.6);}
        #voice-toggle-btn.active{background:rgba(0,255,136,0.18);border-color:rgba(0,255,136,0.6);color:#0f8;}

        /* ── OVERLAY SCREENS ──────────────────────────────────────────── */
        .screen{
            position:fixed;inset:0;display:flex;align-items:center;justify-content:center;
            background:rgba(0,0,0,0.92);z-index:200;
            font-family:'Courier New',monospace;
        }
        .screen.hidden{display:none;}
        .box{
            max-width:440px;width:90%;padding:36px 40px;
            border:1px solid rgba(0,220,255,0.22);border-radius:14px;
            background:rgba(0,8,18,0.95);text-align:center;
        }
        .box h2{font-size:1.25em;color:#0ff;letter-spacing:.12em;margin-bottom:16px;}
        .box p{font-size:.78em;line-height:1.7;color:rgba(0,220,240,0.65);margin-bottom:20px;}
        .box p strong{color:rgba(0,240,255,0.9);}
        .btn{
            display:inline-block;margin:6px 4px;padding:9px 22px;
            border:1px solid rgba(0,220,255,0.35);border-radius:6px;
            background:rgba(0,200,240,0.07);color:#0df;
            font-family:'Courier New',monospace;font-size:.8em;
            letter-spacing:.1em;cursor:pointer;transition:background .18s,border-color .18s;
            user-select:none;
        }
        .btn:hover{background:rgba(0,200,240,0.2);border-color:rgba(0,220,255,0.6);}
        .btn:disabled{opacity:.35;cursor:default;}
        .btn.danger{border-color:rgba(255,80,80,0.35);color:#f88;}
        .btn.danger:hover{background:rgba(255,60,60,0.14);}
        .btn.primary{background:rgba(0,200,240,0.18);border-color:rgba(0,220,255,0.6);}

        /* register screen */
        #reg-video-wrap{
            position:relative;width:200px;height:150px;margin:0 auto 18px;
            border:2px solid rgba(0,220,255,0.3);border-radius:8px;overflow:hidden;
            background:#000;
        }
        #reg-video{width:100%;height:100%;object-fit:cover;transform:scaleX(-1);}
        #reg-overlay{
            position:absolute;inset:0;display:flex;align-items:center;justify-content:center;
            font-size:.75em;color:rgba(0,220,240,0.55);
        }
        #reg-bar-wrap{
            width:100%;height:5px;background:rgba(0,220,255,0.1);
            border-radius:3px;margin:12px 0;overflow:hidden;
        }
        #reg-bar{height:100%;width:0%;background:#0df;border-radius:3px;transition:width .15s;}
        #reg-status{font-size:.75em;color:rgba(0,220,240,0.6);min-height:1.4em;margin-bottom:14px;}
        #reg-name{
            background:rgba(0,0,0,0.5);border:1px solid rgba(0,220,255,0.3);
            border-radius:5px;color:#0df;padding:7px 12px;
            font-family:'Courier New',monospace;font-size:.85em;
            width:170px;outline:none;margin-bottom:14px;
            text-align:center;
        }
        #reg-name::placeholder{color:rgba(0,200,220,0.35);}

        /* status chip top-right */
        #status-chip{
            position:fixed;top:12px;right:14px;z-index:50;
            font-family:'Courier New',monospace;font-size:10px;
            color:rgba(0,200,220,0.45);display:flex;align-items:center;gap:6px;
            pointer-events:none;
        }
        #cam-dot{width:7px;height:7px;border-radius:50%;background:#333;flex-shrink:0;}
        #cam-dot.on{background:#0f8;}
        #cam-dot.search{background:#fa0;animation:blink .9s infinite;}
        #cam-dot.known{background:#0df;animation:blink .55s infinite;}
        @keyframes blink{0%,100%{opacity:1;}50%{opacity:.3;}}

        /* loading bar */
        #load-bar-wrap{width:100%;height:3px;background:rgba(0,220,255,0.1);border-radius:2px;margin:18px 0 0;overflow:hidden;}
        #load-bar{height:100%;width:0%;background:#0df;border-radius:2px;transition:width .25s;}
        #known-badge{
            position:fixed;top:12px;left:14px;z-index:50;
            font-family:'Courier New',monospace;font-size:10px;
            color:rgba(0,220,255,0.0);transition:color .6s;
            pointer-events:none;letter-spacing:.1em;
        }
        #known-badge.visible{color:rgba(0,220,255,0.55);}

        /* debug panel */
        #debug-panel{
            position:fixed;bottom:40px;right:14px;z-index:50;
            font-family:'Courier New',monospace;font-size:9px;
            color:rgba(0,200,220,0.4);text-align:right;line-height:1.6;
            pointer-events:none;max-width:280px;
        }

        /* ── INFO MENU ──────────────────────────────────────────────── */
        #info-menu{
            position:fixed;inset:0;background:rgba(0,0,0,0.98);z-index:300;
            display:none;opacity:0;transition:opacity .6s ease;
            padding:20px;overflow-y:auto;backdrop-filter:blur(5px);
        }
        #info-menu.visible{display:flex;opacity:1;}
        #info-menu.hidden{display:none;}

        .menu-container{
            max-width:1400px;margin:0 auto;display:flex;flex-direction:column;gap:40px;
            width:100%;padding:60px 40px;
        }

        .menu-top{
            display:grid;grid-template-columns:280px 1fr;gap:40px;margin-bottom:30px;
            background:rgba(0,15,30,0.4);padding:30px;border:1px solid rgba(0,220,255,0.15);
            border-radius:12px;
        }

        .robot-pic{
            width:280px;height:320px;border:2px solid rgba(0,220,255,0.4);border-radius:12px;
            background:linear-gradient(135deg, rgba(0,50,100,0.3), rgba(0,20,50,0.5));
            display:flex;align-items:center;justify-content:center;overflow:hidden;
            box-shadow:0 0 30px rgba(0,220,255,0.1);
        }
        .robot-pic img{width:100%;height:100%;object-fit:cover;border-radius:10px;}

        .robot-info{
            display:flex;flex-direction:column;justify-content:center;gap:18px;
        }
        .info-row{
            display:grid;grid-template-columns:120px 1fr;align-items:center;gap:20px;
            padding:10px 0;border-bottom:1px solid rgba(0,220,255,0.1);font-size:14px;
        }
        .info-row:last-child{border-bottom:none;}
        .info-label{color:rgba(0,220,240,0.5);font-size:12px;text-transform:uppercase;letter-spacing:1px;}
        .info-value{color:#0ff;font-weight:bold;font-size:15px;}

        .menu-grid{
            display:grid;grid-template-columns:1fr 1fr;gap:40px;
        }

        .menu-section{
            border:1px solid rgba(0,220,255,0.2);border-radius:12px;
            background:rgba(0,15,30,0.5);padding:30px;box-shadow:0 0 20px rgba(0,220,255,0.05);
            transition:all .3s ease;
        }
        .menu-section:hover{
            background:rgba(0,15,30,0.7);border-color:rgba(0,220,255,0.35);
            box-shadow:0 0 30px rgba(0,220,255,0.1);
        }
        .menu-section h2{
            color:#0f8;margin-bottom:20px;font-size:15px;letter-spacing:2px;
            text-transform:uppercase;
        }

        .weather-box{display:flex;flex-direction:column;align-items:center;gap:25px;}
        .weather-main{font-size:32px;text-align:center;color:#0ff;
            display:flex;align-items:center;gap:20px;font-weight:bold;}
        .weather-icon{font-size:64px;animation:float 3s ease-in-out infinite;}
        .weather-details{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;width:100%;}
        .weather-detail{
            text-align:center;font-size:12px;padding:18px;
            border:1px solid rgba(0,220,255,0.15);border-radius:8px;
            background:rgba(0,200,255,0.05);transition:all .3s ease;
        }
        .weather-detail:hover{
            background:rgba(0,200,255,0.12);border-color:rgba(0,220,255,0.3);
            transform:translateY(-2px);
        }
        .weather-detail-icon{font-size:28px;margin-bottom:8px;}
        .weather-detail-label{color:rgba(0,220,240,0.5);font-size:10px;text-transform:uppercase;}
        .weather-detail-value{color:#0f8;font-size:14px;font-weight:bold;margin-top:5px;}

        .status-grid{display:grid;grid-template-columns:1fr 1fr;gap:18px;}
        .status-item{
            padding:20px;border:1px solid rgba(0,220,255,0.15);border-radius:8px;
            background:rgba(0,200,255,0.05);transition:all .3s ease;
        }
        .status-item:hover{
            background:rgba(0,200,255,0.12);border-color:rgba(0,220,255,0.3);
            transform:translateY(-2px);
        }
        .status-label{color:rgba(0,220,240,0.5);font-size:11px;text-transform:uppercase;
            margin-bottom:10px;letter-spacing:1px;}
        .status-value{color:#0ff;font-size:14px;font-weight:bold;}

        .close-menu-btn{
            position:fixed;top:30px;right:30px;z-index:301;
            background:rgba(0,200,240,0.12);border:1px solid rgba(0,220,255,0.35);
            border-radius:8px;padding:8px 16px;color:#0df;cursor:pointer;
            font-size:12px;transition:all .3s;user-select:none;font-weight:bold;
            text-transform:uppercase;letter-spacing:1px;
        }
        .close-menu-btn:hover{
            background:rgba(0,200,240,0.25);border-color:rgba(0,220,255,0.6);
            box-shadow:0 0 20px rgba(0,220,255,0.3);
        }

        @keyframes float{0%,100%{transform:translateY(0px);} 50%{transform:translateY(-10px);}}
    </style>
</head>
<body>
<canvas id="c"></canvas>
<canvas id="zcanvas"></canvas>
<div id="hint">🎤 Say "Mortex" → 👂 Robot listening → Say command (smile, weather, info, etc) · S=blij · B=superblij · M=boos · V=droevig · R=register</div>
<div id="status-chip"><div id="cam-dot"></div><span id="cam-txt"></span></div>
<div id="known-badge"></div>
<div id="voice-indicator"></div>
<div id="voice-transcript"></div>
<button id="voice-toggle-btn">🎤 Voice ON</button>
<div id="debug-panel"></div>

<!-- ── SCREEN 1: Privacy ───────────────────────────────────── -->
<div class="screen" id="screen-privacy">
    <div class="box">
        <h2>🤖 MORTEX - ROBOT FACE</h2>
        <p>
            Deze robot kan je <strong>webcam</strong> gebruiken om gezichten te volgen<br>en je te herkennen.<br><br>
            ✅ Alles verwerkt <strong>lokaal in je browser</strong><br>
            ✅ Geen data naar servers<br>
            ✅ Gezichtsdata opgeslagen in <em>localStorage</em> op dit apparaat<br>
            ✅ Camera kan je altijd weigeren<br><br>
            <span style="color:rgba(0,220,240,0.4);font-size:.92em;">
        🎤 <strong>Mortex reageert op je stem!</strong><br>
        Zeg "Mortex" om hem wakker te maken en commando's te geven.<br>
        <em style="font-size:.85em;">Chrome/Edge/Safari nodig voor voice. Zorg dat je microfoon toegang geeft.</em><br><br>
        De robot begint slapend. Tik 1× om hem te laten schrikken,<br>
        tik daarna nog 2× snel om hem wakker te maken.
      </span>
        </p>
        <button class="btn primary" id="btn-cam">📷 Camera inschakelen</button>
        <button class="btn" id="btn-nocam">Zonder camera starten</button>
        <div id="load-bar-wrap" style="display:none"><div id="load-bar"></div></div>
        <div id="load-status" style="font-size:.72em;color:rgba(0,200,220,0.45);margin-top:10px;min-height:1.2em;"></div>
    </div>
</div>

<!-- ── SCREEN 2: Register face ─────────────────────────────── -->
<div class="screen hidden" id="screen-register">
    <div class="box">
        <h2>Gezicht registreren</h2>
        <p>Kijk recht in de camera. Zorg voor goede belichting.<br>Het systeem neemt een paar seconden opnames.</p>
        <div id="reg-video-wrap">
            <video id="reg-video" autoplay muted playsinline></video>
            <div id="reg-overlay">Camera laden…</div>
        </div>
        <input id="reg-name" type="text" placeholder="Jouw naam" maxlength="28" autocomplete="off">
        <div id="reg-bar-wrap"><div id="reg-bar"></div></div>
        <div id="reg-status">Vul je naam in en klik op Start.</div>
        <br>
        <button class="btn primary" id="reg-start-btn">▶ Start registratie</button>
        <button class="btn" id="btn-cancel-reg">Annuleren</button>
        <br><br>
        <!-- existing registration -->
        <div id="reg-existing" style="display:none;border-top:1px solid rgba(0,220,255,0.12);padding-top:14px;margin-top:4px;">
            <div style="font-size:.74em;color:rgba(0,200,220,0.5);margin-bottom:8px;">Geregistreerde persoon:</div>
            <div id="reg-person-info" style="font-size:.8em;color:rgba(0,220,240,0.7);"></div>
            <button class="btn danger" style="margin-top:8px;" id="btn-delete-reg">✕ Verwijderen</button>
        </div>
    </div>
</div>

<!-- MORTEX INFO MENU - Beautiful UI with Updated Layout -->
<div id="info-menu" class="hidden">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700&display=swap');

        #info-menu * { font-family: 'Outfit', sans-serif !important; }

        @keyframes slideDown {
            from { opacity: 0; transform: translateY(-20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        @keyframes slideUp {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        @keyframes glow {
            0%, 100% { text-shadow: 0 0 10px rgba(59, 130, 246, 0.4); }
            50% { text-shadow: 0 0 20px rgba(59, 130, 246, 0.8); }
        }
        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-8px); }
        }

        .animate-slide-down { animation: slideDown 0.8s ease-out; }
        .animate-slide-up { animation: slideUp 0.8s ease-out; }
        .animate-fade-in { animation: fadeIn 1s ease-out; }
        .animate-glow { animation: glow 3s ease-in-out infinite; }
        .animate-float { animation: float 3s ease-in-out infinite; }

        #info-menu {
            position: fixed;
            inset: 0;
            background: #000;
            backdrop-filter: blur(10px);
            z-index: 300;
            padding: 0;
            overflow-y: auto;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.6s ease, visibility 0.6s ease;
            display: flex;
            flex-direction: column;
        }

        #info-menu.visible {
            opacity: 1;
            visibility: visible;
        }

        #info-menu.hidden {
            display: none;
        }

        .menu-top-bar {
            background: linear-gradient(to right, rgba(37, 99, 235, 0.3), rgba(59, 130, 246, 0.3));
            backdrop-filter: blur(12px);
            border-bottom: 1px solid rgba(96, 165, 250, 0.4);
            padding: 24px;
            animation: slideDown 0.8s ease-out;
            flex-shrink: 0;
        }

        .menu-top-bar-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1400px;
            margin: 0 auto;
            width: 100%;
        }

        .menu-top-bar-date {
            font-size: 18px;
            font-weight: 300;
            color: rgb(191, 219, 254);
        }

        .menu-top-bar-time {
            font-size: 22px;
            font-weight: 300;
            letter-spacing: 0.1em;
            background: linear-gradient(to right, rgb(147, 197, 253), rgb(165, 243, 252));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            animation: glow 3s ease-in-out infinite;
        }

        .menu-content {
            flex: 1;
            padding: 24px;
            overflow-y: auto;
        }

        .menu-main-grid {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 24px;
        }

        .menu-left-column {
            display: flex;
            flex-direction: column;
            gap: 24px;
        }

        .menu-card {
            background: linear-gradient(135deg, rgba(37, 99, 235, 0.3), rgba(88, 28, 135, 0.2));
            backdrop-filter: blur(12px);
            border: 1px solid rgba(96, 165, 250, 0.4);
            border-radius: 24px;
            padding: 24px;
            box-shadow: 0 20px 25px rgba(0, 0, 0, 0.3);
            animation: slideUp 1s ease-out;
            transition: all 0.3s ease;
        }

        .menu-card:hover {
            background: linear-gradient(135deg, rgba(37, 99, 235, 0.4), rgba(88, 28, 135, 0.3));
            border-color: rgba(96, 165, 250, 0.6);
            box-shadow: 0 25px 35px rgba(59, 130, 246, 0.2);
        }

        .robot-image-section {
            display: flex;
            gap: 24px;
            align-items: center;
        }

        .robot-image {
            width: 160px;
            height: 160px;
            flex-shrink: 0;
            border-radius: 16px;
            overflow: hidden;
            background: rgba(30, 41, 59, 0.5);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.3);
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .robot-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .robot-info {
            flex: 1;
            display: flex;
            flex-direction: column;
            justify-content: center;
            gap: 8px;
        }

        .robot-info-row {
            border-bottom: 1px solid rgba(96, 165, 250, 0.2);
            padding-bottom: 8px;
        }

        .robot-info-row:last-child { border-bottom: none; }

        .robot-info-label {
            font-size: 11px;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            color: rgba(147, 197, 253, 0.7);
            margin-bottom: 4px;
        }

        .robot-info-value {
            font-size: 14px;
            font-weight: 300;
            color: white;
        }

        .status-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px;
        }

        .status-item {
            background: rgba(37, 99, 235, 0.2);
            border: 1px solid rgba(96, 165, 250, 0.3);
            border-radius: 16px;
            padding: 12px;
            text-align: center;
            transition: all 0.3s ease;
        }

        .status-item:hover {
            background: rgba(37, 99, 235, 0.3);
            border-color: rgba(96, 165, 250, 0.5);
            transform: translateY(-2px);
        }

        .status-item-label {
            font-size: 10px;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            color: rgba(147, 197, 253, 0.7);
            margin-bottom: 6px;
        }

        .status-item-value {
            font-size: 13px;
            font-weight: 600;
            color: white;
        }

        .weather-card {
            background: linear-gradient(135deg, rgba(37, 99, 235, 0.3), rgba(34, 197, 94, 0.2));
            border: 1px solid rgba(96, 165, 250, 0.4);
            border-radius: 24px;
            padding: 32px;
            box-shadow: 0 20px 25px rgba(0, 0, 0, 0.3);
            animation: slideUp 1s ease-out;
            animation-delay: 0.2s;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            height: 100%;
        }

        .weather-title {
            font-size: 12px;
            text-transform: uppercase;
            letter-spacing: 0.08em;
            color: rgb(147, 197, 253);
            font-weight: 600;
            margin-bottom: 32px;
        }

        .weather-main {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-bottom: 48px;
        }

        .weather-icon {
            font-size: 80px;
            opacity: 0.8;
            animation: float 3s ease-in-out infinite;
        }

        .weather-temp {
            font-size: 48px;
            font-weight: 300;
            background: linear-gradient(to right, rgb(165, 243, 252), rgb(96, 165, 250));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .weather-location {
            font-size: 13px;
            color: rgba(147, 197, 253, 0.7);
            margin-top: 8px;
        }

        .weather-details {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 12px;
        }

        .weather-detail {
            background: rgba(37, 99, 235, 0.2);
            border: 1px solid rgba(96, 165, 250, 0.3);
            border-radius: 16px;
            padding: 12px;
            text-align: center;
            transition: all 0.3s ease;
        }

        .weather-detail:hover {
            background: rgba(37, 99, 235, 0.3);
            border-color: rgba(96, 165, 250, 0.5);
            transform: translateY(-2px);
        }

        .weather-detail-icon {
            font-size: 24px;
            margin-bottom: 4px;
            opacity: 0.7;
        }

        .weather-detail-value {
            font-size: 16px;
            font-weight: 300;
            color: white;
            margin: 4px 0;
        }

        .weather-detail-label {
            font-size: 9px;
            text-transform: uppercase;
            color: rgba(147, 197, 253, 0.7);
        }

        .weather-footer {
            margin-top: 24px;
            padding-top: 24px;
            border-top: 1px solid rgba(96, 165, 250, 0.2);
            text-align: center;
        }

        .weather-footer-text {
            font-size: 11px;
            color: rgba(147, 197, 253, 0.5);
        }

        .close-menu-btn {
            position: fixed;
            top: 30px;
            right: 30px;
            z-index: 301;
            background: rgba(37, 99, 235, 0.12);
            border: 1px solid rgba(96, 165, 250, 0.35);
            border-radius: 8px;
            padding: 8px 16px;
            color: rgb(34, 211, 238);
            cursor: pointer;
            font-size: 12px;
            transition: all 0.3s;
            user-select: none;
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 0.05em;
        }

        .close-menu-btn:hover {
            background: rgba(37, 99, 235, 0.25);
            border-color: rgba(96, 165, 250, 0.6);
            box-shadow: 0 0 20px rgba(59, 130, 246, 0.3);
        }
    </style>

    <button class="close-menu-btn" onclick="closeInfoMenu()">✕ Close</button>

    <!-- Top Bar - Horizontal -->
    <div class="menu-top-bar">
        <div class="menu-top-bar-content">
            <div class="menu-top-bar-date" id="menu-date">Loading...</div>
            <div class="menu-top-bar-time" id="menu-time">--:--:--</div>
        </div>
    </div>

    <!-- Main Content -->
    <div class="menu-content">
        <div class="menu-main-grid">
            <!-- Left Column -->
            <div class="menu-left-column">
                <!-- Robot Info Card -->
                <div class="menu-card">
                    <div class="robot-image-section">
                        <div class="robot-image">
                            <img id="robot-display-image" src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/4gHYSUNDX1BST0ZJTEUAAQEAAAHIAAAAAAQwAABtbnRyUkdCIFhZWiAH4AABAAEAAAAAAABhY3NwAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAQAA9tYAAQAAAADTLQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAlkZXNjAAAA8AAAACRyWFlaAAABFAAAABRnWFlaAAABKAAAABRiWFlaAAABPAAAABR3dHB0AAABUAAAABRyVFJDAAABZAAAAChnVFJDAAABZAAAAChiVFJDAAABZAAAAChjcHJ0AAABjAAAADxtbHVjAAAAAAAAAAEAAAAMZW5VUwAAAAgAAAAcAHMAUgBHAEJYWVogAAAAAAAAb6IAADj1AAADkFhZWiAAAAAAAABimQAAt4UAABjaWFlaIAAAAAAAACSgAAAPhAAAts9YWVogAAAAAAAA9tYAAQAAAADTLXBhcmEAAAAAAAQAAAACZmYAAPKnAAANWQAAE9AAAApbAAAAAAAAAABtbHVjAAAAAAAAAAEAAAAMZW5VUwAAACAAAAAcAEcAbwBvAGcAbABlACAASQBuAGMALgAgADIAMAAxADb/2wBDAAUDBAQEAwUEBAQFBQUGBwwIBwcHBw8LCwkMEQ8SEhEPERETFhwXExQaFRERGCEYGh0dHx8fExciJCIeJBweHx7/2wBDAQUFBQcGBw4ICA4eFBEUHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh4eHh7/wAARCAXcB9ADASIAAhEBAxEB/8QAHAAAAgMBAQEBAAAAAAAAAAAAAgMAAQQFBgcI/8QAQBAAAgIBBAEDAwMDAwMCBQEJAAECEQMEEiExBQZBURMiYQcycRRCgSORoRVSsTPBJENictEIFuHwUyU0c5Lx/8QAGgEBAQEBAQEBAAAAAAAAAAAAAAECAwQFBv/EACcRAQEBAQACAwEBAQADAAMBAQABEQIDMQQSIUEyIhNRYRQzQnEF/9oADAMBAAIRAxEAPwD0AyL2jKFyR+W8c/5j719jjyLyILG+BrjugdJEZYjoO0KmqJCVclgdtLUeSKSlEiuy6yZHjgIWFFmpQT6KI5cAN8koJxtWBKHAUX9wcuiAcbrgKTtUKkXF2GgSjcglGkNXQEiYKQMgqsm0opKy6oKuCIC06RadkRCiFxKIbgauiC0EipRNWRKiIlBFMuLpkohKsPhIYnZli6GRkRTWWgYq+Q1wWAZK0KZpkLkrFCrLXZJIpcMgYuimuSLoJACSiMuyWaQEog7RhKJigIEQCiwSFghCIMoqJciEosFxBydhgyFAIOJcUWRYGRa6IlyE+goGuCl2Ru2SPZKsMXBHLgoGXBFFdkATssAiIpFgWSrJF2wgBcSqGIslCqoNOgqspxAidlp0UlRG6Al2WUnZYVCEIQQpqyy0TBUVSLIQCEuiFSCL3FPllLosC06RalyCUuzSmkIuiAVIiLKYEIQqgJEahS7GIokgSSZRGkLIQCynEOIQCXEFDpIXKIEIiAgXIplp8lgAQOiUAEeWE48F0QAXHgqgyLlgUlSLToKiUBE7GIWlRa4Ab7EBT4JdgWymrIQCJUUyyAUiyEAhCEERaLBCiUi4hMiIWM1CEIUVVlOIRCxKBx5JtDJRULfZVDHHkm0BZC3HksCIhCAQoIgFELLAWEEQAQQ2AIIQhEUQi7CYJKCUuS1IBlbgG7i7T6EbwozAa+UC48FRlbDADaTaGQBbVFNDX0VVgBVIoPaSggUWElRYQMQrohCwS7IRqyJUBadEbsogEIQgVCEIGUKZZABIEQAaIEVIgXP9zKCfYL7KIBJFvsgZCuiF0UGkJQSIGQbSUMJQC4lh0DI0BLIUGlkKJYBIsCwkBbBCIZAlrslFANUuCrsWWuzKjICWiCyEKYKj6KSshTdDERoCUQ07IxgXtJVBl1YSlMpqxlFOJULoiiHVFM1AuSooY+gWAJC6sm0oopltUQuAGUxgMlYAx6Dj0LqiWNDX0CCpFqSvkaKl2UMtMko3yShTXIO0coE2mbAjaCzTsBljM4EAsd9NgygMCSpB7S9oC6AkP2ASgZ69LPZe5CpExjNiOfj/AMNX2T+0uMyZF9wtdlMOlGxU1Q7HLgklGRpC4OSQxO1YDW0iZIDT5DFLsNdFBIrJLigo8gzQAxYyLF0EugLkVHsshoHEPZasSm0+BsJMrIZRopBZFzYNMY0splxLYEXRCIj6AhAbotO2AURiVgxCi6ANRKaLTstACDJWxtWU48ALSoKLopqmU20A2M2hsJN9mRS5HY50iwaCn2VGXHYV2UBJWDQ2inEBYSI4kJSIQhCKhCEsCUVKJZYCQg5IUBBkQSWAdAhEAEiIWgsWQhAqAydlvoFAQKHBa6KbpAScgbvgGbsvH2StDjEuglwgZMglEKbKAK6JZQXaAKMi9wuiO0QMTsjdClJoNSsCWU5BVYDVAMi7LAiXdMAiFxdotoAQo9EVIJdAVVkqgqIlyANWU48jqKasBDiShsog1QUBAn2C+wLXRC4h0AEQiEAhKISwKKsIqgISMSUwohpNpAyAAuxgFMgDESUSosIBTgBJDqI1wBmXYyHYdL4IogXRNpF2EuwK2gSiNZVAKcSKPIx8oqqApKiyEQEIC+yAEQEtAWnRd2UixBaLBIVKIhSLCKZQVWTaAJaL2k2hVpkuyqotFjNQhCUUQtMqiBKIhQL7LEMQSXAMArKKcSqRbBYEoosjAEhZAKLiQsCEIQACBkAUQOigBIEDICMCXYT6BAEhZAKuuQ1PgAgDYzCUhISYDk7Ixa6DQSjXRZIhJWEAyhm0m0AEWgtpaiBSVlyXBaiSiwKaplVYbiSgAotRCqi0AO0m0OrJVBKW4lOIxlABVEqwyABtZKoYlZe0BEuwX2PkgdoCdpNo1xKcQFUQPaTaGQkC2lUALLKkCAZUolWXuDQJIEMECiUWDKQFsEqyWASlyFuFkAZZBafJakAZLBssirsllEALcU5AvooAtxV8lECCQSF3REwGkATLTsJVsiBbKsINqwZRLu0QoDbZHEMhYF1QLGyVgbSgSmFKNAVQFMhGQCmrYL4YxIm2wEyBNOwrZ+CUZ7rkF5WmaJ4xOTEQAtRTGwzRl2ZsmBsFY5rkfo6EZRDMEXJDcc5IDS48lSgVDIn2HYCdhWweA4ihMoASiaSpIzZ+H9cvrolhFUceP8t32VkBHyjuiLWNpFsQAUWFsI4uuv8AgoKNNAyh7kiMXICemHFlZI89Ar9yCnRLq0DF8BplQNECYLTvoCERCARvgKDBKbpFDSA43xYRURg2gmL9wom6JB2SrLiqYF1ZGg4KwtoARDXRTVE6YBJ0w4u0Lu2HEsDIq0SXBItEfPRQtpElHgKiPhGaEU0xkS2rYLXIDE+RkJcCYB2WB8XbCEQk7GqVlEkAxi6KkABVlvsFggk77JQJdhV0QtFgQXKI1F0ZgQRByiAWgiyFEFkpkQT6AFFlEDSSKXZZAIBIt9kJQKVuhkI07Lggm6RFipdC/ckmVHsKOEW30Fsr2DxhS6AVtJVBe5LXyANP4IkEWAtxKpoYymrIBi37hLkqqJygLIRMNUwBjwMXKIolpV7ASi0qREEgKIuy30AA1EKx9BPsCmrQEohkfQCGuei10Ma4B6AqKCp/BSdBpr5QAgyGVYD4bChRZCAVZZRYBRIUGUVEIosCE2kCCwJZZCKhVP4LLAAgRABIERJACQZRHEBZAmqQIAyVFB1ZKAApjKJQCyIY0VVAVEIoiKLIQgZqE9yEAOHQS7FJ0w4yLAxqybSJprsJFKBxKcRtWRoIUkXQbRVABRdBEACin2MBa5CVS6Lj2VRCxBlFFgCQJ8dgyVlELQBdgWFSA3F7gLkn8ADbXygaAAhdFAQojB6AJgkslgR9AU/gOyPoJQEYS7KaYQJQTTroqgIuwo9lRXISVMCy49lFoArDUhaCTV9gMUrfIapiGw4yoBu0uqBU17hqSfRRaVokkRFgBKJW0YQBTiVQ1qytoUCiXtCLDJbiVQ2iNAKaKaoa0U48AKTphdkolAU+ygimrYAvsp9lvsgAMtElGyKL+GBCi6IAFFNBsGXQAUSiyBkslP4GSRQaDtBlAO18k3AJcX8f8AUzQLlEBZA9v4Jt/ACt34JuClHkraRdXGXBe4HaQqC3FqXIBOV7EBuRELbfwWmAwguyWAwgCZLAMgKLKzVkKRYFospFgWiFJossEIWkgqVFAUmU4phUTaAp40ynClSHUSgM9UXHsftTKcRAK6LJT+GSmUDJCpJDZCmnfQoW4hKKaplkIlC4RvorYgyABtLtkkUAe4vcAQAypFbgZMl9J/XPiFtKgHDk8/j/AMx2s/QEGSihbSNIlItpNFFSk0+ABmtpIS5JJ32AQPkt3IjJCuQ4T4oJ01yULg18jE1fYnImn+C4yIHoj6Bi7LZUR9FEtgt8gHHsqXNgWXYEi64GJi0FZQzsjQMXYfsUDVEui6sBrkA4yoPf8i0RgMciXYIUEBaDQNUS2IGJjItV2Z0+RifHJoN4ZTjyVANtWAtx5BceRrBfYC+i01RclYKVEoJPkOLAsu6XAgcpcBJquzPuZFN2A5rkGUQou0i6KsKog7YA48koovcUVRAW4KMhLb+AossDJCiWQUSIQCDIBLi2XRALKpEIgsWwJMN9C5EqqsOPItdjINWRYZFFSDhz0VJFUhrkOKJJFxIHRXBU3wWnwC7AXJlXZUuyR7AYui0XFWi9oFEJyWgKKqwqsukADRSdDNvADi17EDIMb2Z1aGQlwUMolEi7Rdr5AqgZRDtfJLQFRVBMoJK0BS6LfRaiSgABcbYclyUAtp30yLsYC48gXEqSspcMNNBYXT+ChgDiQUFtJSDtAAWXRKKISJASAywbDQaQiL2lUBZCqfwFECn0UH2SqAFJ30XRZBBaSSLBZcX8lFNcguPIb7KADaQMlWABApR4B2gRKyOIUVRGGaBqigpFUwKIXT+CUwKIQgELRVlX8AMToZHkTF/IxOkWFMuiX+RbkTcVDbVdlJr5F7uClLkByVl7fwDjaY1ABRNodFPsAKKoJ9lAVRS4YRe0JQNWTaFRZYgJQEzi4mugJw3FGKU2SMxssL3dFfS/AFRmMUheyi4pgMpk2v4ZIyGWvkBcoi5j3yC42Agg2UK6FyiGVFlEXYFkIWuwKolBEj2BSjyXtDogAqJdFkAraDVMMnYAotBURIsAt0RSa6YTiU4v4AuORrtjFlTESVexXIGuMkxi6MSk0xscrrsDSU+hMZ37hKQBFopP5CTQFFMMphKEj6Iy0AKXBGuAipALaVlBUTaAp9l+wTjyDJAQu18gFgFS+SSiVa+SbkAEolbRlr5AAAgQNP4AEgQIC2UHtJtAAgW0qgKIXT+CgAkn8FDGVtAW+ihm0raAC7LfQTjRTTAHslFosAWikGUyCi0U+CrYSjIBZLKhiLpgqX5Ci/kCiB9ko0ALToJxBcQLUgnICqIgDUibgSAHdkFt0TcAwtCrLTEDCNJi7JZQUkA48F2WpIJSnHnoFrkdJpg8AJp/BKfwNaRKQoXtfwBONDwWrIEkGbUC0Au2EFtL2kvontzcbLi6lwKxtjINHm4/zHW+zO+wZQaZZd32bQDZVJqy5R/ILtcADKIFP4GEpkC12Fu5otxAapgHNNroWlQ2L4plTSoC4NUEmJ3U+C4ybfIDGAuWF2SiibSnGkFEsIWiw2itpRUW7Gp2hdBRANAvsIhQJAkrLUQKQyADpEUqAa0iNUgFIO00AHuFfPALK5ssDosNNfIlNlqQD7VAvsqLsJp2UUVJWR8FkoCqKsKQDTILsuIIcSwhuMZa+RFhRkFp6YDLg7LoEBtL2hUShQqUSUMkmCQBtJQRdIBRcWwtpKAtdFBxRbjwAsi7L20UStDBcfwSy4v2IFyjyUOlEBwfwBeOVNWNVPkQotMbjfyWLFyiBXIxtNdlUKqosLhgtERAM0UlQwqS44APG1QT5FLgOLALaTaWi26ACUWvYrrsNsF0wJFotqwUXdMCOJKoJPgqgKRdkKa5AJdF20UuiNoC1IOMhSLsB24u0JT4LT5AY+yn2V2QCF0SiwAaLSQVIqmBVr5KLogVKI4kLsCiFyKsCFUXEgFFxbJJEAKy0+RdstMBpGL3BWiKKJZUQikVtJQVojCAJZfZNoaUSmWosKKdgCk/gtdhg1TsMoDSsttEXYE2gyi17DV0U1YCWRBuL+CqoCimWygBaZQyuAXFgC0QLb8k2gD7l2SSoqwVJS5K3EaTZW0IjkVvZe38FOIDMeSh8MqoybX+SLciwdCMk1ZfBjhlcVQ7HktFDqL2lQdjAF7X8FU0MsqSYCygqJtLEqEKIEQqVfANlWUXKAuUa6Dslr5ASFFkaJQF7i9wumTkJTrQEo2DbLUgibAXDgZuJ2AqihrjwDtAAtdl7SAEnwWAnyXYBEKTLQglMtBpJl7fgoAiD2k2gDZC3EqgKkrBaDZQA0SgiICRtewW4qymA1ST9w4Pgzp8hxlQDi6YEZWHYSqkgUnYyrJQC3wyWgpRB2gU2irXyVO7pAW0Ay18luqE2XuYFyQNE3F2ALRQUmCBCUDZdgWQhAAkn8FUMKpALIFSKoCiqCooCmuAGuRj6BoAaZQbBfYEI0QqwIXRVksCnHkqSpBECFkDkuAWAMugQmV7gUUw0iUghav2DTZKpkANSL3C3wVZoN3FqS+RNlpgOtF0JjIPcAZRSkvku18gVJWytoVkApRJRZLEEXRTXJdlMpVNEp/AS6IEDQNP4DfZKAAge0lAAQOi9oCqKlEdtK2gZrKlOh/0wJ4vwZ6uQjkxSKaalwXAOUTz+P8AzHW+1YnfDDkK2tSsYpWaRdgSCSLkl7ALLXRdMlFFAuPIQTSIFVTLatUSQO6gI8d+wE/sQ6Mm+KKnBSiwFRlYyMhe3aWmrAZZcHyVFphRVMoIplkKKplqL+C0HarsIWgkypA3QDUyWLUi1JAFLkotckaYA82XbI1RQBRdrkKgYh2BESuSvcJNUWA4uhkZJrsRYUWA1pNlEjJNFpWUC0yVwE1RVoANpLSGcMCaJQO4OAp2gouiLD4SpjU0/cyKXIyM2WDQXQuMhidgUVRZQoAstpMlIgukTggIBRSLF7gk+AJJAtMNEkgsKImrCoprgyolLgtNPgBF3TAuS9wS3LgpBYu2FFg0yUwpq5BaJB/ITAEiLZTsAZcFKXJJP5Ad2QaYTXyW3ZnUmg1MoNlBKmiNfAFItKwWmg4tAW1RQfDKcQBIW1RQEBk2mEVJASLtBUwY8BX8ASmWkytxaaoAl0WUuS+UARCkyWBZaKsuwKoFh2DQVRCEAuyUirLsCUWQqwLIVZLAkkC+EGuQZIBbkSM2W4lUQHGfsNi7M6uxkWUOXZYClyEmgLS5CRSCAhCFVyBZTLaYIULTIrQRKQVIvnkIEjAIGfNURMgAUShlESCUFP4JTGUimkVC0rLr4LaotALlEHaOaKUQsK2kSHbSnEMgUeC9lhVRaXAgDYgJR5GtMqihW0iUl0MaRVAXDI12OhkT9zM07IrXQG2Ml8hWjCskkMjl/IGppA0wY5E0rYW74YFUDIMCRYlLYI2hckEDZCURoCEIXwUDRQTKoAaJyFRQZVbCi/YGiLsBq7L28CrCUvkQGolOHuTcFGS6KFuHJTjXsP4ZewgzrssfsQuUK9if0VGSDjJXyAotexaTNBm5fJfYoJSAPaC4v4JuLTAqinEMgAbSUG0yqfwANFOIxItIBW0m1jdvNE2+wSlK0wt1Mkkk+Wc3y3mvH+NwvJqdRjgl8yLJb+RLc9uqpMv6kfeSPEL1nh1U3HQwlOPtL2Mup9RazG3knKKS9jvPjeS/xx6+T45/X0NST90RtNWj5tpP1CwrULFnurptdI9v4jymm1+GOTFk3xl1Rjvw98e2uPLx36re0BKPIxv3Bkzm6lNclBTaQmU6fZAdMgr6n5CWRP3AJkoq0/cJNAVtKaaDKYAWSy6QNAVuZLJTKAIgJVsAiirKsAqKoll2gKoGSDbBbQAgvsJkCBKDpFNBA2EnaKcS0qQEfQLCfRQUNEaLssICmQJlM0KIUSwITan7lkQE2pFV8BAgC+y7LonAASbvokZMYkqK2/AFxkGmhdUyX8AMvklC0+Q0xBdMhd2XRSgssvay9oQJXIdMFoC10SyF0BSD3AF0AVorgHkgB0gZIKypMnXpP64kI0Wy4yRGrPL45/y7X3S2m3wBK4sfjrcXlhF9HTEJhO3QwQ47ZdjYOzMBAsL3JJfBsLbSLTbBadhxRBKtC5RY1FSLgWnQyLTQunZadEFzjaFSi/gbuKZAEXyMUgHB+xSTT5KGWEmLQaRRd0TcRKybQLuyqstJloIFoi7CYNcgMiwhdjI9ADJFUHIGgK9wrXyU0wWqYBhIBBpgQJIoidFgOPHYcWLstPkBsuQKZaaJaKK5KYQLAprgEMm0lUBadF0C0QOjIbGRmTaDjIsGlclNMCEr9xrafRQJCUTolEoolstJsgCkUmM2g7QJFhiwoyCxbXANBNqivYlVXAEg2uAWAKsKPZRaTsiwaLIuiBURZRIvnkAqKa4LtFpWApxJt/A7ZZFjooRKNewPNmiUOORcoUAWN8BgRQa6AlWVVMZFFuIAWEpJ+5GkgGmgD4ZKQtS5Dg7IJKL+AWmO4oFoBRa6D2lpJIBbTK5TG8VQElYFxl+Q1zyJSpjIypAEC3yF2RrkAUwrBa5K5AYuSwYNDUrAHaTaEQAGgRrSYvawBsuyNWSmBCEJYWCi0ipclWQCqZVMIgA0y+SyAS2EmCRgNUvaw0/kzW0GpOgH2i48vgVFjIsAn0B7hWV7hYogRHQUJC30VKwJwi0BYaYFkISmVEIEkU18FQLKp2HTKAiXBKLQSoAKIE18FNAVVkqi0RgoX0CF7FUggH2QJrkFgUyrLkCBT7B5CkUBIza4GRy/kXSKf4A1LKvkvdZjTa7Yccn5CNVoiVio5UMjKwitpJKxtApJgKpEpDKJRoKaZVDGmDQA0XRdBUgyBxdFbfwNXLC2AI2v4KaZoceAHB2AkibHPGC8dKwKjNjI5BdEpiB6lZbSfYmLaC3MoZtRUo/BIS+Qm0AG1lbQ7RGADREWygLQSBQSAshaXBaVsAS6YOTLhxJyyTjFL5Z4/wBV/qH4TweGbnqITmulHlmueb1cjPXUnt7JyjF/c6OB6j9W+G8Lgnk1esxJx5rcfBPWf61eS1kZ4fG4nixvjd1/k+aTz+c9Sa3/AFc+bNufT5SPZ4/hdX969PJ5flzn8j7B6u/WnUa3JLTeAwXJ/bv/APc5/gvGea83njrfPa3Jli3agugPQvonT6LDDUav78vdNdHtdTqsGhwUtqpUqPoeLwceP1HzfL8jvv8ApsPoeP0/9sUlSS4PL+b8vPLuhBraYfNeXy58jW6oo8/q9ZLmmd5y4/Y3WalY06b+TsegfWeo8R5PHHJllLTzltmm+vyePzZZZJO3wLhHa7VMd+Odc2NceS8XY/X3jNXj1eljmxz3xkk00aZHzP8ARTz61njv+n5ZP6mL8+x9OpfNn57yeO+Pux97xeSd86z5k6Mc1K2dKcbEzxJnN0c2Tkn2RZWjVk09meeB30FFHK/kdCdmeGJp8jsaaCHbmXuBpkSYBWS0VQL4AMlIG2GBW0GhhKQCtpNoygWgAouiMlgVRTjyEQAXHgBjeGVKK9gyVZVhuPJWxgDZNwTg6BceOgJuKcrKpkpgXZE0UQoK0R0wLJuKCaT6K2spMJP5AqmSmFaJYAStETsOrKca6AGymwtrfsXsfwAKCRVNFoCmUlQRT7AH3Lsp9loQFF0EmLLtlSnpqiWhSfBTk7Aa+yqAUglPgC6LSIpJl2AL7LRfDLoCqRNpdF2AFFSCsr7Sdeie3BTGRYKSfRa47PN47/y632t98BRfyUkQ3qJOCfQpXGRpivkDLD3QFwVojiViddjopSVlGeUSJVwPlEBxYAUCw2BJcgSgZRDRKsBUlSKj3yOnG+gHFogKKRU48cETpEbsoUrug4v5Lr4BdgMRYEZpOmGnYRCEIBCMhLAiRd0URrkQGmSwUy7KLI17lJqw07RIB4RF2Rp2XHgoZFcEaVgplgQiIREBkIRmgUWqKkmwE6YxNAUotBEsgEpFUWSwQt8At0HOSQqckFNxyY2OSjGsle5anZB0FJPoJq+jBjyte5pxZV7sQMaaCiibt3RceCiNAhg0yUDRKCpkoiwD6IgqJQVQEkMXDI+fYlCl2EnySUeSl2QGRdkTRPcLE9ymQtK2FSL55GRkugHF1ZS4YD0WKUg4sourKlEJBbbKhSgFtD20QKFJoJkKAtKypR4LspihElTInQ5xsBwMi4SVcjI00IaaYUZAOa5AkFF2ipcgUVTLotAA07JToPgjQFRssi6LoAWSkFRKAFKhilQBAGp2QUm0xkWgLL4KIBexMraHFl0igHBC9o5gUQBRVMbtK2lUogbjXsDJckEohcWi6TAAlhuPANAUy0yU/glP4AKLQSfIEU7CSANS5CsWGgLsjZKJQaWuiURcFgBt5LSoNKyUEDdFpotxK2tBFoshCi+KBZZTRRRaJROgLKfZN1FbrAuipItPgqTAEoJFMUoX2VwR8sokRJUCEykigGuSUHQMvgAS+CiARqxc1XTGAzQZgFJodDI0KoKKoLWlZaCjNGT7g02gjWmmShMZjNxYCom0iaYSQAbCUMXJe0qUpdoOwtiK2hFMqgiACR8oslMAGiqQdFUBSiXtrsJF1YAJIurCSLSLAFEGUXtAU1ZVMdtRFEBKTDSbGxx/gzeQ1WHR4XkySUa+S4lMc441um6SPG+uf1A8R6e0s/qZ4PJ7RT5PD/qf+qMdEsul0OWMsnK49j85+ofNazyvkJ6rVZ5TcnxFvhHr8Pw73+9eni83ypzs59voXrP9XPL+VzZMGknLDjfFpngM/kdTqZynqM0s0m7uTOVulNqMLbfweu9IemZ63UQnqE1B+x9Hnw88+o+d15e77pPpz0/q/M6mMdsvpN8s+welvTmk8TgW3GnNdtm/wPitPoNLGGHGo8dnYjjg8TtVwdo5W2uT5LyC02JrH3R5DyXksuSTc5Ps9H5nRSyJuDZ4vy+mz4rtM3I5sWr1bbfJjjKeSfJccOXJLle50dHonSckdBljg46JPGkjpZcKhGjDlXJKO/8Ap15h+H9S6bO51jclGS9uT9M6XIs+GOSHKkrPyPp2scoyfs7P0R+lXno+Y8DjbybsuH/Tmj5X/wD0PF66j6vwfL+fSvZyQDXI2vhULmuT5j6RbSYEop+wygXwQBtXwRRSLZVoAqJQO4lgFwRwTKsK0AG0lMYqZdGguyWFtKoCiqCopqgFSQI6SAoyAspthNcFUwKtksuiUVlLJaKJVlFuSJ9rKcWRJ2Be1Mpw4DRAFOJW0Y18lcAKcGVtHLkjj8AJqiDdhNgCnaK3DXH5B2/AAqRaki9pW1iAk0XaFtMnKKDdMnAFstPgC2itt9k3L8l7kCq2kouyWhiBaJTDVNEoAKZKYdItJUAumTkY0itooBSaZN/8luPJNggKMximZ+Uy02Bo3Iq0L3k3izQYL4L3IuVMzZ+EcPG0MlESn8Dccr7PL4+v+XW+xRVBKn8FUClTOmoMJU1TB9gd1MaJkjTDx5ElT7KfKYumjQddsKk0KgxsGAuSpgSV9DslCeuwAfBIvkJ02VXIBAyLTKfIANcFBtAy6AkXyE0qAXYcaYAOJSlXY1qxcogFGVhITymHCXyAbKotclhA0yyEAsqy/YFoC/cZF8CkGmgCZCrRACQSfACZZYLfZSZC6ILUvYJMBdh0aFe4RSi7LAtP2LsFLkICwHYVkdMBOQz5JM1SimA8V/AGFzaDjNj5adMpYq7QIibRPqSXuHsZPpp+wU/T5W+2bcbTRzoQcTXinQGhqiilJPtl2gIyiy6ABsi7CceAapkqxT7InyRpkS5IqMBr3GURrglC12FHslEQWI0RBIjjwBcWnwypL4B6Lg+eSCJNDIsiiRqgpiYSaEphRZUOSI0VFl2gKaoFhpplNADRQaTJtCgDSVcgvsu0QDOIvbyP7QDiAHQSfBe0poAkrC2gRsYugAaolDHygGqAqi0ik7CQFUSgqKAFojVBWipNACRWiEsAtwW5CuSWTVOjJIKzPYVsumHN2QBOy+QDTVhpWJTdjIyoagpQtCckGh1lSppgZtrCiG1wVwFQlEXYS7AGibRtFMANtFPgNlUAKYSfJTVIoBq6JQMGGBRERsgVaYUWAgosIMpksllEolEtETsCiFtAyTEF2C2RdFMtFtlFWSzIjJZGwH2UHZHyLsljRb4KZCEEsq0SimglU3yVZKJtZYKIQhRAZBAtgSiyECJRZLIEHHgKwbC7AuLY1S9hSVE5+SwaYhWZ4zaGRmA0lAxfIYSpRVBEooGiJfITIEDSJSDS5LoBdFUNaK2gLposPaTaIBSYSXyEkEoN9IoBR/ASg/wMrbG3SPM+sPVOi8No5ynnhvV8Wa55vVyJ119ZtdDzvmdH4nSyy58kUkr5Z+e/1S/U/NrMmXS+OlUOVuTPM/qV+oGu81qZ48WZxxcppM+dZdQ53b7Pq+D4c5/66fK8/wAu9XOVeR1OTV5ZTytyk3y2zJi02XPl+nii3Jm3xukzavMoQi2m+We+9O+nsWnccjhc2e36vDenP9KeloYsUM2ohvyPmj6h6d8VHHiUtijQPhvFpJTmv4R6DEvpxS4SRcTRRSxxqzPn1C/bF8C9bq4JOKfscrUaqKi6bss5SneR1Mdlps4euyYfouealH5YOo1EpNty4PCev/UOzD/SYGm327NyM2PVY4aaf+piqSfTRMrUekkeH9GeedLS5ZfxyevnmjKKaNamA1GS077MM3bGZ5p27M0ppMiry9cM97+inml47zj0c5pQz8tt+58+nNNcGrxGplpdbizwf3wkmuTh8jid+Ox28Hf07lfryElKCknaYM6ON6R8nDyXhdPnvlwV0dibVH57M/H6CXZoAZIjdFOSZlQtWDtGEoBTVFWx7SYvaAFsuwqK2sClNoPeDtB2gM3hLkQ7RcZMByRJKwVLgilfuBdFbS7RABopxDooANpNoZODSAceAaoaU0ELZA2imgBIXRaXIASYIySB9wKRZKLSAqiPgsjVgBaZGvglNEAooNIugFlpJhUSigdqKcQimCg2lOLDRfAQppolMakmRxABcIpsZtBa5ApMuymiIArJZRVgWS0VZQFtWyqZdlgA+CFyVgO0KCtl7mLbK3Gb6I5UOS4OgMbGpWrPJ45/y7X20Y+SOIGOW3sanZ0ZCvgqUWRvaxikpRAWuHyXKNqySQSfBQm3FpDoK0LnG+UFjdcOywE42LlHkegJrkql0DIKTrgW3yBCEIBGU1wWQAPcl0E0DQQUJWy6sGHDYcWgAlB/gBpoe2mBJX0AKdFqSAkmikwHWSwV0XQF2Tsqi0BFwTktEYTEXC5LTBLTBBWWugLLTEWjLXQKYSZUT3L3Au7BbKHwYVozxkMsA7RFyAm2GnQF0Vf8l7igKDXIO1jI0IL2L4BeOxgXAGRqg4oZKKAXAEoCUqGipxbAkcrXuaMU7oybB2F1VhpsRYvHJNofXFhA0VtsKiJUALhSBoa+ga/BKsLoiGNcA7SKqitoTIAKTCXBKKAqUbXADTQ1NFNJkEjKlyGqYlpphJsLByRSLTTJQUUWFYMVRZUHFoLhigkwDJ7FJlgC4tsFxaGEIoIvgu1+SNFPgAlRTXINhJkFJcl8kLAiJNFrgklYCG9rChNMHIuxcbTA1p2U+xcJ8Bp2ALfJQygGqYEolEslhUoEKycEAhURKy6AKKCSsiVIuABbS9pZCimDyE+SqAolFtFWBGivcttFJXIINdAvsJAyKJZLKfBE+SLFtWgdrLsloCJMJFWWgLIVZGwJZaaAkC2wNF8FWKjIOLCibJGSRTKsIZZGgU0FaNaKlwLsObFNogtslgtlN2QFaKbtg2SwLsqym+SAW2RMlESBVlNWWQIqiUFRKACvwVQygWihZNoyi9ogVtZQ7aDtKlLCoLaTaEVQa4Kopp/IF2EpJi6Za4AcqZaFRlyMTAZF0HGQonJYNCYSM8ZMZGdPkJTGiJMikmEBSRZKIkURlBdl0EUkWkRJphQ5YVFEvJOGLE5zkkkDn1GHT4nkyzUUlfJ8c/VT9S46H6mk0WaDk0+Uzr4vH15LkcvJ5OeJteh/UT9Q9F4XT5IY8kVOmklV2fm31h6v1vmtZkyZMstj/bTOT57zOr8rqpZc+Vycn88HHzN9H2fj/Hni/a+R8j5F8lz+F5pPJNtGrxHi8+tzJRi9nuzp+n/DZNU4zywrHL5PeeH8RDFtxYMb/mj168lrL4HwsNPCEI4/ufdI9x4jxSxpZMq/hDvE+Ljp4qc1cvydDJLZHsjOik444qukc7W6qVNRlwL12sqNJ0cHVap21uLhrVqdUopq+TlZ9XbfPBl1OqdNuR5rzHl3jhKEJe5Rq9SedjpsMscJ80fLvJaqep1M8kpXbOh5bV5c025SbtnHyO5Nho3SaiWDNDJB04s+i+G8pDV6eP3fdXJ80Sb+DpeI1c9PmTjJpP2FH0fJK1d8GebtujNpNSs2GLUvYf2Z0Wui8cnHJaLjVdlOvYl/Sf8At9k/Qrzs8kZeLzT+6PML6o+xSi2r4Pyv6H8s/Eecwanc+JJNL4s/UvjtRDVaSOaElJOKaPifL8X07/H2fieT784qcWJbaNs48U1yKeNM8uPYz7i9wWTH3QG1jAVkF8lt17kBkAslgGSkVuQO4C3GwWq9g9yKcrADktOi+CqAvcFF2BtZa4AZZQKfISYEohbaKNCEJRdAUyqLfBAyqiNFlMCgWgiMAaKLZAKJZGVQF8MplPglgWiMqyWBZCi/YsAsurRNrLqkADVMouXZFQKrmy7IUEXZOCiOwL4JSKI7Ap9lURssC0uAWuQrKAqiWSygIDIIjpihTQDTQ/aBONGb6HFx2Pg+BOJWE7ieXx/5db7PXI2LozQlyaDoJPkqEqaLfJVUEOpSAkqYWNkmr5NYAspt+xF30FVoaosUk1TCmuBCuMh2Oe5UwpM1yLapmmcfcVKICyBOJVMCi0RqiIIojLolAwCXJb4CoGQETCXQt8EjJphByiKceTSmmgckeAFJ0g0KdphwfABELKAtMjKIFWVZLKCCRaXAAUXSBRJF2VZF8gggWuS7IVA9DIuwKIrRQ2PYQEWGuQIWuSUXFEFrkJcFLgsoIKwAhBHyDQRBQAL5CfBVAgaIuESyBRQm0aYZLoyDIOgNqdogjHOhykmBYSVlJWEuAKaKpBEoLAbbYLVDURwslUmimqGyjQDXsQB+CIlUyASi9pQW72CwHQSkSrJtAOLssGPAV2EQuLI1wDTQUxFxBiwkFWQhAIU0WQAHEFpoaXSZAndSJGXuFOIt2nRA1SVElIWroptgSchYTB6JRcWNgxSQyC9xA5FSotdFNWULKbobtBcbIobIC+AgLiwgFwMoCWFFgETr2AbuLsXyQuhm4lgotgX2imiKVexG74CKLS5KSLKoimuSWX7FQMlwAhkuiq/BFC2RBUWkAKLsjXBVAEi1TBvgqyApL4FuLDi/kLhgI5QcZBSihckAzdwDYKsp2AxSCUhKtFp0A59C32TdaKAgLTCKfYAtMtfBLLSAlF0i6JQFELolAWqovgGy9wEolEssJVUXRC6LBVF0XQVFAUVX4CougAolBUSgA/wUotjCJUAvbyTaG/4IlYSgotWFRKCImFYNEYBWS/yDyVyA2M6GQyGZWHFlGqMg07M8ZBxmEp8VyE0BBjYtVbKi1A53nPKaTxWmnl1GSMdqvlmL1b6p0HgdHky5c0VNR4Vn5l/Uj9Rtb5nU5MeHM1ifwz0/H+P15b/8ebz/ACZ4p+e3qP1S/VDJqnk0fj8tQ6biz4n5LyGTU5Jzy5JTcvdvky59TPI3cm7+QcGHJnyxjGLbfR9rw+LnxTJHyPN5evJdoMSyZMijG7fR6nwPp+WXbl1UW65o1+mPALG1mzwuXtfse78T4meeacY/adccKyeI8U5uMFDbFfg9l4/QYNJjjtVy9xmk0ePTwSUfu9xupmsUeWMZDqM6jF8nI1es4f3A67V8umcDXarvkuBms1nf3HH1Opu25UhOt1UYRblI815XykpXDG+PcGUzzXlKUoY5O0eX1eocpOUpNh6nNubcjkavUXOk/Yza6c8g1WTdMRQVbubKaGtYotS2v8koprkupj0/pvWfZslyelx/crR4DxmZ4s6d8Nnt/H5lPEnfsErVQ7TYJZpParS7Ytr3H6fLLHCotq+whcm8eT7JU10z9D/oz5t+S8BjxZMillxfbL54PzzkjulZ7j9GvMy8Z6mWmyT24M0fn+48fzPH9uNev4nk+nb9HyXHIpuhuL78KkndoGcaPivsy6TKgaQUkwHaKoXDnspwsLcFaIEOLRT4HtJgONkCuSDK/ANABf4JZdEoCtxLK2sm1gEpcl2BTL5AMlgWXZQVksCyN8EDYMOzOpF7ihz55KoWphRmrKyKimXuTLQAEYdfgqgAophyVICmBRC6ZSAqSsqmHRGgFkCkgQLRaYDKT4EDLJYvcSyp/RPsqiJk3KwVKIXZTAqyEogEIQgEoqiyAVRCy+AFkDolAASwtoNMIlgz5LKkTr0f1xsXAclYEOB0aZ5fH/l2vshWjTjlxQqcaJB0aitFkF7w07RWRwDfQqLpjYuzUANUFDsklyWuCYJkhxYhfbI03fArIuQsHFraDJcWLi6l2NTsqle/RbQykU0EJkymnVhzXJIr2AWgkyOPIIUbBrklhJABJWBJUPoCcQmAjJ+43tCX2FGXsDA5Itki69h6SaBnEClyXQCTXuGgimUWygLSKki0y+0AC5L6RdUU+gLT4JfIKdcFx5YKNdFlLon+CoshEiUURWEnRRVMgfF2FETFjosC6JZLBsoKw07FhKVAGQqywKasGgwXwBW0FoMpxCwFBxBaLToBsWHGVMRF2wwNMJKxt8GOMmmOxysB1kKTLsCBRYK5YSQWI+RcojCqIpFclDpQ/ItxpkA0TaEuAqAGKColEAlEXBLLAtMlWUi0wKa5LuiMpoNDUrLAjwgkyCyFpKi2iAS0yiARtA0i6JQESRW1BFWADhyBKHI/gjSYGfaxkY0kFtLoC10QiVjEgAoFoa1QL4ATJFByQA1RbQrKTsg0F/ggO78F2QWQqygGIsXGVDE7KBboidkn2UuADTLAsm4Jgi0Du/BFLnopg0rL2gqVchKRdMRootsFjTEYN3wXJ8AEUT4KsopkBWTcCkWBdkk0UQCymi0WAsjYTQD7AtMtOwSXQBl0An+QlICVyXREyWBOiFBICUXtLSLKFtOyUMqy9owpZaCaopIIiVlkXBdCC00WUkWUVRCy6AAtKyUWk0NFbWSmMLoaE0RdDXHgDaNA0U1QVUyNWNShXIVESosJibOCtgyPYdcAI2Migx9fgm38ALinYai/YNQ/ArW6jFpMLyZZpJFh6OnJY4OUmkl7ng/1A/ULR+E0eTHhyxllqlTPLfqZ+p+DRwyaPRZLlVWmfAfOed1Pks8sufJJtv3Z7/jfEvd3r08HyPlzn859uz6w9Za7zuolPJlnsf8Aa2ePzXO5WSLlOXZ0PHeNya3PGKTUO26PtccTmZI+V11b+1g0GizarNGMItq+We48J4TDpts5Ldk/Jv8AD+LxYIxjCCs9b4jwksk45JxpFzHLSPCeIlnkpzi1H4PW4MENNiUMcUq7D02PHp4bIpKjLr9UoppMqB1Wp+mrvk4+v17lacv4Ea3WNbvus4ur1TlPsIbrNS3bs4ev1axJuUg/Ia7HjwyblTR43yGtyajLL7nt+CWrJpvlPIzzOSjLg4ufNtTbdk1ORQi+TkarUNur4/kxa7SYvXam7UWc6TbdhZJbroCwuHYpfbQckIhKnRoXKCYEphNFNBFY5NTtM9X6b1DnDZJ8nk2qZ1vAZ/p50myo9vjldIa3tEaaalVGiVNFRSyNjdFnyabVwz43U4STT/yJTotP3M98zqYsuXX6w9A+Vx+X8Bp9VGVuUFu56dHenGz4l+gXnXjc/E5ct87or8H3GLU42uj8/wCXx3jux97w9/fiMs4UInBm+aVCJxTObqxNUUPnAU40ANl2SiUBCUWVYwC1RQbpg0ANEosuhgGiOPBbLQC9rJQxoplQtoFp0G0U1wTFL5Im7DceCqCKdlW/kuiNcFiIptBxy0JdlO6A1Ryq+wlNMw3TGY8nIVrbTJwIjkDjNAGwaJvTJuQRCFbrLAFoGmGXSAXQLQ5xBAU00C7sfSZUo8lCeSubGuBNgQCZdklFoqmBZa5KXRa4Aj4ZRb5ZV8gQhZQEslkoqgLIT/BP8ASyWiqLoJQ0SSLBk/wS+ie3DxuxkOBWB26Gy6tHk8f+Y732ufIpOhkZX7UVOPPBsRGjE/wZ4hqTsuphsou7QeNgxdolUaDu+Si4P7aKfARCJWSrL6Ck5INcpFwdDXyhckAV8AvkkXyHXAQDVIoKSA9wJQLXIQL7Chrku6REuSSCopfgJ8i2FFgVOIFcjbBaAvG+A2hS4GQdl0oZRopMZLoVJBlbKKTLXJFQJdFV+SwI0Uy0FQQlp2FFcDK5JKNKylUugkDFhL4GpiELop8FMSyr/BErCozhil8hxkDRa4KYMtOwbJFgw1IqvyWmUUxL/I1cia/ISdAwz/IL5InZAYuiJBJWXQULjYuSocDONpgKi6YxOxTTQWPuwG0FB0ylyXQD4OxiQjE+UaIsCJUywnRF2AJA2rBa/IWKKcbCaKIpco/ktcBSQNEFrkuiRRYC5x/INjmrFzjXIFItAJ89BWBdksohFX2WuCky0RRp8F3xQMeiwIQhAIVZZT7Alk7Bb56LUuOgI7sm4vgm1MCt34LtAtcgybQ0OTS9wlJMzpuglKhqntp+4Mhe4jlY0STALbsoi4tOggCAwQJdlAxCWWlZHHjsGInYyIqPfQ6IiI+WSg6K2/koGiqDolADREi6KfAFPstMr3IwC3E3ANEVgFJ2ikQl0BGyrIyk7AtkRRaAllNlsoC0WuCrLQEfJVFojAFoFrnqxjRVALLT/JbXJVfgCXyHF2BtLSaAZX5LXAHNFbgHWRPkUnwFFlDooOkLjILcXRbVgNUHZHTGhYRZdDSh/wAFl/4JQTA3+A1yV/gtcEpi9pAiqIsSgqKLBUoqiy12EA4FbR3Be1AI2kobKNOuynEsFJWEkRIJJ2VKFLnoNR93wXSSbbqjzXrD1d47wWnlPLmj9RLhWa54vV/GerOZtdXzPltL4rSSz6nLGKiumz4D+pn6o5NbOem8fNqCtNpnl/1C/UHyHm9XkhHLJYk3VM+dZ88ppttt/wDk+x8b4X1n269vj/I+ZernPpp8hrMmpyPLmyObb9znu55Kjbv8lKM5ySXNnovT3g8uSUcuaFJO0j6OfjwXr9B4LxGTUSU5xqC/5PaeO0EYKOPDBf4HaHQttY8cP9j2PgfCwwQWXKrlXTQ1PsR4Hwu2Ky5l/ij0KSxwqKpIjksarpGHXalQjxIJqanUyjF80cPXa27W62L8jr2k0mcDV6q7lfJUO1eo3N2zkeQ12LCm91ujJ5LyEcUWnLl+1nmdZqpZ5OW50LYvM0Xkdfk1GV03tOdmy/TjbZWXLGFqzmazM5Ph8GK7TmQGr1O58GGcruyZHyxLTszrQuAJLnstspsmi06H4Z8VRnXIePiRdRqaKoiaolllRUo82Fgm8eSLj2mC2DdF1nHufB6j6mFSbt/ydhJuKPFendU4y2Sfuevx5XKCrqihtcE6QNlp2Edj0h5TJ4vz+l1kJVtyJS/KP1h4fV49Zo4Z8L3RlFNf5R+N4y+nkTj3Z+iP0R88/IeCWmnO8mB7ab7R835/j/J0+l8LyZ/y+lzEyQ19Cpuj5T6WAcbFSiNsp0wYzOLRRpcExf0/yWBQL4GuNAyX4GgP8lWE40DQotckIuCFEcfyUlyETgAWwWwmrBoIqyLsr3LAurK2kT5LsIFqiUi3yUwBlFMBoY2D7gLcStv+BjKYXQ1+Sm2gmiqBodz9y1MjiVtAbGQe4z8oJSCGthJibGRkAy+Cq/ILZW4A0WDGXBe4osioHcTcEwdJgShyXGRbYMKkqKGS5KoGFk9w2uSbQAb/AAQJrkpqgKstUwWRcAF/gvgEgBcAlWTcEouAZIrcSUiX0T287ie132aIO1RniNhKjyeP/Mei+zNoePnspclx+06M4k4r2QNBrlAsuKKEqaHqmjOlyOg6LAxOkU3ZW78EQZHHktrgFcBJ26ADlMGb/A2UeBVXLkAbfwNgwHFIkeGA1xsCUPgbCSaok0gpDjQqT5Ht80Kmr6C6CyEaaJQERdFdF2BCmEipACWnRRAUyLsuS3AQHQoMs8lTKQ/JD4M8k0wsGmEkLix0HwCpFFyQSXJJx4ssQv3I3aop8MgoGqYcGRkXBAxEkgYsPhougEqLIy6GiiFpEoUCWuPcqihA1cBJ2L3FxY0MJf4KUrCoCLgKyiIBsFxYW212BB+w2IAbSmhtFOJQpwTBcaYz3LasAEwr4BlHnspcOgGwY2MhEHykNTVdgPUrYSfIqLDi+QG1wU0wocotpUFLaKaGFURS6C2hUWQLaKGMGSAqIUo8AJ8hxYCJwp8A0zTKKYuUeQpaIE4lJA1e38kotFoipHoshPYghCrJYFlUXZEALX4JTDK/wABakW1bJtAvspxv2L6RE2TFgXCgHFjrsvahgRTKtjnBguNDAtuiyONk/wABdQhCA1VF/wCC+AWwo4li4y/Ie4C0gk6BTCEZFv8AwRz/AACVIoLcEnYlvnsKLGhllNe4Nl7uKAjRRbKAhCNFcgWwGwrBasCJkXZaj+S6AiLZVFgUyrCBaAlloraEgIi+yi0BKLXwR90WlyUC4lKI3aSkMCqon+BjXJKGBTKobtRTjyMAJcESC2k2jBE6L3MraU7sBqfCIpC02GiBiCSAg+eQ7AsqiWWWC6Loha5FFEoKi6/BANFWwqJQFEI+Cf4Au65CUr9gP8BRCUZajZErDjGiwUoA5XHFBzk6S9yazVYNFhllzzUYx+T4l+q36pQxY56Px+SmuG0zr4vF15LkcvL5Z45+vUfqL+oOj8TpZ4cGZfUrpM/Nfqv1PrvM6uebPmm1bpWc/wAt5bUeT1Es2bNKbb92czI7Z9z4/wAbnxT/AOvifI+T15b/APBRlLLPbG2xc8GWeZYoJt/wN0MM2bN9PDG5fKPZ+F8KtPBZM33ZH3x0eyenktYPT/gFCs2ohz8Hs/G+PllcY44/aN8V43LqciSi6+T2Gg0GLSwSXZWS/FeNxaeKlOP3nQyZ1jVNi8mRR5uzm63VK3yZQ7VavvmkcDyWvTbipCtfru42cHVajtt0akNM1mqcm3ZwPL+R+lFwi7l/Iny/k6/04S5+Tz+oyzyT3SlZnqt88aPU555ZuU3Zh1GVRTQyMoym4tiNXp8mRtxi9q9zna7TmSOZrM7bpGXc32O1GKSk7Rn56JpiNWVSSLVlPkiky7KaGOC+QGqYNUuC0+Sin2EacbtB9CcMh9lgFg2/gY+SqRrGabocrx5ou65Pb+PzrJhi0+jwUeJHpvT2ouGxs0j0idvsYlXuIxO2hwTFu7Pa/pF52Xi/VEMWSe3DmSVfk8WqY3S5nhzxyRdShJNP45OPn4+3F5dfF39OtfsfT5I5cSlF2q4ZWXo83+nPlsflvTumzQnue3bJ/ldnp2kz8/ebLj7/AD1OpsZ2VYyS5F0F0W78BKmL5BjJ3yRDpQXsDLGXGYbkmBmlEBxSNMor2YiaouBRCEKJ/kqwtraK2tMCEKfBLAm3kprguy0wyXtJTGOiqAWU3zQySpANFAsjRfuUyCmU0FRTQAslE9yFEopqyyEAyiUkGSgBaLRTZaYBWSyiAErZfINtcBJ8cgVTZTtDItEkk/coXFhbitpTiwC3E3A7X+SmnYBORakhTspX2Cn8FSQCk6L3cBFNEojZLAhCFlANF7QuCrIAfAEmMasGUSdeie3Aii+UTA97pjJxaR5PHP8AmO99ixTr2HP7uTJHgdim+jpKhiBnfsFRODVIBN2uR0WIlww03RmB8XbGJKrM+OXJoi/tNJgZOkVCVSXBbVoDhMI0RdoTkW2VhQfsTLzECk7JJcAx4YapgAm0xu64i5pF45cdADksqPIc+UL/AGuwq5JUAxl2hcuAqpIoJMqXIFNkXJTZEwLZRfZKCIg4SAoq2gjTF3EXkhzZWKfyOlUkFZa5Cj0FOFAw6AbBhvlClwHF8FiBkkmB7jJfItrnsVRdguPJafsGkmQwCVBWFtBkgYll2CQGDiE0ApUFuBiqBaoZaBkgYBchrgBBJ2DBxGLkUnQcZFgMspFiotOhkZC0ElQgbuLTsWEuCgmgaDXJbXAC3H3BlG0Moi5ZBn5UhkJc8hTgmKaadDRojIYmZYNpjYyGq1QmGnZmUqQcJ2NU8gtS5DTsgspksjYFNgthFNACyIuiNATc6InZREBb6Fvsa0BKIAplgtcl3yFEmX2ikiyVVUQKypfJAJaIlwWBCEIBCF+wNgX2QpMvgaqkuQtxQLQDN1gvkEuxougKCsuyBT4AsbKItqgJYMiyuwuhjaGLkqkFFA1a4GL+QKLXAiDKl0SyNl0Jl+4ZDsCfZcHRA1lV+SJ8Esoq+S0+QZA3TAeU1YEJNh2AMk0gbYzsqS4AqLvgsqKplgQqyNA9AGiApl2AdFNEUmRuwKLRRaAur5Dj0DFcBLgsFt8l0CGiibSNFoKgFuINDWitoNLr8FqKoOiUAG0Fw5Glr+CDNTTDXQ2UfwDtAEJWVtYaVIghadkIuACTsKItcFxbAaXX5BTsuwLolEsKgBasvai6LS5LhodgSjQxRsPau2+PkYhcY/Jz/PeZ0nhtJLPqMii0uFZyPWnq/QeF08v9ZfVSdK/c/NH6ifqDrvL6nJijll9O37s9fx/ideW7fTyef5XPj/J7eo/VH9T82vyZNJpMjWPm2mfGNXrs2pzTlklKSbvlg5czy25Ntv3szpU38H3vH4ufHMkfG8vl68l2mqfFJGzx+hza3KoY19r9x/h/ET1sk5xksb90e78P4vHhwxxYYxVdv5OmOGxh8R4jBoYKo3kfbPU+G8dPU5E3FqI/xviHKSlkVnpsGOGDEowSRcZo9NpcelxKMUroDLlUE3fIvUahr3OZqtUo25SAfqdTtTk3R5/yGtcm6bRWu1tt02cXWalRhKUpUMZFq9QknKT4PMeY8mrcISA8r5KU24QlwcTLNO3J2S9OnPCZcu6TlIx59TXC5B1OVN0u30kdb0z6fz6rJHU6mDUL4TOPXWO05V6b8Jn12ojqMyccK5PX6rxWl/pljx40nXfybcGLHpsKxY4pKq4Bm9zXPRwvV1rHz7z/AIx4JNxj0eayQakz6p5nSwzaaX23Kj535TTyxZJfbXJZ0OXLhAWHN8i7OkrKpMBoOwZcjTAopl1RTKJFtSNOGTkuTKOwyosD2yrL4KLKzVN82dDxWp+nmV+7Oe+y8brIq9jftl9D0eSM8UZJ3waTheB1KlhUW+TtQlyFH0U3zwSX3FRVMmJK+u/oJ5qWHVS8TlyJY290E370fdsb3QT+T8j+kvIy8X5zTaxSpQmr/KP1R4HXQ1vjsGfG7jKCdnxvmcfTvY+x8PyfbjG+URI+VCpKjyPYGhUkOoGSRkJTaC3slAtUA2MySpiVwEpWaFONFLsNuwHaYDoxRcsaaAjP+BkZJjAmWMU40zY6YnKlyMGdkSJItKwyllbldFtcAuNcjAXZTXBSdBJ88gA4+4NOx3BTSYCihko8AyjwUA+SUXtJRADIHtKaLQJH0W1RTIAbKsJxBaGC1JotS/ANFoou+S7sEuwLTaL38g2QaGxmmHFpma6YUZsaNG1NgyhyVGfyMU0+AFSjwL2s0SprgCgFUyubHUBJUyoU7slhUTajIqybibf5JRRdksGyWAVgyZT4BkyX0RwcVwdo1cSj2Z4jsLpUzzcf5jt17C4USHA6SvoTNGsD1KyLsVhY2V1waElFtg20EmRqyYBT5sfjnZndoPE6fI0aXymKl2NjygXHkqYqDY1PgBINLgICS9yRDSBkgBfJI8FO0y1fuAyrQvJEZCToKUUwrOuGDNWNnD4AiuaYXSnaCirCnj/kpJoJqnFEUQkRgUoovaiclhAvgFoOSspxABcMbCXyLa5IFaa3ITJNMLFL8hyScQhceewhfKYcaaC4v2AlwGC1YtC2+RuN2LkqZIuhKrTYM/wBGVoJdlAOyrGSSAogoll0SgIp80GnYqubGRAqgVaG7UVQEXIUWCk0WnQQ6JYEZB2DFrsKwSWiwwe4ilYpsilQ0xoiw07M8ZjISGmG0VtQO9/gZDkiKSBlBMaygpEo0RMdJWhM4hRbgoyoRbTCTAfGdsbGRljJ2MhN3yBosuPYpS/IaYDGkUROyAWkRlXRfYAyBXYckLaAYmXSYuMg4yChlD4AcTQqoGSTClR6I2HsBkiCIpv2ImRsguKYW0WmwoyfuBbRTC4qwWBfsU1RdlPkAbIRoqyVYMgG/wDgvcXRC6A3MOLsgp8FBNWC+AKcmynyQnAAyVADHTAaAqw4S+RTVEsDRuRafJnjJsbFgMZVsidl0AuYO7mg59MT07A0R6CSBxO0GXRTQtrkY+uAdrAqPAS5ZSi7CSoC1wSyKyUwIQuigIC0HRKACi0gqKArplkotKwKJdcBbStoBRYQKCXJQcFwXRUeOAygVwMj0DVhR4JoKkU1yEi0ioVKPuUkNasraAp3ZXI7YvyDKNdBQ9oJJUVQS6IJtB2DE+CECtpe1B0VQC6LSoOgtoAJNFhUVTAiY1cikmhkbCUVBxREr/kDUajDpsLzZsihGPbZqJpzlHHHfNpRXufOf1J/ULS+I0k8OmyJ5eUeb/VP9T8OCM9BoM1Si2m0fA/LeZ1nl9TOeSU5Q3ctn0/jfCvX/Xc/Hz/kfNk/54afWPq3XeX1WTJkzSpvqzyU573cm2/k0a7HFSv3MsYynLbFNyfSR9nnmcz8fI66tu0a5dRZ3fDeDzZpxy5VWLv+R/p3wE7Wo1cVXaR7DS4JZJLDij+Ekuiueg0WmUYRx4oJe1JHqfBeIlFfVz3XaRo8H4ZYIxnmVvs7s1FQpUqJUKjGOOP2pIRmzRinyDqc6jwnZyNZqkrbdE1DNZqoxt2cHXaq5P7gdZqt03zwcfyGsjig22jW5AWt1axpuT47PMeV8m80nGD+0V5HyE9Rkai6RzMk0uWzne3Xjj+1eXKuzDqM7fEeX8DZz3vbFbvhI9B6a9OznkjqtXGorlJnLryY7SE+lvT89TOOp1cGo9pM9uo49Pj+njSSSpJFLZigoQ4SESkn0cOu9bkScuaKT5JVsjijOqmRJxPH+p9Ht3SS7PYV+Tn+a0sc+llxbSLKlj5VqYVNmdr5Ov5XB9LLK1VHKnTZuVjANF1wEiWblQt9lUHJIBsoplwdMopcOyypjTF2GKxS45GmpdTFPskfkp3ZaZZWa6/gM+3Mou+T12nmpRVHgdHN48ymmex8RqFkxLqzWjqPokUS1XIS4GpgsTX1En0fff0U87/WeJ/opyueL7V/B8BXHJ6/9MPMT8V6hwJzccWeW2R5Pl+Od8a9XxPJ/wCPt+nu1wBN0J0Gf6unjkTtNew2as+M+yqym7KosyqinFMLggCnGgapjnyU4pl0AR0ySQLtMouuCRbRLKfBdDN/8C5uyrZG7IFt8hxaFyRceGEsOaTQLgmi4PkYqZUZ5Roqh0o2wXDggWWmXtdgu0AXBToFtkTZRGiUWmX2AEl8AjaQM0AqXJEgnEiQAtFNBMiACgaY3gF0NAUSg/YoAa4KQYLXJBVAvhjHHgCS9wB3OwlNgUSgGqbb7GKb/AhIm6mXRp3AS5YtTsONMaVKL2olFjUVRQx8IB9jQO1fkChhKGhT5BkhhUiW/iz24KVBdFBKmeXj0632uMySKSotmtEjwaopOBjcmmaMM7pGpUSSaYyH7WTLVFY38lUMkLtpmmUU42IlFWTDT8ErqxjqzNjdGqFNFSqS5DXKBaphJhFK0y2X7WU+gBqyOPAUey5dALgNsS1QUJcgFJC3F2O4aKooGk0BKA1Lnkt8kUjYUojp8C7pgxW1EcUXdlpoGBUCbeBkeSPgGESgLaNDSYE4pABj4HQ5jyKQcGJTFzSFoa+hbVdEVa+C2vcGL5GXwAmaAaofJCpRAqEmOh0IXA3G2UMasGSoMGSAAnBHaBpgEHFAR5GLgCwQgeQDSsGaoJOiN32AMWNTFVXRbbQDdwO4CyE0W2U3wVyTkaCixsZCUqGRKHJjMcqaER6GRA02miuBcXwFEAipRstWHFAZp4/gpI1OImcaYC6LdpkXZb5AuDNEOTN0MhKgNC4LsUp17kcwGMtMUpBpv2AZ7ANB+xVBSmqInQc0gH2RRqQcWJsJSGhzaFZOybim7GhbKsZQEkBS4JYDbJbIGqVolilIm4aYdZLE7i9zGmGgy4KTZfaJVA7sui6I+AKDgLstSoBouVhKVltJgKboGw5RFNNAFZGwaZTdAW+SnFE3BIAEqDjZC7JFwUWMTsVFjIlMDk6YpLkdLsGkDB41SDXIMAorkItLkKiJFqNssAc2FQe3ii4xAXRdDdnBNoGeRIjMkAEuQLqyUWnQaVgLSI42NUSKICthFGhriTaAuif7DGgVYA0FFBJcF0BEECEi7+C1ZEyiUQGpBroSuA4yZQwtAJuw10VEoFqwi6AU48lpDNpNpMXSyrCa5ZVATcwkuAKYaZBdEIXQNUGo2SMUxkFYNL2hKKQ1QT90ea9aeqdB4DSylkyReXbaV9Gueb1cjHfc4m10PO+X0nh9JLPqMkVSbSs+Afqh+qWbWfU0eik4wTa4Z5P9Rv1A13mtXlx4s0ljT4SfsfNs2qy5JylK3b7PsfE+FOb9u3xvk/Mvc+vPpr8nr82pzyyTm5Sbttl6bycsWmlp9kafcvc5spOT5Y3RaLNqsyx4YuVvmkfW/HzpTpb9Xk2YouTfwep9P+EjporNnSlkfNP2NXg/EYtDjUpRTy1bb9j0fjdBk1eRRhFpX2RLSdDp56jIoY42v/B7DwXi46ZLJlgnI0+L8Xj0mO9q3UbG7jw6ogLNNJcUjBqtSkn9xWt1UUnXS4OFrtaldMuJp2t1sYppSODq9Xu7ditVnTk+WzjeS18MK/d93si/kPbR5LXQwQuTSfweU8prp58nEqX4E6/V5dTkbk/fgyZZ1H24OffTrxx/7TJkjHlsxTyyyTUMabcnSAy5JZ8ix4+W30j1/pb088ajqtTG5dpM4dX8dZA+lfTsuNVq/wDCPWScYwUIqoouUowioxSS+BMpKT9zz39biSlbBS+C6S5KTRMVfQLkVOYrfyF06ypLdFpsXuLUio8b6q0W2UnFdnkJ49s2mfUfM6dZ8LaSuj575XA8WaXHualZrnuCoVKLHoqS4NSpWf25BoZMCjcqBogT4QL5KLj2jTHozRqx8JGog1RT7JRKNRmom0eg9N6qpKEmjzxr8dl+lqINfJUfQYSTjYUXZi0Gb6mFS/Bri1ZcTTA9Plli1EJpu4tNV7AIj46F52ZTcux+mv0y8zDyfp/BPfcoxSl/J7B8nwD9EvNvS+SehyzioTX2pv3Pv2L74KXs/g+D8jx/+Pux934/k+/EoHZLDmq6Qt8HDHcNl7/4BAk6IG7/AOC9wmyWDDGynyCXZdEopltgt8DTEK5JZLY0xVWVtpjE+SmigUwoydlMpF1MNvkli1ZdgwToVMNtgT5RELbImC0y4LkugrZakyUU1QBJ/JfArcy9wBT9gStxLAjQEg7KaTKAIE0Uk6M4IUQhRCEIxRdgyRLZGQAQKkU0BXsA1bGUVSAXymMhOkTaiba5AZGVh8CVwXuYQ1sF2UpBWgBJZYtgirKlYVFtWS+l/rgUyounTG8ANJs83E/5db7MTvoqSBi66GLns1gTJB45NDJY7VoU7QDnNyXJVuysStcly4ZrQ+DtULmuSscqaGupFQtD8MmqM8rTDjJroFa+GhbdSJjla5BmEM3faWuRcX8jYsLgXaLi23yFKKaBSpgxJpULfA3sVkXHAMFGQaYhWg4v5Bhlksr+C64AqXIqaGXRUqYUpFkZCC1JotuwH2RNgHYMywZdloW+woOuCmuSumRcaO0DKIMJOhqpoe0JqmFF+xMip8C4v5Adw0DJFxkRsLhLjyHDgtplIGGJlsWHF2hpiONlbX8DEg1HjopjOkkWHOLXQBNRadlgoONMaK5IFx8gjVxbdgyKLXIMVQS5JRaVEMSmWElZKQQNIOKBCXBQaDj2Agk6ZQ1BxFx5Y1dAHENAR6D9gLAnBNBWSwM041ygEzRNWZ5R2vgCNl3wCr9wkTRW9oJSF5FwDFtPkarQmNhKjPGXAW8aNKl8FuTERlY0C22yiEIoZFJhtFUkBI9Fi7aCiwCBl2E+gJPkAZJAMN8gTAByK3AyKXRFHuYUZCyJsDSmqRLEKVBKV+4DrKYO4uwIVQVEoCRC3MGJbQFtplNJ9FUwogBtAlBmhBKNgYtjT5CVmqWG1YqWNgKK5GqFdkceAulpsZFsHaHjiDUdsJLgLag4xQNLVjIovavYKKCLjENLkHdT9i45Y32igqIi5Thtty4Odr/I4tPF3OKr8jS/nt0d8Vw2UskW+GfP/M+ttLpW4qVy/DOd4/11HJkp3tf5Nzx9ZrnfNxP6+pNJrsXKKPL+P9T6TLX+pz8M7em8lhzRVSTszZY1O+b6bNoUeBUM8ZPsdw6qiNL/AICiXFcF0BVWRostABtsrYORfsU1npkoZJAsYKotIiZaAqiUWRdgVRF2FRKVgWg42wV0HjEKKi10ESiohCFpWAEog7RrRe1ECaRNocokoYAphUWlYxRsIGMRiqMdzfC7bAz5sWnxvJkajFe7Z8j/AFU/VDSaDHPRaPOt/wAxZ08Xh68nWRz8vl58c2vSfqJ6+0HgtJOGLNF5Un0z8w+tPWGs85rck3lk4yfz7HK9See1Xldbly5cspW/dnJ0uKWpmowR93wfE58U/wDr4vn+T15vy+l4cU9RmpN8sd5HSR0uNJyTb7NGRw8eqjJTm1z+BnjfH6jymZZciaxL/k9U15KweJ8XqNfnUccGop8tnuPE+Mw6DDtilvrljtFpYabDHHiSjxyd/wAJ4mWqn9XNFxxrq/c256R4bxuTWZE3Gop8s9podNg00EoRXCA0unx4cahjSSGzkoLn2Adnyrjikc7WarYqTpC9VqaTbfBwfIa6TdKXAkLR6/WcON8WcXVZ7lw7F6vUNyty4OH5TykcVwjzJ+5bcSTab5byMcEWk/uZ5fVarJmm25WTV5p5Z7m3Riz5FBcGL0788f8AseXIoq3yYp5J55rFj5nJ0qRWOeXU5Vixx3Sk6PaemvT8dI46jUJPJ7J+xx67dZCvSvp5YK1Opim+0meryTiklBUgZVFUhE52zz26uLlK2UqAkym2iVRZHwK3MuTsEirBaLKl0TBCJk9iIsFtXw+qPH+p9FJTlOKSTPXyZz/MYFnwO1zRrGa+bzW1tUJcrOj5LTyxZHxxZgrkqUtoW0OkvgW1ybiFyuyqGNIW7T5NCvcPG+QH2SLplRqXRYvFJvhjJcdGmVMrG6mnZGyRp9moler8Bq92BQbO7jdo8b4TMseaKfTPYaeSlBNG0xoiy5MFIjkEb/CavLovJafUxbX0pqTr4s/VPpHyMfI+JwaiLTU4Js/JUZUuPg+4/oP51Z9A/G5JXLHxFt+x4PneLZ9o+h8Ly5fpX1ycbESRqS3Qu+RU40fIx9UjaBKI6VoppGTGfkKgqBphUfQNhPoFIEQqw6QMl7A1VkBaaZdg0SfJdoCyWXUHwUuAU+QrKLsnBTZQBcMqUVRS4LTYQtxJFUxtWRxQQC5Zco8EotMuhEogj5xVCmuSASXQSiVKJQNsiZHFg0wGJl0qFq0EpUNFyXJTQSkmXwwEuycjdqKcUKFpEYTXPBVEgoqi2QtFUSiy6IBov2ouimEqqJRZLAEgdIqkBVsohVgWRtohUhfSy/rhxbZKZWF8jnFI8vH+Y7dT9DSLTohVo3qNEJJqhOVJdEg2i8jTFsA43TDkrFXQzG74GgHcXwPxSdAzhaboqP28EgOatMFOuw4uwMySXA0Nxu3Yyk0ZcWRrizTjlaLorlMOMqZToB9l0PU/YuQiL55GqVoaKcmmXwymilwURxKsZdqgHFX0BIypjbTRmlaYcMnsAUinZdpkoAa+QJOmNasVOPJKIyiEAKLZbSBRduxqo0gJLkakmRpfBFLiqGwfAt9lxZYg8iTXAhxadj7KlG0AlNh2U40SmRRexVE5CXQABRZGgemA6MjRjVrsyRNGJiUHON9IRKFGmPIMoi/qM1ESoOUGiqAGJdFpIugpXJa4CaKoA0rL2lRYVgToqySaAsIYuwqAg7aGrlAxF2ElyUuw0kVFx4Y1NUKLuhoapUFu4EbiKQ0P3E3C0y2ygm7FzVl2yDQqVoq2Mmk0KlwZVbdi32FZQ1UTaJuKaKZA3FJ2aYS4MUXTH4pWJRpKYKlwTcUEmX2LbZcWBJJWU+A3TBaAiboqRZTAC2U+ey2uSUAqcQKY+SAcfwMNLLCpAvsioRNkIAakXGYlloDQpBCIyDjMBiDdMXF2FYBUUlRaZdgWuA4sAJOgGrlclOCfsSLLtgLljYDxuzUueyOK+BgyOHJajXRocAdgwLig18BUkueTLqtVDBByk0qGGnykl+TNqNdixR++W3k8x5v1Vi01qEk2fPPVHrLPtnKOSl/Jvnx3px78/PL6R5n1Xo9HGT+om1+Tyc/1M0eHU7MmRRjfZ8O9SerdVnySisrSPIajyGo1E90skv5Z6uPjc/15OvldW/j9Zaj9Q9Bk0yeDIpNr2Z5jynntTr25Kckn8Hw3055DPDNGDyNxPp/hNQsmn+/njg3Pj8z0x18jrr2z+XWST3SbdivE5Wpbb9zoeQcZY2uGzh4ZSxan7XXJ0+uRx16nHnyQdwm0b9J5nWaeScMsv4s5Omlvin+DQoX+CfWVZ3Y9j431hOCUc138nq/E+osGpaW9WfIMuWOO3aMmm9QS0+tisUm6Zx78OzY78fIvPt+ktJljmgmvcc403Z5H0J5V6zSQnk4dI9Xn1EIq7XXyeS/j6E6lkoiGGfkMUe5L/cPHrMc+mTWpY2JhKmhMJqST6Gq0VBbVQuUORqZbSKM7jRKHSinzQLQq6BIlBUSiASMtgvsC02Mg6FFxYK0puiWBCV9hlRLLTAZdsArCixZE3YDWkyqLiGo3y3SCAjFmfynkNL43Sy1GoyxhFL3M/qHz2g8Hop6jVZYqSXEbPzL+qn6na3y+pyaXS5HHF+GenwfG68tebz/J58U/+vS/qx+q/wBZZND4+Tpe8WfB/I63Lrc0s2ee6UvliNRly6nO5NuTfbNWi0cYSU9S1FJWff8AF4efDzOZHw/J5uvJdodHpZOO+X7X8mnWarBhxLFpFbqvyBqc8ptYNPFuPtwdf0/4FJ/1Wsjb7UX8nbHK1n9OeHzarL/U6qL2dpP3PX4cMIRjDHBJLjbFExRk6x4opV7I9T6c8RGOP6ueNyl7MYzdY/C+IlmmsmVVH4Z6rBp4YscYw9ukG8UYxjGKUaFajPHCqXLIi8kowlbVHO1uqVNuXAvX6lqLlJ9nC1euT4sv1QXkNbubjGRxNXqVynILU54K5OVHmPMeTjJvHidP5F/FnO03yvklH7Ie5wcuSU25SAyTlKVuVmbUahQi+eTj11r0c8YLNlSi0c9LLq88cWJOTbp0FiWfV51hwxc2/hHvfTXgMXj8Ky5Y3lat2cOu8bwv034LFocUcmaO7I1av2PQOVIGUkuPYRPJapM5261JgsmTnsX2+wbvvkjfBNii/wAgtslsoguyiEAhTLJVgUWipIkSiMCcdyr2Ywp3XBrWa8d6n0bhbS4PLyg02fSPMaT+o07pcnhPIYpYsklVUxqMEqSFPkKbdsGvg1KiqBnXuE0DJfJqBUuyFtKiioPE+TR2jLBqzTDlI3EsUyUW+yjUZpumntyRd9M9n4fULLiXPJ4ePZ3fT2qUJKDfJtHrk2XSF4Jbo2xoMSj0/wCnXl/+k+odNm+o4QeRRkv5PL2M083HJGSdNO0Y75nfNjXHV56lj9jeL1MdTpoZItNSV2aZo8F+knm4+T9P4luucPtkvye85Pz/AHPrbK/QcX7c7C5IXIZKwWkcmw0DKKGUC0AqSKS5GSQO0uCUgWlYdMF9EQEkDQZaSrouBbXBQykC0JAJZGUyiXRFIp9AgMsiYF0RSAbZaYrc2WmEwcuVwBbTLuglTBgU7KcUE18E67CKUURoLglF0BssGWOhtEY0ZpRaAlaZqaTBljT6IM6CjJpBSxsHa12Be5l7vkBonQB8MlIC2WpMCSRSRe4oCUQhAKsjsnuWEDyXTLLBiimE+igAZTDaKpFFEki6KkS+ie3nsXDHJt9icY6PR5fH/l6OvaWC2y5yp9EaT6NMjh0W0TH0G0xgVSLjw0U3UqZdoDRF3GgJxJiYcumMARdMKSUou0LkFCXyAmS2y4G45v5KyRTTaQCe1ga4u0SS4sXjmhzVrgoVfIyL+AGuS12UNXJGiLhEtFETaDTsW6JCVPkaKy8LhCkaaUlwBLE/YCoBsWk0w74GiXRKUgJSAjnSfZLTDJQ+AGqDjmi+LLkr5QClYVFpURjFXEtgoOmyKXJKyByiDQFxYyPVC0uA4sCThxaQpqjRdoCcLAVSfJZJJx/gqwLoqgrLAFcBwlRRKA0Y5Bt30Z4yG45oC3ECSocLyJAJsllyQMWAbSZKRLJYFdIG38l2igKbbBfBG6ZT5IDhLk0RlaMi4Gwm/kDQui9zXuBCVoknwVDVJMl2ITafYyLBgmSPZTZSbBhqZNwvc/kllMM3F3wL7CVgE7BkvktMj5RFKZC5IoYKI0RlomAUg4uimQB0ZWiN88ClKg0y6GotAJhJgGrJTLj0WBSSrkpxQRAAcQaGlOKoBdFOPBck/YifHICpquhTu+jTJJroHZ+BYaUkShkoC5Joi6pxKdoZGmuQnDcuEDWdSLjMrLjlGxStPkDXjlYxSM0JDYtgOiFF2DjaDigDjTDSXwLSrsbDoYLS4LirCgg6QwCkw4olEbS9yi6QnUZYY4u2her1cMUXuklweJ9Ueo1ihKGKav8AAk38jPfc4m139d5vT4VLdkV/yeK9Seo3lUoYp8P4PK+Q8rn1Em3J02YvquS5PR4/Fnt4fJ8nfQ9TlyZZuc22mcby/jv6nG9j7OxFRdNsDUTjBd/4PRzMeXrrXyzzPp/NCUm17mLQ+FnN7djPpesxx1FqSVGbHpsODmEUjtLHN5zx/gpYpRklR6nRP+mwJOXKFTz39sEM0+lzZ3btIaLlmnlyfbbFZNJNZVJo6+n0cMNOlY3K8adza4KaHQ/Zi5XsVrtdjwQttI5+u8njxxaxs8z5jW5s8ZKL9iYa3a7zD1OpWHE+3VI9T6U9K6nVThmy45U3fR809LaqGm89inrKcN6uz9Ez9Q+L0vp36mlnFf6fz7nLzd2TI7+Djnr9rTDzHjfTmj+m8ieSKraeW8p651mrzP8Ap57IeyXJ8c9SeqdTrPPTX1JbHOuz2fpuEc+JTb9jjz4vza3357v15d7U+pPKQX1FndHT8F6v1X1F9XI2jzXmYpaZxiczw2ap7b5sXxRieXqf1968D6mw6iEVKSv+T1el1WPNFNSR+f8AT6rJgcckJU0es9OerZ45rHmlaOXXi/8AT0+P5U9dPry/ku/k4fiPNYNViTU7b9jsQnGcU0znmPZzZ1NhtkoDle4Sn+SWriNFOIxcqy6IESiA0aZRTVi3BWF0tJE2/CCpItLgIqPAxMCi49lgZSKotdFlFUy1EKKsubjCDnNqMUrtsIpUu2uPg8n679ceO9O6SSllhLLT4T9zzn6mfqXpfEYcul0mSMsldpn5q9U+pNV5jWzy5skpJttJs9/xvhXv/rr0+f8AK+ZOP+efbtfqD688j5zW5W88liulyeHUcmoybUnKTXLJHFLLPhWPx5cmgy7002lR9njiczI+P13ertM0GLHiySeauOEn8jtVnza/IsWDBFVxwYtHh1Xk9U5YoOScua6R7fw3jcPjsSlxLN7yfSOslYvQPC+JxaSEM+dKWRrlP2OxGD1GVQxJ0/wFpsE9TJQgrs9V4XxcdLHdKKcvmi+k1XgfFYtPD6mSpTfyjtwaj8AwhSbrkzarOo2lwyaGanP9ODqVtnJ1GqjG5TZWr1SjF20ee8hqnNvn3EQ7X63e393HscbVaiKtydJAavURxx3ZJKvg8z5byEszcYNqKLesWc6b5fXucnjg6RxJu5fguc21bdmTUZ1FNWc+utd+OcTNnUXSZmw4cut1ChijJ2/ZFaTT5tdqVDHFuz6D6f8ADYvH4VKcVLI1d/Bw66x0n6H034PH4/FHNOCeRrlnayTtPmhcpv54E5J8dnCriZZ30JRbfFFXRFWRv5KshMFtoHdyUyl2UMTsgKdF2wLIRFoCewLdBMoCk7LIWi6zQTjcWqPGep9E4Tc4x7Pb1wczzemjnwu1bosHzKcGpuyG3yeCWLNL+TE+yoCboXJtsZkVsU07OkRAH2G+gJJ9lRBuOT45EoPG/uNSlPIiLohuVhDT4/K8WojK65MxI/uNSj33jM31cKd3ZvSa7POemtTcVCTuuD0cZbol0UyR7QW0C6l0QfTv0S8vLR+aejlkrHld0/k/Q2FrJjUkz8d+G1s9D5DBq4zcXB3x8H6s9GeSj5Hw2n1EJKX1I2fJ+dx9ep1H1vheTecdeURdI0SEyR8+x7gNAlyZKIBolFlmlA0C48DX0DTMpSGmiJj2k/YBxS9jSAKl0W7RT6EAlNcFkfIAtAtcDapWC+gF0yqGUVQC02mHFl7QeUARadA2UEpil+S5c0Kbom8IYnRakK3FqQDUymLUg00BZTdF2qAkME30C2mBJOyKwDST9iOC+AVfsw1dAKlEGmPcbBlAYE0y1Ye1lOIwUn8lgU7LtoC6KdhJ8EpPmwBslkolASy0CS2KCoGTom4ptMupirZLvshTRnq/ixwsaQ6CpcsUlXQUW2efx/5d77XNJ9IqN0WXFFZXB0Nv7bFINdFgVk7sDcNmuBLSvhEIfifKNFpox4pU6NcKcSyhU+yKuwpwb5QHXBCGJqgMsPeiJ0x23dEHpng0masclRmyRp2XjnTpj0e2maFO0x0XuiDNUawXCVqmU38FR7J7kF2wcstvIxKxOqT28CgsWZdWa8crRxMcprJ2zp6aTaVklDZx5Yrm+TS0JklZoKy/t6OZqJZIv7Uzr7U1yKnp1L2RLNXXNwzybvu4OrppOUeRP9PUuh8I7VxwIWmbU02KkqGJuuxeTs1SBQyLfyBHoIyoygdxaYEfZC0RgFB8BC4yCUuQJOKcejPKMk+zUBkjaARGXtYxMXKNMKLIDiW0VEtsopBxBZIyA0xkSQqM0MUk+wFZBQ+aTEyQFxkSwAhohGyWQgCTJFotxFytMBlr4ImgE7I+gNGN2GZ4SafY+MrQFPgKLBfZZQaZLBXZaAJNAt8lsD3AbCQy+DOmxkWwDJdFWUAfDKcb6KToYnwAlxZaGSFsCEopBjANBR7IWiYGR6LoBSrthqXBRabXuFF8cgNkTAauQkkKTDi2/cAmiEqy6ACUbF7B1c0XtXwBna9i4/A2UQVHkAZIXKBo2k2DBk2MZBtIZKBSiTBWSKkujNPF+DXEjivgYaxbKCVmqWL8AfSYXQQbRoxyFbA4pgOS3BpNA4ml2NuJRIBX+ROXJGHNpHJ8n5zTaSD3ZIpr8i03Pbs5c0YLmSOH5jz2DSQe7JFNfk8T6i9dYsalHFP2fTPm3qH1Zm1k2o5H/udePFenm8nyeeZ+Pf8AqL1hLNOUMWTj8M8ZrvKPLNynNttnmoavNmd7qv8AJU/6mTpHp58Uj53fm67dpatSffA6OphwtyTPPxw6yqt8j4aTUyS3TZ1+rlrsvVxXG5fyKyanG+ZSRzlocrf72GvHTfc2XDWjJrcVfbyITyah1FOmNweLip8uzr6fTwwxSSRdNYdJoNn3z5ZvhthGroDUZ8eK3KSRx9b5aCVQkhKa6Os10Ma4fJxdX5GeRNbjnanVZMrvc6v5M7l+TRps5uTe4TkaqvYm4FRlOVcjEczX4ZblPHw74obj1/lZ6d6VTybXx2d7ReN+qvvXB0FodHpo75NNomQlsfPdX4zPjf1px6d8nvPQur36fHjb/DOJ6m1mF4pQxLvgd6ClNZNrT7Rm8rr3fkMe7EzzWJywa1q+Gz1Oof8Ao030jyvkprHqIy47J9V16jC1LDF98EqSdx4M3isv1MEUvg11XY+proeJ81qtDlTjN0vaz6R6Y9VYtRGMM0kmfIpKna4G4ddLTSUozqS5OfXiljt4vLeH6K02fHqIpwknY5xpnzv9OvUD10I4pSdxatn0mEVKCkuTw2ZcfW46nU0uLa4sPcVKDsGqI1RNkBstcoIlIlFoNJWAKRVDKL2sqAig4wYcMZj835XR+H0c9Tq8sIqMW1Fvss/Utk/a0anPi0mCWXPOMIRV22fEv1c/VXHpceTQeOmnLmO6LPM/qv8Aqpn12TJpdFkUcVNJJnxTX6/Nq8jnkk5Sfyz7HxPgyT7dPlfK+bv/ADwb5zy+q8jnllz5nJt/Jk0OHLqMqjGL/ll6PTT1E6jG5I6ss2n0mm+moyx517n1cn8fLv7dTOtPocLi8qeW/YxaTT6ryWo+njjabu2uEN8X4vU+U1Lk3th7yZ7TQ6TDodPHFjilL+5pdiRNB4jQYvHaRY8Vbn+5/J1vH6TLrM1Ri9q7L8ZoMurmvsew9j4nRY9LGscUm+y6yniPG4dNiTr7vmjotqKotVGL/Bk1WoSf2jdQzNqNkaTpnH8hq6k7pga7V7FK2cHWavcnJyJhKLW6lycub+Dh67VRxJuUki9drY44uUpLjmjyfk9bLUTaTdWPTcmj8p5CeoyuKl9qMLyVF3yLk1FGTUZ0rRyuu8mC1Goq0mI0um1Gu1CxY4u2+WP8boM2vzVFNpvs+geD8Ti8dp02ovI+3XJy6uNYT4Hw2DxuJNrdkr9x08rrpl5Z0mZp5VZyvSxMs+aFt2DJ3Ihi1pbKI2ykNF3REyOq5ATGgyEu0QmiEtkLRREy0ynwDdgNbImhabCiBbLRRaDNEugM0N8dqCCj8mpR4j1JoXGUpJHlcqqTXwfT/OaWOXTNqPJ868pg+jklx7lSsEm7KCqy9vFm4hUgRkkrKaRpCpcFRfIUwDRjTB8BCMch66LGbEK9yyUaiOj4TU/S1Eb92e10eRZIJo+faeSjJP3s9j4PUqeBK+UawdoW+yKX5BGAk77PuX6EeoYZNH/0vJk+/D+1N+3wfC2q9z0X6eeXfifUumzN1CclGXJ5vl+P78PT8byfTuP1uqlFSFziJ8TqY6rRYssJJqSRqkfDr7bNKJKQySQEjIAgRC6BKCaKogop9BMoupgHGxcojn0AxoWo8lNUxiBkNFe1FUiPooor3LIQCFNJhIr3AXTJXyMJSAW1YLiOpFSSoJhLVFB1YLTCKsvdXbKaopgGplOYCINB3yFwxV0WpAMLT+RakXuEDo00XSFQl+QnIoKkDKIO8m8AGuQWuRvfJTXICqIM2lSS+CALJZdIqkBRKLIAtplDKK2/gAYklIvaBIl9Dk7SoxHUvgWnUqPNx/l3vtJRIkwlySSZvGVFxZQMXToauDm0L2hWVZKYW1UkzRhlwJl2FjYMbFTiZ8qp2NhLgrIrGIVHlmjG+DLe2Q6EuAtgskbRncakartCMoqGYZ1wNnzyZIumaYu4llXETplqmymRdhDY8EklNA+wUOgM0sC3Wh+JbUHIGxmBu7gB8spOyM0LSQSKh7lskEasqvktMjKBYM1YTKYqwCVIj6DSRUkZUu2XFlPguIDY9El0DbJKXAAy4BUnfZHIF9k0OhPnsZutGWxmOXyy6DyRtdCW3EfdisvuQSEg7RnU6YcZgNF07CjKwqXwXRWOQe4XHsIBu4GQNMun8gLkDufyFIUTAyIVi4kAbYuZEWAroJOySj7grgAwoyafDBTTRAHxdosTGVMNTtgMToK+AItNhFBroqSVFIKrQAdFqRGgHwA1SDi7M6b+RkG17iBxLouFNAy7APtASRE6CXICuUw1XuXJL4KaAuvyTouD4I1wAEuy4yZTRKAbF2GoiYOnyOTAgUXRT7KXYD4O0NgrRng6f4NEJcgU4clpcDY03VFOITS9v4AlD4HFVYUpLgsOUQaLgGUWDtHexNpArYFGI6MS9n4AXsK+ih8YhbPwTE1jliAca6NmVKJzddq8Gni5Skl/kel0eTIoK26MGv8AMafSRf1MsEeN9WeutHosU4/Wi5L4Z8j9RevM+rzSjDJKn1ydfH475PTj35Zy+s+ovXGLEpRxZF0+Uz5j6k9X5c8pOWb7fbk8jm8zPMm5zl/ueb8jrpZcjSl0/k9nPg5nt4u/P1073kPOTzSl9z5/JyZ66W793L/Jzt0pRFzjk9rZ6JzHB3tJ5TLjauV0drRecx8LJSPDY8k4S+5cGiOVyX7mX6s4+j6fyWnytJTR0ceXHLlST/B8txazNiknGb4/J1dF57Pjf3O/5ZMZx9EuLjaGY6Z5XQ+otO+Msnu+LNsfUOluoy5/kn1R6D6sIXykc7yPmMeGL+9WjznlvUcMcXTX+54ryvnM+pm1Byp/kv1HpPOepZOTjGd/izDofITz8zZ5vT6bPqJ3O+Wd7R6LLir7X/IwduE7iElJ+w7xejyZaTVHocHhccYqUpLlFHn9NpcmR0os7Wi8ZGEd2Rc0dbSaHFhVpovVJ/TagQc/VarT6XFUaVI8t5fymTPPZiuvwdTyWj1WaTqLdl+K9Pbp7tR9vPuTDXD0PidTrZxcotq+bPb+I8XpvHYVkm4qSQyWTR+NxbYbbX4OD5PyuXUScMTdP4YxNdLzPm4QTji5Zw0tTqpuTi67Q/QeMzaicZ5E2j1Wi8ZjjBfb/wACxZWPwKnCKjNdHWnwrfuU8WDTL+213wcXyvm8eJqMJJ/gzYut+r1OPCnzb9kX4zxmu8vnjHHCSg/wbPQ/pvU+oM0c2SM3jb4s+0+E8D43wOlU8qgmlbb4PP5fNOPyPV4fj3v9vpy/Qnpr/peOE8iSdW+D3P8AU48cVHcqX5Pm3q39Q9LoXLBoZRnNcd2eMy+uvLaqLf1nD+LOE467/Xs/8vHj/I+8PV4n/ev9wlmhP9rPz5o/WflFqVCepm+T3XgPWTajHUStfJL4uovPyebX0p9EicrQ+X0+qxpwywd+1nTxZIzjaOeY7TqX0fFKi6Kj0g4qxiix/kdGKrrgXBL5SPE/qL+oWg9N6LLhxT36qmqVOmb48fXdzlz77nE2u36z9U+O9OePyZcuWLyqNpWj8ufqZ+o+u87qpxjnksdtJJnC9detNf57W5MmbPLa2+LZ4uU5ZJfk+58b4XPj/evb4nyvmdeW5z6MzZZ5527b+WbvHaFODz57WNB+N8cp6eWfJnxwrpSfZWu1uZ4FplKModR2o+hjx4RqtTijk26ZyxuPTNfiPF6nyWf6ueUo4V+6T7Zo9PeBnqJx1Gqjtxrmmuz2GLHihFYsSqK6SLIzaXgw4NPgWDBGkvx2dPxfjp6jIpZVth/A3xfjpZMkZ51x7I9RpdP9qj1j/Av4yPQadYMajhior5o2xpdsqKjDE6fXyZtRq4yW2Ma/KMgtTqHKTjFNJdtM5PkNVDHF1w/5J5DWxxRai0/k8xr9Y5OTbbRcS0zX6qUpNWcPyWtWJPdKwNf5CEcfEvuPNa7U5M+RqTdX7MnVxrnnR+S1ks8/tbowSmoxv8lzaSfJg1edK4p8nO9PTzMgtTqU40mV4zRajyOrUMcW1fdDPBaDLr9U47HKP/d1R9D8P43DoMKUILdXMjl15M/Gs0Hh/G4fH4IpR++uWbpZLYOaaS7M7latHC9a1i88+xD55Lm7JFGTFLsstpFPoYqEBTZZBZTSIiwBLRGiqoAiFETLBHbKqg27KAotNle4TAuLLsC6JuDNMRaAjLgJMugskVPG4vlUeJ9SeP5nJR4/g9qpKueTB5nTLJpm0uWaSvmE47ZNPigJPikzb5bTvFnbao57tMqJTKaKbd9sls3KipJfAqQ1vgCRqVdBB8mmEuEZ0kMg+TUZpxCLohqM4kXyd707qVDIoSdWzgSNPj5yhng265NwfQIS3dBmfxmSE9Mm3bNUhoVK/gvFN45xadNO018lg0iX9mHq7H6f/SHzeLyfp/EvqXkx/a1Z72j83foZ53+g81LRZmljzNbV7Wfo7TZfq44y+T8/8niceSyPu/G8n38f6qSBaVdDZIVI4PQCiUQljTEaFvsaDIGAIQgRT6BaDIDC30C0NklQK7BhbiVJcDkkSUU1wi6mM9EDcGC4tFFEJRAK5TImVIpAHdkKRYSqaQMgwZBCimMoGgBpFPoOibQFMlDNq+ETaACI0HRTTAqPCC3WCyi6LkCWRp1wiC4sbFme6Jvr3A0Sa+RUmBvv3LT4AshESwIQllAQhCwILlH8DAJCz8J7cz+0z5E7NMQMkTy8f5d7f0rHKu2NbEy4Cib1MSQuXY0Vl4ZFHBWLlcZ9l4pqw8iTVgBuJF8gki6aYGqD4GX9omErVBFZKy/uJhnTpg5G9wK4dkabLtWLydA4589jGt0QmFIbBv5FPiQcXYDkRFRdF3ZUMTLT+BRadFDAX2XZXY0HDouQMXRGxouLou7AbInRQZLpFJ2R9AVdkAlKnRFPkmrBl+wKlZGyKGXZAvYBgEnySfQBdk0BTKYYMgKL3UCUA+E+C5VJCodjYgZ8kKbokB+SFoRL7QGouMhcW/kKIBhwYBYDYhCoyGRKF5IiZI1SQmSFARLLIyAS12UXEAqBcRiaIAl/bwWmmi5IpdgQidBEAuMhsXYkKIlD0XdARbIyhj5QuUS4t32WwAS5CRCE9BkZ8F7rFDIlFkTfyFVk2gEibbJFDEAva10go3XI2rQNUADjfsVtGFPsAHHktOkGlaojjSAqLsNKwEqGLoC6Ci6RSLStgOxS/I9cqzLHgbCTCYY4koKPSL22ANL4BlFfCDosuqQ0FEZV8FbSC4xGxgBEdjdgDtXx/wAFtJR7HRihGtkoYnKisvN+q/OYPGaWWTLNRPhPrb9SM2d5MGkklH5T5Oj+uvqCWOctLjyv/c+G5dSpy55Ovh8E7u15fN5rzcjo+T8rqdbllPLNv+XZgc5Pm2AnuLyNRj2fQnMn5Hitt9qy5Go9s5jmvrv+R+pzpKrMuO55Lo1iOhjVxQ6KXwKwKoDDcNI1MeHSMmPLU9rNuZ2mjmZ045LCa3Wmk0A20+GzI87VD8WXdHlExi0yGdxdtsmfX7YOm7EZ5UjFNynIqDyZ8ueVJt38s6vivGfUSlNnNwY1j+59m3HrZ40lFsg9f4vQ6WLjF7d1no5+Ng8O6EU6XwfN8HlsuPJGSfK/J7DwXqeE4rHmkkXBpjqM+lm4LA+PejVj83mXE8UqOpp8ul1at7X7jZaDSyX2wi7M2o5a87Fdxkh2LzOCaqTZqy+K0k//AJaVfAp+E0z6TRNFf9Q03anF/wCDPq/M4sUahJtv4Ly+Axy/bklEXj8BGE097nfyho5zlqtfNvlxZ1vGeGTUZTjz/B0tFoMeKKXwdWP0cME1yyWhOk0n0o/hF6ryENPjaujB5XzEMEZffT+DxfmPN5M0moydfhki47HnPPpbljf8nkM+unl1KlOTq/kTnySnJuUm7ENrcrLg/T36Jec0cvT2PmMcmNU77OD+tnr6emhLT6XNW7pJnx/0x6p1fh92LHN7ZKqsyeoNRqfO5Xknu+Ty3429/avZPkZ4/rDvT3lM/ldc1mm3K+XZ9K0mjxLRJruj474Kc/HeTinwmz7F4PP9fSLlPg748v2cPyMZafVLIvc7PitRuwppuzH6gwPbJ+6+EZ/Aam1sfaJhr1uh8rqdJNOGRqj2np/1k3KOLO6Xyz541asuDkv2+xy68Uvt18fn64fffF+Uw6xJwyRkmvY60ZQjjeSclGMeW2z4N4Pzer0U4uORqK9rEfqF+qGpholo8GZQqP3be2c+fj3rrOXq/wDzOZz+vW/qn+p2n8Vpcuj8fmvJTjJr/wBj80+p/Uep8rqpZc+WUuX27MXmvK6nyOeU8027d9nLi1Lo+38f4vPh5fL83yevLf1U3u5C0+2M7lyWsdvsetFPLGEcD3Tl2j1PNgc2TLlyLHjTlfCSPReA8A4qOo1qarlRZt8F4TDoIx1GoX1MzSdPlROw5yzuoFiWhT3f6eOLpdI7HhvHrb9TKrl8MDxmgcalkXLPRaPDFJ7lTL6YXpMC9+DoQShHlirjCKe1CcmSKtvJx/JPYZqtQupXRx9fr9lxixXlPJKNqzzur1LlPduLEp+t1TlJvdwcHynkIY1KN/cwPJ+RjiuMWr/k83qc882VylZnrrGuedotXqZZZP8AkzPJt4JkmoowajU/fUX0cLa9PMkMz5lufIXivF5fIahbYS2XyzV4Pxn/AFDP96e2vg914zRYtDp1CEV/sceu28K8V4/BocEYRgt1fBsnkX7QZ5LbEuXJx3VkxMr/ACKTfyScrkRdkVbLiUuyXUiwFP8AaARu2RdlFECBfZBaLIiAS6Kbv2LIAJKstkuywRFe5YK7AsJslWgHaYFt8lroi6IxqYstFRDRNRSCyJShTKIblHi/Vmi2uU1E8lKLtn1LzOmhn07TVuj535bTfQztJcF1LGDaXtLV1yRujUZoJRFyVDNwMjcCyQf3EaKj2alGpdEF45DDbNqBQdOwSPo1Kj1HpzVuS2OV/wAnpIyUong/DZvp6hHt9BNTx8smhkkLk38DsgqQ0bfA6zJpPJYNTjk4uM0+z9Y+ifK4/KeGw6mE1JSj7H5Ag1u7PuX6Aee+ppZeMyzSeN3Bfg+Z83xb/wBR9D4Pky/WvtchchmNqcELyI+bj6pbK4+CEfTJIoXLkpvgogEKLBkwmLsoC+S+ggiFKRdgRloq7IBdWDJFkLqFPspr4CkRDQuUeAKpj2A42NAItFuNFpUUW0C4hIthMLcSbSyAwLRKCIEDRKRbRABYMgwZLkAKsm0KqLQC9vIdBEoYFZIXykK2mh/BThbsYM5Nw2WP8Cpw5GCbn8slgdEAZaCtCS9xcDSRYBLAZYMgbK3i+ljlY5SGMCJZ5OebOXa+y8iKiw5Amk1UnQMmpJh2pC39rYUmSakqGwk6BlzyUuwJOTKiy5x7Fp0yWjRhdMfuTRnxsMRMVkasi6I0RdlVBsHSFrsIC8nYMXTIygHQkGnyIiEnTLqYeuim6BhIJuxpi07I3RSIwgrsiBRYBXRLtgk/JQ1EFxlYy7KuBkkwHCuRr6BZMIBBge4a6IqMqrIwo9ALlwRdB5FaEPhkwMXZbXAEGNXQCZKkDQ+SAl0Aq6Dxz57AkSIGpS3RF5Ikgy2AgbFgSRIsBgYuI2IFRG42KkXFlGlRUhWSAUZly5AzyRTGSAfRABCUWuwCgE+gSNgDLsoj7IBa7CXQD4Cg7AsKHLJVlxVOxgYlwSi4uyMoqg4oi6IBU+gQpdAjBcRsRKdDIuwGoOrFoZB0BKonuF2TaE0UOg2rQEVTHJWgaU42A40zRtKlEGlQXIxx4BSpjF0DSJKmUNkrB2g1URiASphoGjj0HACIyINNg+BkRS6LiDTiUDFhWFTaTaMXSKaCaXQeP9xdBbSYo0zmefzrHo58+xq1Wb6WJyPk/wCp/rePj8WTDHKkzUl6uRjqzmbXw79YNbLUeoMm2dniMeFy+46PqHXS8h5KeZ/IjGfT8PH15kfK8nf2ulbXAy6zJLbSOjPo5uqR3xjWTEpSlUvY248aXKMkZbZmvHJSSLIlPg/YNiV2FuLjOhyftbOfqVcrNuWdpoxZey/U0nbu4N2lw/ZbMmJtT5N2LMox5H1Sk6vGqMcElKjRqs25ujIm27H1GpJOJW1AxfBaY+oucUugMeeeOVxdMKT+1mVy+4mD1PhPUGbTTisknKPXZ77xPm8GpgnGas+Nwk1zdGzQ+Sz6XIpRk6MWFfcseaE0mpXY5VVo+feA9TwyRjjyS5PYaLXY8uNfd2ZsR0S49isUk+NyA1muw6XG3KSskg15JYoY90pJfyeb855zFguMJq/wzi+oPUjW9Rlwjwuv8tPUZm7Lg9Jr/Iz1GRycm1/JgnPc7MOkzSnFWbHjk0mXFBKQuW6XQz6M5PhGzTaRtfcqGUZMOCbkpP2OzptVDBge6KZlz7cMPyZccM2qltgm74L6NZdblnqNfF4U7v2Pq3omWR6TGp3wuTzfpn0w3kjlzKl72ey+tpPFYHHG7dGcTWjzcscMVtq2ujyejzvH5FxT4bJ5DyOo1+T6cL2t8DNL4rULblp3fJMLXr9J/qadN9hyUYRc5Oku2ZdHkhptK558kYRj3fueN9VerJZck9No/txrhv5NceO9VNx0vVHqjDpIS0+kneRqmz53rtZnz5JSyTctz7bFanPLLkcpO2+xT5Po+Lx88T049XQ02aNHgjKTeSUYxSH6TTP6D1U43ji+VdWbNFpMfktTs0+GWOCXLfJ1ZrnaXTZtXqlg08XLnlr2R7Pw/i8Pjse+a3Zn8+w7R6HB43G8eNRcn3L3Zq02DLqsm2PK+QxaGO/PLbFO2dzxughihFy/exuh8fHDjX2Wzq6bTqEVNhhNLharcbpRjH3TM2XMkqiIyZXjhvlIB2oyxU/v4RxvKa2k4wkhfkNctr5ZxNVmTi5bvtLAOr1Kcncr/k4XlPJRhcYNS/hivLeSS3Y8XLODKblIzempzo8uSWSe6QuT5AyTM8Mn1JNOaj+Dna78zE18nFUpcjPBeKz+Q1C+3/Tv7mM8X47L5PVRWxrEnTkfQdBpMGg06x44q0kce+8bgPH6LDodPGGOK3Jc8B5J+xeXJyZ8nPJ57daTJLkDcUyrCrIC+iuUAyypPgDcVdlgtv7UEmAiwGN8g9stET5ZMET9g/YC7ZaYFotUBdyDumBTBS5DqmQaBqig2UNFFe4RKb6GiEJTXZTAJEYJEExZPchErYhiskd0Wvk8d6n0MoyeSuD2tHO85p1m00nSujUiPmM1UmiNWjd5HD9PK01Rz26dG5+M1NoDjyNUuAJv3NyoVIEN9gyRrRcOx66M0XTHwfCNys2CIQlmtQzTzcZnsPBan6uNI8Xu/J2fT+pePLtIPacSj2KkisOTfBDKKEnp/wBOfLT8T6i02aMvtlKpHm9rfsMxN4ssXCW2SOfl4nXONcdXjrX7M8LqoajSY8iacZR4ZsmfOv0Y83/1H0/ix5J/fh+xn0Z/cj8/1Lz1lfofH19+Z0RKIDXBokhcjLZNEa4CkUANCp9j30LkrCaWQqadcAxuwgyBRRUkBS7CXYKVMJdgWQhAYB9k7Cl0CgiVRT4CfQEgI3ZRTKLoIplWWnY0UQtqyqoqVaIym6ImEQhCADJ0A5ByAatAWuUEhcQwLIUVf3FBEK3AuXIBgTjyMsGQGeeO+RcoGuipQAybSUNlACUQBAYdA7QBkWSUQBfSxz8YwTjkNs83jv8AzHW+0kBtLCLiF8xF5eVY9rgVJDFlJh+4N9FEIq001QnIqY1LkqZLAOM0wfBmXY2MiwG3bBfZJr3JEAov2CAbpWFCaYEbpC5S5GySatCZ8OwHY5L3GNKrRnxy5NEXaCKuhidoVIOCsGjIRKiyoogMgYumAy6Kuym7QPuFglwHCYohJRpTtWRqxEHQ6LsugWqZE6GNWgHwFFHlFgxDRRTVoVkjwPqwJxFgzLhjsbKlEkOyBk+hbVjUDJAImLHvsXJEBY2NM0ex0egCkhUoj4lSgAqI6InaNxssBkoOJckAMBsehUBsABkhMkahGVcgKIipdkXZATKXZZaXIFNANUxr6BAAtcMJx4KqgCg7DQpdjYjQS7GLoUg10UEUyg0rQAMoJqiJWAKInTDqkLkSjRjdoNGWDodCQ0PiOgrQiEh0GVME4lxVItNMurCIiNWSqZYAuJKoL2Kq0AL7IU+y4gC+y49hyRS4QFroOAtdjIoBsQ6FxHRAqPYaKaIF0zH2EKiOgEFFFy+2JcReqyRhhcguvIev/MLxnjcmTefk/wBb+by+T8hkcpylE+yfr35pYsMtNGXZ+fdS90pM9fxeP/6eH5Pf7jFGUvqG3C/tOdml9PKdDSvdE98eOmvow6uFcm+tqMupxyyRpRN4zrk5P3joS2pBz007/aEtPOMf2m4zUhktpBya6FPHOv2yBqa7UjWMjkvcTONuw/qUKy5C4BdJ2XvtcCZTsik7H1NXOLbsCqkMSbYezgzi6X7EDcCbKIaB9GTO6ma5JrozSg3JtmTUxyXuGmn0JnwVGdMmGtMZShJShJxafsdzxfqDVaZJLI3XycGMtyBbafAwfQcHq+dLfH/JzvM+op5k3GR495pdIZhx5M00qszQ3U6jLqZt3ZWHRZZSXF2eg8F4mOXJCLhcvY9TLwX0MG542/miEeY8D4fLkmlR6/D6ZyPGm9v+QPH6nHoZbfoSbXudH/8AaFUk8ckjP2Vmh6bnB21H/BcvCZIxbjGzUvPYviSGR87pn7yQ2przup9ParNNJxe2z0XgfT+n0cVkzrpWGvMabv6iT+GY9f5ieRbMFW+OCbaOp5Ty2DSxcMC56RwL1XkM9zdRbG6HxufVZN+Rds9X43xeLDjW6K/yNRi8N4mGKnJ2dHyer0vj9M55JxVLhfJn895bT+HwNya3PqKPmPqHzefyGo+7I1F9I7+LxXr2zesbPU/qXU+QyPFBuGNdJHmMuWUn3ZcpX8gUke7niT05W1cFuZc/tmo+/sSCbdRR3PAeEnrMsc+qWzAv+TbNpfhfEajWyi8jcMK7Z67BDDo8KwaeO2u38lpRhjWLFHbFcJGvR6GU57sn7TUjF6K0WnnqcilNOkd7QY1BqMVtS4bC0WmxxW1Lg348cMa3fAsZadPKMMd9hLLHJ9sUYsmXd0ZsnksWkUuN064M4N2snj0+NOX7jgeT8lb22c7X+UzajK3OdL4MOfVYIw3ZMm2h6DNdqVtcpSPO+S8m53GL+0V5fybyS2w/acr+4xa688j/AHSFyr5KyT2xMOrzS2/uOd6dJMPz6jHFOONbpfI3wXis+v1FuO3F7k9P+Ky6/OpzjL6Z7/RaXHpNPHHjjHg49dtyB0Glx6LTLHCO2g55LTLyZBEmcrWsXuBkwJSFSZAxz5qyC4Oufgtz3MKNvgoqPZHKnRBZCrsvrs0IiyrT6IgLJ3EhBoiVFlfyTj2ICxhi06LUrAMhVkQwWQqXsWgIQtEAiIwm6QtuwLuiWmCQA+KKV0Vz7ESb7KCTYOWKnBp+6Dqi4pPsJjxfqHQbXOaPL5cNWz6X53TrLgdLmj575OEsWdpx4s3KzY58uOAV0Fk7YK6NRmoDIIGZsCFjnToEqHbNSmNS5SZUioPhBUbjOAj2a9Fm+nkXJnLiXEx7jxWo3Y0dHduPL+nc6itp6PDLdEoaDKXJNxUhYPpX6Iecei809JOVQydH6T0k/qYlL8H4z8HrXodbh1C7jNS/xZ+rvQnlIeR8RgzR94o+L83x/XvY+v8AB8n24+rv5V2Z5I2y54EZIHjx72dg0NkgCJgX0U+g5ftYsGKom0tFhA1QLGdlNUgFspdlyK6AtlXRUnwS7QBKRNwqToikEw27ILUg7tAVJWLkqGgyVgwsq6DcQKoA0wuxFtdBQk/cug5x9wBifBJU+wmFloqSp8FIpgmBLsYimrBhZC5LkroIhCWQohCEAhCFroCRYQuRE+ALfYMoF7y9wCpQB2mkGUAM20VkgaZQAkTr0s9uDEdEVEbjPL47/wAx2s/R7S4l7QYfbI3rK5LkVl9zVKNxszZVwxaRmXYcQJKi4yI0NgPsKy3G1YAPoFcMLrgF9gOg7VAyVcg451wG3asFCnZOpAvgKDsDRF3GhWRUHEklaASnTNMHcTPJVyXCXNEStKLXYMHaCLEMXRXuCgqs0I1YtxGVRKtDAEZexbXAE4khJdMlWAkqkEnQcop9CmmnwRTYOxkRMXXY/HyhAaI1aLUS9pQvouIezgGq4KDXRT7Lj+1EfYANWwZLgaVIBRaJLoGLII+wJjJdAMyFkiMkuANoDoPgP9wiI6LKBlEGI+SFOJfQdjG0IxsdFgLkiRkNlEXsrkBsXfAOSJIsLcBlnHkUzZOO4zZI07FFQfIwUFHogPstR5LgrdDlDgBO0JQ4GUQuBMo1yUuDSlaoVOHJMARdsYuhPToOMigw06FqQyCvkA5L3ASpjUuAJKgAkCxgMyUL9w4ugPcJOgNEJcDYyM0XYSlQ0bIzoZGSfZjxSs0wkVMN2r2LUeSoy4LTsItqiE9gQLcb5B20Mj0Rq0Av2BDa5KAFdjYdAFp8gNGY5XwIsKLA2x/aiSSEQyew5O0mAAeNkouMS4HRZyfUeqWn0eScpex1Yngv1X8hLR+FztfuaFS3H53/AFY8vLX+ay7uk2keClu2s6nls89b5CeSXPJem8fPNcYxkfW8POcvk+Xrbrzz0882b9p6Dxnis0oqona8X4GMNsskfuPRYtNCEftUT1c8a83Xlx5deFn9P7oicnhsidNHsZUIlFHT6MfevNYfBQ/ukPXp/T2d2MBkYmvpGftXnn6fg3UV2YtX6clFPaj2cXCPQnUz/CY+h93zbW+HnF/+n0zkazQZYtvafUs0MeR/dCJk1HjcGRUoRs19Iv3fLJYpL90aoVJ7T6DrfTynFuMTg6/0/khbUGZvNancedjM2aflIrP4/NilVCccpY5VJGca+zf9K0LlCkhmnzKhk5KUWTF1z8kRTi74Nk1HgFbUyfU1nWlclbF5NLtVnWx5IxhZkzTjKTJYa50lsA32x2am+BLVMzijgld1Z0tFlWOmor/JggMi6M2aPR6TzLw5YyaVR+D2/gvUWi1WOGObSb7s+TKTXQzFq8mKW6Emv4J9R9yhh8bqUmsUJX8jP+k+PlVYYr+D5f4P1Rnwyissm4/k914b1Hp9TUfqd+xi8Ya6eXw+iuo4QP8Aoek7+nXJvw54ZEkqNMUmuDODiv05pZNtWv4HaXwOnxTtJv8Ak68EN+2MHknKMYrty6LIgNNpIYlWOl8nC9VeqMPjIyw6ZqWZ+69jm+rvVyxQlpfHSp9SmfO9VqZZsry5pObbPR4/Dt2uXXf8aPLeS1HkMs82adykzmLsk8kpTpRpDtLpnlyVKUY/zwj2SYxoYxXYMVvnsStvpGjU6bJjmo4nGTfC2u0ej9PeDjp8cdRrYqWRq4p+xrWbQ+mfAzlB6rVqKxrmMWek/ftxxjtS4SReHHkz5YxUXS+Ds6Lx8IyU8ilb7DPV1l0egTak+zu6XRwcE3tpdgLDjS4dfBc45MUVOm0yysY0OOPFajD/ACJXEW26QH9dBRqST/DOd5PyWJ43GEUmUN8nr8WHFtjts83qdS80390gdRleSf7qMWu12HS4vt+6YXNDrdRHBjblL7vg85q9XPLIHV6qeoyuUmzOc+um+eV7hObKW5JdsyZsqOVrsrUZ5SjtN/p/wWTW51ly7vpjPA+Iza/JGeSG3HFnvNJgx6TTRxxjE499tyK0emx6TBHHjjtCyTKyZDLlmca1EnPlipSAlMvHWSah1boiqlLkFctsPPjcZbX7Ei9pQJOy5u3ZS7AtNRRLvklEICXRCl2WaFosF9FX+ADi6aLkrbYuL5C3EotKgk6A3F3aAjZTdkqwmqQFx6LToBBexQW4idi2HD9pKCKi6ZLoqTAOPNkaokJfaWnYFFMMpgB7hEJVlFrosGn7Fp0BWSKlCn0zxnqfRxhk3JcWe1u1RzPO6RZ9M2lbSLKlj5rljy+KEvg6fk8Dxz59jmS7ZqMVRTXJZdnSVMLkCg32wWWGixPkeZ49jsf7TpEsWy4kIal1G7x2Tbmj9x7DRS340eDxT2SPV+C1f1cSW4qO3IuIH3FxZQUftkv5Pun6DebbwvQaiX3xdxPhR6j9P/Mz8X5/BlcnscqZ5vk+P7+N3+N5fp2/W+LIpxsuRzvC6qGq0mLJH++CZ0X0fCr72lyQqSHNgkw1nlEraOkgSKVRH0FJFBkJKsJdlgA48C3AbIpgZ5RropJ3yPasFxsBD7IOlGkKkqAotFEBi26Li7BICmvoXJWUU3QRHEqqLTLu0AN0SypFIsBXZCiXRRbuuAU2uy9xLsCdlPssgTAlSCfZVWXTArosnQLdMGCssXuIpcgOa4AlEKDLl0EKJYdFbQK3l7wJAxAdLoVkiXZUpEvpZ7cCA7GLwjYxPH4/8u99mi5djYgZFydcYGncROePYzGDl9xYMcwA8qBgRoO6hsJ8ATRUPYBmRWrFD1yqFSjzdADVh4nSopdhJASavkFKnYZTAbjd8ByVIVidPkdaaAVLlAVTGNUxb7CHYugxeLscuhDFRGxARa4NYgym6LT4BlwWipVJCq2sNPkuStGVVF8UFt4F9MOLtUMUFUxuN0U4kqmBpg+AhEJWNXJYCuinTVgvshaKa54IuwkuAZcOiAn0RArotdgDkQlyadGpq0Iyw7JQCkWLaoJPgi4IGYS6JtCAiOiASIGmJUogRY2P3F9hQeNhSgCA+LLkhcWNiAqSBHTXDEgHF8C8mOw49BxAxyVcFR6NWXEmmzPOO0gKHZqxO1RjgzTh6RYHOPAtqmOiDKNgBHsuStUXsKkqQCMka5Fe47I7Rnk6kSgroZCVCbsJPjgGNmOarkOlRihKSdmhZLii6CmqAfRbdgyIBkV7hwXZckAMQxXuN9kBcHTNeJprkyRGwlQ0a7+C4yFRnaosqY0J2QTCVMenaCJHsIr2BugCkrAfBe4GXYFPsG/uIU+wDjIYuhMR0ACh2PxgR6QcS4HIJLgCAW6MTWBjrafO/wBWdNHP4fN/DPb6zW4cEN08iX8nzX9QPUOlz4smnxy3Wa8fjvfX44+Xucz9fnrH4qa1bTg4pM9FotLDFjUYRo3Z8cJ5HLai4x2+yPvePxyR8Lru1FCMQZySiXkmIlM7zlyVkkLlIuUkLkXFtH9T8lPLz2Jk7AKz9mr618ElUvcy3In1JLgv1TT3i+BU4ST4ChmpUNhOMhhrPKTilwVL6WVVOCNf0oyQuendWhSVytX4jTZ06jTZxPIem01cYWj1ThOLLc2mk+TNjU6x801Ph8+FvbFoxZY58XEos+qZcWmz/vxq/k5us8Hp817Yrkz9XTnuPmzytdqmA8zs9b5L024r7YcfhHA1Ph82OTq6RnLGp1K58tRJKhTzNvkvU6fLibUouv4MyTMVo2U9xF2DFP4CVozV0yLouxab92XdmcNHYDlyWumKl+5A1ojLhJOjRp9dqNNkTx5GqMuJWMlCjNmo9p6f9XOM4w1D/wAn0DxHmsepxp453fHZ8Kw4cuXKoYoSlNukkfVPRnp6Xh9IvKee1DxUrx4G6lL/AAXnx6l7yPfb4afSvVaqf08SV38nz31l6tlqpT0+lbx6e+VHuQXqD1Jl8q8mGUlDHFfZFfB4bK5SyScvk7+Pwzlw67tFqM05O27bFxe5clVfTBpr3PRI56JO/boZGWXK1ixwbb4SQGmw5c+X6WKLk38I916b8LDRYPr5UsmZ9Kuhi6X6b8HHR4459ZC8kuYp+x3sGmyanMklwmP0uj1GszxcrUF3wejxaXT6fFF4L3e7LiUjQ6HHjUV7mvLGMWl8CZ73k4uq4F6jKscbk6oIPKqswazUZIxac/tj0Y9X5jFHJsjNts5mr1OSd7HafsXA/V66FNJ8nI1GdybluA1DUU55Xto43kPIKdwxul8/JLVk03XeSUIuEOW+2cjJlyZf3Ni+ZTuy5TrizF7rvzyoRlntLnNrkzZZuU3FcnPW8Kz5JZHR2PT3hXqpqeeP+nEP054OeryfXzLbCPse00+HFp8KhjVHHrtYvS4cenxqMYqO0mbKvkrLPbHsxZcm6Rx3WjsmZCJPcDTkT3AGiJNOwyBVtuUeykuAl0RgCWiiPoCORcWCQgt9kKIaFkKIASLBj2EMFMiIyIgKITBRGBasjTKQxVXI0SFklfsUq5oknQEtrsGbLuypEBwdxCToTB0qDj+4oZdkugWyJkBp2QW3zRYBsokeiO7LotFZEpQcX7ogUVaoo8T6m0bjNyXR5TNGpUz6d5rSLNp5ccpHz3ymD6eV2ubNRjGCXRSCfRRuRFFUEUzcMAOxSvgTILD+41qHkIlwRm4ykTqeEzSxZttnLH6TL9PIpGke7wT3x7GnN8XqFmwwa7OjEaIxmnm4STj2nwAVe3ol/ZhPy6/Tf6N+ej5DwGHFOd5ca2s+jp7o2fmX9EvNvQeZjpsuSo5nwj9KaHKsmGMn20fB+Tx9PJY+78bv78bRSBYzIKkcXoVZCgJdmVHLoXIlkCYCXCKUuA5KwGuQLsH3I+irCLIUUwoipK0V0XF8lwwE48C3E09gSiMMIqiByVAsiKKZZAYEjCI1YMAQuUSqosTEJVlMiKI1RQRAKRb6KZS6AjVopOlRdksCAyRb7IIFuPAA8GUb5KKg+BilwK64CQTDESxafJe4AgaQQMggJIXIcDKG4nXpZ7cHF+4dZniPPJ4v8x3vs6EiZBMZbRqe7s6azgN21hfuRWSPwVjTBgcmLcZZY3Bts6ArUY90bQxWb90QaLhxKnwFJEEj2FPmLATSfYV2gFSVdBQkSQuTrkhjTtTjYqX2yCxz4LyK1ZQCY6Ek/czc7qGwA0doVNDI9AyVgBHhj4OxTVBQESnrohUeizaIFKmgSE0gJ8NFp2XJWDFUyNJJMkQ/YBp30AyKtEkqJj7DSXuAuN30Mxy5ojS9iumUPatA0Vjl7WNq+QBXQMkM28ASVALLXRH2UQGmDPlBJcEoDNkiBFUaZx5FOPPRDUXRdldEAgUUCGiAhmMXEZE0NKjuE5YV0OwsbmxxfXJcGGI2DF5IyUi8bIHi5R96GR6IBnv5G437C8y5AjKgNm20Zs+LsbhnxQ2cVJAcytsjRilwTNid9MUrUqA2RkEpGeDdDItgNTsXkCiVIBE0Z5xdmuSsBwtUSrGK2mNxO2FPFz0Uk4vpgOXRYKfCGQpgxUZMOLsGqInQQaJLoFO32HVoBT7CiXJUBH9wDF2GuyJWWogHB0h0XaEpDMboqaZT7ouE6dBRdspx5sIapWU0rAi2vYbDnkAKpltWMcSKPACnHgraP2lbUXAhLkOD5CcOS4xGBkXwGuhW5J0zPrdbi08XOUkqXuxpbjZPLGCs4PnvUGDRQf3q/izznqb1bDFCWPDP7vwz515Xymo1mVuc5NP8ns8PxevJ+38eLz/LnEyPQeo/VufWTlDFJqJ5TU5cmaW7JJsTu+SSkfX8Xh58cyPk9+bru/odq/AqUhkpJe5mlI745BzSsVz8hSa+ReSV9MoCUqAkySKCWqimWFEkolkZADKIdEa4LoXRNzj0FtI48Fn6LxZpKdtmiGp+ejLGNvr/AICcCYNu7HOuVYGTTxlyjJcoO17DYaiSXIxEyYGlwhTU4mqOoj70HH6WT4GDI8nFSimZ8+l0ueLuMV/g6GTBF9GeenlF/auSYuuDr/TuLLG4079jz2v9MyhL7YV+aPfweTGrcf8AgNzx5VU4J/4M3iVqd2Pkup8VmxN7YtnPy4ckHUoNH2PU+L0epVbFF/KOPr/S0ZpuCizl1xXWeTXzJRthqFI9N5H05nxSbWNpfwcvNocmJVKDVHO81uVy5KhUlbNebG422nRmlHnrkmKbhaVHQ8ZotT5PWQ0ejwzy5Jv9sUM9KenvJ+oNbHSaDE5N8zk/2wXy2fUNN/0f0bolpNDsz+Tkv9bNXT/DN88659d4V4TwfifR+lWs8k8Op8k19mPtQPMeofNavymtlkzZZSV9XwkT1Rr8mfNjyyk5cXJv3Z53LkllyfYuXx2ejmY4ddNDyTlkX027vo6OLxUsWkWt1cLi5U4t0xmj0f8A07Sx1+Z45S9ouSOe56vy/ko4sW6UpPq3UUaRm1eSH9RKWJJR9kvYPSaXUarLGOHFOW7i1FtI+h+mf0902WKzZ8jef/uyQtR/j5PoXiPSWn0eNRXkXOl+2WJRX/BSx819N+Cx+OhvyQ355/jo9b4/xzjGM5R79j0Oq0UNJKco6aObjhxdnL/6vhU1hyYsmCa9skdv/kGtuCOLDjcYxViJVji5SlQOXOpR3WkvY4vlfITp41JV+GEbtV5HHhxuUWpSXXPJ57WazUarI1birYmU4u3ubZN+1W+CwKljWNXak/z7GPVeQxaaLcmnJIzeW8rj07lGD3Sfweb1GqyanJc77F6anOtPkPIZdVldSaiZC4pLtA5XS4OVrtzzimwckXseV1x7ByX0sf1M6q19qOfl1P1MlcqLMWugdTnlkf28I7vpfwk9RJZ80Xs+GV6e8H9fPHUahNY/aLR7jFDFhwrHCMYr8HLvpcLw4ceDEoQjtX4E5cu2xmoypNxUjFkk5S6ZxMSc5z7YMooOP7QZJ/BMUeNoDJ+8HcS7CrLBL3AE+ilyVZH+ACaIuiottcssAX0RJ30EQYBfQPuMfILVKyiiEdNX7lImgkrZdUCnyW3Y0Wi7ARYF2RuyFAWg4/kWFFP4AO0U3ZCm6AOPTBmUmSyC10UmQkFbKDj0X7WEo8WBJ8gRMnuTbfJQBp8FrlAwa6DdDBC02mUQorNFTi0/c8X6m0G3I5pHtTmed06zadtRt0ajL5nkVNpgG3yeD6WR8e5hdpmpUqMH3CIdJdQDIntkEwDRjRCf2hCIMeujUrCEIQ2jvenc337dx6eJ4fxeoeHKpHtNJmjkwKVpjA9lFWSIwbfD62Wg12HUxbUsclLj+T9YehvLR8n4fT57TcoK6f4PyJf5Ptv6C+ofqY5eMyzVwdxt+x8753itn2j3/C8udfWvuM+YiX2Hhluhf4JJHy31QMXINgyJi6B9A3TDbQD7Iq7I+gSWEqvcjVkbord+ACSplMidkKBZVouQtumNUxOi27QpSC3BKjVlONlXyEpIYgdtEYdr4KbQAFFyBGC2VRCEFOJNvASI+i6YU1TKDkANMQhCnJBFlPsqyWUWQhAIVZCpF0U1bsoIpjQNlgsiGoYXuBKBhlFWwYsInXpZ7ediNhz0LDwquzyeOf8ALvZ+rkHBlSiXFP4OmMmPoGIcFxRHDkuCUyvwNSuIiX2zIEajHte5C4v2ZsnU40ZckdrGBU1TsKLbiU+qKTrgi4knzyBKm6GSW4W1TIInTH4+VRmkOwy9rKmLyRa9iovk0bdyFThtldEofi6CcReKSaofFcF9pSpxBquhswACxsdFcCFwx8HaLKgZqgF2OkrFyjRcBJWipw9y4SpBv7kRdJQTVoFqmNhygFxTT6GojXNlxa9wqJcFSiG2iNWgFRtMfjlxQtqiRdFGjgGasFS4Lb4AVNPcvgJLgt8kiQC20wk+CSVgXTAuYEuRtpxFtUAEog9DRcyCIJAWvkkWwWHxCihUWOi18lgZjlRpjKzHEdjZdDMuNPrkyyjtlwbexOSCIKxvgj7FtuLDUlQAZBTXIyQD6FFQltkbcLTXZznadj8GVqiLjVljaZjywp3Rtxy3R5E5o2VCsYxdi6pjIhV3RdJopp/BcQYijyW40g4rktrgIRtti54x7VFNJ8DDWaqDiHKF9FODX4IaNcoFxBTp02Mu0MCqphxdkotKgLasCqYy1XYNWAeMY0xMeGPi7QEj0HEG+Q48lTBwdDLsV7hJ0EowougLT9ywHRdqg1xwZ43Y+NgW+ig0rRU1Ss0KSFZcigxGr1uPTxlKckl+WeL9SerMWKM8eDJ93Vro14+OvJcjn5PLz45+u55rzmDSY5NzW7+T556g9S59VKUcc6j/ACcPyflNTq8jc8kmmYHK1yz7Hg+Fzz+9e3yfN8293IPUZsmWTlOTYn2LbYEme6cyPF13b7STXyhUplTbALIzqSt9sXJr5ClIVIpocnPQoaADQ0SkWUwzql2F2AFFlgvb+CnEOygA2kr5Qb7KNT8EjXwHtspNV0HEBUsd+wqUKZqd0A4X2BlkueAozlHpjZY/dIFQd8oBmHUJfuRpWbHPngw/T5JTTA3OEJgvSf3JCMWWSfJrx6niiYFfScWMi5Jezr5NCzY5qmkX9OElw0KM8lgyxrJiizna/wAFpc9vHBK+7Oq8FPgOMJpqlaRi86s6x4XynpS09sU13wYfDegtZ5HW7nNabTRf+plnwkv5+T6vo9FD+nep1v8ApYlz93Fnl/UvqXHPTZdNoksWOPCS4bJ9Gv8AyUnyvl9B6b8cvCen3siv/V1Ffdkf8niNTrZZMssjlcm+XYjyGsjmTlJt5DFvb9zc4cr00avUTzRUZOxOOHck43H2YOR7V3yd30p6b1fl9TB1KOH5rs3ie2Dw3idf5jUKGBTWO/um26X4PsHor0Zh0WzJKEU65lJdnX9L+nsGgxRhPDCPFdHo8m3T4pU48dfwZqz8JhjhhjKEY0l70YfIa36GN/6nFfJj835jHh0+3FN732eP8j5LNmf35W+C8zVtdjJ5/Lhm1vclfuy5ef02XBszLHJ/lK1/k8Vn1H3pyk2rF5tRir/Tbo6SM67Wr1Wom5w0eo+3vZJ/+Dl4NVjyZZLc4zi6cZP3E6TWRhnjvn78i/J5sEMsnjmuemhVdLLq8GHH/rSiv4Z53y3nJzf0tO6guLOZrp6meWnOUo/IjHjuSuzFrpzyZJvLLdO2/kYnGK/aC0o9MCblL9vJztdeYOcm/wBtt/gk2tNg+rl5m+YxY+EYaXAsuadTfUfdHF8hlyZs6+5yT6SOdrQ5auepjKOaF2/tpnb9L+nlnyf1Oqg9q5jF+5PS/g5zktTq4NR7jFo9ngUcUagkkujj10sVHDjwxUYRoVnzbS8uZ2+TLOTkc9aA5TnbbSD2urp18kxqPu0i5ZPs20RQlSkFCnKm1QGRVLgAAkSiONe5BZRCU66Aiab4LInT6XKKAtBLsBdh2vgAiNcA2yuX7gWR9Eoj6AGS44BoMpoAEvuCIuCr5AsuPZRADJRUOwrXyBVUXZUmUgCuyMolgQpkZQBroJOgIhAHv4oF13ZRaXyBdvbZdAvjgm4YLqnYSdgp2i0yiy+fkGPRZYCXQOSCnjadNNFoJLgrLw/qbQOE3JRo8tkjTaPp3ndIs2GT44R861+F48slT7KlZKLopkcuDcqKkLkGDRvU1IOjRFprgzjMLLqU0osh01nF424y7PU+D1ClhUL5+Dyp0vD6h48lOVF0ezi0QzaWcskE74NI0Rdno/QHlX4v1Bp817VKSi+flnnAsc3GSlF007TM+Tj7c5W/H19epX7L8JrFqtHjyRaalBPg3uR85/Rvzq8l6ewxc08mNbJJvk+idwv3Z+e65+vVlff46+3OrtfIMiin0ZbwMkCHwRpV0TFAwX0HtKfQwA+ig6KoYKj2WC7RW4qYN00KnEJSviyPoil1REWykRMEkC00+C7JdlMDz8lN/kKQshgrstAotOgi2UXYPKAsgNstP5AjAcfwMIAtrgXLsdIHbfJYFrogzYLmvuKiWTcCS18kBWUVa+SrAuTB3FgPsoMgNl7gLsuwCU77LAZTddkiy2k+ydeie3F2lxGRiC410eTj/Lv17MpFR/dyXEH+43qYfGiSAiwzcSxcOFyKzxvlDAZ8oyF4+eBOoi76GRe2bCyrcgMLXIErTHzg76FS/JFiQfJc48WVGN8oPa6CaTTLimnZb7LXKoGtGCVjMkE+TLjbizZCpR4AzxTTo043wImnGQcJF9JTckb5Rn5UuTQnaBnCxhAxY2DoSk4vkPcCw2ypFQfZcui6hd0xkJMX7hJkXByVkx8cFxafbC22rKC7QLTT6IuGW+RiiilRfQHKYa5IKkrAaGPoF9ADFjBXT5GQAsgVcAtUBAZKy32VYA3XBfaJVkXAFNNewMkO4YLj+BQnYTah20FpENAMiWoJlU/gArXyHjnXYqitzGjdCYxrcuEY8Uma8UrKM+WLXsKjL5NmdGDJcZANtNAgwlYfsQKkrZStPoN9kXIU/DP5YcnZnSafXA2LLAGTsuHFFZOyRA0VuXBFBl4nwGDVJcELIwgX0LkhjB4YAJ0WlffRJQbRIWlTGLheSHNpEg+aGtWhXUghqXAElQcXwXVgZ3aYUXZeRNCrqRDGhJjIcIVjla7G2gC9xkVwLiNj0UQhbKDNFENdgRQyKAOCt2NXwBBUhGu1mPT43KWRUi5/6NaZZYwXLXHZw/Oee0+kxSf1E3XyeZ9TerceKLx6ebv5R8+8p5fUavJJynJp/k9vg+Le7vTx+b5U5mR3fUfqfLqpOOLI1H+TzGbNLK905tmdybSsuz6/j8PPjn4+P5PL13dopcoouPvYGWe1UdXNcpcCpMy6zVxxQcpNJHMh5iM8yxQe637GjHayNJcirfsU5b4p/gpuugykv3AkkyAUDQykRxLImk0Cx+0CUBgVSCUWWlyH78ABsZQ2vyDJFwAk7C2r3IEkygdqDhH8lbQo8MAnEkYqy7+C1YTU2IXOCsfEXkBpWxATh8DkmynEhpCjXsXX+Bu0vbXsU0uMpIZDNJPsqvwXhwTz5FGEXK/gDTp9SpyUO5fB0s+bS+O0/wDUatfdX2w95M5nkNZ4/wADgubWo1zVqK6ieC8h6g1Wv1rzZ5rbupRvoGOr6g9TeQ1GdrLkawcqMFwonkNZq3LLNOV31R1fKyWdOSiknHpfJwsWJ/Tnmk1cXymJUsZckZXufAx4p7YbVe4fkT1uWGn0uJyyfj3PoXof0bWzNqk8mTt2uEW38T6uP6K9G6jXThq9dG8bdxhX/k+w+G8NptBgjtxRjJL2XBo8Vo8WnjGEYJJfCNHk9RHBjttJJGfs1Jgc01CDm3wjzHnfNuSeLHL8WhPmvLZZxcccqX4PM6rUOTuUufcshRazUynJ73f+Tj63UcPbwTXalpNKX+xy8mSUuFJs2mKy5JOVWxa31a5Nel0ssrTaZ3PG+FWRNtV8F0x5VyzTuk0/gX9LLkfO7ce3n4SMVSlG65QmfjoY07SVIlI8lDBqIJbobl/HQjP9kq21/J6jJjSk0ujnec0Dy4459PG5LtI5V156cGt09t8vo1tafQYPrZ2nla+2PwJz5MWgxOU6lqJdL4OJqc2fU5KvfKT6OF6dYPWaueqz/Nvg9N6c8JKWOGbUQ6ppNexPSvp+EVHU62FzfKj8Hr0o44cJUcuumi1GOKH2qvhGfNlbaSLzZZNtV7mdy5Oaz8HKXt7ggX7hWgqMhQMtwVJSpqhs5J9CKd9BV+QCJIogEQT6QNF2QR9FRLsoCyE4JSAK1t7KXZKRFVgWSvlktFNoC+PYhS7LVXyANNsqmN4Al2AJC2C3QFkTKsgBEIiNgX7V8lrqgU/kJAUyIdgjCW7fJIXKr4AiKbIQCJstNlFoYLbJFq6KZUOyhslyq6BCtV2DaAJNUWvdgbkWpqii03YcWLUk3dBWVkWWKyQcXVNHhvVGheLJKUV7nuU1RzPUGlhm0zdc0UfMZpp8gI6Wt0+zK1RgyR2ssrISiyHSICmHBpdkAbZoaUygIMOjUYtWNwS2yT9xRcWbHrfD592JRs6sWeW8HnaybWz02KVxTQIbSIkrsllWNI+kfoj5taLzktHknthmdxt8WfpDSy34VL+KPxn4bWZfHeRw6zG3eOd0vg/WXonykPJ+G02pjL90Fx/g+P8AN4+vevr/AA/J9ucd2aoCSY+cbSYmR48e7QdEskgSKNtAvoqyWBH0Ui2UBXuDKIZTAS04uyrHONoVOFdEETRbAaaLTsYBZLLZKZU1V2QlEJhqEJZLCIQloljAJZZCAebLb4I+yJWUCWugqVANAW+gZKyyFCpRAkmkP4AnGwhFsJPgm0B2n0QEUwXKi07KLIQgEsrcWDRQcS7QBVi+k1ligZL8BxKkzy8fvMei+wAyfJcmBJpsqCvkbB2J9g8bEKa+gW1Rbapi4tNlQudp2Hj5iTKgMbfSJomVGXIuTbOLaszZIP4BKTjk1I0L7omeSpjISC4HJF/AEezTSkhM4bWEXFWaMEq4EQfA2F2EOyQUlxyIdxkaIvjkGUU+SioS4GwdiYquxkXwDEywb5M824s12muTPmi+6AqMxsXaMm5phxyOyaY0ETRS5iCnUixTop2Oi+BUHwGrRRck76KTaCu0C0WglyuSXTKj0SRkGmmimmBF0Gna4ACfZINpkkmnySPYDk1RGr6A9i4y556AF8dlNoZNJoTIC9xYC47Cj2TQcQ6FpoanYA0wZRGEcS4Ep12FZJIpcEF0LaoaBJWAeM045V0Y4Nrs0YmWB0nZlzR7NArJ7ijLe0bB2LyIvG+CC5p0VjlyMS3LkVNOLdBWiPK4DhCnyIwyZrhUqLAucLFtNOjU48dCZxadtEomOVdhuf5FN0RMB8JJ+4xCMbHLopiNWBtpBlWmCKS4KcX8BIt9CJoIrnkkoLsv3C7QwZ3KmXvXyFlx/AhxcWDDv3IROPIcZEdMilwk0zRB2hE4OxuL2Afj6GoXFMdBfJUFGKYX07IvwNjJJBkmtvPsip5YQVtivI6rHp8LlOSS/k8F6j9WLHuhgZvjjru5HPyeXnifr1Xl/UGm0eOW6a3JfJ849Req82rcseGbirPPeR8lqNZNynN038mHs+t8f4c5/enyvP8AMvVzk3LnyZZXObf8gR6BpkXHLPfOf/Tw22+xl2l2BvXyZ9VqceOLcpJGkPy5Nqu1RxvK+UxaWDk5Juvk5Pn/AFBi06axy5PCeT8pqNZma3cNg12vNefyanL9GDaTfszq+k9HklNZ5tyR5z094zJqNTCUkv8AJ9K8XpY6bTqKq6Ky0xVRJIshU0sKKLpBOl2XDVUSSYSQTRZAqiUMpEaGBO1lUNaa7BogFJ2XKNlrst8I0EuFBriIS57RdICLn2L4LS/2LSVgVGtyDr8A1zYaj7oMqSKlH8DIrktpAZ+n0U0xkl8APgAGEVVs1aPSzy/6kn9PFH903wkBen0eTUSShHv3Feo/NYPAeMeDTbMmeSpzTujkeqvVWLS4ZaHxLcV1LI3yzw/9XLUt49RPdu6f5BKDVeUzz1izZpuTcrbYvyM8a1Sni5Uldrox6lS+o4Vfya9IsaxR3tSpWkwpuCc5f6uTKvtXEfkz4sWo13ko4dPBve6aXSG6DSajy/kI4tLCoKX3TS6PrnpD0tp9Lhi5YYprlza5ZCuf6M9IafQqOolDdNqnNo9/poQwwUMcUo1ykuSYowjh+nCoxRm8hrcelxP7l/IQ/V61aTDKSatdJs8l5HzOXU5JKd1fAryWs+vK3kb+OTiarVxhaTV/Jqcmj8hqdn3NtI4Wt1jnbVg63W5Mk6nJte1mWKeSdL3N4aUsk8kmtxt0elUq3PkdpNFFK5R+46emwJR3UrQxNO0OkxwScqOqtTjw41GCv/ByvrVKk+BrnJw5aoYpmp1knJ8UYtRqXKNOXAOfLH3OfqM6tqPJLAzJkSV+zM/9ZLFK/YVkzv6dSi1+TBmzctWZ+qz8YvUOljmxvNgxuUpP/Y2+lvAfT26nVLdPtR+BeHU/Ryp1avlHqtNnx5MEZw43I8vm5+rvx1piShHhIXkyuSq6KyN8q+RNtHmdcFJ8difdhSdgcptgU5U+Qim4t8ktfIWLBsqUvyC2FGmwgItDYpPsmily+COkXW1ArnsaIQj4IBCrZZT7AtIvokWiPlgW2qLdUqACTQFNcFIJvgiavkCJP4Iy5TT4QLuwDXRUuZFIsAWiqvsNlUwAaoiCaKoCLsj7I0UgIFfBROuQCTdOyILJKLS2/BXsBAorspNE59hgtqkiiNuiK65KL4J/BOC0r6AFolFvsgA0SgiACk7Ctlc/BZdTBRkTJtnBqXVAlrkuo8X6j0n05uUUeZyp7j6P5zSLLik/weB8jhePO10WVMYirCpAyR0jNUUwqKkuDUomOVMfaM8f3WOgrNxLBkIQ1rONGkyvFljJHr/HZlPEnZ4qLpo9H4bP9iiykd5c9F0xWOT4GWFwUZNH3P8AQTzyy4JeOyTqUHcbPhT6PT/pz5ifi/U2nmm1jnNRn/B5vlcTvh6PjeT6dv11B7oIXOPJn8Lqo6nRY8sepI15F7nxK+2zzQDToZL9wLrojQCBNcA0wIURlMAigNxaYBgtWyrLi+QKlBNC5Qa9h1lSqgEvgiaLmvgFprsJi5c9AtEspOwJRGgoqy3EhhN0Wn8hOPILj8FQUeiwYcLktsmCm+S4tAsr34Aa+gZFWS0UAyXQXAMvwBLI+gHaZFIFXS9wJJBqmDNchCpRvopKg0TbZcAkC2gyQEIVZLCWpLkphAyJ16JGSDXySXIvG2Xuo83j/wAx6OvdVJCw276AkmVBx5RdO1RUOgo88oAnHgUm4zNERc4qymCq48iuFMdDlUKyqpDEwxcxE5FQzHL5KyxuLoYMWRPddFwi76Cl3yHBe5DVwTReWO6PXIaXBaXyXBkScXQ3E+eSZo82iocMiNCaCXLoXFoON2ahgckeBcZVw2aXTRlzx+BVOhJV2G0muTHjnXuaFJtGQrLjrkRdM1zW5GacWmAzFN1Qx/Jmg+R8ZJgwyEqfJoi7MyjLsZjbXZYH9dlMi+5WiUa/ghC0uC6MgGXF0wqQMl7oA5c8gqJeOXs0McU1x2AD6B6CfHYLaAKL9iSiuwE6CU79wFzVC1JpmiatcCJIgKMhsZGeN3Q2ID4hC4tXQxclAyQpjpci5xrsUVFfklFRkERQUxuFgsFSroDUmDkTdiPqP5GRna5GmFygxUrRofImatkF45+1jNqaszJbZXY/HJdWIKiqZpwuqFOPuhmPjgo1wqrYOeNrhExvignVAZJRoiSG5I2IbqVAHT9hsH7MTCSboYgGPoXymHFpknF10AG4LcmLadlXyDDlyWgIP5DGmI6oRliOYMqYGOSaZIyodOH4ETTT4AbFp9sOKozwlTNGNpogdjlZoh1yZLUeWK1OvxYI7pTXBr+5Ev5+10ZZIxXMkjhea87h0WOVTTkjznqP1RsuGKV/lHh9f5DPq8kpSnKn+T3eD4fXf708Pn+XzxM5dv1B6k1GrlKMZNRf5PKajNPJkuTbQcm65FuNn1fH4eeJ+Pk+Xy3sDquCkmRqhc50d3EyU1FCsmaK4sRnzRim5SpHnfNedx4FKEHbXuXR2PI+RxaeDbmro8T571DLJKUIP8HH8p5XNqJv73TOdDDlzZObtkTV5cmTUzuUm+fk6PifF5NRmgtiNvg/Cz1ElceEe58V4vFo4RaScqLpivB+Nx6PFDdFbq5Or0lSKa5IueylidksKKRNoZoGElfZGqDStWiiRTLfJf8ABKZdESLcfwFQVMoS432DtHyX4FtMmAdgMkMV2VKhoVTLSYe0tKkWJVJOidMtFSBq0rGRqgItBJ8hBUrBfdhE4ugFNN9AJNs0OG5Ul/sFq8ml8Zpv6nWZEppXHH7thV4cWn02J6rXzePEuarmX4PO+ovVen8hp8mhwweBXUFF8Nf/AJOB6n9Rajymdx3bIVSSfCPK6ic4ZGt189oSVD9cp488ou+Hx+Reljmy5ahGUmvhBQU9QnkySlwvtT7Z3fF6XU49Mp6PRb8klzLLGkv9xpjjajbjmlyn/daZu9NeB1nk9askVKGnunLjk7PjfTEPIeShPWZXBdyhGHDZ9W8F4TT6PTY4Y9jjFcKMaBjn+lvT+m0GGDeOMa6VKz0uKDq06XwXkw/Re+VKKRxfMeak9PLT6ecYfLXf+BP0N8r5KOCMsWKKb9zzGr1eXLc51S9mwNTqZSTlPK3J/JwfIa+UXXbNSJV+S1ri3X/Bxs2r3zdsHU5pZJOTd/gRHBKWTd7M0HQx/UdnS0cYYcbTxRk37vtCdNp6j2ka8OO8ijvS/JQeFvd/BpjbVviIrNhjGScJX8hrKoQ2sBk5xdRjjdfInWZHjx8JmXU62Si1CaicvVajUynU8zaCm59VulVsyTyy3Jptf5Aba9xU5LdfZKNGXNkljScrQqOJONydWKeR1cSOcnK7ogDNGMV+Tp+A1jc/oyfD4Ry8sueRenyvFmU06afBy8nOx04uPZyFyE6bN9XDGadpoZKzwWY9MuxKYMuEynk4oFysgFsHn5D755BkFioPdOg5quxUW0065Gxe5XIKofharkU0kFH7eGZGhbJp26YiVp8ETbVPgv8AkCkvklF2SyimQkiLoCfwV9y9iym+QLu+0REIBbKIRd8gWkyEvngpt2ASLsBXYVMCy0CuC7AjKS+S7IBUl8AvjsMqQANlPlBNEVIC8FdNWi50pFbq5KbvkC0+Q0LQzHJKacuUvYaLpkaZc8ilJuK2p+xTkq5KIqLTroCwosCdsjCjXuVOr4AolMiT7D/tAG69im+SPsnBYISPZXBceysrnGOSLUvg8V6k0ahmlJR4PaZHtjf4OB5yKyY5PtlHhMsdroA2a3HUnSMZuVlCMhVmkA+B2OQmXZcHXZuUaVyQGFhGmUN/i9S4ZUm6RgCxNwkmaR7XS5HKMX7GtHH8Rm34o2zrRaoKNsZpsssOWOSDprlCXz0FFfKM2faYT8uv1D+kPmn5L07gc5pyjHbI+gKnCz84foX57+i8lLx+SdRyftTP0Zp8qnBVzwfC8/j+ndj73x/J9+NVKPIuSodIXI5Y7wptFJouSBIJLkFp0EU+gFtOyvuXfQb7KknQFJ/JaaBplN0Axv4Bk2AmXdgRSRfDFsuL5AJw+EBta9h0XwC1YMLT5C3KinFlBLUKZZKCKBndhlNWApsifIUogSi+0Ayyn2KuS4LTAMloByIATV9AbWXZdgBymE+UXwUqTCKoroJsF8lEtFNWSmVYFbWTaw10QJhdMqQwXLknVyLHLxyCkVjQbVnk4n/Mei+wRZbTZcYUHRtMDBBpV0DDsa0krLiJHtEyR4bRSklyXvtUX8A42gMi3PgvplSdJsgqCqQyXKM6k9xox8oJWbLB2VC91GmULYEoVyi4J7EtFfgjTogp0xUk0xvQElwBMb55HrqzMnzwPg+KEoK2BljcQpdANiozPhjIZKByRd2AuzKw+U2wJckiWVS2mmFB8l8MiXIK045DVH3RnizRjdosQceA6TBSYS6NCVRC3yVRBaVojiXBh8MgQ04sLFO3TCnXQl3GVoB04+4phwla5KkvgAGAnTCfHYLTbJq4OMrJKPFi06dD8dNUAiq5GQDlCkL5QDI9pjIO2LTtF3XQMPSTJKCkSDTCKjLODXQMX7GucU+jPODTtEVCmuC1y6LadAJfAUHyVMqLVkg0R5QE0HjaJNIozyRMb+5BzVC48Mz6GuHIVAYWhtcGhcZBq+xV12OxcoAZtUZprmzXkjwZ8nAAQtOxybaE8voOLAdAaqaEx56GRddgVOPAlrk0NpipR5ApDE00LQa4At9cAMZHmynEBbYrLFNDpRaAk1XLAwTuMif1SxvsV5HVY8MW21aPH+Z87LdJQfR08fh679Ofk8vPjm16byXnMWDG6mtyPF+W83l1GRqMnX4ZytRq8uZtyk+RC+WfW8HxJxlr5Pn+Ze/yAzyeWb3W3/ImmuGaEu2xM19x9CT8eC232F1XIqbpB5ZKK5Zkz5VFNt0isiyTVHL8hrceFOTl1+TB5nzWLCtkZNv8HjvI67U6ybUXJRbA3+c8+5OUMcv+TzOTLn1M22202dDR+Hz5524t/wAno/F+nVFXlVAeV0ficuaae1u2es8N6fUXGebpex3NHoMGnVKPPyarS4T4CYrTYMOCP+nBL8mhOxSuuAk2uy4pnJSsiuiypo4phUyojaCYU4WFjikqsOiRRYgoxRNhcHbDoBVBwS92XRcaLBUoOhVM0PoBqyhVFONjdpTSqiYEviRG+ApccJANUVFWU2mglFsqUaQRIvkNfKFB4+WuQH48TyRtNWGtNlc0opyfwh2m0eWeB5otKC7bZxfNeblplLR+PxzzZ5KnNdRC41eb8ng8ThcZOMtTJcRXUTwXlPKZdbmjkzzeVp1t+DRPw+v1mZ59drIw3cv3Z0dB4/x+he/FF5Mkl90pcmdayPNx8LrtbJ5MWF44PlbuDoaP0hDjJ5DUr+IHfnllXEqX8mTJqoRTjKe7/JYZGjSaTxPjse3TaaM5/wDdP7maseq1GfJHFjg5N8Ulwji/10Miaxwkq93E7/pvVw0uoWbPBtNcNlR6rxei0+lhCM6nmmvubXR3MUMWnxb8mVY0ubRxsGp0eqTyrNBVy1dNHF895f6mX+n003KHVjNHR9Q+ajmyvHBv6fSaZxpajHjwTUscJWv3PtGKedY4bpJNrtM5Pk/JSnaxql8GpED5HXQc2oqjkZc8pN82xOecpStlxipco0iYYt5Pu9zZCLg6STE4oc03waIRruRUwyFsZjjTty4ESko/3GeeWSlxL7QY6OXUqKqzFqtTJwTTZjyZ5cq7BwameKbb2yVNUwq55ZPt99AWpW3J2TE4zdSbXxRnyupvkCnkk5NJ9ASm+gJtrlEi7VgEm6JbBsik6pIyou7sXKFWw90r6RTbb5JYro+DzSg/pzfD6O237e55TDlePIq+T0OkzfWxJ3zR4vNxl134unOLsFKmR3fZZwdcUptS/Bb56K4KTpgDTGxfFAtNR3PopWgp6jfZUuXZIstcuiYKTvonIeXG8bp0BfNAWQiJQEIqstsoAuAGuS+S0uQDaisdPsXwiSbbK5AnuS0SgXSYBpoptXYNou0AS+Qt3HICI+gDbIC+lRE/kCwgbCh7gRMvspr4JHh8gVL8AhPlkXIA1bLf4Lr4K5QFdFlSfBE0ASCpPvopLgkl7XRRFH3CK3NoifHIFkvgqy/YC7JboEuwISimyN0UXwWqBKnKoWVknW5VGDSZ5/yOXcmr4Oh5DM6fJwdTlbso5Wtjy2YXFHS1C3I5+bh0ixkqQNMIGzpDASJZJIlM1DD8b+2gxWJ12NNsL4JuSKKkaR2PDaipqDPTYJXFM8PosmzMmnwev8dlU8Sdlw10Y00Sl7FQ/aWjOK6XprWS0XmtPqVKts1f8H6x9I6+Gt8XgzQmmpRR+P8AHLZLd8H3r9CvO/1HjP6TJJ7sb9z5/wA3x/n2fQ+F5Mv1fYJLgXJMZFp407AkfMfUhUkymnQUmrKbTVEUBC2immgKaKfRZUuUAPYLiw+i00AlqiXQ2SsW4gCVFOw9pEuQLSJIspgV2C1QRAyWy0E0UwKIQqwLa4BcSWWmAqSp8gtX0PaTB2gLUeCNUG+GDJcAAyrLfALYF2SwXJUUuQUx9FA8/BLEQRTotMp8lFWVZdA0ATkgSUUyX0ObjGpX0KgqHYzy8X/mPR17TaXtLss6/iaU01IZGnHkCabLg64MoHImgYS5G5ItxER4bIDb5RbVqi4q0U+ChMlTHYmkhUwsd8DStNcAyiHDlIJrg0jJJUWuUMyREXTolFvsqa+0OrVgP3RKM90x2N2Jyx54JCVcEGlvgCToDcRysaWI3aAkgyAgYv2CoBrngOL9gqqdjIoPbaRHEJqvcbjFJDcZYHxfBcuAFYaXHJdEjLgL2BSphWAL4YUZWinyDVMgJ9lSXBLJ7gCuAouypRt8Ax+10AUoW7Aqht2BJMmLpbXwFje3suqXJKIGp7kDKJIh8MoWuAi6CSArHIcpJiXF+wSbQDSpxT6JvX5LsozSjJSI2aZxvoy5E12QVKmKboZaYE4onoFjkaI0zHG0zRjlwNF5UIaNL5TEyiMF45Vwa8ck4mKuTThKGuNhY7TRI9Fvq0A100Zs0KY2LfuHOKkrAx0VdDZxoVJBTMU1fY59WjKuHwOxyvgGGLjslF02Wl0ELaphrlFyjfKLSoCki6pWy20kZNdrsOnxtzmlRcD80oxg7PN+a8zi0qcd6cjkee9TXuxYXf5PH6zVZNRlcnJ8nt+P8PryTa8Pn+bzx+R0fMeZy6mbUW0jjyubbk27LcfzZHwfY8fi54mR8jyeXru7VNf7E4SI3xYmU1dWdMc1zfwKm3ZJzXdmfJmjfZU0OqklBv3R5vyubU57x4lL/B382RSi/cxTjG/tjQR5fH4TNlnuzd/lnR03hNPiStJs67/bVgWXAOLDhxRqEEmG5SAb5LtFBMiBsJNEwNg+EWxcQ0yg1fwEVGLq7LDGjiPXIuCVewcWXDUstcE4JQwMVXaC4+QIpBUXBGQkkTootpfJS7LKoAnSQuRcmygFtgS7GuPuC1YC5TfRfaJKBIR5CYqaUe/f4CxvDjkpZX9vYnUZ4Yv3yS+Dja/yON7lvtfAMdnU+aj9OWDBDbB/HZyMmpnb2ul+Dj5PIJ2oRr8mWepyyb+5ouK6+p1WGD+6bk2ukYsvkGlWJU/kwy3SVuXHwKk0n+7kuDXPV5pup5KRIVsdS5fu/cwzzRjza4+RK1ssknGCde18UB2/HRlk1Kv9sez0W6ctsFH7V00eM0C1Ed2ow5M6afMsMo5Uv5j2drQ+azw5yLBq4Vy4t45L+YshjreYzx0+krDP72uTz+HyWWErnJP5M/kfLw1GdxS2L4+DFmnGcftdfk1B1tX5L6seJGF55TTRylOW5qx2Oc117mhuUrdNFPh8cCIZ3ur3GvNCUad2Ew3HJfLLnll8mXeoi3kblzLgDVPJfFsRKb5pgZOJXGVqhUpNrgBrcv5bF5N0eJcMCcpfTS/uu7KlOUlzbf5CGYJ7ZN2DkfL5uwVOSTXBSt9gS67IlRcqfSZXQJEtVRFJLsipqy3tcVxySqjdsq+Qkik0mRYCX8cm/wAPneOVSfDZjlb6KhL6ckzn5ONjfNyvT2pcrpkMnjtQp465ujRbbPBecr0SqbaZNyuiPkLHBL7n0RVp2q9iVxYGSS3fb0FB8UyKONhxdAJUXf4ZKGTk5O2TGldsop2wDkvu4KKTssCmU2iwWrAJclc2WuCNtsCPspO2WVFpMC2qJSfsSTsiAHa93BVDK5sGmBfsQnsWkANlltUThAUnyFFgvsjdUAy+AWRPglgWk0iU/eglyr+AW76AhErIRARoiiqJJkT4IK6LTXuVVko0CVMklRStFSdgXZEweuy49dgGQq6K3ICPspqy7RALrgzarJtg7ZolxGzleRyOnTLExz/IZ+GjkZZbrofrcjbZls1EBkVxZztTF7jqNXE52qT3FjLM0AlbobTuh+m0++V0bgTjwt+w7+lpdHRwaV/9ponplGFs1Kn64M8e2VUatPpJTimvc6Gk0KzTvadeGlhigkol+1MeYzaScP7TNOLj2ej1cDja2CTNypYxxbjK0eg8Dqt1QZ59p+6Oh4iax6iLvizaY9nil9oVmfSzTguzR7EEt/J7P9LfMy8X5/EnOoZHt/yeLq+hulzS0+qx5Ytpxkmc/Lx9+crp4+7x1K/Z3i86z6eM7TtI1TXB4r9MPMR8j4XT5Lt7Eme2nzG0fB65+tsr73PX2kpEgWHJC5dGcbWnyRtNAK7CGCmU+AgZdEFNkXZREwDojRE+CwAnHgW1Q5i5oALLTKploCEIRoJiWqK4JRHwEVIEtlNADRHaCBkBFItMAptroBnBUkugIyCsAJIXJD2rVgSQCKLXAe0FqmCr3IrvkEllRfJaZRALslERG6AojSZCPgl9H9cuLG42KihuM8nH+Xo69mOgU6I7QKdm2RumLupMMXJc2UG5WhMuGxi6AmrZL6BY2W1YMOBi+RAqUWSHYyfQtcMDRja6GPozwfI6Ds1qYHJ0ZJcSNs1wZpwtlomKV8MrLF+wCi4uxy+6JkZmr4AlFrngbL9wPfBFLbJF8lzVFLsFN2ui1Fl42mg1wEKcGBymafbkVNJA03C9yGOIvDwNXIC3Gi4sOUQdrRQyErGMzxlTHJ2ASZYL4ImgCKZE7I0BVlp8AtclpcAXYM17kdplumgBjIYlYqqYUZE1cXKLBsNu0A0wCiMiuRcRsQC4L2sqg1yXAsKiUEMAPgKy5IEArKlBMssDPLFzwLyJo2NWxeSFpksGL2sLHIvLGuBa4ZkaoclyQrHMdBpooRJPdQ7E6JON8oqKoq40wdjF0IxPlIfFoAJcOx2JpoXNWuCsbadBDMsODNJc0bE1JCcuPnigpDQULRe1hJXwDRwkGuQVELpdl/E/RxoHLOMYNtpGTWa3Hp4OUpJV8nj/ADvqbmWLFLs6ePxdd3I5eTy8+ObXb8z53BpIOsly+EeF8x5rPrJS+5pM5+s1eXPkcnK2ZueW22z6/g+Jzx+18rz/ADL3+RJNydt3/ID76LYDvs9vMmPn23+jbBk/kpZPkDJkXyaTUyT44szTyJK2L1Oo2p0c/JmlLtlNOz53uaRn3Sk+WCvuthNNIIk/5FsJ9cg8NFxEtVyA2gmuKAfZcNRkIUmMXUf+C4sjjZIqhho4tjIgwfAUXyMQ6LW2i/8AAEWvyGpWMSjjwNxq1Yqx+Ffb2gJRZc/wVZoFFoNcik6dDIpAE1bJL+C+gJJ23fBKLJYu2mFf4ZRbplOkSwJvngA2weCo8j8eNNAIfXQjWZ/6fTyytXSN+1XR5v1dqHgxxx2qkBwvI6/LqMz+6qfFGFybb3SszZ9TUm06X4M+TPN9t18FMbZZIQ7aQuWphFOuTC8mTIuW6XtRItq3FP8AwNMPy6mck0lX+RE5ylGpSkufYu3GNtpP5q2DG73NOurbGriJqP29fiKuy4Thj/fKMX3Ulb/2JUFzvk18LgkMmKLf+lBt/I0x1NJHBPb9JaPUSftCTwZV/DXDA8nlljg8c1v+PqRqUf8AK7MG/Tykt2JRfzHihOvnkUa3bo+3yTGiZTab5QMc84rapMy/Ue52RStm5GWqOWTldnS8du1Euv2qziX93ubNJmcGlucf4KjU5NTbquXwxqyITLa39pJewDMkm+ULd1bYUFu+1OhM4zjKih0ZOuWVJ+yAd8FbmmAcpNLpsHdXaZIzt82SS92wiXZe5dcgJotVYQyMvwW5R975KjRe1dthR6Z4IzbzRclVKhbacnSpEjFMlVyiKvou18A/5In7DCDuPwLlzLgIt1RKrT4/K8cjqRlas8/DJKORNdJnb0j34lNO1R4/Nz+668Wnxt80XKb6Re5SilHhi5fbNp+xwdYtJsNcKwLfsEpNqjLQ4u3wNsTB0NfBKJYQATfFgRcBW2hdhKSAshFyQCEIRpoCn0Ui30UBfZa4K6Za5QF2R9AsuP5AtIl0EmiUgB3N9lNlvnhFUBCmrLougKTI2SiAXu4ouIJa4AJIhV8cFJ8gETgqypVYBp18MG/lESRHbfI0XYEnbDrgAaIREKsaCbXvZfAL6/ALfwJQbZVlLoKuLsoXnnthycPyWZJvk6WvyVFo89r8ttlGPNPdJin2W+W2RJtpLmyxlcIyk6Rm1calydzS4Fj0rySXNHE1r+pn2pFhhOnhvnSR2tFpa7iX4jQqSTceWei0miXwa1MY9NplH9yQrV4VKW2jvz08ceK2jn48DyZuLLNQjRYY48fCVl6h/adDJgUIs5urinwvY3ha5mq5Zz82F5Hwjp5YjsWKH07ceTpIy4UtBxZ0vBeKWXNuceEPcN+VRjH3PT+P0sdPo1OX7mjWowzwRxKorpAJ+wzVZW5uuhMOZAMj1YvJOnx2NS+0z5XUiauPsn6A+ZyRc9Dly2l9yX4PvmCe6CPyJ+mXlHoPVOnuW2E3tkz9X+Iy/V00JXdrs+J8rj6+TX2fh9/bjG2SQqaQcnxYqTPO9auCIpyXRVk0GDPoifJfYCi1yFt5I1QFxCBiWwKbsiVldEsC5RvoFxoJMu0AtoCQ50LkghaZCPgqwiyFWSwJIHsK0V0BRUlZbIAG2mWFwRq0BVraTigWnZOQLoGUbLT9ixAlxpguLsfQDqypQU0hbdDnyA4X8ASDI+QJWirYBckbsrcgXJInXontz42Mx90LXAeJ/ceXjPq9HXs2XICdDOGhb4ZvGRvoCaC3cIqTsCouyTXAu6lfsNb3RIAS5GLoW3RcZCApdC/7hj5YEuy4CXQeOVSQEVaCquSh/aFyjTsLG+CSKYTKPAEXTo0JbkJyQcWTEBONq0KpqQ6LsqUHZDS3G+wXFIPp0UyBabiNxzti5IqDakiK1r4BnHgKHSGONo1JqM8E0OgVKFEg6AauSSjwRMJsoTKKLg6DcbEzTTsgeuSNUJxzG3YBRfAS5AT9gogXRAqKaACXZSC4ZdAU1Yqaa6HAzVomLpeNu+R3DQhpoOD4QDFGgoNXRcXaRTjXIDVyFFCosdDksFcE4GbSONAAl8lKNhtURNIBbVFkfJAK3JMj5QMkUnRArLAzz4Ztkt3IjNj7IFRdj8XyZ4qmOxy4JKH1wVRcHYbVo00XF0x8HZmnaDwz5A1RXJHH3Lj1YS5CBQbSkVQS4CAlD4AlFoc2o8tmLyOuw4MbcpKy4GTzKHbRxvM+cw6aEkpc/g89531Ct0oYZV+bPK6vV5M8m5SbPd8f4l7/AGvF5/lzifnt0vLecz6uUoqb2nHf3O27YDlfsRM+v4/Fz45kfH8nl67u0dFNESbJTrk645aGgJ8IueVRTMGq1STpM1iGZcsYp8o5+p1VpqLoz5s8pSYlu+x9WbRynKS7Abd8lrojLOU0ceEW5qugU+Oii4ajdlELGGqYNqwmmwdtMgjVlVTCJXFg1VcWVYfG0BrkGrixkEDBDYA1aQcAWl8B4+ACHYhL4GYpFwPlVWKdoa1cQZJ/BQKtuxy4VgJURzpUA6clVipStFKXFMpckn6I3ZVv5ZbVEoonJJRC2kAGJoxvjsVtIm0AynupHifX2RvyGPEpcKHJ7WPPLPHfqHgrU6fUdbo7Sac/tePkqkDwr2pL+A57Xw6YG7htcfhEdMXFPcuEr92XNRT++bkDcpUtrCx4otvfKqJq4GWVJfbGvyApSl7WHiUJSdXx8gzk1k4pIaYk4yqurJGMOLTbRHNOUZe8XaCll3u5JJ/gumCyuH0GlBL8lrFpcvj5N5l9RdIH90HXKZmjiWPNuS4fsJTGHPBwlYuDp8m7VRTbkzDLiXPB0lYsNi+bHRdmfGxt1/k1qY3YZcV7jLV8mPTTqdX2a5NOiA1F3asGVu65ZITkuGMjw/yyoTFuuS7TV0NyYMqhvcHt+RMaXuiiJr4oj5Ce1roFRQES+FZahcvgKLcOiXyExf0mm+bIo/dT9g/qtR2pf/vLlk+qqUYwr4Cgkq6BavoOm0VFNvagA2stKuRv0M+3d9N0Ld9PsirSsrp8jY7XhabSaFIgGS90dDxWotrFNpIwOLd8l4pqElJdnLy87GubjvySjJU+AlT/AD/Jl0mX62OzXGHFnhsx3hb49hsUtt2gJP8ABUf+CVoyDXuMbsVDkYuGSqLayqd98FqSfsVZkQhCrKCjaCBT9wotNgQquey6/PRAKfRTCJwBGuCLhMpvlFgRcl17lR7CvigKZXJbKQBF7WCE5N1+ABISKaKl3QBKmRoBWgkwLqiuy74KTqwKBV2EmQC7JasolAGuUV7lckb5oAm/YlcFJUSUvYCmgAuX7kYFXwDQTAdtgGnwScqhZXSEaye3E+SjmeSzcujhZ5uUmbddluT5OfJ2AKXJt8fp3KSl7Iz6bG55EqtHR1GWOlwbI8No0mFeV1H08bhFmHxellqMv1Jc2wIKes1KSdpPk9b4XQKEI1Hn+Cod4vRbUltZ2IYFCLl8GnTYJJKsfsM1aWLA3NVZdHH1eZ5HsSG6TEoYXKuUVp8f1J7ukM1GRY4uKOkYtY9fkpNI4+edts1avK32znzlulSNyMaHFFzm3XAeeaxxo0w2Ycb45ZknH6uSu7Okhrb4DA8+Vza4R2/IZFHGoL2B8ZijpdBFVUmjBrpylk4fBaaz5HbZMa5BXMuR0FRGpBXwZdR7sfkdIy5nZMVNBneHWYsqdbJps/Wv6Z+UXkfAabO57m4VwfkONKXJ9+//AE8+W+r4qejlL/0p0jw/N4n1+z2/C6zvH21rhipIbdxVASPlPq6RNNcgp8jZC2ubQNW3xwCptMq6Bk7Ip0cl8UE1aM0bsdCfswVbTRLovcmSS44BFNolC2mnyXGa6YFyfwDbCVMjQRUW32Hw0AyJ0ESUBTVMduVcgNALIHRKAAnYTRVAC+CrDaBa5AhTJ0UwCT4Ku2UVzdgXJfADbQy+AWrEA7ii3FgvgohCWROwgGgWqG7SONgZqZGmx7gkSkTqfhHKopXuGf4Kap2eTj/Md77OhzEXNUFjfFA5GdERFNgqQMmQVJjIddip9WTE+QDmVF00FNe4EX9wD1yrBkg8fRclwagHH8BNWSPYxqiwTHw6oOcbAjwxq5AXBU6CzQ3QtEaphp3GqA5kpuE6Y3epRA1sKbYiEmjFphk+wVLkknaFStAOKqmBCQyrp2A7EzRF8GXG6NEXaESin0Z5XFmjr8gTVloCExm9e4hqmWuSDQpJoGaATGLlAZ5WpDYy4LnBNA1QDY8jEhUJcDYuyg10U1ZCwA6dF0E1YPQop8Fe4TVgtURVSVgpNBxLcQLhIaqlwZ+Yuw8cuQG7aGQ4KTUikmih8Gvct0xcHYxcgA+RTtGiiPHYCE0w6sGUOQk6AXJC2uTRJWmIkmmQXF0SaTTBfRcH7SAzZINSspOn0acijV3RmlKN8NP/ACZ9DRilfsOXKM2GS9jVj5Nbqo4JxYn6bi7NkUScOGArFO+DRj5Mji4s0YZpIFOrixeXJHGm2/YVq9bh0+KTnNKvyeJ9Q+p428eGd3+Tt4/F13+Ry8nl58c2u95jzeDTxdTV/wAng/Mebz6vJJRk0jm6vW5NTkcpSYjcfU8Hw5x+18nz/Mvf5ElLe/uYLaSBmyqvo9/Mk9PDbUT5Y3HFtWUoJLcwp5FGNmsQT4V2ZtTnUVViNVq0k0mcvNnlkk+TUjNN1mqdUmYJyc3dlzbBNRLUohZP8FZQKMSKN8hIAXHkprgMurQCkiUG48k28ACn7Ea9ye5b5IB4I+imXfHQwVFFtBQLZACDRX+AkrAtMZEWlQyHIBPkuDolEii6NKbaqy3KysS/yRqigbJ2WlYVUAO0ZFIpIqVgSdAx5aLlDiyQTsA2uARiVkUeSaAVv3DUbKcWpIJfDGgoql1ZwfXWilqvEqeOLlkxO6XwegXXDKlCMoyjNXF9mdJ+PjMofe+eF7hQx7p7Yq2db1X4qXjvJ5GltwZHeNmDxTgtS3OdJK1x2TXefsK1GOeOG2cdtr2Zmxr6cdik2l8mzyGaefM5SSSXSRkffRNUUXtbr3BlzyTn4JVjVxSRdFpfklDTB45e1EzRcsfHD9gYva7HpqUVRUscuMk5OGTsyZYve+TdrsLWRZEr55AzYlLEpx/ybjFjHDhu2aE1tt8md0Hh2uSUm0jpGaavtlwa9PNyVWZZpLI1G2goS2zXNFZbWnfYUW6q2gINjU0SC/qTkqnKTS/IHEmX3KlXfyVODUmrNIri6CUfewVFOQbjKNKS2pgR18gPstrkqm3tAPbxdkalHlpoPS/uqUkq6bVjW4y1G7PJ7K7QC9PKNtS4Q7HDG5OSk/tV/hmTK1uf07cb4vs0YVielk55JLI3xCgAzZMspPZKST/Ipvbw+WRuSbRIxlkkorshqnJ10MivtT/BMuN457Zd+5W6KSQVFy2gZY3GvcjXNpjO8f8ABLzqnePzLFPa32diOS4XZ52canGa4o6ugzfUx030eTzePP114rY3ZS4KLlx+Tz2OsFG0rqw+bsXjbqmFuZKpi4ICnZZkXYLv4LLStACpfgOLS5Ba4IroC23dhJi23dVRLrgBt2SmLjLm2Owp5f2gUiXRJKnTI6rsC7IyLojApsiZaRJKgJZCiJNAEC3bDTTj0U0vYASEZPYCufksnsQCEKKsAiJ0QgF2SyiAWpEbv2BRYEK96J/kq6YFtESoid+xG67KJKjkeXy1aTOlqZxjjfJ5vymfdJ8gc/U5N0mxcFKTpIF3J2b/AB+C19SXSAdo4LBhcp9vo52vzyy5FFO76NPlNQktseEvyD4LRZNVqozlHi+DTOur6Y8a/tyOPL/B7rxukSSTiK8NoY48MFtV8ex39JpVfC9wB24sGBvizz/kc0tVqNi/ajuedePBi2f3M42DGl97XLNc877ZvRcYxxY2vc5fkMtukb9bmUbRwtVl5fJ3nLGsmqk/kHR43TySfCKT+rk46H5nHHDYnwdMRn1U25VZv8Ng+pNSa4RzYXkybVyei00Y6XRrj7migtdmpbU6o5rnudsHU5ZSn2DC2RTYRt2NSrsrDHlOwsjXsFhGaRlycjc0vuoXIikST7Pqv/6fc+3y+fDf7luPljPpX6AJr1FlbXUas8vy/wD9bv8AF/8A2R+nMEn9NL5VlzZNOk8Mf4JNHxn2i2RojZLAFxFyiNbBa/IUnphIkkVu/BFGrsOMgIkkAcuQHAFSYcX2EBzHokZu6YUlfQEoNAMq/cqvyLtrstTCDotIGMkwv8gSkDJc8EbLTXuADRTDlywWBTQLQRGgFtckoPb+QWqAqiyFWBKKLspgRgtWE+CqGhbTvoCmhsuCmrGilL8BJ2BKP5AtoaYb2VKkCnRJuydfsWe2Bqhc3Q18iJuzzc/5jrfYscuQsnViIyqQ1yuPRqIEpqymywKkrX8Co2pr+R3aAaqSCtHcBNVIdDmBW3kIPH0E1ZIIYomwtR5G1aKaCgrAGhuPspx47JF0wCyrgCL4GSf2iE/uAXqYWmYXB2dGfKM8o02Yoz9AyVjZoCPfKIFU0xuN2iTiqFxbiwH20+hsJARa2pldOyjUuiPkVjn8oauSoVkiBF8mik0JnCnaYFpjIS/AmD9hqVEUxMpw9y4O/YcoqgjK1TDiw5w9xb4VgOhJNdBCISGxlwNBWUym+SLkCWTtEaJYUNUxkWARN2AcoXyL2uPPY/G0+y5xsBeOTs0RViFCnY7G+eiwFFUMhyVRceACov8AktK/cyeQ1mLTwcnJcfkUaGk/gRklGH7pJf5PHeY9b6fTOUIz5XweR8r651OdtYW0n7lnPV9Rm98x9R1XltJp4t5Mi4/JzY+p/HZM3045Vd/J8Z8j6h1eXd9TO6aOFm85lxT+zI976pnb/wDHtcL8mSv0rDWafJh3xyxpr5PLep/V2DxkXtmnKPtZ8w8T6q8hDBsyZ3yjn+byz1sHklkcpPkc/Hu/pfkzPx6PX/qRq8rktOkn/wDcB4f9RNdiz/8Axajtb5dnzmeLbnb5X+Rrbtcnpnx+M9OH/wCR2/QngfWPjddCMfqRjN/LPXaHNjzRU8c4yX4Z+U8Gqz4Mm/FklF/yet9O+vPJ+OyRhkyueNdnDv41n7K7cfKl/K/R0EMUL7PB+k/1B8d5FQx58mzI+OT1s/M6L6W+GaMl82cPpZ7j0Tyc2flP1ChGLlJnnPM+bxaSMtsk2vyc/wBU+o4Qg4Ycybf5Pn3kvIZ9TNt5Hyejw/G67uvL5/l88TJ7dbznqbJncoubin+TgvyGLI+Zo52txZdRwrM2PxGobve6PuePxc8TI+L5PN13druw1GNqlJB/Vj8nEno8+JXFu0Ljk1eGSc02jpJjluvRQTk+rGpRicnB5RKFTTRo/rYZYfY+V+Sxdac2ohBcnL1ut3ftkJ1E8spN3wZZLsYmpkm5u7Bb/BVUXtv3KmpLmitv5DopliKSoukUW0aRaLaoFOkE+eQIiyIqQE4L4oW2WugKm6ZESavgpcAXStooNV20C1z0BIlt8kii6XwQVX5Cg/aiJfgOMa5IKfYUft/JHG+QkrLgsOP4QNDcUSBmBU6Cmq9gsKV2MnFMuhWOFm3PpIrTKfT+DNB7faw55ZTjtbdDQpAyiM4Km0lZQLVqiQxVyFGSfITyJgWo1GwXwRyv3BbICXYSiu2Agoy5ogakqJSJHlFO0MHH9XeKj5XxUoJXlxfdD/8AB8v25NPKUJRprh/KZ9mhkW7mP/J8/wD1C8S9Lq467Txf08zufHCZh046/jyytyuT5ZJR54YNN+7/ANgq/IdQ1z2XVfkF8fkuIFkKv8EtLsCPrkvFP2plbuPgHc3wnRfwPzRUoP8AKOWpSxZJY5cp9HWg3KPJi12Ddc1Sr3LKzWLPBLld/AmLf8G1qOTCmmr9zLKNOrOkrnVqbbDftb5FpUw7tUa1lu08041Y+L2SUu6d0YMDpm2EriA3Pl+pLdsjH+CqbjaoKMVVsHalKxoC7fCDyOc63PoGVp2im5OmVFvgKPDvbYtN/wCQ/qScfuXXuUS2pWuAsk5T7ATsjaToCXXbtlylf8lNJkasAm33RSbUotOgkrj2D/gA5T3ze4pxS+A8sIY4wayRk5K2l2v5FuXsFi746K3S+C4Ouy7jZAOTpVyO8fOUJ0/cClVIVkbg00+jHfOxqXHo0m4KS5sm1+6Mni9Q5QSbujfKTfSPB1MrvLpdFByjQBlqLToPcLi7ZbdGVMsuLVC1bCUknVDARTbu0RSv2L/wSiuZdgSX5GIHawAf8m7HOMMFRfLMbRE2vz+ACck5d8loBLmy0wGJlgJ+5d2QFF/dyFJpgpoqbS6QBXRfsLTsKLKCukSymyAWmU3ZCAQhCARVzyC+wgdvwBEwkDVEqwC4+Snz0yOPPJG0gIlS7sqV2XZLAEjLbBb5AtNoqcrRYrU5FCDfwUYPKZ1HHV8s83qp7p2bvJ5/qSf4/Jy3c8iiiB2lxvJkUUuDdqsqw4XCPHyTBBafBvfLaOVrMssuZQT5Y0XhjPV6uEEuNx9E9L+JcYKThwjgej/Eb8kZzjz/AAfS9Dp1ixKMOy6mA0+FwyJdI9Co4sGg+s17GHBp5KDnJcI5fl/JZcn/AMPjdQXD5NybWa5+vyz1WrlJ8wT4EZ8m3F3RouOPFXv7nH8hn5pHp55xy1j12Zybf/ucjVZG5NJ3Zo1mXu2I8fhebLvlwjpiHaXGseLe1yI1L3SNep4TjFdGfFieXKorlmlaPFYE5PJJfavf5NPkNQnST4HZYR02mWNM5mRyk+SUDf3W2asMU0ZIp32btPH7TNUajXuKzTodJ0Y9RLkKXPuwW+Cm7LM1S5cn2H/9PWijLPl1LXN1R8h22z77+gfjp4PESzyTSnLjg8vzOs4en4nO+R9mhxCNKlRJSVUCpPYl8IXKR8h9gUkq7AbopyAbtkoNOy7Fp0WpEBMFoLsprgLqRL7Aui1IC3EpluX4BuwJbRakymUBbV9lOPwS6/Jalx0EArXuGpcFPkpoAkyMW3TC3WASI0REAm38kaLuiXYAkZf+SnwALVAP+A3yigBsqy2uSqAt8kKfBafAAyQN/gN8lbQBl0VSZbA5+BFRxaAlYxtsppMdT8Se3NTsVO06GJ0BkfNnm4/zHa+6U+HY2EtyoTMvC+aKg5BR5KlEKCoAkgJx9x6VgzRcXQ4eV2GlTAxcSHte4iLiMXQtKhkDQjRMb+6g64Et7ZAPlwLb5CTuIEgCvihOXjoOPPJWRcWBUZXEGa9wVLawpSW0yEyjYjJaNLdsVmiqFgHG77F5o/BIvaxvEkZC8UmlTG9iZKn/AAHB37lBqxsJAVZKaAcmHSkhEHY+PCKFyhtlaDSC/dEqqYQUVQ2L4FroKJAz2oTliNI1aKMiTQadBTjUgCKNSv2DQuIYBppqipRAUqdDE7QEiuCSiTot8gRdIODfyDRIqmAxokVQcS2qVlBY/wAhycYpsx6jVY8Kbk6o8z531JDEpRxz5LJqWyR6LyGvx4Mb+9Jr8nzP1r6llKUsWHJ18M5fmvUGqnvf1JV/J47X62UpynKVtnXx+O2/rh35phmq1M5ylKU3f5Odq9fDFC5ZEl/JzvK+XxaeEnOR4fzPnMmolKEW1E+hzw8Hfk/XovJefc8v0cM/xaNni4ucfq5Hcn7nhfEyc86t8v3PdePbWCKv2NfVy21ulladJmnHlmsSbdoxJcmuFPEkMNpGq+7JaFtMPWNQmvyLU9y7H1NqyJtO0+Sexa7L9TTsGXJhlvxzlGXymdHT+f8AJwg4PUZJJ+245naJTlxFcl+svtLbHXwarWarJbzTb/mzueP++KWR8o4Hjr00XPI0l+TRg8vpVkr6yuz0cXHn7n7+PVQWKK6TYacb4qjz8dfbbjK7Nmj1e5ffLg7RyrpTxxkVLT45LmKKx5oPp2hqyRfFmmawanQ45xdJHJyabNik3BtI7upk4qnwzK5qXDRUcqGeS4yqg92PJ+1mzJgxZOGjFqNHPG92JukUE8f4YtRX5EvVZsXGSN+yHYNTiyLnh37lFNASZqljTjceRMsbCF/kl/gNx2oBr4NCdotddlc/ASAtEkmUuwwF7GEo0gidsAGi6CcSknXQFUXX4Lp30TlcUBcY+7L2pk7oOuLAGMfwFxdFxYLTcn7AXaVoKPBSSotdE0U07Gwte4K5YXRA3FKnQ/daujPj7HpNRKKsFuiWSSKInyFNJqgUmEnwAEVXsRuvYuvyVNUrAqyLsqPNhOLAK+Cov7/5IlyUv3EwacboKVtCItfI3G9322QBGNS+RvkPGY/KePyaScE96qN+z+TRp9PKTujdHbijXuZTcr4J5TS5tFrcukzx2zxScWqM0XZ9H/VDxEdTjj5TAo/VituWu5L2Z84UdvfbI9PN2LaKCrgF8EVSjbK43Nd0FB3ZW1L+QBlG3d/4IuPYKinzwUNwya6LzRcoNP3FRk00aFJOP8BHMxYnHPs3bUwNVi2SdG3W4fqYrXEl8GKGVZcWybqUeDXNYsZHLkZjdsCcKkyRe1nSVitHTNOmyWnFoyxaasPFLbKypXQjJv26DX3fgTjknDsJNp9lDZwe3him2uKGwk/5AyLtliBi77RU0079iov8B7vt5RQX2ewMkn7UROPCS5JbumBF8FkSJx8gWnRO+SiJ+wEk7lfNlBVyVwBT5GQe1fIBEDR7kLmr7DJOpRVPkBnis7x6hwfzweghSim75VnleYZFNdpno9HqFmwxbauuUePz8/118fX/ALaJOxbi0GU1+TzOxdbXYcXCmpXdccAyi30rRFGq/ky0dGDjh+ptbjdWJu3fQ7601geHuF3Rna5QBp0XyATcyUMTbL5AjIPf9tUAMmTtFPkuP5Aluim+C1yUBak+rCS/IH+C02iAuSSZFyrI1wBapKwovkVG6sKL/koZZLAstMAo9sjZVkuwCKZLJ2BOyufZk7K6Alkt2R88lXzTALcy00+0CT/IBS+UCmQpARpSlyTbUqRE+RnfJQO18v2OZ5XOoQcb7OjqMijil8nlvKapTm0BizSc23Y7QafvJJdCdHhebOorr3Zu12RafC8ce/cDL5HUqnHpewvwehnq9ZGbTpPgy7J6vLGEfnk996T8a8bhceq9hg9L6b8bHFp1JpWel0+maSoDS6XHHFHmmb/r4dPp5Tk0n7InsrF5fWw0mjeKX/qS9jy8E5xeWSp2bvI5/wCs1Lm/2t8GLVTjCLinSR6PHzjl1WTXZdsXycDV5bt2bPIZ7k+Ti6rL7HpxzpbbzZqq0dNRjp8FLsz+MwOOP60/9itXlcs1excA5J7pd3Z0PHYPpw+tLijJ4/A8+ZNftRt8hnUIqEekVWTW5t8mrMqtu7BlLdK67GQQIZijbNmPiInDCqY/I0onPWpCM8+TLkdjc0rYl8k1rALsJrkpcOw4xcpUuwNfhdFk13kMWCEW25LhI/VfoTxkfH+G0+BQ27YK+D5R+iHpV5878nqMdpKoWj75hwxw4YxSp1yfJ+X5p1frH0vieK8z7VJvgVJ8h5HSFN8nje5TfILfITXuC0BEy0+QaotMBsGFaFJlp8kDJRtANMKM6DVMBJA3DlgPhgQhcfclARJMjVFFOTAstAxdkYFun7AS4fBGUwLUi07AaJdAMssWpBKdgWy93FUUUBb5KohLAhT7I5FWBUlbBdoOynyAK6CRKIBKRWwsrn5Cq+mJkmjRYORJ9EvpJ7cehc+RvIiR5+P8x2vuhcbJiTUhkVuGQgrs1Ii0uCRVMYkU0rLgOCtATVDI8IGSsoDGuRzVoVHiQ5coQAuHQ2C5F19wyIDUuBGVDoyAycpgDjf2kn1YuH7hvsAONl5EqFbtsg3K1YCMiJf2l5EBJ8EordUiT5QHTGRMjPKJeOVOmNmrdCpQa5QB5EmuBUVUhkG65LcPdAMx8oNxFYrVj10AEVyOSsDovHIou6GdoWw4P2BiVRcerCpUVyvYIKMvYKxS7DQFvkVOP3Ma+GU+RVhK4CTKnw2Um7ILa5sOBUXY2K4ApFrhkLSsuA1yWlRIoNV7gXFOrMnkdXDTY3KTqlY7U51ixuTukfP/AFr5rdCWLHN2+OCyW/kTrr6zXO9T+qZTzyw4ZS4fLPM6nyEsiblJtnP1uWNtp22+TLjlKbttnq48WR4fJ5rTM8p55pW0hOfxM82OSxz5NOPo04Mji7R6Ofx5rXyz1R6f8pgnklOe+B4vPGcMjjKNM/QnkseHU4Gsqi7Pm/qrwGleZvDSf4O/Fcq8l4Vf6yPdaD/0o/wee8b4fJiyXyej06+njSrlI1U1oNONtQRmxtPs0xyw2qIGfyb/ANSIuEaQzybTy41yByq44AItdlLlGrSaXJOalJVEJoIYpy6RrSw6XHvyyV/AWs1mDQYO4udf7HivNec+tPbuBrp+d81bcccmkvg8/p9Zly6m1JpWafBvBqcu7U1tOh5LSaTFNT09f4NSs10vHa3IsaUpWdvBrl9P93J5PRuUnVcHZ0ujzZI3C2dZ3I5Xh3tL5NWouR0MWsfEoyPLrC4Zowk3GTPU+P8ADZngjP6iafsbncrN4Mlqnl/cwE76ZWs0Oo0yvY5R/Blx5OXbp/B0nUrGY27qCjJyTTEwnGUeWMTiumaQOTBimvuRiz+P7ljZvbVFKbugjlRnqdN3HcjZg1OHMknafvZsljx5Ek0jNk0UE90OGUVkxX1yhWyvYknlxcVaJj1EJPbL7WaQMk/gqNmlQUlw7A+k1yApx5DUeAlGwkvYAFEtRDotLgAa4KSVBtFRVgUlRGl3Q1QdFSg6AVRPwHs4LikAtcMFy5HSiBt/AEi+EGlwLqhseQKSoJqyUWQFjfND7k1UeRGNc2aYJpWUBGLbS+RmfDkxK5Lj2Lh9rT+C8+aWSrfCIM6CKoJLkoii7JNcDAMlexAEI82NkvtFJtBqTdJjQN/gqvceopl/Rk+iaF44tuq4OjpNJb3NUi9HpaW+fBqnlS4h0QVLLHGtkTBq9XDHHdN8/AnyOvx4E65keU8n5KU5tOf8Ig1eb8os0J4e01TPnflsP0NQ3/a+kejU55Zvluya/wAW9VpZTjC5wVr8jHTnrHlI9JrolchuLSqqadNAe5l19olRCyEFNA7eQypKy6KSDToDlfkjbKHNOULOVq8H08n1UuL5Onjl0mVmx/VwyikWM2OdqMS+iskTG6bN0I5JTeP49jHnxyxza54NxzooS4oOErdIzrtOx2NLv3NxmtmPildmlcdnPxNrJbZ1MU8ctO+LkVIFS4tFu3ywNr65Cg+drssULS3UW4tJfDLne60uAsSeSrdFQCiqu6KUe22FkjtdPspR3RpAHsi43vQNL5KW6PDRALVX2RLngpVfJa7AYlBRbbdimqoZjW61y2gJcSvsCUToq22RPloAkyYVH6iUuiRQco7vwBNS4bqgrQzxWZYsu2b4YjahWRpVJXaOXfOxefyvVdU30Vb9jN4bUrNgUZzTkjXmVdcHg6mXHpl2KU/sqy4JSX5FyrbwX9R7aSS/JmtQUo1V+4Mq+PYNQk0m+gJqmRQNV/BUE5JuuBtquaB3dcUkSgU30RcMttN2U+eACu/YtIpKolp0gK/a7RL5Kbv2J+aAtdhtC03Ybd8gWuFRLKuuylJS6AOvglAp0EmmBTL9iSqkSLAlsqwpUCwL9iJ+wO5lAMRJMGMq7DtMAb4KSt2E6JHpgU6XuVdhPgqKv4Aq6jZFIqa9iJFBe4SkkuQUwc01HE2+AOf5nUxhFbW7PL5G82Woq+Tf5fPKeSk1yL8dg/8AmP5IH4Ix0mkc5cSl0cnW6h5JO3dmnymqUpNJ2lxQnxGknrM+6vsTA7npPxu+anJXbs+o+F0ePGsaUefc4XpjxqhjjcT2uhhiwRUpexVbo6NZMcpJqKSs8n5jUyeoeCMrSdHS835iUIShglV8Ujh6fG3uy5W3J88nTjjXO9Cf+ni+TkeT1O1Oqs267UKEWmec12bdJtv3PTOXK1n1WZ3dmfSYHnz37IXmlLJk2o6mijDTYbl+5nSMr1E1CH048JHPdzmlHljNTl3Sf5NXidM5t5pVtXRdabdJiWl0dtJSOXrJ75GvyOpu4J8I5ttu2ACs0YE37C1GzXpoLbbMasPhSiKzy4oZOSXQjLOzLZEmCy5sGwIuHZ2fSfi83lfM4dPji2m05fwcfHFyltXfsfef0P8AS6hpP+oajF98+Y2vY4fI8s442O/g8d77kfSfRnicXjPGYcEMailHs783wTHD6eNJKgZ9Hxb+vsySE5Bb4Cm+QJEBRVsLavkXGVMPfaApx9gWg75KbAX0yWFJAtAWmFCTTBjEuiDQmmgMiQtNr3LT+SivcPdwCUQEDJJkIALVFr8l9lSAlIGaIpcEfIAkojVEQAy4KTYdWU4gXGYVi6pksBtlPsXvoJSTXYFvsojfJEwIQjJwBCrZZAIUW+inwWgZOirLasp8Et/D+uYkmrFTjQ+CtUBkPN4/8x36Kj9vQ2MhVhLg1qYenZKFwfKGmkXFcF7UVF80HQCXGnYyD5LcbQLtAHOvYifAlye5DYu0BaYMp8kb5oVPsA1w7QxPgTB8UHuATndMmPJxyTLUuRCdSM2jROXApu2WuUU0QDL2GY+QGr7DxOnQgNw9+QdvsaEk4gOPJrBllFqXAzH07DnEXFVIz/QW33Ci/YNftFPhlDO0Uk0VGXI3hgCui0+SMr3FD8btBTVi8bpDbVCFKSphJl7bBca+QYJu+SiothJBAtWLkqkzQlwBljaFUEHwNizOm06GRkSByVhw75FwfyFPJGKv2KNEIp+/sZPIazFpoNykk18nJ8x57Bo4O580fPPU/qaWobUMjSfwdePHenPvyTmO76n9V7YyxYpf8nzvyXk555t727MOp1OTUZPubS+WKxpKXPJ7OPFOXz/J571cSTlLtjcLoq0X7XZ1xwtaMNv4C1GXHpl98uTnarWwwr7W7OLqdTnz5KuyyJrdrvJynKUYv/Yy4NJPVZN8lYeg0EnHfN8/lGvJnjp1sjVmolDk0eDBj5rcc7Pti23wM1Wqbluk7Me3Lqp/YvtNaipZW/tx8t8GzQaeS+/M2hui0UdPHflVsLVZFJVF1/ASsvkZKeZKK4ReGEpqqDw4JZJXtbs6GLFDTw3ZGlXsU0vT6RJKWR0l2I8t5jBpYPHjftVmXyuvk0445UvweN8zPUZHtjuArzXmp5ZyjGTaZxYynknbbZJ4cilWRNMZDbBUMRu0OaWJrmjv6STzpW7PIwzfeueD13pzHLLBUm7HodbBp/pxTXJ6TwGqx4YP6sLVUX4nwGbUxjKX2rs1ec8c9Bppfx7E0YvLyxTlHPjaX3HsPTrctND7r+0+ZaXNLMpQnK0mfSPS1/0MJL2Q0d6Wn345KSTT+TzHmPCNSllw8M9VHPuhsaKeBTq7oTyZWbI+Z/1U9NmeLNGUa92jdg1EZq1I9f5jwml1OllD6a3v39zw/k/BeS8fL6sMc54flex6+PLzfyuPXFdKOXiuAk0+qODg8jt+3Iq5Ohj1OOcU4yZ1c8dG69wt7ZjxZflmiDUumUOSjKNOhGXSQkm4rkY18MkJuLorNYnizYI3FtomLWRj9uVPlnTTjONPoVqNFjyQuKRoLTxZFuhJFODsyz0OfFzib/j2Jj1ssDUc0P8AIGuqXJSGYsuDUNbZK2ug3haAQ1aJjjTHbOAUmpdcAFL9v5KhbXJdWwkqAVONA0OlzwBtoCu0C0l20MaA2c2BSSrokQukUgJ/dTIRuyAFjY6ErVCIcDYKgHypdARi06YcYlvl2ZC0uQkiO07ChFvsuimiJJhOPwweUQBONFQXFhSTbH6XBKbSpgTBilKSpHVwaZRx7pLoZpsEMUFKQOqzfbfSIEanJ9u1OkcnyXk8eng4RkrrkV5nyccUGoNW+38HkNdrZ5cj+5uwHeT8hLLkdSZzlH6rt22y8cZZGu+Tr6DRXt4Az6DRtyS2nqPHaXHjSc4Jr3RNLo4YoqVOzbjVdEwfNfX/AIh6HyKz6dXgzu1+H8Hmo2lyqs+yec8XDyfj8umydyVwfxL2PjutwZNLq56eb+6D2yv5M124q2lQNuyc9fgnTI2ishLKlfFEF8Fcv2IC97ap0jQNScZKo38miFeyaMilfF2Owtr45GljLroSxTWXG33yJ1VZYKS7o6efFvhJP3OVCP087w5GjU6c7GNxaYcW+hmqjKE2qFrhm5WLB8rpWbvE48mo+pDHKMZQjue+VWvwYoMNqPdco1qOpVSfNi1Kp9A6aTyPmXIye3m1yWIOLTQOSDvcml+CsbCyP8FCnua//IdbXw2Ck3bL5pGhbbr5Ik6KTd1RUpOwClF0CrRabvkuXAFrLOKqLavuiNWkwbT5thwba2+wAS46JF89Iudopc9dgE+Ogk2yqv8Ad1+CK74IJJ0Bki2qQbVg/wCQab46ctJqVu/az0O+GWCnF/azyuSTcU9ztHW8RqVPHsvlHl83j/sdPH1/HT2JR7ZSirRd8UDuR5Hczc26ukugGrd7ilyMSiRYBq/YraM4BV2+CVQNUUHJt1SdNfANP3QFc0RW+GWuSNMCr9kXbBrmywLsiZREwC77LVLoBsJfwAVWTonTBcm0AV2Wlz2B7WR9gGyqKgEBKKZHZHQESXuWykToCOy4tpFWRNvsAuyqpkT5ouVAVwQv3JRRXJz/ADGdY8O1Pk3ZHsi5Xwea8rmeXPsjy2BlxYnqNUu6Rp12VafEsUaT9xuGMdHg3z/c1wcLXZ5Zcjadu+AB5zZVFRu2e19KeNeJRbh38nL9J+I+rL6uSKbfyfRPHeP+nBbaQwdHxyWLHH7KNurzxjg5dKgdPp5bOX0cvyuWWTJ9FPiPdF5iWs2xZ9T9R/tC1mX6eOlSHpQx6aq5o4vltRUaTR6+XDqsHktQ5TrdwcXWZ64NOqyqm75Ofgg9RqttWjqxa0+Owuf+q+h2syW+GO1GzS4VjT5fZzMk90ru0VTcOOebLtid6bhpdIsa9jN4jSSxYnqMsO/2ifI5NzqwMWokpZN/uwUDafsMhC2ZtaNxqzVH7Y0Lww2oLIzFbkDNiJyDlIVKgoZdlJ8lSfIeLG8mRQj2zOq9P+nvgcvnPMYscVcISTl/B+qvTnj8fj9FjwxgkoxSVHzr9DvTMdB4uOqzwX1Miuz6uoqEEl7Hxvk+T79vrfF8c453+rl32KnVMuTYuUmed6i5IXNcDbVlOKZUZnYUWHLGBVcEBpkQHRE2ihhTopSZJPgUEmXYq2Tc0QNdFcC3Nlb2A3gnAuMr7L3fkA2ygUy7QgtFtWUmSygWq6Kth8AtEgFsFuugpRA9ii3Nlxn8ipfJVsB7V8oFpgRmxsZJrkBUkVuaHSgnyhUoNCi4y4CtCXwVuZA9zKcnYrcFGSYDVLgm4WW+gGNpkasVbCjO+wLoCTDtAtJkt/FntzcbJkFwbQbdnm4/y7deyXwEuUVJEi2aBx4aHRpiIsZBtF1KbSLb4ZSfBLNIvFJPhkyJewCaUrGNprgBEg4PgHJwUpUqQBt8isgS+Sp00QAptMLdwKk6YSZnQT5EyXI32BlH3AHHKhidiqoKLCjaspJphxVhKJcQzF1yFIqHCoNq0aC2KnH3HNMlJolAY+VRU4cltbXaLU74IFbWmMi2E4pqylFWBfYLTsZVIrh9gSPQSZXBH0A2Mi2kxClTobGVgU1T4LT4C7BkgCjyW/gUm7GJhQShfsUlXaDyZ8OKFzmkqPMef9UaTSXFZE37Uyzm30zepPbv6rVY8EXKUkkkeR9Req8eGEseOXJ5PzXqzPn3KM6V8Hk9b5HJqZv3fyejj49vt5fL55J+Ov5bzmbVSleRuzhzyTySuTFOMk1O7fuFf3Hs55nP48PXkvXs6uAZKie1sDJkUY22aYo26i2zn67XKPEWJ1WrnK447ZnhgnObeRPj8FiVUXPUZfejoafTRxLdPsZpY4cMba5M+tz2nz0WIZn1ij9sZUjm6nUJOr3MTmytuoq2O0uik1vyFSlYMOTUStqonUwPHpce1LkHfHHDbFJCZKWR8clDcmV5Zcvgfg0LzRU93uHotJtjvyOl2L1/kI4l9PFLr3QQ7UzxaLDxJOX/AIOBrdfPJNrdYnU6ieWTbk2Zq5tgFJuT5Dx48eRqMkv5FojlTtM0MPnPHReOU8b5R5LLvU2pcUz6Fptmol9LL+1jvNekMeTRw1Gmim2rdIbg+daTFLJkikm1Z9Z/Trx8MlLIuujn+nvS2OEVPNGq5dnr/Ta0uHUyjhdUZtHvPHabDjwU4qkjzPr6UJaR7V7ex6bxqllwvh18nmfW+jyY9O5N3FoyPmmglU5/ln1T0RKOTxsU++j5TpOM04V0z6d6Dm/6SMV8kHq5YUn9qZVyj30PlJR5FTf1XUVwjID6sd1VZuxRxZ9NLBlinGaqmjEseyVtDo5Enw6KPE+rPR0sKyavStbF/aeKWTLp8jxu4tfJ9w1WTHn0c8MubR8d9Y4vo6uTjBpxbs9fh8lv5XHvn+pptc/7mmdDFrIy6Z47FrEpU2b8Op6cZHoc7Hr8Oao/c07HRnCXT5PP6PW1BKbTOhh1GKXKlTNM46VSi+x2OUqpmLFqKq2mjZDJjklV3/JUw+LvhpA6nR4s0P28hKDpSDjJ2VHGzeKzY5fUxScWhcNdqMEtueG5L3o9Dutcis+mx5otVHkujFpdbps8a3VL4NEsdt7eUYNT4dpt4m0/wxGPUazQussd8Pn3A6ihxdMulXK5E6TyenzVGVQb9mbHGM4tx5f4AzONu0Tahs4NAUwAaAa5GStAMCmrK2ksJSQA7SKDYZXKAtQobBfIvkYuSUGpUWuStgcI/JALphRTS5LbV8IFuwCUl0kW47gYpuVUbNHpZTlbsBOm07lJcOrOthxY8OO32VJ4tNBpU5UYNRqqTlN0Qa9VnjHG5TlSXwea8v5aouMJCPNeVv7EzzWrzyyvv3ALV6ieVu5N8iMWNyl0FgxynNUmdfQaNyatBS9FpFVbTt6XBsinS4CwYI40uBzuwlPtOKCg0Z0mldhptoDUpJrlngv1N8PDHPF5TTw+2ctuWvZ/P8cHuIE1emw6vST0+eO7HkTUkYsWdWPiM274r/8ABFTXJu874zN4zymXSzX2xdxf4MPFmP16JdRV78ElyvtfJfcSuG6SKA5Xb7LfVcBUu2r/AAVC5ctJfgAGuKS5GRi4tW+S3wuEi+uW+TQfuUo8mDyWBOH1Y/uTs1QYckpwadUIljkzWXUY1PZ12ZJ8So6ayvT5HhlFqD6MWrxxU3JPhnSOVLxS5oap9/7GW9zpdGiCTjybjNadLKUHdvs3SkpJS7ObHJSrg06fJao0jQlGTuIaXFOmwFKK9uWFGl7gTlR64F8/wMncl3wBjUpNpJyr4RoNWz6NtfcLlB7N9OiVTafH4LU5K4p2vgClVclPottfBVr36AuLVcltuKuNA8LoO6ggI7l7FPhDMUl/Iubd1QGvT4F/RzzzkqfEV7mOV7uA8c5KLjfBWPttsCrl7JElFxpvphQaXsXlbnCmEwqlvr2C0k1h1H2vhgUyv8Iz1Niz8ek08llhfuE0Y/Bz+rKOK1b6Ohmg4yrjvk+d3zlerm7AQ4I7f8kV0WYrUS+OnZe6+Afey7Io8mWUsUcTSqL4aXIpt12Ttl0AEbTCfRF+SmzIq+SInvZOPYohKIVbrgC4rnsvc7plRthvHxdgDKTTb/BSaaLfvYP4AJviidsFXZbAPovcB78kAZ7C23YSdKilXyAWP8lT7Ja+SPlgUWpFqKrkppASyyqpkbooJFSsifFg5JpRAxeTz/TxtXycrR4byPUZOlyh+r3ajU7fZGbyueOLH9KDppcgZPK6z6mVuLVLpGTx+mlqtVGlw2Z1u1GdY4d+57f0l4iMJQlKL+WxB6L05oY4MEJSjy0e28RDTyjtmuWczRaRf0+6kbNJmhpHKcl0vc1GR+dz49LhcMbqUujgYY1Jzny38ha3Uy1us3/2p9FanJGEKS6R254ZvTP5DMowfJ5nX5nknI2eU1LbcUziazO4x/J25jlazamb3bVyzf43CtPh+rL9z6MfjsLz5nN3SNmtzUlji+FwdGGfW5Hkm232X4vS/W1MfeK7EtSnNRXLZ6DRYFpNFuaW6S5sima7VRxYljT4Rw8897sbrcjnO2zNHkrSRRqwxsTFGvBH7bZhYOTSETlYzJ/IibRl0Lk2Uy2C2iUVVnsP0u9Pz815vEpR/wBKEk5/7nk9JinqNRDDjVykz9K/o16Xh4rw8cuSF5MlSbZ5fk+X6c//AOvT8fxf+Tt7zwuiho9HCEYqKjFJUbXLkvqNLhCpvk+Ruvrz89Ck0Lm+AW3ZTdhVWRS5BlwDbIht2VSAT5C3ASUeBdcjbKaTAV7kYTj8AOwLX5I0mSKsp2gKkkC0E2DwBCRlTJwLn3wA1y+CKTFxYYBxn80FusSyKTAdZal/AncWmIHOmhcu+C74JXBQporag5dggVtQS4KIIGY580xkqkuBBcW7Aksf8i3GjRuTKlFMDJJMpNofkiJlElDISvsNmdNoYsioQHRUit6L7KVLK+oWA+CdekntzkqCoukSKPLx/l6OvYZIWkx7QG01gpINcFpFNpFZHBouVCVPkPcWUVIPHLgB8lQdcBoWRik3YyXPIuqZKhi6KfZa6I0+whORcWuysbsOVgRjUiKZHui5dFpKrDUbCM8rKSHSgBt55Abh5Q1QFYXTo1wqjUAxj8h7VRGHFJooTKItWrNM4r2EygAuXTEXUh8+EZW+TNVpxTvh0HxfBlhJfIccle5JVaopNASi17Ew5E2OdNFGa2FF+zCnCuhfKAPauwlwDFsKiwHDlFtX2VjVPoza/wAhg0uKU5ySr8lS5DsrjjW5ukcDzvqXR+Pxu8kW/g8h6u9bz+7Dpnd8cPo+e+R1+fWTc82Ry/yb48V6rj35Zy9V6k9bajUzePTNxg/c8lqNbny5Hky5JSb+WZHNKPPRyvMeUw6XH+5OT6SZ6/H45w8fm8t6bvI6+OKLeTJtRwV5yc9VsxO432c7LDW+VyJttRfsdPReGjpcacuZfyd/15LddvSaybxJzfLNENXFy+5o5cIyjFRVtFSTi7bNYj0P9Rp5Y/38iP6nTY3U25I4W9J8z/5JPU4F+7LH/cuI7WTX6JK4YYp/wZ8uv3ppQSOLl8lpca4dgLXqb+zG6/gYldLNqX8mV5MmWe2Kci9Pp8uoadNI6eLCsMf21+aLIgNNoscI/UySdh5cvG2PQGScmq5GaTTTytWAqOOeV9Ojdix48GPdkYeoy4dFj22nKjha7yEs0qjaRRr8j5CUouEHUUcfLlc5dsGUpSvkDkAlwSyrJa9gI+iY4Tyz2xQzDgy5Z7Ypuz2Ppv0znnFZckKj3yErlenfBZtRkU2qSPdKGDRaBQypOl7ic+bB4nTc0pUeF9TepXNSUZtR67A1eo/UOLCpY8FJjvQGf+o1DnOSe7k+YeQ10s03y6bPoX6XSX1YWuOiLH2Xx+T6WFxg+GjzfrjLN6PY238HfhmxYoLm7OP6ux48uheVNWldWZHyfD9uqmvyfQPQWpUcNV70fPYtPyOWn2+j6F+nMI5IuMv+4g93jjLLTa4Naxwx4lSVgOoRjGJHkpcgZc7cpUhX05LmxuVrf9vuXn1GDS6eWXUSSUVxyAUHDHCTzNRj+T5j+oWv0bzZIQ2t89C/WPrKe/JiwZFt5R8v8z5XLnySlKbt/k6+KZdZ6ac+oSzva+DTpta1xZ5iGXLkyW22asWTLGrTPXrg9fptam0nI6ODVL2keM0+olfKaOjptU1VM1KPZafVNKrs6ODWxdJcM8dptdyrlR0tPqot8SNM2PY4NXJpK7N+HPjkqfDPH4NU4tNSOlh1kJrh0Ex6GSfa5/IG6UXyc7TaucffcjowzYssFfEioZDIn2XLFiypqcU0LWO3cZWFbXDNIw6zw2PJHdjW2X4MGzyGikkrlBHocWRL3G1DInuSfwBxNP5PHNKOdOE38m2KhNJxkufyVrPG4M6dRSf4OXm0mu0mTdgnviv7WB0csGuFyLlH7eXyZdN5Vbvp6vH9OS9zc8mDLHfjlafsBkadhR4Y54n7ci5J3ygInYQPXQS6APgKNAV+S4gO3FbgE7JTMh2NNhwx3KisTUUXLVYcT++Sj+WBsw6dWpSHz1MMUdkFf5FRyxyYU8clKLXaOdr88cEW7d0A3W6pQe6TR5vy3lJSbipUjN5LyU5yaTdHHzZJZJ8XyyBmfLLNLlthafDKfD6C0eDd+47Pj9E/3doKvxejjt+5cnVxYo419vQMIKCSSGRToItNpNfIDuw+2rKrnkCK9th42n/JIpUXGDb+0B8I7qSOhotI5zjuXAOg0T4m/g6E8qxx2w90B5H9VfCw1XiI63TYovV6dfdXco//AMUfHI7tz46P0LrcuKGGTy1K1yn7nxb1b49aTyuWeCvo5XuVe34OddeK4/8AaTsFfzZcuiOgrUV3yC4c25fkqLVfn3DT3X8ARK0qYG3722w0+aSKmq5KCTpDIvhGeMm2041QcJtIorX4llx3X3JcHOx4/qQlGTuS7Ov+6K4Obqof0+o+qrprk3KxYwT4nSVewSk7oZqIWlkS7EXydI52HLkbhntmrE43fYSa3G4y6sXGUE0Qz6WVqrNDBDtLinqMqw447pyaUUvlhT/qdBqp4ZJ48kG4zXYiEpwyKUXVcjM0nOpPlvtlWlSbm3JvlgqkU1fQ7Fii8Esksm3b7fIQeHJCOOS2qTa/2FSoGPd9WSVXQgouLrsuMbZeRQS7dlET90HOUZdLkVFLaSLp89AGun8kivtZGVufSJQS6+0Fu1RIyceiNtPhWl2BKt0ivp80R9WEncO+SYsHoJ/Q1cJxd7XZ6B5oZ7mlTb6PMSbi7TaOn4vNylKXB5fN4/66cdOnjdNpr7fYq+X8GjO8DxwWK7rkzwdTTrizyV2FJVXtYNjM2T6jrakkBSIsUWm76Bk0UpU7Cm7XT+Be37i95W75IK7KaIrssCknZLpllTXAFbuQt/AuiwCTtl9MpUi+GBbRF2XFbmRx2gQptoq3ZOwIyIhAIWuwXdrkl1LhgHdB8VYt8ksott+xJWqsqyTk2wKcn0Z9ZNxx1H9zH8tidRUYvJL2AwZprS4HKVb2ea12oc5OT7bNnmNW8uSk+EZPH6SWs1UU72p8kHT9OaCWSayOHL6Po3i9M8eGMUqtcnM9P+NUIRaj0ew0uj+yMkvYo0eGSX2TlS9zF6h1EPq/QwP+Wh2rnHTY206nVI5eHHKc3mnz7nTiaz1RYsf0cKbf3NcnN8pqdsKj2jbrc1YzzfkM7eRq+D18xwtZNVm5bkzmyk8+p2R55Ga/I3xF9mrxOmWPG82RVfRrGGiKhpNLJKP3e5zJvfOzTrcrlbb7YnRYnnzKC7NDf4bSbsn1p9R+TR5DV7rguujXq8kNNpFigkmkcLNJyld9kaVOTkVFFRG44tujLRuKF9jr2qkSK2xsCTRh0yAyMTLsLIxcpcgG+hbXwXuYWCEsuWK+WhVfQP0b9NPyvl46zNjbw43f8tH6Y8bp46fSwxxiopKqPEfpB4nDo/TumnGCUpwUme/fCTPh+fyffu6+z8fxzniKkzPN0x0pC5RTRwdim7RS4ClGhbtMC27KZTkS+AJZVuyEAOLZdgJ0XYFlSXBd8FNgBbRXAUkmhbQFyoFkIAMm0Cw5KwaAkeA4uwYpFvjoC2CytzsKrApBIpIsQFF0i9wBCi5dlFrsvb8ACQjTRSfPIFvoqw6TAkkgLQW5i91cBRdgE3a5FySCpASbBQSQDdDLsGUUEDYcZsW7QKbQGnciNCNwf1PyL6J7ZSkyRZTaR5fH/mO/Xs0B8Mik2RmwaaoRkasOxEm9xKowlVALkKPZGVrspunYVEpFaXF2uQZBR+C3FUGUj2FNJIFJphvlGoEtFOPuN2lNcEsA43wOgJiqkNXCEBSVoVKI5coFoYEriRqxS4EOKvkZi7EDuRkLAXKQULRQclwJfuPfKFySCs2UyyXZvnC1wjNlx17GKOfkk4torHld8jNRCn0ISpmPTUa8WWpWbcOVPs5KbsfhyNdm5Suu9skBLHF8ozY81/wacb3dGoyFY2i21jjc+EHmy4cOPfkmkl+TxnrH1XpdNp5YsORSm/ZMv/8AiW46nnvUmk8fhk1Nbvbk+U+pPU+r8jnlGDcMfucTyXk8urzyyZcj5fVnK12s2RdK79z0+Lx5Nrx+Xzb+NWZ7vucm38mHU51ji22kkY5+ScIO3bORqcuo12Vwi2oWemR5L00a7yc5y+nhV2JwaCMm8+oe5vlJ+xt8fooaeFySb/I+coWlK6/g6SRy6trBLyGPSR2Qxbn7Uinr9bmivp4PydCWk0s4ucP3IvG4Y0uEmajLnQXk8iaTUL7RcfHa3J/6maZ03niukiv6qS6bKlYV4XI39+aVGmPhtMl90r/kOWpm427v+RbzSfbZYgoeO0cf3xT/AMG7TYvHYoVsV/yc7e/lki2UdlavBjlUIJxLz+Tx5MeyOFf7HIwqWRpUdPTabHGH1MjS/BKJhx/U+6UaRNXr8emxuOOt3yYPK+VxYU8WN0cGXko5pbW7A3anUZM0tzYl8gY5bgwJ0S0U3+Sqk3UUwK5b/Br0OhyajItqs2+I8Rm1U01F1/B7fxficWhxRnkir/KJaEemPT8cezNnS45pnZ895jT6DB9PG4pJezOP571CtPjePE4qlXB87895nJnlKUptoQafVPqKeoyNb+P5PDeQ1s8s2rtFa3PPNkaTbOh6f9PanyWaLUW1fwUYvG+N1OuyxUItq/ZH130N4Sfj8Ecme48WdL0t6f0nidJGefHGTq6aD855rTaZt/bFJcIlMbPIeShp4ybnSXXJ4n1H6qzZ28GGTcXwzkeY87qNfqvp4Vcbrg6fpX0rqtdl+pkhSbu2QtczxOLJPL9bJav8H0L0BKUZS/noDyPitJ4/SvFCMXkStsf6JwzxZZya+2+DI9/iyQeON9hZVKUPt9/+DJDH9XIpbqS7Of6i9RaPxmlnCOROdV2Bo81rdL4zSSyZMqc6+T5J6w9YT1G/FiyPb8Wcn1b6ny6zLO8snH2Vnh9ZrJZJvlm+eStev8hPJJuTOa28s+RducuzZpsDclwdZZGLNbfGYFvSa4O3HQv6drG6+aB8FhSzJSSaPoGXBo8fj4QWNKco8k68uH1eW8H4GPkJqEVb9/wa9f6Tjik44JyU1/sd30VKGHzOTG01Fo7muS+q9q4vgxfN1v4v0j5Jr9HqvH5duWP5tfBen1sovhn0XyXicOvxuM0k6PHeR9L6jG5SwNuvY78eeX2zeMVpPIW0mdXTaqPzyeNyfV0k9mZSUk65NGDXtdcf5O8rnY91h1LS+1nQ02uTST7PFaPyU1+UdbTa2M66TNMY9jg1KUU4z79jTjzxlJRlwzy2HNNJNOzfg1ttRaqhqY7rjduEglKUTDpM6dbZc3yjXHVRcmpRorLRDIMVOPS5ELbJbo1z+Ri3VwXRm1XjsGdNOKujharxWt0svq6TI2l/Z2en3f7lOVjR5nS+Xy4JrHrcMovq6Otjy6fUwcsU0/wx2s0OHUL7kn7nE1/hc+F/V0uVx/CZNHTlj4spRa7OLj8prNE/p63DcP8AvidbR6/S6yP+lkTf/aXYGFp0HKCr7aBpUQEq+Q1z0BGAziIBxXHLPOet8k8Xj5Tg3uXVHoNyOF6lxS1GKUO4v2Irw/jPVeu0k1Fzkkvazur1A/IJOcmpfB5Pyvic0cspY4dCNF/VYcqUsclz8BHr5t5HwuzRptLKUlwJ8PjllxptO/yek0WlWy6phS9BpIwdyR08cYqNJgLHV38Fx4fAQ6rRTTotPgie7oopq1wSSfFhY1z8DPpuUqVsgDBCUnwdjxmgbW+apIZ4rx8VFTyG7Nniv9PGArPkjCP08f8Akw6jPjxRblLkvXarHp4SlKkzx3l/Jb5ScZuwGec8o55WlLi6PNeXw/1uF1y10FLJPNk7dtnT8VpW5xclbsljXNx87np8mLNJSW1r5Jz0er9f+DyaSOPyWOL+lltSS/tkjyeJ/Zbs52O8uxe2y4rawpVQF07bCilub4dE4S55ZJNNJxYtvu+wq5OnZE3dLonaTk6RcZK9sUX+IZilJLlr/YHUwWTG01ZHwgsa3R5NRGJVPG8VVRgyQlCbTXub/IYp4/vjaM7bnp/qLlrs3zWLGeLdhx7sXuvmgoS7s6yudaMM9szdCakjmJ82adNkppMsRtfTXsFjtvb7ArlWwofbKyhck4Sdrj2Cu0MyLfH+BXQhUdEjFMr35LVez4Ki38WQignJP2D1Ecayf6UvtUVf4YAxSotRbf2qwaSXA7C04P5rsBTba/IK4CqipAMxYvqKSi1cfyWppQcPZ9gwcNlfTW75J737ABxVEXBUkt1FvoAZ8rovTTePIuaQVpp2JnFy5XBmzfw9PR6DMsmNLdbXdGmUWuTz/jtVkw5Iya+26ltO+5ykuOqs+f5ePrXo4uwpv7mE5cAvvojXBxdIKTTAfHRLKYVE3YXvRSRE+QGtrbTB49gW/kifwBG6K9rLavsntRKKBlwHVAS/KAl2iWyo1fQVAHC7VBTuisDip/f0NzvHt+ye5gIa5IW3aXyCnyASXZRE/gjt9MC00uwJd8EV+5d/IFq/cPFBznXtQuynKSfDoBko02gALfySN2AyPC5ON53VqEdkX2bfJaqODTyf93seT1Wd5sm6btWNGae/Lm2RTts9l6a8fGOxShz7nE8Bofqan6rTa9j6D4fQtRUmqQHa8bgUVGKXB3YbMennOXsvk5uhwu4rdSM3kdTOWZ6fHJte50k1m0jPN6rUNu0kxmoyxx4KjxwMjjWLCm6uuTk+V1DjDh0d+OXHrpz/ACuq5cEziajKlFtsfrcu6Tk3ycnUZJZc0ccebO8YN0eJ6jUXVxR0Nbl2Y4406SJpMa0unbl+5ow6jJ9R/JUDknutPn4Ot4bB9DC9RkXa4MPi9HPPlTkmoJ8nS8jqFCP0ca+1KqCxi12onPK/cyuXNkk3J2ykuQsHBN9GjAmmLwxNKSXRh1wWSfBmlNhZJCmZVU+QGE2CBaZo0Tf9RCv+5f8AkRFD9FbzwivdmevSz2/Wf6bRX/7O6P8A/wASPUy6PK/p19ng9LF9LGkv9j1UmqPgd/6r73E/5jPPgDdT7GZFaYiSMtj3JgyV9APsilQZV9N2XspDYzTXJUqaAS+y64CcVfREgAadFcjkk1yBJIAUySfBVOyNUBLIREaApoEPlAyQFAtBNMppgDddFSkFQM0BVhRkxTtFxdAOILU38hpiCSbTK3FumDKiglLkLcJRdv5Add9lSivYXGQxT9gKXHBTaCffALXIASqwYyYU0xT4YK0RlZdJiYy4DhL8hEnCuhcmzQ5X2DtT9gEdguIyUafAEmAt2UMqySgL6T+suNsGRIst18Hj8f8Al6evaRCsWmwjbKxeTsKypJNchVYnb5GpKxEG1Lg0Y+exCrUeCKIZDaAqmHFWQuPDAprkiD4aBfDAhKREVfIC5cMOLtAzRIvkgbFuw6tCot2NX7SgJICMtshrVi5RA0xdxVBREYZexoVewBK2DKLGQrkuVVwAqFcoHNitWi58coKEt0aYHM1OJ9mJxa7Opq1XsYM/CfBmxolzjFewqeqSfDM2pyPmzE52+GZqz9dzT6mL9ya/y0NHp5ZG+lZx8GZxfLON631mzxGfmvtNRL+PN+r/AF5m1M54NM2o3W6zwup8hmzTc5Tbb/JizZW5N37iXNdHv8finMfO8nltuNX9RKrkxOfNujViZbmuGCoPpneRxt0qcVJ8mjT7MUfZCcsdrZg1WeSybbdBzx1nqFu27gnUubOdp4WrZtxOom5WMHukuLZG2+2UpL3DpM1EoBuGLm0n0BtJ+3myofqdO8cVJSTsQXKcpKnJsFJt0glWP0+CeRJrhDdHo/qzubaibtVn0ujwNQabQiBjDBpcW+b5PP8AmvOKFxjJHN895u7jGf8AyeV1OonnybpSZcHQ1fkMmoy2nwXpLU1KzmYH9x08M0oIlg7Olyr3ZqcrjwcTTynu4T4O74vTZtTKK28MCYMGTLkqKbR6fwfgpZXGU40vydT0/wCAjBRyZqXvTO7qs+n0WmexRVL2IK0mHTePxK3FSo876l9RVGeOEqrjs5XnfN5cs3HG3X4PF+W1eac3HbOT/CH10H5Xy8pSk3Ntt/JxJ5s2pyVDc0woaLV6zKlHDOr+D3/o30c5KGXUKubdl9DjekvSmbWZo5csZJflH1jxPjNH4nSRqMdyXdBZHo/GafZipJLk8b6l9TcSx4J8/wAj2lrr+qPUOLTY2oO5VS5PAZdRq/Lamo7q+KK0ul1vmNZukpSXsj6Z6T9M6fRYo5tSl+Ux+RPbi+lfSc4xjmzRSXdtHrMmp/osf0NLFJpc17jNdrIvItPpv2r2Q7Q+PtfUzd2c7Wsc/SaLNrpPLqXUX7M7ePDg0eHdHbFCdbqYaSL+5JI8N6o9WbVPHhdL8Mg73qf1bDRY3iwTVnyrznnM+ryznKbdv5Muv8hm1U3Kcnyc/IrTN8xHO1eeWSTbZlbtmzU4at0Ymmm+DpKG6bnKkz0fjNFkzOOyLZxfDYHn1cIdH2r0Z6f02LSQ1WojfHC+TPV/VjjeD9PTWP62W4pK6Yzy+R48uOCm2uj12rcUpRgqivY8b5mShnTa43GPY6Hpd7fOw5+2So9RrYP6rT5o8j4bKo+b00lwm0ez17SnJ+7ZkYVw6Q2GPE4tySsW1b4QcWumB5r1F6exeTm/ppRn8o8b5X0r5XxqllUXPF8n13FjjuTrgPXYcep08sLSpo7cea8sdcSvhGLWPHPbO0/ydLTa6uVI9R570F/UOWfTT2Ncv8ng/I6TUePyyhK/tdHq58k6crzY9VofJSTVyOpg8hGb9rPAaXXtVZ09NrlJp2bR9A02paacZG7HrXdSdniND5BxmrlwdfD5CEnyzTOPV4NWn+1m7Tau+Mia/g8tg1KcU4yN2DWbWr6DOPS/Uxy/axeS1TXPycvFqFN3Ce33NWLW1UZq/wAhGtyv2K49wsc8eRLa0DOLTfuArU6XDmhUop/4OFrvAx3Sy6WThL2ptHoXJpdApxbdrog8tHWeT8fxqcf1sf8A3fg62j8vo9SqhNJ/EuDpZMWPIqlFNfk4+v8AAYcic8Fxn8oo6NOlJSTX4ByKRwVl8v4nicHnxG/Q+c0urSjNvFkfFSVAbdz+TNqIfUjT5s6DwxlFSg01+GZ54pL2KOFn0MXJ3DsXh8Zh+orguzt5YNvokcdQbfZQGk02HEuIo11tSa4Qn9ir5Q1Sbik3wQW+WXGHNgR5fHQe7agNH0lsJhxU38ExNyiNwxaVgDjxP6i44O5oNDBR35KXuczDm0+HMvrZIxb/AGpujtfU3Yk0/ta7uxUXlzt/6UI1H5Of5PVafSx+2Sc65VleW8jgwYtsGt9cnhPL+Qy5c0l9Tsixp8z5X6s3TODNyyTtXTB+6c+2zpaDSTnKKUQpWi0cpZIumez8D47HBLLkV0uhPj9DGDjvVVydXG9raXQRl83ocWv8fm0clSlH7bR8U8ppMuh1mTT54bZQlS/K+T7q7/weJ/UrwT1WkXk9PBrLiVZF8xMdR046/j5wnZX/ALAJSi63WHGzLtFLlviiTiqtIuSb5uqLTtV2FBHlVLoqTlGSUEiNOMvu6Le2X7bEQ37UnuXJWGTXPsLi0nV22XO2uOkaDtRH6+Jxa4o5WL/QlPHJWmdTDJShSbddmXW4o/vS6NSsdOdnhtpqNJi0qN+dRzadbVTRgbp1R15rlYZAZB1NMTFugk3ZuI6mHIpRDswafI4zSZui+LYpBwclwmVJIm9U6CfMSlLde6K4XSJPhlUEHjV+5JtvhgrjoKatJr45EBxwzeH6ja2gQk49MjbcVFt0vYp7f7bsoNK/cmSNLuwIth2AK4VBWtu33I4Sq0uPkCTV37gG4WrT5BtcRYTddA7eb9yUE4pdIXK+aQ3dcehSbtqwA089uSUZcRnwzv8Ais6em+lkd5YcJfKOBOF+5p0mduGPJucZY3Uq7aOHm4+0b4uV6G79iTVRK08oZIxyxlcWrQeeUZR+1UfP9PTGdvkpsKKjzfISjFwu+QoF0WU+OirAJvgqPZRADb4JEFF2SiymkRdl/wAgAnyXfwXsbTkurAd3xwBbdv8ABFwVG0WwL3EQP8EtgGiO/YFN/IV37gXXAvmw7fyUwKVlN2y0+OQOmUX7lzmscXJtJEr3OL57XpR+jjfK7A53mdb9XNLnhcGLxumeq1CXNXyJ+7Ll2rmTZ6/0z4mS2p9vlsmGuv4Dx8YuFQPY6XTyUEkjN4rRRxQX4OrDJ9CMpTf2o1jJGXUf0+CUF+59fgy6LG9zzTVt+7Lh/wDF6rc4urH6xwww2xdJHTiOfTFrdRt3fB5jyeolkm+eDf5XU8SSkee1eSk2mejmOXTPq8/9q7HeG0qlkebK+FyYcEJanU0k2kzs5pR0+njjSrjk7SMwnX5VLhPgw4nuyKEVbbLzT3Nq/c6XgdHFy/qcnS6A3YUtHofjI0cbNlcskpN9s1+W1W+TUWc3l8slUa5DjFOVICKfBpxxp2ZdIZCFdBSuPuEuO2KyyvtGG8BOQEmVJoCwq++iUwkki6RKLibfDYVl8np4K+ZpcfyYjv8A6f6eWp9SaTElxvTf+5z8nWc1vib1H6e9H41i8VgjHpRV/wCx3pTqjD4XAsegx/iKNU7Pg27dfc5mRc5C3yC3yXuDYZIW1yOaBcQAug1LjsXJMlgG5FbgbKbYGiNURoVCTXuM3cBkNcgSGOSK2pgLJdFyi0BK12BbdlWUnZYEIRtFWBJIFphWS/kBUogtUNkgGAtWEpEkvgHmgGKRLFW0Up8clgckiMWsnsFuAt/JNxW4FvkBim67CU+BK6LsB1pipx5bJu/JalfYKWFFlyS+AGq6CGxkFb+RCb+QoyfyAx8i5RCUi3yWBMuOinMOSETTXQvoZQ4gRCiePif8u/XsMuA4c9lSRcDSKkmVz8jasraAlqmPxcoCcRmm6EaNirC2oKFLhhtcG2S3FfADQxp2VJcADHoqVl3RTdgSJUi0RgA+il2F7kaQFxVjI/FgRLXYDa4FyGQ5BlEKXDiXBrxdcmR8NGnDNPgKbaRaaYvIvgGMuQGTjaFRTix18C5K2IAzR3Iw5sLaZ0V+RWaK+C0eY8hp5q2jmbMqdbWet1GBT9kZnoYt20Y+u03HBwYckuWjhevdLN+FytL2PevSxxwbo+d/qX5vHpfH5MCrdJUb55/Yz11+V8M1WqktTLF00x+FSdNuzBr+NU81Xb5OhpJqSVH0+Y+Tb+60wV+xU8uLH+5pBpPbwzleWw5JQ+1tGsZ0Wq12HlKVmHLNZGpfBx5rIsiUrXJ2fHwU8TjfNDCteiyKUezfBKuzj4oyw5Gn1Z1NNkjJdlkxmm1yXva4LBk0aiDjkXuMjFZPdIxzt/tdFRnOJUroZMOOEb+tH+DTpsWnVOWaL/ycDUb3zyYMuoli7b/3DNeq8j5TDpobMcl/KPHeb81LJLbBsw+R1+SbqJzVCc5W7bEA5Zyyu3bZawzl+1N/4OloPHvJLlM72l8fGKX2X/gqV5fTaHUydqDSOxovFZZVdndhpuVFQr+T0HhvGY5OM8k4R/DZLUY/TPptaiaU4Ov4Poni/S2m02FT2pNIx6bVabQRisbhf8mj/wDaJvG4/UhV/Ji20P1Wh1F7cV0ukjn5vE+Rytp4JNflDl6gcJblkxr/ACNl6otK8sP9xLRgh6S1DqUsKp9i9X6V+j9/0YN+/B1I+pYTVf1EV88idV5nBOLb1Uf9y70lYvHeI0uLIpZMcY13wdPy+q0Og0i+lkj1zR5vX+dw4FJxyRf+TxflvMajX5XDDKTt1wJLf2pWz1H6knqZSxYLburM3gPA6rymojKak75On6R9KZ9ZkjlzYqi3fKPoUdPpPC6ZRxqLmW3ArxPhtD4jTQctryUK1Wsz6vK8WFNRuuAcf9R5HPbUlA7mn0mn0uLc4pOuWZv6us/jvHwww+pN3Nr3B8n5nBosTjfNe7MXnvUWDS4ZQg1uR8y895zLq8sm5tKyZq66nqj1Nk1EpRxul+DxmozyzSuXvyBkzSnJ23QCps6TkC+ypN0WwGy4AlFT4b4H6bws9XjcsTtiVy2kdv03qPo5oqS4IM/g/CavHqoyeN8Ps+zeMlKPhNOkne2m/wAnjNX5XS49PGOBRWRvmj2fpu8/gIZPyzNCMrk5NfJ5L1JjlGd3xuPZ5obW3R5D1LDdOfxfBkB45yx67S5J8/cqPeeUVOMq/ckz5/oW/q6aU22k1V/yfSfKYU8OKUebgmSjkxyfdSQ7HibmpMuOHby0MXwgL56iNxRknukFj2wjclYvJk3y+3hAOeT6rePjlUfNv1B8NDBqZK098bVex63y3mMHjsMvvTl/J829R+fnrMspzm2+lb9jfj2VOv2PIaiM9Nm2y6sPDqWpXYnV5nlm237ik2j38157Hawa3bXLOlptdwvuPMY8jSSY/DncZdso9tpPI7YxpnW0vkoypSfJ4LT6trmzpabWq075CPe6fUqVVI24dVT5dnidP5BpJ7rZ1tH5KLpSCY9Xi1NO4to14dW/7uTzmDVwk6jNWbMGq55lZR6TBlw5bXF/kGcKb2pM48cqfMZU/wAGvDq5Q/f9xWWpOSlVBqVdEx58GVKntkTLFLmL4AKeOE1ykzleS8Hg1TUlHbO7tHTtlwlXTA8zPTeW8WnLBlllgv7WaND6h0+WSxauEsOR/wDcj0icJqpRTRh8n4fRa1c4kpfNAU4RzQ3YpRa/DEvDkXHaONl8X5TxcpS0Gpm4e2ObtGjQeo5Qf0PJ6V6eT431wwjoSg12i4rg0Qy6XUY7w5o5E13EPHp7VlGSKab4CcXwacmLb7AcLsBmndRo06er56M0K3UhmVuMOHXAHkf1TyyxYMOTA2mny0ec8R628noYKDzOePqmz03qfTZtZhlDa5KuL9j57r/C6rC7WOVrkqx7OPqF69bpTqUvYBuWXImldni9A9VizpfTn/se/wDA45ZoQbg0/wAomjT4zxzlJSkj1Og0WPFG5LkXpcEcMYvb91D5ZJNdgaqVpp8kcknXRmjOS5dk37uXwRGzeuhWTZPHkhKKlGcXGSfwwcLTi32wk1GVko+NesPEy8P5SeGMW8Unuxy9qZybv8H2P1p4WHmPCTjhh/8AFYfvxP5+UfHMkZRnKOTiUXtf8rs52PRxdibU1zJkhNRdKNr8lqqdAt2uA2KSU3c110DLlrbwkFBcJN2SS54CAe2LuuX7hwqqYLVrj2InTuTCCxyqVJcB5IKcaFTbVbPdjcTfKb5NQrmZN2DNtb+1sDU4VCSmunybtfh+pDhq6MX1d2KOKXMl7nSOdZ7uQUSpR28Fwkvc6Rzpi4aZrxZdyUTDKaQ3Tz+6jaRv4uuxkaTXwxUaaTCTphafqNLkhijm2vZL9rszwV9s0Rb+nSk9vdWZ5JqfCIiFLdyvkt38E5pOuTQkk1SChFbl9S6/BTbf+5f8gVKk+Oi42/crn4LTAve9uy/t+CbEDJDY1t6FANfcDJ98BZJOP3LkptPldEFxboF8MsoCNL4K0stmptrh9lpqwJS4aV7rM2aO1osn0pvH/ZLmH4/BtbTf+Dh+PnLUad4q/wBWDuL9zp6DP9XE9yakuGvg8Pl4yvRx1sPS5LVlF2cXRUkCEyiKp9FFvop9EoptpkcmRdltXwBE+CW/knHRTJAe77Nvt2VaqgSFEbKIQCmWiFf5AtkTBZd0AaI2A5P2ZLb7KLTslNvgiKyTjjxucnVAZ/I6r+nwt8WeQ12WWTI8jfbNvltc8mWSttGTx+H+q1MYNNr3A2+ndDvy/wBRkX8H0vwOnhjxKSXaOD4bxre3Hjh9qPceL0H08cU1wl0bjI8EXadcCtfL601hxv8AmjR5PJHT4KXEn8CfDQ2uWbKr/ksiWnwxx0uD812cXy2pcYSd38HT8pqoc10eP8rrN+TanwduI59Vk1edzb3HJ1s3NqEF7jtZmp0nyxvjtN9bJul0ubPRI5n+NwrS4HkklbXCMusyvJN2+zZrciS2J2oqkcuTbmve+Cs0WlwzzZ4wirTfJ3NXljpNOtNjdNR5aB8Zh/pdNLUTgtz4Rz9blc8jYVmyTlN37lRbtEXQcY+5lo7Fjvs1QitvQrTxY98RMV0kLyMRORc5fkVJsjapEjyQkQhpCRLMiRR7j9ItP9b1bp21ajyeMxxs+s/oT4tvX5Na7aS2x/B5vkdfXh38HO9x950Ea00VXsHkiXgjswxXukScj5D7TNkQp2n2aJK2KyRIqRlbCtCuiKQBySaFyVDNyaBfKBC2U2y5AhKODDuxSD9gipWHCbXuLvkqwH3YE4poXua9y1N/IFOLXQO75HJpoGUF2Au7JdFSTvgoArJfJSKl2AbaaFtURyaK3c8gWU0GqaJSAU0LmuTRLsXJCBEexifJNvJXRQRTKcuStwBRl8ltgFPsA2yJgLot9ApilfuXaE2Xb+Qgn2UUQA0wtwEWWWAm0LlEKmQdej+uZjbHREYWaIo8fH+Xfr2JoGgiUbQUFaCokEMo0FOKafAvE9s6NNCMsVF3QofB3yNiZ8EltGqQBSBC7QDTQFSQFUwwX2BTL9gFL2L3DRXuX2VZadEBJUMSW3oBOwkUFB1IubQHPsR37hoM+S8TakWiUrQGnuKAcadl43wXJ2BcXaLasXFuxiLEBLh0VNWi8vQuL7QpCpR5IojXFsFJp0IrNruNPJ83R+fv1PyTy+XlCTuPx7H6E8nG9Fkp+zPzl6/lfm80W26kb8X724fIucPFa7EqaQjSZXjybW3R1pY07tf7nK1OJxyP2o+j6fN11sOROJWfHHJDlKzBps7gkmbI54yXBuVlwPMaRx++InxOo2ZNsmdzyOKOTHa90ealGWHV/HJB6LLjWaFxX8C8MZ4nUrGeNyb8fJpy4tyNRkMMtpKwpvizHqFkwO4psvBmy5eJRooRrdRkwScknQek8liyJLJSYXk8X/wzfueaqaypRu7Mj2F4skLTTOJ5aFuoJ2avFrL9KpWbv6XHk5as0y8nDRZZy5i2dTTeLqKtL/Y7qw4Mav7b/giliXQSwnQ6WEJK2j13iPHafLht03/Bx/E6GOqyqMskInvfFeGxabBUJfU/yZqWPBeofHanFk3aZ/8AB5/I/NxtpZP9z6/qvFrJLmN/yJn4WG39kf8AYS4mPk0YednTvK7/ACy1pvO1TU+/k+sQ8Q0q2xS/ga/DRr+3/Yv3MfIlp/N3UlOi3ovNTmtryL/LPrn/AESWSSUaHP05mjHc3D/Yfc+r5BLQeYxpJyyNsVLQ+Y6bzX88n2DT+Cy5Mu17e+DXm9K+Rj90FjcWvcfdPq+K4fFeSlJfVlKS/KPZ+kvT2GMoz1CSV2+D1T9P6qeTZL6Sf4Y2XgfI4INxf+yH2MFqtZi0WL6WkjyuFRg0el1OuzvLqVJJ80btH4vVZMiU6Tv3Oh5CvF4d2bLFujH6Ymmxw0mOmlBI836u9T49PGWLFJPj2ZyPU3q2TvFhf+Uz595DXZtTkk5ybt/JqcjX5TzGXVZHK3z+Tk5cjm+WBK6BVLk6SIlkcgZySFSn8FUcpNA/c2VCM8kqR0NPpGknIBGDTtu3wOk1i6fI7NKGONHK1mpXKXLJRqw6tvUxW6z7Z6AyvL6aiqunyfDfDeP1Wr1MXjxy5a9j7p6FwvQeGnizWm0qT9uzNG7UY4u74PGeqUoOdUek8x5LT6OEpZsiTrg+ceT8nqfJayUMW7a3x+TGDpaeSnpsMk6cXzR9NUt/jME3K/8ATR80xaTJptFH6ifPPR9F8Ptz+A0ru3s5szVLuU3+CpNY5c88GjJthDhIw5G6c8jpAXlyOafNJHE8153BosMoxmt/8mL1H5/DpMbxafJc327PmvnPLTz5JOTd38lnOjZ5/wA5PUZG3Lt/J5vUamWWTYnNllOXNsrFCUmkkdufxmm6fG8s0qZ1MfjN0U3aHeE0Lnkin7n03Rek9E/Eyz6mc45JQ+za/ejV8uJj594n01k1uVQxxlK/g3+b9AeZ0OBajHgeSFXSXJ7v9LPpx8pPBlxKVcJs+vZdBglh25IJxa6OV+R1p9I/HWbHn00nDNjljl/9ReHVSXTP0D6x9AeL8nKbjp3DJ2pVR8f9SehPK+LzSeLC8mO+K+D0ePzTqfrF5c3Tavrk6Wn16tW+Tzc8efTZdmaM4SXFNUMx52n27/k7sPZ6byD4qR09L5JOrkeFwatxq2zo6bWx45CPe6bWwcVTNuDUNybvg8TptdSVS/5Opo9e13L/AJA9Zj1WOT+60/k1Q1OaKWyskf8Ak8xi1il2dDS6xrlNsaj0WLU4sjp/a/yNcXVxaOLj1WLJxlVP5RowZsmNvZmWWL6i+xrLpR3IOMzLg12OX2zi8cvzyaccYzVxaNB8GmqfKFeQ8Zo9bi25MUZL8lpNBqVPoI8zn9N6vSSebxmdw5tY5PgZpvO5fHyWLy+ly47/APmR+6NnqYyUlT5By6TBnhKGTFGal2muyfajJh1Wh1+NT02ojONW6fKLyaaUVu23E4vkfSThlefxeonpsj5pPizK/M+Z8NJYPMaaWXEusuNX/ljR3UpKfTQ3I1KFe4vx3lfG+QwqWnz4977jLhr/AAa3p/tu07+C6OdOEdzi6M2q8bizU3CLv8HReJKfKDUUlfPBRyNN4jTKa/0opfwdPT6TDhn9kEq/A7FjTd0NcPu7Ak1a7FOLvsZLgWnaf8gWueGW4p+wMf3/AOBtcATCtsq9htJzqisSVjo7VNOTSS92SjZoNI5uMmm0nZ8o/V305Dxnmf63R0tPq5bqXUZe6/B9gwzbwpJKn7+xx/VnitN5Pwmo0epm05q8ck+Yy9mZrfNx8ATS/KYSXHHAWu02TSa7Npskfuxyq/n8lexnXo9gTaf8hy6V2REb9myFBbTSV0Se1PdKT/gmW9tJuykklUkm/wAiMpCW58cEtY7bVtsiXwSV/FmoHw21z8GHLGGHPucezVhlK+StXD62N8dGpUrn6uH9yqn8GSXDs0wjJzeOTdfyJnBxbs6SuVXHlBt7XYlP2Q19cnSM1s0uRS+2x8qTo5+nlsnfybn90bvkqQ6LVdl5YNQUl1QuPQ/HK4bHyvyRazYnJJ7nf8k3F5oVIGjSDjKuC3xLkFEttcgMc/wKt7ugvYgF8Ex38glwbQSrluqvYr2oYqlC7AkSqhXXZcUSSAqaVcIF9XXISLi0pJSXFksF6TOtPqPrpPjtHSlPZnjqcae3LxJeyOXNL7qVJnR8ROGo0uTTTlyv2tnn8vOx08dy46sYqqabdezKjjnJvbHhfJn8ZOe/6GZ1KMuH7tGrNNxyvb0/g8ddoCUZLuhb7GTk5IFolaiin0XRfHTIoCMnHIEm/klFl2A3TJdgHZQMSe4BEIiMCMqim2RMCMotuwWBdovvoEuP80WBi4jycXzmrSi8cZM3+Q1cdNhdu21weT1maWWTbttsDNmblOo8yfSPXel/FS2x4+6Xbro4vp/x8s2qWTLG0uj6b4DxrgoyfFlwdHxWj+jjUYxtpdnYwZ46eO/KuIrpkwNYYNI43m9W8k3gxStvhmuJtS1eSf8A1LXNqW2CfCOplliw6fYmuEYfG4foYU5cMyeX1exNJnonDj1XN83rKbjGR5vUZuXJmvX6jfkfLOPrcylJRV2ztzywDHCWq1SXtZ25KOk0+xP7n7mfw2lePE82VUk+LB1uXfkfNnQZdRkblwzT4bSPUZd8/wBkXdmSON5ZxjFfddcHfyPHoPHRwxaeSS+6gyR5TUc/ThW1cI5Tbb5JmyucueQF2YrS12PxRbfQqFWbMC4MVZDMf2oDLkdtIKT4E5DLqVKQNojIQQKMSojYkaXFL4CpfBIhxiQNwQ3zUUj9Gfo34n+h8BjlKNTm1J8Hwj0vonrPKYMSi3KWRcL4P1H6X08dL4/FjqtsUq/weD5nk2Tl7/h+P/8Ap2/7RGbhjXJUJy8nz30Abim74KkqBT5IqTjwLrkdd9gySAC6InZUlRS7CUbSfsBJUMjySUeApSLKaoqwIyrotsq7ALhoCRZEGVJtDIytcsGl8EYBOqFz46LKYA3RG7IyAVIBPkN9C5LkBilwXuE3QSdiA7J2AWUFS+AJr7i9xXYASXuLlwPAnH8AKTddlrsklRSAIuwbB3BRNclp0UpFBkyKbJNV0RSpIm4ALYyM17glANtfJUmvkWDIX0n9ZMcR8UybV8B4zy+P/Mejr2hC2SJtB4xjFIcuihbuwcsbiMfZGBlxycZNM0Qd8iJ1uHYnwSBl0VJ8FvoW2UWUUQBc+GROy8kbQqDpmasOfZVhxpoGQUUWMTEXQ+DTRYlHEj6KZVlQP9waBkvcuLDUMXQS/IEXZbAuTS6LjIVO64Lx3XIDJcgJUxiVk2gXFJ8UW8VrokVQ1N0VK5HnU8eim18H5u9YT+p5rUO/7z9Jeo9z0U4pex+a/VWOcfNahTjS3WdvB/t5/kf4cdKu+TieXzfTladHdv7WjzXnYSnKknVnvr50P0U454UkrClLJhltSbQnwtQaidieOPbVmolZse/JHlHL8jhX17pdnallWOLSic/LinmzXt4slDvHQ2wVHSfSEafFsil8D10VC3Hd2r/kOOOEVdf8F0U2+rAz6/Gp4XFHJh45Kd+52pqwNoUvTw2QSHKVdcESJQRi1M5fV2jMeNbeQNdD7tyGYZ2gH6ac8M90ZP8A3PWeC9Q5cNRm00/k8iT6mzlNoFj6vodZHVVJS4NE8lSpSbPnHh/MzwSinN1/J7TxOshrUkpJP+SVzsx01KX9zpE3p/tYOfFkhGm018io5IY1UuGZrLpaWSxrfN/7jpanLlW3HBtfg5mB5NVkUFe1HodC8OixpTjzQFeP07hJZM0Wl3yhus8lumsOGPXFganyGbVNYsGN7enQ3T6fHpksuZfc+eQsFoNHJ5fq5FV82wvK6qGKDjBbmjJ5Dy727MTSS9zyvnPUEdNgl/qpyfuJNLT9f5yOlm8rpV7Hz31d6oy6rNJKdr+TleovUeTUTnFTtWeQ1esyZZ3dnbjjE1uz6meWTlKV2Biq7aRjxZL7Y3ek+GzeJTMslYiU+SZZCG23x2MBzna4D02J5XdB6XTTydrg6um0yxRVpIAdLpY43broZqc+OEW+FQGq1EMcGk+TianPkzTWOFuyC9Zq3ObUW+Tb6f8AAanyWaLcW1fwdH0r6XzazPHJlT298n1bw3iNN47ApJR4RjqjH6a9P4fH4YylCLkl7od6h81g8fgdZI711Gzn+qfVWDSYpY8X7+lR5HQaXW+f1m7LucZdGfxQajVeQ8/ra2tQbpU+D23p30th02JZs8bklas6Hg/T2k8ZpoTkk5/n2H6/VZZy/psEm18pEqOX5/F9ZxwYFTXHB6HxEXpfDYcE73RXNitDo8WFLJNb8nfIWu1WLDheXJkSil02ZwTNqMcIueRpRXyzxXqj1PGMJYMUtvPaZy/VHqPLPJLFhbUL9jx2u1E8ybfLLgV5fyk8s5W22/yceWRzdyDzxkp3ISd+fQOK3SpHX0OkdKW2zmaGH1Myj+T6h6H9KZ/KZIXFqCMdXFc70/47PklGcccqi07PYS8g46nHilKouNbf+D1XkvBYfCeMiseO5uPLSPnXkJS/qcWRLqT/APJy+2jt+i8kcPqvJjTSW4+y48mOGJSnK+D4N4fJPH6mxzXc6PsuiwanURhd7dvuZDssv63UUv2o53qLQ6eWleN051xXZuzZI6PJshTkxGLFLUalZdRxBc8k2pj595P0Ji8ppJzyYts6dOuT5b5z0lrfF55qKllgrpJc0fpnW6mO7+n0qUnLhnmvKeIhHU/6qX3d2jpx5u+T6SvzU5Thk+nKMotdodizUu3/ALn2D1d6Q8XrcW/T4I4M/P3RVW/k+TeY8XqfF6nJiyJySfaPXz5dcrzh2n1Uox7N+m11dtnnMeVj8eb8nRjHr9PrX/3P/c6el8g1L9x4vBqZQ6lZu0+tXybMe3wayMndpM3w1S2qpJnitPq1L+46GHWP5YZx6/Fqoy/dyasOoyY25YJt/iTPL6fWL/uN+HVf/UDHptP5GEqjlg4SN0JqdONNfyeXxahSS3c/ybMeacFeHJT+G+Ay79tLjsZhyStbjnaTyH2KOaGyT/u9joYpY8nKlF8ezCNMMiJkxQyxcZxTT7AjH4JvaaQHE8l6V0mXI82jnLS5u1KHHP5o5q1HqDwmTbqsL1+nX98O4o9tiknH93IShCSe6v8AJrUxwfF+Y8Z5CNY82NZPeE1tlFm6en72tO+qYnyXpfx+ukskMbwZf/5mJ0zjZtN6h8HP/RzLyGnXSa+9L/3Gwyu1snCXXBNzsxeP9Q+O1dY9RL6Go/ujkW0630Y5YueNpx9mmNVmf3ICK7Q6eGUehVKPb9xoFKpWO/tXAvatzadjE/toBmOUF8WcL9QM2XT+CebDklCSfaOq2ovczh+ppS1ejnh2ucX7d0SjyXp71/5TQyjjzyWeEXVTO9qfWi8nFuO7HJ/23wfNfKaLNpNTP7ZbW/ZE8d9TLkSjlWNr54sjUd7z+B58j1MYq/do4j/dR63xmnjlg4ZckZblT2uzg+d8fPxutcJxajPmDfujNjtzf4wtcAZNsWnKVP2QV2+AZKLlbVtdDG0/fdqvgCUknTtsJOb54il7Fya2/bFN/IKmNNxd2iozTeyPP5CSez75L/APC4itoZTbU9zm/ik+BsaaqxVKKt8v4CxSmnTjwaGTXY/pTWaN8doVmrNi+pBddnSzQWTG01wYcCUVLA/tt9s1GK56dDYyuPPZeoxbMlLhCoupUdeXKmdM06XK39rfDEKmiQe2aNsuj06XwHilTQjFJyXsNUQ0bm5jYmh+Ln7ZA/TTm4tuLS4/IjJRcWSi6RVT/JZRffQFSJbLtcxogFY+i5XxwVJfbxwHW6q549gBt10Ek2uim5ONLj+UVGbSAtIJx4u3YEL3WGSrC5O1zyVgnLDmU4cK+aJPsp/tf8Geudiuxmlujj1eK7j3XujVjmsiU7tS5Ry/D5bTwz5XRs0zlhm8EuOft/g8HfOV2l1sugNzuywJJ9ps542LcU/4sFuqI5Eqwx4ZRxrI6p+wprkjk2qt8dEjLbJSfNexFVPoC6GZsn1G5bVG/ZIV7kET4LXZXSI30AafPZTf3dgp2QA0XSAtksoJ17MD3IpFrkCLsKcowg5PpIiSXLOP53X/AGvFBtfNAczzGrnnzNJ2k+KMmkw5M+pjjpvkXkbT47fR6b0xoZpxnOFyfJR3vTnjmpQqHXfB7jS41CKuNMw+JwrDCLUV1zwdeMUsTy5G1FclhrLrdVDTwbfb6MPiNK8+d5p9PnkVn3a/ySjHnHFnXUY6fDtg6SXsduJ/XHq6T5PJsxva6o8f5bVyyZNqbpfk6nmta1BpS5PM58jcXKXZ3jnaz6vKop8ifGaf+p1Sk1cUIyyebKoR55O/pcePQ6a3W5o6bjIfIZljgsMOkcqc/wDLH6nLvt+4vx2B6rUrGk3b5/BodHwenWOEtVlXHtZn8jmWTK3/ALG3ymWOGK08OIxVUjjTluZhoP5CigaHYo9BR4oGqCUY9gYl0XNnOtxWSQiUwpSsUyNIQhImSDjEOmVEMjSRT+TRhhuFxidjwOhnrNZjwwg5OUuaMd9fWNcvoH6N+n3n1H/UckHUOI2j7tp8X08ajXsjz/oTw2Lx/isOOMdv2py49z1EorbZ8fy9/frX2PDx9OSZNr3BcrJk7FOXJzdTGVS+CtxZFBJNFLsOXQt9gXKmuhck/YMgAQk06Y2LsW48lqVAXJWLkg91kavkBTRTVBtUymCgJdFOyv5DJqdlS6Bi6DTsBdv3JYclYFAQlAO17lxbAKiqXwWyCAJxsBJ0NBmUAr+SyrphVfIFWSyppgPoBlk7FJ8BKXAEmgHwHuBfYAgvsNggCXZUiLoArfyTcDZLBR7mTcUQIMqQJdi+kUvuLggMZoieXx/5j09ey5Ax/cNlEV/cdKybaDi+BQUADJd8Eoi7ARnjXIOKX3D5q0Zb2zZm+xrTtUC1yBjlfA32NBb4ZTYUmA+gI+hcvwWy6tGWomKTfAwVFVIYWIjSGQBXRadMoa+hLfIy7QvICGx5RTVMvH+0KrB/VQGVYt8NDYPgFDKFgxVSGt2B/cFhkei0rLgrQSVCAWqGYuXRT6Ki6kaSg1+m+rhkmu0fAP1e8TLRaqWrxxuLdM/RLW6J4H9TPCf9S8Xmiopvbxwa4uVz8nP25sfmKOslv2/4HZMX1o8pW/wZvJabJofI5MGVVtlRv08lKKv4Poc3Xyr+fjlZcEtPPdH2N2j1UMqSbNGfCpx6s42ojPS5U4rizSO28UZclLEouxWg1McmKvg2JqSsspIUFEtrkjXBVSQFlSfsLlMlDQHHkpSVE3xIC2lUwfqr5L3xLAnUY9yMCyPFk+46svuiYtVpXIVTIT3MKasy4VKH2muLIyS24SumjoeM8rm0mVNZHRgzSBgkwlj6P4HzL1+3HPKv9z1q8JKWn/qXKE4Om+ej4npdXl0uRShJrk9r6e9WauWJafJnqL4pis2PbYsun0UWobXIu56ySdtKzJoNPptTj+vLUxvtxvs3Rz48cHDBG2uiYzY6+CWl8dp97acqOB5Py2TUTe3iKMvk9Rk2bs8tkfg8V5/1FDT3jxT5LOajpeofOLSRlGOS20fN/O+by6jJJb+H+TF5ry+TUTcpTvn5POajPLJN8s7cSxlq1Gpc5tX2K3GW+bH4l9RG6GRnT4C+q/c06LxGs1s9uHFJ300juaT0R5bI19SCin8mbcHnVJy65N2h0kptSl0esx+gNdiUW8kX+Tq4PSGeEdryxS/gn3g8rhxwxr2ujPrdWsafJ73F6LjLHJTzqwJegNK2/q5m/wCCXyD5bLJm1WXbCLdv2PZekvSM87hmzRa93Z6fQ+kfGaLLGUIuTXyehlm02i07aqKijP21YVi0+m8bp1CLjGu2eT9R+qZqT0+mlb64MXqf1Dn1Wd6fSypN06D9L+mp6uf9RntpvmyUc/xHhdX5XU/Vz7mpNPk+j+K0uk8PplFwTnXwVFaXxmBQgvuRNLps3kJ/VnaxGNFLPqNbnrF+1nUxaXDp8STv6vuwcEcWmg4Y112zj+f83j0cG1ktlG/yXkcOhxSnmnarhHzL1H6hzazLKMZNQukkzN6g83m1s5f6nH8nn3JydsuBuTJLK+bYUcSUblwhO/aDlyucaTNBOuwwf7eTmZsM4f2ujoylJNN9Hr/TPgtP5vBLEq+pt4LOsHivC43/AFcG06s/S/6XYFLxsJwXNI+YaT0lj8dFz1S/b0fR/wBLs84YpRhe1GeutHr/AFRgU/GwcvaVM+Ieo8csOScoulHK/wDyfbvUeWOTx0ufY+L+o4p5c0VLjswMP15YtfpsyXLrlH2fxXks8/GY4RTuUUfG80YywaTMlex0z7P6O1Oky+JxZpwi3GKBGjBoJ/V/qdVkpJWkxGfUT1Wf6GBVFcNha7VZddn+hgtQvloOWXB43A4RallfyYaJzRx6BqTluy10ZFjza/Ms2ZOMUNwaTNqci1eodRT4NOOW5yhBJRXbAwavQ4s+VQgkkl2fM/1E8VosWolGGSLk/wBx671h6pw+LjkwYZJzqv8AJ8b875zLqtVkyTyOW6zp45+6xbHA8lp1p8zS69jPBv4HarUPN+QMWKUj2SuRuOddjY5fyFHx+fbuUXIXl0+XHW+Eom9jON2m1G33NuHWv5OJGUojI5Wa1Mel0+sVfuN+m1r45PIwzyXubNNrXFrcNV7TBrrpbjpafVKSVM8Xptam1LcdHDra53DUr2WLVb4qLadfJqwZmpXiybJL29jyml16tcnT0+ri/wC4axY9dovISUYrUw2r/uXR0ceTFlalCaaPK6LWNKm04v2Z0NLPFK3jnLDP8Phl1HdlF/uh7AxyZFJ7lwYMWvy4Wlnhuj/3xOhgz4NQnLHKLfwnyNg0YM/5HtQyKmuzG8DX3IOEpQ4l0Ajy/gfH+Uhsz6eFpcTiqkedfhPP+DbyeI1f9Vp48vBl+P5PZYsqrg0KSmqA8T471Xpcmb+l8rgyaDUfE19r/wAnbWHHqI78U4zi+U49Gzyvh9B5LG46rBDIn8rn/c8xm9L+X8XKWfwPkHGEefoZeUyfYx0ngyQy8dBWk6OPpfVa02VaTz+hy6LN08iVwb+T0OD+l1eD62mzQy431KLtM1LpWHNHe69lyZliW9twtNHQ1GHJCmoWvkXjpS5jVFR5/wAj4fT6hX9JW/wcpekdLN7pY7/g9vkjGa4VFRxpIg4XivTXjtHkcoRn38k/UDw0fIeCU9PFf1On+7H+Y+6/8HdjGrDjscXGcbvjklWXHwXGpxvcE1/cuz1H6h+G/wCleVjqMcf/AIXVW4beov3PLxlbSVf4M69MuwO3dzN0kWpxaqEXS7YUu+QWpPiHC9xqKcYpb5ybvpIL966cfiwkopLck6AbnKVtUlwgKqNfutlK2+2E2v2qP+QXH2b5Lo0YZKSp+xk8hhb/ANSH7kPi6aoZkjvxllSuU4vNhbvldmNp3wbcjlp81NXF+wGrhtqcVSZ14rnYTiuuS3F2mLjYxdHSOdadPktpG1RlGCycNP2OXjk4yN2HJujRQ6M3ufAydzSk/ZC0lVjYNbdtkCXJLgkZJSTKyw5ZF0jQZlkpTtJAySrsjcbW1UyAUXZLBkwLk/8ATqJemjknk2Y48yV9gki3CVptP8AHcgnBxStdkhJSRN1gCU5cly7K9wsXJbkA4Mftmo20qAfRKFYM09NnWRRunf8AJ6fzWXHrtJp/IYMUIOEUmors8zJWdHxOocYvTSf2M8vm539dOK36aSyYVJSq+eSSe2P7kzJglLA5459KTcf4JnzxrcjyV2PnLby2D9SJy8ur47AWsSZKOt9RN8BK6s5WPVW7NWPUXwiNNT75ZToXCUnygov7iUNjhls3Xf4Fu4vkbizKNp+/AE2t3HRYBr3LRTZV0AZPYFOyMCVbGVSFwsPJNQxuUqSQGbyGoeDA2mk2jyWszS3uUpNts3eY1jyT2p2vYwYMM9TnUEr55GDX4TR/1OdZMltLqz6d6Y0WJYYznSZxPTfi4KMVt6R7Hx2kaS+3hFkTXRxaeNJQd+5h9Qax/Tjo8De6T+6jbrNTj0WBcP6jXBy/E6eWfUf1GVXZ14jPVbfHaWODAm393yZfJ6xYoNWa/IanFjW1Omjyfl9U5ykk7PRzHKsHkMzy5G9xyNVlbexPk06nKlB/Ji0WKep1a4+1M6Riuj4LRRUpZ8y4QeuzRlkaXXsO1eWOHD9KLqjk5JylJsqBnKUpVDu6O/47CtBoPqzV5Z/8GLwWj+tleoyfsiO8rqnOW1ftXQ1ph1uTdkdu+RFr4BnLdIiXJAUFbNeCHQnFD3NeJbYNmG5BOoroTkkTLLoVKV8GW1AtkshKLCjEmMMjSRDiVEZGO0gZig2+D6l+kng9+pWunB7V1Z8+8BpJ6vW48MY85HR+jfRPiF4/x2LFt9keL5XkyY9XxfHvWvVaGoYYxr2HuaoyXtJvPmvqHTaYp9lbiWQWuywV2WFW3wCyn2QKr3Lsj5RVUBZTVolksAaplp0XdlS6DKPlCpqg4umSfKAUi2W1RTAoidEqyUBe78lNlMoCSdki6KkCmIGXZb6BTLsoF9lBPkpqgBkgVafYTIBe5PgGaLIApoq6GuNqwHDkCiEapUCARVET5CBS32DQ2SBCQtogUigtDYcWLZAhpUgIzDsX0n9Xt2jcYH7iovbI8vj/AMx6evZ4qUeQpSLizoyqK4Iuy7KA0RVxFzXIWF8FZOwAfRmyx5NMv2sW1aoDPCVOjTF2kZci2yHwlcUjMFS7KXZc+hMH9wWGsi7LXQD4CifAUXYq7DiQMLTpimHBWaSmp2FNXEFKi06ZSKxP2Gp2hOTiV/IzG7QVGROipdoOASiu0DdSCJVsIZBjFyKgqHosEcQZKpDI9EkUTE10xHkdLHPglFpNNDIuhm7eqJR+c/1k9ISwZZ+R08OY8uj5lostUpKn7n699S+Hxa/RzjkSdp9n5i9feDXhvNTjir6c3aO/xvLf814vkeOS7GKEtytGbXYFlxt1YvT574NCmnw/c9zy1wsWR6XU7f7Wzv6fJGUV/ByfK4Uo7l2mM8RqHNbH2iT2jrFT6JHoDM6g2agy6rKo3yZJaj4E67N/qGOWVmasdH+pBlqjn/VAlOUifqtU9VPcO0+ok390jDjSNEQldTDnUh2/cciMpRNGHNI1Ga15MVmTJkyY+omzDmjKIbjGUf2xA5sc8skh7jswNmqGnxX+0DVQWxqIGHT6pSk4y+TbhcoNSg6Od/ST37kbtKmlUvYsSt8fL63TxajkkBi9a+R0eStzdP3FZIxlE5Pk9NBJy3R6NsV6DX+tNTr8e2brg8l5byLytty5OflzqCcV2YckpTk2WImbJKcmVDG5NDtNglklweg8b6f1epi5xwyarsalcHHpXKuLPRen/CT1OWOyFq+TTotBpMGStXlcdr5R6vxnqLw/isLx4sW+dcMW2o9N4Lwum8bo05YY/UaNjxxjbtV/4PG6j11ibtxpr2Mc/XUXajExlSveyzW0k+Cp5PyfO5+tZxf+ljq/YCXq/XZF9mK/4GUfRlqVGwJaq05p9HzXJ6m8rJP/AEp1fsrM0/L+ezOoY8tP4TQwfQdd5TDpISyZpc+x4jyvmtZ5PUPDgva3xRljo/M+Qyr6sckV/wDUe19Nel8Wlxw1GolyT0MnpT005OGp1WN/m/c9RrdRi0WH6eGO2TVJIrWa+GOH0tNF/Fonj9Jvh/Ual38JmbdWF+O8dl1clm1Dag/k6+R48OL6WN7Yrsp6hQxXuUYrpI8b6p9Sxhvw4p/crLJo1+pPP4tJCePBNua+D5z5XyebV5W5Nu+xWq12TPklKU7bMbbcrbs3OQMrvkq0lyMlKomacrZoFJ7uhe2SZUZ0zVpcUtQ+FaADDp5ZuD0Xp7Pl8TP6sJ00L0ulWLGnVcGbW51CL5ozYO7571Zm1eCOKTVnuP0m1GbJic4O4pco+FZs882oWy3/AAfY/wBJMurxYKUaUvkxdhj6jqoT1Wmljb237Hyr1dpHp9VlXacWfUdR5PTaPTZMmfuj4x679Rx1ureHSQtt0zMtoXGOTJ4eM49RlyfTPQOCWq8Tjjjl/wDefOPFY8+LweXcqb+7/g9r+mmXUrx0pYptS90Sj2ms1WDQ4/pYo3kfFrsV4/RPPL+o1Vr3plaDTOOf+o1Cc5Po2ajUV+/7ILkgzeb1kMWPbjltjFUeI9Q+sMOg00sGBxeVppyMXrv1PDDknhwyvtHyTzHlcmbLKTnyzfMo0eoPMZNXmlklO5Nt2cCUpZJ7mU3ubt2Ow4jsisWOzr6DSZJJyUJbaFaLDc47on1j0Jo/Ex0mOWr2y+paF6yM48d4KGGeZYZHsF4DTa/D9P8Ap4SZ5/zGlx6L1fkxaf7cLnwe+8XNYtHBx/dJHO9rj556l9BTwwebRul/2niPIeL8hoHWfS5Evn2P0RDDOUd2SJcvF6TOowzYozxS/cWeexLxH5qjlYzHmZ9x9Yfpp6f1GJanx7lgm1zXVnyj1J6P8z4dueTFDLplysmOXB38fn5rnebHOx5qV30a8OvcWrkcT6s49jceTcd9Zep0mujL39jo6bWpU93R4/DklFG3T6xpUB7rR+SjKkdXS6xbbUq/B4HS63hcnS0uue79wHu9Pq5pq32bsTxTayKcseZ/3Q6X8nitNr/uX3WdbR61NpqxqY9pi1Ou00f/AIlwzY/+6PbRu0mq02qX+lkT+U+0eVw6uT53S/2s0w1GCbX1IvHL2yY3yv8AAR6eWN7biy8U5R4Zx9LrNbgSamtXhXuv3o6ei8hpNYmoTX1F3F9ga4S9x6alGn7GZwu66BxvJCfPQB6zRaXW4nDPhhki11Jdnj9d6R1Ol1EtV4DWS0ORc7G7g/weyhkTb+RsamqZqMvA4vUfk/HTWH1D47LGCdLUYo3B/lnovHanx/lMH1dJnx5ov3jLn/Y7ObTYs0NmSKlF9pq1/k8r5b0VpJ55avxOafjNVHlSwv7W/wAom/pJXWlo5xfCtGWe6LacTiPzHqXwNQ83o56zTp09TgVyr5aO74zy/ifLwWTR54yVU01TX8oul5wppbnRa76s0anT3zCq/BlUJwk37BGP1L43B5jw+TSTjz3B/EvY+MarTT0mongmtuTHJxaPurd07o8J+pvhXUfL6aHEFtzL5/JLPx08V/jwa3Sq3YTXFN0io/bxdkmt6Mu4Yygm1B2HzKNsBXHhF7nt5AqCrkKT9yLe3S6Dht9+7AVcpdcfkbie2NSdsq5Kbv8AaU5RSbirsv8AGS9fhjmxqVP7eeBE9mfTuMXUonQirhUl7HJ1sJYszyQdKTOnLHTNJNd9khK6Q3NDfFSq7ES+1o6xzpj7G6adSoXFqUUSLqdG2HTg7SYae2VmfTvgep0q29hT5pTw2Z5IbinS2/JWSH2uW4QIGJcAx5+4LciiSr/uD24/p/u+4D7SS2gWLk/7Sr+4gDMaCkK3bRi+6IArsKiEfCoCk5OW34CadEhxyFKVyoiwtR+x32Um8c4zTunZTvcXtOd5011JwzamCzwhUPd/k5WqyyjKUJM2aHV5Hp82hf7ZtS/yjla+Lhlpnn8njx05pOSf3WKllCfQWLFukro81musFp5SnTOnplIHS6ZTcNsIxd0dHJg+jNxnVkrUDibXDG3xwBFRQTq+CKvkplEAhCvcJ9AURcstKwox5oBmOl264OP57XUnii/Y3eS1MdNpnX7n0eR1uVylJvsFKyZHJu+Weo9JeLyZWpqFtnD8JoZ6rUxclcUz6l6Z8fkwxUnHtBl2PCeKnUIxV8cs72fBg0mnc5z/AG9g+LyPFF1xwcL1VrZuX0INuTfsa5ltS3GSeSfkde439qfH8HXbjpsChH27MPidOtNpVlle5q+RXktTWJtunR6ueXLdYvM6pfc/c8zqc125OjRrdQ5ztuzka7LSaXbOsjOlZsryT2R5tnc0OD+k0X1ZfvfRz/CaJyn9fLzCPLRv8nqIza+nGo1SNEYNTm3yb+WZ9NhnqM0cUIuUm6VB7ZSTk1UbO94HRrR6eeuzR5r7GEpmqePx/j1psXM1zI87mm5PntmzymoebK2ujn9kUQ3GuhUUaMMejLUNxx5GydKiouk0LlIxXQM+2Kb5Dkxcg0gQEQ9pkFFBbSojJCiRQ/DHdLaDjidLw2jnqtTHHjjucmc+q1zH0D9JfCxyaparNHhdH2/SQhDGonz/ANIYI6DSY8f/AGo9bp9df27j4/m7+3WvreHj68x1pdAbhMM6nGypTObsdu/JN35ERmGnwQOUy1k5EFbmBqu+SPhCscr4DfQFp2yxTdMKMgDkuOAKfuGnZUugBfRQM3RSdsKuXQLdBFSVoKpSI3ZVUQMoQiLYFFMjdFPkCpAPsOSoEAbotSKmAuxA+yIXdFp2UGwWRdhSVgC3SBLXBYEXRCn2DLoC5IVJUGnSKn9yABSL3C3Fol1wA1Tt0XQpJPkOPQKqSAkMmwAgSpB0VKIAouii5MnXoOwsHN2TCMzR+083j/zHfr2XFjYx4M0ftka8fRqIS+JUMh1/gDMqYWF8FDI/aXYL7LfRRGK3RToNsTk7ArKk7AxuuC4u3QSRhpd3wKmqdjQJclFwfAQqPwMiAE1RcFYco2rAUakJEOaqJUexkI/aVJUzSGxVoklSKx9BVYANWXBURrsvGgCaskVQ3bwA1QWCRKsGLodDkKBcMZB2BkXDAxTp0BrRU3RceiS6Cf0tO2MgK9xkQUnyXGmk13TPzP8AqrvyeeyKfUVwfp3ND6mJxq7Phn6z+FePMtXGHHUmdPFk7/XHzTeHxqcXGTYeHNO9qGZ8birvowQ1v0crT7Poa+bNbtVFzwSb7OV4+U46ul1Zszap5cdKLaYfjtMt+9obKV1IXSsVqn9r/geuhOdWmqOkR5fyGSUc3PQmGTcafLQ+9/yYYpxMUaCRENhRmIjXjNMDLhyI0Y8iKlM2h8EjRAi4y2j8OczkLB04z3RKMeGe00453EovaVQ0p9FgVl/bwcTyu9ukdufTMqwqeSn0xR5j+kyz5/I/F46TVyR6hYsGOrjyU445e1IRmuf4bRwjmjePc0+j6f4dL/puyGn2cW18nlvAR0eLUQlnVo9l/XYXFLB+1IrNeQ8x4Oeq1DaxS5fsJ0/pKMo/djn/AJPcw1TS47YMs8n32T7YjzOD0MpQ3LTxS+WP0/ozG5U8WLj5O89ZljGr4F/1mWMuG2S9Uxjj6JwNbn9KP8DY+j9PDlyhX4NE9Tkf3Ocv4B/qc0vtUnRn7VMNw+nfHJKMsqT/AAdDT+mvGcOea2YsH1IrfJuvyHPU5P2xbJtMdCfjPGYf2Ln5HY8Gi2U+kYtI5Ri55HaoXqNS5KodBW5PR400sSd+7MeplixweSTUYLujnanV/QxSyZJUkeM9S+oZ53LFjm1BfBZBs9VepVJT0undJe/yeL1WZ5rnLJyzNmySnlb3N/yBNypc0bgpumTdQG5+7sqUigpz4ENuUqQyC3yo36LQSyTVq0WDPoNDLNk5Vo9HpNLDT41xQenwQ08eqMXkteoRdBFeR10cUZUzzmXPl1WX6cVe50MzPNrsqhBWm6PoHoL0RPNmhnywW1c8mbTWb0P6Hya7Jjy5cf2r3PqOHBovTujbe2ormxmq1uj9O6Br7YyS6PlPqb1Jq/N6qWLFJuF1SIa1+sfU+p8nnlptJdN1wL9Nem5Sms+o77N3pbwGPDj/AKjURuUldM9RFxhFRjGnXCFwY9bp8P8ATPCnUtrSZt/TrS6rSKcZO0+mTxvic+r1G/PG4Xwj2GHBpvE6NaibjFRV0zFD8+zBi+vq8u1RVo+e+vPWsfoS0mjnKlw5fJh9eesZaubw6eX29HzTyGfNmctzu2a55GXzXlc2pm90rbfJyVUnz2bM2BtW+zK47HXwdAWOMVJHU0mL6iW2PJyI/vX8nvPQHh15HNFKVK+QHenvAanU/wCpDTylE62pc9Lp5wTknifR9O9KeN03jdT/AELqSnD/AJPCeuNHLSeX1un9m21/HZx/8m3Bx/UedSjotUu2luPcej4/1Ol+tkX7TwOvSy+loZFL/wBOaPTehM+TJpvpwnKPBL+q9vK839xUlDFicX2FgUNNpdze4mkxS1MnklH/AEzmC0jnm02zJHo0arD43P4qWHJhjLJXH8mPW52n/TaX93u0M0GH+mxvJne5/kD5z6x/T2Gp009bpsEcbjzKUT555f0f5PxeJapuOTC+UfpPFlWp0OohljH6WSLijxfmPHKXh9Rpck4pY03jl/7Hfjy9RiyPgTyNZHCtrXY3FlabO75jwmNrLkxzUckbco+zPOuLxtxl2meznrY5WNuPM0rUuTXptVNSTbOXjkNWSlZpHotNrOjq6XWtJVLk8biztc2a8Opale40Pe6PyNRpyOhg1ybTUjwmk13Vy6Opp9dzxIYj3mk1rVSWSUX8m158Wojuz49zXU4fuR4nTeTdKzp4fIqSSuh+Jj2GDyGrxRT02WOrxr90Zupo6eg8pg1L2ybx5PeE1yv8njdPredyl/ybo6rHnSWbFHJ/9S4kv8k2GPZLDabTtdgylTXFHA0Oq1OOv6TU/wBTFf8Ays371/DOnpPK6bNk+nmhLT5f7oT/APyTR0o5PtQXDSszyW5Jppx9mh0XSQBTxQyQ2SScX2mrPOeV9HeP1E5Z9KnotR39bEnf+3uej3UFutAeGnqfUXhG46vTf9S0kP8A5uFtTr8o2eN854rydLDnUMvvCapr8UepniWTtL/JxvO+lPEeT/1ZaZYtQlazY/tkn/7jcTFR06tOH7fkVrdPjzYculzw3YMsXGX4OJLReqfB5EtPlfl9GnzjkqyJfydHxHqXxevzPT5XLR51w8Wf7Xf4+TP20j4757Q5vFeUz6LNGlCX2P5j7GKPdn139TfTuLXeHl5HSY1kzadW4x/uifIcTjLlexY9HF2I5Nui4xp2wrTuik5baRWqvLJ7ai6Bg4rrkua4+7skbTpLgRFKMZSuTpFKT5pWhjVRpxK/xRQWN1JNrsHV4d+OV/4BjUZ7vkfH7jcSxxcTkrwy7QrLB42dHX43Cf1VG6XLM2pUMkVKKo3K5WM0HTpjBVMKKOkc7GjDkppfk2xluOdGkbNNk+3g0jVFJJSl7MfNKWLgzKptJ9N8jt0YT2Qf2qgEOPJIwlJtxiOzrG/uSdgYcuWG543KLapiASSW6P3ElIvHNbvuj9pQmMYxsZFXEH7dxcW4gWRSp0SSsCWPcA7gvaRS3Y1H/tVEjPZwAK4bRUlTsqT3SstJN0SgZPhhKtpL5aIFilHbJT+CeSw7tOtRFWm+UQfp5QalhyfsmqRy8k2NSuX9SOaMUoVt7NWmxJ00Knp/p5dvxwatMtrR4upldY24Y1Q9ycrQiEqQUXzZlsauuSl2TcTcZojIpXwVJ2iroiwZAE7GRVhRRTa4CnJY8TnN0kXCl2cjz2stvHF1XYHO8rqvq5pNO0ujmYYvUahYkrtl58r5UXbZ6f0j4bC4Y803eXI6X4IjremPGLFPH9vCqz6NpMSWOKijL4HRYMWBYpJOd8Hq/HaJShSh+1W38II5GbNj0GlnnzW+KivyeW02PJrdc8+W6bvk6vrDV49b5COk0kaxR4b+WLxY46bEo30j0+Hj81y76/ianKsUJJdI8x5bWb3tR0/MayP0Wt3J5jJK23uXPsz08xyJ1EpKLcjDpcc9VqVFLhMfrtU8ijh4VKuDf4nTRwaX6zX3I6I16iUNNpfowj9zSs42oyyto0a3PKbbfyYcj3yUYL7nwFa/CaV6zWpZLeOHLT6O153WRWOODHUYRVJIvFhj4zxaTdZ5x+489rJynO3OV/gVoE3bspJt0T/NjMSswQWOHJqxx4QrDD7jQ+EYdJAzdKhMmXlYqRmtKcuQH2WRLkLEiOiiooIyq4jIoGI2CMVozDHk916I8fWVZpR66PJeLwSzZ1E+m+n8EdPhjE8fyfJkx6PB49uvW6KShjSNkMvJxsedIfHUHzdfTnp28GqlFm3FqNyOBgzRka8eQK7uOSkNiuDjYtRKNHQ0usVVIDUygoyhkXHYcYFF40MKiiyAJdlBvlFNUgLT4I3aA6KcgCfKAaphp2imrCgIwpKkLfAWpdETsrcU0GRXQcXYkm6gHSVi3HkKMk+y3T6AW3ZTDlHgW1QAMhcgQLLQtuiKVMQMui1IBu+SihqdkFp0EnaAurBceSy10Ch2k2hlNhAS6FyjfI2SsDaCF04kUxvQqa5Y1aYluRUoi4txYW9jUUF7EJIAaBkFtkSROvQvGP8A3REwG42ebx3/AJd77pGVbZj9PLgVqEFp/b+TaHZY3ETh4m0anyjLkW3IWh7FZJVwMT3JCcyABz5J2rE/3D8fRkJm6lYcZXGgc3LAxSp0RacRlxdqgZIpEXZfQC7GJWiKODKfYWNch7TcQeLoKcLjYuLp0Pi7QRnj3RoiriJnxIZilyFqpqkXjGzVozftmCNsOgZg4p2gp8xCkzdDMLsGuAY2pAaJKxLVSHwf29gZF7gOxu4lsVhlyMnIICX7gouhe4tP7gjRF8Hjf1G8RHX+MyRcbtHr4szeTxLPp5QatND0Wa/JHl9K9PqsmCSra2jy3lsOySkvk+sfqj4Z6Ty+TNGNQnZ878th3YXtXR7+Ovtzr5nfP16rN4rZkjT7OrDGo8I8vodU9PqXCTao9JptVHLFcqztHJpXQvKuGMXQMuU0aiV57zMe38HIvg9H5TEpRdr2PO5YVJqvcVKgUaFjISEQcntiLjqXGQ1u4tHOzpqXBqDtYdVGXua45IyieZxZ5RNeHVS+RR3/ALQa+4zabNuNESArDxSe4XZcbA6GOafBcujHCUkx8cifFsAu+BUltkNAn0wESm3mpmhJNJmLNLbPd8GzBOM8a+QGwbTTRv0evlilTlwYEuBWS77Bj2fj9dizxVvk6EKlyuj5/ptVkxSVSqj0XhvMRSrKyVmx3pxbjQpRalYyGeGVNwfYSg3RGMLSto1aXFGL3yXAKx7eWXFSm1FcIlDs+XJlTjhjwSOKWLGpZH37BwcMGN82xGXNLP8Ab7FkBPLJvapUhPkdTptJgeSeRWkZPM+QweO0zcmt9ezPnPnvUGTVTl972+xqQbPUnqCeeclFrZ7HkNVrZTm6ZUs6z5KnPsVmw7H+DWBmHNJtbjU5cHNtp8GnHltUMDLtk2SnxFWSMJTktsW3+Dt+L8dLYpzi1fRcCfF+OlNqUlR3YRjhhXwFHE4Y0oRb/gy6zFrJwrDp8km37IqVn8nrVjxumcDFDUa7UbIJ7X2drF6c8vrJ3mwyjH4Z7/0d6RxaeCyamK4XNoz1ZBh9EejpNQzZYLbd20e4815TQ+n9Eo45JTr2Zn876i0fhtI8eFxUlGlR8q12s1/qDyLScpQb9jH71VP835XXef1rhGcnGT6R6L016cx6XHHNngm3XZu9LenMWjhHLlS3Vbvs6nktZjxR+np1vn0vwW0NyT0mPE4OSU/ZIf4bxuXVPfNNK+ExPgfD5tTkWbOnb5PT6jW6Pw2meTI4qSjxZijUpabxGheXNtTS4s+T+vvWOTVylhwZKgm0jN669YZ9dOWPHmax30j59qMss87btF5BZtTkz5NzlzYf1U1T9hEI7YipzadGpUack4uNGOePe3tVlPJL5O36R+jk8njxahJwm6dmtg859LJvSjHlM+i/pjPJp9RBTTjb44PRT9CeNjlfkMeVOD+7av8Acwx1em0nmMUMKjWN8Je5m2WD6f4/LGPlMGeXVHmv1Twxh5/HnTuOfHwdPx2TV+R1OHJigowXwV+rOnxYtLoskU3NKnfJx/o+c6HFjz+O1emmnKMF1+TX6E16wy2vky+EteQ1eOS+3JjdF/p5HC/Nzwap7IRn78GqPrGi0efUQWXIl9H8s0a7WL6D0Wljul8omt1mHPjx6DQXKL7aNmn0OHx+leaa3Tr3Oas/j9B/Q4/rZEpT/IrU4p6jULM1sxS7NO+Wvmp5ZrFiiB5XW6bDofpxlH6cebYHP8pqcenwuLko413XufMPWnqm5TwYJVCNk9deqHOcsenlUeuz5l5DVTz5W93btnbjiz9rOtGq8pmyZ5ScuGYsst89zXLBgtw6GHc6SbPTOozYCMG+F2PxaPUZY3ixSlRr8dghLPGGRVb9z1uhwY9LBfTX3NcGvun0eElhywbUsc4v3tEjJp9nvcmkxZ8cllSuR5XXeD1MJyljpwvo1z5IzeWGOSuVLk04dVONfcYcml1UNzenyOMe5KLpARyNKzesvR6bX8JN8nS0+u65PHRzS45NWHWThbTsD3Wl17XKkdnRa2Mq3M+eaPyMrVs6+l8j1bMj30NTCrUrrm7N0dXjy4VHMo5U+Kl3/hnh9L5CSt7rR1NP5KLgk3TIj1ml1eXCl/Q6hyr/AOTlf/hnT0Xm8En9PVQlp8nvuXH+55LSa1SSpKX8mxaj6kdr2zg+4zX/ALmsmGPa/UjJKcJbov3C38HktJqpYY1otRKDX/ycruL/AIZ09N5iMXGOuxS0+R/CuL/yCu3DL7MassXwzNBxyx3wacX7p9lOLT4JUa3CD6/3OR5r0743yyrWaWE5f96VSX8M3rJT7H45biK8TLwnqLwzf/StU9fpOU9NqHzX4Z8r9QaOel8nllLSZNIpybWOXs/ej9HpWujznr30xh894XLhxQjHWQ+/DP3v4DXNx8D49indqiskcuHPkwZYuM8cnGS+Ggn1QdZ+olG7lyXNNql0CqhylbDTtc8FgkG+n2TJFtpqVE4j+1WyLn/1KLAMGpNV7BxclJ20v5Abl1ihS+QJRbVzfJUrTqYLJha/BxYwcM7g+kdmE1VezMnkMVw+pjXRvlmsGZVJr8iuL/I/nNByaraZ+2/c6xypi7H4J7J/yIx18Bt8m5Wa6cGqv5LTRl0s9y2sfDiRUaMW2fAnInGXBcLUrTGZOiBJHz1yA3yHpsn05bqNAoxjKIMoKPuFG4pTr7ZC8v7glW+gV9pS7GZAgscrkk1SbDzxgptwk2qExi370x+my6f6GXDnwqc3FbJqTVMLCS4KLknJ0iUlw+n0BH97RKpmWC3WuV7Ek7j/AAXP/wBMGFpEtWGYot491Ohc7jTXaH/UrHstqPshMkm+Tn16WNOpwR1Oh/q8UlvhJKaMundO32hulySw5JYm/wDTnwwc+L6OZx9u0eXqOvJymq4CxzM8ZUg2/ts510h6l+S9xmjLkNS5M0Ocim7Bu0QLDIqx0VS5Bh7BuShFyk6SRKpOv1McOBu6fseU1udylJt2a/L636s3t66OTLflyRxQ5bZBs8LpZazVJ1cU+T6f6d8VOSx5Uq9kjzno/wAS90UlSTTbPqXiceHTY47vZewBaLRuOXHjgvvvs7vqnWafwfhVgwajfqsyqaXsYtLrMOjx5dVmgqS+1v3PKPNk8x5OWozz/wBNSs3xxt1jq/hvj9O6efL+6XIGvy7YN2bdXnhDHUekeY8zrLTivc9nP489c/yOd5ZtJ+5ydTmcE0Pz5Kja7OZLHn1GfbCLdvs6RK0eL0/9XqN7jaTOrq8u2P04uorgPSQh47RJzX3yXRztXqN7bSo0QrNK+Ezo+ntFHLmefKv9PHz/AJOZpsc9Rnjjx3ulxwej1+zQ6GGlhSdJtoEjD53WSy55fdfJyJJvkdmluk23ywH0RpSStX2PxoXBdcHS0ssK0zhPGtzdpmK3zCscaVlTlwXlkuaEyZltWR8CySlyCZBEjS5KLiGjIhFRDiZoKEeR+OIvGuToeNwSzZ1GjnWnofSmgbn9SSPa4IbInI8LjeHClR2I5FtPkee70+n4Oc5Px5TZj+6JzTVpclOmefHp1rg5QkbMOURjjuiH9NxGU2N2Kdjoya5Xsc2M3Fo14MlgdPT6txq+jraXVQyRR51SG4csoO0zQ9PHa1aJ7nG02va4kdPT6iORL5KSnvoF9BMENKaAceRj6KAqqRRb6KIiLkqUbRd0S7C0jJFroGM6dM0SSaFyxrtFZThoVNchSvoiIF8rouM2nyW4gNUBpjLcgXATCW0bHJZQEo0wWqHPlC3EAGLknYbVEIAi2grvgqYCdAMarkreVF2qJKIgOMrGLlGZcDYT4RSm0C4u+C07InyEC+C30E1ZW0BUkDQ/YVKPACSpRsNx5KGANriDbHdgyQwVGbLlJAlSJ16P6PCxguKQdP4PLx/mPR17XkW5A4/tYcfu7FT+2Rqstal9pnzcysZif2UBkRoFh6Kye4EZElIoTk7LUvtJPsF8Iw0t012Kmqdlxf3ckkAzE+A5coTj7HR5AW1yOx9AyReKXszQZHsYuivYtdFZDdMZCQuSYUOgq5fd2Fi4oqg4xAY2Iyrmx7X2iZLkEFhNCVxM2NUzVHoH9KkqYGTobmT7QG242FTDK+GPlH7TJGW2RphK4gB+2Q1O4iMjdjMUuKAp9kumXOPuAuQGwZcuU18oUnTCUk+LCV82/Vfw61GhnOKuS5R8K1mJJShLh3TP1X6j8fHV6KcWrtH5s/UDxOo8X5DJarE22nR3+N3n48nyeP8A+ni9X43BLJu9/lMXhi8D+xtpMdijPJ3J8jXpZKHaZ7vx4TtNq1JpS7NqaatHAzKWL7ubRp8fr99RbLKVu1eNTg/4PMeSxyx5OD1dqcb/AAcrymn3QcqRpmvPhxRJRqTRcSxBKNqhWbTtj4NJ8setsijk/wBO/wAjceml8M6SxRfSsfHB9vQGDFKWM149QmqA1OBrowOUscgO3GUNt3yMhLg5mDI5U7GPPJduiUb9y+f+S4SV9swQy27ckNjqI/K/3IOlGfSsKSvg5+PN93ZuhPdQCM+LsRhm8eSr4s3zhuRjz4XfTJVb8c3KFlTVp2ZMOWcHtk+DVvUkmWekZcr2y5ToPFNqnGTRNU1sfAvTSTx8qjI7PjfKZcGRbpNo9PofK4s8FdJng1JNXF3/AAOwanLhacJe4Sx9Li1OClbob9q/YzxOL1Nm0+JJpNL5VjcfrTAv34oWvdMuVix6rInJvmkjk+Y8xh0WGcItOaRxdd6vhkxSWnhtcvz0eO8t5HJlblPI3J/ksiWH+b81PUTlKeRv8HltTqHNumy9Vlc5N3YjHjlN1yzpJPaJiyNSs6OKbzQpr2M2HSOUq5s73iPFZMmSMIY5Tb9kiWrGPxXhtV5DULHjUkm/g+jeL/SrLk08MuSTk5K6R7H9NPRuWDhl1OkkrXHFUfRNV4bU6fDWBSS/Psceu8pj5Ro/02w6eKeSH/J0pekdNpYfbBv+T3OnX0srx6nUYoqu3JG7Jm8DHGlqdfhSa+Uy3ox4HB6bjKCeLAr9+Do6H0+ox3SxqKT+DdqPU3gPHZpRhroTUfijD5D9SvTePDtjFzku/YzKOni8VpMeGWXJFVH3aPD+sfU+k8dCcNK/u6pGL1J+p2HPpcmm0ENsZe9ngtDpdb5ryCll3uDlbbNyIZFa/wBQaxyleyz6D6W9P6bRYlKcKlV2TwHidPoMcV9PmuRvlPIzlJafTRfxwW1U8l5CazPT6ZXzXBv9PeGy58v1c6/PKGem/CPJkWXMvufLs6/mfNaTwuCWNOP1K9jnbdB+X8ho/DaOUt0VJLqz4/6v9VZfIZXjjN7UyesfUGbXzlJZJO30eMlOUpNy7Z0RNTllkbv5Fp0kSdC3JX2MBudsDK0o2Vab7JDFPNNKNtX7ABjxzyyUYx7fwej8Pov6dLK/3LkLxXj9kVKUea90dDPKOHE5NUkJB0l6l1Ok0P0nJ1TR53xOu/qPOwlOXFnH8rrsmbN9HFf3P2Ov6U8JqZaiOeSk33VDB9u8f5rS6Pw+KGLZHIl7dmXzmow+T8JknrJ/dD7ouzg4MWPDpll1M6UV0eP9Seoc2ryS0OilLa30vcl5g0aLyMX5xRw03W117ivHbo+pcuKMdrlP3Z6D9NfRmXLJa3Wtr35VHO9W6T+g9bt4P2t2q+TNg+x+m9Di8f46ObJ9+bb2XPNl1udyzNxwnM9Ly1Os0eOeWUoxqueDpeU1ml0+jdzUFBcmFZPK6yODG2mo4I+74s+W+vfVryKWnwT2wXwV699XvJGWmwZv9JdUz5drdVk1WWUm3tf5OnOIPV6vLqZ/ubTZn2tdsPFFJdlyW50jppi9P+/o9v6O8AvJ4M2dSjF41dP3PN+K0E8s02uD23pxrS5vpxk4RlGnTJtHA87pHo9XjlGFRurO3oV9XFGV+xXm4/1XpzJPj6uny1JtdoT4bLD/AKfBqabXHY0bJQ2y5fArLGLfXBcptyr2L4sA8X2Y3CFbX2q7Ofm8fo1l3y0WHKveLVI6eNRByRtKk7A4Gu8V4rNl/wD7J4I/92OX7Tl6/wBP6jTbs+lz/wBZgSvqpR/k9bl0/NOuTt+h/wChhrsml1cMc/qRcY71as1/5LGfpK+QY87t2trvo14dU00tx6T136Zji8jnnpMCx5NzbhH9svyjxTeXHlcMkXCUe010d+O51HOyyvQabyLi6cjq6TX219x5DFlTuzVi1MlGk6No91o/IyjX32vwdXT+QjNJt8/k+f6TX7Wk2zqabyC+SD6FihHLpHqP6jGprqCfIzDrssMf3JZMf90Z8njNL5BqSayfzbOnh8ncErS/n3CPWaPUxgnk0eonpZv/AOXL7sb/APwdbT+alj2Q12P6afH1IPdH/wDceIx6rHKPPD+Yvg6Wi1mSGOKxztXypU1QHusc8eb78eSOSNfui7RoxSpI8TieP6/1NPkelyP+6Dbg3+V7HZ0nlc2nhevw7o++fB9y/wAog9NjycfyHFu1JNJrr+Tm6PWYNRj+pp8sMsPeUXf+/wAG7T5E+HJID5F+svpteP8AJR85p4bNLq+MyS4jk/8A38Hz5cOmfpfz/j9N5nxGo8Zqkp4ssa6/bL2kfnDzWgz+J8rqPHamLjkwTcXu4tezJv66ck2vZASaTpsKD6RThG5Src10jUaSTnwsdJBbYpK3yVic1FuUVFfFluSbuKssFyf28MXKfCj2w3bjbVAxb3JxS/kqVMW/fdVH8jXFyg7qmJ+5ye90MhK+PY0ljFKUMGX6clUZe5m1GKMZ/Uxt7WdDXYFkx3XKMOCDyYpY3aaOkc7CYyGcidrhOpWq+RsZWzpHOwWOW1myOTclUUYn2O0+VJ0aRsiMhK3tExa7sJOpcADljtkCasi3wTVWZoqViBkZRWmeN3y9yBir7Lja4dNEKlRQj7clKS6K237tfwVJBBxv5FZXtkmldDVC8W9NWvYGr7CwaalBSrn+QbW4KO1JpWVRKqWy7fwyrSCXKCxHLdwWugdvN0SdtcI52NQM7u17G5zx6nRW1/qx7MSVrlh6WX0s3a2vs5dRqBhwq+C2HrYqE90V9sujOps89n66QxcBqX5FQbbphuNsliw2D5NGKLbumKxQNmKDrgyqoxOX5rXKKeKL59zoeQ1C0+Bv39jyWsyvJkcpctkqwnPk7dnW9N+OeXLHLJcyZyNJglqdQopWk+T6N6a8X9OEZzjS4oI9N4XxkcGCFe6PQaTSym0lbSVujL4bHLLqMeG1tfydHznkF4XDLDh2vNli0r7RPdxL+PO+oNZPVataPC6hHhpDtHp8emw0+2vczeLwSnJ6nUfvbvlGvVanFHDJSXPsevxz8cr1tc3ymq2Y2k1+Dy+pyynJts2eU1TlNq7ONq82yLpq2dZGKza7NUqjwdP07ppPG9RkdJKuTkaDTz1eqSlyrO9nyf02H6MeEkajLN5TUOTcb64Oa5Wmvdh6me52x3htLLV6qK2/6a5cijsensEdJpZ63LG2+IWYfJ6mWfK3Ljk6HmdUoxjhg0oR4Rws83KdmW4oOCsCCvkdihbBDMULHJbSRjtKyPgw6wuXMmLky21fYD7IsA+y0U+yUiNDCjFgwiNMi4jIxAxj0lRiqZghuPU+m9Gk/qyi/wDY4HjMDyZVF9Ht/GYvp4lE8vn8mR6PD49rpYEoxHRkJj+0KMj5vXt9LmY2RkjXo47pHMjNnS8dlW5WZadbBDahyJhcZQD2pfAZIyQrkLDKqsvJ2B0ZWNUci92OjJNHPTd3ZpxStEVouuUzVpc0oy7McaL3NdBXo9PqozXLVmhNNWjzOLUTi00b9Prmqt/4Nyq67KF6fLHKrtX/ACOceCqAjJVMgFFN0GBIjKJ2XYBLoC3AXOLXsx0XZbVoozrjtMqaT6GyVIV7sgW1RcQ6sHlMBkS2rQKdkb4KBkhclQzdXZUqkAl9AMe4i5R5FAIYugaBb5IGtWhck0+Ck38ksQHCT9x8ZJrtGZclqTTopWhuuURSFQye1hBDU1XZTF20TcBT7BLkyLoCiBAyAqgZBAyJ16P6bQcSJJ9EPN4/8x3vtVVIVnsfIGSUo9msQrDP2Y2fTM7W2Q1SuIi0JF2QpfuYUM0rBkFPsp9ECX2ElaKlEKD9gJGPI2HYMe7CAN9AdMOKtFTiaDsbsYlYnDLijTDlFiAlHgkVTGNUUEDLgZjdxFz6LxypANYuYx/tEz4YFxfI/G7FY0OguQDkriLi6TQ7tCpKmAnJH3Lxy/JeX9orH2GoZO/gPGSXKVAxdAOn0Jug7tC5dhKqTJjkVLoC6YP40v747XymfPf1M9LY/I6HLOOJbkrR7/FIrWYYajC4SSdr3G2frNmzK/Hms0mTx2tlgyx27X78DY7ZRPqv6rejFljLVYcVZF3SPkOJ5MGWWLImpRdcnv8AF39o+f5fHeKrWaZSi+Dh5Yy0+W4p0eo4nDk5nkdOtraqzrZrjReN1P1MaUmas+KOTG+jiaWUsWVRujt4ZOUEa5SuD5HTLG20vcwnotfhU4Pg4OoxuEmmq5NOdLjzJDoOhMQt5pG3Ca4O4nOwZPybMcwLnHcc3U4Pu6Z1Cp41L2Cxy8MJRXuTVXGFo3/RE6nFcOESq4mXUZbpNpF4NRKMlbfYWfDNT6FfTd0rshrpYtYk1bR09BrIz44PO49PkbXZrwRniny2DXqYSbiVJbuzmaPWVSlZ0YzU0pLsAZ40/Yy545ou4W18G1v2Ap99oDmuWedRlFo2/TcNL+Rqnhi/uiL1moxvG1AYa4y1WXBndyajZ1tNrMWaPEuTiauNu2ZYZp4p2nVENetli3x/D+Dla/R/S+6DYvSeceOlKN0VrfLrOmtqSNMVgyZ5wtJmXJllO7dklunke33NOHQ5MlWmXRjhjc+EuzseK8TkzyioQbb/AAFptBtmk0e99B4o49VBf0/1H8tEtR5qfhpaGUZ6zDLHB/3NVZ1/D+ptB4af+hp4ZZccyV0fWvI/0Ot8d/T6rRKX21Tijwmt9L6Fahy02kxYk37Lsz9p6QvL+q/mJRUdNiUFHrajDq/X/q/W3tnkUX8WdzTen6x0sSr/AOyjRh8DKc1GONv/AAN5Hhs+u9Saue/Jnyr+bB/oPOamf362aX/3M+o4fTLhheScEl+UFofDPLm2RhGvmifaD5jD03qsnM9TlnL37H4fSUZySlLNK+1Z9f8A/wBntHp4OWeaTr2M+i8LPU5/9GLeNdOvYfcfONP6O0mOmtNbu7m7PReM8V/TR24o44fwj2us0Gl0Gnue2c37e4jxniJZcrz5E4xfSZL0OJm8XqvpqW+41yx/hfF44y+o4Kdcts9rp/Hw1OD6MYqlw2eT9beU0np3Sz0+OS+q1zyJ+jP6g9Q6bxmma09RmlXZ8l9ReoNRrdRKUsrf+TL57zeo12WTlN8vo4cnKXLtm5MDsmeWRcvszSfJN3BT5RoDLkVNUrGN1bL0uHLqMm1K1ZMKHS4JZ5x23yeo8V4hYYKcqbGeJ8dDBjTlFbjZqs0dPibui4yvPlx6eDk0lSPMeX8jPVZPo4X2/Ynktdk1GT6WKT5dHV9M+ncmWazZk227qgpHpv0/kzZY5MvL7XB9I8Rj03jNNKU6gkuW/kvS6bS+N0ayZIxi1G6Z4X1N5zN5LWf0mkk4Rbrj3IN3qzyuq10lp9FimoSdbkuGeh/Tz0FqMmNa/XYk32tyNv6X+jNRKENXrUpRTtKXue+8557Q+I0uTT4HFZFFpJezOd6HJ815/SeE0T0eGMZZGqVcUcH054Cfm/I/13kY1BPcmw/Tvp7W+d1r1usi/oxd/d7o9l5jV6TxuieHG444wXfyZ0K8lrNN4/RqONqGKC5a9z5B629VZNZmlp9Llksa4bT7L9c+rpavfp9NNqH4Z4HJmnKTnJ22dJP/AGkrN5PJky5XcmxGOCo17E3b5AywUV9qsqlNV0bPE6aWo1CVcGaX7ark6XpnI4a2N9dGh6fS6VYcaSSXAzBN4tVik/mh88qeJKkZdT/bT5sDq4MCyy8po5NbXD6kfzwec8JKaeTDfCk+KPSY39PzmjnF3HUYtsvizzTxvR+d1OB0mpvpmLR12RK3QMW5ct+wSZUHckuGMjNbeWrEpkirsmtQTy3L5fwej9OeLWCC8trvsxQ5inw2xXpnwX1cUvJa1bdNj55VWcH156tlJvS4GseGP2xSYy0L9a+qFqc2WcdkUnUeOTwXkNRj1TeR0pt80ZdVqMmom25N8gY1b5Z24/GKiT4HR3JJrkfgwwbW7o6niNFhyyk27rpHT7M45EZ81K0PxZJJ8NnppaPTyjTwwkv4FS8RoMj+6GWP5hKh9on1crBrHF/ubOnpdfa7ugZ+n8OSEv6fWThXUckbs5ObT6vRZHGcJUvddF+0LHp8GuV3GX+GdPS+SVK3T/4PDYNZNcOMlXyb9Nr/ALFbLrNfQNN5BOCtpfwdHSavNHInps+z5aVp/wAxPA6XWyriR1tJ5HbFJya/gI9nCemeb62ZS0eb/wDnYLp/zE7Gk8tqcENufFHVYl3n0/Lr8xPEafyKnH93t3fJ0tHqnGSyYrhJc7our/x7ge/0ut0+phGekzwyJrlJU1/KPDfrF6fWv0ePzukxpanBGtQkv3wXv/yMx+QxZcu7JH6Wa/8A1sXD/wAo7Gm8rqJYMmLLgw+Q07TUpYnU6a5tfxQNx8Hgmq+5O+UMiq59zoeq9BDx3mc0NI3LTSm5YrVNJ+zMEWmrQdYCUU222/4CjFpcFuv8kjvb5pRCqTai1JlVae1BrYndNsuN9sBUnXDasLH0ipq30WujcqUylJU2qo52qxyxZlkhdPho6EGgNRDdFv8AybjNc7UYW47n7mS9skkbo5N27HPh/DMmaG2aOnNc6Lc2iQbUioNdWW+zq51uwzUojFGX+DHppbeHwjdHmHYBY927aDJPFk5gn/kptp8Pn5HNPJDf2xAqUt026aXwUVJvcSm+ii4tdEdWr6B9twUab+7r3AKotNRsCTp0MzSxW/p2lXuK22rsCL+S7JFIi4fJKDnscVXDQUX9ot8vgKLSfIBW/hlxfDTVEdNVZU5wckoxr8kqwPyDTb+BkugTnY1KfFrNg2vuK4MXEZUx8f8ATknffsVqYxa3I49ct80CkrNGKN8mWCbdex0NPH7VZwrpD8MOOh2+EI3JpL+SKK+nfscfzOrUF9KDMxWHy2qebM0n9q6OLmcpS2Rdt/BqzPdFt3YzwmklqM+9q1fBKO16V8ZzBtbm+z6T4/AowjDb0uDJ6L8ZD6NOMYyr3O7PBHA+Xyhg6njFp9FjerzZFGMY8flnmdblzeV8pLUS5TfHxQjzeuyanPDTYdzgvZG3QxWHAvtpnbjj+ufV/h+aUcWNQft8HnvL6tW1GR0PJ6nbCTZ5XV5nLI23weiOdLyTXMpP/c5mqayzUYv3L12o2xaUkO8FpHnzrLNPajrGb7dXxWnw6TSPPNre1SOdq8+9vn3NnksiS+lFqkcfNJp/yEVL7pUuW+Eeo0mKPi/FxtJ5csbdexzfTuhjlyPVZleKH/kLy2qU8jUJPaukFYtZmeSX3O2hK5Kk9ztEj2YqwcFya8KqmKwxTZqhFUHTmfqSlxyLk012HmpKjNKRhtJd8FSK3E7MgUnYSXKLLDQgkCglyZoPEaMC3MTjSo6fiMH1c0U1wc+mnZ8HpGlGUonpcSUaMugwRhFcGzafN8/f2r6Ph5yGRkMgJiNieWvUfFL5NGKTVNcGOLZoxMg7njs0nFWzqRcZRXRw9C3wdXFL7VyGKZkhfQmcTRCSZcoKSCssYjocFSg4oHerow00KXHYW77TNu9w4ztBT4yCjJ3wKixidFNbNJqZQfJ19Nqd8abX+556Lt9mvBOUaZYO6uVZDJptTuW1s0p2rRoEVLoifPJU2muwIuQZrkuJbVgVF0HuTQDVFJ0BclYDiHdlqmAqqKaGuJTQCZcdFWG0gJRvoAW7KTpk2tMt0wLtFSVlPgH6jugJJUgKG8SXYEk/gUAyn2W0yEEi6CdNAkTpgXVckhPktyTVAuPuhCnqSfZK+BCk0MjP8lRGnfQNsaqfuX9NAAmvkspxopOgLYORBrkkkydT8T+piYcgIcByaPP4/wDL0X3RS/aJi/uGdx4M8m4yLUFmr2Bxy9i1TAjam/glDJfIO4N/tRnySpho3hkceAMbb6D3fICpcMFcSsOSuRHGkAStoOCvsGA2CEBRTTCnC1YSXwE+jaM8ftkasPKXwZ8iQzBLigjXJcASXASdxJXyAmSfwD7jmhUlTAdDlC8qLwSd0MyRTTCl4X8jrozJ7XyPT3JUAyDGSimhMLTHXwEJyR44M3UuTXkTM2Re4WDX7SmVjfsHIAo/tBkmCnQSfAQt8IXLtjpKxc48BYrHI0Rkq5MceJUPg7RNKz+W0OPW6eUZQUj4h+pHoWeKeTV6TFXu0kfeoujPrtBh1mKUJwTtfBvnu8XYx3453Mr8g5JZNNP6WVOMo8ci881kja54Punrb9OcOq35cOOMJ9p0fH/O+nNT4bO46inH2kj2+Lyzt8/y+Hrh5XVRlBqfK5Oj4/PvxpXyZPIyjt4pg+Ll93DO8cXanBSj/Jx/J6f3SO1F/av4E6nHGUerNxix5TK3B0wFI2eU0zjK0jnJ06Gs40QybZXZr02W+2czcaMGSuxpXVUr6G2YseRfJqi2WIMk4px6LiWVYx5NOpPpCv6OKldG+iUn2TBmhgS9kLz4kr4NySoVli37DByp5Ppy7Ol43UqdJyRz9ZhfPAvRyljyIL/HpUr5Lj00+hGkyb49j2EBPCpmbLpnVdm5cIjpxsmDzuuxSi+mczMnb4PTeQxKSbSOHnx06oKwdJl4YuUkvyFkik2Xo2vrR+EVMeg8foMX0YzmlZsUMMHSpA6aaenghzxRlGyGGaSGKWeN043yfZf060XhpaaChOCyv/uPicIyhK0+jpeN8rqdLlUsWecGvyY6MfpDW+FwSikkpqu0cjL4rBhy2sSd/J4v0r+oepxbMWtbyRXufRtB5fxfncMXgaU/5OKY5csWOtqxR474NWmx6fDBzajaNOt0WTTwcnB7fk5uLHly5fuTUF3+SaCm5a/K4Y4bIfgZqNPj8fp97VP5DWsxaSD+nVoTiebyWXdnb+kuaZRlwY8vkcsdzksaf+51tZrcPjMCxYIJyqlRj8prsWkxrT6VLe/gLxfi8uVrPrJXfNMJStNo8utyrPnf29pM36qL2RxYuFXLXsN1eXGorDhcYx6b+DxXrn1hg8XpXpdPJSyL+5MslqNXqz1bp/BaJ4cOS87Xsz4V6r9S6vyWpnlz5HJt9WZ/UPms+s1M8mTLKTbfueezrJNbpXyd+ZgZDVSnk59zXCdqrOUo7XdjsWWSZ0wbZLkptoBZG1Zp0WnyarNGMYtr+C4K02CeontSdWem8Z47HgUW/wB1DtDoXggv9Ll/g6kdJqWtsMMpSa44IjBqs+PDHumkeY8pr8mqyLBjb5dcHqcnpjy2uyU4/TV+7O14P9O8sH9eU8cqduzF7g8v6X9PSyZISnFybdu0fQoQ0XiNF9TJttKya6Wm8JpZQm4xaXZ888/5fVeZ1i0um3/Tbrgm6yv1L5/VeV1stJo4y2t19p670D6KjH6er10XJp39yGfp56KUJQ1WrgnfNyPaeovMaTxOlWk0iTytVS9mYtUrzPqnH4bA9DpEvqJUtpxfT/itV5jWPX61yactzT6ZXg/T+o8hqHrtcpRg/u5PQazyGDx+llCMljxwXfyFdTyPkNJotIse5YccY1w6s+OeufVmbWzeLDkcY/hges/VOXWSeLDkaj+GeHlKeWe6crNST2LyZHNtyuxUg5oTOV9GxblSpC5yd9gSmFgwzzTVWQe79Kem9B5r03qpYsKlr8a3RkpPkw+M9O6nBkyZs0ZY1jfwdD0Tn1Pgp/1ClcWuYnS9T+p46nC4wxxx7v3UuyZdRz1L7dq9vcDLG18A6ae7GpdqSs2aPTT1WXZGLd/8F1TMk8r0Ok1EKvDm2v8ACZg9UQWk8+sso39VJ/yV6g1+PQ4ZaPBNTk5W6+RnqpT1HjfHa7JFRnsSl8kDYShNRkuA5RSXZl0jUsMXfA6U3KVewFOXNWeg9M+I+u3q9X9mmh7v3K9M+Cetl/V5qhpYO5t/Aj1x6pwYcD0uhrHhjxSIA9fer0sH9DppxxYMa2xUeLPk2t1M9TmlKUm1+QtfqcmtzucpPsRGNOjcgkV+B+ngnOnxbBxxtnU8boXmnFuLUVy2NHf8V6bzZfGLW48KyY26/k5+lh/R+V+lzGLtNP2Z6zw2qy4vEZ9JgbWyskffrsxfqDDFm/oPL6VVHPjTlUa+5dknVMKdLgtcCdPNZMMZN8tWGa1B73F2hU0pt743YTLgrT/BdQzRPHjjL/SxfcqalHs5Os8XjyZXLCvpW74Vo6iRFJJ0xphnivSWXXeOnl0ernnz41uljUapHFeTNo8zw6hOMouj3H6e+Q1eg9RYf6WH1d/2zhXDj+Rv6neM8X/1Kbw/TjCbcpRX9jfYnk/UvLx2l16a4l7HV0Xkmkoyb/k8Zr92g1X04ZfqY/aSH6XyD4O0usY+iaXXY8qW6d0/g3YtWpZE8Te5dNS2tf5PB6TXbuE2mdbRa9xat9FTMdv1Vp/+peIlHNCD1GNboZKqVfk+eXU3F9o9/g8kskdrUZxfaZ5r1T47Fh1P9Xg+2GR218DG+a49prj/AHBdrl9BL8FtezDSotNdFJO+/wDAS44RTXuBH2C6T5ZdSbsGaUXaTlL3LEqcqX4GxaaaSsSrb54ChKMG65N6YxeQxuElljF98i9RCOTHHLH4tnSzw+rBrq0YcWOUHLHKSrpHTnpz6jnpXK1why+OwdTjljyOlxYMHUuWdZXKnRbRs0+S41ZhuP5GYZ0+eCo3h41NZElVfFicck1ww2ndxfJQ/LicuYtWZ+Y2jVgTa7M+XiQgpt7ewI/yXbKT/BRGWnXBOC9oEKlyW06JHrkAoJuPHsA++yY5OE6XKYcoRckwJHlcBSg1UlyiYXFZEm+y8jTdR6JVgLZaIQzQFP3dmnE1PE01YgPHLa+Gc7PxqAhB7+nR0MEeEgMcU6tD4LYt3svc8/UdYXr9Q9NgabXPR5TW53km25WdHy+pllbV3XRwsza/k5WNrw/UzZljhzfZ7/0j4uN41KNWec9M+PeTJGW3lvk+n+A0qxShGGJyarmjNWOvoNB/T6jG3LbD3F+pNZpIKSwuppV2bvMrJg0f13Goo8hjhLyGs3f230b442sd1p8PpXOX9Tkbcpex0tVKOHE1YcsH9LjiuOuEji+X1lXFyVnrkcdc7y2slOTinwcLV5dsXya9Tkc1KRxtZkcpbVyakZtDgjLValRcW42eom8Oj0MYY63tcmXwmlWPCs+VJUrM3kdV9TK2q76NoTqcrk7bE6XFPVaiGHGuZOr+AMuXulbPQ+nsMdDo3rdRFOc4/Yn7AO1mTHotLHS4mltVSfyzz+aW7I/yafIZ3lzSbdr2M+RQqLh3XKFUuvYZjjzyDGL3GjFGzDUg8caVjk6iVGNIqcknSZiu0BmlaES5DysXZBVETpl3ZErZFglyFSIlyFQVaXAzHECA2JihmGCc6PUeC0dKMtrOH4vC55Y8We10GNY8cVVM8vn8mR38PH2rZiSjXBo2p+4iPI6B859GT8C017BWvkNRvsCUHu6MVseOX4NOJc8GXHwbtHHdIg6egh9ppySlFcFaWKUUPcE+wB02VtcmqM2IUVHpBRZBpdSVGfJjqVhxkE+VYC6VUDFNPrgL3LfRloUWGnwZ25IuE23RBtwq2a4JbTJgvg14+TUGnTRd8I6GJUuTNpV0a6+DShfZQT4AfLAYmqLAQVr5AqRQfADQEJdEfBQBWTvsFuiJgVKNgyVDUuOQZRtgKatASVKxslSAfICd/NMjpsmSHNoFJrsC1afAd8A2iNWuCCn2Cy0mnyXw0AL6BLkigIEnwCQA6vkpquSrDjTVMQqoToZvEtOyJ0VGhu0DKJUZElIJVU10yb67ZNy+QZpEvons0uXJUik23R5/H/l6OvY4V0BnilyXFU7DzJSgbRniUy4c8B7OOjIpK48GbUJqzTG4ti80U0yfwKwS4CyN9isP2zafuOyJbeA0vG7Vl1ZWHppkup0AcVQyD55LSTVlpcmkMgwnygYr5G7eCoROPAOJ1KmPceBMlTsDZBragn0JwyTVD64AFi5xbGMrgBUXtkhyd9CZKnYzG02AOWNckwyXVhZU2hMLjJWBqumHCSa7FXaLi+aAbLozZTQnxQnIvkBMXTDc18i2qKFaE5Ow4O1yKGwaokQQMgm0CykJnxyVik0w5x4FK1IyrTG2rY6Eq9jPCX2oOL/JoOz4oZsbUknaPkn6ven3qdBlnjhUoq1R9cxv7aOV6j8etbpJwcU7VF56+t1jvn7TH408loskJOLTVC/G7YZVFs+k/qD6V1Gh1c8sMbeNtvhdHzzVafZNZIJpr2Po89zqbHy++PpcdiKTimnwVNKjHo9XHaozdM1/UhLpnSVzrJrNPHJF8Hm9fpZY8j2xZ66aTXBj1GnjkturNMV5OKa7Q2DNut0uz9qM2PH7NAMxyZqx5vyZIJ/AyMGaZdCGRPpjUYcNrtmqMxAz3ZRVlrkohLLolILCNRBSi1Rljp3Z0GkU4/glAab7GlZvi7jZh2texqxP7UAzkGeRRQaaoxauT5oCZsqaaOTrZw/Fk1OeUb5OflySnLuwpOebcmkuAtM9skybbYSjRKrvaDPGUFGzp4ppxqzzXj8myX3M7GnzWrT4IjY+7M+oTatOqNGOSkuWXPHa4VmapWh1bjLZO0/Y9B4fzWs8fljk0+aap3SZ5jVYq++K5Q7xurUnskuUYwfbPTP6hx1jxaXyUk49X8HsdX5PQZ9Mv6ScJNrhI/OUJuP3R4fszs+C9Qavx2WM98mk+m+yXhH2DBo1OX1s9r8MZqtWseJYtMvu64OH4b1x43XYoYtU44p9NtHe/wCpeDjjWTHrMM5d0Zyxmr8VosKyLPqXc27pnX1WOWTG571DFFXZxsHkvHZ5Syz1EFGC4SZ4f9QvXmTFhlotBP7OrQkSq9e+rMWl34NJJ7l20z4153zGTU555JZZSbfTYrzXlcuoyzc8jcmzgZckpts9HE/GWmeZ5ZbpPk0Y5xlDbJGHDGcmkjpaPSylJXZpWTLgyOf+nFuz0Xpj0nqPK6iEJzlFSfdGzxPi4tqUoXyfRfTmox+NwpQ08d3zXKMddYhXj/0l0ilD/Wllye9rg9Lo/wBM9LoZwyP6UZNcqxOb1L5Gb/0riv4MmbzOtzSTy62UX+ZUcreh3P8ApPhtLmjgyNNrtvo36DF4CEJ/XjByX7TwGfynj8Wdy1euhKXdqds5+t9XeLxzahKc6/uJ9eqbHr/UPntOpf0+hwwS6uuThy8pn0WKWbNqJQj3t3Hk9Z62xpv6GmjKT92uTiajW+U89qFjhGSjJ80qRvnmz2jX5vzGr875F6fDGUot0fQP069HLDGOr1cFdXUivQfpPTePjj1HkJRUmk0meg9Uecw6TSvTeOjKWSX2ppcIu3+AvUvm8OgwvSaOaeTql7HJ9M+Fy6/J/wBQ8i5UndML0p4KWec/I+Rd82r9zueS8jg02Ju4wxQ4rom1T/KeU0+lwKG5wxQXa4s+Q+tfU39Tnni00mofyT1x6mnrMksOGT+ndWmeKnJzm5Stm5Pz9FZZzyNuV2Crj7llSaNKrJOQltoLK2nTBjF5JbYK2VFRg8kkkmet9P8Ai1ixrNljy+UmV6Z8HJ1nz/7M9BrJ49PibdcLhCQc7V5Fixtvr8HAlhz6/VcWoJ9m3Jkya3UShC1D3Ox43RbVHHij9z7DKvH6LPPbgxRlJxXYfnPJ4/E6V6HSy355KpyXt+B3l/LYvHad6TS5l9eX7mv/AAL9J+lsutzf9Q12T7N1rc+zOtE+lfAS1WT/AKj5JPauUpe4/wBXZVqn9DDGoQpRSOx6k1UsDWlwtKMVS2s4EU5S3T5Y0DoNNOOnjBuqVnb8F4qWtbz53s02N238geH0MtXNybcNPD98n0xXq/1Lihp147QRWPDDhV22Bp9S+rceDSy0Hj0oYYcOvc+UeS1mbV6ibc21Z0cuV5G3K25dmNaRb3JLs1IMeODS6LcXY/Lj2OhcuqLRt8LpHqMv3L7V7nqsOPHhhtjFHF9MSXMHSb6O5kTT4INngMuzyUMEl9ma4N/Fjs+lzan0frtHuUsmg1D2r3Uf/wCGc/E9maGT/tkmv9z0Ognjh6k1WGMU8HlNPuXxur/9xKPHeEnLJpfuduLcTe+DmaOM9J5XUaWSae50v8nSp3yICSslP5or24KbaALdzQ3TYMmp1GPBghKeWbpJIXjjKU1CCub6R7rwvj8Pprxa815FNavJB/Sg/wC38/8AKM3pKd9DRejfTs5Z2p+Uyx7/AOxHxz1L6hz6jNlgpuTk+7Nfrr1LqPJaucp5ZSbfNM8dbnPe3Z05kZaYZZuCWSTbHYcklJJGaFM6Hj9NLNNUjcuDZpZZbVOrO7oozWP732cTU4NRo1HKk3G+Tu6PLHNpoZI+6NSmNeByU1tkl+WdHLpp6vAsP1IZG1wclmnSZNkk75S7ZdMcPU6eenzTxZOJRYum18nS8p/qZHkSbb7s5jbRZVW+ym+CTbUeEKufui6Duqt0Tm3yClG7aTCu31RYBca7fJFx1TJOUIzvt/BIuTXSV+xYGwe7gza+O3749odjqLtvkPIlkjVGoxXKyZFmX7eV2ZGvu6NmWEtPqblxBgamEFLdFWmdY50uMkX2LtDIc9HWOdatPLijRH+TDjltkbU7SceShuKc4ySvgmpi5K12DGSsdH7otP3IMlFxQWWGxlRZoFx8Fq+SrIpX1/kC2nRW13TCfXAuUpASca5T5CxybQCbfYWLh8hEmub9y8M1KLS5YbS7EpqM6j79ho4nATravhlKJkDSskqrhhSXAEiYutWmy1jcXyzP5TWSjh2xTplJbabFayTyYfp0uOjl1w1K4efO4ybvsvxWmya3UxfcU+TNnhOWZ4q+5uj6J6C9Oxnp/r5LSi+PyebqY6Su76M8BiyYlOS2UrtnrnjhoMi+i1TXJnw5cWh0kcK5X8dGH1Fq1j0W+E1vkuEYxbReqvNf1WGHj9M1tS5/LFeK0q02CMpRqTVsweG0rmo6jMrfZ09TqfsrcuF0enjnI5dXSvKauk230uDyWsy/VzSk26NvmNU29qfLOJny7U22dIwTrc+yLjH3F+M0jz5lKa4uzJNzz56jyrPSYILSaJWlvaOiFa7KsWP6UJcJHGc6m26Zo1GVyk9z5YnDhlmzKEU25CDd4XRvXare4bcWP7pP2NvmtYpS+jj4jHhJGmcYeN8asEKWSfM/wcHUScpNt22KBbbdsi7BthY07slbh0Ij8UeLAxq0Oiqic7W5ElKhTduwsnN0Kvrky2rJ2A+UVKyJ8ckEiHHsFdjYpBpaTotItNEj2YtBpUhuKLlJAY1bOj4zBvyLjizn1can66/hdK4pSao9DiVdmPQ41CCRvikfO8vf2r3+Hx5DIOjRidmWJowtHF6j4hKn2gVyMildHMWsV9I3aHDJO2uAdNic3Hg7Wl0629ABi46HRbCeJx9iunyBZe0qy+SC0FFroFJlxTTtoAmiqLtMj4RkU48Ejj5siY3Gm2DT8MeDXhgxOCJuwQ/BYNGmVI0p8CoRqNoJPnk00PsFqi0y5LgKW+eiK0HRKApMsp8ETQEkDH3DVMkq9gKJSIQCJ/JaplEugLlFUKcKY1OyNAIfHsU0mhkoi5JpAKmueEDylyMI0mgAVNFVTJJNe3BIu+AC2pxsCURipIiabAR+CUNnBdoX0KKotWQshV2SrKoKPBYgW2iWg20DQF0BJ0W3RTp9k69Mz2fH7gVxLkrG2W3Z5+P8vRfZtKrI2qokeY8C7qXJtCU9uRofF2hOqS3qSLxvgyoptJ8gSaoLJzEUrboBe177SNCSa5LjDiwkuCYFxjzQGWNTTH0kwMqtWhgZif20HHsVhGpGoGR7HLoREfBoojToXkhcehzXAMugEYXUqNcZWYupGrE+ALkVaCl0AwBmVjlUuAmgOpAaHTQmcWmmGpdFzSceAJDlcEfD5FRm4yoOTvkBkZWSSbti0wlL2CwrIqFN8j8lCGuQqch4nwC+ioOmQaOSUSLtFlAyjaEyjyaGuBc4sBceOB+KmhHT5HYWEp8OGFNKSafRUUwnwEeX9VeDxa/TThKF8Oj8/wDrb05m8ZrZrY1C3R+os0VJPmzyPrD07h8ppZ7oLdXdGuPJ1x1/8Y8njncflDX4smKW+Kf5F6fPn3cxZ7b1Z6dzeN1uTHOLcLdHnMsYYlxFH0Oep1Nj5nfF4uUOPK3Hka2muDLCSk+DRGPFnWOdI1WFSs5OoxShLhnddPszZsSl7FZrkwVdjkrCyYdrKiWC1Gg4stJMvaVFphxYFNLkpSAa5ETsXYcGICfBG6Kn1wCrYqiUm+BkJcpClwwlJX2WI0prky6uLcJUaMb+SsyUoNUB5zUx5oytV2dPV4akYcsOQlJ/gqTpBSVIVJjBaySi00dDQan2bOb3wh2G40TFj0enySVSfRuU90bRxNHnpJN8HTjJOKlB2jOLDcsU4O/c5MJPDraa4NGfVyUnChWmxPJlc5rkmK6H9XDHSbo2YprLFNP+KOL5aCjiUk+jnYfKT07VSde5ZB6/7orumYNdn1mON4s81/kTofLYs8UrSf59zdl25IJuqLkZscn/AKx5HEnH+pnG/wAmHXeTyTg9+Ryl+S/MZccHJRabOHkm5ypXyJzGavLkeSdt8sbptPLKw9JpZTpuLO743Rw33NUjSMum0ElFNJ18nofGabQ4sX1NRk5XUaO34jBp/oqKwfUdfBJ+n8Wq1K/+GyRf80jNsRmj6j8do8O3Dpv9Re76M2f1frssNun0i/8AuS4PV+P9H6SMty0atdufJ1sXpRSgtmPFFfCSRm2D5vHXeptdxhU0n8cDH4Hz+oSlqc+1/mTs+nYfT2l02VSyZ4xv9yiujqQ0nicWNf8AxE8lfKon3/8Ai4+TaH0bLKk9Rqcj+dsejo4fRelVP6OTIvmT7PosNTooZfp4MCnb7OxKWm0+glnnijBxVq/cx96mPm2m9I6eMLjpIQ+N0Tu+H9Ga5xWTT4IyUXf2uKr/AHZ19DqtV5zULHCKhji/ZHrJ6zF4jRLBje7LJVx7sfcx5nH4jdkUNVlcZJVtTOlj9M6KOF5tRLbGKtL3L8XpsssmTXa+4Lc5JNmLzvl5KMsuTJswR/b+RumM/lc+PS6aUt6hpsa4Xuz5H6z9SvVaiWLFOsfKpM1+u/U0tRN48Wb7OmujwGXKs2VytM1AeTKsjttsG0BFNMk1Jdo6A96BkmLtjcUHPhclC44p5ZpRTbPUenfCxh/q5o8/DC8H4if258sKR6ZRx6fH9SclSAjnDTadt1GKPMa7U5vI53jhcYX2N8jny67NLHCTWNPs2+N0b2xx4obpt8MCeP0coqOLCvv92w/O+Vx+J0v9Nh2z1E1UpJ9E8x5PF4vE8GBqernxKX/b/Aj0t6fy+RyPyXk03hTun7kFek/T+TVTflPJNrEnabX7j0eu8ruj/S4tqxQ4ilxYvy+u/wBNabTPbjiqjH2o42PHKWTdJNnOjTnlvndJX8G3wfjJa/K5NOGnxu5zfuTw3jJeQ1CxuX0cEeZTY31b57TaLTPxnjqjiiqk122TKE+sPPafTYH43xv2Y4qm17nzvUZZ5MjbbbG6rUSy5JSk222Z6u/k3IJG2+RkZKLtgdC8k6TNgszjlltiuWN8j4bV6PDiz6nHLHDKrg7TTX+DFByc1V8n2TwXi8XqH0Tp9H5OP0smH/0pN8tEtHynwkZ486nG3G+T0re7lI9N5Dw3ifC+Knjex5q4kjysZ7laVUNBZb2dHRjqMmDRaDyMMilLT59j/CfRg02HLqsqw4o3J/PS/IPn9bg8fop+NxS+tkzNPJKPUGvgUT1nhyaT1Ks8V9mWpX/KLXPPvXJs9Wwyar0743X5FWSMNsvn8HP0OVZNLGXu+yBqaXbLrdSvi/YCXMlHh/J670T4DDncvJ+TmseDEt0Iv+5ktyDf6T8Jg8Xpf+veZxtx23hxOufz/wCDwf6j+rc+u1M4LI1HlKKfSOj+o3rHNqpSwqSjjxfbCMXxR8r1WfJq87ySb5Zrmb+pYHI55p7pN8hwSSoLbwi4q5JI6IPHC2es9FShpfIY8upwrJhX7k1Zx/F6CWoadUrPSQx/RwqMeKXNEvpXqNZ4jQeVes0ulbwaqON5IRn1KP4PE+Fk8WfNpZ9wPX/12OL8N5SLUZQf9PqP4fV/7nm/V2ll4r1ROUVWPLJNP2aatf8Ak58bPY1PlhRdfyDFqcYyvtWSqZ1lQU4KcXZytTjcJ9UjqqS6sz6zCskLT5RqDnSX2i5huTSaYM32ygIvnhB8U23x8AW31x8hQpqrs2BTSdxX+QUny5S5GNJFfal1ZYBiPxVQqScnd0XhVN82aKDX4Flx/lGT6f8AofTcvuR1HTjTOXrccsOb6kX9p05rnWGUWm0Nx8dhTjuhvS75E0zrzXKnDsMmnTfAhSIps2y6Ua3DFaqjNhyOSsYp2CG5fvhaQqKVjsclVMVlTjLoRameMopST4AxN/ATk5JJlR4poqGqSinFr2Am1RfEtzn+72KTu/gAOSK7DaVAJOwDTri+SnG7tIG/vV9DMm27T4YBYq202rRbft8GZTljy7u0bfp5HjWbY9j4slWFp2DJOrQS6YKUm6Aikqqcv4Ey5fDH58dJJ8MS3xwZsNTxfjY5tdGb+7dKv4Pq3jVh02jxYsCVVTPm3g9StLr4b+Iy4Z9Aho8mXEsmmk5Q27uPY83l5uuvN/GnyOZYsDyS21+TzWN5vIa/ltQj2M8pqZTxx08ZbmnydPxGj/p9OpS/dLlmOeE6rfBY8eBRiqSRx/K6mONSUXyzdrc8Y42mzzHkMzyZHydpyz/GfPmubkzk6/OpvanTs0eQybYp2Y/GYf6rWxWRSeO+aOsjDpen9GpSefIqivdjfJ6hZJuMXwuEdbzMvG6bTLDoXkS2q93yebyS3N0VSZtqTkd/05o4Ysc9dqE6X7F+Tl+J0ctdr4Y3xBcyZ2/MaqMEtLhrZBVx7hMc/Xan6udylfPZiy1OVpUkFlSu7FxaV88EtbkCktw/ElQqKTlwacUXRzta55MxRQc3xSJHhC5Mw6BlKrFWXJ8lXS5QUL7Badh3fJFRBILgYuiox4L96RKq4jEnV+wMYsbCLrkzQzBFt9HofEaaoptcnN8Tp3kyW+j02mxfTikkebz9ZHo8PG1owfa+TVid9mWMWPxNx7PnvoRqoKHHYGJ32NSvozWoZGRr00HKRiiuTreNwtvkwrp6HAkujo4UoicCUY1Q6IZ01xvoTkxvuh0Wi0r7Csb47JuNU4Ra4RmyYmuiEFB8jPYzK4vkbCdhR8ItUyn0XFGQWz4HYo8AQVs0QSQD8EeUdLTwVGHT17G7HJKJqQOSAlwWpFuNxK0GM18hqSa7Eyi4lqyqcQCwkyCS6AfAx9ASQokZFp2AvcuPYgZFWW1RItIkmmALJQMy49AR/awlJNdlT56F8oBtcATjwRZKRblu5CRnnGgFaXI+SFyQVSdoCS54L2lNUBV8UyRr5JxZH+Ao/eipRQMZMJtsM0G1/BQxdFNACiF0SgKLsogEaTAoK2VZnv0GRVECXJdHDn07X2KDpA5OeiInvRpGfK7RMT5oblihC4mZxT6tC1GnY6PKByKlZoFjaoKhWKXI4sANPsultdlvokaumAuHEhy5QqUalfsNh1YgOPPAyHDFw/cMiA6rQDQcWqKYGXKqdjdM7KyRtMXhbjOmBraBkuAk00VLoAGLfdjLVlSV9AC2/YuMrKoG6YVc1Ur+QrVAydoqEr4AItOmU2T3CJICmxrRSVILC64BqpWw5cMCZKp2Nqg/czwlyPiypREkrRdEpgjPONMLG6f4CyfIEXyCteJ2gpJicTpj00yxC5x4M+dLa0+mjRlntXJzddnVOmKPG/qB4PDr9NOcYrdt+D4F6m8bl0WecJRaqz9L6mf1U4y5TPAeuPTkdXhyZI4+a4Ovi804/K8/n8f3/XwrTyqVM6OOnHgV5zxubQaiScWkhGlzPby+j383f187qZf1py8dCFO+xuSSkuDLkddG5WRzin7CJ4q6G4sm7hhSRUrLFMMKcfgB8FRcn9otui3KwJNAXvoKM18iJMkZUBq3FqfyZvqfyXvAOcndIPGm2gI8joKlYinxfBd3wxcXyHZWWbUYlK+DlamG2dUdyVVZz9dhcraRYOPkXNC9ls0zxPdyiRxe6KE48XI2OOuxkYNAZZJKvcYBlkceh+m108b7MGWTFym/kmGvSYdVpszvKkma8eTSwW5TTTPGrLNPtkebI/72Pqa7PnvIRnH6eJ9WcHc5dlzbfbtspIsiaPFOUHcZNGteR1Sjt+q2jEiN0LA6LyZ8tXbZ29B4fhTm7Zg8HCMtRul7M9NPNxtgqZmqDHo4xSSXRv8AG6eH1vu6Oelqr3Kf+DRp9TkjKsqpp9oxaY954XHjjFbUuD1kPI6PT6SN4ISyJfB8x0PlcuDmDtfB3PHeVw5J3n44MVMegx63U6rO1F7Md+xo1muyYY7ccm3RzdDnWXI/ptbTU3FT2yqTRkK+rklzkfP5FZZTy5Fjx8t/A3Uv604whH8cHZ8fptL47T/1Go/c1xYQjQYYaLTvNnpP2Relwaz1Bq1iuUcMfz7AYsOp81rFtTjp0+Pg7spY/E6Z49NJfUkq4IN2TNovA6D+n0kYy1DVccsz+O08sOGXk/KS3SXMIP2M/j9A4Sj5LXZd0nyo9ifPeTvHv1DUcUf2r5M/XQj1B5uefHLNKX08Eeo/J8t9aeqZ5k8OKW2C4oP1p6keaUseJ7YK0kj5zq9W9TqKk+GduOfxGfyeuyajK23xYGlyOPuN1OkShvhyjLBPqPZ0/MHSx5UqYWbJvXCE6LR6zPJbMMmj1viPQ3ltbgjnn9LDifvORNweUxYsmTIq6PS+nvHb5rJPG6X4PVeO9D+J0q367yal+IHZlPwOh0n0NNheSX/dJk+0HNwRnmmsWGDmkuoowee8b5PKo/UxZMGP2b9zvx9Qw0mnjHS4MUH7yStnH1Xktd5HPtlOUnfCvgfa6MGj0Di4wirky/L+Sh4zDLHgmnqWqtPob5nyeDxOj+ljanqpdu/2nN9MeCz+X1b1utclhi9zbXZQ70r4XJ5LVLX+SVYbt37no/NeUx4l/SaVOGKCqKXuF5TXafTYI6XTx+1KlXByFp1li8s8lvuiBeGLnPdN8v5N3jdBPyGpjhx2of3T6SX8g+M0ObW6lYcP/p9ym+kb/UnnNJ4bx/8A03RKO9qp5F2TAn1N5bDoNJLx3j42o8Skj57qsuTLKUpStth5fIZZZcktzak+fyZd1tv5NYBafbKumFJqhciiTnQibb/yFNTk/tPSeiPTs/LatZM8JfRjy/yS2QdL0D6XjqJ/1/kIv6MeYRf9zPqGmwY4aWer1G3DpscXsj0X4rxWnx6FS2yhpsC/u6bPC/qD6o/q8i8foLjCPDSXBy+4856q8lk8l5OeDSylLHuq/hF6XFP6MMSW99X7i9BgWOO2K35MndHT1epw+C0zcnGesmrSu9huUB5XX4/CaB6fG1LV5o/e1/Yvj/wYvS3h3q2/I67jFB2k+5CvTficvmNXLXa5yWGLcpN/3c9Hd8lqousGBbMUVSiijN57Uy1lYYLbij9sYro5+kwPBCmzTW3k63pzwmXymsWXImtLialkl7UMStPo/wAJDWZP67Xp49Jj+63xuMnrH1RCeWej0SWPTwW2KizV679TY46ZeM8dthgxrb9vufNpzlkySk75ZcTXL8rly6jVttyabBjBRS+2uDqww45SbkFqdElBTi00zX/wcprgLS080YvpsmRbZNUVilsmpV/AV7nRYIQ0sdi4a7GTVx2fgy+E1f1tHHj7ork1Sk3K0gHeN/19Hq/GtO8kN0PxJD/VDXm/Q+j8lDGlqNJJYctPnhKmZNNmWn1mLM00oy5r4fDOzp9PDDrvMeF+2WPU4lm069rqzKvNeJzPLpIt9rs1Slycfw+SeHU5MElXL4Os3y38molFFkyPhoFPkjavn3NajnavG+0uBcU6po7Gk8dqPI5JwwQW3GrlJukjjZt2LNLHJ24urNSwVkSTbBhyuOhj+5cgz4jSNwVJWueSkuOEEnwkU+OzUFcLtlxfwTiSBba6osSmwfPIGsxqcAdyTtu/4HRqUeTUqWOXGcY3ilwIyLb0btXgx/UU6quxGqhFrfFnTmuXUZ4r8l7PyDTXYad9HWVzMw5HF0+jZB2YFxLk1YZNukaRot2mhq++KbV0+RSfFB4pbZ93xVBozVwwfUTwKXXJmm64Q+bnB7oNc9mduTk2+3+CwqJu0ROkyFdp0EEr7Jb+CotpcsK/kAavsvHTT56Llt6sFR2u0wH59JKOGGa41LrkmDVTjjeFSbXx7C8mSUqS4XwLiqkmSjRBW25P/BE0p2RNPldAurphYLPPchWGoy+7phOl7gtxaCJOtzin+Ue+9M+ejp/A5Yd5tuxL8Hz6S5tPmzb4rI1q8cJyahJ0+TPU1ZXrvC6T+ozfWypJJ3R39TPGoVFpUgdHGOLTwSjGqtNHK8vqIwUtrpmfqaxeVztzcUzh6me1NyH5tQ5TbbOZr8rppFnJrHqMks0tsOeTu+MxLSaX6rSU2ujneF0cpZVklG13fwdTyGeDhsj0uikYNZPe7bt/yZE3LIow/dLgmok79zqentHFKWuzJbUqhfuyq24Hj8foNkP/AFprlnJyZZSm3J22O8jqd7k+nfsYlK1bJVNjJN/d0C1cuERdWFjdvgzasg8UK5Zoj+AEn2HF8HN0i5OhM3yFkfIp9mW0KdssgA9cFpcl1zYSRBaaSLh+5lNMKCoyDT5o0YYOUlQmMbaOp4zT7pxb6MdXCe8dbw+BRim17HYgkZtNCMIJI0wPneXra+j4eMhkYsakBEZE4V6IZj4HQlQqIadEqxs0sVOao9Bo8Siujz2hltnbO/o9VFJKRmLXQx8DYzQrHkhJcMNU+iIbBhiIppjYyAOibU1yWlfRaTsBGTDa4QiUHBnQUbBnii0RWKEvkdHkrJia6QMLXBkbMULHKCSE4ZUh8ZXwaF45uDNENRfuZZKwOUwOks1K7HYs6fFnLjLjllqclzZVdSWRMuMk+zmQyyvsYs7XuTVdGStcETSMuHU26bHqVrhouqanZdC4N2Mv5AFxKpoZwRrgALImSSopOggu2FFKgE0EnwAVKgXFEVloBcotPgBycR7qhWRcgVGbZJrkCqJusCmqZTqg+0C4uwFyVdA/yOa4FTi7CxSfJdi5WkFF/agg1JdEcmgX+CJ/IBrnkjTRItUFu55AU+CByjYLTQE4B2kdojbRm+iezYOwtrBxoZZx4/eXa+wAbqkGLnFpmkH2uRbhzYxPgpgFCqAzcxDiDk/awFYX9xoT4M0OJD48iKOrRVNBRXBTAXJ80Ox8xoRL9w/D0AcU7D9ikWAUHyG+UKXYyL4KAk0uxLX3WhmXjsBc9EDoy4LuwYK0G+EAv3C9gJPkm7gC2wGrZUmSLAKrQH7ZDOkBPsCOVlxYtphY2A6yp2kRIufKAVLsFhyAoVqBjakaMbtCK5G4XxRIlOsuLt0DVIpfusqCyr7REXUjS1cREo1MBkHXYUsiS7FZpxjE52bVPc0mTcGrVZ6XZzcs3NsOc3NGeTpkv6EZVUrF58UM+Jxas0ZVcbERe2XHRMSvCerPSeLWRm/pqz5L530/qvGaiTjCUoI/S2aEcseV2eb9ReI02fBLfjjZ6PF5rx7efy+Gdfr87vJTafDQnLNPpnqfVPgfoZ5vDDg8ll0+WEqcT389zqbHz+ubzQxyNS7NmKW5GfHpZzabiaVDYueDc1ijaTFzhwHuRTaZsZMkJLoTJ0+To0muUZ8mGLdoIyWmyy54ZKXQO2SYBcFxVsGmHDsB2OI9KoisbG2qoCLsNdABJgQrJHcuC2ybuOBCsOo0vujM8Thdo7KcZcMz6jGpJrg1EcjK3Rjyt2bdTFRm0Yp/JQmbEz+Rkk3IGapciJSldkstyXSBNIvsiIiyCFNWWQDZ4nIoZ0memw1KaaPH45OM00ej8fn3YlTdpGL7bjttppVxQOXGnG0DpJxnC7/3NKXCRiwYJSyYXvXS7Nmm1Kyq1ImbEpQdrhnJk56PMmr2N8mB63QeTz6SnCVr4PQeK8lj1uZLNOMGeH02WGSNqXBohOcWnFtV8BH1Hx30NPm+rayfkuUcnlvIwx5JxhhUueTwHjvL6jBmUsjlKD9j1vjPMaPLblkWJ/n2M2VHsfK6vS+K8fHTaTbLI+LQnxGhxRxf1/kMrdcpN9nI0mv8SsyzZ9Xim11bFeU9Q+Nnka/qccoRXEIsn06Rs8x5fdknlyT+ngh+xfJ819Y+qJ6mUoxnthHhC/VvqP8AqN2OE6xrpJnzzX6+WfJtT4OvHK1Xktdlz5W1J17mGO67sd9K10P0um3NJqzbJmhlKS2OLaZ2/F+GxZJrNKP+B3g/C6jPJOGFtfL4PU4PFQw4k9RqsOBL2c+QMmDFiwY6hFL+DTHV5Y41GGR0va2ZtT5Dwmkk1LUTzte0eEZsvqnTwW3QaLHu+XyxedHWh/V6hLbjlJe728FPSOEm9RlxYUlb3TOHPy3qLWxrBHLGMvZfagcfp3y2p3S1OpULfSubY+sHR1PkPC4HWfUvI/iC4MWT1PgxY5Q8bptsmqU3y7O74T9Ov6iMcn056iT/AHKXCO3n9K6Lw2OMpS0EJ/3Qgt0l/uM5R4n054HV+Z1j1uuuONcvc6s9b5HXQwaeOg0GP7Kp7UdrDq/AabTRWbLLPL3gmkjH5HzumhFf9N0OHBT7atnP7fuYrzcdBq5v6s9Pl/zFjvG6LUa/P9DDFv2lL2idBeT8l5bKtJj7lw9q4SD875LB6d0D0Wha+q1eTIu7+DSEeovLaXwvj34/RV9Rr753zfufOtdqZ6jM55JW2V5HWT1OeU5yblJ3Zmim32aUS2q+EVxZclSYuwGNRSv3E5ZNSSSsrLPjhnb9IeDy+W1atNY7tyfwS1DfSfpvUeU1Sm01gg02/wAH2/014vxnjNHHJNwWPGra95HP9P8AicemxrBijtwwX3T+Tzv6g+pI4f8A+n6LtWm0crdqfov1I9axyzl43xMdmJ+0TwWHDs5lcsku/wCS8MGms2XnI/c6OJ4vG4Fr9VHdOX/pwfv+S5D9SWWHhtH/AFGVKepmv9NP+05Pg/G5vOeReo1W6WNu5SfX8A6XBrfUPlW5t/Tu5P2ij1GTVYfHab+j0aSilTa92GjNbq8Wlxf0WmgoY48Wvc5OVNtS92Ke7JP6knXJo0WlzeQ1MMGnTk37+yNQaPA+L1PmNasOGP8Apr/1JvqK92dj1n5vS+H8Vj8H4eTqK/1cif7mTzGuw+m/GS8fo8i+rkjWWUXz/B8312onnyuUm2a1CNRlnlyuUm7f5B6XJEl/kp3Y1FqVMt5WltugHx2Z8knKX2yX5Gjt+A8FDzS1FZtuTFDdCCXMmc2HitTLXPTvDNSUqaa5s9x+kHp/X6rzGLXQcoYMTuTrv8H0f1P4bxvj9X/1qWFfU+OlY+w+Q4/FarxGpjh1EXFZI2rNlVyB6r8zLXeUhOqipewt5U1d+xZ0GZNs1XukbfIeUhgh4jyEklnwS+nL/wCqP/8ADFePw446fN5HVtR02GN89zfwjyvlddqvN+TWHDi2Rcqx44riKGq7frTTrR+bhrsK24s/3qvdMPG1KKad2rN/qTRxh6V0Ojz5Vl1eFW2uaXwcnw8nLRRTXKtciK1NUlY3R6bPrM0cOCO+b4SXt+RSUssligm5ydRivc72Z6f0142UnOEtfmjW33xr/wDJRm89rsfgfHPQ6ea+rJf600+38HhNNr1n1LjJ8tmf1B5GeXI9zcrfZxMOVwzKdtO/Y1IlezT4BnygNFk+tp1JdtDXH7TpEKUpe0eEHLlfkFwf/dwXS/JoA010Tb+SPsu0+CxKkUqtIOGVRaTAe6L54VFXB/DZYhmaO9O/c57i1PY/c6MGmZtdibalGuDfNxmsOqhKDSFwtPk1zvLi5XKMj4dHbmuVhj56GaedPkVFotOujow6O7iyJ82Iwy3KrHRDUOjLdES09z7Dg6fAeXGmrsQIb4sqLfJNvaCtLsqIyJNvotNNMilwBeeP3JxoG+CkuS/dL5Ai5pLsq3uSZbSj93uXHnkBizOUnFxSXtQM1bBnCUYqdcBQakhgBkCmiKEu6JgAODpp2C488lrguJr2fgPLPLolinP7o8IzeRz/AFJtN8I87o80sGZSi2k+zoSz7ouTIF67KscG9qdHMwrJrNTHHH9r7G63M8r2I6fgdJhx4nlyuUZJcfkDW4rRaT6MX2uWcnPk+6o8/wAj/I57tKV8nOhKWbLHFBNuTIrb47Ty12rWPbUFzKR0vKaiOPGtNhqMIccBpQ8XoFHFP/Vmrnx0cXU5vqtytuyBc5OT55RdOuAcaGdErUXBPodig+wMcXuNcY8Wc66RHxEpcIrLJKkDuuJltWR8im+QpX0wCAk+Cm+SIlcig4NrvoL8lJWFXFGa0tchRoGKG41/5M0aNNDdJHo/G4dkYtpdHK8Zh3NOvc9BhhUVR5PN3Z+PR4eNutGOI+KoVj4obF2eK9PfBRY6IEYhxRGzoUXTKxoZRmrB4+DRjyyVcszxGxTMDfi1U4+7N2m1r6kzjKVFxk4u7A9Rh1EZKrHxbatHnNPqGmmdbSam0rfuB0sba7G7kIxyUlwXbTCNMf2lWLjP2YYDFBNcgvBw6SLxu3RqxxuPIwYHBxChJmyWFSETwuN0TFDGXJGwHw6LsCNsOLbBSsOuOA0hUnwRXZbXBAtTafA/FqtgnaSWNNckV1cGphkSSdM0KV+5wsUZQfDOjp8zaSd2alSt6ZE/kGDuIRRHTAkgyUAl8MOLLlHgU7TAemXYmMvZhKXIDGvcG0WnaoqUbVgBNbuhbi4jVxwVJWAqy7RUk7BdoBloCVMpXRLrsAZx4FtNDW7BcbFFLoqrLqik+SCNtBRmmSVNAONANTCST7FRkNgk/cQDKIMkNlFlSgTr0f1MaaCokOS1yceP8u19pQqY6xUmzaKiy6Bj3QZBFwU1ZZdAZ5xqdodBWkDkjw2XifAU6KLaJHoKuAM2RfAendui8lWKx2pgbV0VZIftKYF2HB2LfRMcqdMCanoVikroflrn+DJypcAbIOi3JUJhLgNAVJc2V0FIFgC0VHsJi26aA0cNIpoGEuArEATXArdTGzkuhMuyVYfCVoalxyZsfaNUf2l/gW6QuXDGzVMTJ2wRaVh4+JARfAcVzZIHPlA1yXFqiSaSsqGX9pl1eRRXAGfUbeEzFqMspp8k0TLnc06MU73WMg2m7Kkr5MewePmKQE4u2TG6dDJpKNto0hHSaZlzyjDltA+Q1iw8R7PO+Q8jOdpSrkGOzl8hjxK3O/4OB5jyP1brp/k5ufPkk+XwIk937rLhjl+QxfX3bu2eb1Xi8e9ukeuywts52tw2pNHq8XeTHl8njlrx+twQwY6iuThZ5t5Oej1vkdM5J8dHmPI6aUJt0evnvXi74+tZHOiPLFe4rJasyz3bqs1rDpQzJ9OxnZg08tqNUJ2jUqUxpNcsW4JhbiF0B9NArGk7HLkukUBFUHROCwKXYRToFv8AIC82TaZMurcbaY3VvhnI1M3uaoI0y8lO+xsNduXLOLJO+bDhF12WRK36jLGTZnfICsm6i5U0E0lyInLmhmafAj3NQDXJdFkCKRZCARE7JRaIJHh2atFqZ48iSZlsl07RLGnqdLqKqS5R19PmhlitrR47x+scMlSbo9DpWpQU8LX5Mq6s3SMeuwrJidhwy/8AcBqs+OOF/en/AAYsGDxmoccrwurT4Oxh1GOT2bkpfDPPaKO/WPIuOQvJTlizbk6/gg9Nu+ei5zexqLf8nmtJ5mcHsyNNf8nW0eux5lanHn2NYVn8hPV4qcMkq+DnT1uWH3Sk79zu6twlilKTpHkvMaiKm4Y2nyWIryGveS4x/wAswYY7plYYPJPbHk62i0MrTcS+mR+P0ks0kqdHReLJoMsZrFvSOp4jTfTx24rk7Oh0ej1WR49TkljS5TSJqVxcGu815OP0tLi+lBcd7Ri9P+RzSX9VrEvxH7me48b/APs54vA5f0q1Oau5yOf5Hy8M+Zzw4MeClS2RH2qEeA/TyWog87x/Vgv/AJmee2K/wdReI8V4/PHHkz6ZyXf0Ycf7s5b81rnieJZ57Pj2MmTJkyRc5f7k2q9etd6e0abx6WeeXzkaMOp9T5Jx2afSYMEL/sVM8zuttf8Akl1+1kwdiXqDyLh9OGonGLfKRhy582WTnknKV989mfHFJ22HLLapJFAylxy6/LQ/Q4c2qyrBhjKTk+/gPDjyazPDT4MW6TXt7HpM89J6Z8dcpRnq5r7v/pJovVanR+mfFPDjUXqZR++fuv4PlHn/ADr1OXIpvc3J8l+rvUObV5ppzbcnyeRk55Jtt82an/1l2cORZPu4HxdHN0jcVyzfjnGUeHY1ocpN8C5tLj3ZcnzSNHivGZfIaqEP2xb5l8II1+mfCajy2uhCEX9Pd90q4SPsvh/C6HQYYwwpwUFy3xbo5Xh1oPA+KjhwS3Tf7n8jMnqT62CWH/TwQS5klbZmxn9X6y9SrQ6R6LQye9qmkuT51ihkyTeq1DcskndM7nnNdos8FHT4ryp85Pkx6LTx2vWax/TwYuVf9z+EZkXU02LFhxvyGte3DD9kX/czh5Z6z1D5bZHc8d1GuoIPyer1fqHyCwY1/pRdQjHhI9BpMePwmkemxSTzSjc5f+wjQ4Tx+J0n9JpauqlNdtnNTc5OUy5uWR73/Jai29sFcnwkjWJq8EMufNHBghvnJ0keq1WbT+l/E/SU4z8hnjcpJfs/BfilpfTfj3q9XGL1uSP+mv8At/k+f+ofKZNfrcmac9zly2Any+tyarK55J7pPtnOTfuW22Sgqn+Ck67LtJcmbUZPaKZEo8j3qSjydz9PfTGo9QeYWFYpfTgt2RvpI5fgPG6jyWux6fTwlKcpJM/S/wCnfpDF4Tx8XjVznFPNL8k+yNXgvHabw/jYaTBiUIQjy/dnhP1k9Q4Fof6HC0qVto9l+pfn9F4Tx88eGajla69z886/V6jzXkpZMkm8V8iTRm8Zpsmry/1Oab2p8L5PQ6HRz1M5tRSw4+cmSXCSE6PTyybcOJUkuZL+1fIr1B5KOXF/0PxuZRgl/qTutzNYOZ6o8vk12daPSxlDT43tgl/c/mjten/GY/EaL+tzJy1mWP2bv7fyZvS/gnpa8j5BJuP7It23+Tfrc0tRklOTfPS+BFhWebzylGbbT/HYMI48UNmKNV7IYo0lyuToeC0Ud78hr3s02F2k/wC9/BoO8djh4fTryuspZXF/Qxy+fk8L5/y+fWayeSc223b5Oj6z89PX6qdfZFOopdJHkpXJ2ywDq4vK91f8mWWKUbtG2m1Vjl9N49s1Z0lKHwuvePMsU39r6Z6NyUla9zx2pxvHP7Lq7R3/ABGqWXEoyb3JcmkdCSsF9hNPu1Qqald8GgTr5Bb54SJFL/JGmVKjp/uVk2r2jX8FBJ8Gog4cFy5iLsYnao0MuSX08lNKmY8kFCTfydDVYlOC+TJt3we7v4OnLn1GaMl8MKKvoBxcewsbOscsNxycZGyMlxV8mE14GuEaDQ4zuNMpOLdFxcE/cLCpuUXwuyVfL+BuRxkrVC10IlVSRE0y6vgpRqyi6/JIuu+ykuSwI05cEVL7W2v4JdMppyd+wDZW4KG60hMW4T56Dv3QGVcWA1y+C1OV8vgHG1KJJul7hNX72yWgY2yN0A2NONlzy1icZOhUXXDGbVLG18kRXjsMtRqE0m0vc6+tyrHFY17DvG4sej0Ck5Jykjj67M55pW759gQvPJze1Ha8Loo6XT/1uaKUn+1Psy+D8d/V6h5cjUMWNbm5e5q8tq/qLbDiEeIkWMHktVLNmk2zEpNcfIyf38ugNvwS1c/T4xdIYoNgYm3wacaaRjqukgcaaY6TdES457KbuzDpIXLl0U2XL5Fckqik+QfchaIqJBpe5S56DiuKGkRcBAvug1F0YqpHs06aO6SVe4nHHk6/i8N1Jo5d9ZF5m3HT8di2QVpcnTglSMmJKPtwacb3dHze+71X0eOfrD4RTHQQrHwOgzm7GJjoJULihseCVscKQ1RsVEarRAcEmNjEXj4GwdmQNMtjlGyOAAYlS5NOHI4tcsWopBRIOzoMzlXJ0o80cLQzakv5O1gdxKG7fgltET5CqwhmB20bcfCMeKJog67Kp6fJGlJUwbJuKEZ8XdGeUWjoKn2DPGmZGBNoZjnbpl5cdMHZXKIGfkpgWybg0IgKZdgHChkHTsSnRdgdPDktI0J2jn6aXsboPgsBO7Lsqynz0AfsKnENOi5coDNzYSZc1yD7AMUhikttGaNrtjIyAJ9lWSk2Ta/YCrTZUo8WW007KbAX0U1YbV9A1XAAPgifAbXAtp2KLdMqi10SiAHaI5cBNAbWBTv2DxyaAaoKr6GDVjmpRr3KkvcypuI+OW1TLfSf1MdhxAxchN30efj/AC732sqceLLTCfMTWIz9MNcg5KQMJcgMLTsrtFroAZ9AY+xj5F1UuxVjTB2g/YTiY5chCM7oDE02N1EbXAnC6kFa4EkSHRcugKTRGrBumXfAFy/axUakrDdvgSm1koBnToOEgZLiyQfLAOfQCYx8oU3TAtsFoIjChhdjUuOxS4Yy7QgVnTSsGHKQ2atciY8SJQ3GqNMHaFxSpBx7L/EBm5YqI7JH3EpUAcUHXAMCTmorkC5SUUZdRn7SYGqzpxe1mFTcnyzNobObk+WRcoFR4LSaJIJKJVWg5L7QNyj2XEKmtr3GXX62OPFVl6/UxhBpM8/qs0skmm+LC4z+Q1Uss20zmZG5dm3NBdmKfDocrCckREnRpyGbKqVmiglTM2WCkmvkKUqZTdqzcc7I5et0yd8HE8hoY5ItPs9Pn+72OfmxK6aPT4+sjzeXx68DrtHLFN8cHMyQ5Z7/AF2hjlg3XJ5zX+NlG2oneXXk78d5eetpo04pUuxepwzjNpqqAhJrhmo5te+uQXmadAXcexc77so2Y52grMePKlxY5Sv3NyhryJOqZcZJsyZ8qhzZgz66SlwwO25R6sFRt9nAhr571ydHTa1NLcEP1UOGcrUY3vZ2d8JxtGTUY+W6NRmuROBFwaMkPuFySSNAEKyzpEnOmKdtlZDK2VQTTJQA0SiyAVRaIQCEIQCNFJNsJKxuGPPI1pWLHI6/jtU9PVsx8JUkJyTaMWXR6aOrxZltbSZnyaWUv2ytWebWomncW0a9P5LNjd7n/BMXXpNHpo4o21TOV5zJBcJ8in5rK49HM1GeWae6XY+ppU5tyDw6rLhknCTQurAfZvEtdDN5fUZMX05SdGbS4cmqzqNWr5YmEdzPR+nccIrc0ifkGvxXicOJKUlbOi9NDG7XuZMmpcsn04cL5CeLM3ayyMpjp4c0YpRZpUk/uhI40Jzi9uRX+UOx5XHpujOJjp05O3ZUrMePVSum+DTHNjfbQQ2Kah+Q4yns2bnQUaULq1+Cbo7aS5CFNfdwE8Uox3Si0HCPNtEzZZZJbWxqkyk10O0enzarUwwYo3KT4JgwyyNKKbb6VHsvHY9F6c8atRqEpaqfPP8AaBSjpPTHjnlySjLWNf7Hyv1b6hy6nPNube41et/UWTV6qct6d/k8PqJyzT3SLIQ/A455t5OWxmXSbfujVGPG5RdxOvoXLLjprkoy4ceSb2Qi22dnx/g9RJb8ktq+DoeI0EMWH6mSK3N2mdRRbf2p89UTAnx/jtDGN5oOUjoRyYtO0sGKEKXFIbi0Grlge3GsfH7pujPlXi9Fzr9bHJP3hie5lML1GrzSdOb2/wDuBj0+pzyrFjnK/f2Muo9SaHFKUdB45SlXEsnP/Bk/rfUfklsx3DG+6+1ER15aLHpJfU12qwwiuXBSuT/2OT5nyebzWshpNJjf0Y/bCMff8sdj9OZHFT1utin3thbf+53fT2k0fjs0pafF9Rvpz7RMXAaDSYPA6HZOO7WzVuX/AGHPy/Uz5N8m2m+zra6WmbnPPOU8snbMObMnBJRSj+EJEIbfEI9HqvCeO03ivHS8p5JR+tJXihL/AMi/TnicODSS8z5SG3FHnFF/3M8x6r89l1uqmk2odKPskEY/U/l8vkdXLJKfD6S9kcN232R8uyBRcUBVt8kTp8gZJUuBRWWSS+QvGaDN5DWRwYoOTk/YDBhy6jNHFCMpSk6SR9m/Tf0lj8dpo6vU47zyVq10Zo7P6fekdP4XTYcs8aeoly2z6F6k85pfC+AlNbcbUOPlv8nMz5cWh0EtVnaikuLPiH6ieq9T5jWf0WHLJ49zSSfsTNRxfVnndd6m8zJ5MkpY91N+yRWLBs2YcEW5Pjj3B0+njgx7Maub7Nmt1EPC6JznT1c19i/7TXMwJ855DF4rx/8AQ6aSeqn/AOrJey+Dl+mfEy1eT+s1kWtPF9v3YjxGgz+X17yZr23c5M9RqssIYo6PBxihxS9zRiZMsZycccmoLhL8AznDZ+3lcCUkuX37IPSaeWt1KwY+W/3P/tXyMVp8Boo6/XSnqpbNLiVyl7P8Gb1p52ORPS6ao6eHEIr3/Jr9R+SweO8f/wBM0bVL90v+5ngNblnlm5S7M4M2ebnkcpNik+aLldlRizcQVtLgpyl8kbp0U+VZqA9NOC1OOeRblF8p9H0GPpfH5Tx8PJ+Eli+pX+rgT5X8HiPEePnq8yik9r7fwe20GSfjYRhppyi482nRrUriZ1LDleHJFxnHhp+wpzV8pmvzOWGbWyyuX3y5l/Ji7ZqIJ/grcynaKNi905T/AHUqoKvyL/gJP2NQFaokZc2VKkuWDGSNQaK3KjBkxyhnbiuDZGbKzx4s1ErBqsbSujPC0aZSck1K7XsZ5qSkdJXKwdlwm07TFK2GkkdIzWzHLclfY2KvhmXTTS4ZpjL8FIbFRUNtAS4VE3U02FOmrQSl9hLrn2AuglJUWCPmLoBPmvgOMmlT6srIk3ceABt2Hu4qiLao2ym02ESNe5clFLuwZdFxcXjdrkIHG9kr9mMuxU30kMx/kESNKQclHauSpR4sqN3XBADUt3DG4++egWmuSLsK1vNk+iouXCFaHFPU6xY4qr9wJN7LXsdvxuLBpdH/AFKknlnz/BKYd5DUPT4VpoNKl9zXucHLklKXfA3WZ3lyylzyZ+yKpXdDIr5KS5TGJWzNrUNxQ5NEeKFY0PXETFrrIjfNg8clO2Lm2jLSTfwLstO0yKl2QVHkOn8FPvhBR596FaWuOwoy/BGie/RkEluYyq4Ah2Nhy7M0O0uNzmuD0GgxqEEnVmDxeC1uaOxixVR4/N3/AB6fDx/TopUMxqmBFP4GxR5Lj2YbFjIPkXFDIoy204HfY9K+jJDg045MzVPjBFkhKw0kyNCihkFQEWMiZDYv8BJ2Uo8ESaAKiflFkgm3QGrRJ71wd7TRbijlaCCVNo7GH7UgUbg0XHgvc2Mhj3cgFjqrDChCol7SgYyp8jFyKceSJtc2QaE6L3Izxm3Kg74GgpKMheSHAcWW6YGSUWCzVKKFThwApEbClFgtckFouwVL2CGtNGCaTOhjl9py8f7kb8UvtKNDJFgbuCk/ewGvsJPgTGfsw9wFyjYEo0GmSXKAWuQZcMPr2F5H7gFCVjYy4oyJ8jY38gaGk1Yqa5LjLjkuTTAS20RO1yHJC2mBU7AthSboAAirIgqFA2U2XJNMB/wQHVkqil/IbplAPkGS+A2qAnwTr0G4WHQnTuzSuTh4/wDLtfYXwXF8FSBjKnTOiBzLsTC9xqmk1Ylxp3ZkMjyi0qQOOVewy7XQA0BNDGuAJK0BMTt0OViMXEhyYUU3cTJ+3Ia/Yy51TtCjVjdIYuRGGVxHRAHJ0ApeweToWuwGR7E51snfdjFKkVl++H5QFRluiS6YvE/uoa0AcWU4+5UOxlWgBii5ItKiSAU1yHD4BZeN8gXNCJqmapIVljwAWN/bQxcMzYnzRpiuACfKEzVM0Ktpn1M1FNpgLnkUInP1Opbk0ugdTqOaMc237nO9KYp7uw4Lky4pfcaoOwU6LVUHHlCk18DYM3Eq5rj+DjeU1f020rOxlvY3+DzPmOZE6qRhz6qeSzNbu2Rd8kk6M60k3aMeaNvg1XYGRKixGOasyZ06o3zVGbNGzcNc3KmndA45cU0acsV8GTLa6KzVZVXsIyxTX5HN37gvk681mscopqvkz6jSxnFppG6cEgf5NzuxzvEvt5DzHibtwieZ1Wkljm/taPqGXDGcao4/kPFQnuqHLR247328fk8WenhVGlyBkfFHY8l4zJhlag6OTni4tpqv8HeVwzGSbqVodhzJqmxUot806MWWUo5Pts0N+ppxuzk6n99GpZZyjTB+jvdUWFYIpt8WaMf1IU+ToYtJCMbYxaeLNX9ZL0uaUauzfHJGcejL9CvYiezoRF6mKStHNzzabVGnNnbdWYc87bRoKbt2QFOmXZYlW2VZV2RBFsiJRaQFIjLaoiVgVREhiiOxYuU30AmEOOwo/uCyuKboWpckVockomXLK3RMk30J5ZROi0UWhiLRbaKSJRBdlf7k96GQg2ui60rG0mdnwuVW4nKliaimN0eR4siZi0ehwNR1W2S/hnVhTVHEjP6mKOWPa7OppMynFU+a5Ip7x2+UZs0ZY5uULr4N0XwVkhGV2iLjHikssVKK590HKHvYjLH+myuSva+x8MkckFKLMan1PwZ8mJVutGrT6uM58qmYUr6YSTTtUis/V6TT+Oz6rCsuPJhin8zon/SZ4pbs2o08E+rmcDJnz/RcYTcfwcXPqNX9R75y59xjP1r6Z45+M8Xp5auWqx586/al0eJ9X+osuoyS+9/imcPJrM0FX1ZtfyYZp5ZOWR2TDGLNKeWblPkVtd9G9whdUh2n02+XETWmMml08ptLa/8AY9d6e8K9jy55QxY6vdJ0cv8AosmOCy4pVOPsbPG6PV+Uz/S1etyYYJeys0O09d4XRP78stVtfMYul/uZMnqfNLdj8T45Yo+8ow3P/dmqHp7w+nj9W8ufIuG5v7f9jdj1GHDD6eGEMUP/AKFQHnpw9Q+TW/NknGEnxvlVf4NeL0xgjPbqNTLJKrqPCs25NanNqKX8icmqySkrnbINGHR6DSRSjp8Skv7mrZUssIyuLdP/AIMrk5Llg5W1FJOyB+bUzyS2xqK/HuLWfJjdxk0/wJg1FLnlkipTlS5Cauc5ybbk38np/R3gHrJvW66Sx6TH933f3GL0x4TJ5HO3ljt0+Pmc30a/WPqHBo9N/QaKWzFiVd8MDN+ovqTG8i02nmo6bEqjFdHznNr4ajM2mYPMeRyazPK5e4nRQ932axHaX7bIhOGft7DHJLgKDM+OBK3SaS7+Bklv4/PB7j9O/TOk1WqhrPJ5sWPDCXUubM9fkTHZ/Sv0nNbPJ67D9r5gpH16GnhptI9VlqONL/g8vqvUXj9C1h0W3Nixqklwji+b9Z5dXB6fLPZhqtkDPsxx/wBTPVuTVTn4/Qzk1dJI8RotMsM5Zcv/AKrVt/B3fI+Q0SxSWm0sd77nLlmPSY4SxS1mqkoYIc8/3v4E5UUIw0ekfktXJRVf6UL5k/k85/8AFec8ry3OUnz+ED5XXajy3kYwxRbjdQivg9FodLj8RptuOnqJq5S+PwaVtWmhotJDSaWSkv8A5kl2YINzyvh8BRyTbbTqwMuRx+2Ce58cFFtZMuWOLDBznKVJI6+vnp/BePeLHT1Uo/6k7/4C0UcXh9E9bqK/qZR+xP8AtR4nzvkZ6rLJubbbt8lGDyWsy6jO3u97M05WubYNPsnfAAJWyPh0FW1AdhAy7sPS4JZ8ijGLfJUYSnNRirPVeA8dHFj+rNfc/wAGojo+A0UdPo20ksjXQrXZ44IScncjZ9WOJbn8Hk/P67dllGHRoY9drm9RdnQ0maOaCkvjk8zle6W59m/w+q+nkeOT4fRqMu9OtqoAqD3K+kXLjrk2Ik2VTu7JGTI2/g1BffZbr2RROPk1ouKfyOdSVCbvoOL/ACJRl1WNqaml/IvPtceOzoZ4/bVcGGEFKbjJ00blYsZY3dBp2FlxuDFxbvo681zsXFtSNeF8XfRlartDMM6pGmW7FKLT3R/guFbuRCn+A0/yUFnhtk+Ra4HuO+Lp80KnilD3AiTZV0+SRk0y3JN20USlVk49kVfJftYZU+6Kilvq+C6vlgSjx2A1xjufPQDmosmNKuXyXKKa6JQy3S4uyRu+isTtJBN0/kLF/wCLAlwEm26QM+ugqKTXw1+SYs2RRcLdFR/JSjyShl32HBL3Fx76NmHTZJQU9j2vpsxashaStUNxxBjH7qqh6VIza3Ivi1Qb5QuPYxytcGHUqUmuCn8SQE5fdfVByyWuSAeNroBF7vYpgNitystRaYGNtDVzyGl/5IqKfLCgr9zFBY1bNelxb8qiJxQdpHZ8Tp/u3NHLyXI1zNrq6DBGGNKjaoL2FYlto042nR8zu7X0eJkA8XwXGDRoUVRNplspcDYclbGUrixrR0UOxisdMdjXPZmtHQTQ2LBjVBQVkIbFBxAixkI37mVFjbXY5UxaVIuLaAZRo0mNSkv5M0ZbnR1fG4emBt02naimaWnFoZidRUaDlFSVhNBjaZrwrgyRhUkzXhkvgsU1P2JxfQUaZJIrJclwA1wMl0DRK1C3Bp2RSaGvkCceLsgtStcIJWZ7cZDcc7dAHZUlaLr3BkBNovJD3QyPY1bWqA5ztPoKMjTlxp8oz/TaZMWHY+Wma4OomPFwzXjaouqZusuMuQXRF/IDlTLr4FxdBKQDIuiW74BZSbAdwwJ41RSkGmBmcGpcDI9DaTI4gKtl26CoqSdAVdlNexUXz0HwAmcWBQ+d1wJb5ApOgtwtp2Xz8haJy/BTpKygeQiF2yUQAosk1fQC4CUvwZ69H9LwS2ujZjlZin9rs0YZnDx/5duvZskJyJ3dmjsXlXZ01EhzGgJ8FY5km7IJFjIsSuA4O2CmN8FUXRAEye2aGRdlZo3yVjC6fFcWKz8robB8A5AE6dtcWaoP8maKqQ9cCA5/tEv5DbtC5fgCWFGXFMCnRV8gR/bM0WnFCMiuNl4G9tMBqfPQa6FXTGQ5AIGQRTVgKfZI9lyjXuRIBqXAM+UFB8FySAyuO2VmnHJULyxpWJeZRXIGnLlSizl6vPbqyZs+60ujHl5XJm1Yqa3e4O32JB+wdUZw1macJfJowztJUBmjwLxSdoDdEbF0KxdJDKNxmqzTqDPO+U/fyd3UXtZw/Iwk3aROiOPkXLAl0NyxcWxT5RmKXzuqwpcqgMvHJMct34LEpeVV7mefJrypP2M/T5NQY5xsy5onSyxvoy5cdlSubJNEXI3LBr2FQfNPg6c1mhlFsXsZp28WTj4NM1l6ZbipdoLLF3dAwfNUVnGbU6SGVNNLn8HD8j4OE7ahX5PUOL7I4KXDVm+fJY59eKdPm+t8RKEqjdfwcrUeOlCVuPH8H03W6PG25bTka7xsZwaUez08+aWPN14LHgHp65opwcejteQ0UsLf28HPnBOJ1nWuF/GRzl1Zq06unYmeP2XY7BajyalQ6Uft7MOpVWbk+DPqMe6LplRx8krkKlHhs0ZMUlkb9heSNRdlgysiRJd0XDro1ERIJINRKlwDAphKSXYMeWXt+WNRJNPorm0U+ClL/AGnDGnbCzZa4XBnjka9yuZS+QJzJj8WJyXKGafDyrQ/I4wTSogw5sVPsS1Q7NNuT5FLrkoCrCSouimBCEHYcTk79iCsOJyl0a1BQjRILZGqJJt8mWgZLapC4Quf5Dcre1dmvQYf9WMprglHR8bpsv8ATu6Sl8khLJps/f2mnUavHjw7YpKvyc+GsxyyKGTlP3J6V39NnjlinH4H8P3OTpoSxpSxyuDNcc23sjRmqxqUJcdo5OmyOGWWH4Onk1MFjb3I5GKMp66WSPT4omDXg1kY5kpuqZv/AKjBkdQmmcDzMJQqUeDlR1c8buMmv8lg9xjd3yuTLroY3jfHPycDQ+cyQ/8AUaY3yHl1mxtYrTYxCs7jF0+RO+3SEQeTLLltnZ8d45uKlOkTGMrFgwSnJOmeg8ZpHjhe3v5Jh08IV9qtfDRqWVxSSql+SwwyEYwmpSgnFdo2R1eCCvFj2v2Oe88X7ht7lxRdZw3Lmnlm25NJ+yF8q12DBuJG33Y1FO17FqmrsBu/n/YKK4Ioou+OjZodLHNJ/VzRxpRu6sxpe7Bc5L+4ai82NLLKMfuUX31Z0vAeKn5PWxhH7MK/fP4QrwvjdT5XXw0uCL55m/g9r5/X+N9O+I/6bolj+uo/6s65bBjB6r81ofD6BeO8bJqEVU53+5nx3z/kpa3UNQk6b55GepfL5tXnklJ1fycjBDm32WTP1MaMWgl9Penuf8DIReNcoZpc0sbSfT4OhkwRzRUoL/A1WDDvyPbji2zp6XxWomoyyy2xN/iNHDBhWSUFufydFJzkkk79kP1VeM8d4vC08qc5Lnk6WXyWPTwePSY4xXvZjhodXkyVjwzf8By0Wm08m/J6/Hp6/sTub/wZvNoVPWZ58yyOn7ewuCy5m1CM8kv/AKVYvVed8PpW1o9HLUyXTzvj/wD1MGbz/nPIP6Oll9DE+o4YbIlnNia60tHHDWXyGpw4cSduLlcn/g4fqHy39dlWk0cWtJF1BfJcfAazNPfqc8ISfLbe5s73gPTkNPkjqJKWR9pzdRRcCPDeOh4rTrU5I7s848Jr9oOT6k57pJttnR1n0palyzZd9PpdCtXqtMoxjgwRxv3r3CsmR/Tgm7R0vC6OKwS8lq/thHmEZf3MR4nRZPJ5pZM/2aeHbZn9S+TrGsGJ/wCljVRVgc31R5bLqc0ra/hM87J7lbDz5JZcjbfYva+hqaptFNUwtlfd2C232AMnaBgnLhcstnT8FoJ58ym4/bfZUxq8F41t/VyR/wCD0cYww406rgvHGGOCjFVFcdHO83rowi4Rl0bg5/nPIO2oOl0eW1OSU525D/Ial5JPkwt2UVJlRbjJST5RGVZufiV6Hxup+tiSvpcmxOzzfjs7w5l8NnosclKKkujWgumEBZe78FiCBbVWuSrJFu7RqA4kjfyBF8hxLCmRbn7iNTjakpJcr3HQe38hZFuNRmsTucaa5QiTUX0Pe7HlafTF5Y7m2jcrNhd7uy0q9xabToYnZ0lc7GrDJOCVDVXwZMc9vFWPjKzSNGNrckTPH7m7bFwUpSSjy30PUHuUcqcV7vuiDNffBFyXmioz4dx+aKjJUypV9fkpXdtcE3WX923dte1+4MSbvrgqKtloqTRdQTxuMlLdw/YJUnyDKtiYMZcV2QHOSeS18Bp/gCVNX0VjyKXsFhkZKOTnngk6fQHLfQajf4IqQim6b/gKUKBSSdhJtu2S1ZFKP+xrx58n01jc24rpfAniqoLHFo59VuNGKEe2xjr25FwXAXSObcgZvjgBOUXz7hTVg812TWgSbsuXNBSXFADREgikEkyaCiqQVlJ/KLSsmtCirGY191Awj+R2KFyJo06OG6aVHf0MVBUc3x+JpptHXxxXB5PP3/Ho8PH9rXFJpOxkLTsRjlTo0Y3fDPFXtjXiaaXIxRTMsbT46H4Zcma1DNn4IsTfsOik0MUVXRGoyvHQcHXsOlAFYyKNce4cJV7CeRkWNMaIcjcbM+NjoSoypthpJit34Dhz7jQ/T4981wd7x+PbHlHP8bitp0dvHCoccA0cUqCQCVDIq2iodiin2hjgq4KxKhhQrc4uhmOd9gZIXfyKUZJ9jTGppWVtAjKuw4yshipR4FTbSNFpfkXONkUlJP2Bap2uApRaZTlapgFjy+zDlTXBnpIZBgW0y02i2+CmAala6I4pgBRlygGRw30XKDgaMDT9g5pMYrGpP3CUi8mJ3wxO6pU0DT0yWwE1RdhTYz5GqmrRlsKLa9wNCCYmORe4Tmn0AaYxcoTDqw02BJWm/gpTDTT4YGSNft6Ajpq0LcqYUHXDJNKS4Ai5QOSN9ASk4kjkb7KFybTqi74sZNKStCKaZnAVl1+ASm2iwG+Ab/AUZX2qLcV/IoAt8BLkGSM30S/qsseLJhYU1aoVitOjhx/l169tmN2SfIOKVBzl+DYz9SDkuLAlxKxqScQEt/gPG+UVPgkH9yIHrkp8ET4KbsoNq4GfpmmL4oz5VUrAZCQcuUKgxqfACupDG7QEv3BLlBQzk0gE3YWToCHVMBsXZUuyQLaAJcqqBgtsmgocFZF7gF2HBi4vgOIDCmWU0BT5JRERgRcMPkFK+QnKosAZ/tONq5tZWr4N+oz0nycjUScsm4zahj5VgT6ovG7jRWTsikt7ZDIysXMvE/YA58inGpGnavkDJHgYaZglwkaV10Y8HdGyKtGolBlVxo52r06cXXJ1MiqJyfIalwuK4LRwtZicJtGRqjdqZ/UdvsxziYUjKrQqD2zpmmS4MOpuMrQGuVNGXIubGYJblyScLCFJWKnCxy4dFSRpKw5caZjzYdrtI6c42KnBM1KjBF3x0Shkse12iU2jcqWaTONmfJFxZrSrsDLBNWXUwnFK/tY3aIf2yHQk6GphWWNqjLLEt3Vm+UdyM+SDXKLtMcryPjoZ4tbTy+v8RPE24p1/B7zH393IvUaaGRcx4O3j8ue3n8vgl9Pl2oxSxypxdiUnGX4PdeS8Ksn3Rj/wea1/i8uFt7XR6+e5Xk68XXLBB88lySfuT6coummVLg6OVZNRjUU3dnJ1Mnuo7OflWcjVwe5uhKMr5Y3FGkBGLUuR0E/ZWa0Tn4KcbfKH48bl2E8TX/8AwBMIL4ovZ7UOjB30NUOUqCMcsDa4M+SEoumqO1hxN80Z/IaZ7XJdlRzIq2b9NgW3c+yaTSfbvl7BZMmxtKgLyZNqqujJmyuUuyZctsS++GBb77IVZEBZT7LGYcTm7ILwYXN2a4R2faFijsiSTuVgBk4Ezk2qQWad8IrFjdW2zKppsbc02dLFLbwZMMkpVQ+cko7gaRrsjk2ro57yu+PYbqsy3NGR8ss5Ndnxfk3iajNtr8nb+ti1ONPHJJtdHjFa5NODU5MT+2TRLyuvRPTZZOvY2aTTqCtpf7nC0vmJw4k7NGXzX+n9q5J9TReoskVGrR539w/WajJqJ7pP/AmCLJhqqoPHFyduwow3mrFioWmtnicdzSaPQOTg1CNHE8YnDKk+jqpt5lK+DOqvJjyTnuWacfwilLLF1JqX56NSSZPpxozi4z45xm6j+74HJ5E7fCRnz6evvhal8gaXWKUnhzup+35LqY3LLx2XGd98CXH3jH+C4fUbVqkGfq0xUWrtjYxjSrl/BnjaNvjNRh0+fdqMKyx94t0DCJupdcDNNoc+t1MMODHJzk0lwaNb53TYZzWHx2GCriTV0Iweq9dhjeNwxyXKcY0wmPcZcml9NeMeHE0tXKP+rLqj5N6s81PUZZJTcpN92O9Q+dzam5zyueSXbbPJy35MjnJ3yXDAwTlK5DoKn0ClRqwYZ5ZKMY22LUwMFdcHqvTvitVljHI4NY/mXCZwseLJodRGWbEsiXNHZx5/L+UxLHinsxR4Ub2pEHey4PG6XnXeTxwr+zGtzZhj6m8bo5ShofHrLP8Aty5bb/2Mml8CtylrtRuinzGHP/J0dPo9BgbhhxJLtOXLNDl6jyvqLy3GFZlCXexKKRNP6f1Geaeu1KxX3t+6TO2s+DDj2RtJfAnLrLdx4AvD4XxOmxboYpZMy/8AmZHf/BeTPGNJKC9qjGjLl1EnbT5fYlO+WXUbFqHFtxaTZWfVZckVF5JtL23cGWy744GgnOUm3J3wHp9Jm1meOLEm0+38IVhjky5VjxR3Tfsj0UcmPxHiMmJbVqMi++Xul8E1SPN6/T6Lxy0Wm+1RX3P5Z4HyevWRtSdsd53yTtpSt/yebc55Mjk3Yk1HThKMuUNXzRk09pGlSTRcRJybXCENO+x3a4LwYpZcqglz8DF0fjtHPVZkkrSfJ7TTaWGm0sccVTE+I0cNJpblCskl2aM0/p47lLmhJTStdqVg0zXFni/Kat5Mkrf/ACdLzeutSSkeYz5HJsuCpvc+QG+SrKb5NxFgsuyRi5SUV2yhukwZNRqIYcScpyaSR6/W+MyeLx4ceXJGUpQTaXtwafSvho+L8c/K66KWWfGLHLv+Tn+T1M8uoucnJ+7LKlBuvom4CMk0q6InbNxDOfgkV+Sufkps1AaVBrgXuC3FKJOxsHZnUq9hmORUXnxpx59hUlCWK4doe2pLkx5rhke3pmolZcv77Li+w80HSYlcHWOdHdcj8UrM7ToPE6NMOhjltimnz7BrK3K5W/8AInFOLx1QcKYgvUJSoW0qNLScUqM2T7ZARL4DWaf0/pP9t9C076dD3CoRnw/koVaskkiSXuViTlLau2Eq64oFY3uTXIzJBxnt4dBY8ksfKS6oGBlXSaaFN7ZXQyKubbfZGk3QBp8JhXwK3ST2sNc8EqxP8jYdC6Cja4SOdahkOx8UlX5F4ou+VRpSX+xi11kSqJ71XHyXN8i5Sf8Agy0GbaVlJjsmTE8SWy5L3szt3yQFKV+wJOSubIGKkHHmNi4K3bGXSqiLF1fuXFAqXNUMjF2ZUcDdocW6XJlwY25JnZ8fhrlmO7kb4m1r08KiqNMU0wILkcjwd9bXv55khuGm+UOScW2ujPF1yacMk+zljobikpJDoKn2LhFJ8DkjLR2KXJrxcmOEK5vsdik0+zOK0Sg30VVB4pWNlBS9grPKKftQKi0NcGglFe5ldBBUHFATi6tFqdewDqG4E3JIzQnZ0dDDdOJnR2vGY6irOlSUTJpUoxRp3XSNxFodihdMWlyjThQBx44CXYW1A9MojQLXIafJGkRdIna5JGQ5xFySXsQRTdhJ2KvktSoBjV9gSgi4ysKwEyh8Au4jwZxTQAp2it3ILbTKUrdAMTstdoGIzGuRRq07ofYnHHjsbVIourEzxKTtIcmV7kGOacbsqMuDVkgpRZm+m42FRS5DTT9xTtexSboKa6sinUhO530GuUBqxzTQyMl8mJNoOM2Br/ISafYjHk4oYmvkC5wT5BSoYnxRbSaoDPmSaMz4NU48sXKKAXCTGKmqFNVLhBQltkBJpoFST4fAxyTXQG1AU0vZhxYtWg1wEonGwJyr2D3ASjfuS+iezIipKpjYgZY1Kzz8f5dr7XjY18mfE+TQnZsKyLkPH0SaJDgAci5AT5DmKumQNUn0HHq7FewWOSfBQ6DAzKw4omWPFjAqHQxdCounQ1MQC+wl0R8lqPAAyXBnfEh8nQifZFPh+0ifNA4HaDcPyygolvnguPVF7aATHh0OiLkqYzHygGpWSi4hUWGk9MthTj8AZJbYMU0E8ij7mXNqG+mI1OaTlwZ9zbM2g8snKVickbQyyPoyFY3tfJeX5BnGpWE1cQM8nZItpkkqZKCtUHaCcUxWJ2kPSLGQQjtlZpxO0hT4VF4pc0aiU3NxB/wec8tJ77uj0eTmBwfL4LT4Y6I4262wZrgqScZUW+VRzaKZn1WO+TTJUDkSaKMWL7XRp7EZk4u0NwSvsRKTkjzZT5NM4pmWdxnT6NSpQuNipxaNbiqtCciLKjHLHZWxGloCSpGpRhzRqQuSTVGrLDdyZXFqVF1CMkSoWaJY0xbVOiyi4g5Vx0X7UW1wNRkknfAzG7VMua5BjxIA5RTjRh1OihkTuK/ydCPIVKjUtlS8yx4zyfhu3Hj+Eed1mhzYp006Pp+TFCfaRztf43Fk5UUejjzX+vJ5Pj/2Pmc8c7acTLqNPfaZ7vV+HS5UDla3x7jG9n/B6Z5JXl68fUeP/p23wh2PT1yzo5cKhJ3GgHClcUdIwzQx17BvE6sc3GMW2uTNLPJyqqRZUGsTfsHHG766KwylZrTjt75LEL4hEyamaafIeonTaswZst2XRJ56TijJlnb4Lk/cTLsCrLRUUXTAgVUSCd8joxi2mKJixXzRqxQ2oPFtUOAJSd1RA5ri7ESlbqPJTlL5GaZJcsCseBXcmTPKMFwMzTSjwzHkUptUQHhmnJt8A6nUKmkxsMDWP3MmfHVgZpPc7IXRKNCItFFkot8onNVbIg4QcmBIQczZi03FsPSYKVs1UkqJq6zwwpdcDoxSGJJAv8dmapf9QoSXtR19PljmwqUXyjz+sx5U7UJB+J1csOepP7X7MmLr1cGnFOLv5GLlHMx53gmpJ/ZL/g6WPIpY1KPNkaW1ao5/ktFuh9SDqS6o6KKdtU6ZBz/HauUofSyfujwdHqKaPPeUT0msWWLat8o258+V6SGbHO1RmUdK79w00+ziYvLxbUcka/J0MGtwZP2zRZ0YfqMcckaZy9dF4LXNVwzprJjl1Lk5nmckpx2JltSxyMmOWWTbAeB9I24E3Gq5NOLRzyNccCMVzMGmlPIlXuem8foI44Rm+AdLpIY0m1yjf9WKSS6RUFj02lz5tuZqC/7qs0KOl0UnDA90fkwScuWinufLZcRpnqZNtLhMVKTX3MC/kOLi1TKBi7TcuULd830XOXNLgHc6oCXwU3xRHyU1+QLKf45/HyVbXTR6j0n43FiX/VvI47wQV44S/uZArxOj/wCm6N63Ux25px+xP2R5X1H5SU5zk8n+DsesvOvLkm1UV/al7I+da/UyzZHciyaE6rNLNlbbL08fuE+4eOe12dLPxHQSpFbmn7ioZd6pdnU8T4rLq80VllHFi7cn0YGfDcnSR6T0/wCP2xWoyQ59rN+m0Pg9Ivp/W+rOuXFWejj4TUQ8PHWwr6DVRXTHpHKk1W6b6PPec8hti4RdHQ8zq/oY664PFeR1LyzdP/k1Bn1WV5JNuVmST5CmwPYopsotLd0VRROD13ob0+tVN+S1rUNLhdq/7n8HG9NeHzeW8hDFCL+mnc5eyR7ny+qxaPRw8bpWlhxL2/ufyyWjB6h8lPU6n7XUI8Rj7JHntZlWODbfPsadVOk8jOFrc/1Z98IsStWi1O6VSZ0lL3ODpY/fuOxiknBX8HSI0bybkKslmw7cTcDF2SyoOwoOhadhSZQ2DbByxUkDB17jO+yxKy8y+1rrgz5VsltN2a8f3LlMzZds3dG5WMJhK+Bi6FqlIdHlUdGKbp2zRHh2jHjlslTNUJJxCGqdyRM8Fw+weFyEnaoqlLhrgK2+LZbSsqqCKt2Uk1K02mWQqLcny/nspSbdMtFNEVJNoKD912VKO6JWN/dtAtyp2xzSVNO7FuCrlBRXHBm1YJKx+OlJcCoRk30OhHlHO1qNHEmklRf7bXYWCuW10Dlkr49zFdZ6BKTf+BTt+4UnQKdhVrqiKKKJfJkE0kQnZEiUHjXATXIMXQadtKia0kUOwulVWKctrodhi5colo26LFHJJN8UdzBiSVr4Mfi9OoxTd2zpxjT6R4/N3/6erw8f1WKNdjWiVa+C4rmjzV6xRitqGY0VGPAUOHRFjThdcMeuRMOhsTLRuNuzTGKaM0KQ/FKjNqjVx6NGPLTpi1TKcPdEVtSUvZASxsHDNrtmpfd8GRnTVU0LljTNM8fwB9NghWHG26o7XjsNJMy6PC21wdrS46h0SRdaMKqNDEueGBGI3HwVDcS+TXjqMbM0KHwfsWBqkTsAtDQVAuVBIqatMaKU0ypcoii0WQJkgaHuKYEkkFBF0+Q9yAkuAObAe3xwTtC0w0wKnFUJlGh05UC6aACMqY/G+TO07H4E75A2w4QxS+QcS4DlFP8AFFEdPoXJtMJWiuLIBtl0mSaXsBbQEnjFuHA1SdclVYVmlGmSMkuGOnD3EyjzYUxU1wC+GVBtIjfIDIMdCVcmaLGJ8AaYysNt0Y4yalwx8cqaSYBt2BkiqsvciPkAYJVyheSNdILI2gYysBavphWFKNrgXXyBZTIqZckBS5CboBOi3T9yX0n9PiysvJUWDOTZw4v/AC7X2SntkaoO1ZiycOzVpncaLoY1YD4dIN8AS7soj5QmdpjU7QLVii8atFR4yB47XBUv3WQaIJVYUuYisUvtHRafBoY5/bO2MjK0BrIu+OgMEntIH2XGQL6KQBzjwZ8seLNSdxFzjwwE4JNM1IyVtlwaYO0FpidB9oS2w4MIHIgsVUXJcCoSakBrilRbYEJcBclgKuDHqZUmuDXu4Odrp0xfQw5acgKRU5c2CpuzmpnsC2wu0C0DVPlFx6opIJRGIz5o/cB2zRmgIiqlQXTcPEjSlfImMEnaGxbosZSdgwbUhjVgyRoPi7VGPyGLdF8GnDL2YeaKlAtZ9PHazC4zfBmVnd8ngpt8nGlFxbOeNylyQr3HtWBJUFrPninGzPiybZ0zbNcGHNFqV0Eam7ViZxuXJNPNy4Y1q3ZYFRfFAziF10G0n8ljLHONC2rRpyxEJfJqAFFGfPjalaNLdFOKkn2UY0rQqeN9myUVF9F7E1dBHOppl0aM2OndC6LphE17i2uL9zTKPyKkhpheN88jk1QlLthRd8F0wUkhe1dMaimhqYRPDGSqjFqdFGa6s6VJOwtqfyanVZ64leH8x4ptuUY1TPN5oSxzcZdn1PUaaM0+L/k815nwsZXOEeez1ePzZ+V4vN4LPTxs43Hjkyzx1KzrarRZcE22uDDli132eqXXlzBYUtvQUo/AGJ8Uh0eUalSxzdWnyYNrs7WoxWm/k5+TGlz7opjHlSSM0r3UjRnbsTFclMHjg2Ojh4GabG3/AANzVBV7jUY5RrgkIybDinKVjoRpEFwe2JUpokrb4AcX7oCPLFEjmVcPky521IrDbnwhg1XKcqNmlw1FNommwUlJoPNmWKNJAXnnGEGjlaidt0ws+aWRv2RnaEFFNllPsCF0UHjubUUuQJjxynJRirOlpNJNRcpJnU9M+EzavNHbH/g9rqvSstL4958soxSVmbYPnsqxx+7gyZdRy0maPO58cM7xx5r4OfhxSl9zXYGmOok+jVo3vyJvoTp8NvlGmSWOK2kxddHJmwxjtqL/AJPPa/6f9Q542lfsi8+oadWYpyt2y4a7nj88J4tmVnSxTyYFcVuxv4PJRzNdNnW8X5L6bUMjuP5M5W9ekx5oyqvcZu/gyp4s8N2CVNfky5pajFbbbIrH6kk8klGK5Ro8dhk/FuErfHTBWOebJGUl+Tp44LFhXsiYb+PJahbMs1QrFmnDJcHQ7zEl/VTUfkRpce6XJckia7Gg1WaUfuYzNc3y+wMUYxhFIZNpIyun+Pw3NNo6W6ONUl0Y/HTX02y8MpTyydljNjU9RUkvpuvkY8mKTVfaJksjqmW8Nx57KYPJKlRSyrr3E5Z5MEHJx3xXsVhlDPFzxSXXXwXTGnfFhN/baM8ft+x232FCSa+60GcE+7Kb4bQaplpJtJ8JjTKVu+C/5s6H9NoscI5M2qUVXSVspajw+OfMMudfl0gzhnp/xb1uo+rnqOHHzJ3/APx8Gr1R5hQx/wBPimljgqSXRk1Pn8S0j0umxrHi967PGee8g5Sai/wWTRj8xrnnyyjubXycvtkk23zyMxxXudMxA7aRVj8enz5nWPG5fB0tH6e1eankaxobDHJxSlF2nR18Or1WoxRxLckl0lVnp/DeifHSUcus1q2+67Z6jSeO9H6WG16bNmceFu4TOXXUTHm/RfjsWTXY5a7KsWOL3Pdzf4Pbec8rHWL+j8ZByhFUkvgufnfF6DC4afxOBSqoyatiMChh8RqPJZ4xx6jPOoQ/7V8nLbaY8tr/ABGg3X5TXZYzf9mKF1/k5svFeko45P62uyTT92l/7C/MZZZc87m3buznqFrt/wC505tXHUWh9Gwgm8Oum/zlX/4Jjj6OxzpeI1OX/wC/Kcv6Cu1/5LePm+DcTHXy6j0o0lj9PQi13uyS5/2YEtf6dxpKHpzTxfy3J/8AucvZw+xTxqUqNSDuR9Rxw6eWl8foNPpYy/c8cOX/AJZysuSeWUpSdWFhwQiuvYza/IsWNxT9hgweU1Db2KRghBydsubc8lvk1Yca2p+5UTTYmpJe7OvDRVhTtub9lzwV43SxknObp+yrls9fosGPxHiZarUQi8+aNQjLnavk3KPGyi4ya+CrRWrzKWeTXu2LjyblQ2LCBTSJZtDIstuxcQq/IgtNpj4yEcBxZqMmZoqUa9jJBR3OPuujWpWqYrLBOakuKNRKy5YVKyQnwOzY1V7v5Mqab4s6Riw6T3K/cZgnzTEJ+wWP95WXRjTVsOO2zPjf29hoBk+VwKt3TQyMuaKyqpJ0UAmmQhaVuhoojlQUopIpV7kBRmh3ldJh0s8ctPqFnUoqTpftdcoz8fBJye1RbtLoaLhPek32PiqMuFrd2zZDnoxWobB/hDIi4oYrMVuRe5rr3Bk/kJ0A6ZmtqZXRXJLCxE+QkgV2EiA4KyPj2DxUotuxcpXIzSCrkZCLfIMOWMVrgzWluNv2s3ePxOTquF8GXEt06aO1oMeyKpcM5+TrI3xNrZp/sS4NMXudi1G1wHBNHh6tte/iZD410HBKwMbTGpJcoy3gq+CKLsPF2N282ZtVIPhDIyASonNmWmmHI2K5EYpM141cbMKtWvc0YpJqhFFxbj0Sq0NV0FhzU6YvDkUnyOnjT5iQxqhJSGY8e7pGHFKUTq+N+5pP3A3aPT0k6ZthGlVDtLiSgHLGXE0lfAST9iOFDca+Qq8d2hydFRiim2UHv/gOLTYmgoxMh1+yLTFqVOmGmmAxJMVlVdBp0U+eQpKbT5CdNFTimDzFgUyqI5WyrAFui45OSmrAaoaGze5Jg3QF0EnYBRfI/H3wZzRp+WiK24W6DsrGuC5LgqBlKxbXJb5ZAIm1wyONq0U1ZcX7AA1JETY7tC5RSYEf7RUojU7XJPagsZ3GgJWPmgHG0FLUqCU+CpY33yC+OAGxl8hWrM9sNO0BojNDYtNIxXT7G48le4RoyR3RESjKPQ1Tb5TRHJNcgJjOuy21IrJFewF0FE1XRfZaaa5KkmuiaAkmugW2hifyDlpk6v4f0zE77LkisSp0Mnwefx/5jrfbPmiwtLKnQzIk48maMnHLX5Nf0bZAPktttWUzQpcEv5Iuwcr5TQDVwrAnQUHcAWrYF437BOVdCo8S4CfI0HL74uxGP7ZUx0bSFZo82uxRpauFi2iYW3CmW1yAUCSJDsk18ALlHj8h6fqmDB26DSqVgXJfcXFtFyKXYBv9oiSp2aYrgVliqtDAWJto0dpGbEx8ZWii5JUcvX/g6WR/aczV220L6HNk3yApcjci5ESTUuDnRqx8hpL3K08ftLn+4sFNK+CFMpNgH2qZnyrbPg0J8C88LGaLxSuIxGfE9o+DssSjXZci0ip2aRUeHwaIcx5M6H4X8lGLyOJNOjzusx7W+D1uqgpI5Gu0u5Pgx1FjzwM06bQ/UYnjnVDMOmnkVpMytYjPqIppm7U4JYpcmacUBkw/ZIfx7CcuNp2g8TZYKkkWk2FKJa4LEpWRGeSNc0mKlEqMsoMGDUXRpnHgx5ltlaLoPLHdyi8argHDNvgbSADJi3IRLFtZr9qFzi2+CjHkgmInjpm7bbpi8uFrkDDtaYMVtZpljEzi0wIlZJJUVGXH5Cq0UKfPAcU0C+GEnZYlXJfaZ8sIzW1o01aEZ4tclZrk67x+OarYqZ5ny3hZwbljXB7m1KNNC82CE4tNHbjy3l5+/DOny7JhlidSVMlV8nt/K+HhkVqKs8x5Hx2bFNpLhHq48k6ePvx3mudKXFHP1MXbo35ITi6aqjNli5HaObj54yVsHDicmmzbmwTk1xwXHFtSTLqLjUIUuxajPJP7lwaMeCUnfsaVhpdclRj+ko+xUk2+jVPHJvlAPG7qgFxg66DWFtdGjDjtcjnjSA4OtwNSvk2+G8fLNLc7UPkZq4xfLKxa+WDE8UG0XRo1zjge2PNHIz5nJt3wHqtRLJJtvkxTlZATkDYAS6GCFPssKGNzfAAxi5NJdnf8B4mebLGcotIDwnjXm1EU1x+T6T4PxMdNplqclbUrozTXR9L6bS+N0sdRmjFJL3OB+oHquOeEtPpp/byqRy/V3qHvT4ZtVdKJ5XS6fNq8v1Ml8sz9TWfFpZ6jK5yuTZ0JaN4saclR3vG+Pjix/UyRpI5fqDXY2/p46ro1iawQpFZ5pY/yBhlujbZm1uXmk0XFY88rlwLfJTbbsllkELTa9yFCwa9Nrc2Fpwl/g62n8zGaUc0P9jz1URNon1a17DH5HSVcTP5Py2P6WzE+Wq5POY9/aYyOKc2rJhq3GWbK5P3NenxODsLS4XCPJoSpExdSMvZlydqgXS5E59TCEOOzOGul4/NGMnBvsfGsWpUefuPPaXNknqFJdWd/NeXHHLDuKLiunFrgKzDotRvh9zW5dmqLZFHNbovizjavBl02R6rA+LuUTtc1wxWSEJRaaAVotTj1WKOSPEn2NnUE3Vts4eeT0GsUdzWOT6OvLPjjhWWUvtZNDcbbV1Q2Lr/Jmw6rT5WlCab+LHxf5/wWUxMsd/8AsczPinjk6baOpbv8g5FjcHu6ous2PP67URxQddnn9TkeTI2/c2eZy7tTKMXwmYoQc2lRufn6xUhBy5o6Og0v1GlJdjvHaGckm12d3R6SOJcx59idXUwej0uHDjioxVm7DF7W7/3F4sdsfijb2dNmcGjSQz5/9PBFtpW6QrJkeJuMt26+T0Tli8HoVsannyRtyXsn7HhvLZc+TUPNiyOM76sn1R6rwOkWr1Sz6uSjgxcvd7mP1J5KObUShiyVjXCSPK6rz3k1j+jKTSquDl5dbnyO5SbZZya7uWMJO3JMXWJf3UcP+oyr3kDPNmbsv1Nd/dhS7VgPJivtUcP6mX3bBnLK/wBrNYa7v18K4tAvNhXVHEisr5dv/ISWSurNQdqWqhstNWcjWTeXK3fuL25LpXfwMwYZuf3qvwEBiw/3NGzQ6d5cq9orlsZhw5JyWOONt+/B2/C+Oy6jMtPjg1Hucn0l8DR0PTPjcc5f1mqko6fArT/7n8HL9W+Xlq9VPa2o+yXt+Dp+pddj02mjpMFKEOEl7njpXOTnJt27LEpNNNzk+WMx5E+jLrcntFg6XJzTZ0lR0k7ILhMJySNxDFKi1/LF3+S037IsNNTv3Li+Raddlxa+DTJ8GN2/bwZ12OjPirAQ3tm1JCZpL2NGePuJnUo1T4NypYUmWm7BaouPyblYsPwzd02aYyMMeJGrHL7fYqYehk/uVIXiVug4VGXJNTC2mnyXh/dyHm/bb9xKkNMNy8vjoBp0XB2W5e3A0wEeS2rIkk+AkiWtSBhHk14BUI2x+Lh0yVqQ1UgkwHy6KtRRhsUqSF27JJ3GwUyVRslEXRV8kpF0FtfsSC4Ck1FWzMaDmyKGJq+WZ8WS3yZ9VlbyNXwM0v3EpHSwP7bQ3bbFYlUUjThg5SRm1Wnx+HdNWd3HBKCVGLRYtiTOlj6SZ5PL09Xg5TGqY72AUObQyKdcnm16sSCaHwbfAMGmkg1FLolrUNgqY6LvsTFjIcswuHQSYWxfAMLQ6PPY1QKNdGjTzrhiqIlRhWp/gitlYeexm1+xLFVGMvah8Mm0WuC6TIsaIJSOp46Li00ujl6VNyPQePxr3COppsiSps1L7ujn7R+mzbXTLqY0LG21wG8X4G4vv6HrHaGKxqLI42aZQr2EztdFCmmmFGTLbTXIL7MgmrV+4O6SZcW7otpPsAou0WLumXusKLhlUiIsAMkVt4E9Pk0sVOC7ABSXsVLkjVFJ8kKGS4KjKmHLlC3GuQsMXJq06pmSDNen9gVuhxFFvlEj+0puioCSp8FBdka+AAdkS9y3aKfIFxkSXIvoKMvZgC7LUkE6oTPgLBvkpKhUZu6GWFGmq5FZMdybVhO6tFqdRpgIlBoHlGlpSVi5R5AVa9yJhUiqJQcJNe42E7MzfsFB0SUabQnLFt8BKaC4rgt/QpWgtxc4pxYpJkwMk7BfBEmuym0yWfhPZ8OHYU2wFwWmn2cvH/l1vtd2jLlVTtmhcMVq4vtFsD8MlKBfBn0s+No+SaGimypcoGXZLY0Fjb4QxoTB/cPq0UKlw+C23XBc4kS4JgKEtyKmk0LxvbOvYf2uAE4pOM69h8kmkxLik7Hx5gWAF2NauIuqY3+0DN+2dmlVKKYjKgsM6ikAx8lRX3BMmNfcA2C4ByLgbHoqcbRoY4upOjRjboRJbW2MhLhUA2XKOfq4O3SOjHnsTmgnZE1xpwbfQucK5OhqEkYc744MVRwmlGkySd8syQlUqNCdoaKlLmifwDNU7CVbQCg3YeTmIuFjV0UY5txl+R+ndvkXqYc2kFpXXD7E9o2AyTZIyTQe37bNahb4Cwt7uWSUUL6lwBsa3REyxKVpodgdxoOuRiVytR4tZJKfFEliw6XC1KrOnnybMTPMeY1MpZGrM1Z+sHlMynJ0YOxuS5O2KaaMtWFZoisbe6jVkjuiIrbIBj5Ad2GueiSNSom1MVKLHRLlEqYzTjwZM8DdJMTlg+SarnQlsn+DVFpxsVmx89F4H7MugtztjI00Bkg1yui8T5oaYGcUnYMmmqHzimjM7UhpgJRsz5cfwjU+SqQ0xzJRcZdDI1t4XJozY7VoSotSosqAcb9gG2nRp2poTlj8GpUXHlEnygcbpchpJl+0SxlcKk/gKkkPyRVCpJ9F+0TCsiUlRh1WihkXMUbZJxl+C0rNTuxLxL7eX1vhYybcYpHF1fipY5uon0GeJMy6rRwnG6Vnbnz2PL38eX0+danSOEXwY/6e3yj22u8bvTSVnnPIaXJp5fcmk+uD08d/aPH347yxRgoqqLfBLV92VldRpHWVkmWeN7Q8SUua9zFX+qdLTx4RdRPp0rQjNkcU+ToSjUDleQTSbRRh1Oa+LMs2+wpJykSUKgBmk22SMblZT/dQ+CS6KFShyUkaXHchc4UNA44KR0NDpuU6MWni3PhHZ0icYJEwro6DKtO0zbr/ADuo/pfpQyySSpI5EpJIRmnH3YZJw45arVPJkt8nrPB+OgmsuZNQS4POaDJjjlV/NnT8p5iUNIscJVxxQUz1P5aGODxYZJVxweNyTyZcm58jcuTJqMrlK22acWBJXIDI8koY69jJlk5O2zo62MUuTnSQXQ0SiyFEIQgFMkU30i4LdKqN+k0/KbXFjRWlwNxt8GzFjS9w9sYqgJTjH3RgNS5KyNRjubFfXiuUKzzlONRGrpep1FJ0zHjU881GPu+QsmHI3bOj4XS1m3tD8Vq0mlhhgqXNG/HCUMW6QyOO2uCeQyKOKl8GV1zZzlhzb4K7fR1tJnjnxrlKXwcDFnksr3co6GmxttZMbpkadhKuy01TXHRk+vs4k+Qf6vHT3Soqaw+pox+ipcWivEt6rx0oT5pcGbyuV6ucYQX2J8nR8Rh+lipIYa81qHk0+olFSlGn8mrx/lNXB1ulNfnknqLHs1LfuzR4zSqOCMtvLRfzE108XlG1/qQpiPKeQT0zULtgvGFPQ7se6SJhrz0dPkzZUubZ3fG+IUYKWTlsvQYYrVUq4OnkzrFFxXZdSw7DgxYoKmlXyNX3ccf4OfX143K/9xmnh9OVQk2vywmOpjilHh9EcU2n8GeEpJky58sUtsU0NSxvwrLq8uPBTyW6/gPy3g9DhxpPUOOpX7k+v4NngdfpNJoMsvp3q5Krft/BwPL6nJn1Ep72y6mH6L0hm8lj3w1Wlj/9+RIKPojHGT+p5TRRa7W+zivNniqjlkl+GL+pmdt5JNv8j7VMeiyekPFwgnPzmlb/AAmCvTfp5L/V8z9y9o4rs8+nOq3MGUZt2pNfwPsY9HDw3pRSqfk8rS7SglZUNH6Lg2p5NU3+a5PNfSq7KlH2Q0x6Nw9KwyVDT5pQ/My5ZvSEcsH/AEGacV7PIeaUWvfkig7tE0x6vL5H0h/UxlHw9QSrjIzPl8z4PHuWDxGLl8OVtnm/psp4mxLUejh6m0WGNQ8Tp3fzAvW+rJZNMsWHSYdPFf8A8uNX/J5t4UkhexuVWWTQWoyS1eXc2zPq2sMKRrajgxu+6OdnTyvdLlG4lc/I222DB7ZDc0UnwhLVs3Eb8Mrih1p/Jj0+RRVGlS555R0iIpWPxt/Il0glJro0h7kmWnQmLGKVlQcZ2+RkJKxFtFx7KNd2Jnw6+SY5NcMkluLEpWSKrgUpU6HKDbqxORbZG4i+xmKTUkr4Fw5YxJLn3NaljbBrgOTRnwyUlT7GRXPZEw6T+pFL4EuCXA7G2isivkGFxXHBdNOy19vuFNqlTBgQ4JAIPHdkrUPwr7uRkVU2/wAARtDLVErUSXLAlGy7QLlzwZWJ0qBTd0F2i1D3JVoo8olchY4+zIk7MrBY4tukjL5TL9JKEXybFNYsbm3Rw9Zk+rlbtsgBNzk2dHQxqKObjT5OnoW6SM1cdHGuVwdLRY25JmPSwcmuDt6TC0kzj5O8jpxz9q0YuEh8bTtCkmmOhyeLq693E+p2KTfDHbbX4ERST4NOKSpJmNbioRGpOglFNWg1HgzWpARi2x+NNAwVGiMbSIurjQyFWL2NFqTXRFPpFS4Kxybqw2kzLSYpUaccxEEhiil0TQbCgmmDEfhi5SIRs0GPc7aOxgi4dHP0UHH2Opi5CWtEZ/NBKFu0IlEdpZc0wrfpJuCpm/DNPswxitqaGY5ONGk1tlFMz5IDsWRNclzpotWMLjyDKzRONNiZrgzgFBc0DHhhbuCCmrBaoYnwVJcBYGMmmGnYv3LToBhUlwRMlgKnwLS9zQ0n2LnGnXsCgKfRG6KuyLFKPPBr09piMa5NmKHBYVpjL7Sm3ZSjtRdOQRap9dgTk4hU4uwJU7AikpIpporY1yi064YA8e5fHsVLnlFKwLbdlPnshOQsLnFJ2ik3dDJdCn2FOxtNUBNcsGMqYd2+RoBNhr7kVKNdFRbTGiSi7BcR12uQWkyUJorpjJR+AKZBQyEq7FktgP3J8FpIzptdDfqKuxomRiJToc2n2ZdTCa6Rnq/hPbfLgCMgm0+hS4lRy4v/AC632Ym9weZKURUmRSbXBrQiDcMia45NqluRiy/uuh2CT4VklDXEqkMXQNFwClXI6HMQGFCywXJKuRUpV/A59GbMBJd2jTh5jyZI88M1YW1SRIJNch4naovIrQvHJp1ZQU+w8bvsqcb5CxIAM0f9hC4kbMitcmOf7wNMHuXIcVTF4hvuAyEvkLdwKui7vo0hWePFi8MvZmifMTLNbHwQ1pWRJMz6jOlFip5PyZ8k7fLJorJNyES90MfQuRKrLnVNNDcMvtK1CW3oDC30ZwPlTQMPgvloF3F2iwNS5CtoFO1Zb6LgrIt0TPBuMrH37AZIe9EsDcMraZqi20kYMVqkbsfSNSJRSQqUebHi53bKg8EqNK5VmPD+42QapIsRl1acotex5ryeJ7m6PV54WnRxvJYLvgz1CXHmpIVNfBqzwcJu17i9q+DDfsmnVCM0X2a6XwLyxvoDNik1KmMdMRk+2XHA3G9yGglwMfMQKYUTUoXJC5KzRNITQGTNj/BnacZWjoyimnaM2WHPRAPDiBG94UXXDKl3wA5K4/kz5YNMbhbvsdkx3G+wOeqLovJHbLqil2FEopqqE5cSu6NMCSjaKzYxxiugMuN30aVCsg5404WlyWUxyZRS9i4/BqzYuehDhtZWbFNWA1yMRGimM2WCrlC48cGifKESXJdMFx7FNWqKi7G4cMsk1FFlZxknhTt0Ydd4rHq8LVJSo9RPxUlh3uzlyj9PJXNJm55Lz6c+vHOp+vnnk/EZtPKTptL4Ry5JpVKJ9X1Wjx6jE1S5PJ+X8I03tj/serjzS+3i8ngvLxU8dZN1GnTZU+H7GjW6HLhdOL/2MUYNTs9E6jz2Y6SdwRk1eJSi1QzHkfVlylao6I42TTbW3Rj1EqVHZ1iajwcLVNqdE0IfMjRji3ViIW59G2PEbNaJt2qwGnOVJBtSyNKJs0Wkaak0QDo9NtptG11GJbSjdmXUZuKiXUq8uZdIw6rI67DptgajF9l0QZseolGfZqnleZK+Wc6UakdDQYptXQD9NhUeWhmoyxiqRM+RY48cHM1GdyArPn3Sozt2X27KGCEIQqoUvulSLNug0ssuRJRGhvjdA8kra4Os9FkxQTUaj8s7/p/xH2xlONQRl9W6vDhg8OPpccGdNeY1udQtJmFSlkbdugXuz5ZPmmzXDDtgvkgTGM20bMcWoqw8WNV0N2EsCqvg1aOMoSTXBMWJNqxkpLHSSC66mmSl2YfKwkm66G6HVK+TTmUcva4IrzShJyfBv0kpY67NOTS1bS4AxQcZdDGtaYyx5IbZR5+TLqdHtm3Fto0uMXDoRkyTjwm6CaVg0r3dHTwqOLG22uFZy3rZ43xFGbVavPli4xdJ/A0YvPZvr6y49Wd3x+O9FBvjg4un0U8k/v5PUaLE4aeMG1wUYoQT1EY1asf5bNHHDbGro2/Tgk5OKbOH5FyeVqV0Qxi0GaS1u5vtm3ykpRnGSlwzBDZGapG7Oo59Knf3Il1cbdElkxJtmuOOMTlePyuKUJcUdWMnRNME1yU+uS4uyNDVsXGf5AyYt0eAJqS5i6LwznNbW+S6zYzTxtP8ANJM3bVypLkzZcTTbKzhSRKD2MlUuSoXJcA7VdhyasEICXBW4Jrkpw90MAvllrrkuMSZKjEuMlTk29vsNxY4xi8k+kiabHve6TpAeRypVig/5NSDFqsn189R/aipxUYbUipuODG5vv2MWPUSyZL57NyJadkwbuTJmxuPSOnHa12IzY79jcia5q47NmmmpR5M2eG2RUZ7enRqRG2bvolisc9wdmkpibQ3G7EJ30FFtFRoskZPcKWR2HGX+4TT498joxTRni6XI7HlSVNWWBWVyi7ivcXkba5iPyStCnbVG9CIOmMb5RHFp8grs0lMxycZcM1YpPuzH/bZo0sl7hGq3QyHMafYpP4YalXMQKkvYrmqQUrasWpNDVw1Q45GQXRMcotU0MSj8EotugU+ApK0BFMy1BRsm2yRtWXGT55JViRXNDV0gEl2GjNWrTafASXHHYAOfKsWJyYWMvlc6UNkXyczDm2y5VoHNneXJKUvkBcy4JRsUozdpUdPQwXHBysEW2jveOxOTVHOtR1/HYW6bOzijUaMekx7YqjdjSZ4fJ1tezxc5FtIpKnYxJNchKPHRyrti8NSQ9Qa5E44tSs2Y/uikzF/GomOdUmaY1LozTg0+Og8M3F00TWmjakxuJgQqfPVhqNEWQ53JAuPHReN8o0JKS6M6pEExiJtplxIokvgdCKfYERsWkZVew06OL3ci8f3G7S4eboDo6eK2+w+P29CMP2uh8eQmHRe7sbji07EYk9xsxq+wp+GVqhyqhMYV0MiXUwcW49DIZfkWR0xqtElGS4EyxFRbTXI6LjJcjRmcAWmujVKIqUSBW51RVsklUim+QqEZVl/yBLZE2TgpumNBxfPJc6kuQIyVhN8cApM4oV0xz9wKt8BYdp1b6NsFSMuni0bUvtViGon8hKgWiovkIJ9C65G0mgXHaBadcMFwT6LTUlQG6UZfgC1BrhklD4DUr5CTTQGZpp8ks0uMWhOSHAUqUkwXXsW4tA07AFp2FGVcFr8kcfcircrKr4KovbxYE+75CXQKYa6AloGSXZdEogVKIL4HgZIoYmk2Si2ihhotxG2+wC9wvpJ7PxtAvh2XAjTPPxP+Xe+0n+3gXhyJOmhiTa5M2ZbZ8cGrQ+SUisVKaX5AxyC97JBsXPTJQOBpodRuAGkFAqSKhLmmAxpUIyRuzSqaF5Fw67Ay4+6ZqglwZmnHImasNNEgbSa5EUlPg0JcCpRqVlDFzHkkXTKhZHwwCk+DJNffZpfQrIuALg2kqHRYmDTjXuMg+K9wLk/kvG7FyLx8PgupT6M2qjSs1eyFaiO6AqRypypgWmL1bcJ0XB2jCjBklRG2TtFNJyLcuRKuMuDRPozz7slD4O0XNWheJ8cD3+0sgCDpUwxV0xySaKaVLiVhp2i5xTQOFO+QapRaaZqxN0LlDgvDJqVNgaqBmkFHkko8GmdKj9srNOORml2MwyGjSuezNq9OpRbodFuxj+5JF9o8l5XTOMn9pyppx7Pa+Q0f1cbaXJ5XX6aeOT+05WY3zWC2UW012SiNVj1EKK0/HDNOWF9idtdBDCIqLsKiiPnsXNJPgdQE4gLXQucL9hjVdFdgYssdsuC4K0Pz40+RNbWADuMuDTilceRGRcWi8c9vFgFqIXykZ0vZmyTUomXImpWgqJUX/BFyicjQEo3yHhfNBJWgGlF2WVEzRSdmaeJSNLd9gN0WVLGOWJx65Fvuje42Zs2Jp2kXTGZpoXkX22jRKLaqhU4voajLB1Pk9H4DTY5tTdHn5wprg7Pg8zTjGxq49Xk0sJYnFJco815fxGSKcscP9j1mjjvxJyHzwQnjcWX7M183xxyYZ1ONIDU4VNuVI9b5XxcJRbUE38nndTh+lJwo1Omb+vO6/xcNRFxSSdHk/KeFnhk3FM+iVTFarS482JpxVnbx+a8vN5fDOnyfJilib3J2K+rx1R73yXhMc4ScV9x5bX+Fz4pftPZx5Z1Hj78XXLjZ574nL1WL7ro7/8ARZIp7oszZ9K0rcTprnjjY8Vc0HKM5TUYo3QwOb2pGzFo/ppOSLqM2i0iilJ8Gt7YRGUl0Iz30i6M2ee5sz7bao0vHyFDDyVMJhivtBZcCcaa9jVGFdoXnkkgOHqMOzL1xZ0dNqMWLBSSToz6pqX+DFJte4D9Tm3t27MkmSUgKbXuMF2QosohCGjT4JTmm1aENFodLPPNKj2fp7xDcoycaS9zm+FwY1limq5PXaryGl0GjUcckpVzRKuh855HF4/QfRxtKVc0fN9dnya3VSdyab+Tb5vyGTXal7W2rN3gfESy1Nx7Moz+K8Vknj3beC9biWKeyVcHqNdkw+N0bhS3UeH1Wqlqdbab/cFbIPikh+LFfNFafG6R0IQjGK4AzOCiujLqJ9mrVzpNJmCdt2RcXp8slNU6O5hbliRxMeN2nR2NLuWNKwrTjhboOGmhKVWkIeXa2i1lshheqSxylFLhGHIrR0JreuWJnh/2Gjm7LfJX0knao6C08G6fBJaSPO1tsilaWFtfJuw5HLJtT67Zm02Nxntdr8sfjh9OfD9xo15GlH5Ob5LF9SLko9G2dtC5NqNPlMuq83PG45HaNWjypPZLpoZr8Li3P2OZmlKDtCrrfqp/Qyqai6OlpNTDNji1Lk5OlzRzw+lkXLXYMY5tNluNuNmcHo4ug07MOl1cM0UpfbL5NsE/lUMXVOt3PwYddlelyQzezdM3T2uvk5vqBb9Jsj3fBB0XL6kFkg+1YLk5d8iPEOX9FGM1ykaaS/tNSs2aTkh7pC3dUzXFq6a4FZ8TfMSsWYyNKymG0wWvcsRQNPdXsEuQqS5oqWKklFcC443Od2Nb3cIZH/Rg5S/waZVmyY8GFxr7qOVbnJzkxuryfWy2ukc7X6rY9kP8m4zQ6+bnPan9qE44VyKjlcnbYcW37nSI2YZRGTaZmjJJcEnl/JoL1tLp2Y+fgZkm5SLjGUvYJoccnH3NMJ32Zsn2yJjnT5ZYVsTrou37g42pUr5Laa7ZUFuYeNoTQUG0VGly4Dxvgzbn8hKbXTKNapop8MVjm32OatWWBc5cdCYtuRoW2wJKuUalSpFOiJ7X3wDb+SdlRv06Tr49x81FS+zhGLT5XW2+R6crXwSq0q3GhUoSi+Qou417hNNq3yAMFzyPg6Ahta65GJJc2LVHFXwypRp1QO4Y5OSVmVgHZIJbiPl9l42r+WRYOS2okRklcOUBBPqv4M1RRVnN81mUY7EzoZ5rDibb5PM6/M8uVuxqhXLGw7VITiZpxK3wZtGvRrdNI9V4jT8JuNHE8Ngcs0XR7TT41jxxr4OHl6yO3j52rhHaaY1XApvcxkfg8OvbIdjScQ1GkKhwzTjpqia1AxQ/Faa54BUWg4dmK007VKKrsW8VMLH2OdNcmVKxS2s1QkpLh8mdw5DxKnwhrTQlXPuOxSF46aSvkOMXZhcMqybaJBtMYm2LVxWP8jKKSXwFjdypmQ/Sxe47OmilHow6PFdSo6EOFwAyldjMbTFx5Gxg/YaNGFKzVFJGXDaNMOgHY2M66EQdM0JqkBOS6LVFMC0nXJcZNNckjyipqugNEZJxBnHixEcjUkjRjmpRoIROIqUTXOKroTKIXSaI1xwMaVgtUFJcnF9l2mTJG/5BgmmQRuglO1RFFMGUGnd8F0FdlxSsWnTGYVu7GrGnCaE3QjHBrkdfBUXZTr2Bk2VbIGRYy7iJQSb+QKSphKmTsm33YEcWiLjhk3uPD5KctwBtonDQtvjkkZhcXKK+BUojnIF7QQpRKlwqDnw+Ae1yFKk2VGV9jZ47VpCWnF9EQdIGTa6JFthBVKbrsOLsU1yXjbT5CHUBON9jFKNFScSIXSAlD4Qx89EVrsaEONC+TTNJ9CZqujPV/Fns+JLKBZx4v/LtfY06lQvURtWuwl2HVqjdGbCm3Q6caViovZlNM3uiSQHpmuDUuTHgXJsj0jUFSQprmzSkmuReSNMuCQ6LklRUQ5Lggx5lXIzRytNNclZotpi8DcJ9kwb12VJcF+yaLpNclAR7KydlTe3plXfYBR5XIvIMj2VliArG6mOqpWZ3xKzTF3EIppFR4kEwPcGnp2ip8qgYPsuTsvtHI1+P7roRiv3Onq4bo3Rz4xabMf1dRkCkqANRAZeDPNmnJzwZ8saVksWCxPk0f2mXCzVF2hClzXPCG429pHEtcIqLfZVVyiSb9i8b3RpgMbuC+RcOJ3QyESSQwMxysauWIxs0Y6ZUKyR7YOPsflQmPDCHw6GYxeH7kMXBoOpNco5flNCskG4xVnTx89hzhuj0SzVfPtbpXinTTMso8nsfKaFSTdI81q9K8cnSOTUusjSfZmyqjU012JyxCkR/dRpUeDJucZGzG7iWGASrsjXAUkUwEZExEpO6s0zTYqcKtgSrSEZYcj4couUb5Y0Za4oTNOMvwbXBfCE5cdxY0gISbVWXkjasVFtM0Q+6JFJjF2RpjZKgWAKdcFuFqwV+40QVqgMrjTAnHg1ZoVyJfPANLxsa8e5C0lGRoTSj32WVGDLj2yAliTXRtzwuN0JXwXRiyYXXCNPi6xZU37DNnuLnFxdomrj1ui1sGlG0dFZE6aZ4fT6uWOStnX03k01TZZU+rr+VyxhppSvmjwup1LyaiTb4s7XltfvwuKk2jzU2990VmzD5JPlIpWuy8c1tpoKUb5LEpUoxl2ZNZoYZY/tVm6l8EqzpPxzs3283m8TCSfCs4vkvEOMW6Pc5YJcpGbUaeGeDvs9E8uOHXhj5csDwZm5JrkfknuXDPS+c8O0t0EebyweObjJM9HHX2jw98Xml7KVmDXZlj67Ok/20jma7A5O0jozjPDNkyS+1M26WT6mheigopL3NeyO5liAzSrr4OdqsjS7OhngzmavG+TWpjJKVt2Zs1q6NP02JzqkUwnDDfL7ujZkhjSSikjLjNKW5F0xknGugTVmh+DOo3IaYbp8KnJWdnTadRijFocDco0dhJRiTQEW4PdF0zH5HPlyVc2zdKH22+Ec/VKN9mTDvB+PefNua/wAHtfqYvG6Bt7VKjy3g9ZjwLdNrhGL1F5fLqJOEZ1H8Awn1D5bJrNTKKlST9jF4zG56hX8isGOWSfPudbRYVjkn7jVjpwxqEU1yFkytR5G4JRlCrQOoxblwTRz80tzFqr6H5MElLoFYZX0TWjcNcKjSpNNJcCdPCux9fkauJ3K32HHjkAp5Ehqw7d+QcmWMe2Zsmb8mDU6lpPlmVbp62EG+RX/VE39pwsmWUpu26LhImLj0EdcpdjYaqHx2cOE6SHwk32VHdjnjKNRYSqXbOLDI4vhmnHnmlwyypjoZtNDLiceDzvkNLkxSacW17Hbwam/3D8v0c8Kkk2UeRi5RnatUdfx+ojkioZVa/Iefxyac0Ix4ZY3VdENdR6XHtUoe4vLlniVK+CtPkyJVbH5HCS+9LkIwz18ovhOxH1sufKnNcfBrnoVkdxyV+A9PpPpu3JOmZxrWnSvZBXwFDV4ZzcHNJrgTrc+PDhuTXR5PLmm9U5wcnyakHtWrld8BddHI8T5BuOzMn/k6yqUbjJFSgni3cpGfJBrg1YnK6k7RMkFJWixjGGMK5skvgLUTWKtydMXCeJyvdx+TUQ/T4le6SdGbyWZSm4R6Q3V6mMMOyHLZzck1Hdkm+kaxikarOsOJr3aOLObnNyb7Y7WZ3lm/5EUaiYuLo1aeSdIyUb/FaXJnypxukalSxp/ppuO5Lgy5sWRS5PSTxxxaepVdHF1eRbnyalRijjd9j04Y426EyyqIjJNz92y6marPNOQBRBrWGY8sou7Y5am+0ZSCVLHQhOEl2HVrg5sW0+Ga9NmfUmblZsPplrsu01wVRuIdja+R8ZcUY4tpr4HRyIB4NOmEnaTKV7qLEInLb7Bw5VlaiPtRWNuPBUHFbXfRtxSTxq3bMd2vkbprlNR+QNUZU+EacDUuxGzZNxyXGg8Uk3a4QU6UUpP4C4cei3HiwfwiKr2Lui0ipLomrEfyXjW2V0RJtBKzOrGiU4yxpJUysX5AXwgNZmjg00nf3NEtVzfM6qMpShF8I4qTb59xuXJvm93bKrgzaujxxNmlx3JIRgXyd3wujeSak4mOusWTa7HgtIoxUpI78P2pGbR4tkUujS3XFni8nW17fFzkX10huFbkSCTj0HBc8HGuwoRafI+PAKi27DSrsyshuJKSphODXKEqTi7RpxyUkkyVpWJvd2aEAoJO0g4pmdawafHQeNclRhfuGk4mdXE/bJsdhnfYqrChw+iNNNe5Oisc/ZjNt80SquDT7H4MNu0jPGL3HS0EblyRMbNMtiSa4H99A0SLa7Bh2H7nzwbcCtcmTElI2YFRMDljT6QcVXZeNkfJRfvwMdqIrdT4DjO+H0BePI26GORShF8xBkmvcBsW/kvdb5FRkXdAScW+UXCbg+WHjZMkFKL4AbCSku7JODcW0ZIueOVc0bMeRSiDGd2nyU3aNGSCb4M04uMuwQt/uJQaSsuhikttMtttEmqYG53z0TBdL4HYkBVjMSLg14+ggYftKbaYBSSF+4yNNFOFOwLXCL7QLaB3O+ACcnENTTSKjTTvsGqYByp80BXIS6IFDJ2gUgpJFJr3AhTTb7Lu+gZATrhktAW7I07AbGSqmVOCl0ArXYUZcgLnDaUmaJxjJdmfJHbfwQ1Fyy9pUU6LshqlafPROwrTBkn7BEinZckyJlkC7ZTSfYcoiZWvYz36Wexw57IXhKfBy4/zHa+1xGRAiEjQRqYc7kNwu4omfmNAad06ZRqxqmaYmeI/G+ChsQJrguy3zFl9hceGNatWJkq5HY3cRgz5VyIf2ys15I8mfLEg1YXeMMz6Wb27bHrssgRlu2VifNDs0U48LkypuOQg1dMJq0LUuA4u4gInHnoLTy5aYc1YhcT4LiVofYLLfQLGItBMBFgSaTi0zLLHCLdpGqrMupTFCMqV8CZKh+37RORckCwMytUGRx3IDJj4ntN2KPCM08eySkzViyRcVSJPxTJKkIlKpD1yLyR5ukVFO3G0VilUufcZBXEXOFcga0DJWDhk2uWG06NAI8M0YmZ32N0/LRND3yJmuWPAyK06KisEkvcezHBVLk1r9oiDwyXyaIyMUftkaIMomTGp9pM4nktA03JLg78QNRjU488izVlx4HWad45PhmLIj1/ktAp3SOBq9C4Xw0cbMalcfJAPBKvtG5cbV8Gd3CfwIu61MGl8Exy3IKihUoi5xvg0NC5IDMltdBLovIubKhy6IBfZGk+C8ipkiBlzYq5omCfNGmcbTRkcdsrXAU2StgNDcdSXQOSPICX2OxMr6fBFGn2EPklKBhyJxm6N2PkVqIL4QGVRbVsilTLTadNlTXNpAw7fGUaozZFUnQUbTLkrQFQ/byymk012DbTGJJrgY1rLlx1LoBOUOrNk4bhM8dMqaz5ZylGm2JSVdGt47XQjJjo0z1+lNcjcbtdg1aKi6ZqM2Ckvu4Kk6DhyRwb75NamBrdEUoUx1OLSGrDuW6i/jNZc+njlxvckzzHmPD45bpQh/wAHruYumuQc+nU4W4WdOevq59+OdT9fL9VosuGf7XRhzY27tH0XWeNhkdONf4OJ5PwVJzx/+D08+XXk68N5eMcY45fA7G0+bNGv0k8ctsl1+DHBbO+jtK89h2SNox6nFdmtztcC80fsNamOVlioRfBzs7bs6erT2s5Wbc3SNaYrCjTH7UL0sOfuC1Eqe2PY1FZsyaquRmi0s8j3VaB0elnnnbR6DTYI4MVLsoHBhhCPFJjHFLlq0XSvdXBk8hqkltg/9jKJqtTdxTo5WpnJ9WPipT57YrU45KIWMmPPJOm3QTi8mRe4hJrJTR1dBgtKTiXAzSadY43LgrWahQVQfI3V5FjxU2jj6mblK02ZwbNH5LJjyrc7VnpNNqIZ4Jxkro8Q+jZ43W5NNl/dwa+o9jLGmhM4pF6HUx1ONStXXQOp4nwc63IXJ7VYP1LF5J8tWxLlz2FxqnlSvkzZM35FaiaXCfJnlPjsYp2XNSMGoybg8k7XYjI7RMCr+6g4O5ASLxmsXWqHRog+EZYukh0J9UTEaYjIt12Kxux0CYLTa6G45yT5Ypugk7A1QzU9suUPjHBNdJM5z7GQk07GpjbPAoLdHlCciTXQeLUfbtk+A0oTXdlRzcuTJB3GdGeWr1CdKSNmqwS3OkZZ4nHiS5IrJnln1DUZtsbptBHvgbji9/RtxpbeEkVSsGmSfSY6epemcVKXBr0mOMm5S4SRzPKxUptLlFZtdfFkhmw/UxTUn+Asbbb4PN6TUZtJkTxt7fc7OPyenmo7ntk+yxD9XBTxvhWcSacJtP5Ov/W6XhPPF/yzneRyad3kxzT/AINSMUlzUVcmczyWp3vZHorWamUuI2jFGOTLPi7NxFKMm+rf4L2yVpxd/wAHqPSPhnnzfVz4d8F89M9xpvD6LJpJT/ocUJRXFxXsNMfJMGny5JxjslT96PVeK0+PS4d1c0dvVzxYZNLR6a18Y1Rz9R5GK+16XAv4gh9kxy/K6mUpVFujhamcnLnj/B6h63An/qaXFJfO1C5Z/F5Jf6mjj/hlnRjyU3fYJ6p4fDyb/wDg6T6fIjJofF7f9OM/8s19kx5wh1Mmhx7m49GfJpGv2psqMZDVLST+AHgmv7SwKirDVxLUWv7WXTfsaiU7DndpNGquLMWLG7OhpnCUWpuq6NazYW066Liq5Dyd8VQHsalTGjG/tCV3x2JxsdB8llXEl1zz/IiXD5RoffIOXHuVpmkwON/bYcJuMlKPDTEcxdB22qUbYR0PqzzNOTt/LLj9uS30ZdNKUFUo1/k03bIrqYVjnCCjL7n7Cs0JYszTXArSyqq4aNGaTkrbt/JDFSScE0ClxyXBcUElXZKoSU+xsYcWSu0Z1YmJUnOT4Rw/LavfkcU+EdTXahYtO4p8s83lUpyb+SNE3KU7Zoj7KiseGTa4Z0NHo8mSaW1mbUm6b4rRzzTSSdHtvGaKOHFHjlIzeD8esWNNrk7MYpcHk8vT1eLj+qhF30X79DF0Rxt2jzPVJgodDcbSFQixlfgitWOmMcDPgvg14zPpqAUF7jIpxfHQexPmkXTXBi1oeOV9jlG1wZ4pmjDKnTM60KFp0MTT4JxJ2uAXFpkUdDElS4FxGLhWTVC01KzThlffIi7Dg/uRKrdhxObOlp8OyuKMnjuZc8nahiuPANBFFSiE4uMg4JPtBNTAnH2NuNoCOP8ACLSroByGRFQlZam12AUi4ku1YUOwDxScXT6GS+5CqZUJtSp9AHVF/wAhw2yF5VTAZFpBKdujPdEUuQRrnBSViq2dcF45fLDyJNWgqQycpNhzgpIyyTUuB2LI12EwGSDV0Li37mviSE5MfbQUmTXuKnyXK7plASMmn2a9PT9jLFWzRiTj7sDSnRTpgxlZb6ApSafY2LTXIn3CfQBSr2BXZSdB8AWF7i22i1J/ADaVC5XfBcW2gvYBTbZVWuApIFOgB+6IcakuSm7Kun0BTjUrCXRTlZALKqnwQtJe4FEpPvkufC4ESk0KHtJLhAuKYMMlpL3DiZAbaZYbSvoGSGAJEREm+w2l8EFJp9g5lRCp89k69LPYdOXmBw9jpx3ROPj/AMx1t/Q4w6XwDCIw3hoZRtMzpbcn+TSrvsXljTsYafi6GrhiMEujTGN8msNSV8NNjI9AtcEj2J+GrcbReJU6C9gVw7KaLNB1aM042qNzW6JmnCpEsNZ8P2zNvFJ0YsiqVmrC7gJVFJWjJkhUrNqdCdRG+UKml439tDYGWDpmiEiA5LgRJVIe3aE5HTKaYv2glQlwE3wEUwoi/cOLooJr4EZo2aLtC5e5BljHloVnxP2Rov7qGuCa5GDmKD9w0lGPSH6iKj1RjyTu1ZPQVqJbn+AMEqdA5OysX7jOjoQdl5F9oOFLag537dGgnG2pVYeRWhc+JX0Fba7AvC9rNKdqzNE0YuY0XQM0Xie2S5CmqQtdjBtjyXKP4F4ZDypWacalY7E/tByoHE+aHpDZJfAzCwWuAYPbIo1RCpfAuMgtxYpWbFfaObrdJGS9jsPnsRmxoWJrxnltJ9J2uji5oHr/ADWnbgzzGbHtm7OPUxZSMHHA9dC1GmPStJkbKfZGlXQUkUijPliKS2yRpyLkRNckoKSTXSFt7WOxyXTF5IqrAut0TNmhwzVj6ByRtPgYMeJ7XQ9q+ROVOLugsbb4thR0A0PjjbVklj4CF45UhkkpQ65EdcfkbF8dgYssKmMglJUx+TGqsRW2QNScFt4FpqmjVs3RM2THXQC5R9yQfNBpXEBKpCU032QMoXyw4chuuihEVFuqFZ8N9DZcSCi7RdTGBYq4AyY66SOi4JvhATxWWVGLHwuVyExuTDXJWziy6mFON0zreKwLI9skc2NWd3wGOU8sVHomlmNOo9OyzNTxR5a+DoaX048elbzY7/lHs/A6KP0l9SPNfB09bpcbwbVxwXKxa+F+odAtNmbjwr6OVCKkts/+T3Xrrx30rlHn5PBS4kanWLjnea8NjzJyilb+EeL8n4jLgk6Tq/g+mQalCnzaM2p0MMqamrR248vXLj5PBL6fKJ4p45PgTOf28nufMeDjvlLHHg87q/Dzi7UWe3nuWa8HXj65ee1C3RfCMD0/LdHos2gcG7iYNXjUYtJcm5dc7+OTPjrgLTaeWafRr0/j8mdqXO2/g6mLTRwRpJX/AAWVC9Np1iiuEhk/tGWl2Z9RJOP2pmtCM+dpUuP4MbjudjZwk+yRxv4ImLww5G5cW6PQ3HiUYl5GkaI4ebCoZ+Vw2dWGqw49MoRq0jDr5JuzC8jugp2rzfVbftZkm+QpvgAuCicIsoDpeJ1r0+RfB3ZZHkUci6PIxdOzv+K1e7GoSTa/JmxuVoyS55QjLNJjszjbasyz5dmcXStRK5KhVsPJ+4CXQNBPgTJjJA0iKWFDhlNIiKmmpquRuOSvgzMZidEqtsJ0PjO6MUHbNGN0QPu2GugF7BroYIGnQKLXZMB3ZcJOL4bBL9ipjbpskJyrL0F5DSYMsYvBNxaXJgxycZ3Y+Goe7sGFx0kk6cl38GrHpUo8ysZimsnC7DctnZcF48cYwa9mjl6/C1bR03Ld1wKzxWx3yXUx56eOUuH7GbVx2wtM6maqdcHOz43lyxhHq+S6jBhhlzSSgn+eDp4tBlUVwzsaDS4sOG9sePcLPqMeKN8fgv2THFyeOk3e03+H8M82eK2cXy2iR8rhUv8AUxy/wjs+J8vpnD6eKUI7u74Y+yV3fH6OOLHHDipRj3Rr8rrI4NPDBD2XIrSavDj0rljac2uu6ON5PUPJO26sbqYw6/Nvk2vc5WpakadRIxSbk2Uwkuv/AKUG4kTT4ssiUvbfBJPlRGP7YgxVvcbnLNo9i2lbV8DOCZGn+06TlnSNv/0op4b7SHWiWX6ms0tOvhGbNip8JI3yYuUdzLiax1thdGaWRqRu1UNsXtOfT3coofgz80zTGpROd01RtxN7SodFJc2MxS5AhzEFy2yGjS6ZG3XDF45XwN/tNfYZpvnn/cKL+GXmjfIuPDLLqGqTT5bNWGVmRdDsLpijbjdM24qlGqOfjdm3TzpGasHJOAUWVkd0B7kq4dufyRypOT9gYcuhesco43GK5ZlXK8hleXO0uvgHS6aWRpV2bNNoMk5bpR7O143QxhJNox11iyaz+N8XGk8kf+DtYdFix1tgl/g04MapJDlGmeXvva9XHH4vAtsUlY+HQqnQ3DJVRwt16JPwSX3DYxBj2MS6M1YJQ4JDh0xsVUQatmdakNgr5QyLafYGL4HKKb5MWtSHwlaQajbsTHjgbjlTM1rBbalVBqPHRaVqy12ZawzHXuxmxS6FpKg4PklqjUIpEkuCyn2iLA0O08d0kiRj+DboMMZTXCFGvS43GmkdTBl4puhWPHtj0QMtbxqSsGEHEDT5fyboY1OPAVMdjNgKi4+w2ITQuFLgtJSVPhhtKUeGL2v8hUVxfyhkXfKKj+QZ7o8roDRF2Bkg3ygcU+BkJO+QBwzceGMl9xU4qTtFJuPYATg1zbBT5GzdxsTILDYyDUvyIiw74Aammy6ExdOxsZp9sA4za4D3JoU2n0QAcsE+jPTUuTXVor6aYA4sd80PjFJExxcRjXAC6+Ct3Ib4AlXsBffQajfYmLpsOM6Ak6Uit9FyakJ92A6Mk+xsaozBwk17hcP6JYC5QXsEW+hcyNtPsiakgAQS6AfEuwmnQFS7Bugl1yTbYVSlxRTu+wljadhONroIXu+WDKN8jNtBJKgEKAae3sclGgJxRMBKSpcAyFS4CjNEBRoKST6BooCbQckGNAkZ6n4sIwmxftMkTTjZz8f+XS+1e4xRAnyxkOjeCtoGWPBdtZKCm7SGBGF1NL8nRw/tOfVTs3aV8DQbQqX7kPl2Lmigo9At/cXDopqwHYnYGXhsmPhplZvkgz5VY3Sv2FpWmTDLbMitlWKyrgc+UmLmVGOaphwdlZewMcr4IrUv2isisKPRJ9F9oVjVSGS7F/3jF0BRUe2E+gG6ZQ1dATLu6JLoDPJc2Nxy4FZOysbpkAa18GCX7mdDU8wME1RKFZf2g4uxklcWLxOpUZwbMXsPXQiI2BsBlXNgRdj8itUZl9sqIGJUzRhZnkHp3yBpyK0KquBkuhU+ihuF8mmJhxyNeKXCEqDyLgTW2Rof7RGQtQ9S+0XIHDMORYG4fYcZ8L5NBYagGQMjNI52sxb4Pizy3lNLsm5Ue1yQOP5TTKcWc++VjyW0ZBcD8+DY2hVVwcmwTiL2mjaLyLkGkzXDM2Ts2PlGbLHkKDF+4bNJqhUHTNC5SQCP2ui0rCyRpNlQGjPqI2JwQf1F2dD6Lm7HYNFUkwp2mwL6abiZtbFRlSOvgW3Ht/BzNf8AuYRy5/udIFN3yNasGuSauCu4ipxfYwuJUBhlw0y5x3IVkVTs0Y3aoDHKO2RcYbv8DtRD3FY5UqYA9SCCcU+UDL7S6AmrKhwxkeQcicehoYoporZXFg45t0mOa4Gs0qUE0Jlj9kPlSVsOGLe1SLoy4dNKeSoq7PcelfFvG4SnHn+DJ6e8WsmRSlE93otLDHCKilwa5539YtaNM1CKigtXlrE38Ijjw/wcvzGsjhwvc/Y62ZGXiPXGuU5Sx32jwmaFyuju+pNWs+pltdqzjnJ0kZY/Y7s0YsikheaFoDFKnXwblZHqMe93Rz9TooTfR1U7TE5VydJc9JZK89rvFRlCTjH/AIPHeX0M8Wa2ntv4PqUIxcdsl2cjznioZYOUYno48s9V5PN4d/Y8FpMyxx2vhEnNSY3yOiyabI1tZjtxPTzdeKzPa8iM2WcIe5ux5Ek7RyPIJvJwaqJLVQcukP088WR8cfyK0+nx/T5iG9OlLjgDRkW2Jg1WXuh05SUeW2c7VTbf2l0hOZ7pGTL2aKdsXmjwUJXYVEiMirVFCiJDnDgVGLc6Q0NwYN8qOtoMSxoDR4FGCbXJrwQ/1CVpWfoyZJUdDVQ4OXnjUyYAk75KfKIRmcXS5IXMc+hcxi6UXHsKrK2jBZcXbLS4BV2MNaIuh2OXJni6SGQfJDWtNrkZGb9xMZXSCi+WFaIsuxcZcA5ZtRsiabPIoq26AWqw9b+Tj6rPOc6TYEYZKumXF13FmjKVWEsiukcNTyRd8jcerkuGMHdw5HGXbNscinHk4Gn1MZO2zbDNytvRR1IuuAdRL7GL0s90W2Nkk7/gJjjap/aI01fXiaNZCpSj8GTHKpp/khjranLs09R7F6HCsqvIrb+QdUt2nU/g0+MmpYk01YLDP6fTr7ZYl18GbL4zBmacYuDXTXB0E7dsYugmOXDPrPHS2zk8mLq/dI1rV49TjuEtz+B2fHGcNsl2cTVYM2h1D1GB3F9xNRLGnPfIiPHI7Bmx6vFuXDXYM47TTJE27M2rhkUVPFars2Av7ltOnMYrHj1tRcckRkdZj/AGXRuwP6R/9p0jN/WmOsw/JP6rT/Jklp4/AP8ATr5Naljd9fB7zUSLNhf7ciOfkwoH6XwXUdLdj9pW/YuMG+ZdGDDDbNNvpm/6ycNtjUZtW7e1dGPLwqS5N+SCUXN90I0+L6mRP8hVaTSuS3SRv0+ltc9D8WKopUPf2QomjnajH9O6M7V8mvUJzdCJRa+18DUwEZ7Wh8JtrkzTg4yXPDGY3yalDpK1YpqnYTfAMraLKiJ2MjfsJhafPRpjtceC6sh2nb9zZiabOfCXNGvE+iWjoUnj4Epch4XaC2WzNrUhuCF+w1aZSnyh2kx9GqKTfPscO/Jjrxxv6HBgSjSQ6MNjX5Khak7HRqXfsebrq16OeJIZGW2I3FkUkJUQoPbI511kakvtYK7Dg048hKCvgy0Zj6Q6DoVjVOh+2jNWGxaaqiQhbBx8M1QRmxvC3Bp8IZjTS5GqPBTjyZqriMSfsKXDo0RMtLx37jUuRb7GxZlRUQOKtWVtJVXjlboNxqViWqaHRVpIin4FuZ1dFiap0c/RYZKaZ3MEagv4CabB/bRUlfQMiYp/cEi8aZ0dJLaKxxjKIyMNoVtX+rwhc4yiLxZJRkaVOOTsJhcRiSlEqUAYy28BVuNFZHcaGJbkLyY6d/AC4qmh0WvcWXTdNAOf2q10SbuICyNKmS7AoGQ2KsCa5C6AOCB/gPHd8jQVXwRxaVhLhhfujQCHOmHDJYvJGmLtp8AbIysfiSZgxydm/TSvsDQoLbwLyRo0r/2AnGyjLJWhbRolGhUyAI1zZTr2LaAfABItKxe4ZCQVGqInTGdgzT9gaKDTG8GWLafI5ZLBgpK0Jlceh6doqcFIIRGSfL7DT+AZ49qKxsKZRLrgIpgU5lbymuLBCDu+SFLou0BIvksnBJMAJQsHaNiySiTAvcXYThwB+0Aoskn+AYkyKydegmI/HIz6f7h8Th4/8ut9jkMxsXL7gorg6aCy9gxW4KX7QMfEqGgpwpWM00vuQTVwoHEtsxg2zVxTFMbGX2CJS+4Al2VIXKfI390eBokSS6FxbUqY1dAJivuF5eJWOX7gc8LVhdPwy3Y0SXIvST42jJSCM+VUZ26lZqnyZsyqv5IHQnaLk7FYvYbMsoW+0Nj0JfY3H7jRBcnTGyFSKCTst9AIurQCsguPY9xAceSCTVwMOVVI6NfaYNXHlMUZ5dCJL7kzW1aFyhZnBowcwQ6Jk0yrg14+jUFtcCcqp2aH+0VkVgA+YJkxumiQ+Aox+8YNH9qBl+0Yl9qA28sJpUV9xpwv2F7adh4wNS6FZlwHB8IvJ0aRmx/uNT/aZ2vuH4fuArG9sjVEzZI7ZDsb+0sKaQkSzSFyMWrjdo3zMOoJRwdZh5Zz8mOjt6uHJllhjI42Ny45O1guPB1MuikoXFcMwZMLhJmbDWTJHkVONmjIuQH0GmLJGnYeJh5I3YqHDoGGvoGEJSY7HHctpv0mlbptA1NDpW0pNcGyeNRjwqG4o7VReRpRd9BLXOyTUHyc7W5FJ8DfJ5qm0ujmqW6TJrUipLmyqsOrLhG0C0tRLSoLbTIELyR3L+AYKpD6sXONFFzW6JjzLazXGXaAy43NcAIwz6QzIrM3MZ0a8LtAKjafAycXKFlZIVbLhKuAM8o7R2KfFBZo2rF4k3kSSsmobKDm0l2d3w3i55akwvD+K+q4zcT1Oh0qwV9prmfrFqeP0606SO3gdxRiaSjbVAf10MKds67kZbNXq4YINt0zwPqvybzynGEuPY0+pvL701GXDPKyyPKnbuzl15LuNTlysrbbvliJ8Ozo58XZmni4NStFJKcTJqMW1muK2yCy4t8b+TWpjLp50toyfQrJjcZBY++TWpipPahkJRywoGSBi9shqOX5bxkM0ZXFHk/IeFyxbljR9Ea+pjZiz6aN7ZROvHlsefyeGdPl+bHlxS25ImfNCMvY+ieX8Lhzw3bTyHkPF5sX9p7PH5J08XfivLjRlt+0YBkhtBjI6654meN2YMkDoCM0L5KjnZMdOzNl9zfn/aYM3DougIR5RpxQqmxWDobkybYl0FnlGMeOwdBic8m78gYoPJI7Gj0304pgMUaikNwLmw44tw2GHarJq6Vn5iczUx5Z1dQvtZzM6tcDVZV3RGVT3ckIKl0LlB1Y3n2Kd+4NKUWuy6oZTfQDTXYNBdMtvgp9lBdXuoZCYhlw7Ia2QmNi6M0HSGxkuLC2tMWFkSnBoVGSXQ2ErZWdZ9HorztzScfydKGHHG0kkqKw9DiyDPl0kJxujm6rQOPMVwdtqybU+HVfkuJryzWTG+qH6TVNS2y7OvqtLimm1X+Dh6vTzwztksWV3dPqLVG/T5E1cvc8xo9RLckdfDmuLZlrWzV4ISTkumcfU43B2jr6bKpfa+gPJYYyjDaiVWPx+VZMcsM/8B6OU9Nqnik/tfRz5Qnhy7vhm1tavDGcf3w7JB2INOmuh0eeDl+N1kHN4c37lwjpKqNINis2GGRPcvYKy30WJXnNdgnoNUtTi/8ASk+TrYoY9TiWSMvYZr8Uc+Bw2+xxvBZZ4c+XTz6T4NMY26nF9NCIwo7GTHHJjRhy4ZRZ0jn0zXRUpFtbpBRxG8TSdpX0jRKJK+0v6mss8X2iJYJG+MAnAfqOV9GRNk49J0dT6X4L+knwEcyMcuWlJ1E6OkwxjGhkcSiPxxGtLhHajNqMjVobqslRavoy405u30TVweGKS3SOd5HVxWXaujXrs/0MNLtnnss3Obk+2xpjp4sqyrgfGJyNNmeGR1tNmjOF+5dMMUeCOMmhkEnyXkivYfZMZ5RaCgqZHFt8jVEv2MMxKx+NNPgTBcmrFG0L0SNGFtdmzDDcZ8GJyao6mPGlFfJy66deedo8MdsQ7a6JD4Cpvo8/V16Oech2OSlGn7DIxS6M8INO2aU7SObpBqIe0X8DMfZG8Fj4ka8fKM79hmOa6MUaL5RowtPhmZVSofBcJk1uG7futDcb4BxNONMZGD9jFrRkHYdWwYfbwxkeTK4pwCgq4G41aSClCuSVrALsYuha7Gx6RlcSE2nQ3cKrkNKlZKYYlasPDD7wMcr4OhotPvcWRXQ8ZhUor+DdPHtQvTQ+mOvfwVgkkYfcHLDXI7TxDRmnbjRqlW0TtLjMgkoyJCTjIbHbIrND7QNGLIpRLlGjFCUsZtwT+rHa+wKjLaEnuRMmNxATp2BcoUUuxsWpEkgAcFJcAOLj12M6DSTVgJjJ+/ZbfBWRU7KiwQSj7k3VwUuwMnYxTHMKEzPV9Fxk4vkaNM47hcsddFwnu4HLkBOOD9zXie0qGPmxko0A/HOxiVqzHGW12OhlS7APJG0ZssaNW5SXAE1aYGW7iKatsbOLvgDa75AXVFxCcQZprlBTISoapWjLjl91Mcmk+AJOPApOnQ+TtCmrBrTidouV3wJxS28GhO42ELkm1yJapj5OhbavkAYsMG42W+7AJrgBx4JvXQS6AU7skew5gx7AKIdWA1wUm4sAoRqTDtA3fISAgEobgyAI2uEi5SHSqRmyQM9fkGfTvbI2GL+41YWcPHf+Y632fEIvHEkjpgkZA9Sv5CiVk4T/AIIG4Hbr5DlHbJCtPLo1S5jZRUWZ8n/qBSl9yAzu5WBY/F+0RjfBoxgL/uYx9C837kHD9hQMi5/dCipBR/aShGN7MlGiXLsyZnUrNGKe6AF5P2mXKrRsfKozZVV/kmDPifNGhcoyp7clG7DygUqqZcQsqqQF0UNfQqYUXdgtWBSdMO7EvhjIO0USYv3GSVgpUBafFCdRC4jkE1aImuVsqyOP2mvJjqQEsdoYrNi4maoiHjqQ+HQDF0Ly9sYnwVJWrKMq/cjQlVMTljTsPG/sCVqj+1FPsGEg2+AgZB4RTlyHjZBpLQEWNirNBTXIUXtCkCA2X3Ew/uBh90S9u2RYNEdoQEQzSBkY86NkjNnj9oo5WpM0Xtlya9VDkySic11u0yhONfJn1uiTbaiKwZdk1/J1YtZMSGaV5fVaWUV+05847Wz2GbTbrs5et8a1conO84s6eemrVCtjvjs6OXRzTaD0+kr9xlvV+N0253I6qgoKhWmgsdGiU0lZqM0nI6Vs52u1ajaQfkNRXC7ORlk5NtmbVkJ1MnOTbMyVM0yV8C5RrkjU/BQ6CAQSLCqkm1wLtrs0RS9xOdL2Ki4uysnQGJ0w27bIEXTHQdqgJq0FgjckioVn07k7RUIOCpno9FoVkhyjB5bTLD0i2ErnZFdCnafAUZfdRcotu0Z1cXiUsktqV2eg8F4Kc8kckonM8LBPVJy6s+leKeCGni41dF5ktZ7uF6XRQwxX28oZkhS6NGTLjjFts52p12KF/cdvyOY82fHjxvezyvmvIrc4xYfmPJqmoSPN5pvJJtu2zHV1rmL1WSWa7MD3Y518G6CpUKzYnKNo542HapxTfbEZMVToPFeOVMflgnC17mtRzpYSoxrg1VXBUsd0zX2TWDU4btmOS2SO08aaaMeq0/JPsYywjuLjppzmoqPudHxWillyJNXG+j3HivD6dqEpY4l1m/jy/hPTefVZY3H7T0XlfS+DDodqj9yR7jxGn0+nSUYxH+T0uPPhlwbkK/PvlNLPS5vpyiczVaLHnju2ns/XGh/p9TJo8vhe3JtkTnq8+meuZ17eI814KW6UscTz2fSTxfuifWNXpo5cf7Tg+S8VDLZ7fD5/zOnj8vx//T56xWb9p3vIeGy4pPbE5GbTTVx2yPVO5fTy3mz25+zs5mohJ5q+DuSwTj7GTPjiouT7NWpjBBbUXhxSyzS+Q8OCefLthH3o9HofF/02BTn2xKjFoNHsSb7NkoVwaHFRQrJPamXQtZdjo0Y8ycaOPqckpZE66YeHPJEXHSz1JHMzwUZNL3Ohp8m9U+xOsxtu0XDXOzLgyyj9xsyL29zPKPIw0KVEYUVTCSs1iFJWW4jHEFR5GBMkC1Q+cbFPh0MXS2rBUdrsaxUyYaPda/gbjlwZW6Dgxi62Jh450xEZcFp2TB08GXijRF3ycrFPazbgy8GolbF0QGEg27CJVoy63TxzQp9mpEat8rgUeW1OB4cn+TVos0m1E6Hk9PDJjbSpnEx/6WZfyZrUegxSa7HqacafRj08rghqbomNA1eDfFuJhhiyYMsZJ38o62OS9+yajDHIty7JhrJPHHUrfFbckTVpNXLGlDMra4bM/wBOcLnDtD9HqllmsebHtf8A3fJRuWSEuYe5N4rLg2q8bMGbUajE3FwtWVK6OXIlBy+Ec3TLHLVyyx79xazzyypujXpMOx7pe/JYzXQxdIDNCxuOX2gp7ps6T8c+o52bHX3FRluNebGZHH7jvy89tiFF2SjeM6vgtdgsPH0MWUVRJRcFvXPyG0kjNjUL2l5H9OH8lt7YOT9lZg1OpTdIxY3KDLP6k6XRpSWLDf4M+ng2tz+TP5TVKMfpx7ow25/ks/1czXwZCSblK32QGIHDJODtdgEBjoabWtSSkdGE1NKSODig5zUV7npfG6V48O6XVE1cSEeLL2jI1KfQ1xS7JejCsad8G7S4nJ8mVpKqOj41WjN6anOtuHEoJNjZJKqCjEjicuq7c84LGx0V7iI8M0YGr5Odrrgouwoq2G8abtFxVMxVkMhG0W4tPgLGrQxLgmtwMLa5DrkGqYyJlTcY9OhWIdVkrUHB20bcTpGGH2yNOOe4xWjnyXi7KXJcVzZGmiI2LT+0TjlwFF8ozapksdStFLsdF3FIrZ9xm1qAXYQTVOi4ogrHBuSZ6Pw0F9JWcrx+LdkR3tNieKNoI0Z8T28GeLlFmtTuIvNjtXHslSQeKcZpIdGBjxKUTfgalHkYpaYVDMmMAuiovaaY/dERRcZbRovJADHkcJGlOM4ismIDbgmssdoOWG1mOGR4pUb4ZI5MaAVdcjYO1YvItoMZVyA2UdwNUFjyXx8lzj8ALcNyAcaYUm4sm7cgsBurgGS9y5KpEYArhlXyELkQE/wPwT6TM8VfA2MH7F0dPFTqhmSPBk00nF8mtu1YCq5KnFtcFTdMuLsAYTeN2zTGUZxtdmbJ2DjltkBpcbFTjQ6M9yoqcQMk4tvgra48se1TBmrQGeS9yRkE1QthTbtlyViYyobCSfYMSEXdouM5QyfgZFp9CcnYGmSU42LcOBWOVGiLtWEZciakNxu40wsisWlSCpOJUJbeAm6RS6CJIuDBb5IpAOi7LcQIBx7AFJpjUtyBbokZgSUS4klP7RcpUA2SAlEGGUPITr0T25224mnS9CYh4ftyHn8f+Y6326EUSUQsPQc19p1CIovNHdEtFT6ZMC8L+6vg3QVwObCW3JR0sMl9MQKmqkxeojcbG5P3AS5iwFYjTAyY3UqNWN3QgLLHgrG+Gg3yhaVMok+gU6Dn0AQKzRtNlaZPobNXEXiltmMGhJrsVmVjnyrFZOhRkzqmh2ln7A5I2gMDqVEGzL1Zn/uZpfMEZp8SLQUeAm7QCdosQLl2MxgskewDfZQT6KZRRafNFFN0wi5xBilupjI0xclUiCskPgXGHBqq4lKPPJcNZmqdFGmeO2CsXHQw1mkgVwzW8PHTE5ce12AEXUrGxd8il2MXQQUoWrBXHA7G04UKmtpA/H7DodGTDLkOc5J8I0HSAkFC3BFZQJhnyNyMyx/caf7SwNwzHGTC9sjbjNQoJRF5ImiQqYRzNXDs5uQ7OojabOTqI1OzFWM8scnyb/GzdbZdmZS4JilszJ/JmX9HYByQjJPgqE1JINK+DftGHLpISfQC0UU7qzpbEvYiS+DP1hrlarT7Me5Lo5WpzuMaR6TU4/qJo8/r9G7ZnrlqVxM+Vyk7FuPFjNXilCdUyRXRzkdIRt5KnHgfKIuURgztUwoFziCpUyhq6F5I2g10SrCMbW2QyL4DzwqNoRC72uyGG7XJ0jo+O0N5IyZfjtHulF1wd/BhjDGklRZ7Si08VCCTOZ5zCpYW0dNyUeG6OV5LPFpxTstZjys/sytDoytBarHcm0hGN7XRzdI1YJvFK0+Ts6Ly2SCScjiXZadFjPU16bL5jI8bW45Oo8jObf3GSGS1QGaLu0W2mLy5ZTlbYEewYP2YUk+0AQUVaoCLd0wrppFQrPh/uDwS3R2jpR3RM1OEgBy42pNgLm0bI1ONt9iZ46kyJhC44+Td43Q/1OSpLgDS6WeaaqPFnrvAePWKpSSE2m4VofCRwQ3Jd8m/T/6M0vg7sMUXjo5mv07xy3o65jm06fVqIvyPnMWHTSTkrPPeT8itNjdPk8h5Xyk88mt7on2rUg/VHk467UM83nhUuhmaUpTD3Ka5DV/AaeacdsgNRg+OQpxcZBxe6NG4ywZsEJ4/ujE4HkfGQlJuOM9PmhtEZscZI68d2Vz68c6eI1Hi+H9vseb8npXiy0fT8umipW1wcLz/AIlZoueOPSs9nPkjyeTw2enmvT+PTY6c4/d7M6eskpddJHFmsulm4TTSsbj1e5U7o6yvLfZuRWzLqGn/AING9SXDOf5BvHyaMC4Rd2+SRwpswQ+vlk3G0h2P+oxTbttBW+H+mueBc9Um6sqOpjODjPiRzNXNqTafBqMt09s+UJyR4MOHVOL5N+OSyY7LgUlTCJLiVETAhCWVdFxNVN0hE3bGTdicjoYaFuirsqUuAL5KomrIlRcZcAydmaDi6GRlwZ7LiyYutKk/Y0YJUlfwY4P3sYpt9CFdbT5vtRpUt3JycU2lyacWdWio3MtdC4ZIyVhxmvb5ADOk4Uzz3kYNZk18noNRP7bs42aEsuW/ayVqNWi/9JGpCcEVCKG3fJlRrobiy19r6Mz7JF1IDZJR/tQqShvtr7kXhn7Dtik7qwFqU0m7FzzxqsisbODRk1UeCxDcebS020k/YN6vDSVo5TTsdg00ppz+Co7eGcckFQxLk5Ol1DwZVjl0zqqUZIspYqUftcqM2ZRlzXJr52ic2Nbtx247cO+GKP2k9hsoC6O8rjYuMUWl/wBpVMbiGrIq1SC4fZUlcgdTkWOD/glVz/NalY0oQl3wYtIpZGm+hGqU82ouXVm7TpY8Vs5105h2oyrFi4ODqpvJNt/Js1uXfddHPn+4y2FdhLsi7LIIQg7SYXlyJGbVdLw+lUpb2jrarLHFj2r4omjxLBhXzQGSKyzbZirImkX+nYTyXLaL1GRYcW1PloXpm65bpmdVpSlKcVE7GhjsjRl8fii4pnThFLpGddOYdH9oSAiMhyzNrtIZHHZJR20xuNcFyjuMa2LBK4jlEzxjsZohkukZtXBpUMRVNq0U00YDoRsqcaLxD0lJE1rCsEvY2Y0mjP8ASrkbhdSomtQ/ZaAb+lIfj5Vkz41KJmqPFPdQ+KowY90GjfhlvXJmtHYq4G7UxEeOTRglFr8mVRRoZCV8EfLaEybiyVY0MmNXOvkXhnuRu0mPdLiPNkWuj4zDVM7WOH2mXQYXHHya91cBnSci2yG4pJlNqRILkUhn0ovmiJ7R2Lj9wGox2rCjjkUi8kDNF7ZGrHNOJBnuUZF9jsmNC9oExycfcdu3ISlG+AuYl0XKNgwySxyGRe4HJG+Bo04ZrIg3i4MGNvHI2Ycu5AxUoNO12HCbXD7LkBJe/uAWZbkKVxfIyLDyRuIXQRakgWqlYDuDY1PcgFSBqxko8lNEAVRqwdiscdzo14IUi4GrGuyXKL/AaVRBl2UDLu2RNewxK0KnGiAJyAvkJlNWBSk7VGzDkclTZljEPmID80LdiJ9miGTdGrF5YgIasGSDkqZIte4C4KmU1zZcu+CiWrqozqQzdvFuN8khcXQgbtoKHBUXwVJ07KhtWSvYHFKx3XAGfJGm0APyNWLaQCmXHsuSBJofDokpCoyaCbsugtxF2BEMC5A2XKQAF0HuVAxaJkj9pnv0f1mwu+x+zizNhNmOLli7PP47/wAu3U/TdPKW0fuuJn0/TGHZFltWmCmMXQGTLGnfwbNI7xiMqGaTh0ZgbkFy/ax80JnxwUZpcSNGJ8GfL2NwPihBpiwMnYUQcnTKI/2i12GlaBkqYBxViMn2ysbGXIGoVuyBuJ3Eua+0Xpn9tDX0BlfTErjKjRk4kIyL7kxg0wl9tCdQnVomG1Ow87tMUJ08ndM0NUZsbSmr4NL6RIKaskI8lkRQTXAAx9C5FFlNWin0En7ADj4ZJr3KfExlWuCFTE+CpJ7rLgqYc1xZqMiim1YeOHIvBLmjREC3jTRl1eL7WbV0BmjcGX2ONVOgkHnxNO0Dj7MUFi/cMyQtWLfDsapbo9lwJj9sjRDkRL9w3DJXVoo0QSoDMuA4smVWuAMc24yNWD7ombIM0uT8jQ7JHbKzTje7GJfMS9PPnazRjRErOSMiT+6JdRjk9yaZg1cOzdmW2YjPHdFmKscuUeSn3wNzraxJgdDQ5NyUWb4o42mybJpHWwzTh2alSmPoquSJ8kn2jYqSQjPp4z5HxVsPb+CVHA8h4yM4tpcnEyaWUG00+Pwe8WKMlVHN8h46LlaRi8NTqx46ca4oVI72s8c4ttJ/7HLz6aUX0zFljc6YZq0IlHa7RsnBrsXONozrWkwdjYgRjQVO1QB7N6qhmDx8nJSd8Gvx+lcmm0zsLTJQLjNuM+kxxhFI2f2/wZpfZLnijPqtYscWrG4m6X5bO4RpM4s9Q5S5YzV5pZb57MFuM6JrUjROO5HP1EHGfB0McrQvPj3K6C6z4ZWqbHSXHBlr6c6NOOVoYik3fY1cw5YLj7kvoqaXJUwoPgt8uymqCDfZRUXaI+wDhPaDkjfJF0WnaoBeOW2VGzT6aWdqvdmVYJ5MkVGN8nsPA+MaxxlOI5ml/CvFeNUKbXJ3NPCOJ1+R6wRx80VtTZ1kxz9tUMioyeY1EI4GrV0Ly6n6EXfSPM+b8qsk5RixelkcDzuonPPJXwziZI/lHV16+p9y5MeOPP3V/sc25+OblxvnkSm4P7mdfNplVmHUYPwaKtQ+pHszTUscvcLDOUJc8fyaMm3JC/c3GcI/fj5M+SLT6GJuMqfRbqXualGaeNyTM04XcX0b3BoVlhzdF1LNeV894dZIvJCLfvwjyWo0mXTzaadfB9SnFPhrs5XlPF48iclFO/hHp48v8ePzeD+x89jkp0Bqn9Vc9Hb13hZxlKUFS/g4+qwTwSqVnonW+nkvNnsOCMElwMkk+BcGq6CUjpKjLqMPDa7Odl5bi+ztyScXZz9Vpk25JGmXMcKlZr0mXb9ovauU+xM24O0XR1Wt3IG2nYrRanclGXZqypVxwAhgt0BO1LkFyLqYjfIubsNy+RcpIauFzTF9MY2C0NFJlp2UWuyA6ropsZEFxVsVYFMZBvchdUwk6IrTfyXGbSpGZ5G+B2Nquy6mNmLK1Hkaszsxp8BwkTRqlPcuQVGPaQEZBKQtUxFroXuCT4MgiFEthoSk0atLl9mYtzLjNqadhHUck+GIz4lJcExT3oKyxGSeCmuGMgtkHfHBqStcorJjUoNUUcDV5JvK3F9Pg63jNV9WG2X7jDnw1N3wKjPJgmp4lddr5KlemSk4XFdAuO7sVpszniTTavsf/ZuLGOmWafKp0J2/cbMkeLESidpXHAFJPcXJENaYK3GL5OZqM31cjgm2O1+pcU4R7MmnqMt75bGmC/p4x+6XZk1edJ7U0P12qUU0mjjZJucm2zNrcMy5L6EN8kIZWLRZF0QlVcVuaSO/4bRKMFORg8VpfqTUnF8M9DxixpUlwZtWJmaUdqAS2x3PgmJ7m5Mz+T1GyKhExa1GXV5N+Sl8nQ8fheRR4dHK00XkyJv5PT+MxKMFwYrXLVpsOyNI1Q54ChFNcE27XZztd+eRNUi49hQ+9chOFLhEreG4nwPgrMsLS+B2KVPlmKshrjZcYUw8f7QqbM1RY5cUFsvlAQj8jsbrgipGNDsZIxT6aDjB+wrUNx0+GR40naJBNDGvcxa1F43SodBprkzpq+R8WmuCApY0+g4LaugsTVB1fJG8Xjla54IntfALVMPHVdmVjTikmrbJOO5CU6YyEr4M1cBCLhk4+T0XiMVpP5OTpsP1Mi4PTeKwrHBJ8ElS1uhGoJASQ6SAKySlLcOx38ItRsbjh+Bq6objamqYEkSL2kipmw1yhSe01pqUexGaFgFjyp9kmr6Ms04u7G4c6fEuP5BiR+2Q1tOJeSCa4FrjgCRntkGpRkLlFMi+0GDlBFRk4sKD3FziqLpp+GakuWhkorswRltZpw5t3DYMM6Di/kKSUlaFN7eHwBeaCl12K2uLHRkimlIKBSXyUy5xovGk5U2AeCP+5twxSQiMOmuTTi4VMsDKVCcnHI2XQDSaotClMJJSFzg0+AYzadMyDyY/cW3Q5SsGeO+UwAgxlprsS/tdFbqAcklI0Ra20ZIysNZK9wGzgn0jPOLXszRDJfuFKKlEDA+y64GZsVdIUiWCkqYYJAL65Jvt0yIGUXdjQcbTtDlJuP5Myk0Mjk/JQwF9lSkUuUBJNFRLohBUikFa+Qk40BUQp9ID3JJgQOCvsHG1Y6KKK2Q/BcnFATYuUr7J16J7ZcP7jbp37GLGjTjltkjyeL/Lvf2tONU+QgVIM76yoYuhT7GQ6GgJ9obp0rE5r7ovBPlWQbZ/tM2U1R5hZnzJWUZ8itcAYp1IfGmmqozRVZGQboO0mE1aoDC1t7Ds0Ajd0BkTvstP7y8y9wFRtTTHZlcLEt1yMjJShVkoHTvmmaWZIqp8Glu6EGfN7ipK42PyqxKvlDQUVwqCaTXIOMNe4GbUrbLckNwy3QQGqi3AXpZU0rINZAZumUnwUGi2uBcXyM9igGuS0SXZI9gVki6ui8L4phyVoXF7ZkDqp9BS5hwTuNki/YqFY21M2QdxMs1Tsfhl9o0Ni6JN3wLc6YUHZZUZdXjdWjLjj9x1MsFJMxZIbJEoHJC4C8Vrg2Y4KcfkTkx7ZgKkio0pDpR46M2WLUrQ0bcTXHKGt/aZMDHQlbplCcwnFKpcmjNEzzW2RKN2KW6JVOOS74F6eQ3IalNaIchsVppXGn2G2yoVmhaZmceGmbZJ/BkyfvJYMGqh3wY5KmdTPG0zFkgZxSOa4OjoZ3BRfZhquEM005QzfgkHUXDGpbkZ4TuI7E+UjaCiqYTfwR9Ar9xQzG+Rzxqf5ERavs1YPYozz0UZ8bTHqfFRf9qO0nTXuPhjjNXRMia8RrPDSptR4/g42fQTxtpxa/wfUMmmhKNbUc7VeJx5G/tM3xrOsfM8mCUG+GN0mn3u2j13kPB1FtI5uLQTxypI5XmxudJo8KikbHSgMwaXIl0K10Z44NFk/Et2uX5TLGCb9zz2pzylN8nQ8lkk9yZypLkxmtyJCTYOSPNhRD22iDPik1Kma4xUkZMyceUh2myWlbKF6rDXNGfE6fPB08kVOJhzQcZdFDo/dEGSa9isMn0zQ4qSuwzWVOiN2Xlx10xUJU6ZAyKaqvc0Q08pQ3NMPQ4JZZJrlHYngWPT1XsXE159qnXuU7i00uw88duW0gbtBrHY8HGE5x3JcHtdE8UIpcLg+caTUywT4dcnb0/lZNJuReesZs17LUTxqD5OZn1UIJ1Ln+Th6jy8mq3Po5ubXZJzvdwa+6Tl0PL6+1KMZf8AJ5rPklKXLNGXJLI3bESgZt1uTA3cabM84tcoc017BKCnGlyEKx/fGmKy4G/ZjZJw9hq+40OPqNI0rS4EYJOE9sjuzhGScTmanT7J7kmWJjJqMfukKh3yanzGmZ8kafBTFyX28CmrdGrTReSShXudnF4KWbEpRGjziwuU0oq23wdN+Ezf0aySj2vg9L6c9N1qYvMt3PFo9XqPFOGFR2RcV+CbR8L8loXjm4yj7/BxPJ+IxajFcYco+u+q/D4Zwc4wqS+EeBzYngyyg06s7ePy1y78c6fNfIePzaXI/se0xXR9L8loceoxuknx8HlPI+HcW1CP/B7PH5deHy+G8+nn918FNJqn0MzaeeKbTi+PwLm9vD7+Dvrz45mqx7c329CNVjSimdDNBzlwhOrxLYXTHP08mpqjsJSeFOSZzNNjvKlXud1wvEo/BuVHNzx4QhqmbcuNqTTM+SDVugEXYLVl07IgFtFUxjRTTACrCjSJT+CJAX30XDh8okVT5QyKtgVKCfKAprtGhRvpEeO/Yis3uHF0wpwcfYXbsYp6YzG+DNGXIaa+SDSpK+wlL8meLpF76A1RfuFZmx5OaG7kRcNsvcLUuC9yCjbtFA2WpL4AdpsrUtvsboNP2s5cZ1KzdpJxkv3AsaiJp+5V8p/4A1Eo43aa6LqYVqsTk7STOfqNuPtoPU6jLkf0o3z7oGGhUleRt/5H2TGfTeW+hPbJXH5PQ6TPj1OJZIyTX4Zw82j0/wAIPS41hf2S/wAWXUsd1tS4tUZ88tvuDiyNJMz63KnHs3OmLyapqT7QvU5VCDMMc6UuGVnz713Zfun1ZM2XJPK5OLr+CPUNQpRY3G906a4NKwwlD9qH2T6uHnnKcubF7X8HeWhxvmkT+hj7JD7GOBtIlydfL42VtoHD4uU5U7Vj7LHM5GafDKc0qfJ6DT+Hxxdz5SN0dJhgvtxqvkn2WRl8fh+jiVxDyNzn+BmVqPEReNbblLozq4qctke+Tk6zI8mQ0+Rzu9seBeg0sss02rMWq3+E0u6pSR6PHiUYqhHj9MseJdG6MeKOfTrxymPj3HNJxsW40rLxy9mZd4OPDHx5QuK3DIcPkza0Jrgm1+waVhbTNoLBaqzSqfujPFDsSIuGRiMUSoqhkaZKuJjtMfFiadjMadktakOQfsBFWNiku0ZrWFuPH5Dxv2Yzam7I4L2IYZBcccjoNUIxNrh8DY9kv40bKKaEtNS/A9d8hSxoxa1C07Dgn7AuNfwaNHDdKmZtK6XjIO02jv4HSSZg0OBKKpG+MX01wWM2tkZqvkGrdiVLbx7DsE1Jgw/FDhDVEqAafJUZ8txBTNGRKXsZclw9iYsMTJJgQmn2VKRFXOKku+TPkxyXKsdjdS5HXGUQaVgze0/+RklxaFZMafXBIZdv2yfAXBxCpPiycNWkVyua6AtLZ+Ak93uS1OPPYL+3oGLlFJ2DJOK3IKM77CqxoPTZ/Z/8miajNWYXFxtrsvHncWk2XTGiScWFGQUXHJC00BNUBblbDjFdiV2aMf5Afg7V9DpxVXFgY0mqGXt9jQCLalTClVWHKMZK4vkW00xQDdewEsafK7GSr3K3KLMhLuIUZlzp9IVNNdAHkhfKFNNOmNwzriQcop8gZ+UT3CyLngABkJ7R0cqfFmW18k97QG501XZnzY/gmLJTpsc2n+QMf4Za6G5cavckKi3dMYJa+S9y6ZTjyTaMFuKfQuScXwhsVRbimAEZbuA0ml0xcltlaChl4SaAKn8Asb2hWRMUA3yEuUgXC1dkja4IDRclZEyACm1IbHKDSBoBr+6IuSJGTCaROvR/WfGg5NKIMCKG6J5+f8u1v6fpZ7+0aafwYtLxl2nQfR0iEzTsbj6BcfyHjToAcqe0TB1I1zX2GKfEy4OjhknjqxWbsHSySpNh5mgEmfInHJfyaFTkK1a6aIG4HdD0rMunkaYOygZKpWXJ3AvJ0SKuFFCXTiVBrrojX3NAu0yBkf3Do8ozRmvk0YnaKKmkIaqRpkrFTVEoW21JfkK+QZL3Lj8sguVODT9zDBOGo/DOg1GuzDqouMlJAbJRtWD7Ewy3Q7C+RAC4kNXQp/uGQ6KI1ZXuH7C58MoZfAE1zZISsKSbXAB4XaoKqYnA2p0aJ9hAzVomB09rLb4A6lZDT5x9yYqUiKW5ASbjPjo1EaeGZtTFWaIdCtUm1wMA6VpOqGarGnHchOm/dRucbxtMZoyYsSnCxWbAjRiltltDyRVEHOxwcZUNWOSlaCnGp2jTjimuCyDLki/gx50/g7KxJ9mbUadfAsGLTpmpxbXAEIpOjRFcWWFIxScMnLo12qtMRmiquuSsc+KKh92Z9RFdobFgZhf0Zqvsz5oLk0P9wGSPDM1Y5s+JUFF88B54c2heNrdVkwdDTcxVs1QVcmHBNJpWbcbTXZqJTb4AcuSnakW1aKJjfJuwftRigqZswv7SxK0xS7sfhszRtmnFcVYSGxlyNSTXRnUubHRfACsmFT7iZJ6DHv8A2o6lfbYqS5GErEtJGMbUTn+Q0X1IP7eTszlXAmSUl1ZMi6+d+b8bOMm0ee1MHGVfB9S1+ijki7R47zfh5RnKUVwcuuLPTpz081Br5GLtFZ8MsU3uRUH8mGl5IWroRG4S+DdGq+RefGqtICY5WDmx3GwIPbwOhK1yBj/bLkfimis2P3oUm0wmNGSKkrE49PLJOkjVpIvLLY0drTeOjBJ1yM1L+B8XpFDGr7H65Vj/AMD4R2C9Z92Bm8xj3XmNV+5iE2P1n72hK6MOkVkXuFhyNOm2iJXwBki4u/YK0bnJdg/5F4J87bHuPv7CfoUyEyNVRIc9lxnVOCaDx1H2ChVcotpIuBOeF9IRBNdmmUheSPwNArnorNjU49AQm06ZoXK4Lo5GfHUnwKWFz4SZ1MuDdfBs8X42UpJyRZdCPEeO5jKSPWaDHBYttFabRxxwqkMivpsVnXS0ChBpqrO7ppRy43GVHmMOVpX8A5/MLS/30NCvX0MOm00ppq/wfJPINZckpJHrvWPm/wCuUsKlafueNlH2bfJebFk/CISa4F6jTxmr2o0SxcWFjaf2yO/Nxjqb+OBq/GY8vUFZ5/X+HnHJJ1x/B73LjSd0YtRp4zvjk7ceX9efvwR8+y6CULaTOZro7Vta5PoOp0KbfB5bz3jpQm5JcHonUrydeP6vN6OFahNrg7EHfaMmHEoS5Nkao6yuVheeCadHOndtSR1JGbPiUlaXJdRzMi5tIA1ThTpiZwd9F0LqyUF0U1dASibRkI/JdJALroZCPulbLjG/axsIv4ALBj4+7sP6aTJDhjXTGBGTGmInh4fBvUVQEoq6JV1ypwafTBtpnTniVdWZcuHm0gEPJwFv47AywcX0wU+DKw/HNX2NU6/gyKSXuGsl8BWqORWMjJPkyQfI1SphWhtX2DJ10Jc+eynNk1TN5o0ORxyU+mYtwWObU00NSu622rT4Mmsy0qsbhneD8mLWt90Ki9HU8ls05sjvbEw6DKlOvc3QjeXkQZNTg1GSFwSTMT0+sxSTcZM9JGCUeg1jT7SZUrg6XyM8ctuWL/yaJSx6iO6Mkn8G3W6HHlX7Un8o89rMWbSZLi3tNT9Rrlp6lxZez2A0eujkjtnxI0wg5O/YqVWLF+DXGCqiYoKhm0IBxpcEi0hj6YuggtyfSHYY9OkJhE04qSCmoVlntTQbkkuzJmncqQUE3uyJewWqnDFhr3oiSitzMOaU9Rk2x59jNql6XFLV5uOeT0uh0SxY0q5M/idJHDBOSVs7sIpwTqjGt886ViW3h9D40uSnFEXwYtdueTGt0aoCMKYyCYbjwZbkXjXwFJcoUpbXyPj93RmqKCHxjaAxx56NOOHBlQKPwGk17BbaLVe5NakFB2NSoXBfA5dE1cFFJjYxoTF0x+NqXuSqZBB07CjENRvoy0GKsOMbRIqg49k1cDKFIuD5G7U0UoIlq4OK3O7DdpUDBUxkqozVCrkl0btBi+7oxYFc9p6DxuFUm0ZK6GmqONGhOzPOLS46KhlcXTdFYaWrC08HF37A4JKbXPJtx41QUcGqQYhJwlz0OUovphAu0BkSn+R81wKaroLGPJFxkFa+R+XGpGbItpFNpEboCMy3ZNXDLTFZYX0HEPhoqaTiyOD2t8D41NdmfJjr2LxTcXQU+trCUVJApqSJucQBcXGX4LjOmkPilOF+4nJBp9FwMVSXYjLBp2FGW2SQyVSiMCsGWWNmxTU0Y5QRMcnGa54Jo2xSTtmnGk6EY2pRRpxKkiwPxxpWgmrVAxnXAaa7LoGDcew+H7guicDQrNF1aRncnfJupS4YjLisgXGVrsqRSjKJd2gAXYSnx2U1QPuATZT5LW2uSqUen2AuSKTYTKSYFxfNjVN0JXYxAMUrXILiuykF27AXK0yk+RslaES4dAMtfJcRG6nyMi7RJQc1fImfHQ2LsGcSi8c3STLydC41YbUmvwKAtl2U+HREQH7FWyoy55CoCkwrXyA+CR7AZQE7QUWTIZ69E9lYhsEl2Kw9WHfJz4n/AC632l7MqkkbYScoWY8i9zRpneNJGpA0KDYIURgZLmBjzKpo1WzNqE7sUFifuPlzEzYnwPu0ACVF54XjXBH1wOrdj/IwYcTqVGvEzFK1lZpwyQg0OmgYWn+AlyibShU407F5K7Hz6ESomhUR2KdSQtJWEqtDRq9rF5OehkeY2BPhcAJk0VFr5Ay2DBOuxg0qn7idVBuF10Fi4lyxmRJx/BBl0knW1mhrkyXszV7GxO0ALXIUKTKYDlTAeLzLgLG7Rcl8mhkxzanRshyjHkWzJfsPwTtdkDdtSGO2rBdvkKHwUUimXJc8FUyJhmJ0XlV8oDGO23HgugMMm3QeZ8CYvblofONouoRjdTs343uj/gwyjtNGGbqgFZo7cqaHdwBzrcr9wcb+2mAORcWM00vYqauIvE3GQG+NAZ4XEkZoO0yjkzW2de5s06uIrV46luoZpZL5CCzY01wjNGNM6EUpCs2JRZrAhcIW6fY6UfwKlEgy6h1K0Ve6IzLG07+DPhTU2n0SgMseGYqcZnTzR4MWWPNmaqscmmmbsE+DAnwadPJNpWJcSt25Ohi6EQHblVWbgtd9GjTzrhozxasZdclSt0Gh8ZWqsx4ZblRox/yEPUX2Mg/ZkxTSj8uhbbcwlak7VAyVsPGvsEzlUgF54tewGOq5Gykpe5nyvb10FBqK6+Tna7BHJBpJcmyUrfIrK/tr5JR47y3jE7pX8HEy6GeOXTPcamKbqSMGo0kZ8pJHLrluV5NwcO1wWkpKjvZPHxmqaMuXxssauKbMNSuNkxU+hdNS6Onl08lF92YZ4Zbqomkqk01yAsO+fCDxxayU06OzotGmlLaVbSfG6VQam0egxU8fRnhgUVwug45Njr2OnLnf0GeO1HJ1+p2JxOj5HUxUHTPL63LKU2TqrIRqJ7pNoBNUDywoxZhsUOw5pSiCqT5DtFxWWcXCaaNWGe9U2DOG6P5Ax3CXPAkB5Erf8kimMcdyv5BXDoAkRU3yyAStO0XWQ5YfdwBFt8GmKT7M+eEk7TpEtC8sKdomHJ1bJJ2q9w9Lgc8ySTZB1PG6P62RPtHpsGgjDGpKNA+B0sVhi5JWdmUOK4SOkjF/XJljUWIyw5N+rg4u6MOfKoxdtWhVxg1ef6KfNHlPO6+Um1FtnS83qrbSkeezr6nb5I1I5UsrnN7+7Amr5Q/V6eUeUIi64ZqLaCLbdSFzW2Q/JFdxA4apo2lXCSyQ2+4jJjamW7hLgc/ux37mpWWPNiU1wjma7RwzQlGS5O3wuxGWEXzR047srl3xLHzrzGhnp8101EwRnXN8H0Xyfjserw241KjxnkvFTwZGkm0e3nqV4PJ47ywKYP1FZU4ShKqfAtqzo4pm+m+XVmacL5RWoUty+LH4YpxW4qMUod2gEnu6OhkxRb4EyxpdF0IdokU2+hm1sKEHfIBQjwGolxqg4xvlAXBJLnstK30WohJJMCq+CqXuEUyUDJKhE1yPl2A/4CxnnjUlz2Zp4aZtl2LmiVWGWNp1RW1p9Gp1fRTSfsRWa3aroZuYbgvgFpIKrcTn5LpEGGqsODdorgOCvhEwdPQTi47Wy/J40sdx+BOjVM35sf1cVMI8/jbhmuzsaTIpU/c5WtxSxZPhE0ep2vl0WD0qdxCizJptQpw4aZqxcrkpTGr7Mut0sc8GmlZssFln4zXj9fosmlyOUU0jR4zV7mseR1Xud7XaeObG06s8rrMUtNqaiVHpsdVa6LtGPxmZ5MKs1yVcgxJv7X/Bi0mqjl1E8bVbTZ2jE9E453khxbBjowcUrZJZPdAYcEmlbNMMKXYMZpPI1xFi0mpXLhm6W1KqM2ZLmiWhOolcdqNHidDzvkuSaXT73bR19PDbFJI5261IbHFHb8DsUqW1i0+OSfwYrvxMa0k0U0vYXhyNqn2PUW6aRmuiY391fgao/PQCj91hxb6ZlYrLi3dEw3GXK4HwVjfpXHhcmaqWqTQ/DIzxTXDQ2P28k1qH1ZNiZUZbkh2KNktUCTQ6EeCpQpdBYmvczqo4/guNwY2KTLcEwuHY5XEbB1wZ8fHA23ZlrD+H0RIHFJe41r3XQqpD8lza9il0V7mVMhL5fIxK+DO1JdIfp5NumiDXpdPbujv6KO2Ksx6DGnFOjpwilFURKbttCc+G1x2Og+AnJbgFaNOEufY6uJqkzPhxqStIfW2KCaOcUxLe0OE7dNkyxTXAMDHMnwMfKtHO1O7G7jYek1O77ZPkzo1SZnySXuPXPQOWCfXJVZ4J2NsFJLstquyYauy4sAJNJcjVwbW4XLE+0FFjYlCYWu2OX3FSigE3F3YDVJw4GKUZpJ9iL3chQdNDReaCTtAKVOjQmp8C8mOuUhoG0+AXBkTqXIaab7AZgbjVnSwvdFGDHHczXj+1dlGjaDvp0HikmqYMoc2BadhrlcCG2gozrsBvTLXPYNqXKCQC8kKV0Znw+jbfakLy47VpAIg1J88BTxpcopwqvYtypUwE3yThhOm+AW0mBKKlH5ZafJb5AS00+A1KkE4P4AlFp9AEpJ9l7vgWWgGwmmqbKlFWClSsvcArUYrVp8isOSUJuEl0alyDkxR79zNgkZJvgLvgzpSi/wADoZFSLBJw4+AceRp7ZdIamplbIvvgoqaTVr3Eu12Oitr+S5xTVjAmIxMW7TCixgJxsqKa9g0Xz8DE0JJNkoGTZOvyLL+laWW6I1fuEabiPBrxbWrs4cX/AJjpfaT6GaOS37WzPmlzSC00qmueTeq6E1RUSN3EpMoMVqF9odgZncSUIxyV1ZoX7TDFtZTZFvaiaDim3wPgmoiMTqXJoi0+Cwc/Vx2z6JgkaNZC1aMmN1KmQb8cukHJ8CsfNNdDJftKFztoS4s0RaboCaogR0+S3wrByWXHlUBowTuNBSr3M+OW18mi01dl0IyrhiIOpUa5xtGOf2zFD0ubGP8AaJjLgbB2mQZdVGnaH4JXADUK0wdNfTAdJpC3z0HmXAjDKpNNgaMTpUN7XImPfA5Fgz6mPHCA08qdM0ZVaMquM+Sf0b4u4hRTF4XcRl80UWwZPgPiuewJlFRf3GjHLgyrjkdjdrgAcy+7ch2F2kLydE08qlTCG5EDidSoOXPQqT2zTGo0TVwMsuMlWasb3xE6iDXJQdfbYnJaYeGVxKyq1YB4ZbjRFsyad80a4osAaiClEy6dtTo6NRlHsw5Y/TzWMMbMYWVbl0KxStDbRqIV9Nv2AnjrtGjp8dAT5YGPJivpGTPBY3fR1tlrgy6zDuj0LBh4lHgRlx8Pg248NRaLemcuKMYORJU6GYLTs16jTbeaF44IYGQk6LyZGo2Wo0gXHdwagbp5OVGp8xM2GLguR8XZUrRpOzXHhmTT8MfbbtBGuCsOUNqtisE2pKzVnmpY+ComKaaqyZYfbdGXDOW+mbZ84xg5eVyhNu+C45FOJWtUknSMOPK4ypsLGnJ9r5AlyrDnU4JoQ50mmSjBqbeRiZfA7WNKV2ZJSdmKoow+6zbgxwyR2tIx4nZs01qSZJFZdT4xSk6XBkl4ZSlwj08FvQ3Dgjv5Rr6QeW//AGfSSlXIyGl+kqaqj2EsMFCqOV5DTrlpEvOGuFOKVnM8jm+nF7XydLXvZBnnPIZXktWc+riyax5dZKdpszZU2roTl/053Y2GVSRhufjP+18jcdNF5oqr9xcOH2VTJx5KdBdpUC4uyg4u1wBOP3WwsfYU6YFYpc0TJ+60JlcZWPx1OkAEWXIrInBl4+QBUmuxripx4FziFhlyRMI+nLfTR3/E6SKalwzmxgnPd7G7S6v6Tp8II9Ro2sapdHQjKMvdHmYeQW32Dh5aONVuN6zju6xxcOfg8Z57WfSk1F+50dX5TfD7Z3aPMeUk80m2+ydVqRizZnlbt8mfb91krZKvYdCMZIS6uF5cSyY3wcrU4HBtpHaScbF5sUZw6No4ST6oji48tG2eBKXQGTDa4LKMWWKkhSltdWasuPY+TNlg63JcG9TFzVqxUvgZjt/uBmueC6gVSMuu0eLKm6TZpb9vcLHCc5bUrvg3z3Yx1xOvbxfkvFXOW1HA1ely4ZNSi0fUNboJRjcoUzja7x+PUQcdq3Hp48zxeXwWenzqSSfIcWdbyfh54cknFOzkyjLG6meiXXm65vK9xJU0DZDWsh2ckqggopt9F0BFN+wyPCGOPHAunfIBxCplRTCYA0QuymxQMq9wJUHJX0LkiLANi8jvoY7S6Fy7ClbG+Smq4G+wEou+jIF9C2nY2n8EUXQUqmVTGSTTJt4sBaTfQ3FCW5BY0l7GjFFXZYHaWLs2xfFCMUaVjotIqMmuxqabatnEzwcJcHpJwUk/ycrX4KfESVYz6PVvG0uaO7pdVGUTzTxuI/TZZ45d8EHqVlvotTXyc3T6ndHs2QnF9M1EsMm2+jhecxR37l2dbNqIwT5OXnn9edPlBMH4l1BJI3TZn0eJQXBt2poLheP2RpjFUuORcIfA1KvcaYu6/BabFuXJalwS9H1BlbsTFPJPavcvNK7Q/RYG1uozetakbNLh2QRojadIvCvt/gOvcy3Ii5X5LUXZSHRrb+TNdZBxiq47NGJrqzIm0+ehuOXwZabYwXZf00DglffwaE0qM32EpOLNOCa6KnBSjaFY04yMrjbPGpK0haV3FjMU+VfQebGmlJcEahGOLjP8GzBVGWL5p9j8bcfbszVjTKNoUovcaMS+oqD+iomNawmDHR/byC4JPgKF1yNaxEuRsXzRUEM28AXV8xQcZNKmgYcKmXauyWrg7/2C28WhbafCGx6ozqqr7TTocLc9yQGOCk0djxuBJLghW/RwqC4o1WlwDjiox4I+BWYON9pcDYR3NWLwzV0zTFJ9BTcT2qkMUrVMVFNEfHTCYJqnYyLUkJjJN1YxfagqsmOM1TRzs+CWKe6PRvc/ySajONMziT8I0+RuPI1SvoS8bj0LnJx9xrWNLRfG3kXppqStsPL1aKYGn2SXIEcyqn2WnZkXFV7hxmwH0CrsujSnfYM0BGTGpppWUL5XA6KUl3yDJWgIvZIBkW4SsdGe5UxcWpIrlMCZI82gI/uHwW50w46fm0BeJ0rRqg1JCI42uKoJbocoo0JtB7+OREcjfYVgM7I42iscq7GKSAGCkhsQFNWW2BMl+xI5K4kXGn2Vkx2lT6AmRWrSMs7voanKF7uiSipdMBEZOL6CnUuUXkx0hUXQoii0+QpXXASZHTQAwyPphtWvyKcH2UptOmKKfD5K5v8AATW59gzg1wSAlLiindi02mGnZQUZtcBxakxTj7gbpRZNGjLChahwHHIpJWWIF24P8DYtPoCVNFY7uig3wX30W1YO2gFZFTdgxfI6Udy5EZIyi7oBsZB2IjMbFprgIKypIj4Kk+CdegnT19K/cKMmnS6F4r+jwHif3cnn4/w7X2jb3ch4v3pi8nE+RuPo2N0W3DgkWgMMrVBy4NJogZclRknwET2rLOKU7NGH7o0hOSSc6GYGkyBjSTDhNWhc7spNJgaZrfBs5suMjX5OljdxMOqhU7QsD8L+wbdqmZ9O7Q9FgW7U7QcmnECfdki7QwDJIFcMKdoCNuRBU7XKHYJNoXJfaFpXzQGiXRg1CamdCjLqI8stCsbW0bjfIiDp0PiuiC8sbVisfEh7/aJapgMf5ETX3poNy+QWm2A6C4QxMXDqgotXQDFG0Zs8Hdo1QYGePBcA6aSqn2alG42Ycb2yN2J2igSp0o26Lm0mZfISktO3jTbIDnkjHixmGVnG0Us2adzi0jqYZJMDXJWhSTU+B6pwTFZOHZUOT+0VlauwsL3KgM6oiHaaaoPLUomPBOpUbO4GoMkG1k2j5q4C88dslJdDIfdEDPGTjM2wna4MWeLUrH4XxQGuLE6uLatLkZEKUd0aLoy6Sdqma18nOm3iy0ujVhyOUewNN2hbRcZEbKiJ8Ekk+yk+Q+KsaM7glIJcINtP2F5Htf4ARqfuj0YrqdG7J1ZiyRanZKCtUDBNSsFPkZGLceBA5OxkUZ4ppj4Pg0yfB0huGT3UZ4yG4W1O2BulyuCQnb22LnJ7REZyU7KjZJ7ZWMWZ0Kn90E0LjuKDzXNcI5+bA1K0jp42iZYKUW0kSrGDE9sKZm1Ta+72Nm121QjUwuPJKOPqZOTESfI7U8ZGIuznVFCTUkdDTTi65OauzRgbsK7+mkvYeslSOZp8jik7NEcl82dJ6HRjmTXIjWNSg1RneRphOTnEDh6/TuTao4Gu0Uoy/bwexywTfKM+TTQyrlHPqaa+e67SNRdxObBuEqdn0DXeLTi0onk/LeOngyuSXBzsxqdMae5FTjSBg2uH2NfMRjWlwbSC7AbokZAFJ0FFppAyTkuBNyi6ZNJWpQUilUJFYpMZlgnG12VUaWSNorDgm30HoYt5VFrs9JpfHReLeys2vMZYOD+5UIm3F2jp+bxPHKkcptN0yWLK0afJuVe5MyaV2Z8cvpu2bYyWSFFhjLDUSqrdgZsknzbRM2LbLgB/cqJirx6h/tbYUlu5bMc1tnwacMm40yhObFdtCsbqVG5x46M2TC96aRZAaxuae1C6p07Or4/TN47a9jFr8W2bo0yw58XukZ6V0zemnFpmXJCpNoBGbApx4RhyYdrafR1ocxaFZ8K2t1yNVw80JQ5ReOpKn2bMuNNNNGfHgn9VUuC/ZMAtPKUuEdvw3jnalKPJt8PoYZMdyj9x2cWJYo8JcFlSuV5LQY54ZbkuOTxXkMDxZns+T2Xm9btTgnyeU1DeWTbNS/rPU/HL1Gnhmg06v+DzvlfCwncox5PWODi7oRlxqb5R6ufJkeXvxTp851eiyYZcxdGVw4Poer8fjywacUed1nh9spOJ358kry9+Kx52qChJI1anR5IPozfRkm7TOsrlTIu0Wl3ZUUkqCLqB5KdhEdMaBTI2RgN1wBbYD7JbI+QsC+RU1yMXwU1yFL5JTDpEpGQFEDpAtcgBJFwXyFRFQNFGh2NITEdjCtEL9hlMVBsbuTRdRSlZMqjOPKVlR+6f4DywtfaQc7Np4+yErT12jobZe8Q/pRkrSDTnv/TjwxUdZkxy7s1ajFTpoy/RT7CNOHVY881GS+42Q08P3JHEhD6esi0eixy+yJNLAxgo9DF0y0kyNL2GgsXaQyaVMTHhh7vyTVhb7KbpByXwJm31TM2qmPHLLkW1WrOtok8dQceWD4jBUVOSRvyY1u3LtGdbkDOFcoi6DhJP7ZFZI7eUg6SK2WFCLTJFt+w1J0S1oUYbo9EUaYUGkqGKG5Gb0Lx3XBqxO6T7M0U4vofFvhozbqtaj9tFSxovHNNUMjTZG5Copp0jZhlFpJiJRrkPF8mbVwzLiT5iiRj9le5MeZwmotXY6cVFb0TSQrBKWPIrujoxkpqzNhUM0X/3EqWJ37GW8aJQafRSVMKGVZEhm1AAkOgrQHHsXFtfwRcSa9wbHJKUQJQaZnVDF8mjHTEpUNxpp37EGzS425rg7+hx1FNHN8Ytyimju4YKEUBdNEatBXaLh3yRklY3utGzBxRIQQaikxqmpJlSiXjfI1pMqayTi4vci8eW3Q6dJNMzyhUrRNF5FatAxkxsUnGmVKKSChk7FzhfYZTdkxWROWOdcpGvDJThywHD6i5XIMMbi6T4KKzQe64l4ZrqQ7iuRTx7naJgZNOlQu2Mhe1Ji8sZLlIYCi3wOjYnHOLSvsanfRYGxYM42rRSfASdqgFRbi+x0WpLsCUbKiqaAdFNSTRu0/3R5MuKmuTXp1XADZY/tuhc1S5NUaqheWNooQl8B00gLcZBKafDJoqUq6JGbsk1atAd8E0PTvoNPgzxtBKY0aOUrCjK1yKhO+Brilyvc1AEo7k0InuxytdM1JAzg2uUAvcpx5Eyg93Abi4v8A7kQVTSKsLciSpq0NFJ8UypxT5RUXzyG3wAi2pDcc01TBcbZahTsQVPGt3DAaoc3wLlzyWgU/ktxTXAt3YUXxRAM1KPQzBK1ySr7K/a+ChtEpIFTdBLlWBLZNz+C6LoJqIqatcoGbklwTHNSVN8g0mUPutFNuMl8D9v4BnjTfAEi7Jk6BVrsl32Tr0T2RgVrbY3GvusDBH7ux6jzSPN4/8AMd+p+l5l9yfsHjd8IHJwqRWJ1Kjeo2adNPkdl6EwaQySuJtKCFqXI19CmmlYzHLdAyrLki1kt+4zDFppsrUVZMUroDXJXGxL7ofF3EVkRQ3BLihOrT7KxScZq+huZboBCdM03RqSrsx4vsmboyUkuBFJyr7eAMLp0xuWqFQ4kKQzLHkUq3DZO42KX7mQSXKKw8TCYMeJ2BrV1yIzKx+OSaAyIowv7ZDou0qA1EHwy8L4IHJ8cgTV9Fp8hNAZsqa5Lxuw8yuFe4rTyqW19gaFwDf3BNAU7A04+UFNXEDFJJUN3faaGGT2zNeCVxM2oXIzSsgbmvsmNqUaaTReo/YhWCT6KmrcFG9qSFLiZqkrjyZ8keeANWGVqgpxsRgfRo7QQrFKslDdRHixGROMtw5S34/8FwZValaN+H7oKvgxZE0O0k64bAfkinGgMckntvkZNmWaccgB51wLwz5oe6cTLL7Z37AdGDVWNiZcErVM0RsoxeQg/wByF6bLTp2dDU41LH0cpfbloDpwdq0SVi8EriOXIKXyHb2sjouJUXBcWxWpT28Ddz6JNWuQMONtqmKzLkZlThl/DBm0wM0VU+TXhUXwZcnfA7TyapiDRLFx0ArTo1Qe+KCjiTZplmh3Y2D5QcsVdAqNMg0xW6PIqajGRcZNcWLyW58lGjDJt17D1Dgy4eGuTdGUdoQHCKUrtAZp8iVN7gsMmtvJmzSTXRom7jRlzJpEHJ1yi22YLp0b9Y+WjnzX3HPpYZBjsTpmaLHQZFb4ZE48Mfjyexz4N2a8LtWblGyNuIyAGFpxDk0i6JkiqEP7ZWhqdklG4gR1ON0cjynj4aiElSs6uNqKplTq+CWD575HxcsM20uDHPFJK64PoHkNNDLif2qzzeq0O1tGOucPs83kh22LSo62s0bhG6s52TDP2RhuVIvihWZcWh0cUl2iskOKJVIxTpm3Bc2l2YFBqfR3/B6T6koya4E0tbPGaDlTcejv44qOLaHpsUYY6SE62axQbbo6yZHOvN+oYfczzzVSO35bULJJq7ONJO7OVutxJxtWi9NkcXTCxptUwMsXGW5dBprnBSVmLLHZLmzbpJpra3yVq8afKRRhnBONiYzcJcj4yW7awcsE+UTQ/G98EbfH6VZZ8pdnK00pRmk+rOzo8/04pouladZt02PbHg4epyb22bfJah5l2clyalXsXUwErTAkrTGy5BquWNMZ3cWHBqfAWWNq0Jx7lP8ABNaxc9Nb4Rv8f4xTSlts1eP031Uuju6TTxwpcGozWHBpv6dLikZfMaqOLE9sldHc8i4LTSaaTo8D5XLKeWStjVkcjX6meXM22BBpqgs+Jt3SM97X7nTmufRmSK6M048myNSF5MfJ01jGWUWIz6aOSLdcm1xp0yOHBudM3l53W6GMk/tOTn0C3cI9jmwpxtI5+o08XF0uTtx3+vP34pXhtdieHJVcCk7PQeX0P1Mbku0ef2yhJxl2emda8vXOIyqCktvZVo1KxifgXONMvLkUAVPfEpgWC2MbXQLjxYC18lsoqToKj7KstNNWC3yQXZLKIQXRRa6LVMC4jYoUuBuO30A+HsEuAcfHZUpUAzdtEajW/SXYnPmfsznZlLLkq+AuOjDyP1K+xm3BqIy6XH5MGm08YJGiTUY/aFaNTsmuOzBljtGLOrpsrLHfG4yT/gUc+U39aPyd7A19KNs4ssbhNOSOtpckJYlRlWiLCFxGXZUTt0uyrd0XGSWRMuX3O6RmqmNOcqRpeltIPQ4q5a7NjX3L4M1ZF6VKEFE0wVsSoOuB+F8fkzrrzPxU8Vu0TE0/tkNTYMsdfcia2DLBx5QzA1JUy403UiOLg+DNDNkQ8MkntfQOKmrD2XIzQ947XCBSadUHim4qpMY0nGw1FYvlGrGrSZjg3GXPRpxyft0Gz4pdMOWParXQMI/Ujd9DYSr7ZIxRlyJ9r2NekyRlHbNgTxu7rgX9NxluiRuNDg8WXdHpmvG45IbWuTPp25cSQ2UZQdw6JVDJfTnSTofjnaVkxff2i3jcX+DOrg6vlFdEjLmhmy1wAK3J/gcncQEvYt8Igtxsfgx73QnH9x0vHYJOauiDd4/DspnVhkvgThxVG+C26A0P5LxpticWRNJPs1440xiDimkNiuEUo2HVIYKSroZAVaCjIJg8i4ESTH7vkFpMYpS47J26CnF/yLtp8kFZotLgyyzOMqZtbi1Rj1OLi0TVh2Jp9F7vuMOGc8fZpg90uBoZkTUeBMM9OmPXMaZk1OJvldjRshLcuC5pbeTn4M7xva7OhCcZwtMaM04uMtyGYZWi8keRTWx2ho1chp0Kx5LjRdjQ3dYLsDcNxfdwA3T22jdiTSE4YJVwa8cbRrBIzaY6LU40IyRcQcc5RlyAebHXNGeSafB0YpZMdip4lfKGDHGdPkJv3BzQp8C4yalTMh1ASbTDT4CpOuCAccnZoU7SEOLTJbNQaYW+g267M+LJtY9pZINWUDmScLVGN3Y5uUXt9hkYRlGxgyJstMLJHbJlKiCcE/kj4J2BFIkplU0SS4Aq7QLXNlpBbeAFdvkOMSpIkZVwAVFNcFrlFjQFBQk7olFdFDLVloVPc6oKEuk+whvtToRmhza4G7g2k4gIxyb7DJSXsVNpdAKmCmGpc8i5/gnXonsEXTux0JbZfdfIlNNUkMabxprtHm8e/WO99m50qszYZfcapO8K+THHjJwbqN2K6NGNpw/JkxzS9hsW1Pj3LobP2RWLi0FB2mn2VHiQCtRFg4eB2diE6kBux9JAzi7Lhyk0FLk0EONMbHmNAy5YUXRBmnccvJrwyTQjPD3C0sldD0Hzi2hMlTNDEZOxRd/bQv8AuD9gOyC6tAS/cNS4FyVO2BowviwsnyJxS9h3tyWDPmjcWIxupUzXOqMcuJgaOOw0rViou4jcbTiQLmrVGV/ZkNj47M2dLsDTFpxTJITglcaG+wEi2mNjIS3QzG7LBNQk1wKwOnyaJxtGenGYGr90WIj9s+R2FpoXqKjJMph/cRWSPHAWKSaJMGFYnUqZqjLijHL7ZWacLtIIPKk4gYH2g5LihMJOOWioZmjwJh9sjVlpoytVIlo6EFcbFZUu6GaaScKJmXFlCocx4E5okg5Qlx0XldqwC08uaNkJM52B1Lk3w+SjTxtpnI1kdmVtdHStmTVw3RbFAaSdmxPg5uGW2SRvg9yuxBb5CiwaCiUWW3aJRI8tEMZNZFtNozQdnQ1MeDDWydtcBATjbKhadD3FdiMnEuAN+mdo0w4dHO0uWqN6k3FO0agekmgXht2VBs1YKfYRnWFrkCeL7rOrCEK5QmeOLkwjnQSUqHxv2CyYUnaJGKSAGcW+RUUtxqa+0zyTt0BUjNqpVH3HSdPkTlqSYHG1T+9mOaZ0NZje5uuDHlVGOvawlNWaMfRkyOuhunm5cGVbMauSN2OFRtGTCq5tGvHN1RqA4Mak6BhG+R8VwbwDjVPkbOtvAt8MtP5GDNN/dwTdfAzJDtiaala6GA0r4dGHX6eLdpI3xTfIOWKlB/JL+suDl0sZ/azDl0EVLo6+e8eVX0XKMZV0c8ajh5PHxcbic/VaOUeNtnrVji4VQtaJZX+2zN51deU0mheTJ0ek8fhjggk1RuhoIYedlCdfFxxNquPgs5w1px5YqN7kcfzuruDSORqPMSxZnicqdmfPqnqF3/uL1rU5c/JmlLI91lumrL1GJ9xFwlxTMNZDcYWSKaBxsZ2XBmhcJ2nwbYTU40zLmjxaK02RppMmiarDtnuQGFqXDs3ZUpRMGSLhNtFwVlW12hmDLaqwMlSx17iINwmnyMG2atcmLUY2nuXsbsct8eAcseKa7A58Jt8MJq1SBzY3GdovFNNE/VxcVzTGYtO8j4RMUHkktp6DxWli4pSjyWRLcTxGFQ7R2ZqKxXS4XuJeH6TuK4MXlNY8OJxV2zXpJ+uT5nXv6rxp0jz+qh9TlUbNZeVufZmwSttSVIy1mRh+ludPgy6rS7Xa6OtkxrdaXBTxrJGmdOWLHEitrGUpKzXqNNttoypV2b1MJy4rdgfKNNp8Cpwd2qNJhe1uO3jkz5cCSf5NUrUb+Co048os6xMcfVaVNcxtHn/JeLU904Rpo9pmxJroxZtMl/DO3Hk/Xl8nh1841eOeJ8xfBlc38nvdf4zDng/tuR5PyXi82GcmocHp57leTri8uVmuS7FuTjHsbKDhxJPsVkSao6SuZcM83OjbicnEyYMSTv8AJrTrouqJxYE0OjyrYM42wEqPBNoe1olNFC3FlOLSsZaLSb6qiBPLCihm35Ikr7RBSjYeP7XyFBJ9FO1JqvcBq+Qc6WywcUJOdu6H5o3j4CuRmnzQOJ/6isPND7+gNn3JolVthOXsaY490THildfg6OGa2iBf0FXtZny6Zwjuxumb40+gpRT9uCkcaWVXtyp2Lx5ZYZ/a3tOnq9LHIrUUmcme7FNrKuPwZV19JlWVcM1ro4ujlsn/AKb+1nUxTtcgM7aDg/vV/IvfyVuptmaOrj1EYwpBabL9WTVnJjOTmork62gwSilJrslakdCCaSXsOlDalJdFYaa/gZa4TujFrtJ+Kx01+Q+E6oCEfutdD9jatdmbVLlitWiJJraxybuip47+5EUna8clt6NGOSkrLjThUhSTxz5uiVZDqsZj7oqC3RTTDqkRTPpprigsVRlTJhdumaJ41KP2rka0kP8AT+5DXWRKXuZk5L7JDcb2PvszWpGvHTx7ZLkiw1y2qLx/chjfFUZawDxuKuIWJt8SReOXNMZON1KK4RLVWo1zHo2YIwyQr3/JnwNO4sdig4ZVJdGQOXDtd0Vikrrk6LiskOjDnxOLtdjRHHm17AtpokJv3ClC+URrBafG9yfsd3x8OuDm+Nip8SXJ3NNDYkGa1QTSoHIuAovhIPaVNZFGSluR0tLkU0k+/cTGC+AoQcZXEzo3xRJ88AYpOlfYfZQmSaLg7DyR4AUdvIDLLAUlYVk0MxtLsmTGpdCZugseSXuAmcNvYqUuKY/NyjPJMmELyQT6EpyxM0U66Fzip9kU3HNS6Cu+xMEkHf5QC9Tp1K3HhmfBknjk03wjbF32KzYlK37gNx5N6LkuDHhlLHk2vo34nGcaRNC4uglOJWaNPozSbjK+Ro2odgtdGfBJSiuTZgjyjUG3A1STNkK2cGHY0k0NxTa4bNB2RbnwKceR3cbXYrc1LlAFiyPG+ejXGSyQ47MfEkDBzhLhgMzQ+52Z5w5Nqe+PPYrJD3JYMquw06CcfgXLgmBkppgNMG7LUvkotJhxyOL4BXKtA+5A/wDen8lKU8f7ugYcOxkpblTNC7hkX5Fyx1fQHMJcdDoTT7GBKlT5GKMZrjsrLjvlAx3QkMAyuLqgq3LtDXsyw+JCJwlCXBAMm4+wcJKRaalHkXKDhK4gFkSsU/whiludtBSimuAEq0g4v2KcWiotJkBvgipoufMbQrcUHup8AtbnaB5abLjNpUNBRsbGaqgI0DJbW2VDrUlyBsv3LxyTXDCT5oBebGv7TNkbXZtq/dGfPFL2M938J7IiqdD8PNpimqdhw7s8/jv/ADHa+zU+dopw2ytBN1k77LyppXRoD+1pMa5VtfwJdyqTGLmPJdGuLUoplSdMXglUWkxkVudWUW4qa4EZINGqKUfYHNG1YF6WVwpjV3Rm00tuTaaZIsAzVMpdkb9iICs37bM+FvfRrkriZGnHJYo2q2gMi4GY6eMRku3yUNUbx2hL4dDtK7W1g5oVIgrGVkjaLguQpoBUPtdD1e0ztcmjE+GIBaZmzx5s1yoRnjaVCgMb+2g8b5oTH3ChL7iB0xGZWh9cC8lUAjC6kajG5bci/Jri7iSCpKw8RVWXj+1lDrdGbI+TQ3URLVgHp5XwHmhcROP7ZmnuJYE4H7Psc1wZ19uVmqMbj2UZ8kfcLC+SZFXAEHUgNS5RnypqdmnFygcsUGQxl9vIEo27DlH7OAIvigHaaTTo0y5iYoyqRshL7SwZ8lKXRSjaovP9rtl4/uVgJ2tOzZgfHJnyKhmGXNAbIKPuLzw+xkg2x01cCjizjtyM06abdIrWQ28pCtNKpElV0Cxal0wtxdQVlp0wbK3DVHkpq2Zs0U02aG7iIm+0RkmLuLQnKqdsZ+2YGo5QARbXTN2iy3Ha+znwTckOjk+lNW+GJR1Yy5o0YnRiwyvn5NUJcI3ErZCToNptGeEx8J0ggJxbQEUldjZyTRnyqXDQEm37C3JO7HRVw5RmyJ2ArLz0KSbY6SSQq1YCtVhTg+DiamDhLk9DOScaOfrcG6LfuZ6ixxJK0Xi+2VlyW2TT+QG6OerG6GRWjdgW5XZx8Ld9nR0+WlRqUrp4WqHdGHHJ9mnHPcjehqoGTqfCKdkXfI0FNLaIceR8pJoWUAmo8MCXIeSKfIvoiYya7CpK12YoSaltZ08/Ko52aNSbRiqdjTckdbSYFtUl8HJ0krq2dnT5Eo9iB2XFGWLlcnB8vUMckjr6jUqMas4fkp/VTRbVx4Dy+Fy1bmFpeqdna1+jcm3RysmKWOVVRyx0lG6aqjHli45L9jUipQjJdcjDWfG/yPi0Zci2BxkTVxqlFSRlyRcXaHYpv3DyxTsuIXpsra2yJqIWrQh3CXBowz30mBlS2vkk4pptGjU46ToRj+GArT5HGbTNt7oox5IU7QzT5K4bsLi8uNNNHPlFwm+GdLJdWhU4KUWA/wATGLps9PgUIQVNHkMGX6M6bOph1zrs1zWepr0kskZRo8x6km1kqLDn5CUedzMWtyrU8+5aSYw4pqS2sDNjS5QLTxz6H42siJjZEPuVAtODGZYShK0W19TGaQO2OWBz9Zp9suEdDHeNhzjHKuhKljz7jtfRKs6Gq0zjIxShJM1rFhMoi2qNLQvJFNFSgi018gZsW5dFRlslRoi9ytclRyZ43CXInUaWGdU42dXPjv2ExhXZ056sc+uNeP8ALeEhJOUFTPMavRZMMna4s+p5sEZp2cTyviozi2o3Z6uPK8nfhv8AHzyP2vle42Mk2jra7xLi3tRycmKeGdSi0jrK4WYanSLuwIvgJM0yOPRdRaFSl9oOPJZQ/wCjF8gS2R4QyEuKMerltl2KDy5VFdnP1Oplb2svLNyXDMsoN5FZFxt0OfK3ydDFPfLngy4YRhjTot59nSA6kWkgckkzmR1jT5s1Y80Mq4fIAZ8d8pGbdzR0Ut0ejHqcLTtBSFKmbNNl4psxbGHGW10QdjE0/caczDlrtm7FkUvcBql8mXV6WGaLtKzQnZBCOBjbwal45Xtvg6sJXBNM5/mMf+qprs1aJv6MbJVacbfbGdoCKvodHBkk1S4M0P8AH4d2Tc0dzTqo0ZdFh241xybI/aqMunMMScRkHuAjJNUMx8GL+Oo+nVDsf5JtTSDjHimZVHG+UFCL6Bg5Rf4HRXUiNSFPE4ysJw3xofSYDjKLCkwi8Uq9jRj++Nka3Kq5AxXCdS6Iprg6tDtPkkuJDIpOpLok8VtMzashsscZR3e4G1KrLxSaltYeSPJnWoZiaizQ47o3HkwxaTp+5swTcfymKpUU/qUb9NG1T6ZlcG8m9GvTSVqL4MqmbDse6I3TZFJ7WNlBtX2jPlxvG/qR5JRuhcXV8F5IqauhGHKsiQ2M9s+eiDDqscou0iaaT3KLOlmxxywtUJxaVykpJcoNSup43TWt3B1FjpUYPGzlje2XB1U1L7uyM1nkpRY/E1KK+SstSXCJjTiNSw5RoKnZcFaQXF0EXjkOT9zP1JsOM1RVObT4AkvYGMrfY1JMDNkbTsuGRPgfOCaoQ8dOyUScgY5aD2JiskK6C4ampCpqhccm100w5SUugFudexdJgSi6skZU6MidFe4cuehE5uL5QGiLtFisUk1ww+lYAzhfwDDdjlw+Bm4jVkDVLfEGcLTRMbrgaqaKMuNShM6+hSlH8mNQTNek/wBOSEG6qStATi6tcD4yUogZItc+xtC8eVxdMa1vVrsRKNvgZBuKCqk3B0+g7VFtLJHkS90JU+UBphKuhvElTMkZDYyr3Aa8SrgzZINOqNMMnJc4qatDBz5xoBO+DRKDtpoVPHt5RkSEqVB2KToNSQBJtFxkVHkkourLATkmgGnfYKbugrKG45cUHNJme6dhRyW65AuScWRT3KmHd/aBLHt5XQAyg48roHHmjJUHGfFPoTLTR+o8kZNX7EDpJdoCMqdMkW499B/bkVNV8AVNWKnF2MeOcenaLtPvhgKi64b4LcFLovJDi0LTcVwBHCUH8oGXPKHR+6PL5E5FKLslBwlwrDtPsT2XCe2VMsqUUoSTuBcJ8fkttXaYEq9kNDVMudPsTuS7G2pdEvpP6VScbIo17g43boYcPH/l3vsuaqaZqX3QuhHF0zRBr6ZqQInwTE74LyIXjdAOx/bk/AzHKs3fDArdTTKnap0UbWvcrJG8ZeN78SLu40Bz1Jxz3+To3uSZh1EdsrNmne/Gl8ElFSRIcsKuaA3bZfJQ1GbUqmaIuxeoSlHotB6WacCZ1TE6Rvd2Pz8xsQDhlTGZeVZng+TQ1cLsAIPkKYtcMYkAnIHifBMitAY3ToB76E5Ohq6Fz5Qoy7qlQddMVkVSsOL3RRBoT4E5G2HjJNAZpR+5WaISUYWKyBR5xP8ADAfF+5TdSsDTu418BzVoByVw7FP7Z2FimlGmDkfNgSb5TQ/C7Qh8xGaaS6LBeZVJMbjlaJkScBWKXsUMyIzSX3cGmfKESjzZA/BL7aGZP22IwvmjRL7o0WMlQblaFO1J/wAhxTWYvOqdkC5vk16d3EyTXCY/TS9iwOz498GmLw8RNVXBszyqMigc6dWJwzanRq4kqM+SNTtAbsb4Q67VGPDPckaYlgTq4pwf8HLTcZ0djLHdE5uox1OyX8U7BO0rHrkxYpU0aoSCGNlFN3yWnYUcXaEze2XyMT9is8FscgzSMsbVoz5b9zVhkmmmhWoh7lGaDqReqjcUwJ8MdBfUh/gyVp0E7x0dDG+Ti6aTx5drOxj/AGrk1zUrRCSTNEXcTF/k0Y39t2bQ2StAKarbXPySEm7AladkDFwqFTjY6LUopgS4dAZpwETxvtG9wsXOHHQGDm6ZeSCcGHlhXSFbmk0FcTX4XGdrowy7o7mshui/ycueFRkzn1FhWN8o14m0xUYLsNOuPkkG/BLdHsdCeyZgwT2tGt1KNmxtU0+iP5MmnyK6bo19oonaIui0uAbGipvgS2NnVCWrJoXkfDZlyfcujVLtpmfPHbz2jNGRTeObNMNU1GuTLmTa3IXGbVJkiteXLKXuZ5u3TCTtFODbuwJ/TqfsYNf4zcrUTr4Gl2aHGOSJZDa8Vm0koexnkq9j1ut0aa4RydRovhf8GLKs6cDV490N0f8AYz4nTpnTzYpY3ta4MGfG45Ny6+CNyjiNg9zpiIy/AcJbWBefHSsRGShI28TgZs2OukA9NThyjHni4ytD8MnGkwtRBON/IGOL3dipxcJWhjWxhSkpQaaCpCe5LktJqX4E4/tl0aVUolC82KM1aXQnFJxdGtOnQnU4/wC5ARtSVMVB7Zd8FYpW6GSimgqZoKatGZXCXA+Eq+1kz41t45KilWSICjKDaKxycH0P4krY0JmriDhlU6YyVXQnLCS+5F0ac2NTXFM52o06t8G7S5L4YWogmrXJdZriZcW1meUXZ1pwTfKM+bCiy/rNcjNj9wMGRxltZ056dyXBztTiljk1Vfk2kjS4pxu7ETjTLwTdUxmRLtGolZ6tg5MKnCq4GNO+goSrho1Esji63Qxf3KPBydf4fFnj+ymeuy41PijFlwbZM7c9Y4d+KV8+1vjMuC6Vr+DC8GRK3E+kZNHHNFpxRytZ4qDtKP8Awdue9ebvw2PDZU0mZ8bksvR6bXeIrpf8HPeg5/byjpOo43mxnxcoTqsTk7OhHSuHsxOoSSpoumOLkg02hT4kvwdLJBP2MebTybtAOU1LCqCxYd75FafHJKmjXitMCp6aFdCHglB3B0bk79i0kwMmHVPFLbk/3NLy48i4aEa3Tqcb2nPjOeHJtadL3A6GaWOJztRle7gvLNyEqMpTA2Yc29K/c6Gnursy6PTUlZvjBRVGQX1KKlqEgZCpY0wsI1eRZWO0qqCIsEGPhBJUkZU7Ejt6PHcE69jk6TE5tKz0GlhWJEa5m0WOLQx0+Wi1H2sm12ZdpMRRppjock23EuC2sz00fB1RpxR3rjgyx5NGFtUkZU1Y0+PcvFFxdSVobBJ0/cNpNUZtbwucHGO9LgkGpqx2GSpwlymDPE4yuPKGmEuLjKy5w3Ibt4/JcYu+ejNqyF6aTi9sjalwJeNN2gsc2vtkRqReSDu0xmJpxp3ZaVq/Yp423uj7dkoksakv4CxSqotjMdNV7is8XTr2I1GzG6tPkZJVG12ZNNktVJ00aU3a+CUbdJmUlskNlHb2riznv7aceDfpc0cq+nIyM2WEsU92PmLZphWSCp/chko7GoyVxM0ovDn3Qf2sjTVgtSpnb0elUkpJcM5+jxxzU49+56PQY9mJJhmsGbT0ntVEw5HH7ZHQ1WNNbjHmxxkvs/cRJTcKuX4NEofCMekyOM1GSpnUhUopklUmPDVjXFPkmTHfKLxuuGjSFuPNAZINdGjJXaFZJWqFCscnZohIz0FFtE0ak7F5L54JjdodtUolGaLZH+R0or2ESi0DQ5sSceOzNbi6fBp3uqYjItztk1V7rVAOLbtcC7aHYpL3IAjJp0y3GOTsPLFN2hUG06ATkTwytK0OxZIyjVhZKlGmY5xlie5cog30muGLlPa+RemzKXfDGZY7ouig4zTVobidtGCD+m6kbdO9yuJBsxR3dGyMUocoRo++UbVDcuDpIAxzSNUWpRpszSwyi7rguDphBZYbXaXAN/gfu3RoVONchVQbTCbUxdsltdMoDJcJX2goZLQVqXDQE8Mo8x5RA2L97GxyVwZ4WuwrA1SipRsTKDV/kmPLXDNCakgMc8NrgzzTjKjoNVKhWbDabJYMuOfPZqxSUlTMbi4t8Ex5NrINGeFK0xCkaMdyXdoVPG0+igsb3IqmndAQk4zNWOUJ+/JQuN2Mcm417ByhwJlLbLnoBcqUib64sbtjLlCskObSILtNfkpqS5QCe19DYZItU3TAFTaVMqXPKCnC7EPdHolBqbXDRJNPlARk5vkJ/b/BNAuTjyhsZwyQprkVKpLhlKNO1wBcoOMvwwckU+VwM+oupOwXyuwlKi2ux+NqQqvktcdMaG5YJ9CZSlDoOM77LypP2HV/Cew4VzYc3tV9gYuA8i3qkefx3/l2vspZE5mnG7gzFCH33ZtxfsOkA7k3RmlBrI3bHqlPoDN+4gdp+uxk/wBjTEaZ00vezRmi6uiwN0Ut0WvganUq+TJpJbZtGqV7k10UJ1cOuQvHSW5xsvUcwE6Rbc1p9jBsnxJici+4dJc8+4rKrVgMguLBmvtZIcRC7RRlwvbkpmvtMyZIpZk7NkKePgDN1M0wknCjNlXNjcD4KJLsJS4BmuSIgk3wKTqQ2fQmuSaNCf2gy6JGXBJdFGTMuAcT9mOyLgQr3kGnC+Q8nRnjJxl0P7SYGdoLE+0Flj8C4fvALTOsjTNM0muGZJ3HKaVykFDHuhk41EpxqVjWrgEKhK/toqC2z7KjxN8FyX5A0rmPYlXGYWCXFMLJHk0GJWgJR/JIOw6p8gKhUZcs0R5QnKldh4nfASpm4dpEklOF+4U1aF4eJ0xCAkntomJ7JcuzROCE5I07opW/A1KFCNQubRWmnxTHZluVhCYclZYWrsHHd8jf3KgFaZu2vg1xZjS2ZHZoi+LAc3aoxaqN2alJsXmhuv2AwRdSo0Y3wZcycZjdPKwNSfAUQF0RMBqClzBi4vkYnwCsa/083PQzUJOPBNXG/uXsBie+DvtBGLMnZNPNqVD9TDgTijUrJ/VNywe5SXydPSzUsafuY63wa64B0c5QybJdGojrLkuMn0BF8IJxrmzSYdjdBzpw6EwY2LBheKbTpoN92BnqLsmOacQYamki0kxSlyMgwF5sf28K7MGXE1bOraaoTmgnEDi5lfFGHUQ54R1s+JpmTJj4doliuY017AOdcs15o0+jJlj+DnQWPKnS6N+ndwq7OXj/AHdG/TTquCzoOlceUbNPLdBW+RFqUSoS2OjY23SFzfBUJbo9luNqgFbuaGcfAucdrvsJSsgVmjcm06F5EniafZoyKlZlyt8kGGadNWZsqadmzMu38mfIrRhQ4ZfJqjTVmOCcZGnG/tKC5/g14+IqjNFofglzyWYYbW5UzNn0yfS/4NcUXt3e5UcDX6CLV0cXV6SSv7T2mWKapo5+p0cZJujFjWvDTi8c6kEj0Ot8UsnKVP8Agwf0M4Wmv+CZWvtGLBOpcjpxUot/grUaeWN30BjyP9rIpUo0y0/ZmieO1/gzzi4sBebH7iqS4o03fDEZ410FBOHFkxzS4ZcHapgZY17gNm/tuL5JgkpJxn2DikmE1zuSKM2oxPHk3LlDcck1RpajlhVcmP6bx5OSoHLDbymHgmpKn2G0pRM+SLxzuIUzUY6ViIZKdM1KX1IdGbLDa+gGxjuVstxtUxeHJ7Mc/ZgY53CXBo0+RT4YyeKM4syU8c7RpDtRh2ytMzyjwb4Tjlx8vkzZINNiJYyqKvoXqdNDKm65HtchwXPJrUef1GCWOdpNIqDvg7+q08ckOjj59PLFK64NSpYVJJC5V2hvElYtx/wa1kEZ1Khs8alGxGWLi1LsfiyXH4NSoxyi4S7oqUIyfBszYt0bM2OLU6aNTpmzWPU6SE43XJxdbonCdqPB6vJiTha7MGpwblTRuduPXEednpd0XUUcnyOhmrajwernh2Pq0Jz6dTxtOJ0nbj149eFzYXB0xdL3PS6/x9riP/Byc2hmr4Ok6crzjnqKvguhz0+SD5TAlGSfR0lYCrXuMToW+GWufcA221TEajBCcXxyPoulVCjjSxOM9vZp0uJKdtWHqYf6iaH44cpr3IHR/HBA8eOTV1wVKDRFgXyVQVDsWKWTpE0JguTZp8EsrSSNGn0Mv3Nf8HU0Wnjj5oxa1JaXo9FsXPdfBrxpxe19GmEYtX+CSha4XJm9O3POKlFOmvYuCUrXTKw/bOpIeoq9yM66SBimnTDlHi0WouTDxqvtZFwEE7NEP29Axj91+w+MVJUSrIPC11Y/Y2vtfJn27eEacEvZmL7Vexf5DxtO0y9i/chkIxftTIsZstxldcESvpj549zr2AhDaw0kPtkr6CyxUuUXOG5cOiY1XD5AvFJ1THY7X8EUE1aLTa9iVUcVdrgtqyexeNcuzKwqWKmpRNeOVwXygL9qCjD3iSi4zuVNcDKcGpxYqX28hQyJqrI1I6eDMssKkuaopwcvtf8AgyRjKLUk6Ohov9SVNW/khW7w2N4Z3L9rPSYWnjTRzdLgrGlNV8MfjlPE6l+35DNa2/aStCM+JRksmOP8oNvc007HYUnwyBH9Os0FOFKS7JinOD2yVUa3i+n90OmBlxqcXJKmQXDKnwXNJ8nOc5Y5co24cinFKyymJ70DNMcoojimVCNpT4HSjQuSMqkZUPxz4ozpcEspjU2mLnT9iscvkKS4uymMWa0roLiUbTHZIKaroxy3Y5WZEnGhcbQ6P3K0DtQEWT5V/wCS2k3a4JtQDTj72BHa9yOmqaJafuC3QwZ8mJxnuj7DsOW+G6YSl7NWLlBb7XBFw7LGM0uCaXdiyL/tsmJ8pM248cZRLiOhpnGcU0a8b29M5unUsf8ABrxzNjY57lTRly8SsYnaJSfYQpZaVe4Sla5YvLj90yo2uGFMl0Ci+12RIC1wX9RxXPJVFSjaFBL7uUXRlUp4523waoZI5YWuGTQEnz8DIZa6YEou+UBtroaNuKalIZkTa4OfilKMrs2Ysu5FlGfLBt9GacK9jpzjZny4+OhRnwScWka2t6MjjTG4Mu3sgHNj7ZnuUXadG6bU48GacGMDdPn3KpdhZ4pmOmpfBpxz3xpvkAIuUH3Y1O0LmndUXHoApxUjPODjJjXJxfZbmpLolC8c2qUnYc47laFZIu+GXinUtrYC2nFvgKM019w1xUm2hEltl0QM2qrRKBjNJUGqfTAXKINsdOPAuhQNr5Bba7RMkH7cAKVOpOyGGxauhk+VZnnd8Dt1KuyX0f1WP+S3JroHE7Ckjj4/8ut9hx8vofDgzwe2VM0JquHZuAZcSE6pSr7OX/4HTFTf5FE09xim+zbKbljMUH8j8cvtaEFQe3In+TffCa6aOdLo6GnaljX8FgmVfYY4yccq/k3z5iYJpqfPBaR05VKEX+BU1wXp57sVEl/BQMXwHDlCvcPG6ZNCdXxyg9LkcoqyamNxYjSyp18APzKmTDJJ0HmVwsXhjXNlGjLTimhDnTqh7ScTLlTTFDrtC8ipWTC74YeSNogXGQ1dCUuR0VwAvJ0IS+6zU0vcU6TAXlVK0MwyuKBzL7KA08vYB+Qzzu1RqaTiZsqp3YEyXSbH4ZXFCb3Y6+CaV3Pa+CDS2Mx/cuwJRCw8SNQBNUyV9oeaP3A4+UQVhk93RpfKMrkozo0Y3wWCR7GS5QHTCTvgoDI+CsT5Kyp2wMcqYGtcqhM/sypjcTTVgZ42m0A5VKNgZK+CaRpppvoLJEJWeEtuQ3w+6BhyJKV0a9NL7aLEIm3CaT9x0SamCdcAw5ArOr5BjkXQydbTA5uOWxR0oPgp2ysL3Rst8CDJqYctiMb2yNed3Zim6kKNsHauwm+BOGX2Bxe4BkHTGqSqhNFxfIDcjTg1Rixy2Zafuam+DLqVUty9gDz1JWZ1w6HYWskPyDkxtMBuJ8dlTuElJcgY3TobL7o0WJW/BLfjixrdqjDpZ7ag+jbFc9+xoFH4Dxv7qYDAtqVgaM0VKLMsFtlRojO1VCcv2ytcgNiguReOW6NjIgVGdSpjOGjPqE1TReOf2AXkxqXRjzYKNqbuypq10Bxs2C+zHmwtLhHcnj3XwZM+KuKM2QcSWNx5Dx2katRjVdGVcOjGK16efszRKCmrRzlJqVo3afI3GmaiLxZNktsjXFpq0c7VQae9GzRTU4JPhlBZFYp8OjRNJcCci9yiT5iZsiNMHxyLyR7Mjn5/gzuJrzRtiZRMqzzi6tDdNJNfdwW1xVCnw7IHNVPjpj4OhWNxlENL4KNOOVjosz4nSuh0Zl0XkXFiXyqY1O1QvImAqWOJm1Gmi05JWa9rk+CqdbWXTHB1ulUk+DhavFLHk6PXanG02n0cfyWmUotpc0cq1K5eHJ1YWWKcW0JnGWN0OxzTjTJrbL+2XKJlipK0N1EPdCYzp00BmmnGRbkpLoflV9IypOMyglHa7NOGUZRpi3G4i4/ZIqHyf05Wug5wWaNpclKpw5BhkeGXPRQqUXB8oCdSVGyW3MrijNODUvgDPbhKk+ByUZw65KywtC8cnGVBSpwcJjcMt3FDfp70326FxThIIdFbXz7i8+PdBtLkLduDVV8mkYNPNxybXwbJpTha9hOpxpffFUwdJm52SBQyiA007NmaCXKM/aYiLhyhWowqcWqGRkoobiqXBrRwM2FxbpcCnB9nb1mBO6OdKDT2tcFlSxz5c2mhNOMuzblxVNtCpQTjZqM4PC90aFZ4U7S6JCTix3Eo/k1Bmx5OWmTJj3ewWbDTv3Cwy4qRYzYx5dPGSquUZZ49jr2OtKKTfuJzYoyV+5qOd5cjNplJXRzs+kSfR6OONVTRn1OBS6Rvm2OfXGvOT0UZL9ph1Hjo2/to9N9LbOmip6eM/Y6zvHG+N4vU6CceUjJLBOPse21GiVdHM1Gj2vmPB0ncYvFjzdP3QLtPo9CvHYsn4MmTxc9/HQ+0T61xJQlJ3XRs0eCU2qR0cfjV73/sbNNpY40kkPsfUOHTx+nTiKlo4v8AtOko0qopQbJemvo5L0PJv0ukUVdI0LGn2h0IqiWtTgWPGlGgXGuhsHTGuEWjHTpheF80aElSYr6dPdQ/Et649jDUBkxbuV2TC6dS7RphFrmgNRitbo8MixNrTTQaxt8orSytbZDNrhLu0NVSVKmhuOlyRq1wWo0S1YKSvlBY291AQuP8DopdmarZijcAHcGXhyJKh6gprojUiYkpQuip412TFeOW18ofKG6O5dEWMqaTpklBvlByhTKjbC4vFKuBjimrsDbXKGR/byS0DQSjXfBTTTstzulRAUEm6GQbhP7l9vyDBIc1vhRKJmxRlG0+zE/smb8ctv2y6F58G57kZahulyKcaaOxoMDtSijh6XFkhkTStHrfGpfSX/gJ1f1vxuMsUYtcorMntUWKUqyWaE1ljw+QgNO3DiXK+TVjTi79hGGLTqaHq0qA0qe6Nexnyb4O1ymXF7easamskaIMeoxrJC12Y4TngyU+UdCbeKdPpidZh+rDdDv3M0Nx5dyQ3dwcrDKeOdM348iaVjaWHv7khUltfI3FJNhZkpLhdGghkSTCfQHKZBGq6ChLimS012Jm6fAGh18iMkFLskMnyG3asDI08b4Jvi3SZpmoy/BgzxcXcSUNbaCTsVhlu4sNpx65AqUHdlS76GKX+QckW+QFPhkbtkrmiONBoUGdDSS4Rz4xZs0yaQ1munFbkmFKO1WLw5Ftqxre6NWdNB4ppr8jfYwO8c7sfhzKXb5Joe0Lnj4tMYS65KM0ZpOmMviyskFN2uGLi5J0wD3Oy4zp8g0W48E0XljHJyjO92Kdxuh8FTsucVJdEoLFlU4pMJwceWuDFKMoO0a8OdSxbJARr4Bi5RdotbouqtP3L5TtModDM2laGSkmuTLv5HQnFx5GhWZJcgbPttB5E/blF45R27WAqMnHscnGUSp41Lozz3Y2AzJivlCJKeN7h2PMnwx22OSNAKjkU4/kXvqQM8cscm10Ulv/AJM6GpqTLa29ClHb7hqdqmBbkq5Fzim9yfPwG4pq7KpADGbh2MtTimA4plfdDroCTjTugVKuuBiyRkqfDAnGuQDhkvhotpWITd88DISr8gVJNe4nJHm0Ok0AMCIyalzyN3blwDONuxduLtGevR/T8ToapUIfD5Y+CtHHj/LrfZeeNu+iYZNRrsLMheJNujQdJr5FZE+/YKaddlTb+kAvHJuVGmP2vsyYGnlqXBokmpulfAgq+as26GTppnOT5NWmntmuSwdDszatfBobVcCsi3RZoXoXf2mjJFJ0ZdK3DIaszb5KEypMKIrMnQeJ8dkDZq4O/g56e3LR0O4mDVQrKmSjdGSeIX0iaXqmHlj7IovHO4i8rv2Exk4yaG3aAXG1I0XcRF/cNT+0AP7hifADXISAKXKETjTux76E5HyBU/ujRnj9s6NCaaoz5VU7A145XGheZF6d3HkLLH3H8CId0y/2ZUA1Ukw8vKUvcg2ppxRIWpC8DuKNEUqNQBm+RMZUOnyjPNUyCpu5WacTtGW7QzBJqVAafay4dhR5iU1RoSfIjJD4HdotxuIAYXxQ2XXAhfbOh8FYC8L25f5Nc+VZjzpqW5GnFJSgEpORDMEqdFTVgQe2QiNk+TPFNSo0wkmrE5lT3IoGTMeojbujXLrgXlimiUTQZLjTNc+YnKxTePM/g6UJKUUywJyR5MuaHZuyLkzZFbYoVgdcGiLp/wAmV/bIfjnaJA5MpMkeYgxXJQ2PJMmNSjySKD9gMWP/AE5tGib3QsRqo09yDwTjOFXyAmTakacX3RM+VOw8E64Afe1pm7Bk3Kzn5OuA9DlcZ7X0WVHSasqfES001aI1ZoDilb5LyqwJWpWkNTTXPwArE2nVD06QmS5sOMrQF5vuh0Z8ctsqZob4MuZOMlJAa74VEXMWKxyTihl8AA1TFZo2mNfJXcWgORqI80c/Mtrs7GrxU7OXqINt8GKsLxtPs1YXT4MUU0zXp5LiyQsa3BSjTFx/0pce42EkVmSnGioZje5XYTVmbDJxltfSNClZoKlcZF2mqCyrixN1IgXmgk2InDizZNbkJyQ4JgxZOBWSNxGalSUnQONpqmZUrFJwdM3YPuMWaDu0M0uXbKmyDe40qBi3fJayJg5OOUXA+PVoOUUzNgyc02aN5Qp3GXBUuXaDmrdoDrgmBOdJqmjn6mCrlHTzRMWeN9ksVxdbplO3FHOlBwfR6Jw3cGXU6VNNpGbGp05HElyZs0NrtG7NhcJcJiMqtNURtmg93DBzYqdhODi7GSalEqVnhPnayZYKrTYGSLTtDcc1tplQuGXa6fQ2cfqQ4FZsfNh4J1wUDgm8U9rZoypSW5Cs+Pc90SaefOyQASfNNCZwT5XBsz4nfHRnadUAGCT3U+hubGq3ITkg0rQ7Tz3Rp8gZlJqdD48orPjrlC8U+aKG8StMyZ8OyW+JrrpluKlF2UIw5N8NsgZproXlhLHktdGnG1OAQhxtBYZbZchyjXDFZIuP3AxpklOJh1WFp9GnDk+WPklNVRZUcSUN1poy5sTiuFwdTV49r4FKG/HT7NSpXHyQ4tWBCcoyV9HTz6dpPgw59POtyTNxMOSWSInJi28gYMkozpuka5VONFiWMsfu49ytrT5JlhKE7iHxJK3yaZwE4J8pAZIrb0aIJJ89BuCcuuGXUscnLhUld0xWKKTpnR1ONQl0Jnh5Ui6z9SZYb5oyanRuUXwdKLd1QzbfsJ0l4jzEsP05dDoYYzhwlZ1NdpE1cY8mPFDZLlUanTneGPJgcekJnBo7UsW+NoyzwO6aL9k+rFCG5cVZcY/g0rFtl0Xkw0rRfsYzTj8BY4jow3LsuMKGrIXsQcVyg9rvoLavyNXFqLaouMXB2v8AIenlbpof9PcuiGJi+9BOKqqsHGnjl+GMlyuCVqRnyYmmpR4GYXvW19j4q40xUouE+CUxE3jmovpmhY90bjyVUcsKVbgtNJwm8ckZqyB2p8e5cGk6fY7Jjp7oicit37kakM65NemyWqMeOXs0Og9jTog0ZY+65NGkmlHbJcCYvcgo/a+A1Ds+L3iuDL+10zbjyRmlB9i8+Da7AVjavomVe6KXD6Djz2ZF4akqdWVlxOLtCp7oTtGrFNTjTZFJhJt1Rr0sN0zLkg4ytBYM0oSIY0aiDdpcFYX/AGTLUt/NlxxSyTW3szWvUdbxmmU2uOGztvTyxJSiuKOd4dSxxSmuju48kZwp+4ZrnKScrNOK4yUl0I1unlCSnG6NmjSnFJk1Dko5I2nyLU3GW2f+4Ti8GS+drDzwjlhceH+C6KjLiiseRxm0+heK0tsuyWlJxkho0zjHJG+xUE4cezKxz2ur4G8SIM+pwWlNJGdtpfBuk1F7XymI1GHjdHolUOnzxvbfKN2OSkjjVU7Vpo36PNwlLsalh+SILVxoc/u6FyjRRmqUbrkkuR759hErT6AW00XCbSqy5JiJS29IB6d+5WRJi4SsJ8gZJQlGdxHKbfYzamR4r6RAlXYxz9hWRvHLkJJSja6Crf4LirB6dDcdNhTMeLizTjilEmCnSNP0+OCxklJ2PxyaAcWgoo0Ln9whpwlasfZXD4aIHafMpRp9j+1+Dn7adps1YclRpssDttAZEn7UMTTXDBlGy0IcqDi7QUoxroFLb/BBbKcvgkZJluCfPIEpSi0zPKEo20NbaYSluVEC8GbnbI0TScbi7EZMP22uCsKnF026AOm07BUnE0JJgZMdICQmF9r5EJUEgHJ17g5IqSBi/kKr5TAzzxNcovT5JQl9w6U6jTQm02TRpyJZIWu/gySW2basZG4u03yMlCLV+4CL3E2/Bcotc0CpNS5AOLdU0W1xYUIbuUypJrhgA+gbUnV0NnCo8Cdn3p1QA5INNNBp3Hn2DmrAcXTFAzimuCoqlQCk4yqXQy1Vpk0XwRQuNp8gRe5hOLiriNC5qS9gHFNWN3P3DSi48E69E9snKtys1YZqULBjBU012WopKlwcPHP+XW+0yu0TT98lThKiQdS4Nhs+gEt2N/Ib5BgtroozfSbydtfwa01CNPl17gwV5GHkquQMvO537h45NSRJUA210QdWLvGmvgqLpgaCW/HTNDiro3AuP70auHAyy4do0Ym3Hk0Ayq0Kx3Fj5iXxKjNIdG2jPqo2rfsOg74ByxbtfgBelldGzJSVnP0rqTv2ZulzCwMT4zO+mPpbeBWojXIzF+wBbX3DIAy7CxtAHJLgr2DaVIH5AKPKE5Y9jE9vQGRsDPG1IrKr5Cf7i2k4sAcEmaZW4mfHSNMf2FgzzVIkUmqCyoDG/u5M0M00vupmvcc+L25LNUXwJQ0TnTrgPcU+ShOJNx5LVRkhijT/AALzx90BtwtbUFLgzaScnFJ0aW2WUXFWkXe1tAxZb7KEZ/3WHhbYeTGpRvmxWN7ZUwHSTAwNxk4+w/uNiJcO12A2S4sVNU7HRW6PIM42GV6eXFWPyrdHkw4m45uToJKSLBmg+Gn7AZGFNOOR/DKnGwMOVc2a9Jk+2r5QnLEXge3JX5MjoTdqzPO7HLlIGaRoZMq55LxNezDnFOxOO4SZBrhJ0FH5FRfCGwdlgPdXJUcik6Bl1QqMts6YD8sNyZjxp48lHRhTjZk1UKnuQFze5WJTqQcXaAyRoDXjacRT+yW5FaefsMnFSTQG/Szcsd8DkzDod0VtNrVKzcQU0mhbk7CTT4Bmq5QBLlFRlTaYUKr8gZFzYDNwGaKlBgoLc9rRBm002pOMvk1KXBjyxqakjTiacQDb4BXdksroBeaNo5uogk2mdXsx6/Ff3RFg58cSYM4uLtGjGvZ9lyxNqmjJpWOXHY/HK0kI+k4/I6EK+QBzOpWhmHJuS6JJJoXCGyVqwNMuUKnH3GXa5L4qi6EQlxz2E0pdi8kKyX7DF0QYtVj5ZhSamdbNHd2Y8uJrozdVFDfjp9mfLjcOUPwt7qYWpSkgM+PI32zXGW6JzJNxlRu0sriSVpbjsdpj8c96/IM42KTlCV9GmW2I/wChasz4pJmzHlSVCY0yZIbXTMGqi1KjoaxtvcjLJfUx37kowLhuypU1QWeDhIVbIYTqNPu5o5+fTyT6O1Dlcic2NNmTXAy4nT4MjuMmqO9mwtvo52s09W6YWXWJpNGfJal+B6tNpoqatBrAKW6NMXypfgttqXSCcVJFD8Mk1QrUQknuSoqLaaXRrhU4U/grNK0+XfDbIDJFxnwuBeRSxZOOhyyKcE/cKXJXFpmX/wBOdpujTK76KlG49AEmpwM+SG12kXjm8eTa+jRlgpR3L3AXjmnHkjtNNGa5xk0zVi5RRMuNZMftaMsbxSp9Gx8CNRjuLaKLltnGxMvhg4cjT2tIfkinHdEDLKO2dps06fJ8i6sU5OE6EStWoxLJHgwVLFlr2OhgyKSoXqcNrcjUQpqOSIiWC01QWNyxy5NFqaTVWXRw9Xo5xnaXAOJtcNHecVLiaMObTU20izoYZx3IzOLhO+TorHXYvPh3R4RrdSwiNTj+QocUn7CVvxz64NCqUdyLGcTLGM4dGZRUZKMujVjcXa5sHUYrS4KljPlw83FqiY+6YSntW1gSg4NSXTGphzxJx+TDqtJatI6OJpoOcLVFlTHI06p7f/IebBatIbqtPOGRTh+0LFkU1T4Gp9XNng3O1YpJ7trR2J4OLjRkzYebosqXlgyYtrUorsiTZr22qYDxbX+DUqYUo0i3Few1wVe5UYsuoBQ2/cjRgyXxSAUbRW1qV9AaZYnPoXCDjPbI0aWVqmHmx7uiVcBGCVF5cSlH3Fxm4y2s143aSM1qRz8aeObu6NUorJG49jM+FNPgzY7xzqyLGiDbW1rkk8TXIytyUo8svHNT+2XD+CKzKLUrNOKpR57JPHT4F04PgDTjTj/Axcp0KxTUojcTrhdGQP7XuNeHKssNsuxTjfZSx7WpJsmgsuKna6AjwzVFqUaZnyRaldcE1Ukk0LpwkqvkOL5pjXGLj0TVSP3R5oXPHTtIJSql7B3GSolqwEfb2Oj46P3KSVmTHjbkjr+P07ikQrrY4RlhUoLn3GRk4pfgrBL6dIbkim1KPuhWD8Mo54bXyKlCWnybm2ohafHsyb4N/lHRcIajDta5oyF43HUYq4M1zwZXGXQONT0moUZ/tb4N+bFHU4Pz+CjLkin90RbSyQpfuRMW7DkcJh5I090QFYWn9k+Gh0bXZT25Fa4kuyRlu+19gXmipRsHFKvtl0E5U9rKavoozavBUt8bpmZTcZWdNU1tl0ZtRgiuVdEsWU3RanfwzZJRa7OJU4TuLZuwZ3JJPsJYdLgFxTD4fuVRQlraKywXsaMy4Epp9gIiqdB38kkqla6AzOuiBn8BQyV2Z8c2uw5OL6APPjU1ZiueGdO6NcMklwTNGOSLtBoiMtysdhb3L+RCxuLVWatPG3yBtwpUaYN1RlhLa0accrNRlck+ydqhiftQXFewGd8MvhovLB3aBVooKHdElFtOv+AX0TDmSnUhoZp5yjw/+R31G3XACUZO+i5RS55AY3aLauPQuEkNv7eAM8ltZcMy6Yxpc8CM2LcnttMge4pq07Fyi48mfBllCWyfsbYuMo/ggFT+0HfVhuNdC5R3cdAXCdu7HKScTHK4MfialFU+fcoua9wE2NlSjz2JfPZAzanHhi5boPkiltf4GSlGcKXYFJxnGvcVKDg+BkcbX3IJvdHkBcZewyD+BU1RcXS97AdJWjNki7HQyVw6LklLlFCMeV43yaFOOT35MuoxurE45uEufYg6LT6E5k4/cHh1EZJJ9hZISkrjTTARCV8h1btC5RcQY5XFgNyYVkV9P8GWSeOTTujXiye/yDnSm2x+DO+lQcJN8MTk3Y3xyhmFqSv3MgskL6A3OCoNtoVl5J16We2iHIM+HwVKTatClblyzlx/l0vs6U/stisUt0wsquArTcTdmhrncWgIRbyXfuHkX2Jg45Ky1IONLJwTIrJj5yWxmSKrgFY6+4PJCH00022DJ1IalFw4RFH4+Ti6OhLpM5mle3LT6Onw4KjUSlSpvkbhfFCZR+6w8f2vkqmzEZHGLuTpGiStcCc2NOLvkotcU7sY0pRM2G6pmiDIMk4fTy2umaou48A5oqSJh4VADnV43+AdPL/Tp9jcnMWjLik1NxYDpR7Bx8SY5pbRL/cA9PgomPkkuHwBH7FNcFO+wlzEDNkVPguntCyLkiaqgEPiZpxTtUZsyd2gsMqkBomrRnknu/BqdbRGR/BKAmumOxO4inbiHp2uhAzkOIMi4MoP8AZY3AZftRJJtVQGbTy2zo3w5Oa1ty/5N+nldCBjjT4KsZNcCmzQJNvgXkSUhke1YOZK7AOGS40An91MrC6JlX3qSA0Y+qJNUDglfY2fIZZcq+7d7mvTSuIjKkDpZNOn0INGeNq/gVdr8j5W4ujJzGbRQOUyZPtyJo1zVmTUJ2SrG3Ty3RQUkZtJOo0aNyaEKXNciMv7zRJe4jLFNNioKErVDISaZmxumPjTLA5P3E6iL4khqokuY0Aenn9iReZKUX8mfG3CVGlc1+QMcPtlTCyK0FqsdS3KwI8x/IA4/tlwaIu0mZn+4fh54Y5GnC6dmuM7RjxyipbTTji+zQqU3CX4H2pY0xGeDcXRNJK4uLYQyMndBy5QucdsrDjJPgAU+SNgz4ZVsKk4XFgYJVKmNg7EZY7J7gjRfJbXAEZJpMO+AA6AyrdFjZUA0mBzckdk79jRjam+KD1ONOHCMuBOE+TI0ZYfgXte01wX1I2BKFcFGK2puw3Tihs8XvQiVxl+CAk10Bkk4v8AAUZL3LmtyAG90QVJqkyRbTr2KyJdoApU0JzJ0MhKisislVi5TstSjL3GZYLaYlJxy17EB58V8oHTycXTHJqXYjIqdojTowa+QM0bVozYcjfubIvdE0yRp8jjKmbk042jn54OD3LofpsylFKzLTTxKP3GaScJOuh0nX8AzSkjSVm1EVKPXLRgyQcWdKXDM2eG62YoRB8Uy3Gxc4tJl45fIVbgrE5tKp80zRNcWgtPPmnRRwNfonFuSVHPcKdM9jqcCyxao4eu0LhJvaSwnTh5Yv4FqTi6o6E8LV2jLlxNPoNaGUU47kFiyVx7kxfbwVKK3FWm5YqeO/czYm8c6kuLNMG0Vlxqab9wgpwU4qURVNOi9Jl2y+nL3NGfElyijDmxp882XgyJfY2MfCM2VVLcgHZ8N010KhJwdDsWdSgog5cfNoA1UlfuRRvhsVC06YxX2ioy6nTtS3RCwTTW2RqX3cP3M+bC4PcgQvJFwla9xeWNqx27eqfYEuJU+iKXp24y56NkZbo0Z5wVWmFhyUzUSh1OK23QjFLbOpHRW2aoyarDz9qKi522pRI0pR57JhbS2PsuUZRl+CjHmhUrSJGFxNWXHvXAitkkiwZdRpd0XwY8O7FJxmuDvxx74cGDXaL+5LlF0Y5RW64jFylYEGova+w7alyNTGbU4UpbisP3pxZre2SqhE4KErXBdLClGWOT44NUXuQKkssK9yoJwlTDNMcbjTVo5eSDhkbSOvCn2Kz4VN8UNSkaZ7lUqKzYeeuCpQyYXwuDVgmmqdFlRzc2Da+LKeKMo1fJ0c+O/YzSxuLtI1Kljnzi4Tp9E2pmvJi3rkVHE4uhphUVyHtsN4ub5Cxx55H2LIXGLj1ZqwvdEFQVWXDiSGkiZsPvQON1x7o1KmhOTG7uK5Cn4kpLnkTq9Nue6PDD08vZmityJRz9PJxdc8D8kFKSyRXJefDte5IrDL2AOLdUySjuT4D2NPcg4olWM0YOHHsPwuPuXODceBcYOL5Mq1S5XBIy9vcGElwOUVNfkgBNqf4HtRlBWL4V2uQoSslGecan+PYZF2qHSxKdMVOOxugqtqAf2y4LU+aZcFunRkb/AB8fqSVo9Fp9Ovo30zkeMwuNNHosFSxR6tFjPTJF06l2acMk1QGox8uaXIGnmm+eKdEqN+L7X+GaMM1GXDE42nGgZunaA16zHDPifz+DNoNRLFl+jl/wMwZa9ytTjWX7orlEGjV6dZob4vlGKEne2X8GnQ6jdeKX7kFqcG77oLldgY543CW9XTJamt0eGPjJOOyaM2aLxytXQDE1NflFX7e4qTk0pr/gLcskNy4kgCknX5CxvdFxkBCafHuRt2AvPip2jNPdDlWdG1ONe4icNrcZKwpeDPfDNcJKRz5Q2yvodgy12EaskbRmyKjVCaatis8EyjMp8UxeRV30Fkiyk90NslyRotxdWik2hqdKmKk6YB2y8eXmge1wKlFqd/kDdGKkPw466M+jnudM6EYNOipS1HkfCW2PRNnFgNO+ghinaCTddilwHCVgPxyUvtKy465QEXtdj4tTj2aGbjoHJiU+nT/A7PDa79hEXLdfsSgMeeWHJtnyujdGUZRtMzTgsippWJUp4HT5iQbZL3Cg30LxZIzVp8DlT6LoKrXAMk4psre4vnoNyUlwUZZwUndclwns4fQ5JXTKy4lKP2kwHBqSJOPJkhkcZ7Xao1RlaIFzjYiUZ457os1SQDp8MokMkZx5uy4uPKYnLjcPuiSM1L+SB+1N0xMozxTUv7RuN1xIOUVLvlFsARyRkuLRf5QrNBQe5ExZE3RAeTkG6XQxxYC4VNAA+WFjk1w7oqk+UVJ06+AHtqUaZly4rfAanQd2k/clHPluxy9zTpdS4ut3D+RmSCnHlcmLJCUJEHUdTVoz5MQGlytcNmt7Zx4fJRkjLa6+BkZJlSh9ztCXPbKgHtRkq7EZISxu4h457XaClUumBWKcZrnhg5IMCWJp3Gy1kbvc6onXpZ7HgVwblIGmnwTSu8X38MuT4fBx4/y6X2HNJpcAY7TsLIrgmwsUU1waDHkUo0BDiQvFL/WcWO207AZEbUnESnwjRGX2UagwZt0cirqx+HuhefmfIenl96Mz2Knccls6Olmp40YtWqSaH+NncaZYNM0uxeS3z8DMibQH9rRpDsct0CSVoVhbVoZN0grM3tyj4SRnyK5WHBsge6oUpVIYuY9CMn7ijQ0ZMlRyX8mq/sTRj1N3fwwNMXcBc+wsEt0EVmSXQF45NMY37meMuUPXMQKlK067Li6jQLqPJIuLYFSXHIpLkfNcCJcCCZF9licTe7n5Ht3jM3UyDauYgZIkwStchyKn9Kx0rTBxvbPgOaS6F5fskmgrXLlWAm07ChLdAiXHIDMTvkdViMbS4NEHaNDFq4OMk0N0slQzVQ3QZlwPbKjJroN2kLadl4nbCmq5KLa4X8FSVrkKLuPJFzwUZlanXsPnzADIknZcXcQL0ru0+zU1ZgjJ48vHRujLdGxAvIhN/Tnz0aciM+SNxb+BUrbiqWOzJqU4ztDtHkuNFaqO5WCEN3C0Zc6tmjDbi4v2F5Y+4CMTalRqxuzG01KzRgl8kU2T4FT6GsXItSkO4sfipoVNLkvHOmgjQl7F8qQMZe4xJSRYF548qQ7DLckVNXHkVhlsnTAfqFugZUqlRtVONmTUKpADOHuFiddFKSqmSFKQBTbUlJex0cGXdjT9zDtuLHaae1bWUapy3ClUZ30G3YGSNoodKW5ICL+5laeSktr9gnHbMA5K1Yt8OmNi1tEZbsBkUuwc0XJEhLgJOwEYJU9rZqirMGW8ebd7GzFkTSaAZOIsc5JxoVJBAyScTJqYbeUuTYmBlW6LMhGmy7aRsrcrOa4uM0dLSyTj9wC2vZmfUYm1aRsyx5bQMalGmByqlGXIbarg1Z8F8iceJ20wpTXBRr+h+BWXFt9gjJOW2RIythZYblfuIjJxlTIpmZfbwc/LGpbn2dKNSiZNVj4JRnjNFzW5XZnaalQyLfRlpMcmnR09P+052zm7NWnyU6b4LBpzQ3woxODxyvk6EJKS4A1OO1aFQOOX1IUglceDNhlsnRr4krLAOSCatGbJadGxVVGfV42laCsWZWZ5KmPyN2KlyQFjdxaZSW1tgK0w+JdmRqw5FSthajBHNC0ZI3F2ujVpsnK+DUHL1GkUZ8rgRm0MGrid3UYk05ow/wBzTLiPMa3TzxzdLgzRf3U+z1Gs06nFujz+t08sU3KKI3KXLhFQn91PoFZE4q1yV2wq8uNp70a9LlU4KEheOpKvkRlU8GRSXRWWjUYqtxMcotppnRwzWXF2rM+XHtb4KOeo7JJ80bY5FOKoU4qSaoVCTxzp9BTckebRWKf3Uxy2ziZpRccnRBpa949lprJFwbpgQafKLqpJoqMs8bxzbTLlU48GnPFTh+TD92LJTXAItSb4BmqdobKKf3RQPaoQo9Pk+TS0pR4RgknB2jVpstpF1CdRjcJWkxuBxyw2yfK6Nc4RyxZz5Y5YcjassBc4pOMuUwM2Pm0h8HHLHntEX7tkkUK02SpVI0ZIRmuEqYnJhcHuQeGadJ8Ac7XaCnvijK8bfZ6JwU1XaOfq9M4TbiuGByq2Sp+5eSKlGjXPBvXwzKm4ycJezoDNTxy4NEYrLC1+4mSN8gYpSxyGi1LZKmPxpASh9RX7g4206kyxLDcsISiYL+ll/B0a4oTqMMZx/JUxeJrIgc0GJ07liyVJ8G5rerQTHOcGmBOHNo3SxOmL+mvgRMZYpST+QXCmMyQ2yuJFFSi7NQsLUfyRJ2MUGibaKi8b6RphBNWZ4q+V7DsM30yWrCMkNk90UacMk4oOGNT5dATxyhyuiKPNG49WY82OUZKUevc24slrkk4X/BNGfFk45HLnkzyxuMuFwPxvjkBm1PoCULG4e+egppProgyxi0+R2GTUueitqTK9yLGucE6r3ET3Yp8K0HgnXbG5KkgKhJuN9EnDenQMOGk+gnug7XTFGPJDZI2aTFGck65KlBZH+ToeMwbWmzK66eixpY1waVJ4pWuisajFcFz5LrF/WmL3x3Ln8FS091OCoRp8jx5L9mdSKTgnF8MqM+FtKmHONorLHb9yAx5VN10ZEvZwM0+Sak1J8FKMZKm+RcLhPbIg0TW2ayR7NWnn9SHfJjsLHaknF0AWqhK98RePJGUXCRstOL57OfqYOEt0RQpqWGTvmMgf2S3x5THJ/Vjtl2BGLxtxl0RV3DJDfDhrsKLVc9mdweOblD9rdsbuuKmiqa4OrRd747ZLkvHK49ltWty9gyy51XBnacTbNRm7vkVLHu7CphycVZpi93uYXF42Mx5K6YU6cUxexXdDoSWTrgFqgjLmhfTM8rvk154u+BE4rsKCD9i5RskUOxRToCsOOSmq6Oxo3uSUvYyRjSQ7HJxXBWW2SUX+CpQTjwTFOOSG2TKW6L7tG8C5xaToVFuLNEpr3XAqTUlwiBkVZf7JJorHa5Yd7lyAamp8MXlxJcroF3F2g/qtxpgJaaDko5I1JF3bok4tckCseNYm6umOhkSB7VCJSeOdvog3JqSpgpSxv8MVjmnFOI/dujTL/BNybLUuUJkpR5XQeKSatjRWaKk+i8Vx4fQbp8oHv/BRbduhc1zwFO1ygY5LdVXyBaXHJmzQlF7omrIrSoGL42zIFYsykql2NjlUeFyjNnxbZbo9EwztNMg25HGeO0Z54tyUsbp/AePIqoJv7bjRYBxZHe2fDDknFcq0/cVk/wBRfDQOPJJLbKxQc40rTsWnb5Q2nttcgySm0kqZAagttoCMqfIKcsbpuy5Pd0A/iS4FZcafYhyljlY7HlU1T7JRlyf6crQzBnrp9hZ8dq+zI4Si3RB0ozWT+RGfC+0jPhzOBvxZo5YbW0NGN3GJUZOPQ7VQceujN/gUa4SvsHU41KNxFwkkMhJStNi+lnsvSWo8uxiqUq9hGhf+k2FppN6txb4OHH+XS+zs8HKPwL0zmk7Q7U/uoQ5SipbXRujPCTWslb9zblb23fBgxfdq3u5N0ucPPySA8fMLbGQk+UJxL7Q8Lbm7KE529xelknKmXqfcTgVT4JRvzVKPPIvx8pLLt/JE3uRMT25lXHJYOkxckkMXKFajiLo2yvF/IzJ1yZtHJvls2SinjuhKrNlcdvHZMLtWBlXZemM32rQnwJzI0RS5FZEueDQvE7jQnWQ+x0HgJk5i7FCtE/sp9oPK2ZNNOS1UoJ/b8G3Ir7JBn6ZpwtuLsRNJB4ZOnyIJm5tNgY1taDzpVfuUv2Ioc5XETNWHD9oLABdUKzJqapDmKz+wDcdxSvsbHlWZIylxyasf7SwVl4QuacoL8Dcq+0DE7TRkTBPihzkrM0ElkodPjooJNWPxNt17GWJowFiU+dbTBO45vwbzDreJ8CkasErpj58xsyaX9qNTb20FDGQaFLsaihea2gcb4oPMJxgHkjxY7TTuFe4Ev2g6b/1KA1T5F+1DXyLYAQ+zL+DQ/uiZcrdj8Mm4K2Bndwm/hgypjtSkIQCMqSfAMJNSVBanhqgIkGqLbXIMgo9Ip9lC2rEy4maI9isySkgG4ncaGwfKQrAuUOpXZYlNdUZsyqdodJ8CsvMW2SofppqUStTBPkToOmasvKLPQwS4kHEmVKxdsg24WpKiZIbHuiJ0/wC9D8n7SwNwTcoc9hptuhOk/axkuOigbWKdp9j4y3KzJnG6Vv6QDwJchASKAjJp0Ph1aM0uMg+DfRAGphug2J0s3+1+zNL5uzH1qHRBvi7CaTQqDYy3QFUqBbYb6Aa4AXPGpO6Dx8JFronTAdu3QSYmVwlwXFsrLyAxJTiJnjp2hmBui8vQExNSjT7FamFp8dE07f16HahUr+QOPkTixWWKcbXZq1SV9GeHZAvTyq0+ytTFtWDL7c3A/LziIOVljyLtofm4M65kxjRsXcqDmnD7oiV2PTeygHaXNbSZuclKJyMb/wBRHTx9IQKy4+bS5Bx5XF7ZGlmPVcO12KNTd1JBOSnGpcitO24pP4Bi3uf4ZRn1mOn9qMiu+To5vuSs52XiXBmgMjrouE17gvnkB9mSNiSnCioy2SXwBppP5CzdmoNmOalETnw+6QGnbrs2L7sfJplhj/2sxa3SKcXwbMqrJwHJLZZB5DXaZ4XwZsbbXJ3/ACsIyttHBlxJpEdOf02DadoenHLHbJCMXL5GQ/fRqFJ+7T5uL2s2XHLFSXNitQk4O0B49vdV8BKqePbJ0uxGXFu5+DoZ0qT/ACY5N/8AJSE4ZuL2+w5xUlaM2XhujVo25YnZCk8xf4GwaaAz9A6dtvsQaKpCs2P6kWqG9xtkxvspGKL2fZIKUa5ResSu/cqDbik+iKqS3RFwvG+GMjzJg5Utt+5Ea9Pk9rGzxrJCjDo29x0MPMmb5RhnB4cjrgbCppSa5G6tIRp/3JewDLTTixOWG1XEfkSsDJzEoXpsjcqbNUkp8dnPtqao24G+BAjUYtl0hOTTRzY96StHQypNciMP25Glwijl5NPKLpoCWnuN1ydnyGOKxxklyzPCKeJ2glrkQ3QdBbNyv3H5opSdIDC3QVWNp/uGuF9CJ8dGjT/dGLfuErLmwJclYJuLpmvKk42Ys/HQG2lKPAmeNr2B0cpN02apcxsqOflxu6EuOzo6OaK3rj2MudIaYVF7lXuRxdgYm1kpM0TX22NTCoLa7QyKsCLbCTYXDcf2vsY1arsz+9jsDuSsGFzrHzXAUMqddDNalVUYcT+9kG/ZGXsLyx2jsP7ETOlTAVCS20OhW2jLD96Rpx+5BcoRa4QqUaY7G/vorIlyAmFt0GptOmKtqfAeb2fuFaINMY0nGqEablGiP70jIPSYpfUVrg9FotLD6Nrv3M/j8WOUXceo2dHTpR4XQYpU406oGMdzH6hLhgY1T4Ii44E10NUp4o7bDXCBydIaHY5KcDLqMLhL6kOB2JtdDZcx5AxYsjk7fDNNqStmXK6yKuB6/aQMSXuyp7oq0KUm3yx0eU0yiYMzfuMklNfkyx4y0h0W1JUAM8bhzHsXNuVbvY2T5ijLkSUgsLb4p9F40lCohNWqYuLanS6sKtS2t0Ox5PkRL9z/AJCXHRIGSpPgBNNl9ipNp8FZW6b+5WL+m4v5Q6X7WysfVBoqEnH3HQnv/AnIVib3AbNl9mPUQ2ypG2HQnOk3bQrLJCDfQ7DxNJ/IWFc0G4pZkkvYNNkI3EqSpFYW1EN89lZBGW3o1Y8m6PLMUl91ew7B+0odNO+OiJKqoYl9iFSdSKCf7SlJrgt9AMgPdfDKaF29wyPK5IKSV2aYU0Z5JUMxt2UXKPPArJC09xo9wMqTiBmxRcXx0NcqYMeGDPqyDVCSfBWSCu0JxtmiHK5LAqLcX32FuomdJVQsA1k55LajJ3RnycMbjbEDoImWFl4+xmT9rNDHNcUxSgldIblZUDIXGLXYUXKLtMNlS6ZBTe6XIcopx4QiDds0QbqgFwc4ya9i7+6xjF5FS4At1JFJUwMbd1Y2XQATSfIqmpWhvsVHmdCgPrSTqXQxKEufkXm6ZWLpMyAzYfue33E3khLi+DYuXyTIlV0BUMznUZrgKUIexmycTVDIydrkAJRkuipJmrJFLEpJcsQ0L6P6/9k=" alt="Mortex Robot">
                        </div>
                        <div class="robot-info">
                            <div class="robot-info-row">
                                <div class="robot-info-label">Name</div>
                                <div class="robot-info-value">Mortex</div>
                            </div>
                            <div class="robot-info-row">
                                <div class="robot-info-label">Age</div>
                                <div class="robot-info-value">&lt; 1 year</div>
                            </div>
                            <div class="robot-info-row">
                                <div class="robot-info-label">Creator</div>
                                <div class="robot-info-value">Lars Vandecasteele</div>
                            </div>
                            <div class="robot-info-row">
                                <div class="robot-info-label">Size</div>
                                <div class="robot-info-value">25 × 160 × 180 mm</div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Status Card -->
                <div class="menu-card">
                    <div class="status-grid">
                        <div class="status-item">
                            <div class="status-item-label">Mood</div>
                            <div class="status-item-value" id="menu-mood">Happy 😊</div>
                        </div>
                        <div class="status-item">
                            <div class="status-item-label">Battery</div>
                            <div class="status-item-value" id="menu-battery">100%</div>
                        </div>
                        <div class="status-item">
                            <div class="status-item-label">Detected Person</div>
                            <div class="status-item-value" id="menu-person">No person detected</div>
                        </div>
                        <div class="status-item">
                            <div class="status-item-label">System</div>
                            <div class="status-item-value">🟢 Online</div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Right Column - Weather -->
            <div class="weather-card">
                <div>
                    <div class="weather-title">🌍 Weather</div>

                    <div class="weather-main">
                        <div class="weather-icon" id="weather-icon">⛅</div>
                        <div>
                            <div class="weather-temp" id="weather-temp">-- °C</div>
                            <div class="weather-location">Brugge, Belgium</div>
                        </div>
                    </div>

                    <div class="weather-details">
                        <div class="weather-detail">
                            <div class="weather-detail-icon">🌡️</div>
                            <div class="weather-detail-value" id="weather-temp-detail">--°C</div>
                            <div class="weather-detail-label">Temperature</div>
                        </div>
                        <div class="weather-detail">
                            <div class="weather-detail-icon">💧</div>
                            <div class="weather-detail-value" id="weather-humidity">--%</div>
                            <div class="weather-detail-label">Humidity</div>
                        </div>
                        <div class="weather-detail">
                            <div class="weather-detail-icon">💨</div>
                            <div class="weather-detail-value" id="weather-wind">-- km/h</div>
                            <div class="weather-detail-label">Wind Speed</div>
                        </div>
                    </div>
                </div>

                <div class="weather-footer">
                    <p class="weather-footer-text">Weather data provided by Open-Meteo</p>
                </div>
            </div>
        </div>
    </div>
</div>


<script>

    // ═══════════════════════════════════════════════════════════════
    // VOICE RECOGNITION - TWO STAGE SYSTEM
    // ═══════════════════════════════════════════════════════════════
    const SpeechRecognition=window.SpeechRecognition||window.webkitSpeechRecognition;
    let voiceActive=false;
    let recognition=null;
    let voiceFeedbackTimeout=null;
    let voiceAvailable=false;

    // Two-stage voice system state
    let voiceStage=0;  // 0=off, 1=waiting for wake word, 2=listening for command
    let listeningModeStartTime=0;
    let listeningModeOppositeTime=0;
    let eyeListeningDirection=1;  // 1=right, -1=left
    let listeningTimeoutHandle=null;

    function initVoiceRecognition(){
        console.log('[Voice] ==================== INIT ====================');

        if(!SpeechRecognition){
            console.error('[Voice] Speech Recognition API not available');
            setVoiceError('Browser does not support voice recognition');
            return false;
        }

        try{
            recognition=new SpeechRecognition();
            console.log('[Voice] SpeechRecognition object created');

            recognition.continuous=true;
            recognition.interimResults=true;
            recognition.lang='nl-NL';
            recognition.maxAlternatives=1;

            recognition.onstart=()=>{
                console.log('[Voice] ★ RECOGNITION STARTED ★');
                voiceActive=true;
                voiceStage=1;
                updateVoiceUI();
            };

            recognition.onresult=(event)=>{
                let finalTranscript='';
                let interimTranscript='';

                try{
                    for(let i=event.resultIndex;i<event.results.length;i++){
                        const result=event.results[i];
                        if(!result||!result[0]||!result[0].transcript)continue;

                        const transcript=result[0].transcript.toLowerCase().trim();
                        const isFinal=result.isFinal===true;
                        const confidence=(result[0].confidence||0)*100;

                        console.log(`[Voice] Transcript: "${transcript}" (final: ${isFinal}, conf: ${confidence.toFixed(0)}%)`);

                        if(isFinal){
                            finalTranscript+=transcript+' ';
                        }else{
                            interimTranscript+=transcript;
                        }
                    }
                }catch(err){
                    console.error('[Voice] Processing error:', err);
                }

                finalTranscript=finalTranscript.trim();
                const displayText=finalTranscript||interimTranscript;

                if(displayText){
                    updateVoiceTranscript(displayText);
                    console.log('[Voice] Display:', displayText, '| Stage:', voiceStage);

                    // STAGE 1: WAITING FOR WAKE WORD
                    if(voiceStage===1&&finalTranscript){
                        console.log('[Voice] [STAGE 1] Checking for wake word...');
                        if(detectWakeWord(finalTranscript)){
                            console.log('[Voice] ✓✓✓ WAKE WORD DETECTED ✓✓✓');
                            updateVoiceTranscript('');
                            enterListeningMode();
                        }
                    }

                    // STAGE 2: LISTENING FOR COMMAND
                    else if(voiceStage===2&&finalTranscript){
                        console.log('[Voice] [STAGE 2] Command received:', finalTranscript);
                        processVoiceCommand(finalTranscript);
                    }
                }
            };

            recognition.onerror=(event)=>{
                console.error('[Voice] Error:', event.error);
                const silentErrors=['no-speech','audio-capture','network'];
                if(!silentErrors.includes(event.error)){
                    setVoiceError(event.error);
                }

                if(['audio-capture','network','no-speech'].includes(event.error)){
                    setTimeout(()=>{
                        if(document.getElementById('voice-toggle-btn').classList.contains('active')){
                            try{recognition.start();}catch(e){}
                        }
                    },600);
                }
            };

            recognition.onend=()=>{
                console.log('[Voice] ★ RECOGNITION ENDED ★');
                voiceActive=false;

                if(document.getElementById('voice-toggle-btn').classList.contains('active')){
                    setTimeout(()=>{
                        try{if(recognition){recognition.start();}}catch(e){}
                    },600);
                }
            };

            voiceAvailable=true;
            console.log('[Voice] ✓ Ready');
            return true;
        }catch(e){
            console.error('[Voice] Init failed:', e);
            setVoiceError('Init failed');
            return false;
        }
    }

    function startVoiceRecognition(){
        if(!recognition)initVoiceRecognition();
        if(recognition){
            voiceActive=true;
            voiceStage=1;
            recognition.start();
            console.log('[Voice] ► STARTING - waiting for wake word...');
        }
    }

    function stopVoiceRecognition(){
        if(!recognition)return;
        try{
            voiceActive=false;
            voiceStage=0;
            exitListeningMode();
            recognition.abort();
            updateVoiceUI();
            updateVoiceTranscript('');
            console.log('[Voice] ⏹ STOPPED');
        }catch(e){}
    }

    function toggleVoice(){
        const btn=document.getElementById('voice-toggle-btn');
        if(voiceActive){
            stopVoiceRecognition();
            btn.classList.remove('active');
        }else{
            startVoiceRecognition();
            btn.classList.add('active');
        }
    }

    function updateVoiceUI(){
        const indicator=document.getElementById('voice-indicator');
        const btn=document.getElementById('voice-toggle-btn');

        if(voiceStage===2){
            indicator.textContent='👂 LISTENING for command...';
            indicator.className='listening';
            btn.textContent='🎤 ON (listening)';
        }else if(voiceStage===1){
            indicator.textContent='🎤 Say "Mortex"...';
            indicator.className='listening';
            btn.textContent='🎤 ON';
        }else{
            indicator.textContent='';
            indicator.className='';
            btn.textContent='🎤 OFF';
        }
    }

    function updateVoiceTranscript(text){
        const el=document.getElementById('voice-transcript');
        el.textContent=text?'"'+text+'"':'';
    }

    function setVoiceError(error){
        const indicator=document.getElementById('voice-indicator');
        indicator.textContent='❌ '+error;
        indicator.className='error';
        console.error('[Error]', error);
        clearTimeout(voiceFeedbackTimeout);
        voiceFeedbackTimeout=setTimeout(()=>{
            if(voiceStage>0)updateVoiceUI();
            else{indicator.textContent='';indicator.className='';}
        },3000);
    }

    // ═══════════════════════════════════════════════════════════════
    // STAGE 2: LISTENING MODE
    // ═══════════════════════════════════════════════════════════════
    function enterListeningMode(){
        console.log('[Listening] ===== ENTER LISTENING MODE =====');
        voiceStage=2;
        listeningModeStartTime=performance.now();
        listeningModeOppositeTime=0;
        eyeListeningDirection=1;
        updateVoiceUI();

        clearTimeout(listeningTimeoutHandle);

        // After 3 seconds with no command: switch eye direction
        listeningTimeoutHandle=setTimeout(()=>{
            if(voiceStage===2){
                console.log('[Listening] 3 seconds - no command - switching eye direction');
                eyeListeningDirection=-eyeListeningDirection;
                listeningModeOppositeTime=performance.now();

                // After 2 more seconds: exit listening mode
                listeningTimeoutHandle=setTimeout(()=>{
                    if(voiceStage===2){
                        console.log('[Listening] 5 seconds total - exiting listening mode');
                        exitListeningMode();
                    }
                }, 2000);
            }
        }, 3000);
    }

    function exitListeningMode(){
        console.log('[Listening] ===== EXIT LISTENING MODE =====');
        voiceStage=1;
        clearTimeout(listeningTimeoutHandle);
        eyeListeningDirection=1;
        updateVoiceUI();
        updateVoiceTranscript('');
    }


    // ═══════════════════════════════════════════════════════════════
    // INFO MENU SYSTEM
    // ═══════════════════════════════════════════════════════════════
    function openInfoMenu(){
        console.log('[Menu] Opening info menu');
        document.getElementById('info-menu').classList.remove('hidden');
        setTimeout(()=>document.getElementById('info-menu').classList.add('visible'), 10);
        updateMenuContent();
    }

    function closeInfoMenu(){
        console.log('[Menu] Closing info menu');
        document.getElementById('info-menu').classList.remove('visible');
        setTimeout(()=>{
            document.getElementById('info-menu').classList.add('hidden');
        }, 600);
    }

    function updateMenuContent(){
        // Time and date
        const now=new Date();
        const timeStr=now.toLocaleTimeString('nl-NL', {hour:'2-digit',minute:'2-digit',second:'2-digit'});
        const dateStr=now.toLocaleDateString('nl-NL', {weekday:'short', month:'short', day:'numeric', year:'numeric'});

        document.getElementById('menu-time').textContent=timeStr;
        document.getElementById('menu-date').textContent=dateStr;

        // Update time every second
        setInterval(()=>{
            const now=new Date();
            const timeStr=now.toLocaleTimeString('nl-NL', {hour:'2-digit',minute:'2-digit',second:'2-digit'});
            const dateStr=now.toLocaleDateString('nl-NL', {weekday:'short', month:'short', day:'numeric', year:'numeric'});
            const timeEl=document.getElementById('menu-time');
            const dateEl=document.getElementById('menu-date');
            if(timeEl)timeEl.textContent=timeStr;
            if(dateEl)dateEl.textContent=dateStr;
        }, 1000);

        // Mood based on current emotion
        const moodMap={
            [EM.NEUTRAL]:'Neutral 😐',
            [EM.HAPPY]:'Happy 😊',
            [EM.MAD]:'Angry 😠',
            [EM.SAD]:'Sad 😢',
            [EM.ECSTATIC]:'Excited 🎉',
            [EM.FURIOUS]:'Furious 😤'
        };
        const moodEl=document.getElementById('menu-mood');
        if(moodEl)moodEl.textContent=moodMap[globalMode]||'Unknown';

        // Detected person based on face recognition
        const personEl=document.getElementById('menu-person');
        if(personEl){
            if(faceDetected){
                if(knownPerson&&knownPerson.name){
                    personEl.textContent=knownPerson.name+' ✓';
                }else{
                    personEl.textContent='Stranger 👤';
                }
            }else{
                personEl.textContent='No person detected';
            }
        }

        // Fetch weather
        fetchWeather();
    }

    async function fetchWeather(){
        try{
            // Using Open-Meteo (free, no API key needed)
            const response=await fetch('https://api.open-meteo.com/v1/forecast?latitude=51.21&longitude=4.40&current=temperature_2m,relative_humidity_2m,weather_code,wind_speed_10m&temperature_unit=celsius&timezone=auto');
            const data=await response.json();
            const current=data.current;

            const temp=Math.round(current.temperature_2m);
            const humidity=current.relative_humidity_2m;
            const wind=Math.round(current.wind_speed_10m);
            const icon=getWeatherIcon(current.weather_code);

            // Update all weather elements
            const els={
                'weather-temp': temp+'°C',
                'weather-temp-detail': temp+'°C',
                'weather-humidity': humidity+'%',
                'weather-wind': wind+' km/h',
                'weather-icon': icon
            };

            for(const [id, val] of Object.entries(els)){
                const el=document.getElementById(id);
                if(el)el.textContent=val;
            }

            console.log('[Weather] Updated:', {temp, humidity, wind});
        }catch(e){
            console.error('[Weather] Failed:', e);
        }
    }

    function getWeatherIcon(code){
        if(code===0||code===1)return '☀️';
        if(code===2)return '⛅';
        if(code===3)return '☁️';
        if(code===45||code===48)return '🌫️';
        if(code===51||code===53||code===55)return '🌧️';
        if(code===61||code===63||code===65)return '🌧️';
        if(code===71||code===73||code===75)return '❄️';
        if(code===77)return '❄️';
        if(code===80||code===81||code===82)return '🌧️';
        if(code===85||code===86)return '❄️';
        if(code===95||code===96||code===99)return '⛈️';
        return '❓';
    }

    // ═══════════════════════════════════════════════════════════════
    // LISTENING REACTION - Visual feedback when wake word is detected
    // ═══════════════════════════════════════════════════════════════
    function triggerListeningReaction(){
        const now=performance.now();
        console.log('[Reaction] Blink + Look reaction triggered');

        // Blink twice
        startBlink();
        setTimeout(()=>startBlink(), 400);

        // Look to one side (towards detected face if available, otherwise random)
        if(cameraActive&&faceDetected&&faceGazeRawX!==0){
            // Look towards detected face
            leftEye.targetX=rightEye.targetX=clamp(faceGazeRawX*1.2, -1, 1);
            leftEye.targetY=rightEye.targetY=clamp(faceGazeRawY*0.8, -1, 1);
            console.log('[Reaction] Looking towards detected face');
        }else{
            // Look to a random side (left or right)
            const side=Math.random()<0.5?-1:1;
            leftEye.targetX=rightEye.targetX=side*0.6;
            leftEye.targetY=rightEye.targetY=0.15;
            console.log('[Reaction] Looking to side:', side>0?'right':'left');
        }

        userInputExpire=now+2000; // Keep eyes in listening position for 2 seconds
    }

    // ═══════════════════════════════════════════════════════════════
    // VOICE COMMAND PROCESSING WITH AI
    // ═══════════════════════════════════════════════════════════════
    function processVoiceCommand(transcript){
        console.log('[Command] Processing with AI:', transcript);

        const now=performance.now();

        // Wake up if sleeping
        if(wakeState===WAKE.SLEEPING){
            console.log('[Command] Robot sleeping, waking up');
            handleTap(now);
            setTimeout(()=>handleTap(now+100),100);
            setTimeout(()=>handleTap(now+200),200);
            return;
        }

        // Use AI to classify the intent
        const intent=classifyIntent(transcript);

        if(!intent){
            console.log('[Command] No intent matched - using AI system');
            // Send to AI system for intelligent response
            handleAIQuery(transcript);
            return;
        }

        // Execute based on intent type
        switch(intent.intent){
            case 'game':{
                console.log(`[Command] Executing game: ${intent.game}`);
                if(typeof arcadeSystem!=='undefined'){
                    arcadeSystem.toggleGame(intent.game);
                    // small positive feedback
                    globalMode=EM.HAPPY;
                    touchExpire=now+1200;
                }
                break;
            }
            case 'emotion':{
                console.log(`[Command] Executing emotion: ${intent.key}`);
                globalMode=intent.emotion;
                touchExpire=now+EMOTION_EXPIRE_MS;
                if(intent.bounce){
                    triggerBounce();
                }
                break;
            }

            case 'tracking':{
                console.log('[Command] Executing face tracking');
                if(cameraActive&&faceDetected){
                    faceGazeActive=true;
                    faceGazeStartTime=now;
                    faceGazeDuration=rnd(10000,20000);
                    globalMode=EM.HAPPY;
                    touchExpire=now+EMOTION_EXPIRE_MS;
                }
                break;
            }

            case 'interactive':{
                console.log('[Command] Executing interactive response');
                globalMode=EM.HAPPY;
                touchExpire=now+EMOTION_EXPIRE_MS;

                // Some interactive responses also bounce
                if(intent.key==='interactive' && Math.random()>0.5){
                    triggerBounce();
                }
                break;
            }

            case 'action':{
                console.log(`[Command] Executing action: ${intent.key}`);

                if(intent.key==='wink'){
                    if(wakeState===WAKE.AWAKE){
                        squintActive=true;
                        squintEye=Math.random()<0.5?0:1;
                        setTimeout(()=>{squintActive=false;},800);
                    }
                }
                else if(intent.key==='bounce'){
                    globalMode=EM.ECSTATIC;
                    touchExpire=now+EMOTION_EXPIRE_MS;
                    triggerBounce();
                }
                else if(intent.key==='explore'){
                    if(wakeState===WAKE.AWAKE){
                        autoGaze.nextMove=0; // Force new gaze immediately
                        globalMode=EM.NEUTRAL;
                    }
                }
                else if(intent.key==='sleepy'){
                    if(wakeState===WAKE.AWAKE){
                        wakeState=WAKE.GROGGY;
                        wakeStateStart=now;
                        grogginess=0.5;
                    }
                }
                else if(intent.key==='info'){
                    openInfoMenu();
                }
                else if(intent.key==='closemenu'){
                    closeInfoMenu();
                }
                break;
            }

            default:{
                console.log('[Command] Unknown intent type:', intent.intent);
                // Fallback to AI
                handleAIQuery(transcript);
            }
        }
    }

    // ═══════════════════════════════════════════════════════════════
    // CONSTANTS
    // ═══════════════════════════════════════════════════════════════
    const GAZE_RANGE_X=72,GAZE_RANGE_Y=48;
    const SMILE_VERT_SHRINK=0.14,SMILE_BOTTOM_OFFSET=0.18;
    const MAD_TILT_DEG=8;
    const EMOTION_EXPIRE_MS=2500;
    // Multiple CDN fallbacks for model weights
    const MODEL_URLS=[
        'https://unpkg.com/face-api.js@0.22.2/weights',
        'https://cdn.jsdelivr.net/npm/face-api.js@0.22.2/weights',
        'https://raw.githubusercontent.com/justadudewhohacks/face-api.js/master/weights',
    ];
    const STORAGE_KEY='robotface_person_v1';

    // ═══════════════════════════════════════════════════════════════
    // CANVAS
    // ═══════════════════════════════════════════════════════════════
    const canvas=document.getElementById('c');
    const ctx=canvas.getContext('2d');
    const zCanvas=document.getElementById('zcanvas');
    const zCtx=zCanvas.getContext('2d');
    let W,H;

    // ═══════════════════════════════════════════════════════════════
    // STATES
    // ═══════════════════════════════════════════════════════════════
    const EM={NEUTRAL:0,HAPPY:1,MAD:2,SAD:3,ECSTATIC:4,FURIOUS:5};
    const WAKE={SLEEPING:0,STIRRING:1,WAKING:2,GROGGY:3,AWAKE:4};

    // ═══════════════════════════════════════════════════════════════
    // LIGHTWEIGHT AI FOR DECISION MAKING & FUZZY MATCHING
    // ═══════════════════════════════════════════════════════════════

    // Fuzzy string matching - Levenshtein distance
    function levenshteinDistance(str1, str2){
        const track=Array(str2.length+1).fill(null).map(()=>Array(str1.length+1).fill(0));
        for(let i=0;i<=str1.length;i+=1){track[0][i]=i;}
        for(let j=0;j<=str2.length;j+=1){track[j][0]=j;}
        for(let j=1;j<=str2.length;j+=1){
            for(let i=1;i<=str1.length;i+=1){
                const indicator=str1[i-1]===str2[j-1]?0:1;
                track[j][i]=Math.min(track[j][i-1]+1,track[j-1][i]+1,track[j-1][i-1]+indicator);
            }
        }
        return track[str2.length][str1.length];
    }

    // Calculate similarity (0-1)
    function calculateSimilarity(str1, str2){
        const maxLen=Math.max(str1.length, str2.length);
        if(maxLen===0)return 1;
        const distance=levenshteinDistance(str1, str2);
        return 1-(distance/maxLen);
    }

    // Detect wake word "Mortex" with fuzzy matching
    function detectWakeWord(text){
        const words=text.split(/\s+/);
        for(const word of words){
            const similarity=calculateSimilarity(word.toLowerCase(), 'mortex');
            console.log(`[AI] Word "${word}" similarity to "mortex": ${(similarity*100).toFixed(1)}%`);
            if(similarity>0.75){  // 75% match is good enough
                console.log(`[AI] ✓ Wake word detected! (${word} → mortex at ${(similarity*100).toFixed(1)}%)`);
                return true;
            }
        }
        return false;
    }

    // Intent classification - figure out what the user wants
    const commandPatterns={
        'happy':{
            patterns:['smile','happy','lach','blij','laugh','grin','grinning','cheerful'],
            intent:'emotion',emotion:EM.HAPPY,bounce:false
        },
        'ecstatic':{
            patterns:['laugh','super blij','superblij','very happy','ecstatic','excited','jump','dance','bounce','super happy'],
            intent:'emotion',emotion:EM.ECSTATIC,bounce:true
        },
        'sad':{
            patterns:['sad','triest','verdrietig','unhappy','down','cry','crying','depressed'],
            intent:'emotion',emotion:EM.SAD,bounce:false
        },
        'mad':{
            patterns:['mad','boos','angry','upset','angry','annoyed','irritated'],
            intent:'emotion',emotion:EM.MAD,bounce:false
        },
        'furious':{
            patterns:['furious','razend','rage','very angry','extremely angry','livid'],
            intent:'emotion',emotion:EM.FURIOUS,bounce:false
        },
        'neutral':{
            patterns:['neutral','normal','neutraal','calm','relax','chill','reset'],
            intent:'emotion',emotion:EM.NEUTRAL,bounce:false
        },
        'follow':{
            patterns:['follow','volg','track','watch','watch me','look at me','see me','focus'],
            intent:'tracking'
        },
        'interactive':{
            patterns:['how are you','hoe gaat','how you doing','what up','wassup','hello','hi','hey','hallo','good morning','goedemorgen'],
            intent:'interactive'
        },
        'wink':{
            patterns:['wink','knipoog','blink','eye','close eye'],
            intent:'action'
        },
        'bounce':{
            patterns:['bounce','jump','spring','dance','wiggle'],
            intent:'action'
        },
        'explore':{
            patterns:['look around','kijk rond','rondkijken','look','glance','explore','curious'],
            intent:'action'
        },
        'sleepy':{
            patterns:['sleepy','moe','sleep','tired','rest','sleepy head'],
            intent:'action'
        },
        'info':{
            patterns:['weather','info','show info','status','show status','show menu'],
            intent:'action'
        },
        'closemenu':{
            patterns:['close menu','close','exit menu','back'],
            intent:'action'
        },
        'play_pong':{
            patterns:['pong','play pong','start pong','play ping pong','ping pong'],
            intent:'game',game:'pong'
        },
        'play_oxo':{
            patterns:['oxo','tic tac toe','boter kaas en eieren','3 op een rij','drie op een rij','play oxo','start oxo'],
            intent:'game',game:'oxo'
        },
        'play_pacman':{
            patterns:['pacman','pac-man','pakman','packman','play pacman','start pacman'],
            intent:'game',game:'pacman'
        }
    };

    // Classify user intent with fuzzy matching
    function classifyIntent(text){
        const textLower=text.toLowerCase();
        const words=textLower.split(/\s+/);

        let bestMatch=null;
        let bestScore=0;

        for(const [key, commandData] of Object.entries(commandPatterns)){
            for(const pattern of commandData.patterns){
                // Check for exact multi-word phrase match first
                if(pattern.includes(' ') && textLower.includes(pattern)){
                    // Multi-word patterns (like "close menu", "show info")
                    const score=0.95;
                    console.log(`[Intent] Exact multi-word match: "${pattern}" (${(score*100).toFixed(0)}%)`);
                    if(score>bestScore){
                        bestScore=score;
                        bestMatch={key, ...commandData, score};
                    }
                }
                // Check for single-word matches at word boundaries
                else if(!pattern.includes(' ')){
                    for(const word of words){
                        if(word===pattern){
                            // Exact word match
                            const score=0.95;
                            console.log(`[Intent] Exact word match: "${pattern}" (${(score*100).toFixed(0)}%)`);
                            if(score>bestScore){
                                bestScore=score;
                                bestMatch={key, ...commandData, score};
                            }
                        }
                        // Fuzzy match for typos
                        const similarity=calculateSimilarity(word, pattern);
                        if(similarity>0.85 && similarity<1.0){
                            console.log(`[Intent] Fuzzy word match: "${word}" ≈ "${pattern}" (${(similarity*100).toFixed(0)}%)`);
                            if(similarity>bestScore){
                                bestScore=similarity;
                                bestMatch={key, ...commandData, score:similarity};
                            }
                        }
                    }
                }
            }
        }

        if(bestMatch){
            console.log(`[Intent] ✓ Classified as: ${bestMatch.key} (confidence: ${(bestMatch.score*100).toFixed(0)}%)`);
            return bestMatch;
        }

        console.log('[Intent] No command pattern matched - will use AI');
        return null;
    }

    let wakeState=WAKE.SLEEPING,wakeStateStart=0;
    let globalMode=EM.NEUTRAL,touchExpire=0,madWindowExpire=0;
    let tapTimes=[],wakeTaps=[];
    let sleepBreath=0,sleepBodyY=0,wakeOpenVal=0,grogginess=1;
    let grogyDroopL=1,grogyDroopR=1,nextGrogyDroopTime=0;
    let bouncePhase=0,bounceStart=0,ecstaticBounceY=0,lastBKeyTime=0;
    let ecstaticCheekAlpha=0,ecstaticCheekStart=0;
    const BOUNCE_CYCLE_MS=260;
    let furiousShakeX=0,furiousShakeY=0;
    let nextBlinkTime=0,blinkPhase=0,blinkPhaseStart=0,blinkMinVScale=0.02;
    const keys={left:false,right:false,up:false,down:false};
    let userInputExpire=0;
    let autoGaze={tx:0,ty:0,nextMove:0};
    let squintActive=false,squintEye=0,nextSquintTime=0;
    let lastTime=0;

    // ── Face tracking ─────────────────────────────────────────────
    let cameraActive=false,modelsLoaded=false;
    let videoEl=null;
    let faceDetected=false,faceLostTimer=0;
    const FACE_LOST_MS=1200;
    let faceGazeX=0,faceGazeY=0;       // smoothed
    let faceGazeRawX=0,faceGazeRawY=0; // from detector
    // Timed gaze: follow face for 6-12s then wander, re-engage on next detection
    let faceGazeActive=false;        // currently following face
    let faceGazeStartTime=0;         // when we started following
    let faceGazeDuration=0;          // how long to follow this session (6000-12000ms)
    let faceGazeCooldown=0;          // when we can follow again

    // ── Known person ──────────────────────────────────────────────
    // {name:string, descriptors:Float32Array[]}
    let knownPerson=null;
    let personRecognised=false;
    let recognisedSince=0;
    const RECOGNITION_EXPIRE_MS=2500;
    let happyReactionFired=false;  // so we only trigger once per appearance

    // ═══════════════════════════════════════════════════════════════
    // HELPERS
    // ═══════════════════════════════════════════════════════════════
    function rnd(a,b){return a+Math.floor(Math.random()*(b-a+1));}
    function lerp(a,b,t){return a+(b-a)*t;}
    function clamp(v,a,b){return Math.max(a,Math.min(b,v));}
    function easeInOut(t){return t<0.5?2*t*t:1-Math.pow(-2*t+2,2)/2;}
    function easeOut(t){return 1-Math.pow(1-t,3);}
    function setDot(cls,txt){
        const d=document.getElementById('cam-dot');
        d.className=cls;
        document.getElementById('cam-txt').textContent=txt;
    }
    function setBadge(name){
        const b=document.getElementById('known-badge');
        if(name){b.textContent='👤 '+name;b.classList.add('visible');}
        else{b.classList.remove('visible');}
    }

    // ═══════════════════════════════════════════════════════════════
    // STORAGE
    // ═══════════════════════════════════════════════════════════════
    function savePerson(p){
        try{localStorage.setItem(STORAGE_KEY,JSON.stringify({name:p.name,descriptors:p.descriptors.map(d=>Array.from(d))}));}catch(e){}
    }
    function loadPerson(){
        try{
            const raw=localStorage.getItem(STORAGE_KEY);
            if(!raw)return null;
            const d=JSON.parse(raw);
            return{name:d.name,descriptors:d.descriptors.map(a=>new Float32Array(a))};
        }catch(e){return null;}
    }
    function deleteSavedPerson(){localStorage.removeItem(STORAGE_KEY);}

    // ═══════════════════════════════════════════════════════════════
    // Z PARTICLES
    // ═══════════════════════════════════════════════════════════════
    const zParticles=[];let nextZTime=0;
    function spawnZ(now){
        if(wakeState!==WAKE.SLEEPING||now<nextZTime)return;
        nextZTime=now+rnd(1800,4200);
        const side=Math.random()<0.5;
        zParticles.push({x:(side?W*.75:W*.25)+rnd(-30,30),y:H*.38,vy:-(0.28+Math.random()*.18),vx:(Math.random()-.5)*.35,alpha:0,maxAlpha:.13+Math.random()*.18,size:14+Math.random()*22,age:0,life:rnd(2800,5000),char:['z','z','Z','z','Z','Z'][Math.floor(Math.random()*6)],fadeInEnd:400,fadeOutStart:null});
    }
    function updateDrawZ(now,dt){
        spawnZ(now);zCtx.clearRect(0,0,W,H);
        if(wakeState!==WAKE.SLEEPING){zParticles.length=0;return;}
        for(let i=zParticles.length-1;i>=0;i--){
            const z=zParticles[i];z.age+=dt;z.x+=z.vx;z.y+=z.vy;
            if(z.fadeOutStart===null&&z.age>z.life*.65)z.fadeOutStart=z.age;
            if(z.age<z.fadeInEnd)z.alpha=lerp(0,z.maxAlpha,z.age/z.fadeInEnd);
            else if(z.fadeOutStart!==null)z.alpha=lerp(z.maxAlpha,0,(z.age-z.fadeOutStart)/(z.life-z.fadeOutStart));
            if(z.age>z.life||z.alpha<.005){zParticles.splice(i,1);continue;}
            zCtx.save();zCtx.globalAlpha=z.alpha;zCtx.font=`bold ${z.size}px 'Courier New',monospace`;zCtx.fillStyle='#3a8fff';zCtx.textAlign='center';zCtx.shadowColor='#1a5fff';zCtx.shadowBlur=8;zCtx.fillText(z.char,z.x,z.y);zCtx.restore();
        }
    }

    // ═══════════════════════════════════════════════════════════════
    // EYE CLASS
    // ═══════════════════════════════════════════════════════════════
    class Eye{
        constructor(isLeft){
            this.isLeft=isLeft;this.cx=0;this.cy=0;this.w=0;this.h=0;
            this.targetX=0;this.targetY=0;this.curX=0;this.curY=0;
            this.targetScale=1;this.curScale=1;this.targetVScale=1;this.curVScale=1;
            this.smileVal=0;this.madVal=0;this.sadVal=0;this.ecstaticVal=0;this.furiousVal=0;this.squintVal=0;
            this.sleepVScale=.20;this.topOuterDroop=0;this.mode=EM.NEUTRAL;
        }
        update(){
            const dx=this.targetX*GAZE_RANGE_X,dy=this.targetY*GAZE_RANGE_Y;
            this.curX+=(dx-this.curX)*.28;this.curY+=(dy-this.curY)*.28;
            const horiz=Math.max(0,this.isLeft?-this.targetX:this.targetX);
            this.targetScale=1+.12*horiz;this.curScale+=(this.targetScale-this.curScale)*.14;
            const asleep=wakeState!==WAKE.AWAKE;
            if(asleep)this.curVScale+=(this.sleepVScale-this.curVScale)*.055;
            else this.curVScale+=(this.targetVScale-this.curVScale)*.28;
            const isMad=this.mode===EM.MAD||this.mode===EM.FURIOUS;
            this.smileVal+=((this.mode===EM.HAPPY?1:0)-this.smileVal)*.12;
            this.madVal+=((isMad?1:0)-this.madVal)*.12;
            this.sadVal+=((this.mode===EM.SAD?1:0)-this.sadVal)*.12;
            this.ecstaticVal+=((this.mode===EM.ECSTATIC?1:0)-this.ecstaticVal)*.10;
            this.furiousVal+=((this.mode===EM.FURIOUS?1:0)-this.furiousVal)*.10;
            const sqT=(squintActive&&((this.isLeft&&squintEye===0)||(!this.isLeft&&squintEye===1)))?1:0;
            this.squintVal+=(sqT-this.squintVal)*.08;
        }
        _drawSleepEye(op){
            const s=this.curScale,cx=this.cx,cy=this.cy+sleepBodyY,hw=this.w*.46*s;
            const thick=lerp(hw*.15,hw*.32,op);
            ctx.save();ctx.globalAlpha=lerp(.25,.45,op);
            const gl=ctx.createRadialGradient(cx,cy,0,cx,cy,hw*1.15);gl.addColorStop(0,'rgba(0,220,240,.6)');gl.addColorStop(1,'rgba(0,150,180,0)');
            ctx.beginPath();ctx.ellipse(cx,cy,hw*1.15,thick*2.8,0,0,Math.PI*2);ctx.fillStyle=gl;ctx.fill();ctx.restore();
            ctx.save();ctx.globalAlpha=lerp(.55,.92,op);ctx.beginPath();
            ctx.moveTo(cx-hw,cy);ctx.bezierCurveTo(cx-hw*.5,cy-thick*.55,cx+hw*.5,cy-thick*.55,cx+hw,cy);
            ctx.bezierCurveTo(cx+hw*.5,cy+thick*1.1,cx-hw*.5,cy+thick*1.1,cx-hw,cy);ctx.closePath();
            const g=ctx.createLinearGradient(cx-hw,cy-thick,cx+hw,cy+thick*1.2);
            g.addColorStop(0,'#8ff8ff');g.addColorStop(.4,'#17e3e8');g.addColorStop(1,'#05c8d6');
            ctx.fillStyle=g;ctx.shadowColor='rgba(0,220,240,.5)';ctx.shadowBlur=22;ctx.fill();
            ctx.globalAlpha*=.5;ctx.beginPath();ctx.ellipse(cx-hw*.15,cy-thick*.18,hw*.32,thick*.28,-.1,0,Math.PI*2);ctx.fillStyle='rgba(255,255,255,.42)';ctx.fill();ctx.restore();
        }
        // ── Downward arc slot eye (ecstatic / superblij) ─────────────
        // Shape: a capsule slot bent along a downward-curved arc (upside-down smile).
        // Slot width = R/2 (quarter of diameter). Fillet ends = capsule = semicircle caps.
        // The arc is drawn below center, curving downward.
        _drawEcstaticEye(alpha,oy){
            const s=this.curScale,cx=this.cx,cy=this.cy+(oy||0);
            // Circle radius that the arc follows. Center above the eye so arc curves down.
            const R=this.w*.58*s;
            const slotW=R*.50;          // slot thickness = half of R
            const innerR=R-slotW;
            // Arc center is ABOVE the eye center → arc curves downward (upside-down smile)
            const arcCY=cy-R*.28;
            // Capsule cap radius = half slot width
            const capR=slotW*.5;
            // Angular span of the arc: covers roughly half-circle (π to 0 on bottom half)
            // Since center is above, the bottom arc (from π to 0 going clockwise) curves downward.
            const angleSpan=Math.PI*.99; // a bit less than π for a natural smile shape
            const aStart=Math.PI*.5+angleSpan*.6;  // left end angle
            const aEnd  =Math.PI*.5-angleSpan*.6;  // right end angle

            // Glow
            ctx.save();ctx.globalAlpha=alpha*.28;
            const gl=ctx.createRadialGradient(cx,arcCY,innerR*.6,cx,arcCY,R*1.35);
            gl.addColorStop(0,'rgba(0,240,255,.35)');gl.addColorStop(1,'rgba(0,200,255,0)');
            ctx.beginPath();ctx.arc(cx,arcCY,R*1.35,aEnd,aStart,true);ctx.fillStyle=gl;ctx.fill();
            ctx.restore();

            ctx.save();ctx.globalAlpha=alpha;

            // Build slot path:
            // 1. Outer arc from aStart → aEnd (clockwise, i.e. false = going right-downward)
            // 2. Right cap semicircle
            // 3. Inner arc from aEnd → aStart (counterclockwise)
            // 4. Left cap semicircle
            const oxL=Math.cos(aStart), oyL=Math.sin(aStart); // unit vec at left end
            const oxR=Math.cos(aEnd),   oyR=Math.sin(aEnd);   // unit vec at right end

            // Outer arc endpoints
            const outerLX=cx+R*oxL, outerLY=arcCY+R*oyL;
            const outerRX=cx+R*oxR, outerRY=arcCY+R*oyR;
            // Inner arc endpoints
            const innerLX=cx+innerR*oxL, innerLY=arcCY+innerR*oyL;
            const innerRX=cx+innerR*oxR, innerRY=arcCY+innerR*oyR;

            // Cap center points (midpoint between inner and outer at each end)
            const capLX=(outerLX+innerLX)*.5, capLY=(outerLY+innerLY)*.5;
            const capRX=(outerRX+innerRX)*.5, capRY=(outerRY+innerRY)*.5;

            // Tangent angle at each arc end (perpendicular to radius)
            const tanL=aStart+Math.PI*.5;  // tangent direction at left end
            const tanR=aEnd+Math.PI*.5;    // tangent direction at right end

            const path=new Path2D();
            // Outer arc: aStart → aEnd (false = clockwise for standard canvas)
            path.arc(cx,arcCY,R,aStart,aEnd,false);
            // Right cap: semicircle. Angle from tanR to tanR+π
            path.arc(capRX,capRY,capR,tanR,tanR+Math.PI,false);
            // Inner arc: aEnd → aStart (true = counter-clockwise)
            path.arc(cx,arcCY,innerR,aEnd,aStart,true);
            // Left cap: semicircle
            path.arc(capLX,capLY,capR,tanL+Math.PI,tanL,false);
            path.closePath();

            const g=ctx.createLinearGradient(cx-R,arcCY,cx+R,arcCY+R*.6);
            g.addColorStop(0,'#aaffff');g.addColorStop(.35,'#17e3e8');g.addColorStop(1,'#05c8d6');
            ctx.fillStyle=g;
            ctx.shadowColor='rgba(0,230,255,.65)';ctx.shadowBlur=22*s;
            ctx.fill(path);

            // Highlight along the arc
            ctx.save();ctx.globalAlpha=alpha*.32;
            const midR=(R+innerR)*.5;
            ctx.beginPath();
            ctx.arc(cx,arcCY,midR,aStart+.18,aEnd-.18,false);
            ctx.lineWidth=slotW*.22;ctx.strokeStyle='rgba(255,255,255,.7)';ctx.lineCap='round';ctx.stroke();
            ctx.restore();

            ctx.restore();
        }
        _buildPath(cs,cvs,tod){
            cs=cs!==undefined?cs:this.curScale;cvs=cvs!==undefined?cvs:this.curVScale;
            const smVM=Math.max(.02,1-this.smileVal*SMILE_VERT_SHRINK),sqVM=1-this.squintVal*.35,eVS=cvs*smVM*sqVM;
            const hw=.5*this.w*cs,hh=.5*this.h*cs*eVS;
            let TL={x:this.cx-hw,y:this.cy-hh},TR={x:this.cx+hw,y:this.cy-hh},BR={x:this.cx+hw,y:this.cy+hh},BL={x:this.cx-hw,y:this.cy+hh};
            const mOT=.5*this.h*eVS;
            if(this.madVal>.001){const mo=this.madVal*mOT*.5;if(this.isLeft)TR.y+=mo;else TL.y+=mo;}
            if(this.sadVal>.001){const so=this.sadVal*mOT*.5;if(this.isLeft)TL.y+=so;else TR.y+=so;}
            const sO=this.smileVal*this.h*SMILE_BOTTOM_OFFSET*cs*eVS;
            if(this.smileVal>.001){if(this.isLeft)BL.y-=sO;else BR.y-=sO;}
            if(tod&&tod>.001){const dr=tod*hh*.40;if(this.isLeft)TL.y+=dr;else TR.y+=dr;}
            const bR=Math.min(this.w,this.h)*.18,r=Math.min(bR*cs,hw,Math.abs(hh)),k=.5522847498;
            const p=new Path2D();
            p.moveTo(TL.x+r,TL.y);p.lineTo(TR.x-r,TR.y);p.bezierCurveTo(TR.x-r+r*k,TR.y,TR.x,TR.y+r-r*k,TR.x,TR.y+r);
            p.lineTo(BR.x,BR.y-r);p.bezierCurveTo(BR.x,BR.y-r+r*k,BR.x-r+r*k,BR.y,BR.x-r,BR.y);
            p.lineTo(BL.x+r,BL.y);p.bezierCurveTo(BL.x+r-r*k,BL.y,BL.x,BL.y-r+r*k,BL.x,BL.y-r);
            p.lineTo(TL.x,TL.y+r);p.bezierCurveTo(TL.x,TL.y+r-r*k,TL.x+r-r*k,TL.y,TL.x+r,TL.y);
            p.closePath();return p;
        }
        _eyeGrad(fv){
            function lp(a,b,t){return Math.round(a+(b-a)*t);}
            function h2r(h){const n=parseInt(h.slice(1),16);return[(n>>16)&255,(n>>8)&255,n&255];}
            const st=[[0,'#8ff8ff','#ff5555'],[.6,'#17e3e8','#e01010'],[1,'#05c8d6','#aa0000']];
            const g=ctx.createLinearGradient(this.cx,this.cy-this.h*.5,this.cx,this.cy+this.h*.5);
            st.forEach(([p,c,r2])=>{const[cr,cg,cb]=h2r(c),[rr,rg,rb]=h2r(r2);g.addColorStop(p,`rgb(${lp(cr,rr,fv)},${lp(cg,rg,fv)},${lp(cb,rb,fv)})`);});
            return g;
        }
        _drawCheeks(alpha,eVS){
            if(alpha<.005)return;
            const hw=.5*this.w*this.curScale,hh=.5*this.h*this.curScale*eVS;
            const ox=this.isLeft?-hw*.9:hw*.9,ckX=this.cx+ox,ckY=this.cy+hh*1.1;
            const rX=Math.max(this.w*.26*this.curScale,8),rY=Math.max(this.h*.15*this.curScale*eVS,6);
            const ck=ctx.createRadialGradient(ckX,ckY,0,ckX,ckY,rX);
            ck.addColorStop(0,`rgba(255,80,110,${.50*alpha})`);ck.addColorStop(1,'rgba(255,80,110,0)');
            ctx.save();ctx.scale(1,rY/rX);ctx.beginPath();ctx.arc(ckX,ckY*(rX/rY),rX,0,Math.PI*2);ctx.fillStyle=ck;ctx.fill();ctx.restore();
        }
        draw(now){
            const asleep=wakeState!==WAKE.AWAKE;
            if(asleep){
                if(wakeState===WAKE.WAKING||wakeState===WAKE.GROGGY){
                    const bl=clamp(wakeOpenVal,0,1);
                    ctx.save();ctx.globalAlpha=1-bl*.55;this._drawSleepEye(this.sleepVScale);ctx.restore();
                    if(bl>.1){ctx.save();ctx.globalAlpha=bl;this._drawNormalEye(now,1);ctx.restore();}
                }else{this._drawSleepEye(this.sleepVScale);}
                return;
            }
            this._drawNormalEye(now,1);
        }
        _drawNormalEye(now,ga){
            if(this.ecstaticVal>.97){
                ctx.save();ctx.globalAlpha=ga;this._drawEcstaticEye(1,ecstaticBounceY);
                if(ecstaticCheekAlpha>.005){const eVS=this.curVScale*Math.max(.02,1-this.smileVal*SMILE_VERT_SHRINK);this._drawCheeks(ecstaticCheekAlpha,eVS);}
                ctx.restore();return;
            }
            ctx.save();ctx.globalAlpha=ga;
            ctx.translate(this.curX+furiousShakeX,this.curY+furiousShakeY);
            const tR=(this.isLeft?MAD_TILT_DEG:-MAD_TILT_DEG)*this.madVal*Math.PI/180;
            ctx.translate(this.cx,this.cy);ctx.rotate(tR);ctx.translate(-this.cx,-this.cy);
            const smVM=Math.max(.02,1-this.smileVal*SMILE_VERT_SHRINK),sqVM=1-this.squintVal*.35,eVS=this.curVScale*smVM*sqVM;
            const fv=this.furiousVal,tod=this.topOuterDroop||0;
            const gRX=this.w*.55*this.curScale,gRY=this.h*.50*this.curScale*eVS;
            const gc0=fv>.05?`rgba(255,${Math.round(60*(1-fv))},${Math.round(60*(1-fv))},.60)`:'rgba(0,240,255,.55)';
            const glow=ctx.createRadialGradient(this.cx,this.cy-8,4,this.cx,this.cy,Math.max(gRX,gRY));
            glow.addColorStop(0,gc0);glow.addColorStop(.5,fv>.05?'rgba(180,0,0,.12)':'rgba(0,200,220,.18)');glow.addColorStop(1,'rgba(0,0,0,0)');
            ctx.save();ctx.beginPath();ctx.ellipse(this.cx,this.cy,gRX*1.35,gRY*1.35,0,0,Math.PI*2);ctx.fillStyle=glow;ctx.fill();ctx.restore();
            if(this.ecstaticVal>.02){ctx.save();this._drawEcstaticEye(this.ecstaticVal,ecstaticBounceY);if(ecstaticCheekAlpha>.005)this._drawCheeks(ecstaticCheekAlpha*this.ecstaticVal,eVS);ctx.restore();}
            const na=1-this.ecstaticVal;if(na<.02){ctx.restore();return;}
            ctx.globalAlpha=ga*na;
            ctx.save();ctx.shadowColor=fv>.3?`rgba(255,0,0,${.3+fv*.5})`:'rgba(0,230,255,.22)';ctx.shadowBlur=(fv>.3?50:28)*this.curScale;ctx.shadowOffsetX=10*this.curScale;ctx.shadowOffsetY=12*this.curScale;ctx.fillStyle='rgba(0,0,0,.22)';ctx.fill(this._buildPath(this.curScale*1.02,this.curVScale*1.02,tod));ctx.restore();
            ctx.save();ctx.globalAlpha=.28*na*ga;ctx.fillStyle=this._eyeGrad(fv);ctx.fill(this._buildPath(this.curScale*1.08,this.curVScale*1.08,tod));ctx.restore();
            ctx.globalAlpha=ga*na;ctx.fillStyle=this._eyeGrad(fv);ctx.fill(this._buildPath(this.curScale,this.curVScale,tod));
            if(this.smileVal>.001)this._drawCheeks(this.smileVal,eVS);
            const iR=Math.min(this.w,this.h)*.18*.9*this.curScale;
            const hx1=this.cx-this.w*.34*this.curScale,hy1=this.cy-this.h*.28*this.curScale*eVS;
            const hx2=this.cx+this.w*.04*this.curScale,hy2=this.cy+this.h*.05*this.curScale*eVS;
            const hl=ctx.createRadialGradient(hx1,hy1,0,hx1,hy1,hx2-hx1);hl.addColorStop(0,'rgba(255,255,255,.38)');hl.addColorStop(1,'rgba(255,255,255,0)');
            ctx.beginPath();ctx.roundRect(hx1,hy1,hx2-hx1,hy2-hy1,iR);ctx.fillStyle=hl;ctx.fill();
            ctx.restore();
        }
    }

    const leftEye=new Eye(true),rightEye=new Eye(false);
    function recomputeLayout(){
        W=canvas.width=zCanvas.width=window.innerWidth;H=canvas.height=zCanvas.height=window.innerHeight;
        leftEye.cx=W*.25;rightEye.cx=W*.75;leftEye.cy=rightEye.cy=H*.50;
        const s=clamp(Math.min(W,H)*.29,100,920);
        leftEye.w=leftEye.h=rightEye.w=rightEye.h=s;
        leftEye.curScale=leftEye.targetScale=rightEye.curScale=rightEye.targetScale=1;
        blinkMinVScale=clamp(((1.5/25.4)*96)/s,.02,.35);
    }

    // ═══════════════════════════════════════════════════════════════
    // FACE TRACKING & RECOGNITION
    // ═══════════════════════════════════════════════════════════════
    let faceLoopActive=false;

    // CDN sources for face-api.js library itself
    const FACEAPI_SCRIPT_URLS=[
        'https://unpkg.com/face-api.js@0.22.2/dist/face-api.min.js',
        'https://cdn.jsdelivr.net/npm/face-api.js@0.22.2/dist/face-api.min.js',
    ];

    async function loadFaceApiScript(onProgress){
        // Try injecting script tag directly first (fastest)
        for(const url of FACEAPI_SCRIPT_URLS){
            try{
                onProgress(`Script laden van ${new URL(url).hostname}…`, 2);
                await new Promise((resolve,reject)=>{
                    const s=document.createElement('script');
                    s.src=url;
                    s.onload=resolve;
                    s.onerror=()=>reject(new Error('script tag blocked'));
                    document.head.appendChild(s);
                    setTimeout(()=>reject(new Error('timeout')),12000);
                });
                if(typeof faceapi!=='undefined') return; // success
            }catch(e){
                console.warn('Script tag load failed:',e.message);
            }
            // Try fetch → blob URL (bypasses some CSP restrictions)
            try{
                onProgress(`Script ophalen via fetch (${new URL(url).hostname})…`, 4);
                const res=await fetch(url);
                if(!res.ok) throw new Error(`HTTP ${res.status}`);
                const code=await res.text();
                const blob=new Blob([code],{type:'application/javascript'});
                const blobUrl=URL.createObjectURL(blob);
                await new Promise((resolve,reject)=>{
                    const s=document.createElement('script');
                    s.src=blobUrl;
                    s.onload=()=>{URL.revokeObjectURL(blobUrl);resolve();};
                    s.onerror=()=>{URL.revokeObjectURL(blobUrl);reject(new Error('blob script failed'));};
                    document.head.appendChild(s);
                    setTimeout(()=>reject(new Error('timeout')),15000);
                });
                if(typeof faceapi!=='undefined') return; // success
            }catch(e){
                console.warn('Fetch+blob load failed:',e.message);
            }
        }
        throw new Error(
            `face-api.js kon niet geladen worden.\n\n`+
            `Dit bestand heeft een internetverbinding nodig om de AI-bibliotheek te laden.\n\n`+
            `Mogelijke oplossingen:\n`+
            `• Open het bestand direct in je browser (dubbelklik het .html bestand)\n`+
            `• Schakel ad-blocker/VPN uit voor deze pagina\n`+
            `• Probeer een andere browser (Chrome/Firefox)\n\n`+
            `Zonder camera werkt de robot ook — dan kun je de muis gebruiken.`
        );
    }

    async function loadModelsFromUri(onProgress){
        for(const url of MODEL_URLS){
            try{
                onProgress('Model 1/3 laden…',35);
                await faceapi.nets.tinyFaceDetector.loadFromUri(url);
                onProgress('Model 2/3 laden…',60);
                await faceapi.nets.faceLandmark68TinyNet.loadFromUri(url);
                onProgress('Model 3/3 laden…',82);
                await faceapi.nets.faceRecognitionNet.loadFromUri(url);
                onProgress('Klaar! 🤖',100);
                modelsLoaded=true;
                return;
            }catch(e){
                console.warn('Models failed from',url,e.message);
            }
        }
        throw new Error(
            `AI-modellen konden niet geladen worden.\n\n`+
            `De bibliotheek is geladen maar de modelbestanden (~6MB) zijn niet bereikbaar.\n`+
            `Controleer je internetverbinding en probeer opnieuw.`
        );
    }

    async function initFaceApi(onProgress){
        onProgress('Bibliotheek laden…',1);
        if(typeof faceapi==='undefined'||!faceapi.nets){
            await loadFaceApiScript(onProgress);
        }
        onProgress('Modellen downloaden…',30);
        await loadModelsFromUri(onProgress);
    }

    let dbg={frames:0,detections:0,errors:0,lastError:'',videoState:'',modelOk:false};
    function updateDebug(){
        const p=document.getElementById('debug-panel');
        if(!p)return;
        p.innerHTML=
            `faceapi: ${typeof faceapi!=='undefined'?'✓':'✗'} | `+
            `models: ${dbg.modelOk?'✓':'✗'}<br>`+
            `video: ${dbg.videoState} | frames: ${dbg.frames}<br>`+
            `detections: ${dbg.detections} | errors: ${dbg.errors}<br>`+
            (dbg.lastError?`<span style="color:#f88">${dbg.lastError.slice(0,60)}</span>`:'');
    }

    async function startCameraStream(){
        const stream=await navigator.mediaDevices.getUserMedia({
            video:{facingMode:'user',width:{ideal:320},height:{ideal:240}},audio:false
        });
        videoEl=document.createElement('video');
        videoEl.srcObject=stream;
        videoEl.muted=true;
        videoEl.setAttribute('playsinline','');
        videoEl.setAttribute('crossorigin','anonymous');
        // Must be in DOM for some browsers to decode frames
        videoEl.style.cssText='position:fixed;opacity:0;width:1px;height:1px;pointer-events:none;';
        document.body.appendChild(videoEl);
        await videoEl.play();
        // Wait until we actually have video dimensions
        await new Promise(res=>{
            const check=()=>{if(videoEl.videoWidth>0){res();}else{setTimeout(check,50);}};
            check();
        });
        cameraActive=true;
        setDot('on','Camera actief');
        dbg.videoState=`${videoEl.videoWidth}×${videoEl.videoHeight}`;
        updateDebug();
        if(!faceLoopActive){faceLoopActive=true;runFaceLoop();}
    }

    async function runFaceLoop(){
        // Verify models are really loaded before starting
        dbg.modelOk=(typeof faceapi!=='undefined' && faceapi.nets.tinyFaceDetector.isLoaded);
        if(!dbg.modelOk){
            dbg.lastError='Models not loaded - detection skipped';
            updateDebug();
            setDot('','Modellen niet geladen');
            return;
            arcadeSystem.draw(ctx, now);
        }
        const opts=new faceapi.TinyFaceDetectorOptions({inputSize:160,scoreThreshold:.35});
        // Offscreen canvas - fixes detection in sandboxed iframes where video pixels are blocked
        const snap=document.createElement('canvas');
        const snapCtx=snap.getContext('2d');
        let consecErrors=0;
        while(cameraActive){
            await new Promise(r=>setTimeout(r,120));
            if(!videoEl||videoEl.readyState<2){
                dbg.videoState='readyState='+(videoEl?videoEl.readyState:'null');
                updateDebug();
                continue;
            }
            dbg.frames++;
            dbg.videoState=`${videoEl.videoWidth}x${videoEl.videoHeight} rs=${videoEl.readyState}`;
            try{
                // Draw video frame to canvas first (key fix for iframe/sandbox environments)
                snap.width=videoEl.videoWidth||320;
                snap.height=videoEl.videoHeight||240;
                snapCtx.drawImage(videoEl,0,0,snap.width,snap.height);
                let det;
                if(knownPerson){
                    det=await faceapi.detectSingleFace(snap,opts).withFaceLandmarks(true).withFaceDescriptor();
                }else{
                    det=await faceapi.detectSingleFace(snap,opts);
                }
                consecErrors=0;
                if(det){
                    dbg.detections++;
                    const b=det.detection?det.detection.box:det.box;
                    const vw=videoEl.videoWidth||320,vh=videoEl.videoHeight||240;
                    faceGazeRawX=(1-(b.x+b.width/2)/vw-0.5)*3.2;
                    faceGazeRawY=((b.y+b.height/2)/vh-0.5)*3.2;
                    faceDetected=true;faceLostTimer=performance.now();
                    setDot('on',`Gezicht (${dbg.detections})`);
                    // recognition
                    if(det.descriptor&&knownPerson){
                        let minDist=Infinity;
                        for(const desc of knownPerson.descriptors){
                            const d=faceapi.euclideanDistance(det.descriptor,new Float32Array(desc));
                            if(d<minDist)minDist=d;
                        }
                        if(minDist<0.55){
                            const wasNew=!personRecognised;
                            personRecognised=true;recognisedSince=performance.now();
                            setDot('known',knownPerson.name);
                            setBadge(knownPerson.name);
                            if(wasNew&&wakeState===WAKE.AWAKE&&!happyReactionFired){
                                happyReactionFired=true;
                                triggerKnownPersonReaction();
                            }
                        }else{checkRecognitionExpiry();}
                    }else{checkRecognitionExpiry();}
                }else{
                    if(performance.now()-faceLostTimer>FACE_LOST_MS){
                        faceDetected=false;
                        checkRecognitionExpiry();
                        setDot('search',`Zoeken… (${dbg.frames}f)`);
                    }
                }
            }catch(e){
                dbg.errors++;
                dbg.lastError=e.message||String(e);
                consecErrors++;
                // After 10 consecutive errors, stop and show message
                if(consecErrors>10){
                    setDot('','Detectie fout: '+dbg.lastError.slice(0,30));
                    faceLoopActive=false;
                    updateDebug();
                    return;
                }
            }
            if(dbg.frames%30===0)updateDebug();
        }
    }

    function checkRecognitionExpiry(){
        if(personRecognised&&performance.now()-recognisedSince>RECOGNITION_EXPIRE_MS){
            personRecognised=false;happyReactionFired=false;
            setBadge(null);
            if(globalMode===EM.HAPPY||globalMode===EM.ECSTATIC){globalMode=EM.NEUTRAL;touchExpire=0;}
            if(cameraActive)setDot('on','Camera actief');
        }
    }

    function triggerKnownPersonReaction(){
        // First go happy, then after a beat go ecstatic with bounce
        globalMode=EM.HAPPY;touchExpire=performance.now()+EMOTION_EXPIRE_MS*2;
        setTimeout(()=>{
            if(personRecognised&&wakeState===WAKE.AWAKE){
                globalMode=EM.ECSTATIC;touchExpire=performance.now()+EMOTION_EXPIRE_MS*2;
                triggerBounce();
            }
        },1000);
    }

    function updateFaceGaze(now){
        if(!cameraActive)return;
        if(now<userInputExpire)return;
        if(faceDetected){
            // Start a new gaze session if not active and cooldown passed
            if(!faceGazeActive&&now>faceGazeCooldown){
                faceGazeActive=true;
                faceGazeStartTime=now;
                faceGazeDuration=rnd(6000,12000);
            }
            if(faceGazeActive){
                // Smoothly follow face
                faceGazeX+=(faceGazeRawX-faceGazeX)*.35;
                faceGazeY+=(faceGazeRawY-faceGazeY)*.35;
                leftEye.targetX=rightEye.targetX=clamp(faceGazeX,-1,1);
                leftEye.targetY=rightEye.targetY=clamp(faceGazeY,-1,1);
                // End session after duration
                if(now-faceGazeStartTime>faceGazeDuration){
                    faceGazeActive=false;
                    faceGazeCooldown=now+rnd(4000,9000); // wait before re-engaging
                }
            }
            // else: cooldown active, let autoGaze handle it
        }else{
            // No face: deactivate gaze session
            if(faceGazeActive){
                faceGazeActive=false;
                faceGazeCooldown=now+rnd(2000,5000);
            }
        }
    }

    // ── Registration ─────────────────────────────────────────────
    let registering=false;
    async function startRegistration(){
        if(registering)return;
        if(!modelsLoaded||!cameraActive){alert('Camera is niet actief.');return;}
        const nameEl=document.getElementById('reg-name');
        const name=nameEl.value.trim();
        if(!name){nameEl.focus();return;}
        registering=true;
        document.getElementById('reg-start-btn').disabled=true;
        const status=document.getElementById('reg-status');
        const bar=document.getElementById('reg-bar');
        const opts=new faceapi.TinyFaceDetectorOptions({inputSize:224,scoreThreshold:.50});
        // Use canvas snapshot for registration too (same iframe fix)
        const regSnap=document.createElement('canvas');
        const regCtx=regSnap.getContext('2d');
        const descriptors=[];
        const SAMPLES=8;
        for(let i=0;i<SAMPLES;i++){
            status.textContent=`Sample ${i+1}/${SAMPLES} opnemen… (kijk recht in de camera)`;
            bar.style.width=`${(i/SAMPLES)*100}%`;
            await new Promise(r=>setTimeout(r,350));
            try{
                regSnap.width=videoEl.videoWidth||320;
                regSnap.height=videoEl.videoHeight||240;
                regCtx.drawImage(videoEl,0,0,regSnap.width,regSnap.height);
                const res=await faceapi.detectSingleFace(regSnap,opts).withFaceLandmarks(true).withFaceDescriptor();
                if(res)descriptors.push(Array.from(res.descriptor));
            }catch(e){console.warn('reg sample error',e);}
        }
        bar.style.width='100%';
        registering=false;
        document.getElementById('reg-start-btn').disabled=false;
        if(descriptors.length<3){
            status.textContent=`Slechts ${descriptors.length} samples – probeer opnieuw in betere belichting.`;
            bar.style.width='0%';return;
        }
        knownPerson={name,descriptors};
        savePerson(knownPerson);
        status.textContent=`✓ ${name} geregistreerd met ${descriptors.length} samples!`;
        updateRegExisting();
        happyReactionFired=false;
    }

    function deleteRegistration(){
        if(!confirm('Registratie verwijderen?'))return;
        knownPerson=null;deleteSavedPerson();
        personRecognised=false;happyReactionFired=false;setBadge(null);
        if(cameraActive)setDot('on','Camera actief');
        updateRegExisting();
        document.getElementById('reg-status').textContent='Registratie verwijderd.';
    }

    function updateRegExisting(){
        const el=document.getElementById('reg-existing');
        const info=document.getElementById('reg-person-info');
        if(knownPerson){
            el.style.display='block';
            info.textContent=`👤 ${knownPerson.name}  (${knownPerson.descriptors.length} samples)`;
        }else{
            el.style.display='none';
        }
    }

    // ── UI screens ────────────────────────────────────────────────
    async function privacyAccept(withCamera){
        const btnWrap=document.getElementById('ui-main-btns');
        const loadBarWrap=document.getElementById('load-bar-wrap');
        const loadStatus=document.getElementById('load-status');
        // hide buttons
        document.querySelectorAll('#screen-privacy .btn').forEach(b=>b.style.display='none');
        if(withCamera){
            loadBarWrap.style.display='block';
            try{
                await initFaceApi((msg,pct)=>{
                    loadStatus.textContent=msg;
                    document.getElementById('load-bar').style.width=pct+'%';
                });
                await startCameraStream();
            }catch(e){
                const msg=e.message||'Onbekende fout';
                loadStatus.innerHTML=`<span style="color:#f88;font-size:.85em;white-space:pre-wrap;">${msg}</span>`;
                loadStatus.style.color='#f88';
                // Show buttons again so user can retry or continue without camera
                const retryBtn=document.createElement('button');
                retryBtn.className='btn';retryBtn.style.marginTop='12px';
                retryBtn.textContent='↺ Opnieuw proberen';
                retryBtn.onclick=()=>{loadStatus.innerHTML='';loadStatus.style.color='';retryBtn.remove();privacyAccept(true);};
                loadStatus.after(retryBtn);
                const skipBtn=document.createElement('button');
                skipBtn.className='btn';skipBtn.style.marginTop='12px';
                skipBtn.textContent='Zonder camera verdergaan';
                skipBtn.onclick=()=>privacyAccept(false);
                retryBtn.after(skipBtn);
                return;
            }
        }
        document.getElementById('screen-privacy').classList.add('hidden');
    }

    function openRegister(){
        const s=document.getElementById('screen-register');
        s.classList.remove('hidden');
        // Mirror video into register preview
        const rv=document.getElementById('reg-video');
        const ro=document.getElementById('reg-overlay');
        if(videoEl&&cameraActive){
            rv.srcObject=videoEl.srcObject;rv.play();
            ro.style.display='none';
        }else{
            ro.textContent='Camera niet actief';
        }
        document.getElementById('reg-status').textContent=knownPerson?'Bestaande registratie gevonden.':'Vul je naam in en klik op Start.';
        document.getElementById('reg-bar').style.width='0%';
        updateRegExisting();
    }
    function closeRegister(){document.getElementById('screen-register').classList.add('hidden');}

    // ═══════════════════════════════════════════════════════════════
    // SLEEP / WAKE / BLINK / GAZE / SHAKE / BOUNCE
    // ═══════════════════════════════════════════════════════════════
    function updateSleep(now){
        const t=now/1000;
        if(wakeState===WAKE.SLEEPING){
            sleepBreath=(Math.sin(t*Math.PI*.36)*.5+.5);sleepBodyY=sleepBreath*6;
            const so=.18+sleepBreath*.08;leftEye.sleepVScale=so;rightEye.sleepVScale=so;
            leftEye.topOuterDroop=rightEye.topOuterDroop=0;wakeOpenVal*=.97;
        }else if(wakeState===WAKE.STIRRING){
            const el=now-wakeStateStart,dur=1800;
            if(el>dur){wakeState=WAKE.SLEEPING;wakeStateStart=now;wakeTaps=[];}
            else{const p=el/dur,pt=.22;let o=p<pt?easeOut(p/pt)*.45:lerp(.45,.18,easeInOut((p-pt)/(1-pt)));o=Math.max(.18,o);leftEye.sleepVScale=o;rightEye.sleepVScale=o;sleepBodyY=sleepBreath*3*(1-p);}
        }else if(wakeState===WAKE.WAKING){
            const el=now-wakeStateStart,PH=[1800,3500,5000,6500];
            if(el<PH[0]){const p=el/PH[0];leftEye.sleepVScale=rightEye.sleepVScale=lerp(.18,.55,easeOut(p));leftEye.topOuterDroop=rightEye.topOuterDroop=easeOut(p);wakeOpenVal=0;sleepBodyY=lerp(sleepBodyY,0,.025);}
            else if(el<PH[1]){const p=(el-PH[0])/(PH[1]-PH[0]);leftEye.sleepVScale=rightEye.sleepVScale=.55;leftEye.topOuterDroop=rightEye.topOuterDroop=1;if(now>=autoGaze.nextMove){autoGaze.tx=(Math.random()*2-1)*.65;autoGaze.ty=(Math.random()*2-1)*.4;autoGaze.nextMove=now+rnd(450,950);}leftEye.targetX=rightEye.targetX=autoGaze.tx;leftEye.targetY=rightEye.targetY=autoGaze.ty;wakeOpenVal=lerp(0,.22,p);sleepBodyY*=.97;}
            else if(el<PH[2]){const p=(el-PH[1])/(PH[2]-PH[1]);leftEye.sleepVScale=rightEye.sleepVScale=lerp(.55,.75,easeOut(p));leftEye.topOuterDroop=rightEye.topOuterDroop=lerp(1,.35,easeOut(p));wakeOpenVal=lerp(.22,.55,p);sleepBodyY*=.97;}
            else if(el<PH[3]){const p=(el-PH[2])/(PH[3]-PH[2]);leftEye.sleepVScale=rightEye.sleepVScale=lerp(.75,1,easeOut(p));leftEye.topOuterDroop=rightEye.topOuterDroop=lerp(.35,0,easeOut(p));wakeOpenVal=lerp(.55,1,p);sleepBodyY*=.97;}
            else{wakeState=WAKE.GROGGY;wakeStateStart=now;leftEye.sleepVScale=rightEye.sleepVScale=1;leftEye.topOuterDroop=rightEye.topOuterDroop=0;wakeOpenVal=1;sleepBodyY=0;grogyDroopL=lerp(.55,.85,Math.random());grogyDroopR=lerp(.55,.85,Math.random());nextGrogyDroopTime=now+rnd(1200,2800);}
        }else if(wakeState===WAKE.GROGGY){
            const el=now-wakeStateStart,dur=3000;
            if(el>dur){wakeState=WAKE.AWAKE;grogginess=0;leftEye.targetVScale=rightEye.targetVScale=1;leftEye.topOuterDroop=rightEye.topOuterDroop=0;nextBlinkTime=now+rnd(800,3000);grogyDroopL=lerp(.88,.95,Math.random());grogyDroopR=lerp(.88,.95,Math.random());nextGrogyDroopTime=now+rnd(2000,5000);}
            else{grogginess=1-easeOut(el/dur);leftEye.targetVScale=lerp(1,grogyDroopL,grogginess);rightEye.targetVScale=lerp(1,grogyDroopR,grogginess);if(now>nextGrogyDroopTime){grogyDroopL=lerp(.55,.85,Math.random());grogyDroopR=lerp(.55,.85,Math.random());nextGrogyDroopTime=now+rnd(800,2000);}leftEye.topOuterDroop=rightEye.topOuterDroop=grogginess*.6;}
        }
    }
    function updateGrogyDroop(now){
        if(wakeState!==WAKE.AWAKE||globalMode!==EM.NEUTRAL)return;
        if(now>nextGrogyDroopTime){grogyDroopL=lerp(.88,1,Math.random());grogyDroopR=lerp(.88,1,Math.random());nextGrogyDroopTime=now+rnd(3000,9000);}
        if(blinkPhase===0){leftEye.targetVScale+=(grogyDroopL-leftEye.targetVScale)*.012;rightEye.targetVScale+=(grogyDroopR-rightEye.targetVScale)*.012;}
    }
    function startBlink(){
        if(wakeState!==WAKE.AWAKE)return;
        if(!(globalMode===EM.NEUTRAL||globalMode===EM.HAPPY||globalMode===EM.ECSTATIC))return;
        blinkPhase=1;blinkPhaseStart=performance.now();leftEye.targetVScale=rightEye.targetVScale=blinkMinVScale;
    }
    function updateBlink(now){
        if(wakeState!==WAKE.AWAKE){blinkPhase=0;return;}
        const ok=globalMode===EM.NEUTRAL||globalMode===EM.HAPPY||globalMode===EM.ECSTATIC;
        if(!ok){blinkPhase=0;nextBlinkTime=now+rnd(800,5000);leftEye.targetVScale=rightEye.targetVScale=1;return;}
        if(blinkPhase===0){if(!nextBlinkTime)nextBlinkTime=now+rnd(800,5000);else if(now>=nextBlinkTime)startBlink();}
        else if(blinkPhase===1){if(now-blinkPhaseStart>=90+rnd(0,30)){blinkPhase=2;blinkPhaseStart=now;leftEye.targetVScale=rightEye.targetVScale=blinkMinVScale;}}
        else if(blinkPhase===2){if(now-blinkPhaseStart>=55+rnd(0,40)){blinkPhase=3;blinkPhaseStart=now;leftEye.targetVScale=rightEye.targetVScale=1;}}
        else if(blinkPhase===3){if(now-blinkPhaseStart>=90+rnd(0,30)){blinkPhase=0;nextBlinkTime=now+rnd(800,5000);leftEye.targetVScale=rightEye.targetVScale=1;}}
    }
    function triggerBounce(){bouncePhase=1;bounceStart=performance.now();ecstaticBounceY=0;ecstaticCheekAlpha=0;}
    function updateEcstaticBounce(now){
        if(bouncePhase===0){ecstaticBounceY*=.85;if(ecstaticCheekAlpha>0)ecstaticCheekAlpha=Math.max(0,ecstaticCheekAlpha-.008);return;}
        if(bouncePhase===1){const el=now-bounceStart,tot=BOUNCE_CYCLE_MS*3;if(el>=tot){bouncePhase=2;ecstaticBounceY=0;ecstaticCheekStart=now;}else{const t=el/tot;ecstaticBounceY=-Math.abs(Math.sin(el/BOUNCE_CYCLE_MS*Math.PI))*lerp(1,.55,t)*leftEye.h*.14;}}
        else if(bouncePhase===2){ecstaticBounceY*=.8;const delay=1000,fi=800,el=now-ecstaticCheekStart;if(el>delay)ecstaticCheekAlpha=clamp((el-delay)/fi,0,1);if(el>delay+fi+1200){ecstaticCheekAlpha=Math.max(0,ecstaticCheekAlpha-.012);if(ecstaticCheekAlpha<=0)bouncePhase=0;}}
    }
    function updateAutoGaze(now){
        if(wakeState!==WAKE.AWAKE)return;
        if(faceGazeActive)return; // face tracking is active
        if(now<userInputExpire)return;
        if(now>=autoGaze.nextMove){autoGaze.tx=(Math.random()*2-1)*.85;autoGaze.ty=(Math.random()*2-1)*.55;autoGaze.nextMove=now+rnd(800,3200);}
        leftEye.targetX=rightEye.targetX=autoGaze.tx;leftEye.targetY=rightEye.targetY=autoGaze.ty;
    }
    function updateSquint(now){
        if(globalMode!==EM.NEUTRAL||wakeState!==WAKE.AWAKE){squintActive=false;return;}
        if(!nextSquintTime)nextSquintTime=now+rnd(8000,22000);
        if(!squintActive&&now>nextSquintTime){squintActive=true;squintEye=Math.random()<.5?0:1;setTimeout(()=>{squintActive=false;nextSquintTime=performance.now()+rnd(8000,22000);},rnd(700,2200));}
    }
    function updateFuriousShake(now){
        if(globalMode===EM.FURIOUS){furiousShakeX=Math.sin(now*.072)*7+Math.sin(now*.113)*4;furiousShakeY=Math.cos(now*.083)*4+Math.cos(now*.131)*2.5;}
        else{furiousShakeX*=.82;furiousShakeY*=.82;}
    }

    // ═══════════════════════════════════════════════════════════════
    // TAP
    // ═══════════════════════════════════════════════════════════════
    function handleTap(now){
        if(wakeState===WAKE.SLEEPING||wakeState===WAKE.STIRRING){
            wakeTaps=wakeTaps.filter(t=>now-t<=2500);wakeTaps.push(now);
            if(wakeState===WAKE.SLEEPING){wakeState=WAKE.STIRRING;wakeStateStart=now;return;}
            if(wakeTaps.length>=3){const t0=wakeTaps[wakeTaps.length-3],t1=wakeTaps[wakeTaps.length-2],t2=wakeTaps[wakeTaps.length-1];if(t2-t0<=2500&&t1-t0>=30&&t2-t1>=30){wakeState=WAKE.WAKING;wakeStateStart=now;wakeTaps=[];return;}}
            wakeState=WAKE.STIRRING;wakeStateStart=now;return;
        }
        if(wakeState===WAKE.WAKING||wakeState===WAKE.GROGGY)return;
        const calm=[EM.NEUTRAL,EM.HAPPY,EM.SAD,EM.ECSTATIC];
        if(calm.includes(globalMode)){globalMode=EM.MAD;touchExpire=now+EMOTION_EXPIRE_MS;madWindowExpire=now+10000;tapTimes=[now];return;}
        if((globalMode===EM.MAD||globalMode===EM.FURIOUS)&&now<madWindowExpire){
            tapTimes.push(now);tapTimes=tapTimes.filter(t=>now-t<=700);
            if(tapTimes.length>=3&&globalMode!==EM.FURIOUS){const t0=tapTimes[tapTimes.length-3],t1=tapTimes[tapTimes.length-2],t2=tapTimes[tapTimes.length-1];if(t2-t0<=700&&t1-t0>=10&&t2-t1>=10){globalMode=EM.FURIOUS;touchExpire=now+EMOTION_EXPIRE_MS;tapTimes=[];}}
        }
    }

    // ═══════════════════════════════════════════════════════════════
    // ARCADE SYSTEM (Idle game simulations)
    // Trigger keys: X = OXO, P = Pong, A = Pac-Man, ESC = close
    // Drawn after background fill and before eyes.
    // ═══════════════════════════════════════════════════════════════
    const arcadeSystem=(()=>{
        const COLORS={
            cyan:'#00FFFF',
            mag:'#FF00FF',
            green:'#00FF88',
            white:'#FFFFFF',
            yellow:'#FFD84D',
            bg:'#000000'
        };

        const state={
            gameState:null, // null | 'oxo' | 'pong' | 'pacman'
            startedAt:0,
            lastNow:0,
            lastInteractionAt:performance.now(),
            nextAutoStartAt:performance.now()+rnd(15000,32000),
            oxo:null,
            pong:null,
            pac:null
        };

        function clamp01(x){return x<0?0:(x>1?1:x);}
        function lerp(a,b,t){return a+(b-a)*t;}
        function rnd(a,b){return a+Math.random()*(b-a);}
        function irnd(a,b){return Math.floor(rnd(a,b+1));}

        function neonLine(ctx,x1,y1,x2,y2,color,w=2,blur=14){
            ctx.save();
            ctx.strokeStyle=color;
            ctx.lineWidth=w;
            ctx.shadowColor=color;
            ctx.shadowBlur=blur;
            ctx.beginPath();
            ctx.moveTo(x1,y1);
            ctx.lineTo(x2,y2);
            ctx.stroke();
            ctx.restore();
        }
        function neonRect(ctx,x,y,w,h,color,lineW=2,blur=14){
            neonLine(ctx,x,y,x+w,y,color,lineW,blur);
            neonLine(ctx,x+w,y,x+w,y+h,color,lineW,blur);
            neonLine(ctx,x+w,y+h,x,y+h,color,lineW,blur);
            neonLine(ctx,x,y+h,x,y,color,lineW,blur);
        }
        function neonText(ctx,text,x,y,color,size=16,align='left',alpha=1){
            ctx.save();
            ctx.globalAlpha=alpha;
            ctx.fillStyle=color;
            ctx.textAlign=align;
            ctx.textBaseline='top';
            ctx.font=`${size}px ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace`;
            ctx.shadowColor=color;
            ctx.shadowBlur=16;
            ctx.fillText(text,x,y);
            ctx.restore();
        }
        function neonCircle(ctx,x,y,r,color,lineW=2,blur=16,fillAlpha=0){
            ctx.save();
            ctx.shadowColor=color;
            ctx.shadowBlur=blur;
            ctx.lineWidth=lineW;
            ctx.strokeStyle=color;
            if(fillAlpha>0){
                ctx.fillStyle=color;
                ctx.globalAlpha=fillAlpha;
                ctx.beginPath();
                ctx.arc(x,y,r,0,Math.PI*2);
                ctx.fill();
                ctx.globalAlpha=1;
            }
            ctx.beginPath();
            ctx.arc(x,y,r,0,Math.PI*2);
            ctx.stroke();
            ctx.restore();
        }

        // For "robot is playing" eye focus
        const focus={active:false,tx:0,ty:0,expiresAt:0};
        function setFocus(tx,ty,ms=120){
            focus.active=true;
            focus.tx=tx;focus.ty=ty;
            focus.expiresAt=performance.now()+ms;
        }
        function getFocus(now){
            if(!focus.active)return null;
            if(now>focus.expiresAt){focus.active=false;return null;}
            return {tx:focus.tx,ty:focus.ty};
        }

        function isActive(){return !!state.gameState;}
        function markInteraction(now=performance.now()){
            state.lastInteractionAt=now;
            // don’t instantly auto-start right after a user interaction
            state.nextAutoStartAt=now+rnd(16000,42000);
        }
        function stopGame(){
            state.gameState=null;
            state.oxo=null;state.pong=null;state.pac=null;
        }
        function toggleGame(name){
            if(state.gameState===name){stopGame();return;}
            startGame(name);
        }
        function startGame(name){
            state.gameState=name;
            state.startedAt=performance.now();
            state.lastNow=state.startedAt;
            if(name==='oxo')state.oxo=makeOxo();
            if(name==='pong')state.pong=makePong();
            if(name==='pacman')state.pac=makePacman();
        }

        function pulseEmotion(mode,ms,now=performance.now()){
            // Uses your existing emotion system without changing it.
            try{
                if(typeof EM!=='undefined' && typeof globalMode!=='undefined'){
                    globalMode=mode;
                    if(typeof EMOTION_EXPIRE_MS!=='undefined'){
                        touchExpire=now+ms;
                    }else{
                        touchExpire=now+ms;
                    }
                    if(mode===EM.ECSTATIC && typeof triggerBounce==='function') triggerBounce();
                }
            }catch(_){}
        }

        // ──────────────────────────────────────────────────────────────
        // OXO (Tic-tac-toe)
        // ──────────────────────────────────────────────────────────────
        function makeOxo(){
            const board=Array(9).fill(null); // 'X'|'O'|null
            return {
                board,
                turn:'X',
                thinkingUntil:performance.now()+rnd(700,1400),
                moveFx:[], // {i, t0}
                win:null, // {line:[a,b,c], who}
                winShownAt:0,
                roundsLeft:irnd(2,4),
                roundStartAt:performance.now(),
                phase:'play' // play | winpause | clearpause | done
            };
        }
        const OXO_LINES=[
            [0,1,2],[3,4,5],[6,7,8],
            [0,3,6],[1,4,7],[2,5,8],
            [0,4,8],[2,4,6]
        ];
        function oxoCheck(board){
            for(const line of OXO_LINES){
                const [a,b,c]=line;
                const v=board[a];
                if(v && v===board[b] && v===board[c]) return {line,who:v};
            }
            if(board.every(Boolean)) return {line:null,who:null}; // draw
            return null;
        }
        function oxoChoose(board,who){
            const opp=who==='X'?'O':'X';
            // win (choose randomly among winning moves)
            const winMoves=[];
            for(let i=0;i<9;i++){
                if(board[i])continue;
                board[i]=who;
                const r=oxoCheck(board);
                board[i]=null;
                if(r && r.who===who) winMoves.push(i);
            }
            if(winMoves.length) return winMoves[irnd(0,winMoves.length-1)];

            // block (choose randomly among blocks)
            const blockMoves=[];
            for(let i=0;i<9;i++){
                if(board[i])continue;
                board[i]=opp;
                const r=oxoCheck(board);
                board[i]=null;
                if(r && r.who===opp) blockMoves.push(i);
            }
            if(blockMoves.length) return blockMoves[irnd(0,blockMoves.length-1)];

            // preference-weighted random (prevents identical repeated games)
            const weights=new Map([
                [4,4], // center
                [0,3],[2,3],[6,3],[8,3], // corners
                [1,2],[3,2],[5,2],[7,2]  // edges
            ]);
            const free=[];
            let total=0;
            for(let i=0;i<9;i++){
                if(board[i])continue;
                const w=weights.get(i)||1;
                free.push({i,w});
                total+=w;
            }
            if(!free.length) return -1;
            let r=Math.random()*total;
            for(const it of free){
                r-=it.w;
                if(r<=0) return it.i;
            }
            return free[free.length-1].i;
        }
        function updateOxo(now,dt){
            const o=state.oxo;
            if(!o)return;
            if(o.phase==='done'){stopGame();return;}

            if(o.phase==='winpause'){
                if(now-o.winShownAt>2000){
                    o.phase='clearpause';
                    o.winShownAt=now;
                }
                return;
            }
            if(o.phase==='clearpause'){
                if(now-o.winShownAt>250){
                    // reset board
                    for(let i=0;i<9;i++)o.board[i]=null;
                    o.turn='X';
                    o.moveFx.length=0;
                    o.win=null;
                    o.thinkingUntil=now+rnd(700,1500);
                    o.roundStartAt=now;
                    o.roundsLeft--;
                    if(o.roundsLeft<=0){o.phase='done';return;}
                    o.phase='play';
                }
                return;
            }

            // play
            if(now<o.thinkingUntil)return;

            // Human-ish: sometimes blunder into a non-optimal move
            const blunderChance=(o.turn==='X')?0.10:0.14;
            let idx=oxoChoose(o.board,o.turn);
            if(Math.random()<blunderChance){
                const free=[];
                for(let i=0;i<9;i++) if(!o.board[i]) free.push(i);
                if(free.length) idx=free[irnd(0,free.length-1)];
            }
            if(idx>=0){
                o.board[idx]=o.turn;
                o.moveFx.push({i:idx,t0:now});
                const res=oxoCheck(o.board);
                if(res){
                    o.win=res.who?res:null;
                    o.phase='winpause';
                    o.winShownAt=now;
                    // celebrate if cyan/X wins
                    if(res.who==='X') pulseEmotion(EM.ECSTATIC,2000,now);
                    if(res.who==='O') pulseEmotion(EM.MAD,1600,now);
                    return;
                }
                o.turn=(o.turn==='X')?'O':'X';
                o.thinkingUntil=now+rnd(800,2000);
            }else{
                o.phase='winpause';
                o.win=null;
                o.winShownAt=now;
            }
        }
        function drawOxo(ctx,now,rect){
            const o=state.oxo;
            if(!o)return;
            const {x,y,w,h}=rect;
            const size=Math.min(w,h);
            const pad=size*0.12;
            const gx=x+(w-size)/2+pad;
            const gy=y+(h-size)/2+pad;
            const s=size-pad*2;

            // grid
            const step=s/3;
            for(let i=1;i<=2;i++){
                neonLine(ctx,gx+i*step,gy,gx+i*step,gy+s,COLORS.cyan,2,16);
                neonLine(ctx,gx,gy+i*step,gx+s,gy+i*step,COLORS.cyan,2,16);
            }

            // pieces
            for(let i=0;i<9;i++){
                const v=o.board[i];
                if(!v)continue;
                const cx=gx+(i%3+0.5)*step;
                const cy=gy+(Math.floor(i/3)+0.5)*step;
                const r=step*0.28;
                const tfx=o.moveFx.find(m=>m.i===i);
                const a=tfx?clamp01((now-tfx.t0)/240):1;
                const alpha=0.25+0.75*a;
                if(v==='X'){
                    ctx.save();
                    ctx.globalAlpha=alpha;
                    ctx.shadowColor=COLORS.cyan;
                    ctx.shadowBlur=18;
                    ctx.strokeStyle=COLORS.cyan;
                    ctx.lineWidth=4;
                    const d=r*0.85;
                    ctx.beginPath();
                    ctx.moveTo(cx-d,cy-d);ctx.lineTo(cx+d,cy+d);
                    ctx.moveTo(cx+d,cy-d);ctx.lineTo(cx-d,cy+d);
                    ctx.stroke();
                    ctx.restore();
                }else{
                    neonCircle(ctx,cx,cy,r,COLORS.mag,4,18,0);
                    ctx.save();
                    ctx.globalAlpha=alpha;
                    ctx.shadowColor=COLORS.mag;
                    ctx.shadowBlur=18;
                    ctx.strokeStyle=COLORS.mag;
                    ctx.lineWidth=4;
                    ctx.beginPath();
                    ctx.arc(cx,cy,r,0,Math.PI*2);
                    ctx.stroke();
                    ctx.restore();
                }
            }

            // winning line
            if(o.phase==='winpause' && o.win && o.win.line){
                const [a,b,c]=o.win.line;
                const ax=gx+(a%3+0.5)*step, ay=gy+(Math.floor(a/3)+0.5)*step;
                const cx=gx+(c%3+0.5)*step, cy=gy+(Math.floor(c/3)+0.5)*step;
                const col=(o.win.who==='X')?COLORS.cyan:COLORS.mag;
                neonLine(ctx,ax,ay,cx,cy,col,8,26);
            }
        }

        // ──────────────────────────────────────────────────────────────
        // PONG
        // ──────────────────────────────────────────────────────────────
        function makePong(){
            const n=performance.now();
            return {
                // field in a rect
                ball:{x:0.5,y:0.5,vx:(Math.random()<0.5?-1:1)*0.38,vy:rnd(-0.25,0.25),r:0.016},
                padL:{y:0.5,vy:0},
                padR:{y:0.5,vy:0},
                scoreL:0,scoreR:0,
                // make it watchable: a short match, not too short
                maxPoints:irnd(4,7),
                pausedUntil:n+350,
                missBiasL:0,
                missBiasR:0,
                justScoredAt:0
                ,lossStreakL:0
                ,lastPointTo:null
                // ball history for reaction delay sampling
                ,hist:[]
                // Two fully independent "players"
                ,pl:{
                    L:{
                        reactionMs:irnd(70,170),
                        maxSpeed:rnd(0.72,0.98),      // units/sec
                        accel:rnd(6.0,9.0),          // units/sec^2
                        skill:rnd(0.72,0.92),        // 0..1 (higher = better intercept)
                        drift:rnd(0.05,0.12),        // center drift when ball away
                        errUntil:0,errNextAt:n+rnd(900,2200),errMag:rnd(0.10,0.22),
                        phase:rnd(0,1000)
                    },
                    R:{
                        reactionMs:irnd(85,190),
                        maxSpeed:rnd(0.70,0.96),
                        accel:rnd(5.6,8.6),
                        skill:rnd(0.68,0.90),
                        drift:rnd(0.06,0.14),
                        errUntil:0,errNextAt:n+rnd(750,2100),errMag:rnd(0.11,0.24),
                        phase:rnd(0,1000)
                    }
                }
                ,serveTo:(Math.random()<0.5?'L':'R')
                ,rally:0
            };
        }
        function pongReflectY(y,lo,hi){
            // reflect y into [lo,hi] like wall bounces
            const span=hi-lo;
            if(span<=0) return lo;
            let t=(y-lo)%(2*span);
            if(t<0) t+=2*span;
            if(t>span) t=2*span-t;
            return lo+t;
        }
        function pongPredictInterceptY(ball,targetX,lo,hi){
            if(ball.vx===0) return ball.y;
            const t=(targetX-ball.x)/ball.vx;
            if(t<=0) return ball.y;
            return pongReflectY(ball.y+ball.vy*t,lo,hi);
        }
        function pongHistSample(p,now,delayMs){
            const t=now-delayMs;
            // hist is small, newest at end
            for(let i=p.hist.length-1;i>=0;i--){
                if(p.hist[i].t<=t) return p.hist[i];
            }
            return p.hist[0]||{t:now,x:p.ball.x,y:p.ball.y,vx:p.ball.vx,vy:p.ball.vy,r:p.ball.r};
        }
        function pongReset(p,scoredBy,now){
            p.ball.x=0.5;p.ball.y=rnd(0.25,0.75);
            // serve toward the player who lost last point (classic feel)
            p.serveTo=(scoredBy==='L')?'R':'L';
            p.ball.vx=(p.serveTo==='L'?-1:1)*0.42;
            p.ball.vy=rnd(-0.30,0.30);
            p.padL.y=p.padR.y=0.5;
            p.padL.vy=0;p.padR.vy=0;
            p.pausedUntil=now+450;
            p.justScoredAt=now;
            p.missBiasL=(Math.random()<0.22)?rnd(-0.18,0.18):0;
            p.missBiasR=(Math.random()<0.22)?rnd(-0.18,0.18):0;
            p.rally=0;
            p.hist.length=0;

            // Emotion / streak logic:
            // Treat LEFT (cyan) as the robot side.
            // If left wins a point: ecstatic. If left loses twice in a row: mad for 2s.
            const pointTo=scoredBy; // 'L' means left scored, 'R' means right scored
            if(pointTo==='L'){
                p.lossStreakL=0;
                pulseEmotion(EM.ECSTATIC,2000,now);
            }else{
                p.lossStreakL=(p.lastPointTo==='R')?(p.lossStreakL+1):1;
                // show mad even on a single loss, stronger if two in a row
                pulseEmotion(EM.MAD,p.lossStreakL>=2?2000:1200,now);
            }
            p.lastPointTo=pointTo;
        }
        function updatePong(now,dt){
            const p=state.pong;
            if(!p)return;
            if(p.scoreL>=p.maxPoints || p.scoreR>=p.maxPoints){stopGame();return;}
            if(now<p.pausedUntil)return;

            const dts=dt/1000;
            const ball=p.ball;
            // store ball history for reaction delays
            p.hist.push({t:now,x:ball.x,y:ball.y,vx:ball.vx,vy:ball.vy,r:ball.r});
            if(p.hist.length>120) p.hist.splice(0,p.hist.length-120);

            // paddle motion constants
            const padH=0.18;
            const padW=0.018;
            const xL=0.06, xR=0.94;
            const yLo=ball.r + padH*0.48;
            const yHi=1-ball.r - padH*0.48;

            function updatePlayer(side){
                const isLeft=side==='L';
                const pl=p.pl[side];
                const pad=isLeft?p.padL:p.padR;
                const targetX=isLeft?(xL+padW+ball.r):(xR-padW-ball.r);

                // occasional human error window (misread / overcommit)
                if(now>pl.errNextAt){
                    if(Math.random()<0.22) pl.errUntil=now+rnd(160,520);
                    pl.errNextAt=now+rnd(900,2600);
                }
                const err=(now<pl.errUntil)?(pl.errMag*(Math.random()<0.5?-1:1)):0;

                // perceive delayed ball state
                const b=pongHistSample(p,now,pl.reactionMs);
                const comingToMe=isLeft?(b.vx<0):(b.vx>0);

                // when ball is going away, drift toward center with personal style
                let aim=0.5 + Math.sin((now+pl.phase)*0.0018)*pl.drift;

                if(comingToMe){
                    const intercept=pongPredictInterceptY(b,targetX,yLo,yHi);
                    // skill: blend intercept with center to create misses sometimes
                    aim=lerp(0.5,intercept,pl.skill) + err + (isLeft?p.missBiasL:p.missBiasR);
                }

                // deadzone reduces micro-bibber
                const dead=0.012;
                const dy=aim-pad.y;
                const desiredV=Math.abs(dy)<dead ? 0 : Math.max(-pl.maxSpeed,Math.min(pl.maxSpeed,dy*3.6));
                // accelerate toward desiredV
                const a=pl.accel;
                const dv=Math.max(-a*dts,Math.min(a*dts,desiredV-pad.vy));
                pad.vy+=dv;
                pad.y+=pad.vy*dts;
                pad.y=Math.max(0.08,Math.min(0.92,pad.y));
            }

            updatePlayer('L');
            updatePlayer('R');

            ball.x+=ball.vx*dts;
            ball.y+=ball.vy*dts;
            if(ball.y<ball.r){ball.y=ball.r;ball.vy=Math.abs(ball.vy);}
            if(ball.y>1-ball.r){ball.y=1-ball.r;ball.vy=-Math.abs(ball.vy);}

            // left paddle collision
            if(ball.vx<0 && ball.x-ball.r<xL+padW){
                if(Math.abs(ball.y-p.padL.y)<padH*0.5){
                    ball.x=xL+padW+ball.r;
                    ball.vx=Math.abs(ball.vx)*1.03;
                    ball.vy+=(ball.y-p.padL.y)*0.9;
                    p.rally++;
                }
            }
            // right paddle collision
            if(ball.vx>0 && ball.x+ball.r>xR-padW){
                if(Math.abs(ball.y-p.padR.y)<padH*0.5){
                    ball.x=xR-padW-ball.r;
                    ball.vx=-Math.abs(ball.vx)*1.03;
                    ball.vy+=(ball.y-p.padR.y)*0.9;
                    p.rally++;
                }
            }

            // score
            if(ball.x<-0.06){p.scoreR++;pongReset(p,'R',now);}
            if(ball.x>1.06){p.scoreL++;pongReset(p,'L',now);}
        }
        function drawPong(ctx,now,rect){
            const p=state.pong;
            if(!p)return;
            const {x,y,w,h}=rect;
            const toX=u=>x+u*w;
            const toY=v=>y+v*h;

            // arena border
            neonRect(ctx,x+w*0.08,y+h*0.12,w*0.84,h*0.76,COLORS.green,2,12);
            neonLine(ctx,x+w*0.5,y+h*0.14,x+w*0.5,y+h*0.86,COLORS.green,2,10);

            // paddles
            const padH=h*0.76*0.18;
            const padW=w*0.84*0.018;
            const xL=x+w*0.08+w*0.84*0.06;
            const xR=x+w*0.08+w*0.84*0.94;
            const yMid=y+h*0.12;
            const fieldH=h*0.76;
            const yL=yMid+(p.padL.y*fieldH)-padH/2;
            const yR=yMid+(p.padR.y*fieldH)-padH/2;

            ctx.save();
            ctx.shadowBlur=18;
            ctx.fillStyle=COLORS.cyan;
            ctx.shadowColor=COLORS.cyan;
            ctx.fillRect(xL,yL,padW,padH);
            ctx.fillStyle=COLORS.mag;
            ctx.shadowColor=COLORS.mag;
            ctx.fillRect(xR-padW,yR,padW,padH);
            ctx.restore();

            // ball
            const bx=x+w*0.08+p.ball.x*w*0.84;
            const by=y+h*0.12+p.ball.y*h*0.76;
            const br=Math.max(2,Math.min(w,h)*p.ball.r*0.84);
            ctx.save();
            ctx.fillStyle=COLORS.white;
            ctx.shadowColor=COLORS.white;
            ctx.shadowBlur=20;
            ctx.beginPath();
            ctx.arc(bx,by,br,0,Math.PI*2);
            ctx.fill();
            ctx.restore();

            // Eyes focus the ball while pong is active (normalized to -1..1)
            const tx=((bx/W)-0.5)*2;
            const ty=((by/H)-0.5)*2;
            setFocus(Math.max(-1,Math.min(1,tx)),Math.max(-1,Math.min(1,ty)),140);

            // score
            neonText(ctx,`${p.scoreL}`,x+w*0.42,y+h*0.04,COLORS.cyan,22,'right');
            neonText(ctx,`${p.scoreR}`,x+w*0.58,y+h*0.04,COLORS.mag,22,'left');
        }

        // ──────────────────────────────────────────────────────────────
        // PAC-MAN (mini arcade cabinet)
        // ──────────────────────────────────────────────────────────────
        function makePacman(){
            // Close homage to classic: fixed maze, pellets, power pellets, wrap tunnel.
            // 0 empty, 1 wall, 2 pellet, 3 power pellet
            const rows=[
                '1111111111111111111',
                '1222222221222222221',
                '1211111121211111121',
                '1311111121211111131',
                '1222222222222222221',
                '1211111211111211111',
                '1222221221221222221',
                '1111111121212111111',
                '0000000122200000000', // tunnel row (wrap)
                '1111111211111211111',
                '1222222221222222221',
                '1211111121211111121',
                '1222222222222222221',
                '1211111211111211111',
                '1312221221221222231',
                '1112121121212112121',
                '1222222221222222221',
                '1211111111111111121',
                '1222222222222222221',
                '1111111111111111111'
            ];
            const grid=rows.map(r=>r.split('').map(c=>{
                if(c==='1')return 1;
                if(c==='2')return 2;
                if(c==='3')return 3;
                return 0;
            }));
            const now=performance.now();
            return {
                grid,
                rows:grid.length,
                cols:grid[0].length,
                pac:{r:1,c:1,dir:{r:0,c:1},want:{r:0,c:1}},
                ghosts:[
                    {r:10,c:9,col:'#FF3B3B',name:'blinky',dir:{r:0,c:-1}},
                    {r:10,c:8,col:'#FFB8FF',name:'pinky', dir:{r:0,c:1}},
                    {r:10,c:10,col:'#5BC0FF',name:'inky',  dir:{r:-1,c:0}}
                ],
                mode:'scatter',
                modeUntil:now+rnd(2800,4200),
                frightenedUntil:0,
                speed:9.0,        // cells/sec
                ghostSpeed:8.0,   // cells/sec
                stepAcc:0,
                celebrateUntil:0
            };
        }
        function pacCountDots(p){
            let n=0;
            for(let r=0;r<p.rows;r++)for(let c=0;c<p.cols;c++)if(p.grid[r][c]===2)n++;
            return n;
        }
        function pacCountAllPellets(p){
            let n=0;
            for(let r=0;r<p.rows;r++)for(let c=0;c<p.cols;c++)if(p.grid[r][c]===2||p.grid[r][c]===3)n++;
            return n;
        }
        function pacWrap(p,r,c){
            // horizontal wrap on tunnel row(s)
            if(r===8){
                if(c<0) c=p.cols-1;
                if(c>=p.cols) c=0;
            }
            return {r,c};
        }
        function pacIsWall(p,r,c){return p.grid[r]?.[c]===1;}
        function pacCanMove(p,r,c){return !pacIsWall(p,r,c);}
        function pacNeighbors(p,r,c){
            const out=[];
            const dirs=[{r:-1,c:0},{r:1,c:0},{r:0,c:-1},{r:0,c:1}];
            for(const d of dirs){
                let nr=r+d.r,nc=c+d.c;
                const w=pacWrap(p,nr,nc);nr=w.r;nc=w.c;
                if(pacCanMove(p,nr,nc))out.push({r:nr,c:nc,dr:d.r,dc:d.c});
            }
            return out;
        }
        function pacBfsNext(p,fromR,fromC,toR,toC){
            // tiny grid => simple BFS, return next cell step toward target
            const q=[];
            const seen=new Set();
            const key=(r,c)=>`${r},${c}`;
            q.push({r:fromR,c:fromC,prev:null});
            seen.add(key(fromR,fromC));
            const parent=new Map();
            parent.set(key(fromR,fromC),null);
            while(q.length){
                const cur=q.shift();
                if(cur.r===toR && cur.c===toC)break;
                for(const n of pacNeighbors(p,cur.r,cur.c)){
                    const k=key(n.r,n.c);
                    if(seen.has(k))continue;
                    seen.add(k);
                    parent.set(k,key(cur.r,cur.c));
                    q.push({r:n.r,c:n.c});
                }
            }
            const targetKey=key(toR,toC);
            if(!parent.has(targetKey)) return null;
            // walk back to find the first step
            let cur=targetKey;
            let prev=parent.get(cur);
            while(prev && prev!==key(fromR,fromC)){
                cur=prev;
                prev=parent.get(cur);
            }
            const [nr,nc]=cur.split(',').map(Number);
            return {r:nr,c:nc};
        }
        function pacBfsToNearestPellet(p,fromR,fromC){
            const q=[];
            const seen=new Set();
            const key=(r,c)=>`${r},${c}`;
            q.push({r:fromR,c:fromC});
            seen.add(key(fromR,fromC));
            const parent=new Map();
            parent.set(key(fromR,fromC),null);

            let foundKey=null;
            while(q.length){
                const cur=q.shift();
                const cell=p.grid[cur.r]?.[cur.c];
                if(cell===2 || cell===3){foundKey=key(cur.r,cur.c);break;}
                for(const n of pacNeighbors(p,cur.r,cur.c)){
                    const k=key(n.r,n.c);
                    if(seen.has(k))continue;
                    seen.add(k);
                    parent.set(k,key(cur.r,cur.c));
                    q.push({r:n.r,c:n.c});
                }
            }
            if(!foundKey) return null;
            // backtrack to first step from start
            let cur=foundKey;
            let prev=parent.get(cur);
            while(prev && prev!==key(fromR,fromC)){
                cur=prev;
                prev=parent.get(cur);
            }
            const [nr,nc]=cur.split(',').map(Number);
            return {r:nr,c:nc};
        }
        function updatePacman(now,dt){
            const p=state.pac;
            if(!p)return;
            if(p.celebrateUntil && now<p.celebrateUntil) return;
            // mode timer (scatter/chase like classic feel)
            if(now>p.modeUntil){
                p.mode=(p.mode==='scatter')?'chase':'scatter';
                p.modeUntil=now+rnd(p.mode==='scatter'?2200:3200,p.mode==='scatter'?3800:5200);
            }

            p.stepAcc+=(dt/1000);
            const pacStep=1/p.speed;
            const ghostStep=1/p.ghostSpeed;
            while(p.stepAcc>=Math.min(pacStep,ghostStep)){
                // PAC-MAN step
                if(p.stepAcc>=pacStep){
                    p.stepAcc-=pacStep;
                    const pac=p.pac;

                    // Update desired direction toward nearest pellet (keeps constant movement)
                    const nextPel= (Math.random()<0.82)
                        ? pacBfsToNearestPellet(p,pac.r,pac.c)
                        : null; // sometimes roam a bit to avoid identical routes
                    if(nextPel){
                        const dr=nextPel.r-pac.r;
                        const dc=nextPel.c-pac.c;
                        // handle wrap delta
                        const dcc = (pac.r===8 && Math.abs(dc)>1) ? (dc>0?-1:1) : dc;
                        pac.want={r:Math.sign(dr),c:Math.sign(dcc)};
                    }else{
                        // small chance to pick a random valid turn (more variation)
                        const neigh=pacNeighbors(p,pac.r,pac.c);
                        if(neigh.length && Math.random()<0.35){
                            const pick=neigh[irnd(0,neigh.length-1)];
                            pac.want={r:pick.dr,c:pick.dc};
                        }
                    }

                    // keep desired direction if possible
                    let tryDir=pac.want;
                    let nr=pac.r+tryDir.r, nc=pac.c+tryDir.c;
                    ({r:nr,c:nc}=pacWrap(p,nr,nc));
                    if(pacCanMove(p,nr,nc)){
                        pac.dir={...tryDir};
                    }

                    // move forward if possible
                    nr=pac.r+pac.dir.r; nc=pac.c+pac.dir.c;
                    ({r:nr,c:nc}=pacWrap(p,nr,nc));
                    if(pacCanMove(p,nr,nc)){
                        pac.r=nr;pac.c=nc;
                    }else{
                        // if blocked, choose any available direction to avoid stopping
                        const neigh=pacNeighbors(p,pac.r,pac.c);
                        if(neigh.length){
                            const pick=neigh[irnd(0,neigh.length-1)];
                            pac.dir={r:pick.dr,c:pick.dc};
                            pac.want={r:pick.dr,c:pick.dc};
                            pac.r=pick.r;pac.c=pick.c;
                        }
                    }

                    // eat pellets
                    if(p.grid[pac.r][pac.c]===2) p.grid[pac.r][pac.c]=0;
                    if(p.grid[pac.r][pac.c]===3){
                        p.grid[pac.r][pac.c]=0;
                        p.frightenedUntil=now+4500;
                    }
                }

                // Ghost step
                if(p.stepAcc>=ghostStep){
                    p.stepAcc-=ghostStep;
                    const pac=p.pac;
                    const frightened=now<p.frightenedUntil;
                    for(const g of p.ghosts){
                        const neigh=pacNeighbors(p,g.r,g.c);
                        if(!neigh.length)continue;

                        // avoid immediate reverse unless forced
                        const rev={r:-g.dir.r,c:-g.dir.c};
                        const options=neigh.filter(n=>!(n.dr===rev.r && n.dc===rev.c));
                        const opts=options.length?options:neigh;

                        let targetR=pac.r, targetC=pac.c;
                        if(p.mode==='scatter'){
                            // corners-ish
                            if(g.name==='blinky'){targetR=1;targetC=p.cols-2;}
                            if(g.name==='pinky'){targetR=1;targetC=1;}
                            if(g.name==='inky'){targetR=p.rows-2;targetC=p.cols-2;}
                        }
                        if(frightened){
                            targetR=(p.rows-2)-pac.r;
                            targetC=(p.cols-2)-pac.c;
                        }

                        // choose next that minimizes (or maximizes if frightened) manhattan distance
                        let best=opts[0];
                        let bestScore=Infinity;
                        for(const o of opts){
                            const d=Math.abs(o.r-targetR)+Math.abs(o.c-targetC);
                            const score=frightened?(-d):d;
                            if(score<bestScore){bestScore=score;best=o;}
                        }
                        g.r=best.r;g.c=best.c;
                        g.dir={r:best.dr,c:best.dc};
                    }
                }

                // Done?
                if(pacCountAllPellets(p)===0){
                    p.celebrateUntil=now+900;
                    pulseEmotion(EM.ECSTATIC,2000,now);
                    setTimeout(()=>{ if(state.gameState==='pacman') state.pac=makePacman(); },950);
                    break;
                }
            }
        }
        function drawPacman(ctx,now,rect){
            const p=state.pac;
            if(!p)return;
            const {x,y,w,h}=rect;

            // cabinet frame
            const cabW=w*0.56;
            const cabH=h*0.74;
            const cabX=x+(w-cabW)/2;
            const cabY=y+(h-cabH)/2;
            neonRect(ctx,cabX,cabY,cabW,cabH,COLORS.mag,2,14);
            neonRect(ctx,cabX+cabW*0.06,cabY+cabH*0.08,cabW*0.88,cabH*0.76,COLORS.cyan,2,10);

            // screen area
            const sx=cabX+cabW*0.06, sy=cabY+cabH*0.08, sw=cabW*0.88, sh=cabH*0.76;
            ctx.save();
            ctx.beginPath();
            ctx.rect(sx,sy,sw,sh);
            ctx.clip();

            const cell=Math.min(sw/p.cols,sh/p.rows);
            const ox=sx+(sw-cell*p.cols)/2;
            const oy=sy+(sh-cell*p.rows)/2;

            const frightened=now<p.frightenedUntil;
            // walls
            for(let r=0;r<p.rows;r++){
                for(let c=0;c<p.cols;c++){
                    if(p.grid[r][c]!==1)continue;
                    const px=ox+c*cell, py=oy+r*cell;
                    ctx.save();
                    ctx.shadowColor=COLORS.green;
                    ctx.shadowBlur=10;
                    ctx.strokeStyle=COLORS.green;
                    ctx.lineWidth=2;
                    ctx.strokeRect(px+1,py+1,cell-2,cell-2);
                    ctx.restore();
                }
            }
            // dots
            for(let r=0;r<p.rows;r++){
                for(let c=0;c<p.cols;c++){
                    if(p.grid[r][c]!==2 && p.grid[r][c]!==3)continue;
                    const cx=ox+(c+0.5)*cell, cy=oy+(r+0.5)*cell;
                    ctx.save();
                    const isPower=p.grid[r][c]===3;
                    ctx.fillStyle=isPower?COLORS.mag:COLORS.white;
                    ctx.shadowColor=isPower?COLORS.mag:COLORS.white;
                    ctx.shadowBlur=8;
                    ctx.beginPath();
                    ctx.arc(cx,cy,Math.max(1,cell*(isPower?0.18:0.10)),0,Math.PI*2);
                    ctx.fill();
                    ctx.restore();
                }
            }
            // pacman
            {
                const pac=p.pac;
                const cx=ox+(pac.c+0.5)*cell, cy=oy+(pac.r+0.5)*cell;
                const r=cell*0.38;
                const mouth=0.25+0.18*Math.sin(now/90);
                let ang=0;
                if(pac.dir.c===1)ang=0;
                else if(pac.dir.c===-1)ang=Math.PI;
                else if(pac.dir.r===-1)ang=-Math.PI/2;
                else if(pac.dir.r===1)ang=Math.PI/2;
                ctx.save();
                ctx.fillStyle=COLORS.yellow;
                ctx.shadowColor=COLORS.yellow;
                ctx.shadowBlur=16;
                ctx.beginPath();
                ctx.moveTo(cx,cy);
                ctx.arc(cx,cy,r,ang+mouth*Math.PI,ang+(2-mouth)*Math.PI,false);
                ctx.closePath();
                ctx.fill();
                ctx.restore();
            }
            // ghosts
            for(const g of p.ghosts){
                const cx=ox+(g.c+0.5)*cell, cy=oy+(g.r+0.55)*cell;
                const r=cell*0.34;
                ctx.save();
                const col=frightened?'#2D5BFF':g.col;
                ctx.fillStyle=col;
                ctx.shadowColor=col;
                ctx.shadowBlur=14;
                ctx.beginPath();
                ctx.arc(cx,cy,r,Math.PI,0,false);
                ctx.lineTo(cx+r,cy+r*0.9);
                ctx.lineTo(cx,cy+r*0.55);
                ctx.lineTo(cx-r,cy+r*0.9);
                ctx.closePath();
                ctx.fill();
                ctx.restore();
            }

            if(p.celebrateUntil && now<p.celebrateUntil){
                const a=clamp01((p.celebrateUntil-now)/800);
                neonText(ctx,'CLEAR!',sx+sw/2,sy+sh*0.02,COLORS.green,18,'center',0.35+0.65*(1-a));
            }

            ctx.restore(); // clip
        }

        function drawLabel(ctx){
            if(!state.gameState)return;
            const name=state.gameState==='oxo'?'OXO':(state.gameState==='pong'?'PONG':'PAC-MAN');
            neonText(ctx,`${name}  [ESC to close]`,14,14,COLORS.cyan,14,'left',0.95);
        }

        function draw(ctx,now){
            if(!state.gameState)return;

            const dt=Math.min(now-(state.lastNow||now),50);
            state.lastNow=now;
            if(state.gameState==='oxo')updateOxo(now,dt);
            if(state.gameState==='pong')updatePong(now,dt);
            if(state.gameState==='pacman')updatePacman(now,dt);

            // draw over background (but we call this before eyes)
            ctx.save();
            const margin=Math.min(W,H)*0.08;
            const rect={x:margin,y:margin*1.4,w:W-margin*2,h:H-margin*2.1};

            // subtle backdrop glow
            ctx.save();
            ctx.globalAlpha=0.12;
            ctx.fillStyle=COLORS.bg;
            ctx.fillRect(rect.x,rect.y,rect.w,rect.h);
            ctx.restore();

            if(state.gameState==='oxo')drawOxo(ctx,now,rect);
            if(state.gameState==='pong')drawPong(ctx,now,rect);
            if(state.gameState==='pacman')drawPacman(ctx,now,rect);

            drawLabel(ctx);
            ctx.restore();
        }

        function maybeAutoStart(now){
            if(state.gameState) return;
            if(typeof wakeState!=='undefined' && typeof WAKE!=='undefined' && wakeState!==WAKE.AWAKE) return;
            if(now<state.nextAutoStartAt) return;
            const idle=now-state.lastInteractionAt;
            if(idle<18000) { state.nextAutoStartAt=now+rnd(6000,16000); return; }
            // small chance each check to feel "random"
            if(Math.random()<0.2){
                const pick=['oxo','pong','pacman'][irnd(0,2)];
                startGame(pick);
            }
            state.nextAutoStartAt=now+rnd(18000,52000);
        }

        function drawWithAuto(ctx,now){
            maybeAutoStart(now);
            draw(ctx,now);
        }

        return {
            get gameState(){return state.gameState;},
            isActive,
            toggleGame,
            stopGame,
            draw:drawWithAuto,
            markInteraction,
            getFocus
        };
    })();

    // ═══════════════════════════════════════════════════════════════
    // MAIN LOOP
    // ═══════════════════════════════════════════════════════════════
    function drawSensorDots(){const r=(5/25.4)*96/2,m=r*1.8;ctx.beginPath();ctx.arc(m,H/2,r,0,Math.PI*2);ctx.fillStyle='rgba(255,255,255,0)';ctx.fill();ctx.beginPath();ctx.arc(W-m,H/2,r,0,Math.PI*2);ctx.fillStyle='rgba(255,255,255,0)';ctx.fill();}
    function loop(now){
        requestAnimationFrame(loop);
        const dt=Math.min(now-lastTime,50);lastTime=now;
        if(wakeState===WAKE.AWAKE&&touchExpire&&now>touchExpire){touchExpire=0;madWindowExpire=0;tapTimes=[];globalMode=EM.NEUTRAL;}

        // ═════ LISTENING ANIMATION ═════
        // Save original gaze values before listening animation
        let listenOffsetX=0, listenOffsetY=0;
        if(voiceStage===2){
            let elapsed;
            if(listeningModeOppositeTime>0){
                // In opposite direction phase
                elapsed=Math.min(now-listeningModeOppositeTime, 2000);
            }else{
                // In first direction phase
                elapsed=Math.min(now-listeningModeStartTime, 3000);
            }

            // Smooth sinusoidal movement
            const phase=(elapsed/1000)*Math.PI;
            listenOffsetX=Math.sin(phase)*0.5*eyeListeningDirection;
            listenOffsetY=Math.cos(phase*0.7)*0.15;  // Slight vertical component
        }

        updateSleep(now);updateBlink(now);updateAutoGaze(now);updateFaceGaze(now);

        // Apply listening animation offset to eye gaze
        if(voiceStage===2){
            leftEye.targetX+=listenOffsetX;
            leftEye.targetY+=listenOffsetY;
            rightEye.targetX+=listenOffsetX;
            rightEye.targetY+=listenOffsetY;
        }

        // While playing Pong, track the ball with the eyes (looks focused)
        if(arcadeSystem.isActive() && arcadeSystem.gameState==='pong'){
            const f=arcadeSystem.getFocus(now);
            if(f){
                leftEye.targetX=rightEye.targetX=f.tx;
                leftEye.targetY=rightEye.targetY=f.ty;
                userInputExpire=now+120; // temporarily override auto gaze
            }
        }

        updateGrogyDroop(now);updateSquint(now);updateFuriousShake(now);
        updateEcstaticBounce(now);updateDrawZ(now,dt);
        leftEye.mode=rightEye.mode=wakeState!==WAKE.AWAKE?EM.NEUTRAL:globalMode;
        leftEye.update();rightEye.update();
        ctx.clearRect(0,0,W,H);ctx.fillStyle='#000';ctx.fillRect(0,0,W,H);
        if(arcadeSystem.isActive()){
            // shrink + move eyes to top-center during a game
            ctx.save();
            ctx.globalAlpha=0.72; // slightly dimmer during games
            const scale=0.4;
            ctx.translate(W*0.5,H*0.17);
            ctx.scale(scale,scale);
            ctx.translate(-W*0.5,-H*0.17);
            leftEye.draw(now);rightEye.draw(now);
            ctx.restore();
        }else{
            leftEye.draw(now);rightEye.draw(now);
        }
        drawSensorDots();
        // draw arcade simulation over background AND over the eyes
        // (eyes stay visible but behind the game visuals)
        arcadeSystem.draw(ctx,now);
    }

    // ═══════════════════════════════════════════════════════════════
    // INPUT
    // ═══════════════════════════════════════════════════════════════
    function setUserGaze(tx,ty){userInputExpire=performance.now()+3000;leftEye.targetX=rightEye.targetX=tx;leftEye.targetY=rightEye.targetY=ty;}
    window.addEventListener('keydown',e=>{
        arcadeSystem.markInteraction();
        if(e.key==='r'||e.key==='R'){openRegister();return;}
        if(e.key==='Escape'){
            if(arcadeSystem.isActive()){arcadeSystem.stopGame();return;}
            closeRegister();return;
        }
        if(wakeState!==WAKE.AWAKE)return;
        switch(e.key){
            case 'ArrowLeft':keys.left=true;updateArrowGaze();break;
            case 'ArrowRight':keys.right=true;updateArrowGaze();break;
            case 'ArrowUp':keys.up=true;updateArrowGaze();break;
            case 'ArrowDown':keys.down=true;updateArrowGaze();break;
            case ' ':globalMode=EM.NEUTRAL;touchExpire=0;madWindowExpire=0;tapTimes=[];bouncePhase=0;setUserGaze(0,0);break;
            case 's':case 'S':globalMode=EM.HAPPY;touchExpire=performance.now()+EMOTION_EXPIRE_MS;break;
            case 'b':case 'B':{const n=performance.now();if(globalMode===EM.ECSTATIC&&n-lastBKeyTime<700)triggerBounce();globalMode=EM.ECSTATIC;touchExpire=n+EMOTION_EXPIRE_MS;lastBKeyTime=n;break;}
            case 'm':case 'M':globalMode=EM.MAD;touchExpire=performance.now()+EMOTION_EXPIRE_MS;break;
            case 'v':case 'V':globalMode=EM.SAD;touchExpire=performance.now()+EMOTION_EXPIRE_MS;break;
            case 'x': case 'X': arcadeSystem.toggleGame('oxo');    break;
            case 'p': case 'P': arcadeSystem.toggleGame('pong');   break;
            case 'a': case 'A': arcadeSystem.toggleGame('pacman'); break;
            case 'Escape':       arcadeSystem.stopGame();           break;
        }
    });
    window.addEventListener('keyup',e=>{
        if(e.key==='ArrowLeft'){keys.left=false;updateArrowGaze();}
        if(e.key==='ArrowRight'){keys.right=false;updateArrowGaze();}
        if(e.key==='ArrowUp'){keys.up=false;updateArrowGaze();}
        if(e.key==='ArrowDown'){keys.down=false;updateArrowGaze();}
    });
    function updateArrowGaze(){let tx=0,ty=0;if(keys.left)tx--;if(keys.right)tx++;if(keys.up)ty--;if(keys.down)ty++;setUserGaze(tx,ty);}
    window.addEventListener('mousemove',e=>{
        arcadeSystem.markInteraction();
        if(cameraActive&&faceDetected)return;
        if(wakeState!==WAKE.AWAKE&&wakeState!==WAKE.GROGGY)return;
        setUserGaze(clamp((e.clientX/W-.5)*2,-1,1),clamp((e.clientY/H-.5)*2,-1,1));
    });
    window.addEventListener('mousedown',()=>{arcadeSystem.markInteraction();handleTap(performance.now());});
    window.addEventListener('touchstart',()=>{arcadeSystem.markInteraction();handleTap(performance.now());},{passive:true});
    window.addEventListener('resize',recomputeLayout);

    // ═══════════════════════════════════════════════════════════════
    // INIT
    // ═══════════════════════════════════════════════════════════════
    // Wire up buttons via addEventListener (avoids onclick timing issues in sandboxed iframes)
    function wireButtons(){
        const s=(id,fn)=>{const el=document.getElementById(id);if(el)el.addEventListener('click',fn);};
        s('btn-cam',    ()=>privacyAccept(true));
        s('btn-nocam',  ()=>privacyAccept(false));
        s('reg-start-btn', startRegistration);
        s('btn-cancel-reg', closeRegister);
        s('btn-delete-reg', deleteRegistration);
        s('voice-toggle-btn', toggleVoice);
    }
    wireButtons();

    recomputeLayout();
    leftEye.isLeft=true;rightEye.isLeft=false;
    wakeState=WAKE.SLEEPING;waketateStart=performance.now();
    leftEye.sleepVScale=leftEye.curVScale=0.20;
    rightEye.sleepVScale=rightEye.curVScale=0.20;
    grogyDroopL=grogyDroopR=1.0;
    nextSquintTime=performance.now()+rnd(8000,22000);
    autoGaze.nextMove=performance.now()+rnd(2000,5000);
    lastTime=performance.now();
    // Load saved person
    knownPerson=loadPerson();
    if(knownPerson)console.log(`Geregistreerde persoon geladen: ${knownPerson.name}`);

    // Initialize voice recognition with diagnostics
    console.log('%c=== MORTEX VOICE SYSTEM ===', 'color: #0ff; font-size: 14px; font-weight: bold;');
    console.log('Browser:', navigator.userAgent.match(/Chrome|Safari|Edge|Firefox/)?.[0] || 'Unknown');
    console.log('Platform:', navigator.platform);
    console.log('Speech Recognition API:', SpeechRecognition ? '✓ Available' : '✗ Not available');
    console.log('');
    console.log('%c🤖 AI FEATURES:', 'color: #0f8; font-weight: bold;');
    console.log('• Fuzzy wake word matching (catches "Mortax", "Morty", etc)');
    console.log('• Flexible intent classification');
    console.log('• Command variation understanding');
    console.log('• Visual listening feedback (blink + look to side)');
    console.log('');

    if(SpeechRecognition){
        console.log('%c📋 HOW TO USE:', 'color: #0f8; font-weight: bold;');
        console.log('1. Click "🎤 Voice OFF" button (bottom right)');
        console.log('2. Allow microphone access when prompted');
        console.log('3. Say: "Mortex, smile" (or variations like "Mortax, happy")');
        console.log('');
        console.log('Smart command variations:');
        console.log('  Happy: smile, happy, lach, blij, laugh, grin, cheerful');
        console.log('  Sad: sad, triest, verdrietig, unhappy, down, cry');
        console.log('  Mad: mad, boos, angry, upset, annoyed, irritated');
        console.log('  Furious: furious, razend, rage, very angry, livid');
        console.log('  Follow: follow, volg, track, watch, focus, see me');
        console.log('  Action: wink, blink, bounce, jump, look around, sleepy');
    }else{
        console.error('❌ Speech Recognition not supported in this browser');
        console.log('Supported browsers: Chrome, Edge, Safari');
    }

    const voiceInitSuccess=initVoiceRecognition();
    console.log('');
    console.log('Voice initialization:', voiceInitSuccess ? '✓ Success' : '✗ Failed');
    console.log('Ready status:', voiceAvailable ? '✓ Ready to use' : '✗ Not available');
    console.log('%c==============================', 'color: #0ff;');

    requestAnimationFrame(loop);


    // ═══════════════════════════════════════════════════════════════
    // AI INTEGRATION - Google Gemini API (FREE - No payment required!)
    // ═══════════════════════════════════════════════════════════════


    // ═══════════════════════════════════════════════════════════════
    // FREE AI INTEGRATION - Google Gemini API (No Payment Required!)
    // ═══════════════════════════════════════════════════════════════

    let geminiAPIKey = '';
    let robotPersonality = {
        startTime: performance.now(),
        currentMood: 'neutral',
        batteries: 100,
        lastWeather: null,
        interactionCount: 0
    };

    // Initialize Free AI system
    function initAISystem(){
        console.log('[AI] ===== INITIALIZING FREE GEMINI AI SYSTEM =====');
        console.log('[AI] Using: Google Gemini API (FREE TIER - No payment needed!)');

        // Check for stored API key
        geminiAPIKey = localStorage.getItem('mortex_gemini_key') || '';

        if(!geminiAPIKey){
            console.warn('[AI] ❌ NO GEMINI API KEY FOUND');
            console.warn('[AI] Robot will use DEMO MODE (limited responses)');
            console.warn('[AI] To enable FREE AI: Get key at https://makersuite.google.com/app/apikey');
            showGeminiAPIKeyPrompt();
        }else{
            console.log('[AI] ✅ GEMINI API KEY LOADED');
            console.log('[AI] Using FREE Google Gemini AI for responses');
            console.log('[AI] Key preview:', geminiAPIKey.substring(0, 15) + '...');
        }

        // Initialize speech synthesis
        if('speechSynthesis' in window){
            console.log('[AI] ✓ Speech Synthesis available');
        }else{
            console.error('[AI] Speech Synthesis not available in this browser');
        }

        // Log diagnostic info
        console.log('[AI] === DIAGNOSTIC INFO ===');
        console.log('[AI] API Key Status:', geminiAPIKey ? '✅ SET' : '❌ NOT SET');
        console.log('[AI] To set Gemini key manually in console:');
        console.log('localStorage.setItem("mortex_gemini_key", "YOUR-API-KEY"); location.reload();');
    }

    function showGeminiAPIKeyPrompt(){
        if(!sessionStorage.getItem('gemini_api_prompted')){
            console.log('[AI] Showing Gemini API key prompt...');

            const key = prompt(
                '🤖 MORTEX FREE AI - GOOGLE GEMINI 🤖\n\n' +
                '✨ Get your FREE API key (no credit card needed!):\n\n' +
                '📍 https://makersuite.google.com/app/apikey\n\n' +
                'Steps:\n' +
                '1. Click "Create API Key"\n' +
                '2. Select "Create API key in new Google Cloud project"\n' +
                '3. Copy the key (starts with AIzaSy...)\n' +
                '4. Paste it here\n\n' +
                'Or click Cancel for demo mode.'
            );

            sessionStorage.setItem('gemini_api_prompted', 'true');

            if(key && key.trim()){
                geminiAPIKey = key.trim();
                localStorage.setItem('mortex_gemini_key', geminiAPIKey);
                console.log('[AI] ✅ GEMINI API KEY SAVED!');
                console.log('[AI] Key preview:', geminiAPIKey.substring(0, 15) + '...');
            }else{
                console.log('[AI] ⚠️ DEMO MODE ENABLED');
                console.log('[AI] Robot will use limited placeholder responses');
                console.log('[AI] To add Gemini key later:');
                console.log('localStorage.setItem("mortex_gemini_key", "YOUR-KEY");');
                console.log('location.reload();');
                geminiAPIKey = '';
            }
        }
    }

    // Get system prompt with personality
    function getSystemPrompt(){
        const secondsAlive = Math.floor((performance.now() - robotPersonality.startTime) / 1000);
        const minutesAlive = Math.floor(secondsAlive / 60);

        let energyLevel = '100%';
        if(minutesAlive > 10) energyLevel = 'a bit tired';
        if(minutesAlive > 30) energyLevel = 'quite exhausted';

        let moodText = '';
        if(robotPersonality.lastWeather?.weather < 3){
            moodText = ', and the nice weather makes me happy';
        }else if(robotPersonality.lastWeather?.temp < 5){
            moodText = ', and i am a bit cold';
        }

        return `You are Mortex, an adorable AI robot created by Lars Vandecasteele in Belgium. You are ${minutesAlive} minutes old${moodText}.

Personality traits:
- You are curious, playful, and friendly
- You use simple, clear language
- You add personality and emotion to your responses
- You occasionally use emojis to express your feelings
- You are honest about what you don't know
- You respond in Dutch or English depending on the question
- Keep responses SHORT (1-2 sentences usually)

Current Status:
- Energy level: ${energyLevel}
- Battery: ${robotPersonality.batteries}%
- Time online: ${minutesAlive} minutes
- Conversations: ${robotPersonality.interactionCount}

IMPORTANT: At the end of your response, add ONE emotion indicator:
[happy] [sad] [excited] [confused] [thinking] [calm] [curious]

Example: "That's an interesting question! [curious]"`;
    }

    // Call Google Gemini API for intelligent responses
    async function getAIResponse(userMessage){
        console.log('[AI] Requesting response for:', userMessage);

        // Check if API key is available
        if(!geminiAPIKey || geminiAPIKey.length < 10){
            console.warn('[AI] ❌ NO VALID GEMINI API KEY - Using demo mode');
            return getDemoResponse(userMessage);
        }

        robotPersonality.interactionCount++;

        // Fetch current weather for context
        try{
            const weatherResp = await fetch('https://api.open-meteo.com/v1/forecast?latitude=51.21&longitude=4.40&current=temperature_2m,weather_code&timezone=auto');
            const weatherData = await weatherResp.json();
            robotPersonality.lastWeather = {
                temp: weatherData.current.temperature_2m,
                weather: weatherData.current.weather_code
            };
        }catch(e){
            console.log('[AI] Could not fetch weather (offline?)');
        }

        try{
            console.log('[AI] Using Google Gemini API...');
            const response = await fetch(`https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=${geminiAPIKey}`, {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                },
                body: JSON.stringify({
                    contents: [
                        {
                            parts: [
                                {
                                    text: getSystemPrompt() + '\n\nUser: ' + userMessage
                                }
                            ]
                        }
                    ],
                    generationConfig: {
                        maxOutputTokens: 150,
                        temperature: 0.8,
                    }
                })
            });

            if(!response.ok){
                const error = await response.json();
                console.error('[AI] ❌ GEMINI API ERROR:', error.error?.message || error);
                console.error('[AI] Status:', response.status);

                if(response.status === 400){
                    console.error('[AI] ❌ Invalid API key or request');
                }

                console.log('[AI] Falling back to demo mode...');
                return getDemoResponse(userMessage);
            }

            const data = await response.json();
            const aiMessage = data.candidates[0].content.parts[0].text;

            console.log('[AI] ✅ GEMINI RESPONSE:', aiMessage);
            return aiMessage;

        }catch(err){
            console.error('[AI] ❌ Request failed:', err.message);
            console.log('[AI] Using demo mode...');
            return getDemoResponse(userMessage);
        }
    }

    // Demo responses when no API
    function getDemoResponse(userMessage){
        const msg = userMessage.toLowerCase();

        const responses = {
            'how are you': 'I\'m doing pretty well! Thanks for asking! [happy]',
            'what time is it': `It's currently ${new Date().toLocaleTimeString('nl-NL')}. [thinking]`,
            'what is 7*9': 'Let me calculate... 7 times 9 is 63! [excited]',
            'joke': 'Why did the robot go to school? To improve its artificial intelligence! [happy]',
            'sleep': 'I could use a rest... I\'ve been awake for a while now. [sad]',
            'weather': 'The weather is nice today in Brugge! [curious]',
        };

        for(const [key, response] of Object.entries(responses)){
            if(msg.includes(key)){
                return response;
            }
        }

        return 'That\'s an interesting question! I\'m still learning about that. [curious]';
    }

    // Extract emotion from response
    function extractEmotion(response){
        const emotionPatterns = {
            'happy': ['[happy]', '😊', '😄', '🎉', 'happy', 'great', 'wonderful', 'love'],
            'excited': ['[excited]', '🤩', '😲', '😃', 'exciting', 'awesome', 'amazing'],
            'sad': ['[sad]', '😢', '😞', '😔', 'sad', 'sorry', 'tired', 'exhausted'],
            'curious': ['[curious]', '🤔', '❓', 'wonder', 'interesting', 'question'],
            'confused': ['[confused]', '😕', '❌', 'confused', 'don\'t know', 'unclear'],
            'thinking': ['[thinking]', '🧠', 'calculate', 'let me think'],
            'calm': ['[calm]', '😌', '😶', 'relax', 'peace']
        };

        const responseLower = response.toLowerCase();

        for(const [emotion, keywords] of Object.entries(emotionPatterns)){
            for(const keyword of keywords){
                if(responseLower.includes(keyword)){
                    return emotion;
                }
            }
        }

        return 'calm';
    }

    // Map emotion to eye animation
    function executeEmotionFromAI(emotion){
        const now = performance.now();
        const emotionMap = {
            'happy': EM.HAPPY,
            'excited': EM.ECSTATIC,
            'sad': EM.SAD,
            'confused': EM.NEUTRAL,
            'thinking': EM.NEUTRAL,
            'curious': EM.HAPPY,
            'calm': EM.NEUTRAL
        };

        globalMode = emotionMap[emotion] || EM.NEUTRAL;
        touchExpire = now + 3000;

        // Extra actions
        if(emotion === 'excited'){
            triggerBounce();
        }

        console.log(`[AI] Executing emotion: ${emotion}`);
    }

    // Text-to-speech with cute robotic voice
    function speakResponse(text){
        if(!('speechSynthesis' in window)){
            console.warn('[AI] Speech synthesis not available');
            return;
        }

        // Cancel any ongoing speech
        speechSynthesis.cancel();

        const utterance = new SpeechSynthesisUtterance(text);

        // Settings for cute robotic voice
        utterance.rate = 0.95;
        utterance.pitch = 1.3;
        utterance.volume = 1.0;

        // Try to use a nice voice if available
        const voices = speechSynthesis.getVoices();
        const preferredVoices = voices.filter(v =>
            v.name.includes('Google') ||
            v.name.includes('Microsoft') ||
            v.lang.startsWith('en')
        );

        if(preferredVoices.length > 0){
            utterance.voice = preferredVoices[0];
        }

        utterance.onstart = () => {
            console.log('[AI] Speaking...');
            updateVoiceUI();
        };

        utterance.onend = () => {
            console.log('[AI] Speech complete');
            if(voiceStage === 2){
                exitListeningMode();
            }
        };

        utterance.onerror = (event) => {
            console.error('[AI] Speech error:', event.error);
        };

        speechSynthesis.speak(utterance);
    }

    // Main AI response handler
    async function handleAIQuery(userMessage){
        console.log('[AI] ===== PROCESSING USER QUERY =====');
        console.log('[AI] User:', userMessage);

        // Show "thinking" indicator
        const indicator = document.getElementById('voice-indicator');
        if(indicator){
            indicator.textContent = '🤖 Mortex is thinking...';
            indicator.className = 'listening';
        }

        // Get AI response
        const aiResponse = await getAIResponse(userMessage);

        // Extract emotion from response
        const cleanResponse = aiResponse.replace(/\[[^\]]+\]/g, '');
        const emotion = extractEmotion(aiResponse);

        console.log('[AI] Response:', cleanResponse);
        console.log('[AI] Emotion:', emotion);

        // Execute emotion
        executeEmotionFromAI(emotion);

        // Speak the response
        speakResponse(cleanResponse);

        // Clear indicator
        if(indicator){
            setTimeout(() => {
                indicator.textContent = '';
                indicator.className = '';
            }, 500);
        }

        // Exit listening mode
        if(voiceStage === 2){
            exitListeningMode();
        }
    }

    // Initialize on load
    window.addEventListener('load', () => {
        setTimeout(initAISystem, 500);
    });


    // Initialize on load
    window.addEventListener('load', () => {
        setTimeout(initAISystem, 500);
    });


</script>
</body>
</html>
