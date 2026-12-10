---
title: เวลาเปิดปิด Nasdaq สตอกโฮล์ม ออนไลน์ ฟรี
h1: เวลาเปิดปิด Nasdaq สตอกโฮล์ม
description: ดูเวลาเปิดปิด Nasdaq สตอกโฮล์มแบบเรียลไทม์ นับถอยหลังก่อนเปิดปิด แปลงเป็นเวลาไทยอัตโนมัติ พร้อมตารางวันหยุดตลาดและวันปิดครึ่งวันปี 2026 เลือกเขตเวลาได้ ฟรี
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-10T09:00:00+07:00'
weight: 207
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิด Nasdaq สตอกโฮล์ม
- เวลาเปิดปิด Nasdaq สตอกโฮล์ม ออนไลน์
- เวลาและนาฬิกา
- ตลาดหุ้นสวีเดนเปิดกี่โมง
- วันหยุดตลาดหุ้นสตอกโฮล์ม
- Nasdaq Stockholm trading hours
---

ตรวจสอบว่า Nasdaq สตอกโฮล์ม (ตลาดหุ้นสวีเดน) **เปิดหรือปิดอยู่ตอนนี้** พร้อมนับถอยหลังถึงช่วงถัดไป แปลงเวลาเป็นเขตเวลาของคุณอัตโนมัติ และดูวันหยุดหรือวันปิดครึ่งวันล่วงหน้า

