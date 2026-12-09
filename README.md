<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>김륜영 | KIM RYUNYOUNG</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;1,400&family=Noto+Serif+KR:wght@300;400;500&family=Pretendard:wght@300;400;500&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-color: #ECEAE4;
      --surface-color: #E3E0D8;
      --text-main: #181818;
      --text-sub: #55524D;
      --accent-color: #7A6F66;
      --border-color: #D2CEC4;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
      background-color: var(--bg-color);
      color: var(--text-main);
      font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, sans-serif;
      line-height: 1.75;
      word-break: keep-all;
    }

    body {
      max-width: 1040px;
      margin: 0 auto;
      padding: 0 24px;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background-color: rgba(236, 234, 228, 0.92);
      backdrop-filter: blur(6px);
      border-bottom: 1px solid var(--border-color);
      padding: 20px 0;
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      flex-wrap: wrap;
      gap: 12px;
    }

    .logo {
      text-decoration: none;
      color: var(--text-main);
      font-family: 'Noto Serif KR', serif;
      font-size: 1.05rem;
      font-weight: 500;
      letter-spacing: 0.06em;
    }

    .logo span {
      font-family: 'Cormorant Garamond', serif;
      font-size: 0.95rem;
      font-weight: 400;
      color: var(--text-sub);
      margin-left: 8px;
      letter-spacing: 0.1em;
    }

    nav ul {
      list-style: none;
      display: flex;
      gap: 24px;
    }

    nav a {
      text-decoration: none;
      color: var(--text-sub);
      font-family: 'Cormorant Garamond', serif;
      font-size: 0.95rem;
      letter-spacing: 0.12em;
      transition: color 0.2s ease;
    }

    nav a:hover {
      color: var(--accent-color);
      text-decoration: underline;
      text-underline-offset: 4px;
    }

    section {
      padding: 88px 0;
      border-bottom: 1px solid var(--border-color);
    }

    section:last-of-type {
      border-bottom: none;
    }

    .section-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: 0.9rem;
      font-weight: 600;
      letter-spacing: 0.18em;
      color: var(--accent-color);
      margin-bottom: 40px;
      text-transform: uppercase;
    }

    /* 1. HOME */
    #home {
      padding-top: 64px;
    }

    .home-intro {
      margin-bottom: 44px;
    }

    .artist-name-kr {
      font-family: 'Noto Serif KR', serif;
      font-size: 2rem;
      font-weight: 400;
      letter-spacing: 0.08em;
      margin-bottom: 4px;
    }

    .artist-name-en {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.15rem;
      color: var(--text-sub);
      letter-spacing: 0.16em;
      margin-bottom: 24px;
    }

    .one-liner {
      font-family: 'Noto Serif KR', serif;
      font-size: 1.05rem;
      font-weight: 300;
      color: var(--text-main);
      max-width: 640px;
    }

    .featured-artwork {
      width: 100%;
    }

    .featured-artwork img {
      display: block;
      width: 100%;
      height: auto;
    }

    .featured-caption {
      margin-top: 12px;
      font-size: 0.85rem;
      color: var(--text-sub);
      text-align: right;
    }

    /* 2. WORKS */
    .works-list {
      display: flex;
      flex-direction: column;
      gap: 96px;
    }

    .work-item {
      display: grid;
      grid-template-columns: 1.6fr 1fr;
      gap: 40px;
      align-items: end;
    }

    .work-image-wrap {
      width: 100%;
      background-color: var(--surface-color);
    }

    .work-image-wrap img {
      display: block;
      width: 100%;
      height: auto;
    }

    .work-info {
      padding-bottom: 4px;
    }

    .work-number {
      font-family: 'Cormorant Garamond', serif;
      font-size: 0.9rem;
      color: var(--accent-color);
      letter-spacing: 0.1em;
      margin-bottom: 8px;
    }

    .work-title {
      font-family: 'Noto Serif KR', serif;
      font-size: 1.2rem;
      font-weight: 500;
      margin-bottom: 6px;
    }

    .work-meta {
      font-size: 0.88rem;
      color: var(--text-sub);
      margin-bottom: 20px;
      padding-bottom: 16px;
      border-bottom: 1px solid var(--border-color);
    }

    .work-desc {
      font-size: 0.94rem;
      color: var(--text-main);
      font-weight: 300;
    }

    /* 3. ABOUT */
    .about-grid {
      display: grid;
      grid-template-columns: 1fr 1.8fr;
      gap: 40px;
    }

    .about-theme-label {
      font-size: 0.85rem;
      color: var(--accent-color);
      margin-bottom: 8px;
      font-weight: 500;
    }

    .about-theme-text {
      font-family: 'Noto Serif KR', serif;
      font-size: 1.15rem;
      line-height: 1.6;
    }

    .about-statement p {
      font-size: 0.96rem;
      font-weight: 300;
      margin-bottom: 18px;
    }

    /* 4. EXHIBITIONS */
    .cv-list {
      list-style: none;
    }

    .cv-list li {
      display: grid;
      grid-template-columns: 72px 1fr;
      gap: 16px;
      padding: 12px 0;
      font-size: 0.94rem;
      border-bottom: 1px solid rgba(210, 206, 196, 0.6);
    }

    .cv-year {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.05rem;
      color: var(--text-sub);
    }

    /* 5. CONTACT */
    .contact-box {
      display: flex;
      flex-direction: column;
      gap: 10px;
      font-size: 0.96rem;
    }

    .contact-link {
      color: var(--text-main);
      text-decoration: none;
      border-bottom: 1px solid var(--accent-color);
      padding-bottom: 2px;
      width: fit-content;
      transition: color 0.2s ease;
    }

    .contact-link:hover {
      color: var(--accent-color);
    }

    footer {
      padding: 40px 0 60px;
      font-size: 0.8rem;
      color: var(--text-sub);
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 8px;
    }

    @media (max-width: 768px) {
      header {
        padding: 16px 0;
      }

      nav ul {
        gap: 16px;
      }

      section {
        padding: 64px 0;
      }

      .artist-name-kr {
        font-size: 1.65rem;
      }

      .work-item,
      .about-grid {
        grid-template-columns: 1fr;
        gap: 20px;
      }

      .works-list {
        gap: 68px;
      }
    }
  </style>
