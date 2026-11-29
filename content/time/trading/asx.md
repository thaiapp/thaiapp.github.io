---
title: เวลาเปิดปิดตลาดหุ้นออสเตรเลีย ออนไลน์ ฟรี
h1: เวลาเปิดปิดตลาดหุ้นออสเตรเลีย
description: 'ดูเวลาเปิดปิดตลาดหุ้นออสเตรเลีย (ASX) แบบเรียลไทม์ พร้อมนับถอยหลัง แปลงเป็นเวลาของคุณ ตารางวันหยุด ปฏิทิน และช่วงเวลาซ้อนกับตลาดอื่น ใช้ฟรีบนมือถือได้ทันที'
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-11-29T09:00:00+07:00'
weight: 181
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิดตลาดหุ้นออสเตรเลีย
- เวลาเปิดปิดตลาดหุ้นออสเตรเลีย ออนไลน์
- เวลาและนาฬิกา
- ASX เปิดกี่โมง
- วันหยุด ASX
- เวลา ASX เป็นเวลาไทย
---

ตลาดหลักทรัพย์ออสเตรเลีย (ASX) ซื้อขายวันจันทร์ถึงวันศุกร์ เวลา 10:00–16:00 น. ตามเวลาซิดนีย์ แบบต่อเนื่องไม่มีพักเที่ยง เครื่องมือนี้บอกว่าตอนนี้ตลาดเปิดหรือปิด นับถอยหลังถึงการเปิดหรือปิดครั้งถัดไป และแปลงทุกช่วงเวลาเป็นเขตเวลาของคุณโดยอัตโนมัติ รวมถึงการเปลี่ยนเวลาออมแสงของซิดนีย์