<div class="sx-app" id="sx-app">
<noscript>กรุณาเปิดใช้งาน JavaScript เพื่อดูสถานะตลาดแบบเรียลไทม์ ตารางเวลาแบบคงที่อยู่ด้านล่างของหน้านี้</noscript>
<div class="sx-card sx-hero">
<div class="sx-st" id="sx-st" role="status" aria-live="polite">กำลังโหลด…</div>
<div class="sx-m" id="sx-sub"></div>
<div class="sx-cd" id="sx-cd">--:--:--</div>
<div class="sx-m" id="sx-lb"></div>
<div class="sx-m" id="sx-nx"></div>
</div>
<div class="sx-ctl">
<label>เขตเวลาของคุณ <select id="sx-tz"></select></label>
<label>รูปแบบเวลา <select id="sx-h12"><option value="0">24 ชั่วโมง</option><option value="1">12 ชั่วโมง (AM/PM)</option></select></label>
</div>
<div class="sx-grid">
<div class="sx-card"><div class="sx-k">เวลาสตอกโฮล์ม</div><div class="sx-big" id="sx-c1">--:--:--</div><div class="sx-m" id="sx-d1"></div><div class="sx-m" id="sx-z1"></div></div>
<div class="sx-card"><div class="sx-k">เวลาของคุณ</div><div class="sx-big" id="sx-c2">--:--:--</div><div class="sx-m" id="sx-d2"></div><div class="sx-m" id="sx-z2"></div></div>
</div>
<div class="sx-card"><div class="sx-m" id="sx-dst"></div></div>
<h3 id="sx-th">ตารางช่วงซื้อขาย</h3>
<div class="sx-sc"><table class="sx-t"><thead><tr><th>ช่วงเวลา</th><th>สตอกโฮล์ม</th><th>เวลาของคุณ</th></tr></thead><tbody id="sx-tb"></tbody></table></div>
<h3>วันหยุดและวันปิดครึ่งวัน <select id="sx-yr" aria-label="เลือกปี"></select></h3>
<div class="sx-sc"><table class="sx-t"><thead><tr><th>วันที่</th><th>วันหยุด</th><th>สถานะ</th></tr></thead><tbody id="sx-hb"></tbody></table></div>
<p class="sx-m" id="sx-note"></p>
</div>
<style>
.sx-app{max-width:760px;margin:1rem 0;font-variant-numeric:tabular-nums}
.sx-app *{box-sizing:border-box}
.sx-card{border:1px solid rgba(128,128,128,.35);background:rgba(128,128,128,.07);border-radius:12px;padding:14px 16px;margin:10px 0}
.sx-hero{text-align:center}
.sx-st{display:inline-block;font-size:1.3rem;font-weight:700;padding:6px 18px;border-radius:999px;color:#fff;background:#6b7280}
.sx-st.open{background:#15803d}
.sx-st.pre{background:#b45309}
.sx-st.post{background:#1d4ed8}
.sx-st.closed{background:#b91c1c}
.sx-cd{font-size:2.2rem;font-weight:700;margin:8px 0 2px;line-height:1.2}
.sx-big{font-size:1.9rem;font-weight:700;line-height:1.2}
.sx-k{font-size:.85rem;opacity:.75}
.sx-m{font-size:.9rem;opacity:.85;margin:2px 0}
.sx-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:10px}
.sx-grid .sx-card{margin:0}
.sx-ctl{display:flex;flex-wrap:wrap;gap:10px;margin:10px 0}
.sx-ctl label{font-size:.9rem;display:flex;flex-direction:column;gap:4px}
.sx-app select{font:inherit;padding:6px 8px;border-radius:8px;max-width:100%}
.sx-sc{overflow-x:auto}
.sx-t{width:100%;border-collapse:collapse;font-size:.92rem}
.sx-t th,.sx-t td{border-bottom:1px solid rgba(128,128,128,.3);padding:7px 8px;text-align:left}
.sx-t tr.past{opacity:.5}
.sx-t tr.next{background:rgba(180,83,9,.15)}
</style>
<script>
(function () {
  "use strict";
  var SE = "Europe/Stockholm";
  var $ = function (i) { return document.getElementById(i); };
  if (!$("sx-st")) { return; }
  var C = {}, tz = "UTC", h12 = false, lastKey = 0, yr = 0;
  function F(z, loc, o) {
    var k = z + loc + JSON.stringify(o);
    if (!C[k]) { o.timeZone = z; C[k] = new Intl.DateTimeFormat(loc, o); }
    return C[k];
  }
  function P(ms, z) {
    var o = {};
    F(z, "en-US", { hourCycle: "h23", year: "numeric", month: "numeric", day: "numeric", hour: "numeric", minute: "numeric", second: "numeric" })
      .formatToParts(new Date(ms)).forEach(function (x) { o[x.type] = x.value; });
    return { y: +o.year, m: +o.month, d: +o.day, h: +o.hour % 24, i: +o.minute, s: +o.second };
  }
  function O(ms, z) {
    var p = P(ms, z);
    return Date.UTC(p.y, p.m - 1, p.d, p.h, p.i, p.s) - Math.floor(ms / 1000) * 1000;
  }
  function T(y, m, d, h, i, z) {
    var g = Date.UTC(y, m - 1, d, h, i), t = g - O(g, z);
    return g - O(t, z);
  }
  function A(y, m, d, n) {
    var x = new Date(Date.UTC(y, m - 1, d + n));
    return { y: x.getUTCFullYear(), m: x.getUTCMonth() + 1, d: x.getUTCDate() };
  }
  function W(o) { return new Date(Date.UTC(o.y, o.m - 1, o.d)).getUTCDay(); }
  function K(o) { return o.y * 10000 + o.m * 100 + o.d; }
  function wk(o) { var w = W(o); return w > 0 && 6 > w; }
  function p2(n) { return (n > 9 ? "" : "0") + n; }
  function hm(n) { return p2(Math.floor(n / 60)) + ":" + p2(n % 60); }
  function E(tag, txt, par) {
    var e = document.createElement(tag);
    if (txt != null) { e.textContent = txt; }
    if (par) { par.appendChild(e); }
    return e;
  }
  function clr(e) { while (e.firstChild) { e.removeChild(e.firstChild); } }
  function tm(ms, z, sec) {
    var o = { hour: "2-digit", minute: "2-digit", hour12: h12 };
    if (sec) { o.second = "2-digit"; }
    return F(z, "en-GB", o).format(new Date(ms));
  }
  function dt(ms, z) {
    return F(z, "th-u-ca-gregory", { weekday: "long", day: "numeric", month: "long", year: "numeric" }).format(new Date(ms));
  }
  function dl(o) {
    return F("UTC", "th-u-ca-gregory", { weekday: "short", day: "numeric", month: "short", year: "numeric" }).format(new Date(Date.UTC(o.y, o.m - 1, o.d)));
  }
  /* Kalender Nasdaq Stockholm: c = tutup seharian, h = tutup setengah hari */
  var CC = {};
  function cal(y) {
    if (CC[y]) { return CC[y]; }
    var M = {}, a = y % 19, b = Math.floor(y / 100), c = y % 100, d = Math.floor(b / 4),
      f = Math.floor((b + 8) / 25), g = Math.floor((b - f + 1) / 3), h = (19 * a + b - d - g + 15) % 30,
      i = Math.floor(c / 4), k = c % 4, l = (32 + 2 * (b % 4) + 2 * i - h - k) % 7,
      m = Math.floor((a + 11 * h + 22 * l) / 451), mo = Math.floor((h + l - 7 * m + 114) / 31),
      da = (h + l - 7 * m + 114) % 31 + 1, E0 = { y: y, m: mo, d: da }, j, s;
    function put(o, n, t, name) {
      var q = A(o.y, o.m, o.d, n);
      if (wk(q)) { M[K(q)] = { y: q.y, m: q.m, d: q.d, t: t, n: name }; }
    }
    put({ y: y, m: 1, d: 6 }, -1, "h", "วันก่อนเอพิฟานี");
    put(E0, -3, "h", "Maundy Thursday");
    put({ y: y, m: 4, d: 30 }, 0, "h", "Walpurgis Night");
    put(E0, 38, "h", "วันก่อน Ascension Day");
    for (j = 0; 7 > j; j++) { s = A(y, 10, 31, j); if (W(s) === 6) { put(s, -1, "h", "ศุกร์ก่อน All Saints' Day"); break; } }
    put({ y: y, m: 1, d: 1 }, 0, "c", "วันขึ้นปีใหม่");
    put({ y: y, m: 1, d: 6 }, 0, "c", "เอพิฟานี (Epiphany)");
    put(E0, -2, "c", "Good Friday");
    put(E0, 1, "c", "Easter Monday");
    put({ y: y, m: 5, d: 1 }, 0, "c", "วันแรงงาน");
    put(E0, 39, "c", "Ascension Day");
    put({ y: y, m: 6, d: 6 }, 0, "c", "วันชาติสวีเดน");
    for (j = 0; 7 > j; j++) { s = A(y, 6, 19, j); if (W(s) === 5) { put(s, 0, "c", "Midsummer Eve"); break; } }
    put({ y: y, m: 12, d: 24 }, 0, "c", "คริสต์มาสอีฟ");
    put({ y: y, m: 12, d: 25 }, 0, "c", "วันคริสต์มาส");
    put({ y: y, m: 12, d: 26 }, 0, "c", "Boxing Day");
    put({ y: y, m: 12, d: 31 }, 0, "c", "วันสิ้นปี");
    CC[y] = M;
    return M;
  }
  function day(o) { return wk(o) ? (cal(o.y)[K(o)] || { t: "n" }) : { t: "w" }; }
  function trd(x) { return x.t === "n" || x.t === "h"; }
  function nextTD(o) {
    for (var j = 1; 15 > j; j++) { var q = A(o.y, o.m, o.d, j); if (trd(day(q))) { return q; } }
    return o;
  }
  function S(t) {
    return t === "h"
      ? [[480, 540, "pre"], [540, 775, "cont"], [775, 780, "auc"], [780, 785, "post"]]
      : [[480, 540, "pre"], [540, 1045, "cont"], [1045, 1050, "auc"], [1050, 1055, "post"]];
  }
  var L = {
    pre: ["ก่อนเปิด (Pre-open)", "pre"],
    cont: ["ซื้อขายต่อเนื่อง (Continuous Trading)", "open"],
    auc: ["ประมูลปิดตลาด (Closing Auction)", "pre"],
    post: ["หลังปิด (Post-trade)", "post"]
  };
  function zl(z, n) {
    var f = O(n, z) / 36e5;
    return "UTC" + (f >= 0 ? "+" : "-") + Math.abs(f);
  }
  function pref(k, v) {
    try { if (v === undefined) { return window.localStorage.getItem(k); } window.localStorage.setItem(k, v); } catch (e) { return null; }
    return null;
  }
  function render() {
    var n = Date.now(), p = P(n, SE), o = { y: p.y, m: p.m, d: p.d }, dy = day(o), ref = trd(dy) ? o : nextTD(o),
      rd = day(ref), tb = $("sx-tb"), df = (O(n, tz) - O(n, SE)) / 36e5, nx, best = 0, j;
    $("sx-z1").textContent = (O(n, SE) === 36e5 ? "เวลาฤดูหนาว CET, " : "เวลาออมแสง CEST, ") + zl(SE, n);
    $("sx-z2").textContent = tz + ", " + zl(tz, n) + (df === 0 ? " (เท่ากับสตอกโฮล์ม)" : (df > 0 ? " (เร็วกว่าสตอกโฮล์ม " : " (ช้ากว่าสตอกโฮล์ม ") + Math.abs(df) + " ชม.)");
    $("sx-th").textContent = "ตารางช่วงซื้อขาย — " + (ref === o ? "วันนี้ " : "วันซื้อขายถัดไป ") + dl(ref) + (rd.t === "h" ? " (ปิดครึ่งวัน)" : "");
    clr(tb);
    S(rd.t).forEach(function (s) {
      var tr = E("tr", null, tb), a = T(ref.y, ref.m, ref.d, Math.floor(s[0] / 60), s[0] % 60, SE), b = T(ref.y, ref.m, ref.d, Math.floor(s[1] / 60), s[1] % 60, SE),
        sh = Math.round((Date.UTC(P(a, tz).y, P(a, tz).m - 1, P(a, tz).d) - Date.UTC(ref.y, ref.m - 1, ref.d)) / 864e5);
      E("td", L[s[2]][0], tr);
      E("td", hm(s[0]) + "–" + hm(s[1]), tr);
      E("td", tm(a, tz) + "–" + tm(b, tz) + (sh !== 0 ? " (" + (sh > 0 ? "+" : "") + sh + " วัน)" : ""), tr);
    });
    /* วันหยุดถัดไป */
    [cal(p.y), cal(p.y + 1)].forEach(function (M) {
      Object.keys(M).forEach(function (k) { k = +k; if (k > K(o) && (best === 0 || best > k)) { best = k; nx = M[k]; } });
    });
    $("sx-nx").textContent = nx
      ? "วันหยุด/ปิดครึ่งวันถัดไป: " + dl(nx) + " · " + nx.n + " (" + (nx.t === "c" ? "ปิดทั้งวัน" : "ปิดครึ่งวัน") + ") อีก " +
        Math.round((Date.UTC(nx.y, nx.m - 1, nx.d) - Date.UTC(o.y, o.m - 1, o.d)) / 864e5) + " วัน"
      : "";
    /* เวลาออมแสง */
    var ls = function (yy, mm) { var x = new Date(Date.UTC(yy, mm - 1, 31)); return Date.UTC(yy, mm - 1, 31 - x.getUTCDay(), 1); };
    var cands = [ls(p.y, 3), ls(p.y, 10), ls(p.y + 1, 3)], ch = 0;
    for (j = 0; 3 > j; j++) { if (cands[j] > n) { ch = cands[j]; break; } }
    var d1 = (O(ch - 36e5, tz) - O(ch - 36e5, SE)) / 36e5, d2 = (O(ch + 36e5, tz) - O(ch + 36e5, SE)) / 36e5;
    $("sx-dst").textContent = "เวลายุโรปเปลี่ยนครั้งถัดไป: " + dt(ch, SE) + " — ส่วนต่างเวลากับเขตเวลาของคุณจะเปลี่ยนจาก " + d1 + " เป็น " + d2 + " ชม.";
    renderYear(p.y);
  }
  function renderYear(cur) {
    var sel = $("sx-yr"), hb = $("sx-hb"), M, keys, today = K(P(Date.now(), SE)), first = true;
    if (!sel.options.length) {
      for (var y = cur - 1; cur + 3 > y; y++) { var op = E("option", String(y), sel); op.value = y; }
      sel.value = cur;
    }
    yr = +sel.value;
    M = cal(yr);
    keys = Object.keys(M).map(Number).sort(function (a, b) { return a - b; });
    clr(hb);
    keys.forEach(function (k) {
      var r = M[k], tr = E("tr", null, hb);
      if (today > k) { tr.className = "past"; } else if (first) { tr.className = "next"; first = false; }
      E("td", dl(r), tr);
      E("td", r.n, tr);
      E("td", r.t === "c" ? "ปิดทั้งวัน" : "ปิดครึ่งวัน (ซื้อขายถึง 12:55 น. เวลาสวีเดน = " + tm(T(r.y, r.m, r.d, 12, 55, SE), tz) + " เวลาของคุณ)", tr);
    });
    $("sx-note").textContent = (yr === 2025 || yr === 2026)
      ? "ข้อมูลปี " + yr + " ตรวจกับตารางของ Nasdaq แล้ว"
      : "ข้อมูลปี " + yr + " คำนวณจากรูปแบบวันหยุดเดิม โปรดตรวจสอบกับประกาศของ Nasdaq อีกครั้ง";
  }
  function tick() {
    var n = Date.now(), p = P(n, SE), o = { y: p.y, m: p.m, d: p.d }, dy = day(o), mn = p.h * 60 + p.i,
      sg = trd(dy) ? S(dy.t) : [], cur = null, tg, lb, q, s, st = $("sx-st"), sub;
    sg.forEach(function (x) { if (mn >= x[0] && x[1] > mn) { cur = x; } });
    if (cur) {
      tg = T(o.y, o.m, o.d, Math.floor(cur[1] / 60), cur[1] % 60, SE);
      lb = cur[2] === "cont" ? "จะเข้าช่วง Closing Auction ใน" : cur[2] === "pre" ? "เปิดซื้อขายต่อเนื่องใน" : cur[2] === "auc" ? "ประกาศราคาปิดใน" : "จบช่วงหลังปิดใน";
      st.textContent = cur[2] === "cont" ? "เปิดอยู่" : L[cur[2]][0];
      st.className = "sx-st " + L[cur[2]][1];
    } else {
      q = (trd(dy) && 540 > mn) ? o : nextTD(o);
      tg = T(q.y, q.m, q.d, 9, 0, SE);
      lb = "เปิดซื้อขายครั้งถัดไปใน";
      st.textContent = "ปิด";
      st.className = "sx-st closed";
    }
    sub = dy.t === "w" ? "วันนี้เป็นวันเสาร์หรืออาทิตย์ ตลาดไม่เปิดทำการ"
      : dy.t === "c" ? "วันนี้ตลาดปิดทั้งวัน: " + dy.n
      : dy.t === "h" ? "วันนี้ปิดครึ่งวัน (" + dy.n + ") ซื้อขายต่อเนื่องถึง 12:55 น. เวลาสวีเดน"
      : "วันซื้อขายปกติ: 09:00–17:25 น. เวลาสวีเดน (ราคาปิดประกาศ 17:30 น.)";
    $("sx-sub").textContent = sub;
    s = Math.max(0, Math.floor((tg - n) / 1000));
    $("sx-cd").textContent = (s >= 86400 ? Math.floor(s / 86400) + " วัน " : "") + p2(Math.floor(s % 86400 / 3600)) + ":" + p2(Math.floor(s % 3600 / 60)) + ":" + p2(s % 60);
    $("sx-lb").textContent = lb + " (" + dt(tg, tz) + " " + tm(tg, tz) + " เวลาของคุณ)";
    $("sx-c1").textContent = tm(n, SE, 1);
    $("sx-d1").textContent = dt(n, SE);
    $("sx-c2").textContent = tm(n, tz, 1);
    $("sx-d2").textContent = dt(n, tz);
    if (lastKey !== K(o)) { lastKey = K(o); render(); }
  }
  function init() {
    var det = "UTC", list = [["Asia/Bangkok", "ไทย (ICT, UTC+7)"], ["Asia/Jakarta", "อินโดนีเซียตะวันตก (WIB)"], ["Asia/Makassar", "WITA"], ["Asia/Jayapura", "WIT"],
      ["Asia/Singapore", "สิงคโปร์"], ["Asia/Hong_Kong", "ฮ่องกง"], ["Asia/Tokyo", "โตเกียว"], ["Europe/London", "ลอนดอน"], ["America/New_York", "นิวยอร์ก"], ["UTC", "UTC"]],
      sel = $("sx-tz"), saved = pref("sx-tz"), seen = {};
    try { det = Intl.DateTimeFormat().resolvedOptions().timeZone || "UTC"; } catch (e) { det = "UTC"; }
    list.unshift([det, "เขตเวลาของอุปกรณ์ (" + det + ")"]);
    list.forEach(function (x) {
      if (seen[x[0]]) { return; }
      try { F(x[0], "en-US", {}); } catch (e) { return; }
      seen[x[0]] = 1;
      var op = E("option", x[1], sel); op.value = x[0];
    });
    tz = (saved && seen[saved]) ? saved : det;
    if (!seen[tz]) { tz = "UTC"; }
    sel.value = tz;
    h12 = pref("sx-h12") === "1";
    $("sx-h12").value = h12 ? "1" : "0";
    sel.onchange = function () { tz = sel.value; pref("sx-tz", tz); render(); tick(); };
    $("sx-h12").onchange = function () { h12 = this.value === "1"; pref("sx-h12", this.value); render(); tick(); };
    $("sx-yr").onchange = function () { renderYear(P(Date.now(), SE).y); };
    tick();
    setInterval(tick, 1000);
  }
  try { init(); } catch (err) { $("sx-st").textContent = "ไม่สามารถโหลดเครื่องมือได้ กรุณาใช้ตารางด้านล่าง"; }
})();
</script>

## วิธีใช้งานเครื่องมือ

1. **ดูสถานะตลาด** ป้ายสีด้านบนบอกทันทีว่าตลาด "เปิดอยู่", "ก่อนเปิด", "Closing Auction", "หลังปิด" หรือ "ปิด" พร้อมตัวนับถอยหลังถึงช่วงถัดไป
2. **เลือกเขตเวลา** เครื่องมือตรวจจับเขตเวลาของอุปกรณ์ให้อัตโนมัติ เปลี่ยนได้ที่ช่อง "เขตเวลาของคุณ" และระบบจะจำค่าที่เลือกไว้
3. **อ่านตารางช่วงซื้อขาย** คอลัมน์ "สตอกโฮล์ม" คือเวลาท้องถิ่นของตลาด ส่วน "เวลาของคุณ" แปลงให้แล้ว ถ้ามีเครื่องหมาย (+1 วัน) แปลว่าช่วงนั้นข้ามไปวันถัดไปในเขตเวลาของคุณ
4. **เช็กวันหยุด** เลื่อนลงไปที่ตารางวันหยุด เลือกปีได้ แถวสีส้มคือวันหยุดหรือวันปิดครึ่งวันที่จะมาถึงเป็นลำดับถัดไป
5. **ระวังช่วงเปลี่ยนเวลาออมแสง** กล่องข้อมูลใต้นาฬิกาจะบอกวันที่เวลายุโรปเปลี่ยนและส่วนต่างเวลาใหม่กับโซนของคุณ
6. **สลับ 12/24 ชั่วโมง** เลือกรูปแบบที่อ่านง่ายที่สุดได้ที่ช่อง "รูปแบบเวลา"

## ตารางเวลาซื้อขาย Nasdaq สตอกโฮล์ม (วันซื้อขายปกติ)

| ช่วงเวลา | สตอกโฮล์ม | ไทย/WIB ช่วงฤดูหนาว (CET, +6 ชม.) | ไทย/WIB ช่วงออมแสง (CEST, +5 ชม.) |
| --- | --- | --- | --- |
| Pre-open | 08:00–09:00 | 14:00–15:00 | 13:00–14:00 |
| ซื้อขายต่อเนื่อง | 09:00–17:25 | 15:00–23:25 | 14:00–22:25 |
| Closing Auction | 17:25–17:30 | 23:25–23:30 | 22:25–22:30 |
| Post-trade | 17:30–17:35 | 23:30–23:35 | 22:30–22:35 |

ตลาดเปิดวันจันทร์ถึงศุกร์ ปิดเสาร์–อาทิตย์ ในวันปิดครึ่งวัน การซื้อขายต่อเนื่องจะจบเวลา 12:55 น. ตามด้วย Closing Auction ถึง 13:00 น.

## วันหยุดตลาดปี 2026

- **ปิดทั้งวัน:** 1 ม.ค., 6 ม.ค., 3 เม.ย., 6 เม.ย., 1 พ.ค., 14 พ.ค., 19 มิ.ย., 24 ธ.ค., 25 ธ.ค., 31 ธ.ค.
- **ปิดครึ่งวัน:** 5 ม.ค., 2 เม.ย., 30 เม.ย., 13 พ.ค., 30 ต.ค.

## คำศัพท์ที่ควรรู้

| คำศัพท์ | ความหมายสั้น ๆ |
| --- | --- |
| Nasdaq Stockholm (XSTO) | ตลาดหลักทรัพย์หลักของสวีเดน ดำเนินการโดย Nasdaq Nordic |
| CET | Central European Time เวลามาตรฐานยุโรปกลาง UTC+1 ใช้ช่วงฤดูหนาว |
| CEST | Central European Summer Time เวลาออมแสงยุโรปกลาง UTC+2 ใช้ช่วงฤดูร้อน |
| DST | Daylight Saving Time การปรับนาฬิกาเร็วขึ้น 1 ชั่วโมงในฤดูร้อน ยุโรปเปลี่ยนวันอาทิตย์สุดท้ายของเดือนมีนาคมและตุลาคม |
| Pre-open | ช่วงก่อนเปิดตลาดที่รับคำสั่งซื้อขายล่วงหน้า ยังไม่จับคู่ซื้อขาย |
| Opening Auction | การประมูลเพื่อกำหนดราคาเปิด ณ เวลา 09:00 น. |
| Continuous Trading | ช่วงซื้อขายต่อเนื่อง จับคู่คำสั่งซื้อขายทันทีที่ราคาตรงกัน |
| Closing Auction | ช่วงประมูลปิดตลาด รวบรวมคำสั่งเพื่อกำหนดราคาปิด |
| Closing Price | ราคาปิดที่ได้จาก Closing Auction ใช้เป็นราคาอ้างอิงของวัน |
| Post-trade | ช่วงหลังปิดที่รายงานและแก้ไขรายการซื้อขายที่เสร็จแล้ว |
| ปิดครึ่งวัน (Half-day) | วันที่ตลาดปิดเร็วกว่าปกติ มักเป็นวันก่อนวันหยุดสำคัญ |
| UTC | เวลาสากลเชิงพิกัด ใช้เป็นฐานอ้างอิงเวลาทั่วโลก ไทยคือ UTC+7 |
| OMXS30 | ดัชนีหุ้น 30 ตัวที่มีสภาพคล่องสูงสุดในตลาดสตอกโฮล์ม |
| First North | ตลาดสำหรับบริษัทขนาดเล็กและกำลังเติบโต ซื้อขายบนระบบของ Nasdaq สตอกโฮล์มเช่นกัน |

## คำถามที่พบบ่อย

**Nasdaq สตอกโฮล์มเปิดกี่โมงตามเวลาไทย?**
ซื้อขายต่อเนื่องเวลา 09:00–17:25 น. ตามเวลาสวีเดน ตรงกับ 15:00–23:25 น. ของไทยช่วงฤดูหนาว และ 14:00–22:25 น. ช่วงเวลาออมแสง

**ทำไมเวลาเปิดตามเวลาไทยเปลี่ยนไปในบางช่วงของปี?**
สวีเดนใช้เวลาออมแสงแต่ไทยไม่ใช้ ส่วนต่างเวลาจึงเปลี่ยนระหว่าง 5 และ 6 ชั่วโมง เครื่องมือนี้คำนวณให้อัตโนมัติ

**วันนี้ตลาดสตอกโฮล์มเปิดหรือไม่?**
ดูป้ายสถานะด้านบนของหน้านี้ ตลาดปิดเสาร์–อาทิตย์และวันหยุดตามตาราง เช่น คริสต์มาสอีฟและวันสิ้นปี

**ราคาปิดประกาศเมื่อไร?**
โดยปกติเวลา 17:30 น. ตามเวลาสวีเดน หลังจบ Closing Auction

> ข้อมูลอ้างอิงจากตารางเวลาของ Nasdaq Nordic ปรับปรุงล่าสุด 10 ธันวาคม 2026 การปิดฉุกเฉินหรือการเปลี่ยนตารางกะทันหันอาจไม่ปรากฏที่นี่ โปรดตรวจสอบประกาศทางการก่อนส่งคำสั่งซื้อขาย เนื้อหานี้ไม่ใช่คำแนะนำการลงทุน

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[
{"@type":"Question","name":"Nasdaq สตอกโฮล์มเปิดกี่โมงตามเวลาไทย?","acceptedAnswer":{"@type":"Answer","text":"ซื้อขายต่อเนื่องเวลา 09:00-17:25 น. ตามเวลาสวีเดน ตรงกับ 15:00-23:25 น. ของไทยช่วงฤดูหนาว และ 14:00-22:25 น. ช่วงเวลาออมแสง"}},
{"@type":"Question","name":"ทำไมเวลาเปิดตามเวลาไทยเปลี่ยนไปในบางช่วงของปี?","acceptedAnswer":{"@type":"Answer","text":"สวีเดนใช้เวลาออมแสงแต่ไทยไม่ใช้ ส่วนต่างเวลาจึงเปลี่ยนระหว่าง 5 และ 6 ชั่วโมง"}},
{"@type":"Question","name":"ราคาปิดของ Nasdaq สตอกโฮล์มประกาศเมื่อไร?","acceptedAnswer":{"@type":"Answer","text":"โดยปกติเวลา 17:30 น. ตามเวลาสวีเดน หลังจบ Closing Auction"}}
]}
</script>