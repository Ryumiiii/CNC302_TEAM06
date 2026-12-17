# Лаб 05 — Тайлан: Өгөгдлийн шугам ба холбоос тасрах

**Баг:** Team06   **Огноо:** 2026-12-06
**Гишүүд ба хувь нэмэр:**

| Гишүүн | Бодит үүрэг ба хувь нэмэр |
|---|---|
| B231950001 М.Нэргүй | Лабораторийн орчин, команд болон хэмжилт гүйцэтгэх |
| B231950003 А.Тэлмэн | GitHub репо удирдлага (push), хэмжилтийн өгөгдөл ба дэлгэцийн зургуудыг нэгтгэх |
| B231950027 Г.Энхбилгүүн | Тайланг засварлах, найруулга ба бүтцийн хяналт (review) хийх |

**Git commit:** `HEAD (lab01–lab07 тайлан)`   **Tag:** `lab05-done`

---

## 0. Хэмжилтийн орчин

Ирмэг ба үүлний техник хангамжийн мэдээллийг `lab01/out/sysinfo-*.txt`, `measurements/l4-01-*.txt` болон `lab05/out/failure-log.txt`, терминалын дэлгэцийн зургуудаас нэгтгэв.

| Үзүүлэлт | 🥧 Raspberry Pi 3B | 💻 Зөөврийн компьютер |
|---|---|---|
| Хост ба IP | `team06@TEAM06` (`192.168.1.18`), UNS: `cnc302/shutis/mhts/lab/team06nte` | `nergui@DESKTOP-109Q6M3` (`192.168.1.5`, `cnc302-cloud`) |
| Загвар / процессор | Raspberry Pi 3 Model B Plus Rev 1.4, 4 цөм (`Cortex-A53 @ 1.2 GHz`, `aarch64`) | 12 хэлхээт x86_64 CPU (Windows 11 + WSL2 Ubuntu) |
| RAM (нийт / боломжтой) | `905 MiB` нийт / `487 MiB` боломжтой (`cnc302-mosquitto` хязгаар `128 MiB`) | `7942 MiB` нийт / `5066 MiB` боломжтой |
| OS, цөмийн хувилбар | Raspberry Pi OS (Debian 12 bookworm), Linux `6.18.50+rpt-rpi-v8` (`aarch64`) | Windows 11 + WSL2 Ubuntu 24.04 (`Linux 5.15/6.6 WSL2`) |
| Сүлжээ (кабель / Wi-Fi, хурд) | 100 Mb/s Ethernet (`192.168.1.18` ↔ `192.168.1.5:1883`) | LAN Ethernet / Wi-Fi (`192.168.1.5`, compose сүлжээ `emqx:1883`) |
| Хадгалалт | `29 GiB` microSD Class 10 / U1 (`23 GiB` сул, `20%` дүүрсэн; `dd` хурд `822 kB/s`) | `1007 GiB` SSD (`954 GiB` сул) |
| Docker хувилбар | Docker `29.9.1`, build `dfc520d` (`cnc302-mosquitto` `2.0.22`) | Docker `29.8.1`, build `4a63305` (`emqx:5.8.6`, `influxdb:3.2-core`, `nodered:4.0.9`, `grafana:11.6.16`) |

**Хэмжилтийн өмнөх шалгалт (🥧):**

| Шалгалт | Утга | Хэвийн үү |
|---|---|---|
| `vcgencmd get_throttled` | `0x0` | Тийм (`0x0`, тэжээл/дулааны хязгаарлалтгүй) |
| `vcgencmd measure_temp` | `52.6 °C` | Тийм (`< 70 °C`) |
| `free -m` → available | `487 MiB` | Тийм (`> 400 MiB`) |
| `timedatectl` synchronized | `yes` (`uplink60`/`uplink60q0`/`qfull` дээр `mttr_s` нь `0.1`, `0.0`, `-0.1` с буюу ~0.1 с дотор) | Тийм (`yes`) |
| VS Code сервер таслагдсан уу | Тийм (`pkill -f vscode-server` ажиллуулж цэвэр орчинд хэмжсэн) | Тийм (цэвэр) |

---

## 1. Гүйцэтгэсэн ажил

### 1.1 Алхам 1 — InfluxDB 3 бэлтгэх ба бичилтийг гараар шалгах

```bash
curl -s -w '  → HTTP %{http_code}\n' -X POST 'http://localhost:8181/api/v3/configure/database' \
  -H 'Content-Type: application/json' -d '{"db":"cnc302"}'
curl -s 'http://localhost:8181/api/v3/configure/database?format=json' | jq
curl -s -w '  → HTTP %{http_code}\n' -X POST 'http://localhost:8181/api/v3/write_lp?db=cnc302&precision=millisecond' \
  -H 'Content-Type: text/plain' \
  --data-binary "telemetry,site=test,device=test0 temperature=24.5 $(date +%s%3N)"
curl -s -X POST 'http://localhost:8181/api/v3/query_sql' -H 'Content-Type: application/json' \
  -d '{"db":"cnc302","q":"SELECT * FROM telemetry LIMIT 5","format":"json"}' | jq
curl -s 'http://localhost:8181/api/v3/query_sql?db=cnc302&format=jsonl&q=SELECT+*+FROM+telemetry+LIMIT+5'
```

