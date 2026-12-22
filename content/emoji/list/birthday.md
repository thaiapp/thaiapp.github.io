---
title: วันเกิดอิโมจิ ออนไลน์ ฟรี
h1: วันเกิดอิโมจิ
description: รวมวันเกิดอิโมจิและคำอวยพรให้คัดลอกไปวางได้ทันทีเลย สร้างข้อความใส่ชื่อและอายุ ผสมอิโมจิเองได้ ใช้กับ LINE, Facebook และ Instagram ใช้ฟรี ไม่ต้องติดตั้ง
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-22T09:00:00+07:00'
weight: 234
tool: true
topic: emoji
appCategory: UtilitiesApplication
keywords:
- วันเกิดอิโมจิ
- วันเกิดอิโมจิ ออนไลน์
- อิโมจิและสัญลักษณ์
---
<style>
.bd{background:#fff;color:#1f1630;border:2px solid #6b2d8c;border-radius:14px;padding:16px;font-size:16px;line-height:1.6;color-scheme:light}
.bd *{box-sizing:border-box}
.bd .bd-t{font-weight:700;margin:18px 0 8px;color:#4a1766}
.bd button,.bd input,.bd textarea,.bd a.bd-btn{font:inherit;color:#1f1630;background:#fff;border:1px solid #7a6a88;border-radius:8px;padding:8px 12px;min-height:44px}
.bd button,.bd a.bd-btn{cursor:pointer;text-decoration:none;display:inline-block}
.bd button[aria-pressed="true"],.bd .bd-main{background:#6b2d8c;color:#fff;border-color:#6b2d8c}
.bd input,.bd textarea{width:100%}
.bd input::placeholder,.bd textarea::placeholder{color:#62566e;opacity:1}
.bd :focus-visible{outline:3px solid #d97a00;outline-offset:2px}
.bd-row{display:flex;flex-wrap:wrap;gap:8px;margin:8px 0}
.bd-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(92px,1fr));gap:8px}
.bd .bd-grid button{display:flex;flex-direction:column;align-items:center;padding:8px 4px;font-size:13px;line-height:1.4}
.bd-grid b{font-size:32px;font-weight:400;font-family:"Apple Color Emoji","Segoe UI Emoji","Noto Color Emoji",sans-serif}
.bd .bd-list button{display:block;width:100%;text-align:left;margin-bottom:8px;white-space:pre-wrap;overflow-wrap:anywhere}
.bd-msg{min-height:26px;font-weight:700;color:#14652f}
</style>
<div class="bd" id="bd">
<div class="bd-t">กล่องผสมข้อความ</div>
<textarea id="bd-box" rows="3" aria-label="กล่องผสมข้อความ" placeholder="แตะอิโมจิหรือคำอวยพรเพื่อเพิ่มที่นี่"></textarea>
<div class="bd-row">
<button type="button" class="bd-main" id="bd-copy">คัดลอกข้อความ</button>
<button type="button" id="bd-clear">ล้าง</button>
<a class="bd-btn" id="bd-line" target="_blank" rel="noopener" href="https://line.me/R/share">ส่งทาง LINE</a>
<a class="bd-btn" id="bd-wa" target="_blank" rel="noopener" href="https://wa.me/">ส่งทาง WhatsApp</a>
</div>
<div class="bd-msg" id="bd-msg" role="status"></div>
<div class="bd-t">เลือกอิโมจิวันเกิด</div>
<input id="bd-search" type="search" aria-label="ค้นหาอิโมจิ" placeholder="ค้นหา เช่น เค้ก ของขวัญ">
<div class="bd-row" id="bd-cats"></div>
<div class="bd-grid" id="bd-emoji"></div>
<div class="bd-t">ชุดอิโมจิสำเร็จรูป</div>
<div class="bd-row" id="bd-combo"></div>
<div class="bd-t">ใช้ล่าสุด</div>
<div class="bd-row" id="bd-recent"></div>
<div class="bd-t">สร้างคำอวยพร</div>
<div class="bd-row">
<input id="bd-name" aria-label="ชื่อเจ้าของวันเกิด" placeholder="ชื่อเจ้าของวันเกิด">
<input id="bd-age" type="number" min="1" max="120" aria-label="อายุ" placeholder="อายุ (ไม่บังคับ)">
</div>
<div class="bd-list" id="bd-wish"></div>
<noscript><p>กรุณาเปิดใช้งาน JavaScript เพื่อใช้เครื่องมือนี้</p></noscript>
</div>
<script>
(function () {
  "use strict";
  var $ = function (id) { return document.getElementById(id); };
  var box = $("bd-box");
  var data = [
    ["🎂","เค้กวันเกิด","cake"],["🍰","ชอร์ตเค้ก","cake"],["🧁","คัพเค้ก","cake"],["🕯️","เทียน","cake"],
    ["🥳","หน้าปาร์ตี้","party"],["🎉","พลุปาร์ตี้","party"],["🎊","ลูกบอลกระดาษสี","party"],["🎈","ลูกโป่ง","party"],["🙌","ชูมือฉลอง","party"],
    ["🎁","ของขวัญ","gift"],["💐","ช่อดอกไม้","gift"],["👑","มงกุฎ","gift"],["🧧","ซองอั่งเปา","gift"],["✉️","ซองจดหมาย","gift"],["㊗️","แสดงความยินดี","gift"],
    ["❤️","หัวใจ","love"],["🥰","ยิ้มมีหัวใจ","love"],["😘","ส่งจูบ","love"],["✨","ประกายวิบวับ","love"],["🌟","ดาว","love"]
  ];
  var cats = [["all","ทั้งหมด"],["cake","เค้กและเทียน"],["party","ปาร์ตี้"],["gift","ของขวัญ"],["love","ความรัก"]];
  var combos = ["🎂🎉🥳","🎁🎈🎊","🕯️🎂✨","💐🥰❤️","👑🎂🌟","🧁🍰😋"];
  var cat = "all";
  var recent = [];
  try { recent = JSON.parse(localStorage.getItem("bdRecent")) || []; } catch (e) {}
  if (!Array.isArray(recent)) { recent = []; }
  function say(text) { $("bd-msg").textContent = text; }
  function sync() {
    var t = encodeURIComponent(box.value);
    $("bd-line").href = "https://line.me/R/share?text=" + t;
    $("bd-wa").href = "https://wa.me/?text=" + t;
  }
  function button(label, action) {
    var b = document.createElement("button");
    b.type = "button";
    b.textContent = label;
    b.addEventListener("click", action);
    return b;
  }
  function add(text) {
    var a = box.selectionStart;
    var z = box.selectionEnd;
    box.setRangeText(text, a, z, "end");
    sync();
    say("เพิ่มลงกล่องแล้ว");
  }
  function drawRecent() {
    $("bd-recent").textContent = recent.length ? "" : "ยังไม่มีรายการ";
    recent.forEach(function (x) { $("bd-recent").appendChild(button(x, function () { add(x); })); });
  }
  function pick(x) {
    add(x);
    recent = [x].concat(recent.filter(function (y) { return y !== x; })).slice(0, 8);
    try { localStorage.setItem("bdRecent", JSON.stringify(recent)); } catch (e) {}
    drawRecent();
  }
  function drawEmoji() {
    var q = $("bd-search").value.trim();
    var grid = $("bd-emoji");
    grid.textContent = "";
    data.filter(function (d) {
      return (cat === "all" || d[2] === cat) && (d[0] + d[1]).indexOf(q) !== -1;
    }).forEach(function (d) {
      var b = button("", function () { pick(d[0]); });
      var icon = document.createElement("b");
      var name = document.createElement("span");
      icon.textContent = d[0];
      name.textContent = d[1];
      b.append(icon, name);
      grid.appendChild(b);
    });
    if (!grid.firstChild) { grid.textContent = "ไม่พบอิโมจิ ลองคำอื่น"; }
  }
  function drawWish() {
    var n = $("bd-name").value.trim();
    var age = $("bd-age").value;
    var who = n ? "คุณ" + n : "คุณ";
    var years = age ? " ครบ " + age + " ปี" : "";
    var list = [
      "🎂 สุขสันต์วันเกิด" + years + " นะ" + who + " ขอให้มีความสุขมาก ๆ 🎉",
      "🎈 HBD " + (n || "เพื่อนรัก") + years + " ขอให้รวย ๆ เฮง ๆ สุขภาพแข็งแรง 🥳",
      "💐 สุขสันต์วันคล้ายวันเกิด" + years + " ขอให้" + who + "มีสุขภาพแข็งแรงและประสบความสำเร็จ ✨",
      "❤️ สุขสันต์วันเกิด" + years + " นะที่รัก" + (n ? " " + n : "") + " ดีใจที่มีเธออยู่ข้าง ๆ 🥰"
    ];
    $("bd-wish").textContent = "";
    list.forEach(function (w) { $("bd-wish").appendChild(button(w, function () { add(w); })); });
  }
  cats.forEach(function (c) {
    var b = button(c[1], function () {
      cat = c[0];
      Array.from($("bd-cats").children).forEach(function (x) { x.setAttribute("aria-pressed", String(x === b)); });
      drawEmoji();
    });
    b.setAttribute("aria-pressed", String(c[0] === "all"));
    $("bd-cats").appendChild(b);
  });
  combos.forEach(function (c) { $("bd-combo").appendChild(button(c, function () { pick(c); })); });
  $("bd-search").addEventListener("input", drawEmoji);
  $("bd-name").addEventListener("input", drawWish);
  $("bd-age").addEventListener("input", drawWish);
  box.addEventListener("input", sync);
  $("bd-clear").addEventListener("click", function () { box.value = ""; sync(); say("ล้างแล้ว"); });
  $("bd-copy").addEventListener("click", function () {
    if (!box.value) { say("ยังไม่มีข้อความให้คัดลอก"); return; }
    function fallback() {
      box.select();
      say(document.execCommand("copy") ? "คัดลอกแล้ว" : "กรุณากดค้างที่ข้อความแล้วเลือกคัดลอก");
    }
    if (navigator.clipboard) {
      navigator.clipboard.writeText(box.value).then(function () { say("คัดลอกแล้ว"); }, fallback);
    } else {
      fallback();
    }
  });
  drawEmoji();
  drawRecent();
  drawWish();
})();
</script>

## วิธีใช้งาน

1. แตะอิโมจิ ชุดอิโมจิ หรือคำอวยพร เพื่อเพิ่มลงในกล่องผสมข้อความ
2. ใช้ช่องค้นหาหรือปุ่มหมวดหมู่เพื่อหาอิโมจิได้เร็วขึ้น
3. กรอกชื่อและอายุ คำอวยพรจะเปลี่ยนตามทันที
4. แก้ไขข้อความในกล่องได้ตามต้องการ
5. กด “คัดลอกข้อความ” แล้วนำไปวาง หรือกดส่งทาง LINE หรือ WhatsApp

## คำศัพท์ที่ควรรู้

- **อิโมจิ (Emoji):** รูปภาพขนาดเล็กที่พิมพ์เป็นตัวอักษรได้ ใช้แสดงอารมณ์หรือสิ่งของ
- **ยูนิโคด (Unicode):** มาตรฐานรหัสตัวอักษรที่ช่วยให้อุปกรณ์ต่าง ๆ แสดงอิโมจิได้ แต่รูปแบบอาจต่างกัน
- **ชุดอิโมจิ (Emoji combo):** อิโมจิหลายตัวที่เรียงต่อกันเพื่อสื่อความหมายร่วมกัน
- **คลิปบอร์ด (Clipboard):** ที่พักข้อมูลชั่วคราวในอุปกรณ์หลังกดคัดลอก
- **HBD:** คำย่อของ Happy Birthday แปลว่าสุขสันต์วันเกิด
- **ใช้ล่าสุด:** อิโมจิและชุดอิโมจิที่เพิ่งเลือก ซึ่งบันทึกไว้ในเบราว์เซอร์ของคุณ