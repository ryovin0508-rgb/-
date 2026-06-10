<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ASSET-OS // ORBITAL ORCHESTRATOR [TRUE LUNAR REVOLUTION]</title>
    <style>
        :root {
            --bg: #010306;
            --panel: #05080c;
            --border: #131d2f;
            --text: #c9d1d9;
            --neon-blue: #00f0ff;
            --neon-green: #39ff14;
            --neon-yellow: #fffb00;
            --neon-red: #ff0055;
            --neon-purple: #bd00ff;
            --neon-orange: #ff7300;
            --muted: #485c7d;
        }
        body {
            font-family: 'Courier New', Courier, monospace;
            background-color: var(--bg);
            color: var(--text);
            margin: 0;
            padding: 10px;
            user-select: none;
        }
        header {
            border-bottom: 2px solid var(--border);
            padding-bottom: 8px;
            margin-bottom: 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        h1 { margin: 0; font-size: 16px; color: var(--neon-blue); text-shadow: 0 0 8px var(--neon-blue); }
        .layout { display: grid; grid-template-columns: 1fr 460px; gap: 10px; }
        
        /* Kinetic Orbit Stage */
        .stage {
            background-color: var(--panel);
            border: 1px solid var(--border);
            border-radius: 6px;
            height: 820px;
            position: relative;
            overflow: hidden;
            box-shadow: inset 0 0 40px rgba(0,0,0,0.9);
        }
        
        /* The Sun */
        .sun {
            position: absolute;
            top: 50%; left: 50%;
            width: 40px; height: 40px;
            margin-left: -20px; margin-top: -20px;
            background: radial-gradient(circle, #ffffff 0%, var(--neon-orange) 60%, transparent 100%);
            border-radius: 50%;
            z-index: 2;
            box-shadow: 0 0 30px var(--neon-orange), 0 0 50px rgba(255,115,0,0.5);
        }
        .sun-label { position: absolute; top: -16px; left: -4px; color: var(--neon-orange); font-size: 9px; font-weight: bold; }

        /* Solar Orbit Lines */
        .orbit-line {
            position: absolute; top: 50%; left: 50%;
            border: 1px dashed rgba(21, 31, 51, 0.25);
            border-radius: 50%;
            transform: translate(-50%, -50%);
            pointer-events: none;
            z-index: 1;
        }
        
        /* Earth Local Orbit Line (月周回軌道) */
        .lunar-orbit-line {
            position: absolute;
            border: 1px dotted rgba(0, 240, 255, 0.2);
            border-radius: 50%;
            pointer-events: none;
            z-index: 1;
            transform: translate(-50%, -50%);
            width: 50px; height: 50px; /* 地球を中心とする半径25pxの軌道 */
        }
        
        /* --- PHYSICAL PLANET OBJECTS --- */
        .planet-sphere {
            position: absolute;
            border-radius: 50%;
            z-index: 3;
            transform: translate(-50%, -50%);
            pointer-events: none;
            box-shadow: 0 0 10px currentColor;
        }
        
        /* --- OS CONTROL PANELS --- */
        .node {
            position: absolute;
            width: 125px;
            background: rgba(3, 5, 8, 0.85);
            border: 1px solid var(--border);
            border-radius: 3px;
            padding: 3px 5px;
            font-size: 8px;
            z-index: 10;
            box-shadow: 0 0 8px rgba(0,0,0,0.8);
            transition: border-color 0.2s;
        }
        .node-title { font-weight: bold; font-size: 9px; margin-bottom: 2px; padding-bottom: 1px; border-bottom: 1px dashed #1f2d47; white-space: nowrap;}
        
        /* Speculative UI Animation */
        .status-speculative { 
            background: #20012b !important; color: var(--neon-purple) !important; 
            border: 1px solid var(--neon-purple); box-shadow: 0 0 6px var(--neon-purple);
            animation: pulseSpec 0.6s infinite alternate;
        }
        .status-idle { background: #111; color: #555; }
        .status-active { background: #08210e; color: var(--neon-green); box-shadow: 0 0 6px var(--neon-green); }
        .asset-status { font-size: 7px; padding: 1px 2px; border-radius: 2px; font-weight: bold; }

        @keyframes pulseSpec { 0% { opacity: 0.5; } 100% { opacity: 1; } }

        svg.net-lines { position: absolute; top: 0; left: 0; width: 100%; height: 100%; z-index: 1; pointer-events: none; }
        
        /* Sidebar Elements */
        .sidebar { display: flex; flex-direction: column; gap: 8px; height: 820px; overflow-y: auto; }
        .panel { background-color: var(--panel); border: 1px solid var(--border); border-radius: 4px; padding: 8px; }
        h2 { font-size: 10px; margin-top: 0; color: var(--neon-blue); letter-spacing: 0.5px; text-transform: uppercase; border-bottom: 1px solid var(--border); padding-bottom: 2px; }
        
        .log-stream {
            background: #000; border: 1px solid #0d1f12; height: 290px; 
            overflow-y: auto; font-family: monospace; font-size: 9px; padding: 4px; color: var(--neon-green);
        }
        
        .cmd-box { background: #030508; border: 1px solid var(--border); padding: 6px; border-radius: 2px; }
        .btn-spec {
            width: 100%; background: #1e0330; border: 1px solid var(--neon-purple); color: var(--neon-purple);
            padding: 6px; cursor: pointer; font-family: monospace; font-size: 10px; font-weight: bold;
            text-shadow: 0 0 2px var(--neon-purple); margin-top: 4px;
        }
        .btn-spec:hover { background: var(--neon-purple); color: #000; box-shadow: 0 0 8px var(--neon-purple); }

        .moving-packet {
            position: absolute; width: 5px; height: 5px; border-radius: 50%;
            background: #fff; z-index: 5; transition: all 0.5s linear;
        }

        .sync-trigger-panel { position: absolute; bottom: 8px; left: 8px; right: 8px; z-index: 20; }
        .btn-global-sync {
            width: 100%; background: #021a30; border: 1px solid var(--neon-blue); color: var(--neon-blue); padding: 8px;
            font-weight: bold; border-radius: 3px; cursor: pointer; font-size: 10px; font-family: 'Courier New', monospace;
        }
        .btn-global-sync:hover { background: var(--neon-blue); color: #000; box-shadow: 0 0 12px var(--neon-blue); }

        .topo-indicator { font-size: 9px; font-family: monospace; line-height: 1.3; max-height: 180px; overflow-y: auto; }
    </style>
</head>
<body>

<header>
    <h1>ASSET-OS // CELESTIAL DISTRIBUTED GRAVITY ENGINE [TRUE EARTH-MOON SYSTEM]</h1>
    <div style="font-size: 9px; color: var(--neon-blue);">REVOLUTION VECTOR SYNC: ACTIVE</div>
</header>

<div class="layout">
    <div class="stage" id="space-stage">
        <div class="sun"><div class="sun-label">SOL</div></div>
        
        <div class="orbit-line" style="width: 80px; height: 80px;"></div>   <div class="orbit-line" style="width: 140px; height: 140px;"></div> <div class="orbit-line" style="width: 220px; height: 220px;"></div> <div class="orbit-line" style="width: 300px; height: 300px;"></div> <div class="orbit-line" style="width: 370px; height: 370px;"></div> <div class="orbit-line" style="width: 450px; height: 450px;"></div> <div class="orbit-line" style="width: 540px; height: 540px;"></div> <div class="orbit-line" style="width: 630px; height: 630px;"></div> <div class="orbit-line" style="width: 720px; height: 720px;"></div> <div class="lunar-orbit-line" id="lunar-orbit"></div>

        <svg class="net-lines" id="svg-network"></svg>
        
        <div class="planet-sphere" id="sph-MERCURY" style="width:6px; height:6px; background:#8a8a8a; color:#8a8a8a;"></div>
        <div class="planet-sphere" id="sph-VENUS" style="width:10px; height:10px; background:#e3bb76; color:#e3bb76;"></div>
        <div class="planet-sphere" id="sph-TERRA" style="width:12px; height:12px; background:#00f0ff; color:#00f0ff; box-shadow:0 0 12px #00f0ff;"></div>
        <div class="planet-sphere" id="sph-LUNA" style="width:4px; height:4px; background:#fffb00; color:#fffb00; box-shadow:0 0 6px #fffb00;"></div>
        <div class="planet-sphere" id="sph-MARS" style="width:9px; height:9px; background:#ff5500; color:#ff5500;"></div>
        <div class="planet-sphere" id="sph-CERES" style="width:5px; height:5px; background:#ff0055; color:#ff0055;"></div>
        <div class="planet-sphere" id="sph-JUPITER" style="width:22px; height:22px; background:#bd00ff; color:#bd00ff; box-shadow:0 0 15px #bd00ff;"></div>
        <div class="planet-sphere" id="sph-SATURN" style="width:18px; height:18px; background:#dfd1a1; color:#dfd1a1; border: 2px solid rgba(223,209,161,0.5);"></div>
        <div class="planet-sphere" id="sph-URANUS" style="width:14px; height:14px; background:#aae2e6; color:#aae2e6;"></div>
        <div class="planet-sphere" id="sph-NEPTUNE" style="width:14px; height:14px; background:#4b70dd; color:#4b70dd;"></div>

        <div class="node" id="node-MERCURY"><div class="node-title">水星 MERCURY</div><div id="v-MERCURY">VC:0</div><div>⛏️ Probe: <span class="asset-status status-idle" id="ast-MERCURY">IDLE</span></div></div>
        <div class="node" id="node-VENUS"><div class="node-title">金星 VENUS</div><div id="v-VENUS">VC:0</div><div>🌋 Lander: <span class="asset-status status-idle" id="ast-VENUS">IDLE</span></div></div>
        <div class="node" id="node-TERRA"><div class="node-title">地球 TERRA</div><div id="v-TERRA">VC:0</div><div>🛰️ Control: <span class="asset-status status-idle" id="ast-TERRA">IDLE</span></div></div>
        <div class="node" id="node-LUNA"><div class="node-title">月 LUNA (衛星)</div><div id="v-LUNA">VC:0</div><div>🚜 Rover: <span class="asset-status status-idle" id="ast-LUNA">IDLE</span></div></div>
        <div class="node" id="node-MARS"><div class="node-title">火星 MARS</div><div id="v-MARS">VC:0</div><div>🏎️ Rover-01: <span class="asset-status status-idle" id="ast-MARS">IDLE</span></div></div>
        <div class="node" id="node-CERES"><div class="node-title">ケレス CERES</div><div id="v-CERES">VC:0</div><div>⛏️ Extractor:<span class="asset-status status-idle" id="ast-CERES">IDLE</span></div></div>
        <div class="node" id="node-JUPITER"><div class="node-title">木星 JUPITER</div><div id="v-JUPITER">VC:0</div><div>⚡ GasStation:<span class="asset-status status-idle" id="ast-JUPITER">IDLE</span></div></div>
        <div class="node" id="node-SATURN"><div class="node-title">土星 SATURN</div><div id="v-SATURN">VC:0</div><div>🪐 RingDrone: <span class="asset-status status-idle" id="ast-SATURN">IDLE</span></div></div>
        <div class="node" id="node-URANUS"><div class="node-title">天王星 URANUS</div><div id="v-URANUS">VC:0</div><div>❄️ CryoProbe: <span class="asset-status status-idle" id="ast-URANUS">IDLE</span></div></div>
        <div class="node" id="node-NEPTUNE"><div class="node-title">海王星 NEPTUNE</div><div id="v-NEPTUNE">VC:0</div><div>🌊 DarkVortex: <span class="asset-status status-idle" id="ast-NEPTUNE">IDLE</span></div></div>

        <div class="sync-trigger-panel">
            <button class="btn-global-sync" onclick="triggerBundleRouting()">⚡ [DTN-MESH-FLUSH] 太陽を迂回する全惑星間マルチホップ・バンドルルーティングを駆動</button>
        </div>
    </div>

    <div class="sidebar">
        <div class="panel">
            <h2>全天体アセット投機インジェクター (SOLAR-WIDE SPECULATIVE RUN)</h2>
            <div class="cmd-box">
                <label style="font-size:9px; color:var(--neon-purple);">指令対象を選択（地球から電波射出）:</label>
                <select id="spec-target" style="background:#090d16; border:1px solid var(--border); color:#fff; width:100%; padding:3px; font-family:monospace; margin-bottom:4px; font-size:10px;">
                    <option value="MERCURY">MERCURY (水星探査機)</option>
                    <option value="VENUS">VENUS (金星高耐熱ランダー)</option>
                    <option value="LUNA">LUNA (月面ベースデポ ※地球の衛星)</option>
                    <option value="MARS">MARS (火星ランドローバー)</option>
                    <option value="CERES">CERES (小惑星帯マイニングドリル)</option>
                    <option value="JUPITER">JUPITER (木星軌道燃料デポ)</option>
                    <option value="SATURN">SATURN (土星輪状ドローン艦隊)</option>
                    <option value="URANUS">URANUS (天王星深気圏プローブ)</option>
                    <option value="NEPTUNE">NEPTUNE (海王星極寒センサー)</option>
                </select>
                <button class="btn-spec" onclick="injectSpeculativeCommand()">💥 投機的実行(SPECULATIVE RUN)をブロードキャスト</button>
            </div>
        </div>

        <div class="panel">
            <h2>対地球・太陽遮蔽シグナル (PLANETARY OCCLUSION MONITOR)</h2>
            <div class="topo-indicator" id="topo-indicator"></div>
        </div>

        <div class="panel">
            <h2>分散エンジン・テレメトリログ (CORE METRICS)</h2>
            <div class="log-stream" id="log-stream"></div>
        </div>
    </div>
</div>

<script>
    const stage = document.getElementById('space-stage');
    // 処理ループ用のノードリスト
    const nodes = ['MERCURY', 'VENUS', 'TERRA', 'LUNA', 'MARS', 'CERES', 'JUPITER', 'SATURN', 'URANUS', 'NEPTUNE'];
    
    // 軌道パラメータ（LUNAは地球からの相対半径と速度に変更）
    let orbitState = {
        MERCURY: { r: 40,  a: 1.0, speed: 0.015 },
        VENUS:   { r: 70,  a: 2.5, speed: 0.009 },
        TERRA:   { r: 110, a: 0.0, speed: 0.006 },
        LUNA:    { r: 25,  a: 0.0, speed: 0.070 }, // 地球を中心とする半径25px、超高速公転
        MARS:    { r: 150, a: 3.1, speed: 0.004 },
        CERES:   { r: 185, a: 0.5, speed: 0.003 },
        JUPITER: { r: 225, a: 5.0, speed: 0.0018 },
        SATURN:  { r: 270, a: 1.8, speed: 0.0012 },
        URANUS:  { r: 315, a: 3.5, speed: 0.0008 },
        NEPTUNE: { r: 360, a: 5.8, speed: 0.0005 }
    };

    let ledger = {};
    nodes.forEach(n => {
        ledger[n] = {
            vclock: { MERCURY:0, VENUS:0, TERRA:0, LUNA:0, MARS:0, CERES:0, JUPITER:0, SATURN:0, URANUS:0, NEPTUNE:0 },
            status: 'IDLE', isSpeculative: false
        };
    });

    let currentCoords = {};

    function writeLog(msg, color="var(--neon-green)") {
        const stream = document.getElementById("log-stream");
        stream.innerHTML += `> <span style="color:${color}">${msg}</span><br/>`;
        stream.scrollTop = stream.scrollHeight;
    }

    // 二重公転系物理シミュレータ
    function updateSolarSystemPhysics() {
        const centerX = stage.clientWidth / 2;
        const centerY = stage.clientHeight / 2;

        // 1. まず太陽周回天体（地球含む）の座標を計算
        nodes.forEach(n => {
            if (n === 'LUNA') return; // 月は後で計算

            let state = orbitState[n];
            state.a += state.speed;
            
            let px = centerX + Math.cos(state.a) * state.r;
            let py = centerY + Math.sin(state.a) * state.r;
            currentCoords[n] = { x: px, y: py };

            // 物理球体の同期
            let sphEl = document.getElementById(`sph-${n}`);
            if (sphEl) { sphEl.style.left = px + 'px'; sphEl.style.top = py + 'px'; }

            // UI制御パネルの同期
            let nodeEl = document.getElementById(`node-${n}`);
            if (nodeEl) { 
                nodeEl.style.left = (px + 12) + 'px'; 
                nodeEl.style.top = (py - 28) + 'px'; 
            }
        });

        // 2. 地球の現在座標をベースに「月（LUNA）」の親子軌道をマッピング
        const pTerra = currentCoords['TERRA'];
        if (pTerra) {
            let lState = orbitState['LUNA'];
            lState.a += lState.speed; // 月の地球に対する公転

            let lx = pTerra.x + Math.cos(lState.a) * lState.r;
            let ly = pTerra.y + Math.sin(lState.a) * lState.r;
            currentCoords['LUNA'] = { x: lx, y: ly };

            // 地球ローカルの軌道線リングも地球に追従移動
            let oLine = document.getElementById('lunar-orbit');
            if (oLine) { oLine.style.left = pTerra.x + 'px'; oLine.style.top = pTerra.y + 'px'; }

            // 月の球体同期
            let sphLuna = document.getElementById('sph-LUNA');
            if (sphLuna) { sphLuna.style.left = lx + 'px'; sphLuna.style.top = ly + 'px'; }

            // 月のUIパネル同期（地球パネルと被らないように配置を最適化）
            let nodeLuna = document.getElementById('node-LUNA');
            if (nodeLuna) {
                nodeLuna.style.left = (lx + 10) + 'px';
                nodeLuna.style.top = (ly + 10) + 'px';
            }
        }

        // 3. 太陽遮蔽(Eclipse)マトリクス判定
        let topoHtml = "";
        nodes.forEach(n => {
            if (n === 'TERRA') return;
            const pNode = currentCoords[n];
            let isMuted = checkEclipse(pTerra.x, pTerra.y, pNode.x, pNode.y, centerX, centerY, 16);
            
            let nodeEl = document.getElementById(`node-${n}`);
            if (nodeEl) {
                if (isMuted) {
                    nodeEl.style.borderColor = "var(--neon-red)";
                    topoHtml += `<div style="color:var(--neon-red)">● TERRA ✖ ${n} (太陽遮蔽: 物理断線)</div>`;
                } else {
                    nodeEl.style.borderColor = "var(--border)";
                    topoHtml += `<div style="color:var(--neon-blue)">➔ TERRA ⇄ ${n} (視線クリア: オンライン)</div>`;
                }
            }
        });
        document.getElementById('topo-indicator').innerHTML = topoHtml;

        drawNetworkLines(centerX, centerY);
        requestAnimationFrame(updateSolarSystemPhysics);
    }

    function checkEclipse(x1, y1, x2, y2, cx, cy, r) {
        let A = x2 - x1; let B = y2 - y1;
        let C = cx - x1; let D = cy - y1;
        let dot = C * A + D * B;
        let len_sq = A * A + B * B;
        let param = len_sq !== 0 ? dot / len_sq : -1;

        let xx, yy;
        if (param < 0) { xx = x1; yy = y1; }
        else if (param > 1) { xx = x2; yy = y2; }
        else { xx = x1 + param * A; yy = y1 + param * B; }

        let dx = cx - xx; let dy = cy - yy;
        if (Math.sqrt(dx * dx + dy * dy) < r) {
            if (Math.sqrt((cx-x1)*(cx-x1) + (cy-y1)*(cy-y1)) < Math.sqrt((x2-x1)*(x2-x1) + (y2-y1)*(y2-y1))) return true;
        }
        return false;
    }

    function drawNetworkLines(cx, cy) {
        const svg = document.getElementById("svg-network"); svg.innerHTML = "";
        const pTerra = currentCoords['TERRA'];
        if (!pTerra) return;

        nodes.forEach(n => {
            if (n === 'TERRA') return;
            const pNode = currentCoords[n];
            let isMuted = checkEclipse(pTerra.x, pTerra.y, pNode.x, pNode.y, cx, cy, 16);

            const line = document.createElementNS("http://www.w3.org/2000/svg", "line");
            line.setAttribute("x1", pTerra.x); line.setAttribute("y1", pTerra.y);
            line.setAttribute("x2", pNode.x); line.setAttribute("y2", pNode.y);
            line.setAttribute("stroke", isMuted ? "rgba(255, 0, 85, 0.25)" : "rgba(0, 240, 255, 0.12)");
            if (isMuted) line.setAttribute("stroke-dasharray", "2,2");
            svg.appendChild(line);
        });
    }

    function injectSpeculativeCommand() {
        const targetNode = document.getElementById("spec-target").value;
        
        ledger['TERRA'].vclock['TERRA'] += 1;
        ledger[targetNode].isSpeculative = true;
        
        writeLog(`[地球命令] ➔ ${targetNode}へパケット射出。`, "var(--neon-blue)");
        writeLog(`[投機実行] 💥 ${targetNode}アセット、予測アルゴリズムによりフライング起動。`, "var(--neon-purple)");

        let astEl = document.getElementById(`ast-${targetNode}`);
        if (astEl) {
            astEl.innerText = "SPECULATIVE";
            astEl.className = "asset-status status-speculative";
        }

        triggerPacket('TERRA', targetNode);
    }

    function triggerPacket(from, to) {
        const p = document.createElement('div');
        p.className = 'moving-packet';
        p.style.left = currentCoords[from].x + 'px'; p.style.top = currentCoords[from].y + 'px';
        stage.appendChild(p);

        let elapsed = 0; let duration = 40;
        let flight = setInterval(() => {
            elapsed++;
            let cStart = currentCoords[from]; let cEnd = currentCoords[to];
            if(!cStart || !cEnd) { clearInterval(flight); p.remove(); return; }

            let ratio = elapsed / duration;
            p.style.left = (cStart.x + (cEnd.x - cStart.x) * ratio) + 'px';
            p.style.top = (cStart.y + (cEnd.y - cStart.y) * ratio) + 'px';

            if (elapsed >= duration) {
                clearInterval(flight); p.remove();
                const cx = stage.clientWidth / 2; const cy = stage.clientHeight / 2;
                if (checkEclipse(currentCoords[from].x, currentCoords[from].y, currentCoords[to].x, currentCoords[to].y, cx, cy, 16)) {
                    writeLog(`[通信遮断] ✖ 直接電波が太陽に接触。${to}へのパケットは消失しました。`, "var(--neon-red)");
                } else {
                    writeLog(`[パケット着線] 📡 ${to}へ正常到達。因果関係を固定。`, "var(--neon-blue)");
                    resolveAssetStatus(to);
                }
            }
        }, 25);
    }

    function resolveAssetStatus(node) {
        ledger[node].vclock['TERRA'] = ledger['TERRA'].vclock['TERRA'];
        if (ledger[node].isSpeculative) {
            writeLog(`[同期完了] 🟩 ${node}の投機的実行結果がマスターと合致。正式に【ACTIVE】へ移行。`, "var(--neon-green)");
            ledger[node].isSpeculative = false; ledger[node].status = 'ACTIVE';
            let astEl = document.getElementById(`ast-${node}`);
            if(astEl) { astEl.innerText = "ACTIVE"; astEl.className = "asset-status status-active"; }
        }
        updateVClockUI();
    }

    function triggerBundleRouting() {
        writeLog("🛰️ [DTN BUNDLE FLASH] 太陽の裏側へ向け、全天体メッシュルーティングを開始...", "var(--neon-purple)");
        const cx = stage.clientWidth / 2; const cy = stage.clientHeight / 2;

        for (let src of nodes) {
            for (let dest of nodes) {
                if (src === dest) continue;
                let blocked = checkEclipse(currentCoords[src].x, currentCoords[src].y, currentCoords[dest].x, currentCoords[dest].y, cx, cy, 16);
                
                if (!blocked && ledger[src].vclock['TERRA'] > ledger[dest].vclock['TERRA']) {
                    writeLog(`[ホップ転送] ${src} が中継局となり、${dest} へデータをリレーします。`);
                    triggerPacket(src, dest);
                }
            }
        }
    }

    function updateVClockUI() {
        nodes.forEach(n => {
            let el = document.getElementById(`v-${n}`);
            if (el) el.innerText = `VC_T:${ledger[n].vclock['TERRA']}`;
        });
    }

    window.onload = function() {
        updateSolarSystemPhysics();
        writeLog("ASSET-OS SYSTEM OK: 真の地球・月親子軌道システムへの再マッピングが完了しました。", "var(--neon-blue)");
    };
</script>

</body>
</html>
