---
title: สัญลักษณ์หัวข้อย่อย ออนไลน์ ฟรี
h1: สัญลักษณ์หัวข้อย่อย
description: คัดลอกสัญลักษณ์หัวข้อย่อยและอิโมจิฟรี ค้นหา จัดหมวดหมู่ และแปลงข้อความเป็นรายการได้ทันที ใช้ได้บน iOS, Android และคอมพิวเตอร์ ไม่ต้องลงทะเบียน ใช้ง่ายมาก
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-23T09:00:00+07:00'
weight: 238
tool: true
topic: emoji
appCategory: UtilitiesApplication
keywords:
- สัญลักษณ์หัวข้อย่อย
- สัญลักษณ์หัวข้อย่อย ออนไลน์
- อิโมจิและสัญลักษณ์
---

<style>
#bp{background:#fff;color:#111827;border:1px solid #cbd5e1;border-radius:12px;padding:16px;font-size:16px;line-height:1.6}
#bp *{box-sizing:border-box}
#bp input,#bp textarea,#bp select,#bp button{font:inherit;color:#111827;background:#fff;border:1px solid #64748b;border-radius:8px;padding:8px 12px;max-width:100%}
#bp input[type=search],#bp textarea{width:100%}
#bp input[type=checkbox]{width:auto}
#bp button{cursor:pointer}
#bp button[aria-pressed=true]{background:#1d4ed8;border-color:#1d4ed8;color:#fff}
#bp :focus-visible{outline:3px solid #f59e0b;outline-offset:2px}
#bp .row{display:flex;flex-wrap:wrap;gap:8px;margin:10px 0;align-items:center}
#bp .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(56px,1fr));gap:8px;margin:10px 0}
#bp .grid button{height:56px;padding:0;font-size:28px;line-height:1;font-family:"Segoe UI Symbol","Noto Sans Symbols 2","Apple Symbols",sans-serif}
#bp .grid button.em{font-family:"Apple Color Emoji","Segoe UI Emoji","Noto Color Emoji",sans-serif}
#bp textarea{min-height:110px;font-size:18px}
#bp h2{font-size:1.2rem;margin:20px 0 6px;color:#111827}
#bp .msg{min-height:1.6em;color:#166534;font-weight:700}
</style>
<div id="bp">
<input type="search" id="bp-q" placeholder="ค้นหา เช่น วงกลม ลูกศร ดาว" aria-label="ค้นหาสัญลักษณ์">
<div class="row" id="bp-cats"></div>
<label><input type="checkbox" id="bp-multi"> เลือกหลายตัว (เก็บรวมในช่องด้านล่างก่อนคัดลอก)</label>
<div class="grid" id="bp-grid"></div>
<div class="row" id="bp-tray" hidden><input id="bp-picked" aria-label="สัญลักษณ์ที่เลือก"><button type="button" id="bp-copypick">คัดลอกที่เลือก</button><button type="button" id="bp-clear">ล้าง</button></div>
<div class="msg" id="bp-msg" role="status"></div>
<h2>แปลงข้อความเป็นรายการ</h2>
<textarea id="bp-in" aria-label="ข้อความ" placeholder="พิมพ์หนึ่งรายการต่อหนึ่งบรรทัด (เว้นวรรคหน้าบรรทัดเพื่อทำรายการย่อย)"></textarea>
<div class="row"><label>สัญลักษณ์ <input id="bp-sym" value="•" size="3"></label><label>สัญลักษณ์ย่อย <input id="bp-sub" value="◦" size="3"></label><label><input type="checkbox" id="bp-num"> ใช้ตัวเลข</label></div>
<textarea id="bp-out" readonly aria-label="ตัวอย่างผลลัพธ์" placeholder="ตัวอย่างผลลัพธ์จะแสดงที่นี่"></textarea>
<div class="row"><button type="button" id="bp-copyout">คัดลอกรายการ</button></div>
</div>
<script>
(function(){
var data={
"จุดและวงกลม":"• จุดหัวข้อย่อย|· จุดกลาง|∙ จุดเล็ก|● วงกลมทึบ|○ วงกลมโปร่ง|◦ วงกลมเล็กโปร่ง|◉ วงกลมมีจุด|◎ วงกลมสองชั้น|⦿ วงกลมล้อมจุด|⁃ ขีดสั้น",
"สี่เหลี่ยมและเพชร":"▪ สี่เหลี่ยมเล็กทึบ|▫ สี่เหลี่ยมเล็กโปร่ง|■ สี่เหลี่ยมทึบ|□ สี่เหลี่ยมโปร่ง|◆ เพชรทึบ|◇ เพชรโปร่ง|❖ เพชรสี่ชิ้น",
"ลูกศร":"‣ สามเหลี่ยมหัวข้อ|▶ สามเหลี่ยมทึบ|▷ สามเหลี่ยมโปร่ง|► หัวลูกศร|→ ลูกศรขวา|⇒ ลูกศรคู่|➔ ลูกศรหนา|➤ หัวลูกศรทึบ",
"ดาวและเครื่องหมายถูก":"★ ดาวทึบ|☆ ดาวโปร่ง|✦ ดาวสี่แฉก|✱ ดอกจัน|✓ เครื่องหมายถูก|✔ เครื่องหมายถูกหนา|☐ ช่องว่าง|☑ ช่องติ๊กถูก|☒ ช่องกากบาท",
"อิโมจิ":"▪️ สี่เหลี่ยมดำเล็ก|🔸 เพชรส้มเล็ก|🔹 เพชรฟ้าเล็ก|✅ ปุ่มถูก|🔘 ปุ่มตัวเลือก|🔴 วงกลมแดง|🟠 วงกลมส้ม|🟢 วงกลมเขียว|🔵 วงกลมฟ้า|🟣 วงกลมม่วง|⚫ วงกลมดำ|➡️ ลูกศรขวา|⚠️ คำเตือน|⛔ ห้ามเข้า|💠 เพชรมีจุด"
};
var items=[];
Object.keys(data).forEach(function(c){data[c].split("|").forEach(function(p){var i=p.indexOf(" ");items.push({c:c,s:p.slice(0,i),n:p.slice(i+1)});});});
function $(id){return document.getElementById("bp-"+id);}
function load(k){try{return JSON.parse(localStorage.getItem(k))||[];}catch(e){return [];}}
function save(k,v){try{localStorage.setItem(k,JSON.stringify(v));}catch(e){}}
var recent=load("bp-recent"),cat="ทั้งหมด";
function say(t){$("msg").textContent=t;}
function fallback(t){var a=document.createElement("textarea");a.value=t;document.body.appendChild(a);a.select();var ok=false;try{ok=document.execCommand("copy");}catch(e){}a.remove();say(ok?"คัดลอกแล้ว":"คัดลอกไม่ได้ กรุณาคัดลอกเอง");}
function copy(t){if(!t){say("ยังไม่มีข้อความให้คัดลอก");return;}if(navigator.clipboard){navigator.clipboard.writeText(t).then(function(){say("คัดลอกแล้ว");},function(){fallback(t);});}else{fallback(t);}}
function draw(){
var q=$("q").value.trim().toLowerCase();
var list=items.filter(function(x){return (cat==="ทั้งหมด"||cat==="ใช้ล่าสุด"||x.c===cat)&&(!q||(x.n+" "+x.c+" "+x.s).toLowerCase().indexOf(q)>-1);});
if(cat==="ใช้ล่าสุด"){list=recent.map(function(s){return list.filter(function(x){return x.s===s;})[0];}).filter(Boolean);}
$("grid").textContent="";
list.forEach(function(x){
var b=document.createElement("button");b.type="button";b.title=x.n;b.setAttribute("aria-label",x.n);
var emoji=x.c==="อิโมจิ";if(emoji){b.className="em";}
b.textContent=emoji?x.s:x.s+"\uFE0E";
b.onclick=function(){
recent=[x.s].concat(recent.filter(function(s){return s!==x.s;})).slice(0,12);save("bp-recent",recent);
if($("multi").checked){$("picked").value+=x.s;say("เพิ่ม "+x.n);}else{copy(x.s);$("sym").value=x.s;convert();}
};
$("grid").appendChild(b);
});
if(!list.length){$("grid").textContent="ไม่พบ";}
}
function convert(){
var count=[0,0];
$("out").value=$("in").value.split("\n").map(function(line){
if(!line.trim()){return "";}
var level=/^(\t| {2,})/.test(line)?1:0;
var t=line.trim().replace(/^([-*]\s+|\d+[.)]\s+)/,"");
items.forEach(function(x){if(t.indexOf(x.s)===0){t=t.slice(x.s.length).trim();}});
if(level===0){count[1]=0;}
count[level]++;
var mark=$("num").checked?count[level]+".":$(level?"sub":"sym").value;
return (level?"    ":"")+mark+" "+t;
}).join("\n");
}
["ทั้งหมด"].concat(Object.keys(data),["ใช้ล่าสุด"]).forEach(function(c){
var b=document.createElement("button");b.type="button";b.textContent=c;b.setAttribute("aria-pressed",c===cat);
b.onclick=function(){cat=c;Array.prototype.forEach.call($("cats").children,function(o){o.setAttribute("aria-pressed",o===b);});draw();};
$("cats").appendChild(b);
});
$("q").oninput=draw;
$("multi").onchange=function(){$("tray").hidden=!this.checked;};
$("copypick").onclick=function(){copy($("picked").value);};
$("clear").onclick=function(){$("picked").value="";};
["in","sym","sub","num"].forEach(function(i){$(i).addEventListener("input",convert);$(i).addEventListener("change",convert);});
$("copyout").onclick=function(){copy($("out").value);};
draw();
})();
</script>

