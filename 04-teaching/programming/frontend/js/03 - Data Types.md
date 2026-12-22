---
tags: [javascript, kurs/3-modul, dars/3]
aliases: [JS ma'lumot turlari, Data types, JS dars 3]
modul: 3-modul JavaScript Fundamentals
dars: 3
oy: 3
holat: o'rganilmoqda
---

# Data Types (Ma'lumot turlari)

> [!abstract] Dars maqsadi
> JavaScript dagi asosiy ma'lumot turlarini, `typeof` operatorini va turlar o'rtasidagi o'zgarishlarni (coercion) tushunish.

## Nazariya

### Ikki guruh

JavaScript da ma'lumot turlari ikki guruhga bo'linadi:

| Guruh | Qiymat qanday saqlanadi | Misollar |
|---|---|---|
| **Primitive** | To'g'ridan-to'g'ri qiymat | number, string, boolean, undefined, null, bigint, symbol |
| **Reference** | Xotiradagi manzil orqali | object (massiv, funksiya ham shu yerga kiradi) |

Reference turlar keyingi darslarda: [[07 - Arrays]], [[08 - Objects]].

### Primitive turlar

**1. Number — sonlar**

```javascript
let butun = 42;
let kasr = 3.14;
let manfiy = -7;
let cheksiz = Infinity;
let xato = NaN;   // Not a Number
```

> [!note] Eslatma
> JavaScript da butun va kasr sonlar **bitta** `number` turiga kiradi.

```javascript
console.log(0.1 + 0.2); // 0.30000000000000004 ⚠️
```

Pul hisob-kitoblarida bu xatolikka olib kelishi muhim. Bunday hollarda sonlarni butun tiyinlarda saqlash tavsiya etiladi.

**2. String — matnlar**

```javascript
let ism = "Ali";
let familiya = 'Karimov';
let salom = `Salom, ${ism}!`; // template literal
```

Template literal (`` ` ``) ichida o'zgaruvchini `${}` orqali qo'shish mumkin:

```javascript
let yosh = 25;
console.log(`Men ${yosh} yoshdaman`); // Men 25 yoshdaman
```

**3. Boolean — mantiqiy qiymat**

```javascript
let aktiv = true;
let tugagan = false;
```

**4. Undefined — qiymat berilmagan**

```javascript
let x;
console.log(x); // undefined
```

**5. Null — ataylab "bo'sh" qiymat**

```javascript
let foydalanuvchi = null; // hozircha foydalanuvchi yo'q
```

> [!tip] undefined va null farqi
> `undefined` — JavaScript qiymat berilmaganini bildiradi. `null` — dasturchi ataylab "bo'sh" deb belgilaganini bildiradi.

**6. BigInt — juda katta butun sonlar**

```javascript
let katta = 9007199254740991n; // oxirida n
```

**7. Symbol — noyob identifikator**

```javascript
let id1 = Symbol("id");
let id2 = Symbol("id");
console.log(id1 === id2); // false
```

### `typeof` operatori

Qiymatning turini aniqlaydi:

```javascript
console.log(typeof 42);          // "number"
console.log(typeof "salom");     // "string"
console.log(typeof true);        // "boolean"
console.log(typeof undefined);   // "undefined"
console.log(typeof 10n);         // "bigint"
console.log(typeof Symbol());    // "symbol"
console.log(typeof [1, 2]);      // "object"
console.log(typeof null);        // "object" ❗
```

> [!warning] Mashhur xatolik
> `typeof null` natijasi `"object"` — bu JavaScript ning eski xatosi bo'lib, hozircha o'zgartirilmagan. `null` ni tekshirish uchun `value === null` ishlating.

### Type coercion (turlarni avtomatik almashtirish)

JavaScript ba'zan turlarni o'zi almashtiradi:

```javascript
console.log("5" + 3);   // "53"  (son matnga aylandi)
console.log("5" - 3);   // 2     (matn songa aylandi)
console.log("5" * "2"); // 10
console.log(true + 1);  // 2
```

> [!danger] Qoida
> `+` operatori matn bo'lsa, **konkatenatsiya** qiladi. Boshqa arifmetik operatorlar esa matnni songa aylantiradi.

### Qiymatni aniq o'zgartirish

```javascript
Number("42");     // 42
Number("abc");    // NaN
String(42);       // "42"
Boolean(0);       // false
Boolean("matn");  // true
```

**Falsy qiymatlar** (`false` ga aylanadiganlar):

```javascript
false, 0, -0, 0n, "", null, undefined, NaN
```

Qolgan barcha qiymatlar **truthy** hisoblanadi.

## Amaliyot

- [ ] Har bir primitive tur uchun bittadan o'zgaruvchi yarating va `typeof` bilan tekshiring
- [ ] `0.1 + 0.2` natijasini konsolda ko'ring va sababini izohlang
- [ ] Template literal yordamida ismingiz va yoshingizni bitta gapda chiqaring
- [ ] `"10" + 5`, `"10" - 5`, `"10" * "2"` natijalarini oldindan taxmin qilib, keyin tekshiring
- [ ] `Number("12px")` nima qaytaradi? Sababini tushuntiring
- [ ] `null` va `undefined` ni `==` va `===` bilan solishtiring

## Xulosa

- 7 ta primitive tur: `number`, `string`, `boolean`, `undefined`, `null`, `bigint`, `symbol`
- `typeof` — turni aniqlash uchun
- `null` ni `===` bilan tekshiring
- Turlarni o'zgartirishda `Number()`, `String()`, `Boolean()` ishlating

## Savollar

- [ ] Nega `typeof null` natijasi `"object"`?
- [ ] `==` va `===` o'rtasidagi farq nima? (keyingi darsda batafsil)

## Bog'liq

- Oldingi dars: [[02 - Variables]]
- Keyingi dars: [[04-Conditions]]
- Reference turlar: [[07-Arrays]], [[08-Objects]]