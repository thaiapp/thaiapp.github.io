---
title: เวลาเปิดปิดตลาดหุ้นฮ่องกง ออนไลน์ ฟรี
h1: เวลาเปิดปิดตลาดหุ้นฮ่องกง
description: ดูเวลาเปิดปิดตลาดหุ้นฮ่องกง (HKEX) แบบเรียลไทม์ พร้อมนับถอยหลัง แปลงเป็นเวลาไทยทันที วันหยุดปี 2026-2027 และวันซื้อขายครึ่งวัน ใช้ฟรี ไม่ต้องสมัครสมาชิก
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-01T09:00:00+07:00'
weight: 186
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิดตลาดหุ้นฮ่องกง
- เวลาเปิดปิดตลาดหุ้นฮ่องกง ออนไลน์
- ตลาดหุ้นฮ่องกงเปิดกี่โมง
- เวลาตลาดหุ้นฮ่องกงเป็นเวลาไทย
- วันหยุดตลาดหุ้นฮ่องกง 2027
- HKEX trading hours
- เวลาและนาฬิกา
---

ตรวจสอบว่าตลาดหลักทรัพย์ฮ่องกง (HKEX) **ตอนนี้เปิด ปิด หรือพักเที่ยง** พร้อมนับถอยหลังถึงช่วงถัดไป แปลงเวลาเป็นเวลาไทย/WIB และเวลาในเครื่องของคุณอัตโนมัติ รวมถึงดูวันหยุดและวันซื้อขายครึ่งวันของปี 2026–2027 ได้ในหน้าเดียว

<style>
#hkex-tool{border:1px solid rgba(128,128,128,.35);border-radius:12px;padding:16px;margin:16px 0}
#hkex-tool .hkex-status{font-size:1.4rem;font-weight:700;padding:12px 14px;border-radius:10px;margin-bottom:8px;background:rgba(128,128,128,.15)}
#hkex-tool .hkex-open{background:rgba(34,197,94,.18)}
#hkex-tool .hkex-auction{background:rgba(59,130,246,.18)}
#hkex-tool .hkex-lunch{background:rgba(245,158,11,.2)}
#hkex-tool .hkex-closed{background:rgba(239,68,68,.16)}
#hkex-tool .hkex-next,#hkex-tool .hkex-nexthol{margin:6px 0;font-size:.95rem}
#hkex-tool .hkex-clocks{display:flex;flex-wrap:wrap;gap:12px;margin:12px 0}
#hkex-tool .hkex-clocks div{flex:1 1 180px;border:1px solid rgba(128,128,128,.3);border-radius:10px;padding:10px}
#hkex-tool .hkex-lbl{display:block;font-size:.8rem;opacity:.75}
#hkex-tool .hkex-clocks strong{display:block;font-size:1.3rem;font-variant-numeric:tabular-nums}
#hkex-tool .hkex-clocks small{opacity:.75}
#hkex-tool button{cursor:pointer;border:1px solid rgba(128,128,128,.5);border-radius:8px;padding:8px 14px;background:transparent;color:inherit;font:inherit}
.hkex-wrap{overflow-x:auto;margin:12px 0}
.hkex-table{border-collapse:collapse;width:100%;min-width:480px}
.hkex-table th,.hkex-table td{border:1px solid rgba(128,128,128,.35);padding:8px 10px;text-align:left}
.hkex-table th{background:rgba(128,128,128,.12)}
.hkex-note{font-size:.85rem;opacity:.8;margin:6px 0}
</style>

<div id="hkex-tool">
<div class="hkex-status" id="hkex-status" role="status" aria-live="polite">กำลังโหลดสถานะตลาด...</div>
<div class="hkex-next" id="hkex-next"></div>
<div class="hkex-nexthol" id="hkex-nexthol"></div>
<div class="hkex-clocks">
<div><span class="hkex-lbl">เวลาฮ่องกง (HKT, UTC+8)</span><strong id="hkex-hk">--:--:--</strong><small id="hkex-hkdate"></small></div>
<div><span class="hkex-lbl">เวลาไทย / WIB (UTC+7)</span><strong id="hkex-th">--:--:--</strong></div>
<div><span class="hkex-lbl">เวลาของคุณ <span id="hkex-tzname"></span></span><strong id="hkex-local">--:--:--</strong></div>
</div>
<button type="button" id="hkex-ics">ดาวน์โหลดปฏิทินวันหยุด (.ics)</button>
<noscript>กรุณาเปิดใช้งาน JavaScript เพื่อดูสถานะตลาดแบบเรียลไทม์ ตารางเวลาและวันหยุดด้านล่างยังอ่านได้ตามปกติ</noscript>
</div>

