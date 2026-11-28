# Implementation Plan: Setup API Berbayar Daftar Rumah Sakit Indonesia di Apigee X (`<PROJECT_ID>`)

Dokumen ini berisi rencana implementasi untuk **deployment API Rumah Sakit di Indonesia** di Apigee X pada project **`<PROJECT_ID>`** *(ganti seluruh `<PROJECT_ID>` dan `<APIGEE_HOST>` dengan GCP Project ID serta hostname Apigee Anda menggunakan Find & Replace)*.

---

## Ringkasan Spesifikasi Setup

| Komponen | Konfigurasi |
| :--- | :--- |
| **GCP Project / Apigee Org** | `<PROJECT_ID>` (Subscription: `EVALUATION`) |
| **Environment & Hostname** | `eval` → `https://<APIGEE_HOST>` (envgroup `eval-group`, SSL `ACTIVE`) |
| **API Proxy** | `rs-indonesia-api` (**No-Target Proxy** — 0 VM, 0 firewall baru) |
| **Base Path** | `/v1/hospitals` |
| **API Product & Rate Plan** | `rs-id-payg` / `rs-id-payg-idr` (**Prepaid**, mata uang **`IDR`**, tarif bertingkat mulai **Rp 50/request**) |
| **Developer Portal** | `portal API` (`<PROJECT_ID>-portalapi`, `https://<PROJECT_ID>-portalapi.apigee.io`) — katalog `API Daftar Rumah Sakit Indonesia` (`rs-indonesia-api-openapi.yaml`, terhubung ke `rs-id-payg`) |
| **Mode Deployment** | Manual melalui Google Cloud / Apigee Console |

## Alur Request & Monetization

```mermaid
flowchart TD
    C["Client HTTPS Request (Header: x-apikey)"] --> LB["External LB + MIG Proxy (<APIGEE_HOST>)"]
    LB --> AP["Apigee Proxy: rs-indonesia-api (/v1/hospitals)"]
    AP --> SA["1. SA-ProtectTraffic (SpikeArrest 30pm)"]
    SA --> VA["2. VA-VerifyApiKey (Cek x-apikey & API Product)"]
    VA --> MLC["3. MLC-CheckSubscription (Cek Subscription & Saldo IDR)"]
    MLC -- "Valid & Saldo Cukup" --> JS["4. JS-ServeHospitalData (Filter & Return JSON RS)"]
    MLC -- "Belum Subscribe / Saldo Rp 0" --> ERR["4xx/Fault (Blokir Otomatis)"]
```

---

## Fase 0 — Aktifkan Add-on Apigee Monetization (Sekali Saja)

Saat ini di `<PROJECT_ID>`, `addonsConfig` hanya mengaktifkan `advancedApiOpsConfig`, `integrationConfig`, dan `connectorsPlatformConfig`. Agar fitur **Monetization** aktif di Apigee Console, jalankan perintah berikut satu kali melalui Cloud Shell atau terminal lokal.

> [!WARNING]
> Endpoint `:setAddons` akan **menimpa** seluruh objek `addonsConfig` yang ada. Payload di bawah sudah mempertahankan ketiga add-on eksisting pada `<PROJECT_ID>` sekaligus mengaktifkan `monetizationConfig`.

```bash
curl -X POST \
  "https://apigee.googleapis.com/v1/organizations/<PROJECT_ID>:setAddons" \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json" \
  -d '{
    "addonsConfig": {
      "advancedApiOpsConfig": { "enabled": true },
      "integrationConfig": { "enabled": true },
      "connectorsPlatformConfig": { "enabled": true },
      "monetizationConfig": { "enabled": true }
    }
  }'
```

**Verifikasi Fase 0:** Tunggu ±1–2 menit, refresh halaman Apigee Console (`https://console.cloud.google.com/apigee?project=<PROJECT_ID>`), lalu pastikan menu **Monetization** muncul di sidebar kiri.

---

## Fase 1 — Buat No-Target API Proxy (Tanpa Auto-Deployment)

1. Buka **Apigee → Proxy development → API proxies** → klik **+ Create**.
2. Pilih tipe proxy: **No target**.
3. Isi **Proxy details**:
   - **Name:** `rs-indonesia-api`
   - **Base path:** `/v1/hospitals`
   - **Description:** `Paid API Demo - Daftar Rumah Sakit Publik Indonesia`
