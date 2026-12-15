---
title: เวลาเปิดปิดตลาดหุ้นอังกฤษ ออนไลน์ ฟรี
h1: เวลาเปิดปิดตลาดหุ้นอังกฤษ
description: 'ดูเวลาเปิดปิดตลาดหุ้นอังกฤษ (LSE) ออนไลน์ ตามเขตเวลาของคุณ พร้อมสถานะเปิดอยู่หรือปิด นับถอยหลัง วันหยุดตลาด และเวลาเปลี่ยนฤดูกาล ใช้ฟรี ไม่ต้องสมัครสมาชิก'
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-15T07:18:00+07:00'
weight: 219
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิดตลาดหุ้นอังกฤษ
- เวลาเปิดปิดตลาดหุ้นอังกฤษ ออนไลน์
- เวลาและนาฬิกา
---

ตรวจสอบว่าตลาดหลักทรัพย์ลอนดอน (London Stock Exchange: LSE) ตอนนี้เปิดหรือปิด พร้อมแปลงช่วงซื้อขายเป็นเขตเวลาของคุณ นับถอยหลังก่อนเปิดและปิด ดูช่วงที่ซ้อนกับตลาดนิวยอร์ก และเช็กวันหยุดธนาคารของอังกฤษได้ในที่เดียว

