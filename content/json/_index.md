---
title: เครื่องมือ JSON ออนไลน์ ฟรี จัดรูปแบบ ตรวจสอบ และแปลง JSON
h1: เครื่องมือ JSON
description: 'จัดรูปแบบ ตรวจสอบ และแก้ไข JSON ออนไลน์ฟรี ดูแบบต้นไม้ ค้นหาด้วย JSONPath แปลงเป็น CSV, YAML, XML และ TypeScript ประมวลผลในเบราว์เซอร์ ไม่อัปโหลดข้อมูล'
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-11-28T09:00:00+07:00'
weight: 172
tool: true
topic: dev
appCategory: DeveloperApplication
keywords:
- เครื่องมือ JSON
- เครื่องมือ JSON ออนไลน์
- เครื่องมือนักพัฒนา
- จัดรูปแบบ JSON
- ตรวจสอบ JSON
- JSON formatter
- JSON validator
- แก้ JSON
- JSON viewer
- JSONPath
- แปลง JSON เป็น CSV
---

<div class="jt" id="jt-app">
<div class="jt-toolbar">
<button type="button" id="jt-open">เปิดไฟล์</button>
<button type="button" id="jt-paste">วางจากคลิปบอร์ด</button>
<button type="button" id="jt-clear">ล้าง</button>
<button type="button" id="jt-undo" hidden>เลิกทำ</button>
<input type="file" id="jt-file" accept=".json,.jsonl,.ndjson,.txt,application/json,text/plain" hidden>
</div>
<div class="jt-ex"><span class="jt-exl">ลองตัวอย่าง:</span><span id="jt-examples" class="jt-chips"></span></div>
<div class="jt-grid">
<section class="jt-col" aria-label="ข้อมูลนำเข้า">
<div class="jt-head"><label for="jt-input" class="jt-title">ข้อมูล JSON</label><span id="jt-name" class="jt-name"></span><span id="jt-stat" class="jt-stat"></span></div>
<textarea id="jt-input" wrap="off" spellcheck="false" autocomplete="off" autocapitalize="off" placeholder="วางหรือพิมพ์ JSON ที่นี่ หรือลากไฟล์ .json มาวางได้ทุกที่ในกรอบนี้"></textarea>
<div id="jt-status" class="jt-status" role="status" aria-live="polite"></div>
<div class="jt-actions"><button type="button" id="jt-fix" class="jt-primary" hidden>แก้ไขให้</button><button type="button" id="jt-unesc" hidden>ถอด escape ของสตริง</button></div>
<ol id="jt-errors" class="jt-errors"></ol>
</section>
<section class="jt-col" aria-label="ผลลัพธ์">
<div class="jt-head"><div id="jt-tabs" class="jt-tabs" role="tablist" aria-label="มุมมองผลลัพธ์">
<button type="button" role="tab" id="jt-tab-text" aria-selected="true" aria-controls="jt-pane-text">ข้อความ</button>
<button type="button" role="tab" id="jt-tab-tree" aria-selected="false" aria-controls="jt-pane-tree" tabindex="-1">ต้นไม้</button>
<button type="button" role="tab" id="jt-tab-path" aria-selected="false" aria-controls="jt-pane-path" tabindex="-1">JSONPath</button>
<button type="button" role="tab" id="jt-tab-conv" aria-selected="false" aria-controls="jt-pane-conv" tabindex="-1">แปลง</button>
</div></div>
<div class="jt-opts">
<label>การเยื้อง <select id="jt-indent"><option value="2">2 ช่องว่าง</option><option value="4">4 ช่องว่าง</option><option value="tab">Tab</option><option value="min">ย่อ (minify)</option></select></label>
<label class="jt-chk"><input type="checkbox" id="jt-sort"> เรียงคีย์ A–Z</label>
</div>
<p id="jt-notice" class="jt-notice" hidden></p>
<div id="jt-empty" class="jt-emptybox">ผลลัพธ์จะแสดงที่นี่</div>
<div id="jt-pane-text" role="tabpanel" aria-labelledby="jt-tab-text"><pre class="jt-code"><code id="jt-outtext"></code></pre></div>
<div id="jt-pane-tree" role="tabpanel" aria-labelledby="jt-tab-tree" hidden>
<div class="jt-treebar"><button type="button" id="jt-expand">ขยายทั้งหมด</button><button type="button" id="jt-collapse">ยุบทั้งหมด</button></div>
<div id="jt-tree" class="jt-treewrap"></div>
<div class="jt-pathbar"><span>พาธ:</span><code id="jt-path">$</code><button type="button" id="jt-copypath">คัดลอกพาธ</button></div>
</div>
<div id="jt-pane-path" role="tabpanel" aria-labelledby="jt-tab-path" hidden>
<label class="jt-pql" for="jt-pq">นิพจน์ JSONPath</label>
<input type="text" id="jt-pq" class="jt-pq" placeholder="$.orders[*].id" spellcheck="false" autocomplete="off" autocapitalize="off">
<div id="jt-chips" class="jt-chips"><button type="button" data-q="$..*">$..*</button><button type="button" data-q="$[0]">$[0]</button><button type="button" data-q="$.*">$.*</button><button type="button" data-q="$..id">$..id</button><button type="button" data-q="$..name">$..name</button></div>
<div id="jt-presult" class="jt-presult"></div>
</div>
<div id="jt-pane-conv" role="tabpanel" aria-labelledby="jt-tab-conv" hidden>
<label class="jt-opts">แปลงเป็น <select id="jt-conv"><option value="csv">CSV</option><option value="yaml">YAML</option><option value="xml">XML</option><option value="ts">TypeScript interface</option><option value="str">สตริง JSON (escape)</option></select></label>
<pre class="jt-code" id="jt-convout"></pre>
</div>
<div class="jt-outbar"><button type="button" id="jt-apply" hidden>ใช้ผลลัพธ์แทนข้อมูลเดิม</button><button type="button" id="jt-copy">คัดลอก</button><button type="button" id="jt-download" class="jt-primary">ดาวน์โหลด</button></div>
</section>
</div>
<p class="jt-privacy">ประมวลผลในเบราว์เซอร์ของคุณทั้งหมด ข้อมูลและไฟล์ที่เปิดจะไม่ถูกส่งออกจากอุปกรณ์ เครื่องมือจำเฉพาะตัวเลือกการแสดงผลที่คุณเลือกไว้เท่านั้น</p>
<div id="jt-drop" class="jt-drop" hidden>วางไฟล์ที่นี่ (ไม่เกิน 10 MB, UTF-8)</div>
<div id="jt-toast" class="jt-toast" role="status" hidden></div>
</div>

