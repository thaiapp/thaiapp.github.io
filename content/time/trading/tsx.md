---
title: เวลาเปิดปิดตลาดหุ้นแคนาดา ออนไลน์ ฟรี
h1: เวลาเปิดปิดตลาดหุ้นแคนาดา
description: 'ดูเวลาเปิดปิดตลาดหุ้นแคนาดา TSX แบบเรียลไทม์ พร้อมนับถอยหลัง แปลงเป็นเวลาของคุณ ดูวันหยุด ช่วงพรีมาร์เก็ตและอาฟเตอร์อาวร์ ใช้ฟรีทั้งมือถือและคอมพิวเตอร์'
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-17T09:00:00+07:00'
weight: 222
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิดตลาดหุ้นแคนาดา
- เวลาเปิดปิดตลาดหุ้นแคนาดา ออนไลน์
- เวลาและนาฬิกา
- TSX เปิดกี่โมง
- ตลาดหุ้นแคนาดาเปิดหรือปิด
- วันหยุดตลาดหุ้นแคนาดา
---

เครื่องมือนี้บอกทันทีว่าตลาดหลักทรัพย์โทรอนโต (TSX) กำลังเปิดหรือปิด พร้อมนับถอยหลังถึงเวลาเปิดหรือปิดครั้งถัดไป แปลงช่วงซื้อขายเป็นเขตเวลาของคุณ แสดงวันหยุดและวันปิดก่อนเวลา และเปรียบเทียบเวลาทำการกับตลาดอื่นทั่วโลก

