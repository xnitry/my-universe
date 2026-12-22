---
tags: [javascript, kurs/3-modul, dars/5]
aliases: [JS sikllar, Loops, for while, JS dars 5]
modul: 3-modul JavaScript Fundamentals
dars: 5
oy: 3
holat: o'rganilmoqda
---

# Loops (Sikllar)

> [!abstract] Dars maqsadi
> Bir xil amalni ko'p marta bajarish uchun `for`, `while`, `do...while`, `for...of` va `for...in` sikllarini o'rganish.

## Nazariya

### Nega sikl kerak?

Har bir mehmonga alohida `console.log` yozish o'rniga, sikl bitta kod bilan ko'p marta ishlaydi:

```javascript
// Siklsiz — takrorlanadi
console.log(1);
console.log(2);
console.log(3);

// Sikl bilan
for (let i = 1; i <= 3; i++) {
  console.log(i);
}
```

### `for` sikli

Uch qismdan iborat: **boshlanish; shart; qadam**

```javascript
for (let i = 0; i < 5; i++) {
  console.log("Qadam:", i);
}
// 0, 1, 2, 3, 4
```

| Qism | Kod | Vazifasi |
|---|---|---|
| Boshlanish | `let i = 0` | Hisoblagich |
| Shart | `i < 5` | `true` bo'lsa davom etadi |
| Qadam | `i++` | Har aylanishdan keyin |

### `while` sikli

Shart noma'lum miqdordagi takrorlanish uchun qulay:

```javascript
let jon = 3;
while (jon > 0) {
  console.log("Jon:", jon);
  jon--;
}
```

### `do...while`

Shart tekshirilishidan **oldin** kamida bir marta ishlaydi:

```javascript
let son;
do {
  son = Math.floor(Math.random() * 10);
  console.log("Tasodifiy son:", son);
} while (son !== 7);
```

### `break` va `continue`

```javascript
for (let i = 1; i <= 10; i++) {
  if (i === 3) continue; // 3 ni o'tkazib yuboradi
  if (i === 6) break;    // 6 da butunlay to'xtaydi
  console.log(i);
}
// 1, 2, 4, 5
```

### `for...of` — qiymatlar bo'yicha

Massiv (va boshqa iterable) elementlarini to'g'ridan-to'g'ri olish uchun:

```javascript
const mevalar = ["olma", "nok", "uzum"];

for (const meva of mevalar) {
  console.log(meva);
}
```

### `for...in` — kalitlar bo'yicha

Ob'ekt kalitlari uchun (ob'ektlar bilan batafsil: [[08 - Objects]]):

```javascript
const user = { ism: "Ali", yosh: 20 };

for (const kalit in user) {
  console.log(kalit, user[kalit]);
}
// ism Ali
// yosh 20
```

> [!warning] Massivda `for...in` ishlatmang
> `for...in` massiv indekslarini (`"0"`, `"1"`) qaytaradi, qiymatlarni emas. Massivlar uchun `for...of` yoki [[07 - Arrays]] dagi `forEach` ishlating.

> [!danger] Cheksiz sikl
> Shart hech qachon `false` bo'lmasa, sikl to'xtamaydi va brauzer qotib qoladi. Har doim hisoblagich o'zgarishini tekshiring:
> ```javascript
> while (true) { } // ❌ to'xtamaydi
> ```

## Amaliyot

- [ ] `for` bilan 1 dan 10 gacha bo'lgan sonlarni chiqaring
- [ ] `for` bilan 1 dan 100 gacha bo'lgan juft sonlarning yig'indisini hisoblang
- [ ] `while` bilan raqamni teskari tartibda (5, 4, 3, 2, 1) chiqaring
- [ ] `for...of` bilan 5 ta mevadan iborat massivni chiqaring
- [ ] `for...in` bilan ob'ektning barcha kalit va qiymatlarini chiqaring
- [ ] 1 dan 20 gacha sonlarda 5 ga bo'linadiganlarini `continue` bilan o'tkazib yuboring
- [ ] Ataylab cheksiz sikl yozing va uni to'xtatishni o'rganing (`Ctrl+C` yoki tab yopish)

## Xulosa

- `for` — aniq takrorlanish soni bo'lganda
- `while` — shart bo'yicha takrorlanganda
- `do...while` — kamida bir marta bajarish kerak bo'lganda
- `for...of` — massiv qiymatlari uchun
- `for...in` — ob'ekt kalitlari uchun
- `break` — siklni to'xtatadi, `continue` — keyingi aylanishga o'tadi

## Savollar

- [ ] `for` va `while` ni qanday holatda farqlash kerak?
- [ ] Nega `for...in` massiv uchun xavfli?

## Bog'liq

- Oldingi dars: [[04 - Conditions]]
- Keyingi dars: [[06 - Functions]]
- Massivlar bilan: [[07 - Arrays]]