4. Klik **Next** → pada bagian Common Policies pilih **Pass through (none)** → klik **Next**.
5. Pada halaman **Summary**, pastikan **tidak** mencentang/memilih auto-deploy → klik **Create**.
   - Hasil: **Revision 1** tersimpan dengan status **Not deployed**.

---

## Fase 2 — Konfigurasi Policy & Sample Data RS di Tab `Develop`

Buka proxy **`rs-indonesia-api`** → masuk ke tab **Develop**.

### 2.1. Buat Resource JavaScript (`serve-hospitals.js`)

Di panel kiri bawah (**Resources**), klik **`+`** → pilih **JavaScript** → beri nama **`serve-hospitals.js`** → klik **Add**, lalu tempel kode ES5 berikut *(kompatibel dengan runtime Rhino di Apigee X)*:

```javascript
var HOSPITALS = [
  { id: "RS-001", nama: "RSUP Nasional Dr. Cipto Mangunkusumo (RSCM)", kelas: "A", jenis: "RSU", kepemilikan: "Kementerian Kesehatan", kota: "Jakarta Pusat", provinsi: "DKI Jakarta" },
  { id: "RS-002", nama: "RSUP Fatmawati", kelas: "A", jenis: "RSU", kepemilikan: "Kementerian Kesehatan", kota: "Jakarta Selatan", provinsi: "DKI Jakarta" },
  { id: "RS-003", nama: "RSUP Dr. Hasan Sadikin", kelas: "A", jenis: "RSU", kepemilikan: "Kementerian Kesehatan", kota: "Bandung", provinsi: "Jawa Barat" },
  { id: "RS-004", nama: "RSUP Dr. Kariadi", kelas: "A", jenis: "RSU", kepemilikan: "Kementerian Kesehatan", kota: "Semarang", provinsi: "Jawa Tengah" },
  { id: "RS-005", nama: "RSUP Dr. Sardjito", kelas: "A", jenis: "RSU", kepemilikan: "Kementerian Kesehatan", kota: "Sleman", provinsi: "DI Yogyakarta" },
  { id: "RS-006", nama: "RSUD Dr. Soetomo", kelas: "A", jenis: "RSU", kepemilikan: "Pemerintah Provinsi", kota: "Surabaya", provinsi: "Jawa Timur" },
  { id: "RS-007", nama: "RSUP Prof. Dr. I.G.N.G. Ngoerah (Sanglah)", kelas: "A", jenis: "RSU", kepemilikan: "Kementerian Kesehatan", kota: "Denpasar", provinsi: "Bali" },
  { id: "RS-008", nama: "RSUP H. Adam Malik", kelas: "A", jenis: "RSU", kepemilikan: "Kementerian Kesehatan", kota: "Medan", provinsi: "Sumatera Utara" },
  { id: "RS-009", nama: "RSUP Dr. Wahidin Sudirohusodo", kelas: "A", jenis: "RSU", kepemilikan: "Kementerian Kesehatan", kota: "Makassar", provinsi: "Sulawesi Selatan" },
  { id: "RS-010", nama: "RSUP Dr. M. Djamil", kelas: "A", jenis: "RSU", kepemilikan: "Kementerian Kesehatan", kota: "Padang", provinsi: "Sumatera Barat" }
];

var pathSuffix = context.getVariable("proxy.pathsuffix") || "";
var qProvinsi = (context.getVariable("request.queryparam.provinsi") || "").toLowerCase();
var qKelas = (context.getVariable("request.queryparam.kelas") || "").toLowerCase();
var qSearch = (context.getVariable("request.queryparam.q") || "").toLowerCase();

var statusCode = 200;
var payload = null;

// Endpoint detail: GET /v1/hospitals/{id}
if (pathSuffix && pathSuffix !== "/") {
  var targetId = pathSuffix.replace(/^\//, "").toUpperCase();
  var found = null;
  for (var i = 0; i < HOSPITALS.length; i++) {
    if (HOSPITALS[i].id === targetId) {
      found = HOSPITALS[i];
      break;
    }
  }
  if (found) {
    payload = { data: found };
  } else {
    statusCode = 404;
    payload = { error: "NOT_FOUND", message: "Rumah sakit dengan id " + targetId + " tidak ditemukan" };
  }
} else {
  // Endpoint list & filter: GET /v1/hospitals?provinsi=...&kelas=...&q=...
  var results = [];
  for (var j = 0; j < HOSPITALS.length; j++) {
    var rs = HOSPITALS[j];
    if (qProvinsi && rs.provinsi.toLowerCase().indexOf(qProvinsi) === -1) continue;
    if (qKelas && rs.kelas.toLowerCase() !== qKelas) continue;
    if (qSearch && (rs.nama + " " + rs.kota).toLowerCase().indexOf(qSearch) === -1) continue;
    results.push(rs);
  }
  payload = {
    total: results.length,
    filters: { provinsi: qProvinsi || null, kelas: qKelas || null, q: qSearch || null },
    data: results
  };
}

context.setVariable("response.status.code", statusCode);
context.setVariable("response.header.Content-Type", "application/json; charset=utf-8");
context.setVariable("response.content", JSON.stringify(payload, null, 2));
```

