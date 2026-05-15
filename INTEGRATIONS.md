# INTEGRATIONS

See dokument kirjeldab, kuidas selle repositooriumi panga harukontori API suhtleb teiste systeemidega. Kirjeldus pohineb reaalselt olemasoleval lahendusel, kus avalik API tootab `gateway` teenuses ja ariloogika on jagatud `user-service`, `account-service` ja `transfer-service` vahel.

## 1. Liidestatud systeemid

Selle lahenduse peamised liidestatud systeemid on:

| Systeem | Roll lahenduses | Suhtlusviis |
|---|---|---|
| Harukontori API (`gateway`) | Avalik sissepaas klientidele, autentimine, paringute suunamine | REST/JSON ule HTTP |
| Kasutajarakendus / API klient | Kasutaja registreerimine, konto loomine, saldo ja ulekannete parimine | REST/JSON, Bearer token |
| `user-service` | Kasutajate hoidmine ja API votme alusel autentimine | Sisemine HTTP teenus |
| `account-service` | Kontode loomine, kontode paring, debiteerimine ja krediteerimine | Sisemine HTTP teenus |
| `transfer-service` | Pangaulekanded, valuutakonverteerimine, pankadevaheliste ulekannete tootlemine | Sisemine HTTP teenus |
| Iga teenuse SQLite andmebaas | Andmete pusiv salvestus teenuse sees | Lokaalne failipohine andmebaas |
| Keskpanga API | Panga registreerimine, heartbeat, pankade nimekiri, valuutakursid | REST/JSON ule HTTPS |
| Teiste harukontorite API-d | Pankadevaheliste ulekannete vastuvotmine | REST/JSON ule HTTPS, JWT ES256 |
| Swagger UI | API dokumentatsiooni kuvamine ja endpoint'ide testimine brauseris | HTTP, OpenAPI |
| Postman / curl / muu testklient | Arenduse ja testimise ajal paringute tegemine | HTTP |

## 2. Integratsioonipunktid

Olulisemad integratsioonipunktid selles projektis on jargmised.

### Kliendi ja gateway vahelised endpoint'id

| Endpoint | Meetod | Eesmärk |
|---|---|---|
| `/api/v1/health` | `GET` | Teenuse tervisekontroll |
| `/api/v1/users` | `POST` | Uue kasutaja registreerimine ja API votme valjastamine |
| `/api/v1/users/{userId}` | `GET` | Kasutaja andmete kusimine |
| `/api/v1/users/{userId}/accounts` | `POST` | Uue konto loomine kasutajale |
| `/api/v1/users/{userId}/accounts` | `GET` | Kasutaja kontode nimekirja kusimine |
| `/api/v1/accounts/{accountNumber}` | `GET` | Konto avalik paring numbri jargi |
| `/api/v1/transfers` | `POST` | Pangasisese voi pankadevahelise ulekande algatamine |
| `/api/v1/transfers/{transferId}` | `GET` | Ulekande staatuse kusimine |
| `/api/v1/users/{userId}/transfers` | `GET` | Kasutaja ulekannete ajaloo kusimine |
| `/api/v1/transfers/receive` | `POST` | Teisest pangast laekumise vastuvotmine |
| `/docs` | `GET` | Swagger UI avamine |
| `/api-docs.json` | `GET` | OpenAPI spetsifikatsiooni valjastamine |

### Gateway ja sisemiste teenuste vahelised integratsioonid

| Kutsuv teenus | Sihtteenus | Endpoint | Eesmärk |
|---|---|---|---|
| `gateway` | `user-service` | `POST /users` | Kasutaja loomine |
| `gateway` | `user-service` | `GET /users/{userId}` | Kasutaja leidmine |
| `gateway` | `user-service` | `GET /internal/users/by-api-key/{key}` | Bearer tokeni kontroll |
| `gateway` | `account-service` | `POST /accounts` | Konto loomine |
| `gateway` | `account-service` | `GET /accounts/owner/{ownerId}` | Kasutaja kontode kusimine |
| `gateway` | `account-service` | `GET /accounts/{accountNumber}` | Konto kontroll enne ulekanne tegemist |
| `gateway` | `transfer-service` | `POST /transfers` | Ulekande kaivitamine |
| `gateway` | `transfer-service` | `POST /transfers/receive` | Teisest pangast tulnud JWT edastamine |
| `gateway` | `transfer-service` | `GET /transfers/{transferId}` | Ulekande staatuse kusimine |
| `gateway` | `transfer-service` | `GET /transfers/user/{userId}` | Kasutaja ulekannete ajalugu |

### Keskpanga ja teiste pankadega seotud integratsioonid

