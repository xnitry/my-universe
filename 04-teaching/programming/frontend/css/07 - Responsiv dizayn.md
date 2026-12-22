---
title: 10. Responsiv dizayn
module: 1-modul — HTML & CSS (1-oy)
lesson: 10
tags:
  - css
  - kurs/modul-1
  - responsive
  - viewport
aliases:
  - Responsive Design
  - Responsiv dizayn
---

# 10. Responsiv dizayn

> [!info] Dars maqsadi
> Ushbu darsda sahifaning turli ekran o'lchamlarida (telefon, planshet, noutbuk) to'g'ri ko'rinishini ta'minlashni o'rganamiz. Responsiv dizaynning asosiy g'oyalari, `viewport` meta tegi va foiz/`max-width` kabi birliklarni ko'rib chiqamiz.

> [!abstract] Oldingi darslar bilan bog'liqlik
> [[Box model]], [[Flexbox]], [[Grid]] va [[9. CSS Reset & Normalize]] mavzulari bu dars uchun asos bo'ladi.

---

## 1. Responsiv dizayn nima?

**Responsiv dizayn** — bitta sahifa turli qurilmalarda, turli ekran kengliklarida qulay va to'g'ri ko'rinishda bo'lishi g'oyasidir. Sahifa ekran o'lchamiga qarab o'zini moslashtiradi.

> [!example] Hayotiy misol
> Telegram kanalini telefonda ochganingizda matn ekran kengligiga moslashadi. Xuddi shu kanalni kompyuterda ochsangiz, kontent kengroq joylashadi. Bu responsiv dizaynga misol.

> [!warning] Muammo
> Responsiv dizayn bo'lmasa, sahifa telefonda gorizontal scroll (yon tomonga surish) hosil qiladi yoki matn juda kichik ko'rinadi.

---

## 2. Viewport meta tegi

Mobil brauzerlar sahifani odatda desktop kengligida (`980px` atrofida) ko'rsatadi va keyin uni kichraytiradi. Buning oldini olish uchun `<head>` ichiga **viewport** meta tegini qo'yamiz.

```html
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Responsiv sahifa</title>
</head>
```

> [!note] Parametrlar nimani anglatadi?
> - `width=device-width` — sahifa kengligi qurilma ekrani kengligiga teng bo'ladi.
> - `initial-scale=1.0` — sahifa boshida masshtab 100% bo'ladi.

> [!warning] Eng ko'p uchraydigan xato
> Viewport tegini unutish. Bu holda media queries ishlamaydi va telefonda sahifa "kichraygan" ko'rinadi. Har doim `<head>` ga shu tegni qo'shing.

---

## 3. Moslashuvchan birliklar

Responsiv dizaynda `px` ga kamroq tayanamiz, chunki `px` qat'iy o'lcham hisoblanadi.

| Birlik | Nimaga asoslanadi | Qachon ishlatiladi |
|---|---|---|
| `px` | Qat'iy piksel | Chegara (border), kichik detallar |
| `%` | Ota elementning kengligi | Konteyner kengligi |
| `em` | Ota elementning `font-size` | Padding, margin (matnga nisbatan) |
| `rem` | `<html>` ning `font-size` | Umumiy o'lchamlar, shriftlar |
| `vw` / `vh` | Ekran kengligi / balandligi (1% = 1vw) | Hero bo'lim, to'liq ekran |

```css
.container {
  width: 90%;          /* ota elementning 90% i */
  max-width: 1100px;   /* katta ekranlarda chegara */
  margin: 0 auto;      /* markazga joylashtirish */
}

h1 {
  font-size: 2.5rem;   /* 40px (agar html font-size 16px bo'lsa) */
}
```

> [!tip] `max-width` ning kuchi
> `width: 100%` o'rniga `width: 90%` + `max-width: 1100px` ishlatish sahifani ham kichik, ham katta ekranlarda chiroyli qiladi.

---

## 4. Rasmlarni moslashtirish

Rasm konteynerdan chiqib ketmasligi uchun:

```css
img {
  max-width: 100%;   /* rasm konteynerdan katta bo'lmasin */
  height: auto;      /* nisbat (proporsiya) saqlansin */
  display: block;
}
```

