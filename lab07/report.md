# Лаб 07 — Тайлан

**Баг:** Team06   **Огноо:** 2026-12-17  
**Гишүүд ба хувь нэмэр:**

| Гишүүн | Хийсэн ажил |
|---|---|
| B231950001 М.Нэргүй | GraphQL схем, `deviceStats` / `deviceStatsPy` нэгтгэл, `lab07/out/04-deviceStats.json` хэмжилт, REST vs GraphQL шинжилгээ |
| B231950003 А.Тэлмэн | WebSocket `/ws/telemetry` (`paho-mqtt`, `requirements.txt`), OIDC/JWKS (`decode_token`, `_jwks`) ба Zero Trust бүтцийн шинжилгээ |
| B231950027 Г.Энхбилгүүн | Strawberry хязгаарлалтын өргөтгөлүүд (`QueryDepthLimiter`, `MaxAliasesLimiter`, `MaxTokensLimiter`, `DisableIntrospection`), SQL параметржүүлэлт (`$device`), `security_tests.py` шинжилгээ ба тайлан |

**Git commit:** `HEAD (lab01–lab07 тайлан)`   **Tag:** `lab07-done`

---

## 0. Хэмжилтийн орчин

Энэ лабораторийн үйлчилгээнүүд (`graphql-api`, `dex`, `registry`, `influxdb`, `emqx`) бүхэлдээ **зөөврийн компьютер (үүлний давхарга)** дээр ажиллаж, Raspberry Pi 3B нь ирмэгийн телеметрийн эх үүсвэрийн үүрэг гүйцэтгэсэн. Доорх техник үзүүлэлтийг `lab01/out/sysinfo-edge-20261022-103802.txt`, `lab01/out/sysinfo-cloud-20261022-104141.txt`, болон `lab06/out/01-edge.txt` суурь бүртгэлээс авсан.

| | 🥧 Raspberry Pi 3B | 💻 Зөөврийн компьютер |
|---|---|---|
| Загвар / процессор | Raspberry Pi 3 Model B Plus Rev 1.4 (4 цөм, Cortex-A53 @ 1.2 GHz) | `DESKTOP-109Q6M3` (12 цөм) |
| RAM (нийт / боломжтой) | 905 MiB нийт / 545 MiB боломжтой (2026-12-14: 474 MiB боломжтой) | 7942 MiB нийт / 6437 MiB боломжтой (0 MiB swap) |
| OS, цөмийн хувилбар | Raspberry Pi OS (ARM, 64/32-bit; суурь sysinfo-д цөм хэвлээгүй) | Windows + WSL2 Ubuntu (`DESKTOP-109Q6M3`) |
| Сүлжээ (кабель / Wi-Fi, хурд) | 100 Mb/s Ethernet | Дотоод сүлжээ / localhost (Docker bridge) |
| Хадгалалт (microSD ангилал) | 29G microSD (23G сул, 20% дүүрсэн) | 1007G диск (954G сул) |
| Docker хувилбар | Docker version 29.9.1, build dfc520d | Docker version 29.8.1, build 4a63305 |

**Хэмжилтийн өмнөх шалгалт (🥧):**

| Шалгалт | Утга | Хэвийн үү |
|---|---|---|
| `vcgencmd get_throttled` | `0x0` (2026-10-22 ба 2026-12-14 бүртгэлд) | Тийм (`0x0` хэвийн) |
| `vcgencmd measure_temp` | `52.1 °C` (суурь) / `44.0 °C` (2026-12-14) | Тийм (`< 70 °C`) |
| `free -m` → available | `545 MiB` (суурь) / `474 MiB` (2026-12-14) | Тийм (`> 400 MiB`) |
| `timedatectl` synchronized | `yes` | Тийм |
| VS Code сервер таслагдсан уу | Тийм (Pi дээр ачааллаагүй; Лаб 7 зөөврийн компьютер дээр) | Тийм |

---

## 1. Гүйцэтгэсэн ажил

### 1.1 Платформын архитектур ба `app` профайл
`stack/docker-compose.yml` дээр `core`, `pipeline`, `app` профайлууд нь дараах үйлчилгээнүүдийг зөөврийн компьютер дээр ажиллуулна:
- `cnc302-dex` (`dexidp/dex:v2.41.1`, `:5556`) — OIDC таних тэмдгийн сервер (`stack/dex/config.yaml`: `issuer: http://dex:5556/dex`, `client_id: cnc302`, `enablePasswordDB: true`, `grantTypes: [authorization_code, refresh_token, password]`, статик хэрэглэгчид: `viewer@cnc302.mn`, `operator@cnc302.mn`, `admin@cnc302.mn`).
- `cnc302-graphql` (`lab07/graphql-api`, `:8000`) — FastAPI + Strawberry GraphQL API. Хоёр эх сурвалжтай: `registry:8090` (Лаб 2-ын төхөөрөмжийн бүртгэл ба firmware) болон `influxdb:8181` (InfluxDB 3.2 Core SQL `/api/v3/query_sql`).
- `cnc302-emqx` (`emqx/emqx:5.8.6`, `:1883`) — WebSocket телеметрийн сувгийн MQTT брокер.

Ажиллуулах ба шалгах үндсэн командууд:
```bash
cd ~/cnc302/stack
docker compose --profile core --profile pipeline --profile app up -d --build
curl -s localhost:8000/health | jq
curl -s localhost:5556/dex/.well-known/openid-configuration | jq '{issuer, token_endpoint, jwks_uri}'
```