## วิธีใช้งาน

1. ค้นหาหรือเลือกหมวดหมู่ แล้วคลิกสัญลักษณ์เพื่อคัดลอก จากนั้นวางในที่ที่ต้องการ
2. หากต้องการหลายตัว ให้ติ๊ก “เลือกหลายตัว” คลิกสัญลักษณ์ตามลำดับ แล้วกด “คัดลอกที่เลือก”
3. หากต้องการทำรายการ ให้พิมพ์ข้อความทีละบรรทัด เลือกสัญลักษณ์หรือตัวเลข แล้วกด “คัดลอกรายการ”

## ความหมายของคำต่าง ๆ

- **หัวข้อย่อย (Bullet point):** เครื่องหมายนำหน้าแต่ละรายการ ช่วยให้อ่านง่าย
- **สัญลักษณ์ข้อความ:** อักขระ Unicode เช่น • หรือ ◆ รูปร่างขึ้นอยู่กับฟอนต์
- **อิโมจิ:** ภาพสัญลักษณ์สี ซึ่งแต่ละอุปกรณ์อาจแสดงต่างกัน
- **Unicode:** มาตรฐานรหัสอักขระที่ทำให้คัดลอกข้อความข้ามอุปกรณ์ได้
- **รายการย่อย:** รายการชั้นที่สองที่อยู่ใต้รายการหลัก
- **รายการลำดับเลข:** รายการที่ใช้ตัวเลข เหมาะกับขั้นตอนที่ต้องทำตามลำดับ
- **คลิปบอร์ด:** หน่วยความจำชั่วคราวที่เก็บสิ่งที่คัดลอกไว้
- **ใช้ล่าสุด:** สัญลักษณ์ที่เพิ่งเลือก โดยบันทึกไว้ในเบราว์เซอร์นี้

## วิธีพิมพ์ • ด้วยแป้นพิมพ์

- **Windows:** กด Alt ค้างไว้ แล้วพิมพ์ 0149 บนแป้นตัวเลข
- **Mac:** กด Option + 8
- **iPhone:** บนแป้นตัวเลข กดปุ่ม - ค้างไว้ แล้วเลือก •
- **Excel:** ใช้สูตร `=UNICHAR(8226)`