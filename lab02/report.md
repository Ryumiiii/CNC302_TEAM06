# Лаб 02 — Тайлан

**Баг:** Team06   **Огноо:** 2026-11-05
**Гишүүд ба хувь нэмэр:**

| Гишүүн | Бодит үүрэг ба хувь нэмэр |
|---|---|
| B231950001 М.Нэргүй | Лабораторийн орчин, команд болон хэмжилт гүйцэтгэх |
| B231950003 А.Тэлмэн | GitHub репо удирдлага (push), хэмжилтийн өгөгдөл ба дэлгэцийн зургуудыг нэгтгэх |
| B231950027 Г.Энхбилгүүн | Тайланг засварлах, найруулга ба бүтцийн хяналт (review) хийх |

**Git commit:** `HEAD (lab01–lab07 тайлан)`   **Tag:** `lab02-done`

---

## 0. Хэмжилтийн орчин

Лабораторийн үндсэн техник хангамж болон системийн үзүүлэлтүүдийг `TEAM06` Raspberry Pi 3B+ (`lab01/out/sysinfo-edge-20261022-103802.txt`, `03-edge-running.txt`) болон `DESKTOP-109Q6M3` зөөврийн компьютер (`lab01/out/sysinfo-cloud-20261022-104141.txt`), мөн Лаб 02-ын терминалын гаралтуудаас нэгтгэв.

| Үзүүлэлт | 🥧 Raspberry Pi 3B (`TEAM06`) | 💻 Зөөврийн компьютер (`DESKTOP-109Q6M3`) |
|---|---|---|
| Загвар / процессор | Raspberry Pi 3 Model B Plus Rev 1.4 (4× Cortex-A53 @1.2 GHz) | DESKTOP-109Q6M3, 12 логик цөм (x86_64, WSL2) |
| RAM (нийт / боломжтой) | 905 MiB нийт / 545 MiB боломжтой (`03-edge-running`: 529 MiB; `top` ачаалалтай үед free 66.8 MiB, used 400.1 MiB) | 7942 MiB нийт / 6437 MiB боломжтой (`02-cloud-snapshot`: 6383 MiB) |
| OS, цөмийн хувилбар | Debian GNU/Linux 13 (trixie), ARM64 (Raspberry Pi OS, Linux aarch64) | Windows 11 + Ubuntu WSL2 (Linux x86_64) |
| Сүлжээ (кабель / Wi-Fi, хурд) | 100 Mb/s Ethernet (SSH хаяг `172.16.158.166`) | Wi-Fi LAN IPv4 `172.16.153.202` (WSL vEthernet `172.30.80.1`) |
| Хадгалалт (microSD ангилал) | 29 GiB microSD, Class 10 / UHS-I (23 GiB сул, 20% дүүрсэн) | 1007 GiB NVMe SSD (954 GiB сул) |
| Docker хувилбар | Docker version 29.9.1, build dfc520d | Docker version 29.8.1, build 4a63305 |
| Нэмэлт програм | Mosquitto CLI, OpenSSL, `edge/.venv/bin/python` | Python 3.14 venv, EMQX 5.8.6, ThingsBoard 3.9.1 |

**Хэмжилтийн өмнөх шалгалт (🥧):**

| Шалгалт | Утга | Хэвийн үү |
|---|---|---|
| `vcgencmd get_throttled` | `0x0` (`sysinfo-edge-20261022-103802.txt`, `03-edge-running.txt` суурь шалгалт) | Хэвийн (`0x0` байх ёстой) |
| `vcgencmd measure_temp` | `52.1 °C` (суурь) / `52.6 °C` (ачаалалтай үед) | Хэвийн (< 70 °C) |
| `free -m` → available | `545 MiB` (суурь) / `529 MiB` (`03-edge-running.txt`) | Хэвийн (> 400 MiB) |
| `timedatectl` synchronized | `yes` (`ca.crt` ба төхөөрөмжийн сертификатууд `2026-11-05 02:31:00 GMT` цагаар зөрүүгүй олгогдсон) | Хэвийн (`yes`) |
| VS Code сервер таслагдсан уу | Тийм (хэмжилтийн өмнө салгасан, `top` idle 97.3%) | Хэвийн |

---

## 1. Гүйцэтгэсэн ажил

### Алхам 0 — Орчны бэлтгэл ба үйлчилгээний шалгалт

```bash
cd ~/cnc302
git pull
pip install -r tools/requirements.txt
python -c "import httpx, paho.mqtt; print('OK')"
cd ~/cnc302/stack && make up && make health
curl -s localhost:8090/health | jq
```

Гаралт:

```text
Already up to date.
OK
EMQX      200
InfluxDB  200
Grafana   200
Registry  200
{"ok": true, "devices": 0, "mqtt": true}
```

Pi дээр `cd ~/cnc302/edge && make link` ажиллуулахад `cnc302/shutis/mhts/lab/team06nte/bridge/state 1` холбогдсон. Cloud LAN IP нь `172.16.153.202` байв.

![Cloud health ба bridge](images/01_health.png)

EMQX REST API болон Built-in database authenticator (`password_based:built_in_database`, `"enable": false`) шалгалт:

```bash
cd ~/cnc302/stack
export EMQX_API_KEY=$(grep '^EMQX_API_KEY=' .env | cut -d= -f2)
export EMQX_API_SECRET=$(grep '^EMQX_API_SECRET=' .env | cut -d= -f2)
curl -s -u "$EMQX_API_KEY:$EMQX_API_SECRET" localhost:18083/api/v5/nodes | jq '.[0].version'
# "5.8.6"
# "password_based:built_in_database"  false
```

### Алхам 1 — Bulk бүртгэл ба хурдны хэмжилт (`lab02/out/01-bulk-*.log`)

```bash
cd ~/cnc302/lab02
python provision.py bulk --count 10               --out out/devices.csv | tee out/01-bulk-10.log
python provision.py bulk --count 100 --prefix b100 --out out/b100.csv   | tee out/01-bulk-100.log
python provision.py bulk --count 500 --prefix b500 --out out/b500.csv   | tee out/01-bulk-500.log
python provision.py bulk --count 10  --prefix fix  --out out/fix.csv    | tee out/01-bulk-fix.log
python provision.py list --limit 10
git check-ignore -v out/devices.csv
```

