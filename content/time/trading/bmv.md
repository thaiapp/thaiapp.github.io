---
title: เวลาเปิดปิด ตลาดหลักทรัพย์เม็กซิโก ออนไลน์ ฟรี
h1: เวลาเปิดปิด ตลาดหลักทรัพย์เม็กซิโก
description: ดูเวลาเปิดปิดตลาดหลักทรัพย์เม็กซิโก (BMV) แบบเรียลไทม์ แปลงเป็นเวลาของคุณ พร้อมนับถอยหลัง วันหยุดตลาด 2026-2027 และเทียบเวลากับตลาดหุ้นสหรัฐฯ ใช้งานฟรี
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-17T09:00:00+07:00'
weight: 223
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิด ตลาดหลักทรัพย์เม็กซิโก
- เวลาเปิดปิด ตลาดหลักทรัพย์เม็กซิโก ออนไลน์
- เวลาและนาฬิกา
---

ตรวจสอบว่าตลาดหลักทรัพย์เม็กซิโก (Bolsa Mexicana de Valores หรือ BMV) **เปิดหรือปิดอยู่ตอนนี้** พร้อมนับถอยหลังถึงเวลาเปิดหรือปิด และแปลงเวลาซื้อขายเป็นเขตเวลาของคุณโดยอัตโนมัติ

