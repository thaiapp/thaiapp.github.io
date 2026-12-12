---
title: เวลาเปิดปิด ตลาดหลักทรัพย์มาดริด ออนไลน์ ฟรี
h1: เวลาเปิดปิด ตลาดหลักทรัพย์มาดริด
description: เช็กเวลาเปิดปิด ตลาดหลักทรัพย์มาดริด (BME) แบบเรียลไทม์ ดูสถานะเปิดหรือปิด นับถอยหลัง แปลงเป็นเวลาไทยหรือโซนเวลาของคุณ พร้อมวันหยุดตลาดและวันปิดครึ่งวัน
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-12T09:00:00+07:00'
weight: 213
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิด ตลาดหลักทรัพย์มาดริด
- เวลาเปิดปิด ตลาดหลักทรัพย์มาดริด ออนไลน์
- เวลาและนาฬิกา
- ตลาดหุ้นมาดริด เปิดกี่โมง
- BME เปิดปิด เวลาไทย
- IBEX 35 เวลาซื้อขาย
- วันหยุดตลาดหุ้นสเปน
---
<style>
#bme{--bg:#eef2f5;--card:#ffffff;--ink:#12212e;--mute:#566776;--line:#d3dce3;--open:#12724f;--openbg:#dcf2e8;--warn:#9a5b00;--warnbg:#fbebc8;--shut:#a8352c;--shutbg:#f9dfdc;--accent:#0b5c80;--seg-cont:#1f9d72;--seg-aux:#e0a21b;max-width:780px;margin:0 auto 24px;padding:16px;background:var(--bg);color:var(--ink);border-radius:14px;font-family:"Noto Sans Thai","Sarabun",system-ui,-apple-system,"Segoe UI",sans-serif;line-height:1.55;box-sizing:border-box}
#bme[data-theme="dark"]{--bg:#0d1923;--card:#14232f;--ink:#e6eef3;--mute:#9bb0bf;--line:#29404f;--open:#59d6a6;--openbg:#0f3629;--warn:#f1b84e;--warnbg:#3a2d10;--shut:#ff8c80;--shutbg:#401f1c;--accent:#72c8ee;--seg-cont:#2fbf8b;--seg-aux:#d9a13a}
#bme *{box-sizing:border-box}
#bme [hidden]{display:none !important}
#bme:fullscreen{overflow:auto;max-width:none;border-radius:0;padding:28px}
#bme .bme-tools{display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin-bottom:12px}
#bme .bme-tools label{font-size:.85rem;color:var(--mute)}
#bme select,#bme button{font:inherit;font-size:.9rem;color:var(--ink);background:var(--card);border:1px solid var(--line);border-radius:8px;padding:7px 10px;cursor:pointer}
#bme select{max-width:100%;min-width:200px}
#bme button:hover,#bme select:hover{border-color:var(--accent)}
#bme button:focus-visible,#bme select:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
#bme button[aria-pressed="true"]{background:var(--accent);border-color:var(--accent);color:var(--card)}
#bme .bme-alert{margin-bottom:12px;padding:12px 14px;border-radius:10px;background:var(--shutbg);color:var(--shut);border:1px solid var(--shut);font-weight:600}
#bme .bme-state{border-radius:12px;padding:20px 20px 16px;border-left:10px solid var(--shut);background:var(--shutbg);color:var(--shut)}
#bme .bme-state.s-open{border-left-color:var(--open);background:var(--openbg);color:var(--open)}
#bme .bme-state.s-warn{border-left-color:var(--warn);background:var(--warnbg);color:var(--warn)}
#bme .bme-label{font-size:clamp(2rem,8vw,3.4rem);font-weight:800;line-height:1.1;letter-spacing:-.01em}
#bme .bme-sub{margin-top:6px;font-size:1rem;color:var(--ink)}
#bme .bme-count{margin-top:12px;color:var(--ink);font-size:1rem}
#bme .bme-count strong{display:block;font-size:clamp(1.6rem,6vw,2.3rem);font-variant-numeric:tabular-nums;font-weight:700}
#bme .bme-next{margin-top:4px;font-size:.9rem;color:var(--mute)}
#bme .bme-clocks{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-top:12px}
#bme .bme-clock{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:12px 14px}
#bme .bme-clock h3{margin:0 0 2px;font-size:.9rem;font-weight:600;color:var(--mute)}
#bme .bme-time{font-size:1.7rem;font-weight:700;font-variant-numeric:tabular-nums}
#bme .bme-date,#bme .bme-zone{font-size:.85rem;color:var(--mute)}
#bme .bme-diff{margin:8px 2px 0;font-size:.9rem;color:var(--mute)}
#bme .bme-panel{margin-top:14px;background:var(--card);border:1px solid var(--line);border-radius:12px;padding:14px}
#bme .bme-panel h3{margin:0 0 10px;font-size:1.05rem}
#bme .bme-bar{position:relative;height:30px;border-radius:6px;background:var(--line);overflow:hidden}
#bme .seg{position:absolute;top:0;bottom:0;min-width:2px}
#bme .seg-cont{background:var(--seg-cont)}
#bme .seg-pre,#bme .seg-close,#bme .seg-last{background:var(--seg-aux)}
#bme .now{position:absolute;top:-2px;bottom:-2px;width:3px;margin-left:-1px;background:var(--ink)}
#bme .bme-ticks{position:relative;height:18px;margin-top:4px;font-size:.75rem;color:var(--mute);font-variant-numeric:tabular-nums}
#bme .bme-ticks span{position:absolute;transform:translateX(-50%)}
#bme .bme-ticks span:first-child{transform:none}
#bme .bme-ticks span:last-child{transform:translateX(-100%)}
#bme .bme-legend{display:flex;flex-wrap:wrap;gap:6px 16px;margin-top:8px;font-size:.85rem;color:var(--mute)}
#bme .bme-legend i{display:inline-block;width:12px;height:12px;border-radius:3px;margin-right:6px;vertical-align:-1px}
#bme .bme-empty{margin:8px 0 0;font-size:.9rem;color:var(--mute)}
#bme .bme-scroll{overflow-x:auto}
#bme table{width:100%;border-collapse:collapse;font-size:.92rem}
#bme th,#bme td{padding:8px 6px;text-align:left;border-bottom:1px solid var(--line);vertical-align:top}
#bme th{font-weight:600;color:var(--mute);font-size:.85rem}
#bme td.num{font-variant-numeric:tabular-nums;white-space:nowrap}
#bme .bme-cap{margin:0 0 8px;font-size:.88rem;color:var(--mute)}
#bme ul.bme-hol{list-style:none;margin:0;padding:0}
#bme ul.bme-hol li{display:flex;flex-wrap:wrap;gap:2px 12px;justify-content:space-between;padding:9px 0;border-bottom:1px solid var(--line)}
#bme ul.bme-hol li:last-child{border-bottom:0}
#bme .hol-name{font-weight:600}
#bme .hol-meta{font-size:.85rem;color:var(--mute)}
#bme .badge{display:inline-block;padding:1px 8px;border-radius:99px;font-size:.8rem;font-weight:600;background:var(--shutbg);color:var(--shut)}
#bme .badge.half{background:var(--warnbg);color:var(--warn)}
#bme .bme-actions{margin-top:10px}
#bme .bme-note{margin:12px 2px 0;font-size:.82rem;color:var(--mute)}
@media (max-width:560px){#bme{padding:12px}#bme .bme-clocks{grid-template-columns:1fr}#bme select{min-width:0;width:100%}}
@media (prefers-reduced-motion:no-preference){#bme .bme-state{transition:background-color .3s,border-color .3s}}
</style>
<div id="bme" data-theme="light">
<div class="bme-alert" id="bme-alert" role="alert" hidden></div>
<div class="bme-tools">
<label for="bme-tz">เขตเวลาของคุณ</label>
<select id="bme-tz" aria-label="เลือกเขตเวลา"></select>
<button type="button" id="bme-theme" aria-pressed="false">โหมดมืด</button>
<button type="button" id="bme-full">เต็มหน้าจอ</button>
<button type="button" id="bme-notify" aria-pressed="false" hidden>แจ้งเตือนก่อนเปิดปิด 15 นาที</button>
</div>
<div class="bme-state s-shut" id="bme-state">
<div class="bme-label" id="bme-label" aria-live="polite">กำลังโหลด</div>
<div class="bme-sub" id="bme-sub"></div>
<div class="bme-count"><span id="bme-cd-label"></span><strong id="bme-cd">--:--:--</strong></div>
<div class="bme-next" id="bme-next"></div>
</div>
<div class="bme-clocks">
<div class="bme-clock"><h3>เวลามาดริด</h3><div class="bme-time" id="bme-mad-time">--:--:--</div><div class="bme-date" id="bme-mad-date"></div><div class="bme-zone" id="bme-mad-zone"></div></div>
<div class="bme-clock"><h3>เวลาของคุณ</h3><div class="bme-time" id="bme-my-time">--:--:--</div><div class="bme-date" id="bme-my-date"></div><div class="bme-zone" id="bme-my-zone"></div></div>
</div>
<p class="bme-diff" id="bme-diff"></p>
<div class="bme-panel">
<h3>ไทม์ไลน์ 24 ชั่วโมงในเขตเวลาของคุณ</h3>
<div class="bme-bar" id="bme-bar" role="img" aria-label="แถบแสดงช่วงเวลาซื้อขายของตลาดมาดริดในวันนี้ตามเขตเวลาของคุณ"></div>
<div class="bme-ticks" id="bme-ticks"></div>
<div class="bme-legend"><span><i style="background:var(--seg-cont)"></i>ซื้อขายต่อเนื่อง</span><span><i style="background:var(--seg-aux)"></i>ช่วงประมูล (Auction)</span><span><i style="background:var(--ink)"></i>ตอนนี้</span></div>
<p class="bme-empty" id="bme-bar-empty" hidden>วันนี้ตามเขตเวลาของคุณไม่มีช่วงซื้อขายของตลาดมาดริด</p>
</div>
<div class="bme-panel">
<h3>ตารางช่วงเวลาซื้อขาย</h3>
<p class="bme-cap" id="bme-table-cap"></p>
<div class="bme-scroll"><table><thead><tr><th>ช่วงเวลา</th><th>เวลามาดริด</th><th>เวลาของคุณ</th></tr></thead><tbody id="bme-tbody"></tbody></table></div>
</div>
<div class="bme-panel">
<h3>วันหยุดและวันปิดเร็วที่กำลังจะมาถึง</h3>
<ul class="bme-hol" id="bme-hol"></ul>
<div class="bme-actions"><button type="button" id="bme-ics">เพิ่มลงปฏิทิน (.ics)</button></div>
</div>
<div class="bme-panel">
<h3>การเปลี่ยนเวลา (DST)</h3>
<p class="bme-cap" id="bme-dst" style="margin:0"></p>
</div>
<p class="bme-note">ข้อมูลเพื่อการอ้างอิงเท่านั้น ไม่ใช่คำแนะนำการลงทุน อ้างอิงปฏิทินปี 2026 และ 2027 ของ BME การปิดตลาดกะทันหันไม่รวมอยู่ในการคำนวณอัตโนมัติ นาฬิกาใช้เวลาจากอุปกรณ์ของคุณ โปรดตรวจสอบกับ BME และโบรกเกอร์อีกครั้งก่อนส่งคำสั่ง</p>
<noscript>ต้องเปิดใช้งาน JavaScript จึงจะแสดงสถานะตลาดได้ ดูตารางเวลามาตรฐานด้านล่างแทน</noscript>
</div>
<script>
(function () {
  "use strict";
  var MARKET_TZ = "Europe/Madrid";
  var TH = "th-TH-u-ca-gregory";
  // ประกาศปิดตลาดฉุกเฉิน: เพิ่มรายการในรูปแบบ  { from: "2026-12-14T07:00:00Z", to: "2026-12-14T20:00:00Z", text: "ข้อความประกาศ" }
  var ALERTS = [];
  var HOLIDAYS = [
    ["2026-01-01", "closed", "วันขึ้นปีใหม่"],
    ["2026-04-03", "closed", "วันศุกร์ประเสริฐ (Good Friday)"],
    ["2026-04-06", "closed", "วันจันทร์อีสเตอร์ (Easter Monday)"],
    ["2026-05-01", "closed", "วันแรงงาน"],
    ["2026-12-24", "half", "วันคริสต์มาสอีฟ"],
    ["2026-12-25", "closed", "วันคริสต์มาส"],
    ["2026-12-31", "half", "วันสิ้นปี"],
    ["2027-01-01", "closed", "วันขึ้นปีใหม่"],
    ["2027-03-26", "closed", "วันศุกร์ประเสริฐ (Good Friday)"],
    ["2027-03-29", "closed", "วันจันทร์อีสเตอร์ (Easter Monday)"],
    ["2027-12-24", "half", "วันคริสต์มาสอีฟ"],
    ["2027-12-31", "half", "วันสิ้นปี"]
  ];
  var NORMAL = [["pre", 510, 540], ["cont", 540, 1050], ["close", 1050, 1055], ["last", 1055, 1060]];
  var HALF = [["pre", 510, 540], ["cont", 540, 835], ["close", 835, 840], ["last", 840, 850]];
  var NAMES = {
    pre: "ก่อนเปิดตลาด (Pre-open Auction)",
    cont: "ซื้อขายต่อเนื่อง (Continuous Trading)",
    close: "ประมูลปิดตลาด (Closing Auction)",
    last: "ซื้อขายที่ราคาปิด (Trading at Last)"
  };
  var LABELS = { pre: "ก่อนเปิดตลาด", cont: "เปิดทำการ", close: "ช่วงปิดตลาด", last: "ช่วงท้ายตลาด" };
  var CDTEXT = {
    pre: "เริ่มซื้อขายต่อเนื่องใน",
    cont: "จบการซื้อขายต่อเนื่องใน",
    close: "จบช่วงประมูลปิดตลาดใน",
    last: "ปิดตลาดใน"
  };
  var TZLIST = [
    ["Asia/Bangkok", "กรุงเทพฯ"], ["Asia/Jakarta", "จาการ์ตา (WIB)"], ["Asia/Makassar", "มากัสซาร์ (WITA)"],
    ["Asia/Jayapura", "จายาปุระ (WIT)"], ["Asia/Singapore", "สิงคโปร์"], ["Asia/Kuala_Lumpur", "กัวลาลัมเปอร์"],
    ["Asia/Manila", "มะนิลา"], ["Asia/Ho_Chi_Minh", "โฮจิมินห์"], ["Asia/Hong_Kong", "ฮ่องกง"],
    ["Asia/Shanghai", "เซี่ยงไฮ้ / ปักกิ่ง"], ["Asia/Tokyo", "โตเกียว"], ["Asia/Seoul", "โซล"],
    ["Asia/Kolkata", "อินเดีย"], ["Asia/Dubai", "ดูไบ"], ["Europe/London", "ลอนดอน"],
    ["Europe/Madrid", "มาดริด"], ["America/New_York", "นิวยอร์ก"], ["America/Chicago", "ชิคาโก"],
    ["America/Los_Angeles", "ลอสแอนเจลิส"], ["Australia/Sydney", "ซิดนีย์"], ["UTC", "UTC"]
  ];
  var HMAP = {};
  HOLIDAYS.forEach(function (h) { HMAP[h[0]] = { type: h[1], name: h[2] }; });
  var cache = {};
  var state = { tz: "UTC", segs: [], madKey: "", barStart: 0, barEnd: 0, horizon: 0, notifyOn: false, lastNotified: 0 };
  function g(id) { return document.getElementById(id); }
  function setText(id, txt) { var el = g(id); if (el && el.textContent !== txt) { el.textContent = txt; } }
  function p2(n) { return (n > 9 ? "" : "0") + n; }
  function ymd(y, mo, d) { return y + "-" + p2(mo) + "-" + p2(d); }
  function store(k, v) { try { if (v === undefined) { return window.localStorage.getItem(k); } window.localStorage.setItem(k, v); } catch (e) { return null; } return null; }
  function fmt(loc, key, opts) {
    var k = loc + "|" + key;
    if (!cache[k]) { cache[k] = new Intl.DateTimeFormat(loc, opts); }
    return cache[k];
  }
  function getParts(date, tz) {
    var f = fmt("en-GB", "p|" + tz, { timeZone: tz, hourCycle: "h23", year: "numeric", month: "2-digit", day: "2-digit", hour: "2-digit", minute: "2-digit", second: "2-digit" });
    var o = {};
    f.formatToParts(date).forEach(function (p) { o[p.type] = p.value; });
    return { y: +o.year, mo: +o.month, d: +o.day, h: (+o.hour) % 24, mi: +o.minute, s: +o.second };
  }
  function offsetMin(tz, date) {
    var p = getParts(date, tz);
    var asUtc = Date.UTC(p.y, p.mo - 1, p.d, p.h, p.mi, p.s);
    var real = Math.floor(date.getTime() / 1000) * 1000;
    return Math.round((asUtc - real) / 60000);
  }
  function zonedToUtc(y, mo, d, h, mi, tz) {
    var guess = Date.UTC(y, mo - 1, d, h, mi);
    var o1 = offsetMin(tz, new Date(guess));
    var t = guess - o1 * 60000;
    var o2 = offsetMin(tz, new Date(t));
    if (o2 !== o1) { t = guess - o2 * 60000; }
    return t;
  }
  function addDays(y, mo, d, n) {
    var t = new Date(Date.UTC(y, mo - 1, d + n));
    return { y: t.getUTCFullYear(), mo: t.getUTCMonth() + 1, d: t.getUTCDate() };
  }
  function dayDiff(a, b) {
    return Math.round((Date.UTC(a.y, a.mo - 1, a.d) - Date.UTC(b.y, b.mo - 1, b.d)) / 86400000);
  }
  function utcLabel(min) {
    var a = Math.abs(min);
    var h = Math.floor(a / 60);
    var m = a % 60;
    return "UTC" + (min >= 0 ? "+" : "-") + h + (m > 0 ? ":" + p2(m) : "");
  }
  function hmOf(ms, tz) { var p = getParts(new Date(ms), tz); return p2(p.h) + ":" + p2(p.mi); }
  function hmFromMin(m) { return p2(Math.floor(m / 60)) + ":" + p2(m % 60); }
  function durTxt(min) {
    var a = Math.abs(min);
    var h = Math.floor(a / 60);
    var m = a % 60;
    return h + " ชม." + (m > 0 ? " " + m + " นาที" : "");
  }
  function thDate(y, mo, d, long) {
    var f = fmt(TH, "d|" + (long ? "l" : "s"), { timeZone: "UTC", weekday: long ? "long" : "short", day: "numeric", month: long ? "long" : "short", year: "numeric" });
    return f.format(new Date(Date.UTC(y, mo - 1, d, 12)));
  }
  function countdown(sec) {
    var s = Math.max(0, Math.floor(sec));
    var d = Math.floor(s / 86400);
    var h = Math.floor((s % 86400) / 3600);
    var m = Math.floor((s % 3600) / 60);
    var r = s % 60;
    return (d > 0 ? d + " วัน " : "") + p2(h) + ":" + p2(m) + ":" + p2(r);
  }
  function dayInfo(dd) {
    var k = ymd(dd.y, dd.mo, dd.d);
    if (HMAP[k] && HMAP[k].type === "closed") { return { type: "closed", name: HMAP[k].name }; }
    var wd = new Date(Date.UTC(dd.y, dd.mo - 1, dd.d)).getUTCDay();
    if (wd === 0 || wd === 6) { return { type: "weekend", name: "" }; }
    if (HMAP[k]) { return { type: "half", name: HMAP[k].name }; }
    return { type: "normal", name: "" };
  }
  function buildSegments(nowDate) {
    var m = getParts(nowDate, MARKET_TZ);
    var segs = [];
    for (var i = -1; 15 > i; i++) {
      var dd = addDays(m.y, m.mo, m.d, i);
      var info = dayInfo(dd);
      if (info.type === "normal" || info.type === "half") {
        var tpl = info.type === "half" ? HALF : NORMAL;
        for (var j = 0; tpl.length > j; j++) {
          var t = tpl[j];
          segs.push({
            type: t[0], a: t[1], b: t[2], dd: dd, half: info.type === "half",
            start: zonedToUtc(dd.y, dd.mo, dd.d, Math.floor(t[1] / 60), t[1] % 60, MARKET_TZ),
            end: zonedToUtc(dd.y, dd.mo, dd.d, Math.floor(t[2] / 60), t[2] % 60, MARKET_TZ)
          });
        }
      }
    }
    return segs;
  }
  function currentAndNext(nowMs) {
    var cur = null;
    var nxt = null;
    for (var i = 0; state.segs.length > i; i++) {
      var s = state.segs[i];
      if (nowMs >= s.start && s.end > nowMs) { cur = s; }
      if (s.start > nowMs && !nxt) { nxt = s; }
    }
    return { cur: cur, nxt: nxt };
  }
  function pickTz() {
    var detected = "Asia/Bangkok";
    try { detected = Intl.DateTimeFormat().resolvedOptions().timeZone || detected; } catch (e) { detected = "Asia/Bangkok"; }
    var saved = store("bme-tz");
    var pick = saved && saved !== "auto" ? saved : detected;
    try { getParts(new Date(), pick); } catch (e2) { pick = "Asia/Bangkok"; }
    return { detected: detected, saved: saved, pick: pick };
  }
  function fillSelect(detected, savedValue) {
    var sel = g("bme-tz");
    var now = new Date();
    while (sel.firstChild) { sel.removeChild(sel.firstChild); }
    var o0 = document.createElement("option");
    o0.value = "auto";
    var off0 = 0;
    try { off0 = offsetMin(detected, now); } catch (e) { off0 = 0; }
    o0.textContent = "อัตโนมัติ: " + detected + " (" + utcLabel(off0) + ")";
    sel.appendChild(o0);
    TZLIST.forEach(function (z) {
      try {
        var o = document.createElement("option");
        o.value = z[0];
        o.textContent = z[1] + " (" + utcLabel(offsetMin(z[0], now)) + ")";
        sel.appendChild(o);
      } catch (e) { return; }
    });
    sel.value = savedValue && savedValue !== "auto" ? savedValue : "auto";
    if (sel.value !== (savedValue || "auto")) { sel.value = "auto"; }
  }
  function renderAlert(nowMs) {
    var box = g("bme-alert");
    var msg = "";
    ALERTS.forEach(function (a) {
      var f = Date.parse(a.from);
      var t = Date.parse(a.to);
      if (nowMs >= f && t >= nowMs) { msg = msg ? msg + " | " + a.text : a.text; }
    });
    box.hidden = !msg;
    box.textContent = msg;
  }
  function buildBar(nowDate) {
    var tz = state.tz;
    var bar = g("bme-bar");
    while (bar.firstChild) { bar.removeChild(bar.firstChild); }
    var p = getParts(nowDate, tz);
    var n = addDays(p.y, p.mo, p.d, 1);
    var start = zonedToUtc(p.y, p.mo, p.d, 0, 0, tz);
    var end = zonedToUtc(n.y, n.mo, n.d, 0, 0, tz);
    var span = end - start;
    state.barStart = start;
    state.barEnd = end;
    var any = false;
    state.segs.forEach(function (s) {
      var a = Math.max(s.start, start);
      var b = Math.min(s.end, end);
      if (b > a) {
        any = true;
        var el = document.createElement("div");
        el.className = "seg seg-" + s.type;
        el.style.left = ((a - start) / span * 100) + "%";
        el.style.width = ((b - a) / span * 100) + "%";
        el.title = NAMES[s.type] + " " + hmOf(a, tz) + " - " + hmOf(b, tz);
        bar.appendChild(el);
      }
    });
    var now = document.createElement("div");
    now.className = "now";
    now.id = "bme-now";
    bar.appendChild(now);
    g("bme-bar-empty").hidden = any;
    var ticks = g("bme-ticks");
    while (ticks.firstChild) { ticks.removeChild(ticks.firstChild); }
    [0, 6, 12, 18, 24].forEach(function (h) {
      var sp = document.createElement("span");
      sp.style.left = (h / 24 * 100) + "%";
      sp.textContent = p2(h) + ":00";
      ticks.appendChild(sp);
    });
  }
  function buildTable(nowMs) {
    var tz = state.tz;
    var tb = g("bme-tbody");
    while (tb.firstChild) { tb.removeChild(tb.firstChild); }
    var ref = null;
    for (var i = 0; state.segs.length > i; i++) {
      if (state.segs[i].end > nowMs) { ref = state.segs[i]; break; }
    }
    if (!ref) { setText("bme-table-cap", "ยังไม่มีข้อมูลวันซื้อขายถัดไป"); return; }
    var dd = ref.dd;
    var tpl = ref.half ? HALF : NORMAL;
    setText("bme-table-cap", "วันซื้อขายอ้างอิง: " + thDate(dd.y, dd.mo, dd.d, true) + (ref.half ? " (ปิดเร็ว 14:00 น. เวลามาดริด)" : ""));
    tpl.forEach(function (t) {
      var s = zonedToUtc(dd.y, dd.mo, dd.d, Math.floor(t[1] / 60), t[1] % 60, MARKET_TZ);
      var e = zonedToUtc(dd.y, dd.mo, dd.d, Math.floor(t[2] / 60), t[2] % 60, MARKET_TZ);
      var ps = getParts(new Date(s), tz);
      var pe = getParts(new Date(e), tz);
      var ds = dayDiff(ps, dd);
      var de = dayDiff(pe, dd);
      var tr = document.createElement("tr");
      var c1 = document.createElement("td");
      var c2 = document.createElement("td");
      var c3 = document.createElement("td");
      c2.className = "num";
      c3.className = "num";
      c1.textContent = NAMES[t[0]];
      c2.textContent = hmFromMin(t[1]) + " - " + hmFromMin(t[2]);
      c3.textContent = hmOf(s, tz) + (ds !== 0 ? " (" + (ds > 0 ? "+" : "") + ds + " วัน)" : "") + " - " + hmOf(e, tz) + (de !== 0 ? " (" + (de > 0 ? "+" : "") + de + " วัน)" : "");
      tr.appendChild(c1);
      tr.appendChild(c2);
      tr.appendChild(c3);
      tb.appendChild(tr);
    });
  }
  function upcomingHolidays(todayKey) {
    return HOLIDAYS.filter(function (h) { return h[0] >= todayKey; });
  }
  function buildHolidays(nowDate) {
    var m = getParts(nowDate, MARKET_TZ);
    var today = { y: m.y, mo: m.mo, d: m.d };
    var list = upcomingHolidays(ymd(m.y, m.mo, m.d)).slice(0, 8);
    var ul = g("bme-hol");
    while (ul.firstChild) { ul.removeChild(ul.firstChild); }
    if (list.length === 0) {
      var e = document.createElement("li");
      e.textContent = "ยังไม่มีข้อมูลวันหยุดถัดไป กรุณาตรวจสอบปฏิทินล่าสุดของ BME";
      ul.appendChild(e);
      return;
    }
    list.forEach(function (h) {
      var parts = h[0].split("-");
      var dd = { y: +parts[0], mo: +parts[1], d: +parts[2] };
      var left = dayDiff(dd, today);
      var li = document.createElement("li");
      var l = document.createElement("div");
      var r = document.createElement("div");
      var nm = document.createElement("div");
      nm.className = "hol-name";
      nm.textContent = h[2];
      var meta = document.createElement("div");
      meta.className = "hol-meta";
      meta.textContent = thDate(dd.y, dd.mo, dd.d, true) + " • " + (left === 0 ? "วันนี้" : left === 1 ? "พรุ่งนี้" : "อีก " + left + " วัน");
      l.appendChild(nm);
      l.appendChild(meta);
      var b = document.createElement("span");
      b.className = "badge" + (h[1] === "half" ? " half" : "");
      if (h[1] === "half") {
        var close = zonedToUtc(dd.y, dd.mo, dd.d, 14, 0, MARKET_TZ);
        b.textContent = "ปิดเร็ว 14:00 น. มาดริด = " + hmOf(close, state.tz) + " ตามเวลาของคุณ";
      } else {
        b.textContent = "ปิดทั้งวัน";
      }
      r.appendChild(b);
      li.appendChild(l);
      li.appendChild(r);
      ul.appendChild(li);
    });
  }
  function lastSunUtc(y, mon0) {
    var t = new Date(Date.UTC(y, mon0 + 1, 0));
    return Date.UTC(y, mon0, t.getUTCDate() - t.getUTCDay(), 1, 0, 0);
  }
  function buildDst(nowDate) {
    var y = nowDate.getUTCFullYear();
    var nowMs = nowDate.getTime();
    var c = [lastSunUtc(y, 2), lastSunUtc(y, 9), lastSunUtc(y + 1, 2)];
    var ch = 0;
    for (var i = 0; c.length > i; i++) { if (c[i] > nowMs) { ch = c[i]; break; } }
    var tz = state.tz;
    var hour = 3600000;
    var mb = offsetMin(MARKET_TZ, new Date(ch - hour));
    var ma = offsetMin(MARKET_TZ, new Date(ch + hour));
    var ub = offsetMin(tz, new Date(ch - hour));
    var ua = offsetMin(tz, new Date(ch + hour));
    var db = ub - mb;
    var da = ua - ma;
    var when = thDate(new Date(ch).getUTCFullYear(), new Date(ch).getUTCMonth() + 1, new Date(ch).getUTCDate(), true);
    var toName = ma === 120 ? "เวลาฤดูร้อน CEST (UTC+2)" : "เวลามาตรฐาน CET (UTC+1)";
    var txt = "ครั้งถัดไป: " + when + " มาดริดจะเปลี่ยนเป็น" + toName + " ";
    if (da !== db) {
      txt += "ส่วนต่างเวลากับเขตเวลาของคุณจะเปลี่ยนจาก " + durTxt(db) + " เป็น " + durTxt(da) + " ช่วงซื้อขายจึงขยับในเวลาของคุณ " + durTxt(da - db);
    } else {
      txt += "ส่วนต่างเวลากับเขตเวลาของคุณยังคงเท่าเดิมที่ " + durTxt(da) + " เพราะเขตเวลาของคุณเปลี่ยนพร้อมกันหรือไม่มี DST";
    }
    setText("bme-dst", txt);
  }
  function refreshAll() {
    var now = new Date();
    var m = getParts(now, MARKET_TZ);
    state.madKey = ymd(m.y, m.mo, m.d);
    state.segs = buildSegments(now);
    state.horizon = state.segs.length ? state.segs[state.segs.length - 1].end : now.getTime();
    buildBar(now);
    buildTable(now.getTime());
    buildHolidays(now);
    buildDst(now);
  }
  function notify(text) {
    try {
      if (typeof Notification !== "undefined" && Notification.permission === "granted") {
        new Notification("ตลาดหลักทรัพย์มาดริด", { body: text });
      }
    } catch (e) { return; }
  }
  function tick() {
    var now = new Date();
    var nowMs = now.getTime();
    var tz = state.tz;
    var m = getParts(now, MARKET_TZ);
    var mk = ymd(m.y, m.mo, m.d);
    if (mk !== state.madKey || nowMs >= state.barEnd || nowMs > state.horizon - 86400000) { refreshAll(); }
    var cn = currentAndNext(nowMs);
    var cur = cn.cur;
    var nxt = cn.nxt;
    var el = g("bme-state");
    var cls = "s-shut";
    var label = "ปิดทำการ";
    var sub = "";
    var cdLabel = "";
    var target = 0;
    var nextTxt = "";
    if (cur) {
      cls = cur.type === "cont" ? "s-open" : "s-warn";
      label = LABELS[cur.type];
      sub = NAMES[cur.type] + (cur.half ? " | วันนี้ปิดเร็ว 14:00 น. เวลามาดริด" : "");
      cdLabel = CDTEXT[cur.type];
      target = cur.end;
      if (nxt) { nextTxt = "ช่วงถัดไป: " + NAMES[nxt.type]; }
    } else {
      var info = dayInfo({ y: m.y, mo: m.mo, d: m.d });
      if (info.type === "closed") { sub = "วันหยุดตลาดมาดริด: " + info.name; }
      else if (info.type === "weekend") { sub = "ตลาดปิดวันเสาร์และวันอาทิตย์"; }
      else { sub = "อยู่นอกเวลาซื้อขายของวันนี้"; }
      if (nxt) {
        cdLabel = "เริ่มช่วงก่อนเปิดตลาดใน";
        target = nxt.start;
        nextTxt = "เริ่มเวลา " + fmt(TH, "n|" + tz, { timeZone: tz, weekday: "short", day: "numeric", month: "short", hour: "2-digit", minute: "2-digit", hourCycle: "h23" }).format(new Date(nxt.start)) + " ตามเวลาของคุณ";
      }
    }
    el.className = "bme-state " + cls;
    setText("bme-label", label);
    setText("bme-sub", sub);
    setText("bme-cd-label", cdLabel ? cdLabel + " " : "");
    setText("bme-cd", target ? countdown((target - nowMs) / 1000) : "--:--:--");
    setText("bme-next", nextTxt);
    var mo = offsetMin(MARKET_TZ, now);
    var uo = offsetMin(tz, now);
    setText("bme-mad-time", p2(m.h) + ":" + p2(m.mi) + ":" + p2(m.s));
    setText("bme-mad-date", thDate(m.y, m.mo, m.d, true));
    setText("bme-mad-zone", (mo === 120 ? "CEST" : "CET") + " (" + utcLabel(mo) + ") Europe/Madrid");
    var u = getParts(now, tz);
    setText("bme-my-time", p2(u.h) + ":" + p2(u.mi) + ":" + p2(u.s));
    setText("bme-my-date", thDate(u.y, u.mo, u.d, true));
    setText("bme-my-zone", tz + " (" + utcLabel(uo) + ")");
    var diff = uo - mo;
    setText("bme-diff", diff === 0 ? "เวลาของคุณเท่ากับเวลามาดริด" : (diff > 0 ? "เวลาของคุณเร็วกว่ามาดริด " : "เวลาของคุณช้ากว่ามาดริด ") + durTxt(diff));
    var nowEl = g("bme-now");
    if (nowEl) { nowEl.style.left = (((nowMs - state.barStart) / (state.barEnd - state.barStart)) * 100) + "%"; }
    renderAlert(nowMs);
    if (state.notifyOn && target) {
      var remain = target - nowMs;
      var wanted = (cur && cur.type === "cont") || (!cur && nxt);
      if (wanted && remain > 0 && 900000 >= remain && state.lastNotified !== target) {
        state.lastNotified = target;
        notify(cur ? "อีกประมาณ 15 นาที ตลาดจะจบช่วงซื้อขายต่อเนื่อง" : "อีกประมาณ 15 นาที ตลาดจะเริ่มช่วงก่อนเปิดตลาด");
      }
    }
  }
  function toIcs() {
    var m = getParts(new Date(), MARKET_TZ);
    var list = upcomingHolidays(ymd(m.y, m.mo, m.d));
    var lines = ["BEGIN:VCALENDAR", "VERSION:2.0", "PRODID:-//BME Market Hours//TH", "CALSCALE:GREGORIAN"];
    var stamp = new Date().toISOString().replace(/[-:]/g, "").replace(/\.\d+Z$/, "Z");
    list.forEach(function (h) {
      var p = h[0].split("-");
      var n = addDays(+p[0], +p[1], +p[2], 1);
      var key = p[0] + p[1] + p[2];
      lines.push("BEGIN:VEVENT");
      lines.push("UID:bme-" + key + "@market-hours");
      lines.push("DTSTAMP:" + stamp);
      lines.push("DTSTART;VALUE=DATE:" + key);
      lines.push("DTEND;VALUE=DATE:" + n.y + p2(n.mo) + p2(n.d));
      lines.push("SUMMARY:" + (h[1] === "half" ? "ตลาดมาดริดปิดเร็ว 14:00 CET - " : "ตลาดมาดริดปิดทั้งวัน - ") + h[2]);
      lines.push("TRANSP:TRANSPARENT");
      lines.push("END:VEVENT");
    });
    lines.push("END:VCALENDAR");
    var blob = new Blob([lines.join("\r\n")], { type: "text/calendar;charset=utf-8" });
    var a = document.createElement("a");
    a.href = URL.createObjectURL(blob);
    a.download = "bme-market-holidays.ics";
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    setTimeout(function () { URL.revokeObjectURL(a.href); }, 1000);
  }
  function applyTheme(theme) {
    var root = g("bme");
    root.setAttribute("data-theme", theme);
    var b = g("bme-theme");
    b.setAttribute("aria-pressed", theme === "dark" ? "true" : "false");
    b.textContent = theme === "dark" ? "โหมดสว่าง" : "โหมดมืด";
  }
  function init() {
    var root = g("bme");
    if (!root || typeof Intl === "undefined") { return; }
    var tzInfo = pickTz();
    state.tz = tzInfo.pick;
    fillSelect(tzInfo.detected, tzInfo.saved);
    var prefersDark = false;
    try { prefersDark = !!(window.matchMedia && window.matchMedia("(prefers-color-scheme: dark)").matches); } catch (e) { prefersDark = false; }
    var savedTheme = store("bme-theme");
    applyTheme(savedTheme ? savedTheme : (prefersDark ? "dark" : "light"));
    g("bme-theme").addEventListener("click", function () {
      var next = root.getAttribute("data-theme") === "dark" ? "light" : "dark";
      applyTheme(next);
      store("bme-theme", next);
    });
    g("bme-tz").addEventListener("change", function (ev) {
      var v = ev.target.value;
      store("bme-tz", v);
      state.tz = v === "auto" ? tzInfo.detected : v;
      refreshAll();
      tick();
    });
    var fullBtn = g("bme-full");
    if (root.requestFullscreen) {
      fullBtn.addEventListener("click", function () {
        if (document.fullscreenElement) { document.exitFullscreen(); } else { root.requestFullscreen(); }
      });
    } else { fullBtn.hidden = true; }
    var nb = g("bme-notify");
    if (typeof Notification !== "undefined") {
      nb.hidden = false;
      nb.addEventListener("click", function () {
        if (state.notifyOn) {
          state.notifyOn = false;
          nb.setAttribute("aria-pressed", "false");
          return;
        }
        var done = function (res) {
          if (res === "granted") { state.notifyOn = true; nb.setAttribute("aria-pressed", "true"); }
        };
        try {
          var pr = Notification.requestPermission(done);
          if (pr && pr.then) { pr.then(done); }
        } catch (e) { return; }
      });
    }
    g("bme-ics").addEventListener("click", toIcs);
    refreshAll();
    tick();
    window.setInterval(tick, 1000);
  }
  if (document.readyState === "loading") { document.addEventListener("DOMContentLoaded", init); } else { init(); }
})();
</script>

## วิธีใช้งานเครื่องมือ

1. **เปิดหน้านี้** ระบบจะอ่านเขตเวลาจากอุปกรณ์ของคุณอัตโนมัติ และแสดงเวลาตลาดมาดริดเทียบกับเวลาของคุณทันที
2. **ดูสถานะตลาด** แถบสีใหญ่ด้านบนบอกว่าตลาดเปิดทำการ (เขียว) อยู่ในช่วงประมูล (เหลือง) หรือปิด (แดง) พร้อมตัวนับถอยหลังถึงเหตุการณ์ถัดไป
3. **เลือกเขตเวลาอื่น** จากเมนู "เขตเวลาของคุณ" เช่น กรุงเทพฯ, จาการ์ตา (WIB), สิงคโปร์ หรือนิวยอร์ก ระบบจะจำค่าที่เลือกไว้ในเบราว์เซอร์
4. **อ่านไทม์ไลน์ 24 ชั่วโมง** แถบสีเขียวคือช่วงซื้อขายต่อเนื่อง แถบสีเหลืองคือช่วงประมูล เส้นแนวตั้งคือเวลาปัจจุบันของคุณ
5. **เทียบเวลาในตาราง** คอลัมน์ "เวลาของคุณ" จะมีเครื่องหมาย (+1 วัน) หรือ (-1 วัน) เมื่อช่วงเวลานั้นข้ามไปคนละวันกับวันที่มาดริด
6. **เช็กวันหยุดล่วงหน้า** รายการวันหยุดและวันปิดเร็วแสดงจำนวนวันที่เหลือ กดปุ่ม "เพิ่มลงปฏิทิน (.ics)" เพื่อนำเข้า Google Calendar, Apple Calendar หรือ Outlook
7. **ตั้งการแจ้งเตือน (ไม่บังคับ)** กดปุ่ม "แจ้งเตือนก่อนเปิดปิด 15 นาที" แล้วอนุญาตการแจ้งเตือนของเบราว์เซอร์ ต้องเปิดแท็บนี้ค้างไว้จึงจะแจ้งเตือน
8. **ปรับการแสดงผล** สลับโหมดมืด/สว่าง หรือกด "เต็มหน้าจอ" เพื่อใช้เป็นนาฬิกาบนจอเทรด

## ตารางเวลามาตรฐานเทียบเวลาไทย

ประเทศไทยและอินโดนีเซียฝั่ง WIB ใช้ UTC+7 เท่ากัน ตลาดเปิดวันจันทร์ถึงวันศุกร์ ยกเว้นวันหยุดของ BME

| ช่วงเวลา | เวลามาดริด | เวลาไทย/WIB ช่วง CET (ปลาย ต.ค. - ปลาย มี.ค.) | เวลาไทย/WIB ช่วง CEST (ปลาย มี.ค. - ปลาย ต.ค.) |
| --- | --- | --- | --- |
| ก่อนเปิดตลาด (Pre-open Auction) | 08:30 - 09:00 | 14:30 - 15:00 | 13:30 - 14:00 |
| ซื้อขายต่อเนื่อง (Continuous Trading) | 09:00 - 17:30 | 15:00 - 23:30 | 14:00 - 22:30 |
| ประมูลปิดตลาด (Closing Auction) | 17:30 - 17:35 | 23:30 - 23:35 | 22:30 - 22:35 |
| ซื้อขายที่ราคาปิด (Trading at Last) | 17:35 - 17:40 | 23:35 - 23:40 | 22:35 - 22:40 |

วันที่ 24 และ 31 ธันวาคมตลาดปิดเร็วที่ 14:00 น. เวลามาดริด (20:00 น. เวลาไทย) ตามปฏิทินของ BME ปี 2026 และ 2027 วันหยุดเต็มวันคือ 1 ม.ค. วันศุกร์ประเสริฐ วันจันทร์อีสเตอร์ วันแรงงาน (1 พ.ค.) และวันคริสต์มาส (25 ธ.ค.) เมื่อตรงกับวันทำการ ข้อมูลอ้างอิงจาก [BME](https://www.bolsasymercados.es/en/home.html) โปรดตรวจสอบปฏิทินล่าสุดก่อนซื้อขายเสมอ

## คำศัพท์ที่ควรรู้

- **BME (Bolsas y Mercados Españoles)** ผู้ดำเนินการตลาดหุ้น ตลาดตราสารหนี้ และตลาดอนุพันธ์ของสเปน
- **ตลาดหลักทรัพย์มาดริด** ตลาดหุ้นหลักของสเปน ซื้อขายผ่านระบบอิเล็กทรอนิกส์ที่เชื่อมตลาดหลักทรัพย์ในประเทศ
- **IBEX 35** ดัชนีหุ้น 35 ตัวที่ใหญ่และซื้อขายคล่องที่สุดในตลาดหลักทรัพย์มาดริด
- **Pre-open Auction (ก่อนเปิดตลาด)** ช่วงรับคำสั่งซื้อขายก่อนเปิด ระบบยังไม่จับคู่ทันที แต่จะคำนวณราคาเปิดจากคำสั่งทั้งหมดเมื่อสิ้นสุดช่วงนี้
- **Continuous Trading (ซื้อขายต่อเนื่อง)** ช่วงที่คำสั่งซื้อและขายถูกจับคู่ทันทีเมื่อราคาตรงกัน ถือเป็นช่วงที่ตลาด "เปิดทำการ" เต็มรูปแบบ
- **Closing Auction (ประมูลปิดตลาด)** ช่วงสั้น ๆ ท้ายวันที่ใช้กำหนดราคาปิดของหุ้นแต่ละตัว
- **Trading at Last (ซื้อขายที่ราคาปิด)** ช่วงสั้น ๆ หลังประมูลปิด ที่ซื้อขายได้เฉพาะที่ราคาปิดที่เพิ่งกำหนด
- **Auction (การประมูล)** วิธีจับคู่ที่รวบรวมคำสั่งไว้ก่อน แล้วหาราคาเดียวที่มีปริมาณจับคู่ได้มากที่สุด
- **CET (Central European Time)** เวลามาตรฐานยุโรปกลาง UTC+1 ใช้ช่วงปลายเดือนตุลาคมถึงปลายเดือนมีนาคม
- **CEST (Central European Summer Time)** เวลาฤดูร้อนยุโรปกลาง UTC+2 ใช้ช่วงปลายเดือนมีนาคมถึงปลายเดือนตุลาคม
- **DST (Daylight Saving Time)** การปรับนาฬิกาเดินหน้าหรือถอยหลังตามฤดูกาล ทำให้ส่วนต่างเวลากับไทยเปลี่ยนไป 1 ชั่วโมง
- **UTC offset** ส่วนต่างจากเวลามาตรฐานสากล เช่น UTC+7 คือเร็วกว่า UTC เจ็ดชั่วโมง
- **เขตเวลา (Time zone)** พื้นที่ที่ใช้เวลาเดียวกัน เช่น Asia/Bangkok หรือ Europe/Madrid
- **วันปิดเร็ว (Half-day)** วันที่ตลาดปิดก่อนเวลาปกติ ของ BME คือ 24 และ 31 ธันวาคม ปิดที่ 14:00 น. เวลามาดริด
- **วันหยุดตลาด (Non-trading day)** วันที่ไม่มีการซื้อขายเลย รวมถึงเสาร์และอาทิตย์
- **ไฟล์ .ics** ไฟล์ปฏิทินมาตรฐานที่นำเข้า Google Calendar, Apple Calendar และ Outlook ได้
- **แจ้งเตือนเบราว์เซอร์ (Notification)** ข้อความเด้งเตือนจากเบราว์เซอร์ ทำงานเมื่อเปิดแท็บของหน้านี้ค้างไว้เท่านั้น