<style>
.lse-app{max-width:900px;margin:1rem 0;line-height:1.5}
.lse-app *{box-sizing:border-box}
.lse-card{border:1px solid rgba(127,127,127,.3);border-radius:12px;padding:14px 16px;margin:0 0 12px;background:rgba(127,127,127,.06)}
.lse-app .lse-h{font-size:1.15rem;margin:0 0 8px;padding:0}
.lse-hero{text-align:center;padding:22px 16px}
.lse-badge{display:inline-block;padding:6px 20px;border-radius:999px;color:#fff;font-weight:700;font-size:1.3rem;background:#6b7280}
.lse-badge.open{background:#16a34a}
.lse-badge.closed{background:#dc2626}
.lse-badge.auction{background:#d97706}
.lse-reason{margin-top:8px;opacity:.85}
.lse-count{margin-top:12px}
.lse-count strong{display:block;font-size:2.4rem;font-variant-numeric:tabular-nums}
.lse-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:12px;margin-bottom:12px}
.lse-grid .lse-card{margin:0;text-align:center}
.lse-cap{font-size:.9rem;opacity:.8}
.lse-big{font-size:2.4rem;font-weight:700;font-variant-numeric:tabular-nums}
.lse-sub,.lse-note{font-size:.85rem;opacity:.75}
.lse-ctl{display:flex;flex-wrap:wrap;gap:10px 16px;align-items:center}
.lse-app select,.lse-app button{font:inherit;padding:6px 10px;border-radius:8px;border:1px solid rgba(127,127,127,.5);background:Canvas;color:CanvasText}
.lse-app button{cursor:pointer}
.lse-scroll{overflow-x:auto}
.lse-table{width:100%;border-collapse:collapse}
.lse-table th,.lse-table td{padding:8px 10px;border-bottom:1px solid rgba(127,127,127,.25);text-align:left;white-space:nowrap}
.lse-table small{opacity:.7}
.lse-past{opacity:.45}
.lse-tl{position:relative;margin:8px 0 4px}
.lse-rl{font-size:.8rem;opacity:.75;margin-bottom:2px}
.lse-row{position:relative;height:22px;border-radius:6px;background:rgba(127,127,127,.18);margin-bottom:8px;overflow:hidden}
.lse-row i{position:absolute;top:0;bottom:0;display:block}
.lse-c{background:#16a34a}
.lse-a{background:#d97706}
.lse-p{background:#94a3b8}
.lse-n{background:#2563eb}
.lse-now{position:absolute;top:0;bottom:0;width:2px;background:#dc2626;z-index:2;display:none}
.lse-ticks{display:flex;justify-content:space-between;font-size:.75rem;opacity:.7}
.lse-legend{margin-top:8px;font-size:.85rem}
.lse-legend span{display:inline-block;margin-right:14px}
.lse-legend b{display:inline-block;width:12px;height:12px;border-radius:3px;margin-right:5px;vertical-align:-1px}
</style>

<div id="lse-app" class="lse-app"><noscript>ต้องเปิด JavaScript เพื่อใช้เครื่องมือนี้ หรือดูตารางเวลาด้านล่างแทนได้</noscript></div>

<script>
(function () {
  'use strict';
  var root = document.getElementById('lse-app');
  if (!root || typeof Intl === 'undefined' || !Intl.DateTimeFormat.prototype.formatToParts) { return; }
  var LON = 'Europe/London';
  var NYC = 'America/New_York';
  var DAY = 86400000;
  var HOL = {
    '2026-01-01': 'วันขึ้นปีใหม่',
    '2026-04-03': 'กู๊ดฟรายเดย์',
    '2026-04-06': 'อีสเตอร์มันเดย์',
    '2026-05-04': 'วันหยุดธนาคารต้นเดือนพฤษภาคม',
    '2026-05-25': 'วันหยุดธนาคารฤดูใบไม้ผลิ',
    '2026-08-31': 'วันหยุดธนาคารฤดูร้อน',
    '2026-12-25': 'วันคริสต์มาส',
    '2026-12-28': 'วันบ็อกซิ่งเดย์ (หยุดชดเชย)',
    '2027-01-01': 'วันขึ้นปีใหม่',
    '2027-03-26': 'กู๊ดฟรายเดย์',
    '2027-03-29': 'อีสเตอร์มันเดย์',
    '2027-05-03': 'วันหยุดธนาคารต้นเดือนพฤษภาคม',
    '2027-05-31': 'วันหยุดธนาคารฤดูใบไม้ผลิ',
    '2027-08-30': 'วันหยุดธนาคารฤดูร้อน',
    '2027-12-27': 'วันคริสต์มาส (หยุดชดเชย)',
    '2027-12-28': 'วันบ็อกซิ่งเดย์ (หยุดชดเชย)',
    '2028-01-03': 'วันขึ้นปีใหม่ (หยุดชดเชย)',
    '2028-04-14': 'กู๊ดฟรายเดย์',
    '2028-04-17': 'อีสเตอร์มันเดย์',
    '2028-05-01': 'วันหยุดธนาคารต้นเดือนพฤษภาคม',
    '2028-05-29': 'วันหยุดธนาคารฤดูใบไม้ผลิ',
    '2028-08-28': 'วันหยุดธนาคารฤดูร้อน',
    '2028-12-25': 'วันคริสต์มาส',
    '2028-12-26': 'วันบ็อกซิ่งเดย์'
  };
  var TZS = [
    ['Asia/Bangkok', 'กรุงเทพฯ'], ['Asia/Jakarta', 'จาการ์ตา'], ['Asia/Ho_Chi_Minh', 'โฮจิมินห์'],
    ['Asia/Singapore', 'สิงคโปร์'], ['Asia/Kuala_Lumpur', 'กัวลาลัมเปอร์'], ['Asia/Manila', 'มะนิลา'],
    ['Asia/Hong_Kong', 'ฮ่องกง'], ['Asia/Shanghai', 'ปักกิ่ง/เซี่ยงไฮ้'], ['Asia/Taipei', 'ไทเป'],
    ['Asia/Tokyo', 'โตเกียว'], ['Asia/Seoul', 'โซล'], ['Asia/Kolkata', 'อินเดีย'], ['Asia/Dubai', 'ดูไบ'],
    ['Europe/London', 'ลอนดอน'], ['Europe/Paris', 'ปารีส/เบอร์ลิน'], ['America/New_York', 'นิวยอร์ก'],
    ['America/Chicago', 'ชิคาโก'], ['America/Los_Angeles', 'ลอสแอนเจลิส'], ['Australia/Sydney', 'ซิดนีย์'],
    ['Pacific/Auckland', 'โอ๊คแลนด์'], ['UTC', 'UTC']
  ];
  var CLS = { pre: 'lse-p', oa: 'lse-a', cont: 'lse-c', ca: 'lse-a' };
  var LBL = {
    pre: ['ช่วงก่อนเปิดตลาด', 'auction'],
    oa: ['ประมูลเปิดตลาด', 'auction'],
    cont: ['ตลาดเปิดอยู่', 'open'],
    ca: ['ประมูลปิดตลาด', 'auction'],
    closed: ['ตลาดปิดอยู่', 'closed']
  };
  var CNT = { open: 'เปิดซื้อขายต่อเนื่องในอีก', close: 'ปิดซื้อขายต่อเนื่องในอีก', end: 'ตลาดปิดสมบูรณ์ในอีก' };
  var state = { tz: 'Asia/Bangkok', year: 2026, noti: false, winStart: 0, renderKey: '', lastNoti: '' };
  var fmtCache = {};
  var thFmt;
  try {
    thFmt = new Intl.DateTimeFormat('th-TH-u-ca-gregory', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric', timeZone: 'UTC' });
  } catch (e0) {
    thFmt = new Intl.DateTimeFormat('en-GB', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric', timeZone: 'UTC' });
  }

  function el(id) { return document.getElementById(id); }
  function load(k) { try { return window.localStorage.getItem(k); } catch (e) { return null; } }
  function save(k, v) { try { window.localStorage.setItem(k, v); } catch (e) { } }
  function validTz(tz) { try { new Intl.DateTimeFormat('en-GB', { timeZone: tz }); return true; } catch (e) { return false; } }
  function two(n) { return (n < 10 ? '0' : '') + n; }
  function key(y, mo, d) { return y + '-' + two(mo) + '-' + two(d); }
  function dow(y, mo, d) { return new Date(Date.UTC(y, mo - 1, d)).getUTCDay(); }
  function addDays(y, mo, d, n) {
    var t = new Date(Date.UTC(y, mo - 1, d + n));
    return { y: t.getUTCFullYear(), mo: t.getUTCMonth() + 1, d: t.getUTCDate() };
  }
  function dateTH(y, mo, d) { return thFmt.format(new Date(Date.UTC(y, mo - 1, d))); }

  function parts(ts, tz) {
    var f = fmtCache[tz];
    if (!f) {
      f = new Intl.DateTimeFormat('en-GB', { timeZone: tz, hourCycle: 'h23', year: 'numeric', month: 'numeric', day: 'numeric', hour: 'numeric', minute: 'numeric', second: 'numeric' });
      fmtCache[tz] = f;
    }
    var arr = f.formatToParts(new Date(ts));
    var o = {};
    for (var i = 0; i < arr.length; i++) { o[arr[i].type] = arr[i].value; }
    return { y: +o.year, mo: +o.month, d: +o.day, h: (+o.hour) % 24, mi: +o.minute, s: +o.second };
  }
  function offsetMin(ts, tz) {
    var p = parts(ts, tz);
    var base = ts - (((ts % 1000) + 1000) % 1000);
    return Math.round((Date.UTC(p.y, p.mo - 1, p.d, p.h, p.mi, p.s) - base) / 60000);
  }
  function toInstant(tz, y, mo, d, h, mi) {
    var guess = Date.UTC(y, mo - 1, d, h, mi, 0);
    var off = offsetMin(guess, tz);
    var t = guess - off * 60000;
    var off2 = offsetMin(t, tz);
    if (off2 !== off) { t = guess - off2 * 60000; }
    return t;
  }
  function utcLabel(tz, ts) {
    var m = offsetMin(ts, tz);
    var sign = m < 0 ? '-' : '+';
    m = Math.abs(m);
    var h = Math.floor(m / 60), r = m % 60;
    return 'UTC' + sign + h + (r ? ':' + two(r) : '');
  }
  function hm(ts, tz) { var p = parts(ts, tz); return two(p.h) + ':' + two(p.mi); }
  function dayDiff(ts, tz, r) {
    var p = parts(ts, tz);
    return Math.round((Date.UTC(p.y, p.mo - 1, p.d) - Date.UTC(r.y, r.mo - 1, r.d)) / DAY);
  }
  function tl(ts, tz, r) {
    var df = dayDiff(ts, tz, r);
    return hm(ts, tz) + (df !== 0 ? ' <small>(' + (df > 0 ? '+' : '') + df + ' วัน)</small>' : '');
  }
  function fmtDur(ms) {
    if (ms < 0) { ms = 0; }
    var s = Math.floor(ms / 1000);
    var d = Math.floor(s / 86400); s -= d * 86400;
    var h = Math.floor(s / 3600); s -= h * 3600;
    var m = Math.floor(s / 60); s -= m * 60;
    return (d > 0 ? d + ' วัน ' : '') + two(h) + ':' + two(m) + ':' + two(s);
  }
  function overlap(s, e, ws, we) {
    var a = Math.max(s, ws), b = Math.min(e, we);
    return b > a ? [a, b] : null;
  }
  function seg(cls, a, b, ws) {
    var l = (a - ws) / DAY * 100, w = (b - a) / DAY * 100;
    return '<i class="' + cls + '" style="left:' + l.toFixed(3) + '%;width:' + w.toFixed(3) + '%"></i>';
  }

  function isTrading(y, mo, d) {
    var w = dow(y, mo, d);
    return w > 0 && w < 6 && !HOL[key(y, mo, d)];
  }
  function isEarly(y, mo, d) { return mo === 12 && (d === 24 || d === 31) && isTrading(y, mo, d); }
  function sess(y, mo, d) {
    var early = isEarly(y, mo, d);
    var ce = early ? [12, 30] : [16, 30];
    var cae = early ? [12, 35] : [16, 35];
    var defs = [
      ['pre', 'ช่วงรับคำสั่งก่อนเปิด (Pre-open)', [5, 5], [7, 50]],
      ['oa', 'ประมูลเปิดตลาด (Opening Auction)', [7, 50], [8, 0]],
      ['cont', 'ซื้อขายต่อเนื่อง (Continuous Trading)', [8, 0], ce],
      ['ca', 'ประมูลปิดตลาด (Closing Auction)', ce, cae]
    ];
    var out = [];
    for (var i = 0; i < defs.length; i++) {
      out.push({
        id: defs[i][0],
        name: defs[i][1],
        s: toInstant(LON, y, mo, d, defs[i][2][0], defs[i][2][1]),
        e: toInstant(LON, y, mo, d, defs[i][3][0], defs[i][3][1])
      });
    }
    return out;
  }
  function nextOpen(now) {
    var lp = parts(now, LON);
    for (var i = 0; i < 20; i++) {
      var dd = addDays(lp.y, lp.mo, lp.d, i);
      if (isTrading(dd.y, dd.mo, dd.d)) {
        var t = toInstant(LON, dd.y, dd.mo, dd.d, 8, 0);
        if (t > now) { return t; }
      }
    }
    return now;
  }
  function refDay(now) {
    var lp = parts(now, LON);
    for (var i = 0; i < 20; i++) {
      var dd = addDays(lp.y, lp.mo, lp.d, i);
      if (isTrading(dd.y, dd.mo, dd.d)) {
        var ss = sess(dd.y, dd.mo, dd.d);
        if (now < ss[3].e) { return { y: dd.y, mo: dd.mo, d: dd.d, ss: ss, early: isEarly(dd.y, dd.mo, dd.d) }; }
      }
    }
    return null;
  }
  function getStatus(now) {
    var lp = parts(now, LON);
    var res = { state: 'closed', reason: '', target: 0, kind: 'open' };
    if (isTrading(lp.y, lp.mo, lp.d)) {
      var ss = sess(lp.y, lp.mo, lp.d);
      for (var i = 0; i < ss.length; i++) {
        if (now >= ss[i].s && now < ss[i].e) {
          res.state = ss[i].id;
          if (ss[i].id === 'cont') { res.target = ss[i].e; res.kind = 'close'; }
          else if (ss[i].id === 'ca') { res.target = ss[i].e; res.kind = 'end'; }
          else { res.target = ss[2].s; res.kind = 'open'; }
          return res;
        }
      }
      res.reason = 'นอกเวลาทำการของตลาด';
    } else {
      var hk = key(lp.y, lp.mo, lp.d);
      res.reason = HOL[hk] ? 'วันหยุดธนาคารของอังกฤษ: ' + HOL[hk] : 'วันหยุดสุดสัปดาห์';
    }
    res.target = nextOpen(now);
    res.kind = 'open';
    return res;
  }
  function reasonText(st) {
    if (st.state === 'cont') { return 'กำลังซื้อขายต่อเนื่อง จนถึง ' + hm(st.target, LON) + ' น. เวลาลอนดอน'; }
    if (st.state === 'ca') { return 'กำลังกำหนดราคาปิดตลาด'; }
    if (st.state === 'pre' || st.state === 'oa') { return 'กำลังรับคำสั่งก่อนเปิดตลาด ยังไม่เริ่มซื้อขายต่อเนื่อง'; }
    return st.reason;
  }

  function renderSessions(now) {
    var r = refDay(now);
    var wrap = el('lse-sessions');
    var note = el('lse-day-note');
    if (!r) { wrap.innerHTML = ''; note.textContent = 'ไม่พบวันทำการถัดไปในปฏิทินที่มี'; return; }
    var h = '<table class="lse-table"><thead><tr><th>ช่วงซื้อขาย</th><th>เวลาลอนดอน</th><th>เวลาของคุณ</th></tr></thead><tbody>';
    for (var i = 0; i < r.ss.length; i++) {
      var s = r.ss[i];
      h += '<tr><td>' + s.name + '</td><td>' + hm(s.s, LON) + ' – ' + hm(s.e, LON) + '</td><td>' + tl(s.s, state.tz, r) + ' – ' + tl(s.e, state.tz, r) + '</td></tr>';
    }
    wrap.innerHTML = h + '</tbody></table>';
    note.textContent = 'วันทำการที่แสดง: ' + dateTH(r.y, r.mo, r.d) + ' (ตามวันที่ลอนดอน)' + (r.early ? ' • วันนี้ตลาดปิดก่อนเวลา' : '');
  }

  function renderTimeline(now) {
    var up = parts(now, state.tz);
    var ws = toInstant(state.tz, up.y, up.mo, up.d, 0, 0);
    var we = ws + DAY;
    state.winStart = ws;
    var a = '', b = '', i, j, dd, ov, ss, w;
    var lp = parts(ws, LON);
    for (i = -1; i <= 1; i++) {
      dd = addDays(lp.y, lp.mo, lp.d, i);
      if (isTrading(dd.y, dd.mo, dd.d)) {
        ss = sess(dd.y, dd.mo, dd.d);
        for (j = 0; j < ss.length; j++) {
          ov = overlap(ss[j].s, ss[j].e, ws, we);
          if (ov) { a += seg(CLS[ss[j].id], ov[0], ov[1], ws); }
        }
      }
    }
    var np = parts(ws, NYC);
    for (i = -1; i <= 1; i++) {
      dd = addDays(np.y, np.mo, np.d, i);
      w = dow(dd.y, dd.mo, dd.d);
      if (w > 0 && w < 6) {
        ov = overlap(toInstant(NYC, dd.y, dd.mo, dd.d, 9, 30), toInstant(NYC, dd.y, dd.mo, dd.d, 16, 0), ws, we);
        if (ov) { b += seg('lse-n', ov[0], ov[1], ws); }
      }
    }
    el('lse-row-lse').innerHTML = a;
    el('lse-row-nyse').innerHTML = b;
    el('lse-tl-title').textContent = 'วันที่ ' + dateTH(up.y, up.mo, up.d) + ' (ตามเวลาของคุณ)';
  }

  function renderOverlap(now) {
    var r = refDay(now);
    var box = el('lse-overlap');
    if (!r) { box.textContent = ''; return; }
    var c = r.ss[2];
    var ns = toInstant(NYC, r.y, r.mo, r.d, 9, 30);
    var ne = toInstant(NYC, r.y, r.mo, r.d, 16, 0);
    var ov = overlap(c.s, c.e, ns, ne);
    var h = '<p>วันที่ ' + dateTH(r.y, r.mo, r.d) + ': ';
    if (ov) {
      var mins = Math.round((ov[1] - ov[0]) / 60000);
      h += 'ตลาดลอนดอนและนิวยอร์กเปิดพร้อมกัน <strong>' + tl(ov[0], state.tz, r) + ' – ' + tl(ov[1], state.tz, r) + '</strong> ตามเวลาของคุณ (' + Math.floor(mins / 60) + ' ชม. ' + (mins % 60) + ' นาที)';
    } else {
      h += 'ไม่มีช่วงที่สองตลาดเปิดซื้อขายพร้อมกัน (เช่น วันที่ตลาดอังกฤษปิดก่อนเวลา)';
    }
    box.innerHTML = h + '</p><p class="lse-note">คำนวณจากเวลาปกติของ NYSE 09:30–16:00 น. (เวลานิวยอร์ก) ไม่รวมวันหยุดของสหรัฐฯ</p>';
  }

  function lastSunday(y, m) {
    var last = new Date(Date.UTC(y, m, 0)).getUTCDate();
    return last - new Date(Date.UTC(y, m - 1, last)).getUTCDay();
  }
  function renderDst(now) {
    var box = el('lse-dst');
    var y = parts(now, LON).y, nx = null, yy;
    for (yy = y; yy <= y + 1 && !nx; yy++) {
      var dm = lastSunday(yy, 3), dn = lastSunday(yy, 10);
      var tm = Date.UTC(yy, 2, dm, 1), tn = Date.UTC(yy, 9, dn, 1);
      if (tm > now) { nx = { t: tm, y: yy, mo: 3, d: dm, toBst: true }; }
      else if (tn > now) { nx = { t: tn, y: yy, mo: 10, d: dn, toBst: false }; }
    }
    if (!nx) { box.textContent = ''; return; }
    var days = Math.ceil((nx.t - now) / DAY);
    var before = addDays(nx.y, nx.mo, nx.d, -2);
    var after = addDays(nx.y, nx.mo, nx.d, 1);
    var A = tl(toInstant(LON, before.y, before.mo, before.d, 8, 0), state.tz, before);
    var B = tl(toInstant(LON, after.y, after.mo, after.d, 8, 0), state.tz, after);
    box.innerHTML =
      '<p><strong>การเปลี่ยนเวลาครั้งถัดไป:</strong> ' + dateTH(nx.y, nx.mo, nx.d) + ' เวลา 01:00 UTC (อีกประมาณ ' + days + ' วัน)</p>' +
      '<p>' + (nx.toBst ? 'นาฬิกาอังกฤษเดินหน้า 1 ชั่วโมง จาก GMT เป็น BST (UTC+1)' : 'นาฬิกาอังกฤษถอยหลัง 1 ชั่วโมง จาก BST กลับเป็น GMT (UTC+0)') + '</p>' +
      '<p>เวลาเปิดซื้อขาย 08:00 น. ของลอนดอน ตรงกับ <strong>' + A + '</strong> ก่อนเปลี่ยน และ <strong>' + B + '</strong> หลังเปลี่ยน (ตามเวลาของคุณ)' + (A === B ? ' – ไม่เปลี่ยนสำหรับเขตเวลานี้' : '') + '</p>';
  }

  function holList(year) {
    var out = [];
    var ks = Object.keys(HOL);
    for (var i = 0; i < ks.length; i++) {
      if (ks[i].indexOf(year + '-') === 0) { out.push({ k: ks[i], name: HOL[ks[i]], early: false }); }
    }
    if (isEarly(year, 12, 24)) { out.push({ k: year + '-12-24', name: 'วันคริสต์มาสอีฟ', early: true }); }
    if (isEarly(year, 12, 31)) { out.push({ k: year + '-12-31', name: 'วันสิ้นปี', early: true }); }
    out.sort(function (a, b) { return a.k < b.k ? -1 : (a.k > b.k ? 1 : 0); });
    return out;
  }
  function renderHolidays(now) {
    var lp = parts(now, LON);
    var today = Date.UTC(lp.y, lp.mo - 1, lp.d);
    var list = holList(state.year);
    var h = '<table class="lse-table"><thead><tr><th>วันที่</th><th>วันหยุด</th><th>การปิดทำการ</th><th>สถานะ</th></tr></thead><tbody>';
    for (var i = 0; i < list.length; i++) {
      var it = list[i];
      var a = it.k.split('-');
      var df = Math.round((Date.UTC(+a[0], +a[1] - 1, +a[2]) - today) / DAY);
      var stx = df < 0 ? 'ผ่านแล้ว' : (df === 0 ? 'วันนี้' : 'อีก ' + df + ' วัน');
      h += '<tr' + (df < 0 ? ' class="lse-past"' : '') + '><td>' + dateTH(+a[0], +a[1], +a[2]) + '</td><td>' + it.name + '</td><td>' + (it.early ? 'ปิดก่อนเวลา 12:30 น. (เวลาลอนดอน)' : 'ปิดทั้งวัน') + '</td><td>' + stx + '</td></tr>';
    }
    el('lse-hol').innerHTML = h + '</tbody></table>';
  }

  function renderStatic(now) {
    renderSessions(now);
    renderTimeline(now);
    renderOverlap(now);
    renderDst(now);
    renderHolidays(now);
  }

  function icsDate(y, mo, d) { return y + two(mo) + two(d); }
  function downloadIcs() {
    var L = ['BEGIN:VCALENDAR', 'VERSION:2.0', 'PRODID:-//LSE Trading Hours//TH', 'CALSCALE:GREGORIAN', 'METHOD:PUBLISH', 'X-WR-CALNAME:LSE Holidays'];
    var nd = new Date();
    var stamp = nd.getUTCFullYear() + two(nd.getUTCMonth() + 1) + two(nd.getUTCDate()) + 'T' + two(nd.getUTCHours()) + two(nd.getUTCMinutes()) + two(nd.getUTCSeconds()) + 'Z';
    for (var y = 2026; y <= 2028; y++) {
      var list = holList(y);
      for (var i = 0; i < list.length; i++) {
        var a = list[i].k.split('-');
        var y0 = +a[0], m0 = +a[1], d0 = +a[2];
        var nx = addDays(y0, m0, d0, 1);
        L.push('BEGIN:VEVENT');
        L.push('UID:lse-' + list[i].k + '@lse-hours');
        L.push('DTSTAMP:' + stamp);
        L.push('DTSTART;VALUE=DATE:' + icsDate(y0, m0, d0));
        L.push('DTEND;VALUE=DATE:' + icsDate(nx.y, nx.mo, nx.d));
        L.push('SUMMARY:' + (list[i].early ? 'LSE ปิดก่อนเวลา 12:30 - ' : 'LSE ปิดทำการ - ') + list[i].name);
        L.push('TRANSP:TRANSPARENT');
        L.push('END:VEVENT');
      }
    }
    L.push('END:VCALENDAR');
    var blob = new Blob([L.join('\r\n')], { type: 'text/calendar;charset=utf-8' });
    var url = URL.createObjectURL(blob);
    var link = document.createElement('a');
    link.href = url;
    link.download = 'lse-holidays-2026-2028.ics';
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
    setTimeout(function () { URL.revokeObjectURL(url); }, 1000);
  }

  function notify(st, now) {
    if (!state.noti || !('Notification' in window) || Notification.permission !== 'granted') { return; }
    if (st.kind !== 'open' && st.kind !== 'close') { return; }
    var left = st.target - now;
    var nk = st.kind + st.target;
    if (left > 0 && left <= 900000 && state.lastNoti !== nk) {
      state.lastNoti = nk;
      try {
        new Notification(st.kind === 'open' ? 'LSE ใกล้เปิดซื้อขาย' : 'LSE ใกล้ปิดซื้อขาย', { body: 'อีกประมาณ ' + Math.ceil(left / 60000) + ' นาที (' + hm(st.target, LON) + ' น. เวลาลอนดอน)' });
      } catch (e) { }
    }
  }

  function tick() {
    var now = Date.now();
    var st = getStatus(now);
    var lp = parts(now, LON);
    var mp = parts(now, state.tz);
    var rk = state.tz + '|' + key(lp.y, lp.mo, lp.d) + '|' + key(mp.y, mp.mo, mp.d) + '|' + st.state;
    if (rk !== state.renderKey) { state.renderKey = rk; renderStatic(now); }
    var lb = LBL[st.state];
    var badge = el('lse-badge');
    badge.textContent = lb[0];
    badge.className = 'lse-badge ' + lb[1];
    el('lse-reason').textContent = reasonText(st);
    el('lse-count-label').textContent = CNT[st.kind];
    el('lse-count').textContent = fmtDur(st.target - now);
    var tp = parts(st.target, state.tz);
    el('lse-count-at').textContent = 'ตรงกับ ' + dateTH(tp.y, tp.mo, tp.d) + ' เวลา ' + two(tp.h) + ':' + two(tp.mi) + ' น. (เวลาของคุณ)';
    el('lse-lon-time').textContent = two(lp.h) + ':' + two(lp.mi) + ':' + two(lp.s);
    el('lse-lon-abbr').textContent = offsetMin(now, LON) === 0 ? 'GMT' : 'BST';
    el('lse-lon-date').textContent = dateTH(lp.y, lp.mo, lp.d);
    el('lse-me-time').textContent = two(mp.h) + ':' + two(mp.mi) + ':' + two(mp.s);
    el('lse-me-abbr').textContent = utcLabel(state.tz, now);
    el('lse-me-date').textContent = dateTH(mp.y, mp.mo, mp.d);
    var pct = (now - state.winStart) / DAY * 100;
    var mk = el('lse-now');
    if (pct < 0 || pct > 100) { mk.style.display = 'none'; }
    else { mk.style.display = 'block'; mk.style.left = pct.toFixed(3) + '%'; }
    notify(st, now);
  }

  function initTz() {
    var saved = load('lse_tz');
    var br = '';
    try { br = Intl.DateTimeFormat().resolvedOptions().timeZone || ''; } catch (e) { br = ''; }
    if (saved && validTz(saved)) { return saved; }
    if (br && validTz(br)) { return br; }
    return 'Asia/Bangkok';
  }
  function buildTzSelect() {
    var sel = el('lse-tz');
    var now = Date.now();
    var list = [], found = false, i, o;
    for (i = 0; i < TZS.length; i++) {
      if (validTz(TZS[i][0])) { list.push(TZS[i]); }
      if (TZS[i][0] === state.tz) { found = true; }
    }
    if (!found) { list.unshift([state.tz, state.tz]); }
    for (i = 0; i < list.length; i++) {
      o = document.createElement('option');
      o.value = list[i][0];
      o.textContent = list[i][1] + ' (' + utcLabel(list[i][0], now) + ')';
      if (list[i][0] === state.tz) { o.selected = true; }
      sel.appendChild(o);
    }
  }

  root.innerHTML =
    '<div class="lse-card lse-hero">' +
      '<div class="lse-badge" id="lse-badge">กำลังโหลด…</div>' +
      '<div class="lse-reason" id="lse-reason"></div>' +
      '<div class="lse-count"><span id="lse-count-label"></span><strong id="lse-count">--:--:--</strong>' +
      '<span class="lse-sub" id="lse-count-at"></span></div>' +
    '</div>' +
    '<div class="lse-grid">' +
      '<div class="lse-card"><div class="lse-cap">เวลาลอนดอน <span id="lse-lon-abbr"></span></div><div class="lse-big" id="lse-lon-time">--:--:--</div><div class="lse-sub" id="lse-lon-date"></div></div>' +
      '<div class="lse-card"><div class="lse-cap">เวลาของคุณ <span id="lse-me-abbr"></span></div><div class="lse-big" id="lse-me-time">--:--:--</div><div class="lse-sub" id="lse-me-date"></div></div>' +
    '</div>' +
    '<div class="lse-card">' +
      '<div class="lse-ctl">' +
        '<label for="lse-tz"><strong>เขตเวลาของคุณ</strong></label><select id="lse-tz"></select>' +
        '<label><input type="checkbox" id="lse-noti"> แจ้งเตือนก่อนเปิด/ปิด 15 นาที</label>' +
      '</div>' +
      '<div class="lse-note" id="lse-noti-msg">การแจ้งเตือนทำงานเฉพาะตอนเปิดหน้านี้ค้างไว้</div>' +
    '</div>' +
    '<div class="lse-card"><h2 class="lse-h">ช่วงซื้อขายตามเวลาของคุณ</h2><div class="lse-note" id="lse-day-note"></div><div class="lse-scroll" id="lse-sessions"></div></div>' +
    '<div class="lse-card"><h2 class="lse-h">ไทม์ไลน์ 24 ชั่วโมง</h2><div class="lse-note" id="lse-tl-title"></div>' +
      '<div class="lse-tl" id="lse-tl">' +
        '<div class="lse-rl">LSE (ลอนดอน)</div><div class="lse-row" id="lse-row-lse"></div>' +
        '<div class="lse-rl">NYSE (นิวยอร์ก)</div><div class="lse-row" id="lse-row-nyse"></div>' +
        '<div class="lse-now" id="lse-now"></div>' +
      '</div>' +
      '<div class="lse-ticks"><span>00:00</span><span>06:00</span><span>12:00</span><span>18:00</span><span>24:00</span></div>' +
      '<div class="lse-legend"><span><b class="lse-c"></b>ซื้อขายต่อเนื่อง</span><span><b class="lse-a"></b>ประมูลเปิด/ปิด</span><span><b class="lse-p"></b>ก่อนเปิด</span><span><b class="lse-n"></b>NYSE เวลาปกติ</span></div>' +
    '</div>' +
    '<div class="lse-card"><h2 class="lse-h">ช่วงที่ลอนดอนและนิวยอร์กเปิดพร้อมกัน</h2><div id="lse-overlap"></div></div>' +
    '<div class="lse-card"><h2 class="lse-h">เวลาเปลี่ยนเมื่อไร (DST)</h2><div id="lse-dst"></div></div>' +
    '<div class="lse-card"><h2 class="lse-h">วันหยุดและวันปิดก่อนเวลา</h2>' +
      '<div class="lse-ctl"><label for="lse-year">ปี</label><select id="lse-year"></select><button type="button" id="lse-ics">ดาวน์โหลดปฏิทิน (.ics)</button></div>' +
      '<div class="lse-scroll" id="lse-hol"></div>' +
      '<div class="lse-note">ไม่รวมวันหยุดพิเศษที่ประกาศเพิ่มและการปิดฉุกเฉิน ข้อมูลในเครื่องมือครอบคลุมถึงปี 2028</div>' +
    '</div>';

  state.tz = initTz();
  var cy = parts(Date.now(), LON).y;
  state.year = cy < 2026 ? 2026 : (cy > 2028 ? 2028 : cy);
  state.noti = load('lse_noti') === '1' && ('Notification' in window) && Notification.permission === 'granted';
  buildTzSelect();
  var ysel = el('lse-year');
  for (var yy = 2026; yy <= 2028; yy++) {
    var yo = document.createElement('option');
    yo.value = String(yy);
    yo.textContent = String(yy);
    if (yy === state.year) { yo.selected = true; }
    ysel.appendChild(yo);
  }
  var notiBox = el('lse-noti');
  notiBox.checked = state.noti;

  el('lse-tz').addEventListener('change', function () {
    state.tz = this.value;
    save('lse_tz', state.tz);
    state.renderKey = '';
    tick();
  });
  ysel.addEventListener('change', function () {
    state.year = +this.value;
    renderHolidays(Date.now());
  });
  el('lse-ics').addEventListener('click', downloadIcs);
  notiBox.addEventListener('change', function () {
    var msg = el('lse-noti-msg');
    if (!notiBox.checked) {
      state.noti = false;
      save('lse_noti', '0');
      msg.textContent = 'ปิดการแจ้งเตือนแล้ว';
      return;
    }
    if (!('Notification' in window)) {
      notiBox.checked = false;
      msg.textContent = 'เบราว์เซอร์นี้ไม่รองรับการแจ้งเตือน';
      return;
    }
    var done = function (p) {
      if (p === 'granted') {
        state.noti = true;
        save('lse_noti', '1');
        msg.textContent = 'เปิดการแจ้งเตือนแล้ว (ใช้ได้ขณะเปิดหน้านี้ค้างไว้)';
      } else {
        state.noti = false;
        notiBox.checked = false;
        msg.textContent = 'ยังไม่ได้รับอนุญาต กรุณาอนุญาตการแจ้งเตือนในการตั้งค่าเบราว์เซอร์';
      }
    };
    try {
      var rq = Notification.requestPermission(done);
      if (rq && typeof rq.then === 'function') { rq.then(done); }
    } catch (e) { done('denied'); }
  });

  tick();
  setInterval(tick, 1000);
})();
</script>

## ตารางเวลาเปิดปิดตลาดหุ้นอังกฤษเทียบเวลาไทย

ตลาดหลักทรัพย์ลอนดอนซื้อขายวันจันทร์ถึงวันศุกร์ ไม่มีพักเที่ยง เวลาไทยเป็น UTC+7 และไม่มีเวลาออมแสง ส่วนอังกฤษใช้ GMT ช่วงฤดูหนาว และ BST ช่วงฤดูร้อน เวลาเปิดปิดตามเวลาไทยจึงขยับหนึ่งชั่วโมงปีละสองครั้ง

| ช่วงเวลา | เวลาลอนดอน | เวลาไทย (ฤดูหนาว GMT) | เวลาไทย (ฤดูร้อน BST) |
|---|---|---|---|
| ช่วงรับคำสั่งก่อนเปิด (Pre-open) | 05:05 – 07:50 | 12:05 – 14:50 | 11:05 – 13:50 |
| ประมูลเปิดตลาด (Opening Auction) | 07:50 – 08:00 | 14:50 – 15:00 | 13:50 – 14:00 |
| ซื้อขายต่อเนื่อง (Continuous Trading) | 08:00 – 16:30 | 15:00 – 23:30 | 14:00 – 22:30 |
| ประมูลปิดตลาด (Closing Auction) | 16:30 – 16:35 | 23:30 – 23:35 | 22:30 – 22:35 |

ฤดูร้อน (BST) เริ่มวันอาทิตย์สุดท้ายของเดือนมีนาคม และสิ้นสุดวันอาทิตย์สุดท้ายของเดือนตุลาคม ช่วงก่อนเปิดและช่วงประมูลอ้างอิงตารางทั่วไปของ LSE ซึ่งอาจปรับเปลี่ยนได้ ควรตรวจสอบกับตลาดหรือโบรกเกอร์ก่อนซื้อขายจริง

## วิธีใช้งานเครื่องมือ

1. **ดูสถานะตลาด** ป้ายสีด้านบนบอกว่าตลาดเปิด ปิด หรืออยู่ในช่วงประมูล พร้อมตัวนับถอยหลังไปยังเหตุการณ์ถัดไปและเวลาที่ตรงกันในเขตเวลาของคุณ
2. **เลือกเขตเวลา** เครื่องมือตรวจจับเขตเวลาจากเบราว์เซอร์ให้อัตโนมัติ หากต้องการเปลี่ยน ให้เลือกจากรายการ ระบบจะจำค่าที่เลือกไว้ในเครื่องของคุณ
3. **อ่านตารางช่วงซื้อขาย** เทียบเวลาลอนดอนกับเวลาของคุณ หากมีเครื่องหมาย (+1 วัน) หรือ (-1 วัน) แปลว่าเวลานั้นตกในวันถัดไปหรือวันก่อนหน้าของคุณ
4. **ดูไทม์ไลน์ 24 ชั่วโมง** แถบสีแสดงช่วงซื้อขายของ LSE และ NYSE ในวันของคุณ เส้นสีแดงคือเวลาปัจจุบัน
5. **เช็กช่วงทับซ้อนกับ NYSE** ดูว่าตลาดลอนดอนและนิวยอร์กเปิดพร้อมกันกี่โมงถึงกี่โมงตามเวลาของคุณ
6. **ดูวันเปลี่ยนเวลา (DST)** ระบบบอกวันที่อังกฤษเปลี่ยนเวลาครั้งถัดไป และเวลาเปิดตลาดตามเวลาของคุณจะขยับอย่างไร
7. **ตรวจวันหยุด** เลือกปี 2026–2028 เพื่อดูวันหยุดธนาคารและวันที่ตลาดปิดก่อนเวลา กดปุ่มดาวน์โหลดเพื่อนำเข้าปฏิทินในรูปแบบ .ics
8. **เปิดแจ้งเตือน** ติ๊กช่องแจ้งเตือนแล้วอนุญาตในเบราว์เซอร์ ระบบจะเตือนก่อนตลาดเปิดหรือปิด 15 นาที ขณะเปิดหน้านี้ค้างไว้

## คำศัพท์ที่ควรรู้

- **LSE (London Stock Exchange)** — ตลาดหลักทรัพย์ลอนดอน หนึ่งในตลาดหุ้นใหญ่ที่สุดของยุโรป
- **FTSE 100** — ดัชนีหุ้น 100 บริษัทที่มีมูลค่าตลาดสูงสุดที่จดทะเบียนใน LSE
- **GMT (Greenwich Mean Time)** — เวลามาตรฐานของอังกฤษช่วงฤดูหนาว เท่ากับ UTC+0
- **BST (British Summer Time)** — เวลาฤดูร้อนของอังกฤษ เร็วกว่า GMT 1 ชั่วโมง เท่ากับ UTC+1
- **UTC** — เวลามาตรฐานสากลที่ใช้เป็นฐานอ้างอิงของทุกเขตเวลา
- **เวลาออมแสง (DST)** — การปรับนาฬิกาไปข้างหน้าในฤดูร้อนเพื่อใช้แสงกลางวันให้คุ้ม ประเทศไทยไม่ใช้
- **เขตเวลา (Time Zone)** — พื้นที่ที่ใช้เวลาท้องถิ่นเดียวกัน เช่น กรุงเทพฯ เท่ากับ UTC+7
- **Pre-open** — ช่วงก่อนตลาดเปิด นักลงทุนส่งคำสั่งได้แต่ยังไม่จับคู่ซื้อขายแบบต่อเนื่อง
- **Opening Auction (ประมูลเปิดตลาด)** — การรวมคำสั่งก่อนเปิดเพื่อกำหนดราคาเปิดของวัน
- **Continuous Trading (ซื้อขายต่อเนื่อง)** — ช่วงหลักที่คำสั่งซื้อและขายจับคู่กันทันทีตลอดเวลา
- **Closing Auction (ประมูลปิดตลาด)** — การรวมคำสั่งท้ายวันเพื่อกำหนดราคาปิด
- **Bank Holiday (วันหยุดธนาคาร)** — วันหยุดราชการของอังกฤษที่ตลาดหลักทรัพย์ปิดทำการ
- **Early Close (ปิดก่อนเวลา)** — วันที่ตลาดปิดเร็วกว่าปกติ เช่น วันคริสต์มาสอีฟและวันสิ้นปี ปิด 12:30 น. เวลาลอนดอน
- **NYSE (New York Stock Exchange)** — ตลาดหลักทรัพย์นิวยอร์ก ใช้เปรียบเทียบช่วงเวลาซื้อขายร่วมกับ LSE
- **ช่วงทับซ้อน (Overlap)** — ช่วงที่สองตลาดเปิดพร้อมกัน ซึ่งมักคึกคักเป็นพิเศษ
- **ไฟล์ .ics** — รูปแบบไฟล์ปฏิทินที่นำเข้า Google Calendar, Apple Calendar และ Outlook ได้

## คำถามที่พบบ่อย

**ตลาดหุ้นอังกฤษเปิดกี่โมงตามเวลาไทย?**
ฤดูหนาว (GMT) ซื้อขายต่อเนื่อง 15:00–23:30 น. ฤดูร้อน (BST) ซื้อขายต่อเนื่อง 14:00–22:30 น. ตามเวลาไทย

**ตลาดหุ้นอังกฤษมีพักเที่ยงไหม?**
ไม่มี LSE ซื้อขายต่อเนื่องตั้งแต่ 08:00 ถึง 16:30 น. เวลาลอนดอน ตามด้วยการประมูลปิดตลาด

**ตลาดหุ้นอังกฤษปิดวันไหนบ้าง?**
ปิดวันเสาร์ วันอาทิตย์ และวันหยุดธนาคารของอังกฤษ ได้แก่ วันขึ้นปีใหม่ กู๊ดฟรายเดย์ อีสเตอร์มันเดย์ วันหยุดต้นเดือนพฤษภาคม วันหยุดฤดูใบไม้ผลิ วันหยุดฤดูร้อน วันคริสต์มาส และวันบ็อกซิ่งเดย์ หากวันหยุดตรงกับวันเสาร์หรืออาทิตย์ จะหยุดชดเชยในวันทำการถัดไป

**ทำไมเวลาเปิดตลาดตามเวลาไทยเปลี่ยนไปปีละสองครั้ง?**
เพราะอังกฤษปรับนาฬิกาในวันอาทิตย์สุดท้ายของเดือนมีนาคมและตุลาคม ขณะที่ไทยไม่ปรับเวลา ช่วงห่างระหว่างสองประเทศจึงเปลี่ยนจาก 7 ชั่วโมงเป็น 6 ชั่วโมง และกลับกัน

**ตลาดลอนดอนและนิวยอร์กเปิดพร้อมกันช่วงไหน?**
โดยทั่วไปประมาณ 2 ชั่วโมง คือ 21:30–23:30 น. เวลาไทยช่วงฤดูหนาวของอังกฤษ และ 20:30–22:30 น. ช่วงฤดูร้อน ในช่วงสั้นๆ ที่อังกฤษและสหรัฐฯ เปลี่ยนเวลาไม่ตรงกัน ช่วงทับซ้อนอาจยาวเป็น 3 ชั่วโมง

**เครื่องมือนี้รวมการปิดตลาดฉุกเฉินหรือไม่?**
ไม่รวม ตารางครอบคลุมเฉพาะวันหยุดธนาคารที่ประกาศล่วงหน้าและวันปิดก่อนเวลาตามปกติ ควรตรวจสอบประกาศล่าสุดจาก LSE ทุกครั้ง

ข้อมูลในหน้านี้ใช้เพื่อประกอบการวางแผนเท่านั้น ไม่ใช่คำแนะนำการลงทุน โบรกเกอร์แต่ละรายอาจรับคำสั่งนอกช่วงปกติต่างกัน