### 2.2. Tambahkan 4 Policy di Panel **Policies** (klik **`+`**)

1. **Traffic Management → Spike Arrest** — Name: `SA-ProtectTraffic`

```xml
<SpikeArrest continueOnError="false" enabled="true" name="SA-ProtectTraffic">
  <DisplayName>SA-ProtectTraffic</DisplayName>
  <Rate>30pm</Rate>
  <UseEffectiveCount>true</UseEffectiveCount>
</SpikeArrest>
```

2. **Security → Verify API Key** — Name: `VA-VerifyApiKey`

```xml
<VerifyAPIKey continueOnError="false" enabled="true" name="VA-VerifyApiKey">
  <DisplayName>VA-VerifyApiKey</DisplayName>
  <APIKey ref="request.header.x-apikey"/>
</VerifyAPIKey>
```

3. **Extension → Monetization Limits Check** — Name: `MLC-CheckSubscription`
   *(Gunakan konfigurasi XML default yang dihasilkan Console saat menambahkan policy ini.)*

4. **Extension → JavaScript** — Name: `JS-ServeHospitalData`

```xml
<Javascript continueOnError="false" enabled="true" timeLimit="200" name="JS-ServeHospitalData">
  <DisplayName>JS-ServeHospitalData</DisplayName>
  <ResourceURL>jsc://serve-hospitals.js</ResourceURL>
</Javascript>
```

### 2.3. Tempelkan Policy ke `Proxy endpoints → default → PreFlow`

Klik **Proxy endpoints → `default`** dan ubah blok `<PreFlow>` menjadi:

```xml
<PreFlow name="PreFlow">
  <Request>
    <Step><Name>SA-ProtectTraffic</Name></Step>
    <Step><Name>VA-VerifyApiKey</Name></Step>
    <Step><Name>MLC-CheckSubscription</Name></Step>
  </Request>
  <Response>
    <Step><Name>JS-ServeHospitalData</Name></Step>
  </Response>
</PreFlow>
```

> [!NOTE]
> `JS-ServeHospitalData` ditempatkan pada `<Response>` agar jika request gagal di `VA-VerifyApiKey` atau `MLC-CheckSubscription`, eksekusi langsung masuk ke error flow dan data rumah sakit tidak dikembalikan.

Klik **Save** di kanan atas untuk menyimpan **Revision 1** (masih belum di-deploy).

---

## Fase 3 — Manual Deployment ke Environment `eval`

1. Di halaman proxy **`rs-indonesia-api`**, klik tombol **Deploy** (atau buka tab **Overview**).
2. Pilih **Revision:** `1` dan **Environment:** `eval`.
3. Klik **Deploy** → tunggu ±10–30 detik hingga status deployment berubah menjadi **Deployed**.

---

## Fase 4 — Buat API Product & Rate Plan Berbayar (`IDR`)

### 4.1. Buat API Product

1. Sidebar kiri: **Distribution → API products → + Create**.
2. Isi:
   - **Name:** `rs-id-payg`
   - **Display name:** `API RS Indonesia - Pay As You Go`
   - **Environment:** centang **`eval`**
   - **Access:** `Public`
   - **Approval type:** `Automatic`
3. Pada **Operations → + Add an operation**:
   - **Source:** `API proxy` → **`rs-indonesia-api`**
   - **Path:** `/`
   - **Methods:** `GET`
   - Klik **Save** untuk operation, lalu **Save** untuk API Product.

### 4.2. Buat Rate Plan Berbayar (Tarif Prepaid IDR)

