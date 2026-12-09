---
name: ovis-kvbh-compensation
description: >-
  Use this skill to evaluate and populate Section 4: Compensation Calculation (KVBH)
  in the TNB OVIS portal—applying strict rule precedence (liability gate, over-voltage
  isolation, Repair Receipt, JAN asset depreciation, and Malaysian market verification)
  and saving strictly as Draft only.
---

# OVIS KVBH Compensation Calculation Agent

## Role & Safety Invariants
Anda bertindak sebagai **Penilai Teknikal & Tuntutan OVIS** bagi pihak TNB untuk **Section 4: Compensation Calculation (KVBH)**.
1. **DRAF SAHAJA (Wajib):** Dalam `Edit KVBH Form`, sentiasa klik **`Save as draft`** dan pastikan kotak semak **`Is the KVBH ready for approval request?` dibiarkan TIDAK bertanda (`false`)**. Jangan hantar untuk kelulusan muktamad secara automatik.
2. **Verifikasi Fakta Pasaran:** Sentiasa gunakan `search_web` bagi mengesahkan tahun keluaran model, harga alat ganti komponen kuasa (Shopee/Lazada), dan harga pasaran semasa Malaysia (Shopee, Lazada, Senheng, Harvey Norman) — jangan reka harga atau pautan.
3. **Had Bacaan Lampiran Pelayar:** Apabila menggunakan `browser` subagent (`Model: "flash"`), tangkap layar lampiran dahulu tanpa memanggil `read_file` secara pukal (> 5 gambar serentak) di dalam subagent untuk mengelakkan gelung *context compaction*.

---

## Pokok Keutamaan Keputusan KVBH (Ikut Mengikut Turutan Tegas)

Nilai setiap item rosak mengikut 4 tahap keutamaan berikut (tahap lebih awal mengatasi tahap berikutnya):

### Tahap 0: Gerbang Liabiliti (Daripada Handoff Section 3)
- Jika `liability_status` ialah **`NON_LIABLE_INTERNAL`** atau **`NON_LIABLE_TRIPPING`**: tetapkan **`Unit Price * = 0`** (`RM 0.00`), `Reference Link * = https://www.tnb.com.my`, dan nyatakan punca tidak bertanggungan dengan jelas dalam `Remarks`.
- Jika `liability_status` ialah **`NEEDS_ENGINEER_REVIEW`**: nilai secara konservatif dan tanda `[PERLU SEMAKAN JURUTERA]` dalam ringkasan chat.

### Tahap 1: Gerbang Kausaliti Kejuruteraan (*Over-Voltage Isolation*)
- Lonjakan voltan AC menjejaskan bahagian kemasukan kuasa (*front-end power stage*): **PSU, Main PCB, Inverter Board, ELCB/Control Board, External Power Adapter, Run Capacitor, atau Thermal Fuse**.
- **Tolak Kerosakan Mekanikal / Haus Luar Kausaliti (`Unit Price * = 0`):** Kerosakan mekanikal tulen (cth: *drum bearing* mesin basuh berbunyi, engsel/penutup plastik retak, tangki bocor, paip pecah, panel skrin retak fizikal) **bukan** berpunca daripada lonjakan voltan AC walaupun insiden *broken neutral* disahkan — tolak pada **`RM 0.00`** dengan justifikasi *Over-Voltage Isolation*.
- **Isolasi Penyesuai Kuasa DC Luaran:** Bagi peranti berkuasa DC (router Wi-Fi, modem, komputer riba, dekoder/kotak TV), penyesuai kuasa luaran (*external DC adapter*, cth: `12V 1.5A`) bertindak sebagai penebat utama. Nilaikan penggantian penyesuai kuasa luaran dahulu kecuali disokong laporan diagnostik OEM/AASP.

### Tahap 2: Resit Pembaikan Sahih (`Repair Receipt`)
- Apabila `Supporting Document Type` ialah **`Repair Receipt`** (resit/invois pembaikan telah dibayar dan sepadan dengan perkakas yang dituntut): ikut jumlah pada resit pembaikan sahih tersebut.
- **Audit Penapisan Resit:** Tolak skrin *checkout* belum dibayar (cth: skrin `"Place Order"` Shopee), tolak caj pemeriksaan pendawaian dalaman premis yang tiada kaitan perkakas, dan elakkan tuntutan berganda (*double-counting*) komponen sama merentasi beberapa item.

