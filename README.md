<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Alislamiah Store — متجر التطبيقات</title>
  <link rel="icon" type="image/png" href="icon.png" />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #0b0f1a;
      --bg-card: #141b2d;
      --bg-elevated: #1a2336;
      --border: rgba(255, 255, 255, 0.08);
      --text: #f0f4ff;
      --text-muted: #8b9bb8;
      --accent: #0a84ff;
      --accent-hover: #3399ff;
      --accent-soft: rgba(10, 132, 255, 0.15);
      --success: #30d158;
      --radius: 16px;
      --shadow: 0 8px 32px rgba(0, 0, 0, 0.4);
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Cairo', system-ui, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      line-height: 1.6;
    }

    /* Header */
    .header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(11, 15, 26, 0.85);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border-bottom: 1px solid var(--border);
      padding: 14px 24px;
    }

    .header-inner {
      max-width: 1100px;
      margin: 0 auto;
      display: flex;
      align-items: center;
      gap: 20px;
    }

    .logo {
      display: flex;
      align-items: center;
      gap: 12px;
      text-decoration: none;
      color: var(--text);
      flex-shrink: 0;
    }

    .logo img {
      width: 42px;
      height: 42px;
      border-radius: 10px;
    }

    .logo-text {
      font-weight: 800;
      font-size: 1.15rem;
      letter-spacing: -0.02em;
    }

    .logo-text span {
      color: var(--accent);
    }

    /* Search */
    .search-wrap {
      flex: 1;
      max-width: 480px;
      position: relative;
    }

    .search-wrap input {
      width: 100%;
      padding: 12px 18px 12px 48px;
      background: var(--bg-elevated);
      border: 1px solid var(--border);
      border-radius: 12px;
      color: var(--text);
      font-family: inherit;
      font-size: 0.95rem;
      outline: none;
      transition: border-color 0.2s, box-shadow 0.2s;
    }

    .search-wrap input::placeholder {
      color: var(--text-muted);
    }

    .search-wrap input:focus {
      border-color: var(--accent);
      box-shadow: 0 0 0 3px var(--accent-soft);
    }

    .search-icon {
      position: absolute;
      right: 16px;
      top: 50%;
      transform: translateY(-50%);
      width: 20px;
      height: 20px;
      color: var(--text-muted);
      pointer-events: none;
    }

    /* Main */
    .main {
      max-width: 1100px;
      margin: 0 auto;
      padding: 36px 24px 80px;
    }

    .section-title {
      font-size: 1.5rem;
      font-weight: 700;
      margin-bottom: 8px;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .section-subtitle {
      color: var(--text-muted);
      font-size: 0.95rem;
      margin-bottom: 28px;
    }

    /* Hero banner */
    .hero {
      background: linear-gradient(135deg, #0a84ff 0%, #5e5ce6 50%, #bf5af2 100%);
      border-radius: 20px;
      padding: 40px 36px;
      margin-bottom: 48px;
      position: relative;
      overflow: hidden;
    }

    .hero::before {
      content: '';
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at 80% 20%, rgba(255,255,255,0.15), transparent 50%);
      pointer-events: none;
    }

    .hero h1 {
      font-size: 1.85rem;
      font-weight: 800;
      margin-bottom: 10px;
      position: relative;
    }

    .hero p {
      font-size: 1.05rem;
      opacity: 0.95;
      max-width: 520px;
      position: relative;
    }

    .hero-badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: rgba(255,255,255,0.2);
      backdrop-filter: blur(8px);
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 600;
      margin-bottom: 16px;
      position: relative;
    }

    /* App card */
    .apps-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
      gap: 24px;
    }

    .app-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 24px;
      transition: transform 0.2s, box-shadow 0.2s, border-color 0.2s;
      display: flex;
      flex-direction: column;
    }

    .app-card:hover {
      transform: translateY(-4px);
      box-shadow: var(--shadow);
      border-color: rgba(10, 132, 255, 0.35);
    }

    .app-card-header {
      display: flex;
      gap: 16px;
      margin-bottom: 16px;
    }

    .app-icon {
      width: 72px;
      height: 72px;
      border-radius: 16px;
      object-fit: cover;
      flex-shrink: 0;
      box-shadow: 0 4px 16px rgba(0,0,0,0.3);
    }

    .app-meta h3 {
      font-size: 1.15rem;
      font-weight: 700;
      margin-bottom: 4px;
    }

    .app-meta .platform {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      font-size: 0.8rem;
      color: var(--success);
      background: rgba(48, 209, 88, 0.12);
      padding: 3px 10px;
      border-radius: 6px;
      font-weight: 600;
    }

    .app-meta .developer {
      color: var(--text-muted);
      font-size: 0.85rem;
      margin-top: 6px;
    }

    .app-desc {
      color: var(--text-muted);
      font-size: 0.9rem;
      margin-bottom: 20px;
      flex: 1;
    }

    .app-actions {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 12px 22px;
      border-radius: 12px;
      font-family: inherit;
      font-size: 0.95rem;
      font-weight: 600;
      text-decoration: none;
      border: none;
      cursor: pointer;
      transition: background 0.2s, transform 0.15s;
    }

    .btn:active {
      transform: scale(0.97);
    }

    .btn-primary {
      background: var(--accent);
      color: #fff;
      flex: 1;
    }

    .btn-primary:hover {
      background: var(--accent-hover);
    }

    .btn-secondary {
      background: var(--bg-elevated);
      color: var(--text);
      border: 1px solid var(--border);
    }

    .btn-secondary:hover {
      background: #222b40;
    }

    /* Stats row */
    .stats {
      display: flex;
      gap: 20px;
      margin-top: 14px;
      padding-top: 14px;
      border-top: 1px solid var(--border);
      font-size: 0.8rem;
      color: var(--text-muted);
    }

    .stats span {
      display: flex;
      align-items: center;
      gap: 4px;
    }

    /* Footer */
    .footer {
      border-top: 1px solid var(--border);
      padding: 28px 24px;
      text-align: center;
      color: var(--text-muted);
      font-size: 0.85rem;
    }

    .footer a {
      color: var(--accent);
      text-decoration: none;
    }

    /* Empty state for search */
    .empty-state {
      display: none;
      text-align: center;
      padding: 60px 20px;
      color: var(--text-muted);
    }

    .empty-state.visible {
      display: block;
    }

    .empty-state svg {
      width: 64px;
      height: 64px;
      margin-bottom: 16px;
      opacity: 0.4;
    }

    /* Responsive */
    @media (max-width: 640px) {
      .header-inner {
        flex-wrap: wrap;
      }
      .search-wrap {
        order: 3;
        max-width: 100%;
        width: 100%;
      }
      .hero {
        padding: 28px 22px;
      }
      .hero h1 {
        font-size: 1.4rem;
      }
      .app-card-header {
        flex-direction: column;
        align-items: flex-start;
      }
    }
  </style>
