---
title: จัดรูปแบบ JavaScript ออนไลน์ ฟรี แปลง min.js ให้อ่านง่าย
h1: จัดรูปแบบ JavaScript
description: จัดรูปแบบ JavaScript ออนไลน์ฟรี แปลง min.js ให้อ่านง่าย ปรับการเยื้อง ลบคอมเมนต์ ย่อโค้ด และชี้จุดผิดพลาด ทำงานในเบราว์เซอร์ ไม่อัปโหลดไฟล์ ใช้บนมือถือได้
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-11-29T10:00:00+07:00'
weight: 178
tool: true
topic: dev
appCategory: DeveloperApplication
keywords:
- จัดรูปแบบ JavaScript
- จัดรูปแบบ JavaScript ออนไลน์
- JavaScript beautifier
- JavaScript formatter
- แปลง min.js
- ทำให้โค้ด JS อ่านง่าย
- ย่อโค้ด JavaScript
- เครื่องมือนักพัฒนา
---

<div class="jsf" id="jsf">
<div class="jsf-bar">
<label class="jsf-btn" for="jsf-file">เปิดไฟล์ .js</label>
<input type="file" id="jsf-file" accept=".js,.mjs,.cjs,.json,.txt,text/javascript,application/javascript" hidden>
<button type="button" class="jsf-btn" id="jsf-ex1">ตัวอย่าง: โค้ดย่อ</button>
<button type="button" class="jsf-btn" id="jsf-ex2">ตัวอย่าง: if/ternary แบบย่อ</button>
<button type="button" class="jsf-btn" id="jsf-ex3">ตัวอย่าง: ไม่มี semicolon</button>
<button type="button" class="jsf-btn" id="jsf-undo" disabled>เลิกทำ</button>
<button type="button" class="jsf-btn" id="jsf-clear">ล้าง</button>
</div>
<div class="jsf-grid">
<div class="jsf-pane">
<div class="jsf-ph"><strong>โค้ดต้นฉบับ</strong><span class="jsf-st" id="jsf-st-in"></span></div>
<textarea id="jsf-in" class="jsf-ta" spellcheck="false" autocapitalize="off" autocomplete="off" autocorrect="off" wrap="off" aria-label="วางโค้ด JavaScript ที่ต้องการจัดรูปแบบ" placeholder="วางโค้ด JavaScript หรือ min.js ที่นี่ หรือลากไฟล์มาวาง"></textarea>
</div>
<div class="jsf-pane">
<div class="jsf-ph"><strong>ผลลัพธ์</strong><span class="jsf-st" id="jsf-st-out"></span>
<span class="jsf-acts"><button type="button" class="jsf-btn jsf-sm" id="jsf-copy">คัดลอก</button><button type="button" class="jsf-btn jsf-sm" id="jsf-dl">ดาวน์โหลด</button><button type="button" class="jsf-btn jsf-sm" id="jsf-reuse" title="นำผลลัพธ์กลับไปเป็นต้นฉบับ">ใช้ต่อ</button></span></div>
<pre class="jsf-out" id="jsf-out" tabindex="0" aria-label="ผลลัพธ์ที่จัดรูปแบบแล้ว" aria-live="polite"></pre>
</div>
</div>
<div class="jsf-run"><button type="button" class="jsf-btn jsf-primary" id="jsf-run">จัดรูปแบบ (Ctrl+Enter)</button><label class="jsf-chk"><input type="checkbox" id="jsf-live" checked> จัดรูปแบบทันทีขณะพิมพ์</label><span class="jsf-status" id="jsf-status" role="status"></span></div>
<div class="jsf-err" id="jsf-err" role="alert" hidden></div>
<div class="jsf-opts">
<div class="jsf-f"><label for="jsf-mode">โหมด</label><select id="jsf-mode"><option value="format">จัดรูปแบบ (Beautify)</option><option value="minify">ย่อโค้ด (Minify)</option></select></div>
<div class="jsf-f"><label for="jsf-indent">การเยื้อง</label><select id="jsf-indent"><option value="2">2 ช่องว่าง</option><option value="4">4 ช่องว่าง</option><option value="tab">Tab</option></select></div>
<div class="jsf-f"><label for="jsf-width">ความกว้างบรรทัด</label><select id="jsf-width"><option value="80">80</option><option value="100" selected>100</option><option value="120">120</option><option value="160">160</option><option value="0">ไม่จำกัด</option></select></div>
<div class="jsf-f"><label for="jsf-brace">วงเล็บปีกกา</label><select id="jsf-brace"><option value="collapse">ท้ายบรรทัดเดียวกัน</option><option value="expand">ขึ้นบรรทัดใหม่</option></select></div>
<div class="jsf-f"><label for="jsf-obj">ออบเจ็กต์ { }</label><select id="jsf-obj"><option value="auto">พอดีบรรทัดก็ไม่ขึ้นบรรทัดใหม่</option><option value="expand">ขยายทุกอัน</option></select></div>
<div class="jsf-f"><label for="jsf-quote">เครื่องหมายคำพูด</label><select id="jsf-quote"><option value="keep">คงเดิม</option><option value="double">เป็น " "</option><option value="single">เป็น ' '</option></select></div>
<div class="jsf-f"><label for="jsf-semi">เซมิโคลอน (;)</label><select id="jsf-semi"><option value="keep">คงเดิม</option><option value="add">เติมให้ที่ท้ายคำสั่ง</option></select></div>
<div class="jsf-c"><label class="jsf-chk"><input type="checkbox" id="jsf-blank" checked> คงบรรทัดว่างเดิม</label>
<label class="jsf-chk"><input type="checkbox" id="jsf-nocm"> ลบคอมเมนต์ (เก็บ license)</label>
<label class="jsf-chk"><input type="checkbox" id="jsf-idiom"> แปลง !0 !1 void 0 เป็น true false undefined</label>
<label class="jsf-chk"><input type="checkbox" id="jsf-expand"> ขยาย a&amp;&amp;b() และ a?b():c() เป็น if/else</label>
<label class="jsf-chk"><input type="checkbox" id="jsf-esc"> ถอดรหัส \xNN และ \uNNNN ในสตริง</label></div>
</div>
<p class="jsf-note">ประมวลผลในเบราว์เซอร์ของคุณทั้งหมด ไม่มีการอัปโหลดโค้ดไปยังเซิร์ฟเวอร์ และไม่มีการรันโค้ดที่วางเข้ามา</p>
</div>