## ตารางเวลาซื้อขาย HKEX (วันปกติ)

<div class="hkex-wrap">
<table class="hkex-table">
<thead><tr><th>ช่วงเวลา</th><th>ฮ่องกง (HKT)</th><th>ไทย / WIB</th><th>เวลาของคุณ</th></tr></thead>
<tbody>
<tr><td>ก่อนเปิดตลาด (Pre-opening)</td><td>09:00–09:30</td><td>08:00–08:30</td><td data-s="540" data-e="570">-</td></tr>
<tr><td>ภาคเช้า</td><td>09:30–12:00</td><td>08:30–11:00</td><td data-s="570" data-e="720">-</td></tr>
<tr><td>พักเที่ยง</td><td>12:00–13:00</td><td>11:00–12:00</td><td data-s="720" data-e="780">-</td></tr>
<tr><td>ภาคบ่าย</td><td>13:00–16:00</td><td>12:00–15:00</td><td data-s="780" data-e="960">-</td></tr>
<tr><td>ประมูลปิดตลาด (CAS)</td><td>16:00–ประมาณ 16:10</td><td>15:00–ประมาณ 15:10</td><td data-s="960" data-e="970">-</td></tr>
</tbody>
</table>
<p class="hkex-note">คอลัมน์ "เวลาของคุณ" คำนวณจากเขตเวลาของอุปกรณ์ โดยใช้วันซื้อขายปกติถัดไป: <span id="hkex-basedate">-</span></p>
</div>

ตลาดซื้อขายวันจันทร์ถึงวันศุกร์ ปิดวันเสาร์ วันอาทิตย์ และวันหยุดที่ HKEX ประกาศ ฮ่องกงไม่ใช้เวลาออมแสง (DST) จึงต่างจากเวลาไทยและ WIB 1 ชั่วโมงตลอดทั้งปี

## วันซื้อขายครึ่งวัน

ในวันก่อนคริสต์มาส วันก่อนตรุษจีน และวันสิ้นปี ตลาดซื้อขายเฉพาะภาคเช้า

| ช่วงเวลา | ฮ่องกง (HKT) | ไทย / WIB |
| --- | --- | --- |
| ก่อนเปิดตลาด | 09:00–09:30 | 08:00–08:30 |
| ภาคเช้า | 09:30–12:00 | 08:30–11:00 |
| ประมูลปิดตลาด (CAS) | 12:00–ประมาณ 12:10 | 11:00–ประมาณ 11:10 |

ไม่มีภาคบ่ายในวันดังกล่าว

## วันหยุดตลาดหุ้นฮ่องกง 2026–2027

ตารางนี้อ้างอิงตามประกาศตารางวันหยุดตลาดหลักทรัพย์ปี 2027 ของ HKEX (SEHK CT/077/26) และวันหยุดช่วงปลายปี 2026 ตลาดปิดเมื่อวันหยุดตรงกับวันเสาร์หรืออาทิตย์อยู่แล้ว จึงไม่แสดงวันเหล่านั้น

