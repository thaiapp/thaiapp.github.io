---
title: เวลาเปิดปิด Borsa Istanbul ออนไลน์ ฟรี
h1: เวลาเปิดปิด Borsa Istanbul
description: ดูเวลาเปิดปิด Borsa Istanbul (BIST) แบบเรียลไทม์ พร้อมช่วงซื้อขาย วันหยุด และวันเปิดครึ่งวัน แปลงเป็นเวลาไทยหรือเขตเวลาของคุณได้ทันที ใช้ฟรี ไม่ต้องโหลดแอป
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-08T09:00:00+07:00'
weight: 202
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิด Borsa Istanbul
- เวลาเปิดปิด Borsa Istanbul ออนไลน์
- เวลาและนาฬิกา
---

<style>
#bist-tool{--bt-line:rgba(128,128,128,.3);--bt-soft:rgba(128,128,128,.08);--bt-green:#16a34a;--bt-red:#dc2626;--bt-amber:#d97706;--bt-blue:#2563eb;margin:1rem 0;line-height:1.5}
#bist-tool *{box-sizing:border-box}
#bist-tool .bt-card{border:1px solid var(--bt-line);border-radius:12px;padding:14px 16px;margin:0 0 14px;background:var(--bt-soft)}
#bist-tool .bt-h{font-size:1.1rem;font-weight:700;margin:0 0 10px;padding:0;border:0}
#bist-tool .bt-head{display:flex;flex-wrap:wrap;align-items:center;gap:10px;margin-bottom:12px}
#bist-tool .bt-badge{display:inline-block;padding:5px 14px;border-radius:999px;font-weight:700;color:#fff;background:var(--bt-red)}
#bist-tool .bt-badge.is-cont{background:var(--bt-green)}
#bist-tool .bt-badge.is-call{background:var(--bt-amber)}
#bist-tool .bt-badge.is-closed{background:var(--bt-red)}
#bist-tool .bt-sub,#bist-tool .bt-lab{font-size:.9rem;opacity:.8}
#bist-tool .bt-clocks{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px;margin-bottom:12px}
#bist-tool .bt-time{font-size:1.9rem;font-weight:700;font-variant-numeric:tabular-nums;line-height:1.2}
#bist-tool .bt-next{margin:6px 0;font-size:1.05rem}
#bist-tool .bt-count{font-variant-numeric:tabular-nums;font-size:1.25rem}
#bist-tool .bt-warn{margin:10px 0 0;padding:8px 12px;border-radius:8px;border:1px solid var(--bt-amber);font-size:.9rem}
#bist-tool .bt-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px}
#bist-tool .bt-field{display:flex;flex-direction:column;gap:4px;font-size:.9rem}
#bist-tool select,#bist-tool input[type=time]{min-height:42px;padding:8px 10px;border-radius:8px;border:1px solid var(--bt-line);background:Canvas;color:CanvasText;font:inherit}
#bist-tool .bt-btn{display:inline-block;min-height:42px;padding:9px 14px;margin:0 8px 8px 0;border-radius:8px;border:1px solid var(--bt-line);background:Canvas;color:CanvasText;font:inherit;cursor:pointer;text-decoration:none}
#bist-tool .bt-btn:hover{border-color:var(--bt-blue)}
#bist-tool .bt-bar{position:relative;height:38px;border-radius:8px;border:1px solid var(--bt-line);background:var(--bt-soft);overflow:hidden}
#bist-tool .bt-seg{position:absolute;top:0;bottom:0;display:flex;align-items:center;justify-content:center;overflow:hidden;white-space:nowrap;font-size:.75rem;color:#fff}
#bist-tool .bt-seg.k-open,#bist-tool .bt-seg.k-close{background:var(--bt-amber)}
#bist-tool .bt-seg.k-cont{background:var(--bt-green)}
#bist-tool .bt-now{position:absolute;top:0;bottom:0;width:3px;background:var(--bt-blue);box-shadow:0 0 0 1px Canvas}
#bist-tool .bt-ticks{display:flex;justify-content:space-between;font-size:.75rem;opacity:.75;margin-top:4px}
#bist-tool .bt-scroll{overflow-x:auto}
#bist-tool table{width:100%;border-collapse:collapse;font-size:.92rem;margin:0 0 10px}
#bist-tool caption{text-align:left;font-weight:700;padding:4px 0}
#bist-tool th,#bist-tool td{padding:7px 9px;border-bottom:1px solid var(--bt-line);text-align:left;vertical-align:top}
#bist-tool .bt-dot{display:inline-block;width:10px;height:10px;border-radius:50%;margin-right:6px;background:var(--bt-amber)}
#bist-tool .bt-dot.k-cont{background:var(--bt-green)}
#bist-tool .bt-res{margin:10px 0 0;font-weight:600}
</style>
<div id="bist-tool">
<noscript><p>ต้องเปิดใช้งาน JavaScript เพื่อดูสถานะตลาดแบบเรียลไทม์ คุณยังดูตารางเวลาและวันหยุดแบบคงที่ได้ด้านล่าง</p></noscript>
<div class="bt-card">
<div class="bt-head"><span id="bt-badge" class="bt-badge is-closed" role="status" aria-live="polite">กำลังโหลด…</span><span id="bt-sub" class="bt-sub"></span></div>
<div class="bt-clocks">
<div><div class="bt-lab">เวลาที่อิสตันบูล (UTC+3)</div><div id="bt-ist" class="bt-time">--:--:--</div><div id="bt-ist-date" class="bt-lab"></div></div>
<div><div id="bt-loc-name" class="bt-lab">เวลาของคุณ</div><div id="bt-loc" class="bt-time">--:--:--</div><div id="bt-loc-date" class="bt-lab"></div></div>
</div>
<div class="bt-next"><span id="bt-next-label"></span> <strong id="bt-count" class="bt-count">--:--:--</strong></div>
<div id="bt-cont" class="bt-lab"></div>
<p id="bt-note" class="bt-warn" hidden></p>
</div>
<div class="bt-card">
<div class="bt-grid">
<label class="bt-field"><span>เขตเวลาของคุณ</span><select id="bt-tz"></select></label>
<label class="bt-field"><span>รูปแบบเวลา</span><select id="bt-fmt"><option value="24">24 ชั่วโมง (14:00)</option><option value="12">12 ชั่วโมง (2:00 PM)</option></select></label>
</div>
</div>
<div class="bt-card">
<h2 class="bt-h">ไทม์ไลน์วันนี้ (เวลาอิสตันบูล)</h2>
<div id="bt-bar" class="bt-bar"></div>
<div class="bt-ticks"><span>09:30</span><span>12:00</span><span>15:00</span><span>18:30</span></div>
<p id="bt-bar-msg" class="bt-lab"></p>
</div>
<div class="bt-card">
<h2 class="bt-h">ช่วงซื้อขายตามเวลาของคุณ</h2>
<div class="bt-scroll"><table><caption>วันทำการปกติ</caption><thead><tr><th>ช่วง</th><th>เวลาอิสตันบูล</th><th>เวลาของคุณ</th><th>คำอธิบาย</th></tr></thead><tbody id="bt-tb-full"></tbody></table></div>
<div class="bt-scroll"><table><caption>วันเปิดครึ่งวัน (วันก่อนวันหยุดยาว)</caption><thead><tr><th>ช่วง</th><th>เวลาอิสตันบูล</th><th>เวลาของคุณ</th><th>คำอธิบาย</th></tr></thead><tbody id="bt-tb-half"></tbody></table></div>
</div>
<div class="bt-card">
<h2 class="bt-h">วันหยุดตลาดที่กำลังจะมาถึง</h2>
<div class="bt-scroll"><table><thead><tr><th>วันที่ (เวลาอิสตันบูล)</th><th>สถานะ</th><th>วันหยุด</th><th>อีกกี่วัน</th></tr></thead><tbody id="bt-tb-hol"></tbody></table></div>
<p id="bt-hol-note" class="bt-lab"></p>
</div>
<div class="bt-card">
<h2 class="bt-h">เทียบเวลาว่างของคุณกับ BIST</h2>
<div class="bt-grid">
<label class="bt-field"><span>ว่างตั้งแต่ (เวลาของคุณ)</span><input type="time" id="bt-from" value="19:00"></label>
<label class="bt-field"><span>ถึง (เวลาของคุณ)</span><input type="time" id="bt-to" value="23:00"></label>
</div>
<p id="bt-ov" class="bt-res"></p>
</div>
<div class="bt-card">
<h2 class="bt-h">ตั้งเตือนเวลาตลาดเปิดปิด</h2>
<button type="button" id="bt-ics" class="bt-btn">ดาวน์โหลดปฏิทิน (.ics)</button><a id="bt-gcal" class="bt-btn" target="_blank" rel="noopener noreferrer">เพิ่มใน Google Calendar</a>
<div><label><input type="checkbox" id="bt-notify"> แจ้งเตือนในเบราว์เซอร์ก่อนตลาดเปิดหรือปิด 15 นาที (ต้องเปิดหน้านี้ค้างไว้)</label></div>
<p id="bt-notify-msg" class="bt-lab"></p>
<p class="bt-lab">ปฏิทินเป็นรอบซ้ำวันจันทร์ถึงศุกร์ ไม่ได้ตัดวันหยุดตลาดออก ข้อมูลอ้างอิงจากประกาศของ Borsa Istanbul ไม่รวมการปิดฉุกเฉิน และไม่ใช่คำแนะนำการลงทุน</p>
</div>
</div>
<script>
(function () {
  'use strict';
  var root = document.getElementById('bist-tool');
  if (!root) { return; }
  var IST = 'Europe/Istanbul';
  var IST_OFF = 180;
  var RELIGIOUS_THROUGH = 2026;
  var N_NY = 'วันขึ้นปีใหม่';
  var N_RAM = 'วันอีดิลฟิตริ (Ramazan Bayramı)';
  var N_NAT = 'วันอธิปไตยแห่งชาติและวันเด็ก';
  var N_LAB = 'วันแรงงานและความสามัคคี';
  var N_ATA = 'วันรำลึกอตาเติร์ก เยาวชนและกีฬา';
  var N_ADHA = 'วันอีดิลอัฎฮา (Kurban Bayramı)';
  var N_DEM = 'วันประชาธิปไตยและความสามัคคีแห่งชาติ';
  var N_VIC = 'วันแห่งชัยชนะ';
  var N_REP = 'วันสาธารณรัฐ (Cumhuriyet Bayramı)';
  // [from, to, type c=closed h=half day, name, provisional]
  // To update next year: add the official list and raise RELIGIOUS_THROUGH.
  var HOL = [
    ['2026-01-01', '2026-01-01', 'c', N_NY, 0],
    ['2026-03-19', '2026-03-19', 'h', N_RAM, 0],
    ['2026-03-20', '2026-03-22', 'c', N_RAM, 0],
    ['2026-04-23', '2026-04-23', 'c', N_NAT, 0],
    ['2026-05-01', '2026-05-01', 'c', N_LAB, 0],
    ['2026-05-19', '2026-05-19', 'c', N_ATA, 0],
    ['2026-05-26', '2026-05-26', 'h', N_ADHA, 0],
    ['2026-05-27', '2026-05-30', 'c', N_ADHA, 0],
    ['2026-07-15', '2026-07-15', 'c', N_DEM, 0],
    ['2026-08-30', '2026-08-30', 'c', N_VIC, 0],
    ['2026-10-28', '2026-10-28', 'h', N_REP, 0],
    ['2026-10-29', '2026-10-29', 'c', N_REP, 0],
    ['2027-01-01', '2027-01-01', 'c', N_NY, 1],
    ['2027-04-23', '2027-04-23', 'c', N_NAT, 1],
    ['2027-05-01', '2027-05-01', 'c', N_LAB, 1],
    ['2027-05-19', '2027-05-19', 'c', N_ATA, 1],
    ['2027-07-15', '2027-07-15', 'c', N_DEM, 1],
    ['2027-08-30', '2027-08-30', 'c', N_VIC, 1],
    ['2027-10-28', '2027-10-28', 'h', N_REP, 1],
    ['2027-10-29', '2027-10-29', 'c', N_REP, 1]
  ];
  var TZS = [
    ['auto', 'ตามอุปกรณ์ของฉัน'],
    ['Asia/Bangkok', 'ไทย / เวียดนาม'],
    ['Asia/Jakarta', 'จาการ์ตา (WIB)'],
    ['Asia/Singapore', 'สิงคโปร์ / มาเลเซีย'],
    ['Asia/Hong_Kong', 'ฮ่องกง'],
    ['Asia/Tokyo', 'โตเกียว'],
    ['Asia/Kolkata', 'อินเดีย'],
    ['Asia/Dubai', 'ดูไบ'],
    ['Europe/Istanbul', 'ตุรกี (เวลาตลาด)'],
    ['Europe/London', 'ลอนดอน'],
    ['Europe/Paris', 'ปารีส / เบอร์ลิน'],
    ['America/New_York', 'นิวยอร์ก'],
    ['America/Los_Angeles', 'ลอสแอนเจลิส'],
    ['Australia/Sydney', 'ซิดนีย์'],
    ['UTC', 'UTC']
  ];
  var ROW_DESC = {
    open: 'รับคำสั่ง 09:40–09:55 แล้วจับคู่ราคาเปิดที่ราคาเดียวราว 09:55',
    cont: 'จับคู่คำสั่งทันทีเมื่อราคาตรงกัน ไม่มีพักเที่ยง',
    close: 'รับคำสั่ง กำหนดราคาปิด แล้วซื้อขายที่ราคาปิดช่วงท้าย'
  };
  var NAMES = {
    open: 'ช่วงเปิดตลาด (Opening Session)',
    cont: 'ซื้อขายต่อเนื่อง (Continuous Trading)',
    close: 'ช่วงปิดตลาด (Closing Session)'
  };
  var state = { tz: 'auto', h12: false, notify: false, lastKey: '' };
  var fcache = {};
  var lastIso = '';
  var lastBadge = '';
  var tlKey = '';
  function $(id) { return document.getElementById(id); }
  function el(tag, cls, text) {
    var e = document.createElement(tag);
    if (cls) { e.className = cls; }
    if (text !== undefined) { e.textContent = text; }
    return e;
  }
  function clear(n) { while (n.firstChild) { n.removeChild(n.firstChild); } }
  function pad(n) { return (n < 10 ? '0' : '') + n; }
  function hm(min) { return pad(Math.floor(min / 60)) + ':' + pad(min % 60); }
  function loadPrefs() {
    try {
      var raw = window.localStorage.getItem('bist_tool_v1');
      if (raw) {
        var o = JSON.parse(raw);
        if (o && typeof o.tz === 'string') { state.tz = o.tz; }
        if (o && o.h12 === true) { state.h12 = true; }
      }
    } catch (e) { /* storage may be unavailable */ }
  }
  function savePrefs() {
    try {
      window.localStorage.setItem('bist_tool_v1', JSON.stringify({ tz: state.tz, h12: state.h12 }));
    } catch (e) { /* ignore */ }
  }
  function dtf(key, locale, opts) {
    if (!fcache[key]) {
      try { fcache[key] = new Intl.DateTimeFormat(locale, opts); }
      catch (e) { fcache[key] = new Intl.DateTimeFormat('en-GB', opts); }
    }
    return fcache[key];
  }
  function deviceTz() {
    try { return Intl.DateTimeFormat().resolvedOptions().timeZone || 'Asia/Bangkok'; }
    catch (e) { return 'Asia/Bangkok'; }
  }
  function curTz() { return state.tz === 'auto' ? deviceTz() : state.tz; }
  function fmtHM(ms, tz) {
    if (state.h12) {
      return dtf('h12' + tz, 'en-US', { timeZone: tz, hour: 'numeric', minute: '2-digit', hour12: true }).format(ms);
    }
    return dtf('h24' + tz, 'en-GB', { timeZone: tz, hour: '2-digit', minute: '2-digit', hourCycle: 'h23' }).format(ms);
  }
  function fmtHMS(ms, tz) {
    if (state.h12) {
      return dtf('s12' + tz, 'en-US', { timeZone: tz, hour: 'numeric', minute: '2-digit', second: '2-digit', hour12: true }).format(ms);
    }
    return dtf('s24' + tz, 'en-GB', { timeZone: tz, hour: '2-digit', minute: '2-digit', second: '2-digit', hourCycle: 'h23' }).format(ms);
  }
  function fmtDay(ms, tz) {
    return dtf('day' + tz, 'th-TH-u-ca-gregory', { timeZone: tz, weekday: 'short', day: 'numeric', month: 'short' }).format(ms);
  }
  function fmtISO(iso) {
    var d = new Date(iso + 'T12:00:00Z');
    return dtf('iso', 'th-TH-u-ca-gregory', { timeZone: 'UTC', weekday: 'short', day: 'numeric', month: 'short', year: 'numeric' }).format(d);
  }
  function localISO(ms, tz) {
    var parts = dtf('ymd' + tz, 'en-US', { timeZone: tz, year: 'numeric', month: '2-digit', day: '2-digit' }).formatToParts(ms);
    var o = {}, i;
    for (i = 0; i !== parts.length; i++) { o[parts[i].type] = parts[i].value; }
    return o.year + '-' + o.month + '-' + o.day;
  }
  function tzOffsetMin(tz, ms) {
    var parts = dtf('off' + tz, 'en-US', { timeZone: tz, year: 'numeric', month: 'numeric', day: 'numeric', hour: 'numeric', minute: 'numeric', second: 'numeric', hourCycle: 'h23' }).formatToParts(ms);
    var o = {}, i;
    for (i = 0; i !== parts.length; i++) { o[parts[i].type] = parseInt(parts[i].value, 10); }
    var h = o.hour === 24 ? 0 : o.hour;
    var asUtc = Date.UTC(o.year, o.month - 1, o.day, h, o.minute, o.second);
    return Math.round((asUtc - Math.floor(ms / 1000) * 1000) / 60000);
  }
  function offLabel(tz, ms) {
    var off = tzOffsetMin(tz, ms);
    var sign = off >= 0 ? '+' : '-';
    var a = Math.abs(off);
    var h = Math.floor(a / 60), m = a % 60;
    return 'UTC' + sign + h + (m ? ':' + pad(m) : '');
  }
  function parseISO(iso) {
    var p = iso.split('-');
    return Date.UTC(parseInt(p[0], 10), parseInt(p[1], 10) - 1, parseInt(p[2], 10));
  }
  function isoOfUtcMs(t) {
    var d = new Date(t);
    return d.getUTCFullYear() + '-' + pad(d.getUTCMonth() + 1) + '-' + pad(d.getUTCDate());
  }
  function addDays(iso, n) { return isoOfUtcMs(parseISO(iso) + n * 86400000); }
  function dowOf(iso) { return new Date(parseISO(iso)).getUTCDay(); }
  function daysBetween(a, b) { return Math.round((parseISO(b) - parseISO(a)) / 86400000); }
  function istInstant(iso, minutes) { return parseISO(iso) + minutes * 60000 - IST_OFF * 60000; }
  function istParts(ms) {
    var d = new Date(ms + IST_OFF * 60000);
    return {
      y: d.getUTCFullYear(),
      iso: d.getUTCFullYear() + '-' + pad(d.getUTCMonth() + 1) + '-' + pad(d.getUTCDate()),
      min: d.getUTCHours() * 60 + d.getUTCMinutes()
    };
  }
  function dayInfo(iso) {
    var dow = dowOf(iso), i, h;
    if (dow === 0 || dow === 6) { return { t: 'w' }; }
    for (i = 0; i !== HOL.length; i++) {
      h = HOL[i];
      if (iso >= h[0] && iso <= h[1]) { return { t: h[2], name: h[3], prov: h[4] }; }
    }
    return { t: 'n' };
  }
  function affects(h) {
    var d = h[0], guard = 0;
    while (d <= h[1] && guard !== 15) {
      var w = dowOf(d);
      if (w !== 0 && w !== 6) { return true; }
      d = addDays(d, 1);
      guard++;
    }
    return false;
  }
  function sessionsFor(info) {
    if (info.t === 'w' || info.t === 'c') { return []; }
    var end = info.t === 'h' ? 750 : 1080;
    return [
      { k: 'open', s: 580, e: 600 },
      { k: 'cont', s: 600, e: end },
      { k: 'close', s: end, e: end + 10 }
    ];
  }
  function analyze(ms) {
    var p = istParts(ms), iso = p.iso, info = dayInfo(iso);
    var out = { p: p, iso: iso, info: info, state: 'closed', ev: null, cont: null };
    var today = sessionsFor(info), i, s, a, b;
    for (i = 0; i !== today.length; i++) {
      s = today[i];
      a = istInstant(iso, s.s);
      b = istInstant(iso, s.e);
      if (ms >= a && ms < b) { out.state = s.k; out.ev = { ms: b, kind: 'end', k: s.k }; break; }
    }
    var d, iso2, inf2, l2, k, s2, a2, b2;
    for (d = 0; d !== 15; d++) {
      iso2 = d === 0 ? iso : addDays(iso, d);
      inf2 = d === 0 ? info : dayInfo(iso2);
      l2 = sessionsFor(inf2);
      for (k = 0; k !== l2.length; k++) {
        s2 = l2[k];
        a2 = istInstant(iso2, s2.s);
        b2 = istInstant(iso2, s2.e);
        if (!out.ev && ms < a2) { out.ev = { ms: a2, kind: 'start', k: s2.k }; }
        if (s2.k === 'cont' && ms < b2 && !out.cont) {
          out.cont = { st: a2, en: b2, iso: iso2, half: inf2.t === 'h' };
        }
      }
      if (out.ev && out.cont) { break; }
    }
    return out;
  }
  function fmtCount(sec) {
    var d = Math.floor(sec / 86400);
    var r = sec % 86400;
    var s = pad(Math.floor(r / 3600)) + ':' + pad(Math.floor((r % 3600) / 60)) + ':' + pad(r % 60);
    return d > 0 ? d + ' วัน ' + s : s;
  }
  function fmtDur(ms) {
    var m = Math.round(ms / 60000), h = Math.floor(m / 60), r = m % 60;
    if (h === 0) { return r + ' นาที'; }
    return h + ' ชม.' + (r ? ' ' + r + ' นาที' : '');
  }
  function dayMark(d) {
    if (d === 0) { return ''; }
    return ' (' + (d > 0 ? '+' : '-') + Math.abs(d) + ' วัน)';
  }
  function dayDiffFor(iso, minutes, tz) {
    var ms = istInstant(iso, minutes);
    return daysBetween(iso, localISO(ms, tz));
  }
  var EV_LABEL = {
    'end-open': 'เริ่มซื้อขายต่อเนื่องใน',
    'end-cont': 'เข้าสู่ช่วงปิดตลาดใน',
    'end-close': 'ตลาดปิดทำการใน',
    'start-open': 'เริ่มช่วงเปิดตลาดใน',
    'start-cont': 'เริ่มซื้อขายต่อเนื่องใน',
    'start-close': 'เริ่มช่วงปิดตลาดใน'
  };
  function renderStatus(ms) {
    var a = analyze(ms), tz = curTz();
    var cls = 'is-closed', txt = 'ตลาดปิดทำการ';
    if (a.state === 'cont') { cls = 'is-cont'; txt = 'เปิดซื้อขายอยู่'; }
    else if (a.state === 'open') { cls = 'is-call'; txt = 'อยู่ในช่วงเปิดตลาด'; }
    else if (a.state === 'close') { cls = 'is-call'; txt = 'อยู่ในช่วงปิดตลาด'; }
    var badge = $('bt-badge');
    if (lastBadge !== txt) {
      badge.textContent = txt;
      lastBadge = txt;
    }
    badge.className = 'bt-badge ' + cls;
    var sub = '';
    if (a.state === 'closed') {
      if (a.info.t === 'w') { sub = 'วันเสาร์และวันอาทิตย์ตลาดปิดทำการ'; }
      else if (a.info.t === 'c') { sub = 'วันหยุดตลาด: ' + a.info.name; }
      else if (a.info.t === 'h') { sub = 'นอกเวลาทำการ วันนี้เปิดครึ่งวัน: ' + a.info.name; }
      else { sub = 'นอกเวลาทำการของวันนี้'; }
    } else if (a.info.t === 'h') {
      sub = 'วันนี้เปิดครึ่งวัน: ' + a.info.name + ' ตลาดปิดเวลา 12:40 ตามเวลาอิสตันบูล';
    }
    $('bt-sub').textContent = sub;
    $('bt-ist').textContent = fmtHMS(ms, IST);
    $('bt-ist-date').textContent = fmtDay(ms, IST);
    $('bt-loc').textContent = fmtHMS(ms, tz);
    $('bt-loc-date').textContent = fmtDay(ms, tz);
    $('bt-loc-name').textContent = 'เวลาของคุณ: ' + tz + ' (' + offLabel(tz, ms) + ')';
    if (a.ev) {
      var sec = Math.max(0, Math.ceil((a.ev.ms - ms) / 1000));
      $('bt-next-label').textContent = EV_LABEL[a.ev.kind + '-' + a.ev.k] || 'เหตุการณ์ถัดไปใน';
      $('bt-count').textContent = fmtCount(sec);
    } else {
      $('bt-next-label').textContent = 'ยังไม่พบรอบซื้อขายภายใน 14 วันข้างหน้า';
      $('bt-count').textContent = '';
    }
    var c = $('bt-cont');
    if (a.cont) {
      var live = ms >= a.cont.st;
      c.textContent = (live ? 'รอบซื้อขายต่อเนื่องปัจจุบัน: ' : 'รอบซื้อขายต่อเนื่องถัดไป: ') +
        fmtHM(a.cont.st, tz) + ' - ' + fmtHM(a.cont.en, tz) + ' ตามเวลาของคุณ (' + fmtDay(a.cont.st, tz) + ')' +
        (a.cont.half ? ' เปิดครึ่งวัน' : '');
    } else { c.textContent = ''; }
    var note = $('bt-note');
    if (a.p.y > RELIGIOUS_THROUGH) {
      note.hidden = false;
      note.textContent = 'ยังไม่มีประกาศวันหยุดทางศาสนา (อีดิลฟิตริ/อีดิลอัฎฮา) ของปี ' + a.p.y + ' ในเครื่องมือนี้ สถานะอาจคลาดเคลื่อนในช่วงวันหยุดดังกล่าว โปรดตรวจสอบกับ Borsa Istanbul หรือโบรกเกอร์';
    } else { note.hidden = true; }
    return a;
  }
  function renderTimeline(a, ms) {
    var key = a.iso + a.info.t;
    var bar = $('bt-bar'), msg = $('bt-bar-msg');
    var from = 570, span = 540, i, segs, s, seg, left, width;
    if (tlKey !== key) {
      tlKey = key;
      clear(bar);
      segs = sessionsFor(a.info);
      for (i = 0; i !== segs.length; i++) {
        s = segs[i];
        left = (s.s - from) / span * 100;
        width = (s.e - s.s) / span * 100;
        seg = el('div', 'bt-seg k-' + s.k, width > 12 ? (s.k === 'cont' ? 'ซื้อขายต่อเนื่อง' : '') : '');
        seg.style.left = left + '%';
        seg.style.width = width + '%';
        seg.title = NAMES[s.k] + ' ' + hm(s.s) + '-' + hm(s.e);
        bar.appendChild(seg);
      }
      var now = el('div', 'bt-now');
      now.id = 'bt-now';
      bar.appendChild(now);
      if (segs.length === 0) {
        msg.textContent = a.info.t === 'w' ? 'วันนี้ตลาดปิดทำการ (วันเสาร์หรือวันอาทิตย์)' : 'วันนี้ตลาดปิดทำการ: ' + a.info.name;
      } else if (a.info.t === 'h') {
        msg.textContent = 'วันนี้เปิดครึ่งวัน ซื้อขายต่อเนื่องถึง 12:30 และปิดตลาด 12:40';
      } else {
        msg.textContent = 'ส้ม = ช่วงเปิด/ปิดตลาด เขียว = ซื้อขายต่อเนื่อง เส้นสีน้ำเงิน = เวลาปัจจุบัน';
      }
    }
    var marker = $('bt-now');
    if (marker) {
      var pos = (a.p.min - from) / span * 100;
      if (sessionsFor(a.info).length === 0 || pos < 0 || pos > 100) { marker.style.display = 'none'; }
      else { marker.style.display = 'block'; marker.style.left = pos + '%'; }
    }
  }
  function buildRows(tbodyId, defs, refIso, tz) {
    var tb = $(tbodyId), i, d, tr, td, nm, a, b, ms1, ms2;
    clear(tb);
    for (i = 0; i !== defs.length; i++) {
      d = defs[i];
      ms1 = istInstant(refIso, d[1]);
      ms2 = istInstant(refIso, d[2]);
      tr = el('tr');
      td = el('td');
      td.appendChild(el('span', 'bt-dot' + (d[0] === 'cont' ? ' k-cont' : '')));
      td.appendChild(document.createTextNode(NAMES[d[0]]));
      tr.appendChild(td);
      tr.appendChild(el('td', '', hm(d[1]) + ' - ' + hm(d[2])));
      a = fmtHM(ms1, tz) + dayMark(dayDiffFor(refIso, d[1], tz));
      b = fmtHM(ms2, tz) + dayMark(dayDiffFor(refIso, d[2], tz));
      tr.appendChild(el('td', '', a + ' - ' + b));
      tr.appendChild(el('td', '', d[3]));
      tb.appendChild(tr);
    }
  }
  function renderSessions(a) {
    var tz = curTz();
    var ref = a.cont ? a.cont.iso : a.iso;
    buildRows('bt-tb-full', [
      ['open', 580, 600, ROW_DESC.open],
      ['cont', 600, 1080, ROW_DESC.cont],
      ['close', 1080, 1090, 'รับคำสั่ง 18:01-18:05 กำหนดราคาปิด แล้วซื้อขายที่ราคาปิด 18:08-18:10']
    ], ref, tz);
    buildRows('bt-tb-half', [
      ['open', 580, 600, ROW_DESC.open],
      ['cont', 600, 750, 'ซื้อขายต่อเนื่องถึง 12:30'],
      ['close', 750, 760, 'กำหนดราคาปิดและซื้อขายที่ราคาปิด ตลาดปิด 12:40']
    ], ref, tz);
  }
  function renderHolidays(a) {
    var tb = $('bt-tb-hol'), rows = [], i, h, tr, label, status, left;
    clear(tb);
    for (i = 0; i !== HOL.length; i++) {
      h = HOL[i];
      if (h[1] >= a.iso && affects(h)) { rows.push(h); }
      if (rows.length === 8) { break; }
    }
    if (rows.length === 0) {
      tr = el('tr');
      var td0 = el('td', '', 'ยังไม่มีข้อมูลวันหยุดถัดไป โปรดตรวจสอบกับ Borsa Istanbul');
      td0.colSpan = 4;
      tr.appendChild(td0);
      tb.appendChild(tr);
    }
    for (i = 0; i !== rows.length; i++) {
      h = rows[i];
      label = fmtISO(h[0]) + (h[1] !== h[0] ? ' - ' + fmtISO(h[1]) : '');
      status = h[2] === 'c' ? 'ปิดทั้งวัน' : 'เปิดครึ่งวัน (ปิด 12:40)';
      left = a.iso >= h[0] ? 'กำลังเกิดขึ้น' : 'อีก ' + daysBetween(a.iso, h[0]) + ' วัน';
      tr = el('tr');
      tr.appendChild(el('td', '', label));
      tr.appendChild(el('td', '', status));
      tr.appendChild(el('td', '', h[3] + (h[4] ? ' (วันที่ตามกฎหมาย รอตลาดยืนยัน)' : '')));
      tr.appendChild(el('td', '', left));
      tb.appendChild(tr);
    }
    var hn = $('bt-hol-note');
    if (a.p.y >= RELIGIOUS_THROUGH) {
      hn.textContent = 'วันหยุดทางศาสนา (อีดิลฟิตริ/อีดิลอัฎฮา) ของปี ' + (RELIGIOUS_THROUGH + 1) + ' ยังไม่มีประกาศในเครื่องมือนี้ ตรวจสอบรายการล่าสุดได้ที่เว็บไซต์ Borsa Istanbul';
    } else { hn.textContent = ''; }
  }
  function parseHM(v) {
    var m = /^(\d{1,2}):(\d{2})$/.exec(v || '');
    if (!m) { return null; }
    var h = parseInt(m[1], 10), mi = parseInt(m[2], 10);
    if (h > 23 || mi > 59) { return null; }
    return h * 60 + mi;
  }
  function renderOverlap(ms) {
    var out = $('bt-ov'), tz = curTz(), a = analyze(ms);
    var f = parseHM($('bt-from').value), t = parseHM($('bt-to').value);
    if (f === null || t === null) { out.textContent = 'กรุณากรอกช่วงเวลาให้ครบ'; return; }
    if (!a.cont) { out.textContent = 'ไม่พบรอบซื้อขายภายใน 14 วันข้างหน้า'; return; }
    var dur = t > f ? t - f : t + 1440 - f;
    var off = tzOffsetMin(tz, a.cont.st);
    var base = Math.floor((a.cont.st + off * 60000) / 86400000) * 86400000;
    var best = null, d, ws, we, s, e;
    for (d = -1; d !== 2; d++) {
      ws = base + d * 86400000 + f * 60000 - off * 60000;
      we = ws + dur * 60000;
      s = Math.max(ws, a.cont.st);
      e = Math.min(we, a.cont.en);
      if (e > s && (!best || (e - s) > (best.e - best.s))) { best = { s: s, e: e }; }
    }
    var ref = 'รอบซื้อขายต่อเนื่อง ' + fmtHM(a.cont.st, tz) + ' - ' + fmtHM(a.cont.en, tz) + ' (' + fmtDay(a.cont.st, tz) + ')';
    if (best) {
      out.textContent = 'ตรงกัน ' + fmtDur(best.e - best.s) + ': ' + fmtHM(best.s, tz) + ' - ' + fmtHM(best.e, tz) + ' จาก' + ref;
    } else {
      out.textContent = 'เวลาว่างของคุณไม่ตรงกับ' + ref;
    }
  }
  function foldLine(line) {
    var out = '', bytes = 0, i, code, n;
    for (i = 0; i !== line.length; i++) {
      code = line.charCodeAt(i);
      n = code < 128 ? 1 : (code < 2048 ? 2 : 3);
      if (bytes + n > 72) { out += '\r\n '; bytes = 1; }
      out += line.charAt(i);
      bytes += n;
    }
    return out;
  }
  function icsText() {
    var now = new Date();
    var stamp = now.getUTCFullYear() + pad(now.getUTCMonth() + 1) + pad(now.getUTCDate()) + 'T' + pad(now.getUTCHours()) + pad(now.getUTCMinutes()) + pad(now.getUTCSeconds()) + 'Z';
    return [
      'BEGIN:VCALENDAR',
      'VERSION:2.0',
      'PRODID:-//BIST Trading Hours//TH',
      'CALSCALE:GREGORIAN',
      'BEGIN:VEVENT',
      'UID:bist-continuous-trading@bist-trading-hours',
      'DTSTAMP:' + stamp,
      'DTSTART:20260105T070000Z',
      'DTEND:20260105T150000Z',
      'RRULE:FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR',
      'SUMMARY:Borsa Istanbul (BIST) ซื้อขายต่อเนื่อง',
      'DESCRIPTION:10:00-18:00 เวลาอิสตันบูล (UTC+3) ไม่ได้ตัดวันหยุดตลาดออก',
      'BEGIN:VALARM',
      'TRIGGER:-PT15M',
      'ACTION:DISPLAY',
      'DESCRIPTION:BIST เปิดซื้อขายต่อเนื่องในอีก 15 นาที',
      'END:VALARM',
      'END:VEVENT',
      'END:VCALENDAR'
    ].map(foldLine).join('\r\n');
  }
  function downloadIcs() {
    try {
      var blob = new Blob([icsText()], { type: 'text/calendar;charset=utf-8' });
      var url = URL.createObjectURL(blob);
      var a = document.createElement('a');
      a.href = url;
      a.download = 'borsa-istanbul-trading-hours.ics';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      setTimeout(function () { URL.revokeObjectURL(url); }, 1500);
    } catch (e) {
      $('bt-notify-msg').textContent = 'เบราว์เซอร์นี้ดาวน์โหลดไฟล์ปฏิทินไม่ได้ ลองใช้ปุ่ม Google Calendar แทน';
    }
  }
  function gcalUrl() {
    return 'https://calendar.google.com/calendar/render?action=TEMPLATE' +
      '&text=' + encodeURIComponent('Borsa Istanbul (BIST) ซื้อขายต่อเนื่อง') +
      '&dates=' + encodeURIComponent('20260105T070000Z/20260105T150000Z') +
      '&details=' + encodeURIComponent('10:00-18:00 เวลาอิสตันบูล (UTC+3) ไม่ได้ตัดวันหยุดตลาดออก') +
      '&recur=' + encodeURIComponent('RRULE:FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR');
  }
  function maybeNotify(a, ms) {
    if (!state.notify) { return; }
    if (!('Notification' in window) || Notification.permission !== 'granted' || !a.cont) { return; }
    var evMs, key, text;
    if (ms < a.cont.st) { evMs = a.cont.st; key = 'S' + evMs; text = 'Borsa Istanbul เริ่มซื้อขายต่อเนื่องในอีกไม่เกิน 15 นาที'; }
    else { evMs = a.cont.en; key = 'E' + evMs; text = 'Borsa Istanbul จะสิ้นสุดการซื้อขายต่อเนื่องในอีกไม่เกิน 15 นาที'; }
    var lead = (evMs - ms) / 1000;
    if (lead > 0 && lead <= 900 && state.lastKey !== key) {
      state.lastKey = key;
      try { new Notification('BIST', { body: text }); } catch (e) { /* ignore */ }
    }
  }
  function buildTzSelect() {
    var sel = $('bt-tz'), i, o, now = Date.now(), tz, label;
    clear(sel);
    for (i = 0; i !== TZS.length; i++) {
      tz = TZS[i][0] === 'auto' ? deviceTz() : TZS[i][0];
      try { label = TZS[i][1] + ' (' + (TZS[i][0] === 'auto' ? tz + ', ' : '') + offLabel(tz, now) + ')'; }
      catch (e) { label = TZS[i][1]; }
      o = el('option', '', label);
      o.value = TZS[i][0];
      sel.appendChild(o);
    }
    sel.value = state.tz;
    if (sel.value !== state.tz) { state.tz = 'auto'; sel.value = 'auto'; }
  }
  function renderAll(ms) {
    var a = renderStatus(ms);
    tlKey = '';
    renderTimeline(a, ms);
    renderSessions(a);
    renderHolidays(a);
    renderOverlap(ms);
    lastIso = a.iso;
    return a;
  }
  function tick() {
    var ms = Date.now();
    var a = renderStatus(ms);
    if (a.iso !== lastIso) { renderAll(ms); }
    else { renderTimeline(a, ms); }
    maybeNotify(a, ms);
  }
  function init() {
    loadPrefs();
    buildTzSelect();
    $('bt-fmt').value = state.h12 ? '12' : '24';
    $('bt-gcal').href = gcalUrl();
    $('bt-tz').addEventListener('change', function () {
      state.tz = this.value;
      savePrefs();
      renderAll(Date.now());
    });
    $('bt-fmt').addEventListener('change', function () {
      state.h12 = this.value === '12';
      savePrefs();
      renderAll(Date.now());
    });
    $('bt-from').addEventListener('change', function () { renderOverlap(Date.now()); });
    $('bt-to').addEventListener('change', function () { renderOverlap(Date.now()); });
    $('bt-ics').addEventListener('click', downloadIcs);
    $('bt-notify').addEventListener('change', function () {
      var box = this, msg = $('bt-notify-msg');
      state.notify = box.checked;
      state.lastKey = '';
      if (!box.checked) { msg.textContent = ''; return; }
      if (!('Notification' in window)) {
        msg.textContent = 'เบราว์เซอร์นี้ไม่รองรับการแจ้งเตือน';
        box.checked = false;
        state.notify = false;
        return;
      }
      Notification.requestPermission(function (perm) {
        if (perm === 'granted') { msg.textContent = 'เปิดการแจ้งเตือนแล้ว กรุณาเปิดหน้านี้ค้างไว้'; }
        else { msg.textContent = 'ไม่ได้รับอนุญาตให้แจ้งเตือน'; box.checked = false; state.notify = false; }
      });
    });
    renderAll(Date.now());
    setInterval(tick, 1000);
  }
  if (document.readyState === 'loading') { document.addEventListener('DOMContentLoaded', init); }
  else { init(); }
})();
</script>