</head>
<body>

  <!-- Header + Search -->
  <header class="header">
    <div class="header-inner">
      <a href="#" class="logo">
        <img src="icon.png" alt="Alislamiah Store" />
        <span class="logo-text">Alislamiah <span>Store</span></span>
      </a>
      <div class="search-wrap">
        <svg class="search-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <circle cx="11" cy="11" r="8"/>
          <path d="m21 21-4.3-4.3"/>
        </svg>
        <input
          type="search"
          id="searchInput"
          placeholder="ابحث عن التطبيقات..."
          autocomplete="off"
        />
      </div>
    </div>
  </header>

  <main class="main">
    <!-- Hero -->
    <section class="hero">
      <div class="hero-badge">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2L15.09 8.26L22 9.27L17 14.14L18.18 21.02L12 17.77L5.82 21.02L7 14.14L2 9.27L8.91 8.26L12 2Z"/></svg>
        متجر تطبيقات احترافي
      </div>
      <h1>Learn programming and build platforms</h1>
      <p>اكتشف تطبيقات أندرويد عالية الجودة — تحميل مباشر وآمن من متجر Alislamiah</p>
    </section>

    <!-- Explore apps -->
    <section>
      <h2 class="section-title">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <rect x="3" y="3" width="7" height="7" rx="1.5"/>
          <rect x="14" y="3" width="7" height="7" rx="1.5"/>
          <rect x="3" y="14" width="7" height="7" rx="1.5"/>
          <rect x="14" y="14" width="7" height="7" rx="1.5"/>
        </svg>
        Explore apps
      </h2>
      <p class="section-subtitle">For Android — تطبيقات جاهزة للتحميل المباشر</p>

      <div class="apps-grid" id="appsGrid">
        <!-- App Card -->
        <article class="app-card" data-name="alislamiah base app android programming">
          <div class="app-card-header">
            <img src="icon.png" alt="App Icon" class="app-icon" />
            <div class="app-meta">
              <h3>Alislamiah Base</h3>
              <span class="platform">
                <svg width="12" height="12" viewBox="0 0 24 24" fill="currentColor"><path d="M17.523 15.341c-.507 0-.918-.41-.918-.918s.41-.918.918-.918.918.41.918.918-.41.918-.918.918zm-11.046 0c-.507 0-.918-.41-.918-.918s.41-.918.918-.918.918.41.918.918-.41.918-.918.918zm11.405-6.52l1.997-3.46a.45.45 0 00-.164-.614.45.45 0 00-.614.164l-2.022 3.503A13.35 13.35 0 0012 7.5c-1.84 0-3.58.37-5.15.98L4.828 4.977a.45.45 0 00-.614-.164.45.45 0 00-.164.614l1.997 3.46C2.78 10.73.9 13.68.9 17.01h22.2c0-3.33-1.88-6.28-5.218-8.19z"/></svg>
                For Android
              </span>
              <p class="developer">by Alislamiah</p>
            </div>
          </div>
          <p class="app-desc">
            Learn programming and build platforms — تطبيق أساسي يساعدك على تعلّم البرمجة وبناء المنصات. تحميل مباشر وآمن.
          </p>
          <div class="app-actions">
            <a
              class="btn btn-primary"
              href="https://alislamiah.github.io/Alislamiah-_net.-store/base.apk"
              download="base.apk"
              target="_blank"
              rel="noopener"
            >
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                <path d="M21 15v4a2 2 0 01-2 2H5a2 2 0 01-2-2v-4"/>
                <polyline points="7 10 12 15 17 10"/>
                <line x1="12" y1="15" x2="12" y2="3"/>
              </svg>
              تحميل مباشر
            </a>
            <button class="btn btn-secondary" type="button" onclick="alert('الإصدار 1.0.0\nالحجم: ~135 KB\nمتوافق مع Android 5.0+')">
              التفاصيل
            </button>
          </div>
          <div class="stats">
            <span>
              <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"/></svg>
              4.8
            </span>
            <span>حجم ~135 KB</span>
            <span>مجاني</span>
          </div>
        </article>
      </div>

      <div class="empty-state" id="emptyState">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
          <circle cx="11" cy="11" r="8"/>
          <path d="m21 21-4.3-4.3"/>
        </svg>
        <p>لا توجد تطبيقات مطابقة لبحثك</p>
      </div>
    </section>
  </main>

  <footer class="footer">
    <p>© 2026 Alislamiah Store — Learn programming and build platforms</p>
    <p style="margin-top:6px">
      <a href="https://alislamiah.github.io/Alislamiah-_net.-store/base.apk">تحميل مباشر للـ APK</a>
    </p>
  </footer>

  <script>
    const searchInput = document.getElementById('searchInput');
    const appsGrid = document.getElementById('appsGrid');
    const emptyState = document.getElementById('emptyState');
    const cards = appsGrid.querySelectorAll('.app-card');

    searchInput.addEventListener('input', () => {
      const q = searchInput.value.trim().toLowerCase();
      let visible = 0;
      cards.forEach(card => {
        const name = (card.dataset.name || '') + ' ' + card.textContent;
        const match = !q || name.toLowerCase().includes(q);
        card.style.display = match ? '' : 'none';
        if (match) visible++;
      });
      emptyState.classList.toggle('visible', visible === 0);
    });
  </script>
</body>
</html>