<div id="asx-tool" class="asx-tool">
<div class="asx-card">
<div class="asx-head"><span id="asx-badge" class="asx-badge asx-b-closed">กำลังโหลด...</span><span id="asx-sub" class="asx-sub"></span></div>
<div id="asx-count" class="asx-count">--:--:--</div>
<div id="asx-countlabel" class="asx-muted"></div>
<div class="asx-clocks">
<div class="asx-clock"><small id="asx-syd-label">ซิดนีย์</small><b id="asx-clock-syd">--:--:--</b><span id="asx-date-syd" class="asx-muted"></span></div>
<div class="asx-clock"><small id="asx-user-label">เวลาของคุณ</small><b id="asx-clock-user">--:--:--</b><span id="asx-date-user" class="asx-muted"></span></div>
</div>
<label class="asx-field"><span>เขตเวลาของคุณ</span><select id="asx-tz"></select></label>
<div id="asx-next" class="asx-note"></div>
<div id="asx-hol" class="asx-note"></div>
</div>
<div class="asx-card">
<h3 id="asx-sess-title" class="asx-h">ช่วงซื้อขาย</h3>
<div class="asx-scroll"><table class="asx-table"><thead><tr><th>ช่วง</th><th>เวลาซิดนีย์</th><th id="asx-th-user">เวลาของคุณ</th></tr></thead><tbody id="asx-sess"></tbody></table></div>
</div>
<div class="asx-card">
<h3 class="asx-h">แปลงเวลา ASX</h3>
<div class="asx-row">
<label class="asx-field"><span>ทิศทาง</span><select id="asx-dir"><option value="me">เวลาของฉัน → ซิดนีย์</option><option value="syd">ซิดนีย์ → เวลาของฉัน</option></select></label>
<label class="asx-field"><span>เวลา</span><input id="asx-time" type="time" value="09:00"></label>
</div>
<div id="asx-conv-out" class="asx-note"></div>
</div>
<div class="asx-card">
<h3 class="asx-h">ช่วงเวลาที่ตลาดอื่นเปิดพร้อม ASX</h3>
<div class="asx-scroll"><table class="asx-table"><thead><tr><th>ตลาด</th><th>เวลาซ้อนกัน (เวลาของคุณ)</th><th>รวม</th></tr></thead><tbody id="asx-ovl"></tbody></table></div>
<div class="asx-muted">คำนวณจากเวลาซื้อขายปกติของแต่ละตลาด ไม่รวมวันหยุดของตลาดนั้น ๆ</div>
</div>
<div class="asx-card">
<h3 class="asx-h">เพิ่มลงปฏิทิน</h3>
<button id="asx-dl" type="button" class="asx-btn">ดาวน์โหลดปฏิทิน ASX (.ics) 60 วันทำการ</button>
<div class="asx-muted">ไฟล์มีการแจ้งเตือนล่วงหน้า 15 นาทีก่อนตลาดเปิด และนำเข้าได้ใน Google Calendar, Apple Calendar และ Outlook</div>
</div>
</div>
<style>
.asx-tool{display:grid;gap:14px;margin:18px 0;font-size:15px;line-height:1.5}
.asx-card{border:1px solid rgba(128,128,128,.35);border-radius:12px;padding:14px 16px}
.asx-head{display:flex;flex-wrap:wrap;align-items:center;gap:10px}
.asx-badge{display:inline-block;padding:4px 12px;border-radius:999px;font-weight:700;color:#fff;background:#6b7280}
.asx-b-open{background:#15803d}
.asx-b-pre{background:#b45309}
.asx-b-auc{background:#1d4ed8}
.asx-b-closed{background:#b91c1c}
.asx-sub,.asx-muted{opacity:.75;font-size:13px}
.asx-count{font-size:40px;font-weight:700;font-variant-numeric:tabular-nums;margin:8px 0 0}
.asx-clocks{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:12px 0}
.asx-clock{display:grid;gap:2px;border:1px solid rgba(128,128,128,.25);border-radius:10px;padding:8px 10px}
.asx-clock small{opacity:.75}
.asx-clock b{font-size:22px;font-variant-numeric:tabular-nums}
.asx-field{display:grid;gap:4px;margin:8px 0}
.asx-field span{font-size:13px;opacity:.8}
.asx-field select,.asx-field input{padding:8px 10px;border-radius:8px;border:1px solid rgba(128,128,128,.5);background:transparent;color:inherit;font:inherit;max-width:100%}
.asx-row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.asx-note{margin-top:8px}
.asx-h{margin:0 0 8px;font-size:17px}
.asx-scroll{overflow-x:auto}
.asx-table{width:100%;border-collapse:collapse;font-size:14px}
.asx-table th,.asx-table td{padding:7px 8px;border-bottom:1px solid rgba(128,128,128,.25);text-align:left;vertical-align:top}
.asx-r-open td{font-weight:700}
.asx-btn{padding:10px 16px;border-radius:8px;border:0;background:#1d4ed8;color:#fff;font:inherit;font-weight:700;cursor:pointer}
@media (max-width:520px){.asx-count{font-size:32px}.asx-row{grid-template-columns:1fr}}
</style>
<script>
(function () {
  var SYD = 'Australia/Sydney';
  var HOL = {
    '2026-12-24': ['วันก่อนคริสต์มาส (ปิดเร็ว)', 1],
    '2026-12-25': ['วันคริสต์มาส', 0],
    '2026-12-28': ['วันหยุดชดเชยบ็อกซิ่งเดย์', 0],
    '2026-12-31': ['วันสิ้นปี (ปิดเร็ว)', 1],
    '2027-01-01': ['วันขึ้นปีใหม่', 0],
    '2027-01-26': ['วันออสเตรเลีย', 0],
    '2027-03-26': ['วันศุกร์ประเสริฐ (Good Friday)', 0],
    '2027-03-29': ['วันอีสเตอร์มันเดย์', 0],
    '2027-06-14': ['วันคล้ายวันประสูติพระมหากษัตริย์ (King’s Birthday)', 0],
    '2027-12-24': ['วันก่อนคริสต์มาส (ปิดเร็ว)', 1],
    '2027-12-27': ['วันหยุดชดเชยคริสต์มาส', 0],
    '2027-12-28': ['วันหยุดชดเชยบ็อกซิ่งเดย์', 0],
    '2027-12-31': ['วันสิ้นปี (ปิดเร็ว)', 1]
  };
  var ZONES = [
    ['Asia/Bangkok', 'ไทย · เวียดนาม · จาการ์ตา (UTC+7)'],
    ['Asia/Singapore', 'สิงคโปร์ · มาเลเซีย · ฟิลิปปินส์ (UTC+8)'],
    ['Asia/Makassar', 'อินโดนีเซียตอนกลาง WITA (UTC+8)'],
    ['Asia/Hong_Kong', 'ฮ่องกง (UTC+8)'],
    ['Asia/Tokyo', 'ญี่ปุ่น (UTC+9)'],
    ['Asia/Seoul', 'เกาหลีใต้ (UTC+9)'],
    ['Asia/Jayapura', 'อินโดนีเซียตะวันออก WIT (UTC+9)'],
    ['Asia/Kolkata', 'อินเดีย (UTC+5:30)'],
    ['Asia/Dubai', 'ดูไบ (UTC+4)'],
    ['Europe/London', 'ลอนดอน'],
    ['Europe/Berlin', 'ยุโรปกลาง'],
    ['America/New_York', 'นิวยอร์ก'],
    ['America/Los_Angeles', 'ลอสแอนเจลิส'],
    ['Pacific/Auckland', 'นิวซีแลนด์'],
    ['Australia/Sydney', 'ซิดนีย์'],
    ['UTC', 'UTC']
  ];
  var EX = [
    { n: 'SET ไทย', z: 'Asia/Bangkok', s: [[600, 750], [870, 990]] },
    { n: 'IDX อินโดนีเซีย', z: 'Asia/Jakarta', s: [[540, 720], [810, 949]], f: [[540, 690], [840, 949]] },
    { n: 'SGX สิงคโปร์', z: 'Asia/Singapore', s: [[540, 1020]] },
    { n: 'TSE ญี่ปุ่น', z: 'Asia/Tokyo', s: [[540, 690], [750, 930]] },
    { n: 'NZX นิวซีแลนด์', z: 'Pacific/Auckland', s: [[600, 1005]] }
  ];
  var LBL = {
    open: ['เปิดทำการ', 'open'],
    pre: ['ก่อนเปิดตลาด (Pre-open)', 'pre'],
    pcs: ['รอประมูลราคาปิด (Pre-CSPA)', 'auc'],
    auc: ['กำลังประมูลราคาปิด', 'auc'],
    adj: ['ปิดแล้ว (ช่วง Adjust)', 'closed'],
    none: ['ปิดทำการ', 'closed']
  };
  var WD = { Sun: 0, Mon: 1, Tue: 2, Wed: 3, Thu: 4, Fri: 5, Sat: 6 };
  var tz = 'Asia/Bangkok';
  var lastRender = 0;
  var fmtCache = {};
  function $(id) { return document.getElementById(id); }
  function pad(n) { return (n > 9 ? '' : '0') + n; }
  function ymd(y, m, d) { return y + '-' + pad(m) + '-' + pad(d); }
  function clear(n) { while (n.firstChild) { n.removeChild(n.firstChild); } }
  function addRow(tb, cells, cls) {
    var tr = document.createElement('tr');
    if (cls) { tr.className = cls; }
    cells.forEach(function (c) {
      var td = document.createElement('td');
      td.textContent = c;
      tr.appendChild(td);
    });
    tb.appendChild(tr);
  }
  function valid(z) {
    if (!z) { return false; }
    try { new Intl.DateTimeFormat('en-US', { timeZone: z }); return true; } catch (e) { return false; }
  }
  function fmt(z) {
    if (!fmtCache[z]) {
      fmtCache[z] = new Intl.DateTimeFormat('en-US', { timeZone: z, hourCycle: 'h23', year: 'numeric', month: 'numeric', day: 'numeric', hour: 'numeric', minute: 'numeric', second: 'numeric', weekday: 'short' });
    }
    return fmtCache[z];
  }
  function parts(t, z) {
    var o = {};
    fmt(z).formatToParts(new Date(t)).forEach(function (p) { o[p.type] = p.value; });
    return { y: +o.year, m: +o.month, d: +o.day, h: (+o.hour) % 24, mi: +o.minute, s: +o.second, wd: WD[o.weekday] };
  }
  function offMin(t, z) {
    var p = parts(t, z);
    var base = Math.floor(t / 1000) * 1000;
    return (Date.UTC(p.y, p.m - 1, p.d, p.h, p.mi, p.s) - base) / 60000;
  }
  function toUtc(y, m, d, h, mi, z) {
    var g = Date.UTC(y, m - 1, d, h, mi, 0);
    var o1 = offMin(g, z);
    var o2 = offMin(g - o1 * 60000, z);
    return g - o2 * 60000;
  }
  function hm(t, z) { var p = parts(t, z); return pad(p.h) + ':' + pad(p.mi); }
  function hms(t, z) { var p = parts(t, z); return pad(p.h) + ':' + pad(p.mi) + ':' + pad(p.s); }
  function utcLbl(t, z) {
    var m = offMin(t, z);
    var a = Math.abs(m);
    return 'UTC' + (m >= 0 ? '+' : '-') + Math.floor(a / 60) + (a % 60 ? ':' + pad(a % 60) : '');
  }
  function dateTxt(t, z) {
    try {
      return new Intl.DateTimeFormat('th-TH-u-ca-gregory', { timeZone: z, weekday: 'short', day: 'numeric', month: 'short', year: 'numeric' }).format(new Date(t));
    } catch (e) {
      var p = parts(t, z);
      return ymd(p.y, p.m, p.d);
    }
  }
  function shift(t, z, ref) {
    var p = parts(t, z);
    var n = Math.round((Date.UTC(p.y, p.m - 1, p.d) - Date.UTC(ref.y, ref.m - 1, ref.d)) / 86400000);
    return n === 0 ? '' : ' (' + (n > 0 ? '+' : '') + n + ' วัน)';
  }
  function rng(t0, t1, z, ref) { return hm(t0, z) + shift(t0, z, ref) + ' – ' + hm(t1, z) + shift(t1, z, ref); }
  function dur(ms) {
    var s = Math.max(0, Math.floor(ms / 1000));
    var d = Math.floor(s / 86400);
    var r = s - d * 86400;
    var t = pad(Math.floor(r / 3600)) + ':' + pad(Math.floor((r % 3600) / 60)) + ':' + pad(r % 60);
    return d > 0 ? d + ' วัน ' + t : t;
  }
  function iso(t) { return new Date(t).toISOString().replace(/[-:]/g, '').replace(/\.\d+/, ''); }
  function dayInfo(y, m, d) {
    var dt = new Date(Date.UTC(y, m - 1, d));
    var wd = dt.getUTCDay();
    var k = ymd(dt.getUTCFullYear(), dt.getUTCMonth() + 1, dt.getUTCDate());
    var h = HOL[k];
    var info = { key: k, open: false, early: false, name: '' };
    if (wd === 0) { return info; }
    if (wd === 6) { return info; }
    if (h) {
      info.name = h[0];
      if (h[1] === 1) { info.open = true; info.early = true; }
      return info;
    }
    info.open = true;
    return info;
  }
  function sessionsFor(y, m, d) {
    var info = dayInfo(y, m, d);
    if (!info.open) { return null; }
    var pre = toUtc(y, m, d, 7, 0, SYD);
    var o = toUtc(y, m, d, 10, 0, SYD);
    var c = info.early ? toUtc(y, m, d, 14, 10, SYD) : toUtc(y, m, d, 16, 0, SYD);
    var segs = [
      { t0: pre, t1: o, type: 'pre', label: 'ก่อนเปิดตลาด (Pre-open)' },
      { t0: o, t1: c, type: 'open', label: 'ซื้อขายปกติ (Open)' }
    ];
    if (info.early) {
      segs.push({ t0: c, t1: c + 120000, type: 'auc', label: 'ประมูลราคาปิด (CSPA)' });
    } else {
      segs.push({ t0: c, t1: c + 600000, type: 'pcs', label: 'ก่อนประมูลราคาปิด (Pre-CSPA)' });
      segs.push({ t0: c + 600000, t1: c + 720000, type: 'auc', label: 'ประมูลราคาปิด (CSPA)' });
      segs.push({ t0: c + 720000, t1: toUtc(y, m, d, 17, 0, SYD), type: 'adj', label: 'ช่วงปรับคำสั่ง (Adjust)' });
    }
    return { key: info.key, y: y, m: m, d: d, early: info.early, open: o, close: c, segs: segs };
  }
  function upcoming(now, n, span) {
    var p = parts(now, SYD);
    var out = [];
    var i;
    for (i = 0; span > i; i++) {
      var dt = new Date(Date.UTC(p.y, p.m - 1, p.d + i));
      var s = sessionsFor(dt.getUTCFullYear(), dt.getUTCMonth() + 1, dt.getUTCDate());
      if (s) {
        out.push(s);
        if (out.length === n) { break; }
      }
    }
    return out;
  }
  function status(t) {
    var days = upcoming(t, 3, 30);
    var cur = null;
    var nextOpen = null;
    var i, j;
    for (i = 0; days.length > i; i++) {
      for (j = 0; days[i].segs.length > j; j++) {
        var sg = days[i].segs[j];
        if (t >= sg.t0) {
          if (sg.t1 > t) { cur = { seg: sg, day: days[i] }; }
        }
      }
      if (days[i].open > t) {
        if (!nextOpen) { nextOpen = days[i]; }
      }
    }
    return { cur: cur, nextOpen: nextOpen, days: days };
  }
  function pickDay(now, days) {
    var i;
    for (i = 0; days.length > i; i++) {
      if (days[i].close + 3600000 > now) { return days[i]; }
    }
    return days[0];
  }
  function renderStatus() {
    var now = Date.now();
    var st = status(now);
    var type = st.cur ? st.cur.seg.type : 'none';
    var info = LBL[type];
    var b = $('asx-badge');
    b.textContent = info[0];
    b.className = 'asx-badge asx-b-' + info[1];
    var target = now;
    var label = '';
    if (type === 'open') { target = st.cur.day.close; label = 'เหลือเวลาก่อนสิ้นสุดการซื้อขายปกติ'; }
    else if (type === 'pre') { target = st.cur.day.open; label = 'เหลือเวลาก่อนเปิดการซื้อขายปกติ'; }
    else if (type === 'pcs' || type === 'auc') { target = st.cur.seg.t1; label = 'เหลือเวลาก่อนสิ้นสุดช่วงนี้'; }
    else if (st.nextOpen) { target = st.nextOpen.open; label = 'เหลือเวลาก่อนตลาดเปิดครั้งถัดไป'; }
    $('asx-count').textContent = dur(target - now);
    $('asx-countlabel').textContent = label;
    var sp = parts(now, SYD);
    var di = dayInfo(sp.y, sp.m, sp.d);
    var sub = 'ซื้อขายปกติ 10:00–16:00 น. เวลาซิดนีย์';
    if (type === 'none') {
      if (di.open) { sub = 'ตอนนี้อยู่นอกเวลาทำการของ ASX'; }
      else if (di.name) { sub = 'วันนี้ที่ซิดนีย์เป็นวันหยุด: ' + di.name; }
      else { sub = 'วันนี้ที่ซิดนีย์เป็นวันหยุดสุดสัปดาห์'; }
    } else if (di.early) {
      sub = 'วันนี้ปิดเร็ว 14:10 น. เวลาซิดนีย์';
    }
    $('asx-sub').textContent = sub;
    $('asx-syd-label').textContent = 'ซิดนีย์ (' + (offMin(now, SYD) === 660 ? 'AEDT ' : 'AEST ') + utcLbl(now, SYD) + ')';
    $('asx-user-label').textContent = 'เวลาของคุณ (' + utcLbl(now, tz) + ')';
    $('asx-clock-syd').textContent = hms(now, SYD);
    $('asx-clock-user').textContent = hms(now, tz);
    $('asx-date-syd').textContent = dateTxt(now, SYD);
    $('asx-date-user').textContent = dateTxt(now, tz);
    if (st.nextOpen) {
      $('asx-next').textContent = 'ตลาดเปิดครั้งถัดไป: ' + dateTxt(st.nextOpen.open, tz) + ' เวลา ' + hm(st.nextOpen.open, tz) + ' น. (เวลาของคุณ) หรือ ' + hm(st.nextOpen.open, SYD) + ' น. (เวลาซิดนีย์)';
    }
  }
  function renderHol(now) {
    var sp = parts(now, SYD);
    var tk = ymd(sp.y, sp.m, sp.d);
    var keys = Object.keys(HOL).sort();
    var i;
    var el = $('asx-hol');
    for (i = 0; keys.length > i; i++) {
      if (keys[i] >= tk) {
        var h = HOL[keys[i]];
        var p = keys[i].split('-');
        var days = Math.round((Date.UTC(+p[0], +p[1] - 1, +p[2]) - Date.UTC(sp.y, sp.m - 1, sp.d)) / 86400000);
        el.textContent = 'วันหยุด/ปิดเร็วถัดไป: ' + h[0] + ' วันที่ ' + keys[i] + (days > 0 ? ' (อีก ' + days + ' วัน)' : ' (วันนี้)');
        return;
      }
    }
    el.textContent = 'ข้อมูลวันหยุดในเครื่องมือครอบคลุมถึงสิ้นปี 2027 โปรดตรวจสอบปฏิทินล่าสุดของ ASX';
  }
  function renderSessions(now) {
    var d = pickDay(now, upcoming(now, 3, 30));
    var tb = $('asx-sess');
    clear(tb);
    var sp = parts(now, SYD);
    var isToday = d.key === ymd(sp.y, sp.m, sp.d);
    $('asx-sess-title').textContent = (isToday ? 'ช่วงซื้อขายวันนี้' : 'ช่วงซื้อขายวันทำการถัดไป') + ' (ซิดนีย์ ' + dateTxt(d.open, SYD) + ')' + (d.early ? ' · ปิดเร็ว' : '');
    $('asx-th-user').textContent = 'เวลาของคุณ (' + utcLbl(d.open, tz) + ')';
    d.segs.forEach(function (s) {
      addRow(tb, [s.label, rng(s.t0, s.t1, SYD, d), rng(s.t0, s.t1, tz, d)], 'asx-r-' + s.type);
    });
  }
  function renderOverlap(now) {
    var d = pickDay(now, upcoming(now, 3, 30));
    var tb = $('asx-ovl');
    clear(tb);
    var mid = Math.floor((d.open + d.close) / 2);
    EX.forEach(function (ex) {
      var lp = parts(mid, ex.z);
      var list = [];
      var total = 0;
      if (lp.wd !== 0) {
        if (lp.wd !== 6) {
          var segs = ex.s;
          if (lp.wd === 5) { if (ex.f) { segs = ex.f; } }
          segs.forEach(function (sg) {
            var t0 = toUtc(lp.y, lp.m, lp.d, Math.floor(sg[0] / 60), sg[0] % 60, ex.z);
            var t1 = toUtc(lp.y, lp.m, lp.d, Math.floor(sg[1] / 60), sg[1] % 60, ex.z);
            var lo = Math.max(t0, d.open);
            var hi = Math.min(t1, d.close);
            if (hi > lo) {
              list.push(rng(lo, hi, tz, d));
              total += (hi - lo) / 60000;
            }
          });
        }
      }
      var th = Math.floor(total / 60);
      var tm = Math.round(total % 60);
      addRow(tb, [ex.n, list.length ? list.join(', ') : 'ไม่ซ้อนกัน', total > 0 ? th + ' ชม. ' + tm + ' นาที' : '-']);
    });
  }
  function renderConv() {
    var out = $('asx-conv-out');
    var v = $('asx-time').value;
    if (!v) { out.textContent = 'กรุณาเลือกเวลา'; return; }
    var hh = +v.split(':')[0];
    var mm = +v.split(':')[1];
    var dir = $('asx-dir').value;
    var src = dir === 'me' ? tz : SYD;
    var dst = dir === 'me' ? SYD : tz;
    var p = parts(Date.now(), src);
    var t = toUtc(p.y, p.m, p.d, hh, mm, src);
    var srcName = dir === 'me' ? 'เวลาของคุณ' : 'เวลาซิดนีย์';
    var dstName = dir === 'me' ? 'เวลาซิดนีย์' : 'เวลาของคุณ';
    var ty = status(t).cur;
    var st = LBL[ty ? ty.seg.type : 'none'][0];
    out.textContent = hm(t, src) + ' น. ' + srcName + ' (' + dateTxt(t, src) + ') = ' + hm(t, dst) + ' น. ' + dstName + ' (' + dateTxt(t, dst) + ') · สถานะ ASX ณ เวลานั้น: ' + st;
  }
  function renderAll() {
    var now = Date.now();
    renderStatus();
    renderHol(now);
    renderSessions(now);
    renderOverlap(now);
    renderConv();
    lastRender = now;
  }
  function download() {
    var now = Date.now();
    var stamp = iso(now);
    var L = ['BEGIN:VCALENDAR', 'VERSION:2.0', 'PRODID:-//ASX Trading Hours//TH', 'CALSCALE:GREGORIAN', 'METHOD:PUBLISH', 'X-WR-CALNAME:ASX เวลาซื้อขาย'];
    upcoming(now, 60, 120).forEach(function (d) {
      L.push('BEGIN:VEVENT', 'UID:asx-' + d.key + '@asx-trading-hours', 'DTSTAMP:' + stamp, 'DTSTART:' + iso(d.open), 'DTEND:' + iso(d.close), 'SUMMARY:ASX ซื้อขายปกติ' + (d.early ? ' (ปิดเร็ว 14:10)' : ''), 'BEGIN:VALARM', 'TRIGGER:-PT15M', 'ACTION:DISPLAY', 'DESCRIPTION:ASX จะเปิดซื้อขายใน 15 นาที', 'END:VALARM', 'END:VEVENT');
    });
    L.push('END:VCALENDAR');
    var blob = new Blob([L.join('\r\n')], { type: 'text/calendar;charset=utf-8' });
    var url = URL.createObjectURL(blob);
    var a = document.createElement('a');
    a.href = url;
    a.download = 'asx-trading-hours.ics';
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    setTimeout(function () { URL.revokeObjectURL(url); }, 2000);
  }
  function init() {
    var dev = '';
    var saved = '';
    try { dev = Intl.DateTimeFormat().resolvedOptions().timeZone || ''; } catch (e) { dev = ''; }
    try { saved = window.localStorage.getItem('asx_tz') || ''; } catch (e) { saved = ''; }
    tz = valid(saved) ? saved : (valid(dev) ? dev : 'Asia/Bangkok');
    var sel = $('asx-tz');
    var found = false;
    ZONES.forEach(function (z) {
      if (valid(z[0])) {
        var o = document.createElement('option');
        o.value = z[0];
        o.textContent = z[1];
        sel.appendChild(o);
        if (z[0] === tz) { found = true; }
      }
    });
    if (!found) {
      var extra = document.createElement('option');
      extra.value = tz;
      extra.textContent = 'เขตเวลาของอุปกรณ์ (' + tz + ')';
      sel.insertBefore(extra, sel.firstChild);
    }
    sel.value = tz;
    sel.addEventListener('change', function () {
      tz = sel.value;
      try { window.localStorage.setItem('asx_tz', tz); } catch (e) { tz = sel.value; }
      renderAll();
    });
    $('asx-dir').addEventListener('change', renderConv);
    $('asx-time').addEventListener('input', renderConv);
    $('asx-dl').addEventListener('click', download);
    renderAll();
    setInterval(function () {
      renderStatus();
      if (Date.now() - lastRender > 30000) { renderAll(); }
    }, 1000);
  }
  try {
    if ($('asx-tool')) { init(); }
  } catch (err) {
    var bd = $('asx-badge');
    if (bd) { bd.textContent = 'โหลดเครื่องมือไม่สำเร็จ กรุณารีเฟรชหน้า'; }
  }
})();
</script>

## วิธีใช้งานเครื่องมือเวลาเปิดปิดตลาดหุ้นออสเตรเลีย

1. **เปิดหน้านี้ แล้วดูป้ายสถานะ** เครื่องมือตรวจจับเขตเวลาของอุปกรณ์ให้อัตโนมัติ ป้ายสีเขียวคือตลาดเปิด สีเหลืองคือก่อนเปิด สีน้ำเงินคือช่วงประมูลราคาปิด และสีแดงคือปิดทำการ
2. **อ่านตัวนับถอยหลัง** ตัวเลขใต้ป้ายสถานะคือเวลาที่เหลือก่อนตลาดเปิดหรือปิดครั้งถัดไป และมีวันที่ เวลาของครั้งถัดไปแสดงทั้งเวลาของคุณและเวลาซิดนีย์
3. **เปลี่ยนเขตเวลา** เลือกที่ช่อง "เขตเวลาของคุณ" หากต้องการดูเป็นเวลาของประเทศอื่น เครื่องมือจะจำค่าที่เลือกไว้ในเบราว์เซอร์
4. **ดูตารางช่วงซื้อขายของวัน** ตารางแสดงทุกช่วงตั้งแต่ก่อนเปิดจนถึงช่วงปรับคำสั่ง เทียบเวลาซิดนีย์กับเวลาของคุณ หากข้ามวันจะมีเครื่องหมาย (+1 วัน) หรือ (-1 วัน) กำกับ
5. **แปลงเวลาเฉพาะจุด** เลือกทิศทาง (เวลาของฉัน → ซิดนีย์ หรือกลับกัน) แล้วใส่เวลาที่ต้องการ ระบบจะบอกเวลาที่เทียบกันและสถานะของ ASX ณ เวลานั้น
6. **ตรวจช่วงเวลาที่ซ้อนกับตลาดอื่น** ตารางล่างแสดงช่วงที่ SET, IDX, SGX, TSE และ NZX เปิดพร้อม ASX เหมาะกับคนที่เทรดหลายตลาด
7. **เพิ่มลงปฏิทิน** กดปุ่มดาวน์โหลด .ics แล้วเปิดไฟล์เพื่อนำเข้า Google Calendar, Apple Calendar หรือ Outlook ไฟล์มีการแจ้งเตือนก่อนเปิดตลาด 15 นาที
8. **เช็กวันหยุดล่วงหน้า** ดูบรรทัด "วันหยุด/ปิดเร็วถัดไป" ในการ์ดแรก หรืออ่านตารางวันหยุดด้านล่าง

เครื่องมือนี้ทำงานในเบราว์เซอร์ของคุณทั้งหมด ไม่เก็บข้อมูลส่วนตัว และต้องเปิดใช้ JavaScript

## ตารางช่วงซื้อขายของ ASX (เวลาซิดนีย์)

| ช่วง | เวลาซิดนีย์ | อธิบายสั้น ๆ |
| --- | --- | --- |
| Pre-open | 07:00–10:00 | รับคำสั่งซื้อขายล่วงหน้า ยังไม่จับคู่ |
| Opening Auction | ราว 10:00–10:10 | ประมูลหาราคาเปิด ทยอยเปิดตามรหัสหลักทรัพย์ |
| Open (ซื้อขายปกติ) | 10:00–16:00 | จับคู่คำสั่งต่อเนื่องตลอดช่วง |
| Pre-CSPA | 16:00–16:10 | ช่วงรับคำสั่งก่อนประมูลปิด |
| CSPA | 16:10–ราว 16:12 | ประมูลหาราคาปิดของวัน |
| Adjust | ราว 16:12–17:00 | ปรับหรือยกเลิกคำสั่งสำหรับวันถัดไป |

## ASX ตรงกับกี่โมงในเขตเวลาของคุณ

ซิดนีย์ใช้เวลาออมแสง (AEDT, UTC+11) ตั้งแต่วันอาทิตย์แรกของเดือนตุลาคมถึงวันอาทิตย์แรกของเดือนเมษายน และใช้เวลามาตรฐาน (AEST, UTC+10) ช่วงที่เหลือ ในปี 2026–2027 วันที่เปลี่ยนคือ 4 ต.ค. 2026, 4 เม.ย. 2027 และ 3 ต.ค. 2027

| เขตเวลา | ช่วงซื้อขายปกติเมื่อซิดนีย์ใช้ AEDT (ต.ค.–เม.ย.) | ช่วงซื้อขายปกติเมื่อซิดนีย์ใช้ AEST (เม.ย.–ต.ค.) |
| --- | --- | --- |
| ไทย · เวียดนาม · จาการ์ตา (UTC+7) | 06:00–12:00 | 07:00–13:00 |
| สิงคโปร์ · มาเลเซีย · อินโดนีเซียตอนกลาง (UTC+8) | 07:00–13:00 | 08:00–14:00 |
| ญี่ปุ่น · เกาหลีใต้ (UTC+9) | 08:00–14:00 | 09:00–15:00 |
| อินเดีย (UTC+5:30) | 04:30–10:30 | 05:30–11:30 |

## วันหยุดและวันปิดเร็วของ ASX (2026–2027)

| วันที่ | วัน | เหตุการณ์ | สถานะ |
| --- | --- | --- | --- |
| 24 ธ.ค. 2026 | พฤหัสบดี | วันก่อนคริสต์มาส | ปิดเร็ว 14:10 น. |
| 25 ธ.ค. 2026 | ศุกร์ | วันคริสต์มาส | ปิดทำการ |
| 28 ธ.ค. 2026 | จันทร์ | วันหยุดชดเชยบ็อกซิ่งเดย์ | ปิดทำการ |
| 31 ธ.ค. 2026 | พฤหัสบดี | วันสิ้นปี | ปิดเร็ว 14:10 น. |
| 1 ม.ค. 2027 | ศุกร์ | วันขึ้นปีใหม่ | ปิดทำการ |
| 26 ม.ค. 2027 | อังคาร | วันออสเตรเลีย | ปิดทำการ |
| 26 มี.ค. 2027 | ศุกร์ | วันศุกร์ประเสริฐ | ปิดทำการ |
| 29 มี.ค. 2027 | จันทร์ | วันอีสเตอร์มันเดย์ | ปิดทำการ |
| 14 มิ.ย. 2027 | จันทร์ | King’s Birthday | ปิดทำการ |
| 24 ธ.ค. 2027 | ศุกร์ | วันก่อนคริสต์มาส | ปิดเร็ว 14:10 น. |
| 27 ธ.ค. 2027 | จันทร์ | วันหยุดชดเชยคริสต์มาส | ปิดทำการ |
| 28 ธ.ค. 2027 | อังคาร | วันหยุดชดเชยบ็อกซิ่งเดย์ | ปิดทำการ |
| 31 ธ.ค. 2027 | ศุกร์ | วันสิ้นปี | ปิดเร็ว 14:10 น. |

วันหยุดที่ตรงกับเสาร์หรืออาทิตย์จะเลื่อนไปเป็นวันทำการถัดไป วัน ANZAC (25 เม.ย.) ปี 2027 ตรงกับวันอาทิตย์ จึงควรตรวจประกาศล่าสุดของ ASX อีกครั้ง

## อธิบายศัพท์ที่ควรรู้

- **ASX (Australian Securities Exchange)** ตลาดหลักทรัพย์ออสเตรเลีย ตั้งอยู่ที่ซิดนีย์ เป็นตลาดหุ้นหลักของประเทศ
- **AEST** เวลามาตรฐานตะวันออกของออสเตรเลีย เร็วกว่า UTC 10 ชั่วโมง ใช้ช่วงเมษายนถึงตุลาคม
- **AEDT** เวลาออมแสงตะวันออกของออสเตรเลีย เร็วกว่า UTC 11 ชั่วโมง ใช้ช่วงตุลาคมถึงเมษายน
- **DST (Daylight Saving Time)** เวลาออมแสง คือการปรับนาฬิกาให้เร็วขึ้น 1 ชั่วโมงในช่วงฤดูร้อน ซีกโลกใต้เปลี่ยนสวนทางกับซีกโลกเหนือ ทำให้เวลาเปิด ASX ในเขตเวลาของคุณเลื่อนไป 1 ชั่วโมง
- **UTC offset** ส่วนต่างของเขตเวลาเทียบกับเวลาสากล UTC เช่น UTC+7 คือเวลาประเทศไทย
- **Pre-open** ช่วงก่อนตลาดเปิด นักลงทุนส่งหรือแก้ไขคำสั่งได้ แต่ระบบยังไม่จับคู่ซื้อขาย
- **Opening Auction** การประมูลราคาเปิด ระบบหาราคาเดียวที่จับคู่ได้มากที่สุด ASX ทยอยเปิดทีละกลุ่มรหัสหลักทรัพย์ภายในไม่กี่นาทีหลัง 10:00 น.
- **Open / Normal Trading** ช่วงซื้อขายปกติ จับคู่คำสั่งต่อเนื่อง 10:00–16:00 น.
- **Pre-CSPA (Pre-Close Single Price Auction)** ช่วง 10 นาทีหลัง 16:00 น. ก่อนประมูลราคาปิด คำสั่งยังส่งหรือยกเลิกได้
- **CSPA (Closing Single Price Auction)** การประมูลราคาปิด ใช้กำหนดราคาปิดของวัน ใช้เวลาราว 2 นาที และมีการสุ่มเวลาจบเล็กน้อย
- **Adjust** ช่วงหลังประมูลปิด ปรับหรือยกเลิกคำสั่งที่ค้างอยู่ได้ แต่ยังไม่มีการซื้อขาย
- **Early Close (ปิดเร็ว)** วันที่ตลาดหยุดซื้อขายปกติ 14:10 น. ตามเวลาซิดนีย์ ได้แก่วันทำการสุดท้ายก่อนคริสต์มาสและวันทำการสุดท้ายของปี
- **วันหยุดชดเชย (Substitute holiday)** วันหยุดที่ตรงกับวันเสาร์หรืออาทิตย์จะเลื่อนไปเป็นวันทำการถัดไป ตลาดปิดตามวันนั้น
- **เวลาซ้อนกัน (Overlap)** ช่วงที่ตลาดสองแห่งเปิดซื้อขายพร้อมกัน ช่วยวางแผนเทรดหรือเทียบราคาข้ามตลาด
- **ไฟล์ .ics** ไฟล์ปฏิทินมาตรฐานที่นำเข้าได้ในแอปปฏิทินส่วนใหญ่ ใช้ตั้งการแจ้งเตือนเวลาเปิดตลาด

## คำถามที่พบบ่อย

**ตลาดหุ้นออสเตรเลียเปิดกี่โมงตามเวลาไทย**

ช่วงที่ซิดนีย์ใช้เวลาออมแสง (ต.ค.–เม.ย.) ASX เปิด 06:00–12:00 น. เวลาไทย และช่วงเวลามาตรฐาน (เม.ย.–ต.ค.) เปิด 07:00–13:00 น. เวลาไทย

**ASX มีพักเที่ยงไหม**

ไม่มี ซื้อขายปกติต่อเนื่องตั้งแต่ 10:00 ถึง 16:00 น. เวลาซิดนีย์ วันจันทร์ถึงศุกร์

**ASX ปิดทำการวันไหนบ้าง**

ปิดวันเสาร์ อาทิตย์ และวันหยุดราชการของออสเตรเลีย เช่น ปีใหม่ วันออสเตรเลีย วันศุกร์ประเสริฐ วันอีสเตอร์มันเดย์ King’s Birthday วันคริสต์มาส และบ็อกซิ่งเดย์ ดูรายการได้ในตารางด้านบน

**ทำไมเวลาเปิด ASX ในเขตเวลาของฉันเปลี่ยนไป 1 ชั่วโมง**

เพราะซิดนีย์เปลี่ยนเวลาออมแสงในเดือนตุลาคมและเมษายน ขณะที่หลายประเทศในเอเชียไม่เปลี่ยนนาฬิกา เวลาเปิดในเขตเวลาของคุณจึงเลื่อนไป 1 ชั่วโมง

**ข้อมูลในหน้านี้เชื่อถือได้แค่ไหน**

เวลาซื้อขายและวันหยุดอ้างอิงปฏิทินที่ ASX เผยแพร่ แต่ตลาดอาจประกาศปิดหรือเปลี่ยนเวลาเพิ่มเติมได้ โปรดตรวจสอบกับ ASX หรือโบรกเกอร์ของคุณก่อนตัดสินใจซื้อขาย เครื่องมือนี้ไม่ใช่คำแนะนำการลงทุน

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[
{"@type":"Question","name":"ตลาดหุ้นออสเตรเลียเปิดกี่โมงตามเวลาไทย","acceptedAnswer":{"@type":"Answer","text":"ช่วงที่ซิดนีย์ใช้เวลาออมแสง (ต.ค.–เม.ย.) ASX เปิด 06:00–12:00 น. เวลาไทย และช่วงเวลามาตรฐาน (เม.ย.–ต.ค.) เปิด 07:00–13:00 น. เวลาไทย"}},
{"@type":"Question","name":"ASX มีพักเที่ยงไหม","acceptedAnswer":{"@type":"Answer","text":"ไม่มี ซื้อขายปกติต่อเนื่องตั้งแต่ 10:00 ถึง 16:00 น. เวลาซิดนีย์ วันจันทร์ถึงศุกร์"}},
{"@type":"Question","name":"ASX ปิดทำการวันไหนบ้าง","acceptedAnswer":{"@type":"Answer","text":"ปิดวันเสาร์ อาทิตย์ และวันหยุดราชการของออสเตรเลีย และปิดเร็ว 14:10 น. ในวันทำการสุดท้ายก่อนคริสต์มาสและวันทำการสุดท้ายของปี"}},
{"@type":"Question","name":"ทำไมเวลาเปิด ASX ในเขตเวลาของฉันเปลี่ยนไป 1 ชั่วโมง","acceptedAnswer":{"@type":"Answer","text":"เพราะซิดนีย์เปลี่ยนเวลาออมแสงในเดือนตุลาคมและเมษายน ขณะที่หลายประเทศในเอเชียไม่เปลี่ยนนาฬิกา เวลาเปิดในเขตเวลาของคุณจึงเลื่อนไป 1 ชั่วโมง"}}
]}
</script>