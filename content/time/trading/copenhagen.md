---
title: เวลาเปิดปิด Nasdaq โคเปนเฮเกน ออนไลน์ ฟรี
h1: เวลาเปิดปิด Nasdaq โคเปนเฮเกน
description: 'เช็กเวลาเปิดปิด Nasdaq โคเปนเฮเกนแบบเรียลไทม์ แปลงเป็นเวลาของคุณทันที พร้อมวันหยุดตลาด เวลาออมแสง และปฏิทินเตือนเปิดปิดตลาด ใช้งานฟรี ไม่ต้องสมัครสมาชิก'
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-10T09:00:00+07:00'
weight: 208
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิด Nasdaq โคเปนเฮเกน
- เวลาเปิดปิด Nasdaq โคเปนเฮเกน ออนไลน์
- เวลาและนาฬิกา
---

<style>
.cph{max-width:100%;box-sizing:border-box;line-height:1.5}
.cph *{box-sizing:border-box}
.cph h2{font-size:1.15rem;margin:0 0 10px}
.cph-bar{display:flex;flex-wrap:wrap;gap:12px;margin:0 0 14px}
.cph-bar label{display:flex;flex-direction:column;font-size:13px;gap:4px;flex:1 1 200px}
.cph select,.cph button,.cph .cph-a{font:inherit;padding:8px 10px;border-radius:8px;border:1px solid rgba(127,127,127,.45);background:transparent;color:inherit}
.cph select option,.cph select optgroup{color:#111;background:#fff}
.cph-btn{cursor:pointer;background:#2563eb !important;color:#fff !important;border-color:#2563eb !important;text-decoration:none;display:inline-block;font-size:14px}
.cph a.cph-btn{padding:8px 10px;border-radius:8px;border:1px solid #2563eb}
.cph-btn:hover{opacity:.9}
.cph-card{border:1px solid rgba(127,127,127,.3);border-radius:12px;padding:16px;margin:0 0 16px;background:rgba(127,127,127,.06)}
.cph-badge{display:inline-block;color:#fff;font-weight:700;font-size:1.15rem;padding:6px 16px;border-radius:999px}
.cph-badge.on{background:#16a34a}
.cph-badge.warn{background:#d97706}
.cph-badge.off{background:#dc2626}
.cph-badge.grey{background:#6b7280}
.cph-count{font-size:1.6rem;font-weight:700;margin:12px 0 2px;font-variant-numeric:tabular-nums}
.cph-sub{font-size:14px;opacity:.85;margin:0 0 12px}
.cph-clocks{display:flex;flex-wrap:wrap;gap:12px;margin:0 0 12px}
.cph-clocks>div{flex:1 1 220px;border:1px solid rgba(127,127,127,.3);border-radius:10px;padding:10px 12px;display:flex;flex-direction:column}
.cph-clocks span{font-size:13px;opacity:.8}
.cph-clocks b{font-size:1.5rem;font-variant-numeric:tabular-nums}
.cph-clocks small{opacity:.8}
.cph-scroll{overflow-x:auto}
.cph table{width:100%;border-collapse:collapse;font-size:14px}
.cph th,.cph td{text-align:left;padding:8px 10px;border-bottom:1px solid rgba(127,127,127,.25);vertical-align:top}
.cph tr.cur{background:rgba(37,99,235,.2);font-weight:600}
.cph-d{font-size:13px;opacity:.9}
.cph-small{font-size:13px;opacity:.8;margin:8px 0 0}
.cph-msg{font-size:13px;margin:8px 0 0}
.cph-actions{display:flex;flex-wrap:wrap;gap:10px;margin:0 0 14px}
.cph-tl{position:relative;margin:14px 0 6px;padding:0 0 0 0}
.cph-lbl{font-size:12px;margin:8px 0 2px;opacity:.85}
.cph-row{display:grid;grid-template-columns:repeat(96,1fr);height:22px;border-radius:6px;overflow:hidden;background:rgba(127,127,127,.2)}
.cph-c1{background:#16a34a}
.cph-c2{background:#2563eb}
.cph-axis{display:flex;justify-content:space-between;font-size:11px;opacity:.75;margin:4px 0 0}
.cph-now{position:absolute;top:0;bottom:16px;width:2px;background:#dc2626}
</style>

<div class="cph" id="cph">
<noscript><p>ต้องเปิดใช้งาน JavaScript เพื่อดูสถานะตลาดแบบเรียลไทม์</p></noscript>
<div class="cph-bar">
<label>โซนเวลาของคุณ<select id="cph-tz"></select></label>
<label>รูปแบบเวลา<select id="cph-fmt"><option value="24">24 ชั่วโมง</option><option value="12">12 ชั่วโมง (AM/PM)</option></select></label>
</div>
<section class="cph-card">
<h2>สถานะตลาดตอนนี้</h2>
<div id="cph-badge" class="cph-badge grey">กำลังโหลด…</div>
<div id="cph-count" class="cph-count"></div>
<div id="cph-sub" class="cph-sub"></div>
<div class="cph-clocks">
<div><span>โคเปนเฮเกน</span><b id="cph-clk-c">--:--:--</b><small id="cph-dt-c"></small></div>
<div><span id="cph-ulabel">เวลาของคุณ</span><b id="cph-clk-u">--:--:--</b><small id="cph-dt-u"></small></div>
</div>
<button type="button" class="cph-btn" id="cph-copy">คัดลอกสรุปสถานะ</button> <span id="cph-copymsg" class="cph-msg"></span>
</section>
<section class="cph-card">
<h2>ช่วงเวลาซื้อขายวันนี้</h2>
<p class="cph-small" id="cph-sessdate"></p>
<div class="cph-scroll"><table><thead><tr><th>ช่วง</th><th>เวลาโคเปนเฮเกน</th><th>เวลาของคุณ</th><th>คำอธิบาย</th></tr></thead><tbody id="cph-sess"></tbody></table></div>
<p class="cph-small">ซื้อขายวันจันทร์–ศุกร์ ยกเว้นวันหยุดตลาด เวลาอ้างอิงตามตารางทั่วไปของ Nasdaq Nordic ควรตรวจสอบประกาศทางการอีกครั้งก่อนส่งคำสั่งซื้อขาย</p>
</section>
<section class="cph-card">
<h2>เวลาออมแสง (DST) และความต่างเวลา</h2>
<div id="cph-dst"></div>
</section>
<section class="cph-card">
<h2>เปรียบเทียบช่วงเวลาเปิดกับตลาดอื่น</h2>
<div class="cph-bar"><label>เปรียบเทียบกับตลาด<select id="cph-cmp"></select></label></div>
<div class="cph-tl" id="cph-tl"></div>
<p id="cph-ov" class="cph-msg"></p>
<p class="cph-small">แถบแสดงช่วง 24 ชั่วโมงของวันนี้ตามโซนเวลาของคุณ เส้นสีแดงคือเวลาปัจจุบัน เวลาของตลาดอื่นเป็นค่าโดยประมาณและไม่รวมวันหยุดเฉพาะตลาดนั้น</p>
</section>
<section class="cph-card">
<h2>วันหยุดตลาด Nasdaq โคเปนเฮเกน</h2>
<div class="cph-bar"><label>ปี (ค.ศ.)<select id="cph-yr"></select></label></div>
<p id="cph-nexthol" class="cph-msg"></p>
<div class="cph-scroll"><table><thead><tr><th>วันที่</th><th>วันหยุด</th><th>สถานะ</th></tr></thead><tbody id="cph-hol"></tbody></table></div>
<p class="cph-small">ตลาดอาจประกาศปิดหรือเปลี่ยนเวลาเป็นกรณีพิเศษ โปรดตรวจสอบปฏิทินทางการของ Nasdaq Nordic</p>
</section>
<section class="cph-card">
<h2>ตั้งเตือนเปิด–ปิดตลาด</h2>
<div class="cph-actions">
<button type="button" class="cph-btn" id="cph-ics1">ดาวน์โหลดปฏิทินเปิด–ปิดตลาด (.ics)</button>
<button type="button" class="cph-btn" id="cph-ics2">ดาวน์โหลดวันหยุดตลาด (.ics)</button>
<a class="cph-btn" id="cph-g1" target="_blank" rel="noopener noreferrer">เพิ่มเวลาเปิดใน Google Calendar</a>
<a class="cph-btn" id="cph-g2" target="_blank" rel="noopener noreferrer">เพิ่มเวลาปิดใน Google Calendar</a>
</div>
<div class="cph-bar">
<label>แจ้งเตือนก่อน<select id="cph-nev"><option value="open">เวลาเปิดตลาด</option><option value="close">เวลาปิดตลาด</option></select></label>
<label>ล่วงหน้า<select id="cph-nlead"><option value="5">5 นาที</option><option value="10">10 นาที</option><option value="15" selected>15 นาที</option><option value="30">30 นาที</option><option value="60">60 นาที</option></select></label>
<label>&nbsp;<button type="button" class="cph-btn" id="cph-notif">ตั้งการแจ้งเตือนในเบราว์เซอร์</button></label>
</div>
<p id="cph-notifmsg" class="cph-msg"></p>
<p class="cph-small">การแจ้งเตือนในเบราว์เซอร์ทำงานเมื่อเปิดหน้านี้ค้างไว้เท่านั้น หากต้องการเตือนแม้ปิดหน้าเว็บ ให้ใช้ไฟล์ .ics หรือ Google Calendar</p>
</section>
</div>

<script>
(function(){
'use strict';
var CPH='Europe/Copenhagen';
var WDN={Sun:0,Mon:1,Tue:2,Wed:3,Thu:4,Fri:5,Sat:6};
var DAYS=['อา.','จ.','อ.','พ.','พฤ.','ศ.','ส.'];
var MONS=['ม.ค.','ก.พ.','มี.ค.','เม.ย.','พ.ค.','มิ.ย.','ก.ค.','ส.ค.','ก.ย.','ต.ค.','พ.ย.','ธ.ค.'];
var SES=[
{k:'pre',a:480,b:540,n:'ก่อนเปิดตลาด',en:'Pre-open',desc:'รับคำสั่งซื้อขายล่วงหน้าและหาราคาเปิด ยังไม่จับคู่แบบต่อเนื่อง',cls:'warn'},
{k:'cont',a:540,b:1015,n:'ซื้อขายต่อเนื่อง',en:'Continuous trading',desc:'ช่วงหลักของวัน คำสั่งซื้อและขายจับคู่กันทันที',cls:'on'},
{k:'close',a:1015,b:1020,n:'ประมูลปิดตลาด',en:'Closing auction',desc:'รวบรวมคำสั่งเพื่อหาราคาปิดของวัน',cls:'warn'},
{k:'post',a:1020,b:1025,n:'หลังปิดตลาด',en:'Post-trade',desc:'รายงานธุรกรรมที่ราคาปิด ไม่มีการจับคู่ตามปกติ',cls:'grey'}
];
var EX=[
{id:'cph',n:'โคเปนเฮเกน (Nasdaq)',tz:'Europe/Copenhagen',s:[[540,1020]]},
{id:'lon',n:'ลอนดอน (LSE)',tz:'Europe/London',s:[[480,990]]},
{id:'fra',n:'แฟรงก์เฟิร์ต (Xetra)',tz:'Europe/Berlin',s:[[540,1050]]},
{id:'nyc',n:'นิวยอร์ก (NYSE / Nasdaq)',tz:'America/New_York',s:[[570,960]]},
{id:'tyo',n:'โตเกียว (TSE)',tz:'Asia/Tokyo',s:[[540,690],[750,930]]},
{id:'hkg',n:'ฮ่องกง (HKEX)',tz:'Asia/Hong_Kong',s:[[570,720],[780,960]]},
{id:'sgx',n:'สิงคโปร์ (SGX)',tz:'Asia/Singapore',s:[[540,1020]]},
{id:'set',n:'กรุงเทพฯ (SET)',tz:'Asia/Bangkok',s:[[600,750],[870,990]]},
{id:'idx',n:'จาการ์ตา (IDX)',tz:'Asia/Jakarta',s:[[540,720],[810,950]]}
];
var COMMON=['Asia/Jakarta','Asia/Makassar','Asia/Jayapura','Asia/Bangkok','Asia/Singapore','Asia/Kuala_Lumpur','Asia/Manila','Asia/Hong_Kong','Asia/Tokyo','Asia/Seoul','Asia/Kolkata','Asia/Dubai','Europe/London','Europe/Copenhagen','Europe/Berlin','America/New_York','America/Chicago','America/Los_Angeles','Australia/Sydney','UTC'];
var state={tz:'Asia/Bangkok',h12:false,day:null,notif:null,rows:{}};
var fmtCache={};
var holCache={};
function el(id){return document.getElementById(id);}
function mk(tag,cls,txt){var e=document.createElement(tag);if(cls){e.className=cls;}if(txt!==undefined){e.textContent=txt;}return e;}
function clear(n){while(n.firstChild){n.removeChild(n.firstChild);}}
function pad(n){return (n>9?'':'0')+n;}
function sget(k){try{return window.localStorage.getItem(k);}catch(e){return null;}}
function sset(k,v){try{window.localStorage.setItem(k,v);}catch(e){}}
function dtf(tz){
if(!fmtCache[tz]){fmtCache[tz]=new Intl.DateTimeFormat('en-GB',{timeZone:tz,hourCycle:'h23',year:'numeric',month:'2-digit',day:'2-digit',hour:'2-digit',minute:'2-digit',second:'2-digit',weekday:'short'});}
return fmtCache[tz];
}
function parts(ms,tz){
var o={};
dtf(tz).formatToParts(new Date(ms)).forEach(function(p){o[p.type]=p.value;});
return {y:+o.year,mo:+o.month,d:+o.day,h:(+o.hour)%24,mi:+o.minute,s:+o.second,wd:WDN[o.weekday]};
}
function offsetMin(ms,tz){
var p=parts(ms,tz);
return Math.round((Date.UTC(p.y,p.mo-1,p.d,p.h,p.mi,p.s)-Math.floor(ms/1000)*1000)/60000);
}
function zonedToMs(y,mo,d,h,mi,tz){
var guess=Date.UTC(y,mo-1,d,h,mi,0);
var off=offsetMin(guess,tz);
var ms=guess-off*60000;
var off2=offsetMin(ms,tz);
if(off2!==off){ms=guess-off2*60000;}
return ms;
}
function fmtOff(m){
var s=m>=0?'+':'-';var a=Math.abs(m);var h=Math.floor(a/60);var r=a%60;
return 'UTC'+s+h+(r?':'+pad(r):'');
}
function fmtDiff(m){
var a=Math.abs(m);var h=Math.floor(a/60);var r=a%60;
return h+(r?':'+pad(r):'')+' ชม.';
}
function clk(h,mi,sec){
var tail=(sec!==undefined?':'+pad(sec):'');
if(state.h12){
var ap=h>=12?'PM':'AM';var hh=h%12;if(hh===0){hh=12;}
return hh+':'+pad(mi)+tail+' '+ap;
}
return pad(h)+':'+pad(mi)+tail;
}
function fmtT(ms,tz,withSec){
var p=parts(ms,tz);
return clk(p.h,p.mi,withSec?p.s:undefined);
}
function fmtD(ms,tz){
var p=parts(ms,tz);
return DAYS[p.wd]+' '+p.d+' '+MONS[p.mo-1]+' '+p.y;
}
function fmtCiv(o){return DAYS[o.wd]+' '+o.d+' '+MONS[o.mo-1]+' '+o.y;}
function tzName(tz){return tz.split('_').join(' ');}
function tzLabel(ms){return tzName(state.tz)+' ('+fmtOff(offsetMin(ms,state.tz))+')';}
function dur(ms){
var t=Math.max(0,Math.floor(ms/1000));
var d=Math.floor(t/86400);var h=Math.floor((t%86400)/3600);var m=Math.floor((t%3600)/60);var s=t%60;
return (d>0?d+' วัน ':'')+pad(h)+':'+pad(m)+':'+pad(s);
}
function addDays(y,mo,d,n){
var dt=new Date(Date.UTC(y,mo-1,d+n));
return {y:dt.getUTCFullYear(),mo:dt.getUTCMonth()+1,d:dt.getUTCDate(),wd:dt.getUTCDay()};
}
function easter(y){
var a=y%19,b=Math.floor(y/100),c=y%100,d=Math.floor(b/4),e=b%4,f=Math.floor((b+8)/25),g=Math.floor((b-f+1)/3);
var h=(19*a+b-d-g+15)%30,i=Math.floor(c/4),k=c%4,l=(32+2*e+2*i-h-k)%7,m=Math.floor((a+11*h+22*l)/451);
return {mo:Math.floor((h+l-7*m+114)/31),d:((h+l-7*m+114)%31)+1};
}
function holidays(y){
if(holCache[y]){return holCache[y];}
var e=easter(y);var L=[];
function add(o,n,en){L.push({y:o.y,mo:o.mo,d:o.d,wd:o.wd,n:n,en:en});}
add(addDays(y,1,1,0),'วันขึ้นปีใหม่',"New Year's Day");
add(addDays(y,e.mo,e.d,-3),'วันพฤหัสบดีศักดิ์สิทธิ์','Maundy Thursday');
add(addDays(y,e.mo,e.d,-2),'วันศุกร์ประเสริฐ','Good Friday');
add(addDays(y,e.mo,e.d,1),'วันจันทร์หลังอีสเตอร์','Easter Monday');
add(addDays(y,e.mo,e.d,39),'วันพระเยซูเสด็จขึ้นสวรรค์','Ascension Day');
add(addDays(y,e.mo,e.d,50),'วันจันทร์เพนเทคอสต์','Whit Monday');
add(addDays(y,12,24,0),'วันคริสต์มาสอีฟ','Christmas Eve');
add(addDays(y,12,25,0),'วันคริสต์มาส','Christmas Day');
add(addDays(y,12,26,0),'วันบ็อกซิงเดย์','Boxing Day');
add(addDays(y,12,31,0),'วันสิ้นปี',"New Year's Eve");
L.sort(function(a,b){return Date.UTC(a.y,a.mo-1,a.d)-Date.UTC(b.y,b.mo-1,b.d);});
holCache[y]=L;
return L;
}
function holName(y,mo,d){
var L=holidays(y);
for(var i=0;i!==L.length;i++){if(L[i].mo===mo&&L[i].d===d){return L[i].n;}}
return null;
}
function isTradingDay(o){return o.wd!==0&&o.wd!==6&&!holName(o.y,o.mo,o.d);}
function status(ms){
var p=parts(ms,CPH);
var m=p.h*60+p.mi+p.s/60;
if(p.wd===0||p.wd===6){return {k:'wk',cls:'off',t:'ปิดทำการ (สุดสัปดาห์)'};}
var h=holName(p.y,p.mo,p.d);
if(h){return {k:'hol',cls:'off',t:'ปิดทำการ (วันหยุด: '+h+')'};}
for(var i=0;i!==SES.length;i++){
var s=SES[i];
if(m>=s.a&&s.b>m){
var t=s.k==='cont'?'เปิดซื้อขาย':(s.k==='pre'?'ก่อนเปิดตลาด (Pre-open)':(s.k==='close'?'ช่วงประมูลปิดตลาด':'ปิดแล้ว (ช่วง Post-trade)'));
return {k:s.k,cls:s.cls,t:t};
}
}
return {k:'closed',cls:'off',t:'ปิดทำการ'};
}
function nextAt(ms,minute){
var p=parts(ms,CPH);
for(var k=0;k!==16;k++){
var o=addDays(p.y,p.mo,p.d,k);
if(isTradingDay(o)){
var t=zonedToMs(o.y,o.mo,o.d,Math.floor(minute/60),minute%60,CPH);
if(t>ms){return t;}
}
}
return null;
}
function dayMark(ms,p){
var u=parts(ms,state.tz);
var diff=Math.round((Date.UTC(u.y,u.mo-1,u.d)-Date.UTC(p.y,p.mo-1,p.d))/86400000);
if(diff===0){return '';}
return diff>0?' (+'+diff+' วัน)':' ('+diff+' วัน)';
}
function renderStatus(){
var now=Date.now();
var st=status(now);
var b=el('cph-badge');b.className='cph-badge '+st.cls;b.textContent=st.t;
var toClose=(st.k==='cont'||st.k==='close');
var t=nextAt(now,toClose?1020:540);
el('cph-count').textContent=t?((toClose?'ปิดตลาดใน ':'เปิดตลาดใน ')+dur(t-now)):'';
el('cph-sub').textContent=t?((toClose?'ปิดเวลา ':'เปิดเวลา ')+fmtD(t,state.tz)+' '+fmtT(t,state.tz)+' ตามโซน '+tzLabel(t)):'';
el('cph-clk-c').textContent=fmtT(now,CPH,true);
el('cph-dt-c').textContent=fmtD(now,CPH)+' · '+(offsetMin(now,CPH)===120?'CEST (UTC+2)':'CET (UTC+1)');
el('cph-ulabel').textContent='เวลาของคุณ ('+tzName(state.tz)+')';
el('cph-clk-u').textContent=fmtT(now,state.tz,true);
el('cph-dt-u').textContent=fmtD(now,state.tz)+' · '+fmtOff(offsetMin(now,state.tz));
Object.keys(state.rows).forEach(function(k){
state.rows[k].className=(k===st.k)?'cur':'';
});
}
function renderSessions(){
var tb=el('cph-sess');clear(tb);state.rows={};
var now=Date.now();
var p=parts(now,CPH);
el('cph-sessdate').textContent='อ้างอิงวันที่ '+DAYS[p.wd]+' '+p.d+' '+MONS[p.mo-1]+' '+p.y+' (ตามเวลาโคเปนเฮเกน) เวลาของคุณแสดงตามโซน '+tzLabel(now);
SES.forEach(function(s){
var ma=zonedToMs(p.y,p.mo,p.d,Math.floor(s.a/60),s.a%60,CPH);
var mb=zonedToMs(p.y,p.mo,p.d,Math.floor(s.b/60),s.b%60,CPH);
var tr=mk('tr');
var c1=mk('td');c1.appendChild(mk('b','',s.n));c1.appendChild(mk('br'));c1.appendChild(mk('small','',s.en));
tr.appendChild(c1);
tr.appendChild(mk('td','',clk(Math.floor(s.a/60),s.a%60)+' – '+clk(Math.floor(s.b/60),s.b%60)));
tr.appendChild(mk('td','',fmtT(ma,state.tz)+dayMark(ma,p)+' – '+fmtT(mb,state.tz)+dayMark(mb,p)));
tr.appendChild(mk('td','cph-d',s.desc));
tb.appendChild(tr);
state.rows[s.k]=tr;
});
}
function lastSun(y,mo){
var d=new Date(Date.UTC(y,mo,0));
return d.getUTCDate()-d.getUTCDay();
}
function nextDst(ms){
var y=parts(ms,CPH).y;var L=[];
for(var yy=y;yy!==y+2;yy++){
L.push({ms:Date.UTC(yy,2,lastSun(yy,3),1),to:'summer'});
L.push({ms:Date.UTC(yy,9,lastSun(yy,10),1),to:'winter'});
}
for(var i=0;i!==L.length;i++){if(L[i].ms>ms){return L[i];}}
return null;
}
function diffText(m){
if(m===0){return 'เท่ากับโคเปนเฮเกน';}
return (m>0?'เร็วกว่าโคเปนเฮเกน ':'ช้ากว่าโคเปนเฮเกน ')+fmtDiff(m);
}
function renderDst(){
var box=el('cph-dst');clear(box);
var now=Date.now();
var o=offsetMin(now,CPH);
var n=nextDst(now);
var dn=offsetMin(now,state.tz)-o;
box.appendChild(mk('p','','ตอนนี้โคเปนเฮเกนใช้ '+(o===120?'CEST (UTC+2) เวลาฤดูร้อน':'CET (UTC+1) เวลามาตรฐาน')+' เวลาของคุณ'+' '+diffText(dn)));
if(n){
var after=n.ms+3*3600000;
var da=offsetMin(after,state.tz)-offsetMin(after,CPH);
var days=Math.ceil((n.ms-now)/86400000);
var what=n.to==='summer'?'เปลี่ยนเป็นเวลาฤดูร้อน (UTC+2) โดยเลื่อนนาฬิกาไปข้างหน้า 1 ชม.':'เปลี่ยนเป็นเวลามาตรฐาน (UTC+1) โดยเลื่อนนาฬิกากลับ 1 ชม.';
box.appendChild(mk('p','','เปลี่ยนเวลาครั้งถัดไป: '+fmtD(n.ms,CPH)+' (อีกประมาณ '+days+' วัน) โคเปนเฮเกนจะ'+what));
if(da!==dn){
box.appendChild(mk('p','','หลังเปลี่ยนเวลา เวลาของคุณจะ'+diffText(da)+' ทำให้เวลาเปิดปิดตลาดในโซนของคุณขยับไป '+fmtDiff(Math.abs(da-dn))));
}else{
box.appendChild(mk('p','','ความต่างเวลาระหว่างคุณกับโคเปนเฮเกนจะไม่เปลี่ยน'));
}
}
}
function isOpenEx(ex,ms){
var p=parts(ms,ex.tz);
if(p.wd===0||p.wd===6){return false;}
if(ex.id==='cph'&&holName(p.y,p.mo,p.d)){return false;}
var m=p.h*60+p.mi;
for(var i=0;i!==ex.s.length;i++){if(m>=ex.s[i][0]&&ex.s[i][1]>m){return true;}}
return false;
}
function findEx(id){for(var i=0;i!==EX.length;i++){if(EX[i].id===id){return EX[i];}}return EX[0];}
function renderCompare(){
var box=el('cph-tl');clear(box);
var other=findEx(el('cph-cmp').value);
var base=findEx('cph');
var N=96;var STEP=900000;
var now=Date.now();
var u=parts(now,state.tz);
var start=zonedToMs(u.y,u.mo,u.d,0,0,state.tz);
var A=[],B=[],C=[];
for(var i=0;i!==N;i++){
var ms=start+i*STEP+60000;
var a=isOpenEx(base,ms);var b=isOpenEx(other,ms);
A.push(a);B.push(b);C.push(a&&b);
}
function row(arr,cls,label){
box.appendChild(mk('div','cph-lbl',label));
var r=mk('div','cph-row');
arr.forEach(function(v){r.appendChild(mk('div',v?cls:''));});
box.appendChild(r);
}
row(A,'cph-c1','โคเปนเฮเกน (Nasdaq)');
row(B,'cph-c1',other.n);
row(C,'cph-c2','ช่วงที่เปิดพร้อมกัน');
var ax=mk('div','cph-axis');
[0,3,6,9,12,15,18,21,24].forEach(function(h){ax.appendChild(mk('span','',h===24?'24':pad(h)));});
box.appendChild(ax);
var pos=Math.min(100,Math.max(0,(now-start)/(N*STEP)*100));
var nowEl=mk('div','cph-now');nowEl.style.left=pos+'%';
box.appendChild(nowEl);
var runs=[];var cur=null;var cnt=0;
for(var j=0;j!==N;j++){
if(C[j]){
cnt++;
if(cur===null){cur=j;}
}else if(cur!==null){runs.push([cur,j]);cur=null;}
}
if(cur!==null){runs.push([cur,N]);}
var ov=el('cph-ov');
if(runs.length===0){
ov.textContent='วันนี้ตลาดทั้งสองไม่มีช่วงที่เปิดพร้อมกัน (ตามโซนเวลาของคุณ)';
}else{
var txt=runs.map(function(r){return fmtT(start+r[0]*STEP,state.tz)+'–'+fmtT(start+r[1]*STEP,state.tz);}).join(', ');
ov.textContent='ช่วงที่เปิดพร้อมกันวันนี้ (เวลาของคุณ): '+txt+' รวม '+(cnt/4)+' ชม.';
}
}
function renderHolidays(){
var y=+el('cph-yr').value;
var tb=el('cph-hol');clear(tb);
holidays(y).forEach(function(h){
var tr=mk('tr');
tr.appendChild(mk('td','',fmtCiv(h)));
var c=mk('td');c.appendChild(mk('b','',h.n));c.appendChild(mk('br'));c.appendChild(mk('small','',h.en));
tr.appendChild(c);
tr.appendChild(mk('td','',(h.wd===0||h.wd===6)?'ตรงกับวันสุดสัปดาห์ (ตลาดปิดอยู่แล้ว)':'ปิดทั้งวัน'));
tb.appendChild(tr);
});
var p=parts(Date.now(),CPH);
var today=Date.UTC(p.y,p.mo-1,p.d);
var found=null;
[p.y,p.y+1].forEach(function(yy){
holidays(yy).forEach(function(h){
if(!found&&h.wd!==0&&h.wd!==6&&Date.UTC(h.y,h.mo-1,h.d)>=today){found=h;}
});
});
if(found){
var n=Math.round((Date.UTC(found.y,found.mo-1,found.d)-today)/86400000);
el('cph-nexthol').textContent='วันหยุดตลาดถัดไป: '+found.n+' ('+fmtCiv(found)+') '+(n===0?'คือวันนี้':'อีก '+n+' วัน');
}else{el('cph-nexthol').textContent='';}
}
function firstTradingDate(){
var p=parts(Date.now(),CPH);
for(var k=0;k!==16;k++){
var o=addDays(p.y,p.mo,p.d,k);
if(isTradingDay(o)){return o;}
}
return addDays(p.y,p.mo,p.d,0);
}
function ds(o){return ''+o.y+pad(o.mo)+pad(o.d);}
function hm(min){return pad(Math.floor(min/60))+pad(min%60)+'00';}
function stamp(){return new Date().toISOString().replace(/[-:]/g,'').replace(/\.\d{3}/,'');}
function fold(l){
if(!/^[\x00-\x7f]*$/.test(l)){return l;}
var out=[];
while(l.length>73){out.push(l.slice(0,73));l=' '+l.slice(73);}
out.push(l);
return out.join('\r\n');
}
var VTZ=['BEGIN:VTIMEZONE','TZID:Europe/Copenhagen','BEGIN:DAYLIGHT','TZOFFSETFROM:+0100','TZOFFSETTO:+0200','TZNAME:CEST','DTSTART:19700329T020000','RRULE:FREQ=YEARLY;BYMONTH=3;BYDAY=-1SU','END:DAYLIGHT','BEGIN:STANDARD','TZOFFSETFROM:+0200','TZOFFSETTO:+0100','TZNAME:CET','DTSTART:19701025T030000','RRULE:FREQ=YEARLY;BYMONTH=10;BYDAY=-1SU','END:STANDARD','END:VTIMEZONE'];
function icsWrap(body){
var L=['BEGIN:VCALENDAR','VERSION:2.0','PRODID:-//Nasdaq Copenhagen Hours//TH','CALSCALE:GREGORIAN','METHOD:PUBLISH'].concat(VTZ,body,['END:VCALENDAR']);
return L.map(fold).join('\r\n')+'\r\n';
}
function icsMarket(){
var first=ds(firstTradingDate());
var p=parts(Date.now(),CPH);
var ex=[];
[p.y,p.y+1].forEach(function(y){
holidays(y).forEach(function(h){
var s=ds(h);
if(h.wd!==0&&h.wd!==6&&s>first){ex.push(s);}
});
});
var id=(window.location&&window.location.hostname)||'local';
function ev(uid,sum,a,b,desc){
var L=['BEGIN:VEVENT','UID:'+uid+'-'+first+'@'+id,'DTSTAMP:'+stamp(),
'DTSTART;TZID=Europe/Copenhagen:'+first+'T'+hm(a),
'DTEND;TZID=Europe/Copenhagen:'+first+'T'+hm(b),
'RRULE:FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR'];
if(ex.length!==0){L.push('EXDATE;TZID=Europe/Copenhagen:'+ex.map(function(s){return s+'T'+hm(a);}).join(','));}
L.push('SUMMARY:'+sum,'DESCRIPTION:'+desc,'BEGIN:VALARM','TRIGGER:-PT15M','ACTION:DISPLAY','DESCRIPTION:'+sum,'END:VALARM','END:VEVENT');
return L;
}
return icsWrap(ev('cph-open','Nasdaq โคเปนเฮเกน เปิดตลาด',540,545,'เริ่มช่วงซื้อขายต่อเนื่อง 09:00 เวลาโคเปนเฮเกน').concat(ev('cph-close','Nasdaq โคเปนเฮเกน ปิดตลาด',1015,1020,'ช่วงประมูลปิดตลาด 16:55-17:00 เวลาโคเปนเฮเกน')));
}
function icsHolidays(){
var p=parts(Date.now(),CPH);
var id=(window.location&&window.location.hostname)||'local';
var L=[];
[p.y,p.y+1].forEach(function(y){
holidays(y).forEach(function(h){
var nx=addDays(h.y,h.mo,h.d,1);
L.push('BEGIN:VEVENT','UID:cph-hol-'+ds(h)+'@'+id,'DTSTAMP:'+stamp(),'DTSTART;VALUE=DATE:'+ds(h),'DTEND;VALUE=DATE:'+ds(nx),'SUMMARY:Nasdaq โคเปนเฮเกน ปิดทำการ: '+h.n,'TRANSP:TRANSPARENT','END:VEVENT');
});
});
return icsWrap(L);
}
function download(name,text,msgEl){
try{
var b=new Blob([text],{type:'text/calendar;charset=utf-8'});
var u=URL.createObjectURL(b);
var a=document.createElement('a');
a.href=u;a.download=name;
document.body.appendChild(a);a.click();document.body.removeChild(a);
setTimeout(function(){URL.revokeObjectURL(u);},1500);
msgEl.textContent='ดาวน์โหลดไฟล์ '+name+' แล้ว เปิดไฟล์เพื่อเพิ่มลงปฏิทินของคุณ';
}catch(e){
msgEl.textContent='เบราว์เซอร์นี้ดาวน์โหลดไฟล์ไม่ได้ ลองใช้ปุ่ม Google Calendar แทน';
}
}
function gcal(sum,a,b){
var d=ds(firstTradingDate());
return 'https://calendar.google.com/calendar/render?action=TEMPLATE&text='+encodeURIComponent(sum)+'&dates='+d+'T'+hm(a)+'/'+d+'T'+hm(b)+'&ctz='+encodeURIComponent(CPH)+'&recur='+encodeURIComponent('RRULE:FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR')+'&details='+encodeURIComponent('เวลาโคเปนเฮเกน (CET/CEST) ตรวจสอบวันหยุดตลาดก่อนเทรดทุกครั้ง');
}
function renderLinks(){
el('cph-g1').href=gcal('Nasdaq โคเปนเฮเกน เปิดตลาด',540,545);
el('cph-g2').href=gcal('Nasdaq โคเปนเฮเกน ปิดตลาด',1015,1020);
}
function renderAll(){
renderSessions();renderDst();renderCompare();renderHolidays();renderLinks();renderStatus();
}
function validTz(z){try{dtf(z);return true;}catch(e){return false;}}
function fillTz(det){
var sel=el('cph-tz');clear(sel);
var seen={};
var now=Date.now();
function grp(label,list){
var g=document.createElement('optgroup');g.label=label;
list.forEach(function(z){
if(seen[z]||!validTz(z)){return;}
seen[z]=true;
var o=document.createElement('option');o.value=z;o.textContent=tzName(z)+' ('+fmtOff(offsetMin(now,z))+')';
g.appendChild(o);
});
if(g.children.length!==0){sel.appendChild(g);}
}
if(det){grp('ตรวจพบอัตโนมัติ',[det]);}
grp('ยอดนิยม',COMMON);
var all=[];
try{if(Intl.supportedValuesOf){all=Intl.supportedValuesOf('timeZone');}}catch(e){all=[];}
grp('ทั้งหมด',all);
if(!seen[state.tz]){
var o2=document.createElement('option');o2.value=state.tz;o2.textContent=tzName(state.tz);sel.appendChild(o2);
}
sel.value=state.tz;
}
function init(){
var det=null;
try{det=Intl.DateTimeFormat().resolvedOptions().timeZone;}catch(e){det=null;}
var saved=sget('cph-tz');
var tz=saved||det||'Asia/Bangkok';
if(!validTz(tz)){tz='Asia/Bangkok';}
state.tz=tz;
state.h12=sget('cph-h12')==='1';
el('cph-fmt').value=state.h12?'12':'24';
fillTz(det);
var cmp=el('cph-cmp');
EX.forEach(function(x){
if(x.id==='cph'){return;}
var o=document.createElement('option');o.value=x.id;o.textContent=x.n;cmp.appendChild(o);
});
cmp.value='nyc';
var yr=el('cph-yr');
var y0=parts(Date.now(),CPH).y;
[y0,y0+1].forEach(function(y){
var o=document.createElement('option');o.value=String(y);o.textContent=String(y);yr.appendChild(o);
});
el('cph-tz').addEventListener('change',function(){state.tz=this.value;sset('cph-tz',state.tz);renderAll();});
el('cph-fmt').addEventListener('change',function(){state.h12=this.value==='12';sset('cph-h12',state.h12?'1':'0');renderAll();});
cmp.addEventListener('change',renderCompare);
yr.addEventListener('change',renderHolidays);
el('cph-copy').addEventListener('click',function(){
var m=el('cph-copymsg');
var txt='Nasdaq โคเปนเฮเกน: '+el('cph-badge').textContent+' | '+el('cph-count').textContent+' | '+el('cph-sub').textContent;
if(navigator.clipboard&&navigator.clipboard.writeText){
navigator.clipboard.writeText(txt).then(function(){m.textContent='คัดลอกแล้ว';},function(){m.textContent='คัดลอกไม่สำเร็จ';});
}else{m.textContent='เบราว์เซอร์นี้ไม่รองรับการคัดลอกอัตโนมัติ';}
});
el('cph-ics1').addEventListener('click',function(){download('nasdaq-copenhagen-hours.ics',icsMarket(),el('cph-notifmsg'));});
el('cph-ics2').addEventListener('click',function(){download('nasdaq-copenhagen-holidays.ics',icsHolidays(),el('cph-notifmsg'));});
el('cph-notif').addEventListener('click',function(){
var msg=el('cph-notifmsg');
if(!('Notification' in window)){msg.textContent='เบราว์เซอร์นี้ไม่รองรับการแจ้งเตือน';return;}
var which=el('cph-nev').value;
var lead=+el('cph-nlead').value;
var label=which==='open'?'เปิดตลาด':'ปิดตลาด';
function go(){
var now=Date.now();
var minute=which==='open'?540:1020;
var t=nextAt(now,minute);
if(t===null){msg.textContent='ไม่พบรอบถัดไป';return;}
var when=t-lead*60000;
if(now>=when){t=nextAt(t,minute);when=t-lead*60000;}
var delay=when-now;
if(delay>2000000000){msg.textContent='รอบถัดไปไกลเกินไป ลองใช้ไฟล์ .ics แทน';return;}
if(state.notif){clearTimeout(state.notif);}
state.notif=setTimeout(function(){
try{new Notification('Nasdaq โคเปนเฮเกน',{body:'อีก '+lead+' นาที '+label+' ('+fmtT(t,state.tz)+' เวลาของคุณ)'});}catch(e){}
},delay);
msg.textContent='ตั้งเตือนแล้ว: '+label+' '+fmtD(t,state.tz)+' '+fmtT(t,state.tz)+' (เตือนก่อน '+lead+' นาที) โปรดเปิดหน้านี้ค้างไว้';
}
if(Notification.permission==='granted'){go();return;}
if(Notification.permission==='denied'){msg.textContent='การแจ้งเตือนถูกปิดในเบราว์เซอร์ โปรดอนุญาตในการตั้งค่าไซต์';return;}
Promise.resolve(Notification.requestPermission()).then(function(r){
if(r==='granted'){go();}else{msg.textContent='ไม่ได้รับอนุญาตให้แจ้งเตือน';}
});
});
}
function tick(){
var p=parts(Date.now(),CPH);
var key=p.y+'-'+p.mo+'-'+p.d;
if(key!==state.day){state.day=key;renderAll();}else{renderStatus();}
}
try{
init();
tick();
setInterval(tick,1000);
}catch(err){
var bd=el('cph-badge');
if(bd){bd.className='cph-badge grey';bd.textContent='เบราว์เซอร์ของคุณไม่รองรับเครื่องมือนี้';}
}
})();
</script>

## วิธีใช้งานเครื่องมือ

1. **เลือกโซนเวลา** เครื่องมือตรวจจับโซนเวลาของอุปกรณ์ให้อัตโนมัติ หากต้องการเปลี่ยน ให้เลือกจากช่อง "โซนเวลาของคุณ" ระบบจะจำค่าที่เลือกไว้ในเบราว์เซอร์
2. **เลือกรูปแบบเวลา** สลับระหว่าง 24 ชั่วโมงกับ 12 ชั่วโมง (AM/PM) ได้ที่ช่อง "รูปแบบเวลา"
3. **ดูสถานะตลาด** การ์ดด้านบนแสดงว่าตลาดเปิดหรือปิด ช่วงใดของวัน และนับถอยหลังถึงเวลาเปิดหรือปิดครั้งถัดไป กดปุ่ม "คัดลอกสรุปสถานะ" เพื่อส่งต่อให้เพื่อนหรือทีม
4. **ตรวจตารางช่วงซื้อขาย** ตารางแสดงเวลาแต่ละช่วงทั้งตามเวลาโคเปนเฮเกนและเวลาของคุณ แถวที่ไฮไลต์คือช่วงปัจจุบัน หากมีเครื่องหมาย (+1 วัน) แปลว่าเวลานั้นตรงกับวันถัดไปในโซนของคุณ
5. **เทียบกับตลาดอื่น** เลือกตลาดที่ต้องการ เช่น นิวยอร์กหรือกรุงเทพฯ แถบสีเขียวคือช่วงเปิด แถบสีน้ำเงินคือช่วงที่เปิดพร้อมกัน ใช้วางแผนเทรดข้ามตลาดได้
6. **เช็กวันหยุดและเวลาออมแสง** เลือกปีเพื่อดูวันหยุดตลาด และดูวันที่โคเปนเฮเกนเปลี่ยนเวลาครั้งถัดไป เพราะความต่างเวลากับประเทศของคุณจะเปลี่ยนไป 1 ชั่วโมง
7. **ตั้งเตือน** ดาวน์โหลดไฟล์ .ics เพื่อเพิ่มเวลาเปิดปิดและวันหยุดลงปฏิทิน หรือใช้ปุ่ม Google Calendar หากต้องการเตือนระหว่างเปิดหน้านี้ไว้ ให้เลือกเหตุการณ์และเวลาล่วงหน้า แล้วกด "ตั้งการแจ้งเตือนในเบราว์เซอร์"

## ความหมายของคำศัพท์

- **Nasdaq Copenhagen (Nasdaq โคเปนเฮเกน)** ตลาดหลักทรัพย์ของประเทศเดนมาร์ก เป็นส่วนหนึ่งของเครือข่าย Nasdaq Nordic ซื้อขายหุ้นและตราสารอื่นเป็นสกุลเงินโครนเดนมาร์ก (DKK)
- **Pre-open (ก่อนเปิดตลาด)** ช่วงที่ผู้ลงทุนส่งคำสั่งซื้อขายเข้าระบบได้ก่อนตลาดเปิด ราคาเปิดจะถูกคำนวณจากคำสั่งที่สะสมไว้
- **Opening auction (การประมูลเปิดตลาด)** กระบวนการจับคู่คำสั่งสะสมเพื่อกำหนดราคาเปิดของวัน เกิดขึ้นเมื่อสิ้นสุดช่วง Pre-open
- **Continuous trading (ซื้อขายต่อเนื่อง)** ช่วงหลักของวัน คำสั่งซื้อและขายที่ราคาตรงกันจะถูกจับคู่ทันที
- **Closing auction (ประมูลปิดตลาด)** ช่วงสั้นๆ ก่อนปิด ที่ระบบรวบรวมคำสั่งเพื่อกำหนดราคาปิด
- **Post-trade (หลังปิดตลาด)** ช่วงรายงานธุรกรรมที่ราคาปิด ไม่ใช่การซื้อขายต่อเนื่องแบบปกติ
- **CET / CEST** เวลายุโรปกลาง CET คือเวลามาตรฐานช่วงฤดูหนาว (UTC+1) ส่วน CEST คือเวลาฤดูร้อน (UTC+2)
- **DST (Daylight Saving Time / เวลาออมแสง)** การเลื่อนนาฬิกาไปข้างหน้า 1 ชั่วโมงในช่วงฤดูร้อน ยุโรปเปลี่ยนวันอาทิตย์สุดท้ายของเดือนมีนาคมและตุลาคม
- **UTC offset (ส่วนต่างจาก UTC)** ตัวเลขที่บอกว่าโซนเวลานั้นเร็วหรือช้ากว่าเวลามาตรฐานสากล UTC กี่ชั่วโมง เช่น กรุงเทพฯ คือ UTC+7
- **โซนเวลา (Time zone)** เขตที่ใช้เวลาท้องถิ่นเดียวกัน เช่น Asia/Bangkok หรือ Europe/Copenhagen
- **ช่วงเปิดพร้อมกัน (Overlap)** ช่วงเวลาที่ตลาดสองแห่งเปิดซื้อขายพร้อมกัน มักมีสภาพคล่องสูงและเหมาะกับการเทรดข้ามตลาด
- **วันหยุดตลาด (Market holiday)** วันที่ตลาดปิดทั้งวัน แม้เป็นวันธรรมดา เช่น วันศุกร์ประเสริฐ วันคริสต์มาส และวันสิ้นปี
- **ไฟล์ .ics** ไฟล์มาตรฐานของปฏิทิน นำเข้าได้ใน Google Calendar, Apple Calendar และ Outlook โดยเวลาจะปรับตามโซนเวลาและเวลาออมแสงให้อัตโนมัติ

## คำถามที่พบบ่อย

**Nasdaq โคเปนเฮเกนเปิดกี่โมง ปิดกี่โมง**
ซื้อขายต่อเนื่องตั้งแต่ 09:00 ถึงประมาณ 17:00 ตามเวลาโคเปนเฮเกน วันจันทร์ถึงศุกร์ ยกเว้นวันหยุดตลาด

**ตรงกับเวลาไทยหรืออินโดนีเซีย (WIB) กี่โมง**
ช่วงฤดูหนาว (CET) ตลาดเปิด 15:00 และปิด 23:00 เวลาไทย/WIB ช่วงฤดูร้อน (CEST) ตลาดเปิด 14:00 และปิด 22:00 เวลาไทย/WIB เครื่องมือด้านบนคำนวณให้ตามวันที่จริงโดยอัตโนมัติ

**ทำไมเวลาเปิดปิดในโซนของฉันเปลี่ยนไปครึ่งปี**
เพราะยุโรปใช้เวลาออมแสง ขณะที่ไทยและอินโดนีเซียไม่ใช้ ความต่างเวลาจึงเปลี่ยน 1 ชั่วโมงปีละสองครั้ง

**ตลาดหยุดวันไหนบ้าง**
วันขึ้นปีใหม่ วันพฤหัสบดีศักดิ์สิทธิ์ วันศุกร์ประเสริฐ วันจันทร์หลังอีสเตอร์ วันพระเยซูเสด็จขึ้นสวรรค์ วันจันทร์เพนเทคอสต์ วันที่ 24, 25, 26 และ 31 ธันวาคม ดูวันที่จริงของแต่ละปีได้ในตารางวันหยุดด้านบน

## หมายเหตุ

เครื่องมือนี้ให้ข้อมูลเพื่อประกอบการวางแผนเท่านั้น ไม่ใช่คำแนะนำการลงทุน เวลาซื้อขาย วันหยุด และการปิดกะทันหันอาจเปลี่ยนแปลงได้ กรุณาตรวจสอบประกาศอย่างเป็นทางการจาก Nasdaq Nordic ก่อนตัดสินใจเสมอ ปรับปรุงข้อมูลล่าสุด 10 ธันวาคม 2026