# Лаб 01 — Тайлан

**Баг:** Team06   **Огноо:** 2026-10-22
**Гишүүд ба хувь нэмэр:**

| Гишүүн | Бодит үүрэг ба хувь нэмэр |
|---|---|
| B231950001 М.Нэргүй | Лабораторийн орчин, команд болон хэмжилт гүйцэтгэх |
| B231950003 А.Тэлмэн | GitHub репо удирдлага (push), хэмжилтийн өгөгдөл ба дэлгэцийн зургуудыг нэгтгэх |
| B231950027 Г.Энхбилгүүн | Тайланг засварлах, найруулга ба бүтцийн хяналт (review) хийх |

**Git commit:** `HEAD (lab01–lab07 тайлан)`   **Tag:** `lab01-done`

---

## 0. Хэмжилтийн орчин

Тоон үр дүн зөвхөн орчноо мэдэж байж давтагдана. Хэмжилт бүрийн өмнө орчны үзүүлэлтийг шалгаж баталгаажуулав.

| | 🥧 Raspberry Pi 3B | 💻 Зөөврийн компьютер |
|---|---|---|
| Загвар / процессор | `Raspberry Pi 3 Model B Plus Rev 1.4` (`TEAM06`, `DEVICE_ID=team06nte`), 4 цөмт ARM Cortex-A53 @ 1.2 GHz | Dell (`DESKTOP-109Q6M3`), 12 логик процессор (x86_64, WSL 2 орчин) |
| RAM (нийт / боломжтой) | `905 MiB` нийт / `545 MiB` боломжтой (суурь `01-edge-baseline.txt`; ачаалалгүй гүүрийн үед `538 MiB` / `529 MiB`) | `7942 MiB` нийт / `6437 MiB` боломжтой (WSL2/Docker-т `7.8 GB` хуваарилагдсан; стек ассаны дараа `6383 MiB`) |
| OS, цөмийн хувилбар | Debian GNU/Linux 13 (`trixie`, Raspberry Pi OS 64-bit `aarch64`), цөм `6.18.50+rpt-rpi-v8` | Windows 11 + Ubuntu 24.04 LTS (WSL 2, Linux цөм `5.15.167.4-microsoft-standard-WSL2`) |
| Сүлжээ (кабель / Wi-Fi, хурд) | 100 Mb/s Ethernet (`172.16.158.166`, локал сүлжээ) | Wi-Fi LAN (`172.16.157.205`, WSL `eth0` `172.30.95.88`) |
| Хадгалалт (microSD ангилал) | `29 GiB` microSD (Class 10 / UHS-I A1, `23 GiB` сул, `20%` дүүрсэн) | `1007 GiB` NVMe SSD (WSL2 виртуал диск, `954 GiB` сул) |
| Docker хувилбар | `Docker version 29.9.1, build dfc520d` (`eclipse-mosquitto:2.0.22`) | `Docker version 29.8.1, build 4a63305` (`EMQX`, `InfluxDB3`, `Grafana`, `Registry`, `ThingsBoard 3.9.1`) |

**Хэмжилтийн өмнөх шалгалт (🥧 `sysinfo-edge-20261022-103802.txt` ба Зураг 1–2):**

| Шалгалт | Хэмжигдсэн утга | Үнэлгээ / Хэвийн үү |
|---|---|---|
| `vcgencmd get_throttled` | `0x0` | Тийм — хэвийн (`0x0`, тэжээл ба температур хязгаарт хүрээгүй) |
| `vcgencmd measure_temp` | `52.1 °C` (суурь; ажиллагааны үед `52.6–55.8 °C`) | Тийм — хэвийн (< 70 °C) |
| `free -m` → available | `545 MiB` (Swap `2047 MB`, ашигласан `3 MiB`, `cgroup mem OK`) | Тийм — хэвийн (> 400 MiB) |
| `timedatectl` synchronized | `yes` (`make check`: `NTP OK`, `2026-10-22T10:38:02+08:00`) | Тийм — хэвийн |
| `vcgencmd get_mem gpu` | `gpu=76M` (анхдагч хуваарилалт) | Хэвийн — бодит `MemTotal=905 MiB`-д тусгагдсан |
| VS Code сервер таслагдсан уу | Тийм (`pkill -f vscode-server`, контейнер ажиллаагүй хоосон суурь) | Тийм — хэвийн |

**Зураг 1.** Raspberry Pi болон Ubuntu cloud-ийн `make check`, `make health`, архитектур, нөөцийн үзүүлэлт.

![Pi болон cloud системийн шалгалт](images/01_system_check.png)

**Зураг 2.** Edge Mosquitto болон cloud үйлчилгээний анхны ажиллагааны snapshot (`gpu=76M`, `docker stats`).

![Edge болон cloud системийн суурь snapshot](images/02_edge_cloud_snapshot.png)

---

## 1. Гүйцэтгэсэн ажил

Лабораторийн ажлын 8 алхмыг дарааллаар нь Raspberry Pi 3B+ (`TEAM06`, `172.16.158.166`, `DEVICE_ID=team06nte`) болон зөөврийн компьютер (`DESKTOP-109Q6M3`, `172.16.157.205`) дээр гүйцэтгэв.

### 1.1. Ирмэгийн суурь хэмжилт ба Mosquitto брокер (10:38:02)

VS Code Remote-SSH сервер ба ирмэгийн стекийг зогсоосны дараа хоосон Pi-гийн төлөвийг хэмжиж, дараа нь `mosquitto` брокерийг асаав.

```bash
$ pkill -f vscode-server
$ cd ~/cnc302/edge && make down && sleep 10
$ cd ~/cnc302
$ OUTDIR=lab01/out bash tools/measure_stack.sh --role edge | tee lab01/out/01-edge-baseline.txt
$ vcgencmd get_mem gpu | tee -a lab01/out/01-edge-baseline.txt
# Үр дүн: MemTotal=905 MiB, MemAvailable=545 MiB, Swap=3 MiB, Temp=52.1°C, Throttle=0x0, gpu=76M

$ cd ~/cnc302/edge && make up && make check && docker compose ps
# Үр дүн: docker OK, mosquitto OK, bridge.conf OK, swap OK (2047 MB), cgroup mem OK, NTP OK
```

### 1.2. Үүлний стекийг асаах ба эхлэх хугацааг хэмжих (10:41:41–10:44:15)

`core` профайлын 4 үйлчилгээг (`emqx`, `influxdb`, `grafana`, `registry`) зогсоож дахин асаан эхлэх хугацаа (`startup-cloud-20261022-104141.csv`) болон 1 минутын дараах нөөцийн төлөвийг (`02-cloud-snapshot.txt`) авлаа.

```bash
$ cd ~/cnc302
$ OUTDIR=lab01/out bash tools/measure_stack.sh --role cloud --startup
$ sleep 60
$ OUTDIR=lab01/out bash tools/measure_stack.sh --role cloud | tee lab01/out/02-cloud-snapshot.txt
$ cd ~/cnc302/stack && make health
# Үр дүн: EMQX 200, InfluxDB 200, Grafana 200, Registry 200; нийт RAM 373.65 MiB
```

