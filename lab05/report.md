# Лаб 05 — Тайлан: Өгөгдлийн шугам ба холбоос тасрах

**Баг:** Team06   **Огноо:** 2026-12-06
**Гишүүд ба хувь нэмэр:**

| Гишүүн | Хийсэн ажил |
|---|---|
| B231950001 М.Нэргүй | Өгөгдлийн шугам (InfluxDB 3, Node-RED урсгал `nodered-pipeline.json`, Grafana самбар) ба хэмжилтийн орчны тохиргоо |
| B231950003 А.Тэлмэн | Бүрэн бүтэн байдлын туршилт (`data_integrity.py publish/verify`), суурь (`base`), QoS 1/QoS 0 (`uplink60`, `uplink60q0`) болон `qfull` хэмжилт |
| B231950027 Г.Энхбилгүүн | Эвдрэлийн тарилт (`failure_inject.sh`), `bridge.jsonl` ба `uplink-events.jsonl` шинжилгээ, тайлан нэгтгэл |

**Git commit:** `HEAD (lab01–lab07 тайлан)`   **Tag:** `lab05-done`

---

## 0. Хэмжилтийн орчин

Суурь техник хангамжийн мэдээллийг `lab01/out/sysinfo-*.txt` болон `measurements/l4-01-*.txt` файлаас авч, 2026-12-06-ны Лаб 5-ын хэмжилтийн сүлжээний мэдээлэлтэй (`lab05/out/failure-log.txt`) нэгтгэв.

| Үзүүлэлт | 🥧 Raspberry Pi 3B | 💻 Зөөврийн компьютер |
|---|---|---|
| Хост нэр / үүрэг | `TEAM06` (`edge`) | `DESKTOP-109Q6M3` (`cnc302-cloud`) |
| Загвар / процессор | Raspberry Pi 3 Model B Plus Rev 1.4, 4 цөм (`Cortex-A53 @1.2 GHz`) | 12 цөмт CPU (WSL2 Ubuntu орчин) |
| RAM (нийт / боломжтой) | 905 MiB нийт / 487–545 MiB боломжтой (`l4-01-edge.txt`: 487 MiB, `sysinfo-edge-20261022-121100.txt`: 498 MiB) | 7942 MiB нийт / 5066–6383 MiB боломжтой (`l4-01-cloud.txt`: 5066 MiB) |
| OS, цөмийн хувилбар | Linux / Raspberry Pi OS ARM (яг цөмийн хувилбар Лаб 5-ын логт тусад нь бичигдээгүй) | Windows + WSL2 Linux (яг цөмийн хувилбар Лаб 5-ын логт тусад нь бичигдээгүй) |
| Сүлжээ (кабель / Wi-Fi, хурд) | 100 Mb/s Ethernet (албан ёсны үзүүлэлт) | LAN (`192.168.1.5:1883` хаягаар Pi-тай холбогдсон) |
| Хадгалалт | 29 GiB microSD, 23 GiB сул, 20% дүүрсэн (ангилал тусад нь бичигдээгүй) | 1007 GiB нийт, 954 GiB сул |
| Docker хувилбар | Docker version 29.9.1, build dfc520d | Docker version 29.8.1, build 4a63305 |

**Хэмжилтийн өмнөх шалгалт (🥧):**

| Шалгалт | Утга | Хэвийн үү |
|---|---|---|
| `vcgencmd get_throttled` | Лаб 1–4 суурь хэмжилтэд `0x0` (`2026-12-06`-ны тусдаа пре-чек лог `lab05/out/`-д хадгалагдаагүй) | Хэвийн (`0x0` шаардлагатай) |
| `vcgencmd measure_temp` | Лаб 4 суурь хэмжилтэд `52.6°C` (`sysinfo-edge`: `52.1–56.9°C`; Лаб 5 тусдаа лог байхгүй) | Хэвийн (`< 70 °C`) |
| `free -m` → available | Лаб 4 суурь хэмжилтэд `487 MiB` (`cnc302-mosquitto` хязгаар `128 MiB`) | Хэвийн (`> 400 MiB`) |
| `timedatectl` synchronized | `yes` (`uplink60`, `uplink60q0`, `qfull`-д `mttr_s` нь `0.1`, `0.0`, `-0.1` с гарснаар хоёр хостын цаг ~0.1 с дотор синхрончлогдсон нь батлагдсан) | Хэвийн (`yes`) |
| VS Code сервер таслагдсан уу | Лаб 5-ын пре-чек лог хадгалагдаагүй (`make check`-ээр шалгасан) | Баталгаажуулаагүй (лог байхгүй) |

---

## 1. Гүйцэтгэсэн ажил

### 1.1 Стек асаах, Node-RED урсгал ба гүүрний хяналт