</head>
<body>

  <header>
    <a href="#home" class="logo">김륜영 <span>KIM RYUNYOUNG</span></a>
    <nav>
      <ul>
        <li><a href="#home">HOME</a></li>
        <li><a href="#works">WORKS</a></li>
        <li><a href="#about">ABOUT</a></li>
        <li><a href="#exhibitions">EXHIBITIONS</a></li>
        <li><a href="#contact">CONTACT</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <!-- 1. HOME -->
    <section id="home">
      <div class="home-intro">
        <h1 class="artist-name-kr">김륜영</h1>
        <p class="artist-name-en">KIM RYUNYOUNG</p>
        <p class="one-liner">무의식의 흐름에서 벗어나 내면과 외부 세계가 충돌하는 모순의 궤적을 그립니다.</p>
      </div>

      <figure class="featured-artwork">
        <img src="E626ECB7-464C-419D-9D78-9DE2B09B7827.jpeg" alt="무제 (모순의 궤적 I)">
        <figcaption class="featured-caption">무제 (모순의 궤적 I), 2026, Oil on Wood Panel, 145.5 × 178.8 cm</figcaption>
      </figure>
    </section>

    <!-- 2. WORKS -->
    <section id="works">
      <h2 class="section-title">WORKS</h2>

      <div class="works-list">
        <!-- 작품 1 -->
        <article class="work-item">
          <div class="work-image-wrap">
            <img src="E626ECB7-464C-419D-9D78-9DE2B09B7827.jpeg" alt="무제 (모순의 궤적 I)">
          </div>
          <div class="work-info">
            <p class="work-number">01</p>
            <h3 class="work-title">무제 (모순의 궤적 I)</h3>
            <p class="work-meta">2026 &nbsp;|&nbsp; Oil on Wood Panel, 145.5 × 178.8 cm</p>
            <p class="work-desc">나무 패널의 결을 살린 여백 위로 유기적이고 날카로운 필치가 교차하며 긴장감을 형성하는 작업입니다.</p>
          </div>
        </article>

        <!-- 작품 2 -->
        <article class="work-item">
          <div class="work-image-wrap">
            <img src="B7CFCDF1-73E0-4AE4-BD2A-4211DA831960.jpeg" alt="무제 (모순의 궤적 II)">
          </div>
          <div class="work-info">
            <p class="work-number">02</p>
            <h3 class="work-title">무제 (모순의 궤적 II)</h3>
            <p class="work-meta">2026 &nbsp;|&nbsp; Oil on Canvas, 117.0 × 91.0 cm</p>
            <p class="work-desc">차가운 무채색과 푸른빛의 덩어리들이 화면의 흐름을 따라 응집하고 흩어지며 내면의 복합적인 심상을 드러냅니다.</p>
          </div>
        </article>

        <!-- 작품 3 -->
        <article class="work-item">
          <div class="work-image-wrap">
            <img src="36310425-EA8B-468E-ACD3-5368591295C7.jpeg" alt="무제 (모순의 궤적 III)">
          </div>
          <div class="work-info">
            <p class="work-number">03</p>
            <h3 class="work-title">무제 (모순의 궤적 III)</h3>
            <p class="work-meta">2026 &nbsp;|&nbsp; Oil on Canvas, 117.0 × 91.0 cm</p>
            <p class="work-desc">청색 배경 위로 부유하듯 얽힌 흑백의 형상들이 중력과 부유감 사이의 모순된 감각을 시각적으로 구현합니다.</p>
          </div>
        </article>

        <!-- 작품 4 -->
        <article class="work-item">
          <div class="work-image-wrap">
            <img src="3AA96AAC-4513-422B-A655-483D36F096F8.jpeg" alt="무제 (모순의 궤적 IV)">
          </div>
          <div class="work-info">
            <p class="work-number">04</p>
            <h3 class="work-title">무제 (모순의 궤적 IV)</h3>
            <p class="work-meta">2026 &nbsp;|&nbsp; Oil on Canvas, 117.0 × 91.0 cm</p>
            <p class="work-desc">짙은 적색의 밀도 높은 색면과 거친 붓질이 맞물리며 억눌린 감정과 폭발하는 에너지의 양면성을 포착합니다.</p>
          </div>
        </article>

        <!-- 작품 5 -->
        <article class="work-item">
          <div class="work-image-wrap">
            <img src="07078C62-EEF0-40AD-82BB-C7215674E377.jpeg" alt="무제 (모순의 궤적 V)">
          </div>
          <div class="work-info">
            <p class="work-number">05</p>
            <h3 class="work-title">무제 (모순의 궤적 V)</h3>
            <p class="work-meta">2026 &nbsp;|&nbsp; Oil on Canvas, 53.0 × 65.0 cm</p>
            <p class="work-desc">어두운 색조와 반투명한 레이어가 겹쳐지며 숲의 틈새처럼 깊숙한 내면의 풍경을 암시하는 소품입니다.</p>
          </div>
        </article>
      </div>
    </section>

    <!-- 3. ABOUT -->
    <section id="about">
      <h2 class="section-title">ABOUT</h2>
      <div class="about-grid">
        <div>
          <p class="about-theme-label">작업 주제</p>
          <p class="about-theme-text">비정형의 유기적 형상과 여백의 긴장을 통한 ‘모순의 궤적’ 탐구</p>
        </div>
        <div class="about-statement">
          <p>회화를 기반으로 물질성과 감각의 층위를 탐구합니다. 초기 작업에서 무의식적인 붓질과 우연적 번짐에 집중했다면, 최근에는 그 흐름에서 한 걸음 물러나 서로 상반되는 감각과 형상이 한 화면 안에서 부딪히고 공존하는 ‘모순’의 상태에 주목하고 있습니다.</p>
          <p>나무 패널과 캔버스 위에 겹겹이 쌓아 올린 유화 물감의 물성과 의도적으로 남겨둔 여백을 통해, 완결과 미완결, 제어와 우연 사이의 미묘한 균형을 기록합니다.</p>
        </div>
      </div>
    </section>

    <!-- 4. EXHIBITIONS -->
    <section id="exhibitions">
      <h2 class="section-title">EXHIBITIONS</h2>
      <ul class="cv-list">
        <li>
          <span class="cv-year">2026</span>
          <span>상명대학교 조형예술학과 창작드로잉 단체전 《Can We Go Crazy?》, 미술가정관 1F 스페이스 제로</span>
        </li>
        <li>
          <span class="cv-year">2026</span>
          <span>2026 상명대학교 조형예술전공 제59회 졸업전시 《좌표 없는 점들》, 미래백년관 B1 월해·밀레홀 · 미술가정관 1F 스페이스 제로</span>
        </li>
      </ul>
    </section>

    <!-- 5. CONTACT -->
    <section id="contact">
      <h2 class="section-title">CONTACT</h2>
      <div class="contact-box">
        <p>작업 문의 및 아카이브</p>
        <a href="https://instagram.com/ryun9_1" target="_blank" rel="noopener noreferrer" class="contact-link">Instagram @ryun9_1</a>
      </div>
    </section>
  </main>

  <footer>
    <span>© 2026 KIM RYUNYOUNG. All rights reserved.</span>
    <span>Painting Archive</span>
  </footer>

</body>
</html>