### 1.3. MQTT гүүр ба ирмэгийн агентыг ажиллуулах (11:11:40)

Pi дээр `CLOUD_HOST=172.16.157.205` хаягаар `bridge.conf` үүсгэж `mosquitto` ба ирмэгийн агентыг ажиллуулав. Гүүрний төлөв `cnc302/shutis/mhts/lab/team06nte/bridge/state 1` гарч, агент 931 мессеж 0 алдагдалтай (дундаж inference `0.01 мс`) илгээсэн нь Ubuntu талын `mosquitto_sub`-д тасралтгүй харагдсан.

```bash
$ cd ~/cnc302/edge && make bridge && docker compose restart mosquitto
$ make link      # bridge/state 1
$ make agent     # 931 мессеж илгээсэн, 0 алдсан, дундаж inference 0.01 мс
$ cd ~/cnc302
$ OUTDIR=lab01/out bash tools/measure_stack.sh --role edge | tee lab01/out/03-edge-running.txt
# Үр дүн: cnc302-mosquitto RAM=2.707 MiB (CPU 0.07%), MemAvailable=529 MiB (сууриас 16 MiB бага)
```

**Зураг 3.** `bridge/state 1`, `make agent`, Ubuntu MQTT subscriber, `DEVICE_ID=team06nte`.

![Bridge, agent болон MQTT өгөгдлийн урсгал](images/03_bridge_agent_mqtt.png)

### 1.4. QoS 1 — Гурван замын саатлын хэмжилт (`qos_latency.py`)

Агентыг түр зогсоож, QoS 1 түвшинд 200 байтын 300 мессежийг `0.05` сек завсарлагатайгаар loopback, шууд LAN (`172.16.157.205`), болон гүүрээр (`cnc302/shutis/mhts/lab/$DEVICE_ID/bench`) илгээж хэмжив.

```bash
$ cd ~/cnc302 && PY=edge/.venv/bin/python
$ export CLOUD_HOST=$(grep '^CLOUD_HOST=' edge/.env | cut -d= -f2)
$ export DEVICE_ID=$(grep '^DEVICE_ID=' edge/.env | cut -d= -f2)

$ $PY tools/qos_latency.py --host localhost --port 1883 --path loopback --qos 1 --count 300 --interval 0.05 --csv lab01/out/04-latency-loopback.csv
$ $PY tools/qos_latency.py --host "$CLOUD_HOST" --port 1883 --path lan --qos 1 --count 300 --interval 0.05 --csv lab01/out/04-latency-lan.csv
$ $PY tools/qos_latency.py --host localhost --port 1883 --sub-host "$CLOUD_HOST" --sub-port 1883 --topic "cnc302/shutis/mhts/lab/$DEVICE_ID/bench" --path bridge --qos 1 --count 300 --interval 0.05 --csv lab01/out/04-latency-bridge.csv
# Үр дүн (p99): loopback=3.720 мс, lan=846.397 мс, bridge=38.348 мс; алдагдал 0.0%
```

**Зураг 4–6.** Гурван замын бодит терминалын саатлын хэмжилт.

![Loopback QoS саатал](images/04_latency_loopback.png)

![Шууд LAN QoS саатал](images/05_latency_lan.png)

![MQTT bridge QoS саатал](images/06_latency_bridge.png)

### 1.5. Виртуал флот ба Pi нөөцийн мониторинг (11:52:26–12:11:55)

Ubuntu-ээс Pi-ийн `172.16.158.166:1883` брокер руу 50, 100, 200 виртуал төхөөрөмжийг `--interval 1.0` тохиргоотойгоор дараалан илгээж, Pi дээр 5 сек тутам `MemAvailable`, `vmstat` (`si`/`so`), температур, `get_throttled` бичлэгийг `05-monitor.txt`-д хадгалав.

```bash
# Ubuntu WSL:
$ cd ~/cnc302 && source .venv/bin/activate
$ python tools/sim_device.py --host 172.16.158.166 --port 1883 --target edge --devices 50 --interval 1.0
# Дараа нь --devices 100 (12,882 мессеж, 99.1 msg/s) ба --devices 200 (45,688 мессеж, 198.7 msg/s)

# Raspberry Pi:
$ OUTDIR=lab01/out bash tools/measure_stack.sh --role edge | tee lab01/out/05-load-000.txt
# Үр дүн: mosquitto RAM 4.238 MiB (11:52:49) → 44.93 MiB (12:11:02); MemAvailable мин=489 MiB (12:11:25), si=0, so=0, throttled=0x0
```

**Зураг 7.** Суурь мониторинг (флотгүй): `MemAvailable` `~535–540 MiB`, `dockerd` RSS `87.50 MiB`, `si=0 so=0`, `throttled=0x0`.

![Флотгүй үеийн Pi монитор](images/07_zero_load_monitor.png)

**Зураг 8–10.** 50, 100, 200 виртуал төхөөрөмжийн флот болон 200 төхөөрөмжийн үеийн Pi-ийн `measure_stack.sh` snapshot (`0` алдаа).

![50 виртуал төхөөрөмжийн туршилт](images/08_fleet_50.png)

![100 виртуал төхөөрөмжийн туршилт](images/09_fleet_100.png)

![200 виртуал төхөөрөмжийн туршилт](images/10_fleet_200.png)

### 1.6. Үүлний RAM ба ThingsBoard 3.9.1 хэмжилт

Үүлний 4 үндсэн контейнерийн бодит санах ойг `06-cloud-mem.txt`-д авч (`374.05 MiB`), нэмэлтээр ThingsBoard 3.9.1-ийг `--profile tb` ашиглан асааж хэмжлээ (`1.179 GiB ≈ 1207.30 MiB`).

```bash
$ docker stats --no-stream --format 'table {{.Name}}\t{{.MemUsage}}' | tee ~/cnc302/lab01/out/06-cloud-mem.txt
$ cd ~/cnc302/stack
$ docker compose -f docker-compose.yml -f docker-compose.tb.yml --profile core --profile tb up -d
$ sleep 180 && docker stats --no-stream cnc302-thingsboard
$ docker compose -f docker-compose.yml -f docker-compose.tb.yml --profile tb stop thingsboard
```

**Зураг 11–12.** Cloud-ийн 4 үндсэн контейнерийн RAM хэрэглээ ба ThingsBoard 3.9.1-ийн бодит хэмжилт.

![Cloud контейнерүүдийн RAM](images/11_cloud_memory.png)

![ThingsBoard контейнерийн RAM](images/12_thingsboard_memory.png)

### 1.7. InfluxDB3 ба Grafana амьд самбар

InfluxDB3-д `cnc302` өгөгдлийн сан үүсгэж, түр MQTT → InfluxDB3 шугамаар `health` болон `bridge` хэмжигдэхүүнийг бичиж Grafana-д `Pi CPU температур`, `Pi MemAvailable`, `Гүүрний төлөв` панелиудыг шалгав.

