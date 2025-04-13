# NoRelax Frontend fejlesztői dokumentáció
Üdv a **NoRelax** kocsma frontend dokumentációjában! Ez az app egy teljes körű felhasználói élményt biztosít, ahol lehet regisztrálni, bejelentkezni, böngészni az étel-ital kínálatot, kosárba pakolni, asztalt foglalni és rendelni, mindezt egy React + TypeScript frontend segítségével.

## Felhasznált technológiák
- **React**
- **TypeScript**
- **Redux Toolkit**
- **JWT alapú auth**
- **REST API**
- **react-router-dom**– útvonalak kezelése (Login, Menü, Kosár, stb.)
- **Material UI** – komponenskönyvtár a modern, reszponzív elemekhez
- **Framer Motion** – animációk és átmenetek
- **Natív CSS** – egyedi stílusokhoz, finomhangoláshoz

## Projekt folder struktúrája (Nagyjáboli struktúrát nyújt, nincs minden felhasznált mappa felmutatva itt)
📂 src
├── 📂 assets                     # Oldalon használt képek mappáit tárolja (footerImages, landingpage, loginImages, navbarImages, pageImages)
│   ├── 📂 landingpage            # Landing oldalon használt képek
│   ├── 📂 pageImages             # Oldalspecifikus képek
│   └── NoRelaxLogo.png           # A kocsma logója
├── 📂 components                 # Újrafelhasználható komponensek (buttons, calendar, dialog, footer, inputs, navbar, selector)
│   ├── 📂 navbar                 # Navigációs sáv
│   │   ├── 📂 motionSideNavbar   # Animált oldalsó navigáció
│   │   │   ├── variants          # Variánsok és animációk
│   │   │   │   └── variant.tsx   # Framer Motion variánsok
│   │   │   └── navigation        # Navigációs elemek
│   │   │       └── navigation.tsx
│   │   └── navbar.tsx            # Fő navigációs komponens
│   ├── 📂 buttons                # Gombok
│   │   └── buttonInput.tsx       # Gomb komponens
│   └── 📂 inputs                 # Input mezők
│       └── modal.tsx             # Külső propertyk által eldöntött típusú input mezők
├── 📂 pages                      # Oldalak (drinskFoodList, drinksFoodsOrderList, landing, login, openingHours, profile, register, reseration, 
│   │                                shoppingCart)
│   ├── 📂 landing                # Landing oldal
│   │   ├── landing.tsx           # Landing oldal fő fájl
│   │   └── landing.module.css    # Landing oldal stílusai
│   ├── 📂 profile                # Profil oldal
│   │   ├── profile.tsx           # Profil oldal fő fájl
│   │   └── profile.module.css    # Profil oldal stílusai
│   └── 📂 register               # Regisztrációs oldal
│       ├── register.tsx          # Regisztrációs oldal fő fájl
│       └── register.module.css   # Regisztrációs oldal stílusai
├── 📂 environment                   # API hívások és kliens logika
│   └── environment.ts            # LOCAL_API_URL tárolása ("http://localhost:3000/")
├── 📂 services                   # API hívások és kliens logika
│   └── http-client-requests.ts   # HTTP kérések kezelése
├── 📂 util                       # Segédfüggvények és konfigurációk
│   ├── privateRoute.ts           # JWT authentikációhoz kötött routeok lekezéléséhez használt fájl
│   ├── validation.ts             # Validációs függvények, például e-mail ellenőrzés, telefonszám validáció, stb.
│   └── mainLayout.ts              # Azok komponensek amelyek körbe fogják majdnem minden esetben a többi komponenst azoknak egy összesített fájla
├── 📂 models                     # Típusdefiníciók (IgetUser.d.ts, Iuser.d.ts, products.d.ts, reservation.d.ts, stateCart.d.ts, stateTypeUser.d.ts)
│   ├── IgetUser.d.ts               # Felhasználói adatok lekérdezéséhez használt model
│   ├── reservation.d.ts            # Foglalások típusa
│   └── Iuser.d.ts                   # Felhasználói létrehozásához használt model
├── 📂 redux                      # Redux állapotkezelés
│   ├── store.ts                  # Redux store konfiguráció
│   ├── 📂 cartReduxState        
│   │   └──cartSlice.ts          # Kosár állapotkezelés
│   └── 📂 userReduxState         
│       └── userSelectors.ts      # Felhasználói adatok lekérdezése
├── App.tsx                       # Fő alkalmazás komponens
├── index.tsx                     # Belépési pont
└── styles.css                    # Globális stílusok