<style>
.jsf{--jsf-bd:rgba(127,127,127,.35);--jsf-bg:rgba(127,127,127,.08);--jsf-ac:#2563eb;margin:1.2rem 0;font-size:15px;line-height:1.5}
.jsf *{box-sizing:border-box}
.jsf-bar,.jsf-run{display:flex;flex-wrap:wrap;gap:.5rem;align-items:center;margin-bottom:.75rem}
.jsf-btn{display:inline-block;padding:.45rem .8rem;border:1px solid var(--jsf-bd);border-radius:8px;background:var(--jsf-bg);color:inherit;font:inherit;font-size:.9em;cursor:pointer;line-height:1.3}
.jsf-btn:hover:not(:disabled){border-color:var(--jsf-ac)}
.jsf-btn:disabled{opacity:.45;cursor:not-allowed}
.jsf-btn:focus-visible,.jsf select:focus-visible,.jsf textarea:focus-visible,.jsf-out:focus-visible{outline:2px solid var(--jsf-ac);outline-offset:1px}
.jsf-primary{background:var(--jsf-ac);border-color:var(--jsf-ac);color:#fff;font-weight:600}
.jsf-primary:hover:not(:disabled){filter:brightness(1.1)}
.jsf-sm{padding:.2rem .55rem;font-size:.8em}
.jsf-grid{display:grid;grid-template-columns:1fr;gap:.75rem}
@media (min-width:900px){.jsf-grid{grid-template-columns:1fr 1fr}}
.jsf-pane{min-width:0}
.jsf-ph{display:flex;flex-wrap:wrap;gap:.5rem;align-items:center;justify-content:space-between;margin-bottom:.35rem;min-height:1.9rem}
.jsf-st{font-size:.8em;opacity:.7}
.jsf-acts{display:flex;gap:.35rem;margin-left:auto}
.jsf-ta,.jsf-out{width:100%;height:420px;margin:0;padding:.6rem .7rem;border:1px solid var(--jsf-bd);border-radius:8px;background:var(--jsf-bg);color:inherit;font:13px/1.55 ui-monospace,SFMono-Regular,Menlo,Consolas,"Liberation Mono",monospace;tab-size:4;white-space:pre;overflow:auto}
.jsf-ta{resize:vertical}
.jsf-ta.jsf-drag{border-color:var(--jsf-ac);border-style:dashed}
.jsf-out{counter-reset:jsfln}
.jsf-out .l{display:block;min-height:1.55em;counter-increment:jsfln;padding-left:3.2em;position:relative}
.jsf-out .l::before{content:counter(jsfln);position:absolute;left:0;width:2.6em;text-align:right;opacity:.45;user-select:none;-webkit-user-select:none}
.jsf-out .k{color:#d6409f}.jsf-out .s{color:#2f9e44}.jsf-out .n{color:#e8590c}.jsf-out .c{color:#8b949e;font-style:italic}.jsf-out .r{color:#1c7ed6}
.jsf-out .more{opacity:.7;font-family:inherit;white-space:normal}
.jsf-status{font-size:.85em;opacity:.8}
.jsf-status.ok{color:#2f9e44;opacity:1}
.jsf-err{margin:.6rem 0;padding:.6rem .8rem;border:1px solid #e03131;border-radius:8px;background:rgba(224,49,49,.08);font-size:.88em}
.jsf-err[hidden]{display:none}
.jsf-err strong{display:block;margin-bottom:.25rem}
.jsf-eb{display:block;width:100%;text-align:left;padding:.15rem .3rem;border:0;background:none;color:inherit;font:inherit;cursor:pointer;text-decoration:underline dotted}
.jsf-opts{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:.7rem .9rem;margin:.8rem 0;padding:.8rem;border:1px solid var(--jsf-bd);border-radius:8px}
.jsf-f label{display:block;font-size:.82em;margin-bottom:.15rem;opacity:.8}
.jsf-f select{width:100%;padding:.35rem .4rem;border:1px solid var(--jsf-bd);border-radius:6px;background:var(--jsf-bg);color:inherit;font:inherit;font-size:.9em}
.jsf-f select option{color:#111;background:#fff}
.jsf-c{grid-column:1/-1;display:flex;flex-wrap:wrap;gap:.4rem 1.2rem}
.jsf-chk{display:inline-flex;gap:.35rem;align-items:center;font-size:.88em;cursor:pointer}
.jsf-note{font-size:.82em;opacity:.7;margin:.4rem 0 0}
</style>

<script>
(function (root) {
'use strict';

function mk(s) { var o = Object.create(null), a = s.split(' '), i; for (i = 0; i < a.length; i++) o[a[i]] = true; return o; }
var RES = mk('break case catch class const continue debugger default delete do else enum export extends finally for function if import in instanceof let new return switch throw try typeof var void while with yield await');
var VALKW = mk('this super null true false');
var REGEX_AFTER = mk('return typeof instanceof in of new delete void throw case do else yield await');
var KWSP = mk('if for while switch catch with return typeof void delete new yield await in of instanceof case throw else do extends export default async let const var function');
var CTRL = mk('if for while switch with catch');
var STMTKW = mk('var let const function class if for while do switch try return throw break continue case default import export with debugger else finally catch async static');
var PUNCT = mk('>>>= ... === !== **= <<= >>= >>> &&= ||= ??= => == != <= >= && || ?? ?. ++ -- += -= *= /= %= &= |= ^= << >> **');
var ATTACH = mk(') ] , ; . ?.');
var EMPTY = [];
var NLRE = /[\n\r\u2028\u2029]/;

/* ---------------------------------------------------------------- tokenizer */
function tokenize(src) {
  var n = src.length, i = 0, toks = [], errs = [], nlc = 0, nlSig = false, prevSig = null;
  var c, ch, j, k, t, nx, m;
  var reNum = /(?:0[xX][\da-fA-F_]+|0[oO][0-7_]+|0[bB][01_]+|(?:\d[\d_]*\.?[\d_]*|\.\d[\d_]*)(?:[eE][+\-]?\d+)?)n?/y;
  var reId = /[A-Za-z_$#\u00A0-\uFFFF\\][\w$\u00A0-\uFFFF\\]*/y;
  var strOk = true;

  function push(type, s, e) {
    var o = { t: type, v: src.slice(s, e), s: s, e: e, nl: nlc > 0, blank: nlc > 1, nlSig: nlSig };
    nlc = 0;
    if (type !== 'c') { nlSig = false; prevSig = o; }
    toks.push(o);
    return o;
  }
  function eol(s) { var q = s; while (q < n) { c = src.charCodeAt(q); if (c === 10 || c === 13 || c === 0x2028 || c === 0x2029) break; q++; } return q; }
  function skipStr(s) {
    var q = src.charAt(s), p = s + 1, d;
    strOk = true;
    while (p < n) {
      d = src.charAt(p);
      if (d === '\\') { if (src.charAt(p + 1) === '\r' && src.charAt(p + 2) === '\n') p += 3; else p += 2; continue; }
      if (d === q) return p + 1;
      if (d === '\n' || d === '\r') break;
      p++;
    }
    strOk = false;
    return p > n ? n : p;
  }
  function scanTpl(s) {
    var p = s + 1, d;
    while (p < n) {
      d = src.charAt(p);
      if (d === '\\') { p += 2; continue; }
      if (d === '`') return p + 1;
      if (d === '$' && src.charAt(p + 1) === '{') { p = scanExpr(p + 2); if (p < 0) return -1; continue; }
      p++;
    }
    return -1;
  }
  function scanExpr(p) {
    var depth = 0, d, q;
    while (p < n) {
      d = src.charAt(p);
      if (d === '{') depth++;
      else if (d === '}') { if (depth === 0) return p + 1; depth--; }
      else if (d === '"' || d === "'") { p = skipStr(p); continue; }
      else if (d === '`') { p = scanTpl(p); if (p < 0) return -1; continue; }
      else if (d === '/' && src.charAt(p + 1) !== '/' && src.charAt(p + 1) !== '*' && /[(,=:\[!&|?{};]/.test(prevNonSp(p))) { q = scanRe(p); if (q > 0) { p = q; continue; } }
      else if (d === '/' && src.charAt(p + 1) === '/') { p = eol(p); continue; }
      else if (d === '/' && src.charAt(p + 1) === '*') { q = src.indexOf('*/', p + 2); if (q < 0) return -1; p = q + 2; continue; }
      p++;
    }
    return -1;
  }
  function prevNonSp(p) { var q = p - 1; while (q >= 0 && /\s/.test(src.charAt(q))) q--; return q < 0 ? '(' : src.charAt(q); }
  function scanRe(s) {
    var p = s + 1, cls = false, d;
    while (p < n) {
      d = src.charAt(p);
      if (d === '\\') { p += 2; continue; }
      if (d === '\n' || d === '\r') return -1;
      if (cls) { if (d === ']') cls = false; }
      else if (d === '[') cls = true;
      else if (d === '/') { p++; while (p < n && /[A-Za-z]/.test(src.charAt(p))) p++; return p; }
      p++;
    }
    return -1;
  }
  function reAllowed() {
    var p = prevSig;
    if (!p) return true;
    if (p.t === 'n' || p.t === 's' || p.t === 't' || p.t === 'r') return false;
    if (p.t === 'w') return !!REGEX_AFTER[p.v];
    return !(p.v === ')' || p.v === ']' || p.v === '++' || p.v === '--');
  }

  while (i < n) {
    c = src.charCodeAt(i);
    if (c === 10 || c === 13 || c === 0x2028 || c === 0x2029) { if (c === 13 && src.charCodeAt(i + 1) === 10) i++; nlc++; nlSig = true; i++; continue; }
    if (c === 32 || c === 9 || c === 11 || c === 12 || c === 0xA0 || c === 0xFEFF || c === 0x3000 || (c >= 0x2000 && c <= 0x200A) || c === 0x202F || c === 0x205F || c === 0x1680) { i++; continue; }
    ch = src.charAt(i);
    if (i === 0 && ch === '#' && src.charAt(1) === '!') { j = eol(i); t = push('c', i, j); t.blk = false; i = j; continue; }
    if (ch === '/') {
      nx = src.charAt(i + 1);
      if (nx === '/') { j = eol(i); t = push('c', i, j); t.blk = false; i = j; continue; }
      if (nx === '*') {
        k = src.indexOf('*/', i + 2);
        if (k < 0) { errs.push({ i: i, msg: 'คอมเมนต์ /* ไม่มี */ ปิด' }); j = n; } else j = k + 2;
        t = push('c', i, j); t.blk = true;
        if (NLRE.test(t.v)) { t.ml = true; nlSig = true; }
        i = j; continue;
      }
      if (reAllowed()) { j = scanRe(i); if (j > 0) { push('r', i, j); i = j; continue; } }
    }
    if (ch === '"' || ch === "'") {
      j = skipStr(i);
      if (!strOk) errs.push({ i: i, msg: 'สตริงไม่ได้ปิดเครื่องหมายคำพูด' });
      push('s', i, j); i = j; continue;
    }
    if (ch === '`') {
      j = scanTpl(i);
      if (j < 0) { errs.push({ i: i, msg: 'เทมเพลต ` ไม่ได้ปิดด้วย `' }); j = n; }
      push('t', i, j); i = j; continue;
    }
    if ((c >= 48 && c <= 57) || (ch === '.' && src.charCodeAt(i + 1) >= 48 && src.charCodeAt(i + 1) <= 57)) {
      reNum.lastIndex = i; m = reNum.exec(src);
      if (m && m.index === i && m[0].length) { push('n', i, i + m[0].length); i += m[0].length; continue; }
    }
    reId.lastIndex = i; m = reId.exec(src);
    if (m && m.index === i) { push('w', i, i + m[0].length); i += m[0].length; continue; }
    j = 1;
    if (PUNCT[src.substr(i, 4)]) j = 4;
    else if (PUNCT[src.substr(i, 3)]) j = 3;
    else if (PUNCT[src.substr(i, 2)]) { j = 2; if (src.substr(i, 2) === '?.' && /\d/.test(src.charAt(i + 2))) j = 1; }
    push('p', i, i + j); i += j;
  }
  return { toks: toks, errs: errs };
}

function attach(all) {
  var T = [], cm = null, i, t;
  for (i = 0; i < all.length; i++) {
    t = all[i];
    if (t.t === 'c') { (cm || (cm = [])).push(t); }
    else { t.cm = cm || EMPTY; cm = null; T.push(t); }
  }
  return { T: T, tail: cm || EMPTY };
}

function keepComment(c) { return c.v.indexOf('/*!') === 0 || /@license|@preserve|@cc_on|^\/\/#\s*sourceMappingURL/.test(c.v); }

/* ---------------------------------------------------------------- string / idiom prep */
function decodeEsc(s) {
  var o = '', i = 0, n = s.length, c, nx, code, hx;
  while (i < n) {
    c = s.charAt(i);
    if (c === '\\' && i + 1 < n) {
      nx = s.charAt(i + 1);
      if (nx === 'x' && /^[0-9a-fA-F]{2}$/.test(s.substr(i + 2, 2))) {
        code = parseInt(s.substr(i + 2, 2), 16);
        if (code >= 0x20 && code <= 0x7e && code !== 0x27 && code !== 0x22 && code !== 0x5c) { o += String.fromCharCode(code); i += 4; continue; }
      } else if (nx === 'u' && /^[0-9a-fA-F]{4}$/.test(s.substr(i + 2, 4))) {
        code = parseInt(s.substr(i + 2, 4), 16);
        if (code >= 0x20 && code <= 0x7e && code !== 0x27 && code !== 0x22 && code !== 0x5c) { o += String.fromCharCode(code); i += 6; continue; }
      }
      o += c + nx; i += 2; continue;
    }
    o += c; i++;
  }
  return o;
}
function fixStr(v, opts) {
  var q = v.charAt(0), inner;
  if (v.length < 2 || v.charAt(v.length - 1) !== q) return v;
  inner = v.slice(1, -1);
  if (opts.esc && inner.indexOf('\\') >= 0) inner = decodeEsc(inner);
  if (inner.indexOf('"') < 0 && inner.indexOf("'") < 0) {
    if (opts.quote === 'double') q = '"'; else if (opts.quote === 'single') q = "'";
  }
  return q + inner + q;
}
function prep(T, opts) {
  var out = [], i, t, nx, o;
  for (i = 0; i < T.length; i++) {
    t = T[i]; nx = T[i + 1];
    if (opts.idioms) {
      if (t.t === 'p' && t.v === '!' && nx && nx.t === 'n' && (nx.v === '0' || nx.v === '1') && nx.cm.length === 0) {
        o = { t: 'w', k: 'true', v: nx.v === '0' ? 'true' : 'false', s: t.s, e: nx.e, nl: t.nl, blank: t.blank, nlSig: t.nlSig, cm: t.cm };
        out.push(o); i++; continue;
      }
      if (t.t === 'w' && t.v === 'void' && nx && nx.t === 'n' && nx.v === '0' && nx.cm.length === 0) {
        o = { t: 'w', k: 'undefined', v: 'undefined', s: t.s, e: nx.e, nl: t.nl, blank: t.blank, nlSig: t.nlSig, cm: t.cm };
        out.push(o); i++; continue;
      }
    }
    if (t.t === 's' && (opts.esc || opts.quote !== 'keep')) t.v = fixStr(t.v, opts);
    out.push(t);
  }
  return out;
}

/* ---------------------------------------------------------------- analysis */
function isValue(p) {
  if (!p) return false;
  if (p.t === 'n' || p.t === 's' || p.t === 't' || p.t === 'r') return true;
  if (p.t === 'w') return !RES[p.k] || !!VALKW[p.k];
  if (p.role === 'close') { if (p.v === '}') return p.kind === 'obj' || p.kind === 'fne' || p.kind === 'arw'; return !p.ctrl; }
  return p.role === 'post';
}
function isRestricted(p) { return p.t === 'w' && (p.k === 'return' || p.k === 'break' || p.k === 'continue' || p.k === 'yield'); }
function canEnd(p) {
  if (p.t === 'w') return !RES[p.k] || !!VALKW[p.k];
  if (p.t === 'n' || p.t === 's' || p.t === 't' || p.t === 'r') return true;
  if (p.role === 'close') { if (p.v === '}') return !p.blkEnd; return !p.ctrl; }
  return p.role === 'post';
}
function asiBreak(p, t) {
  if (isRestricted(p)) return !(t.t === 'p' && (t.v === ';' || t.v === '}' || t.v === ')' || t.v === ']' || t.v === ',' || t.v === ':'));
  if (p.v === '}' && p.kind === 'arw' && p.t === 'p') return !(t.t === 'p' && /^[,;)\]}:]$/.test(t.v));
  if (!canEnd(p)) return false;
  if (t.t === 'w') return !(t.k === 'in' || t.k === 'of' || t.k === 'instanceof');
  if (t.t === 's' || t.t === 'n') return true;
  if (t.t === 'p') return t.v === '!' || t.v === '~' || t.v === '++' || t.v === '--';
  return false;
}
function spaceBefore(p, t) {
  var pr, tr;
  if (!p) return false;
  pr = p.role; tr = t.role;
  if (pr === 'open' || pr === 'dot') return false;
  if (pr === 'star0') return true;
  if (pr === 'pre') {
    return !!((p.v === '+' || p.v === '-' || p.v === '++' || p.v === '--') && t.t === 'p' && t.v.charAt(0) === p.v.charAt(0));
  }
  switch (tr) {
    case 'close': case 'comma': case 'semi': case 'dot': case 'post': case 'colonP': case 'colonL': case 'colonC': case 'star0': return false;
    case 'bin': case 'q': case 'colonT': case 'arrow': return true;
    case 'open':
      if (t.v === '{') return true;
      if (p.t === 'w') return !!KWSP[p.k];
      if (pr === 'close') return false;
      if (p.t === 'n' || p.t === 's' || p.t === 't' || p.t === 'r') return false;
      return true;
  }
  if (t.t === 't') {
    if (p.t === 'w') return !!RES[p.k];
    if (pr === 'close') return false;
    return true;
  }
  return true;
}

function annotate(T, opts, errs) {
  var n = T.length, k, t, p = null, pp = null, top, blk, stmt = true, bodyFlag = false, nlb = false, pend = null;
  var f, v, ty, i, forced, st0;
  var stack = [{ ch: 'root', kind: 'root', ternary: 0, tok: null }];

  function isBlk(fr) { return fr.ch === 'root' || (fr.ch === '{' && fr.kind !== 'obj'); }
  function closeFrame(open, tk) {
    var j, fr;
    if (stack[stack.length - 1].ch === open) return stack.pop();
    for (j = stack.length - 1; j > 0; j--) {
      if (stack[j].ch === open) {
        while (stack.length - 1 > j) { fr = stack.pop(); errs.push({ i: fr.tok.s, msg: 'มี "' + fr.ch + '" ที่ไม่ได้ปิด' }); }
        return stack.pop();
      }
    }
    errs.push({ i: tk.s, msg: 'มี "' + tk.v + '" เกินมา ไม่มีวงเล็บเปิดที่ตรงกัน' });
    return null;
  }
  function braceKind() {
    var nx, nx2;
    if (pend && pend.depth === stack.length) return pend.kind;
    if (p && p.t === 'p' && p.v === ')') return p.ctrl ? (p.ctrl === 'switch' ? 'sw' : 'blk') : 'mth';
    if (p && p.t === 'w') {
      if (p.k === 'else' || p.k === 'try' || p.k === 'finally' || p.k === 'do' || p.k === 'catch') return 'blk';
      if (p.k === 'static') return 'st';
      return RES[p.k] ? 'obj' : 'blk';
    }
    if (stmt && blk) {
      if (!p) {
        nx = T[k + 1]; nx2 = T[k + 2];
        if (nx && (nx.t === 's' || nx.t === 'w') && nx2 && nx2.t === 'p' && nx2.v === ':') return 'obj';
      }
      return 'blk';
    }
    return 'obj';
  }

  for (k = 0; k < n; k++) {
    t = T[k]; v = t.v; ty = t.t;
    t.idx = k; t.role = null; t.kind = null; t.nlb = false; t.ss = false; t.ctrlBody = false; t.m = -1; t.blkEnd = false;
    t.doBlk = false; t.caseStart = false; t.addSemi = false; t.addSemiBefore = false; t.asi = false; t.inCls = false;
    t.hasBlk = false; t.hasCmt = false; t.ctrl = null; t.sp = false; t.exp = false; t.emptyB = false; t.caseOpen = false;
    top = stack[stack.length - 1]; blk = isBlk(top);
    if (ty === 'w') {
      t.k = v;
      if (p && p.role === 'dot') t.k = '';
      else if (top.ch === '{' && (top.kind === 'obj' || top.kind === 'cls') && T[k + 1] && T[k + 1].t === 'p' && /^(?:\(|:|=|;|,|\})$/.test(T[k + 1].v) &&
        p && (p === top.tok || p.v === ',' || p.v === ';' || p.blkEnd || (p.t === 'w' && (p.k === 'static' || p.k === 'get' || p.k === 'set' || p.k === 'async')))) t.k = '';
    }

    if (t.cm.length) { for (i = 1; i < stack.length; i++) stack[i].hasCmt = true; }
    if (pend) {
      if (stack.length < pend.depth) pend = null;
      else if (stack.length === pend.depth) {
        if (pend.kind === 'arw') { if (!(ty === 'p' && v === '{')) pend = null; }
        else if (!(ty === 'w' || (ty === 'p' && (v === '*' || v === '(' || v === '.' || v === '{')))) pend = null;
      }
    }

    forced = nlb; nlb = false;
    if (blk) {
      if (forced) {
        t.nlb = true;
        if (p && p.blkEnd) {
          if (ty === 'w' && (t.k === 'else' || t.k === 'catch' || t.k === 'finally')) { if (opts.brace !== 'expand') t.nlb = false; stmt = false; }
          else if (ty === 'w' && t.k === 'while' && p.doBlk) { t.nlb = false; stmt = false; }
          else if (ty === 'p' && ATTACH[v]) { t.nlb = false; stmt = false; }
        }
      } else if (p && t.nlSig && asiBreak(p, t)) {
        t.nlb = true; t.asi = true; stmt = true; bodyFlag = false;
        if (opts.semi === 'add' && (canEnd(p) || isRestricted(p))) t.addSemi = true;
      }
    }
    st0 = blk && stmt;
    t.ss = st0; t.ctrlBody = st0 && bodyFlag; t.inCls = blk && top.kind === 'cls';

    if (ty === 'p') {
      if (v === '(' || v === '[') {
        t.role = 'open';
        f = { ch: v, kind: null, tok: t, ternary: 0, ctrl: null, hasBlk: false, hasCmt: false };
        if (v === '(' && p && p.t === 'w') {
          if (CTRL[p.k]) f.ctrl = p.k; else if (p.k === 'await' && pp && pp.k === 'for') f.ctrl = 'for';
        }
        t.ctrl = f.ctrl; stack.push(f); stmt = false;
      } else if (v === ')' || v === ']') {
        t.role = 'close';
        f = closeFrame(v === ')' ? '(' : '[', t);
        if (f) { t.ctrl = f.ctrl; t.m = f.tok.idx; f.tok.m = k; f.tok.hasBlk = f.hasBlk; f.tok.hasCmt = f.hasCmt; }
        if (f && f.ctrl) { stmt = true; bodyFlag = true; } else stmt = false;
      } else if (v === '{') {
        t.kind = braceKind(); t.role = 'open';
        f = { ch: '{', kind: t.kind, tok: t, ternary: 0, ctrl: null, hasBlk: false, hasCmt: false, caseHead: false, sw: t.kind === 'sw' };
        if (t.kind !== 'obj') {
          for (i = 1; i < stack.length; i++) stack[i].hasBlk = true;
          stmt = true; bodyFlag = false; nlb = true; t.doBlk = !!(p && p.t === 'w' && p.k === 'do');
        } else stmt = false;
        if (pend && pend.depth === stack.length) pend = null;
        stack.push(f);
      } else if (v === '}') {
        t.role = 'close';
        f = closeFrame('{', t);
        if (f) {
          t.kind = f.kind; t.m = f.tok.idx; f.tok.m = k; f.tok.hasBlk = f.hasBlk; f.tok.hasCmt = f.hasCmt; t.doBlk = f.tok.doBlk;
          if (f.kind === 'obj' || f.kind === 'fne' || f.kind === 'arw') stmt = false;
          else {
            t.blkEnd = true; stmt = true; bodyFlag = false; nlb = true;
            if (opts.semi === 'add' && p && p !== f.tok && (canEnd(p) || isRestricted(p))) t.addSemiBefore = true;
          }
        } else stmt = false;
      } else if (v === ';') {
        t.role = 'semi';
        if (blk) { stmt = true; bodyFlag = false; nlb = true; } else stmt = false;
      } else if (v === ',') { t.role = 'comma'; stmt = false; }
      else if (v === '.' || v === '?.') { t.role = 'dot'; stmt = false; }
      else if (v === ':') {
        if (top.ternary > 0) { top.ternary--; t.role = 'colonT'; stmt = false; }
        else if (top.caseHead) { t.role = 'colonC'; top.caseHead = false; stmt = true; bodyFlag = false; nlb = true; }
        else if (blk && p && p.t === 'w' && p.ss) { t.role = 'colonL'; stmt = true; bodyFlag = true; }
        else { t.role = 'colonP'; stmt = false; }
      } else if (v === '?') { t.role = 'q'; top.ternary++; stmt = false; }
      else if (v === '=>') { t.role = 'arrow'; pend = { kind: 'arw', depth: stack.length }; stmt = false; }
      else if (v === '...' || v === '!' || v === '~' || v === '@') { t.role = 'pre'; stmt = false; }
      else if (v === '+' || v === '-') { t.role = isValue(p) ? 'bin' : 'pre'; stmt = false; }
      else if (v === '++' || v === '--') { t.role = (isValue(p) && !t.nlSig) ? 'post' : 'pre'; stmt = false; }
      else if (v === '*') {
        if (p && p.t === 'w' && (p.k === 'function' || p.k === 'yield')) t.role = 'star0';
        else if (!isValue(p) || (p && p.t === 'w' && (p.k === 'async' || p.k === 'static'))) t.role = 'pre';
        else t.role = 'bin';
        stmt = false;
      } else { t.role = 'bin'; stmt = false; }
    } else if (ty === 'w') {
      t.role = 'w';
      if (t.k === 'function') { pend = { kind: st0 ? 'fnd' : 'fne', depth: stack.length }; stmt = false; }
      else if (t.k === 'class') { pend = { kind: st0 ? 'cls' : 'fne', depth: stack.length }; stmt = false; }
      else if ((t.k === 'case' || (t.k === 'default' && !(p && p.t === 'w' && p.k === 'export'))) && st0 && top.sw) { t.caseStart = true; top.caseHead = true; stmt = false; }
      else if (t.k === 'else' || t.k === 'do') { stmt = true; bodyFlag = true; }
      else if (st0 && (t.k === 'export' || t.k === 'async' || t.k === 'static')) { stmt = true; }
      else if (st0 && t.k === 'default' && p && p.k === 'export') { stmt = true; }
      else stmt = false;
    } else { t.role = 'v'; stmt = false; }

    t.sp = spaceBefore(p, t);
    pp = p; p = t;
  }
  for (i = stack.length - 1; i > 0; i--) errs.push({ i: stack[i].tok.s, msg: 'มี "' + stack[i].ch + '" ที่ไม่ได้ปิด' });
}

/* ---------------------------------------------------------------- statement expansion (a&&b() -> if) */
function synth(type, v) { return { t: type, k: type === 'w' ? v : '', v: v, s: 0, e: 0, nl: false, blank: false, nlSig: false, cm: EMPTY }; }
var ASSIGN_RE = /^(?:\*\*|<<|>>>|>>|&&|\|\||\?\?|[+\-*\/%&|\^])?=$/;

function expandPass(T) {
  function isBlockOpen(t) { return t.t === 'p' && t.v === '{' && t.kind && t.kind !== 'obj' && t.m > t.idx; }
  function copyTokens(a, b, out) {
    var j = a, t;
    while (j < b) {
      t = T[j];
      if (isBlockOpen(t) && t.m < b) { out.push(t); walk(j + 1, t.m, out); out.push(T[t.m]); j = t.m + 1; }
      else { out.push(t); j++; }
    }
  }
  function exprStart(t, j) {
    if (t.t === 'w') { if (STMTKW[t.k]) return false; return !(T[j + 1] && T[j + 1].role === 'colonL'); }
    if (t.t === 'p') return t.v !== ';' && t.v !== '{' && t.v !== '}' && t.v !== '@';
    return true;
  }
  function stmtEnd(j, b) {
    var e = j, x;
    while (e < b) {
      x = T[e];
      if (e > j && x.nlb) break;
      if (x.role === 'semi' || x.role === 'close') break;
      if (x.role === 'open' && x.m > e) { e = x.m + 1; continue; }
      e++;
    }
    return e;
  }
  function splitTop(a, b) {
    var parts = [], s = a, j, x;
    for (j = a; j < b; j++) {
      x = T[j];
      if (x.role === 'open' && x.m > j) { j = x.m; continue; }
      if (x.role === 'comma') { parts.push([s, j]); s = j + 1; }
    }
    parts.push([s, b]);
    return parts;
  }
  function plan(a, b) {
    var first, q = -1, lastOr = -1, lastAnd = -1, j, x, cnt, c;
    if (a >= b) return null;
    first = T[a];
    if (first.t === 'w' && first.k === 'yield') return null;
    for (j = a; j < b; j++) {
      x = T[j];
      if (x.role === 'open' && x.m > j) { j = x.m; continue; }
      if (x.t !== 'p') continue;
      if (x.v === '=>' || x.v === '??') return null;
      if (ASSIGN_RE.test(x.v)) { if (q < 0 && lastOr < 0 && lastAnd < 0) return null; continue; }
      if (x.role === 'q') { if (q < 0) q = j; }
      else if (x.v === '||') lastOr = j;
      else if (x.v === '&&') lastAnd = j;
    }
    if (q >= 0) {
      cnt = 0; c = -1;
      for (j = q + 1; j < b; j++) {
        x = T[j];
        if (x.role === 'open' && x.m > j) { j = x.m; continue; }
        if (x.role === 'q') cnt++;
        else if (x.role === 'colonT') { if (cnt === 0) { c = j; break; } cnt--; }
      }
      if (c < 0 || q === a || c === q + 1 || c + 1 >= b) return null;
      return okPlan({ k: 'q', c: [a, q], x: [q + 1, c], y: [c + 1, b] });
    }
    if (lastOr >= 0) { if (lastOr === a || lastOr + 1 >= b) return null; return okPlan({ k: 'or', c: [a, lastOr], x: [lastOr + 1, b] }); }
    if (lastAnd >= 0) { if (lastAnd === a || lastAnd + 1 >= b) return null; return okPlan({ k: 'and', c: [a, lastAnd], x: [lastAnd + 1, b] }); }
    return null;
  }
  function badStart(r) { var x = T[r[0]]; return !x || x.k === 'function' || x.k === 'class' || x.k === 'let' || x.k === 'async' || (x.t === 'p' && x.v === '{'); }
  function okPlan(pl) { if (!pl) return null; if (badStart(pl.x) || (pl.y && badStart(pl.y))) return null; return pl; }
  function simple(a, b) {
    var j, x;
    for (j = a; j < b; j++) {
      x = T[j];
      if (x.role === 'open' && x.m > j) { j = x.m; continue; }
      if (x.role === 'bin' || x.role === 'q' || x.role === 'colonT' || x.role === 'arrow' || x.role === 'comma') return false;
      if (x.t === 'w' && (x.k === 'in' || x.k === 'instanceof')) return false;
    }
    return true;
  }
  function append(dst, src) { var i; for (i = 0; i < src.length; i++) dst.push(src[i]); }
  function emitPart(a, b, out) {
    var pl = plan(a, b);
    if (pl) { emitPlan(pl, out); return { n: 1, isIf: true }; }
    copyTokens(a, b, out); out.push(synth('p', ';'));
    return { n: 1, isIf: false };
  }
  function body(r, out, chain) {
    var tmp = [], info = emitPart(r[0], r[1], tmp);
    if (info.n > 1 || (info.isIf && !chain)) { out.push(synth('p', '{')); append(out, tmp); out.push(synth('p', '}')); }
    else append(out, tmp);
  }
  function emitPlan(pl, out) {
    out.push(synth('w', 'if')); out.push(synth('p', '('));
    if (pl.k === 'or') {
      out.push(synth('p', '!'));
      if (simple(pl.c[0], pl.c[1])) copyTokens(pl.c[0], pl.c[1], out);
      else { out.push(synth('p', '(')); copyTokens(pl.c[0], pl.c[1], out); out.push(synth('p', ')')); }
    } else copyTokens(pl.c[0], pl.c[1], out);
    out.push(synth('p', ')'));
    body(pl.x, out, false);
    if (pl.k === 'q') { out.push(synth('w', 'else')); body(pl.y, out, true); }
  }
  function stmt(a, e, out) {
    var parts = splitTop(a, e), i, any = parts.length > 1;
    for (i = 0; i < parts.length; i++) {
      if (parts[i][0] >= parts[i][1]) return false;
      if (!any && plan(parts[i][0], parts[i][1])) any = true;
      else if (!any) { /* keep scanning */ }
    }
    if (!any) {
      for (i = 0; i < parts.length; i++) if (plan(parts[i][0], parts[i][1])) { any = true; break; }
    }
    if (!any) return false;
    for (i = 0; i < parts.length; i++) emitPart(parts[i][0], parts[i][1], out);
    return true;
  }
  function walk(a, b, out) {
    var j = a, t, e, term, tmp;
    while (j < b) {
      t = T[j];
      if (t.ss && !t.inCls && exprStart(t, j)) {
        e = stmtEnd(j, b);
        if (e > j) {
          term = (e < b && T[e].role === 'semi') ? T[e] : null;
          tmp = [];
          if (stmt(j, e, tmp)) {
            if (t.ctrlBody) { out.push(synth('p', '{')); append(out, tmp); out.push(synth('p', '}')); }
            else append(out, tmp);
            if (t.ctrlBody) out[out.length - tmp.length - 2].nlSig = true; else tmp[0].nlSig = true;
            j = term ? e + 1 : e;
            continue;
          }
        }
      }
      if (isBlockOpen(t) && t.m < b) { out.push(t); walk(j + 1, t.m, out); out.push(T[t.m]); j = t.m + 1; continue; }
      out.push(t); j++;
    }
  }
  var N = [];
  walk(0, T.length, N);
  return N;
}

/* ---------------------------------------------------------------- layout (beautify) */
function fmtComment(c, level, indStr) {
  var v = c.v, lines, i, o, star = true, pad;
  if (!c.blk) return v.replace(/\s+$/, '');
  if (!c.ml) return v;
  lines = v.split(/\r\n|\r|\n|\u2028|\u2029/);
  for (i = 1; i < lines.length; i++) if (!/^\s*\*/.test(lines[i])) { star = false; break; }
  if (!star) return v;
  pad = indStr(level) + ' ';
  o = [lines[0].replace(/\s+$/, '')];
  for (i = 1; i < lines.length; i++) o.push(pad + lines[i].replace(/^\s+/, '').replace(/\s+$/, ''));
  return o.join('\n');
}

function layout(T, tail, opts) {
  var out = [], cur = '', atStart = true, level = 0, ind = opts.indent, W = opts.width;
  var tabw = ind === '\t' ? 4 : ind.length, stack = [], pendBreak = false, padNext = false, forceSp = false;
  var n = T.length, fw = new Array(n + 1), k, t, p = null, i, c, text, sp, open, top, flat, col, exp, cache = [], j, w, nx, last = null;

  function indStr(l) { if (l < 0) l = 0; if (cache[l] === undefined) { var s = '', q; for (q = 0; q < l; q++) s += ind; cache[l] = s; } return cache[l]; }
  function colNow() { return atStart ? level * tabw : cur.length - (cur.lastIndexOf('\n') + 1); }
  function brk(blank) {
    if (!atStart) { out.push(cur); cur = ''; atStart = true; }
    if (blank && out.length && out[out.length - 1] !== '') out.push('');
  }
  function put(s, space) {
    if (atStart) { cur = indStr(level); atStart = false; }
    else if (space) cur += ' ';
    cur += s;
  }
  function stmtCtx() { var s = stack[stack.length - 1]; return !s || (s.v === '{' && s.kind !== 'obj'); }
  function emptyClose(k0) { var q = T[k0 + 1]; return !!q && q.role === 'close' && q.cm.length === 0 && T[k0].m === k0 + 1; }

  fw[0] = 0;
  for (k = 0; k < n; k++) {
    t = T[k]; w = t.v.length + (t.sp ? 1 : 0);
    if (t.role === 'open' && t.v === '{' && t.kind === 'obj' && T[k + 1] && T[k + 1].role !== 'close') w += 1;
    if (t.role === 'close' && t.v === '}' && t.kind === 'obj' && T[k - 1] && T[k - 1].role !== 'open') w += 1;
    fw[k + 1] = fw[k] + w;
  }

  for (k = 0; k < n; k++) {
    t = T[k];
    if (t.addSemi && !atStart) cur += ';';
    top = stack[stack.length - 1];
    for (i = 0; i < t.cm.length; i++) {
      c = t.cm[i];
      text = fmtComment(c, level, indStr);
      nx = t.cm[i + 1] || t;
      if (c.nl || atStart) {
        if (!atStart) brk(opts.blank && c.blank && stmtCtx() && !(p && p.role === 'open'));
        put(text, false);
        if (c.blk) { if (nx.nl) pendBreak = true; else forceSp = true; } else pendBreak = true;
      } else {
        put(text, true);
        if (c.blk) forceSp = true; else pendBreak = true;
      }
    }
    if (t.caseStart && top && top.caseOpen) { level--; top.caseOpen = false; }
    if (t.nlb && t.role !== 'close') { brk(opts.blank && t.blank && stmtCtx() && !(p && p.role === 'open')); pendBreak = false; }
    else if (pendBreak) { brk(false); pendBreak = false; }

    sp = t.sp || forceSp || padNext; forceSp = false; padNext = false;

    if (t.role === 'open') {
      if (t.v === '(' || t.v === '[') {
        exp = false;
        if (t.m > k + 1 && W !== Infinity) {
          flat = fw[t.m + 1] - fw[k + 1];
          col = colNow() + ((sp && !atStart) ? 1 : 0) + 1;
          if (t.v === '(') exp = !t.ctrl && !t.hasBlk && col + flat + 2 > W;
          else exp = t.hasBlk || t.hasCmt || col + flat + 2 > W;
        } else if (t.m > k + 1 && t.v === '[') exp = t.hasBlk || t.hasCmt;
        t.exp = exp;
        put(t.v, sp); stack.push(t);
        if (exp) { level++; brk(); }
      } else if (t.kind === 'obj') {
        if (emptyClose(k)) { put('{', sp); t.emptyB = true; stack.push(t); }
        else {
          exp = opts.obj === 'expand' || t.hasBlk || t.hasCmt;
          if (!exp && t.m > k && W !== Infinity) {
            flat = fw[t.m + 1] - fw[k + 1] + 1;
            col = colNow() + ((sp && !atStart) ? 1 : 0) + 1;
            exp = col + flat + 2 > W;
          }
          t.exp = exp;
          put('{', sp); stack.push(t);
          if (exp) { level++; brk(); } else padNext = true;
        }
      } else {
        if (emptyClose(k)) { put('{', sp); t.emptyB = true; stack.push(t); }
        else {
          if (opts.brace === 'expand' && t.kind !== 'arw' && !atStart) { brk(); put('{', false); }
          else put('{', sp);
          stack.push(t); level++;
        }
      }
    } else if (t.role === 'close') {
      open = stack.length ? stack.pop() : null;
      if (t.v === ')' || t.v === ']') {
        if (open && open.exp) { level--; brk(); put(t.v, false); }
        else put(t.v, false);
      } else {
        if (t.addSemiBefore && !atStart) cur += ';';
        if (open && open.emptyB) put('}', false);
        else if (open && open.kind === 'obj') {
          if (open.exp) { level--; brk(); put('}', false); }
          else put('}', true);
        } else if (open) {
          if (open.caseOpen) level--;
          level--; brk(); put('}', false);
        } else put('}', sp);
      }
      if (level < 0) level = 0;
    } else if (t.role === 'comma') {
      put(',', false);
      top = stack[stack.length - 1];
      if (top && top.exp) brk();
    } else if (t.role === 'colonC') {
      put(':', false);
      top = stack[stack.length - 1];
      if (top) { top.caseOpen = true; level++; }
    } else {
      put(t.v, sp);
    }
    last = t;
    p = t;
  }
  if (opts.semi === 'add' && last && (canEnd(last) || isRestricted(last)) && !atStart) cur += ';';
  for (i = 0; i < tail.length; i++) {
    c = tail[i];
    text = fmtComment(c, level, indStr);
    if (c.nl || atStart) { if (!atStart) brk(opts.blank && c.blank); put(text, false); }
    else put(text, true);
    if (!c.blk || (tail[i + 1] && tail[i + 1].nl)) brk(false);
  }
  brk(false);
  while (out.length && out[out.length - 1] === '') out.pop();
  return out.join('\n') + (out.length ? '\n' : '');
}

/* ---------------------------------------------------------------- minify */
function isIdc(ch) { return /[\w$\u0080-\uFFFF\\#]/.test(ch); }
function minifyTokens(T, tail) {
  var s = '', p = null, i, k, t, c, a, b, pv;
  function lic(c0) { s += (s && s.charAt(s.length - 1) !== '\n' ? '\n' : '') + c0.v + '\n'; }
  for (k = 0; k < T.length; k++) {
    t = T[k];
    for (i = 0; i < t.cm.length; i++) { c = t.cm[i]; lic(c); }
    if (t.asi && p && s.charAt(s.length - 1) !== '\n') s += ';';
    if (p && s.length && s.charAt(s.length - 1) !== '\n') {
      a = s.charAt(s.length - 1); b = t.v.charAt(0); pv = p.v;
      if ((isIdc(a) && isIdc(b)) || (a === '+' && b === '+') || (a === '-' && b === '-') || (a === '/' && b === '/') || (b === '.' && p.t === 'n' && /^\d+$/.test(pv))) s += ' ';
    }
    s += t.v;
    p = t;
  }
  for (i = 0; i < tail.length; i++) lic(tail[i]);
  return s;
}

/* ---------------------------------------------------------------- driver */
function posOf(src, idx) {
  var line = 1, i = 0, ls = 0;
  for (;;) { i = src.indexOf('\n', i); if (i < 0 || i >= idx) break; line++; i++; ls = i; }
  return { line: line, col: idx - ls + 1 };
}
function run(src, o) {
  var opts = {
    mode: o.mode || 'format', indent: o.indent === undefined ? '  ' : o.indent, width: o.width === undefined ? 100 : o.width,
    brace: o.brace || 'collapse', obj: o.obj || 'auto', quote: o.quote || 'keep', semi: o.semi || 'keep',
    blank: o.blank !== false, nocm: !!o.nocm, idioms: !!o.idioms, expand: !!o.expand, esc: !!o.esc
  };
  var tk = tokenize(src), errs = tk.errs.slice(), at = attach(tk.toks), T = at.T, tail = at.tail, i, j, res, N, outText;
  if (opts.mode === 'minify') { opts.idioms = false; opts.expand = false; opts.nocm = true; }
  if (opts.nocm) {
    for (i = 0; i < T.length; i++) if (T[i].cm.length) { res = []; for (j = 0; j < T[i].cm.length; j++) if (keepComment(T[i].cm[j])) res.push(T[i].cm[j]); T[i].cm = res.length ? res : EMPTY; }
    res = []; for (j = 0; j < tail.length; j++) if (keepComment(tail[j])) res.push(tail[j]); tail = res;
  }
  T = prep(T, opts);
  annotate(T, opts, errs);
  if (opts.expand && errs.length === 0) { N = expandPass(T); annotate(N, opts, []); T = N; }
  outText = opts.mode === 'minify' ? minifyTokens(T, tail) : layout(T, tail, opts);
  errs.sort(function (a, b) { return a.i - b.i; });
  for (i = 0; i < errs.length; i++) { res = posOf(src, errs[i].i); errs[i].line = res.line; errs[i].col = res.col; }
  return { out: outText, errs: errs };
}

var API = { run: run, tokenize: tokenize, RES: RES, VALKW: VALKW };
root.JSFmt = API;
if (typeof module !== 'undefined' && module.exports) module.exports = API;
})(typeof window !== 'undefined' ? window : globalThis);

(function () {
'use strict';
var F = window.JSFmt;
function $(id) { return document.getElementById(id); }
var inp = $('jsf-in'), out = $('jsf-out');
if (!F || !inp || !out) return;
var errBox = $('jsf-err'), stIn = $('jsf-st-in'), stOut = $('jsf-st-out'), status = $('jsf-status'), undoBtn = $('jsf-undo');
var raw = '', fname = '', hist = [], timer = null, MAX = 3000000, SHOW_LINES = 3000, HL_MAX = 400000, KEY = 'jsf-opts-v1';
var CTL = ['mode', 'indent', 'width', 'brace', 'obj', 'quote', 'semi'], CHK = ['blank', 'nocm', 'idiom', 'expand', 'esc', 'live'];
var EX = [
  '!function(e,t){"use strict";var n=function(e){return e&&e.length?e.map(function(e){return 2*e}):[]},r={name:"demo",items:[1,2,3],on:!0,off:!1,none:void 0};t&&console.log(n(r.items),r.on),e.demo=r}(window,document);',
  'function f(a,b,c){a&&b(),c?d(a):e(b),a||console.warn("tidak ada a");for(var i=0;i<10;i++)if(i%2)continue;else c(i);switch(a){case 1:b();break;case 2:case 3:c();break;default:d()}return a?b:c}',
  'const user = {name: "Dewi", age: 24}\nlet total = 0\nfor (const n of [1, 2, 3]) total += n\n// ไม่มี semicolon ก็ใช้งานได้\nconsole.log(`Halo ${user.name}, total ${total}`)\n'
];

function esc(s) { return s.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;'); }
function fmtN(n) { return String(n).replace(/\B(?=(\d{3})+(?!\d))/g, ','); }
function bytes(s) { try { return new TextEncoder().encode(s).length; } catch (e) { return s.length; } }
function lineCount(s) { if (!s) return 0; var c = 1, i = -1; while ((i = s.indexOf('\n', i + 1)) >= 0) c++; return s.charAt(s.length - 1) === '\n' ? c - 1 : c; }

function getOpts() {
  var ind = $('jsf-indent').value, w = +$('jsf-width').value;
  return {
    mode: $('jsf-mode').value,
    indent: ind === 'tab' ? '\t' : new Array(+ind + 1).join(' '),
    width: w === 0 ? Infinity : w,
    brace: $('jsf-brace').value, obj: $('jsf-obj').value, quote: $('jsf-quote').value, semi: $('jsf-semi').value,
    blank: $('jsf-blank').checked, nocm: $('jsf-nocm').checked, idioms: $('jsf-idiom').checked,
    expand: $('jsf-expand').checked, esc: $('jsf-esc').checked
  };
}
function saveOpts() {
  var o = {}, i;
  for (i = 0; i < CTL.length; i++) o[CTL[i]] = $('jsf-' + CTL[i]).value;
  for (i = 0; i < CHK.length; i++) o[CHK[i]] = $('jsf-' + CHK[i]).checked;
  try { localStorage.setItem(KEY, JSON.stringify(o)); } catch (e) { /* ignore */ }
}
function loadOpts() {
  var o = null, i, el;
  try { o = JSON.parse(localStorage.getItem(KEY) || 'null'); } catch (e) { o = null; }
  if (!o || typeof o !== 'object') return;
  for (i = 0; i < CTL.length; i++) { el = $('jsf-' + CTL[i]); if (typeof o[CTL[i]] === 'string') el.value = o[CTL[i]]; if (el.selectedIndex < 0) el.selectedIndex = 0; }
  for (i = 0; i < CHK.length; i++) if (typeof o[CHK[i]] === 'boolean') $('jsf-' + CHK[i]).checked = o[CHK[i]];
}

function highlight(code) {
  var toks = F.tokenize(code).toks, lines = [], curL = '', last = 0, i, t, cls, parts, j, txt;
  function add(text, c) {
    var seg = text.split('\n'), q;
    for (q = 0; q < seg.length; q++) {
      if (q > 0) { lines.push(curL); curL = ''; if (lines.length >= SHOW_LINES) return false; }
      if (seg[q]) curL += c ? '<span class="' + c + '">' + esc(seg[q]) + '</span>' : esc(seg[q]);
    }
    return true;
  }
  for (i = 0; i < toks.length; i++) {
    t = toks[i];
    if (t.s > last && !add(code.slice(last, t.s), '')) return { lines: lines, cut: true };
    cls = '';
    if (t.t === 'c') cls = 'c'; else if (t.t === 's' || t.t === 't') cls = 's'; else if (t.t === 'n') cls = 'n'; else if (t.t === 'r') cls = 'r';
    else if (t.t === 'w' && (F.RES[t.v] || F.VALKW[t.v])) cls = 'k';
    if (!add(t.v, cls)) return { lines: lines, cut: true };
    last = t.e;
  }
  if (last < code.length) add(code.slice(last), '');
  if (curL || !lines.length) lines.push(curL);
  return { lines: lines, cut: false };
}

function render(text) {
  var h, i, html;
  out.textContent = '';
  if (!text) return;
  if (text.length > HL_MAX) {
    h = text.split('\n'); html = '';
    for (i = 0; i < Math.min(h.length, SHOW_LINES); i++) html += '<span class="l">' + esc(h[i]) + '</span>';
    if (h.length > SHOW_LINES) html += '<span class="more">… แสดง ' + fmtN(SHOW_LINES) + ' บรรทัดแรก คัดลอกหรือดาวน์โหลดเพื่อดูทั้งหมด</span>';
    out.innerHTML = html; return;
  }
  h = highlight(text); html = '';
  for (i = 0; i < h.lines.length; i++) html += '<span class="l">' + esc2(h.lines[i]) + '</span>';
  if (h.cut) html += '<span class="more">… แสดง ' + fmtN(SHOW_LINES) + ' บรรทัดแรก คัดลอกหรือดาวน์โหลดเพื่อดูทั้งหมด</span>';
  out.innerHTML = html;
}
function esc2(x) { return x; }

function showErrors(errs) {
  var i, b, strong, n = Math.min(errs.length, 6);
  errBox.textContent = '';
  if (!errs.length) { errBox.hidden = true; return; }
  strong = document.createElement('strong');
  strong.textContent = 'พบจุดที่น่าสงสัย ' + errs.length + ' จุด (ยังจัดรูปแบบให้เท่าที่ทำได้ — คลิกเพื่อไปยังตำแหน่ง)';
  errBox.appendChild(strong);
  for (i = 0; i < n; i++) {
    b = document.createElement('button');
    b.type = 'button'; b.className = 'jsf-eb';
    b.textContent = 'บรรทัด ' + errs[i].line + ' คอลัมน์ ' + errs[i].col + ' — ' + errs[i].msg;
    b.setAttribute('data-i', String(errs[i].i));
    errBox.appendChild(b);
  }
  errBox.hidden = false;
}

function setStatus(msg, ok) { status.textContent = msg || ''; status.className = 'jsf-status' + (ok ? ' ok' : ''); }

function run() {
  var src = inp.value, t0, res, o, diff;
  clearTimeout(timer);
  stIn.textContent = src ? fmtN(lineCount(src)) + ' บรรทัด · ' + fmtN(bytes(src)) + ' ไบต์' : '';
  if (!src.trim()) { raw = ''; out.textContent = ''; stOut.textContent = ''; showErrors([]); setStatus(''); return; }
  if (src.length > MAX) { setStatus('ไฟล์ใหญ่เกิน 3 MB — โปรดแบ่งไฟล์ก่อนใช้งาน', false); return; }
  o = getOpts();
  t0 = (window.performance && performance.now) ? performance.now() : Date.now();
  try { res = F.run(src, o); }
  catch (e) { setStatus('เกิดข้อผิดพลาดภายใน: ' + (e && e.message ? e.message : e), false); return; }
  raw = res.out;
  render(raw);
  showErrors(res.errs);
  diff = bytes(src) ? Math.round((bytes(raw) - bytes(src)) * 1000 / bytes(src)) / 10 : 0;
  stOut.textContent = fmtN(lineCount(raw)) + ' บรรทัด · ' + fmtN(bytes(raw)) + ' ไบต์ (' + (diff > 0 ? '+' : '') + diff + '%)';
  setStatus((res.errs.length ? 'เสร็จแล้ว แต่มีจุดน่าสงสัย' : 'เสร็จแล้ว') + ' · ' + Math.max(1, Math.round(((window.performance && performance.now) ? performance.now() : Date.now()) - t0)) + ' ms', !res.errs.length);
}
function schedule() {
  clearTimeout(timer);
  if (!$('jsf-live').checked) return;
  timer = setTimeout(run, inp.value.length > 200000 ? 700 : 250);
}
function setInput(v, name) {
  hist.push(inp.value); if (hist.length > 20) hist.shift();
  undoBtn.disabled = false;
  inp.value = v; fname = name || '';
  run();
}

function readFile(f) {
  if (!f) return;
  if (f.size > MAX) { setStatus('ไฟล์ใหญ่เกิน 3 MB', false); return; }
  function done(txt) { setInput(String(txt), f.name); }
  if (f.text) { f.text().then(done, function () { setStatus('อ่านไฟล์ไม่สำเร็จ', false); }); }
  else {
    var r = new FileReader();
    r.onload = function () { done(r.result); };
    r.onerror = function () { setStatus('อ่านไฟล์ไม่สำเร็จ', false); };
    r.readAsText(f);
  }
}
function copyText(txt, btn) {
  var old = btn.textContent;
  function ok() { btn.textContent = 'คัดลอกแล้ว ✓'; setTimeout(function () { btn.textContent = old; }, 1500); }
  function fallback() {
    var ta = document.createElement('textarea');
    ta.value = txt; ta.style.position = 'fixed'; ta.style.opacity = '0';
    document.body.appendChild(ta); ta.select();
    try { if (document.execCommand('copy')) ok(); } catch (e) { /* ignore */ }
    document.body.removeChild(ta);
  }
  if (navigator.clipboard && navigator.clipboard.writeText) navigator.clipboard.writeText(txt).then(ok, fallback); else fallback();
}
function download() {
  if (!raw) return;
  var min = $('jsf-mode').value === 'minify', name = 'formatted.js', m;
  if (fname) {
    m = /^(.*?)(?:\.min)?\.(js|mjs|cjs|json|txt)$/i.exec(fname);
    name = m ? m[1] + (min ? '.min.' : '.') + (m[2] === 'txt' ? 'js' : m[2]) : fname + (min ? '.min.js' : '.js');
  } else if (min) name = 'minified.min.js';
  var blob = new Blob([raw], { type: 'text/javascript;charset=utf-8' }), a = document.createElement('a');
  a.href = URL.createObjectURL(blob); a.download = name;
  document.body.appendChild(a); a.click(); document.body.removeChild(a);
  setTimeout(function () { URL.revokeObjectURL(a.href); }, 2000);
}

inp.addEventListener('input', function () { schedule(); stIn.textContent = inp.value ? fmtN(lineCount(inp.value)) + ' บรรทัด' : ''; });
inp.addEventListener('keydown', function (e) { if ((e.ctrlKey || e.metaKey) && e.key === 'Enter') { e.preventDefault(); run(); } });
inp.addEventListener('dragover', function (e) { e.preventDefault(); inp.classList.add('jsf-drag'); });
inp.addEventListener('dragleave', function () { inp.classList.remove('jsf-drag'); });
inp.addEventListener('drop', function (e) {
  e.preventDefault(); inp.classList.remove('jsf-drag');
  if (e.dataTransfer && e.dataTransfer.files && e.dataTransfer.files[0]) readFile(e.dataTransfer.files[0]);
});
$('jsf-file').addEventListener('change', function () { readFile(this.files && this.files[0]); this.value = ''; });
$('jsf-run').addEventListener('click', run);
$('jsf-copy').addEventListener('click', function () { if (raw) copyText(raw, this); });
$('jsf-dl').addEventListener('click', download);
$('jsf-reuse').addEventListener('click', function () { if (raw) setInput(raw, fname); });
$('jsf-clear').addEventListener('click', function () { if (inp.value) setInput('', ''); inp.focus(); });
undoBtn.addEventListener('click', function () {
  if (!hist.length) return;
  inp.value = hist.pop(); undoBtn.disabled = !hist.length; run();
});
$('jsf-ex1').addEventListener('click', function () { setInput(EX[0], ''); $('jsf-idiom').checked = true; saveOpts(); run(); });
$('jsf-ex2').addEventListener('click', function () { setInput(EX[1], ''); $('jsf-expand').checked = true; saveOpts(); run(); });
$('jsf-ex3').addEventListener('click', function () { setInput(EX[2], ''); run(); });
errBox.addEventListener('click', function (e) {
  var b = e.target, i;
  if (!b || !b.getAttribute) return;
  i = parseInt(b.getAttribute('data-i'), 10);
  if (isNaN(i)) return;
  inp.focus(); inp.setSelectionRange(i, Math.min(i + 1, inp.value.length));
});
function onOpt() { saveOpts(); if (inp.value.trim()) run(); }
(function () {
  var i;
  for (i = 0; i < CTL.length; i++) $('jsf-' + CTL[i]).addEventListener('change', onOpt);
  for (i = 0; i < CHK.length; i++) $('jsf-' + CHK[i]).addEventListener('change', onOpt);
})();
loadOpts();
})();
</script>

## วิธีใช้งานเครื่องมือจัดรูปแบบ JavaScript

1. **วางโค้ด** ลงในช่อง "โค้ดต้นฉบับ" หรือกด **เปิดไฟล์ .js** หรือลากไฟล์มาวางในช่องได้เลย
2. **เลือกโหมด** — "จัดรูปแบบ (Beautify)" เพื่อทำให้โค้ดอ่านง่าย หรือ "ย่อโค้ด (Minify)" เพื่อตัดช่องว่างและคอมเมนต์ให้ไฟล์เล็กลง
3. **ปรับตัวเลือก** เช่น การเยื้อง ความกว้างบรรทัด ตำแหน่งวงเล็บปีกกา รูปแบบออบเจ็กต์ เครื่องหมายคำพูด และเซมิโคลอน ผลลัพธ์จะเปลี่ยนทันทีเมื่อเปิด "จัดรูปแบบทันทีขณะพิมพ์" (หรือกด Ctrl+Enter / ปุ่ม "จัดรูปแบบ")
4. **เปิดตัวเลือกเสริม** ตามต้องการ เช่น ลบคอมเมนต์ แปลง `!0` เป็น `true` หรือขยาย `a&&b()` เป็น `if`
5. **ตรวจรายการจุดน่าสงสัย** ถ้ามีวงเล็บไม่ครบหรือสตริงไม่ปิด เครื่องมือจะแสดงบรรทัดและคอลัมน์ คลิกข้อความเพื่อกระโดดไปยังตำแหน่งนั้นในช่องต้นฉบับ
6. **คัดลอกหรือดาวน์โหลด** ผลลัพธ์ ถ้าเปิดมาจากไฟล์ `app.min.js` ชื่อไฟล์ที่ดาวน์โหลดจะเป็น `app.js` ให้อัตโนมัติ และปุ่ม "ใช้ต่อ" ช่วยนำผลลัพธ์กลับมาจัดรูปแบบซ้ำด้วยตัวเลือกอื่น

## ตัวเลือกแต่ละอย่างทำอะไร

| ตัวเลือก | ความหมาย |
| --- | --- |
| การเยื้อง | จำนวนช่องว่างหรือ Tab ต่อหนึ่งระดับของโค้ด (2 ช่องว่างเป็นที่นิยมในโปรเจกต์ JavaScript) |
| ความกว้างบรรทัด | ถ้าอาร์กิวเมนต์ของฟังก์ชัน อาร์เรย์ หรือออบเจ็กต์ยาวเกินค่านี้ จะถูกแตกเป็นหลายบรรทัด |
| วงเล็บปีกกา | "ท้ายบรรทัดเดียวกัน" คือ `if (a) {` ส่วน "ขึ้นบรรทัดใหม่" วาง `{` ไว้บรรทัดถัดไป |
| ออบเจ็กต์ | "พอดีบรรทัดก็ไม่ขึ้นบรรทัดใหม่" เก็บออบเจ็กต์สั้นๆ ไว้บรรทัดเดียว ส่วน "ขยายทุกอัน" ให้ทุกคีย์อยู่คนละบรรทัด |
| เครื่องหมายคำพูด | แปลงสตริงเป็น `"..."` หรือ `'...'` เฉพาะสตริงที่ไม่มีเครื่องหมายคำพูดอยู่ข้างใน จึงไม่ทำให้ความหมายเปลี่ยน |
| เซมิโคลอน | "เติมให้" จะเพิ่ม `;` ท้ายคำสั่งที่เดิมไม่มี โดยดูจากจุดที่ขึ้นบรรทัดใหม่จริงในโค้ด |
| คงบรรทัดว่างเดิม | เก็บบรรทัดว่างระหว่างกลุ่มคำสั่งไว้ (สูงสุดหนึ่งบรรทัด) |
| ลบคอมเมนต์ | ลบ `//` และ `/* */` ยกเว้นคอมเมนต์ license เช่น `/*! ... */` และ `@license` |
| แปลง `!0` `!1` `void 0` | เปลี่ยนรูปย่อของ minifier กลับเป็น `true` `false` `undefined` |
| ขยาย `a&&b()` | แปลงนิพจน์แบบย่อที่ใช้เป็นคำสั่งให้เป็น `if` / `else` และแยกคำสั่งที่คั่นด้วยคอมมา |
| ถอดรหัส `\xNN` `\uNNNN` | แปลง escape ในสตริงให้เป็นตัวอักษร ASCII ที่อ่านได้ เช่น `"\x68\x69"` เป็น `"hi"` |

## อธิบายศัพท์ที่ควรรู้

- **JavaScript** — ภาษาโปรแกรมที่ทำงานในเบราว์เซอร์และบนเซิร์ฟเวอร์ (Node.js) ใช้สร้างความเคลื่อนไหวและการโต้ตอบบนเว็บ
- **Beautify / Format (จัดรูปแบบ)** — จัดช่องว่าง การเยื้อง และการขึ้นบรรทัดใหม่ให้โค้ดอ่านง่าย โดยไม่เปลี่ยนการทำงาน
- **Minify (ย่อโค้ด)** — ตัดช่องว่าง บรรทัด และคอมเมนต์ที่ไม่จำเป็นเพื่อให้ไฟล์เล็กลงและโหลดเร็วขึ้น
- **min.js** — ชื่อไฟล์ธรรมเนียมของโค้ดที่ผ่านการย่อแล้ว เช่น `jquery.min.js`
- **Obfuscate (ทำให้อ่านยาก)** — เปลี่ยนโค้ดให้ตั้งใจอ่านยาก เช่น เปลี่ยนชื่อตัวแปรเป็น `_0x1a2b` เพื่อซ่อนตรรกะ ต่างจาก Minify ที่เน้นลดขนาด
- **Source map** — ไฟล์ `.map` ที่จับคู่โค้ดที่ย่อกลับไปยังชื่อและตำแหน่งในซอร์สเดิม ถ้าไม่มีไฟล์นี้ ชื่อตัวแปรเดิมจะกู้คืนไม่ได้
- **การเยื้อง (Indentation)** — การเว้นระยะหน้าบรรทัดเพื่อแสดงว่าโค้ดอยู่ในบล็อกชั้นไหน
- **ความกว้างบรรทัด (Print width)** — จำนวนตัวอักษรสูงสุดที่ต้องการต่อหนึ่งบรรทัด ใช้ตัดสินใจว่าจะแตกบรรทัดหรือไม่
- **รูปแบบวงเล็บปีกกา (Brace style)** — ตำแหน่งของ `{` โดยวางท้ายบรรทัดเดียวกัน (แบบ K&R) หรือขึ้นบรรทัดใหม่ (แบบ Allman)
- **ASI (Automatic Semicolon Insertion)** — กลไกที่ JavaScript เติม `;` ให้เองเมื่อขึ้นบรรทัดใหม่ เครื่องมือนี้เก็บการขึ้นบรรทัดที่มีผลต่อความหมายไว้เสมอ เช่น หลัง `return`
- **Template literal** — สตริงที่ใช้เครื่องหมาย backtick และแทรกค่าด้วย `${...}` เช่น `` `สวัสดี ${name}` ``
- **Regular expression literal** — รูปแบบค้นหาข้อความที่เขียนระหว่าง `/.../` เช่น `/ab+c/gi`
- **Short-circuit (`&&` และ `||`)** — ตัวดำเนินการที่หยุดประเมินทันทีเมื่อรู้ผลแล้ว minifier มักใช้แทน `if` เช่น `a&&b()` หมายถึง "ถ้า a เป็นจริงให้เรียก b()"
- **Ternary (`? :`)** — นิพจน์เลือกค่าแบบย่อ `เงื่อนไข ? ถ้าจริง : ถ้าเท็จ`
- **Comma operator** — คอมมาที่คั่นหลายนิพจน์ให้ทำต่อเนื่องกัน minifier ใช้แทน `;` เพื่อประหยัดตัวอักษร
- **IIFE** — ฟังก์ชันที่ถูกเรียกทันทีหลังประกาศ เช่น `(function(){ ... })()` หรือ `!function(){ ... }()`
- **Escape sequence** — ลำดับอักขระที่ขึ้นต้นด้วย `\` เช่น `\n` (ขึ้นบรรทัดใหม่) และ `\x41` (ตัว A)
- **License comment** — คอมเมนต์ลิขสิทธิ์ที่ควรเก็บไว้เมื่อย่อโค้ด มักขึ้นต้นด้วย `/*!`

## วิธีอ่านโค้ดที่ถูกย่อ (minified)

| ที่เห็นในโค้ด | ความหมาย |
| --- | --- |
| `!0` และ `!1` | `true` และ `false` (สั้นกว่าสามถึงสี่ตัวอักษร) |
| `void 0` | `undefined` ที่ไม่ถูกแทนที่ด้วยตัวแปรอื่นได้ |
| `a&&b()` | `if (a) b();` |
| `a?b():c()` | `if (a) b(); else c();` |
| `a=1,b(),c()` | คำสั่งสามอย่างต่อเนื่องที่ใช้คอมมาแทนเซมิโคลอน |
| `!function(){...}()` | ฟังก์ชันที่ทำงานทันที (IIFE) เพื่อแยกขอบเขตตัวแปร |
| `e`, `t`, `n` | ชื่อตัวแปรที่ถูกย่อ ไม่มีทางรู้ชื่อเดิมถ้าไม่มี source map |

เปิดตัวเลือก "แปลง `!0` `!1` `void 0`" และ "ขยาย `a&&b()`" ร่วมกับโหมดจัดรูปแบบ เพื่อให้โค้ดที่ย่อกลับมาอ่านง่ายที่สุดเท่าที่ทำได้

## เปรียบเทียบ Beautify, Minify และ Obfuscate

| เรื่อง | Beautify | Minify | Obfuscate |
| --- | --- | --- | --- |
| จุดประสงค์ | อ่านและแก้ไขง่าย | ไฟล์เล็ก โหลดเร็ว | ซ่อนตรรกะ |
| ขนาดไฟล์ | ใหญ่ขึ้น | เล็กลง | มักใหญ่ขึ้น |
| ชื่อตัวแปร | คงเดิม | มักถูกย่อ (ในเครื่องมือย่อเต็มรูปแบบ) | ถูกเปลี่ยนให้สับสน |
| ย้อนกลับได้ไหม | ได้ | ได้บางส่วน (ชื่อเดิมหาย) | ยากมาก |

เครื่องมือนี้ทำโหมดย่อแบบปลอดภัย คือตัดช่องว่างและคอมเมนต์เท่านั้น ไม่เปลี่ยนชื่อตัวแปรหรือรันโค้ด

## ข้อจำกัดที่ควรรู้

- รองรับไวยากรณ์ JavaScript สมัยใหม่ เช่น arrow function, class, template literal, optional chaining และ async/await แต่ **ไม่รองรับ JSX และ TypeScript**
- ไม่สามารถกู้ชื่อตัวแปรเดิมจากโค้ดที่ถูกย่อได้ และไม่ถอดรหัสโค้ดที่ obfuscate ด้วยการรันโค้ด เพราะเครื่องมือนี้ไม่รันโค้ดที่วางเข้ามาเด็ดขาด
- ความกว้างบรรทัดช่วยแตกอาร์กิวเมนต์ อาร์เรย์ และออบเจ็กต์ แต่ไม่ตัดนิพจน์ยาวๆ ที่ต่อด้วย `+` `&&` หรือสตริงยาวๆ
- รับโค้ดได้สูงสุดประมาณ 3 MB และแสดงผลบนหน้าจอสูงสุด 3,000 บรรทัด (คัดลอกและดาวน์โหลดได้ครบทั้งหมด)
- เครื่องมือแจ้งเฉพาะปัญหาโครงสร้าง เช่น วงเล็บไม่ครบ สตริงหรือเทมเพลตไม่ปิด ไม่ใช่ตัวตรวจสอบไวยากรณ์เต็มรูปแบบ หากต้องการตรวจละเอียดควรใช้ ESLint หรือรันในเบราว์เซอร์จริง

## ความเป็นส่วนตัวและความปลอดภัย

โค้ดที่วางจะถูกประมวลผลในเบราว์เซอร์ของคุณเท่านั้น ไม่มีการอัปโหลดไปยังเซิร์ฟเวอร์ และไม่เก็บโค้ดไว้ (เก็บเฉพาะค่าตัวเลือกไว้ในเครื่องคุณเพื่อใช้ครั้งต่อไป) ตรวจสอบได้เองโดยเปิดแท็บ Network ในเครื่องมือนักพัฒนาของเบราว์เซอร์แล้วลองจัดรูปแบบ จะไม่มีคำขอใหม่เกิดขึ้น

## วิธีจัดรูปแบบ JavaScript ด้วยวิธีอื่น

- **Chrome DevTools** — เปิดไฟล์ในแท็บ Sources แล้วกดปุ่ม `{}` (Pretty print) ที่มุมล่างของตัวแก้ไข
- **VS Code** — กด Shift+Alt+F (Windows) หรือ Shift+Option+F (macOS) เพื่อจัดรูปแบบทั้งไฟล์
- **Prettier (บรรทัดคำสั่ง)** — รัน `npx prettier --write app.js` เพื่อจัดรูปแบบไฟล์ตามค่ากำหนดของโปรเจกต์
- **ESLint** — ใช้ตรวจและแก้สไตล์โค้ดอัตโนมัติด้วย `npx eslint --fix app.js`

## คำถามที่พบบ่อย

### การจัดรูปแบบทำให้โค้ดทำงานเปลี่ยนไปหรือไม่?

ไม่เปลี่ยน เครื่องมือเปลี่ยนเฉพาะช่องว่างและการขึ้นบรรทัดใหม่ และเก็บการขึ้นบรรทัดที่ JavaScript ใช้ตัดสินความหมาย เช่น หลัง `return` ไว้เสมอ เฉพาะตัวเลือกเสริม (เช่น ขยาย `a&&b()`) เท่านั้นที่เปลี่ยนรูปโค้ด แต่ความหมายยังเหมือนเดิม

### แปลง min.js กลับเป็นโค้ดเดิมได้ไหม?

ได้เพียงบางส่วน การจัดรูปแบบทำให้โครงสร้างอ่านง่ายขึ้น แต่ชื่อตัวแปรและคอมเมนต์ที่ถูกลบไปแล้วกู้คืนไม่ได้ ยกเว้นคุณมีไฟล์ source map ของโปรเจกต์

### โค้ดที่วางถูกส่งไปเซิร์ฟเวอร์หรือไม่?

ไม่ถูกส่ง ทุกขั้นตอนทำงานในเบราว์เซอร์ของคุณ และเครื่องมือไม่รันโค้ดที่วางเข้ามา จึงใช้กับโค้ดที่ไม่คุ้นเคยหรือโค้ดภายในองค์กรได้อย่างสบายใจ

### รองรับ TypeScript หรือ JSX หรือไม่?

ยังไม่รองรับ เพราะมีไวยากรณ์ที่ไม่ใช่ JavaScript ล้วน ใช้กับ JavaScript (ES2015 ขึ้นไป) และ JSON ที่มีรูปแบบง่ายๆ ได้

### ทำไมมีรายการจุดน่าสงสัยแต่ยังจัดรูปแบบให้?

เครื่องมือพยายามจัดรูปแบบเท่าที่ทำได้ แม้โค้ดจะมีวงเล็บไม่ครบหรือสตริงไม่ปิด รายการนี้ช่วยบอกตำแหน่งที่ควรตรวจก่อนนำไปใช้จริง

### ตัวเลือก "ขยาย a&&b()" ปลอดภัยไหม?

แปลงเฉพาะนิพจน์ที่ใช้เป็นคำสั่งและไม่มีการกำหนดค่าในส่วนเงื่อนไข ถ้าเป็นเนื้อหาของ `if` / `for` / `while` ที่ไม่มีปีกกา เครื่องมือจะใส่ `{ }` ให้เพื่อไม่ให้ความหมายเปลี่ยน ควรทดสอบโค้ดอีกครั้งหลังแปลงเสมอ

### Minify ต่างจาก Obfuscate อย่างไร?

Minify มุ่งลดขนาดไฟล์ ส่วน Obfuscate มุ่งทำให้อ่านยากเพื่อซ่อนตรรกะ เครื่องมือนี้ย่อโค้ดแบบปลอดภัยโดยไม่เปลี่ยนชื่อตัวแปร

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[
{"@type":"Question","name":"การจัดรูปแบบทำให้โค้ดทำงานเปลี่ยนไปหรือไม่?","acceptedAnswer":{"@type":"Answer","text":"ไม่เปลี่ยน เครื่องมือเปลี่ยนเฉพาะช่องว่างและการขึ้นบรรทัดใหม่ และเก็บการขึ้นบรรทัดที่ JavaScript ใช้ตัดสินความหมาย เช่น หลัง return ไว้เสมอ เฉพาะตัวเลือกเสริมเท่านั้นที่เปลี่ยนรูปโค้ด แต่ความหมายยังเหมือนเดิม"}},
{"@type":"Question","name":"แปลง min.js กลับเป็นโค้ดเดิมได้ไหม?","acceptedAnswer":{"@type":"Answer","text":"ได้เพียงบางส่วน การจัดรูปแบบทำให้โครงสร้างอ่านง่ายขึ้น แต่ชื่อตัวแปรและคอมเมนต์ที่ถูกลบไปแล้วกู้คืนไม่ได้ ยกเว้นคุณมีไฟล์ source map ของโปรเจกต์"}},
{"@type":"Question","name":"โค้ดที่วางถูกส่งไปเซิร์ฟเวอร์หรือไม่?","acceptedAnswer":{"@type":"Answer","text":"ไม่ถูกส่ง ทุกขั้นตอนทำงานในเบราว์เซอร์ของคุณ และเครื่องมือไม่รันโค้ดที่วางเข้ามา"}},
{"@type":"Question","name":"รองรับ TypeScript หรือ JSX หรือไม่?","acceptedAnswer":{"@type":"Answer","text":"ยังไม่รองรับ เพราะมีไวยากรณ์ที่ไม่ใช่ JavaScript ล้วน ใช้กับ JavaScript ES2015 ขึ้นไป และ JSON ที่มีรูปแบบง่ายๆ ได้"}},
{"@type":"Question","name":"ทำไมมีรายการจุดน่าสงสัยแต่ยังจัดรูปแบบให้?","acceptedAnswer":{"@type":"Answer","text":"เครื่องมือพยายามจัดรูปแบบเท่าที่ทำได้ แม้โค้ดจะมีวงเล็บไม่ครบหรือสตริงไม่ปิด รายการนี้ช่วยบอกตำแหน่งที่ควรตรวจก่อนนำไปใช้จริง"}},
{"@type":"Question","name":"ตัวเลือกขยาย a&&b() ปลอดภัยไหม?","acceptedAnswer":{"@type":"Answer","text":"แปลงเฉพาะนิพจน์ที่ใช้เป็นคำสั่งและไม่มีการกำหนดค่าในส่วนเงื่อนไข ถ้าเป็นเนื้อหาของ if, for หรือ while ที่ไม่มีปีกกา เครื่องมือจะใส่ปีกกาให้เพื่อไม่ให้ความหมายเปลี่ยน ควรทดสอบโค้ดอีกครั้งหลังแปลงเสมอ"}},
{"@type":"Question","name":"Minify ต่างจาก Obfuscate อย่างไร?","acceptedAnswer":{"@type":"Answer","text":"Minify มุ่งลดขนาดไฟล์ ส่วน Obfuscate มุ่งทำให้อ่านยากเพื่อซ่อนตรรกะ เครื่องมือนี้ย่อโค้ดแบบปลอดภัยโดยไม่เปลี่ยนชื่อตัวแปร"}}
]}
</script>