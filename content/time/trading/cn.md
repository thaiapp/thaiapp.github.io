---
title: เวลาเปิดปิดตลาดหุ้นจีน ออนไลน์ ฟรี
h1: เวลาเปิดปิดตลาดหุ้นจีน
description: 'ดูเวลาเปิดปิดตลาดหุ้นจีน เซี่ยงไฮ้และเซินเจิ้นตามเขตเวลาของคุณ พร้อมสถานะเปิด-ปิดทันที วันหยุดตลาด 2026-2027 และ Stock Connect ใช้ฟรี ไม่ต้องสมัครสมาชิก'
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-11-30T09:00:00+07:00'
weight: 185
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิดตลาดหุ้นจีน
- เวลาเปิดปิดตลาดหุ้นจีน ออนไลน์
- เวลาและนาฬิกา
---

<div id="cnt" class="cnt">
<label class="cnt-tz">เขตเวลาของคุณ <select id="cnTz"></select></label>
<div class="cnt-card">
<div id="cnBadge" class="cnt-badge n">กำลังโหลด...</div>
<p id="cnNext" class="cnt-next"></p>
<div class="cnt-clocks">
<div><small>ปักกิ่ง (UTC+8)</small><b id="cnBj">--:--:--</b></div>
<div><small id="cnTzName">เวลาของคุณ</small><b id="cnLocal">--:--:--</b></div>
</div>
<div id="cnBar" class="cnt-bar"><span id="cnMk"></span></div>
<div class="cnt-lbl"><span>09:15</span><span>11:30</span><span>13:00</span><span>15:00</span><span>15:30</span></div>
</div>
<h2>ช่วงซื้อขายวันนี้</h2>
<p id="cnRef"></p>
<div class="cnt-wrap"><table id="cnSess"><thead><tr><th>ช่วง</th><th>ปักกิ่ง</th><th id="cnTh">เวลาของคุณ</th></tr></thead><tbody></tbody></table></div>
<h2>สถานะ Stock Connect</h2>
<p id="cnSc"></p>
<h2>วันหยุดตลาดหุ้นจีน</h2>
<p id="cnHolNext"></p>
<div class="cnt-tabs"><button type="button" data-y="2026">2026</button><button type="button" data-y="2027">2027</button><button type="button" id="cnIcs">ดาวน์โหลดปฏิทิน .ics</button></div>
<div class="cnt-wrap"><table id="cnHol"><thead><tr><th>วันหยุด</th><th>ตลาดปิด</th><th>จำนวนวันทำการที่ปิด</th><th>เปิดอีกครั้ง</th></tr></thead><tbody></tbody></table></div>
</div>

