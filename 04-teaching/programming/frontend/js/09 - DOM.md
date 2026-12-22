---
tags: [javascript, kurs/3-modul, dars/9]
aliases: [DOM, JS DOM, DOM manipulyatsiya, JS dars 9]
modul: 3-modul JavaScript Fundamentals
dars: 9
oy: 3
holat: o'rganilmoqda
---

# DOM manipulyatsiya

> [!abstract] Dars maqsadi
> JavaScript orqali HTML elementlarini topish, matnini, klassini, uslubini o'zgartirish va yangi elementlar qo'shish.

## Nazariya

### DOM nima?

**DOM** (Document Object Model) — brauzer HTML sahifani ob'ektlar daraxti ko'rinishida tasvirlaydi. JavaScript shu daraxtni o'zgartirib, sahifani jonlantiradi.

```
document
└── html
    └── body
        ├── h1
        └── button
```

Asosiy ob'ekt — `document`. Undan boshlab elementlarni topamiz.

### Elementlarni topish

```html
<h1 id="sarlavha">Salom</h1>
<p class="matn">Birinchi paragraf</p>
<p class="matn">Ikkinchi paragraf</p>
```

```javascript
const sarlavha = document.getElementById("sarlavha");
const birinchi = document.querySelector(".matn");      // birinchisi
const barchasi = document.querySelectorAll(".matn");   // NodeList
const barcha2 = document.getElementsByTagName("p");     // HTMLCollection
```

> [!tip] Qaysi birini ishlatish?
> `querySelector` / `querySelectorAll` — CSS selector bilan ishlaydi va eng universal. Zamonaviy kodda ko'pincha shularni ishlating.

> [!note] Skript joylashuvi
> Elementlarni topishdan oldin HTML yuklangan bo'lishi kerak. Shuning uchun `<script>` ni `</body>` oldida yozing (qarang: [[01 - JS kirish]]).

### Matnni o'zgartirish

```javascript
sarlavha.textContent = "Yangi sarlavha";  // ✅ xavfsiz
```

`innerHTML` ham bor, lekin ehtiyot bo'ling:

```javascript
sarlavha.innerHTML = "<b>Qalin</b>";      // HTML teglarini qo'shadi
```

> [!danger] XSS xavfi
> Foydalanuvchi kiritgan matnni `innerHTML` ga qo'ymang — zararli kod ishlab ketishi mumkin. Oddiy matn uchun doim `textContent` ishlating.

### Klasslar bilan ishlash

```javascript
const karta = document.querySelector(".karta");

karta.classList.add("faol");
karta.classList.remove("eski");
karta.classList.toggle("yopiq");   // bor bo'lsa o'chiradi, yo'q bo'lsa qo'shadi
console.log(karta.classList.contains("faol")); // true
```

> [!tip] Stil uchun klass
> Rangni `style` orqali emas, CSS klass orqali o'zgartirish tavsiya etiladi — kod toza bo'ladi.

### Atributlar va uslublar

```javascript
const rasm = document.querySelector("img");

rasm.setAttribute("alt", "Logotip");
console.log(rasm.getAttribute("src"));

sarlavha.style.color = "red";
sarlavha.style.fontSize = "32px";  // camelCase: font-size → fontSize
```

### Yangi element yaratish va qo'shish

```javascript
const ro'yxat = document.querySelector("ul");

const yangi = document.createElement("li");
yangi.textContent = "Yangi element";

ro'yxat.appendChild(yangi);   // oxiriga qo'shadi
```

> [!note] Nomlash
> `ro'yxat` kabi o'zbekcha belgilar (apostrof) o'zgaruvchi nomida ishlamaydi. Amalda `royxat` yoki `ruyxat` kabi nom ishlating.

Qo'shish va o'chirish:

```javascript
const eski = document.querySelector("li");
eski.remove();                 // elementni o'chiradi
```

### Element yaratib, ro'yxatga qo'shish (to'liq misol)

```javascript
const royxat = document.querySelector("ul");
const mevalar = ["olma", "nok", "uzum"];

mevalar.forEach((meva) => {
  const li = document.createElement("li");
  li.textContent = meva;
  royxat.appendChild(li);
});
```

## Amaliyot

- [ ] `<h1>` ni `getElementById` bilan topib, matnini JavaScript orqali o'zgartiring
- [ ] `querySelectorAll` bilan barcha `.matn` paragraflarini topib, rangini o'zgartiring
- [ ] Tugma bosilganda `classList.toggle` bilan elementni yashirish/ko'rsatish mantiqini yozing (hozircha tugma bosilishini qo'lda chaqiring)
- [ ] `createElement` bilan 5 ta `<li>` yaratib, `<ul>` ga qo'shing
- [ ] `innerHTML` va `textContent` ga `<b>test</b>` yozib, natijani solishtiring
- [ ] `element.remove()` bilan ro'yxatdan bitta elementni o'chiring

## Xulosa

- DOM — HTML ning JavaScript uchun ob'ektlar daraxti
- `querySelector` — eng universal elementni topish usuli
- `textContent` — xavfsiz matn o'zgartirish
- `classList` — klass qo'shish, o'chirish, almashtirish
- `createElement` + `appendChild` — yangi element qo'shish
- Foydalanuvchi matni uchun `innerHTML` emas, `textContent`

## Savollar

- [ ] `querySelector` va `getElementById` o'rtasida qanday farq bor?
- [ ] Nega `style` o'rniga klass ishlatish yaxshiroq?

## Bog'liq

- Oldingi dars: [[08 - Objects]]
- Keyingi dars: [[10 - Events]]
- Asosiy kirish: [[01 - JS kirish]]
- Massiv metodlari: [[07 - Arrays]]