## วิธีใช้เครื่องมือเช็กเวลาเปิดปิด Borsa Istanbul

1. **ดูสถานะตอนนี้** ที่การ์ดบนสุด ป้ายสีเขียวคือซื้อขายต่อเนื่อง สีส้มคือช่วงเปิดหรือปิดตลาด สีแดงคือตลาดปิด พร้อมตัวนับถอยหลังไปยังช่วงถัดไป
2. **เลือกเขตเวลาของคุณ** จากเมนู "เขตเวลาของคุณ" ค่าเริ่มต้นจะใช้เขตเวลาของอุปกรณ์ และระบบจะจำค่าที่เลือกไว้ในเบราว์เซอร์
3. **สลับรูปแบบเวลา** ระหว่าง 24 ชั่วโมงกับ 12 ชั่วโมง (AM/PM) ได้ตามความถนัด
4. **ดูไทม์ไลน์และตารางช่วงซื้อขาย** เพื่อเทียบเวลาอิสตันบูลกับเวลาของคุณ ตารางมีทั้งวันปกติและวันเปิดครึ่งวัน หากเวลาของคุณข้ามวัน จะมีเครื่องหมายบอก เช่น (+1 วัน)
5. **เช็กวันหยุดที่กำลังจะมาถึง** ในตารางวันหยุด ซึ่งบอกว่าปิดทั้งวันหรือเปิดครึ่งวัน และอีกกี่วัน
6. **เทียบเวลาว่างของคุณกับ BIST** โดยกรอกช่วงที่คุณสะดวกเทรดหรือติดตามตลาด เครื่องมือจะคำนวณช่วงที่ทับซ้อนกับรอบซื้อขายต่อเนื่องให้
7. **ตั้งเตือน** ด้วยไฟล์ปฏิทิน (.ics) หรือ Google Calendar หรือเปิดการแจ้งเตือนในเบราว์เซอร์ (ต้องเปิดหน้านี้ค้างไว้)