<style>
.cnt{max-width:100%}
.cnt-tz select{margin-left:.5rem;padding:.4rem;font:inherit}
.cnt-card{border:1px solid rgba(128,128,128,.4);border-radius:.6rem;padding:1rem;margin:1rem 0}
.cnt-badge{display:inline-block;color:#fff;font-weight:700;font-size:1.3rem;padding:.35rem .9rem;border-radius:.4rem}
.cnt-badge.g{background:#15803d}
.cnt-badge.a{background:#b45309}
.cnt-badge.r{background:#b91c1c}
.cnt-badge.n{background:#475569}
.cnt-next{margin:.6rem 0}
.cnt-clocks{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
.cnt-clocks small{display:block;opacity:.75}
.cnt-clocks b{font-size:clamp(1.4rem,6vw,2.2rem);font-variant-numeric:tabular-nums}
.cnt-bar{position:relative;height:18px;margin-top:1rem;border-radius:9px;overflow:hidden;background:rgba(128,128,128,.18)}
.cnt-bar span{position:absolute;top:0;height:100%}
.cnt-bar .s-open{background:#16a34a}
.cnt-bar .s-pre{background:#d97706}
.cnt-bar .s-brk{background:rgba(128,128,128,.5)}
.cnt-bar .s-post{background:#64748b}
.cnt-bar #cnMk{width:3px;background:#ef4444;display:none;z-index:2}
.cnt-lbl{display:flex;justify-content:space-between;font-size:.8rem;opacity:.75}
.cnt-wrap{overflow-x:auto}
.cnt table{border-collapse:collapse;width:100%}
.cnt th,.cnt td{border:1px solid rgba(128,128,128,.35);padding:.45rem .6rem;text-align:left}
.cnt tr.cur td{background:rgba(22,163,74,.2);font-weight:700}
.cnt tr.past td{opacity:.5}
.cnt-tabs{display:flex;flex-wrap:wrap;gap:.5rem;margin:.5rem 0}
.cnt-tabs button{font:inherit;padding:.4rem .9rem;border:1px solid rgba(128,128,128,.6);border-radius:.4rem;background:transparent;color:inherit;cursor:pointer}
.cnt-tabs button.on{background:#1d4ed8;border-color:#1d4ed8;color:#fff}
</style>

<script>
(function () {
var $ = function (i) { return document.getElementById(i); };
var DAY = 864e5;
var MO = ['ม.ค.', 'ก.พ.', 'มี.ค.', 'เม.ย.', 'พ.ค.', 'มิ.ย.', 'ก.ค.', 'ส.ค.', 'ก.ย.', 'ต.ค.', 'พ.ย.', 'ธ.ค.'];
var H = [
['2026-01-01', '2026-01-03', 'วันขึ้นปีใหม่'], ['2026-02-15', '2026-02-23', 'ตรุษจีน'],
['2026-04-04', '2026-04-06', 'เชงเม้ง'], ['2026-05-01', '2026-05-05', 'วันแรงงาน'],
['2026-06-19', '2026-06-21', 'ไหว้บ๊ะจ่าง'], ['2026-09-25', '2026-09-27', 'ไหว้พระจันทร์'],
['2026-10-01', '2026-10-07', 'วันชาติ (Golden Week)'],
['2027-01-01', '2027-01-03', 'วันขึ้นปีใหม่'], ['2027-02-05', '2027-02-13', 'ตรุษจีน'],
['2027-04-03', '2027-04-05', 'เชงเม้ง'], ['2027-05-01', '2027-05-05', 'วันแรงงาน'],
['2027-06-09', '2027-06-09', 'ไหว้บ๊ะจ่าง'], ['2027-09-15', '2027-09-15', 'ไหว้พระจันทร์'],
['2027-10-01', '2027-10-07', 'วันชาติ (Golden Week)']
];
var HKC = {}, HKH = {};
['2026-12-25', '2027-01-01', '2027-02-08', '2027-02-09', '2027-03-26', '2027-03-29', '2027-04-05', '2027-05-13', '2027-06-09', '2027-07-01', '2027-09-16', '2027-10-01', '2027-10-08', '2027-12-27'].forEach(function (s) { HKC[s] = 1; });
['2026-12-24', '2026-12-31', '2027-02-05', '2027-12-24', '2027-12-31'].forEach(function (s) { HKH[s] = 1; });
var S = [
[555, 570, 'ประมูลก่อนเปิด (09:15-09:25 ส่งคำสั่ง, 09:25-09:30 รอเปิด)', 'pre'],
[570, 690, 'ช่วงเช้า (ซื้อขายต่อเนื่อง)', 'open'],
[690, 780, 'พักกลางวัน', 'brk'],
[780, 897, 'ช่วงบ่าย (ซื้อขายต่อเนื่อง)', 'open'],
[897, 900, 'เซินเจิ้น: ประมูลปิด / เซี่ยงไฮ้: ต่อเนื่อง', 'open'],
[905, 930, 'ราคาคงที่หลังปิด (STAR / ChiNext)', 'post']
];
var EV = [[555, 'ช่วงประมูลก่อนเปิด'], [570, 'เปิดช่วงเช้า'], [690, 'พักกลางวัน'], [780, 'เปิดช่วงบ่าย'], [900, 'ปิดตลาด']];
var TZ = [['auto', 'ตามอุปกรณ์ของคุณ'], ['Asia/Bangkok', 'กรุงเทพฯ (UTC+7)'], ['Asia/Jakarta', 'จาการ์ตา (WIB)'], ['Asia/Makassar', 'มากัสซาร์ (WITA)'], ['Asia/Jayapura', 'จายาปุระ (WIT)'], ['Asia/Singapore', 'สิงคโปร์'], ['Asia/Tokyo', 'โตเกียว'], ['Asia/Kolkata', 'อินเดีย'], ['Asia/Dubai', 'ดูไบ'], ['Europe/London', 'ลอนดอน'], ['America/New_York', 'นิวยอร์ก'], ['UTC', 'UTC']];
function P(s) { var a = s.split('-'); return Date.UTC(+a[0], +a[1] - 1, +a[2]); }
function F(t) { return new Date(t).toISOString().slice(0, 10); }
function z(n) { return n > 9 ? '' + n : '0' + n; }
function D(i, y) { var a = i.split('-'); return (+a[2]) + ' ' + MO[+a[1] - 1] + (y ? ' ' + a[0] : ''); }
var CL = {}, R = [];
H.forEach(function (h) {
var a = P(h[0]), b = P(h[1]), f = 0, l = 0, c = 0, t, d;
for (t = a; b + 1 > t; t += DAY) {
d = new Date(t).getUTCDay();
if (d !== 0) { if (d !== 6) { CL[F(t)] = h[2]; if (!f) { f = t; } l = t; c++; } }
}
R.push({ n: h[2], y: h[0].slice(0, 4), f: f, l: l, c: c });
});
function trade(t) { var d = new Date(t).getUTCDay(); if (d === 0) { return false; } if (d === 6) { return false; } return !CL[F(t)]; }
function nextTrade(t) { do { t += DAY; } while (!trade(t)); return t; }
function hkOpen(t) { var d = new Date(t).getUTCDay(); if (d === 0) { return false; } if (d === 6) { return false; } return !HKC[F(t)]; }
function hkKnown(i) { return i >= '2026-12-01' ? '2027-12-31' >= i : false; }
function fmt(t, zn, s) {
var o = { timeZone: zn, hour: '2-digit', minute: '2-digit', hourCycle: 'h23' };
if (s) { o.second = '2-digit'; }
return new Intl.DateTimeFormat('en-GB', o).format(t);
}
function sh(t, zn) {
var n = Math.round((P(new Intl.DateTimeFormat('en-CA', { timeZone: zn, year: 'numeric', month: '2-digit', day: '2-digit' }).format(t)) - P(F(t + 288e5))) / DAY);
return n === 0 ? '' : ' (' + (n > 0 ? '+' : '') + n + ' วัน)';
}
function dur(ms) {
var s = Math.floor(ms / 1000), d = Math.floor(s / 86400), h = Math.floor((s % 86400) / 3600), m = Math.floor((s % 3600) / 60);
return (d ? d + ' วัน ' : '') + (h ? h + ' ชม. ' : '') + m + ' นาที' + (d ? '' : ' ' + (s % 60) + ' วิ');
}
var sel = $('cnTz');
TZ.forEach(function (o) { var e = document.createElement('option'); e.value = o[0]; e.textContent = o[1]; sel.appendChild(e); });
try { var sv = localStorage.getItem('cnTz'); if (sv) { sel.value = sv; } } catch (e) {}
if (!sel.value) { sel.value = 'auto'; }
function tz() { return sel.value === 'auto' ? Intl.DateTimeFormat().resolvedOptions().timeZone : sel.value; }
var bar = $('cnBar');
S.forEach(function (s) {
var e = document.createElement('span');
e.className = 's-' + s[3];
e.style.left = (s[0] - 555) / 3.75 + '%';
e.style.width = (s[1] - s[0]) / 3.75 + '%';
e.title = s[2];
bar.appendChild(e);
});
function addRow(tb, cells) {
var tr = document.createElement('tr');
cells.forEach(function (c) { var td = document.createElement('td'); td.textContent = c; tr.appendChild(td); });
tb.appendChild(tr);
return tr;
}
var year = '2026', lastKey = '', lastIso = '';
function hol(today) {
var tb = $('cnHol').tBodies[0], h = null;
tb.textContent = '';
R.forEach(function (r) {
if (r.y === year) { addRow(tb, [r.n, D(F(r.f)) + ' - ' + D(F(r.l)), r.c + ' วัน', D(F(nextTrade(r.l)), 1)]).className = r.l >= today ? '' : 'past'; }
if (!h) { if (r.l >= today) { h = r; } }
});
$('cnHolNext').textContent = h ? (today >= h.f ? 'ตอนนี้ตลาดปิดช่วง' + h.n + ' เปิดอีกครั้ง ' + D(F(nextTrade(h.l)), 1) : 'วันหยุดถัดไป: ' + h.n + ' ตลาดปิดวันที่ ' + D(F(h.f), 1) + ' (อีก ' + Math.round((h.f - today) / DAY) + ' วัน) เปิดอีกครั้ง ' + D(F(nextTrade(h.l)), 1)) : 'ยังไม่มีข้อมูลวันหยุดถัดไป';
var bs = document.querySelectorAll('.cnt-tabs button[data-y]'), i;
for (i = 0; bs.length > i; i++) { bs[i].className = bs[i].getAttribute('data-y') === year ? 'on' : ''; }
}
function render() {
var now = Date.now(), b = new Date(now + 288e5);
var today = Date.UTC(b.getUTCFullYear(), b.getUTCMonth(), b.getUTCDate());
var mn = b.getUTCHours() * 60 + b.getUTCMinutes(), iso = F(today), z2 = tz(), td = trade(today), wd = b.getUTCDay();
var st = null, i, k, dd, tt, nx = null;
if (td) { for (i = 0; S.length > i; i++) { if (mn >= S[i][0]) { if (S[i][1] > mn) { st = S[i]; } } } }
var cls = 'r', tx = 'ปิดทำการ';
if (!td) { tx = (wd === 0 || wd === 6) ? 'ปิดทำการ (วันหยุดสุดสัปดาห์)' : 'ปิดทำการ (' + CL[iso] + ')'; }
else if (st) {
if (st[3] === 'open') { cls = 'g'; tx = 'เปิดทำการ'; }
else if (st[3] === 'pre') { cls = 'a'; tx = 'ช่วงประมูลก่อนเปิด'; }
else if (st[3] === 'brk') { cls = 'a'; tx = 'พักกลางวัน'; }
else { cls = 'n'; tx = 'ปิดตลาดหลักแล้ว (มีช่วงราคาคงที่)'; }
} else { tx = mn >= 930 ? 'ปิดทำการ (หลังเวลาซื้อขาย)' : 'ปิดทำการ (ก่อนเปิด)'; }
$('cnBadge').className = 'cnt-badge ' + cls;
$('cnBadge').textContent = tx;
for (k = 0; 40 > k; k++) {
if (nx) { break; }
dd = today + k * DAY;
if (trade(dd)) { for (i = 0; EV.length > i; i++) { tt = dd + EV[i][0] * 6e4 - 288e5; if (tt > now) { nx = [tt, EV[i][1]]; break; } } }
}
$('cnNext').textContent = nx ? 'ถัดไป: ' + nx[1] + ' อีก ' + dur(nx[0] - now) + ' (เวลาของคุณ ' + fmt(nx[0], z2) + sh(nx[0], z2) + ')' : '';
$('cnBj').textContent = fmt(now, 'Asia/Shanghai', 1);
$('cnLocal').textContent = fmt(now, z2, 1);
$('cnTzName').textContent = z2.split('_').join(' ');
$('cnTh').textContent = 'เวลาของคุณ (' + z2.split('_').join(' ') + ')';
var mk = $('cnMk'), on = false;
if (td) { if (mn >= 555) { if (930 > mn) { on = true; } } }
mk.style.display = on ? 'block' : 'none';
if (on) { mk.style.left = (mn + b.getUTCSeconds() / 60 - 555) / 3.75 + '%'; }
var ref = today;
if (!td) { ref = nextTrade(today); } else if (mn >= 930) { ref = nextTrade(today); }
var key = z2 + F(ref) + (ref === today ? 1 : 0), tb = $('cnSess').tBodies[0], rs, lt;
if (key !== lastKey) {
lastKey = key;
tb.textContent = '';
lt = function (m) { var t = ref + m * 6e4 - 288e5; return fmt(t, z2) + sh(t, z2); };
S.forEach(function (s) { addRow(tb, [s[2], z(Math.floor(s[0] / 60)) + ':' + z(s[0] % 60) + ' - ' + z(Math.floor(s[1] / 60)) + ':' + z(s[1] % 60), lt(s[0]) + ' - ' + lt(s[1])]); });
$('cnRef').textContent = 'ตารางของวันที่ ' + D(F(ref), 1) + (ref === today ? ' (วันนี้)' : ' (วันทำการถัดไป)') + ' เวลาปักกิ่งไม่มีเวลาออมแสง';
}
rs = tb.rows;
for (i = 0; rs.length > i; i++) { rs[i].className = ref === today ? (st === S[i] ? 'cur' : '') : ''; }
var sc, scOpen = false;
if (!td) { sc = 'วันนี้ Stock Connect ปิด เพราะตลาดแผ่นดินใหญ่ปิดทำการ'; }
else if (!hkKnown(iso)) { sc = 'ข้อมูลวันหยุดฮ่องกงของช่วงนี้ยังไม่ครบ โปรดตรวจสอบกับ HKEX'; }
else if (hkOpen(today)) { scOpen = true; sc = 'วันนี้ Stock Connect เปิดตามเวลาปกติ เพราะแผ่นดินใหญ่และฮ่องกงเปิดทั้งคู่' + (HKH[iso] ? ' (ฮ่องกงเปิดครึ่งวัน โปรดตรวจสอบเวลากับ HKEX)' : ''); }
else { sc = 'วันนี้ Stock Connect ปิด เพราะตลาดฮ่องกงหยุด'; }
if (!scOpen) {
for (k = 1; 400 > k; k++) {
dd = today + k * DAY;
if (hkKnown(F(dd))) { if (trade(dd)) { if (hkOpen(dd)) { sc += ' วันเปิดถัดไป: ' + D(F(dd), 1); break; } } }
}
}
$('cnSc').textContent = sc;
if (iso !== lastIso) { lastIso = iso; year = iso.slice(0, 4) === '2027' ? '2027' : '2026'; hol(today); }
}
sel.onchange = function () { try { localStorage.setItem('cnTz', sel.value); } catch (e) {} render(); };
Array.prototype.forEach.call(document.querySelectorAll('.cnt-tabs button[data-y]'), function (bt) {
bt.onclick = function () { year = bt.getAttribute('data-y'); var n = new Date(Date.now() + 288e5); hol(Date.UTC(n.getUTCFullYear(), n.getUTCMonth(), n.getUTCDate())); };
});
$('cnIcs').onclick = function () {
var L = ['BEGIN:VCALENDAR', 'VERSION:2.0', 'PRODID:-//China Stock Market Holidays//TH', 'CALSCALE:GREGORIAN'];
var stamp = new Date().toISOString().split('-').join('').split(':').join('').split('.')[0] + 'Z';
R.forEach(function (r) {
L.push('BEGIN:VEVENT', 'UID:cn-' + F(r.f) + '@china-stock-holidays', 'DTSTAMP:' + stamp, 'DTSTART;VALUE=DATE:' + F(r.f).split('-').join(''), 'DTEND;VALUE=DATE:' + F(r.l + DAY).split('-').join(''), 'SUMMARY:ตลาดหุ้นจีนปิดทำการ - ' + r.n, 'END:VEVENT');
});
L.push('END:VCALENDAR');
var a = document.createElement('a');
a.href = URL.createObjectURL(new Blob([L.join('\r\n')], { type: 'text/calendar;charset=utf-8' }));
a.download = 'china-stock-holidays.ics';
document.body.appendChild(a);
a.click();
a.remove();
};
render();
setInterval(render, 1000);
})();
</script>

## วิธีใช้งาน

1. **เลือกเขตเวลา** จากรายการด้านบน ระบบจะจำค่าที่เลือกไว้ในเบราว์เซอร์ของคุณ ค่าเริ่มต้นคือเขตเวลาของอุปกรณ์
2. **ดูป้ายสถานะ** สีเขียวคือเปิดทำการ สีส้มคือช่วงประมูลหรือพักกลางวัน สีเทาคือช่วงราคาคงที่หลังปิด สีแดงคือปิดทำการ พร้อมเวลานับถอยหลังถึงช่วงถัดไป
3. **ดูแถบเวลา** แถบสีแสดงทั้งวันซื้อขาย เส้นแดงคือเวลาปัจจุบัน
4. **ดูตารางช่วงซื้อขาย** แถวที่ไฮไลต์คือช่วงที่กำลังเกิดขึ้น ตารางแสดงเวลาปักกิ่งคู่กับเวลาในเขตเวลาของคุณ และบอก (+1 วัน) หรือ (-1 วัน) เมื่อวันที่ต่างกัน
5. **เช็ก Stock Connect** หากคุณซื้อหุ้น A-share ผ่านฮ่องกง ให้ดูว่าวันนี้เปิดหรือไม่ และวันเปิดถัดไปคือวันใด
6. **วางแผนช่วงวันหยุด** เลือกปี 2026 หรือ 2027 เพื่อดูวันที่ตลาดปิดและวันที่เปิดอีกครั้ง กด "ดาวน์โหลดปฏิทิน .ics" เพื่อนำเข้า Google Calendar, Apple Calendar หรือ Outlook

## คำอธิบายศัพท์

| คำศัพท์ | ความหมายสั้น ๆ |
| --- | --- |
| SSE | ตลาดหลักทรัพย์เซี่ยงไฮ้ (Shanghai Stock Exchange) |
| SZSE | ตลาดหลักทรัพย์เซินเจิ้น (Shenzhen Stock Exchange) ใช้ตารางเวลาเดียวกับ SSE |
| BSE | ตลาดหลักทรัพย์ปักกิ่ง เน้นบริษัทขนาดเล็ก ใช้เวลาเดียวกัน |
| A-share | หุ้นของบริษัทจีนที่ซื้อขายเป็นเงินหยวน (CNY) ในตลาดแผ่นดินใหญ่ |
| เวลาปักกิ่ง | UTC+8 ทั้งปี ประเทศจีนไม่ใช้เวลาออมแสง (DST) |
| ประมูลก่อนเปิด (Opening Call Auction) | ช่วง 09:15-09:25 รวบรวมคำสั่งเพื่อหาราคาเปิด ส่งและยกเลิกคำสั่งได้ถึง 09:20 จากนั้นส่งได้อย่างเดียว ช่วง 09:25-09:30 ระบบรอเปิดตลาด |
| ซื้อขายต่อเนื่อง (Continuous Trading) | ช่วงที่คำสั่งซื้อขายจับคู่กันทันที คือ 09:30-11:30 และ 13:00-15:00 |
| ประมูลก่อนปิด (Closing Call Auction) | เซินเจิ้นหาราคาปิดจากการประมูล 14:57-15:00 ส่วนเซี่ยงไฮ้ซื้อขายต่อเนื่องจนปิด |
| ราคาคงที่หลังปิด (Fixed-Price Trading) | 15:05-15:30 ซื้อขายที่ราคาปิดของวัน เฉพาะกระดาน STAR และ ChiNext |
| STAR Market | กระดานเทคโนโลยีของเซี่ยงไฮ้ ราคาขึ้นลงได้วันละ 20% |
| ChiNext | กระดานบริษัทเติบโตของเซินเจิ้น ราคาขึ้นลงได้วันละ 20% |
| ขีดจำกัดราคา (Price Limit) | กระดานหลักขึ้นลงได้วันละ 10% หุ้น ST 5% |
| T+1 | หุ้นที่ซื้อวันนี้ขายได้ตั้งแต่วันทำการถัดไป |
| Stock Connect | ระบบเชื่อมตลาดฮ่องกงกับเซี่ยงไฮ้และเซินเจิ้น เปิดเมื่อทั้งสองตลาดเปิดทำการ |
| Northbound / Southbound | Northbound คือนักลงทุนผ่านฮ่องกงซื้อหุ้นแผ่นดินใหญ่ Southbound คือนักลงทุนแผ่นดินใหญ่ซื้อหุ้นฮ่องกง |
| Golden Week | วันหยุดยาวช่วงตรุษจีนและวันชาติ 1-7 ตุลาคม ตลาดปิดต่อเนื่องหลายวัน |
| วันทำงานชดเชย | วันเสาร์หรืออาทิตย์ที่ทางการให้ทำงานแทนวันหยุด ตลาดหุ้นไม่เปิดซื้อขายในวันเหล่านี้ |

## หมายเหตุ

วันหยุดอ้างอิงตารางของสำนักงานคณะรัฐมนตรีจีน (State Council) รวมประกาศปี 2027 เมื่อวันที่ 5 พฤศจิกายน 2026 และปฏิทินวันหยุดตลาดฮ่องกงปี 2027 ของ HKEX ตลาดอาจประกาศปรับเปลี่ยนภายหลัง การปิดกะทันหันไม่รวมอยู่ในเครื่องมือนี้ ข้อมูลนี้ใช้อ้างอิงเท่านั้น ไม่ใช่คำแนะนำการลงทุน โปรดยืนยันกับโบรกเกอร์ก่อนส่งคำสั่งซื้อขาย