| วันที่ | วัน | วันหยุด | สถานะ |
| --- | --- | --- | --- |
| 24 ธ.ค. 2026 | พฤหัสบดี | วันคริสต์มาสอีฟ | ซื้อขายครึ่งวัน (ปิดภาคเช้า 12:00) |
| 25 ธ.ค. 2026 | ศุกร์ | วันคริสต์มาส | ปิดทั้งวัน |
| 31 ธ.ค. 2026 | พฤหัสบดี | วันสิ้นปี | ซื้อขายครึ่งวัน |
| 1 ม.ค. 2027 | ศุกร์ | วันขึ้นปีใหม่ | ปิดทั้งวัน |
| 5 ก.พ. 2027 | ศุกร์ | วันก่อนตรุษจีน | ซื้อขายครึ่งวัน |
| 8 ก.พ. 2027 | จันทร์ | ตรุษจีนวันที่ 3 | ปิดทั้งวัน |
| 9 ก.พ. 2027 | อังคาร | ตรุษจีนวันที่ 4 | ปิดทั้งวัน |
| 26 มี.ค. 2027 | ศุกร์ | วันศุกร์ประเสริฐ | ปิดทั้งวัน |
| 29 มี.ค. 2027 | จันทร์ | วันจันทร์อีสเตอร์ | ปิดทั้งวัน |
| 5 เม.ย. 2027 | จันทร์ | เทศกาลเช็งเม้ง | ปิดทั้งวัน |
| 13 พ.ค. 2027 | พฤหัสบดี | วันพระพุทธเจ้าประสูติ | ปิดทั้งวัน |
| 9 มิ.ย. 2027 | พุธ | เทศกาลไหว้บ๊ะจ่าง | ปิดทั้งวัน |
| 1 ก.ค. 2027 | พฤหัสบดี | วันก่อตั้งเขตบริหารพิเศษฮ่องกง | ปิดทั้งวัน |
| 16 ก.ย. 2027 | พฤหัสบดี | วันถัดจากเทศกาลไหว้พระจันทร์ | ปิดทั้งวัน |
| 1 ต.ค. 2027 | ศุกร์ | วันชาติจีน | ปิดทั้งวัน |
| 8 ต.ค. 2027 | ศุกร์ | เทศกาลฉงหยาง | ปิดทั้งวัน |
| 24 ธ.ค. 2027 | ศุกร์ | วันคริสต์มาสอีฟ | ซื้อขายครึ่งวัน |
| 27 ธ.ค. 2027 | จันทร์ | วันทำการแรกหลังวันคริสต์มาส | ปิดทั้งวัน |
| 31 ธ.ค. 2027 | ศุกร์ | วันสิ้นปี | ซื้อขายครึ่งวัน |

ปุ่ม "ดาวน์โหลดปฏิทินวันหยุด (.ics)" ด้านบนจะสร้างไฟล์ที่นำเข้า Google Calendar, Apple Calendar หรือ Outlook ได้ทันที

## ไต้ฝุ่นและฝนดำ

ตั้งแต่เดือนกันยายน 2024 ตลาดหุ้นฮ่องกงยังคงเปิดซื้อขายตามปกติ แม้มีสัญญาณไต้ฝุ่นหมายเลข 8 ขึ้นไปหรือประกาศเตือนฝนดำ ก่อนหน้านั้นตลาดอาจปิดหรือหยุดซื้อขายเมื่อมีสัญญาณดังกล่าว เครื่องมือนี้จึงไม่นับพายุเป็นวันหยุด

## Stock Connect และตลาดอนุพันธ์

- **Stock Connect:** เชื่อมซื้อขายระหว่างฮ่องกงกับตลาดจีนแผ่นดินใหญ่ และเปิดได้เฉพาะวันที่ตลาดทั้งสองฝั่งพร้อมทำการ จึงอาจปิดแม้ว่า HKEX เปิดอยู่ ควรตรวจปฏิทิน Stock Connect ของ HKEX แยกต่างหาก
- **ตลาดอนุพันธ์ (HKFE):** มีช่วง After-Hours Trading ต่อเนื่องถึงเช้ามืดวันถัดไป HKEX ประกาศขยายเวลาช่วงนี้เมื่อต้นเดือนพฤศจิกายน 2026 โปรดดูประกาศล่าสุดของ HKEX ก่อนซื้อขาย
- หน้านี้แสดงเฉพาะเวลาตลาดหลักทรัพย์ (หุ้น) เท่านั้น

## HKEX จะขยายเวลาซื้อขายหรือไม่

