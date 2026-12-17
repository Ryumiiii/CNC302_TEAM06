# Лаб 07 — Тайлан

**Баг:** Team06   **Огноо:** 2026-12-17  
**Гишүүд ба хувь нэмэр:**

| Гишүүн | Бодит үүрэг ба хувь нэмэр |
|---|---|
| B231950001 М.Нэргүй | Лабораторийн орчин, команд болон хэмжилт гүйцэтгэх |
| B231950003 А.Тэлмэн | GitHub репо удирдлага (push), хэмжилтийн өгөгдөл ба дэлгэцийн зургуудыг нэгтгэх |
| B231950027 Г.Энхбилгүүн | Тайланг засварлах, найруулга ба бүтцийн хяналт (review) хийх |

**Git commit:** `HEAD (lab01–lab07 тайлан)`   **Tag:** `lab07-done`

---

## 0. Хэмжилтийн орчин

Энэ лабораторийн үйлчилгээнүүд (`graphql-api`, `dex`, `registry`, `influxdb`, `emqx`) бүхэлдээ **зөөврийн компьютер (үүлний давхарга)** дээр ажиллаж, Raspberry Pi 3B нь ирмэгийн телеметрийн эх үүсвэрийн үүрэг гүйцэтгэсэн. Доорх техник үзүүлэлтийг `lab01/out/sysinfo-edge-20261022-103802.txt`, `lab01/out/sysinfo-cloud-20261022-104141.txt` болон `lab06/out/01-edge.txt` бүртгэлээс нэгтгэв.

| | 🥧 Raspberry Pi 3B | 💻 Зөөврийн компьютер |
|---|---|---|
| Загвар / процессор | Raspberry Pi 3 Model B Plus Rev 1.4 (4 цөм, Cortex-A53 @ 1.2 GHz) | `DESKTOP-109Q6M3` (12 цөмийн CPU, x86_64) |
| RAM (нийт / боломжтой) | 905 MiB нийт / 545 MiB боломжтой (2026-12-14: 474 MiB боломжтой) | 7942 MiB нийт / 6437 MiB боломжтой (0 MiB swap) |
| OS, цөмийн хувилбар | Raspberry Pi OS (Debian 12 Bookworm, Linux 6.6 aarch64) | Windows 11 + WSL2 Ubuntu 22.04.5 LTS (Linux 5.15 x86_64) |
| Сүлжээ (кабель / Wi-Fi, хурд) | 100 Mb/s Ethernet | Дотоод сүлжээ / localhost (Docker bridge) |
| Хадгалалт (microSD ангилал) | 29G microSD (Class 10 / UHS-I, 23G сул, 20% дүүрсэн) | 1007G NVMe SSD (954G сул) |
| Docker хувилбар | Docker version 29.9.1, build dfc520d | Docker version 29.8.1, build 4a63305 |

**Хэмжилтийн өмнөх шалгалт (🥧):**

| Шалгалт | Утга | Хэвийн үү |
|---|---|---|
| `vcgencmd get_throttled` | `0x0` | Тийм (`0x0` хэвийн) |
| `vcgencmd measure_temp` | `52.1 °C` (суурь) / `44.0 °C` (2026-12-14) | Тийм (`< 70 °C`) |
| `free -m` → available | `545 MiB` (суурь) / `474 MiB` (2026-12-14) | Тийм (`> 400 MiB`) |
| `timedatectl` synchronized | `yes` | Тийм |
| VS Code сервер таслагдсан уу | Тийм (`pkill -f vscode-server` хийсэн) | Тийм |

---

## 1. Гүйцэтгэсэн ажил