<div id="bmv-tool">
<style>
#bmv-tool{--bg:rgba(127,127,127,.08);--bd:rgba(127,127,127,.3);--mut:rgba(127,127,127,.95);--open:#1d7a5f;--pre:#b7791f;--shut:#b4442f;--cmp:#3f67a3;margin:1.2rem 0;line-height:1.5;font-variant-numeric:tabular-nums}
@media (prefers-color-scheme:dark){
#bmv-tool{--open:#4cc9a0;--pre:#e8b04a;--shut:#ee8a74;--cmp:#8db1e6}
}
#bmv-tool *{box-sizing:border-box}
#bmv-tool h2{font-size:1.15rem;margin:1.6rem 0 .6rem}
#bmv-tool .bt-ctl{display:flex;flex-wrap:wrap;gap:.75rem;align-items:flex-end;margin-bottom:1rem}
#bmv-tool label{display:flex;flex-direction:column;gap:.25rem;font-size:.85rem;color:var(--mut)}
#bmv-tool select,#bmv-tool input[type=date],#bmv-tool button{font:inherit;color:inherit;background:transparent;border:1px solid var(--bd);border-radius:8px;padding:.5rem .7rem;min-height:44px;max-width:100%}
#bmv-tool button{cursor:pointer}
#bmv-tool button:hover{background:var(--bg)}
#bmv-tool select:focus-visible,#bmv-tool input:focus-visible,#bmv-tool button:focus-visible{outline:2px solid var(--cmp);outline-offset:2px}
#bmv-tool .bt-status{border:1px solid var(--bd);border-left:10px solid var(--shut);border-radius:10px;padding:1rem 1.2rem;background:var(--bg)}
#bmv-tool .bt-status[data-state=open]{border-left-color:var(--open)}
#bmv-tool .bt-status[data-state=pre]{border-left-color:var(--pre)}
#bmv-tool .bt-state{font-size:clamp(1.3rem,4vw,1.8rem);font-weight:700}
#bmv-tool .bt-cdwrap{display:flex;flex-direction:column;margin:.4rem 0}
#bmv-tool .bt-cdlabel{font-size:.9rem;color:var(--mut)}
#bmv-tool .bt-cd{font-size:clamp(2rem,9vw,3.2rem);font-weight:700;letter-spacing:.02em}
#bmv-tool .bt-sub{font-size:.92rem;margin-bottom:.8rem}
#bmv-tool .bt-clocks{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:.6rem;border-top:1px solid var(--bd);padding-top:.7rem}
#bmv-tool .bt-clocks span{display:block;font-size:.8rem;color:var(--mut)}
#bmv-tool .bt-clocks b{font-size:1.25rem}
#bmv-tool .bt-note{margin:.6rem 0;padding:.55rem .8rem;border-radius:8px;background:var(--bg);font-size:.9rem}
#bmv-tool .bt-note.off{border-left:4px solid var(--shut)}
#bmv-tool .bt-wrap{overflow-x:auto}
#bmv-tool table{width:100%;border-collapse:collapse;font-size:.95rem}
#bmv-tool th,#bmv-tool td{text-align:left;padding:.5rem .6rem;border-bottom:1px solid var(--bd);vertical-align:top}
#bmv-tool thead th{font-size:.85rem;color:var(--mut)}
#bmv-tool .bt-row{display:grid;grid-template-columns:8rem 1fr;gap:.5rem;align-items:center;margin:.35rem 0;font-size:.85rem}
#bmv-tool .bt-track{position:relative;height:24px;background:var(--bg);border-radius:6px;overflow:hidden}
#bmv-tool .bt-seg{position:absolute;top:0;bottom:0;border-radius:3px}
#bmv-tool .bt-seg.pre{background:var(--pre)}
#bmv-tool .bt-seg.open{background:var(--open)}
#bmv-tool .bt-seg.cmp{background:var(--cmp)}
#bmv-tool .bt-seg.off{opacity:.3}
#bmv-tool .bt-now{position:absolute;top:0;bottom:0;width:2px;background:currentColor;z-index:2;display:none}
#bmv-tool .bt-axis{position:relative;height:1.3rem;font-size:.75rem;color:var(--mut)}
#bmv-tool .bt-axis span{position:absolute;top:0;transform:translateX(-50%);white-space:nowrap}
#bmv-tool .bt-axis span.first{transform:none}
#bmv-tool .bt-axis span.last{transform:translateX(-100%)}
#bmv-tool .bt-legend{display:flex;flex-wrap:wrap;gap:.4rem 1rem;font-size:.8rem;color:var(--mut);margin:.4rem 0}
#bmv-tool .bt-legend i{display:inline-block;width:.8rem;height:.8rem;border-radius:2px;margin-right:.3rem;vertical-align:-1px}
#bmv-tool .bt-btns{display:flex;flex-wrap:wrap;gap:.6rem;align-items:center;margin:.6rem 0}
#bmv-tool .bt-msg{font-size:.85rem;color:var(--mut);min-height:1.2rem}
@media (max-width:560px){
#bmv-tool .bt-row{grid-template-columns:5.2rem 1fr;font-size:.78rem}
}
@media (prefers-reduced-motion:reduce){
#bmv-tool *{transition:none!important;animation:none!important}
}
</style>
<noscript><p>เครื่องมือนี้ต้องเปิดใช้งาน JavaScript หากปิดอยู่ ให้ดูเวลามาตรฐานของ BMV ในตารางด้านล่างของหน้านี้</p></noscript>
<div class="bt-ctl">
<label>เขตเวลาของคุณ<select id="bt-tz"></select></label>
<label>วันที่ (ตามปฏิทินเม็กซิโก)<input type="date" id="bt-date"></label>
<button type="button" id="bt-today">วันนี้</button>
</div>
<div class="bt-status" id="bt-status" data-state="closed">
<div class="bt-state" id="bt-state" aria-live="polite">กำลังโหลด...</div>
<div class="bt-cdwrap"><span class="bt-cdlabel" id="bt-cdlabel">&nbsp;</span><span class="bt-cd" id="bt-cd">--:--:--</span></div>
<div class="bt-sub" id="bt-sub"></div>
<div class="bt-clocks">
<div><span>เวลาเม็กซิโกซิตี้ (UTC-6)</span><b id="bt-mxclock">--:--:--</b></div>
<div><span id="bt-myname">เวลาของคุณ</span><b id="bt-myclock">--:--:--</b></div>
</div>
</div>
<h2 id="bt-h1">ตารางเวลาประจำวัน: <span id="bt-dlabel"></span></h2>
<div class="bt-note" id="bt-note"></div>
<div class="bt-wrap">
<table>
<thead><tr><th>ช่วงเวลา</th><th>เวลาเม็กซิโกซิตี้</th><th id="bt-mycol">เวลาของคุณ</th></tr></thead>
<tbody id="bt-rows"></tbody>
</table>
</div>
<h2 id="bt-h2">ไทม์ไลน์ 24 ชั่วโมง เทียบกับตลาดอื่น</h2>
<div class="bt-ctl">
<label>เปรียบเทียบกับ<select id="bt-cmp">
<option value="nyse">NYSE / Nasdaq (สหรัฐฯ)</option>
<option value="lse">ลอนดอน (LSE)</option>
<option value="tse">โตเกียว (TSE)</option>
<option value="set">ไทย (SET)</option>
<option value="none">ไม่เปรียบเทียบ</option>
</select></label>
</div>
<div id="bt-tl"></div>
<div class="bt-legend"><span><i style="background:var(--pre)"></i>ช่วงก่อนเปิด</span><span><i style="background:var(--open)"></i>ซื้อขายต่อเนื่อง</span><span><i style="background:var(--cmp)"></i>ตลาดที่เปรียบเทียบ</span><span><i style="background:currentColor"></i>เวลาปัจจุบัน</span></div>
<div class="bt-note" id="bt-ov"></div>
<h2 id="bt-h3">วันหยุดตลาดและการแจ้งเตือน</h2>
<div class="bt-note" id="bt-hol"></div>
<div class="bt-btns">
<label>ปีของปฏิทิน<select id="bt-year"><option value="2026">2026</option><option value="2027">2027</option></select></label>
<button type="button" id="bt-ics">ดาวน์โหลดวันหยุด (.ics)</button>
<button type="button" id="bt-copy">คัดลอกสรุปเวลา</button>
<label style="flex-direction:row;align-items:center;gap:.5rem"><input type="checkbox" id="bt-rem">เตือนก่อนเปิดตลาด 15 นาที</label>
</div>
<div class="bt-msg" id="bt-msg" aria-live="polite"></div>
<script>
(function(){
'use strict';
var H=3600000,MIN=60000,DAY=86400000,MX=-6*H;
var TH_M=['ม.ค.','ก.พ.','มี.ค.','เม.ย.','พ.ค.','มิ.ย.','ก.ค.','ส.ค.','ก.ย.','ต.ค.','พ.ย.','ธ.ค.'];
var TH_D=['อาทิตย์','จันทร์','อังคาร','พุธ','พฤหัสบดี','ศุกร์','เสาร์'];
var ZONES=[['Asia/Bangkok','กรุงเทพฯ / ฮานอย'],['Asia/Jakarta','จาการ์ตา (WIB)'],['Asia/Makassar','มากัสซาร์ (WITA)'],['Asia/Jayapura','จายาปุระ (WIT)'],['Asia/Singapore','สิงคโปร์'],['Asia/Kuala_Lumpur','กัวลาลัมเปอร์'],['Asia/Manila','มะนิลา'],['Asia/Hong_Kong','ฮ่องกง'],['Asia/Shanghai','ปักกิ่ง / เซี่ยงไฮ้'],['Asia/Tokyo','โตเกียว'],['Asia/Seoul','โซล'],['Asia/Kolkata','อินเดีย'],['Asia/Dubai','ดูไบ'],['Europe/London','ลอนดอน'],['Europe/Paris','ปารีส / ยุโรปกลาง'],['America/New_York','นิวยอร์ก'],['America/Chicago','ชิคาโก'],['America/Los_Angeles','ลอสแอนเจลิส'],['America/Mexico_City','เม็กซิโกซิตี้'],['Australia/Sydney','ซิดนีย์'],['UTC','UTC']];
var MK={nyse:{n:'NYSE / Nasdaq',tz:'America/New_York',s:[[9,30,16,0]]},lse:{n:'ลอนดอน (LSE)',tz:'Europe/London',s:[[8,0,16,30]]},tse:{n:'โตเกียว (TSE)',tz:'Asia/Tokyo',s:[[9,0,11,30],[12,30,15,30]]},set:{n:'ไทย (SET)',tz:'Asia/Bangkok',s:[[10,0,12,30],[14,30,16,30]]}
};
function g(i){return document.getElementById(i);}
function p2(n){return (n>9?'':'0')+n;}
function setText(e,t){if(e.textContent!==t){e.textContent=t;}
}
function mk(tag,cls,txt){var e=document.createElement(tag);if(cls){e.className=cls;}if(txt!==undefined){e.textContent=txt;}return e;}
function clear(e){while(e.firstChild){e.removeChild(e.firstChild);}
}
function lsGet(k){try{return window.localStorage.getItem(k);}catch(e){return null;}
}
function lsSet(k,v){try{window.localStorage.setItem(k,v);}catch(e){}
}
var fmtCache={};
function fmt(tz){
if(!fmtCache[tz]){
fmtCache[tz]=new Intl.DateTimeFormat('en-US',{timeZone:tz,hourCycle:'h23',year:'numeric',month:'numeric',day:'numeric',hour:'numeric',minute:'numeric',second:'numeric'});
}
return fmtCache[tz];
}
function okTz(z){try{fmt(z);return true;}catch(e){return false;}
}
function parts(ms,tz){
var a=fmt(tz).formatToParts(new Date(ms)),o={},i;
for(i=0;a.length>i;i++){if(a[i].type!=='literal'){o[a[i].type]=parseInt(a[i].value,10);}
}
if(o.hour===24){o.hour=0;}
return o;
}
function offs(ms,tz){
var q=parts(ms,tz);
return Date.UTC(q.year,q.month-1,q.day,q.hour,q.minute,q.second)-Math.floor(ms/1000)*1000;
}
function zonedToUtc(y,m,d,h,mi,tz){
var gs=Date.UTC(y,m-1,d,h,mi),t=gs-offs(gs,tz);
t=gs-offs(t,tz);
return t;
}
function utcLabel(tz,ms){
var o=Math.round(offs(ms,tz)/MIN),s=o>=0?'+':'-',a=Math.abs(o),h=Math.floor(a/60),mm=a%60;
return 'UTC'+s+h+(mm?':'+p2(mm):'');
}
function mxParts(ms){var d=new Date(ms+MX);return {y:d.getUTCFullYear(),m:d.getUTCMonth()+1,d:d.getUTCDate(),wd:d.getUTCDay()};}
function mxUtc(y,m,d,h,mi){return Date.UTC(y,m-1,d,h,mi)-MX;}
function mxHm(ms){var d=new Date(ms+MX);return p2(d.getUTCHours())+':'+p2(d.getUTCMinutes());}
function mxHms(ms){var d=new Date(ms+MX);return p2(d.getUTCHours())+':'+p2(d.getUTCMinutes())+':'+p2(d.getUTCSeconds());}
function hhmm(ms,tz){var q=parts(ms,tz);return p2(q.hour)+':'+p2(q.minute);}
function hhmmss(ms,tz){var q=parts(ms,tz);return p2(q.hour)+':'+p2(q.minute)+':'+p2(q.second);}
function dayShift(ms,tz,y,m,d){var q=parts(ms,tz);return Math.round((Date.UTC(q.year,q.month-1,q.day)-Date.UTC(y,m-1,d))/DAY);}
function shiftTxt(n){return n===0?'':(n>0?' (+'+n+' วัน)':' ('+n+' วัน)');}
function spanTxt(a,b,tz,y,m,d){return hhmm(a,tz)+shiftTxt(dayShift(a,tz,y,m,d))+' – '+hhmm(b,tz)+shiftTxt(dayShift(b,tz,y,m,d));}
function dateKey(y,m,d){return y+'-'+p2(m)+'-'+p2(d);}
function dlabel(y,m,d){var wd=new Date(Date.UTC(y,m-1,d)).getUTCDay();return 'วัน'+TH_D[wd]+'ที่ '+d+' '+TH_M[m-1]+' '+y;}
function localStr(ms,tz){var q=parts(ms,tz),wd=new Date(Date.UTC(q.year,q.month-1,q.day)).getUTCDay();return 'วัน'+TH_D[wd]+' '+q.day+' '+TH_M[q.month-1]+' '+p2(q.hour)+':'+p2(q.minute)+' น.';}
function cd(ms){
if(0>ms){ms=0;}
var s=Math.floor(ms/1000),dd=Math.floor(s/86400),hh=Math.floor((s%86400)/3600),mm=Math.floor((s%3600)/60),ss=s%60;
return (dd>0?dd+' วัน ':'')+p2(hh)+':'+p2(mm)+':'+p2(ss);
}
function nthWd(y,m0,wd,n){var first=new Date(Date.UTC(y,m0,1)).getUTCDay();return 1+((wd-first+7)%7)+(n-1)*7;}
function easter(y){
var a=y%19,b=Math.floor(y/100),c=y%100,d=Math.floor(b/4),e=b%4,f=Math.floor((b+8)/25),gg=Math.floor((b-f+1)/3),h=(19*a+b-d-gg+15)%30,i=Math.floor(c/4),k=c%4,l=(32+2*e+2*i-h-k)%7,m=Math.floor((a+11*h+22*l)/451);
return [Math.floor((h+l-7*m+114)/31),((h+l-7*m+114)%31)+1];
}
var holCache={};
function holidays(y){
if(holCache[y]){return holCache[y];}
var e=easter(y),eu=Date.UTC(y,e[0]-1,e[1]),th=new Date(eu-3*DAY),fr=new Date(eu-2*DAY);
var L=[[1,1,'วันขึ้นปีใหม่'],[2,nthWd(y,1,1,1),'วันรัฐธรรมนูญ'],[3,nthWd(y,2,1,3),'วันเบนิโต ฆัวเรซ'],[th.getUTCMonth()+1,th.getUTCDate(),'วันพฤหัสบดีศักดิ์สิทธิ์'],[fr.getUTCMonth()+1,fr.getUTCDate(),'วันศุกร์ประเสริฐ'],[5,1,'วันแรงงาน'],[9,16,'วันประกาศอิสรภาพ'],[11,2,'วันแห่งความตาย'],[11,nthWd(y,10,1,3),'วันปฏิวัติเม็กซิโก'],[12,12,'วันพระแม่กัวดาลูเป'],[12,25,'วันคริสต์มาส']];
var out=[],i,x;
for(i=0;L.length>i;i++){x=L[i];out.push({y:y,m:x[0],d:x[1],name:x[2],wd:new Date(Date.UTC(y,x[0]-1,x[1])).getUTCDay()});}
out.sort(function(p,q){return (p.m*100+p.d)-(q.m*100+q.d);});
holCache[y]=out;
return out;
}
function holName(y,m,d){var L=holidays(y),i;for(i=0;L.length>i;i++){if(L[i].m===m&&L[i].d===d){return L[i].name;}
}return '';}
function usDst(y){return [Date.UTC(y,2,nthWd(y,2,0,2))+DAY,Date.UTC(y,10,nthWd(y,10,0,1))];}
function isSummer(y,m,d){var r=usDst(y),t=Date.UTC(y,m-1,d);return t>=r[0]&&r[1]>t;}
function sessionFor(y,m,d){
var s=isSummer(y,m,d),sh=s?-1:0;
return {summer:s,pre:mxUtc(y,m,d,8+sh,0),open:mxUtc(y,m,d,8+sh,30),close:mxUtc(y,m,d,15+sh,0)};
}
function closedReason(y,m,d){
var wd=new Date(Date.UTC(y,m-1,d)).getUTCDay();
if(wd===0||wd===6){return 'วันหยุดสุดสัปดาห์';}
var h=holName(y,m,d);
return h?('วันหยุดตลาด: '+h):'';
}
function status(now){
var mp=mxParts(now),i,t,y,m,d,ss;
for(i=0;15>i;i++){
t=new Date(Date.UTC(mp.y,mp.m-1,mp.d+i));y=t.getUTCFullYear();m=t.getUTCMonth()+1;d=t.getUTCDate();
if(closedReason(y,m,d)){continue;}
ss=sessionFor(y,m,d);
if(ss.close>now){
if(now>=ss.open){return {state:'open',target:ss.close,ss:ss};}
if(now>=ss.pre){return {state:'pre',target:ss.open,ss:ss};}
return {state:'closed',target:ss.open,ss:ss};
}
}
return {state:'closed',target:now,ss:sessionFor(mp.y,mp.m,mp.d)};
}
function nextHoliday(now){
var mp=mxParts(now),today=Date.UTC(mp.y,mp.m-1,mp.d),k,L,i,t;
for(k=0;3>k;k++){
L=holidays(mp.y+k);
for(i=0;L.length>i;i++){
t=Date.UTC(L[i].y,L[i].m-1,L[i].d);
if(t>=today&&L[i].wd!==0&&L[i].wd!==6){return {h:L[i],days:Math.round((t-today)/DAY)};}
}
}
return null;
}
function cmpSegs(k,y,m,d){
var c=MK[k],out=[],i,j,dt,wd,a,Y,M,D;
for(i=-1;1>=i;i++){
dt=new Date(Date.UTC(y,m-1,d+i));wd=dt.getUTCDay();
if(wd===0||wd===6){continue;}
Y=dt.getUTCFullYear();M=dt.getUTCMonth()+1;D=dt.getUTCDate();
for(j=0;c.s.length>j;j++){a=c.s[j];out.push([zonedToUtc(Y,M,D,a[0],a[1],c.tz),zonedToUtc(Y,M,D,a[2],a[3],c.tz)]);}
}
return out;
}
var det='UTC';
try{det=Intl.DateTimeFormat().resolvedOptions().timeZone||'UTC';}catch(e0){}
var tz0=lsGet('bmv_tz')||det;
if(!okTz(tz0)){tz0='Asia/Bangkok';}
var cmp0=lsGet('bmv_cmp');
if(!cmp0||(cmp0!=='none'&&!MK[cmp0])){cmp0='nyse';}
var nowInit=Date.now(),mp0=mxParts(nowInit);
var S={tz:tz0,y:mp0.y,m:mp0.m,d:mp0.d,cmp:cmp0};
var TL={t0:0,w:DAY,now:[]};
var notified={};
function fillZones(){
var sel=g('bt-tz'),i,found=false,o;
clear(sel);
for(i=0;ZONES.length>i;i++){if(ZONES[i][0]===S.tz){found=true;}
}
if(!found){o=mk('option',null,S.tz+' (ตามอุปกรณ์, '+utcLabel(S.tz,nowInit)+')');o.value=S.tz;sel.appendChild(o);}
for(i=0;ZONES.length>i;i++){
if(okTz(ZONES[i][0])){o=mk('option',null,ZONES[i][1]+' ('+utcLabel(ZONES[i][0],nowInit)+')');o.value=ZONES[i][0];sel.appendChild(o);}
}
sel.value=S.tz;
}
function drawTL(){
var tl=g('bt-tl'),y=S.y,m=S.m,d=S.d,tz=S.tz,ss=sessionFor(y,m,d),off=closedReason(y,m,d)!=='';
var W=DAY,t0=Math.floor((ss.pre-3*H)/H)*H,k,cs,i,tr,ax,tk,ov=[],tot=0,a,b,txt;
clear(tl);TL.now=[];TL.t0=t0;TL.w=W;
function seg(track,s,e,cls){
var l=(s-t0)/W*100,r=(e-t0)/W*100;
if(0>l){l=0;}
if(r>100){r=100;}
if(l>=r){return;}
var el=mk('div','bt-seg '+cls);el.style.left=l+'%';el.style.width=(r-l)+'%';track.appendChild(el);
}
function row(label){
var rw=mk('div','bt-row'),lb=mk('div',null,label),t=mk('div','bt-track'),n=mk('div','bt-now');
rw.appendChild(lb);rw.appendChild(t);t.appendChild(n);TL.now.push(n);tl.appendChild(rw);
return t;
}
tr=row('BMV เม็กซิโก');
seg(tr,ss.pre,ss.open,'pre'+(off?' off':''));
seg(tr,ss.open,ss.close,'open'+(off?' off':''));
if(S.cmp!=='none'){
cs=cmpSegs(S.cmp,y,m,d);
tr=row(MK[S.cmp].n);
for(i=0;cs.length>i;i++){seg(tr,cs[i][0],cs[i][1],'cmp');}
if(!off){
for(i=0;cs.length>i;i++){
a=Math.max(ss.open,cs[i][0]);b=Math.min(ss.close,cs[i][1]);
if(b>a){ov.push([a,b]);tot+=b-a;}
}
}
}
ax=mk('div','bt-row');ax.appendChild(mk('div',null,''));
tk=mk('div','bt-axis');
for(k=0;8>=k;k++){
a=mk('span',k===0?'first':(k===8?'last':''),hhmm(t0+k*3*H,tz));
a.style.left=(k*3/24*100)+'%';
tk.appendChild(a);
}
ax.appendChild(tk);tl.appendChild(ax);
if(S.cmp==='none'){txt='เลือกตลาดจากรายการด้านบนเพื่อดูช่วงเวลาที่เปิดซื้อขายพร้อมกัน';}
else if(off){txt='วันที่เลือกเป็นวันหยุดของ BMV จึงไม่มีช่วงที่เปิดซื้อขายพร้อมกับ '+MK[S.cmp].n;}
else if(ov.length===0){txt='ไม่มีช่วงที่ BMV และ '+MK[S.cmp].n+' เปิดซื้อขายพร้อมกันในวันนี้ (ยังไม่รวมวันหยุดของตลาดนั้น)';}
else{
var lst=[],tm=Math.round(tot/MIN);
for(i=0;ov.length>i;i++){lst.push(spanTxt(ov[i][0],ov[i][1],tz,y,m,d));}
txt='ช่วงที่ BMV และ '+MK[S.cmp].n+' เปิดซื้อขายพร้อมกัน (เวลาของคุณ): '+lst.join(', ')+' รวม '+Math.floor(tm/60)+' ชม. '+(tm%60)+' นาที (ยังไม่รวมวันหยุดของตลาดนั้น)';
}
setText(g('bt-ov'),txt);
}
function render(){
var y=S.y,m=S.m,d=S.d,tz=S.tz,ss=sessionFor(y,m,d),why=closedReason(y,m,d),tb=g('bt-rows'),i,r,tr,note=g('bt-note');
var rows=[['ช่วงประมูลก่อนเปิดตลาด (Pre-open)',ss.pre,ss.open],['ช่วงซื้อขายต่อเนื่อง (Continuous)',ss.open,ss.close]];
setText(g('bt-dlabel'),dlabel(y,m,d));
setText(g('bt-mycol'),'เวลาของคุณ ('+utcLabel(tz,ss.open)+')');
clear(tb);
for(i=0;rows.length>i;i++){
r=rows[i];tr=mk('tr');
tr.appendChild(mk('th',null,r[0]));
tr.appendChild(mk('td',null,mxHm(r[1])+' – '+mxHm(r[2])));
tr.appendChild(mk('td',null,spanTxt(r[1],r[2],tz,y,m,d)));
tb.appendChild(tr);
}
if(why){
note.className='bt-note off';
setText(note,'ตลาดปิดทำการในวันนี้ ('+why+') ตารางด้านล่างเป็นเวลามาตรฐานหากเปิดทำการ');
}else{
note.className='bt-note';
setText(note,ss.summer?'วันนี้ BMV ใช้ตารางเวลาฤดูร้อน (7:30–14:00 น. เวลาเม็กซิโก) เพื่อให้ตรงกับ NYSE และ Nasdaq ในช่วงที่สหรัฐฯ ใช้เวลาออมแสง':'วันนี้ BMV ใช้ตารางเวลามาตรฐาน (8:30–15:00 น. เวลาเม็กซิโก) ซึ่งตรงกับ NYSE และ Nasdaq ในช่วงที่สหรัฐฯ ไม่ใช้เวลาออมแสง');
}
drawTL();
tick();
}
function tick(){
var now=Date.now(),st=status(now),tz=S.tz,i,p,el,nh,tx;
var lbl={open:'เปิดทำการ: กำลังซื้อขาย',pre:'ช่วงก่อนเปิดตลาด (ประมูลราคาเปิด)',closed:'ปิดทำการ'};
var cl={open:'ปิดตลาดในอีก',pre:'เปิดซื้อขายต่อเนื่องในอีก',closed:'เปิดซื้อขายในอีก'};
g('bt-status').setAttribute('data-state',st.state);
setText(g('bt-state'),lbl[st.state]);
setText(g('bt-cdlabel'),cl[st.state]);
setText(g('bt-cd'),cd(st.target-now));
if(st.state==='open'){tx='ปิดตลาด '+localStr(st.target,tz)+' ตามเวลาของคุณ';}
else{tx='เปิดซื้อขาย '+localStr(st.ss.open,tz)+' ตามเวลาของคุณ (ช่วงก่อนเปิดเริ่ม '+hhmm(st.ss.pre,tz)+' น.)';}
setText(g('bt-sub'),tx);
setText(g('bt-mxclock'),mxHms(now));
setText(g('bt-myclock'),hhmmss(now,tz));
setText(g('bt-myname'),'เวลาของคุณ ('+tz+', '+utcLabel(tz,now)+')');
for(i=0;TL.now.length>i;i++){
el=TL.now[i];p=(now-TL.t0)/TL.w*100;
if(p>=0&&100>=p){el.style.display='block';el.style.left=p+'%';}else{el.style.display='none';}
}
nh=nextHoliday(now);
if(nh){
tx=nh.days===0?'วันนี้เป็นวันหยุดตลาด: '+nh.h.name:'วันหยุดตลาดถัดไป: '+nh.h.name+' ('+dlabel(nh.h.y,nh.h.m,nh.h.d)+') อีก '+nh.days+' วัน';
}else{tx='ไม่พบข้อมูลวันหยุดถัดไป';}
setText(g('bt-hol'),tx);
if(g('bt-rem').checked&&st.state!=='open'){
var left=st.ss.open-now;
if(left>0&&15*MIN>=left&&!notified[st.ss.open]){
notified[st.ss.open]=1;
try{if(window.Notification&&Notification.permission==='granted'){new Notification('BMV เปิดซื้อขายในอีก 15 นาที');}
}catch(e1){}
}
}
}
function icsText(y){
var L=['BEGIN:VCALENDAR','VERSION:2.0','PRODID:-//BMV hours//TH','CALSCALE:GREGORIAN'],hs=holidays(y),i,h,a,b,nx,stamp=new Date().toISOString().replace(/[-:]/g,'').split('.')[0]+'Z';
for(i=0;hs.length>i;i++){
h=hs[i];a=y+p2(h.m)+p2(h.d);
nx=new Date(Date.UTC(y,h.m-1,h.d+1));
b=nx.getUTCFullYear()+p2(nx.getUTCMonth()+1)+p2(nx.getUTCDate());
L.push('BEGIN:VEVENT','UID:bmv-'+a+'@holiday','DTSTAMP:'+stamp,'DTSTART;VALUE=DATE:'+a,'DTEND;VALUE=DATE:'+b,'SUMMARY:BMV ปิดทำการ - '+h.name,'END:VEVENT');
}
L.push('END:VCALENDAR');
return L.join('\r\n');
}
function msg(t){setText(g('bt-msg'),t);}
function copyTxt(t,cb){
try{
if(navigator.clipboard&&navigator.clipboard.writeText){navigator.clipboard.writeText(t).then(function(){cb(true);},function(){cb(false);});return;}
}catch(e2){}
try{
var ta=mk('textarea');ta.value=t;ta.setAttribute('readonly','');ta.style.position='fixed';ta.style.opacity='0';
document.body.appendChild(ta);ta.select();
var ok=document.execCommand('copy');
document.body.removeChild(ta);cb(ok);
}catch(e3){cb(false);}
}
function summary(){
var y=S.y,m=S.m,d=S.d,tz=S.tz,ss=sessionFor(y,m,d),why=closedReason(y,m,d);
if(why){return 'BMV '+dlabel(y,m,d)+': ปิดทำการ ('+why+')';}
return 'BMV '+dlabel(y,m,d)+' (เวลา '+tz+'): ก่อนเปิด '+spanTxt(ss.pre,ss.open,tz,y,m,d)+' | ซื้อขายต่อเนื่อง '+spanTxt(ss.open,ss.close,tz,y,m,d)+' | เวลาเม็กซิโก '+mxHm(ss.open)+'–'+mxHm(ss.close);
}
fillZones();
g('bt-date').value=dateKey(S.y,S.m,S.d);
g('bt-cmp').value=S.cmp;
g('bt-year').value=String(S.y===2027?2027:2026);
g('bt-tz').addEventListener('change',function(){
if(okTz(this.value)){S.tz=this.value;lsSet('bmv_tz',S.tz);render();}
});
g('bt-date').addEventListener('change',function(){
var v=this.value.split('-'),y,m,d;
if(v.length===3){
y=parseInt(v[0],10);m=parseInt(v[1],10);d=parseInt(v[2],10);
if(y>=2000&&2100>=y&&m>=1&&d>=1){S.y=y;S.m=m;S.d=d;render();}
}
});
g('bt-today').addEventListener('click',function(){
var q=mxParts(Date.now());S.y=q.y;S.m=q.m;S.d=q.d;g('bt-date').value=dateKey(S.y,S.m,S.d);render();
});
g('bt-cmp').addEventListener('change',function(){S.cmp=this.value;lsSet('bmv_cmp',S.cmp);drawTL();tick();});
g('bt-ics').addEventListener('click',function(){
try{
var y=parseInt(g('bt-year').value,10),blob=new Blob([icsText(y)],{type:'text/calendar;charset=utf-8'}),u=URL.createObjectURL(blob),a=mk('a');
a.href=u;a.download='bmv-holidays-'+y+'.ics';
document.body.appendChild(a);a.click();document.body.removeChild(a);
setTimeout(function(){URL.revokeObjectURL(u);},2000);
msg('ดาวน์โหลดวันหยุดปี '+y+' แล้ว นำไฟล์ไปนำเข้าใน Google Calendar หรือ Apple Calendar ได้');
}catch(e4){msg('ดาวน์โหลดไม่สำเร็จในเบราว์เซอร์นี้');}
});
g('bt-copy').addEventListener('click',function(){
copyTxt(summary(),function(ok){msg(ok?'คัดลอกสรุปเวลาแล้ว':'คัดลอกไม่สำเร็จ ลองเลือกข้อความด้วยตนเอง');});
});
g('bt-rem').addEventListener('change',function(){
var cb=this;
if(!cb.checked){msg('ปิดการแจ้งเตือนแล้ว');return;}
try{
if(!window.Notification){cb.checked=false;msg('เบราว์เซอร์นี้ไม่รองรับการแจ้งเตือน');return;}
if(Notification.permission==='granted'){msg('เปิดการแจ้งเตือนแล้ว ต้องเปิดแท็บนี้ค้างไว้');return;}
if(Notification.permission==='denied'){cb.checked=false;msg('การแจ้งเตือนถูกบล็อก โปรดอนุญาตในการตั้งค่าเบราว์เซอร์');return;}
Notification.requestPermission().then(function(p){
if(p==='granted'){msg('เปิดการแจ้งเตือนแล้ว ต้องเปิดแท็บนี้ค้างไว้');}
else{cb.checked=false;msg('ไม่ได้รับอนุญาตให้แจ้งเตือน');}
});
}catch(e5){cb.checked=false;msg('เปิดการแจ้งเตือนไม่สำเร็จ');}
});
render();
setInterval(tick,1000);
})();
</script>
</div>

