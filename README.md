<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>RPG Gua Gelap - Dikejar Monster</title>
    
    <script src="https://aframe.io/releases/1.4.2/aframe.min.js"></script>
    <script src="https://unpkg.com/aframe-environment-component@1.3.3/dist/aframe-environment-component.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/nipplejs/0.10.1/nipplejs.min.js"></script>

    <style>
        body { margin: 0; overflow: hidden; background-color: #000; font-family: 'Courier New', Courier, monospace; user-select: none; }
        #ui-layer { position: absolute; top: 0; left: 0; width: 100vw; height: 100vh; pointer-events: none; z-index: 10; }
        
        .screen { position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.9); 
                  display: flex; flex-direction: column; align-items: center; justify-content: center; pointer-events: auto; z-index: 20; color: white; text-align: center; }
        .hidden { display: none !important; }
        
        #hud { width: 100%; height: 100%; display: none; position: relative; }
        
        #stats { position: absolute; top: 15px; left: 15px; text-align: left; color: #00ffcc; text-shadow: 0 0 5px #00ffcc; font-size: 1.2rem; font-weight: bold;}
        
        #crosshair { position: absolute; top: 50%; left: 50%; width: 10px; height: 10px; background: white;
                     margin: -5px 0 0 -5px; border-radius: 50%; opacity: 0.5; }
        
        #joystick-zone { position: absolute; bottom: 40px; left: 40px; width: 120px; height: 120px; pointer-events: auto; }
        
        #interact-btn { position: absolute; bottom: 40px; right: 40px; width: 80px; height: 80px; 
                        background: rgba(0, 255, 204, 0.3); border-radius: 50%; border: 2px solid #00ffcc; pointer-events: auto; 
                        color: white; font-size: 12px; display: flex; align-items: center; justify-content: center; font-weight: bold;}
        
        #jumpscare { position: absolute; top:0; left:0; width: 100%; height: 100%; background: rgba(255,0,0,0.3); opacity: 0; pointer-events: none; transition: opacity 0.2s;}

        button { padding: 15px 30px; font-size: 1.2rem; background: #555; border: 2px solid #fff; color: white; cursor: pointer; border-radius: 5px; margin-top: 20px;}
        button:hover { background: #777; }
    </style>
</head>
<body>

    <div id="ui-layer">
        <div id="jumpscare"></div>

        <div id="start-screen" class="screen">
            <h1 style="color: #ff3333; text-shadow: 0 0 10px red;">GUA KRISTAL BERDARAH</h1>
            <p>Misi: Kumpulkan 3 Kristal Bercahaya.</p>
            <p>Awas! Ada sesuatu yang merangkak di kegelapan...</p>
            <p><small>(Izinkan akses Sensor Gerak jika diminta browser)</small></p>
            <button onclick="startGame()">MULAI EKSPLORASI</button>
        </div>

        <div id="game-over-screen" class="screen hidden">
            <h1 style="color: red;">KAMU TERTANGKAP!</h1>
            <p>Monster itu mencabik-cabikmu di kegelapan.</p>
            <button onclick="location.reload()">COBA LAGI</button>
        </div>

        <div id="win-screen" class="screen hidden">
            <h1 style="color: #00ffcc;">SELAMAT!</h1>
            <p>Kamu berhasil mengumpulkan semua kristal dan kabur!</p>
            <button onclick="location.reload()">MAIN LAGI</button>
        </div>

        <div id="hud">
            <div id="stats">
                Kristal: <span id="crystal-count">0</span> / 3
            </div>
            <div id="crosshair"></div>
            <div id="joystick-zone"></div>
            <div id="interact-btn">AMBIL</div>
        </div>
    </div>

    <a-scene loading-screen="enabled: false" renderer="antialias: true" fog="type: exponential; color: #000000; density: 0.15">
        
        <a-entity environment="preset: yavapai; skyType: color; skyColor: #000; groundColor: #111; lighting: none; dressingAmount: 50"></a-entity>

        <a-entity id="player" position="0 0 0">
            <a-entity id="camera" camera fov="80" look-controls position="0 1.6 0">
                <a-entity light="type: spot; angle: 45; intensity: 1.5; distance: 20; decay: 2; color: #fff" position="0 0 0" rotation="0 0 0"></a-entity>
                <a-entity id="raycaster" raycaster="objects: .interactable; far: 3" position="0 0 0" rotation="90 0 0"></a-entity>
            </a-entity>
        </a-entity>

        <a-entity id="monster" position="0 0 -15" visible="false">
            <a-cylinder radius="0.35" height="1.2" color="#c2aa91" rotation="-70 0 0" position="0 0.4 0"></a-cylinder>
            
            <a-sphere radius="0.3" color="#c2aa91" position="0 0.6 -0.6">
                <a-sphere radius="0.04" color="#ff0000" position="-0.12 0.1 -0.25" material="emissive: #ff0000; emissiveIntensity: 2"></a-sphere>
                <a-sphere radius="0.04" color="#ff0000" position="0.12 0.1 -0.25" material="emissive: #ff0000; emissiveIntensity: 2"></a-sphere>
                <a-entity light="type: point; color: red; intensity: 0.5; distance: 2" position="0 0 -0.3"></a-entity>
            </a-sphere>
            
            <a-cylinder radius="0.12" height="0.9" color="#c2aa91" rotation="20 0 30" position="0.4 0.4 -0.5"></a-cylinder>
            <a-cylinder radius="0.12" height="0.9" color="#c2aa91" rotation="20 0 -30" position="-0.4 0.4 -0.5"></a-cylinder>
            
            <a-cylinder radius="0.15" height="0.8" color="#c2aa91" rotation="-30 0 20" position="0.3 0.3 0.4"></a-cylinder>
            <a-cylinder radius="0.15" height="0.8" color="#c2aa91" rotation="-30 0 -20" position="-0.3 0.3 0.4"></a-cylinder>
        </a-entity>

        <a-entity id="crystals-container">
            <a-dodecahedron class="interactable crystal" color="#00ffcc" radius="0.4" position="-5 0.5 -10" material="emissive: #00ffcc; emissiveIntensity: 0.8">
                <a-entity light="type: point; intensity: 1; distance: 5; color: #00ffcc"></a-entity>
            </a-dodecahedron>
            
            <a-dodecahedron class="interactable crystal" color="#00ffcc" radius="0.4" position="8 0.5 -5" material="emissive: #00ffcc; emissiveIntensity: 0.8">
                <a-entity light="type: point; intensity: 1; distance: 5; color: #00ffcc"></a-entity>
            </a-dodecahedron>
            
            <a-dodecahedron class="interactable crystal" color="#00ffcc" radius="0.4" position="2 0.5 12" material="emissive: #00ffcc; emissiveIntensity: 0.8">
                <a-entity light="type: point; intensity: 1; distance: 5; color: #00ffcc"></a-entity>
            </a-dodecahedron>
        </a-entity>

    </a-scene>

    <script>
        let gameState = 'start';
        let crystalsCollected = 0;
        let moveVector = { x: 0, y: 0 };
        
        const player = document.querySelector('#player');
        const camera = document.querySelector('#camera');
        const monster = document.querySelector('#monster');
        const interactBtn = document.querySelector('#interact-btn');

        // --- SISTEM PERGERAKAN JOYSTICK ---
        AFRAME.registerComponent('joystick-controller', {
            tick: function() {
                if (gameState !== 'playing' || (moveVector.x === 0 && moveVector.y === 0)) return;
                
                const rotation = camera.object3D.rotation.y;
                const speed = 0.08; // Kecepatan jalan player
                
                let dx = moveVector.x * Math.cos(rotation) - moveVector.y * Math.sin(rotation);
                let dz = moveVector.x * Math.sin(rotation) + moveVector.y * Math.cos(rotation);
                
                player.object3D.position.x += dx * speed;
                player.object3D.position.z += dz * speed;
            }
        });
        player.setAttribute('joystick-controller', '');

        // --- AI MONSTER (Mengejar Player) ---
        AFRAME.registerComponent('monster-ai', {
            schema: { speed: { default: 0.055 } }, // Sedikit lebih lambat dari player agar bisa lari
            tick: function() {
                if (gameState !== 'playing') return;
                
                const pPos = player.object3D.position;
                const mPos = monster.object3D.position;
                
                // Cari arah ke player
                const dx = pPos.x - mPos.x;
                const dz = pPos.z - mPos.z;
                const distance = Math.sqrt(dx*dx + dz*dz);
                
                // Jika monster menangkap player
                if (distance < 1.2) {
                    gameOver();
                    return;
                }
                
                // Bergerak mendekati player
                mPos.x += (dx / distance) * this.data.speed;
                mPos.z += (dz / distance) * this.data.speed;
                
                // Buat monster selalu menatap ke arah player
                monster.object3D.lookAt(pPos.x, mPos.y, pPos.z);
            }
        });

        // --- CORE GAME LOGIC ---
        function startGame() {
            gameState = 'playing';
            document.getElementById('start-screen').classList.add('hidden');
            document.getElementById('hud').style.display = 'block';
            
            // Tampilkan monster dan aktifkan AI-nya
            monster.setAttribute('visible', 'true');
            monster.setAttribute('monster-ai', '');
        }

        function gameOver() {
            gameState = 'over';
            document.getElementById('hud').style.display = 'none';
            document.getElementById('jumpscare').style.opacity = '1';
            
            setTimeout(() => {
                document.getElementById('game-over-screen').classList.remove('hidden');
            }, 500);
        }

        function winGame() {
            gameState = 'win';
            document.getElementById('hud').style.display = 'none';
            document.getElementById('win-screen').classList.remove('hidden');
        }

        // --- INTERAKSI PENGAMBILAN OBJEK ---
        function tryInteract() {
            if (gameState !== 'playing') return;
            
            const raycaster = document.querySelector('#raycaster').components.raycaster;
            const hits = raycaster.intersects;
            
            if (hits.length > 0) {
                const target = hits[0].object.el;
                
                if (target.classList.contains('crystal')) {
                    target.parentNode.removeChild(target);
                    crystalsCollected++;
                    document.getElementById('crystal-count').innerText = crystalsCollected;
                    
                    // Efek layar kedip saat ambil kristal
                    document.getElementById('jumpscare').style.backgroundColor = "rgba(0, 255, 204, 0.3)";
                    document.getElementById('jumpscare').style.opacity = '1';
                    setTimeout(() => { document.getElementById('jumpscare').style.opacity = '0'; document.getElementById('jumpscare').style.backgroundColor = "rgba(255, 0, 0, 0.3)"; }, 200);

                    // Menang jika kumpul 3
                    if (crystalsCollected >= 3) {
                        winGame();
                    }
                }
            }
        }

        // --- INPUTS ---
        const manager = nipplejs.create({ zone: document.getElementById('joystick-zone'), color: 'white' });
        manager.on('move', (evt, data) => {
            if (!data.angle) return;
            moveVector.x = Math.cos(data.angle.radian) * (data.distance / 50);
            moveVector.y = -Math.sin(data.angle.radian) * (data.distance / 50);
        });
        manager.on('end', () => { moveVector = { x: 0, y: 0 }; });
        
        // Tombol Ambil
        interactBtn.addEventListener('touchstart', (e) => { e.preventDefault(); tryInteract(); });
        interactBtn.addEventListener('mousedown', tryInteract);

        // Tombol Spasi / Klik di Desktop untuk ambil
        window.addEventListener('keydown', (e) => {
            if (e.key === ' ' || e.key === 'e' || e.key === 'E') tryInteract();
        });

    </script>
</body>
</html>