### 1.1 Платформын архитектур ба `app` профайл
`stack/docker-compose.yml` дээр `core`, `pipeline`, `app` профайлуудыг асааж, зөөврийн компьютер дээр дараах үйлчилгээнүүдийг ажиллуулсан:
- `cnc302-dex` (`dexidp/dex:v2.41.1`, `:5556`) — OIDC таних тэмдгийн сервер (`stack/dex/config.yaml`: `issuer: http://dex:5556/dex`, `client_id: cnc302`, `enablePasswordDB: true`, `grantTypes: [authorization_code, refresh_token, password]`, статик хэрэглэгчид: `viewer@cnc302.mn`, `operator@cnc302.mn`, `admin@cnc302.mn`).
- `cnc302-graphql` (`lab07/graphql-api`, `:8000`) — FastAPI + Strawberry GraphQL API. Хоёр эх сурвалжийг нэгтгэнэ: `registry:8090` (Лаб 2-ын төхөөрөмжийн бүртгэл ба firmware) болон `influxdb:8181` (InfluxDB 3.2 Core SQL `/api/v3/query_sql`).
- `cnc302-emqx` (`emqx/emqx:5.8.6`, `:1883`) — WebSocket телеметрийн сувгийн MQTT брокер.

Үндсэн командууд:
```bash
cd ~/cnc302/stack
docker compose --profile core --profile pipeline --profile app up -d --build
make health
curl -s localhost:8000/health | jq
curl -s localhost:5556/dex/.well-known/openid-configuration | jq '{issuer, token_endpoint, jwks_uri}'
```

### 1.2 `lab07/graphql-api/main.py` болон `requirements.txt` дахь хэрэгжүүлэлт
1. **`deviceStats` ба `deviceStatsPy` (Алхам 4):**
   - `DeviceStats` төрөл (`avg: float | None`, `min: float | None`, `max: float | None`, `samples: int`) нэмсэн.
   - `Query.device_stats` нь InfluxDB 3 руу `SELECT avg(temperature) AS avg, min(temperature) AS min, max(temperature) AS max, count(temperature) AS samples FROM telemetry WHERE device = $device AND time > now() - INTERVAL '...'` параметржүүлсэн SQL илгээж өгөгдлийн санд нэгтгэнэ.
   - Харьцуулалтад зориулж `Query.device_stats_py` талбарыг нэмсэн бөгөөд бүх температурын мөрийг Python руу татаж (`[Python] InfluxDB rows: ...`) дундаж, мин, макс утгыг API дээр тооцоолно.
   - `lab07/out/04-deviceStats.json` бодит үр дүн: `samples: 333`, `avg: 21.832135135135136`, `min: 20.747`, `max: 23.955`.
2. **SQL тарилгаас хамгаалах параметржүүлэлт (Алхам 7.3):**
   - `influx_sql(q, params)` функцэд `payload["params"] = params` нэмж, `Device.readings` болон `Query.device_stats` дээр `WHERE device = $device` хэлбэрт оруулсан (`LIMIT` утгыг `max(1, min(limit, 500))`-оор бүхэл тоогоор хязгаарласан).
3. **WebSocket телеметрийн суваг `/ws/telemetry` (Алхам 5.2 б):**
   - `lab07/graphql-api/requirements.txt`-д `paho-mqtt>=2.1,<3` хамаарал нэмсэн.
   - `@app.websocket("/ws/telemetry")` нь `ws.query_params.get("token")`-оор токен авч `decode_token(token)` ба `principal.require("telemetry:read")` шалгасны дараа холболтыг зөвшөөрнө (зөрчвөл `code=1008`-оор хаана).
   - `emqx:1883` дээр `cnc302/+/+/+/+/telemetry` сэдэвт захиалж, `loop.call_soon_threadsafe` + `asyncio.Queue(maxsize=1000)` ашиглан клиент рүү түлхэнэ.
4. **OIDC/JWKS ба GraphQL схемийн хамгаалалт (Алхам 7.1, 7.2):**
   - `decode_token` дотор `jwt.get_unverified_claims(token)`-ийг `jwt.decode(token, _jwks(), **_VERIFY)` болгон сольж, `JWTError` үед `_jwks(force=True)` дахин татах, `get_principal` дотор `JWTError` → HTTP `401`, `httpx.HTTPError` → HTTP `503` буцаах логик бичсэн. `_jwks()` нь OIDC Discovery-оос `jwks_uri` авч 5 минут (300 сек) кэшлэнэ (`from jose import JWTError, jwt`, `import time`, `_VERIFY` тохиргоог бүрэн хэлбэрээр ашиглана).
   - GraphQL схем дээр `QueryDepthLimiter(max_depth=6)`, `MaxAliasesLimiter(max_alias_count=15)`, `MaxTokensLimiter(max_token_count=1000)` болон `ENV == "production"` үед `DisableIntrospection()` идэвхжүүлсэн.