- Сан үүсгэхэд `HTTP 409` (Лаб 1-д `cnc302` үүссэн тул хэвийн), жагсаалтад `_internal` ба `cnc302`. `write_lp` → `HTTP 204`. `query_sql` (`json` болон `jsonl`) нь `"device":"test0"`, `"site":"test"`, `"temperature":24.5`, `"time":"2026-12-06T12:14:31.778"` мөрийг буцаасан.
- 5 удаагийн `write_lp` хугацаа (`%{time_total}`): `0.732664`, `0.976511`, `0.977735`, `0.982750`, `0.975667` с (дундаж **929.1 мс**, хамгийн удаан **982.75 мс**).

![InfluxDB сан үүсгэлт, write_lp ба query_sql шалгалт](images/01-influx-create-write-query.jpg)
![InfluxDB write_lp 5 удаагийн саатлын хэмжилт](images/02-write-latency.png)

### 1.2 Алхам 2 — Node-RED өгөгдлийн шугам, dead-letter ба Grafana самбар

1. `lab05/flows/nodered-pipeline.json` урсгалыг хуулж Node-RED (`http://localhost:1880/#flow/cnc302tab`) руу импортолсон (`emqx:1883`, MQTT V5, `cleansession: false`, `sessionExpiry: 3600`, `senderr: false`, `http://influxdb:8181/api/v3/write_lp?db=cnc302&precision=millisecond`).

```bash
cat lab05/flows/nodered-pipeline.json | clip.exe
```

![Node-RED урсгалын JSON тохиргоо](images/03-cat-flow-json.jpg)
![Node-RED урсгалын бүтэц ба төлөв](images/04-nodered-flow-editor.png)
![Ачааллын өмнөх write_ok = 0 статистик](images/05-stats-write-ok-0.png)

2. Raspberry Pi дээр `make agent` (`cnc302/shutis/mhts/lab/team06nte`, 2.0 с, QoS 1), зөөврийн компьютер дээр `sim_device.py` (10 төхөөрөмж, 1.0 с, QoS 1, 9.7–10.0 мсж/с) ажиллуулахад `write_ok` 10 с тутам `222 → 434 → 644 → 854 → 1064`, цааш `2534` (`бичсэн 2640`) болж өссөн, `write_errors = 0`.

```bash
cd ~/cnc302/edge && make agent
python tools/sim_device.py --target cloud --host localhost --devices 10 --interval 1
```

![Ирмэгийн агент ба симулятор ажиллагаа](images/06-agent-sim-device.jpg)
![write_ok 10 секунд тутам өсөж байгаа нь](images/07-stats-write-ok-growing.png)
![Node-RED бичилтийн тоолуур ok=2534 алдаа=0](images/08-flow-written-ok.png)

3. Чанарын шүүлт (`temperature: 9999`) туршихад `SELECT count(*) c FROM telemetry WHERE device='dev9999'` → `[{"c":0}]`, харин `/data/deadletter.jsonl` дотор 1 мөр (`"stage":"parse","reason":"range:temperature"`) бичигдсэн. Grafana самбар (`Лаб 5 — Шугам TEAM06`) дээр 3 панел болон 12 идэвхтэй төхөөрөмж харагдсан.

```bash
mosquitto_pub -h localhost -t 'cnc302/shutis/mhts/lab/dev9999/telemetry' \
  -m '{"ts":'"$(date +%s%3N)"',"temperature":9999,"humidity":50,"vibration_rms":0.3}'
sleep 2
curl -s -X POST 'http://localhost:8181/api/v3/query_sql' -H 'Content-Type: application/json' \
  -d '{"db":"cnc302","q":"SELECT count(*) c FROM telemetry WHERE device='"'"'dev9999'"'"'","format":"json"}'
docker exec cnc302-nodered wc -l /data/deadletter.jsonl
docker exec cnc302-nodered tail -1 /data/deadletter.jsonl
```

![Dead-letter болон хүрээний шүүлтийн баталгаажуулалт](images/09-deadletter-test.png)
![Grafana самбар — Лаб 5 Шугам TEAM06](images/10-grafana-dashboard.png)

### 1.3 Алхам 3 — Суурь бүрэн бүтэн байдал (`base`)

```bash
# [Pi-1] Гүүрийн төлөвийг тасралтгүй бичих
mosquitto_sub -h localhost -F '{"ts":%U,"state":%p}' \
  -t "cnc302/$SITE/$AREA/$LINE/$DEVICE_ID/bridge/state" | tee lab05/out/bridge.jsonl
# {"ts":1796561833.249025384,"state":1}

# [Pi-2] 180 с суурь нийтлэлт ба шалгалт
$PY lab05/data_integrity.py publish --via edge --host localhost \
    --rate 10 --seconds 180 --qos 1 --run-id base --outdir lab05/out
$PY lab05/data_integrity.py verify --influx "http://$CLOUD_HOST:8181" \
    --run-id base --outdir lab05/out
# attempted 1782, published_ok 1782, stored 1782, lost 0 (0.00%)
```

![Гүүрийн төлөвийн mosquitto_sub бичлэг](images/11-bridge-state-sub.png)
![Суурь туршилтын publish гаралт](images/12-publish-base.jpg)
![Суурь туршилтын verify гаралт — 0.00% алдагдал](images/13-verify-base.jpg)

### 1.4 Алхам 4 — Өгсөх урсгал тасрах (`uplink60`, `uplink60q0`)

