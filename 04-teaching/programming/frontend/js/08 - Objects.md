---
tags: [javascript, kurs/3-modul, dars/8]
aliases: [JS ob'ektlar, Objects, JS dars 8]
modul: 3-modul JavaScript Fundamentals
dars: 8
oy: 3
holat: o'rganilmoqda
---

# Objects (Ob'ektlar)

> [!abstract] Dars maqsadi
> Bog'liq ma'lumotlarni kalit-qiymat juftliklarida saqlash, ob'ekt xususiyatlari va metodlari bilan ishlash, destructuring va spread.

## Nazariya

### Ob'ekt nima?

Ob'ekt — kalit (key) va qiymat (value) juftliklari to'plami. Haqiqiy dunyo obyektlarini ifodalash uchun qulay:

```javascript
const user = {
  ism: "Ali",
  familiya: "Karimov",
  yosh: 25,
  aktiv: true,
};
```

### Xususiyatlarga murojaat

```javascript
console.log(user.ism);       // Ali  (nuqta orqali)
console.log(user["yosh"]);   // 25   (kvadrat qavs orqali)

user.yosh = 26;              // o'zgartirish
user.shahar = "Toshkent";    // yangi xususiyat qo'shish
delete user.aktiv;           // o'chirish
```

> [!tip] Qachon qaysi usul?
> Kalit nomi aniq yozilgan bo'lsa — nuqta. Kalit o'zgaruvchidan kelsa yoki bo'shliq/maxsus belgi bo'lsa — kvadrat qavs:
> ```javascript
> const kalit = "ism";
> console.log(user[kalit]);
> ```

### Metodlar

Ob'ektning ichidagi funksiya — **metod**:

```javascript
const kalkulyator = {
  qiymat: 0,
  qosh(n) {
    this.qiymat += n;
    return this;
  },
  reset() {
    this.qiymat = 0;
  },
};

kalkulyator.qosh(5).qosh(3);
console.log(kalkulyator.qiymat); // 8
```

> [!note] `this` haqida
> Metod ichida `this` shu ob'ektning o'ziga ishora qiladi. Arrow function metodlarda `this` ni o'zgartirmaydi — shuning uchun metodlarda oddiy `function` yoki qisqa yozuv (`qosh(n) {}`) ishlating.

### Ob'ekt kalitlarini olish

```javascript
const user = { ism: "Ali", yosh: 25 };

Object.keys(user);     // ["ism", "yosh"]
Object.values(user);   // ["Ali", 25]
Object.entries(user);  // [["ism","Ali"], ["yosh",25]]
```

### Destructuring

Qiymatlarni alohida o'zgaruvchilarga chiqarib olish:

```javascript
const { ism, yosh } = user;
console.log(ism, yosh); // Ali 25

const { ism: foydalanuvchiIsmi, shahar = "Noma'lum" } = user;
console.log(foydalanuvchiIsmi, shahar); // Ali Noma'lum
```

### Shorthand va spread

```javascript
const ism = "Ali";
const yosh = 25;

const odam = { ism, yosh };        // { ism: "Ali", yosh: 25 }

const yangi = { ...odam, shahar: "Samarqand" };
// { ism: "Ali", yosh: 25, shahar: "Samarqand" }
```

### Optional chaining (`?.`)

Ichki xususiyat yo'q bo'lsa xato bermasdan `undefined` qaytaradi:

```javascript
const user = { ism: "Ali" };

console.log(user.manzil.shahar);   // ❌ TypeError
console.log(user.manzil?.shahar);  // undefined ✅
```

### Nusxalash va reference

```javascript
const a = { x: 1 };
const b = a;          // bir xil ob'ektga ishora
b.x = 99;
console.log(a.x);     // 99 ❗

const c = { ...a };   // yangi ob'ekt (sayoz nusxa)
c.x = 5;
console.log(a.x);     // 99 ✅
```

> [!warning] Sayoz nusxa
> Spread faqat birinchi daraja xususiyatlarni nusxalaydi. Ichki ob'ektlar hali ham umumiy bo'ladi.

### JSON bilan ishlash

Ob'ekt va matn o'rtasida almashtirish (API bilan ishlashda muhim):

```javascript
const matn = JSON.stringify(user);  // '{"ism":"Ali","yosh":25}'
const obyekt = JSON.parse(matn);    // ob'ektga qaytadi
```

## Amaliyot

- [ ] O'zingiz haqingizda ob'ekt yarating (ism, yosh, shahar, sevimli fanlar) va har bir xususiyatni konsolga chiqaring
- [ ] Ob'ektga yangi `email` xususiyati qo'shing va `delete` bilan biror xususiyatni o'chiring
- [ ] Ob'ekt ichida `salomBer()` metodi yozing va `this.ism` dan foydalaning
- [ ] `Object.entries` yordamida ob'ekt kalit-qiymatlarini `for...of` bilan chiqaring
- [ ] Destructuring bilan ob'ektdan ikki xususiyatni alohida o'zgaruvchiga oling
- [ ] `user.manzil?.shahar` ni `user.manzil.shahar` bilan solishtirib xatoni ko'ring
- [ ] Ob'ektni `JSON.stringify` qilib, keyin `JSON.parse` qilib qayta ob'ektga aylantiring

## Xulosa

- Ob'ekt — kalit-qiymat juftliklari to'plami
- Nuqta yoki kvadrat qavs orqali murojaat
- Metod — ob'ekt ichidagi funksiya, `this` shu ob'ektga ishora qiladi
- Destructuring va spread — kodni qisqartiradi
- `?.` — xavfsiz murojaat
- `Object.keys/values/entries` — ob'ekt ma'lumotlarini massivga aylantiradi

## Savollar

- [ ] Nega `const` ob'ekt ichki qiymatlarini o'zgartirishga ruxsat beradi?
- [ ] Sayoz nusxa nima va u qachon muammo tug'diradi?

## Bog'liq

- Oldingi dars: [[07 - Arrays]]
- Keyingi dars: [[09 - DOM manipulyatsiya]]
- Reference turlar: [[07 - Arrays]]
- Kalitlar bo'yicha sikl: [[05 - Loops]]