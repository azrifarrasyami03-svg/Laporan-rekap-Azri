<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Rekap Kerja PLB NET</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <style>
    :root {
      --plb-navy: #0B2559;
      --plb-navy-dark: #07193D;
      --plb-gold: #F5A623;
      --plb-gold-hover: #E09212;
      --plb-gold-soft: #FEF5E4;
      --bg-page: #F4F6FA;
      --card-bg: #FFFFFF;
      --border-color: #CBD5E1;
      --text-main: #0F172A;
      --text-muted: #64748B;
    }

    * { box-sizing: border-box; font-family: 'Segoe UI', Roboto, sans-serif; }
    body { background: var(--bg-page); margin: 0; padding: 12px; color: var(--text-main); }

    #splashScreen {
      position: fixed;
      inset: 0;
      background: #FFFFFF;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      z-index: 9999;
      transition: opacity 0.45s ease, visibility 0.45s ease;
    }
    #splashScreen.hide { opacity: 0; visibility: hidden; pointer-events: none; }

    .splash-logo {
      display: flex;
      flex-direction: column;
      align-items: center;
      animation: splashPop 0.7s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }
    @keyframes splashPop {
      0% { opacity: 0; transform: scale(0.88) translateY(8px); }
      100% { opacity: 1; transform: scale(1) translateY(0); }
    }

    .splash-bar { width: 140px; height: 4px; background: #E2E8F0; border-radius: 99px; overflow: hidden; margin-top: 16px; }
    .splash-bar-fill { width: 100%; height: 100%; background: linear-gradient(90deg, var(--plb-navy), var(--plb-gold)); transform-origin: left; animation: loadBar 0.9s ease-in-out forwards; }
    @keyframes loadBar { 0% { transform: scaleX(0); } 100% { transform: scaleX(1); } }

    .app-wrap { max-width: 780px; margin: 0 auto; display: flex; flex-direction: column; gap: 16px; opacity: 0; transform: translateY(10px); transition: opacity 0.45s ease, transform 0.45s ease; }
    .app-wrap.show { opacity: 1; transform: translateY(0); }

    .card { background: var(--card-bg); border-radius: 14px; overflow: hidden; box-shadow: 0 8px 24px rgba(11, 37, 89, 0.08); }
    .header { background: var(--plb-navy); color: #FFFFFF; padding: 15px 18px; display: flex; align-items: center; justify-content: space-between; gap: 12px; border-bottom: 4px solid var(--plb-gold); }
    .brand-wrap { display: flex; align-items: center; gap: 12px; }
    .brand-box { background: #FFFFFF; padding: 6px 10px; border-radius: 8px; display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
    .header-title h1 { margin: 0; font-size: 17px; font-weight: 700; }
    .header-title p { margin: 2px 0 0; font-size: 11px; color: var(--plb-gold); font-weight: 600; letter-spacing: 0.5px; }

    .body-pad { padding: 16px; }
    label { display: block; font-size: 13px; font-weight: 600; margin-bottom: 5px; color: var(--plb-navy); }
    textarea, input, select { width: 100%; padding: 10px 12px; border: 1px solid var(--border-color); border-radius: 8px; font-size: 14px; margin-bottom: 12px; background: #FFFFFF; color: var(--text-main); }
    textarea:focus, input:focus, select:focus { outline: none; border-color: var(--plb-navy); box-shadow: 0 0 0 3px rgba(245, 166, 35, 0.25); }
    .wa-box { background: #F8FAFC; border: 2px dashed var(--plb-navy); min-height: 125px; font-family: monospace; font-size: 13px; }

    .preview-box { background: #F8FAFC; border: 1px solid #E2E8F0; padding: 14px; border-radius: 10px; }
    .badge { display: inline-block; background: var(--plb-gold-soft); color: var(--plb-navy); border: 1px solid var(--plb-gold); padding: 4px 12px; border-radius: 20px; font-size: 12px; font-weight: 700; margin-bottom: 12px; }
    .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    @media (max-width: 600px) { .grid { grid-template-columns: 1fr; } }

    .btn-row { display: flex; gap: 10px; margin-top: 4px; flex-wrap: wrap; }
    button { padding: 11px 15px; border: none; border-radius: 8px; font-size: 14px; font-weight: 700; cursor: pointer; }
    .btn-primary { background: var(--plb-gold); color: var(--plb-navy-dark); flex: 1; }
    .btn-primary:hover { background: var(--plb-gold-hover); }
    .btn-secondary { background: #E2E8F0; color: var(--plb-navy); }
    .btn-navy { background: var(--plb-navy); color: #FFFFFF; }

    .alert { padding: 11px 13px; border-radius: 8px; margin-top: 12px; font-size: 13px; font-weight: 600; display: none; background: #DCFCE7; color: #166534; border: 1px solid #86EFAC; }

    .stats-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; margin-bottom: 14px; }
    @media (max-width: 600px) { .stats-grid { grid-template-columns: repeat(2, 1fr); } }
    .stat-box { background: #F8FAFC; border: 1px solid #E2E8F0; border-left: 4px solid var(--plb-navy); border-radius: 10px; padding: 10px 12px; }
    .stat-box.gold { border-left-color: var(--plb-gold); }
    .stat-num { font-size: 20px; font-weight: 800; color: var(--plb-navy); }
    .stat-label { font-size: 11px; color: var(--text-muted); font-weight: 600; }

    .chart-section-title { margin: 0 0 6px; font-size: 16px; font-weight: 800; color: var(--plb-navy); }
    .chart-sub { margin: 0 0 14px; font-size: 12px; color: var(--text-muted); }
    .chart-card { background: #F8FAFC; border: 1px solid #E2E8F0; border-radius: 12px; padding: 14px; margin-bottom: 14px; }
    .chart-card h3 { margin: 0 0 10px; font-size: 14px; color: var(--plb-navy); }
    .chart-canvas-wrap { position: relative; height: 230px; width: 100%; }

    .history-list { display: flex; flex-direction: column; gap: 8px; max-height: 260px; overflow-y: auto; }
    .history-item { background: #F8FAFC; border: 1px solid #E2E8F0; border-radius: 10px; padding: 10px 12px; font-size: 13px; }
    .history-top { display: flex; justify-content: space-between; font-weight: 700; color: var(--plb-navy); margin-bottom: 4px; }
    .history-meta { font-size: 12px; color: var(--text-muted); }
  </style>
</head>
<body>

  <div id="splashScreen">
    <div class="splash-logo">
      <svg width="150" height="92" viewBox="0 0 180 110" xmlns="http://www.w3.org/2000/svg">
        <path d="M25 8h52v34H45v30H25z" fill="#F5A623"/>
        <path d="M52 44h102v36H78v-14h52V58H78z" fill="#0B2559"/>
        <polygon points="45,42 77,42 45,72" fill="#0B2559"/>
        <text x="90" y="96" text-anchor="middle" font-size="18" font-weight="900" font-family="Arial, sans-serif">
          <tspan fill="#0B2559">PLB </tspan><tspan fill="#F5A623">NET</tspan>
        </text>
        <text x="90" y="108" text-anchor="middle" font-size="7.5" font-weight="700" fill="#0B2559" letter-spacing="0.6">
          INTERNET CHANGE YOUR LIFE
        </text>
      </svg>
      <div class="splash-bar"><div class="splash-bar-fill"></div></div>
    </div>
  </div>

  <div class="app-wrap" id="mainApp">
    <!-- BAGIAN 1: INPUT & AUTO-PARSE WA -->
    <div class="card">
      <div class="header">
        <div class="brand-wrap">
          <div class="brand-box">
            <svg width="44" height="28" viewBox="0 0 180 82" xmlns="http://www.w3.org/2000/svg">
              <path d="M20 4h56v36H42v36H20z" fill="#F5A623"/>
              <path d="M50 44h110v32H76v-12h58V56H76z" fill="#0B2559"/>
              <polygon points="42,40 76,40 42,74" fill="#0B2559"/>
            </svg>
          </div>
          <div class="header-title">
            <h1>Aplikasi Rekap PLB NET</h1>
            <p>INTERNET CHANGE YOUR LIFE</p>
          </div>
        </div>
      </div>

      <div class="body-pad">
        <label for="rawWa">1. Tempel Laporan dari WhatsApp:</label>
        <textarea id="rawWa" class="wa-box" placeholder="Tempel teks laporan Maintenance, PSB, After Sales, atau Pelabelan ODP..." oninput="parseWaText()"></textarea>

        <div class="preview-box">
          <span class="badge" id="detectedBadge">Menunggu Teks WA...</span>

          <div class="grid">
            <div>
              <label>Jenis Pekerjaan</label>
              <select id="jenisLayanan" onchange="updateBadgeManual()">
                <option value="Maintenance">Maintenance</option>
                <option value="PSB">PSB</option>
                <option value="After Sales">After Sales</option>
                <option value="Taging">Taging (Pelabelan ODP)</option>
              </select>
            </div>
            <div>
              <label>Tanggal</label>
              <input type="text" id="tanggal" placeholder="Contoh: 01/12/2026">
            </div>
          </div>

          <div class="grid">
            <div>
              <label>ID Pelanggan / Ticket / ODP</label>
              <input type="text" id="idPelanggan" placeholder="CID | Ticket / ID ODP">
            </div>
            <div>
              <label>Nama Pelanggan / Keterangan</label>
              <input type="text" id="namaPelanggan" placeholder="Nama pelanggan">
            </div>
          </div>

          <div class="grid">
            <div>
              <label>Detail Aktivitas</label>
              <input type="text" id="detailAktivitas" placeholder="Misal: Setting ppoe / Hanya kunjungan">
            </div>
            <div>
              <label>Kendala</label>
              <input type="text" id="kendala" list="kendalaList" placeholder="Pilih atau ketik kendala">
              <datalist id="kendalaList">
                <option value="Perubahan vlan">
                <option value="ONT Error">
                <option value="Fo cut">
                <option value="Double ppoe">
                <option value="Relokasi ONT">
                <option value="Redaman tinggi">
                <option value="ONT Error & perubahan vlan">
                <option value="Gangguan massal">
                <option value="Used ONT">
                <option value="Internet tidak konek">
                <option value="penarikan pop himpul">
                <option value="-">
              </datalist>
            </div>
          </div>

          <label>Action / Catatan</label>
          <input type="text" id="action" placeholder="Tindakan yang dilakukan">

          <div class="btn-row">
            <button type="button" class="btn-secondary" onclick="resetForm()">Reset</button>
            <button type="button" class="btn-primary" onclick="tambahLaporan()">Simpan ke Rekap</button>
          </div>

          <div id="alertBox" class="alert"></div>
        </div>
      </div>
    </div>

    <!-- BAGIAN 2: RIWAYAT LAPORAN -->
    <div class="card">
      <div class="body-pad">
        <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; margin-bottom:10px; flex-wrap:wrap;">
          <h2 class="chart-section-title" style="margin:0;">Riwayat Laporan Tersimpan</h2>
          <div class="btn-row" style="margin:0;">
            <button type="button" class="btn-navy" style="padding:8px 12px; font-size:12px;" onclick="salinRekapTeks()">Salin Teks Rekap</button>
            <button type="button" class="btn-secondary" style="padding:8px 12px; font-size:12px;" onclick="hapusSemuaData()">Hapus Semua</button>
          </div>
        </div>
        <div id="historyList" class="history-list"></div>
      </div>
    </div>

    <!-- BAGIAN 3: HALAMAN AKHIR DIAGRAM REKAP -->
    <div class="card" id="halamanDiagram">
      <div class="body-pad">
        <h2 class="chart-section-title">Rekap Akhir & Diagram Kinerja</h2>
        <p class="chart-sub">Otomatis terhitung dari seluruh laporan PLB NET yang tersimpan di aplikasi ini.</p>

        <div class="stats-grid">
          <div class="stat-box gold">
            <div class="stat-num" id="totalAll">0</div>
            <div class="stat-label">Total Laporan</div>
          </div>
          <div class="stat-box">
            <div class="stat-num" id="totalMaint">0</div>
            <div class="stat-label">Maintenance</div>
          </div>
          <div class="stat-box gold">
            <div class="stat-num" id="totalPsb">0</div>
            <div class="stat-label">PSB</div>
          </div>
          <div class="stat-box">
            <div class="stat-num" id="totalOther">0</div>
            <div class="stat-label">After Sales & ODP</div>
          </div>
        </div>

        <div class="chart-card">
          <h3>1. Diagram Lingkaran — Persentase Jenis Pekerjaan</h3>
          <div class="chart-canvas-wrap">
            <canvas id="pieChart"></canvas>
          </div>
        </div>

        <div class="chart-card">
          <h3>2. Diagram Batang — Jumlah per Kategori Pekerjaan</h3>
          <div class="chart-canvas-wrap">
            <canvas id="barChart"></canvas>
          </div>
        </div>

        <div class="chart-card">
          <h3>3. Diagram Pertumbuhan Kumulatif — Total Laporan Naik dari Bawah ke Atas</h3>
          <div class="chart-canvas-wrap">
            <canvas id="growthChart"></canvas>
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    const STORAGE_KEY = 'plb_net_rekap_data_v1';
    let reports = [];
    let pieChart, barChart, growthChart;

    window.addEventListener('DOMContentLoaded', () => {
      const saved = localStorage.getItem(STORAGE_KEY);
      if (saved) {
        try { reports = JSON.parse(saved) || []; } catch (e) { reports = []; }
      }

      initCharts();
      renderAll();

      setTimeout(() => {
        document.getElementById('splashScreen').classList.add('hide');
        document.getElementById('mainApp').classList.add('show');
      }, 900);
    });

    const bulanMap = {
      'januari': '01', 'februari': '02', 'maret': '03', 'april': '04',
      'mei': '05', 'juni': '06', 'juli': '07', 'agustus': '08',
      'september': '09', 'oktober': '10', 'november': '11', 'desember': '12'
    };

    function formatTanggalIndo(str) {
      if (!str) return '';
      const clean = str.trim().toLowerCase();
      const match = clean.match(/(\d{1,2})\s+([a-z]+)\s+(\d{4})/);
      if (match && bulanMap[match[2]]) {
        return `${match[1].padStart(2, '0')}/${bulanMap[match[2]]}/${match[3]}`;
      }
      return str.trim();
    }

    function extractLine(text, regex) {
      const m = text.match(regex);
      return m && m[1] ? m[1].trim() : '';
    }

    function updateBadgeManual() {
      const val = document.getElementById('jenisLayanan').value;
      document.getElementById('detectedBadge').innerText = 'Kategori: ' + val;
    }

    function parseWaText() {
      const raw = document.getElementById('rawWa').value;
      if (!raw.trim()) return;

      const waHeader = raw.match(/\[(\d{1,2}\/\d{1,2})\s+(\d{1,2}[:.]\d{2})\]/);
      const tahunSkrg = new Date().getFullYear();
      const tglDariHeader = waHeader ? `${waHeader[1]}/${tahunSkrg}` : '';

      const lower = raw.toLowerCase();
      let jenis = 'Maintenance';
      if (lower.includes('psb broadband') || lower.includes('action report psb')) {
        jenis = 'PSB';
      } else if (lower.includes('jenis: odp') || lower.includes('jenis : odp') || lower.includes('id odp ije')) {
        jenis = 'Taging';
      } else if (lower.includes('hanya kunjungan') || lower.includes('dismantle') || lower.includes('aktif kembali') || lower.includes('an :')) {
        jenis = 'After Sales';
      }

      document.getElementById('jenisLayanan').value = jenis;
      document.getElementById('detectedBadge').innerText = 'Terdeteksi: ' + jenis;

      if (jenis === 'Maintenance' || jenis === 'PSB') {
        const ticket = extractLine(raw, /Ticket\s*:\s*([^\n\r]+)/i);
        const cid = extractLine(raw, /CID\s*:\s*([^\n\r]+)/i);
        const tglRaw = extractLine(raw, /Tanggal\s*:\s*([^\n\r]+)/i);
        const nama = extractLine(raw, /Nama\s*Pelanggan\s*:\s*([^\n\r]+)/i);
        const kendala = extractLine(raw, /Kendala\s*:\s*([^\n\r]+)/i);
        const action = extractLine(raw, /action\s*:\s*([^\n\r]+)/i);

        document.getElementById('tanggal').value = formatTanggalIndo(tglRaw) || tglDariHeader || new Date().toLocaleDateString('id-ID');
        document.getElementById('idPelanggan').value = (cid || '-') + ' | ' + (ticket || '-');
        document.getElementById('namaPelanggan').value = nama || '-';
        document.getElementById('kendala').value = jenis === 'Maintenance' ? (kendala || '-') : '-';
        document.getElementById('action').value = action || (jenis === 'PSB' ? 'Pemasangan baru' : '-');
        document.getElementById('detailAktivitas').value = jenis === 'PSB' ? 'PSB Broadband' : (action || 'Maintenance');
      } else if (jenis === 'After Sales') {
        const id = extractLine(raw, /ID\s*:\s*([^\n\r]+)/i);
        const an = extractLine(raw, /An\s*:\s*([^\n\r]+)/i);
        const ket = extractLine(raw, /Keterangan\s*:\s*([^\n\r]+)/i);
        const note = extractLine(raw, /note\s*:\s*([^\n\r]+)/i);

        document.getElementById('tanggal').value = tglDariHeader || new Date().toLocaleDateString('id-ID');
        document.getElementById('idPelanggan').value = id || '-';
        document.getElementById('namaPelanggan').value = an || '-';
        document.getElementById('detailAktivitas').value = ket || 'Hanya kunjungan';
        document.getElementById('kendala').value = '-';
        document.getElementById('action').value = note || '-';
      } else {
        const idOdp = extractLine(raw, /ID\s*ODP\s*IJE\s*Baru\s*:\s*([^\n\r]+)/i) || extractLine(raw, /ID\s*ODP\s*PLB\s*:\s*([^\n\r]+)/i);
        const splitter = extractLine(raw, /Splitter\s*:\s*([^\n\r]+)/i);
        const note = extractLine(raw, /Note\s*:\s*([^\n\r]+)/i);

        document.getElementById('tanggal').value = tglDariHeader || new Date().toLocaleDateString('id-ID');
        document.getElementById('idPelanggan').value = idOdp || '-';
        document.getElementById('namaPelanggan').value = 'Pelabelan ODP';
        document.getElementById('detailAktivitas').value = 'Pelabelan ODP';
        document.getElementById('kendala').value = '-';
        document.getElementById('action').value = `Splitter ${splitter || '-'}${note ? ' - ' + note : ''}`;
      }
    }

    function tambahLaporan() {
      const item = {
        no: reports.length + 1,
        jenisLayanan: document.getElementById('jenisLayanan').value,
        tanggal: document.getElementById('tanggal').value || new Date().toLocaleDateString('id-ID'),
        idPelanggan: document.getElementById('idPelanggan').value || '-',
        namaPelanggan: document.getElementById('namaPelanggan').value || '-',
        detailAktivitas: document.getElementById('detailAktivitas').value || '-',
        kendala: document.getElementById('kendala').value || '-',
        action: document.getElementById('action').value || '-'
      };

      reports.push(item);
      localStorage.setItem(STORAGE_KEY, JSON.stringify(reports));

      const alertBox = document.getElementById('alertBox');
      alertBox.innerText = `Laporan #${item.no} (${item.jenisLayanan}) berhasil masuk ke rekap & diagram!`;
      alertBox.style.display = 'block';

      document.getElementById('rawWa').value = '';
      renderAll();
    }

    function resetForm() {
      document.getElementById('rawWa').value = '';
      document.querySelectorAll('.preview-box input').forEach(el => el.value = '');
      document.getElementById('detectedBadge').innerText = 'Menunggu Teks WA...';
      document.getElementById('alertBox').style.display = 'none';
    }

    function hapusSemuaData() {
      if (!confirm('Hapus semua riwayat laporan di aplikasi ini?')) return;
      reports = [];
      localStorage.removeItem(STORAGE_KEY);
      renderAll();
    }

    function salinRekapTeks() {
      const counts = getCounts();
      const teks = [
        `REKAP LAPORAN KERJA PLB NET`,
        `Total Laporan: ${reports.length}`,
        `- Maintenance: ${counts.Maintenance}`,
        `- PSB: ${counts.PSB}`,
        `- After Sales: ${counts['After Sales']}`,
        `- Taging (ODP): ${counts.Taging}`
      ].join('\n');

      navigator.clipboard?.writeText(teks);
      alert('Ringkasan rekap berhasil disalin:\n\n' + teks);
    }

    function getCounts() {
      const c = { Maintenance: 0, PSB: 0, 'After Sales': 0, Taging: 0 };
      reports.forEach(r => {
        if (c[r.jenisLayanan] !== undefined) c[r.jenisLayanan]++;
      });
      return c;
    }

    function initCharts() {
      const labels = ['Maintenance', 'PSB', 'After Sales', 'Taging ODP'];
      const colors = ['#0B2559', '#F5A623', '#1E40AF', '#FBBF24'];

      pieChart = new Chart(document.getElementById('pieChart'), {
        type: 'doughnut',
        data: {
          labels,
          datasets: [{ data: [0, 0, 0, 0], backgroundColor: colors, borderWidth: 2, borderColor: '#FFFFFF' }]
        },
        options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { position: 'bottom' } } }
      });

      barChart = new Chart(document.getElementById('barChart'), {
        type: 'bar',
        data: {
          labels,
          datasets: [{ label: 'Jumlah Laporan', data: [0, 0, 0, 0], backgroundColor: colors, borderRadius: 6 }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: { legend: { display: false } },
          scales: { y: { beginAtZero: true, ticks: { precision: 0 } } }
        }
      });

      growthChart = new Chart(document.getElementById('growthChart'), {
        type: 'line',
        data: {
          labels: [],
          datasets: [{
            label: 'Akumulasi Laporan',
            data: [],
            borderColor: '#0B2559',
            backgroundColor: 'rgba(245, 166, 35, 0.28)',
            fill: true,
            tension: 0.3,
            pointBackgroundColor: '#F5A623',
            pointBorderColor: '#0B2559',
            pointRadius: 4
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          scales: { y: { beginAtZero: true, ticks: { precision: 0 } } }
        }
      });
    }

    function renderAll() {
      const counts = getCounts();
      document.getElementById('totalAll').innerText = reports.length;
      document.getElementById('totalMaint').innerText = counts.Maintenance;
      document.getElementById('totalPsb').innerText = counts.PSB;
      document.getElementById('totalOther').innerText = counts['After Sales'] + counts.Taging;

      const listEl = document.getElementById('historyList');
      if (reports.length === 0) {
        listEl.innerHTML = '<div class="history-meta">Belum ada laporan tersimpan. Tempel teks WA di atas lalu klik <b>Simpan ke Rekap</b>.</div>';
      } else {
        listEl.innerHTML = reports.slice().reverse().map(r => `
          <div class="history-item">
            <div class="history-top">
              <span>#${r.no} • ${r.jenisLayanan}</span>
              <span>${r.tanggal}</span>
            </div>
            <div class="history-meta">${r.idPelanggan} — ${r.namaPelanggan} (${r.detailAktivitas})</div>
          </div>
        `).join('');
      }

      const arr = [counts.Maintenance, counts.PSB, counts['After Sales'], counts.Taging];
      pieChart.data.datasets[0].data = arr;
      pieChart.update();

      barChart.data.datasets[0].data = arr;
      barChart.update();

      const growthLabels = reports.map((r, idx) => `#${idx + 1} (${r.tanggal})`);
      const growthValues = reports.map((_, idx) => idx + 1);
      growthChart.data.labels = growthLabels;
      growthChart.data.datasets[0].data = growthValues;
      growthChart.update();
    }
  </script>
</body>
</html>
