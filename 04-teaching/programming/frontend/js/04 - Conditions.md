---
tags: [javascript, kurs/3-modul, dars/4]
aliases: [JS shartlar, Conditions, if else, JS dars 4]
modul: 3-modul JavaScript Fundamentals
dars: 4
oy: 3
holat: o'rganilmoqda
---

# Conditions (Shartlar)

> [!abstract] Dars maqsadi
> Dastur qarorlarini shartga qarab boshqarish: `if`, `else`, `switch`, ternary operator va mantiqiy operatorlar.

## Nazariya

### `if` va `else`

```javascript
let ball = 85;

if (ball >= 90) {
  console.log("A");
} else if (ball >= 70) {
  console.log("B");
} else {
  console.log("C");
}
// B
```

Shart `true` yoki `false` bo'lishi shart emas — truthy/falsy qiymatlar ham ishlaydi (qarang: [[03 - Data types]]).

```javascript
let ism = "";
if (ism) {
  console.log("Salom, " + ism);
} else {
  console.log("Ism kiritilmagan"); // bu ishlaydi
}
```

### Taqqoslash operatorlari

| Operator             | Ma'nosi               | Misol                 |
| -------------------- | --------------------- | --------------------- |
| **===**              | Teng (tur bilan)      | `5 === "5"` → `false` |
| **!==**              | Teng emas (tur bilan) | `5 !== "5"` → `true`  |
| `>`, `<`, `>=`, `<=` | Solishtirish          | `10 > 3` → `true`     |

> [!danger] Doim **===** ishlating
> **==** turlarni avtomatik almashtiradi va kutilmagan natija beradi: `0 == ""` → `true`, `0 == "0"` → `true`. **===** esa faqat tur va qiymat bir xil bo'lsa `true` qaytaradi.

### Mantiqiy operatorlar

```javascript
let yosh = 20;
let ruxsat = true;

if (yosh >= 18 && ruxsat) {   // VA (AND)
  console.log("Kirish mumkin");
}

if (yosh < 18 || !ruxsat) {   // YOKI (OR) va EMAS (NOT)
  console.log("Kirish yo'q");
}
```

**Short-circuit:** `&&` birinchi `false` da to'xtaydi, `||` birinchi `true` da to'xtaydi.

```javascript
const user = null;
console.log(user && user.ism); // null (user.ism o'qilmaydi)
```

### Default qiymat: `||` va `??`

```javascript
let qiymat = 0;
console.log(qiymat || 10); // 10 ❗ (0 falsy)
console.log(qiymat ?? 10); // 0  ✅ (faqat null/undefined uchun)
```

> [!tip] Qoida
> Agar `0`, `""` yoki `false` ham to'g'ri qiymat bo'lsa, `??` ishlating.

### Ternary operator

Qisqa `if...else`:

```javascript
let yosh = 17;
let holat = yosh >= 18 ? "Katta" : "Voyaga yetmagan";
console.log(holat); // Voyaga yetmagan
```

> [!warning] Haddan oshirmang
> Ichma-ich ternary kodni o'qishni qiyinlashtiradi. Murakkab holatlarda oddiy `if` yaxshiroq.

### `switch`

Ko'p variantli tanlovlar uchun:

```javascript
let kun = "dushanba";

switch (kun) {
  case "shanba":
  case "yakshanba":
    console.log("Dam olish kuni");
    break;
  case "dushanba":
    console.log("Ish haftasi boshi");
    break;
  default:
    console.log("Oddiy ish kuni");
}
```

> [!note] `break` nima uchun?
> `break` bo'lmasa, keyingi `case` lar ham ishlaydi (fall-through). Bu odatda xato.

## Amaliyot

- [ ] Ball asosida `A`, `B`, `C`, `D`, `F` baholarini chiqaradigan `if...else if` yozing
- [ ] `5 == "5"` va `5 === "5"` natijalarini solishtiring va sababini izohlang
- [ ] Foydalanuvchi yoshi 18 dan katta va ro'yxatdan o'tgan bo'lsa, "Xush kelibsiz" chiqaring
- [ ] `0 || 100` va `0 ?? 100` natijalarini oldindan taxmin qilib tekshiring
- [ ] Hafta kunini `switch` bilan aniqlang
- [ ] Yuqoridagi `if` ni ternary bilan qayta yozing

## Xulosa

- `if / else if / else` — asosiy shartli tuzilma
- `===` — har doim ishlating
- `&&`, `||`, `!` — mantiqiy birlashtirish
- `??` — `null/undefined` uchun default
- Ternary — qisqa shartlar uchun, `switch` — ko'p variant uchun

## Savollar

- [ ] `||` va `??` qachon natijada farq qiladi?
- [ ] Qaysi holatda `switch` `if...else` dan qulayroq?

## Bog'liq

- Oldingi dars: [[03 - Data types]]
- Keyingi dars: [[05 - Loops]]