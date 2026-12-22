---
tags: [javascript, kurs/3-modul, dars/7]
aliases: [JS massivlar, Arrays, massiv metodlari, JS dars 7]
modul: 3-modul JavaScript Fundamentals
dars: 7
oy: 3
holat: o'rganilmoqda
---

# Arrays (Massivlar)

> [!abstract] Dars maqsadi
> Bir nechta qiymatni bitta o'zgaruvchida saqlash, massivlarni o'zgartirish va ularning asosiy metodlari bilan ishlash.

## Nazariya

### Massiv nima?

Massiv — tartiblangan qiymatlar to'plami. Har bir elementning **indeksi** bor, indeks `0` dan boshlanadi.

```javascript
const mevalar = ["olma", "nok", "uzum"];

console.log(mevalar[0]);        // olma
console.log(mevalar[2]);        // uzum
console.log(mevalar.length);    // 3
console.log(mevalar[10]);       // undefined (indeks yo'q)
```

> [!note] Reference tur
> Massiv — reference tur (qarang: [[03 - Data types]]). `const` bilan e'lon qilingan massivning ichki elementlarini o'zgartirish mumkin.

### Elementlarni o'zgartirish

```javascript
const sonlar = [1, 2, 3];

sonlar[1] = 20;            // [1, 20, 3]
sonlar.push(4);            // oxiriga qo'shadi → [1, 20, 3, 4]
sonlar.pop();              // oxiridan o'chiradi → [1, 20, 3]
sonlar.unshift(0);         // boshiga qo'shadi → [0, 1, 20, 3]
sonlar.shift();            // boshidan o'chiradi → [1, 20, 3]
```

| Metod | Vazifasi | Asl massivni o'zgartiradimi? |
|---|---|---|
| `push` | Oxiriga qo'shish | ✅ |
| `pop` | Oxiridan olib tashlash | ✅ |
| `unshift` | Boshiga qo'shish | ✅ |
| `shift` | Boshidan olib tashlash | ✅ |
| `includes` | Bor-yo'qligini tekshirish | ❌ |
| `indexOf` | Indeksini topish | ❌ |

### Qidirish

```javascript
const sonlar = [5, 10, 15];

console.log(sonlar.includes(10));  // true
console.log(sonlar.indexOf(15));   // 2
console.log(sonlar.indexOf(99));   // -1 (topilmadi)
```

### Massiv metodlari (funksional)

Bu metodlar callback qabul qiladi ([[06 - Functions]] ga qarang):

```javascript
const narxlar = [10, 25, 40, 5];

// map — har bir elementni o'zgartirib, yangi massiv
const ikki = narxlar.map(n => n * 2);     // [20, 50, 80, 10]

// filter — shartga mos elementlarni ajratadi
const katta = narxlar.filter(n => n > 20); // [25, 40]

// find — birinchi mos elementni topadi
const topilgan = narxlar.find(n => n > 20); // 25

// reduce — hammasini bitta qiymatga yig'adi
const jami = narxlar.reduce((acc, n) => acc + n, 0); // 80

// forEach — har bir element uchun amal (qaytarmaydi)
narxlar.forEach((n, i) => console.log(i, n));
```

> [!tip] Asosiy qoida
> `map`, `filter`, `find` asl massivni o'zgartirmaydi va **yangi** natija qaytaradi. Bu kodni xavfsizroq va o'qilishi oson qiladi.

### Massivni nusxalash va birlashtirish

```javascript
const a = [1, 2];
const b = [...a, 3];       // [1, 2, 3] — spread
const c = a.concat([4]);   // [1, 2, 4]

const nusxa = [...a];      // yangi massiv (bir xil qiymatlar)
```

### Saralash (sort) — tuzoq

```javascript
const sonlar = [10, 1, 5];
sonlar.sort();             // [1, 10, 5] ❗ matn bo'yicha saralaydi

sonlar.sort((a, b) => a - b); // [1, 5, 10] ✅
```

> [!warning] Diqqat
> `sort()` asl massivni o'zgartiradi. Asl ma'lumotni saqlash kerak bo'lsa, avval nusxa oling: `[...sonlar].sort(...)`.

### Ko'p o'lchamli massivlar

```javascript
const jadval = [
  [1, 2],
  [3, 4],
];
console.log(jadval[1][0]); // 3
```

## Amaliyot

- [ ] 5 ta sevimli mevangizdan massiv yarating va uchinchi elementini konsolga chiqaring
- [ ] `push`, `pop`, `unshift`, `shift` ni ketma-ket qo'llab, har bosqichdagi massivni yozib boring
- [ ] Berilgan massivda `includes` bilan biror qiymat borligini tekshiring
- [ ] Narxlar massivini `map` bilan 10% ga oshiring
- [ ] Narxlar massividan 50 dan katta elementlarni `filter` bilan ajrating
- [ ] `reduce` bilan barcha narxlar yig'indisini hisoblang
- [ ] `[100, 9, 25]` ni `sort()` va `sort((a,b) => a-b)` bilan saralab, farqini tushuntiring

## Xulosa

- Massiv indeksi `0` dan boshlanadi
- `push/pop/shift/unshift` — asl massivni o'zgartiradi
- `map/filter/find/reduce` — yangi natija qaytaradi
- `sort` ga doim taqqoslash funksiyasi bering (sonlar uchun)
- Nusxalash uchun spread `[...arr]` ishlating

## Savollar

- [ ] `map` va `forEach` o'rtasidagi farq nima?
- [ ] `reduce` ning ikkinchi argumenti (`0`) nima vazifani bajaradi?

## Bog'liq

- Oldingi dars: [[06 - Functions]]
- Keyingi dars: [[08 - Objects]]
- Reference turlar: [[08 - Objects]]
- Sikllar bilan: [[05 - Loops]]