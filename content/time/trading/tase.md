---
title: เวลาเปิดปิด ตลาดหลักทรัพย์เทลอาวีฟ ออนไลน์ ฟรี
h1: เวลาเปิดปิด ตลาดหลักทรัพย์เทลอาวีฟ
description: ดูเวลาเปิดปิดตลาดหลักทรัพย์เทลอาวีฟแบบเรียลไทม์ นับถอยหลังถึงช่วงซื้อขายถัดไป แปลงเป็นเวลาของคุณอัตโนมัติ พร้อมวันหยุดและปิดก่อนเวลา ใช้ฟรี ไม่ต้องติดตั้ง
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-07T09:00:00+07:00'
weight: 200
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิด ตลาดหลักทรัพย์เทลอาวีฟ
- เวลาเปิดปิด ตลาดหลักทรัพย์เทลอาวีฟ ออนไลน์
- เวลาและนาฬิกา
---

ตลาดหลักทรัพย์เทลอาวีฟ (TASE) ซื้อขายวันจันทร์–ศุกร์ ตั้งแต่ 5 มกราคม 2026 เครื่องมือนี้บอกว่าตลาด **เปิดหรือปิดอยู่ตอนนี้** นับถอยหลังถึงช่วงถัดไป และแปลงเวลาเป็นเขตเวลาของคุณ รวมถึงเวลาออมแสงของอิสราเอลโดยอัตโนมัติ