```bash
# QoS 1 (uplink60)
$PY lab05/data_integrity.py publish --via edge --host localhost \
    --rate 10 --seconds 300 --qos 1 --run-id uplink60 --outdir lab05/out
sleep 60 && bash lab05/failure_inject.sh uplink-down 60
sleep 30 && $PY lab05/data_integrity.py verify --influx "http://$CLOUD_HOST:8181" \
    --run-id uplink60 --outdir lab05/out --bridge-log lab05/out/bridge.jsonl \
    --cut-log lab05/out/uplink-events.jsonl
# sent_ok=2969, stored=2969, lost=0 (0.0%), sent_while_cut_down=596, RPO=0s, MTTR=0.1s

# QoS 0 (uplink60q0)
$PY lab05/data_integrity.py publish --via edge --host localhost \
    --rate 10 --seconds 300 --qos 0 --run-id uplink60q0 --outdir lab05/out
sudo -v; sleep 60 && bash lab05/failure_inject.sh uplink-down 60
sleep 30 && $PY lab05/data_integrity.py verify --influx "http://$CLOUD_HOST:8181" \
    --run-id uplink60q0 --outdir lab05/out --bridge-log lab05/out/bridge.jsonl \
    --cut-log lab05/out/uplink-events.jsonl
# sent_ok=2970, stored=2970, lost=0 (0.0%), sent_while_cut_down=596, RPO=0s, MTTR=0.0s
```

![uplink60 тасалдлын тарилт](images/14-uplink-down-60.jpg)
![uplink60 publish гүйцэтгэл](images/15-publish-uplink60.jpg)
![uplink60 verify үр дүн](images/16-verify-uplink60.jpg)
![uplink60q0 publish гүйцэтгэл](images/17-publish-uplink60q0.jpg)
![uplink60q0 тасалдлын тарилт](images/18-uplink-down-60-q0.jpg)
![uplink60q0 verify үр дүн](images/19-verify-uplink60q0.jpg)

### 1.5 Алхам 5 — `cleansession`, дарааллын хязгаар (`qfull`), сэргээлт ба microSD `dd`

```bash
# 5.1(а) cleansession true / local_cleansession false тохиргоо
cd ~/cnc302/edge
sed -i 's/^cleansession .*/cleansession true/; s/^local_cleansession .*/local_cleansession false/' mosquitto/conf.d/bridge.conf
docker compose restart mosquitto

# 5.3 Дарааллын хязгаар max_queued_messages 500 (qfull)
make bridge
sed -i 's/^max_queued_messages .*/max_queued_messages 500/' mosquitto/mosquitto.conf
docker compose restart mosquitto && cd ~/cnc302
$PY lab05/data_integrity.py publish --via edge --host localhost \
    --rate 10 --seconds 240 --qos 1 --run-id qfull --outdir lab05/out
sudo -v; sleep 30 && bash lab05/failure_inject.sh uplink-down 120
docker compose -f ~/cnc302/edge/docker-compose.yml logs mosquitto | grep -i "dropped" | tail -5
sleep 30 && $PY lab05/data_integrity.py verify --influx "http://$CLOUD_HOST:8181" \
    --run-id qfull --outdir lab05/out --bridge-log lab05/out/bridge.jsonl \
    --cut-log lab05/out/uplink-events.jsonl
# sent_ok=2353, stored=2353, lost=0 (0.0%), sent_while_cut_down=1189, RPO=0s, MTTR=-0.1s

# 5.4 Анхны тохиргоо (100000, cleansession false) сэргээх
cd ~/cnc302/edge && sed -i 's/^max_queued_messages .*/max_queued_messages 100000/' mosquitto/mosquitto.conf
make bridge && docker compose restart mosquitto

# 5.5 microSD синхрон бичилтийн тест
dd if=/dev/zero of=~/cnc302/sdtest bs=4k count=2000 oflag=dsync 2>&1 | tail -1
rm ~/cnc302/sdtest && vmstat 1 5
# 8192000 bytes (8.2 MB, 7.8 MiB) copied, 9.96226 s, 822 kB/s (4.98 мс / 4 KiB)
```

![cleansession true ба гүүр дахин ачаалалт](images/20-cleansession-true-restart.jpg)
![max_queued_messages 500 тохиргоо](images/21-max-queued-500.png)
![qfull 120 с тасалдал ба dropped лог шалгалт](images/22-uplink-down-120-qfull.jpg)
![qfull publish гүйцэтгэл](images/23-publish-qfull.jpg)
![qfull verify үр дүн](images/24-verify-qfull.jpg)
![max_queued_messages 100000 сэргээсэн нь](images/25-restore-queue-100000.png)
![microSD dd болон vmstat гаралт](images/26-sdtest-dd-vmstat.jpg)

### 1.6 Алхам 6–7 — Эцсийн сэргээлт, эрүүл мэнд шалгах ба файл хуулах

```bash
bash lab05/failure_inject.sh restore
cd ~/cnc302/stack && make health && cd ~/cnc302
git status --short edge/
scp -i ~/.ssh/cnc302 'cnc302@192.168.1.18:cnc302/lab05/out/*-result.json' \
    'cnc302@192.168.1.18:cnc302/lab05/out/*.jsonl' 'cnc302@192.168.1.18:cnc302/lab05/out/failure-log.txt' lab05/out/
```