> [!note] Eslatma
> Reset faylida (`9. CSS Reset & Normalize`) `img` uchun `max-width: 100%` ni allaqachon yozgan bo'lsangiz, bu qoida qayta takrorlanmasligi kerak. Shu sababli reset va responsiv qoidalarni bir joyda, aniq tartibda yozish muhim.

---

## 5. Mobil-birinchi (Mobile-first) yondashuv

Ikki asosiy yondashuv bor:

1. **Desktop-first** — avval katta ekran uchun yozib, keyin kichik ekranlar uchun `max-width` bilan o'zgartirish.
2. **Mobile-first** — avval telefon uchun asosiy uslub, keyin katta ekranlar uchun `min-width` bilan qo'shimcha qoidalar.

Zamonaviy amaliyotda **mobile-first** tavsiya etiladi, chunki u toza va kam kodli bo'ladi.

> [!question] Nega mobile-first?
> Telefonda ishlaydigan oddiy uslub ko'pincha kompyuterda ham yaxshi ishlaydi. Katta ekranlar uchun esa faqat kerakli qo'shimchalarni yozasiz.

---

## 6. Umumiy misol: moslashuvchan kartochkalar

```html
<div class="cards">
  <div class="card">Kartochka 1</div>
  <div class="card">Kartochka 2</div>
  <div class="card">Kartochka 3</div>
</div>
```

```css
/* Mobile-first: avval telefon uchun */
.cards {
  display: flex;
  flex-direction: column;   /* kartochkalar ustma-ust */
  gap: 16px;
  width: 90%;
  max-width: 1100px;
  margin: 0 auto;
}

.card {
  padding: 1rem;
  background: #f2f2f2;
  border-radius: 8px;
}

/* Planshet va undan katta ekranlar uchun */
@media (min-width: 768px) {
  .cards {
    flex-direction: row;    /* yonma-yon joylashadi */
  }

  .card {
    flex: 1;                /* teng kenglikda */
  }
}
```

> [!tip] Kod qanday ishlaydi?
> - Telefonda kartochkalar **ustma-ust** turadi (`column`).
> - Ekran `768px` dan katta bo'lsa, media query ishga tushadi va kartochkalar **yonma-yon** (`row`) joylashadi.
> - `flex: 1` har bir kartochkaga teng joy beradi.

---

## 7. Amaliy mashq

> [!question] Topshiriq 1
> Mavjud HTML sahifangizga `viewport` meta tegini qo'shing va telefon ko'rinishida (DevTools → Device Toolbar) sahifani tekshiring.

> [!question] Topshiriq 2
> Sarlavha (`h1`) uchun `font-size` ni `px` dan `rem` ga o'tkazing. Brauzer sozlamalarida shrift o'lchamini o'zgartirib, natijani kuzating.

> [!question] Topshiriq 3
> `.container` yaratib, uning kengligini `90%`, `max-width` ni `1100px` qiling. Ekranni torаytiring va kengaytiring, natijani solishtiring.

> [!question] Topshiriq 4 (qo'shimcha)
> Uchta kartochkali blokni mobile-first usulida yozing: telefonda ustma-ust, `768px` dan katta ekranda yonma-yon.

---

## 8. Xulosa

> [!summary] Asosiy xulosalar
> - Responsiv dizayn — sahifaning turli ekranlarda to'g'ri ko'rinishi.
> - `<meta name="viewport">` tegi majburiy.
> - `px` o'rniga `%`, `rem`, `vw` kabi moslashuvchan birliklardan foydalaning.
> - `max-width` bilan kontentni juda katta ekranda cho'zilishdan saqlang.
> - Mobile-first yondashuvi zamonaviy va tavsiya etiladigan usul.

---

## 9. Takrorlash savollari

1. Viewport meta tegi nima uchun kerak va u qanday ishlaydi?
2. `px` va `rem` o'rtasidagi asosiy farq nimada?
3. `width: 90%` va `max-width: 1100px` ni birga ishlatishning foydasi nima?
4. Mobile-first yondashuv nima va nega tavsiya etiladi?

---

## Keyingi dars

> [!arrow] Keyingi mavzu
> [[11. Media queries]] → [[12. Mini loyiha (Landing page)]]

#css #kurs/modul-1 #responsive #viewport