---
title: เวลาเปิดปิด Euronext ออนไลน์ ฟรี
h1: เวลาเปิดปิด Euronext
description: ดูเวลาเปิดปิด Euronext แบบเรียลไทม์ เช็กสถานะเปิดหรือปิด นับถอยหลัง แปลงเป็นเวลาท้องถิ่นของคุณ พร้อมปฏิทินวันหยุด วันปิดเร็ว และเทียบเวลากับตลาดอื่น ใช้ฟรี
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-11T09:00:00+07:00'
weight: 211
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิด Euronext
- เวลาเปิดปิด Euronext ออนไลน์
- เวลาและนาฬิกา
---

ตรวจสอบว่า Euronext (ปารีส อัมสเตอร์ดัม บรัสเซลส์ ลิสบอน) ตอนนี้เปิดหรือปิด พร้อมนับถอยหลังถึงเวลาเปิดหรือปิดครั้งถัดไป และแสดงเวลาทั้งหมดเป็นเขตเวลาของคุณโดยอัตโนมัติ

<style>
.eu-box{--eu-line:rgba(127,127,127,.32);--eu-soft:rgba(127,127,127,.09);--eu-open:#15803d;--eu-warn:#b45309;--eu-closed:#b91c1c;--eu-accent:#2563eb;margin:0 0 1.5rem;color:inherit;font:inherit;line-height:1.6}
.eu-box *{box-sizing:border-box}
.eu-panel{border:1px solid var(--eu-line);border-radius:12px;padding:1.1rem 1.2rem;background:var(--eu-soft)}
.eu-row{display:flex;flex-wrap:wrap;align-items:center;gap:.5rem 1rem}
.eu-badge{display:inline-block;padding:.3rem .95rem;border-radius:999px;color:#fff;font-weight:700;font-size:1.15rem;background:var(--eu-closed)}
.eu-b-open{background:var(--eu-open)}
.eu-b-warn{background:var(--eu-warn)}
.eu-b-closed{background:var(--eu-closed)}
.eu-clockline{font-variant-numeric:tabular-nums;opacity:.8}
.eu-sub{margin:.7rem 0 .2rem}
.eu-count{margin:.2rem 0}
.eu-count strong{display:inline-block;font-size:1.8rem;font-variant-numeric:tabular-nums;vertical-align:middle}
.eu-note{margin:.4rem 0;font-size:.9rem;opacity:.8}
.eu-controls{display:flex;flex-wrap:wrap;align-items:center;gap:.6rem;margin-top:.9rem}
.eu-controls label{font-weight:600}
.eu-box select,.eu-box button{font:inherit;color:CanvasText;background:Canvas;border:1px solid var(--eu-line);border-radius:8px;padding:.45rem .75rem;cursor:pointer;max-width:100%}
.eu-box button[aria-pressed="true"]{background:var(--eu-accent);color:#fff;border-color:transparent}
.eu-box select:focus-visible,.eu-box button:focus-visible{outline:2px solid var(--eu-accent);outline-offset:2px}
.eu-cities{display:grid;grid-template-columns:repeat(auto-fit,minmax(10.5rem,1fr));gap:.75rem}
.eu-city{border:1px solid var(--eu-line);border-radius:10px;padding:.7rem .9rem}
.eu-city span{display:block}
.eu-cn{font-weight:700}
.eu-ct{font-size:1.4rem;font-variant-numeric:tabular-nums}
.eu-cs{font-size:.85rem;opacity:.75}
.eu-scroll{overflow-x:auto}
.eu-table{width:100%;border-collapse:collapse;font-variant-numeric:tabular-nums}
.eu-table th,.eu-table td{padding:.55rem .7rem;border-bottom:1px solid var(--eu-line);text-align:left;vertical-align:top}
.eu-table thead th{background:var(--eu-soft)}
.eu-table td{white-space:nowrap}
.eu-table td.eu-wrap{white-space:normal}
.eu-tabs{display:flex;gap:.5rem;margin-bottom:.6rem}
.eu-tlrow{display:grid;grid-template-columns:minmax(9rem,13rem) 1fr;gap:.75rem;align-items:center;padding:.4rem 1rem .4rem 0}
.eu-tllab small{display:block;opacity:.75}
.eu-track{position:relative;height:1.5rem;border-radius:6px;background-color:var(--eu-soft);background-image:linear-gradient(to right,var(--eu-line) 1px,transparent 1px);background-size:calc(100% / 24) 100%}
.eu-seg{position:absolute;top:3px;bottom:3px;border-radius:4px;background:rgba(127,127,127,.55)}
.eu-seg-eu{background:var(--eu-accent)}
.eu-now{position:absolute;top:-3px;bottom:-3px;width:2px;background:var(--eu-closed)}
.eu-axis{position:relative;height:1.2rem;font-size:.75rem;opacity:.75}
.eu-axis span{position:absolute;transform:translateX(-50%)}
@media (max-width:560px){.eu-tlrow{grid-template-columns:1fr;gap:.2rem}.eu-count strong{font-size:1.5rem}}
</style>

<div class="eu-box eu-panel">
<div class="eu-row"><span class="eu-badge eu-b-closed" id="euBadge">กำลังตรวจสอบสถานะ</span><span class="eu-clockline" id="euNowLocal"></span></div>
<p class="eu-sub" id="euSub">Euronext ซื้อขายต่อเนื่องวันจันทร์ถึงศุกร์ เวลา 9:00–17:30 น. ตามเวลาปารีส</p>
<p class="eu-count"><span id="euCountLabel">นับถอยหลัง</span> <strong id="euCount">--:--:--</strong></p>
<p class="eu-note" id="euNext"></p>
<div class="eu-controls">
<label for="euTz">เขตเวลาของคุณ</label>
<select id="euTz"></select>
<button type="button" id="euNotify" aria-pressed="false">แจ้งเตือนเมื่อเปิด/ปิด</button>
<button type="button" id="euIcs">ดาวน์โหลดปฏิทินวันหยุด (.ics)</button>
</div>
<p class="eu-note" id="euMsg" role="status"></p>
</div>

## เวลาปัจจุบันในแต่ละเมืองของ Euronext

<div class="eu-box">
<div class="eu-cities">
<div class="eu-city"><span class="eu-cn">ปารีส</span><span class="eu-ct" id="euC0">--:--:--</span><span class="eu-cs">ซื้อขาย 09:00–17:30 น. เวลาท้องถิ่น</span></div>
<div class="eu-city"><span class="eu-cn">อัมสเตอร์ดัม</span><span class="eu-ct" id="euC1">--:--:--</span><span class="eu-cs">ซื้อขาย 09:00–17:30 น. เวลาท้องถิ่น</span></div>
<div class="eu-city"><span class="eu-cn">บรัสเซลส์</span><span class="eu-ct" id="euC2">--:--:--</span><span class="eu-cs">ซื้อขาย 09:00–17:30 น. เวลาท้องถิ่น</span></div>
<div class="eu-city"><span class="eu-cn">ลิสบอน</span><span class="eu-ct" id="euC3">--:--:--</span><span class="eu-cs">ซื้อขาย 08:00–16:30 น. เวลาท้องถิ่น</span></div>
</div>
</div>

## ช่วงซื้อขายของ Euronext ในเวลาของคุณ

<div class="eu-box">
<div class="eu-scroll"><table class="eu-table" id="euSessions">
<thead><tr><th>ช่วงซื้อขาย</th><th>ปารีส / อัมสเตอร์ดัม / บรัสเซลส์</th><th>ลิสบอน</th><th id="euYourHead">เวลาของคุณ</th></tr></thead>
<tbody>
<tr data-s="435" data-e="540"><th scope="row">ก่อนเปิดตลาด (Pre-open)</th><td>07:15–09:00</td><td>06:15–08:00</td><td class="eu-you">–</td></tr>
<tr data-s="540" data-e="1050"><th scope="row">ซื้อขายต่อเนื่อง (Continuous trading)</th><td>09:00–17:30</td><td>08:00–16:30</td><td class="eu-you">–</td></tr>
<tr data-s="1050" data-e="1055"><th scope="row">ประมูลปิดตลาด (Closing auction)</th><td>17:30–17:35</td><td>16:30–16:35</td><td class="eu-you">–</td></tr>
<tr data-s="1055" data-e="1060"><th scope="row">ซื้อขายที่ราคาปิด (Trading at last)</th><td>17:35–17:40</td><td>16:35–16:40</td><td class="eu-you">–</td></tr>
</tbody></table></div>
<p class="eu-note">วันคริสต์มาสอีฟและวันสิ้นปี ตลาดปิดเร็วประมาณ 14:00 น. เวลาปารีส โบรกเกอร์ของคุณอาจรับคำสั่งเฉพาะบางช่วงเท่านั้น</p>
</div>

## เทียบเวลาเปิดปิดกับตลาดอื่นใน 24 ชั่วโมง

<div class="eu-box">
<div id="euTl"></div>
<p class="eu-note" id="euTlNote">แถบสีแสดงช่วงซื้อขายปกติของแต่ละตลาด วันจันทร์ถึงศุกร์ ตามเขตเวลาที่คุณเลือก เส้นแดงคือเวลาปัจจุบัน ข้อมูลของตลาดอื่นเป็นค่าโดยประมาณ ไม่รวมวันหยุดของตลาดนั้น และช่วงพักกลางวันของ IDX ในวันศุกร์จะต่างจากวันอื่นเล็กน้อย</p>
</div>

## ปฏิทินวันหยุดและวันปิดเร็วของ Euronext

<div class="eu-box">
<div class="eu-tabs" id="euYears"></div>
<p class="eu-note" id="euNextHol"></p>
<div class="eu-scroll"><table class="eu-table">
<thead><tr><th>วันที่</th><th>วันหยุด</th><th>ผลต่อการซื้อขาย</th></tr></thead>
<tbody id="euHol">
<tr><td>วันพฤหัสบดีที่ 1 มกราคม 2026</td><td class="eu-wrap">วันขึ้นปีใหม่</td><td class="eu-wrap">ปิดทั้งวัน</td></tr>
<tr><td>วันศุกร์ที่ 3 เมษายน 2026</td><td class="eu-wrap">วันศุกร์ประเสริฐ (Good Friday)</td><td class="eu-wrap">ปิดทั้งวัน</td></tr>
<tr><td>วันจันทร์ที่ 6 เมษายน 2026</td><td class="eu-wrap">วันจันทร์อีสเตอร์ (Easter Monday)</td><td class="eu-wrap">ปิดทั้งวัน</td></tr>
<tr><td>วันศุกร์ที่ 1 พฤษภาคม 2026</td><td class="eu-wrap">วันแรงงาน</td><td class="eu-wrap">ปิดทั้งวัน</td></tr>
<tr><td>วันพฤหัสบดีที่ 24 ธันวาคม 2026</td><td class="eu-wrap">คริสต์มาสอีฟ</td><td class="eu-wrap">ปิดเร็ว ประมาณ 14:00 น. (เวลาปารีส)</td></tr>
<tr><td>วันศุกร์ที่ 25 ธันวาคม 2026</td><td class="eu-wrap">วันคริสต์มาส</td><td class="eu-wrap">ปิดทั้งวัน</td></tr>
<tr><td>วันเสาร์ที่ 26 ธันวาคม 2026</td><td class="eu-wrap">บ็อกซิงเดย์ (26 ธ.ค.)</td><td class="eu-wrap">ตรงกับวันหยุดสุดสัปดาห์ (ไม่มีผลเพิ่มเติม)</td></tr>
<tr><td>วันพฤหัสบดีที่ 31 ธันวาคม 2026</td><td class="eu-wrap">วันสิ้นปี</td><td class="eu-wrap">ปิดเร็ว ประมาณ 14:00 น. (เวลาปารีส)</td></tr>
</tbody></table></div>
<p class="eu-note">วันหยุดประจำชาติ เช่น วันบัสตีย์ของฝรั่งเศส ไม่ทำให้ตลาดปิด ส่วนตลาดอื่นของ Euronext เช่น มิลาน ดับลิน ออสโล และเอเธนส์ มีปฏิทินวันหยุดของตัวเอง การปิดฉุกเฉินที่ประกาศกะทันหันไม่รวมอยู่ในตาราง</p>
</div>

## เวลาออมแสง (DST) ของยุโรป

<div class="eu-box">
<p id="euDst">ยุโรปใช้เวลาฤดูร้อน (CEST, UTC+2) ตั้งแต่วันอาทิตย์สุดท้ายของเดือนมีนาคมถึงวันอาทิตย์สุดท้ายของเดือนตุลาคม ช่วงที่เหลือใช้เวลาปกติ (CET, UTC+1) เวลาเปิดปิดตามเวลาปารีสไม่เปลี่ยน แต่เวลาในประเทศของคุณจะเลื่อนไป 1 ชั่วโมงหากประเทศคุณไม่ใช้เวลาออมแสง</p>
<p class="eu-note">สหรัฐฯ เปลี่ยนเวลาคนละวันกับยุโรป จึงมีบางสัปดาห์ที่ส่วนต่างเวลาระหว่าง Euronext และ NYSE เป็น 5 ชั่วโมงแทนที่จะเป็น 6 ชั่วโมงตามปกติ</p>
</div>

## วิธีใช้งานเครื่องมือเวลาเปิดปิด Euronext

1. **ดูสถานะทันที** ป้ายสีด้านบนบอกว่า Euronext กำลัง เปิดซื้อขาย, ก่อนเปิดตลาด, ประมูลปิดตลาด หรือ ปิดทำการ
2. **ดูนับถอยหลัง** ตัวเลขใต้ป้ายสถานะคือเวลาที่เหลือถึงการเปลี่ยนช่วงถัดไป เช่น ปิดซื้อขายต่อเนื่อง หรือเปิดตลาดวันถัดไป
3. **เลือกเขตเวลา** ใช้ช่อง "เขตเวลาของคุณ" เพื่อเปลี่ยนเป็นเขตเวลาที่ต้องการ เช่น กรุงเทพฯ จาการ์ตา (WIB) สิงคโปร์ หรือนิวยอร์ก ระบบจะจำค่าที่เลือกไว้ในเบราว์เซอร์
4. **อ่านตารางช่วงซื้อขาย** คอลัมน์ "เวลาของคุณ" แปลงเวลาแต่ละช่วงให้แล้ว หากมีเครื่องหมาย (+1 วัน) แปลว่าช่วงนั้นข้ามไปวันถัดไปตามเขตเวลาของคุณ
5. **เทียบกับตลาดอื่น** ไทม์ไลน์ 24 ชั่วโมงแสดงช่วงที่ Euronext ทับซ้อนกับ LSE, NYSE, SET และ IDX เหมาะกับการวางแผนซื้อขายข้ามตลาด
6. **เช็กวันหยุดล่วงหน้า** เลือกปีในปฏิทินเพื่อดูวันหยุดและวันปิดเร็ว หรือกดดาวน์โหลดไฟล์ .ics เพื่อนำเข้า Google Calendar, Apple Calendar หรือ Outlook
7. **เปิดการแจ้งเตือน** กด "แจ้งเตือนเมื่อเปิด/ปิด" แล้วอนุญาตในเบราว์เซอร์ ระบบจะแจ้งเมื่อสถานะเปลี่ยน โดยต้องเปิดแท็บนี้ค้างไว้

## คำศัพท์ที่ควรรู้

| คำศัพท์ | ความหมายสั้นๆ |
| --- | --- |
| Euronext | กลุ่มตลาดหลักทรัพย์ยุโรปที่ดูแลตลาดในปารีส อัมสเตอร์ดัม บรัสเซลส์ ลิสบอน มิลาน ดับลิน ออสโล และเอเธนส์ |
| Pre-open | ช่วงก่อนตลาดเปิดที่รับคำสั่งซื้อขายไว้ล่วงหน้า ยังไม่มีการจับคู่ต่อเนื่อง |
| Opening auction | การประมูลเปิดตลาดเวลา 9:00 น. เวลาปารีส เพื่อหาราคาเปิดจากคำสั่งที่สะสมไว้ |
| Continuous trading | ช่วงซื้อขายต่อเนื่อง จับคู่คำสั่งทันทีเมื่อราคาตรงกัน |
| Closing auction | การประมูลปิดตลาดเพื่อกำหนดราคาปิดของวัน เริ่มหลัง 17:30 น. เวลาปารีส |
| Trading at last | ช่วงสั้นๆ หลังประมูลปิด ซื้อขายได้เฉพาะที่ราคาปิดของวัน |
| Early close | วันที่ตลาดปิดเร็วกว่าปกติ เช่น 24 และ 31 ธันวาคม ปิดประมาณ 14:00 น. |
| Market holiday | วันหยุดตลาดที่ปิดทั้งวัน เช่น ปีใหม่ วันแรงงาน คริสต์มาส |
| Good Friday | วันศุกร์ก่อนวันอีสเตอร์ เป็นวันหยุดของ Euronext ทุกปี |
| Easter Monday | วันจันทร์หลังวันอีสเตอร์ เป็นวันหยุดของ Euronext ทุกปี |
| Boxing Day | วันที่ 26 ธันวาคม ตลาดปิด |
| CET / CEST | เวลายุโรปกลาง CET คือ UTC+1 ช่วงฤดูหนาว CEST คือ UTC+2 ช่วงฤดูร้อน |
| UTC | เวลามาตรฐานสากลที่ใช้เป็นฐานคำนวณเขตเวลาทั่วโลก |
| DST (เวลาออมแสง) | การเลื่อนนาฬิกาไป 1 ชั่วโมงในฤดูร้อน มีผลให้เวลาเปิดปิดในประเทศคุณเปลี่ยนไป |
| Time zone (เขตเวลา) | พื้นที่ที่ใช้เวลาเดียวกัน เช่น WIB คือ UTC+7 |
| Overlap | ช่วงที่ตลาดสองแห่งเปิดพร้อมกัน เหมาะกับการเทียบราคาหรือซื้อขายข้ามตลาด |
| Countdown | ตัวนับถอยหลังไปยังเหตุการณ์ถัดไป เช่น เวลาปิดหรือเปิดตลาด |
| ไฟล์ .ics | ไฟล์ปฏิทินมาตรฐานที่นำเข้าแอปปฏิทินส่วนใหญ่ได้ |
| CAC 40 | ดัชนีหุ้นหลักของ Euronext Paris |
| AEX | ดัชนีหุ้นหลักของ Euronext Amsterdam |
| BEL 20 | ดัชนีหุ้นหลักของ Euronext Brussels |
| PSI | ดัชนีหุ้นหลักของ Euronext Lisbon |

## คำถามที่พบบ่อย

### Euronext เปิดปิดกี่โมงตามเวลาไทย

Euronext ซื้อขายต่อเนื่องเวลา 9:00–17:30 น. ตามเวลาปารีส ช่วงเวลาปกติ (UTC+1) ตรงกับ 15:00–23:30 น. เวลาไทย และช่วงเวลาฤดูร้อนของยุโรป (UTC+2) ตรงกับ 14:00–22:30 น. เวลาไทย

### Euronext หยุดวันไหนบ้าง

ตลาดปิดวันขึ้นปีใหม่ วันศุกร์ประเสริฐ วันจันทร์อีสเตอร์ วันที่ 1 พฤษภาคม วันคริสต์มาส และวันที่ 26 ธันวาคม รวมถึงวันเสาร์และอาทิตย์

### วันคริสต์มาสอีฟและวันสิ้นปี Euronext ปิดกี่โมง

ทั้งสองวันตลาดปิดเร็ว การซื้อขายสิ้นสุดประมาณ 14:00 น. ตามเวลาปารีส

### ทำไมเวลาเปิดปิด Euronext ในประเทศของฉันเปลี่ยนไปตามช่วงของปี

ยุโรปเปลี่ยนเป็นเวลาฤดูร้อนในวันอาทิตย์สุดท้ายของเดือนมีนาคม และกลับเป็นเวลาปกติในวันอาทิตย์สุดท้ายของเดือนตุลาคม เวลาตามปารีสไม่เปลี่ยน แต่ส่วนต่างกับประเทศที่ไม่ใช้เวลาออมแสงจะเปลี่ยนไป 1 ชั่วโมง

### ตลาดปารีส อัมสเตอร์ดัม บรัสเซลส์ และลิสบอน เปิดปิดพร้อมกันหรือไม่

ซื้อขายพร้อมกันและใช้ปฏิทินวันหยุดเดียวกัน เวลาในเมืองลิสบอนช้ากว่าปารีส 1 ชั่วโมง จึงเป็น 8:00–16:30 น. ตามเวลาท้องถิ่น

### วันหยุดประจำชาติ เช่น วันบัสตีย์ ทำให้ Euronext ปิดหรือไม่

ไม่ปิด วันหยุดประจำชาติของฝรั่งเศสหรือเนเธอร์แลนด์เป็นวันซื้อขายตามปกติ ตลาดจะปิดเฉพาะวันที่อยู่ในปฏิทินของ Euronext

### ข้อมูลในหน้านี้ถูกต้องแค่ไหน

เครื่องมือคำนวณจากเวลาและปฏิทินทั่วไปของ Euronext ซึ่งไม่รวมการปิดฉุกเฉินหรือการเปลี่ยนแปลงที่ประกาศภายหลัง ควรตรวจสอบกับ[หน้าเวลาซื้อขายและวันหยุดของ Euronext](https://www.euronext.com/en/trade/trading-hours-holidays) ก่อนตัดสินใจซื้อขายจริง

## ข้อควรทราบ

เนื้อหาในหน้านี้เป็นข้อมูลทั่วไปเกี่ยวกับเวลาทำการเท่านั้น ไม่ใช่คำแนะนำการลงทุน เวลาของตลาดอื่นในไทม์ไลน์เป็นค่าโดยประมาณ ควรยืนยันกับตลาดและโบรกเกอร์ของคุณอีกครั้ง

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[{"@type":"Question","name":"Euronext เปิดปิดกี่โมงตามเวลาไทย","acceptedAnswer":{"@type":"Answer","text":"Euronext ซื้อขายต่อเนื่องเวลา 9:00–17:30 น. ตามเวลาปารีส ช่วงเวลาปกติ (UTC+1) ตรงกับ 15:00–23:30 น. เวลาไทย และช่วงเวลาฤดูร้อนของยุโรป (UTC+2) ตรงกับ 14:00–22:30 น. เวลาไทย"}},{"@type":"Question","name":"Euronext หยุดวันไหนบ้าง","acceptedAnswer":{"@type":"Answer","text":"ตลาดปิดวันขึ้นปีใหม่ วันศุกร์ประเสริฐ วันจันทร์อีสเตอร์ วันที่ 1 พฤษภาคม วันคริสต์มาส และวันที่ 26 ธันวาคม รวมถึงวันเสาร์และอาทิตย์"}},{"@type":"Question","name":"วันคริสต์มาสอีฟและวันสิ้นปี Euronext ปิดกี่โมง","acceptedAnswer":{"@type":"Answer","text":"ทั้งสองวันตลาดปิดเร็ว การซื้อขายสิ้นสุดประมาณ 14:00 น. ตามเวลาปารีส"}},{"@type":"Question","name":"ทำไมเวลาเปิดปิด Euronext ในประเทศของฉันเปลี่ยนไปตามช่วงของปี","acceptedAnswer":{"@type":"Answer","text":"ยุโรปเปลี่ยนเป็นเวลาฤดูร้อนในวันอาทิตย์สุดท้ายของเดือนมีนาคม และกลับเป็นเวลาปกติในวันอาทิตย์สุดท้ายของเดือนตุลาคม เวลาตามปารีสไม่เปลี่ยน แต่ส่วนต่างกับประเทศที่ไม่ใช้เวลาออมแสงจะเปลี่ยนไป 1 ชั่วโมง"}},{"@type":"Question","name":"ตลาดปารีส อัมสเตอร์ดัม บรัสเซลส์ และลิสบอน เปิดปิดพร้อมกันหรือไม่","acceptedAnswer":{"@type":"Answer","text":"ซื้อขายพร้อมกันและใช้ปฏิทินวันหยุดเดียวกัน เวลาในเมืองลิสบอนช้ากว่าปารีส 1 ชั่วโมง จึงเป็น 8:00–16:30 น. ตามเวลาท้องถิ่น"}},{"@type":"Question","name":"วันหยุดประจำชาติ เช่น วันบัสตีย์ ทำให้ Euronext ปิดหรือไม่","acceptedAnswer":{"@type":"Answer","text":"ไม่ปิด วันหยุดประจำชาติของฝรั่งเศสหรือเนเธอร์แลนด์เป็นวันซื้อขายตามปกติ ตลาดจะปิดเฉพาะวันที่อยู่ในปฏิทินของ Euronext"}},{"@type":"Question","name":"ข้อมูลในหน้านี้ถูกต้องแค่ไหน","acceptedAnswer":{"@type":"Answer","text":"เครื่องมือคำนวณจากเวลาและปฏิทินทั่วไปของ Euronext ซึ่งไม่รวมการปิดฉุกเฉินหรือการเปลี่ยนแปลงที่ประกาศภายหลัง ควรตรวจสอบกับหน้าเวลาซื้อขายและวันหยุดของ Euronext ก่อนตัดสินใจซื้อขายจริง"}}]}
</script>

<script>
(function () {
  'use strict';
  var PARIS = 'Europe/Paris';
  var MIN = 60000;
  var DAY = 86400000;
  function $(id) { return document.getElementById(id); }
  if (!$('euBadge') || typeof Intl === 'undefined' || !Intl.DateTimeFormat.prototype.formatToParts) { return; }

  /* ---------- time helpers ---------- */
  var fcache = {};
  function pad(n) { return (n > 9 ? '' : '0') + n; }
  function parts(ms, tz) {
    var f = fcache[tz];
    if (!f) {
      f = new Intl.DateTimeFormat('en-US', { timeZone: tz, hourCycle: 'h23', year: 'numeric', month: 'numeric', day: 'numeric', hour: 'numeric', minute: 'numeric', second: 'numeric' });
      fcache[tz] = f;
    }
    var o = {};
    f.formatToParts(new Date(ms)).forEach(function (p) {
      if (p.type !== 'literal') { o[p.type] = parseInt(p.value, 10); }
    });
    o.hour = o.hour % 24;
    return o;
  }
  function offMin(ms, tz) {
    var t = Math.floor(ms / 1000) * 1000;
    var p = parts(t, tz);
    return (Date.UTC(p.year, p.month - 1, p.day, p.hour, p.minute, p.second) - t) / MIN;
  }
  function zonedToUtc(y, m, d, h, mi, tz) {
    var g = Date.UTC(y, m - 1, d, h, mi);
    var o = offMin(g, tz);
    var r = g - o * MIN;
    var o2 = offMin(r, tz);
    if (o2 !== o) { r = g - o2 * MIN; }
    return r;
  }
  function atMin(y, m, d, min, z) { return zonedToUtc(y, m, d, Math.floor(min / 60), min % 60, z); }
  function ymd(y, m, d, add) {
    var t = new Date(Date.UTC(y, m - 1, d + add));
    return { y: t.getUTCFullYear(), m: t.getUTCMonth() + 1, d: t.getUTCDate(), w: t.getUTCDay() };
  }
  function dayNum(p) { return Date.UTC(p.year, p.month - 1, p.day) / DAY; }
  function hm(ms, tz) { var p = parts(ms, tz); return pad(p.hour) + ':' + pad(p.minute); }
  function hms(ms, tz) { var p = parts(ms, tz); return pad(p.hour) + ':' + pad(p.minute) + ':' + pad(p.second); }
  function offLabel(ms, tz) {
    var m = offMin(ms, tz);
    var a = Math.abs(m);
    var mm = a % 60;
    return 'UTC' + (m >= 0 ? '+' : '\u2212') + Math.floor(a / 60) + (mm > 0 ? ':' + pad(mm) : '');
  }
  function fmtDay(o, withWeek) {
    var opt = { day: 'numeric', month: 'long', year: 'numeric', timeZone: 'UTC' };
    if (withWeek) { opt.weekday = 'long'; }
    return new Date(Date.UTC(o.y, o.m - 1, o.d, 12)).toLocaleDateString('th-TH-u-ca-gregory', opt);
  }
  function fmtDur(ms) {
    var s = Math.max(0, Math.floor(ms / 1000));
    var d = Math.floor(s / 86400); s -= d * 86400;
    var h = Math.floor(s / 3600); s -= h * 3600;
    var m = Math.floor(s / 60); s -= m * 60;
    return (d > 0 ? d + ' วัน ' : '') + pad(h) + ':' + pad(m) + ':' + pad(s);
  }
  function minText(m) { return pad(Math.floor(m / 60)) + ':' + pad(m % 60); }
  function mk(tag, cls, text) {
    var e = document.createElement(tag);
    if (cls) { e.className = cls; }
    if (text !== undefined) { e.textContent = text; }
    return e;
  }

  /* ---------- Euronext holidays ---------- */
  var hcache = {};
  function easterSunday(y) {
    var a = y % 19, b = Math.floor(y / 100), c = y % 100;
    var d = Math.floor(b / 4), e = b % 4;
    var f = Math.floor((b + 8) / 25);
    var g = Math.floor((b - f + 1) / 3);
    var h = (19 * a + b - d - g + 15) % 30;
    var i = Math.floor(c / 4), k = c % 4;
    var l = (32 + 2 * e + 2 * i - h - k) % 7;
    var m = Math.floor((a + 11 * h + 22 * l) / 451);
    var mo = Math.floor((h + l - 7 * m + 114) / 31);
    var da = ((h + l - 7 * m + 114) % 31) + 1;
    return ymd(y, mo, da, 0);
  }
  function getHolidays(y) {
    if (hcache[y]) { return hcache[y]; }
    var list = [];
    function add(o, name, en, type) { list.push({ y: o.y, m: o.m, d: o.d, w: o.w, name: name, en: en, type: type }); }
    var e = easterSunday(y);
    add(ymd(y, 1, 1, 0), 'วันขึ้นปีใหม่', 'New Year', 'closed');
    add(ymd(e.y, e.m, e.d, -2), 'วันศุกร์ประเสริฐ (Good Friday)', 'Good Friday', 'closed');
    add(ymd(e.y, e.m, e.d, 1), 'วันจันทร์อีสเตอร์ (Easter Monday)', 'Easter Monday', 'closed');
    add(ymd(y, 5, 1, 0), 'วันแรงงาน', 'Labour Day', 'closed');
    add(ymd(y, 12, 24, 0), 'คริสต์มาสอีฟ', 'Christmas Eve', 'early');
    add(ymd(y, 12, 25, 0), 'วันคริสต์มาส', 'Christmas Day', 'closed');
    add(ymd(y, 12, 26, 0), 'บ็อกซิงเดย์ (26 ธ.ค.)', 'Boxing Day', 'closed');
    add(ymd(y, 12, 31, 0), 'วันสิ้นปี', 'New Year Eve', 'early');
    list.sort(function (a, b) { return Date.UTC(a.y, a.m - 1, a.d) - Date.UTC(b.y, b.m - 1, b.d); });
    var map = {};
    list.forEach(function (h) { map[h.y + '-' + h.m + '-' + h.d] = h; });
    hcache[y] = { list: list, map: map };
    return hcache[y];
  }
  function holidayOn(y, m, d) { return getHolidays(y).map[y + '-' + m + '-' + d] || null; }

  /* ---------- Euronext schedule (Paris time) ---------- */
  function schedule(y, m, d) {
    var w = new Date(Date.UTC(y, m - 1, d)).getUTCDay();
    var h = holidayOn(y, m, d);
    var s = { y: y, m: m, d: d, trading: true, early: false, hasTal: true, reason: '' };
    if (w === 0 || w === 6) { s.trading = false; s.reason = 'วันเสาร์–อาทิตย์'; return s; }
    if (h && h.type === 'closed') { s.trading = false; s.reason = h.name; return s; }
    s.early = !!(h && h.type === 'early');
    s.hasTal = !s.early;
    var c = s.early ? 840 : 1050;
    s.pre = atMin(y, m, d, 435, PARIS);
    s.open = atMin(y, m, d, 540, PARIS);
    s.auc = atMin(y, m, d, c, PARIS);
    s.aucEnd = atMin(y, m, d, c + 5, PARIS);
    s.talEnd = atMin(y, m, d, c + 10, PARIS);
    return s;
  }
  function nextOpen(now) {
    var p = parts(now, PARIS);
    for (var i = 0; i !== 15; i++) {
      var t = ymd(p.year, p.month, p.day, i);
      var s = schedule(t.y, t.m, t.d);
      if (s.trading && s.open > now) { return s; }
    }
    return null;
  }
  function nextHoliday(p) {
    var today = Date.UTC(p.year, p.month - 1, p.day);
    var best = null;
    [p.year, p.year + 1].forEach(function (y) {
      getHolidays(y).list.forEach(function (h) {
        if (!best && Date.UTC(h.y, h.m - 1, h.d) >= today && h.w !== 0 && h.w !== 6) { best = h; }
      });
    });
    return best;
  }
  function lastSun(y, m) { var l = ymd(y, m + 1, 0, 0); return ymd(l.y, l.m, l.d, -l.w); }

  /* ---------- state ---------- */
  var ZONES = [
    ['Asia/Jakarta', 'จาการ์ตา (WIB)'], ['Asia/Makassar', 'มากัสซาร์ (WITA)'], ['Asia/Jayapura', 'จายาปุระ (WIT)'],
    ['Asia/Bangkok', 'กรุงเทพฯ'], ['Asia/Ho_Chi_Minh', 'โฮจิมินห์'], ['Asia/Singapore', 'สิงคโปร์'],
    ['Asia/Kuala_Lumpur', 'กัวลาลัมเปอร์'], ['Asia/Manila', 'มะนิลา'], ['Asia/Hong_Kong', 'ฮ่องกง'],
    ['Asia/Tokyo', 'โตเกียว'], ['Asia/Kolkata', 'อินเดีย'], ['Asia/Dubai', 'ดูไบ'],
    ['Europe/London', 'ลอนดอน'], ['America/New_York', 'นิวยอร์ก'], ['UTC', 'UTC']
  ];
  var EX = [
    { name: 'Euronext', tz: PARIS, s: [[540, 1050]], eu: true },
    { name: 'ลอนดอน (LSE)', tz: 'Europe/London', s: [[480, 990]] },
    { name: 'NYSE / Nasdaq', tz: 'America/New_York', s: [[570, 960]] },
    { name: 'SET (ไทย)', tz: 'Asia/Bangkok', s: [[600, 750], [870, 990]] },
    { name: 'IDX (อินโดนีเซีย)', tz: 'Asia/Jakarta', s: [[540, 720], [810, 950]] }
  ];
  var CITIES = ['Europe/Paris', 'Europe/Amsterdam', 'Europe/Brussels', 'Europe/Lisbon'];
  var tz = 'Asia/Bangkok';
  var holYear = parts(Date.now(), PARIS).year;
  var viewKey = '';
  var lastPhase = null;
  var notifyOn = false;
  var markers = [];
  var markerStart = 0;

  /* ---------- timezone select ---------- */
  function initTz() {
    var sel = $('euTz');
    var dev = 'Asia/Bangkok';
    try { dev = Intl.DateTimeFormat().resolvedOptions().timeZone || dev; } catch (e) {}
    var now = Date.now();
    var values = [];
    function addOpt(v, label) {
      var o = document.createElement('option');
      o.value = v;
      o.textContent = label + ' (' + offLabel(now, v) + ')';
      sel.appendChild(o);
      values.push(v);
    }
    try { addOpt(dev, 'เขตเวลาของอุปกรณ์: ' + dev); } catch (e) { dev = 'Asia/Bangkok'; }
    ZONES.forEach(function (z) { if (z[0] !== dev) { addOpt(z[0], z[1]); } });
    var saved = null;
    try { saved = window.localStorage.getItem('euTz'); } catch (e) {}
    tz = values.indexOf(saved) !== -1 ? saved : (values.indexOf(dev) !== -1 ? dev : values[0]);
    sel.value = tz;
    sel.addEventListener('change', function () {
      tz = sel.value;
      try { window.localStorage.setItem('euTz', tz); } catch (e) {}
      renderAll();
    });
  }

  /* ---------- renderers ---------- */
  function dayTag(ms, base) {
    var d = dayNum(parts(ms, tz)) - base;
    if (d === 0) { return ''; }
    return d > 0 ? ' (+' + d + ' วัน)' : ' (\u2212' + Math.abs(d) + ' วัน)';
  }
  function renderSessions() {
    var p = parts(Date.now(), PARIS);
    var base = Date.UTC(p.year, p.month - 1, p.day) / DAY;
    $('euYourHead').textContent = 'เวลาของคุณ (' + offLabel(Date.now(), tz) + ')';
    Array.prototype.forEach.call(document.querySelectorAll('#euSessions tbody tr'), function (tr) {
      var a = atMin(p.year, p.month, p.day, parseInt(tr.getAttribute('data-s'), 10), PARIS);
      var b = atMin(p.year, p.month, p.day, parseInt(tr.getAttribute('data-e'), 10), PARIS);
      tr.lastElementChild.textContent = hm(a, tz) + dayTag(a, base) + '–' + hm(b, tz) + dayTag(b, base);
    });
  }
  function segs(ex, dayStart, now) {
    var p = parts(now, ex.tz);
    var out = [];
    [-1, 0, 1].forEach(function (add) {
      var t = ymd(p.year, p.month, p.day, add);
      if (t.w === 0 || t.w === 6) { return; }
      if (ex.eu) {
        var h = holidayOn(t.y, t.m, t.d);
        if (h && h.type === 'closed') { return; }
      }
      ex.s.forEach(function (r) {
        var a = Math.max(0, (atMin(t.y, t.m, t.d, r[0], ex.tz) - dayStart) / MIN);
        var b = Math.min(1440, (atMin(t.y, t.m, t.d, r[1], ex.tz) - dayStart) / MIN);
        if (b > a) { out.push([a, b]); }
      });
    });
    return out;
  }
  function overlap(a, b) {
    var t = 0;
    a.forEach(function (x) {
      b.forEach(function (y) {
        var e = Math.min(x[1], y[1]) - Math.max(x[0], y[0]);
        if (e > 0) { t += e; }
      });
    });
    return Math.round(t);
  }
  function ovText(m) {
    if (m === 0) { return 'ไม่ทับซ้อนกับ Euronext'; }
    var h = Math.floor(m / 60), r = m % 60;
    return 'ทับซ้อน Euronext ' + ((h > 0 ? h + ' ชม. ' : '') + (r > 0 ? r + ' นาที' : '')).trim();
  }
  function renderTimeline() {
    var box = $('euTl');
    box.textContent = '';
    markers = [];
    var now = Date.now();
    var vp = parts(now, tz);
    markerStart = zonedToUtc(vp.year, vp.month, vp.day, 0, 0, tz);
    var eu = segs(EX[0], markerStart, now);
    var axisRow = mk('div', 'eu-tlrow');
    axisRow.appendChild(mk('div'));
    var axis = mk('div', 'eu-axis');
    [0, 3, 6, 9, 12, 15, 18, 21, 24].forEach(function (h) {
      var sp = mk('span', '', pad(h));
      sp.style.left = (h / 24 * 100) + '%';
      axis.appendChild(sp);
    });
    axisRow.appendChild(axis);
    box.appendChild(axisRow);
    EX.forEach(function (ex, i) {
      var sg = i === 0 ? eu : segs(ex, markerStart, now);
      var row = mk('div', 'eu-tlrow');
      var lab = mk('div', 'eu-tllab');
      lab.appendChild(mk('strong', '', ex.name));
      var info;
      if (sg.length === 0) { info = 'ไม่มีช่วงซื้อขายในวันนี้'; }
      else if (i === 0) { info = sg.map(function (r) { return minText(r[0]) + '–' + minText(r[1]); }).join(', '); }
      else { info = ovText(overlap(eu, sg)); }
      lab.appendChild(mk('small', '', info));
      row.appendChild(lab);
      var track = mk('div', 'eu-track');
      sg.forEach(function (r) {
        var b = mk('div', 'eu-seg' + (i === 0 ? ' eu-seg-eu' : ''));
        b.style.left = (r[0] / 14.4) + '%';
        b.style.width = ((r[1] - r[0]) / 14.4) + '%';
        b.title = minText(r[0]) + '–' + minText(r[1]);
        track.appendChild(b);
      });
      var now1 = mk('div', 'eu-now');
      markers.push(now1);
      track.appendChild(now1);
      row.appendChild(track);
      box.appendChild(row);
    });
    moveMarkers(now);
  }
  function moveMarkers(now) {
    var pct = (now - markerStart) / MIN / 14.4;
    markers.forEach(function (el) {
      el.style.left = pct + '%';
      el.style.display = (pct >= 0 && 100 >= pct) ? '' : 'none';
    });
  }
  function renderHol() {
    var tb = $('euHol');
    tb.textContent = '';
    getHolidays(holYear).list.forEach(function (h) {
      var wk = h.w === 0 || h.w === 6;
      var tr = document.createElement('tr');
      tr.appendChild(mk('td', '', fmtDay(h, true)));
      tr.appendChild(mk('td', 'eu-wrap', h.name));
      tr.appendChild(mk('td', 'eu-wrap', wk ? 'ตรงกับวันหยุดสุดสัปดาห์ (ไม่มีผลเพิ่มเติม)' : (h.type === 'early' ? 'ปิดเร็ว ประมาณ 14:00 น. (เวลาปารีส)' : 'ปิดทั้งวัน')));
      tb.appendChild(tr);
    });
    var yb = $('euYears');
    yb.textContent = '';
    var cy = parts(Date.now(), PARIS).year;
    [cy, cy + 1].forEach(function (y) {
      var b = mk('button', '', String(y));
      b.type = 'button';
      b.setAttribute('aria-pressed', y === holYear ? 'true' : 'false');
      b.addEventListener('click', function () { holYear = y; renderHol(); });
      yb.appendChild(b);
    });
  }
  function renderDst() {
    var now = Date.now();
    var p = parts(now, PARIS);
    var a = lastSun(p.year, 3), b = lastSun(p.year, 10);
    var diff = (offMin(now, tz) - offMin(now, PARIS)) / 60;
    var rel = diff === 0 ? 'เท่ากับเวลาปารีส' : (diff > 0 ? 'เร็วกว่าปารีส ' + diff + ' ชั่วโมง' : 'ช้ากว่าปารีส ' + Math.abs(diff) + ' ชั่วโมง');
    $('euDst').textContent = 'ปี ' + p.year + ': ยุโรปเริ่มเวลาฤดูร้อน (CEST, UTC+2) ใน' + fmtDay(a, true) + ' และกลับเป็นเวลาปกติ (CET, UTC+1) ใน' + fmtDay(b, true) + ' ขณะนี้ปารีสใช้ ' + offLabel(now, PARIS) + ' เวลาของคุณคือ ' + offLabel(now, tz) + ' ซึ่ง' + rel;
  }
  function renderAll() {
    renderSessions();
    renderTimeline();
    renderHol();
    renderDst();
    tick();
  }

  /* ---------- live status ---------- */
  function whenText(ms) {
    var a = parts(ms, tz);
    var diff = dayNum(a) - dayNum(parts(Date.now(), tz));
    var t = hm(ms, tz) + ' น.';
    if (diff === 0) { return 'วันนี้ ' + t; }
    if (diff === 1) { return 'พรุ่งนี้ ' + t; }
    return fmtDay({ y: a.year, m: a.month, d: a.day }, true) + ' ' + t;
  }
  function notify(text) {
    if (!notifyOn) { return; }
    try { new Notification('Euronext', { body: text }); } catch (e) {}
  }
  function tick() {
    var now = Date.now();
    var p = parts(now, PARIS);
    var s = schedule(p.year, p.month, p.day);
    var phase = 'closed';
    if (s.trading) {
      if (now >= s.pre && s.open > now) { phase = 'pre'; }
      else if (now >= s.open && s.auc > now) { phase = 'open'; }
      else if (now >= s.auc && s.aucEnd > now) { phase = 'auction'; }
      else if (s.hasTal && now >= s.aucEnd && s.talEnd > now) { phase = 'tal'; }
    }
    var badge = 'ปิดทำการ', cls = 'eu-b-closed', sub = '', target = 0, label = '';
    var nx = null;
    if (phase === 'open') {
      badge = 'เปิดซื้อขาย'; cls = 'eu-b-open';
      sub = 'ซื้อขายต่อเนื่องถึง ' + whenText(s.auc) + (s.early ? ' (วันนี้ปิดเร็ว)' : '');
      target = s.auc; label = 'ปิดซื้อขายต่อเนื่องในอีก';
    } else if (phase === 'pre') {
      badge = 'ก่อนเปิดตลาด (Pre-open)'; cls = 'eu-b-warn';
      sub = 'รับคำสั่งล่วงหน้า ซื้อขายต่อเนื่องเริ่ม ' + whenText(s.open);
      target = s.open; label = 'เปิดซื้อขายต่อเนื่องในอีก';
    } else if (phase === 'auction') {
      badge = 'ประมูลปิดตลาด (Closing auction)'; cls = 'eu-b-warn';
      sub = 'ช่วงกำหนดราคาปิดของวัน ไม่ใช่การซื้อขายต่อเนื่อง';
      target = s.aucEnd; label = 'จบการประมูลปิดตลาดในอีก';
    } else if (phase === 'tal') {
      badge = 'Trading at last'; cls = 'eu-b-warn';
      sub = 'ซื้อขายได้เฉพาะที่ราคาปิดของวัน';
      target = s.talEnd; label = 'จบช่วง Trading at last ในอีก';
    } else {
      nx = nextOpen(now);
      if (!s.trading) { sub = 'วันนี้ตลาดปิดทำการ: ' + s.reason; }
      else if (now >= (s.hasTal ? s.talEnd : s.aucEnd)) { sub = 'ตลาดปิดแล้วสำหรับวันนี้ (ตามเวลาปารีส)'; }
      else { sub = 'ยังไม่ถึงเวลาเปิดตลาดของวันนี้'; }
      if (nx) { target = nx.open; label = 'เปิดซื้อขายต่อเนื่องถัดไปในอีก'; }
    }
    var bEl = $('euBadge');
    if (bEl.textContent !== badge) { bEl.textContent = badge; }
    bEl.className = 'eu-badge ' + cls;
    $('euSub').textContent = sub;
    $('euCountLabel').textContent = label || 'นับถอยหลัง';
    $('euCount').textContent = target ? fmtDur(target - now) : '--:--:--';
    $('euNext').textContent = nx ? 'เปิดครั้งถัดไป: ' + whenText(nx.open) + ' (ตามเขตเวลาที่คุณเลือก)' : '';
    $('euNowLocal').textContent = 'เวลาของคุณ ' + hms(now, tz) + ' (' + offLabel(now, tz) + ') | ปารีส ' + hm(now, PARIS);
    CITIES.forEach(function (z, i) { $('euC' + i).textContent = hms(now, z); });
    moveMarkers(now);
    var nh = nextHoliday(p);
    if (nh) {
      var days = Math.round((Date.UTC(nh.y, nh.m - 1, nh.d) - Date.UTC(p.year, p.month - 1, p.day)) / DAY);
      $('euNextHol').textContent = 'วันหยุดหรือวันปิดเร็วถัดไป: ' + nh.name + ' ' + fmtDay(nh, true) + (days === 0 ? ' (วันนี้)' : ' (อีก ' + days + ' วัน)');
    }
    var vk = parts(now, tz).day + '|' + p.day;
    if (vk !== viewKey) {
      var first = viewKey === '';
      viewKey = vk;
      if (!first) { renderSessions(); renderTimeline(); renderDst(); }
    }
    if (lastPhase !== null && lastPhase !== phase) {
      if (phase === 'open') { notify('Euronext เปิดซื้อขายต่อเนื่องแล้ว'); }
      else if (phase === 'pre') { notify('Euronext เริ่มช่วงก่อนเปิดตลาด'); }
      else if (phase === 'auction') { notify('Euronext เข้าสู่ช่วงประมูลปิดตลาด'); }
      else if (phase === 'closed') { notify('Euronext ปิดทำการแล้ว'); }
    }
    lastPhase = phase;
  }

  /* ---------- actions ---------- */
  function setNotifyLabel() {
    $('euNotify').textContent = notifyOn ? 'ปิดการแจ้งเตือน' : 'แจ้งเตือนเมื่อเปิด/ปิด';
    $('euNotify').setAttribute('aria-pressed', notifyOn ? 'true' : 'false');
  }
  $('euNotify').addEventListener('click', function () {
    var msg = $('euMsg');
    if (notifyOn) { notifyOn = false; setNotifyLabel(); msg.textContent = 'ปิดการแจ้งเตือนแล้ว'; return; }
    if (typeof Notification === 'undefined') { msg.textContent = 'เบราว์เซอร์นี้ไม่รองรับการแจ้งเตือน'; return; }
    var done = function (r) {
      if (r === 'granted') {
        notifyOn = true; setNotifyLabel();
        msg.textContent = 'เปิดการแจ้งเตือนแล้ว โปรดเปิดแท็บนี้ค้างไว้เพื่อรับการแจ้งเตือน';
      } else {
        msg.textContent = 'ยังไม่ได้รับอนุญาตให้แจ้งเตือน โปรดอนุญาตในการตั้งค่าเบราว์เซอร์';
      }
    };
    try {
      var r = Notification.requestPermission(done);
      if (r && typeof r.then === 'function') { r.then(done); }
    } catch (e) { msg.textContent = 'ไม่สามารถเปิดการแจ้งเตือนได้'; }
  });
  function icsDate(o) { return o.y + pad(o.m) + pad(o.d); }
  $('euIcs').addEventListener('click', function () {
    var cy = parts(Date.now(), PARIS).year;
    var stamp = new Date().toISOString().replace(/[-:]/g, '').replace(/\.\d+/, '');
    var L = ['BEGIN:VCALENDAR', 'VERSION:2.0', 'PRODID:-//Euronext Hours//TH', 'CALSCALE:GREGORIAN', 'X-WR-CALNAME:Euronext holidays'];
    [cy, cy + 1].forEach(function (y) {
      getHolidays(y).list.forEach(function (h) {
        var n = ymd(h.y, h.m, h.d, 1);
        L.push('BEGIN:VEVENT', 'UID:euronext-' + icsDate(h) + '@euronext-hours', 'DTSTAMP:' + stamp,
          'DTSTART;VALUE=DATE:' + icsDate(h), 'DTEND;VALUE=DATE:' + icsDate(n),
          'SUMMARY:Euronext ' + (h.type === 'early' ? 'early close about 14:00 CET' : 'closed') + ' - ' + h.en, 'END:VEVENT');
      });
    });
    L.push('END:VCALENDAR');
    var blob = new Blob([L.join('\r\n')], { type: 'text/calendar;charset=utf-8' });
    var a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    a.download = 'euronext-holidays.ics';
    document.body.appendChild(a);
    a.click();
    setTimeout(function () { document.body.removeChild(a); URL.revokeObjectURL(a.href); }, 500);
    $('euMsg').textContent = 'ดาวน์โหลดไฟล์ปฏิทินแล้ว ครอบคลุมปี ' + cy + ' และ ' + (cy + 1);
  });

  initTz();
  renderAll();
  setInterval(tick, 1000);
})();
</script>