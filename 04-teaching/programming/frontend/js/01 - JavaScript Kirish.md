---
tags: [javascript, kurs/3-modul, dars/1]
aliases: [JS kirish, JavaScript kirish, JS dars 1]
modul: 3-modul JavaScript Fundamentals
dars: 1
oy: 3
holat: o'rganilmoqda
---
# JavaScript kirish

> [!abstract] Dars maqsadi
> JavaScript nima ekanini, qayerda ishlashini va birinchi kodni yozishni o'rganish.

## Nazariya

### JavaScript nima?
JavaScript — veb-sahifalarni **jonli** qiluvchi dasturlash tili. Tugma bosilganda javob berish, ma'lumotlarni serverdan olish va animatsiyalar — hammasi JavaScript yordamida amalga oshadi.

Veb-sahifaning uch qatlami:

| Qatlam | Vazifasi | Til |
|---|---|---|
| Struktura | Sahifa elementlari | HTML |
| Ko'rinish | Rang, joylashuv, o'lcham | CSS |
| Xulq-atvor | Harakat, mantiq | JavaScript |

### Qayerda ishlaydi?
- **Brauzer** — Chrome, Firefox, Safari va boshqalar ichida. Batafsil: [[09 - DOM|DOM manipulyatsiya]]
- **Node.js** — brauzerdan tashqarida, serverda ishlaydi
- **Mobil va desktop ilovalar** — React Native, Electron kabi freymvorklar orqali

> [!tip] Eslab qoling
> Java va JavaScript — **turli tillar**. Ismi o'xshash, lekin ularning bog'liqligi yo'q.

### Birinchi kod: HTML ichiga ulash

JavaScript kodini HTML ichida `<script>` tegi orqali ulaymiz:

```html
<!DOCTYPE html>
<html lang="uz">
<head>
  <meta charset="UTF-8">
  <title>Mening birinchi JS sahifam</title>
</head>
<body>
  <h1>Salom!</h1>

  <script>
    alert("Salom, dunyo!");
  </script>
</body>
</html>
```

Tashqi fayl sifatida ulash (amaliyotda tavsiya etiladi):

```html
<script src="app.js"></script>
```

> [!note] Joylashuv haqida
> `<script>` tegini `</body>` dan oldin yozish tavsiya etiladi. Shunda HTML elementlari avval yuklanadi.

### Console

Brauzerda kodni sinash uchun **Developer Tools → Console** (`F12` yoki `Ctrl+Shift+J`) dan foydalanamiz:

```javascript
console.log("Salom, dunyo!");
```

`console.log()` — natijani konsolga chiqaradi. Dasturchilar eng ko'p ishlatadigan buyruqlardan biri.

### Sintaksis asoslari

**Izohlar:**

```javascript
// Bu bir qatorli izoh

/*
  Bu ko'p qatorli izoh
*/
```

**Statement va nuqtali vergul:**

```javascript
console.log("Birinchi");
console.log("Ikkinchi");
```

**Katta-kichik harf farqi (case-sensitive):**

```javascript
console.log("ok");   // ishlaydi
Console.log("ok");   // ❌ xato: Console aniqlanmagan
```

**Matn qo'shtirnoqda yoziladi:**

```javascript
"matn"   // ✅
'matn'   // ✅
`matn`   // ✅ (shablon literal, keyingi darslarda)
```

## Amaliyot

- [ ] Yangi `index.html` yarating va `<script>` ichida `alert("Salom")` yozing
- [ ] Konsolda `console.log` bilan o'zingizning ismingizni chiqaring
- [ ] Ikkita `console.log` yozing va ularni `//` bilan izohga oling
- [ ] Tashqi `app.js` fayl yarating va uni HTML ga ulang
- [ ] Ataylab xato kiriting (`Console.log`) va xato xabarini o'qing

## Xulosa

- JavaScript sahifaga **xulq-atvor** qo'shadi
- Kod brauzer yoki Node.js da ishlaydi
- `<script>` tegi orqali HTML ga ulanadi
- `console.log()` — asosiy debug vositasi

## Savollar

- [ ] Nega `<script>` ni `</body>` oldida yozamiz?
- [ ] Tashqi fayl va ichki script o'rtasida qanday farq bor?

## Bog'liq

- Keyingi dars: [[02 - Variables]]
- Oldingi modul: [[04-teaching/programming/frontend/css/00 - Index|00 - Index]]