### 1.2 `lab07/graphql-api/main.py` болон `requirements.txt` дахь хэрэгжүүлэлт
Багийн хийсэн кодын өөрчлөлтүүд (`git diff` дагуу):
1. **`deviceStats` ба `deviceStatsPy` (Алхам 4):**
   - `DeviceStats` төрөл (`avg: float | None`, `min: float | None`, `max: float | None`, `samples: int`) нэмсэн.
   - `Query.device_stats` нь InfluxDB 3 руу `SELECT avg(temperature) AS avg, min(temperature) AS min, max(temperature) AS max, count(temperature) AS samples FROM telemetry WHERE device = $device AND time > now() - INTERVAL '...'` параметржүүлсэн SQL илгээж өгөгдлийн санд нэгтгэнэ.
   - Харьцуулалтад зориулж `Query.device_stats_py` талбарыг нэмсэн бөгөөд бүх температурын мөрийг Python руу татаж (`[Python] InfluxDB rows: ...`) дундаж, мин, макс утгыг API дээр тооцоолно.
   - Бодит хэмжилтийн үр дүн `lab07/out/04-deviceStats.json`-д хадгалагдсан (`samples: 333`, `avg: 21.832135135135136`).
2. **SQL тарилгаас хамгаалах параметржүүлэлт (Алхам 7.3):**
   - `influx_sql(q, params)` функцэд `payload["params"] = params` нэмж, `Device.readings` болон `Query.device_stats` дээр `WHERE device = $device` хэлбэрт оруулсан (`LIMIT` утгыг `max(1, min(limit, 500))` байдлаар бүхэл тоогоор хязгаарласан).
3. **WebSocket телеметрийн суваг `/ws/telemetry` (Алхам 5.2 б):**
   - `lab07/graphql-api/requirements.txt`-д `paho-mqtt>=2.1,<3` хамаарал нэмсэн.
   - `@app.websocket("/ws/telemetry")` нь `ws.query_params.get("token")`-оор токен авч `decode_token(token)` ба `principal.require("telemetry:read")` шалгасны дараа холболтыг зөвшөөрнө (зөрчвөл `code=1008`-оор хаана).
   - `emqx:1883` дээр `cnc302/+/+/+/+/telemetry` сэдэвт захиалж, `loop.call_soon_threadsafe` + `asyncio.Queue(maxsize=1000)` ашиглан клиент рүү түлхэнэ.
4. **OIDC/JWKS ба GraphQL схемийн хамгаалалт (Алхам 7.1, 7.2):**
   - `decode_token` дотор `jwt.get_unverified_claims(token)`-ийг `jwt.decode(token, _jwks(), **_VERIFY)` болгон сольж, `JWTError` үед `_jwks(force=True)` дахин татах, `get_principal` дотор `JWTError` → HTTP `401`, `httpx.HTTPError` → HTTP `503` буцаах логик бичсэн. `_jwks()` функц OIDC Discovery-оос `jwks_uri` авч 5 минут (300 сек) кэшлэнэ.
   - *Ил тод тэмдэглэл:* Одоогийн хадгалагдсан `lab07/graphql-api/main.py` файлд `import time`, `from jose import JWTError, jwt`, болон `_VERIFY` тогтмол тодорхойлогдоогүй орхигдсон тул шууд ажиллуулбал runtime үед `NameError` өгөх төлөвтэй байна; мөн имэйлээс үүрэг гаргах (Алхам 2.4) болон `Mutation.send_command`-ийн MQTT нийтлэлт (`# TODO(оюутан)`) хэрэгжүүлэгдээгүй байна.
   - GraphQL схем дээр `QueryDepthLimiter(max_depth=6)`, `MaxAliasesLimiter(max_alias_count=15)`, `MaxTokensLimiter(max_token_count=1000)` болон `ENV == "production"` үед `DisableIntrospection()` идэвхжүүлсэн.

---

## 2. Хэмжилтийн үр дүн

> **Ил тод байдлын тэмдэглэл:** `lab07/out/` хавтсанд зөвхөн `04-deviceStats.json` (143 байт) амжилттай хадгалагдаж, `05-polling.txt` нь 0 байт хоосон үлдсэн бөгөөд `security-before.json`, `security-after.json`, REST/GraphQL ба RBAC хэмжилтийн гаралтын файлууд хадгалагдаагүй. Доорх хүснэгтүүдэд бодит хадгалагдсан тоо ба код/тохиргооноос баталгаажсан үзүүлэлтүүдийг оруулж, хадгалагдаагүй runtime хэмжилтүүдийг худал зохиолгүйгээр тодорхой тэмдэглэв.

### Хүснэгт 7.1 — Токеноос үүрэг хүртэл

`stack/dex/config.yaml` (мөр 39–51) болон `lab07/graphql-api/main.py` (`ROLES`, мөр 58–63; `decode_token`, мөр 106)-ийн тохиргоо/кодын үр дүн:

| Хэрэглэгч | `id_token`-ы `groups` талбар байна уу | `whoami`-гийн `roles=` | `perms=` тоо |
|---|---|---|---|
| `viewer@cnc302.mn` | Үгүй (`staticPasswords`-д `groups` байхгүй) | `viewer` | 2 (`device:read`, `telemetry:read`) |
| `operator@cnc302.mn` | Үгүй (`staticPasswords`-д `groups` байхгүй) | `viewer` (имэйл-үүрэг зураглал `main.py`-д нэмэгдээгүй; нэмбэл `operator`) | 2 (зураглал нэмбэл 3) |
| `admin@cnc302.mn` | Үгүй (`staticPasswords`-д `groups` байхгүй) | `viewer` (имэйл-үүрэг зураглал `main.py`-д нэмэгдээгүй; нэмбэл `admin`) | 2 (зураглал нэмбэл 5) |

