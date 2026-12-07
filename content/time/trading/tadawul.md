---
title: เวลาเปิดปิด ตลาดหลักทรัพย์ซาอุดีอาระเบีย (ทาดาวุล)
h1: เวลาเปิดปิด ตลาดหลักทรัพย์ซาอุดีอาระเบีย (ทาดาวุล)
description: ดูเวลาเปิดปิดตลาดหุ้นซาอุดีอาระเบีย (ทาดาวุล) แบบเรียลไทม์ แปลงเป็นเวลาไทยอัตโนมัติ พร้อมนับถอยหลัง ตรวจวันหยุด ตั้งเตือนลงปฏิทิน ใช้ฟรีไม่ต้องโหลดแอป
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-07T09:00:00+07:00'
weight: 197
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิด ตลาดหลักทรัพย์ซาอุดีอาระเบีย (ทาดาวุล)
- เวลาเปิดปิด ตลาดหลักทรัพย์ซาอุดีอาระเบีย (ทาดาวุล) ออนไลน์
- เวลาและนาฬิกา
- ตลาดหุ้นซาอุดีอาระเบีย เปิดกี่โมง
- เวลา Tadawul ตามเวลาไทย
- วันหยุดตลาดหุ้นซาอุดีอาระเบีย
---

<style>
.tdw{margin:16px 0;color:inherit}
.tdw *{box-sizing:border-box}
.tdw-card{border:1px solid rgba(127,127,127,.35);border-radius:14px;padding:16px;margin:12px 0;background:rgba(127,127,127,.07)}
.tdw-h{font-size:1.05rem;font-weight:700;margin:0 0 10px}
.tdw-row{display:flex;flex-wrap:wrap;gap:14px;margin-top:12px}
.tdw-col{flex:1 1 220px;min-width:0}
.tdw-lab{font-size:.82rem;opacity:.75}
.tdw-big{font-size:1.65rem;font-weight:700;font-variant-numeric:tabular-nums}
.tdw-badge{display:inline-block;padding:6px 16px;border-radius:999px;color:#fff;font-weight:700;font-size:1.05rem}
.st-open{background:#12805c}
.st-pre{background:#b86e00}
.st-closing{background:#c2410c}
.st-tal{background:#7c3aed}
.st-post{background:#2b5fb4}
.st-closed{background:#6b7280}
.tdw-bar{height:10px;border-radius:99px;background:rgba(127,127,127,.28);overflow:hidden;margin-top:14px}
.tdw-fill{height:100%;width:0;background:#12805c;transition:width .5s}
.tdw-wrap{overflow-x:auto}
.tdw-table{width:100%;border-collapse:collapse;font-size:.92rem}
.tdw-table th,.tdw-table td{padding:8px 10px;border-bottom:1px solid rgba(127,127,127,.28);text-align:left;vertical-align:top}
.tdw-table tr.tdw-now{background:rgba(18,128,92,.18)}
.tdw select,.tdw input,.tdw button{font:inherit;padding:8px 10px;border-radius:8px;border:1px solid rgba(127,127,127,.55);background:transparent;color:inherit;max-width:100%}
.tdw select option{color:#000}
.tdw button{cursor:pointer;background:#0b6b4f;color:#fff;border-color:#0b6b4f}
.tdw-note{font-size:.84rem;opacity:.8;margin:8px 0 0}
.tdw-ctl{display:flex;flex-wrap:wrap;gap:10px;align-items:center}
.tdw-list{margin:6px 0 0;padding-left:20px}
</style>
<div class="tdw" id="tdw-app">
<div class="tdw-card">
<label class="tdw-lab" for="tdw-tz">เลือกเขตเวลาของคุณ</label>
<div class="tdw-ctl"><select id="tdw-tz"></select></div>
</div>
<div class="tdw-card">
<h2 class="tdw-h">สถานะตลาดตอนนี้</h2>
<span id="tdw-badge" class="tdw-badge st-closed">กำลังโหลด…</span>
<p id="tdw-desc" class="tdw-note"></p>
<div class="tdw-row">
<div class="tdw-col"><div class="tdw-lab">เวลาริยาด (UTC+3)</div><div class="tdw-big" id="tdw-rt">--:--:--</div><div class="tdw-lab" id="tdw-rd"></div></div>
<div class="tdw-col"><div class="tdw-lab" id="tdw-ul">เวลาของคุณ</div><div class="tdw-big" id="tdw-ut">--:--:--</div><div class="tdw-lab" id="tdw-ud"></div></div>
</div>
<div class="tdw-row">
<div class="tdw-col"><div class="tdw-lab" id="tdw-nl">ช่วงถัดไป</div><div class="tdw-big" id="tdw-nc">--</div></div>
<div class="tdw-col"><div class="tdw-lab">เปิดซื้อขายปกติรอบถัดไปอีก</div><div class="tdw-big" id="tdw-oc">--</div><div class="tdw-lab" id="tdw-ot"></div></div>
</div>
<div class="tdw-bar"><div class="tdw-fill" id="tdw-fill"></div></div>
<p class="tdw-note">แถบความคืบหน้าของวัน: 09:30 ถึง 16:00 น. เวลาริยาด (เฉพาะวันทำการ)</p>
</div>
<div class="tdw-card">
<h2 class="tdw-h">ตารางช่วงเวลาซื้อขาย</h2>
<div class="tdw-wrap">
<table class="tdw-table">
<thead><tr><th>ช่วงเวลา</th><th>เวลาริยาด</th><th id="tdw-uh">เวลาของคุณ</th><th>ความหมาย</th></tr></thead>
<tbody id="tdw-rows"></tbody>
</table>
</div>
<p class="tdw-note">ซื้อขายวันอาทิตย์ถึงพฤหัสบดี หยุดวันศุกร์และเสาร์ ซาอุดีอาระเบียไม่ใช้เวลาออมแสง (UTC+3 ตลอดปี)</p>
</div>
<div class="tdw-card">
<h2 class="tdw-h">วันทำการถัดไป และตรวจสอบวันที่</h2>
<div class="tdw-lab">5 วันทำการถัดไป</div>
<ul class="tdw-list" id="tdw-next"></ul>
<div class="tdw-ctl" style="margin-top:12px"><input type="date" id="tdw-date" aria-label="เลือกวันที่"><button type="button" id="tdw-check">ตรวจสอบวันที่</button></div>
<p class="tdw-note" id="tdw-result">เลือกวันที่เพื่อตรวจว่าตลาดเปิดหรือหยุด</p>
</div>
<div class="tdw-card">
<h2 class="tdw-h">เตือนความจำลงปฏิทิน (ไฟล์ .ics)</h2>
<div class="tdw-ctl">
<select id="tdw-ics-ev" aria-label="เลือกช่วงที่ต้องการเตือน"><option value="pre">เริ่ม Opening Auction (09:30 ริยาด)</option><option value="open" selected>เปิดซื้อขายปกติ (10:00 ริยาด)</option><option value="closing">เริ่ม Closing Auction (15:00 ริยาด)</option></select>
<button type="button" id="tdw-ics-btn">ดาวน์โหลด .ics</button>
</div>
<p class="tdw-note">ไฟล์จะตั้งเหตุการณ์ซ้ำทุกวันอาทิตย์ถึงพฤหัสบดี พร้อมแจ้งเตือนล่วงหน้า 15 นาที เปิดด้วย Google Calendar, Apple Calendar หรือ Outlook</p>
</div>
<div class="tdw-card">
<h2 class="tdw-h">เทียบช่วงเวลาซ้อนทับกับตลาดอื่น</h2>
<div class="tdw-wrap">
<table class="tdw-table">
<thead><tr><th>ตลาด</th><th>เวลาท้องถิ่น</th><th>ซ้อนทับกับช่วงซื้อขายปกติของทาดาวุล</th><th>ช่วงที่ซ้อนทับ (เวลาของคุณ)</th></tr></thead>
<tbody id="tdw-ov"></tbody>
</table>
</div>
<p class="tdw-note">คำนวณจากเวลาเปิดปิดโดยรวมของแต่ละตลาด ณ วันนี้ (รวมช่วงพักกลางวัน ถ้ามี) และไม่พิจารณาวันหยุดหรือวันทำการที่ต่างกัน</p>
</div>
</div>
<script>
(function(){
var MIN = 60000;
var DAY = 86400000;
var OFF = 180;
var RIYADH = 'Asia/Riyadh';
var WD = ['อาทิตย์','จันทร์','อังคาร','พุธ','พฤหัสบดี','ศุกร์','เสาร์'];
var MO = ['ม.ค.','ก.พ.','มี.ค.','เม.ย.','พ.ค.','มิ.ย.','ก.ค.','ส.ค.','ก.ย.','ต.ค.','พ.ย.','ธ.ค.'];
var SESS = [
  {id:'pre', start:570, end:600, label:'ก่อนเปิด – Opening Auction', name:'Opening Auction', nxt:'เริ่ม Opening Auction', desc:'รับคำสั่งเพื่อหาราคาเปิดด้วยการประมูล ยังไม่จับคู่ต่อเนื่อง'},
  {id:'open', start:600, end:900, label:'เปิดซื้อขาย – Market Open', name:'Market Open (ซื้อขายปกติ)', nxt:'เปิดซื้อขายปกติ', desc:'จับคู่คำสั่งซื้อขายต่อเนื่อง เป็นช่วงหลักของวัน'},
  {id:'closing', start:900, end:910, label:'ประมูลราคาปิด – Closing Auction', name:'Closing Auction', nxt:'เริ่ม Closing Auction', desc:'หาราคาปิดของวันด้วยการประมูล ตลาดจะปิดจับคู่แบบสุ่มเวลาเล็กน้อย'},
  {id:'tal', start:910, end:920, label:'Trade at Last', name:'Trade at Last', nxt:'เริ่ม Trade at Last', desc:'ซื้อขายที่ราคาปิดของวันนั้น'},
  {id:'post', start:920, end:960, label:'หลังซื้อขาย – Post-trade', name:'Post-trade', nxt:'เริ่ม Post-trade', desc:'ช่วงหลังการซื้อขาย ไม่ใช่ช่วงจับคู่ปกติ'},
  {id:'closed', start:960, end:960, label:'ปิดทำการ', name:'ปิด', nxt:'ตลาดปิดประจำวัน', desc:''}
];
var HOL = [
  {a:20260222, b:20260222, n:'วันสถาปนาซาอุดีอาระเบีย'},
  {a:20260317, b:20260323, n:'วันหยุดอีดอัลฟิฏร์'},
  {a:20260524, b:20260528, n:'วันหยุดอีดอัลอัฎฮา'},
  {a:20260923, b:20260923, n:'วันชาติซาอุดีอาระเบีย'}
];
var FIXED = {'222':'วันสถาปนาซาอุดีอาระเบีย (22 ก.พ.)', '923':'วันชาติซาอุดีอาระเบีย (23 ก.ย.)'};
var ZONES = [
  ['Asia/Bangkok','กรุงเทพฯ (UTC+7)'],
  ['Asia/Jakarta','จาการ์ตา WIB (UTC+7)'],
  ['Asia/Makassar','มากัสซาร์ WITA (UTC+8)'],
  ['Asia/Jayapura','จายาปุระ WIT (UTC+9)'],
  ['Asia/Singapore','สิงคโปร์ (UTC+8)'],
  ['Asia/Kuala_Lumpur','กัวลาลัมเปอร์ (UTC+8)'],
  ['Asia/Hong_Kong','ฮ่องกง (UTC+8)'],
  ['Asia/Tokyo','โตเกียว (UTC+9)'],
  ['Asia/Dubai','ดูไบ (UTC+4)'],
  ['Asia/Riyadh','ริยาด (UTC+3)'],
  ['Europe/London','ลอนดอน'],
  ['Europe/Berlin','เบอร์ลิน'],
  ['America/New_York','นิวยอร์ก'],
  ['America/Los_Angeles','ลอสแอนเจลิส'],
  ['Australia/Sydney','ซิดนีย์']
];
var MK = [
  {n:'NYSE / Nasdaq (สหรัฐฯ)', tz:'America/New_York', o:570, c:960},
  {n:'LSE (ลอนดอน)', tz:'Europe/London', o:480, c:990},
  {n:'Xetra (เยอรมนี)', tz:'Europe/Berlin', o:540, c:1050},
  {n:'DFM (ดูไบ)', tz:'Asia/Dubai', o:600, c:885},
  {n:'SET (ไทย)', tz:'Asia/Bangkok', o:600, c:990},
  {n:'IDX (อินโดนีเซีย)', tz:'Asia/Jakarta', o:540, c:950},
  {n:'SGX (สิงคโปร์)', tz:'Asia/Singapore', o:540, c:1020},
  {n:'HKEX (ฮ่องกง)', tz:'Asia/Hong_Kong', o:570, c:960},
  {n:'TSE (โตเกียว)', tz:'Asia/Tokyo', o:540, c:930}
];
var SHIFTS = [-1, 0, 1];
var root = document.getElementById('tdw-app');
if (!root) { return; }
var lastKey = 0;
function $(id) { return document.getElementById(id); }
function p2(n) { return String(n).padStart(2, '0'); }
function gte(a, b) { return Math.sign(a - b) !== -1; }
function gt(a, b) { return Math.sign(a - b) === 1; }
function lte(a, b) { return Math.sign(a - b) !== 1; }
function inR(k, a, b) { return gte(k, a) ? lte(k, b) : false; }
function mk(tag, text, cls) {
  var e = document.createElement(tag);
  if (text !== undefined) { e.textContent = text; }
  if (cls) { e.className = cls; }
  return e;
}
function clr(n) { while (n.firstChild) { n.removeChild(n.firstChild); } }
function hm(mins) { return p2(Math.floor(mins / 60)) + ':' + p2(mins % 60); }
function fmt(ms, tz, withSec) {
  try {
    var o = {timeZone: tz, hourCycle: 'h23', hour: '2-digit', minute: '2-digit'};
    if (withSec) { o.second = '2-digit'; }
    return new Intl.DateTimeFormat('en-GB', o).format(new Date(ms));
  } catch (e) { return '--:--'; }
}
function dstr(ms, tz) {
  try {
    return new Intl.DateTimeFormat('en-CA', {timeZone: tz, year: 'numeric', month: '2-digit', day: '2-digit'}).format(new Date(ms));
  } catch (e) { return ''; }
}
function shiftTag(ms, tz) {
  try {
    var a = Date.parse(dstr(ms, tz) + 'T00:00:00Z');
    var b = Date.parse(dstr(ms, RIYADH) + 'T00:00:00Z');
    var s = Math.round((a - b) / DAY);
    return s ? ' (' + (Math.sign(s) === 1 ? '+' : '') + s + ' วัน)' : '';
  } catch (e) { return ''; }
}
function tzOffset(tz, ms) {
  try {
    var parts = new Intl.DateTimeFormat('en-US', {timeZone: tz, hourCycle: 'h23', year: 'numeric', month: '2-digit', day: '2-digit', hour: '2-digit', minute: '2-digit', second: '2-digit'}).formatToParts(new Date(ms));
    var o = {};
    parts.forEach(function (p) { o[p.type] = p.value; });
    var asUTC = Date.UTC(Number(o.year), Number(o.month) - 1, Number(o.day), Number(o.hour) % 24, Number(o.minute), Number(o.second));
    return Math.round((asUTC - Math.floor(ms / 1000) * 1000) / MIN);
  } catch (e) { return 0; }
}
function offLabel(min) {
  var a = Math.abs(min);
  return 'UTC' + (Math.sign(min) === -1 ? '-' : '+') + Math.floor(a / 60) + (a % 60 ? ':' + p2(a % 60) : '');
}
function rparts(now) {
  var r = new Date(now + OFF * MIN);
  return {y: r.getUTCFullYear(), m: r.getUTCMonth() + 1, d: r.getUTCDate(), dow: r.getUTCDay(), min: r.getUTCHours() * 60 + r.getUTCMinutes() + r.getUTCSeconds() / 60};
}
function thaiDate(y, m, d) {
  var dow = new Date(Date.UTC(y, m - 1, d)).getUTCDay();
  return 'วัน' + WD[dow] + 'ที่ ' + d + ' ' + MO[m - 1] + ' ' + y;
}
function dayInfo(y, m, d) {
  var dow = new Date(Date.UTC(y, m - 1, d)).getUTCDay();
  if (dow === 5 || dow === 6) { return {ok: false, why: 'วันหยุดสุดสัปดาห์ (ศุกร์–เสาร์)'}; }
  var key = y * 10000 + m * 100 + d;
  var found = '';
  HOL.forEach(function (h) { if (inR(key, h.a, h.b)) { found = h.n; } });
  if (found) { return {ok: false, why: found}; }
  var f = FIXED[String(m * 100 + d)];
  if (f) { return {ok: false, why: f}; }
  return {ok: true, why: ''};
}
function statusAt(now) {
  var rp = rparts(now);
  var info = dayInfo(rp.y, rp.m, rp.d);
  if (!info.ok) { return {id: 'closed', why: info.why}; }
  var cur = null;
  SESS.forEach(function (s) { if (gte(rp.min, s.start)) { cur = s; } });
  if (!cur) { return {id: 'closed', why: 'ยังไม่ถึงเวลาเริ่มรับคำสั่ง (ก่อน 09:30 น. เวลาริยาด)'}; }
  if (cur.id === 'closed') { return {id: 'closed', why: 'หมดเวลาทำการของวันนี้ (หลัง 16:00 น. เวลาริยาด)'}; }
  return {id: cur.id, why: ''};
}
function nextStart(now, onlyId) {
  var rp = rparts(now);
  for (var k = 0; k !== 41; k++) {
    var dt = new Date(Date.UTC(rp.y, rp.m - 1, rp.d + k));
    var info = dayInfo(dt.getUTCFullYear(), dt.getUTCMonth() + 1, dt.getUTCDate());
    if (info.ok) {
      var base = Date.UTC(rp.y, rp.m - 1, rp.d + k) - OFF * MIN;
      for (var j = 0; j !== SESS.length; j++) {
        var s = SESS[j];
        if (onlyId === null || s.id === onlyId) {
          var t = base + s.start * MIN;
          if (gt(t, now)) { return {t: t, s: s}; }
        }
      }
    }
  }
  return null;
}
function fmtDur(ms) {
  var s = Math.max(0, Math.floor(ms / 1000));
  var d = Math.floor(s / 86400);
  var h = Math.floor((s % 86400) / 3600);
  var m = Math.floor((s % 3600) / 60);
  var x = s % 60;
  return (d ? d + ' วัน ' : '') + p2(h) + ':' + p2(m) + ':' + p2(x);
}
function durHM(mn) {
  var h = Math.floor(mn / 60);
  var m = mn % 60;
  return ((h ? h + ' ชม. ' : '') + (m ? m + ' นาที' : '')).trim();
}
var sel = $('tdw-tz');
function initZones() {
  var dev = 'UTC';
  try { dev = Intl.DateTimeFormat().resolvedOptions().timeZone || 'UTC'; } catch (e) { dev = 'UTC'; }
  var first = mk('option', 'เขตเวลาอุปกรณ์ของคุณ: ' + dev);
  first.value = dev;
  sel.appendChild(first);
  ZONES.forEach(function (z) {
    var o = mk('option', z[1]);
    o.value = z[0];
    sel.appendChild(o);
  });
  var saved = null;
  try { saved = localStorage.getItem('tdw_tz'); } catch (e) { saved = null; }
  if (saved) {
    var ok = Array.prototype.some.call(sel.options, function (o) { return o.value === saved; });
    if (ok) { sel.value = saved; }
  }
}
function renderTable() {
  var tz = sel.value;
  var rp = rparts(Date.now());
  var base = Date.UTC(rp.y, rp.m - 1, rp.d) - OFF * MIN;
  var body = $('tdw-rows');
  clr(body);
  $('tdw-uh').textContent = 'เวลาของคุณ (' + tz + ')';
  SESS.forEach(function (s) {
    if (s.id === 'closed') { return; }
    var a = base + s.start * MIN;
    var b = base + s.end * MIN;
    var tr = mk('tr');
    tr.id = 'tdw-r-' + s.id;
    tr.appendChild(mk('td', s.name));
    tr.appendChild(mk('td', hm(s.start) + '–' + hm(s.end)));
    tr.appendChild(mk('td', fmt(a, tz) + '–' + fmt(b, tz) + shiftTag(a, tz)));
    tr.appendChild(mk('td', s.desc));
    body.appendChild(tr);
  });
}
function renderNext() {
  var ul = $('tdw-next');
  clr(ul);
  var rp = rparts(Date.now());
  var found = 0;
  for (var k = 0; k !== 40; k++) {
    if (found === 5) { break; }
    var dt = new Date(Date.UTC(rp.y, rp.m - 1, rp.d + k));
    var y = dt.getUTCFullYear();
    var m = dt.getUTCMonth() + 1;
    var d = dt.getUTCDate();
    if (dayInfo(y, m, d).ok) {
      found++;
      ul.appendChild(mk('li', thaiDate(y, m, d) + (k === 0 ? ' (วันนี้)' : '')));
    }
  }
}
function renderOverlap() {
  var tz = sel.value;
  var now = Date.now();
  var rp = rparts(now);
  var mid = Date.UTC(rp.y, rp.m - 1, rp.d);
  var t0 = mid - OFF * MIN + 600 * MIN;
  var t1 = mid - OFF * MIN + 900 * MIN;
  var body = $('tdw-ov');
  clr(body);
  MK.forEach(function (m) {
    var off = tzOffset(m.tz, now);
    var lm = mid - off * MIN;
    var best = 0;
    var bs = 0;
    var be = 0;
    SHIFTS.forEach(function (k) {
      var o = lm + k * DAY + m.o * MIN;
      var c = lm + k * DAY + m.c * MIN;
      var s = Math.max(o, t0);
      var e = Math.min(c, t1);
      if (gt(e - s, best)) { best = e - s; bs = s; be = e; }
    });
    var tr = mk('tr');
    tr.appendChild(mk('td', m.n));
    tr.appendChild(mk('td', hm(m.o) + '–' + hm(m.c)));
    tr.appendChild(mk('td', best === 0 ? 'ไม่ซ้อนทับ' : durHM(Math.round(best / MIN))));
    tr.appendChild(mk('td', best === 0 ? '—' : fmt(bs, tz) + '–' + fmt(be, tz) + shiftTag(bs, tz)));
    body.appendChild(tr);
  });
}
function doCheck() {
  var out = $('tdw-result');
  var p = $('tdw-date').value.split('-').map(Number);
  if (p.length !== 3 || isNaN(p[0]) || isNaN(p[1]) || isNaN(p[2])) {
    out.textContent = 'กรุณาเลือกวันที่';
    return;
  }
  var info = dayInfo(p[0], p[1], p[2]);
  var txt = thaiDate(p[0], p[1], p[2]) + ': ';
  txt += info.ok ? 'ตลาดเปิดทำการ (ซื้อขายปกติ 10:00–15:00 น. เวลาริยาด)' : 'ตลาดปิด – ' + info.why;
  if (info.ok ? Math.sign(p[0] - 2026) === 1 : false) {
    txt += ' | หมายเหตุ: วันหยุดอีดของปีนี้ยังไม่อยู่ในระบบ โปรดตรวจประกาศของ Saudi Exchange';
  }
  out.textContent = txt;
}
function downloadIcs() {
  var id = $('tdw-ics-ev').value;
  var nx = nextStart(Date.now(), id);
  if (!nx) { return; }
  var dur = {pre: 'PT30M', open: 'PT5H', closing: 'PT10M'}[id];
  var title = {pre: 'ทาดาวุล: เริ่ม Opening Auction', open: 'ทาดาวุล: เปิดซื้อขายปกติ', closing: 'ทาดาวุล: เริ่ม Closing Auction'}[id];
  var stamp = new Date().toISOString().replace(/[-:]/g, '').split('.')[0] + 'Z';
  var start = new Date(nx.t).toISOString().replace(/[-:]/g, '').split('.')[0] + 'Z';
  var lines = [
    'BEGIN:VCALENDAR',
    'VERSION:2.0',
    'PRODID:-//Tadawul Hours//TH',
    'CALSCALE:GREGORIAN',
    'BEGIN:VEVENT',
    'UID:tadawul-' + id + '-' + start + '@tool',
    'DTSTAMP:' + stamp,
    'DTSTART:' + start,
    'DURATION:' + dur,
    'RRULE:FREQ=WEEKLY;BYDAY=SU,MO,TU,WE,TH',
    'SUMMARY:' + title,
    'DESCRIPTION:เวลาอ้างอิงริยาด UTC+3 ตรวจวันหยุดอีดกับประกาศของ Saudi Exchange',
    'BEGIN:VALARM',
    'ACTION:DISPLAY',
    'DESCRIPTION:' + title,
    'TRIGGER:-PT15M',
    'END:VALARM',
    'END:VEVENT',
    'END:VCALENDAR'
  ];
  var blob = new Blob([lines.join('\r\n')], {type: 'text/calendar;charset=utf-8'});
  var url = URL.createObjectURL(blob);
  var a = document.createElement('a');
  a.href = url;
  a.download = 'tadawul-' + id + '.ics';
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  setTimeout(function () { URL.revokeObjectURL(url); }, 1500);
}
function tick() {
  var now = Date.now();
  var tz = sel.value;
  var rp = rparts(now);
  var key = rp.y * 10000 + rp.m * 100 + rp.d;
  if (key !== lastKey) {
    lastKey = key;
    renderTable();
    renderNext();
    renderOverlap();
  }
  var st = statusAt(now);
  var meta = SESS.filter(function (s) { return s.id === st.id; })[0];
  $('tdw-badge').textContent = meta.label;
  $('tdw-badge').className = 'tdw-badge st-' + st.id;
  $('tdw-desc').textContent = st.id === 'closed' ? 'สาเหตุ: ' + st.why : meta.desc;
  $('tdw-rt').textContent = fmt(now, RIYADH, true);
  $('tdw-rd').textContent = thaiDate(rp.y, rp.m, rp.d);
  $('tdw-ul').textContent = 'เวลาของคุณ (' + tz + ', ' + offLabel(tzOffset(tz, now)) + ')';
  $('tdw-ut').textContent = fmt(now, tz, true);
  $('tdw-ud').textContent = dstr(now, tz);
  var nx = nextStart(now, null);
  if (nx) {
    $('tdw-nl').textContent = 'อีกเท่าไรถึง: ' + nx.s.nxt;
    $('tdw-nc').textContent = fmtDur(nx.t - now);
  }
  var op = nextStart(now, 'open');
  if (op) {
    $('tdw-oc').textContent = fmtDur(op.t - now);
    $('tdw-ot').textContent = dstr(op.t, tz) + ' ' + fmt(op.t, tz) + ' (' + tz + ')';
  }
  var pct = 0;
  if (dayInfo(rp.y, rp.m, rp.d).ok) { pct = Math.min(100, Math.max(0, (rp.min - 570) / 390 * 100)); }
  $('tdw-fill').style.width = pct + '%';
  SESS.forEach(function (s) {
    var r = $('tdw-r-' + s.id);
    if (r) { r.className = s.id === st.id ? 'tdw-now' : ''; }
  });
}
initZones();
var rp0 = rparts(Date.now());
$('tdw-date').value = rp0.y + '-' + p2(rp0.m) + '-' + p2(rp0.d);
sel.addEventListener('change', function () {
  try { localStorage.setItem('tdw_tz', sel.value); } catch (e) { }
  renderTable();
  renderOverlap();
  tick();
});
$('tdw-check').addEventListener('click', doCheck);
$('tdw-date').addEventListener('change', doCheck);
$('tdw-ics-btn').addEventListener('click', downloadIcs);
tick();
setInterval(tick, 1000);
})();
</script>

## วิธีใช้งานเครื่องมือ

1. **เลือกเขตเวลา** จากเมนูด้านบน ระบบตั้งค่าเริ่มต้นเป็นเขตเวลาของอุปกรณ์คุณ และจำค่าที่เลือกไว้ในเบราว์เซอร์
2. **ดูสถานะตลาด** ป้ายสีจะบอกว่าตอนนี้เป็นช่วงใด (ก่อนเปิด ซื้อขายปกติ ประมูลราคาปิด หลังซื้อขาย หรือปิดทำการ) พร้อมสาเหตุเมื่อตลาดปิด
3. **ดูนับถอยหลัง** ตัวเลขแสดงเวลาที่เหลือถึงช่วงถัดไป และถึงการเปิดซื้อขายปกติรอบถัดไป พร้อมวันและเวลาตามเขตเวลาของคุณ
4. **ดูตารางช่วงเวลา** เทียบเวลาริยาดกับเวลาของคุณ แถวที่ไฮไลต์คือช่วงที่กำลังเกิดขึ้น ถ้ามีเครื่องหมาย (+1 วัน) แปลว่าเวลาในเขตของคุณตกวันถัดไป
5. **ตรวจวันทำการ** ดูรายการ 5 วันทำการถัดไป หรือเลือกวันที่ใดก็ได้แล้วกด "ตรวจสอบวันที่"
6. **ตั้งเตือนในปฏิทิน** เลือกช่วงที่ต้องการ แล้วกด "ดาวน์โหลด .ics" เปิดไฟล์เพื่อเพิ่มเหตุการณ์ซ้ำรายสัปดาห์
7. **เทียบกับตลาดอื่น** ตารางด้านล่างช่วยวางแผนว่าจะเทรดหรือติดตามพร้อมกับตลาดใดได้นานเท่าไร

## ช่วงเวลาซื้อขายของทาดาวุล

| ช่วงเวลา | เวลาริยาด (UTC+3) | เวลาไทย / WIB (UTC+7) |
| --- | --- | --- |
| Opening Auction | 09:30–10:00 | 13:30–14:00 |
| Market Open (ซื้อขายปกติ) | 10:00–15:00 | 14:00–19:00 |
| Closing Auction | 15:00–15:10 | 19:00–19:10 |
| Trade at Last | 15:10–15:20 | 19:10–19:20 |
| Post-trade | 15:20–16:00 | 19:20–20:00 |

ตลาดซื้อขายวันอาทิตย์ถึงพฤหัสบดี ตลาดประกาศว่าเวลาซื้อขายในเดือนรอมฎอนไม่เปลี่ยนแปลงในปี 2025 และ 2026 แต่ควรตรวจประกาศใหม่ทุกปี

## วันหยุดตลาด

| วันหยุด | 2026 | 2027 |
| --- | --- | --- |
| วันสถาปนาประเทศ | 22 ก.พ. | 22 ก.พ. |
| อีดอัลฟิฏร์ | ปิด 17–23 มี.ค. (กลับมาซื้อขาย 24 มี.ค.) | ประมาณต้นถึงกลางเดือน มี.ค. (รอประกาศ) |
| อีดอัลอัฎฮา | ปิด 24–28 พ.ค. | ประมาณกลางเดือน พ.ค. (รอประกาศ) |
| วันชาติ | 23 ก.ย. | 23 ก.ย. |

วันหยุดอีดอ้างอิงปฏิทินฮิจเราะห์ จึงขยับไปประมาณ 10–11 วันทุกปี และวันที่จริงขึ้นอยู่กับการประกาศอย่างเป็นทางการ ข้อมูลตรวจสอบล่าสุดเมื่อ 7 ธันวาคม 2026 โปรดยืนยันกับเว็บไซต์ทางการของ [Saudi Exchange](https://www.saudiexchange.sa/) ก่อนตัดสินใจลงทุน

## อธิบายคำศัพท์

- **ทาดาวุล (Tadawul / Saudi Exchange):** ตลาดหลักทรัพย์ซาอุดีอาระเบีย ตั้งอยู่ที่ริยาด ดำเนินการโดยกลุ่ม Saudi Tadawul Group
- **เวลาริยาด (AST, UTC+3):** เวลามาตรฐานของซาอุดีอาระเบีย เร็วกว่า UTC 3 ชั่วโมง และไม่เปลี่ยนตามฤดูกาล
- **เวลาออมแสง (DST):** การปรับเวลาตามฤดูกาลของบางประเทศ ซาอุดีอาระเบียไม่ใช้ จึงต้องระวังเฉพาะตลาดอื่นที่ใช้ เช่น นิวยอร์กและลอนดอน เวลาเปรียบเทียบอาจขยับหนึ่งชั่วโมง
- **Opening Auction:** ช่วงก่อนเปิดตลาด รับคำสั่งซื้อขายเพื่อหาราคาเปิดด้วยการประมูล ยังไม่จับคู่แบบต่อเนื่อง
- **Market Open / Continuous Trading:** ช่วงซื้อขายปกติ จับคู่คำสั่งซื้อขายต่อเนื่องตามราคาและเวลา
- **Closing Auction:** ช่วงประมูลหาราคาปิดของวัน ราคาที่ได้ใช้เป็นราคาปิดและราคาอ้างอิงของวันถัดไป
- **Trade at Last:** ช่วงสั้นหลังประมูลปิด ซื้อขายได้ที่ราคาปิดของวันนั้น
- **Post-trade:** ช่วงหลังการซื้อขาย ไม่ใช่ช่วงจับคู่คำสั่งแบบปกติ
- **ตลาดหลัก (Main Market):** ตลาดสำหรับบริษัทจดทะเบียนที่มีคุณสมบัติตามเกณฑ์หลักของตลาด
- **Nomu (ตลาดคู่ขนาน):** ตลาดสำหรับบริษัทขนาดเล็กถึงกลาง เกณฑ์การเข้าจดทะเบียนผ่อนปรนกว่าตลาดหลัก
- **TASI:** ดัชนีราคาหุ้นรวมของทาดาวุล (Tadawul All Share Index) ใช้ดูภาพรวมตลาดหุ้นซาอุดีอาระเบีย
- **SAR (ริยาลซาอุดีอาระเบีย):** สกุลเงินที่ใช้ซื้อขายในตลาด
- **ขีดจำกัดราคาต่อวัน (Daily Price Limit):** ช่วงที่ราคาขยับได้ต่อวันจากราคาปิดก่อนหน้า ตลาดหลักกำหนดที่ ±10% ส่วนวันแรกของการเข้าจดทะเบียนอาจกว้างกว่านี้
- **T+2:** การชำระราคาและส่งมอบหลักทรัพย์ภายใน 2 วันทำการหลังวันซื้อขาย
- **วันทำการ:** วันที่ตลาดเปิดซื้อขาย ซาอุดีอาระเบียคือวันอาทิตย์ถึงพฤหัสบดี ต่างจากตลาดส่วนใหญ่ที่เป็นวันจันทร์ถึงศุกร์
- **ปฏิทินฮิจเราะห์ / อีด:** ปฏิทินจันทรคติของอิสลามที่กำหนดวันหยุดสำคัญ ได้แก่ อีดอัลฟิฏร์ (หลังรอมฎอน) และอีดอัลอัฎฮา
- **รอมฎอน:** เดือนถือศีลอดของมุสลิม บางตลาดปรับเวลาในเดือนนี้ แต่ทาดาวุลประกาศว่าเวลาซื้อขายไม่เปลี่ยน
- **ไฟล์ .ics:** ไฟล์ปฏิทินมาตรฐานที่นำเข้าได้ทั้ง Google Calendar, Apple Calendar และ Outlook
- **ช่วงเวลาซ้อนทับ (Overlap):** ช่วงที่สองตลาดเปิดพร้อมกัน เหมาะกับการเทียบสภาพคล่องหรือวางแผนติดตามหลายตลาด

## คำถามที่พบบ่อย

**ตลาดหุ้นซาอุดีอาระเบียเปิดกี่โมงตามเวลาไทย?**
ซื้อขายปกติเวลา 10:00–15:00 น. ตามเวลาริยาด ตรงกับ 14:00–19:00 น. ตามเวลาไทยและ WIB ช่วงประมูลก่อนเปิดเริ่ม 13:30 น.

**ทาดาวุลเปิดวันไหนบ้าง?**
เปิดวันอาทิตย์ถึงพฤหัสบดี หยุดวันศุกร์ วันเสาร์ และวันหยุดราชการ เช่น อีดอัลฟิฏร์ อีดอัลอัฎฮา วันสถาปนาประเทศ และวันชาติ

**เดือนรอมฎอนเวลาซื้อขายเปลี่ยนไหม?**
ตลาดประกาศว่าเวลาซื้อขายไม่เปลี่ยนในรอมฎอนปี 2025 และ 2026 แต่ควรตรวจประกาศของตลาดทุกปี

**ซาอุดีอาระเบียใช้เวลาออมแสงหรือไม่?**
ไม่ใช้ ใช้ UTC+3 ตลอดปี ส่วนต่างเวลากับไทยจึงคงที่ที่ 4 ชั่วโมง

**ราคาปิดของทาดาวุลกำหนดอย่างไร?**
ใช้ผลการประมูลในช่วง Closing Auction (15:00–15:10 น. เวลาริยาด) ตลาดจะปิดและจับคู่ในเวลาสุ่มเล็กน้อยภายในช่วงนี้

**เครื่องมือนี้เสียค่าใช้จ่ายหรือไม่?**
ใช้ฟรี ไม่ต้องดาวน์โหลดแอป ทำงานบนเบราว์เซอร์ทั้งมือถือและคอมพิวเตอร์ ข้อมูลนี้ใช้เพื่ออ้างอิงเท่านั้น ไม่ใช่คำแนะนำการลงทุน

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[
{"@type":"Question","name":"ตลาดหุ้นซาอุดีอาระเบียเปิดกี่โมงตามเวลาไทย?","acceptedAnswer":{"@type":"Answer","text":"ซื้อขายปกติเวลา 10:00–15:00 น. ตามเวลาริยาด ตรงกับ 14:00–19:00 น. ตามเวลาไทยและ WIB ช่วงประมูลก่อนเปิดเริ่ม 13:30 น."}},
{"@type":"Question","name":"ทาดาวุลเปิดวันไหนบ้าง?","acceptedAnswer":{"@type":"Answer","text":"เปิดวันอาทิตย์ถึงพฤหัสบดี หยุดวันศุกร์ วันเสาร์ และวันหยุดราชการ เช่น อีดอัลฟิฏร์ อีดอัลอัฎฮา วันสถาปนาประเทศ และวันชาติ"}},
{"@type":"Question","name":"เดือนรอมฎอนเวลาซื้อขายเปลี่ยนไหม?","acceptedAnswer":{"@type":"Answer","text":"ตลาดประกาศว่าเวลาซื้อขายไม่เปลี่ยนในรอมฎอนปี 2025 และ 2026 แต่ควรตรวจประกาศของตลาดทุกปี"}},
{"@type":"Question","name":"ซาอุดีอาระเบียใช้เวลาออมแสงหรือไม่?","acceptedAnswer":{"@type":"Answer","text":"ไม่ใช้ ใช้ UTC+3 ตลอดปี ส่วนต่างเวลากับไทยจึงคงที่ที่ 4 ชั่วโมง"}},
{"@type":"Question","name":"ราคาปิดของทาดาวุลกำหนดอย่างไร?","acceptedAnswer":{"@type":"Answer","text":"ใช้ผลการประมูลในช่วง Closing Auction (15:00–15:10 น. เวลาริยาด) ตลาดจะปิดและจับคู่ในเวลาสุ่มเล็กน้อยภายในช่วงนี้"}},
{"@type":"Question","name":"เครื่องมือนี้เสียค่าใช้จ่ายหรือไม่?","acceptedAnswer":{"@type":"Answer","text":"ใช้ฟรี ไม่ต้องดาวน์โหลดแอป ทำงานบนเบราว์เซอร์ทั้งมือถือและคอมพิวเตอร์"}}
]}
</script>