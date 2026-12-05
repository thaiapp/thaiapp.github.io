---
title: เวลาเปิดปิด ตลาดหลักทรัพย์เตหะราน ออนไลน์ ฟรี
h1: เวลาเปิดปิด ตลาดหลักทรัพย์เตหะราน
description: ดูเวลาเปิดปิดตลาดหลักทรัพย์เตหะรานแบบเรียลไทม์ พร้อมนับถอยหลัง แปลงเวลาเป็นเขตเวลาของคุณ ปฏิทินวันหยุด และแจ้งเตือนเปิดปิด ใช้ฟรี ไม่ต้องติดตั้งโปรแกรม
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-05T00:00:00+07:00'
weight: 196
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิด ตลาดหลักทรัพย์เตหะราน
- เวลาเปิดปิด ตลาดหลักทรัพย์เตหะราน ออนไลน์
- เวลาและนาฬิกา
---
<style>
#tse{border:1px solid #8886;border-radius:12px;padding:16px;margin:16px 0;line-height:1.5}
#tse .b{display:inline-block;color:#fff;font-weight:700;font-size:1.3rem;padding:6px 16px;border-radius:999px;margin:0}
#tse .o{background:#1a7f37}#tse .c{background:#c0392b}
#tse .cd{font-size:1.8rem;font-weight:700;font-variant-numeric:tabular-nums;margin:8px 0 0}
#tse .s{opacity:.75;font-size:.9rem;margin:4px 0 12px}
#tse .n{background:#f5a6231f;border-left:4px solid #f5a623;padding:8px 12px;font-size:.85rem;margin:0 0 12px}
#tse table{width:100%;border-collapse:collapse;margin:8px 0}
#tse th,#tse td{border:1px solid #8884;padding:6px 8px;text-align:left}
#tse select,#tse input,#tse button{font:inherit;padding:6px 10px;border-radius:8px;border:1px solid #8886;background:transparent;color:inherit;margin:2px 0}
#tse button{cursor:pointer}
#tse .w{display:grid;grid-template-columns:repeat(auto-fit,minmax(105px,1fr));gap:6px;margin:8px 0}
#tse .w div{border:1px solid #8884;border-radius:8px;padding:6px;font-size:.85rem}
#tse .w .on{background:#1a7f3722;border-color:#1a7f37}
#tse .w .off{opacity:.65}
#tse h3{margin:18px 0 4px;font-size:1.1rem}
</style>
<div id="tse">
<p class="n">หมายเหตุ: ตลาดเคยปิดชั่วคราวระหว่าง 28 ก.พ. – 18 พ.ค. 2026 และเปิดใหม่ภายใต้มาตรการควบคุม ประกาศพิเศษอาจทำให้เวลาเปลี่ยนได้ โปรดตรวจสอบกับ TSE ก่อนซื้อขายจริง</p>
<p id="tse-bd" class="b c">กำลังโหลด…</p>
<p id="tse-cd" class="cd">--:--:--</p>
<p id="tse-sub" class="s"></p>
<label>เขตเวลา: <select id="tse-tz"></select></label>
<table><thead><tr><th>ช่วงเวลา</th><th>เตหะราน (UTC+3:30)</th><th>เวลาของคุณ</th></tr></thead><tbody><tr><td>ซื้อขายปกติ</td><td>09:00 – 12:30</td><td id="tse-y1">-</td></tr><tr><td>วันหยุดประจำสัปดาห์</td><td>พฤหัสบดี – ศุกร์</td><td>-</td></tr></tbody></table>
<h3>7 วันข้างหน้า</h3>
<div id="tse-wk" class="w"></div>
<h3>แปลงเวลา</h3>
<p>เวลาเตหะราน <input id="tse-c1" type="time" value="09:00"> = เวลาของคุณ <b id="tse-r1">-</b></p>
<p>เวลาของคุณ <input id="tse-c2" type="time" value="12:30"> = เวลาเตหะราน <b id="tse-r2">-</b></p>
<h3>วันหยุดตลาดที่จะถึง</h3>
<ul id="tse-hl"></ul>
<p class="s">วันหยุดตามปฏิทินอิสลามคำนวณโดยประมาณ อาจคลาดเคลื่อน ±1 วัน ตามการเห็นจันทร์ของอิหร่าน</p>
<p><button id="tse-ics" type="button">ดาวน์โหลดปฏิทิน (.ics) 8 สัปดาห์</button> <button id="tse-nt" type="button">เปิดแจ้งเตือน 15 นาทีก่อนเปิด/ปิด</button></p>
</div>
<script>
(function(){
var OFF=210,OP=540,CL=750,TD=[6,0,1,2,3],MS=864e5;
var $=function(i){return document.getElementById(i)};
var det='Asia/Bangkok';
try{det=Intl.DateTimeFormat().resolvedOptions().timeZone||det}catch(e){}
var Z=[[det,'เขตเวลาของคุณ ('+det+')'],['Asia/Bangkok','กรุงเทพฯ (UTC+7)'],['Asia/Jakarta','จาการ์ตา (WIB)'],['Asia/Singapore','สิงคโปร์'],['Asia/Tokyo','โตเกียว'],['Asia/Dubai','ดูไบ'],['Europe/London','ลอนดอน'],['America/New_York','นิวยอร์ก'],['UTC','UTC']];
var tz=det,sel=$('tse-tz');
Z.forEach(function(z){var o=document.createElement('option');o.value=z[0];o.textContent=z[1];sel.appendChild(o)});
var HP={'1-1':'นาวรูซ (ปีใหม่เปอร์เซีย)','1-2':'นาวรูซ','1-3':'นาวรูซ','1-4':'นาวรูซ','1-12':'วันสถาปนาสาธารณรัฐอิสลาม','1-13':'วันที่ 13 ของนาวรูซ','3-14':'วันครบรอบการถึงแก่อสัญกรรมของโคมัยนี','3-15':'วันเหตุการณ์ 15 โคร์ดาด','11-22':'วันชัยชนะการปฏิวัติอิสลาม','12-29':'วันโอนกิจการน้ำมันเป็นของรัฐ'};
var HI={'1-9':'ตาซูอา','1-10':'อาชูรอ','2-20':'อัรบะอีน','2-28':'วันสิ้นชีพของศาสดาและอิหม่ามฮะซัน','2-29':'วันสิ้นชีพของอิหม่ามเรซา','3-17':'วันประสูติของศาสดามุฮัมมัด','6-3':'วันสิ้นชีพของฟาติมะฮ์','7-13':'วันประสูติของอิหม่ามอาลี','7-27':'วันมับอัษ','8-15':'วันประสูติของอิหม่ามมะฮ์ดี','9-21':'วันสิ้นชีพของอิหม่ามอาลี','10-1':'อีดอัลฟิฏร์','10-2':'อีดอัลฟิฏร์','10-25':'วันสิ้นชีพของอิหม่ามซอดิก','12-10':'อีดอัลอัฎฮา','12-18':'อีดฆะดีร'};
var HOL={};
function P(n){return(n<10?'0':'')+n}
function base(t){var d=new Date(t+OFF*6e4);return Date.UTC(d.getUTCFullYear(),d.getUTCMonth(),d.getUTCDate())}
function key(b){return new Date(b).toISOString().slice(0,10)}
function trading(b){return TD.indexOf(new Date(b).getUTCDay())>-1&&!HOL[key(b)]}
function openAt(b){return b+(OP-OFF)*6e4}
function closeAt(b){return b+(CL-OFF)*6e4}
try{
var pf=new Intl.DateTimeFormat('en-u-ca-persian',{timeZone:'UTC',month:'numeric',day:'numeric'});
var hf=new Intl.DateTimeFormat('en-u-ca-islamic-civil',{timeZone:'UTC',month:'numeric',day:'numeric'});
var md=function(f,t){var o={};f.formatToParts(t).forEach(function(p){o[p.type]=p.value});return(+o.month)+'-'+(+o.day)};
var b0=base(Date.now());
for(var i=-30;i<430;i++){var bb=b0+i*MS,t12=bb+12*36e5,k=key(bb),a=md(pf,t12),h=md(hf,t12);
if(HP[a])HOL[k]={n:HP[a],x:0};else if(HI[h])HOL[k]={n:HI[h],x:1}}
}catch(e){}
function F(o,t,z){return new Intl.DateTimeFormat('th-TH-u-ca-gregory',Object.assign({timeZone:z||tz},o)).format(t)}
function HM(t){return F({hour:'2-digit',minute:'2-digit',hourCycle:'h23'},t)}
function DT(t){return F({weekday:'short',day:'numeric',month:'short',hour:'2-digit',minute:'2-digit',hourCycle:'h23'},t)}
function D(ms){var s=Math.max(0,Math.floor(ms/1000)),d=s/86400|0,h=s%86400/3600|0,m=s%3600/60|0;s=s%60;return(d?d+' วัน ':'')+P(h)+':'+P(m)+':'+P(s)}
function why(t){var b=base(t),k=key(b);if(HOL[k])return'วันหยุด: '+HOL[k].n;if(TD.indexOf(new Date(b).getUTCDay())<0)return'วันหยุดประจำสัปดาห์ (พฤหัสบดี–ศุกร์)';return t<openAt(b)?'ยังไม่ถึงเวลาเปิด':'ปิดทำการสำหรับวันนี้แล้ว'}
function state(t){var b=base(t),i,d;
if(trading(b)&&t>=openAt(b)&&t<closeAt(b))return{s:1,next:closeAt(b),o:openAt(b)};
for(i=0;i<40;i++){d=b+i*MS;if(trading(d)&&openAt(d)>t)return{s:0,next:openAt(d),o:openAt(d)}}
return{s:0,next:t,o:t}}
function zo(z,t){var o={};new Intl.DateTimeFormat('en-US',{timeZone:z,hourCycle:'h23',year:'numeric',month:'numeric',day:'numeric',hour:'numeric',minute:'numeric',second:'numeric'}).formatToParts(t).forEach(function(p){o[p.type]=+p.value});return(Date.UTC(o.year,o.month-1,o.day,o.hour%24,o.minute,o.second)-Math.floor(t/1000)*1000)/6e4}
function cv(v,d){if(!v)return'-';var m=v.split(':'),r=(+m[0])*60+(+m[1])+d,dy=Math.floor(r/1440);r=((r%1440)+1440)%1440;return P(r/60|0)+':'+P(r%60)+(dy>0?' (วันถัดไป)':dy<0?' (วันก่อนหน้า)':'')}
function conv(){var d=zo(tz,Date.now())-OFF;$('tse-r1').textContent=cv($('tse-c1').value,d);$('tse-r2').textContent=cv($('tse-c2').value,-d)}
var lastKey='';
function render(){var t=Date.now(),st=state(t),b=base(t),i,h='',k,ks=[];
$('tse-y1').textContent=HM(st.o)+' – '+HM(st.o+(CL-OP)*6e4)+' ('+F({weekday:'short'},st.o)+')';
for(i=0;i<7;i++){var d=b+i*MS,tr=trading(d),nm=HOL[key(d)];
h+='<div class="'+(tr?'on':'off')+'"><b>'+F({weekday:'short',day:'numeric',month:'short'},d+12*36e5,'UTC')+'</b><br>'+(tr?'เปิด '+HM(openAt(d))+'–'+HM(closeAt(d)):(nm?'หยุด: '+nm.n:'หยุดสัปดาห์'))+'</div>'}
$('tse-wk').innerHTML=h;
for(k in HOL){if(k>key(b)&&TD.indexOf(new Date(k+'T12:00:00Z').getUTCDay())>-1)ks.push(k)}
ks.sort();h='';
ks.slice(0,8).forEach(function(k){h+='<li>'+F({weekday:'short',day:'numeric',month:'short',year:'numeric'},Date.parse(k+'T12:00:00Z'),'UTC')+' – '+HOL[k].n+(HOL[k].x?' (โดยประมาณ)':'')+'</li>'});
$('tse-hl').innerHTML=h||'<li>ไม่พบวันหยุดในช่วงที่คำนวณ</li>';
lastKey=key(b);conv()}
var on=false,last=0;
function tick(){var t=Date.now(),st=state(t),bd=$('tse-bd');
if(key(base(t))!==lastKey)render();
bd.className='b '+(st.s?'o':'c');bd.textContent=st.s?'เปิดซื้อขายอยู่':'ปิดทำการ';
$('tse-cd').textContent=(st.s?'ปิดใน ':'เปิดใน ')+D(st.next-t);
$('tse-sub').textContent=(st.s?'ปิดเวลา ':'เปิดครั้งถัดไป ')+DT(st.next)+(st.s?'':' · '+why(t));
if(on&&st.next-t<=9e5&&last!==st.next){last=st.next;try{new Notification('ตลาดหลักทรัพย์เตหะราน',{body:(st.s?'จะปิดใน ':'จะเปิดใน ')+Math.ceil((st.next-t)/6e4)+' นาที'})}catch(e){}}}
sel.onchange=function(){tz=sel.value;render();tick()};
$('tse-c1').oninput=conv;$('tse-c2').oninput=conv;
$('tse-ics').onclick=function(){var t=Date.now(),b=base(t),i,d,L=['BEGIN:VCALENDAR','VERSION:2.0','PRODID:-//TSE Hours//TH','CALSCALE:GREGORIAN'],u=function(x){return new Date(x).toISOString().replace(/[-:]/g,'').slice(0,15)+'Z'};
for(i=0;i<56;i++){d=b+i*MS;if(trading(d))L.push('BEGIN:VEVENT','UID:tse-'+key(d)+'@tse-hours','DTSTAMP:'+u(t),'DTSTART:'+u(openAt(d)),'DTEND:'+u(closeAt(d)),'SUMMARY:ตลาดหลักทรัพย์เตหะรานเปิดซื้อขาย','END:VEVENT')}
L.push('END:VCALENDAR');
var a=document.createElement('a');a.href=URL.createObjectURL(new Blob([L.join('\r\n')],{type:'text/calendar;charset=utf-8'}));a.download='tehran-stock-exchange.ics';document.body.appendChild(a);a.click();a.remove()};
$('tse-nt').onclick=function(){var nb=this;
if(on){on=false;nb.textContent='เปิดแจ้งเตือน 15 นาทีก่อนเปิด/ปิด';return}
if(!('Notification' in window)){nb.textContent='เบราว์เซอร์นี้ไม่รองรับการแจ้งเตือน';return}
Notification.requestPermission().then(function(p){on=p==='granted';nb.textContent=on?'ปิดแจ้งเตือน (ต้องเปิดหน้านี้ไว้)':'ไม่ได้รับอนุญาตแจ้งเตือน'})};
render();tick();setInterval(tick,1000);
})();
</script>
<script type="application/ld+json">{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[{"@type":"Question","name":"ตลาดหลักทรัพย์เตหะรานเปิดกี่โมง","acceptedAnswer":{"@type":"Answer","text":"เปิดซื้อขายวันเสาร์ถึงวันพุธ เวลา 09:00–12:30 น. ตามเวลาเตหะราน (UTC+3:30) ตรงกับ 12:30–16:00 น. ตามเวลาประเทศไทย"}},{"@type":"Question","name":"ตลาดหลักทรัพย์เตหะรานหยุดวันไหน","acceptedAnswer":{"@type":"Answer","text":"หยุดทุกวันพฤหัสบดีและวันศุกร์ รวมถึงวันหยุดราชการและวันหยุดทางศาสนาของอิหร่าน"}},{"@type":"Question","name":"เตหะรานมีเวลาออมแสงหรือไม่","acceptedAnswer":{"@type":"Answer","text":"ไม่มี อิหร่านยกเลิกการเปลี่ยนเวลาออมแสงตั้งแต่ปี 2022 จึงใช้ UTC+3:30 ตลอดทั้งปี"}}]}</script>