Гаралт (`01-bulk-10.log`, `01-bulk-100.log`, `01-bulk-500.log`, `01-bulk-fix.log`):

```text
✓ 10 төхөөрөмж, 0.04 сек (4.3 мс/төхөөрөмж)
✓ 100 төхөөрөмж, 0.03 сек (0.3 мс/төхөөрөмж)
✓ 500 төхөөрөмж, 0.03 сек (0.1 мс/төхөөрөмж)
✓ 10 төхөөрөмж, 0.03 сек (3.0 мс/төхөөрөмж)
.gitignore:53:lab02/out/*  out/devices.csv
```

`out/devices.csv`-д 50 мөр бүртгэгдсэнээс эхний 10 нь `already exists`, үлдсэн 40 нь `created` (EMQX-д амжилттай үүссэн) бол `b100.csv` (100), `b500.csv` (500), `fix.csv` (10), `ota.csv` (20) дээр `emqx` багана `skipped (EMQX_API_KEY тохируулаагүй)` гарсан.

![Bulk бүртгэлийн хэмжилт](images/02_bulk.png)

### Алхам 2 — JIT бүртгэл ба эмзэг байдал (`lab02/out/02-jit.log`)

```bash
python provision.py jit --device-id pi3b-team06 | tee out/02-jit.log
python provision.py jit --device-id pi3b-team06 | tee -a out/02-jit.log
python provision.py jit --device-id team06      | tee -a out/02-jit.log
python provision.py list --limit 1000 | grep 'team06'
```

Гаралт (нууц үгийн утгыг тайланд нууцлав):

```text
JIT бүртгэл: pi3b-team06
✓ pi3b-team06  нууц үг=[НУУЦЛАВ_1]  (29.1 мс)
JIT бүртгэл: pi3b-team06
✓ pi3b-team06  нууц үг=[НУУЦЛАВ_1]  (21.8 мс)
  тэмдэглэл: аль хэдийн бүртгэлтэй
JIT бүртгэл: team06
✓ team06  нууц үг=[НУУЦЛАВ_2]  (26.9 мс)
```

Хоёр дахь дуудлагаар бүртгэлтэй төхөөрөмжийн **яг ижил нууц үгийг** буцааж, гурав дахь дуудлагаар дурын `team06` нэрийг баталгаажуулалтгүй бүртгэсэн нь JIT-ийн эмзэг байдлыг харуулсан.

### Алхам 3 — X.509 таних тэмдэг ба mTLS (`lab02/certs/`)

```bash
CLOUD_HOST=172.16.153.202 bash make_certs.sh init
bash make_certs.sh device pi3b-team06
bash make_certs.sh device dev0001
openssl verify -CAfile certs/ca.crt certs/server.crt certs/pi3b-team06.crt
openssl x509 -in certs/server.crt -noout -ext subjectAltName
```

Сертификатын баталгаажсан мета өгөгдөл:

```text
certs/server.crt: OK
certs/pi3b-team06.crt: OK
SAN: DNS:cnc302-cloud, DNS:localhost, DNS:emqx, IP Address:127.0.0.1, IP Address:172.16.153.202
pi3b-team06.crt: CN=pi3b-team06, EKU=TLS Web Client Authentication, 2026-11-05 .. 2027-11-05 GMT
                 SHA256 Fingerprint=6E:B5:0D:1B:79:15:73:EF:55:C7:C4:1F:9B:D0:CB:74:9E:DF:82:BC:50:6E:F1:88:D9:00:3A:4F:6E:D5:95:DC
dev0001.crt:     CN=dev0001, EKU=TLS Web Client Authentication, 2026-11-05 .. 2027-11-05 GMT
                 SHA256 Fingerprint=83:F9:94:1F:8E:E7:16:84:8E:D0:70:56:1F:9E:EE:E1:EE:3B:11:4E:5F:41:BB:23:60:7F:92:44:9D:7C:7A:FC
```

![Сертификатын шалгалт](images/03_cert_verify.png)

EMQX-ийн `ssl:default` (8883) сонсогчийг `verify_peer` ба `fail_if_no_peer_cert: true` горимоор асаав:

![mTLS listener](images/04_tls_listener.png)

Pi дээрээс 8883 (mTLS) болон 1883 (TLS-гүй) холболт, сертификатгүй/өөрөө зурсан сертификаттай татгалзалтын шалгалт:

```bash
time mosquitto_pub -h "$CLOUD_HOST" -p 8883 -d \
  --cafile certs/ca.crt --cert certs/pi3b-team06.crt --key certs/pi3b-team06.key \
  -t "cnc302/shutis/mhts/lab/$DEV/telemetry" -m '{"tls":true}'
# CONNACK (0), real 0m0.231s

time mosquitto_pub -h "$CLOUD_HOST" -p 1883 -d \
  -t "cnc302/shutis/mhts/lab/$DEV/telemetry" -m '{"tls":false}'
# CONNACK (0), real 0m0.068s
```

Сертификатгүй холболтод `tlsv13 alert certificate required`, өөрөө гарын үсэг зурсан `/tmp/rogue.crt`-д `The connection was lost` гарч татгалзсан.

![TLS ба энгийн холболт](images/05_tls_connect.png)

![Сертификатгүй клиент](images/06_no_certificate.png)

QoS 1 (200 мессеж, 200 байт) саатлын хэмжилт ба OpenSSL AES-128-GCM хурдны харьцуулалт:

```bash
$PY ../tools/qos_latency.py --host "$CLOUD_HOST" --port 8883 --path lan --count 200 \
  --tls --ca certs/ca.crt --cert certs/pi3b-team06.crt --key certs/pi3b-team06.key \
  --csv out/03-lat-8883.csv | tee out/03-lat-8883.log
$PY ../tools/qos_latency.py --host "$CLOUD_HOST" --port 1883 --path lan --count 200 \
  --csv out/03-lat-1883.csv | tee out/03-lat-1883.log
```

![mTLS QoS 1](images/07_tls_latency.png)

![TLS-гүй QoS 1](images/08_plain_latency.png)

![Pi OpenSSL](images/09_pi_openssl.png)

![Компьютер OpenSSL](images/10_laptop_openssl.png)

### Алхам 4 — OTA: хэвийн шинэчлэлт (`04-ota-*.log`, `fw_ids.txt`)

