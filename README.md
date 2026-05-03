<!DOCTYPE html>
<html lang="en"> 
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>EAGLE CODER: THE COMPLETE ADVENTURE</title>
    <style>
        body { margin: 0; overflow: hidden; background: #000; font-family: 'Courier New', monospace; touch-action: none; color: white; }
        #ui { position: absolute; top: 15px; left: 15px; background: rgba(0,0,0,0.85); color: #fff; padding: 15px; border: 3px solid #f1c40f; z-index: 100; border-radius: 12px; border-left: 15px solid #000; box-shadow: 0 0 20px #f1c40f; }
        .overlay { position: fixed; top: 0; left: 0; width: 100%; height: 100%; display: none; z-index: 3000; flex-direction: column; align-items: center; justify-content: center; text-align: center; padding: 30px; box-sizing: border-box; backdrop-filter: blur(10px); }
        #move-zone { position: absolute; bottom: 0; left: 0; width: 50%; height: 80%; z-index: 50; }
        #look-zone { position: absolute; bottom: 0; right: 0; width: 50%; height: 100%; z-index: 40; }
        .btn { padding: 20px 40px; background: #000; color: #fff; border: 4px solid #f1c40f; font-weight: bold; cursor: pointer; font-size: 22px; text-transform: uppercase; margin-top: 20px; box-shadow: 8px 8px 0px #000; border-radius: 10px; }
        
        #wake-up-alert { position: fixed; top: 30%; width: 100%; text-align: center; font-size: 80px; color: #e74c3c; font-weight: bold; text-shadow: 0 0 40px #ff0000; z-index: 6000; display: block; animation: flash 0.3s infinite; }
        #task-alert { position: fixed; top: 40%; width: 100%; text-align: center; font-size: 60px; color: #f1c40f; font-weight: bold; text-shadow: 0 0 20px #000; z-index: 7000; display: none; pointer-events: none; }

        @keyframes flash { 0% { opacity: 1; transform: scale(1); } 50% { opacity: 0.3; transform: scale(1.1); } 100% { opacity: 1; transform: scale(1); } }
        
        #match-scene { background: radial-gradient(circle, #1b5e20, #000); border: 15px double #fff; }
        #live-score { font-size: 80px; color: #fff; font-weight: bold; }
        .fan { width: 15px; height: 35px; display: inline-block; margin: 3px; animation: jump 0.4s infinite alternate; }
        .white { background: #fff; } .black { background: #111; }
        @keyframes jump { from { transform: translateY(0); } to { transform: translateY(-30px); } }
    </style>
</head>
<body>

<div id="ui">
    <h2 style="margin:0;">🦅 EAGLE CODER 🦅</h2>
    <h3 style="margin:5px 0;">🍬 CANDY: <span id="skor" style="color:#f1c40f;">0</span> / 6</h3>
</div>

<div id="wake-up-alert">WAKE UP!</div>
<div id="task-alert">REACH 5 CANDIES!</div>
<div id="move-zone"></div>
<div id="look-zone"></div>

<div id="cannibal-scene" class="overlay" style="background: radial-gradient(#1a3c1a, #000); color: #e74c3c;">
    <h1>🧛‍♂️ AMBUSHED!</h1>
    <h2>KIDNAPPED BY CANNIBALS!</h2>
    <button class="btn" style="border-color: #e74c3c;" onclick="sueThem()">⚖️ SUE THEM IN COURT</button>
</div>

<div id="court-room" class="overlay" style="background: #111;">
    <h1>⚖️ SUPREME COURT DUEL ⚖️</h1>
    <div id="chat-log" style="height:50%; width:90%; border:3px solid #f1c40f; background:#000; padding:15px; overflow-y:auto; text-align:left; color:#fff; font-size:16px;"></div>
    <button id="court-btn" class="btn" onclick="advanceTrial()">📢 SPEAK UP!</button>
</div>

<div id="house-interior" class="overlay" style="background: linear-gradient(rgba(44,62,80,0.95), #000);">
    <h1 style="font-size:80px;">🤵‍♂️</h1>
    <h2 style="color:#f1c40f;">HOUSE ENTERED!</h2>
    <button class="btn" onclick="getSugar()">🎁 COLLECT 🍬</button>
</div>

<div id="anne-room" class="overlay" style="background:#fff; color:#000;">
    <h1 style="font-size:60px;">👩‍🦱 MOM: WAKE UP!</h1>
    <p style="font-size:24px;">IT'S TIME FOR SCHOOL!</p>
    <button class="btn" style="background:#000; color:#fff;" onclick="goToSchool()">🏫 GO TO SCHOOL</button>
</div>

<div id="school-scene" class="overlay" style="background:#34495e;">
    <h1 style="font-size:50px;">🏫 ORAL EXAM TIME</h1>
    <p style="font-size:20px;">TEACHER: Explain the gravity!</p>
    <p style="color:#f1c40f;">YOU: IT'S BORING HERE!</p>
    <button class="btn" onclick="runAway()">🏃‍♂️ ESCAPE SCHOOL!</button>
</div>

<div id="mom-catch" class="overlay" style="background:#e74c3c;">
    <h1 style="font-size:60px;">👩‍🦱 CAUGHT AGAIN!</h1>
    <p style="font-size:20px;">MOM: NO MORE ESCAPING!</p>
    <button class="btn" onclick="sleepForPE()">😴 SLEEP FOR PE LESSON MATCH!</button>
</div>

<div id="go-to-match-screen" class="overlay" style="background:#2ecc71;">
    <h1 style="font-size:50px;">⚽ MATCH DAY!</h1>
    <button class="btn" style="background:#fff; color:#000;" onclick="startFinalMatch()">🏟️ GO TO PE LESSON MATCH!</button>
</div>

<div id="match-scene" class="overlay">
    <div id="fans-top"></div>
    <h1 style="color:#f1c40f;">🏆 PE LESSON FINAL 🏆</h1>
    <div id="live-score">🦅 BJK <span id="bjk-score">0</span> - 0 GS 🦁</div>
    <p style="font-size:20px; background:#fff; color:#000; padding:10px; border-radius:20px;">TIME: <span id="timer">60</span>s</p>
    <div id="fans-bottom"></div>
    <button id="end-btn" class="btn" style="display:none; background:#f1c40f;" onclick="location.reload()">🔥 LIFT CUP 🏆</button>
</div>

<script type="importmap"> { "imports": { "three": "https://unpkg.com/three@0.160.0/build/three.module.js" } } </script>
<script type="module">
    import * as THREE from 'three';
    let scene, camera, renderer, houses=[], cars=[], score=0, isPaused=false, isWatching=false;
    let yaw=0, pitch=0, moveDir=0, dIdx=0;

    const dLines = [
        "JUDGE: Silence!", "YOU: The cannibals kidnapped me!",
        "CANNIBAL: We were hungry!", "YOU: Justice for the Eagle!",
        "JUDGE: Release him to get candy!", "YOU: Thank you, your honor!",
        "SYSTEM: GO GET 5 CANDIES NOW!"
    ];

    // --- SES SİSTEMİ ---
    const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    function playSound(f, d, t='sawtooth', v=0.1) {
        const o = audioCtx.createOscillator(); const g = audioCtx.createGain();
        o.type = t; o.frequency.setValueAtTime(f, audioCtx.currentTime);
        g.gain.setValueAtTime(v, audioCtx.currentTime);
        g.gain.exponentialRampToValueAtTime(0.0001, audioCtx.currentTime + d);
        o.connect(g); g.connect(audioCtx.destination); o.start(); o.stop(audioCtx.currentTime + d);
    }

    // Özel Ses Fonksiyonları
    const candySound = () => { playSound(800, 0.2, 'sine'); setTimeout(()=>playSound(1200, 0.1, 'sine'), 50); };
    const jumpSound = () => playSound(150, 0.3, 'triangle', 0.05);
    const cannibalLaugh = () => { playSound(100, 0.8, 'sawtooth', 0.2); playSound(80, 0.8, 'sawtooth', 0.2); };
    const judgeGavel = () => playSound(150, 0.15, 'square', 0.3);

    setTimeout(() => { document.getElementById('wake-up-alert').style.display = 'none'; }, 2000);

    init(); animate();

    function init() {
        scene = new THREE.Scene(); scene.background = new THREE.Color(0x87ceeb);
        camera = new THREE.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 5000);
        renderer = new THREE.WebGLRenderer({ antialias: true }); renderer.setSize(window.innerWidth, window.innerHeight);
        document.body.appendChild(renderer.domElement);
        
        scene.add(new THREE.DirectionalLight(0xffffff, 2.0));
        scene.add(new THREE.AmbientLight(0xffffff, 1.0));

        const road = new THREE.Mesh(new THREE.PlaneGeometry(80, 20000), new THREE.MeshStandardMaterial({color: 0x222}));
        road.rotation.x = -Math.PI/2; scene.add(road);

        const sideMat = new THREE.MeshStandardMaterial({color: 0xbdc3c7});
        for(let i=0; i<40; i++) {
            const swL = new THREE.Mesh(new THREE.BoxGeometry(35, 1.5, 500), sideMat);
            swL.position.set(-58, 0.75, -i*500); scene.add(swL);
            const swR = new THREE.Mesh(new THREE.BoxGeometry(35, 1.5, 500), sideMat);
            swR.position.set(58, 0.75, -i*500); scene.add(swR);
        }
        
        for(let i=0; i<60; i++) {
            const h = createUltraHouse(i%5==0); h.position.set(i%2==0?-110:110, 0, -i*250); h.userData={hasCandy:true}; scene.add(h); houses.push(h);
            const c = createUltraCar(i%2==0); c.position.set(i%2==0?-28:28, 0, -i*450); scene.add(c); cars.push(c);
        }

        let lx, ly;
        document.getElementById('look-zone').onpointerdown=(e)=>{lx=e.clientX; ly=e.clientY;};
        document.getElementById('look-zone').onpointermove=(e)=>{if(e.buttons>0){yaw-=(e.clientX-lx)*0.008; pitch-=(e.clientY-ly)*0.008; lx=e.clientX; ly=e.clientY;}};
        document.getElementById('move-zone').onpointerdown=()=>{moveDir=1.3; jumpSound();}; // Zıplama sesi eklendi
        document.getElementById('move-zone').onpointerup=()=>moveDir=0;
    }

    function createUltraHouse(isS) {
        const g = new THREE.Group();
        const body = new THREE.Mesh(new THREE.BoxGeometry(55,85,55), new THREE.MeshStandardMaterial({color: isS?0xf1c40f:0xffffff}));
        body.position.y=42.5;
        const roof = new THREE.Mesh(new THREE.ConeGeometry(50, 40, 4), new THREE.MeshStandardMaterial({color:0x2c3e50}));
        roof.position.y=105; roof.rotation.y = Math.PI/4;
        g.add(body, roof); return g;
    }

    function createUltraCar(isB) {
        const g = new THREE.Group();
        const b = new THREE.Mesh(new THREE.BoxGeometry(20,12,35), new THREE.MeshStandardMaterial({color: isB?0x111:0xffffff}));
        b.position.y=6; g.add(b); return g;
    }

    window.getSugar = () => {
        candySound(); // Şeker toplama sesi eklendi
        score++; document.getElementById('skor').innerText = score;
        document.getElementById('house-interior').style.display='none'; isPaused=false;
        if(score === 2) { 
            isPaused = true; 
            cannibalLaugh(); // Yamyam gülüşü eklendi
            document.getElementById('cannibal-scene').style.display = 'flex'; 
        }
        if(score === 5) { isWatching=true; document.getElementById('anne-room').style.display='flex'; }
    };

    window.sueThem = () => { 
        judgeGavel(); // Mahkemeye giriş sesi eklendi
        document.getElementById('cannibal-scene').style.display = 'none'; 
        document.getElementById('court-room').style.display = 'flex'; 
    };

    window.advanceTrial = () => {
        judgeGavel(); // Her konuşmada tokmak sesi
        const l=document.getElementById('chat-log');
        if(dIdx < dLines.length){ l.innerHTML += `<div>> ${dLines[dIdx]}</div>`; dIdx++; l.scrollTop=l.scrollHeight; }
        else { 
            document.getElementById('court-room').style.display='none';
            document.getElementById('task-alert').style.display = 'block';
            setTimeout(() => { document.getElementById('task-alert').style.display = 'none'; isPaused=false; }, 2000);
        }
    };

    window.goToSchool = () => { document.getElementById('anne-room').style.display='none'; document.getElementById('school-scene').style.display='flex'; };
    window.runAway = () => { document.getElementById('school-scene').style.display='none'; document.getElementById('mom-catch').style.display='flex'; };
    window.sleepForPE = () => { document.getElementById('mom-catch').style.display='none'; document.getElementById('go-to-match-screen').style.display='flex'; };
    window.startFinalMatch = () => { document.getElementById('go-to-match-screen').style.display='none'; document.getElementById('match-scene').style.display='flex'; setupMatch(); };

    function setupMatch() {
        const fT = document.getElementById('fans-top'); const fB = document.getElementById('fans-bottom');
        fT.innerHTML = ""; fB.innerHTML = "";
        for(let i=0; i<80; i++) { fT.innerHTML+=`<div class="fan ${i%2==0?'white':'black'}"></div>`; fB.innerHTML+=`<div class="fan ${i%2==0?'black':'white'}"></div>`; }
        let bjkGoals = 0; let timeLeft = 60;
        const timerInt = setInterval(() => {
            timeLeft--; document.getElementById('timer').innerText = timeLeft;
            if(timeLeft % 20 === 0 && timeLeft > 0) { bjkGoals++; document.getElementById('bjk-score').innerText = bjkGoals; playSound(600, 0.5, 'sine', 0.2); }
            if(timeLeft <= 0) { clearInterval(timerInt); document.getElementById('end-btn').style.display='block'; }
        }, 1000);
    }

    function animate() {
        requestAnimationFrame(animate);
        if(!isPaused) {
            camera.rotation.order="YXZ"; camera.rotation.y=yaw; camera.rotation.x=pitch;
            if(!isWatching) {
                const nextPos = camera.position.clone().add(new THREE.Vector3(0,0,-moveDir).applyQuaternion(camera.quaternion));
                let canMove = true;
                houses.forEach(h => {
                    const d = nextPos.distanceTo(h.position);
                    if(d < 75) { if(d < 65 && h.userData.hasCandy){h.userData.hasCandy=false; isPaused=true; document.getElementById('house-interior').style.display='flex';} else if(d < 50){canMove=false;} }
                });
                cars.forEach(c => {
                    c.position.z += 5; if(c.position.z > 200) c.position.z = -7000;
                    if(nextPos.distanceTo(c.position) < 35) canMove = false;
                });
                if(canMove) camera.position.copy(nextPos);
                camera.position.y=12;
            }
        }
        renderer.render(scene, camera);
    }
</script>
</body>
</html>


