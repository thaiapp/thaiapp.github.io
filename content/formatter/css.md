---
title: จัดรูปแบบ CSS ออนไลน์ ฟรี
h1: จัดรูปแบบ CSS
description: จัดรูปแบบ CSS ออนไลน์ฟรี ทำให้โค้ดอ่านง่ายในคลิกเดียว ย่อไฟล์ เรียงคุณสมบัติ ตรวจข้อผิดพลาด เทียบ Diff แปลงสี ใช้ได้ทั้งมือถือและคอม ไม่ต้องสมัครสมาชิก
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-11-29T09:00:00+07:00'
weight: 177
tool: true
topic: dev
appCategory: DeveloperApplication
keywords:
- จัดรูปแบบ CSS
- จัดรูปแบบ CSS ออนไลน์
- เครื่องมือนักพัฒนา
---

<style>
.cf{--cf-b:rgba(127,127,127,.38);--cf-bg:rgba(127,127,127,.09);--cf-ac:#2563eb;--cf-ok:#15803d;--cf-warn:#b45309;--cf-err:#b91c1c;--cf-mute:#6b7280;--cf-c:#6b7280;--cf-s:#047857;--cf-a:#7c3aed;--cf-n:#c2410c;--cf-p:#1d4ed8;--cf-h:#0e7490;--cf-i:#b91c1c;margin:1rem 0 2rem;color:inherit;font:inherit}
.cf[data-t="dark"]{--cf-ac:#60a5fa;--cf-ok:#4ade80;--cf-warn:#fbbf24;--cf-err:#f87171;--cf-mute:#9ca3af;--cf-c:#9ca3af;--cf-s:#34d399;--cf-a:#c4b5fd;--cf-n:#fdba74;--cf-p:#93c5fd;--cf-h:#67e8f9;--cf-i:#fca5a5}
.cf *{box-sizing:border-box}
.cf button,.cf select,.cf input[type="text"]{font:inherit;font-size:.92rem;color:inherit;background:var(--cf-bg);border:1px solid var(--cf-b);border-radius:8px;padding:.4rem .75rem;cursor:pointer;margin:0}
.cf button:hover:not(:disabled){border-color:var(--cf-ac)}
.cf button:focus-visible,.cf select:focus-visible,.cf textarea:focus-visible,.cf input:focus-visible,.cf summary:focus-visible{outline:2px solid var(--cf-ac);outline-offset:2px}
.cf select:disabled,.cf input:disabled{opacity:.45;cursor:not-allowed}
.cf .cf-pri{background:var(--cf-ac);border-color:var(--cf-ac);color:#fff}
.cf[data-t="dark"] .cf-pri{color:#0b1220}
.cf-row{display:flex;flex-wrap:wrap;gap:.5rem;align-items:center;margin-bottom:.75rem}
.cf-note,.cf-mute{color:var(--cf-mute);font-size:.88rem}
.cf-opts{border:1px solid var(--cf-b);border-radius:10px;padding:.75rem;margin:0 0 1rem;display:grid;grid-template-columns:repeat(auto-fill,minmax(190px,1fr));gap:.6rem .9rem}
.cf-opts legend{padding:0 .4rem;font-size:.9rem}
.cf-o{display:flex;flex-direction:column;gap:.25rem;font-size:.85rem}
.cf-o select{width:100%}
.cf-o.cf-ck{flex-direction:row;align-items:center;gap:.5rem;align-self:end;padding-bottom:.35rem}
.cf-io{display:grid;grid-template-columns:minmax(0,1fr);gap:1rem}
@media (min-width:960px){
.cf-io{grid-template-columns:minmax(0,1fr) minmax(0,1fr)}
}
.cf-pane{min-width:0}
.cf-h{display:block;font-weight:600;margin-bottom:.4rem}
.cf textarea{width:100%;min-height:400px;max-height:560px;resize:vertical;font:13px/1.55 ui-monospace,SFMono-Regular,Menlo,Consolas,"Liberation Mono",monospace;white-space:pre;overflow:auto;background:transparent;color:inherit;border:1px solid var(--cf-b);border-radius:10px;padding:.75rem;tab-size:2;margin:0}
.cf textarea.cf-drag{border-color:var(--cf-ac);background:var(--cf-bg)}
.cf-tabs{display:flex;flex-wrap:wrap;gap:.3rem;margin-bottom:.5rem}
.cf .cf-tab[aria-selected="true"]{background:var(--cf-ac);border-color:var(--cf-ac);color:#fff}
.cf[data-t="dark"] .cf-tab[aria-selected="true"]{color:#0b1220}
.cf-bd{opacity:.85;font-size:.85em}
.cf-bd-err{color:var(--cf-err);font-weight:700}
.cf-cw{display:flex;border:1px solid var(--cf-b);border-radius:10px;overflow:auto;min-height:400px;max-height:560px}
.cf-gut,.cf pre.cf-code{font:13px/1.55 ui-monospace,SFMono-Regular,Menlo,Consolas,"Liberation Mono",monospace;margin:0;padding:.75rem 0;background:transparent;border:0;border-radius:0;color:inherit;white-space:pre;overflow:visible}
.cf-gut{flex:none;padding-left:.6rem;padding-right:.6rem;text-align:right;color:var(--cf-mute);border-right:1px solid var(--cf-b);user-select:none}
.cf pre.cf-code{flex:1 0 auto;padding-left:.75rem;padding-right:.75rem;tab-size:2}
.cf pre.cf-code code{font:inherit;background:transparent;padding:0;color:inherit}
.t-c{color:var(--cf-c);font-style:italic}
.t-s{color:var(--cf-s)}
.t-a{color:var(--cf-a)}
.t-i{color:var(--cf-i);font-weight:600}
.t-h{color:var(--cf-h)}
.t-n{color:var(--cf-n)}
.t-p{color:var(--cf-p)}
.t-mute{color:var(--cf-mute)}
.cf-sw{display:inline-block;width:.8em;height:.8em;margin-right:.3em;border:1px solid var(--cf-b);border-radius:2px;vertical-align:-.1em}
.cf-panel{min-height:400px}
.cf-panel[hidden]{display:none}
.cf-issues{list-style:none;margin:0;padding:0;max-height:560px;overflow:auto}
.cf-i{padding:.45rem .6rem;border:1px solid var(--cf-b);border-left-width:4px;border-radius:6px;margin-bottom:.4rem;font-size:.92rem;overflow-wrap:anywhere}
.cf-i-error{border-left-color:var(--cf-err)}
.cf-i-warn{border-left-color:var(--cf-warn)}
.cf-i-info{border-left-color:var(--cf-ac)}
.cf-lv{font-weight:700;margin-right:.3rem}
.cf-i-error .cf-lv{color:var(--cf-err)}
.cf-i-warn .cf-lv{color:var(--cf-warn)}
.cf-i-info .cf-lv{color:var(--cf-ac)}
.cf-ln{color:var(--cf-mute);margin-right:.4rem}
.cf-ok{color:var(--cf-ok);font-weight:600}
.cf-stats{display:grid;grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:.5rem;margin:0}
.cf-stats div{border:1px solid var(--cf-b);border-radius:8px;padding:.5rem .7rem}
.cf-stats dt{font-size:.82rem;color:var(--cf-mute);margin:0}
.cf-stats dd{font-size:1.1rem;font-weight:600;margin:.1rem 0 0}
.cf-diff{border:1px solid var(--cf-b);border-radius:10px;overflow:auto;max-height:560px;font:13px/1.55 ui-monospace,SFMono-Regular,Menlo,Consolas,monospace}
.cf-d{display:flex;white-space:pre;min-width:max-content}
.cf-dm{flex:none;width:1.6rem;text-align:center;color:var(--cf-mute);user-select:none}
.cf-add{background:rgba(34,197,94,.17)}
.cf-del{background:rgba(239,68,68,.17)}
.cf-sum{margin:.6rem 0 0;font-size:.9rem;color:var(--cf-mute);min-height:1.3em}
#cf-status{font-size:.88rem;color:var(--cf-ok)}
.cf-color{border:1px solid var(--cf-b);border-radius:10px;padding:.6rem .8rem;margin-top:1rem}
.cf-color summary{cursor:pointer;font-weight:600}
.cf-crow{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:.6rem;margin-top:.7rem;align-items:end}
.cf-crow label{display:flex;flex-direction:column;gap:.25rem;font-size:.85rem}
.cf-crow .cf-cp{display:flex;gap:.3rem}
.cf-crow input[type="text"]{flex:1;min-width:0;cursor:text;font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace}
.cf-big{width:2.4rem;height:2.4rem;border:1px solid var(--cf-b);border-radius:8px;background:transparent;display:block}
@media (prefers-reduced-motion:reduce){
.cf *{transition:none!important;animation:none!important}
}
</style>

<div class="cf" id="cf-app" data-t="light">
<div class="cf-row">
<button type="button" class="cf-pri" id="cf-open">เปิดไฟล์ CSS</button>
<input type="file" id="cf-file" accept=".css,.scss,.less,.txt,text/css" hidden>
<select id="cf-sample" aria-label="โหลดตัวอย่างโค้ด">
<option value="">ตัวอย่างโค้ด…</option>
<option value="min">CSS ที่ถูกย่อ (Minified)</option>
<option value="messy">CSS ที่มีข้อผิดพลาด</option>
<option value="scss">SCSS แบบซ้อนชั้น</option>
</select>
<button type="button" id="cf-undo">เลิกทำ</button>
<button type="button" id="cf-clear">ล้าง</button>
<span class="cf-note">ประมวลผลในเบราว์เซอร์ ไม่มีการอัปโหลดโค้ดของคุณ</span>
</div>
<fieldset class="cf-opts">
<legend>ตัวเลือก</legend>
<label class="cf-o"><span>โหมด</span><select id="cf-mode"><option value="pretty">จัดรูปแบบ (Beautify)</option><option value="min">ย่อขนาด (Minify)</option></select></label>
<label class="cf-o"><span>การเยื้อง (Indent)</span><select id="cf-indent"><option value="2">2 ช่องว่าง</option><option value="4">4 ช่องว่าง</option><option value="tab">Tab</option></select></label>
<label class="cf-o"><span>ตำแหน่งวงเล็บปีกกา</span><select id="cf-brace"><option value="same">บรรทัดเดียวกัน</option><option value="new">ขึ้นบรรทัดใหม่</option></select></label>
<label class="cf-o"><span>เรียงคุณสมบัติ (Property)</span><select id="cf-sort"><option value="none">ไม่เรียง</option><option value="alpha">A–Z</option><option value="group">ตามกลุ่มการใช้งาน</option></select></label>
<label class="cf-o"><span>คอมเมนต์</span><select id="cf-comments"><option value="keep">เก็บไว้</option><option value="remove">ลบ (ยกเว้น /*! */)</option></select></label>
<label class="cf-o"><span>รหัสสี HEX</span><select id="cf-hex"><option value="keep">ตามเดิม</option><option value="lower">ตัวพิมพ์เล็ก</option><option value="upper">ตัวพิมพ์ใหญ่</option></select></label>
<label class="cf-o"><span>เครื่องหมายคำพูด</span><select id="cf-quote"><option value="keep">ตามเดิม</option><option value="double">เครื่องหมายคู่ "</option><option value="single">เครื่องหมายเดี่ยว '</option></select></label>
<label class="cf-o cf-ck"><input type="checkbox" id="cf-blank" checked><span>เว้นบรรทัดระหว่างกฎ</span></label>
<label class="cf-o cf-ck"><input type="checkbox" id="cf-wrap" checked><span>ตัดบรรทัดยาว (เกิน 120 ตัวอักษร)</span></label>
<label class="cf-o cf-ck"><input type="checkbox" id="cf-scss"><span>โหมด SCSS/LESS พื้นฐาน</span></label>
</fieldset>
<div class="cf-io">
<div class="cf-pane">
<label class="cf-h" for="cf-in">CSS ต้นฉบับ</label>
<textarea id="cf-in" spellcheck="false" autocomplete="off" autocapitalize="off" wrap="off" placeholder="วางหรือพิมพ์ CSS ที่นี่ หรือลากไฟล์ .css มาวางได้เลย"></textarea>
</div>
<div class="cf-pane">
<div class="cf-tabs" role="tablist" aria-label="มุมมองผลลัพธ์">
<button type="button" class="cf-tab" role="tab" data-tab="out" aria-selected="true">ผลลัพธ์</button>
<button type="button" class="cf-tab" role="tab" data-tab="diff" aria-selected="false">เปรียบเทียบ (Diff)</button>
<button type="button" class="cf-tab" role="tab" data-tab="lint" aria-selected="false">ตรวจสอบ <span id="cf-badge" class="cf-bd"></span></button>
<button type="button" class="cf-tab" role="tab" data-tab="stats" aria-selected="false">สถิติ</button>
</div>
<div class="cf-panel" id="cf-p-out" role="tabpanel"><div class="cf-cw"><div class="cf-gut" id="cf-gut" aria-hidden="true"></div><pre class="cf-code" tabindex="0"><code id="cf-out-code"><span class="t-mute">ผลลัพธ์จะแสดงที่นี่</span></code></pre></div></div>
<div class="cf-panel" id="cf-p-diff" role="tabpanel" hidden></div>
<div class="cf-panel" id="cf-p-lint" role="tabpanel" hidden></div>
<div class="cf-panel" id="cf-p-stats" role="tabpanel" hidden></div>
</div>
</div>
<div class="cf-row" style="margin-top:.8rem">
<button type="button" class="cf-pri" id="cf-copy">คัดลอกผลลัพธ์</button>
<button type="button" id="cf-dl">ดาวน์โหลดไฟล์</button>
<button type="button" id="cf-share">คัดลอกลิงก์แชร์</button>
<button type="button" id="cf-swap">ใช้ผลลัพธ์เป็นต้นฉบับ</button>
<span id="cf-status" role="status" aria-live="polite"></span>
</div>
<p class="cf-sum" id="cf-sum"></p>
<details class="cf-color">
<summary>ตัวแปลงสี (HEX / RGB / HSL)</summary>
<div class="cf-crow">
<label>ป้อนค่าสี<input type="text" id="cf-color-in" placeholder="#3b82f6 หรือ rgb(59, 130, 246)" autocomplete="off" spellcheck="false"></label>
<div class="cf-big" id="cf-color-sw" aria-hidden="true"></div>
<label>HEX<span class="cf-cp"><input type="text" id="cf-color-hex" readonly><button type="button" data-copy="cf-color-hex">คัดลอก</button></span></label>
<label>RGB<span class="cf-cp"><input type="text" id="cf-color-rgb" readonly><button type="button" data-copy="cf-color-rgb">คัดลอก</button></span></label>
<label>HSL<span class="cf-cp"><input type="text" id="cf-color-hsl" readonly><button type="button" data-copy="cf-color-hsl">คัดลอก</button></span></label>
</div>
<p class="cf-note" id="cf-color-msg">รองรับ HEX, rgb() และ hsl()</p>
</details>
</div>

<script>
(function (root) {
  'use strict';
  /* ============ ตัวช่วยพื้นฐาน ============ */
  var PROT = /("(?:[^"\\\n]|\\.)*"|'(?:[^'\\\n]|\\.)*'|url\((?!\s*["'])[^)]*\))/i;
  var HEX = /#(?:[0-9a-f]{8}|[0-9a-f]{6}|[0-9a-f]{4}|[0-9a-f]{3})\b/gi;
  var VENDOR = /^-(webkit|moz|ms|o)-/;
  var KNOWN_AT = /^@(-\w+-)?(media|supports|import|charset|font-face|keyframes|namespace|page|layer|container|property|counter-style|starting-style|scope)$/i;
  var SPECIAL = '/"\'();{}#';
  var GROUP_RE = [
    /^(display|position|top|right|bottom|left|inset|z-index|float|clear|visibility|overflow|isolation|flex|grid|gap|row-gap|column-gap|order|align|justify|place|columns?|container)\b/,
    /^(box-sizing|width|min-width|max-width|height|min-height|max-height|aspect-ratio|margin|padding|border|outline)\b/,
    /^(font|line-height|letter-spacing|word|white-space|text|color|vertical-align|list-style|content|quotes|hyphens|tab-size|writing-mode|direction)\b/,
    /^(background|opacity|box-shadow|filter|backdrop-filter|mix-blend-mode|transform|transition|animation|cursor|pointer-events|user-select|will-change|appearance|resize|fill|stroke|clip-path|mask)\b/
  ];
  var DEFAULTS = {
    mode: 'pretty', indent: '  ', brace: 'same', sort: 'none', blank: true,
    comments: 'keep', hex: 'keep', quote: 'keep', wrap: true, scss: false
  };
  function rep(s, n) {
    var r = '';
    while (n-- > 0) { r += s; }
    return r;
  }
  function esc(s) {
    return String(s).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
  }
  function clip(s) {
    s = s.replace(/\s+/g, ' ');
    return s.length > 40 ? s.slice(0, 40) + '…' : s;
  }
  function visLen(s) {
    return s.replace(/\t/g, '    ').length;
  }
  function byteLen(s) {
    if (typeof TextEncoder !== 'undefined') { return new TextEncoder().encode(s).length; }
    return s.length;
  }
  function mapPlain(text, fn) {
    var p = text.split(PROT), k;
    for (k = 0; k < p.length; k += 2) { p[k] = fn(p[k]); }
    return p.join('');
  }
  function stripC(text) {
    return mapPlain(text, function (s) { return s.replace(/\/\*[\s\S]*?\*\//g, ''); });
  }
  function fixQuotes(text, mode) {
    var want, other, p, k, s;
    if (mode !== 'single' && mode !== 'double') { return text; }
    want = mode === 'single' ? "'" : '"';
    other = want === "'" ? '"' : "'";
    p = text.split(PROT);
    for (k = 1; k < p.length; k += 2) {
      s = p[k];
      if (s.charAt(0) === other && s.indexOf(want) === -1) {
        p[k] = want + s.slice(1, -1) + want;
      }
    }
    return p.join('');
  }
  function fixHex(s, mode) {
    if (mode !== 'lower' && mode !== 'upper') { return s; }
    return s.replace(HEX, function (m) { return mode === 'lower' ? m.toLowerCase() : m.toUpperCase(); });
  }
  function fixAtName(n) {
    return KNOWN_AT.test(n) ? n.toLowerCase() : n;
  }
  /* แยกสตริงตามตัวคั่นระดับบนสุด (ไม่นับใน () [] สตริง คอมเมนต์) */
  function splitTop(text, ch) {
    var out = [], depth = 0, cur = '', q = '', i, c, j;
    for (i = 0; i < text.length; i++) {
      c = text.charAt(i);
      if (q) {
        cur += c;
        if (c === '\\') { i++; cur += text.charAt(i); }
        else if (c === q) { q = ''; }
        continue;
      }
      if (c === '/' && text.charAt(i + 1) === '*') {
        j = text.indexOf('*/', i + 2);
        j = j < 0 ? text.length : j + 2;
        cur += text.slice(i, j);
        i = j - 1;
        continue;
      }
      if (c === '"' || c === "'") { q = c; cur += c; continue; }
      if (c === '(' || c === '[') { depth++; }
      else if (c === ')' || c === ']') { depth = depth > 0 ? depth - 1 : 0; }
      if (c === ch && depth === 0) { out.push(cur); cur = ''; continue; }
      cur += c;
    }
    out.push(cur);
    return out;
  }
  /* ============ ตัวจัดรูป selector / value / prelude ============ */
  function normOneSel(s, o) {
    var out = '', depth = 0, i = 0, n = s.length, c, j, last;
    var comb = o.compact ? '' : ' ';
    if (o.strip) { s = stripC(s); n = s.length; }
    while (i < n) {
      c = s.charAt(i);
      if (c === '"' || c === "'") {
        j = i + 1;
        while (j < n && s.charAt(j) !== c) {
          if (s.charAt(j) === '\\') { j++; }
          j++;
        }
        out += s.slice(i, j + 1);
        i = j + 1;
        continue;
      }
      if (c === '/' && s.charAt(i + 1) === '*') {
        j = s.indexOf('*/', i + 2);
        j = j < 0 ? n : j + 2;
        out += s.slice(i, j);
        i = j;
        continue;
      }
      if (/\s/.test(c)) {
        while (i < n && /\s/.test(s.charAt(i))) { i++; }
        last = out.charAt(out.length - 1);
        if (out && last !== ' ' && last !== '(' && last !== '[') { out += ' '; }
        continue;
      }
      if (c === ',') {
        out = out.replace(/ $/, '') + ',' + (o.compact ? '' : ' ');
        i++;
        while (i < n && /\s/.test(s.charAt(i))) { i++; }
        continue;
      }
      if ((c === ')' || c === ']') && out.charAt(out.length - 1) === ' ') { out = out.slice(0, -1); }
      if (c === '(' || c === '[') { depth++; }
      else if (c === ')' || c === ']') { if (depth > 0) { depth--; } }
      if (depth === 0 && (c === '>' || c === '+' || c === '~')) {
        out = out.replace(/ $/, '');
        out += comb + c + comb;
        i++;
        while (i < n && /\s/.test(s.charAt(i))) { i++; }
        continue;
      }
      out += c;
      i++;
    }
    return fixQuotes(out, o.quote).trim();
  }
  function selList(sel, o) {
    var parts = splitTop(sel, ','), res = [], k, s;
    for (k = 0; k < parts.length; k++) {
      s = normOneSel(parts[k], o);
      if (s) { res.push(s); }
    }
    return res;
  }
  function normValue(v, o) {
    var parts, k, s, out;
    if (o.strip) { v = stripC(v); }
    parts = v.split(PROT);
    for (k = 0; k < parts.length; k += 2) {
      s = parts[k].replace(/\s+/g, ' ');
      s = s.replace(/ ?, ?/g, o.compact ? ',' : ', ');
      s = s.replace(/ ?! ?important/gi, o.compact ? '!important' : ' !important');
      s = fixHex(s, o.hex);
      parts[k] = s;
    }
    out = parts.join('');
    out = fixQuotes(out, o.quote);
    return out.trim();
  }
  function normPrelude(name, p, o) {
    var parts, k, s, lname = name.toLowerCase();
    var cond = /^@(media|supports|container)$/.test(lname);
    if (o.strip) { p = stripC(p); }
    parts = p.split(PROT);
    for (k = 0; k < parts.length; k += 2) {
      s = parts[k].replace(/\s+/g, ' ');
      s = s.replace(/ ?, ?/g, o.compact ? ',' : ', ');
      s = s.replace(/\( /g, '(').replace(/ \)/g, ')');
      s = s.replace(/\([^()]*\)/g, function (m) {
        return m.replace(/\s*:\s*/g, o.compact ? ':' : ': ');
      });
      if (cond) { s = s.replace(/\b(and|or|not|only)\(/gi, '$1 ('); }
      parts[k] = s;
    }
    p = parts.join('').trim();
    if (lname !== '@charset') { p = fixQuotes(p, o.quote); }
    return p;
  }
  function atHead(name, rest, o) {
    var nm = fixAtName(name);
    rest = rest.trim();
    if (rest.charAt(0) === ':') { return nm + ': ' + normValue(rest.slice(1), o); }
    rest = normPrelude(name, rest, o);
    return rest ? nm + ' ' + rest : nm;
  }
  function propName(p) {
    p = p.trim();
    if (p.indexOf('--') === 0 || /^[$@]/.test(p)) { return p; }
    return p.toLowerCase();
  }
  /* ============ ตัวอ่านโครงสร้าง CSS ============ */
  function parse(src, o) {
    var n = src.length, i = 0, errs = [], starts = [0], z;
    for (z = 0; z < n; z++) {
      if (src.charCodeAt(z) === 10) { starts.push(z + 1); }
    }
    function lineOf(pos) {
      var lo = 0, hi = starts.length - 1, mid;
      while (lo < hi) {
        mid = (lo + hi + 1) >> 1;
        if (starts[mid] <= pos) { lo = mid; } else { hi = mid - 1; }
      }
      return lo + 1;
    }
    function err(level, pos, msg) {
      errs.push({ level: level, line: lineOf(pos), msg: msg });
    }
    function parseList(isTop, openPos) {
      var nodes = [], buf = '', bs = -1, paren = 0, parenPos = 0, prevEnd = -1;
      var c, j, d, e, text, m, head, hpos, kids, dp;
      function add(s, pos) {
        var mm;
        if (bs < 0) {
          mm = /\S/.exec(s);
          if (!mm) { return; }
          bs = pos + mm.index;
          s = s.slice(mm.index);
        }
        buf += s;
      }
      function stmt() {
        var t = buf.trim(), pos = bs < 0 ? i : bs, idx;
        buf = '';
        bs = -1;
        if (!t) { return; }
        if (t.charAt(0) === '@') { nodes.push({ t: 'atstmt', text: t, pos: pos }); return; }
        idx = t.indexOf(':');
        if (idx < 1) {
          err('error', pos, 'ไม่พบเครื่องหมาย : ในการประกาศ "' + clip(t) + '"');
          nodes.push({ t: 'raw', text: t, pos: pos });
          return;
        }
        nodes.push({ t: 'decl', prop: t.slice(0, idx).trim(), val: t.slice(idx + 1).trim(), pos: pos });
      }
      function pushComment(txt, pos) {
        nodes.push({
          t: 'comment', text: txt, pos: pos,
          inline: nodes.length > 0 && prevEnd >= 0 && txt.indexOf('\n') < 0 && src.slice(prevEnd, pos).indexOf('\n') < 0
        });
      }
      while (i < n) {
        c = src.charAt(i);
        if (c === '/' && src.charAt(i + 1) === '*') {
          j = src.indexOf('*/', i + 2);
          if (j < 0) {
            err('error', i, 'คอมเมนต์ที่เริ่มด้วย /* ไม่ได้ปิดด้วย */');
            text = src.slice(i);
            j = n;
          } else {
            text = src.slice(i, j + 2);
            j += 2;
          }
          if (buf === '') { pushComment(text, i); prevEnd = j; }
          else { buf += text; }
          i = j;
          continue;
        }
        if (o.scss && c === '/' && src.charAt(i + 1) === '/') {
          j = src.indexOf('\n', i);
          if (j < 0) { j = n; }
          text = src.slice(i, j).replace(/\s+$/, '');
          if (buf === '') { pushComment(text, i); prevEnd = j; }
          else { err('info', i, 'คอมเมนต์ // ที่แทรกกลางคำสั่งถูกลบออก เพื่อไม่ให้โค้ดที่จัดรูปแล้วผิดพลาด'); }
          i = j;
          continue;
        }
        if (c === '"' || c === "'") {
          j = i + 1;
          d = false;
          while (j < n) {
            e = src.charAt(j);
            if (e === '\\') { j += 2; continue; }
            if (e === c) { d = true; break; }
            if (e === '\n') { break; }
            j++;
          }
          if (j > n) { j = n; }
          text = src.slice(i, d ? j + 1 : j);
          if (!d) { err('error', i, 'สตริงที่เริ่มด้วย ' + c + ' ไม่ได้ปิดเครื่องหมายคำพูด'); }
          add(text, i);
          i = d ? j + 1 : j;
          continue;
        }
        if (o.scss && c === '#' && src.charAt(i + 1) === '{') {
          dp = 1;
          j = i + 2;
          while (j < n && dp > 0) {
            d = src.charAt(j);
            if (d === '{') { dp++; }
            else if (d === '}') { dp--; }
            j++;
          }
          add(src.slice(i, j), i);
          i = j;
          continue;
        }
        if (c === '(') {
          if (buf.slice(-3).toLowerCase() === 'url') {
            j = i + 1;
            while (j < n && /\s/.test(src.charAt(j))) { j++; }
            d = src.charAt(j);
            if (d !== '"' && d !== "'") {
              e = src.indexOf(')', j);
              if (e < 0) {
                err('error', i, 'วงเล็บ ( ของ url ไม่ได้ปิดด้วย )');
                e = n - 1;
              }
              add(src.slice(i, e + 1), i);
              i = e + 1;
              continue;
            }
          }
          if (paren === 0) { parenPos = i; }
          paren++;
          add(c, i);
          i++;
          continue;
        }
        if (c === ')') {
          if (paren > 0) { paren--; }
          else { err('warn', i, 'พบ ) เกินมาโดยไม่มี ( คู่กัน'); }
          add(c, i);
          i++;
          continue;
        }
        if (c === ';') {
          if (paren > 0) { add(c, i); i++; continue; }
          stmt();
          i++;
          prevEnd = i;
          continue;
        }
        if (c === '{') {
          if (paren > 0) {
            err('error', parenPos, 'วงเล็บ ( ไม่ได้ปิดด้วย )');
            paren = 0;
          }
          head = buf.trim();
          hpos = bs < 0 ? i : bs;
          buf = '';
          bs = -1;
          j = i;
          i++;
          kids = parseList(false, j);
          m = /^@[\w-]+/.exec(head);
          if (head.charAt(0) === '@') {
            nodes.push({
              t: 'at', name: m ? m[0] : '@', pos: hpos, kids: kids,
              prelude: m ? head.slice(m[0].length).trim() : head.slice(1).trim()
            });
          } else {
            nodes.push({ t: 'rule', sel: head, kids: kids, pos: hpos });
          }
          prevEnd = i;
          continue;
        }
        if (c === '}') {
          if (paren > 0) {
            err('error', parenPos, 'วงเล็บ ( ไม่ได้ปิดด้วย )');
            paren = 0;
          }
          if (isTop) {
            err('error', i, 'พบ } เกินมา (ไม่มี { คู่กัน)');
            buf = '';
            bs = -1;
            i++;
            continue;
          }
          stmt();
          i++;
          return nodes;
        }
        j = i + 1;
        while (j < n && SPECIAL.indexOf(src.charAt(j)) < 0) { j++; }
        add(src.slice(i, j), i);
        i = j;
      }
      if (paren > 0) { err('error', parenPos, 'วงเล็บ ( ไม่ได้ปิดด้วย )'); }
      if (!isTop) { err('error', openPos, 'บล็อกที่เปิดด้วย { ไม่มี } ปิด'); }
      stmt();
      return nodes;
    }
    return { ast: parseList(true, 0), errs: errs, lineOf: lineOf };
  }
  /* ============ เรียงคุณสมบัติ ============ */
  function sortDecls(nodes, mode) {
    var out = [], run = [];
    function flushRun() {
      var dec, k, q, low, m, base, g;
      if (run.length > 1) {
        dec = [];
        for (k = 0; k < run.length; k++) {
          low = run[k].prop.toLowerCase();
          m = VENDOR.exec(low);
          base = m ? low.slice(m[0].length) : low;
          g = 0;
          if (low.indexOf('--') === 0) { g = -1; base = ''; }
          else if (mode === 'group') {
            g = 4;
            for (q = 0; q < GROUP_RE.length; q++) {
              if (GROUP_RE[q].test(base)) { g = q; break; }
            }
          }
          dec.push({ d: run[k], ix: k, g: g, base: base, pre: m ? 0 : 1 });
        }
        dec.sort(function (a, b) {
          if (a.g !== b.g) { return a.g - b.g; }
          if (a.base !== b.base) { return a.base < b.base ? -1 : 1; }
          if (a.pre !== b.pre) { return a.pre - b.pre; }
          return a.ix - b.ix;
        });
        for (k = 0; k < dec.length; k++) { out.push(dec[k].d); }
      } else if (run.length === 1) {
        out.push(run[0]);
      }
      run = [];
    }
    nodes.forEach(function (nd) {
      if (nd.t === 'decl') { run.push(nd); }
      else { flushRun(); out.push(nd); }
    });
    flushRun();
    return out;
  }
  function prep(nodes, o) {
    var out = o.sort === 'none' ? nodes : sortDecls(nodes, o.sort), k;
    for (k = 0; k < out.length; k++) {
      if (out[k].kids) { out[k].kids = prep(out[k].kids, o); }
    }
    return out;
  }
  /* ============ แสดงผลแบบจัดรูป (Beautify) ============ */
  function commentLines(text, ind) {
    var ls = text.split('\n'), min = Infinity, q, w, res, t;
    if (ls.length === 1) { return [ind + text]; }
    for (q = 1; q < ls.length; q++) {
      if (ls[q].trim()) {
        w = /^[ \t]*/.exec(ls[q])[0].length;
        if (w < min) { min = w; }
      }
    }
    if (min === Infinity) { min = 0; }
    res = [ind + ls[0].trim()];
    for (q = 1; q < ls.length; q++) {
      t = ls[q].trim();
      if (!t) { res.push(''); }
      else if (t.charAt(0) === '*') { res.push(ind + ' ' + t); }
      else { res.push(ind + ls[q].slice(min).replace(/\s+$/, '')); }
    }
    return res;
  }
  function openBlock(headParts, ind, o, lines) {
    var k, last;
    for (k = 0; k < headParts.length - 1; k++) { lines.push(ind + headParts[k] + ','); }
    last = headParts[headParts.length - 1];
    if (o.brace === 'new') {
      lines.push(ind + last);
      lines.push(ind + '{');
    } else {
      lines.push(ind + last + (last ? ' {' : '{'));
    }
  }
  function render(nodes, depth, o, lines) {
    var ind = rep(o.indent, depth), prev = null, prevSkipped = false;
    var k, q, nd, isBlk, pn, val, line, pieces, sub, sels, m, head;
    for (k = 0; k < nodes.length; k++) {
      nd = nodes[k];
      if (nd.t === 'comment') {
        if (o.comments === 'remove' && nd.text.indexOf('/*!') !== 0) { prevSkipped = true; continue; }
        if (nd.inline && !prevSkipped && prev && lines.length) {
          lines[lines.length - 1] += ' ' + nd.text.trim();
          continue;
        }
      }
      isBlk = nd.t === 'rule' || nd.t === 'at';
      if (o.blank && prev && prev.t !== 'comment' && (isBlk || prev.t === 'rule' || prev.t === 'at')) {
        lines.push('');
      }
      if (nd.t === 'comment') {
        q = commentLines(nd.text, ind);
        for (m = 0; m < q.length; m++) { lines.push(q[m]); }
      } else if (nd.t === 'decl') {
        pn = propName(nd.prop);
        val = normValue(nd.val, o);
        line = ind + pn + (val ? ': ' + val : ':') + ';';
        pieces = null;
        if (o.wrap && visLen(line) > 120) {
          pieces = splitTop(val, ',');
          if (pieces.length < 2) { pieces = null; }
        }
        if (pieces) {
          sub = ind + o.indent;
          lines.push(ind + pn + ': ' + pieces[0].trim() + ',');
          for (q = 1; q < pieces.length; q++) {
            lines.push(sub + pieces[q].trim() + (q < pieces.length - 1 ? ',' : ';'));
          }
        } else {
          lines.push(line);
        }
      } else if (nd.t === 'raw') {
        lines.push(ind + normValue(nd.text, o) + ';');
      } else if (nd.t === 'atstmt') {
        m = /^(@[\w-]+)([\s\S]*)$/.exec(nd.text);
        lines.push(ind + (m ? atHead(m[1], m[2], o) : normValue(nd.text, o)) + ';');
      } else if (nd.t === 'rule') {
        sels = selList(nd.sel, o);
        if (!sels.length) { sels = ['']; }
        openBlock(sels, ind, o, lines);
        render(nd.kids, depth + 1, o, lines);
        lines.push(ind + '}');
      } else if (nd.t === 'at') {
        head = atHead(nd.name, nd.prelude, o);
        openBlock([head], ind, o, lines);
        render(nd.kids, depth + 1, o, lines);
        lines.push(ind + '}');
      }
      prev = nd;
      prevSkipped = false;
    }
  }
  /* ============ แสดงผลแบบย่อ (Minify) ============ */
  function renderMin(nodes, o) {
    var out = '', k, nd, inner, m, val;
    function body(kids) {
      var s = renderMin(kids, o);
      if (s.charAt(s.length - 1) === ';') { s = s.slice(0, -1); }
      return s;
    }
    for (k = 0; k < nodes.length; k++) {
      nd = nodes[k];
      if (nd.t === 'comment') {
        if (nd.text.indexOf('/*!') === 0) { out += nd.text; }
      } else if (nd.t === 'decl') {
        val = normValue(nd.val, o);
        out += propName(nd.prop) + ':' + val + ';';
      } else if (nd.t === 'raw') {
        out += normValue(nd.text, o) + ';';
      } else if (nd.t === 'atstmt') {
        m = /^(@[\w-]+)([\s\S]*)$/.exec(nd.text);
        out += (m ? atHead(m[1], m[2], o) : normValue(nd.text, o)) + ';';
      } else if (nd.t === 'rule') {
        inner = body(nd.kids);
        out += selList(nd.sel, o).join(',') + '{' + inner + '}';
      } else if (nd.t === 'at') {
        inner = body(nd.kids);
        out += atHead(nd.name, nd.prelude, o) + '{' + inner + '}';
      }
    }
    return out;
  }
  /* ============ ตรวจสอบ (Lint) และสถิติ ============ */
  function lintAst(nodes, o, lineOf, out) {
    var important = 0;
    var selOpt = { compact: true, quote: 'keep', strip: true, hex: 'keep' };
    function checkHex(nd) {
      var segs = nd.val.split(PROT), k, re = /#([0-9a-f]+)\b/gi, mm, len;
      for (k = 0; k < segs.length; k += 2) {
        re.lastIndex = 0;
        while ((mm = re.exec(segs[k])) !== null) {
          len = mm[1].length;
          if (len !== 3 && len !== 4 && len !== 6 && len !== 8) {
            out.push({ level: 'warn', line: lineOf(nd.pos), msg: 'รหัสสี #' + mm[1] + ' ไม่ถูกต้อง (ต้องมี 3, 4, 6 หรือ 8 หลัก)' });
          }
        }
      }
    }
    function walk(list, top) {
      var props = {}, sels = {}, seenOther = false, k, nd, key, prev, nv, parts, q, sk, name, isHead, line;
      for (k = 0; k < list.length; k++) {
        nd = list[k];
        line = lineOf(nd.pos);
        isHead = false;
        if (nd.t === 'decl') {
          key = nd.prop.indexOf('--') === 0 ? nd.prop : nd.prop.toLowerCase();
          nv = nd.val.replace(/\s+/g, ' ');
          if (nv === '') { out.push({ level: 'error', line: line, msg: 'ค่าของ "' + nd.prop + '" ว่างเปล่า' }); }
          prev = props[key];
          if (prev && !VENDOR.test(prev.val) && !VENDOR.test(nv)) {
            if (prev.val === nv) {
              out.push({ level: 'warn', line: line, msg: 'ประกาศ "' + nd.prop + '" ซ้ำกับบรรทัด ' + prev.line + ' (ค่าเหมือนกัน)' });
            } else {
              out.push({ level: 'info', line: line, msg: '"' + nd.prop + '" ถูกกำหนดซ้ำ (บรรทัด ' + prev.line + ') ถ้าไม่ได้ตั้งใจทำ fallback ควรลบออก 1 รายการ' });
            }
          }
          props[key] = { line: line, val: nv };
          if (/!\s*important/i.test(nd.val)) { important++; }
          checkHex(nd);
        } else if (nd.t === 'rule' || nd.t === 'at') {
          if (nd.t === 'rule') {
            if (!nd.sel.trim()) {
              out.push({ level: 'error', line: line, msg: 'บล็อกนี้ไม่มีตัวเลือก (selector)' });
            } else {
              parts = splitTop(nd.sel, ',');
              if (parts.length > 1) {
                for (q = 0; q < parts.length; q++) {
                  if (!parts[q].trim()) {
                    out.push({ level: 'error', line: line, msg: 'มีตัวเลือกว่างในรายการ (เครื่องหมาย , เกินมา)' });
                    break;
                  }
                }
              }
              sk = selList(nd.sel, selOpt).join(',');
              if (sels[sk] !== undefined) {
                out.push({ level: 'warn', line: line, msg: 'ตัวเลือก "' + clip(sk) + '" ซ้ำกับบรรทัด ' + sels[sk] + ' ควรรวมกฎเข้าด้วยกัน' });
              } else {
                sels[sk] = line;
              }
            }
          }
          if (nd.kids.length === 0) {
            out.push({ level: 'warn', line: line, msg: 'กฎว่างเปล่า: ' + clip(nd.t === 'rule' ? nd.sel : nd.name + ' ' + nd.prelude) });
          }
          walk(nd.kids, false);
        } else if (nd.t === 'atstmt') {
          name = (/^@[\w-]+/.exec(nd.text) || [''])[0].toLowerCase();
          isHead = /^@(charset|import|layer|namespace)$/.test(name);
          if (name === '@charset' && k > 0) {
            out.push({ level: 'warn', line: line, msg: '@charset ต้องอยู่บรรทัดแรกสุดของไฟล์ ไม่เช่นนั้นจะไม่มีผล' });
          }
          if (name === '@import' && top && !o.scss && seenOther) {
            out.push({ level: 'warn', line: line, msg: '@import ต้องอยู่ก่อนกฎอื่นทั้งหมด ไม่เช่นนั้นเบราว์เซอร์จะเพิกเฉย' });
          }
        }
        if (top && nd.t !== 'comment' && !isHead) { seenOther = true; }
      }
    }
    walk(nodes, true);
    if (important > 0) {
      out.push({ level: 'info', line: 0, msg: 'พบ !important ' + important + ' ครั้ง ควรใช้เท่าที่จำเป็น เพราะทำให้แก้สไตล์ภายหลังยาก' });
    }
  }
  function stats(nodes) {
    var s = { rules: 0, selectors: 0, decls: 0, atrules: 0, comments: 0, depth: 0 };
    function w(list, d) {
      var k, nd, parts, q;
      if (d > s.depth) { s.depth = d; }
      for (k = 0; k < list.length; k++) {
        nd = list[k];
        if (nd.t === 'decl' || nd.t === 'raw') { s.decls++; }
        else if (nd.t === 'comment') { s.comments++; }
        else if (nd.t === 'atstmt') { s.atrules++; }
        else if (nd.t === 'at') { s.atrules++; w(nd.kids, d + 1); }
        else if (nd.t === 'rule') {
          s.rules++;
          parts = splitTop(nd.sel, ',');
          for (q = 0; q < parts.length; q++) {
            if (parts[q].trim()) { s.selectors++; }
          }
          w(nd.kids, d + 1);
        }
      }
    }
    w(nodes, 0);
    return s;
  }
  /* ============ ฟังก์ชันหลัก ============ */
  function format(src, opt) {
    var o = {}, key, p, issues, st, ast, text, lines;
    for (key in DEFAULTS) {
      if (Object.prototype.hasOwnProperty.call(DEFAULTS, key)) {
        o[key] = opt && opt[key] !== undefined ? opt[key] : DEFAULTS[key];
      }
    }
    src = String(src).replace(/^\uFEFF/, '').replace(/\r\n?/g, '\n');
    o.compact = o.mode === 'min';
    o.strip = o.compact || o.comments === 'remove';
    p = parse(src, o);
    issues = p.errs.slice();
    lintAst(p.ast, o, p.lineOf, issues);
    st = stats(p.ast);
    ast = prep(p.ast, o);
    if (o.compact) {
      text = renderMin(ast, o);
    } else {
      lines = [];
      render(ast, 0, o, lines);
      text = lines.join('\n');
      if (text) { text += '\n'; }
    }
    issues.sort(function (a, b) { return a.line - b.line; });
    return { text: text, issues: issues, stats: st };
  }
  /* ============ Diff ============ */
  function diffLines(a, b) {
    var x = a.split('\n'), y = b.split('\n'), pre = 0, suf = 0, i, j, n, m, w, t, ops = [], xm, ym;
    while (pre < x.length && pre < y.length && x[pre] === y[pre]) { pre++; }
    while (suf < x.length - pre && suf < y.length - pre && x[x.length - 1 - suf] === y[y.length - 1 - suf]) { suf++; }
    xm = x.slice(pre, x.length - suf);
    ym = y.slice(pre, y.length - suf);
    n = xm.length;
    m = ym.length;
    if ((n + 1) * (m + 1) > 4000000) { return null; }
    w = m + 1;
    t = new Uint16Array((n + 1) * w);
    for (i = n - 1; i >= 0; i--) {
      for (j = m - 1; j >= 0; j--) {
        if (xm[i] === ym[j]) { t[i * w + j] = t[(i + 1) * w + j + 1] + 1; }
        else { t[i * w + j] = Math.max(t[(i + 1) * w + j], t[i * w + j + 1]); }
      }
    }
    for (i = 0; i < pre; i++) { ops.push({ k: ' ', s: x[i] }); }
    i = 0;
    j = 0;
    while (i < n && j < m) {
      if (xm[i] === ym[j]) { ops.push({ k: ' ', s: xm[i] }); i++; j++; }
      else if (t[(i + 1) * w + j] >= t[i * w + j + 1]) { ops.push({ k: '-', s: xm[i] }); i++; }
      else { ops.push({ k: '+', s: ym[j] }); j++; }
    }
    while (i < n) { ops.push({ k: '-', s: xm[i] }); i++; }
    while (j < m) { ops.push({ k: '+', s: ym[j] }); j++; }
    for (i = suf; i > 0; i--) { ops.push({ k: ' ', s: x[x.length - i] }); }
    return ops;
  }
  /* ============ แปลงสี ============ */
  function clamp(v, lo, hi) { return Math.min(hi, Math.max(lo, v)); }
  function parseColor(str) {
    var s = String(str).trim().toLowerCase(), m, h, p, r, g, b, a = 1, hh, ss, ll, c1, c2, c3;
    function chan(x) {
      return x.charAt(x.length - 1) === '%' ? Math.round(parseFloat(x) * 2.55) : Math.round(parseFloat(x));
    }
    function alpha(x) {
      return x.charAt(x.length - 1) === '%' ? parseFloat(x) / 100 : parseFloat(x);
    }
    function hue2(p1, q1, t0) {
      var t = t0;
      if (t < 0) { t += 1; }
      if (t > 1) { t -= 1; }
      if (t < 1 / 6) { return p1 + (q1 - p1) * 6 * t; }
      if (t < 1 / 2) { return q1; }
      if (t < 2 / 3) { return p1 + (q1 - p1) * (2 / 3 - t) * 6; }
      return p1;
    }
    m = /^#([0-9a-f]+)$/.exec(s);
    if (m && (m[1].length === 3 || m[1].length === 4 || m[1].length === 6 || m[1].length === 8)) {
      h = m[1];
      if (h.length < 6) { h = h.replace(/./g, function (x) { return x + x; }); }
      r = parseInt(h.substr(0, 2), 16);
      g = parseInt(h.substr(2, 2), 16);
      b = parseInt(h.substr(4, 2), 16);
      if (h.length === 8) { a = parseInt(h.substr(6, 2), 16) / 255; }
    } else if ((m = /^rgba?\(\s*([^)]+)\)$/.exec(s))) {
      p = m[1].split(/[\s,\/]+/).filter(Boolean);
      if (p.length < 3) { return null; }
      r = chan(p[0]);
      g = chan(p[1]);
      b = chan(p[2]);
      if (p[3] !== undefined) { a = alpha(p[3]); }
    } else if ((m = /^hsla?\(\s*([^)]+)\)$/.exec(s))) {
      p = m[1].split(/[\s,\/]+/).filter(Boolean);
      if (p.length < 3) { return null; }
      hh = (((parseFloat(p[0]) % 360) + 360) % 360) / 360;
      ss = clamp(parseFloat(p[1]) / 100, 0, 1);
      ll = clamp(parseFloat(p[2]) / 100, 0, 1);
      if (p[3] !== undefined) { a = alpha(p[3]); }
      if (ss === 0) {
        r = g = b = Math.round(ll * 255);
      } else {
        c2 = ll < 0.5 ? ll * (1 + ss) : ll + ss - ll * ss;
        c1 = 2 * ll - c2;
        c3 = hue2;
        r = Math.round(c3(c1, c2, hh + 1 / 3) * 255);
        g = Math.round(c3(c1, c2, hh) * 255);
        b = Math.round(c3(c1, c2, hh - 1 / 3) * 255);
      }
    } else {
      return null;
    }
    if (isNaN(r) || isNaN(g) || isNaN(b) || isNaN(a)) { return null; }
    return { r: clamp(r, 0, 255), g: clamp(g, 0, 255), b: clamp(b, 0, 255), a: clamp(a, 0, 1) };
  }
  function colorOut(c) {
    var r = c.r / 255, g = c.g / 255, b = c.b / 255, mx = Math.max(r, g, b), mn = Math.min(r, g, b);
    var h = 0, s = 0, l = (mx + mn) / 2, d = mx - mn, hex, al = Math.round(c.a * 1000) / 1000;
    function two(v) { v = v.toString(16); return v.length < 2 ? '0' + v : v; }
    if (d !== 0) {
      s = l > 0.5 ? d / (2 - mx - mn) : d / (mx + mn);
      if (mx === r) { h = (g - b) / d + (g < b ? 6 : 0); }
      else if (mx === g) { h = (b - r) / d + 2; }
      else { h = (r - g) / d + 4; }
      h *= 60;
    }
    hex = '#' + two(c.r) + two(c.g) + two(c.b) + (c.a < 1 ? two(Math.round(c.a * 255)) : '');
    return {
      hex: hex,
      rgb: c.a < 1 ? 'rgba(' + c.r + ', ' + c.g + ', ' + c.b + ', ' + al + ')' : 'rgb(' + c.r + ', ' + c.g + ', ' + c.b + ')',
      hsl: (c.a < 1 ? 'hsla(' : 'hsl(') + Math.round(h) + ', ' + Math.round(s * 100) + '%, ' + Math.round(l * 100) + '%' + (c.a < 1 ? ', ' + al : '') + ')'
    };
  }
  /* ============ ไฮไลต์โค้ด ============ */
  var RE_CSS = /(\/\*[\s\S]*?\*\/)|("(?:[^"\\\n]|\\.)*"|'(?:[^'\\\n]|\\.)*'|url\((?!\s*["'])[^)]*\))|(@[\w-]+)|(!important)|(#[0-9a-fA-F]{3,8}\b)|(-?(?:\d+\.?\d*|\.\d+)(?:%|[a-zA-Z]+)?)|([A-Za-z_-][\w-]*)|([\s\S])/g;
  var RE_SCSS = /(\/\*[\s\S]*?\*\/|\/\/[^\n]*)|("(?:[^"\\\n]|\\.)*"|'(?:[^'\\\n]|\\.)*'|url\((?!\s*["'])[^)]*\))|(@[\w-]+)|(!important)|(#[0-9a-fA-F]{3,8}\b)|(-?(?:\d+\.?\d*|\.\d+)(?:%|[a-zA-Z]+)?)|([A-Za-z_-][\w-]*)|([\s\S])/g;
  function highlight(text, isMin, scss) {
    var re = scss ? RE_SCSS : RE_CSS;
    re.lastIndex = 0;
    return text.replace(re, function (m, cm, st, at, imp, hx, nm, id, df, off, whole) {
      var le, rest, l;
      if (cm) { return '<span class="t-c">' + esc(m) + '</span>'; }
      if (st) { return '<span class="t-s">' + esc(m) + '</span>'; }
      if (at) { return '<span class="t-a">' + esc(m) + '</span>'; }
      if (imp) { return '<span class="t-i">' + m + '</span>'; }
      if (hx) {
        l = m.length - 1;
        if (l === 3 || l === 4 || l === 6 || l === 8) {
          return '<span class="cf-sw" style="background:' + m + '"></span><span class="t-h">' + m + '</span>';
        }
        return m;
      }
      if (nm) { return '<span class="t-n">' + m + '</span>'; }
      if (id) {
        if (!isMin && whole.charAt(off + m.length) === ':' && whole.charAt(off + m.length + 1) === ' ') {
          le = whole.indexOf('\n', off);
          rest = whole.slice(off, le < 0 ? whole.length : le);
          if (rest.charAt(rest.length - 1) !== '{') { return '<span class="t-p">' + m + '</span>'; }
        }
        return m;
      }
      return esc(m);
    });
  }
  var api = {
    format: format, diffLines: diffLines, parseColor: parseColor, colorOut: colorOut,
    highlight: highlight, esc: esc, byteLen: byteLen, DEFAULTS: DEFAULTS
  };
  if (typeof document === 'undefined') {
    root.__cssfmt = api;
    return;
  }
  /* ============ ส่วนติดต่อผู้ใช้ ============ */
  var core = api;
  function $(id) { return document.getElementById(id); }
  var STORE = 'cssfmt.opts.v1';
  var CTRL = [
    ['cf-mode', 'mode', 's'], ['cf-indent', 'indent', 's'], ['cf-brace', 'brace', 's'],
    ['cf-sort', 'sort', 's'], ['cf-comments', 'comments', 's'], ['cf-hex', 'hex', 's'],
    ['cf-quote', 'quote', 's'], ['cf-blank', 'blank', 'c'], ['cf-wrap', 'wrap', 'c'], ['cf-scss', 'scss', 'c']
  ];
  var SAMPLES = {
    min: [
      'body{margin:0;font:16px/1.5 "Noto Sans Thai",sans-serif;color:#333}',
      '.btn,.btn:hover{padding:.5rem 1rem;border:1px solid #3B82F6;background:linear-gradient(90deg,#3b82f6,#06b6d4)!important}',
      '.card>.title+p{margin:0 0 1em;transition:opacity .3s ease,transform .3s ease}',
      '@keyframes fade{from{opacity:0}to{opacity:1}',
      '}',
      '@media (max-width:600px){.nav{display:none}',
      '.btn{width:100%;}',
      '}'
    ].join(''),
    messy: [
      '/* ตัวอย่างโค้ดที่มีปัญหา */',
      '.card{color:#FFF;color:#fff;margin:0 0 0 0;border:1px solid #12345}',
      '.card{}',
      '.a, .b>.c+.d{padding:10px;width:}',
      '.e{background:red',
      ''
    ].join('\n'),
    scss: [
      '$primary: #3b82f6;',
      '.nav {',
      '  &__item {',
      '    color: $primary; // สีหลัก',
      '    &:hover { color: darken($primary, 10%); }',
      '  }',
      '  .item-#{$name} { margin: 0; }',
      '}'
    ].join('\n')
  };
  var el = {};
  var timer = 0, seq = 0, fileName = '', activeTab = 'out', statusTimer = 0;
  var last = { src: '', text: '', res: null, o: null };
  var hist = [];
  function init() {
    var ids = ['app', 'in', 'out-code', 'gut', 'p-out', 'p-diff', 'p-lint', 'p-stats', 'sum', 'status', 'file', 'sample',
      'open', 'undo', 'clear', 'copy', 'dl', 'share', 'swap', 'badge', 'color-in', 'color-sw', 'color-msg'];
    var k, tabs;
    for (k = 0; k < ids.length; k++) { el[ids[k]] = $('cf-' + ids[k]); }
    if (!el.app || !el['in']) { return; }
    autoTheme();
    loadUi();
    wire();
    if (!loadFromHash()) { run(); }
  }
  function autoTheme() {
    var m = /rgba?\((\d+)[ ,]+(\d+)[ ,]+(\d+)/.exec(window.getComputedStyle(el.app).color || '');
    var lum = m ? (0.299 * m[1] + 0.587 * m[2] + 0.114 * m[3]) / 255 : 0;
    el.app.setAttribute('data-t', lum > 0.6 ? 'dark' : 'light');
  }
  function readUi() {
    var r = {}, k, e;
    for (k = 0; k < CTRL.length; k++) {
      e = $(CTRL[k][0]);
      r[CTRL[k][1]] = CTRL[k][2] === 'c' ? e.checked : e.value;
    }
    return r;
  }
  function toOpts(r) {
    return {
      mode: r.mode,
      indent: r.indent === 'tab' ? '\t' : rep(' ', parseInt(r.indent, 10) || 2),
      brace: r.brace, sort: r.sort, comments: r.comments, hex: r.hex, quote: r.quote,
      blank: !!r.blank, wrap: !!r.wrap, scss: !!r.scss
    };
  }
  function loadUi() {
    var saved = null, k, e, key;
    try {
      saved = JSON.parse(window.localStorage.getItem(STORE) || 'null');
    } catch (err) {
      saved = null;
    }
    if (!saved) { return; }
    for (k = 0; k < CTRL.length; k++) {
      e = $(CTRL[k][0]);
      key = CTRL[k][1];
      if (saved[key] === undefined) { continue; }
      if (CTRL[k][2] === 'c') { e.checked = !!saved[key]; }
      else { e.value = saved[key]; }
    }
  }
  function saveUi(r) {
    try { window.localStorage.setItem(STORE, JSON.stringify(r)); } catch (err) { /* ไม่ต้องทำอะไร */ }
  }
  function syncDisabled(r) {
    var isMin = r.mode === 'min', ids = ['cf-indent', 'cf-brace', 'cf-blank', 'cf-wrap', 'cf-comments'], k;
    for (k = 0; k < ids.length; k++) { $(ids[k]).disabled = isMin; }
  }
  function flash(msg) {
    el.status.textContent = msg;
    clearTimeout(statusTimer);
    statusTimer = setTimeout(function () { el.status.textContent = ''; }, 3200);
  }
  function fmtSize(n) {
    return n < 1024 ? n + ' B' : (n / 1024).toFixed(n < 10240 ? 2 : 1) + ' KB';
  }
  function schedule() {
    var len = el['in'].value.length;
    clearTimeout(timer);
    timer = setTimeout(run, len > 200000 ? 500 : len > 50000 ? 250 : 120);
  }
  function setInput(v, remember) {
    if (remember !== false && el['in'].value && el['in'].value !== v) {
      hist.push(el['in'].value);
      if (hist.length > 30) { hist.shift(); }
    }
    el['in'].value = v;
    run();
  }
  function run() {
    var src = el['in'].value, ui = readUi(), o = toOpts(ui), res, id;
    saveUi(ui);
    syncDisabled(ui);
    id = ++seq;
    if (!src.trim()) {
      last = { src: '', text: '', res: null, o: o };
      paintOut('', o);
      paintLint([]);
      paintStats(null, '', '', id);
      el.sum.textContent = '';
      if (activeTab === 'diff') { paintDiff(); }
      return;
    }
    try {
      res = core.format(src, o);
    } catch (e) {
      el['out-code'].textContent = 'เครื่องมือเกิดข้อผิดพลาดภายใน: ' + (e && e.message ? e.message : e);
      return;
    }
    last = { src: src, text: res.text, res: res, o: o };
    paintOut(res.text, o);
    paintLint(res.issues);
    paintStats(res.stats, src, res.text, id);
    if (activeTab === 'diff') { paintDiff(); }
  }
  function paintOut(text, o) {
    var n, k, g = [];
    if (!text) {
      el['out-code'].innerHTML = '<span class="t-mute">ผลลัพธ์จะแสดงที่นี่</span>';
      el.gut.textContent = '';
      return;
    }
    el['out-code'].innerHTML = text.length > 400000 ? core.esc(text) : core.highlight(text, o.mode === 'min', o.scss);
    n = text.split('\n').length;
    if (text.charAt(text.length - 1) === '\n') { n--; }
    for (k = 1; k <= n; k++) { g.push(k); }
    el.gut.textContent = g.join('\n');
  }
  function paintLint(issues) {
    var box = el['p-lint'], html = '', k, it, shown = 0, errs = 0, labels = { error: 'ผิดพลาด', warn: 'เตือน', info: 'ข้อสังเกต' };
    for (k = 0; k < issues.length; k++) { if (issues[k].level === 'error') { errs++; } }
    if (!issues.length) {
      box.innerHTML = '<p class="cf-ok">ไม่พบปัญหาในโค้ดนี้</p>';
    } else {
      html = '<ul class="cf-issues">';
      for (k = 0; k < issues.length && shown < 200; k++) {
        it = issues[k];
        html += '<li class="cf-i cf-i-' + it.level + '"><span class="cf-lv">' + labels[it.level] + '</span> <span class="cf-ln">' +
          (it.line ? 'บรรทัด ' + it.line : 'ทั้งไฟล์') + '</span> ' + core.esc(it.msg) + '</li>';
        shown++;
      }
      html += '</ul>';
      if (issues.length > shown) { html += '<p class="cf-note">แสดง ' + shown + ' จาก ' + issues.length + ' รายการ</p>'; }
      box.innerHTML = html;
    }
    el.badge.textContent = issues.length ? '(' + issues.length + ')' : '';
    el.badge.className = errs ? 'cf-bd cf-bd-err' : 'cf-bd';
  }
  function gzipSize(text) {
    if (typeof CompressionStream === 'undefined' || typeof Response === 'undefined') { return Promise.resolve(0); }
    try {
      var cs = new CompressionStream('gzip'), w = cs.writable.getWriter();
      w.write(new TextEncoder().encode(text));
      w.close();
      return new Response(cs.readable).arrayBuffer().then(function (b) { return b.byteLength; }, function () { return 0; });
    } catch (e) {
      return Promise.resolve(0);
    }
  }
  function paintStats(st, src, text, id) {
    var box = el['p-stats'], a, b, saved, rows;
    if (!st) { box.innerHTML = '<p class="cf-note">วาง CSS เพื่อดูสถิติ</p>'; return; }
    a = core.byteLen(src);
    b = core.byteLen(text);
    saved = a ? Math.round((1 - b / a) * 100) : 0;
    rows = [
      ['จำนวนกฎ (Rules)', st.rules], ['จำนวนตัวเลือก (Selectors)', st.selectors],
      ['จำนวนการประกาศ (Declarations)', st.decls], ['At-rule', st.atrules],
      ['คอมเมนต์', st.comments], ['ระดับการซ้อนลึกสุด', st.depth],
      ['ขนาดต้นฉบับ', fmtSize(a)], ['ขนาดผลลัพธ์', fmtSize(b)],
      ['ขนาดเปลี่ยนไป', (saved > 0 ? '−' : '+') + Math.abs(saved) + '%']
    ];
    function draw(gz) {
      var h = '<dl class="cf-stats">', k;
      for (k = 0; k < rows.length; k++) { h += '<div><dt>' + rows[k][0] + '</dt><dd>' + rows[k][1] + '</dd></div>'; }
      if (gz) { h += '<div><dt>ผลลัพธ์หลัง gzip (โดยประมาณ)</dt><dd>' + fmtSize(gz) + '</dd></div>'; }
      box.innerHTML = h + '</dl>';
      el.sum.textContent = 'ต้นฉบับ ' + fmtSize(a) + ' → ผลลัพธ์ ' + fmtSize(b) + ' (' + (saved > 0 ? '−' : '+') + Math.abs(saved) + '%)' +
        (gz ? ' · gzip ≈ ' + fmtSize(gz) : '');
    }
    draw(0);
    gzipSize(text).then(function (gz) {
      if (id === seq && gz) { draw(gz); }
    });
  }
  function paintDiff() {
    var box = el['p-diff'], ops, h, k, cap = 4000, mark = { ' ': '\u00a0', '-': '−', '+': '+' };
    if (!last.res) { box.innerHTML = '<p class="cf-note">วาง CSS เพื่อดูความแตกต่าง</p>'; return; }
    ops = core.diffLines(last.src.replace(/\r\n?/g, '\n'), last.text.replace(/\n$/, ''));
    if (!ops) { box.innerHTML = '<p class="cf-note">ไฟล์ใหญ่เกินกว่าจะเปรียบเทียบแบบละเอียดในเบราว์เซอร์</p>'; return; }
    h = '<div class="cf-diff">';
    for (k = 0; k < ops.length && k < cap; k++) {
      h += '<div class="cf-d' + (ops[k].k === '+' ? ' cf-add' : ops[k].k === '-' ? ' cf-del' : '') + '"><span class="cf-dm">' +
        mark[ops[k].k] + '</span><span class="cf-dt">' + (core.esc(ops[k].s) || '\u00a0') + '</span></div>';
    }
    h += '</div>';
    if (ops.length > cap) { h += '<p class="cf-note">แสดง ' + cap + ' จาก ' + ops.length + ' บรรทัด</p>'; }
    box.innerHTML = h;
  }
  function showTab(name) {
    var tabs = document.querySelectorAll('#cf-app .cf-tab'), k, t, p;
    activeTab = name;
    for (k = 0; k < tabs.length; k++) {
      t = tabs[k];
      p = $('cf-p-' + t.getAttribute('data-tab'));
      t.setAttribute('aria-selected', t.getAttribute('data-tab') === name ? 'true' : 'false');
      p.hidden = t.getAttribute('data-tab') !== name;
    }
    if (name === 'diff') { paintDiff(); }
  }
  function legacyCopy(t) {
    return new Promise(function (res, rej) {
      var ta = document.createElement('textarea'), ok = false;
      ta.value = t;
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      try { ok = document.execCommand('copy'); } catch (e) { ok = false; }
      document.body.removeChild(ta);
      if (ok) { res(); } else { rej(new Error('copy failed')); }
    });
  }
  function copyText(t) {
    if (navigator.clipboard && navigator.clipboard.writeText) {
      return navigator.clipboard.writeText(t).then(null, function () { return legacyCopy(t); });
    }
    return legacyCopy(t);
  }
  function doCopy(t, okMsg) {
    copyText(t).then(function () { flash(okMsg); }, function () { flash('คัดลอกไม่สำเร็จ ลองเลือกข้อความแล้วคัดลอกเอง'); });
  }
  function download() {
    var o = last.o || toOpts(readUi()), base, ext, name, blob, a, url, m;
    if (!last.text) { flash('ยังไม่มีผลลัพธ์ให้ดาวน์โหลด'); return; }
    base = (fileName || 'style').replace(/\.min(?=\.[^.]+$)/i, '').replace(/\.[^.]+$/, '') || 'style';
    m = /\.(scss|less)$/i.exec(fileName);
    ext = o.mode === 'min' ? 'min.css' : (m ? m[1].toLowerCase() : (o.scss ? 'scss' : 'css'));
    name = base + '.' + ext;
    blob = new Blob([last.text], { type: 'text/css;charset=utf-8' });
    url = URL.createObjectURL(blob);
    a = document.createElement('a');
    a.href = url;
    a.download = name;
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    setTimeout(function () { URL.revokeObjectURL(url); }, 1500);
    flash('ดาวน์โหลด ' + name + ' แล้ว');
  }
  function readFile(f) {
    var fr;
    if (!f) { return; }
    if (f.size > 10 * 1024 * 1024) { flash('ไฟล์ใหญ่เกิน 10 MB'); return; }
    fr = new FileReader();
    fr.onload = function () {
      fileName = f.name;
      if (/\.(scss|less)$/i.test(f.name)) { $('cf-scss').checked = true; }
      setInput(String(fr.result));
      flash('เปิดไฟล์ ' + f.name + ' แล้ว');
    };
    fr.onerror = function () { flash('อ่านไฟล์ไม่สำเร็จ'); };
    fr.readAsText(f);
  }
  /* ลิงก์แชร์: เก็บโค้ดไว้ใน # ของ URL ไม่ส่งไปที่เซิร์ฟเวอร์ */
  function b64u(bytes) {
    var s = '', k;
    for (k = 0; k < bytes.length; k++) { s += String.fromCharCode(bytes[k]); }
    return btoa(s).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');
  }
  function unb64u(str) {
    var bin, out, k;
    str = str.replace(/-/g, '+').replace(/_/g, '/');
    while (str.length % 4) { str += '='; }
    bin = atob(str);
    out = new Uint8Array(bin.length);
    for (k = 0; k < bin.length; k++) { out[k] = bin.charCodeAt(k); }
    return out;
  }
  function viaStream(ctor, bytes) {
    var s = new ctor('deflate-raw'), w = s.writable.getWriter();
    w.write(bytes);
    w.close();
    return new Response(s.readable).arrayBuffer().then(function (b) { return new Uint8Array(b); });
  }
  function pack(text) {
    var bytes = new TextEncoder().encode(text);
    if (typeof CompressionStream !== 'undefined') {
      return viaStream(CompressionStream, bytes).then(function (z) { return 'z' + b64u(z); }, function () { return 'p' + b64u(bytes); });
    }
    return Promise.resolve('p' + b64u(bytes));
  }
  function unpack(code) {
    var kind = code.charAt(0), bytes = unb64u(code.slice(1));
    if (kind === 'p') { return Promise.resolve(new TextDecoder().decode(bytes)); }
    if (kind === 'z' && typeof DecompressionStream !== 'undefined') {
      return viaStream(DecompressionStream, bytes).then(function (b) { return new TextDecoder().decode(b); });
    }
    return Promise.reject(new Error('unsupported'));
  }
  function share() {
    var src = el['in'].value;
    if (!src.trim()) { flash('ยังไม่มี CSS ให้แชร์'); return; }
    pack(src).then(function (code) {
      var url;
      if (code.length > 8000) { flash('โค้ดยาวเกินกว่าจะแชร์ผ่านลิงก์ ลองดาวน์โหลดเป็นไฟล์แทน'); return; }
      url = window.location.origin + window.location.pathname + window.location.search + '#css=' + code;
      try { window.history.replaceState(null, '', '#css=' + code); } catch (e) { /* ข้ามได้ */ }
      doCopy(url, 'คัดลอกลิงก์แชร์แล้ว');
    }, function () { flash('สร้างลิงก์แชร์ไม่สำเร็จ'); });
  }
  function loadFromHash() {
    var h = window.location.hash || '';
    if (h.indexOf('#css=') !== 0) { return false; }
    try {
      unpack(h.slice(5)).then(function (t) { setInput(t, false); flash('โหลดโค้ดจากลิงก์แชร์แล้ว'); }, function () { run(); flash('เปิดลิงก์แชร์นี้ไม่ได้'); });
    } catch (e) {
      return false;
    }
    return true;
  }
  function paintColor() {
    var v = $('cf-color-in').value, c = core.parseColor(v), o, k, ids = ['hex', 'rgb', 'hsl'];
    if (!v.trim()) {
      for (k = 0; k < 3; k++) { $('cf-color-' + ids[k]).value = ''; }
      el['color-sw'].style.background = 'transparent';
      el['color-msg'].textContent = 'รองรับ HEX, rgb() และ hsl()';
      return;
    }
    if (!c) {
      for (k = 0; k < 3; k++) { $('cf-color-' + ids[k]).value = ''; }
      el['color-sw'].style.background = 'transparent';
      el['color-msg'].textContent = 'อ่านค่าสีไม่ได้ ลองรูปแบบเช่น #3b82f6 หรือ rgb(59, 130, 246)';
      return;
    }
    o = core.colorOut(c);
    for (k = 0; k < 3; k++) { $('cf-color-' + ids[k]).value = o[ids[k]]; }
    el['color-sw'].style.background = o.rgb;
    el['color-msg'].textContent = '';
  }
  function wire() {
    var k, tabs, copies, c, dz = el['in'];
    for (k = 0; k < CTRL.length; k++) { $(CTRL[k][0]).addEventListener('change', run); }
    el['in'].addEventListener('input', schedule);
    el.open.addEventListener('click', function () { el.file.click(); });
    el.file.addEventListener('change', function () {
      readFile(el.file.files && el.file.files[0]);
      el.file.value = '';
    });
    el.sample.addEventListener('change', function () {
      var v = el.sample.value;
      if (!v || !SAMPLES[v]) { return; }
      fileName = '';
      $('cf-scss').checked = v === 'scss';
      setInput(SAMPLES[v]);
      el.sample.value = '';
    });
    el.undo.addEventListener('click', function () {
      if (!hist.length) { flash('ไม่มีรายการให้เลิกทำ'); return; }
      el['in'].value = hist.pop();
      run();
    });
    el.clear.addEventListener('click', function () {
      fileName = '';
      setInput('');
      el['in'].focus();
    });
    el.copy.addEventListener('click', function () {
      if (!last.text) { flash('ยังไม่มีผลลัพธ์ให้คัดลอก'); return; }
      doCopy(last.text, 'คัดลอกผลลัพธ์แล้ว');
    });
    el.dl.addEventListener('click', download);
    el.share.addEventListener('click', share);
    el.swap.addEventListener('click', function () {
      if (!last.text) { flash('ยังไม่มีผลลัพธ์'); return; }
      setInput(last.text);
      flash('นำผลลัพธ์กลับมาเป็นต้นฉบับแล้ว');
    });
    tabs = document.querySelectorAll('#cf-app .cf-tab');
    for (k = 0; k < tabs.length; k++) {
      tabs[k].addEventListener('click', function (ev) { showTab(ev.currentTarget.getAttribute('data-tab')); });
    }
    dz.addEventListener('dragover', function (ev) { ev.preventDefault(); dz.classList.add('cf-drag'); });
    dz.addEventListener('dragleave', function () { dz.classList.remove('cf-drag'); });
    dz.addEventListener('drop', function (ev) {
      ev.preventDefault();
      dz.classList.remove('cf-drag');
      if (ev.dataTransfer && ev.dataTransfer.files && ev.dataTransfer.files.length) { readFile(ev.dataTransfer.files[0]); }
    });
    $('cf-color-in').addEventListener('input', paintColor);
    copies = document.querySelectorAll('#cf-app [data-copy]');
    for (k = 0; k < copies.length; k++) {
      copies[k].addEventListener('click', function (ev) {
        var v = $(ev.currentTarget.getAttribute('data-copy')).value;
        if (v) { doCopy(v, 'คัดลอกค่าสีแล้ว'); }
      });
    }
  }
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', init);
  } else {
    init();
  }
})(typeof globalThis !== 'undefined' ? globalThis : window);
</script>

## วิธีใช้งานเครื่องมือจัดรูปแบบ CSS

1. **ใส่โค้ด CSS** วางลงในช่อง "CSS ต้นฉบับ" กดปุ่ม "เปิดไฟล์ CSS" หรือลากไฟล์ `.css` มาวางได้เลย หากยังไม่มีโค้ด ให้เลือกจาก "ตัวอย่างโค้ด" เพื่อทดลองใช้
2. **เลือกโหมด** "จัดรูปแบบ (Beautify)" ทำให้โค้ดอ่านง่าย ส่วน "ย่อขนาด (Minify)" ลดขนาดไฟล์สำหรับนำไปใช้งานจริง
3. **ปรับตัวเลือก** เช่น ขนาดการเยื้อง ตำแหน่งวงเล็บปีกกา การเรียงคุณสมบัติ หรือการลบคอมเมนต์ ผลลัพธ์จะอัปเดตทันทีโดยไม่ต้องกดปุ่มใด ๆ
4. **ตรวจผลลัพธ์** ในแท็บ "ผลลัพธ์" จะเห็นโค้ดที่ไฮไลต์สีพร้อมเลขบรรทัด แท็บ "เปรียบเทียบ (Diff)" แสดงบรรทัดที่เปลี่ยน แท็บ "ตรวจสอบ" แสดงข้อผิดพลาดและคำเตือนพร้อมเลขบรรทัด และแท็บ "สถิติ" แสดงจำนวนกฎ ขนาดไฟล์ และขนาดหลัง gzip
5. **นำไปใช้** กด "คัดลอกผลลัพธ์" หรือ "ดาวน์โหลดไฟล์" หากต้องการส่งให้ผู้อื่น กด "คัดลอกลิงก์แชร์" โค้ดจะถูกเก็บไว้หลังเครื่องหมาย `#` ของลิงก์ จึงไม่ถูกส่งไปยังเซิร์ฟเวอร์
6. **ทำซ้ำ** กด "ใช้ผลลัพธ์เป็นต้นฉบับ" เพื่อนำผลลัพธ์กลับไปปรับต่อ หรือกด "เลิกทำ" เพื่อย้อนกลับการเปลี่ยนแปลงล่าสุด

**ข้อควรระวัง:** การเรียงคุณสมบัติอาจเปลี่ยนผลลัพธ์ของสไตล์ได้ในกรณีที่ใช้ shorthand และ longhand ผสมกัน (เช่น `border` กับ `border-top`) ควรทดสอบหน้าเว็บอีกครั้งหลังเรียง โหมด SCSS/LESS รองรับเฉพาะโครงสร้างพื้นฐาน เช่น คอมเมนต์ `//`, การซ้อนกฎ และ `#{...}`

## คำอธิบายตัวเลือกและคำศัพท์

| คำศัพท์ | ความหมายโดยสรุป |
| --- | --- |
| Beautify (จัดรูปแบบ) | จัดโค้ดให้มีการเยื้อง ขึ้นบรรทัดใหม่ และเว้นวรรคอย่างเป็นระเบียบ เพื่อให้อ่านและแก้ไขง่าย |
| Minify (ย่อขนาด) | ลบช่องว่าง บรรทัดใหม่ และคอมเมนต์ที่ไม่จำเป็น เพื่อให้ไฟล์เล็กลงและโหลดเร็วขึ้น |
| Indent (การเยื้อง) | ระยะที่ย่อหน้าเข้าไปในแต่ละระดับของโค้ด เลือกได้ 2 ช่องว่าง 4 ช่องว่าง หรือ Tab |
| ตำแหน่งวงเล็บปีกกา | เลือกวาง `{` ไว้บรรทัดเดียวกับตัวเลือก หรือขึ้นบรรทัดใหม่ |
| Selector (ตัวเลือก) | ส่วนที่ระบุว่าสไตล์จะใช้กับองค์ประกอบใด เช่น `.btn`, `#header`, `a:hover` |
| Declaration (การประกาศ) | คู่ "คุณสมบัติ: ค่า" ที่อยู่ในกฎ เช่น `color: red;` |
| Property (คุณสมบัติ) | ชื่อของสิ่งที่ต้องการกำหนด เช่น `color`, `margin`, `display` |
| Rule (กฎ) | ชุดที่ประกอบด้วย selector และบล็อก `{ ... }` ที่มี declaration อยู่ภายใน |
| At-rule | คำสั่งที่ขึ้นต้นด้วย `@` เช่น `@media`, `@import`, `@keyframes`, `@font-face` |
| Media Query | เงื่อนไขใน `@media` ที่ทำให้สไตล์ทำงานเฉพาะบางหน้าจอ เช่น ความกว้างไม่เกิน 600px |
| Keyframes | `@keyframes` ใช้กำหนดขั้นตอนของแอนิเมชัน เช่น `from` และ `to` |
| Shorthand / Longhand | Shorthand คือคุณสมบัติรวม เช่น `margin` ส่วน Longhand คือแบบแยก เช่น `margin-left` |
| Vendor prefix | คำนำหน้าเฉพาะเบราว์เซอร์ เช่น `-webkit-` และ `-moz-` |
| `!important` | บังคับให้ค่านั้นมีน้ำหนักเหนือค่าอื่น ควรใช้เท่าที่จำเป็น เพราะทำให้แก้สไตล์ภายหลังยาก |
| Custom property | ตัวแปร CSS ที่ขึ้นต้นด้วย `--` เช่น `--main-color` และเรียกใช้ด้วย `var()` |
| เรียงคุณสมบัติ A–Z | เรียงชื่อ property ตามตัวอักษรภายในแต่ละบล็อก โดยวาง property ที่มี vendor prefix ไว้ก่อนแบบมาตรฐาน |
| เรียงตามกลุ่ม | จัดกลุ่มตามหน้าที่ ได้แก่ การจัดวาง, ขนาดและขอบ, ตัวอักษร, ภาพลักษณ์ และอื่น ๆ |
| คอมเมนต์ | ข้อความอธิบายในรูป `/* ... */` คอมเมนต์ที่ขึ้นต้นด้วย `/*!` มักเป็นข้อความลิขสิทธิ์ จึงไม่ถูกลบ |
| HEX | รหัสสีฐานสิบหก เช่น `#3b82f6` (3, 4, 6 หรือ 8 หลัก โดย 4 และ 8 หลักมีค่าความโปร่งใส) |
| RGB | ระบุสีจากสีแดง เขียว น้ำเงิน เช่น `rgb(59, 130, 246)` |
| HSL | ระบุสีจากเฉดสี ความอิ่มตัว และความสว่าง เช่น `hsl(217, 91%, 60%)` |
| Lint (ตรวจสอบ) | การตรวจโค้ดหาข้อผิดพลาดและจุดที่ควรแก้ เช่น วงเล็บไม่ครบ ค่าว่าง คุณสมบัติซ้ำ หรือ selector ซ้ำ |
| Diff (เปรียบเทียบ) | แสดงบรรทัดที่ถูกลบ (สีแดง) และบรรทัดที่เพิ่ม (สีเขียว) เมื่อเทียบกับต้นฉบับ |
| gzip | การบีบอัดไฟล์ที่เซิร์ฟเวอร์ใช้ตอนส่งไปยังเบราว์เซอร์ ตัวเลขในแท็บสถิติเป็นค่าโดยประมาณ |
| เครื่องหมายคำพูด | เลือกแปลงสตริงให้ใช้ `"` หรือ `'` เหมือนกันทั้งไฟล์ (ไม่แตะต้อง `@charset`) |
| ตัดบรรทัดยาว | ขึ้นบรรทัดใหม่ที่เครื่องหมายจุลภาคของค่าที่ยาวเกิน 120 ตัวอักษร เช่น `transition` หรือ `font-family` |
| SCSS / LESS | ภาษาต่อยอดจาก CSS ที่รองรับตัวแปรและการซ้อนกฎ เครื่องมือนี้รองรับเฉพาะโครงสร้างพื้นฐาน |
| ลิงก์แชร์ | ลิงก์ที่เก็บโค้ดไว้หลังเครื่องหมาย `#` ผู้รับเปิดลิงก์แล้วจะเห็นโค้ดชุดเดียวกัน โดยไม่มีการอัปโหลด |