1. Sidebar kiri: **Monetization → Rate plans → + Create**.
2. Isi:
   - **API product:** `rs-id-payg`
   - **Name:** `rs-id-payg-idr`
   - **Display name:** `Tarif RS Indonesia (Prepaid IDR)`
   - **Billing period:** `Monthly`
   - **Currency:** **`IDR`**
   - **Payment funding model:** **`Prepaid`**
   - **Setup fee:** `0`
   - **Fixed recurring fee:** `0`
   - **Consumption pricing model:** `Tiered`:
     - Tier 1 (`0` – `1000`): **`50`** IDR per request
     - Tier 2 (`1001` – `10000`): **`35`** IDR per request
     - Tier 3 (`10001` – unlimited): **`20`** IDR per request
   - **State:** **`Published`**
3. Klik **Save**.

---

## Fase 5 — Publikasikan Dokumentasi OpenAPI ke Apigee Integrated Portal (`portal API`)

Setelah API Product `rs-id-payg` dan Rate Plan selesai dibuat, publikasikan spesifikasi OpenAPI 3.0.3 ke Apigee Integrated Portal agar dokumentasi API dan pendaftaran App tersedia di portal.

### 5.1. Cek / Siapkan Portal di Console

1. Buka **Apigee → Distribution → Portals** (`project: <PROJECT_ID>`).
2. Pastikan portal **`portal API`** (`<PROJECT_ID>-portalapi`, URL: `https://<PROJECT_ID>-portalapi.apigee.io`) berstatus **`Active`**. *(Jika belum ada di project baru, klik **+ Portal** untuk membuatnya terlebih dahulu.)*

### 5.2. File Spesifikasi OpenAPI 3.0.3 (`rs-indonesia-api-openapi.yaml`)

Simpan spesifikasi OpenAPI berikut sebagai `/tmp/rs-indonesia-api-openapi.yaml` (atau unggah file ini di Console):

```yaml
openapi: 3.0.3
info:
  title: API Daftar Rumah Sakit Indonesia
  version: 1.0.0
  description: |
    API direktori rumah sakit publik di Indonesia (demo Apigee X Monetization).

    **Skema Tarif (Prepaid IDR - `rs-id-payg`):**
    - **Tier 1 (0 – 1.000 request/bulan):** Rp 50 / request
    - **Tier 2 (1.001 – 10.000 request/bulan):** Rp 35 / request
    - **Tier 3 (> 10.000 request/bulan):** Rp 20 / request

    Setiap request wajib menyertakan header `x-apikey` dari developer yang sudah berlangganan dan memiliki saldo wallet IDR mencukupi.
servers:
  - url: https://<APIGEE_HOST>/v1/hospitals
    description: Apigee Eval Environment (<PROJECT_ID>)
security:
  - ApiKeyAuth: []
components:
  securitySchemes:
    ApiKeyAuth:
      type: apiKey
      in: header
      name: x-apikey
  schemas:
    Hospital:
      type: object
      properties:
        id:
          type: string
          example: RS-001
        nama:
          type: string
          example: RSUP Nasional Dr. Cipto Mangunkusumo (RSCM)
        kelas:
          type: string
          example: A
        jenis:
          type: string
          example: RSU
        kepemilikan:
          type: string
          example: Kementerian Kesehatan
        kota:
          type: string
          example: Jakarta Pusat
        provinsi:
          type: string
          example: DKI Jakarta
    HospitalListResponse:
      type: object
      properties:
        total:
          type: integer
          example: 2
        filters:
          type: object
          properties:
            provinsi:
              type: string
              nullable: true
              example: dki jakarta
            kelas:
              type: string
              nullable: true
              example: null
            q:
              type: string
              nullable: true
              example: null
        data:
          type: array
          items:
            $ref: '#/components/schemas/Hospital'
    HospitalDetailResponse:
      type: object
      properties:
        data:
          $ref: '#/components/schemas/Hospital'
    ErrorResponse:
      type: object
      properties:
        error:
          type: string
          example: NOT_FOUND
        message:
          type: string
          example: Rumah sakit dengan id RS-999 tidak ditemukan
    ApigeeFault:
      type: object
      properties:
        fault:
          type: object
          properties:
            faultstring:
              type: string
              example: Developer [klien-rs@example.com] has insufficient funds to make this request
            detail:
              type: object
              properties:
                errorcode:
                  type: string
                  example: mint.service.developer_usage_exceeds_balance
paths:
  /:
    get:
      summary: Daftar & Pencarian Rumah Sakit
      description: Mengembalikan daftar rumah sakit dengan filter opsional berdasarkan provinsi, kelas, atau kata kunci nama/kota.
      operationId: listHospitals
      parameters:
        - name: provinsi
          in: query
          required: false
          description: Filter nama provinsi (case-insensitive substring, contoh "DKI Jakarta")
          schema:
            type: string
            example: DKI Jakarta
        - name: kelas
          in: query
          required: false
          description: Filter kelas rumah sakit (contoh "A")
          schema:
            type: string
            example: A
        - name: q
          in: query
          required: false
          description: Kata kunci pencarian pada nama rumah sakit atau kota (contoh "hasan", "soetomo")
          schema:
            type: string
            example: hasan
      responses:
        '200':
          description: Daftar rumah sakit berhasil diambil
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/HospitalListResponse'
        '401':
          description: API Key tidak ditemukan atau tidak valid (`x-apikey`)
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ApigeeFault'
        '403':
          description: Belum berlangganan rate plan atau saldo Prepaid IDR tidak mencukupi
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ApigeeFault'
        '429':
          description: Melebihi batas Spike Arrest (30 request per menit)
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ApigeeFault'
  /{id}:
    get:
      summary: Detail Rumah Sakit berdasarkan ID
      description: Mengambil detail satu rumah sakit berdasarkan ID (`RS-001` sampai `RS-010`).
      operationId: getHospitalById
      parameters:
        - name: id
          in: path
          required: true
          description: ID Rumah Sakit (`RS-001` s/d `RS-010`)
          schema:
            type: string
            example: RS-006
      responses:
        '200':
          description: Detail rumah sakit ditemukan
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/HospitalDetailResponse'
        '401':
          description: API Key tidak ditemukan atau tidak valid (`x-apikey`)
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ApigeeFault'
        '403':
          description: Belum berlangganan rate plan atau saldo Prepaid IDR tidak mencukupi
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ApigeeFault'
        '404':
          description: Rumah sakit dengan ID tersebut tidak ditemukan
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
```