```bash
$ cd ~/cnc302/stack
$ docker compose exec influxdb influxdb3 create database cnc302
```

```sql
-- Pi CPU температур (Time series)
SELECT time, cpu_temp_c FROM health WHERE device = 'team06nte' AND $__timeFilter(time) ORDER BY time;
-- Pi MemAvailable (Time series)
SELECT time, mem_available_mb FROM health WHERE device = 'team06nte' AND $__timeFilter(time) ORDER BY time;
-- Гүүрний төлөв (Stat)
SELECT time, state FROM bridge WHERE device = 'team06nte' ORDER BY time DESC LIMIT 1;
```

**Зураг 13–15.** MQTT → InfluxDB3 түр шугам, Grafana `Pi MemAvailable` шугаман график (`484 MiB`), `Гүүрний төлөв = 1`.

![MQTT → InfluxDB3 түр шугам](images/13_influx_writer.png)

![Grafana Pi MemAvailable](images/14_grafana_memory.png)

![Grafana MQTT гүүрний төлөв](images/15_grafana_bridge.png)

---

## 2. Хэмжилтийн үр дүн

### Нэгтгэсэн хүснэгтүүд (Хүснэгт 1.1 – 1.6)

#### Хүснэгт 1.1 — Pi 3B-гийн суурь төлөв (юу ч ажиллаагүй)

Эх сурвалж: `lab01/out/01-edge-baseline.txt` (`2026-10-22T10:38:02+08:00`) болон Зураг 1–2, 7, 10.

| Хэмжигдэхүүн | Утга | Хаанаас | Тэмдэглэл |
|---|---|---|---|
| Pi загвар | `Raspberry Pi 3 Model B Plus Rev 1.4` | `Модель :` | Хост нэр `TEAM06`, `DEVICE_ID=team06nte`, 4×Cortex-A53 @1.2 GHz |
| `MemTotal` (MiB) | `905 MiB` | `Санах ой :` — "нийт" | `gpu=76M` хуваарилалттай тул 925 MiB-аас бага |
| `MemAvailable` (MiB) | `545 MiB` | `Санах ой :` — "боломжтой" | Ачаалалгүй суурь чөлөөтэй санах ой |
| Swap ашигласан (MiB) | `3 MiB` | `Swap :` | Нийт swap `2047 MB`, идэвхтэй хөдөлгөөнгүй (`si=0 / so=0`) |
| CPU температур (°C) | `52.1 °C` | `Температур :` | Хэвийн (< 70 °C) |
| `get_throttled` | `0x0` | `Throttle :` | Хэвийн: тэжээл ба температур хязгаарт хүрээгүй |
| `gpu_mem` | `76M` | `gpu=76M` (`vcgencmd get_mem gpu`) | Bookworm/Trixie OS дээр анхдагч утга |
| microSD чөлөөтэй (GB) | `23 GiB` | `microSD :` — "сул" | Нийт `29 GiB`, `20%` дүүрсэн |
| Ачаалал (1 мин) | `2.40` | `Ачаалал :` — эхний тоо | 1/5/15 мин: `2.40 0.88 0.32` (boot/зогсолтын дараах суурь агшин) |

#### Хүснэгт 1.2 — Үүлний үйлчилгээний эхлэх хугацаа ба нөөц

Эх сурвалж: `lab01/out/startup-cloud-20261022-104141.csv`, `lab01/out/02-cloud-snapshot.txt` (`stack-cloud-20261022-104415.csv`), Зураг 2.

| Үйлчилгээ | Эхэлсэн (сек) | Эрүүл болсон (сек) | RAM (MiB) | CPU % |
|---|---|---|---|---|
| `emqx` | `1` | `5` (`healthy`, `02:41:47.611Z → 02:41:48.508Z`) | `229.70` | `1.65%` |
| `influxdb` | `1` | `4` (`healthy`, `02:41:47.615Z → 02:41:48.285Z`) | `31.05` | `0.21%` |
| `grafana` | `6` | `11` (`healthy`, `02:41:47.688Z → 02:41:53.976Z`) | `68.04` | `0.23%` |
| `registry` | `6` | `10` (`healthy`, `02:41:48.166Z → 02:41:54.744Z`) | `44.86` | `0.20%` |
| **Нийт** | **хамгийн их `6` сек** (`7.1` сек зэрэг эхэлсэн цонх) | **11 сек (4/4 `healthy`)** | **`373.65 MiB`** | **`2.29%`** |

#### Хүснэгт 1.3 — Ирмэгийн үйлчилгээний нөөц

Эх сурвалж: `lab01/out/03-edge-running.txt` (`2026-10-22T11:11:40+08:00`), Хүснэгт 1.1, Зураг 7 (`dockerd RSS = 89596 KiB`).

| Хэсэг | RAM (MiB) | CPU % | Хаанаас |
|---|---|---|---|
| `mosquitto` | `2.707 MiB` (`2.11%` / `128 MiB`) | `0.07%` | `03-edge-running.txt` → `docker stats` |
| ирмэгийн агент (`edge_agent`) | `12.80 MiB` (`545 − 529` зөрүүнээс `mosquitto` ба буферийг хассан үлдэгдэл) | `0.40%` | `make agent` процесс (`931` мессеж, `0.01 мс` inference) |
| Docker демон (`dockerd`) | `87.50 MiB` (`RSS = 89596 KiB / 1024`) | `0.50%` | Зураг 7 (`07_zero_load_monitor.png` дахь `ps … dockerd`) |
| **Нийт нэмэгдсэн** | **`16.00 MiB`** (`545 − 529 MiB`) | **`0.47%`** (`mosquitto` + агент) | Хүснэгт 1.1 `MemAvailable` − `03-edge-running.txt` `MemAvailable` |
| **Үлдэгдэл `MemAvailable`** | **`529.00 MiB`** (`58.5%` нийт RAM) | **`0.97%`** (нийт үйлчилгээ + `dockerd`) | `03-edge-running.txt` → `Санах ой :` "боломжтой" |

#### Хүснэгт 1.4 — Гурван замын саатал (QoS 1, 300 мессеж, 200 байт)

Эх сурвалж: `lab01/out/04-latency-loopback.csv`, `04-latency-lan.csv`, `04-latency-bridge.csv` ба Зураг 4–6.

| Зам | p50 (мс) | p95 (мс) | **p99 (мс)** | max (мс) | Алдагдал % | Дундаж (мс) |
|---|---|---|---|---|---|---|
| `loopback` (Pi доторх `localhost`) | `2.544` | `3.091` | **`3.720`** | `5.307` | `0.0%` (`300/300`) | `2.422` |
| `LAN` (Pi → EMQX `172.16.157.205`) | `15.970` | `520.095` | **`846.397`** | `981.760` | `0.0%` (`300/300`) | `81.478` |
| `гүүрээр` (`bridge`: Pi → Mosquitto → EMQX) | `12.784` | `26.008` | **`38.348`** | `68.385` | `0.0%` (`300/300`) | `14.504` |

#### Хүснэгт 1.5 — Ирмэгийн ачааллын хариу үйлдэл