## Environment file:

`export const environment = {
  LOCAL_API_URL : "http://localhost:3000/"
}`

# Auth – Login, Regisztráció, JWT

## Regisztráció

- Bekérjük: vezetéknév, keresztnév, email, jelszó, telefonszám, születési idő
- POST `/user`

## Bejelentkezés

- Bekérjük: email, jelszó
- POST `/auth/login`
- JWT token, userId válaszban
- Token tárolás: `localStorage`

## Token használata
- Küldés: `Authorization: Bearer <token>`
- Fetch header-hez token hozzá fűzése
- Privateroute esetén ha létezik a token akkor oldalon marad a felhasználó, ha nem akkor logout

## Kijelentkezés
- Token törlése localStorage-ből

# Asztalfoglalás

## Flow

1. Felhasználó kiválasztja a dátumot, asztalszámot, időpontot
2. Beküldés API-ra

## Auth

Foglaláshoz be kell jelentkezni – token ellenőrzés szükséges.

## Redux State kezelés

-Gyakrabban felhasznált, vagy helyzetnek megfelelő műveleteket redux state kezeléssel végeztük.

##UserSlice
- Két adattípust tárol: `id` és `token`
- Műveletek: getToken, getUserId

##CartSlice
- Egy kosárban lévő  termékhez való összes szükséges adattípust képes tárolni (`orderId`, `productName`, `unit`, `price`, `quantity`)
- Műveletek: addProduct, quantityPlus, quantityMinus, removeFromCart

# Étel- és Italmenü

## Két kategória

- Ételek
- Italok

## Megvalósítás

- API-ból töltjük be a termékeket
- Termékek listázva
- Kosárba rakás gomb minden terméknél
- Kosárba helyezés state kezeléssel történik
Példa kód:
`
function addItem(id:number,productName: string, unit: string, price:number){
        const datas = {orderId: id, productName, unit, price, quantity: 1 };
        dispatch(addProduct(datas))
    }
`

## Auth

Rendelés kosárba helyezéséhez be kell jelentkezni – token ellenőrzés szükséges.
Étel és ital lista rendelés nélküli megtekintése lehetséges bejelentkezés nélkül is.

#  Kosár működés

## Állapotkezelés

Redux slice:
- `cartItems`
- `totalPrice`
- `addToCart`, `removeFromCart`, `quantityPlus`, `quantityMinus`

## Tárolás
- Csak memóriában (state-ben)

## Megvalósítás

- Redux slice-ból töltjük be a termékeket
`
   const getCartItems : Icart[] = useAppSelector((item) => item.cart);
`
- Törlés, Darabszám növelés/csökkentést is szintén state-el végezzük
` 
function minusButton(id: number){
        dispatch(quantityMinus(id))
    }

    function plusButton(id: number){
        dispatch(quantityPlus(id))
    }

    function removeButton(id: number){
        dispatch(removeFromCart(id))
    }
`
##Rendelés leadása
- userSlice-ban letárolt userId-t hozzáfűzve a cartSlice-ban összerakott rendeléssel együtt egy post requesten keresztül letároljuk adatbázison belül.

## Auth

-Rendelés leadásáházo token szükséges.
-Endpoint: `/orders`

# HttpClientRequests – API Kommunikációs Osztály

Ez az osztály tartalmazza az alkalmazás teljes API-kommunikációját, és minden HTTP-kérést `fetch` segítségével valósít meg. Az adatok küldéséhez és fogadásához `application/json` típusú kommunikációt használ.

JWT token alapú hitelesítés történik, amit a `localStorage` tárol.

---

## Általános működés

- **Autentikáció**: A legtöbb kéréshez szükséges a `Bearer` token a `localStorage`-ból.
- **Adatküldés**: `POST`, `GET`, `DELETE`, `PATCH` metódusokat használ.
- **Token mentés**: Login esetén a `token` és a `userId` eltárolódik lokálisan.

