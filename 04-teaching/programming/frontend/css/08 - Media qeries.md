---
title: 11. Media queries
module: 1-modul — HTML & CSS (1-oy)
lesson: 11
tags:
  - css
  - kurs/modul-1
  - media-queries
  - responsive
aliases:
  - Media Queries
  - Media so'rovlar
---
# 11. Media queries

> [!info] Dars maqsadi
> Ushbu darsda `@media` qoidasi yordamida ekran o'lchamiga, qurilma xususiyatlariga va foydalanuvchi sozlamalariga qarab turli CSS uslublarini qo'llashni o'rganamiz. Breakpoint (chegara nuqtasi) tushunchasini va amaliy misollarni ko'rib chiqamiz.

> [!abstract] Oldingi darslar bilan bog'liqlik
> [[10. Responsiv dizayn]] mavzusidagi viewport va moslashuvchan birliklar, [[Flexbox]] va [[Grid]] bu dars uchun asos bo'ladi.

---

## 1. Media query nima?

**Media query** — CSS qoidasi bo'lib, ma'lum shart bajarilganda (masalan, ekran kengligi `768px` dan katta bo'lsa) uslublarni qo'llaydi.

```css
@media (shart) {
  /* shart bajarilganda ishlaydigan CSS */
}
```

> [!example] Hayotiy misol
> Telefonda menyu tugmalar ustma-ust turadi, kompyuterda esa menyu gorizontal qatorda joylashadi. Bu o'zgarishni media query orqali boshqarish mumkin.

> [!warning] Muammo
> Media query bo'lmasa, bitta uslub barcha ekranlarga bir xil qo'llanadi. Natijada telefonda kontent juda tor yoki kompyuterda juda keng ko'rinishi mumkin.

---

## 2. Breakpoint (chegara nuqtasi) tushunchasi

**Breakpoint** — dizayn o'zgaradigan ekran kengligi qiymati. Eng ko'p ishlatiladigan standart qiymatlar:

| Qurilma | Taxminiy kenglik | Breakpoint misoli |
|---|---|---|
| Telefon (kichik) | `320px – 480px` | Asosiy uslub (breakpointsiz) |
| Telefon (katta) / kichik planshet | `576px` | `@media (min-width: 576px)` |
| Planshet | `768px` | `@media (min-width: 768px)` |
| Noutbuk | `1024px` | `@media (min-width: 1024px)` |
| Katta ekran | `1280px` va undan katta | `@media (min-width: 1280px)` |

> [!tip] Muhim qoida
> Breakpoint qiymatlarini qurilma modeliga emas, **kontent qachon buzilishiga** qarab tanlang. Matn yoki kartochka noqulay ko'rina boshlagan kenglik — breakpoint kerak bo'lgan joy.

---

## 3. min-width va max-width

Ikki asosiy yo'nalish bor:

```css
/* 1. min-width: ekran shu kenglikdan KATTA yoki TENG bo'lsa */
@media (min-width: 768px) {
  .menu {
    flex-direction: row;
  }
}

/* 2. max-width: ekran shu kenglikdan KICHIK yoki TENG bo'lsa */
@media (max-width: 767px) {
  .menu {
    flex-direction: column;
  }
}
```

> [!note] Qaysi birini tanlash kerak?
> - **`min-width`** — mobile-first yondashuv uchun (tavsiya etiladi).
> - **`max-width`** — desktop-first yondashuv uchun.
> Ikkala usul ham ishlaydi, lekin bitta loyihada izchil bitta usulni tanlash yaxshiroq.

---

## 4. Mobile-first yondashuv

Avval telefon uchun asosiy uslub yoziladi, keyin katta ekranlar uchun `min-width` bilan qo'shimchalar qo'shiladi.

```css
/* Asosiy uslub: telefon */
.container {
  width: 90%;
  margin: 0 auto;
}

.title {
  font-size: 1.5rem;
}

/* Planshet: 768px dan katta */
@media (min-width: 768px) {
  .container {
    width: 80%;
  }

  .title {
    font-size: 2rem;
  }
}

/* Noutbuk: 1024px dan katta */
@media (min-width: 1024px) {
  .container {
    max-width: 1100px;
  }

  .title {
    font-size: 2.5rem;
  }
}
```

> [!tip] Nega bu usul yaxshi?
> Telefon uchun yozilgan kod sodda va yengil bo'ladi. Katta ekranlarda esa faqat o'zgaradigan qismlar yoziladi, bu ortiqcha kodni kamaytiradi.

---

## 5. Mantiqiy operatorlar

Bir nechta shartni birlashtirish mumkin.

```css
/* AND: ikkala shart ham bajarilishi kerak */
@media (min-width: 768px) and (max-width: 1023px) {
  .box {
    background: lightblue;
  }
}

/* OR (vergul): kamida bitta shart bajarilsa */
@media (max-width: 480px), (orientation: landscape) {
  .box {
    border: 2px solid red;
  }
}

/* NOT: shart bajarilmasa */
@media not all and (min-width: 768px) {
  .box {
    font-size: 14px;
  }
}
```

> [!note] Eslatma
> `not` va `only` kalit so'zlari ko'pincha kamroq ishlatiladi. Ularni tushunish muhim, lekin kundalik amaliyotda `min-width`, `max-width` va `and` yetarli bo'ladi.

---

## 6. Boshqa media xususiyatlari

Kenglikdan tashqari boshqa xususiyatlar ham bor:

```css
/* Ekran yo'nalishi */
@media (orientation: landscape) {
  .gallery {
    grid-template-columns: repeat(3, 1fr);
  }
}

/* Qorong'i rejim: foydalanuvchi tizim sozlamasi */
@media (prefers-color-scheme: dark) {
  body {
    background: #121212;
    color: #f5f5f5;
  }
}

/* Sichqoncha bilan ishlash qobiliyati (hover) */
@media (hover: hover) {
  .button:hover {
    background: #0056b3;
  }
}

/* Chop etish uchun */
@media print {
  nav,
  footer {
    display: none;
  }
}
```

> [!warning] Diqqat
> `hover` xususiyati sensorli ekranlarda (telefon) ishlamasligi mumkin. Shu sababli hover effektlarini `@media (hover: hover)` ichiga yozish yaxshi amaliyot hisoblanadi.

---

## 7. Umumiy misol: navigatsiya menyusi

```html
<nav class="nav">
  <a href="#">Bosh sahifa</a>
  <a href="#">Kurslar</a>
  <a href="#">Aloqa</a>
</nav>
```

```css
/* Telefon: linklar ustma-ust */
.nav {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

/* 768px dan katta: linklar yonma-yon */
@media (min-width: 768px) {
  .nav {
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
  }
}
```

> [!tip] Kod qanday ishlaydi?
> Telefonda menyu ustma-ust turadi. Ekran `768px` ga yetganda `@media` ishga tushadi va menyu gorizontal qatorga aylanadi.

---

## 8. Amaliy mashq

> [!question] Topshiriq 1
> Sahifangizdagi sarlavha (`h1`) uchun uch xil `font-size` yozing: telefonda `1.5rem`, `768px` dan katta ekranda `2rem`, `1024px` dan katta ekranda `2.5rem`.

> [!question] Topshiriq 2
> Uchta kartochkali blokni yozing: telefonda ustma-ust, `768px` dan katta ekranda yonma-yon (`flex-direction: row`).

> [!question] Topshiriq 3
> `prefers-color-scheme: dark` yordamida qorong'i rejim uslubini qo'shing: fon `#121212`, matn `#f5f5f5`.

> [!question] Topshiriq 4 (qo'shimcha)
> `@media print` yordamida sahifani chop etishda `nav` va `footer` elementlarini yashiring. Chop etish oynasini ochib (`Ctrl+P`) natijani tekshiring.

---

## 9. Xulosa

> [!summary] Asosiy xulosalar
> - Media query — ma'lum shartga qarab CSS qo'llaydigan qoida.
> - Breakpoint — dizayn o'zgaradigan ekran kengligi, kontent ehtiyojiga qarab tanlanadi.
> - `min-width` bilan mobile-first yondashuv tavsiya etiladi.
> - `and`, vergul (`,`) yordamida bir nechta shartlarni birlashtirish mumkin.
> - `prefers-color-scheme`, `orientation`, `hover`, `print` kabi xususiyatlar ham mavjud.

---

## 10. Takrorlash savollari

1. Media query nima va u qanday tuzilgan?
2. `min-width` va `max-width` o'rtasidagi farq nimada?
3. Breakpoint qiymatini qanday asosda tanlash kerak?
4. Mobile-first yondashuvda nega `min-width` ishlatiladi?
5. `prefers-color-scheme` nima uchun foydali?

---

## Keyingi dars

> [!arrow] Keyingi mavzu
> [[12. Mini loyiha (Landing page)]]

#css #kurs/modul-1 #media-queries #responsive