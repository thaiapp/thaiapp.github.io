---
title: เวลาเปิดปิด ตลาดหลักทรัพย์ปราก ออนไลน์ ฟรี
h1: เวลาเปิดปิด ตลาดหลักทรัพย์ปราก
description: 'ดูเวลาเปิดปิด ตลาดหลักทรัพย์ปรากแบบเรียลไทม์ พร้อมนับถอยหลัง แปลงเวลาตามโซนของคุณ ดูวันหยุด 2026-2027 เวลาออมแสง และตั้งเตือนก่อนตลาดเปิด ใช้ฟรีทุกอุปกรณ์'
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-13T09:00:00+07:00'
weight: 215
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิด ตลาดหลักทรัพย์ปราก
- เวลาเปิดปิด ตลาดหลักทรัพย์ปราก ออนไลน์
- ตลาดหุ้นปรากเปิดกี่โมง
- วันหยุด ตลาดหลักทรัพย์ปราก 2026
- Prague Stock Exchange trading hours
- เวลาและนาฬิกา
---

<style>
#pse{--bg:#fff;--card:#f6f7f9;--bd:#e2e5ea;--tx:#1b1f24;--mu:#5f6b7a;--ok:#16a34a;--no:#dc2626;--wa:#d97706;--ac:#2563eb;font-family:inherit;color:var(--tx);max-width:880px;margin:0 auto}
@media (prefers-color-scheme:dark){#pse{--bg:#14171c;--card:#1d2128;--bd:#2d333c;--tx:#e8ebf0;--mu:#9aa5b4;--ok:#34d399;--no:#f87171;--wa:#fbbf24;--ac:#60a5fa}}
#pse *{box-sizing:border-box}
#pse .pse-card{background:var(--card);border:1px solid var(--bd);border-radius:14px;padding:18px;margin:0 0 14px}
#pse .pse-bar-top{display:flex;flex-wrap:wrap;gap:10px;align-items:center}
#pse label{font-size:.9rem;color:var(--mu)}
#pse select,#pse button{font:inherit;padding:8px 10px;border-radius:8px;border:1px solid var(--bd);background:var(--bg);color:var(--tx)}
#pse button{cursor:pointer}
#pse button:hover{border-color:var(--ac)}
#pse .pse-badge{display:inline-flex;align-items:center;gap:8px;font-weight:700;font-size:1.15rem;padding:6px 14px;border-radius:999px;border:2px solid currentColor}
#pse .pse-badge.open{color:var(--ok)}
#pse .pse-badge.closed{color:var(--no)}
#pse .pse-badge.hol{color:var(--wa)}
#pse .pse-badge:before{content:"";width:10px;height:10px;border-radius:50%;background:currentColor}
#pse .pse-why{margin:8px 0 0;color:var(--mu);font-size:.95rem}
#pse .pse-cl{margin:14px 0 2px;color:var(--mu);font-size:.95rem}
#pse .pse-count{font-size:clamp(2.2rem,9vw,3.8rem);font-weight:800;line-height:1.1;font-variant-numeric:tabular-nums}
#pse .pse-prog{height:8px;border-radius:99px;background:var(--bd);overflow:hidden;margin-top:12px}
#pse .pse-prog i{display:block;height:100%;width:0;background:var(--ok);transition:width .6s}
#pse .pse-clocks{display:grid;grid-template-columns:1fr 1fr;gap:12px}
@media (max-width:560px){#pse .pse-clocks{grid-template-columns:1fr}}
#pse .pse-clk{font-size:clamp(1.6rem,6vw,2.4rem);font-weight:700;font-variant-numeric:tabular-nums}
#pse .pse-sm{color:var(--mu);font-size:.9rem}
#pse h3{margin:0 0 10px;font-size:1.05rem}
#pse .pse-scroll{overflow-x:auto}
#pse table{border-collapse:collapse;width:100%;font-size:.95rem}
#pse th,#pse td{border-bottom:1px solid var(--bd);padding:8px 10px;text-align:left;white-space:nowrap}
#pse th{color:var(--mu);font-weight:600}
#pse tr.off td{color:var(--mu)}
#pse tr.now td{font-weight:700}
#pse .pse-msg{font-size:.9rem;color:var(--wa);margin:8px 0 0;min-height:1em}
#pse .pse-note{font-size:.85rem;color:var(--mu);margin:8px 0 0}
</style>

<div id="pse">
<noscript><p>กรุณาเปิดใช้งาน JavaScript เพื่อดูสถานะเปิดปิดแบบเรียลไทม์ ตารางเวลาแบบข้อความอยู่ด้านล่างของหน้านี้</p></noscript>
<div class="pse-card">
<div class="pse-bar-top">
<label for="pse-tz">โซนเวลาของคุณ</label>
<select id="pse-tz"></select>
<label><input type="checkbox" id="pse-h12"> 12 ชั่วโมง (AM/PM)</label>
<label><input type="checkbox" id="pse-notify"> เตือนก่อนเปิด/ปิด 15 นาที</label>
<button type="button" id="pse-ics">ดาวน์โหลดปฏิทิน (.ics)</button>
</div>
<p class="pse-msg" id="pse-msg"></p>
</div>
<div class="pse-card">
<span class="pse-badge closed" id="pse-badge" role="status">กำลังโหลด</span>
<p class="pse-why" id="pse-why"></p>
<p class="pse-cl" id="pse-cl">นับถอยหลัง</p>
<div class="pse-count" id="pse-count">--:--:--</div>
<div class="pse-prog"><i id="pse-prog"></i></div>
<p class="pse-note" id="pse-nexthol"></p>
</div>
<div class="pse-card pse-clocks">
<div><div class="pse-sm">เวลาที่ปราก (Europe/Prague)</div><div class="pse-clk" id="pse-clk-pr">--:--:--</div><div class="pse-sm" id="pse-date-pr"></div></div>
<div><div class="pse-sm" id="pse-tzname">เวลาของคุณ</div><div class="pse-clk" id="pse-clk-me">--:--:--</div><div class="pse-sm" id="pse-date-me"></div></div>
<div class="pse-sm" id="pse-diff" style="grid-column:1/-1"></div>
</div>
<div class="pse-card"><h3 id="pse-sched-h">ตารางเวลาซื้อขาย</h3><div id="pse-sched"></div><p class="pse-note">เวลาจริงของแต่ละตราสารอาจต่างกันเล็กน้อย (เช่น หุ้นบางตัวมีประมูลเปิดก่อน 09:00) โปรดยืนยันกับ pse.cz</p></div>
<div class="pse-card"><h3>7 วันข้างหน้า (เวลาของคุณ)</h3><div id="pse-week"></div></div>
<div class="pse-card"><h3>เวลาออมแสง (DST)</h3><div id="pse-dst"></div></div>
<div class="pse-card"><h3 id="pse-ov-h">ช่วงเวลาทับซ้อนกับตลาดอื่น</h3><div id="pse-overlap"></div><p class="pse-note">คำนวณจากเวลาทำการปกติ ไม่รวมวันหยุดของตลาดอื่น</p></div>
</div>

<script>
(function () {
  'use strict';
  var PR = 'Europe/Prague';
  var WD = ['อา.', 'จ.', 'อ.', 'พ.', 'พฤ.', 'ศ.', 'ส.'];
  var WDF = ['อาทิตย์', 'จันทร์', 'อังคาร', 'พุธ', 'พฤหัสบดี', 'ศุกร์', 'เสาร์'];
  var MO = ['ม.ค.', 'ก.พ.', 'มี.ค.', 'เม.ย.', 'พ.ค.', 'มิ.ย.', 'ก.ค.', 'ส.ค.', 'ก.ย.', 'ต.ค.', 'พ.ย.', 'ธ.ค.'];
  var WK = { Sun: 0, Mon: 1, Tue: 2, Wed: 3, Thu: 4, Fri: 5, Sat: 6 };
  var HOL = [
    ['2026-01-01', 'วันขึ้นปีใหม่'], ['2026-04-03', 'วันศุกร์ประเสริฐ'], ['2026-04-06', 'วันจันทร์อีสเตอร์'],
    ['2026-05-01', 'วันแรงงาน'], ['2026-05-08', 'วันปลดปล่อยประเทศ'], ['2026-07-06', 'วันระลึกยัน ฮุส'],
    ['2026-09-28', 'วันก่อตั้งรัฐเช็ก'], ['2026-10-28', 'วันก่อตั้งสาธารณรัฐเชโกสโลวัก'], ['2026-11-17', 'วันเสรีภาพและประชาธิปไตย'],
    ['2026-12-24', 'วันคริสต์มาสอีฟ'], ['2026-12-25', 'วันคริสต์มาส'], ['2026-12-31', 'วันสิ้นปี'],
    ['2027-01-01', 'วันขึ้นปีใหม่'], ['2027-03-26', 'วันศุกร์ประเสริฐ'], ['2027-03-29', 'วันจันทร์อีสเตอร์'],
    ['2027-07-05', 'วันนักบุญซีริลและเมโทดิอุส'], ['2027-07-06', 'วันระลึกยัน ฮุส'], ['2027-09-28', 'วันก่อตั้งรัฐเช็ก'],
    ['2027-10-28', 'วันก่อตั้งสาธารณรัฐเชโกสโลวัก'], ['2027-11-17', 'วันเสรีภาพและประชาธิปไตย'],
    ['2027-12-24', 'วันคริสต์มาสอีฟ'], ['2027-12-31', 'วันสิ้นปี']
  ];
  var HMAP = {};
  HOL.forEach(function (h) { HMAP[h[0]] = h[1]; });
  var TZS = [
    ['Asia/Bangkok', 'กรุงเทพฯ (UTC+7)'], ['Asia/Jakarta', 'จาการ์ตา / WIB (UTC+7)'], ['Asia/Makassar', 'มากัสซาร์ / WITA (UTC+8)'],
    ['Asia/Jayapura', 'จายาปุระ / WIT (UTC+9)'], ['Asia/Singapore', 'สิงคโปร์ (UTC+8)'], ['Asia/Hong_Kong', 'ฮ่องกง (UTC+8)'],
    ['Asia/Tokyo', 'โตเกียว (UTC+9)'], ['Asia/Kolkata', 'อินเดีย (UTC+5:30)'], ['Asia/Dubai', 'ดูไบ (UTC+4)'],
    ['Europe/London', 'ลอนดอน'], ['America/New_York', 'นิวยอร์ก'], ['America/Los_Angeles', 'ลอสแอนเจลิส'],
    ['Australia/Sydney', 'ซิดนีย์'], ['UTC', 'UTC']
  ];
  var EXS = [
    { n: 'แฟรงก์เฟิร์ต (Xetra)', tz: 'Europe/Berlin', o: [9, 0], c: [17, 30] },
    { n: 'ลอนดอน (LSE)', tz: 'Europe/London', o: [8, 0], c: [16, 30] },
    { n: 'นิวยอร์ก (NYSE)', tz: 'America/New_York', o: [9, 30], c: [16, 0] }
  ];
  var ST = {
    open: ['เปิดทำการ', 'open'], pre: ['ยังไม่เปิด', 'closed'], after: ['ปิดแล้ววันนี้', 'closed'],
    hol: ['ปิด · วันหยุดตลาด', 'hol'], wknd: ['ปิด · สุดสัปดาห์', 'hol']
  };
  var state = { tz: 'auto', h12: false, notify: false };
  try {
    var saved = JSON.parse(window.localStorage.getItem('pseToolPrefs') || '{}');
    if (saved && typeof saved === 'object') {
      if (typeof saved.tz === 'string') { state.tz = saved.tz; }
      state.h12 = saved.h12 === true;
    }
  } catch (e) { /* ignore */ }
  var cache = {};
  var fired = {};
  var lastSig = '';
  function $(id) { return document.getElementById(id); }
  function pad(n) { return (n > 9 ? '' : '0') + n; }
  function key(y, m, d) { return y + '-' + pad(m) + '-' + pad(d); }
  function dtf(tz) {
    if (!cache[tz]) {
      cache[tz] = new Intl.DateTimeFormat('en-US', { timeZone: tz, hourCycle: 'h23', year: 'numeric', month: 'numeric', day: 'numeric', hour: 'numeric', minute: 'numeric', second: 'numeric', weekday: 'short' });
    }
    return cache[tz];
  }
  function validTz(tz) {
    try { dtf(tz); return true; } catch (e) { return false; }
  }
  function userTz() {
    var tz = state.tz;
    if (tz === 'auto') {
      try { tz = Intl.DateTimeFormat().resolvedOptions().timeZone; } catch (e) { tz = 'UTC'; }
    }
    return (tz && validTz(tz)) ? tz : 'UTC';
  }
  function parts(ms, tz) {
    var o = {};
    dtf(tz).formatToParts(new Date(ms)).forEach(function (p) { o[p.type] = p.value; });
    var h = parseInt(o.hour, 10);
    if (h === 24) { h = 0; }
    return { y: +o.year, m: +o.month, d: +o.day, h: h, mi: +o.minute, s: +o.second, dow: WK[o.weekday] };
  }
  function offsetMin(ms, tz) {
    var t = ms - (ms % 1000);
    var p = parts(t, tz);
    return Math.round((Date.UTC(p.y, p.m - 1, p.d, p.h, p.mi, p.s) - t) / 60000);
  }
  function zonedToUtc(y, m, d, h, mi, tz) {
    var g = Date.UTC(y, m - 1, d, h, mi);
    var off = offsetMin(g, tz);
    var t = g - off * 60000;
    var off2 = offsetMin(t, tz);
    if (off2 !== off) { t = g - off2 * 60000; }
    return t;
  }
  function addDays(y, m, d, n) {
    var t = new Date(Date.UTC(y, m - 1, d + n));
    return { y: t.getUTCFullYear(), m: t.getUTCMonth() + 1, d: t.getUTCDate(), dow: t.getUTCDay() };
  }
  function hoursFor(k) {
    return k >= '2027-01-04' ? { c: [17, 0], pl: [17, 30] } : { c: [16, 30], pl: [17, 15] };
  }
  function dayInfo(a) {
    var k = key(a.y, a.m, a.d), hr = hoursFor(k), hol = HMAP[k] || '';
    var wk = a.dow === 0 || a.dow === 6;
    return {
      k: k, a: a, hol: hol, wk: wk, td: !wk && !hol,
      openT: zonedToUtc(a.y, a.m, a.d, 9, 0, PR),
      closeT: zonedToUtc(a.y, a.m, a.d, hr.c[0], hr.c[1], PR),
      plT: zonedToUtc(a.y, a.m, a.d, hr.pl[0], hr.pl[1], PR)
    };
  }
  function compute(now) {
    var p = parts(now, PR);
    var today = dayInfo(addDays(p.y, p.m, p.d, 0));
    var why = '';
    if (today.td) {
      if (now >= today.openT && today.closeT > now) { return { isOpen: true, why: 'open', next: today.closeT, today: today }; }
      if (today.openT > now) { return { isOpen: false, why: 'pre', next: today.openT, today: today }; }
      why = 'after';
    } else {
      why = today.hol ? 'hol' : 'wknd';
    }
    for (var i = 1; 25 > i; i++) {
      var di = dayInfo(addDays(p.y, p.m, p.d, i));
      if (di.td) { return { isOpen: false, why: why, next: di.openT, today: today, nextDay: di }; }
    }
    return { isOpen: false, why: why, next: now, today: today };
  }
  function clock(ms, tz, sec) {
    var p = parts(ms, tz);
    var s = sec ? ':' + pad(p.s) : '';
    if (state.h12) { return (p.h % 12 || 12) + ':' + pad(p.mi) + s + (p.h > 11 ? ' PM' : ' AM'); }
    return pad(p.h) + ':' + pad(p.mi) + s;
  }
  function dateTxt(ms, tz) {
    var p = parts(ms, tz);
    return WDF[p.dow] + ' ' + p.d + ' ' + MO[p.m - 1] + ' ' + p.y;
  }
  function dayDiff(ms, tz) {
    var a = parts(ms, tz), b = parts(ms, PR);
    return Math.round((Date.UTC(a.y, a.m - 1, a.d) - Date.UTC(b.y, b.m - 1, b.d)) / 86400000);
  }
  function inUser(ms, tz) {
    var dd = dayDiff(ms, tz);
    return clock(ms, tz, false) + (dd > 0 ? ' (+' + dd + ' วัน)' : (0 > dd ? ' (' + dd + ' วัน)' : ''));
  }
  function dur(ms) {
    var t = Math.max(0, Math.floor(ms / 1000));
    var d = Math.floor(t / 86400), h = Math.floor((t % 86400) / 3600), m = Math.floor((t % 3600) / 60), s = t % 60;
    return (d > 0 ? d + ' วัน ' : '') + pad(h) + ':' + pad(m) + ':' + pad(s);
  }
  function hm(min) {
    var a = Math.abs(min), h = Math.floor(a / 60), m = a % 60;
    return h + ' ชม.' + (m ? ' ' + m + ' นาที' : '');
  }
  function diffTxt(min) {
    if (min === 0) { return 'เวลาปรากเท่ากับเวลาของคุณ'; }
    return (min > 0 ? 'ปรากเร็วกว่าคุณ ' : 'ปรากช้ากว่าคุณ ') + hm(min);
  }
  function tbl(head, rows) {
    var w = document.createElement('div');
    w.className = 'pse-scroll';
    var t = document.createElement('table');
    var thead = document.createElement('thead');
    var htr = document.createElement('tr');
    head.forEach(function (h) {
      var th = document.createElement('th');
      th.textContent = h;
      htr.appendChild(th);
    });
    thead.appendChild(htr);
    t.appendChild(thead);
    var tb = document.createElement('tbody');
    rows.forEach(function (r) {
      var tr = document.createElement('tr');
      if (r.cls) { tr.className = r.cls; }
      r.cells.forEach(function (c) {
        var td = document.createElement('td');
        td.textContent = c;
        tr.appendChild(td);
      });
      tb.appendChild(tr);
    });
    t.appendChild(tb);
    w.appendChild(t);
    return w;
  }
  function put(id, node) {
    var el = $(id);
    el.textContent = '';
    el.appendChild(node);
  }
  function lastSun(y, m0) {
    var last = new Date(Date.UTC(y, m0 + 1, 0));
    return Date.UTC(y, m0, last.getUTCDate() - last.getUTCDay(), 1, 0, 0);
  }
  function nextDst(now) {
    var y = new Date(now).getUTCFullYear(), list = [], i;
    for (i = 0; 2 > i; i++) {
      list.push({ t: lastSun(y + i, 2), to: 'CEST' });
      list.push({ t: lastSun(y + i, 9), to: 'CET' });
    }
    for (i = 0; list.length > i; i++) {
      if (list[i].t > now) { return list[i]; }
    }
    return null;
  }
  function renderStatic(c, now) {
    var tz = userTz();
    var ref = (c.isOpen || c.why === 'pre') ? c.today : (c.nextDay || c.today);
    var isToday = ref === c.today;
    $('pse-sched-h').textContent = 'ตารางเวลาซื้อขาย · ' + (isToday ? 'วันนี้' : 'วันทำการถัดไป') + ' (' + dateTxt(ref.openT, PR) + ')';
    put('pse-sched', tbl(['ช่วง', 'เวลาที่ปราก', 'เวลาของคุณ'], [
      { cells: ['เปิดตลาด', clock(ref.openT, PR, false), inUser(ref.openT, tz)] },
      { cells: ['ปิดตลาด', clock(ref.closeT, PR, false), inUser(ref.closeT, tz)] },
      { cells: ['ประกาศราคาอย่างเป็นทางการ', clock(ref.plT, PR, false), inUser(ref.plT, tz)] }
    ]));
    var p = parts(now, PR), rows = [], i;
    for (i = 0; 7 > i; i++) {
      var di = dayInfo(addDays(p.y, p.m, p.d, i));
      var label = WD[di.a.dow] + ' ' + di.a.d + ' ' + MO[di.a.m - 1];
      if (di.td) {
        rows.push({ cls: i === 0 ? 'now' : '', cells: [label, 'ซื้อขายปกติ', inUser(di.openT, tz) + ' – ' + inUser(di.closeT, tz)] });
      } else {
        rows.push({ cls: 'off', cells: [label, di.hol ? 'วันหยุด: ' + di.hol : 'สุดสัปดาห์', '—'] });
      }
    }
    put('pse-week', tbl(['วัน', 'สถานะ', 'เวลาซื้อขาย (เวลาของคุณ)'], rows));
    var off = offsetMin(now, PR);
    var dst = nextDst(now), box = document.createElement('div');
    var l1 = document.createElement('p');
    l1.textContent = 'ตอนนี้ปรากใช้ ' + (off === 120 ? 'CEST (UTC+2, เวลาออมแสง)' : 'CET (UTC+1, เวลามาตรฐาน)') + ' · ' + diffTxt(off - offsetMin(now, tz));
    box.appendChild(l1);
    if (dst) {
      var l2 = document.createElement('p');
      var after = dst.t + 3600000;
      l2.textContent = 'การเปลี่ยนครั้งถัดไป: ' + dateTxt(dst.t + 7200000, PR) + ' ปรากเปลี่ยนเป็น ' + dst.to + ' หลังจากนั้น ' + diffTxt(offsetMin(after, PR) - offsetMin(after, tz));
      box.appendChild(l2);
    }
    put('pse-dst', box);
    var ovRows = [{ cells: ['ปราก (PSE)', clock(ref.openT, PR, false) + ' – ' + clock(ref.closeT, PR, false) + ' (ปราก)', 'เวลาอ้างอิง'] }];
    EXS.forEach(function (x) {
      var a = ref.a;
      var s = zonedToUtc(a.y, a.m, a.d, x.o[0], x.o[1], x.tz);
      var e = zonedToUtc(a.y, a.m, a.d, x.c[0], x.c[1], x.tz);
      var os = Math.max(s, ref.openT), oe = Math.min(e, ref.closeT);
      ovRows.push({ cells: [x.n, pad(x.o[0]) + ':' + pad(x.o[1]) + ' – ' + pad(x.c[0]) + ':' + pad(x.c[1]) + ' (ท้องถิ่น)', oe > os ? clock(os, tz, false) + ' – ' + clock(oe, tz, false) + ' (' + Math.round((oe - os) / 60000) + ' นาที)' : 'ไม่ทับซ้อน'] });
    });
    $('pse-ov-h').textContent = 'ช่วงเวลาทับซ้อนกับตลาดอื่น · ' + dateTxt(ref.openT, PR);
    put('pse-overlap', tbl(['ตลาด', 'เวลาทำการ', 'ทับซ้อนกับปราก (เวลาของคุณ)'], ovRows));
    var todayKey = key(p.y, p.m, p.d), nh = null;
    for (i = 0; HOL.length > i; i++) {
      if (HOL[i][0] >= todayKey) { nh = HOL[i]; break; }
    }
    if (nh) {
      var ps = nh[0].split('-');
      var n = Math.round((Date.UTC(+ps[0], +ps[1] - 1, +ps[2]) - Date.UTC(p.y, p.m - 1, p.d)) / 86400000);
      $('pse-nexthol').textContent = 'วันหยุดตลาดถัดไป: ' + nh[1] + ' · ' + (+ps[2]) + ' ' + MO[+ps[1] - 1] + ' ' + ps[0] + (n === 0 ? ' (วันนี้)' : ' (อีก ' + n + ' วัน)');
    } else {
      $('pse-nexthol').textContent = '';
    }
  }
  function notifyCheck(c, now) {
    if (!state.notify || typeof Notification === 'undefined' || Notification.permission !== 'granted') { return; }
    var rem = c.next - now, id = (c.isOpen ? 'c' : 'o') + c.next;
    if (900000 >= rem && rem > 0 && !fired[id]) {
      fired[id] = 1;
      try {
        new Notification('ตลาดหลักทรัพย์ปราก', { body: (c.isOpen ? 'จะปิดตลาดใน ' : 'จะเปิดตลาดใน ') + Math.ceil(rem / 60000) + ' นาที' });
      } catch (e) { /* ignore */ }
    }
  }
  function live() {
    var now = Date.now(), tz = userTz(), c = compute(now);
    var pp = parts(now, PR);
    var sig = key(pp.y, pp.m, pp.d) + c.why + tz + state.h12;
    if (sig !== lastSig) { lastSig = sig; renderStatic(c, now); }
    var s = ST[c.why];
    var b = $('pse-badge');
    b.textContent = s[0];
    b.className = 'pse-badge ' + s[1];
    var why = '';
    if (c.why === 'hol') { why = 'วันนี้เป็นวันหยุดของตลาด: ' + c.today.hol; }
    if (c.why === 'wknd') { why = 'ตลาดหลักทรัพย์ปรากไม่เปิดทำการวันเสาร์และอาทิตย์'; }
    if (c.why === 'pre') { why = 'ตลาดจะเปิดวันนี้เวลา ' + clock(c.today.openT, PR, false) + ' (เวลาปราก)'; }
    if (c.why === 'after') { why = 'ตลาดปิดแล้ว จะเปิดอีกครั้งวันทำการถัดไป'; }
    if (c.why === 'open') { why = 'ปิดตลาดเวลา ' + clock(c.today.closeT, PR, false) + ' (เวลาปราก)'; }
    $('pse-why').textContent = why;
    $('pse-cl').textContent = c.isOpen ? 'ปิดตลาดใน' : 'เปิดตลาดใน';
    $('pse-count').textContent = dur(c.next - now);
    var pr = 0;
    if (c.isOpen) { pr = Math.min(100, Math.max(0, (now - c.today.openT) / (c.today.closeT - c.today.openT) * 100)); }
    $('pse-prog').style.width = pr + '%';
    $('pse-clk-pr').textContent = clock(now, PR, true);
    $('pse-date-pr').textContent = dateTxt(now, PR);
    $('pse-clk-me').textContent = clock(now, tz, true);
    $('pse-date-me').textContent = dateTxt(now, tz);
    $('pse-tzname').textContent = 'เวลาของคุณ (' + tz + ')';
    $('pse-diff').textContent = diffTxt(offsetMin(now, PR) - offsetMin(now, tz));
    notifyCheck(c, now);
  }
  function utcStr(ms) {
    return new Date(ms).toISOString().replace(/[-:]/g, '').replace(/\.\d{3}/, '');
  }
  function makeIcs() {
    var now = Date.now(), p = parts(now, PR), stamp = utcStr(now), i;
    var L = ['BEGIN:VCALENDAR', 'VERSION:2.0', 'PRODID:-//Prague Stock Exchange Hours//TH', 'CALSCALE:GREGORIAN', 'METHOD:PUBLISH', 'X-WR-CALNAME:ตลาดหลักทรัพย์ปราก'];
    for (i = 0; 90 > i; i++) {
      var di = dayInfo(addDays(p.y, p.m, p.d, i));
      if (!di.td || now > di.closeT) { continue; }
      [['เปิดตลาด', di.openT, 'o'], ['ปิดตลาด', di.closeT, 'c']].forEach(function (e) {
        L.push('BEGIN:VEVENT', 'UID:pse-' + di.k + '-' + e[2] + '@pse-hours', 'DTSTAMP:' + stamp, 'DTSTART:' + utcStr(e[1]), 'DTEND:' + utcStr(e[1] + 900000), 'SUMMARY:ตลาดหลักทรัพย์ปราก (PSE) ' + e[0], 'BEGIN:VALARM', 'TRIGGER:-PT15M', 'ACTION:DISPLAY', 'DESCRIPTION:ตลาดหลักทรัพย์ปราก ' + e[0] + ' ใน 15 นาที', 'END:VALARM', 'END:VEVENT');
      });
    }
    L.push('END:VCALENDAR');
    var blob = new Blob([L.join('\r\n')], { type: 'text/calendar;charset=utf-8' });
    var url = URL.createObjectURL(blob);
    var a = document.createElement('a');
    a.href = url;
    a.download = 'prague-stock-exchange-hours.ics';
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    setTimeout(function () { URL.revokeObjectURL(url); }, 2000);
  }
  function save() {
    try { window.localStorage.setItem('pseToolPrefs', JSON.stringify({ tz: state.tz, h12: state.h12 })); } catch (e) { /* ignore */ }
  }
  function init() {
    var sel = $('pse-tz');
    var o0 = document.createElement('option');
    o0.value = 'auto';
    o0.textContent = 'อัตโนมัติ (ตามอุปกรณ์)';
    sel.appendChild(o0);
    TZS.forEach(function (z) {
      var o = document.createElement('option');
      o.value = z[0];
      o.textContent = z[1];
      sel.appendChild(o);
    });
    sel.value = state.tz;
    if (sel.value !== state.tz) { state.tz = 'auto'; sel.value = 'auto'; }
    $('pse-h12').checked = state.h12;
    sel.addEventListener('change', function () { state.tz = sel.value; save(); lastSig = ''; live(); });
    $('pse-h12').addEventListener('change', function (ev) { state.h12 = ev.target.checked; save(); lastSig = ''; live(); });
    $('pse-ics').addEventListener('click', makeIcs);
    $('pse-notify').addEventListener('change', function (ev) {
      var msg = $('pse-msg'), box = ev.target;
      msg.textContent = '';
      if (!box.checked) { state.notify = false; return; }
      if (typeof Notification === 'undefined') {
        box.checked = false;
        msg.textContent = 'เบราว์เซอร์นี้ไม่รองรับการแจ้งเตือน ลองใช้ปุ่มดาวน์โหลดปฏิทินแทน';
        return;
      }
      Notification.requestPermission().then(function (perm) {
        if (perm === 'granted') {
          state.notify = true;
          msg.textContent = 'เปิดการเตือนแล้ว (ใช้ได้ขณะเปิดหน้านี้ค้างไว้)';
        } else {
          box.checked = false;
          state.notify = false;
          msg.textContent = 'ไม่ได้รับอนุญาตให้แจ้งเตือน กรุณาอนุญาตในการตั้งค่าเบราว์เซอร์';
        }
      });
    });
    live();
    setInterval(live, 1000);
  }
  init();
})();
</script>

## วิธีใช้งานเครื่องมือ

1. **ดูสถานะทันที** ป้ายด้านบนบอกว่าตลาดหลักทรัพย์ปราก "เปิดทำการ" หรือ "ปิด" พร้อมเหตุผล เช่น วันหยุดตลาดหรือสุดสัปดาห์
2. **ดูนับถอยหลัง** ตัวเลขใหญ่แสดงเวลาที่เหลือก่อนตลาดปิด (ถ้าเปิดอยู่) หรือก่อนตลาดเปิดครั้งถัดไป และแถบความคืบหน้าแสดงเวลาที่ผ่านไปในวันซื้อขาย
3. **เลือกโซนเวลา** เครื่องมือตรวจจับโซนเวลาของอุปกรณ์ให้อัตโนมัติ หากต้องการเปลี่ยน ให้เลือกจากรายการ (เช่น กรุงเทพฯ, จาการ์ตา/WIB, สิงคโปร์) ตารางทั้งหมดจะแปลงเวลาให้ใหม่ทันที
4. **สลับรูปแบบเวลา** ติ๊ก "12 ชั่วโมง" หากต้องการแสดงแบบ AM/PM
5. **ดูตาราง 7 วัน** ตรวจว่าวันไหนซื้อขายปกติ วันไหนเป็นวันหยุดหรือสุดสัปดาห์ พร้อมเวลาเปิดปิดตามโซนเวลาของคุณ
6. **ตั้งเตือน** ติ๊ก "เตือนก่อนเปิด/ปิด 15 นาที" แล้วอนุญาตการแจ้งเตือนของเบราว์เซอร์ (ต้องเปิดแท็บนี้ค้างไว้) หรือกด "ดาวน์โหลดปฏิทิน (.ics)" เพื่อนำเวลาเปิดปิดของ 90 วันข้างหน้าเข้า Google Calendar, Apple Calendar หรือ Outlook พร้อมเตือนล่วงหน้า 15 นาที
7. **เทียบกับตลาดอื่น** ส่วน "ช่วงเวลาทับซ้อน" แสดงว่าปราก แฟรงก์เฟิร์ต ลอนดอน และนิวยอร์ก เปิดพร้อมกันกี่นาที ในเวลาของคุณ

## เวลาเปิดปิด ตลาดหลักทรัพย์ปราก เทียบเวลาไทย

เวลาไทยและ WIB (อินโดนีเซียตะวันตก) ใช้ UTC+7 ตลอดปี จึงต่างจากปรากเพียงเพราะปรากเปลี่ยนเวลาออมแสง

| ช่วงวันที่ | เวลาปราก | เปิด (ไทย/WIB) | ปิด (ไทย/WIB) |
| --- | --- | --- | --- |
| ถึง 3 ม.ค. 2027 | CET (UTC+1) | 15:00 | 22:30 (ปราก 16:30) |
| 4 ม.ค. – 27 มี.ค. 2027 | CET (UTC+1) | 15:00 | 23:00 (ปราก 17:00) |
| 28 มี.ค. – 30 ต.ค. 2027 | CEST (UTC+2) | 14:00 | 22:00 (ปราก 17:00) |
| ตั้งแต่ 31 ต.ค. 2027 | CET (UTC+1) | 15:00 | 23:00 (ปราก 17:00) |

ตลาดเปิดวันจันทร์ถึงศุกร์ เวลาเปิดคือ 09:00 น. เวลาปราก และตลาดประกาศขยายเวลาให้ปิดช้าลงจาก 16:30 เป็น 17:00 น. ตั้งแต่ 4 มกราคม 2027 ตัวเลขอาจต่างกันเล็กน้อยตามตราสาร ตรวจสอบได้ที่เว็บไซต์ทางการของตลาด (pse.cz)

## วันหยุดตลาดหลักทรัพย์ปราก 2026–2027

| วันที่ | วัน | วันหยุด |
| --- | --- | --- |
| 1 ม.ค. 2026 | พฤหัสบดี | วันขึ้นปีใหม่ |
| 3 เม.ย. 2026 | ศุกร์ | วันศุกร์ประเสริฐ |
| 6 เม.ย. 2026 | จันทร์ | วันจันทร์อีสเตอร์ |
| 1 พ.ค. 2026 | ศุกร์ | วันแรงงาน |
| 8 พ.ค. 2026 | ศุกร์ | วันปลดปล่อยประเทศ |
| 6 ก.ค. 2026 | จันทร์ | วันระลึกยัน ฮุส |
| 28 ก.ย. 2026 | จันทร์ | วันก่อตั้งรัฐเช็ก |
| 28 ต.ค. 2026 | พุธ | วันก่อตั้งสาธารณรัฐเชโกสโลวัก |
| 17 พ.ย. 2026 | อังคาร | วันเสรีภาพและประชาธิปไตย |
| 24 ธ.ค. 2026 | พฤหัสบดี | วันคริสต์มาสอีฟ |
| 25 ธ.ค. 2026 | ศุกร์ | วันคริสต์มาส |
| 31 ธ.ค. 2026 | พฤหัสบดี | วันสิ้นปี |
| 1 ม.ค. 2027 | ศุกร์ | วันขึ้นปีใหม่ |
| 26 มี.ค. 2027 | ศุกร์ | วันศุกร์ประเสริฐ |
| 29 มี.ค. 2027 | จันทร์ | วันจันทร์อีสเตอร์ |
| 5 ก.ค. 2027 | จันทร์ | วันนักบุญซีริลและเมโทดิอุส |
| 6 ก.ค. 2027 | อังคาร | วันระลึกยัน ฮุส |
| 28 ก.ย. 2027 | อังคาร | วันก่อตั้งรัฐเช็ก |
| 28 ต.ค. 2027 | พฤหัสบดี | วันก่อตั้งสาธารณรัฐเชโกสโลวัก |
| 17 พ.ย. 2027 | พุธ | วันเสรีภาพและประชาธิปไตย |
| 24 ธ.ค. 2027 | ศุกร์ | วันคริสต์มาสอีฟ |
| 31 ธ.ค. 2027 | ศุกร์ | วันสิ้นปี |

ข้อมูลอ้างอิงจากปฏิทินซื้อขายของตลาดหลักทรัพย์ปราก (pse.cz) การปิดกะทันหันหรือการปิดก่อนเวลาที่ประกาศภายหลังไม่รวมอยู่ในตาราง

## คำศัพท์ที่ควรรู้

| คำศัพท์ | ความหมายสั้น ๆ |
| --- | --- |
| ตลาดหลักทรัพย์ปราก (PSE / BCPP) | ตลาดหุ้นหลักของสาธารณรัฐเช็ก ชื่อทางการคือ Burza cenných papírů Praha ซื้อขายหุ้น พันธบัตร และตราสารอื่น ๆ |
| XPRA (MIC) | รหัสระบุตลาดมาตรฐานสากลของตลาดหลักทรัพย์ปราก ใช้ในระบบโบรกเกอร์และข้อมูลตลาด |
| CZK | สกุลเงินโครูนาเช็ก ซึ่งเป็นสกุลเงินหลักที่ใช้ซื้อขายในตลาดนี้ |
| CET | เวลายุโรปกลางมาตรฐาน (UTC+1) ใช้ช่วงฤดูหนาว |
| CEST | เวลาออมแสงยุโรปกลาง (UTC+2) ใช้ช่วงฤดูร้อน |
| UTC | เวลาสากลเชิงพิกัด เป็นเวลาอ้างอิงที่ไม่เปลี่ยนตามฤดูกาล |
| เวลาออมแสง (DST) | การปรับนาฬิกาเดินหน้า 1 ชั่วโมงในฤดูร้อน ยุโรปเปลี่ยนวันอาทิตย์สุดท้ายของเดือนมีนาคมและตุลาคม |
| ซื้อขายต่อเนื่อง (Continuous trading) | ช่วงที่คำสั่งซื้อและขายจับคู่กันได้ทันทีที่ราคาตรงกัน |
| ประมูลเปิด (Opening auction) | ช่วงรวบรวมคำสั่งก่อนเปิดตลาด เพื่อหาราคาเปิดเพียงราคาเดียว |
| ประมูลปิด (Closing auction) | ช่วงท้ายวันที่รวบรวมคำสั่งเพื่อหาราคาปิดของวัน |
| ประกาศราคา (Price list) | การเผยแพร่ราคาอย่างเป็นทางการของวันหลังตลาดปิด |
| วันหยุดตลาด | วันธรรมดาที่ตลาดปิดตามปฏิทินทางการ ซึ่งมักตรงกับวันหยุดราชการของเช็ก |
| ช่วงเวลาทับซ้อน (Overlap) | ช่วงที่ตลาดสองแห่งเปิดพร้อมกัน มักมีปริมาณซื้อขายและความผันผวนสูง |
| ปิดก่อนเวลา (Early close) | วันที่ตลาดปิดเร็วกว่าปกติ ซึ่งมักเกิดก่อนวันหยุดสำคัญ |
| T+1 / T+2 | จำนวนวันทำการหลังซื้อขายที่การชำระราคาและส่งมอบหลักทรัพย์เสร็จสมบูรณ์ ตลาดยุโรปมีแผนเปลี่ยนจาก T+2 เป็น T+1 |

## คำถามที่พบบ่อย

**ตลาดหลักทรัพย์ปรากเปิดกี่โมงตามเวลาไทย?**
ตลาดเปิด 09:00 น. เวลาปราก ตรงกับ 15:00 น. เวลาไทยช่วง CET (ฤดูหนาว) และ 14:00 น. ช่วง CEST (ฤดูร้อน) เวลา WIB ของอินโดนีเซียตรงกับเวลาไทย

**ตลาดหลักทรัพย์ปรากปิดกี่โมง?**
ปัจจุบันปิดเวลา 16:30 น. เวลาปราก และตั้งแต่ 4 มกราคม 2027 จะปิดเวลา 17:00 น.

**ตลาดหุ้นปรากเปิดวันเสาร์อาทิตย์หรือไม่?**
ไม่เปิด ตลาดเปิดเฉพาะวันจันทร์ถึงศุกร์ ยกเว้นวันหยุดตลาดตามตารางด้านบน

**เวลาของปรากเปลี่ยนเมื่อไร?**
ปรากเปลี่ยนเวลาในวันอาทิตย์สุดท้ายของเดือนมีนาคมและตุลาคม การเปลี่ยนครั้งถัดไปคือ 28 มีนาคม 2027 (เป็น CEST) และ 31 ตุลาคม 2027 (กลับเป็น CET)

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[{"@type":"Question","name":"ตลาดหลักทรัพย์ปรากเปิดกี่โมงตามเวลาไทย?","acceptedAnswer":{"@type":"Answer","text":"ตลาดเปิด 09:00 น. เวลาปราก ตรงกับ 15:00 น. เวลาไทยช่วง CET (ฤดูหนาว) และ 14:00 น. ช่วง CEST (ฤดูร้อน) เวลา WIB ของอินโดนีเซียตรงกับเวลาไทย"}},{"@type":"Question","name":"ตลาดหลักทรัพย์ปรากปิดกี่โมง?","acceptedAnswer":{"@type":"Answer","text":"ปัจจุบันปิดเวลา 16:30 น. เวลาปราก และตั้งแต่ 4 มกราคม 2027 จะปิดเวลา 17:00 น."}},{"@type":"Question","name":"ตลาดหุ้นปรากเปิดวันเสาร์อาทิตย์หรือไม่?","acceptedAnswer":{"@type":"Answer","text":"ไม่เปิด ตลาดเปิดเฉพาะวันจันทร์ถึงศุกร์ ยกเว้นวันหยุดตลาดตามตารางวันหยุด"}},{"@type":"Question","name":"เวลาของปรากเปลี่ยนเมื่อไร?","acceptedAnswer":{"@type":"Answer","text":"ปรากเปลี่ยนเวลาในวันอาทิตย์สุดท้ายของเดือนมีนาคมและตุลาคม การเปลี่ยนครั้งถัดไปคือ 28 มีนาคม 2027 (เป็น CEST) และ 31 ตุลาคม 2027 (กลับเป็น CET)"}}]}
</script>