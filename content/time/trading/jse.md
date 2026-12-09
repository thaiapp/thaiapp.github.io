---
title: เวลาเปิดปิด ตลาดหลักทรัพย์โจฮันเนสเบิร์ก ฟรี
h1: เวลาเปิดปิด ตลาดหลักทรัพย์โจฮันเนสเบิร์ก
description: ตรวจสอบเวลาเปิดปิด ตลาดหลักทรัพย์โจฮันเนสเบิร์ก (JSE) ตอนนี้เปิดหรือปิด นับถอยหลังเรียลไทม์ แปลงเป็นเวลาไทย WIB ดูวันหยุดและเวลาซื้อขายทับซ้อนตลาดอื่น
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-09T09:00:00+07:00'
weight: 205
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิด ตลาดหลักทรัพย์โจฮันเนสเบิร์ก
- เวลาเปิดปิด ตลาดหลักทรัพย์โจฮันเนสเบิร์ก ออนไลน์
- เวลาและนาฬิกา
- JSE เปิดกี่โมง
- JSE trading hours
- ตลาดหุ้นแอฟริกาใต้ เวลาเปิดปิด
- ตลาดหุ้นแอฟริกาใต้ วันหยุด
- JSE เวลาไทย
---

<style>
.jse-tool{line-height:1.55;margin:1rem 0 2rem}
.jse-tool *{box-sizing:border-box}
.jse-card{border:1px solid rgba(128,128,128,.35);border-radius:14px;padding:16px;margin:0 0 16px;background:rgba(128,128,128,.06)}
.jse-hero{text-align:center}
.jse-badge{display:inline-block;padding:6px 18px;border-radius:999px;font-weight:700;font-size:1.1rem;border:2px solid transparent}
.jse-open{background:rgba(34,170,90,.18);border-color:rgba(34,170,90,.85)}
.jse-auction{background:rgba(240,170,20,.2);border-color:rgba(240,170,20,.95)}
.jse-closed{background:rgba(220,60,60,.15);border-color:rgba(220,60,60,.85)}
.jse-sub{margin:.5rem 0 0;opacity:.85}
.jse-cl{margin:.9rem 0 0;opacity:.85;font-size:.95rem}
.jse-cd{font-size:2.1rem;font-weight:700;font-variant-numeric:tabular-nums;margin:.1rem 0 .4rem}
.jse-clocks{display:flex;flex-wrap:wrap;gap:8px 24px;justify-content:center;font-size:.95rem;font-variant-numeric:tabular-nums}
.jse-controls{display:flex;flex-wrap:wrap;gap:12px;align-items:center}
.jse-controls label{font-weight:600}
.jse-tool select,.jse-tool button{font:inherit;padding:8px 12px;border-radius:8px;border:1px solid rgba(128,128,128,.55);background:rgba(128,128,128,.1);color:inherit;cursor:pointer}
.jse-tool button:hover{background:rgba(128,128,128,.22)}
.jse-small{font-size:.85rem;opacity:.8;margin:.5rem 0 0}
.jse-scroll{overflow-x:auto}
.jse-tool table{width:100%;border-collapse:collapse;min-width:520px}
.jse-tool th,.jse-tool td{padding:8px 10px;border-bottom:1px solid rgba(128,128,128,.3);text-align:left;vertical-align:top}
.jse-tool th{font-weight:700;white-space:nowrap}
.jse-h{margin:0 0 .6rem;font-size:1.25rem;font-weight:700}
.jse-bar{position:relative;height:30px;border-radius:8px;border:1px solid rgba(128,128,128,.45);background:rgba(128,128,128,.08);overflow:hidden}
.jse-seg{position:absolute;top:0;height:100%}
.jse-s-pre{background:rgba(240,170,20,.6)}
.jse-s-cont{background:rgba(34,170,90,.6)}
.jse-s-close{background:rgba(240,170,20,.6)}
.jse-nowline{position:absolute;top:0;width:3px;height:100%;background:rgba(220,60,60,.95);left:0}
.jse-ticks{display:flex;justify-content:space-between;font-size:.8rem;opacity:.75;margin-top:4px}
.jse-legend{display:flex;flex-wrap:wrap;gap:6px 16px;font-size:.85rem;margin-top:8px}
.jse-dot{display:inline-block;width:12px;height:12px;border-radius:3px;margin-right:6px;vertical-align:middle}
.jse-past{opacity:.5}
.jse-next{background:rgba(34,170,90,.14)}
.jse-err{color:#c33;font-weight:700}
@media (max-width:600px){.jse-cd{font-size:1.7rem}}
</style>
<div id="jse-tool" class="jse-tool">
<div class="jse-card jse-hero">
<div id="jse-badge" class="jse-badge jse-closed">กำลังโหลด...</div>
<p id="jse-sub" class="jse-sub" aria-live="polite"></p>
<p id="jse-cl" class="jse-cl"></p>
<div id="jse-cd" class="jse-cd">--:--:--</div>
<div class="jse-clocks"><span id="jse-clock-sast"></span><span id="jse-clock-you"></span></div>
</div>
<div class="jse-card">
<div class="jse-controls">
<label for="jse-tz">เขตเวลาของคุณ</label>
<select id="jse-tz"></select>
<button type="button" id="jse-ics">ดาวน์โหลดปฏิทิน (.ics)</button>
<label><input type="checkbox" id="jse-alert"> แจ้งเตือนก่อนเปิด 15 นาที</label>
</div>
<p id="jse-alertmsg" class="jse-small"></p>
</div>
<div class="jse-card">
<h2 class="jse-h">ช่วงซื้อขายของ JSE <span id="jse-sess-date"></span></h2>
<div class="jse-scroll">
<table>
<thead><tr><th>ช่วงเวลา</th><th>แอฟริกาใต้ (SAST)</th><th>เวลาของคุณ</th><th>คำอธิบาย</th></tr></thead>
<tbody id="jse-sessions"></tbody>
</table>
</div>
<p class="jse-small">ตารางจะเปลี่ยนไปแสดงวันทำการถัดไปโดยอัตโนมัติเมื่อปิดตลาดแล้ว</p>
</div>
<div class="jse-card">
<h2 class="jse-h">แถบเวลา 24 ชั่วโมง (ตามเขตเวลาของคุณ)</h2>
<div id="jse-bar" class="jse-bar"><div id="jse-nowline" class="jse-nowline"></div></div>
<div class="jse-ticks"><span>00:00</span><span>06:00</span><span>12:00</span><span>18:00</span><span>24:00</span></div>
<div class="jse-legend"><span><i class="jse-dot jse-s-cont"></i>ซื้อขายต่อเนื่อง</span><span><i class="jse-dot jse-s-pre"></i>ก่อนเปิด / ประมูล</span><span><i class="jse-dot" style="background:rgba(220,60,60,.95)"></i>ตอนนี้</span></div>
</div>
<div class="jse-card">
<h2 class="jse-h">เวลาซื้อขายทับซ้อนกับตลาดหุ้นอื่น</h2>
<div class="jse-scroll">
<table>
<thead><tr><th>ตลาด</th><th>เวลาหลักของตลาด (เวลาท้องถิ่น)</th><th>ช่วงที่ทับซ้อนกับ JSE (เวลาของคุณ)</th><th>ระยะเวลา</th></tr></thead>
<tbody id="jse-overlap"></tbody>
</table>
</div>
<p class="jse-small">คำนวณจากช่วงซื้อขายหลักโดยประมาณ ไม่รวมพักกลางวันและวันหยุดของแต่ละตลาด และปรับตามเวลาออมแสง (DST) ของแต่ละประเทศให้อัตโนมัติ</p>
</div>
<div class="jse-card">
<h2 class="jse-h">ส่วนต่างเวลากับแอฟริกาใต้ ณ ตอนนี้</h2>
<div class="jse-scroll">
<table>
<thead><tr><th>เขตเวลา</th><th>UTC</th><th>เทียบกับ JSE</th></tr></thead>
<tbody id="jse-offsets"></tbody>
</table>
</div>
<p class="jse-small">แอฟริกาใต้ไม่ใช้เวลาออมแสง จึงเป็น UTC+2 ตลอดปี ส่วนต่างของลอนดอน นิวยอร์ก และซิดนีย์จะเปลี่ยนเมื่อประเทศนั้นปรับ DST</p>
</div>
<div class="jse-card">
<h2 class="jse-h">วันหยุดและวันปิดก่อนเวลาของ JSE</h2>
<div class="jse-controls">
<label for="jse-year">ปี</label>
<select id="jse-year"><option value="2026">2026</option><option value="2027">2027</option></select>
</div>
<div class="jse-scroll">
<table>
<thead><tr><th>วันที่</th><th>วัน</th><th>รายการ</th><th>สถานะ</th><th>เหลืออีก</th></tr></thead>
<tbody id="jse-hol"></tbody>
</table>
</div>
<p class="jse-small">JSE ปิดวันเสาร์ อาทิตย์ และวันหยุดราชการของแอฟริกาใต้ วันที่ 24 และ 31 ธันวาคมปิดก่อนเวลา ข้อมูลนี้เป็นการสรุปเพื่ออ้างอิง วันหยุดพิเศษที่รัฐบาลประกาศเพิ่มและการปิดฉุกเฉินไม่รวมอยู่ในตาราง กรุณาตรวจสอบประกาศอย่างเป็นทางการของ JSE ก่อนซื้อขายจริง</p>
</div>
</div>
<script>
(function () {
try {
var SAST = "Africa/Johannesburg";
var SOFF = 120;
var THMON = ["ม.ค.","ก.พ.","มี.ค.","เม.ย.","พ.ค.","มิ.ย.","ก.ค.","ส.ค.","ก.ย.","ต.ค.","พ.ย.","ธ.ค."];
var THDOW = ["อาทิตย์","จันทร์","อังคาร","พุธ","พฤหัสบดี","ศุกร์","เสาร์"];
var HOL = {
"2026-01-01": "วันขึ้นปีใหม่ (New Year's Day)",
"2026-04-03": "วันศุกร์ประเสริฐ (Good Friday)",
"2026-04-06": "วันครอบครัว (Family Day)",
"2026-04-27": "วันเสรีภาพ (Freedom Day)",
"2026-05-01": "วันแรงงาน (Workers' Day)",
"2026-06-16": "วันเยาวชน (Youth Day)",
"2026-08-10": "วันสตรี ชดเชยจากวันที่ 9 ส.ค. (Women's Day)",
"2026-09-24": "วันมรดก (Heritage Day)",
"2026-12-16": "วันแห่งการปรองดอง (Day of Reconciliation)",
"2026-12-25": "วันคริสต์มาส (Christmas Day)",
"2027-01-01": "วันขึ้นปีใหม่ (New Year's Day)",
"2027-03-22": "วันสิทธิมนุษยชน ชดเชยจากวันที่ 21 มี.ค. (Human Rights Day)",
"2027-03-26": "วันศุกร์ประเสริฐ (Good Friday)",
"2027-03-29": "วันครอบครัว (Family Day)",
"2027-04-27": "วันเสรีภาพ (Freedom Day)",
"2027-06-16": "วันเยาวชน (Youth Day)",
"2027-08-09": "วันสตรี (Women's Day)",
"2027-09-24": "วันมรดก (Heritage Day)",
"2027-12-16": "วันแห่งการปรองดอง (Day of Reconciliation)",
"2027-12-27": "วันแห่งความปรารถนาดี ชดเชยจากวันที่ 26 ธ.ค. (Day of Goodwill)"
};
var EARLY = {
"2026-12-24": "ก่อนวันคริสต์มาส",
"2026-12-31": "วันสิ้นปี",
"2027-12-24": "ก่อนวันคริสต์มาส",
"2027-12-31": "วันสิ้นปี"
};
var EX = [
{ n: "IDX อินโดนีเซีย", tz: "Asia/Jakarta", o: 540, c: 950 },
{ n: "SET ไทย", tz: "Asia/Bangkok", o: 600, c: 990 },
{ n: "SGX สิงคโปร์", tz: "Asia/Singapore", o: 540, c: 1020 },
{ n: "HKEX ฮ่องกง", tz: "Asia/Hong_Kong", o: 570, c: 960 },
{ n: "TSE โตเกียว", tz: "Asia/Tokyo", o: 540, c: 930 },
{ n: "ASX ซิดนีย์", tz: "Australia/Sydney", o: 600, c: 960 },
{ n: "LSE ลอนดอน", tz: "Europe/London", o: 480, c: 990 },
{ n: "Xetra เยอรมนี", tz: "Europe/Berlin", o: 540, c: 1050 },
{ n: "NYSE และ Nasdaq สหรัฐฯ", tz: "America/New_York", o: 570, c: 960 }
];
var TZS = [
["Asia/Jakarta", "WIB - จาการ์ตา"],
["Asia/Makassar", "WITA - มากัสซาร์ บาหลี"],
["Asia/Jayapura", "WIT - จายาปุระ"],
["Asia/Bangkok", "ไทย - กรุงเทพฯ"],
["Asia/Singapore", "สิงคโปร์"],
["Asia/Kuala_Lumpur", "มาเลเซีย"],
["Asia/Hong_Kong", "ฮ่องกง"],
["Asia/Tokyo", "ญี่ปุ่น"],
["Asia/Dubai", "ดูไบ"],
["Europe/London", "ลอนดอน"],
["America/New_York", "นิวยอร์ก"],
["America/Los_Angeles", "ลอสแอนเจลิส"],
["Australia/Sydney", "ซิดนีย์"],
["UTC", "UTC"]
];
var OFFTZ = ["Asia/Jakarta", "Asia/Makassar", "Asia/Jayapura", "Asia/Bangkok", "Europe/London", "America/New_York", "Australia/Sydney"];
var DESC = {
pre: "รับคำสั่งก่อนเปิด และประมูลเปิด (Opening Auction Call) ยังไม่จับคู่แบบต่อเนื่อง",
cont: "จับคู่ซื้อขายต่อเนื่อง ราคาขยับตามคำสั่งแบบเรียลไทม์",
close: "ประมูลปิด (Closing Auction Call) เพื่อหาราคาปิดของวัน"
};
function lt(a, b) { return Math.sign(b - a) === 1; }
function ge(a, b) { return Math.sign(b - a) !== 1; }
function gt(a, b) { return Math.sign(a - b) === 1; }
function le(a, b) { return Math.sign(a - b) !== 1; }
function pad2(n) { return (Math.sign(10 - n) === 1 ? "0" : "") + n; }
function $(id) { return document.getElementById(id); }
function key(y, m, d) { return y + "-" + pad2(m) + "-" + pad2(d); }
function dowOf(y, m, d) { return new Date(Date.UTC(y, m - 1, d)).getUTCDay(); }
function shiftDay(k, n) {
var a = k.split("-");
var t = new Date(Date.UTC(+a[0], +a[1] - 1, +a[2] + n));
return key(t.getUTCFullYear(), t.getUTCMonth() + 1, t.getUTCDate());
}
function sastToUtc(k, minutes) {
var a = k.split("-");
return Date.UTC(+a[0], +a[1] - 1, +a[2], 0, minutes - SOFF);
}
var fmtCache = {};
function getFmt(tz) {
if (!fmtCache[tz]) {
fmtCache[tz] = new Intl.DateTimeFormat("en-GB", { timeZone: tz, year: "numeric", month: "2-digit", day: "2-digit", hour: "2-digit", minute: "2-digit", second: "2-digit", hourCycle: "h23" });
}
return fmtCache[tz];
}
function parts(ms, tz) {
var o = {};
getFmt(tz).formatToParts(new Date(ms)).forEach(function (p) { o[p.type] = p.value; });
return { y: +o.year, m: +o.month, d: +o.day, h: (+o.hour) % 24, mi: +o.minute, s: +o.second };
}
function tzOffsetMin(ms, tz) {
var p = parts(ms, tz);
var asUtc = Date.UTC(p.y, p.m - 1, p.d, p.h, p.mi, p.s);
return Math.round((asUtc - Math.floor(ms / 1000) * 1000) / 60000);
}
function zonedToUtc(y, m, d, h, mi, tz) {
var guess = Date.UTC(y, m - 1, d, h, mi);
var off = tzOffsetMin(guess, tz);
var r = guess - off * 60000;
var off2 = tzOffsetMin(r, tz);
if (off2 !== off) { r = guess - off2 * 60000; }
return r;
}
function fmtIn(ms, tz) {
var a = parts(ms, tz);
var b = parts(ms, SAST);
var diff = Math.round((Date.UTC(a.y, a.m - 1, a.d) - Date.UTC(b.y, b.m - 1, b.d)) / 86400000);
var t = pad2(a.h) + ":" + pad2(a.mi);
if (diff === 0) { return t; }
return t + (Math.sign(diff) === 1 ? " (+" + diff + " วัน)" : " (" + diff + " วัน)");
}
function fmtMin(m) { return pad2(Math.floor(m / 60)) + ":" + pad2(m % 60); }
function fmtDur(ms) {
var s = Math.max(0, Math.floor(ms / 1000));
var d = Math.floor(s / 86400);
var h = Math.floor((s % 86400) / 3600);
var m = Math.floor((s % 3600) / 60);
return (d !== 0 ? d + " วัน " : "") + pad2(h) + ":" + pad2(m) + ":" + pad2(s % 60);
}
function fmtOff(m) {
var sg = Math.sign(m) === -1 ? "-" : "+";
var a = Math.abs(m);
var r = a % 60;
return "UTC" + sg + Math.floor(a / 60) + (r === 0 ? "" : ":" + pad2(r));
}
function dayType(k) {
var a = k.split("-");
var w = dowOf(+a[0], +a[1], +a[2]);
if (w === 0 || w === 6) { return "weekend"; }
if (HOL[k]) { return "holiday"; }
if (EARLY[k]) { return "early"; }
return "normal";
}
function segs(k) {
var t = dayType(k);
if (t === "weekend" || t === "holiday") { return []; }
var endCont = t === "early" ? 720 : 1010;
var r = [
{ s: 510, e: 540, id: "pre", name: "ก่อนเปิด และประมูลเปิด" },
{ s: 540, e: endCont, id: "cont", name: "ซื้อขายต่อเนื่อง" }
];
if (t === "normal") { r.push({ s: 1010, e: 1020, id: "close", name: "ประมูลปิด" }); }
return r;
}
function thDate(k) {
var a = k.split("-");
return +a[2] + " " + THMON[+a[1] - 1] + " " + a[0];
}
var tz = "Asia/Bangkok";
var currentBase = "";
var alertOn = false;
var notified = "";
function detectTz() {
var z = "Asia/Bangkok";
try { z = Intl.DateTimeFormat().resolvedOptions().timeZone || z; } catch (e) { z = "Asia/Bangkok"; }
return z;
}
function validTz(z) {
try { new Intl.DateTimeFormat("en-GB", { timeZone: z }); return true; } catch (e) { return false; }
}
function status(now) {
var p = parts(now, SAST);
var k = key(p.y, p.m, p.d);
var mins = p.h * 60 + p.mi;
var t = dayType(k);
var cur = null;
segs(k).forEach(function (x) {
if (ge(mins, x.s)) { if (lt(mins, x.e)) { cur = x; } }
});
var res = { p: p, k: k, t: t, cur: cur, target: 0, tlabel: "", open: 0 };
for (var i = 0; i !== 15; i++) {
var kk = shiftDay(k, i);
if (segs(kk).length !== 0) {
var skip = false;
if (i === 0) { if (ge(mins, 540)) { skip = true; } }
if (!skip) { res.open = sastToUtc(kk, 540); break; }
}
}
if (cur) {
res.target = sastToUtc(k, cur.e);
if (cur.id === "pre") { res.tlabel = "เริ่มซื้อขายต่อเนื่องใน"; }
else if (cur.id === "cont") { res.tlabel = t === "early" ? "ปิดตลาดใน" : "เข้าช่วงประมูลปิดใน"; }
else { res.tlabel = "ปิดตลาดใน"; }
} else {
res.target = res.open;
res.tlabel = "เปิดซื้อขายต่อเนื่องใน";
}
return res;
}
function baseDay(now) {
var p = parts(now, SAST);
var k = key(p.y, p.m, p.d);
var mins = p.h * 60 + p.mi;
for (var i = 0; i !== 15; i++) {
var kk = shiftDay(k, i);
var sg = segs(kk);
if (sg.length !== 0) {
var last = sg[sg.length - 1].e;
var skip = false;
if (i === 0) { if (ge(mins, last)) { skip = true; } }
if (!skip) { return kk; }
}
}
return k;
}
function addRow(tbody, cells, cls) {
var tr = document.createElement("tr");
if (cls) { tr.className = cls; }
cells.forEach(function (c) {
var td = document.createElement("td");
td.textContent = c;
tr.appendChild(td);
});
tbody.appendChild(tr);
}
function renderSessions(kk) {
var now = Date.now();
var p = parts(now, SAST);
var today = key(p.y, p.m, p.d);
$("jse-sess-date").textContent = "(" + (kk === today ? "วันนี้ " : "วันทำการถัดไป ") + thDate(kk) + ")";
var tb = $("jse-sessions");
tb.textContent = "";
segs(kk).forEach(function (x) {
var a = sastToUtc(kk, x.s);
var b = sastToUtc(kk, x.e);
addRow(tb, [x.name, fmtMin(x.s) + " - " + fmtMin(x.e), fmtIn(a, tz) + " - " + fmtIn(b, tz), DESC[x.id]], "");
});
var endMin = dayType(kk) === "early" ? 720 : 1020;
addRow(tb, ["หลังปิด (Post Close)", "หลัง " + fmtMin(endMin), "หลัง " + fmtIn(sastToUtc(kk, endMin), tz), "ช่วงรายงานการซื้อขายหลังตลาดปิด ไม่มีการจับคู่ปกติ"], "");
if (dayType(kk) === "early") {
addRow(tb, ["หมายเหตุ", "-", "-", "วันนี้ปิดก่อนเวลา (" + EARLY[kk] + ") ตรวจสอบเวลาที่แน่นอนจากประกาศ JSE"], "");
}
}
function addSeg(bar, left, width, id, title) {
if (le(width, 0)) { return; }
var d = document.createElement("div");
d.className = "jse-seg jse-s-" + id;
d.style.left = (left / 14.4) + "%";
d.style.width = (width / 14.4) + "%";
d.title = title;
bar.appendChild(d);
}
function renderBar(kk) {
var bar = $("jse-bar");
Array.prototype.slice.call(bar.querySelectorAll(".jse-seg")).forEach(function (n) { bar.removeChild(n); });
segs(kk).forEach(function (x) {
var a = sastToUtc(kk, x.s);
var pa = parts(a, tz);
var sMin = pa.h * 60 + pa.mi;
var dur = x.e - x.s;
var eMin = sMin + dur;
var title = x.name + " " + fmtIn(a, tz) + " - " + fmtIn(sastToUtc(kk, x.e), tz);
if (le(eMin, 1440)) { addSeg(bar, sMin, dur, x.id, title); }
else { addSeg(bar, sMin, 1440 - sMin, x.id, title); addSeg(bar, 0, eMin - 1440, x.id, title); }
});
}
function renderOverlap(kk) {
var tb = $("jse-overlap");
tb.textContent = "";
var cont = segs(kk)[1];
var js = sastToUtc(kk, cont.s);
var je = sastToUtc(kk, cont.e);
EX.forEach(function (ex) {
var best = 0;
var bs = 0;
var be = 0;
var ld = parts(js, ex.tz);
var lk = key(ld.y, ld.m, ld.d);
[-1, 0, 1].forEach(function (off) {
var ck = shiftDay(lk, off);
var a = ck.split("-");
var w = dowOf(+a[0], +a[1], +a[2]);
if (w === 0 || w === 6) { return; }
var ws = zonedToUtc(+a[0], +a[1], +a[2], Math.floor(ex.o / 60), ex.o % 60, ex.tz);
var we = zonedToUtc(+a[0], +a[1], +a[2], Math.floor(ex.c / 60), ex.c % 60, ex.tz);
var s1 = Math.max(js, ws);
var e1 = Math.min(je, we);
var ov = e1 - s1;
if (gt(ov, best)) { best = ov; bs = s1; be = e1; }
});
var hours = fmtMin(ex.o) + " - " + fmtMin(ex.c);
if (best === 0) { addRow(tb, [ex.n, hours, "ไม่ทับซ้อน", "-"], ""); }
else {
var mins = Math.round(best / 60000);
addRow(tb, [ex.n, hours, fmtIn(bs, tz) + " - " + fmtIn(be, tz), Math.floor(mins / 60) + " ชม. " + (mins % 60) + " นาที"], "");
}
});
}
function renderOffsets() {
var tb = $("jse-offsets");
tb.textContent = "";
var now = Date.now();
OFFTZ.forEach(function (z) {
var label = z;
TZS.forEach(function (t) { if (t[0] === z) { label = t[1]; } });
var off = tzOffsetMin(now, z);
var diff = off - SOFF;
var txt = "เท่ากับเวลาแอฟริกาใต้";
if (diff !== 0) { txt = (Math.sign(diff) === 1 ? "เร็วกว่า " : "ช้ากว่า ") + (Math.abs(diff) / 60) + " ชม."; }
addRow(tb, [label, fmtOff(off), txt], "");
});
}
function renderHolidays() {
var yr = $("jse-year").value;
var rows = [];
Object.keys(HOL).forEach(function (k) { if (k.indexOf(yr) === 0) { rows.push({ k: k, type: "hol", name: HOL[k] }); } });
Object.keys(EARLY).forEach(function (k) { if (k.indexOf(yr) === 0) { rows.push({ k: k, type: "early", name: "ปิดก่อนเวลา: " + EARLY[k] }); } });
rows.sort(function (a, b) { return a.k.localeCompare(b.k); });
var p = parts(Date.now(), SAST);
var todayMs = Date.UTC(p.y, p.m - 1, p.d);
var tb = $("jse-hol");
tb.textContent = "";
var marked = false;
rows.forEach(function (r) {
var a = r.k.split("-");
var ms = Date.UTC(+a[0], +a[1] - 1, +a[2]);
var days = Math.round((ms - todayMs) / 86400000);
var left = "ผ่านแล้ว";
var cls = "jse-past";
if (days === 0) { left = "วันนี้"; cls = "jse-next"; marked = true; }
else if (gt(days, 0)) {
left = "อีก " + days + " วัน";
cls = "";
if (!marked) { cls = "jse-next"; marked = true; }
}
addRow(tb, [thDate(r.k), THDOW[dowOf(+a[0], +a[1], +a[2])], r.name, r.type === "hol" ? "ปิดทั้งวัน" : "ปิดก่อนเวลา (ประมาณ 12:00 น. SAST)", left], cls);
});
}
function renderAll() {
var now = Date.now();
var kk = baseDay(now);
currentBase = kk + "|" + tz;
renderSessions(kk);
renderBar(kk);
renderOverlap(kk);
}
function makeIcs() {
var p = parts(Date.now(), SAST);
var k = key(p.y, p.m, p.d);
var stamp = new Date().toISOString().replace(/[-:]/g, "").replace(/\.\d+/, "");
var out = ["BEGIN:VCALENDAR", "VERSION:2.0", "PRODID:-//JSE Trading Hours//TH", "CALSCALE:GREGORIAN", "X-WR-CALNAME:JSE Trading Hours"];
function stampOf(ms) { return new Date(ms).toISOString().replace(/[-:]/g, "").replace(/\.\d+/, ""); }
for (var i = 0; i !== 420; i++) {
var kk = shiftDay(k, i);
if (kk.localeCompare("2027-12-31") === 1) { break; }
var sg = segs(kk);
if (sg.length !== 0) {
var endMin = sg[1].e;
out.push("BEGIN:VEVENT");
out.push("UID:" + kk + "@jse-trading-hours");
out.push("DTSTAMP:" + stamp);
out.push("DTSTART:" + stampOf(sastToUtc(kk, 540)));
out.push("DTEND:" + stampOf(sastToUtc(kk, endMin)));
out.push("SUMMARY:JSE ซื้อขายต่อเนื่อง " + fmtMin(540) + "-" + fmtMin(endMin) + " SAST");
out.push("DESCRIPTION:ก่อนเปิด 08:30 SAST" + (dayType(kk) === "early" ? " (วันปิดก่อนเวลา)" : " ประมูลปิด 16:50-17:00 SAST"));
out.push("BEGIN:VALARM");
out.push("TRIGGER:-PT15M");
out.push("ACTION:DISPLAY");
out.push("DESCRIPTION:JSE จะเปิดใน 15 นาที");
out.push("END:VALARM");
out.push("END:VEVENT");
}
}
out.push("END:VCALENDAR");
return out.join("\r\n");
}
function downloadIcs() {
try {
var blob = new Blob([makeIcs()], { type: "text/calendar;charset=utf-8" });
var url = URL.createObjectURL(blob);
var a = document.createElement("a");
a.href = url;
a.download = "jse-trading-hours.ics";
document.body.appendChild(a);
a.click();
document.body.removeChild(a);
setTimeout(function () { URL.revokeObjectURL(url); }, 1500);
} catch (e) {
$("jse-alertmsg").textContent = "ไม่สามารถสร้างไฟล์ปฏิทินในเบราว์เซอร์นี้ได้";
}
}
function notify(msg) {
$("jse-alertmsg").textContent = msg;
try {
if ("Notification" in window) {
if (Notification.permission === "granted") { new Notification("JSE", { body: msg }); }
}
} catch (e) { }
}
function tick() {
var now = Date.now();
var st = status(now);
var cls = "jse-badge jse-closed";
var txt = "ปิดทำการ";
if (st.cur) {
if (st.cur.id === "cont") { cls = "jse-badge jse-open"; txt = "เปิดซื้อขาย"; }
else { cls = "jse-badge jse-auction"; txt = st.cur.id === "pre" ? "ก่อนเปิด และประมูลเปิด" : "ประมูลปิด"; }
}
var b = $("jse-badge");
b.className = cls;
b.textContent = txt;
var sub = "นอกเวลาซื้อขาย";
if (st.cur) { sub = st.t === "early" ? "วันนี้ปิดก่อนเวลา (ประมาณ 12:00 น. SAST)" : "ช่วงปัจจุบัน: " + st.cur.name; }
else if (st.t === "weekend") { sub = "ปิดทำการวันเสาร์และอาทิตย์"; }
else if (st.t === "holiday") { sub = "วันหยุด: " + HOL[st.k]; }
$("jse-sub").textContent = sub;
$("jse-cl").textContent = st.tlabel;
$("jse-cd").textContent = fmtDur(st.target - now);
var p = st.p;
$("jse-clock-sast").textContent = "แอฟริกาใต้ (SAST): " + p.d + " " + THMON[p.m - 1] + " " + p.y + " " + pad2(p.h) + ":" + pad2(p.mi) + ":" + pad2(p.s);
var q = parts(now, tz);
$("jse-clock-you").textContent = "เวลาของคุณ (" + tz + "): " + q.d + " " + THMON[q.m - 1] + " " + q.y + " " + pad2(q.h) + ":" + pad2(q.mi) + ":" + pad2(q.s);
$("jse-nowline").style.left = (((q.h * 60 + q.mi) / 14.4)) + "%";
if (alertOn) {
if (st.open !== 0) {
var secs = Math.floor((st.open - now) / 1000);
if (lt(secs, 901)) {
if (gt(secs, 0)) {
if (notified !== String(st.open)) {
notified = String(st.open);
notify("JSE จะเปิดซื้อขายในอีกประมาณ 15 นาที");
}
}
}
}
}
if (currentBase !== baseDay(now) + "|" + tz) { renderAll(); }
}
function init() {
var sel = $("jse-tz");
var detected = detectTz();
var saved = "";
try { saved = window.localStorage.getItem("jse-tz") || ""; } catch (e) { saved = ""; }
var known = false;
TZS.forEach(function (t) {
var o = document.createElement("option");
o.value = t[0];
o.textContent = t[1] + " (" + t[0] + ")";
sel.appendChild(o);
if (t[0] === detected) { known = true; }
});
if (known === false) {
var o2 = document.createElement("option");
o2.value = detected;
o2.textContent = "เขตเวลาของคุณ (" + detected + ")";
sel.insertBefore(o2, sel.firstChild);
}
tz = detected;
if (saved !== "") { if (validTz(saved)) { tz = saved; } }
if (validTz(tz) === false) { tz = "Asia/Bangkok"; }
sel.value = tz;
sel.addEventListener("change", function () {
tz = sel.value;
try { window.localStorage.setItem("jse-tz", tz); } catch (e) { }
renderAll();
tick();
});
$("jse-year").addEventListener("change", renderHolidays);
$("jse-ics").addEventListener("click", downloadIcs);
$("jse-alert").addEventListener("change", function () {
alertOn = this.checked;
if (alertOn === false) { $("jse-alertmsg").textContent = ""; return; }
$("jse-alertmsg").textContent = "เปิดการแจ้งเตือนแล้ว ต้องเปิดแท็บนี้ค้างไว้จึงจะแจ้งเตือน";
try {
if ("Notification" in window) {
if (Notification.permission === "default") { Notification.requestPermission(); }
}
} catch (e) { }
});
var yp = parts(Date.now(), SAST).y;
if (yp === 2027) { $("jse-year").value = "2027"; }
renderHolidays();
renderOffsets();
renderAll();
tick();
setInterval(tick, 1000);
}
init();
} catch (err) {
var m = document.getElementById("jse-sub");
if (m) { m.className = "jse-sub jse-err"; m.textContent = "ไม่สามารถโหลดเครื่องมือได้ กรุณารีเฟรชหน้า"; }
}
})();
</script>

## วิธีใช้งานเครื่องมือ

1. **ดูสถานะด้านบนสุด** ป้ายสีเขียวคือ "เปิดซื้อขาย" สีเหลืองคือช่วง "ก่อนเปิด/ประมูล" และสีแดงคือ "ปิดทำการ" ตัวเลขใหญ่คือเวลานับถอยหลังถึงเหตุการณ์ถัดไป เช่น ถึงเวลาเปิดหรือเวลาปิด
2. **เลือกเขตเวลาของคุณ** เครื่องมือตรวจจับเขตเวลาจากเบราว์เซอร์ให้อัตโนมัติ หากต้องการเปลี่ยนเป็น WIB, WITA, WIT หรือเวลาไทย ให้เลือกจากเมนู ระบบจะจำค่าที่เลือกไว้ในเบราว์เซอร์ของคุณ
3. **อ่านตารางช่วงซื้อขาย** คอลัมน์ SAST คือเวลาในแอฟริกาใต้ คอลัมน์ "เวลาของคุณ" คือเวลาที่แปลงแล้ว ถ้าเห็น (+1 วัน) แปลว่าเวลานั้นตกในวันถัดไปตามเขตเวลาของคุณ
4. **ดูแถบเวลา 24 ชั่วโมง** ช่วงสีเขียวคือซื้อขายต่อเนื่อง ช่วงสีเหลืองคือก่อนเปิดและประมูลปิด เส้นสีแดงคือเวลาปัจจุบัน
5. **ใช้ตารางทับซ้อนวางแผนซื้อขายข้ามตลาด** ตารางแสดงช่วงเวลาที่ JSE เปิดพร้อมกับตลาดอื่น เช่น IDX, SET, LSE และ NYSE ช่วงทับซ้อนมักมีปริมาณซื้อขายสูงกว่าปกติ
6. **ตรวจวันหยุด** เลือกปีในส่วนวันหยุด แถวที่ไฮไลต์คือวันหยุดหรือวันปิดก่อนเวลาที่ใกล้ที่สุด
7. **ตั้งเตือน** กด "ดาวน์โหลดปฏิทิน (.ics)" เพื่อนำเวลาเปิดปิดทุกวันทำการไปใส่ Google Calendar, Apple Calendar หรือ Outlook พร้อมเตือนล่วงหน้า 15 นาที หรือติ๊ก "แจ้งเตือนก่อนเปิด 15 นาที" ให้เบราว์เซอร์แจ้งเตือนขณะเปิดหน้านี้ค้างไว้

## ตารางเวลา JSE เทียบเวลาไทยและอินโดนีเซีย

แอฟริกาใต้ใช้เวลามาตรฐาน SAST (UTC+2) ตลอดปีและไม่มีเวลาออมแสง ตารางนี้จึงใช้ได้ทั้งปี ส่วนต่างกับเวลาไทยและ WIB (UTC+7) คือ 5 ชั่วโมง

| ช่วงซื้อขาย | SAST (แอฟริกาใต้) | ไทย / WIB | WITA | WIT |
| --- | --- | --- | --- | --- |
| ก่อนเปิด และประมูลเปิด | 08:30 - 09:00 | 13:30 - 14:00 | 14:30 - 15:00 | 15:30 - 16:00 |
| ซื้อขายต่อเนื่อง | 09:00 - 16:50 | 14:00 - 21:50 | 15:00 - 22:50 | 16:00 - 23:50 |
| ประมูลปิด | 16:50 - 17:00 | 21:50 - 22:00 | 22:50 - 23:00 | 23:50 - 00:00 (+1 วัน) |

วันที่ 24 และ 31 ธันวาคม JSE ปิดก่อนเวลา โดยปีที่ผ่านมาประกาศปิดตลาดหุ้นประมาณ 12:00 น. SAST (17:00 น. เวลาไทย) ควรตรวจสอบประกาศล่าสุดของ JSE ทุกปี

## อธิบายศัพท์ที่ควรรู้

| คำศัพท์ | ความหมายโดยย่อ |
| --- | --- |
| JSE | Johannesburg Stock Exchange ตลาดหลักทรัพย์โจฮันเนสเบิร์ก ตลาดหุ้นใหญ่ที่สุดของทวีปแอฟริกา |
| SAST | South Africa Standard Time เขตเวลามาตรฐานของแอฟริกาใต้ ตรงกับ UTC+2 |
| UTC | เวลาสากลเชิงพิกัด ใช้เป็นฐานอ้างอิงในการเทียบเขตเวลา |
| WIB / WITA / WIT | เขตเวลาของอินโดนีเซีย ตะวันตก กลาง และตะวันออก ตรงกับ UTC+7, UTC+8 และ UTC+9 ตามลำดับ |
| ก่อนเปิดและประมูลเปิด (Pre-open / Opening Auction Call) | ช่วงรับคำสั่งซื้อขายก่อนเปิดตลาด ยังไม่จับคู่ต่อเนื่อง ระบบจะหาราคาเปิดจากคำสั่งที่สะสมไว้ |
| ซื้อขายต่อเนื่อง (Continuous Trading) | ช่วงที่คำสั่งซื้อและขายถูกจับคู่กันทันทีตลอดเวลา เป็นช่วงหลักของวัน |
| ประมูลกลางวัน (Intraday Auction) | การประมูลระหว่างวันที่ JSE ใช้เพื่อลดความผันผวน เวลาจริงเป็นไปตามตารางของ JSE |
| ประมูลปิด (Closing Auction Call) | ช่วงท้ายวันที่ใช้หาราคาปิด คำสั่งจะถูกสะสมแล้วจับคู่ที่ราคาเดียว |
| หลังปิด (Post Close) | ช่วงหลังตลาดปิด ใช้รายงานและจัดการรายการซื้อขาย ไม่ใช่ช่วงซื้อขายปกติ |
| ปิดก่อนเวลา (Early Close) | วันที่ตลาดปิดเร็วกว่าปกติ เช่น 24 และ 31 ธันวาคม |
| วันหยุดตลาด | วันหยุดราชการของแอฟริกาใต้ที่ตลาดไม่เปิดทำการ นอกเหนือจากวันเสาร์และอาทิตย์ |
| DST (เวลาออมแสง) | การปรับนาฬิกาเดินหน้าในฤดูร้อนของบางประเทศ ทำให้ส่วนต่างเวลากับ JSE เปลี่ยนไป แอฟริกาใต้ไม่ใช้ DST |
| ทับซ้อนของตลาด (Overlap) | ช่วงเวลาที่ตลาดสองแห่งเปิดซื้อขายพร้อมกัน มักมีสภาพคล่องและปริมาณซื้อขายสูง |
| ZAR | แรนด์แอฟริกาใต้ สกุลเงินที่ใช้ซื้อขายหุ้นใน JSE |
| FTSE/JSE Top 40 | ดัชนีหุ้นขนาดใหญ่ 40 ตัวแรกของ JSE ใช้เป็นตัวชี้วัดภาพรวมตลาด |
| ไฟล์ .ics | ไฟล์ปฏิทินมาตรฐานที่นำเข้า Google Calendar, Apple Calendar และ Outlook ได้ |

## คำถามที่พบบ่อย

**JSE เปิดกี่โมงตามเวลาไทย?**
ซื้อขายต่อเนื่องตั้งแต่ 09:00 ถึง 16:50 น. เวลาแอฟริกาใต้ ตรงกับ 14:00 ถึง 21:50 น. เวลาไทยและ WIB โดยเริ่มรับคำสั่งก่อนเปิดตั้งแต่ 13:30 น.

**JSE หยุดวันไหนบ้าง?**
ปิดทุกวันเสาร์ อาทิตย์ และวันหยุดราชการของแอฟริกาใต้ เช่น วันศุกร์ประเสริฐ วันเสรีภาพ วันเยาวชน และคริสต์มาส วันที่ 24 และ 31 ธันวาคมปิดก่อนเวลา ดูรายการครบถ้วนในตารางวันหยุดด้านบน

**JSE ใช้เวลาออมแสงหรือไม่?**
ไม่ใช้ แอฟริกาใต้อยู่ที่ UTC+2 ตลอดปี เวลาเปิดปิดของ JSE จึงไม่เปลี่ยน แต่เวลาของตลาดในยุโรป สหรัฐฯ และออสเตรเลียเปลี่ยนตาม DST ทำให้ช่วงทับซ้อนกับ JSE ขยับไปในแต่ละช่วงของปี

**เครื่องมือนี้แม่นยำแค่ไหน?**
เวลาเปิดปิดอ้างอิงตารางมาตรฐานของ JSE และคำนวณจากเวลาของอุปกรณ์คุณ หากนาฬิกาเครื่องคลาดเคลื่อนผลก็จะคลาดเคลื่อนด้วย วันหยุดพิเศษที่ประกาศเพิ่มและการปิดฉุกเฉินไม่รวมอยู่ในตาราง ข้อมูลนี้ไม่ใช่คำแนะนำการลงทุน

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[
{"@type":"Question","name":"JSE เปิดกี่โมงตามเวลาไทย?","acceptedAnswer":{"@type":"Answer","text":"ซื้อขายต่อเนื่องตั้งแต่ 09:00 ถึง 16:50 น. เวลาแอฟริกาใต้ ตรงกับ 14:00 ถึง 21:50 น. เวลาไทยและ WIB โดยเริ่มรับคำสั่งก่อนเปิดตั้งแต่ 13:30 น."}},
{"@type":"Question","name":"JSE หยุดวันไหนบ้าง?","acceptedAnswer":{"@type":"Answer","text":"ปิดทุกวันเสาร์ อาทิตย์ และวันหยุดราชการของแอฟริกาใต้ วันที่ 24 และ 31 ธันวาคมปิดก่อนเวลา"}},
{"@type":"Question","name":"JSE ใช้เวลาออมแสงหรือไม่?","acceptedAnswer":{"@type":"Answer","text":"ไม่ใช้ แอฟริกาใต้อยู่ที่ UTC+2 ตลอดปี เวลาเปิดปิดของ JSE จึงไม่เปลี่ยนตามฤดูกาล"}},
{"@type":"Question","name":"เครื่องมือนี้แม่นยำแค่ไหน?","acceptedAnswer":{"@type":"Answer","text":"เวลาเปิดปิดอ้างอิงตารางมาตรฐานของ JSE และคำนวณจากเวลาของอุปกรณ์ วันหยุดพิเศษที่ประกาศเพิ่มและการปิดฉุกเฉินไม่รวมอยู่ในตาราง"}}
]}
</script>