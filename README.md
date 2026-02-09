<!doctype html>
<html lang="ja">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>年齢計算（世界観 +58年 / 2084基準）</title>
  <style>
    :root { color-scheme: light dark; }
    body { font-family: system-ui, -apple-system, "Segoe UI", sans-serif; line-height: 1.5; margin: 24px; }
    .wrap { max-width: 900px; margin: 0 auto; }
    h1 { font-size: 20px; margin: 0 0 12px; }
    .card { border: 1px solid rgba(127,127,127,.35); border-radius: 12px; padding: 16px; margin: 12px 0; }
    .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    @media (max-width: 760px){ .grid { grid-template-columns: 1fr; } }
    label { display:block; font-size: 13px; opacity: .9; margin-bottom: 6px; }
    input, select { width: 100%; padding: 10px 12px; border-radius: 10px; border: 1px solid rgba(127,127,127,.45); background: transparent; }
    .row { display:flex; gap: 10px; align-items: center; flex-wrap: wrap; }
    .row > * { flex: 1; }
    .row .fixed { flex: 0 0 auto; }
    .pill { display:inline-flex; gap: 8px; align-items:center; padding: 6px 10px; border-radius: 999px; border: 1px solid rgba(127,127,127,.35); }
    .muted { opacity: .8; font-size: 13px; }
    .out { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; white-space: pre-wrap; }
    .warn { color: #b00020; }
    button { padding: 10px 12px; border-radius: 10px; border: 1px solid rgba(127,127,127,.45); background: transparent; cursor: pointer; }
    button:hover { filter: brightness(1.05); }
  </style>
</head>
<body>
<div class="wrap">
  <h1>年齢計算（現実年 ↔ 世界観年：+58年 / 2026=2084）</h1>
  <div class="muted">
    入力した「基準日（年月日）＋その時の年齢」から、今日時点の年齢を計算します。<br/>
    ※誕生日（月日）が不明な場合、現在年齢は<strong>範囲</strong>でしか確定できません（情報上の制約）。
  </div>

  <div class="card">
    <div class="row">
      <div class="fixed pill">
        <span>年の入力モード</span>
      </div>
      <div class="pill">
        <input id="modeReal" type="radio" name="mode" value="real" checked />
        <label for="modeReal" style="margin:0;">現実年（例：2026）</label>
      </div>
      <div class="pill">
        <input id="modeWorld" type="radio" name="mode" value="world" />
        <label for="modeWorld" style="margin:0;">世界観年（例：2084）</label>
      </div>
      <button id="btnToday" class="fixed">今日をセット</button>
    </div>
  </div>

  <div class="card">
    <div class="grid">
      <div>
        <label for="refDate">基準日（その年齢が確定している日）</label>
        <input id="refDate" type="date" />
        <div id="refHint" class="muted"></div>
      </div>
      <div>
        <label for="refAge">その時の年齢（整数）</label>
        <input id="refAge" type="number" min="0" step="1" placeholder="例：42" />
      </div>
    </div>
  </div>

  <div class="card">
    <div class="grid">
      <div>
        <label for="nowDate">現在日（既定：今日）</label>
        <input id="nowDate" type="date" />
        <div id="nowHint" class="muted"></div>
      </div>
      <div>
        <label>誕生日（月日）</label>
        <div class="row">
          <select id="bMonth" aria-label="birth month"></select>
          <select id="bDay" aria-label="birth day"></select>
        </div>
        <div class="row" style="margin-top:10px;">
          <div class="pill fixed">
            <input id="bUnknown" type="checkbox" />
            <label for="bUnknown" style="margin:0;">誕生日が不明</label>
          </div>
          <div class="muted">（分かるなら入れた方が“確定”できます）</div>
        </div>
      </div>
    </div>

    <div style="margin-top:12px;">
      <label>2/29生まれの扱い（非うるう年）</label>
      <div class="row">
        <div class="pill">
          <input id="ruleFeb28" type="radio" name="feb29rule" value="feb28" checked />
          <label for="ruleFeb28" style="margin:0;">2/28に年齢加算（一般的）</label>
        </div>
        <div class="pill">
          <input id="ruleMar1" type="radio" name="feb29rule" value="mar1" />
          <label for="ruleMar1" style="margin:0;">3/1に年齢加算</label>
        </div>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="row">
      <button id="btnCalc" class="fixed">計算</button>
      <div class="muted">入力を変えるたび自動計算もします</div>
    </div>
    <div id="error" class="warn" style="margin-top:10px;"></div>
    <div id="output" class="out" style="margin-top:12px;"></div>
  </div>
</div>

<script>
(() => {
  const WORLD_OFFSET = 58;

  const $ = (id) => document.getElementById(id);

  const modeReal = $("modeReal");
  const modeWorld = $("modeWorld");
  const btnToday = $("btnToday");

  const refDate = $("refDate");
  const refAge  = $("refAge");
  const nowDate = $("nowDate");

  const bMonth = $("bMonth");
  const bDay   = $("bDay");
  const bUnknown = $("bUnknown");

  const ruleFeb28 = $("ruleFeb28");
  const ruleMar1  = $("ruleMar1");

  const refHint = $("refHint");
  const nowHint = $("nowHint");
  const out = $("output");
  const err = $("error");
  const btnCalc = $("btnCalc");

  // ---------- Date helpers (Y/M/D based, timezone-safe-ish via UTC noon) ----------
  const pad2 = (n) => String(n).padStart(2, "0");

  function isLeapYear(y){
    return (y % 4 === 0 && y % 100 !== 0) || (y % 400 === 0);
  }

  function daysInMonth(y, m){
    // m: 1-12
    return new Date(Date.UTC(y, m, 0)).getUTCDate();
  }

  function clampDay(y, m, d){
    return Math.min(d, daysInMonth(y, m));
  }

  function parseISO(iso){
    // "YYYY-MM-DD"
    if (!iso || !/^\d{4}-\d{2}-\d{2}$/.test(iso)) return null;
    const [y, m, d] = iso.split("-").map(Number);
    return { y, m, d };
  }

  function ymdToISO(ymd){
    return `${ymd.y}-${pad2(ymd.m)}-${pad2(ymd.d)}`;
  }

  function ymdToUTCDate(ymd){
    // UTC noon to avoid DST edges
    return new Date(Date.UTC(ymd.y, ymd.m - 1, ymd.d, 12, 0, 0));
  }

  function utcDateToYMD(date){
    return { y: date.getUTCFullYear(), m: date.getUTCMonth() + 1, d: date.getUTCDate() };
  }

  function addDays(ymd, delta){
    const dt = ymdToUTCDate(ymd);
    dt.setUTCDate(dt.getUTCDate() + delta);
    return utcDateToYMD(dt);
  }

  function shiftYearsKeepingMD(ymd, deltaYears){
    const y = ymd.y + deltaYears;
    const m = ymd.m;
    const d = clampDay(y, m, ymd.d);
    return { y, m, d };
  }

  function compareMonthDay(m1, d1, m2, d2){
    if (m1 !== m2) return m1 - m2;
    return d1 - d2;
  }

  function getFeb29Rule(){
    return ruleMar1.checked ? "mar1" : "feb28";
  }

  function effectiveBirthdayInYear(bM, bD, year, rule){
    if (bM === 2 && bD === 29 && !isLeapYear(year)){
      return rule === "feb28" ? { m: 2, d: 28 } : { m: 3, d: 1 };
    }
    return { m: bM, d: clampDay(year, bM, bD) };
  }

  function hasHadBirthdayThisYear(now, bM, bD, rule){
    const eff = effectiveBirthdayInYear(bM, bD, now.y, rule);
    return compareMonthDay(now.m, now.d, eff.m, eff.d) >= 0;
  }

  function calcAgeFromBirth(birth, now, rule){
    let years = now.y - birth.y;
    const had = hasHadBirthdayThisYear(now, birth.m, birth.d, rule);
    if (!had) years -= 1;
    return years;
  }

  // ---------- Mode conversion ----------
  function getMode(){
    return modeWorld.checked ? "world" : "real";
  }

  function toInternalReal(ymd, mode){
    // internal = real-year calendar for calculation
    if (mode === "world") return { ...ymd, y: ymd.y - WORLD_OFFSET };
    return { ...ymd };
  }

  function fromInternalReal(ymdReal, mode){
    if (mode === "world") return { ...ymdReal, y: ymdReal.y + WORLD_OFFSET };
    return { ...ymdReal };
  }

  function formatPair(ymdInternalReal, mode){
    const shown = fromInternalReal(ymdInternalReal, mode);
    const other = fromInternalReal(ymdInternalReal, mode === "world" ? "real" : "world");
    const shownLabel = mode === "world" ? "世界観" : "現実";
    const otherLabel = mode === "world" ? "現実" : "世界観";
    return `${shownLabel}: ${ymdToISO(shown)} / ${otherLabel}: ${ymdToISO(other)}`;
  }

  // ---------- UI init ----------
  function fillMonthDaySelectors(){
    bMonth.innerHTML = "";
    for (let m = 1; m <= 12; m++){
      const opt = document.createElement("option");
      opt.value = String(m);
      opt.textContent = `${m}月`;
      bMonth.appendChild(opt);
    }
    bMonth.value = "1";

    function refillDays(){
      const m = Number(bMonth.value);
      bDay.innerHTML = "";
      // 最大31（入力年に依存しない選択肢にする）
      for (let d = 1; d <= 31; d++){
        const opt = document.createElement("option");
        opt.value = String(d);
        opt.textContent = `${d}日`;
        bDay.appendChild(opt);
      }
      bDay.value = "1";
    }
    refillDays();
    bMonth.addEventListener("change", () => { refillDays(); compute(); });
  }

  function todayLocalYMD(){
    const n = new Date();
    return { y: n.getFullYear(), m: n.getMonth()+1, d: n.getDate() };
  }

  function setTodayIntoFields(){
    const mode = getMode();
    const todayReal = todayLocalYMD();
    const todayShown = (mode === "world")
      ? { ...todayReal, y: todayReal.y + WORLD_OFFSET }
      : todayReal;

    if (!refDate.value) refDate.value = ymdToISO(todayShown);
    nowDate.value = ymdToISO(todayShown);

    updateHints();
    compute();
  }

  function updateHints(){
    const mode = getMode();
    const ref = parseISO(refDate.value);
    const now = parseISO(nowDate.value);

    if (ref){
      const refInternal = toInternalReal(ref, mode);
      refHint.textContent = formatPair(refInternal, mode);
    } else {
      refHint.textContent = "";
    }

    if (now){
      const nowInternal = toInternalReal(now, mode);
      nowHint.textContent = formatPair(nowInternal, mode);
    } else {
      nowHint.textContent = "";
    }
  }

  // モード切替時：日付の意味が変わらないように自動変換
  let lastMode = "real";
  function onModeChange(){
    const newMode = getMode();
    const oldMode = lastMode;

    const r = parseISO(refDate.value);
    const n = parseISO(nowDate.value);

    if (r){
      const internal = toInternalReal(r, oldMode);
      refDate.value = ymdToISO(fromInternalReal(internal, newMode));
    }
    if (n){
      const internal = toInternalReal(n, oldMode);
      nowDate.value = ymdToISO(fromInternalReal(internal, newMode));
    }

    lastMode = newMode;
    updateHints();
    compute();
  }

  // ---------- Core calc ----------
  function compute(){
    err.textContent = "";
    out.textContent = "";

    updateHints();

    const mode = getMode();
    const rule = getFeb29Rule();

    const refRaw = parseISO(refDate.value);
    const nowRaw = parseISO(nowDate.value);

    const ageAtRef = Number(refAge.value);

    if (!refRaw || !nowRaw){
      err.textContent = "基準日と現在日を入力してください。";
      return;
    }
    if (!Number.isInteger(ageAtRef) || ageAtRef < 0){
      err.textContent = "「その時の年齢」は0以上の整数で入力してください。";
      return;
    }

    const ref = toInternalReal(refRaw, mode);
    const now = toInternalReal(nowRaw, mode);

    // 日付順チェック
    const refDt = ymdToUTCDate(ref);
    const nowDt = ymdToUTCDate(now);
    if (nowDt < refDt){
      err.textContent = "現在日が基準日より前です（未来→過去への計算になります）。";
      // 続行は可能なので返さない
    }

    const birthdayUnknown = bUnknown.checked;

    const m = Number(bMonth.value);
    const d = Number(bDay.value);

    // build output header
    let text = "";
    text += `基準日: ${formatPair(ref, mode)}\n`;
    text += `現在日: ${formatPair(now, mode)}\n`;
    text += `基準日の年齢: ${ageAtRef}\n\n`;

    if (!birthdayUnknown){
      // 誕生日あり → 生年月日を特定して厳密計算
      // ref日にその年の誕生日が来ているかで birthYear が変わる
      const hadRef = hasHadBirthdayThisYear(ref, m, d, rule);
      const birthYear = hadRef ? (ref.y - ageAtRef) : (ref.y - ageAtRef - 1);

      // 生年が2/29になり得ない矛盾チェック
      if (m === 2 && d === 29 && !isLeapYear(birthYear)){
        err.textContent = "入力条件だと「2/29生まれ」が成立しません（生年がうるう年になりません）。誕生日の指定か、基準日/年齢を見直してください。";
        return;
      }

      const birth = { y: birthYear, m, d };
      const currentAge = calcAgeFromBirth(birth, now, rule);

      text += `誕生日（月日）: ${m}/${d}\n`;
      text += `推定生年月日: ${formatPair(birth, mode)}\n`;
      text += `\n=> 現在年齢（確定）: ${currentAge}\n`;
    } else {
      // 誕生日不明 → 可能な生年月日レンジから現在年齢レンジ
      // birthLatest: refからage年戻した日（同月日） → 最も若い
      const birthLatest = shiftYearsKeepingMD(ref, -ageAtRef);

      // birthEarliest: refから(age+1)年戻した日 + 1日 → 最も年長
      const birthEarliest = addDays(shiftYearsKeepingMD(ref, -(ageAtRef + 1)), 1);

      const minAge = calcAgeFromBirth(birthLatest, now, rule);
      const maxAge = calcAgeFromBirth(birthEarliest, now, rule);

      text += `誕生日: 不明\n`;
      text += `可能な生年月日範囲（概算）:\n`;
      text += `  - 最も年長: ${formatPair(birthEarliest, mode)}\n`;
      text += `  - 最も若い: ${formatPair(birthLatest, mode)}\n`;
      text += `\n=> 現在年齢（範囲）: ${Math.min(minAge, maxAge)} 〜 ${Math.max(minAge, maxAge)}\n`;
      text += `   ※誕生日（月日）が分かると1つに確定します。\n`;
    }

    out.textContent = text;
  }

  // ---------- Events ----------
  btnCalc.addEventListener("click", compute);
  btnToday.addEventListener("click", () => {
    // 今日をセット（モードに合わせる）
    // refDateは未入力なら入れる。nowDateは上書き。
    const mode = getMode();
    const todayReal = todayLocalYMD();
    const todayShown = (mode === "world")
      ? { ...todayReal, y: todayReal.y + WORLD_OFFSET }
      : todayReal;

    if (!refDate.value) refDate.value = ymdToISO(todayShown);
    nowDate.value = ymdToISO(todayShown);
    updateHints();
    compute();
  });

  [refDate, refAge, nowDate, bMonth, bDay, bUnknown, ruleFeb28, ruleMar1].forEach(el => {
    el.addEventListener("input", compute);
    el.addEventListener("change", compute);
  });

  // 誕生日不明なら月日入力を無効化
  function syncBirthdayDisabled(){
    const dis = bUnknown.checked;
    bMonth.disabled = dis;
    bDay.disabled = dis;
  }
  bUnknown.addEventListener("change", () => { syncBirthdayDisabled(); compute(); });

  modeReal.addEventListener("change", onModeChange);
  modeWorld.addEventListener("change", onModeChange);

  // init
  fillMonthDaySelectors();
  syncBirthdayDisabled();

  // デフォルト値：今日（現実モードなら現実年、世界観モードなら世界観年）
  setTodayIntoFields();
})();
</script>
</body>
</html>
