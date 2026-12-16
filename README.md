# -
معلومات بداية ونهاية العقود في املاك البلدية
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0f5132" />
  <title>مديرية بلديات محافظة ديالى - شعبة الأملاك والأراضي</title>
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 128 128'%3E%3Crect width='128' height='128' rx='28' fill='%230f5132'/%3E%3Crect x='24' y='52' width='80' height='50' rx='6' fill='%23ffffff'/%3E%3Cpolygon points='18,54 64,22 110,54' fill='%23eab308'/%3E%3Crect x='54' y='72' width='20' height='30' rx='3' fill='%230f5132'/%3E%3C/svg%3E" />
  <style>
    :root {
      --primary: #0f5132;
      --primary-dark: #0a3622;
      --primary-light: #d1e7dd;
      --danger: #dc2626;
      --danger-bg: #fef2f2;
      --warn: #d97706;
      --warn-bg: #fffbeb;
      --ok: #15803d;
      --ok-bg: #f0fdf4;
      --bg: #f3f5f4;
      --card: #ffffff;
      --text: #111827;
      --muted: #6b7280;
      --border: #e5e7eb;
      --radius: 14px;
    }
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      padding-bottom: 84px;
      line-height: 1.5;
    }
    .topbar {
      background: linear-gradient(135deg, var(--primary-dark), var(--primary));
      color: #fff;
      padding: 14px 16px;
      position: sticky;
      top: 0;
      z-index: 30;
      box-shadow: 0 4px 16px rgba(15, 81, 50, 0.25);
    }
    .topbar-row { display: flex; align-items: center; justify-content: space-between; gap: 10px; }
    .brand { display: flex; align-items: center; gap: 10px; }
    .brand-logo {
      width: 44px; height: 44px; border-radius: 12px;
      background: rgba(255,255,255,0.14); border: 1px solid rgba(255,255,255,0.25);
      display: flex; align-items: center; justify-content: center; flex-shrink: 0;
    }
    .brand h1 { margin: 0; font-size: 16px; font-weight: 800; }
    .brand p { margin: 2px 0 0; font-size: 12px; color: #d1e7dd; }
    .icon-btn {
      background: rgba(255,255,255,0.15); border: 1px solid rgba(255,255,255,0.22);
      color: #fff; border-radius: 10px; padding: 8px 10px; font-size: 12px; font-weight: 700; cursor: pointer;
    }
    .alert-banner {
      margin: 12px 14px 0; background: var(--danger-bg); border: 1.5px solid #fca5a5;
      border-radius: var(--radius); padding: 12px; display: none;
    }
    .alert-banner.show { display: block; }
    .alert-header {
      display: flex; align-items: center; justify-content: space-between; gap: 8px;
      font-weight: 800; color: var(--danger); font-size: 13px;
    }
    .alert-list { margin-top: 8px; display: flex; flex-direction: column; gap: 8px; }
    .alert-item {
      background: #fff; border: 1px solid #fecaca; border-radius: 10px; padding: 8px 10px;
      display: flex; align-items: center; justify-content: space-between; gap: 8px; font-size: 12px;
    }
    .section-label {
      padding: 12px 14px 4px; font-size: 11px; font-weight: 800; color: var(--muted);
      display: flex; align-items: center; justify-content: space-between;
    }
    .tabs-scroll {
      display: flex; gap: 8px; overflow-x: auto; padding: 4px 14px 8px; scrollbar-width: none;
    }
    .tabs-scroll::-webkit-scrollbar { display: none; }
    .tab-chip {
      background: var(--card); border: 1px solid var(--border); color: var(--text);
      padding: 7px 12px; border-radius: 999px; font-size: 12px; font-weight: 700;
      white-space: nowrap; display: inline-flex; align-items: center; gap: 6px; cursor: pointer;
    }
    .tab-chip.active { background: var(--primary); color: #fff; border-color: var(--primary); }
    .tab-chip.muted-bell { opacity: 0.65; border-style: dashed; }
    .badge { background: rgba(0,0,0,0.08); padding: 1px 6px; border-radius: 999px; font-size: 11px; }
    .tab-chip.active .badge { background: rgba(255,255,255,0.22); }
    .bell-toggle { border: none; background: transparent; cursor: pointer; font-size: 13px; padding: 0; }
    .toolbar { padding: 6px 14px 10px; display: flex; gap: 8px; }
    .search-input {
      flex: 1; background: var(--card); border: 1px solid var(--border);
      border-radius: 12px; padding: 10px 12px; font-size: 13px; outline: none;
    }
    .cards-container { padding: 4px 14px 16px; display: flex; flex-direction: column; gap: 10px; }
    .prop-card {
      background: var(--card); border: 1px solid var(--border); border-radius: var(--radius);
      padding: 13px; box-shadow: 0 2px 8px rgba(0,0,0,0.03);
    }
    .prop-card.alert-active { border-color: #f87171; background: #fffafa; }
    .prop-top { display: flex; justify-content: space-between; align-items: flex-start; gap: 8px; }
    .prop-title { font-weight: 800; font-size: 14px; }
    .prop-sub { font-size: 12px; color: var(--muted); margin-top: 2px; }
    .status-pill { font-size: 11px; font-weight: 700; padding: 3px 8px; border-radius: 999px; white-space: nowrap; }
    .pill-ok { background: var(--ok-bg); color: var(--ok); }
    .pill-alert { background: var(--danger-bg); color: var(--danger); }
    .prop-grid {
      margin-top: 10px; padding-top: 10px; border-top: 1px dashed var(--border);
      display: grid; grid-template-columns: 1fr 1fr; gap: 6px 10px; font-size: 12px;
    }
    .prop-grid span { color: var(--muted); }
    .prop-actions { margin-top: 10px; display: flex; flex-wrap: wrap; gap: 6px; }
    .btn {
      border: 1px solid var(--border); background: var(--card); color: var(--text);
      border-radius: 9px; padding: 6px 10px; font-size: 12px; font-weight: 700; cursor: pointer;
    }
    .btn-primary { background: var(--primary); color: #fff; border-color: var(--primary); }
    .btn-danger { background: var(--danger); color: #fff; border-color: var(--danger); }
    .btn-warn { background: var(--warn-bg); color: var(--warn); border-color: #fcd34d; }
    .fab {
      position: fixed; left: 16px; bottom: 72px; width: 54px; height: 54px; border-radius: 50%;
      background: var(--primary); color: #fff; border: none; font-size: 26px;
      box-shadow: 0 8px 20px rgba(15, 81, 50, 0.35); cursor: pointer; z-index: 25;
    }
    .bottom-bar {
      position: fixed; bottom: 0; left: 0; right: 0; background: var(--card);
      border-top: 1px solid var(--border); display: grid; grid-template-columns: repeat(3, 1fr);
      padding: 6px 8px; z-index: 25;
    }
    .nav-btn {
      background: transparent; border: none; padding: 6px; border-radius: 10px;
      font-size: 11px; font-weight: 700; color: var(--muted); cursor: pointer;
      display: flex; flex-direction: column; align-items: center; gap: 2px;
    }
    .nav-btn.active { color: var(--primary); background: var(--primary-light); }
    .modal-backdrop {
      position: fixed; inset: 0; background: rgba(0,0,0,0.5); display: none;
      align-items: flex-end; justify-content: center; z-index: 50;
    }
    .modal-backdrop.show { display: flex; }
    .modal-sheet {
      background: var(--card); width: 100%; max-width: 600px; max-height: 90vh;
      overflow-y: auto; border-radius: 20px 20px 0 0; padding: 18px 16px 28px;
    }
    .modal-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 14px; }
    .modal-head h2 { margin: 0; font-size: 16px; }
    .form-group { margin-bottom: 11px; }
    .form-group label { display: block; font-size: 12px; font-weight: 700; margin-bottom: 4px; }
    .form-control { width: 100%; padding: 9px 11px; border: 1px solid var(--border); border-radius: 10px; font-size: 13px; background: #fff; }
    .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    .empty-state { text-align: center; padding: 36px 16px; color: var(--muted); font-size: 13px; }
    .hint { font-size: 11px; color: var(--muted); margin-top: 4px; }
  </style>
</head>
<body>

  <header class="topbar">
    <div class="topbar-row">
      <div class="brand">
        <div class="brand-logo" aria-hidden="true">
          <svg width="28" height="28" viewBox="0 0 128 128">
            <rect x="24" y="52" width="80" height="50" rx="6" fill="#ffffff"/>
            <polygon points="18,54 64,22 110,54" fill="#facc15"/>
            <rect x="54" y="72" width="20" height="30" rx="3" fill="#0f5132"/>
          </svg>
        </div>
        <div>
          <h1>مديرية بلديات محافظة ديالى</h1>
          <p>شعبة الأملاك والأراضي — متابعة العقود والتنبيهات</p>
        </div>
      </div>
      <div style="display:flex; gap:6px;">
        <button class="icon-btn" onclick="openSettingsModal()">🔔 التنبيهات</button>
        <button class="icon-btn" onclick="openInstallModal()">📲 مشاركة</button>
      </div>
    </div>
  </header>

  <section id="alertBanner" class="alert-banner">
    <div class="alert-header">
      <span id="alertSummaryText">⚠️ تنبيهات عقود متبقية على نهايتها 6 أشهر أو أقل</span>
      <button class="btn btn-danger" onclick="silenceAllAlerts()">إيقاف صوت/تنبيه الكل</button>
    </div>
    <div id="alertList" class="alert-list"></div>
  </section>

  <div class="section-label">
    <span>البلديات (اضغط 🔔 لكتم أو تفعيل تنبيهات البلدية)</span>
    <button class="btn" style="padding:3px 8px; font-size:11px;" onclick="addMunicipalityPrompt()">+ إضافة بلدية</button>
  </div>
  <div id="municipalityTabs" class="tabs-scroll"></div>

  <div class="section-label">
    <span>أقسام الأملاك (يُفتح قسم جديد تلقائياً عند كتابة نوع ملك غير موجود)</span>
  </div>
  <div id="categoryTabs" class="tabs-scroll"></div>

  <div class="toolbar">
    <input id="searchInput" class="search-input" type="text" placeholder="ابحث برقم الملك، المستأجر، القطعة، المقاطعة، أو الموقع..." oninput="renderAll()" />
  </div>

  <main id="propertiesList" class="cards-container"></main>

  <button class="fab" title="إضافة ملك" onclick="openPropertyModal()">+</button>

  <nav class="bottom-bar">
    <button class="nav-btn active" onclick="selectCategory('الكل')">
      <span>📋</span>
      <span>الكل</span>
    </button>
    <button class="nav-btn" onclick="exportData()">
      <span>📤</span>
      <span>تصدير البيانات</span>
    </button>
    <button class="nav-btn" onclick="document.getElementById('importFileInput').click()">
      <span>📥</span>
      <span>استيراد بيانات</span>
    </button>
    <input id="importFileInput" type="file" accept=".json" style="display:none" onchange="importData(event)" />
  </nav>

  <div id="propertyModal" class="modal-backdrop">
    <div class="modal-sheet">
      <div class="modal-head">
        <h2 id="propertyModalTitle">إضافة ملك جديد</h2>
        <button class="btn" onclick="closeModal('propertyModal')">إغلاق</button>
      </div>
      <form id="propertyForm" onsubmit="saveProperty(event)">
        <input type="hidden" id="propId" />

        <div class="form-row">
          <div class="form-group">
            <label>البلدية *</label>
            <select id="propMunicipality" class="form-control" required></select>
          </div>
          <div class="form-group">
            <label>رقم الملك *</label>
            <input id="propNumber" class="form-control" type="text" required placeholder="مثال: 104/م" />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label>اسم / نوع الملك *</label>
            <select id="propTypeSelect" class="form-control" onchange="toggleCustomType()">
              <option value="حانوت">حانوت</option>
              <option value="مساطحة">مساطحة</option>
              <option value="قاعة مناسبات">قاعة مناسبات</option>
              <option value="مشتل">مشتل</option>
              <option value="ساحة غاز">ساحة غاز</option>
              <option value="دار سكن">دار سكن</option>
              <option value="أخرى">أخرى (اكتب اسم الملك لفتح خانة له)</option>
            </select>
          </div>
          <div class="form-group" id="customTypeGroup" style="display:none;">
            <label>اكتب اسم الملك الجديد *</label>
            <input id="propCustomType" class="form-control" type="text" placeholder="مثال: كشك، محطة غسل..." />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label>رقم القطعة *</label>
            <input id="propPlot" class="form-control" type="text" required placeholder="مثال: 25" />
          </div>
          <div class="form-group">
            <label>المقاطعة *</label>
            <input id="propSector" class="form-control" type="text" required placeholder="مثال: 12 المنصورية" />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label>موقع الملك *</label>
            <input id="propLocation" class="form-control" type="text" required placeholder="مثال: الشارع العام - قرب السوق" />
          </div>
          <div class="form-group">
            <label>اسم المستأجر *</label>
            <input id="propTenant" class="form-control" type="text" required placeholder="الاسم الكامل للمستأجر" />
          </div>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label>تاريخ بداية العقد *</label>
            <input id="propStartDate" class="form-control" type="date" required onchange="recalcEndDate()" />
          </div>
          <div class="form-group">
            <label>مدة العقد (بالسنوات) *</label>
            <input id="propYears" class="form-control" type="number" min="1" max="50" step="1" value="3" required oninput="recalcEndDate()" />
          </div>
        </div>

        <div class="form-group">
          <label>تاريخ نهاية العقد (ينقص تلقائياً يوماً واحداً)</label>
          <input id="propEndDate" class="form-control" type="date" required />
          <div class="hint">مثال: بداية 2023-11-05 لمدة 3 سنوات ← نهاية 2026-11-04.</div>
        </div>

        <button type="submit" class="btn btn-primary" style="width:100%; padding:11px; font-size:14px;">حفظ بيانات الملك</button>
      </form>
    </div>
  </div>

  <div id="settingsModal" class="modal-backdrop">
    <div class="modal-sheet">
      <div class="modal-head">
        <h2>إعدادات التنبيهات والنغمات</h2>
        <button class="btn" onclick="closeModal('settingsModal')">إغلاق</button>
      </div>
      <div class="form-group">
        <label>تخصيص تنبيهات البلديات</label>
        <div style="display:flex; flex-wrap:wrap; gap:8px;">
          <button class="btn btn-primary" onclick="onlyMansouriyaAlerts()">تنبيهات بلدية المنصورية فقط (وكتم البقية)</button>
          <button class="btn" onclick="enableAllMunicipalityAlerts()">تفعيل تنبيهات جميع البلديات</button>
        </div>
      </div>
      <div class="form-group">
        <label>نغمة التنبيه المتكرر (يتكرر كل 20 ثانية حتى توقفه)</label>
        <select id="builtinToneSelect" class="form-control" onchange="selectBuiltinTone(this.value)">
          <option value="classic">نغمة إشعار كلاسيكية</option>
          <option value="urgent">تنبيه إداري متكرر</option>
          <option value="chime">رنين هادئ</option>
          <option value="custom">ملف صوتي مختار من الجهاز</option>
        </select>
        <div style="margin-top:8px; display:flex; gap:8px; flex-wrap:wrap;">
          <button class="btn" onclick="document.getElementById('customAudioInput').click()">اختيار ملف صوتي من الجهاز</button>
          <button class="btn btn-warn" onclick="playAlertSound()">تجربة النغمة الآن</button>
          <input id="customAudioInput" type="file" accept="audio/*" style="display:none" onchange="handleCustomAudio(event)" />
        </div>
        <div id="customAudioStatus" class="hint"></div>
      </div>
    </div>
  </div>

  <div id="installModal" class="modal-backdrop">
    <div class="modal-sheet">
      <div class="modal-head">
        <h2>مشاركة البيانات ونقلها لجهاز آخر</h2>
        <button class="btn" onclick="closeModal('installModal')">إغلاق</button>
      </div>
      <p style="font-size:13px;">
        لإرسال بيانات الأملاك إلى جهاز آخر أو شخص ثاني ليشاهد نفس المعلومات والتنبيهات: اضغط <strong>«تصدير البيانات»</strong> لحفظ ملف <code>.json</code>، وأرسله للجهاز الآخر ثم اضغط <strong>«استيراد بيانات»</strong>.
      </p>
    </div>
  </div>

  <script>
    const STORAGE_KEY = 'diyala_municipal_props_v1';
    const DEFAULT_MUNICIPALITIES = [
      'مديرية بلدية المنصورية',
      'مديرية بلدية السلام',
      'مديرية بلدية بعقوبة',
      'مديرية بلدية المقدادية',
      'مديرية بلدية الخالص',
      'مديرية بلدية خانقين'
    ];
    const BASE_CATEGORIES = ['الكل', 'حانوت', 'مساطحة', 'قاعة مناسبات', 'مشتل', 'ساحة غاز', 'دار سكن'];

    let state = loadState();
    let activeMunicipality = state.municipalities[0] || 'مديرية بلدية المنصورية';
    let activeCategory = 'الكل';
    let repeatIntervalId = null;

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) return JSON.parse(raw);
      } catch (e) {}
      const alertSettings = {};
      DEFAULT_MUNICIPALITIES.forEach(m => alertSettings[m] = true);
      return {
        municipalities: [...DEFAULT_MUNICIPALITIES],
        alertSettings,
        toneType: 'classic',
        customAudioData: null,
        customAudioName: '',
        silencedIds: [],
        properties: []
      };
    }

    function saveState() { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); }

    function computeEndDate(startStr, years) {
      if (!startStr || !years) return '';
      const [y, m, d] = startStr.split('-').map(Number);
      const dt = new Date(Date.UTC(y + Number(years), m - 1, d - 1));
      return dt.toISOString().slice(0, 10);
    }

    function recalcEndDate() {
      const s = document.getElementById('propStartDate').value;
      const y = document.getElementById('propYears').value;
      const computed = computeEndDate(s, y);
      if (computed) document.getElementById('propEndDate').value = computed;
    }

    function getDaysRemaining(endStr) {
      const today = new Date();
      const todayUTC = Date.UTC(today.getFullYear(), today.getMonth(), today.getDate());
      const [y, m, d] = endStr.split('-').map(Number);
      const endUTC = Date.UTC(y, m - 1, d);
      return Math.round((endUTC - todayUTC) / (1000 * 60 * 60 * 24));
    }

    function isWithinSixMonths(endStr) { return getDaysRemaining(endStr) <= 180; }

    function getAllCategories() {
      const extras = new Set();
      state.properties.forEach(p => {
        if (p.type && !BASE_CATEGORIES.includes(p.type)) extras.add(p.type);
      });
      return [...BASE_CATEGORIES, ...Array.from(extras)];
    }

    function addMunicipalityPrompt() {
      const name = prompt('اكتب اسم البلدية الجديدة (مثال: مديرية بلدية بلدروز):');
      if (!name || !name.trim()) return;
      const clean = name.trim();
      if (!state.municipalities.includes(clean)) {
        state.municipalities.push(clean);
        state.alertSettings[clean] = true;
        activeMunicipality = clean;
        saveState();
        renderAll();
      }
    }

    function toggleMunicipalityBell(event, muni) {
      event.stopPropagation();
      state.alertSettings[muni] = !state.alertSettings[muni];
      saveState();
      renderAll();
    }

    function onlyMansouriyaAlerts() {
      const target = 'مديرية بلدية المنصورية';
      if (!state.municipalities.includes(target)) state.municipalities.unshift(target);
      state.municipalities.forEach(m => state.alertSettings[m] = (m === target));
      activeMunicipality = target;
      saveState();
      renderAll();
      alert('تم تفعيل تنبيهات مديرية بلدية المنصورية فقط وكتم باقي البلديات.');
    }

    function enableAllMunicipalityAlerts() {
      state.municipalities.forEach(m => state.alertSettings[m] = true);
      saveState();
      renderAll();
    }

    function selectCategory(cat) {
      activeCategory = cat;
      document.querySelectorAll('.nav-btn').forEach((btn, idx) => {
        btn.classList.toggle('active', idx === 0 && cat === 'الكل');
      });
      renderAll();
    }

    function openPropertyModal(editItem = null) {
      const selectMuni = document.getElementById('propMunicipality');
      selectMuni.innerHTML = state.municipalities
        .map(m => `<option value="${escapeHtml(m)}">${escapeHtml(m)}</option>`).join('');

      if (editItem) {
        document.getElementById('propertyModalTitle').textContent = 'تعديل بيانات الملك';
        document.getElementById('propId').value = editItem.id;
        selectMuni.value = editItem.municipality;
        document.getElementById('propNumber').value = editItem.number;

        const typeSel = document.getElementById('propTypeSelect');
        const builtInOptions = Array.from(typeSel.options).map(o => o.value);
        if (builtInOptions.includes(editItem.type) && editItem.type !== 'أخرى') {
          typeSel.value = editItem.type;
          document.getElementById('customTypeGroup').style.display = 'none';
          document.getElementById('propCustomType').value = '';
        } else {
          typeSel.value = 'أخرى';
          document.getElementById('customTypeGroup').style.display = 'block';
          document.getElementById('propCustomType').value = editItem.type;
        }

        document.getElementById('propPlot').value = editItem.plot;
        document.getElementById('propSector').value = editItem.sector;
        document.getElementById('propLocation').value = editItem.location;
        document.getElementById('propTenant').value = editItem.tenant;
        document.getElementById('propStartDate').value = editItem.startDate;
        document.getElementById('propYears').value = editItem.years;
        document.getElementById('propEndDate').value = editItem.endDate;
      } else {
        document.getElementById('propertyModalTitle').textContent = 'إضافة ملك جديد';
        document.getElementById('propertyForm').reset();
        document.getElementById('propId').value = '';
        selectMuni.value = activeMunicipality;
        document.getElementById('customTypeGroup').style.display = 'none';
        document.getElementById('propStartDate').value = new Date().toISOString().slice(0, 10);
        document.getElementById('propYears').value = 3;
        recalcEndDate();
      }
      document.getElementById('propertyModal').classList.add('show');
    }

    function toggleCustomType() {
      const val = document.getElementById('propTypeSelect').value;
      document.getElementById('customTypeGroup').style.display = (val === 'أخرى') ? 'block' : 'none';
    }

    function saveProperty(e) {
      e.preventDefault();
      const id = document.getElementById('propId').value || ('p_' + Date.now());
      const muni = document.getElementById('propMunicipality').value;
      const number = document.getElementById('propNumber').value.trim();
      const selType = document.getElementById('propTypeSelect').value;
      const customType = document.getElementById('propCustomType').value.trim();
      const finalType = (selType === 'أخرى') ? (customType || 'أخرى') : selType;

      const plot = document.getElementById('propPlot').value.trim();
      const sector = document.getElementById('propSector').value.trim();
      const location = document.getElementById('propLocation').value.trim();
      const tenant = document.getElementById('propTenant').value.trim();
      const startDate = document.getElementById('propStartDate').value;
      const years = Number(document.getElementById('propYears').value);
      const endDate = document.getElementById('propEndDate').value || computeEndDate(startDate, years);

      const record = { id, municipality: muni, number, type: finalType, plot, sector, location, tenant, startDate, years, endDate };
      const idx = state.properties.findIndex(p => p.id === id);
      if (idx >= 0) state.properties[idx] = record;
      else state.properties.push(record);

      if (!isWithinSixMonths(endDate)) {
        state.silencedIds = state.silencedIds.filter(x => x !== id);
      }

      activeMunicipality = muni;
      activeCategory = finalType;
      saveState();
      closeModal('propertyModal');
      renderAll();
    }

    function deleteProperty(id) {
      if (!confirm('هل تريد حذف هذا الملك نهائياً؟')) return;
      state.properties = state.properties.filter(p => p.id !== id);
      state.silencedIds = state.silencedIds.filter(x => x !== id);
      saveState();
      renderAll();
    }

    function silenceSingleAlert(id) {
      if (!state.silencedIds.includes(id)) {
        state.silencedIds.push(id);
        saveState();
        renderAlertsBanner();
      }
    }

    function silenceAllAlerts() {
      const activeIds = getActiveAlertProperties().map(p => p.id);
      state.silencedIds = Array.from(new Set([...state.silencedIds, ...activeIds]));
      saveState();
      renderAlertsBanner();
    }

    function getActiveAlertProperties() {
      return state.properties.filter(p => {
        const bellEnabled = state.alertSettings[p.municipality] !== false;
        return bellEnabled && isWithinSixMonths(p.endDate) && !state.silencedIds.includes(p.id);
      });
    }

    function renderAlertsBanner() {
      const activeAlerts = getActiveAlertProperties();
      const banner = document.getElementById('alertBanner');
      const list = document.getElementById('alertList');
      if (!activeAlerts.length) {
        banner.classList.remove('show');
        list.innerHTML = '';
        return;
      }
      banner.classList.add('show');
      document.getElementById('alertSummaryText').textContent =
        `⚠️ تنبيهات نشطة (${activeAlerts.length}) — يتبقى 6 أشهر أو أقل على نهاية العقد`;
      list.innerHTML = activeAlerts.map(p => {
        const days = getDaysRemaining(p.endDate);
        const statusText = days < 0 ? `منتهي منذ ${Math.abs(days)} يوم` : `متبقي ${days} يوم`;
        return `
          <div class="alert-item">
            <div>
              <strong>${escapeHtml(p.municipality)}</strong> — ${escapeHtml(p.type)} رقم (${escapeHtml(p.number)})
              <br/><span style="color:#b91c1c;">المستأجر: ${escapeHtml(p.tenant)} | نهاية العقد: ${p.endDate} (${statusText})</span>
            </div>
            <button class="btn" onclick="silenceSingleAlert('${p.id}')">إيقاف التنبيه</button>
          </div>
        `;
      }).join('');
    }

    function playAlertSound() {
      if (state.toneType === 'custom' && state.customAudioData) {
        new Audio(state.customAudioData).play().catch(() => {});
        return;
      }
      try {
        const AudioCtx = window.AudioContext || window.webkitAudioContext;
        const ctx = new AudioCtx();
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.connect(gain);
        gain.connect(ctx.destination);
        if (state.toneType === 'urgent') {
          osc.type = 'square';
          osc.frequency.setValueAtTime(880, ctx.currentTime);
          osc.frequency.setValueAtTime(660, ctx.currentTime + 0.18);
          gain.gain.setValueAtTime(0.12, ctx.currentTime);
          osc.start(); osc.stop(ctx.currentTime + 0.4);
        } else if (state.toneType === 'chime') {
          osc.type = 'sine';
          osc.frequency.setValueAtTime(523.25, ctx.currentTime);
          osc.frequency.setValueAtTime(783.99, ctx.currentTime + 0.15);
          gain.gain.setValueAtTime(0.15, ctx.currentTime);
          osc.start(); osc.stop(ctx.currentTime + 0.45);
        } else {
          osc.type = 'triangle';
          osc.frequency.setValueAtTime(740, ctx.currentTime);
          osc.frequency.setValueAtTime(987.77, ctx.currentTime + 0.14);
          gain.gain.setValueAtTime(0.15, ctx.currentTime);
          osc.start(); osc.stop(ctx.currentTime + 0.35);
        }
      } catch (e) {}
    }

    function startRepeatLoop() {
      if (repeatIntervalId) clearInterval(repeatIntervalId);
      repeatIntervalId = setInterval(() => {
        if (getActiveAlertProperties().length > 0) {
          renderAlertsBanner();
          playAlertSound();
        }
      }, 20000);
    }

    function selectBuiltinTone(val) { state.toneType = val; saveState(); playAlertSound(); }

    function handleCustomAudio(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        state.customAudioData = reader.result;
        state.customAudioName = file.name;
        state.toneType = 'custom';
        document.getElementById('builtinToneSelect').value = 'custom';
        document.getElementById('customAudioStatus').textContent = 'الملف المختار: ' + file.name;
        saveState();
        playAlertSound();
      };
      reader.readAsDataURL(file);
    }

    function renderAll() {
      renderAlertsBanner();
      const muniTabs = document.getElementById('municipalityTabs');
      muniTabs.innerHTML = state.municipalities.map(m => {
        const count = state.properties.filter(p => p.municipality === m).length;
        const bellOn = state.alertSettings[m] !== false;
        return `
          <div class="tab-chip ${m === activeMunicipality ? 'active' : ''} ${!bellOn ? 'muted-bell' : ''}" onclick="activeMunicipality='${escapeJs(m)}'; renderAll();">
            <span>${escapeHtml(m)}</span>
            <span class="badge">${count}</span>
            <button class="bell-toggle" title="تفعيل/كتم تنبيهات البلدية" onclick="toggleMunicipalityBell(event, '${escapeJs(m)}')">${bellOn ? '🔔' : '🔕'}</button>
          </div>
        `;
      }).join('');

      const cats = getAllCategories();
      const muniProps = state.properties.filter(p => p.municipality === activeMunicipality);
      document.getElementById('categoryTabs').innerHTML = cats.map(c => {
        const count = (c === 'الكل') ? muniProps.length : muniProps.filter(p => p.type === c).length;
        return `
          <div class="tab-chip ${c === activeCategory ? 'active' : ''}" onclick="activeCategory='${escapeJs(c)}'; renderAll();">
            <span>${escapeHtml(c)}</span>
            <span class="badge">${count}</span>
          </div>
        `;
      }).join('');

      const q = (document.getElementById('searchInput').value || '').trim().toLowerCase();
      const filtered = muniProps.filter(p => {
        const matchCat = (activeCategory === 'الكل') || (p.type === activeCategory);
        const matchQ = !q || [p.number, p.type, p.plot, p.sector, p.location, p.tenant]
          .some(v => String(v || '').toLowerCase().includes(q));
        return matchCat && matchQ;
      });

      const listEl = document.getElementById('propertiesList');
      if (!filtered.length) {
        listEl.innerHTML = `<div class="empty-state">لا توجد أملاك مسجلة في هذا القسم حالياً. اضغط على زر <strong>+</strong> لإضافة ملك جديد.</div>`;
        return;
      }

      listEl.innerHTML = filtered.map(p => {
        const days = getDaysRemaining(p.endDate);
        const alertDue = isWithinSixMonths(p.endDate);
        const silenced = state.silencedIds.includes(p.id);
        const badgeClass = (days < 0 || alertDue) ? 'pill-alert' : 'pill-ok';
        const badgeLabel = days < 0 ? `منتهي منذ ${Math.abs(days)} يوم` : (alertDue ? `تنبيه: متبقي ${days} يوم` : `ساري (متبقي ${days} يوم)`);
        return `
          <article class="prop-card ${alertDue && !silenced ? 'alert-active' : ''}">
            <div class="prop-top">
              <div>
                <div class="prop-title">${escapeHtml(p.type)} — رقم الملك: ${escapeHtml(p.number)}</div>
                <div class="prop-sub">المستأجر: <strong>${escapeHtml(p.tenant)}</strong> | ${escapeHtml(p.municipality)}</div>
              </div>
              <span class="status-pill ${badgeClass}">${badgeLabel}</span>
            </div>
            <div class="prop-grid">
              <div><span>القطعة:</span> <strong>${escapeHtml(p.plot)}</strong></div>
              <div><span>المقاطعة:</span> <strong>${escapeHtml(p.sector)}</strong></div>
              <div><span>الموقع:</span> <strong>${escapeHtml(p.location)}</strong></div>
              <div><span>مدة العقد:</span> <strong>${p.years} سنة</strong></div>
              <div><span>بداية العقد:</span> <strong>${p.startDate}</strong></div>
              <div><span>نهاية العقد:</span> <strong>${p.endDate}</strong></div>
            </div>
            <div class="prop-actions">
              <button class="btn" onclick='openPropertyModal(${JSON.stringify(p).replace(/'/g, "&#39;")})'>تعديل</button>
              <button class="btn btn-danger" onclick="deleteProperty('${p.id}')">حذف</button>
              ${alertDue && !silenced ? `<button class="btn btn-warn" onclick="silenceSingleAlert('${p.id}')">إيقاف التنبيه</button>` : ''}
            </div>
          </article>
        `;
      }).join('');
    }

    function openSettingsModal() {
      document.getElementById('builtinToneSelect').value = state.toneType || 'classic';
      document.getElementById('customAudioStatus').textContent = state.customAudioName ? ('الملف المختار: ' + state.customAudioName) : '';
      document.getElementById('settingsModal').classList.add('show');
    }

    function openInstallModal() { document.getElementById('installModal').classList.add('show'); }
    function closeModal(id) { document.getElementById(id).classList.remove('show'); }

    function exportData() {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url; a.download = 'diyala_municipal_properties.json'; a.click();
      URL.revokeObjectURL(url);
    }

    function importData(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const parsed = JSON.parse(reader.result);
          if (parsed && Array.isArray(parsed.properties)) {
            state = { ...loadState(), ...parsed };
            if (!state.municipalities.includes(activeMunicipality)) {
              activeMunicipality = state.municipalities[0] || 'مديرية بلدية المنصورية';
            }
            saveState(); renderAll();
            alert('تم استيراد بيانات الأملاك والتنبيهات بنجاح.');
          }
        } catch (err) { alert('ملف البيانات غير صالح.'); }
      };
      reader.readAsText(file);
    }

    function escapeHtml(str) {
      return String(str || '').replace(/[&<>"']/g, m => ({ '&':'&amp;', '<':'&lt;', '>':'&gt;', '"':'&quot;', "'":'&#39;' }[m]));
    }
    function escapeJs(str) { return String(str || '').replace(/\\/g, '\\\\').replace(/'/g, "\\'"); }

    renderAll();
    startRepeatLoop();
  </script>
</body>
</html>
