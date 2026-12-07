---
title: เวลาเปิดปิด ตลาดหลักทรัพย์อาบูดาบีและดูไบ ฟรี
h1: เวลาเปิดปิด ตลาดหลักทรัพย์อาบูดาบีและดูไบ
description: ตรวจสอบเวลาเปิดปิดตลาดหุ้นดูไบ (DFM) และอาบูดาบี (ADX) แบบเรียลไทม์ แปลงเป็นเวลาไทย พร้อมนับถอยหลัง วันหยุดตลาด และปฏิทินแจ้งเตือน ใช้ฟรี ไม่ต้องติดตั้ง
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-07T09:00:00+07:00'
weight: 198
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิด ตลาดหลักทรัพย์อาบูดาบีและดูไบ
- เวลาเปิดปิด ตลาดหลักทรัพย์อาบูดาบีและดูไบ ออนไลน์
- เวลาและนาฬิกา
---

<div id="uaeTool" class="uae-tool">
<div class="uae-controls">
<label>ตลาด <select id="uaeMarket"><option value="dfm">ตลาดหลักทรัพย์ดูไบ (DFM)</option><option value="adx">ตลาดหลักทรัพย์อาบูดาบี (ADX)</option></select></label>
<label>เขตเวลาของคุณ <select id="uaeTz"></select></label>
<label>รูปแบบเวลา <select id="uaeFmt"><option value="24">24 ชั่วโมง</option><option value="12">12 ชั่วโมง</option></select></label>
</div>
<div class="uae-card uae-status">
<div class="uae-badge uae-closed" id="uaeBadge">กำลังตรวจสอบสถานะ...</div>
<div class="uae-muted" id="uaeReason"></div>
<div class="uae-label">นับถอยหลังถึงเหตุการณ์ถัดไป</div>
<div class="uae-count" id="uaeCount">--:--:--</div>
<div class="uae-muted" id="uaeNext"></div>
<div class="uae-muted" id="uaeNextOpen"></div>
</div>
<div class="uae-grid">
<div class="uae-card"><div class="uae-label" id="uaeLblUae">เวลาที่ตลาด (UTC+4)</div><div class="uae-clock" id="uaeClockUae">--:--:--</div><div class="uae-muted" id="uaeDateUae"></div></div>
<div class="uae-card"><div class="uae-label" id="uaeLblUser">เวลาของคุณ</div><div class="uae-clock" id="uaeClockUser">--:--:--</div><div class="uae-muted" id="uaeDateUser"></div></div>
</div>
<div class="uae-card">
<h2 class="uae-h">ไทม์ไลน์วันซื้อขาย (เวลาตลาด UTC+4)</h2>
<div class="uae-bar" id="uaeBar"><div class="uae-marker" id="uaeMarker"></div></div>
<div class="uae-ticks"><span>08:00</span><span>10:00</span><span>12:00</span><span>14:00</span><span>16:00</span></div>
<div class="uae-legend"><span class="uae-dot uae-pre"></span> ก่อนเปิดตลาด <span class="uae-dot uae-open"></span> ซื้อขายต่อเนื่อง <span class="uae-dot uae-auction"></span> ประมูลปิดตลาด</div>
</div>
<div class="uae-card">
<h2 class="uae-h">ช่วงซื้อขายวันนี้ (จันทร์–ศุกร์)</h2>
<div class="uae-scroll"><table class="uae-table"><thead><tr><th>ช่วงเวลา</th><th>เวลาตลาด (UTC+4)</th><th id="uaeHdrUser">เวลาไทย (UTC+7)</th></tr></thead><tbody id="uaeSessBody"><tr><td>ช่วงก่อนเปิดตลาด (Pre-open)</td><td>09:30 – 10:00</td><td>12:30 – 13:00</td></tr><tr><td>ช่วงซื้อขายต่อเนื่อง (Continuous Trading)</td><td>10:00 – 14:45</td><td>13:00 – 17:45</td></tr><tr><td>ช่วงประมูลปิดตลาด (Closing Auction)</td><td>14:45 – 15:00</td><td>17:45 – 18:00</td></tr></tbody></table></div>
</div>
<div class="uae-card">
<h2 class="uae-h">วันหยุดตลาด</h2>
<div class="uae-row"><label>แสดง <select id="uaeHolSel"><option value="up">วันหยุดที่จะถึง</option><option value="2026">ปี 2026</option><option value="2027">ปี 2027</option></select></label><span class="uae-muted" id="uaeHolNext"></span></div>
<div class="uae-scroll"><table class="uae-table"><thead><tr><th>วันที่</th><th>วันหยุด</th><th>สถานะข้อมูล</th></tr></thead><tbody id="uaeHolBody"></tbody></table></div>
<p class="uae-muted">วันหยุดทางศาสนาอิสลามขึ้นกับการเห็นจันทร์เสี้ยว วันที่ที่ระบุว่า "ประมาณการ" อาจเปลี่ยนตามประกาศของตลาดและทางการ UAE</p>
</div>
<div class="uae-card">
<h2 class="uae-h">ตลาดอื่นที่เปิดอยู่ตอนนี้</h2>
<ul class="uae-list" id="uaeOthers"></ul>
<p class="uae-muted">ไม่รวมวันหยุดเฉพาะของตลาดอื่น และไม่รวมพักเที่ยงอื่นนอกเหนือจากที่แสดง</p>
</div>
<div class="uae-card">
<h2 class="uae-h">ปฏิทินและแจ้งเตือน</h2>
<div class="uae-row"><button type="button" class="uae-btn" id="uaeIcs">ดาวน์โหลดปฏิทิน (.ics) 10 วันซื้อขายถัดไป</button></div>
<div class="uae-row"><label class="uae-check"><input type="checkbox" id="uaeNotify"> แจ้งเตือนก่อนตลาดเปิด 15 นาที (ต้องเปิดหน้านี้ค้างไว้)</label></div>
<div class="uae-muted" id="uaeMsg"></div>
</div>
<noscript><p>เวลาเปิดปิด DFM และ ADX: จันทร์–ศุกร์ ก่อนเปิด 09:30–10:00 ซื้อขายต่อเนื่อง 10:00–14:45 ประมูลปิดตลาด 14:45–15:00 (UTC+4) เท่ากับ 12:30–18:00 เวลาไทย กรุณาเปิด JavaScript เพื่อดูสถานะแบบเรียลไทม์</p></noscript>
</div>