---

# NoRelax Frontend fejlesztői dokumentáció
Üdv a **NoRelax** kocsma frontend dokumentációjában! Ez az app egy teljes körű felhasználói élményt biztosít, ahol lehet regisztrálni, bejelentkezni, böngészni az étel-ital kínálatot, kosárba pakolni, asztalt foglalni és rendelni, mindezt egy React + TypeScript frontend segítségével.

## Felhasznált technológiák
- **React**
- **TypeScript**
- **Redux Toolkit**
- **JWT alapú auth**
- **REST API**
- **react-router-dom**– útvonalak kezelése (Login, Menü, Kosár, stb.)
- **Material UI** – komponenskönyvtár a modern, reszponzív elemekhez
- **Framer Motion** – animációk és átmenetek
- **Natív CSS** – egyedi stílusokhoz, finomhangoláshoz

## Projekt folder struktúrája (Nagyjáboli struktúrát nyújt, nincs minden felhasznált mappa felmutatva itt)
📂 src
├── 📂 assets                     # Oldalon használt képek mappáit tárolja (footerImages, landingpage, loginImages, navbarImages, pageImages)
│   ├── 📂 landingpage            # Landing oldalon használt képek
│   ├── 📂 pageImages             # Oldalspecifikus képek
│   └── NoRelaxLogo.png           # A kocsma logója
├── 📂 components                 # Újrafelhasználható komponensek (buttons, calendar, dialog, footer, inputs, navbar, selector)
│   ├── 📂 navbar                 # Navigációs sáv
│   │   ├── 📂 motionSideNavbar   # Animált oldalsó navigáció
│   │   │   ├── variants          # Variánsok és animációk
│   │   │   │   └── variant.tsx   # Framer Motion variánsok
│   │   │   └── navigation        # Navigációs elemek
│   │   │       └── navigation.tsx
│   │   └── navbar.tsx            # Fő navigációs komponens
│   ├── 📂 buttons                # Gombok
│   │   └── buttonInput.tsx       # Gomb komponens
│   └── 📂 inputs                 # Input mezők
│       └── modal.tsx             # Külső propertyk által eldöntött típusú input mezők
├── 📂 pages                      # Oldalak (drinskFoodList, drinksFoodsOrderList, landing, login, openingHours, profile, register, reseration, 
│   │                                shoppingCart)
│   ├── 📂 landing                # Landing oldal
│   │   ├── landing.tsx           # Landing oldal fő fájl
│   │   └── landing.module.css    # Landing oldal stílusai
│   ├── 📂 profile                # Profil oldal
│   │   ├── profile.tsx           # Profil oldal fő fájl
│   │   └── profile.module.css    # Profil oldal stílusai
│   └── 📂 register               # Regisztrációs oldal
│       ├── register.tsx          # Regisztrációs oldal fő fájl
│       └── register.module.css   # Regisztrációs oldal stílusai
├── 📂 environment                   # API hívások és kliens logika
│   └── environment.ts            # LOCAL_API_URL tárolása ("http://localhost:3000/")
├── 📂 services                   # API hívások és kliens logika
│   └── http-client-requests.ts   # HTTP kérések kezelése
├── 📂 util                       # Segédfüggvények és konfigurációk
│   ├── privateRoute.ts           # JWT authentikációhoz kötött routeok lekezéléséhez használt fájl
│   ├── validation.ts             # Validációs függvények, például e-mail ellenőrzés, telefonszám validáció, stb.
│   └── mainLayout.ts              # Azok komponensek amelyek körbe fogják majdnem minden esetben a többi komponenst azoknak egy összesített fájla
├── 📂 models                     # Típusdefiníciók (IgetUser.d.ts, Iuser.d.ts, products.d.ts, reservation.d.ts, stateCart.d.ts, stateTypeUser.d.ts)
│   ├── IgetUser.d.ts               # Felhasználói adatok lekérdezéséhez használt model
│   ├── reservation.d.ts            # Foglalások típusa
│   └── Iuser.d.ts                   # Felhasználói létrehozásához használt model
├── 📂 redux                      # Redux állapotkezelés
│   ├── store.ts                  # Redux store konfiguráció
│   ├── 📂 cartReduxState        
│   │   └──cartSlice.ts          # Kosár állapotkezelés
│   └── 📂 userReduxState         
│       └── userSelectors.ts      # Felhasználói adatok lekérdezése
├── App.tsx                       # Fő alkalmazás komponens
├── index.tsx                     # Belépési pont
└── styles.css                    # Globális stílusok

