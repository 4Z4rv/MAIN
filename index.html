<!doctype html>
<html lang="vi">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Save Vault</title>
<link href="https://fonts.googleapis.com/css2?family=Chakra+Petch:wght@700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--bg:#0f141c;--card:#171e29;--line:#2b3646;--ink:#e6ecf4;--blue:#6ea8ff;--green:#4fd08a;--violet:#bc9cff;--amber:#ffbd59;--red:#ff7385;--gray:#9aa8bb}
*{border-radius:0;box-sizing:border-box}
body{margin:0 auto;max-width:760px;padding:16px;background:var(--bg);color:var(--ink);font:15px/1.5 system-ui,sans-serif}
h1{font:700 34px/1.2 "Chakra Petch",system-ui,sans-serif;margin:4px 0 14px;padding-bottom:10px;border-bottom:2px solid var(--line)}
button,input{font:inherit;color:var(--ink);background:var(--card);border:1px solid var(--line);padding:5px 10px}
button{--b:var(--gray);display:inline-flex;gap:6px;align-items:center;cursor:pointer;color:var(--b);border-color:color-mix(in srgb,var(--b) 45%,transparent);background:color-mix(in srgb,var(--b) 12%,transparent)}
button:hover{background:color-mix(in srgb,var(--b) 26%,transparent)}
button:disabled{opacity:.35;cursor:default}
:focus-visible{outline:2px solid var(--blue);outline-offset:1px}
svg{width:16px;height:16px;fill:none;stroke:currentColor;stroke-width:2}
.edit{--b:var(--blue)}.exp{--b:var(--green)}.imp,.view{--b:var(--violet)}.path{--b:var(--amber)}.del{--b:var(--red)}
#bar{display:flex;flex-wrap:wrap;gap:8px}
#q{flex:1;min-width:180px}
section{background:var(--card);border:1px solid var(--line);border-left:6px solid var(--c);margin:8px 0;padding:2px 12px}
.k0{--c:#ffa629}.k1{--c:#4fd08a}.k2{--c:#6ea8ff}.k3{--c:#f27bc0}.k4{--c:#9aa8bb}
b,small{display:block}small{color:var(--c)}
.row{display:flex;flex-wrap:wrap;gap:8px;align-items:center;padding:8px 0}
.row~.row,.row~pre{border-top:1px solid var(--line)}
.row span{flex:1;min-width:140px;overflow-wrap:anywhere}
.row:has(input:checked){background:color-mix(in srgb,var(--blue) 14%,transparent)}
input[type=checkbox]{accent-color:var(--blue)}
.acts{display:flex;flex-wrap:wrap;gap:8px;padding:10px 0;border-top:1px solid var(--line)}
pre{white-space:pre-wrap;overflow-wrap:anywhere;max-height:200px;overflow:auto;font-size:12px;background:var(--bg);padding:8px;margin:0}
</style>
<h1>Save Vault</h1>
<div id="bar">
  <input id="q" placeholder="Tìm tên game">
  <button id="all" class="exp">Xuất tất cả</button>
  <button id="imp" class="imp">Nhập file backup</button>
  <input id="file" type="file" accept=".json" hidden>
</div>
<p id="msg" role="status"></p>
<div id="list">Đang đọc dữ liệu…</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/lz-string/1.5.0/lz-string.min.js"></script>
<script>
const NAMES = 'savemgr:names';
let titles = {}, slots = {};
const $ = id => document.getElementById(id);
let items = [];
const picked = new Set();
const req = r => new Promise((ok, no) => { r.onsuccess = () => ok(r.result); r.onerror = () => no(r.error); });
const finished = t => new Promise((ok, no) => { t.oncomplete = ok; t.onabort = t.onerror = () => no(t.error); });

function classify(it) {
  const k = String(it.key);
  let m;
  if ((m = k.match(/^(?:(.*):)?(RPG .*)$/)))
    return ['RPG Maker MV', m[1] || 'Save dùng chung (chưa tách)'];
  if ((m = k.match(/^(?:(.*):)?rmmzsave\.([^.]*)\./)))
    return ['RPG Maker MZ', m[1] || 'Game ID ' + m[2]];
  if (it.db && /renpy/i.test(it.db + k)) {
    m = k.match(/\.renpy\/([^/]+)/);
    return ["Ren'Py", m ? m[1] : it.db];
  }
  return ['Khác', it.db ? it.db + ' / ' + it.store : 'localStorage'];
}

const size = v => v == null ? 0 : typeof v === 'string' ? v.length :
  v.byteLength ?? v.size ?? (typeof v === 'object' ? Object.values(v).reduce((a, x) => a + size(x), 0) : 8);

async function openDb(name, version, setup) {
  const r = indexedDB.open(name, version);
  if (setup) r.onupgradeneeded = () => setup(r.result, r.transaction);
  const db = await req(r);
  db.onversionchange = () => db.close();
  return db;
}

async function scan() {
  items = [];
  for (let i = 0; i < localStorage.length; i++) {
    const key = localStorage.key(i);
    if (key === NAMES) continue;
    const value = localStorage.getItem(key);
    items.push({ key, value });
  }
  const dbs = indexedDB.databases ? await indexedDB.databases() : [];
  for (const { name } of dbs) {
    const db = await openDb(name);
    for (const store of db.objectStoreNames) {
      if (store === 'local-forage-detect-blob-support') continue;
      const s = db.transaction(store).objectStore(store);
      const [keys, values] = await Promise.all([req(s.getAllKeys()), req(s.getAll())]);
      const schema = { version: db.version, keyPath: s.keyPath, autoIncrement: s.autoIncrement,
        indexes: [...s.indexNames].map(n => { const x = s.index(n); return [n, x.keyPath, { unique: x.unique, multiEntry: x.multiEntry }]; }) };
      keys.forEach((key, i) => items.push({ db: name, store, key, value: values[i], schema }));
    }
    db.close();
  }
  for (const it of items) {
    [it.engine, it.game] = classify(it);
    it.group = it.engine + '|' + it.game;
  }
  await readTitles();
  render();
}

// Tên game nằm trong file "global": MV nén bằng LZString, MZ nén bằng deflate
async function readTitles() {
  titles = {};
  slots = {};
  for (const it of items) {
    if (!/(RPG Global|rmmzsave\.[^.]*\.global)$/.test(String(it.key))) continue;
    try {
      let json;
      if (it.db) {
        const bytes = Uint8Array.from(it.value, c => c.charCodeAt(0));
        json = await new Response(new Blob([bytes]).stream().pipeThrough(new DecompressionStream('deflate'))).text();
      } else json = LZString.decompressFromBase64(it.value);
      const data = JSON.parse(json);
      const list = Array.isArray(data) ? data : data['@a'] || [];
      const found = [...new Set(list.map(x => x && x.title).filter(Boolean))];
      (data['@a'] || data).forEach?.((x, i) => { if (x?.title) slots[it.group + '|' + i] = x.title; });
      if (found.length > 1 && it.game.startsWith('Save dùng chung')) titles[it.group] = `Dùng chung (${found.length} game)`;
      else if (found.length) titles[it.group] = found.join(', ');
    } catch {}
  }
}

function el(tag, text, cls) {
  const e = document.createElement(tag);
  if (text) e.textContent = text;
  if (cls) e.className = cls;
  return e;
}

const KINDS = ['Dùng chung, chưa tách', 'RPG Maker MV', 'RPG Maker MZ', "Ren'Py", 'Khác'];
const open = new Set();
const kind = it => it.game.startsWith('Save dùng chung') ? 0 : Math.max(1, KINDS.indexOf(it.engine));
const today = () => { const d = new Date(), p = n => String(n).padStart(2, '0'); return `${p(d.getFullYear() % 100)}.${p(d.getDate())}.${p(d.getMonth() + 1)}`; };
const fileName = n => (n.replace(/[^\p{L}\p{N}]+/gu, '-').replace(/^-|-$/g, '').slice(0, 30) || 'game') + '-' + today() + '.json';

const ICONS = {
  edit: 'M4 20h4L19 9l-4-4L4 16zM13 7l4 4',
  exp: 'M12 3v12m-5-5 5 5 5-5M4 21h16',
  imp: 'M12 15V3M7 8l5-5 5 5M4 21h16',
  view: 'M2 12s4-7 10-7 10 7 10 7-4 7-10 7S2 12 2 12zM9 12a3 3 0 1 0 6 0 3 3 0 1 0-6 0',
  path: 'M3 6h6l2 2h10v11H3zM9 14h7m-3-3 3 3-3 3',
  del: 'M4 7h16M9 7V4h6v3M6 7l1 14h10l1-14',
  all: 'M4 4h16v16H4zM8 12l3 3 5-6'
};
const icon = n => `<svg viewBox="0 0 24 24" aria-hidden="true"><path d="${ICONS[n]}"/></svg>`;

function button(text, click, cls) {
  const b = el('button', '', cls);
  b.innerHTML = icon(cls);
  b.append(text);
  b.onclick = click;
  return b;
}

async function preview(v) {
  if (v?.contents) v = v.contents;
  if (typeof v === 'string') {
    for (const f of ['decompressFromBase64', 'decompressFromUTF16']) {
      try { const t = LZString[f](v); if (t && /^[\[{"]/.test(t)) return t; } catch {}
    }
    try {
      const u = Uint8Array.from(v, c => c.charCodeAt(0));
      return await new Response(new Blob([u]).stream().pipeThrough(new DecompressionStream('deflate'))).text();
    } catch {}
    return v;
  }
  if (ArrayBuffer.isView(v)) return new TextDecoder().decode(v);
  return JSON.stringify(v);
}

// Tên khóa mới khi đổi đường dẫn
function newKey(it, to) {
  const k = String(it.key);
  if (it.engine === "Ren'Py") return k.replace(/(\.renpy\/)[^/]+/, (m, a) => a + to);
  return to + ':' + k.replace(/^.*?:(?=RPG |rmmzsave\.)/, '');
}

async function move(list, to) {
  const todo = list.map(it => ({ it, key: newKey(it, to) })).filter(x => x.key !== String(x.it.key));
  if (!todo.length) throw Error('Không có khóa nào cần đổi.');
  const clash = todo.find(x => items.some(o => o.db === x.it.db && o.store === x.it.store && o.key === x.key));
  if (clash) throw Error('Đích đã có save: ' + clash.key + '. Chưa đổi gì cả.');
  await restore({ items: await Promise.all(todo.map(async ({ it, key }) =>
    ({ db: it.db, store: it.store, schema: it.schema, key: await enc(key), value: await enc(it.value) }))) });
  await remove(todo.map(x => x.it));
}

function changePath(list, label) {
  const first = list[0], renpy = first.engine === "Ren'Py";
  const old = renpy ? first.game : (String(first.key).match(/^(.*?):(?=RPG |rmmzsave\.)/)?.[1] || '');
  let to = prompt('Nhập tên thư mục mới hoặc dán link game mới:', old);
  if (to === null) return;
  to = to.trim();
  if (/^https?:/.test(to)) {
    const path = decodeURI(new URL(to).pathname).replace(/index\.html$/, '').replace(/\/$/, '');
    to = old.startsWith('/') && !renpy ? path : path.split('/').pop();
  }
  if (!to || to === old) return;
  const warn = !old && !renpy ? '\nLưu ý: game phải có bản vá tiền tố thì mới thấy save sau khi đổi.' : '';
  if (!confirm(`Đổi thật khóa save của "${label}"\ntừ "${old || '(không có)'}" sang "${to}"?\nMột file backup sẽ được tải trước.${warn}`)) return;
  run(async () => {
    await download(list, fileName(label));
    await move(list, to);
  }, 'Đã đổi đường dẫn.');
}

function render() {
  const groups = {};
  for (const it of items) (groups[it.group] ||= []).push(it);
  const q = $('q').value.toLowerCase();
  const sorted = Object.entries(groups).sort((a, b) => kind(a[1][0]) - kind(b[1][0]) || a[0].localeCompare(b[0]));
  $('list').textContent = '';
  let mz = 0;
  for (const [g, list] of sorted) {
    const first = list[0], k = kind(first);
    let base = first.game;
    if (base.startsWith('Game ID ')) base = 'Game MZ ' + ++mz;
    let label = titles[g] || base;
    if (!(label + base + KINDS[k]).toLowerCase().includes(q)) continue;

    const card = el('section', '', 'k' + k), head = el('div', '', 'row'), info = el('span');
    const kb = list.reduce((a, x) => a + size(x.value), 0) / 1024;
    const place = first.db ? 'IndexedDB' : 'localStorage';
    info.append(el('b', label), el('small', `${KINDS[k]}, ${place}, ${list.length} mục, ${kb.toFixed(1)} KB`));
    head.append(info,
      button('Xuất dữ liệu', () => run(() => download(list, fileName(label)), 'Đã xuất file backup.'), 'exp'),
      button('Sửa', () => { open.has(g) ? open.delete(g) : open.add(g); render(); }, 'edit'));
    card.append(head);
    $('list').append(card);
    if (!open.has(g)) continue;

    const boxes = [];
    const slot = x => Number(String(x.key).match(/(?:File|\.file)(\d+)$/i)?.[1] ?? 1e9);
    for (const it of [...list].sort((a, b) => slot(a) - slot(b))) {
      const row = el('div', '', 'row'), box = el('input'), text = el('span');
      box.type = 'checkbox';
      boxes.push([box, it]);
      // Ẩn Game ID khỏi tên mục
      text.textContent = String(it.key).replace(/rmmzsave\.[^.]*\./, '');
      const game = slots[g + '|' + slot(it)];
      if (game) text.append(el('small', game));
      const view = button('Xem', async () => {
        const next = row.nextSibling;
        if (next?.tagName === 'PRE') return next.remove();
        row.after(el('pre', (await preview(it.value)).slice(0, 1500)));
      }, 'view');
      row.append(box, text, view);
      card.append(row);
    }
    const chosen = () => boxes.filter(([b]) => b.checked).map(x => x[1]);
    const acts = el('div', '', 'acts');
    acts.append(
      button('Chọn tất cả', () => { const on = boxes.some(([b]) => !b.checked); boxes.forEach(([b]) => b.checked = on); sync(); }, 'all'));
    if (first.engine !== 'Khác') acts.append(button('Đổi đường dẫn', () => changePath(list, label), 'path'));
    const delBtn = button('Xóa mục đã chọn', () => {
      const c = chosen();
      if (confirm(`Xóa ${c.length} mục của "${label}"?\nNên bấm Xuất dữ liệu trước.`)) run(() => remove(c), 'Đã xóa.');
    }, 'del');
    const sync = () => delBtn.disabled = !chosen().length;
    boxes.forEach(([b]) => b.onchange = sync);
    sync();
    acts.append(delBtn);
    card.append(acts);
  }
  if (!$('list').childNodes.length) $('list').textContent = 'Không có dữ liệu nào. Trang này phải cùng tên miền với game.';
}

const b64 = u => { let s = ''; for (let i = 0; i < u.length; i += 32768) s += String.fromCharCode(...u.subarray(i, i + 32768)); return btoa(s); };
const unb64 = s => Uint8Array.from(atob(s), c => c.charCodeAt(0));

async function enc(v) {
  if (v === undefined) return { $: 'u' };
  if (v === null || typeof v !== 'object') return v;
  if (v instanceof Date) return { $: 'd', d: v.getTime() };
  if (v instanceof ArrayBuffer) return { $: 'ab', d: b64(new Uint8Array(v)) };
  if (ArrayBuffer.isView(v)) return { $: 'ta', t: v.constructor.name, d: b64(new Uint8Array(v.buffer, v.byteOffset, v.byteLength)) };
  if (v instanceof Blob) return { $: 'b', t: v.type, d: b64(new Uint8Array(await v.arrayBuffer())) };
  if (v instanceof Map) return { $: 'm', d: await enc([...v]) };
  if (v instanceof Set) return { $: 's', d: await enc([...v]) };
  if (Array.isArray(v)) return Promise.all(v.map(enc));
  const o = {};
  for (const k in v) o[k] = await enc(v[k]);
  return '$' in o ? { $: 'o', d: o } : o;
}

function dec(v) {
  if (v === null || typeof v !== 'object') return v;
  if (Array.isArray(v)) return v.map(dec);
  const obj = o => Object.fromEntries(Object.entries(o).map(([k, x]) => [k, dec(x)]));
  switch (v.$) {
    case 'u': return undefined;
    case 'd': return new Date(v.d);
    case 'ab': return unb64(v.d).buffer;
    case 'ta': return new window[v.t](unb64(v.d).buffer);
    case 'b': return new Blob([unb64(v.d)], { type: v.t });
    case 'm': return new Map(dec(v.d));
    case 's': return new Set(dec(v.d));
    case 'o': return obj(v.d);
    default: return obj(v);
  }
}

async function download(list, name) {
  if (!list.length) throw Error('Không có dữ liệu để xuất.');
  const out = [];
  for (const { db, store, key, value, schema } of list)
    out.push({ db, store, schema, key: await enc(key), value: await enc(value) });
  const a = el('a');
  a.href = URL.createObjectURL(new Blob([JSON.stringify({ items: out })], { type: 'application/json' }));
  a.download = name;
  a.click();
  setTimeout(() => URL.revokeObjectURL(a.href), 10000);
}

async function restore(data) {
  const byDb = {};
  for (const x of data.items) {
    const it = { ...x, key: dec(x.key), value: dec(x.value) };
    if (it.db) (byDb[it.db] ||= []).push(it);
    else localStorage.setItem(it.key, it.value);
  }
  for (const [name, list] of Object.entries(byDb)) {
    const setup = db => {
      for (const { store, schema } of list) {
        if (db.objectStoreNames.contains(store)) continue;
        const s = db.createObjectStore(store, { keyPath: schema.keyPath, autoIncrement: schema.autoIncrement });
        schema.indexes.forEach(i => s.createIndex(...i));
      }
    };
    const exists = (await indexedDB.databases()).some(d => d.name === name);
    let db = await openDb(name, exists ? undefined : Math.max(...list.map(x => x.schema.version)), setup);
    if (list.some(x => !db.objectStoreNames.contains(x.store))) {
      const next = db.version + 1;
      db.close();
      db = await openDb(name, next, setup);
    }
    const t = db.transaction([...new Set(list.map(x => x.store))], 'readwrite');
    for (const x of list) {
      const s = t.objectStore(x.store);
      s.keyPath === null ? s.put(x.value, x.key) : s.put(x.value);
    }
    await finished(t);
    db.close();
  }
}

async function remove(list) {
  for (const it of list) {
    if (!it.db) { localStorage.removeItem(it.key); continue; }
    const db = await openDb(it.db);
    const t = db.transaction(it.store, 'readwrite');
    t.objectStore(it.store).delete(it.key);
    await finished(t);
    db.close();
  }
}

async function run(job, done) {
  $('msg').textContent = 'Đang xử lý…';
  try { await job(); await scan(); $('msg').textContent = done; }
  catch (e) { $('msg').textContent = 'Lỗi: ' + (e?.message || e); }
}

$('q').oninput = render;
$('all').onclick = () => run(() => download(items, fileName('all')), 'Đã xuất file backup.');
$('imp').onclick = () => $('file').click();
$('file').onchange = () => {
  const f = $('file').files[0];
  if (f && confirm('Các mục trùng tên sẽ bị ghi đè. Hãy đóng các tab game trước. Tiếp tục nhập?'))
    run(async () => restore(JSON.parse(await f.text())), 'Đã nhập xong.');
  $('file').value = '';
};
for (const [id, n] of [['all', 'exp'], ['imp', 'imp']]) $(id).insertAdjacentHTML('afterbegin', icon(n));
run(scan, '');
</script>
</html>