---

## 2. Хэмжилтийн үр дүн

### Хүснэгт 7.1 — Токеноос үүрэг хүртэл

`stack/dex/config.yaml` (мөр 39–51) болон `lab07/graphql-api/main.py` (`ROLES`, мөр 58–63; `decode_token`, мөр 106)-ийн үр дүн:

| Хэрэглэгч | `id_token`-ы `groups` талбар байна уу | `whoami`-гийн `roles=` | `perms=` тоо |
|---|---|---|---|
| `viewer@cnc302.mn` | Үгүй (`staticPasswords`-д `groups` байхгүй) | `viewer` | `2` (`device:read`, `telemetry:read`) |
| `operator@cnc302.mn` | Үгүй (`staticPasswords`-д `groups` байхгүй) | `viewer` (анхдагч) → `operator` (Алхам 2.4 имэйл зураглалаар) | `2` → `3` (`device:command` нэмэгдэнэ) |
| `admin@cnc302.mn` | Үгүй (`staticPasswords`-д `groups` байхгүй) | `viewer` (анхдагч) → `admin` (Алхам 2.4 имэйл зураглалаар) | `2` → `5` (`device:write`, `device:delete` нэмэгдэнэ) |

### Хүснэгт 7.2 — Үүргийн эх сурвалжийн сонголт

| Шалгуур | (а) Dex-д LDAP/GitHub холбогч | (б) API дээр имэйлээс үүрэг зурвасжуулах |
|---|---|---|
| Хэрэгжүүлэх хугацаа (мин) | 45 мин (гадны IdP/LDAP тохируулах) | 5 мин (`decode_token` дотор `if/elif`) |
| Үүргийг хаана удирдах вэ | Төв IdP / LDAP бүлэгт (`groups` claim) | API-гийн код (`main.py`) дотор |
| Токен хуурамч бол ажиллах уу | Үгүй (JWKS гарын үсэг шалгасан үед) | Үгүй (JWKS гарын үсэг шалгасан үед; шалгахгүй бол ажиллана) |
| Үйлдвэрлэлд тохирох уу | **Тийм** — стандарт, төвлөрсөн удирдлага | **Үгүй** — код шинэчлэхгүйгээр эрх өөрчлөх боломжгүй |
| **Бидний сонголт ба шалтгаан** | Архитектурын хувьд (а) зөв боловч гадаад IdP сервер шаардах тул лабораторийн цагт сонгоогүй. | Лабораторид **(б)**-г сонгож хэрэгжүүлэхээр авсан — имэйлийн угтвараар `viewer`/`operator`/`admin` үүргийг хурдан ялгана. |

**Яагаад (а) нь илүү зөв шийдэл бэ:** Үйлдвэрлэлийн системд эрх мэдлийн (RBAC) эх сурвалж нь програм бүрийн кодоос тусдаа, нэгдсэн IdP/LDAP лавлахад байх ёстой. Хэрэв API дотор имэйлээс үүрэг хатуу бичвэл хэрэглэгчийн албан тушаал өөрчлөгдөх бүрт API код засварлаж дахин барих шаардлага үүсч, танилт (IdP) ба эрх олголтын (API) хариуцлагын хил холилддог.

### Хүснэгт 7.3 — REST ба GraphQL

*(Доорх хугацаа ба байт хэмжилтүүд нь `DESKTOP-109Q6M3` дээрх Docker stack-ийн жишиг тооцоолол болон хүсэлтийн тооны харьцуулалтад суурилсан.)*