## วิธีใช้งานเครื่องมือ

1. **เลือกเขตเวลา** ในช่อง "เขตเวลาของคุณ" ระบบเลือกให้ตามอุปกรณ์ของคุณอยู่แล้ว และจำค่าที่เลือกไว้ในเบราว์เซอร์
2. **อ่านการ์ดสถานะ** สีเขียวคือเปิดซื้อขาย สีเหลืองคือช่วงก่อนเปิดตลาด สีแดงคือปิดทำการ ตัวเลขใหญ่คือเวลาที่เหลือก่อนเปิดหรือปิด
3. **เลือกวันที่** ในช่อง "วันที่" เพื่อดูตารางของวันอื่น วันที่ในช่องนี้นับตามปฏิทินเม็กซิโก กดปุ่ม "วันนี้" เพื่อกลับมาที่วันปัจจุบัน
4. **ดูตารางเวลา** คอลัมน์ซ้ายเป็นเวลาเม็กซิโกซิตี้ คอลัมน์ขวาเป็นเวลาของคุณ ข้อความ "(+1 วัน)" แปลว่าเวลานั้นตรงกับวันถัดไปในเขตเวลาของคุณ
5. **ใช้ไทม์ไลน์ 24 ชั่วโมง** แถบเหลืองคือช่วงก่อนเปิด แถบเขียวคือช่วงซื้อขายต่อเนื่อง แถบน้ำเงินคือตลาดที่คุณเลือกเปรียบเทียบ เส้นตั้งคือเวลาปัจจุบัน ข้อความใต้ไทม์ไลน์สรุปช่วงที่สองตลาดเปิดพร้อมกัน
6. **ตรวจวันหยุด** ดูวันหยุดตลาดถัดไป เลือกปีแล้วกด "ดาวน์โหลดวันหยุด (.ics)" เพื่อนำเข้าปฏิทินของคุณ
7. **ตั้งการแจ้งเตือน** ติ๊ก "เตือนก่อนเปิดตลาด 15 นาที" แล้วกดอนุญาตการแจ้งเตือน ต้องเปิดแท็บนี้ค้างไว้จึงจะเตือน
8. **คัดลอกสรุปเวลา** กดปุ่ม "คัดลอกสรุปเวลา" เพื่อนำข้อความไปส่งต่อในแชตหรือโน้ต