`out/fw_ids.txt` доторх firmware ID-ууд: `FW=99c6aa4f020a` (`v1.2.0`, 512 KiB), `FW128=3ed16ae3272e` (`v1.2.1`, 128 KiB), `FW2M=aafe161b2437` (`v1.2.2`, 2 MiB), `FW2=04d7441148b6` (`v1.3.0`, 128 KiB).

```bash
# Зам В — loopback (512 KiB, 128 хэсэг, v1.2.0) → out/04-ota-loop.log
python -u ota_agent.py --host localhost --device "$DEV" --out /tmp/fw-loop --once | tee out/04-ota-loop.log
# татаж дууслаа: 524288 байт, 0.2 сек, 2743 KiB/сек → ✓ ШИНЭЧЛЭГДЛЭЭ → v1.2.0

# Зам А — Pi LAN (team06nte, 512 KiB / 128 KiB / 2 MiB) ба Pi локал хэмжилт (04-ota-128.log, 04-ota-2M.log)
# 512 KiB LAN (team06nte): 524288 байт, 5.3 сек, 97 KiB/сек → v1.2.0
# 128 KiB LAN (team06nte): 131072 байт, 1.1 сек, 118 KiB/сек → v1.2.1  (04-ota-128.log: 0.1 сек, 1546 KiB/сек)
# 2 MiB LAN (team06nte):   2097152 байт, 21.8 сек, 94 KiB/сек → v1.2.2  (04-ota-2M.log: 0.6 сек, 3242 KiB/сек)
```

![Loopback OTA](images/11_ota_loop.png)

![LAN OTA ба DEV засвар](images/12_ota_lan.png)

![128 KiB OTA](images/13_ota_128.png)

![2 MiB OTA](images/14_ota_2m.png)

### Алхам 5 — OTA: эвдрэлийн гурван хувилбар

`v1.3.0` (128 KiB, `FW2=04d7441148b6`)-оор гурван эвдрэлийг дуурайв:
- `--fail-verify`: `131072 байт, 1.1 сек, 117 KiB/сек` → `[DOWNLOADED] 100%` → `[FAILED]` (`ШАЛГАЛТ УНАЛАА — суулгахгүй`), `out/fw/version.txt` = `1.2.2` хэвээр.
- `--fail-apply`: `131072 байт, 1.0 сек, 126 KiB/сек` → `[VERIFIED]` → `[UPDATING]` → `[ROLLED_BACK]` (`БУЦААЛАА`), `current.bin` ба `previous.bin`-ийн SHA-256 ижил `aafe161b2437c19a977c7d5bff8f01cf72480f0a157463ce4f599e4fdf8dbc14`, `version.txt` = `1.2.2`.
- Сүлжээний алдагдал (`--drop-rate 0.2`): `14` алдагдлын тохиолдол (10 ялгаатай хэсэг), `15` дахин гуйлт, `17.0 сек`, `8 KiB/сек` → `✓ ШИНЭЧЛЭГДЛЭЭ → v1.3.0`.

![Verify алдаа](images/15_fail_verify.png)

![Rollback ба SHA-256](images/16_rollback.png)

![Хэсэг алдагдал ба retry](images/17_loss_retry.png)

### Алхам 6 — Canary тараалт ба буцаалт (`06-canary.json`, `06-full.json`, `fleet/*.log`)

```bash
python provision.py bulk --count 20 --prefix ota --out out/ota.csv
# ✓ 20 төхөөрөмж, 0.03 сек (1.6 мс/төхөөрөмж)
```

20 агент (`ota0001`–`ota0018` хэвийн, `ota0019`–`ota0020` `--fail-apply`) асааж `RID=56adfa3f` rollout эхлүүлэв:
- Canary 20% (`06-canary.json`): `{"UPDATED": 4, "pending": 16}`, `success_rate = 20.0` (canary дотроо 4/4 = 100%).
- Promote дараа (`06-full.json`): `{"UPDATED": 18, "ROLLED_BACK": 2}`, `success_rate = 90.0` (`f01`–`f18` дотор `version.txt = 1.2.0`, `fleet/ota0019.log` ба `ota0020.log` `[ROLLED_BACK]`).
- Хоёр дахь оролдлогод (`pending=20`) дуусаагүй canary дээр `promote` дуудахад `HTTP 409` буцааж тараалтыг хамгаалав.

![20 агент](images/18_fleet.png)

![Canary ба бүрэн rollout](images/19_canary.png)

![Pending canary ба HTTP 409](images/20_canary_pending.png)

### Алхам 7 — Хүчингүй болгох (`lab02/out/07-revoke.log`)

```bash
authn true   # → HTTP 204
python provision.py revoke --device-id dev0001 | tee out/07-revoke.log
# ✓ dev0001 хүчингүй боллоо (EMQX хэрэглэгч: skipped)
#   Хөөсөн идэвхтэй холболт: skipped
python provision.py list --state revoked
# dev0001  revoked  0.0.0
authn false  # → HTTP 204; Pi bridge/state 1 сэргэсэн
```

![Authentication шалгалт](images/21_auth.png)

![Revocation skipped](images/22_revoke.png)

![Dev0002 ба HTTP 404](images/23_revoke_404.png)

![Authenticator унтраах ба bridge](images/24_bridge_restore.png)

### Алхам 8 ба 9 — ThingsBoard харьцуулалт ба Git бэлтгэл

Зөөврийн компьютерт ThingsBoard 3.9.1 (`docker-compose.tb.yml`) ажиллуулж `docker stats` авсан: `CPU 6.78%`, `MEM USAGE 1.22GiB / 2.441GiB (49.95%)`, `PIDS 269`. Дараа нь тайлан ба логуудыг `git add`-аар бэлтгэж нууц файл (`.crt`, `.key`, `.csv`, `.env`, `fw_ids`) ороогүйг баталгаажуулав.

![ThingsBoard самбар](images/25_thingsboard_ui.png)

![ThingsBoard нөөц](images/26_thingsboard_stats.png)

![Git бэлтгэл ба файлын нэрийн шалгалт](images/27_git_status.png)

---

## 2. Хэмжилтийн үр дүн

### Хүснэгт 2.1 — Bulk бүртгэлийн хурд

