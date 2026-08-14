<!DOCTYPE html>
<html lang="kk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>MAX GAME - Free Fire MAX</title>
    <style>
        *{margin:0;padding:0;box-sizing:border-box;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,sans-serif}
        html,body{background:#050810;height:100%;overflow:hidden}
        body{background:radial-gradient(circle at 30% 20%, #0a1a33 0%, #050810 55%, #000 100%)}
        .page{position:fixed;inset:0;display:flex;justify-content:center;align-items:center;padding:16px;opacity:0;pointer-events:none;transition:opacity 0.6s ease, transform 0.6s cubic-bezier(0.16,1,0.3,1);transform:scale(0.95);z-index:1}
        .page.active{opacity:1;pointer-events:auto;transform:scale(1);z-index:2}
        .page.exit{opacity:0;transform:scale(0.92);z-index:1}
        .card{max-width:480px;width:100%;background:rgba(17,17,17,0.92);border:1px solid #2196ff;border-radius:24px;padding:24px 20px;text-align:center;backdrop-filter:blur(4px);animation:glowPulse 3s ease-in-out infinite;max-height:95vh;overflow-y:auto}
        @keyframes glowPulse{0%,100%{box-shadow:0 0 20px rgba(33,150,255,0.08);border-color:#2196ff}50%{box-shadow:0 0 45px rgba(33,150,255,0.25);border-color:#5ab8ff}}
        .card::-webkit-scrollbar{width:3px}
        .card::-webkit-scrollbar-thumb{background:#2196ff;border-radius:10px}
        .logo{font-size:32px;font-weight:900;color:#fff;letter-spacing:3px}
        .logo span{color:#2196ff;text-shadow:0 0 20px rgba(33,150,255,0.3)}
        .sub{color:#666;font-size:11px;letter-spacing:2px;border-bottom:1px solid #1a1a1a;padding-bottom:12px;margin-bottom:16px}
        #introScreen{position:fixed;inset:0;background:#000;display:flex;justify-content:center;align-items:center;z-index:10;overflow:hidden;transition:opacity 1s ease}
        #introScreen.hidden{opacity:0;pointer-events:none}
        .smoke{position:absolute;inset:-20%;background:radial-gradient(circle at 30% 40%, rgba(60,60,60,0.35) 0%, transparent 45%),radial-gradient(circle at 70% 60%, rgba(40,40,40,0.3) 0%, transparent 50%),radial-gradient(circle at 50% 20%, rgba(80,80,80,0.2) 0%, transparent 40%);filter:blur(30px);animation:smokeDrift 9s ease-in-out infinite;transition:opacity 0.8s ease}
        .smoke.fadeOut{opacity:0}
        @keyframes smokeDrift{0%,100%{transform:translate(0,0) scale(1)}50%{transform:translate(3%,-2%) scale(1.08)}}
        .letters-row{display:flex;gap:18px;position:relative;z-index:1}
        .intro-letter{font-size:88px;font-weight:900;color:#fff;text-shadow:0 0 20px rgba(255,255,255,0.5),0 0 45px rgba(255,255,255,0.25);opacity:0;transform:translateY(-140px);transition:opacity 0.5s ease,transform 0.5s cubic-bezier(.34,1.4,.4,1)}
        .intro-letter.dropped{opacity:1;transform:translateY(0)}
        #letterRain{position:fixed;inset:0;z-index:0;overflow:hidden;pointer-events:none}
        .fall-letter{position:absolute;top:-100px;font-weight:900;color:#2196ff;text-shadow:0 0 12px rgba(33,150,255,0.6),0 0 26px rgba(33,150,255,0.3);opacity:0;animation-name:fallDown;animation-timing-function:linear;animation-iteration-count:infinite}
        @keyframes fallDown{0%{transform:translateY(-120px);opacity:0}8%{opacity:0.5}92%{opacity:0.5}100%{transform:translateY(115vh);opacity:0}}
        .header-row{display:flex;align-items:center;gap:14px;justify-content:center;margin-bottom:6px}
        .orb-wrap{width:44px;height:44px;flex-shrink:0;position:relative}
        .orb{width:100%;height:100%;border-radius:50%;background:radial-gradient(circle at 35% 30%, rgba(33,150,255,0.9), rgba(33,150,255,0.15) 60%, transparent 75%);animation:orbFloat 3s ease-in-out infinite;position:relative}
        .orb::before{content:'';position:absolute;inset:-6px;border-radius:50%;border:1px solid rgba(33,150,255,0.4);animation:orbRing 2.4s ease-in-out infinite}
        @keyframes orbFloat{0%,100%{transform:translateY(0)}50%{transform:translateY(-4px)}}
        @keyframes orbRing{0%,100%{transform:scale(1);opacity:0.5}50%{transform:scale(1.25);opacity:0}}
        .logo span{animation:logoGlow 2s ease-in-out infinite}
        @keyframes logoGlow{0%,100%{text-shadow:0 0 10px rgba(33,150,255,0.3)}50%{text-shadow:0 0 25px rgba(33,150,255,0.8),0 0 40px rgba(33,150,255,0.4)}}
        .input-wrap{position:relative;margin-bottom:12px}
        .input{width:100%;padding:14px;background:#0a0e18;border:1px solid #1c2436;border-radius:12px;color:#2196ff;font-size:16px;text-align:center;outline:none;transition:all 0.3s}
        .input:focus{border-color:#2196ff;box-shadow:0 0 20px rgba(33,150,255,0.25);transform:scale(1.02)}
        .status{color:#666;font-size:12px;margin-bottom:14px;min-height:16px;transition:0.2s;padding:8px;border-radius:8px;background:rgba(0,0,0,0.3)}
        .status span{color:#2196ff}
        .status.success{color:#00ff66;border:1px solid rgba(0,255,102,0.1)}
        .status.error{color:#ff4444;border:1px solid rgba(255,68,68,0.1)}
        .status.shake{animation:shake 0.4s}
        @keyframes shake{25%{transform:translateX(-6px)}75%{transform:translateX(6px)}}
        .features{background:#0a0a0a;border:1px solid #1a1a1a;border-radius:12px;padding:14px;text-align:left}
        .features .title{color:#666;font-size:10px;letter-spacing:1px;margin-bottom:10px}
        .feature-item{display:flex;align-items:center;gap:8px;padding:7px 0;border-bottom:1px solid #1a1a1a;font-size:12px;color:#ccc}
        .feature-item:last-child{border-bottom:none}
        .feature-item .dot{width:6px;height:6px;border-radius:50%;background:#2196ff;box-shadow:0 0 8px #2196ff;flex-shrink:0}
        .cta-btn{width:100%;padding:16px;background:rgba(33,150,255,0.1);border:1px solid #2196ff;border-radius:12px;color:#2196ff;font-size:18px;font-weight:700;cursor:pointer;transition:all 0.25s;margin-top:16px;animation:btnPulse 2.5s ease-in-out infinite}
        @keyframes btnPulse{0%,100%{box-shadow:0 0 8px rgba(33,150,255,0.15)}50%{box-shadow:0 0 20px rgba(33,150,255,0.4)}}
        .cta-btn:active{transform:scale(0.96)}
        .menu-grid{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;margin:12px 0}
        .menu-btn{padding:12px 6px;background:rgba(33,150,255,0.06);border:1px solid rgba(33,150,255,0.1);border-radius:12px;color:#ccc;font-size:11px;font-weight:600;cursor:pointer;transition:all 0.25s}
        .menu-btn:active{transform:scale(0.95);background:rgba(33,150,255,0.12)}
        .menu-btn .icon{font-size:20px;display:block;margin-bottom:3px}
        .menu-btn.disabled{opacity:0.4;pointer-events:none}
        .file-upload-section{background:rgba(0,0,0,0.3);border:1px solid rgba(255,255,255,0.04);border-radius:12px;padding:14px;text-align:left;margin-top:12px}
        .file-upload-section .title{color:#555;font-size:10px;letter-spacing:1px;margin-bottom:8px}
        .file-upload-area{display:flex;gap:10px;align-items:center}
        .file-upload-area input[type="file"]{display:none}
        .file-label{flex:1;padding:10px;background:#0a0e18;border:1px dashed #1c2436;border-radius:8px;color:#555;font-size:11px;text-align:center;cursor:pointer;transition:all 0.3s}
        .file-label:hover{border-color:#2196ff;color:#2196ff}
        .upload-btn{padding:10px 16px;background:rgba(33,150,255,0.1);border:1px solid #2196ff;border-radius:8px;color:#2196ff;font-size:11px;font-weight:600;cursor:pointer;transition:all 0.25s}
        .upload-btn:active{transform:scale(0.95)}
        .file-info{color:#444;font-size:10px;margin-top:6px}
        .file-info span{color:#2196ff}
        .file-section{background:rgba(0,0,0,0.3);border:1px solid rgba(255,255,255,0.04);border-radius:12px;padding:12px 14px;text-align:left;margin-top:10px}
        .file-section .title{color:#555;font-size:10px;letter-spacing:1px;margin-bottom:8px;display:flex;justify-content:space-between}
        .file-item{display:flex;align-items:center;justify-content:space-between;padding:5px 0;border-bottom:1px solid rgba(255,255,255,0.03)}
        .file-item:last-child{border-bottom:none}
        .file-item .name{color:#aaa;font-size:11px;flex:1}
        .file-item .status-icon{font-size:12px;margin:0 8px}
        .file-item .status-icon.loaded{color:#00ff66}
        .file-item .status-icon.missing{color:#444}
        .switch{position:relative;width:36px;height:20px;flex-shrink:0;cursor:pointer}
        .switch input{opacity:0;width:0;height:0}
        .slider{position:absolute;inset:0;background:#1a1a1a;border-radius:10px;transition:all 0.3s;border:1px solid #333}
        .slider::before{content:'';position:absolute;height:12px;width:12px;left:3px;bottom:3px;background:#555;border-radius:50%;transition:all 0.3s}
        .switch input:checked + .slider{background:rgba(33,150,255,0.2);border-color:#2196ff}
        .switch input:checked + .slider::before{transform:translateX(14px);background:#2196ff;box-shadow:0 0 12px rgba(33,150,255,0.4)}
        .code-view{background:#0a0e18;border:1px solid #1a1a1a;border-radius:8px;padding:8px;margin-top:4px;font-size:8px;color:#555;font-family:monospace;white-space:pre-wrap;word-break:break-all;max-height:60px;overflow-y:auto;display:none}
        .code-view.show{display:block}
        .toggle-code{background:none;border:none;color:#2196ff;font-size:9px;cursor:pointer;padding:2px 4px}
        .game-container{width:100%;height:400px;background:#0a0e18;border-radius:12px;border:1px solid #1a1a1a;overflow:hidden;position:relative;margin:12px 0}
        .game-container iframe{width:100%;height:100%;border:none;background:#000}
        .game-controls{display:flex;gap:8px;flex-wrap:wrap;justify-content:center;margin:8px 0}
        .game-btn{padding:10px 16px;background:rgba(33,150,255,0.08);border:1px solid rgba(33,150,255,0.2);border-radius:8px;color:#2196ff;font-size:12px;font-weight:600;cursor:pointer;transition:all 0.25s;flex:1;min-width:70px}
        .game-btn:active{transform:scale(0.95);background:rgba(33,150,255,0.2)}
        .game-btn.primary{background:rgba(0,255,102,0.1);border-color:#00ff66;color:#00ff66}
        .game-btn.danger{background:rgba(255,68,68,0.1);border-color:#ff4444;color:#ff4444}
        .game-status{font-size:11px;padding:6px;border-radius:6px;background:rgba(0,0,0,0.3);margin:6px 0}
        .game-status.online{color:#00ff66;border:1px solid rgba(0,255,102,0.1)}
        .game-status.offline{color:#ff4444;border:1px solid rgba(255,68,68,0.1)}
        .game-status.loading{color:#ffaa00;border:1px solid rgba(255,170,0,0.1)}
        .github-section{background:rgba(0,0,0,0.3);border:1px solid rgba(255,255,255,0.04);border-radius:12px;padding:12px;margin-top:10px}
        .github-section .title{color:#555;font-size:10px;letter-spacing:1px;margin-bottom:8px}
        .github-btns{display:flex;gap:8px;flex-wrap:wrap;justify-content:center}
        .github-btn{padding:8px 16px;background:rgba(255,255,255,0.05);border:1px solid #333;border-radius:8px;color:#888;font-size:11px;cursor:pointer;transition:all 0.25s;display:inline-flex;align-items:center;gap:6px}
        .github-btn:hover{border-color:#2196ff;color:#2196ff}
        .github-btn:active{transform:scale(0.95)}
        .github-btn .icon{font-size:14px}
        .bottom-nav{display:flex;gap:10px;margin-top:12px;border-top:1px solid #1a1a1a;padding-top:12px}
        .nav-btn{flex:1;padding:8px;background:rgba(255,255,255,0.03);border:1px solid #1a1a1a;border-radius:10px;color:#666;font-size:11px;font-weight:600;cursor:pointer;transition:all 0.25s}
        .nav-btn.active{color:#2196ff;border-color:#2196ff;background:rgba(33,150,255,0.06)}
        .nav-btn:active{transform:scale(0.95)}
        .progress-wrap{width:100%;height:3px;background:#1a1a1a;border-radius:2px;margin:8px 0;overflow:hidden}
        .progress-bar{height:100%;width:0%;background:linear-gradient(to right,#2196ff,#00ff66);border-radius:2px;transition:width 0.5s ease}
        .footer{color:#333;font-size:9px;margin-top:14px}
        .footer span{color:#2196ff}
        .hash-display{color:#444;font-size:8px;word-break:break-all;margin-top:4px}
    </style>
</head>
<body>
<div id="letterRain"></div>
<div id="introScreen"><div class="smoke" id="smoke"></div><div class="letters-row"><span class="intro-letter" id="letM">M</span><span class="intro-letter" id="letA">A</span><span class="intro-letter" id="letX">X</span></div></div>

<!-- PAGE 1: LOGIN -->
<div class="page active" id="page1">
    <div class="card">
        <div class="header-row"><div class="orb-wrap"><div class="orb"></div></div><div class="logo">MAX <span>APP</span></div></div>
        <div class="sub">⚡ SPEED X BOOSTER</div>
        <div class="input-wrap"><input type="password" class="input" id="pass" placeholder="Құпия сөз (MAX)"></div>
        <div class="status" id="status">🔒 <span>Кіру үшін құпия сөзді енгізіңіз</span></div>
        <div class="features">
            <div class="title">✨ MAX МҮМКІНДІКТЕРІ</div>
            <div class="feature-item"><span class="dot"></span><span>Free Fire MAX ойынына кіру</span></div>
            <div class="feature-item"><span class="dot"></span><span>Барлық құрылғыларда қолжетімді</span></div>
            <div class="feature-item"><span class="dot"></span><span>Деректеріңіз қорғалған</span></div>
        </div>
        <button class="cta-btn" id="loginBtn">КІРУ</button>
        <div class="footer">⚡ <span>MAX</span> v5.0</div>
    </div>
</div>

<!-- PAGE 2: MENU -->
<div class="page" id="page2">
    <div class="card">
        <div class="logo">MAX <span>PRO</span></div>
        <div class="sub">⚡ SPEED X</div>
        <div class="progress-wrap"><div class="progress-bar" id="progressBar"></div></div>
        <div class="menu-grid">
            <button class="menu-btn" onclick="boostFPS()"><span class="icon">⚡</span>FPS Boost</button>
            <button class="menu-btn" onclick="setAimbot()"><span class="icon">🎯</span>Aimbot</button>
            <button class="menu-btn" onclick="connectVPN()"><span class="icon">🌐</span>VPN</button>
            <button class="menu-btn" onclick="antiBan()"><span class="icon">🛡️</span>Anti-Ban</button>
            <button class="menu-btn" onclick="clearCache()"><span class="icon">🗑️</span>Cache</button>
            <button class="menu-btn" onclick="resetAll()"><span class="icon">🔄</span>Reset</button>
        </div>
        <div class="status" id="menuStatus">⚡ <span>Функциялар дайын</span></div>
        <div class="bottom-nav">
            <button class="nav-btn active" onclick="goToPage(2)">🏠 Басты</button>
            <button class="nav-btn" onclick="goToPage(3)">📁 Файлдар</button>
            <button class="nav-btn" onclick="goToPage(4)">🎮 Ойын</button>
            <button class="nav-btn" onclick="showHelp()">❓ Көмек</button>
        </div>
        <div class="footer">⚡ <span>MAX</span> v5.0</div>
    </div>
</div>

<!-- PAGE 3: FILES -->
<div class="page" id="page3">
    <div class="card">
        <div class="logo">MAX <span>FILES</span></div>
        <div class="sub">📁 Файлдарды басқару</div>
        <div class="file-upload-section">
            <div class="title">📤 ФАЙЛДЫ ЖҮКТЕУ</div>
            <div class="file-upload-area">
                <label class="file-label" id="fileLabel" onclick="document.getElementById('fileInput').click()">📁 <span id="fileName">Файл таңдаңыз</span></label>
                <input type="file" id="fileInput" accept=".txt,.ini,.cfg,.dat,.conf,.json" onchange="handleFile(this)">
                <button class="upload-btn" onclick="applyFile()">📥 Қосу</button>
            </div>
            <div class="file-info" id="fileInfo">📄 <span>Ешқандай файл жүктелмеді</span></div>
        </div>
        <div class="file-section">
            <div class="title">📁 ОЙЫН КОНФИГІ <span style="color:#444;font-size:9px;" id="fileCount">0/6</span></div>
            <div class="file-item"><span class="name">📄 aimconfig.txt</span><button class="toggle-code" onclick="toggleCode('code-aimconfig')">📄</button><span class="status-icon missing" id="icon-aimconfig">⬜</span><label class="switch"><input type="checkbox" id="chk-aimconfig" onchange="toggleConfig(this)"><span class="slider"></span></label><div class="code-view" id="code-aimconfig">AIMLOCK V9🔥\nAIMFOV🔥\nРежим: Smooth\nҚұрылғы: iOS\nПакет: com.dts.freefiremax</div></div>
            <div class="file-item"><span class="name">📄 config.ini</span><button class="toggle-code" onclick="toggleCode('code-config')">📄</button><span class="status-icon missing" id="icon-config">⬜</span><label class="switch"><input type="checkbox" id="chk-config" onchange="toggleConfig(this)"><span class="slider"></span></label><div class="code-view" id="code-config">[HEADSHOT]\nVersion=2026\nDevice=iOS\nHeadshot=90\nAimbot=true\nFOV=360\nHz=120</div></div>
            <div class="file-item"><span class="name">📄 graphics.ini</span><button class="toggle-code" onclick="toggleCode('code-graphics')">📄</button><span class="status-icon missing" id="icon-graphics">⬜</span><label class="switch"><input type="checkbox" id="chk-graphics" onchange="toggleConfig(this)"><span class="slider"></span></label><div class="code-view" id="code-graphics">[GRAPHICS]\nQuality=Smooth\nFPS=Ultra\nShadow=Low\nAntiAliasing=Off</div></div>
            <div class="file-item"><span class="name">📄 settings.cfg</span><button class="toggle-code" onclick="toggleCode('code-settings')">📄</button><span class="status-icon missing" id="icon-settings">⬜</span><label class="switch"><input type="checkbox" id="chk-settings" onchange="toggleConfig(this)"><span class="slider"></span></label><div class="code-view" id="code-settings">[SETTINGS]\nSensitivity=95\nRedDot=90\nScope2x=85\nFreeLook=70</div></div>
            <div class="file-item"><span class="name">📄 aimbot.conf</span><button class="toggle-code" onclick="toggleCode('code-aimbot')">📄</button><span class="status-icon missing" id="icon-aimbot">⬜</span><label class="switch"><input type="checkbox" id="chk-aimbot" onchange="toggleConfig(this)"><span class="slider"></span></label><div class="code-view" id="code-aimbot">[AIMBOT]\nEnabled=true\nLockSpeed=2.5\nFOV=30\nSmooth=true</div></div>
            <div class="file-item"><span class="name">📄 headshot.dat</span><button class="toggle-code" onclick="toggleCode('code-headshot')">📄</button><span class="status-icon missing" id="icon-headshot">⬜</span><label class="switch"><input type="checkbox" id="chk-headshot" onchange="toggleConfig(this)"><span class="slider"></span></label><div class="code-view" id="code-headshot">DATA_VERSION=1.0\nHEADSHOT_RATE=90\nAIMBOT_ENABLED=1\nFOV_ANGLE=360</div></div>
        </div>
        <div class="status" style="margin-top:12px;" id="fileStatus">⚡ <span id="activeFiles">0</span> файл қосылған</div>
        <div class="bottom-nav">
            <button class="nav-btn" onclick="goToPage(2)">🏠 Басты</button>
            <button class="nav-btn active" onclick="goToPage(3)">📁 Файлдар</button>
            <button class="nav-btn" onclick="goToPage(4)">🎮 Ойын</button>
            <button class="nav-btn" onclick="showHelp()">❓ Көмек</button>
        </div>
        <div class="footer">⚡ <span>MAX</span> v5.0</div>
    </div>
</div>

<!-- PAGE 4: GAME + GITHUB -->
<div class="page" id="page4">
    <div class="card">
        <div class="logo">MAX <span>GAME</span></div>
        <div class="sub">🎮 FREE FIRE MAX</div>
        <div class="game-container" id="gameContainer"><iframe id="gameFrame" src="about:blank" allow="autoplay; fullscreen"></iframe></div>
        <div class="game-controls">
            <button class="game-btn primary" id="gameStartBtn" onclick="startGame()">▶️ ҚОСУ</button>
            <button class="game-btn danger" onclick="stopGame()">⏹️ ТОҚТАТУ</button>
            <button class="game-btn" onclick="fullscreenGame()">⛶ ТОЛЫҚ ЭКРАН</button>
            <button class="game-btn" onclick="reloadGame()">🔄 ЖАҢАРТУ</button>
        </div>
        <div class="game-status offline" id="gameStatus">⛔ Ойын өшірулі</div>
        <div class="github-section">
            <div class="title">🐙 GITHUB-ҚА ШЫҒАРУ</div>
            <div class="github-btns">
                <button class="github-btn" onclick="exportToGitHub()"><span class="icon">📦</span> JSON Экспорт</button>
                <button class="github-btn" onclick="exportAllData()"><span class="icon">📄</span> Толық есеп</button>
                <button class="github-btn" onclick="exportHTML()"><span class="icon">🌐</span> HTML Код</button>
            </div>
        </div>
        <div class="file-section" style="margin-top:10px;">
            <div class="title">📂 ЖҮКТЕЛГЕН ФАЙЛДАР <span style="color:#444;font-size:9px;" id="uploadedCount">0</span></div>
            <div id="uploadedFilesList" style="max-height:100px;overflow-y:auto;font-size:10px;color:#555;"><div style="padding:8px;text-align:center;color:#444;">Файлдар жүктелмеді</div></div>
        </div>
        <div class="hash-display" id="hashDisplay">🔑 Хэш: -</div>
        <div class="bottom-nav">
            <button class="nav-btn" onclick="goToPage(2)">🏠 Басты</button>
            <button class="nav-btn" onclick="goToPage(3)">📁 Файлдар</button>
            <button class="nav-btn active" onclick="goToPage(4)">🎮 Ойын</button>
            <button class="nav-btn" onclick="showHelp()">❓ Көмек</button>
        </div>
        <div class="footer">⚡ <span>MAX</span> v5.0 | Free Fire MAX</div>
    </div>
</div>

<script>
var FILE_CONTENTS = {
    'aimconfig.txt': 'AIMLOCK V9🔥\nAIMFOV🔥\nРежим: Smooth\nҚұрылғы: iOS\nПакет: com.dts.freefiremax',
    'config.ini': '[HEADSHOT]\nVersion=2026\nDevice=iOS\nHeadshot=90\nAimbot=true\nFOV=360\nHz=120',
    'graphics.ini': '[GRAPHICS]\nQuality=Smooth\nFPS=Ultra\nShadow=Low\nAntiAliasing=Off',
    'settings.cfg': '[SETTINGS]\nSensitivity=95\nRedDot=90\nScope2x=85\nFreeLook=70',
    'aimbot.conf': '[AIMBOT]\nEnabled=true\nLockSpeed=2.5\nFOV=30\nSmooth=true',
    'headshot.dat': 'DATA_VERSION=1.0\nHEADSHOT_RATE=90\nAIMBOT_ENABLED=1\nFOV_ANGLE=360'
};
var loadedFiles = {}, uploadedFileContent = null, uploadedFileName = '', currentPage = 1, gameRunning = false, uploadedFiles = [];

function goToPage(num) {
    if (num === currentPage) return;
    var oldPage = document.getElementById('page' + currentPage);
    var newPage = document.getElementById('page' + num);
    oldPage.classList.remove('active');
    oldPage.classList.add('exit');
    setTimeout(function() { oldPage.classList.remove('exit'); newPage.classList.add('active'); currentPage = num; }, 400);
}
function setProgress(v) { var b = document.getElementById('progressBar'); if (b) b.style.width = Math.min(100, Math.max(0, v)) + '%'; }
function toggleCode(id) { var el = document.getElementById(id); if (el) el.classList.toggle('show'); }
function simpleHash(str) { var h = 0; for (var i = 0; i < str.length; i++) { var c = str.charCodeAt(i); h = ((h << 5) - h) + c; h = h & h; } return (h >>> 0).toString(16).toUpperCase().padStart(8, '0'); }

// LOGIN
var passInput = document.getElementById('pass'), statusEl = document.getElementById('status');
function checkPass() {
    var val = passInput.value.trim();
    statusEl.classList.remove('shake');
    if (val === 'MAX') {
        statusEl.className = 'status success';
        statusEl.innerHTML = '✅ <span>Құпия сөз дұрыс!</span>';
        setProgress(100);
        setTimeout(function() {
            document.getElementById('page1').classList.remove('active');
            document.getElementById('page1').classList.add('exit');
            setTimeout(function() {
                document.getElementById('page1').classList.remove('exit');
                document.getElementById('page2').classList.add('active');
                currentPage = 2;
                document.querySelectorAll('#page2 .menu-btn').forEach(function(b) { b.classList.remove('disabled'); });
            }, 400);
        }, 500);
    } else if (val.length === 0) {
        statusEl.className = 'status';
        statusEl.innerHTML = '🔒 <span>Кіру үшін құпия сөзді енгізіңіз</span>';
        setProgress(0);
    } else {
        statusEl.className = 'status error';
        statusEl.innerHTML = '❌ <span style="color:#ff4444">Қате құпия сөз!</span>';
        statusEl.classList.add('shake');
        setProgress(20);
    }
}
passInput.addEventListener('input', checkPass);
passInput.addEventListener('keydown', function(e) { if(e.key === 'Enter') { e.preventDefault(); checkPass(); } });
document.getElementById('loginBtn').addEventListener('click', checkPass);

// FILES
function handleFile(input) {
    var file = input.files[0];
    if (!file) return;
    uploadedFileName = file.name;
    document.getElementById('fileName').textContent = '📄 ' + file.name;
    document.getElementById('fileInfo').innerHTML = '📄 <span style="color:#00ff66;">' + file.name + ' таңдалды</span>';
    var reader = new FileReader();
    reader.onload = function(e) {
        uploadedFileContent = e.target.result;
        var fileData = { name: file.name, size: file.size, content: uploadedFileContent, hash: simpleHash(uploadedFileContent), date: new Date().toLocaleString() };
        uploadedFiles.push(fileData);
        updateUploadedList();
        var iconId = getIconId(file.name);
        if (iconId) { document.getElementById(iconId).textContent = '📄'; document.getElementById(iconId).className = 'status-icon loaded'; }
        updateFileCount();
        document.getElementById('hashDisplay').textContent = '🔑 Хэш: ' + fileData.hash;
    };
    reader.onerror = function() { document.getElementById('fileInfo').innerHTML = '❌ <span style="color:#ff4444;">Файлды оқу мүмкін емес!</span>'; };
    reader.readAsText(file);
}
function getIconId(filename) {
    var map = { 'aimconfig.txt':'icon-aimconfig', 'config.ini':'icon-config', 'graphics.ini':'icon-graphics', 'settings.cfg':'icon-settings', 'aimbot.conf':'icon-aimbot', 'headshot.dat':'icon-headshot' };
    return map[filename] || null;
}
function getCheckboxId(filename) {
    var map = { 'aimconfig.txt':'chk-aimconfig', 'config.ini':'chk-config', 'graphics.ini':'chk-graphics', 'settings.cfg':'chk-settings', 'aimbot.conf':'chk-aimbot', 'headshot.dat':'chk-headshot' };
    return map[filename] || null;
}
function applyFile() {
    if (!uploadedFileContent) { document.getElementById('fileInfo').innerHTML = '❌ <span style="color:#ff4444;">Алдымен файл таңдаңыз!</span>'; return; }
    var iconId = getIconId(uploadedFileName);
    if (iconId) { document.getElementById(iconId).textContent = '✅'; document.getElementById(iconId).className = 'status-icon loaded'; }
    var chkId = getCheckboxId(uploadedFileName);
    if (chkId) { document.getElementById(chkId).checked = true; }
    loadedFiles[uploadedFileName] = uploadedFileContent;
    document.getElementById('fileInfo').innerHTML = '✅ <span style="color:#00ff66;">' + uploadedFileName + ' қосылды!</span>';
    applyGameEffects(uploadedFileName, uploadedFileContent);
    updateFileCount();
    updateActiveStatus();
    setProgress(100);
}
function applyGameEffects(filename, content) {
    var effects = [];
    if (filename === 'aimconfig.txt' || filename === 'aimbot.conf') {
        if (content.includes('AIMLOCK') || content.includes('Enabled=true')) effects.push('🎯 Aimbot қосылды');
        if (content.includes('FOV')) effects.push('👁️ Көру бұрышы жаңартылды');
    }
    if (filename === 'config.ini') {
        if (content.includes('Headshot')) effects.push('💀 Headshot параметрлері қосылды');
        if (content.includes('Hz')) effects.push('⚡ Жаңарту жиілігі артты');
    }
    if (filename === 'graphics.ini') {
        if (content.includes('Quality')) effects.push('🎨 Графика оңтайландырылды');
        if (content.includes('FPS')) effects.push('⚡ FPS артты');
    }
    if (filename === 'settings.cfg') {
        if (content.includes('Sensitivity')) effects.push('🎮 Сезімталдық жаңартылды');
    }
    if (filename === 'headshot.dat') {
        if (content.includes('HEADSHOT_RATE')) effects.push('💀 Headshot ылғалдылығы артты');
    }
    if (effects.length > 0) { document.getElementById('fileInfo').innerHTML = '⚡ <span style="color:#00ff66;">' + effects.join(' • ') + '</span>'; }
}
function updateUploadedList() {
    var container = document.getElementById('uploadedFilesList'), count = document.getElementById('uploadedCount');
    if (uploadedFiles.length === 0) { container.innerHTML = '<div style="padding:8px;text-align:center;color:#444;">Файлдар жүктелмеді</div>'; count.textContent = '0'; return; }
    count.textContent = uploadedFiles.length;
    var html = '';
    uploadedFiles.forEach(function(f) { html += '<div style="display:flex;justify-content:space-between;padding:4px 0;border-bottom:1px solid rgba(255,255,255,0.03);font-size:10px;"><span style="color:#aaa;">📄 ' + f.name + ' (' + (f.size/1024).toFixed(1) + 'KB)</span><span style="color:#555;">' + f.hash + '</span></div>'; });
    container.innerHTML = html;
}
function toggleConfig(el) {
    var id = el.id, filename = id.replace('chk-', ''), iconId = 'icon-' + filename;
    if (el.checked) {
        document.getElementById(iconId).textContent = '✅'; document.getElementById(iconId).className = 'status-icon loaded';
        var fullName = filename + '.txt';
        if (!FILE_CONTENTS[fullName]) fullName = filename + '.ini';
        if (!FILE_CONTENTS[fullName]) fullName = filename + '.cfg';
        if (!FILE_CONTENTS[fullName]) fullName = filename + '.dat';
        if (!FILE_CONTENTS[fullName]) fullName = filename + '.conf';
        if (FILE_CONTENTS[fullName]) { applyGameEffects(fullName, FILE_CONTENTS[fullName]); }
        document.getElementById('fileStatus').innerHTML = '✅ <span>' + filename + ' қосылды!</span>';
    } else {
        document.getElementById(iconId).textContent = '⬜'; document.getElementById(iconId).className = 'status-icon missing';
        document.getElementById('fileStatus').innerHTML = '🔒 <span>' + filename + ' өшірілді</span>';
    }
    updateFileCount(); updateActiveStatus();
}
function updateFileCount() {
    var total = 6, loaded = 0;
    ['icon-aimconfig','icon-config','icon-graphics','icon-settings','icon-aimbot','icon-headshot'].forEach(function(id) { var el = document.getElementById(id); if (el && el.textContent === '✅') loaded++; });
    var el = document.getElementById('fileCount'); if (el) el.textContent = loaded + '/' + total;
}
function updateActiveStatus() {
    var count = 0;
    document.querySelectorAll('#page3 .file-item input[type="checkbox"]').forEach(function(cb) { if (cb.checked) count++; });
    var el = document.getElementById('activeFiles'); if (el) el.textContent = count;
}

// MENU FUNCTIONS
function boostFPS() { var s = document.getElementById('menuStatus'); s.className = 'status success'; s.innerHTML = '⚡ <span>FPS 120-ға дейін арттырылды!</span>'; setProgress(100); alert('⚡ FPS 120-ға дейін арттырылды!\n✅ Графика оңтайландырылды\n✅ Кешігу азайтылды'); }
function setAimbot() { var s = document.getElementById('menuStatus'); s.className = 'status success'; s.innerHTML = '🎯 <span>Aimbot қосылды! 95% Headshot</span>'; setProgress(100); alert('🎯 AIMBOT ҚОСЫЛДЫ!\n✅ FOV: 380°\n✅ Headshot: 95%\n✅ Auto-aim: қосылды'); }
function connectVPN() { var s = document.getElementById('menuStatus'); s.className = 'status success'; s.innerHTML = '🌐 <span>VPN қосылды! Жаңа сервер: Азия</span>'; setProgress(100); alert('🌐 VPN ҚОСЫЛДЫ!\n✅ Сервер: Азия (Сингапур)\n✅ Ping: 12ms'); }
function antiBan() { var s = document.getElementById('menuStatus'); s.className = 'status success'; s.innerHTML = '🛡️ <span>Anti-Ban қосылды!</span>'; setProgress(100); alert('🛡️ ANTI-BAN ҚОСЫЛДЫ!\n✅ IP жасырылды\n✅ Деректер шифрланды'); }
function clearCache() { var s = document.getElementById('menuStatus'); s.className = 'status success'; s.innerHTML = '🗑️ <span>Кештер тазартылды!</span>'; setProgress(50); alert('🗑️ КЕШТЕР ТАЗАРТЫЛДЫ!\n✅ Уақытша файлдар жойылды'); }
function resetAll() {
    if (confirm('Барлық параметрлерді қалпына келтіру?')) {
        document.querySelectorAll('#page3 .file-item input[type="checkbox"]').forEach(function(cb) { cb.checked = false; var id = cb.id.replace('chk-', ''); var iconId = 'icon-' + id; var el = document.getElementById(iconId); if (el) { el.textContent = '⬜'; el.className = 'status-icon missing'; } });
        uploadedFileContent = null; uploadedFileName = '';
        document.getElementById('fileName').textContent = 'Файл таңдаңыз';
        document.getElementById('fileInfo').innerHTML = '📄 <span>Ешқандай файл жүктелмеді</span>';
        var s = document.getElementById('menuStatus'); if (s) { s.className = 'status'; s.innerHTML = '🔄 <span>Барлығы қалпына келтірілді</span>'; }
        setProgress(0); updateFileCount(); updateActiveStatus(); stopGame();
    }
}
function showHelp() {
    alert('❓ КӨМЕК\n\n1. Пароль: MAX\n2. Кіргеннен кейін 2-беттегі функцияларды қолданыңыз\n3. 3-бетте файлдарды басқарыңыз\n4. 4-бетте ойынды қосып, басқарыңыз\n5. GitHub-қа шығару - барлық деректерді экспорттау\n\n📁 Қолдау көрсететін файлдар:\n• aimconfig.txt - Aimbot параметрлері\n• config.ini - Негізгі конфиг\n• graphics.ini - Графика параметрлері\n• settings.cfg - Сезімталдық\n• aimbot.conf - Aimbot конфигі\n• headshot.dat - Headshot параметрлері');
}

// GAME FUNCTIONS
function startGame() {
    var frame = document.getElementById('gameFrame'), status = document.getElementById('gameStatus'), btn = document.getElementById('gameStartBtn');
    frame.src = 'https://html5.gamemonetize.com/r7qw4d1h7szm28m6c25m2tcfw16acnfn/';
    gameRunning = true;
    status.className = 'game-status online';
    status.innerHTML = '✅ Free Fire MAX қосылды! 🎮';
    btn.textContent = '▶️ ҚОСУЛЫ';
    setProgress(100);
}
function stopGame() {
    var frame = document.getElementById('gameFrame'), status = document.getElementById('gameStatus'), btn = document.getElementById('gameStartBtn');
    frame.src = 'about:blank';
    gameRunning = false;
    status.className = 'game-status offline';
    status.innerHTML = '⛔ Ойын өшірулі';
    btn.textContent = '▶️ ҚОСУ';
    setProgress(0);
}
function fullscreenGame() {
    var container = document.getElementById('gameContainer');
    if (container.requestFullscreen) { container.requestFullscreen(); }
    else if (container.webkitRequestFullscreen) { container.webkitRequestFullscreen(); }
    else if (container.msRequestFullscreen) { container.msRequestFullscreen(); }
    else { alert('Толық экран режимі қолданылмайды'); }
}
function reloadGame() {
    if (!gameRunning) { alert('Ойын қосылмаған! Алдымен "ҚОСУ" батырмасын басыңыз.'); return; }
    var frame = document.getElementById('gameFrame'), currentSrc = frame.src;
    frame.src = 'about:blank';
    setTimeout(function() { frame.src = currentSrc; }, 300);
    document.getElementById('gameStatus').innerHTML = '🔄 Ойын жаңартылуда...';
    setTimeout(function() { document.getElementById('gameStatus').innerHTML = '✅ Free Fire MAX қосылды! 🎮'; }, 1000);
}

// GITHUB EXPORT
function exportToGitHub() {
    var data = { version: '5.0', date: new Date().toISOString(), files: uploadedFiles, configs: {}, gameStatus: gameRunning, activeFiles: 0 };
    document.querySelectorAll('#page3 .file-item input[type="checkbox"]').forEach(function(cb) { var id = cb.id.replace('chk-', ''); data.configs[id] = cb.checked; if (cb.checked) data.activeFiles++; });
    var jsonData = JSON.stringify(data, null, 2);
    var blob = new Blob([jsonData], {type: 'application/json'});
    var url = URL.createObjectURL(blob);
    var a = document.createElement('a');
    a.href = url;
    a.download = 'max_game_data_' + new Date().toISOString().slice(0,10) + '.json';
    document.body.appendChild(a); a.click(); document.body.removeChild(a); URL.revokeObjectURL(url);
    alert('✅ Деректер GitHub форматында шығарылды!\n📁 Файл: ' + a.download);
}
function exportAllData() {
    var report = '========================================\n';
    report += 'MAX GAME - ТОЛЫҚ ЕСЕП\n';
    report += '========================================\n\n';
    report += '📅 Дата: ' + new Date().toLocaleString() + '\n';
    report += '📌 Версия: v5.0\n';
    report += '🎮 Ойын күйі: ' + (gameRunning ? 'ҚОСУЛЫ' : 'ӨШІРУЛІ') + '\n\n';
    report += '📁 ЖҮКТЕЛГЕН ФАЙЛДАР:\n';
    report += '----------------------------------------\n';
    if (uploadedFiles.length === 0) { report += '   Файлдар жоқ\n'; }
    else { uploadedFiles.forEach(function(f, i) { report += '   ' + (i+1) + '. ' + f.name + ' (' + (f.size/1024).toFixed(1) + 'KB)\n'; report += '      Хэш: ' + f.hash + '\n'; report += '      Уақыт: ' + f.date + '\n'; }); }
    report += '\n⚙️ АҚТИВТІ КОНФИГТЕР:\n';
    report += '----------------------------------------\n';
    var hasConfig = false;
    document.querySelectorAll('#page3 .file-item input[type="checkbox"]').forEach(function(cb) { var id = cb.id.replace('chk-', ''); if (cb.checked) { report += '   ✅ ' + id + '\n'; hasConfig = true; } });
    if (!hasConfig) report += '   Конфигтер жоқ\n';
    report += '\n📊 ҚОРЫТЫНДЫ:\n';
    report += '----------------------------------------\n';
    report += '   Жүктелген файлдар: ' + uploadedFiles.length + '\n';
    report += '   Белсенді конфигтер: ' + document.querySelectorAll('#page3 .file-item input[type="checkbox"]:checked').length + '\n';
    report += '\n========================================\n';
    report += '🐙 GitHub форматында дайын\n';
    report += '========================================\n';
    var blob = new Blob([report], {type: 'text/plain'});
    var url = URL.createObjectURL(blob);
    var a = document.createElement('a');
    a.href = url;
    a.download = 'max_game_report_' + new Date().toISOString().slice(0,10) + '.txt';
    document.body.appendChild(a); a.click(); document.body.removeChild(a); URL.revokeObjectURL(url);
    alert('✅ Толық есеп шығарылды!\n📁 Файл: ' + a.download);
}
function exportHTML() {
    var htmlContent = document.documentElement.outerHTML;
    var blob = new Blob([htmlContent], {type: 'text/html'});
    var url = URL.createObjectURL(blob);
    var a = document.createElement('a');
    a.href = url;
    a.download = 'max_game_full.html';
    document.body.appendChild(a); a.click(); document.body.removeChild(a); URL.revokeObjectURL(url);
    alert('✅ HTML коды шығарылды!\n📁 Файл: max_game_full.html');
}

// INIT
document.querySelectorAll('#page2 .menu-btn').forEach(function(b) { b.classList.add('disabled'); });
updateFileCount(); updateActiveStatus(); updateUploadedList();

// LETTER RAIN
(function() {
    var wrap = document.getElementById('letterRain'), letters = ['M','A','X','G','A','M','E'], idx = 0;
    function spawnLetter() {
        var el = document.createElement('div');
        el.className = 'fall-letter';
        el.textContent = letters[idx % letters.length];
        idx++;
        el.style.left = (Math.random() * 92) + '%';
        el.style.animationDuration = (4 + Math.random() * 3) + 's';
        el.style.fontSize = (20 + Math.random() * 24) + 'px';
        wrap.appendChild(el);
        setTimeout(function(){ el.remove(); }, 7000);
    }
    setInterval(spawnLetter, 350);
    spawnLetter();
})();

// INTRO
var letM = document.getElementById('letM'), letA = document.getElementById('letA'), letX = document.getElementById('letX');
var smoke = document.getElementById('smoke'), introScreen = document.getElementById('introScreen');
setTimeout(function(){ letM.classList.add('dropped'); }, 300);
setTimeout(function(){ letA.classList.add('dropped'); }, 900);
setTimeout(function(){ letX.classList.add('dropped'); }, 1500);
setTimeout(function(){ smoke.classList.add('fadeOut'); }, 2200);
setTimeout(function(){ introScreen.classList.add('hidden'); document.getElementById('page1').classList.add('active'); }, 4700);
</script>
</body>
</html>