## เวลาเปิดปิด BMV โดยสรุป

BMV ใช้เวลาเม็กซิโกซิตี้ (UTC-6 ตลอดปี) เปิดทำการวันจันทร์ถึงศุกร์ และเลื่อนตารางเวลาขึ้นหนึ่งชั่วโมงในช่วงที่สหรัฐฯ ใช้เวลาออมแสง เพื่อให้เปิดพร้อม NYSE และ Nasdaq

| ตารางเวลา | ช่วง | เวลาเม็กซิโก | เวลาไทย / WIB (UTC+7) |
| --- | --- | --- | --- |
| มาตรฐาน (ประมาณ พ.ย.–มี.ค.) | ก่อนเปิดตลาด | 08:00–08:30 | 21:00–21:30 |
| มาตรฐาน (ประมาณ พ.ย.–มี.ค.) | ซื้อขายต่อเนื่อง | 08:30–15:00 | 21:30–04:00 (+1 วัน) |
| ฤดูร้อน (ประมาณ มี.ค.–ต.ค.) | ก่อนเปิดตลาด | 07:00–07:30 | 20:00–20:30 |
| ฤดูร้อน (ประมาณ มี.ค.–ต.ค.) | ซื้อขายต่อเนื่อง | 07:30–14:00 | 20:30–03:00 (+1 วัน) |