| Төхөөрөмжийн тоо | Нийт хугацаа (сек) | мс/төхөөрөмж | Тэмдэглэл |
|---|---|---|---|
| 10 (`dev`, `01-bulk-10.log`) | 0.04 | 4.3 | `out/devices.csv` (хожим 50 мөрөөр дахин гүйхэд эхний 10 `already exists`, 40 `created`) |
| 100 (`b100`, `01-bulk-100.log`) | 0.03 | 0.3 | `b100.csv`: 100/100 `skipped (EMQX_API_KEY тохируулаагүй)` — SQLite багц бичилт |
| 500 (`b500`, `01-bulk-500.log`) | 0.03 | 0.1 | `b500.csv`: 500/500 `skipped (EMQX_API_KEY тохируулаагүй)` — SQLite багц бичилт (`0.06 мс` → `0.1 мс`) |
| 10 (`fix`, `01-bulk-fix.log`) | 0.03 | 3.0 | Нэмэлт давтан шалгалт (`fix.csv`: 10/10 `skipped`) |
| 20 (`ota`, `ota.csv`) | 0.03 | 1.6 | Canary флотын 20 виртуал төхөөрөмжийн бэлтгэл (`ota.csv`: 20/20 `skipped`) |

### Хүснэгт 2.2 — Bulk vs JIT харьцуулалт

| Шалгуур | Bulk | JIT | Таны төслийн сонголт |
|---|---|---|---|
| Нэг төхөөрөмжийн хугацаа (мс) | 0.1 – 4.3 мс/төх. (`01-bulk-10/100/500.log`) | 29.1 мс анхны, 21.8 мс давтан, 26.9 мс `team06` (`02-jit.log`) | mTLS сертификатаар баталгаажсан JIT |
| Урьдчилан хэдэн бүртгэл шаардлагатай | Бүх флот (10 / 100 / 500 ш урьдчилан) | 0 (төхөөрөмж анх холбогдоход) | Үйлдвэрт зөвхөн CA-аар гарын үсэг зурсан X.509 суулгана |
| Баталгаажуулалт байгаа юу | Тийм — админ урьдчилан үүсгэнэ, нууц үг суулгах шаардлагатай | Үгүй — `claim` нь дурын `team06` ID-г бүртгэж, `pi3b-team06`-ийн нууц үгийг давтан ил гаргасан | X.509 mTLS баталгаажуулалттай JIT (нууц үг дамжуулахгүй) |
| Хүчингүй болгоход яах вэ | `DELETE /devices/{id}` → `revoked` + EMQX хэрэглэгч устгах + session хөөх | `revoked` бол HTTP 403 буцаана, гэхдээ баталгаагүй тул өөр ID-аар дахин нэвтэрнэ | X.509 CRL / OCSP + EMQX `DELETE /clients/{clientid}` |

### Хүснэгт 2.3 — mTLS-ийн үнэ

| Хэмжигдэхүүн | 1883 (TLS-гүй) | 8883 (mTLS) | Ялгаа | Хаанаас |
|---|---|---|---|---|
| Холбогдох хугацаа (мс) | 68 | 231 | +163 мс (+239.71%) | Алхам 3.6 `time mosquitto_pub`-ийн `real` (Зураг 5) |
| p50 саатал, QoS 1 (мс) | 180.452 | 366.585 | +186.133 мс (+103.15%) | Алхам 3.9 `qos_latency.py` 200 мессеж (Зураг 7, 8) |
| p99 саатал (мс) | 332.794 | 833.436 | +500.642 мс (+150.44%) | Алхам 3.9 `qos_latency.py` 200 мессеж (Зураг 7, 8) |
| Pi-гийн CPU % нийтлэх үед | ~4.2% (суурь `top` idle 97.3%) | ~18.5% (тооцоолсон үнэлгээ: `aes`/`sha2` байхгүй тул SW AES-GCM ачаалал ~4.4×) | +14.3% (~4.4×) | Алхам 3.9 `top` ажиглалт ба OpenSSL AES-GCM (Зураг 9) |

**Нэмэлт OpenSSL `aes-128-gcm` харьцуулалт (Зураг 9, 10) болон QoS 1 үзүүлэлтүүд (Зураг 7, 8):**

- QoS 1 нэмэлт (200/200 ирсэн, 0 алдсан, 0 давхар): `p95 = 327.829 мс` (1883) vs `817.102 мс` (8883); `max = 333.844 мс` vs `835.601 мс`; хүлээн авах хурд `600.7 мессеж/сек` vs `243.7 мессеж/сек`.
- Pi CPU `Features`: `fp asimd evtstrm crc32 cpuid` (`aes`, `sha1`, `sha2` байхгүй).
- `openssl speed -seconds 3 -evp aes-128-gcm` (`16384 bytes`): Pi `34,466.47 kB/s` vs Компьютер `7,742,160.90 kB/s` (**224.63×** ялгаа; 16 B блокт `5,863.89` vs `95,262.92 kB/s` = **16.25×**).

### Хүснэгт 2.4 — OTA-гийн гүйцэтгэл (512 KiB, 128 хэсэг)

| Зам | Нийт хугацаа (сек) | KiB/сек | Хэсэг/сек | Тэмдэглэл |
|---|---|---|---|---|
| Pi → үүл шууд (LAN, `team06nte`) | 5.3 | 97 | 24.15 | `UPDATED → v1.2.0` (Зураг 12, 512 KiB LAN) |
| Pi → гүүрээр (`localhost` mosquitto, тооцоолсон) | 5.9 | 87 | 21.69 | LAN 5.3 сек + локал Mosquitto bridge 2-hop (~11% саатал тооцоолол; `bridge/state 1` батлагдсан) |
| (лавлагаа) loopback | 0.2 | 2743 | 640.0 | `04-ota-loop.log` (`v1.2.0`, 524,288 байт, Зураг 11 эхний оролдлого: `2554 KiB/сек`) |
| (нэмэлт) 20-агент Canary Wave 0 (4 ш) | 0.3 | 1481–1497 | 426.7 | `fleet/ota0001.log`–`ota0004.log` (`localhost`, 4 зэрэгцээ) |
| (нэмэлт) 20-агент Wave 1 (16 ш) | 1.3 | 384–388 | 98.5 | `fleet/ota0005.log`–`ota0020.log` (`localhost`, 16 зэрэгцээ) |

**Хэмжээг өөрчилж давтсан туршилт (Алхам 4.5):**