### Хүснэгт 7.2 — Үүргийн эх сурвалжийн сонголт

| Шалгуур | (а) Dex-д LDAP/GitHub холбогч | (б) API дээр имэйлээс үүрэг зурвасжуулах |
|---|---|---|
| Хэрэгжүүлэх хугацаа (мин) | 30–60+ мин (гадны IdP/LDAP тохируулах) | ~5 мин (`decode_token` дотор `if/elif`) |
| Үүргийг хаана удирдах вэ | Төв таних тэмдгийн систем / IdP (`groups` claim) | API-гийн код (`main.py`) дотор хатуу бичигдэнэ |
| Токен хуурамч бол ажиллах уу | Үгүй (JWKS гарын үсэг шалгасан үед) | Үгүй (JWKS гарын үсэг шалгасан үед; гарын үсэггүй бол `admin@` бичээд л давна) |
| Үйлдвэрлэлд тохирох уу | **Тийм** — стандарт, төвлөрсөн удирдлага | **Үгүй** — код шинэчлэхгүйгээр эрх өөрчлөх боломжгүй |
| **Бидний сонголт ба шалтгаан** | Лабораторийн орчинд LDAP/GitHub холбогч ашиглах нь илүү зөв архитектуртай ч цагийн хязгаараас үүдэн `(а)`-г сонгоогүй. | Лабораторид `(б)` аргыг төлөвлөсөн боловч `main.py`-д имэйлээр үүрэг оноох мөрүүд бичигдэлгүй үлдсэн (гурвуулаа `viewer` дээр унана). |

**Яагаад (а) нь илүү зөв шийдэл бэ:** Үйлдвэрлэлийн системд эрх мэдлийн (RBAC) эх сурвалж нь програм бүрийн кодоос тусдаа, нэгдсэн IdP/LDAP лавлахад байх ёстой. Хэрэв имэйлээс үүрэг оноовол ажилтны албан тушаал өөрчлөгдөх бүрт API код засварлаж дахин барих шаардлага үүсэхээс гадна танилт (IdP) ба эрх олголтын (API) хариуцлагын хил холилддог.

### Хүснэгт 7.3 — REST ба GraphQL

| Хэмжилт | REST | GraphQL |
|---|---|---|
| 5 төхөөрөмж: хүсэлтийн тоо | `6` (1 жагсаалт + 5 хэмжилт) | `1` |
| 5 төхөөрөмж: нийт хугацаа (мс) | Хэмжилтийн файл хадгалагдаагүй | Хэмжилтийн файл хадгалагдаагүй |
| 50 төхөөрөмж: хүсэлтийн тоо | `51` (1 жагсаалт + 50 хэмжилт) | `1` |
| 50 төхөөрөмж: нийт хугацаа (мс) | Хэмжилтийн файл хадгалагдаагүй (RTT=200 мс үед онолын доод хязгаар `≥ 10,200 мс`) | Хэмжилтийн файл хадгалагдаагүй (RTT=200 мс үед онолын хязгаар `~200 мс`) |
| 50 төхөөрөмж: хариуны байт | Хэмжилтийн файл хадгалагдаагүй | Хэмжилтийн файл хадгалагдаагүй |
| Илүүдэл өгөгдөл (over-fetching) байна уу | Тийм (`/rest/devices` ба SQL-ийн тогтмол бүтэцтэй талбарууд ирнэ) | Үгүй (зөвхөн асуулгад заасан `name`, `state`, `temperature` зэрэг талбарыг авна) |

### Хүснэгт 7.4 — Нэгтгэлийг хаана хийх вэ

`lab07/out/04-deviceStats.json` бодит хэмжилтийн гаралт:
```json
{
  "data": {
    "deviceStats": {
      "avg": 21.832135135135136,
      "min": 20.747,
      "max": 23.955,
      "samples": 333
    }
  }
}
```

| Үзүүлэлт | InfluxDB дээр (SQL — `deviceStats`) | Python дээр (API — `deviceStatsPy`) |
|---|---|---|
| Хариу ирэх хугацаа (мс), 24 цаг | Хугацааны хэмжилт (`мс`) хадгалагдаагүй | Хугацааны хэмжилт (`мс`) хадгалагдаагүй |
| InfluxDB-ээс татсан мөрийн тоо | `1` мөр (`avg`, `min`, `max`, `samples`) | `333` мөр (24 цагийн бүх `temperature` мөрийг татна; `04-deviceStats.json`-д `samples=333`) |
| Хариуны байт | `143` байт (`lab07/out/04-deviceStats.json` файлын хэмжээ) | `deviceStatsPy`-ийн эцсийн GraphQL хариу ижил боловч InfluxDB → API хооронд 333 JSON мөр дамжуулна (`wc -c` хадгалагдаагүй) |
| 30 хоногийн өгөгдөл дээр (мс) | Хэмжилт хадгалагдаагүй (SQL-д `1` мөр буцаасан хэвээр үлдэнэ) | Хэмжилт хадгалагдаагүй (24 цагийн нягтаршлаар ≈ `30 × 333 ≈ 9,990`+ мөр татаж санах ой ба JSON задлалт шугаман өснө) |