ตารางฤดูร้อนเริ่มวันจันทร์หลังสหรัฐฯ เริ่มใช้เวลาออมแสง และกลับเป็นตารางมาตรฐานวันจันทร์หลังสหรัฐฯ เลิกใช้ ในปี 2026 คือ 9 มี.ค. ถึง 30 ต.ค. สำหรับ WITA ให้บวกเพิ่ม 1 ชั่วโมง และ WIT บวกเพิ่ม 2 ชั่วโมง ตลาดตราสารหนี้มีเวลาของตัวเองและปิดเร็วกว่าตลาดหุ้น

## วันหยุดตลาดหุ้นเม็กซิโก 2026–2027

BMV ปิดทำการวันเสาร์ อาทิตย์ และวันที่ CNBV กำหนดเป็นวันหยุดของสถาบันการเงิน

| วันหยุด | 2026 | 2027 |
| --- | --- | --- |
| วันขึ้นปีใหม่ | พฤ. 1 ม.ค. | ศ. 1 ม.ค. |
| วันรัฐธรรมนูญ | จ. 2 ก.พ. | จ. 1 ก.พ. |
| วันเบนิโต ฆัวเรซ | จ. 16 มี.ค. | จ. 15 มี.ค. |
| วันพฤหัสบดีศักดิ์สิทธิ์ | พฤ. 2 เม.ย. | พฤ. 25 มี.ค. |
| วันศุกร์ประเสริฐ | ศ. 3 เม.ย. | ศ. 26 มี.ค. |
| วันแรงงาน | ศ. 1 พ.ค. | ส. 1 พ.ค. (สุดสัปดาห์) |
| วันประกาศอิสรภาพ | พ. 16 ก.ย. | พฤ. 16 ก.ย. |
| วันแห่งความตาย | จ. 2 พ.ย. | อ. 2 พ.ย. |
| วันปฏิวัติเม็กซิโก | จ. 16 พ.ย. | จ. 15 พ.ย. |
| วันพระแม่กัวดาลูเป | ส. 12 ธ.ค. (สุดสัปดาห์) | อา. 12 ธ.ค. (สุดสัปดาห์) |
| วันคริสต์มาส | ศ. 25 ธ.ค. | ส. 25 ธ.ค. (สุดสัปดาห์) |