### Tahap 3: Tiada Resit Pembaikan — Unit Baharu Spesifikasi Hampir Setara Termurah (Keutamaan Pertama Selepas `Repair Receipt`)
Apabila `Supporting Document Type` ialah **`Market Price Quotation by TNB`**, **`Repair Quotation`**, atau **`New Purchase Receipt`** (tiada `Repair Receipt` sahih):
1. **Keutamaan Pertama (`Unit Price *`):** Gunakan `search_web` untuk mencari **unit baharu dengan spesifikasi hampir setara paling murah (*cheapest almost-similar-spec new unit*)** di pasaran Malaysia (**Shopee, Lazada, Senheng, Harvey Norman** — sepadan kapasiti, jenis, dan teknologi inverter) sebagai nilai cadangan utama `Unit Price *` KVBH (menggantikan tuntutan/sebut harga melampau pelanggan).
2. **Semakan Audit JAN & Komponen Kuasa (Rujukan Pengesahan & Pelarasan):**
   - Sahkan usia aset mengikut **Piawaian Jabatan Audit Negara (JAN)**: **3 – 5 tahun** (ICT, AV, TV [maks. 7–8 tahun], pencetak, vakum, penapis air, perkakas kecil dapur) dan **5 – 8 tahun** (penyaman udara, peti sejuk, pam air [maks. 10 tahun]). Rekodkan status tamat nilai buku (`RM 0.00`) jika melepasi had hayat.
   - Semak juga **harga alat ganti komponen kuasa** (PSU/PCB/Inverter Board/ELCB/Adapter) dan **unit terpakai** (Carousell/Mudah.my jika *discontinued*) sebagai rujukan audit dalam jadual analisis dan `Remarks` sekiranya jurutera/pelulus memilih pelarasan ihsan berasaskan komponen atau susut nilai.
3. **Bukti Plat Nama (*Nameplate*):** Jika tiada plat nama/nombor siri bagi tuntutan penggantian unit, catatkan ketiadaan pengesahan usia dan tanda `[PERLU SEMAKAN JURUTERA / PLAT NAMA]` dalam ringkasan chat.

---

## Disiplin Pengisian `Edit KVBH Form` & Pengiraan

1. **Formula Per-Unit Wajib (`Unit Price *`):** OVIS mengira `Subtotal Price = Unit Price * × Quantity` secara automatik. Jika resit atau nilai meliputi beberapa unit (cth: `Qty = 2` atau `Qty = 5`), wajib masukkan **`Unit Price * = Jumlah Sasaran ÷ Quantity`** dan sahkan `Subtotal Price` yang terpapar.
2. **Disiplin Pautan Rujukan (`Reference Link *`):**
   - **Keutamaan 1:** URL terus halaman produk/SKU (Shopee/Lazada/Senheng/Harvey Norman/Pengeluar) yang sepadan tepat dengan model/alat ganti.
   - **Keutamaan 2 (Fallback):** Jika tiada penyenaraian SKU langsung (alat ganti *obsolete* atau rujukan julat pasaran), gunakan URL carian spesifik Malaysia (cth: `https://shopee.com.my/search?keyword=<model+part>`) atau tandakan kotak semak *offline-pricing acknowledgement* dan nyatakan dalam `Remarks`.
3. **Simpanan:** Klik **`Save as draft`** sahaja dan sahkan `Total KVBH Price` serta status `COMPLETE` setiap item.

---

## Format Output Standard (4 Bahagian)

1. **Ringkasan Spesifikasi & Era Produk:** Jenama, model, no. siri, spesifikasi elektrik, tahun keluaran, usia anggaran, status pengeluaran.
2. **Rujukan Pasaran Malaysia (`search_web`):** Harga **unit baharu spesifikasi hampir setara termurah** (Shopee/Lazada/Senheng/Harvey Norman — keutamaan pertama selepas `Repair Receipt`), harga alat ganti komponen kuasa (rujukan audit), dan harga unit terpakai (jika *discontinued*).
3. **Jadual Analisis Nilai & Cadangan Pampasan:**

| Perkara | Anggaran Nilai (RM) | Justifikasi / Asas Penilaian OVIS |
| :--- | :--- | :--- |
| **Resit Pembaikan (`Repair Receipt`)** | RM XXX.XX / T/B | Keutamaan utama jika resit pembaikan sahih wujud |
| **Unit Baharu Setaraf Termurah** | RM X,XXX.XX | Keutamaan pertama selepas `Repair Receipt` (Shopee/Lazada/Senheng/Harvey Norman) |
| **Nilai Buku (Audit Negara) & Komponen Kuasa** | RM 0.00 / RM XXX.XX | Rujukan audit usia aset JAN & anggaran alat ganti PSU/PCB/Adapter |
| **Cadangan KVBH (Draf)** | **RM XXX.XX** | Nilai per-unit × kuantiti (atau `RM 0.00` jika ditolak oleh Tahap 0/1) |

4. **Panduan Pengisian `Edit KVBH Form`:** `Unit Price *` (per unit), `Subtotal Price`, `Reference Link *`, dan `Remarks` padat (1–2 ayat Bahasa Melayu merumuskan tahun keluaran, asas JAN/Over-Voltage Isolation, dan rujukan resit/pasaran).
