---
tags: [javascript, kurs/3-modul, dars/11]
aliases: [Fetch API, fetch, JS API, JS dars 11]
modul: 3-modul JavaScript Fundamentals
dars: 11
oy: 3
holat: o'rganilmoqda
---

# Fetch API kirish

> [!abstract] Dars maqsadi
> Brauzerdan serverga so'rov yuborish, javobni olish va uni sahifada ko'rsatish. `fetch`, `Promise`, `async/await` ning asosiy tushunchalari.

## Nazariya

### Fetch nima?

`fetch` — brauzerdan HTTP so'rov yuborish uchun o'rnatilgan funksiya. Tashqi serverdan yoki o'z backend'ingizdan ma'lumot olish uchun ishlatiladi.

```javascript
fetch("https://jsonplaceholder.typicode.com/todos/1")
  .then((response) => response.json())
  .then((data) => console.log(data));
```

> [!note] Test uchun API
> `jsonplaceholder.typicode.com` — mashq uchun ochiq test API. Yuqoridagi so'rov bitta vazifa haqida ma'lumot qaytaradi.

### Promise tushunchasi

`fetch` **darhol** natija bermaydi — u **Promise** qaytaradi. Promise — "hozir emas, keyinroq natija keladi" degan va'da:

| Holat | Ma'nosi |
|---|---|
| `pending` | Hali kutilmoqda |
| `fulfilled` | Muvaffaqiyatli tugadi |
| `rejected` | Xato bilan tugadi |

### `async` / `await` (tavsiya etiladi)

Kodni o'qilishi oson qiladi. `await` faqat `async` funksiya ichida ishlaydi:

```javascript
async function todoOlish() {
  const response = await fetch("https://jsonplaceholder.typicode.com/todos/1");
  const data = await response.json();
  console.log(data);
}

todoOlish();
```

> [!tip] Chuqurroq
> Promise va `async/await` ni 4-modulda batafsil o'rganamiz.

### Javobni tekshirish

`fetch` xato HTTP holatlarda (404, 500) ham `reject` qilmaydi. Shuning uchun `response.ok` ni tekshirish kerak:

```javascript
async function malumotOlish(url) {
  const response = await fetch(url);

  if (!response.ok) {
    throw new Error(`Xato: ${response.status}`);
  }

  return await response.json();
}
```

### Xatolarni ushlash: `try...catch`

```javascript
async function todoOlish() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/todos/1");
    if (!response.ok) throw new Error("Server xatosi");
    const data = await response.json();
    return data;
  } catch (xato) {
    console.error("Xatolik yuz berdi:", xato.message);
  }
}
```

### Ma'lumotni sahifada ko'rsatish

```html
<div id="natija">Yuklanmoqda...</div>
```

```javascript
async function sahifagaChiqar() {
  const natija = document.querySelector("#natija");
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/todos/1");
    const todo = await response.json();
    natija.textContent = todo.title;
  } catch (xato) {
    natija.textContent = "Ma'lumot olinmadi";
  }
}

sahifagaChiqar();
```

> [!note] UX uchun muhim
> Ma'lumot kelguncha "Yuklanmoqda..." ko'rsatish foydalanuvchiga tushunarli bo'ladi. Xato holatini ham albatta ko'rsating.

### POST so'rovi

Serverga ma'lumot yuborish:

```javascript
async function todoYuborish() {
  const response = await fetch("https://jsonplaceholder.typicode.com/todos", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ title: "Yangi vazifa", completed: false }),
  });

  const data = await response.json();
  console.log(data);
}
```

Bu yerda [[08 - Objects]] dagi `JSON.stringify` ishlatilgan.

## Amaliyot

- [ ] `fetch` bilan `https://jsonplaceholder.typicode.com/users` dan foydalanuvchilar ro'yxatini oling va konsolga chiqaring
- [ ] Olingan `title` ni sahifadagi `<div>` ga yozing
- [ ] `response.ok` ni tekshirib, noto'g'ri URL (masalan, `/todos/99999`) da xato xabarini ko'rsating
- [ ] `try...catch` bilan ulanish yo'q holatni sinab ko'ring (internetni o'chirib yoki noto'g'ri domen bilan)
- [ ] Yuklanish paytida "Yuklanmoqda..." yozuvini ko'rsating, keyin uni natija bilan almashtiring
- [ ] POST so'rovi orqali yangi vazifa yuboring va serverdan qaytgan javobni konsolda ko'ring

## Xulosa

- `fetch(url)` — serverdan so'rov yuboradi, Promise qaytaradi
- `response.json()` — javobni JavaScript ob'ektiga aylantiradi
- `response.ok` — HTTP xatolarini tekshirish uchun shart
- `async/await` + `try...catch` — zamonaviy va o'qilishi oson usul
- POST uchun `method`, `headers`, `body` kerak

## Savollar

- [ ] Nega `fetch` 404 xatoda ham `catch` ga tushmaydi?
- [ ] `response.json()` nega ham `await` talab qiladi?

## Bog'liq

- Oldingi dars: [[10 - Events]]
- Keyingi dars: [[12 - Mini JS loyiha]]
- Ob'ekt va JSON: [[08 - Objects]]
- Funksiyalar: [[06 - Functions]]