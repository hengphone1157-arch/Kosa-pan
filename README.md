# Kosa-pan
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>การเดินทางของราชทูตโกษาปาน</title>
  <style>
    :root {
      --navy: #0e1d34;
      --navy-2: #183054;
      --gold: #c9a24d;
      --cream: #fbf6ea;
      --ink: #1b2430;
      --ok: #1b7f4c;
      --bad: #b83227;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Noto Sans Thai", sans-serif;
      background: linear-gradient(180deg, var(--navy), var(--navy-2));
      color: var(--ink);
      min-height: 100vh;
      padding: 16px;
    }
    .wrap {
      max-width: 760px;
      margin: 0 auto;
    }
    .card {
      background: var(--cream);
      border: 2px solid var(--gold);
      border-radius: 18px;
      padding: 20px;
      margin-bottom: 14px;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.25);
    }
    .screen { display: none; }
    .screen.active { display: block; }
    h1, h2, h3 { margin: 0 0 10px; color: var(--navy); }
    .muted { color: #526071; font-size: 0.95rem; }
    .row { display: flex; gap: 10px; flex-wrap: wrap; align-items: center; }
    .grid-2 { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 10px; }
    @media (max-width: 560px) { .grid-2 { grid-template-columns: 1fr; } }
    input[type="text"] {
      flex: 1;
      min-width: 200px;
      padding: 12px 14px;
      border-radius: 12px;
      border: 1.5px solid #9aa8b8;
      font-size: 1rem;
      background: #fff;
    }
    button {
      border: 0;
      border-radius: 12px;
      padding: 11px 16px;
      font-size: 0.96rem;
      font-weight: 700;
      cursor: pointer;
      background: var(--navy);
      color: #fff;
    }
    button.gold { background: var(--gold); color: var(--navy); }
    button.ghost { background: #e6dfd0; color: var(--navy); }
    button.small { padding: 7px 11px; font-size: 0.85rem; }
    .choice {
      width: 100%;
      text-align: left;
      background: #fff;
      color: var(--ink);
      border: 1.5px solid #cfd6df;
      margin-bottom: 8px;
    }
    .choice.ok { border-color: var(--ok); background: #e6f6ee; color: var(--ok); }
    .choice.bad { border-color: var(--bad); background: #fdeceb; color: var(--bad); }
    .explain {
      margin-top: 10px;
      padding: 12px 14px;
      border-radius: 12px;
      background: #eef3f8;
      border-left: 4px solid var(--navy);
    }
    .slot {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      background: #fff;
      border: 1.5px dashed #8a99ad;
      border-radius: 12px;
      padding: 10px 12px;
      margin-bottom: 8px;
    }
    .pill {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 700;
      background: var(--navy);
      color: #fff;
    }
    table { width: 100%; border-collapse: collapse; font-size: 0.92rem; }
    th, td { padding: 8px; border-bottom: 1px solid #ddd4c2; text-align: left; }
    .status { font-size: 0.88rem; color: var(--navy-2); margin-top: 6px; }
  </style>
</head>
<body>
  <div class="wrap">
    <!-- หน้า 1: ลงนามผู้เล่น -->
    <section id="screen-home" class="screen active card">
      <span class="pill">ราชทูตอยุธยา • พ.ศ. 2228</span>
      <h1 style="margin-top:10px;">การเดินทางของราชทูตโกษาปาน</h1>
      <p class="muted">ลงนามผู้เล่นแยกแต่ละรอบ เส้นทางต่อเนื่อง 10 ด่าน (คำถามประวัติศาสตร์ 8 ด่าน + จัดขบวนเดินทูต 2 ด่าน) เต็ม 500 คะแนน</p>

      <div class="row" style="margin:14px 0;">
        <input id="player-name" type="text" autocomplete="off" placeholder="กรอกชื่อผู้เล่นคนใหม่..." />
        <button class="gold" id="btn-start">เริ่มเดินทาง</button>
      </div>

      <div class="row">
        <button class="ghost small" id="btn-test-audio">🔊 ทดสอบเสียง</button>
        <button class="ghost small" id="btn-toggle-auto">🗣️ อ่านอัตโนมัติ: เปิด</button>
        <button class="ghost small" id="btn-rate">⚡ 1.25x</button>
        <button class="ghost small" id="btn-open-lb">📊 อันดับ Top 10</button>
      </div>
      <div class="status" id="audio-status">พร้อมปลดล็อกเสียงผู้ชายภาษาไทย (หากแอปจำลองบล็อกเสียงพูด จะใช้เสียงเอฟเฟกต์แทน)</div>
    </section>

    <!-- หน้า 2: เล่นเกม 10 ด่าน -->
    <section id="screen-game" class="screen">
      <div class="card">
        <div class="row" style="justify-content:space-between;">
          <div><strong id="hud-player">-</strong> • <span id="hud-stage">ด่าน 1/10</span></div>
          <div>คะแนน: <strong id="hud-score">0</strong> / 500</div>
        </div>
        <div class="row" style="margin-top:10px;">
          <button class="small gold" id="btn-speak">🔊 ฟังเนื้อเรื่อง+คำถาม</button>
          <button class="small ghost" id="btn-stop-speak">⏹️ หยุด</button>
          <button class="small ghost" id="btn-quit">เปลี่ยนผู้เล่น</button>
        </div>
      </div>

      <div class="card" id="stage-box"></div>
    </section>

    <!-- หน้า 3: สรุปผลและอันดับ -->
    <section id="screen-result" class="screen card">
      <h2>สรุปผลการเดินทาง</h2>
      <p id="result-summary"></p>
      <div id="result-grade" class="pill" style="margin-bottom:12px;">-</div>
      <h3>ตารางอันดับ Top 10 (แยกแต่ละรอบ)</h3>
      <table>
        <thead>
          <tr><th>#</th><th>ผู้เล่น</th><th>รวม</th><th>เกณฑ์</th></tr>
        </thead>
        <tbody id="lb-body"></tbody>
      </table>
      <div class="row" style="margin-top:14px;">
        <button class="gold" id="btn-play-again">ผู้เล่นคนถัดไป</button>
      </div>
    </section>
  </div>

  <script>
    const STORAGE_KEY = "kosa_pan_lb_v1";
    const RATES = [1.25, 1.4, 1.0];
    let rateIdx = 0;
    let autoSpeak = true;
    let audioCtx = null;

    const STAGES = [
      { type: "quiz", title: "ด่าน 1: กรุงศรีอยุธยา", story: "ธันวาคม พ.ศ. 2228 คณะทูตสยามเตรียมลงเรือออกเดินทางสู่ราชสำนักฝรั่งเศส", q: "ใครเป็นผู้แต่งตั้งราชทูตออกไปเจริญสัมพันธไมตรีกับฝรั่งเศส?", choices: ["สมเด็จพระนารายณ์มหาราช", "สมเด็จพระเพทราชา", "สมเด็จพระเจ้าอยู่หัวท้ายสระ", "พระเจ้าปราสาททอง"], ans: 0, why: "สมเด็จพระนารายณ์มหาราชทรงส่งคณะทูตชุดโกษาปานไปเจริญสัมพันธไมตรีกับพระเจ้าหลุยส์ที่ 14" },
      { type: "quiz", title: "ด่าน 2: ปัตตาเวีย", story: "เรือแวะพักเติมเสบียงและตรวจสภาพเรือในน่านน้ำหมู่เกาะ", q: "จุดแวะพักสำคัญช่วงต้นของการเดินเรือคือเมืองใด?", choices: ["ปัตตาเวีย", "มาร์กเซย", "ลิสบอน", "มาเก๊า"], ans: 0, why: "คณะทูตแวะพักและจัดเตรียมเสบียงบริเวณปัตตาเวียก่อนข้ามมหาสมุทร" },
      { type: "quiz", title: "ด่าน 3: มหาสมุทรอินเดีย", story: "ลมมรสุมเปลี่ยนทิศ กลางทะเลกว้างต้องอาศัยการเดินเรืออย่างระมัดระวัง", q: "อุปสรรคหลักของการเดินเรือไกลในสมัยนั้นคืออะไร?", choices: ["ลมฟ้าอากาศและโรคภัยบนเรือ", "เส้นทางรถไฟขาด", "สัญญาณวิทยุขัดข้อง", "ด่านศุลกากรปิด"], ans: 0, why: "การเดินเรือไกลต้องเผชิญพายุ ลมมรสุม และความเจ็บป่วยจากการขาดอาหารสด" },
      { type: "quiz", title: "ด่าน 4: แหลมกู๊ดโฮป", story: "เรืออ้อมปลายทวีปแอฟริกาท่ามกลางคลื่นลมแรง", q: "แหลมกู๊ดโฮปตั้งอยู่ที่ส่วนใดของโลก?", choices: ["ปลายทวีปแอฟริกาตอนใต้", "ชายฝั่งประเทศฝรั่งเศส", "ปากแม่น้ำเจ้าพระยา", "เกาะญี่ปุ่น"], ans: 0, why: "แหลมกู๊ดโฮปอยู่ตอนใต้ของทวีปแอฟริกา เป็นจุดเปลี่ยนผ่านสำคัญสู่แอตแลนติก" },
      { type: "quiz", title: "ด่าน 5: เกาะเซนต์เฮเลนา", story: "ลูกเรือพักฟื้นและซ่อมแซมเสากระโดงก่อนมุ่งหน้าขึ้นเหนือ", q: "เหตุผลหลักที่เรือแวะพักระหว่างทางไกลคืออะไร?", choices: ["เติมน้ำจืด เสบียง และซ่อมเรือ", "เปลี่ยนธงชาติถาวร", "ขายสินค้าทั้งหมด", "ยกเลิกภารกิจ"], ans: 0, why: "การแวะเกาะช่วยเติมน้ำจืด ผักสด และซ่อมแซมความเสียหายของเรือ" },
      { type: "quiz", title: "ด่าน 6: เมืองแบรสต์", story: "คณะทูตเห็นชายฝั่งทวีปยุโรปเป็นครั้งแรกหลังเดินทางหลายเดือน", q: "เมืองท่าฝั่งตะวันตกของฝรั่งเศสที่คณะทูตเดินทางถึงคือเมืองใด?", choices: ["แบรสต์", "เวนิส", "อัมสเตอร์ดัม", "มาดริด"], ans: 0, why: "คณะทูตสยามเดินทางถึงเมืองแบรสต์ (Brest) ประเทศฝรั่งเศสในเดือนมิถุนายน พ.ศ. 2229" },
      { type: "order", title: "ด่าน 7: จัดขบวนเชิญพระราชสาส์น", story: "เรียงลำดับขบวนให้ถูกต้องตามราชประเพณี (1 → 4)", items: ["ทหารนำขบวนเปิดทาง", "ผู้เชิญเครื่องราชบรรณาการ", "ราชทูตโกษาปานผู้เชิญพระราชสาส์น", "อุปทูตและตรีทูตตามลำดับ"], why: "ต้องเปิดทางก่อน ตามด้วยเครื่องบรรณาการ ผู้เชิญพระราชสาส์น และคณะทูตรอง" },
      { type: "quiz", title: "ด่าน 8: กรุงปารีส", story: "ประชาชนชาวปารีสให้ความสนใจการแต่งกายและกิริยามารยาทของคณะทูต", q: "จุดเด่นที่ทำให้โกษาปานเป็นที่ประทับใจในราชสำนักฝรั่งเศสคืออะไร?", choices: ["ปฏิภาณไหวพริบและความสำรวม", "การนำกองทัพเข้ายึดเมือง", "การปฏิเสธรับของขวัญ", "การใช้ภาษาละตินคล่องแคล่ว"], ans: 0, why: "โกษาปานเป็นที่ยกย่องด้านความสุขุม ไหวพริบ และรักษาระเบียบแบบแผนได้อย่างงดงาม" },
      { type: "order", title: "ด่าน 9: จัดลำดับเข้าเฝ้า ณ แวร์ซายส์", story: "เรียงลำดับพิธีการเข้าเฝ้าพระเจ้าหลุยส์ที่ 14 (1 → 4)", items: ["ถวายบังคมและแจ้งจุดประสงค์", "เชิญพระราชสาส์นขึ้นทูลเกล้าฯ", "กราบบังคมทูลถวายพระพร", "ถวายเครื่องราชบรรณาการ"], why: "เริ่มจากถวายบังคม เชิญพระราชสาส์น ถวายพระพร และลำดับการถวายบรรณาการ" },
      { type: "quiz", title: "ด่าน 10: พระราชวังแวร์ซายส์", story: "ภารกิจทางการทูตสำเร็จลุล่วง สร้างชื่อเสียงให้สยามในเวทีโลก", q: "ผลลัพธ์สำคัญของการเดินทางครั้งนี้คืออะไร?", choices: ["กระชับสัมพันธไมตรีสยาม-ฝรั่งเศส", "ยุติการค้าขายทางทะเล", "ย้ายเมืองหลวงไปยุโรป", "ยกเลิกระบบราชทูต"], ans: 0, why: "ภารกิจช่วยยกระดับภาพลักษณ์และความสัมพันธ์ทางการทูตของอยุธยาในสายตานานาชาติ" }
    ];

    let state = { player: "", idx: 0, score: 0, answered: false, pickedOrder: [] };

    function unlockAudio() {
      try {
        if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        if (audioCtx.state === "suspended") audioCtx.resume();
      } catch (_) {}
    }

    function beep(freq = 520, dur = 0.14) {
      unlockAudio();
      try {
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.frequency.value = freq;
        gain.gain.value = 0.06;
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + dur);
      } catch (_) {}
    }

    function speak(text) {
      const rate = RATES[rateIdx];
      try {
        if (!("speechSynthesis" in window)) {
          beep(580, 0.16);
          return;
        }
        window.speechSynthesis.cancel();
        const u = new SpeechSynthesisUtterance(text);
        u.lang = "th-TH";
        u.rate = rate;
        const voices = window.speechSynthesis.getVoices() || [];
        const thMale = voices.find(v => /th/i.test(v.lang) && /male|pattara|niwat|man|guy/i.test(v.name));
        const thAny = voices.find(v => /th/i.test(v.lang));
        if (thMale) {
          u.voice = thMale;
          u.pitch = 0.92;
        } else if (thAny) {
          u.voice = thAny;
          u.pitch = 0.72;
        } else {
          u.pitch = 0.72;
        }
        window.speechSynthesis.speak(u);
      } catch (_) {
        beep(580, 0.16);
      }
    }

    function showScreen(id) {
      document.querySelectorAll(".screen").forEach(el => el.classList.remove("active"));
      document.getElementById(id).classList.add("active");
    }

    function gradeOf(score) {
      if (score >= 425) return "ดีมาก";
      if (score >= 300) return "ดี";
      if (score >= 175) return "พอใช้";
      return "แย่";
    }

    function renderStage() {
      const s = STAGES[state.idx];
      state.answered = false;
      state.pickedOrder = [];
      document.getElementById("hud-player").textContent = state.player;
      document.getElementById("hud-stage").textContent = `ด่าน ${state.idx + 1}/10`;
      document.getElementById("hud-score").textContent = state.score;

      const box = document.getElementById("stage-box");
      if (s.type === "quiz") {
        const order = s.choices.map((c, i) => ({ c, i })).sort(() => Math.random() - 0.5);
        box.innerHTML = `
          <h3>${s.title}</h3>
          <p class="muted">${s.story}</p>
          <p><strong>${s.q}</strong></p>
          <div id="choices"></div>
          <div id="feedback"></div>
        `;
        const cWrap = document.getElementById("choices");
        order.forEach(({ c, i }) => {
          const btn = document.createElement("button");
          btn.className = "choice";
          btn.textContent = c;
          btn.onclick = () => answerQuiz(i === s.ans, s.choices[s.ans], s.why, btn);
          cWrap.appendChild(btn);
        });
        if (autoSpeak) setTimeout(() => speak(`${s.title}. ${s.story}. ${s.q}`), 150);
      } else {
        const shuffled = [...s.items].sort(() => Math.random() - 0.5);
        box.innerHTML = `
          <h3>${s.title}</h3>
          <p class="muted">${s.story}</p>
          <div class="grid-2">
            <div>
              <strong>เลือกขั้นตอน</strong>
              <div id="pool" style="margin-top:8px;"></div>
            </div>
            <div>
              <strong>ลำดับที่จัด (1–4)</strong>
              <div id="slots" style="margin-top:8px;"></div>
            </div>
          </div>
          <div class="row" style="margin-top:10px;">
            <button class="gold" id="btn-check-order">ตรวจลำดับ</button>
            <button class="ghost" id="btn-reset-order">จัดใหม่</button>
          </div>
          <div id="feedback"></div>
        `;
        const pool = document.getElementById("pool");
        shuffled.forEach(item => {
          const btn = document.createElement("button");
          btn.className = "choice";
          btn.textContent = item;
          btn.onclick = () => {
            if (state.answered || state.pickedOrder.includes(item) || state.pickedOrder.length >= 4) return;
            state.pickedOrder.push(item);
            btn.disabled = true;
            beep(660, 0.08);
            renderSlots();
          };
          pool.appendChild(btn);
        });
        renderSlots();
        document.getElementById("btn-reset-order").onclick = renderStage;
        document.getElementById("btn-check-order").onclick = () => checkOrder(s);
        if (autoSpeak) setTimeout(() => speak(`${s.title}. ${s.story}`), 150);
      }
    }

    function renderSlots() {
      const wrap = document.getElementById("slots");
      wrap.innerHTML = "";
      for (let i = 0; i < 4; i++) {
        const div = document.createElement("div");
        div.className = "slot";
        div.textContent = `${i + 1}. ${state.pickedOrder[i] || "ว่าง"}`;
        wrap.appendChild(div);
      }
    }

    function answerQuiz(isCorrect, rightText, why, btn) {
      if (state.answered) return;
      state.answered = true;
      document.querySelectorAll(".choice").forEach(b => (b.disabled = true));
      if (isCorrect) {
        state.score += 37.5;
        btn.classList.add("ok");
        beep(780, 0.16);
      } else {
        btn.classList.add("bad");
        beep(240, 0.22);
      }
      state.score = Math.round(state.score);
      document.getElementById("hud-score").textContent = state.score;
      document.getElementById("feedback").innerHTML = `
        <div class="explain">
          <strong>${isCorrect ? "ถูกต้อง!" : "ยังไม่ถูก — เฉลย: " + rightText}</strong>
          <p class="muted" style="margin:6px 0 10px;">${why}</p>
          <button class="gold small" id="btn-next">${state.idx < STAGES.length - 1 ? "ด่านถัดไป →" : "ดูผลสรุป"}</button>
        </div>
      `;
      document.getElementById("btn-next").onclick = nextStage;
    }

    function checkOrder(s) {
      if (state.answered || state.pickedOrder.length < 4) return;
      state.answered = true;
      let matched = 0;
      s.items.forEach((item, i) => { if (state.pickedOrder[i] === item) matched++; });
      const pts = matched * 25;
      state.score += pts;
      beep(matched === 4 ? 880 : 360, 0.18);
      document.getElementById("hud-score").textContent = state.score;
      document.getElementById("feedback").innerHTML = `
        <div class="explain">
          <strong>ตรงตำแหน่ง ${matched}/4 (+${pts} คะแนน)</strong>
          <p class="muted" style="margin:6px 0;">เฉลยลำดับ: ${s.items.map((x, i) => `${i + 1}.${x}`).join(" → ")}</p>
          <p class="muted" style="margin:0 0 10px;">${s.why}</p>
          <button class="gold small" id="btn-next">${state.idx < STAGES.length - 1 ? "ด่านถัดไป →" : "ดูผลสรุป"}</button>
        </div>
      `;
      document.getElementById("btn-next").onclick = nextStage;
    }

    function nextStage() {
      if (state.idx < STAGES.length - 1) {
        state.idx++;
        renderStage();
      } else {
        finishGame();
      }
    }

    function loadLB() {
      try { return JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]"); } catch (_) { return []; }
    }

    function saveLB(entry) {
      const list = loadLB();
      list.push(entry);
      list.sort((a, b) => b.score - a.score);
      const top10 = list.slice(0, 10);
      try { localStorage.setItem(STORAGE_KEY, JSON.stringify(top10)); } catch (_) {}
      return top10;
    }

    function renderLB(list) {
      const body = document.getElementById("lb-body");
      body.innerHTML = list.map((r, i) =>
        `<tr><td>${i + 1}</td><td>${r.player}</td><td>${r.score}</td><td>${r.grade}</td></tr>`
      ).join("") || `<tr><td colspan="4">ยังไม่มีบันทึก</td></tr>`;
    }

    function finishGame() {
      const grade = gradeOf(state.score);
      const list = saveLB({ player: state.player, score: state.score, grade });
      document.getElementById("result-summary").textContent = `${state.player} ทำได้ ${state.score} / 500 คะแนน`;
      document.getElementById("result-grade").textContent = `เกณฑ์: ${grade}`;
      renderLB(list);
      showScreen("screen-result");
    }

    document.getElementById("btn-start").onclick = () => {
      const name = document.getElementById("player-name").value.trim() || "ผู้เล่นไม่ระบุชื่อ";
      state = { player: name, idx: 0, score: 0, answered: false, pickedOrder: [] };
      unlockAudio();
      beep(620, 0.12);
      showScreen("screen-game");
      renderStage();
    };
    document.getElementById("btn-test-audio").onclick = () => speak("ทดสอบเสียงผู้ชาย ราชทูตโกษาปานพร้อมออกเดินทาง");
    document.getElementById("btn-toggle-auto").onclick = (e) => {
      autoSpeak = !autoSpeak;
      e.target.textContent = `🗣️ อ่านอัตโนมัติ: ${autoSpeak ? "เปิด" : "ปิด"}`;
    };
    document.getElementById("btn-rate").onclick = (e) => {
      rateIdx = (rateIdx + 1) % RATES.length;
      e.target.textContent = `⚡ ${RATES[rateIdx]}x`;
    };
    document.getElementById("btn-open-lb").onclick = () => {
      renderLB(loadLB());
      document.getElementById("result-summary").textContent = "ตารางอันดับผู้เล่นล่าสุด";
      document.getElementById("result-grade").textContent = "Top 10";
      showScreen("screen-result");
    };
    document.getElementById("btn-speak").onclick = () => {
      const s = STAGES[state.idx];
      speak(`${s.title}. ${s.story}. ${s.q || s.items.join(", ")}`);
    };
    document.getElementById("btn-stop-speak").onclick = () => {
      try { window.speechSynthesis.cancel(); } catch (_) {}
    };
    document.getElementById("btn-quit").onclick = () => {
      try { window.speechSynthesis.cancel(); } catch (_) {}
      document.getElementById("player-name").value = "";
      showScreen("screen-home");
    };
    document.getElementById("btn-play-again").onclick = () => {
      document.getElementById("player-name").value = "";
      showScreen("screen-home");
    };
  </script>
</body>
</html>
