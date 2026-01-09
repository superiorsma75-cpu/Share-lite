# Share-lite
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ShareLite Pro Ultimate</title>
    <!-- RemixIcon -->
    <link href="https://cdn.jsdelivr.net/npm/remixicon@3.5.0/fonts/remixicon.css" rel="stylesheet">
    
    <style>
        :root {
            --primary-color: #2563eb;
            --primary-dark: #1d4ed8;
            --secondary-color: #10b981;
            --accent-color: #f59e0b;
            --danger-color: #ef4444;
            --purple-color: #8b5cf6;
            --bg-color: #f3f4f6;
            --card-bg: #ffffff;
            --text-main: #1f2937;
            --text-light: #6b7280;
            --border-radius: 16px;
            --shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
            --transition: all 0.3s ease;
            /* Base Font Size Variable */
            --base-size: 16px;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', Roboto, Helvetica, sans-serif; font-size: var(--base-size); }
        
        body { background-color: var(--bg-color); color: var(--text-main); height: 100vh; display: flex; flex-direction: column; overflow: hidden; transition: font-size 0.2s ease; }

        /* --- Header --- */
        header { background: var(--card-bg); padding: 1rem 2rem; display: flex; justify-content: space-between; align-items: center; box-shadow: 0 1px 3px rgba(0,0,0,0.1); z-index: 10; flex-shrink: 0; }
        .logo { font-size: 1.5rem; font-weight: 800; color: var(--primary-color); display: flex; align-items: center; gap: 0.5rem; }
        .avatar { width: 40px; height: 40px; border-radius: 50%; background: linear-gradient(135deg, var(--primary-color), var(--secondary-color)); display: flex; align-items: center; justify-content: center; color: white; font-weight: bold; cursor: pointer; }

        /* --- Layout --- */
        main { flex: 1; display: flex; overflow: hidden; max-width: 1600px; margin: 0 auto; width: 100%; padding: 1.5rem; gap: 1.5rem; }

        /* --- Sidebar --- */
        aside { width: 260px; background: var(--card-bg); border-radius: var(--border-radius); padding: 1rem; display: flex; flex-direction: column; gap: 0.5rem; box-shadow: var(--shadow); overflow-y: auto; flex-shrink: 0; }
        .nav-category { font-size: 0.75rem; text-transform: uppercase; color: var(--text-light); font-weight: 700; margin: 1rem 0.5rem 0.5rem; letter-spacing: 0.5px; }
        .nav-item { display: flex; align-items: center; gap: 0.8rem; padding: 0.8rem; border-radius: 12px; cursor: pointer; transition: var(--transition); color: var(--text-light); font-weight: 500; font-size: 0.95rem; }
        .nav-item:hover { background-color: #eff6ff; color: var(--primary-color); }
        .nav-item.active { background-color: var(--primary-color); color: white; box-shadow: 0 4px 12px rgba(37, 99, 235, 0.3); }

        /* --- Content Area --- */
        .content-area { flex: 1; background: var(--card-bg); border-radius: var(--border-radius); padding: 2rem; box-shadow: var(--shadow); position: relative; overflow-y: auto; }
        .section { display: none; animation: fadeIn 0.4s ease; }
        .section.active { display: block; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }

        /* --- UI Components --- */
        .hero { margin-bottom: 2rem; text-align: center; }
        .hero h2 { font-size: 2rem; margin-bottom: 0.5rem; }
        .hero p { color: var(--text-light); }

        .tool-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; }
        .tool-panel { background: #f9fafb; padding: 1.5rem; border-radius: 12px; border: 1px solid #e5e7eb; }
        .tool-panel h3 { margin-bottom: 1rem; display: flex; align-items: center; gap: 0.5rem; }

        .control-group { margin-bottom: 1.5rem; }
        .control-group label { display: block; margin-bottom: 0.5rem; font-weight: 600; font-size: 0.9rem; }
        
        input[type="range"] { width: 100%; accent-color: var(--primary-color); cursor: pointer; }
        select, input[type="text"], input[type="password"], input[type="email"], textarea { width: 100%; padding: 0.75rem; border: 1px solid #d1d5db; border-radius: 8px; outline: none; font-family: inherit; font-size: 1rem;}
        select:focus, input:focus, textarea:focus { border-color: var(--primary-color); }
        textarea { resize: vertical; min-height: 150px; line-height: 1.6; }

        .btn { padding: 0.75rem 1.5rem; border-radius: 8px; border: none; font-weight: 600; cursor: pointer; transition: var(--transition); display: inline-flex; align-items: center; gap: 0.5rem; justify-content: center; text-decoration: none; font-size: 1rem;}
        .btn-primary { background: var(--primary-color); color: white; width: 100%; }
        .btn-primary:hover { background: var(--primary-dark); }
        .btn-primary:disabled { background: #94a3b8; cursor: not-allowed; }
        .btn-secondary { background: white; border: 1px solid #d1d5db; color: var(--text-main); }
        .btn-secondary:hover { background: #f3f4f6; }
        .btn-success { background: var(--secondary-color); color: white; }
        .btn-danger { background: var(--danger-color); color: white; }
        
        /* Dashboard Cards */
        .dashboard-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 1.5rem; margin-bottom: 2rem; }
        .stat-card { background: white; padding: 1.5rem; border-radius: 12px; border: 1px solid #e5e7eb; text-align: center; }
        .stat-icon { font-size: 2rem; color: var(--primary-color); margin-bottom: 0.5rem; display: inline-block; }
        .stat-val { font-size: 1.8rem; font-weight: 800; color: var(--text-main); }
        .stat-label { color: var(--text-light); font-size: 0.9rem; }

        /* Diff Highlighter (Paraphrase) */
        .word-diff { background-color: #d1fae5; color: #065f46; border-radius: 4px; padding: 0 4px; font-weight: 600; border-bottom: 2px solid #059669; }

        /* --- Toast --- */
        .toast { position: fixed; bottom: 2rem; left: 50%; transform: translateX(-50%) translateY(100px); background: #1f2937; color: white; padding: 0.75rem 1.5rem; border-radius: 50px; box-shadow: 0 10px 15px rgba(0,0,0,0.1); transition: transform 0.3s; z-index: 200; display: flex; align-items: center; gap: 0.5rem; }
        .toast.show { transform: translateX(-50%) translateY(0); }
        .toast.error { background: var(--danger-color); }

        /* Responsive */
        @media (max-width: 900px) {
            main { flex-direction: column; padding: 1rem; }
            aside { width: 100%; flex-direction: row; overflow-x: auto; }
            .tool-grid { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>

    <header>
        <div class="logo"><i class="ri-send-plane-fill"></i> ShareLite Pro</div>
        <div class="user-profile" onclick="switchTab('profile')">
            <span style="font-weight: 600; margin-right: 0.5rem;">Guest User</span>
            <div class="avatar">G</div>
        </div>
    </header>

    <main>
        <aside>
            <!-- Main Menu -->
            <div class="nav-item active" onclick="switchTab('home')"><i class="ri-dashboard-line"></i> Home</div>
            <div class="nav-category">Tools</div>
            <div class="nav-item" onclick="switchTab('send')"><i class="ri-upload-cloud-2-line"></i> Kirim File</div>
            <div class="nav-item" onclick="switchTab('receive')"><i class="ri-download-cloud-2-line"></i> Terima File</div>
            <div class="nav-item" onclick="switchTab('compress-vid')"><i class="ri-movie-line"></i> Kompres Video</div>
            <div class="nav-item" onclick="switchTab('compress-file')"><i class="ri-file-zip-line"></i> Kompres File</div>
            <div class="nav-item" onclick="switchTab('paraphrase')"><i class="ri-edit-box-line"></i> Parafrase Teks</div>
            <div class="nav-item" onclick="switchTab('translate')"><i class="ri-translate-2"></i> Translate Akurat</div>
            
            <!-- Settings Menu -->
            <div class="nav-category">Akun</div>
            <div class="nav-item" onclick="switchTab('profile')"><i class="ri-user-settings-line"></i> Profil</div>
            <div class="nav-item" onclick="switchTab('settings')"><i class="ri-settings-4-line"></i> Pengaturan</div>
            <div class="nav-item" onclick="switchTab('security')"><i class="ri-shield-keyhole-line"></i> Keamanan</div>
            <div class="nav-item" onclick="switchTab('feedback')"><i class="ri-feedback-line"></i> Masukan & Saran</div>
            <div class="nav-item" onclick="switchTab('history')"><i class="ri-history-line"></i> Riwayat</div>
        </aside>

        <div class="content-area">
            
            <!-- 1. HOME DASHBOARD -->
            <section id="home-section" class="section active">
                <div class="hero"><h2>Selamat Datang, Guest!</h2><p>Ringkasan aktivitas Anda di ShareLite Pro.</p></div>
                
                <div class="dashboard-grid">
                    <div class="stat-card">
                        <i class="ri-file-upload-line stat-icon"></i>
                        <div class="stat-val" id="stat-send">0</div>
                        <div class="stat-label">File Dikirim</div>
                    </div>
                    <div class="stat-card">
                        <i class="ri-translate-2 stat-icon" style="color:var(--purple-color)"></i>
                        <div class="stat-val" id="stat-trans">0</div>
                        <div class="stat-label">Terjemahan</div>
                    </div>
                    <div class="stat-card">
                        <i class="ri-edit-box-line stat-icon" style="color:var(--accent-color)"></i>
                        <div class="stat-val" id="stat-para">0</div>
                        <div class="stat-label">Parafrase</div>
                    </div>
                    <div class="stat-card">
                        <i class="ri-database-2-line stat-icon" style="color:var(--secondary-color)"></i>
                        <div class="stat-val">Unlimited</div>
                        <div class="stat-label">Penyimpanan</div>
                    </div>
                </div>

                <h3>Pintasan Cepat</h3>
                <div class="tool-grid" style="margin-top:1rem;">
                    <div class="tool-panel" onclick="switchTab('translate')" style="cursor:pointer; border: 1px dashed var(--primary-color);">
                        <div style="text-align:center;">
                            <i class="ri-translate-2" style="font-size:3rem; color:var(--primary-color);"></i>
                            <h4 style="margin-top:0.5rem;">Terjemahkan Sekarang</h4>
                        </div>
                    </div>
                    <div class="tool-panel" onclick="switchTab('compress-vid')" style="cursor:pointer; border: 1px dashed var(--primary-color);">
                        <div style="text-align:center;">
                            <i class="ri-movie-line" style="font-size:3rem; color:var(--primary-color);"></i>
                            <h4 style="margin-top:0.5rem;">Kompres Video</h4>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 2. SEND/RECEIVE -->
            <section id="send-section" class="section">
                <div class="hero"><h2>Kirim File</h2></div>
                <div class="drop-zone" onclick="document.getElementById('sendInput').click()">
                    <input type="file" id="sendInput" multiple hidden onchange="updateSendList()">
                    <i class="ri-drag-drop-line drop-icon"></i><h3>Pilih File</h3>
                </div>
                <div id="sendList"></div>
                <button class="btn btn-primary" onclick="startTransfer()">Kirim</button>
            </section>

            <section id="receive-section" class="section">
                <div class="hero"><h2>Terima File</h2></div>
                <div style="text-align:center; padding:3rem;">
                    <i class="ri-radar-line" style="font-size:5rem; color:var(--primary-color); animation: spin 2s linear infinite;"></i>
                    <p>Menunggu perangkat...</p>
                </div>
            </section>

            <!-- 3. COMPRESSORS -->
            <section id="compress-vid-section" class="section">
                <div class="hero"><h2>Kompres Video</h2></div>
                <div class="tool-panel">
                    <input type="file" id="vidInput" accept="video/*" style="margin-bottom:1rem;">
                    <label>Kualitas: <span id="vidQ">50%</span></label>
                    <input type="range" id="vidRange" min="10" max="90" oninput="document.getElementById('vidQ').innerText=this.value+'%'">
                    <button class="btn btn-primary" style="margin-top:1rem;" onclick="simulateProcess('Video')">Kompres & Download</button>
                </div>
            </section>

            <section id="compress-file-section" class="section">
                <div class="hero"><h2>Kompres File</h2></div>
                <div class="tool-panel">
                    <input type="file" id="fileInputComp" multiple style="margin-bottom:1rem;">
                    <button class="btn btn-primary" onclick="simulateProcess('File')">Kompres & Download</button>
                </div>
            </section>

            <!-- 4. PARAPHRASE WITH DIFF HIGHLIGHT -->
            <section id="paraphrase-section" class="section">
                <div class="hero"><h2>Alat Parafrase Teks</h2><p>Perubahan kata akan disorot warna hijau pada hasil.</p></div>

                <div class="tool-grid">
                    <div>
                        <div class="control-group">
                            <label>Teks Asli</label>
                            <textarea id="paraInput" placeholder="Masukkan paragraf..."></textarea>
                            <div style="font-size:0.8rem; color:var(--text-light); margin-top:0.5rem;" id="paraCount">0 Karakter</div>
                        </div>

                        <div class="control-group">
                            <label>Mode Parafrase</label>
                            <select id="paraMode">
                                <option value="standard">Standar</option>
                                <option value="formal">Baku (Formal)</option>
                                <option value="informal">Akrab (Santai)</option>
                            </select>
                        </div>

                        <div style="display: flex; gap: 1rem; margin-top: 1.5rem;">
                            <button class="btn btn-primary" onclick="performParaphrase()" style="flex: 2;">
                                <i class="ri-magic-line"></i> Parafrasekan
                            </button>
                            <button class="btn btn-secondary" onclick="clearPara()">
                                <i class="ri-delete-bin-line"></i> Hapus
                            </button>
                        </div>
                    </div>

                    <div class="tool-panel">
                        <h3>Hasil Parafrase</h3>
                        <!-- Using DIV for HTML content (colors) instead of TEXTAREA -->
                        <div id="paraOutput" readonly placeholder="Hasil akan muncul di sini..." style="background: white; min-height: 250px; padding: 0.75rem; border: 1px solid #e5e7eb; border-radius: 8px; overflow-y:auto; line-height:1.6; white-space: pre-wrap;"></div>
                        
                        <div id="paraStatsOutput" style="display:none; margin-top:1rem; padding:0.5rem; background:#ecfdf5; border:1px solid #d1fae5; border-radius:8px; font-size:0.9rem; color:#065f46;">
                            <i class="ri-checkbox-circle-line"></i> Selesai! <span id="changePercent">0%</span> kata diubah.
                        </div>

                        <div style="margin-top: 1rem; display: flex; gap: 0.5rem;">
                            <button class="btn btn-secondary" onclick="copyPara()" style="flex:1;"><i class="ri-file-copy-line"></i> Salin</button>
                            <button class="btn btn-success" onclick="downloadPara()" style="flex:1;"><i class="ri-download-line"></i> Download</button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- 5. TRANSLATE -->
            <section id="translate-section" class="section">
                <div class="hero"><h2>Penerjemah Cerdas</h2></div>
                <div style="display: flex; gap: 1rem; margin-bottom: 1.5rem;">
                    <div style="flex:1;"><label>Dari</label><select id="langFrom"><option value="auto">Otomatis</option><option value="en">Inggris</option><option value="id">Indonesia</option><option value="ja">Jepang</option></select></div>
                    <div style="flex:1;"><label>Ke</label><select id="langTo"><option value="id">Indonesia</option><option value="en">Inggris</option><option value="ja">Jepang</option></select></div>
                </div>
                <div class="tool-grid">
                    <div><textarea id="transInput" placeholder="Ketik teks..."></textarea><button class="btn btn-primary" style="margin-top:1rem;" onclick="performTranslation()">Terjemahkan</button></div>
                    <div class="tool-panel"><h3>Hasil</h3><textarea id="transOutput" readonly style="background:white; height:250px;"></textarea><button class="btn btn-success" style="width:100%; margin-top:1rem;" onclick="downloadTrans()">Download</button></div>
                </div>
            </section>

            <!-- 6. PROFILE -->
            <section id="profile-section" class="section">
                <div class="hero"><h2>Profil Pengguna</h2></div>
                <div class="tool-panel" style="max-width: 600px; margin: 0 auto;">
                    <div style="text-align: center; margin-bottom: 2rem;">
                        <div style="width: 100px; height: 100px; border-radius: 50%; background: var(--primary-color); margin: 0 auto; display: flex; align-items: center; justify-content: center; font-size: 2.5rem; color: white;">G</div>
                        <h3 style="margin-top: 1rem;">Guest User</h3>
                        <p style="color: var(--text-light);">Gratis Member</p>
                    </div>
                    
                    <div class="control-group">
                        <label>Nama Lengkap</label>
                        <input type="text" value="Guest User">
                    </div>
                    <div class="control-group">
                        <label>Email</label>
                        <input type="email" value="guest@example.com" disabled style="background: #f3f4f6; cursor: not-allowed;">
                    </div>
                    <div class="control-group">
                        <label>Status Akun</label>
                        <select disabled><option>Aktif</option></select>
                    </div>
                    <button class="btn btn-primary" onclick="showToast('Profil berhasil disimpan!')">Simpan Perubahan</button>
                </div>
            </section>

            <!-- 7. SETTINGS (Font Size) -->
            <section id="settings-section" class="section">
                <div class="hero"><h2>Pengaturan Aplikasi</h2></div>
                <div class="tool-panel" style="max-width: 600px; margin: 0 auto;">
                    <h3>Tampilan</h3>
                    <div class="control-group">
                        <label>Ukuran Font (<span id="fontValDisplay">16px</span>)</label>
                        <div style="display: flex; align-items: center; gap: 1rem;">
                            <i class="ri-font-size" style="color: var(--text-light);"></i>
                            <input type="range" id="fontSizeSlider" min="14" max="24" value="16" step="1" oninput="updateFontSize(this.value)">
                            <i class="ri-font-size-2" style="color: var(--text-light);"></i>
                        </div>
                        <p style="font-size: 0.8rem; color: var(--text-light); margin-top: 0.5rem;">Geser slider untuk memperbesar/memperkecil seluruh teks aplikasi.</p>
                    </div>

                    <h3 style="margin-top: 2rem;">Notifikasi</h3>
                    <div class="control-group">
                        <label style="display: flex; justify-content: space-between; cursor: pointer;">
                            <span>Notifikasi Suara</span>
                            <input type="checkbox" checked>
                        </label>
                    </div>
                    <button class="btn btn-primary" onclick="showToast('Pengaturan disimpan.')">Simpan Pengaturan</button>
                </div>
            </section>

            <!-- 8. SECURITY -->
            <section id="security-section" class="section">
                <div class="hero"><h2>Keamanan</h2></div>
                <div class="tool-panel" style="max-width: 600px; margin: 0 auto;">
                    <div class="control-group">
                        <label>Password Lama</label>
                        <input type="password">
                    </div>
                    <div class="control-group">
                        <label>Password Baru</label>
                        <input type="password">
                    </div>
                    <div class="control-group">
                        <label>Konfirmasi Password</label>
                        <input type="password">
                    </div>
                    <button class="btn btn-primary" onclick="showToast('Password berhasil diubah!')">Ubah Password</button>
                    
                    <h3 style="margin-top: 2rem;">Opsi Tambahan</h3>
                    <div class="control-group">
                        <label style="display: flex; justify-content: space-between; cursor: pointer;">
                            <span>Autentikasi Dua Faktor (2FA)</span>
                            <input type="checkbox">
                        </label>
                    </div>
                </div>
            </section>

            <!-- 9. FEEDBACK -->
            <section id="feedback-section" class="section">
                <div class="hero"><h2>Masukan & Saran</h2><p>Bantu kami meningkatkan kualitas aplikasi.</p></div>
                <div class="tool-panel" style="max-width: 700px; margin: 0 auto;">
                    <div class="control-group">
                        <label>Nama Anda</label>
                        <input type="text" placeholder="Nama">
                    </div>
                    <div class="control-group">
                        <label>Kategori Masukan</label>
                        <select>
                            <option>Saran Fitur</option>
                            <option>Laporan Bug</option>
                            <option>Lainnya</option>
                        </select>
                    </div>
                    <div class="control-group">
                        <label>Pesan</label>
                        <textarea placeholder="Tuliskan detail masukan Anda di sini..." style="height: 200px;"></textarea>
                    </div>
                    <button class="btn btn-success" onclick="sendFeedback()">Kirim Masukan</button>
                </div>
            </section>

            <!-- 10. HISTORY -->
            <section id="history-section" class="section">
                <div class="hero"><h2>Riwayat</h2></div>
                <ul id="historyList" style="list-style:none;"></ul>
            </section>

        </div>
    </main>

    <div class="toast" id="toast"><i class="ri-information-line"></i> <span id="toastMsg">Pesan</span></div>

    <script>
        // --- GLOBAL STATE ---
        let history = [];
        let stats = { send: 0, trans: 0, para: 0 };

        // --- NAVIGATION ---
        function switchTab(id) {
            document.querySelectorAll('.nav-item').forEach(el => el.classList.remove('active'));
            // Highlight active based on onclick attribute content
            const navItems = document.querySelectorAll('.nav-item');
            navItems.forEach(el => {
                if(el.getAttribute('onclick').includes(id)) el.classList.add('active');
            });
            
            document.querySelectorAll('.section').forEach(el => el.classList.remove('active'));
            document.getElementById(id + '-section').classList.add('active');

            // Update Home Stats if Home is clicked
            if(id === 'home') updateHomeStats();
        }

        function updateHomeStats() {
            document.getElementById('stat-send').innerText = stats.send;
            document.getElementById('stat-trans').innerText = stats.trans;
            document.getElementById('stat-para').innerText = stats.para;
        }

        // --- SETTINGS: FONT SIZE ---
        function updateFontSize(val) {
            document.documentElement.style.setProperty('--base-size', val + 'px');
            document.getElementById('fontValDisplay').innerText = val + 'px';
        }

        // --- PARAPHRASE LOGIC (WITH COLOR DIFF) ---
        const thesaurus = {
            "saya": ["aku", "pribadi"], "anda": ["kamu", "engkau"], "makan": ["menjamu", "menyantap"],
            "bagus": ["baik", "elok"], "cepat": ["kilat", "gesit"], "tugas": ["pekerjaan", "kewajiban"],
            "tidak": ["bukan", "tak"], "lihat": ["memandang", "melihat"], "pergi": ["berangkat", "pulang"],
            "mudah": ["gampang", "enteng"], "uang": ["duit", "dana"], "susah": ["sulit", "rumit"]
        };

        document.getElementById('paraInput').addEventListener('input', function() {
            document.getElementById('paraCount').innerText = this.value.length + " Karakter";
        });

        function performParaphrase() {
            const text = document.getElementById('paraInput').value;
            const mode = document.getElementById('paraMode').value;
            const outputDiv = document.getElementById('paraOutput');
            
            if (!text.trim()) return showToast("Masukkan teks!", "error");

            // Simulate processing
            outputDiv.innerHTML = "Memproses...";
            
            setTimeout(() => {
                let resultHTML = "";
                let changes = 0;
                // Keep punctuation/spaces for better structure
                const words = text.split(/(\s+|[.,!?;])/); 
                const totalWords = words.filter(w => w.trim().length > 0).length;

                words.forEach(word => {
                    let cleanWord = word.toLowerCase().replace(/[.,!?;]/g, '');
                    let punctuation = word.replace(/[^.,!?;]/g, '');
                    let originalHTML = word;

                    if (thesaurus[cleanWord]) {
                        let replacements = thesaurus[cleanWord];
                        let newWord = cleanWord;
                        
                        if (mode === 'informal') newWord = replacements[replacements.length - 1];
                        else newWord = replacements[0]; // Standard or Formal

                        // Apply casing
                        if (word[0] === word[0].toUpperCase()) {
                            newWord = newWord.charAt(0).toUpperCase() + newWord.slice(1);
                        }
                        
                        // Check if actually changed (sometimes synonym is same or user typed synonym)
                        if (newWord + punctuation !== word) {
                            // Highlight the changed word
                            originalHTML = `<span class="word-diff" title="Asli: ${word}">${newWord}${punctuation}</span>`;
                            changes++;
                        }
                    }
                    resultHTML += originalHTML;
                });

                outputDiv.innerHTML = resultHTML;
                
                // Show stats
                const percent = totalWords > 0 ? Math.round((changes / totalWords) * 100) : 0;
                document.getElementById('changePercent').innerText = percent + "%";
                document.getElementById('paraStatsOutput').style.display = 'block';

                stats.para++;
                addToHistory("Parafrase Teks", `Mode: ${mode}`);
                showToast("Parafrase Selesai!");
            }, 800);
        }

        function clearPara() {
            document.getElementById('paraInput').value = '';
            document.getElementById('paraOutput').innerHTML = '';
            document.getElementById('paraStatsOutput').style.display = 'none';
        }

        function copyPara() {
            const range = document.createRange();
            range.selectNode(document.getElementById('paraOutput'));
            window.getSelection().removeAllRanges(); 
            window.getSelection().addRange(range); 
            document.execCommand("copy");
            window.getSelection().removeAllRanges();
            showToast("Teks disalin!");
        }

        function downloadPara() {
            const text = document.getElementById('paraOutput').innerText;
            const blob = new Blob([text], { type: 'text/plain' });
            const a = document.createElement('a');
            a.href = window.URL.createObjectURL(blob);
            a.download = "paraphrased_text.txt";
            a.click();
        }

        // --- TRANSLATE LOGIC ---
        async function performTranslation() {
            const text = document.getElementById('transInput').value;
            const from = document.getElementById('langFrom').value;
            const to = document.getElementById('langTo').value;
            const btn = document.querySelector('#translate-section .btn-primary');

            if(!text) return showToast("Masukkan teks!", "error");

            btn.disabled = true;
            btn.innerText = "Menerjemahkan...";

            try {
                const res = await fetch(`https://api.mymemory.translated.net/get?q=${encodeURIComponent(text)}&langpair=${from}|${to}`);
                const data = await res.json();
                
                if(data.responseStatus === 200) {
                    document.getElementById('transOutput').value = data.responseData.translatedText;
                    stats.trans++;
                    addToHistory("Translate", `${from} -> ${to}`);
                    showToast("Terjemahan Berhasil");
                }
            } catch(e) {
                showToast("Gagal menerjemahkan.", "error");
            } finally {
                btn.disabled = false;
                btn.innerText = "Terjemahkan";
            }
        }

        function downloadTrans() {
            const text = document.getElementById('transOutput').value;
            if(!text) return;
            const blob = new Blob([text], { type: 'text/plain' });
            const a = document.createElement('a');
            a.href = window.URL.createObjectURL(blob);
            a.download = "translated_text.txt";
            a.click();
        }

        // --- UTILS ---
        function updateSendList() {
            const list = document.getElementById('sendList');
            list.innerHTML = '';
            Array.from(document.getElementById('sendInput').files).forEach(f => {
                list.innerHTML += `<div style="padding:0.5rem; border-bottom:1px solid #eee;">${f.name}</div>`;
            });
        }

        function startTransfer() {
            showToast("Mengirim file...");
            setTimeout(() => {
                showToast("File Terkirim!");
                stats.send++;
                addToHistory('Send File', 'Upload');
            }, 2000);
        }

        function simulateProcess(type) {
            showToast(`Memproses ${type}...`);
            setTimeout(() => showToast(`${type} Selesai!`), 1500);
        }

        function sendFeedback() {
            showToast("Terima kasih atas masukan Anda!");
            setTimeout(() => switchTab('home'), 1000);
        }

        function addToHistory(name, action) {
            history.unshift({ name, action, time: new Date().toLocaleTimeString() });
            renderHistory();
        }

        function renderHistory() {
            const list = document.getElementById('historyList');
            list.innerHTML = history.map(h => `
                <li style="padding:1rem; border-bottom:1px solid #eee; display:flex; justify-content:space-between;">
                    <span><strong>${h.name}</strong><br><small>${h.action}</small></span>
                    <small style="color:var(--text-light);">${h.time}</small>
                </li>
            `).join('');
        }

        function showToast(msg, type='info') {
            const t = document.getElementById('toast');
            const tm = document.getElementById('toastMsg');
            tm.innerText = msg;
            t.className = `toast show ${type}`;
            setTimeout(() => t.className = 'toast', 3000);
        }

        // CSS Animation
        const style = document.createElement("style");
        style.innerHTML = `@keyframes spin { 100% { transform: rotate(360deg); } }`;
        document.head.appendChild(style);
    </script>
</body>
</html>