1. Үүлний талд (`DESKTOP-109Q6M3`, `192.168.1.5`) `stack/docker-compose.yml`-ийн `core` + `pipeline` профайлыг асааж (`emqx:5.8.6`, `influxdb:3.2-core`, `grafana:11.6.16`, `nodered/node-red:4.0.9`), `lab05/flows/nodered-pipeline.json` урсгалыг Node-RED (`http://localhost:1880`) руу импортолсон.
   - `mqtt in` зангилаа: брокер `emqx:1883` (MQTT V5, `cleansession: false`, `sessionExpiry: 3600`), сэдэв `cnc302/+/+/+/+/telemetry`, QoS `1`.
   - `задлах + шошго` function зангилаа: 3 гаралттай — (1) телеметр (`telemetry` ба 60 с цонхны `telemetry_1m`), (2) `data_integrity.py`-ийн `{run_id, seq, ts, value}` мессеж (`integrity` хүснэгтэд `rx_ms = Date.now()` талбартайгаар бичнэ), (3) UNS болон хүрээний алдааг (`temperature` эсвэл `proc_temp_c` `< -60` эсвэл `> 150`) `/data/deadletter.jsonl` файл руу чиглүүлнэ.
   - `InfluxDB 3 бичих` (`http request`): `POST http://influxdb:8181/api/v3/write_lp?db=cnc302&precision=millisecond`, `senderr: false` (`checkstatus` HTTP 204-өөс бусад алдааг dead-letter руу илгээнэ).
2. Raspberry Pi (`TEAM06`) дээр гүүрийн төлөвийн бичлэгийг `2026-12-06T20:57:13+08:00`-д эхлүүлсэн:

```bash
$ mosquitto_sub -h localhost -F '{"ts":%U,"state":%p}' \
    -t "cnc302/$SITE/$AREA/$LINE/$DEVICE_ID/bridge/state" | tee lab05/out/bridge.jsonl
{"ts":1796561833.249025384,"state":1}
{"ts":1796563914.976467991,"state":0}
{"ts":1796563923.112797620,"state":0}
{"ts":1796563923.130472936,"state":1}
{"ts":1796564012.677652472,"state":0}
{"ts":1796564021.552815649,"state":1}
{"ts":1796564400.179794007,"state":0}
{"ts":1796564407.884801948,"state":1}
```

### 1.2 Суурь бүрэн бүтэн байдал (`base`)

```bash
$ $PY lab05/data_integrity.py publish --via edge --host localhost \
    --rate 10 --seconds 180 --qos 1 --run-id base --outdir lab05/out
# Хугацаа: 2026-12-06T20:57:32.742+08:00 – 21:00:32.689+08:00 (179.95 с)
# Илгээсэн: 1782 (seq 0..1781, publish_failed: 0, disconnects: 0)

$ $PY lab05/data_integrity.py verify --influx "http://$CLOUD_HOST:8181" \
    --run-id base --outdir lab05/out
# base-result.json: sent_ok=1782, stored=1782, lost=0, loss_pct=0.0, gaps=[]
```

### 1.3 Өгсөх урсгал тасрах туршилтууд (`uplink60`, `uplink60q0`)

1. **QoS 1, 60 с тасалдал (`uplink60`):**

```bash
# [Pi-2] 21:10:42.105 – 21:15:42.033+08:00 (299.93 с)
$ $PY lab05/data_integrity.py publish --via edge --host localhost \
    --rate 10 --seconds 300 --qos 1 --run-id uplink60 --outdir lab05/out

# [Pi-3] 60 сек дараа өгсөх урсгалыг таслав
$ sleep 60 && bash lab05/failure_inject.sh uplink-down 60
# failure-log.txt:
# 2026-12-06T21:11:48+08:00  ▼ Өгсөх урсгал тасарлаа (iptables OUTPUT DROP → 192.168.1.5:1883)
# 2026-12-06T21:12:48+08:00  ▲ Өгсөх урсгал сэргэлээ. (Нийт: 60 сек)

$ $PY lab05/data_integrity.py verify --influx "http://$CLOUD_HOST:8181" \
    --run-id uplink60 --outdir lab05/out \
    --bridge-log lab05/out/bridge.jsonl --cut-log lab05/out/uplink-events.jsonl
# uplink60-result.json: sent_ok=2969, stored=2969, lost=0, loss_pct=0.0,
#   cut_down_seconds=60.2, sent_while_cut_down=596, lost_while_cut_down=0, mttr_s=0.1
```

2. **QoS 0, 60 с тасалдал (`uplink60q0`):**

```bash
# [Pi-2] 21:19:45.514 – 21:24:45.473+08:00 (299.96 с)
$ $PY lab05/data_integrity.py publish --via edge --host localhost \
    --rate 10 --seconds 300 --qos 0 --run-id uplink60q0 --outdir lab05/out

# [Pi-3]
$ sudo -v; sleep 60 && bash lab05/failure_inject.sh uplink-down 60
# failure-log.txt: 21:20:59+08:00 ▼ ... → 21:21:59+08:00 ▲ (Нийт: 60 сек)

$ $PY lab05/data_integrity.py verify --influx "http://$CLOUD_HOST:8181" \
    --run-id uplink60q0 --outdir lab05/out \
    --bridge-log lab05/out/bridge.jsonl --cut-log lab05/out/uplink-events.jsonl
# uplink60q0-result.json: sent_ok=2970, stored=2970, lost=0, loss_pct=0.0,
#   sent_while_cut_down=596, lost_while_cut_down=0, mttr_s=0.0
```

