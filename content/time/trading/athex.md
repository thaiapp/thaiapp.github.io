---
title: เวลาเปิดปิด ยูโรเน็กซ์ต์เอเธนส์ ออนไลน์ ฟรี
h1: เวลาเปิดปิด ยูโรเน็กซ์ต์เอเธนส์
description: ดูเวลาเปิดปิด ยูโรเน็กซ์ต์เอเธนส์ ตลาดหุ้นกรีซแบบเรียลไทม์ รู้ทันทีว่าเปิดหรือปิด นับถอยหลัง แปลงเป็นเวลาไทย พร้อมปฏิทินวันหยุด ใช้ฟรี ไม่ต้องติดตั้งใดๆ
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-09T08:30:00+07:00'
weight: 203
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิด ยูโรเน็กซ์ต์เอเธนส์
- เวลาเปิดปิด ยูโรเน็กซ์ต์เอเธนส์ ออนไลน์
- เวลาและนาฬิกา
- ตลาดหุ้นกรีซเปิดกี่โมง
- เวลาเปิดปิดตลาดหุ้นกรีซ ตามเวลาไทย
- Euronext Athens
- ATHEX
- วันหยุดตลาดหุ้นกรีซ
---

เครื่องมือนี้บอกว่าตลาดหุ้นกรีซ (ยูโรเน็กซ์ต์เอเธนส์ หรือ Euronext Athens ซึ่งเดิมคือตลาดหลักทรัพย์เอเธนส์ ATHEX) เปิดหรือปิดอยู่ตอนนี้ พร้อมนับถอยหลังถึงช่วงเวลาถัดไป และแปลงเวลาเป็นเวลาไทยหรือเขตเวลาของคุณโดยอัตโนมัติ

