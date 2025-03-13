# 🛠️ User Flow - Fund dot Fun
## 1. 1️⃣ Homepage

- 📌 User mengakses website Fund dot Fun dan melihat:
    - About (tentang platform)
    - Team (tim pengembang)
    - Roadmap (pengembangan)
    - Token (daftar token yang tersedia)
    - Explore / Kumpulan Funding Market (market token yang sedang berlangsung)
    - 🔹 User bisa memilih:
        - Explore → masuk ke market untuk jual beli token.
        - Create Funding Token → membuat token baru untuk funding.
        

## 2. 2️⃣ Kumpulan Funding Market (Explore Market)

- 📌 User melihat daftar token yang sudah tersedia:
    - Nama token
    - Ticker token
    - Marketcap saat ini
    - Volume transaksi
    - Harga per token
    - Link Website / Sosmed
    - Funding Goal
    - 🔹 User bisa:
        - Beli atau jual token dengan connect wallet terlebih dahulu.
        - Klik token tertentu untuk melihat detail project & fundingnya.
        
        
## 3. 3️⃣ Create Funding Token

- 📌 User ingin membuat token baru dan memilih "Create Funding Token"
    - Diarahkan ke halaman pembuatan token
    - Harus Connect Wallet (Metamask, WalletConnect, Coinbase Wallet)
    - (Opsional) Disarankan buat OCID (Open Campus ID)
        - 🔹 User mengisi form:
            - Funding Name: (Contoh: "Eliska")
            - Ticker: (Contoh: "$ELISK")
            - Deskripsi: Jelaskan proyeknya
            - Upload Image Profil: Logo token
            - Initial Buy / Get Token (opsional): Default 1000 EDU / 42,000,000 $Token
            - Website, Twitter, Telegram (opsional)
            - Jumlah pembelian awal (opsional)

- 📌 Auto pemberitahuan:

Deployer mendapat 2% dari total supply, tetapi hanya bisa release 50% saat MC mencapai $1,000,000 dan sisanya saat MC mencapai $3,000,000.

Supply default: 1,000,000,000 token (tidak bisa diubah).

🔹 User wajib mencentang persetujuan sebelum melanjutkan.

🔹 Muncul Preview project:
    - Nama & ticker token
    - Total supply & vesting rules
    - Address smart contract (dengan akhiran "Fund")

- 📌 Konfirmasi deploy token:

    - User membayar gas fee dengan wallet yang terhubung
    - Token funding berhasil dibuat dan langsung masuk ke market


## 4. 4️⃣ Token Funding Aktif di Market

- 📌 Setelah deploy berhasil:
    - Token masuk ke Kumpulan Funding Market
    - User lain bisa membeli atau menjual token
    - Marketcap berkembang berdasarkan volume transaksi
    - Platform mengambil fee 1.5% dari transaksi jual beli

- 📌 Jika bonding curve mencapai $50,000:
    - 40% dari total fee diberikan ke deployer
    - $1,000 dari liquidity ditransfer ke pengelola LP
    - Semua transaksi menjadi fully onchain


### 📌 Ringkasan User Flow
1. 1️⃣ Homepage → Explore Market atau Create Funding Token
2. 2️⃣ Kumpulan Funding Market → User bisa beli & jual token
3. 3️⃣ Create Funding Token → Isi form, connect wallet, deploy token
4. 4️⃣ Token masuk ke market → Bisa diperdagangkan
5. 5️⃣ Bonding Curve & Vesting → Fee 1.5% berjalan, deployer mendapatkan reward jika target MC tercapai