| Kutsuv teenus | Valine systeem | Endpoint | Eesmärk |
|---|---|---|---|
| `gateway` | Keskpank | `POST /api/v1/banks` | Panga registreerimine Keskpanga kataloogi |
| `gateway` | Keskpank | `POST /api/v1/banks/{bankId}/heartbeat` | Perioodiline heartbeat registreeringu hoidmiseks |
| `transfer-service` | Keskpank | `GET /api/v1/banks` | Teiste pankade kataloogi laadimine |
| `transfer-service` | Keskpank | `GET /api/v1/exchange-rates` | Valuutakursside laadimine |
| `transfer-service` | Teine harukontor | `POST {address}/transfers/receive` | Pankadevahelise ulekande saatmine |
| Teine harukontor | `gateway` / `transfer-service` | `POST /api/v1/transfers/receive` | Pankadevahelise laekumise vastuvotmine |

## 3. Integratsioonimeetodid

Selles projektis kasutatakse jargmisi integratsioonimeetodeid.

### REST API ja JSON

- Koik teenused suhtlevad omavahel HTTP REST API kaudu.
- Paringute ja vastuste vorming on JSON.
- Peamised HTTP meetodid on `GET` ja `POST`.
- Avalikud endpoint'id asuvad gateway all prefiksiga `/api/v1`.

### Mikroteenuste sisemine suhtlus

- `gateway` ei hoia ise kasutajate, kontode ega ulekannete andmeid, vaid suunab paringud vastavale teenusele.
- `user-service`, `account-service` ja `transfer-service` suhtlevad omavahel sisemiste HTTP paringutega.
- Igal teenusel on oma eraldi SQLite andmebaas:
  - `user-service/data/users.db`
  - `account-service/data/accounts.db`
  - `transfer-service/data/transfers.db`

### Keskpangaga suhtlus

- `gateway` registreerib harukontori Keskpanga systeemis kaivitumisel.
- `gateway` saadab heartbeat'i iga 25 minuti jarel, et panga kirje ei aeguks.
- Kui heartbeat saab vastuseks `404` voi `410`, proovib `gateway` panga uuesti registreerida.
- `transfer-service` kusib Keskpangalt pankade nimekirja ja valuutakursid ning hoiab neid 5 minutit malupuhvris.

### Pankadevaheline suhtlus

- Kui sihtkonto prefiks ei kuulu oma pangale, kasitletakse ulekanne pankadevahelisena.
- `transfer-service` leiab sihtpanga Keskpanga kataloogist.
- Ulekande sisu allkirjastatakse JWT kujul algoritmiga `ES256`.
- Vastuvottev pank kontrollib JWT allkirja Keskpangast saadud avaliku votme abil.

### Swagger UI

- Swagger UI tootab gateway teenuses aadressil `/docs`.
- OpenAPI fail loetakse `gateway/swagger.json` failist.
- Swagger UI kaudu saab endpoint'e brauseris proovida ning Bearer tokenit testimiseks kaasa anda.

## 4. Turvalisuse reeglid

### Bearer tokeni kasutamine

- Bearer tokenit kasutatakse endpoint'idel, mis on seotud kasutaja konto voi kasutaja algatatud ulekandega.
- Selles lahenduses kontrollib `gateway` Bearer tokeni kehtivust `user-service` kaudu endpoint'iga `/internal/users/by-api-key/{key}`.
- Bearer token on vajalik naiteks:
  - `POST /api/v1/users/{userId}/accounts`
  - `GET /api/v1/users/{userId}/accounts`
  - `POST /api/v1/transfers`
  - `GET /api/v1/transfers/{transferId}`
  - `GET /api/v1/users/{userId}/transfers`

### Kasutaja konto endpoint'ide kaitsmine

- Konto loomisel ja kontode nimekirja kusimisel kontrollitakse, et Bearer token kuuluks samale `userId`-le.
- Ulekande algatamisel kontrollib `gateway`, et lahtekonto omanik oleks sama kasutaja, kelle API votmega paring tehti.
- Ilma korrektse Bearer tokenita tagastatakse `401 Unauthorized`.
- Kui kasutaja proovib kasutada teise kasutaja ressurssi, tagastatakse `403 Forbidden`.

### Pankadevaheliste ulekannete allkirjastamine

- Pankadevahelised ulekanded allkirjastatakse `transfer-service` sees JWT tokenina.
- Kasutatav algoritm on `ES256`, mis pohineb ECDSA P-256 votmel.
- JWT payload sisaldab vahemalt valju `transferId`, `sourceAccount`, `destinationAccount`, `amount`, `currency`, `sourceBankId`, `destinationBankId`, `timestamp` ja `nonce`.
- Vastuvottev pank kontrollib allkirja enne raha laekumise tootlemist.