<style>
#ta{max-width:720px;margin:1rem 0;font-size:15px}
#ta .box{border:1px solid rgba(128,128,128,.35);border-radius:12px;padding:14px 16px;margin:0 0 14px}
#ta .st{font-size:1.6rem;font-weight:700;margin:0}
#ta .on{color:#16a34a}
#ta .off{color:#dc2626}
#ta .pre{color:#d97706}
#ta .sub{opacity:.8;margin:4px 0 0}
#ta .row{display:flex;flex-wrap:wrap;gap:12px}
#ta .row>div{flex:1 1 200px}
#ta .lb{font-size:.8rem;opacity:.7}
#ta .tm{font-size:1.3rem;font-variant-numeric:tabular-nums}
#ta select,#ta input{font:inherit;padding:6px 8px;border-radius:8px;border:1px solid rgba(128,128,128,.5);background:transparent;color:inherit;max-width:100%}
#ta .tw{overflow-x:auto}
#ta table{border-collapse:collapse;width:100%;margin-top:8px}
#ta th,#ta td{text-align:left;padding:6px 8px;border-bottom:1px solid rgba(128,128,128,.25);white-space:nowrap}
#ta ul{margin:6px 0 0;padding-left:1.2rem}
#ta h3{margin:0 0 8px;font-size:1.05rem}
</style>
<div id="ta">
<div class="box"><p class="st" id="ta-st">กำลังโหลด...</p><p class="sub" id="ta-sub"></p></div>
<div class="box row"><div><div class="lb">เวลาเทลอาวีฟ</div><div class="tm" id="ta-c1">--:--:--</div></div><div><div class="lb" id="ta-l2">เวลาของคุณ</div><div class="tm" id="ta-c2">--:--:--</div></div><div><div class="lb">เขตเวลาที่แสดง</div><select id="ta-z" aria-label="เลือกเขตเวลา"></select></div></div>
<div class="box"><h3>ตารางช่วงซื้อขายตามวันที่</h3><input type="date" id="ta-d" aria-label="เลือกวันที่"><p class="sub" id="ta-ds"></p><div class="tw"><table id="ta-t"></table></div></div>
<div class="box"><h3>วันที่ตลาดปิดที่จะถึง</h3><p class="sub">คำนวณจากปฏิทินฮีบรู (ประมาณการ) ไม่รวมเสาร์–อาทิตย์</p><ul id="ta-h"></ul></div>
</div>
<script>
(function(){
var Z='Asia/Jerusalem',DAY=864e5;
var $=function(i){return document.getElementById(i)};
function el(t,x,c){var e=document.createElement(t);if(x!=null)e.textContent=x;if(c)e.className=c;return e}
function parts(ts,z){var o={};new Intl.DateTimeFormat('en-GB',{timeZone:z,hourCycle:'h23',year:'numeric',month:'numeric',day:'numeric',hour:'numeric',minute:'numeric',second:'numeric'}).formatToParts(new Date(ts)).forEach(function(p){o[p.type]=+p.value});return o}
function off(ts,z){var p=parts(ts,z);return Date.UTC(p.year,p.month-1,p.day,p.hour,p.minute,p.second)-Math.floor(ts/1000)*1000}
function inst(y,m,d,mi){var g=Date.UTC(y,m-1,d,0,mi),t=g-off(g,Z);t=g-off(t,Z);return t}
var HF=new Intl.DateTimeFormat('en-u-ca-hebrew',{timeZone:'UTC',month:'long',day:'numeric'});
function heb(u){var m='',d=0;HF.formatToParts(new Date(u)).forEach(function(p){if(p.type==='month')m=p.value;if(p.type==='day')d=+p.value});return m+' '+d}
var HOL={'Tishri 1':['Rosh Hashanah (ปีใหม่ยิว)',1],'Tishri 2':['Rosh Hashanah (ปีใหม่ยิว)',1],'Tishri 10':['Yom Kippur (วันไถ่บาป)',1],'Tishri 15':['Sukkot (เทศกาลอยู่เพิง)',1],'Tishri 22':['Simchat Torah',1],'Nisan 15':['Passover (ปัสกา)',1],'Nisan 21':['Passover วันสุดท้าย',1],'Sivan 6':['Shavuot (เพนเทคอสต์)',1],'Av 9':['Tisha B\'Av (วันถือศีลอด)',0],'Adar 14':['Purim',0],'Adar II 14':['Purim',0]};
function own(u){return HOL[heb(u)]}
function info(u){var w=new Date(u).getUTCDay();
if(w===0||w===6)return{c:1,n:'วันหยุดสุดสัปดาห์'};
var h=own(u);if(h)return{c:1,n:h[0]};
var e=own(u+DAY);if(e&&e[1])return{c:1,n:'วันก่อนวันหยุด: '+e[0]};
if(w===5){var s=u+2*DAY,a=own(s),b=own(s+DAY);if(a||(b&&b[1]))return{c:1,n:'ศุกร์ก่อนวันหยุดที่ตรงกับอาทิตย์/จันทร์'}}
return{c:0}}
var P=[[540,'pre','ก่อนเปิดตลาด (Pre-open)'],[585,'open','การประมูลเปิด (Opening Auction)'],[599,'open','ซื้อขายต่อเนื่อง (Continuous)']];
function sess(w){return P.concat(w===5?[[814,'open','การประมูลปิด (Closing Auction)'],[830,'end','ปิดตลาด']]:[[1034,'open','การประมูลปิด (Closing Auction)'],[1045,'end','ปิดตลาด']])}
function ymd(u){var d=new Date(u);return[d.getUTCFullYear(),d.getUTCMonth()+1,d.getUTCDate(),d.getUTCDay()]}
function today(){var p=parts(Date.now(),Z);return Date.UTC(p.year,p.month-1,p.day,12)}
function evs(){var b=today(),r=[];
for(var i=-1;21>i;i++){var u=b+i*DAY;if(info(u).c)continue;var a=ymd(u);
sess(a[3]).forEach(function(s){r.push({t:inst(a[0],a[1],a[2],s[0]),k:s[1],n:s[2]})})}
return r}
function cur(){var n=Date.now(),e=evs(),c=null,x=null;
for(var i=0;e.length>i;i++){if(n>=e[i].t)c=e[i];else{x=e[i];break}}
return{c:c,x:x}}
var uz=Intl.DateTimeFormat().resolvedOptions().timeZone||'Asia/Bangkok';
var ZS=[['auto','ตามอุปกรณ์ของคุณ'],['Asia/Bangkok','กรุงเทพฯ'],['Asia/Jakarta','จาการ์ตา'],['Asia/Singapore','สิงคโปร์'],['Asia/Tokyo','โตเกียว'],['Europe/London','ลอนดอน'],['America/New_York','นิวยอร์ก'],['Asia/Jerusalem','เทลอาวีฟ']];
function hm(ts,z,s){return new Intl.DateTimeFormat('en-GB',{timeZone:z,hourCycle:'h23',hour:'2-digit',minute:'2-digit',second:s?'2-digit':undefined}).format(new Date(ts))}
function dt(ts,z){return new Intl.DateTimeFormat('th-TH-u-ca-gregory',{timeZone:z,weekday:'short',day:'numeric',month:'short',hour:'2-digit',minute:'2-digit',hourCycle:'h23'}).format(new Date(ts))}
function cd(ms){var s=Math.max(0,Math.floor(ms/1000)),d=Math.floor(s/86400),h=Math.floor(s%86400/3600),m=Math.floor(s%3600/60),q=s%60,z=function(v){return(v>9?'':'0')+v};return(d>0?d+' วัน ':'')+z(h)+':'+z(m)+':'+z(q)}
function tick(){var n=Date.now(),r=cur(),st=$('ta-st'),k=r.c?r.c.k:'end';
st.textContent=k==='open'?'ตลาดเปิดอยู่':(k==='pre'?'ช่วงก่อนเปิดตลาด':'ตลาดปิดอยู่');
st.className='st '+(k==='open'?'on':(k==='pre'?'pre':'off'));
$('ta-sub').textContent=r.c&&k!=='end'?'ช่วงปัจจุบัน: '+r.c.n+(r.x?' · ถัดไปอีก '+cd(r.x.t-n):''):(r.x?'ช่วงถัดไป: '+r.x.n+' อีก '+cd(r.x.t-n)+' ('+dt(r.x.t,uz)+' ตามเวลาของคุณ)':'');
$('ta-c1').textContent=hm(n,Z,1);$('ta-c2').textContent=hm(n,uz,1)}
function table(){var v=$('ta-d').value,t=$('ta-t'),ds=$('ta-ds');t.textContent='';if(!v)return;
var q=v.split('-'),u=Date.UTC(+q[0],+q[1]-1,+q[2],12),k=info(u);
if(k.c){ds.textContent='วันนี้ตลาดปิด: '+k.n;return}
ds.textContent='เวลาเทลอาวีฟ เทียบกับเวลาในเขตที่เลือก';
var h=el('tr');['ช่วง','เทลอาวีฟ','เวลาของคุณ'].forEach(function(x){h.appendChild(el('th',x))});t.appendChild(h);
var a=ymd(u),s=sess(a[3]);
for(var i=0;s.length-1>i;i++){var t1=inst(a[0],a[1],a[2],s[i][0]),t2=inst(a[0],a[1],a[2],s[i+1][0]),r=el('tr');
r.appendChild(el('td',s[i][2]));r.appendChild(el('td',hm(t1,Z)+' – '+hm(t2,Z)));r.appendChild(el('td',hm(t1,uz)+' – '+hm(t2,uz)));t.appendChild(r)}}
function hols(){var ul=$('ta-h'),b=today(),c=0;ul.textContent='';
for(var i=0;400>i&&8>c;i++){var u=b+i*DAY,w=new Date(u).getUTCDay();if(w===0||w===6)continue;var k=info(u);if(!k.c)continue;
ul.appendChild(el('li',new Intl.DateTimeFormat('th-TH-u-ca-gregory',{timeZone:'UTC',weekday:'short',day:'numeric',month:'long',year:'numeric'}).format(new Date(u))+' – '+k.n));c++}}
function zone(){var v=$('ta-z').value;uz=(!v||v==='auto')?(Intl.DateTimeFormat().resolvedOptions().timeZone||'Asia/Bangkok'):v;$('ta-l2').textContent='เวลาใน '+uz;tick();table()}
function init(){var z=$('ta-z');ZS.forEach(function(x){var o=el('option',x[1]);o.value=x[0];z.appendChild(o)});
var b=today(),a=ymd(b),m=a[1],d=a[2];
$('ta-d').value=a[0]+'-'+(m>9?'':'0')+m+'-'+(d>9?'':'0')+d;
z.addEventListener('change',zone);$('ta-d').addEventListener('change',table);
zone();hols();setInterval(tick,1000)}
if($('ta'))init();
})();
</script>
<script type="application/ld+json">
{"@context": "https://schema.org", "@type": "FAQPage", "mainEntity": [{"@type": "Question", "name": "ตลาดหุ้นเทลอาวีฟเปิดกี่โมงตามเวลาไทย?", "acceptedAnswer": {"@type": "Answer", "text": "วันจันทร์–พฤหัสบดี ประมาณ 09:59–17:25 เวลาเทลอาวีฟ ซึ่งเท่ากับ 14:59–22:25 ตามเวลาไทยช่วงฤดูหนาว และ 13:59–21:25 ช่วงฤดูร้อน ส่วนวันศุกร์ปิดประมาณ 13:50 เวลาเทลอาวีฟ"}}, {"@type": "Question", "name": "ตลาดหยุดวันไหนบ้าง?", "acceptedAnswer": {"@type": "Answer", "text": "วันเสาร์–อาทิตย์ และวันหยุดยิวหลัก เช่น Rosh Hashanah, Yom Kippur, Sukkot, Passover และ Shavuot รวมถึงวันก่อนวันหยุดเหล่านั้น"}}, {"@type": "Question", "name": "ข้อมูลนี้แม่นยำแค่ไหน?", "acceptedAnswer": {"@type": "Answer", "text": "ชั่วโมงซื้อขายอ้างอิงจากประกาศสาธารณะของ TASE และผู้ให้บริการด้านการชำระราคา ส่วนวันหยุดเป็นการคำนวณจากปฏิทินฮีบรู อาจคลาดเคลื่อนได้ โปรดตรวจสอบปฏิทินทางการที่ tase.co.il ก่อนซื้อขายจริง และข้อมูลนี้ไม่ใช่คำแนะนำการลงทุน"}}]}
</script>

