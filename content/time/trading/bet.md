---
title: เวลาเปิดปิด ตลาดหลักทรัพย์บูดาเปสต์ ออนไลน์ ฟรี
h1: เวลาเปิดปิด ตลาดหลักทรัพย์บูดาเปสต์
description: ดูเวลาเปิดปิด ตลาดหลักทรัพย์บูดาเปสต์แบบเรียลไทม์ พร้อมนับถอยหลัง แปลงเวลาตามเขตเวลาของคุณ วันหยุดตลาด DST และเทียบเวลากับตลาดอื่น ใช้ฟรี ไม่ต้องสมัคร
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-13T09:00:00+07:00'
weight: 216
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิด ตลาดหลักทรัพย์บูดาเปสต์
- เวลาเปิดปิด ตลาดหลักทรัพย์บูดาเปสต์ ออนไลน์
- เวลาและนาฬิกา
---
<div class="bt" id="bt-app">
<style>
.bt{--bt-line:rgba(128,128,128,.35);--bt-soft:rgba(128,128,128,.12);--bt-ok:#15803d;--bt-wn:#b45309;--bt-bd:#b91c1c;--bt-ac:#1d4ed8;font-size:15px;line-height:1.55;margin:16px 0;max-width:100%}
@media (prefers-color-scheme:dark){.bt{--bt-ok:#4ade80;--bt-wn:#fbbf24;--bt-bd:#f87171;--bt-ac:#60a5fa}}
.bt *{box-sizing:border-box}
.bt-card{border:1px solid var(--bt-line);border-radius:12px;padding:14px 16px;margin:12px 0}
.bt-card h2{font-size:1.05rem;margin:0 0 8px;padding:0;border:0}
.bt-status{font-size:1.7rem;font-weight:700;line-height:1.3}
.bt-open{color:var(--bt-ok)}
.bt-pre{color:var(--bt-wn)}
.bt-closed,.bt-holiday,.bt-weekend{color:var(--bt-bd)}
.bt-sub{margin-top:4px;opacity:.85}
.bt-count{margin-top:8px;font-size:1.25rem;font-variant-numeric:tabular-nums;font-weight:600}
.bt-clocks{display:flex;flex-wrap:wrap;gap:8px 24px;margin-top:10px;font-variant-numeric:tabular-nums}
.bt-clocks div{min-width:220px}
.bt-clocks small{display:block;opacity:.7}
.bt-ctrl{display:flex;flex-wrap:wrap;gap:10px 16px;align-items:center}
.bt-ctrl label{display:flex;flex-direction:column;gap:2px;font-size:.85rem;opacity:.9}
.bt select,.bt input[type=time]{font:inherit;padding:6px 8px;border:1px solid var(--bt-line);border-radius:8px;background:transparent;color:inherit;color-scheme:light dark;max-width:100%}
.bt-chk{flex-direction:row!important;align-items:center;gap:6px!important}
.bt-btn{font:inherit;cursor:pointer;padding:7px 12px;border:1px solid var(--bt-line);border-radius:8px;background:var(--bt-soft);color:inherit}
.bt-btn:hover{border-color:var(--bt-ac)}
.bt-tl{position:relative;height:34px;border:1px solid var(--bt-line);border-radius:8px;background:var(--bt-soft);overflow:hidden}
.bt-seg{position:absolute;top:0;bottom:0;opacity:.8}
.bt-seg-main{background:var(--bt-ok)}
.bt-seg-pre{background:var(--bt-wn)}
.bt-now{position:absolute;top:0;bottom:0;width:2px;background:var(--bt-bd)}
.bt-tl-lab{display:flex;justify-content:space-between;font-size:.75rem;opacity:.75;margin-top:4px;font-variant-numeric:tabular-nums}
.bt-legend{display:flex;flex-wrap:wrap;gap:4px 16px;font-size:.8rem;margin-top:6px;opacity:.85}
.bt-dot{display:inline-block;width:10px;height:10px;border-radius:2px;margin-right:4px}
.bt-scroll{overflow-x:auto}
.bt-tbl{width:100%;border-collapse:collapse;font-variant-numeric:tabular-nums}
.bt-tbl th,.bt-tbl td{padding:7px 8px;border-bottom:1px solid var(--bt-line);text-align:left;vertical-align:top}
.bt-tbl tr.bt-hi td{background:var(--bt-soft);font-weight:600}
.bt-list{list-style:none;margin:0;padding:0}
.bt-list li{display:flex;flex-wrap:wrap;justify-content:space-between;gap:2px 12px;padding:6px 0;border-bottom:1px solid var(--bt-line)}
.bt-muted{opacity:.75;font-size:.85rem}
.bt-row{display:flex;flex-wrap:wrap;gap:10px;align-items:flex-end}
.bt-out{margin-top:8px;font-weight:600}
</style>
<div class="bt-card">
<div class="bt-status bt-closed" id="bt-status">กำลังโหลด…</div>
<div class="bt-sub" id="bt-sub"></div>
<div class="bt-count" id="bt-count"></div>
<div class="bt-clocks">
<div><small>เวลาที่บูดาเปสต์</small><span id="bt-clk-bud">–</span></div>
<div><small id="bt-usr-lab">เวลาของคุณ</small><span id="bt-clk-usr">–</span></div>
</div>
</div>
<div class="bt-card">
<div class="bt-ctrl">
<label>เขตเวลาของคุณ<select id="bt-tz"></select></label>
<label>รูปแบบเวลา<select id="bt-fmt"><option value="24">24 ชั่วโมง</option><option value="12">12 ชั่วโมง (AM/PM)</option></select></label>
<label class="bt-chk"><input type="checkbox" id="bt-ntf"> แจ้งเตือนเมื่อตลาดเปิด/ปิด (ขณะเปิดหน้านี้ไว้)</label>
</div>
<div class="bt-muted" id="bt-ntf-msg"></div>
</div>
<div class="bt-card">
<h2>ไทม์ไลน์ 24 ชั่วโมง (ตามเขตเวลาของคุณ)</h2>
<div class="bt-tl" id="bt-tl"></div>
<div class="bt-tl-lab" id="bt-tl-lab"></div>
<div class="bt-legend"><span><i class="bt-dot" style="background:var(--bt-ok)"></i>ซื้อขายต่อเนื่อง</span><span><i class="bt-dot" style="background:var(--bt-wn)"></i>ก่อนเปิด (โดยประมาณ)</span><span><i class="bt-dot" style="background:var(--bt-bd)"></i>เวลาปัจจุบัน</span></div>
</div>
<div class="bt-card">
<h2 id="bt-sess-cap">ช่วงซื้อขาย</h2>
<div class="bt-scroll" id="bt-sess"></div>
</div>
<div class="bt-card">
<h2>เปรียบเทียบเวลากับตลาดอื่น (ช่วงซ้อนทับ)</h2>
<div class="bt-row"><label class="bt-ctrl">ตลาดที่ต้องการเทียบ<select id="bt-ov-sel"></select></label></div>
<div class="bt-out" id="bt-ov-out"></div>
<div class="bt-muted">คำนวณจากเวลาซื้อขายปกติ โดยไม่รวมวันหยุดของตลาดที่นำมาเทียบ</div>
</div>
<div class="bt-card">
<h2>แปลงเวลา บูดาเปสต์ ↔ เวลาของคุณ</h2>
<div class="bt-row">
<label class="bt-ctrl">ทิศทาง<select id="bt-cv-dir"><option value="b2u">บูดาเปสต์ → เวลาของคุณ</option><option value="u2b">เวลาของคุณ → บูดาเปสต์</option></select></label>
<label class="bt-ctrl">เวลา<input type="time" id="bt-cv-time" value="09:00"></label>
</div>
<div class="bt-out" id="bt-cv-out"></div>
</div>
<div class="bt-card">
<h2>เวลาออมแสง (DST) ครั้งถัดไป</h2>
<div id="bt-dst"></div>
</div>
<div class="bt-card">
<h2>วันหยุดตลาดที่กำลังจะมาถึง</h2>
<ul class="bt-list" id="bt-hol"></ul>
<div class="bt-row" style="margin-top:10px"><button type="button" class="bt-btn" id="bt-ics">ดาวน์โหลดวันหยุด (.ics) ลงปฏิทิน</button></div>
<div class="bt-muted" id="bt-hol-note"></div>
</div>
<div class="bt-muted">ข้อมูลเพื่อการอ้างอิงเท่านั้น ไม่ใช่คำแนะนำการลงทุน โปรดตรวจสอบกับประกาศของ Budapest Stock Exchange และโบรกเกอร์ของคุณก่อนซื้อขายทุกครั้ง การปิดที่ประกาศกะทันหันไม่รวมอยู่ในเครื่องมือนี้</div>
<noscript>เครื่องมือนี้ต้องเปิดใช้งาน JavaScript เวลาซื้อขายปกติของ BET คือ 09:00–17:00 น. ตามเวลาบูดาเปสต์ (จันทร์–ศุกร์ ยกเว้นวันหยุดตลาด)</noscript>
<script>
(function(){
'use strict';
var BUD='Europe/Budapest';
var WD={Sun:0,Mon:1,Tue:2,Wed:3,Thu:4,Fri:5,Sat:6};
var TH_M=['ม.ค.','ก.พ.','มี.ค.','เม.ย.','พ.ค.','มิ.ย.','ก.ค.','ส.ค.','ก.ย.','ต.ค.','พ.ย.','ธ.ค.'];
var TH_D=['อา.','จ.','อ.','พ.','พฤ.','ศ.','ส.'];
var HOL=[
['2026-01-01','วันขึ้นปีใหม่'],
['2026-04-03','วันศุกร์ประเสริฐ (Good Friday)'],
['2026-04-06','วันจันทร์อีสเตอร์ (Easter Monday)'],
['2026-05-01','วันแรงงาน'],
['2026-05-25','วันจันทร์วิตซัน (Whit Monday)'],
['2026-08-20','วันสถาปนารัฐ (Saint Stephen Day)'],
['2026-08-21','วันหยุดคั่น (ต่อเนื่องวันสถาปนารัฐ)'],
['2026-10-23','วันชาติ (วันสาธารณรัฐ)'],
['2026-12-24','วันคริสต์มาสอีฟ'],
['2026-12-25','วันคริสต์มาส'],
['2026-12-31','วันสิ้นปี (New Year Eve)'],
['2027-01-01','วันขึ้นปีใหม่'],
['2027-03-15','วันชาติ (วันปฏิวัติ 1848)'],
['2027-03-26','วันศุกร์ประเสริฐ (Good Friday)'],
['2027-03-29','วันจันทร์อีสเตอร์ (Easter Monday)'],
['2027-05-17','วันจันทร์วิตซัน (Whit Monday)'],
['2027-08-20','วันสถาปนารัฐ (Saint Stephen Day)'],
['2027-11-01','วันนักบุญทั้งปวง (All Saints Day)'],
['2027-12-24','วันคริสต์มาสอีฟ'],
['2027-12-31','วันสิ้นปี (New Year Eve)']
];
var HS={},HN={};
var EX=[
{n:'NYSE / Nasdaq (สหรัฐอเมริกา)',tz:'America/New_York',s:[[9,30,16,0]]},
{n:'ตลาดหลักทรัพย์ลอนดอน (LSE)',tz:'Europe/London',s:[[8,0,16,30]]},
{n:'Xetra / แฟรงก์เฟิร์ต (เยอรมนี)',tz:'Europe/Berlin',s:[[9,0,17,30]]},
{n:'ตลาดหลักทรัพย์แห่งประเทศไทย (SET)',tz:'Asia/Bangkok',s:[[10,0,12,30],[14,30,16,30]]},
{n:'ตลาดหลักทรัพย์อินโดนีเซีย (IDX)',tz:'Asia/Jakarta',s:[[9,0,12,0],[13,30,15,50]],f:[[9,0,11,30],[14,0,15,50]]},
{n:'ตลาดหลักทรัพย์สิงคโปร์ (SGX)',tz:'Asia/Singapore',s:[[9,0,17,0]]},
{n:'ตลาดหลักทรัพย์ฮ่องกง (HKEX)',tz:'Asia/Hong_Kong',s:[[9,30,12,0],[13,0,16,0]]},
{n:'ตลาดหลักทรัพย์โตเกียว (TSE)',tz:'Asia/Tokyo',s:[[9,0,11,30],[12,30,15,30]]}
];
var ZONES=[
['Asia/Bangkok','กรุงเทพฯ / ฮานอย'],
['Asia/Jakarta','จาการ์ตา (WIB)'],
['Asia/Makassar','มากัสซาร์ (WITA)'],
['Asia/Jayapura','จายาปุระ (WIT)'],
['Asia/Singapore','สิงคโปร์'],
['Asia/Kuala_Lumpur','กัวลาลัมเปอร์'],
['Asia/Manila','มะนิลา'],
['Asia/Hong_Kong','ฮ่องกง'],
['Asia/Shanghai','จีน (ปักกิ่ง)'],
['Asia/Tokyo','โตเกียว'],
['Asia/Seoul','โซล'],
['Asia/Kolkata','อินเดีย'],
['Asia/Dubai','ดูไบ'],
['Europe/Budapest','บูดาเปสต์'],
['Europe/London','ลอนดอน'],
['Europe/Berlin','เบอร์ลิน / ปารีส'],
['America/New_York','นิวยอร์ก'],
['America/Chicago','ชิคาโก'],
['America/Los_Angeles','ลอสแอนเจลิส'],
['Australia/Sydney','ซิดนีย์'],
['UTC','UTC']
];
var LBL={open:['🟢','เปิดทำการ'],pre:['🟡','ช่วงก่อนเปิด (Pre-open)'],closed:['🔴','ปิดทำการ'],holiday:['🔴','ปิด – วันหยุดตลาด'],weekend:['🔴','ปิด – วันหยุดสุดสัปดาห์']};
var uz='Asia/Bangkok',h12=false,tlS=0,tlE=0,nowEl=null,lastMin=-1,lastCode=null,fcache={};
function $(id){return document.getElementById(id);}
function pad(n){return (n>9?'':'0')+n;}
function el(tag,cls,txt){var e=document.createElement(tag);if(cls){e.className=cls;}if(txt!==undefined){e.textContent=txt;}return e;}
function clear(n){while(n.firstChild){n.removeChild(n.firstChild);}}
function store(k,v){try{window.localStorage.setItem(k,v);}catch(e){}}
function load(k){try{return window.localStorage.getItem(k);}catch(e){return null;}}
function tzParts(ms,tz){
var f=fcache[tz],p,o={},i;
if(!f){f=new Intl.DateTimeFormat('en-US',{timeZone:tz,hourCycle:'h23',year:'numeric',month:'2-digit',day:'2-digit',hour:'2-digit',minute:'2-digit',second:'2-digit',weekday:'short'});fcache[tz]=f;}
p=f.formatToParts(new Date(ms));
for(i=0;p.length>i;i++){o[p[i].type]=p[i].value;}
return {y:+o.year,m:+o.month,d:+o.day,h:(+o.hour)%24,mi:+o.minute,s:+o.second,wd:WD[o.weekday]};
}
function tzOff(ms,tz){var p=tzParts(ms,tz);return Date.UTC(p.y,p.m-1,p.d,p.h,p.mi,p.s)-Math.floor(ms/1000)*1000;}
function zonedToUtc(y,m,d,h,mi,tz){
var g=Date.UTC(y,m-1,d,h,mi),o=tzOff(g,tz),t=g-o,o2=tzOff(t,tz);
if(o2!==o){t=g-o2;}
return t;
}
function addD(c,n){var t=new Date(Date.UTC(c.y,c.m-1,c.d+n));return {y:t.getUTCFullYear(),m:t.getUTCMonth()+1,d:t.getUTCDate()};}
function key(c){return c.y+'-'+pad(c.m)+'-'+pad(c.d);}
function dow(c){return new Date(Date.UTC(c.y,c.m-1,c.d)).getUTCDay();}
function dayDiff(a,b){return Math.round((Date.UTC(a.y,a.m-1,a.d)-Date.UTC(b.y,b.m-1,b.d))/86400000);}
function isTrading(c){var w=dow(c);return w!==0&&w!==6&&!HS[key(c)];}
function fmtDate(c){return TH_D[dow(c)]+' '+c.d+' '+TH_M[c.m-1]+' '+c.y;}
function fmtT(ms,tz,sec){
var p=tzParts(ms,tz),h=p.h,ap='';
if(h12){ap=h>=12?' PM':' AM';h=h%12;if(h===0){h=12;}return h+':'+pad(p.mi)+(sec?':'+pad(p.s):'')+ap;}
return pad(h)+':'+pad(p.mi)+(sec?':'+pad(p.s):'');
}
function shiftTxt(ms,c,tz){
var p=tzParts(ms,tz),d=dayDiff({y:p.y,m:p.m,d:p.d},c);
if(d===0){return '';}
return d>0?' (+'+d+' วัน)':' (−'+Math.abs(d)+' วัน)';
}
function utcLabel(tz,ms){
var o=Math.round(tzOff(ms,tz)/60000),a=Math.abs(o),s=o>=0?'+':'−';
return 'UTC'+s+Math.floor(a/60)+(a%60?':'+pad(a%60):'');
}
function dur(ms){
var s=Math.max(0,Math.floor(ms/1000)),d=Math.floor(s/86400),h=Math.floor((s%86400)/3600),m=Math.floor((s%3600)/60);
return (d>0?d+' วัน ':'')+pad(h)+':'+pad(m)+':'+pad(s%60);
}
function nextOpenAfter(c){
var n,x;
for(n=1;15>n;n++){x=addD(c,n);if(isTrading(x)){return {c:x,ts:zonedToUtc(x.y,x.m,x.d,9,0,BUD)};}}
return {c:addD(c,15),ts:zonedToUtc(c.y,c.m,c.d+15,9,0,BUD)};
}
function getState(now){
var p=tzParts(now,BUD),c={y:p.y,m:p.m,d:p.d},t=p.h*60+p.mi,nx;
if(isTrading(c)){
if(t>=540&&1020>t){return {c:'open',ts:zonedToUtc(c.y,c.m,c.d,17,0,BUD),k:'close',day:c};}
if(t>=510&&540>t){return {c:'pre',ts:zonedToUtc(c.y,c.m,c.d,9,0,BUD),k:'open',day:c};}
if(510>t){return {c:'closed',ts:zonedToUtc(c.y,c.m,c.d,9,0,BUD),k:'open',day:c};}
nx=nextOpenAfter(c);
return {c:'closed',ts:nx.ts,k:'open',day:c,nd:nx.c};
}
nx=nextOpenAfter(c);
return {c:HS[key(c)]?'holiday':'weekend',ts:nx.ts,k:'open',day:c,nd:nx.c,hn:HN[key(c)]};
}
function refDay(now){var s=getState(now);return s.nd?s.nd:s.day;}
function clockText(now,tz){
var p=tzParts(now,tz);
return TH_D[p.wd]+' '+p.d+' '+TH_M[p.m-1]+' '+p.y+' · '+fmtT(now,tz,true);
}
function tick(){
var now=Date.now(),st=getState(now),L=LBL[st.c],sub='',cnt='',mk,u=$('bt-status');
u.className='bt-status bt-'+st.c;
u.textContent=L[0]+' '+L[1];
if(st.c==='open'){sub='ซื้อขายต่อเนื่อง 09:00–17:00 น. (เวลาบูดาเปสต์)';cnt='ปิดตลาดใน '+dur(st.ts-now);}
else if(st.c==='pre'){sub='ช่วงก่อนเปิดราว 08:30–09:00 น. (เวลาบูดาเปสต์)';cnt='เริ่มซื้อขายต่อเนื่องใน '+dur(st.ts-now);}
else if(st.c==='closed'){sub='เวลาซื้อขายปกติ 09:00–17:00 น. (เวลาบูดาเปสต์)';cnt='เปิดตลาดใน '+dur(st.ts-now);}
else if(st.c==='holiday'){sub=(st.hn||'วันหยุดตลาด')+' · เปิดอีกครั้ง '+fmtDate(st.nd);cnt='เปิดตลาดใน '+dur(st.ts-now);}
else{sub='ตลาดเปิดอีกครั้ง '+fmtDate(st.nd);cnt='เปิดตลาดใน '+dur(st.ts-now);}
$('bt-sub').textContent=sub;
$('bt-count').textContent=cnt;
$('bt-clk-bud').textContent=clockText(now,BUD)+' ('+(tzOff(now,BUD)===3600000?'CET':'CEST')+', '+utcLabel(BUD,now)+')';
$('bt-clk-usr').textContent=clockText(now,uz)+' ('+utcLabel(uz,now)+')';
if(nowEl&&tlE>tlS){nowEl.style.left=(Math.min(100,Math.max(0,(now-tlS)/(tlE-tlS)*100)))+'%';}
mk=Math.floor(now/60000);
if(mk!==lastMin){lastMin=mk;renderStatic();}
if(lastCode!==null&&lastCode!==st.c){notifyChange(st.c);}
lastCode=st.c;
}
function notifyChange(code){
var c=$('bt-ntf');
if(!c.checked){return;}
try{
if(window.Notification&&Notification.permission==='granted'){new Notification('ตลาดหลักทรัพย์บูดาเปสต์: '+LBL[code][1]);}
}catch(e){}
}
function renderTimeline(){
var now=Date.now(),pu=tzParts(now,uz),c={y:pu.y,m:pu.m,d:pu.d},n=addD(c,1),box=$('bt-tl'),lab=$('bt-tl-lab'),pb=tzParts(now,BUD),bc={y:pb.y,m:pb.m,d:pb.d},dd,b,i,j,sg,a,z,e,hr,span,SEG=[[8,30,9,0,'pre','ก่อนเปิด'],[9,0,17,0,'main','ซื้อขายต่อเนื่อง']];
tlS=zonedToUtc(c.y,c.m,c.d,0,0,uz);
tlE=zonedToUtc(n.y,n.m,n.d,0,0,uz);
span=tlE-tlS;
clear(box);clear(lab);
for(dd=-1;1>=dd;dd++){
b=addD(bc,dd);
if(!isTrading(b)){continue;}
for(j=0;SEG.length>j;j++){
sg=SEG[j];
a=Math.max(tlS,zonedToUtc(b.y,b.m,b.d,sg[0],sg[1],BUD));
z=Math.min(tlE,zonedToUtc(b.y,b.m,b.d,sg[2],sg[3],BUD));
if(z>a){
e=el('div','bt-seg bt-seg-'+sg[4]);
e.style.left=((a-tlS)/span*100)+'%';
e.style.width=((z-a)/span*100)+'%';
e.title=sg[5]+' '+fmtT(a,uz)+'–'+fmtT(z,uz);
box.appendChild(e);
}
}
}
nowEl=el('div','bt-now');
box.appendChild(nowEl);
for(i=0;9>i;i++){
hr=(i*3)%24;
lab.appendChild(el('span','',h12?((hr%12)||12)+(hr>=12?'p':'a'):pad(hr)));
}
}
function renderSessions(){
var now=Date.now(),r=refDay(now),rows=[['ก่อนเปิด (Pre-open) โดยประมาณ',8,30,9,0],['ซื้อขายต่อเนื่อง (Continuous trading)',9,0,17,0]],box=$('bt-sess'),t=el('table','bt-tbl'),hd=el('thead'),hr=el('tr'),tb=el('tbody'),i,s,e,tr,hi;
$('bt-sess-cap').textContent='ช่วงซื้อขาย – '+fmtDate(r)+(dayDiff(r,tzParts(now,BUD))===0?' (วันนี้)':'');
hr.appendChild(el('th','','ช่วง'));
hr.appendChild(el('th','','เวลาบูดาเปสต์'));
hr.appendChild(el('th','','เวลาของคุณ'));
hd.appendChild(hr);t.appendChild(hd);
for(i=0;rows.length>i;i++){
s=zonedToUtc(r.y,r.m,r.d,rows[i][1],rows[i][2],BUD);
e=zonedToUtc(r.y,r.m,r.d,rows[i][3],rows[i][4],BUD);
hi=now>=s&&e>now;
tr=el('tr',hi?'bt-hi':'');
tr.appendChild(el('td','',rows[i][0]));
tr.appendChild(el('td','',pad(rows[i][1])+':'+pad(rows[i][2])+'–'+pad(rows[i][3])+':'+pad(rows[i][4])));
tr.appendChild(el('td','',fmtT(s,uz)+'–'+fmtT(e,uz)+shiftTxt(s,r,uz)));
tb.appendChild(tr);
}
t.appendChild(tb);
clear(box);box.appendChild(t);
}
function exInt(ex,c){
var w=dow(c),arr=(w===5&&ex.f)?ex.f:ex.s,out=[],i,a;
if(w===0||w===6){return out;}
for(i=0;arr.length>i;i++){a=arr[i];out.push([zonedToUtc(c.y,c.m,c.d,a[0],a[1],ex.tz),zonedToUtc(c.y,c.m,c.d,a[2],a[3],ex.tz)]);}
return out;
}
function renderOverlap(){
var out=$('bt-ov-out'),ex=EX[+$('bt-ov-sel').value],r=refDay(Date.now()),bs=zonedToUtc(r.y,r.m,r.d,9,0,BUD),be=zonedToUtc(r.y,r.m,r.d,17,0,BUD),res=[],dd,iv,i,a,b,tot=0,m,txt=[];
for(dd=-1;1>=dd;dd++){
iv=exInt(ex,addD(r,dd));
for(i=0;iv.length>i;i++){a=Math.max(bs,iv[i][0]);b=Math.min(be,iv[i][1]);if(b>a){res.push([a,b]);}}
}
clear(out);
if(res.length===0){out.textContent='วันที่ '+fmtDate(r)+': ไม่มีช่วงเวลาที่ BET และ '+ex.n+' เปิดพร้อมกัน';return;}
for(i=0;res.length>i;i++){tot+=res[i][1]-res[i][0];txt.push(fmtT(res[i][0],uz)+'–'+fmtT(res[i][1],uz)+shiftTxt(res[i][0],r,uz));}
m=Math.round(tot/60000);
out.textContent='วันที่ '+fmtDate(r)+' ช่วงที่เปิดพร้อมกัน (เวลาของคุณ): '+txt.join(' และ ')+' · รวม '+Math.floor(m/60)+' ชม. '+(m%60)+' นาที';
}
function renderConv(){
var dir=$('bt-cv-dir').value,v=$('bt-cv-time').value,out=$('bt-cv-out'),fz=dir==='b2u'?BUD:uz,tz2=dir==='b2u'?uz:BUD,pr,hh,mm,now=Date.now(),pf,c,ms,pb,tm,st;
if(!v||v.indexOf(':')===-1){out.textContent='กรุณาใส่เวลา';return;}
pr=v.split(':');hh=+pr[0];mm=+pr[1];
pf=tzParts(now,fz);c={y:pf.y,m:pf.m,d:pf.d};
ms=zonedToUtc(c.y,c.m,c.d,hh,mm,fz);
pb=tzParts(ms,BUD);tm=pb.h*60+pb.mi;
st=(tm>=540&&1020>tm)?'อยู่ในช่วงซื้อขายต่อเนื่องของ BET':'อยู่นอกช่วงซื้อขายต่อเนื่องของ BET';
out.textContent=pad(hh)+':'+pad(mm)+' '+(dir==='b2u'?'ที่บูดาเปสต์ = ':'ของคุณ = ')+fmtT(ms,tz2)+(dir==='b2u'?' ตามเวลาของคุณ':' ที่บูดาเปสต์')+shiftTxt(ms,c,tz2)+' · '+st;
}
function lastSun(y,m){var d=new Date(Date.UTC(y,m,0));return d.getUTCDate()-d.getUTCDay();}
function renderDst(){
var now=Date.now(),cy=new Date(now).getUTCFullYear(),cand=[],y,best=null,i,oB,oA,gN,gA,box=$('bt-dst'),pt,c,dd;
for(y=cy;cy+1>=y;y++){cand.push(Date.UTC(y,2,lastSun(y,3),1,0,0));cand.push(Date.UTC(y,9,lastSun(y,10),1,0,0));}
for(i=0;cand.length>i;i++){if(cand[i]>now&&(best===null||best>cand[i])){best=cand[i];}}
oB=tzOff(best-3600000,BUD);oA=tzOff(best+3600000,BUD);
gN=(tzOff(now,uz)-tzOff(now,BUD))/3600000;
gA=(tzOff(best+3600000,uz)-oA)/3600000;
pt=tzParts(best,BUD);c={y:pt.y,m:pt.m,d:pt.d};
dd=Math.ceil((best-now)/86400000);
clear(box);
box.appendChild(el('div','bt-out',(oA>oB?'เริ่มเวลาออมแสง (CET → CEST, UTC+1 → UTC+2)':'สิ้นสุดเวลาออมแสง (CEST → CET, UTC+2 → UTC+1)')+' ในวัน '+fmtDate(c)+' (อีกประมาณ '+dd+' วัน)'));
box.appendChild(el('div','bt-muted','ส่วนต่างเวลาจากบูดาเปสต์ถึงเขตเวลาของคุณ: ตอนนี้ '+gapTxt(gN)+' → หลังเปลี่ยน '+gapTxt(gA)+(gN===gA?' (ไม่เปลี่ยนแปลง)':' (เวลาเปิดปิดตามเวลาของคุณจะขยับ)')));
}
function gapTxt(x){return (x>0?'+':(0>x?'−':'±'))+Math.abs(x)+' ชม.';}
function upcoming(){
var p=tzParts(Date.now(),BUD),tk=key({y:p.y,m:p.m,d:p.d}),out=[],i;
for(i=0;HOL.length>i;i++){if(HOL[i][0]>=tk){out.push(HOL[i]);}}
return out;
}
function renderHolidays(){
var ul=$('bt-hol'),up=upcoming(),p=tzParts(Date.now(),BUD),t={y:p.y,m:p.m,d:p.d},i,li,c,pr,n;
clear(ul);
n=Math.min(6,up.length);
for(i=0;n>i;i++){
pr=up[i][0].split('-');c={y:+pr[0],m:+pr[1],d:+pr[2]};
li=el('li');
li.appendChild(el('span','',fmtDate(c)+' · '+up[i][1]));
li.appendChild(el('span','bt-muted',dayDiff(c,t)===0?'วันนี้':'อีก '+dayDiff(c,t)+' วัน'));
ul.appendChild(li);
}
$('bt-hol-note').textContent=up.length===0?'ยังไม่มีข้อมูลวันหยุดหลังปี 2027 โปรดตรวจสอบประกาศล่าสุดของ BSE':'ข้อมูลวันหยุดถึงสิ้นปี 2027 อ้างอิงประกาศของ BSE (อัปเดต 13 ธ.ค. 2026) ไม่พบวันปิดก่อนเวลาในรายการที่ประกาศไว้';
}
function downloadIcs(){
var up=upcoming(),L=['BEGIN:VCALENDAR','VERSION:2.0','PRODID:-//BET Hours//TH','CALSCALE:GREGORIAN'],i,pr,c,n,st=new Date().toISOString().replace(/[-:]/g,'').split('.')[0]+'Z',blob,a,url;
for(i=0;up.length>i;i++){
pr=up[i][0].split('-');c={y:+pr[0],m:+pr[1],d:+pr[2]};n=addD(c,1);
L.push('BEGIN:VEVENT');
L.push('UID:bet-'+up[i][0]+'@bet-hours');
L.push('DTSTAMP:'+st);
L.push('DTSTART;VALUE=DATE:'+c.y+pad(c.m)+pad(c.d));
L.push('DTEND;VALUE=DATE:'+n.y+pad(n.m)+pad(n.d));
L.push('SUMMARY:BET ปิดทำการ - '+up[i][1]);
L.push('END:VEVENT');
}
L.push('END:VCALENDAR');
blob=new Blob([L.join('\r\n')],{type:'text/calendar;charset=utf-8'});
url=URL.createObjectURL(blob);
a=document.createElement('a');
a.href=url;a.download='bet-holidays.ics';
document.body.appendChild(a);a.click();document.body.removeChild(a);
setTimeout(function(){URL.revokeObjectURL(url);},1500);
}
function renderStatic(){
renderTimeline();renderSessions();renderOverlap();renderConv();renderDst();renderHolidays();
$('bt-usr-lab').textContent='เวลาของคุณ ('+uz.replace(/_/g,' ')+')';
}
function buildZones(){
var sel=$('bt-tz'),now=Date.now(),list=ZONES.slice(),dev='',i,o,found=false;
try{dev=Intl.DateTimeFormat().resolvedOptions().timeZone||'';}catch(e){}
if(dev){for(i=0;list.length>i;i++){if(list[i][0]===dev){found=true;}}if(!found){list.unshift([dev,'เขตเวลาของอุปกรณ์ของคุณ']);}}
clear(sel);
for(i=0;list.length>i;i++){
try{o=el('option','',list[i][1]+' ('+utcLabel(list[i][0],now)+')');o.value=list[i][0];sel.appendChild(o);}catch(e){}
}
return dev;
}
function init(){
var i,sel,o,dev,saved,sv12;
for(i=0;HOL.length>i;i++){HS[HOL[i][0]]=true;HN[HOL[i][0]]=HOL[i][1];}
dev=buildZones();
saved=load('bt_tz');sv12=load('bt_h12');
uz=saved||dev||'Asia/Bangkok';
try{tzParts(Date.now(),uz);}catch(e){uz='Asia/Bangkok';}
h12=sv12==='1';
$('bt-tz').value=uz;
if($('bt-tz').value!==uz){uz='Asia/Bangkok';$('bt-tz').value=uz;}
$('bt-fmt').value=h12?'12':'24';
sel=$('bt-ov-sel');
for(i=0;EX.length>i;i++){o=el('option','',EX[i].n);o.value=String(i);sel.appendChild(o);}
$('bt-tz').addEventListener('change',function(){uz=this.value;store('bt_tz',uz);renderStatic();tick();});
$('bt-fmt').addEventListener('change',function(){h12=this.value==='12';store('bt_h12',h12?'1':'0');renderStatic();tick();});
$('bt-ov-sel').addEventListener('change',renderOverlap);
$('bt-cv-dir').addEventListener('change',renderConv);
$('bt-cv-time').addEventListener('input',renderConv);
$('bt-ics').addEventListener('click',downloadIcs);
$('bt-ntf').addEventListener('change',function(){
var self=this,msg=$('bt-ntf-msg');
msg.textContent='';
if(!self.checked){return;}
if(!window.Notification){self.checked=false;msg.textContent='เบราว์เซอร์นี้ไม่รองรับการแจ้งเตือน';return;}
try{
Notification.requestPermission().then(function(r){
if(r!=='granted'){self.checked=false;msg.textContent='ไม่ได้รับอนุญาตให้แจ้งเตือน โปรดอนุญาตในการตั้งค่าเบราว์เซอร์';}
else{msg.textContent='เปิดการแจ้งเตือนแล้ว (ใช้ได้ขณะที่หน้านี้ยังเปิดอยู่)';}
});
}catch(e){self.checked=false;msg.textContent='ไม่สามารถเปิดการแจ้งเตือนได้';}
});
renderStatic();
tick();
setInterval(tick,1000);
}
try{init();}catch(err){
var s=document.getElementById('bt-sub');
if(s){s.textContent='โหลดเครื่องมือไม่สำเร็จ โปรดรีเฟรชหน้านี้ หรือใช้เบราว์เซอร์เวอร์ชันล่าสุด';}
}
})();
</script>
</div>

## วิธีใช้งานเครื่องมือ

1. **ดูสถานะปัจจุบัน** – การ์ดด้านบนแสดงว่า BET กำลังเปิด ช่วงก่อนเปิด หรือปิดทำการ พร้อมตัวนับถอยหลังไปยังเวลาปิดหรือเวลาเปิดครั้งถัดไป และนาฬิกาทั้งเวลาบูดาเปสต์และเวลาของคุณ
2. **เลือกเขตเวลาและรูปแบบเวลา** – เครื่องมือตรวจจับเขตเวลาจากอุปกรณ์ให้อัตโนมัติ หากต้องการเปลี่ยน ให้เลือกจากเมนู "เขตเวลาของคุณ" และสลับระหว่าง 24 ชั่วโมงกับ 12 ชั่วโมง (AM/PM) ค่าที่เลือกจะถูกจำไว้ในเบราว์เซอร์
3. **อ่านไทม์ไลน์ 24 ชั่วโมง** – แถบสีเขียวคือช่วงซื้อขายต่อเนื่อง สีเหลืองคือช่วงก่อนเปิด เส้นแดงคือเวลาปัจจุบัน ช่วยให้เห็นภาพว่าตลาดเปิดตรงกับช่วงใดของวันคุณ
4. **ตรวจตารางช่วงซื้อขาย** – ตารางแสดงเวลาของวันซื้อขายปัจจุบันหรือวันซื้อขายถัดไป ทั้งเวลาบูดาเปสต์และเวลาของคุณ หากเวลาข้ามวันจะมีเครื่องหมาย (+1 วัน) หรือ (−1 วัน) กำกับ
5. **เปรียบเทียบกับตลาดอื่น** – เลือกตลาดที่ต้องการ เช่น NYSE, LSE หรือ SET เครื่องมือจะคำนวณช่วงเวลาที่ทั้งสองตลาดเปิดพร้อมกัน ซึ่งเป็นช่วงที่สภาพคล่องมักสูงกว่าปกติ
6. **แปลงเวลา** – ใส่เวลาที่ต้องการ แล้วเลือกทิศทางการแปลงระหว่างบูดาเปสต์กับเวลาของคุณ ระบบจะบอกด้วยว่าเวลานั้นอยู่ในช่วงซื้อขายต่อเนื่องหรือไม่
7. **ตรวจ DST และวันหยุด** – ดูวันที่เปลี่ยนเวลาออมแสงครั้งถัดไป และส่วนต่างเวลาก่อนและหลังเปลี่ยน รวมถึงรายการวันหยุดตลาดที่จะมาถึง กดปุ่มดาวน์โหลด .ics เพื่อนำวันหยุดเข้าปฏิทินในโทรศัพท์หรือคอมพิวเตอร์
8. **เปิดการแจ้งเตือน (ไม่บังคับ)** – ติ๊ก "แจ้งเตือนเมื่อตลาดเปิด/ปิด" แล้วอนุญาตการแจ้งเตือนในเบราว์เซอร์ การแจ้งเตือนทำงานขณะที่แท็บนี้ยังเปิดอยู่เท่านั้น

**เคล็ดลับ:** เวลาออมแสงของยุโรปไม่ตรงกับสหรัฐอเมริกา ในช่วงสั้นๆ ของเดือนมีนาคมและตุลาคมต่อปี ส่วนต่างเวลาระหว่างบูดาเปสต์กับนิวยอร์กจะเปลี่ยนไปจากปกติ ควรเช็กเครื่องมือนี้ก่อนวางแผนซื้อขายในสัปดาห์เหล่านั้น

## อธิบายคำศัพท์

| คำศัพท์ | ความหมายโดยย่อ |
| --- | --- |
| BET / BSE | ตลาดหลักทรัพย์บูดาเปสต์ (Budapest Stock Exchange) ตลาดหุ้นหลักของฮังการี ชื่อฮังการีคือ Budapesti Értéktőzsde (BÉT) |
| XBUD | รหัสตลาด (MIC) ของตลาดหลักทรัพย์บูดาเปสต์ ใช้ระบุตลาดในระบบโบรกเกอร์และข้อมูลการเงินสากล |
| BUX | ดัชนีหลักของ BET ใช้ดูภาพรวมการเคลื่อนไหวของหุ้นใหญ่ในตลาด |
| HUF | สกุลเงินฟอรินต์ฮังการี ซึ่งเป็นสกุลเงินที่ใช้ซื้อขายใน BET |
| CET | Central European Time เวลามาตรฐานยุโรปกลาง เท่ากับ UTC+1 ใช้ช่วงฤดูหนาว |
| CEST | Central European Summer Time เวลาออมแสงยุโรปกลาง เท่ากับ UTC+2 ใช้ช่วงฤดูร้อน |
| DST | Daylight Saving Time เวลาออมแสง การเลื่อนนาฬิกาไปข้างหน้า 1 ชั่วโมงในช่วงฤดูร้อน ยุโรปเปลี่ยนวันอาทิตย์สุดท้ายของเดือนมีนาคมและตุลาคม |
| UTC | เวลามาตรฐานสากล ใช้เป็นจุดอ้างอิงในการคำนวณส่วนต่างเวลาของแต่ละเขตเวลา |
| Pre-open | ช่วงก่อนเปิดตลาด ผู้ลงทุนส่งคำสั่งซื้อขายล่วงหน้าได้ แต่ยังไม่มีการจับคู่แบบต่อเนื่อง |
| Opening auction | การประมูลเปิดตลาด ระบบรวมคำสั่งที่ส่งไว้แล้วหาราคาเปิดที่เหมาะสมเพียงราคาเดียว |
| Continuous trading | ช่วงซื้อขายต่อเนื่อง คำสั่งซื้อและขายถูกจับคู่ทันทีเมื่อราคาตรงกัน ของ BET คือ 09:00–17:00 น. เวลาบูดาเปสต์ |
| Closing auction | การประมูลปิดตลาด ช่วงท้ายวันที่ใช้กำหนดราคาปิด |
| Trading holiday | วันหยุดทำการของตลาด ไม่มีการซื้อขาย แม้เป็นวันธรรมดา |
| Early close / Half-day | วันที่ตลาดปิดเร็วกว่าปกติ เช่น ก่อนวันหยุดยาว |
| Overlap | ช่วงเวลาที่ตลาดสองแห่งเปิดพร้อมกัน มักมีปริมาณซื้อขายและความผันผวนสูงขึ้น |
| Order book | สมุดคำสั่งซื้อขาย รายการคำสั่งซื้อและขายที่รอจับคู่ของแต่ละหุ้น |

## คำถามที่พบบ่อย

**ตลาดหลักทรัพย์บูดาเปสต์เปิดกี่โมงตามเวลาไทยและอินโดนีเซีย (WIB)?**
ช่วงซื้อขายต่อเนื่องคือ 09:00–17:00 น. เวลาบูดาเปสต์ ช่วงฤดูหนาว (CET, UTC+1) ตรงกับ 15:00–23:00 น. ตามเวลาไทยและ WIB ส่วนช่วงเวลาออมแสง (CEST, UTC+2) ตรงกับ 14:00–22:00 น. ใช้เครื่องมือด้านบนเพื่อดูค่าที่แม่นยำในวันนั้น

**BET เปิดวันเสาร์หรืออาทิตย์หรือไม่?**
ไม่เปิด ตลาดซื้อขายวันจันทร์ถึงศุกร์ ยกเว้นวันหยุดตลาดที่ BSE ประกาศ

**ปี 2027 BET หยุดวันไหนบ้าง?**
ตามประกาศ BSE ฉบับที่ 443/2026 วันหยุดปี 2027 คือ 1 ม.ค., 15 มี.ค., 26 มี.ค. (วันศุกร์ประเสริฐ), 29 มี.ค. (วันจันทร์อีสเตอร์), 17 พ.ค. (วันจันทร์วิตซัน), 20 ส.ค., 1 พ.ย., 24 ธ.ค. และ 31 ธ.ค.

**ปลายปี 2026 ตลาดหยุดวันไหน?**
ข้อมูลที่เครื่องมือใช้ระบุว่าปิดวันที่ 24 ธ.ค., 25 ธ.ค. และ 31 ธ.ค. 2026

**เวลาเปิดปิดเปลี่ยนไปเมื่อมีเวลาออมแสงหรือไม่?**
เวลาท้องถิ่นของ BET ยังเป็น 09:00–17:00 น. เสมอ แต่เวลาตามเขตเวลาของคุณจะขยับ 1 ชั่วโมง เพราะประเทศที่ไม่มีเวลาออมแสง เช่น ไทยและอินโดนีเซีย ไม่เปลี่ยนนาฬิกาตาม

**ช่วงก่อนเปิดตลาดคือกี่โมง?**
ในเครื่องมือนี้ใช้ช่วงประมาณ 08:30–09:00 น. เวลาบูดาเปสต์ ซึ่งเป็นค่าโดยประมาณ ระยะเวลาและรายละเอียดของแต่ละช่วงอาจต่างกันตามประเภทหลักทรัพย์ และโบรกเกอร์แต่ละรายอาจรับคำสั่งไม่ตรงกัน ควรตรวจสอบกับโบรกเกอร์

## แหล่งข้อมูลและข้อจำกัด

- เวลาซื้อขายและรายการวันหยุดอ้างอิงจากประกาศของ [Budapest Stock Exchange](https://www.bse.hu/) และมติ BSE เรื่องวันหยุดปี 2027 ที่ bet.hu
- การปิดที่ประกาศกะทันหัน เช่น ปัญหาระบบหรือเหตุฉุกเฉิน ไม่รวมอยู่ในเครื่องมือนี้
- ช่วงเวลาที่ตลาดอื่นเปิดทำการในส่วนเปรียบเทียบเป็นเวลาปกติโดยประมาณ ไม่รวมวันหยุดของตลาดนั้น
- เนื้อหานี้ไม่ใช่คำแนะนำด้านการลงทุน