## คำศัพท์ที่ควรรู้เกี่ยวกับเวลาซื้อขายหุ้นตุรกี

- **Borsa Istanbul (BIST)** — ตลาดหลักทรัพย์อิสตันบูล ตลาดหุ้นหลักของประเทศตุรกี
- **BIST 100 (XU100)** — ดัชนีหุ้น 100 ตัวใหญ่ที่ใช้ดูภาพรวมของตลาดหุ้นตุรกี
- **Pay Piyasası (Equity Market)** — ตลาดตราสารทุนหรือตลาดหุ้น ซึ่งเป็นตลาดที่เครื่องมือนี้อ้างอิงเวลา
- **TRT / Europe/Istanbul (UTC+3)** — เวลามาตรฐานของตุรกี ใช้ UTC+3 ตลอดปี จึงช้ากว่าเวลาไทย (UTC+7) 4 ชั่วโมง
- **DST (เวลาออมแสง)** — การเลื่อนนาฬิกาตามฤดูกาล ตุรกีไม่เลื่อนเวลาแล้ว ส่วนต่างกับไทยจึงคงที่ แต่ประเทศอย่างอังกฤษหรือสหรัฐฯ ยังเลื่อน
- **Opening Session (Açılış Seansı)** — ช่วงเปิดตลาด 09:40–10:00 รับคำสั่งก่อนแล้วจับคู่ราคาเปิดที่ราคาเดียว
- **Order Collection (Emir Toplama)** — ช่วงรับคำสั่งซื้อขายโดยยังไม่จับคู่ ระบบจะหยุดรับภายในประมาณ 30 วินาทีหลังเวลาที่กำหนด
- **Single Price / Call Auction (Tek Fiyat)** — วิธีรวมคำสั่งทั้งหมดแล้วจับคู่ที่ราคาเดียว ใช้ในช่วงเปิดและปิดตลาด
- **Continuous Trading (Sürekli İşlem)** — ช่วงซื้อขายต่อเนื่อง 10:00–18:00 จับคู่ทันทีเมื่อราคาตรงกัน
- **Closing Session (Kapanış Seansı)** — ช่วงปิดตลาดหลัง 18:00 ใช้กำหนดราคาปิดของวัน
- **Trades at Closing Price (Kapanış Fiyatından İşlemler)** — ช่วงสั้นๆ ท้ายวันที่ซื้อขายได้ที่ราคาปิดหรือราคาล่าสุด ประมาณ 18:08–18:10
- **Half Day (Yarım İş Günü)** — วันเปิดครึ่งวัน มักเป็นวันก่อนวันหยุดยาว ซื้อขายต่อเนื่องถึง 12:30 และปิดตลาด 12:40
- **Arife** — วันก่อนวันหยุดทางศาสนาหรือวันชาติ ซึ่งตลาดมักเปิดแค่ครึ่งวัน
- **Ramazan Bayramı (อีดิลฟิตริ)** — วันหยุดหลังสิ้นสุดเดือนรอมฎอน ตลาดปิดหลายวัน
- **Kurban Bayramı (อีดิลอัฎฮา)** — วันหยุดเทศกาลบูชายัญ ตลาดปิดหลายวัน
- **Cumhuriyet Bayramı (วันสาธารณรัฐ)** — วันหยุดชาติของตุรกี 29 ตุลาคม โดยวันที่ 28 ตุลาคมเปิดครึ่งวัน