<style>
.jt{--jt-line:rgba(127,127,127,.38);--jt-soft:rgba(127,127,127,.09);--jt-acc:#0f766e;--jt-ok:#16a34a;--jt-bad:#dc2626;--jt-warn:#d97706;position:relative;margin:1.25rem 0 2rem;font-size:15px;line-height:1.6;color:inherit}
.jt *,.jt *::before,.jt *::after{box-sizing:border-box}
.jt [hidden]{display:none!important}
.jt button,.jt select,.jt input,.jt textarea{font:inherit;color:inherit}
.jt button{border:1px solid var(--jt-line);background:var(--jt-soft);border-radius:6px;padding:.35rem .8rem;cursor:pointer;min-height:36px}
.jt button:hover{border-color:var(--jt-acc)}
.jt button:focus-visible,.jt select:focus-visible,.jt input:focus-visible,.jt textarea:focus-visible,.jt .jt-r:focus-visible{outline:2px solid var(--jt-acc);outline-offset:2px}
.jt .jt-primary{background:var(--jt-acc);border-color:var(--jt-acc);color:#fff;font-weight:600}
.jt select,.jt input[type=text]{background:transparent;border:1px solid var(--jt-line);border-radius:6px;padding:.3rem .5rem;min-height:36px}
.jt select option{color:#111;background:#fff}
.jt-toolbar,.jt-outbar,.jt-treebar,.jt-actions{display:flex;flex-wrap:wrap;gap:.5rem;align-items:center}
.jt-ex{display:flex;flex-wrap:wrap;gap:.4rem .6rem;align-items:baseline;margin:.6rem 0 1rem}
.jt-exl{opacity:.75}
.jt-chips{display:flex;flex-wrap:wrap;gap:.4rem}
.jt-chips button{min-height:30px;padding:.15rem .6rem;font-size:13.5px;border-radius:999px}
.jt-grid{display:grid;grid-template-columns:minmax(0,1fr);gap:1.25rem}
@media (min-width:960px){.jt-grid{grid-template-columns:minmax(0,1fr) minmax(0,1fr)}}
.jt-col{min-width:0}
.jt-head{display:flex;flex-wrap:wrap;gap:.25rem .75rem;align-items:baseline;margin-bottom:.4rem;min-height:2.2rem}
.jt-title{font-weight:700}
.jt-name{opacity:.8;overflow-wrap:anywhere}
.jt-stat{margin-left:auto;font-size:13px;opacity:.7}
.jt textarea{display:block;width:100%;min-height:340px;resize:vertical;padding:.7rem;border:1px solid var(--jt-line);border-radius:6px;background:transparent;font:13.5px/1.55 ui-monospace,SFMono-Regular,Menlo,Consolas,"Liberation Mono",monospace;white-space:pre;overflow:auto;tab-size:2}
.jt-status{margin:.6rem 0;padding:.5rem .8rem;border-left:4px solid var(--jt-line);background:var(--jt-soft);border-radius:0 6px 6px 0}
.jt-status.ok{border-left-color:var(--jt-ok);background:rgba(22,163,74,.12)}
.jt-status.bad{border-left-color:var(--jt-bad);background:rgba(220,38,38,.1)}
.jt-actions{margin-bottom:.4rem}
.jt-errors{list-style:none;margin:.4rem 0 0;padding:0;max-height:300px;overflow:auto}
.jt-errors li{margin:0 0 .35rem}
.jt-errors li button{display:block;width:100%;text-align:left;padding:.4rem .6rem;border-left:4px solid var(--jt-line);border-radius:4px;background:var(--jt-soft);height:auto}
.jt-e-fixable button{border-left-color:var(--jt-warn)}
.jt-e-fatal button{border-left-color:var(--jt-bad)}
.jt-e-warn button{border-left-color:var(--jt-line)}
.jt-ln{font-weight:700;margin-right:.35rem}
.jt-tag{display:inline-block;font-size:12px;padding:0 .4rem;border:1px solid var(--jt-line);border-radius:4px;margin-right:.35rem}
.jt-sn{display:block;margin-top:.2rem;font:12.5px/1.4 ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;white-space:pre;overflow:hidden;text-overflow:ellipsis;background:none;padding:0}
.jt-sn mark{background:rgba(220,38,38,.28);color:inherit;border-radius:2px;padding:0 1px}
.jt-more-e{opacity:.7;padding:.2rem .4rem}
.jt-tabs{display:flex;flex-wrap:wrap;gap:.3rem}
.jt-tabs button[aria-selected=true]{background:var(--jt-acc);border-color:var(--jt-acc);color:#fff;font-weight:600}
.jt-opts{display:flex;flex-wrap:wrap;gap:.5rem 1rem;align-items:center;margin:0 0 .6rem}
.jt-chk{display:inline-flex;gap:.4rem;align-items:center}
.jt-notice{margin:0 0 .6rem;padding:.45rem .8rem;border-left:4px solid var(--jt-warn);background:rgba(217,119,6,.12);border-radius:0 6px 6px 0;font-size:14px}
.jt-emptybox{padding:2rem 1rem;text-align:center;border:1px dashed var(--jt-line);border-radius:6px;opacity:.75}
.jt-code{margin:0;padding:.75rem;border:1px solid var(--jt-line);border-radius:6px;background:var(--jt-soft);overflow:auto;max-height:520px;min-height:120px;font:13.5px/1.55 ui-monospace,SFMono-Regular,Menlo,Consolas,"Liberation Mono",monospace;white-space:pre;tab-size:2;color:inherit}
.jt-code code{font:inherit;background:none;padding:0;color:inherit}
.jt-hk{color:#3b82f6}.jt-hs{color:#16a34a}.jt-hn{color:#ea580c}.jt-hb{color:#a855f7}
.jt-treewrap{max-height:460px;overflow:auto;border:1px solid var(--jt-line);border-radius:6px;padding:.5rem;margin:.5rem 0;background:var(--jt-soft)}
.jt-treewrap ul{list-style:none;margin:0;padding:0}
.jt-treewrap ul ul{margin-left:.7rem;padding-left:.5rem;border-left:1px dashed var(--jt-line)}
.jt-n>ul{display:none}
.jt-n.open>ul{display:block}
.jt-r{display:flex;gap:.1rem;align-items:baseline;padding:1px 4px;border-radius:4px;cursor:pointer;font:13.5px/1.5 ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;overflow-wrap:anywhere}
.jt-r:hover{background:var(--jt-soft)}
.jt-r.sel{background:rgba(15,118,110,.25)}
.jt-tg{display:inline-block;flex:0 0 1.1em;opacity:.7}
.jt-m{opacity:.7}
.jt-more button{margin:.2rem 0 .2rem 1.1rem;min-height:30px;font-size:13px}
.jt-pathbar{display:flex;flex-wrap:wrap;gap:.5rem;align-items:center}
.jt-pathbar code{flex:1 1 12rem;min-width:0;overflow-wrap:anywhere;padding:.2rem .5rem;background:var(--jt-soft);border-radius:4px}
.jt-pql{display:block;font-weight:600;margin-bottom:.3rem}
.jt-pq{width:100%;font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;margin-bottom:.5rem}
.jt-presult{margin-top:.6rem;max-height:420px;overflow:auto}
.jt-pl{list-style:none;margin:0;padding:0}
.jt-pl li{margin:0 0 .6rem}
.jt-pp{display:block;font-size:12.5px;opacity:.85;background:none;padding:0;overflow-wrap:anywhere}
.jt-pl pre{margin:.15rem 0 0;padding:.5rem;border:1px solid var(--jt-line);border-radius:6px;background:var(--jt-soft);overflow:auto;max-height:200px;font:13px/1.5 ui-monospace,SFMono-Regular,Menlo,Consolas,monospace}
.jt-hint{margin:.2rem 0 .5rem;opacity:.8}
.jt-err{margin:.2rem 0;padding:.4rem .7rem;border-left:4px solid var(--jt-bad);background:rgba(220,38,38,.1)}
.jt-outbar{margin-top:.75rem;justify-content:flex-end}
.jt-privacy{margin:1rem 0 0;font-size:13.5px;opacity:.8}
.jt-drop{position:absolute;inset:0;z-index:5;display:flex;align-items:center;justify-content:center;background:rgba(15,118,110,.9);color:#fff;font-size:1.25rem;font-weight:600;border-radius:8px}
.jt-toast{position:fixed;left:50%;bottom:1.25rem;transform:translateX(-50%);z-index:50;max-width:90vw;padding:.55rem 1rem;background:#111;color:#fff;border-radius:6px;font-size:14px;text-align:center}
</style>

<script>
(function () {
"use strict";
var WS_RE = /[\u00a0\u1680\u2000-\u200a\u2028\u2029\u202f\u205f\u3000\ufeff]/;
var MAXDEPTH = 800;
function esc(s) {
  return String(s).replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/"/g, "&quot;");
}
function escText(s) {
  return String(s).replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
}
function lineStarts(t) {
  var a = [0], p = t.indexOf("\n");
  while (p !== -1) { a.push(p + 1); p = t.indexOf("\n", p + 1); }
  return a;
}
function lineCol(st, pos) {
  var lo = 0, hi = st.length - 1;
  while (lo < hi) {
    var m = (lo + hi + 1) >> 1;
    if (st[m] <= pos) lo = m; else hi = m - 1;
  }
  return { line: lo + 1, col: pos - st[lo] + 1 };
}
function showCh(c) {
  if (c === undefined) return "จุดสิ้นสุดของข้อมูล";
  if (c === "\n") return "การขึ้นบรรทัดใหม่";
  return "\u201c" + c + "\u201d";
}
/* ---------- unwrap: code fence, var x = ..., JSONP ---------- */
function unwrap(text) {
  var s = 0, e = text.length, fx = [], m;
  var isWs = function (c) { return /\s/.test(c) || c === "\ufeff"; };
  while (s < e && isWs(text[s])) s++;
  while (e > s && isWs(text[e - 1])) e--;
  var body = function () { return text.slice(s, e); };
  m = /^\x60{3}[^\n\x60]*\n/.exec(body());
  if (m) {
    fx.push({ pos: s, msg: "มี code fence ครอบอยู่ (เช่นจากคำตอบในแชต)" });
    s += m[0].length;
    var b = body(), k = b.lastIndexOf("\x60\x60\x60");
    if (k !== -1 && b.slice(k).replace(/\x60/g, "").trim() === "") e = s + k;
    while (e > s && isWs(text[e - 1])) e--;
  }
  m = /^(?:(?:var|let|const)\s+)?[A-Za-z_$][\w$.]*\s*=\s*(?=[\[{"'\-\d\u201c\u2018])/.exec(body());
  if (!m) m = /^export\s+default\s+(?=[\[{"'])/.exec(body());
  if (m) {
    fx.push({ pos: s, msg: "มีโค้ดครอบข้อมูลอยู่ (เช่น var data =)" });
    s += m[0].length;
    while (e > s && (text[e - 1] === ";" || isWs(text[e - 1]))) e--;
  } else {
    m = /^[A-Za-z_$][\w$.]*\s*\(\s*(?=[\[{"'\-\d])/.exec(body());
    if (m) {
      var q = e;
      while (q > s && (text[q - 1] === ";" || isWs(text[q - 1]))) q--;
      if (text[q - 1] === ")") {
        fx.push({ pos: s, msg: "ข้อมูลถูกครอบด้วยฟังก์ชัน (JSONP)" });
        s += m[0].length;
        e = q - 1;
        while (e > s && isWs(text[e - 1])) e--;
      }
    }
  }
  return { s: s, e: e, fx: fx };
}
/* ---------- tolerant parser -> AST ---------- */
/* AST: {t:'o',e:[{k,v}]} {t:'a',i:[]} {t:'s',v} {t:'n',r} {t:'l',r} */
function parseText(src) {
  var u = unwrap(src);
  var i = u.s, n = u.e;
  var fixes = u.fx.slice(), warns = [], wsLogged = false;
  var fatal = null;
  function fail(pos, msg) { var er = new Error(msg); er.pos = pos; er.isParse = true; throw er; }
  function fix(pos, msg) { fixes.push({ pos: pos, msg: msg }); }
  function skipWs() {
    for (;;) {
      if (i >= n) return;
      var c = src[i];
      if (c === " " || c === "\t" || c === "\n" || c === "\r") { i++; continue; }
      if (c === "/" && src[i + 1] === "/") {
        var st = i;
        while (i < n && src[i] !== "\n") i++;
        fix(st, "มีคอมเมนต์ (JSON ไม่อนุญาตให้มีคอมเมนต์)");
        continue;
      }
      if (c === "/" && src[i + 1] === "*") {
        var st2 = i, k = src.indexOf("*/", i + 2);
        if (k === -1 || k + 2 > n) i = n; else i = k + 2;
        fix(st2, "มีคอมเมนต์ (JSON ไม่อนุญาตให้มีคอมเมนต์)");
        continue;
      }
      if (WS_RE.test(c)) {
        if (!wsLogged) { wsLogged = true; fix(i, "มีช่องว่างพิเศษ เช่น non-breaking space หรือช่องว่างเต็มความกว้าง"); }
        i++;
        continue;
      }
      return;
    }
  }
  function classify(pos) {
    var j = pos + 1, nl = false;
    while (j < n && /\s/.test(src[j])) { if (src[j] === "\n") nl = true; j++; }
    if (j >= n) return "end";
    var d = src[j];
    if (",:]}".indexOf(d) !== -1) return "end";
    if (d === "/" && (src[j + 1] === "/" || src[j + 1] === "*")) return "end";
    if (nl && /["'{\[\-\d A-Za-z_$\u201c\u2018\u0E00-\u0E7F]/.test(d)) return "end";
    if (d === '"' || d === "'" || d === "{" || d === "[" || d === "\u201c" || d === "\u2018") return "ambiguous";
    if (j > pos + 1 && /["'\u201c\u2018]/.test(d)) return "ambiguous";
    return "inner";
  }
  var CH = /[^"'\\\u2018-\u201d\x00-\x1f]+/y;
  function str() {
    var st = i, q = src[i], closers;
    if (q === "\u201c" || q === "\u201d") closers = "\u201c\u201d\"";
    else if (q === "\u2018" || q === "\u2019") closers = "\u2018\u2019'";
    else closers = q;
    if (q !== '"') fix(st, "ใช้เครื่องหมายคำพูดที่ไม่ใช่ \" (พบ " + q + ")");
    i++;
    var out = "";
    for (;;) {
      if (i >= n) { fix(n, "สตริงไม่ได้ปิดท้าย (ข้อมูลอาจถูกตัด)"); return out; }
      CH.lastIndex = i;
      var cm = CH.exec(src);
      if (cm) {
        var len = Math.min(cm[0].length, n - i);
        out += cm[0].slice(0, len);
        i += len;
        continue;
      }
      var c = src[i];
      if (closers.indexOf(c) !== -1) {
        var k = classify(i);
        if (k === "end") { i++; return out; }
        if (k === "inner") {
          fix(i, "เครื่องหมายคำพูดภายในข้อความต้องใส่ \\ นำหน้า");
          out += c; i++;
          continue;
        }
        fail(i, "เครื่องหมายคำพูดโดด ๆ ภายในข้อความ หรือมีสองรายการในบรรทัดเดียวที่ไม่มีเครื่องหมายจุลภาคคั่น");
      }
      if (c === "\\") {
        var d = src[i + 1];
        if (i + 1 >= n) { fix(i, "มีเครื่องหมาย \\ เกินที่ท้ายข้อความ"); out += "\\"; i++; continue; }
        if (d === '"') { out += '"'; i += 2; }
        else if (d === "\\") { out += "\\"; i += 2; }
        else if (d === "/") { out += "/"; i += 2; }
        else if (d === "b") { out += "\b"; i += 2; }
        else if (d === "f") { out += "\f"; i += 2; }
        else if (d === "n") { out += "\n"; i += 2; }
        else if (d === "r") { out += "\r"; i += 2; }
        else if (d === "t") { out += "\t"; i += 2; }
        else if (d === "u") {
          var h = src.substr(i + 2, 4);
          if (/^[0-9a-fA-F]{4}$/.test(h)) { out += String.fromCharCode(parseInt(h, 16)); i += 6; }
          else { fix(i, "\\u ต้องตามด้วยเลขฐานสิบหก 4 หลัก"); out += "\\u"; i += 2; }
        }
        else if (d === "'") { fix(i, "\\' ไม่ใช่ escape ที่ JSON รองรับ"); out += "'"; i += 2; }
        else { fix(i, "มีเครื่องหมาย \\ เกิน เช่นในพาธของ Windows"); out += "\\"; i++; }
        continue;
      }
      if (c < " ") {
        fix(i, "มีการขึ้นบรรทัดใหม่หรือแท็บในสตริง ต้องเขียนเป็น \\n หรือ \\t");
        out += c; i++;
        continue;
      }
      out += c; i++;
    }
  }
  function num() {
    var st = i, j = i, neg = false;
    if (src[j] === "+" || src[j] === "-") { neg = src[j] === "-"; j++; }
    var wm = /^[A-Za-z]+/.exec(src.slice(j, j + 12));
    if (wm) {
      if (wm[0] === "Infinity" || wm[0] === "NaN") {
        fix(st, "ค่า " + wm[0] + " ไม่มีใน JSON จึงแปลงเป็น null");
        i = j + wm[0].length;
        return { t: "l", r: "null" };
      }
      fail(st, "ตัวเลขไม่ถูกต้อง");
    }
    if (src[j] === "0" && (src[j + 1] === "x" || src[j + 1] === "X")) {
      var hm = /^0[xX][0-9a-fA-F]+/.exec(src.slice(j, j + 40));
      if (hm) {
        var dec;
        try { dec = BigInt(hm[0]).toString(); } catch (er) { fail(st, "ตัวเลขฐานสิบหกไม่ถูกต้อง"); }
        fix(st, "ตัวเลขฐานสิบหก " + hm[0] + " แปลงเป็นเลขฐานสิบ");
        i = j + hm[0].length;
        return { t: "n", r: (neg ? "-" : "") + dec };
      }
    }
    var re = /(?:\d+\.?\d*|\.\d+)(?:[eE][+-]?\d+)?/y;
    re.lastIndex = j;
    var m = re.exec(src);
    if (!m || j + m[0].length > n) fail(st, "ตัวเลขไม่ถูกต้อง");
    var raw = m[0], after = src[j + raw.length];
    if (after !== undefined && j + raw.length < n && /[A-Za-z_$]/.test(after)) fail(st, "ตัวเลขไม่ถูกต้อง (มีตัวอักษรต่อท้ายตัวเลข)");
    if (/^0\d/.test(raw)) fail(st, "ตัวเลขห้ามขึ้นต้นด้วย 0 ไม่ทราบว่าตั้งใจเป็นเลขฐานแปดหรือข้อความ");
    var out = raw;
    if (out[0] === ".") { out = "0" + out; fix(st, "ตัวเลขที่ขึ้นต้นด้วยจุดทศนิยมต้องเขียนเป็น 0" + raw); }
    if (/\.(?=[eE]|$)/.test(out)) { out = out.replace(/\.(?=[eE]|$)/, ""); fix(st, "ตัวเลขมีจุดทศนิยมค้างอยู่ท้าย"); }
    if (src[st] === "+") fix(st, "ตัวเลขมีเครื่องหมาย + นำหน้า JSON ไม่รองรับ");
    i = j + raw.length;
    return { t: "n", r: (neg ? "-" : "") + out };
  }
  function word() {
    var re = /[A-Za-z_$][\w$]*/y;
    re.lastIndex = i;
    var w = re.exec(src)[0], st = i;
    var lw = w.toLowerCase();
    var map = { "true": "true", "false": "false", "null": "null", "none": "null", "undefined": "null", "nan": "null", "infinity": "null" };
    if (!Object.prototype.hasOwnProperty.call(map, lw)) {
      fail(st, "คำว่า " + w + " ไม่มีเครื่องหมายคำพูดแต่ใช้เป็นค่า ไม่ทราบว่าตั้งใจให้เป็นข้อความหรือไม่");
    }
    i += w.length;
    if (w !== "true" && w !== "false" && w !== "null") {
      fix(st, "ค่า " + w + " ไม่ใช่ค่าของ JSON จึงแปลงเป็น " + map[lw]);
    }
    return { t: "l", r: map[lw] };
  }
  function key() {
    var c = src[i];
    if (c === '"' || c === "'" || c === "\u201c" || c === "\u2018" || c === "\u201d" || c === "\u2019") return str();
    var re = /[^\s:,{}\[\]"'\u201c\u201d\u2018\u2019]+/y;
    re.lastIndex = i;
    var m = re.exec(src);
    if (m && i + m[0].length <= n) {
      fix(i, "ชื่อ (key) " + m[0] + " ไม่มีเครื่องหมายคำพูด");
      i += m[0].length;
      return m[0];
    }
    fail(i, "ตรงนี้ต้องเป็นชื่อ (key) ในเครื่องหมายคำพูด แต่พบ " + showCh(c));
  }
  function object(depth) {
    i++;
    var ent = [], seen = new Set();
    for (;;) {
      skipWs();
      if (i >= n) { fix(n, "ขาด } ปิดท้าย (ข้อมูลอาจถูกตัด)"); break; }
      if (src[i] === "}") { i++; break; }
      if (src[i] === ",") fail(i, "มีเครื่องหมายจุลภาคซ้ำหรือไม่มีรายการก่อนหน้า");
      if (src[i] === "]") fail(i, "วงเล็บปิดไม่ตรงกับวงเล็บเปิด (พบ ] แต่ต้องการ })");
      var kpos = i, k = key();
      skipWs();
      if (src[i] !== ":" || i >= n) fail(i, "ขาดเครื่องหมาย : หลังชื่อ (key)");
      i++;
      skipWs();
      if (i >= n || src[i] === "," || src[i] === "}") fail(i, "ไม่มีค่าหลังเครื่องหมาย :");
      var v = value(depth + 1);
      if (seen.has(k)) warns.push({ pos: kpos, msg: "ชื่อ " + k + " ซ้ำในออบเจ็กต์เดียวกัน โปรแกรมที่อ่านมักเก็บไว้เพียงค่าเดียว" });
      seen.add(k);
      ent.push({ k: k, v: v });
      var after = i;
      skipWs();
      var nl = src.slice(after, i).indexOf("\n") !== -1;
      if (i >= n) { fix(n, "ขาด } ปิดท้าย (ข้อมูลอาจถูกตัด)"); break; }
      if (src[i] === ",") {
        i++;
        skipWs();
        if (i >= n) { fix(n, "ขาด } ปิดท้าย (ข้อมูลอาจถูกตัด)"); break; }
        if (src[i] === "}") { fix(i, "มีเครื่องหมายจุลภาคเกินท้ายรายการสุดท้าย"); i++; break; }
        continue;
      }
      if (src[i] === "}") { i++; break; }
      if (src[i] === "]") fail(i, "วงเล็บปิดไม่ตรงกับวงเล็บเปิด (พบ ] แต่ต้องการ })");
      if (nl) { fix(after, "ขาดเครื่องหมายจุลภาคระหว่างรายการ"); continue; }
      fail(i, "มีสองรายการในบรรทัดเดียวที่ไม่มีเครื่องหมายจุลภาคคั่น");
    }
    return { t: "o", e: ent };
  }
  function array(depth) {
    i++;
    var items = [];
    for (;;) {
      skipWs();
      if (i >= n) { fix(n, "ขาด ] ปิดท้าย (ข้อมูลอาจถูกตัด)"); break; }
      if (src[i] === "]") { i++; break; }
      if (src[i] === ",") fail(i, "มีเครื่องหมายจุลภาคซ้ำหรือไม่มีรายการก่อนหน้า");
      if (src[i] === "}") fail(i, "วงเล็บปิดไม่ตรงกับวงเล็บเปิด (พบ } แต่ต้องการ ])");
      items.push(value(depth + 1));
      var after = i;
      skipWs();
      var nl = src.slice(after, i).indexOf("\n") !== -1;
      if (i >= n) { fix(n, "ขาด ] ปิดท้าย (ข้อมูลอาจถูกตัด)"); break; }
      if (src[i] === ",") {
        i++;
        skipWs();
        if (i >= n) { fix(n, "ขาด ] ปิดท้าย (ข้อมูลอาจถูกตัด)"); break; }
        if (src[i] === "]") { fix(i, "มีเครื่องหมายจุลภาคเกินท้ายรายการสุดท้าย"); i++; break; }
        continue;
      }
      if (src[i] === "]") { i++; break; }
      if (src[i] === "}") fail(i, "วงเล็บปิดไม่ตรงกับวงเล็บเปิด (พบ } แต่ต้องการ ])");
      if (nl) { fix(after, "ขาดเครื่องหมายจุลภาคระหว่างรายการ"); continue; }
      fail(i, "มีสองรายการในบรรทัดเดียวที่ไม่มีเครื่องหมายจุลภาคคั่น");
    }
    return { t: "a", i: items };
  }
  function value(depth) {
    if (depth > MAXDEPTH) fail(i, "ข้อมูลซ้อนลึกเกิน " + MAXDEPTH + " ระดับ");
    skipWs();
    if (i >= n) fail(i, "ข้อมูลจบก่อนครบ");
    var c = src[i];
    if (c === "{") return object(depth);
    if (c === "[") return array(depth);
    if (c === '"' || c === "'" || c === "\u201c" || c === "\u2018" || c === "\u201d" || c === "\u2019") return { t: "s", v: str() };
    if (c === "-" || c === "+" || c === "." || (c >= "0" && c <= "9")) return num();
    if (/[A-Za-z_$]/.test(c)) return word();
    fail(i, "พบอักขระที่ไม่คาดคิด " + showCh(c));
  }
  var ast = null;
  try {
    skipWs();
    if (i >= n) fail(i, "ไม่มีข้อมูล JSON");
    var vals = [], firstPos = i;
    for (;;) {
      vals.push(value(0));
      skipWs();
      if (i >= n) break;
      if (!/[\[{"'\-+.\d tfnTFNuIN\u201c\u2018]/.test(src[i])) fail(i, "มีข้อมูลเกินหลัง JSON ที่สมบูรณ์");
    }
    if (vals.length > 1) {
      fix(firstPos, "พบหลายค่าต่อกัน (เช่น JSON Lines) จึงรวมเป็นรายการเดียว");
      ast = { t: "a", i: vals };
    } else ast = vals[0];
  } catch (er) {
    if (!er.isParse) throw er;
    fatal = { pos: er.pos, msg: er.message };
    ast = null;
  }
  fixes.sort(function (a, b) { return a.pos - b.pos; });
  return { ast: ast, fixes: fixes, warns: warns, fatal: fatal };
}
function toAst(v) {
  if (v === null) return { t: "l", r: "null" };
  var ty = typeof v;
  if (ty === "string") return { t: "s", v: v };
  if (ty === "number") return { t: "n", r: String(v) };
  if (ty === "boolean") return { t: "l", r: String(v) };
  if (Array.isArray(v)) return { t: "a", i: v.map(toAst) };
  return { t: "o", e: Object.keys(v).map(function (k) { return { k: k, v: toAst(v[k]) }; }) };
}
/* ---------- serializer ---------- */
function ser(n, ind, lvl) {
  switch (n.t) {
    case "s": return JSON.stringify(n.v);
    case "n": case "l": return n.r;
    case "a": {
      if (!n.i.length) return "[]";
      var parts = n.i.map(function (x) { return ser(x, ind, lvl + 1); });
      if (!ind) return "[" + parts.join(",") + "]";
      var pad = ind.repeat(lvl + 1);
      return "[\n" + pad + parts.join(",\n" + pad) + "\n" + ind.repeat(lvl) + "]";
    }
    default: {
      if (!n.e.length) return "{}";
      var ps = n.e.map(function (x) { return JSON.stringify(x.k) + (ind ? ": " : ":") + ser(x.v, ind, lvl + 1); });
      if (!ind) return "{" + ps.join(",") + "}";
      var pd = ind.repeat(lvl + 1);
      return "{\n" + pd + ps.join(",\n" + pd) + "\n" + ind.repeat(lvl) + "}";
    }
  }
}
function sortAst(n) {
  if (n.t === "o") {
    var e = n.e.map(function (x) { return { k: x.k, v: sortAst(x.v) }; });
    e.sort(function (a, b) { return a.k < b.k ? -1 : a.k > b.k ? 1 : 0; });
    return { t: "o", e: e };
  }
  if (n.t === "a") return { t: "a", i: n.i.map(sortAst) };
  return n;
}
function astStats(n) {
  var depth = 0, keys = 0, vals = 0;
  (function walk(x, d) {
    if (d > depth) depth = d;
    vals++;
    if (x.t === "o") { keys += x.e.length; x.e.forEach(function (y) { walk(y.v, d + 1); }); }
    else if (x.t === "a") x.i.forEach(function (y) { walk(y, d + 1); });
  })(n, 1);
  return { depth: depth, keys: keys, vals: vals };
}
/* ---------- analyze ---------- */
function analyze(text) {
  var r = parseText(text);
  var native = true, nativeMsg = "", nativeVal;
  try { nativeVal = JSON.parse(text); } catch (er) { native = false; nativeMsg = er.message || String(er); }
  var starts = lineStarts(text);
  var res = { valid: native, ast: null, fixable: false, errors: [], warns: r.warns, starts: starts };
  if (native) {
    if (r.ast && !r.fatal) res.ast = r.ast;
    else {
      try { res.ast = toAst(nativeVal); }
      catch (er0) { res.ast = null; res.tooDeep = true; }
    }
    return res;
  }
  var errs = r.fixes.map(function (f) { return { pos: f.pos, msg: f.msg, fixable: true }; });
  if (r.fatal) {
    errs.push({ pos: r.fatal.pos, msg: r.fatal.msg, fixable: false });
  } else if (!errs.length) {
    var pm = /position (\d+)/.exec(nativeMsg);
    errs.push({ pos: pm ? +pm[1] : 0, msg: "ไวยากรณ์ JSON ไม่ถูกต้อง (" + nativeMsg + ")", fixable: false });
  } else if (r.ast) {
    var ok = true;
    try { JSON.parse(ser(r.ast, "")); } catch (er2) { ok = false; }
    if (ok) { res.fixable = true; res.ast = r.ast; }
  }
  if (!errs.length) errs.push({ pos: 0, msg: "ไวยากรณ์ JSON ไม่ถูกต้อง", fixable: false });
  res.errors = errs;
  return res;
}
/* ---------- converters ---------- */
function cellText(n) {
  if (n.t === "s") return n.v;
  if (n.t === "n") return n.r;
  if (n.t === "l") return n.r === "null" ? "" : n.r;
  return "";
}
function flatten(n, prefix, out) {
  if (n.t === "o") {
    if (!n.e.length) { if (prefix) out.push([prefix, "{}"]); return; }
    n.e.forEach(function (x) { flatten(x.v, prefix ? prefix + "." + x.k : x.k, out); });
  } else if (n.t === "a") {
    if (!n.i.length) { if (prefix) out.push([prefix, "[]"]); return; }
    n.i.forEach(function (x, idx) { flatten(x, prefix + "[" + idx + "]", out); });
  } else out.push([prefix || "value", cellText(n)]);
}
function toCsv(ast) {
  var rows = ast.t === "a" ? ast.i : [ast];
  var cols = [], idx = new Map(), data = [];
  rows.forEach(function (r) {
    var out = [], rec = new Map();
    flatten(r, "", out);
    out.forEach(function (p) {
      if (!idx.has(p[0])) { idx.set(p[0], cols.length); cols.push(p[0]); }
      rec.set(p[0], p[1]);
    });
    data.push(rec);
  });
  var q = function (s) { return /[",\r\n]/.test(s) || /^\s|\s$/.test(s) ? '"' + s.replace(/"/g, '""') + '"' : s; };
  if (!cols.length) return "";
  var lines = [cols.map(q).join(",")];
  data.forEach(function (rec) { lines.push(cols.map(function (c) { return rec.has(c) ? q(rec.get(c)) : ""; }).join(",")); });
  return lines.join("\r\n");
}
function yamlScalar(s) {
  if (s === "" || /^\s|\s$/.test(s) || /^[-?:,\[\]{}#&*!|>'"%@\x60]/.test(s) || /[:#]\s|:$|\s#/.test(s) ||
    /^(true|false|null|yes|no|on|off|y|n|~)$/i.test(s) || /^[-+]?(\d|\.\d)/.test(s) || /[\n\r\t]/.test(s)) return JSON.stringify(s);
  return s;
}
function yamlInline(v) {
  if (v.t === "s") return yamlScalar(v.v);
  if (v.t === "n" || v.t === "l") return v.r;
  if (v.t === "a") return "[]";
  return "{}";
}
function yamlIsLeaf(v) {
  return v.t === "s" || v.t === "n" || v.t === "l" || (v.t === "a" && !v.i.length) || (v.t === "o" && !v.e.length);
}
function yamlLines(n, ind) {
  var out = [];
  if (n.t === "o") {
    n.e.forEach(function (x) {
      var k = yamlScalar(x.k);
      if (yamlIsLeaf(x.v)) out.push(ind + k + ": " + yamlInline(x.v));
      else { out.push(ind + k + ":"); out = out.concat(yamlLines(x.v, ind + "  ")); }
    });
  } else {
    n.i.forEach(function (x) {
      if (yamlIsLeaf(x)) out.push(ind + "- " + yamlInline(x));
      else {
        var sub = yamlLines(x, ind + "  ");
        sub[0] = ind + "- " + sub[0].slice(ind.length + 2);
        out = out.concat(sub);
      }
    });
  }
  return out;
}
function toYaml(ast) {
  if (yamlIsLeaf(ast)) return yamlInline(ast);
  return yamlLines(ast, "").join("\n");
}
function xmlEsc(s) {
  return String(s).replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/"/g, "&quot;")
    .replace(/[\x00-\x08\x0b\x0c\x0e-\x1f]/g, "");
}
function xmlNode(n, name, ind) {
  var ok = /^[A-Za-z_][\w.\-]*$/.test(name) && !/^xml/i.test(name);
  var tag = ok ? name : "item", attr = ok ? "" : ' name="' + xmlEsc(name) + '"';
  if (n.t === "s") return ind + "<" + tag + attr + ">" + xmlEsc(n.v) + "</" + tag + ">";
  if (n.t === "n" || n.t === "l") {
    if (n.r === "null") return ind + "<" + tag + attr + "/>";
    return ind + "<" + tag + attr + ">" + n.r + "</" + tag + ">";
  }
  var kids = n.t === "o" ? n.e.map(function (x) { return xmlNode(x.v, x.k, ind + "  "); }) : n.i.map(function (x) { return xmlNode(x, "item", ind + "  "); });
  if (!kids.length) return ind + "<" + tag + attr + "/>";
  return ind + "<" + tag + attr + ">\n" + kids.join("\n") + "\n" + ind + "</" + tag + ">";
}
function toXml(ast) {
  return '<?xml version="1.0" encoding="UTF-8"?>\n' + xmlNode(ast, "root", "");
}
function pascal(s) {
  var w = String(s).replace(/[^A-Za-z0-9]+/g, " ").trim().split(/\s+/).filter(Boolean);
  var r = w.map(function (x) { return x[0].toUpperCase() + x.slice(1); }).join("");
  if (!r) r = "Item";
  if (/^\d/.test(r)) r = "T" + r;
  return r;
}
function toTs(ast) {
  var decls = [], used = new Set();
  function uniq(base) {
    var nm = base, k = 2;
    while (used.has(nm)) { nm = base + k; k++; }
    used.add(nm);
    return nm;
  }
  function typeOf(nodes, name) {
    var hasS = 0, hasN = 0, hasB = 0, hasNull = 0, objs = [], arrs = [];
    nodes.forEach(function (x) {
      if (x.t === "s") hasS = 1;
      else if (x.t === "n") hasN = 1;
      else if (x.t === "l") { if (x.r === "null") hasNull = 1; else hasB = 1; }
      else if (x.t === "o") objs.push(x);
      else arrs.push(x);
    });
    var parts = [];
    if (hasS) parts.push("string");
    if (hasN) parts.push("number");
    if (hasB) parts.push("boolean");
    if (objs.length) {
      var nm = uniq(pascal(name)), slot = decls.length;
      decls.push("");
      var keys = [], map = new Map(), cnt = new Map();
      objs.forEach(function (o) {
        var seen = new Set();
        o.e.forEach(function (e) {
          if (!map.has(e.k)) { map.set(e.k, []); keys.push(e.k); }
          map.get(e.k).push(e.v);
          if (!seen.has(e.k)) { seen.add(e.k); cnt.set(e.k, (cnt.get(e.k) || 0) + 1); }
        });
      });
      var lines = keys.map(function (k) {
        var pn = /^[A-Za-z_$][\w$]*$/.test(k) ? k : JSON.stringify(k);
        return "  " + pn + (cnt.get(k) < objs.length ? "?" : "") + ": " + typeOf(map.get(k), k) + ";";
      });
      decls[slot] = lines.length ? "interface " + nm + " {\n" + lines.join("\n") + "\n}" : "interface " + nm + " {}";
      parts.push(nm);
    }
    if (arrs.length) {
      var items = [];
      arrs.forEach(function (a) { a.i.forEach(function (x) { items.push(x); }); });
      var t = items.length ? typeOf(items, name + " item") : "unknown";
      if (/ \| /.test(t)) t = "(" + t + ")";
      parts.push(t + "[]");
    }
    if (hasNull) parts.push("null");
    return parts.length ? parts.join(" | ") : "unknown";
  }
  var rootT = typeOf([ast], "Root");
  var out = decls.join("\n\n");
  if (ast.t !== "o") out += (out ? "\n\n" : "") + "type Root = " + rootT + ";";
  return out;
}
/* ---------- JSONPath (subset) ---------- */
function jpKey(k) {
  return /^[A-Za-z_$][\w$]*$/.test(k) ? "." + k : "['" + k.replace(/\\/g, "\\\\").replace(/'/g, "\\'") + "']";
}
function jpParse(expr) {
  expr = expr.trim();
  if (expr[0] !== "$") throw new Error("นิพจน์ต้องขึ้นต้นด้วย $");
  var i = 1, steps = [], m;
  while (i < expr.length) {
    if (expr.substr(i, 2) === "..") {
      i += 2;
      if (expr[i] === "*") { steps.push({ t: "rd" }); steps.push({ t: "wild" }); i++; }
      else if (expr[i] === "[") steps.push({ t: "rd" });
      else {
        m = /^[^.\[\s]+/.exec(expr.slice(i));
        if (!m) throw new Error("หลัง .. ต้องตามด้วยชื่อ หรือ [ ]");
        steps.push({ t: "rd" }); steps.push({ t: "key", k: m[0] });
        i += m[0].length;
      }
      continue;
    }
    if (expr[i] === ".") {
      i++;
      if (expr[i] === "*") { steps.push({ t: "wild" }); i++; }
      else {
        m = /^[^.\[\s]+/.exec(expr.slice(i));
        if (!m) throw new Error("หลังจุดต้องตามด้วยชื่อ key");
        steps.push({ t: "key", k: m[0] });
        i += m[0].length;
      }
      continue;
    }
    if (expr[i] === "[") {
      var c = expr[i + 1];
      if (c === "'" || c === '"') {
        var j = i + 2, s = "";
        while (j < expr.length && expr[j] !== c) {
          if (expr[j] === "\\" && j + 1 < expr.length) { s += expr[j + 1]; j += 2; } else { s += expr[j]; j++; }
        }
        if (expr[j] !== c || expr[j + 1] !== "]") throw new Error("วงเล็บ [ ] ของชื่อ key ไม่สมบูรณ์");
        steps.push({ t: "key", k: s });
        i = j + 2;
        continue;
      }
      var e = expr.indexOf("]", i);
      if (e === -1) throw new Error("ขาด ] ปิดท้าย");
      var inner = expr.slice(i + 1, e).trim();
      if (inner === "*") steps.push({ t: "wild" });
      else if (/^-?\d+$/.test(inner)) steps.push({ t: "idx", n: +inner });
      else if ((m = /^(-?\d*)\s*:\s*(-?\d*)$/.exec(inner))) steps.push({ t: "slice", a: m[1] === "" ? null : +m[1], b: m[2] === "" ? null : +m[2] });
      else throw new Error("ไม่รองรับนิพจน์ [" + inner + "] ใช้ได้เฉพาะ *, ตัวเลข, ช่วง a:b และชื่อในเครื่องหมายคำพูด");
      i = e + 1;
      continue;
    }
    throw new Error("พบอักขระที่ไม่คาดคิดในตำแหน่งที่ " + (i + 1) + " ของนิพจน์");
  }
  return steps;
}
function jpEval(ast, expr) {
  var steps = jpParse(expr);
  var cur = [{ n: ast, p: "$" }], LIMIT = 20000;
  steps.forEach(function (st) {
    var next = [];
    var push = function (n, p) { if (next.length < LIMIT) next.push({ n: n, p: p }); };
    cur.forEach(function (x) {
      var n = x.n;
      if (st.t === "key") {
        if (n.t === "o") n.e.forEach(function (e) { if (e.k === st.k) push(e.v, x.p + jpKey(e.k)); });
      } else if (st.t === "idx") {
        if (n.t === "a") { var ix = st.n < 0 ? n.i.length + st.n : st.n; if (ix >= 0 && ix < n.i.length) push(n.i[ix], x.p + "[" + ix + "]"); }
      } else if (st.t === "wild") {
        if (n.t === "o") n.e.forEach(function (e) { push(e.v, x.p + jpKey(e.k)); });
        else if (n.t === "a") n.i.forEach(function (c, ix) { push(c, x.p + "[" + ix + "]"); });
      } else if (st.t === "slice") {
        if (n.t === "a") {
          var len = n.i.length;
          var a = st.a === null ? 0 : (st.a < 0 ? Math.max(0, len + st.a) : Math.min(st.a, len));
          var b = st.b === null ? len : (st.b < 0 ? Math.max(0, len + st.b) : Math.min(st.b, len));
          for (var q = a; q < b; q++) push(n.i[q], x.p + "[" + q + "]");
        }
      } else if (st.t === "rd") {
        (function walk(y, p) {
          if (next.length >= LIMIT) return;
          push(y, p);
          if (y.t === "o") y.e.forEach(function (e) { walk(e.v, p + jpKey(e.k)); });
          else if (y.t === "a") y.i.forEach(function (c, ix) { walk(c, p + "[" + ix + "]"); });
        })(n, x.p);
      }
    });
    cur = next;
  });
  return cur;
}
function convert(kind, ast) {
  if (kind === "csv") return toCsv(ast);
  if (kind === "yaml") return toYaml(ast);
  if (kind === "xml") return toXml(ast);
  if (kind === "ts") return toTs(ast);
  return JSON.stringify(ser(ast, ""));
}
var root = document.getElementById("jt-app");
if (root) {
  var $ = function (id) { return document.getElementById("jt-" + id); };
  var ta = $("input"), statusEl = $("status"), errsEl = $("errors"), statEl = $("stat"), nameEl = $("name");
  var notice = $("notice"), outText = $("outtext"), emptyEl = $("empty"), treeRoot = $("tree"), pathOut = $("path");
  var S = { text: "", res: null, name: "", backup: null, ver: 0, view: "text", treeKey: "", astKey: "", ast: null,
    out: { text: "", ext: "json", mime: "application/json", bom: false }, pref: { indent: "2", sort: false, view: "text", conv: "csv" } };
  var timer = null, toastTimer = null;
  function loadPref() {
    try {
      var p = JSON.parse(localStorage.getItem("jt-pref") || "{}");
      if (p.indent) S.pref.indent = p.indent;
      S.pref.sort = !!p.sort;
      if (p.view) S.pref.view = p.view;
      if (p.conv) S.pref.conv = p.conv;
    } catch (e) { /* ignore */ }
  }
  function savePref() { try { localStorage.setItem("jt-pref", JSON.stringify(S.pref)); } catch (e) { /* ignore */ } }
  function toast(msg) {
    var t = $("toast");
    t.textContent = msg;
    t.hidden = false;
    clearTimeout(toastTimer);
    toastTimer = setTimeout(function () { t.hidden = true; }, 3500);
  }
  function fmtBytes(b) {
    if (b < 1024) return b + " B";
    if (b < 1048576) return (b / 1024).toFixed(1) + " KB";
    return (b / 1048576).toFixed(2) + " MB";
  }
  function unit() {
    var v = S.pref.indent;
    return v === "4" ? "    " : v === "tab" ? "\t" : v === "min" ? "" : "  ";
  }
  function getAst() {
    var res = S.res;
    if (!res || !res.ast) return null;
    var key = S.ver + ":" + (S.pref.sort ? 1 : 0);
    if (S.astKey !== key) { S.ast = S.pref.sort ? sortAst(res.ast) : res.ast; S.astKey = key; }
    return S.ast;
  }
  /* ---------- status + errors ---------- */
  function snippetHtml(text, pos) {
    var st = text.lastIndexOf("\n", pos - 1) + 1, en = text.indexOf("\n", pos);
    if (en === -1) en = text.length;
    var a = text.slice(Math.max(st, pos - 36), pos), b = text.charAt(pos), c = text.slice(pos + 1, Math.min(en, pos + 24));
    if (b === "" || b === "\n" || b === "\r") b = "\u23ce";
    return escText(a) + "<mark>" + escText(b) + "</mark>" + escText(c);
  }
  function renderStatus() {
    var res = S.res;
    $("fix").hidden = true;
    $("unesc").hidden = true;
    if (!res) {
      statusEl.className = "jt-status";
      statusEl.textContent = "วาง JSON ลงในกล่อง “ข้อมูล JSON” เปิดไฟล์ หรือเลือกตัวอย่างด้านบน ระบบจะตรวจสอบให้ทันทีที่พิมพ์";
      errsEl.innerHTML = "";
      statEl.textContent = "";
      return;
    }
    var bytes = new TextEncoder().encode(S.text).length;
    var info = S.text.split("\n").length + " บรรทัด · " + fmtBytes(bytes);
    if (res.ast) { var st = astStats(res.ast); info += " · ลึก " + st.depth + " ระดับ · " + st.keys.toLocaleString("en-US") + " คีย์"; }
    statEl.textContent = info;
    if (res.valid) {
      statusEl.className = "jt-status ok";
      statusEl.innerHTML = "<strong>JSON ถูกต้อง</strong>" + (res.warns.length ? " · มีคำเตือน " + res.warns.length + " จุด" : "");
      if (res.tooDeep) statusEl.innerHTML += " · ซ้อนลึกเกินไปที่จะแสดงผล";
      if (res.ast && res.ast.t === "s") $("unesc").hidden = false;
    } else {
      var nf = res.errors.filter(function (e) { return !e.fixable; }).length;
      statusEl.className = "jt-status bad";
      statusEl.innerHTML = "<strong>JSON ไม่ถูกต้อง</strong> · พบ " + res.errors.length + " จุด" +
        (res.fixable ? " · แก้อัตโนมัติได้ทั้งหมด" : nf ? " · ต้องแก้เองอย่างน้อย 1 จุด" : "");
      $("fix").hidden = !res.fixable;
    }
    var items = res.errors.map(function (e) { return { e: e, kind: e.fixable ? "fixable" : "fatal" }; })
      .concat(res.warns.map(function (w) { return { e: w, kind: "warn" }; }));
    var html = "";
    items.slice(0, 30).forEach(function (it) {
      var lc = lineCol(res.starts, it.e.pos);
      var tag = it.kind === "warn" ? "คำเตือน" : it.kind === "fixable" ? "แก้ให้ได้" : "ต้องแก้เอง";
      html += '<li class="jt-e-' + it.kind + '"><button type="button" data-pos="' + it.e.pos + '"><span class="jt-ln">บรรทัด ' + lc.line + ":" + lc.col +
        '</span> <span class="jt-tag">' + tag + "</span> " + escText(it.e.msg) + '<code class="jt-sn">' + snippetHtml(S.text, it.e.pos) + "</code></button></li>";
    });
    if (items.length > 30) html += '<li class="jt-more-e">และอีก ' + (items.length - 30) + " รายการ</li>";
    errsEl.innerHTML = html;
  }
  /* ---------- outputs ---------- */
  function highlight(t) {
    return escText(t).replace(/("(?:\\.|[^"\\\n])*")(\s*:)?|\b(true|false|null)\b|-?\d+(?:\.\d+)?(?:[eE][+-]?\d+)?/g,
      function (m, s, colon, b) {
        if (s) return colon ? '<span class="jt-hk">' + s + "</span>" + colon : '<span class="jt-hs">' + s + "</span>";
        if (b) return '<span class="jt-hb">' + m + "</span>";
        return '<span class="jt-hn">' + m + "</span>";
      });
  }
  function setOut(text, ext, mime, bom) { S.out = { text: text, ext: ext, mime: mime, bom: !!bom }; }
  function showPane(name) {
    emptyEl.hidden = true;
    ["text", "tree", "path", "conv"].forEach(function (v) {
      $("pane-" + v).hidden = v !== name;
      var b = $("tab-" + v);
      b.setAttribute("aria-selected", v === name ? "true" : "false");
      b.tabIndex = v === name ? 0 : -1;
    });
  }
  function emptyOut(msg) {
    setOut("", "json", "application/json");
    notice.hidden = true;
    $("apply").hidden = true;
    ["text", "tree", "path", "conv"].forEach(function (v) {
      $("pane-" + v).hidden = true;
      var b = $("tab-" + v);
      b.setAttribute("aria-selected", v === S.view ? "true" : "false");
      b.tabIndex = v === S.view ? 0 : -1;
    });
    emptyEl.textContent = msg;
    emptyEl.hidden = false;
  }
  function renderOutput() {
    var res = S.res, view = S.view;
    var ast = getAst();
    $("apply").hidden = true;
    if (!res) { S.treeKey = ""; treeRoot.innerHTML = ""; emptyOut("ผลลัพธ์จะแสดงที่นี่"); return; }
    if (!ast) {
      S.treeKey = "";
      treeRoot.innerHTML = "";
      emptyOut(res.tooDeep ? "ข้อมูลซ้อนลึกเกินกว่าจะแสดงผลได้" : "ผลลัพธ์จะแสดงเมื่อ JSON ถูกต้อง");
      return;
    }
    showPane(view);
    if (!res.valid && res.fixable) {
      notice.hidden = false;
      notice.textContent = "แก้ให้ในผลลัพธ์แล้ว " + res.errors.length + " จุด ข้อความในกล่องยังคงเดิมจนกว่าคุณจะกด \u201cแก้ไขให้\u201d";
    } else notice.hidden = true;
    try {
      if (view === "text") renderText(ast);
      else if (view === "tree") renderTree(ast);
      else if (view === "path") renderPath(ast);
      else renderConv(ast);
    } catch (e) {
      emptyOut("เกิดข้อผิดพลาดในการสร้างผลลัพธ์: " + (e && e.message ? e.message : e));
    }
  }
  function renderText(ast) {
    var out = ser(ast, unit(), 0);
    if (out.length < 300000) outText.innerHTML = highlight(out); else outText.textContent = out;
    setOut(out, "json", "application/json");
    $("apply").hidden = out === S.text;
  }
  function renderTree(ast) {
    var out = ser(ast, unit(), 0);
    setOut(out, "json", "application/json");
    var key = S.ver + ":" + (S.pref.sort ? 1 : 0);
    if (S.treeKey !== key) {
      S.treeKey = key;
      treeRoot.innerHTML = "";
      pathOut.textContent = "$";
      var ul = document.createElement("ul");
      ul.className = "jt-tree";
      ul.setAttribute("role", "tree");
      var li = makeNode(ast, null, "$", false);
      ul.appendChild(li);
      treeRoot.appendChild(ul);
      toggle(li, true);
    }
  }
  function renderPath(ast) {
    var q = $("pq").value.trim(), box = $("presult");
    if (!q) {
      box.innerHTML = '<p class="jt-hint">พิมพ์นิพจน์ JSONPath เช่น <code>$.orders[0].id</code> หรือ <code>$..name</code> หรือคลิกแถวในมุมมองต้นไม้เพื่อดูพาธ</p>';
      setOut("", "json", "application/json");
      return;
    }
    var res;
    try { res = jpEval(ast, q); } catch (e) {
      box.innerHTML = '<p class="jt-err">' + escText(e.message) + "</p>";
      setOut("", "json", "application/json");
      return;
    }
    var html = '<p class="jt-hint">พบ ' + res.length.toLocaleString("en-US") + " รายการ" + (res.length > 200 ? " (แสดง 200 รายการแรก)" : "") + "</p><ol class=\"jt-pl\">";
    res.slice(0, 200).forEach(function (x) {
      var v = ser(x.n, "  ", 0);
      if (v.length > 1500) v = v.slice(0, 1500) + "\n\u2026";
      html += "<li><code class=\"jt-pp\">" + escText(x.p) + "</code><pre>" + highlight(v) + "<\/pre></li>";
    });
    box.innerHTML = html + "</ol>";
    setOut(ser({ t: "a", i: res.map(function (x) { return x.n; }) }, "  ", 0), "json", "application/json");
  }
  var CONV = { csv: ["csv", "text/csv", true], yaml: ["yaml", "text/yaml", false], xml: ["xml", "application/xml", false], ts: ["ts", "text/plain", false], str: ["txt", "text/plain", false] };
  function renderConv(ast) {
    var kind = $("conv").value, text = convert(kind, ast), box = $("convout");
    var c = CONV[kind];
    if (!text) { box.textContent = "ไม่มีข้อมูลที่แปลงได้"; setOut("", c[0], c[1], c[2]); return; }
    box.textContent = text;
    setOut(text, c[0], c[1], c[2]);
  }
  /* ---------- tree ---------- */
  function pathKey(k) {
    return /^[A-Za-z_$][\w$]*$/.test(k) ? "." + k : "['" + k.replace(/\\/g, "\\\\").replace(/'/g, "\\'") + "']";
  }
  function valueHtml(n) {
    if (n.t === "s") {
      var v = n.v.length > 300 ? n.v.slice(0, 300) + "\u2026" : n.v;
      return '<span class="jt-hs" title="' + esc(n.v.slice(0, 500)) + '">' + escText(JSON.stringify(v)) + "</span>";
    }
    if (n.t === "n") return '<span class="jt-hn">' + escText(n.r) + "</span>";
    return '<span class="jt-hb">' + n.r + "</span>";
  }
  function kidsCount(node) { return node.t === "o" ? node.e.length : node.t === "a" ? node.i.length : 0; }
  function makeNode(node, label, path, isIdx) {
    var li = document.createElement("li");
    li.className = "jt-n";
    var row = document.createElement("div");
    row.className = "jt-r";
    row.tabIndex = 0;
    row.setAttribute("role", "treeitem");
    var cnt = kidsCount(node), html = "";
    html += '<span class="jt-tg" aria-hidden="true">' + (cnt ? "\u25b8" : "") + "</span>";
    if (label !== null) html += '<span class="jt-hk">' + escText(isIdx ? label : JSON.stringify(label)) + '</span><span class="jt-p">: </span>';
    if (node.t === "o") html += '<span class="jt-m">{ ' + cnt.toLocaleString("en-US") + " }</span>";
    else if (node.t === "a") html += '<span class="jt-m">[ ' + cnt.toLocaleString("en-US") + " ]</span>";
    else html += valueHtml(node);
    row.innerHTML = html;
    if (cnt) row.setAttribute("aria-expanded", "false");
    li.appendChild(row);
    li._node = node; li._path = path; li._shown = 0; li._ul = null;
    return li;
  }
  function fill(li) {
    var node = li._node, ul = li._ul, total = kidsCount(node);
    if (li._more) { li._more.remove(); li._more = null; }
    var end = Math.min(total, li._shown + 200);
    for (var k = li._shown; k < end; k++) {
      if (node.t === "o") ul.appendChild(makeNode(node.e[k].v, node.e[k].k, li._path + pathKey(node.e[k].k), false));
      else ul.appendChild(makeNode(node.i[k], String(k), li._path + "[" + k + "]", true));
    }
    li._shown = end;
    if (end < total) {
      var m = document.createElement("li"), b = document.createElement("button");
      m.className = "jt-more";
      b.type = "button";
      b.textContent = "แสดงเพิ่ม (เหลืออีก " + (total - end).toLocaleString("en-US") + " รายการ)";
      b.addEventListener("click", function () { fill(li); });
      m.appendChild(b);
      ul.appendChild(m);
      li._more = m;
    }
  }
  function toggle(li, force) {
    if (!kidsCount(li._node)) return;
    var row = li.firstChild, open = force === undefined ? !li.classList.contains("open") : force;
    if (open) {
      if (!li._ul) { li._ul = document.createElement("ul"); li.appendChild(li._ul); fill(li); }
      li.classList.add("open");
    } else li.classList.remove("open");
    row.setAttribute("aria-expanded", open ? "true" : "false");
    row.firstChild.textContent = open ? "\u25be" : "\u25b8";
  }
  function openAll(li, budget) {
    if (budget <= 0 || !kidsCount(li._node)) return budget;
    toggle(li, true);
    budget--;
    var kids = li._ul.children;
    for (var k = 0; k < kids.length && budget > 0; k++) {
      if (kids[k].classList.contains("jt-n")) budget = openAll(kids[k], budget);
    }
    return budget;
  }
  function selectRow(row) {
    var old = treeRoot.querySelector(".jt-r.sel");
    if (old) old.classList.remove("sel");
    row.classList.add("sel");
    pathOut.textContent = row.parentNode._path;
  }
  treeRoot.addEventListener("click", function (e) {
    var row = e.target.closest(".jt-r");
    if (!row) return;
    selectRow(row);
    toggle(row.parentNode);
  });
  treeRoot.addEventListener("keydown", function (e) {
    var row = e.target.closest ? e.target.closest(".jt-r") : null;
    if (!row) return;
    if (e.key === "Enter" || e.key === " ") { e.preventDefault(); selectRow(row); toggle(row.parentNode); }
    else if (e.key === "ArrowRight") { toggle(row.parentNode, true); }
    else if (e.key === "ArrowLeft") { toggle(row.parentNode, false); }
  });
  $("expand").addEventListener("click", function () {
    var first = treeRoot.querySelector(".jt-n");
    if (!first) return;
    var left = openAll(first, 600);
    if (left <= 0) toast("เปิดให้บางส่วน (สูงสุดประมาณ 600 โหนด) เพื่อไม่ให้หน้าค้าง");
  });
  $("collapse").addEventListener("click", function () {
    treeRoot.querySelectorAll("li.open").forEach(function (li) { toggle(li, false); });
    var first = treeRoot.querySelector(".jt-n");
    if (first) toggle(first, true);
  });
  /* ---------- actions ---------- */
  function update() {
    S.text = ta.value;
    S.ver++;
    S.res = S.text.trim() ? analyze(S.text) : null;
    $("undo").hidden = S.backup === null;
    renderStatus();
    renderOutput();
  }
  function schedule() {
    clearTimeout(timer);
    timer = setTimeout(update, ta.value.length > 200000 ? 400 : 120);
  }
  function setInput(text, name, keepBackup) {
    if (!keepBackup) S.backup = null;
    ta.value = text;
    if (name !== undefined) { S.name = name; nameEl.textContent = name ? name : ""; }
    update();
  }
  function replaceInput(text) {
    S.backup = ta.value;
    ta.value = text;
    update();
  }
  function fileBase() { return (S.name || "data").replace(/\.[^.]+$/, "") || "data"; }
  function fileName() {
    var o = S.out;
    if (o.ext === "json") return fileBase() + (S.pref.indent === "min" ? ".min" : "") + ".json";
    return fileBase() + "." + o.ext;
  }
  function copyText(text) {
    var done = function () { toast("คัดลอกแล้ว"); };
    var legacy = function () {
      var t = document.createElement("textarea");
      t.value = text; t.style.position = "fixed"; t.style.opacity = "0";
      document.body.appendChild(t); t.select();
      try { document.execCommand("copy"); done(); } catch (e) { toast("คัดลอกไม่สำเร็จ กรุณาเลือกข้อความแล้วกด Ctrl+C"); }
      t.remove();
    };
    if (navigator.clipboard && navigator.clipboard.writeText) navigator.clipboard.writeText(text).then(done, legacy);
    else legacy();
  }
  function download() {
    var o = S.out;
    if (!o.text) { toast("ยังไม่มีผลลัพธ์ให้ดาวน์โหลด"); return; }
    var blob = new Blob([o.bom ? "\ufeff" + o.text : o.text], { type: o.mime + ";charset=utf-8" });
    var a = document.createElement("a");
    a.href = URL.createObjectURL(blob);
    a.download = fileName();
    document.body.appendChild(a);
    a.click();
    a.remove();
    setTimeout(function () { URL.revokeObjectURL(a.href); }, 1500);
  }
  function loadFile(f) {
    if (!f) return;
    if (f.size > 10 * 1024 * 1024) { toast("ไฟล์ใหญ่เกิน 10 MB"); return; }
    var rd = new FileReader();
    rd.onload = function () {
      var text = String(rd.result);
      setInput(text, f.name);
      if (text.indexOf("\ufffd") !== -1) toast("ไฟล์นี้อาจไม่ได้บันทึกเป็น UTF-8 ตัวอักษรบางตัวอาจอ่านไม่ถูกต้อง");
    };
    rd.onerror = function () { toast("อ่านไฟล์ไม่สำเร็จ"); };
    rd.readAsText(f, "UTF-8");
  }
  ta.addEventListener("input", schedule);
  ta.addEventListener("paste", function (e) {
    var files = e.clipboardData && e.clipboardData.files;
    if (files && files.length) { e.preventDefault(); loadFile(files[0]); }
  });
  errsEl.addEventListener("click", function (e) {
    var b = e.target.closest("button[data-pos]");
    if (!b) return;
    var pos = +b.getAttribute("data-pos");
    ta.focus();
    ta.setSelectionRange(pos, Math.min(pos + 1, ta.value.length));
    var lc = lineCol(S.res.starts, pos), lh = parseFloat(getComputedStyle(ta).lineHeight) || 20;
    ta.scrollTop = Math.max(0, (lc.line - 3) * lh);
  });
  $("fix").addEventListener("click", function () {
    var res = S.res;
    if (!res || !res.fixable) return;
    replaceInput(ser(res.ast, S.pref.indent === "min" ? "  " : unit(), 0));
    toast("แก้ไขให้แล้ว กด \u201cเลิกทำ\u201d เพื่อนำข้อความเดิมกลับมา");
  });
  $("unesc").addEventListener("click", function () {
    if (S.res && S.res.ast && S.res.ast.t === "s") replaceInput(S.res.ast.v);
  });
  $("undo").addEventListener("click", function () {
    if (S.backup === null) return;
    var b = S.backup;
    S.backup = null;
    ta.value = b;
    update();
  });
  $("clear").addEventListener("click", function () {
    if (!ta.value) return;
    S.backup = ta.value;
    S.name = ""; nameEl.textContent = "";
    ta.value = "";
    update();
    ta.focus();
  });
  $("open").addEventListener("click", function () { $("file").click(); });
  $("file").addEventListener("change", function () { loadFile(this.files[0]); this.value = ""; });
  $("paste").addEventListener("click", function () {
    if (navigator.clipboard && navigator.clipboard.readText) {
      navigator.clipboard.readText().then(function (t) { if (t) { setInput(t, ""); } }, function () { toast("เบราว์เซอร์ไม่อนุญาตให้อ่านคลิปบอร์ด กรุณากด Ctrl+V ในกล่องข้อความ"); });
    } else toast("เบราว์เซอร์นี้ไม่รองรับปุ่มวาง กรุณากด Ctrl+V ในกล่องข้อความ");
  });
  $("apply").addEventListener("click", function () { if (S.out.text) replaceInput(S.out.text); });
  $("copy").addEventListener("click", function () { if (S.out.text) copyText(S.out.text); else toast("ยังไม่มีผลลัพธ์ให้คัดลอก"); });
  $("download").addEventListener("click", download);
  $("copypath").addEventListener("click", function () { copyText(pathOut.textContent); });
  $("indent").addEventListener("change", function () { S.pref.indent = this.value; savePref(); S.treeKey = ""; renderOutput(); });
  $("sort").addEventListener("change", function () { S.pref.sort = this.checked; savePref(); S.treeKey = ""; renderOutput(); });
  $("conv").addEventListener("change", function () { S.pref.conv = this.value; savePref(); renderOutput(); });
  var pqTimer = null;
  $("pq").addEventListener("input", function () { clearTimeout(pqTimer); pqTimer = setTimeout(renderOutput, 200); });
  ["text", "tree", "path", "conv"].forEach(function (v) {
    $("tab-" + v).addEventListener("click", function () { S.view = v; S.pref.view = v; savePref(); renderOutput(); });
  });
  $("tabs").addEventListener("keydown", function (e) {
    if (e.key !== "ArrowRight" && e.key !== "ArrowLeft") return;
    var order = ["text", "tree", "path", "conv"], k = order.indexOf(S.view);
    k = (k + (e.key === "ArrowRight" ? 1 : order.length - 1)) % order.length;
    S.view = order[k];
    S.pref.view = S.view;
    savePref();
    renderOutput();
    $("tab-" + S.view).focus();
  });
  $("chips").addEventListener("click", function (e) {
    var b = e.target.closest("button[data-q]");
    if (!b) return;
    $("pq").value = b.getAttribute("data-q");
    S.view = "path";
    renderOutput();
  });
  var EX = [
    ["ถูกต้อง", '{"name":"สมชาย","age":30,"skills":["js","php"],"address":{"city":"Bangkok","zip":"10110"}}'],
    ["ขาดเครื่องหมายจุลภาค", '{\n  "name": "Somchai"\n  "age": 30\n}'],
    ["จุลภาคเกิน", '{"a":1,"b":[1,2,3,],}'],
    ["ออบเจกต์ JS", "{name: 'Somchai', active: true, // หมายเหตุ\n tags: ['a', 'b',],}"],
    ["Python ถูกตัดกลางคัน", "{'id': 7, 'ok': True, 'items': [None, 'x', 3.5"],
    ["เครื่องหมายคำพูดในข้อความ", '{"msg": "We say "hello" to all"}'],
    ["ตัวเลขยาว", '{"id": 12345678901234567890, "price": 1.50}'],
    ["ตัวอักษรในรูปรหัส", '{"th":"\\u0e2a\\u0e27\\u0e31\\u0e2a\\u0e14\\u0e35"}'],
    ["JSON Lines", '{"id":1,"name":"A"}\n{"id":2,"name":"B"}'],
    ["สตริงซ้อน", '"{\\"id\\":1,\\"tags\\":[\\"x\\",\\"y\\"]}"']
  ];
  var exHtml = "";
  EX.forEach(function (x, k) { exHtml += '<button type="button" data-ex="' + k + '">' + escText(x[0]) + "</button>"; });
  $("examples").innerHTML = exHtml;
  $("examples").addEventListener("click", function (e) {
    var b = e.target.closest("button[data-ex]");
    if (b) setInput(EX[+b.getAttribute("data-ex")][1], "");
  });
  /* drag & drop */
  var dragDepth = 0;
  root.addEventListener("dragenter", function (e) {
    if (e.dataTransfer && Array.prototype.indexOf.call(e.dataTransfer.types || [], "Files") !== -1) { dragDepth++; $("drop").hidden = false; e.preventDefault(); }
  });
  root.addEventListener("dragover", function (e) { if (!$("drop").hidden) e.preventDefault(); });
  root.addEventListener("dragleave", function () { dragDepth = Math.max(0, dragDepth - 1); if (!dragDepth) $("drop").hidden = true; });
  root.addEventListener("drop", function (e) {
    dragDepth = 0;
    $("drop").hidden = true;
    if (e.dataTransfer && e.dataTransfer.files && e.dataTransfer.files.length) { e.preventDefault(); loadFile(e.dataTransfer.files[0]); }
  });
  loadPref();
  $("indent").value = S.pref.indent;
  $("sort").checked = S.pref.sort;
  $("conv").value = S.pref.conv;
  S.view = ["text", "tree", "path", "conv"].indexOf(S.pref.view) !== -1 ? S.pref.view : "text";
  $("undo").hidden = true;
  update();
  root.classList.add("jt-ready");
}
})();
</script>

## วิธีใช้เครื่องมือ JSON

1. **ใส่ข้อมูล** วาง JSON ลงในกล่อง "ข้อมูล JSON" หรือกด **เปิดไฟล์** หรือลากไฟล์มาวางที่ใดก็ได้ในกรอบเครื่องมือ รองรับไฟล์ไม่เกิน 10 MB ที่บันทึกเป็น UTF-8 หากยังไม่มีข้อมูล ลองกดปุ่มตัวอย่างด้านบนได้
2. **ดูผลตรวจสอบ** เครื่องมือตรวจให้ทันทีที่พิมพ์ จะขึ้นว่า "JSON ถูกต้อง" หรือ "JSON ไม่ถูกต้อง" พร้อมจำนวนจุดที่ผิด แต่ละจุดบอกบรรทัดและตำแหน่ง ข้อความที่พบตรงนั้น และคลิกที่รายการเพื่อกระโดดไปยังจุดนั้นในกล่องได้
3. **แก้ข้อผิดพลาด** ถ้ามีปุ่ม **แก้ไขให้** แสดงว่าทุกจุดแก้ได้อย่างปลอดภัย กดแล้วข้อความในกล่องจะถูกแทนที่ด้วย JSON ที่ถูกต้อง และกด **เลิกทำ** เพื่อนำข้อความเดิมกลับมาได้ ส่วนจุดที่อ่านได้หลายความหมาย เครื่องมือจะรายงานว่า "ต้องแก้เอง" และไม่เดาแทนคุณ
4. **เลือกรูปแบบข้อความ** ในแท็บ **ข้อความ** เลือกการเยื้อง 2 ช่องว่าง 4 ช่องว่าง Tab หรือ **ย่อ** และเลือก **เรียงคีย์ A–Z** เมื่อต้องการเปรียบเทียบ JSON สองชุดที่ต่างกันแค่ลำดับคีย์ ผลลัพธ์จะเปลี่ยนทันที
5. **เปิดดูแบบต้นไม้** ในแท็บ **ต้นไม้** คลิกแถวเพื่อเปิดหรือปิดข้อมูลที่ซ้อนอยู่ แต่ละแถวบอกจำนวนรายการข้างใน คลิกแล้วพาธ JSONPath ของแถวนั้นจะปรากฏด้านล่าง กด **คัดลอกพาธ** เพื่อนำไปใช้ต่อ
6. **ค้นหาข้อมูลด้วย JSONPath** ในแท็บ **JSONPath** พิมพ์นิพจน์ เช่น `$.orders[*].id` หรือ `$..name` เครื่องมือจะแสดงทุกค่าที่ตรงพร้อมพาธของแต่ละค่า
7. **แปลงรูปแบบ** ในแท็บ **แปลง** เลือก CSV, YAML, XML, TypeScript interface หรือสตริง JSON (escape) สำหรับฝังในโค้ด
8. **นำผลลัพธ์ไปใช้** กด **คัดลอก** หรือ **ดาวน์โหลด** ชื่อไฟล์จะอิงจากไฟล์ที่เปิด และไฟล์ที่ย่อจะลงท้ายด้วย `.min.json` ส่วนไฟล์ CSV มี UTF-8 BOM ทำให้เปิดใน Excel แล้วภาษาไทยไม่เพี้ยน หากต้องการให้ผลลัพธ์เข้ามาแทนที่ข้อมูลในกล่อง กด **ใช้ผลลัพธ์แทนข้อมูลเดิม**

## คำศัพท์ที่ควรรู้

### เกี่ยวกับ JSON

- **JSON** (JavaScript Object Notation) รูปแบบข้อความสำหรับเก็บและแลกเปลี่ยนข้อมูล อ่านง่ายทั้งคนและโปรแกรม นิยมใช้ใน API และไฟล์ตั้งค่า
- **ออบเจ็กต์ (Object)** กลุ่มข้อมูลแบบคู่ชื่อกับค่า เขียนในวงเล็บปีกกา เช่น `{"name": "สมชาย"}`
- **อาร์เรย์ (Array)** รายการข้อมูลเรียงลำดับ เขียนในวงเล็บเหลี่ยม เช่น `[1, 2, 3]` ลำดับของรายการเป็นส่วนหนึ่งของข้อมูล
- **คีย์ (Key)** ชื่อของข้อมูลในออบเจ็กต์ ต้องอยู่ในเครื่องหมายคำพูดคู่เสมอ
- **ค่า (Value)** ข้อมูลที่อยู่หลังเครื่องหมาย `:` เป็นได้ทั้งสตริง ตัวเลข บูลีน null ออบเจ็กต์ หรืออาร์เรย์
- **สตริง (String)** ข้อความที่อยู่ในเครื่องหมายคำพูดคู่ `"..."`
- **ตัวเลข (Number)** ตัวเลขที่ไม่มีเครื่องหมายคำพูด ห้ามขึ้นต้นด้วย 0 และไม่มีเลขฐานสิบหก
- **บูลีน (Boolean)** ค่าจริงหรือเท็จ เขียนเป็น `true` หรือ `false` ด้วยตัวพิมพ์เล็กเท่านั้น
- **null** ค่าว่าง หมายถึง "ไม่มีค่า" ต่างจากสตริงว่าง `""`
- **Escape** การเขียนอักขระพิเศษในสตริงด้วยเครื่องหมาย `\` นำหน้า เช่น `\"` แทนเครื่องหมายคำพูด `\n` แทนการขึ้นบรรทัดใหม่
- **ตัวอักษรในรูปรหัส (Unicode escape)** อักขระที่เขียนเป็น `\uXXXX` เช่น ภาษาไทยที่บางภาษาโปรแกรมเขียนออกมาเป็นรหัส เครื่องมือนี้แสดงเป็นตัวอักษรจริงให้อ่านง่าย
- **UTF-8** การเข้ารหัสอักขระที่ JSON ใช้ ทำให้แสดงภาษาไทยได้ถูกต้อง
- **JSON Lines** ไฟล์ที่เขียน JSON หนึ่งค่าต่อหนึ่งบรรทัด ไม่ใช่ JSON ที่ถูกต้องตามมาตรฐาน เครื่องมือจะรวมเป็นอาร์เรย์เดียวให้เมื่อกด **แก้ไขให้**
- **Trailing comma** เครื่องหมายจุลภาคที่เกินอยู่หลังรายการสุดท้าย เป็นข้อผิดพลาดที่พบบ่อยที่สุด
- **คีย์ซ้ำ (Duplicate key)** ชื่อเดียวกันปรากฏสองครั้งในออบเจ็กต์เดียว มาตรฐานไม่ห้าม แต่โปรแกรมที่อ่านมักเก็บไว้เพียงค่าเดียว เครื่องมือจึงแจ้งเป็นคำเตือน

### เกี่ยวกับปุ่มและตัวเลือกในเครื่องมือ

- **จัดรูปแบบ (Format / Pretty print)** จัดข้อความให้มีการเยื้องและขึ้นบรรทัดใหม่ เพื่อให้อ่านโครงสร้างได้ง่าย
- **ย่อ (Minify)** ลบช่องว่างและการขึ้นบรรทัดที่ไม่จำเป็นออก ทำให้ไฟล์เล็กลง เหมาะกับการส่งผ่านเครือข่าย
- **การเยื้อง (Indent)** จำนวนช่องว่างหรือแท็บที่ใช้เลื่อนแต่ละระดับของข้อมูล
- **เรียงคีย์ A–Z** เรียงคีย์ของทุกออบเจ็กต์ตามลำดับตัวอักษรในทุกระดับ โดยตัวพิมพ์ใหญ่มาก่อน ส่วนลำดับของรายการในอาร์เรย์จะไม่ถูกเปลี่ยน
- **ตรวจสอบ (Validate)** การตรวจว่าข้อความเป็น JSON ที่ถูกต้องตามมาตรฐานหรือไม่ พร้อมระบุบรรทัดที่ผิด
- **แก้ไขให้ (Auto-fix)** แก้ข้อผิดพลาดที่แก้ได้อย่างไม่คลุมเครือ เช่น จุลภาคเกิน คอมเมนต์ เครื่องหมายคำพูดเดี่ยว `True`/`None` และ JSON ที่ถูกตัดกลางคัน
- **เลิกทำ (Undo)** นำข้อความเดิมกลับมาหลังกดแก้ไขให้ ล้าง หรือใช้ผลลัพธ์แทนข้อมูลเดิม
- **ต้นไม้ (Tree view)** มุมมองที่แสดงข้อมูลเป็นแถวซ้อนกันที่เปิดและปิดได้ เหมาะกับข้อมูลขนาดใหญ่
- **JSONPath** ภาษาสำหรับระบุตำแหน่งข้อมูลใน JSON เริ่มด้วย `$` เป็นรากของข้อมูล เช่น `$.orders[0].id` หมายถึง `id` ของรายการแรกใน `orders` เครื่องมือรองรับ `.ชื่อ`, `['ชื่อ']`, `[n]`, `[*]`, `[a:b]` และ `..` สำหรับค้นทุกระดับ
- **CSV** ตารางที่คั่นคอลัมน์ด้วยจุลภาค เปิดใน Excel หรือ Google Sheets ได้ ข้อมูลที่ซ้อนกันจะกระจายเป็นคอลัมน์ เช่น `address.city` หรือ `tags[0]`
- **YAML** รูปแบบข้อมูลที่ใช้การเยื้องแทนวงเล็บ นิยมในไฟล์ตั้งค่า
- **XML** รูปแบบข้อมูลแบบแท็ก รายการในอาร์เรย์จะถูกห่อด้วยแท็ก `item`
- **TypeScript interface** โครงสร้างชนิดข้อมูลที่สร้างจากตัวอย่าง JSON ฟิลด์ที่ไม่ปรากฏในทุกรายการจะมี `?` กำกับ
- **สตริง JSON (escape)** แปลง JSON ทั้งก้อนให้เป็นสตริงเดียว พร้อมใช้ฝังในโค้ดหรือส่งเป็นค่าใน JSON อีกชั้น
- **ถอด escape ของสตริง** ปุ่มที่ปรากฏเมื่อข้อมูลเป็นสตริงทั้งก้อน ใช้แกะ JSON ที่ถูกห่อซ้อนกลับมาเป็นข้อความต้นฉบับ
- **ประมวลผลในเครื่อง** การทำงานทั้งหมดเกิดในเบราว์เซอร์ของคุณ ข้อมูลไม่ถูกส่งไปยังเซิร์ฟเวอร์

## ข้อผิดพลาด JSON ที่พบบ่อยและวิธีแก้

| ข้อความจากโปรแกรมที่พบบ่อย | สาเหตุ | วิธีแก้ |
| --- | --- | --- |
| `Unexpected token } in JSON` | มีจุลภาคเกินท้ายรายการสุดท้าย | ลบจุลภาคตัวสุดท้ายออก หรือกด **แก้ไขให้** |
| `Expected property name or '}'` | คีย์ไม่มีเครื่องหมายคำพูดหรือใช้เครื่องหมายคำพูดเดี่ยว | ใส่เครื่องหมายคำพูดคู่รอบคีย์ |
| `Unexpected token ' in JSON` | ใช้เครื่องหมายคำพูดเดี่ยวรอบข้อความ | เปลี่ยนเป็นเครื่องหมายคำพูดคู่ |
| `Expected ',' or '}' after property value` | ลืมเครื่องหมายจุลภาคระหว่างรายการ | เติมจุลภาคท้ายรายการก่อนหน้า |
| `Unexpected token T in JSON` | ใช้ `True`, `False` หรือ `None` แบบ Python | เปลี่ยนเป็น `true`, `false`, `null` |
| `Unexpected end of JSON input` | ข้อมูลถูกตัดหรือขาดวงเล็บปิด | เติมวงเล็บปิดที่ขาด หรือคัดลอกข้อมูลมาใหม่ให้ครบ |
| `Bad control character in string literal` | มีการขึ้นบรรทัดใหม่หรือแท็บจริงภายในสตริง | เขียนเป็น `\n` หรือ `\t` |
| `Bad escaped character` | พาธ Windows เช่น `C:\Users` มี `\` เกิน | เขียนเป็น `C:\\Users` |
| `Unexpected non-whitespace character after JSON` | มีข้อมูลต่อท้าย เช่น JSON Lines หรือข้อความอื่น | รวมเป็นอาร์เรย์เดียว หรือลบส่วนที่เกิน |

## คำถามที่พบบ่อย

**ข้อมูลที่วางหรือไฟล์ที่เปิดถูกอัปโหลดไปที่ไหนไหม?**
ไม่ การตรวจสอบ จัดรูปแบบ และแปลงทั้งหมดทำในเบราว์เซอร์ของคุณ ข้อมูลไม่ถูกส่งไปที่เซิร์ฟเวอร์ เครื่องมือจดจำเฉพาะตัวเลือกการแสดงผล เช่น การเยื้อง และมุมมองที่เลือกไว้ในเบราว์เซอร์นี้เท่านั้น

**ทำไมบางข้อผิดพลาดจึงไม่ถูกแก้ให้อัตโนมัติ?**
เพราะแก้ได้หลายแบบและให้ผลต่างกัน เช่น `{"a": }` ไม่มีค่า หรือ `{"a": hello}` ที่ไม่รู้ว่า `hello` ควรเป็นข้อความหรือไม่ การเดาอาจได้ JSON ที่ถูกต้องแต่ความหมายเปลี่ยนไป เครื่องมือจึงรายงานจุดเหล่านี้และให้คุณตัดสินใจเอง

**ตัวเลขยาว ๆ จะเพี้ยนหรือไม่?**
ไม่ เครื่องมือไม่เขียนตัวเลขใหม่ ID 20 หลักจึงยังครบทุกหลัก และ `1.50` จะไม่ถูกย่อเป็น `1.5` ต่างจากเครื่องมือที่ใช้ตัวอ่าน JSON ของเบราว์เซอร์ซึ่งอาจปัดเศษตัวเลขที่ใหญ่เกินไป

**JSON ต่างจากออบเจ็กต์ใน JavaScript อย่างไร?**
JSON เข้มงวดกว่า คีย์และสตริงต้องใช้เครื่องหมายคำพูดคู่ ห้ามมีคอมเมนต์ ห้ามมีจุลภาคเกิน และไม่มีค่า `undefined` หรือ `NaN` เครื่องมือนี้แปลงรูปแบบแบบ JavaScript และ Python ให้เป็น JSON ที่ถูกต้องได้

**ใช้กับไฟล์ขนาดใหญ่ได้แค่ไหน?**
เปิดไฟล์ได้ไม่เกิน 10 MB มุมมองต้นไม้โหลดทีละ 200 แถวเพื่อไม่ให้หน้าค้าง และถ้าข้อมูลซ้อนลึกเกินกว่าจะแสดงผลได้ เครื่องมือจะแจ้งให้ทราบ