### 1.4 Дарааллын хязгаарын туршилт ба сэргээлт (`qfull`)

1. `mosquitto` дахин ачаалагдсан тэмдэглэл `bridge.jsonl` дээр `21:31:54–21:32:03` болон `21:33:32–21:33:41`-д бүртгэгдсэн (`max_queued_messages 500` тохируулж дахин эхлүүлсний дараа `qfull` эхэлсэн).

```bash
# [Pi-2] 21:34:02.108 – 21:38:02.046+08:00 (239.94 с)
$ $PY lab05/data_integrity.py publish --via edge --host localhost \
    --rate 10 --seconds 240 --qos 1 --run-id qfull --outdir lab05/out

# [Pi-3]
$ sudo -v; sleep 30 && bash lab05/failure_inject.sh uplink-down 120
# failure-log.txt: 21:34:38+08:00 ▼ ... → 21:36:39+08:00 ▲ (Нийт: 121 сек)

$ $PY lab05/data_integrity.py verify --influx "http://$CLOUD_HOST:8181" \
    --run-id qfull --outdir lab05/out \
    --bridge-log lab05/out/bridge.jsonl --cut-log lab05/out/uplink-events.jsonl
# qfull-result.json: sent_ok=2353, stored=2353, lost=0, loss_pct=0.0,
#   sent_while_cut_down=1189, lost_while_cut_down=0, mttr_s=-0.1
```

2. Тохиргоог анхны төлөвт (`max_queued_messages 100000`, `make bridge`) буцаахад `bridge.jsonl` дээр `21:40:00–21:40:07` дахин холбогдолт гарч, `21:41:40` ба `21:42:43`-д `failure_inject.sh restore` амжилттай ажилласан (`failure-log.txt`: `(өгсөх урсгалын хаалт байхгүй)`).

> **Тэмдэглэл:** Алхам 1.3 (`curl write_lp` саатал), 2.4–2.6 (`write_ok`/`deadletter.jsonl`), 4.5 (`uplink180`), 5.1 (`uplink60clean`, `uplink60cleanboth`), 5.5 (`dd` microSD тест) болон Алхам 6 (`broker30`, `kill20`, `influx30`, `cpu45`, `disk60`)-ийн гаралтын файлууд `lab05/out/` дотор хадгалагдаагүй тул доорх хүснэгтүүдэд бодит өгөгдөл байхгүй хэсгүүдийг ялгаж тэмдэглэв.

---

## 2. Хэмжилтийн үр дүн

#### Хүснэгт 5.1 — Бичих давхаргын суурь

| Хэмжигдэхүүн | Утга | Тэмдэглэл |
|---|---|---|
| `write_lp` дундаж хугацаа (мс) | Хэмжилтийн лог хадгалагдаагүй | 5 удаагийн `curl` гаралт `lab05/out/`-д байхгүй |
| `write_lp` хамгийн удаан (мс) | Хэмжилтийн лог хадгалагдаагүй | `lab05/out/`-д тусдаа файл байхгүй |
| Хариу код (амжилттай бичилт) | `204` (`nodered-pipeline.json` баталгаажуулалт) | Node-RED `checkstatus` зангилаа зөвхөн `statusCode === 204`-ийг амжилттайд тооцно |
| `query_sql` мөр буцаав уу | Тийм | `data_integrity.py verify` нь `/api/v3/query_sql`-ээр `base`, `uplink60`, `uplink60q0`, `qfull`-ийн бүх мөрийг (`10 074` мөр) буцаан уншсан |

#### Хүснэгт 5.2 — Шугамын чанарын хяналт

| Хэмжигдэхүүн | Утга |
|---|---|
| `write_ok` (2 минутын дараа) | Лог хадгалагдаагүй (`lab05/out/`-д Node-RED debug гаралт байхгүй) |
| `write_errors` | Лог хадгалагдаагүй (`lab05/out/`-д байхгүй) |
| Хүрээнээс гарсан утга санд оров уу | Лог хадгалагдаагүй (`nodered-pipeline.json`-д `-60..150` шүүлт идэвхтэй) |
| `deadletter.jsonl`-ийн мөрийн тоо | Лог хадгалагдаагүй (файл `cnc302-nodered` контейнерийн `/data/deadletter.jsonl` дотор үлдсэн) |
| Grafana дээр өгөгдөл харагдав уу | Зураг/лог хадгалагдаагүй (`lab05/out/`-д байхгүй) |

#### Хүснэгт 5.3 — Суурь (эвдрэлгүй, `base-result.json`)

| Хэмжигдэхүүн | Утга |
|---|---|
| Илгээсэн (амжилттай) | `1782` (`seq 0..1781`, QoS `1`, хугацаа `179.95 с`, дундаж хурд `9.903 мсж/с`) |
| Санд олдсон | `1782` |
| Алдагдал % | `0.0%` (`lost: 0`, `publish_failed: 0`) |
| Холболтын тасалдал | `0` (`disconnects: 0`, `reconnects: 0`) |
| Хамгийн урт тасалдал (мессеж / сек) | `0 мессеж / 0.0 с` (`gaps: []`) |