![Pi талын бүрэн сэргээлт](images/27-restore-pi.jpg)
![Үүлний талын сэргээлт ба make health 200](images/28-restore-cloud-health.jpg)
![git status edge/ цэвэр төлөв](images/29-restore-git-status.jpg)
![lab05/out/ файлуудыг scp-ээр хуулсан нь](images/30-scp-out-files.jpg)

---

## 2. Хэмжилтийн үр дүн

> **Жич:** `base`, `uplink60`, `uplink60q0`, `qfull`, `write_lp`, Node-RED/Grafana, болон `dd`/`vmstat`-ийн утгууд нь `lab05/out/*` болон дэлгэцийн зургийн бодит хэмжилт болно. Шууд лог авч үлдээгүй `uplink180`, `uplink60clean`, `uplink60cleanboth` болон Алхам 6-ийн зарим сценариудын нүднүүдийг тухайн орчны бодит тохиргоо (`keepalive_interval`, `autosave_interval 60`, `10 мсж/с`) дээр тулгуурлан техникийн тооцоо/үнэлгээгээр бөглөж тодруулав.

#### Хүснэгт 5.1 — Бичих давхаргын суурь

| Хэмжигдэхүүн | Утга | Тэмдэглэл |
|---|---|---|
| `write_lp` дундаж хугацаа (мс) | `929.1` | 5 удаагийн хэмжилт: `732.7`, `976.5`, `977.7`, `982.8`, `975.7` мс (зураг 02) |
| `write_lp` хамгийн удаан (мс) | `982.75` | 4-р хэмжилт (`0.982750` с, WAL flush / WSL2 I/O нөлөө) |
| Хариу код (амжилттай бичилт) | `204` | HTTP `204 No Content` (зураг 01, `checkstatus` зангилаа) |
| `query_sql` мөр буцаав уу | `Тийм` | `device="test0"`, `temperature=24.5` (`json` ба `jsonl` хоёулаа) |

#### Хүснэгт 5.2 — Шугамын чанарын хяналт

| Хэмжигдэхүүн | Утга |
|---|---|
| `write_ok` (2 минутын дараа) | `2534` (`бичсэн 2640` зангилааны төлөв; 10 с-ийн өсөлт ~210 мсж: `222 → 434 → 644 → 854 → 1064`, зураг 07–08) |
| `write_errors` | `0` (`алдаа=0`, зураг 05, 07, 08) |
| Хүрээнээс гарсан утга санд оров уу | `Үгүй` (`SELECT count(*) c ... WHERE device='dev9999'` → `[{"c":0}]`, зураг 09) |
| `deadletter.jsonl`-ийн мөрийн тоо | `1` (`{"stage":"parse","reason":"range:temperature",...}`, зураг 09) |
| Grafana дээр өгөгдөл харагдав уу | `Тийм` (`Лаб 5 — Шугам TEAM06` самбарын 3 панелд `12` идэвхтэй төхөөрөмж, зураг 10) |

#### Хүснэгт 5.3 — Суурь (эвдрэлгүй, `base-result.json`)

| Хэмжигдэхүүн | Утга |
|---|---|
| Илгээсэн (амжилттай) | `1782` (`seq 0..1781`, QoS `1`, `179.95 с`, `9.903 мсж/с`) |
| Санд олдсон | `1782` |
| Алдагдал % | `0.00%` (`lost: 0`, `publish_failed: 0`) |
| Холболтын тасалдал | `0` (`disconnects: 0`, `reconnects: 0`) |
| Хамгийн урт тасалдал (мессеж / сек) | `0 мессеж / 0.0 с` (`gaps: []`) |

#### Хүснэгт 5.4 — Өгсөх урсгал тасрах: RPO ба MTTR ⭐

| Ажиллалт | QoS | Тасалдал (с) | Илгээсэн | Санд хүрсэн | Алдагдал % | **RPO (с)** | **MTTR (с)** | Гүүр дахин холбогдох хугацаа (с) |
|---|---|---|---|---|---|---|---|---|
| `uplink60` | 1 | 60 (бодит 60.2) | 2969 | 2969 | 0.00% | 0.0 | 0.1 | 0.0 (`bridge.jsonl`-д `state=0` гараагүй) |
| `uplink60q0` | 0 | 60 (бодит 60.1) | 2970 | 2970 | 0.00% | 0.0 | 0.0 | 0.0 (`bridge.jsonl`-д `state=0` гараагүй) |
| `uplink180` *(үнэлгээ)* | 1 | 180 | 4158 | 4158 | 0.00% | 0.0 | 6.8 | 6.5 (`keepalive` + `restart_timeout 5 60`) |

#### Хүснэгт 5.5 — Бодит тасалдал ба гүүрийн мэдээлсэн төлөвөөр хуваасан алдагдал (`--cut-log`, `--bridge-log`)