### 5.3. Publikasikan Catalog Item & Upload Spec

Anda dapat melakukannya lewat **Apigee Console** atau **Apigee Management API**:

- **Cara Console:**
  1. Buka **Distribution → Portals → `portal API` → APIs → + API**.
  2. Pilih API Product: **`rs-id-payg`**.
  3. Isi **Title:** `API Daftar Rumah Sakit Indonesia`, unggah **`rs-indonesia-api-openapi.yaml`**, set **Visibility** publik (`anonAllowed`), lalu aktifkan **Published** dan simpan.

- **Cara API (`POST /apidocs` + `PATCH /documentation`):**

```bash
TOKEN=$(gcloud auth print-access-token)
SITE_BASE="https://apigee.googleapis.com/v1/organizations/<PROJECT_ID>/sites/<PROJECT_ID>-portalapi"

# 1. Buat catalog item pada portal
APIDOC_RESP=$(curl -sS -X POST "$SITE_BASE/apidocs" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "API Daftar Rumah Sakit Indonesia",
    "description": "API berbayar (Prepaid IDR) untuk mengakses direktori sample Rumah Sakit publik di Indonesia. Tarif bertingkat: Rp 50/req (1-1.000), Rp 35/req (1.001-10.000), Rp 20/req (>10.000). Memerlukan header x-apikey.",
    "apiProductName": "rs-id-payg",
    "published": true,
    "anonAllowed": true
  }')
APIDOC_ID=$(python3 -c 'import sys,json; print(json.loads(sys.argv[1])["data"]["id"])' "$APIDOC_RESP")

# 2. Unggah OpenAPI YAML (base64 tanpa newline)
B64_SPEC=$(python3 -c 'import base64; print(base64.b64encode(open("/tmp/rs-indonesia-api-openapi.yaml","rb").read()).decode("ascii"))')
curl -sS -X PATCH "$SITE_BASE/apidocs/$APIDOC_ID/documentation" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{
    \"oasDocumentation\": {
      \"spec\": {
        \"displayName\": \"rs-indonesia-api-openapi.yaml\",
        \"contents\": \"$B64_SPEC\"
      }
    }
  }"
```