ปัจจุบันตลาดหุ้นยังมีพักเที่ยง 12:00–13:00 และเปิดภาคเช้า 09:30 มีรายงานข่าวเมื่อเดือนกรกฎาคม 2026 ว่า HKEX กำลังพิจารณาเปิดตลาดเร็วขึ้นและยกเลิกพักเที่ยง แต่ยังไม่ใช่ประกาศอย่างเป็นทางการและยังไม่มีกำหนดบังคับใช้ หากมีการเปลี่ยนแปลง ตารางในหน้านี้จะถูกปรับปรุง

## วิธีใช้งานเครื่องมือ

1. เปิดหน้านี้และดูแถบสถานะด้านบน จะแสดงว่าตลาดเปิด ปิด พักเที่ยง หรืออยู่ในช่วงประมูล
2. อ่านบรรทัดนับถอยหลังเพื่อดูว่าอีกกี่ชั่วโมงกี่นาทีจะถึงช่วงถัดไป พร้อมเวลาตามเครื่องของคุณ
3. เทียบนาฬิกาสามเรือน ได้แก่ เวลาฮ่องกง เวลาไทย/WIB และเวลาของคุณ
4. ดูตารางเวลาซื้อขายและคอลัมน์ "เวลาของคุณ" เพื่อวางแผนเข้าซื้อขายตามเขตเวลาของคุณ
5. ตรวจตารางวันหยุดก่อนวางแผนซื้อขาย โดยเฉพาะวันซื้อขายครึ่งวันที่ตลาดปิด 12:00 น. ตามเวลาฮ่องกง
6. กดปุ่มดาวน์โหลด .ics เพื่อเพิ่มวันหยุดทั้งหมดลงในปฏิทินของคุณ
7. ยืนยันกับโบรกเกอร์อีกครั้ง เพราะแต่ละรายรับคำสั่งในช่วงเวลาไม่เหมือนกัน เช่น ช่วงก่อนเปิดตลาดหรือประมูลปิดตลาด

## ความหมายของศัพท์ที่ใช้ในหน้านี้

- **HKEX:** ตลาดหลักทรัพย์และสำนักหักบัญชีฮ่องกง ผู้ดำเนินการตลาดหุ้นฮ่องกง
- **HKT:** เวลามาตรฐานฮ่องกง เท่ากับ UTC+8 และไม่มีเวลาออมแสง
- **WIB:** เวลาอินโดนีเซียตะวันตก เท่ากับ UTC+7 ตรงกับเวลาไทย
- **ก่อนเปิดตลาด (Pre-opening Session):** ช่วง 09:00–09:30 ที่ใช้รับคำสั่งแบบประมูลเพื่อหาราคาเปิด
- **ภาคเช้า / ภาคบ่าย:** ช่วงซื้อขายต่อเนื่องที่คำสั่งซื้อขายจับคู่กันทันที
- **พักเที่ยง:** ช่วง 12:00–13:00 ที่ตลาดหยุดซื้อขาย
- **CAS (Closing Auction Session):** ช่วงประมูลปิดตลาดหลัง 16:00 เพื่อหาราคาปิด จบแบบสุ่มระหว่าง 16:08–16:10
- **ซื้อขายครึ่งวัน (Half-day):** วันที่มีเฉพาะภาคเช้า ตลาดปิดราว 12:00–12:10
- **ไต้ฝุ่นหมายเลข 8 (T8):** สัญญาณเตือนพายุระดับสูงของฮ่องกง
- **ฝนดำ (Black Rainstorm):** ประกาศเตือนฝนตกหนักระดับสูงสุดของฮ่องกง
- **Stock Connect:** ช่องทางซื้อขายข้ามตลาดระหว่างฮ่องกงกับจีนแผ่นดินใหญ่
- **Main Board / GEM:** กระดานหลักและกระดานสำหรับบริษัทขนาดเล็กของตลาดหุ้นฮ่องกง
- **DST:** เวลาออมแสง ฮ่องกงไม่ใช้ DST
- **ไฟล์ .ics:** ไฟล์ปฏิทินมาตรฐานที่นำเข้าแอปปฏิทินได้

## คำถามที่พบบ่อย

**ตลาดหุ้นฮ่องกงเปิดกี่โมงตามเวลาไทย**

ช่วงก่อนเปิดตลาด 08:00–08:30 ภาคเช้า 08:30–11:00 พักเที่ยง 11:00–12:00 ภาคบ่าย 12:00–15:00 และประมูลปิดตลาดจบราว 15:10 น. ตามเวลาไทย

