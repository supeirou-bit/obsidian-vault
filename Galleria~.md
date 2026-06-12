---

---

```button
name add something...
type command
action Douban: search and create file
color purple
size 8
```


```dataviewjs
const pages = dv.pages()
  .where(p =>
    p.file.path.startsWith("Movies/") ||
    p.file.path.startsWith("Books/") ||
    p.file.path.startsWith("TV/")
  )
  .sort(p => p.file.mtime, "desc");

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

  return [
    src,
    medium,
    small,
    "https://images.weserv.nl/?url=" + noProtocol,
    "https://images.weserv.nl/?url=ssl:" + noProtocol
  ];
}

const typeColor = {
  "书籍": { bg: "#EEEDFE", color: "#3C3489" },
  "电影": { bg: "#E1F5EE", color: "#085041" },
  "电视剧": { bg: "#FAEEDA", color: "#633806" },
};

const grid = dv.container.createDiv();
grid.style.display = "grid";
grid.style.gridTemplateColumns = "repeat(auto-fill, minmax(130px, 1fr))";
grid.style.gap = "12px";
grid.style.margin = "12px 0 24px";

for (const p of pages) {
  const title = text(p.title) || p.file.name;
  const type = text(p.type);
  const status = text(p.status);
  const creator = text(p.author) || text(p.director);
  const score = text(p.rating) || text(p.score) || text(p.douban_score);
  const covers = imageList(p.cover || p.image);
  const c = typeColor[type] || { bg: "#F1EFE8", color: "#444441" };

  const card = grid.createDiv();
  card.style.border = "1px solid var(--background-modifier-border)";
  card.style.borderRadius = "10px";
  card.style.overflow = "hidden";
  card.style.background = "var(--background-primary)";
  card.style.cursor = "pointer";

  card.onclick = () => {
    app.workspace.openLinkText(p.file.path, "", false);
  };

  const coverBox = card.createDiv();
  coverBox.style.width = "100%";
  coverBox.style.aspectRatio = "2 / 3";
  coverBox.style.background = "var(--background-secondary)";
  coverBox.style.overflow = "hidden";
  coverBox.style.display = "flex";
  coverBox.style.alignItems = "center";
  coverBox.style.justifyContent = "center";

  if (covers.length) {
    const img = coverBox.createEl("img");
    let index = 0;

    img.src = covers[index];
    img.style.width = "100%";
    img.style.height = "100%";
    img.style.objectFit = "cover";
    img.style.display = "block";

    img.onerror = () => {
      index += 1;
      if (index < covers.length) {
        img.src = covers[index];
      } else {
        img.remove();
        coverBox.innerText = "封面暂不可用";
        coverBox.style.color = "var(--text-muted)";
        coverBox.style.fontSize = "12px";
      }
    };
  } else {
    coverBox.innerText = "无封面";
    coverBox.style.color = "var(--text-muted)";
    coverBox.style.fontSize = "12px";
  }

  const body = card.createDiv();
  body.style.padding = "8px";

  const badge = body.createDiv();
  badge.innerText = type || "未分类";
  badge.style.display = "inline-block";
  badge.style.padding = "1px 7px";
  badge.style.borderRadius = "999px";
  badge.style.fontSize = "10px";
  badge.style.fontWeight = "600";
  badge.style.background = c.bg;
  badge.style.color = c.color;
  badge.style.marginBottom = "5px";

  const titleEl = body.createDiv();
  titleEl.innerText = title;
  titleEl.style.fontSize = "13px";
  titleEl.style.fontWeight = "600";
  titleEl.style.lineHeight = "1.4";
  titleEl.style.minHeight = "36px";

  const creatorEl = body.createDiv();
  creatorEl.innerText = creator;
  creatorEl.style.fontSize = "11px";
  creatorEl.style.color = "var(--text-muted)";
  creatorEl.style.marginTop = "4px";
  creatorEl.style.whiteSpace = "nowrap";
  creatorEl.style.overflow = "hidden";
  creatorEl.style.textOverflow = "ellipsis";

  const statusEl = body.createDiv();
  statusEl.innerText = status;
  statusEl.style.fontSize = "11px";
  statusEl.style.color = "var(--text-muted)";
  statusEl.style.marginTop = "3px";

  const scoreEl = body.createDiv();
  scoreEl.innerText = score;
  scoreEl.style.fontSize = "11px";
  scoreEl.style.color = "#d99a00";
  scoreEl.style.marginTop = "4px";
}
```
