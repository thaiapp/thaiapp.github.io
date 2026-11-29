---
title: จัดรูปแบบ JSON ออนไลน์ ฟรี
h1: จัดรูปแบบ JSON
description: จัดรูปแบบ JSON ออนไลน์ฟรี ตรวจสอบและแก้ JSON ที่ผิดอัตโนมัติ ย่อ เรียงคีย์ ดูแบบต้นไม้ แปลงเป็น CSV, YAML, XML ประมวลผลในเบราว์เซอร์ ข้อมูลไม่ถูกส่งออก
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-11-29T09:00:00+07:00'
weight: 174
tool: true
topic: dev
appCategory: DeveloperApplication
keywords:
- จัดรูปแบบ JSON
- จัดรูปแบบ JSON ออนไลน์
- เครื่องมือนักพัฒนา
---

<style>
.jf{--jf-b:rgba(127,127,127,.4);--jf-bg:rgba(127,127,127,.08);--jf-ok:#15803d;--jf-bad:#b91c1c;--jf-k:#1d4ed8;--jf-s:#047857;--jf-n:#b45309;--jf-bo:#7c3aed;--jf-z:#6b7280;margin:16px 0;font-size:15px;line-height:1.5}
.jf.jf-dark{--jf-ok:#4ade80;--jf-bad:#f87171;--jf-k:#93c5fd;--jf-s:#6ee7b7;--jf-n:#fbbf24;--jf-bo:#c4b5fd;--jf-z:#9ca3af}
.jf *{box-sizing:border-box}
.jf [hidden]{display:none!important}
.jf-grid{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:12px}
@media (max-width:820px){.jf-grid{grid-template-columns:minmax(0,1fr)}.jf textarea,.jf input,.jf select{font-size:16px!important}}
.jf-pane{border:1px solid var(--jf-b);border-radius:10px;padding:10px;background:var(--jf-bg);min-width:0}
.jf-bar{display:flex;flex-wrap:wrap;gap:6px;align-items:center;margin-bottom:8px}
.jf-bar label{display:inline-flex;gap:4px;align-items:center;font-size:14px}
.jf button,.jf select,.jf input[type=text]{font:inherit;font-size:14px;padding:5px 10px;border:1px solid var(--jf-b);border-radius:6px;background:transparent;color:inherit;min-height:34px}
.jf button{cursor:pointer}
.jf button:hover:not([disabled]){background:rgba(127,127,127,.18)}
.jf button:focus-visible,.jf select:focus-visible,.jf input:focus-visible,.jf textarea:focus-visible,.jf-out:focus-visible{outline:2px solid #3b82f6;outline-offset:1px}
.jf button[disabled]{opacity:.45;cursor:not-allowed}
.jf .jf-primary{background:#2563eb;border-color:#2563eb;color:#fff}
.jf .jf-primary:hover:not([disabled]){background:#1d4ed8}
.jf .jf-tab[aria-selected=true]{background:rgba(59,130,246,.22);border-color:#3b82f6;font-weight:600}
.jf textarea{width:100%;height:420px;resize:vertical;font:13px/1.5 ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;padding:8px;border:1px solid var(--jf-b);border-radius:6px;background:transparent;color:inherit;tab-size:2}
.jf textarea.jf-drag{outline:2px dashed #3b82f6}
.jf textarea.jf-sc{height:110px}
.jf input[type=text]{flex:1 1 180px;min-width:0}
.jf-out{margin:0;min-height:200px;max-height:420px;overflow:auto;padding:8px;border:1px solid var(--jf-b);border-radius:6px;font:13px/1.5 ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;white-space:pre;background:transparent;color:inherit}
.jf-out.jf-ph{opacity:.65;white-space:normal;font-family:inherit}
.jf-meta{margin-top:6px;font-size:13px;opacity:.8}
.jf-status{font-weight:600;margin-bottom:6px}
.jf-st-ok{color:var(--jf-ok)}
.jf-st-bad{color:var(--jf-bad)}
.jf-err,.jf-fix{border:1px solid var(--jf-b);border-left:4px solid var(--jf-bad);border-radius:6px;padding:8px;margin-bottom:8px;font-size:14px;word-break:break-word}
.jf-fix{border-left-color:#2563eb}
.jf-fix ul{margin:4px 0 8px 20px;padding:0}
.jf-snip{margin:6px 0;padding:6px;overflow:auto;font:12px/1.4 ui-monospace,Menlo,Consolas,monospace;border:1px solid var(--jf-b);border-radius:4px;background:transparent;color:inherit;white-space:pre}
.jf-toast{min-height:22px;font-size:13px;margin-top:6px}
.jf-tk{color:var(--jf-k)}.jf-ts{color:var(--jf-s)}.jf-tn{color:var(--jf-n)}.jf-tb{color:var(--jf-bo)}.jf-tz{color:var(--jf-z)}
.jf-dim{opacity:.6}
.jf-tree{max-height:420px;overflow:auto;border:1px solid var(--jf-b);border-radius:6px;padding:6px;min-height:200px}
.jf-row{display:flex;align-items:baseline;gap:4px;padding:1px 2px;cursor:pointer;font:13px/1.6 ui-monospace,Menlo,Consolas,monospace;border-radius:4px;word-break:break-all}
.jf-row:hover{background:rgba(127,127,127,.15)}
.jf-row.jf-sel{background:rgba(59,130,246,.25)}
.jf-ch{margin-left:12px;border-left:1px dotted var(--jf-b);padding-left:8px}
.jf .jf-tg{min-height:0;width:20px;padding:0;border:0;line-height:1.4;flex:none}
.jf .jf-sp{display:inline-block;width:20px;flex:none}
.jf .jf-more{min-height:0;padding:2px 8px;margin:2px 0;font-size:13px}
.jf-path{font:13px ui-monospace,Menlo,Consolas,monospace;word-break:break-all}
.jf-note{font-size:13px;opacity:.8;margin:4px 0}
.jf-list{margin:6px 0 0 20px;padding:0;font-size:14px}
</style>

<div class="jf" id="jf-app">
<noscript>เครื่องมือนี้ต้องเปิดใช้งาน JavaScript ในเบราว์เซอร์</noscript>
<div class="jf-grid">
<section class="jf-pane" aria-label="อินพุต JSON">
<div class="jf-bar">
<strong>อินพุต</strong>
<button type="button" id="jf-open">เปิดไฟล์</button>
<input type="file" id="jf-file" accept=".json,.jsonl,.ndjson,.txt,application/json,text/plain" hidden>
<button type="button" id="jf-paste">วาง</button>
<button type="button" id="jf-undo" disabled>เลิกทำ</button>
<button type="button" id="jf-clear">ล้าง</button>
</div>
<div class="jf-bar">
<span class="jf-note">ลอง:</span>
<button type="button" data-sample="ok">ตัวอย่างปกติ</button>
<button type="button" data-sample="bad">JSON ที่ผิดพลาด</button>
<button type="button" data-sample="big">ตัวเลขยาว</button>
<button type="button" data-sample="jsonl">JSON Lines</button>
</div>
<div class="jf-bar">
<input type="text" id="jf-url" inputmode="url" autocomplete="off" placeholder="https://example.com/data.json" aria-label="URL ของไฟล์ JSON">
<button type="button" id="jf-load">โหลดจาก URL</button>
</div>
<textarea id="jf-in" spellcheck="false" autocomplete="off" autocapitalize="off" aria-label="ช่องใส่ข้อมูล JSON" placeholder="วาง JSON ที่นี่ หรือลากไฟล์ .json มาวาง (สูงสุด 10 MB)"></textarea>
<div class="jf-meta" id="jf-meta"></div>
</section>
<section class="jf-pane" aria-label="ผลลัพธ์">
<div class="jf-bar">
<label>รูปแบบ
<select id="jf-indent" aria-label="รูปแบบการเยื้อง">
<option value="2">เยื้อง 2 ช่องว่าง</option>
<option value="4">เยื้อง 4 ช่องว่าง</option>
<option value="tab">เยื้องด้วย Tab</option>
<option value="min">ย่อ (Minify)</option>
</select>
</label>
<label><input type="checkbox" id="jf-sort"> เรียงคีย์ A–Z</label>
</div>
<div id="jf-status" class="jf-status" role="status" aria-live="polite"></div>
<div id="jf-msg"></div>
<div class="jf-bar" role="tablist" aria-label="มุมมองผลลัพธ์">
<button type="button" class="jf-tab" role="tab" data-view="text" aria-selected="true">ผลลัพธ์</button>
<button type="button" class="jf-tab" role="tab" data-view="tree" aria-selected="false">ต้นไม้</button>
<button type="button" class="jf-tab" role="tab" data-view="conv" aria-selected="false">แปลง</button>
<button type="button" class="jf-tab" role="tab" data-view="query" aria-selected="false">JSONPath</button>
<button type="button" class="jf-tab" role="tab" data-view="schema" aria-selected="false">สคีมา</button>
</div>
<div id="jf-p-text"><pre class="jf-out jf-ph" id="jf-out" tabindex="0" aria-label="ผลลัพธ์ JSON"></pre></div>
<div id="jf-p-tree" hidden>
<div class="jf-bar">
<button type="button" id="jf-expand">ขยายทั้งหมด</button>
<button type="button" id="jf-collapse">ยุบทั้งหมด</button>
</div>
<div class="jf-tree" id="jf-tree" role="tree" aria-label="มุมมองต้นไม้"></div>
<div class="jf-bar" style="margin-top:6px">
<span class="jf-note">Path:</span>
<code class="jf-path" id="jf-path">คลิกโหนดเพื่อดู JSONPath</code>
<button type="button" id="jf-path-copy" disabled>คัดลอก path</button>
</div>
</div>
<div id="jf-p-conv" hidden>
<div class="jf-bar">
<label>แปลงเป็น
<select id="jf-conv" aria-label="รูปแบบปลายทาง">
<option value="csv">CSV</option>
<option value="yaml">YAML</option>
<option value="xml">XML</option>
<option value="ts">TypeScript interface</option>
</select>
</label>
</div>
<pre class="jf-out" id="jf-conv-out" tabindex="0" aria-label="ผลลัพธ์การแปลง"></pre>
</div>
<div id="jf-p-query" hidden>
<div class="jf-bar">
<input type="text" id="jf-q" autocomplete="off" spellcheck="false" placeholder="$.orders[*].id" aria-label="นิพจน์ JSONPath">
</div>
<div class="jf-note" id="jf-q-info"></div>
<pre class="jf-out" id="jf-q-out" tabindex="0" aria-label="ผลลัพธ์ JSONPath"></pre>
</div>
<div id="jf-p-schema" hidden>
<textarea id="jf-sc" class="jf-sc" spellcheck="false" autocomplete="off" aria-label="JSON Schema" placeholder='วาง JSON Schema เช่น {"type":"object","required":["id"]}'></textarea>
<div class="jf-out jf-ph" id="jf-sc-out" style="white-space:normal;margin-top:6px"></div>
</div>
<div class="jf-bar" style="margin-top:8px">
<button type="button" id="jf-copy" class="jf-primary" disabled>คัดลอก</button>
<button type="button" id="jf-dl" disabled>ดาวน์โหลด</button>
<button type="button" id="jf-apply" disabled>ใช้ผลลัพธ์เป็นอินพุต</button>
</div>
<div class="jf-toast" id="jf-toast" role="status" aria-live="polite"></div>
</section>
</div>
</div>

<script>
(function () {
'use strict';
/*PURE-START*/
var BIG_DEPTH = 1000;
var IDENT = /^[A-Za-z_$][\w$]*$/;

function lineCol(src, p) {
  var line = 1, last = -1, k = -1;
  while ((k = src.indexOf('\n', k + 1)) !== -1 && k < p) { line++; last = k; }
  return { line: line, col: p - last, index: p };
}

function parseJSON(src, lenient) {
  var i = 0, n = src.length, fixes = [];
  var NUM = /-?(?:0|[1-9]\d*)(?:\.\d+)?(?:[eE][+-]?\d+)?/y;
  var WORD = /[A-Za-z_$][\w$]*/y;
  var KEYW = /[A-Za-z0-9_$][\w$\-]*/y;
  if (src.charCodeAt(0) === 0xFEFF) i = 1;
  function fail(msg, p) { var e = new Error(msg); e.index = p === undefined ? i : p; e.jf = true; throw e; }
  function fix(msg, p) { fixes.push({ msg: msg, index: p === undefined ? i : p }); }
  function ws() {
    var c, d, e;
    for (;;) {
      c = src.charCodeAt(i);
      if (c === 32 || c === 9 || c === 10 || c === 13) { i++; continue; }
      if (c === 47) {
        d = src.charCodeAt(i + 1);
        if (d === 47) {
          if (!lenient) fail('JSON มาตรฐานไม่รองรับคอมเมนต์ //');
          fix('ลบคอมเมนต์ //');
          while (i < n && src.charCodeAt(i) !== 10) i++;
          continue;
        }
        if (d === 42) {
          if (!lenient) fail('JSON มาตรฐานไม่รองรับคอมเมนต์ /* */');
          e = src.indexOf('*/', i + 2);
          if (e < 0) fail('คอมเมนต์ /* ไม่มี */ ปิด');
          fix('ลบคอมเมนต์ /* */');
          i = e + 2; continue;
        }
      }
      return;
    }
  }
  function str() {
    var q = src.charAt(i), start = i, close = q, out = '', j, c, d, h;
    if (q === '\u201C') close = '\u201D'; else if (q === '\u2018') close = '\u2019';
    if (q !== '"') fix('แปลงเครื่องหมายคำพูดเป็น "', start);
    i++;
    for (;;) {
      j = i;
      while (i < n) { c = src.charCodeAt(i); if (c < 32 || c === 92 || src.charAt(i) === close) break; i++; }
      if (i > j) out += src.slice(j, i);
      if (i >= n) fail('สตริงไม่มีเครื่องหมายคำพูดปิด', start);
      if (src.charAt(i) === close) { i++; return out; }
      c = src.charCodeAt(i);
      if (c === 92) {
        d = src.charAt(i + 1);
        if (d === '"') out += '"'; else if (d === '\\') out += '\\'; else if (d === '/') out += '/';
        else if (d === 'b') out += '\b'; else if (d === 'f') out += '\f'; else if (d === 'n') out += '\n';
        else if (d === 'r') out += '\r'; else if (d === 't') out += '\t';
        else if (d === 'u') {
          h = src.substr(i + 2, 4);
          if (!/^[0-9a-fA-F]{4}$/.test(h)) fail('รูปแบบ \\u ต้องตามด้วยเลขฐาน 16 จำนวน 4 หลัก');
          out += String.fromCharCode(parseInt(h, 16)); i += 6; continue;
        }
        else if (lenient && d === "'") { out += "'"; fix("แก้ \\' ให้เป็น '"); }
        else fail('escape \\' + d + ' ไม่ถูกต้อง');
        i += 2; continue;
      }
      if (!lenient) fail('สตริงมีอักขระควบคุม (เช่น ขึ้นบรรทัดใหม่) ที่ต้องเขียนเป็น \\n หรือ \\t');
      fix('escape อักขระควบคุมในสตริง'); out += src.charAt(i); i++;
    }
  }
  function num() {
    var m, end, nx;
    NUM.lastIndex = i; m = NUM.exec(src);
    if (!m) fail('ตัวเลขไม่ถูกต้อง');
    end = i + m[0].length; nx = src.charAt(end);
    if (/[0-9A-Za-z_.+\-]/.test(nx)) {
      if (nx >= '0' && nx <= '9' && m[0].replace('-', '') === '0') fail('ตัวเลขห้ามขึ้นต้นด้วย 0 (เช่น 01)');
      fail('ตัวเลขไม่ถูกต้อง');
    }
    i = end; return { t: 'n', raw: m[0] };
  }
  function lit() {
    var r, w, s = i, ch;
    WORD.lastIndex = i; r = WORD.exec(src);
    if (!r) {
      ch = src.charAt(i);
      fail('พบอักขระที่ไม่คาดคิด "' + ch + '"' + (ch === '<' ? ' (ดูเหมือนเป็น HTML ไม่ใช่ JSON)' : ''));
    }
    w = r[0];
    if (w === 'true') { i += 4; return { t: 'b', v: true }; }
    if (w === 'false') { i += 5; return { t: 'b', v: false }; }
    if (w === 'null') { i += 4; return { t: 'z' }; }
    if (lenient) {
      if (w === 'True' || w === 'False') { i += w.length; fix('แปลง ' + w + ' เป็นตัวพิมพ์เล็ก', s); return { t: 'b', v: w === 'True' }; }
      if (w === 'None' || w === 'undefined' || w === 'NaN' || w === 'Infinity') { i += w.length; fix('แปลง ' + w + ' เป็น null', s); return { t: 'z' }; }
    }
    fail('พบคำที่ไม่ใช่ค่า JSON: "' + w + '"');
  }
  function value(d) {
    var c;
    if (d > BIG_DEPTH) fail('โครงสร้างซ้อนลึกเกิน ' + BIG_DEPTH + ' ระดับ');
    ws();
    if (i >= n) fail('ข้อมูลจบก่อนครบ (ขาดค่า หรือขาดวงเล็บปิด)');
    c = src.charAt(i);
    if (c === '{') return obj(d);
    if (c === '[') return arr(d);
    if (c === '"' || (lenient && (c === "'" || c === '\u201C' || c === '\u2018'))) return { t: 's', v: str() };
    if (c === '-') {
      if (/[0-9]/.test(src.charAt(i + 1))) return num();
      if (lenient && src.substr(i, 9) === '-Infinity') { fix('แปลง -Infinity เป็น null'); i += 9; return { t: 'z' }; }
      fail('ตัวเลขไม่ถูกต้อง');
    }
    if (c >= '0' && c <= '9') return num();
    return lit();
  }
  function key() {
    var c = src.charAt(i), m;
    if (c === '"' || (lenient && (c === "'" || c === '\u201C' || c === '\u2018'))) return str();
    if (lenient) {
      KEYW.lastIndex = i; m = KEYW.exec(src);
      if (m) { fix('ใส่เครื่องหมายคำพูดให้ key "' + m[0] + '"'); i += m[0].length; return m[0]; }
    }
    fail('คาดว่าจะเป็นชื่อ key ในเครื่องหมายคำพูด แต่พบ "' + c + '"');
  }
  function obj(d) {
    var start = i, items = [], k, v, c;
    i++; ws();
    if (src.charAt(i) === '}') { i++; return { t: 'o', k: items }; }
    for (;;) {
      ws();
      if (i >= n) fail('ออบเจกต์ไม่มี } ปิด', start);
      if (src.charAt(i) === '}') {
        if (!lenient) fail('มี comma เกินก่อน } (trailing comma)');
        fix('ลบ comma ท้ายสุด'); i++; return { t: 'o', k: items };
      }
      k = key(); ws();
      if (src.charAt(i) !== ':') fail('ขาดเครื่องหมาย : หลังชื่อ key "' + k + '"');
      i++; v = value(d + 1); items.push([k, v]); ws();
      c = src.charAt(i);
      if (c === ',') { i++; continue; }
      if (c === '}') { i++; return { t: 'o', k: items }; }
      if (i >= n) fail('ออบเจกต์ไม่มี } ปิด', start);
      if (lenient && (c === '"' || c === "'" || /[A-Za-z_$]/.test(c))) { fix('เติม comma ที่ขาดหาย'); continue; }
      fail('ขาด comma หรือ } หลังค่า แต่พบ "' + c + '"');
    }
  }
  function arr(d) {
    var start = i, items = [], c;
    i++; ws();
    if (src.charAt(i) === ']') { i++; return { t: 'a', v: items }; }
    for (;;) {
      ws();
      if (i >= n) fail('อาร์เรย์ไม่มี ] ปิด', start);
      if (src.charAt(i) === ']') {
        if (!lenient) fail('มี comma เกินก่อน ] (trailing comma)');
        fix('ลบ comma ท้ายสุด'); i++; return { t: 'a', v: items };
      }
      items.push(value(d + 1)); ws();
      c = src.charAt(i);
      if (c === ',') { i++; continue; }
      if (c === ']') { i++; return { t: 'a', v: items }; }
      if (i >= n) fail('อาร์เรย์ไม่มี ] ปิด', start);
      fail('ขาด comma หรือ ] หลังค่า แต่พบ "' + c + '"');
    }
  }
  var root = value(0);
  ws();
  if (i < n) fail('พบข้อมูลต่อท้ายหลัง JSON ที่สมบูรณ์แล้ว (อาจมีหลายค่าในไฟล์เดียว)');
  return { ast: root, fixes: fixes };
}

function tryJsonl(src) {
  var lines = src.split(/\r?\n/), items = [], k;
  for (k = 0; k < lines.length; k++) {
    if (!lines[k].trim()) continue;
    try { items.push(parseJSON(lines[k], false).ast); } catch (e) { return null; }
  }
  if (items.length < 2) return null;
  return { ast: { t: 'a', v: items }, fixes: [{ msg: 'แปลง JSON Lines (หนึ่งค่าต่อบรรทัด) เป็นอาร์เรย์', index: 0 }] };
}

function analyze(src) {
  var r, out, r2, jl;
  if (!src.trim()) return { empty: true };
  try {
    r = parseJSON(src, false);
    return { ok: true, ast: r.ast };
  } catch (e1) {
    if (!e1 || !e1.jf) {
      if (e1 instanceof RangeError) return { error: { msg: 'โครงสร้างซ้อนลึกเกินกว่าที่เบราว์เซอร์ประมวลผลได้', index: 0 } };
      throw e1;
    }
    out = { error: { msg: e1.message, index: e1.index } };
    try { r2 = parseJSON(src, true); out.repair = { ast: r2.ast, fixes: r2.fixes }; }
    catch (e2) { jl = tryJsonl(src); if (jl) out.repair = jl; }
    return out;
  }
}

function rep(p, n) { return p.repeat(n); }
function sortKeys(ks) { return ks.slice().sort(function (a, b) { return a[0] < b[0] ? -1 : a[0] > b[0] ? 1 : 0; }); }

function ser(node, ind, sort) {
  function s(nd, lvl) {
    var parts, inner, outer, ks;
    if (nd.t === 's') return JSON.stringify(nd.v);
    if (nd.t === 'n') return nd.raw;
    if (nd.t === 'b') return nd.v ? 'true' : 'false';
    if (nd.t === 'z') return 'null';
    if (nd.t === 'a') {
      if (!nd.v.length) return '[]';
      parts = nd.v.map(function (x) { return s(x, lvl + 1); });
      if (ind === null) return '[' + parts.join(',') + ']';
      inner = rep(ind, lvl + 1); outer = rep(ind, lvl);
      return '[\n' + inner + parts.join(',\n' + inner) + '\n' + outer + ']';
    }
    ks = sort ? sortKeys(nd.k) : nd.k;
    if (!ks.length) return '{}';
    parts = ks.map(function (p) { return JSON.stringify(p[0]) + (ind === null ? ':' : ': ') + s(p[1], lvl + 1); });
    if (ind === null) return '{' + parts.join(',') + '}';
    inner = rep(ind, lvl + 1); outer = rep(ind, lvl);
    return '{\n' + inner + parts.join(',\n' + inner) + '\n' + outer + '}';
  }
  return s(node, 0);
}

function stats(node) {
  var o = { nodes: 0, keys: 0, depth: 0 };
  (function w(nd, d) {
    o.nodes++; if (d > o.depth) o.depth = d;
    if (nd.t === 'a') nd.v.forEach(function (x) { w(x, d + 1); });
    else if (nd.t === 'o') { o.keys += nd.k.length; nd.k.forEach(function (p) { w(p[1], d + 1); }); }
  })(node, 1);
  return o;
}

function pathKey(p, k) { return IDENT.test(k) ? p + '.' + k : p + "['" + k.replace(/\\/g, '\\\\').replace(/'/g, "\\'") + "']"; }
function pathIdx(p, i) { return p + '[' + i + ']'; }

function toJS(nd) {
  var o;
  if (nd.t === 's') return nd.v;
  if (nd.t === 'n') return Number(nd.raw);
  if (nd.t === 'b') return nd.v;
  if (nd.t === 'z') return null;
  if (nd.t === 'a') return nd.v.map(toJS);
  o = {};
  nd.k.forEach(function (p) { Object.defineProperty(o, p[0], { value: toJS(p[1]), enumerable: true, writable: true, configurable: true }); });
  return o;
}

/* ---------- แปลงรูปแบบ ---------- */
function cellText(nd) { return nd.t === 's' ? nd.v : nd.t === 'n' ? nd.raw : nd.t === 'b' ? (nd.v ? 'true' : 'false') : nd.t === 'z' ? '' : nd.t === 'a' ? '[]' : '{}'; }
function csvEsc(s) { return /[",\r\n]|^\s|\s$/.test(s) ? '"' + s.replace(/"/g, '""') + '"' : s; }
function flat(nd, prefix, out) {
  if (nd.t === 'o' && nd.k.length) nd.k.forEach(function (p) { flat(p[1], prefix ? prefix + '.' + p[0] : p[0], out); });
  else if (nd.t === 'a' && nd.v.length) nd.v.forEach(function (x, i) { flat(x, prefix + '[' + i + ']', out); });
  else out.push([prefix, nd]);
  return out;
}
function toCSV(ast) {
  var rows = ast.t === 'a' ? ast.v : [ast], heads = [], seen = Object.create(null), lines, data;
  data = rows.map(function (r) {
    var m = Object.create(null);
    flat(r, '', []).forEach(function (c) {
      var h = c[0] === '' ? 'value' : c[0];
      if (!(h in seen)) { seen[h] = 1; heads.push(h); }
      m[h] = cellText(c[1]);
    });
    return m;
  });
  lines = [heads.map(csvEsc).join(',')];
  data.forEach(function (m) { lines.push(heads.map(function (h) { return h in m ? csvEsc(m[h]) : ''; }).join(',')); });
  return lines.join('\n');
}

function ys(nd) {
  var s;
  if (nd.t === 's') {
    s = nd.v;
    return (s === '' || /^\s|\s$|^[-?:,\[\]{}#&*!|>'"%@`]|: | #|[\n\r\t]/.test(s) || /^(true|false|null|yes|no|on|off|y|n|~)$/i.test(s) || /^[-+]?(\d|\.\d)/.test(s)) ? JSON.stringify(s) : s;
  }
  if (nd.t === 'n') return nd.raw;
  if (nd.t === 'b') return nd.v ? 'true' : 'false';
  if (nd.t === 'z') return 'null';
  return nd.t === 'a' ? '[]' : '{}';
}
function yk(k) { return /^[A-Za-z_][\w.\-]*$/.test(k) && !/^(true|false|null|yes|no|on|off|y|n)$/i.test(k) ? k : JSON.stringify(k); }
function yIsC(nd) { return (nd.t === 'o' && nd.k.length > 0) || (nd.t === 'a' && nd.v.length > 0); }
function yaml(nd) {
  var L = [], j, sub;
  if (nd.t === 'o' && nd.k.length) {
    nd.k.forEach(function (p) {
      if (yIsC(p[1])) { L.push(yk(p[0]) + ':'); yaml(p[1]).forEach(function (l) { L.push('  ' + l); }); }
      else L.push(yk(p[0]) + ': ' + ys(p[1]));
    });
    return L;
  }
  if (nd.t === 'a' && nd.v.length) {
    nd.v.forEach(function (v) {
      if (yIsC(v)) { sub = yaml(v); L.push('- ' + sub[0]); for (j = 1; j < sub.length; j++) L.push('  ' + sub[j]); }
      else L.push('- ' + ys(v));
    });
    return L;
  }
  return [ys(nd)];
}
function toYAML(ast) { return yaml(ast).join('\n'); }

function xmlName(k) { var n = String(k).replace(/[^A-Za-z0-9_.\-]/g, '_'); return /^[A-Za-z_]/.test(n) ? n : '_' + n; }
function xmlEsc(s) { return s.replace(/[\x00-\x08\x0B\x0C\x0E-\x1F]/g, '').replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;'); }
function xmlEl(nd, name, ind, L) {
  var t;
  if (nd.t === 'a') {
    if (!nd.v.length) { L.push(ind + '<' + name + '/>'); return; }
    nd.v.forEach(function (x) { xmlEl(x, name, ind, L); }); return;
  }
  if (nd.t === 'o') {
    if (!nd.k.length) { L.push(ind + '<' + name + '/>'); return; }
    L.push(ind + '<' + name + '>');
    nd.k.forEach(function (p) { xmlEl(p[1], xmlName(p[0]), ind + '  ', L); });
    L.push(ind + '</' + name + '>'); return;
  }
  if (nd.t === 'z') { L.push(ind + '<' + name + '/>'); return; }
  t = nd.t === 's' ? nd.v : nd.t === 'n' ? nd.raw : (nd.v ? 'true' : 'false');
  L.push(ind + '<' + name + '>' + xmlEsc(t) + '</' + name + '>');
}
function toXML(ast) {
  var L = ['<?xml version="1.0" encoding="UTF-8"?>'];
  if (ast.t === 'a') { L.push('<root>'); ast.v.forEach(function (x) { xmlEl(x, 'item', '  ', L); }); L.push('</root>'); }
  else xmlEl(ast, 'root', '', L);
  return L.join('\n');
}

function tsOf(nodes, ind) {
  var p = tsParts(nodes, ind);
  return p.length ? p.join(' | ') : 'unknown';
}
function tsParts(nodes, ind) {
  var objs = [], arrs = [], prim = [], parts, keys, map, pad, items, ip;
  nodes.forEach(function (nd) {
    var t;
    if (nd.t === 'o') objs.push(nd);
    else if (nd.t === 'a') arrs.push(nd);
    else { t = { s: 'string', n: 'number', b: 'boolean', z: 'null' }[nd.t]; if (prim.indexOf(t) < 0) prim.push(t); }
  });
  parts = prim.slice();
  if (objs.length) {
    keys = []; map = Object.create(null);
    objs.forEach(function (o) {
      o.k.forEach(function (p) {
        if (!map[p[0]]) { map[p[0]] = { nodes: [], count: 0 }; keys.push(p[0]); }
        map[p[0]].nodes.push(p[1]); map[p[0]].count++;
      });
    });
    if (!keys.length) parts.push('Record<string, unknown>');
    else {
      pad = ind + '  ';
      parts.push('{\n' + keys.map(function (k) {
        return pad + (IDENT.test(k) ? k : JSON.stringify(k)) + (map[k].count < objs.length ? '?' : '') + ': ' + tsOf(map[k].nodes, pad) + ';';
      }).join('\n') + '\n' + ind + '}');
    }
  }
  if (arrs.length) {
    items = []; arrs.forEach(function (a) { items = items.concat(a.v); });
    ip = items.length ? tsParts(items, ind) : [];
    if (!ip.length) parts.push('unknown[]');
    else parts.push(ip.length > 1 ? '(' + ip.join(' | ') + ')[]' : ip[0] + '[]');
  }
  return parts;
}
function toTS(ast) {
  var t = tsOf([ast], '');
  return (ast.t === 'o' && ast.k.length) ? 'export interface Root ' + t : 'export type Root = ' + t + ';';
}

/* ---------- JSONPath (ชุดย่อย) ---------- */
function closeBracket(q, i) {
  var d = 0, quote = null, k, c;
  for (k = i; k < q.length; k++) {
    c = q.charAt(k);
    if (quote) { if (c === '\\') k++; else if (c === quote) quote = null; continue; }
    if (c === "'" || c === '"') { quote = c; continue; }
    if (c === '[') d++;
    else if (c === ']') { d--; if (d === 0) return k; }
  }
  return -1;
}
function prim(nd) { return nd.t === 's' ? nd.v : nd.t === 'n' ? Number(nd.raw) : nd.t === 'b' ? nd.v : nd.t === 'z' ? null : undefined; }
function parseLit(s) {
  var m;
  if (/^-?\d+(\.\d+)?([eE][+-]?\d+)?$/.test(s)) return Number(s);
  if (s === 'true') return true;
  if (s === 'false') return false;
  if (s === 'null') return null;
  m = /^(['"])(.*)\1$/.exec(s);
  if (m) return m[2];
  throw new Error('ค่าที่ใช้เปรียบเทียบไม่ถูกต้อง: ' + s);
}
function cmpParse(s) {
  var m, keys = [], op, lit;
  s = s.trim();
  m = /^@((?:\.[A-Za-z0-9_$\u0E00-\u0E7F-]+|\['[^']*'\])*)\s*(?:(==|!=|<=|>=|<|>)\s*(.+))?$/.exec(s);
  if (!m) throw new Error('ไม่รองรับเงื่อนไข filter: ' + s);
  m[1].replace(/\.([A-Za-z0-9_$\u0E00-\u0E7F-]+)|\['([^']*)'\]/g, function (_, a, b) { keys.push(a !== undefined ? a : b); return ''; });
  op = m[2];
  if (op) lit = parseLit(m[3].trim());
  return function (nd) {
    var cur = nd, k, j, found, v;
    for (k = 0; k < keys.length; k++) {
      if (!cur || cur.t !== 'o') return false;
      found = null;
      for (j = 0; j < cur.k.length; j++) { if (cur.k[j][0] === keys[k]) { found = cur.k[j][1]; break; } }
      if (!found) return false;
      cur = found;
    }
    if (!op) return true;
    v = prim(cur);
    if (v === undefined) return false;
    if (op === '==') return v === lit;
    if (op === '!=') return v !== lit;
    if (typeof v !== typeof lit || v === null) return false;
    if (op === '<') return v < lit;
    if (op === '<=') return v <= lit;
    if (op === '>') return v > lit;
    return v >= lit;
  };
}
function jpFilter(inner) {
  var body = inner.replace(/^\?\s*/, '').trim(), ors;
  if (body.charAt(0) === '(' && body.charAt(body.length - 1) === ')') body = body.slice(1, -1).trim();
  ors = body.split('||').map(function (o) { return o.split('&&').map(cmpParse); });
  return function (nd) { return ors.some(function (ands) { return ands.every(function (f) { return f(nd); }); }); };
}
function jpParse(q) {
  var i = 1, n, steps = [], c, end, inner, m;
  var NAME = /[A-Za-z0-9_$\u0E00-\u0E7F-]+/y;
  q = q.trim(); n = q.length;
  if (q.charAt(0) !== '$') throw new Error('ต้องขึ้นต้นด้วย $');
  function name() {
    var r;
    NAME.lastIndex = i; r = NAME.exec(q);
    if (!r) throw new Error('ไวยากรณ์ไม่ถูกต้องที่ตำแหน่ง ' + (i + 1));
    i += r[0].length; return r[0];
  }
  while (i < n) {
    c = q.charAt(i);
    if (c === '.') {
      if (q.charAt(i + 1) === '.') {
        steps.push({ rec: true }); i += 2;
        if (q.charAt(i) === '[') continue;
        if (q.charAt(i) === '*') { steps.push({ sel: '*' }); i++; } else steps.push({ sel: name() });
      } else {
        i++;
        if (q.charAt(i) === '*') { steps.push({ sel: '*' }); i++; } else steps.push({ sel: name() });
      }
    } else if (c === '[') {
      end = closeBracket(q, i);
      if (end < 0) throw new Error('ขาดเครื่องหมาย ]');
      inner = q.slice(i + 1, end).trim(); i = end + 1;
      if (inner === '*') steps.push({ sel: '*' });
      else if (/^-?\d+$/.test(inner)) steps.push({ idx: parseInt(inner, 10) });
      else if ((m = /^(-?\d*):(-?\d*)$/.exec(inner))) steps.push({ slice: [m[1], m[2]] });
      else if (inner.charAt(0) === '?') steps.push({ filter: jpFilter(inner) });
      else if (/^(['"]).*\1$/.test(inner)) steps.push({ sel: inner.slice(1, -1).replace(/\\(['"\\])/g, '$1') });
      else throw new Error('ไม่รู้จักนิพจน์ใน [ ]: ' + inner);
    } else throw new Error('ไวยากรณ์ไม่ถูกต้องที่ตำแหน่ง ' + (i + 1));
  }
  return steps;
}
function children(nd, p) {
  var r = [];
  if (nd.t === 'a') nd.v.forEach(function (x, i) { r.push([x, pathIdx(p, i)]); });
  else if (nd.t === 'o') nd.k.forEach(function (kv) { r.push([kv[1], pathKey(p, kv[0])]); });
  return r;
}
function descend(nd, p, out) {
  out.push([nd, p]);
  children(nd, p).forEach(function (c) { descend(c[0], c[1], out); });
}
function jpRun(root, steps) {
  var cur = [[root, '$']];
  steps.forEach(function (st) {
    var next = [];
    cur.forEach(function (it) {
      var nd = it[0], p = it[1], ix, len, s, e;
      if (st.rec) { descend(nd, p, next); return; }
      if (st.sel !== undefined) {
        if (st.sel === '*') children(nd, p).forEach(function (c) { next.push(c); });
        else if (nd.t === 'o') nd.k.forEach(function (kv) { if (kv[0] === st.sel) next.push([kv[1], pathKey(p, kv[0])]); });
        return;
      }
      if (st.idx !== undefined) {
        if (nd.t === 'a') { ix = st.idx < 0 ? nd.v.length + st.idx : st.idx; if (nd.v[ix]) next.push([nd.v[ix], pathIdx(p, ix)]); }
        return;
      }
      if (st.slice) {
        if (nd.t !== 'a') return;
        len = nd.v.length;
        s = st.slice[0] === '' ? 0 : parseInt(st.slice[0], 10);
        e = st.slice[1] === '' ? len : parseInt(st.slice[1], 10);
        if (s < 0) s += len; if (e < 0) e += len;
        s = Math.max(0, s); e = Math.min(len, e);
        for (ix = s; ix < e; ix++) next.push([nd.v[ix], pathIdx(p, ix)]);
        return;
      }
      if (st.filter) children(nd, p).forEach(function (c) { if (st.filter(c[0])) next.push(c); });
    });
    cur = next.length > 5000 ? next.slice(0, 5000) : next;
  });
  return cur;
}

/* ---------- ตรวจสอบด้วย JSON Schema (ชุดย่อยของ draft-07) ---------- */
function validateSchema(data, schema) {
  var errs = [];
  function has(o, k) { return Object.prototype.hasOwnProperty.call(o, k); }
  function typeName(v) { return v === null ? 'null' : Array.isArray(v) ? 'array' : (typeof v === 'number' && Number.isInteger(v)) ? 'integer' : typeof v; }
  function isType(v, t) {
    if (t === 'null') return v === null;
    if (t === 'array') return Array.isArray(v);
    if (t === 'object') return v !== null && typeof v === 'object' && !Array.isArray(v);
    if (t === 'integer') return typeof v === 'number' && Number.isInteger(v);
    return typeof v === t;
  }
  function eq(a, b) {
    var ka, kb;
    if (a === b) return true;
    if (typeof a !== 'object' || typeof b !== 'object' || a === null || b === null) return false;
    if (Array.isArray(a) !== Array.isArray(b)) return false;
    ka = Object.keys(a); kb = Object.keys(b);
    if (ka.length !== kb.length) return false;
    return ka.every(function (k) { return has(b, k) && eq(a[k], b[k]); });
  }
  function resolve(ref) {
    var cur = schema, parts, k, key;
    if (ref === '#') return schema;
    if (ref.indexOf('#/') !== 0) return undefined;
    parts = ref.slice(2).split('/');
    for (k = 0; k < parts.length; k++) {
      try { key = decodeURIComponent(parts[k]).replace(/~1/g, '/').replace(/~0/g, '~'); } catch (e) { return undefined; }
      if (cur && typeof cur === 'object' && has(cur, key)) cur = cur[key]; else return undefined;
    }
    return cur;
  }
  function re(p) { try { return new RegExp(p, 'u'); } catch (e) { try { return new RegExp(p); } catch (e2) { return null; } } }
  function chk(v, s, p, out, d) {
    var ts, rx, props, ks, ok, cnt, target, extra;
    if (s === false) { out.push(p + ' — ไม่อนุญาตให้มีค่านี้'); return; }
    if (s === true || s === null || typeof s !== 'object' || Array.isArray(s) || d > 40) return;
    if (typeof s.$ref === 'string') {
      target = resolve(s.$ref);
      if (target === undefined) out.push(p + ' — หา $ref ไม่พบ: ' + s.$ref); else chk(v, target, p, out, d + 1);
    }
    if (s.type !== undefined) {
      ts = Array.isArray(s.type) ? s.type : [s.type];
      if (!ts.some(function (t) { return isType(v, t); })) { out.push(p + ' — ชนิดต้องเป็น ' + ts.join(' หรือ ') + ' แต่เป็น ' + typeName(v)); return; }
    }
    if (Array.isArray(s.enum) && !s.enum.some(function (x) { return eq(x, v); })) out.push(p + ' — ค่าต้องเป็นหนึ่งใน ' + JSON.stringify(s.enum));
    if (has(s, 'const') && !eq(s.const, v)) out.push(p + ' — ค่าต้องเท่ากับ ' + JSON.stringify(s.const));
    if (typeof v === 'number') {
      if (typeof s.minimum === 'number' && v < s.minimum) out.push(p + ' — ต้องมากกว่าหรือเท่ากับ ' + s.minimum);
      if (typeof s.maximum === 'number' && v > s.maximum) out.push(p + ' — ต้องน้อยกว่าหรือเท่ากับ ' + s.maximum);
      if (typeof s.exclusiveMinimum === 'number' && v <= s.exclusiveMinimum) out.push(p + ' — ต้องมากกว่า ' + s.exclusiveMinimum);
      if (typeof s.exclusiveMaximum === 'number' && v >= s.exclusiveMaximum) out.push(p + ' — ต้องน้อยกว่า ' + s.exclusiveMaximum);
      if (typeof s.multipleOf === 'number' && s.multipleOf > 0 && Math.abs(v / s.multipleOf - Math.round(v / s.multipleOf)) > 1e-9) out.push(p + ' — ต้องเป็นพหุคูณของ ' + s.multipleOf);
    }
    if (typeof v === 'string') {
      if (typeof s.minLength === 'number' && Array.from(v).length < s.minLength) out.push(p + ' — ความยาวต้องไม่น้อยกว่า ' + s.minLength);
      if (typeof s.maxLength === 'number' && Array.from(v).length > s.maxLength) out.push(p + ' — ความยาวต้องไม่เกิน ' + s.maxLength);
      if (typeof s.pattern === 'string') { rx = re(s.pattern); if (rx && !rx.test(v)) out.push(p + ' — ไม่ตรงกับ pattern ' + s.pattern); }
    }
    if (Array.isArray(v)) {
      if (typeof s.minItems === 'number' && v.length < s.minItems) out.push(p + ' — ต้องมีอย่างน้อย ' + s.minItems + ' รายการ');
      if (typeof s.maxItems === 'number' && v.length > s.maxItems) out.push(p + ' — ต้องมีไม่เกิน ' + s.maxItems + ' รายการ');
      if (s.uniqueItems === true && v.length <= 1000) {
        v.some(function (x, i) { return v.some(function (y, j) { if (j > i && eq(x, y)) { out.push(p + ' — มีรายการซ้ำที่ตำแหน่ง ' + i + ' และ ' + j); return true; } return false; }); });
      }
      if (Array.isArray(s.items)) {
        v.forEach(function (x, i) {
          if (i < s.items.length) chk(x, s.items[i], p + '[' + i + ']', out, d + 1);
          else if (s.additionalItems !== undefined) chk(x, s.additionalItems, p + '[' + i + ']', out, d + 1);
        });
      } else if (s.items !== undefined) v.forEach(function (x, i) { chk(x, s.items, p + '[' + i + ']', out, d + 1); });
    }
    if (v !== null && typeof v === 'object' && !Array.isArray(v)) {
      ks = Object.keys(v);
      if (Array.isArray(s.required)) s.required.forEach(function (k) { if (!has(v, k)) out.push(p + ' — ขาด property ที่จำเป็น "' + k + '"'); });
      if (typeof s.minProperties === 'number' && ks.length < s.minProperties) out.push(p + ' — ต้องมี property อย่างน้อย ' + s.minProperties);
      if (typeof s.maxProperties === 'number' && ks.length > s.maxProperties) out.push(p + ' — ต้องมี property ไม่เกิน ' + s.maxProperties);
      props = (s.properties && typeof s.properties === 'object') ? s.properties : {};
      ks.forEach(function (k) {
        var cp = pathKey(p, k);
        if (has(props, k)) chk(v[k], props[k], cp, out, d + 1);
        else if (s.additionalProperties === false) out.push(cp + ' — ไม่อนุญาต property นี้ (additionalProperties: false)');
        else if (s.additionalProperties !== undefined) chk(v[k], s.additionalProperties, cp, out, d + 1);
      });
    }
    if (Array.isArray(s.allOf)) s.allOf.forEach(function (x) { chk(v, x, p, out, d + 1); });
    if (Array.isArray(s.anyOf)) {
      ok = s.anyOf.some(function (x) { var t1 = []; chk(v, x, p, t1, d + 1); return !t1.length; });
      if (!ok) out.push(p + ' — ไม่ตรงกับเงื่อนไขใดใน anyOf');
    }
    if (Array.isArray(s.oneOf)) {
      cnt = 0;
      s.oneOf.forEach(function (x) { var t2 = []; chk(v, x, p, t2, d + 1); if (!t2.length) cnt++; });
      if (cnt !== 1) out.push(p + ' — ต้องตรงกับ oneOf เพียง 1 ข้อ แต่ตรง ' + cnt + ' ข้อ');
    }
    if (s.not !== undefined) { extra = []; chk(v, s.not, p, extra, d + 1); if (!extra.length) out.push(p + ' — ตรงกับเงื่อนไข not ซึ่งไม่อนุญาต'); }
  }
  chk(data, schema, '$', errs, 0);
  return errs;
}
/*PURE-END*/

/*DOM-START*/
var root = document.getElementById('jf-app');
if (!root) return;
function $(id) { return document.getElementById(id); }
var el = {
  inp: $('jf-in'), meta: $('jf-meta'), status: $('jf-status'), msg: $('jf-msg'), out: $('jf-out'),
  tree: $('jf-tree'), path: $('jf-path'), pathCopy: $('jf-path-copy'), conv: $('jf-conv'), convOut: $('jf-conv-out'),
  q: $('jf-q'), qInfo: $('jf-q-info'), qOut: $('jf-q-out'), sc: $('jf-sc'), scOut: $('jf-sc-out'),
  indent: $('jf-indent'), sort: $('jf-sort'), copy: $('jf-copy'), dl: $('jf-dl'), apply: $('jf-apply'),
  undo: $('jf-undo'), toast: $('jf-toast'), url: $('jf-url'), file: $('jf-file')
};
var k0;
for (k0 in el) { if (!el[k0]) return; }

var MAX_BYTES = 10 * 1024 * 1024;
var S = { ast: null, res: null, view: 'text', open: Object.create(null), limit: Object.create(null), sel: '', hist: [], cur: { text: '', ext: 'json' }, fname: 'data' };
S.open['$'] = 1;

var SAMPLES = {
  ok: '{\n  "orders": [\n    {"id": 12345678901234567890, "customer": {"name": "สมชาย", "vip": true}, "total": 1250.50, "items": [{"sku": "A-01", "qty": 2}, {"sku": "B-17", "qty": 1}]},\n    {"id": 12345678901234567891, "customer": {"name": "Anna", "vip": false}, "total": 99.00, "items": []}\n  ],\n  "note": null\n}',
  bad: "{\n  // คอมเมนต์ในไฟล์ตั้งค่า\n  name: 'Somchai',\n  'age': 30,\n  tags: ['dev', 'thai',],\n  active: True,\n}",
  big: '{"id":12345678901234567890,"price":1.50,"ratio":1.0e-7,"text":"\\u0e44\\u0e17\\u0e22"}',
  jsonl: '{"id":1,"ok":true}\n{"id":2,"ok":false}\n{"id":3,"ok":true}'
};

function lsGet(k) { try { return window.localStorage.getItem(k); } catch (e) { return null; } }
function lsSet(k, v) { try { window.localStorage.setItem(k, v); } catch (e) { /* ignore */ } }

var toastT;
function toast(t) {
  el.toast.textContent = t;
  clearTimeout(toastT);
  toastT = setTimeout(function () { el.toast.textContent = ''; }, 5000);
}
function mk(tag, cls, text) {
  var e = document.createElement(tag);
  if (cls) e.className = cls;
  if (text !== undefined) e.textContent = text;
  return e;
}
function indentStr() {
  var v = el.indent.value;
  return v === '2' ? '  ' : v === '4' ? '    ' : v === 'tab' ? '\t' : null;
}
function fmtBytes(b) { return b < 1024 ? b + ' ไบต์' : b < 1048576 ? (b / 1024).toFixed(1) + ' KB' : (b / 1048576).toFixed(2) + ' MB'; }
function countLines(s) { var c = 1, k = -1; if (!s) return 0; while ((k = s.indexOf('\n', k + 1)) !== -1) c++; return c; }

function setStatus(kind, extra) {
  el.status.className = 'jf-status jf-st-' + kind;
  el.status.textContent = kind === 'ok' ? '✓ JSON ถูกต้อง' : kind === 'bad' ? '✗ JSON ไม่ถูกต้อง' + (extra || '') : 'รอข้อมูล JSON';
}

function renderMeta(src, r) {
  var t = fmtBytes(new Blob([src]).size) + ' · ' + countLines(src) + ' บรรทัด', st;
  if (r.ok) { st = stats(r.ast); t += ' · ' + st.keys + ' คีย์ · ลึก ' + st.depth + ' ระดับ'; }
  el.meta.textContent = t;
}

function gotoIdx(idx) {
  var ta = el.inp, lc, lh;
  ta.focus();
  try { ta.setSelectionRange(idx, Math.min(idx + 1, ta.value.length)); } catch (e) { /* ignore */ }
  lc = lineCol(ta.value, idx);
  lh = parseFloat(window.getComputedStyle(ta).lineHeight) || 19;
  ta.scrollTop = Math.max(0, (lc.line - 3) * lh);
}

function renderMsg(r, src) {
  var m = el.msg, idx = r.error.index, lc = lineCol(src, idx), box, line, start, end, col0, from, prefix, snip, btn, fx, ul, shown, k, fc;
  m.textContent = '';
  box = mk('div', 'jf-err');
  box.appendChild(mk('strong', '', 'บรรทัด ' + lc.line + ' คอลัมน์ ' + lc.col + ': ' + r.error.msg));
  start = idx > 0 ? src.lastIndexOf('\n', idx - 1) + 1 : 0;
  end = src.indexOf('\n', idx); if (end < 0) end = src.length;
  line = src.slice(start, end).replace(/\r$/, '');
  col0 = idx - start; from = Math.max(0, col0 - 40);
  prefix = from > 0 ? '…' : '';
  snip = prefix + line.slice(from, from + 100).replace(/\t/g, ' ');
  box.appendChild(mk('pre', 'jf-snip', snip + '\n' + ' '.repeat(prefix.length + col0 - from) + '^'));
  btn = mk('button', '', 'ไปที่ตำแหน่งที่ผิด'); btn.type = 'button';
  btn.addEventListener('click', function () { gotoIdx(idx); });
  box.appendChild(btn);
  m.appendChild(box);
  if (r.repair) {
    fx = mk('div', 'jf-fix');
    fx.appendChild(mk('strong', '', 'พบ ' + r.repair.fixes.length + ' จุดที่แก้ไขอัตโนมัติได้ (ข้อความเดิมยังไม่ถูกเปลี่ยนจนกว่าจะกดปุ่ม)'));
    ul = mk('ul'); shown = Math.min(8, r.repair.fixes.length);
    for (k = 0; k < shown; k++) {
      fc = lineCol(src, r.repair.fixes[k].index);
      ul.appendChild(mk('li', '', 'บรรทัด ' + fc.line + ': ' + r.repair.fixes[k].msg));
    }
    if (r.repair.fixes.length > shown) ul.appendChild(mk('li', '', '…และอีก ' + (r.repair.fixes.length - shown) + ' จุด'));
    fx.appendChild(ul);
    btn = mk('button', 'jf-primary', 'แก้ไขให้'); btn.type = 'button';
    btn.addEventListener('click', applyRepair);
    fx.appendChild(btn);
    m.appendChild(fx);
  } else {
    m.appendChild(mk('div', 'jf-note', 'ข้อผิดพลาดนี้แก้ไขอัตโนมัติไม่ได้ กรุณาแก้ตามตำแหน่งที่แจ้ง'));
  }
}

var TOK = /("(?:[^"\\]|\\.)*")(\s*:)?|-?\d+(?:\.\d+)?(?:[eE][+-]?\d+)?|\btrue\b|\bfalse\b|\bnull\b/g;
function highlight(pre, text) {
  var frag = document.createDocumentFragment(), last = 0, m, sp;
  TOK.lastIndex = 0;
  pre.textContent = '';
  while ((m = TOK.exec(text)) !== null) {
    if (m.index > last) frag.appendChild(document.createTextNode(text.slice(last, m.index)));
    sp = document.createElement('span');
    if (m[1]) {
      sp.className = m[2] ? 'jf-tk' : 'jf-ts'; sp.textContent = m[1]; frag.appendChild(sp);
      if (m[2]) frag.appendChild(document.createTextNode(m[2]));
    } else {
      sp.className = (m[0] === 'true' || m[0] === 'false') ? 'jf-tb' : m[0] === 'null' ? 'jf-tz' : 'jf-tn';
      sp.textContent = m[0]; frag.appendChild(sp);
    }
    last = TOK.lastIndex;
  }
  if (last < text.length) frag.appendChild(document.createTextNode(text.slice(last)));
  pre.appendChild(frag);
}

function fmtText() { return ser(S.ast, indentStr(), el.sort.checked); }

function renderText() {
  var t = fmtText();
  S.cur = { text: t, ext: indentStr() === null ? 'min.json' : 'json' };
  el.out.className = 'jf-out';
  if (t.length < 200000) highlight(el.out, t); else el.out.textContent = t;
}

/* ---------- มุมมองต้นไม้ ---------- */
function childrenOf(nd, p) {
  var r = [];
  if (nd.t === 'a') nd.v.forEach(function (x, i) { r.push({ key: '[' + i + ']', node: x, path: pathIdx(p, i) }); });
  else if (nd.t === 'o') nd.k.forEach(function (kv) { r.push({ key: kv[0], node: kv[1], path: pathKey(p, kv[0]) }); });
  return r;
}
function selectPath(path, row) {
  var prev = el.tree.querySelector('.jf-sel');
  if (prev) prev.classList.remove('jf-sel');
  if (row) row.classList.add('jf-sel');
  S.sel = path; el.path.textContent = path; el.pathCopy.disabled = false;
}
function buildNode(parent, key, nd, path) {
  var wrap = mk('div'), row = mk('div', 'jf-row'), isC = nd.t === 'o' || nd.t === 'a', cnt = isC ? (nd.t === 'o' ? nd.k.length : nd.v.length) : 0;
  var ch = mk('div', 'jf-ch'), tg = null, vs;
  function fill() {
    var lim = S.limit[path] || 200, items = childrenOf(nd, path), k, more;
    ch.textContent = '';
    for (k = 0; k < items.length && k < lim; k++) buildNode(ch, items[k].key, items[k].node, items[k].path);
    if (items.length > lim) {
      more = mk('button', 'jf-more', 'แสดงเพิ่ม ' + Math.min(200, items.length - lim) + ' จากที่เหลือ ' + (items.length - lim) + ' รายการ');
      more.type = 'button';
      more.addEventListener('click', function () { S.limit[path] = lim + 200; fill(); });
      ch.appendChild(more);
    }
  }
  if (isC && cnt > 0) {
    tg = mk('button', 'jf-tg', S.open[path] ? '▾' : '▸'); tg.type = 'button';
    tg.setAttribute('aria-expanded', S.open[path] ? 'true' : 'false');
    tg.setAttribute('aria-label', 'ขยายหรือยุบ ' + path);
    tg.addEventListener('click', function () {
      if (S.open[path]) { delete S.open[path]; ch.textContent = ''; } else { S.open[path] = 1; fill(); }
      tg.textContent = S.open[path] ? '▾' : '▸';
      tg.setAttribute('aria-expanded', S.open[path] ? 'true' : 'false');
    });
    row.appendChild(tg);
  } else row.appendChild(mk('span', 'jf-sp'));
  if (key !== null) { row.appendChild(mk('span', 'jf-tk', key + ':')); }
  if (isC) vs = mk('span', 'jf-dim', nd.t === 'o' ? '{' + cnt + '}' : '[' + cnt + ']');
  else if (nd.t === 's') { vs = mk('span', 'jf-ts', JSON.stringify(nd.v.length > 200 ? nd.v.slice(0, 200) + '…' : nd.v)); }
  else if (nd.t === 'n') vs = mk('span', 'jf-tn', nd.raw);
  else if (nd.t === 'b') vs = mk('span', 'jf-tb', nd.v ? 'true' : 'false');
  else vs = mk('span', 'jf-tz', 'null');
  row.appendChild(vs);
  row.addEventListener('click', function () { selectPath(path, row); });
  wrap.appendChild(row);
  if (isC && cnt > 0 && S.open[path]) fill();
  wrap.appendChild(ch);
  parent.appendChild(wrap);
}
function renderTree() {
  el.tree.textContent = '';
  buildNode(el.tree, null, S.ast, '$');
  S.cur = { text: fmtText(), ext: indentStr() === null ? 'min.json' : 'json' };
}
function expandAll() {
  var budget = 3000;
  if (!S.ast) return;
  (function w(nd, p) {
    if (budget <= 0) return;
    if (nd.t === 'a' && nd.v.length) {
      S.open[p] = 1; budget -= Math.min(nd.v.length, 200);
      nd.v.forEach(function (x, i) { if (i < 200) w(x, pathIdx(p, i)); });
    } else if (nd.t === 'o' && nd.k.length) {
      S.open[p] = 1; budget -= Math.min(nd.k.length, 200);
      nd.k.forEach(function (kv, i) { if (i < 200) w(kv[1], pathKey(p, kv[0])); });
    }
  })(S.ast, '$');
  renderTree();
  if (budget <= 0) toast('ขยายบางส่วนเพื่อความเร็ว (JSON ขนาดใหญ่) คลิกลูกศรเพื่อขยายส่วนที่เหลือ');
}
function collapseAll() {
  S.open = Object.create(null); S.open['$'] = 1;
  if (S.ast) renderTree();
}

/* ---------- แปลง / JSONPath / สคีมา ---------- */
function renderConv() {
  var k = el.conv.value, t, ext;
  try {
    if (k === 'csv') { t = toCSV(S.ast); ext = 'csv'; }
    else if (k === 'yaml') { t = toYAML(S.ast); ext = 'yaml'; }
    else if (k === 'xml') { t = toXML(S.ast); ext = 'xml'; }
    else { t = toTS(S.ast); ext = 'ts'; }
    S.cur = { text: t, ext: ext };
    el.convOut.className = 'jf-out'; el.convOut.textContent = t;
  } catch (e) {
    S.cur = { text: '', ext: 'txt' };
    el.convOut.className = 'jf-out jf-ph'; el.convOut.textContent = 'แปลงไม่สำเร็จ: ' + (e && e.message ? e.message : e);
  }
}
function renderQuery() {
  var q = el.q.value.trim(), res, arr, t, info;
  S.cur = { text: '', ext: 'json' };
  el.qOut.className = 'jf-out'; el.qOut.textContent = '';
  if (!q) { el.qInfo.textContent = 'พิมพ์นิพจน์ JSONPath เช่น $.orders[*].id หรือ $..sku หรือ $.orders[?(@.total>100)]'; return; }
  try {
    res = jpRun(S.ast, jpParse(q));
    arr = { t: 'a', v: res.map(function (r) { return r[0]; }) };
    t = ser(arr, indentStr(), false);
    info = 'พบ ' + res.length + ' รายการ' + (res.length >= 5000 ? ' (แสดงสูงสุด 5,000)' : '');
    if (res.length) info += ' · path ตัวอย่าง: ' + res.slice(0, 3).map(function (r) { return r[1]; }).join(', ');
    el.qInfo.textContent = info;
    S.cur = { text: t, ext: 'json' };
    if (t.length < 200000) highlight(el.qOut, t); else el.qOut.textContent = t;
  } catch (e) {
    el.qInfo.textContent = 'นิพจน์ไม่ถูกต้อง: ' + (e && e.message ? e.message : e);
  }
}
function renderSchema() {
  var txt = el.sc.value.trim(), out = el.scOut, sch, errs, ul, k, lim;
  out.textContent = ''; out.className = 'jf-out jf-ph';
  S.cur = { text: '', ext: 'txt' };
  if (!txt) { out.textContent = 'วาง JSON Schema (draft-07 แบบพื้นฐาน) ในช่องด้านบนเพื่อตรวจสอบข้อมูล'; return; }
  try { sch = toJS(parseJSON(txt, false).ast); }
  catch (e) { out.textContent = 'สคีมาไม่ใช่ JSON ที่ถูกต้อง: ' + (e && e.jf ? e.message : 'อ่านไม่ได้'); return; }
  errs = validateSchema(toJS(S.ast), sch);
  out.className = 'jf-out';
  if (!errs.length) { out.appendChild(mk('strong', 'jf-st-ok', '✓ ข้อมูลตรงตามสคีมา')); return; }
  lim = Math.min(errs.length, 100);
  out.appendChild(mk('strong', 'jf-st-bad', '✗ พบ ' + errs.length + ' ข้อที่ไม่ตรงตามสคีมา'));
  ul = mk('ul', 'jf-list');
  for (k = 0; k < lim; k++) ul.appendChild(mk('li', '', errs[k]));
  out.appendChild(ul);
  S.cur = { text: errs.slice(0, lim).join('\n'), ext: 'txt' };
}

var HINT_EMPTY = 'วางข้อมูล JSON ทางซ้ายเพื่อเริ่มต้น', HINT_BAD = 'ผลลัพธ์จะแสดงเมื่อ JSON ถูกต้อง';
function showHints() {
  var h = (S.res && S.res.empty) ? HINT_EMPTY : HINT_BAD;
  el.out.className = 'jf-out jf-ph'; el.out.textContent = h;
  el.tree.textContent = ''; el.tree.appendChild(mk('div', 'jf-note', h));
  el.convOut.className = 'jf-out jf-ph'; el.convOut.textContent = h;
  el.qOut.className = 'jf-out jf-ph'; el.qOut.textContent = h; el.qInfo.textContent = '';
  el.scOut.className = 'jf-out jf-ph'; el.scOut.textContent = h;
  S.cur = { text: '', ext: 'json' };
}
function syncBtns() {
  var has = !!S.cur.text;
  el.copy.disabled = !has; el.dl.disabled = !has;
  el.apply.disabled = !(S.ast && (S.view === 'text' || S.view === 'tree'));
  el.undo.disabled = !S.hist.length;
}
function renderView() {
  if (!S.ast) { showHints(); syncBtns(); return; }
  if (S.view === 'text') renderText();
  else if (S.view === 'tree') renderTree();
  else if (S.view === 'conv') renderConv();
  else if (S.view === 'query') renderQuery();
  else renderSchema();
  syncBtns();
}
function showView() {
  var ids = { text: 'jf-p-text', tree: 'jf-p-tree', conv: 'jf-p-conv', query: 'jf-p-query', schema: 'jf-p-schema' }, k;
  for (k in ids) { $(ids[k]).hidden = (k !== S.view); }
  Array.prototype.forEach.call(root.querySelectorAll('[data-view]'), function (b) {
    b.setAttribute('aria-selected', b.getAttribute('data-view') === S.view ? 'true' : 'false');
  });
  renderView();
}

/* ---------- วงจรหลัก ---------- */
function applyTheme() {
  var m = /rgba?\((\d+),\s*(\d+),\s*(\d+)/.exec(window.getComputedStyle(root).color);
  if (!m) return;
  root.classList.toggle('jf-dark', (0.2126 * m[1] + 0.7152 * m[2] + 0.0722 * m[3]) / 255 > 0.6);
}
function run() {
  var src = el.inp.value, r;
  try {
    applyTheme();
    r = analyze(src); S.res = r;
    renderMeta(src, r);
    el.msg.textContent = '';
    if (r.empty) { S.ast = null; setStatus('empty'); }
    else if (r.ok) { S.ast = r.ast; setStatus('ok'); }
    else { S.ast = null; setStatus('bad', r.repair ? ' — แก้ไขอัตโนมัติได้' : ''); renderMsg(r, src); }
    renderView();
  } catch (e) {
    S.ast = null; setStatus('bad');
    toast('เกิดข้อผิดพลาดภายใน: ' + (e && e.message ? e.message : e));
    syncBtns();
  }
}
var timer;
function schedule() {
  clearTimeout(timer);
  timer = setTimeout(run, el.inp.value.length > 500000 ? 700 : 200);
}
function setInput(t) {
  var v = el.inp.value;
  if (v !== t && v.length <= 3000000) { S.hist.push(v); if (S.hist.length > 10) S.hist.shift(); }
  el.inp.value = t;
  run();
}
function undo() {
  if (!S.hist.length) return;
  el.inp.value = S.hist.pop();
  run();
}
function applyRepair() {
  var r = S.res;
  if (!r || !r.repair) return;
  setInput(ser(r.repair.ast, indentStr(), el.sort.checked));
  toast('แก้ไขให้แล้ว ' + r.repair.fixes.length + ' จุด');
}
function formatInPlace(min) {
  var ind = min ? null : (indentStr() === null ? '  ' : indentStr()), ast = S.ast || (S.res && S.res.repair && S.res.repair.ast);
  if (!ast) return;
  setInput(ser(ast, ind, el.sort.checked));
}

function copyText(t, okMsg) {
  function fallback() {
    var ta = document.createElement('textarea'), ok = false;
    ta.value = t; ta.setAttribute('readonly', '');
    ta.style.cssText = 'position:fixed;top:0;left:0;opacity:0';
    document.body.appendChild(ta); ta.select();
    try { ok = document.execCommand('copy'); } catch (e) { ok = false; }
    document.body.removeChild(ta);
    toast(ok ? okMsg : 'คัดลอกไม่สำเร็จ กรุณาเลือกข้อความแล้วกด Ctrl+C');
  }
  if (!t) return;
  if (navigator.clipboard && navigator.clipboard.writeText) navigator.clipboard.writeText(t).then(function () { toast(okMsg); }, fallback);
  else fallback();
}
function download() {
  var ext = S.cur.ext, text = S.cur.text, mimes = { json: 'application/json', 'min.json': 'application/json', csv: 'text/csv', yaml: 'text/yaml', xml: 'application/xml', ts: 'text/plain', txt: 'text/plain' }, blob, a;
  if (!text) return;
  if (ext === 'csv') text = '\uFEFF' + text;
  blob = new Blob([text], { type: (mimes[ext] || 'text/plain') + ';charset=utf-8' });
  a = document.createElement('a');
  a.href = URL.createObjectURL(blob); a.download = S.fname + '.' + ext;
  document.body.appendChild(a); a.click();
  setTimeout(function () { URL.revokeObjectURL(a.href); document.body.removeChild(a); }, 1000);
}

function loadFile(f) {
  var rd;
  if (!f) return;
  if (f.size > MAX_BYTES) { toast('ไฟล์ใหญ่เกิน 10 MB'); return; }
  rd = new FileReader();
  rd.onload = function () {
    var t = String(rd.result);
    S.fname = f.name.replace(/\.[^.]*$/, '') || 'data';
    setInput(t);
    if (t.indexOf('\uFFFD') >= 0) toast('พบอักขระที่อ่านไม่ได้ ไฟล์อาจไม่ใช่ UTF-8');
  };
  rd.onerror = function () { toast('อ่านไฟล์ไม่สำเร็จ'); };
  rd.readAsText(f, 'UTF-8');
}
function loadUrl() {
  var u = el.url.value.trim(), parsed;
  if (!u) return;
  try { parsed = new URL(u); } catch (e) { toast('URL ไม่ถูกต้อง'); return; }
  if (parsed.protocol !== 'https:' && parsed.protocol !== 'http:') { toast('รองรับเฉพาะ http และ https'); return; }
  if (typeof fetch !== 'function') { toast('เบราว์เซอร์นี้ไม่รองรับการโหลดจาก URL'); return; }
  toast('กำลังโหลด…');
  fetch(parsed.href, { credentials: 'omit' }).then(function (r) {
    if (!r.ok) throw new Error('เซิร์ฟเวอร์ตอบกลับ HTTP ' + r.status);
    return r.text();
  }).then(function (t) {
    if (t.length > MAX_BYTES) throw new Error('ข้อมูลใหญ่เกิน 10 MB');
    if (/^\s*</.test(t)) { toast('URL นี้ส่งกลับเป็นหน้า HTML ไม่ใช่ JSON กรุณาใช้ลิงก์ที่ชี้ไปยังไฟล์ .json หรือ API โดยตรง'); return; }
    S.fname = (parsed.pathname.split('/').pop() || 'data').replace(/\.[^.]*$/, '') || 'data';
    setInput(t); toast('โหลดข้อมูลแล้ว');
  }).catch(function (e) {
    toast('โหลดไม่สำเร็จ: ' + (e && e.message ? e.message : e) + ' (ปลายทางอาจไม่อนุญาต CORS)');
  });
}

/* ---------- ผูกเหตุการณ์ ---------- */
el.inp.addEventListener('input', schedule);
el.inp.addEventListener('keydown', function (e) {
  var mod = e.ctrlKey || e.metaKey;
  if (!mod) return;
  if ((e.code === 'Enter' || e.code === 'NumpadEnter')) { e.preventDefault(); formatInPlace(e.shiftKey); }
  else if (e.shiftKey && e.code === 'KeyF') { e.preventDefault(); formatInPlace(false); }
});
el.inp.addEventListener('dragover', function (e) { e.preventDefault(); el.inp.classList.add('jf-drag'); });
el.inp.addEventListener('dragleave', function () { el.inp.classList.remove('jf-drag'); });
el.inp.addEventListener('drop', function (e) {
  el.inp.classList.remove('jf-drag');
  if (e.dataTransfer && e.dataTransfer.files && e.dataTransfer.files.length) { e.preventDefault(); loadFile(e.dataTransfer.files[0]); }
});
$('jf-open').addEventListener('click', function () { el.file.click(); });
el.file.addEventListener('change', function () { loadFile(el.file.files[0]); el.file.value = ''; });
$('jf-paste').addEventListener('click', function () {
  if (navigator.clipboard && navigator.clipboard.readText) {
    navigator.clipboard.readText().then(function (t) { S.fname = 'data'; setInput(t); }, function () { toast('เบราว์เซอร์ไม่อนุญาตให้อ่านคลิปบอร์ด กรุณากด Ctrl+V ในช่องอินพุต'); });
  } else toast('เบราว์เซอร์ไม่รองรับปุ่มวาง กรุณากด Ctrl+V ในช่องอินพุต');
});
el.undo.addEventListener('click', undo);
$('jf-clear').addEventListener('click', function () { S.fname = 'data'; setInput(''); });
$('jf-load').addEventListener('click', loadUrl);
el.url.addEventListener('keydown', function (e) { if (e.key === 'Enter') loadUrl(); });
Array.prototype.forEach.call(root.querySelectorAll('[data-sample]'), function (b) {
  b.addEventListener('click', function () { S.fname = 'sample'; setInput(SAMPLES[b.getAttribute('data-sample')]); });
});
Array.prototype.forEach.call(root.querySelectorAll('[data-view]'), function (b) {
  b.addEventListener('click', function () { S.view = b.getAttribute('data-view'); showView(); });
});
el.indent.addEventListener('change', function () { lsSet('jf-indent', el.indent.value); renderView(); });
el.sort.addEventListener('change', function () { lsSet('jf-sort', el.sort.checked ? '1' : '0'); renderView(); });
el.conv.addEventListener('change', renderView);
var qT;
el.q.addEventListener('input', function () { clearTimeout(qT); qT = setTimeout(function () { if (S.ast && S.view === 'query') { renderQuery(); syncBtns(); } }, 150); });
var scT;
el.sc.addEventListener('input', function () { clearTimeout(scT); scT = setTimeout(function () { if (S.ast && S.view === 'schema') { renderSchema(); syncBtns(); } }, 250); });
$('jf-expand').addEventListener('click', expandAll);
$('jf-collapse').addEventListener('click', collapseAll);
el.pathCopy.addEventListener('click', function () { copyText(S.sel, 'คัดลอก path แล้ว'); });
el.copy.addEventListener('click', function () { copyText(S.cur.text, 'คัดลอกแล้ว'); });
el.dl.addEventListener('click', download);
el.apply.addEventListener('click', function () { if (S.ast) setInput(fmtText()); });

(function init() {
  var iv = lsGet('jf-indent');
  if (iv === '2' || iv === '4' || iv === 'tab' || iv === 'min') el.indent.value = iv;
  el.sort.checked = lsGet('jf-sort') === '1';
  run();
})();
/*DOM-END*/
})();
</script>

## วิธีใช้งานเครื่องมือจัดรูปแบบ JSON

1. **ใส่ข้อมูล JSON** วางข้อความลงในช่อง "อินพุต" หรือกด "เปิดไฟล์" (หรือลากไฟล์ `.json` มาวาง) ได้สูงสุด 10 MB และต้องเป็นไฟล์ UTF-8 หากข้อมูลอยู่บนเว็บ ให้กรอก URL แล้วกด "โหลดจาก URL"
2. **ดูสถานะการตรวจสอบ** ฝั่งขวาจะแสดง "✓ JSON ถูกต้อง" หรือ "✗ JSON ไม่ถูกต้อง" ทันทีที่คุณพิมพ์ พร้อมบรรทัดและคอลัมน์ที่ผิด ข้อความตัวอย่างบรรทัดนั้น และปุ่ม "ไปที่ตำแหน่งที่ผิด"
3. **เลือกรูปแบบผลลัพธ์** เลือกเยื้อง 2 ช่องว่าง 4 ช่องว่าง Tab หรือย่อ (Minify) และติ๊ก "เรียงคีย์ A–Z" ถ้าต้องการเรียงชื่อคีย์ทุกระดับ
4. **แก้ JSON ที่ผิดอัตโนมัติ** หากเครื่องมือแจ้งว่าแก้ได้ ให้ตรวจรายการที่จะแก้ แล้วกด "แก้ไขให้" ข้อความเดิมจะไม่ถูกเปลี่ยนจนกว่าคุณจะกดปุ่มนี้ และกด "เลิกทำ" เพื่อย้อนกลับได้
5. **สลับมุมมอง** แท็บ "ผลลัพธ์" แสดงข้อความ แท็บ "ต้นไม้" ใช้ดูโครงสร้างและคลิกเพื่อคัดลอก JSONPath แท็บ "แปลง" เปลี่ยนเป็น CSV, YAML, XML หรือ TypeScript แท็บ "JSONPath" ใช้ดึงเฉพาะค่าที่ต้องการ และแท็บ "สคีมา" ใช้ตรวจข้อมูลตาม JSON Schema
6. **นำผลลัพธ์ไปใช้** กด "คัดลอก" หรือ "ดาวน์โหลด" (ไฟล์ย่อจะตั้งชื่อเป็น `.min.json`) หรือกด "ใช้ผลลัพธ์เป็นอินพุต" เพื่อแทนที่ข้อความในช่องซ้ายด้วยผลลัพธ์ที่จัดรูปแบบแล้ว

### คีย์ลัด

| คีย์ลัด | การทำงาน |
|---|---|
| Ctrl/⌘ + Enter | จัดรูปแบบข้อความในช่องอินพุต (ใช้ได้ทั้ง Windows, Linux และ macOS) |
| Ctrl/⌘ + Shift + Enter | ย่อ (Minify) ข้อความในช่องอินพุต |
| Ctrl/⌘ + Shift + F | จัดรูปแบบข้อความในช่องอินพุต (ทางลัดเสริม) |

## ฟีเจอร์ของเครื่องมือ

- จัดรูปแบบและย่อ JSON พร้อมเน้นสีไวยากรณ์
- ตรวจสอบระหว่างพิมพ์ และบอกตำแหน่งที่ผิดเป็นบรรทัดและคอลัมน์
- แก้ข้อผิดพลาดที่พบบ่อยอัตโนมัติ เช่น comma ท้ายสุด เครื่องหมายคำพูดเดี่ยว คอมเมนต์ และคีย์ที่ไม่มีเครื่องหมายคำพูด
- เรียงคีย์ A–Z ทุกระดับ โดยไม่เปลี่ยนลำดับของอาร์เรย์
- รักษาตัวเลขเดิมไว้ทุกหลัก เช่น ID ยาว 20 หลักและ `1.50` จะไม่ถูกปัดหรือตัดศูนย์
- มุมมองต้นไม้ที่แสดงจำนวนรายการในแต่ละโหนด และโหลดอาร์เรย์ยาวทีละ 200 รายการ
- แปลงเป็น CSV, YAML, XML และ TypeScript interface
- ทดสอบ JSONPath พร้อม filter และตรวจข้อมูลด้วย JSON Schema
- รองรับ JSON Lines (NDJSON) โดยแปลงเป็นอาร์เรย์ให้
- ประมวลผลในเบราว์เซอร์ของคุณทั้งหมด ข้อมูลที่วางหรือเปิดไฟล์จะไม่ถูกส่งไปยังเซิร์ฟเวอร์ (ยกเว้นเมื่อคุณสั่ง "โหลดจาก URL" ซึ่งเบราว์เซอร์จะส่งคำขอไปยัง URL นั้นโดยตรง)
- ใช้ได้ทั้งมือถือและเดสก์ท็อป รองรับโหมดมืดตามการตั้งค่าของอุปกรณ์

## อธิบายศัพท์ที่ใช้ในเครื่องมือ

| ศัพท์ | ความหมายโดยย่อ |
|---|---|
| JSON | รูปแบบข้อความสำหรับเก็บและแลกเปลี่ยนข้อมูล ประกอบด้วยออบเจกต์ `{}` อาร์เรย์ `[]` สตริง ตัวเลข `true` `false` และ `null` |
| Format / Beautify / Pretty print | จัดข้อความ JSON ให้มีการเยื้องและขึ้นบรรทัดใหม่ เพื่อให้อ่านง่าย |
| Minify | ลบช่องว่างและบรรทัดใหม่ที่ไม่จำเป็นออก ทำให้ไฟล์เล็กลงเหมาะกับการส่งผ่านเครือข่าย |
| Validate | ตรวจว่าข้อความเป็น JSON ที่ถูกต้องตามมาตรฐานหรือไม่ |
| Auto-repair (แก้ไขอัตโนมัติ) | แก้ข้อผิดพลาดที่เดาเจตนาได้ชัด เช่น `'abc'` เป็น `"abc"` หรือ `True` เป็น `true` |
| Indent (การเยื้อง) | จำนวนช่องว่างหรือ Tab ที่เพิ่มต่อระดับความลึกของข้อมูล |
| Sort keys (เรียงคีย์) | เรียงชื่อคีย์ในออบเจกต์ตามลำดับตัวอักษร โดยตัวพิมพ์ใหญ่มาก่อนตัวพิมพ์เล็ก |
| Key / Value | Key คือชื่อฟิลด์ ส่วน Value คือค่าของฟิลด์นั้น เช่น `"name": "Somchai"` |
| Object / Array | Object คือชุดข้อมูลแบบคู่ key-value ส่วน Array คือรายการค่าเรียงตามลำดับ |
| Tree view (มุมมองต้นไม้) | แสดง JSON เป็นโครงสร้างที่พับและขยายได้ เหมาะกับข้อมูลที่ซ้อนกันหลายชั้น |
| JSONPath | ภาษาสำหรับระบุตำแหน่งข้อมูลใน JSON เช่น `$.orders[0].id` ใช้ดึงเฉพาะค่าที่ต้องการ |
| JSON Schema | เอกสารที่อธิบายว่า JSON ควรมีโครงสร้างอย่างไร เช่น ชนิดข้อมูล ฟิลด์ที่ต้องมี และช่วงค่าที่อนุญาต |
| JSON Lines (NDJSON) | ไฟล์ที่เก็บ JSON หนึ่งค่าต่อหนึ่งบรรทัด พบบ่อยในไฟล์ log |
| Trailing comma | เครื่องหมาย `,` เกินท้ายสุดก่อน `}` หรือ `]` ซึ่ง JSON มาตรฐานไม่อนุญาต |
| Escape | การเขียนอักขระพิเศษด้วย `\` เช่น `\n` (ขึ้นบรรทัดใหม่) `\"` (เครื่องหมายคำพูด) หรือ `\u0e44` (อักขระ Unicode) |
| UTF-8 | การเข้ารหัสอักขระที่รองรับทุกภาษา รวมถึงภาษาไทย และเป็นการเข้ารหัสมาตรฐานของ JSON |
| CSV | ไฟล์ตารางแบบคั่นด้วยเครื่องหมายจุลภาค เปิดได้ใน Excel และ Google Sheets |
| YAML | รูปแบบข้อมูลที่ใช้การเยื้องแทนวงเล็บ นิยมในไฟล์ตั้งค่า |
| XML | รูปแบบข้อมูลแบบแท็ก `<ชื่อ>ค่า</ชื่อ>` ที่ระบบเก่าและบางบริการยังใช้ |
| TypeScript interface | โครงสร้างชนิดข้อมูลที่สร้างจากตัวอย่าง JSON ใช้ในโค้ด TypeScript |
| CORS | กฎของเบราว์เซอร์ที่กำหนดว่าเว็บหนึ่งอ่านข้อมูลจากอีกเว็บได้หรือไม่ มีผลกับปุ่ม "โหลดจาก URL" |
| ประมวลผลในเบราว์เซอร์ (client-side) | การทำงานทั้งหมดเกิดบนเครื่องของคุณ ข้อมูลไม่ถูกส่งไปประมวลผลที่เซิร์ฟเวอร์ |

## ข้อผิดพลาดที่พบบ่อยและวิธีแก้

### Unexpected token '<' (พบ < ในข้อมูล)

มักเกิดเมื่อสิ่งที่ได้รับเป็นหน้าเว็บ HTML แทนที่จะเป็น JSON เช่น หน้า 404 หน้าเข้าสู่ระบบ หรือหน้าแจ้งข้อผิดพลาดของเซิร์ฟเวอร์ ตัวอักษรแรกของ HTML คือ `<` จึงทำให้ตัวอ่าน JSON แจ้งข้อผิดพลาดนี้ วิธีแก้คือตรวจว่า URL ของ API ถูกต้อง ส่งคำขอพร้อมสิทธิ์ที่จำเป็น และเปิด URL นั้นในเบราว์เซอร์เพื่อดูว่าตอบกลับเป็นอะไร เครื่องมือนี้จะแจ้งว่า "ดูเหมือนเป็น HTML ไม่ใช่ JSON" และไม่ทำให้หน้าเว็บค้าง

### Trailing comma (comma เกินท้ายสุด)

เช่น `{"a": 1,}` หรือ `[1, 2,]` ให้ลบ `,` ตัวสุดท้ายออก หรือกด "แก้ไขให้"

### ใช้เครื่องหมายคำพูดเดี่ยวหรือไม่ใส่เครื่องหมายคำพูดให้คีย์

JSON ต้องใช้เครื่องหมายคำพูดคู่ `"` เท่านั้น เช่น `{"name": "Somchai"}` ไม่ใช่ `{name: 'Somchai'}`

### มีคอมเมนต์ใน JSON

JSON มาตรฐานไม่รองรับ `//` และ `/* */` ให้ลบคอมเมนต์ออก หรือกด "แก้ไขให้" เพื่อลบให้อัตโนมัติ

### Unexpected end of JSON input (ข้อมูลจบก่อนครบ)

มักเกิดจากวงเล็บ `{` `[` หรือเครื่องหมายคำพูดไม่ครบคู่ หรือคัดลอกข้อมูลมาไม่หมด ให้เทียบกับต้นฉบับอีกครั้ง

### ตัวเลขขึ้นต้นด้วย 0

JSON ไม่อนุญาตตัวเลขอย่าง `007` ถ้าเป็นรหัสให้เขียนเป็นสตริง `"007"`

### มีหลายค่า JSON ในไฟล์เดียว

หากแต่ละบรรทัดเป็น JSON อิสระ นั่นคือรูปแบบ JSON Lines เครื่องมือจะเสนอแปลงเป็นอาร์เรย์ให้

## คำถามที่พบบ่อย (FAQ)

### ข้อมูล JSON ที่วางไว้ถูกส่งไปที่เซิร์ฟเวอร์หรือไม่

ไม่ การจัดรูปแบบ ตรวจสอบ และแปลงทั้งหมดทำงานในเบราว์เซอร์ของคุณ ข้อมูลที่วางหรือเปิดไฟล์จะไม่ถูกอัปโหลด ยกเว้นเมื่อคุณใช้ "โหลดจาก URL" ซึ่งเบราว์เซอร์จะส่งคำขอไปยัง URL ที่คุณระบุเอง

### รองรับไฟล์ใหญ่แค่ไหน

เปิดไฟล์ได้สูงสุด 10 MB สำหรับไฟล์ใหญ่ มุมมองต้นไม้จะแสดงอาร์เรย์ยาวทีละ 200 รายการเพื่อไม่ให้หน้าเว็บช้า

### ตัวเลขยาวหรือทศนิยม เช่น 1.50 จะถูกเปลี่ยนหรือไม่

ไม่ เครื่องมือเก็บตัวเลขตามที่เขียนไว้ ID ยาว 20 หลักจึงไม่ถูกปัดเศษ และ `1.50` ยังเป็น `1.50` ต่างจากการแปลงด้วย JavaScript ทั่วไปที่ปัดตัวเลขใหญ่

### ทำไมกด "แก้ไขให้" ไม่ได้ หรือไม่มีปุ่มนี้

ปุ่มจะปรากฏเมื่อเครื่องมือแก้ได้อย่างมั่นใจ เช่น comma เกิน เครื่องหมายคำพูดเดี่ยว หรือคอมเมนต์ ส่วนข้อมูลที่ขาดหายหรือวงเล็บไม่ครบต้องแก้เอง โดยดูตำแหน่งบรรทัดและคอลัมน์ที่แจ้ง

### แปลง JSON เป็น CSV ได้อย่างไร

กดแท็บ "แปลง" เลือก CSV แล้วกด "คัดลอก" หรือ "ดาวน์โหลด" ถ้าข้อมูลเป็นอาร์เรย์ของออบเจกต์ แต่ละออบเจกต์จะเป็นหนึ่งแถว และคีย์ที่ซ้อนกันจะถูกต่อด้วยจุด เช่น `customer.name` ไฟล์ CSV ที่ดาวน์โหลดจะมี BOM เพื่อให้ Excel แสดงภาษาไทยถูกต้อง

### ใช้บนมือถือได้ไหม

ได้ หน้าเว็บปรับเป็นคอลัมน์เดียวบนจอเล็ก และใช้ได้ฟรีโดยไม่ต้องติดตั้งแอปหรือสมัครสมาชิก

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[{"@type":"Question","name":"ข้อมูล JSON ที่วางไว้ถูกส่งไปที่เซิร์ฟเวอร์หรือไม่","acceptedAnswer":{"@type":"Answer","text":"ไม่ การจัดรูปแบบ ตรวจสอบ และแปลงทั้งหมดทำงานในเบราว์เซอร์ของคุณ ข้อมูลที่วางหรือเปิดไฟล์จะไม่ถูกอัปโหลด ยกเว้นเมื่อคุณใช้ \"โหลดจาก URL\" ซึ่งเบราว์เซอร์จะส่งคำขอไปยัง URL ที่คุณระบุเอง"}},{"@type":"Question","name":"รองรับไฟล์ใหญ่แค่ไหน","acceptedAnswer":{"@type":"Answer","text":"เปิดไฟล์ได้สูงสุด 10 MB สำหรับไฟล์ใหญ่ มุมมองต้นไม้จะแสดงอาร์เรย์ยาวทีละ 200 รายการเพื่อไม่ให้หน้าเว็บช้า"}},{"@type":"Question","name":"ตัวเลขยาวหรือทศนิยม เช่น 1.50 จะถูกเปลี่ยนหรือไม่","acceptedAnswer":{"@type":"Answer","text":"ไม่ เครื่องมือเก็บตัวเลขตามที่เขียนไว้ ID ยาว 20 หลักจึงไม่ถูกปัดเศษ และ 1.50 ยังเป็น 1.50 ต่างจากการแปลงด้วย JavaScript ทั่วไปที่ปัดตัวเลขใหญ่"}},{"@type":"Question","name":"ทำไมกด \"แก้ไขให้\" ไม่ได้ หรือไม่มีปุ่มนี้","acceptedAnswer":{"@type":"Answer","text":"ปุ่มจะปรากฏเมื่อเครื่องมือแก้ได้อย่างมั่นใจ เช่น comma เกิน เครื่องหมายคำพูดเดี่ยว หรือคอมเมนต์ ส่วนข้อมูลที่ขาดหายหรือวงเล็บไม่ครบต้องแก้เอง โดยดูตำแหน่งบรรทัดและคอลัมน์ที่แจ้ง"}},{"@type":"Question","name":"แปลง JSON เป็น CSV ได้อย่างไร","acceptedAnswer":{"@type":"Answer","text":"กดแท็บ \"แปลง\" เลือก CSV แล้วกด \"คัดลอก\" หรือ \"ดาวน์โหลด\" ถ้าข้อมูลเป็นอาร์เรย์ของออบเจกต์ แต่ละออบเจกต์จะเป็นหนึ่งแถว และคีย์ที่ซ้อนกันจะถูกต่อด้วยจุด ไฟล์ CSV ที่ดาวน์โหลดจะมี BOM เพื่อให้ Excel แสดงภาษาไทยถูกต้อง"}},{"@type":"Question","name":"ใช้บนมือถือได้ไหม","acceptedAnswer":{"@type":"Answer","text":"ได้ หน้าเว็บปรับเป็นคอลัมน์เดียวบนจอเล็ก และใช้ได้ฟรีโดยไม่ต้องติดตั้งแอปหรือสมัครสมาชิก"}}]}
</script>