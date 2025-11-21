<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Profil — Revan</title>
  <meta name="description" content="Profil pribadi Revan: proyek, pengalaman, dan kontak." />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#0f172a;        /* slate-900 */
      --card:#111827;      /* gray-900 */
      --text:#e5e7eb;      /* gray-200 */
      --muted:#9ca3af;     /* gray-400 */
      --accent:#22d3ee;    /* cyan-400 */
      --accent-2:#a78bfa;  /* violet-400 */
      --link:#38bdf8;      /* sky-400 */
    }
    *{box-sizing:border-box}
    html,body{margin:0}
    body{
      font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;
      background: radial-gradient(1200px 600px at 10% 10%, #1f2937 0%, var(--bg) 40%) no-repeat, var(--bg);
      color:var(--text);
      line-height:1.6;
    }
    a{color:var(--link); text-decoration:none}
    a:hover{text-decoration:underline}
    .wrap{max-width:960px; margin:0 auto; padding:32px 20px}
    header{
      display:grid; grid-template-columns:96px 1fr; gap:20px; align-items:center; margin-bottom:28px;
    }
    .avatar{
      width:96px; height:96px; border-radius:50%; border:2px solid rgba(255,255,255,.1);
      background:linear-gradient(135deg,var(--accent),var(--accent-2));
      display:flex; align-items:center; justify-content:center; color:#0b1020; font-weight:700; font-size:26px;
      box-shadow:0 8px 24px rgba(34,211,238,.15);
    }
    .title h1{margin:0; font-size:28px}
    .title p{margin:6px 0 0; color:var(--muted)}
    nav{
      display:flex; gap:14px; flex-wrap:wrap; margin:18px 0 8px;
    }
    .pill{
      display:inline-flex; gap:8px; align-items:center; padding:8px 12px; border-radius:999px;
      background:#0b1220; border:1px solid rgba(255,255,255,.08); color:var(--text); font-size:14px;
    }
    .grid{display:grid; grid-template-columns:1fr; gap:16px}
    @media(min-width:800px){ .grid{grid-template-columns:1.1fr .9fr} }
    section.card{
      background:linear-gradient(180deg, rgba(255,255,255,.03), rgba(255,255,255,.01));
      border:1px solid rgba(255,255,255,.08); border-radius:16px; padding:20px;
      box-shadow:0 10px 30px rgba(0,0,0,.25);
    }
    section.card h2{margin:0 0 10px; font-size:20px}
    ul.clean{list-style:none; padding:0; margin:0}
    ul.clean li{padding:10px 0; border-top:1px dashed rgba(255,255,255,.08)}
    ul.clean li:first-child{border-top:none}
    .tags{display:flex; gap:8px; flex-wrap:wrap; margin-top:8px}
    .tag{font-size:12px; padding:6px 10px; border-radius:999px; background:#0d1324; border:1px solid rgba(255,255,255,.08); color:var(--muted)}
    .cta{
      display:flex; gap:10px; flex-wrap:wrap; margin-top:16px
    }
    .btn{
      padding:10px 14px; border-radius:10px; border:1px solid rgba(255,255,255,.08);
      background:#0b1220; color:var(--text); font-weight:600
    }
    .btn.primary{background:linear-gradient(135deg,var(--accent),var(--accent-2)); color:#0b1020}
    footer{margin:24px 0 8px; color:var(--muted); font-size:14px}
    .small{font-size:14px; color:var(--muted)}
    .mono{font-family:ui-monospace,SFMono-Regular,Menlo,Monaco,Consolas,"Liberation Mono","Courier New",monospace}
  </style>
</head>
<body>
  <main class="wrap">
    <header>
      <div class="avatar" aria-hidden="true">RV</div>
      <div class="title">
        <h1>Revan</h1>
        <p>Mentor kreatif — cerita, produksi sekolah, dan literasi digital</p>
        <nav>
          <span class="pill"><span class="mono">Bekasi Timur</span></span>
          <a class="pill" href="https://github.com/username" target="_blank" rel="noopener">GitHub</a>
          <a class="pill" href="https://linkedin.com/in/username" target="_blank" rel="noopener">LinkedIn</a>
          <a class="pill" href="mailto:email@contoh.com">Email</a>
        </nav>
      </div>
    </header>

    <div class="grid">
      <section class="card">
        <h2>Tentang saya</h2>
        <p>
          Saya membantu siswa membuat proyek film pendek yang praktis dan bermakna.
          Fokus saya: naskah yang mudah diproduksi, teamwork, dan keberanian digital.
          Saya menjembatani kreativitas dan teknis—dari visual sampai dasar jaringan.
        </p>
        <div class="tags">
          <span class="tag">Scriptwriting</span>
          <span class="tag">Rundown & shot list</span>
          <span class="tag">Produksi sekolah</span>
          <span class="tag">Digital literacy</span>
        </div>
        <div class="cta">
          <a class="btn primary" href="#proyek">Lihat proyek</a>
          <a class="btn" href="#kontak">Hubungi</a>
        </div>
      </section>

      <section class="card">
        <h2>Keahlian inti</h2>
        <ul class="clean">
          <li>
            <strong>Penulisan naskah</strong> — adaptasi dialog sesuai audiens, tempo, dan produksi siswa.
          </li>
          <li>
            <strong>Manajemen produksi</strong> — rundown, shot list, properti, dan logistik efisien.
          </li>
          <li>
            <strong>Pengembangan tema</strong> — keberanian, teamwork, literasi digital yang relatable.
          </li>
          <li>
            <strong>Teknis dasar</strong> — bridging visual design dan jaringan/IP untuk kebutuhan sekolah.
          </li>
        </ul>
      </section>
    </div>

    <section id="proyek" class="card">
      <h2>Proyek terpilih</h2>
      <ul class="clean">
        <li>
          <strong>Ksatria Digital</strong> — film pendek edukatif tentang keamanan dan empati di dunia online.
          <div class="tags">
            <span class="tag">Drama sekolah</span>
            <span class="tag">12–15 pemain</span>
            <span class="tag">Durasi 8–12 menit</span>
          </div>
          <div class="cta">
            <a class="btn" href="https://github.com/username/ksatria-digital" target="_blank" rel="noopener">Repo</a>
            <a class="btn" href="#" target="_blank" rel="noopener">Teaser</a>
          </div>
        </li>
        <li>
          <strong>Workshop Script Sprint</strong> — format kilat menyusun naskah yang siap produksi di sekolah.
          <div class="tags">
            <span class="tag">Metode</span><span class="tag">Template</span><span class="tag">Evaluasi cepat</span>
          </div>
        </li>
      </ul>
    </section>

    <section class="card">
      <h2>Publikasi & talk</h2>
      <ul class="clean">
        <li><strong>Panduan Naskah Sederhana</strong> — PDF 10 halaman untuk guru & OSIS (2024).</li>
        <li><strong>Kolaborasi Teknis</strong> — dasar IP dan jaringan untuk produksi media sekolah.</li>
      </ul>
    </section>

    <section id="kontak" class="card">
      <h2>Kontak</h2>
      <p>Terbuka untuk kolaborasi, mentoring produksi, dan pengembangan kurikulum media.</p>
      <ul class="clean">
        <li><strong>Email:</strong> <a href="mailto:email@contoh.com">email@contoh.com</a></li>
        <li><strong>GitHub:</strong> <a href="https://github.com/username" target="_blank" rel="noopener">github.com/username</a></li>
        <li><strong>LinkedIn:</strong> <a href="https://linkedin.com/in/username" target="_blank" rel="noopener">linkedin.com/in/username</a></li>
      </ul>
      <p class="small">Copyright © <span id="y"></span> Revan</p>
    </section>

    <footer>
      Dibuat dengan HTML + CSS ringan. Siap untuk GitHub Pages.
    </footer>
  </main>

  <script>
    // Tahun otomatis
    document.getElementById('y').textContent = new Date().getFullYear();
  </script>
</body>
</html>
