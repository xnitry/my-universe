---
title: 9. CSS Reset & Normalize
module: 1-modul — HTML & CSS (1-oy)
lesson: 9
tags:
  - css
  - kurs/modul-1
  - reset
  - normalize
status: tayyorlanmoqda
aliases:
  - CSS Reset
  - Normalize.css
---

# 9. CSS Reset & Normalize

> [!info] Dars maqsadi
> Ushbu darsda brauzerlarning standart (default) uslublari nima ekanini, nega ularni tekislash kerakligini va **Reset** bilan **Normalize** o'rtasidagi farqni o'rganamiz.

---

## 1. Nega bu kerak?

Har bir brauzer (Chrome, Firefox, Safari, Edge) HTML teglariga o'zining standart uslublarini beradi. Shu sababli bir xil kod turli brauzerlarda biroz boshqacha ko'rinishi mumkin.

> [!example] Misol: standart uslublar
> - `<body>` ning atrofida odatda `8px` bo'sh joy bo'ladi
> - `<h1>` va `<p>` teglarida yuqori-pastki `margin` bor
> - `<ul>` va `<ol>` teglarida chap tomondan `padding` bor
> - `<input>` va `<button>` teglari shrift va rangni o'z holicha qo'yadi

> [!warning] Muammo
> Agar bu standart uslublarni tekshirmasdan loyiha yozsak, sahifa turli brauzerlarda bir xil ko'rinmaydi va elementlarning o'lchamlarini hisoblash qiyinlashadi.

---

## 2. Reset (Tozalash) nima?

**CSS Reset** — barcha elementlarning standart uslublarini **nolga tushirish** uchun yoziladigan CSS kodidir. Odatda universal selector `*` yordamida yoziladi.

```css
/* Eng oddiy reset */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```

> [!tip] Eslatma
> `box-sizing: border-box` ni reset ichiga qo'shish juda foydali. U `width` ga `padding` va `border` ni ham kiritadi, shu sababli o'lchamlarni hisoblash osonlashadi. Buni [[Box model]] darsida batafsil ko'rgan edik.

> [!warning] Ehtiyot bo'ling
> Reset hamma narsani nolga tushiradi, jumladan foydali standart uslublarni ham. Masalan, ro'yxat (`<ul>`) belgilari yo'qoladi, sarlavhalar (`<h1>`, `<h2>`) o'zlarining o'lchamini yo'qotadi. Ularni qayta sozlashga to'g'ri keladi.

---

## 3. Normalize nima?

