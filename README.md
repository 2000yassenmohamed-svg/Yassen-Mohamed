<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>YASSIN FITNESS — Smart Coaching & Training Platform</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #F6F9FC;
      --surface: #FFFFFF;
      --surface-soft: #EEF4FA;
      --ink: #0F172A;
      --muted: #475569;
      --border: #E2E8F0;
      --primary: #2563EB;
      --primary-dark: #1D4ED8;
      --mint: #10B981;
      --mint-soft: #ECFDF5;
      --orange: #F97316;
      --orange-soft: #FFF7ED;
      --purple: #7C3AED;
      --shadow: 0 10px 30px rgba(15, 23, 42, 0.06);
      --radius: 20px;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Cairo', sans-serif;
      background: var(--bg);
      color: var(--ink);
      line-height: 1.65;
      min-height: 100vh;
    }

    .topbar {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(255, 255, 255, 0.92);
      backdrop-filter: blur(14px);
      border-bottom: 1px solid var(--border);
      padding: 12px 20px;
    }

    .topbar-inner {
      max-width: 1240px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .brand-badge {
      width: 44px;
      height: 44px;
      border-radius: 14px;
      background: linear-gradient(135deg, var(--primary), var(--mint));
      display: grid;
      place-items: center;
      color: #fff;
      font-weight: 900;
      font-size: 1.1rem;
      box-shadow: 0 8px 18px rgba(37, 99, 235, 0.25);
    }

    .brand-title {
      font-weight: 900;
      font-size: 1.2rem;
      letter-spacing: 0.4px;
      color: var(--ink);
    }

    .brand-sub {
      font-size: 0.78rem;
      color: var(--muted);
      font-weight: 600;
    }

    .mode-switch {
      display: flex;
      background: var(--surface-soft);
      padding: 4px;
      border-radius: 14px;
      border: 1px solid var(--border);
      gap: 4px;
    }

    .mode-btn {
      border: none;
      background: transparent;
      color: var(--muted);
      font-family: inherit;
      font-weight: 700;
      font-size: 0.9rem;
      padding: 8px 16px;
      border-radius: 10px;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .mode-btn.active {
      background: var(--primary);
      color: #fff;
      box-shadow: 0 4px 12px rgba(37, 99, 235, 0.25);
    }

    .mode-btn.admin-btn.active {
      background: linear-gradient(135deg, var(--purple), var(--primary));
    }

    .container {
      max-width: 1240px;
      margin: 24px auto 60px;
      padding: 0 20px;
    }

    .hero {
      background: linear-gradient(135deg, #FFFFFF 0%, #EEF6FF 55%, #ECFDF5 100%);
      border: 1px solid var(--border);
      border-radius: 26px;
      padding: 28px;
      box-shadow: var(--shadow);
      margin-bottom: 24px;
      display: grid;
      grid-template-columns: 1.4fr 1fr;
      gap: 24px;
      align-items: center;
    }

    @media (max-width: 860px) {
      .hero { grid-template-columns: 1fr; padding: 20px; }
    }

    .pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: var(--mint-soft);
      color: #047857;
      font-weight: 800;
      font-size: 0.82rem;
      padding: 5px 12px;
      border-radius: 999px;
      margin-bottom: 10px;
    }

    h1 {
      font-size: clamp(1.5rem, 3vw, 2.25rem);
      font-weight: 900;
      line-height: 1.25;
      margin-bottom: 10px;
    }

    .hero p {
      color: var(--muted);
      font-size: 0.98rem;
      margin-bottom: 16px;
    }

    .stats-strip {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
    }

    .stat-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 14px;
      text-align: center;
      box-shadow: 0 4px 14px rgba(15, 23, 42, 0.03);
    }

    .stat-num {
      font-size: 1.35rem;
      font-weight: 900;
      color: var(--primary);
    }

    .stat-label {
      font-size: 0.8rem;
      color: var(--muted);
      font-weight: 700;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 22px;
      box-shadow: var(--shadow);
      margin-bottom: 20px;
    }

    .card-title {
      font-size: 1.15rem;
      font-weight: 800;
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 10px;
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
      gap: 14px;
    }

    .field label {
      display: block;
      font-size: 0.85rem;
      font-weight: 700;
      margin-bottom: 6px;
      color: var(--ink);
    }

    .field input, .field select, .field textarea {
      width: 100%;
      padding: 11px 14px;
      border-radius: 12px;
      border: 1.5px solid var(--border);
      font-family: inherit;
      font-size: 0.94rem;
      background: #FAFCFF;
      color: var(--ink);
      transition: border-color 0.2s;
    }

    .field input:focus, .field select:focus, .field textarea:focus {
      outline: none;
      border-color: var(--primary);
      background: #fff;
    }

    .btn {
      border: none;
      border-radius: 13px;
      padding: 11px 18px;
      font-family: inherit;
      font-weight: 800;
      font-size: 0.92rem;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      transition: transform 0.15s ease, box-shadow 0.2s ease, background 0.2s ease;
    }

    .btn:active { transform: scale(0.98); }

    .btn-primary {
      background: var(--primary);
      color: #fff;
      box-shadow: 0 6px 16px rgba(37, 99, 235, 0.25);
    }

    .btn-primary:hover { background: var(--primary-dark); }

    .btn-mint {
      background: var(--mint);
      color: #fff;
      box-shadow: 0 6px 16px rgba(16, 185, 129, 0.22);
    }

    .btn-orange {
      background: var(--orange);
      color: #fff;
      box-shadow: 0 6px 16px rgba(249, 115, 22, 0.22);
    }

    .btn-soft {
      background: var(--surface-soft);
      color: var(--ink);
      border: 1px solid var(--border);
    }

    .tabs {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      margin-bottom: 18px;
    }

    .tab-btn {
      padding: 9px 16px;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: var(--surface);
      font-family: inherit;
      font-weight: 800;
      font-size: 0.9rem;
      color: var(--muted);
      cursor: pointer;
    }

    .tab-btn.active {
      background: var(--ink);
      color: #fff;
      border-color: var(--ink);
    }

    .grid-2 {
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 20px;
    }

    @media (max-width: 960px) {
      .grid-2 { grid-template-columns: 1fr; }
    }

    .checklist-item {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 12px;
      padding: 14px;
      border: 1px solid var(--border);
      border-radius: 15px;
      margin-bottom: 10px;
      background: #FCFDFE;
      transition: background 0.2s, border-color 0.2s;
    }

    .checklist-item.done {
      background: var(--mint-soft);
      border-color: #A7F3D0;
    }

    .checklist-left {
      display: flex;
      align-items: flex-start;
      gap: 12px;
      cursor: pointer;
      flex: 1;
    }

    .checklist-left input[type="checkbox"] {
      width: 20px;
      height: 20px;
      margin-top: 3px;
      accent-color: var(--mint);
      cursor: pointer;
    }

    .item-title {
      font-weight: 800;
      font-size: 0.98rem;
    }

    .item-meta {
      font-size: 0.84rem;
      color: var(--muted);
      margin-top: 2px;
    }

    .badge {
      display: inline-block;
      padding: 3px 10px;
      border-radius: 999px;
      font-size: 0.76rem;
      font-weight: 800;
    }

    .badge-blue { background: #DBEAFE; color: #1E40AF; }
    .badge-mint { background: #D1FAE5; color: #065F46; }
    .badge-orange { background: #FFEDD5; color: #9A3412; }

    .chat-box {
      border: 1px solid var(--border);
      border-radius: 16px;
      background: #F8FAFC;
      padding: 14px;
      max-height: 310px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 10px;
      margin-bottom: 12px;
    }

    .msg {
      max-width: 82%;
      padding: 10px 14px;
      border-radius: 15px;
      font-size: 0.9rem;
    }

    .msg.coach {
      align-self: flex-start;
      background: #FFFFFF;
      border: 1px solid var(--border);
    }

    .msg.client {
      align-self: flex-end;
      background: var(--primary);
      color: #fff;
    }

    .msg-time {
      font-size: 0.7rem;
      opacity: 0.72;
      margin-top: 4px;
      display: block;
    }

    .admin-table-wrap {
      overflow-x: auto;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.9rem;
    }

    th, td {
      padding: 12px 14px;
      text-align: right;
      border-bottom: 1px solid var(--border);
    }

    th {
      background: var(--surface-soft);
      font-weight: 800;
      color: var(--ink);
    }

    .progress-bar {
      width: 100%;
      height: 10px;
      border-radius: 999px;
      background: #E2E8F0;
      overflow: hidden;
      margin-top: 6px;
    }

    .progress-fill {
      height: 100%;
      background: linear-gradient(90deg, var(--primary), var(--mint));
      border-radius: 999px;
      transition: width 0.3s ease;
    }

    .toast {
      position: fixed;
      bottom: 20px;
      left: 20px;
      background: var(--ink);
      color: #fff;
      padding: 12px 18px;
      border-radius: 14px;
      font-weight: 700;
      font-size: 0.9rem;
      box-shadow: 0 12px 28px rgba(15, 23, 42, 0.25);
      opacity: 0;
      transform: translateY(12px);
      pointer-events: none;
      transition: all 0.25s ease;
      z-index: 100;
    }

    .toast.show {
      opacity: 1;
      transform: translateY(0);
    }

    .hidden { display: none !important; }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="topbar-inner">
      <div class="brand">
        <div class="brand-badge">YF</div>
        <div>
          <div class="brand-title">YASSIN FITNESS</div>
          <div class="brand-sub">منصة التدريب والتغذية الذكية المتغيرة</div>
        </div>
      </div>

      <div class="mode-switch">
        <button id="btnClientView" class="mode-btn active" onclick="switchMode('client')">واجهة المشترك</button>
        <button id="btnAdminView" class="mode-btn admin-btn" onclick="switchMode('admin')">لوحة المسؤول (Admin)</button>
      </div>
    </div>
  </header>

  <main class="container">
    <section class="hero">
      <div>
        <div class="pill">⚡ نظام متغير ذكي • تمارين + تغذية بالملعقة</div>
        <h1>أهلاً بك في <span style="color:var(--primary)">YASSIN FITNESS</span></h1>
        <p>
          سجّل بياناتك مرة واحدة ليقوم الذكاء الاصطناعي ببناء برنامج تمارين وتغذية متغير السعرات (أسبوع، أسبوعين، أو 3 أسابيع) مع متابعة حية للإنجاز وشات مباشر مع الكابتن.
        </p>
        <div style="display:flex; gap:10px; flex-wrap:wrap;">
          <button class="btn btn-soft" onclick="copyShareLink('client')">نسخ رابط المشتركين</button>
          <button class="btn btn-soft" onclick="copyShareLink('admin')">نسخ رابط المسؤول</button>
        </div>
      </div>

      <div class="stats-strip">
        <div class="stat-card">
          <div class="stat-num" id="heroCompletion">0%</div>
          <div class="stat-label">نسبة الإنجاز اليومي</div>
        </div>
        <div class="stat-card">
          <div class="stat-num" id="heroCycleLabel">3 أسابيع</div>
          <div class="stat-label">دورة التغيير النشطة</div>
        </div>
        <div class="stat-card">
          <div class="stat-num" id="heroTargetKcal">2,250</div>
          <div class="stat-label">سعرات اليوم الحالية</div>
        </div>
      </div>
    </section>

    <!-- CLIENT VIEW -->
    <section id="clientSection">
      <div class="card">
        <div class="card-title">
          <span>1. تسجيل بيانات المشترك وتوليد الخطة الذكية</span>
          <span class="badge badge-mint" id="activeClientBadge">ملف نشط</span>
        </div>

        <form id="clientForm" class="form-grid" onsubmit="handleClientSave(event)">
          <div class="field">
            <label>الاسم الكامل</label>
            <input type="text" id="inpName" required placeholder="مثال: ياسين محمد" />
          </div>
          <div class="field">
            <label>رقم التليفون</label>
            <input type="tel" id="inpPhone" required placeholder="مثال: 01012345678" />
          </div>
          <div class="field">
            <label>الوزن الحالي (كجم)</label>
            <input type="number" id="inpWeight" min="40" max="250" step="0.5" required />
          </div>
          <div class="field">
            <label>الطول (سم)</label>
            <input type="number" id="inpHeight" min="130" max="230" required />
          </div>
          <div class="field">
            <label>الهدف الأساسي</label>
            <select id="inpGoal">
              <option value="cut_muscle">إنقاص وزن قوي + بناء عضلات + تركيز</option>
              <option value="fat_loss">إنقاص دهون سريع ومنضبط</option>
              <option value="muscle_gain">زيادة عضلات وقوة بدنية</option>
            </select>
          </div>
          <div class="field">
            <label>مدة تغيير النظام</label>
            <select id="inpCycle">
              <option value="1">كل أسبوع (متغير أسبوعياً)</option>
              <option value="2">كل أسبوعين (متغير كل أسبوعين)</option>
              <option value="3" selected>كل 3 أسابيع (تمويج سعرات 3 أسابيع)</option>
            </select>
          </div>
          <div class="field" style="grid-column: 1 / -1; display:flex; gap:10px; flex-wrap:wrap;">
            <button type="submit" class="btn btn-primary">توليد / تحديث خطتي الآن</button>
          </div>
        </form>
      </div>

      <div class="tabs">
        <button class="tab-btn active" id="tabWorkout" onclick="switchClientTab('workout')">جدول التمارين</button>
        <button class="tab-btn" id="tabDiet" onclick="switchClientTab('diet')">النظام الغذائي (بالملعقة)</button>
        <button class="tab-btn" id="tabAi" onclick="switchClientTab('ai')">تعديل فوري بالذكاء الاصطناعي</button>
      </div>

      <div class="grid-2">
        <div>
          <!-- Workout Panel -->
          <div id="panelWorkout" class="card">
            <div class="card-title">
              <span>تمارين اليوم (علّم على المنجز ليظهر فوراً للمسؤول)</span>
              <span class="badge badge-blue" id="workoutDayLabel">يوم تمرين A</span>
            </div>
            <div id="workoutList"></div>
          </div>

          <!-- Diet Panel -->
          <div id="panelDiet" class="card hidden">
            <div class="card-title">
              <span>وجبات اليوم قليل الجلوتين (بالملعقة الكبيرة ≈ 15 مل)</span>
              <span class="badge badge-orange" id="dietPhaseLabel">تمويج السعرات</span>
            </div>
            <div id="dietList"></div>
          </div>

          <!-- AI Customizer Panel -->
          <div id="panelAi" class="card hidden">
            <div class="card-title">
              <span>محرك التعديل الفوري بالذكاء الاصطناعي</span>
              <span class="badge badge-mint">مرتبط لحظياً</span>
            </div>
            <p style="color:var(--muted); font-size:0.92rem; margin-bottom:12px;">
              اطلب أي شكل تمارين، تبديل جهاز، تغيير مدة النظام، أو تعديل وجبات الأكل وسيتم تحديث خطتك فوراً وإشعار الكابتن.
            </p>
            <div class="field" style="margin-bottom:12px;">
              <label>اكتب طلبك أو التغيير المطلوب</label>
              <textarea id="aiPromptInput" rows="3" placeholder="مثال: غير التمارين لتركيز أعلى على الكارديو والمشاية، واجعل النظام يتغير كل أسبوعين، وزوّد البروتين في الغداء..."></textarea>
            </div>
            <button class="btn btn-mint" onclick="runAiCustomization()">تطبيق التعديل الذكي الآن</button>
            <div id="aiLastNote" class="item-meta" style="margin-top:12px;"></div>
          </div>
        </div>

        <!-- Chat & Quick Status -->
        <div class="card">
          <div class="card-title">
            <span>شات مباشر مع المسؤول (كابتن ياسين)</span>
            <span class="badge badge-mint">متصل</span>
          </div>
          <div id="clientChatBox" class="chat-box"></div>
          <form onsubmit="sendChatMessage(event, 'client')" style="display:flex; gap:8px;">
            <input type="text" id="clientChatInput" placeholder="اكتب رسالتك أو استفسارك..." style="flex:1; padding:10px 12px; border-radius:12px; border:1.5px solid var(--border); font-family:inherit;" />
            <button type="submit" class="btn btn-primary">إرسال</button>
          </form>
        </div>
      </div>
    </section>

    <!-- ADMIN VIEW -->
    <section id="adminSection" class="hidden">
      <div class="card">
        <div class="card-title">
          <span>لوحة تحكم المسؤول — متابعة المشتركين والإنجاز اللحظي</span>
          <button class="btn btn-soft" onclick="addDemoClient()">+ إضافة مشترك تجريبي</button>
        </div>
        <div class="admin-table-wrap">
          <table>
            <thead>
              <tr>
                <th>الاسم</th>
                <th>رقم التليفون</th>
                <th>الوزن / الطول</th>
                <th>الهدف والمدة</th>
                <th>نسبة الإنجاز</th>
                <th>الحالة / الإجراء</th>
              </tr>
            </thead>
            <tbody id="adminClientsBody"></tbody>
          </table>
        </div>
      </div>

      <div class="grid-2">
        <div class="card">
          <div class="card-title">
            <span>تفاصيل ما أنجزه المشترك المحدد</span>
            <span class="badge badge-blue" id="adminSelectedName">-</span>
          </div>
          <div id="adminSelectedDetails"></div>
        </div>

        <div class="card">
          <div class="card-title">
            <span>التواصل والشات مع المشترك المحدد</span>
            <span class="badge badge-mint">مباشر</span>
          </div>
          <div id="adminChatBox" class="chat-box"></div>
          <form onsubmit="sendChatMessage(event, 'admin')" style="display:flex; gap:8px;">
            <input type="text" id="adminChatInput" placeholder="اكتب توجيه أو رد للمشترك..." style="flex:1; padding:10px 12px; border-radius:12px; border:1.5px solid var(--border); font-family:inherit;" />
            <button type="submit" class="btn btn-mint">إرسال</button>
          </form>
        </div>
      </div>
    </section>
  </main>

  <div id="toast" class="toast"></div>

  <script>
    const STORAGE_KEY = 'yassin_fitness_platform_v1';

    function defaultState() {
      const c1 = {
        id: 'u_yassin',
        name: 'ياسين محمد',
        phone: '01000000000',
        weight: 120,
        height: 185,
        goal: 'cut_muscle',
        cycleWeeks: 3,
        customNote: '',
        workouts: [
          { id: 'w1', title: 'إحماء ومشاية متدرجة (12 دقيقة)', meta: 'سرعة متوسطة لحماية الركبتين ورفع النبض', done: true, time: '07:15 ص' },
          { id: 'w2', title: 'سكوات بالدمبل 10 كجم (4 مجموعات × 12 عدة)', meta: 'بناء عضلات الأرجل مع ثبات الجذع', done: true, time: '07:32 ص' },
          { id: 'w3', title: 'ضغط كتف وذراع بالدمبل 4 كجم 
