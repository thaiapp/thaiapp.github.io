---
title: เวลาเปิดปิด ตลาดหลักทรัพย์บูคาเรสต์ ออนไลน์ ฟรี
h1: เวลาเปิดปิด ตลาดหลักทรัพย์บูคาเรสต์
description: ดูเวลาเปิดปิดตลาดหลักทรัพย์บูคาเรสต์ตามเวลาไทยและเขตเวลาของคุณ เช็กสถานะเปิดหรือปิดตอนนี้ ช่วงซื้อขาย วันหยุด และวันเปลี่ยนเวลา ใช้งานฟรี ไม่ต้องติดตั้ง
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-09T08:00:00+07:00'
weight: 204
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิด ตลาดหลักทรัพย์บูคาเรสต์
- เวลาเปิดปิด ตลาดหลักทรัพย์บูคาเรสต์ ออนไลน์
- เวลาและนาฬิกา
- ตลาดหุ้นโรมาเนียเปิดกี่โมง
- ตลาดหลักทรัพย์บูคาเรสต์ ตามเวลาไทย
- วันหยุดตลาดหุ้นโรมาเนีย
- BVB เวลาเปิดปิด
- Bucharest Stock Exchange trading hours
---

ตรวจสอบว่าตลาดหลักทรัพย์บูคาเรสต์ (Bucharest Stock Exchange: BVB) หรือตลาดหุ้นโรมาเนีย เปิดหรือปิดอยู่ตอนนี้ พร้อมนับถอยหลังถึงช่วงเปลี่ยนสถานะถัดไป ตารางช่วงซื้อขายแปลงเป็นเวลาไทยหรือเขตเวลาที่คุณเลือกได้ทันที มีปฏิทิน 7 วัน วันหยุดตลาด และวันที่เวลาเปลี่ยนตามเวลาออมแสง ใช้งานได้ฟรีทั้งบนมือถือและคอมพิวเตอร์