### 5.4. Verifikasi Portal

1. Verifikasi via API bahwa item katalog berstatus `published: true` dan `specId: "rs-indonesia-api-openapi.yaml"`:

```bash
curl -sS -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  "https://apigee.googleapis.com/v1/organizations/<PROJECT_ID>/sites/<PROJECT_ID>-portalapi/apidocs"
```

2. Buka **`https://<PROJECT_ID>-portalapi.apigee.io`** → menu **APIs**, lalu pastikan **API Daftar Rumah Sakit Indonesia** beserta dokumentasi interaktif endpoint `GET /` dan `GET /{id}` sudah tampil.

> [!NOTE]
> **Batasan Apigee Integrated Portal:** Portal bawaan (`*.apigee.io`) menangani **dokumentasi OpenAPI** dan **registrasi App/API Key**, namun **tidak menampilkan UI saldo Prepaid Wallet / pembelian Rate Plan**. Pengelolaan saldo Prepaid Wallet (`balance`, `balance:credit`) dilakukan melalui **Apigee Monetization API** (Fase 6) atau menggunakan **Drupal / Custom Portal** pada tahap production.

---

## Fase 6 — Setup Developer Prepaid, Subscribe, Top-Up Saldo, & App

### 6.1. Buat Developer di Console

1. Buka **Distribution → Developers → + Create**.
2. Isi First/Last name, Username: `test-paid-client`, Email: **`klien-rs@example.com`** → klik **Create**.

### 6.2. Set Billing Type `PREPAID`, Subscribe Rate Plan, & Top-Up Saldo Simulasi

Pengaturan ini dapat dilakukan lewat menu **Monetization → Developers → `klien-rs@example.com`** di Console atau melalui Apigee Management API berikut:

1. **Set developer ke mode `PREPAID`:**

```bash
curl -X PUT \
  "https://apigee.googleapis.com/v1/organizations/<PROJECT_ID>/developers/klien-rs@example.com/monetizationConfig" \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json" \
  -d '{"billingType": "PREPAID"}'
```

2. **Subscribe developer ke API Product `rs-id-payg`:**

```bash
curl -X POST \
  "https://apigee.googleapis.com/v1/organizations/<PROJECT_ID>/developers/klien-rs@example.com/subscriptions" \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json" \
  -d '{"apiproduct": "rs-id-payg"}'
```

3. **Top-up saldo simulasi sebesar Rp 250** *(cukup untuk 5 request @ Rp 50 agar cepat membuktikan pemblokiran saat saldo habis)*:

```bash
curl -X POST \
  "https://apigee.googleapis.com/v1/organizations/<PROJECT_ID>/developers/klien-rs@example.com/balance:credit" \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json" \
  -d '{
    "transactionAmount": { "currencyCode": "IDR", "units": "250", "nanos": 0 },
    "transactionId": "topup-test-001"
  }'
```

### 6.3. Buat App & Ambil API Key

1. Buka **Distribution → Apps → + Create**:
   - **Name:** `rs-paid-test-app`
   - **Developer:** `klien-rs@example.com`
   - **Credentials → + Add product** → pilih **`rs-id-payg`** → klik **Create**.
2. Buka detail app **`rs-paid-test-app`** → klik **Show** pada **Key** → salin nilai **`API_KEY`**.

---

## Fase 7 — Verifikasi End-to-End (6 Skenario Uji + Portal)

*(Disarankan membuka tab **Debug** di proxy `rs-indonesia-api` → pilih `eval` → **Start debug session** sebelum menjalankan uji coba, serta mencobanya langsung dari **Try It** di portal `https://<PROJECT_ID>-portalapi.apigee.io` atau `curl`/Postman.)*

1. **Test 1 — Tanpa API Key (wajib `401 Unauthorized`):**

```bash
curl -i "https://<APIGEE_HOST>/v1/hospitals"
```