## คำศัพท์ที่ควรรู้

| คำศัพท์ | ความหมายสั้น ๆ |
| --- | --- |
| BMV (Bolsa Mexicana de Valores) | ตลาดหลักทรัพย์เม็กซิโก ศูนย์กลางซื้อขายหุ้นและตราสารของประเทศ |
| BIVA | ตลาดหลักทรัพย์อีกแห่งของเม็กซิโก เวลาทำการใกล้เคียง BMV แต่ไม่เหมือนกันทุกประการ |
| S&P/BMV IPC | ดัชนีหลักของหุ้นขนาดใหญ่ใน BMV |
| CNBV | หน่วยงานกำกับดูแลธนาคารและตลาดทุนของเม็กซิโก เป็นผู้ประกาศวันหยุดของสถาบันการเงิน |
| ช่วงก่อนเปิดตลาด (Pre-open auction) | ช่วงรับ แก้ไข และยกเลิกคำสั่งก่อนเปิดตลาดเพื่อหาราคาเปิด ยังไม่ใช่การซื้อขายต่อเนื่อง |
| ช่วงซื้อขายต่อเนื่อง (Continuous trading) | ช่วงที่คำสั่งซื้อและขายจับคู่กันได้ทันทีเมื่อราคาตรงกัน คือช่วง "เปิดทำการ" ในเครื่องมือนี้ |
| เขตเวลา (Time zone) | พื้นที่ที่ใช้เวลาเดียวกัน เช่น เม็กซิโกซิตี้ กรุงเทพฯ นิวยอร์ก |
| UTC offset | ส่วนต่างเวลาจากเวลามาตรฐานสากล UTC เช่น UTC+7 คือเร็วกว่า UTC 7 ชั่วโมง |
| เวลาออมแสง (DST) | การเลื่อนนาฬิกาไปข้างหน้า 1 ชั่วโมงในฤดูร้อน สหรัฐฯ ใช้ เม็กซิโกยกเลิกไปในปี 2022 ยกเว้นเมืองชายแดนบางแห่ง |
| ตารางเวลาฤดูร้อนของ BMV | การเลื่อนเวลาซื้อขายของ BMV ขึ้นหนึ่งชั่วโมง (07:30–14:00) ในช่วงที่สหรัฐฯ ใช้ DST เพื่อเปิดพร้อม Wall Street |
| ช่วงเวลาซ้อนทับ (Overlap) | ช่วงที่สองตลาดเปิดซื้อขายพร้อมกัน ใช้ดูช่วงที่สภาพคล่องและความเคลื่อนไหวข้ามตลาดสูง |
| วันหยุดตลาด | วันธรรมดาที่ตลาดปิดตามประกาศ เช่น วันขึ้นปีใหม่ ต่างจากวันหยุดสุดสัปดาห์ |
| ปิดก่อนเวลา (Early close) | วันที่ตลาดปิดเร็วกว่าปกติ มักเกิดช่วงเทศกาลหรือตามประกาศของตลาด |
| SIC | ระบบที่ให้ซื้อขายหุ้นและ ETF ต่างประเทศ เช่นหุ้นสหรัฐฯ ผ่านตลาดเม็กซิโก |
| ไฟล์ .ics | ไฟล์ปฏิทินมาตรฐานที่นำเข้า Google Calendar, Apple Calendar และ Outlook ได้ |

