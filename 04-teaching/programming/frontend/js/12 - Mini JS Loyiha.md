---
tags: [javascript, kurs/3-modul, dars/12, loyiha]
aliases: [Mini JS loyiha, Todo app, vazifalar ro'yxati, JS dars 12]
modul: 3-modul JavaScript Fundamentals
dars: 12
oy: 3
holat: rejalashtirilgan
---

# Mini JS loyiha: Vazifalar ro'yxati (Todo App)

> [!abstract] Loyiha maqsadi
> 3-modulda o'rganilgan barcha mavzularni bitta amaliy loyihada birlashtirish: o'zgaruvchilar, shartlar, sikllar, funksiyalar, massivlar, ob'ektlar, DOM, hodisalar va fetch.

## Talablar

### Asosiy funksiyalar (majburiy)

- [ ] Input orqali yangi vazifa qo'shish (Enter yoki tugma bilan)
- [ ] Bo'sh vazifa qo'shilmasligi (shart bilan tekshirish)
- [ ] Har bir vazifa uchun "bajarildi" holatini almashtirish (klik orqali)
- [ ] Vazifani o'chirish tugmasi
- [ ] Bajarilgan va bajarilmagan vazifalar soni ko'rsatilishi
- [ ] Vazifalar massivda saqlanishi (`{ id, matn, bajarildi }` ob'ekti)

### Qo'shimcha (ixtiyoriy)

- [ ] Filtr: "Barchasi / Bajarilgan / Bajarilmagan"
- [ ] Vazifalarni tahrirlash (ikki marta bosish orqali)
- [ ] `fetch` bilan boshlang'ich vazifalarni `jsonplaceholder.typicode.com/todos?_limit=5` dan olish
- [ ] Xatolarni foydalanuvchiga ko'rsatish

## Tavsiya etilgan tuzilma

```
todo-app/
├── index.html
└── app.js
```

### Ma'lumot modeli

```javascript
let vazifalar = [
  { id: 1, matn: "JS o'rganish", bajarildi: false },
  { id: 2, matn: "Loyiha yozish", bajarildi: true },
];
```

### Funksiyalar rejasi

Kodni quyidagi funksiyalarga ajrating ([[06 - Functions]]):

| Funksiya | Vazifasi |
|---|---|
| `vazifaQoshish()` | Input qiymatini olib, massivga qo'shadi |
| `vazifaniOchirish(id)` | Berilgan `id` li vazifani o'chiradi |
| `holatniAlmashtirish(id)` | `bajarildi` ni teskarisiga o'zgartiradi |
| `royxatniChizish()` | Massivdan DOM ro'yxatini qayta quradi |
| `hisobniYangilash()` | Bajarilgan/bajarilmagan sonini ko'rsatadi |

> [!tip] Yondashuv
> Har safar ma'lumot o'zgarganda `royxatniChizish()` ni chaqiring. Ma'lumot massivda — DOM uning natijasi. Bu kodni tartibli qiladi.

## Bosqichma-bosqich reja

1. **HTML skelet** — input, tugma, `<ul>`, hisoblagich elementi
2. **Ma'lumot** — boshlang'ich `vazifalar` massivi
3. **Chizish** — `royxatniChizish()` bilan massivni DOM ga chiqarish ([[09 - DOM manipulyatsiya]])
4. **Qo'shish** — tugma `click` hodisasi, bo'sh tekshiruv ([[04 - Conditions]], [[10 - Events]])
5. **O'chirish va holat** — `filter`, `map`, `find` ([[07 - Arrays]], [[08 - Objects]])
6. **Event delegation** — ro'yxatga bitta listener ([[10 - Events]])
7. **Hisoblagich** — `reduce` yoki `filter().length` bilan sanash
8. **Fetch** — boshlang'ich ma'lumotlarni serverdan olish ([[11 - Fetch API kirish]])

## Mezonlar (tekshiruv ro'yxati)

- [ ] Kod `const` va `let` bilan yozilgan, `var` ishlatilmagan
- [ ] O'zgaruvchi va funksiya nomlari `camelCase` da
- [ ] Har bir amal alohida funksiyada
- [ ] Massiv asl holatida o'zgartirilmasdan, `map/filter` bilan yangilanadi (yoki aniq sabab bilan `push/splice`)
- [ ] Sahifa yangilanganda (F5) ma'lumot yo'qolishi mumkin — bu hozircha normal, keyingi bosqichda `localStorage` bilan hal qilinadi
- [ ] Konsolda xato yo'q
- [ ] Foydalanuvchi kiritgan matn `textContent` orqali chiqariladi (`innerHTML` emas)

## Xulosa (o'z-o'zini baholash)

- Qaysi funksiyani yozish eng qiyin bo'ldi va nega?
- Event delegation qayerda yordam berdi?
- Keyingi loyihada qanday yaxshilash mumkin?

## Bog'liq

- Oldingi dars: [[11 - Fetch API kirish]]
- Keyingi modul: 4-modul — Advanced JavaScript + TypeScript
- Modul boshi: [[01 - JS kirish]]