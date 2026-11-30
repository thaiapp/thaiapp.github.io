---
title: เวลาเปิดปิด ตลาดหลักทรัพย์นิวซีแลนด์ ออนไลน์ ฟรี
h1: เวลาเปิดปิด ตลาดหลักทรัพย์นิวซีแลนด์
description: ดูเวลาเปิดปิดตลาดหลักทรัพย์นิวซีแลนด์ (NZX) แบบเรียลไทม์ พร้อมนับถอยหลัง แปลงเป็นเวลาไทย ดูตารางเซสชัน วันหยุด วันซื้อขายครึ่งวัน และวันเปลี่ยนเวลา ใช้ฟรี
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-11-30T08:20:00+07:00'
weight: 180
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิด ตลาดหลักทรัพย์นิวซีแลนด์
- เวลาเปิดปิด ตลาดหลักทรัพย์นิวซีแลนด์ ออนไลน์
- เวลาและนาฬิกา
---
<style>
.nzx{--fg:#1a1d23;--mut:#5b6472;--bd:#d9dee6;--card:#f6f8fb;--ok:#0a6b34;--okbg:#ddf4e6;--wn:#8a5200;--wnbg:#fff0cf;--er:#a8231b;--erbg:#fde5e2;--ac:#1d4ed8;max-width:880px;margin:0 auto 24px;font-family:inherit;line-height:1.5}
@media (prefers-color-scheme:dark){.nzx{--fg:#e9edf3;--mut:#a3adbb;--bd:#2f3744;--card:#171b22;--ok:#6fe0a0;--okbg:#0f3322;--wn:#ffcc7a;--wnbg:#3a2a0c;--er:#ff9d94;--erbg:#3b1512;--ac:#8fb0ff}}
.nzx *{box-sizing:border-box}
.nzx-card{background:var(--card);color:var(--fg);border:1px solid var(--bd);border-radius:14px;padding:18px;margin:0 0 14px}
.nzx-card h2{font-size:1.05rem;margin:0 0 10px;padding:0;border:0;color:var(--fg)}
.nzx-hero{text-align:center}
.nzx-badge{display:inline-block;padding:6px 18px;border-radius:999px;font-weight:700;font-size:1.1rem}
.nzx-s-open{background:var(--okbg);color:var(--ok)}
.nzx-s-pre{background:var(--wnbg);color:var(--wn)}
.nzx-s-closed{background:var(--erbg);color:var(--er)}
.nzx-reason{margin:8px 0 0;color:var(--mut);font-size:.95rem;min-height:1.4em}
.nzx-count-label{margin-top:12px;color:var(--mut);font-size:.95rem}
.nzx-count{font-family:ui-monospace,Menlo,Consolas,monospace;font-weight:700;font-size:clamp(2rem,9vw,3.6rem);line-height:1.2;letter-spacing:.02em}
.nzx-clocks{display:flex;flex-wrap:wrap;gap:12px;justify-content:center;margin-top:14px}
.nzx-clocks div{flex:1 1 220px;border:1px solid var(--bd);border-radius:10px;padding:10px}
.nzx-clocks span{display:block;color:var(--mut);font-size:.85rem}
.nzx-clocks strong{display:block;font-family:ui-monospace,Menlo,Consolas,monospace;font-size:1.6rem}
.nzx-clocks small{color:var(--mut)}
.nzx-diff{margin-top:10px;color:var(--mut);font-size:.9rem}
.nzx-row{display:flex;flex-wrap:wrap;gap:8px;align-items:center;justify-content:center;margin-top:12px}
.nzx select,.nzx input,.nzx button{font:inherit;color:var(--fg);background:transparent;border:1px solid var(--bd);border-radius:8px;padding:7px 10px;max-width:100%}
.nzx button{cursor:pointer;background:var(--bg,transparent)}
.nzx button:hover,.nzx button:focus-visible{border-color:var(--ac);color:var(--ac)}
.nzx-scroll{overflow-x:auto}
.nzx table{width:100%;border-collapse:collapse;font-size:.95rem}
.nzx th,.nzx td{text-align:left;padding:8px 10px;border-bottom:1px solid var(--bd);vertical-align:top}
.nzx th{color:var(--mut);font-weight:600;white-space:nowrap}
.nzx-closed{color:var(--er);font-weight:600}
.nzx-note{color:var(--mut);font-size:.85rem;margin:8px 0 0}
.nzx ul.nzx-list{margin:0;padding-left:1.2em}
.nzx ul.nzx-list li{margin:4px 0}
.nzx-fs:fullscreen{background:var(--bg,#fff);overflow:auto;padding:16px}
</style>
<div class="nzx" id="nzx-app">
<div class="nzx-card nzx-hero">
<div class="nzx-badge nzx-s-closed" id="nzx-badge" role="status" aria-live="polite">กำลังโหลด...</div>
<p class="nzx-reason" id="nzx-reason"></p>
<div class="nzx-count-label" id="nzx-count-label"></div>
<div class="nzx-count" id="nzx-count">--:--:--</div>
<div class="nzx-clocks">
<div><span>เวลานิวซีแลนด์ <b id="nzx-nz-abbr"></b></span><strong id="nzx-nz-time">--:--:--</strong><small id="nzx-nz-date"></small></div>
<div><span>เวลาของคุณ <b id="nzx-my-abbr"></b></span><strong id="nzx-my-time">--:--:--</strong><small id="nzx-my-date"></small></div>
</div>
<div class="nzx-diff" id="nzx-diff"></div>
<div class="nzx-row">
<label>โซนเวลาของคุณ <select id="nzx-tz"></select></label>
<button type="button" id="nzx-fs">เต็มหน้าจอ</button>
</div>
</div>
<div class="nzx-card">
<h2>ตารางเซสชันรายวัน</h2>
<div class="nzx-row" style="margin:0 0 10px;justify-content:flex-start">
<button type="button" id="nzx-prev" aria-label="วันก่อนหน้า">&lsaquo;</button>
<input type="date" id="nzx-date" aria-label="เลือกวันที่">
<button type="button" id="nzx-next" aria-label="วันถัดไป">&rsaquo;</button>
<button type="button" id="nzx-today">วันนี้</button>
<strong id="nzx-sel-label"></strong>
</div>
<div class="nzx-scroll"><table>
<thead><tr><th>เซสชัน</th><th>เวลานิวซีแลนด์</th><th>เวลาของคุณ</th></tr></thead>
<tbody id="nzx-sessions"></tbody>
</table></div>
<p class="nzx-note" id="nzx-sel-note"></p>
</div>
<div class="nzx-card">
<h2>ภาพรวม 7 วันข้างหน้า (ช่วงซื้อขายปกติ)</h2>
<div class="nzx-scroll"><table>
<thead><tr><th>วันที่ (NZ)</th><th>สถานะ</th><th>เวลา NZ</th><th>เวลาของคุณ</th></tr></thead>
<tbody id="nzx-week"></tbody>
</table></div>
</div>
<div class="nzx-card">
<h2>แปลงเวลา</h2>
<div class="nzx-row" style="justify-content:flex-start;margin:0">
<select id="nzx-cv-dir" aria-label="ทิศทางการแปลง"><option value="nz">เวลานิวซีแลนด์ เป็นเวลาของคุณ</option><option value="my">เวลาของคุณ เป็นเวลานิวซีแลนด์</option></select>
<input type="time" id="nzx-cv-in" value="10:00" aria-label="เวลาที่ต้องการแปลง">
<strong id="nzx-cv-out"></strong>
</div>
<p class="nzx-note">คำนวณตามวันที่ที่เลือกในตารางเซสชัน จึงรวมการเปลี่ยนเวลาฤดูร้อนไว้แล้ว</p>
</div>
<div class="nzx-card">
<h2>วันหยุดและวันซื้อขายครึ่งวันที่ใกล้ถึง</h2>
<ul class="nzx-list" id="nzx-hol"></ul>
<p class="nzx-note">* วันหยุดปี 2027 คำนวณจากวันหยุดราชการของนิวซีแลนด์ โปรดตรวจสอบกับประกาศของ NZX อีกครั้ง</p>
</div>
<div class="nzx-card">
<h2>การเปลี่ยนเวลา (DST) ครั้งถัดไป</h2>
<div id="nzx-dst"></div>
</div>
<div class="nzx-card">
<h2>เพิ่มลงปฏิทิน</h2>
<div class="nzx-row" style="justify-content:flex-start;margin:0">
<button type="button" id="nzx-ics-open">ดาวน์โหลด .ics เวลาเปิดครั้งถัดไป</button>
<button type="button" id="nzx-ics-close">ดาวน์โหลด .ics เวลาปิดครั้งถัดไป</button>
</div>
<p class="nzx-note">ไฟล์ปฏิทินมีการแจ้งเตือนล่วงหน้า 10 นาที</p>
</div>
<noscript><p>เครื่องมือนี้ต้องเปิดใช้งาน JavaScript</p></noscript>
</div>
<script>
(function(){
'use strict';
var NZ='Pacific/Auckland';
var MY='Asia/Bangkok';
var sel=null;
var today=null;
var lastKey='';
var tlc=null;
var $=function(id){return document.getElementById(id);};
var DAYS=['อาทิตย์','จันทร์','อังคาร','พุธ','พฤหัสบดี','ศุกร์','เสาร์'];
var MON=['ม.ค.','ก.พ.','มี.ค.','เม.ย.','พ.ค.','มิ.ย.','ก.ค.','ส.ค.','ก.ย.','ต.ค.','พ.ย.','ธ.ค.'];
var HOL=[
['2026-01-01','วันขึ้นปีใหม่','c'],
['2026-01-02','วันหลังวันขึ้นปีใหม่','c'],
['2026-02-06','วันไวตางี','c'],
['2026-04-03','วันศุกร์ประเสริฐ','c'],
['2026-04-06','วันจันทร์อีสเตอร์','c'],
['2026-04-27','วันแอนแซกชดเชย','c'],
['2026-06-01','วันเฉลิมพระชนมพรรษากษัตริย์','c'],
['2026-07-10','วันมาตาริกิ','c'],
['2026-10-26','วันแรงงาน','c'],
['2026-12-24','วันก่อนคริสต์มาส','a'],
['2026-12-25','วันคริสต์มาส','c'],
['2026-12-28','วันหยุดชดเชยบ็อกซิงเดย์','c'],
['2026-12-31','วันสิ้นปี','a'],
['2027-01-01','วันขึ้นปีใหม่','c',1],
['2027-01-04','วันหยุดชดเชยหลังวันขึ้นปีใหม่','c',1],
['2027-02-08','วันไวตางี (ชดเชย)','c',1],
['2027-03-26','วันศุกร์ประเสริฐ','c',1],
['2027-03-29','วันจันทร์อีสเตอร์','c',1],
['2027-04-26','วันแอนแซกชดเชย','c',1],
['2027-06-07','วันเฉลิมพระชนมพรรษากษัตริย์','c',1],
['2027-06-25','วันมาตาริกิ','c',1],
['2027-10-25','วันแรงงาน','c',1],
['2027-12-24','วันก่อนคริสต์มาส','a',1],
['2027-12-27','วันหยุดชดเชยคริสต์มาส','c',1],
['2027-12-28','วันหยุดชดเชยบ็อกซิงเดย์','c',1],
['2027-12-31','วันสิ้นปี','a',1]
];
var HM={};
for(var hi=0;HOL.length>hi;hi++){HM[HOL[hi][0]]=HOL[hi];}
var SEG={n:[[510,'pre'],[600,'trade'],[1005,'preclose'],[1020,'adj'],[1050,'enq']],a:[[510,'pre'],[600,'trade'],[765,'preclose'],[780,'adj'],[810,'enq']]};
var ROWS={n:[['Pre-Open',510,600],['Normal Trading',600,1005],['Pre-Close',1005,1020],['Close / Adjust',1020,1050]],a:[['Pre-Open',510,600],['Normal Trading',600,765],['Pre-Close',765,780],['Close / Adjust',780,810]]};
var fmtCache={};
function fmt(tz){if(!fmtCache[tz]){fmtCache[tz]=new Intl.DateTimeFormat('en-GB',{timeZone:tz,hourCycle:'h23',year:'numeric',month:'numeric',day:'numeric',hour:'numeric',minute:'numeric',second:'numeric'});}return fmtCache[tz];}
function part(ms,tz){var ps=fmt(tz).formatToParts(new Date(ms));var o={};for(var i=0;ps.length>i;i++){o[ps[i].type]=ps[i].value;}return {y:+o.year,m:+o.month,d:+o.day,h:(+o.hour)%24,mi:+o.minute,s:+o.second};}
function off(tz,ms){var p=part(ms,tz);return Date.UTC(p.y,p.m-1,p.d,p.h,p.mi,p.s)-Math.floor(ms/1000)*1000;}
function w2u(tz,y,m,d,h,mi){var t=Date.UTC(y,m-1,d,h,mi,0);var o=off(tz,t);var u=t-o;var o2=off(tz,u);if(o2!==o){u=t-o2;}return u;}
function p2(n){return (n>9?'':'0')+n;}
function key(o){return o.y+'-'+p2(o.m)+'-'+p2(o.d);}
function addDay(o,n){var t=new Date(Date.UTC(o.y,o.m-1,o.d)+n*864e5);return {y:t.getUTCFullYear(),m:t.getUTCMonth()+1,d:t.getUTCDate()};}
function wd(o){return new Date(Date.UTC(o.y,o.m-1,o.d)).getUTCDay();}
function diffDays(a,b){return Math.round((Date.UTC(a.y,a.m-1,a.d)-Date.UTC(b.y,b.m-1,b.d))/864e5);}
function fmtDate(o){return DAYS[wd(o)]+' '+o.d+' '+MON[o.m-1]+' '+o.y;}
function hm(min){return p2(Math.floor(min/60))+':'+p2(min%60);}
function tag(dd){return dd===0?'':(dd>0?' (+'+dd+' วัน)':' ('+dd+' วัน)');}
function el(tag,cls,txt){var e=document.createElement(tag);if(cls){e.className=cls;}if(txt!==undefined){e.textContent=txt;}return e;}
function clear(n){while(n.firstChild){n.removeChild(n.firstChild);}}
function addRow(tb,cells){var tr=el('tr');for(var i=0;cells.length>i;i++){tr.appendChild(el('td',null,cells[i]));}tb.appendChild(tr);}
function dayInfo(o){var w=wd(o);var h=HM[key(o)];if(w===0||w===6){return {t:'c',r:'วันเสาร์-อาทิตย์'};}if(h){return {t:h[2],r:h[1],e:!!h[3]};}return {t:'n',r:''};}
function usr(o,min){var u=w2u(NZ,o.y,o.m,o.d,Math.floor(min/60),min%60);var p=part(u,MY);return {txt:p2(p.h)+':'+p2(p.mi),dd:diffDays(p,o)};}
function range(o,a,b){var s=usr(o,a);var e=usr(o,b);return s.txt+(s.dd===e.dd?'':tag(s.dd))+'–'+e.txt+tag(e.dd);}
function okTz(z){try{new Intl.DateTimeFormat('en-GB',{timeZone:z});return true;}catch(e){return false;}}
function timeline(ms){var p=part(ms,NZ);var out=[];for(var i=-2;i!==17;i++){var o=addDay(p,i);var info=dayInfo(o);if(info.t==='c'){continue;}var sg=SEG[info.t];for(var j=0;sg.length>j;j++){out.push({t:w2u(NZ,o.y,o.m,o.d,Math.floor(sg[j][0]/60),sg[j][0]%60),s:sg[j][1]});}}return out;}
function getTl(now){if(!tlc||now-tlc.at>60000){tlc={at:now,list:timeline(now)};}return tlc.list;}
function nzAbbr(ms){return off(NZ,ms)/36e5===13?'NZDT (UTC+13)':'NZST (UTC+12)';}
function hrs(x){return String(+x.toFixed(2));}
function renderSessions(){
var tb=$('nzx-sessions');clear(tb);
var info=dayInfo(sel);
$('nzx-sel-label').textContent=fmtDate(sel)+(key(sel)===key(today)?' (วันนี้)':'');
var note=$('nzx-sel-note');note.textContent='';
if(info.t==='c'){var tr=el('tr');var td=el('td','nzx-closed','ปิดทำการ: '+info.r);td.colSpan=3;tr.appendChild(td);tb.appendChild(tr);return;}
if(info.t==='a'){note.textContent='วันซื้อขายครึ่งวัน ('+info.r+') ช่วงซื้อขายปกติปิดเวลา 12:45 น. เวลานิวซีแลนด์';}
var rs=ROWS[info.t];
for(var i=0;rs.length>i;i++){addRow(tb,[rs[i][0],hm(rs[i][1])+'–'+hm(rs[i][2]),range(sel,rs[i][1],rs[i][2])]);}
}
function renderWeek(){
var tb=$('nzx-week');clear(tb);
for(var i=0;7>i;i++){
var o=addDay(today,i);var info=dayInfo(o);
if(info.t==='c'){addRow(tb,[fmtDate(o),'ปิด: '+info.r,'—','—']);continue;}
var r=ROWS[info.t][1];
addRow(tb,[fmtDate(o),info.t==='a'?'ครึ่งวัน: '+info.r:'เปิดตามปกติ',hm(r[1])+'–'+hm(r[2]),range(o,r[1],r[2])]);
}
}
function renderHol(){
var ul=$('nzx-hol');clear(ul);
var tk=key(today);var n=0;
for(var i=0;HOL.length>i;i++){
var h=HOL[i];
if(h[0]>=tk&&8>n){
var a=h[0].split('-');var o={y:+a[0],m:+a[1],d:+a[2]};
var dd=diffDays(o,today);
var txt=fmtDate(o)+' – '+h[1]+' ('+(h[2]==='a'?'ซื้อขายครึ่งวัน':'ปิดทั้งวัน')+')'+(h[3]?'*':'')+' – '+(dd===0?'วันนี้':'อีก '+dd+' วัน');
ul.appendChild(el('li',null,txt));n++;
}
}
if(n===0){ul.appendChild(el('li',null,'ยังไม่มีข้อมูลวันหยุดหลังจากนี้ โปรดดูประกาศของ NZX'));}
}
function renderDst(){
var box=$('nzx-dst');clear(box);
var now=Date.now();var prev=off(NZ,now);var found=null;
for(var i=1;401>i&&found===null;i++){
var t=now+i*864e5;
if(off(NZ,t)!==prev){for(var k=1;25>k;k++){var tt=t-864e5+k*36e5;if(off(NZ,tt)!==prev){found=tt;break;}}}
}
box.appendChild(el('p',null,'ตอนนี้นิวซีแลนด์ใช้ '+nzAbbr(now)));
if(found===null){box.appendChild(el('p',null,'ไม่พบการเปลี่ยนเวลาในช่วง 13 เดือนข้างหน้า'));return;}
var np=part(found,NZ);
var after=off(NZ,found);
var dBefore=(prev-off(MY,found-36e5))/36e5;
var dAfter=(after-off(MY,found))/36e5;
box.appendChild(el('p',null,'ครั้งถัดไป: '+fmtDate(np)+' นิวซีแลนด์เปลี่ยนเป็น '+nzAbbr(found)));
box.appendChild(el('p',null,'ความต่างเวลากับโซนของคุณ: '+hrs(dBefore)+' ชั่วโมง เปลี่ยนเป็น '+hrs(dAfter)+' ชั่วโมง (เวลาเปิดปิดตามเวลาของคุณจะขยับตาม)'));
}
function convert(){
var v=$('nzx-cv-in').value;var out=$('nzx-cv-out');
if(!v||v.indexOf(':')===-1){out.textContent='';return;}
var a=v.split(':');var h=+a[0];var mi=+a[1];
var nz=$('nzx-cv-dir').value==='nz';
var u=w2u(nz?NZ:MY,sel.y,sel.m,sel.d,h,mi);
var p=part(u,nz?MY:NZ);
out.textContent='= '+p2(p.h)+':'+p2(p.mi)+' น. ('+(nz?'เวลาของคุณ':'เวลานิวซีแลนด์')+')'+tag(diffDays(p,sel));
}
function renderAll(){
tlc=null;
$('nzx-date').value=key(sel);
renderSessions();renderWeek();renderHol();renderDst();convert();
}
function tick(){
var now=Date.now();
var np=part(now,NZ);
var k=key(np);
if(k!==lastKey){lastKey=k;today={y:np.y,m:np.m,d:np.d};if(!sel){sel=today;}renderAll();}
var mp=part(now,MY);
$('nzx-nz-time').textContent=p2(np.h)+':'+p2(np.mi)+':'+p2(np.s);
$('nzx-nz-date').textContent=fmtDate(np);
$('nzx-nz-abbr').textContent=nzAbbr(now);
$('nzx-my-time').textContent=p2(mp.h)+':'+p2(mp.mi)+':'+p2(mp.s);
$('nzx-my-date').textContent=fmtDate(mp);
$('nzx-my-abbr').textContent='('+MY+')';
var df=(off(NZ,now)-off(MY,now))/36e5;
$('nzx-diff').textContent='นิวซีแลนด์'+(df>=0?'เร็วกว่า':'ช้ากว่า')+'เวลาของคุณ '+hrs(Math.abs(df))+' ชั่วโมง';
var tl=getTl(now);var ci=-1;
for(var i=0;tl.length>i;i++){if(now>=tl[i].t){ci=i;}else{break;}}
var st=ci>=0?tl[ci].s:'enq';
var target=null;var lab='';
if(st==='trade'&&tl.length>ci+1){target=tl[ci+1];lab='ปิดซื้อขายปกติ (เริ่ม Pre-Close) ในอีก';}
else{for(var j=ci+1;tl.length>j;j++){if(tl[j].s==='trade'){target=tl[j];lab='เปิดซื้อขายปกติในอีก';break;}}}
var badge=$('nzx-badge');
var map={trade:['nzx-s-open','เปิดทำการ (Normal Trading)'],pre:['nzx-s-pre','ก่อนเปิดตลาด (Pre-Open)'],preclose:['nzx-s-pre','ก่อนปิดตลาด (Pre-Close)'],adj:['nzx-s-closed','ปิดการซื้อขายแล้ว (Close / Adjust)'],enq:['nzx-s-closed','ปิดทำการ']};
badge.className='nzx-badge '+map[st][0];
badge.textContent=map[st][1];
var ti=dayInfo(today);var rs='';
if(ti.t==='c'){rs='วันนี้ตลาดนิวซีแลนด์ปิดทำการ: '+ti.r;}
else if(ti.t==='a'){rs='วันนี้ซื้อขายครึ่งวัน ('+ti.r+') ปิดซื้อขายปกติ 12:45 น. เวลานิวซีแลนด์';}
$('nzx-reason').textContent=rs;
$('nzx-count-label').textContent=target?lab:'';
if(target){
var s=Math.max(0,Math.floor((target.t-now)/1000));
var d=Math.floor(s/86400);s=s%86400;
var h=Math.floor(s/3600);s=s%3600;
var m=Math.floor(s/60);s=s%60;
$('nzx-count').textContent=(d>0?d+' วัน ':'')+p2(h)+':'+p2(m)+':'+p2(s);
}else{$('nzx-count').textContent='--:--:--';}
}
function addIcs(kind){
var now=Date.now();var tl=getTl(now);var want=kind==='open'?'trade':'preclose';var target=null;
for(var i=0;tl.length>i;i++){if(tl[i].s===want&&tl[i].t>now){target=tl[i];break;}}
if(!target){return;}
function stamp(ms){return new Date(ms).toISOString().replace(/[-:]/g,'').replace(/\.\d+Z$/,'Z');}
var ln=['BEGIN:VCALENDAR','VERSION:2.0','PRODID:-//NZX hours//TH','BEGIN:VEVENT','UID:nzx-'+kind+'-'+target.t+'@nzx-hours','DTSTAMP:'+stamp(now),'DTSTART:'+stamp(target.t),'DTEND:'+stamp(target.t+900000),'SUMMARY:'+(kind==='open'?'NZX เปิดซื้อขายปกติ':'NZX เข้าช่วง Pre-Close'),'DESCRIPTION:อิงตารางเวลาของ NZX โปรดตรวจสอบประกาศอย่างเป็นทางการอีกครั้ง','BEGIN:VALARM','ACTION:DISPLAY','DESCRIPTION:NZX','TRIGGER:-PT10M','END:VALARM','END:VEVENT','END:VCALENDAR'];
try{
var blob=new Blob([ln.join('\r\n')],{type:'text/calendar;charset=utf-8'});
var a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='nzx-'+kind+'.ics';
document.body.appendChild(a);a.click();document.body.removeChild(a);
setTimeout(function(){URL.revokeObjectURL(a.href);},1000);
}catch(e){}
}
function init(){
try{
var det='';
try{det=Intl.DateTimeFormat().resolvedOptions().timeZone||'';}catch(e){}
var saved='';
try{saved=localStorage.getItem('nzx_tz')||'';}catch(e){}
var list=[['Asia/Bangkok','ไทย (Asia/Bangkok)'],['Asia/Jakarta','อินโดนีเซีย WIB (Asia/Jakarta)'],['Asia/Singapore','สิงคโปร์ (Asia/Singapore)'],['Asia/Hong_Kong','ฮ่องกง (Asia/Hong_Kong)'],['Asia/Tokyo','ญี่ปุ่น (Asia/Tokyo)'],['Asia/Kolkata','อินเดีย (Asia/Kolkata)'],['Europe/London','ลอนดอน (Europe/London)'],['America/New_York','นิวยอร์ก (America/New_York)'],['UTC','UTC']];
var has=false;
for(var i=0;list.length>i;i++){if(list[i][0]===det){has=true;}}
if(det&&!has&&okTz(det)){list.unshift([det,'โซนของอุปกรณ์ ('+det+')']);}
var sl=$('nzx-tz');
for(var j=0;list.length>j;j++){var op=el('option',null,list[j][1]);op.value=list[j][0];sl.appendChild(op);}
MY=(saved&&okTz(saved))?saved:((det&&okTz(det))?det:'Asia/Bangkok');
sl.value=MY;
sl.addEventListener('change',function(){MY=sl.value;try{localStorage.setItem('nzx_tz',MY);}catch(e){}renderAll();tick();});
$('nzx-prev').addEventListener('click',function(){sel=addDay(sel,-1);renderAll();});
$('nzx-next').addEventListener('click',function(){sel=addDay(sel,1);renderAll();});
$('nzx-today').addEventListener('click',function(){sel=today;renderAll();});
$('nzx-date').addEventListener('change',function(){var v=$('nzx-date').value;if(v){var a=v.split('-');sel={y:+a[0],m:+a[1],d:+a[2]};renderAll();}});
$('nzx-cv-in').addEventListener('input',convert);
$('nzx-cv-dir').addEventListener('change',convert);
$('nzx-ics-open').addEventListener('click',function(){addIcs('open');});
$('nzx-ics-close').addEventListener('click',function(){addIcs('close');});
var app=$('nzx-app');var fs=$('nzx-fs');
if(app.requestFullscreen){fs.addEventListener('click',function(){if(document.fullscreenElement){document.exitFullscreen();}else{app.requestFullscreen();}});}
else{fs.style.display='none';}
tick();
setInterval(tick,1000);
}catch(e){
var b=$('nzx-badge');if(b){b.textContent='เบราว์เซอร์นี้ไม่รองรับเครื่องมือ โปรดอัปเดตเบราว์เซอร์';}
}
}
if(document.readyState==='loading'){document.addEventListener('DOMContentLoaded',init);}else{init();}
})();
</script>

## วิธีใช้งานเครื่องมือ

1. **ดูสถานะตอนนี้** ป้ายด้านบนบอกว่า NZX เปิดทำการ ก่อนเปิด ก่อนปิด หรือปิดอยู่ พร้อมตัวนับถอยหลังไปยังเวลาเปิดหรือปิดซื้อขายปกติครั้งถัดไป
2. **เลือกโซนเวลาของคุณ** เครื่องมือเลือกโซนเวลาของอุปกรณ์ให้อัตโนมัติ หากต้องการเปลี่ยน ให้เลือกจากรายการ ระบบจะจำค่าที่เลือกไว้ในเบราว์เซอร์
3. **ดูตารางเซสชันรายวัน** ใช้ปุ่มลูกศรหรือช่องเลือกวันที่ เพื่อดูเวลาแต่ละเซสชันทั้งเวลานิวซีแลนด์และเวลาของคุณ ถ้ามีเครื่องหมาย (+1 วัน) แปลว่าเวลาของคุณข้ามไปวันถัดไป
4. **ตรวจ 7 วันข้างหน้า** ใช้วางแผนล่วงหน้าว่าวันไหนเปิดตามปกติ ครึ่งวัน หรือปิด
5. **แปลงเวลาเฉพาะจุด** ใส่เวลาที่ต้องการ แล้วเลือกทิศทางการแปลง ผลลัพธ์อ้างอิงวันที่ที่เลือกในตารางเซสชัน
6. **เช็กวันหยุดและ DST** ดูรายการวันหยุดที่ใกล้ถึงและวันที่นิวซีแลนด์เปลี่ยนเวลา เพราะความต่างเวลากับประเทศของคุณจะเปลี่ยนไป 1 ชั่วโมง
7. **เพิ่มลงปฏิทิน** กดปุ่มดาวน์โหลด .ics เพื่อบันทึกเวลาเปิดหรือปิดครั้งถัดไป พร้อมแจ้งเตือนล่วงหน้า 10 นาที
8. **โหมดเต็มหน้าจอ** เหมาะสำหรับเปิดไว้บนจอที่สอง

## สรุปเวลาทำการของ NZX

| เซสชัน | เวลานิวซีแลนด์ (วันปกติ) | วันซื้อขายครึ่งวัน |
| --- | --- | --- |
| Pre-Open | 08:30–10:00 | 08:30–10:00 |
| Normal Trading | 10:00–16:45 | 10:00–12:45 |
| Pre-Close | 16:45–17:00 | 12:45–13:00 |

ซื้อขายต่อเนื่องไม่มีพักเที่ยง วันจันทร์ถึงศุกร์ เวลาไทยจะช้ากว่านิวซีแลนด์ 6 ชั่วโมงช่วง NZDT และ 5 ชั่วโมงช่วง NZST ตัวอย่างเช่นช่วง NZDT ซื้อขายปกติตรงกับ 04:00–10:45 น. เวลาไทย

## คำศัพท์ที่ควรรู้

- **NZX (New Zealand Exchange)** คือตลาดหลักทรัพย์นิวซีแลนด์ ตั้งอยู่ที่เวลลิงตัน
- **NZSX (Main Board)** คือกระดานหลักสำหรับซื้อขายหุ้นของ NZX
- **NZT, NZST, NZDT** คือเวลามาตรฐานนิวซีแลนด์ NZST คือ UTC+12 ส่วน NZDT คือเวลาออมแสงที่ UTC+13
- **DST (Daylight Saving Time)** คือเวลาออมแสง นิวซีแลนด์เลื่อนนาฬิกาเร็วขึ้น 1 ชั่วโมงช่วงปลายเดือนกันยายนถึงต้นเดือนเมษายน ประเทศไทยไม่ใช้ DST
- **Enquiry** คือช่วงอ่านอย่างเดียว ดูราคาและข้อมูลได้ แต่ส่ง แก้ หรือยกเลิกคำสั่งซื้อขายไม่ได้
- **Pre-Open** คือช่วงก่อนเปิดตลาด ส่ง แก้ และยกเลิกคำสั่งได้ แต่ยังไม่มีการจับคู่ซื้อขาย
- **Opening Auction** คือการประมูลเปิดตลาดเพื่อหาราคาเปิด เกิดในช่วงใกล้ 10:00 น. ที่เวลาสุ่มเล็กน้อย
- **Normal Trading (Continuous Trading)** คือช่วงซื้อขายต่อเนื่องปกติ ปริมาณซื้อขายส่วนใหญ่เกิดในช่วงนี้
- **Pre-Close** คือช่วงก่อนปิดตลาด ทำงานคล้าย Pre-Open แต่เกิดท้ายวัน
- **Closing Auction** คือการประมูลปิดตลาดเพื่อหาราคาปิด เกิดใกล้ 17:00 น. ในวันปกติ
- **Close / Adjust** คือช่วงหลังปิดซื้อขาย ใช้ปรับปรุงรายการและเตรียมเข้าสู่ Enquiry
- **วันซื้อขายครึ่งวัน (Abbreviated Trading Day)** คือวันที่ตลาดปิดเร็ว เช่น วันก่อนคริสต์มาสและวันสิ้นปี
- **วันหยุดตลาด (Market Holiday)** คือวันที่ตลาดปิดทั้งวัน เช่น วันปีใหม่ วันไวตางี วันศุกร์ประเสริฐ และวันแรงงาน
- **มาตาริกิ (Matariki)** คือวันหยุดราชการของนิวซีแลนด์เนื่องในวันขึ้นปีใหม่ของชาวเมารี
- **ตลาดตราสารทุนและตราสารอนุพันธ์** ตราสารอนุพันธ์ของ NZX มีเวลาเซสชันแตกต่างจากตลาดหุ้น เครื่องมือนี้แสดงเวลาของตลาดหุ้น (Cash Market)

## คำถามที่พบบ่อย

**ตลาดหลักทรัพย์นิวซีแลนด์เปิดกี่โมงตามเวลาไทย?**
ซื้อขายปกติ 10:00–16:45 น. เวลานิวซีแลนด์ ตรงกับ 04:00–10:45 น. เวลาไทยช่วง NZDT และ 05:00–11:45 น. เวลาไทยช่วง NZST

**NZX พักเที่ยงหรือไม่?**
ไม่พัก ช่วงซื้อขายปกติต่อเนื่องตั้งแต่ 10:00 ถึง 16:45 น.

**NZX ปิดวันไหนบ้าง?**
ปิดวันเสาร์ อาทิตย์ และวันหยุดตลาด เช่น วันปีใหม่ วันไวตางี วันศุกร์ประเสริฐ วันจันทร์อีสเตอร์ วันแอนแซก วันมาตาริกิ วันแรงงาน และวันคริสต์มาส ส่วนวันที่ 24 และ 31 ธันวาคม 2026 ซื้อขายครึ่งวัน

**ทำไมเวลาเปิดปิดตามเวลาไทยเปลี่ยนไปในบางช่วงของปี?**
เพราะนิวซีแลนด์ใช้เวลาออมแสง จึงเปลี่ยนระหว่าง NZDT กับ NZST ปีละ 2 ครั้ง ขณะที่ไทยไม่เปลี่ยนเวลา

<script type="application/ld+json">{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[{"@type":"Question","name":"ตลาดหลักทรัพย์นิวซีแลนด์เปิดกี่โมงตามเวลาไทย?","acceptedAnswer":{"@type":"Answer","text":"ซื้อขายปกติ 10:00-16:45 น. เวลานิวซีแลนด์ ตรงกับ 04:00-10:45 น. เวลาไทยช่วง NZDT และ 05:00-11:45 น. เวลาไทยช่วง NZST"}},{"@type":"Question","name":"NZX พักเที่ยงหรือไม่?","acceptedAnswer":{"@type":"Answer","text":"ไม่พัก ช่วงซื้อขายปกติต่อเนื่องตั้งแต่ 10:00 ถึง 16:45 น."}},{"@type":"Question","name":"NZX ปิดวันไหนบ้าง?","acceptedAnswer":{"@type":"Answer","text":"ปิดวันเสาร์ อาทิตย์ และวันหยุดตลาด เช่น วันปีใหม่ วันไวตางี วันศุกร์ประเสริฐ วันจันทร์อีสเตอร์ วันแอนแซก วันมาตาริกิ วันแรงงาน และวันคริสต์มาส ส่วนวันที่ 24 และ 31 ธันวาคม 2026 ซื้อขายครึ่งวัน"}},{"@type":"Question","name":"ทำไมเวลาเปิดปิดตามเวลาไทยเปลี่ยนไปในบางช่วงของปี?","acceptedAnswer":{"@type":"Answer","text":"เพราะนิวซีแลนด์ใช้เวลาออมแสง จึงเปลี่ยนระหว่าง NZDT กับ NZST ปีละ 2 ครั้ง ขณะที่ไทยไม่เปลี่ยนเวลา"}}]}</script>

## ข้อควรระวัง

ข้อมูลนี้ใช้เพื่อประกอบการวางแผนเท่านั้น ไม่ใช่คำแนะนำการลงทุน ตลาดอาจปิดหรือเปลี่ยนเวลาโดยไม่คาดคิด เช่น เหตุฉุกเฉิน และโบรกเกอร์อาจจำกัดเซสชันที่รับคำสั่ง โปรดตรวจสอบกับประกาศอย่างเป็นทางการของ [NZX](https://www.nzx.com/investing/nzx-trading-hours) ก่อนตัดสินใจ ตรวจทานข้อมูลล่าสุดเมื่อ 30 พฤศจิกายน 2026