<style>
.tsx-card{border:1px solid rgba(127,127,127,.35);border-radius:14px;padding:18px;text-align:center;margin:12px 0}
.tsx-badge{display:inline-block;padding:4px 14px;border-radius:999px;color:#fff;font-weight:700;background:#777}
.tsx-badge.open{background:#1a9b50}
.tsx-badge.pre{background:#c98700}
.tsx-badge.closed{background:#d64545}
.tsx-lbl{margin-top:10px;opacity:.75}
.tsx-count{font-size:2.2rem;font-weight:700;font-variant-numeric:tabular-nums;line-height:1.3}
.tsx-sub{margin:4px 0 8px}
.tsx-clocks{display:flex;flex-wrap:wrap;gap:6px 22px;justify-content:center;font-size:.95rem}
.tsx-row{display:flex;flex-wrap:wrap;gap:10px;align-items:flex-end;margin:12px 0}
.tsx-row label{display:flex;flex-direction:column;gap:4px;font-size:.9rem}
.tsx-row select,.tsx-btn{font:inherit;padding:8px 10px;border:1px solid rgba(127,127,127,.5);border-radius:8px;background:Canvas;color:CanvasText}
.tsx-btn{cursor:pointer}
.tsx-btn:hover{border-color:#1a9b50}
.tsx-msg{min-height:1.2em;font-size:.9rem;opacity:.8}
.tsx-tl{position:relative;height:26px;border-radius:6px;background:rgba(127,127,127,.18);overflow:hidden}
.tsx-seg{position:absolute;top:0;bottom:0}
.k-pre{background:#c98700}
.k-reg{background:#1a9b50}
.k-ext{background:#3b82f6}
.tsx-now{position:absolute;top:-2px;bottom:-2px;width:2px;background:#d64545}
.tsx-tlab{display:flex;justify-content:space-between;font-size:.78rem;opacity:.7;margin-top:3px}
.tsx-legend i{display:inline-block;width:12px;height:12px;border-radius:3px;margin:0 4px 0 12px;vertical-align:middle}
.tsx-wrap{overflow-x:auto}
.tsx-t{border-collapse:collapse;width:100%;min-width:420px}
.tsx-t th,.tsx-t td{border:1px solid rgba(127,127,127,.3);padding:7px 10px;text-align:left}
.tsx-t th{background:rgba(127,127,127,.15)}
.tsx-t tr.next td{background:rgba(26,155,80,.18);font-weight:600}
.tsx-t tr.past td{opacity:.5}
</style>

## ตลาดหุ้นแคนาดา (TSX) ตอนนี้เปิดหรือปิด?

<div class="tsx-card" id="tsxCard">
<span class="tsx-badge" id="tsxBadge" aria-live="polite">กำลังโหลด…</span>
<div class="tsx-lbl" id="tsxLbl"></div>
<div class="tsx-count" id="tsxCount">--:--:--</div>
<p class="tsx-sub" id="tsxSub"></p>
<div class="tsx-clocks"><span>เวลาโทรอนโต: <b id="tsxET">-</b></span><span>เวลาของคุณ: <b id="tsxLoc">-</b></span></div>
</div>

<div class="tsx-row">
<label>เขตเวลาของคุณ<select id="tsxTz"></select></label>
<label>รูปแบบเวลา<select id="tsxFmt"><option value="24">24 ชั่วโมง</option><option value="12">12 ชั่วโมง (AM/PM)</option></select></label>
<button type="button" class="tsx-btn" id="tsxRemind">🔔 เตือนก่อนเปิด/ปิด 15 นาที</button>
</div>

<p class="tsx-msg" id="tsxMsg"></p>

## ไทม์ไลน์วันนี้ตามเขตเวลาของคุณ

<div class="tsx-tl" id="tsxTl" aria-hidden="true"></div>
<div class="tsx-tlab"><span>00:00</span><span>06:00</span><span>12:00</span><span>18:00</span><span>24:00</span></div>
<p class="tsx-legend"><i class="k-pre"></i>ก่อนเปิดตลาด<i class="k-reg"></i>ซื้อขายปกติ<i class="k-ext"></i>ช่วงขยายเวลา<i style="background:#d64545;width:3px"></i>ตอนนี้</p>

## ตารางช่วงซื้อขายของ TSX

<p id="tsxSessNote"></p>
<div class="tsx-wrap"><table class="tsx-t"><thead><tr><th>ช่วงเวลา</th><th>โทรอนโต (ET)</th><th>เวลาของคุณ</th></tr></thead><tbody id="tsxSess"></tbody></table></div>

### ตารางสรุปเป็นเวลาไทย/อินโดนีเซียตะวันตก (UTC+7)

TSX เปิดซื้อขายวันจันทร์ถึงวันศุกร์ เวลาท้องถิ่นของโทรอนโตเปลี่ยนตามเวลาออมแสง (DST) ตั้งแต่วันอาทิตย์ที่สองของเดือนมีนาคมถึงวันอาทิตย์แรกของเดือนพฤศจิกายน ขณะที่ไทยและ WIB ไม่เปลี่ยนเวลา

| ช่วงเวลา | ฤดูหนาว (EST, UTC-5) | ฤดูร้อน (EDT, UTC-4) |
| --- | --- | --- |
| ก่อนเปิดตลาด | 19:00–21:30 | 18:00–20:30 |
| ซื้อขายปกติ (9:30–16:00 ET) | 21:30–04:00 (วันถัดไป) | 20:30–03:00 (วันถัดไป) |
| ช่วงขยายเวลา (16:15–17:00 ET) | 04:15–05:00 (วันถัดไป) | 03:15–04:00 (วันถัดไป) |

สำหรับ WITA (UTC+8) ให้บวก 1 ชั่วโมง และ WIT (UTC+9) ให้บวก 2 ชั่วโมงจากตารางนี้

## วันหยุดและวันปิดก่อนเวลาของ TSX

<p>รายการนี้คำนวณจากกฎวันหยุดของ TSX สำหรับปีนี้และปีหน้า แถวสีเขียวคือวันหยุดถัดไป</p>
<div class="tsx-wrap"><table class="tsx-t"><thead><tr><th>วันที่</th><th>วัน</th><th>วันหยุด</th><th>สถานะ</th></tr></thead><tbody id="tsxHol"></tbody></table></div>
<p><button type="button" class="tsx-btn" id="tsxIcs">📅 ดาวน์โหลดปฏิทินวันหยุด (.ics)</button></p>

TSX ปิดในวันหยุดของแคนาดา เช่น วันครอบครัว วันชาติแคนาดา วันหยุดพลเรือนเดือนสิงหาคม และวันขอบคุณพระเจ้าของแคนาดาในเดือนตุลาคม แต่โดยทั่วไปยังเปิดในวันหยุดของสหรัฐฯ เช่น 4 กรกฎาคมและวันขอบคุณพระเจ้าของสหรัฐฯ ส่วนการปิดฉุกเฉินที่ประกาศกะทันหันไม่รวมอยู่ในตารางนี้

## เปรียบเทียบเวลาซ้อนทับกับตลาดอื่น

<p>ระยะเวลาที่ช่วงซื้อขายปกติของ TSX ซ้อนทับกับตลาดอื่นในวันซื้อขายเดียวกัน (ไม่นับพักกลางวันและวันหยุดของตลาดนั้น)</p>
<div class="tsx-wrap"><table class="tsx-t"><thead><tr><th>ตลาด</th><th>เวลาทำการ (ท้องถิ่น)</th><th>ซ้อนทับกับ TSX</th></tr></thead><tbody id="tsxOv"></tbody></table></div>

## วิธีใช้งานเครื่องมือ

1. ดูกล่องสถานะด้านบน ป้ายสีเขียวคือเปิดซื้อขายปกติ สีเหลืองคือก่อนเปิดตลาดหรือช่วงขยายเวลา สีแดงคือปิด ตัวเลขนับถอยหลังจะบอกว่าอีกนานเท่าไรถึงเหตุการณ์ถัดไป
2. เลือก "เขตเวลาของคุณ" เครื่องมือจะเลือกให้อัตโนมัติตามอุปกรณ์ และจำค่าที่คุณเลือกไว้ในเบราว์เซอร์
3. เลือก "รูปแบบเวลา" 24 ชั่วโมง หรือ 12 ชั่วโมง (AM/PM)
4. ดูแถบไทม์ไลน์เพื่อเห็นภาพรวมของวันนี้ในเขตเวลาของคุณ เส้นสีแดงคือเวลาปัจจุบัน
5. ดูตารางช่วงซื้อขายเพื่อเทียบเวลาโทรอนโตกับเวลาของคุณ เครื่องหมาย (+1 วัน) หมายถึงตรงกับวันถัดไปในเขตเวลาของคุณ
6. กดปุ่ม "เตือนก่อนเปิด/ปิด 15 นาที" แล้วอนุญาตการแจ้งเตือน เครื่องมือจะเตือนก่อนเปิดและก่อนปิดตลาด ทั้งนี้ต้องเปิดหน้านี้ค้างไว้ในเบราว์เซอร์
7. ตรวจวันหยุดในตารางวันหยุด หรือกด "ดาวน์โหลดปฏิทินวันหยุด (.ics)" เพื่อนำเข้า Google Calendar, Apple Calendar หรือ Outlook
8. ใช้ตารางเปรียบเทียบเพื่อดูว่า TSX ซ้อนทับกับตลาดไหนนานเท่าไร เหมาะกับการวางแผนเทรดข้ามตลาด

## คำศัพท์ที่ควรรู้

- **TSX (Toronto Stock Exchange)**: ตลาดหลักทรัพย์โทรอนโต ตลาดหุ้นหลักของแคนาดา
- **TSXV (TSX Venture Exchange)**: ตลาดสำหรับบริษัทขนาดเล็กและบริษัทระยะเริ่มต้น ใช้เวลาซื้อขายเดียวกับ TSX
- **ET (Eastern Time)**: เวลาฝั่งตะวันออกของอเมริกาเหนือ ใช้ในโทรอนโตและนิวยอร์ก
- **EST / EDT**: เวลามาตรฐาน (UTC-5) ในฤดูหนาว และเวลาออมแสง (UTC-4) ในฤดูร้อน
- **DST (Daylight Saving Time)**: เวลาออมแสง การเลื่อนนาฬิกาไปข้างหน้า 1 ชั่วโมงในช่วงฤดูร้อน
- **UTC**: เวลาสากลเชิงพิกัด ใช้เป็นฐานคำนวณส่วนต่างของเขตเวลา
- **WIB / WITA / WIT**: เวลาอินโดนีเซียตะวันตก (UTC+7) กลาง (UTC+8) และตะวันออก (UTC+9)
- **Pre-open (ก่อนเปิดตลาด)**: ช่วงรับคำสั่งซื้อขายก่อนเปิดตลาด ยังไม่จับคู่ซื้อขายตามปกติ
- **Regular session (ช่วงซื้อขายปกติ)**: ช่วงที่ตลาดจับคู่คำสั่งซื้อขายต่อเนื่อง ตั้งแต่ 9:30 ถึง 16:00 ET
- **Closing session (ช่วงปิดตลาด)**: ช่วงสั้น ๆ หลัง 16:00 ET เพื่อกำหนดราคาปิด
- **Extended session (ช่วงขยายเวลา)**: ช่วงซื้อขายหลังปิดตลาด ตั้งแต่ 16:15 ถึง 17:00 ET โบรกเกอร์บางรายไม่รองรับ
- **Early close (ปิดก่อนเวลา)**: วันที่ตลาดปิดเร็วกว่าปกติ เช่น วันคริสต์มาสอีฟ ปิด 13:00 ET
- **Observed holiday (วันหยุดชดเชย)**: วันหยุดที่เลื่อนไปวันทำการถัดไปเมื่อวันหยุดจริงตรงกับเสาร์หรืออาทิตย์
- **ATS (Alternative Trading System)**: ระบบซื้อขายทางเลือกนอกตลาดหลัก ซึ่งอาจมีเวลาทำการต่างจาก TSX
- **Trading halt (การพักการซื้อขาย)**: การหยุดซื้อขายหลักทรัพย์ชั่วคราวโดยตลาดหรือหน่วยงานกำกับ
- **Overlap (เวลาซ้อนทับ)**: ช่วงเวลาที่ตลาดสองแห่งเปิดพร้อมกัน

## คำถามที่พบบ่อย

### ตลาดหุ้นแคนาดา (TSX) เปิดกี่โมงตามเวลาไทย

TSX ซื้อขายปกติ 9:30–16:00 น. ตามเวลาโทรอนโต ตรงกับ 21:30–04:00 น. ตามเวลาไทยในช่วงเวลามาตรฐาน และ 20:30–03:00 น. ในช่วงเวลาออมแสงของแคนาดา

### TSX เปิดซื้อขายในวันหยุดของสหรัฐฯ หรือไม่

โดยทั่วไปเปิด เช่น วันที่ 4 กรกฎาคมและวันขอบคุณพระเจ้าของสหรัฐฯ แต่ TSX ปิดในวันหยุดของแคนาดา เช่น วันชาติแคนาดาและวันหยุดพลเรือนเดือนสิงหาคม

### TSX ปิดก่อนเวลาเมื่อไร

โดยทั่วไป TSX ปิดก่อนเวลาที่ 13:00 น. ตามเวลาโทรอนโตในวันคริสต์มาสอีฟ ควรตรวจสอบประกาศล่าสุดของ TMX Group ทุกปี

### มีการซื้อขายก่อนและหลังตลาดปกติหรือไม่

มี TSX มีช่วงก่อนเปิดตลาดเวลา 7:00–9:30 น. และช่วงขยายเวลา 16:15–17:00 น. ตามเวลาโทรอนโต แต่การรับคำสั่งขึ้นอยู่กับโบรกเกอร์ของคุณ

### TSX กับ TSXV เปิดเวลาเดียวกันหรือไม่

ใช่ ทั้งสองตลาดใช้เวลาซื้อขายและวันหยุดเดียวกัน

ข้อมูลในหน้านี้เพื่อการอ้างอิงเท่านั้น ไม่ใช่คำแนะนำการลงทุน เวลาและวันหยุดอาจเปลี่ยนแปลง โปรดยืนยันกับประกาศอย่างเป็นทางการของ TMX Group และโบรกเกอร์ของคุณก่อนซื้อขาย

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[
{"@type":"Question","name":"ตลาดหุ้นแคนาดา (TSX) เปิดกี่โมงตามเวลาไทย","acceptedAnswer":{"@type":"Answer","text":"TSX ซื้อขายปกติ 9:30–16:00 น. ตามเวลาโทรอนโต ตรงกับ 21:30–04:00 น. ตามเวลาไทยในช่วงเวลามาตรฐาน และ 20:30–03:00 น. ในช่วงเวลาออมแสงของแคนาดา"}},
{"@type":"Question","name":"TSX เปิดซื้อขายในวันหยุดของสหรัฐฯ หรือไม่","acceptedAnswer":{"@type":"Answer","text":"โดยทั่วไปเปิด เช่น วันที่ 4 กรกฎาคมและวันขอบคุณพระเจ้าของสหรัฐฯ แต่ TSX ปิดในวันหยุดของแคนาดา เช่น วันชาติแคนาดาและวันหยุดพลเรือนเดือนสิงหาคม"}},
{"@type":"Question","name":"TSX ปิดก่อนเวลาเมื่อไร","acceptedAnswer":{"@type":"Answer","text":"โดยทั่วไป TSX ปิดก่อนเวลาที่ 13:00 น. ตามเวลาโทรอนโตในวันคริสต์มาสอีฟ ควรตรวจสอบประกาศล่าสุดของ TMX Group ทุกปี"}},
{"@type":"Question","name":"มีการซื้อขายก่อนและหลังตลาดปกติหรือไม่","acceptedAnswer":{"@type":"Answer","text":"มี TSX มีช่วงก่อนเปิดตลาดเวลา 7:00–9:30 น. และช่วงขยายเวลา 16:15–17:00 น. ตามเวลาโทรอนโต แต่การรับคำสั่งขึ้นอยู่กับโบรกเกอร์ของคุณ"}},
{"@type":"Question","name":"TSX กับ TSXV เปิดเวลาเดียวกันหรือไม่","acceptedAnswer":{"@type":"Answer","text":"ใช่ ทั้งสองตลาดใช้เวลาซื้อขายและวันหยุดเดียวกัน"}}
]}
</script>

<script>
(function () {
  "use strict";
  var ET = "America/Toronto";
  var DAY = 86400000;
  var TD = ["อา.", "จ.", "อ.", "พ.", "พฤ.", "ศ.", "ส."];
  var TM = ["ม.ค.", "ก.พ.", "มี.ค.", "เม.ย.", "พ.ค.", "มิ.ย.", "ก.ค.", "ส.ค.", "ก.ย.", "ต.ค.", "พ.ย.", "ธ.ค."];
  var ZONES = [
    ["Asia/Jakarta", "WIB · จาการ์ตา (UTC+7)"],
    ["Asia/Makassar", "WITA · มากัสซาร์ (UTC+8)"],
    ["Asia/Jayapura", "WIT · จายาปุระ (UTC+9)"],
    ["Asia/Bangkok", "กรุงเทพฯ (UTC+7)"],
    ["Asia/Singapore", "สิงคโปร์ (UTC+8)"],
    ["Asia/Tokyo", "โตเกียว (UTC+9)"],
    ["Asia/Dubai", "ดูไบ (UTC+4)"],
    ["Europe/London", "ลอนดอน"],
    ["America/New_York", "นิวยอร์ก"],
    ["America/Los_Angeles", "ลอสแอนเจลิส"],
    ["Australia/Sydney", "ซิดนีย์"]
  ];
  var EXS = [
    ["NYSE / Nasdaq", "America/New_York", 9, 30, 16, 0],
    ["LSE ลอนดอน", "Europe/London", 8, 0, 16, 30],
    ["Xetra เยอรมนี", "Europe/Berlin", 9, 0, 17, 30],
    ["TSE โตเกียว", "Asia/Tokyo", 9, 0, 15, 30],
    ["HKEX ฮ่องกง", "Asia/Hong_Kong", 9, 30, 16, 0],
    ["SGX สิงคโปร์", "Asia/Singapore", 9, 0, 17, 0],
    ["ASX ซิดนีย์", "Australia/Sydney", 10, 0, 16, 0],
    ["IDX อินโดนีเซีย", "Asia/Jakarta", 9, 0, 15, 50],
    ["SET ไทย", "Asia/Bangkok", 10, 0, 16, 30]
  ];
  var NAMES = { pre: "ก่อนเปิดตลาด (Pre-open)", reg: "ซื้อขายปกติ (Regular)", ext: "ช่วงขยายเวลา (Extended)" };
  var S = { tz: "Asia/Jakarta", fmt: "24", remind: false };
  var lastKey = "";
  var TL = { ds: 0 };
  var notified = {};
  function $(id) { return document.getElementById(id); }
  function pad(n) { return (n > 9 ? "" : "0") + n; }
  function validTz(tz) { try { new Intl.DateTimeFormat("en-US", { timeZone: tz }); return true; } catch (e) { return false; } }
  function parts(ts, tz) {
    var f = new Intl.DateTimeFormat("en-US", { timeZone: tz, hourCycle: "h23", year: "numeric", month: "numeric", day: "numeric", hour: "numeric", minute: "numeric", second: "numeric" });
    var o = {};
    f.formatToParts(new Date(ts)).forEach(function (p) { o[p.type] = p.value; });
    return { y: +o.year, m: +o.month, d: +o.day, h: +o.hour % 24, mi: +o.minute, s: +o.second };
  }
  function offset(ts, tz) {
    var p = parts(ts, tz);
    return Date.UTC(p.y, p.m - 1, p.d, p.h, p.mi, p.s) - Math.floor(ts / 1000) * 1000;
  }
  function wall(y, m, d, h, mi, tz) {
    var g = Date.UTC(y, m - 1, d, h, mi);
    var t = g - offset(g, tz);
    return g - offset(t, tz);
  }
  function dow(y, m, d) { return new Date(Date.UTC(y, m - 1, d)).getUTCDay(); }
  function addD(y, m, d, n) { var t = new Date(Date.UTC(y, m - 1, d + n)); return [t.getUTCFullYear(), t.getUTCMonth() + 1, t.getUTCDate()]; }
  function nthMon(y, m, n) { return [y, m, 1 + ((8 - dow(y, m, 1)) % 7) + (n - 1) * 7]; }
  function wk(a) { while (dow(a[0], a[1], a[2]) === 0 || dow(a[0], a[1], a[2]) === 6) { a = addD(a[0], a[1], a[2], 1); } return a; }
  function ymd(y, m, d) { return "" + y + pad(m) + pad(d); }
  function easter(y) {
    var a = y % 19, b = Math.floor(y / 100), c = y % 100, d = Math.floor(b / 4), e = b % 4;
    var f = Math.floor((b + 8) / 25), g = Math.floor((b - f + 1) / 3), h = (19 * a + b - d - g + 15) % 30;
    var i = Math.floor(c / 4), k = c % 4, l = (32 + 2 * e + 2 * i - h - k) % 7;
    var m = Math.floor((a + 11 * h + 22 * l) / 451);
    var mo = Math.floor((h + l - 7 * m + 114) / 31), da = ((h + l - 7 * m + 114) % 31) + 1;
    return [y, mo, da];
  }
  var HC = {};
  function hol(y) {
    if (HC[y]) { return HC[y]; }
    var list = [], map = {};
    function add(a, th, en, early) {
      var h = { y: a[0], m: a[1], d: a[2], th: th, en: en, early: !!early };
      list.push(h);
      map[a[0] + "-" + a[1] + "-" + a[2]] = h;
    }
    if (dow(y, 1, 1) !== 6) { add(dow(y, 1, 1) === 0 ? [y, 1, 2] : [y, 1, 1], "วันขึ้นปีใหม่", "New Year's Day"); }
    add(nthMon(y, 2, 3), "วันครอบครัว", "Family Day");
    var e = easter(y);
    add(addD(e[0], e[1], e[2], -2), "วันศุกร์ประเสริฐ", "Good Friday");
    add([y, 5, 24 - ((dow(y, 5, 24) + 6) % 7)], "วันวิกตอเรีย", "Victoria Day");
    add(wk([y, 7, 1]), "วันชาติแคนาดา", "Canada Day");
    add(nthMon(y, 8, 1), "วันหยุดพลเรือน", "Civic Holiday");
    add(nthMon(y, 9, 1), "วันแรงงาน", "Labour Day");
    add(nthMon(y, 10, 2), "วันขอบคุณพระเจ้าแคนาดา", "Thanksgiving Day");
    var c = wk([y, 12, 25]);
    add(c, "วันคริสต์มาส", "Christmas Day");
    var b = wk([y, 12, 26]);
    if (b[1] === c[1] && b[2] === c[2]) { b = wk(addD(b[0], b[1], b[2], 1)); }
    add(b, "วันบ็อกซิงเดย์", "Boxing Day");
    var w24 = dow(y, 12, 24);
    if (w24 !== 0 && w24 !== 6) { add([y, 12, 24], "วันคริสต์มาสอีฟ", "Christmas Eve", true); }
    list.sort(function (p, q) { return (p.m * 100 + p.d) - (q.m * 100 + q.d); });
    HC[y] = { list: list, map: map };
    return HC[y];
  }
  function daySegs(y, m, d) {
    var w = dow(y, m, d);
    if (w === 0 || w === 6) { return []; }
    var h = hol(y).map[y + "-" + m + "-" + d];
    if (h && !h.early) { return []; }
    var defs = [["pre", 7, 0, 9, 30], ["reg", 9, 30, h ? 13 : 16, 0]];
    if (!h) { defs.push(["ext", 16, 15, 17, 0]); }
    return defs.map(function (x) {
      return { k: x[0], y: y, m: m, d: d, early: !!h, a: wall(y, m, d, x[1], x[2], ET), b: wall(y, m, d, x[3], x[4], ET) };
    });
  }
  function allSegs(now) {
    var p = parts(now, ET), out = [], i, t;
    for (i = -1; i !== 13; i++) {
      t = addD(p.y, p.m, p.d, i);
      out = out.concat(daySegs(t[0], t[1], t[2]));
    }
    return out;
  }
  function ft(ts, tz, sec, date) {
    var o = { timeZone: tz, hour: "2-digit", minute: "2-digit", hourCycle: S.fmt === "12" ? "h12" : "h23" };
    if (sec) { o.second = "2-digit"; }
    if (date) { o.weekday = "short"; o.day = "numeric"; o.month = "short"; }
    return new Intl.DateTimeFormat("th-TH-u-ca-gregory", o).format(new Date(ts));
  }
  function shift(ts, ref) {
    var p = parts(ts, S.tz);
    var n = Math.round((Date.UTC(p.y, p.m - 1, p.d) - Date.UTC(ref.y, ref.m - 1, ref.d)) / DAY);
    return n === 0 ? "" : " (" + (n > 0 ? "+" : "−") + Math.abs(n) + " วัน)";
  }
  function cd(ms) {
    var s = Math.max(0, Math.floor(ms / 1000));
    var d = Math.floor(s / 86400); s = s % 86400;
    var h = Math.floor(s / 3600), m = Math.floor((s % 3600) / 60);
    return (d > 0 ? d + " วัน " : "") + pad(h) + ":" + pad(m) + ":" + pad(s % 60);
  }
  function dur(ms) {
    var m = Math.round(ms / 60000);
    return Math.floor(m / 60) + " ชม." + (m % 60 ? " " + (m % 60) + " นาที" : "");
  }
  function compute(now) {
    var segs = allSegs(now), cur = null, nextReg = null, i, g;
    for (i = 0; i !== segs.length; i++) {
      g = segs[i];
      if (now >= g.a && now !== g.b && now < g.b) { cur = g; }
      if (!nextReg && g.k === "reg" && g.a > now) { nextReg = g; }
    }
    return { segs: segs, cur: cur, nextReg: nextReg, ref: cur || nextReg };
  }
  function paintStatus(c, now) {
    var badge = $("tsxBadge"), cur = c.cur, target, label, sub, cls, txt, p, key, h, reason;
    if (cur && cur.k === "reg") {
      cls = "open"; txt = "เปิดซื้อขาย"; label = "ปิดตลาดใน"; target = cur.b;
      sub = "ปิด " + ft(cur.b, S.tz, false, true) + (cur.early ? " · วันนี้ปิดก่อนเวลา" : "");
    } else if (cur && cur.k === "pre") {
      cls = "pre"; txt = "ก่อนเปิดตลาด (Pre-open)"; label = "เปิดซื้อขายปกติใน"; target = cur.b;
      sub = "เปิด " + ft(cur.b, S.tz, false, true);
    } else if (cur) {
      cls = "pre"; txt = "ช่วงขยายเวลา (Extended)"; label = "สิ้นสุดช่วงขยายเวลาใน"; target = cur.b;
      sub = "สิ้นสุด " + ft(cur.b, S.tz, false, true);
    } else {
      cls = "closed"; txt = "ปิดทำการ"; label = "เปิดซื้อขายปกติใน"; target = c.nextReg.a;
      p = parts(now, ET); key = p.y + "-" + p.m + "-" + p.d;
      h = hol(p.y).map[key];
      reason = (dow(p.y, p.m, p.d) === 0 || dow(p.y, p.m, p.d) === 6) ? "สุดสัปดาห์" : (h && !h.early ? "วันหยุด: " + h.th : "นอกเวลาซื้อขาย");
      sub = reason + " · เปิดครั้งถัดไป " + ft(c.nextReg.a, S.tz, false, true);
    }
    badge.className = "tsx-badge " + cls;
    badge.textContent = txt;
    $("tsxLbl").textContent = label;
    $("tsxCount").textContent = cd(target - now);
    $("tsxSub").textContent = sub + " (เวลาของคุณ)";
    $("tsxET").textContent = ft(now, ET, true);
    $("tsxLoc").textContent = ft(now, S.tz, true);
    c.target = target;
  }
  function paintStatic(c, now) {
    var ref = c.ref, rows = "", day = daySegs(ref.y, ref.m, ref.d), p = parts(now, ET), i;
    $("tsxSessNote").textContent = "ตารางของวัน" + TD[dow(ref.y, ref.m, ref.d)] + "ที่ " + ref.d + " " + TM[ref.m - 1] + " " + ref.y + " (ตามวันที่ในโทรอนโต)" + (ref.early ? " · วันนี้ปิดก่อนเวลา" : "");
    day.forEach(function (g) {
      rows += "<tr><td>" + NAMES[g.k] + "</td><td>" + ft(g.a, ET) + "–" + ft(g.b, ET) + "</td><td>" + ft(g.a, S.tz) + "–" + ft(g.b, S.tz) + shift(g.b, ref) + "</td></tr>";
    });
    $("tsxSess").innerHTML = rows;
    var lp = parts(now, S.tz), ds = wall(lp.y, lp.m, lp.d, 0, 0, S.tz), de = ds + DAY, tl = $("tsxTl");
    TL.ds = ds;
    tl.innerHTML = "";
    c.segs.forEach(function (g) {
      if (g.b > ds && g.a < de) {
        var el = document.createElement("div");
        el.className = "tsx-seg k-" + g.k;
        el.style.left = ((Math.max(g.a, ds) - ds) / DAY * 100) + "%";
        el.style.width = ((Math.min(g.b, de) - Math.max(g.a, ds)) / DAY * 100) + "%";
        tl.appendChild(el);
      }
    });
    var nowEl = document.createElement("div");
    nowEl.className = "tsx-now"; nowEl.id = "tsxNow";
    tl.appendChild(nowEl);
    var today = p.y * 10000 + p.m * 100 + p.d, flagged = false, hr = "";
    [p.y, p.y + 1].forEach(function (y) {
      hol(y).list.forEach(function (h) {
        var k = h.y * 10000 + h.m * 100 + h.d, cls = "";
        if (k < today) { cls = "past"; } else if (!flagged) { cls = "next"; flagged = true; }
        hr += '<tr class="' + cls + '"><td>' + h.d + " " + TM[h.m - 1] + " " + h.y + "</td><td>" + TD[dow(h.y, h.m, h.d)] + "</td><td>" + h.th + " (" + h.en + ")</td><td>" + (h.early ? "ปิดก่อนเวลา 13:00 ET" : "ปิดทั้งวัน") + "</td></tr>";
      });
    });
    $("tsxHol").innerHTML = hr;
    var reg = day.filter(function (g) { return g.k === "reg"; })[0], ov = "";
    if (reg) {
      EXS.forEach(function (x) {
        var tot = 0, j, t, a, b, o;
        for (j = -1; j !== 2; j++) {
          t = addD(ref.y, ref.m, ref.d, j);
          if (dow(t[0], t[1], t[2]) === 0 || dow(t[0], t[1], t[2]) === 6) { continue; }
          a = wall(t[0], t[1], t[2], x[2], x[3], x[1]);
          b = wall(t[0], t[1], t[2], x[4], x[5], x[1]);
          o = Math.min(b, reg.b) - Math.max(a, reg.a);
          if (o > 0) { tot += o; }
        }
        ov += "<tr><td>" + x[0] + "</td><td>" + pad(x[2]) + ":" + pad(x[3]) + "–" + pad(x[4]) + ":" + pad(x[5]) + "</td><td>" + (tot > 0 ? dur(tot) : "ไม่ซ้อนทับ") + "</td></tr>";
      });
    }
    $("tsxOv").innerHTML = ov;
  }
  function checkRemind(c, now) {
    if (!S.remind || !c.target) { return; }
    var left = c.target - now;
    if (left > 0 && left <= 900000 && !notified[c.target]) {
      notified[c.target] = true;
      try {
        new Notification("TSX: " + (c.cur && c.cur.k === "reg" ? "ตลาดจะปิด" : "ตลาดจะเปิด") + " ในอีก " + Math.ceil(left / 60000) + " นาที");
      } catch (e) {}
    }
  }
  function update(force) {
    var now = Date.now(), c = compute(now), p = parts(now, ET), lp = parts(now, S.tz);
    paintStatus(c, now);
    var key = [c.ref.y, c.ref.m, c.ref.d, S.tz, S.fmt, p.d, lp.d].join("|");
    if (force || key !== lastKey) { lastKey = key; paintStatic(c, now); }
    var n = $("tsxNow");
    if (n) { n.style.left = Math.min(100, Math.max(0, (now - TL.ds) / DAY * 100)) + "%"; }
    checkRemind(c, now);
  }
  function buildIcs() {
    var p = parts(Date.now(), ET);
    var stamp = new Date().toISOString().replace(/[-:]/g, "").replace(/\.\d+/, "");
    var L = ["BEGIN:VCALENDAR", "VERSION:2.0", "PRODID:-//TSX Hours//TH", "CALSCALE:GREGORIAN", "X-WR-CALNAME:TSX Holidays"];
    [p.y, p.y + 1].forEach(function (y) {
      hol(y).list.forEach(function (h) {
        var n = addD(h.y, h.m, h.d, 1);
        L.push("BEGIN:VEVENT", "UID:tsx-" + ymd(h.y, h.m, h.d) + "@tsx-hours", "DTSTAMP:" + stamp,
          "DTSTART;VALUE=DATE:" + ymd(h.y, h.m, h.d), "DTEND;VALUE=DATE:" + ymd(n[0], n[1], n[2]),
          "SUMMARY:TSX " + (h.early ? "early close 13:00 ET - " : "closed - ") + h.en, "END:VEVENT");
      });
    });
    L.push("END:VCALENDAR");
    return L.join("\r\n");
  }
  function init() {
    var dev = "";
    try { dev = Intl.DateTimeFormat().resolvedOptions().timeZone || ""; } catch (e) {}
    if (dev && validTz(dev)) { S.tz = dev; }
    try {
      var v = JSON.parse(localStorage.getItem("tsxPrefs") || "{}");
      if (v.tz && validTz(v.tz)) { S.tz = v.tz; }
      if (v.fmt === "12" || v.fmt === "24") { S.fmt = v.fmt; }
    } catch (e) {}
    var sel = $("tsxTz"), known = false;
    ZONES.forEach(function (z) {
      var o = document.createElement("option");
      o.value = z[0]; o.textContent = z[1];
      if (z[0] === S.tz) { known = true; }
      sel.appendChild(o);
    });
    if (!known) {
      var o2 = document.createElement("option");
      o2.value = S.tz; o2.textContent = "เขตเวลาอุปกรณ์ (" + S.tz + ")";
      sel.insertBefore(o2, sel.firstChild);
    }
    sel.value = S.tz;
    $("tsxFmt").value = S.fmt;
    function save() { try { localStorage.setItem("tsxPrefs", JSON.stringify({ tz: S.tz, fmt: S.fmt })); } catch (e) {} }
    sel.addEventListener("change", function () { S.tz = sel.value; save(); update(true); });
    $("tsxFmt").addEventListener("change", function () { S.fmt = $("tsxFmt").value; save(); update(true); });
    $("tsxIcs").addEventListener("click", function () {
      try {
        var blob = new Blob([buildIcs()], { type: "text/calendar;charset=utf-8" });
        var a = document.createElement("a");
        a.href = URL.createObjectURL(blob); a.download = "tsx-holidays.ics";
        document.body.appendChild(a); a.click(); document.body.removeChild(a);
        setTimeout(function () { URL.revokeObjectURL(a.href); }, 1000);
        $("tsxMsg").textContent = "ดาวน์โหลดไฟล์ปฏิทินแล้ว";
      } catch (e) { $("tsxMsg").textContent = "เบราว์เซอร์นี้ไม่รองรับการดาวน์โหลดไฟล์ปฏิทิน"; }
    });
    var rb = $("tsxRemind");
    rb.addEventListener("click", function () {
      if (S.remind) { S.remind = false; rb.textContent = "🔔 เตือนก่อนเปิด/ปิด 15 นาที"; $("tsxMsg").textContent = "ปิดการเตือนแล้ว"; return; }
      if (typeof Notification === "undefined" || !Notification.requestPermission) { $("tsxMsg").textContent = "เบราว์เซอร์นี้ไม่รองรับการแจ้งเตือน"; return; }
      Notification.requestPermission().then(function (r) {
        if (r === "granted") { S.remind = true; rb.textContent = "🔔 เตือนอยู่ (กดเพื่อปิด)"; $("tsxMsg").textContent = "จะเตือนก่อนเปิดและก่อนปิดตลาด 15 นาที โปรดเปิดหน้านี้ค้างไว้"; }
        else { $("tsxMsg").textContent = "ยังไม่ได้รับอนุญาตให้แจ้งเตือน โปรดอนุญาตในการตั้งค่าเบราว์เซอร์"; }
      });
    });
    update(true);
    setInterval(function () { update(false); }, 1000);
  }
  try { init(); } catch (err) {
    var b = document.getElementById("tsxBadge");
    if (b) { b.textContent = "เกิดข้อผิดพลาดในการโหลดเครื่องมือ"; }
  }
})();
</script>