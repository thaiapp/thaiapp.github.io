---
title: เวลาเปิดปิด ตลาดหลักทรัพย์อินโดนีเซีย (IDX) ออนไลน์ ฟรี
h1: เวลาเปิดปิด ตลาดหลักทรัพย์อินโดนีเซีย
description: 'ดูเวลาเปิดปิดตลาดหลักทรัพย์อินโดนีเซีย (IDX) ตอนนี้เปิดหรือปิด นับถอยหลัง ตารางช่วงซื้อขาย วันหยุดตลาด แปลงเป็นเวลาไทย WIB ใช้ฟรี บนมือถือ ไม่ต้องสมัคร'
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-02T09:00:00+07:00'
weight: 190
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิด ตลาดหลักทรัพย์อินโดนีเซีย
- เวลาเปิดปิด ตลาดหลักทรัพย์อินโดนีเซีย ออนไลน์
- ตลาดหุ้นอินโดนีเซีย เปิดกี่โมง
- เวลาทำการ IDX
- วันหยุดตลาดหุ้นอินโดนีเซีย
- เวลาและนาฬิกา
---

<style>
.idxt{--bg:#fff;--fg:#1c2430;--mut:#667085;--line:#e4e7ec;--card:#f7f8fa;--ok:#12805c;--okbg:#e3f6ee;--wn:#a15c00;--wnbg:#fff1d6;--no:#b42318;--nobg:#fde7e5;--ac:#2556d9;font-family:system-ui,-apple-system,"Segoe UI",Roboto,"Noto Sans Thai",sans-serif;color:var(--fg);max-width:860px;margin:0 auto 24px}
@media (prefers-color-scheme:dark){.idxt{--bg:#10141b;--fg:#e8ecf2;--mut:#98a2b3;--line:#2a3340;--card:#171d27;--ok:#4ade9c;--okbg:#10382a;--wn:#fbbf4d;--wnbg:#3a2c0c;--no:#ff8b7f;--nobg:#42191a;--ac:#7aa2ff}}
.idxt *{box-sizing:border-box}
.idxt-card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:16px;margin:12px 0}
.idxt-badge{display:inline-block;font-weight:700;padding:6px 14px;border-radius:999px;font-size:1.05rem}
.idxt-open{background:var(--okbg);color:var(--ok)}
.idxt-warn{background:var(--wnbg);color:var(--wn)}
.idxt-shut{background:var(--nobg);color:var(--no)}
.idxt-count{font-size:2rem;font-weight:700;font-variant-numeric:tabular-nums;margin:10px 0 2px}
.idxt-mut{color:var(--mut);font-size:.92rem}
.idxt-row{display:flex;flex-wrap:wrap;gap:10px;align-items:center;margin-top:12px}
.idxt select,.idxt input[type=date],.idxt input[type=time]{background:var(--bg);color:var(--fg);border:1px solid var(--line);border-radius:8px;padding:8px 10px;font:inherit;max-width:100%}
.idxt button{background:var(--ac);color:#fff;border:0;border-radius:8px;padding:8px 14px;font:inherit;cursor:pointer}
.idxt button.idxt-alt{background:transparent;color:var(--ac);border:1px solid var(--ac)}
.idxt h3{margin:0 0 8px;font-size:1.05rem}
.idxt-bar{position:relative;height:30px;background:var(--bg);border:1px solid var(--line);border-radius:8px;overflow:hidden}
.idxt-seg{position:absolute;top:0;bottom:0}
.idxt-seg.idxt-open{background:var(--ok);opacity:.75}
.idxt-seg.idxt-warn{background:var(--wn);opacity:.6}
.idxt-now{position:absolute;top:-2px;bottom:-2px;width:3px;background:var(--no)}
.idxt-ticks{position:relative;height:18px;font-size:.72rem;color:var(--mut)}
.idxt-ticks span{position:absolute;transform:translateX(-50%)}
.idxt-wrap{overflow-x:auto}
.idxt table{border-collapse:collapse;width:100%;font-size:.93rem}
.idxt th,.idxt td{border-bottom:1px solid var(--line);padding:8px 6px;text-align:left}
.idxt td.idxt-cur{background:var(--okbg);font-weight:700}
.idxt ul{margin:6px 0;padding-left:20px}
.idxt li{margin:4px 0}
</style>

<div class="idxt" id="idxt">
  <div class="idxt-card" aria-live="polite">
    <span class="idxt-badge" id="idxt-badge">กำลังโหลด…</span>
    <div class="idxt-count" id="idxt-count">--:--:--</div>
    <div id="idxt-next">กำลังคำนวณ…</div>
    <div class="idxt-mut" id="idxt-reason"></div>
    <div class="idxt-mut" id="idxt-date"></div>
    <div class="idxt-mut" id="idxt-clock"></div>
    <div class="idxt-row">
      <label for="idxt-tz">เขตเวลา:</label>
      <select id="idxt-tz" aria-label="เลือกเขตเวลา"></select>
      <label><input type="checkbox" id="idxt-notif"> แจ้งเตือนเมื่อสถานะเปลี่ยน</label>
      <button type="button" class="idxt-alt" id="idxt-copy">คัดลอกสถานะ</button>
    </div>
  </div>
  <div class="idxt-card">
    <h3>เส้นเวลาของวันนี้ (WIB = เวลาไทย)</h3>
    <div class="idxt-bar" id="idxt-line"></div>
    <div class="idxt-ticks" id="idxt-ticks"></div>
    <div class="idxt-mut">สีเขียว: ช่วงซื้อขาย สีเหลือง: ช่วงก่อนเปิด ก่อนปิด และหลังปิดตลาด เส้นสีแดง: เวลาปัจจุบัน</div>
  </div>
  <div class="idxt-card">
    <h3>ตารางช่วงซื้อขายตลาดปกติ <span class="idxt-mut" id="idxt-zlabel"></span></h3>
    <div class="idxt-wrap">
      <table>
        <thead><tr><th>ช่วง</th><th>จันทร์–พฤหัสบดี</th><th>ศุกร์</th></tr></thead>
        <tbody id="idxt-tbody"></tbody>
      </table>
    </div>
  </div>
  <div class="idxt-card">
    <h3>เช็กสถานะตลาดตามวันและเวลาที่ต้องการ (เวลา WIB = เวลาไทย)</h3>
    <div class="idxt-row">
      <input type="date" id="idxt-d" aria-label="วันที่">
      <input type="time" id="idxt-t" aria-label="เวลา WIB">
      <button type="button" id="idxt-go">ตรวจสอบ</button>
    </div>
    <p id="idxt-res" class="idxt-mut"></p>
  </div>
  <div class="idxt-card">
    <h3>วันหยุดตลาดที่ใกล้ถึง</h3>
    <ul id="idxt-hol"></ul>
    <details><summary>ดูวันหยุดตลาดทั้งหมดที่บันทึกไว้</summary><ul id="idxt-holall"></ul></details>
    <div class="idxt-row"><button type="button" id="idxt-ics">ดาวน์โหลดปฏิทิน (.ics) พร้อมแจ้งเตือน</button></div>
    <p class="idxt-mut" id="idxt-note"></p>
  </div>
</div>

<script>
(function () {
  'use strict';
  var H = 3600, M = 60, WIB = 7 * 3600000, WIBZ = 'Asia/Jakarta', BKK = 'Asia/Bangkok';
  var HOLIDAYS = [
    ['2026-01-01', 'วันขึ้นปีใหม่'], ['2026-01-16', 'วันอิสรออ์และมิอ์รอจญ์'],
    ['2026-02-16', 'วันหยุดพิเศษ ตรุษจีน'], ['2026-03-18', 'วันหยุดพิเศษ วันนีเปอ'],
    ['2026-03-19', 'วันนีเปอ (ปีใหม่บาหลี)'], ['2026-03-20', 'วันหยุดพิเศษ อีดิลฟิตริ'],
    ['2026-03-23', 'วันหยุดพิเศษ อีดิลฟิตริ'], ['2026-03-24', 'วันหยุดพิเศษ อีดิลฟิตริ'],
    ['2026-04-03', 'วันศุกร์ประเสริฐ'], ['2026-05-01', 'วันแรงงานสากล'],
    ['2026-05-14', 'วันพระเยซูเสด็จขึ้นสวรรค์'], ['2026-05-15', 'วันหยุดพิเศษ พระเยซูเสด็จขึ้นสวรรค์'],
    ['2026-06-16', 'วันขึ้นปีใหม่อิสลาม'], ['2026-08-17', 'วันประกาศอิสรภาพอินโดนีเซีย'],
    ['2026-08-25', 'วันเมาลิดนบีมุฮัมมัด'], ['2026-12-24', 'วันหยุดพิเศษ คริสต์มาส'],
    ['2026-12-25', 'วันคริสต์มาส'], ['2026-12-31', 'วันหยุดตลาดสิ้นปี'],
    ['2027-01-01', 'วันขึ้นปีใหม่'], ['2027-12-24', 'วันหยุดพิเศษ คริสต์มาส'],
    ['2027-12-31', 'วันหยุดตลาดสิ้นปี']
  ];
  var NOTE = 'รายชื่อวันหยุดปี 2026 ระบุเฉพาะวันที่ตรวจสอบแล้ว และปี 2027 ยังไม่ครบทุกวัน ตลาดอาจเปลี่ยนปฏิทินได้ทุกเมื่อ โปรดตรวจสอบกับ idx.co.id เสมอ';
  var HOL = {};
  HOLIDAYS.forEach(function (h) { HOL[h[0]] = h[1]; });
  var DN = ['วันอาทิตย์', 'วันจันทร์', 'วันอังคาร', 'วันพุธ', 'วันพฤหัสบดี', 'วันศุกร์', 'วันเสาร์'];
  var MN = ['ม.ค.', 'ก.พ.', 'มี.ค.', 'เม.ย.', 'พ.ค.', 'มิ.ย.', 'ก.ค.', 'ส.ค.', 'ก.ย.', 'ต.ค.', 'พ.ย.', 'ธ.ค.'];
  var SHORT = { pre: 'ช่วงก่อนเปิดตลาด', s1: 'เปิดซื้อขาย', brk: 'พักการซื้อขาย', s2: 'เปิดซื้อขาย', prc: 'ช่วงก่อนปิดตลาด', post: 'ช่วงหลังปิดตลาด', closed: 'ปิดทำการ', hol: 'วันหยุดตลาด', wkd: 'วันหยุดสุดสัปดาห์' };
  var CLS = { pre: 'warn', s1: 'open', brk: 'warn', s2: 'open', prc: 'warn', post: 'warn', closed: 'shut', hol: 'shut', wkd: 'shut' };
  var NAMES = { pre: 'ก่อนเปิดตลาด (Pre-opening)', s1: 'รอบเช้า (Session I)', brk: 'พักการซื้อขาย', s2: 'รอบบ่าย (Session II)', prc: 'ก่อนปิดตลาด (Pre-closing)', post: 'หลังปิดตลาด (Post-trading)', closed: 'ตลาดปิด' };
  var ZONES = [['auto', 'อัตโนมัติ (ตามอุปกรณ์ของคุณ)'], ['Asia/Bangkok', 'เวลาไทย (กรุงเทพฯ)'], ['Asia/Jakarta', 'WIB – จาการ์ตา'], ['Asia/Makassar', 'WITA – มากัสซาร์'], ['Asia/Jayapura', 'WIT – จายาปุระ'], ['Asia/Singapore', 'สิงคโปร์ / กัวลาลัมเปอร์'], ['Asia/Tokyo', 'โตเกียว'], ['Asia/Dubai', 'ดูไบ'], ['Europe/London', 'ลอนดอน'], ['America/New_York', 'นิวยอร์ก'], ['Australia/Sydney', 'ซิดนีย์']];
  var tz = BKK, lastRender = '', lastK = null, notifOn = false;

  function $(id) { return document.getElementById(id); }
  function el(tag, cls, text) { var e = document.createElement(tag); if (cls) { e.className = cls; } if (text !== undefined) { e.textContent = text; } return e; }
  function pad(n) { return String(n).padStart(2, '0'); }
  function ymd(y, m, d) { return y + '-' + pad(m + 1) + '-' + pad(d); }
  function sameAsWib(zone) { return zone === WIBZ || zone === BKK; }
  function parts(ts) {
    var d = new Date(ts + WIB);
    return { y: d.getUTCFullYear(), m: d.getUTCMonth(), d: d.getUTCDate(), dow: d.getUTCDay(), sec: d.getUTCHours() * H + d.getUTCMinutes() * M + d.getUTCSeconds(), key: ymd(d.getUTCFullYear(), d.getUTCMonth(), d.getUTCDate()) };
  }
  function dayStart(p, off) { return Date.UTC(p.y, p.m, p.d + off) - WIB; }
  function phases(dow) {
    var fri = dow === 5;
    var e1 = fri ? 11 * H + 30 * M : 12 * H;
    var s2 = fri ? 14 * H : 13 * H + 30 * M;
    return [
      { k: 'pre', s: 8 * H + 45 * M, e: 9 * H, de: 9 * H - M },
      { k: 's1', s: 9 * H, e: e1, de: e1 },
      { k: 'brk', s: e1, e: s2, de: s2 },
      { k: 's2', s: s2, e: 15 * H + 50 * M, de: 15 * H + 49 * M },
      { k: 'prc', s: 15 * H + 50 * M, e: 16 * H, de: 16 * H - M },
      { k: 'post', s: 16 * H, e: 16 * H + 15 * M, de: 16 * H + 15 * M }
    ];
  }
  function tradingDay(p) { return p.dow >= 1 && 5 >= p.dow && !HOL[p.key]; }
  function statusAt(ts) {
    var p = parts(ts), ph, i;
    if (!tradingDay(p)) { return { k: (p.dow === 0 || p.dow === 6) ? 'wkd' : 'hol', p: p }; }
    ph = phases(p.dow);
    for (i = 0; ph.length > i; i++) { if (p.sec >= ph[i].s && ph[i].e > p.sec) { return { k: ph[i].k, p: p }; } }
    return { k: 'closed', p: p };
  }
  function nextEvent(ts) {
    var p0 = parts(ts), off, j, ds, p, ph, evs;
    for (off = 0; 21 > off; off++) {
      ds = dayStart(p0, off);
      p = parts(ds + 1000);
      if (!tradingDay(p)) { continue; }
      ph = phases(p.dow);
      evs = ph.map(function (x) { return { t: ds + x.s * 1000, k: x.k }; });
      evs.push({ t: ds + ph[5].e * 1000, k: 'closed' });
      for (j = 0; evs.length > j; j++) { if (evs[j].t > ts) { return evs[j]; } }
    }
    return null;
  }
  function resolveTz(v) {
    if (v === 'auto') { try { return Intl.DateTimeFormat().resolvedOptions().timeZone || BKK; } catch (e) { return BKK; } }
    return v;
  }
  function fmt(ts, zone, withSec) {
    var o = { timeZone: zone, hour: '2-digit', minute: '2-digit', hourCycle: 'h23' };
    if (withSec) { o.second = '2-digit'; }
    try { return new Intl.DateTimeFormat('en-GB', o).format(new Date(ts)); } catch (e) { return '--:--'; }
  }
  function zlabel(zone) {
    var m = { 'Asia/Bangkok': 'เวลาไทย', 'Asia/Jakarta': 'WIB', 'Asia/Makassar': 'WITA', 'Asia/Jayapura': 'WIT' }, f, i;
    if (m[zone]) { return m[zone]; }
    try {
      f = new Intl.DateTimeFormat('en-GB', { timeZone: zone, timeZoneName: 'short' }).formatToParts(new Date());
      for (i = 0; f.length > i; i++) { if (f[i].type === 'timeZoneName') { return f[i].value; } }
    } catch (e) { return zone; }
    return zone;
  }
  function dshift(ts, zone) {
    var a, diff;
    try {
      a = new Intl.DateTimeFormat('en-CA', { timeZone: zone, year: 'numeric', month: '2-digit', day: '2-digit' }).format(new Date(ts));
      diff = Math.round((Date.parse(a) - Date.parse(parts(ts).key)) / 86400000);
      if (diff === 0) { return ''; }
      return diff > 0 ? ' (+' + diff + ' วัน)' : ' (' + diff + ' วัน)';
    } catch (e) { return ''; }
  }
  function tzTime(ts) { return fmt(ts, tz) + ' ' + zlabel(tz) + dshift(ts, tz); }
  function dur(ms) {
    var s = Math.max(0, Math.floor(ms / 1000)), d = Math.floor(s / 86400), h = Math.floor((s % 86400) / 3600), m = Math.floor((s % 3600) / 60);
    if (d > 0) { return d + ' วัน ' + h + ' ชม. ' + m + ' นาที'; }
    return pad(h) + ':' + pad(m) + ':' + pad(s % 60);
  }
  function longDate(p) { return DN[p.dow] + 'ที่ ' + p.d + ' ' + MN[p.m] + ' ' + (p.y + 543); }

  function renderSchedule(ds, p, st) {
    var tb = $('idxt-tbody'), a = phases(1), b = phases(5), i, tr, td, bar = $('idxt-line'), ticks = $('idxt-ticks'), cur = phases(p.dow === 5 ? 5 : 1), t0 = 8.5 * H, span = 8 * H, h;
    tb.textContent = '';
    for (i = 0; a.length > i; i++) {
      tr = el('tr');
      tr.appendChild(el('th', '', NAMES[a[i].k]));
      td = el('td', (st.k === a[i].k && p.dow >= 1 && 4 >= p.dow) ? 'idxt-cur' : '', fmt(ds + a[i].s * 1000, tz) + dshift(ds + a[i].s * 1000, tz) + ' – ' + fmt(ds + a[i].de * 1000, tz));
      tr.appendChild(td);
      td = el('td', (st.k === b[i].k && p.dow === 5) ? 'idxt-cur' : '', fmt(ds + b[i].s * 1000, tz) + dshift(ds + b[i].s * 1000, tz) + ' – ' + fmt(ds + b[i].de * 1000, tz));
      tr.appendChild(td);
      tb.appendChild(tr);
    }
    $('idxt-zlabel').textContent = '(' + zlabel(tz) + ')';
    bar.textContent = '';
    cur.forEach(function (x) {
      var s = el('div', 'idxt-seg idxt-' + CLS[x.k]);
      s.style.left = ((x.s - t0) / span * 100) + '%';
      s.style.width = ((x.e - x.s) / span * 100) + '%';
      s.title = NAMES[x.k];
      bar.appendChild(s);
    });
    bar.appendChild(el('div', 'idxt-now'));
    bar.lastChild.id = 'idxt-nowline';
    ticks.textContent = '';
    for (h = 9; 16 >= h; h++) {
      i = el('span', '', pad(h));
      i.style.left = ((h * H - t0) / span * 100) + '%';
      ticks.appendChild(i);
    }
  }
  function renderHolidays(p) {
    var up = HOLIDAYS.filter(function (h) { return h[0] >= p.key; }), box = $('idxt-hol'), all = $('idxt-holall');
    box.textContent = '';
    all.textContent = '';
    up.slice(0, 6).forEach(function (h) {
      var q = h[0].split('-'), dt = new Date(Date.UTC(+q[0], +q[1] - 1, +q[2])), left = Math.round((dt.getTime() - Date.UTC(p.y, p.m, p.d)) / 86400000);
      box.appendChild(el('li', '', DN[dt.getUTCDay()] + 'ที่ ' + (+q[2]) + ' ' + MN[+q[1] - 1] + ' ' + (+q[0] + 543) + ' – ' + h[1] + (left === 0 ? ' (วันนี้)' : ' (อีก ' + left + ' วัน)')));
    });
    if (up.length === 0) { box.appendChild(el('li', '', 'ยังไม่มีข้อมูลวันหยุดถัดไป โปรดตรวจสอบที่ idx.co.id')); }
    HOLIDAYS.forEach(function (h) {
      var q = h[0].split('-');
      all.appendChild(el('li', '', (+q[2]) + ' ' + MN[+q[1] - 1] + ' ' + (+q[0] + 543) + ' – ' + h[1]));
    });
    $('idxt-note').textContent = NOTE;
  }
  function renderAll(now) {
    var st = statusAt(now), p = st.p, ds = dayStart(p, 0);
    renderSchedule(ds, p, st);
    renderHolidays(p);
    lastRender = tz + '|' + p.key + '|' + st.k;
  }
  function tick() {
    var now = Date.now(), st = statusAt(now), p = st.p, nx = nextEvent(now), np, msg, line;
    $('idxt-badge').textContent = SHORT[st.k];
    $('idxt-badge').className = 'idxt-badge idxt-' + CLS[st.k];
    $('idxt-date').textContent = longDate(p);
    $('idxt-clock').textContent = fmt(now, WIBZ, true) + ' WIB (เท่ากับเวลาไทย)' + (sameAsWib(tz) ? '' : ' · ' + fmt(now, tz, true) + ' ' + zlabel(tz));
    $('idxt-reason').textContent = st.k === 'hol' ? (HOL[p.key] || 'วันหยุดตลาด') : (st.k === 'wkd' ? 'ตลาดไม่เปิดทำการวันเสาร์และวันอาทิตย์' : '');
    if (nx) {
      np = parts(nx.t);
      msg = (nx.k === 'closed' ? 'ตลาดปิดทำการ' : 'เริ่ม' + NAMES[nx.k]) + ' เวลา ' + tzTime(nx.t) + (np.key === p.key ? '' : ' ของ' + longDate(np));
      $('idxt-count').textContent = dur(nx.t - now);
      $('idxt-next').textContent = msg;
    }
    if (lastRender !== tz + '|' + p.key + '|' + st.k) { renderAll(now); }
    if ($('idxt-nowline')) {
      line = Math.min(100, Math.max(0, (p.sec - 8.5 * H) / (8 * H) * 100));
      $('idxt-nowline').style.left = line + '%';
    }
    if (lastK !== null && lastK !== st.k && notifOn && window.Notification && Notification.permission === 'granted') {
      try { new Notification('ตลาดหลักทรัพย์อินโดนีเซีย: ' + SHORT[st.k], { body: msg || '' }); } catch (e) { notifOn = false; }
    }
    lastK = st.k;
  }
  function buildIcs() {
    var L = ['BEGIN:VCALENDAR', 'VERSION:2.0', 'PRODID:-//IDX Trading Hours//TH', 'CALSCALE:GREGORIAN'];
    var stamp = new Date().toISOString().replace(/[-:]/g, '').split('.')[0] + 'Z';
    HOLIDAYS.forEach(function (h) {
      var q = h[0].split('-'), nxt = new Date(Date.UTC(+q[0], +q[1] - 1, +q[2] + 1)), e = nxt.getUTCFullYear() + pad(nxt.getUTCMonth() + 1) + pad(nxt.getUTCDate());
      L.push('BEGIN:VEVENT', 'UID:' + h[0] + '@idx-trading-hours', 'DTSTAMP:' + stamp, 'DTSTART;VALUE=DATE:' + q.join(''), 'DTEND;VALUE=DATE:' + e, 'SUMMARY:IDX ปิดทำการ - ' + h[1], 'TRANSP:TRANSPARENT', 'BEGIN:VALARM', 'ACTION:DISPLAY', 'DESCRIPTION:พรุ่งนี้ตลาดหุ้นอินโดนีเซียหยุดทำการ', 'TRIGGER:-PT15H', 'END:VALARM', 'END:VEVENT');
    });
    L.push('END:VCALENDAR');
    return L.join('\r\n');
  }
  function init() {
    var sel = $('idxt-tz'), saved = null, now = Date.now(), p = parts(now);
    ZONES.forEach(function (z) { var o = el('option', '', z[1]); o.value = z[0]; sel.appendChild(o); });
    try { saved = window.localStorage.getItem('idxt-tz'); } catch (e) { saved = null; }
    sel.value = saved || 'auto';
    if (sel.value === '') { sel.value = 'auto'; }
    tz = resolveTz(sel.value);
    sel.addEventListener('change', function () {
      tz = resolveTz(sel.value);
      try { window.localStorage.setItem('idxt-tz', sel.value); } catch (e) { tz = resolveTz(sel.value); }
      lastRender = '';
      tick();
    });
    $('idxt-notif').addEventListener('change', function (ev) {
      notifOn = ev.target.checked;
      if (notifOn && window.Notification && Notification.permission === 'default') { try { Notification.requestPermission(); } catch (e) { notifOn = false; } }
    });
    $('idxt-copy').addEventListener('click', function () {
      var btn = $('idxt-copy'), txt = 'ตลาดหลักทรัพย์อินโดนีเซีย: ' + $('idxt-badge').textContent + ' - ' + $('idxt-next').textContent + ' (' + $('idxt-date').textContent + ')';
      try {
        navigator.clipboard.writeText(txt).then(function () { btn.textContent = 'คัดลอกแล้ว'; }, function () { btn.textContent = 'คัดลอกไม่สำเร็จ'; });
      } catch (e) { btn.textContent = 'คัดลอกไม่สำเร็จ'; }
      setTimeout(function () { btn.textContent = 'คัดลอกสถานะ'; }, 2000);
    });
    $('idxt-d').value = p.key;
    $('idxt-t').value = pad(Math.floor(p.sec / H)) + ':' + pad(Math.floor((p.sec % H) / M));
    $('idxt-go').addEventListener('click', function () {
      var dv = $('idxt-d').value.split('-'), tv = $('idxt-t').value.split(':'), ts, st, out;
      ts = Date.UTC(+dv[0], +dv[1] - 1, +dv[2], +tv[0], +tv[1]) - WIB;
      if (dv.length !== 3 || tv.length !== 2 || isNaN(ts)) { $('idxt-res').textContent = 'กรุณากรอกวันที่และเวลาให้ถูกต้อง'; return; }
      st = statusAt(ts);
      out = longDate(st.p) + ' เวลา ' + $('idxt-t').value + ' น. (WIB/เวลาไทย): ' + SHORT[st.k] + (HOL[st.p.key] ? ' (' + HOL[st.p.key] + ')' : '');
      if (!sameAsWib(tz)) { out += ' · ในเขตเวลาของคุณ: ' + tzTime(ts); }
      $('idxt-res').textContent = out;
    });
    $('idxt-ics').addEventListener('click', function () {
      var blob = new Blob([buildIcs()], { type: 'text/calendar;charset=utf-8' }), a = el('a'), u = URL.createObjectURL(blob);
      a.href = u;
      a.download = 'idx-holidays.ics';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      setTimeout(function () { URL.revokeObjectURL(u); }, 1000);
    });
    renderAll(now);
    tick();
    setInterval(tick, 1000);
  }
  if (document.readyState === 'loading') { document.addEventListener('DOMContentLoaded', init); } else { init(); }
}());
</script>

## วิธีใช้เครื่องมือเวลาเปิดปิดตลาดหุ้นอินโดนีเซีย

1. **ดูสถานะหลัก** ป้ายด้านบนบอกสถานะตลาดตอนนี้ เช่น เปิดซื้อขาย พักการซื้อขาย ช่วงก่อนเปิดตลาด ช่วงก่อนปิดตลาด ปิดทำการ หรือวันหยุดตลาด
2. **อ่านตัวนับถอยหลัง** ตัวเลขขนาดใหญ่คือเวลาที่เหลือก่อนสถานะถัดไปเริ่มต้น เช่น รอบบ่ายเริ่มหรือตลาดปิด หากเหลือมากกว่า 24 ชั่วโมงจะแสดงเป็นวัน ชั่วโมง และนาที
3. **เลือกเขตเวลา** ใช้เมนูเขตเวลาเพื่อดูตารางเป็นเวลาไทย WIB WITA WIT หรือเมืองอื่น ระบบจำค่าที่เลือกไว้ในเบราว์เซอร์ หากมี (+1 วัน) หรือ (-1 วัน) แสดงว่าวันที่ต่างจากเวลา WIB
4. **ตรวจตารางช่วงซื้อขาย** ตารางแสดงเวลาวันจันทร์–พฤหัสบดีและวันศุกร์ ช่องของวันนี้จะถูกไฮไลต์เมื่อช่วงนั้นกำลังดำเนินอยู่
5. **เช็กวันและเวลาที่ต้องการ** กรอกวันที่และเวลา (WIB) แล้วกดตรวจสอบ เพื่อดูว่าขณะนั้นตลาดเปิด พัก ปิด หรือเป็นวันหยุด
6. **ติดตามวันหยุดตลาด** ดูวันหยุดที่ใกล้ถึง และดาวน์โหลดไฟล์ .ics เพื่อนำเข้า Google Calendar, Apple Calendar หรือ Outlook พร้อมแจ้งเตือนล่วงหน้าหนึ่งวัน
7. **เปิดการแจ้งเตือน (ไม่บังคับ)** ติ๊กช่องแจ้งเตือนและอนุญาตเบราว์เซอร์ ระบบจะแจ้งเมื่อสถานะเปลี่ยนตราบเท่าที่แท็บนี้ยังเปิดอยู่
8. **แชร์สถานะ** ปุ่มคัดลอกสถานะจะคัดลอกสรุปสถานะตลาดไปวางในแชตหรือโน้ตได้ทันที

## ตารางช่วงซื้อขายตลาดปกติของ IDX (เวลา WIB = เวลาไทย)

อินโดนีเซียเขตเวลา WIB และประเทศไทยอยู่ที่ UTC+7 เหมือนกัน จึงไม่ต้องแปลงเวลา 09:00 WIB คือ 09:00 น. ตามเวลาไทย

| ช่วง | จันทร์–พฤหัสบดี | ศุกร์ |
| --- | --- | --- |
| ก่อนเปิดตลาด (Pre-opening) | 08:45–08:59 | 08:45–08:59 |
| รอบเช้า (Session I) | 09:00–12:00 | 09:00–11:30 |
| พักการซื้อขาย | 12:00–13:30 | 11:30–14:00 |
| รอบบ่าย (Session II) | 13:30–15:49 | 14:00–15:49 |
| ก่อนปิดตลาด (Pre-closing) | 15:50–15:59 | 15:50–15:59 |
| หลังปิดตลาด (Post-trading) | 16:00–16:15 | 16:00–16:15 |

ตลาดไม่เปิดทำการวันเสาร์ วันอาทิตย์ และวันหยุดตลาด หากต้องการเทียบเขตเวลาอื่นในอินโดนีเซีย 09:00 WIB เท่ากับ 10:00 WITA และ 11:00 WIT

## อธิบายศัพท์ที่เกี่ยวข้อง

- **ตลาดหลักทรัพย์อินโดนีเซีย (IDX/BEI):** ผู้ดำเนินการตลาดซื้อขายหุ้นและหลักทรัพย์อื่นในอินโดนีเซีย
- **ตลาดปกติ (Regular market):** ตลาดหลักที่คำสั่งซื้อและขายถูกจับคู่กันในช่วงซื้อขาย
- **ก่อนเปิดตลาด (Pre-opening):** ช่วงก่อนรอบเช้า ใช้ป้อนคำสั่ง ระบบจะรวบรวมและจับคู่ตอนท้ายช่วงเพื่อกำหนดราคาเปิด
- **รอบเช้าและรอบบ่าย (Session I / II):** สองช่วงซื้อขายหลัก ซื้อขายต่อเนื่องโดยเรียงลำดับตามราคาและเวลา
- **พักการซื้อขาย:** ช่วงหยุดระหว่างรอบเช้าและรอบบ่าย วันศุกร์พักนานกว่าวันอื่น
- **ก่อนปิดตลาด (Pre-closing):** ช่วงท้ายวันสำหรับป้อนคำสั่งที่ใช้กำหนดราคาปิด
- **Random closing:** การปิดแบบสุ่มเวลาในนาทีสุดท้ายของช่วงก่อนปิดตลาด เพื่อลดโอกาสชี้นำราคาปิด
- **ช่วงห้ามยกเลิกคำสั่ง (Non-cancellation period):** ช่วงท้ายของก่อนเปิดตลาด (เริ่ม 08:56) และก่อนปิดตลาด (เริ่ม 15:56) ที่คำสั่งซึ่งป้อนไปแล้วแก้ไขหรือยกเลิกไม่ได้ แต่ยังป้อนคำสั่งใหม่ได้
- **หลังปิดตลาด (Post-trading):** ช่วงหลังปิดตลาดที่ใช้งานด้านการชำระราคาและงานธุรการเป็นหลัก ไม่ใช่การซื้อขายปกติ
- **วันทำการ:** วันที่ตลาดเปิด คือวันจันทร์ถึงศุกร์ที่ไม่ใช่วันหยุดตลาด
- **วันหยุดตลาด:** วันที่ตลาดปิด ตามวันหยุดนักขัตฤกษ์ วันหยุดพิเศษ และวันที่ IDX กำหนด เช่น 31 ธันวาคม
- **วันหยุดพิเศษ (Cuti Bersama):** วันหยุดเพิ่มเติมที่รัฐบาลอินโดนีเซียประกาศ หลายวันเป็นวันหยุดตลาดด้วย
- **WIB, WITA, WIT:** เขตเวลาอินโดนีเซียภาคตะวันตก (UTC+7) ภาคกลาง (UTC+8) และภาคตะวันออก (UTC+9) ตารางเวลาของ IDX ใช้ WIB
- **สถานะแบบเรียลไทม์:** คำนวณจากนาฬิกาอุปกรณ์ของคุณและตารางเวลาในเครื่องมือนี้ ไม่ใช่ข้อมูลราคาจากตลาด
- **การปิดกะทันหัน:** การหยุดซื้อขายนอกปฏิทิน เช่น ระบบขัดข้องหรือคำสั่งของหน่วยงานกำกับ เครื่องมือนี้ตรวจจับไม่ได้

## คำถามที่พบบ่อย

**ตลาดหุ้นอินโดนีเซียเปิดกี่โมงตามเวลาไทย?**
รอบเช้าเริ่ม 09:00 น. ตามเวลาไทย (เท่ากับ 09:00 WIB เพราะอยู่ใน UTC+7 เหมือนกัน) โดยมีช่วงก่อนเปิดตลาดตั้งแต่ 08:45 น.

**ตลาดหุ้นอินโดนีเซียปิดกี่โมง?**
รอบบ่ายสิ้นสุด 15:49 น. จากนั้นเป็นช่วงก่อนปิดตลาดถึง 15:59 น. และช่วงหลังปิดตลาดถึง 16:15 น.

**ทำไมเวลาวันศุกร์ไม่เหมือนวันอื่น?**
วันศุกร์รอบเช้าจบเร็วที่ 11:30 น. และรอบบ่ายเริ่ม 14:00 น. ทำให้พักนานกว่าวันจันทร์–พฤหัสบดี

**ตลาดหุ้นอินโดนีเซียเปิดวันเสาร์และวันอาทิตย์หรือไม่?**
ไม่เปิด ตลาดปกติซื้อขายวันจันทร์ถึงศุกร์ ยกเว้นวันหยุดตลาด

**เวลาทำการเปลี่ยนในช่วงเดือนรอมฎอนหรือไม่?**
IDX อาจปรับเวลาในบางช่วง โดยประกาศอย่างเป็นทางการที่ idx.co.id ควรตรวจสอบประกาศล่าสุดก่อนซื้อขาย

## หมายเหตุและแหล่งข้อมูล

ตารางอ้างอิงข้อมูลเวลาและกลไกการซื้อขายและปฏิทินวันหยุดตลาดของตลาดหลักทรัพย์อินโดนีเซีย (idx.co.id) ตรวจสอบล่าสุดเมื่อ 2 ธันวาคม 2569 (ค.ศ. 2026) เครื่องมือนี้ให้ข้อมูลทั่วไป ไม่ใช่คำแนะนำการลงทุน ตารางอาจเปลี่ยนแปลงได้ โปรดยืนยันกับแหล่งทางการหรือโบรกเกอร์ของคุณก่อนตัดสินใจ

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[
{"@type":"Question","name":"ตลาดหุ้นอินโดนีเซียเปิดกี่โมงตามเวลาไทย?","acceptedAnswer":{"@type":"Answer","text":"รอบเช้าเริ่ม 09:00 น. ตามเวลาไทย เท่ากับ 09:00 WIB เพราะอยู่ใน UTC+7 เหมือนกัน โดยมีช่วงก่อนเปิดตลาดตั้งแต่ 08:45 น."}},
{"@type":"Question","name":"ตลาดหุ้นอินโดนีเซียปิดกี่โมง?","acceptedAnswer":{"@type":"Answer","text":"รอบบ่ายสิ้นสุด 15:49 น. จากนั้นเป็นช่วงก่อนปิดตลาดถึง 15:59 น. และช่วงหลังปิดตลาดถึง 16:15 น."}},
{"@type":"Question","name":"ทำไมเวลาตลาดหุ้นอินโดนีเซียวันศุกร์ไม่เหมือนวันอื่น?","acceptedAnswer":{"@type":"Answer","text":"วันศุกร์รอบเช้าจบเวลา 11:30 น. และรอบบ่ายเริ่ม 14:00 น. ทำให้พักนานกว่าวันจันทร์ถึงพฤหัสบดี"}},
{"@type":"Question","name":"ตลาดหุ้นอินโดนีเซียเปิดวันเสาร์และวันอาทิตย์หรือไม่?","acceptedAnswer":{"@type":"Answer","text":"ไม่เปิด ตลาดปกติซื้อขายวันจันทร์ถึงศุกร์ ยกเว้นวันหยุดตลาด"}}
]}
</script>