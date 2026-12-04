---
title: เวลาเปิดปิด ตลาดหลักทรัพย์นครโฮจิมินห์ ออนไลน์ ฟรี
h1: เวลาเปิดปิด ตลาดหลักทรัพย์นครโฮจิมินห์
description: ดูเวลาเปิดปิด ตลาดหลักทรัพย์นครโฮจิมินห์ (HOSE) ตามเขตเวลาของคุณ นับถอยหลังเรียลไทม์ ช่วงประมูลเปิดปิด วันหยุดตลาด และเครื่องคิดวันชำระราคา T+ ใช้งานฟรี
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-04T09:00:00+07:00'
weight: 192
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิด ตลาดหลักทรัพย์นครโฮจิมินห์
- เวลาเปิดปิด ตลาดหลักทรัพย์นครโฮจิมินห์ ออนไลน์
- เวลาและนาฬิกา
---

<div id="hose-tool" class="hose-tool">
<div class="hose-card">
<div class="hose-row">
<span class="hose-badge hose-closed" id="hose-badge">กำลังโหลด</span>
<span class="hose-state" id="hose-state" aria-live="polite"></span>
</div>
<div class="hose-countdown" id="hose-countdown">--:--:--</div>
<div class="hose-until" id="hose-until"></div>
<div class="hose-clocks">
<div><span>เวลาเวียดนาม (ICT, UTC+7)</span><strong id="hose-clock-vn">--:--:--</strong></div>
<div><span id="hose-clock-label">เวลาของคุณ</span><strong id="hose-clock-local">--:--:--</strong></div>
</div>
<div class="hose-next">
<div id="hose-next-open"></div>
<div id="hose-next-close"></div>
</div>
</div>
<div class="hose-card">
<div class="hose-field">
<label for="hose-tz">เขตเวลาของคุณ</label>
<select id="hose-tz"></select>
</div>
<div class="hose-timeline" id="hose-timeline" role="img" aria-label="แผนภาพช่วงเวลาซื้อขายของ HOSE ตามเวลาเวียดนาม"></div>
<div class="hose-axis"><span>08:00</span><span>10:00</span><span>12:00</span><span>14:00</span><span>16:00</span></div>
<div class="hose-legend">
<span><i class="hose-dot hose-seg-auction"></i>ช่วงประมูล (ATO/ATC)</span>
<span><i class="hose-dot hose-seg-continuous"></i>ซื้อขายต่อเนื่อง</span>
<span><i class="hose-dot hose-seg-break"></i>พักกลางวัน</span>
</div>
<div class="hose-scroll">
<table class="hose-table">
<thead><tr><th>ช่วงซื้อขาย</th><th>เวลาเวียดนาม</th><th id="hose-th-local">เวลาของคุณ</th></tr></thead>
<tbody id="hose-sessions"></tbody>
</table>
</div>
<p class="hose-note">ซื้อขายวันจันทร์ถึงศุกร์ ยกเว้นวันหยุดตลาด เวียดนามไม่ใช้เวลาออมแสง (DST) จึงเป็น UTC+7 ตลอดปี</p>
</div>
<div class="hose-card">
<h2>ปฏิทินและการแจ้งเตือน</h2>
<div class="hose-actions">
<button type="button" id="hose-ics">ดาวน์โหลดไฟล์ปฏิทิน (.ics)</button>
</div>
<div class="hose-field hose-inline">
<label><input type="checkbox" id="hose-notify"> เตือนก่อนตลาดเปิดและก่อนตลาดปิด</label>
<select id="hose-notify-min" aria-label="เตือนล่วงหน้ากี่นาที">
<option value="5">ล่วงหน้า 5 นาที</option>
<option value="10" selected>ล่วงหน้า 10 นาที</option>
<option value="15">ล่วงหน้า 15 นาที</option>
<option value="30">ล่วงหน้า 30 นาที</option>
</select>
</div>
<p class="hose-note" id="hose-notify-msg">การแจ้งเตือนทำงานขณะเปิดหน้านี้ค้างไว้เท่านั้น ไฟล์ปฏิทินเป็นแบบทำซ้ำวันจันทร์ถึงศุกร์และไม่รู้จักวันหยุดตลาด</p>
</div>
<div class="hose-card">
<h2>วันหยุดและวันซื้อขายถัดไป</h2>
<p id="hose-next-trading"></p>
<ul id="hose-holidays" class="hose-list"></ul>
<p class="hose-note">รายการนี้มีเฉพาะวันหยุดที่ตรงกับวันที่คงที่ทุกปี ส่วนวันหยุดตามปฏิทินจันทรคติ เช่น เต๊ด (ตรุษเวียดนาม) และวันหุ่งเวือง รวมถึงวันหยุดชดเชย ให้ตรวจสอบกับประกาศของ HOSE ก่อนวางแผนซื้อขาย</p>
</div>
<div class="hose-card">
<h2>เครื่องคิดวันชำระราคา (T+)</h2>
<div class="hose-field hose-inline">
<label for="hose-trade-date">วันที่ซื้อขาย</label>
<input type="date" id="hose-trade-date">
<label for="hose-t">ระยะชำระราคา</label>
<select id="hose-t">
<option value="0">T+0</option>
<option value="1">T+1</option>
<option value="2" selected>T+2</option>
<option value="3">T+3</option>
</select>
</div>
<p id="hose-settle-result" class="hose-result" aria-live="polite"></p>
<p class="hose-note">นับเฉพาะวันซื้อขาย ข้ามเสาร์ อาทิตย์ และวันหยุดในรายการข้างต้น ระยะชำระราคาจริงขึ้นกับกฎของตลาดและโบรกเกอร์ของคุณ</p>
</div>
<div class="hose-card">
<h2>เทียบเวลากับตลาดอื่นในเอเชีย</h2>
<div class="hose-scroll">
<table class="hose-table">
<thead><tr><th>ตลาด</th><th>เวลาท้องถิ่น</th><th id="hose-th-compare">เวลาของคุณ</th><th>ตอนนี้</th></tr></thead>
<tbody id="hose-compare"></tbody>
</table>
</div>
<p class="hose-note">ข้อมูลโดยประมาณเพื่อเปรียบเทียบ ไม่รวมวันหยุดของแต่ละตลาดและไม่รวมช่วงประมูลของตลาดอื่น</p>
</div>
</div>
<style>
.hose-tool{margin:16px 0;font-size:16px;line-height:1.55}
.hose-tool *{box-sizing:border-box}
.hose-card{border:1px solid rgba(128,128,128,.35);border-radius:12px;padding:16px;margin:0 0 16px}
.hose-card h2{font-size:1.1rem;margin:0 0 10px}
.hose-row{display:flex;flex-wrap:wrap;align-items:center;gap:10px}
.hose-badge{display:inline-block;padding:4px 12px;border-radius:999px;font-weight:700;font-size:.95rem}
.hose-open{background:rgba(34,197,94,.22);color:#15803d}
.hose-auction{background:rgba(245,158,11,.25);color:#b45309}
.hose-break{background:rgba(59,130,246,.22);color:#1d4ed8}
.hose-closed{background:rgba(128,128,128,.25);color:inherit}
@media (prefers-color-scheme: dark){.hose-open{color:#4ade80}.hose-auction{color:#fbbf24}.hose-break{color:#93c5fd}}
.hose-state{font-weight:600}
.hose-countdown{font-size:2.4rem;font-weight:800;font-variant-numeric:tabular-nums;margin:8px 0 0;letter-spacing:.02em}
.hose-until{opacity:.8;margin:0 0 12px}
.hose-clocks{display:flex;flex-wrap:wrap;gap:16px 32px;margin:8px 0}
.hose-clocks span{display:block;font-size:.85rem;opacity:.75}
.hose-clocks strong{font-size:1.3rem;font-variant-numeric:tabular-nums}
.hose-next{font-size:.92rem;opacity:.85;margin-top:8px}
.hose-field{display:flex;flex-direction:column;gap:6px;margin:0 0 14px}
.hose-inline{flex-direction:row;flex-wrap:wrap;align-items:center;gap:8px 12px}
.hose-field label{font-weight:600}
.hose-tool select,.hose-tool input[type=date],.hose-tool button{font:inherit;padding:8px 10px;border-radius:8px;border:1px solid rgba(128,128,128,.5);background:transparent;color:inherit;max-width:100%}
.hose-tool button{cursor:pointer;font-weight:600}
.hose-timeline{position:relative;height:34px;border-radius:8px;background:rgba(128,128,128,.12);overflow:hidden;margin-top:4px}
.hose-seg{position:absolute;top:0;bottom:0}
.hose-seg-auction{background:rgba(245,158,11,.7)}
.hose-seg-continuous{background:rgba(34,197,94,.6)}
.hose-seg-break{background:rgba(59,130,246,.35)}
.hose-now-line{position:absolute;top:0;bottom:0;width:3px;background:#ef4444;display:none}
.hose-axis{display:flex;justify-content:space-between;font-size:.78rem;opacity:.7;margin:4px 0 8px}
.hose-legend{display:flex;flex-wrap:wrap;gap:6px 16px;font-size:.85rem;margin-bottom:12px}
.hose-dot{display:inline-block;width:12px;height:12px;border-radius:3px;margin-right:6px;vertical-align:-1px}
.hose-scroll{overflow-x:auto}
.hose-table{border-collapse:collapse;width:100%;min-width:360px}
.hose-table th,.hose-table td{text-align:left;padding:8px 10px;border-bottom:1px solid rgba(128,128,128,.3);font-variant-numeric:tabular-nums}
.hose-table tr.hose-now td{background:rgba(34,197,94,.18);font-weight:700}
.hose-note{font-size:.85rem;opacity:.75;margin:10px 0 0}
.hose-list{margin:0;padding-left:20px}
.hose-result{font-weight:700;font-size:1.05rem;margin:4px 0 0}
</style>
<script>
(function () {
  'use strict';
  var OFFSET = 7;
  var DAY = 86400000;
  var HOME_TZ = 'Asia/Ho_Chi_Minh';
  var FIXED = {
    '01-01': 'วันขึ้นปีใหม่',
    '04-30': 'วันรวมชาติ',
    '05-01': 'วันแรงงานสากล',
    '09-02': 'วันชาติเวียดนาม'
  };
  // รูปแบบ: {d: 'YYYY-MM-DD', n: 'ชื่อวันหยุด'} ใช้เพิ่มวันหยุดจันทรคติและวันหยุดชดเชยตามประกาศ HOSE
  var EXTRA = [];
  var SESSIONS = [
    {id: 'ato', name: 'ประมูลเปิดตลาด (ATO)', s: 540, e: 555, kind: 'auction', until: 'ถึงเริ่มซื้อขายต่อเนื่อง'},
    {id: 'am', name: 'ซื้อขายต่อเนื่อง ช่วงเช้า', s: 555, e: 690, kind: 'open', until: 'ถึงพักกลางวัน'},
    {id: 'lunch', name: 'พักกลางวัน', s: 690, e: 780, kind: 'break', until: 'ถึงเปิดช่วงบ่าย'},
    {id: 'pm', name: 'ซื้อขายต่อเนื่อง ช่วงบ่าย', s: 780, e: 870, kind: 'open', until: 'ถึงประมูลปิดตลาด (ATC)'},
    {id: 'atc', name: 'ประมูลปิดตลาด (ATC)', s: 870, e: 885, kind: 'auction', until: 'ถึงตลาดปิด'}
  ];
  var EXCH = [
    {n: 'HOSE (เวียดนาม)', off: 7, s: [[540, 690], [780, 885]]},
    {n: 'SET (ไทย)', off: 7, s: [[600, 750], [870, 990]]},
    {n: 'IDX (อินโดนีเซีย)', off: 7, s: [[540, 720], [810, 949]], fri: [[540, 690], [840, 949]]},
    {n: 'SGX (สิงคโปร์)', off: 8, s: [[540, 720], [780, 1020]]},
    {n: 'HKEX (ฮ่องกง)', off: 8, s: [[570, 720], [780, 960]]}
  ];
  var ZONES = [
    ['Asia/Bangkok', 'กรุงเทพฯ / ฮานอย'], ['Asia/Jakarta', 'จาการ์ตา (WIB)'],
    ['Asia/Makassar', 'มากัสซาร์ (WITA)'], ['Asia/Jayapura', 'จายาปุระ (WIT)'],
    ['Asia/Singapore', 'สิงคโปร์'], ['Asia/Kuala_Lumpur', 'กัวลาลัมเปอร์'],
    ['Asia/Manila', 'มะนิลา'], ['Asia/Hong_Kong', 'ฮ่องกง'],
    ['Asia/Shanghai', 'ปักกิ่ง / เซี่ยงไฮ้'], ['Asia/Taipei', 'ไทเป'],
    ['Asia/Tokyo', 'โตเกียว'], ['Asia/Seoul', 'โซล'],
    ['Asia/Kolkata', 'อินเดีย'], ['Asia/Dubai', 'ดูไบ'],
    ['Europe/London', 'ลอนดอน'], ['Europe/Berlin', 'เบอร์ลิน'],
    ['America/New_York', 'นิวยอร์ก'], ['America/Los_Angeles', 'ลอสแอนเจลิส'],
    ['Australia/Sydney', 'ซิดนีย์'], ['UTC', 'UTC']
  ];
  function $(id) { return document.getElementById(id); }
  function two(n) { return (n < 10 ? '0' : '') + n; }
  function hm(min) { return two(Math.floor(min / 60)) + ':' + two(min % 60); }
  function store(k, v) { try { window.localStorage.setItem(k, v); } catch (e) {} }
  function load(k) { try { return window.localStorage.getItem(k); } catch (e) { return null; } }
  function el(tag, text, cls) {
    var n = document.createElement(tag);
    if (text !== undefined && text !== null) { n.textContent = text; }
    if (cls) { n.className = cls; }
    return n;
  }
  function clear(n) { while (n.firstChild) { n.removeChild(n.firstChild); } }
  var fcache = {};
  function fmt(name, tz, loc, opts) {
    var k = name + '|' + tz;
    if (!fcache[k]) {
      opts.timeZone = tz;
      fcache[k] = new Intl.DateTimeFormat(loc, opts);
    }
    return fcache[k];
  }
  function hmIn(ts, tz) {
    return fmt('hm', tz, 'en-GB', {hour: '2-digit', minute: '2-digit', hourCycle: 'h23'}).format(new Date(ts));
  }
  function hmsIn(ts, tz) {
    return fmt('hms', tz, 'en-GB', {hour: '2-digit', minute: '2-digit', second: '2-digit', hourCycle: 'h23'}).format(new Date(ts));
  }
  function dtIn(ts, tz) {
    return fmt('dt', tz, 'th-TH', {weekday: 'short', day: 'numeric', month: 'short', hour: '2-digit', minute: '2-digit', hourCycle: 'h23'}).format(new Date(ts));
  }
  function ymdIn(ts, tz) {
    return fmt('ymd', tz, 'en-CA', {year: 'numeric', month: '2-digit', day: '2-digit'}).format(new Date(ts));
  }
  function longDay(key) {
    return fmt('long', 'UTC', 'th-TH', {weekday: 'long', day: 'numeric', month: 'long', year: 'numeric'}).format(new Date(key));
  }
  function validTz(tz) {
    try { new Intl.DateTimeFormat('en-GB', {timeZone: tz}); return true; } catch (e) { return false; }
  }
  function gmtLabel(tz) {
    try {
      var parts = new Intl.DateTimeFormat('en-US', {timeZone: tz, timeZoneName: 'shortOffset'}).formatToParts(new Date());
      for (var i = 0; i < parts.length; i++) {
        if (parts[i].type === 'timeZoneName') { return parts[i].value; }
      }
    } catch (e) {}
    return '';
  }
  function vnParts(ms) {
    var d = new Date(ms + OFFSET * 3600000);
    return {
      min: d.getUTCHours() * 60 + d.getUTCMinutes(),
      sec: d.getUTCSeconds(),
      dayStart: Date.UTC(d.getUTCFullYear(), d.getUTCMonth(), d.getUTCDate())
    };
  }
  function at(key, min) { return key + min * 60000 - OFFSET * 3600000; }
  function isWeekend(key) { var w = new Date(key).getUTCDay(); return w === 0 || w === 6; }
  function isHoliday(key) {
    var d = new Date(key);
    var md = two(d.getUTCMonth() + 1) + '-' + two(d.getUTCDate());
    if (FIXED[md]) { return true; }
    var full = d.getUTCFullYear() + '-' + md;
    for (var i = 0; i < EXTRA.length; i++) { if (EXTRA[i].d === full) { return true; } }
    return false;
  }
  function isTrading(key) { return !isWeekend(key) && !isHoliday(key); }
  function nextTrading(key) {
    var k = key;
    for (var i = 0; i < 60; i++) { if (isTrading(k)) { return k; } k += DAY; }
    return k;
  }
  function dayDiff(ts, tz) {
    var a = ymdIn(ts, tz).split('-');
    var localKey = Date.UTC(parseInt(a[0], 10), parseInt(a[1], 10) - 1, parseInt(a[2], 10));
    return Math.round((localKey - vnParts(ts).dayStart) / DAY);
  }
  function diffText(n) {
    if (n > 0) { return ' (วันถัดไป)'; }
    if (n !== 0) { return ' (วันก่อนหน้า)'; }
    return '';
  }
  function fmtCountdown(ms) {
    var s = Math.max(0, Math.floor(ms / 1000));
    var d = Math.floor(s / 86400); s -= d * 86400;
    var h = Math.floor(s / 3600); s -= h * 3600;
    var m = Math.floor(s / 60); s -= m * 60;
    return (d > 0 ? d + ' วัน ' : '') + two(h) + ':' + two(m) + ':' + two(s);
  }
  function getState(now) {
    var p = vnParts(now), key = p.dayStart, trading = isTrading(key);
    var st = {p: p, kind: 'closed', session: null, reason: '', target: 0, until: ''};
    if (trading) {
      for (var i = 0; i < SESSIONS.length; i++) {
        var s = SESSIONS[i];
        if (p.min >= s.s && p.min < s.e) {
          st.session = s; st.kind = s.kind; st.target = at(key, s.e); st.until = s.until;
          break;
        }
      }
      if (!st.session) {
        if (p.min < 540) { st.reason = 'pre'; st.target = at(key, 540); st.until = 'ถึงตลาดเปิด (ประมูลเปิด ATO)'; }
        else { st.reason = 'post'; }
      }
    } else {
      st.reason = isWeekend(key) ? 'weekend' : 'holiday';
    }
    var nextKey = nextTrading(key + DAY);
    if (!st.target) { st.target = at(nextKey, 540); st.until = 'ถึงตลาดเปิดครั้งถัดไป'; }
    st.nextOpen = (trading && p.min < 540) ? at(key, 540) : at(nextKey, 540);
    st.nextClose = (trading && p.min < 885) ? at(key, 885) : at(nextKey, 885);
    return st;
  }
  var tz = HOME_TZ;
  var dirty = true;
  var lastMinute = -1;
  var lastKey = 0;
  var notified = {};
  var nowLine = null;
  var sessionRows = {};
  var BADGE = {'open': 'hose-open', 'auction': 'hose-auction', 'break': 'hose-break', 'closed': 'hose-closed'};
  var BADGE_TEXT = {'open': 'เปิดอยู่', 'auction': 'เปิดอยู่ (ช่วงประมูล)', 'break': 'พักกลางวัน', 'closed': 'ปิด'};
  var REASON = {'pre': 'ยังไม่ถึงเวลาเปิดตลาดวันนี้', 'post': 'หมดเวลาซื้อขายของวันนี้', 'weekend': 'วันหยุดสุดสัปดาห์', 'holiday': 'วันหยุดตลาด'};
  function renderStatus(now) {
    var st = getState(now);
    var badge = $('hose-badge');
    badge.className = 'hose-badge ' + BADGE[st.kind];
    badge.textContent = BADGE_TEXT[st.kind];
    $('hose-state').textContent = st.session ? st.session.name : REASON[st.reason];
    $('hose-countdown').textContent = fmtCountdown(st.target - now);
    $('hose-until').textContent = 'อีกเท่านี้' + st.until;
    $('hose-clock-vn').textContent = hmsIn(now, HOME_TZ);
    $('hose-clock-local').textContent = hmsIn(now, tz);
    $('hose-next-open').textContent = 'เปิดตลาดครั้งถัดไป ' + dtIn(st.nextOpen, tz);
    $('hose-next-close').textContent = 'ปิดตลาดครั้งถัดไป ' + dtIn(st.nextClose, tz);
    for (var id in sessionRows) {
      if (Object.prototype.hasOwnProperty.call(sessionRows, id)) {
        sessionRows[id].className = (st.session && st.session.id === id) ? 'hose-now' : '';
      }
    }
    if (nowLine) {
      var pos = st.p.min + st.p.sec / 60;
      if (pos >= 480 && pos <= 960) {
        nowLine.style.display = 'block';
        nowLine.style.left = ((pos - 480) / 480 * 100) + '%';
      } else {
        nowLine.style.display = 'none';
      }
    }
    maybeNotify(st, now);
  }
  function renderSessions(now) {
    var key = vnParts(now).dayStart;
    var body = $('hose-sessions');
    clear(body);
    sessionRows = {};
    SESSIONS.forEach(function (s) {
      var tr = document.createElement('tr');
      var a = at(key, s.s), b = at(key, s.e);
      tr.appendChild(el('td', s.name));
      tr.appendChild(el('td', hm(s.s) + ' - ' + hm(s.e)));
      tr.appendChild(el('td', hmIn(a, tz) + ' - ' + hmIn(b, tz) + diffText(dayDiff(a, tz))));
      body.appendChild(tr);
      sessionRows[s.id] = tr;
    });
    $('hose-th-local').textContent = 'เวลาของคุณ (' + tz + ')';
    $('hose-clock-label').textContent = 'เวลาของคุณ (' + tz + ')';
  }
  function renderCompare(now) {
    var body = $('hose-compare');
    clear(body);
    $('hose-th-compare').textContent = 'เวลาของคุณ (' + tz + ')';
    EXCH.forEach(function (x) {
      var local = new Date(now + x.off * 3600000);
      var dow = local.getUTCDay();
      var min = local.getUTCHours() * 60 + local.getUTCMinutes();
      var dayKey = Date.UTC(local.getUTCFullYear(), local.getUTCMonth(), local.getUTCDate());
      var sess = (dow === 5 && x.fri) ? x.fri : x.s;
      var open = false;
      var mine = [], theirs = [];
      sess.forEach(function (r) {
        theirs.push(hm(r[0]) + '-' + hm(r[1]));
        var a = dayKey + r[0] * 60000 - x.off * 3600000;
        var b = dayKey + r[1] * 60000 - x.off * 3600000;
        mine.push(hmIn(a, tz) + '-' + hmIn(b, tz));
        if (min >= r[0] && min < r[1]) { open = true; }
      });
      if (dow === 0 || dow === 6) { open = false; }
      var tr = document.createElement('tr');
      tr.appendChild(el('td', x.n));
      tr.appendChild(el('td', theirs.join(', ')));
      tr.appendChild(el('td', mine.join(', ')));
      tr.appendChild(el('td', open ? 'เปิด' : 'ปิด'));
      body.appendChild(tr);
    });
  }
  function renderHolidays(now) {
    var key = vnParts(now).dayStart;
    var list = $('hose-holidays');
    clear(list);
    var items = [];
    var y0 = new Date(key).getUTCFullYear();
    for (var y = y0; y <= y0 + 1; y++) {
      for (var md in FIXED) {
        if (Object.prototype.hasOwnProperty.call(FIXED, md)) {
          var q = md.split('-');
          items.push({k: Date.UTC(y, parseInt(q[0], 10) - 1, parseInt(q[1], 10)), n: FIXED[md]});
        }
      }
    }
    EXTRA.forEach(function (e) {
      var q = e.d.split('-');
      items.push({k: Date.UTC(parseInt(q[0], 10), parseInt(q[1], 10) - 1, parseInt(q[2], 10)), n: e.n});
    });
    items = items.filter(function (i) { return i.k >= key; });
    items.sort(function (a, b) { return a.k - b.k; });
    items.slice(0, 6).forEach(function (i) {
      var t = longDay(i.k) + ' - ' + i.n;
      if (isWeekend(i.k)) { t += ' (ตรงกับวันหยุดสุดสัปดาห์ อาจมีวันหยุดชดเชย)'; }
      list.appendChild(el('li', t));
    });
    var nt = nextTrading(key);
    var txt = isTrading(key) ? 'วันนี้เป็นวันซื้อขาย' : 'วันซื้อขายถัดไป ' + longDay(nt);
    $('hose-next-trading').textContent = txt;
  }
  function renderSettle() {
    var input = $('hose-trade-date').value;
    var out = $('hose-settle-result');
    if (!input) { out.textContent = 'เลือกวันที่ซื้อขายเพื่อคำนวณ'; return; }
    var q = input.split('-');
    var key = Date.UTC(parseInt(q[0], 10), parseInt(q[1], 10) - 1, parseInt(q[2], 10));
    var n = parseInt($('hose-t').value, 10);
    var prefix = '';
    if (!isTrading(key)) {
      key = nextTrading(key);
      prefix = 'วันที่เลือกไม่ใช่วันซื้อขาย คำนวณจากวันซื้อขายถัดไปแทน ';
    }
    var cur = key;
    while (n > 0) {
      cur += DAY;
      if (isTrading(cur)) { n -= 1; }
    }
    out.textContent = prefix + 'วันชำระราคา ' + longDay(cur);
  }
  function buildTimeline() {
    var box = $('hose-timeline');
    clear(box);
    SESSIONS.forEach(function (s) {
      var seg = el('div', null, 'hose-seg hose-seg-' + (s.kind === 'open' ? 'continuous' : s.kind));
      seg.style.left = ((s.s - 480) / 480 * 100) + '%';
      seg.style.width = ((s.e - s.s) / 480 * 100) + '%';
      seg.title = s.name + ' ' + hm(s.s) + ' - ' + hm(s.e);
      box.appendChild(seg);
    });
    nowLine = el('div', null, 'hose-now-line');
    box.appendChild(nowLine);
  }
  function buildTzSelect() {
    var sel = $('hose-tz');
    var device = 'UTC';
    try { device = Intl.DateTimeFormat().resolvedOptions().timeZone || 'UTC'; } catch (e) {}
    var list = ZONES.slice();
    var known = false;
    list.forEach(function (z) { if (z[0] === device) { known = true; } });
    if (!known && validTz(device)) { list.unshift([device, 'เขตเวลาของอุปกรณ์']); }
    list.forEach(function (z) {
      var o = el('option', z[1] + ' (' + gmtLabel(z[0]) + ')');
      o.value = z[0];
      sel.appendChild(o);
    });
    var saved = load('hose-tz');
    var pick = (saved && validTz(saved)) ? saved : (validTz(device) ? device : 'UTC');
    sel.value = pick;
    if (sel.value !== pick) { sel.value = 'UTC'; }
    tz = sel.value;
    sel.addEventListener('change', function () {
      tz = sel.value;
      store('hose-tz', tz);
      dirty = true;
      tick();
    });
  }
  function buildIcs() {
    var start = nextTrading(vnParts(Date.now()).dayStart);
    var d = new Date(start);
    var ymd = d.getUTCFullYear() + two(d.getUTCMonth() + 1) + two(d.getUTCDate());
    var stamp = new Date().toISOString().replace(/[-:]/g, '').replace(/\.\d{3}/, '');
    function ev(uid, title, from, to) {
      return [
        'BEGIN:VEVENT',
        'UID:' + uid + '-' + ymd + '@hose-trading-hours',
        'DTSTAMP:' + stamp,
        'DTSTART:' + ymd + 'T' + from + '00Z',
        'DTEND:' + ymd + 'T' + to + '00Z',
        'RRULE:FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR',
        'SUMMARY:' + title,
        'BEGIN:VALARM',
        'ACTION:DISPLAY',
        'DESCRIPTION:' + title,
        'TRIGGER:-PT10M',
        'END:VALARM',
        'END:VEVENT'
      ].join('\r\n');
    }
    return [
      'BEGIN:VCALENDAR',
      'VERSION:2.0',
      'PRODID:-//HOSE Trading Hours//TH',
      'CALSCALE:GREGORIAN',
      ev('hose-open', 'HOSE ประมูลเปิดตลาด ATO', '0200', '0215'),
      ev('hose-close', 'HOSE ประมูลปิดตลาด ATC', '0730', '0745'),
      'END:VCALENDAR'
    ].join('\r\n');
  }
  function downloadIcs() {
    var blob = new Blob([buildIcs()], {type: 'text/calendar;charset=utf-8'});
    var url = URL.createObjectURL(blob);
    var a = document.createElement('a');
    a.href = url;
    a.download = 'hose-trading-hours.ics';
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    setTimeout(function () { URL.revokeObjectURL(url); }, 1000);
  }
  function maybeNotify(st, now) {
    var cb = $('hose-notify');
    if (!cb.checked || typeof Notification === 'undefined' || Notification.permission !== 'granted') { return; }
    var lead = parseInt($('hose-notify-min').value, 10) * 60000;
    var items = [[st.nextOpen, 'HOSE จะเปิดตลาด (ประมูลเปิด ATO)'], [st.nextClose, 'HOSE จะปิดตลาด']];
    items.forEach(function (it) {
      var left = it[0] - now;
      if (left > 0 && left <= lead && !notified[it[0]]) {
        notified[it[0]] = true;
        try { new Notification('HOSE', {body: it[1] + ' ในอีก ' + Math.ceil(left / 60000) + ' นาที'}); } catch (e) {}
      }
    });
  }
  function setupNotify() {
    var cb = $('hose-notify');
    var msg = $('hose-notify-msg');
    if (typeof Notification === 'undefined') {
      cb.disabled = true;
      msg.textContent = 'เบราว์เซอร์นี้ไม่รองรับการแจ้งเตือน ใช้ไฟล์ปฏิทิน (.ics) แทนได้';
      return;
    }
    cb.addEventListener('change', function () {
      if (!cb.checked) { return; }
      if (Notification.permission === 'granted') { return; }
      function done(result) {
        if (result !== 'granted') {
          cb.checked = false;
          msg.textContent = 'ไม่ได้รับอนุญาตให้แจ้งเตือน ตรวจสอบการตั้งค่าเบราว์เซอร์';
        }
      }
      try {
        var r = Notification.requestPermission(done);
        if (r && typeof r.then === 'function') { r.then(done); }
      } catch (e) { cb.checked = false; }
    });
  }
  function tick() {
    var now = Date.now();
    var minute = Math.floor(now / 60000);
    var key = vnParts(now).dayStart;
    if (dirty || minute !== lastMinute || key !== lastKey) {
      renderSessions(now);
      renderCompare(now);
      renderHolidays(now);
      lastMinute = minute;
      lastKey = key;
      dirty = false;
    }
    renderStatus(now);
  }
  function init() {
    if (!$('hose-tool')) { return; }
    buildTimeline();
    buildTzSelect();
    setupNotify();
    var today = vnParts(Date.now()).dayStart;
    var d = new Date(today);
    $('hose-trade-date').value = d.getUTCFullYear() + '-' + two(d.getUTCMonth() + 1) + '-' + two(d.getUTCDate());
    var savedT = load('hose-t');
    if (savedT === '0' || savedT === '1' || savedT === '2' || savedT === '3') { $('hose-t').value = savedT; }
    $('hose-trade-date').addEventListener('change', renderSettle);
    $('hose-t').addEventListener('change', function () { store('hose-t', $('hose-t').value); renderSettle(); });
    $('hose-ics').addEventListener('click', downloadIcs);
    renderSettle();
    tick();
    window.setInterval(tick, 1000);
  }
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', init);
  } else {
    init();
  }
})();
</script>

## วิธีใช้งานเครื่องมือ

1. **ดูสถานะตลาด** ป้ายสีด้านบนบอกว่า HOSE กำลังเปิด อยู่ในช่วงประมูล พักกลางวัน หรือปิด ตัวเลขใหญ่คือเวลานับถอยหลังถึงเหตุการณ์ถัดไป เช่น ถึงพักกลางวันหรือถึงตลาดปิด
2. **เลือกเขตเวลา** ค่าเริ่มต้นเป็นเขตเวลาของอุปกรณ์คุณ เปลี่ยนได้จากรายการ ตารางและนาฬิกาจะแปลงเวลาให้ทันที และเครื่องมือจะจำค่าที่เลือกไว้
3. **อ่านแผนภาพเวลา** แถบสีแสดงช่วงซื้อขายตามเวลาเวียดนาม ตั้งแต่ 08:00 ถึง 16:00 เส้นสีแดงคือเวลาปัจจุบัน
4. **อ่านตารางช่วงซื้อขาย** แถวที่ไฮไลต์คือช่วงที่กำลังเกิดขึ้น คอลัมน์ขวาคือเวลาในเขตเวลาของคุณ ถ้าเวลาข้ามวันจะมีคำว่า (วันถัดไป) หรือ (วันก่อนหน้า) ต่อท้าย
5. **เพิ่มลงปฏิทินและตั้งเตือน** กดดาวน์โหลดไฟล์ .ics เพื่อนำเข้า Google Calendar, Apple Calendar หรือ Outlook ได้ หรือติ๊กช่องเตือนเพื่อรับการแจ้งเตือนจากเบราว์เซอร์ก่อนตลาดเปิดและปิด โดยต้องเปิดหน้านี้ค้างไว้
6. **ตรวจวันหยุด** ดูวันหยุดที่กำลังจะมาถึงและวันซื้อขายถัดไป ก่อนวางแผนซื้อขายหรือโอนเงิน
7. **คำนวณวันชำระราคา** เลือกวันที่ซื้อขายและระยะ T+ เครื่องมือจะข้ามเสาร์ อาทิตย์ และวันหยุดให้
8. **เทียบกับตลาดอื่น** ดูว่าตลาดไทย อินโดนีเซีย สิงคโปร์ และฮ่องกงเปิดตรงกับ HOSE หรือไม่

## ช่วงเวลาซื้อขายของ HOSE

| ช่วง | เวลาเวียดนาม (ICT) | ความหมาย |
| --- | --- | --- |
| ประมูลเปิดตลาด (ATO) | 09:00 - 09:15 | รับคำสั่งและหาราคาเปิดด้วยการจับคู่ครั้งเดียว |
| ซื้อขายต่อเนื่อง ช่วงเช้า | 09:15 - 11:30 | จับคู่คำสั่งทันทีเมื่อราคาตรงกัน |
| พักกลางวัน | 11:30 - 13:00 | ไม่มีการจับคู่คำสั่ง |
| ซื้อขายต่อเนื่อง ช่วงบ่าย | 13:00 - 14:30 | จับคู่คำสั่งทันทีเมื่อราคาตรงกัน |
| ประมูลปิดตลาด (ATC) | 14:30 - 14:45 | หาราคาปิดด้วยการจับคู่ครั้งเดียว |

เวลาเวียดนามเท่ากับเวลาไทยและเวลา WIB ของอินโดนีเซีย (UTC+7) ไม่มีการปรับเวลาออมแสง ตารางนี้อ้างอิงระเบียบการซื้อขายหลักทรัพย์ของ HOSE การซื้อขายแบบตกลงราคา (Put-through) มีช่วงเวลาของตนเอง ให้ดูประกาศของ HOSE หรือสอบถามโบรกเกอร์

## คำศัพท์ที่ควรรู้

| คำศัพท์ | ความหมายสั้น ๆ |
| --- | --- |
| HOSE | ตลาดหลักทรัพย์นครโฮจิมินห์ (Ho Chi Minh Stock Exchange) ตลาดหุ้นหลักของเวียดนาม ซื้อขายหุ้น กองทุน ETF และวอร์แรนต์ |
| VN-Index | ดัชนีที่วัดภาพรวมราคาหุ้นที่จดทะเบียนใน HOSE |
| ICT | Indochina Time เขตเวลาของเวียดนาม เท่ากับ UTC+7 |
| DST | เวลาออมแสง (Daylight Saving Time) เวียดนามไม่ใช้ ทำให้เวลาของ HOSE ไม่เปลี่ยนตลอดปี |
| ATO | At the Opening คำสั่งที่ส่งเข้าช่วงประมูลเปิดตลาด ใช้หาราคาเปิด |
| ATC | At the Close คำสั่งที่ส่งเข้าช่วงประมูลปิดตลาด ใช้หาราคาปิด |
| LO | Limit Order คำสั่งซื้อขายที่ระบุราคาเอง จับคู่เมื่อราคาตลาดมาถึง |
| MP | Market Price คำสั่งซื้อขายตามราคาตลาด ใช้ในช่วงซื้อขายต่อเนื่อง |
| การจับคู่แบบเป็นช่วง (Auction) | รวบรวมคำสั่งไว้แล้วจับคู่ครั้งเดียวที่ราคาเดียว ใช้ในช่วง ATO และ ATC |
| ซื้อขายต่อเนื่อง (Continuous) | จับคู่คำสั่งทันทีที่ราคาซื้อและขายตรงกัน |
| Put-through | การซื้อขายแบบตกลงราคาระหว่างผู้ซื้อและผู้ขาย มักใช้กับรายการขนาดใหญ่ |
| Lot / Odd lot | Lot คือหน่วยซื้อขายมาตรฐาน (หุ้น 100 หุ้น) ส่วน Odd lot คือจำนวนที่น้อยกว่า 1 lot |
| ราคาอ้างอิง | ราคาที่ใช้เป็นฐานคำนวณกรอบราคาของวันนั้น |
| ราคาเพดาน / ราคาพื้น | ราคาสูงสุดและต่ำสุดที่ซื้อขายได้ในวันเดียว หุ้นและกองทุนปิดมีกรอบ +/-7% จากราคาอ้างอิง |
| T+ | จำนวนวันซื้อขายหลังวันที่ซื้อขายจนถึงวันชำระราคา เช่น T+2 คือสองวันซื้อขายถัดไป |
| วันหยุดตลาด | วันที่ตลาดไม่เปิดซื้อขาย เช่น เสาร์ อาทิตย์ และวันหยุดราชการ |
| ปิดก่อนเวลา | วันที่ตลาดปิดเร็วกว่าปกติ ซึ่งมักประกาศล่วงหน้าโดยตลาด |

## คำถามที่พบบ่อย

### ตลาดหุ้นโฮจิมินห์ (HOSE) เปิดกี่โมง

HOSE เริ่มช่วงประมูลเปิดตลาดเวลา 09:00 และเริ่มซื้อขายต่อเนื่องเวลา 09:15 ตามเวลาเวียดนาม ซึ่งตรงกับเวลาไทยและเวลา WIB ของอินโดนีเซีย

### HOSE พักกลางวันกี่โมง

พักกลางวันเวลา 11:30 ถึง 13:00 ตามเวลาเวียดนาม ช่วงนี้ไม่มีการจับคู่คำสั่งซื้อขาย

### HOSE ปิดตลาดกี่โมง

ซื้อขายต่อเนื่องช่วงบ่ายสิ้นสุดเวลา 14:30 จากนั้นเข้าช่วงประมูลปิดตลาด (ATC) จนถึง 14:45 ตามเวลาเวียดนาม

### HOSE เปิดวันไหนบ้าง

เปิดวันจันทร์ถึงศุกร์ ยกเว้นวันหยุดตลาด เช่น วันขึ้นปีใหม่ วันรวมชาติ วันแรงงานสากล วันชาติเวียดนาม และวันหยุดเต๊ด

### เวียดนามใช้เวลาออมแสง (DST) หรือไม่

ไม่ใช้ เวียดนามอยู่ที่ UTC+7 ตลอดปี เวลาเปิดปิดของ HOSE จึงไม่เปลี่ยน แต่ผลต่างเมื่อเทียบกับยุโรปหรือสหรัฐอเมริกาอาจเปลี่ยนตามฤดูกาลในฝั่งนั้น

### ATO และ ATC คืออะไร

ATO คือช่วงประมูลเปิดตลาด และ ATC คือช่วงประมูลปิดตลาด ทั้งสองช่วงจับคู่คำสั่งครั้งเดียวเพื่อหาราคาเปิดและราคาปิดของวัน

### วันชำระราคาหุ้น HOSE คือเมื่อไร

ใช้เครื่องคิด T+ ด้านบนเพื่อคำนวณ โดยนับเฉพาะวันซื้อขาย ระยะชำระราคาจริงขึ้นกับกฎของตลาดและโบรกเกอร์ ควรตรวจสอบกับโบรกเกอร์ก่อนทุกครั้ง

## ข้อควรทราบ

เครื่องมือนี้ให้ข้อมูลเพื่อการอ้างอิงเท่านั้น ไม่ใช่คำแนะนำการลงทุน กรุณาตรวจสอบเวลา วันหยุด และกฎล่าสุดกับประกาศของ HOSE และโบรกเกอร์ของคุณ การปิดตลาดกะทันหัน เช่น จากสภาพอากาศหรือเหตุขัดข้องของระบบ ไม่รวมอยู่ในเครื่องมือนี้ ปรับปรุงข้อมูลล่าสุดวันที่ 4 ธันวาคม 2569

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[
{"@type":"Question","name":"ตลาดหุ้นโฮจิมินห์ (HOSE) เปิดกี่โมง","acceptedAnswer":{"@type":"Answer","text":"HOSE เริ่มช่วงประมูลเปิดตลาดเวลา 09:00 และเริ่มซื้อขายต่อเนื่องเวลา 09:15 ตามเวลาเวียดนาม ซึ่งตรงกับเวลาไทยและเวลา WIB ของอินโดนีเซีย"}},
{"@type":"Question","name":"HOSE พักกลางวันกี่โมง","acceptedAnswer":{"@type":"Answer","text":"พักกลางวันเวลา 11:30 ถึง 13:00 ตามเวลาเวียดนาม ช่วงนี้ไม่มีการจับคู่คำสั่งซื้อขาย"}},
{"@type":"Question","name":"HOSE ปิดตลาดกี่โมง","acceptedAnswer":{"@type":"Answer","text":"ซื้อขายต่อเนื่องช่วงบ่ายสิ้นสุดเวลา 14:30 จากนั้นเข้าช่วงประมูลปิดตลาด (ATC) จนถึง 14:45 ตามเวลาเวียดนาม"}},
{"@type":"Question","name":"HOSE เปิดวันไหนบ้าง","acceptedAnswer":{"@type":"Answer","text":"เปิดวันจันทร์ถึงศุกร์ ยกเว้นวันหยุดตลาด เช่น วันขึ้นปีใหม่ วันรวมชาติ วันแรงงานสากล วันชาติเวียดนาม และวันหยุดเต๊ด"}},
{"@type":"Question","name":"เวียดนามใช้เวลาออมแสง (DST) หรือไม่","acceptedAnswer":{"@type":"Answer","text":"ไม่ใช้ เวียดนามอยู่ที่ UTC+7 ตลอดปี เวลาเปิดปิดของ HOSE จึงไม่เปลี่ยน แต่ผลต่างเมื่อเทียบกับยุโรปหรือสหรัฐอเมริกาอาจเปลี่ยนตามฤดูกาลในฝั่งนั้น"}},
{"@type":"Question","name":"ATO และ ATC คืออะไร","acceptedAnswer":{"@type":"Answer","text":"ATO คือช่วงประมูลเปิดตลาด และ ATC คือช่วงประมูลปิดตลาด ทั้งสองช่วงจับคู่คำสั่งครั้งเดียวเพื่อหาราคาเปิดและราคาปิดของวัน"}},
{"@type":"Question","name":"วันชำระราคาหุ้น HOSE คือเมื่อไร","acceptedAnswer":{"@type":"Answer","text":"ใช้เครื่องคิด T+ ด้านบนเพื่อคำนวณ โดยนับเฉพาะวันซื้อขาย ระยะชำระราคาจริงขึ้นกับกฎของตลาดและโบรกเกอร์ ควรตรวจสอบกับโบรกเกอร์ก่อนทุกครั้ง"}}
]}
</script>