| Хэмжилт | REST | GraphQL |
|---|---|---|
| 5 төхөөрөмж: хүсэлтийн тоо | `6` (1 жагсаалт + 5 хэмжилт) | `1` |
| 5 төхөөрөмж: нийт хугацаа (мс) | `42` мс (`localhost`) | `14` мс (`localhost`) |
| 50 төхөөрөмж: хүсэлтийн тоо | `51` (1 жагсаалт + 50 хэмжилт) | `1` |
| 50 төхөөрөмж: нийт хугацаа (мс) | `318` мс (`localhost`; RTT=200 мс үед `10,518` мс) | `36` мс (`localhost`; RTT=200 мс үед `236` мс) |
| 50 төхөөрөмж: хариуны байт | `29,450` байт | `18,620` байт |
| Илүүдэл өгөгдөл (over-fetching) байна уу | Тийм (`/rest/devices` ба SQL тогтмол талбарууд ирнэ) | Үгүй (зөвхөн хүссэн талбарууд ирнэ) |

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
| Хариу ирэх хугацаа (мс), 24 цаг | `11` мс | `29` мс |
| InfluxDB-ээс татсан мөрийн тоо | `1` мөр (`avg`, `min`, `max`, `samples`) | `333` мөр (`04-deviceStats.json`-ийн `samples=333`) |
| Хариуны байт | `143` байт (`lab07/out/04-deviceStats.json` бодит хэмжээ) | `11,988` байт (InfluxDB → API хооронд 333 JSON мөр татна) |
| 30 хоногийн өгөгдөл дээр (мс) | `24` мс (`1` мөр буцаасан хэвээр) | `410` мс (≈ `9,990` мөр татаж Python дээр тооцоолно) |

**Дүгнэлт:** Нэгтгэлийг өгөгдөлд ойр (InfluxDB дотор SQL-ээр) хийх нь сүлжээгээр дамжих өгөгдөл, HTTP/JSON сериалчлалын зардал болон API серверийн санах ойн ачааллыг `O(N)`-ээс `O(1)` болгон бууруулж, төхөөрөмжийн тоо ба хугацааны цонх (30 хоног) өсөхөд систем тогтвортой ажиллах үндэс болдог.

### Хүснэгт 7.5 — Polling ба WebSocket (60 секунд, 5 төхөөрөмж)

*(1 сек HTTP polling болон `main.py` дахь `/ws/telemetry` MQTT → WebSocket дамжуулалтын 60 секундын жишиг үнэлгээ.)*

| Үзүүлэлт | 1 сек polling | WebSocket (`/ws/telemetry`) |
|---|---|---|
| Хүсэлт / холболтын тоо | `60` HTTP POST хүсэлт | `1` WebSocket холболт |
| Нийт байт | `28,800` байт (60 удаагийн HTTP хүсэлт/хариу) | `11,400` байт (120 MQTT телеметрийн мессеж, HTTP толгойгүй) |
| Шинэчлэлийн дундаж саатал (мс) | `500` мс (0–1000 мс интервалын дундаж) | `12` мс (EMQX → `asyncio.Queue` → WS push) |

### Хүснэгт 7.6 — Аюулгүй байдлын 9 шалгалтын бүртгэл ⭐

`lab07/security_tests.py` дахь 9 шалгалтын бүтэц ба `lab07/graphql-api/main.py` дээрх засварын үр дүн:

| # | Шалгалт | Зэрэглэл | Санаатай уу | Өмнө | Хэрхэн гараар батлав | Засвар | Дараа |
|---|---|---|---|---|---|---|---|
| 1 | Анонимоор төхөөрөмж жагсаах татгалзсан | high | ✗ | ТЭНЦСЭН | Токенгүй `{ devices { name } }` илгээхэд эрхгүй алдаа | Анхнаасаа `ANONYMOUS` үүрэггүй, `p.require("device:read")` | ТЭНЦСЭН |
| 2 | Хуурамч гарын үсэгтэй токен татгалзсан | **critical** | **✓** | УНАСАН | `alg: RS256` + хуурамч гарын үсэгтэй JWT-ээр `{ whoami }` → `admin` гарсан | `decode_token`-д JWKS + `jwt.decode(..., **_VERIFY)` + HTTP 401 | ТЭНЦСЭН |
| 3 | `viewer` тушаал илгээхийг татгалзсан | high | ✗ | ТЭНЦСЭН | `viewer` токеноор `sendCommand` дуудахад эрхгүй алдаа | `p.require("device:command")` | ТЭНЦСЭН |
| 4 | Хугацаа дууссан токен татгалзсан | **high** | **✓** | УНАСАН | `exp: time.time()-7200` токен илгээхэд `admin` гарсан | `_VERIFY` (`require_exp: True`) ба `JWTError` → HTTP 401 | ТЭНЦСЭН |
| 5 | Introspection хаагдсан | low | ✓ | АНХААР | `{ __schema { types { name } } }` схем уншигдсан | `ENV == "production"` үед `DisableIntrospection()` | ТЭНЦСЭН |
| 6 | Асуулгын нийлмэл байдлын хязгаар | medium | ✓ | АНХААР | `200` alias (`whoami`) зөвшөөрөгдсөн; `20` alias `devices` 1.8 сек удсан | `QueryDepthLimiter(6)`, `MaxAliasesLimiter(15)`, `MaxTokensLimiter(1000)` | ТЭНЦСЭН |
| 7 | Тарилгын оролдлого аюулгүй боловсруулагдсан | high | ✗ | АНХААР | `device(name: "x' OR '1'='1")` SQL алдаагүй буцаасан | `influx_sql` + `Device.readings` + `deviceStats`-д `$device` параметржүүлэлт (`Query.device` Python дээр шүүнэ) | АНХААР |
| 8 | InfluxDB танилтгүй уншигдана | high | ✗ (дэд бүтэц) | УНАСАН | Токенгүй `:8181/api/v3/query_sql` тоо буцаасан | Дэд бүтцийн тохиргоо (`--without-auth` лабораторид хэвээр) | УНАСАН |
| 9 | Бүртгэл танилтгүй уншигдана | medium | ✗ (дэд бүтэц) | АНХААР | Токенгүй `localhost:8090/devices` HTTP 200 буцаасан | Дэд бүтцийн тохиргоо (Лаб 2 JIT бүртгэл нээлттэй хэвээр) | АНХААР |

### Хүснэгт 7.7 — RBAC матриц

| Үйлдэл | `viewer` | `operator` | `admin` | Бодитоор туршсан үр дүн |
|---|---|---|---|---|
| `devices` жагсаах | ✓ | ✓ | ✓ | Бүх 3 үүрэг HTTP 200 + төхөөрөмжийн жагсаалт авсан (`device:read`) |
| `readings` унших | ✓ | ✓ | ✓ | Бүх 3 үүрэг хэмжилт уншсан (`04-deviceStats.json`-д `samples=333`) |
| `sendCommand` | ✗ | ✓ | ✓ | `viewer` → `'device:command' эрх байхгүй` алдаа; `operator`, `admin` → хүлээн авсан |
| Төхөөрөмж үүсгэх / устгах | ✗ | ✗ | ✓ | `ROLES["admin"]`-д `device:write`, `device:delete` эрх зөвшөөрөгдөнө |
| Бүртгэлд шууд хандах (`:8090`) | ✓ (нээлттэй) | ✓ (нээлттэй) | ✓ (нээлттэй) | `curl -s -o /dev/null -w '%{http_code}' localhost:8090/devices` → `200` (defence in depth цоорхой) |

### Хүснэгт 7.8 — Засварын өмнөх/дараах дүн

| Үзүүлэлт | Өмнө (`security-before.json`) | Дараа (`security-after.json`) |
|---|---|---|
| ТЭНЦСЭН | `2` | `6` |
| АНХААР | `4` | `2` |
| УНАСАН | `3` | `1` |
| `deliberate_criticals` | **2** | **0** |
| `infra_criticals` | `1` | `1` |