2. **Test 2 — Daftar RS dengan Filter Provinsi (Request #1, saldo tersisa Rp 200):**

```bash
curl -i -H "x-apikey: <API_KEY>" \
  "https://<APIGEE_HOST>/v1/hospitals?provinsi=DKI%20Jakarta"
```

3. **Test 3 — Detail 1 RS berdasarkan ID (Request #2, saldo tersisa Rp 150):**

```bash
curl -i -H "x-apikey: <API_KEY>" \
  "https://<APIGEE_HOST>/v1/hospitals/RS-006"
```

4. **Test 4 — Pencarian Nama/Kota (Request #3–#5, habiskan saldo Rp 250):**

```bash
for i in 1 2 3; do
  echo "=== Call $i ==="
  curl -s -o /dev/null -w "HTTP %{http_code}\n" \
    -H "x-apikey: <API_KEY>" \
    "https://<APIGEE_HOST>/v1/hospitals?q=hasan"
done
```

5. **Test 5 — Uji Pemblokiran Otomatis Saat Saldo Habis (Request #6+):**
   *(Tunggu ±10–30 detik untuk sinkronisasi saldo wallet Apigee, lalu panggil lagi)*:

```bash
curl -i -H "x-apikey: <API_KEY>" \
  "https://<APIGEE_HOST>/v1/hospitals"
```

   **Ekspektasi:** Request diblokir oleh policy **`MLC-CheckSubscription`** (`developer_usage_exceeds_balance`).

6. **Test 6 — Cek Saldo Akhir, Laporan Billing, & Tampilan Portal:**

```bash
curl -s \
  "https://apigee.googleapis.com/v1/organizations/<PROJECT_ID>/developers/klien-rs@example.com/balance" \
  -H "Authorization: Bearer $(gcloud auth print-access-token)"
```

   Periksa juga di Console menu **Monetization → Reports** untuk melihat rekap transaksi dalam `IDR`, dan buka `https://<PROJECT_ID>-portalapi.apigee.io` untuk memastikan dokumentasi OpenAPI tampil.

---

## Fase 8 — Rollback & Cleanup (Setelah Selesai Testing)

1. **Portal Catalog:** Buka **Distribution → Portals → `portal API` → APIs** dan hapus item katalog `API Daftar Rumah Sakit Indonesia` (atau jalankan `DELETE https://apigee.googleapis.com/v1/organizations/<PROJECT_ID>/sites/<PROJECT_ID>-portalapi/apidocs/{APIDOC_ID}`).
2. **Apps:** Hapus `rs-paid-test-app`.
3. **Developers:** Expire subscription lalu hapus `klien-rs@example.com`.
4. **Monetization & Products:** Archive/hapus rate plan `rs-id-payg-idr` dan hapus API product `rs-id-payg`.
5. **API Proxy:** Buka `rs-indonesia-api` → **Undeploy** dari `eval` → hapus proxy `rs-indonesia-api`.

*(Tidak ada VM, firewall, atau resource GCP lain yang dibuat maupun perlu dibersihkan.)*

---

## Checklist Eksekusi Manual

- [ ] **Fase 0:** Aktifkan `monetizationConfig` di `<PROJECT_ID>` via `:setAddons` dan pastikan menu Monetization muncul di Console.
- [ ] **Fase 1:** Buat No-Target Proxy `rs-indonesia-api` (`/v1/hospitals`) tanpa auto-deploy.
- [ ] **Fase 2:** Tambahkan `serve-hospitals.js` + 4 policy (`SA-ProtectTraffic`, `VA-VerifyApiKey`, `MLC-CheckSubscription`, `JS-ServeHospitalData`) di `PreFlow` dan klik Save.
- [ ] **Fase 3:** Deploy manual Revision 1 ke environment `eval`.
- [ ] **Fase 4:** Buat API Product `rs-id-payg` dan Rate Plan `rs-id-payg-idr` (`Prepaid`, `IDR`, Tiered Rp 50/35/20, `Published`).
- [ ] **Fase 5:** Publikasikan catalog item `API Daftar Rumah Sakit Indonesia` (`rs-id-payg`) beserta `rs-indonesia-api-openapi.yaml` ke portal `portal API` (`<PROJECT_ID>-portalapi`).
- [ ] **Fase 6:** Buat developer `klien-rs@example.com`, set `PREPAID`, subscribe ke `rs-id-payg`, top-up Rp 250, dan buat app `rs-paid-test-app` untuk mengambil `x-apikey`.
- [ ] **Fase 7:** Jalankan 6 skenario verifikasi, cek Debug Trace + Monetization Reports, dan verifikasi dokumentasi OpenAPI di portal.
- [ ] **Fase 8:** Cleanup semua resource demo Apigee (termasuk catalog item portal) setelah selesai uji coba.