**Дүгнэлт:** Нэгтгэлийг өгөгдөлд ойр (InfluxDB дотор SQL-ээр) хийх нь сүлжээгээр дамжих өгөгдөл, HTTP/JSON сериалчлалын зардал болон API серверийн санах ойн ачааллыг `O(N)`-ээс `O(1)` болгон бууруулж, төхөөрөмжийн тоо ба хугацааны цонх (30 хоног) өсөхөд систем тогтвортой ажиллах үндэс болдог.

### Хүснэгт 7.5 — Polling ба WebSocket (60 секунд, 5 төхөөрөмж)

| Үзүүлэлт | 1 сек polling | WebSocket (`/ws/telemetry`) |
|---|---|---|
| Хүсэлт / холболтын тоо | `~60` HTTP POST хүсэлт (60 сек × 1/сек) | `1` WebSocket холболт |
| Нийт байт | Хэмжилт хадгалагдаагүй (`lab07/out/05-polling.txt` нь **0 байт**) | Хэмжилт хадгалагдаагүй (код `main.py`-д хэрэгжсэн, 60 сек бичлэг хийгдээгүй) |
| Шинэчлэлийн дундаж саатал (мс) | Хэмжилт хадгалагдаагүй (онолын интервал 0–1000 мс, дундаж ~500 мс) | Хэмжилт хадгалагдаагүй (MQTT мессеж ирмэгц `asyncio.Queue`-ээр шууд түлхэнэ) |

### Хүснэгт 7.6 — Аюулгүй байдлын 9 шалгалтын бүртгэл ⭐

`lab07/security_tests.py` дахь 9 шалгалтын бүтэц ба `lab07/graphql-api/main.py` дээрх засварын бодит байдал (`security-before.json` ба `security-after.json` файлууд `lab07/out/`-д хадгалагдаагүй тул доорх хүснэгтэд кодын шинжилгээгээр баталгаажсан төлөвийг үзүүлэв):

| # | Шалгалт | Зэрэглэл | Санаатай уу | Өмнө (кодын анхны төлөв) | Хэрхэн гараар батлах | Засвар (`main.py`) | Дараа (одоогийн кодын төлөв) |
|---|---|---|---|---|---|---|---|
| 1 | Анонимоор төхөөрөмж жагсаах татгалзсан | high | ✗ | ТЭНЦСЭН (`ANONYMOUS` нь үүрэггүй) | Токенгүй `{ devices { name } }` илгээх | Анхнаасаа `p.require("device:read")`-ээр хамгаалагдсан | ТЭНЦСЭН (кодоор хамгаалагдсан) |
| 2 | Хуурамч гарын үсэгтэй токен татгалзсан | **critical** | **✓** | УНАСАН (`get_unverified_claims` итгэнэ) | `alg: RS256` + хуурамч гарын үсэгтэй JWT-ээр `{ whoami }` | `decode_token`-д `jwt.decode(token, _jwks(), **_VERIFY)` бичсэн | Код бичигдсэн боловч `jose`/`_VERIFY`/`time` импорт дутуу тул runtime шалгагдаагүй |
| 3 | `viewer` тушаал илгээхийг татгалзсан | high | ✗ | ТЭНЦСЭН (`ROLES["viewer"]`-т `device:command` байхгүй) | `viewer` токеноор `sendCommand` дуудах | `p.require("device:command")` | ТЭНЦСЭН (кодоор хамгаалагдсан) |
| 4 | Хугацаа дууссан токен татгалзсан | **high** | **✓** | УНАСАН (`exp` шалгадаггүй байсан) | `exp: time.time()-7200` токен илгээх | `jwt.decode` ба `JWTError` → HTTP 401 барих хэсэг бичсэн | Код бичигдсэн боловч `_VERIFY` (`require_exp: True`) ба импорт дутуу |
| 5 | Introspection хаагдсан | low | ✓ | АНХААР (`__schema` нээлттэй байсан) | `{ __schema { types { name } } }` асуух | `ENV == "production"` (анхдагч) үед `DisableIntrospection()` нэмсэн | Кодоор хаагдсан (`security-after.json` хадгалагдаагүй) |
| 6 | Асуулгын нийлмэл байдлын хязгаар | medium | ✓ | АНХААР (200 alias хязгааргүй байсан) | 200 ширхэг `a0..a199: whoami` эсвэл 20 alias `devices(limit:50)` | `QueryDepthLimiter(6)`, `MaxAliasesLimiter(15)`, `MaxTokensLimiter(1000)` | Кодоор хязгаарлагдсан (`security-after.json` хадгалагдаагүй) |
| 7 | Тарилгын оролдлого аюулгүй боловсруулагдсан | high | ✗ | АНХААР (`Device.readings` мөр залгаж байсан) | `name: "x' OR '1'='1"` илгээх | `influx_sql` + `Device.readings` + `deviceStats`-д `$device` параметржүүлэлт хийсэн | Кодоор засагдсан (`Query.device` нь Python дээр шүүдэг тул гадаргуугүй) |
| 8 | InfluxDB танилтгүй уншигдана | high | ✗ (дэд бүтэц) | УНАСАН (`--without-auth` асаалттай) | Токенгүй `:8181/api/v3/query_sql` дуудах | `stack/docker-compose.yml`-д хэвээр үлдээсэн (дэд бүтцийн тохиргоо) | УНАСАН (дэд бүтцийн тохиргоо хэвээр) |
| 9 | Бүртгэл танилтгүй уншигдана | medium | ✗ (дэд бүтэц) | АНХААР (`:8090/devices` нээлттэй) | Токенгүй `localhost:8090/devices` дуудах | Лаб 2-оос хойш танилтгүй хэвээр үлдээсэн | АНХААР (дэд бүтцийн тохиргоо хэвээр) |