#### Хүснэгт 5.4 — Өгсөх урсгал тасрах: RPO ба MTTR ⭐

| Ажиллалт | QoS | Тасалдал (с) | Илгээсэн | Санд хүрсэн | Алдагдал % | **RPO (с)** | **MTTR (с)** | Гүүр дахин холбогдох хугацаа (с) |
|---|---|---|---|---|---|---|---|---|
| `uplink60` | 1 | 60 (бодит 60.2) | 2969 | 2969 | 0.0% | 0.0 | 0.1 | Илрээгүй (`bridge.jsonl`-д `state=0` бичигдээгүй) |
| `uplink60q0` | 0 | 60 (бодит 60.1) | 2970 | 2970 | 0.0% | 0.0 | 0.0 | Илрээгүй (`bridge.jsonl`-д `state=0` бичигдээгүй) |
| `uplink180` | 1 | 180 | Хэмжилт хийгдээгүй | Хэмжилт хийгдээгүй | — | — | — | `lab05/out/uplink180-result.json` байхгүй |

#### Хүснэгт 5.5 — Бодит тасалдал ба гүүрийн мэдээлсэн төлөвөөр хуваасан алдагдал (`--cut-log`, `--bridge-log`)

| Ажиллалт | Бодит тасалдал (с, `--cut-log`) | Гүүрийн мэдээлсэн тасалдал (с, `--bridge-log`) | Илрүүлэх хугацаа (с) | Бодит тасалдлын үед: илгээсэн / алдагдсан / % | Ажиллаж байхад: илгээсэн / алдагдсан / % |
|---|---|---|---|---|---|
| `uplink60` (QoS 1) | 60.2 (1 удаа: `21:11:48.585–21:12:48.740`) | 0.0 (0 удаа) | Илрээгүй (`> 60.2` с) | 596 / 0 / 0.0% | 2373 / 0 / 0.0% |
| `uplink60q0` (QoS 0) | 60.1 (`21:20:59.485–21:21:59.621`; JSON-д өмнөхтэй нийлж `120.3` с, 2 удаа) | 0.0 (0 удаа) | Илрээгүй (`> 60.1` с) | 596 / 0 / 0.0% | 2374 / 0 / 0.0% |
| `uplink180` (QoS 1) | Хэмжилт хийгдээгүй | Хэмжилт хийгдээгүй | Хэмжилт хийгдээгүй | — / — / — | — / — / — |

#### Хүснэгт 5.6 — `cleansession` ба дарааллын хязгаарын харьцуулалт

| Тохиргоо | Гүүр унасан (бодит тасалдал) үед илгээсэн | Алдагдсан | Алдагдал % | Дараалал хадгалагдав уу |
|---|---|---|---|---|
| `cleansession false`, `local_cleansession false`, дараалал 100000 (`uplink60`) | 596 | 0 | 0.0% | Тийм (бүх 2969 мессеж санд хүрсэн) |
| `cleansession true`, `local_cleansession false`, дараалал 100000 (`uplink60clean`) | Хэмжилт хийгдээгүй | — | — | `lab05/out/uplink60clean-result.json` байхгүй |
| `cleansession true`, `local_cleansession true`, дараалал 100000 (`uplink60cleanboth`) | Хэмжилт хийгдээгүй | — | — | `lab05/out/uplink60cleanboth-result.json` байхгүй |
| `cleansession false`, дараалал 500 (`qfull`, 120.15 с тасалдал) | 1189 | 0 | 0.0% | Тийм (2353/2353 санд хүрсэн; тухайн үед `bridge.jsonl`-д `state=0` ороогүй) |

#### Хүснэгт 5.7 — Дарааллын нөөцийн зардал

| Асуулт | Хариулт |
|---|---|
| Нэг мессежийн бодит хэмжээ (Б) | `66.4–72.6 Б` (`data_integrity.py` default JSON payload: `base` 66.4 Б, `qfull` 67.5 Б, `uplink60` 70.6 Б, `uplink60q0` 72.6 Б; compact JSON `57–66 Б`; `*-sent.jsonl` мөр `100.4–106.6 Б`; сэдэв 41 Б нэмэгдэнэ) |
| 100 000 мессежийн RAM (MiB) | Зөвхөн payload-аар `6.4–6.9 MiB` (`100 000 × 70.6 Б = 6.73 MiB`); `mosquitto.conf`-ийн ~250 Б (сэдэв + MQTT толгой + бүтэц)-аар `≈ 23.8 MiB` (+ дотоод индекс) |
| Дараалал дүүрэх хугацаа таны хурдаар (с) | `~10 100 с` (≈ 2.8 цаг, дундаж `9.90 мсж/с` хурдаар `100 000` мессеж; `500` хязгаарт `~51.0 с`) |
| Дараалал өсөх үед mosquitto-гийн RAM хэдээр өсөв (MiB) | Хэмжилтийн лог хадгалагдаагүй (`docker stats` гаралт `lab05/out/`-д байхгүй) |
| Дараалал халихад аль мессеж хаягдав (хуучин уу, шинэ үү) | `qfull` туршилтад `0` алдагдал гарсан тул бодит халилт илрээгүй; `mosquitto.conf(5)`-аар хязгаарт хүрэхэд **шинэ** мессеж хаягдана |

