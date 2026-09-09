---
banner: "![[yellow stione.jpg]]"
banner_y: 0
cssclasses:
  - homepage
---
```dataviewjs
// ── 左右分栏 ──
const styleId = "home-layout-style";
if (!document.getElementById(styleId)) {
  const s = document.createElement("style");
  s.id = styleId;
  s.textContent = `
    .home-layout {
      display: grid;
      grid-template-columns: 38% 1fr;
      gap: 16px;
      margin: 12px 0 20px;
      align-items: stretch;
    }
    .home-col {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }
    .home-panel {
      background: rgba(255,255,255,0.045);
      border: 1px solid rgba(255,255,255,0.09);
      border-radius: 12px;
      padding: 14px 16px;
    }
    .home-motto {
      font-size: 22px;
      font-weight: 800;
      color: #d8c7ff;
      letter-spacing: 0.01em;
      line-height: 1.3;
      padding: 16px;
    }
    .home-motto span {
      display: block;
      font-size: 12px;
      font-weight: 400;
      color: rgba(255,255,255,0.35);
      margin-top: 4px;
      letter-spacing: 0.06em;
    }
    /* Todo */
    .home-tasks-section-title {
      font-size: 10px; font-weight: 700;
      color: rgba(255,255,255,0.35);
      letter-spacing: 0.1em;
      text-transform: uppercase;
      margin: 10px 0 5px;
    }
    .home-tasks-section-title:first-child { margin-top: 0; }
    .home-task-item {
      display: flex; align-items: flex-start; gap: 8px;
      background: rgba(255,255,255,0.03);
      border: 1px solid rgba(255,255,255,0.07);
      border-radius: 7px;
      padding: 6px 9px;
      margin: 3px 0;
      font-size: 12px;
      color: rgba(255,255,255,0.7);
      cursor: pointer;
      transition: border-color 0.15s;
    }
    .home-task-item:hover { border-color: rgba(216,199,255,0.35); }
    .home-task-cb {
      width: 13px; height: 13px; flex-shrink: 0;
      border: 1.5px solid rgba(255,255,255,0.25);
      border-radius: 3px; margin-top: 1px;
    }
    .home-task-text { flex: 1; line-height: 1.4; }
    .home-task-due { font-size: 10px; color: rgba(216,199,255,0.55); flex-shrink: 0; }
    .home-task-due.overdue { color: #f4a0a0; }
    .home-tasks-empty { font-size: 11px; color: rgba(255,255,255,0.22); padding: 2px 0; }
    /* 按钮 */
    .home-command-panel {
      display: flex; flex-wrap: wrap; gap: 7px;
      padding: 0;
    }
    .home-command-button {
      border-radius: 8px !important;
      padding: 6px 12px !important;
      border: 1px solid rgba(244,217,155,0.7) !important;
      background: rgba(244,217,155,0.07) !important;
      color: #f4d99b !important;
      font-weight: 600 !important;
      font-size: 12px !important;
      cursor: pointer;
      transition: background 0.15s;
    }
    .home-command-button:hover {
      background: rgba(244,217,155,0.16) !important;
    }
    /* 番茄钟 */
    .home-pomodoro {
      text-align: center;
    }
    .home-pomo-display {
      font-size: 48px;
      font-weight: 800;
      color: #e8c8e8;
      letter-spacing: 0.02em;
      line-height: 1;
      margin: 8px 0;
      font-variant-numeric: tabular-nums;
    }
    .home-pomo-label {
      font-size: 11px;
      color: rgba(255,255,255,0.35);
      letter-spacing: 0.08em;
      text-transform: uppercase;
      margin-bottom: 12px;
    }
    .home-pomo-btns {
      display: flex; gap: 8px; justify-content: center;
      margin-bottom: 10px;
    }
    .home-pomo-btn {
      padding: 6px 16px;
      border-radius: 8px;
      border: 1px solid rgba(232,200,232,0.5);
      background: rgba(232,200,232,0.08);
      color: #e8c8e8;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.15s;
    }
    .home-pomo-btn:hover { background: rgba(232,200,232,0.18); }
    .home-pomo-btn.active {
      background: rgba(232,200,232,0.22);
      border-color: rgba(232,200,232,0.8);
    }
    .home-pomo-modes {
      display: flex; gap: 6px; justify-content: center;
      margin-bottom: 10px;
    }
    .home-pomo-mode {
      padding: 3px 10px;
      border-radius: 6px;
      border: 1px solid rgba(255,255,255,0.1);
      background: transparent;
      color: rgba(255,255,255,0.4);
      font-size: 11px;
      cursor: pointer;
      transition: all 0.15s;
    }
    .home-pomo-mode.active {
      border-color: rgba(232,200,232,0.6);
      color: #e8c8e8;
      background: rgba(232,200,232,0.1);
    }
    .home-pomo-count {
      font-size: 11px;
      color: rgba(255,255,255,0.3);
    }
    /* 日历 */
    .home-calendar {
      user-select: none;
    }
    .home-cal-header {
      display: flex; align-items: center; justify-content: space-between;
      margin-bottom: 8px;
    }
    .home-cal-title {
      font-size: 13px; font-weight: 700; color: #d8c7ff;
    }
    .home-cal-nav {
      background: none; border: none;
      color: rgba(255,255,255,0.4);
      font-size: 14px; cursor: pointer; padding: 2px 6px;
      border-radius: 4px;
    }
    .home-cal-nav:hover { color: #d8c7ff; background: rgba(255,255,255,0.07); }
    .home-cal-grid {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      gap: 2px;
      text-align: center;
    }
    .home-cal-dow {
      font-size: 10px;
      color: rgba(255,255,255,0.3);
      padding: 2px 0 4px;
      font-weight: 600;
    }
    .home-cal-day {
      font-size: 11px;
      padding: 4px 2px;
      border-radius: 5px;
      color: rgba(255,255,255,0.55);
      cursor: pointer;
      transition: all 0.12s;
    }
    .home-cal-day:hover { background: rgba(255,255,255,0.08); color: #fff; }
    .home-cal-day.today {
      background: rgba(216,199,255,0.25);
      color: #d8c7ff;
      font-weight: 700;
    }
    .home-cal-day.other-month { color: rgba(255,255,255,0.18); }
    .home-cal-day.empty { cursor: default; }
    @media (max-width: 800px) {
      .home-layout { grid-template-columns: 1fr; }
    }
  `;
  document.head.appendChild(s);
}

const layout = dv.container.createDiv("home-layout");
const leftCol = layout.createDiv("home-col");
const rightCol = layout.createDiv("home-col");

// ── 左栏 1：标语 ──
const motto = leftCol.createDiv("home-panel home-motto");
motto.innerHTML = `Just Do It.<span>每一天都算数</span>`;

// ── 左栏 2：Todo ──
const todoPanel = leftCol.createDiv("home-panel");
todoPanel.style.cssText = "flex: 1; overflow: hidden; display: flex; flex-direction: column;";

const now = dv.date("today");
const tomorrow = now.plus({days: 1});
const monthEnd = now.endOf("month");
const allTasks = dv.pages().file.tasks.where(t => !t.completed);
const todayTasks = allTasks.where(t => !t.due || dv.date(t.due) <= now);
const monthTasks = allTasks.where(t => t.due && dv.date(t.due) >= tomorrow && dv.date(t.due) <= monthEnd);

function renderTodoSection(title, tasks, parent) {
  const h = parent.createDiv("home-tasks-section-title");
  h.innerText = title;
  const arr = Array.from(tasks).slice(0, 3);
  if (arr.length === 0) {
    parent.createDiv("home-tasks-empty").innerText = "0 tasks";
    return;
  }
  for (const task of arr) {
    const row = parent.createDiv("home-task-item");
  row.onclick = () => app.workspace.openLinkText(task.path, "", false);
const cb = row.createDiv("home-task-cb");
cb.onclick = async (e) => {
  e.stopPropagation();
  const file = app.vault.getAbstractFileByPath(task.path);
  if (!file) return;
  const content = await app.vault.read(file);
  const lines = content.split("\n");
  const taskLine = lines[task.line];
  if (taskLine && taskLine.includes("- [ ]")) {
    lines[task.line] = taskLine.replace("- [ ]", "- [x]");
    await app.vault.modify(file, lines.join("\n"));
  }
};
    const text = row.createDiv("home-task-text");
    text.innerText = task.text.replace(/📅\s*\d{4}-\d{2}-\d{2}/, "").trim();
    if (task.due) {
      const due = row.createDiv("home-task-due");
      if (dv.date(task.due) < now) due.classList.add("overdue");
      due.innerText = dv.date(task.due).toFormat("MM-dd");
    }
  }
}
renderTodoSection("Today", todayTasks, todoPanel);
renderTodoSection("This month", monthTasks, todoPanel);

// ── 左栏 3：按钮 ──
const btnPanel = leftCol.createDiv("home-panel");
const btnWrap = btnPanel.createDiv("home-command-panel");
const actions = [
  { label: "whats on my mind", commandId: "daily-notes" },
  { label: "new notes", commandId: "file-explorer:new-file" },
];

for (const action of actions) {
  const btn = btnWrap.createEl("button", { text: action.label });
  btn.className = "home-command-button";
  btn.onclick = async () => {
    if (app.commands.commands[action.commandId]) {
      await app.commands.executeCommandById(action.commandId);
    } else {
      new Notice("找不到命令：" + action.commandId);
    }
  };
}

const taskBtn = btnWrap.createEl("button", { text: "new tasks" });
taskBtn.className = "home-command-button";
taskBtn.onclick = async () => {
  await app.commands.executeCommandById("obsidian-tasks-plugin:edit-task");
};

// ── 右栏 1：番茄钟 ──
const pomoPanel = rightCol.createDiv("home-panel home-pomodoro");
const MODES = { focus: 25*60, short: 5*60, long: 15*60 };
const POMO_KEY = "homepage-pomo-v1";
let pomoState = { mode: "focus", seconds: 25*60, running: false, count: 0 };
try { Object.assign(pomoState, JSON.parse(localStorage.getItem(POMO_KEY) || "{}")); pomoState.running = false; } catch {}

const modeBar = pomoPanel.createDiv("home-pomo-modes");
const modeLabels = { focus: "专注 25'", short: "短休 5'", long: "长休 15'" };
const modeBtns = {};
for (const [key, label] of Object.entries(modeLabels)) {
  const b = modeBar.createEl("button", { text: label, cls: "home-pomo-mode" });
  if (pomoState.mode === key) b.classList.add("active");
  modeBtns[key] = b;
  b.onclick = () => {
    pomoState.mode = key;
    pomoState.seconds = MODES[key];
    pomoState.running = false;
    clearInterval(pomoTimer);
    Object.values(modeBtns).forEach(x => x.classList.remove("active"));
    b.classList.add("active");
    startBtn.textContent = "开始";
    updateDisplay();
    save();
  };
}

const display = pomoPanel.createDiv("home-pomo-display");
const label = pomoPanel.createDiv("home-pomo-label");
label.innerText = "pomodoro timer";

function updateDisplay() {
  const m = String(Math.floor(pomoState.seconds / 60)).padStart(2, "0");
  const s = String(pomoState.seconds % 60).padStart(2, "0");
  display.innerText = `${m}:${s}`;
}
updateDisplay();

const btns = pomoPanel.createDiv("home-pomo-btns");
const startBtn = btns.createEl("button", { text: "开始", cls: "home-pomo-btn" });
const resetBtn = btns.createEl("button", { text: "重置", cls: "home-pomo-btn" });
const countEl = pomoPanel.createDiv("home-pomo-count");
countEl.innerText = `今日已完成 ${pomoState.count} 个番茄`;

function save() { localStorage.setItem(POMO_KEY, JSON.stringify(pomoState)); }

let pomoTimer = null;
startBtn.onclick = () => {
  if (pomoState.running) {
    clearInterval(pomoTimer);
    pomoState.running = false;
    startBtn.textContent = "继续";
  } else {
    pomoState.running = true;
    startBtn.textContent = "暂停";
    pomoTimer = setInterval(() => {
      if (pomoState.seconds <= 0) {
        clearInterval(pomoTimer);
        pomoState.running = false;
        startBtn.textContent = "开始";
        if (pomoState.mode === "focus") {
          pomoState.count++;
          countEl.innerText = `今日已完成 ${pomoState.count} 个番茄`;
        }
        pomoState.seconds = MODES[pomoState.mode];
        new Notice(pomoState.mode === "focus" ? "🍅 专注完成！休息一下~" : "⏰ 休息结束，继续专注！");
        save();
        updateDisplay();
        return;
      }
      pomoState.seconds--;
      updateDisplay();
    }, 1000);
  }
  save();
};
resetBtn.onclick = () => {
  clearInterval(pomoTimer);
  pomoState.running = false;
  pomoState.seconds = MODES[pomoState.mode];
  startBtn.textContent = "开始";
  updateDisplay();
  save();
};

// ── 右栏 2：日历 ──
const calPanel = rightCol.createDiv("home-panel home-calendar");
let calDate = new Date();

function renderCalendar(container, date) {
  container.empty();
  const header = container.createDiv("home-cal-header");
  const prevBtn = header.createEl("button", { text: "‹", cls: "home-cal-nav" });
  const titleEl = header.createDiv("home-cal-title");
  const nextBtn = header.createEl("button", { text: "›", cls: "home-cal-nav" });

  const year = date.getFullYear();
  const month = date.getMonth();
  titleEl.innerText = `${year}年 ${month + 1}月`;

  prevBtn.onclick = () => { calDate = new Date(year, month - 1, 1); renderCalendar(calPanel, calDate); };
  nextBtn.onclick = () => { calDate = new Date(year, month + 1, 1); renderCalendar(calPanel, calDate); };

  const grid = container.createDiv("home-cal-grid");
  for (const d of ["一","二","三","四","五","六","日"]) {
    grid.createDiv("home-cal-dow").innerText = d;
  }

  const firstDay = new Date(year, month, 1);
  const startPad = (firstDay.getDay() + 6) % 7;
  const daysInMonth = new Date(year, month + 1, 0).getDate();
  const daysInPrevMonth = new Date(year, month, 0).getDate();
  const today = new Date(); today.setHours(0,0,0,0);

  for (let i = 0; i < startPad; i++) {
    const d = grid.createDiv("home-cal-day other-month");
    d.innerText = daysInPrevMonth - startPad + 1 + i;
  }
  for (let d = 1; d <= daysInMonth; d++) {
    const cell = grid.createDiv("home-cal-day");
    cell.innerText = d;
    const thisDate = new Date(year, month, d);
    if (thisDate.getTime() === today.getTime()) cell.classList.add("today");
    cell.onclick = () => {
      const dateStr = `${year}-${String(month+1).padStart(2,"0")}-${String(d).padStart(2,"0")}`;
      new Notice(`${dateStr}`);
    };
  }
  const total = startPad + daysInMonth;
  const remaining = total % 7 === 0 ? 0 : 7 - (total % 7);
  for (let i = 1; i <= remaining; i++) {
    const d = grid.createDiv("home-cal-day other-month");
    d.innerText = i;
  }
}
renderCalendar(calPanel, calDate);
```

```dataviewjs
// ── 全年进度条 ──
const styleId = "home-progress-style";
if (!document.getElementById(styleId)) {
  const s = document.createElement("style");
  s.id = styleId;
  s.textContent = `
    .home-progress-wrap {
      background: rgba(255,255,255,0.045);
      border: 1px solid rgba(255,255,255,0.09);
      border-radius: 12px;
      padding: 14px 18px;
      margin: 0 0 16px;
    }
    .home-progress-header {
      display: flex; justify-content: space-between; align-items: baseline;
      margin-bottom: 8px;
    }
    .home-progress-title {
      font-size: 12px; font-weight: 700;
      color: rgba(255,255,255,0.5);
      letter-spacing: 0.08em;
      text-transform: uppercase;
    }
    .home-progress-stat {
      font-size: 12px;
      color: rgba(255,255,255,0.35);
    }
    .home-progress-stat strong {
      color: #d8c7ff;
      font-size: 15px;
    }
    .home-progress-bar-bg {
      width: 100%; height: 6px;
      background: rgba(255,255,255,0.08);
      border-radius: 99px;
      overflow: hidden;
    }
    .home-progress-bar-fill {
      height: 100%;
      border-radius: 99px;
      background: linear-gradient(90deg, #b07ab0, #d8c7ff);
      transition: width 0.6s ease;
    }
    .home-progress-foot {
      display: flex; justify-content: space-between;
      margin-top: 5px;
      font-size: 10px;
      color: rgba(255,255,255,0.22);
    }
  `;
  document.head.appendChild(s);
}

const now = new Date();
const year = now.getFullYear();
const isLeap = (year % 4 === 0 && year % 100 !== 0) || year % 400 === 0;
const totalDays = isLeap ? 366 : 365;
const start = new Date(year, 0, 1);
const diff = Math.floor((now - start) / 86400000) + 1;
const pct = Math.min(100, (diff / totalDays * 100)).toFixed(1);

const wrap = dv.container.createDiv("home-progress-wrap");
const header = wrap.createDiv("home-progress-header");
header.createDiv("home-progress-title").innerText = `${year} 年度进度`;
const stat = header.createDiv("home-progress-stat");
stat.innerHTML = `第 <strong>${diff}</strong> 天 / ${totalDays} 天`;

const barBg = wrap.createDiv("home-progress-bar-bg");
const fill = barBg.createDiv("home-progress-bar-fill");
fill.style.width = "0%";
setTimeout(() => fill.style.width = `${pct}%`, 50);

const foot = wrap.createDiv("home-progress-foot");
foot.createEl("span", { text: `1月1日` });
foot.createEl("span", { text: `${pct}%` });
foot.createEl("span", { text: `12月31日` });
```

```dataviewjs
// ── 书影热力图（完整年度，1月起）──
const STORAGE_KEY = "homepage-heatmap-media-v2";
function loadClicked() {
  try { return new Set(JSON.parse(localStorage.getItem(STORAGE_KEY) || "[]")); }
  catch { return new Set(); }
}
function saveClicked(set) {
  localStorage.setItem(STORAGE_KEY, JSON.stringify([...set]));
}

const thisYear = new Date().getFullYear();
const countMap = {};
let totalCount = 0;

dv.pages('"Movies"').forEach(p => {
  const d = p.file.ctime;
  if (!d || d.year !== thisYear) return;
  const key = `${d.year}-${String(d.month).padStart(2,"0")}-${String(d.day).padStart(2,"0")}`;
  countMap[key] = (countMap[key] || 0) + 1;
  totalCount++;
});

// 生成完整年度（1月1日到12月31日）
const isLeap = (thisYear % 4 === 0 && thisYear % 100 !== 0) || thisYear % 400 === 0;
const totalDays = isLeap ? 366 : 365;
const days = [];
for (let i = 0; i < totalDays; i++) {
  const d = new Date(thisYear, 0, 1);
  d.setDate(d.getDate() + i);
  days.push(d);
}
const padStart = (days[0].getDay() + 6) % 7; // 周一对齐

function noteColor(n) {
  if (n >= 5) return "#d8a8d8";
  if (n >= 3) return "#c48ec4";
  if (n >= 2) return "#b07ab0";
  if (n >= 1) return "#e8c8e8";
  return null;
}
const CLICK_COLOR = "#f0a0c0";
const clicked = loadClicked();

const wrap = dv.container.createDiv();
wrap.style.cssText = "background:rgba(255,255,255,0.045);border:1px solid rgba(255,255,255,0.09);border-radius:12px;padding:14px 16px;margin:0 0 16px;";

// 标题行
const titleRow = wrap.createDiv();
titleRow.style.cssText = "display:flex;justify-content:space-between;align-items:baseline;margin-bottom:8px;";
const titleEl = titleRow.createDiv();
titleEl.style.cssText = "font-size:13px;font-weight:700;color:#d8c7ff;letter-spacing:0.03em;";
titleEl.textContent = "things i watched & read";
const countEl = titleRow.createDiv();
countEl.style.cssText = "font-size:12px;color:rgba(255,255,255,0.35);";
countEl.innerHTML = `今年已记录 <strong style="color:#e8c8e8;">${totalCount}</strong> 部`;

// 图例
const legendWrap = wrap.createDiv();
legendWrap.style.cssText = "display:flex;align-items:center;gap:4px;margin-bottom:10px;";
legendWrap.createEl("span",{text:"少"}).style.cssText="font-size:10px;color:rgba(255,255,255,0.35);";
["rgba(255,255,255,0.07)","#e8c8e8","#b07ab0","#c48ec4","#d8a8d8"].forEach(c=>{
  const b=legendWrap.createDiv();
  b.style.cssText=`width:11px;height:11px;border-radius:2px;background:${c};border:1px solid rgba(255,255,255,0.08);`;
});
legendWrap.createEl("span",{text:"多"}).style.cssText="font-size:10px;color:rgba(255,255,255,0.35);";

// SVG
const svgWrap = wrap.createDiv();
svgWrap.style.cssText = "overflow-x:auto;";
const CELL=13, GAP=3;
const cols = Math.ceil((days.length + padStart) / 7);
const svg = document.createElementNS("http://www.w3.org/2000/svg","svg");
svg.setAttribute("width", cols*(CELL+GAP));
svg.setAttribute("height", 7*(CELL+GAP)+20);
svg.style.display = "block";

// 月份标签（1月-12月）
let lastMonth = -1;
const TOP = 18;
for (let i = 0; i < days.length; i++) {
  const d = days[i];
  const col = Math.floor((i + padStart) / 7);
  if (d.getMonth() !== lastMonth) {
    lastMonth = d.getMonth();
    const label = document.createElementNS("http://www.w3.org/2000/svg","text");
    label.setAttribute("x", col*(CELL+GAP));
    label.setAttribute("y", 12);
    label.setAttribute("font-size","9");
    label.setAttribute("fill","rgba(255,255,255,0.4)");
    label.textContent = `${d.getMonth()+1}月`;
    svg.appendChild(label);
  }
}

// 格子
for (let i = 0; i < days.length; i++) {
  const d = days[i];
  const col = Math.floor((i + padStart) / 7);
  const row = (i + padStart) % 7;
  const dateKey = `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,"0")}-${String(d.getDate()).padStart(2,"0")}`;
  const count = countMap[dateKey] || 0;
  const isClicked = clicked.has(dateKey);

  const rect = document.createElementNS("http://www.w3.org/2000/svg","rect");
  rect.setAttribute("x", col*(CELL+GAP));
  rect.setAttribute("y", TOP + row*(CELL+GAP));
  rect.setAttribute("width", CELL);
  rect.setAttribute("height", CELL);
  rect.setAttribute("rx", 2);
  const baseFill = noteColor(count) || "rgba(255,255,255,0.07)";
  rect.setAttribute("fill", isClicked ? CLICK_COLOR : baseFill);
  rect.setAttribute("data-base", baseFill);
  rect.style.cursor = "pointer";

  const title = document.createElementNS("http://www.w3.org/2000/svg","title");
  title.textContent = `${dateKey}  ${count ? count+"条记录" : "无记录"}`;
  rect.appendChild(title);

  rect.addEventListener("click", () => {
    if (clicked.has(dateKey)) {
      clicked.delete(dateKey);
      rect.setAttribute("fill", rect.getAttribute("data-base"));
    } else {
      clicked.add(dateKey);
      rect.setAttribute("fill", CLICK_COLOR);
    }
    saveClicked(clicked);
  });
  svg.appendChild(rect);
}
svgWrap.appendChild(svg);
```

```dataviewjs
// ── Movies 文件夹书影展示 ──
const sections = [
  {
    title: "最近新增",
    pages: dv.pages('"Movies"')
      .sort(p => p.file.ctime, "desc")
      .limit(4)
  },
  {
    title: "最近在看 / 在读",
    pages: dv.pages('"Movies"')
      .where(p => ["在读","在看","在追"].some(s => [p.status].flat().includes(s)))
      .sort(p => p.file.mtime, "desc")
      .limit(4)
  },
  {
    title: "看过 / 读过",
    pages: dv.pages('"Movies"')
      .where(p => ["读过","看过"].some(s => [p.status].flat().includes(s)))
      .sort(p => p.file.ctime, "desc")
      .limit(4)
  },
  {
    title: "高分收藏",
    pages: dv.pages('"Movies"')
      .where(p => Number(p.score || p.douban_score || 0) >= 8.5 || Number(p.rating || 0) >= 4.5)
      .sort(p => Number(p.score || p.douban_score || p.rating || 0), "desc")
      .limit(4)
  },
  {
    title: "想看 / 想读",
    pages: dv.pages('"Movies"')
      .where(p => ["想读","想看"].some(s => [p.status].flat().includes(s)))
      .sort(p => p.file.ctime, "desc")
      .limit(4)
  }
];

function getCoverSrc(p) {
  const raw = p.cover;
  if (!raw) return null;
  let str = String(raw).trim().replace(/^['"]+|['"]+$/g, "").trim();
  const inner = str.match(/\[\[(.+?)(\|.*)?\]\]/);
  if (inner) {
    const file = app.metadataCache.getFirstLinkpathDest(inner[1], p.file.path);
    if (file) return app.vault.getResourcePath(file);
  }
  const direct = app.metadataCache.getFirstLinkpathDest(str, p.file.path);
  if (direct) return app.vault.getResourcePath(direct);
  if (str.startsWith("http")) return str;
  return null;
}

const styleId = "home-gallery-style-v4";
if (!document.getElementById(styleId)) {
  const style = document.createElement("style");
  style.id = styleId;
  style.textContent = `
  .home-gallery-outer {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 14px;
  margin: 12px 0 24px;
}
    .home-gallery-section {
      background: rgba(255,255,255,0.045);
      border: 1px solid rgba(255,255,255,0.09);
      border-radius: 12px;
      padding: 14px 16px;
    }
    .home-gallery-title {
      font-size: 13px;
      font-weight: 700;
      color: #d8c7ff;
      margin-bottom: 12px;
    }
    .home-gallery-items {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
    }
    .home-gallery-item {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 6px;
      cursor: pointer;
    }
    .home-gallery-img {
      width: 100%;
      aspect-ratio: 2/3;
      object-fit: cover;
      border-radius: 7px;
      background: rgba(255,255,255,0.07);
      border: 1px solid rgba(255,255,255,0.09);
      display: block;
      transition: border-color 0.15s, transform 0.15s;
    }
    .home-gallery-placeholder {
      width: 100%;
      aspect-ratio: 2/3;
      border-radius: 7px;
      background: rgba(255,255,255,0.07);
      border: 1px solid rgba(255,255,255,0.09);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 24px;
      transition: border-color 0.15s;
    }
    .home-gallery-name {
      font-size: 11px;
      color: rgba(255,255,255,0.65);
      text-align: center;
      line-height: 1.35;
      overflow: hidden;
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
      width: 100%;
      word-break: break-all;
      transition: color 0.15s;
    }
    .home-gallery-item:hover .home-gallery-name { color: #e8c8e8; }
    .home-gallery-item:hover .home-gallery-img {
      border-color: rgba(216,168,216,0.55);
      transform: translateY(-2px);
    }
    .home-gallery-item:hover .home-gallery-placeholder {
      border-color: rgba(216,168,216,0.55);
    }
    .home-gallery-empty {
      font-size: 12px;
      color: rgba(255,255,255,0.3);
    }
    @media (max-width: 800px) {
   .home-gallery-outer { grid-template-columns: 1fr; }
    }
  `;
  document.head.appendChild(style);
}

// 渲染
const outer = dv.container.createDiv("home-gallery-outer");

sections.forEach((section, index) => {
  const card = outer.createDiv("home-gallery-section");
  card.createDiv("home-gallery-title").innerText = section.title;

  const items = Array.from(section.pages);
  const grid = card.createDiv("home-gallery-items");

  if (items.length === 0) {
    grid.createEl("span", { cls: "home-gallery-empty", text: "暂无内容" });
    return;
  }

  for (const p of items) {
    const item = grid.createDiv("home-gallery-item");
    item.onclick = () => app.workspace.openLinkText(p.file.path, "", false);

    const src = getCoverSrc(p);
    if (src) {
      const img = item.createEl("img", { cls: "home-gallery-img" });
      img.src = src;
      img.alt = p.file.name;
    } else {
      const ph = item.createDiv("home-gallery-placeholder");
      ph.textContent = "🎬";
    }

    const name = item.createDiv("home-gallery-name");
    name.innerText = p.title || p.file.name;
  }
});
```
<iframe
  data-testid="embed-iframe"
  style="border-radius:12px"
  src="https://open.spotify.com/embed/album/6tmSIFaEjxAtuYwPq9FaFP?utm_source=generator&si=688f0003dbc14753"
  width="100%"
  height="352"
  frameBorder="0"
  allowfullscreen=""
  allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture"
  loading="lazy"
></iframe>;