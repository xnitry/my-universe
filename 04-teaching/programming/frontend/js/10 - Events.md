---
tags: [javascript, kurs/3-modul, dars/10]
aliases: [JS hodisalar, Events, addEventListener, JS dars 10]
modul: 3-modul JavaScript Fundamentals
dars: 10
oy: 3
holat: o'rganilmoqda
---

# Events (Hodisalar)

> [!abstract] Dars maqsadi
> Foydalanuvchi harakatlariga (klik, klaviatura, forma yuborish) javob berish: `addEventListener`, event obyekti va event delegation.

## Nazariya

### Hodisa nima?

**Event** — brauzerda sodir bo'ladigan harakat: klik, klaviatura tugmasi, sichqoncha harakati, forma yuborish, sahifa yuklanishi va h.k. JavaScript shu hodisalarga **tinglovchi** (listener) biriktirib, javob berishi mumkin.

### `addEventListener`

```javascript
const tugma = document.querySelector("#tugma");

tugma.addEventListener("click", function () {
  console.log("Tugma bosildi!");
});

// Arrow function bilan
tugma.addEventListener("click", () => {
  console.log("Yana bir usul");
});
```

Umumiy hodisa turlari:

| Hodisa | Qachon sodir bo'ladi |
|---|---|
| `click` | Elementga bosilganda |
| `input` | Input qiymati o'zgarganda |
| `submit` | Forma yuborilganda |
| `keydown` | Klaviatura tugmasi bosilganda |
| `mouseover` | Sichqoncha element ustiga kelganda |
| `DOMContentLoaded` | HTML to'liq yuklanganda |

### Event obyekti

Listener ichiga avtomatik `event` obyekti uzatiladi:

```javascript
document.querySelector("#tugma").addEventListener("click", (e) => {
  console.log(e.type);    // "click"
  console.log(e.target);  // bosilgan element
});
```

Klaviatura uchun:

```javascript
document.addEventListener("keydown", (e) => {
  console.log("Bosilgan tugma:", e.key); // "Enter", "a", "ArrowUp"...
});
```

### Input qiymatini o'qish

```html
<input id="ism" type="text">
<p id="natija"></p>
```

```javascript
const input = document.querySelector("#ism");
const natija = document.querySelector("#natija");

input.addEventListener("input", (e) => {
  natija.textContent = "Salom, " + e.target.value;
});
```

### Standart harakatni to'xtatish

Forma yuborilganda sahifa qayta yuklanadi. Buni to'xtatish uchun `preventDefault()`:

```javascript
const forma = document.querySelector("form");

forma.addEventListener("submit", (e) => {
  e.preventDefault();       // sahifa qayta yuklanmaydi
  console.log("Forma JS orqali yuborildi");
});
```

### Event bubbling

Hodisa element ichidan boshlanib, yuqoriga (ota elementlarga) ko'tariladi:

```
button  →  div  →  body  →  document
```

```javascript
document.querySelector("div").addEventListener("click", () => {
  console.log("div bosildi");
});

document.querySelector("button").addEventListener("click", (e) => {
  console.log("button bosildi");
  // e.stopPropagation(); // yuqoriga ko'tarilishni to'xtatadi
});
```

Bosilganda avval `button`, keyin `div` ishlaydi.

### Event delegation

Ko'p bolalar elementlar uchun har biriga alohida listener qo'yish o'rniga, ota elementga bitta listener qo'yamiz:

```html
<ul id="royxat">
  <li>Olma</li>
  <li>Nok</li>
  <li>Uzum</li>
</ul>
```

```javascript
document.querySelector("#royxat").addEventListener("click", (e) => {
  if (e.target.tagName === "LI") {
    e.target.classList.toggle("tanlangan");
  }
});
```

> [!tip] Nega foydali?
> Keyin qo'shilgan yangi `<li>` lar uchun ham ishlaydi. Va kodda listenerlar soni kamayadi.

### Listenerni olib tashlash

```javascript
function bosildi() {
  console.log("Bir marta bosildi");
}

tugma.addEventListener("click", bosildi);
tugma.removeEventListener("click", bosildi); // faqat nomli funksiya bilan ishlaydi
```

> [!warning] Arrow function bilan olib tashlab bo'lmaydi
> `removeEventListener` aynan shu funksiya havolasini talab qiladi. Inline arrow function havolasini saqlamasangiz, uni olib tashlay olmaysiz.

## Amaliyot

- [ ] Tugma bosilganda sahifadagi matnni o'zgartiradigan listener yozing
- [ ] Input ga yozilgan matnni real vaqtda boshqa elementda ko'rsating (`input` hodisasi)
- [ ] `keydown` bilan bosilgan tugma nomini konsolga chiqaring
- [ ] Forma yuborilganda `preventDefault()` ni qo'shing va ma'lumotni konsolga chiqaring
- [ ] Ro'yxat elementlariga event delegation orqali bosilganda rang berilishini qiling
- [ ] Bubbling ni tekshirish uchun ichki va tashqi elementga alohida listener qo'yib, tartibni kuzating

## Xulosa

- `addEventListener(hodisa, funksiya)` — tinglovchi qo'shish
- Event obyekti: `e.target`, `e.key`, `e.preventDefault()`
- Bubbling — hodisa ichkaridan tashqariga ko'tariladi
- Delegation — ota elementga bitta listener, ko'p bolalar uchun

## Savollar

- [ ] `click` va `input` hodisalari o'rtasidagi farq nima?
- [ ] Event delegation qachon ayniqsa foydali?

## Bog'liq

- Oldingi dars: [[09 - DOM manipulyatsiya]]
- Keyingi dars: [[11 - Fetch API kirish]]
- Callback: [[06 - Functions]]