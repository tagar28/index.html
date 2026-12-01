<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Nandita Saha | Student Profile</title>
  <style>
    :root {
      --bg-gradient: linear-gradient(125deg, #ff007f 0%, #7928ca 30%, #0070f3 65%, #00dfd8 100%);
      --card-bg: rgba(255, 255, 255, 0.96);
      --text-main: #0f172a;
      --text-muted: #475569;
      --purple: #7c3aed;
      --pink: #ec4899;
      --cyan: #06b6d4;
      --amber: #f59e0b;
      --emerald: #10b981;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
    }

    body {
      min-height: 100vh;
      background: var(--bg-gradient);
      background-size: 320% 320%;
      animation: vividFlow 10s ease infinite;
      color: var(--text-main);
      padding: 2.5rem 1rem;
      display: flex;
      justify-content: center;
      align-items: flex-start;
    }

    @keyframes vividFlow {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    .profile-wrapper {
      width: 100%;
      max-width: 820px;
      background: var(--card-bg);
      border-radius: 28px;
      box-shadow: 0 25px 65px rgba(15, 23, 42, 0.35);
      overflow: hidden;
      border: 2px solid rgba(255, 255, 255, 0.7);
    }

    /* Animated Neon Banner */
    .banner {
      height: 175px;
      background: linear-gradient(90deg, #ff4d4d, #f9cb28, #00dfd8, #7928ca, #ff0080);
      background-size: 300% 300%;
      animation: vividFlow 8s ease infinite;
    }

    /* Profile Header */
    .profile-header {
      text-align: center;
      padding: 0 2rem 2rem;
      margin-top: -85px;
    }

    .pic-ring {
      width: 168px;
      height: 168px;
      border-radius: 50%;
      padding: 6px;
      background: conic-gradient(#ff0080, #f9cb28, #00dfd8, #7928ca, #ff0080);
      margin: 0 auto 1rem;
      box-shadow: 0 12px 32px rgba(121, 40, 202, 0.4);
    }

    .profile-pic {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      object-fit: cover;
      object-position: center;
      background: #ffffff;
      display: block;
    }

    h1 {
      font-size: 2.4rem;
      font-weight: 800;
      background: linear-gradient(90deg, #7928ca, #ff0080, #ff8c00);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 0.35rem;
    }

    .subtitle {
      font-size: 1.08rem;
      font-weight: 700;
      color: var(--text-muted);
      margin-bottom: 1.15rem;
    }

    .badge-row {
      display: flex;
      justify-content: center;
      gap: 0.65rem;
      flex-wrap: wrap;
    }

    .badge {
      padding: 0.45rem 1.15rem;
      border-radius: 999px;
      font-size: 0.88rem;
      font-weight: 700;
      color: #fff;
      box-shadow: 0 6px 15px rgba(0, 0, 0, 0.14);
    }

    .badge-class   { background: linear-gradient(135deg, #7928ca, #4f46e5); }
    .badge-roll    { background: linear-gradient(135deg, #ff0080, #f43f5e); }
    .badge-section { background: linear-gradient(135deg, #00b4db, #0083b0); }
    .badge-group   { background: linear-gradient(135deg, #10b981, #059669); }

    /* Content Sections */
    .content {
      padding: 0 2rem 2.5rem;
    }

    .section-title {
      font-size: 1.25rem;
      font-weight: 800;
      background: linear-gradient(90deg, #7928ca, #ff0080);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin: 2rem 0 1rem;
      display: flex;
      align-items: center;
      gap: 0.6rem;
    }

    .section-title::after {
      content: "";
      flex: 1;
      height: 2px;
      background: linear-gradient(90deg, rgba(255, 0, 128, 0.35), transparent);
    }

    .info-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(225px, 1fr));
      gap: 1rem;
    }

    .info-box {
      background: linear-gradient(145deg, #ffffff, #f8fafc);
      border-radius: 16px;
      padding: 1.1rem 1.3rem;
      border-left: 5px solid var(--purple);
      box-shadow: 0 6px 18px rgba(15, 23, 42, 0.07);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .info-box:nth-child(2) { border-left-color: var(--pink); }
    .info-box:nth-child(3) { border-left-color: var(--amber); }
    .info-box:nth-child(4) { border-left-color: var(--emerald); }
    .info-box:nth-child(5) { border-left-color: var(--cyan); }
    .info-box:nth-child(6) { border-left-color: #8b5cf6; }

    .info-box:hover {
      transform: translateY(-4px);
      box-shadow: 0 12px 24px rgba(121, 40, 202, 0.14);
    }

    .info-label {
      font-size: 0.76rem;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--text-muted);
      font-weight: 700;
      margin-bottom: 0.28rem;
    }

    .info-value {
      font-size: 1.06rem;
      font-weight: 700;
      color: var(--text-main);
    }

    /* About Box */
    .about-card {
      background: linear-gradient(135deg, #fff1f2, #f5f3ff, #ecfeff);
      border-radius: 18px;
      padding: 1.35rem 1.6rem;
      color: var(--text-main);
      line-height: 1.75;
      border: 1px solid #e9d5ff;
      box-shadow: 0 6px 18px rgba(124, 58, 237, 0.06);
    }

    /* Colorful Pills */
    .pill-group {
      display: flex;
      flex-wrap: wrap;
      gap: 0.65rem;
    }

    .pill {
      padding: 0.52rem 1.1rem;
      border-radius: 999px;
      font-weight: 700;
      font-size: 0.88rem;
      color: #fff;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
      transition: transform 0.2s ease;
    }

    .pill:nth-child(1) { background: linear-gradient(135deg, #7928ca, #9333ea); }
    .pill:nth-child(2) { background: linear-gradient(135deg, #ff0080, #e11d48); }
    .pill:nth-child(3) { background: linear-gradient(135deg, #f59e0b, #ea580c); }
    .pill:nth-child(4) { background: linear-gradient(135deg, #10b981, #0d9488); }
    .pill:nth-child(5) { background: linear-gradient(135deg, #0284c7, #2563eb); }
    .pill:nth-child(6) { background: linear-gradient(135deg, #ec4899, #8b5cf6); }

    .pill:hover {
      transform: translateY(-3px) scale(1.03);
    }

    /* Footer */
    .footer {
      text-align: center;
      padding: 1.35rem;
      background: linear-gradient(90deg, #faf5ff, #fff1f2, #f0f9ff);
      color: var(--text-muted);
      font-size: 0.88rem;
      font-weight: 700;
      border-top: 1px solid #f3e8ff;
    }
  </style>
</head>
<body>
  <div class="profile-wrapper">
    <div class="banner"></div>

    <!-- Header & Profile Photo -->
    <div class="profile-header">
      <div class="pic-ring">
        <!-- Upload your photo to GitHub as "profile.jpg" to replace the avatar -->
        <img
          src="profile.jpg"
          onerror="this.onerror=null; this.src='https://api.dicebear.com/9.x/avataaars/svg?seed=Nandita&backgroundColor=ffdfbf';"
          alt="Nandita Saha Profile Picture"
          class="profile-pic"
        />
      </div>
      <h1>Nandita Saha</h1>
      <p class="subtitle">Rajshahi Cantonment Public School &amp; College</p>
      <div class="badge-row">
        <span class="badge badge-class">Class: XI</span>
        <span class="badge badge-roll">Roll: 309</span>
        <span class="badge badge-section">Section: Tagar</span>
        <span class="badge badge-group">Group: Science</span>
      </div>
    </div>

    <div class="content">
      <!-- Academic Information -->
      <h2 class="section-title">Academic Information</h2>
      <div class="info-grid">
        <div class="info-box">
          <div class="info-label">Name</div>
          <div class="info-value">Nandita Saha</div>
        </div>
        <div class="info-box">
          <div class="info-label">College</div>
          <div class="info-value">Rajshahi Cantonment Public School &amp; College</div>
        </div>
        <div class="info-box">
          <div class="info-label">Class</div>
          <div class="info-value">XI</div>
        </div>
        <div class="info-box">
          <div class="info-label">Roll</div>
          <div class="info-value">309</div>
        </div>
        <div class="info-box">
          <div class="info-label">Section</div>
          <div class="info-value">Tagar</div>
        </div>
        <div class="info-box">
          <div class="info-label">Group</div>
          <div class="info-value">Science</div>
        </div>
      </div>

      <!-- Personal Information -->
      <h2 class="section-title">Personal Information</h2>
      <div class="info-grid">
        <div class="info-box">
          <div class="info-label">Hometown</div>
          <div class="info-value">Rajshahi, Bangladesh</div>
        </div>
        <div class="info-box">
          <div class="info-label">Nationality</div>
          <div class="info-value">Bangladeshi</div>
        </div>
        <div class="info-box">
          <div class="info-label">Languages</div>
          <div class="info-value">Bengali, English</div>
        </div>
        <div class="info-box">
          <div class="info-label">Academic Session</div>
          <div class="info-value">2026</div>
        </div>
        <div class="info-box">
          <div class="info-label">Favorite Subjects</div>
          <div class="info-value">Physics, Chemistry, Biology &amp; ICT</div>
        </div>
        <div class="info-box">
          <div class="info-label">Email</div>
          <div class="info-value">nandita.saha@example.com</div>
        </div>
      </div>

      <!-- About Me -->
      <h2 class="section-title">About Me</h2>
      <div class="about-card">
        Hello! I am <strong>Nandita Saha</strong>, a <strong>Class XI Science</strong> student (Roll <strong>309</strong>, Section <strong>Tagar</strong>) at <strong>Rajshahi Cantonment Public School &amp; College</strong>. I am passionate about science, creative web design, art, and exploring new ideas through projects and campus activities.
      </div>

      <!-- Hobbies & Interests -->
      <h2 class="section-title">Hobbies &amp; Interests</h2>
      <div class="pill-group">
        <span class="pill">Science &amp; Experiments</span>
        <span class="pill">Web Design</span>
        <span class="pill">Drawing &amp; Painting</span>
        <span class="pill">Reading Books</span>
        <span class="pill">Photography</span>
        <span class="pill">Cultural Activities</span>
      </div>
    </div>

    <div class="footer">
      &copy; 2026 Nandita Saha &bull; Rajshahi Cantonment Public School &amp; College
    </div>
  </div>
</body>
</html>
