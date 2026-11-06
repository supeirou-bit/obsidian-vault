
```button
name add Douban
type command
action Douban: 搜索并创建文档
color purple
size 8
```
```button
name add google books
type command
action Book Search: Create new book note
color blue
size 8
```
```button
name add media DB
type command
action Media DB: Create entry
color green
size 8
```

```dataviewjs
// ── Galleria 书影集（带过滤器）──
const allPages = dv.pages()
  .where(p =>
    p.file.path.startsWith("Movies/") ||
    p.file.path.startsWith("Books/") ||
    p.file.path.startsWith("TV/")
  )
  .sort(p => p.file.ctime, "desc");

function text(v) {
  if (v === null || v === undefined) return "";
  if (Array.isArray(v)) return v.map(text).join("、");
  if (v.path) return v.path;
  return String(v).replace(/^["']|["']$/g, "").trim();
}

function imageList(v) {
  let src = text(v);
  if (!src) return [];
  const md = src.match(/!\[.*?\]\((.*?)\)/);
  if (md) src = md[1];
  const wiki = src.match(/!?\[\[(.*?)\]\]/);
  if (wiki) src = wiki[1].split("|")[0];
  src = src.replace(/^["']|["']$/g, "").trim();
  if (!src.startsWith("http")) {
    const file = app.metadataCache.getFirstLinkpathDest(src, "");
    if (file) return [app.vault.getResourcePath(file)];
    return [src];
  }
  if (!src.includes("doubanio.com")) return [src];
  const noProtocol = src.replace(/^https?:\/\//, "");
  const medium = src.replace("/l/public/", "/m/public/");
  const small = src.replace("/l/public/", "/s/public/");
  return [src, medium, small,
    "https://images.weserv.nl/?url=" + noProtocol,
    "https://images.weserv.nl/?url=ssl:" + noProtocol
  ];
}

const typeColor = {
  "书籍": { bg: "#EEEDFE", color: "#3C3489" },
  "电影": { bg: "#E1F5EE", color: "#085041" },
  "电视剧": { bg: "#FAEEDA", color: "#633806" },
};

// 注入过滤器样式
const styleId = "galleria-filter-style";
if (!document.getElementById(styleId)) {
  const s = document.createElement("style");
  s.id = styleId;
  s.textContent = `
    .galleria-filters {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 14px;
    }
    .galleria-filter-group {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
    }
    .galleria-filter-btn {
      padding: 4px 12px;
      border-radius: 999px;
      border: 1px solid rgba(255,255,255,0.15);
      background: rgba(255,255,255,0.05);
      color: rgba(255,255,255,0.5);
      font-size: 12px;
      font-weight: 500;
      cursor: pointer;
      transition: all 0.15s;
    }
    .galleria-filter-btn:hover {
      background: rgba(255,255,255,0.1);
      color: rgba(255,255,255,0.8);
    }
    .galleria-filter-btn.active {
      background: rgba(216,199,255,0.2);
      border-color: rgba(216,199,255,0.6);
      color: #d8c7ff;
    }
    .galleria-divider {
      width: 1px;
      background: rgba(255,255,255,0.1);
      margin: 0 2px;
    }
  `;
  document.head.appendChild(s);
}

const wrap = dv.container.createDiv();

// 过滤器区域
const filterBar = wrap.createDiv("galleria-filters");

const statusGroups = [
  { label: "全部", value: "all" },
  { label: "看过 / 读过", value: ["看过", "读过"] },
  { label: "在看 / 在读", value: ["在看", "在读", "在追"] },
  { label: "想看 / 想读", value: ["想看", "想读"] },
];

const typeGroups = [
  { label: "全部类型", value: "all" },
  { label: "电影", value: "电影" },
  { label: "电视剧", value: "电视剧" },
  { label: "书籍", value: "书籍" },
];

let activeStatus = "all";
let activeType = "all";

const statusGroup = filterBar.createDiv("galleria-filter-group");
const divider = filterBar.createDiv("galleria-divider");
const typeGroup = filterBar.createDiv("galleria-filter-group");

const statusBtns = [];
const typeBtns = [];

// 网格容器
const grid = wrap.createDiv();
grid.style.cssText = `
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(130px, 1fr));
  gap: 12px;
  margin: 0 0 24px;