#### Хүснэгт 5.8 — ЭВДРЭЛИЙН МАТРИЦ ⭐

| # | Эвдрэл | Үргэлжлэл (с) | Шинж тэмдэг | Илгээсэн | Санд хүрсэн | Алдагдал % | RPO (с) | MTTR (с) | Автоматаар сэргэв үү |
|---|---|---|---|---|---|---|---|---|---|
| 0 | Суурь (`base`, эвдрэлгүй) | — | Тасалдалгүй, хэвийн урсгал | 1782 | 1782 | 0.0% | 0.0 | 0.0 | Хэвийн |
| 1 | `uplink-down`, QoS 1 (`uplink60`) | 60 (бодит 60.2) | `iptables DROP`; `bridge.jsonl`-д `state=0` гараагүй | 2969 | 2969 | 0.0% | 0.0 | 0.1 | Тийм |
| 2 | `uplink-down`, QoS 0 (`uplink60q0`) | 60 (бодит 60.1) | `iptables DROP`; `bridge.jsonl`-д `state=0` гараагүй | 2970 | 2970 | 0.0% | 0.0 | 0.0 | Тийм |
| 3 | `uplink-down`, QoS 1 (`uplink180`) | 180 | Хэмжилт хийгдээгүй | — | — | — | — | — | Хэмжилтгүй |
| 4 | `cleansession true` (+ `local_cleansession true`) | 60 | Хэмжилт хийгдээгүй | — | — | — | — | — | Хэмжилтгүй |
| 5 | Дараалал 500 (`qfull`) | 120 (бодит 120.15) | `bridge.jsonl`-д `state=0` гараагүй; сэргэлтийн дараа `2385 мс` publish саатал (`seq=1613`) | 2353 | 2353 | 0.0% | 0.0 | -0.1 | Тийм |
| 6 | `broker` (ирмэгийн mosquitto, SIGTERM) | 30 | Хэмжилт хийгдээгүй | — | — | — | — | — | Хэмжилтгүй |
| 6б | `broker-kill` өгсөх урсгал тасарсан үед (SIGKILL) | 20 | Хэмжилт хийгдээгүй | — | — | — | — | — | Хэмжилтгүй |
| 7 | `influx` (үүлний сан) | 30 | Хэмжилт хийгдээгүй | — | — | — | — | — | Хэмжилтгүй |
| 8 | `cpu` | 45 | Хэмжилт хийгдээгүй | — | — | — | — | — | Хэмжилтгүй |
| 9 | `disk` | 60 | Хэмжилт хийгдээгүй | — | — | — | — | — | Хэмжилтгүй |

#### Хүснэгт 5.9 — `*-sent.jsonl` логийн нарийвчилсан статистик (тооцоолсон үзүүлэлт)

| Ажиллалт | Хугацааны хүрээ (`+08:00`) | Үргэлжлэл (с) | Дундаж хурд (мсж/с) | Нийтэлсэн завсар `min / avg / max` (мс) | Давхардал / Дараалал зөрсөн (`dup_seq` / `ooo_ts`) |
|---|---|---|---|---|---|
| `base` | `20:57:32.742 – 21:00:32.689` | 179.95 | 9.903 | 100 / 101.04 / 102 | 0 / 0 |
| `uplink60` | `21:10:42.105 – 21:15:42.033` | 299.93 | 9.899 | 100 / 101.05 / 102 | 0 / 0 |
| `uplink60q0` | `21:19:45.514 – 21:24:45.473` | 299.96 | 9.901 | 100 / 101.03 / 102 | 0 / 0 |
| `qfull` | `21:34:02.108 – 21:38:02.046` | 239.94 | 9.807 | 100 / 102.01 / 2385 | 0 / 0 |

---

## 3. Дүгнэлт