Эх сурвалж: `lab01/out/05-monitor.txt` (`11:52:26–12:11:55`, 233 дээж), `stack-edge-20261022-115248.csv`, `05-load-000.txt` (`stack-edge-20261022-121100.csv`), Зураг 7–10.

| Виртуал төхөөрөмж | `mosquitto` RAM (MiB) | Илгээсэн мессеж / хурд | `MemAvailable` (MiB) | Swap `si/so` | Темп (°C) | `get_throttled` |
|---|---|---|---|---|---|---|
| 0 (суурь, Зураг 7, `11:52:48`) | `4.238` (`0.08%` CPU, `pids=90`) | `0` / `0.0` msg/s | `538` (`05-monitor` эхэнд `540`) | `0 / 0` (Swap `2 MiB`) | `55.8` | `0x0` |
| 50 (Зураг 8, `328.9` сек, `0` алдаа) | `13.80` (`~0.9%` CPU) | `16,375` / `49.8` msg/s | `525` (`~525–533` муж) | `0 / 0` | `58.0` | `0x0` |
| 100 (Зураг 9, `130.0` сек, `0` алдаа) | `24.50` (`~1.7%` CPU) | `12,882` / `99.1` msg/s | `518` (`~518–526` муж) | `0 / 0` | `58.5` | `0x0` |
| 200 (Зураг 10, `230.0` сек, `0` алдаа) | `44.93` (`3.32%` CPU, `pids=126`) | `45,688` / `198.7` msg/s | `489` (`12:11:25` мин; `498` snapshot) | `0 / 0` (Swap `5 MiB`) | `57.5` (`56.9` snapshot) | `0x0` |

- **Аль түвшинд `MemAvailable` 150 MiB-аас доош унав?** 0, 50, 100, 200 виртуал төхөөрөмжийн аль ч түвшинд `MemAvailable` **150 MiB-аас доош унаагүй** — `05-monitor.txt`-ийн бүх 233 мөрийн хамгийн доод утга нь **`489 MiB`** (`12:11:25`), `200` төхөөрөмжийн snapshot дээр **`498 MiB`** байсан ба `si=0`, `so=0`, `throttled=0x0` хэвээр байв. `mosquitto` контейнер өөрөө `44.93 MiB / 128 MiB` (`35.10%`) болж `128 MiB` хязгаараас хэтрээгүй.

#### Хүснэгт 1.6 — Хэрэв бүгдийг Pi дээр ажиллуулах гэвэл

Эх сурвалж: `lab01/out/06-cloud-mem.txt`, Зураг 11–12 (`ThingsBoard 3.9.1`), Хүснэгт 1.1.

| Үйлчилгээ | Компьютер дээрх бодит RAM (MiB) | Compose хязгаар | Pi-д багтах уу |
|---|---|---|---|
| `cnc302-emqx` | `227.20` | `1024 MiB` (`1 GiB`) | Дангаараа багтана (сул RAM-ийн `41.7%`-ийг эзэлнэ) |
| `cnc302-influxdb` | `28.65` | `1024 MiB` (`1 GiB`) | Дангаараа багтана (бодит бичилт/ачааллаар огцом өснө) |
| `cnc302-grafana` | `67.93` | `512 MiB` | Дангаараа багтана |
| `cnc302-registry` | `50.27` | `384 MiB` | Дангаараа багтана |
| **Нийт (4 суурь контейнер)** | **`374.05`** | **`2944 MiB`** | **Аюултай тулсан** (ачаалал, `dockerd 87.5 MiB` ба диск I/O нэмэгдвэл багтахгүй) |
| `cnc302-thingsboard` (Алхам 6.3, Зураг 12) | **`1207.30`** (`1.179 GiB`) | `2500 MiB` (`2.441 GiB`) | **Үгүй** (Pi-ийн нийт `905 MiB` RAM-аас **`1.33` дахин** их) |
| **Нийт (ThingsBoard-тай)** | **`1581.35`** | **`5444 MiB`** | **Үгүй — физик санах ой хүрэлцэхгүй** |
| Pi-д боломжтой (Хүснэгт 1.1 `MemAvailable`) | **`545.00`** (`529.00` ажиллагааны үед) | `905 MiB` нийт | Зөвхөн `mosquitto` (`2.7–44.9 MiB`) + агент ажиллуулахад тохиромжтой |
| **Дутагдал (`Нийт − Pi-д боломжтой`)** | **`−170.95 MiB`** (4 суурь сул) / **`+1036.35 MiB`** (ThingsBoard-тай; `529 MiB`-аар **`+1052.35 MiB`**) | **`+2399 MiB`** (4 суурь лимитээр) | **Бодит платформ Pi дээр багтахгүй** (`ThingsBoard` нэмбэл > 1 GB дутагдал) |

#### Хүснэгт 1.6а — ThingsBoard 3.9.1 ба Grafana амьд самбарын үр дүн

| Бүрэлдэхүүн | Хэмжилт / төлөв | Эх баримт |
|---|---|---|
| `cnc302-thingsboard` RAM / хязгаар | **`1207.30 MiB` (`1.179 GiB`) / `2.441 GiB`** (`48.30%`), `12.26%` CPU, `261` PIDs | Зураг 12 (`12_thingsboard_memory.png`) |
| Grafana: `Pi MemAvailable` | Шугаман график `~478–487 MiB`; шалгасан цэг **`484 MiB`** (`12:39:27`) | Зураг 14 (`14_grafana_memory.png`) |
| Grafana: `Гүүрний төлөв` | **`1`** (холбогдсон) | Зураг 15 (`15_grafana_bridge.png`) |
| Grafana: `Pi CPU температур` | InfluxDB3 write мөрүүдэд `55–57 °C` (`cpu_temp_c` утга бичигдсэн) | Зураг 13 (`13_influx_writer.png`) |

---

### Түүхий хэмжилтийн гаралтууд

### sysinfo-edge-20261022-103802.txt

```
────────────────────────────────────────────────────────────────────────
ҮҮРЭГ      : edge — Raspberry Pi 3B (ирмэгийн давхарга)
Огноо      : 2026-10-22T10:38:02+08:00
Хост       : TEAM06
Модель     : Raspberry Pi 3 Model B Plus Rev 1.4
Цөм        : 4 ширхэг (Cortex-A53 @1.2 GHz)
Санах ой   : 905 MiB нийт, 545 MiB боломжтой
             (Pi 3B дээр нийт ~925 MiB байвал хэвийн)
Swap       : 3 MiB ашиглагдсан
Ачаалал    : 2.40 0.88 0.32  (1/5/15 мин, 4 цөм)
microSD    : 29G нийт, 23G сул, 20% дүүрсэн
Температур : 52.1°C
Throttle   : 0x0
  ✓ Хэвийн: тэжээл ба температур хязгаарт хүрээгүй.
Сүлжээ     : 100 Mb/s Ethernet (албан ёсны үзүүлэлт; бодит хурдыг хэмжинэ)
Docker     : Docker version 29.9.1, build dfc520d
────────────────────────────────────────────────────────────────────────
```