<style>
.athx{--athx-bg:#ffffff;--athx-fg:#1f2937;--athx-mute:#6b7280;--athx-line:#e5e7eb;--athx-card:#f9fafb;--athx-open:#15803d;--athx-auc:#b45309;--athx-closed:#b91c1c;--athx-hl:#fef3c7;border:1px solid var(--athx-line);border-radius:14px;padding:16px;margin:16px 0;background:var(--athx-bg);color:var(--athx-fg);font-family:inherit}
@media (prefers-color-scheme: dark){.athx{--athx-bg:#111827;--athx-fg:#f3f4f6;--athx-mute:#9ca3af;--athx-line:#374151;--athx-card:#1f2937;--athx-open:#4ade80;--athx-auc:#fbbf24;--athx-closed:#f87171;--athx-hl:#3f3a1d}}
.athx *{box-sizing:border-box}
.athx-top{display:flex;flex-wrap:wrap;align-items:center;gap:10px;margin-bottom:14px}
.athx-badge{display:inline-block;padding:6px 16px;border-radius:999px;font-weight:700;font-size:1.15rem;color:#fff;background:var(--athx-mute)}
.athx-badge.athx-open{background:#15803d}
.athx-badge.athx-auction{background:#b45309}
.athx-badge.athx-closed{background:#b91c1c}
.athx-note{color:var(--athx-mute);font-size:.95rem}
.athx-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:12px;margin-bottom:14px}
.athx-card{background:var(--athx-card);border:1px solid var(--athx-line);border-radius:12px;padding:12px 14px}
.athx-lbl{font-size:.85rem;color:var(--athx-mute);margin-bottom:4px}
.athx-clock{font-size:clamp(1.9rem,7vw,2.8rem);font-weight:700;font-variant-numeric:tabular-nums;line-height:1.15}
.athx-sub{font-size:.85rem;color:var(--athx-mute);margin-top:4px}
.athx-sub select{max-width:100%;font:inherit;font-size:.85rem;padding:3px 6px;border-radius:6px;border:1px solid var(--athx-line);background:var(--athx-bg);color:var(--athx-fg)}
.athx-next{display:flex;flex-wrap:wrap;align-items:baseline;gap:8px;margin-bottom:14px;font-size:1rem}
.athx-cd{font-size:1.5rem;font-variant-numeric:tabular-nums}
.athx-wrap{overflow-x:auto;margin-bottom:12px}
.athx-table{width:100%;border-collapse:collapse;font-size:.95rem}
.athx-table th,.athx-table td{padding:8px 10px;border-bottom:1px solid var(--athx-line);text-align:left;white-space:nowrap}
.athx-table th{color:var(--athx-mute);font-weight:600}
.athx-table tr.athx-on td{background:var(--athx-hl);font-weight:700}
.athx-table.athx-hide3 .athx-c3{display:none}
.athx-dst{font-size:.92rem;color:var(--athx-mute);margin:0 0 12px}
.athx-hol{font-size:.95rem;margin-bottom:12px}
.athx-hol ul{margin:6px 0 0;padding-left:20px}
.athx-btn{font:inherit;font-size:.95rem;padding:8px 14px;border-radius:8px;border:1px solid var(--athx-line);background:var(--athx-card);color:var(--athx-fg);cursor:pointer}
.athx-btn:hover{border-color:var(--athx-mute)}
</style>

<div class="athx" id="athx">
<div class="athx-top">
<span class="athx-badge" id="athx-badge">กำลังโหลด</span>
<span class="athx-note" id="athx-note"></span>
</div>
<div class="athx-grid">
<div class="athx-card"><div class="athx-lbl">เวลาเอเธนส์ (กรีซ)</div><div class="athx-clock" id="athx-clock-gr">--:--:--</div><div class="athx-sub" id="athx-date-gr"></div></div>
<div class="athx-card"><div class="athx-lbl">เวลาไทย (กรุงเทพฯ)</div><div class="athx-clock" id="athx-clock-th">--:--:--</div><div class="athx-sub">UTC+7</div></div>
<div class="athx-card"><div class="athx-lbl" id="athx-you-lbl">เวลาของคุณ</div><div class="athx-clock" id="athx-clock-you">--:--:--</div><div class="athx-sub"><select id="athx-tz" aria-label="เลือกเขตเวลา"></select></div></div>
</div>
<div class="athx-next"><span id="athx-next-label">กำลังคำนวณ</span><strong class="athx-cd" id="athx-countdown">--:--:--</strong></div>
<div class="athx-wrap"><table class="athx-table" id="athx-table"><thead><tr><th>ช่วงเวลา</th><th>เอเธนส์</th><th>ไทย</th><th class="athx-c3" id="athx-th3">ของคุณ</th></tr></thead><tbody id="athx-tbody"></tbody></table></div>
<p class="athx-dst" id="athx-dst"></p>
<div class="athx-hol"><strong>วันหยุดที่กำลังจะถึง</strong><ul id="athx-hol"></ul></div>
<button type="button" class="athx-btn" id="athx-ics">เพิ่มลงปฏิทิน (.ics)</button>
</div>

<script>
(function () {
  var TZ = 'Europe/Athens';
  var BKK = 'Asia/Bangkok';
  var LAST_HOL_YEAR = 2027;
  var HOL = {
    '2026-01-01': 'วันขึ้นปีใหม่',
    '2026-01-06': 'วันเอพิฟานี (Epiphany)',
    '2026-02-23': 'วันจันทร์สะอาด (Clean Monday)',
    '2026-03-25': 'วันประกาศอิสรภาพของกรีซ',
    '2026-04-03': 'วันศุกร์ประเสริฐ (คาทอลิก)',
    '2026-04-06': 'วันจันทร์อีสเตอร์ (คาทอลิก)',
    '2026-04-10': 'วันศุกร์ประเสริฐ (ออร์โธดอกซ์)',
    '2026-04-13': 'วันจันทร์อีสเตอร์ (ออร์โธดอกซ์)',
    '2026-05-01': 'วันแรงงาน',
    '2026-06-01': 'วันจันทร์วิตซัน (Whit Monday)',
    '2026-10-28': 'วันโอฮี (Ochi Day)',
    '2026-12-24': 'วันคริสต์มาสอีฟ',
    '2026-12-25': 'วันคริสต์มาส',
    '2027-01-01': 'วันขึ้นปีใหม่',
    '2027-01-06': 'วันเอพิฟานี (Epiphany)',
    '2027-03-15': 'วันจันทร์สะอาด (Clean Monday)',
    '2027-03-25': 'วันประกาศอิสรภาพของกรีซ',
    '2027-03-26': 'วันศุกร์ประเสริฐ (คาทอลิก)',
    '2027-03-29': 'วันจันทร์อีสเตอร์ (คาทอลิก)',
    '2027-04-30': 'วันศุกร์ประเสริฐ (ออร์โธดอกซ์)',
    '2027-05-03': 'วันจันทร์อีสเตอร์ (ออร์โธดอกซ์)',
    '2027-06-21': 'วันจันทร์วิตซัน (Whit Monday)',
    '2027-10-28': 'วันโอฮี (Ochi Day)',
    '2027-12-24': 'วันคริสต์มาสอีฟ',
    '2027-12-31': 'วันสิ้นปี'
  };
  var PHASES = [
    { id: 'pre', s: 615, e: 630, name: 'ประมูลเปิดตลาด', badge: 'ช่วงประมูลเปิดตลาด', cls: 'athx-auction' },
    { id: 'cont', s: 630, e: 1020, name: 'ซื้อขายต่อเนื่อง', badge: 'ตลาดเปิดทำการ', cls: 'athx-open' },
    { id: 'close', s: 1020, e: 1030, name: 'ประมูลปิดตลาด', badge: 'ช่วงประมูลปิดตลาด', cls: 'athx-auction' },
    { id: 'post', s: 1030, e: 1040, name: 'ซื้อขายที่ราคาปิด', badge: 'ช่วงซื้อขายที่ราคาปิด', cls: 'athx-auction' }
  ];
  var EVENTS = [
    { h: 10, mi: 15, label: 'เริ่มประมูลเปิดตลาดใน' },
    { h: 10, mi: 30, label: 'เริ่มซื้อขายต่อเนื่องใน' },
    { h: 17, mi: 0, label: 'เริ่มประมูลปิดตลาดใน' },
    { h: 17, mi: 10, label: 'เริ่มช่วงซื้อขายที่ราคาปิดใน' },
    { h: 17, mi: 20, label: 'ตลาดปิดทำการใน' }
  ];
  var TZ_LIST = [
    ['Asia/Jakarta', 'อินโดนีเซีย (จาการ์ตา)'],
    ['Asia/Singapore', 'สิงคโปร์'],
    ['Asia/Kuala_Lumpur', 'มาเลเซีย'],
    ['Asia/Manila', 'ฟิลิปปินส์'],
    ['Asia/Hong_Kong', 'ฮ่องกง'],
    ['Asia/Shanghai', 'จีน'],
    ['Asia/Tokyo', 'ญี่ปุ่น'],
    ['Asia/Seoul', 'เกาหลีใต้'],
    ['Asia/Kolkata', 'อินเดีย'],
    ['Asia/Dubai', 'ดูไบ'],
    ['Europe/London', 'ลอนดอน'],
    ['Europe/Berlin', 'เบอร์ลิน'],
    ['America/New_York', 'นิวยอร์ก'],
    ['America/Los_Angeles', 'ลอสแอนเจลิส'],
    ['Australia/Sydney', 'ซิดนีย์'],
    ['UTC', 'UTC']
  ];
  var cache = {};
  var builtKey = '';
  var holKey = '';
  var rows = [];
  var refDay = null;
  function $(id) { return document.getElementById(id); }
  function pad(n) { return (n > 9 ? '' : '0') + n; }
  function dkey(y, m, d) { return y + '-' + pad(m) + '-' + pad(d); }
  function dtf(tz) {
    if (!cache[tz]) {
      cache[tz] = new Intl.DateTimeFormat('en-GB', { timeZone: tz, hourCycle: 'h23', year: 'numeric', month: '2-digit', day: '2-digit', hour: '2-digit', minute: '2-digit', second: '2-digit' });
    }
    return cache[tz];
  }
  function parts(tz, ms) {
    var o = {};
    dtf(tz).formatToParts(new Date(ms)).forEach(function (p) { o[p.type] = p.value; });
    return { y: +o.year, m: +o.month, d: +o.day, h: (+o.hour) % 24, mi: +o.minute, s: +o.second };
  }
  function offsetMin(tz, ms) {
    var p = parts(tz, ms);
    var asUtc = Date.UTC(p.y, p.m - 1, p.d, p.h, p.mi, p.s);
    return Math.round((asUtc - Math.floor(ms / 1000) * 1000) / 60000);
  }
  function instantOf(tz, y, m, d, h, mi) {
    var guess = Date.UTC(y, m - 1, d, h, mi, 0);
    var off = offsetMin(tz, guess);
    var t = guess - off * 60000;
    var off2 = offsetMin(tz, t);
    if (off2 !== off) { t = guess - off2 * 60000; }
    return t;
  }
  function dow(y, m, d) { return new Date(Date.UTC(y, m - 1, d)).getUTCDay(); }
  function addDays(y, m, d, n) {
    var t = new Date(Date.UTC(y, m - 1, d + n));
    return { y: t.getUTCFullYear(), m: t.getUTCMonth() + 1, d: t.getUTCDate() };
  }
  function isTrading(y, m, d) {
    var w = dow(y, m, d);
    if (w === 0) { return false; }
    if (w === 6) { return false; }
    return !HOL[dkey(y, m, d)];
  }
  function phaseAt(mins) {
    for (var i = 0; PHASES.length > i; i++) {
      if (mins >= PHASES[i].s) {
        if (PHASES[i].e > mins) { return PHASES[i]; }
      }
    }
    return null;
  }
  function nextEvent(now) {
    var a = parts(TZ, now);
    for (var i = 0; 40 > i; i++) {
      var c = addDays(a.y, a.m, a.d, i);
      if (isTrading(c.y, c.m, c.d)) {
        for (var j = 0; EVENTS.length > j; j++) {
          var t = instantOf(TZ, c.y, c.m, c.d, EVENTS[j].h, EVENTS[j].mi);
          if (t > now) { return { t: t, label: EVENTS[j].label }; }
        }
      }
    }
    return null;
  }
  function hms(tz, ms) {
    var p = parts(tz, ms);
    return pad(p.h) + ':' + pad(p.mi) + ':' + pad(p.s);
  }
  function hm(tz, ms) {
    var p = parts(tz, ms);
    return pad(p.h) + ':' + pad(p.mi);
  }
  function dateTh(tz, ms) {
    try {
      return new Date(ms).toLocaleDateString('th-TH-u-ca-gregory', { timeZone: tz, weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' });
    } catch (e) {
      return new Date(ms).toLocaleDateString('en-GB', { timeZone: tz });
    }
  }
  function cd(ms) {
    var t = Math.max(0, Math.floor(ms / 1000));
    var d = Math.floor(t / 86400);
    var h = Math.floor((t % 86400) / 3600);
    var m = Math.floor((t % 3600) / 60);
    var s = t % 60;
    var base = pad(h) + ':' + pad(m) + ':' + pad(s);
    return d > 0 ? d + ' วัน ' + base : base;
  }
  function youTz() {
    var v = $('athx-tz').value;
    if (v === 'auto') {
      try { return Intl.DateTimeFormat().resolvedOptions().timeZone || BKK; } catch (e) { return BKK; }
    }
    return v;
  }
  function refDayInfo(now) {
    var a = parts(TZ, now);
    for (var i = 0; 40 > i; i++) {
      var c = addDays(a.y, a.m, a.d, i);
      if (isTrading(c.y, c.m, c.d)) { return c; }
    }
    return addDays(a.y, a.m, a.d, 0);
  }
  function shift(tz, ms, refKey) {
    var p = parts(tz, ms);
    var k = dkey(p.y, p.m, p.d);
    if (k > refKey) { return ' (+1)'; }
    if (refKey > k) { return ' (-1)'; }
    return '';
  }
  function range(tz, t1, t2, refKey) {
    return hm(tz, t1) + '-' + hm(tz, t2) + shift(tz, t1, refKey);
  }
  function td(text) {
    var c = document.createElement('td');
    c.textContent = text;
    return c;
  }
  function buildTable(now) {
    var you = youTz();
    var r = refDayInfo(now);
    var rk = dkey(r.y, r.m, r.d);
    var sig = rk + '|' + you;
    if (sig === builtKey) { return; }
    builtKey = sig;
    refDay = r;
    var body = $('athx-tbody');
    while (body.firstChild) { body.removeChild(body.firstChild); }
    rows = [];
    for (var i = 0; PHASES.length > i; i++) {
      var p = PHASES[i];
      var t1 = instantOf(TZ, r.y, r.m, r.d, Math.floor(p.s / 60), p.s % 60);
      var t2 = instantOf(TZ, r.y, r.m, r.d, Math.floor(p.e / 60), p.e % 60);
      var tr = document.createElement('tr');
      tr.appendChild(td(p.name));
      tr.appendChild(td(range(TZ, t1, t2, rk)));
      tr.appendChild(td(range(BKK, t1, t2, rk)));
      var c3 = td(range(you, t1, t2, rk));
      c3.className = 'athx-c3';
      tr.appendChild(c3);
      body.appendChild(tr);
      rows.push({ tr: tr, t1: t1, t2: t2 });
    }
    var same = offsetMin(you, now) === offsetMin(BKK, now);
    $('athx-table').className = 'athx-table' + (same ? ' athx-hide3' : '');
    $('athx-th3').textContent = 'เวลาของคุณ (' + you + ')';
    $('athx-you-lbl').textContent = 'เวลาของคุณ (' + you + ')';
  }
  function markRows(now) {
    for (var i = 0; rows.length > i; i++) {
      var on = now >= rows[i].t1 ? rows[i].t2 > now : false;
      rows[i].tr.className = on ? 'athx-on' : '';
    }
  }
  function lastSunUtc(yr, mo) {
    var last = new Date(Date.UTC(yr, mo + 1, 0));
    return Date.UTC(yr, mo, last.getUTCDate() - last.getUTCDay(), 1, 0, 0);
  }
  function dstText(now) {
    var off = offsetMin(TZ, now);
    var bk = offsetMin(BKK, now);
    var abbr = off === 180 ? 'EEST (UTC+3)' : 'EET (UTC+2)';
    var diff = (bk - off) / 60;
    var y = parts(TZ, now).y;
    var txt = 'ตอนนี้เอเธนส์ใช้เวลา ' + abbr + ' ช้ากว่าไทย ' + diff + ' ชั่วโมง';
    var ys = [y, y + 1];
    var ms = [2, 9];
    for (var i = 0; ys.length > i; i++) {
      for (var j = 0; ms.length > j; j++) {
        var t = lastSunUtc(ys[i], ms[j]);
        if (t > now) {
          var off2 = offsetMin(TZ, t + 3600000);
          var abbr2 = off2 === 180 ? 'EEST (UTC+3)' : 'EET (UTC+2)';
          return txt + ' เวลาจะเปลี่ยนเป็น ' + abbr2 + ' (ช้ากว่าไทย ' + ((bk - off2) / 60) + ' ชั่วโมง) ใน' + dateTh(TZ, t + 3 * 3600000);
        }
      }
    }
    return txt;
  }
  function buildHolidays(todayKey) {
    if (holKey === todayKey) { return; }
    holKey = todayKey;
    var ul = $('athx-hol');
    while (ul.firstChild) { ul.removeChild(ul.firstChild); }
    var keys = Object.keys(HOL).sort().filter(function (k) { return k >= todayKey; }).slice(0, 3);
    if (keys.length === 0) {
      var e = document.createElement('li');
      e.textContent = 'ไม่มีข้อมูลวันหยุดที่ประกาศเพิ่มเติม โปรดตรวจสอบกับเว็บไซต์ทางการ';
      ul.appendChild(e);
      return;
    }
    keys.forEach(function (k) {
      var p = k.split('-');
      var ms = Date.UTC(+p[0], +p[1] - 1, +p[2], 12, 0, 0);
      var li = document.createElement('li');
      li.textContent = dateTh('UTC', ms) + ' : ' + HOL[k];
      ul.appendChild(li);
    });
  }
  function render() {
    var now = Date.now();
    var a = parts(TZ, now);
    var todayKey = dkey(a.y, a.m, a.d);
    var mins = a.h * 60 + a.mi + a.s / 60;
    var trading = isTrading(a.y, a.m, a.d);
    var ph = trading ? phaseAt(mins) : null;
    var badge = $('athx-badge');
    var note = '';
    if (ph) {
      badge.textContent = ph.badge;
      badge.className = 'athx-badge ' + ph.cls;
    } else {
      badge.textContent = 'ตลาดปิดทำการ';
      badge.className = 'athx-badge athx-closed';
      if (trading) {
        note = mins > 1040 ? 'ปิดทำการแล้วสำหรับวันนี้' : 'ยังไม่ถึงเวลาเปิดทำการ';
      } else if (HOL[todayKey]) {
        note = 'วันหยุดทำการ : ' + HOL[todayKey];
      } else {
        note = 'วันเสาร์-อาทิตย์ ตลาดไม่เปิดซื้อขาย';
      }
    }
    if (a.y > LAST_HOL_YEAR) {
      note += (note ? ' | ' : '') + 'ข้อมูลวันหยุดในหน้านี้ครอบคลุมถึงปี ' + LAST_HOL_YEAR + ' โปรดตรวจสอบกับเว็บไซต์ทางการ';
    }
    $('athx-note').textContent = note;
    $('athx-clock-gr').textContent = hms(TZ, now);
    $('athx-clock-th').textContent = hms(BKK, now);
    $('athx-clock-you').textContent = hms(youTz(), now);
    $('athx-date-gr').textContent = dateTh(TZ, now);
    var ev = nextEvent(now);
    if (ev) {
      $('athx-next-label').textContent = ev.label;
      $('athx-countdown').textContent = cd(ev.t - now);
    } else {
      $('athx-next-label').textContent = 'ไม่พบรอบถัดไป';
      $('athx-countdown').textContent = '--:--:--';
    }
    buildTable(now);
    markRows(now);
    $('athx-dst').textContent = dstText(now);
    buildHolidays(todayKey);
  }
  function stamp(ms) {
    return new Date(ms).toISOString().replace(/[-:]/g, '').replace(/\.\d{3}/, '');
  }
  function downloadIcs() {
    var now = Date.now();
    var a = parts(TZ, now);
    var lines = ['BEGIN:VCALENDAR', 'VERSION:2.0', 'PRODID:-//ThaiApp//Euronext Athens Hours//TH', 'CALSCALE:GREGORIAN'];
    var count = 0;
    for (var i = 0; 40 > i; i++) {
      if (count > 13) { break; }
      var c = addDays(a.y, a.m, a.d, i);
      if (isTrading(c.y, c.m, c.d)) {
        var t1 = instantOf(TZ, c.y, c.m, c.d, 10, 15);
        var t2 = instantOf(TZ, c.y, c.m, c.d, 17, 20);
        if (t2 > now) {
          count++;
          lines.push('BEGIN:VEVENT');
          lines.push('UID:athex-' + dkey(c.y, c.m, c.d) + '@euronext-athens-hours');
          lines.push('DTSTAMP:' + stamp(now));
          lines.push('DTSTART:' + stamp(t1));
          lines.push('DTEND:' + stamp(t2));
          lines.push('SUMMARY:ตลาดหุ้นกรีซ (Euronext Athens) เปิดทำการ');
          lines.push('DESCRIPTION:ประมูลเปิด 10:15 / ซื้อขายต่อเนื่อง 10:30-17:00 / ประมูลปิด 17:00-17:10 / ราคาปิด 17:10-17:20 (เวลาเอเธนส์)');
          lines.push('END:VEVENT');
        }
      }
    }
    lines.push('END:VCALENDAR');
    var blob = new Blob([lines.join('\r\n')], { type: 'text/calendar;charset=utf-8' });
    var url = URL.createObjectURL(blob);
    var link = document.createElement('a');
    link.href = url;
    link.download = 'euronext-athens-trading-hours.ics';
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
    setTimeout(function () { URL.revokeObjectURL(url); }, 1500);
  }
  function init() {
    var sel = $('athx-tz');
    if (!sel) { return; }
    var auto = document.createElement('option');
    auto.value = 'auto';
    auto.textContent = 'อัตโนมัติ (ตามอุปกรณ์)';
    sel.appendChild(auto);
    TZ_LIST.forEach(function (z) {
      var o = document.createElement('option');
      o.value = z[0];
      o.textContent = z[1];
      sel.appendChild(o);
    });
    sel.addEventListener('change', render);
    $('athx-ics').addEventListener('click', downloadIcs);
    render();
    setInterval(render, 1000);
  }
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', init);
  } else {
    init();
  }
})();
</script>

## วิธีใช้งาน

1. **ดูสถานะทันที** — ป้ายสีด้านบนบอกว่าตลาดกำลังอยู่ในช่วงใด สีเขียวคือซื้อขายต่อเนื่อง สีส้มคือช่วงประมูล สีแดงคือปิดทำการ พร้อมเหตุผล เช่น วันหยุดหรือสุดสัปดาห์
2. **อ่านนาฬิกา 3 เรือน** — เวลาเอเธนส์ เวลาไทย และเวลาของคุณ ตัวเลขเดินทุกวินาที
3. **เลือกเขตเวลา** — ค่าเริ่มต้นใช้เขตเวลาของอุปกรณ์ แต่เปลี่ยนเป็นเมืองอื่นได้จากรายการใต้นาฬิกาเรือนที่ 3 หากเขตเวลาเท่ากับเวลาไทย คอลัมน์ที่ซ้ำกันจะถูกซ่อนให้อัตโนมัติ
4. **ดูนับถอยหลัง** — ระบบบอกว่าอีกเท่าไรจะถึงช่วงถัดไป ข้ามเสาร์-อาทิตย์และวันหยุดให้เอง
5. **เทียบตารางเวลา** — แต่ละช่วงแสดงเป็นเวลาเอเธนส์ เวลาไทย และเวลาของคุณ แถวที่เหลืองคือช่วงที่เกิดขึ้นอยู่ตอนนี้ เครื่องหมาย (+1) หมายถึงตรงกับวันถัดไปในเขตเวลานั้น
6. **ตรวจวันหยุดและเวลาออมแสง** — ใต้ตารางมีวันหยุดที่ใกล้ที่สุด 3 วัน และข้อความบอกส่วนต่างเวลากับไทยพร้อมวันที่เวลาจะเปลี่ยน
7. **เพิ่มลงปฏิทิน** — กดปุ่ม .ics เพื่อดาวน์โหลดนัดหมาย 14 วันทำการข้างหน้า แล้วนำเข้า Google Calendar, Apple Calendar หรือ Outlook ได้ เวลาถูกแปลงตามเวลาออมแสงให้แล้ว

## ตารางเวลาเปิดปิดตลาดหุ้นกรีซ ตามเวลาไทย

ตารางนี้ใช้กับตลาดหลัก (Main Market) ตามตารางเวลาล่าสุดของ Euronext Athens ส่วนต่างระหว่างเอเธนส์กับไทยเปลี่ยนตามฤดูกาล เพราะกรีซใช้เวลาออมแสงแต่ไทยไม่ใช้

| ช่วงเวลา | เวลาเอเธนส์ | เวลาไทย (ฤดูหนาว) | เวลาไทย (ฤดูร้อน) |
| --- | --- | --- | --- |
| ประมูลเปิดตลาด | 10:15-10:30 | 15:15-15:30 | 14:15-14:30 |
| ซื้อขายต่อเนื่อง | 10:30-17:00 | 15:30-22:00 | 14:30-21:00 |
| ประมูลปิดตลาด | 17:00-17:10 | 22:00-22:10 | 21:00-21:10 |
| ซื้อขายที่ราคาปิด | 17:10-17:20 | 22:10-22:20 | 21:10-21:20 |

ฤดูหนาว (EET, UTC+2) เอเธนส์ช้ากว่าไทย 5 ชั่วโมง ฤดูร้อน (EEST, UTC+3) ช้ากว่า 4 ชั่วโมง ปี 2027 เวลาออมแสงเริ่มวันที่ 28 มีนาคม และสิ้นสุดวันที่ 31 ตุลาคม ตลาดย่อยบางประเภท เช่น หมวดกำกับดูแลพิเศษและพันธบัตร มีตารางเวลาต่างจากตลาดหลัก

## วันหยุดตลาดหุ้นกรีซ 2026-2027

วันหยุดที่ตรงกับเสาร์-อาทิตย์ไม่ได้แสดงไว้ โปรดสังเกตว่าตลาดนี้หยุดทั้งอีสเตอร์ของคาทอลิกและออร์โธดอกซ์

| ปี 2026 | วันที่ | ปี 2027 | วันที่ |
| --- | --- | --- | --- |
| วันขึ้นปีใหม่ | 1 ม.ค. | วันขึ้นปีใหม่ | 1 ม.ค. |
| วันเอพิฟานี | 6 ม.ค. | วันเอพิฟานี | 6 ม.ค. |
| วันจันทร์สะอาด | 23 ก.พ. | วันจันทร์สะอาด | 15 มี.ค. |
| วันประกาศอิสรภาพ | 25 มี.ค. | วันประกาศอิสรภาพ | 25 มี.ค. |
| ศุกร์ประเสริฐ (คาทอลิก) | 3 เม.ย. | ศุกร์ประเสริฐ (คาทอลิก) | 26 มี.ค. |
| จันทร์อีสเตอร์ (คาทอลิก) | 6 เม.ย. | จันทร์อีสเตอร์ (คาทอลิก) | 29 มี.ค. |
| ศุกร์ประเสริฐ (ออร์โธดอกซ์) | 10 เม.ย. | ศุกร์ประเสริฐ (ออร์โธดอกซ์) | 30 เม.ย. |
| จันทร์อีสเตอร์ (ออร์โธดอกซ์) | 13 เม.ย. | จันทร์อีสเตอร์ (ออร์โธดอกซ์) | 3 พ.ค. |
| วันแรงงาน | 1 พ.ค. | วันจันทร์วิตซัน | 21 มิ.ย. |
| วันจันทร์วิตซัน | 1 มิ.ย. | วันโอฮี | 28 ต.ค. |
| วันโอฮี | 28 ต.ค. | วันคริสต์มาสอีฟ | 24 ธ.ค. |
| วันคริสต์มาสอีฟ | 24 ธ.ค. | วันสิ้นปี | 31 ธ.ค. |
| วันคริสต์มาส | 25 ธ.ค. | | |

## คำศัพท์ที่ควรรู้

- **Euronext Athens (ยูโรเน็กซ์ต์เอเธนส์)** — ตลาดหลักทรัพย์เอเธนส์ของกรีซ เดิมชื่อ ATHEX ปัจจุบันเป็นส่วนหนึ่งของกลุ่ม Euronext
- **ตลาดหลัก (Main Market)** — ตลาดที่ซื้อขายหุ้นบริษัทขนาดใหญ่และกลางของกรีซ ตารางเวลาในหน้านี้อ้างอิงตลาดนี้
- **EET / EEST** — เวลายุโรปตะวันออก EET คือ UTC+2 ช่วงฤดูหนาว EEST คือ UTC+3 ช่วงฤดูร้อน
- **เวลาออมแสง (DST)** — การเลื่อนนาฬิกาไปข้างหน้า 1 ชั่วโมงในฤดูร้อนของยุโรป ทำให้ส่วนต่างเวลากับไทยลดลงจาก 5 เหลือ 4 ชั่วโมง
- **ประมูลเปิดตลาด (Opening Auction)** — ช่วงรับคำสั่งก่อนเปิด ระบบหาราคาเปิดเพียงราคาเดียวที่ทำให้จับคู่ได้มากที่สุด
- **RTP (Random Time Period)** — ช่วงสั้นประมาณ 1 นาทีท้ายการประมูล ระบบสุ่มเวลาปิดการประมูล จึงไม่ตรงนาทีเป๊ะ
- **ซื้อขายต่อเนื่อง (Continuous Trading)** — ช่วงหลักของวัน คำสั่งซื้อและขายถูกจับคู่ทันทีเมื่อราคาตรงกัน
- **ประมูลปิดตลาด (Closing Auction)** — ช่วงหาราคาปิดอย่างเป็นทางการของหุ้นแต่ละตัวในตอนท้ายวัน
- **ราคาปิด (Closing Price)** — ราคาที่ได้จากการประมูลปิดตลาด ใช้เป็นราคาอ้างอิงของวันถัดไป
- **ซื้อขายที่ราคาปิด (Post-close)** — ช่วงสั้นหลังประมูลปิด ธุรกรรมบางประเภทสามารถทำได้ที่ราคาปิดที่ประกาศแล้ว
- **Volatility Interrupter** — กลไกหยุดซื้อขายหุ้นรายตัวชั่วคราวเมื่อราคาเคลื่อนไหวแรงผิดปกติ แล้วเข้าสู่การประมูลสั้นๆ ก่อนกลับมาซื้อขายต่อ
- **วันหยุดทำการ (Market Holiday)** — วันที่ตลาดปิดตามปฏิทินที่ประกาศล่วงหน้า แม้ไม่ใช่เสาร์-อาทิตย์

## คำถามที่พบบ่อย

**ตลาดหุ้นกรีซเปิดกี่โมงตามเวลาไทย?**
ช่วงฤดูหนาว ซื้อขายต่อเนื่องตั้งแต่ 15:30 ถึง 22:00 น. และช่วงฤดูร้อนตั้งแต่ 14:30 ถึง 21:00 น. ตามเวลาไทย โดยมีช่วงประมูลเปิดก่อนหน้า 15 นาที

**ตลาดหุ้นกรีซเปิดวันไหนบ้าง?**
เปิดวันจันทร์ถึงวันศุกร์ ยกเว้นวันหยุดตามปฏิทินของตลาด ซึ่งรวมอีสเตอร์ทั้งสองนิกายและวันหยุดประจำชาติของกรีซ

**ตลาดหุ้นกรีซมีพักเที่ยงไหม?**
ตามตารางเวลาของตลาดหลักฉบับล่าสุด ช่วงซื้อขายต่อเนื่องไม่มีการพักเที่ยง

**ทำไมเวลาเปิดปิดตามเวลาไทยจึงเปลี่ยนไป?**
เพราะกรีซใช้เวลาออมแสงตั้งแต่อาทิตย์สุดท้ายของเดือนมีนาคมถึงอาทิตย์สุดท้ายของเดือนตุลาคม ส่วนไทยไม่ใช้ ส่วนต่างเวลาจึงเปลี่ยนระหว่าง 5 และ 4 ชั่วโมง

**ยูโรเน็กซ์ต์เอเธนส์ต่างจากตลาดหลักทรัพย์เอเธนส์ (ATHEX) อย่างไร?**
เป็นตลาดเดียวกัน ATHEX เปลี่ยนชื่อเป็น Euronext Athens หลังเข้าร่วมกลุ่ม Euronext

## แหล่งข้อมูลและข้อควรระวัง

ข้อมูลอ้างอิงจากตารางเวลาตลาด Cash Markets (ปรับปรุงมีนาคม 2026) และปฏิทินการซื้อขายอย่างเป็นทางการที่ [Euronext Athens](https://athens.euronext.com/en/trade/trading-model/calendar) ตรวจสอบล่าสุดเมื่อ 9 ธันวาคม 2026 เวลาและวันหยุดอาจเปลี่ยนแปลงหรือมีการปิดกะทันหัน เครื่องมือนี้ให้ข้อมูลเพื่ออ้างอิงเท่านั้น ไม่ใช่คำแนะนำการลงทุน และเวลารับคำสั่งของโบรกเกอร์อาจต่างจากเวลาของตลาด

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[
{"@type":"Question","name":"ตลาดหุ้นกรีซเปิดกี่โมงตามเวลาไทย?","acceptedAnswer":{"@type":"Answer","text":"ช่วงฤดูหนาว ซื้อขายต่อเนื่องตั้งแต่ 15:30 ถึง 22:00 น. และช่วงฤดูร้อนตั้งแต่ 14:30 ถึง 21:00 น. ตามเวลาไทย โดยมีช่วงประมูลเปิดก่อนหน้า 15 นาที"}},
{"@type":"Question","name":"ตลาดหุ้นกรีซเปิดวันไหนบ้าง?","acceptedAnswer":{"@type":"Answer","text":"เปิดวันจันทร์ถึงวันศุกร์ ยกเว้นวันหยุดตามปฏิทินของตลาด ซึ่งรวมอีสเตอร์ทั้งสองนิกายและวันหยุดประจำชาติของกรีซ"}},
{"@type":"Question","name":"ตลาดหุ้นกรีซมีพักเที่ยงไหม?","acceptedAnswer":{"@type":"Answer","text":"ตามตารางเวลาของตลาดหลักฉบับล่าสุด ช่วงซื้อขายต่อเนื่องไม่มีการพักเที่ยง"}},
{"@type":"Question","name":"ทำไมเวลาเปิดปิดตามเวลาไทยจึงเปลี่ยนไป?","acceptedAnswer":{"@type":"Answer","text":"เพราะกรีซใช้เวลาออมแสงตั้งแต่อาทิตย์สุดท้ายของเดือนมีนาคมถึงอาทิตย์สุดท้ายของเดือนตุลาคม ส่วนไทยไม่ใช้ ส่วนต่างเวลาจึงเปลี่ยนระหว่าง 5 และ 4 ชั่วโมง"}},
{"@type":"Question","name":"ยูโรเน็กซ์ต์เอเธนส์ต่างจากตลาดหลักทรัพย์เอเธนส์ (ATHEX) อย่างไร?","acceptedAnswer":{"@type":"Answer","text":"เป็นตลาดเดียวกัน ATHEX เปลี่ยนชื่อเป็น Euronext Athens หลังเข้าร่วมกลุ่ม Euronext"}}
]}
</script>