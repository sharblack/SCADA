<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SAMSUN SİBER SCADA PORTALI</title>
    <style>
        :root {
            --bg-color: #050505;
            --neon-green: #0f0;
            --neon-blue: #0ff;
            --panel-bg: rgba(10, 15, 20, 0.85);
            --border-color: rgba(0, 255, 255, 0.3);
        }

        body, html {
            margin: 0;
            padding: 0;
            height: 100%;
            font-family: 'Courier New', Courier, monospace;
            background-color: var(--bg-color);
            color: var(--neon-green);
            overflow: hidden;
        }

        /* Arka Plan Canvas */
        #network-canvas {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 0;
        }

        /* --- GİRİŞ EKRANI (GÜVENLİK KAPISI) --- */
        #login-screen {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: #000;
            z-index: 100;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        .alert-box {
            border: 2px solid red;
            padding: 40px;
            text-align: center;
            background: rgba(255, 0, 0, 0.1);
            box-shadow: 0 0 20px red;
        }

        .alert-box h1 {
            color: red;
            margin-top: 0;
            text-shadow: 0 0 10px red;
        }

        .btn {
            background: transparent;
            color: var(--neon-blue);
            border: 1px solid var(--neon-blue);
            padding: 15px 30px;
            margin: 10px;
            font-size: 18px;
            cursor: pointer;
            font-family: 'Courier New', Courier, monospace;
            transition: all 0.3s;
            text-transform: uppercase;
        }

        .btn:hover {
            background: var(--neon-blue);
            color: #000;
            box-shadow: 0 0 15px var(--neon-blue);
        }

        #scan-bar-container {
            display: none;
            width: 300px;
            height: 20px;
            border: 1px solid var(--neon-green);
            margin-top: 20px;
            position: relative;
        }

        #scan-bar {
            width: 0%;
            height: 100%;
            background-color: var(--neon-green);
            box-shadow: 0 0 10px var(--neon-green);
        }

        #scan-text {
            display: none;
            margin-top: 10px;
            color: var(--neon-green);
        }

        /* --- ANA UYGULAMA ARAYÜZÜ --- */
        #app-container {
            display: none; /* Başlangıçta gizli */
            position: relative;
            z-index: 10;
            height: 100vh;
            display: flex;
            padding: 20px;
            box-sizing: border-box;
            gap: 20px;
        }

        .panel {
            background: var(--panel-bg);
            border: 1px solid var(--border-color);
            border-radius: 5px;
            padding: 20px;
            backdrop-filter: blur(5px);
            box-shadow: 0 0 15px rgba(0, 255, 255, 0.1);
            display: flex;
            flex-direction: column;
        }

        .panel h2 {
            margin-top: 0;
            color: var(--neon-blue);
            border-bottom: 1px solid var(--border-color);
            padding-bottom: 10px;
            font-size: 1.2rem;
            text-shadow: 0 0 5px var(--neon-blue);
        }

        /* Sol Menü */
        .sidebar {
            flex: 1;
            min-width: 250px;
        }

        .menu-item {
            padding: 15px;
            margin-bottom: 10px;
            border: 1px solid var(--border-color);
            cursor: pointer;
            transition: 0.3s;
        }

        .menu-item:hover, .menu-item.active {
            background: rgba(0, 255, 255, 0.2);
            box-shadow: inset 0 0 10px var(--neon-blue);
        }

        /* Orta Panel (Veriler) */
        .main-content {
            flex: 3;
        }

        .data-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-top: 20px;
        }

        .data-card {
            border: 1px dashed var(--neon-green);
            padding: 20px;
            text-align: center;
        }

        .data-value {
            font-size: 3rem;
            margin: 10px 0;
            text-shadow: 0 0 10px var(--neon-green);
        }

        /* Sağ Panel (Loglar) */
        .log-panel {
            flex: 1;
            min-width: 300px;
            overflow: hidden;
        }

        #log-list {
            list-style: none;
            padding: 0;
            margin: 0;
            font-size: 0.9rem;
            max-height: 100%;
            overflow-y: auto;
        }

        #log-list li {
            margin-bottom: 8px;
            border-bottom: 1px dashed rgba(0, 255, 0, 0.3);
            padding-bottom: 4px;
        }

        .log-time { color: var(--neon-blue); }
        .log-warn { color: yellow; }
        .log-crit { color: red; }

        /* AI Asistan Butonları */
        .ai-tools {
            position: absolute;
            bottom: 30px;
            right: 30px;
            display: flex;
            gap: 15px;
        }

        .ai-btn {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: rgba(0, 0, 0, 0.8);
            border: 2px solid var(--neon-blue);
            color: var(--neon-blue);
            font-size: 24px;
            cursor: pointer;
            display: flex;
            justify-content: center;
            align-items: center;
            box-shadow: 0 0 15px var(--neon-blue);
            transition: 0.3s;
        }

        .ai-btn:hover {
            transform: scale(1.1);
            background: var(--neon-blue);
            color: #000;
        }
        
        /* Başlangıçta gizli tutmak için */
        .hide { display: none !important; }
    </style>
