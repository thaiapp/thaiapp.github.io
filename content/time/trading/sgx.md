---
title: เวลาเปิดปิด ตลาดหลักทรัพย์สิงคโปร์ ออนไลน์ ฟรี
h1: เวลาเปิดปิด ตลาดหลักทรัพย์สิงคโปร์
description: 'ดูเวลาเปิดปิดตลาดหลักทรัพย์สิงคโปร์ (SGX) ล่าสุด เช็กสถานะเปิดอยู่ตอนนี้ นับถอยหลังเปิดปิด ช่วงพักเที่ยง วันหยุดและครึ่งวัน แปลงเป็นเวลาของคุณได้ทันที ฟรี'
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-01T08:52:00+07:00'
weight: 187
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิด ตลาดหลักทรัพย์สิงคโปร์
- เวลาเปิดปิด ตลาดหลักทรัพย์สิงคโปร์ ออนไลน์
- เวลาและนาฬิกา
---

ตลาดหลักทรัพย์สิงคโปร์ (SGX) เปิดทำการวันจันทร์–ศุกร์ ภาคเช้า 09:00–12:00 และภาคบ่าย 13:00–17:00 ตามเวลาสิงคโปร์ (UTC+8) เวลาประเทศไทยและอินโดนีเซียช่วงตะวันตก (WIB) ช้ากว่าสิงคโปร์ 1 ชั่วโมง จึงเป็น 08:00–11:00 และ 12:00–16:00 เครื่องมือด้านล่างบอกสถานะตลาด ณ ขณะนี้ และแปลงทุกช่วงเวลาเป็นเขตเวลาของคุณโดยอัตโนมัติ