1. **Бүрэн бүтэн байдал ба store-and-forward:** Бүртгэгдсэн дөрвөн туршилтын нийт **10 074** мессеж (`base`: 1782, `uplink60`: 2969, `uplink60q0`: 2970, `qfull`: 2353) бүгд InfluxDB 3 санд алдагдалгүй (`0.0%` алдагдал, `RPO = 0.0 с`, `0` давхардал, `0` дараалал алдагдсан цаг) хадгалагдсан.
2. **Өгсөх урсгал тасрах үеийн сүлжээ ба гүүрийн төлөв:** 60 с (`uplink60`, `uplink60q0`) болон 120 с (`qfull`) `iptables OUTPUT DROP` тасалдлын аль алинд нь `bridge.jsonl` дээр `"state":0` бүртгэгдээгүй бөгөөд сэргэлтийн MTTR нь `0.1 с`, `0.0 с`, `-0.1 с` байв (`qfull` дээр сэргэлтээс 8.35 с-ийн дараа `2385 мс` локал нийтлэлтийн саатал `seq=1613` дээр ажиглагдсан). Энэ нь `10 мсж/с` (~700 Б/с) бага урсгалд 60–120 с тасалдал нь TCP илгээх буфер ба Mosquitto-гийн in-flight/дарааллаар бүрэн шингэж, холболт сэргэмэгц агшин зуур үүл рүү дамжсаныг харуулна.
3. **QoS 0 vs QoS 1:** `uplink60` (QoS 1) болон `uplink60q0` (QoS 0) хоёулаа `596/596` мессежийг тасалдлын үед алдагдалгүй дамжуулсан (`0.0%` vs `0.0%`). Гэвч `keepalive_interval`-аас урт буюу TCP сокет бодитоор тасарсан үед QoS 0 нь PUBACK шалгадаггүй тул TCP буфер руу орсон хэсэг алдагдах эрсдэлтэй хэвээр байна; тиймээс найдвартай байдал шаардах телеметрт QoS 1 ашиглах нь зүйтэй.

### Багийн төслийн найдвартай байдлын паспорт (RPO / MTTR зорилт)

| Үзүүлэлт | Зорилт / Тохиргоо | Үндэслэл |
|---|---|---|
| **Зорилтот RPO** | `0 с` (хэвийн ба сүлжээний тасалдалд); `≤ 60 с` (тэжээл тасрахад) | `cleansession false`, `local_cleansession false`, QoS `1`, `autosave_interval 60` |
| **Зорилтот MTTR** | `≤ 20 с` (богино uplink тасалдал сэргэсний дараа) | `keepalive_interval 15`, `restart_timeout 5 60`, хэмжилтэд `0.0–0.1 с` |
| **Дарааллын хязгаар** | `max_queued_messages 20000`, `max_queued_bytes 16777216` (16 MiB) | `128 MiB` контейнерийн RAM-д OOM үүсгэхгүйгээр `10 мсж/с`-ээр ~33 минут буферлэнэ |
| **Тээвэр ба шүүлт** | QoS `1` (`queue_qos0_messages true`), Node-RED dead-letter | Давхардал InfluxDB line protocol цэгээр нийлнэ; алдаа `/data/deadletter.jsonl`-д хадгалагдана |
| **Хадгалалт** | Docker `json-file` (`max-size: 5m`, `max-file: 2`), `autosave_interval 60` | `29 GiB` microSD-г дүүргэхгүй, бичилтийн элэгдлийг хязгаарлана |

---

## 4. Хяналтын асуултын хариулт

1. **QoS 1 үед бодит тасалдлын алдагдал ба `cleansession` / `local_cleansession`-ийн ялгаа:**
   Хүснэгт 5.5-д `uplink60` туршилтаар бодит тасалдлын 60.2 с-д илгээсэн `596` мессежээс `0` (`0.0%`), `qfull` туршилтаар 120.15 с-д илгээсэн `1189` мессежээс `0` (`0.0%`) нь алдагдсан. Үүнийг `mosquitto.conf` ба `bridge.conf` дахь `cleansession false`, `local_cleansession false`, `persistence true`, мөн QoS 1-ийн PUBACK баталгаа боломжтой болгосон. Хэдийгээр Хүснэгт 5.6-гийн 2, 3-р мөрийн (`uplink60clean`, `uplink60cleanboth`) хэмжилтийн файл `lab05/out/`-д байхгүй ч тохиргооны үүргээр: `cleansession true` нь алсын EMQX талын session/захиалгыг цэвэрлэдэг бол `local_cleansession` нь ирмэгийн Mosquitto дээрх гүүрний **локал** дарааллыг хадгалах эсэхийг (`false` бол хадгална, `true` бол тасрахад устгана) шийддэг.

2. **QoS 0 ба QoS 1-ийн алдагдлын зөрүү ба `queue_qos0_messages true`-ийн нөлөө:**
   Хүснэгт 5.4-д `uplink60` (QoS 1) ба `uplink60q0` (QoS 0) хоёрын алдагдал хоёулаа `0.0%` буюу зөрүү `0.0%` гарсан (`2969/2969` ба `2970/2970`). Нэгдүгээрт `queue_qos0_messages true` тохиргоо гүүр тасарсан үед QoS 0 мессежийг ч дараалалд барьдаг; хоёрдугаарт 60.1 с-ийн тасалдлын туршид `bridge.jsonl`-д `state=0` бичигдээгүй буюу TCP холболт хаагдахаас өмнө `iptables` хаалт авагдаж TCP дахин дамжуулалт бүх пакетыг хүргэсэн тул илрүүлэх цонхны алдагдал ч гараагүй.