## วิธีใช้งาน

1. ดูสถานะที่ด้านบนสุด: สีเขียว = เปิดซื้อขาย, สีเหลือง = ก่อนเปิด, สีแดง = ปิด พร้อมเวลานับถอยหลังถึงช่วงถัดไป
2. เลือก **เขตเวลาที่แสดง** เพื่อเทียบเวลาเทลอาวีฟกับเวลาของคุณ ค่าเริ่มต้นคือเขตเวลาของอุปกรณ์
3. เลือก **วันที่** ในตาราง เพื่อดูช่วงซื้อขายของวันนั้น หากเป็นวันหยุดจะแสดงเหตุผลที่ตลาดปิด
4. เลื่อนดู **วันที่ตลาดปิดที่จะถึง** เพื่อวางแผนก่อนวันหยุดยิวหรือวันศุกร์ที่ตลาดไม่เปิด

## คำศัพท์ที่ควรรู้

- **TASE** – ตลาดหลักทรัพย์เทลอาวีฟ ตลาดหุ้นหลักของอิสราเอล
- **Pre-open** – ช่วงรับคำสั่งซื้อขายก่อนเปิด ยังไม่มีการจับคู่คำสั่ง
- **Opening Auction** – การประมูลหาราคาเปิด รวมคำสั่งทั้งหมดแล้วจับคู่ที่ราคาเดียว
- **Continuous Trading** – ช่วงซื้อขายต่อเนื่อง คำสั่งซื้อและขายถูกจับคู่ทันทีเมื่อราคาตรงกัน
- **Closing Auction** – การประมูลหาราคาปิดของวัน ก่อนตลาดปิดจริง
- **Holiday Eve (วันก่อนวันหยุด)** – วันก่อนวันหยุดยิว ตลาดปิดทั้งวัน
- **ปิดก่อนเวลา** – วันศุกร์ตลาดปิดเร็วกว่าวันจันทร์–พฤหัสบดี เพราะก่อนวันสะบาโต (Shabbat) และวันศุกร์ที่มีการปรับสัดส่วนดัชนีอาจปิดเร็วกว่านั้น
- **เวลาออมแสง (DST)** – อิสราเอลใช้ UTC+2 ช่วงฤดูหนาว และ UTC+3 ช่วงฤดูร้อน ทำให้ส่วนต่างจากเวลาไทยเปลี่ยนระหว่าง 5 และ 4 ชั่วโมง