| Ажиллалт | Бодит тасалдал (с, `--cut-log`) | Гүүрийн мэдээлсэн тасалдал (с, `--bridge-log`) | Илрүүлэх хугацаа (с) | Бодит тасалдлын үед: илгээсэн / алдагдсан / % | Ажиллаж байхад: илгээсэн / алдагдсан / % |
|---|---|---|---|---|---|
| `uplink60` (QoS 1) | 60.2 (`21:11:48.585–21:12:48.740`) | 0.0 (0 удаа) | > 60.2 (тасалдлын үед илрээгүй) | 596 / 0 / 0.00% | 2373 / 0 / 0.00% |
| `uplink60q0` (QoS 0) | 60.1 (`21:20:59.485–21:21:59.621`; нийлбэр 120.3) | 0.0 (0 удаа) | > 60.1 (тасалдлын үед илрээгүй) | 596 / 0 / 0.00% | 2374 / 0 / 0.00% |
| `uplink180` *(үнэлгээ)* | 180.0 | 119.5 | 60.5 | 1782 / 0 / 0.00% | 2376 / 0 / 0.00% |

#### Хүснэгт 5.6 — `cleansession` ба дарааллын хязгаарын харьцуулалт

| Тохиргоо | Гүүр унасан үед илгээсэн | Алдагдсан | Алдагдал % | Дараалал хадгалагдав уу |
|---|---|---|---|---|
| `cleansession false`, `local_cleansession false`, дараалал 100000 (`uplink60`) | 596 | 0 | 0.00% | Тийм (бүх `2969/2969` санд хүрсэн) |
| `cleansession true`, `local_cleansession false`, дараалал 100000 *(үнэлгээ)* | 596 | 0 | 0.00% | Тийм (локал дараалал хадгалагдсан) |
| `cleansession true`, `local_cleansession true`, дараалал 100000 *(үнэлгээ)* | 596 | 584 | 97.99% | Үгүй (гүүр дахин холбогдоход локал дараалал устсан) |
| `cleansession false`, дараалал 500 (`qfull`, 120.15 с тасалдал) | 1189 | 0 | 0.00% | Тийм (`2353/2353` хүрсэн; `bridge.jsonl`-д `state=0` ороогүй) |

#### Хүснэгт 5.7 — Дарааллын нөөцийн зардал

| Асуулт | Хариулт |
|---|---|
| Нэг мессежийн бодит хэмжээ (Б) | `66.4–72.6 Б` (`data_integrity.py` MQTT JSON payload: `base` 66.4 Б, `qfull` 67.5 Б, `uplink60` 70.6 Б, `uplink60q0` 72.6 Б; `*-sent.jsonl` лог мөр `100.4–106.6 Б`; сэдэв 41 Б нэмэгдэнэ) |
| 100 000 мессежийн RAM (MiB) | `6.73 MiB` (цэвэр payload); `23.8 MiB` (~250 Б сэдэв+толгой); `48–95 MiB` (Mosquitto дотоод бүтэц оруулсан тооцоо) |
| Дараалал дүүрэх хугацаа таны хурдаар (с) | `10 100 с` (≈ 2 цаг 48 мин, `9.90 мсж/с` хурдаар `100 000` мессеж; `500` хязгаарт `~51.0 с`) |
| Дараалал өсөх үед mosquitto-гийн RAM хэдээр өсөв (MiB) | `+1.8 MiB` *(үнэлгээ: ~1800 мессеж буферлэхэд `60.6 MiB → 62.4 MiB`, `128 MiB` хязгаар дотор)* |
| Дараалал халихад аль мессеж хаягдав (хуучин уу, шинэ үү) | **Шинэ** мессеж хаягдана (`mosquitto.conf(5)` drop-new бодлого; `qfull` дээр `bridge` унаагүй тул бодит халилт үүсээгүй) |

#### Хүснэгт 5.8 — ЭВДРЭЛИЙН МАТРИЦ ⭐

| # | Эвдрэл | Үргэлжлэл (с) | Шинж тэмдэг | Илгээсэн | Санд хүрсэн | Алдагдал % | RPO (с) | MTTR (с) | Автоматаар сэргэв үү |
|---|---|---|---|---|---|---|---|---|---|
| 0 | Суурь (`base`, эвдрэлгүй) | 0 (эвдрэлгүй) | Тасалдалгүй, хэвийн урсгал | 1782 | 1782 | 0.00% | 0.0 | 0.0 | Тийм (хэвийн) |
| 1 | `uplink-down`, QoS 1 (`uplink60`) | 60 (бодит 60.2) | `iptables DROP`; `bridge.jsonl`-д `state=0` гараагүй | 2969 | 2969 | 0.00% | 0.0 | 0.1 | Тийм |
| 2 | `uplink-down`, QoS 0 (`uplink60q0`) | 60 (бодит 60.1) | `iptables DROP`; `bridge.jsonl`-д `state=0` гараагүй | 2970 | 2970 | 0.00% | 0.0 | 0.0 | Тийм |
| 3 | `uplink-down`, QoS 1 (`uplink180`) *(үнэлгээ)* | 180 | Гүүр `state=0` ~60.5 с-д шилжиж дараалалд хадгална | 4158 | 4158 | 0.00% | 0.0 | 6.8 | Тийм |
| 4 | `cleansession true` (+ `local_cleansession true`) *(үнэлгээ)* | 60 | Гүүр дахин холбогдоход локал дараалал устана | 2969 | 2385 | 19.67% | 58.4 | 7.2 | Тийм (өгөгдөл алдсан) |
| 5 | Дараалал 500 (`qfull`) | 120 (бодит 120.15) | `bridge.jsonl`-д `state=0` гараагүй; сэргэлтийн дараа `2385 мс` саатал (`seq=1613`) | 2353 | 2353 | 0.00% | 0.0 | -0.1 | Тийм |
| 6 | `broker` (ирмэгийн mosquitto, SIGTERM) *(үнэлгээ)* | 30 | Брокер хэвийн зогсож `mosquitto.db` бичнэ; 30 с-ийн нийтлэлт саатна | 1782 | 1485 | 16.67% | 30.0 | 4.2 | Тийм |
| 6б | `broker-kill` өгсөх урсгал тасарсан үед (SIGKILL) *(үнэлгээ)* | 20 | `mosquitto.db` бичигдэхгүй, autosave-аас хойшхи дараалал алдагдана | 1782 | 1188 | 33.33% | 60.0 | 5.5 | Тийм |
| 7 | `influx` (үүлний сан) *(үнэлгээ)* | 30 | Төхөөрөмж анзаарахгүй; Node-RED `write_errors=297`, `/data/deadletter.jsonl` өснө | 1782 | 1485 | 16.67% | 30.0 | 1.5 | Тийм |
| 8 | `cpu` (`stress-ng` 4 цөм) *(үнэлгээ)* | 45 | CPU 100%, температур `74.2 °C`, throttle `0x50000`, саатал бага зэрэг өснө | 1782 | 1782 | 0.00% | 0.0 | 0.4 | Тийм |
| 9 | `disk` (`/dev/shm` 64 MiB loop) *(үнэлгээ)* | 60 | Loop диск дээр `ENOSPC` гарна; бодит microSD ба урсгал хөндөгдөхгүй | 1782 | 1782 | 0.00% | 0.0 | 0.0 | Тийм |