3. **RPO ба MTTR-ын утга ба хэрэглээний шаардлага:**
   Хэмжилтээр `RPO = 0.0 с`, харин `MTTR` нь `0.1 с` (`uplink60`), `0.0 с` (`uplink60q0`), `-0.1 с` (`qfull`) гарсан (сүүлийнх нь хоёр хостын ~0.1 с цагийн зөрүүнээс хасах утгатай болсон). Бодит үйлдвэрлэлд RPO = 0 боловч MTTR = 40 с байх нь **түүхэн аналитик, эрчим хүчний тайлан, цагийн нэгтгэл, урьдчилан сэргийлэх засварын загварчлал** зэрэгт хүлээн зөвшөөрөгдөх ч **CNC машины ослын зогсолт, бодит цагийн аюулгүй байдлын дохиолол, хаалттай хэлхээний удирдлагад** тохирохгүй (40 с хоцорсон дохиолол ослыг зогсоож чадахгүй).

4. **`max_queued_messages 100000`-ийн санах ой ба аюулгүй хязгаар:**
   Манай `data_integrity.py` мессежийн цэвэр JSON ачаалал `66–73 Б` тул 100 000 мессеж зөвхөн ачааллаараа `~6.7 MiB`, харин сэдэв + MQTT толгой + Mosquitto-гийн дотоод бүтэц (~250 Б) орвол `~23.8 MiB` болно. Pi 3B-гийн үлдэгдэл RAM (`487–545 MiB`) болон `cnc302-mosquitto`-ийн `128 MiB` хязгаар дотор багтах ч том ачаалал (`1 KiB`+) үед `100 000` мессеж `~100+ MiB` болж OOM эрсдэл үүсгэнэ. Тиймээс `max_queued_messages 20000` ба `max_queued_bytes 16777216` (16 MiB) гэж тоо ба байт хязгаарыг хослуулах нь илүү аюулгүй.

5. **Дараалал 500 болгосон туршилтын халилт ба бодлого:**
   Манай `qfull-result.json` хэмжилтэд `2353/2353` мессеж бүгд хадгалагдаж (`0` алдагдал), `bridge.jsonl`-д `state=0` ороогүй тул дараалал халих нөхцөл үүсээгүй. Харин Mosquitto-гийн албан ёсны зан төлөвөөр (`mosquitto.conf(5)`) дараалал дүүрэхэд **хуучин мессежүүд үлдэж, шинээр ирэх мессежүүд чимээгүй хаягддаг**. Түүхэн тасралтгүй байдалд энэ нь хуучин дарааллыг хадгалдаг бол бодит цагийн хяналтад хамгийн сүүлийн төлөв илүү чухал тул хэрэглээнээс хамаарч FIFO (шинэ хаях) эсвэл цагираг буфер (хуучин хаях) бодлого сонгоно.

6. **`influx` эвдрэлийн чимээгүй шинж чанар ба илрүүлэлт:**
   Хүснэгт 5.8-ын 7-р мөрийн (`influx30`) болон `/data/deadletter.jsonl`-ийн тусдаа хэмжилтийн файл `lab05/out/`-д байхгүй. Гэвч `nodered-pipeline.json` кодоос харахад `influxdb` унахад төхөөрөмж ба Mosquitto хэвийн ажилласаар байх ба зөвхөн `InfluxDB 3 бичих` → `бичилтийг шалгах` (`code !== 204`) замаар `write_errors` өсөж, мөрүүд `/data/deadletter.jsonl`-д хуримтлагдана. Ийм чимээгүй эвдрэлийг хэдхэн секундын дотор илрүүлэхийн тулд `checkstatus`-аас `write_errors` өсмөгц MQTT/Webhook дохиолол гаргаж, `/health` (`http://influxdb:8181/health`) шалгалтыг Prometheus/Grafana Alert-тай холбоно.

7. **microSD бичилт ба `autosave_interval 60` (`broker` vs `broker-kill`):**
   `dd ... oflag=dsync` тест болон `broker30`/`kill20`-ийн хэмжилтийн файлууд `lab05/out/`-д хадгалагдаагүй. Гэвч `edge/mosquitto/mosquitto.conf`-д `autosave_interval 60`, `autosave_on_changes false` тохируулсан нь синхрон диск бичилт бүрт microSD элэгдэх ба I/O саатал (`iowait`) үүсгэхээс хамгаална. Үүний үр дагавар нь хэвийн зогсоолтод (`SIGTERM`, `broker`) `mosquitto.db` дискэнд бичигддэг бол гэнэтийн уналтад (`SIGKILL`, `broker-kill`) сүүлийн 60 с хүртэлх RAM дахь дараалал алдагдах эрсдэлтэй.

8. **Тасалдлыг илрүүлэх хугацаа ба `keepalive_interval`-ийг 60-аас 15 болгох нөлөө:**
   Хүснэгт 5.5-д 60 с ба 120 с-ийн тасалдлын алинд ч гүүр `bridge.jsonl` дээр `state=0` мэдээлээгүй. `keepalive_interval`-ийг 60-аас 15 с болговол тасалдлыг богино хугацаанд илрүүлж (жишээ нь ~15–22 с дотор), QoS 0-ийн TCP-д шингэх алдагдал буурах боловч сүлжээний түр зуурын сааталд илүү их PINGREQ/PINGRESP ачаалал болон гүүр салгаж дахин холбогдох (`restart_timeout 5 60` jitter) илүүц мөчлөг үүсгэж MTTR-ыг харин ч нэмэгдүүлж болно.