### Privaatvotme hoidmine

- Vaikimisi loetakse privaatvoti failist `transfer-service/keys/private.pem`.
- Gateway kasutab avalikku votit failist `gateway/keys/public.pem`, et saata see Keskpangale registreerimisel.
- Pilvekeskkonnas saab votmed anda ka keskkonnamuutujatega `PRIVATE_KEY_CONTENT` ja `PUBLIC_KEY_CONTENT`.
- Privaatvoti ei tohi sattuda logidesse ega kliendile tagastatavatesse vastustesse.

### Milliseid andmeid ei tohi logida

- API votmeid ei tohi logida taiskujul.
- Privaatvotit ega selle sisu ei tohi logida.
- JWT toorvaartust ei ole moistlik logida tootmises taispikkuses.
- Vajadusel tuleb logidest valja jatta tundlikud isikuandmed ja autentimisandmed.

### Topeltulekannete valtimine

- Igal ulekandel peab olema unikaalne `transferId`.
- `transfer-service` salvestab `transferId` andmebaasi primaarvotmena.
- Kui sama `transferId` saabub uuesti, tagastatakse `409 Conflict`.
- Sama reegel kehtib nii oma panga sees kui ka teistest pankadest saabuvatele ulekannetele.

### Vigade HTTP staatuskoodid

Selles projektis kasutatakse peamiselt jargmisi staatuskoode:

| Staatuskood | Tahendus selles lahenduses |
|---|---|
| `200 OK` | Edukas paring voi edukalt vastu voetud laekumine |
| `201 Created` | Uus kasutaja, konto voi ulekanne loodi |
| `400 Bad Request` | Vigane sisend voi puuduvad kohustuslikud valjad |
| `401 Unauthorized` | Puuduv voi vigane Bearer token voi vigane JWT |
| `403 Forbidden` | Kasutaja proovib ligipaasu voorale ressursile |
| `404 Not Found` | Kasutajat, kontot voi ulekanne ei leitud |
| `409 Conflict` | Duplikaatkasutaja voi topeltulekanne |
| `422 Unprocessable Entity` | Kontol pole piisavalt raha |
| `500 Internal Server Error` | Sisemine tootlemisviga |
| `503 Service Unavailable` | Soltuv teenus ei vasta |

## 5. Ulevaatlik skeem

```text
API klient / Swagger UI / Postman
              |
              v
      gateway (/api/v1, /docs)
              |
      +-------+--------+
      |       |        |
      v       v        v
user-service account-service transfer-service
      |       |        |
      v       v        v
   users.db accounts.db transfers.db
                       |
               +-------+--------+
               |                |
               v                v
         Keskpanga API     Teiste pankade API-d
```

## 6. Kokkuvottev integratsioonitabel

| Liides | Teine systeem | Meetod | Autentimine | Eesmärk |
|---|---|---|---|---|
| `/api/v1/users` | API klient | REST/JSON | Puudub | Kasutaja registreerimine |
| `/api/v1/users/{userId}/accounts` | API klient | REST/JSON | Bearer token | Konto loomine |
| `/api/v1/transfers` | API klient | REST/JSON | Bearer token | Ulekande algatamine |
| `/api/v1/transfers/receive` | Teine harukontor | REST/JSON | JWT ES256 sonumi sees | Pankadevahelise laekumise vastuvott |
| `POST /api/v1/banks` | Keskpank | REST/JSON | Keskpanga reeglite jargi | Panga registreerimine |
| `POST /api/v1/banks/{bankId}/heartbeat` | Keskpank | REST/JSON | Keskpanga reeglite jargi | Registreeringu elus hoidmine |
| `GET /api/v1/banks` | Keskpank | REST/JSON | Puudub voi Keskpanga reeglite jargi | Pankade nimekirja laadimine |
| `GET /api/v1/exchange-rates` | Keskpank | REST/JSON | Puudub voi Keskpanga reeglite jargi | Valuutakursside laadimine |
| `/docs` | Swagger UI | HTTP + OpenAPI | Brauser | Dokumenteerimine ja testimine |

## 7. Seos tegeliku lahendusega

See dokumentatsioon on seotud selle repositooriumi reaalse teostusega:

- `gateway/index.js` realiseerib avaliku API, Bearer autentimise, Swagger UI, Keskpanga registreerimise ja heartbeat'i.
- `user-service/index.js` realiseerib kasutaja loomise ja API votme kontrolli.
- `account-service/index.js` realiseerib konto loomise, konto paringu, debiteerimise ja krediteerimise.
- `transfer-service/index.js` realiseerib pangasisesed ja pankadevahelised ulekanded, valuutakursid, JWT allkirjastamise ja topeltulekande kaitse.
