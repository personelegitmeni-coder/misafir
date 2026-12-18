<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="theme-color" content="#0f172a" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="İtfaiye Portal-A" />
  <meta name="mobile-web-app-capable" content="yes" />
  <title>Murat ORTAÇ İtfaiye Portal-A • Misafir Girişi</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" />
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <style>
    :root {
      --sidebar-bg: #0f172a;
      --sidebar-accent: #1e293b;
      --fire-red: #dc2626;
      --fire-red-dark: #991b1b;
      --fire-amber: #f59e0b;
      --bg-main: #f1f5f9;
      --topbar-bg: #ffffff;
      --text-dark: #0f172a;
      --text-muted: #64748b;
      --border-light: #e2e8f0;
      --sidebar-width: 264px;
      --sidebar-collapsed-width: 76px;
      --safe-top: env(safe-area-inset-top, 0px);
      --safe-bottom: env(safe-area-inset-bottom, 0px);
      --safe-left: env(safe-area-inset-left, 0px);
      --safe-right: env(safe-area-inset-right, 0px);
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      -webkit-tap-highlight-color: transparent;
    }

    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: rgba(100, 116, 139, 0.35); border-radius: 999px; }
    ::-webkit-scrollbar-thumb:hover { background: rgba(100, 116, 139, 0.6); }

    html, body {
      background-color: var(--bg-main);
      color: var(--text-dark);
      height: 100%;
      width: 100%;
      max-width: 100vw;
      overflow: hidden;
      overscroll-behavior: none;
    }

    .app-shell {
      position: fixed;
      inset: 0;
      display: flex;
      flex-direction: row;
      width: 100vw;
      max-width: 100vw;
      height: 100vh;
      height: 100dvh;
      overflow: hidden;
      z-index: 1;
    }

    button:active, .module-card:active, .ops-card:active, .call-btn:active {
      transform: scale(0.985);
    }

    /* SOL MENÜ */
    .sidebar {
      width: var(--sidebar-width);
      min-width: var(--sidebar-width);
      background-color: var(--sidebar-bg);
      color: #fff;
      display: flex;
      flex-direction: column;
      height: 100%;
      transition: width 0.25s ease, min-width 0.25s ease, transform 0.28s cubic-bezier(0.22, 1, 0.36, 1);
      z-index: 1000;
      box-shadow: 4px 0 24px rgba(0, 0, 0, 0.2);
      padding-top: var(--safe-top);
      padding-left: var(--safe-left);
    }

    .sidebar.collapsed { width: var(--sidebar-collapsed-width); min-width: var(--sidebar-collapsed-width); }
    .sidebar.collapsed .brand-title,
    .sidebar.collapsed .nav-item span,
    .sidebar.collapsed .btn-text { display: none; }
    .sidebar.collapsed .brand-header { justify-content: center; padding: 16px 10px; }
    .sidebar.collapsed .nav-item { justify-content: center; padding: 13px 0; }
    .sidebar.collapsed .call-btn,
    .sidebar.collapsed .admin-btn { padding: 11px 0; }

    .brand-header {
      padding: 16px;
      background: linear-gradient(135deg, #dc2626 0%, #7f1d1d 100%);
      display: flex;
      align-items: center;
      gap: 12px;
      border-bottom: 2px solid rgba(251, 191, 36, 0.45);
    }

    .brand-logo {
      width: 44px;
      height: 44px;
      background: #ffffff;
      color: var(--fire-red);
      border-radius: 13px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 21px;
      flex-shrink: 0;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.22);
    }

    .brand-title h1 { font-size: 15px; font-weight: 900; color: #ffffff; line-height: 1.2; white-space: nowrap; }
    .brand-title span { font-size: 11px; color: #fde047; font-weight: 700; letter-spacing: 0.8px; text-transform: uppercase; display: block; margin-top: 2px; }

    .nav-menu {
      flex: 1;
      overflow-y: auto;
      -webkit-overflow-scrolling: touch;
      padding: 12px 10px;
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    .nav-section-label {
      font-size: 10px;
      font-weight: 800;
      color: #94a3b8;
      letter-spacing: 0.7px;
      text-transform: uppercase;
      padding: 8px 12px 4px;
    }

    .sidebar.collapsed .nav-section-label { display: none; }

    .nav-item {
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 12px 14px;
      border-radius: 13px;
      color: #cbd5e1;
      font-weight: 600;
      font-size: 13px;
      cursor: pointer;
      transition: all 0.18s ease;
      border: none;
      background: transparent;
      width: 100%;
      text-align: left;
      white-space: nowrap;
      min-height: 44px;
    }

    .nav-item i { width: 22px; text-align: center; font-size: 15px; color: var(--fire-amber); flex-shrink: 0; }
    .nav-item:hover { background-color: var(--sidebar-accent); color: #ffffff; }
    .nav-item.active {
      background: linear-gradient(90deg, var(--fire-red) 0%, #b91c1c 100%);
      color: #ffffff;
      box-shadow: 0 4px 14px rgba(220, 38, 38, 0.45);
    }
    .nav-item.active i { color: #ffffff; }

    .sidebar-footer {
      padding: 12px 10px calc(12px + var(--safe-bottom)) 10px;
      border-top: 1px solid #1e293b;
      display: flex;
      flex-direction: column;
      gap: 8px;
      background: #090d16;
    }

    .call-btn {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      background: linear-gradient(135deg, #16a34a 0%, #15803d 100%);
      color: white;
      text-decoration: none;
      padding: 11px;
      border-radius: 12px;
      font-weight: 700;
      font-size: 13px;
      min-height: 44px;
      box-shadow: 0 4px 12px rgba(22, 163, 74, 0.3);
    }

    .admin-btn {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      background-color: #1e293b;
      color: #fbbf24;
      border: 1px solid #334155;
      padding: 11px;
      border-radius: 12px;
      font-weight: 700;
      font-size: 13px;
      cursor: pointer;
      min-height: 44px;
    }
    .admin-btn:hover, .admin-btn.active { background-color: #fbbf24; color: #0f172a; }

    /* ANA İÇERİK ALANI */
    .main-content {
      flex: 1;
      display: flex;
      flex-direction: column;
      height: 100%;
      width: 100%;
      min-width: 0;
      max-width: 100%;
      background-color: var(--bg-main);
      position: relative;
      overflow: hidden;
    }

    .top-bar {
      min-height: calc(54px + var(--safe-top));
      padding: calc(8px + var(--safe-top)) calc(12px + var(--safe-right)) 8px calc(12px + var(--safe-left));
      background-color: var(--topbar-bg);
      border-bottom: 1px solid var(--border-light);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      box-shadow: 0 2px 10px rgba(15, 23, 42, 0.04);
      z-index: 30;
    }

    .top-left { display: flex; align-items: center; gap: 7px; min-width: 0; flex: 1; }

    .toggle-btn {
      background: #f1f5f9;
      color: var(--text-dark);
      border: 1px solid #cbd5e1;
      width: 38px;
      height: 38px;
      border-radius: 11px;
      font-size: 15px;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .back-btn {
      background: #0f172a;
      color: #ffffff;
      border: 1px solid #0f172a;
      height: 38px;
      padding: 0 11px;
      border-radius: 11px;
      font-size: 12px;
      font-weight: 800;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 5px;
      flex-shrink: 0;
      white-space: nowrap;
    }
    .back-btn:hover { background: var(--fire-red); border-color: var(--fire-red); }

    .active-tab-badge {
      display: flex;
      align-items: center;
      gap: 7px;
      background: #fef2f2;
      border: 1px solid #fecaca;
      padding: 6px 12px;
      border-radius: 999px;
      min-width: 0;
      max-width: 100%;
    }

    .pulse-dot {
      width: 8px;
      height: 8px;
      background-color: var(--fire-red);
      border-radius: 50%;
      flex-shrink: 0;
      animation: pulseGlow 1.8s infinite;
    }

    @keyframes pulseGlow {
      0% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0.6); }
      70% { box-shadow: 0 0 0 7px rgba(220, 38, 38, 0); }
      100% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0); }
    }

    #current-page-title {
      font-size: 12.5px;
      font-weight: 800;
      color: var(--fire-red-dark);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .top-actions { display: flex; gap: 6px; flex-shrink: 0; }

    .action-btn {
      background: #ffffff;
      color: var(--text-dark);
      border: 1px solid #cbd5e1;
      padding: 7px 11px;
      border-radius: 10px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      text-decoration: none;
      white-space: nowrap;
      min-height: 36px;
    }
    .action-btn.primary-action { background: var(--fire-red); color: #ffffff; border-color: var(--fire-red); }
    .action-btn.login-redirect-action { background: #0f172a; color: #fbbf24; border-color: #0f172a; }
    .action-btn.login-redirect-action:hover { background: #b91c1c; color: #ffffff; border-color: #b91c1c; }

    /* ÜST BİLDİRİM ŞERİDİ (15 SANİYE GÖRÜNÜR) */
    #top-announcement-banner {
      display: none;
      position: relative;
      background: linear-gradient(90deg, #991b1b 0%, #dc2626 55%, #b45309 100%);
      color: #ffffff;
      padding: 10px 14px;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      z-index: 28;
      box-shadow: 0 6px 18px rgba(153, 27, 27, 0.28);
      border-bottom: 2px solid #fbbf24;
    }

    .banner-left { display: flex; align-items: center; gap: 10px; min-width: 0; flex: 1; }
    .banner-icon { width: 30px; height: 30px; border-radius: 9px; background: rgba(255, 255, 255, 0.18); color: #fde047; display: flex; align-items: center; justify-content: center; font-size: 14px; flex-shrink: 0; }
    .banner-content { min-width: 0; flex: 1; }
    .banner-tag { font-size: 10px; font-weight: 800; text-transform: uppercase; letter-spacing: 0.5px; color: #fde047; }
    .banner-text { font-size: 12.5px; font-weight: 700; color: #ffffff; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; margin-top: 1px; }
    .banner-right { display: flex; align-items: center; gap: 6px; flex-shrink: 0; }
    .banner-timer-pill { background: rgba(15, 23, 42, 0.45); border: 1px solid rgba(255, 255, 255, 0.25); color: #fde047; font-size: 11px; font-weight: 800; padding: 4px 8px; border-radius: 999px; white-space: nowrap; }
    .banner-close-btn { background: rgba(15, 23, 42, 0.35); color: #ffffff; border: none; width: 28px; height: 28px; border-radius: 8px; cursor: pointer; display: flex; align-items: center; justify-content: center; font-size: 13px; }
    .banner-progress-bar { position: absolute; left: 0; bottom: 0; height: 3px; background: #fde047; width: 100%; transition: width 1s linear; }

    /* İÇERİK GÖRÜNTÜLEYİCİ */
    .content-viewer {
      flex: 1;
      position: relative;
      width: 100%;
      max-width: 100%;
      height: 100%;
      background: var(--bg-main);
      overflow: hidden;
    }

    .view-panel {
      display: none;
      position: absolute;
      inset: 0;
      width: 100%;
      max-width: 100%;
      overflow-y: auto;
      overflow-x: hidden;
      -webkit-overflow-scrolling: touch;
      padding: 18px 16px calc(32px + var(--safe-bottom)) 16px;
      background:
        radial-gradient(circle at 95% 5%, rgba(220, 38, 38, 0.08) 0%, transparent 45%),
        radial-gradient(circle at 5% 95%, rgba(245, 158, 11, 0.08) 0%, transparent 45%),
        #f1f5f9;
      z-index: 10;
    }

    .view-panel.iframe-panel { padding: 0; overflow: hidden; background: #ffffff; }
    #home-dashboard { display: block; }

    .panel-wrapper {
      width: 100%;
      max-width: 1280px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 18px;
      min-width: 0;
    }

    /* SİTE İÇİ ÖZEL SEKME IFRAME */
    .custom-tab-shell { display: flex; flex-direction: column; width: 100%; height: 100%; }
    .custom-tab-bar { background: #ffffff; border-bottom: 1px solid var(--border-light); padding: 8px 14px; display: flex; align-items: center; justify-content: space-between; gap: 10px; flex-wrap: wrap; z-index: 12; }
    .custom-tab-url-pill { font-size: 11.5px; color: #475569; background: #f8fafc; border: 1px solid #e2e8f0; padding: 5px 10px; border-radius: 8px; max-width: 520px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; font-weight: 600; }
    .custom-tab-iframe { flex: 1; width: 100%; height: 100%; border: none; background: #ffffff; }

    /* HERO KARTI */
    .fire-hero {
      position: relative;
      background: linear-gradient(135deg, #0f172a 0%, #1e293b 48%, #7f1d1d 100%);
      border-radius: 22px;
      padding: 22px 24px;
      color: #ffffff;
      overflow: hidden;
      box-shadow: 0 18px 40px rgba(15, 23, 42, 0.22);
      border-bottom: 5px solid var(--fire-amber);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 18px;
      flex-wrap: wrap;
      width: 100%;
    }
    .hero-stripe { position: absolute; top: 0; left: 0; right: 0; height: 6px; background: repeating-linear-gradient(-45deg, #dc2626, #dc2626 14px, #f59e0b 14px, #f59e0b 28px); }
    .hero-left { display: flex; align-items: center; gap: 16px; z-index: 1; min-width: 0; flex: 1 1 320px; }
    .fire-emblem { width: 64px; height: 64px; border-radius: 19px; background: linear-gradient(145deg, #ef4444 0%, #991b1b 100%); border: 3px solid #fbbf24; display: flex; align-items: center; justify-content: center; font-size: 30px; color: #ffffff; flex-shrink: 0; box-shadow: 0 12px 26px rgba(220, 38, 38, 0.45); }
    .hero-badge { display: inline-flex; align-items: center; gap: 7px; background: rgba(251, 191, 36, 0.2); border: 1px solid rgba(251, 191, 36, 0.55); color: #fde047; padding: 4px 12px; border-radius: 999px; font-size: 11px; font-weight: 800; letter-spacing: 0.6px; text-transform: uppercase; margin-bottom: 8px; }
    .hero-badge .dot { width: 8px; height: 8px; background: #fbbf24; border-radius: 50%; box-shadow: 0 0 8px #fbbf24; }
    .hero-title { font-size: 21px; font-weight: 900; letter-spacing: -0.3px; line-height: 1.22; margin-bottom: 5px; word-break: break-word; }
    .hero-sub { font-size: 13px; color: #cbd5e1; font-weight: 500; word-break: break-word; }
    .hero-right { display: flex; align-items: center; gap: 12px; z-index: 1; flex-wrap: wrap; }
    .clock-card { background: rgba(15, 23, 42, 0.75); border: 1px solid rgba(255, 255, 255, 0.16); backdrop-filter: blur(8px); padding: 12px 18px; border-radius: 18px; text-align: right; min-width: 180px; }
    .clock-time { font-size: 23px; font-weight: 900; color: #fbbf24; letter-spacing: 1px; line-height: 1.1; }
    .clock-date { font-size: 12px; color: #e2e8f0; margin-top: 4px; font-weight: 600; }

    .section-heading { display: flex; align-items: center; justify-content: space-between; gap: 10px; flex-wrap: wrap; width: 100%; }
    .section-heading h3 { font-size: 14px; font-weight: 800; color: #0f172a; display: flex; align-items: center; gap: 8px; text-transform: uppercase; letter-spacing: 0.4px; }
    .section-heading h3 i { color: var(--fire-red); }

    /* KART IZGARASI */
    .modules-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 14px; width: 100%; }
    .module-card { background: #ffffff; border: 1px solid var(--border-light); border-radius: 19px; padding: 17px; display: flex; flex-direction: column; justify-content: space-between; gap: 12px; cursor: pointer; transition: all 0.2s ease; position: relative; overflow: hidden; text-align: left; min-width: 0; width: 100%; box-shadow: 0 4px 14px rgba(15, 23, 42, 0.04); }
    .module-card::after { content: ""; position: absolute; top: 0; left: 0; width: 5px; height: 100%; background: var(--card-accent, var(--fire-red)); }
    .module-card:hover { transform: translateY(-2px); box-shadow: 0 12px 24px rgba(15, 23, 42, 0.1); border-color: #cbd5e1; }
    .module-top { display: flex; align-items: center; justify-content: space-between; }
    .module-icon { width: 46px; height: 46px; border-radius: 14px; background: var(--card-soft, #fef2f2); color: var(--card-accent, var(--fire-red)); display: flex; align-items: center; justify-content: center; font-size: 20px; flex-shrink: 0; }
    .module-arrow { width: 30px; height: 30px; border-radius: 999px; background: #f8fafc; color: #64748b; display: flex; align-items: center; justify-content: center; font-size: 12px; flex-shrink: 0; }
    .module-card:hover .module-arrow { background: var(--card-accent, var(--fire-red)); color: #ffffff; }
    .module-info h4 { font-size: 15px; font-weight: 800; color: #0f172a; margin-bottom: 4px; word-break: break-word; }
    .module-info p { font-size: 12px; color: #64748b; line-height: 1.4; word-break: break-word; }

    .bottom-ops-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 14px; width: 100%; }
    .ops-card { background: #ffffff; border: 1px solid var(--border-light); border-radius: 18px; padding: 15px 17px; display: flex; align-items: center; gap: 14px; text-decoration: none; color: var(--text-dark); transition: all 0.2s ease; box-shadow: 0 4px 12px rgba(15, 23, 42, 0.03); min-height: 74px; min-width: 0; width: 100%; cursor: pointer; }
    .ops-card.emergency { background: linear-gradient(135deg, #16a34a 0%, #15803d 100%); color: #ffffff; border: none; }
    .ops-card.emergency small { color: #dcfce7; }
    .ops-icon { width: 44px; height: 44px; border-radius: 13px; display: flex; align-items: center; justify-content: center; font-size: 19px; flex-shrink: 0; }
    .ops-text { min-width: 0; flex: 1; }
    .ops-text strong { display: block; font-size: 13.5px; font-weight: 800; word-break: break-word; }
    .ops-text small { display: block; font-size: 11.5px; color: #64748b; margin-top: 2px; word-break: break-word; }

    /* MODÜL KARTLARI & LİSTELERİ */
    .java-card { background: #ffffff; border: 1px solid #cbd5e1; border-top: 4px solid #0f172a; border-radius: 16px; padding: 16px; box-shadow: 0 4px 14px rgba(15, 23, 42, 0.05); width: 100%; max-width: 100%; min-width: 0; }
    .java-card-header { display: flex; align-items: center; justify-content: space-between; gap: 10px; flex-wrap: wrap; padding-bottom: 10px; margin-bottom: 14px; border-bottom: 1.5px solid #e2e8f0; }
    .java-card-title { font-size: 14px; font-weight: 900; color: #0f172a; display: flex; align-items: center; gap: 8px; text-transform: uppercase; letter-spacing: 0.3px; }
    .java-card-title i { color: var(--fire-red); }
    .java-form-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; width: 100%; }
    .java-field { display: flex; flex-direction: column; min-width: 0; width: 100%; }
    .java-label { font-size: 11px; font-weight: 800; color: #334155; margin-bottom: 5px; text-transform: uppercase; letter-spacing: 0.3px; }
    .java-input, .java-select { width: 100%; min-width: 0; max-width: 100%; padding: 10px 12px; border: 1.5px solid #94a3b8; border-radius: 9px; background: #f8fafc; color: #0f172a; font-size: 13.5px; font-weight: 600; min-height: 42px; }
    .java-input:focus, .java-select:focus { outline: none; background: #ffffff; border-color: var(--fire-red); box-shadow: 0 0 0 3px rgba(220, 38, 38, 0.12); }

    .checkbox-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(165px, 1fr)); gap: 6px; background: #f8fafc; border: 1.5px solid #cbd5e1; border-radius: 10px; padding: 8px; max-height: 150px; overflow-y: auto; width: 100%; }
    .chk-item { display: flex; align-items: center; gap: 6px; background: #ffffff; border: 1px solid #e2e8f0; border-radius: 7px; padding: 6px 8px; font-size: 12px; font-weight: 700; color: #1e293b; cursor: pointer; min-width: 0; }
    .chk-item input[type="checkbox"] { width: 15px; height: 15px; accent-color: var(--fire-red); flex-shrink: 0; }
    .chk-item span { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }

    .btn-row-java { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; margin-top: 14px; }
    .j-btn { border: none; border-radius: 10px; padding: 10px 15px; font-size: 12.5px; font-weight: 800; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; gap: 6px; min-height: 40px; white-space: nowrap; text-decoration: none; }
    .j-btn-red { background: #dc2626; color: #fff; }
    .j-btn-green { background: #16a34a; color: #fff; }
    .j-btn-blue { background: #2563eb; color: #fff; }
    .j-btn-dark { background: #0f172a; color: #fff; }
    .j-btn-amber { background: #d97706; color: #fff; }
    .j-btn-light { background: #f1f5f9; color: #1e293b; border: 1px solid #cbd5e1; }
    .j-btn-sm { padding: 6px 10px; min-height: 32px; font-size: 11.5px; border-radius: 8px; }

    /* HİDRANT HARİTA */
    #hydrant-map-container { width: 100%; height: 420px; border-radius: 14px; border: 1.5px solid #cbd5e1; overflow: hidden; z-index: 1; background: #e2e8f0; }
    .hydrant-pin-marker { background: transparent; border: none; }
    .hydrant-pin-bubble { width: 28px; height: 28px; border-radius: 50% 50% 50% 0; transform: rotate(-45deg); display: flex; align-items: center; justify-content: center; border: 2.5px solid #ffffff; box-shadow: 0 4px 10px rgba(15, 23, 42, 0.35); }
    .hydrant-pin-bubble i { transform: rotate(45deg); color: #ffffff; font-size: 12px; }
    .hydrant-popup-box { font-size: 12px; line-height: 1.45; min-width: 190px; }
    .hydrant-popup-box strong { font-size: 13px; color: #0f172a; display: block; margin-bottom: 4px; }
    .hydrant-popup-btn { display: inline-flex; align-items: center; gap: 5px; margin-top: 7px; padding: 5px 9px; border-radius: 7px; border: none; cursor: pointer; background: #16a34a; color: #ffffff; font-weight: 700; font-size: 11px; }
    .hydrant-note-box { margin-top: 12px; padding: 10px 14px; border-radius: 10px; background: #f0fdf4; border: 1px solid #bbf7d0; color: #166534; font-size: 12.5px; font-weight: 700; display: flex; align-items: center; gap: 8px; }

    /* FİLTRE ÇUBUĞU */
    .filter-bar-java { display: grid; grid-template-columns: repeat(auto-fit, minmax(175px, 1fr)); gap: 8px; margin-bottom: 12px; width: 100%; }

    /* TABLO */
    .data-table-wrap { width: 100%; max-width: 100%; overflow-x: auto; -webkit-overflow-scrolling: touch; border: 1px solid #cbd5e1; border-radius: 12px; background: #ffffff; }
    table.records-table { width: 100%; border-collapse: collapse; font-size: 12px; text-align: left; }
    table.records-table th { background: #0f172a; color: #ffffff; font-weight: 800; padding: 10px 10px; border-bottom: 2px solid var(--fire-amber); white-space: nowrap; font-size: 11px; text-transform: uppercase; }
    table.records-table td { padding: 9px 10px; border-bottom: 1px solid #e2e8f0; color: #1e293b; vertical-align: top; max-width: 240px; word-wrap: break-word; }
    table.records-table tr:nth-child(even) td { background: #f8fafc; }
    table.records-table tr:hover td { background: #fef2f2; }

    /* ACİL TELEFONLAR */
    .sabit-hatlar { display: flex; flex-direction: column; gap: 9px; max-width: 560px; width: 100%; }
    .hat-kart { display: flex; align-items: center; justify-content: space-between; gap: 10px; padding: 12px 15px; border-radius: 10px; color: #ffffff; box-shadow: 0 2px 6px rgba(0,0,0,0.12); }
    .hat-bilgi { display: flex; align-items: center; gap: 10px; font-weight: 700; font-size: 13px; min-width: 0; }
    .hat-metin { word-break: break-word; }
    .btn-ara { background-color: #ffffff; color: #1e293b; padding: 6px 14px; border-radius: 7px; text-decoration: none; font-weight: 800; font-size: 12px; white-space: nowrap; flex-shrink: 0; }

    .btn-ihbar { background-color: #dc2626; }
    .btn-itfaiye { background-color: #d97706; }
    .btn-elektrik { background-color: #0284c7; }
    .btn-dogalgaz { background-color: #16a34a; }
    .btn-aksa { background-color: #ea580c; }
    .btn-afad { background-color: #c2410c; }
    .btn-altyapi { background-color: #0891b2; }
    .btn-kepce { background-color: #475569; }
    .btn-fatih { background-color: #7c3aed; }
    .btn-Mrtortc { background-color: #334155; }
    .btn-jandarma { background-color: #1e3a8a; }
    .btn-otoyol { background-color: #1d4ed8; }
    .btn-osgb { background-color: #0f766e; }

    /* ADMIN PANELİ */
    .admin-card { background: #ffffff; border: 1px solid var(--border-light); border-top: 4px solid var(--fire-red); border-radius: 18px; padding: 18px; width: 100%; }
    .admin-card h2 { font-size: 16px; font-weight: 800; color: var(--text-dark); margin-bottom: 14px; display: flex; align-items: center; gap: 8px; border-bottom: 1px solid var(--border-light); padding-bottom: 10px; }
    .info-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 10px; }
    .info-box { background: #f8fafc; padding: 12px 14px; border-radius: 12px; border: 1px solid var(--border-light); border-left: 4px solid var(--fire-red); }
    .info-box small { color: var(--text-muted); font-size: 11px; display: block; margin-bottom: 2px; }
    .badge-aktif { background: #dcfce7; color: #166534; padding: 3px 9px; border-radius: 999px; font-size: 11px; font-weight: 800; white-space: nowrap; }
    .badge-pasif { background: #fee2e2; color: #991b1b; padding: 3px 9px; border-radius: 999px; font-size: 11px; font-weight: 800; white-space: nowrap; }

    .modal-backdrop { position: fixed; inset: 0; background: rgba(15, 23, 42, 0.65); display: none; align-items: center; justify-content: center; padding: 16px; z-index: 9800; }
    .modal-box { background: #ffffff; width: 100%; max-width: 440px; border-radius: 16px; padding: 20px; text-align: center; box-shadow: 0 20px 45px rgba(0, 0, 0, 0.35); border-top: 5px solid var(--fire-red); max-height: 90vh; overflow-y: auto; }

    body.fullscreen-mode .sidebar,
    body.fullscreen-mode .top-bar,
    body.fullscreen-mode #top-announcement-banner { display: none !important; }
    body.fullscreen-mode .content-viewer { position: fixed; inset: 0; height: 100dvh; width: 100vw; z-index: 1500; }
    #exit-fullscreen-btn { display: none; position: fixed; bottom: calc(16px + var(--safe-bottom)); right: calc(16px + var(--safe-right)); z-index: 2000; background: var(--sidebar-bg); color: #fff; border: 2px solid var(--fire-amber); padding: 10px 15px; border-radius: 999px; font-size: 12.5px; font-weight: 700; cursor: pointer; align-items: center; gap: 7px; box-shadow: 0 10px 25px rgba(0, 0, 0, 0.4); }
    body.fullscreen-mode #exit-fullscreen-btn { display: flex; }
    .overlay { display: none; position: fixed; inset: 0; background: rgba(15, 23, 42, 0.62); backdrop-filter: blur(2px); z-index: 999; }

    @media (max-width: 768px) {
      .sidebar { position: fixed; left: 0; top: 0; bottom: 0; width: min(82vw, 286px); min-width: min(82vw, 286px); transform: translateX(-100%); border-top-right-radius: 22px; border-bottom-right-radius: 22px; }
      .sidebar.open { transform: translateX(0); }
      .sidebar.collapsed .brand-title,
      .sidebar.collapsed .nav-item span,
      .sidebar.collapsed .btn-text { display: inline-block; }
      .overlay.open { display: block; }
      .back-btn span { display: none; }
      .back-btn { width: 38px; padding: 0; }
      .action-btn span { display: none; }
      .action-btn { width: 36px; height: 36px; padding: 0; justify-content: center; }
      .view-panel { padding: 12px 10px calc(28px + var(--safe-bottom)) 10px; }
      .view-panel.iframe-panel { padding: 0; }
      .fire-hero { padding: 16px; border-radius: 18px; }
      .hero-title { font-size: 17.5px; }
      .fire-emblem { width: 52px; height: 52px; font-size: 24px; border-radius: 15px; }
      .clock-card { width: 100%; text-align: left; display: flex; align-items: center; justify-content: space-between; padding: 11px 14px; }
      .clock-time { font-size: 19px; }
      .modules-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 10px; }
      .module-card { padding: 13px; border-radius: 16px; gap: 8px; }
      .module-icon { width: 38px; height: 38px; font-size: 16px; border-radius: 11px; }
      .module-info h4 { font-size: 13px; }
      .module-info p { font-size: 11px; }
      .java-form-grid { grid-template-columns: minmax(0, 1fr); gap: 10px; }
      #hydrant-map-container { height: 320px; }
    }
    @media (max-width: 360px) { .modules-grid { grid-template-columns: minmax(0, 1fr); } }
  </style>
</head>
<body>

  <!-- PERSONEL SEKME İZİNLERİ DÜZENLEME MODALI -->
  <div id="permModal" class="modal-backdrop">
    <div class="modal-box" style="text-align: left;">
      <h3 style="font-size: 15px; font-weight: 800; color: #0f172a; margin-bottom: 4px;">Personel Sekme Yetkileri</h3>
      <p id="permModalPersonName" style="font-size: 12.5px; color: #dc2626; font-weight: 700; margin-bottom: 10px;"></p>
      <input type="hidden" id="permModalRowIndex" value="" />
      <div id="permModalTabsContainer" class="checkbox-grid" style="max-height: 220px; margin-bottom: 14px;"></div>
      <div style="display: flex; gap: 8px; justify-content: flex-end;">
        <button type="button" class="j-btn j-btn-green" onclick="savePersonnelPermissions()"><i class="fa-solid fa-check"></i> Yetkileri Kaydet</button>
        <button type="button" class="j-btn j-btn-light" onclick="closePermModal()">Kapat</button>
      </div>
    </div>
  </div>

  <button id="exit-fullscreen-btn" onclick="toggleFullscreenMode()">
    <i class="fa-solid fa-compress"></i> Menüyü Göster
  </button>

  <div class="overlay" id="sidebar-overlay" onclick="handleMenuToggle()"></div>

  <div class="app-shell">
    <aside class="sidebar" id="sidebar">
      <div class="brand-header">
        <div class="brand-logo"><i class="fa-solid fa-fire-flame-curved"></i></div>
        <div class="brand-title">
          <h1>Murat ORTAÇ</h1>
          <span>İtfaiye Portal-A</span>
        </div>
      </div>

      <nav class="nav-menu" id="nav-menu"></nav>

      <div class="sidebar-footer">
        <a href="tel:05323943946" class="call-btn" title="Murat Amiri Ara">
          <i class="fa-solid fa-phone-volume"></i> <span class="btn-text">Murat Amiri Ara</span>
        </a>
        <button class="admin-btn" id="admin-nav-btn" onclick="openAdminSection()" title="Admin Paneli">
          <i class="fa-solid fa-shield-halved"></i> <span class="btn-text">ADMIN PANELİ</span>
        </button>
      </div>
    </aside>

    <main class="main-content">
      <header class="top-bar">
        <div class="top-left">
          <button type="button" class="toggle-btn" onclick="handleMenuToggle()" title="Sol Menüyü Daralt / Aç">
            <i class="fa-solid fa-bars-staggered"></i>
          </button>
          <button type="button" class="back-btn" id="btn-back" onclick="goToPreviousPage()" title="Bir Önceki Sayfaya Geri Dön">
            <i class="fa-solid fa-arrow-left"></i> <span>Geri Dön</span>
          </button>
          <div class="active-tab-badge">
            <span class="pulse-dot"></span>
            <span id="current-page-title">ANA EKRAN</span>
          </div>
        </div>
        <div class="top-actions" id="top-right-actions">
          <a href="https://personelegitmeni-coder.github.io/mrtortc/" class="action-btn login-redirect-action" title="Şifreli Ekrana Giriş">
            <i class="fa-solid fa-lock"></i> <span>Şifreli Ekrana Giriş</span>
          </a>
          <button type="button" class="action-btn" onclick="syncAllFromSheet(true)" title="Google Sheet ile Senkronize Et">
            <i class="fa-solid fa-rotate"></i> <span>Senkronize</span>
          </button>
          <button type="button" class="action-btn primary-action" onclick="toggleFullscreenMode()" title="Tüm Ekrana Yay">
            <i class="fa-solid fa-expand"></i> <span>Geniş Ekran</span>
          </button>
        </div>
      </header>

      <!-- ÜST BİLDİRİM ŞERİDİ (15 SANİYE) -->
      <div id="top-announcement-banner">
        <div class="banner-left">
          <div class="banner-icon"><i class="fa-solid fa-bullhorn"></i></div>
          <div class="banner-content">
            <div class="banner-tag"><i class="fa-solid fa-bell"></i> YENİ DUYURU • VARDİYA AMİRİ MURAT ORTAÇ</div>
            <div class="banner-text" id="banner-announcement-text">Duyuru yükleniyor...</div>
          </div>
        </div>
        <div class="banner-right">
          <span class="banner-timer-pill" id="banner-countdown">15 sn</span>
          <button type="button" class="banner-close-btn" onclick="hideTopAnnouncementBanner()" title="Bildirimi Kapat">
            <i class="fa-solid fa-xmark"></i>
          </button>
        </div>
        <div class="banner-progress-bar" id="banner-progress-bar"></div>
      </div>

      <div class="content-viewer">
        <!-- 1. ANA EKRAN KARTLARI -->
        <div id="home-dashboard" class="view-panel">
          <div class="panel-wrapper">
            <section class="fire-hero">
              <div class="hero-stripe"></div>
              <div class="hero-left">
                <div class="fire-emblem"><i class="fa-solid fa-fire-flame-curved"></i></div>
                <div>
                  <div class="hero-badge"><span class="dot"></span> MİSAFİR GİRİŞİ • SALT OKUNUR GÖRÜNÜM</div>
                  <h2 class="hero-title">A Vardiyası İtfaiye Komuta & Operasyon Portalı</h2>
                  <p class="hero-sub">Vardiya Amiri <strong>Murat ORTAÇ</strong> • <span id="sync-status-label">Google Sheet Senkronizasyonu Hazır</span></p>
                </div>
              </div>
              <div class="hero-right">
                <div class="clock-card">
                  <div class="clock-time" id="live-clock">16:10:00</div>
                  <div class="clock-date" id="live-date">01.01.1988</div>
                </div>
              </div>
            </section>

            <div class="section-heading">
              <h3><i class="fa-solid fa-grid-2"></i> Operasyon Modülleri & Kartlar</h3>
            </div>
            <div class="modules-grid" id="home-modules-grid"></div>

            <div class="section-heading">
              <h3><i class="fa-solid fa-truck-fast"></i> Acil İletişim & Meteoroloji</h3>
            </div>
            <div class="bottom-ops-grid">
              <a href="tel:05323943946" class="ops-card emergency">
                <div class="ops-icon" style="background: rgba(255,255,255,0.2); color: #fff;">
                  <i class="fa-solid fa-phone-volume"></i>
                </div>
                <div class="ops-text">
                  <strong>Murat Amiri Ara (Direkt Hat)</strong>
                  <small>0532 394 39 46 • Vardiya Amiri</small>
                </div>
              </a>

              <a href="https://www.mgm.gov.tr/Meteouyari/turkiye.aspx?Gun=1" target="_blank" rel="noopener noreferrer" class="ops-card">
                <div class="ops-icon" style="background: #e0f2fe; color: #0284c7;">
                  <i class="fa-solid fa-cloud-sun-rain"></i>
                </div>
                <div class="ops-text">
                  <strong>MGM Meteorolojik Uyarılar</strong>
                  <small>Türkiye Meteorolojik Uyarı Sayfası</small>
                </div>
              </a>
            </div>
          </div>
        </div>

        <!-- 2. ACİL DURUM TELEFONLARI EKRANI -->
        <div id="emergency-phones-view" class="view-panel">
          <div class="panel-wrapper" style="max-width: 600px;">
            <div class="java-card">
              <div class="java-card-header" style="margin-bottom: 0; padding-bottom: 0; border-bottom: none;">
                <div class="java-card-title"><i class="fa-solid fa-phone-volume"></i> ACİL DURUM TELEFONLARI</div>
              </div>
            </div>
            <div class="sabit-hatlar">
              <div class="hat-kart btn-ihbar"><div class="hat-bilgi"><span>🚨</span><span class="hat-metin">AOSB İHBAR HATTI: 0322 394 39 46</span></div><a href="tel:03223943946" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-itfaiye"><div class="hat-bilgi"><span>👨‍🚒</span><span class="hat-metin">İTFAİYE VARDİYA TEL: 0552 981 63 99</span></div><a href="tel:05529816399" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-elektrik"><div class="hat-bilgi"><span>⚡</span><span class="hat-metin">ELEKTRİK VARDİYA TEL: 0533 418 14 02</span></div><a href="tel:05334181402" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-dogalgaz"><div class="hat-bilgi"><span>🔥</span><span class="hat-metin">DOĞALGAZ VARDİYA TEL: 0501 745 11 69</span></div><a href="tel:05017451169" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-aksa"><div class="hat-bilgi"><span>🔥</span><span class="hat-metin">AKSA DOĞALGAZ: 0322 394 48 28</span></div><a href="tel:03223944828" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-afad"><div class="hat-bilgi"><span>🟧</span><span class="hat-metin">AFAD: 0322 394 36 74</span></div><a href="tel:03223943674" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-jandarma"><div class="hat-bilgi"><span>🚓</span><span class="hat-metin">Suluca Jandarma Karakolu: 0322 355 31 60</span></div><a href="tel:03223553160" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-otoyol"><div class="hat-bilgi"><span>🚔</span><span class="hat-metin">AOSB Otoyol Jandarma: 0322 323 29 22</span></div><a href="tel:03223232922" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-osgb"><div class="hat-bilgi"><span>🦺</span><span class="hat-metin">Çukurova OSGB: 0322 550 05 55</span></div><a href="tel:03225500555" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-altyapi"><div class="hat-bilgi"><span>🛠️</span><span class="hat-metin">AOSB ALT YAPI BİRİMİ ABDULLAH S.: 0530 475 90 41</span></div><a href="tel:05304759041" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-kepce"><div class="hat-bilgi"><span>🚜</span><span class="hat-metin">AOSB KEPÇE RAMAZAN K.: 0530 487 14 33</span></div><a href="tel:05304871433" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-fatih"><div class="hat-bilgi"><span>👤</span><span class="hat-metin">AOSB FATİH B.: 0552 776 58 84</span></div><a href="tel:05527765884" class="btn-ara">Ara</a></div>
              <div class="hat-kart btn-Mrtortc"><div class="hat-bilgi"><span>👨‍🚒</span><span class="hat-metin">Murat Amir: 0532 394 39 46</span></div><a href="tel:05323943946" class="btn-ara">Ara</a></div>
            </div>
          </div>
        </div>

        <!-- 3. DİNAMİK MODÜL GÖRÜNÜM EKRANI -->
        <div id="module-workspace-view" class="view-panel">
          <div class="panel-wrapper" id="module-workspace-content"></div>
        </div>

        <!-- 4. SİTE İÇİ ÖZEL SEKME EKRANI (IFRAME) -->
        <div id="custom-tab-view" class="view-panel iframe-panel">
          <div class="custom-tab-shell">
            <div class="custom-tab-bar">
              <div style="display:flex;align-items:center;gap:8px;min-width:0;">
                <span class="pulse-dot"></span>
                <strong id="custom-tab-heading" style="font-size:13px;color:#0f172a;">ÖZEL SEKME</strong>
                <span class="custom-tab-url-pill" id="custom-tab-url-label"></span>
              </div>
              <div style="display:flex;gap:6px;">
                <button type="button" class="j-btn j-btn-light j-btn-sm" onclick="reloadCustomTabIframe()"><i class="fa-solid fa-rotate"></i> Yenile</button>
                <a id="custom-tab-external-link" href="#" target="_blank" rel="noopener noreferrer" class="j-btn j-btn-dark j-btn-sm"><i class="fa-solid fa-up-right-from-square"></i> Yeni Sekmede Aç</a>
              </div>
            </div>
            <iframe id="custom-tab-iframe" class="custom-tab-iframe" src="about:blank" referrerpolicy="no-referrer-when-downgrade"></iframe>
          </div>
        </div>

        <!-- 5. ADMIN PANELİ -->
        <div id="admin-view" class="view-panel">
          <div class="panel-wrapper" style="max-width: 1220px;">
            <div id="admin-login-box" class="admin-card" style="max-width: 420px; margin: 20px auto;">
              <h2><i class="fa-solid fa-user-shield"></i> Yönetici Girişi</h2>
              <div class="java-field" style="margin-bottom: 12px;">
                <label class="java-label">Admin Kullanıcı Adı (TC)</label>
                <input type="text" id="admin-user" class="java-input" inputmode="numeric" placeholder="12544424006" />
              </div>
              <div class="java-field" style="margin-bottom: 14px;">
                <label class="java-label">Admin Şifresi</label>
                <input type="password" id="admin-pass" class="java-input" placeholder="Şifreniz..." onkeypress="if(event.key==='Enter') loginAdmin()" />
              </div>
              <button type="button" class="j-btn j-btn-red" style="width: 100%;" onclick="loginAdmin()">
                <i class="fa-solid fa-right-to-bracket"></i> PANELİ AÇ
              </button>
              <p id="admin-login-error" style="color: #dc2626; font-size: 12.5px; font-weight: 700; margin-top: 10px; display: none;">Kullanıcı adı veya şifre hatalı!</p>
            </div>

            <div id="admin-dashboard" style="display: none; flex-direction: column; gap: 16px;">
              <div class="admin-card">
                <div style="display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid var(--border-light); padding-bottom: 10px; margin-bottom: 14px; flex-wrap: wrap; gap: 8px;">
                  <h2 style="border: none; margin: 0; padding: 0;"><i class="fa-solid fa-id-card-clip"></i> Yönetici Bilgileri</h2>
                  <button type="button" class="j-btn j-btn-dark j-btn-sm" onclick="logoutAdmin()"><i class="fa-solid fa-power-off"></i> Çıkış Yap</button>
                </div>
                <div class="info-grid">
                  <div class="info-box"><small>Yönetici Adı / Ünvan</small><strong>Murat ORTAÇ - Vardiya Amiri</strong></div>
                  <div class="info-box"><small>Admin Kullanıcı TC</small><strong>12544424006</strong></div>
                  <div class="info-box"><small>Admin Şifresi</small><strong>394397</strong></div>
                  <div class="info-box"><small>E-Posta Adresi</small><strong>personelegitmeni@gmail.com</strong></div>
                </div>
              </div>

              <div class="admin-card">
                <h2><i class="fa-solid fa-folder-plus"></i> Sol Menü Sekme & Link Yönetimi (Site İçi Görünüm)</h2>
                <form id="customTabForm" onsubmit="saveCustomTab(event)">
                  <input type="hidden" id="edit-custom-tab-id" value="" />
                  <div class="java-form-grid">
                    <div class="java-field"><label class="java-label">Sekme Adı</label><input type="text" id="custom-tab-title" class="java-input" placeholder="Örn: Vardiya Çizelgesi / BYKHY Rehberi" required /></div>
                    <div class="java-field"><label class="java-label">Sekme Linki (URL)</label><input type="url" id="custom-tab-url" class="java-input" placeholder="https://..." required /></div>
                    <div class="java-field">
                      <label class="java-label">İkon Seçimi</label>
                      <select id="custom-tab-icon" class="java-select">
                        <option value="fa-link">Bağlantı İkonu</option>
                        <option value="fa-file-lines">Belge / Rapor</option>
                        <option value="fa-calendar-days">Takvim / Vardiya</option>
                        <option value="fa-map-location-dot">Harita / Bölge</option>
                        <option value="fa-shield-halved">Güvenlik / Mevzuat</option>
                        <option value="fa-table">Tablo / Sheet</option>
                      </select>
                    </div>
                    <div class="java-field">
                      <label class="java-label">Sekme Durumu</label>
                      <select id="custom-tab-status" class="java-select">
                        <option value="AKTIF">AKTIF</option>
                        <option value="PASIF">PASIF</option>
                      </select>
                    </div>
                  </div>
                  <div class="btn-row-java">
                    <button type="submit" class="j-btn j-btn-red" id="customTabSubmitBtn"><i class="fa-solid fa-plus"></i> Sekme Ekle</button>
                    <button type="button" class="j-btn j-btn-light" id="customTabCancelBtn" style="display:none;" onclick="cancelCustomTabEdit()">Vazgeç</button>
                  </div>
                </form>
                <div class="data-table-wrap" style="margin-top: 14px;">
                  <table class="records-table">
                    <thead><tr><th>#</th><th>Sekme Adı</th><th>Atanan Link</th><th>Durum</th><th>Eklenme</th><th>İşlemler</th></tr></thead>
                    <tbody id="admin-custom-tabs-tbody"></tbody>
                  </table>
                </div>
              </div>

              <div class="admin-card">
                <h2><i class="fa-solid fa-users-gear"></i> Personel Sekme Görme Yetkileri</h2>
                <div class="data-table-wrap">
                  <table class="records-table">
                    <thead><tr><th>#</th><th>ADI SOYADI</th><th>GÖREVİ</th><th>DURUM</th><th>İŞLEMLER</th></tr></thead>
                    <tbody id="admin-personnel-tbody"></tbody>
                  </table>
                </div>
              </div>

              <div class="admin-card">
                <div style="display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; border-bottom: 1px solid var(--border-light); padding-bottom: 10px; margin-bottom: 12px;">
                  <h2 style="border: none; margin: 0; padding: 0;"><i class="fa-solid fa-clock-rotate-left"></i> Giriş Kayıtları (Giris_Loglari)</h2>
                </div>
                <div class="data-table-wrap">
                  <table class="records-table">
                    <thead><tr><th>#</th><th>T.C.</th><th>Ad Soyad</th><th>Tarih</th><th>Saat</th><th>Sonuç</th><th>Cihaz</th></tr></thead>
                    <tbody id="login-logs-tbody"></tbody>
                  </table>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </main>
  </div>

  <script>
    const APPS_SCRIPT_URL = "https://script.google.com/macros/s/AKfycbwVaPC_1yIhHv-rF1xQ7s9NnW3DyCMZRLP-m1WDsl7b9LTW9e8VLsJ17r_ucEwxdi5Njg/exec";

    const ADMIN_TC = "12544424006";
    const ADMIN_PASS = "394397";

    const GUEST_TABS = [
      "ANA EKRAN", "FİRMALAR", "HİDRANT", "SUNUMLAR", "ACİL DURUM TELEFONLARI"
    ];

    const baseMenuItems = [
      { key: "ANA EKRAN", title: "ANA EKRAN", isHome: true, icon: "fa-fire-flame-curved" },
      { key: "FİRMALAR", title: "FİRMALAR", moduleKey: "Firmalar", icon: "fa-building", desc: "Firma kayıtları tablosu ve arama ekranı", accent: "#dc2626", soft: "#fef2f2" },
      { key: "HİDRANT", title: "HİDRANT", moduleKey: "Hidrant", icon: "fa-faucet-drip", desc: "Mevcut konuma en yakın 5 faal hidrant haritası", accent: "#0284c7", soft: "#f0f9ff" },
      { key: "SUNUMLAR", title: "SUNUMLAR", moduleKey: "Sunumlar", icon: "fa-person-chalkboard", desc: "Sunumlar kayıt tablosu ve arama ekranı", accent: "#7c3aed", soft: "#f5f3ff" },
      { key: "ACİL DURUM TELEFONLARI", title: "ACİL DURUM TELEFONLARI", isEmergencyPhones: true, icon: "fa-phone-volume", desc: "AOSB ihbar, vardiya, jandarma, OSGB ve birim hatları", accent: "#dc2626", soft: "#fef2f2" }
    ];

    let state = {
      settings: { adminTc: ADMIN_TC, adminPass: ADMIN_PASS },
      personnel: [],
      customTabs: [],
      logs: [],
      announcements: [],
      modules: { Firmalar: [], Hidrant: [], Sunumlar: [] }
    };

    let isAdminAuthenticated = false;
    let activeModuleKey = null;
    let activeCustomTabObj = null;
    let bannerCountdownInterval = null;
    let navigationHistory = [{ type: "tab", key: "ANA EKRAN" }];
    let isGoingBack = false;

    /* HİDRANT HARİTA DURUMU */
    let hydrantMapInstance = null;
    let hydrantMarkersLayer = null;
    let hydrantUserLayer = null;
    let hydrantMarkersByRow = {};
    let userCurrentCoords = null;

    function formatDateTR(d) {
      const date = d instanceof Date ? d : new Date(d || Date.now());
      if (isNaN(date.getTime())) return "01.01.2026";
      return `${String(date.getDate()).padStart(2, "0")}.${String(date.getMonth() + 1).padStart(2, "0")}.${date.getFullYear()}`;
    }

    function formatTimeTR(d) {
      const date = d instanceof Date ? d : new Date(d || Date.now());
      if (isNaN(date.getTime())) return "10:10";
      return `${String(date.getHours()).padStart(2, "0")}:${String(date.getMinutes()).padStart(2, "0")}`;
    }

    function normalizeDateInput(val) {
      if (val === undefined || val === null) return formatDateTR(new Date());
      if (val instanceof Date) return formatDateTR(val);
      const s = String(val).trim();
      if (!s) return formatDateTR(new Date());
      const mIso = s.match(/^(\d{4})-(\d{1,2})-(\d{1,2})(?:[T\s].*)?$/);
      if (mIso) return `${String(mIso[3]).padStart(2, "0")}.${String(mIso[2]).padStart(2, "0")}.${mIso[1]}`;
      const mSlash = s.match(/^(\d{1,2})\/(\d{1,2})\/(\d{4})(?:\s.*)?$/);
      if (mSlash) return `${String(mSlash[1]).padStart(2, "0")}.${String(mSlash[2]).padStart(2, "0")}.${mSlash[3]}`;
      const mDmy = s.match(/^(\d{1,2})\.(\d{1,2})\.(\d{4})(?:\s.*)?$/);
      if (mDmy) return `${String(mDmy[1]).padStart(2, "0")}.${String(mDmy[2]).padStart(2, "0")}.${mDmy[3]}`;
      const parsed = new Date(s.replace(/\s*\([^)]*\)\s*$/, "").trim());
      if (!isNaN(parsed.getTime())) return formatDateTR(parsed);
      return s;
    }

    function normalizeTimeInput(val) {
      if (!val) return formatTimeTR(new Date());
      const m = String(val).trim().match(/(\d{1,2}):(\d{2})/);
      return m ? `${String(m[1]).padStart(2, "0")}:${m[2]}` : String(val).trim();
    }

    function escapeHtml(str) {
      return String(str ?? "").replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/"/g, "&quot;").replace(/'/g, "&#039;");
    }

    function parseLatLng(konumStr) {
      if (!konumStr) return null;
      const matches = String(konumStr).trim().match(/-?\d+(?:[.,]\d+)?/g);
      if (!matches || matches.length < 2) return null;
      const lat = parseFloat(matches[0].replace(",", "."));
      const lng = parseFloat(matches[1].replace(",", "."));
      if (isNaN(lat) || isNaN(lng) || lat < -90 || lat > 90 || lng < -180 || lng > 180) return null;
      return { lat, lng };
    }

    function calculateDistanceKm(lat1, lon1, lat2, lon2) {
      const R = 6371;
      const toRad = deg => deg * Math.PI / 180;
      const dLat = toRad(lat2 - lat1);
      const dLon = toRad(lon2 - lon1);
      const a = Math.sin(dLat / 2) ** 2 + Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) * Math.sin(dLon / 2) ** 2;
      return R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
    }

    function getCurrentDeviceCoords() {
      return new Promise((resolve, reject) => {
        if (!navigator.geolocation) {
          reject(new Error("Tarayıcınız konum servisini desteklemiyor."));
          return;
        }
        navigator.geolocation.getCurrentPosition(
          (pos) => resolve({ lat: pos.coords.latitude, lng: pos.coords.longitude }),
          (err) => reject(err),
          { enableHighAccuracy: true, timeout: 12000, maximumAge: 0 }
        );
      });
    }

    async function navigateFromCurrentLocationToCoords(destLat, destLng) {
      const dest = `${destLat},${destLng}`;
      try {
        const cur = userCurrentCoords || await getCurrentDeviceCoords();
        window.open(`https://www.google.com/maps/dir/?api=1&origin=${encodeURIComponent(`${cur.lat},${cur.lng}`)}&destination=${encodeURIComponent(dest)}&travelmode=driving`, "_blank", "noopener,noreferrer");
      } catch (e) {
        window.open(`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(dest)}&travelmode=driving`, "_blank", "noopener,noreferrer");
      }
    }

    function normalizeExternalUrl(urlStr) {
      const raw = String(urlStr || "").trim();
      if (!raw) return "";
      if (/^https?:\/\//i.test(raw)) return raw;
      if (/^(www\.|[a-z0-9-]+\.[a-z]{2,})/i.test(raw)) return `https://${raw}`;
      return "";
    }

    function getAllMenuItems() {
      const customItems = (state.customTabs || [])
        .filter(ct => String(ct.status || "AKTIF").toUpperCase() === "AKTIF" && ct.title && ct.url)
        .map(ct => ({ key: "CUSTOM_" + ct.id, title: ct.title, isCustomTab: true, customTabObj: ct, icon: ct.icon || "fa-link", desc: ct.url, accent: "#2563eb", soft: "#eff6ff" }));
      return baseMenuItems.concat(customItems);
    }

    function getPermissionTabChoices() {
      return GUEST_TABS.concat((state.customTabs || []).map(ct => ct.title).filter(Boolean));
    }

    function hasBackend() { return typeof APPS_SCRIPT_URL === "string" && APPS_SCRIPT_URL.trim().startsWith("https://"); }

    async function apiGet(params) {
      const q = new URLSearchParams(Object.assign({}, params, { t: Date.now() })).toString();
      const res = await fetch(`${APPS_SCRIPT_URL}?${q}`, { method: "GET" });
      return await res.json();
    }

    async function apiPost(payload) {
      const enriched = Object.assign({}, payload, {
        sessionTc: isAdminAuthenticated ? ADMIN_TC : "",
        sessionRole: isAdminAuthenticated ? "ADMIN" : "GUEST"
      });
      const res = await fetch(APPS_SCRIPT_URL, {
        method: "POST",
        headers: { "Content-Type": "text/plain;charset=utf-8" },
        body: JSON.stringify(enriched)
      });
      return await res.json();
    }

    function applyServerData(data) {
      if (!data || !data.ok) return;
      if (data.settings) state.settings = Object.assign({}, state.settings, data.settings);
      if (Array.isArray(data.personnel)) state.personnel = data.personnel;
      if (Array.isArray(data.customTabs)) state.customTabs = data.customTabs;
      if (Array.isArray(data.logs)) state.logs = data.logs;
      if (Array.isArray(data.announcements)) state.announcements = data.announcements;
      if (data.modules && typeof data.modules === "object") {
        ["Firmalar", "Hidrant", "Sunumlar"].forEach(k => {
          if (Array.isArray(data.modules[k])) state.modules[k] = data.modules[k];
        });
      }
      renderMenu();
      renderHomeCards();
      if (isAdminAuthenticated) renderAdminPanel();
      if (activeModuleKey) renderModuleWorkspace(activeModuleKey);
    }

    async function syncAllFromSheet(showBannerIfNew) {
      const lbl = document.getElementById("sync-status-label");
      if (!hasBackend()) {
        if (lbl) lbl.innerText = "Yerel Mod • Google Sheet URL Bağlı";
        renderMenu(); renderHomeCards();
        return;
      }
      try {
        if (lbl) lbl.innerText = "Google Sheet Senkronize Ediliyor...";
        const data = await apiGet({ action: "bootstrap", tc: isAdminAuthenticated ? ADMIN_TC : "", role: isAdminAuthenticated ? "ADMIN" : "GUEST" });
        if (data && data.ok) {
          applyServerData(data);
          if (lbl) lbl.innerText = `Google Sheet Senkronize (${formatTimeTR(new Date())})`;
          if (state.announcements.length > 0) {
            const latest = state.announcements[0];
            const lastId = sessionStorage.getItem("portal_last_banner_id");
            if (showBannerIfNew || String(latest.id) !== String(lastId)) {
              sessionStorage.setItem("portal_last_banner_id", String(latest.id));
              showTopAnnouncementBanner(latest);
            }
          }
        }
      } catch (e) {
        if (lbl) lbl.innerText = "Bağlantı Bekleniyor";
      }
    }

    window.onload = async function() {
      startLiveClock();
      renderMenu();
      renderHomeCards();
      openTabByKey("ANA EKRAN", true);
      await syncAllFromSheet(false);
    };

    function startLiveClock() {
      function tick() {
        const now = new Date();
        const clockEl = document.getElementById("live-clock");
        const dateEl = document.getElementById("live-date");
        if (clockEl) clockEl.innerText = `${String(now.getHours()).padStart(2, "0")}:${String(now.getMinutes()).padStart(2, "0")}:${String(now.getSeconds()).padStart(2, "0")}`;
        if (dateEl) dateEl.innerText = formatDateTR(now);
      }
      tick();
      setInterval(tick, 1000);
    }

    function renderMenu() {
      const nav = document.getElementById("nav-menu");
      if (!nav) return;
      nav.innerHTML = "";
      let customLabelAdded = false;
      getAllMenuItems().forEach(item => {
        if (item.isCustomTab && !customLabelAdded) {
          const lbl = document.createElement("div");
          lbl.className = "nav-section-label";
          lbl.innerText = "Özel Bağlantı Sekmeleri";
          nav.appendChild(lbl);
          customLabelAdded = true;
        }
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = "nav-item";
        btn.setAttribute("data-tab-key", item.key);
        btn.title = item.title;
        btn.innerHTML = `<i class="fa-solid ${item.icon}"></i> <span>${escapeHtml(item.title)}</span>`;
        btn.onclick = () => {
          openTabByKey(item.key);
          if (window.innerWidth <= 768) {
            document.getElementById("sidebar").classList.remove("open");
            document.getElementById("sidebar-overlay").classList.remove("open");
          }
        };
        nav.appendChild(btn);
      });
      highlightActiveNav();
    }

    function highlightActiveNav(isAdmin = false) {
      const curKey = document.getElementById("current-page-title").getAttribute("data-active-key") || "ANA EKRAN";
      document.querySelectorAll(".nav-item").forEach(btn => btn.classList.toggle("active", !isAdmin && btn.getAttribute("data-tab-key") === curKey));
      document.getElementById("admin-nav-btn").classList.toggle("active", !!isAdmin);
    }

    function renderHomeCards() {
      const grid = document.getElementById("home-modules-grid");
      if (!grid) return;
      grid.innerHTML = "";
      getAllMenuItems().forEach(item => {
        if (item.isHome) return;
        const card = document.createElement("button");
        card.type = "button";
        card.className = "module-card";
        card.style.setProperty("--card-accent", item.accent || "#dc2626");
        card.style.setProperty("--card-soft", item.soft || "#fef2f2");
        card.innerHTML = `
          <div class="module-top"><div class="module-icon"><i class="fa-solid ${item.icon}"></i></div><div class="module-arrow"><i class="fa-solid fa-arrow-right"></i></div></div>
          <div class="module-info"><h4>${escapeHtml(item.title)}</h4><p>${escapeHtml(item.desc || "")}</p></div>
        `;
        card.onclick = () => openTabByKey(item.key);
        grid.appendChild(card);
      });
    }

    function openTabByKey(key, skipHistory = false) {
      const allItems = getAllMenuItems();
      const item = allItems.find(m => m.key === key) || allItems[0];

      if (!skipHistory && !isGoingBack) {
        const last = navigationHistory[navigationHistory.length - 1];
        if (!last || last.type !== "tab" || last.key !== item.key) navigationHistory.push({ type: "tab", key: item.key });
      }

      document.querySelectorAll(".view-panel").forEach(v => v.style.display = "none");
      const titleEl = document.getElementById("current-page-title");
      titleEl.innerText = item.title;
      titleEl.setAttribute("data-active-key", item.key);
      highlightActiveNav(false);

      if (item.isHome) {
        activeModuleKey = null; activeCustomTabObj = null;
        document.getElementById("home-dashboard").style.display = "block";
      } else if (item.isEmergencyPhones) {
        activeModuleKey = null; activeCustomTabObj = null;
        document.getElementById("emergency-phones-view").style.display = "block";
      } else if (item.isCustomTab && item.customTabObj) {
        activeModuleKey = null; activeCustomTabObj = item.customTabObj;
        document.getElementById("custom-tab-view").style.display = "block";
        document.getElementById("custom-tab-heading").innerText = item.customTabObj.title;
        document.getElementById("custom-tab-url-label").innerText = item.customTabObj.url;
        document.getElementById("custom-tab-external-link").href = item.customTabObj.url;
        document.getElementById("custom-tab-iframe").src = item.customTabObj.url;
      } else if (item.moduleKey) {
        activeModuleKey = item.moduleKey;
        activeCustomTabObj = null;
        document.getElementById("module-workspace-view").style.display = "block";
        renderModuleWorkspace(item.moduleKey);
      }
    }

    function reloadCustomTabIframe() {
      if (!activeCustomTabObj || !activeCustomTabObj.url) return;
      document.getElementById("custom-tab-iframe").src = "about:blank";
      setTimeout(() => { document.getElementById("custom-tab-iframe").src = activeCustomTabObj.url; }, 60);
    }

    function openAdminSection() {
      if (!isGoingBack) {
        const last = navigationHistory[navigationHistory.length - 1];
        if (!last || last.type !== "admin") navigationHistory.push({ type: "admin" });
      }
      activeModuleKey = null; activeCustomTabObj = null;
      document.querySelectorAll(".view-panel").forEach(v => v.style.display = "none");
      const titleEl = document.getElementById("current-page-title");
      titleEl.innerText = "ADMIN PANELİ";
      titleEl.setAttribute("data-active-key", "ADMIN");
      highlightActiveNav(true);
      document.getElementById("admin-view").style.display = "block";
      if (isAdminAuthenticated) renderAdminPanel();
      if (window.innerWidth <= 768) {
        document.getElementById("sidebar").classList.remove("open");
        document.getElementById("sidebar-overlay").classList.remove("open");
      }
    }

    function goToPreviousPage() {
      if (navigationHistory.length > 1) {
        navigationHistory.pop();
        const prev = navigationHistory[navigationHistory.length - 1];
        isGoingBack = true;
        try {
          if (prev.type === "admin") openAdminSection();
          else openTabByKey(prev.key);
        } finally { isGoingBack = false; }
        return;
      }
      openTabByKey("ANA EKRAN");
    }

    function handleMenuToggle() {
      const sidebar = document.getElementById("sidebar");
      const overlay = document.getElementById("sidebar-overlay");
      if (window.innerWidth <= 768) { sidebar.classList.toggle("open"); overlay.classList.toggle("open"); }
      else { sidebar.classList.toggle("collapsed"); }
    }

    function toggleFullscreenMode() {
      document.body.classList.toggle("fullscreen-mode");
      if (activeModuleKey === "Hidrant" && hydrantMapInstance) {
        setTimeout(() => hydrantMapInstance.invalidateSize(), 180);
      }
    }

    function showTopAnnouncementBanner(ann) {
      const banner = document.getElementById("top-announcement-banner");
      const textEl = document.getElementById("banner-announcement-text");
      const countEl = document.getElementById("banner-countdown");
      const barEl = document.getElementById("banner-progress-bar");
      if (!banner || !ann) return;
      if (bannerCountdownInterval) clearInterval(bannerCountdownInterval);
      textEl.innerText = ann.content ? `${ann.title}: ${ann.content}` : ann.title;
      let rem = 15; countEl.innerText = `${rem} sn`;
      barEl.style.transition = "none"; barEl.style.width = "100%"; banner.style.display = "flex";
      requestAnimationFrame(() => requestAnimationFrame(() => { barEl.style.transition = "width 15s linear"; barEl.style.width = "0%"; }));
      bannerCountdownInterval = setInterval(() => { rem -= 1; if (rem <= 0) hideTopAnnouncementBanner(); else countEl.innerText = `${rem} sn`; }, 1000);
    }
    function hideTopAnnouncementBanner() { if (bannerCountdownInterval) { clearInterval(bannerCountdownInterval); bannerCountdownInterval = null; } document.getElementById("top-announcement-banner").style.display = "none"; }

    /* ADMIN PANELİ */
    function loginAdmin() {
      const u = document.getElementById("admin-user").value.trim();
      const p = document.getElementById("admin-pass").value.trim();
      const err = document.getElementById("admin-login-error");
      if (u === (state.settings.adminTc || ADMIN_TC) && p === (state.settings.adminPass || ADMIN_PASS)) {
        isAdminAuthenticated = true;
        err.style.display = "none";
        document.getElementById("admin-login-box").style.display = "none";
        document.getElementById("admin-dashboard").style.display = "flex";
        syncAllFromSheet(false); renderAdminPanel();
      } else { err.style.display = "block"; }
    }
    function logoutAdmin() {
      isAdminAuthenticated = false;
      document.getElementById("admin-user").value = ""; document.getElementById("admin-pass").value = "";
      document.getElementById("admin-dashboard").style.display = "none"; document.getElementById("admin-login-box").style.display = "block";
    }
    function renderAdminPanel() {
      renderAdminCustomTabsTable(); renderAdminPersonnelTable(); renderLoginLogsTable();
    }

    async function saveCustomTab(ev) {
      ev.preventDefault(); if (!isAdminAuthenticated) return;
      const editId = document.getElementById("edit-custom-tab-id").value.trim();
      const title = document.getElementById("custom-tab-title").value.trim();
      const url = document.getElementById("custom-tab-url").value.trim();
      const icon = document.getElementById("custom-tab-icon").value;
      const status = document.getElementById("custom-tab-status").value;
      if (!title || !url) return;
      if (editId) {
        if (hasBackend()) { const res = await apiPost({ action: "updateCustomTab", id: editId, title, url, icon, status }); if (res && res.ok) applyServerData(res); }
        else { const ct = state.customTabs.find(c => String(c.id) === editId); if (ct) Object.assign(ct, { title, url, icon, status }); renderMenu(); renderHomeCards(); renderAdminCustomTabsTable(); }
        cancelCustomTabEdit();
        return;
      }
      const newObj = { id: "tab_" + Date.now(), title, url, icon, status, createdAt: formatDateTR(new Date()) };
      if (hasBackend()) { const res = await apiPost({ action: "addCustomTab", ...newObj }); if (res && res.ok) applyServerData(res); }
      else { state.customTabs.push(newObj); renderMenu(); renderHomeCards(); renderAdminCustomTabsTable(); }
      cancelCustomTabEdit();
    }
    function startEditCustomTab(id) {
      const ct = (state.customTabs || []).find(c => String(c.id) === String(id)); if (!ct) return;
      document.getElementById("edit-custom-tab-id").value = ct.id;
      document.getElementById("custom-tab-title").value = ct.title;
      document.getElementById("custom-tab-url").value = ct.url;
      document.getElementById("custom-tab-icon").value = ct.icon || "fa-link";
      document.getElementById("custom-tab-status").value = ct.status || "AKTIF";
      document.getElementById("customTabSubmitBtn").innerHTML = `<i class="fa-solid fa-check"></i> Sekmeyi Güncelle`;
      document.getElementById("customTabCancelBtn").style.display = "inline-flex";
    }
    function cancelCustomTabEdit() {
      document.getElementById("edit-custom-tab-id").value = ""; document.getElementById("custom-tab-title").value = ""; document.getElementById("custom-tab-url").value = "";
      document.getElementById("custom-tab-icon").value = "fa-link"; document.getElementById("custom-tab-status").value = "AKTIF";
      document.getElementById("customTabSubmitBtn").innerHTML = `<i class="fa-solid fa-plus"></i> Sekme Ekle`;
      document.getElementById("customTabCancelBtn").style.display = "none";
    }
    async function deleteCustomTab(id) {
      if (!isAdminAuthenticated) return;
      if (hasBackend()) { const res = await apiPost({ action: "deleteCustomTab", id }); if (res && res.ok) applyServerData(res); }
      else { state.customTabs = state.customTabs.filter(c => String(c.id) !== String(id)); renderMenu(); renderHomeCards(); renderAdminCustomTabsTable(); }
      if (activeCustomTabObj && String(activeCustomTabObj.id) === String(id)) openTabByKey("ANA EKRAN");
    }
    function renderAdminCustomTabsTable() {
      const tbody = document.getElementById("admin-custom-tabs-tbody"); if (!tbody) return;
      if (!state.customTabs || !state.customTabs.length) { tbody.innerHTML = `<tr><td colspan="6" style="text-align:center;color:#64748b;">Henüz özel sekme eklenmemiş.</td></tr>`; return; }
      tbody.innerHTML = state.customTabs.map((ct, idx) => {
        const isAktif = String(ct.status || "AKTIF").toUpperCase() === "AKTIF";
        return `<tr><td>${idx + 1}</td><td><strong>${escapeHtml(ct.title)}</strong></td><td style="max-width:260px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;">${escapeHtml(ct.url)}</td><td><span class="${isAktif ? "badge-aktif" : "badge-pasif"}">${escapeHtml(ct.status || "AKTIF")}</span></td><td>${escapeHtml(normalizeDateInput(ct.createdAt || "-"))}</td><td style="white-space:nowrap;"><button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="startEditCustomTab('${escapeHtml(ct.id)}')">Düzenle</button> <button type="button" class="j-btn j-btn-red j-btn-sm" onclick="deleteCustomTab('${escapeHtml(ct.id)}')">Sil</button></td></tr>`;
      }).join("");
    }
    function openPermModal(rowIndex) {
      const person = state.personnel.find(p => Number(p._rowIndex) === Number(rowIndex)); if (!person) return;
      document.getElementById("permModalRowIndex").value = rowIndex;
      document.getElementById("permModalPersonName").innerText = `${person.adSoyad} (${person.gorevi || "Personel"})`;
      const rawAllowed = Array.isArray(person.allowedTabs) ? person.allowedTabs : ["ALL"];
      const hasAll = rawAllowed.includes("ALL") || rawAllowed.length === 0;
      document.getElementById("permModalTabsContainer").innerHTML = getPermissionTabChoices().map(t => `<label class="chk-item"><input type="checkbox" class="edit-pers-tab-chk" value="${escapeHtml(t)}" ${(hasAll || rawAllowed.includes(t)) ? "checked" : ""} /><span>${escapeHtml(t)}</span></label>`).join("");
      document.getElementById("permModal").style.display = "flex";
    }
    function closePermModal() { document.getElementById("permModal").style.display = "none"; }
    async function savePersonnelPermissions() {
      const rowIndex = Number(document.getElementById("permModalRowIndex").value);
      const allowedTabs = Array.from(document.querySelectorAll(".edit-pers-tab-chk:checked")).map(c => c.value);
      const person = state.personnel.find(p => Number(p._rowIndex) === Number(rowIndex)); if (!person) return;
      person.allowedTabs = allowedTabs;
      if (hasBackend()) { const res = await apiPost({ action: "updatePersonnel", rowIndex, adSoyad: person.adSoyad, tc: person.tc, gorevi: person.gorevi, durum: person.durum, allowedTabs }); if (res && res.ok) applyServerData(res); }
      else { renderAdminPersonnelTable(); }
      closePermModal();
    }
    function renderAdminPersonnelTable() {
      const tbody = document.getElementById("admin-personnel-tbody"); if (!tbody) return;
      if (!state.personnel || !state.personnel.length) { tbody.innerHTML = `<tr><td colspan="5" style="text-align:center;color:#64748b;">Kayıtlı personel yok.</td></tr>`; return; }
      tbody.innerHTML = state.personnel.map((p, idx) => {
        const isAktif = (p.durum || "AKTIF") === "AKTIF";
        return `<tr><td>${idx + 1}</td><td><strong>${escapeHtml(p.adSoyad)}</strong></td><td>${escapeHtml(p.gorevi || "-")}</td><td><span class="${isAktif ? "badge-aktif" : "badge-pasif"}">${escapeHtml(p.durum || "AKTIF")}</span></td><td style="white-space:nowrap;"><button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="openPermModal(${p._rowIndex})">Sekmeler</button></td></tr>`;
      }).join("");
    }
    function renderLoginLogsTable() {
      const tbody = document.getElementById("login-logs-tbody"); if (!tbody) return;
      if (!state.logs || !state.logs.length) { tbody.innerHTML = `<tr><td colspan="7" style="text-align:center;color:#64748b;">Giriş kaydı bulunmuyor.</td></tr>`; return; }
      tbody.innerHTML = state.logs.map((l, idx) => `<tr><td>${idx + 1}</td><td><strong>${escapeHtml(l.tc)}</strong></td><td>${escapeHtml(l.name || "-")}</td><td>${escapeHtml(normalizeDateInput(l.date || ""))}</td><td><strong>${escapeHtml(normalizeTimeInput(l.time || ""))}</strong></td><td>${escapeHtml(l.result || "")}</td><td>${escapeHtml(l.device || "")}</td></tr>`).join("");
    }

    /* MODÜL YAPILANDIRMALARI (SADECE İSTENEN SÜTUNLAR) */
    const MODULE_CONFIGS = {
      Firmalar: {
        title: "FİRMA KAYITLARI LİSTESİ",
        columns: ["SIRA NO", "FİRMA ADI", "KONUM", "ADRES"]
      },
      Sunumlar: {
        title: "SUNUMLAR LİSTESİ",
        columns: ["SIRA NO", "BAŞLIK", "SUNUM LİNKİ"]
      }
    };

    function getNearest5ActiveHydrants() {
      if (!userCurrentCoords) return [];
      return (state.modules["Hidrant"] || [])
        .map(rec => {
          if (String(rec["DURUM"] || "").trim().toLowerCase() !== "faal") return null;
          const coords = parseLatLng(rec["KONUM"]);
          if (!coords) return null;
          const distKm = calculateDistanceKm(userCurrentCoords.lat, userCurrentCoords.lng, coords.lat, coords.lng);
          return { rec, coords, distKm };
        })
        .filter(Boolean)
        .sort((a, b) => a.distKm - b.distKm)
        .slice(0, 5);
    }

    function renderModuleWorkspace(moduleKey) {
      const container = document.getElementById("module-workspace-content");
      if (!container) return;

      /* HİDRANT: SADECE OTOMATİK KONUM VE EN YAKIN 5 FAAL HİDRANT */
      if (moduleKey === "Hidrant") {
        container.innerHTML = `
          <div class="java-card" id="hydrantMapCard">
            <div class="java-card-header">
              <div class="java-card-title"><i class="fa-solid fa-map-location-dot"></i> EN YAKIN 5 FAAL HİDRANT</div>
              <div style="display:flex;gap:6px;align-items:center;flex-wrap:wrap;">
                <button type="button" class="j-btn j-btn-blue j-btn-sm" onclick="locateUserOnHydrantMap(true)"><i class="fa-solid fa-crosshairs"></i> Konumumu Güncelle</button>
                <span class="badge-aktif" id="hydrantPinCountBadge">0 Pin</span>
              </div>
            </div>
            <div id="hydrant-map-container"></div>
            <div class="hydrant-note-box">
              <i class="fa-solid fa-circle-info"></i>
              <span>Mevcut konumunuza en yakın 5 faal hidrant gösterilecektir.</span>
            </div>
            <div style="margin-top:14px;">
              <div class="data-table-wrap">
                <table class="records-table">
                  <thead><tr><th>SIRA NO</th><th>ADRES</th><th>MESAFE</th><th>İŞLEM</th></tr></thead>
                  <tbody id="nearbyHydrantsTbody"><tr><td colspan="4" style="text-align:center;color:#64748b;padding:16px;">Konum bilgisi alınıyor...</td></tr></tbody>
                </table>
              </div>
            </div>
          </div>
        `;

        if (hydrantMapInstance) {
          try { hydrantMapInstance.remove(); } catch (e) {}
          hydrantMapInstance = null;
          hydrantMarkersLayer = null;
          hydrantUserLayer = null;
        }
        setTimeout(() => {
          initOrUpdateHydrantMap();
          locateUserOnHydrantMap(true);
        }, 120);
        return;
      }

      /* FİRMALAR & SUNUMLAR */
      const cfg = MODULE_CONFIGS[moduleKey];
      if (!cfg) return;
      const records = state.modules[moduleKey] || [];

      container.innerHTML = `
        <div class="java-card">
          <div class="java-card-header">
            <div class="java-card-title"><i class="fa-solid fa-table-list"></i> EKLENEN KAYITLAR TABLOSU (<span id="modFilteredCount">${records.length}</span>)</div>
          </div>

          <div class="filter-bar-java">
            <input type="text" id="modSearchInput" class="java-input" placeholder="Tabloda ara..." oninput="renderModuleTable('${moduleKey}')" />
            <button type="button" class="j-btn j-btn-light j-btn-sm" onclick="resetModuleFilters('${moduleKey}')">Temizle</button>
          </div>

          <div class="data-table-wrap">
            <table class="records-table" id="eklenenKayitlarTable">
              <thead><tr>${cfg.columns.map(col => `<th>${escapeHtml(col)}</th>`).join("")}</tr></thead>
              <tbody id="moduleRecordsTbody"></tbody>
            </table>
          </div>
        </div>
      `;

      renderModuleTable(moduleKey);
    }

    function resetModuleFilters(moduleKey) {
      const inp = document.getElementById("modSearchInput");
      if (inp) inp.value = "";
      renderModuleTable(moduleKey);
    }

    function createActiveHydrantPinIcon() {
      return L.divIcon({
        className: "hydrant-pin-marker",
        html: `<div class="hydrant-pin-bubble" style="background:#16a34a;"><i class="fa-solid fa-check"></i></div>`,
        iconSize: [28, 28], iconAnchor: [14, 28], popupAnchor: [0, -26]
      });
    }

    async function locateUserOnHydrantMap(centerMap = false) {
      try {
        const coords = await getCurrentDeviceCoords();
        userCurrentCoords = coords;
        initOrUpdateHydrantMap();
        if (centerMap && hydrantMapInstance) {
          const nearest = getNearest5ActiveHydrants();
          if (nearest.length > 0) {
            const bounds = [[coords.lat, coords.lng], ...nearest.map(n => [n.coords.lat, n.coords.lng])];
            hydrantMapInstance.fitBounds(bounds, { padding: [36, 36] });
          } else {
            hydrantMapInstance.setView([coords.lat, coords.lng], 15);
          }
        }
      } catch (e) {
        renderNearbyActiveHydrants();
      }
    }

    function renderNearbyActiveHydrants() {
      const tbody = document.getElementById("nearbyHydrantsTbody");
      if (!tbody) return;
      if (!userCurrentCoords) {
        tbody.innerHTML = `<tr><td colspan="4" style="text-align:center;color:#64748b;padding:16px;">Mevcut konum alınamadı. Lütfen konum izni verip "Konumumu Güncelle" butonuna basınız.</td></tr>`;
        return;
      }

      const nearest = getNearest5ActiveHydrants();
      if (!nearest.length) {
        tbody.innerHTML = `<tr><td colspan="4" style="text-align:center;color:#64748b;padding:16px;">Yakınınızda faal hidrant kaydı bulunamadı.</td></tr>`;
        return;
      }

      tbody.innerHTML = nearest.map(item => `
        <tr>
          <td><strong>${escapeHtml(item.rec["SIRA NO"] || "-")}</strong></td>
          <td>${escapeHtml(item.rec["ADRES"] || "-")}</td>
          <td><span class="badge-aktif">${item.distKm < 1 ? Math.round(item.distKm * 1000) + " m" : item.distKm.toFixed(2) + " km"}</span></td>
          <td style="white-space:nowrap;">
            <button type="button" class="j-btn j-btn-amber j-btn-sm" onclick="focusHydrantPinOnMap(${item.rec._rowIndex})" title="Haritada Göster"><i class="fa-solid fa-location-dot"></i></button>
            <button type="button" class="j-btn j-btn-green j-btn-sm" onclick="navigateFromCurrentLocationToCoords(${item.coords.lat}, ${item.coords.lng})"><i class="fa-solid fa-diamond-turn-right"></i> Git</button>
          </td>
        </tr>
      `).join("");
    }

    function initOrUpdateHydrantMap() {
      const mapEl = document.getElementById("hydrant-map-container");
      if (!mapEl || typeof L === "undefined") return;

      if (!hydrantMapInstance) {
        hydrantMapInstance = L.map("hydrant-map-container", { center: [37.0715, 35.4210], zoom: 14 });
        L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", { attribution: "&copy; OpenStreetMap", maxZoom: 19 }).addTo(hydrantMapInstance);
        hydrantMarkersLayer = L.layerGroup().addTo(hydrantMapInstance);
        hydrantUserLayer = L.layerGroup().addTo(hydrantMapInstance);
      }

      hydrantMarkersLayer.clearLayers();
      if (hydrantUserLayer) hydrantUserLayer.clearLayers();
      hydrantMarkersByRow = {};

      const bounds = [];
      let pinCount = 0;

      if (userCurrentCoords && hydrantUserLayer) {
        L.circleMarker([userCurrentCoords.lat, userCurrentCoords.lng], { radius: 8, color: "#ffffff", weight: 2.5, fillColor: "#2563eb", fillOpacity: 1 })
          .bindPopup("<strong>Mevcut Konumunuz</strong>")
          .addTo(hydrantUserLayer);
        bounds.push([userCurrentCoords.lat, userCurrentCoords.lng]);
      }

      const nearest = getNearest5ActiveHydrants();
      nearest.forEach((item, idx) => {
        const marker = L.marker([item.coords.lat, item.coords.lng], { icon: createActiveHydrantPinIcon() });
        const sira = item.rec["SIRA NO"] || `HDR-${idx + 1}`;
        const distLabel = item.distKm < 1 ? Math.round(item.distKm * 1000) + " m" : item.distKm.toFixed(2) + " km";
        marker.bindPopup(`
          <div class="hydrant-popup-box">
            <strong>${escapeHtml(sira)} • Faal</strong>
            <div><b>Mesafe:</b> ${escapeHtml(distLabel)}</div>
            <div><b>Adres:</b> ${escapeHtml(item.rec["ADRES"] || "-")}</div>
            <button type="button" class="hydrant-popup-btn" onclick="navigateFromCurrentLocationToCoords(${item.coords.lat}, ${item.coords.lng})">
              <i class="fa-solid fa-diamond-turn-right"></i> Git (Yol Tarifi)
            </button>
          </div>
        `);
        marker.addTo(hydrantMarkersLayer);
        if (item.rec._rowIndex !== undefined) hydrantMarkersByRow[String(item.rec._rowIndex)] = marker;
        bounds.push([item.coords.lat, item.coords.lng]);
        pinCount += 1;
      });

      const badge = document.getElementById("hydrantPinCountBadge");
      if (badge) badge.innerText = `${pinCount} Faal Pin`;
      if (bounds.length === 1) hydrantMapInstance.setView(bounds[0], 15);
      else if (bounds.length > 1) hydrantMapInstance.fitBounds(bounds, { padding: [36, 36] });

      setTimeout(() => { if (hydrantMapInstance) hydrantMapInstance.invalidateSize(); }, 180);
      renderNearbyActiveHydrants();
    }

    function focusHydrantPinOnMap(rowIndex) {
      const mapCard = document.getElementById("hydrantMapCard");
      if (mapCard) mapCard.scrollIntoView({ behavior: "smooth", block: "nearest" });
      setTimeout(() => {
        const marker = hydrantMarkersByRow[String(rowIndex)];
        if (marker && hydrantMapInstance) { hydrantMapInstance.setView(marker.getLatLng(), 17); marker.openPopup(); }
      }, 200);
    }

    function getFilteredModuleRecords(moduleKey) {
      const q = (document.getElementById("modSearchInput")?.value || "").toLowerCase().trim();
      const list = (state.modules[moduleKey] || []).slice().reverse();
      if (!q) return list;
      const cfg = MODULE_CONFIGS[moduleKey];
      const cols = cfg ? cfg.columns : [];
      return list.filter(r => cols.map(c => String(r[c] ?? "")).join(" ").toLowerCase().includes(q));
    }

    function renderModuleTable(moduleKey) {
      const cfg = MODULE_CONFIGS[moduleKey];
      const tbody = document.getElementById("moduleRecordsTbody");
      const countEl = document.getElementById("modFilteredCount");
      if (!cfg || !tbody) return;
      const filtered = getFilteredModuleRecords(moduleKey);
      if (countEl) countEl.innerText = filtered.length;
      if (!filtered.length) {
        tbody.innerHTML = `<tr><td colspan="${cfg.columns.length}" style="text-align:center;color:#64748b;padding:16px;">Henüz kayıt bulunmuyor.</td></tr>`;
        return;
      }
      tbody.innerHTML = filtered.map(r => {
        const coords = parseLatLng(r["KONUM"]);
        const cellsHtml = cfg.columns.map(col => {
          const rawVal = r[col];
          if (col === "KONUM" && coords) {
            return `<td><button type="button" class="j-btn j-btn-green j-btn-sm" onclick="navigateFromCurrentLocationToCoords(${coords.lat}, ${coords.lng})"><i class="fa-solid fa-diamond-turn-right"></i> Git</button></td>`;
          }
          if (moduleKey === "Sunumlar" && col === "SUNUM LİNKİ") {
            const safeUrl = normalizeExternalUrl(rawVal);
            if (safeUrl) return `<td><a href="${escapeHtml(safeUrl)}" target="_blank" rel="noopener noreferrer" class="j-btn j-btn-blue j-btn-sm"><i class="fa-solid fa-up-right-from-square"></i> Aç</a></td>`;
          }
          return `<td>${escapeHtml(rawVal === undefined || rawVal === null || String(rawVal).trim() === "" ? "-" : String(rawVal))}</td>`;
        }).join("");

        return `<tr>${cellsHtml}</tr>`;
      }).join("");
    }
  </script>
</body>
</html>