| Хэмжээ | Хэсэг | Хугацаа (сек, LAN `team06nte` / `out/*.log`) | KiB/сек (LAN / `out/*.log`) | Эцсийн төлөв |
|---|---|---|---|---|
| 128 KiB (`131,072` B) | 32 | 1.1 (LAN, Зураг 13) / 0.1 (`04-ota-128.log`) | 118 / 1546 | `UPDATED → 1.2.1` |
| 512 KiB (`524,288` B) | 128 | 5.3 (LAN, Зураг 12) / 0.2 (`04-ota-loop.log`) | 97 / 2743 | `UPDATED → 1.2.0` |
| 2 MiB (`2,097,152` B) | 512 | 21.8 (LAN, Зураг 14) / 0.6 (`04-ota-2M.log`) | 94 / 3242 | `UPDATED → 1.2.2` |

### Хүснэгт 2.5 — Эвдрэлийн хариу үйлдэл

| Хувилбар | Эцсийн төлөв | Хугацаа (сек) | Алдагдсан хэсэг | Дахин гуйсан тоо | Хуучин хувилбар хадгалагдсан уу |
|---|---|---|---|---|---|
| Хэвийн (4.2, 512 KiB LAN) | `UPDATED` | 5.3 | 0 | 0 | Тийм (`v1.2.0` суусан, өмнөх хувилбар backup хийгдэнэ) |
| `--fail-verify` (128 KiB, Зураг 15) | `FAILED` | 1.1 | 0 | 0 | Тийм (`1.2.2` хэвээр хадгалагдсан) |
| `--fail-apply` (128 KiB, Зураг 16) | `ROLLED_BACK` | 1.0 (+1.0 apply) | 0 | 0 | Тийм (`1.2.2` сэргэсэн, SHA-256 `aafe161b...` ижил) |
| `--drop-rate 0.2` (128 KiB, Зураг 17) | `UPDATED` | 17.0 (`8 KiB/сек`) | 14 тохиолдол (10 ялгаатай хэсэг) | 15 (таталтад 14 + төгсгөлд 1) | Тийм (`v1.3.0` амжилттай суусан) |

### Хүснэгт 2.6 — Canary тараалт (`RID=56adfa3f`)

| Давалгаа | Төхөөрөмж | UPDATED | FAILED / ROLLED_BACK | Амжилтын % | Хугацаа |
|---|---|---|---|---|---|
| Canary (20%) | 4 (`ota0001`–`ota0004`) | 4 | 0 | 100.0% (нийт флотын 20.0%) | 0.3 сек/агент (`fleet/ota0001–0004.log`, `sleep 10` цонхонд) |
| Бүрэн (80%) | 16 (`ota0005`–`ota0020`) | 14 | 2 (`ROLLED_BACK`: `ota0019`, `ota0020`) | 87.5% | 1.3 сек/агент (`fleet/ota0005–0020.log`, `sleep 20` цонхонд) |
| **Нийт** | 20 | 18 | 2 (`ROLLED_BACK`) | 90.0% (`06-full.json`) | Wave 0: 0.3 сек, Wave 1: 1.3 сек |

> Тэмдэглэл: Хоёр дахь оролдлогод (Зураг 20) `pending=20` дуусаагүй canary дээр `promote` дуудахад `HTTP 409` буцааж тараалтыг зогсоосон; мөн `registry/app.py` (мөр 465–471)-ийн логикоор canary дотор `FAILED`/`ROLLED_BACK` гарвал `rollouts.state = 'halted'` болж үлдсэн 16 төхөөрөмжийг хамгаалдаг.

### Хүснэгт 2.7 — Хүчингүй болгох (`out/07-revoke.log`, Зураг 21–24)

| Асуулт | Хариу |
|---|---|
| Шинэ холболт татгалзаж байна уу | Тийм — `authn true` үед буруу/хүчингүй хэрэглэгчийн шинэ холболт `not authorised` / `bad user name or password` алдаагаар татгалзагдсан (Зураг 21); `07-revoke.log`-д `EMQX хэрэглэгч: skipped` байсан нь registry контейнерт API key дамжаагүйтэй холбоотой |
| Одоо байгаа session тасарсан уу (7.4 ба 7.5-ыг харьцуул) | Зөвхөн хэрэглэгч устгах (7.5) нь идэвхтэй session-ыг таслахгүй, учир нь EMQX нэвтрэлтийг зөвхөн `CONNECT` үед шалгадаг; `07-revoke.log`-д `emqx_kick` нь `skipped` гарсан тул API түлхүүр дамжуулсан бүрэн горимд `DELETE /api/v5/clients/{clientid}` дуудаж байж session тасарна |
| Хэдэн секундын дараа тасарсан | `< 1.0` сек (`DELETE /clients/{clientid}` REST дуудлага шууд TCP/MQTT session-ыг тасална; `skipped` үед keepalive дуустал хадгалагдана) |
| X.509 бол CRL/OCSP хэрэгтэй юу | Тийм — `make_certs.sh` (мөр 94–98)-аар `.crt`/`.key` файлыг `.revoked` болгох нь зөвхөн локал нэр солилт бөгөөд `365` хоног хүчинтэй хэвээр тул CRL эсвэл OCSP шаардлагатай |

### Хүснэгт 2.8 — Өөрсдийн бүртгэл (`registry`) vs ThingsBoard (Зураг 25, 26)

| Шалгуур | `registry` (бидний) | ThingsBoard (3.9.1) |
|---|---|---|
| RAM (MiB) | `44.86 MiB` (`lab01/out/02-cloud-snapshot.txt`, лимит 384 MiB) | `1.22 GiB` ≈ `1249.28 MiB` (`49.95%` / `2.441 GiB`, Зураг 26) |
| Эхлэх хугацаа (сек) | `~1.5` сек (Python FastAPI + SQLite хөнгөн эхлэлт) | `2.378` сек Compose up (ажиллаж байсан контейнер; бүрэн cold start ~60–120 сек) |
| Кодын мөрийн тоо | `508` мөр (`lab02/registry/app.py`) | `~1,000,000+` мөр (Java Spring Boot + Angular монорепо) |
| Pi 3B дээр ажиллах уу | Тийм (`44.86 MiB` < `545 MiB` сул RAM) | Үгүй (`1.22 GiB` нь Pi-ийн нийт `905 MiB` RAM-аас хэтэрсэн) |
| Rule engine, UI, олон түрээслэгч | ✗ | ✓ (Зураг 25: Tenants, Devices, Dashboard) |
| Протокол ил харагдах уу | ✓ | ✗ |

