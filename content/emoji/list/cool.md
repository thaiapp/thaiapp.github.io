---
title: อีโมจิเท่ๆ ออนไลน์ ฟรี
h1: อีโมจิเท่ๆ
description: 'รวมอีโมจิเท่ๆ คาโอโมจิ และชุดอีโมจิสุดคูล แตะครั้งเดียวก็คัดลอกไปวางใน LINE, Facebook, Instagram หรือ TikTok ได้ทันที ใช้ฟรี รวดเร็ว ไม่ต้องสมัครสมาชิก'
date: '2026-10-26T09:00:00+07:00'
lastmod: '2026-12-25T00:00:00+07:00'
weight: 248
tool: true
topic: emoji
appCategory: UtilitiesApplication
keywords:
- อีโมจิเท่ๆ
- อีโมจิเท่ๆ ออนไลน์
- อิโมจิและสัญลักษณ์
---

<style>
#ec{background:#fff;color:#14213d;padding:16px;border:2px solid #14213d;border-radius:12px;font-family:system-ui,"Noto Sans Thai",sans-serif;line-height:1.6;box-sizing:border-box}
#ec *{box-sizing:border-box}
#ec input,#ec button{font:inherit;color:#14213d;background:#fff;border:1px solid #5b6b8c;border-radius:8px;padding:8px 12px}
#ec button{cursor:pointer}
#ec button:hover{background:#e8f0ff}
#ec button:focus-visible,#ec input:focus-visible{outline:3px solid #0b57d0;outline-offset:2px}
#ec button[aria-pressed="true"]{background:#14213d;color:#fff}
#ec input{width:100%;margin-bottom:8px}
#ec .row{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:12px}
#ec .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(150px,1fr));gap:8px;margin-bottom:12px}
#ec .card{display:flex;flex-direction:column;border:1px solid #c5cee0;border-radius:8px;padding:6px;text-align:center}
#ec .sym{border:0;font-size:1.8rem;min-height:64px;overflow-wrap:anywhere;font-family:"Apple Color Emoji","Segoe UI Emoji","Noto Color Emoji",system-ui,sans-serif}
#ec .k .sym{font-size:1.1rem}
#ec .name{font-size:.85rem;color:#33415c;flex:1}
#ec .acts{display:flex;justify-content:center;gap:4px}
#ec .acts button{font-size:.85rem;padding:4px 8px}
#ec .basket{background:#f1f5ff;border-radius:8px;padding:10px}
#ec #ec-msg{min-height:1.6em;font-weight:700;color:#0b6b2b;margin:4px 0}
</style>
<div id="ec">
<input id="ec-q" type="search" placeholder="ค้นหา เช่น เท่ แว่น swag chill" aria-label="ค้นหาอีโมจิ">
<div class="row" id="ec-tabs" role="group" aria-label="หมวดหมู่"></div>
<div class="row"><button type="button" id="ec-rand">สุ่มชุดเท่ๆ</button></div>
<p id="ec-msg" role="status" aria-live="polite"></p>
<div class="grid" id="ec-list"></div>
<div class="basket">
<input id="ec-basket" type="text" placeholder="กด + เพื่อรวมหลายอีโมจิ" aria-label="ตะกร้าอีโมจิ">
<div class="row"><button type="button" id="ec-copyall">คัดลอกทั้งหมด</button><button type="button" id="ec-clear">ล้างตะกร้า</button></div>
</div>
<noscript><p>😎 🆒 😏 🕶️ 🤙 😌 🥶 🧊 🔥 💯 🤘 👑</p></noscript>
</div>
<script>
(function () {
  'use strict';
  var data = [
    ['e','😎','หน้าใส่แว่นกันแดด','เท่ คูล แว่น cool swag'],
    ['e','🆒','ป้าย COOL','เท่ คูล cool'],
    ['e','😏','ยิ้มมุมปาก','มั่นใจ กวน swag'],
    ['e','🕶️','แว่นกันแดด','เท่ แว่น cool'],
    ['e','🤙','มือ shaka','ชิล โทร chill'],
    ['e','😌','หน้าผ่อนคลาย','ชิล สบาย chill'],
    ['e','🥶','หน้าหนาว','เย็น เจ๋ง cool'],
    ['e','🧊','น้ำแข็ง','เย็น นิ่ง chill'],
    ['e','🔥','ไฟ','ปัง แรง เดือด hot'],
    ['e','💯','ร้อยคะแนน','สุดยอด จริง'],
    ['e','🤘','มือร็อก','ร็อก มันส์ rock'],
    ['e','👑','มงกุฎ','ราชา ราชินี king queen'],
    ['e','⚡','สายฟ้า','แรง เร็ว'],
    ['e','🦾','แขนกล','แกร่ง เทพ'],
    ['k','( ͡° ͜ʖ ͡°)','หน้ากวน','lenny กวน'],
    ['k','(▀̿̿Ĺ̯̿▀̿ ̿)','หน้าใส่แว่นดำ','เท่ แว่น cool'],
    ['k','(´_ゝ`)','หน้านิ่ง','เฉย ชิล'],
    ['k','(⌐■_■)','ใส่แว่นแล้ว','เท่ แว่น deal'],
    ['k','¯\\_(ツ)_/¯','ยักไหล่','ช่างมัน shrug'],
    ['k','ᕦ(ò_óˇ)ᕤ','โชว์กล้าม','แกร่ง strong'],
    ['c','😎🤙','ชิลแบบเท่','คูล chill'],
    ['c','🔥💯','ปังสุด','สุดยอด hot'],
    ['c','👑😎✨','ตัวตึง','ราชา swag'],
    ['c','🎮⚡🏆','สายเกม','เกม game'],
    ['c','🕶️🖤⛓️','สายดาร์ก','เท่ ดำ dark'],
    ['c','🧊🥶💎','เย็นชา','นิ่ง cool']
  ];
  var tabs = [['all','ทั้งหมด'],['e','อีโมจิ'],['k','คาโอโมจิ'],['c','ชุดคอมโบ'],['fav','รายการโปรด'],['his','ล่าสุด']];
  var tab = 'all';
  function get(id) { return document.getElementById(id); }
  function load(key) {
    try {
      var v = JSON.parse(localStorage.getItem(key));
      return Array.isArray(v) ? v : [];
    } catch (e) { return []; }
  }
  function save(key, value) {
    try { localStorage.setItem(key, JSON.stringify(value)); } catch (e) {}
  }
  var fav = load('ec-fav');
  var his = load('ec-his');
  function say(text) { get('ec-msg').textContent = text; }
  function fallback(text) {
    var t = document.createElement('textarea');
    t.value = text;
    document.body.appendChild(t);
    t.select();
    var ok = false;
    try { ok = document.execCommand('copy'); } catch (e) {}
    t.remove();
    say(ok ? 'คัดลอกแล้ว ' + text : 'คัดลอกไม่สำเร็จ กรุณาคัดลอกเอง: ' + text);
  }
  function copy(text) {
    if (!text) { say('ตะกร้ายังว่างอยู่'); return; }
    his = [text].concat(his.filter(function (x) { return x !== text; })).slice(0, 12);
    save('ec-his', his);
    if (navigator.clipboard) {
      navigator.clipboard.writeText(text).then(function () { say('คัดลอกแล้ว ' + text); }, function () { fallback(text); });
    } else {
      fallback(text);
    }
  }
  function button(label, title, action) {
    var b = document.createElement('button');
    b.type = 'button';
    b.textContent = label;
    b.setAttribute('aria-label', title);
    b.addEventListener('click', action);
    return b;
  }
  function render() {
    var q = get('ec-q').value.trim().toLowerCase();
    var list = get('ec-list');
    var items = data.filter(function (d) {
      if (tab === 'fav') { return fav.indexOf(d[1]) !== -1; }
      if (tab === 'his') { return his.indexOf(d[1]) !== -1; }
      return tab === 'all' || d[0] === tab;
    }).filter(function (d) {
      return (d[1] + ' ' + d[2] + ' ' + d[3]).toLowerCase().indexOf(q) !== -1;
    });
    list.textContent = '';
    if (!items.length) { list.textContent = 'ไม่พบรายการ ลองคำค้นอื่น หรือเลือกหมวด "ทั้งหมด"'; }
    items.forEach(function (d) {
      var card = document.createElement('div');
      card.className = 'card ' + d[0];
      var sym = button(d[1], 'คัดลอก ' + d[2], function () { copy(d[1]); });
      sym.className = 'sym';
      var name = document.createElement('span');
      name.className = 'name';
      name.textContent = d[2];
      var acts = document.createElement('div');
      acts.className = 'acts';
      var on = fav.indexOf(d[1]) !== -1;
      acts.appendChild(button('+', 'เพิ่มลงตะกร้า ' + d[2], function () {
        get('ec-basket').value += d[1];
        say('เพิ่มลงตะกร้าแล้ว');
      }));
      acts.appendChild(button(on ? '★' : '☆', 'รายการโปรด ' + d[2], function () {
        fav = on ? fav.filter(function (x) { return x !== d[1]; }) : fav.concat(d[1]);
        save('ec-fav', fav);
        render();
      }));
      card.append(sym, name, acts);
      list.appendChild(card);
    });
  }
  tabs.forEach(function (t) {
    var b = button(t[1], t[1], function () {
      tab = t[0];
      Array.prototype.forEach.call(get('ec-tabs').children, function (x) { x.setAttribute('aria-pressed', String(x === b)); });
      render();
    });
    b.setAttribute('aria-pressed', String(t[0] === tab));
    get('ec-tabs').appendChild(b);
  });
  get('ec-q').addEventListener('input', render);
  get('ec-copyall').addEventListener('click', function () { copy(get('ec-basket').value); });
  get('ec-clear').addEventListener('click', function () { get('ec-basket').value = ''; say('ล้างตะกร้าแล้ว'); });
  get('ec-rand').addEventListener('click', function () {
    var combos = data.filter(function (d) { return d[0] === 'c'; });
    var pick = combos[Math.floor(Math.random() * combos.length)];
    get('ec-basket').value = pick[1];
    say('ได้ชุด "' + pick[2] + '" อยู่ในตะกร้าแล้ว');
  });
  render();
}());
</script>

