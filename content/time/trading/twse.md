---
title: เวลาเปิดปิดตลาดหุ้นไต้หวัน ออนไลน์ ฟรี
h1: เวลาเปิดปิดตลาดหุ้นไต้หวัน
description: ดูเวลาเปิดปิดตลาดหุ้นไต้หวัน (TWSE) สถานะเปิด/ปิดแบบเรียลไทม์ นับถอยหลังถึงเปิดตลาด แปลงเป็นเวลาของคุณ พร้อมวันหยุดและตารางเซสชัน ใช้ฟรี ไม่ต้องลงทะเบียน
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-01T08:45:00+07:00'
weight: 184
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิดตลาดหุ้นไต้หวัน
- เวลาเปิดปิดตลาดหุ้นไต้หวัน ออนไลน์
- เวลาและนาฬิกา
---

เครื่องมือนี้บอกสถานะ **เปิด/ปิด** ของตลาดหลักทรัพย์ไต้หวัน (TWSE) แบบเรียลไทม์ พร้อมนับถอยหลังถึงเวลาเปิดหรือปิดตลาด และแปลงเวลาเป็นเขตเวลาของคุณโดยอัตโนมัติ ตัวเลขใหญ่ อ่านง่ายบนทุกหน้าจอ ไม่ต้องลงทะเบียน