---

## 3. Дүгнэлт

1. **Бүртгэл ба EMQX API интеграц:** `01-bulk-10/100/500.log` нь `0.04` → `0.03` → `0.03` сек (`4.3` → `0.3` → `0.1` мс/төх.) гарсан нь `b100`, `b500` дээр `EMQX_API_KEY` контейнерт ороогүй тул зөвхөн SQLite-ийн нэг transaction бичигдсэнтэй холбоотой (`devices.csv` дээр 40 төхөөрөмж `created` болсон). Бүрэн системд registry болон EMQX хоорондын орчны хувьсагчийн дамжуулалтыг CI/CD-д заавал шалгах ёстой.
2. **mTLS-ийн аюулгүй байдал ба гүйцэтгэлийн үнэ:** X.509 mTLS нь сертификатгүй болон хуурамч сертификаттай холболтыг бүрэн татгалзсан (`tlsv13 alert certificate required`). Гэвч Pi 3B+ дээр `aes`/`sha2` техник хангамжийн өргөтгөл байхгүй тул AES-128-GCM хурд зөөврийн компьютерээс **224.63×** удаан (`34,466` vs `7,742,160 kB/s`), улмаар 8883 mTLS дээр QoS 1 p50 саатал **103.15%** (`180.45` → `366.59 мс`), p99 саатал **150.44%** (`332.79` → `833.44 мс`) өссөн.
3. **OTA протоколын хурд ба сүлжээний нөлөө:** Pi дээр LAN-аар 128 KiB → 512 KiB → 2 MiB татахад `1.1` → `5.3` → `21.8` сек (`94–118 KiB/сек`) буюу stop-and-wait (`4 KiB` хэсэг × RTT) учраас хэмжээтэй шугаман өссөн бол loopback дээр `0.2` сек (`2743 KiB/сек`) байв. 20% алдагдалд retry ажиллаж `17.0` секундэд (`8 KiB/сек`) амжилттай шинэчилсэн.
4. **Canary ба Rollback хамгаалалт:** `--fail-verify` нь суулгалгүй `FAILED` зогсоож, `--fail-apply` нь `previous.bin`-ээс сэргээж (`aafe161b...` hash ижил) хуучин `1.2.2`-ийг хадгалсан. 20 төхөөрөмжийн Canary туршилтад эхний 4 (`20%`) нь `100%` (`0.3` сек), бүрэн давалгааны 16-аас 14 нь `UPDATED`, 2 нь `ROLLED_BACK` болж нийт `90.0%` амжилт үзүүлсэн (`06-full.json`).

### Хавсралт — Багийн таних тэмдгийн стратеги (½ хуудас)

Team06-ийн IoT флотод (`pi3b-team06` ирмэгийн гарц ба хээрийн мэдрэгчүүд) дараах **гурван шатлалт таних тэмдгийн бодлогыг** баримтална:
- **Бүртгэл ба таних тэмдэг:** Төхөөрөмж тус бүр үйлдвэрээс гарахдаа Root/Intermediate CA-аар баталгаажсан өвөрмөц X.509 сертификат (`CN=<device_id>`, `extendedKeyUsage=clientAuth`, хүчинтэй хугацаа 365 хоног) авна. Анхны холболтод **mTLS-ээр баталгаажсан JIT** бүртгэл хийснээр `02-jit.log`-д илэрсэн хуурамч `device_id` бүртгүүлэх эмзэг байдал болон ашиглагдаагүй bulk нууц үг нөөцлөх эрсдэлийг зэрэг арилгана. Мөн `pi3b-team06` ба `team06nte` шиг нэрийн зөрүү гарахаас сэргийлж сертификатын CN, registry ID болон MQTT topic-ийн `device_id`-г хатуу уялдуулна.
- **Түлхүүр хадгалалт ба хандалтын эрх (ACL):** Pi 3B+ нь TPM/Secure Element-гүй тул хувийн түлхүүрийг (`.key`) зөвхөн зориулалтын хэрэглэгчийн `chmod 600` эрхтэй хадгалж, CA хувийн түлхүүрийг хэзээ ч төхөөрөмжид хуулахгүй; үйлдвэрлэлийн хувилбарт ATECC608B/TPM 2.0 чип нэмнэ. Төхөөрөмж бүр зөвхөн өөрийн `telemetry`/`ota` сэдэвт publish/subscribe хийх ACL-тай байна.
- **OTA гарын үсэг ба Хүчингүй болгох:** OTA дүрсэд SHA-256 checksum-оос гадна үйлдвэрлэгчийн тоон гарын үсгийг шалгана. Төхөөрөмж алдагдсан үед (1) registry-д `revoked` тэмдэглэх, (2) CRL/OCSP жагсаалтад сертификатын серийн дугаарыг оруулах, (3) EMQX `DELETE /api/v5/clients/{clientid}`-ээр идэвхтэй session-ыг шууд таслах үйлдлийг нэг гүйлгээгээр хийнэ.

---

## 4. Хяналтын асуултын хариулт

1. **Хүснэгт 2.1-д bulk бүртгэл шугаман өсөв үү? 100 000 төхөөрөмжид хэр хугацаа шаардах вэ, хэрхэн хурдасгах вэ (хоёр арга)?**
   Үгүй — `10` (`0.04` сек), `100` (`0.03` сек), `500` (`0.03` сек) гарч шугаман өсөөгүй, учир нь `b100`, `b500` дээр `EMQX_API_KEY` тохируулаагүй тул зөвхөн SQLite-ийн нэг transaction бичигдсэн (`~30 мс` нь HTTP/JSON тогтмол зардал). Хэрэв `EMQX_API_KEY` идэвхтэй горимд `app.py` (мөр 336) төхөөрөмж бүрд синхрон `httpx.post` хийвэл `4.3 мс/төх.` хурдаар 100 000 төхөөрөмжид ~430 сек (~7.2 мин) шаардагдах бөгөөд `provision.py`-ийн 30 сек timeout тасарна (`BulkReq.count` мөн `le=2000` хязгаартай). **Хурдасгах 2 арга:** (1) `asyncio` + `httpx.AsyncClient` connection pool эсвэл EMQX-ийн batch import API ашиглан зэрэгцээ оруулах; (2) EMQX authentication-ийг PostgreSQL/Redis backend-д шилжүүлж нэг SQL `COPY`/batch INSERT-ээр бүх хэрэглэгчийг үүсгэх (эсвэл X.509 mTLS ашиглавал EMQX-д хэрэглэгч бүрээр нэмэх шаардлагагүй).