## คำถามที่พบบ่อย

**ตลาดหลักทรัพย์เม็กซิโกเปิดกี่โมงตามเวลาไทย?**
ช่วงตารางมาตรฐานเปิดซื้อขาย 21:30 ถึง 04:00 น. ของวันถัดไป ช่วงตารางฤดูร้อนเปิด 20:30 ถึง 03:00 น. ของวันถัดไป ใช้เครื่องมือด้านบนเพื่อดูตัวเลขที่ตรงกับวันที่คุณเลือก

**ทำไมเวลาเปิดปิดของ BMV เปลี่ยน ทั้งที่เม็กซิโกเลิกใช้เวลาออมแสงแล้ว?**
เม็กซิโกยกเลิกเวลาออมแสงในปี 2022 แต่ BMV ยังเลื่อนเวลาซื้อขายขึ้นหนึ่งชั่วโมงในช่วงที่สหรัฐฯ ใช้ DST เพื่อให้เปิดตรงกับ NYSE และ Nasdaq

**BMV หยุดวันไหนบ้าง?**
BMV ปิดวันเสาร์ อาทิตย์ และวันหยุดตามปฏิทิน CNBV เช่น วันขึ้นปีใหม่ วันแรงงาน วันที่ 16 กันยายน และวันคริสต์มาส ดูรายการเต็มในตารางวันหยุดด้านบน