<style>
.twse-tool{margin:1rem 0}
.twse-top{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:12px}
.twse-card{border:1px solid rgba(127,127,127,.35);border-radius:12px;padding:14px 16px;background:rgba(127,127,127,.08)}
.twse-label{font-size:.85rem;opacity:.75;margin-bottom:2px}
.twse-clock{font-size:clamp(2rem,7vw,3rem);font-weight:700;font-variant-numeric:tabular-nums;line-height:1.15}
.twse-sub{font-size:.9rem;opacity:.85;margin-top:4px}
.twse-badge{display:inline-block;margin-top:8px;padding:4px 14px;border-radius:999px;font-weight:700;color:#fff;background:#b42318}
.twse-badge.twse-open{background:#067647}
.twse-badge.twse-preopen,.twse-badge.twse-closing{background:#b54708}
.twse-badge.twse-after{background:#175cd3}
.twse-actions{display:flex;flex-wrap:wrap;gap:8px;margin:12px 0}
.twse-btn,.twse-select{font:inherit;color:inherit;border:1px solid rgba(127,127,127,.5);background:rgba(127,127,127,.12);border-radius:8px;padding:7px 12px;cursor:pointer}
.twse-select{max-width:100%;margin-top:6px}
.twse-wrap{overflow-x:auto;margin:.5rem 0 1rem}
.twse-table{width:100%;border-collapse:collapse;min-width:560px}
.twse-table th,.twse-table td{border:1px solid rgba(127,127,127,.35);padding:8px 10px;text-align:left;vertical-align:top}
.twse-table tr.twse-active td{background:rgba(6,118,71,.2);font-weight:600}
.twse-hol{margin:.5rem 0 1rem;padding-left:1.2rem}
.twse-tool:fullscreen{padding:24px;overflow:auto;background:Canvas;color:CanvasText}
</style>

<div class="twse-tool" id="twse-tool">
<div class="twse-top">
<div class="twse-card">
<div class="twse-label">เวลาไทเป (UTC+8)</div>
<div class="twse-clock" id="twse-tw-clock">--:--:--</div>
<div class="twse-sub" id="twse-tw-date"></div>
<div class="twse-badge" id="twse-status" role="status" aria-live="polite">กำลังโหลด</div>
<div class="twse-sub" id="twse-note"></div>
</div>
<div class="twse-card">
<div class="twse-label" id="twse-cd-label">นับถอยหลัง</div>
<div class="twse-clock" id="twse-cd">--:--:--</div>
<div class="twse-sub" id="twse-cd-target"></div>
</div>
<div class="twse-card">
<div class="twse-label">เวลาของคุณ</div>
<div class="twse-clock" id="twse-my-clock">--:--:--</div>
<div class="twse-sub" id="twse-diff"></div>
<label class="twse-sub">เขตเวลา<br><select class="twse-select" id="twse-tz" aria-label="เลือกเขตเวลาของคุณ"></select></label>
</div>
</div>
<div class="twse-actions">
<button type="button" class="twse-btn" id="twse-ics">เพิ่มวันเปิดตลาดถัดไปลงปฏิทิน (.ics)</button>
<button type="button" class="twse-btn" id="twse-fs">โหมดเต็มจอ</button>
</div>
<noscript>เปิด JavaScript เพื่อดูสถานะสดและนับถอยหลัง ตลาดซื้อขายปกติ 09:00–13:30 น. เวลาไทเป (08:00–12:30 น. เวลาไทย) วันจันทร์–ศุกร์</noscript>
</div>

## วิธีใช้งานเครื่องมือ

1. **ดูสถานะตลาด** ที่การ์ดซ้าย ป้ายสีเขียวคือเปิดซื้อขาย สีส้มคือช่วงก่อนเปิดหรือประมูลปิด สีน้ำเงินคือปิดตลาดหลักแต่ยังมีซื้อขายหลังปิด และสีแดงคือปิดทำการ
2. **อ่านนับถอยหลัง** ที่การ์ดกลาง ระหว่างตลาดเปิดจะนับถึงเวลาปิด 13:30 นอกเวลาจะนับถึงการเปิดครั้งถัดไป และข้ามเสาร์–อาทิตย์กับวันหยุดให้เอง
3. **เลือกเขตเวลา** ที่การ์ดขวา ค่าเริ่มต้นคืออัตโนมัติตามอุปกรณ์ เครื่องมือจะแสดงส่วนต่างจากเวลาไทเปและจำค่าที่เลือกไว้ในเบราว์เซอร์
4. **ดูตารางเซสชัน** แถวที่ไฮไลต์สีเขียวคือเซสชันที่กำลังทำงานอยู่ คอลัมน์ "เวลาของคุณ" แปลงให้ตามเขตเวลาที่เลือก หากข้ามวันจะมี (+1 วัน) หรือ (-1 วัน) กำกับ
5. **กดปุ่มเพิ่มลงปฏิทิน** เพื่อดาวน์โหลดไฟล์ .ics ของการเปิดตลาดครั้งถัดไป มีเตือนล่วงหน้า 15 นาที ใช้ได้กับ Google Calendar, Apple Calendar และ Outlook
6. **กดโหมดเต็มจอ** เมื่ออยากเปิดทิ้งไว้บนจอสำรองเป็นนาฬิกาตลาด
7. **เช็กวันหยุดถัดไป** ที่หัวข้อวันหยุดด้านล่างก่อนวางแผนซื้อขาย เพราะตลาดอาจปิดกะทันหันจากไต้ฝุ่นซึ่งไม่อยู่ในปฏิทินล่วงหน้า

## ตารางเซสชันซื้อขายหุ้นไต้หวัน

<div class="twse-wrap">
<table class="twse-table" id="twse-sessions">
<thead><tr><th>เซสชัน</th><th>เวลาไทเป</th><th>เวลาของคุณ</th><th>หมายเหตุ</th></tr></thead>
<tbody>
<tr data-s="30600" data-e="32400"><td>ก่อนเปิดตลาด / ประมูลเปิด (Opening call auction)</td><td>08:30–09:00</td><td>-</td><td>รับคำสั่งก่อนเปิด จับคู่หาราคาเปิดที่ 09:00</td></tr>
<tr data-s="32400" data-e="48300"><td>ซื้อขายต่อเนื่อง (Continuous trading)</td><td>09:00–13:25</td><td>-</td><td>ช่วงหลักของวัน จับคู่ทันทีเมื่อราคาตรงกัน</td></tr>
<tr data-s="48300" data-e="48600"><td>ประมูลปิด (Closing call auction)</td><td>13:25–13:30</td><td>-</td><td>5 นาทีสุดท้าย หาราคาปิดของวัน</td></tr>
<tr data-s="32400" data-e="48600"><td>ซื้อขายเศษหุ้นระหว่างวัน (Intraday odd-lot)</td><td>09:00–13:30</td><td>-</td><td>ตั้งแต่ 7 ธ.ค. 2026 ส่งคำสั่งได้ 08:30 และจับคู่ตั้งแต่ 09:00 ก่อนหน้านั้นรอบแรกคือ 09:10</td></tr>
<tr data-s="49200" data-e="52200"><td>ซื้อขายเศษหุ้นหลังปิด (After-hours odd-lot)</td><td>13:40–14:30</td><td>-</td><td>ส่งคำสั่ง 13:40–14:30 จับคู่ที่ 14:30</td></tr>
<tr data-s="50400" data-e="52200"><td>ซื้อขายราคาคงที่หลังปิด (After-hours fixed price)</td><td>14:00–14:30</td><td>-</td><td>ส่งคำสั่ง 14:00–14:30 ซื้อขายที่ราคาปิดของวัน จับคู่ที่ 14:30</td></tr>
<tr data-s="32400" data-e="61200"><td>ซื้อขายบล็อก (Block trading, non-paired)</td><td>09:00–17:00</td><td>-</td><td>ซื้อขายรายการใหญ่แบบไม่จับคู่</td></tr>
</tbody>
</table>
</div>

เวลาทั้งหมดเป็นเวลาไทเป ซื้อขายวันจันทร์–ศุกร์ ไม่มีพักเที่ยง และไต้หวันไม่ใช้เวลาออมแสง (DST) จึงต่างจากเวลาไทย 1 ชั่วโมงตลอดปี

## วันหยุดตลาดหุ้นไต้หวันที่กำลังจะมาถึง

<ul class="twse-hol" id="twse-hol"><li>กำลังโหลด</li></ul>

ปฏิทินวันหยุดปี 2026 (ค.ศ.) ที่ตลาดปิดทำการ นอกเหนือจากเสาร์–อาทิตย์

| วันที่ | วันหยุด |
| --- | --- |
| 1 ม.ค. | วันสถาปนาสาธารณรัฐจีน |
| 16–20 ก.พ. | ตรุษจีน |
| 27 ก.พ. | วันรำลึกเหตุการณ์ 228 (ชดเชย) |
| 3 เม.ย. | วันเด็ก (ชดเชย) |
| 6 เม.ย. | เทศกาลเชงเม้ง (ชดเชย) |
| 1 พ.ค. | วันแรงงาน |
| 19 มิ.ย. | เทศกาลไหว้บ๊ะจ่าง |
| 25 ก.ย. | เทศกาลไหว้พระจันทร์ |
| 28 ก.ย. | วันครู |
| 9 ต.ค. | วันชาติ (ชดเชย) |
| 26 ต.ค. | วันคืนสู่มาตุภูมิไต้หวัน (ชดเชย) |
| 25 ธ.ค. | วันรัฐธรรมนูญ |

ปี 2027 เครื่องมือรู้เฉพาะวันที่ 1 ม.ค. (วันสถาปนาสาธารณรัฐจีน) ส่วนวันอื่นให้รอ TWSE ประกาศปฏิทินอย่างเป็นทางการ แล้วตรวจสอบที่ [เว็บไซต์ TWSE](https://www.twse.com.tw/en/products/system/trading.html) หรือ [ปฏิทินของ TAIFEX](https://www.taifex.com.tw/enl/eng5/ccpCalendar)

## คำศัพท์ที่ควรรู้

- **TWSE (Taiwan Stock Exchange)** ตลาดหลักทรัพย์ไต้หวัน ตั้งอยู่ที่ไทเป เป็นตลาดหลักของหุ้นไต้หวัน
- **TPEx (Taipei Exchange)** ตลาดหลักทรัพย์นอกตลาด (OTC) ของไต้หวัน ใช้เวลาซื้อขายหลักเดียวกับ TWSE
- **TAIEX** ดัชนีหุ้นไต้หวันที่ใช้วัดภาพรวมตลาด TWSE
- **เวลาไทเป (CST, UTC+8)** เขตเวลามาตรฐานของไต้หวัน เร็วกว่าเวลาไทย 1 ชั่วโมง
- **DST (เวลาออมแสง)** การเลื่อนนาฬิกาตามฤดูกาล ไต้หวันไม่ใช้ แต่ตลาดอย่างสหรัฐฯ และยุโรปใช้ จึงทำให้ส่วนต่างเวลากับประเทศเหล่านั้นเปลี่ยนไปในรอบปี
- **Call auction (ประมูลเปิด/ปิด)** วิธีรวบรวมคำสั่งแล้วจับคู่ครั้งเดียวที่ราคาเดียว ใช้ตอนเปิดและ 5 นาทีสุดท้ายก่อนปิด
- **Continuous trading (ซื้อขายต่อเนื่อง)** จับคู่คำสั่งทันทีที่ราคาซื้อและขายตรงกัน ช่วง 09:00–13:25
- **Pre-open (ก่อนเปิดตลาด)** ช่วง 08:30–09:00 ที่รับคำสั่งแต่ยังไม่จับคู่
- **Odd-lot (เศษหุ้น)** การซื้อขายต่ำกว่า 1,000 หุ้น ซึ่งเป็นหน่วยซื้อขายมาตรฐานของหุ้นส่วนใหญ่
- **After-hours fixed price (ราคาคงที่หลังปิด)** ซื้อขายที่ราคาปิดของวันในช่วง 14:00–14:30
- **Block trading (ซื้อขายบล็อก)** การซื้อขายรายการขนาดใหญ่นอกกระดานปกติ
- **ชะลอเปิด/ปิดตลาด (Volatility interruption)** หากราคาจำลองผันผวนมาก ตลาดอาจเลื่อนเปิดไป 09:02 หรือเลื่อนปิดไป 13:33
- **ขีดจำกัดราคา (Price limit)** ราคาหุ้นขึ้นหรือลงได้ไม่เกิน 10% ต่อวันจากราคาอ้างอิง
- **T+2 (การชำระราคา)** ชำระเงินและส่งมอบหุ้น 2 วันทำการหลังวันซื้อขาย ไม่นับเสาร์–อาทิตย์และวันหยุดตลาด
- **วันหยุดชดเชย (Observed)** วันหยุดที่เลื่อนมาเมื่อวันหยุดจริงตรงกับเสาร์–อาทิตย์

## คำถามที่พบบ่อย

### ตลาดหุ้นไต้หวันเปิดกี่โมง เทียบเวลาไทยได้เท่าไร

เปิดซื้อขาย 09:00 และปิด 13:30 เวลาไทเป วันจันทร์–ศุกร์ ตรงกับ 08:00–12:30 น. เวลาไทย เพราะไต้หวันเร็วกว่าไทย 1 ชั่วโมง

### ตลาดหุ้นไต้หวันปิด 13:25 หรือ 13:30

ตลาดปิดที่ 13:30 ส่วน 13:25 คือเวลาสิ้นสุดซื้อขายต่อเนื่อง จากนั้นเป็นช่วงประมูลปิด 5 นาทีเพื่อหาราคาปิด บางเว็บจึงเขียน 13:25 ซึ่งหมายถึงจุดสิ้นสุดซื้อขายต่อเนื่อง

### ตลาดหุ้นไต้หวันมีพักเที่ยงไหม

ไม่มี ซื้อขายต่อเนื่องตั้งแต่ 09:00 ถึง 13:25 โดยไม่หยุดพัก

### ไต้หวันใช้เวลาออมแสง (DST) หรือไม่

ไม่ใช้ เวลาซื้อขายตามเวลาไทเปจึงคงที่ตลอดปี ส่วนเวลาในประเทศที่ใช้ DST จะเปลี่ยนไปหนึ่งชั่วโมงตามฤดูกาล

### วันไหนตลาดหุ้นไต้หวันปิด

ปิดวันเสาร์–อาทิตย์และวันหยุดตามปฏิทิน TWSE นอกจากนี้ตลาดอาจปิดกะทันหันเมื่อมีประกาศหยุดงานจากไต้ฝุ่น ซึ่งไม่มีในปฏิทินล่วงหน้า

### หลังปิดตลาดยังซื้อขายได้ไหม

ได้ในบางรูปแบบ ได้แก่ ซื้อขายเศษหุ้นหลังปิด 13:40–14:30 และซื้อขายราคาคงที่หลังปิด 14:00–14:30 โดยจับคู่ที่ 14:30

## ข้อควรทราบ

ข้อมูลในหน้านี้เพื่อการอ้างอิงเท่านั้น ไม่ใช่คำแนะนำการลงทุน ตรวจสอบเวลาและประกาศล่าสุดกับตลาดหลักทรัพย์ไต้หวันก่อนซื้อขายเสมอ ข้อมูลเซสชันอ้างอิงจากเว็บไซต์ [TWSE](https://www.twse.com.tw/en/products/system/trading.html) และ [TPEx](https://www.tpex.org.tw/en-us/mainboard/trading/rules/system.html) การเปลี่ยนเวลาเศษหุ้นอ้างอิงจากข่าว [Focus Taiwan (CNA)](https://focustaiwan.tw/business/202608210012) ตรวจสอบล่าสุดเมื่อ 1 ธ.ค. 2026

<script>
(function () {
  var OFF = 28800000, DAY = 86400000;
  var HOL = {
    '2026-01-01': 'วันสถาปนาสาธารณรัฐจีน',
    '2026-02-16': 'ตรุษจีน', '2026-02-17': 'ตรุษจีน', '2026-02-18': 'ตรุษจีน', '2026-02-19': 'ตรุษจีน', '2026-02-20': 'ตรุษจีน',
    '2026-02-27': 'วันรำลึกเหตุการณ์ 228 (ชดเชย)',
    '2026-04-03': 'วันเด็ก (ชดเชย)',
    '2026-04-06': 'เทศกาลเชงเม้ง (ชดเชย)',
    '2026-05-01': 'วันแรงงาน',
    '2026-06-19': 'เทศกาลไหว้บ๊ะจ่าง',
    '2026-09-25': 'เทศกาลไหว้พระจันทร์',
    '2026-09-28': 'วันครู',
    '2026-10-09': 'วันชาติ (ชดเชย)',
    '2026-10-26': 'วันคืนสู่มาตุภูมิไต้หวัน (ชดเชย)',
    '2026-12-25': 'วันรัฐธรรมนูญ',
    '2027-01-01': 'วันสถาปนาสาธารณรัฐจีน'
  };
  var TZS = [
    ['Asia/Bangkok', 'กรุงเทพฯ'], ['Asia/Jakarta', 'จาการ์ตา (WIB)'], ['Asia/Makassar', 'มากัสซาร์ (WITA)'],
    ['Asia/Jayapura', 'จายาปุระ (WIT)'], ['Asia/Singapore', 'สิงคโปร์'], ['Asia/Hong_Kong', 'ฮ่องกง'],
    ['Asia/Tokyo', 'โตเกียว'], ['Asia/Kolkata', 'อินเดีย'], ['Europe/London', 'ลอนดอน'],
    ['Europe/Berlin', 'เบอร์ลิน'], ['America/New_York', 'นิวยอร์ก'], ['America/Los_Angeles', 'ลอสแอนเจลิส'],
    ['Australia/Sydney', 'ซิดนีย์'], ['UTC', 'UTC']
  ];
  var cache = {};
  function $(id) { return document.getElementById(id); }
  function pad(n) { return (n > 9 ? '' : '0') + n; }
  function setText(el, t) { if (el && el.textContent !== t) { el.textContent = t; } }
  function mix(a, b) { var k, o = {}; for (k in a) { o[k] = a[k]; } for (k in b) { o[k] = b[k]; } return o; }
  function fmt(loc, z, opt) {
    var k = loc + '|' + z + '|' + JSON.stringify(opt);
    if (!cache[k]) { cache[k] = new Intl.DateTimeFormat(loc, mix({ timeZone: z }, opt)); }
    return cache[k];
  }
  function parts(z, ms) {
    var p = fmt('en-GB', z, { year: 'numeric', month: 'numeric', day: 'numeric', hour: 'numeric', minute: 'numeric', second: 'numeric', hourCycle: 'h23' }).formatToParts(new Date(ms));
    var o = {}, i;
    for (i = 0; i !== p.length; i++) { o[p[i].type] = p[i].value; }
    return { y: +o.year, mo: +o.month, d: +o.day, h: (+o.hour) % 24, mi: +o.minute, s: +o.second };
  }
  function offMin(z, ms) {
    var p = parts(z, ms);
    return Math.round((Date.UTC(p.y, p.mo - 1, p.d, p.h, p.mi, p.s) - Math.floor(ms / 1000) * 1000) / 60000);
  }
  function okZone(z) { try { parts(z, 0); return true; } catch (e) { return false; } }
  function isTrading(dayMs) {
    var dt = new Date(dayMs), w = dt.getUTCDay();
    if (w === 0 || w === 6) { return false; }
    return !HOL[dt.toISOString().slice(0, 10)];
  }
  function nextOpen(now) {
    var base = Math.floor((now + OFF) / DAY) * DAY, i, t;
    for (i = 0; i !== 40; i++) {
      t = base + i * DAY + 32400000 - OFF;
      if (t > now && isTrading(base + i * DAY)) { return t; }
    }
    return 0;
  }
  function calc(now) {
    var base = Math.floor((now + OFF) / DAY) * DAY;
    var secs = Math.floor((now + OFF - base) / 1000);
    var key = new Date(base).toISOString().slice(0, 10);
    var w = new Date(base).getUTCDay();
    var trading = isTrading(base);
    var r = { key: key, base: base, secs: secs, trading: trading, state: 'closed', label: 'ปิดทำการ', note: 'อยู่นอกเวลาซื้อขาย', cd: 'เปิดตลาดใน', target: nextOpen(now), next: nextOpen(now) };
    var close = base + 48600000 - OFF;
    if (!trading) {
      r.note = (w === 0 || w === 6) ? 'วันเสาร์–อาทิตย์ ตลาดปิดทำการ' : 'วันหยุดตลาด: ' + HOL[key];
      return r;
    }
    if (secs >= 32400 && 48300 > secs) {
      r.state = 'open'; r.label = 'เปิดทำการ'; r.note = 'ซื้อขายต่อเนื่อง 09:00–13:25 (เวลาไทเป)'; r.cd = 'ปิดตลาดใน'; r.target = close;
    } else if (secs >= 48300 && 48600 > secs) {
      r.state = 'closing'; r.label = 'ประมูลปิด'; r.note = '5 นาทีสุดท้ายก่อนปิด หาราคาปิดของวัน'; r.cd = 'ปิดตลาดใน'; r.target = close;
    } else if (secs >= 30600 && 32400 > secs) {
      r.state = 'preopen'; r.label = 'ก่อนเปิดตลาด'; r.note = 'รับคำสั่งได้แล้ว แต่ยังไม่จับคู่จนถึง 09:00'; r.cd = 'เปิดซื้อขายใน';
    } else if (secs >= 48600 && 52200 > secs) {
      r.state = 'after'; r.label = 'ปิดตลาดหลักแล้ว'; r.note = 'ยังมีซื้อขายหลังปิดถึง 14:30 (เศษหุ้นและราคาคงที่)';
    }
    return r;
  }
  function hm(min) {
    var h = Math.floor(min / 60), m = min % 60;
    return (h > 0 ? h + ' ชม. ' : '') + (m > 0 ? m + ' นาที' : '');
  }
  function dateFmt(z, t, withTime) {
    var o = { weekday: 'short', day: 'numeric', month: 'short' };
    if (withTime) { o.hour = '2-digit'; o.minute = '2-digit'; o.hourCycle = 'h23'; }
    return fmt('th-TH-u-ca-gregory', z, o).format(new Date(t));
  }
  var sel = $('twse-tz'), detected = 'Asia/Bangkok', saved = 'auto';
  try { detected = Intl.DateTimeFormat().resolvedOptions().timeZone || detected; } catch (e) {}
  if (!okZone(detected)) { detected = 'Asia/Bangkok'; }
  try { saved = localStorage.getItem('twseTz') || 'auto'; } catch (e) {}
  (function () {
    var i, o = document.createElement('option');
    o.value = 'auto'; o.textContent = 'อัตโนมัติ (' + detected + ')'; sel.appendChild(o);
    for (i = 0; i !== TZS.length; i++) {
      if (okZone(TZS[i][0])) { o = document.createElement('option'); o.value = TZS[i][0]; o.textContent = TZS[i][1]; sel.appendChild(o); }
    }
    sel.value = saved;
    if (sel.value !== saved) { sel.value = 'auto'; }
  })();
  function zone() { return sel.value === 'auto' ? detected : sel.value; }
  var lastRows = '', lastHol = '';
  function rows(r, z) {
    var sig = z + '|' + r.key;
    if (sig === lastRows) { return; }
    lastRows = sig;
    var ref = r.key.split('-'), refMs = Date.UTC(+ref[0], +ref[1] - 1, +ref[2]);
    var trs = document.querySelectorAll('#twse-sessions tbody tr'), i, s, e, a, b;
    function lt(ms) {
      var p = parts(z, ms), d = Math.round((Date.UTC(p.y, p.mo - 1, p.d) - refMs) / DAY);
      return pad(p.h) + ':' + pad(p.mi) + (d !== 0 ? ' (' + (d > 0 ? '+' : '') + d + ' วัน)' : '');
    }
    for (i = 0; i !== trs.length; i++) {
      s = +trs[i].getAttribute('data-s'); e = +trs[i].getAttribute('data-e');
      a = r.base + s * 1000 - OFF; b = r.base + e * 1000 - OFF;
      setText(trs[i].cells[2], lt(a) + '–' + lt(b));
    }
  }
  function active(r) {
    var trs = document.querySelectorAll('#twse-sessions tbody tr'), i, on;
    for (i = 0; i !== trs.length; i++) {
      on = r.trading && r.secs >= +trs[i].getAttribute('data-s') && +trs[i].getAttribute('data-e') > r.secs;
      if (on) { trs[i].classList.add('twse-active'); } else { trs[i].classList.remove('twse-active'); }
    }
  }
  function holidays(r) {
    if (r.key === lastHol) { return; }
    lastHol = r.key;
    var ul = $('twse-hol'), keys = [], k, i, n = 0, li, days, label;
    for (k in HOL) { if (k >= r.key) { keys.push(k); } }
    keys.sort();
    ul.textContent = '';
    for (i = 0; i !== keys.length && 4 > n; i++) {
      days = Math.round((Date.parse(keys[i] + 'T00:00:00Z') - r.base) / DAY);
      label = fmt('th-TH-u-ca-gregory', 'UTC', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' }).format(new Date(keys[i] + 'T00:00:00Z'));
      li = document.createElement('li');
      li.textContent = label + ' ' + HOL[keys[i]] + (days === 0 ? ' (วันนี้)' : ' (อีก ' + days + ' วัน)');
      ul.appendChild(li); n++;
    }
    if (n === 0) {
      li = document.createElement('li');
      li.textContent = 'ยังไม่มีข้อมูลวันหยุดที่ประกาศ ตรวจสอบปฏิทินล่าสุดที่เว็บไซต์ TWSE';
      ul.appendChild(li);
    }
  }
  function tick() {
    var now = Date.now(), r = calc(now), z = zone(), t = new Date(now + OFF), p, left, d, h, m, s, diff;
    setText($('twse-tw-clock'), pad(t.getUTCHours()) + ':' + pad(t.getUTCMinutes()) + ':' + pad(t.getUTCSeconds()));
    try { setText($('twse-tw-date'), dateFmt('Asia/Taipei', now, false) + ' (ไทเป)'); } catch (e) { setText($('twse-tw-date'), r.key); }
    setText($('twse-status'), r.label);
    $('twse-status').className = 'twse-badge twse-' + r.state;
    setText($('twse-note'), r.note);
    setText($('twse-cd-label'), r.cd);
    left = Math.max(0, Math.floor((r.target - now) / 1000));
    d = Math.floor(left / 86400); h = Math.floor((left % 86400) / 3600); m = Math.floor((left % 3600) / 60); s = left % 60;
    setText($('twse-cd'), (d > 0 ? d + ' วัน ' : '') + pad(h) + ':' + pad(m) + ':' + pad(s));
    try {
      setText($('twse-cd-target'), 'ไทเป ' + dateFmt('Asia/Taipei', r.target, true) + ' = เวลาของคุณ ' + dateFmt(z, r.target, true));
      p = parts(z, now);
      setText($('twse-my-clock'), pad(p.h) + ':' + pad(p.mi) + ':' + pad(p.s));
      diff = offMin(z, now) - 480;
      setText($('twse-diff'), diff === 0 ? 'เวลาเท่ากับไทเป' : (diff > 0 ? 'เร็วกว่าไทเป ' : 'ช้ากว่าไทเป ') + hm(Math.abs(diff)));
      rows(r, z);
    } catch (e) {}
    active(r);
    holidays(r);
  }
  function makeIcs(ms) {
    function f(x) { return new Date(x).toISOString().replace(/[-:]/g, '').slice(0, 15) + 'Z'; }
    var L = ['BEGIN:VCALENDAR', 'VERSION:2.0', 'PRODID:-//TWSE Hours//TH', 'BEGIN:VEVENT', 'UID:twse-' + ms + '@twse-hours',
      'DTSTAMP:' + f(Date.now()), 'DTSTART:' + f(ms), 'DTEND:' + f(ms + 16200000),
      'SUMMARY:TWSE เปิดตลาดหุ้นไต้หวัน', 'DESCRIPTION:ซื้อขายต่อเนื่อง 09:00-13:25 ปิด 13:30 เวลาไทเป',
      'BEGIN:VALARM', 'TRIGGER:-PT15M', 'ACTION:DISPLAY', 'DESCRIPTION:ตลาดหุ้นไต้หวันเปิดใน 15 นาที', 'END:VALARM',
      'END:VEVENT', 'END:VCALENDAR'];
    return L.join('\r\n');
  }
  sel.addEventListener('change', function () {
    try { localStorage.setItem('twseTz', sel.value); } catch (e) {}
    lastRows = ''; tick();
  });
  $('twse-ics').addEventListener('click', function () {
    try {
      var blob = new Blob([makeIcs(nextOpen(Date.now()))], { type: 'text/calendar;charset=utf-8' });
      var a = document.createElement('a');
      a.href = URL.createObjectURL(blob); a.download = 'twse-open.ics';
      document.body.appendChild(a); a.click(); document.body.removeChild(a);
      setTimeout(function () { URL.revokeObjectURL(a.href); }, 1000);
    } catch (e) {}
  });
  $('twse-fs').addEventListener('click', function () {
    try {
      var el = $('twse-tool');
      if (document.fullscreenElement) { document.exitFullscreen(); } else if (el.requestFullscreen) { el.requestFullscreen(); }
    } catch (e) {}
  });
  if (typeof window !== 'undefined') { window.twseCalc = calc; }
  tick();
  setInterval(tick, 1000);
  document.addEventListener('visibilitychange', tick);
})();
</script>

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[
{"@type":"Question","name":"ตลาดหุ้นไต้หวันเปิดกี่โมง เทียบเวลาไทยได้เท่าไร","acceptedAnswer":{"@type":"Answer","text":"เปิดซื้อขาย 09:00 และปิด 13:30 เวลาไทเป วันจันทร์–ศุกร์ ตรงกับ 08:00–12:30 น. เวลาไทย เพราะไต้หวันเร็วกว่าไทย 1 ชั่วโมง"}},
{"@type":"Question","name":"ตลาดหุ้นไต้หวันปิด 13:25 หรือ 13:30","acceptedAnswer":{"@type":"Answer","text":"ตลาดปิดที่ 13:30 ส่วน 13:25 คือเวลาสิ้นสุดซื้อขายต่อเนื่อง จากนั้นเป็นช่วงประมูลปิด 5 นาทีเพื่อหาราคาปิด"}},
{"@type":"Question","name":"ตลาดหุ้นไต้หวันมีพักเที่ยงไหม","acceptedAnswer":{"@type":"Answer","text":"ไม่มี ซื้อขายต่อเนื่องตั้งแต่ 09:00 ถึง 13:25 โดยไม่หยุดพัก"}},
{"@type":"Question","name":"ไต้หวันใช้เวลาออมแสง (DST) หรือไม่","acceptedAnswer":{"@type":"Answer","text":"ไม่ใช้ เวลาซื้อขายตามเวลาไทเปจึงคงที่ตลอดปี"}},
{"@type":"Question","name":"วันไหนตลาดหุ้นไต้หวันปิด","acceptedAnswer":{"@type":"Answer","text":"ปิดวันเสาร์–อาทิตย์และวันหยุดตามปฏิทิน TWSE และอาจปิดกะทันหันเมื่อมีประกาศหยุดงานจากไต้ฝุ่น"}},
{"@type":"Question","name":"หลังปิดตลาดยังซื้อขายได้ไหม","acceptedAnswer":{"@type":"Answer","text":"ได้ในบางรูปแบบ ได้แก่ ซื้อขายเศษหุ้นหลังปิด 13:40–14:30 และซื้อขายราคาคงที่หลังปิด 14:00–14:30 โดยจับคู่ที่ 14:30"}}
]}
</script>