## วิธีใช้งาน

1. **ดูสถานะ** ป้ายสีเขียวคือตลาดเปิด สีแดงคือปิด พร้อมนับถอยหลังถึงเวลาเปิดหรือปิดครั้งถัดไป
2. **เลือกเขตเวลา** จากเมนู "เขตเวลา" ระบบเลือกเขตเวลาของอุปกรณ์ให้อัตโนมัติ
3. **ดูตาราง 7 วันข้างหน้า** วันที่เปิดเป็นสีเขียว วันหยุดแสดงเหตุผลกำกับ
4. **แปลงเวลา** กรอกเวลาในช่องใดก็ได้ ระบบแปลงอีกฝั่งให้ทันที
5. **ดาวน์โหลดปฏิทิน** กดปุ่ม .ics แล้วนำเข้า Google Calendar, Apple Calendar หรือ Outlook
6. **เปิดแจ้งเตือน** อนุญาตการแจ้งเตือนเพื่อรับข้อความก่อนตลาดเปิดหรือปิด 15 นาที (ต้องเปิดหน้านี้ค้างไว้)

## คำศัพท์ที่ควรรู้

- **TSE (Tehran Stock Exchange)** ตลาดหลักทรัพย์เตหะราน ตลาดหุ้นหลักของอิหร่าน
- **TEDPIX** ดัชนีหลักของตลาดหลักทรัพย์เตหะราน
- **UTC+3:30 / IRST** เวลามาตรฐานอิหร่าน เร็วกว่า UTC 3 ชั่วโมง 30 นาที และช้ากว่ากรุงเทพฯ 3 ชั่วโมง 30 นาที
- **ช่วงซื้อขายปกติ (Regular session)** ช่วงที่ตลาดรับและจับคู่คำสั่งซื้อขายตามปกติ
- **ช่วงเตรียมเปิด (Pre-open)** ช่วงก่อนเปิดตลาดที่รับคำสั่งล่วงหน้า รายละเอียดเวลาขึ้นกับประกาศของ TSE
- **วันหยุดประจำสัปดาห์** อิหร่านหยุดวันพฤหัสบดีและวันศุกร์ ไม่ใช่เสาร์–อาทิตย์
- **ปฏิทินเปอร์เซีย (ฮิจเราะห์สุริยคติ)** ปฏิทินทางการของอิหร่าน ใช้กำหนดวันหยุด เช่น นาวรูซ
- **ปฏิทินอิสลาม (จันทรคติ)** ใช้กำหนดวันหยุดทางศาสนา เช่น อาชูรอ อีดอัลฟิฏร์ วันที่เลื่อนไปราว 11 วันต่อปี
- **วันหยุดตลาด** วันที่ตลาดปิดแม้เป็นวันทำการตามปกติ
- **การระงับการซื้อขาย (Suspension)** การหยุดซื้อขายหุ้นรายตัวหรือทั้งตลาดโดยหน่วยงานกำกับ
- **เพดาน–พื้นราคา (Price limit)** ขีดจำกัดการขึ้นลงของราคาต่อวัน กำหนดโดยหน่วยงานกำกับและอาจเปลี่ยนได้
- **เวลาออมแสง (DST)** การเลื่อนนาฬิกาตามฤดูกาล อิหร่านเลิกใช้แล้ว แต่หลายประเทศยังใช้ จึงทำให้ส่วนต่างเวลาของคุณเปลี่ยนได้
- **ICS** ไฟล์ปฏิทินมาตรฐานที่นำเข้าแอปปฏิทินได้

## คำถามที่พบบ่อย

**ตลาดหลักทรัพย์เตหะรานเปิดกี่โมง?** เปิดวันเสาร์ถึงวันพุธ 09:00–12:30 น. เวลาเตหะราน ตรงกับ 12:30–16:00 น. เวลาประเทศไทย

**หยุดวันไหน?** วันพฤหัสบดี วันศุกร์ และวันหยุดราชการหรือวันหยุดทางศาสนาของอิหร่าน

**เตหะรานมีเวลาออมแสงไหม?** ไม่มี อิหร่านยกเลิกตั้งแต่ปี 2022 ใช้ UTC+3:30 ตลอดปี

**ข้อมูลนี้เป็นทางการหรือไม่?** เป็นเครื่องมืออ้างอิง ไม่ใช่คำแนะนำการลงทุน ประกาศปิดกะทันหันหรือเวลาพิเศษอาจไม่ถูกรวมไว้ โปรดยืนยันกับ TSE หรือโบรกเกอร์ก่อนซื้อขาย