## วิธีใช้งาน

1. พิมพ์คำค้น หรือเลือกหมวดที่ต้องการ
2. แตะอีโมจิเพื่อคัดลอกทันที แล้วนำไปวางในแชทหรือโพสต์
3. กด + เพื่อรวมหลายรายการในตะกร้า แล้วกด "คัดลอกทั้งหมด"
4. กด ☆ เพื่อเก็บรายการโปรด ซึ่งจะบันทึกไว้ในเบราว์เซอร์เครื่องนี้

## คำศัพท์ที่ควรรู้

- **อีโมจิ (Emoji):** ภาพไอคอนขนาดเล็กที่ใช้สื่ออารมณ์หรือสิ่งของ เช่น 😎
- **อีโมติคอน (Emoticon):** หน้าแสดงอารมณ์ที่สร้างจากตัวอักษร เช่น :-)
- **คาโอโมจิ (Kaomoji):** อีโมติคอนสไตล์ญี่ปุ่นที่อ่านได้โดยไม่ต้องเอียงหัว เช่น (⌐■_■)
- **สัญลักษณ์ (Symbol):** อักขระพิเศษ เช่น ★ หรือ ⚡
- **ชุดคอมโบ (Combo):** อีโมจิหลายตัวที่เรียงต่อกันเพื่อสื่ออารมณ์เดียว เช่น 🔥💯
- **คลิปบอร์ด (Clipboard):** พื้นที่พักข้อความที่คัดลอกไว้ก่อนนำไปวาง

อีโมจิอาจแสดงผลต่างกันตามอุปกรณ์และแอปที่ใช้