<style>
.bvb-card,.bvb-ctl{--bvb-bd:rgba(127,127,127,.3);--bvb-bg:rgba(127,127,127,.08)}
.bvb-card{border:1px solid var(--bvb-bd);background:var(--bvb-bg);border-radius:14px;padding:16px;margin:16px 0}
.bvb-top{display:flex;flex-wrap:wrap;align-items:center;gap:10px}
.bvb-badge{display:inline-block;padding:6px 14px;border-radius:999px;font-weight:700;font-size:1.05em;background:#6b7280;color:#fff}
.bvb-badge.open{background:#15803d}
.bvb-badge.pre{background:#b45309}
.bvb-badge.last{background:#0369a1}
.bvb-badge.holiday{background:#b91c1c}
.bvb-phase{opacity:.85}
.bvb-count{margin:12px 0 2px;font-size:1.9em;font-weight:700;font-variant-numeric:tabular-nums}
.bvb-sub{opacity:.8;font-size:.95em;margin:2px 0}
.bvb-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:10px;margin-top:14px}
.bvb-box{border:1px solid var(--bvb-bd);border-radius:10px;padding:10px 12px}
.bvb-box small{display:block;opacity:.75}
.bvb-box b{font-size:1.3em;font-variant-numeric:tabular-nums}
.bvb-ctl{display:flex;flex-wrap:wrap;gap:12px;align-items:flex-end;margin:12px 0;color-scheme:light dark}
.bvb-ctl label{display:flex;flex-direction:column;gap:4px;font-size:.9em}
.bvb-ctl select,.bvb-ctl input,.bvb-ctl button{padding:8px 10px;border-radius:8px;border:1px solid var(--bvb-bd);font:inherit;background:Canvas;color:CanvasText}
.bvb-ctl button{cursor:pointer}
.bvb-scroll{overflow-x:auto;margin:8px 0}
.bvb-table{border-collapse:collapse;width:100%;min-width:420px}
.bvb-table th,.bvb-table td{border:1px solid var(--bvb-bd);padding:8px 10px;text-align:left}
.bvb-table th{background:var(--bvb-bg)}
.bvb-table tr.bvb-hl td{font-weight:700}
.bvb-table tr.bvb-off td{opacity:.65}
</style>
<div class="bvb-card" id="bvb-card">
<div class="bvb-top"><span class="bvb-badge" id="bvb-badge" aria-live="polite">กำลังโหลด...</span><span class="bvb-phase" id="bvb-phase"></span></div>
<div class="bvb-count" id="bvb-count">--:--:--</div>
<p class="bvb-sub" id="bvb-next"></p>
<div class="bvb-grid">
<div class="bvb-box"><small>เวลาบูคาเรสต์ (Europe/Bucharest)</small><b id="bvb-t-buc">--:--:--</b><small id="bvb-d-buc"></small></div>
<div class="bvb-box"><small id="bvb-n-you">เวลาของคุณ</small><b id="bvb-t-you">--:--:--</b><small id="bvb-d-you"></small></div>
<div class="bvb-box"><small>ส่วนต่างเวลา</small><b id="bvb-diff">-</b><small id="bvb-diff-note"></small></div>
</div>
<p class="bvb-sub" id="bvb-hol"></p>
</div>
<div class="bvb-ctl">
<label>เขตเวลาที่แสดง<select id="bvb-tz"></select></label>
<label>วันที่ (ตามวันที่บูคาเรสต์)<input type="date" id="bvb-date"></label>
<button type="button" id="bvb-today">วันนี้</button>
<button type="button" id="bvb-ics">ดาวน์โหลดปฏิทิน (.ics)</button>
</div>

## ตารางช่วงซื้อขายตามเขตเวลาที่คุณเลือก

<p class="bvb-sub" id="bvb-sess-note"></p>
<div id="bvb-sessions"></div>

## ปฏิทินตลาด 7 วัน

ดูว่าวันไหนตลาดเปิด วันไหนปิด และช่วงซื้อขายต่อเนื่องตรงกับกี่โมงในเขตเวลาของคุณ (เริ่มนับจากวันที่ที่เลือกด้านบน)

<div id="bvb-week"></div>

## เวลาเปิดปิดตลาดหลักทรัพย์บูคาเรสต์ตามเวลาไทย

ตลาดหลักทรัพย์บูคาเรสต์เปิดซื้อขายวันจันทร์ถึงวันศุกร์ ใช้เวลาท้องถิ่นของบูคาเรสต์ ซึ่งเป็น EET (UTC+2) ช่วงปลายเดือนตุลาคมถึงปลายเดือนมีนาคม และเป็น EEST (UTC+3) ช่วงปลายเดือนมีนาคมถึงปลายเดือนตุลาคม ประเทศไทยไม่มีเวลาออมแสง (UTC+7) ส่วนต่างเวลาจึงเปลี่ยนระหว่าง 5 ชั่วโมงและ 4 ชั่วโมง

| ช่วงซื้อขาย | เวลาบูคาเรสต์ | เวลาไทย (EET, UTC+2) | เวลาไทย (EEST, UTC+3) |
| --- | --- | --- | --- |
| ก่อนเปิดตลาด (Pre-open) | 09:45–10:00 | 14:45–15:00 | 13:45–14:00 |
| ซื้อขายต่อเนื่อง (Continuous Trading) | 10:00–17:45 | 15:00–22:45 | 14:00–21:45 |
| ช่วงประมูลปิด (Pre-close) | 17:45–17:50 | 22:45–22:50 | 21:45–21:50 |
| ซื้อขายที่ราคาปิด (Trading at last) | 17:50–18:00 | 22:50–23:00 | 21:50–22:00 |
| ปิดตลาด (Closed) | 18:00 | 23:00 | 22:00 |

หลักทรัพย์บางรายการที่มีสภาพคล่องต่ำใช้โมเดลการประมูล (Auction model) ซึ่งตารางเวลาต่างออกไป ตารางด้านบนเป็นเวลาของตลาดหลักแบบซื้อขายต่อเนื่อง

## เวลาเปลี่ยนเมื่อไร (เวลาออมแสง DST)

โรมาเนียใช้กฎเดียวกับสหภาพยุโรป เปลี่ยนเป็นเวลาออมแสงในวันอาทิตย์สุดท้ายของเดือนมีนาคม และกลับเป็นเวลามาตรฐานในวันอาทิตย์สุดท้ายของเดือนตุลาคม เวลาเปลี่ยนที่ 01:00 UTC ทำให้เวลาเปิดปิดตามเวลาไทยเลื่อนไป 1 ชั่วโมง

<p class="bvb-sub" id="bvb-dst"></p>

## วันหยุดตลาดหลักทรัพย์บูคาเรสต์

ตลาดปิดทุกวันเสาร์และวันอาทิตย์ รวมถึงวันหยุดตามตารางด้านล่าง วันหยุดที่ตรงกับเสาร์หรืออาทิตย์ไม่มีการหยุดชดเชยในตาราง และตลาดอาจประกาศเพิ่มวันปิดได้

### วันหยุดปี 2026 (พ.ศ. 2569)

| วันที่ | วันหยุด |
| --- | --- |
| พฤ. 1 ม.ค. 2026 | วันขึ้นปีใหม่ |
| ศ. 2 ม.ค. 2026 | วันหยุดต่อเนื่องปีใหม่ |
| อ. 6 ม.ค. 2026 | วันเอพิฟานี (Epiphany) |
| พ. 7 ม.ค. 2026 | วันนักบุญยอห์น |
| ศ. 10 เม.ย. 2026 | วันศุกร์ประเสริฐ (ออร์โธดอกซ์) |
| จ. 13 เม.ย. 2026 | วันจันทร์หลังอีสเตอร์ |
| ศ. 1 พ.ค. 2026 | วันแรงงาน |
| จ. 1 มิ.ย. 2026 | วันเด็ก / วันจันทร์เพนเทคอสต์ |
| จ. 30 พ.ย. 2026 | วันนักบุญแอนดรูว์ |
| อ. 1 ธ.ค. 2026 | วันชาติโรมาเนีย |
| ศ. 25 ธ.ค. 2026 | วันคริสต์มาส |

### วันหยุดปี 2027 (พ.ศ. 2570) ฉบับคาดการณ์

| วันที่ | วันหยุด |
| --- | --- |
| ศ. 1 ม.ค. 2027 | วันขึ้นปีใหม่ |
| พ. 6 ม.ค. 2027 | วันเอพิฟานี (Epiphany) |
| พฤ. 7 ม.ค. 2027 | วันนักบุญยอห์น |
| ศ. 30 เม.ย. 2027 | วันศุกร์ประเสริฐ (ออร์โธดอกซ์) |
| จ. 3 พ.ค. 2027 | วันจันทร์หลังอีสเตอร์ |
| อ. 1 มิ.ย. 2027 | วันเด็ก |
| จ. 21 มิ.ย. 2027 | วันจันทร์เพนเทคอสต์ |
| อ. 30 พ.ย. 2027 | วันนักบุญแอนดรูว์ |
| พ. 1 ธ.ค. 2027 | วันชาติโรมาเนีย |

รายการปี 2027 จัดทำจากปฏิทินวันหยุดราชการของโรมาเนียและวันอีสเตอร์ออร์โธดอกซ์ ควรตรวจสอบกับประกาศอย่างเป็นทางการของ BVB ก่อนตัดสินใจ

## วิธีใช้งานเครื่องมือนี้

1. **ดูสถานะปัจจุบัน** ป้ายด้านบนแสดงว่าตลาดเปิดซื้อขาย อยู่ในช่วงประมูล หรือปิดอยู่ พร้อมตัวนับถอยหลังถึงการเปลี่ยนสถานะครั้งถัดไป
2. **เลือกเขตเวลา** ในช่อง "เขตเวลาที่แสดง" ค่าเริ่มต้นคือเขตเวลาของอุปกรณ์คุณ เปลี่ยนเป็นกรุงเทพฯ หรือเมืองอื่นได้
3. **เลือกวันที่** ใช้ช่อง "วันที่" เพื่อดูตารางของวันนั้นและปฏิทิน 7 วัน กดปุ่ม "วันนี้" เพื่อกลับมาที่วันปัจจุบัน
4. **อ่านตารางช่วงซื้อขาย** ตารางแสดงเวลาบูคาเรสต์เทียบกับเวลาในเขตเวลาที่คุณเลือก หากข้ามวันจะมีข้อความ (+1 วัน) หรือ (-1 วัน) กำกับ
5. **เช็กวันหยุดและเวลาเปลี่ยน** ดูแถบวันหยุดตลาดถัดไปในกล่องสถานะ และหัวข้อเวลาออมแสงเพื่อรู้ว่าส่วนต่างเวลาเปลี่ยนเมื่อไร
6. **บันทึกลงปฏิทิน** กด "ดาวน์โหลดปฏิทิน (.ics)" เพื่อนำช่วงเปิดปิดตลาดของวันซื้อขายถัดไปไปใส่ใน Google Calendar, Apple Calendar หรือ Outlook

## ศัพท์ที่ควรรู้

- **BVB** ย่อจาก Bursa de Valori București ชื่อภาษาโรมาเนียของตลาดหลักทรัพย์บูคาเรสต์
- **XBSE** รหัส MIC สากลของตลาดหลักทรัพย์บูคาเรสต์ ใช้ระบุตลาดในระบบโบรกเกอร์และข้อมูลการเงิน
- **BET** ดัชนีหลักของ BVB คำนวณจากหุ้นขนาดใหญ่ที่ซื้อขายคล่องตัวที่สุด
- **RON** สกุลเงินเลอีโรมาเนีย ซึ่งใช้ซื้อขายในตลาดนี้
- **Pre-open (ก่อนเปิดตลาด)** ช่วงรับคำสั่งซื้อขายก่อนเปิดตลาด ยังไม่จับคู่ซื้อขายจนกว่าจะถึงเวลาเปิด
- **Opening (ราคาเปิด)** จุดที่ระบบจับคู่คำสั่งสะสมเพื่อกำหนดราคาเปิด
- **Continuous Trading (ซื้อขายต่อเนื่อง)** ช่วงที่คำสั่งซื้อและขายจับคู่กันทันทีตลอดเวลาที่ตลาดเปิด
- **Pre-close (ช่วงประมูลปิด)** ช่วงสั้นๆ ท้ายวันที่รับคำสั่งเพื่อกำหนดราคาปิด
- **Closing (ราคาปิด)** จุดที่ระบบกำหนดราคาปิดของวัน
- **Trading at last (ซื้อขายที่ราคาปิด)** ช่วงหลังกำหนดราคาปิดที่ซื้อขายได้เฉพาะที่ราคาปิด
- **Auction model (โมเดลประมูล)** วิธีซื้อขายที่รวมคำสั่งไว้จับคู่ ณ เวลาที่กำหนด ใช้กับหลักทรัพย์สภาพคล่องต่ำบางตัว
- **Volatility interruption (พักเพื่อประมูลเมื่อราคาผันผวน)** กลไกที่ตลาดหยุดซื้อขายต่อเนื่องชั่วคราวและเปิดช่วงประมูลสั้นๆ เมื่อราคาเคลื่อนไหวเกินเกณฑ์
- **EET / EEST** เวลายุโรปตะวันออก UTC+2 และเวลาออมแสง UTC+3 ซึ่งบูคาเรสต์ใช้
- **DST (เวลาออมแสง)** การปรับนาฬิกาไปข้างหน้า 1 ชั่วโมงช่วงฤดูร้อน ไทยไม่ใช้ แต่โรมาเนียใช้
- **UTC offset** ส่วนต่างของเวลาท้องถิ่นเทียบกับเวลามาตรฐานสากล เช่น ไทยคือ UTC+7

## คำถามที่พบบ่อย

### ตลาดหลักทรัพย์บูคาเรสต์เปิดกี่โมงตามเวลาไทย

ช่วงซื้อขายต่อเนื่องคือ 10:00–17:45 น. เวลาบูคาเรสต์ ตรงกับ 15:00–22:45 น. เวลาไทยในช่วงเวลามาตรฐาน (EET) และ 14:00–21:45 น. เวลาไทยในช่วงเวลาออมแสง (EEST)

### ตลาดหุ้นโรมาเนียหยุดวันไหนบ้าง

ตลาดปิดทุกวันเสาร์และวันอาทิตย์ รวมถึงวันหยุด เช่น วันปีใหม่ วันศุกร์ประเสริฐ วันแรงงาน วันชาติ 1 ธันวาคม และวันคริสต์มาส ดูรายการเต็มในตารางวันหยุดด้านบน

### เวลาของตลาดบูคาเรสต์เปลี่ยนเมื่อไร

เปลี่ยนเป็นเวลาออมแสงในวันอาทิตย์สุดท้ายของเดือนมีนาคม และกลับเป็นเวลามาตรฐานในวันอาทิตย์สุดท้ายของเดือนตุลาคม ปี 2027 ตรงกับวันที่ 28 มีนาคม และ 31 ตุลาคม

### ตลาดหลักทรัพย์บูคาเรสต์มีพักกลางวันไหม

ตลาดหลักแบบซื้อขายต่อเนื่องไม่มีพักกลางวัน ซื้อขายต่อเนื่องตั้งแต่ 10:00 ถึง 17:45 เวลาบูคาเรสต์ แต่หลักทรัพย์บางรายการที่ใช้โมเดลประมูลมีตารางต่างออกไป

### ซื้อขายในตลาดหลักทรัพย์บูคาเรสต์ใช้สกุลเงินอะไร

ใช้สกุลเงินเลอีโรมาเนีย (RON)

### ข้อมูลในหน้านี้ตรงกับประกาศของตลาดเสมอหรือไม่

ข้อมูลจัดทำเพื่อการอ้างอิงทั่วไป ตลาดอาจประกาศเปลี่ยนตารางหรือเพิ่มวันปิดพิเศษได้ ควรยืนยันกับ[ตารางเวลาซื้อขายของ BVB](https://m.bvb.ro/tradingandstatistics/tradingsessionschedule)และโบรกเกอร์ของคุณก่อนส่งคำสั่ง เครื่องมือนี้ไม่ใช่คำแนะนำการลงทุน

อัปเดตข้อมูลล่าสุด: 9 ธันวาคม 2026 (พ.ศ. 2569)

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[
{"@type":"Question","name":"ตลาดหลักทรัพย์บูคาเรสต์เปิดกี่โมงตามเวลาไทย","acceptedAnswer":{"@type":"Answer","text":"ช่วงซื้อขายต่อเนื่องคือ 10:00–17:45 น. เวลาบูคาเรสต์ ตรงกับ 15:00–22:45 น. เวลาไทยในช่วงเวลามาตรฐาน (EET) และ 14:00–21:45 น. เวลาไทยในช่วงเวลาออมแสง (EEST)"}},
{"@type":"Question","name":"ตลาดหุ้นโรมาเนียหยุดวันไหนบ้าง","acceptedAnswer":{"@type":"Answer","text":"ตลาดปิดทุกวันเสาร์และวันอาทิตย์ รวมถึงวันหยุด เช่น วันปีใหม่ วันศุกร์ประเสริฐ วันแรงงาน วันชาติ 1 ธันวาคม และวันคริสต์มาส"}},
{"@type":"Question","name":"เวลาของตลาดบูคาเรสต์เปลี่ยนเมื่อไร","acceptedAnswer":{"@type":"Answer","text":"เปลี่ยนเป็นเวลาออมแสงในวันอาทิตย์สุดท้ายของเดือนมีนาคม และกลับเป็นเวลามาตรฐานในวันอาทิตย์สุดท้ายของเดือนตุลาคม ปี 2027 ตรงกับวันที่ 28 มีนาคม และ 31 ตุลาคม"}},
{"@type":"Question","name":"ตลาดหลักทรัพย์บูคาเรสต์มีพักกลางวันไหม","acceptedAnswer":{"@type":"Answer","text":"ตลาดหลักแบบซื้อขายต่อเนื่องไม่มีพักกลางวัน ซื้อขายต่อเนื่องตั้งแต่ 10:00 ถึง 17:45 เวลาบูคาเรสต์ แต่หลักทรัพย์บางรายการที่ใช้โมเดลประมูลมีตารางต่างออกไป"}},
{"@type":"Question","name":"ซื้อขายในตลาดหลักทรัพย์บูคาเรสต์ใช้สกุลเงินอะไร","acceptedAnswer":{"@type":"Answer","text":"ใช้สกุลเงินเลอีโรมาเนีย (RON)"}}
]}
</script>
<script>
(function () {
  'use strict';
  var $ = function (id) { return document.getElementById(id); };
  if (!$('bvb-count')) { return; }
  try {
    var BUC = 'Europe/Bucharest';
    var PHASES = [
      { k: 'pre', c: 'pre', s: 585, e: 600, b: 'ช่วงก่อนเปิดตลาด', t: 'ก่อนเปิดตลาด (Pre-open)', n: 'เปิดซื้อขายต่อเนื่อง' },
      { k: 'open', c: 'open', s: 600, e: 1065, b: 'ตลาดเปิดอยู่', t: 'ซื้อขายต่อเนื่อง (Continuous Trading)', n: 'เข้าช่วงประมูลปิด' },
      { k: 'preclose', c: 'pre', s: 1065, e: 1070, b: 'ช่วงประมูลปิด', t: 'ช่วงประมูลปิด (Pre-close)', n: 'กำหนดราคาปิด' },
      { k: 'last', c: 'last', s: 1070, e: 1080, b: 'ซื้อขายที่ราคาปิด', t: 'ซื้อขายที่ราคาปิด (Trading at last)', n: 'ปิดตลาด' }
    ];
    var ROWS = [
      ['ก่อนเปิดตลาด (Pre-open)', 585, 600, false],
      ['กำหนดราคาเปิด (Opening)', 600, null, false],
      ['ซื้อขายต่อเนื่อง (Continuous Trading)', 600, 1065, true],
      ['ช่วงประมูลปิด (Pre-close)', 1065, 1070, false],
      ['กำหนดราคาปิด (Closing)', 1070, null, false],
      ['ซื้อขายที่ราคาปิด (Trading at last)', 1070, 1080, false],
      ['ปิดตลาด (Closed)', 1080, null, false]
    ];
    var HOL = [
      ['2026-01-01', 'วันขึ้นปีใหม่', 0], ['2026-01-02', 'วันหยุดต่อเนื่องปีใหม่', 0],
      ['2026-01-06', 'วันเอพิฟานี', 0], ['2026-01-07', 'วันนักบุญยอห์น', 0],
      ['2026-04-10', 'วันศุกร์ประเสริฐ (ออร์โธดอกซ์)', 0], ['2026-04-13', 'วันจันทร์หลังอีสเตอร์', 0],
      ['2026-05-01', 'วันแรงงาน', 0], ['2026-06-01', 'วันเด็ก / เพนเทคอสต์', 0],
      ['2026-11-30', 'วันนักบุญแอนดรูว์', 0], ['2026-12-01', 'วันชาติโรมาเนีย', 0],
      ['2026-12-25', 'วันคริสต์มาส', 0],
      ['2027-01-01', 'วันขึ้นปีใหม่', 1], ['2027-01-06', 'วันเอพิฟานี', 1],
      ['2027-01-07', 'วันนักบุญยอห์น', 1], ['2027-04-30', 'วันศุกร์ประเสริฐ (ออร์โธดอกซ์)', 1],
      ['2027-05-03', 'วันจันทร์หลังอีสเตอร์', 1], ['2027-06-01', 'วันเด็ก', 1],
      ['2027-06-21', 'วันจันทร์เพนเทคอสต์', 1], ['2027-11-30', 'วันนักบุญแอนดรูว์', 1],
      ['2027-12-01', 'วันชาติโรมาเนีย', 1]
    ];
    var HMAP = {};
    HOL.forEach(function (h) { HMAP[h[0]] = { name: h[1], est: h[2] }; });

    function pad(n) { return (n > 9 ? '' : '0') + n; }
    var cache = {};
    function parts(ms, tz) {
      var f = cache[tz];
      if (!f) {
        f = new Intl.DateTimeFormat('en-GB', { timeZone: tz, year: 'numeric', month: '2-digit', day: '2-digit', hour: '2-digit', minute: '2-digit', second: '2-digit', hourCycle: 'h23' });
        cache[tz] = f;
      }
      var o = {}, p = f.formatToParts(new Date(ms)), i;
      for (i = 0; p.length > i; i++) {
        if (p[i].type !== 'literal') { o[p[i].type] = parseInt(p[i].value, 10); }
      }
      if (o.hour === 24) { o.hour = 0; }
      return o;
    }
    function offset(ms, tz) {
      var o = parts(ms, tz);
      var asUtc = Date.UTC(o.year, o.month - 1, o.day, o.hour, o.minute, o.second);
      return Math.round((asUtc - (ms - (ms % 1000))) / 60000);
    }
    function ymdParts(s) {
      var a = s.split('-');
      return [parseInt(a[0], 10), parseInt(a[1], 10), parseInt(a[2], 10)];
    }
    function fmtYmd(y, m, d) { return y + '-' + pad(m) + '-' + pad(d); }
    function addDays(ymd, n) {
      var a = ymdParts(ymd);
      var d = new Date(Date.UTC(a[0], a[1] - 1, a[2] + n));
      return fmtYmd(d.getUTCFullYear(), d.getUTCMonth() + 1, d.getUTCDate());
    }
    function dow(ymd) {
      var a = ymdParts(ymd);
      return new Date(Date.UTC(a[0], a[1] - 1, a[2])).getUTCDay();
    }
    function wallToUtc(ymd, mins, tz) {
      var a = ymdParts(ymd);
      var guess = Date.UTC(a[0], a[1] - 1, a[2], 0, 0, 0) + mins * 60000;
      var off = offset(guess, tz);
      var t = guess - off * 60000;
      var off2 = offset(t, tz);
      if (off2 !== off) { t = guess - off2 * 60000; }
      return t;
    }
    function isTrading(ymd) {
      var w = dow(ymd);
      return w > 0 && 6 > w && !HMAP[ymd];
    }
    function nextTrading(ymd) {
      var d = ymd, i;
      for (i = 0; 20 > i; i++) {
        d = addDays(d, 1);
        if (isTrading(d)) { return d; }
      }
      return d;
    }
    function thDate(ymd, withDow) {
      var a = ymdParts(ymd);
      var d = new Date(Date.UTC(a[0], a[1] - 1, a[2]));
      try {
        var opt = { timeZone: 'UTC', day: 'numeric', month: 'short', year: 'numeric' };
        if (withDow) { opt.weekday = 'short'; }
        return new Intl.DateTimeFormat('th-TH', opt).format(d);
      } catch (e) { return ymd; }
    }
    function hm(ms, tz) {
      var o = parts(ms, tz);
      return pad(o.hour) + ':' + pad(o.minute);
    }
    function hms(ms, tz) {
      var o = parts(ms, tz);
      return pad(o.hour) + ':' + pad(o.minute) + ':' + pad(o.second);
    }
    function ymdIn(ms, tz) {
      var o = parts(ms, tz);
      return fmtYmd(o.year, o.month, o.day);
    }
    function hmShift(ms, tz, base) {
      var y = ymdIn(ms, tz);
      var s = hm(ms, tz);
      if (y === base) { return s; }
      return s + (y > base ? ' (+1 วัน)' : ' (-1 วัน)');
    }
    function offLabel(ms, tz) {
      var m = offset(ms, tz);
      var sign = m >= 0 ? '+' : '-';
      var a = Math.abs(m);
      var h = Math.floor(a / 60), r = a % 60;
      return 'UTC' + sign + h + (r ? ':' + pad(r) : '');
    }
    function diffText(minutes) {
      if (minutes === 0) { return 'เท่ากับบูคาเรสต์'; }
      var h = Math.abs(minutes) / 60;
      var t = (h % 1 === 0) ? String(h) : h.toFixed(1);
      return (minutes > 0 ? 'เร็วกว่า ' : 'ช้ากว่า ') + t + ' ชม.';
    }
    function fmtCount(ms) {
      var s = Math.max(0, Math.floor(ms / 1000));
      var d = Math.floor(s / 86400); s -= d * 86400;
      var h = Math.floor(s / 3600); s -= h * 3600;
      var m = Math.floor(s / 60); s -= m * 60;
      return (d > 0 ? d + ' วัน ' : '') + pad(h) + ':' + pad(m) + ':' + pad(s);
    }
    function el(tag, cls, text) {
      var e = document.createElement(tag);
      if (cls) { e.className = cls; }
      if (text !== undefined && text !== null) { e.textContent = text; }
      return e;
    }
    function clear(n) { while (n.firstChild) { n.removeChild(n.firstChild); } }
    function makeTable(heads, rows) {
      var t = el('table', 'bvb-table');
      var thead = el('thead'), htr = el('tr');
      heads.forEach(function (h) { htr.appendChild(el('th', null, h)); });
      thead.appendChild(htr);
      t.appendChild(thead);
      var tb = el('tbody');
      rows.forEach(function (r) {
        var tr = el('tr', r.cls);
        r.cells.forEach(function (c) { tr.appendChild(el('td', null, c)); });
        tb.appendChild(tr);
      });
      t.appendChild(tb);
      var w = el('div', 'bvb-scroll');
      w.appendChild(t);
      return w;
    }

    function getState(ms) {
      var o = parts(ms, BUC);
      var ymd = fmtYmd(o.year, o.month, o.day);
      var mins = o.hour * 60 + o.minute + o.second / 60;
      var w = dow(ymd);
      var hol = HMAP[ymd];
      var trading = isTrading(ymd);
      var r = { ymd: ymd }, i, p, nd;
      if (trading) {
        if (585 > mins) {
          r.key = 'closed'; r.label = 'ปิดตลาด';
          r.phase = 'รอเปิดช่วงก่อนเปิดตลาด 09:45 (เวลาบูคาเรสต์)';
          r.at = wallToUtc(ymd, 585, BUC);
          r.next = 'เริ่มช่วงก่อนเปิดตลาด';
          return r;
        }
        for (i = 0; PHASES.length > i; i++) {
          p = PHASES[i];
          if (mins >= p.s && p.e > mins) {
            r.key = p.c; r.label = p.b; r.phase = p.t;
            r.at = wallToUtc(ymd, p.e, BUC);
            r.next = p.n;
            return r;
          }
        }
      }
      nd = nextTrading(ymd);
      if (trading) {
        r.key = 'closed'; r.label = 'ปิดตลาด'; r.phase = 'ปิดแล้วสำหรับวันนี้';
      } else if (hol) {
        r.key = 'holiday'; r.label = 'ปิดตลาด · วันหยุด'; r.phase = hol.name;
      } else {
        r.key = 'closed'; r.label = 'ปิดตลาด · สุดสัปดาห์'; r.phase = 'ตลาดไม่เปิดวันเสาร์และวันอาทิตย์';
      }
      r.at = wallToUtc(nd, 585, BUC);
      r.next = 'เริ่มช่วงก่อนเปิดตลาด (' + thDate(nd, true) + ')';
      return r;
    }

    var userTz = 'Asia/Bangkok';
    try {
      var guess = Intl.DateTimeFormat().resolvedOptions().timeZone;
      if (guess) { parts(Date.now(), guess); userTz = guess; }
    } catch (e0) { userTz = 'Asia/Bangkok'; }
    var selTz = userTz;
    var tzEl = $('bvb-tz'), dateEl = $('bvb-date');
    var TZS = [
      ['Asia/Bangkok', 'ไทย (กรุงเทพฯ)'], ['Asia/Jakarta', 'อินโดนีเซีย (จาการ์ตา)'],
      ['Asia/Singapore', 'สิงคโปร์'], ['Asia/Hong_Kong', 'ฮ่องกง'], ['Asia/Tokyo', 'ญี่ปุ่น (โตเกียว)'],
      ['Asia/Dubai', 'ดูไบ'], ['Europe/London', 'ลอนดอน'], ['Europe/Berlin', 'เยอรมนี (เบอร์ลิน)'],
      ['America/New_York', 'นิวยอร์ก'], ['UTC', 'UTC']
    ];
    function addOpt(v, label) {
      var o = el('option', null, label);
      o.value = v;
      tzEl.appendChild(o);
    }
    addOpt(userTz, 'เขตเวลาของคุณ (' + userTz + ')');
    TZS.forEach(function (z) { if (z[0] !== userTz) { addOpt(z[0], z[1] + ' · ' + z[0]); } });
    tzEl.value = userTz;

    function todayBuc() { return ymdIn(Date.now(), BUC); }
    dateEl.value = todayBuc();
    function selDate() { return dateEl.value || todayBuc(); }

    function renderSessions() {
      var ymd = selDate();
      var hol = HMAP[ymd];
      var note = $('bvb-sess-note');
      var msg = thDate(ymd, true) + ' (วันที่ตามบูคาเรสต์) · ';
      if (isTrading(ymd)) { msg += 'เป็นวันซื้อขาย'; }
      else if (hol) { msg += 'ตลาดปิด: ' + hol.name + ' (ตารางด้านล่างคือเวลาซื้อขายปกติ ใช้อ้างอิงเท่านั้น)'; }
      else { msg += 'ตลาดปิด: วันหยุดสุดสัปดาห์ (ตารางด้านล่างคือเวลาซื้อขายปกติ ใช้อ้างอิงเท่านั้น)'; }
      note.textContent = msg;
      var rows = ROWS.map(function (r) {
        var s = wallToUtc(ymd, r[1], BUC);
        var buc = pad(Math.floor(r[1] / 60)) + ':' + pad(r[1] % 60);
        var you = hmShift(s, selTz, ymd);
        if (r[2] !== null) {
          var e = wallToUtc(ymd, r[2], BUC);
          buc += '–' + pad(Math.floor(r[2] / 60)) + ':' + pad(r[2] % 60);
          you += '–' + hmShift(e, selTz, ymd);
        }
        return { cls: r[3] ? 'bvb-hl' : '', cells: [r[0], buc, you] };
      });
      var box = $('bvb-sessions');
      clear(box);
      box.appendChild(makeTable(['ช่วงซื้อขาย', 'เวลาบูคาเรสต์', 'เวลา ' + selTz], rows));
    }

    function renderWeek() {
      var start = selDate();
      var rows = [], i, d, h, st, cont;
      for (i = 0; 7 > i; i++) {
        d = addDays(start, i);
        h = HMAP[d];
        if (isTrading(d)) {
          st = 'เปิดซื้อขาย';
          cont = hmShift(wallToUtc(d, 600, BUC), selTz, d) + '–' + hmShift(wallToUtc(d, 1065, BUC), selTz, d);
        } else {
          st = h ? 'ปิด: ' + h.name : 'ปิด: สุดสัปดาห์';
          cont = '-';
        }
        rows.push({ cls: isTrading(d) ? '' : 'bvb-off', cells: [thDate(d, true), st, cont] });
      }
      var box = $('bvb-week');
      clear(box);
      box.appendChild(makeTable(['วันที่ (บูคาเรสต์)', 'สถานะ', 'ซื้อขายต่อเนื่อง · เวลา ' + selTz], rows));
    }

    function lastSunday(year, month) {
      var d = new Date(Date.UTC(year, month, 0));
      return d.getUTCDate() - d.getUTCDay();
    }
    function renderDst() {
      var now = Date.now(), y = new Date(now).getUTCFullYear(), best = null, yy, c, i;
      for (yy = y; y + 2 > yy; yy++) {
        c = [
          { ms: Date.UTC(yy, 2, lastSunday(yy, 3), 1, 0), spring: true },
          { ms: Date.UTC(yy, 9, lastSunday(yy, 10), 1, 0), spring: false }
        ];
        for (i = 0; c.length > i; i++) {
          if (c[i].ms > now && (best === null || best.ms > c[i].ms)) { best = c[i]; }
        }
      }
      var node = $('bvb-dst');
      if (!best) { node.textContent = ''; return; }
      var u = new Date(best.ms);
      var ymd = fmtYmd(u.getUTCFullYear(), u.getUTCMonth() + 1, u.getUTCDate());
      var bucOff = best.spring ? 3 : 2;
      node.textContent = 'การเปลี่ยนเวลาครั้งถัดไป: วันอาทิตย์ที่ ' + thDate(ymd, false) + ' (' + (best.spring ? 'เริ่มเวลาออมแสง EEST, UTC+3' : 'กลับเป็นเวลามาตรฐาน EET, UTC+2') + ') หลังจากนั้นบูคาเรสต์ช้ากว่าเวลาไทย ' + (7 - bucOff) + ' ชั่วโมง';
    }

    var lastBadge = '';
    function tick() {
      var now = Date.now();
      var st = getState(now);
      var badge = $('bvb-badge');
      if (lastBadge !== st.label) {
        badge.textContent = st.label;
        badge.className = 'bvb-badge ' + st.key;
        lastBadge = st.label;
      }
      $('bvb-phase').textContent = st.phase;
      $('bvb-count').textContent = fmtCount(st.at - now);
      $('bvb-next').textContent = 'ถัดไป: ' + st.next + ' เวลา ' + hmShift(st.at, selTz, ymdIn(st.at, selTz)) + ' (' + selTz + ')';
      $('bvb-t-buc').textContent = hms(now, BUC);
      $('bvb-d-buc').textContent = thDate(st.ymd, true) + ' · ' + offLabel(now, BUC);
      $('bvb-n-you').textContent = 'เวลา ' + selTz;
      $('bvb-t-you').textContent = hms(now, selTz);
      $('bvb-d-you').textContent = thDate(ymdIn(now, selTz), true) + ' · ' + offLabel(now, selTz);
      var dm = offset(now, selTz) - offset(now, BUC);
      $('bvb-diff').textContent = diffText(dm);
      $('bvb-diff-note').textContent = 'เทียบกับบูคาเรสต์ในตอนนี้';
      var i, nh = null;
      for (i = 0; HOL.length > i; i++) {
        if (HOL[i][0] > st.ymd) { nh = HOL[i]; break; }
      }
      $('bvb-hol').textContent = nh ? 'วันหยุดตลาดถัดไป: ' + thDate(nh[0], true) + ' · ' + nh[1] + (nh[2] ? ' (คาดการณ์ ควรตรวจสอบกับ BVB)' : '') : '';
    }

    function icsStamp(ms) {
      return new Date(ms).toISOString().replace(/[-:]/g, '').replace(/\.\d+Z$/, 'Z');
    }
    function downloadIcs() {
      var lines = ['BEGIN:VCALENDAR', 'VERSION:2.0', 'PRODID:-//BVB trading hours//TH', 'CALSCALE:GREGORIAN'];
      var d = todayBuc(), count = 0, guard = 0, stamp = icsStamp(Date.now());
      while (14 > count && 60 > guard) {
        if (isTrading(d)) {
          lines.push('BEGIN:VEVENT');
          lines.push('UID:bvb-' + d.replace(/-/g, '') + '@bvb-trading-hours');
          lines.push('DTSTAMP:' + stamp);
          lines.push('DTSTART:' + icsStamp(wallToUtc(d, 585, BUC)));
          lines.push('DTEND:' + icsStamp(wallToUtc(d, 1080, BUC)));
          lines.push('SUMMARY:ตลาดหลักทรัพย์บูคาเรสต์ (BVB) เปิดซื้อขาย');
          lines.push('DESCRIPTION:ก่อนเปิด 09:45 · ซื้อขายต่อเนื่อง 10:00-17:45 · ปิด 18:00 (เวลาบูคาเรสต์) ตรวจสอบกับ bvb.ro');
          lines.push('END:VEVENT');
          count++;
        }
        d = addDays(d, 1);
        guard++;
      }
      lines.push('END:VCALENDAR');
      var blob = new Blob([lines.join('\r\n')], { type: 'text/calendar;charset=utf-8' });
      var url = URL.createObjectURL(blob);
      var a = document.createElement('a');
      a.href = url; a.download = 'bvb-trading-hours.ics';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      setTimeout(function () { URL.revokeObjectURL(url); }, 1000);
    }

    function renderAll() { renderSessions(); renderWeek(); tick(); }
    tzEl.addEventListener('change', function () { selTz = tzEl.value; renderAll(); });
    dateEl.addEventListener('change', function () { renderSessions(); renderWeek(); });
    $('bvb-today').addEventListener('click', function () { dateEl.value = todayBuc(); renderSessions(); renderWeek(); });
    $('bvb-ics').addEventListener('click', downloadIcs);
    renderDst();
    renderAll();
    setInterval(tick, 1000);
  } catch (err) {
    var b = document.getElementById('bvb-badge');
    if (b) { b.textContent = 'เบราว์เซอร์ไม่รองรับเครื่องมือนี้'; }
  }
})();
</script>