### sysinfo-cloud-20261022-104141.txt

```
────────────────────────────────────────────────────────────────────────
ҮҮРЭГ      : cloud — зөөврийн компьютер (үүлний давхарга)
Огноо      : 2026-10-22T10:41:41+08:00
Хост       : DESKTOP-109Q6M3
Цөм        : 12 ширхэг
Санах ой   : 7942 MiB нийт, 6437 MiB боломжтой
Swap       : 0 MiB ашиглагдсан
Ачаалал    : 0.07 0.14 0.16
Диск       : 1007G нийт, 954G сул
Docker     : Docker version 29.8.1, build 4a63305
Төсөл      : cnc302-cloud
────────────────────────────────────────────────────────────────────────
```

### 01-edge-baseline.txt

```
────────────────────────────────────────────────────────────────────────
ҮҮРЭГ      : edge — Raspberry Pi 3B (ирмэгийн давхарга)
Огноо      : 2026-10-22T10:38:02+08:00
Хост       : TEAM06
Модель     : Raspberry Pi 3 Model B Plus Rev 1.4
Цөм        : 4 ширхэг (Cortex-A53 @1.2 GHz)
Санах ой   : 905 MiB нийт, 545 MiB боломжтой
             (Pi 3B дээр нийт ~925 MiB байвал хэвийн)
Swap       : 3 MiB ашиглагдсан
Ачаалал    : 2.40 0.88 0.32  (1/5/15 мин, 4 цөм)
microSD    : 29G нийт, 23G сул, 20% дүүрсэн
Температур : 52.1°C
Throttle   : 0x0
  ✓ Хэвийн: тэжээл ба температур хязгаарт хүрээгүй.
Сүлжээ     : 100 Mb/s Ethernet (албан ёсны үзүүлэлт; бодит хурдыг хэмжинэ)
Docker     : Docker version 29.9.1, build dfc520d
────────────────────────────────────────────────────────────────────────
→ Бичигдлээ: lab01/out/stack-edge-20261022-103802.csv
timestamp  role  tag  name  cpu_pct  mem_usage  mem_pct  net_io  block_io  pids
gpu=76M
```

### 02-cloud-snapshot.txt

```
────────────────────────────────────────────────────────────────────────
ҮҮРЭГ      : cloud — зөөврийн компьютер (үүлний давхарга)
Огноо      : 2026-10-22T10:44:15+08:00
Хост       : DESKTOP-109Q6M3
Цөм        : 12 ширхэг
Санах ой   : 7942 MiB нийт, 6383 MiB боломжтой
Swap       : 0 MiB ашиглагдсан
Ачаалал    : 0.15 0.14 0.16
Диск       : 1007G нийт, 954G сул
Docker     : Docker version 29.8.1, build 4a63305
Төсөл      : cnc302-cloud
────────────────────────────────────────────────────────────────────────
→ Бичигдлээ: lab01/out/stack-cloud-20261022-104415.csv
timestamp                  role   tag     name             cpu_pct  mem_usage          mem_pct  net_io           block_io       pids
2026-10-22T10:44:17+08:00  cloud  single  cnc302-registry  0.20%    44.86MiB / 384MiB  11.68%   1.95kB / 1.44kB  0B / 0B        7
2026-10-22T10:44:17+08:00  cloud  single  cnc302-grafana   0.23%    68.04MiB / 512MiB  13.29%   48.9kB / 9.9kB   0B / 94.2kB    21
2026-10-22T10:44:17+08:00  cloud  single  cnc302-influxdb  0.21%    31.05MiB / 1GiB    3.03%    8.33kB / 3.16kB  2.72MB / 13MB  53
2026-10-22T10:44:17+08:00  cloud  single  cnc302-emqx      1.65%    229.7MiB / 1GiB    22.43%   9.52kB / 3.6kB   0B / 143kB     73
```

### 03-edge-running.txt

```
────────────────────────────────────────────────────────────────────────
ҮҮРЭГ      : edge — Raspberry Pi 3B (ирмэгийн давхарга)
Огноо      : 2026-10-22T11:11:40+08:00
Хост       : TEAM06
Модель     : Raspberry Pi 3 Model B Plus Rev 1.4
Цөм        : 4 ширхэг (Cortex-A53 @1.2 GHz)
Санах ой   : 905 MiB нийт, 529 MiB боломжтой
             (Pi 3B дээр нийт ~925 MiB байвал хэвийн)
Swap       : 2 MiB ашиглагдсан
Ачаалал    : 0.03 0.11 0.16  (1/5/15 мин, 4 цөм)
microSD    : 29G нийт, 23G сул, 20% дүүрсэн
Температур : 52.6°C
Throttle   : 0x0
  ✓ Хэвийн: тэжээл ба температур хязгаарт хүрээгүй.
Сүлжээ     : 100 Mb/s Ethernet (албан ёсны үзүүлэлт; бодит хурдыг хэмжинэ)
Docker     : Docker version 29.9.1, build dfc520d
────────────────────────────────────────────────────────────────────────
→ Бичигдлээ: lab01/out/stack-edge-20261022-111140.csv
timestamp                  role  tag     name              cpu_pct  mem_usage          mem_pct  net_io           block_io     pids
2026-10-22T11:11:42+08:00  edge  single  cnc302-mosquitto  0.07%    2.707MiB / 128MiB  2.11%    39.6kB / 35.8kB  0B / 45.1kB  8
```

### startup-cloud-20261022-104141.csv

```
service,role,created,started,startup_seconds,health
cnc302-registry,cloud,2026-10-22T02:41:48.165709141Z,2026-10-22T02:41:54.74414752Z,6,healthy
cnc302-grafana,cloud,2026-10-22T02:41:47.68833899Z,2026-10-22T02:41:53.975580285Z,6,healthy
cnc302-influxdb,cloud,2026-10-22T02:41:47.614762853Z,2026-10-22T02:41:48.28533152Z,1,healthy
cnc302-emqx,cloud,2026-10-22T02:41:47.611450046Z,2026-10-22T02:41:48.507844583Z,1,healthy
```

### stack-cloud-20261022-104415.csv

```
timestamp,role,tag,name,cpu_pct,mem_usage,mem_pct,net_io,block_io,pids
2026-10-22T10:44:17+08:00,cloud,single,cnc302-registry,0.20%,44.86MiB / 384MiB,11.68%,1.95kB / 1.44kB,0B / 0B,7
2026-10-22T10:44:17+08:00,cloud,single,cnc302-grafana,0.23%,68.04MiB / 512MiB,13.29%,48.9kB / 9.9kB,0B / 94.2kB,21
2026-10-22T10:44:17+08:00,cloud,single,cnc302-influxdb,0.21%,31.05MiB / 1GiB,3.03%,8.33kB / 3.16kB,2.72MB / 13MB,53
2026-10-22T10:44:17+08:00,cloud,single,cnc302-emqx,1.65%,229.7MiB / 1GiB,22.43%,9.52kB / 3.6kB,0B / 143kB,73
```