**ตลาดหุ้นฮ่องกงมีพักเที่ยงหรือไม่**

มี ตลาดพักเที่ยง 12:00–13:00 ตามเวลาฮ่องกง ซึ่งตรงกับ 11:00–12:00 ตามเวลาไทย

**ตลาดหุ้นฮ่องกงปิดเมื่อมีไต้ฝุ่นหรือไม่**

ไม่ปิด ตั้งแต่เดือนกันยายน 2024 ตลาดเปิดต่อแม้มีสัญญาณไต้ฝุ่นหมายเลข 8 หรือฝนดำ

**วันไหนที่ตลาดหุ้นฮ่องกงซื้อขายครึ่งวัน**

ในปี 2026 คือ 24 และ 31 ธันวาคม ส่วนปี 2027 คือ 5 กุมภาพันธ์ 24 ธันวาคม และ 31 ธันวาคม โดยตลาดปิดภาคเช้าเวลา 12:00 น. ตามเวลาฮ่องกง

**ตลาดหุ้นฮ่องกงใช้เวลาออมแสงหรือไม่**

ไม่ใช้ เวลาฮ่องกงจึงเร็วกว่าไทยและ WIB 1 ชั่วโมงตลอดทั้งปี

**ทำไมสถานะในหน้านี้อาจไม่ตรงกับโบรกเกอร์**

หน้านี้คำนวณจากตารางทางการของ HKEX ส่วนการปิดฉุกเฉินหรือการเปลี่ยนแปลงกะทันหันอาจไม่รวมอยู่ และโบรกเกอร์แต่ละรายอาจรับคำสั่งในช่วงเวลาต่างกัน

ข้อมูลตรวจสอบล่าสุดวันที่ 1 ธันวาคม 2026 จากประกาศของ HKEX หน้านี้ใช้เพื่อการอ้างอิงเท่านั้น ไม่ใช่คำแนะนำการลงทุน ควรยืนยันกับ HKEX หรือโบรกเกอร์ก่อนซื้อขายจริง

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[
{"@type":"Question","name":"ตลาดหุ้นฮ่องกงเปิดกี่โมงตามเวลาไทย","acceptedAnswer":{"@type":"Answer","text":"ช่วงก่อนเปิดตลาด 08:00–08:30 ภาคเช้า 08:30–11:00 พักเที่ยง 11:00–12:00 ภาคบ่าย 12:00–15:00 และประมูลปิดตลาดจบราว 15:10 น. ตามเวลาไทย"}},
{"@type":"Question","name":"ตลาดหุ้นฮ่องกงมีพักเที่ยงหรือไม่","acceptedAnswer":{"@type":"Answer","text":"มี ตลาดพักเที่ยง 12:00–13:00 ตามเวลาฮ่องกง ซึ่งตรงกับ 11:00–12:00 ตามเวลาไทย"}},
{"@type":"Question","name":"ตลาดหุ้นฮ่องกงปิดเมื่อมีไต้ฝุ่นหรือไม่","acceptedAnswer":{"@type":"Answer","text":"ไม่ปิด ตั้งแต่เดือนกันยายน 2024 ตลาดเปิดต่อแม้มีสัญญาณไต้ฝุ่นหมายเลข 8 หรือฝนดำ"}},
{"@type":"Question","name":"ตลาดหุ้นฮ่องกงใช้เวลาออมแสงหรือไม่","acceptedAnswer":{"@type":"Answer","text":"ไม่ใช้ เวลาฮ่องกงจึงเร็วกว่าไทยและ WIB 1 ชั่วโมงตลอดทั้งปี"}}
]}
</script>