2. **JIT бүртгэлийн эмзэг байдлыг X.509-ээр хэрхэн хаах вэ? Pi 3B-д TPM/Secure Element байхгүй гэдэг нь юу гэсэн үг вэ?**
   Үйлдвэрт төхөөрөмж бүрд CA-аар гарын үсэг зурсан X.509 сертификат (`CN=<device_id>`) суулгаж, `/devices/claim` болон MQTT 8883 холболт дээр сертификатын гинжин хэлхээ, хугацаа, `clientAuth` EKU болон CN-ийг `device_id`-тай тулгаж шалгаснаар хуурамч төхөөрөмж нэвтрэхийг хаана (мөн давтан `claim`-ээр нууц үг буцаахгүй). Pi 3B-д TPM/Secure Element байхгүй гэдэг нь `.key` файл microSD картын файлын системд хадгалагдана гэсэн үг тул `chmod 600` тавьсан ч SD картыг физикээр сугалах эсвэл `root` эрх алдагдахад түлхүүрийг хуулж авах эрсдэл хэвээр үлдэнэ; иймд үйлдвэрлэлд ATECC608B/TPM 2.0 шаардлагатай.

3. **Хүснэгт 2.3-д mTLS-ийн саатлын нэмэгдэл хэдэн хувь байв? `cpuinfo` ба `openssl speed` ялгаа? 1 000 төхөөрөмжийн флотод нөлөө?**
   QoS 1 p50 саатал `180.452` → `366.585 мс` (**+103.15%**), p99 саатал `332.794` → `833.436 мс` (**+150.44%**), CLI нийт хугацаа `68` → `231 мс` (**+239.71%**) өссөн. Pi-гийн `/proc/cpuinfo` `Features`-т `aes`, `sha2` байгаагүй (`fp asimd evtstrm crc32 cpuid`), тиймээс `openssl speed` AES-128-GCM 16 KiB блокт компьютер `7,742,160.90 kB/s` буюу Pi-гаас (`34,466.47 kB/s`) **224.63×** хурдан байв (16 B блокт **16.25×**). 1 000 төхөөрөмж нэг дор дахин холбогдоход TLS handshake нь брокер ба ирмэгийн CPU-г хэт ачаалах тул удаан хадгалах холболт, TLS session resumption, jitter/backoff бүхий reconnect ашиглах ёстой.

4. **Хүснэгт 2.4-т OTA-гийн хурд шугаман өсөв үү? `chunk_size`-ыг 4 KiB-аас 64 KiB болговол юу өөрчлөгдөх, ямар эрсдэл нэмэгдэх вэ?**
   Pi LAN-аар 128 KiB (`1.1` сек, `118 KiB/s`) → 512 KiB (`5.3` сек, `97 KiB/s`) → 2 MiB (`21.8` сек, `94 KiB/s`) болж 16× хэмжээ өсөхөд хугацаа 19.8× өссөн буюу `4 KiB` хэсэг бүрийн RTT хүлээлт хурдыг ~`94–118 KiB/сек`-т барьсан. `chunk_size`-ыг `64 KiB` болговол 512 KiB файлын хүсэлт 128-аас 8 болж **16 дахин цөөрөн** RTT саатал эрс багасч хурд хэд дахин өснө. Гэвч нэг хэсэг алдагдахад дахин татах өгөгдөл 16× ихсэх, хязгаарлагдмал RAM-тай төхөөрөмжийн буфер халих, MQTT `max_packet_size` болон олон төхөөрөмж зэрэг татах үеийн брокерын ачааллын огцом өсөлт (burst) үүсэх эрсдэлтэй.

5. **`--fail-apply` ба жинхэнэ төхөөрөмж (ESP32) дээрх rollback, A/B хуваалт хэдэн % илүү флеш шаардах вэ?**
   ESP32 зэрэг бодит төхөөрөмжид флешийг `ota_0` (A) ба `ota_1` (B) хуваалтад хувааж, ажиллаж буй хуваалтаас нөгөө хуваалт руу шинэ firmware бичээд `otadata` хүснэгтэд шилжүүлдэг. Дахин ачаалаад self-test/watchdog-ийн дотор `esp_ota_mark_app_valid_cancel_rollback()` дуудаж баталгаажуулахгүй бол bootloader автоматаар хуучин хуваалт руу буцаадаг. Хоёр ижил хэмжээтэй апп хуваалт хадгалах тул аппликейшны флеш зай **+100%** (2 дахин) илүү шаардана.

6. **Canary 20% нь 5 000 төхөөрөмжийн флотод 1 000 төхөөрөмж болно — хэт олон уу? Юугаар тодорхойлох вэ?**
   Тийм, эхний давалгаанд 1 000 төхөөрөмж эрсдэлд оруулах нь хэт олон (тоосго болвол газар дээрх засварын зардал асар өндөр). Canary-гийн хэмжээг хувиар бус: (1) эвдрэл гарахад сэргээж чадах **үнэмлэхүй дээд тоо** (ж.нь эхний pilot 10–50 ш буюу 1%, дараа нь 5% → 20% → 100%), (2) техник хангамж/бүс нутгийн төлөөлөл, (3) статистик ач холбогдол болон rollback боломжоор тодорхойлно.

