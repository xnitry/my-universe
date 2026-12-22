---
tags: [javascript, kurs/3-modul, dars/6]
aliases: [JS funksiyalar, Functions, arrow function, JS dars 6]
modul: 3-modul JavaScript Fundamentals
dars: 6
oy: 3
holat: o'rganilmoqda
---

# Functions (Funksiyalar)

> [!abstract] Dars maqsadi
> Kodni qayta ishlatiladigan bloklarga ajratish: funksiya e'lon qilish, parametr va `return`, arrow function va scope tushunchasi.

## Nazariya

### Funksiya nima?

Funksiya — nomlangan, qayta-qayta chaqirilishi mumkin bo'lgan kod bloki. Kirish ma'lumotlarini **parametr** orqali qabul qiladi va natija **qaytaradi**.

```javascript
function salomBer(ism) {
  console.log("Salom, " + ism);
}

salomBer("Ali");   // Salom, Ali
salomBer("Vali");  // Salom, Vali
```

### `return`

```javascript
function qoshish(a, b) {
  return a + b;
}

const natija = qoshish(3, 4);
console.log(natija); // 7
```

> [!note] Eslatma
> `return` bajarilgandan keyin funksiya to'xtaydi. `return` yozilmasa, funksiya `undefined` qaytaradi.

### Default parametrlar

```javascript
function salom(ism = "Mehmon") {
  return `Salom, ${ism}!`;
}

console.log(salom());        // Salom, Mehmon!
console.log(salom("Dilnoza")); // Salom, Dilnoza!
```

### Function declaration va expression

```javascript
// Declaration — hoisting bo'ladi, oldin ham chaqirish mumkin
kvadrat(5);
function kvadrat(x) {
  return x * x;
}

// Expression — e'lon qatoridan keyin ishlaydi
const kub = function (x) {
  return x * x * x;
};
```

### Arrow function

Qisqa yozuv (ES6+):

```javascript
const ikkilantir = (x) => {
  return x * 2;
};

// Bitta amal bo'lsa — qisqaroq
const uchlantir = (x) => x * 3;

// Bitta parametr bo'lsa qavs shart emas
const kvadrat = x => x * x;
```

> [!warning] Arrow function va `this`
> Arrow function o'zining `this` ga ega emas. Ob'ekt metodlari uchun ko'pincha oddiy funksiya yaxshiroq (bu haqida [[08 - Objects]] da).

### Scope va closure

Funksiya ichidagi o'zgaruvchi tashqarida ko'rinmaydi:

```javascript
function hisob() {
  let natija = 10;
  return natija;
}

hisob();
console.log(natija); // ❌ ReferenceError
```

**Closure** — funksiya o'zi yaratilgan muhitdagi o'zgaruvchilarni "eslab qoladi":

```javascript
function hisoblagich() {
  let son = 0;
  return function () {
    son++;
    return son;
  };
}

const sanash = hisoblagich();
console.log(sanash()); // 1
console.log(sanash()); // 2
console.log(sanash()); // 3
```

### Callback funksiya

Boshqa funksiyaga argument sifatida uzatiladigan funksiya:

```javascript
function bajar(callback) {
  console.log("Boshlandi");
  callback();
}

bajar(() => console.log("Callback ishladi"));
```

Callback lar DOM hodisalari va massiv metodlarida keng ishlatiladi: [[10 - Events]], [[07 - Arrays]].

## Amaliyot

- [ ] Ismni qabul qilib, "Salom, Ism!" qaytaradigan funksiya yozing
- [ ] Ikki sonning eng kattasini qaytaradigan funksiya yozing
- [ ] Doira yuzini hisoblaydigan arrow function yozing (`Math.PI * r * r`)
- [ ] Default parametr bilan `darajaBer(narx, chegirma = 0)` funksiyasini yarating
- [ ] Closure yordamida har chaqirilganda 1 ga oshadigan hisoblagich yarating
- [ ] Callback qabul qiladigan funksiya yozing va unga arrow function uzating

## Xulosa

- Funksiya — qayta ishlatiladigan kod bloki
- `return` natija qaytaradi
- Declaration, expression va arrow — uchta yozuv usuli
- Default parametr — qiymat berilmasa ishlaydi
- Closure — funksiya tashqi o'zgaruvchilarni eslab qoladi

## Savollar

- [ ] Declaration va arrow function o'rtasidagi asosiy farq nima?
- [ ] Nega `return` yozilmasa, natija `undefined` bo'ladi?

## Bog'liq

- Oldingi dars: [[05 - Loops]]
- Keyingi dars: [[07 - Arrays]]
- Shartlar bilan: [[04 - Conditions]]