## Environment file:

`export const environment = {
  LOCAL_API_URL : "http://localhost:3000/"
}`

# Auth – Login, Regisztráció, JWT

## Regisztráció

- Bekérjük: vezetéknév, keresztnév, email, jelszó, telefonszám, születési idő
- POST `/user`

## Bejelentkezés

- Bekérjük: email, jelszó
- POST `/auth/login`
- JWT token, userId válaszban
- Token tárolás: `localStorage`

## Token használata
- Küldés: `Authorization: Bearer <token>`
- Fetch header-hez token hozzá fűzése
- Privateroute esetén ha létezik a token akkor oldalon marad a felhasználó, ha nem akkor logout

## Kijelentkezés
- Token törlése localStorage-ből

# Asztalfoglalás

## Flow

1. Felhasználó kiválasztja a dátumot, asztalszámot, időpontot
2. Beküldés API-ra

## Auth

Foglaláshoz be kell jelentkezni – token ellenőrzés szükséges.

## Redux State kezelés

-Gyakrabban felhasznált, vagy helyzetnek megfelelő műveleteket redux state kezeléssel végeztük.

##UserSlice
- Két adattípust tárol: `id` és `token`
- Műveletek: getToken, getUserId

##CartSlice
- Egy kosárban lévő  termékhez való összes szükséges adattípust képes tárolni (`orderId`, `productName`, `unit`, `price`, `quantity`)
- Műveletek: addProduct, quantityPlus, quantityMinus, removeFromCart

# Étel- és Italmenü

## Két kategória

- Ételek
- Italok

## Megvalósítás

- API-ból töltjük be a termékeket
- Termékek listázva
- Kosárba rakás gomb minden terméknél
- Kosárba helyezés state kezeléssel történik
Példa kód:
`
function addItem(id:number,productName: string, unit: string, price:number){
        const datas = {orderId: id, productName, unit, price, quantity: 1 };
        dispatch(addProduct(datas))
    }
`

## Auth

Rendelés kosárba helyezéséhez be kell jelentkezni – token ellenőrzés szükséges.
Étel és ital lista rendelés nélküli megtekintése lehetséges bejelentkezés nélkül is.

#  Kosár működés

## Állapotkezelés

Redux slice:
- `cartItems`
- `totalPrice`
- `addToCart`, `removeFromCart`, `quantityPlus`, `quantityMinus`

## Tárolás
- Csak memóriában (state-ben)

## Megvalósítás

- Redux slice-ból töltjük be a termékeket
`
   const getCartItems : Icart[] = useAppSelector((item) => item.cart);
`
- Törlés, Darabszám növelés/csökkentést is szintén state-el végezzük
` 
function minusButton(id: number){
        dispatch(quantityMinus(id))
    }

    function plusButton(id: number){
        dispatch(quantityPlus(id))
    }

    function removeButton(id: number){
        dispatch(removeFromCart(id))
    }
`
##Rendelés leadása
- userSlice-ban letárolt userId-t hozzáfűzve a cartSlice-ban összerakott rendeléssel együtt egy post requesten keresztül letároljuk adatbázison belül.

## Auth

-Rendelés leadásáházo token szükséges.
-Endpoint: `/orders`

# HttpClientRequests – API Kommunikációs Osztály

Ez az osztály tartalmazza az alkalmazás teljes API-kommunikációját, és minden HTTP-kérést `fetch` segítségével valósít meg. Az adatok küldéséhez és fogadásához `application/json` típusú kommunikációt használ.

JWT token alapú hitelesítés történik, amit a `localStorage` tárol.

---

## Általános működés

- **Autentikáció**: A legtöbb kéréshez szükséges a `Bearer` token a `localStorage`-ból.
- **Adatküldés**: `POST`, `GET`, `DELETE`, `PATCH` metódusokat használ.
- **Token mentés**: Login esetén a `token` és a `userId` eltárolódik lokálisan.