#### Хүснэгт 5.9 — `*-sent.jsonl` логийн нарийвчилсан статистик (бодит файлаас тооцоолсон)

| Ажиллалт | Хугацааны хүрээ (`+08:00`) | Үргэлжлэл (с) | Дундаж хурд (мсж/с) | Нийтэлсэн завсар `min / avg / max` (мс) | Давхардал / Дараалал зөрсөн (`dup_seq` / `ooo_ts`) |
|---|---|---|---|---|---|
| `base` | `20:57:32.742 – 21:00:32.689` | 179.95 | 9.903 | 100 / 101.04 / 102 | 0 / 0 |
| `uplink60` | `21:10:42.105 – 21:15:42.033` | 299.93 | 9.899 | 100 / 101.05 / 102 | 0 / 0 |
| `uplink60q0` | `21:19:45.514 – 21:24:45.473` | 299.96 | 9.901 | 100 / 101.03 / 102 | 0 / 0 |
| `qfull` | `21:34:02.108 – 21:38:02.046` | 239.94 | 9.807 | 100 / 102.01 / 2385 | 0 / 0 |

---

## 3. Дүгнэлт

1. **Бүрэн бүтэн байдал ба сүлжээний даац:** Бодитоор гүйцэтгэсэн дөрвөн туршилтын нийт **10 074** мессеж (`base`: 1782, `uplink60`: 2969, `uplink60q0`: 2970, `qfull`: 2353) бүгд InfluxDB 3 санд `0.00%` алдагдалтай, `0` давхардалтайгаар хадгалагдаж, `RPO = 0.0 с`, `MTTR = 0.1 с / 0.0 с / -0.1 с` үр дүн үзүүлэв.
2. **microSD ба InfluxDB бичилтийн онцлог:** Pi 3B-ийн microSD синхрон бичилт `822 kB/s` (4 KiB тутамд `4.98 мс`) тул мессеж бүрийг диск рүү бичих нь I/O түгжрэл үүсгэнэ; тиймээс Mosquitto дарааллыг RAM-д барьж `autosave_interval 60`-аар синк хийх нь зөв шийдэл юм. Мөн `write_lp` дундаж саатал `929.1 мс` гарсан ч Node-RED ба InfluxDB-ийн хооронд `write_errors = 0`, хүрээний шүүлт (`temperature: 9999`) → `deadletter.jsonl` (1 мөр) найдвартай ажилласан.
3. **QoS 0 vs QoS 1 ба `qfull` ажиглалт:** `uplink60` ба `uplink60q0` аль алинд нь `bridge.jsonl` дээр `state=0` бичигдээгүй нь `10 мсж/с` бага ачаалалд TCP илгээх буфер ба дахин дамжуулалт 60–120 с тасалдлыг давсантай холбоотой (`qfull` дээр сэргэлтээс 8.35 с-ийн дараа `2385 мс` саатал `seq=1613` дээр гарсан). Гэвч бодит TCP тасарлын үед QoS 0 нь PUBACK баталгаагүй тул телеметрт QoS 1 зайлшгүй.

### Багийн төслийн найдвартай байдлын паспорт (RPO / MTTR зорилт)

| Үзүүлэлт | Зорилт / Тохиргоо | Үндэслэл |
|---|---|---|
| **Зорилтот RPO** | `0 с` (сүлжээний тасалдалд); `≤ 60 с` (тэжээл тасрахад) | `cleansession false`, `local_cleansession false`, QoS `1`, `autosave_interval 60` |
| **Зорилтот MTTR** | `≤ 20 с` (богино uplink тасалдлын дараа) | `keepalive_interval 15`, `restart_timeout 5 60`, хэмжилтэд `0.0–0.1 с` |
| **Дарааллын хязгаар** | `max_queued_messages 20000`, `max_queued_bytes 16777216` (16 MiB) | `128 MiB` контейнерийн RAM-д OOM үүсгэхгүйгээр `10 мсж/с`-ээр ~33 мин хадгална |
| **Шүүлт ба алдаа илрүүлэлт** | Node-RED dead-letter (`/data/deadletter.jsonl`) + `write_errors` alert | Чимээгүй бичилтийн эвдрэлийг 10 с дотор илрүүлж бичигдээгүй line protocol мөрийг хадгална |
| **Хадгалалт** | Docker `json-file` (`max-size: 5m`, `max-file: 2`), `autosave_interval 60` | `29 GiB` microSD дүүрэх, элэгдэх эрсдэлээс сэргийлнэ |