`;

function renderGrid() {
  grid.empty();
  const pages = Array.from(allPages).filter(p => {
    const s = [p.status].flat().map(v => text(v));
    const t = text(p.type);
    const statusOk = activeStatus === "all" || s.some(v => activeStatus.includes(v));
    const typeOk = activeType === "all" || t === activeType;
    return statusOk && typeOk;
  });

  for (const p of pages) {
    const title = text(p.title) || p.file.name;
    const type = text(p.type);
    const status = text(p.status);
    const creator = text(p.author) || text(p.director);
    const score = text(p.rating) || text(p.score) || text(p.douban_score);
    const covers = imageList(p.cover || p.image);
    const c = typeColor[type] || { bg: "#F1EFE8", color: "#444441" };

    const card = grid.createDiv();
    card.style.cssText = `
      border: 1px solid var(--background-modifier-border);
      border-radius: 10px;
      overflow: hidden;
      background: var(--background-primary);
      cursor: pointer;
      transition: transform 0.15s;
    `;
    card.onmouseenter = () => card.style.transform = "translateY(-2px)";
    card.onmouseleave = () => card.style.transform = "translateY(0)";
    card.onclick = () => app.workspace.openLinkText(p.file.path, "", false);

    const coverBox = card.createDiv();
    coverBox.style.cssText = `
      width: 100%; aspect-ratio: 2/3;
      background: var(--background-secondary);
      overflow: hidden; display: flex;
      align-items: center; justify-content: center;
    `;

    if (covers.length) {
      const img = coverBox.createEl("img");
      let index = 0;
      img.src = covers[index];
      img.style.cssText = "width:100%;height:100%;object-fit:cover;display:block;";
      img.onerror = () => {
        index++;
        if (index < covers.length) { img.src = covers[index]; }
        else {
          img.remove();
          coverBox.innerText = "封面暂不可用";
          coverBox.style.color = "var(--text-muted)";
          coverBox.style.fontSize = "12px";
        }
      };
    } else {
      coverBox.innerText = "无封面";
      coverBox.style.cssText += "color:var(--text-muted);font-size:12px;";
    }

    const body = card.createDiv();
    body.style.padding = "8px";

    const badge = body.createDiv();
    badge.innerText = type || "未分类";
    badge.style.cssText = `
      display:inline-block; padding:1px 7px;
      border-radius:999px; font-size:10px; font-weight:600;
      background:${c.bg}; color:${c.color}; margin-bottom:5px;
    `;

    const titleEl = body.createDiv();
    titleEl.innerText = title;
    titleEl.style.cssText = "font-size:13px;font-weight:600;line-height:1.4;min-height:36px;";

    const creatorEl = body.createDiv();
    creatorEl.innerText = creator;
    creatorEl.style.cssText = "font-size:11px;color:var(--text-muted);margin-top:4px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;";

    const statusEl = body.createDiv();
    statusEl.innerText = status;
    statusEl.style.cssText = "font-size:11px;color:var(--text-muted);margin-top:3px;";

    const scoreEl = body.createDiv();
scoreEl.innerText = score;
scoreEl.style.cssText = "font-size:11px;color:#d99a00;margin-top:4px;";

const mtime = p.file.mtime;
const mtimeEl = body.createDiv();
mtimeEl.innerText = `↻ ${mtime.toFormat("MM-dd")}`;
mtimeEl.style.cssText = "font-size:10px;color:rgba(255,255,255,0.2);margin-top:3px;";
  }

  if (pages.length === 0) {
    const empty = grid.createDiv();
    empty.innerText = "暂无内容";
    empty.style.cssText = "color:var(--text-muted);font-size:13px;padding:20px 0;";
  }
}

// 渲染状态过滤按钮
for (const g of statusGroups) {
  const btn = statusGroup.createEl("button", { text: g.label, cls: "galleria-filter-btn" });
  if (g.value === "all") btn.classList.add("active");
  statusBtns.push(btn);
  btn.onclick = () => {
    activeStatus = g.value;
    statusBtns.forEach(b => b.classList.remove("active"));
    btn.classList.add("active");
    renderGrid();
  };
}

// 渲染类型过滤按钮
for (const g of typeGroups) {
  const btn = typeGroup.createEl("button", { text: g.label, cls: "galleria-filter-btn" });
  if (g.value === "all") btn.classList.add("active");
  typeBtns.push(btn);
  btn.onclick = () => {
    activeType = g.value;
    typeBtns.forEach(b => b.classList.remove("active"));
    btn.classList.add("active");
    renderGrid();
  };
}

renderGrid();
```