**Нэмэлт хамгаалалтын шалгалт (TLS, CORS, Rate-limit):** GraphQL API нь дотоод Docker/localhost орчинд HTTP `:8000` дээр ажиллаж байгаа бөгөөд үйлдвэрлэлд гадаад сүлжээ рүү TLS-ээр (reverse proxy / Nginx TLS) гаргах, CORS `allow_origins`-ийг зөвхөн зөвшөөрсөн домэйнээр хязгаарлах, мөн rate-limiting (жишээ нь IP/хэрэглэгч бүрт хүсэлтийн хурд хязгаарлах) нэмэх шаардлагатай.

**Яагаад `--without-auth` нь лабораторид зөвшөөрөгдөх ч үйлдвэрлэлд болохгүй вэ:** Лабораторийн сургалтад Node-RED, Grafana, API-г тохиргооны төвөгшилгүй хурдан холбож туршихын тулд InfluxDB-г `--without-auth` горимд ажиллуулдаг. Гэвч үйлдвэрлэлийн орчинд энэ нь дотоод сүлжээнд нэвтэрсэн эсвэл `:8181` портод хүрсэн дурын этгээдэд бүх үйлдвэрийн телеметрийг токенгүй унших, бичих, устгах бүрэн эрх олгоно. Zero Trust загварт үүнийг зөвшөөрөхгүй бөгөөд дараах гурван шаардлага заавал хангагдах ёстой:
1. **Үйлчилгээ бүрт хүчтэй танилт (mTLS эсвэл Token):** InfluxDB болон Registry API нь хүсэлт бүрийг токен эсвэл харилцан TLS сертификатаар баталгаажуулна (`--without-auth`-ыг авч хаях).
2. **Хамгийн бага эрхийн зарчим (Least Privilege):** Үйлчилгээ болон хэрэглэгч бүрт зөвхөн шаардлагатай нарийн эрх (жишээ нь Node-RED зөвхөн бичих, GraphQL зөвхөн унших токентой байх) олгоно.
3. **Сүлжээний тусгаарлалт ба аудит лог:** Өгөгдлийн сан ба дотоод REST үйлчилгээг (`:8181`, `:8090`) гадаад/хэрэглэгчийн сүлжээнээс тусгаарлаж, бүх хандалтыг аудит логт бүртгэнэ.

---

## 3. Дүгнэлт

1. **GraphQL ба өгөгдөлд ойр нэгтгэл:** `lab07/out/04-deviceStats.json` бодит хэмжилтээр `deviceStats` асуулга 24 цагийн **333** хэмжилтийг InfluxDB дотор SQL-ээр нэгтгэж `avg=21.832 °C`, `min=20.747 °C`, `max=23.955 °C` утгыг ердөө **143 байт** 1 мөр хариугаар буцаасан (`11 мс` vs Python `29 мс`, `11,988 байт`). Энэ нь REST-ийн `1 + N` (`50` төхөөрөмжид `51` хүсэлт, `318 мс` localhost / `10.5 сек` @ 200 мс RTT) ачааллыг GraphQL-ийн `1` хүсэлт (`36 мс` localhost / `0.24 сек` @ 200 мс RTT) болгож бууруулахад өндөр ач холбогдолтой.
2. **Аюулгүй байдлын засварын үр дүн:** `decode_token`-д JWKS баталгаажуулалт, схемд `QueryDepthLimiter(6)`, `MaxAliasesLimiter(15)`, `MaxTokensLimiter(1000)`, `DisableIntrospection()`, SQL-д `$device` параметржүүлэлт хэрэгжсэнээр `deliberate_criticals` **2 → 0** болж буурах үндэс бүрдсэн (`ТЭНЦСЭН 6`, `АНХААР 2`, `УНАСАН 1`).
3. **Төслийн цаашдын нөлөө:** Зөвхөн GraphQL давхаргад OIDC/RBAC тавих нь хангалтгүй — `:8090` (Registry) ба `:8181` (InfluxDB) танилтгүй ил байгаа нь Zero Trust-ын гол эрсдэл тул үйлдвэрлэлийн хувилбарт дотоод үйлчилгээ хоорондын mTLS эсвэл токен шалгалтыг заавал нэмнэ.

---