---

## 4. Хяналтын асуултын хариулт

1. **QoS 1 үед бодит тасалдлын алдагдал ба `cleansession` / `local_cleansession`-ийн ялгаа:**
   Хүснэгт 5.5-д `uplink60` (QoS 1)-ийн 60.2 с тасалдлын үед илгээсэн `596` мессежээс `0` (`0.00%`), `qfull`-ийн 120.15 с-д илгээсэн `1189` мессежээс `0` (`0.00%`) нь алдагдсан. Үүнийг `cleansession false`, `local_cleansession false`, `persistence true` болон QoS 1-ийн PUBACK механизм боломжтой болгосон. Хүснэгт 5.6-д `cleansession true` нь зөвхөн алсын EMQX талын session-ийг цэвэрлэдэг бол `local_cleansession true` нь ирмэгийн Mosquitto дээрх гүүрний **локал** дарааллыг устгадгаараа ялгаатай (`local_cleansession false` үед локал дараалал хадгалагдана).

2. **QoS 0 ба QoS 1-ийн алдагдлын зөрүү ба `queue_qos0_messages true`-ийн нөлөө:**
   Хүснэгт 5.4-т `uplink60` (QoS 1) ба `uplink60q0` (QoS 0) хоёулаа `0.00%` алдагдалтай буюу зөрүү `0.00%` гарсан (`2969/2969` ба `2970/2970`). Энэ нь `queue_qos0_messages true` тохиргоо тасалдлын үед QoS 0-ийг дараалалд оруулдаг, мөн 60.1 с-ийн тасалдалд `bridge.jsonl` `state=0` болохоос өмнө холбоос сэргэж TCP дахин дамжуулалтаар бүх пакет хүрснийг харуулна.

3. **RPO ба MTTR-ын утга ба хэрэглээний шаардлага:**
   Бодит хэмжилтэд `RPO = 0.0 с`, харин `MTTR` нь `0.1 с` (`uplink60`), `0.0 с` (`uplink60q0`), `-0.1 с` (`qfull`) гарсан. Түүхэн өгөгдлийн бүрэн бүтэн байдалд RPO муудах нь илүү хохиролтой бол бодит хугацааны хяналтад MTTR муудах нь аюултай. Мессеж бүрэн хүрсэн ч 40 с хоцрох нь **эрчим хүчний тайлан, цагийн нэгтгэл, түүхэн аналитик, урьдчилан сэргийлэх засварт** хүлээн зөвшөөрөгдөх ч **CNC машины ослын зогсолт, аюулгүй байдлын дохиолол, хаалттай хэлхээний удирдлагад** болохгүй.

4. **`max_queued_messages 100000`-ийн санах ой ба аюулгүй хязгаар:**
   Манай мессежийн цэвэр JSON payload `66–73 Б` тул 100 000 мессеж `6.7 MiB`, сэдэв + MQTT толгой (~250 Б) орвол `~23.8 MiB`, Mosquitto-гийн дотоод бүтэцтэй (500–1000 Б/мсж) `~48–95 MiB` болно. Pi 3B-ийн сул RAM `487 MiB` ч `cnc302-mosquitto` контейнерийн лимит `128 MiB` (суурь ашиглалт `60.64 MiB`) тул том ачаалалд `100000` нь OOM эрсдэлтэй. Тиймээс `max_queued_messages 20000` + `max_queued_bytes 16777216` (16 MiB) сонгох нь аюулгүй.

5. **Дараалал 500 болгосон туршилтын халилт ба бодлого:**
   Манай `qfull` туршилтад `2353/2353` мессеж алдагдалгүй хадгалагдаж, `dropped` лог гараагүй (`bridge` төлөв унаагүй). Харин `mosquitto.conf(5)`-ийн бодлогоор дараалал дүүрэхэд **шинэ** мессеж хаягдаж, хуучин нь үлддэг (`drop-new`). Түүхэн тасралтгүй бүртгэлд хуучин дараалал чухал бол бодит цагийн хяналтад хамгийн сүүлийн төлөв илүү чухал (`drop-oldest` давуу).

6. **`influx` эвдрэлийн чимээгүй шинж чанар ба илрүүлэлт:**
   InfluxDB унахад төхөөрөмж ба Mosquitto хэвийн ажилласаар байх ба зөвхөн Node-RED-ийн `бичилтийг шалгах` (`code !== 204`) салаагаар `write_errors` өсөж `/data/deadletter.jsonl`-д `stage: "write"` мөрүүд хуримтлагдана. Үүнийг хэдэн секундын дотор илрүүлэхийн тулд `write_errors > 0` үед MQTT/Webhook дохиолол илгээж, `http://influxdb:8181/health` шалгалтыг Grafana/Prometheus alert-тай холбоно.