## คำถามที่พบบ่อย

**ตลาดหุ้นเทลอาวีฟเปิดกี่โมงตามเวลาไทย?**
วันจันทร์–พฤหัสบดี ประมาณ 09:59–17:25 เวลาเทลอาวีฟ ซึ่งเท่ากับ 14:59–22:25 ตามเวลาไทยช่วงฤดูหนาว และ 13:59–21:25 ช่วงฤดูร้อน ส่วนวันศุกร์ปิดประมาณ 13:50 เวลาเทลอาวีฟ

**ตลาดหยุดวันไหนบ้าง?**
วันเสาร์–อาทิตย์ และวันหยุดยิวหลัก เช่น Rosh Hashanah, Yom Kippur, Sukkot, Passover และ Shavuot รวมถึงวันก่อนวันหยุดเหล่านั้น

**ข้อมูลนี้แม่นยำแค่ไหน?**
ชั่วโมงซื้อขายอ้างอิงจากประกาศสาธารณะของ TASE และผู้ให้บริการด้านการชำระราคา ส่วนวันหยุดเป็นการคำนวณจากปฏิทินฮีบรู อาจคลาดเคลื่อนได้ โปรดตรวจสอบปฏิทินทางการที่ tase.co.il ก่อนซื้อขายจริง และข้อมูลนี้ไม่ใช่คำแนะนำการลงทุน