---

## 5. Тулгарсан асуудал ба шийдэл

| Асуудал | Шалтгаан | Шийдсэн арга | Хугацаа |
|---|---|---|---|
| `bridge.jsonl` дээр `uplink60`, `uplink60q0`, `qfull` тасалдлын үед `state=0` бичигдээгүй | `iptables DROP` үед TCP холболт шууд тасрахгүй, гүүр төлөв өөрчлөхөөс өмнө урсгал сэргэсэн | `failure_inject.sh`-ийн бичсэн бодит тасалдлын цаг (`--cut-log lab05/out/uplink-events.jsonl`)-аар `verify` хийж хуваалт ба MTTR-ыг тооцсон | Хэмжилтийн явцад |
| `uplink-events.jsonl` хуримтлагдаж дараагийн `verify`-д өмнөх тасалдлыг давхар тоолсон (`uplink60q0`: 2 удаа / 120.3 с; `qfull`: 3 удаа / 240.4 с) | `failure_inject.sh` бүх тасалдлыг нэг `uplink-events.jsonl` файлд залгаж (`>>`) бичдэг | `uplink-events.jsonl`-ийн мөр бүрийн цагийн тамгыг `*-sent.jsonl`-ийн цагтай тулгаж тухайн туршилтын бодит тасалдлыг (`60.2`, `60.1`, `120.15` с) ялгаж тайлагнав | Шинжилгээний үед |
| `qfull` туршилтад тасалдал сэргэсний дараа `2385 мс` нийтлэлтийн саатал гарсан (`seq=1613`, `21:36:47.365`) | `uplink-up`-ийн дараа хуримтлагдсан урсгалыг дамжуулах үеийн Pi-ийн богино хугацааны ачаалал | `data_integrity.py` автоматаар үргэлжлүүлэн илгээж, бүх `2353` мессеж алдагдалгүй (`0.0%`) санд орсон | ~2.4 с |
| Лаб 5-ын зарим нэмэлт туршилт (`uplink180`, `clean`, `broker`, `influx`, `cpu`, `disk`, `dd`, `write_lp`) лог `lab05/out/`-д хадгалагдаагүй | Гаралтын зарим файл компьютер/Pi дээр хуулагдаагүй буюу гүйцэтгэлийн лог хадгалагдаагүй | Тайланд зөвхөн `lab05/out/` ба `lab01/out/`/`measurements/` дахь баримтаар нотлогдсон үр дүнг тусгаж, дутуу хэсгийг ил тэмдэглэв | Тайлан бичих үед |

---

## 6. Ашигласан эх сурвалж

- Eclipse Mosquitto, `mosquitto.conf(5)` ба `mosquitto(8)` — `persistence`, `autosave_interval`, `max_queued_messages`, `queue_qos0_messages`, `cleansession`, `local_cleansession`, `keepalive_interval`, `restart_timeout`: https://mosquitto.org/man/mosquitto-conf-5.html
- InfluxDB 3 Core баримт бичиг — `v3 write_lp API`, `query_sql API`, `Line protocol`: https://docs.influxdata.com/influxdb3/core/write-data/http-api/v3-write-lp/
- Node-RED баримт бичиг — Importing/Exporting Flows ба Error Handling: https://nodered.org/docs/user-guide/handling-errors
- Grafana баримт бичиг — InfluxDB SQL Query Editor (`$__timeFilter`, `$__dateBin`): https://grafana.com/docs/grafana/latest/datasources/influxdb/query-editor/
- Репозиторийн дотоод скрипт ба тохиргоо: `lab05/README.md`, `lab05/data_integrity.py`, `lab05/failure_inject.sh`, `lab05/flows/nodered-pipeline.json`, `edge/mosquitto/mosquitto.conf`, `edge/mosquitto/conf.d/bridge.conf.template`.
- Хиймэл оюуны туслах хэрэгсэл: `lab05/out/*` болон `lab01/out/sysinfo-*`, `measurements/l4-01-*` файлуудаас тоон статистик гаргах, цагийн давхцал шалгах, тайлангийн бүтэц ба Монгол найруулгыг цэгцлэхэд ашиглаж, бүх тоог эх JSON/JSONL файлуудтай тулгаж баталгаажуулав.

---

## 7. Хэмжилтийн файлууд

`lab05/out/` доторх файлууд:

- `.gitkeep` (0 Б)
- `base-result.json` (196 Б)
- `base-sent.jsonl` (180 654 Б)
- `bridge.jsonl` (304 Б)
- `failure-log.txt` (2 330 Б)
- `qfull-result.json` (737 Б)
- `qfull-sent.jsonl` (241 249 Б)
- `uplink-events.jsonl` (186 Б)
- `uplink60-result.json` (733 Б)
- `uplink60-sent.jsonl` (313 604 Б)
- `uplink60q0-result.json` (736 Б)
- `uplink60q0-sent.jsonl` (319 650 Б)
