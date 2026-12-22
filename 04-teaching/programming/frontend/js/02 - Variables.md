---
tags: [javascript, kurs/3-modul, dars/2]
aliases: [JS o'zgaruvchilar, Variables, var let const, JS dars 2]
modul: 3-modul JavaScript Fundamentals
dars: 2
oy: 3
holat: o'rganilmoqda
---

# Variables (O'zgaruvchilar)

> [!abstract] Dars maqsadi
> Ma'lumotni saqlash uchun o'zgaruvchilar yaratish, ularning farqlarini (`var`, `let`, `const`) tushunish.

## Nazariya

### O'zgaruvchi nima?
O'zgaruvchi — ma'lumotni xotirada saqlaydigan **nomlangan joy**. Ma'lumot o'zgarishi mumkin, nomi esa o'zgarmaydi.

```javascript
let ism = "Ali";
console.log(ism); // Ali
```

### `var`, `let`, `const`

| Kalit so'z | Qayta e'lon | Qayta tayinlash | Scope | Holat |
|---|---|---|---|---|
| `var` | ✅ | ✅ | Function | ❌ eskirgan |
| `let` | ❌ | ✅ | Block | ✅ tavsiya etiladi |
| `const` | ❌ | ❌ | Block | ✅ tavsiya etiladi |

**`let` — qiymati o'zgarishi mumkin:**

```javascript
let yosh = 20;
yosh = 21;       // ✅
console.log(yosh); // 21
```

**`const` — qayta tayinlab bo'lmaydi:**

```javascript
const PI = 3.14;
PI = 3;          // ❌ TypeError: Assignment to constant variable.
```

> [!note] Muhim
> `const` ob'ekt va massivlarning **ichki qiymatlarini** o'zgartirishga to'sqinlik qilmaydi. Bu haqida [[08 - Objects]] va [[07 - Arrays]] darslarida batafsil o'tamiz.

```javascript
const foydalanuvchi = { ism: "Ali" };
foydalanuvchi.ism = "Vali"; // ✅ ishlaydi
foydalanuvchi = {};         // ❌ xato
```

**`var` — eski usul:**

```javascript
var x = 1;
var x = 2; // ✅ qayta e'lon mumkin (xavfli!)
```

> [!warning] Nega `var` ishlatmaymiz?
> `var` funksiya scope iga ega va blok ichida ham "sizib chiqadi". Bu kutilmagan xatolarga olib keladi. Zamonaviy kodda `let` va `const` ishlatiladi.

### Scope (ko'rinish doirasi)

```javascript
if (true) {
  let blokIchida = "Men faqat shu yerdaman";
  var hammayerda = "Men tashqarida ham ko'rinaman";
}

console.log(hammayerda);   // ✅ "Men tashqarida ham ko'rinaman"
console.log(blokIchida);   // ❌ ReferenceError
```

### Nomlash qoidalari

**Ruxsat etilgan:**
- Harf, raqam, `_` va `$`
- Raqam bilan boshlanmaydi

```javascript
let ism1 = "Ali";     // ✅
let _ichki = 10;      // ✅
let $narx = 50000;    // ✅
let 1ism = "Ali";     // ❌ raqam bilan boshlanmaydi
let ism-familiya;     // ❌ tire ruxsat etilmagan
```

**Tavsiya etilgan uslub — `camelCase`:**

```javascript
let foydalanuvchiIsmi = "Ali";  // ✅
let user_name = "Ali";          // ⚠️ JS da kamdan-kam ishlatiladi
```

> [!tip] Zaxira so'zlar
> `let`, `const`, `function`, `class`, `return` kabi kalit so'zlarni o'zgaruvchi nomi sifatida ishlatib bo'lmaydi.

### Hoisting va TDZ (qisqacha)

```javascript
console.log(a); // undefined (var ko'tariladi)
var a = 5;

console.log(b); // ❌ ReferenceError (TDZ)
let b = 5;
```

`let` va `const` ham e'lon qilinadi, lekin e'lon qatorigacha **vaqtinchalik o'lik zonada** (TDZ) bo'ladi.

## Amaliyot

- [ ] `let` bilan o'zingizning ismingizni saqlang va konsolga chiqaring
- [ ] `const` bilan `PI` yarating, keyin uni qayta tayinlashga urinib ko'ring
- [ ] Ikki o'zgaruvchi yarating va ularning qiymatini almashtiring
- [ ] `if` blokida `let` o'zgaruvchi yarating va tashqarida chaqirib, xatoni ko'ring
- [ ] Quyidagi nomlardan qaysi biri to'g'ri: `my-name`, `myName`, `2name`, `_name`?

## Xulosa

- O'zgaruvchi — ma'lumot uchun nomlangan xotira joyi
- `const` — default tanlov; qayta tayinlash kerak bo'lsa `let`
- `var` — eskirgan, ishlatmang
- Nomlar `camelCase` da yoziladi

## Savollar

- [ ] `let` va `const` ni qachon farqlash kerak?
- [ ] Block scope nima uchun muhim?

## Bog'liq

- Oldingi dars: [[01 - JavaScript Kirish]]
- Keyingi dars: [[03 - Data Types]]]