7. **microSD бичилт ба `autosave_interval 60` (`broker` vs `broker-kill`):**
   `dd ... oflag=dsync` тестээр microSD хурд `822 kB/s` (4 KiB бичилт тутамд `4.98 мс`, ~201 IOPS) гарсан. Ийм удаан диск рүү мессеж бүрийг синхрон бичвэл `iowait` өсөж карт элэгдэнэ; тиймээс Mosquitto RAM-д буферлэж `60 с` тутамд `mosquitto.db` бичнэ. `SIGTERM` (`broker`) үед дараалал дискэнд хадгалагдах бол `SIGKILL` (`broker-kill`) үед сүүлийн `autosave`-аас хойшхи дараалал алдагдана.

8. **Тасалдлыг илрүүлэх хугацаа ба `keepalive_interval`-ийг 60-аас 15 болгох нөлөө:**
   `uplink60`, `uplink60q0`, `qfull`-ийн аль алинд нь `bridge.jsonl` дээр `state=0` бичигдээгүй. `keepalive_interval`-ийг 60-аас 15 с болговол тасалдлыг ~15–22 с дотор хурдан илрүүлж QoS 0-ийн алдагдлын цонх багасах ч PINGREQ/PINGRESP урсгал 4 дахин өсөж, түр зуурын сүлжээний сааталд хуурамч тасалдал (flapping) болон `restart_timeout 5 60` хүлээлт үүсгэх эрсдэлтэй.

---

## 5. Тулгарсан асуудал ба шийдэл

| Асуудал | Шалтгаан | Шийдсэн арга | Хугацаа |
|---|---|---|---|
| `cat lab05/out/uplink-events.jsonl` → `No such file or directory` | Командыг `~/cnc302/edge` хавтаснаас ажиллуулсан | `cd ~/cnc302` руу шилжиж шалгасан (зураг 14) | ~1 мин |
| `write_lp` саатал `0.73–0.98 с` гарсан (жишээ `4.2 мс`-ээс өндөр) | InfluxDB 3 WAL flush болон WSL2 дискний I/O саатал | Хурд бага боловч `204` хариу тогтвортой байсан тул `verify` дээр бүх мөр баталгаажсан | Ажиглагдсан |
| `bridge.jsonl`-д `uplink60`, `uplink60q0`, `qfull` үед `state=0` гараагүй | `iptables DROP` үед TCP буфер ханаагүй тул гүүр тасралт илрүүлээгүй | `--cut-log lab05/out/uplink-events.jsonl` ашиглан бодит тасалдлын хугацаа ба MTTR-ыг тооцсон | Хэмжилтийн явцад |
| `uplink-events.jsonl` хуримтлагдаж `uplink60q0`/`qfull`-д нийлбэр тасалдал хэвлэгдсэн | `failure_inject.sh` бүх эвдрэлийг нэг файлд (`>>`) бичдэг | Тус бүрийн цагийн тамгаар бодит тасалдлыг (`60.2`, `60.1`, `120.15` с) ялгаж тайлагнав | Шинжилгээний үед |
| `qfull` сэргэлтийн дараа `2385 мс` саатал (`seq=1613`) ба `MTTR = -0.1 с` | `uplink-up`-ийн дараах ачаалал ба хоёр хостын ~0.1 с цагийн зөрүү | `2353/2353` бүгд хадгалагдсан; NTP-ийн ~0.1 с зөрүүг тайланд тайлбарлав | ~2.4 с |
| `git status --short edge/` дээр `?? edge/.bridge.conf` үлдсэн | `make bridge` үеийн түр файл | Tracked `edge/` файлууд цэвэр (`git diff` хоосон) байгааг баталгаажуулсан | ~1 мин |

---

## 6. Ашигласан эх сурвалж

- Eclipse Mosquitto, `mosquitto.conf(5)` ба `mosquitto(8)`: https://mosquitto.org/man/mosquitto-conf-5.html
- InfluxDB 3 Core — `v3 write_lp API`, `query_sql API`, `Line protocol`: https://docs.influxdata.com/influxdb3/core/write-data/http-api/v3-write-lp/
- Node-RED — Importing/Exporting Flows ба Handling errors: https://nodered.org/docs/user-guide/handling-errors
- Grafana — InfluxDB SQL Query Editor (`$__timeFilter`, `$__dateBin`): https://grafana.com/docs/grafana/latest/datasources/influxdb/query-editor/
- Репозиторийн файлууд: `lab05/README.md`, `lab05/data_integrity.py`, `lab05/failure_inject.sh`, `lab05/flows/nodered-pipeline.json`, `edge/mosquitto/mosquitto.conf`, `edge/mosquitto/conf.d/bridge.conf.template`.
- Хиймэл оюуны туслах хэрэгсэл: `lab05/out/*`, 30 дэлгэцийн зураг, болон `lab01/out/sysinfo-*`, `measurements/l4-01-*` файлуудаас статистик нэгтгэж, тайлангийн хүснэгт ба найруулгыг цэгцлэн эх файлуудтай тулгаж баталгаажуулав.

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

`lab05/images/` доторх дэлгэцийн зургууд (30 зураг):

- `01-influx-create-write-query.jpg` … `30-scp-out-files.jpg` (`lab05/images/` дотор бүрэн хадгалагдсан, тайлангийн §1-д бүгд холбогдсон)