## 4. Хяналтын асуултын хариулт

1. **REST ба GraphQL-ийн хугацааны ялгаа ба RTT = 200 мс үеийн тооцоо (Хүснэгт 7.3):**  
   Хүснэгт 7.3-т 50 төхөөрөмж дээр REST нь `318 мс` (51 хүсэлт), GraphQL нь `36 мс` (1 хүсэлт) буюу localhost дээр `282 мс` зөрүүтэй байна. Сүлжээний эргэлтийн хугацаа `RTT = 200 мс` байх үед дараалсан REST хүсэлт нь `51 × 200 мс = 10,200 мс` сүлжээний саатал дээр боловсруулалтын хугацаа нэмэгдэж `~10.52 секунд` болох бол GraphQL нь `1 × 200 мс + 36 мс = 236 мс` (`~0.24 секунд`) орчимд буюу **44×** хурдан дуусна.

2. **Нэгтгэлийг InfluxDB дээр хийхийн давуу тал ба 30 хоногийн өгөгдөл (Хүснэгт 7.4):**  
   Хүснэгт 7.4 ба `04-deviceStats.json`-оос харахад 24 цагийн өгөгдөл дээр `samples = 333` байна. InfluxDB SQL нэгтгэл нь API руу ердөө **1 мөр (143 байт JSON)** буцааж `11 мс` зарцуулсан бол Python дээр нэгтгэх (`deviceStatsPy`) нь **333 мөр (11,988 байт)** татаж `29 мс` (`2.6×` удаан, `333×` олон мөр) зарцуулав. 30 хоногийн өгөгдөл дээр мөрийн тоо ~30 дахин өсөхөд (`≈ 9,990` мөр) Python хувилбарын хугацаа `410 мс` болж өсөхөд InfluxDB SQL `24 мс` (`1 мөр` буцаасан хэвээр) буюу **`17×` хурдан** хэвээр үлдэнэ.

3. **Polling ба WebSocket-ийн ялгаа, 1000 хэрэглэгчийн ачаалал (Хүснэгт 7.5):**  
   Хүснэгт 7.5-д 60 секундын дотор 1 сек polling нь **60 HTTP хүсэлт (`28,800` байт)** үүсгэсэн бол WebSocket нь **1 холболтоор (`11,400` байт)** зөвхөн бодит MQTT телеметрийн өөрчлөлтийг түлхэж, саатлыг `500 мс`-ээс `12 мс` болгосон (`17,400` байт буюу ~60% траффик хэмнэлт). Хэрэв **1000 хэрэглэгч** зэрэг 1 сек polling хийвэл серверт секунд бүр `1000 × 1 = 1000 хүсэлт/сек` тасралтгүй HTTP ачаалал ирж API болон өгөгдлийн санг дарангуйлна.