---

## POST – Autentikáció (bejelentkezés / regisztráció)

**Függvény:**
```ts
postData(data: object, endPoint: string): Promise<IauthDatas | false>
```

**Leírás:**
- Általános POST metódus loginhez és regisztrációhoz.
- Elküldi a felhasználói adatokat.
- Válaszként JWT tokent és `userId`-t vár.
- Siker esetén elmenti a tokent és az `userId`-t a `localStorage`-ba.

---

## GET – Termékek lekérése

**Függvény:**
```ts
getProducts(endPoint: string, productGroupName: string): Promise<Products[]>
```

**Leírás:**
- Termékek (pl. italok, ételek) lekérdezése kategória alapján.
- A végpont `productGroupName` paraméterrel egészül ki.
- Auth token szükséges.
- A válasz egy `Products[]` tömb.

---

##  POST – Asztalfoglalás létrehozása

**Függvény:**
```ts
postReservation(endPoint: string, data: IReservation): Promise<any>
```

**Leírás:**
- Új foglalás létrehozása a backendben.
- Auth token szükséges.
- JSON formátumban küldi el a foglalási adatokat.

---

## GET – Minden foglalás lekérése

**Függvény:**
```ts
getReservation(endPoint: string): Promise<IReservation[]>
```

**Leírás:**
- Lekérdezi az összes foglalást.
- Tipikusan admin funkcióként használható.
- Token alapú hozzáférés.
- A válasz egy `IReservation[]` típusú tömb.

---

## GET – Foglalás felhasználói azonosító alapján

**Függvény:**
```ts
getReservationWithId(endPoint: string, userId: string): Promise<IReservation[]>
```

**Leírás:**
- A megadott `userId` alapján lekéri az adott felhasználó foglalásait.
- Token alapú autentikáció szükséges.
- A válasz a felhasználóhoz tartozó foglalások tömbje.

---

##  DELETE – Foglalás törlése

**Függvény:**
```ts
deleteReservation(endPoint: string, reserveId: string, userId: string): Promise<any>
```

**Leírás:**
- Egy adott foglalás törlése `reserveId` és `userId` alapján.
- `DELETE` metódust használ.
- Token hitelesítés szükséges.
- A `userId` query paraméterként kerül továbbításra.

---

## PATCH – Profil deaktiválása

**Függvény:**
```ts
deleteProfile(endPoint: string, userId: string): Promise<IGetUser>
```

**Leírás:**
- A profil deaktiválását végzi.
- A backend a `PATCH` metódust használja, és `accountIsActive: false` értéket állít be.
- Token hitelesítés szükséges.
- A válaszban visszatér a módosított felhasználói objektum és az alapján ki logoutolja.

---

## GET – Felhasználói adatok lekérdezése

**Függvény:**
```ts
getUser(endPoint: string, id: string | undefined): Promise<IGetUser>
```

**Leírás:**
- Egy adott `userId` alapján visszaadja a felhasználó adatait.
- Token szükséges.
- Hibás token esetén törli a lokálisan tárolt adatokat, és újratölti az oldalt.

---

## POST – Rendelés leadása

**Függvény:**
```ts
postOrder(
  endPoint: string,
  userId: string,
  order: Icart[],
  reservationId: number | undefined,
  fullPrice: number
): Promise<any>
```

**Leírás:**
- Teljes kosár tartalmának leadása rendelésként.
- Tartalmazza:
  - `userId`
  - `order` (a kosárban lévő tételek)
  - `reservationId` (opcionális)
  - `fullPrice`
- Token hitelesítés szükséges.
- Siker esetén visszatér a rendelési válasszal.

---
#Nyelvesítés

## Használt technológia
- `react-i18next`

## Megvalósítás
- Két nyelv használható magyar/angol
- Default a magyar
- Minden szöveg amit az oldalon felhasználunk először az i18n.ts fileban lesz megírva a két nyelven, majd ezt felhasználjuk az oldalon belül


# Jövőbeli tervek
- Kevesebb kód ismétlés, több újra felhasználható kód írás (http-requestek esetén interceptor írása, nagyobb mértékű componensre bontás)
- kép feltöltés lehetősége
- kuponok bevezetése