<style>
.uae-tool{max-width:760px;margin:0 auto;font-size:16px;line-height:1.5}
.uae-tool *{box-sizing:border-box}
.uae-controls{display:flex;flex-wrap:wrap;gap:12px;margin-bottom:12px}
.uae-controls label,.uae-row label{display:flex;flex-direction:column;gap:4px;font-size:14px}
.uae-row label{flex-direction:row;align-items:center;gap:8px}
.uae-tool select{padding:8px 10px;border-radius:8px;border:1px solid rgba(128,128,128,.45);background:transparent;color:inherit;font-size:15px;max-width:100%}
.uae-tool select option{color:#111;background:#fff}
.uae-card{border:1px solid rgba(128,128,128,.35);background:rgba(128,128,128,.07);border-radius:12px;padding:16px;margin-bottom:12px}
.uae-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.uae-grid .uae-card{margin-bottom:0}
.uae-grid{margin-bottom:12px}
.uae-h{font-size:18px;margin:0 0 10px;padding:0;border:0}
.uae-label{font-size:13px;opacity:.75}
.uae-muted{font-size:14px;opacity:.8;margin-top:4px}
.uae-status{text-align:center}
.uae-badge{display:inline-block;padding:6px 16px;border-radius:999px;font-weight:700;color:#fff;background:#6b7280;margin-bottom:6px}
.uae-badge.uae-open{background:#16a34a}
.uae-badge.uae-pre{background:#d97706}
.uae-badge.uae-auction{background:#ea580c}
.uae-badge.uae-closed{background:#6b7280}
.uae-badge.uae-holiday{background:#dc2626}
.uae-count{font-size:40px;font-weight:700;font-variant-numeric:tabular-nums;margin:2px 0}
.uae-clock{font-size:28px;font-weight:700;font-variant-numeric:tabular-nums}
.uae-bar{position:relative;height:22px;border-radius:6px;background:rgba(128,128,128,.25);overflow:hidden}
.uae-seg{position:absolute;top:0;bottom:0}
.uae-seg.uae-pre{background:#d97706}
.uae-seg.uae-open{background:#16a34a}
.uae-seg.uae-auction{background:#ea580c}
.uae-marker{position:absolute;top:-2px;bottom:-2px;width:3px;background:#2563eb;left:0;z-index:2}
.uae-ticks{display:flex;justify-content:space-between;font-size:12px;opacity:.75;margin-top:4px}
.uae-legend{font-size:13px;margin-top:8px}
.uae-dot{display:inline-block;width:10px;height:10px;border-radius:50%;margin:0 4px 0 10px}
.uae-dot.uae-pre{background:#d97706}
.uae-dot.uae-open{background:#16a34a}
.uae-dot.uae-auction{background:#ea580c}
.uae-scroll{overflow-x:auto}
.uae-table{width:100%;border-collapse:collapse;font-size:15px}
.uae-table th,.uae-table td{padding:8px 10px;border-bottom:1px solid rgba(128,128,128,.3);text-align:left;vertical-align:top}
.uae-table tr.uae-now td{background:rgba(22,163,74,.18);font-weight:600}
.uae-tag{display:inline-block;font-size:12px;padding:2px 8px;border-radius:999px;border:1px solid rgba(128,128,128,.5)}
.uae-list{list-style:none;margin:0;padding:0}
.uae-list li{display:flex;justify-content:space-between;gap:8px;flex-wrap:wrap;padding:8px 0;border-bottom:1px solid rgba(128,128,128,.3)}
.uae-row{display:flex;flex-wrap:wrap;align-items:center;gap:12px;margin-bottom:10px}
.uae-btn{padding:10px 16px;border-radius:8px;border:0;background:#2563eb;color:#fff;font-size:15px;cursor:pointer}
.uae-btn:hover{background:#1d4ed8}
.uae-check{cursor:pointer}
@media (max-width:560px){.uae-grid{grid-template-columns:1fr}.uae-count{font-size:32px}}
</style>

<script>
(function () {
  'use strict';
  var UAE_TZ = 'Asia/Dubai';
  var UAE_OFFSET = 4 * 3600000;
  var DAY = 86400000;
  var SESSIONS = [
    {k: 'pre', s: 570, e: 600, name: 'ช่วงก่อนเปิดตลาด (Pre-open)'},
    {k: 'open', s: 600, e: 885, name: 'ช่วงซื้อขายต่อเนื่อง (Continuous Trading)'},
    {k: 'auction', s: 885, e: 900, name: 'ช่วงประมูลปิดตลาด (Closing Auction)'}
  ];
  var BOUNDS = [
    {m: 570, t: 'เริ่มช่วงก่อนเปิดตลาด'},
    {m: 600, t: 'ตลาดเปิดซื้อขาย', open: true},
    {m: 885, t: 'เริ่มช่วงประมูลปิดตลาด'},
    {m: 900, t: 'ตลาดปิดทำการ'}
  ];
  var MARKETS = {
    dfm: {short: 'DFM', name: 'ตลาดหลักทรัพย์ดูไบ (DFM)'},
    adx: {short: 'ADX', name: 'ตลาดหลักทรัพย์อาบูดาบี (ADX)'}
  };
  var BADGES = {pre: 'ก่อนเปิดตลาด (Pre-open)', open: 'เปิดซื้อขาย', auction: 'ช่วงประมูลปิดตลาด', closed: 'ปิดทำการ', holiday: 'วันหยุดตลาด'};
  var NY = 'วันขึ้นปีใหม่';
  var FITR = 'วันอีดิ้ลฟิฏร์ (Eid al-Fitr)';
  var ARAFAT = 'วันอะรอฟะฮ์ (Arafat Day)';
  var ADHA = 'วันอีดิ้ลอัฎฮา (Eid al-Adha)';
  var HIJRI = 'วันขึ้นปีใหม่อิสลาม (Islamic New Year)';
  var NATIONAL = 'วันชาติ UAE (National Day)';
  var HOLIDAYS = [
    {d: '2026-01-01', n: NY, est: false},
    {d: '2026-03-20', n: FITR, est: false},
    {d: '2026-05-26', n: ARAFAT, est: false},
    {d: '2026-05-27', n: ADHA, est: false},
    {d: '2026-05-28', n: ADHA, est: false},
    {d: '2026-05-29', n: ADHA, est: false},
    {d: '2026-06-15', n: HIJRI, est: false},
    {d: '2027-01-01', n: NY, est: false},
    {d: '2027-03-09', n: FITR, est: true},
    {d: '2027-03-10', n: FITR, est: true},
    {d: '2027-03-11', n: FITR, est: true},
    {d: '2027-05-17', n: ADHA, est: true},
    {d: '2027-05-18', n: ADHA, est: true},
    {d: '2027-12-02', n: NATIONAL, est: true},
    {d: '2027-12-03', n: NATIONAL, est: true}
  ];
  var OTHERS = [
    {name: 'ตลาดหลักทรัพย์แห่งประเทศไทย (SET)', tz: 'Asia/Bangkok', sess: [[600, 750], [870, 990]]},
    {name: 'ตลาดหลักทรัพย์ลอนดอน (LSE)', tz: 'Europe/London', sess: [[480, 990]]},
    {name: 'ตลาดหุ้นนิวยอร์ก (NYSE)', tz: 'America/New_York', sess: [[570, 960]]}
  ];
  var ZONES = [
    ['Asia/Bangkok', 'ไทย / อินโดจีน (กรุงเทพฯ)'],
    ['Asia/Jakarta', 'อินโดนีเซีย WIB (จาการ์ตา)'],
    ['Asia/Makassar', 'อินโดนีเซีย WITA (มากัสซาร์)'],
    ['Asia/Jayapura', 'อินโดนีเซีย WIT (จายาปุระ)'],
    ['Asia/Singapore', 'สิงคโปร์'],
    ['Asia/Kuala_Lumpur', 'มาเลเซีย'],
    ['Asia/Ho_Chi_Minh', 'เวียดนาม'],
    ['Asia/Manila', 'ฟิลิปปินส์'],
    ['Asia/Tokyo', 'ญี่ปุ่น'],
    ['Asia/Kolkata', 'อินเดีย'],
    ['Asia/Dubai', 'ดูไบ / อาบูดาบี'],
    ['Europe/London', 'ลอนดอน'],
    ['America/New_York', 'นิวยอร์ก']
  ];
  var state = {market: 'dfm', tz: 'Asia/Bangkok', fmt: '24', hol: 'up', notify: false};
  var lastKey = '';
  var notifiedFor = 0;

  function $(id) { return document.getElementById(id); }
  function pad(n) { return n > 9 ? String(n) : '0' + n; }
  function el(tag, text, cls) {
    var e = document.createElement(tag);
    if (text !== undefined && text !== null) { e.textContent = text; }
    if (cls) { e.className = cls; }
    return e;
  }
  function validTz(tz) {
    try { new Intl.DateTimeFormat('en-US', {timeZone: tz}); return true; } catch (e) { return false; }
  }
  function loadPrefs() {
    try {
      var raw = localStorage.getItem('uaeToolPrefs');
      if (raw) {
        var o = JSON.parse(raw);
        if (o.market && MARKETS[o.market]) { state.market = o.market; }
        if (o.tz && validTz(o.tz)) { state.tz = o.tz; }
        if (o.fmt === '12' || o.fmt === '24') { state.fmt = o.fmt; }
        return true;
      }
    } catch (e) {}
    return false;
  }
  function savePrefs() {
    try { localStorage.setItem('uaeToolPrefs', JSON.stringify({market: state.market, tz: state.tz, fmt: state.fmt})); } catch (e) {}
  }
  function msg(t) { $('uaeMsg').textContent = t; }

  function uaeParts(ts) {
    var d = new Date(ts + UAE_OFFSET);
    return {
      key: d.toISOString().slice(0, 10),
      dow: d.getUTCDay(),
      mins: d.getUTCHours() * 60 + d.getUTCMinutes() + d.getUTCSeconds() / 60
    };
  }
  function keyParts(key) {
    var p = key.split('-');
    return [Number(p[0]), Number(p[1]) - 1, Number(p[2])];
  }
  function shiftKey(key, n) {
    var p = keyParts(key);
    return new Date(Date.UTC(p[0], p[1], p[2] + n)).toISOString().slice(0, 10);
  }
  function dowOf(key) {
    var p = keyParts(key);
    return new Date(Date.UTC(p[0], p[1], p[2])).getUTCDay();
  }
  function instantOf(key, mins) {
    var p = keyParts(key);
    return Date.UTC(p[0], p[1], p[2], 0, mins) - UAE_OFFSET;
  }
  function holidayOn(key) {
    for (var i = 0; HOLIDAYS.length > i; i++) {
      if (HOLIDAYS[i].d === key) { return HOLIDAYS[i]; }
    }
    return null;
  }
  function isTradingDay(key) {
    var w = dowOf(key);
    return w > 0 && 6 > w && !holidayOn(key);
  }

  function timeOpts(sec) {
    var o = {hour: '2-digit', minute: '2-digit'};
    if (sec) { o.second = '2-digit'; }
    if (state.fmt === '12') { o.hour12 = true; } else { o.hourCycle = 'h23'; }
    return o;
  }
  function fmtTime(ts, tz, sec) {
    var o = timeOpts(sec);
    o.timeZone = tz;
    return new Intl.DateTimeFormat('th-TH', o).format(new Date(ts));
  }
  function fmtDateTime(ts, tz) {
    var o = timeOpts(false);
    o.timeZone = tz;
    o.weekday = 'short';
    o.day = 'numeric';
    o.month = 'short';
    return new Intl.DateTimeFormat('th-TH-u-ca-gregory', o).format(new Date(ts));
  }
  function fmtLongDate(ts, tz) {
    return new Intl.DateTimeFormat('th-TH-u-ca-gregory', {timeZone: tz, weekday: 'long', day: 'numeric', month: 'long', year: 'numeric'}).format(new Date(ts));
  }
  function dateStr(ts, tz) {
    return new Intl.DateTimeFormat('en-CA', {timeZone: tz, year: 'numeric', month: '2-digit', day: '2-digit'}).format(new Date(ts));
  }
  function dayTag(ts, tz) {
    var d = (Date.parse(dateStr(ts, tz)) - Date.parse(dateStr(ts, UAE_TZ))) / DAY;
    if (d > 0) { return ' (+' + d + ' วัน)'; }
    if (0 > d) { return ' (' + d + ' วัน)'; }
    return '';
  }
  function tzName(tz, ts) {
    try {
      var parts = new Intl.DateTimeFormat('en-US', {timeZone: tz, timeZoneName: 'shortOffset'}).formatToParts(new Date(ts));
      for (var i = 0; parts.length > i; i++) {
        if (parts[i].type === 'timeZoneName') { return parts[i].value.replace('GMT', 'UTC'); }
      }
    } catch (e) {}
    return tz;
  }
  function dur(ms) {
    var s = Math.max(0, Math.floor(ms / 1000));
    var d = Math.floor(s / 86400);
    var h = Math.floor((s % 86400) / 3600);
    var m = Math.floor((s % 3600) / 60);
    var sec = s % 60;
    return (d > 0 ? d + ' วัน ' : '') + pad(h) + ':' + pad(m) + ':' + pad(sec);
  }

  function getStatus(now) {
    var p = uaeParts(now);
    var hol = holidayOn(p.key);
    var res = {code: 'closed', reason: ''};
    if (p.dow === 0 || p.dow === 6) { res.reason = 'วันหยุดสุดสัปดาห์ (เสาร์–อาทิตย์)'; return res; }
    if (hol) { res.code = 'holiday'; res.reason = hol.n + (hol.est ? ' (ประมาณการ)' : ''); return res; }
    for (var i = 0; SESSIONS.length > i; i++) {
      var s = SESSIONS[i];
      if (p.mins >= s.s && s.e > p.mins) { res.code = s.k; res.reason = s.name; return res; }
    }
    res.reason = p.mins >= 900 ? 'ปิดตลาดแล้วสำหรับวันนี้' : 'ยังไม่ถึงเวลาเปิดตลาดของวันนี้';
    return res;
  }
  function nextEvent(now) {
    var p = uaeParts(now);
    var out = {ev: null, open: null};
    for (var i = 0; 15 > i; i++) {
      var key = shiftKey(p.key, i);
      if (!isTradingDay(key)) { continue; }
      for (var j = 0; BOUNDS.length > j; j++) {
        var ts = instantOf(key, BOUNDS[j].m);
        if (ts > now) {
          if (!out.ev) { out.ev = {ts: ts, t: BOUNDS[j].t}; }
          if (BOUNDS[j].open && !out.open) { out.open = ts; }
        }
      }
      if (out.ev && out.open) { break; }
    }
    return out;
  }
  function localMins(ts, tz) {
    var parts = new Intl.DateTimeFormat('en-US', {timeZone: tz, weekday: 'short', hour: '2-digit', minute: '2-digit', hourCycle: 'h23'}).formatToParts(new Date(ts));
    var map = {Sun: 0, Mon: 1, Tue: 2, Wed: 3, Thu: 4, Fri: 5, Sat: 6};
    var r = {dow: 0, mins: 0};
    var h = 0;
    var m = 0;
    for (var i = 0; parts.length > i; i++) {
      if (parts[i].type === 'weekday') { r.dow = map[parts[i].value]; }
      if (parts[i].type === 'hour') { h = Number(parts[i].value) % 24; }
      if (parts[i].type === 'minute') { m = Number(parts[i].value); }
    }
    r.mins = h * 60 + m;
    return r;
  }
  function isOtherOpen(o, now) {
    var lm = localMins(now, o.tz);
    if (lm.dow === 0 || lm.dow === 6) { return false; }
    for (var i = 0; o.sess.length > i; i++) {
      if (lm.mins >= o.sess[i][0] && o.sess[i][1] > lm.mins) { return true; }
    }
    return false;
  }

  function buildBar() {
    var bar = $('uaeBar');
    SESSIONS.forEach(function (s) {
      var seg = el('div', null, 'uae-seg uae-' + s.k);
      seg.style.left = ((s.s - 480) / 480 * 100) + '%';
      seg.style.width = ((s.e - s.s) / 480 * 100) + '%';
      seg.title = s.name;
      bar.insertBefore(seg, $('uaeMarker'));
    });
  }
  function buildZones() {
    var sel = $('uaeTz');
    var list = ZONES.slice();
    var found = false;
    list.forEach(function (z) { if (z[0] === state.tz) { found = true; } });
    if (!found) { list.unshift([state.tz, 'เขตเวลาของอุปกรณ์ (' + state.tz + ')']); }
    sel.textContent = '';
    list.forEach(function (z) {
      var o = el('option', z[1]);
      o.value = z[0];
      sel.appendChild(o);
    });
    sel.value = state.tz;
  }

  function renderSessions(now, code) {
    var p = uaeParts(now);
    var tb = $('uaeSessBody');
    tb.textContent = '';
    $('uaeHdrUser').textContent = 'เวลาของคุณ (' + tzName(state.tz, now) + ')';
    SESSIONS.forEach(function (s) {
      var a = instantOf(p.key, s.s);
      var b = instantOf(p.key, s.e);
      var tr = el('tr', null, s.k === code ? 'uae-now' : '');
      tr.appendChild(el('td', s.name));
      tr.appendChild(el('td', fmtTime(a, UAE_TZ) + ' – ' + fmtTime(b, UAE_TZ)));
      tr.appendChild(el('td', fmtTime(a, state.tz) + ' – ' + fmtTime(b, state.tz) + dayTag(a, state.tz)));
      tb.appendChild(tr);
    });
  }
  function renderHolidays(now) {
    var todayKey = uaeParts(now).key;
    var tb = $('uaeHolBody');
    tb.textContent = '';
    var shown = 0;
    var nextH = null;
    HOLIDAYS.forEach(function (h) {
      if (h.d >= todayKey && !nextH) { nextH = h; }
      var ok = state.hol === 'up' ? h.d >= todayKey : h.d.slice(0, 4) === state.hol;
      if (!ok) { return; }
      var p = keyParts(h.d);
      var tr = el('tr');
      tr.appendChild(el('td', fmtLongDate(Date.UTC(p[0], p[1], p[2], 12), 'UTC')));
      tr.appendChild(el('td', h.n));
      var td = el('td');
      td.appendChild(el('span', h.est ? 'ประมาณการ' : 'ยืนยันแล้ว', 'uae-tag'));
      tr.appendChild(td);
      tb.appendChild(tr);
      shown++;
    });
    if (shown === 0) {
      var er = el('tr');
      var etd = el('td', 'ไม่มีวันหยุดที่บันทึกไว้ในช่วงนี้');
      etd.colSpan = 3;
      er.appendChild(etd);
      tb.appendChild(er);
    }
    if (nextH) {
      var np = keyParts(nextH.d);
      var tp = keyParts(todayKey);
      var diff = Math.round((Date.UTC(np[0], np[1], np[2]) - Date.UTC(tp[0], tp[1], tp[2])) / DAY);
      $('uaeHolNext').textContent = 'วันหยุดถัดไป: ' + nextH.n + (diff === 0 ? ' (วันนี้)' : ' (อีก ' + diff + ' วัน)');
    } else {
      $('uaeHolNext').textContent = '';
    }
  }
  function renderOthers(now, code) {
    var ul = $('uaeOthers');
    ul.textContent = '';
    OTHERS.forEach(function (o) {
      var open = isOtherOpen(o, now);
      var li = el('li');
      li.appendChild(el('span', o.name));
      var txt = open ? 'เปิดอยู่' : 'ปิด';
      if (open && code === 'open') { txt += ' · ทับซ้อนกับ ' + MARKETS[state.market].short; }
      li.appendChild(el('span', txt + ' · ' + fmtTime(now, o.tz) + ' เวลาท้องถิ่น'));
      ul.appendChild(li);
    });
  }

  function tick() {
    var now = Date.now();
    var p = uaeParts(now);
    var st = getStatus(now);
    var ne = nextEvent(now);
    var badge = $('uaeBadge');
    badge.className = 'uae-badge uae-' + st.code;
    badge.textContent = MARKETS[state.market].short + ': ' + BADGES[st.code];
    $('uaeReason').textContent = st.reason;
    if (ne.ev) {
      $('uaeCount').textContent = dur(ne.ev.ts - now);
      $('uaeNext').textContent = ne.ev.t + ' เวลา ' + fmtDateTime(ne.ev.ts, state.tz) + ' (' + tzName(state.tz, now) + ')';
    }
    if (ne.open) {
      $('uaeNextOpen').textContent = 'เปิดซื้อขายครั้งถัดไป: ' + fmtDateTime(ne.open, state.tz);
    }
    $('uaeLblUae').textContent = 'เวลาที่ตลาด (' + tzName(UAE_TZ, now) + ')';
    $('uaeLblUser').textContent = 'เวลาของคุณ (' + tzName(state.tz, now) + ')';
    $('uaeClockUae').textContent = fmtTime(now, UAE_TZ, true);
    $('uaeDateUae').textContent = fmtLongDate(now, UAE_TZ);
    $('uaeClockUser').textContent = fmtTime(now, state.tz, true);
    $('uaeDateUser').textContent = fmtLongDate(now, state.tz);
    var pct = (p.mins - 480) / 480 * 100;
    $('uaeMarker').style.left = Math.min(99.5, Math.max(0, pct)) + '%';
    renderOthers(now, st.code);
    if (p.key !== lastKey) {
      lastKey = p.key;
      renderSessions(now, st.code);
      renderHolidays(now);
    }
    if (state.notify && ne.open && ne.open !== notifiedFor) {
      var left = ne.open - now;
      if (left > 0 && 15 * 60000 >= left) {
        notifiedFor = ne.open;
        try {
          if ('Notification' in window && Notification.permission === 'granted') {
            new Notification(MARKETS[state.market].short + ' จะเปิดซื้อขายในอีก 15 นาที');
          }
        } catch (e) {}
      }
    }
  }
  function renderAll() {
    var now = Date.now();
    var st = getStatus(now);
    lastKey = uaeParts(now).key;
    renderSessions(now, st.code);
    renderHolidays(now);
    tick();
  }

  function icsStamp(ts) {
    return new Date(ts).toISOString().replace(/[-:]/g, '').replace(/\.\d{3}/, '');
  }
  function downloadIcs() {
    var now = Date.now();
    var p = uaeParts(now);
    var m = MARKETS[state.market];
    var lines = ['BEGIN:VCALENDAR', 'VERSION:2.0', 'PRODID:-//DFM ADX Trading Hours//TH', 'CALSCALE:GREGORIAN'];
    var count = 0;
    for (var i = 0; 30 > i && 10 > count; i++) {
      var key = shiftKey(p.key, i);
      if (!isTradingDay(key)) { continue; }
      var a = instantOf(key, 600);
      var b = instantOf(key, 900);
      if (b > now) {
        count++;
        lines.push('BEGIN:VEVENT');
        lines.push('UID:' + m.short.toLowerCase() + '-' + key + '@trading-hours');
        lines.push('DTSTAMP:' + icsStamp(now));
        lines.push('DTSTART:' + icsStamp(a));
        lines.push('DTEND:' + icsStamp(b));
        lines.push('SUMMARY:' + m.short + ' ซื้อขาย 10:00-15:00 (UTC+4)');
        lines.push('BEGIN:VALARM');
        lines.push('TRIGGER:-PT15M');
        lines.push('ACTION:DISPLAY');
        lines.push('DESCRIPTION:' + m.short + ' จะเปิดซื้อขายใน 15 นาที');
        lines.push('END:VALARM');
        lines.push('END:VEVENT');
      }
    }
    lines.push('END:VCALENDAR');
    try {
      var blob = new Blob([lines.join('\r\n')], {type: 'text/calendar;charset=utf-8'});
      var url = URL.createObjectURL(blob);
      var a2 = document.createElement('a');
      a2.href = url;
      a2.download = m.short.toLowerCase() + '-trading-hours.ics';
      document.body.appendChild(a2);
      a2.click();
      document.body.removeChild(a2);
      setTimeout(function () { URL.revokeObjectURL(url); }, 1500);
      msg('สร้างไฟล์ปฏิทินแล้ว (' + count + ' วันซื้อขาย)');
    } catch (e) {
      msg('ไม่สามารถสร้างไฟล์ปฏิทินในเบราว์เซอร์นี้ได้');
    }
  }

  function init() {
    var det = '';
    try { det = Intl.DateTimeFormat().resolvedOptions().timeZone || ''; } catch (e) {}
    if (det && validTz(det)) { state.tz = det; }
    loadPrefs();
    buildZones();
    buildBar();
    $('uaeMarket').value = state.market;
    $('uaeFmt').value = state.fmt;
    $('uaeMarket').addEventListener('change', function () { state.market = this.value; savePrefs(); renderAll(); });
    $('uaeTz').addEventListener('change', function () { state.tz = this.value; savePrefs(); renderAll(); });
    $('uaeFmt').addEventListener('change', function () { state.fmt = this.value; savePrefs(); renderAll(); });
    $('uaeHolSel').addEventListener('change', function () { state.hol = this.value; renderHolidays(Date.now()); });
    $('uaeIcs').addEventListener('click', downloadIcs);
    $('uaeNotify').addEventListener('change', function () {
      var box = this;
      state.notify = box.checked;
      if (!box.checked) { msg(''); return; }
      if (!('Notification' in window)) {
        box.checked = false;
        state.notify = false;
        msg('เบราว์เซอร์นี้ไม่รองรับการแจ้งเตือน');
        return;
      }
      try {
        Notification.requestPermission().then(function (r) {
          if (r === 'granted') {
            msg('เปิดแจ้งเตือนแล้ว กรุณาเปิดหน้านี้ค้างไว้');
          } else {
            box.checked = false;
            state.notify = false;
            msg('ยังไม่ได้อนุญาตการแจ้งเตือนในเบราว์เซอร์');
          }
        });
      } catch (e) {
        box.checked = false;
        state.notify = false;
        msg('ไม่สามารถขอสิทธิ์การแจ้งเตือนได้');
      }
    });
    renderAll();
    setInterval(tick, 1000);
  }
  init();
})();
</script>

## วิธีใช้งานเครื่องมือ

1. **เลือกตลาด** จากเมนู "ตลาด" ระหว่างตลาดหลักทรัพย์ดูไบ (DFM) หรืออาบูดาบี (ADX) ปัจจุบันทั้งสองตลาดใช้ตารางเวลาซื้อขายชุดเดียวกัน
2. **เลือกเขตเวลาของคุณ** เครื่องมือจะตรวจจับเขตเวลาจากอุปกรณ์ให้อัตโนมัติ และเปลี่ยนเป็นเวลาไทย อินโดนีเซีย สิงคโปร์ หรือที่อื่นได้ในเมนู "เขตเวลาของคุณ"
3. **อ่านป้ายสถานะ** สีเขียวคือเปิดซื้อขาย สีเหลืองอำพันคือก่อนเปิดตลาด สีส้มคือช่วงประมูลปิดตลาด สีเทาคือปิดทำการ และสีแดงคือวันหยุดตลาด
4. **ดูนับถอยหลัง** ตัวเลขใหญ่คือเวลาที่เหลือถึงเหตุการณ์ถัดไป เช่น ตลาดเปิดหรือปิด พร้อมบอกวันและเวลาตามเขตเวลาของคุณ
5. **เช็กตารางช่วงซื้อขาย** ตารางแสดงเวลาที่ตลาดและเวลาของคุณคู่กัน หากข้ามวันจะมีป้าย (+1 วัน) กำกับ แถวที่ไฮไลต์คือช่วงที่กำลังเกิดขึ้น
6. **ตรวจวันหยุด** เลือกดูวันหยุดที่จะถึง หรือดูทั้งปี 2026 และ 2027 โดยวันที่ที่เป็น "ประมาณการ" ควรตรวจซ้ำกับประกาศอย่างเป็นทางการอีกครั้ง
7. **ใช้ปฏิทินและแจ้งเตือน** กดดาวน์โหลดไฟล์ .ics เพื่อนำเข้า Google Calendar, Apple Calendar หรือ Outlook ได้ และเปิดแจ้งเตือนก่อนตลาดเปิด 15 นาทีได้ (ต้องเปิดแท็บนี้ค้างไว้)
8. **เทียบกับตลาดอื่น** ส่วน "ตลาดอื่นที่เปิดอยู่ตอนนี้" ช่วยดูว่า SET, LSE และ NYSE เปิดพร้อมกับตลาดที่เลือกหรือไม่

## ตารางเวลาเปิดปิดโดยสรุป

ตลาดซื้อขายวันจันทร์ถึงศุกร์ และปิดวันเสาร์–อาทิตย์

| ช่วงเวลา | ดูไบ/อาบูดาบี (UTC+4) | ไทย / WIB (UTC+7) | WITA (UTC+8) | WIT (UTC+9) |
| --- | --- | --- | --- | --- |
| ก่อนเปิดตลาด (Pre-open) | 09:30 – 10:00 | 12:30 – 13:00 | 13:30 – 14:00 | 14:30 – 15:00 |
| ซื้อขายต่อเนื่อง (Continuous Trading) | 10:00 – 14:45 | 13:00 – 17:45 | 14:00 – 18:45 | 15:00 – 19:45 |
| ประมูลปิดตลาด (Closing Auction) | 14:45 – 15:00 | 17:45 – 18:00 | 18:45 – 19:00 | 19:45 – 20:00 |

ตารางนี้อ้างอิงเวลามาตรฐานของตลาด อาจมีการปรับเวลาในช่วงรอมฎอนหรือตามประกาศพิเศษ ควรตรวจสอบกับเว็บไซต์ทางการ [DFM](https://www.dfm.ae) และ [ADX](https://www.adx.ae) ก่อนส่งคำสั่งซื้อขายจริง

## คำศัพท์ที่ควรรู้

- **DFM (Dubai Financial Market)** ตลาดหลักทรัพย์ดูไบ ซื้อขายหุ้น ตราสารหนี้ และกองทุนที่ได้รับอนุมัติ
- **ADX (Abu Dhabi Securities Exchange)** ตลาดหลักทรัพย์อาบูดาบี เป็นตลาดหลักอีกแห่งของสหรัฐอาหรับเอมิเรตส์
- **UTC+4 / GMT+4** เขตเวลาของ UAE ซึ่งเร็วกว่า UTC 4 ชั่วโมง และไม่มีการปรับเวลาออมแสง
- **Pre-open (ก่อนเปิดตลาด)** ช่วงรับคำสั่งซื้อขายล่วงหน้าเพื่อหาราคาเปิด ยังไม่มีการจับคู่ซื้อขายต่อเนื่อง ช่วงท้ายของช่วงนี้มักห้ามยกเลิกคำสั่ง
- **Continuous Trading (ซื้อขายต่อเนื่อง)** ช่วงที่คำสั่งซื้อและขายจับคู่กันทันทีตามราคาและเวลาที่ส่งเข้ามา
- **Closing Auction (ประมูลปิดตลาด)** ช่วงสั้น ๆ ก่อนปิด ที่ตลาดรวบรวมคำสั่งเพื่อหาราคาปิดอย่างเป็นทางการ
- **ราคาปิด (Official Closing Price)** ราคาที่จับคู่ได้ในช่วงประมูลปิดตลาด หากไม่มีการจับคู่จะใช้ราคาซื้อขายล่าสุดก่อนประมูล
- **Settlement T+2** การส่งมอบและชำระเงินหลังวันซื้อขาย 2 วันทำการ (T คือวันที่ซื้อขาย)
- **วันหยุดสุดสัปดาห์** ตลาดหยุดวันเสาร์และอาทิตย์ จึงไม่มีการซื้อขายแม้เป็นวันทำการของบางประเทศ
- **อีดิ้ลฟิฏร์ (Eid al-Fitr)** วันออกบวชหลังสิ้นสุดเดือนรอมฎอน เป็นวันหยุดตลาดหลายวัน
- **อีดิ้ลอัฎฮา (Eid al-Adha)** เทศกาลบูชายัญ มักมีวันหยุดต่อเนื่องหลายวัน โดยมีวันอะรอฟะฮ์นำหน้า
- **วันอะรอฟะฮ์ (Arafat Day)** วันก่อนอีดิ้ลอัฎฮา ซึ่งตลาดมักปิดทำการ
- **ปีใหม่อิสลาม (Hijri New Year)** วันแรกของปีปฏิทินจันทรคติอิสลาม วันที่ในปฏิทินสากลจึงเปลี่ยนไปทุกปี
- **ประมาณการ** วันหยุดที่ยังไม่มีประกาศทางการ คำนวณจากปฏิทินจันทรคติ อาจคลาดเคลื่อน 1 วัน
- **ช่วงเวลาทับซ้อน (Overlap)** ช่วงที่สองตลาดเปิดพร้อมกัน เหมาะกับการเปรียบเทียบสภาพคล่องและการเคลื่อนไหวของราคา
- **ไฟล์ .ics** รูปแบบมาตรฐานของไฟล์ปฏิทิน นำเข้าได้กับแอปปฏิทินเกือบทุกชนิด
- **AED (ดีร์แฮมสหรัฐอาหรับเอมิเรตส์)** สกุลเงินหลักของ UAE ที่ใช้ซื้อขายในตลาด

## คำถามที่พบบ่อย

### ตลาดหุ้นดูไบเปิดกี่โมงตามเวลาไทย

ช่วงซื้อขายต่อเนื่องคือ 13:00–17:45 น. เวลาไทย ส่วนช่วงก่อนเปิดตลาดคือ 12:30–13:00 น. และช่วงประมูลปิดตลาดคือ 17:45–18:00 น.

### ตลาดหุ้นดูไบเปิดวันศุกร์หรือไม่

เปิด ตลาด DFM และ ADX ซื้อขายวันจันทร์ถึงศุกร์ และหยุดวันเสาร์กับอาทิตย์

### DFM กับ ADX เวลาเปิดปิดเหมือนกันไหม

ปัจจุบันทั้งสองตลาดใช้ตารางเวลาเดียวกัน คือเปิดซื้อขาย 10:00–14:45 น. ตามเวลา UAE แล้วตามด้วยการประมูลปิดตลาดถึง 15:00 น.

### ตลาดหุ้น UAE ปิดวันไหนบ้าง

ปิดวันเสาร์–อาทิตย์ และวันหยุดสำคัญ เช่น วันขึ้นปีใหม่ อีดิ้ลฟิฏร์ วันอะรอฟะฮ์ อีดิ้ลอัฎฮา และปีใหม่อิสลาม ดูรายการในตารางวันหยุดด้านบน

### ADX จะซื้อขายตลอด 24 ชั่วโมงหรือไม่

ADX ประกาศแผนทยอยเปิดซื้อขายตลอด 24 ชั่วโมงกับหลักทรัพย์ที่เลือกตั้งแต่ปี 2027 แต่ยังไม่มีการประกาศวันที่เริ่มและรายชื่อหลักทรัพย์ ตารางด้านบนจึงยังเป็นเวลาซื้อขายปกติ

### ข้อมูลในหน้านี้ใช้ตัดสินใจลงทุนได้หรือไม่

ข้อมูลมีไว้เพื่อการอ้างอิงเท่านั้น ไม่ใช่คำแนะนำการลงทุน ควรยืนยันเวลาและวันหยุดกับตลาดหรือโบรกเกอร์ของคุณก่อนส่งคำสั่งทุกครั้ง นอกจากนี้ยังไม่รวมการปิดทำการกะทันหัน

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[
{"@type":"Question","name":"ตลาดหุ้นดูไบเปิดกี่โมงตามเวลาไทย","acceptedAnswer":{"@type":"Answer","text":"ช่วงซื้อขายต่อเนื่องคือ 13:00–17:45 น. เวลาไทย ช่วงก่อนเปิดตลาด 12:30–13:00 น. และช่วงประมูลปิดตลาด 17:45–18:00 น."}},
{"@type":"Question","name":"ตลาดหุ้นดูไบเปิดวันศุกร์หรือไม่","acceptedAnswer":{"@type":"Answer","text":"เปิด ตลาด DFM และ ADX ซื้อขายวันจันทร์ถึงศุกร์ และหยุดวันเสาร์กับอาทิตย์"}},
{"@type":"Question","name":"DFM กับ ADX เวลาเปิดปิดเหมือนกันไหม","acceptedAnswer":{"@type":"Answer","text":"ปัจจุบันทั้งสองตลาดใช้ตารางเวลาเดียวกัน คือเปิดซื้อขาย 10:00–14:45 น. ตามเวลา UAE แล้วตามด้วยการประมูลปิดตลาดถึง 15:00 น."}},
{"@type":"Question","name":"ตลาดหุ้น UAE ปิดวันไหนบ้าง","acceptedAnswer":{"@type":"Answer","text":"ปิดวันเสาร์–อาทิตย์ และวันหยุดสำคัญ เช่น วันขึ้นปีใหม่ อีดิ้ลฟิฏร์ วันอะรอฟะฮ์ อีดิ้ลอัฎฮา และปีใหม่อิสลาม"}},
{"@type":"Question","name":"ADX จะซื้อขายตลอด 24 ชั่วโมงหรือไม่","acceptedAnswer":{"@type":"Answer","text":"ADX ประกาศแผนทยอยเปิดซื้อขายตลอด 24 ชั่วโมงกับหลักทรัพย์ที่เลือกตั้งแต่ปี 2027 แต่ยังไม่มีการประกาศวันที่เริ่มและรายชื่อหลักทรัพย์"}}
]}
</script>