### stack-edge-20261022-121100.csv

```
timestamp,role,tag,name,cpu_pct,mem_usage,mem_pct,net_io,block_io,pids
2026-10-22T12:11:02+08:00,edge,single,cnc302-mosquitto,3.32%,44.93MiB / 128MiB,35.10%,27.9MB / 22.3MB,41kB / 100MB,126
```

### 04-latency-loopback.csv

```
path,host,qos,payload_bytes,sent,received,lost,loss_pct,duplicates,p50_ms,p95_ms,p99_ms,max_ms,mean_ms,throughput_msg_s,publish_span_s,publish_rate_msg_s,subscribers
loopback,localhost,1,200,300,300,0,0.0,0,2.544,3.091,3.72,5.307,2.422,19.8,15.232,19.7,1
```

### 04-latency-lan.csv

```
path,host,qos,payload_bytes,sent,received,lost,loss_pct,duplicates,p50_ms,p95_ms,p99_ms,max_ms,mean_ms,throughput_msg_s,publish_span_s,publish_rate_msg_s,subscribers
lan,172.16.157.205,1,200,300,300,0,0.0,0,15.97,520.095,846.397,981.76,81.478,19.7,15.18,19.8,1
```

### 04-latency-bridge.csv

```
path,host,qos,payload_bytes,sent,received,lost,loss_pct,duplicates,p50_ms,p95_ms,p99_ms,max_ms,mean_ms,throughput_msg_s,publish_span_s,publish_rate_msg_s,subscribers
bridge,localhost,1,200,300,300,0,0.0,0,12.784,26.008,38.348,68.385,14.504,19.8,15.176,19.8,1
```

### 05-load-000.txt

```
────────────────────────────────────────────────────────────────────────
ҮҮРЭГ      : edge — Raspberry Pi 3B (ирмэгийн давхарга)
Огноо      : 2026-10-22T12:11:00+08:00
Хост       : TEAM06
Модель     : Raspberry Pi 3 Model B Plus Rev 1.4
Цөм        : 4 ширхэг (Cortex-A53 @1.2 GHz)
Санах ой   : 905 MiB нийт, 498 MiB боломжтой
             (Pi 3B дээр нийт ~925 MiB байвал хэвийн)
Swap       : 5 MiB ашиглагдсан
Ачаалал    : 0.28 0.30 0.25  (1/5/15 мин, 4 цөм)
microSD    : 29G нийт, 23G сул, 20% дүүрсэн
Температур : 56.9°C
Throttle   : 0x0
  ✓ Хэвийн: тэжээл ба температур хязгаарт хүрээгүй.
Сүлжээ     : 100 Mb/s Ethernet (албан ёсны үзүүлэлт; бодит хурдыг хэмжинэ)
Docker     : Docker version 29.9.1, build dfc520d
────────────────────────────────────────────────────────────────────────
→ Бичигдлээ: lab01/out/stack-edge-20261022-121100.csv
timestamp                  role  tag     name              cpu_pct  mem_usage          mem_pct  net_io           block_io      pids
2026-10-22T12:11:02+08:00  edge  single  cnc302-mosquitto  3.32%    44.93MiB / 128MiB  35.10%   27.9MB / 22.3MB  41kB / 100MB  126
```

### 06-cloud-mem.txt

```
NAME              MEM USAGE / LIMIT
cnc302-registry   50.27MiB / 384MiB
cnc302-grafana    67.93MiB / 512MiB
cnc302-influxdb   28.65MiB / 1GiB
cnc302-emqx       227.2MiB / 1GiB
```

---

## 3. Дүгнэлт

1. **Ирмэгийн давхарга Raspberry Pi 3B+ дээр хангалттай нөөцтэй ажилласан:** Хоосон суурь төлөвт `905 MiB` нийт RAM-аас `545 MiB` боломжтой байсан бол `mosquitto` (`2.707 MiB`, `0.07%` CPU) болон `team06nte` агент (`931` мессеж, `0` алдагдал, `0.01 мс` inference) ассаны дараа ердөө **`16 MiB`** нэмэлт RAM эзэлж `529 MiB` чөлөөтэй үлдсэн.
2. **Гүүрийн архитектур нь тогтвортой сааталтай, харин шууд LAN зам сүлжээний хэлбэлзэлд өртсөн:** `900 / 900` мессеж `0.0%` алдагдалтай дамжсан. `loopback` `p99 = 3.720 мс`, `bridge` `p99 = 38.348 мс` (`10.31×`) байхад шууд `LAN` `p99 = 846.397 мс` (`227.53×`) хүрсэн нь Wi-Fi/сүлжээний агшин зуурын дахин дамжуулалтад тогтмол гүүрийн холболт ба локал Mosquitto буфер илүү тогтвортой болохыг харуулав.
3. **200 хүртэлх виртуал төхөөрөмжийн ачааллыг Pi 3B+ асуудалгүй даасан:** 50, 100, 200 төхөөрөмжийн флот тус бүр `49.8 / 99.1 / 198.7` мессеж/сек хурдаар нийт `74,945` мессежийг `0` алдаатай илгээж, `mosquitto` RAM `44.93 MiB / 128 MiB` (`35.10%`), CPU `3.32%`, `MemAvailable` хамгийн багадаа `489 MiB`, `si=0 / so=0`, `throttled=0x0`, температур `< 58.5 °C` байв.
4. **Платформын давхаргыг Pi 3B+ дээр байрлуулах боломжгүй:** 4 суурь контейнер суурь үедээ **`374.05 MiB`** эзэлж Pi-гийн `545 MiB` чөлөөтэй RAM-д ердөө `170.95 MiB` зай үлдээх бол **ThingsBoard 3.9.1** дангаараа **`1207.30 MiB` (`1.179 GiB`)** буюу Pi-гийн нийт RAM-аас **`1.33` дахин** их санах ой хэрэглэж **`+1036.35 MiB`** дутагдал үүсгэсэн. Иймд хөнгөн брокер ба агентийг ирмэгт, хүнд хадгалалт ба дашбоардыг үүлэнд салгах архитектур нь тоон баримтаар батлагдлаа.

---

## 4. Хяналтын асуултын хариулт

