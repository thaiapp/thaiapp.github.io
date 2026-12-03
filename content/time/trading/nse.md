---
title: เวลาเปิดปิดตลาดหุ้นอินเดีย ออนไลน์ ฟรี
h1: เวลาเปิดปิดตลาดหุ้นอินเดีย
description: ดูเวลาเปิดปิดตลาดหุ้นอินเดีย NSE และ BSE ตามเขตเวลาของคุณ พร้อมสถานะเปิดทำการ นับถอยหลัง วันหยุด Muhurat และเทียบเวลากับตลาดอื่น ใช้ฟรี ไม่ต้องติดตั้ง
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-03T09:00:00+07:00'
weight: 194
tool: true
topic: time
appCategory: UtilitiesApplication
keywords:
- เวลาเปิดปิดตลาดหุ้นอินเดีย
- เวลาเปิดปิดตลาดหุ้นอินเดีย ออนไลน์
- เวลาและนาฬิกา
---
<div class="nt" id="ntRoot">
<style>
.nt{--nt-b:rgba(128,128,128,.3);--nt-s:rgba(128,128,128,.08);--nt-g:#1a8f4c;--nt-r:#c43c3c;--nt-a:#b7791f;--nt-p:#2f6fed;margin:1rem 0 2rem;line-height:1.55}
.nt *{box-sizing:border-box}
.nt-card{border:1px solid var(--nt-b);border-radius:10px;padding:1rem;margin:0 0 1rem;background:var(--nt-s)}
.nt-ctl{display:grid;grid-template-columns:1fr 1fr;gap:.75rem;margin-bottom:1rem}
.nt-ctl label{display:block;font-size:.85rem;opacity:.85}
.nt select{display:block;width:100%;margin-top:.25rem;padding:.55rem .6rem;border:1px solid var(--nt-b);border-radius:6px;background:Canvas;color:CanvasText;font:inherit}
.nt-head{border-left:6px solid var(--nt-r);padding:.25rem 0 .25rem .9rem;margin-bottom:.9rem}
.nt-head.nt-open{border-color:var(--nt-g)}
.nt-head.nt-pre{border-color:var(--nt-a)}
.nt-head.nt-closed{border-color:var(--nt-r)}
.nt-badge{display:inline-block;padding:.1rem .6rem;border-radius:999px;color:#fff;font-size:.85rem;background:var(--nt-r)}
.nt-open .nt-badge{background:var(--nt-g)}
.nt-pre .nt-badge{background:var(--nt-a)}
.nt-title{font-size:1.35rem;font-weight:700;margin:.35rem 0 .15rem}
.nt-reason{margin:0;opacity:.85}
.nt-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:.75rem;margin-bottom:.9rem}
.nt-box{border:1px solid var(--nt-b);border-radius:8px;padding:.6rem .75rem}
.nt-box small{display:block;opacity:.75}
.nt-num{font-size:1.5rem;font-weight:700;font-variant-numeric:tabular-nums}
.nt-sub{font-size:.85rem;opacity:.8}
.nt-next{margin:0 0 .5rem}
.nt-bar{position:relative;height:30px;border:1px solid var(--nt-b);border-radius:6px;overflow:hidden;background:rgba(128,128,128,.12)}
.nt-seg{position:absolute;top:0;bottom:0;background:var(--nt-g);opacity:.85}
.nt-seg.nt-p{background:var(--nt-a)}
.nt-now{position:absolute;top:-2px;bottom:-2px;width:2px;background:var(--nt-p)}
.nt-ticks{position:relative;height:1.2rem;font-size:.75rem;opacity:.75}
.nt-ticks span{position:absolute;transform:translateX(-50%)}
.nt-ticks span:first-child{transform:none}
.nt-ticks span:last-child{transform:translateX(-100%)}
.nt-legend{font-size:.8rem;opacity:.85;margin:.25rem 0 0}
.nt h3{font-size:1.1rem;margin:0 0 .6rem}
.nt-scroll{overflow-x:auto}
.nt table{width:100%;border-collapse:collapse;font-size:.92rem}
.nt th,.nt td{border-bottom:1px solid var(--nt-b);padding:.45rem .5rem;text-align:left;vertical-align:top}
.nt-warn{border:1px solid var(--nt-a);border-radius:8px;padding:.6rem .8rem;margin:0 0 1rem;display:none}
.nt-row{display:flex;flex-wrap:wrap;gap:.6rem;align-items:center}
.nt button{font:inherit;padding:.5rem .9rem;border:1px solid var(--nt-b);border-radius:6px;background:Canvas;color:CanvasText;cursor:pointer}
.nt button:hover{border-color:var(--nt-p)}
.nt select:focus-visible,.nt button:focus-visible,.nt input:focus-visible{outline:2px solid var(--nt-p);outline-offset:2px}
.nt ul.nt-list{margin:.4rem 0 0;padding-left:1.2rem}
.nt-note{font-size:.82rem;opacity:.8;margin:.5rem 0 0}
@media (max-width:640px){.nt-ctl,.nt-grid{grid-template-columns:1fr}}
</style>
<div class="nt-warn" id="ntWarn" role="status"></div>
<div class="nt-card">
<div class="nt-ctl">
<label for="ntMarket">ตลาด<select id="ntMarket"><option value="eq">NSE / BSE (หุ้นและอนุพันธ์)</option><option value="cm">MCX (สินค้าโภคภัณฑ์)</option></select></label>
<label for="ntTz">เขตเวลาของคุณ<select id="ntTz"></select></label>
</div>
<div class="nt-head nt-closed" id="ntHead" aria-live="polite">
<span class="nt-badge" id="ntBadge">-</span>
<div class="nt-title" id="ntTitle">กำลังโหลด</div>
<p class="nt-reason" id="ntReason"></p>
</div>
<div class="nt-grid">
<div class="nt-box"><small id="ntCountLabel">เปิดใน</small><div class="nt-num" id="ntCount">--:--:--</div></div>
<div class="nt-box"><small>เวลาอินเดีย (IST, UTC+5:30)</small><div class="nt-num" id="ntIst">--:--:--</div><div class="nt-sub" id="ntIstDate"></div></div>
<div class="nt-box"><small id="ntLocalLabel">เวลาของคุณ</small><div class="nt-num" id="ntLocal">--:--:--</div><div class="nt-sub" id="ntLocalDate"></div></div>
</div>
<p class="nt-next" id="ntNext"></p>
<div class="nt-bar" id="ntBar" role="img" aria-label="แถบเวลา 24 ชั่วโมง แสดงช่วงเวลาซื้อขายตามเขตเวลาของคุณ"></div>
<div class="nt-ticks" id="ntTicks"></div>
<p class="nt-legend">แถบเขียว = ซื้อขายปกติ, แถบเหลือง = ก่อนเปิดตลาด, เส้นน้ำเงิน = ตอนนี้ (ตามเขตเวลาของคุณ)</p>
</div>
<div class="nt-card">
<h3>ตารางช่วงเวลาซื้อขาย</h3>
<div class="nt-scroll"><table><thead><tr><th>ช่วงเวลา</th><th>เวลาอินเดีย (IST)</th><th id="ntColLocal">เวลาของคุณ</th><th>รายละเอียด</th></tr></thead><tbody id="ntSessBody"></tbody></table></div>
<p class="nt-note">ตารางแสดงเวลาซื้อขายตามปกติของวันนี้ (ไม่หักวันหยุด) วันเสาร์-อาทิตย์และวันหยุดตลาดจะปิดทำการ</p>
</div>
<div class="nt-card">
<h3>เวลาที่ซ้อนทับกับตลาดอื่น</h3>
<label for="ntEx">เลือกตลาดที่ต้องการเทียบ<select id="ntEx"></select></label>
<p class="nt-note" id="ntExHours"></p>
<ul class="nt-list" id="ntOverlap"></ul>
<p class="nt-note">คำนวณจากเวลาซื้อขายปกติ ไม่รวมวันหยุดและช่วงพักพิเศษ (IDX วันศุกร์มีเวลาต่างจากวันอื่นเล็กน้อย)</p>
</div>
<div class="nt-card">
<h3>วันหยุดตลาดหุ้นอินเดีย</h3>
<label><input type="checkbox" id="ntUp" checked> แสดงเฉพาะวันที่ยังมาไม่ถึง</label>
<div class="nt-scroll"><table><thead><tr><th>วันที่</th><th>วันหยุด</th><th>หุ้น NSE/BSE</th><th>MCX</th><th>อีก</th></tr></thead><tbody id="ntHolBody"></tbody></table></div>
<p class="nt-note">รายชื่อวันหยุดอ้างอิงประกาศของ NSE สำหรับปี 2026 ส่วนปฏิทินปี 2027 จะเพิ่มเมื่อ NSE ประกาศ (ปกติช่วงปลายเดือนธันวาคม) เวลา Muhurat ประกาศราวเดือนตุลาคมของทุกปี</p>
</div>
<div class="nt-card">
<h3>เครื่องมือเสริม</h3>
<div class="nt-row">
<button type="button" id="ntIcs">ดาวน์โหลดปฏิทิน (.ics)</button>
<label><input type="checkbox" id="ntNotify"> แจ้งเตือนก่อนเปิด/ปิด 15 นาที</label>
</div>
<p class="nt-note" id="ntToolNote">ไฟล์ปฏิทินเป็นกิจกรรมซ้ำวันจันทร์-ศุกร์ตามเวลามาตรฐานอินเดีย ไม่รวมวันหยุดตลาด การแจ้งเตือนทำงานเมื่อเปิดหน้านี้ค้างไว้เท่านั้น</p>
</div>
<script>
(function(){
'use strict';
var DAYS=['อาทิตย์','จันทร์','อังคาร','พุธ','พฤหัสบดี','ศุกร์','เสาร์'];
var MON=['ม.ค.','ก.พ.','มี.ค.','เม.ย.','พ.ค.','มิ.ย.','ก.ค.','ส.ค.','ก.ย.','ต.ค.','พ.ย.','ธ.ค.'];
var COVERED={2026:true};
var HOL={'2026-01-15':'เลือกตั้งเทศบาลรัฐมหาราษฏระ (Municipal Elections)','2026-01-26':'วันสาธารณรัฐ (Republic Day)','2026-03-03':'โฮลี (Holi)','2026-03-26':'พระราม นวมี (Shri Ram Navami)','2026-03-31':'มหาวีระ ชยันตี (Shri Mahavir Jayanti)','2026-04-03':'ศุกร์ประเสริฐ (Good Friday)','2026-04-14':'วันอัมเบดการ์ (Ambedkar Jayanti)','2026-05-01':'วันมหาราษฏระ (Maharashtra Day)','2026-05-28':'บากรีด อีด (Bakri Id)','2026-06-26':'มูฮัรรอม (Muharram)','2026-09-14':'คเณศ จตุรถี (Ganesh Chaturthi)','2026-10-02':'วันคานธี (Gandhi Jayanti)','2026-10-20':'ดุสเซห์รา (Dussehra)','2026-11-10':'ดีวาลี บาลิประติปทา (Diwali-Balipratipada)','2026-11-24':'ปรากาศ กุรปุรับ (Guru Nanak Dev)','2026-12-25':'คริสต์มาส (Christmas)'};
var CFULL={'2026-01-26':1,'2026-04-03':1,'2026-10-02':1,'2026-12-25':1};
var MUH={'2026-11-08':'ดีวาลี ลักษมีบูชา (Muhurat Trading)'};
var MKT={eq:'ตลาดหุ้นอินเดีย (NSE/BSE)',cm:'ตลาดสินค้า MCX'};
var EX={set:{n:'SET (ไทย)',tz:'Asia/Bangkok',s:[[600,750],[870,990]]},idx:{n:'IDX (อินโดนีเซีย)',tz:'Asia/Jakarta',s:[[540,720],[810,950]]},sgx:{n:'SGX (สิงคโปร์)',tz:'Asia/Singapore',s:[[540,1020]]},hkex:{n:'HKEX (ฮ่องกง)',tz:'Asia/Hong_Kong',s:[[570,720],[780,960]]},lse:{n:'LSE (ลอนดอน)',tz:'Europe/London',s:[[480,990]]},nyse:{n:'NYSE / Nasdaq (สหรัฐ)',tz:'America/New_York',s:[[570,960]]}};
var TZS=[['Asia/Bangkok','ไทย (กรุงเทพฯ)'],['Asia/Jakarta','อินโดนีเซีย WIB (จาการ์ตา)'],['Asia/Makassar','อินโดนีเซีย WITA (มากัสซาร์)'],['Asia/Jayapura','อินโดนีเซีย WIT (จายาปุระ)'],['Asia/Ho_Chi_Minh','เวียดนาม'],['Asia/Singapore','สิงคโปร์'],['Asia/Kuala_Lumpur','มาเลเซีย'],['Asia/Manila','ฟิลิปปินส์'],['Asia/Hong_Kong','ฮ่องกง'],['Asia/Shanghai','จีน'],['Asia/Tokyo','ญี่ปุ่น'],['Asia/Seoul','เกาหลีใต้'],['Asia/Kolkata','อินเดีย (IST)'],['Asia/Dubai','ดูไบ'],['Europe/London','ลอนดอน'],['Europe/Berlin','ยุโรปกลาง (เบอร์ลิน)'],['America/New_York','นิวยอร์ก'],['America/Los_Angeles','ลอสแอนเจลิส'],['Australia/Sydney','ซิดนีย์'],['UTC','UTC']];
var S={mk:'eq',tz:'Asia/Bangkok',ex:'set',up:true,notify:false};
var lastMin=-1,lastNote='';
function $(id){return document.getElementById(id);}
function pad(n){return n>9?String(n):'0'+n;}
function el(t,x,c){var e=document.createElement(t);if(c){e.className=c;}if(x!==undefined&&x!==null){e.textContent=x;}return e;}
function clr(n){while(n.firstChild){n.removeChild(n.firstChild);}}
function sget(k){try{return window.localStorage.getItem(k);}catch(e){return null;}}
function sset(k,v){try{window.localStorage.setItem(k,v);}catch(e){}}
function okTz(tz){try{new Intl.DateTimeFormat('en-GB',{timeZone:tz});return true;}catch(e){return false;}}
function partsOf(ms,tz){var f=new Intl.DateTimeFormat('en-US',{timeZone:tz,hourCycle:'h23',year:'numeric',month:'2-digit',day:'2-digit',hour:'2-digit',minute:'2-digit',second:'2-digit'}).formatToParts(new Date(ms));var o={};f.forEach(function(x){o[x.type]=x.value;});return {y:+o.year,m:+o.month,d:+o.day,h:(+o.hour)%24,n:+o.minute,s:+o.second};}
function tzOffset(tz,ms){var p=partsOf(ms,tz);var u=Date.UTC(p.y,p.m-1,p.d,p.h,p.n,p.s);return (u-Math.floor(ms/1000)*1000)/60000;}
function zonedToUtc(y,m,d,min,tz){var g=Date.UTC(y,m-1,d,0,0,0)+min*60000;var o=tzOffset(tz,g);var r=g-o*60000;var o2=tzOffset(tz,r);if(o2!==o){r=g-o2*60000;}return r;}
function istParts(ms){var d=new Date(ms+19800000);return {y:d.getUTCFullYear(),m:d.getUTCMonth()+1,d:d.getUTCDate(),dow:d.getUTCDay()};}
function istMs(y,m,d,min){return Date.UTC(y,m-1,d)+min*60000-19800000;}
function key(y,m,d){return y+'-'+pad(m)+'-'+pad(d);}
function usDst(ms){try{var s=new Intl.DateTimeFormat('en-US',{timeZone:'America/New_York',timeZoneName:'short'}).format(new Date(ms));return s.indexOf('EDT')>=0;}catch(e){return false;}}
function fmtTime(ms,tz,sec){var o={hour:'2-digit',minute:'2-digit',hourCycle:'h23',timeZone:tz};if(sec){o.second='2-digit';}return new Intl.DateTimeFormat('en-GB',o).format(new Date(ms));}
function dayTh(ms,tz){var p=partsOf(ms,tz);var w=new Date(Date.UTC(p.y,p.m-1,p.d)).getUTCDay();return 'วัน'+DAYS[w]+'ที่ '+p.d+' '+MON[p.m-1]+' '+p.y;}
function dayTag(ms,tz,ref){var a=partsOf(ms,tz);var diff=Math.round((Date.UTC(a.y,a.m-1,a.d)-Date.UTC(ref.y,ref.m-1,ref.d))/864e5);if(diff===0){return '';}return diff>0?' (+'+diff+' วัน)':' ('+diff+' วัน)';}
function gmt(tz,ms){var o=tzOffset(tz,ms);var s=o>=0?'+':'-';o=Math.abs(o);var h=Math.floor(o/60),m=o%60;return 'UTC'+s+h+(m?':'+pad(m):'');}
function fmtDur(ms){var t=Math.max(0,Math.floor(ms/1000));var d=Math.floor(t/86400);var h=Math.floor(t%86400/3600);var m=Math.floor(t%3600/60);var s=t%60;return (d>0?d+' วัน ':'')+pad(h)+':'+pad(m)+':'+pad(s);}
function fmtLen(ms){var m=Math.round(ms/60000);var h=Math.floor(m/60);var r=m%60;return ((h>0?h+' ชม.':'')+(r>0?' '+r+' นาที':'')).trim();}
function typicalSegs(mk,y,m,d){var out=[];if(mk==='eq'){out.push({k:'pre',l:'ก่อนเปิดตลาด (Pre-open)',s:istMs(y,m,d,540),e:istMs(y,m,d,555),n:'รับคำสั่ง 09:00-09:08, จับคู่ 09:08-09:12, พักก่อนเปิด 09:12-09:15 (IST)'});out.push({k:'reg',l:'ซื้อขายปกติ (Normal Market)',s:istMs(y,m,d,555),e:istMs(y,m,d,930),n:'ซื้อขายต่อเนื่อง ไม่มีพักเที่ยง'});}else{var endE=usDst(istMs(y,m,d,1020))?1435:1410;out.push({k:'m',l:'ภาคเช้า',s:istMs(y,m,d,540),e:istMs(y,m,d,1020),n:'09:00-17:00 IST'});out.push({k:'e',l:'ภาคเย็น',s:istMs(y,m,d,1020),e:istMs(y,m,d,endE),n:'สิ้นสุด 23:30 IST (23:55 เมื่อสหรัฐใช้เวลาออมแสง)'});}return out;}
function dayType(mk,y,m,d,dow){var k=key(y,m,d);if(dow===0||dow===6){return {t:'weekend'};}if(HOL[k]){if(mk==='cm'&&!CFULL[k]){return {t:'partial',name:HOL[k]};}return {t:'holiday',name:HOL[k]};}return {t:'trading'};}
function daySegs(mk,y,m,d,dow){var t=dayType(mk,y,m,d,dow).t;var segs=typicalSegs(mk,y,m,d);if(t==='weekend'||t==='holiday'){return [];}if(t==='partial'){return segs.filter(function(x){return x.k==='e';});}return segs;}
function upcoming(mk,now,n){var p=istParts(now),out=[],i=0;while(n>i){var dt=new Date(Date.UTC(p.y,p.m-1,p.d+i));var segs=daySegs(mk,dt.getUTCFullYear(),dt.getUTCMonth()+1,dt.getUTCDate(),dt.getUTCDay());segs.forEach(function(s){if(s.e>now){out.push(s);}});i++;}out.sort(function(a,b){return a.s-b.s;});return out;}
function getState(mk,now){var segs=upcoming(mk,now,15);var p=istParts(now);var dt=dayType(mk,p.y,p.m,p.d,p.dow);var r={st:'closed',target:0,next:null,reason:''};var f=segs[0];if(f&&now>=f.s){if(f.k==='pre'){r.st='pre';r.next=segs[1]||null;r.target=f.e;r.reason='กำลังรับและจับคู่คำสั่งก่อนเปิดตลาด ยังไม่เริ่มซื้อขายต่อเนื่อง';}else{var end=f.e,i=1;while(segs[i]&&segs[i].s===end){end=segs[i].e;i++;}r.st='open';r.target=end;r.reason='อยู่ในช่วงซื้อขายปกติ';}}else{var nm=null;segs.forEach(function(s){if(!nm&&s.k!=='pre'){nm=s;}});r.next=nm;r.target=nm?nm.s:0;if(dt.t==='weekend'){r.reason='วันนี้เป็นวันเสาร์-อาทิตย์ ตลาดหยุดทำการ';}else if(dt.t==='holiday'){r.reason='วันหยุดตลาด: '+dt.name;}else if(dt.t==='partial'){r.reason='ภาคเช้าหยุด ('+dt.name+') ภาคเย็นเปิด 17:00 IST';}else if(now>=istMs(p.y,p.m,p.d,540)){r.reason='หมดเวลาซื้อขายของวันนี้แล้ว';}else{r.reason='ยังไม่ถึงเวลาเปิดตลาดวันนี้';}if(MUH[key(p.y,p.m,p.d)]){r.reason+=' และวันนี้มี Muhurat Trading ตรวจเวลาจาก NSE';}}return r;}
function paint(now){var st=getState(S.mk,now);var p=istParts(now);$('ntHead').className='nt-head nt-'+st.st;$('ntBadge').textContent=st.st==='open'?'เปิดทำการ':(st.st==='pre'?'ก่อนเปิดตลาด':'ปิดอยู่');$('ntTitle').textContent=MKT[S.mk]+(st.st==='open'?' เปิดทำการอยู่ตอนนี้':(st.st==='pre'?' อยู่ในช่วงก่อนเปิดตลาด':' ปิดอยู่ตอนนี้'));$('ntReason').textContent=st.reason;$('ntCountLabel').textContent=st.st==='open'?'ปิดใน':'เปิดใน';$('ntCount').textContent=st.target?fmtDur(st.target-now):'-';$('ntIst').textContent=fmtTime(now,'Asia/Kolkata',true);$('ntIstDate').textContent=dayTh(now,'Asia/Kolkata');$('ntLocal').textContent=fmtTime(now,S.tz,true);$('ntLocalDate').textContent=dayTh(now,S.tz);$('ntLocalLabel').textContent='เวลาของคุณ ('+gmt(S.tz,now)+')';var nx='';if(st.st==='open'){nx='ปิดเวลา '+fmtTime(st.target,S.tz)+' ตามเวลาของคุณ'+dayTag(st.target,S.tz,p)+' ('+fmtTime(st.target,'Asia/Kolkata')+' IST)';}else if(st.next){nx='เปิดครั้งถัดไป: '+dayTh(st.next.s,S.tz)+' เวลา '+fmtTime(st.next.s,S.tz)+' ตามเวลาของคุณ ('+fmtTime(st.next.s,'Asia/Kolkata')+' IST)';}$('ntNext').textContent=nx;if(S.notify&&window.Notification&&Notification.permission==='granted'&&st.target){var left=st.target-now;if(left>0&&900000>=left){var id=(st.st==='open'?'c':'o')+st.target;if(lastNote!==id){lastNote=id;try{new Notification(st.st==='open'?'ตลาดจะปิดใน 15 นาที':'ตลาดจะเปิดใน 15 นาที',{body:MKT[S.mk]+' เวลา '+fmtTime(st.target,S.tz)+' ตามเวลาของคุณ'});}catch(e){}}}}}
function renderSessions(now){var p=istParts(now);var tb=$('ntSessBody');clr(tb);$('ntColLocal').textContent='เวลาของคุณ ('+S.tz+')';typicalSegs(S.mk,p.y,p.m,p.d).forEach(function(s){var tr=el('tr');tr.appendChild(el('td',s.l));tr.appendChild(el('td',fmtTime(s.s,'Asia/Kolkata')+' - '+fmtTime(s.e,'Asia/Kolkata')));tr.appendChild(el('td',fmtTime(s.s,S.tz)+dayTag(s.s,S.tz,p)+' - '+fmtTime(s.e,S.tz)+dayTag(s.e,S.tz,p)));tr.appendChild(el('td',s.n));tb.appendChild(tr);});}
function renderBar(now){var bar=$('ntBar');var tk=$('ntTicks');clr(bar);clr(tk);var lp=partsOf(now,S.tz);var start=zonedToUtc(lp.y,lp.m,lp.d,0,S.tz);var ip=istParts(now);var i=-1;while(2>i){var dt=new Date(Date.UTC(ip.y,ip.m-1,ip.d+i));var segs=daySegs(S.mk,dt.getUTCFullYear(),dt.getUTCMonth()+1,dt.getUTCDate(),dt.getUTCDay());segs.forEach(function(s){var l=Math.max(0,(s.s-start)/864e5*100);var r=Math.min(100,(s.e-start)/864e5*100);if(r>l){var d=el('div',null,'nt-seg'+(s.k==='pre'?' nt-p':''));d.style.left=l+'%';d.style.width=(r-l)+'%';d.title=s.l+' '+fmtTime(s.s,S.tz)+' - '+fmtTime(s.e,S.tz);bar.appendChild(d);}});i++;}var nl=(now-start)/864e5*100;var nd=el('div',null,'nt-now');nd.style.left=Math.min(100,Math.max(0,nl))+'%';bar.appendChild(nd);[0,3,6,9,12,15,18,21,24].forEach(function(h){var t=el('span',pad(h%24)+':00');t.style.left=(h/24*100)+'%';tk.appendChild(t);});}
function renderOverlap(now){var ex=EX[S.ex];var p=istParts(now);var ul=$('ntOverlap');clr(ul);var base=typicalSegs(S.mk,p.y,p.m,p.d).filter(function(x){return x.k!=='pre';});var lp=partsOf(now,ex.tz);var xs=[];var mine=[];[-1,0,1].forEach(function(i){var dt=new Date(Date.UTC(lp.y,lp.m-1,lp.d+i));ex.s.forEach(function(r){var s=zonedToUtc(dt.getUTCFullYear(),dt.getUTCMonth()+1,dt.getUTCDate(),r[0],ex.tz);var e=zonedToUtc(dt.getUTCFullYear(),dt.getUTCMonth()+1,dt.getUTCDate(),r[1],ex.tz);xs.push({s:s,e:e});if(i===0){mine.push({s:s,e:e});}});});$('ntExHours').textContent='เวลาซื้อขาย '+ex.n+' ตามเวลาของคุณ: '+mine.map(function(x){return fmtTime(x.s,S.tz)+' - '+fmtTime(x.e,S.tz)+dayTag(x.e,S.tz,p);}).join(', ');var res=[];base.forEach(function(b){xs.forEach(function(x){var s=Math.max(b.s,x.s),e=Math.min(b.e,x.e);if(e>s){res.push({s:s,e:e});}});});res.sort(function(a,b){return a.s-b.s;});var mg=[];res.forEach(function(r){var last=mg[mg.length-1];if(last&&last.e===r.s){last.e=r.e;}else{mg.push({s:r.s,e:r.e});}});if(mg.length===0){ul.appendChild(el('li','ไม่มีช่วงเวลาที่ซื้อขายพร้อมกันในวันนี้'));return;}mg.forEach(function(r){ul.appendChild(el('li',fmtTime(r.s,S.tz)+dayTag(r.s,S.tz,p)+' - '+fmtTime(r.e,S.tz)+dayTag(r.e,S.tz,p)+' ('+fmtLen(r.e-r.s)+')'));});}
function renderHol(now){var p=istParts(now);var today=key(p.y,p.m,p.d);var tb=$('ntHolBody');clr(tb);var keys=Object.keys(HOL).concat(Object.keys(MUH));keys.sort();var shown=0;keys.forEach(function(k){if(S.up&&today>k){return;}var a=k.split('-');var y=+a[0],m=+a[1],d=+a[2];var w=new Date(Date.UTC(y,m-1,d)).getUTCDay();var left=Math.round((Date.UTC(y,m-1,d)-Date.UTC(p.y,p.m-1,p.d))/864e5);var tr=el('tr');tr.appendChild(el('td','วัน'+DAYS[w]+'ที่ '+d+' '+MON[m-1]+' '+y));tr.appendChild(el('td',HOL[k]||MUH[k]));tr.appendChild(el('td',MUH[k]?'ซื้อขายช่วงพิเศษ (ตรวจเวลา)':'ปิด'));tr.appendChild(el('td',MUH[k]?'ตรวจประกาศ MCX':(CFULL[k]?'ปิดทั้งวัน':'ปิดภาคเช้า เปิดภาคเย็น')));tr.appendChild(el('td',left===0?'วันนี้':(left>0?left+' วัน':'ผ่านแล้ว')));tb.appendChild(tr);shown++;});if(shown===0){var r=el('tr');var c=el('td','ไม่มีวันหยุดที่เหลือในข้อมูลที่มี');c.colSpan=5;r.appendChild(c);tb.appendChild(r);}var w=$('ntWarn');if(COVERED[p.y]){w.style.display='none';}else{w.style.display='block';w.textContent='ยังไม่มีข้อมูลวันหยุดของปี '+p.y+' สถานะที่แสดงอาจยังไม่รวมวันหยุดตลาด กรุณาตรวจสอบกับ NSE';}}
function renderAll(now){renderSessions(now);renderBar(now);renderOverlap(now);renderHol(now);}
function tick(){var now=Date.now();paint(now);var mm=Math.floor(now/60000);if(mm!==lastMin){lastMin=mm;renderAll(now);}}
function icsDate(ms){var d=new Date(ms);return d.getUTCFullYear()+pad(d.getUTCMonth()+1)+pad(d.getUTCDate())+'T'+pad(d.getUTCHours())+pad(d.getUTCMinutes())+pad(d.getUTCSeconds())+'Z';}
function makeIcs(){var now=Date.now();var p=istParts(now);var d=new Date(Date.UTC(p.y,p.m-1,p.d));while(d.getUTCDay()===0||d.getUTCDay()===6){d=new Date(d.getTime()+864e5);}var y=d.getUTCFullYear(),m=d.getUTCMonth()+1,dd=d.getUTCDate();var a=S.mk==='eq'?555:540;var b=S.mk==='eq'?930:1410;var name=S.mk==='eq'?'NSE/BSE ซื้อขายปกติ 09:15-15:30 IST':'MCX ซื้อขาย 09:00-23:30 IST';var L=['BEGIN:VCALENDAR','VERSION:2.0','PRODID:-//India Market Hours//TH','CALSCALE:GREGORIAN','BEGIN:VEVENT','UID:india-market-'+S.mk+'-'+now+'@market-hours','DTSTAMP:'+icsDate(now),'DTSTART:'+icsDate(istMs(y,m,dd,a)),'DTEND:'+icsDate(istMs(y,m,dd,b)),'RRULE:FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR','SUMMARY:'+name,'DESCRIPTION:ไม่รวมวันหยุดตลาด กรุณาตรวจสอบประกาศของตลาดอีกครั้ง','BEGIN:VALARM','TRIGGER:-PT15M','ACTION:DISPLAY','DESCRIPTION:ตลาดอินเดียจะเปิดใน 15 นาที','END:VALARM','END:VEVENT','END:VCALENDAR'];try{var blob=new Blob([L.join('\r\n')],{type:'text/calendar;charset=utf-8'});var link=el('a');link.href=URL.createObjectURL(blob);link.download='india-market-hours.ics';document.body.appendChild(link);link.click();setTimeout(function(){document.body.removeChild(link);URL.revokeObjectURL(link.href);},500);}catch(e){$('ntToolNote').textContent='เบราว์เซอร์นี้ไม่รองรับการดาวน์โหลดไฟล์ปฏิทิน';}}
function init(){var det='Asia/Bangkok';try{det=Intl.DateTimeFormat().resolvedOptions().timeZone||det;}catch(e){}var tzSel=$('ntTz');var seen={};var list=TZS.filter(function(x){return okTz(x[0]);});list.forEach(function(x){seen[x[0]]=1;});if(!seen[det]&&okTz(det)){list.unshift([det,'เขตเวลาของอุปกรณ์ ('+det+')']);}list.forEach(function(x){var o=el('option',x[1]+' - '+x[0]);o.value=x[0];tzSel.appendChild(o);});var exSel=$('ntEx');Object.keys(EX).forEach(function(k){var o=el('option',EX[k].n);o.value=k;exSel.appendChild(o);});var mk=sget('nse_mk'),tz=sget('nse_tz'),ex=sget('nse_ex');S.mk=(mk&&MKT[mk])?mk:'eq';S.tz=(tz&&okTz(tz))?tz:(okTz(det)?det:'Asia/Bangkok');S.ex=(ex&&EX[ex])?ex:'set';$('ntMarket').value=S.mk;tzSel.value=S.tz;exSel.value=S.ex;$('ntMarket').addEventListener('change',function(){S.mk=this.value;sset('nse_mk',S.mk);lastNote='';lastMin=-1;tick();});tzSel.addEventListener('change',function(){S.tz=this.value;sset('nse_tz',S.tz);lastMin=-1;tick();});exSel.addEventListener('change',function(){S.ex=this.value;sset('nse_ex',S.ex);lastMin=-1;tick();});$('ntUp').addEventListener('change',function(){S.up=this.checked;lastMin=-1;tick();});$('ntIcs').addEventListener('click',makeIcs);$('ntNotify').addEventListener('change',function(){if(!this.checked){S.notify=false;return;}var box=this;if(!window.Notification){box.checked=false;$('ntToolNote').textContent='เบราว์เซอร์นี้ไม่รองรับการแจ้งเตือน';return;}Notification.requestPermission().then(function(r){S.notify=(r==='granted');box.checked=S.notify;if(!S.notify){$('ntToolNote').textContent='ไม่ได้รับอนุญาตให้แจ้งเตือน กรุณาเปิดสิทธิ์ในการตั้งค่าเบราว์เซอร์';}});});tick();window.setInterval(tick,1000);}
try{init();}catch(err){var w=$('ntWarn');if(w){w.style.display='block';w.textContent='ไม่สามารถโหลดเครื่องมือได้ในเบราว์เซอร์นี้ กรุณาอัปเดตเบราว์เซอร์แล้วลองอีกครั้ง';}}
})();
</script>
</div>

## วิธีใช้งานเครื่องมือเวลาเปิดปิดตลาดหุ้นอินเดีย

1. **เลือกตลาด** ที่ช่อง "ตลาด" ค่าเริ่มต้นคือ NSE / BSE (หุ้นและอนุพันธ์) หรือเลือก MCX หากต้องการดูเวลาตลาดสินค้าโภคภัณฑ์
2. **ตรวจเขตเวลา** ของคุณ เครื่องมือจะเลือกให้อัตโนมัติจากอุปกรณ์ หากต้องการเปลี่ยนให้เลือกจากรายการ เช่น ไทย อินโดนีเซีย (WIB, WITA, WIT) สิงคโปร์ หรือนิวยอร์ก ระบบจะจำค่าที่เลือกไว้ในเบราว์เซอร์
3. **อ่านสถานะด้านบน** ป้ายสีเขียวคือเปิดทำการ สีเหลืองคือก่อนเปิดตลาด และสีแดงคือปิดอยู่ พร้อมเหตุผล เช่น วันหยุดสุดสัปดาห์หรือวันหยุดตลาด
4. **ดูตัวนับถอยหลัง** ว่าอีกนานเท่าไรตลาดจะเปิดหรือปิด และดูเวลาเปิดครั้งถัดไปทั้งตามเวลาของคุณและเวลาอินเดีย (IST)
5. **ดูแถบเวลา 24 ชั่วโมง** ช่วงสีเขียวและเหลืองคือเวลาซื้อขายตามเขตเวลาของคุณ เส้นสีน้ำเงินคือเวลาปัจจุบัน
6. **เปรียบเทียบกับตลาดอื่น** ในส่วน "เวลาที่ซ้อนทับกับตลาดอื่น" เลือก SET, IDX, SGX, HKEX, LSE หรือ NYSE / Nasdaq เพื่อดูว่าซื้อขายพร้อมกันกี่โมงถึงกี่โมง
7. **ตรวจวันหยุด** ในตารางวันหยุด ติ๊กตัวเลือกเพื่อแสดงเฉพาะวันที่ยังมาไม่ถึง หรือยกเลิกเพื่อดูทั้งปี
8. **บันทึกลงปฏิทินหรือรับแจ้งเตือน** กด "ดาวน์โหลดปฏิทิน (.ics)" เพื่อนำเข้า Google Calendar, Apple Calendar หรือ Outlook และเปิด "แจ้งเตือนก่อนเปิด/ปิด 15 นาที" หากต้องการให้เบราว์เซอร์เตือน (ต้องเปิดหน้านี้ค้างไว้)

## เวลาเปิดปิดตลาดหุ้นอินเดียในเขตเวลาต่าง ๆ

ตลาดปกติของ NSE และ BSE เปิด 09:15 ถึง 15:30 ตามเวลาอินเดีย (IST) วันจันทร์ถึงวันศุกร์ อินเดียไม่ใช้เวลาออมแสง จึงต่างจากเวลาไทยคงที่ตลอดปี

| เขตเวลา | เวลาซื้อขายปกติ |
| --- | --- |
| ไทย, เวียดนาม, อินโดนีเซีย WIB (UTC+7) | 10:45 - 17:00 |
| สิงคโปร์, มาเลเซีย, ฟิลิปปินส์, ฮ่องกง, อินโดนีเซีย WITA (UTC+8) | 11:45 - 18:00 |
| ญี่ปุ่น, เกาหลีใต้, อินโดนีเซีย WIT (UTC+9) | 12:45 - 19:00 |
| ดูไบ (UTC+4) | 08:15 - 14:30 |
| ลอนดอน ฤดูหนาว (UTC+0) | 03:45 - 10:00 |
| ลอนดอน ฤดูร้อน (UTC+1) | 04:45 - 11:00 |
| นิวยอร์ก ฤดูหนาว (UTC-5) | 22:45 (วันก่อนหน้า) - 05:00 |
| นิวยอร์ก ฤดูร้อน (UTC-4) | 23:45 (วันก่อนหน้า) - 06:00 |

## คำศัพท์ที่ควรรู้

| คำศัพท์ | ความหมายโดยสรุป |
| --- | --- |
| NSE | National Stock Exchange of India ตลาดหลักทรัพย์แห่งชาติอินเดีย ตั้งอยู่ที่มุมไบ มีปริมาณซื้อขายสูงโดยเฉพาะอนุพันธ์ |
| BSE | Bombay Stock Exchange ตลาดหลักทรัพย์บอมเบย์ ตลาดหุ้นที่เก่าแก่ที่สุดในเอเชีย ใช้เวลาซื้อขายปกติเดียวกับ NSE |
| IST | Indian Standard Time เวลามาตรฐานอินเดีย เท่ากับ UTC+5:30 และไม่มีเวลาออมแสง |
| UTC | เวลาสากลเชิงพิกัด ใช้เป็นฐานอ้างอิงในการแปลงเขตเวลา |
| Pre-open | ช่วงก่อนเปิดตลาด 09:00-09:15 IST แบ่งเป็นรับคำสั่ง จับคู่คำสั่ง และพักก่อนเปิด เพื่อกำหนดราคาเปิด |
| Normal Market | ช่วงซื้อขายปกติ 09:15-15:30 IST ซื้อขายต่อเนื่องโดยไม่มีพักเที่ยง |
| Post-market | ช่วงหลังปิดตลาดปกติ รูปแบบและเวลาขึ้นกับประเภทตลาดและประกาศของ NSE/BSE เครื่องมือนี้ไม่ได้แสดงช่วงนี้ |
| Muhurat Trading | ช่วงซื้อขายพิเศษประมาณหนึ่งชั่วโมงในเย็นวันดีวาลี ถือเป็นสิริมงคล เวลาจริงประกาศล่วงหน้าราวเดือนตุลาคม |
| Trading Holiday | วันหยุดทำการซื้อขาย เช่น โฮลี วันสาธารณรัฐ และดีวาลี ตลาดปิดทั้งวัน |
| MCX | Multi Commodity Exchange ตลาดสินค้าโภคภัณฑ์ เช่น ทอง น้ำมัน โลหะ ซื้อขายถึงช่วงดึก |
| F&O | Futures and Options สัญญาซื้อขายล่วงหน้าและออปชัน ซื้อขายในเวลาเดียวกับตลาดหุ้นปกติ |
| Nifty 50 | ดัชนีหุ้นใหญ่ 50 ตัวของ NSE ใช้เป็นตัวชี้วัดภาพรวมตลาดอินเดีย |
| Sensex | ดัชนีหุ้นใหญ่ 30 ตัวของ BSE |
| GIFT Nifty | สัญญาล่วงหน้าอ้างอิง Nifty 50 ที่ซื้อขายใน GIFT City นักลงทุนมักดูเป็นสัญญาณก่อนตลาดอินเดียเปิด |
| Circuit Breaker | กลไกหยุดซื้อขายชั่วคราวเมื่อราคาหรือดัชนีเปลี่ยนแปลงถึงเกณฑ์ที่กำหนด เช่น 10%, 15% และ 20% ของดัชนี |
| T+1 | การชำระราคาและส่งมอบภายในหนึ่งวันทำการหลังวันซื้อขาย |
| DST | Daylight Saving Time เวลาออมแสง อินเดียไม่ใช้ แต่ตลาดอย่างลอนดอนและนิวยอร์กใช้ จึงทำให้เวลาซ้อนทับเปลี่ยนตามฤดูกาล |

## คำถามที่พบบ่อย

**ตลาดหุ้นอินเดียเปิดกี่โมงตามเวลาไทย**
ตลาดปกติเปิด 10:45 และปิด 17:00 ตามเวลาไทย (เวลาอินเดีย 09:15-15:30) วันจันทร์ถึงวันศุกร์

**ตลาดหุ้นอินเดียมีพักเที่ยงไหม**
ไม่มี NSE และ BSE ซื้อขายต่อเนื่องตลอดช่วงตลาดปกติ

**ตลาดหุ้นอินเดียเปิดวันเสาร์หรือไม่**
โดยปกติปิดทำการวันเสาร์และอาทิตย์ ยกเว้นกรณีที่ตลาดประกาศซื้อขายพิเศษล่วงหน้า

**Muhurat Trading คืออะไร และเปิดเมื่อไร**
เป็นการซื้อขายพิเศษประมาณหนึ่งชั่วโมงในเย็นวันดีวาลี ปี 2026 ตรงกับวันที่ 8 พฤศจิกายน และตลาดจะประกาศเวลาที่แน่นอนล่วงหน้า

**เวลาซื้อขายของตลาดหุ้นอินเดียเปลี่ยนตามฤดูกาลหรือไม่**
ไม่เปลี่ยน เพราะอินเดียไม่ใช้เวลาออมแสง แต่เวลาที่เทียบกับลอนดอนหรือนิวยอร์กจะเปลี่ยนเมื่อประเทศเหล่านั้นปรับเวลา

**ข้อมูลในเครื่องมือนี้ถูกต้องแค่ไหน**
ข้อมูลเวลาซื้อขายและวันหยุดอ้างอิงประกาศของ NSE แต่เครื่องมือนี้ไม่ครอบคลุมการปิดฉุกเฉินหรือการเปลี่ยนเวลาที่ประกาศกะทันหัน ก่อนตัดสินใจซื้อขายควรตรวจสอบกับเว็บไซต์ทางการของ NSE (nseindia.com) และ BSE (bseindia.com) เสมอ

> ข้อมูลในหน้านี้ใช้เพื่อการอ้างอิงเท่านั้น ไม่ใช่คำแนะนำการลงทุน