## ตารางเวลาเปิดปิด BIST เทียบเวลาไทย

วันปกติ (จันทร์–ศุกร์)

| ช่วง | เวลาตุรกี (UTC+3) | เวลาไทย (UTC+7) |
| --- | --- | --- |
| ช่วงเปิดตลาด | 09:40–10:00 | 13:40–14:00 |
| ซื้อขายต่อเนื่อง | 10:00–18:00 | 14:00–22:00 |
| ช่วงปิดตลาด | 18:00–18:10 | 22:00–22:10 |

วันเปิดครึ่งวัน

| ช่วง | เวลาตุรกี (UTC+3) | เวลาไทย (UTC+7) |
| --- | --- | --- |
| ช่วงเปิดตลาด | 09:40–10:00 | 13:40–14:00 |
| ซื้อขายต่อเนื่อง | 10:00–12:30 | 14:00–16:30 |
| ช่วงปิดตลาด | 12:30–12:40 | 16:30–16:40 |

เวลาเปิดอาจต่างกันเล็กน้อยตามประเภทหลักทรัพย์และโบรกเกอร์ ควรเช็กกับโบรกเกอร์ของคุณอีกครั้ง

## วันหยุดตลาดหุ้นตุรกี ปี 2026

| วันที่ | วันหยุด | สถานะ |
| --- | --- | --- |
| 1 ม.ค. (พฤ.) | วันขึ้นปีใหม่ | ปิด |
| 19 มี.ค. (พฤ.) | วันก่อนอีดิลฟิตริ | เปิดครึ่งวัน |
| 20–22 มี.ค. (ศ.–อา.) | วันอีดิลฟิตริ | ปิด |
| 23 เม.ย. (พฤ.) | วันอธิปไตยแห่งชาติและวันเด็ก | ปิด |
| 1 พ.ค. (ศ.) | วันแรงงานและความสามัคคี | ปิด |
| 19 พ.ค. (อ.) | วันรำลึกอตาเติร์ก เยาวชนและกีฬา | ปิด |
| 26 พ.ค. (อ.) | วันก่อนอีดิลอัฎฮา | เปิดครึ่งวัน |
| 27–30 พ.ค. (พ.–ส.) | วันอีดิลอัฎฮา | ปิด |
| 15 ก.ค. (พ.) | วันประชาธิปไตยและความสามัคคีแห่งชาติ | ปิด |
| 30 ส.ค. (อา.) | วันแห่งชัยชนะ | ปิด |
| 28 ต.ค. (พ.) | วันก่อนวันสาธารณรัฐ | เปิดครึ่งวัน |
| 29 ต.ค. (พฤ.) | วันสาธารณรัฐ | ปิด |