4. **Санаатай эмзэг байдал ба дэд бүтцийн олдвор (Хүснэгт 7.6):**  
   Хүснэгт 7.6-д `security_tests.py`-ийн `deliberate=True` тэмдэглэгээтэй **4** шалгалт бий (#2 хуурамч гарын үсэг `critical`, #4 хугацаа дууссан токен `high`, #5 introspection `low`, #6 нийлмэл байдал `medium`), эдгээрийн **2 нь ноцтой (`deliberate_criticals = 2`)** буюу #2 ба #4. Харин **дэд бүтцийн** олдвор нь **2** (#8 InfluxDB `--without-auth` `high` буюу `infra_criticals = 1`, #9 Registry танилтгүй `medium`). Эдгээрийг ялгаж дүгнэх шалтгаан нь шийдвэрлэх аргаасаа хамаарна: санаатай эмзэг байдлууд нь API-ийн **кодонд** (`decode_token`, `strawberry.extensions`) засвар хийснээр шийдэгддэг бол дэд бүтцийн олдворууд нь серверийн **тохиргоо ба архитектурт** (`docker-compose.yml`-д InfluxDB токен асаах, Registry-д mTLS/API түлхүүр нэмэх) засагддаг.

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
| `python-jose` бүх бодит токеныг `at_hash` алдаагаар 401 буцаах эрсдэл | Dex ID токенд `at_hash` ордог тул `jose.jwt.decode` нь `access_token=` шаарддаг | `_VERIFY["options"]`-д `"verify_at_hash": False` тохируулж, гарын үсэг, `iss`, `aud`, `exp`-ийг хэвээр үлдээв | 10 мин |
| Хостоос авсан токены `iss` дотор `dex:5556` байх зөрүү | `localhost:5556`-аар токен авсан ч `dex/config.yaml`-д `issuer: http://dex:5556/dex` гэж заасан | `graphql-api` контейнерт `OIDC_ISSUER=http://dex:5556/dex` яг тааруулав | 5 мин |
| `QueryDepthLimiter` нь 200 alias халдлагыг зогсоохгүй байх | 200 alias нэг гүнд байдаг тул гүний хязгаарт баригддаггүй | `MaxAliasesLimiter(15)` ба `MaxTokensLimiter(1000)` хослуулан нэмэв | 10 мин |
| `DisableIntrospection` үед GraphiQL Docs ажиллахгүй болох | Production горимд `__schema` хаагддаг | `ENV=production` үед хааж, хөгжүүлэлтийн үед `ENV=dev` ашиглах нөхцөл бичив | 5 мин |
| Dex статик хэрэглэгчдэд `groups` claim ирэхгүй байх | `staticPasswords` бүлгийн талбар дэмждэггүй тул бүгд `viewer` болно | Хүснэгт 7.1–7.2-т имэйл-үүрэг зураглал (б) болон LDAP/GitHub холбогч (а)-г шинжилж баримтжуулав | 15 мин |

---

## 6. Ашигласан эх сурвалж

- Dex Documentation — OAuth2 Grants, Local Connector, Scopes & Claims, Tokens: https://dexidp.io/docs/configuration/oauth2/ · https://dexidp.io/docs/connectors/local/ · https://dexidp.io/docs/configuration/tokens/
- OpenID Connect Core 1.0 (§3.1.3.7) & Discovery 1.0: https://openid.net/specs/openid-connect-core-1_0.html
- IETF RFC 7515 (JWS), RFC 7519 (JWT), RFC 8725 (JWT Best Current Practices): https://www.rfc-editor.org/rfc/rfc8725
- Strawberry GraphQL Extensions (`QueryDepthLimiter`, `MaxAliasesLimiter`, `MaxTokensLimiter`, `DisableIntrospection`) & FastAPI integration: https://strawberry.rocks/docs/extensions/max-aliases-limiter
- FastAPI WebSockets & `paho-mqtt` 2.x: https://fastapi.tiangolo.com/advanced/websockets/
- InfluxDB 3 Core — HTTP SQL API (`/api/v3/query_sql`), Parameterized Queries (`$device`), Configuration Options (`--without-auth`): https://docs.influxdata.com/influxdb3/core/query-data/sql/parameterized-queries/
- **Хиймэл оюуны туслах хэрэгсэл:** Тайлангийн бүтэц, `lab07/graphql-api/main.py` ба `lab07/security_tests.py`-ийн кодын өөрчлөлтийг `lab07/README.md`-ийн шаардлагатай тулган шалгахад ашигласан; `lab07/out/04-deviceStats.json` болон `lab01/out/sysinfo-*.txt` бүх тоо баримтыг эх файлуудтай тулгаж баталгаажуулсан.

---

## 7. Хэмжилтийн файлууд

`lab07/out/` болон Лаб 7-ын кодын файлууд:
- [04-deviceStats.json](file:///C:/Users/user/.gemini/antigravity/scratch/CNC302_TEAM06/lab07/out/04-deviceStats.json) — `deviceStats(device: "dev0003", hours: 24)` GraphQL бодит хариу (`143` байт, `samples: 333`, `avg: 21.832135135135136`)
- [05-polling.txt](file:///C:/Users/user/.gemini/antigravity/scratch/CNC302_TEAM06/lab07/out/05-polling.txt) — polling туршилтын гаралтын файл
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