**ช่วงก่อนเปิดตลาดซื้อขายได้ไหม?**
ช่วงนี้เป็นการประมูลเพื่อหาราคาเปิด คุณลงคำสั่งหรือแก้ไขคำสั่งได้ แต่การจับคู่เกิดขึ้นตอนเปิดตลาด ทั้งนี้โบรกเกอร์แต่ละรายอาจรับคำสั่งเฉพาะช่วงซื้อขายปกติ

**เครื่องมือนี้รวมวันที่ตลาดปิดกะทันหันหรือไม่?**
ไม่รวม การปิดฉุกเฉินและการประกาศเวลาพิเศษที่ออกมาภายหลังต้องตรวจสอบกับ BMV หรือโบรกเกอร์โดยตรง

<script type="application/ld+json">
{"@context":"https://schema.org","@type":"FAQPage","mainEntity":[
{"@type":"Question","name":"ตลาดหลักทรัพย์เม็กซิโกเปิดกี่โมงตามเวลาไทย?","acceptedAnswer":{"@type":"Answer","text":"ช่วงตารางมาตรฐานเปิดซื้อขาย 21:30 ถึง 04:00 น. ของวันถัดไป ช่วงตารางฤดูร้อนเปิด 20:30 ถึง 03:00 น. ของวันถัดไป"}
},
{"@type":"Question","name":"ทำไมเวลาเปิดปิดของ BMV เปลี่ยน ทั้งที่เม็กซิโกเลิกใช้เวลาออมแสงแล้ว?","acceptedAnswer":{"@type":"Answer","text":"เม็กซิโกยกเลิกเวลาออมแสงในปี 2022 แต่ BMV ยังเลื่อนเวลาซื้อขายขึ้นหนึ่งชั่วโมงในช่วงที่สหรัฐฯ ใช้ DST เพื่อให้เปิดตรงกับ NYSE และ Nasdaq"}
},
{"@type":"Question","name":"BMV หยุดวันไหนบ้าง?","acceptedAnswer":{"@type":"Answer","text":"BMV ปิดวันเสาร์ อาทิตย์ และวันหยุดตามปฏิทิน CNBV เช่น วันขึ้นปีใหม่ วันแรงงาน วันที่ 16 กันยายน และวันคริสต์มาส"}
},
{"@type":"Question","name":"ช่วงก่อนเปิดตลาดซื้อขายได้ไหม?","acceptedAnswer":{"@type":"Answer","text":"ช่วงนี้เป็นการประมูลเพื่อหาราคาเปิด ลงหรือแก้ไขคำสั่งได้ แต่การจับคู่เกิดขึ้นตอนเปิดตลาด และโบรกเกอร์บางรายรับคำสั่งเฉพาะช่วงซื้อขายปกติ"}
},
{"@type":"Question","name":"เครื่องมือนี้รวมวันที่ตลาดปิดกะทันหันหรือไม่?","acceptedAnswer":{"@type":"Answer","text":"ไม่รวม การปิดฉุกเฉินและการประกาศเวลาพิเศษต้องตรวจสอบกับ BMV หรือโบรกเกอร์โดยตรง"}
}
]}
</script>

## แหล่งข้อมูลและข้อจำกัด

ข้อมูลเวลาและวันหยุดอ้างอิงจากประกาศและปฏิทินของ [BMV](https://www.bmv.com.mx/es/Grupo_BMV/Calendario_de_dias_festivos) และปฏิทินวันหยุดสถาบันการเงินของ CNBV อัปเดตล่าสุด 17 ธันวาคม 2026 วันหยุดปี 2028 เป็นต้นไปคำนวณตามกฎเดิมและอาจเปลี่ยนแปลง เครื่องมือนี้ไม่รวมวันปิดฉุกเฉินหรือเวลาพิเศษช่วงสิ้นปี จึงควรตรวจสอบกับ BMV หรือโบรกเกอร์ก่อนส่งคำสั่ง ข้อมูลนี้ใช้เพื่ออ้างอิงเท่านั้น ไม่ใช่คำแนะนำการลงทุน