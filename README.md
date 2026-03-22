<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>김효지 | Marketing & Biz. Development</title>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@300;400;500;700&family=Syne:wght@600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #0b0e1a;
      --card: #131728;
      --card2: #1a1f35;
      --border: #2a3058;
      --accent: #00c6ff;
      --accent2: #5b8cff;
      --highlight: #3de0c2;
      --text: #e8eaf6;
      --muted: #8892b0;
      --tag-bg: #1c2340;
    }

    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      background: var(--bg);
      color: var(--text);
      font-family: 'Noto Sans KR', sans-serif;
      min-height: 100vh;
      overflow-x: hidden;
    }

    /* === BACKGROUND MESH === */
    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background:
        radial-gradient(ellipse 60% 50% at 15% 20%, rgba(0,198,255,0.07) 0%, transparent 70%),
        radial-gradient(ellipse 50% 40% at 80% 80%, rgba(91,140,255,0.07) 0%, transparent 60%);
      pointer-events: none;
      z-index: 0;
    }

    .wrapper {
      position: relative;
      z-index: 1;
      max-width: 960px;
      margin: 0 auto;
      padding: 60px 24px 80px;
      display: grid;
      gap: 28px;
    }

    /* === HERO CARD === */
    .hero {
      display: grid;
      grid-template-columns: 220px 1fr;
      gap: 40px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 36px 40px;
      align-items: center;
      animation: fadeUp 0.7s ease both;
    }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(24px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    .hero-photo {
      width: 180px;
      height: 220px;
      border-radius: 14px;
      object-fit: cover;
      border: 2px solid var(--border);
      display: block;
    }

    .hero-photo-placeholder {
      width: 180px;
      height: 220px;
      border-radius: 14px;
      background: linear-gradient(135deg, #1c2340, #252d4a);
      border: 2px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 56px;
      color: var(--muted);
    }

    .hero-info { display: flex; flex-direction: column; gap: 14px; }

    .hero-name {
      font-family: 'Syne', sans-serif;
      font-size: 2.6rem;
      font-weight: 800;
      letter-spacing: -0.02em;
      background: linear-gradient(90deg, var(--accent), var(--accent2));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }

    .hero-title {
      font-size: 1.05rem;
      color: var(--muted);
      font-weight: 400;
      line-height: 1.5;
    }

    .hero-title strong {
      color: var(--text);
      font-weight: 500;
    }

    .tags {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 4px;
    }

    .tag {
      background: var(--tag-bg);
      border: 1px solid var(--border);
      color: var(--accent);
      font-size: 0.72rem;
      font-weight: 500;
      letter-spacing: 0.08em;
      padding: 5px 12px;
      border-radius: 6px;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .tag svg { width: 13px; height: 13px; }

    .study-info {
      border-top: 1px solid var(--border);
      padding-top: 14px;
      font-size: 0.82rem;
      color: var(--muted);
      display: flex;
      flex-direction: column;
      gap: 3px;
    }

    .study-info span { color: var(--text); font-size: 0.84rem; }

    /* === BANNER === */
    .banner {
      background: linear-gradient(90deg, #101935, #1a2448);
      border: 1px solid var(--border);
      border-left: 3px solid var(--accent);
      border-radius: 14px;
      padding: 20px 28px;
      font-size: 0.95rem;
      color: var(--muted);
      line-height: 1.7;
      animation: fadeUp 0.7s 0.1s ease both;
    }

    .banner strong {
      color: var(--accent);
      font-weight: 600;
    }

    /* === SECTION === */
    .section-label {
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 0.14em;
      color: var(--accent2);
      text-transform: uppercase;
      margin-bottom: 14px;
    }

    /* === CAREER GRID === */
    .career-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
      animation: fadeUp 0.7s 0.2s ease both;
    }

    .career-card {
      background: var(--card2);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 24px 26px;
      transition: border-color 0.25s;
    }

    .career-card:first-child {
      border-color: var(--accent);
      box-shadow: 0 0 0 1px rgba(0,198,255,0.15), inset 0 0 30px rgba(0,198,255,0.04);
    }

    .career-card:hover { border-color: var(--accent2); }

    .career-company {
      font-family: 'Syne', sans-serif;
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--text);
      margin-bottom: 4px;
    }

    .career-company .current { color: var(--accent); }

    .career-role {
      font-size: 0.78rem;
      color: var(--muted);
      margin-bottom: 14px;
    }

    .career-items {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 7px;
    }

    .career-items li {
      font-size: 0.82rem;
      color: #aab2cc;
      padding-left: 14px;
      position: relative;
      line-height: 1.5;
    }

    .career-items li::before {
      content: '';
      position: absolute;
      left: 0;
      top: 8px;
      width: 5px;
      height: 5px;
      border-radius: 50%;
      background: var(--accent2);
    }

    /* === PROJECTS === */
    .projects-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
      animation: fadeUp 0.7s 0.3s ease both;
    }

    .project-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 22px 24px;
      display: flex;
      gap: 16px;
      align-items: flex-start;
      transition: transform 0.2s, border-color 0.2s;
    }

    .project-card:hover {
      transform: translateY(-3px);
      border-color: var(--accent2);
    }

    .project-icon {
      width: 42px;
      height: 42px;
      border-radius: 10px;
      background: var(--tag-bg);
      border: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 20px;
      flex-shrink: 0;
    }

    .project-content { display: flex; flex-direction: column; gap: 5px; }

    .project-title {
      font-size: 0.95rem;
      font-weight: 600;
      color: var(--text);
    }

    .project-desc {
      font-size: 0.78rem;
      color: var(--muted);
      line-height: 1.6;
    }

    /* === DIVIDER === */
    .divider {
      border: none;
      border-top: 1px solid var(--border);
    }

    /* === FOOTER === */
    .footer {
      text-align: center;
      font-size: 0.75rem;
      color: var(--muted);
      padding-top: 10px;
      letter-spacing: 0.04em;
      animation: fadeUp 0.7s 0.4s ease both;
    }

    /* === RESPONSIVE === */
    @media (max-width: 680px) {
      .hero { grid-template-columns: 1fr; text-align: center; }
      .hero-photo-placeholder { margin: 0 auto; }
      .tags { justify-content: center; }
      .career-grid, .projects-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
<div class="wrapper">

  <!-- HERO -->
  <div class="hero">
    <div class="hero-photo-placeholder">👩</div>
    <div class="hero-info">
      <div class="hero-name">김효지</div>
      <div class="hero-title">
        <strong>Marketing &amp; Biz. Development</strong><br />
        소비재 마케팅과 신사업 기획 경험을 기반으로<br />
        데이터 기반 전략에 관심이 있습니다.
      </div>
      <div class="tags">
        <span class="tag">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/></svg>
          BRAND MARKETING
        </span>
        <span class="tag">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 12h-4l-3 9L9 3l-3 9H2"/></svg>
          BIZ. DEVELOPMENT
        </span>
        <span class="tag">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="18" height="18" rx="2"/><path d="M3 9h18M9 21V9"/></svg>
          DATA ANALYTICS
        </span>
      </div>
      <div class="study-info">
        <div>🎓 STUDY</div>
        <span>KAIST IMMS 14기</span>
        <span>Univ. of Wisconsin 경제학 학사</span>
      </div>
    </div>
  </div>

  <!-- BANNER -->
  <div class="banner">
    소비재 마케팅과 신사업 기획 경험을 기반으로
    <strong>마케팅·리테일 분야</strong> 프로젝트에 관심이 있습니다
  </div>

  <!-- CAREER -->
  <div>
    <div class="section-label">경력 사항</div>
    <div class="career-grid">
      <div class="career-card">
        <div class="career-company"><span class="current">현)</span> 삼성전자 New Biz.팀</div>
        <div class="career-role">서비스 기획 / 신사업 기획</div>
        <ul class="career-items">
          <li>스마트 냉장고(Family Hub) 광고 솔루션 기획 및 상품화</li>
        </ul>
      </div>
      <div class="career-card">
        <div class="career-company">전) P&amp;G Brand Manager</div>
        <div class="career-role">브랜드 마케팅</div>
        <ul class="career-items">
          <li>다우니(Downy) 세탁세제 브랜드 담당</li>
          <li>신제품 출시, 온/오프라인 마케팅 전략 수립</li>
          <li>연간 마케팅 예산 관리 및 성과 분석</li>
        </ul>
      </div>
    </div>
  </div>

  <hr class="divider" />

  <!-- PROJECTS -->
  <div>
    <div class="section-label">관심 프로젝트</div>
    <div class="projects-grid">
      <div class="project-card">
        <div class="project-icon">🏪</div>
        <div class="project-content">
          <div class="project-title">소비재 · 리테일</div>
          <div class="project-desc">고객 행동 데이터 기반 리테일 경험 설계 및 데이터 기반 리테일 전략 프로젝트</div>
        </div>
      </div>
      <div class="project-card">
        <div class="project-icon">📊</div>
        <div class="project-content">
          <div class="project-title">마케팅 데이터 분석</div>
          <div class="project-desc">마케팅 데이터 분석 및 광고 성과 분석 효율화 · 자동화 프로젝트</div>
        </div>
      </div>
    </div>
  </div>

  <div class="footer">김효지 · Marketing &amp; Biz. Development · KAIST IMMS</div>

</div>
</body>
</html>