<style>
.sgxt{max-width:760px;margin:1.2rem auto;font-family:inherit;line-height:1.5}
.sgxt *{box-sizing:border-box}
.sgxt-card{border:1px solid rgba(128,128,128,.35);border-radius:14px;padding:1.2rem 1rem;text-align:center}
.sgxt-badge{display:inline-block;padding:.3rem .9rem;border-radius:999px;font-weight:700;font-size:1.05rem;background:rgba(128,128,128,.2)}
.sgxt-badge.is-open{background:#1e8e3e;color:#fff}
.sgxt-badge.is-pre,.sgxt-badge.is-closing,.sgxt-badge.is-tac{background:#f29900;color:#fff}
.sgxt-badge.is-break{background:#1a73e8;color:#fff}
.sgxt-badge.is-closed{background:#c5221f;color:#fff}
.sgxt-sub{margin-top:.8rem;font-size:.95rem;opacity:.8}
.sgxt-count{font-size:2.6rem;font-weight:700;font-variant-numeric:tabular-nums;letter-spacing:.02em}
.sgxt-note{margin-top:.4rem;font-size:.9rem;opacity:.75;min-height:1.3em}
.sgxt-clocks{display:flex;gap:.8rem;margin-top:.8rem;flex-wrap:wrap}
.sgxt-clock{flex:1 1 220px;border:1px solid rgba(128,128,128,.35);border-radius:12px;padding:.7rem 1rem;text-align:center}
.sgxt-clock b{display:block;font-size:1.6rem;font-variant-numeric:tabular-nums}
.sgxt-clock span{font-size:.85rem;opacity:.75}
.sgxt-ctl{margin-top:.8rem;display:flex;gap:.6rem;flex-wrap:wrap;align-items:center}
.sgxt-ctl select,.sgxt-ctl button{padding:.45rem .7rem;border-radius:8px;border:1px solid rgba(128,128,128,.5);background:transparent;color:inherit;font:inherit;cursor:pointer}
.sgxt-tbl{width:100%;border-collapse:collapse;margin:.8rem 0;font-size:.95rem}
.sgxt-tbl th,.sgxt-tbl td{border:1px solid rgba(128,128,128,.35);padding:.45rem .6rem;text-align:left;vertical-align:top}
.sgxt-tbl tr.is-now td{background:rgba(30,142,62,.18);font-weight:700}
.sgxt-tbl tr.is-past td{opacity:.5;text-decoration:line-through}
.sgxt-tbl tr.is-next td{background:rgba(242,153,0,.2);font-weight:700}
</style>
<div class="sgxt" id="sgxt">
<div class="sgxt-card" aria-live="polite">
<span class="sgxt-badge" id="sgxt-status">กำลังโหลด…</span>
<div class="sgxt-sub" id="sgxt-label">&nbsp;</div>
<div class="sgxt-count" id="sgxt-count">--:--:--</div>
<div class="sgxt-note" id="sgxt-note"></div>
</div>
<div class="sgxt-clocks">
<div class="sgxt-clock"><span>เวลาสิงคโปร์ (SGT, UTC+8)</span><b id="sgxt-sgtime">--:--:--</b></div>
<div class="sgxt-clock"><span>เวลาของคุณ <em id="sgxt-tzname"></em></span><b id="sgxt-mytime">--:--:--</b></div>
</div>
<div class="sgxt-ctl">
<label for="sgxt-tz">เขตเวลาของคุณ:</label>
<select id="sgxt-tz">
<option value="auto">อัตโนมัติ (ตามอุปกรณ์)</option>
<option value="Asia/Bangkok">ไทย / เวียดนาม (UTC+7)</option>
<option value="Asia/Jakarta">อินโดนีเซีย WIB (UTC+7)</option>
<option value="Asia/Singapore">สิงคโปร์ / มาเลเซีย (UTC+8)</option>
<option value="Asia/Hong_Kong">ฮ่องกง (UTC+8)</option>
<option value="Asia/Tokyo">ญี่ปุ่น (UTC+9)</option>
<option value="Australia/Sydney">ซิดนีย์</option>
<option value="Europe/London">ลอนดอน</option>
<option value="America/New_York">นิวยอร์ก</option>
</select>
<button type="button" id="sgxt-ics">ดาวน์โหลดวันหยุดเข้าปฏิทิน (.ics)</button>
</div>
</div>

## วิธีใช้งาน

1. **ดูสถานะทันที** – ป้ายสีด้านบนบอกว่าตลาด SGX เปิดอยู่ พักเที่ยง ช่วงปิดตลาด หรือปิดทำการ พร้อมตัวนับถอยหลังไปยังเหตุการณ์ถัดไป เช่น เปิดภาคบ่ายหรือตลาดปิด
2. **เลือกเขตเวลา** – ค่าเริ่มต้นคือ "อัตโนมัติ" ซึ่งใช้เขตเวลาของอุปกรณ์ หากต้องการดูเวลาของที่อื่น ให้เลือกจากรายการ ตารางช่วงซื้อขายด้านล่างจะแปลงใหม่ทันที หากข้ามวันจะมีข้อความ (+1 วัน) หรือ (-1 วัน) กำกับ
3. **อ่านตารางช่วงซื้อขาย** – แถวที่ไฮไลต์สีเขียวคือช่วงที่กำลังเกิดขึ้นตอนนี้ ใช้วางแผนส่งคำสั่งซื้อขายให้ตรงเฟส
4. **เช็กวันหยุดและวันปิดครึ่งวัน** – ตารางวันหยุดไฮไลต์วันหยุดถัดไปให้ และวันที่ผ่านไปแล้วจะขีดฆ่า กดปุ่ม "ดาวน์โหลดวันหยุดเข้าปฏิทิน" เพื่อนำวันหยุดที่ยังไม่ถึงไปใส่ปฏิทินในมือถือหรือคอมพิวเตอร์
5. **ตรวจกับโบรกเกอร์เสมอ** – โบรกเกอร์ของคุณอาจเปิดให้ส่งคำสั่งเฉพาะบางช่วง และตลาดอาจปิดกะทันหันโดยไม่มีกำหนดล่วงหน้า

## ช่วงซื้อขายของ SGX

ตารางนี้ใช้กับวันทำการปกติ ส่วนวันปิดครึ่งวันให้ดูหัวข้อถัดไป

<table class="sgxt-tbl" id="sgxt-sessions">
<thead><tr><th>ช่วง</th><th>เวลาสิงคโปร์ (SGT)</th><th>เวลาของคุณ <span id="sgxt-tz2"></span></th></tr></thead>
<tbody>
<tr data-seg="pre" data-a="510" data-b="540"><td>ก่อนเปิดตลาด (Pre-Open และ Non-Cancel)</td><td>08:30 – 09:00</td><td class="sgxt-loc"></td></tr>
<tr data-seg="open" data-a="540" data-b="720"><td>ซื้อขายภาคเช้า (Trading)</td><td>09:00 – 12:00</td><td class="sgxt-loc"></td></tr>
<tr data-seg="break" data-a="720" data-b="780"><td>พักเที่ยง (Mid-Day Break)</td><td>12:00 – 13:00</td><td class="sgxt-loc"></td></tr>
<tr data-seg="open" data-a="780" data-b="1020"><td>ซื้อขายภาคบ่าย (Trading)</td><td>13:00 – 17:00</td><td class="sgxt-loc"></td></tr>
<tr data-seg="closing" data-a="1020" data-b="1026"><td>ช่วงปิดตลาด (Pre-Close และ Non-Cancel)</td><td>17:00 – 17:06</td><td class="sgxt-loc"></td></tr>
<tr data-seg="tac" data-a="1026" data-b="1036"><td>ซื้อขายที่ราคาปิด (Trade at Close)</td><td>17:06 – 17:16</td><td class="sgxt-loc"></td></tr>
</tbody>
</table>

หมายเหตุ: ช่วงสุ่มปิดของ Pre-Open และ Pre-Close จะจบแบบสุ่มภายในนาทีสุดท้ายของช่วงนั้น ตารางจึงแสดงเป็นเวลาโดยประมาณ SGX ไม่มีช่วงซื้อขายก่อนตลาดเปิด (Pre-Market) และไม่มีเวลาออมแสง จึงใช้เวลาเดิมตลอดปี

## วันหยุดและวันปิดครึ่งวัน SGX ปี 2026

วันปิดครึ่งวัน (ตัวอักษร ½ ในตาราง) ตลาดซื้อขายตามปกติ 09:00–12:00 แล้วเข้าช่วงปิดตลาดทันที ไม่มีภาคบ่าย โดย Trade at Close อยู่ที่ 12:06–12:16 ตารางด้านล่างเป็นรายการสำคัญที่ตรวจสอบแล้ว โปรดเทียบกับปฏิทินทางการของ SGX ก่อนตัดสินใจซื้อขายทุกครั้ง

<table class="sgxt-tbl" id="sgxt-hol">
<thead><tr><th>วันที่</th><th>วัน</th><th>สถานะ</th></tr></thead>
<tbody>
<tr data-date="2026-01-01" data-type="c"><td>1 ม.ค. 2026 (พฤหัสบดี)</td><td>วันขึ้นปีใหม่</td><td>ปิดทั้งวัน</td></tr>
<tr data-date="2026-02-16" data-type="h"><td>16 ก.พ. 2026 (จันทร์)</td><td>วันก่อนตรุษจีน</td><td>½ ปิดครึ่งวัน</td></tr>
<tr data-date="2026-02-17" data-type="c"><td>17 ก.พ. 2026 (อังคาร)</td><td>วันตรุษจีน</td><td>ปิดทั้งวัน</td></tr>
<tr data-date="2026-02-18" data-type="c"><td>18 ก.พ. 2026 (พุธ)</td><td>วันตรุษจีนวันที่ 2</td><td>ปิดทั้งวัน</td></tr>
<tr data-date="2026-08-10" data-type="c"><td>10 ส.ค. 2026 (จันทร์)</td><td>วันชาติสิงคโปร์ (ชดเชย)</td><td>ปิดทั้งวัน</td></tr>
<tr data-date="2026-11-09" data-type="c"><td>9 พ.ย. 2026 (จันทร์)</td><td>วันดีปาวลี (ชดเชย)</td><td>ปิดทั้งวัน</td></tr>
<tr data-date="2026-12-24" data-type="h"><td>24 ธ.ค. 2026 (พฤหัสบดี)</td><td>วันคริสต์มาสอีฟ</td><td>½ ปิดครึ่งวัน</td></tr>
<tr data-date="2026-12-25" data-type="c"><td>25 ธ.ค. 2026 (ศุกร์)</td><td>วันคริสต์มาส</td><td>ปิดทั้งวัน</td></tr>
<tr data-date="2026-12-31" data-type="h"><td>31 ธ.ค. 2026 (พฤหัสบดี)</td><td>วันสิ้นปี</td><td>½ ปิดครึ่งวัน</td></tr>
</tbody>
</table>

<p id="sgxt-nexthol"></p>

## ศัพท์ที่ควรรู้

- **SGX (Singapore Exchange)** – ตลาดหลักทรัพย์สิงคโปร์ ศูนย์กลางซื้อขายหุ้น ETF REIT และอนุพันธ์ของสิงคโปร์
- **SGT (Singapore Standard Time)** – เวลามาตรฐานสิงคโปร์ UTC+8 ไม่ใช้เวลาออมแสง
- **Pre-Open** – ช่วงก่อนเปิดตลาด ผู้ซื้อขายส่งหรือแก้ไขคำสั่งได้ แต่ยังไม่มีการจับคู่ซื้อขาย ระบบคำนวณราคาเปิดจากคำสั่งที่รวบรวมไว้
- **Non-Cancel** – ช่วงสั้น ๆ ก่อนเปิดหรือปิดรอบ ห้ามยกเลิกหรือแก้ไขคำสั่ง
- **Trading (Continuous Trading)** – ช่วงซื้อขายต่อเนื่อง คำสั่งซื้อและขายถูกจับคู่ทันทีเมื่อราคาตรงกัน
- **Mid-Day Break** – พักเที่ยง ตลาดหยุดจับคู่ 12:00–13:00 (SGT) ก่อนกลับมาซื้อขายภาคบ่าย
- **Pre-Close** – ช่วงรวบรวมคำสั่งก่อนปิดตลาด เพื่อหาราคาปิดของวัน
- **Trade at Close (TAC)** – ช่วงหลังได้ราคาปิดแล้ว ซื้อขายต่อได้เฉพาะที่ราคาปิดนั้น
- **Close** – เวลาที่ตลาดปิดการซื้อขายของวันอย่างเป็นทางการ
- **Half-Day (ปิดครึ่งวัน)** – วันก่อนวันหยุดใหญ่ที่ตลาดเปิดเฉพาะภาคเช้า
- **Market Holiday (วันหยุดตลาด)** – วันที่ตลาดปิดทั้งวัน ซึ่งมักตรงกับวันหยุดราชการของสิงคโปร์ และมีวันชดเชยเมื่อวันหยุดตรงกับวันอาทิตย์
- **สัญญาซื้อขายล่วงหน้า (Futures)** – อนุพันธ์ของ SGX บางรายการมีเวลาซื้อขายต่างจากหุ้น ควรดูรายละเอียดสัญญาแต่ละตัว
- **เซสชันของโบรกเกอร์** – ช่วงที่โบรกเกอร์ของคุณเปิดรับคำสั่งจริง ซึ่งอาจแคบกว่าเวลาของตลาด

## คำถามที่พบบ่อย

### ตลาดหุ้นสิงคโปร์เปิดกี่โมงตามเวลาไทย

ตลาด SGX ซื้อขายวันจันทร์–ศุกร์ ภาคเช้า 08:00–11:00 และภาคบ่าย 12:00–16:00 ตามเวลาประเทศไทย (UTC+7) ซึ่งตรงกับ 09:00–12:00 และ 13:00–17:00 ตามเวลาสิงคโปร์

### SGX พักเที่ยงกี่โมง

SGX พักเที่ยง 12:00–13:00 ตามเวลาสิงคโปร์ หรือ 11:00–12:00 ตามเวลาไทย ในช่วงนี้ไม่มีการจับคู่ซื้อขาย

### SGX ใช้เวลาออมแสงหรือไม่

ไม่ใช้ สิงคโปร์ใช้เวลา UTC+8 ตลอดปี เวลาเปิดปิดจึงคงที่ แต่เวลาในประเทศอื่นที่ใช้ออมแสงอาจขยับไป 1 ชั่วโมงในบางช่วงของปี

### วันหยุดครึ่งวันของ SGX คือวันไหน

โดยทั่วไปคือวันก่อนตรุษจีน คริสต์มาสอีฟ และวันสิ้นปี เมื่อวันเหล่านั้นตรงกับวันทำการ ตลาดเปิด 09:00–12:00 แล้วปิดรอบ Trade at Close ที่ 12:16

<p><small>ข้อมูลอ้างอิงจากตารางเฟสตลาดของ SGX และปฏิทินวันหยุดของตลาด ใช้เพื่อประกอบการวางแผนเท่านั้น การปิดตลาดกะทันหันหรือประกาศเปลี่ยนแปลงไม่ถูกรวมอยู่ในเครื่องมือนี้ กรุณาตรวจสอบประกาศทางการของ SGX และโบรกเกอร์ก่อนซื้อขาย ข้อมูลนี้ไม่ใช่คำแนะนำการลงทุน</small></p>

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[
{"@type":"Question","name":"ตลาดหุ้นสิงคโปร์เปิดกี่โมงตามเวลาไทย","acceptedAnswer":{"@type":"Answer","text":"ตลาด SGX ซื้อขายวันจันทร์ถึงศุกร์ ภาคเช้า 08:00-11:00 และภาคบ่าย 12:00-16:00 ตามเวลาประเทศไทย (UTC+7) ซึ่งตรงกับ 09:00-12:00 และ 13:00-17:00 ตามเวลาสิงคโปร์"}},
{"@type":"Question","name":"SGX พักเที่ยงกี่โมง","acceptedAnswer":{"@type":"Answer","text":"SGX พักเที่ยง 12:00-13:00 ตามเวลาสิงคโปร์ หรือ 11:00-12:00 ตามเวลาไทย ในช่วงนี้ไม่มีการจับคู่ซื้อขาย"}},
{"@type":"Question","name":"SGX ใช้เวลาออมแสงหรือไม่","acceptedAnswer":{"@type":"Answer","text":"ไม่ใช้ สิงคโปร์ใช้เวลา UTC+8 ตลอดปี เวลาเปิดปิดของตลาดจึงคงที่"}}
]}
</script>
<script>
(function () {
  'use strict';
  try {
    var OFFSET = 28800000;
    var DAY = 86400000;
    var HOL = [
      ['2026-01-01', 'c', 'วันขึ้นปีใหม่'],
      ['2026-02-16', 'h', 'วันก่อนตรุษจีน'],
      ['2026-02-17', 'c', 'วันตรุษจีน'],
      ['2026-02-18', 'c', 'วันตรุษจีนวันที่ 2'],
      ['2026-08-10', 'c', 'วันชาติสิงคโปร์ (ชดเชย)'],
      ['2026-11-09', 'c', 'วันดีปาวลี (ชดเชย)'],
      ['2026-12-24', 'h', 'วันคริสต์มาสอีฟ'],
      ['2026-12-25', 'c', 'วันคริสต์มาส'],
      ['2026-12-31', 'h', 'วันสิ้นปี']
    ];
    var $ = function (id) { return document.getElementById(id); };
    function p2(n) { return (n > 9 ? '' : '0') + n; }
    function keyOf(d) { return d.getUTCFullYear() + '-' + p2(d.getUTCMonth() + 1) + '-' + p2(d.getUTCDate()); }
    function sgNow() { return new Date(Date.now() + OFFSET); }
    function holOf(k) {
      var r = null;
      HOL.forEach(function (h) { if (h[0] === k) { r = h; } });
      return r;
    }
    function isTradingDay(d) {
      if ([0, 6].indexOf(d.getUTCDay()) !== -1) { return false; }
      var h = holOf(keyOf(d));
      return !(h !== null && h[1] === 'c');
    }
    function segsFor(k) {
      var h = holOf(k);
      if (h !== null && h[1] === 'h') {
        return [[510, 540, 'pre'], [540, 720, 'open'], [720, 726, 'closing'], [726, 736, 'tac']];
      }
      return [[510, 540, 'pre'], [540, 720, 'open'], [720, 780, 'break'], [780, 1020, 'open'], [1020, 1026, 'closing'], [1026, 1036, 'tac']];
    }
    function fmt(total) {
      var s = Math.max(0, Math.floor(total));
      var d = Math.floor(s / 86400);
      var h = Math.floor((s % 86400) / 3600);
      var m = Math.floor((s % 3600) / 60);
      var x = s % 60;
      return (d > 0 ? d + ' วัน ' : '') + p2(h) + ':' + p2(m) + ':' + p2(x);
    }
    var TEXT = {
      open: ['เปิดซื้อขาย', 'ช่วงซื้อขายนี้สิ้นสุดใน'],
      pre: ['ก่อนเปิดตลาด (Pre-Open)', 'เปิดซื้อขายใน'],
      break: ['พักเที่ยง', 'เปิดภาคบ่ายใน'],
      closing: ['ช่วงปิดตลาด (Closing)', 'ตลาดปิดใน'],
      tac: ['Trade at Close', 'ตลาดปิดใน'],
      closed: ['ปิดทำการ', 'เปิดครั้งถัดไปใน']
    };
    function tzName() {
      var v = $('sgxt-tz').value;
      if (v === 'auto') {
        try { return Intl.DateTimeFormat().resolvedOptions().timeZone || 'Asia/Bangkok'; } catch (e) { return 'Asia/Bangkok'; }
      }
      return v;
    }
    function conv(mins, tz, base) {
      var inst = Date.UTC(base.getUTCFullYear(), base.getUTCMonth(), base.getUTCDate(), Math.floor(mins / 60), mins % 60) - OFFSET;
      var f = new Intl.DateTimeFormat('en-GB', { timeZone: tz, hour: '2-digit', minute: '2-digit', hour12: false, year: 'numeric', month: '2-digit', day: '2-digit' });
      var parts = {};
      f.formatToParts(new Date(inst)).forEach(function (x) { parts[x.type] = x.value; });
      var hh = parts.hour === '24' ? '00' : parts.hour;
      var delta = Math.round((Date.UTC(+parts.year, +parts.month - 1, +parts.day) - Date.UTC(base.getUTCFullYear(), base.getUTCMonth(), base.getUTCDate())) / DAY);
      return hh + ':' + parts.minute + (delta !== 0 ? ' (' + (delta > 0 ? '+' : '') + delta + ' วัน)' : '');
    }
    function clockIn(tz) {
      var t = new Intl.DateTimeFormat('en-GB', { timeZone: tz, hour: '2-digit', minute: '2-digit', second: '2-digit', hour12: false }).format(new Date());
      return t.indexOf('24') === 0 ? '00' + t.slice(2) : t;
    }
    function tick() {
      var n = sgNow();
      var k = keyOf(n);
      var sec = n.getUTCHours() * 3600 + n.getUTCMinutes() * 60 + n.getUTCSeconds();
      var trading = isTradingDay(n);
      var state = 'closed';
      var target = 0;
      var note = '';
      if (trading) {
        segsFor(k).forEach(function (s) {
          if (sec >= s[0] * 60 && s[1] * 60 > sec) { state = s[2]; target = s[1] * 60 - sec; }
        });
        if (state === 'pre') { target = 540 * 60 - sec; }
        if (state === 'closing' || state === 'tac') {
          var segs = segsFor(k);
          target = segs[segs.length - 1][1] * 60 - sec;
        }
        var hh = holOf(k);
        if (hh !== null && hh[1] === 'h') { note = 'วันนี้ปิดครึ่งวัน: ' + hh[2]; }
      }
      if (state === 'closed') {
        var diff = -1;
        if (trading) {
          if (510 * 60 > sec) { diff = 540 * 60 - sec; note = 'ยังไม่ถึงเวลาเปิดของวันนี้'; }
        }
        if (0 > diff) {
          for (var i = 1; i > 0 && 15 > i; i++) {
            var d = new Date(n.getTime() + i * DAY);
            if (isTradingDay(d)) { diff = i * 86400 - sec + 540 * 60; break; }
          }
          var h0 = holOf(k);
          if (trading) { note = 'ตลาดปิดแล้วสำหรับวันนี้'; }
          else if (h0 !== null) { note = 'วันหยุดตลาด: ' + h0[2]; }
          else { note = 'วันเสาร์–อาทิตย์ ตลาดปิด'; }
        }
        target = diff;
      }
      var badge = $('sgxt-status');
      badge.textContent = TEXT[state][0];
      badge.className = 'sgxt-badge is-' + state;
      $('sgxt-label').textContent = TEXT[state][1];
      $('sgxt-count').textContent = fmt(target);
      $('sgxt-note').textContent = note;
      $('sgxt-sgtime').textContent = p2(n.getUTCHours()) + ':' + p2(n.getUTCMinutes()) + ':' + p2(n.getUTCSeconds());
      $('sgxt-mytime').textContent = clockIn(tzName());
      var rows = document.querySelectorAll('#sgxt-sessions tbody tr');
      Array.prototype.forEach.call(rows, function (r) {
        var a = +r.getAttribute('data-a') * 60;
        var b = +r.getAttribute('data-b') * 60;
        var on = trading && sec >= a && b > sec && holOf(k) === null;
        r.className = on ? 'is-now' : '';
      });
    }
    function renderLocal() {
      var tz = tzName();
      var base = sgNow();
      $('sgxt-tzname').textContent = '(' + tz + ')';
      $('sgxt-tz2').textContent = '(' + tz + ')';
      var rows = document.querySelectorAll('#sgxt-sessions tbody tr');
      Array.prototype.forEach.call(rows, function (r) {
        var a = +r.getAttribute('data-a');
        var b = +r.getAttribute('data-b');
        r.querySelector('.sgxt-loc').textContent = conv(a, tz, base) + ' – ' + conv(b, tz, base);
      });
    }
    function markHolidays() {
      var k = keyOf(sgNow());
      var found = false;
      var rows = document.querySelectorAll('#sgxt-hol tbody tr');
      Array.prototype.forEach.call(rows, function (r) {
        var d = r.getAttribute('data-date');
        if (k > d) { r.className = 'is-past'; }
        else if (!found) {
          r.className = 'is-next';
          found = true;
          $('sgxt-nexthol').textContent = 'วันหยุดหรือวันปิดครึ่งวันถัดไป: ' + r.cells[0].textContent + ' – ' + r.cells[1].textContent + ' (' + r.cells[2].textContent.replace('½ ', '') + ')';
        }
      });
      if (!found) {
        $('sgxt-nexthol').textContent = 'ไม่มีวันหยุดที่บันทึกไว้หลังจากวันนี้ ปฏิทินปีถัดไปยังไม่ได้เพิ่มในหน้านี้ กรุณาดูประกาศของ SGX';
      }
    }
    function downloadIcs() {
      var k = keyOf(sgNow());
      var stamp = new Date().toISOString().replace(/[-:]/g, '').split('.')[0] + 'Z';
      var L = ['BEGIN:VCALENDAR', 'VERSION:2.0', 'PRODID:-//SGX Market Hours//TH//', 'CALSCALE:GREGORIAN'];
      HOL.forEach(function (h) {
        if (h[0] >= k) {
          var p = h[0].split('-');
          var nx = new Date(Date.UTC(+p[0], +p[1] - 1, +p[2] + 1)).toISOString().slice(0, 10).replace(/-/g, '');
          L.push('BEGIN:VEVENT');
          L.push('UID:sgx-' + h[0] + '@sgx-market-hours');
          L.push('DTSTAMP:' + stamp);
          L.push('DTSTART;VALUE=DATE:' + h[0].replace(/-/g, ''));
          L.push('DTEND;VALUE=DATE:' + nx);
          L.push('SUMMARY:SGX ' + (h[1] === 'h' ? 'ปิดครึ่งวัน' : 'ปิดทั้งวัน') + ' - ' + h[2]);
          L.push('END:VEVENT');
        }
      });
      L.push('END:VCALENDAR');
      var blob = new Blob([L.join('\r\n')], { type: 'text/calendar;charset=utf-8' });
      var a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'sgx-holidays.ics';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
    }
    $('sgxt-tz').addEventListener('change', function () { renderLocal(); tick(); });
    $('sgxt-ics').addEventListener('click', downloadIcs);
    renderLocal();
    markHolidays();
    tick();
    setInterval(tick, 1000);
  } catch (err) {
    var s = document.getElementById('sgxt-status');
    if (s) { s.textContent = 'ไม่สามารถโหลดเครื่องมือได้'; }
  }
})();
</script>