ปี 2027 วันหยุดที่กำหนดวันตายตัวตามกฎหมาย ได้แก่ 1 ม.ค., 23 เม.ย., 1 พ.ค., 19 พ.ค., 15 ก.ค., 30 ส.ค. และ 29 ต.ค. (28 ต.ค. เปิดครึ่งวัน) ส่วนวันอีดิลฟิตริและอีดิลอัฎฮายังรอประกาศจากตลาด ตรวจสอบรายการล่าสุดได้ที่ [หน้าวันหยุดของ Borsa Istanbul](https://borsaistanbul.com/en/official-holidays) และ [หน้าเวลาซื้อขาย](https://borsaistanbul.com/en/markets/equity-market/trading-hours)

## คำถามที่พบบ่อยเกี่ยวกับเวลาเปิดปิด Borsa Istanbul

### Borsa Istanbul เปิดกี่โมงตามเวลาไทย

ช่วงเปิดตลาดเริ่ม 09:40 ตามเวลาตุรกี หรือ 13:40 ตามเวลาไทย ส่วนซื้อขายต่อเนื่องเริ่ม 10:00 หรือ 14:00 ตามเวลาไทย และปิดตลาด 18:10 หรือ 22:10 ตามเวลาไทย

### Borsa Istanbul เปิดวันเสาร์และวันอาทิตย์หรือไม่

ไม่เปิด ตลาดซื้อขายเฉพาะวันจันทร์ถึงศุกร์ที่ไม่ตรงกับวันหยุดตลาด

### วันเปิดครึ่งวันของ BIST ปิดกี่โมง

วันก่อนวันหยุดยาวบางวัน ซื้อขายต่อเนื่องถึง 12:30 และตลาดปิด 12:40 ตามเวลาตุรกี หรือประมาณ 16:40 ตามเวลาไทย

### ตุรกีใช้เวลาออมแสงหรือไม่

ไม่ใช้ ตุรกีใช้ UTC+3 ตลอดปี เวลาไทยจึงเร็วกว่าตุรกี 4 ชั่วโมงเสมอ

### ทำไมสถานะในเครื่องมือไม่ตรงกับโบรกเกอร์

โบรกเกอร์บางรายรับคำสั่งเฉพาะช่วงซื้อขายต่อเนื่อง หรือมีเวลาปิดรับคำสั่งต่างกัน นอกจากนี้การปิดตลาดฉุกเฉินและวันหยุดที่ยังไม่ประกาศไม่รวมอยู่ในเครื่องมือนี้ ควรตรวจสอบกับโบรกเกอร์หรือเว็บไซต์ Borsa Istanbul ก่อนส่งคำสั่ง

### เครื่องมือนี้ใช้เวลาจากไหน

เครื่องมือคำนวณจากนาฬิกาของอุปกรณ์คุณแล้วแปลงเป็นเขตเวลาตุรกี (UTC+3) หากนาฬิกาเครื่องคลาดเคลื่อน ผลลัพธ์จะคลาดเคลื่อนตามไปด้วย

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[{"@type":"Question","name":"Borsa Istanbul เปิดกี่โมงตามเวลาไทย","acceptedAnswer":{"@type":"Answer","text":"ช่วงเปิดตลาดเริ่ม 09:40 ตามเวลาตุรกี หรือ 13:40 ตามเวลาไทย ส่วนซื้อขายต่อเนื่องเริ่ม 10:00 หรือ 14:00 ตามเวลาไทย และปิดตลาด 18:10 หรือ 22:10 ตามเวลาไทย"}},{"@type":"Question","name":"Borsa Istanbul เปิดวันเสาร์และวันอาทิตย์หรือไม่","acceptedAnswer":{"@type":"Answer","text":"ไม่เปิด ตลาดซื้อขายเฉพาะวันจันทร์ถึงศุกร์ที่ไม่ตรงกับวันหยุดตลาด"}},{"@type":"Question","name":"วันเปิดครึ่งวันของ BIST ปิดกี่โมง","acceptedAnswer":{"@type":"Answer","text":"วันก่อนวันหยุดยาวบางวัน ซื้อขายต่อเนื่องถึง 12:30 และตลาดปิด 12:40 ตามเวลาตุรกี หรือประมาณ 16:40 ตามเวลาไทย"}},{"@type":"Question","name":"ตุรกีใช้เวลาออมแสงหรือไม่","acceptedAnswer":{"@type":"Answer","text":"ไม่ใช้ ตุรกีใช้ UTC+3 ตลอดปี เวลาไทยจึงเร็วกว่าตุรกี 4 ชั่วโมงเสมอ"}},{"@type":"Question","name":"ทำไมสถานะในเครื่องมือไม่ตรงกับโบรกเกอร์","acceptedAnswer":{"@type":"Answer","text":"โบรกเกอร์บางรายรับคำสั่งเฉพาะช่วงซื้อขายต่อเนื่อง หรือมีเวลาปิดรับคำสั่งต่างกัน นอกจากนี้การปิดตลาดฉุกเฉินและวันหยุดที่ยังไม่ประกาศไม่รวมอยู่ในเครื่องมือนี้ ควรตรวจสอบกับโบรกเกอร์หรือเว็บไซต์ Borsa Istanbul ก่อนส่งคำสั่ง"}},{"@type":"Question","name":"เครื่องมือนี้ใช้เวลาจากไหน","acceptedAnswer":{"@type":"Answer","text":"เครื่องมือคำนวณจากนาฬิกาของอุปกรณ์คุณแล้วแปลงเป็นเขตเวลาตุรกี (UTC+3) หากนาฬิกาเครื่องคลาดเคลื่อน ผลลัพธ์จะคลาดเคลื่อนตามไปด้วย"}}]}
</script>