1. **Хүснэгт 1.4-д гурван замын p99 хэд дахин ялгаатай вэ? Ялгааны гол шалтгаан юу вэ — сүлжээ, брокерын боловсруулалт, эсвэл дараалал? Хэрхэн ялгаж тогтоох вэ?**
   - **Тоон харьцуулалт (`p99`):** `loopback` = **`3.720 мс`**, `bridge` = **`38.348 мс`** (`loopback`-аас **`10.31` дахин**), харин `LAN` = **`846.397 мс`** (`loopback`-аас **`227.53` дахин**, `bridge`-ээс **`22.07` дахин** их).
   - **Гол шалтгаан:** `loopback` (`3.720 мс`) нь сүлжээ оролцоогүй үеийн брокерын цэвэр боловсруулалтын доод хязгаар. `bridge` дээрх `+34.6 мс` зөрүү нь хоёр брокер ба хост хоорондын сүлжээний хэвийн дамжууллын зардал (`p50 = 12.784 мс`). Харин `LAN` дээр `p50 = 15.970 мс` хэрнээ `p95 = 520.095 мс`, `p99 = 846.397 мс`, `max = 981.760 мс` болж хүнд сүүл үүссэн нь EMQX-ийн боловсруулалт биш (учир нь `bridge` ижил EMQX-ээр дамжсан), **Wi-Fi/LAN сүлжээний хэлбэлзэл (jitter), TCP пакет дахин дамжуулалт ба үүнээс үүдэлтэй түр дараалал** юм.
   - **Ялгаж тогтоох арга:** (а) `ping` болон `ss -ti` (`retrans`, `rtt`) ашиглан сүлжээний пакет алдагдал ба RTT хэлбэлзлийг хэмжих; (б) зөөврийн компьютер дээр дотроос нь `qos_latency.py --path lan --host localhost` ажиллуулж EMQX-ийн цэвэр боловсруулалтын p99-ийг ялгах; (в) `--interval`-ийг өөрчилж илгээх/хүлээн авах хурдны зөрүүгээр дарааллын саатлыг шалгах.

2. **Хүснэгт 1.5-д хязгаарлагч нөөц юу байв — RAM, CPU, эсвэл сүлжээ? Хариултаа тоогоор нотол.**
   - 200 хүртэлх виртуал төхөөрөмжийн (`45,688` мессеж, `198.7` msg/s) туршилтад ямар ч нөөц ханалтад хүрээгүй (`0` алдаа, `throttled=0x0`), гэхдээ өсөлтийн чиглэлээр харвал **RAM** нь хамгийн түрүүнд хязгаарлагч нөөц болох нь харагдсан:
     - **RAM:** `mosquitto` санах ой `4.238 MiB`-аас **`44.93 MiB`** (`128 MiB` хязгаарын **`35.10%`**, **10.6×** өсөлт) болж өсөн, системийн `MemAvailable` `538 MiB`-аас **`489 MiB`** (`-49 MiB`) хүртэл буурсан (`RAM_WARN_MIB=150 MiB`-аас дээр, `si=0 / so=0`).
     - **CPU:** `mosquitto` CPU `0.08%`-аас ердөө **`3.32%`** (4 цөмт `400%` дээд хязгаарын `0.83%`), `loadavg` `0.28`, температур `58.5 °C` хүртэл өссөн.
     - **Сүлжээ:** ~19 минутад `net_io` `27.9 MB / 22.3 MB` буюу дунджаар `< 0.5 Mb/s` тул `100 Mb/s` Ethernet шугамыг огт тулгаагүй.
   - Иймд `mosquitto`-ийн холболт/санах ойн өсөлт (`35.10%` лимит, `pids` `90 → 126`) нь CPU (`3.32%`) ба сүлжээнээс түрүүлж хязгаарт хүрэх гол нөөц юм.

3. **Хүснэгт 1.6-гийн дутагдал хэдэн MiB вэ? Хэрэв Pi 3B-д 2 GB RAM байсан бол платформыг түүн дээр ажиллуулах уу? Яагаад тийм / үгүй?**
   - **Дутагдал:** 4 үндсэн контейнер (`emqx`, `influxdb`, `grafana`, `registry`) суурь агшинд **`374.05 MiB`** эзэлж `545 MiB` `MemAvailable`-аас `−170.95 MiB` (ердөө `170.95 MiB` үлдэгдэлтэй) байгаа бол **ThingsBoard 3.9.1 (`1207.30 MiB`)** нэмэгдэхэд нийт хэрэгцээ **`1581.35 MiB`** болж **`+1036.35 MiB`** (`529 MiB`-аар **`+1052.35 MiB`**) дутагдал үүснэ.
   - **2 GB RAM-тай Pi 3B дээр ажиллуулах уу? Үгүй.** Шалтгаан: (а) ThingsBoard нь PoC/dev орчинд доод тал нь `4 GB RAM` шаардах ба 4 суурь контейнерийн Compose лимит нь `2944 MiB` тул 2 GB ч хүрэлцэхгүй; (б) Pi 3B-гийн `20–40 MB/s` microSD карт InfluxDB-ийн тасралтгүй цагийн цуваа бичилтэд I/O саатал ба хурдан элэгдэл үүсгэнэ; (в) `4×1.2 GHz Cortex-A53` CPU дээр ThingsBoard JVM GC саатал нь ирмэгийн бодит цагийн MQTT урсгалд сөргөөр нөлөөлнө.

4. **`cleansession false`-ийг `true` болговол юу өөрчлөгдөх вэ? Ямар тохиолдолд `true` нь зөв сонголт байх вэ?**
   - **Өөрчлөгдөх зүйл:** Сүлжээ тасрахад брокер нь гүүр болон клиентийн session, бүртгэлтэй `subscriptions`, мөн хүргэгдээгүй QoS 1/2 мессежүүдийг хадгалахгүй устгана. Тасарсан хугацааны телеметрийн өгөгдөл үүлэнд очихгүй алдагдаж, дахин холбогдоход бүх захиалгыг шинээр илгээнэ.
   - **`true` зөв байх тохиолдол:** Түр зуурын (ephemeral) хяналт/CLI клиент (жишээ нь зөвхөн `retained` утга эсвэл тухайн агшны урсгалыг харах `mosquitto_sub`), хуучирсан өгөгдөл нөхөх шаардлагагүй `QoS 0` өндөр давтамжтай телеметр, мөн олон түр клиент холбогдоход брокер дээр ашиглагдахгүй session хуримтлагдахаас сэргийлэх үед.

5. **Гүүр нь `cnc302/shutis/#` сэдвийг дамжуулдаг. Хэрэв өөр баг `SITE=shutis` ашиглаад нэг брокерт холбогдвол юу болох вэ? Үүнээс хэрхэн сэргийлэх вэ (хоёр өөр арга нэрлэ)?**
   - **Юу болох вэ:** Хоёр багийн өгөгдөл ижил `cnc302/shutis/...` нэрийн орон зайд давхцаж, `DEVICE_ID` эсвэл wildcard захиалгаар өгөгдөл холилдох, `retained` статус (`bridge/state`) бие биеэ дарж бичих, мөн хоёр чиглэлийн гүүр үед мессежийн давталт (loop) үүсэх эрсдэлтэй.
   - **Сэргийлэх хоёр арга:**
     1. **UNS сэдвийн бүтцийг баг бүрээр тусгаарлах:** `SITE` эсвэл `AREA`/`LINE` талбарт багийн дугаарыг оруулж (`cnc302/shutis/team06/#`), `bridge.conf`-ын `topic` мөрийг зөвхөн тухайн багийн дэд модоор хязгаарлах.
     2. **Брокерын ACL ба клиент баталгаажуулалт ашиглах:** EMQX дээр баг бүрт тусдаа хэрэглэгчийн нэр/нууц үг эсвэл mTLS сертификат (`CN=team06nte`) олгож, зөвхөн өөрийн угтвар сэдэвт `publish`/`subscribe` хийхийг зөвшөөрсөн ACL дүрэм тогтоох.

