---
title: เวลาเปิดปิดตลาดหุ้นเยอรมนี ออนไลน์ ฟรี
h1: เวลาเปิดปิดตลาดหุ้นเยอรมนี
description: 'ตรวจสอบเวลาเปิดปิดตลาดหุ้นเยอรมนี (Xetra) ดูสถานะเปิด-ปิดตอนนี้ นับถอยหลัง แปลงเป็นเวลาไทย พร้อมวันหยุดและ DST ตัวเลขใหญ่ ใช้ฟรีทั้งมือถือและคอมพิวเตอร์'
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-10T09:00:00+07:00'
weight: 209
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิดตลาดหุ้นเยอรมนี
- เวลาเปิดปิดตลาดหุ้นเยอรมนี ออนไลน์
- เวลาและนาฬิกา
---

**คำตอบสั้น ๆ:** ตลาดหุ้นเยอรมนี (Xetra ที่แฟรงก์เฟิร์ต) ซื้อขายวันจันทร์–ศุกร์ เวลา 09:00–17:30 น. ตามเวลาเยอรมนี ตรงกับ 15:00–23:30 น. ตามเวลาไทยในช่วงฤดูหนาว (CET, UTC+1) และ 14:00–22:30 น. ตามเวลาไทยในช่วงฤดูร้อน (CEST, UTC+2) เครื่องมือด้านล่างแสดงสถานะเปิด-ปิดแบบเรียลไทม์ พร้อมนับถอยหลังและแปลงเป็นเวลาของคุณโดยอัตโนมัติ