</head>
<body>

    <div id="login-screen">
        <div class="alert-box">
            <h1>SİSTEME GİRİŞ REDDEDİLDİ</h1>
            <p>GÜVENLİK PROTOKOLÜ: YETKİSİZ ERİŞİM TESPİT EDİLDİ</p>
            <p>Lütfen Kimliğinizi Doğrulayın</p>
            <button class="btn" onclick="alert('Kayıt sistemi şu an kapalı. Lütfen biyometrik giriş yapın.')">Sisteme Kayıt Ol</button>
            <button class="btn" onclick="startFaceScan()">Yüz Tanıma ile Giriş</button>
            
            <div id="scan-bar-container">
                <div id="scan-bar"></div>
            </div>
            <div id="scan-text">Biyometrik Veri Taranıyor... Lütfen kameraya bakın.</div>
        </div>
    </div>

    <canvas id="network-canvas"></canvas>

    <div id="app-container" class="hide">
        
        <div class="panel sidebar">
            <h2>SAMSUN ALTYAPI AĞI</h2>
            <div class="menu-item active" onclick="changeFacility('baraj')">[+] Çakmak Barajı</div>
            <div class="menu-item" onclick="changeFacility('hastane')">[+] Şehir Hastanesi</div>
            <div class="menu-item" onclick="changeFacility('baz')">[+] İlkadım Baz İstasyonu</div>
        </div>

        <div class="panel main-content">
            <h2 id="facility-title">Çakmak Barajı Aktif Durum</h2>
            <div class="data-grid">
                <div class="data-card">
                    <h3>SU SEVİYESİ</h3>
                    <div class="data-value" id="data-1">%74.2</div>
                    <p>Kapasite Durumu</p>
                </div>
                <div class="data-card">
                    <h3>TÜRBİN BASINCI</h3>
                    <div class="data-value" id="data-2">12.4 Bar</div>
                    <p>Optimum Aralık: 10-15</p>
                </div>
                <div class="data-card">
                    <h3>SU AKIŞ HIZI</h3>
                    <div class="data-value" id="data-3">450 m³/s</div>
                    <p>Kapak: AÇIK</p>
                </div>
                <div class="data-card">
                    <h3>GÜVENLİK DURUMU</h3>
                    <div class="data-value" style="color:var(--neon-blue)">GÜVENLİ</div>
                    <p>Son Tarama: 2 sn önce</p>
                </div>
            </div>
        </div>

        <div class="panel log-panel">
            <h2>SİSTEM LOGLARI</h2>
            <ul id="log-list">
                </ul>
        </div>

        <div class="ai-tools">
            <button class="ai-btn" onclick="alert('Yapay Zeka Sesli Asistanı Dinliyor... (Simülasyon)')" title="Sesli Asistan">🎤</button>
            <button class="ai-btn" onclick="alert('SCADA AI Chatbot Bağlantısı Kuruluyor... (Simülasyon)')" title="AI Asistan">🤖</button>
        </div>

    </div>

    <script>
        // --- 1. GİRİŞ EKRANI SİMÜLASYONU ---
        function startFaceScan() {
            document.getElementById('scan-bar-container').style.display = 'block';
            document.getElementById('scan-text').style.display = 'block';
            
            let width = 0;
            let bar = document.getElementById('scan-bar');
            let text = document.getElementById('scan-text');
            
            let interval = setInterval(() => {
                width += 2;
                bar.style.width = width + '%';
                
                if (width === 50) text.innerText = "Kimlik Eşleştiriliyor...";
                if (width === 80) text.innerText = "Erişim Onaylandı. Yönlendiriliyor...";
                
                if (width >= 100) {
                    clearInterval(interval);
                    setTimeout(() => {
                        document.getElementById('login-screen').style.display = 'none';
                        document.getElementById('app-container').classList.remove('hide');
                        startScadaSimulation();
                    }, 500);
                }
            }, 50); // 2.5 saniyelik animasyon
        }

        // --- 2. SCADA VERİ SİMÜLASYONU ---
        let currentFacility = 'baraj';
        let dataInterval;

        function changeFacility(facility) {
            // Menü aktiflik durumu
            document.querySelectorAll('.menu-item').forEach(el => el.classList.remove('active'));
            event.target.classList.add('active');

            currentFacility = facility;
            updateUI();
        }

        function updateUI() {
            let title = document.getElementById('facility-title');
            let d1 = document.getElementById('data-1');
            let d2 = document.getElementById('data-2');
            let d3 = document.getElementById('data-3');

            if (currentFacility === 'baraj') {
                title.innerText = "Çakmak Barajı Aktif Durum";
                d1.previousElementSibling.innerText = "SU SEVİYESİ";
                d2.previousElementSibling.innerText = "TÜRBİN BASINCI";
                d3.previousElementSibling.innerText = "SU AKIŞ HIZI";
            } else if (currentFacility === 'hastane') {
                title.innerText = "Samsun Şehir Hastanesi Aktif Durum";
                d1.previousElementSibling.innerText = "ŞEBEKE YÜKÜ";
                d2.previousElementSibling.innerText = "JENERATÖR YAKIT";
                d3.previousElementSibling.innerText = "AĞ TRAFİĞİ";
            } else if (currentFacility === 'baz') {
                title.innerText = "İlkadım Baz İstasyonu Aktif Durum";
                d1.previousElementSibling.innerText = "SİNYAL GÜCÜ";
                d2.previousElementSibling.innerText = "AKTİF KULLANICI";
                d3.previousElementSibling.innerText = "BANT GENİŞLİĞİ";
            }
            simulateData(); // Hemen bir kez güncelle
        }

        function simulateData() {
            let d1 = document.getElementById('data-1');
            let d2 = document.getElementById('data-2');
            let d3 = document.getElementById('data-3');

            // Rastgele ufak dalgalanmalar yarat
            if (currentFacility === 'baraj') {
                d1.innerText = "%" + (74.0 + Math.random()).toFixed(2);
                d2.innerText = (12.0 + Math.random()).toFixed(2) + " Bar";
                d3.innerText = Math.floor(445 + Math.random() * 10) + " m³/s";
            } else if (currentFacility === 'hastane') {
                d1.innerText = "%" + (65.0 + Math.random() * 5).toFixed(1);
                d2.innerText = "%" + (88.0 - Math.random() * 0.1).toFixed(2);
                d3.innerText = Math.floor(1.2 + Math.random() * 2) + " Gbps";
            } else if (currentFacility === 'baz') {
                d1.innerText = "-" + Math.floor(65 + Math.random() * 5) + " dBm";
                d2.innerText = Math.floor(12400 + Math.random() * 100);
                d3.innerText = "%" + (80.0 + Math.random() * 5).toFixed(1);
            }
        }

        // --- 3. SİBER GÜVENLİK LOGLARI ---
        const logMessages = [
            "Güvenlik duvarı kuralı güncellendi.",
            "Bilinmeyen IP (192.168.x.x) engellendi.",
            "Port 80 tarama girişimi reddedildi.",
            "Veri paketleri 256-bit AES ile şifrelendi.",
            "Yeni AI asistan modülü devrede.",
            "Kamera sistemi ping yanıtı normal.",
            "<span class='log-warn'>UYARI: Ağ trafiğinde anlık dalgalanma.</span>",
            "Sensör kalibrasyonu tamamlandı.",
            "Yetkili girişi (Operatör) doğrulandı."
        ];

        function addLog() {
            let logList = document.getElementById('log-list');
            let now = new Date();
            let timeStr = `<span class='log-time'>[${now.getHours().toString().padStart(2,'0')}:${now.getMinutes().toString().padStart(2,'0')}:${now.getSeconds().toString().padStart(2,'0')}]</span>`;
            
            let randomMsg = logMessages[Math.floor(Math.random() * logMessages.length)];
            
            let li = document.createElement('li');
            li.innerHTML = `${timeStr} ${randomMsg}`;
            
            logList.prepend(li);
            
            // Log sayısını 20 ile sınırla
            if (logList.children.length > 20) {
                logList.removeChild(logList.lastChild);
            }
        }

        // --- 4. ARKA PLAN 3D AĞ EFEKTİ (Canvas) ---
        function initCanvas() {
            const canvas = document.getElementById('network-canvas');
            const ctx = canvas.getContext('2d');
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;

            let particles = [];
            for (let i = 0; i < 80; i++) {
                particles.push({
                    x: Math.random() * canvas.width,
                    y: Math.random() * canvas.height,
                    vx: (Math.random() - 0.5) * 1,
                    vy: (Math.random() - 0.5) * 1
                });
            }

            function draw() {
                ctx.clearRect(0, 0, canvas.width, canvas.height);
                ctx.fillStyle = 'rgba(0, 255, 255, 0.5)';
                ctx.lineWidth = 0.5;

                for (let i = 0; i < particles.length; i++) {
                    let p = particles[i];
                    p.x += p.vx;
                    p.y += p.vy;

                    if (p.x < 0 || p.x > canvas.width) p.vx *= -1;
                    if (p.y < 0 || p.y > canvas.height) p.vy *= -1;

                    ctx.beginPath();
                    ctx.arc(p.x, p.y, 2, 0, Math.PI * 2);
                    ctx.fill();

                    for (let j = i + 1; j < particles.length; j++) {
                        let p2 = particles[j];
                        let dist = Math.sqrt((p.x - p2.x)**2 + (p.y - p2.y)**2);
                        if (dist < 150) {
                            ctx.beginPath();
                            ctx.strokeStyle = `rgba(0, 255, 0, ${1 - dist/150})`;
                            ctx.moveTo(p.x, p.y);
                            ctx.lineTo(p2.x, p2.y);
                            ctx.stroke();
                        }
                    }
                }
                requestAnimationFrame(draw);
            }
            draw();
        }

        // Uygulama başladığında çalışacaklar
        function startScadaSimulation() {
            initCanvas();
            setInterval(simulateData, 1500); // 1.5 saniyede bir verileri güncelle
            setInterval(addLog, 2500); // 2.5 saniyede bir log ekle
            addLog(); // İlk logu hemen ekle
        }
        
        // Pencere boyutu değiştiğinde canvası ayarla
        window.addEventListener('resize', () => {
            const canvas = document.getElementById('network-canvas');
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        });

    </script>
</body>
</html>