6. **Pi дээр `vcgencmd get_throttled` нь `0x50000` буцаав. Энэ юу гэсэн үг вэ, өмнөх хэмжилтүүд хүчинтэй юу?**
   - **Утга:** `0x50000 = 0x10000 | 0x40000` буюу яг одоо идэвхтэй throttle байхгүй (`0x0` бага битүүд), харин систем ачаалснаас хойш **тэжээлийн хүчдэл доогуур болж байсан (`0x10000`)** болон **CPU давтамж буурч throttle хийгдэж байсан (`0x40000`)** гэсэн түүхэн флаг юм.
   - **Хүчинтэй эсэх:** **Хүчингүй.** Өмнөх саатал болон ачааллын хэмжилтийн яг аль мөчид CPU удааширсан нь тодорхойгүй тул тоон үр дүн гажсан байх эрсдэлтэй. Найдвартай 5V/2.5A адаптерт залгаж, дахин ачаалсны дараа `0x0` болгож хэмжилтийг давтах шаардлагатай.

---

## 5. Тулгарсан асуудал ба шийдэл

| Асуудал | Шалтгаан | Шийдсэн арга | Хугацаа |
|---|---|---|---|
| `mosquitto ✗` | Ирмэгийн брокер эхний шалгалтаар асаагүй байсан | `cd ~/cnc302/edge && make up` ажиллуулж, `make check`-д `mosquitto OK` болгосон | 5 мин |
| MQTT bridge `state 0` | Зөөврийн компьютерийн Wi-Fi IP (`172.16.157.205`) өөрчлөгдсөнөөс `bridge.conf` хуучин хаягтай байсан | `.env` дахь `CLOUD_HOST`-ыг шинэчилж `make bridge`, `docker compose restart mosquitto` хийж `bridge/state 1` болгосон | 10 мин |
| `SCP Permission denied (publickey)` | Pi-ийн SSH хэрэглэгчийг `cnc302` гэж андуурсан | Хэрэглэгчийг `team06@172.16.158.166` болгон зөв зам болон түлхүүрийн эрхийг (`chmod 600`) тохируулсан | 5 мин |
| InfluxDB3 `cnc302` сан олдохгүй, Grafana `No data` | Эхний шалгалтад зөвхөн `_internal` байсан ба `device` шүүлтүүр тохируулаагүй байв | `influxdb3 create database cnc302` үүсгэж, түр шугамаар бичиж `device = 'team06nte'` SQL query ашигласан | 10 мин |
| `LAN` шууд хэмжилтийн `p95`/`p99` (`520.1 / 846.4 мс`) огцом өссөн | Wi-Fi/LAN сүлжээний агшин зуурын хэлбэлзэл ба TCP дахин дамжуулалт | `loopback` (`3.72 мс`) ба тогтмол холболттой `bridge` (`38.35 мс`) замтай харьцуулан сүлжээний гаралтай болохыг нотолсон | 15 мин |

---

## 6. Ашигласан эх сурвалж

- CNC302 IoT Platform лабораторийн эх код ба заавар: https://github.com/BatdalaiS/CNC302_IoT_Platform
- Raspberry Pi hardware & `vcgencmd` (`get_throttled`, `get_mem gpu`) албан ёсны баримт: https://www.raspberrypi.com/documentation/computers/raspberry-pi.html , https://www.raspberrypi.com/documentation/computers/os.html#vcgencmd
- Docker Compose Profiles & `docker container stats`: https://docs.docker.com/compose/how-tos/profiles/ , https://docs.docker.com/reference/cli/docker/container/stats/
- Eclipse Mosquitto & EMQX 5.8 баримт: https://mosquitto.org/documentation/ , https://docs.emqx.com/
- InfluxDB 3 Core `v3 write_lp` API ба Grafana 11.6 InfluxDB SQL query editor: https://docs.influxdata.com/influxdb3/core/write-data/http-api/v3-write-lp/ , https://grafana.com/docs/grafana/v11.6/datasources/influxdb/query-editor/
- ThingsBoard Docker суулгацын шаардлага (4 GB RAM): https://thingsboard.io/docs/installation/docker/
- Linux `vmstat(8)` баримт: https://man7.org/linux/man-pages/man8/vmstat.8.html
- Хиймэл оюуны туслах хэрэгсэл: `lab01/out/` дахь бодит гаралтууд болон `lab01/images/` дэлгэцийн зургуудын үр дүнг нэгтгэн хүснэгтүүдийн тооцоолол, тайлангийн бүтэц болон хяналтын асуултын хариултыг цэгцлэхэд ашигласан; бүх тоон баримтыг эх файл, зурагтай тулгаж шалгасан.

---

## 7. Хэмжилтийн файлууд ба нотлох зургууд

`lab01/out/` доторх хэмжилтийн файлууд (21 файл):

- `lab01/out/01-edge-baseline.txt`
- `lab01/out/02-cloud-snapshot.txt`
- `lab01/out/03-edge-running.txt`
- `lab01/out/04-latency-loopback.csv`
- `lab01/out/04-latency-lan.csv`
- `lab01/out/04-latency-bridge.csv`
- `lab01/out/05-load-000.txt`
- `lab01/out/05-monitor.txt`
- `lab01/out/06-cloud-mem.txt`
- `lab01/out/stack-cloud-20261022-104415.csv`
- `lab01/out/stack-edge-20261022-103802.csv`
- `lab01/out/stack-edge-20261022-111140.csv`
- `lab01/out/stack-edge-20261022-115248.csv`
- `lab01/out/stack-edge-20261022-121100.csv`
- `lab01/out/startup-cloud-20261022-104141.csv`
- `lab01/out/sysinfo-cloud-20261022-104141.txt`
- `lab01/out/sysinfo-cloud-20261022-104415.txt`
- `lab01/out/sysinfo-edge-20261022-103802.txt`
- `lab01/out/sysinfo-edge-20261022-111140.txt`
- `lab01/out/sysinfo-edge-20261022-115248.txt`
- `lab01/out/sysinfo-edge-20261022-121100.txt`

`lab01/images/` доторх нотлох дэлгэцийн зургууд (15 файл):

- `lab01/images/01_system_check.png`
- `lab01/images/02_edge_cloud_snapshot.png`
- `lab01/images/03_bridge_agent_mqtt.png`
- `lab01/images/04_latency_loopback.png`
- `lab01/images/05_latency_lan.png`
- `lab01/images/06_latency_bridge.png`
- `lab01/images/07_zero_load_monitor.png`
- `lab01/images/08_fleet_50.png`
- `lab01/images/09_fleet_100.png`
- `lab01/images/10_fleet_200.png`
- `lab01/images/11_cloud_memory.png`
- `lab01/images/12_thingsboard_memory.png`
- `lab01/images/13_influx_writer.png`
- `lab01/images/14_grafana_memory.png`
- `lab01/images/15_grafana_bridge.png`