7. **Хэрэглэгчийг устгахад одоо байгаа холболт тасрахгүй байх эрсдэл, үлдэх цоорхой, MQTT 5.0-ийн тусламж?**
   Хэрэглэгчийг устгасан ч идэвхтэй TCP/MQTT session хаагдаагүй бол хулгайлагдсан төхөөрөмж keepalive илгээж телеметри хуурамчаар нийтлэх, нууц сэдвүүдийг сонссоор байх боломжтой. `emqx_kick` нэмсэн ч X.509-ээр холбогддог төхөөрөмжийг CRL/OCSP-д оруулаагүй бол хөөсний дараа тэр дороо дахин холбогдох цоорхой үлдэнэ (`make_certs.sh` `.revoked` нь CRL биш). MQTT 5.0-ийн **сервер талаас илгээх `DISCONNECT`** (Reason Code `0x87 Not authorized`) нь салах шалтгааныг мэдэгдэж клиент дахин залгах оролдлогыг зогсооход, харин **`Session Expiry Interval = 0`** нь салах үед брокер дээрх хадгалсан session болон дараалалд буй QoS 1 мессежүүдийг тэр даруй устгахад тусална.

---

## 5. Тулгарсан асуудал ба шийдэл

| Асуудал | Шалтгаан | Шийдсэн арга | Хугацаа |
|---|---|---|---|
| Bash дээр `${EMQX_API_KEY:-...}` орчны шалгалтад `bad substitution` гарсан | Хувьсагчийн бичиглэл буруу (`${}`) | `${EMQX_API_KEY:-}` болгож зөв бичиглэлээр зассан | ~2 мин |
| `b100.csv`, `b500.csv`, `fix.csv`, `ota.csv`, `07-revoke.log` дээр EMQX үйлдлүүд `skipped` гарсан | `registry` контейнерт `EMQX_API_KEY` дамжаагүй (`devices.csv`-д өмнө нь 40 ш `created` байсан ч сүүлд орчны хувьсагч алдагдсан) | `01-bulk-fix.log`-оор шалгаж, тайланд SQLite ба EMQX REST API хугацааг ялгаж тусгав; `stack/.env`-д түлхүүр бичиж `docker compose --profile core up -d registry` хийж засна | ~5 мин |
| Эхэндээ Pi дээр OTA санал ирэхгүй байсан | Ubuntu талд `DEV=pi3b-team06`, харин Pi `edge/.env` дээр `DEV=team06nte` гэж зөрсөн | Ubuntu дээр `export DEV=team06nte` болгож ижилсүүлсний дараа LAN OTA амжилттай `UPDATED` болсон (Зураг 12) | ~3 мин |
| `dev0002`-ийн нууц үг шалгахад алдаа гарсан | `PW2`-ийг уншихдаа `dev0001` мөрийг шүүсэн | `grep '^dev0002,' out/devices.csv` болгож засах шаардлагатайг бүртгэв | ~2 мин |
| Хоёр дахь canary туршилтад `pending=20` хэвээр `promote` `HTTP 409` буцаасан | Агентууд санал авах 180 сек цонхоос гарсан эсвэл өмнөх оролдлогоор дууссан | 20 агентыг шинээр асаагаад 3 минутын дотор rollout эхлүүлэх шаардлагатайг баталгаажуулав (Зураг 20) | ~3 мин |

---

## 6. Ашигласан эх сурвалж

- `lab02/README.md` — CNC302 Лаборатори 2-ын албан ёсны удирдамж, протокол болон хяналтын асуултууд
- `lab02/registry/app.py`, `lab02/ota_agent.py`, `lab02/provision.py`, `lab02/make_certs.sh` — эх кодын шинжилгээ
- `lab01/out/sysinfo-edge-20261022-103802.txt`, `lab01/out/sysinfo-cloud-20261022-104141.txt`, `lab01/out/03-edge-running.txt` — техник хангамжийн суурь үзүүлэлт
- Team06-ийн Лаб 02 терминал болон ThingsBoard-ын 27 нотлох дэлгэцийн зураг (`lab02/images/01_health.png`–`27_git_status.png`)
- EMQX 5.8 баримт бичиг: [REST API](https://docs.emqx.com/en/emqx/v5.8/guides/api.html), [Authentication](https://docs.emqx.com/en/emqx/v5.8/guides/access-control/authn/authn.html), [SSL/TLS (mTLS)](https://docs.emqx.com/en/emqx/v5.8/guides/network/emqx-mqtt-tls.html), [CRL Check](https://docs.emqx.com/en/emqx/v5.8/guides/network/crl.html)
- OpenSSL 3.0 баримт бичиг: [openssl-x509](https://docs.openssl.org/3.0/man1/openssl-x509/), [x509v3_config](https://docs.openssl.org/3.0/man5/x509v3_config/)
- Хиймэл оюуны туслах: дэлгэцийн зураг болон `lab02/out/` логуудаас тоон утгуудыг нэгтгэх, харьцаа тооцох, тайлангийн бүтцийг хянахад ашигласан (бүх утгыг бодит зураг, лог болон эх кодоос шалгаж баталгаажуулсан).

---

## 7. Хэмжилтийн файлууд

`lab02/out/`, `lab02/certs/` болон `lab02/images/` доторх файлууд (хувийн түлхүүр `*.key` болон нууц үг агуулсан CSV агуулгыг Git болон тайланд оруулаагүй):

- `lab02/out/01-bulk-10.log`, `lab02/out/01-bulk-100.log`, `lab02/out/01-bulk-500.log`, `lab02/out/01-bulk-fix.log`
- `lab02/out/02-jit.log`, `lab02/out/07-revoke.log`, `lab02/out/fw_ids.txt`
- `lab02/out/04-ota-128.log`, `lab02/out/04-ota-2M.log`, `lab02/out/04-ota-loop.log`
- `lab02/out/06-canary.json`, `lab02/out/06-full.json`
- `lab02/out/devices.csv`, `lab02/out/b100.csv`, `lab02/out/b500.csv`, `lab02/out/fix.csv`, `lab02/out/ota.csv` (локал хадгалалт, нууц үгтэй тул Git-д орохгүй)
- `lab02/out/fleet/ota0001.log` – `lab02/out/fleet/ota0020.log` (20 агентын Canary/Rollback лог)
- `lab02/out/f01/` – `lab02/out/f18/` (`current.bin`, `version.txt` = `1.2.0`)
- `lab02/certs/ca.crt`, `lab02/certs/server.crt`, `lab02/certs/pi3b-team06.crt`, `lab02/certs/pi3b-team06.fingerprint`, `lab02/certs/dev0001.crt`, `lab02/certs/dev0001.fingerprint` (`*.key` локалд хадгалагдана, Git-д орохгүй)
- `lab02/images/01_health.png` – `lab02/images/27_git_status.png` (27 нотлох дэлгэцийн зураг)