<style>
#xt-app{color-scheme:light dark;max-width:100%;margin:1rem 0;font-family:inherit;line-height:1.5}
#xt-app *{box-sizing:border-box}
#xt-app .xt-card{border:1px solid rgba(128,128,128,.35);border-radius:14px;padding:1rem;margin:0 0 1rem;background:rgba(128,128,128,.06)}
#xt-app h2{font-size:1.15rem;margin:0 0 .6rem}
#xt-app .xt-hero{text-align:center;padding:1.4rem 1rem}
#xt-app .xt-badge{display:inline-block;padding:.35rem 1rem;border-radius:999px;font-weight:700;color:#fff;background:#6b7280}
#xt-app .xt-badge.open{background:#15803d}
#xt-app .xt-badge.closed{background:#b91c1c}
#xt-app .xt-badge.auction{background:#b45309}
#xt-app .xt-badge.pre{background:#1d4ed8}
#xt-app .xt-label{margin-top:.6rem;opacity:.85}
#xt-app .xt-count{font-size:clamp(2.2rem,10vw,4.6rem);font-weight:800;font-variant-numeric:tabular-nums;line-height:1.15;margin:.2rem 0}
#xt-app .xt-next,#xt-app .xt-sub{font-size:.95rem;opacity:.9}
#xt-app .xt-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:.8rem;align-items:end}
#xt-app label{display:block;font-size:.85rem;opacity:.85;margin-bottom:.25rem}
#xt-app select,#xt-app input[type=date]{width:100%;padding:.5rem;border-radius:8px;border:1px solid rgba(128,128,128,.5);background:transparent;color:inherit;font:inherit}
#xt-app button{padding:.5rem .9rem;border-radius:8px;border:1px solid rgba(128,128,128,.5);background:rgba(128,128,128,.15);color:inherit;font:inherit;cursor:pointer}
#xt-app .xt-row{display:flex;flex-wrap:wrap;gap:.6rem;align-items:center;margin:.4rem 0}
#xt-app .xt-row label{display:inline-flex;align-items:center;gap:.35rem;margin:0}
#xt-app .xt-scroll{overflow-x:auto}
#xt-app table{width:100%;border-collapse:collapse;min-width:540px}
#xt-app th,#xt-app td{padding:.5rem .6rem;border-bottom:1px solid rgba(128,128,128,.25);text-align:left;vertical-align:top}
#xt-app tr.xt-now td{background:rgba(21,128,61,.2);font-weight:600}
#xt-app .xt-note{font-size:.85rem;opacity:.8;margin:.5rem 0 0}
#xt-app .xt-desc{font-size:.9rem;opacity:.9}
#xt-app .xt-alert{display:none;padding:.7rem 1rem;border-radius:10px;background:#b45309;color:#fff;margin:0 0 1rem;font-weight:600;cursor:pointer}
#xt-app .xt-line{padding:.25rem 0}
</style>
<div id="xt-app">
<div id="xt-alert" class="xt-alert" role="alert"></div>
<div class="xt-card xt-hero">
<div id="xt-badge" class="xt-badge">กำลังโหลด...</div>
<div id="xt-label" class="xt-label"></div>
<div id="xt-count" class="xt-count">--:--:--</div>
<div id="xt-next" class="xt-next"></div>
<div id="xt-sub" class="xt-sub"></div>
<div class="xt-row" style="justify-content:center"><button type="button" id="xt-copy">คัดลอกสถานะ</button></div>
</div>
<div class="xt-card">
<div class="xt-grid">
<div><label for="xt-tz">เขตเวลาของคุณ</label><select id="xt-tz"></select></div>
<div><label for="xt-date">ดูเวลาของวันที่</label><input type="date" id="xt-date"></div>
<div><button type="button" id="xt-today">กลับไปวันนี้</button></div>
<div><label><input type="checkbox" id="xt-h12"> แสดงเวลาแบบ 12 ชั่วโมง (AM/PM)</label></div>
</div>
</div>
<div class="xt-card">
<h2>ช่วงซื้อขายของ Xetra</h2>
<div class="xt-scroll"><table><thead><tr><th>ช่วงเวลา</th><th>เวลาเยอรมนี</th><th>เวลาของคุณ</th><th>คำอธิบาย</th></tr></thead><tbody id="xt-sess"></tbody></table></div>
<p id="xt-daynote" class="xt-note"></p>
<p class="xt-note">(+1 วัน) หมายถึงตรงกับวันถัดไปในเขตเวลาของคุณ และ (-1 วัน) คือวันก่อนหน้า ช่วงก่อนเปิดตลาดเป็นเวลาโดยประมาณตามตารางมาตรฐานของ Deutsche Börse</p>
<noscript><p>Xetra เปิดซื้อขายวันจันทร์ถึงศุกร์ เวลา 09:00-17:30 น. ตามเวลาเยอรมนี (ประมูลเปิด 08:50-09:00, ประมูลปิด 17:30-17:35) กรุณาเปิด JavaScript เพื่อใช้นับถอยหลังและแปลงเขตเวลา</p></noscript>
</div>
<div class="xt-card">
<h2>เทียบเวลากับตลาดหุ้นอื่น (ช่วงทับซ้อน)</h2>
<div class="xt-scroll"><table><thead><tr><th>ตลาด</th><th>เวลาทำการ (เวลาของคุณ)</th><th>ช่วงที่ทับซ้อนกับ Xetra</th></tr></thead><tbody id="xt-overlap"></tbody></table></div>
<p class="xt-note">คำนวณจากเวลาเปิด-ปิดหลักของแต่ละตลาด ไม่รวมช่วงพักเที่ยง วันหยุด และการปิดก่อนเวลาของตลาดนั้น ๆ</p>
</div>
<div class="xt-card">
<h2>ปฏิทินวันหยุดตลาด Xetra</h2>
<div class="xt-row"><label for="xt-year">ปี</label><select id="xt-year" style="width:auto"></select><button type="button" id="xt-ics">ดาวน์โหลดไฟล์ .ics</button></div>
<div class="xt-scroll"><table><thead><tr><th>วันที่</th><th>วันหยุด</th><th>สถานะ</th></tr></thead><tbody id="xt-hol"></tbody></table></div>
<p class="xt-note">วันหยุดราชการเยอรมันอื่น ๆ เช่น วันรวมชาติ 3 ตุลาคม Xetra ซื้อขายตามปกติ การปิดฉุกเฉินหรือปิดก่อนเวลาไม่รวมอยู่ในปฏิทินนี้</p>
</div>
<div class="xt-card">
<h2>เวลาออมแสง (DST) และส่วนต่างเวลา</h2>
<div id="xt-dst"></div>
</div>
<div class="xt-card">
<h2>แจ้งเตือนก่อนตลาดเปิด/ปิด</h2>
<div class="xt-row">
<label><input type="checkbox" id="xt-rem-open" checked> ก่อนเปิดซื้อขาย</label>
<label><input type="checkbox" id="xt-rem-close" checked> ก่อนปิดซื้อขาย</label>
<label>ล่วงหน้า <select id="xt-rem-lead" style="width:auto"><option value="5">5 นาที</option><option value="15" selected>15 นาที</option><option value="30">30 นาที</option><option value="60">60 นาที</option></select></label>
<button type="button" id="xt-rem-btn">เปิดการแจ้งเตือน</button>
</div>
<p id="xt-rem-msg" class="xt-note">การแจ้งเตือนทำงานเฉพาะตอนที่เปิดหน้านี้ค้างไว้ในเบราว์เซอร์</p>
</div>
<script>
(function () {
  'use strict';
  var BERLIN = 'Europe/Berlin';
  var NY = 'America/New_York';
  var DAY = 86400000;
  var fmtCache = {};
  var tickCount = 0;
  var remOn = false;
  var notified = {};
  var lastCopy = '';
  var sessRows = [];
  var SESSIONS = [
    { id: 'pre', name: 'ก่อนเปิดตลาด (Pre-trading)', s: 450, e: 530, desc: 'รับ แก้ไข และยกเลิกคำสั่งซื้อขายได้ แต่ยังไม่มีการจับคู่' },
    { id: 'oa', name: 'ประมูลเปิดตลาด (Opening Auction)', s: 530, e: 540, desc: 'รวบรวมคำสั่งเพื่อหาราคาเปิด ราคาเปิดถูกกำหนดเมื่อจบช่วงประมูล' },
    { id: 'cont', name: 'ซื้อขายต่อเนื่อง (Continuous Trading)', s: 540, e: 1050, desc: 'ช่วงซื้อขายหลัก คำสั่งซื้อและขายจับคู่กันทันทีตามราคา' },
    { id: 'ca', name: 'ประมูลปิดตลาด (Closing Auction)', s: 1050, e: 1055, desc: 'รวบรวมคำสั่งเพื่อหาราคาปิดของวัน' }
  ];
  var EXCH = [
    { n: 'นิวยอร์ก (NYSE / Nasdaq)', tz: 'America/New_York', o: [9, 30], c: [16, 0] },
    { n: 'ลอนดอน (LSE)', tz: 'Europe/London', o: [8, 0], c: [16, 30] },
    { n: 'โตเกียว (TSE)', tz: 'Asia/Tokyo', o: [9, 0], c: [15, 30] },
    { n: 'ฮ่องกง (HKEX)', tz: 'Asia/Hong_Kong', o: [9, 30], c: [16, 0] },
    { n: 'สิงคโปร์ (SGX)', tz: 'Asia/Singapore', o: [9, 0], c: [17, 0] },
    { n: 'ไทย (SET)', tz: 'Asia/Bangkok', o: [10, 0], c: [16, 30] },
    { n: 'ซิดนีย์ (ASX)', tz: 'Australia/Sydney', o: [10, 0], c: [16, 0] }
  ];
  var ZONES = [
    ['Asia/Bangkok', 'ไทย / เวียดนาม'],
    ['Asia/Jakarta', 'อินโดนีเซีย (WIB)'],
    ['Asia/Makassar', 'อินโดนีเซีย (WITA)'],
    ['Asia/Jayapura', 'อินโดนีเซีย (WIT)'],
    ['Asia/Singapore', 'สิงคโปร์ / มาเลเซีย'],
    ['Asia/Hong_Kong', 'ฮ่องกง'],
    ['Asia/Shanghai', 'จีน'],
    ['Asia/Tokyo', 'ญี่ปุ่น'],
    ['Asia/Kolkata', 'อินเดีย'],
    ['Asia/Dubai', 'ดูไบ'],
    ['Europe/Berlin', 'เยอรมนี'],
    ['Europe/London', 'ลอนดอน'],
    ['America/New_York', 'นิวยอร์ก'],
    ['America/Chicago', 'ชิคาโก'],
    ['America/Los_Angeles', 'ลอสแอนเจลิส'],
    ['Australia/Sydney', 'ซิดนีย์'],
    ['UTC', 'UTC']
  ];
  function $(id) { return document.getElementById(id); }
  function p2(n) { return (n > 9 ? '' : '0') + n; }
  function store(k, v) { try { window.localStorage.setItem(k, v); } catch (e) {} }
  function recall(k, d) {
    try { var v = window.localStorage.getItem(k); return v === null ? d : v; } catch (e) { return d; }
  }
  function clear(n) { while (n.firstChild) { n.removeChild(n.firstChild); } }
  function td(tr, text, cls) {
    var c = document.createElement('td');
    c.textContent = text;
    if (cls) { c.className = cls; }
    tr.appendChild(c);
    return c;
  }
  function addLine(box, text) {
    var d = document.createElement('div');
    d.className = 'xt-line';
    d.textContent = text;
    box.appendChild(d);
  }
  function fmtr(tz) {
    if (!fmtCache[tz]) {
      fmtCache[tz] = new Intl.DateTimeFormat('en-GB', {
        timeZone: tz, hourCycle: 'h23', year: 'numeric', month: '2-digit', day: '2-digit',
        hour: '2-digit', minute: '2-digit', second: '2-digit'
      });
    }
    return fmtCache[tz];
  }
  function parts(ms, tz) {
    var arr = fmtr(tz).formatToParts(new Date(ms));
    var o = {};
    for (var i = 0; arr.length > i; i++) { o[arr[i].type] = arr[i].value; }
    return { y: +o.year, mo: +o.month, d: +o.day, h: (+o.hour) % 24, mi: +o.minute, s: +o.second };
  }
  function offsetMs(ms, tz) {
    var base = Math.floor(ms / 1000) * 1000;
    var p = parts(base, tz);
    return Date.UTC(p.y, p.mo - 1, p.d, p.h, p.mi, p.s) - base;
  }
  function zonedToUtc(y, mo, d, h, mi, tz) {
    var guess = Date.UTC(y, mo - 1, d, h, mi, 0);
    var off = offsetMs(guess, tz);
    var res = guess - off;
    var off2 = offsetMs(res, tz);
    if (off2 !== off) { res = guess - off2; }
    return res;
  }
  function berlinAt(y, mo, d, minutes) {
    return zonedToUtc(y, mo, d, Math.floor(minutes / 60), minutes % 60, BERLIN);
  }
  function dateParts(base) {
    var dd = new Date(base);
    return { y: dd.getUTCFullYear(), mo: dd.getUTCMonth() + 1, d: dd.getUTCDate(), wd: dd.getUTCDay() };
  }
  function utcLabel(ms, tz) {
    var o = offsetMs(ms, tz) / 3600000;
    var a = Math.abs(o);
    var h = Math.floor(a);
    var m = Math.round((a - h) * 60);
    return 'UTC' + (o >= 0 ? '+' : '-') + h + (m ? ':' + p2(m) : '');
  }
  function fmtH(v) {
    var r = Math.round(v * 100) / 100;
    return (r >= 0 ? '+' : '-') + Math.abs(r);
  }
  function fmtHM(ms, tz, h12) {
    var p = parts(ms, tz);
    if (h12) {
      var hh = p.h % 12;
      if (hh === 0) { hh = 12; }
      return hh + ':' + p2(p.mi) + ' ' + (p.h >= 12 ? 'PM' : 'AM');
    }
    return p2(p.h) + ':' + p2(p.mi);
  }
  function thDate(t, opts) {
    try { return new Intl.DateTimeFormat('th-TH-u-ca-gregory', opts).format(new Date(t)); }
    catch (e) { return new Date(t).toUTCString(); }
  }
  function dayTag(ms, tz, refNum) {
    var p = parts(ms, tz);
    var df = Date.UTC(p.y, p.mo - 1, p.d) / DAY - refNum;
    if (df === 0) { return ''; }
    return df > 0 ? ' (+' + df + ' วัน)' : ' (' + df + ' วัน)';
  }
  function rangeText(a, z, tz, h12, refNum) {
    return fmtHM(a, tz, h12) + dayTag(a, tz, refNum) + ' - ' + fmtHM(z, tz, h12) + dayTag(z, tz, refNum);
  }
  /* Holidays */
  function easter(y) {
    var a = y % 19, b = Math.floor(y / 100), c = y % 100;
    var d = Math.floor(b / 4), e = b % 4;
    var f = Math.floor((b + 8) / 25);
    var g = Math.floor((b - f + 1) / 3);
    var h = (19 * a + b - d - g + 15) % 30;
    var i = Math.floor(c / 4), k = c % 4;
    var l = (32 + 2 * e + 2 * i - h - k) % 7;
    var m = Math.floor((a + 11 * h + 22 * l) / 451);
    var month = Math.floor((h + l - 7 * m + 114) / 31);
    var day = ((h + l - 7 * m + 114) % 31) + 1;
    return Date.UTC(y, month - 1, day);
  }
  var hCache = {};
  function holidaysOf(y) {
    if (hCache[y]) { return hCache[y]; }
    var e = easter(y);
    var list = [
      { t: Date.UTC(y, 0, 1), n: 'วันขึ้นปีใหม่ (New Year)' },
      { t: e - 2 * DAY, n: 'วันศุกร์ประเสริฐ (Good Friday)' },
      { t: e + DAY, n: 'วันจันทร์อีสเตอร์ (Easter Monday)' },
      { t: Date.UTC(y, 4, 1), n: 'วันแรงงาน (Labour Day)' },
      { t: Date.UTC(y, 11, 24), n: 'วันคริสต์มาสอีฟ (Christmas Eve)' },
      { t: Date.UTC(y, 11, 25), n: 'วันคริสต์มาส (Christmas Day)' },
      { t: Date.UTC(y, 11, 26), n: 'วันหลังคริสต์มาส (Boxing Day)' },
      { t: Date.UTC(y, 11, 31), n: 'วันสิ้นปี (New Year Eve)' }
    ];
    list.sort(function (a1, b1) { return a1.t - b1.t; });
    hCache[y] = list;
    return list;
  }
  function holidayName(y, mo, d) {
    var t = Date.UTC(y, mo - 1, d);
    var l = holidaysOf(y);
    for (var i = 0; l.length > i; i++) { if (l[i].t === t) { return l[i].n; } }
    return '';
  }
  /* Market status */
  function statusAt(ms) {
    var b = parts(ms, BERLIN);
    var wd = new Date(Date.UTC(b.y, b.mo - 1, b.d)).getUTCDay();
    var hol = holidayName(b.y, b.mo, b.d);
    var mins = b.h * 60 + b.mi + b.s / 60;
    var r = { b: b, sess: null, trading: false, closedWhy: '' };
    if (wd === 0 || wd === 6) { r.closedWhy = 'วันหยุดสุดสัปดาห์'; return r; }
    if (hol) { r.closedWhy = 'วันหยุดตลาด: ' + hol; return r; }
    r.trading = true;
    for (var i = 0; SESSIONS.length > i; i++) {
      if (mins >= SESSIONS[i].s && SESSIONS[i].e > mins) { r.sess = SESSIONS[i]; }
    }
    return r;
  }
  function isTradingDay(dp) {
    return dp.wd !== 0 && dp.wd !== 6 && !holidayName(dp.y, dp.mo, dp.d);
  }
  function nextOpen(ms) {
    var b = parts(ms, BERLIN);
    var base = Date.UTC(b.y, b.mo - 1, b.d);
    for (var i = 0; 15 > i; i++) {
      var dp = dateParts(base + i * DAY);
      if (isTradingDay(dp)) {
        var t = berlinAt(dp.y, dp.mo, dp.d, 540);
        if (t > ms) { return { t: t }; }
      }
    }
    return { t: ms };
  }
  function upcomingEvents(ms) {
    var out = [];
    var b = parts(ms, BERLIN);
    var base = Date.UTC(b.y, b.mo - 1, b.d);
    for (var i = 0; 8 > i; i++) {
      var dp = dateParts(base + i * DAY);
      if (isTradingDay(dp)) {
        out.push({ k: 'open', t: berlinAt(dp.y, dp.mo, dp.d, 540) });
        out.push({ k: 'close', t: berlinAt(dp.y, dp.mo, dp.d, 1050) });
      }
    }
    return out;
  }
  function selRef() {
    var m = /^(\d{4})-(\d{2})-(\d{2})$/.exec($('xt-date').value || '');
    if (m) { return { y: +m[1], mo: +m[2], d: +m[3] }; }
    var b = parts(Date.now(), BERLIN);
    return { y: b.y, mo: b.mo, d: b.d };
  }
  /* Renderers */
  function renderSessions() {
    var ref = selRef();
    var tz = $('xt-tz').value;
    var h12 = $('xt-h12').checked;
    var body = $('xt-sess');
    clear(body);
    sessRows = [];
    var refNum = Date.UTC(ref.y, ref.mo - 1, ref.d) / DAY;
    for (var i = 0; SESSIONS.length > i; i++) {
      var s = SESSIONS[i];
      var a = berlinAt(ref.y, ref.mo, ref.d, s.s);
      var z = berlinAt(ref.y, ref.mo, ref.d, s.e);
      var tr = document.createElement('tr');
      td(tr, s.name);
      td(tr, p2(Math.floor(s.s / 60)) + ':' + p2(s.s % 60) + ' - ' + p2(Math.floor(s.e / 60)) + ':' + p2(s.e % 60));
      td(tr, rangeText(a, z, tz, h12, refNum));
      td(tr, s.desc, 'xt-desc');
      body.appendChild(tr);
      sessRows.push({ id: s.id, tr: tr });
    }
    var wd = new Date(Date.UTC(ref.y, ref.mo - 1, ref.d)).getUTCDay();
    var hol = holidayName(ref.y, ref.mo, ref.d);
    var note = '';
    if (wd === 0 || wd === 6) { note = 'วันที่เลือกเป็นวันหยุดสุดสัปดาห์ ตลาดปิดทำการ (ตารางแสดงเวลามาตรฐานเพื่อใช้อ้างอิง)'; }
    else if (hol) { note = 'วันที่เลือกเป็นวันหยุดตลาด: ' + hol + ' (ตารางแสดงเวลามาตรฐานเพื่อใช้อ้างอิง)'; }
    $('xt-daynote').textContent = note;
  }
  function renderOverlap() {
    var ref = selRef();
    var tz = $('xt-tz').value;
    var h12 = $('xt-h12').checked;
    var body = $('xt-overlap');
    clear(body);
    var refNum = Date.UTC(ref.y, ref.mo - 1, ref.d) / DAY;
    var xo = berlinAt(ref.y, ref.mo, ref.d, 540);
    var xc = berlinAt(ref.y, ref.mo, ref.d, 1050);
    for (var i = 0; EXCH.length > i; i++) {
      var ex = EXCH[i];
      var best = null;
      var own = null;
      for (var k = -1; 1 >= k; k++) {
        var dp = dateParts(Date.UTC(ref.y, ref.mo - 1, ref.d) + k * DAY);
        var o = zonedToUtc(dp.y, dp.mo, dp.d, ex.o[0], ex.o[1], ex.tz);
        var c = zonedToUtc(dp.y, dp.mo, dp.d, ex.c[0], ex.c[1], ex.tz);
        if (k === 0) { own = { o: o, c: c }; }
        var s = o > xo ? o : xo;
        var e = c > xc ? xc : c;
        if (e > s) { best = { s: s, e: e }; }
      }
      var tr = document.createElement('tr');
      td(tr, ex.n);
      td(tr, rangeText(own.o, own.c, tz, h12, refNum));
      if (best) {
        var mins = Math.round((best.e - best.s) / 60000);
        td(tr, rangeText(best.s, best.e, tz, h12, refNum) + ' (' + Math.floor(mins / 60) + ' ชม. ' + (mins % 60) + ' นาที)');
      } else {
        td(tr, 'ไม่มีช่วงที่ทับซ้อน');
      }
      body.appendChild(tr);
    }
  }
  function renderHolidays() {
    var y = +$('xt-year').value;
    var body = $('xt-hol');
    clear(body);
    var nb = parts(Date.now(), BERLIN);
    var todayT = Date.UTC(nb.y, nb.mo - 1, nb.d);
    var list = holidaysOf(y);
    for (var i = 0; list.length > i; i++) {
      var h = list[i];
      var wd = new Date(h.t).getUTCDay();
      var diff = Math.round((h.t - todayT) / DAY);
      var status = diff === 0 ? 'วันนี้' : (diff > 0 ? 'อีก ' + diff + ' วัน' : 'ผ่านไปแล้ว');
      if (wd === 0 || wd === 6) { status += ' (ตรงกับสุดสัปดาห์)'; }
      var tr = document.createElement('tr');
      td(tr, thDate(h.t, { timeZone: 'UTC', weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' }));
      td(tr, h.n);
      td(tr, status);
      body.appendChild(tr);
    }
  }
  function lastSunday(y, m0) {
    var last = new Date(Date.UTC(y, m0 + 1, 0));
    return last.getUTCDate() - last.getUTCDay();
  }
  function renderDst() {
    var now = Date.now();
    var tz = $('xt-tz').value;
    var box = $('xt-dst');
    clear(box);
    var offB = offsetMs(now, BERLIN);
    addLine(box, 'ตอนนี้เยอรมนีใช้ ' + (offB === 7200000 ? 'CEST (UTC+2 เวลาออมแสง)' : 'CET (UTC+1 เวลามาตรฐาน)'));
    var nxt = null;
    var y0 = parts(now, BERLIN).y;
    for (var y = y0; y0 + 1 >= y; y++) {
      var evs = [
        { t: Date.UTC(y, 2, lastSunday(y, 2), 1), fwd: true },
        { t: Date.UTC(y, 9, lastSunday(y, 9), 1), fwd: false }
      ];
      for (var i = 0; 2 > i; i++) { if (evs[i].t > now && !nxt) { nxt = evs[i]; } }
    }
    if (nxt) {
      var days = Math.ceil((nxt.t - now) / DAY);
      addLine(box, 'เปลี่ยนเวลาครั้งถัดไป: ' + thDate(nxt.t, { timeZone: BERLIN, weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' }) +
        (nxt.fwd ? ' (เดินนาฬิกาเร็วขึ้น 1 ชม. เป็น CEST)' : ' (ถอยนาฬิกากลับ 1 ชม. เป็น CET)') + ' อีกประมาณ ' + days + ' วัน');
      var before = (offB - offsetMs(now, tz)) / 3600000;
      var after = (offsetMs(nxt.t + 3600000, BERLIN) - offsetMs(nxt.t + 3600000, tz)) / 3600000;
      addLine(box, 'เวลาเยอรมนีเทียบกับเขตเวลาของคุณ: ตอนนี้ ' + fmtH(before) + ' ชม. และหลังเปลี่ยนเวลา ' + fmtH(after) + ' ชม.');
    }
    var gapNy = (offB - offsetMs(now, NY)) / 3600000;
    addLine(box, 'เวลาเยอรมนีเทียบกับนิวยอร์กตอนนี้: ' + fmtH(gapNy) + ' ชม. (ปกติ +6 ชม. แต่เหลือ +5 ชม. ในช่วงสั้น ๆ ที่สหรัฐฯ กับยุโรปเปลี่ยนเวลาไม่พร้อมกัน)');
  }
  /* ICS */
  function icsDate(t) {
    var d = new Date(t);
    return d.getUTCFullYear() + p2(d.getUTCMonth() + 1) + p2(d.getUTCDate());
  }
  function downloadIcs() {
    var y = +$('xt-year').value;
    var stamp = new Date().toISOString().replace(/[-:]/g, '').split('.')[0] + 'Z';
    var L = ['BEGIN:VCALENDAR', 'VERSION:2.0', 'PRODID:-//Xetra Holidays//TH', 'CALSCALE:GREGORIAN', 'METHOD:PUBLISH', 'X-WR-CALNAME:Xetra Holidays ' + y];
    var list = holidaysOf(y);
    for (var i = 0; list.length > i; i++) {
      L.push('BEGIN:VEVENT');
      L.push('UID:xetra-' + icsDate(list[i].t) + '@xetra-hours');
      L.push('DTSTAMP:' + stamp);
      L.push('DTSTART;VALUE=DATE:' + icsDate(list[i].t));
      L.push('DTEND;VALUE=DATE:' + icsDate(list[i].t + DAY));
      L.push('SUMMARY:Xetra ปิดทำการ - ' + list[i].n);
      L.push('TRANSP:TRANSPARENT');
      L.push('END:VEVENT');
    }
    L.push('END:VCALENDAR');
    var blob = new Blob([L.join('\r\n')], { type: 'text/calendar;charset=utf-8' });
    var url = URL.createObjectURL(blob);
    var a = document.createElement('a');
    a.href = url;
    a.download = 'xetra-holidays-' + y + '.ics';
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    setTimeout(function () { URL.revokeObjectURL(url); }, 1500);
  }
  /* Copy */
  function copyText(t) {
    var btn = $('xt-copy');
    var done = function () {
      btn.textContent = 'คัดลอกแล้ว';
      setTimeout(function () { btn.textContent = 'คัดลอกสถานะ'; }, 1500);
    };
    var fb = function () {
      var ta = document.createElement('textarea');
      ta.value = t;
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      try { document.execCommand('copy'); done(); } catch (e) {}
      document.body.removeChild(ta);
    };
    if (navigator.clipboard && navigator.clipboard.writeText) { navigator.clipboard.writeText(t).then(done, fb); }
    else { fb(); }
  }
  /* Reminders */
  function fire(msg) {
    var al = $('xt-alert');
    al.textContent = msg;
    al.style.display = 'block';
    try {
      if (window.Notification && Notification.permission === 'granted') { new Notification('Xetra', { body: msg }); }
    } catch (e) {}
  }
  function checkReminders(now) {
    var lead = Number($('xt-rem-lead').value) * 60000;
    var evs = upcomingEvents(now);
    for (var i = 0; evs.length > i; i++) {
      var ev = evs[i];
      var wanted = ev.k === 'open' ? $('xt-rem-open').checked : $('xt-rem-close').checked;
      if (wanted && ev.t > now && lead >= ev.t - now) {
        var key = ev.k + '-' + ev.t + '-' + lead;
        if (!notified[key]) {
          notified[key] = 1;
          fire('Xetra จะ' + (ev.k === 'open' ? 'เปิด' : 'ปิด') + 'ซื้อขายในอีกประมาณ ' + Math.round((ev.t - now) / 60000) + ' นาที');
        }
      }
    }
  }
  function setRem(on) {
    remOn = on;
    store('xt_rem', on ? '1' : '0');
    $('xt-rem-btn').textContent = on ? 'ปิดการแจ้งเตือน' : 'เปิดการแจ้งเตือน';
    var msg = 'การแจ้งเตือนทำงานเฉพาะตอนที่เปิดหน้านี้ค้างไว้ในเบราว์เซอร์';
    if (on) {
      try {
        if (window.Notification && Notification.permission === 'default') { Notification.requestPermission(); }
        if (window.Notification && Notification.permission === 'denied') { msg = 'เบราว์เซอร์ไม่อนุญาตการแจ้งเตือน ระบบจะแสดงข้อความในหน้านี้แทน'; }
      } catch (e) {}
    }
    $('xt-rem-msg').textContent = msg;
  }
  /* Live tick */
  function tick() {
    var now = Date.now();
    var tz = $('xt-tz').value;
    var h12 = $('xt-h12').checked;
    var st = statusAt(now);
    var b = st.b;
    var sess = st.sess ? st.sess.id : '';
    var target, label, cls, badge, why = '';
    if (sess === 'cont') { badge = 'เปิดซื้อขายอยู่'; cls = 'open'; label = 'ปิดการซื้อขายต่อเนื่องในอีก'; target = berlinAt(b.y, b.mo, b.d, 1050); }
    else if (sess === 'oa') { badge = 'ประมูลเปิดตลาด'; cls = 'auction'; label = 'เริ่มซื้อขายต่อเนื่องในอีก'; target = berlinAt(b.y, b.mo, b.d, 540); }
    else if (sess === 'ca') { badge = 'ประมูลปิดตลาด'; cls = 'auction'; label = 'จบการประมูลปิดตลาดในอีก'; target = berlinAt(b.y, b.mo, b.d, 1055); }
    else if (sess === 'pre') { badge = 'ก่อนเปิดตลาด'; cls = 'pre'; label = 'เริ่มซื้อขาย (09:00 เวลาเยอรมนี) ในอีก'; target = berlinAt(b.y, b.mo, b.d, 540); }
    else { badge = 'ปิดทำการ'; cls = 'closed'; label = 'เปิดซื้อขายครั้งถัดไปในอีก'; target = nextOpen(now).t; why = st.closedWhy || 'นอกเวลาทำการ'; }
    var secs = Math.max(0, Math.floor((target - now) / 1000));
    var days = Math.floor(secs / 86400);
    var hh = Math.floor((secs % 86400) / 3600);
    var mm = Math.floor((secs % 3600) / 60);
    var ss = secs % 60;
    var count = (days > 0 ? days + ' วัน ' : '') + p2(hh) + ':' + p2(mm) + ':' + p2(ss);
    var bd = $('xt-badge');
    bd.textContent = badge;
    bd.className = 'xt-badge ' + cls;
    $('xt-label').textContent = label + (why ? ' (' + why + ')' : '');
    $('xt-count').textContent = count;
    var when = thDate(target, { timeZone: tz, weekday: 'short', day: 'numeric', month: 'short', hour: '2-digit', minute: '2-digit', hour12: h12 });
    $('xt-next').textContent = 'ตรงกับเวลาของคุณ: ' + when;
    var offB = offsetMs(now, BERLIN) === 7200000 ? 'CEST' : 'CET';
    var berlinNow = p2(b.h) + ':' + p2(b.mi) + ':' + p2(b.s);
    var up = parts(now, tz);
    var userNow = h12 ? fmtHM(now, tz, true) : p2(up.h) + ':' + p2(up.mi) + ':' + p2(up.s);
    $('xt-sub').textContent = 'เวลาแฟรงก์เฟิร์ต ' + berlinNow + ' (' + offB + ') | เวลาของคุณ ' + userNow + ' (' + utcLabel(now, tz) + ')';
    lastCopy = 'Xetra: ' + badge + ' | ' + label + ' ' + count + ' | ' + when + ' (' + tz + ')';
    var ref = selRef();
    var same = ref.y === b.y && ref.mo === b.mo && ref.d === b.d;
    for (var i = 0; sessRows.length > i; i++) {
      sessRows[i].tr.className = (same && sess === sessRows[i].id) ? 'xt-now' : '';
    }
    tickCount++;
    if (remOn && tickCount % 5 === 0) { checkReminders(now); }
  }
  function refreshAll() {
    renderSessions();
    renderOverlap();
    renderDst();
    tick();
  }
  function init() {
    var now = Date.now();
    var detected = 'UTC';
    try { detected = Intl.DateTimeFormat().resolvedOptions().timeZone || 'UTC'; } catch (e) {}
    var sel = $('xt-tz');
    var known = {};
    var i;
    for (i = 0; ZONES.length > i; i++) { known[ZONES[i][0]] = 1; }
    if (!known[detected]) {
      var od = document.createElement('option');
      od.value = detected;
      od.textContent = 'เขตเวลาของอุปกรณ์ (' + detected + ', ' + utcLabel(now, detected) + ')';
      sel.appendChild(od);
    }
    for (i = 0; ZONES.length > i; i++) {
      var o = document.createElement('option');
      o.value = ZONES[i][0];
      o.textContent = ZONES[i][1] + ' (' + utcLabel(now, ZONES[i][0]) + ')';
      sel.appendChild(o);
    }
    var saved = recall('xt_tz', '');
    var pick = detected;
    for (i = 0; sel.options.length > i; i++) { if (sel.options[i].value === saved) { pick = saved; } }
    sel.value = pick;
    $('xt-h12').checked = recall('xt_h12', '0') === '1';
    var b = parts(now, BERLIN);
    var todayStr = b.y + '-' + p2(b.mo) + '-' + p2(b.d);
    $('xt-date').value = todayStr;
    var ys = $('xt-year');
    for (i = 0; 3 > i; i++) {
      var oy = document.createElement('option');
      oy.value = String(b.y + i);
      oy.textContent = String(b.y + i);
      ys.appendChild(oy);
    }
    $('xt-rem-lead').value = recall('xt_lead', '15');
    $('xt-rem-open').checked = recall('xt_ro', '1') === '1';
    $('xt-rem-close').checked = recall('xt_rc', '1') === '1';
    sel.addEventListener('change', function () { store('xt_tz', sel.value); refreshAll(); });
    $('xt-h12').addEventListener('change', function () { store('xt_h12', $('xt-h12').checked ? '1' : '0'); refreshAll(); });
    $('xt-date').addEventListener('change', function () { renderSessions(); renderOverlap(); tick(); });
    $('xt-today').addEventListener('click', function () { $('xt-date').value = todayStr; renderSessions(); renderOverlap(); tick(); });
    ys.addEventListener('change', renderHolidays);
    $('xt-ics').addEventListener('click', downloadIcs);
    $('xt-copy').addEventListener('click', function () { copyText(lastCopy); });
    $('xt-alert').addEventListener('click', function () { $('xt-alert').style.display = 'none'; });
    $('xt-rem-btn').addEventListener('click', function () { setRem(!remOn); });
    $('xt-rem-lead').addEventListener('change', function () { store('xt_lead', $('xt-rem-lead').value); });
    $('xt-rem-open').addEventListener('change', function () { store('xt_ro', $('xt-rem-open').checked ? '1' : '0'); });
    $('xt-rem-close').addEventListener('change', function () { store('xt_rc', $('xt-rem-close').checked ? '1' : '0'); });
    renderHolidays();
    refreshAll();
    if (recall('xt_rem', '0') === '1') { setRem(true); }
    setInterval(tick, 1000);
    document.addEventListener('visibilitychange', tick);
  }
  try { init(); }
  catch (err) {
    var bd0 = document.getElementById('xt-badge');
    if (bd0) { bd0.textContent = 'ไม่สามารถโหลดเครื่องมือได้ กรุณารีเฟรชหน้า'; }
  }
})();
</script>
</div>

## วิธีใช้งานเครื่องมือ

1. **ดูสถานะตลาดทันที** – ป้ายสีด้านบนบอกว่าตลาดกำลังเปิด ปิด ประมูล หรืออยู่ก่อนเปิดตลาด พร้อมตัวเลขนับถอยหลังไปยังเหตุการณ์ถัดไป เช่น เวลาปิดซื้อขายหรือเวลาเปิดครั้งต่อไป
2. **เลือกเขตเวลาของคุณ** – เครื่องมือตรวจจับเขตเวลาจากอุปกรณ์ให้อัตโนมัติ หากต้องการเปลี่ยน ให้เลือกจากรายการ ระบบจะจำค่าที่เลือกไว้ในเบราว์เซอร์
3. **เลือกวันที่ที่ต้องการดู** – ใช้ช่องวันที่เพื่อดูตารางเวลาของวันอื่น เหมาะกับการวางแผนช่วงที่เวลาออมแสงเปลี่ยน เพราะเวลาไทยที่ตรงกับ 09:00 ของเยอรมนีจะเปลี่ยนไป 1 ชั่วโมง กด "กลับไปวันนี้" เพื่อรีเซ็ต
4. **อ่านตารางช่วงซื้อขาย** – แสดงเวลาของแต่ละช่วง ทั้งเวลาเยอรมนีและเวลาของคุณ แถวที่ไฮไลต์สีเขียวคือช่วงที่กำลังเกิดขึ้นในวันนี้
5. **เทียบกับตลาดอื่น** – ตารางช่วงทับซ้อนบอกว่า Xetra ซื้อขายพร้อมกับนิวยอร์ก ลอนดอน โตเกียว ฮ่องกง สิงคโปร์ ไทย และซิดนีย์ ในช่วงเวลาใดและนานเท่าไร
6. **ดูปฏิทินวันหยุด** – เลือกปี แล้วกด "ดาวน์โหลดไฟล์ .ics" เพื่อนำวันหยุดไปใส่ใน Google Calendar, Apple Calendar หรือ Outlook
7. **ตั้งการแจ้งเตือน** – เลือกว่าจะให้เตือนก่อนเปิดหรือก่อนปิด และล่วงหน้ากี่นาที แล้วกด "เปิดการแจ้งเตือน" (อนุญาตการแจ้งเตือนของเบราว์เซอร์ และเปิดแท็บนี้ค้างไว้)
8. **ตรวจเวลาออมแสง** – ส่วน DST บอกว่าเยอรมนีใช้ CET หรือ CEST อยู่ วันที่เปลี่ยนเวลาครั้งถัดไป และส่วนต่างเวลากับเขตเวลาของคุณก่อนและหลังเปลี่ยน
9. **คัดลอกหรือแชร์สถานะ** – กด "คัดลอกสถานะ" เพื่อส่งข้อความสรุปให้เพื่อนหรือทีม และเปิด "12 ชั่วโมง" หากต้องการเวลาแบบ AM/PM

## คำศัพท์ที่ควรรู้

| คำศัพท์ | ความหมายโดยสังเขป |
| --- | --- |
| Xetra | ระบบซื้อขายหลักทรัพย์อิเล็กทรอนิกส์ของ Deutsche Börse ที่แฟรงก์เฟิร์ต ใช้ซื้อขายหุ้นเยอรมนีและ ETF เป็นหลัก |
| Deutsche Börse | บริษัทผู้ดำเนินการตลาดหลักทรัพย์เยอรมนี เจ้าของ Xetra และ Börse Frankfurt |
| Börse Frankfurt | ตลาดซื้อขายอีกแห่งในแฟรงก์เฟิร์ต เวลาซื้อขายยาวกว่า Xetra (ประมาณ 08:00–22:00 น.) |
| Tradegate | แพลตฟอร์มซื้อขายของเยอรมนีที่เปิดนานกว่า Xetra ผู้ลงทุนรายย่อยนิยมใช้ |
| CET | Central European Time เวลามาตรฐานยุโรปกลาง UTC+1 ใช้ช่วงปลายเดือนตุลาคมถึงปลายเดือนมีนาคม |
| CEST | Central European Summer Time เวลาออมแสงยุโรปกลาง UTC+2 ใช้ช่วงปลายเดือนมีนาคมถึงปลายเดือนตุลาคม |
| DST | Daylight Saving Time การปรับนาฬิกาเดินหน้าในฤดูร้อน ทำให้ส่วนต่างเวลากับประเทศที่ไม่ใช้ DST เปลี่ยนไป 1 ชั่วโมง |
| UTC | เวลาสากลเชิงพิกัด ใช้เป็นฐานอ้างอิงของทุกเขตเวลา ประเทศไทยคือ UTC+7 |
| Pre-trading | ช่วงก่อนเปิดตลาด รับและแก้ไขคำสั่งได้ แต่ยังไม่จับคู่ซื้อขาย |
| Opening Auction | การประมูลเปิดตลาด รวบรวมคำสั่งเพื่อกำหนดราคาเปิดของวัน |
| Continuous Trading | ช่วงซื้อขายต่อเนื่อง คำสั่งซื้อและขายจับคู่กันทันทีเมื่อราคาตรงกัน |
| Intraday Auction | การประมูลที่แทรกระหว่างวัน ใช้กับหลักทรัพย์บางกลุ่ม เวลาขึ้นกับประเภทหลักทรัพย์ |
| Closing Auction | การประมูลปิดตลาด รวบรวมคำสั่งเพื่อกำหนดราคาปิดของวัน |
| Order Book | สมุดคำสั่งซื้อขาย รายการคำสั่งซื้อและขายที่รอจับคู่ |
| DAX | ดัชนีหุ้นบริษัทใหญ่ในเยอรมนีที่ซื้อขายบน Xetra |
| ETF | กองทุนรวมที่ซื้อขายในตลาดหลักทรัพย์เหมือนหุ้น |
| Good Friday | วันศุกร์ประเสริฐ ก่อนวันอีสเตอร์ ตลาด Xetra ปิดทำการ |
| Easter Monday | วันจันทร์หลังอีสเตอร์ ตลาด Xetra ปิดทำการ |
| Early Close | การปิดตลาดก่อนเวลาปกติ ซึ่งอาจประกาศเป็นรายปีโดย Deutsche Börse |
| ช่วงทับซ้อน (Overlap) | ช่วงเวลาที่ตลาดสองแห่งเปิดซื้อขายพร้อมกัน มักมีสภาพคล่องและความผันผวนสูง |
| ไฟล์ .ics | ไฟล์ปฏิทินมาตรฐานที่นำเข้า Google Calendar, Apple Calendar และ Outlook ได้ |

## คำถามที่พบบ่อย

### ตลาดหุ้นเยอรมนีเปิดกี่โมงตามเวลาไทย

Xetra เปิดซื้อขายต่อเนื่อง 09:00–17:30 น. ตามเวลาเยอรมนี ตรงกับ 15:00–23:30 น. ตามเวลาไทยช่วง CET และ 14:00–22:30 น. ช่วง CEST

### ตลาดหุ้นเยอรมนีปิดวันไหนบ้าง

ปิดวันเสาร์–อาทิตย์ และวันหยุดตลาด ได้แก่ วันขึ้นปีใหม่ วันศุกร์ประเสริฐ วันจันทร์อีสเตอร์ วันที่ 1 พฤษภาคม และวันที่ 24, 25, 26 และ 31 ธันวาคม ส่วนวันรวมชาติ 3 ตุลาคม ซื้อขายตามปกติ

### Xetra ต่างจาก Börse Frankfurt อย่างไร

Xetra เป็นระบบซื้อขายอิเล็กทรอนิกส์หลักที่เปิด 09:00–17:30 น. ส่วน Börse Frankfurt เป็นอีกตลาดหนึ่งที่มีเวลาซื้อขายยาวกว่า (ประมาณ 08:00–22:00 น.) เครื่องมือนี้แสดงเวลาของ Xetra

### ทำไมเวลาเปิดตลาดเยอรมนีตามเวลาไทยเปลี่ยนไปในแต่ละช่วงของปี

เยอรมนีใช้เวลาออมแสง (DST) โดยเดินนาฬิกาเร็วขึ้น 1 ชั่วโมงในวันอาทิตย์สุดท้ายของเดือนมีนาคม และถอยกลับในวันอาทิตย์สุดท้ายของเดือนตุลาคม ขณะที่ประเทศไทยไม่เปลี่ยนเวลา ส่วนต่างจึงเปลี่ยนระหว่าง 5 และ 6 ชั่วโมง

### ประมูลปิดตลาด (Closing Auction) คืออะไร

คือช่วงสั้น ๆ หลัง 17:30 น. ที่ระบบรวบรวมคำสั่งซื้อขายทั้งหมดเพื่อกำหนดราคาปิดของวัน ผลลัพธ์คือราคาปิดที่ใช้อ้างอิงของวันนั้น

### ข้อมูลในเครื่องมือนี้แม่นยำแค่ไหน

คำนวณจากตารางเวลามาตรฐานและกฎวันหยุดของ Xetra ใช้ฐานข้อมูลเขตเวลาของเบราว์เซอร์จึงปรับตาม DST ให้อัตโนมัติ อย่างไรก็ตามเครื่องมือไม่ครอบคลุมการปิดฉุกเฉินหรือการเปลี่ยนตารางเวลากะทันหัน ควรตรวจสอบประกาศอย่างเป็นทางการของ Deutsche Börse ก่อนตัดสินใจซื้อขาย ข้อมูลนี้ไม่ใช่คำแนะนำการลงทุน

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[{"@type":"Question","name":"ตลาดหุ้นเยอรมนีเปิดกี่โมงตามเวลาไทย","acceptedAnswer":{"@type":"Answer","text":"Xetra เปิดซื้อขายต่อเนื่อง 09:00-17:30 น. ตามเวลาเยอรมนี ตรงกับ 15:00-23:30 น. ตามเวลาไทยช่วง CET และ 14:00-22:30 น. ช่วง CEST"}},{"@type":"Question","name":"ตลาดหุ้นเยอรมนีปิดวันไหนบ้าง","acceptedAnswer":{"@type":"Answer","text":"ปิดวันเสาร์-อาทิตย์ วันขึ้นปีใหม่ วันศุกร์ประเสริฐ วันจันทร์อีสเตอร์ วันที่ 1 พฤษภาคม และวันที่ 24, 25, 26 และ 31 ธันวาคม ส่วนวันรวมชาติ 3 ตุลาคม ซื้อขายตามปกติ"}},{"@type":"Question","name":"Xetra ต่างจาก Börse Frankfurt อย่างไร","acceptedAnswer":{"@type":"Answer","text":"Xetra เป็นระบบซื้อขายอิเล็กทรอนิกส์หลักที่เปิด 09:00-17:30 น. ส่วน Börse Frankfurt เป็นอีกตลาดหนึ่งที่มีเวลาซื้อขายยาวกว่า ประมาณ 08:00-22:00 น."}},{"@type":"Question","name":"ทำไมเวลาเปิดตลาดเยอรมนีตามเวลาไทยเปลี่ยนไปในแต่ละช่วงของปี","acceptedAnswer":{"@type":"Answer","text":"เยอรมนีใช้เวลาออมแสง (DST) โดยเดินนาฬิกาเร็วขึ้น 1 ชั่วโมงในวันอาทิตย์สุดท้ายของเดือนมีนาคม และถอยกลับในวันอาทิตย์สุดท้ายของเดือนตุลาคม ขณะที่ประเทศไทยไม่เปลี่ยนเวลา"}},{"@type":"Question","name":"ประมูลปิดตลาด (Closing Auction) คืออะไร","acceptedAnswer":{"@type":"Answer","text":"คือช่วงสั้น ๆ หลัง 17:30 น. ที่ระบบรวบรวมคำสั่งซื้อขายทั้งหมดเพื่อกำหนดราคาปิดของวัน"}}]}
</script>