<script>
(function () {
  try {
    var HOL = [
      ['2026-12-24', 'h', 'วันคริสต์มาสอีฟ'],
      ['2026-12-25', 'c', 'วันคริสต์มาส'],
      ['2026-12-31', 'h', 'วันสิ้นปี'],
      ['2027-01-01', 'c', 'วันขึ้นปีใหม่'],
      ['2027-02-05', 'h', 'วันก่อนตรุษจีน'],
      ['2027-02-08', 'c', 'ตรุษจีนวันที่ 3'],
      ['2027-02-09', 'c', 'ตรุษจีนวันที่ 4'],
      ['2027-03-26', 'c', 'วันศุกร์ประเสริฐ'],
      ['2027-03-29', 'c', 'วันจันทร์อีสเตอร์'],
      ['2027-04-05', 'c', 'เทศกาลเช็งเม้ง'],
      ['2027-05-13', 'c', 'วันพระพุทธเจ้าประสูติ'],
      ['2027-06-09', 'c', 'เทศกาลไหว้บ๊ะจ่าง'],
      ['2027-07-01', 'c', 'วันก่อตั้งเขตบริหารพิเศษฮ่องกง'],
      ['2027-09-16', 'c', 'วันถัดจากเทศกาลไหว้พระจันทร์'],
      ['2027-10-01', 'c', 'วันชาติจีน'],
      ['2027-10-08', 'c', 'เทศกาลฉงหยาง'],
      ['2027-12-24', 'h', 'วันคริสต์มาสอีฟ'],
      ['2027-12-27', 'c', 'วันทำการแรกหลังวันคริสต์มาส'],
      ['2027-12-31', 'h', 'วันสิ้นปี']
    ];
    var map = {};
    HOL.forEach(function (x) { map[x[0]] = { t: x[1], n: x[2] }; });
    var DAYS = ['อาทิตย์', 'จันทร์', 'อังคาร', 'พุธ', 'พฤหัสบดี', 'ศุกร์', 'เสาร์'];
    var MONS = ['ม.ค.', 'ก.พ.', 'มี.ค.', 'เม.ย.', 'พ.ค.', 'มิ.ย.', 'ก.ค.', 'ส.ค.', 'ก.ย.', 'ต.ค.', 'พ.ย.', 'ธ.ค.'];
    var NORMAL = [
      [540, 570, 'pre', 'ช่วงก่อนเปิดตลาด'],
      [570, 720, 'open', 'ภาคเช้า'],
      [720, 780, 'lunch', 'พักเที่ยง'],
      [780, 960, 'open', 'ภาคบ่าย'],
      [960, 970, 'cas', 'ช่วงประมูลปิดตลาด (CAS)']
    ];
    var HALF = [
      [540, 570, 'pre', 'ช่วงก่อนเปิดตลาด'],
      [570, 720, 'open', 'ภาคเช้า'],
      [720, 730, 'cas', 'ช่วงประมูลปิดตลาด (CAS)']
    ];

    function g(id) { return document.getElementById(id); }
    function p(n) { return n > 9 ? String(n) : '0' + n; }
    function hkNow() { return new Date(Date.now() + 28800000); }
    function dateKey(dt) { return dt.getUTCFullYear() + '-' + p(dt.getUTCMonth() + 1) + '-' + p(dt.getUTCDate()); }
    function info(dt) {
      var k = dateKey(dt);
      var wd = dt.getUTCDay();
      var weekday = (wd !== 0 && wd !== 6);
      var h = map[k];
      var closed = (!weekday) || (h && h.t === 'c');
      return { key: k, closed: !!closed, weekend: !weekday, half: !!(h && h.t === 'h'), name: h ? h.n : '' };
    }
    function segsOf(inf) { return inf.half ? HALF : NORMAL; }
    function ms(dt, min) {
      return Date.UTC(dt.getUTCFullYear(), dt.getUTCMonth(), dt.getUTCDate()) + min * 60000 - 28800000;
    }
    function localFull(t) {
      try {
        return new Date(t).toLocaleString('th-TH', { weekday: 'short', day: 'numeric', month: 'short', hour: '2-digit', minute: '2-digit', hour12: false });
      } catch (e) { return new Date(t).toISOString(); }
    }
    function localTime(t) {
      return new Date(t).toLocaleTimeString('en-GB', { hour: '2-digit', minute: '2-digit', hour12: false });
    }
    function status(now) {
      var h = new Date(now + 28800000);
      var dt = new Date(Date.UTC(h.getUTCFullYear(), h.getUTCMonth(), h.getUTCDate()));
      var inf = info(dt);
      var sec = h.getUTCHours() * 3600 + h.getUTCMinutes() * 60 + h.getUTCSeconds();
      if (inf.closed) {
        return { c: 'closed', t: inf.weekend ? 'ตลาดปิด (วันหยุดสุดสัปดาห์)' : 'ตลาดปิด (วันหยุด: ' + inf.name + ')' };
      }
      var s = segsOf(inf);
      var suffix = inf.half ? ' · วันซื้อขายครึ่งวัน' : '';
      for (var j = 0; j !== s.length; j++) {
        if (sec >= s[j][0] * 60 && s[j][1] * 60 > sec) {
          var ty = s[j][2];
          if (ty === 'open') { return { c: 'open', t: 'ตลาดเปิดอยู่ (' + s[j][3] + ')' + suffix }; }
          if (ty === 'lunch') { return { c: 'lunch', t: 'พักเที่ยง' + suffix }; }
          if (ty === 'pre') { return { c: 'auction', t: 'ช่วงก่อนเปิดตลาด (ประมูลราคาเปิด)' + suffix }; }
          return { c: 'auction', t: 'ช่วงประมูลปิดตลาด (CAS)' + suffix };
        }
      }
      if (s[0][0] * 60 > sec) { return { c: 'closed', t: 'ตลาดปิด (ยังไม่ถึงเวลาก่อนเปิดตลาด)' + suffix }; }
      return { c: 'closed', t: 'ตลาดปิดแล้วสำหรับวันนี้' + suffix };
    }
    function nextEvent(now) {
      var h = hkNow();
      for (var i = 0; i !== 40; i++) {
        var dt = new Date(Date.UTC(h.getUTCFullYear(), h.getUTCMonth(), h.getUTCDate() + i));
        var inf = info(dt);
        if (inf.closed) { continue; }
        var s = segsOf(inf);
        for (var j = 0; j !== s.length; j++) {
          var t = ms(dt, s[j][0]);
          if (t > now) { return { t: t, label: 'เริ่ม' + s[j][3] }; }
        }
        var te = ms(dt, s[s.length - 1][1]);
        if (te > now) { return { t: te, label: 'ตลาดปิด' }; }
      }
      return null;
    }
    function nextHoliday() {
      var k = dateKey(hkNow());
      for (var i = 0; i !== HOL.length; i++) {
        if (HOL[i][0] >= k) {
          var a = HOL[i][0].split('-');
          var txt = parseInt(a[2], 10) + ' ' + MONS[parseInt(a[1], 10) - 1] + ' ' + a[0];
          return 'วันหยุดหรือวันซื้อขายครึ่งวันถัดไป: ' + txt + ' (' + HOL[i][2] + (HOL[i][1] === 'h' ? ' · ซื้อขายครึ่งวัน' : ' · ปิดทั้งวัน') + ')';
        }
      }
      return 'ไม่มีข้อมูลวันหยุดถัดไปในตาราง';
    }
    function hms(d) { return p(d.getUTCHours()) + ':' + p(d.getUTCMinutes()) + ':' + p(d.getUTCSeconds()); }

    function tick() {
      var now = Date.now();
      var st = status(now);
      var el = g('hkex-status');
      el.className = 'hkex-status hkex-' + st.c;
      el.textContent = st.t;
      var ne = nextEvent(now);
      if (ne) {
        var diff = Math.floor((ne.t - now) / 1000);
        var d = Math.floor(diff / 86400);
        var r = diff - d * 86400;
        var hh = Math.floor(r / 3600);
        var mm = Math.floor((r - hh * 3600) / 60);
        var ss = r - hh * 3600 - mm * 60;
        g('hkex-next').textContent = ne.label + ' ในอีก ' + (d > 0 ? d + ' วัน ' : '') + p(hh) + ':' + p(mm) + ':' + p(ss) + ' (เวลาของคุณ: ' + localFull(ne.t) + ')';
      }
      var hk = new Date(now + 28800000);
      g('hkex-hk').textContent = hms(hk);
      g('hkex-hkdate').textContent = 'วัน' + DAYS[hk.getUTCDay()] + 'ที่ ' + hk.getUTCDate() + ' ' + MONS[hk.getUTCMonth()] + ' ' + hk.getUTCFullYear();
      g('hkex-th').textContent = hms(new Date(now + 25200000));
      g('hkex-local').textContent = new Date(now).toLocaleTimeString('en-GB', { hour: '2-digit', minute: '2-digit', second: '2-digit', hour12: false });
    }

    function fillTable() {
      var h = hkNow();
      var base = null;
      for (var i = 0; i !== 40; i++) {
        var dt = new Date(Date.UTC(h.getUTCFullYear(), h.getUTCMonth(), h.getUTCDate() + i));
        var inf = info(dt);
        if (!inf.closed && !inf.half) { base = dt; break; }
      }
      if (!base) { return; }
      var cells = document.querySelectorAll('td[data-s]');
      Array.prototype.forEach.call(cells, function (c) {
        var a = ms(base, parseInt(c.getAttribute('data-s'), 10));
        var b = ms(base, parseInt(c.getAttribute('data-e'), 10));
        var la = new Date(a);
        var diffDays = Math.round((Date.UTC(la.getFullYear(), la.getMonth(), la.getDate()) - Date.UTC(base.getUTCFullYear(), base.getUTCMonth(), base.getUTCDate())) / 86400000);
        var txt = localTime(a) + '–' + localTime(b);
        if (diffDays !== 0) { txt += ' (' + (diffDays > 0 ? '+' : '') + diffDays + ' วัน)'; }
        c.textContent = txt;
      });
      var bd = g('hkex-basedate');
      if (bd) { bd.textContent = 'วัน' + DAYS[base.getUTCDay()] + 'ที่ ' + base.getUTCDate() + ' ' + MONS[base.getUTCMonth()] + ' ' + base.getUTCFullYear() + ' (ตามเวลาฮ่องกง)'; }
    }

    function buildIcs() {
      var stamp = new Date().toISOString().replace(/[-:]/g, '').split('.')[0] + 'Z';
      var L = ['BEGIN:VCALENDAR', 'VERSION:2.0', 'PRODID:-//HKEX Holidays//TH//', 'CALSCALE:GREGORIAN'];
      HOL.forEach(function (x) {
        var a = x[0].split('-');
        var y = parseInt(a[0], 10), m = parseInt(a[1], 10), d = parseInt(a[2], 10);
        var nx = new Date(Date.UTC(y, m - 1, d + 1));
        var s1 = a[0] + a[1] + a[2];
        var s2 = nx.getUTCFullYear() + p(nx.getUTCMonth() + 1) + p(nx.getUTCDate());
        var title = x[1] === 'h' ? 'HKEX ซื้อขายครึ่งวัน (ปิด 12:00 HKT) - ' + x[2] : 'HKEX ปิดทำการ - ' + x[2];
        L.push('BEGIN:VEVENT', 'UID:hkex-' + s1 + '@holiday', 'DTSTAMP:' + stamp, 'DTSTART;VALUE=DATE:' + s1, 'DTEND;VALUE=DATE:' + s2, 'SUMMARY:' + title, 'END:VEVENT');
      });
      L.push('END:VCALENDAR');
      return L.join('\r\n');
    }
    function downloadIcs() {
      var blob = new Blob([buildIcs()], { type: 'text/calendar;charset=utf-8' });
      var url = URL.createObjectURL(blob);
      var a = document.createElement('a');
      a.href = url;
      a.download = 'hkex-holidays.ics';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      setTimeout(function () { URL.revokeObjectURL(url); }, 1000);
    }

    try { g('hkex-tzname').textContent = '(' + Intl.DateTimeFormat().resolvedOptions().timeZone + ')'; } catch (e1) { }
    g('hkex-nexthol').textContent = nextHoliday();
    g('hkex-ics').addEventListener('click', downloadIcs);
    fillTable();
    tick();
    setInterval(tick, 1000);
  } catch (err) {
    var box = document.getElementById('hkex-status');
    if (box) { box.textContent = 'ไม่สามารถแสดงสถานะสดได้ในเบราว์เซอร์นี้ กรุณาดูตารางเวลาด้านล่าง'; }
  }
})();
</script>