[Normalize.css](https://necolas.github.io/normalize.css/8.0.1/normalize.css) — brauzerlar o'rtasidagi farqlarni **tekislaydigan** kutubxona. U reset kabi hamma narsani nolga tushirmaydi, aksincha foydali standart uslublarni saqlab qoladi va xatolarni tuzatadi.

> [!example] Normalize nimalarni qiladi?
> - Har bir brauzerda `<h1>` ning `font-size` bir xil bo'lishini ta'minlaydi
> - `<button>` va `<input>` ning shrifti bir xil bo'lishini ta'minlaydi
> - `<img>` tegi standart holatda `inline` bo'lib qolgan muammoni tuzatadi
> - Ba'zi brauzerlardagi xatoliklarni (bug) tuzatadi

---

## 4. Reset va Normalize o'rtasidagi farq

| Mezon | Reset | Normalize |
|---|---|---|
| Yondashuv | Hamma standart uslublarni o'chiradi | Brauzerlarni bir xil qiladi |
| Standart `<ul>`, `<h1>` | Yo'qoladi, qayta yoziladi | Saqlanadi |
| Hajmi | Bir necha qator CSS | Bir necha yuz qator (lekin tayyor) |
| Qachon ishlatiladi | O'zingiz uslubni to'liq nazorat qilmoqchi bo'lsangiz | Tayyor, ishonchli asos kerak bo'lsa |

---

## 5. Zamonaviy minimal reset

Amalda ko'p dasturchilar o'zlarining qisqa reset faylini yozadilar. Quyida darsda ishlatadigan minimal variant:

```css
/* 1. Barcha elementlar uchun box-sizing va standart bo'shliqlarni tozalash */
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

/* 2. Body uchun asosiy sozlamalar */
body {
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
}

/* 3. Rasm va media elementlari bloklar sifatida */
img,
picture,
video,
canvas,
svg {
  display: block;
  max-width: 100%;
}

/* 4. Forma elementlari shriftni meros qilib olsin */
input,
button,
textarea,
select {
  font: inherit;
}

/* 5. Uzun so'zlar konteynerdan chiqib ketmasin */
p,
h1,
h2,
h3,
h4,
h5,
h6 {
  overflow-wrap: break-word;
}
```

> [!note] Kod qanday ishlaydi?
> - **1-qism** — barcha elementlarning `margin`/`padding` qiymatini nolga tushiradi.
> - **2-qism** — `line-height` ni matn o'qishga qulay qiladi.
> - **3-qism** — `<img>` kabi elementlar joylashuvdagi "bo'sh joy" muammosini yo'qotadi.
> - **4-qism** — forma elementlari o'z shriftini emas, sahifaning shriftini ishlatadi.
> - **5-qism** — juda uzun so'zlar sahifani buzmasligini ta'minlaydi.

---

## 6. Normalize.css ni ulash

Normalize.css ni CDN orqali `<head>` ichiga ulash mumkin:

```html
<head>
  <meta charset="UTF-8" />
  <title>Sahifa</title>

  <!-- Normalize.css ni CDN orqali ulash -->
  <link
    rel="stylesheet"
    href="https://cdn.jsdelivr.net/npm/normalize.css@8.0.1/normalize.css"
  />

  <!-- Keyin o'zingizning CSS faylingiz -->
  <link rel="stylesheet" href="style.css" />
</head>
```

> [!tip] Tartib muhim
> Normalize faylini **doim o'zingizning CSS faylingizdan oldin** ulang. Aks holda, sizning uslublaringiz normalize tomonidan bekor qilinadi.

---

## 7. Amaliy mashq

> [!question] Topshiriq 1
> Quyidagi HTML kodni brauzerda oching. Avval reset **yozmasdan**, keyin reset **yozib** qo'shing va farqni solishtiring.
> ```html
> <body>
>   <h1>Salom, dunyo!</h1>
>   <ul>
>     <li>Birinchi element</li>
>     <li>Ikkinchi element</li>
>   </ul>
>   <p>Bu paragraf matni.</p>
> </body>
> ```

> [!question] Topshiriq 2
> `style.css` faylingizda yuqoridagi "minimal reset" ni yozing. `<body>` ga `margin` bermasdan, sahifaning chekkalarida bo'sh joy qolmasligini tekshiring.

> [!question] Topshiriq 3 (qo'shimcha)
> Normalize.css ulab, `<h1>` ning standart o'lchami qanday o'zgarganini (yoki o'zgarmaganini) kuzating va dafterga yozing.

---

## 8. Xulosa

> [!summary] Asosiy xulosalar
> - **Reset** — standart uslublarni nolga tushiradi. Nazorat to'liq sizda bo'ladi, lekin hamma narsani qayta yozish kerak bo'ladi.
> - **Normalize** — brauzerlarni bir xil qiladi va foydali standartlarni saqlaydi.
> - Ko'p loyihalarda **qisqa, o'zimizning reset** yoki **Normalize** ishlatiladi.
> - Har doim `box-sizing: border-box` ni qo'shing.

---

## 9. Takrorlash savollari

1. Brauzerlarning standart uslublari nima uchun muammo tug'diradi?
2. Reset va Normalize o'rtasidagi asosiy farq nimada?
3. Nega `box-sizing: border-box` ni reset ichiga qo'shamiz?
4. Normalize.css ni nima uchun o'zingizning CSS faylingizdan oldin ulaymiz?

---

## Keyingi dars

> [!arrow] Keyingi mavzu
> [[10. Responsiv dizayn]] → [[11. Media queries]]

#css #kurs/modul-1 #reset #normalize