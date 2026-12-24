---
title: แมวอิโมจิ ออนไลน์ ฟรี
h1: แมวอิโมจิ
description: รวมแมวอิโมจิและคาโอโมจิน่ารัก ค้นหา เลือกตามอารมณ์ ผสมหลายตัว แล้วคัดลอกไปวางในแชตหรือโซเชียลได้ทันทีเลย ใช้ฟรีทั้งบนมือถือและคอมพิวเตอร์ ไม่ต้องติดตั้ง
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-24T09:00:00+07:00'
weight: 242
tool: true
topic: emoji
appCategory: UtilitiesApplication
keywords:
- แมวอิโมจิ
- แมวอิโมจิ ออนไลน์
- อิโมจิและสัญลักษณ์
---

<style>
.catx{background:#fff;color:#1c1b22;border:2px solid #1c1b22;border-radius:16px;padding:16px;font:16px/1.6 system-ui,-apple-system,"Segoe UI","Noto Sans Thai",sans-serif}
.catx *{box-sizing:border-box}
.catx button,.catx input,.catx textarea{font:inherit;color:#1c1b22;background:#fff;border:1px solid #6b6878;border-radius:10px;padding:8px 12px}
.catx input,.catx textarea{width:100%}
.catx button{cursor:pointer;min-height:44px}
.catx button:hover{background:#fff1b8}
.catx button:focus-visible,.catx input:focus-visible,.catx textarea:focus-visible{outline:3px solid #1d4ed8;outline-offset:2px}
.catx button[aria-pressed="true"]{background:#1c1b22;color:#fff}
.catx .row{display:flex;flex-wrap:wrap;gap:8px;margin:10px 0}
.catx .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(145px,1fr));gap:8px}
.catx .item{display:flex;flex-direction:column;border:1px solid #c9c6d3;border-radius:12px;overflow:hidden}
.catx .item button{border:0;border-radius:0}
.catx .sym{font:26px/1.6 "Segoe UI Emoji","Apple Color Emoji","Noto Color Emoji","Noto Sans Egyptian Hieroglyphs","Noto Sans Thai",sans-serif;overflow-wrap:anywhere;flex:1}
.catx .item small{display:block;text-align:center;padding:0 6px;color:#3f3d4a;font-size:13px}
.catx .item .fav{border-top:1px solid #c9c6d3;font-size:14px}
.catx .preview{background:#f1f0f5;border-radius:10px;padding:10px;min-height:48px;font-size:22px;white-space:pre-wrap;overflow-wrap:anywhere}
.catx .status{min-height:26px;font-weight:700;color:#0f5f2c}
</style>
<div class="catx" id="catx">
<label for="catx-q">ค้นหาแมว (ไทย อังกฤษ หรืออินโดนีเซีย)</label>
<input id="catx-q" type="search" placeholder="เช่น ยิ้ม, love, tidur">
<div class="row" id="catx-filters" role="group" aria-label="หมวดหมู่"></div>
<div class="status" id="catx-status" role="status"></div>
<div class="grid" id="catx-grid"></div>
<p><label for="catx-tray">กล่องผสมอิโมจิ (แก้ไขได้)</label></p>
<textarea id="catx-tray" rows="2"></textarea>
<div class="row">
<button type="button" id="catx-copy">คัดลอกทั้งหมด</button>
<button type="button" id="catx-clear">ล้างกล่อง</button>
</div>
<div>ตัวอย่างในแชต</div>
<div class="preview" id="catx-preview"></div>
</div>
<script>
(function () {
  var root = document.getElementById("catx");
  if (!root) { return; }
  function el(id) { return document.getElementById("catx-" + id); }
  var cats = [["all","ทั้งหมด"],["emoji","อิโมจิ"],["happy","มีความสุข"],["love","ความรัก"],["angry","โกรธ"],["sad","เศร้า"],["sleep","ง่วงนอน"],["kao","คาโอโมจิ"],["fav","รายการโปรด"],["recent","ล่าสุด"]];
  var data = [
    ["😺","แมวยิ้มอ้าปาก","emoji happy","smile senang"],
    ["😸","แมวยิ้มตาหยี","emoji happy","grin senang"],
    ["😹","แมวหัวเราะน้ำตาไหล","emoji happy","laugh tertawa"],
    ["😻","แมวตาหัวใจ","emoji love","heart cinta"],
    ["😽","แมวจูบ","emoji love","kiss cium"],
    ["😼","แมวยิ้มเจ้าเล่ห์","emoji","smirk sinis"],
    ["🙀","แมวตกใจ","emoji","shock kaget"],
    ["😿","แมวร้องไห้","emoji sad","cry nangis"],
    ["😾","แมวไม่พอใจ","emoji angry","pout marah"],
    ["🐱","หน้าแมว","emoji","face kucing"],
    ["🐈","แมว","emoji","cat kucing"],
    ["🐈‍⬛","แมวดำ","emoji","black hitam"],
    ["🐾","รอยเท้าแมว","emoji","paw jejak"],
    ["🐯","หน้าเสือ","emoji","tiger harimau"],
    ["🐅","เสือ","emoji","tiger harimau"],
    ["(=^･ω･^=)","แมวคลาสสิก","kao happy","classic lucu"],
    ["(=^‥^=)","แมวน้อย","kao happy","cute lucu"],
    ["ฅ^•ﻌ•^ฅ","ยกอุ้งเท้า","kao happy","paw lucu"],
    ["ฅ(•ㅅ•❀)ฅ","แมวติดดอกไม้","kao happy","flower bunga"],
    ["(=^▽^=)","แมวดีใจ","kao happy","joy senang"],
    ["(^=◕ᴥ◕=^)","แมวตาโต","kao happy","eyes lucu"],
    ["(=♡ω♡=)","แมวตกหลุมรัก","kao love","heart cinta"],
    ["(=^-ω-^=)♡","แมวออดอ้อน","kao love","manja cinta"],
    ["(=`ω´=)","แมวหงุดหงิด","kao angry","grumpy marah"],
    ["(=ＴェＴ=)","แมวน้ำตาคลอ","kao sad","cry sedih"],
    ["(=；ω；=)","แมวเศร้า","kao sad","sad sedih"],
    ["(=－ω－=) zzZ","แมวหลับ","kao sleep","sleep tidur"],
    ["(=˘ω˘=)","แมวเคลิ้ม","kao sleep","calm tidur"],
    ["(=ↀωↀ=)","แมวสงสัย","kao","curious kaget"],
    ["(ΦωΦ)","แมวจ้อง","kao","stare tatap"],
    ["ᓚᘏᗢ","แมวเดิน","kao","walk jalan"],
    ["≽^•⩊•^≼","แมวหูตั้ง","kao happy","ears lucu"],
    ["𓃠","แมวอียิปต์โบราณ","kao","egypt mesir"]
  ];
  var current = "all";
  function load(key) {
    try {
      var v = JSON.parse(localStorage.getItem(key));
      return Array.isArray(v) ? v : [];
    } catch (e) { return []; }
  }
  function save(key, value) {
    try { localStorage.setItem(key, JSON.stringify(value)); } catch (e) {}
  }
  var favs = load("catxFav");
  var recent = load("catxRecent");
  function say(text) { el("status").textContent = text; }
  function fallback(text) {
    var t = document.createElement("textarea");
    t.value = text;
    root.appendChild(t);
    t.select();
    var ok = false;
    try { ok = document.execCommand("copy"); } catch (e) {}
    root.removeChild(t);
    say(ok ? "คัดลอกแล้ว: " + text : "คัดลอกไม่สำเร็จ กรุณาเลือกข้อความแล้วคัดลอกเอง");
  }
  function copy(text) {
    if (navigator.clipboard && window.isSecureContext) {
      navigator.clipboard.writeText(text).then(function () { say("คัดลอกแล้ว: " + text); }, function () { fallback(text); });
    } else { fallback(text); }
  }
  function preview() { el("preview").textContent = el("tray").value; }
  function button(label, cls, action) {
    var b = document.createElement("button");
    b.type = "button";
    b.className = cls;
    b.textContent = label;
    b.addEventListener("click", action);
    return b;
  }
  function pick(sym) {
    el("tray").value += sym;
    preview();
    copy(sym);
    recent = [sym].concat(recent.filter(function (s) { return s !== sym; })).slice(0, 12);
    save("catxRecent", recent);
  }
  function match(d) {
    var q = el("q").value.trim().toLowerCase();
    var inCat = current === "all" || (current === "fav" ? favs.indexOf(d[0]) !== -1 : current === "recent" ? recent.indexOf(d[0]) !== -1 : d[2].split(" ").indexOf(current) !== -1);
    return inCat && (d[0] + " " + d[1] + " " + d[2] + " " + d[3]).toLowerCase().indexOf(q) !== -1;
  }
  function render() {
    var grid = el("grid");
    grid.textContent = "";
    var list = data.filter(match);
    list.forEach(function (d) {
      var box = document.createElement("div");
      box.className = "item";
      var main = button(d[0], "sym", function () { pick(d[0]); });
      main.setAttribute("aria-label", "คัดลอก " + d[1]);
      var name = document.createElement("small");
      name.textContent = d[1];
      var isFav = favs.indexOf(d[0]) !== -1;
      var fav = button(isFav ? "★ เอาออก" : "☆ โปรด", "fav", function () {
        favs = isFav ? favs.filter(function (s) { return s !== d[0]; }) : favs.concat(d[0]);
        save("catxFav", favs);
        render();
      });
      box.append(main, name, fav);
      grid.appendChild(box);
    });
    if (!list.length) { grid.textContent = "ไม่พบรายการ ลองคำอื่นหรือเลือกหมวด ทั้งหมด"; }
  }
  cats.forEach(function (c) {
    var b = button(c[1], "", function () {
      current = c[0];
      el("filters").querySelectorAll("button").forEach(function (x) { x.setAttribute("aria-pressed", String(x === b)); });
      render();
    });
    b.setAttribute("aria-pressed", String(c[0] === current));
    el("filters").appendChild(b);
  });
  el("q").addEventListener("input", render);
  el("tray").addEventListener("input", preview);
  el("copy").addEventListener("click", function () {
    var text = el("tray").value;
    if (text) { copy(text); } else { say("กล่องยังว่าง กดเลือกแมวก่อน"); }
  });
  el("clear").addEventListener("click", function () { el("tray").value = ""; preview(); say("ล้างกล่องแล้ว"); });
  render();
})();
</script>

## วิธีใช้งาน

1. พิมพ์คำค้นหา หรือเลือกหมวดหมู่ที่ต้องการ
2. กดที่อิโมจิเพื่อคัดลอก สัญลักษณ์จะถูกเพิ่มในกล่องผสมด้วย
3. แก้ไขข้อความในกล่องผสม แล้วกด “คัดลอกทั้งหมด”
4. กด “โปรด” เพื่อเก็บรายการที่ใช้บ่อย
5. วางในแชตหรือโซเชียลมีเดียด้วย Ctrl+V (Mac ใช้ ⌘+V) หรือแตะค้างแล้วเลือก “วาง” บนมือถือ

## ความหมายของคำที่ใช้

- **อิโมจิ (Emoji):** ภาพสัญลักษณ์มาตรฐาน ซึ่งแต่ละระบบอาจแสดงรูปร่างต่างกัน
- **คาโอโมจิ (Kaomoji):** ใบหน้าที่สร้างจากตัวอักษรและเครื่องหมายต่าง ๆ
- **ยูนิโคด (Unicode):** มาตรฐานรหัสอักขระที่ช่วยให้อุปกรณ์ต่าง ๆ อ่านข้อความตรงกัน
- **คลิปบอร์ด (Clipboard):** พื้นที่พักข้อมูลชั่วคราวหลังกดคัดลอก
- **กล่องผสมอิโมจิ:** ช่องรวมหลายสัญลักษณ์เพื่อคัดลอกพร้อมกัน
- **รายการโปรดและล่าสุด:** รายการที่บันทึกไว้ในเบราว์เซอร์ของคุณเท่านั้น

หากเห็นเป็นกล่องว่าง แสดงว่าอุปกรณ์หรือแอปนั้นไม่มีฟอนต์รองรับ ให้เลือกสัญลักษณ์อื่นแทน