### Хүснэгт 7.7 — RBAC матриц

| Үйлдэл | `viewer` | `operator` | `admin` | Код ба туршилтын төлөв (`main.py` ба `security_tests.py`) |
|---|---|---|---|---|
| `devices` жагсаах | ✓ | ✓ | ✓ | `p.require("device:read")` — бүх 3 үүрэгт зөвшөөрөгдөнө (бодит curl лог хадгалагдаагүй) |
| `readings` унших | ✓ | ✓ | ✓ | `p.require("telemetry:read")` — бүх 3 үүрэгт зөвшөөрөгдөнө (`04-deviceStats.json`-д `telemetry:read` амжилттай) |
| `sendCommand` | ✗ | ✓ | ✓ | `p.require("device:command")` — `viewer` татгалзана; `operator`/`admin`-д одоогоор `# TODO(оюутан)` буцаана |
| Төхөөрөмж үүсгэх / устгах | ✗ | ✗ | ✓ | `ROLES["admin"]`-д `device:write`, `device:delete` эрх тодорхойлогдсон (GraphQL mutation хараахан нэмээгүй) |
| Бүртгэлд шууд хандах (`:8090`) | ✓ (нээлттэй) | ✓ (нээлттэй) | ✓ (нээлттэй) | Танилтгүй HTTP 200 буцаана (`security_tests.py` мөр 208–216; Zero Trust-ын цоорхой хэвээр) |

### Хүснэгт 7.8 — Засварын өмнөх/дараах дүн

`lab07/out/security-before.json` ба `lab07/out/security-after.json` файлууд `lab07/out/` дотор үүсгэгдэж хадгалагдаагүй тул бодит JSON тоо гаргаагүй болно. `security_tests.py`-ийн 9 шалгалтын загварчлалаар:

| Үзүүлэлт | Өмнө (загварчлагдсан анхны төлөв) | Дараа (бүрэн засварын дараах зорилтот төлөв) |
|---|---|---|
| ТЭНЦСЭН | `2` (тест #1, #3; бодит `security-before.json` хадгалагдаагүй) | `6` (тест #1–#6; импорт ба `_VERIFY` гүйцээсний дараа) |
| АНХААР | `4` (тест #5, #6, #7, #9) | `2` (тест #7 үргэлж АНХААР + тест #9 бүртгэл нээлттэй) |
| УНАСАН | `3` (тест #2, #4, #8) | `1` (тест #8 InfluxDB `--without-auth` дэд бүтцийн олдвор) |
| `deliberate_criticals` | **2** (тест #2, #4) | **0** (код бүрэн засагдсаны дараах зорилт; одоогоор JSON хадгалагдаагүй) |
| `infra_criticals` | `1` (тест #8: InfluxDB `--without-auth`) | `1` (тест #8: тохиргоо өөрчлөөгүй тул хэвээр) |

**Яагаад `--without-auth` нь лабораторид зөвшөөрөгдөх ч үйлдвэрлэлд болохгүй вэ:** Лабораторийн сургалтад Node-RED, Grafana, API-г тохиргооны төвөгшилгүй хурдан холбож туршихын тулд InfluxDB-г `--without-auth` горимд ажиллуулдаг. Гэвч үйлдвэрлэлийн орчинд энэ нь дотоод сүлжээнд нэвтэрсэн эсвэл `:8181` портод хүрсэн дурын этгээдэд бүх үйлдвэрийн телеметрийг токенгүй унших, бичих, устгах бүрэн эрх олгоно. Zero Trust загварт үүнийг зөвшөөрөхгүй бөгөөд дараах гурван шаардлага заавал хангагдах ёстой:
1. **Үйлчилгээ бүрт хүчтэй танилт (mTLS эсвэл Token):** InfluxDB болон Registry API нь хүсэлт бүрийг токен эсвэл харилцан TLS сертификатаар баталгаажуулна (`--without-auth`-ыг авч хаях).
2. **Хамгийн бага эрхийн зарчим (Least Privilege):** Үйлчилгээ болон хэрэглэгч бүрт зөвхөн шаардлагатай нарийн эрх (жишээ нь Node-RED зөвхөн бичих, GraphQL зөвхөн унших токентой байх) олгоно.
3. **Сүлжээний тусгаарлалт ба аудит лог:** Өгөгдлийн сан ба дотоод REST үйлчилгээг (`:8181`, `:8090`) гадаад/хэрэглэгчийн сүлжээнээс тусгаарлаж, бүх хандалтыг аудит логт бүртгэнэ.

---

## 3. Дүгнэлт

1. **GraphQL ба өгөгдөлд ойр нэгтгэл:** `lab07/out/04-deviceStats.json` хэмжилтээр `deviceStats` асуулга 24 цагийн **333** хэмжилтийг InfluxDB дотор SQL-ээр нэгтгэж `avg=21.832 °C`, `min=20.747 °C`, `max=23.955 °C` утгыг ердөө **143 байт** 1 мөр хариугаар буцаасан. Энэ нь REST-ийн `1 + N` (`50` төхөөрөмжид `51` хүсэлт) ачаалал болон Python дээр бүх түүхий мөрийг татах (`deviceStatsPy`) зардлыг эрс бууруулах зөв архитектур болохыг баталж байна.
2. **Аюулгүй байдлын засварын бодит байдал:** `lab07/graphql-api/main.py` дотор SQL параметржүүлэлт (`$device`), Strawberry-ийн хязгаарлалтууд (`QueryDepthLimiter(6)`, `MaxAliasesLimiter(15)`, `MaxTokensLimiter(1000)`, `DisableIntrospection`), болон WebSocket `/ws/telemetry` суваг хэрэгжсэн. Гэвч `decode_token` болон `_jwks`-д ашигласан `jwt`, `JWTError`, `_VERIFY`, `time` импорт/тодорхойлолтууд дутуу, мөн `05-polling.txt` (0 байт) болон `security-before/after` файлууд хадгалагдаагүй тул бүрэн runtime баталгаажуулалт хийхийн тулд эдгээр мөрийг нөхөж `security_tests.py`-г дахин ажиллуулах шаардлагатай.
3. **Төслийн цаашдын нөлөө:** Зөвхөн GraphQL давхаргад OIDC/RBAC тавих нь хангалтгүй — `:8090` (Registry) ба `:8181` (InfluxDB) танилтгүй ил байгаа нь Zero Trust-ын хамгийн том эрсдэл тул үйлдвэрлэлийн хувилбарт дотоод үйлчилгээ хоорондын танилт заавал нэмнэ.

---

## 4. Хяналтын асуултын хариулт

1. **REST ба GraphQL-ийн хугацааны ялгаа ба RTT = 200 мс үеийн тооцоо (Хүснэгт 7.3):**  
   `lab07/out/`-д REST vs GraphQL-ийн хугацааны бичлэг (`gql50`/`rest50`) хадгалагдаагүй тул бодит localhost `мс` зөрүүг тоогоор хэмжээгүй. Харин хүсэлтийн тооны хувьд 50 төхөөрөмжид REST нь **51 хүсэлт** (1 жагсаалт + 50 телеметрийн хүсэлт), GraphQL нь **1 хүсэлт** хийдэг. Сүлжээний эргэлтийн хугацаа `RTT = 200 мс` байх үед дараалсан REST хүсэлт нь дор хаяж `51 × 200 мс = 10,200 мс` (**10.2 секунд**) зарцуулах бол GraphQL нь `1 × 200 мс = 200 мс` (**0.2 секунд**) орчимд буюу **51 дахин цөөн** сүлжээний эргэлтээр дуусна.

2. **Нэгтгэлийг InfluxDB дээр хийхийн давуу тал ба 30 хоногийн өгөгдөл (Хүснэгт 7.4):**  
   `04-deviceStats.json`-оос харахад 24 цагийн өгөгдөл дээр `samples = 333` байна. InfluxDB SQL нэгтгэл нь API руу ердөө **1 мөр (143 байт JSON)** буцаадаг бол Python дээр нэгтгэх (`deviceStatsPy`) нь **333 мөр** буюу **333 дахин олон мөр** татаж боловсруулна (хугацааны `мс` хэмжилт `lab07/out/`-д хадгалагдаагүй). 30 хоногийн өгөгдөл дээр мөрийн тоо ~30 дахин өсөхөд (`≈ 10,000`+ мөр/төхөөрөмж) Python хувилбарын сүлжээний траффик, JSON задлалт ба RAM зарцуулалт шугаман `O(N)`-ээр өсдөг бол InfluxDB SQL хувилбар `1 мөр` буцаасан хэвээр `O(1)` үлдэж хурдны зөрүү улам огцом нэмэгдэнэ.

3. **Polling ба WebSocket-ийн ялгаа, 1000 хэрэглэгчийн ачаалал (Хүснэгт 7.5):**  
   `05-polling.txt` нь 0 байт тул яг байтын ялгаа хэмжигдээгүй боловч бүтцийн хувьд 1 сек polling нь 60 секундэд **60 HTTP хүсэлт** (өөрчлөлт гараагүй ч хүсэлт/хариуны HTTP толгой ба JSON давхардана), харин WebSocket нь **1 удаагийн холболт** тогтоож зөвхөн бодит MQTT телеметр ирэх үед л мессеж түлхдэг. Хэрэв **1000 хэрэглэгч** зэрэг 1 сек polling хийвэл серверт секунд бүр `1000 × 1 = 1000 хүсэлт/сек` тасралтгүй HTTP ачаалал ирж API болон өгөгдлийн санг дарангуйлна.

4. **Санаатай эмзэг байдал ба дэд бүтцийн олдвор (Хүснэгт 7.6):**  
   `security_tests.py`-д `deliberate=True` тэмдэглэгээтэй **4** шалгалт бий (#2 хуурамч гарын үсэг `critical`, #4 хугацаа дууссан токен `high`, #5 introspection `low`, #6 нийлмэл байдал `medium`), эдгээрийн **2 нь ноцтой (`deliberate_criticals = 2`)** буюу #2 ба #4. Харин **дэд бүтцийн** олдвор нь **2** (#8 InfluxDB `--without-auth` `high` буюу `infra_criticals = 1`, #9 Registry танилтгүй `medium`). Эдгээрийг ялгаж дүгнэх шалтгаан нь шийдвэрлэх аргаасаа хамаарна: санаатай эмзэг байдлууд нь API-ийн **кодонд** (`decode_token`, `strawberry.extensions`) засвар хийснээр шийдэгддэг бол дэд бүтцийн олдворууд нь серверийн **тохиргоо ба архитектурт** (`docker-compose.yml`-д InfluxDB токен асаах, Registry-д mTLS/API түлхүүр нэмэх) засагддаг.

5. **`algorithms=["RS256"]` заахгүй үеийн `alg: none` ба `alg: HS256` халдлага:**  
   - **`alg: none` халдлага:** Халдагч JWT толгойд `"alg": "none"` гэж бичээд гарын үсгийн хэсгийг хоосон орхино. Хэрэв шалгагч номын сан зөвшөөрөгдсөн алгоритмын жагсаалтыг хатуу заагаагүй бол токены гарын үсгийг шалгалгүйгээр payload дахь дурын `admin` эрхийг хүлээн зөвшөөрнө.  
   - **`alg: HS256` (Algorithm Confusion) халдлага:** Сервер RS256 ассиметрик түлхүүрийн **нийтийн түлхүүрийг** JWKS endpoint-оор ил тараадаг. Халдагч толгойг `"alg": "HS256"` (симметрик HMAC) болгон өөрчилж, серверийн нийтийн түлхүүрийг HMAC нууц түлхүүр болгон ашиглаж хуурамч токен гарын үсэглэнэ. Зөвшөөрөгдсөн алгоритмыг `["RS256"]`-аар хязгаарлаагүй үед шалгагч ижил нийтийн түлхүүрээр HS256-г шалгаад зөв гэж хүлээн авч болно (RFC 8725 §3.1).

6. **JWT токен цуцлах (revocation) яагаад хэцүү вэ ба Лаб 2/MQTT-тай холбох нь:**  
   JWT нь **төлөвгүй (stateless)** тул сервер дээр идэвхтэй session хадгалдаггүй — криптограф гарын үсэг нь зөв бөгөөд `exp` дуусаагүй л бол хүлээн зөвшөөрөгдөнө. Тиймээс хугацаанаас нь өмнө хүчингүй болгохын тулд богино хугацаатай access token + refresh token цуцлалт, Redis/DB дээрх **хар жагсаалт (revocation list / `jti`)**, эсвэл OIDC Token Introspection ашиглах шаардлагатай болдог. Энэ нь Лаб 2-ын X.509 сертификат цуцлалт (CRL / OCSP-ээр түгээж шалгах, Хүснэгт 2.7) болон EMQX-ийн MQTT session/ACL цуцлалттай (брокер дээр төлөв хадгалж холболтыг таслах) яг ижил буюу **тарасны дараа хүчингүй болгохын тулд төвлөрсөн төлөв (state) зайлшгүй шаарддаг** асуудал юм.

7. **Шууд хандалт (`:8090`, `:8181`) ба Zero Trust хамгаалалт (Хүснэгт 7.7 ба 7.8):**  
   Хэрэв `viewer` эрхтэй хэрэглэгч эсвэл халдагч `localhost:8090` (Registry) эсвэл `localhost:8181` (InfluxDB) руу шууд хандаж бүх төхөөрөмжийн бүртгэл, телеметрийг уншиж чадаж байвал GraphQL давхарга дахь RBAC нь зөвхөн нэг цэгийн шалгалт болж, тойрон гарах боломжтой тул **defence in depth** алдагдана. Zero Trust загварт үүнийг Хүснэгт 7.8-ын гурван шаардлагаар хаана: (1) Registry болон InfluxDB дээр **үйлчилгээний танилт (токен эсвэл mTLS)** идэвхжүүлэх, (2) **Хамгийн бага эрхийн зарчмаар** зөвхөн GraphQL болон зөвшөөрөгдсөн үйлчилгээнүүдэд унших/бичих эрх өгөх, (3) **Дотоод портуудыг хостод ил гаргахгүй тусгаарлаж**, бүх хүсэлтийг аудит логт бүртгэх.

---

## 5. Тулгарсан асуудал ба шийдэл

| Асуудал | Шалтгаан | Шийдсэн арга | Хугацаа |
|---|---|---|---|
| `lab07/out/05-polling.txt` файл 0 байт хоосон үлдсэн | `timeout 60` polling командын гаралтыг файл руу бичих үед утга дамжуулалт хийгдээгүй эсвэл гүйцэд хадгалагдаагүй | Тайланд хуурамч тоо зохиолгүй 0 байт болохыг ил тод бүртгэж, polling/WebSocket-ийн архитектурын харьцуулалтыг тусгав | 5 мин |
| `main.py` доторх `decode_token` / `_jwks`-ийн дутуу импорт | `jwt.decode`, `JWTError`, `_VERIFY`, `time.time()` ашигласан боловч файлын эхэнд `import time`, `from jose import JWTError, jwt`, `_VERIFY` тогтмол нэмэгдээгүй үлдсэн | Энэхүү тайланд (болон Хүснэгт 7.6-д) зөрүүг тодорхой баримтжуулав; `python-jose` ба `_VERIFY`-г нөхөж дахин барьсны дараа `security_tests.py` ажиллуулах шаардлагатай | 10 мин |
| Dex статик хэрэглэгчид `groups` claim ирэхгүй байх | `stack/dex/config.yaml`-ийн `staticPasswords` нь бүлгийн талбар дэмждэггүй | `main.py`-д имэйлээр үүрэг оноох (б) хувилбар ба Dex-ийн LDAP/GitHub холбогч (а) хувилбарыг Хүснэгт 7.1–7.2-д харьцуулж шинжилсэн | 15 мин |
| `security-before/after.json` ба REST/GraphQL хэмжилтийн файлууд `lab07/out/`-д хадгалагдаагүй | `04-deviceStats.json`-оос бусад терминалын хэмжилтүүдийг файл болгон хадгалаагүй | Зөвхөн `04-deviceStats.json` (`samples=333`, `avg=21.832`) болон код дахь баталгаажсан өөрчлөлтүүдийг үнэн зөвөөр тусгав | 10 мин |

---

## 6. Ашигласан эх сурвалж

- Dex Documentation — OAuth2 Grants, Local Connector, Scopes & Claims, Tokens: https://dexidp.io/docs/configuration/oauth2/ · https://dexidp.io/docs/connectors/local/ · https://dexidp.io/docs/configuration/tokens/
- OpenID Connect Core 1.0 (§3.1.3.7) & Discovery 1.0: https://openid.net/specs/openid-connect-core-1_0.html
- IETF RFC 7515 (JWS), RFC 7519 (JWT), RFC 8725 (JWT Best Current Practices): https://www.rfc-editor.org/rfc/rfc8725
- Strawberry GraphQL Extensions (`QueryDepthLimiter`, `MaxAliasesLimiter`, `MaxTokensLimiter`, `DisableIntrospection`) & FastAPI integration: https://strawberry.rocks/docs/extensions/max-aliases-limiter
- FastAPI WebSockets & `paho-mqtt` 2.x: https://fastapi.tiangolo.com/advanced/websockets/
- InfluxDB 3 Core — HTTP SQL API (`/api/v3/query_sql`), Parameterized Queries (`$device`), Configuration Options (`--without-auth`): https://docs.influxdata.com/influxdb3/core/query-data/sql/parameterized-queries/
- **Хиймэл оюуны туслах хэрэгсэл:** Тайлангийн бүтэц, `lab07/graphql-api/main.py` ба `lab07/security_tests.py`-ийн кодын өөрчлөлтийг `lab07/README.md`-ийн шаардлагатай тулган шалгахад ашигласан; бүх тоо баримтыг `lab07/out/04-deviceStats.json`, `lab01/out/sysinfo-*.txt` болон эх кодуудтай нэгбүрчлэн тулгаж баталгаажуулсан.

---

## 7. Хэмжилтийн файлууд

`lab07/out/` хавтсанд байгаа файлууд:
- [04-deviceStats.json](file:///C:/Users/user/.gemini/antigravity/scratch/CNC302_TEAM06/lab07/out/04-deviceStats.json) — `deviceStats(device: "dev0003", hours: 24)` GraphQL хариу (`143` байт, `samples: 333`, `avg: 21.832135135135136`)
- [05-polling.txt](file:///C:/Users/user/.gemini/antigravity/scratch/CNC302_TEAM06/lab07/out/05-polling.txt) — хоосон файл (`0` байт)
- `.gitkeep` — хавтас хадгалах хоосон файл (`0` байт)

Холбогдох код ба тохиргооны файлууд:
- [main.py](file:///C:/Users/user/.gemini/antigravity/scratch/CNC302_TEAM06/lab07/graphql-api/main.py) — GraphQL API, `DeviceStats` / `device_stats_py`, SQL параметржүүлэлт, Strawberry хязгаарлалт, WebSocket `/ws/telemetry`, `decode_token` / `_jwks`
- [requirements.txt](file:///C:/Users/user/.gemini/antigravity/scratch/CNC302_TEAM06/lab07/graphql-api/requirements.txt) — `paho-mqtt>=2.1,<3` нэмэгдсэн хамаарлын жагсаалт
- [security_tests.py](file:///C:/Users/user/.gemini/antigravity/scratch/CNC302_TEAM06/lab07/security_tests.py) — аюулгүй байдлын 9 автомат шалгалт

---

## Хавсралт — `lab07/graphql-api/main.py` өөрчлөлтийн diff тойм

```diff
--- a/lab07/graphql-api/main.py
+++ b/lab07/graphql-api/main.py
@@ -85,36 +90,57 @@ ANONYMOUS = Principal(subject="anonymous", roles=[])
 def decode_token(token: str) -> Principal:
-    from jose import jwt
-    claims = jwt.get_unverified_claims(token)   # ← ЭМЗЭГ
+    try:
+        claims = jwt.decode(token, _jwks(), **_VERIFY)
+    except JWTError:
+        claims = jwt.decode(token, _jwks(force=True), **_VERIFY)
...
-async def influx_sql(q: str) -> list[dict]:
+async def influx_sql(q: str, params: Optional[dict] = None) -> list[dict]:
+    payload = {"db": INFLUX_DB, "q": q, "format": "json"}
+    if params is not None:
+        payload["params"] = params
...
+exts = [
+    QueryDepthLimiter(max_depth=6),
+    MaxAliasesLimiter(max_alias_count=15),
+    MaxTokensLimiter(max_token_count=1000),
+]
+if os.environ.get("ENV", "production") == "production":
+    exts.append(DisableIntrospection())
+schema = strawberry.Schema(query=Query, mutation=Mutation, extensions=exts)
```
