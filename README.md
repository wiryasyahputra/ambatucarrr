[<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AMBATUCAR</title>
  <style>
    :root {
      --bg-main: #060911;
      --bg-card: #0c1322;
      --bg-elev: #111c32;
      --border: #1d2f52;
      --blue-accent: #38bdf8;
      --text-main: #e2e8f0;
      --text-muted: #94a3b8;
    }

    * { box-sizing: border-box; }

    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 24px;
      background: radial-gradient(circle at top right, #0f2042 0%, var(--bg-main) 55%);
      color: var(--text-main);
      line-height: 1.5;
      min-height: 100vh;
    }

    .brand-header {
      display: flex;
      align-items: center;
      gap: 14px;
      background: linear-gradient(135deg, #0b1426 0%, #070b14 100%);
      border: 1px solid var(--border);
      padding: 16px 20px;
      border-radius: 12px;
      margin-bottom: 16px;
    }

    .logo-wrap {
      width: 54px;
      height: 54px;
      border-radius: 12px;
      background: linear-gradient(145deg, #0e2347, #060911);
      border: 1px solid rgba(56, 189, 248, 0.35);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .brand-header h1 {
      margin: 0;
      font-size: 22px;
      letter-spacing: 1px;
      color: #f8fafc;
    }

    .brand-header p {
      margin: 2px 0 0;
      font-size: 13px;
      color: var(--text-muted);
    }

    h2, h3 {
      margin-top: 20px;
      margin-bottom: 8px;
      color: #f1f5f9;
    }

    h3 {
      color: var(--blue-accent);
      font-size: 15px;
    }

    nav {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 18px;
      padding: 12px;
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 10px;
    }

    button {
      padding: 7px 12px;
      cursor: pointer;
      background: var(--bg-elev);
      color: var(--text-main);
      border: 1px solid var(--border);
      border-radius: 7px;
      font-size: 13px;
    }

    button:hover {
      border-color: var(--blue-accent);
      color: #ffffff;
      background: #152647;
    }

    button.active {
      background: linear-gradient(135deg, #1d4ed8, #0284c7);
      border-color: var(--blue-accent);
      color: #ffffff;
      font-weight: bold;
    }

    button[type="submit"] {
      background: linear-gradient(135deg, #2563eb, #0284c7);
      border-color: var(--blue-accent);
      color: #ffffff;
      font-weight: bold;
      margin-top: 4px;
    }

    table {
      border-collapse: collapse;
      width: 100%;
      margin: 10px 0 16px;
      background: #080d18;
    }

    th, td {
      border: 1px solid var(--border);
      padding: 7px 10px;
      text-align: left;
      font-size: 13px;
    }

    th {
      background: #101e38;
      color: var(--blue-accent);
    }

    tr:hover td {
      background: rgba(56, 189, 248, 0.05);
    }

    .matrix-wrap {
      overflow-x: auto;
      margin: 10px 0 18px;
      border-radius: 8px;
      border: 1px solid var(--border);
    }

    .matrix-wrap table {
      margin: 0;
    }

    .matrix-table th, .matrix-table td {
      text-align: center;
      white-space: nowrap;
      padding: 7px 9px;
    }

    .matrix-table th:first-child, .matrix-table td:first-child {
      text-align: left;
      position: sticky;
      left: 0;
      background: #0b1426;
      z-index: 1;
    }

    .matrix-table thead th:first-child {
      background: #101e38;
      z-index: 2;
    }

    .cell-rel {
      background: rgba(29, 78, 216, 0.28);
      color: #7dd3fc;
      font-weight: bold;
    }

    .cell-self {
      background: rgba(15, 23, 42, 0.85);
      color: #475569;
    }

    .box {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 18px;
    }

    .note-box {
      background: rgba(16, 30, 56, 0.65);
      border-left: 3px solid var(--blue-accent);
      padding: 10px 14px;
      border-radius: 6px;
      margin: 10px 0 14px;
      color: var(--text-main);
      font-size: 13.5px;
    }

    .sub-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin: 12px 0 16px;
    }

    .doc-section {
      border-top: 1px solid var(--border);
      padding-top: 12px;
      margin-top: 14px;
    }

    .diagram-showcase {
      background: linear-gradient(160deg, #091120 0%, #060911 100%);
      border: 1px solid rgba(56, 189, 248, 0.35);
      border-radius: 12px;
      padding: 14px;
      margin: 12px 0 18px;
      box-shadow: 0 10px 30px rgba(2, 6, 23, 0.65);
    }

    .diagram-toolbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 10px;
      font-size: 12px;
      color: var(--text-muted);
    }

    .diagram-frame {
      position: relative;
      border-radius: 10px;
      overflow: hidden;
      border: 1px solid var(--border);
      background: #0b1324;
    }

    .diagram-frame img {
      display: block;
      width: 100%;
      max-height: 540px;
      object-fit: contain;
      cursor: zoom-in;
      filter: contrast(1.04) saturate(1.06);
    }

    .lightbox {
      position: fixed;
      inset: 0;
      background: rgba(3, 6, 12, 0.88);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 20px;
      z-index: 999;
      cursor: zoom-out;
    }

    .lightbox.open {
      display: flex;
    }

    .lightbox img {
      max-width: 95vw;
      max-height: 90vh;
      border-radius: 10px;
      border: 1px solid var(--blue-accent);
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.85);
    }

    .erd-grid, .lrs-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 12px;
      margin: 12px 0 16px;
    }

    .erd-card, .lrs-card {
      background: #080d18;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 12px;
    }

    .erd-card-title, .lrs-card-title {
      font-weight: bold;
      color: var(--blue-accent);
      border-bottom: 1px solid var(--border);
      padding-bottom: 6px;
      margin-bottom: 8px;
      font-size: 13px;
    }

    .erd-attrs {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }

    .attr-pill {
      font-size: 12px;
      padding: 3px 8px;
      border-radius: 999px;
      background: #101e38;
      border: 1px solid var(--border);
      color: var(--text-main);
    }

    .attr-key {
      border-color: var(--blue-accent);
      color: #7dd3fc;
      font-weight: bold;
    }

    .lrs-card ul {
      list-style: none;
      margin: 0;
      padding: 0;
      font-size: 12.5px;
    }

    .lrs-card li {
      padding: 2px 0;
      color: var(--text-main);
    }

    .pk { color: #38bdf8; font-weight: bold; }
    .fk { color: #60a5fa; font-style: italic; }

    form {
      display: grid;
      gap: 8px;
      max-width: 460px;
      margin-top: 10px;
      margin-bottom: 16px;
    }

    label {
      display: flex;
      flex-direction: column;
      font-size: 13px;
      color: var(--text-muted);
    }

    input {
      margin-top: 4px;
      padding: 6px 9px;
      background: #060911;
      color: #f8fafc;
      border: 1px solid var(--border);
      border-radius: 6px;
    }

    input:focus {
      outline: none;
      border-color: var(--blue-accent);
    }
  </style>
</head>
<body>
  <div class="brand-header">
    <div class="logo-wrap" aria-label="Logo Mobil AMBATUCAR">
      <svg width="36" height="36" viewBox="0 0 48 48" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path d="M9 28L12.5 18.5C13.3 16.4 15.3 15 17.6 15H30.4C32.7 15 34.7 16.4 35.5 18.5L39 28" stroke="#38BDF8" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"/>
        <path d="M7 28H41C42.1 28 43 28.9 43 30V34C43 35.1 42.1 36 41 36H38M10 36H7C5.9 36 5 35.1 5 34V30C5 28.9 5.9 28 7 28Z" stroke="#E2E8F0" stroke-width="2.4" stroke-linejoin="round"/>
        <path d="M14.5 22.5H33.5" stroke="#60A5FA" stroke-width="2" stroke-linecap="round"/>
        <circle cx="14" cy="36" r="4.2" fill="#060911" stroke="#38BDF8" stroke-width="2.4"/>
        <circle cx="34" cy="36" r="4.2" fill="#060911" stroke="#38BDF8" stroke-width="2.4"/>
      </svg>
    </div>
    <div>
      <h1>AMBATUCAR</h1>
      <p>Showroom mobil bekas yang bergerak di bidang jual beli kendaraan roda empat.</p>
    </div>
  </div>

  <nav id="nav-bar">
    <button data-page="profil" onclick="showPage('profil')">Profil</button>
    <button data-page="dokumen_pendukung" onclick="showPage('dokumen_pendukung')">Dokumen Pendukung</button>
    <button data-page="erd" onclick="showPage('erd')">ERD</button>
    <button data-page="lrs" onclick="showPage('lrs')">LRS</button>
    <button data-page="matriks" onclick="showPage('matriks')">Matriks</button>
    <button data-page="normalisasi" onclick="showPage('normalisasi')">Normalisasi (1NF - 3NF)</button>
  </nav>

  <div id="content"></div>

  <div id="lightbox" class="lightbox" onclick="closeLightbox()">
    <img id="lightbox-img" src="" alt="Preview Diagram AMBATUCAR" />
  </div>

  <script>
    const state = {
      page: 'profil',
      docFilter: 'semua',
      erdImageSrc: 'image.jpg',
      lrsImageSrc: 'image.png',
      data_customer: [],
      data_unit: [],
      data_pembelian_mobil: [],
      data_penjualan: [
        { id_penjualan: 'PJ001', nama_customer: 'Andi', mobil: 'Honda Civic', pembayaran: 'Transfer', id_customer: 'C001', kd_unit: 'U001', harga_jual: 250000000 },
        { id_penjualan: 'PJ002', nama_customer: 'Budi', mobil: 'Toyota Avanza', pembayaran: 'Tunai', id_customer: 'C002', kd_unit: 'U002', harga_jual: 180000000 },
        { id_penjualan: 'PJ003', nama_customer: 'Citra', mobil: 'Toyota Innova', pembayaran: 'Transfer', id_customer: 'C003', kd_unit: 'U003', harga_jual: 220000000 },
        { id_penjualan: 'PJ004', nama_customer: 'Dedi', mobil: 'Suzuki Ertiga', pembayaran: 'Tunai', id_customer: 'C004', kd_unit: 'U004', harga_jual: 165000000 }
      ],
      data_pembayaran: [
        { id_pembayaran: 'PB001', id_penjualan: 'PJ001', tanggal_pembayaran: '10/11/2026', metode_pembayaran: 'Transfer', jumlah_bayar: 250000000, no_kwitansi: 'K001', tanggal_kwitansi: '10/11/2026' },
        { id_pembayaran: 'PB002', id_penjualan: 'PJ002', tanggal_pembayaran: '15/11/2026', metode_pembayaran: 'Tunai', jumlah_bayar: 180000000, no_kwitansi: 'K002', tanggal_kwitansi: '15/11/2026' }
      ],
      data_pemesanan: [],
      data_pengiriman: [],
      kwitansi: [
        { id_kwitansi: 'K001', id_pembayaran: 'PB001', no_kwitansi: 'KW001', tanggal_kwitansi: '10/11/2026' },
        { id_kwitansi: 'K002', id_pembayaran: 'PB002', no_kwitansi: 'KW002', tanggal_kwitansi: '15/11/2026' }
      ]
    };

    const tabelUtama = [
      ['1', 'data_customer', 'Menyimpan data pelanggan'],
      ['2', 'data_unit', 'Menyimpan data kendaraan'],
      ['3', 'data_pembelian_mobil', 'Menyimpan data pembelian kendaraan dari pemilik sebelumnya'],
      ['4', 'data_penjualan', 'Menyimpan data transaksi penjualan'],
      ['5', 'data_pembayaran', 'Menyimpan data pembayaran transaksi'],
      ['6', 'data_pemesanan', 'Menyimpan data pemesanan kendaraan'],
      ['7', 'data_pengiriman', 'Menyimpan data pengiriman kendaraan'],
      ['8', 'kwitansi', 'Menyimpan data bukti pembayaran']
    ];

    const daftarTabel8 = [
      'data_customer',
      'data_unit',
      'data_pembelian_mobil',
      'data_penjualan',
      'data_pembayaran',
      'data_pemesanan',
      'data_pengiriman',
      'kwitansi'
    ];

    const relasiMatriksMap = {
      'data_customer|data_penjualan': '1:N',
      'data_penjualan|data_customer': 'N:1',
      'data_customer|data_pemesanan': '1:N',
      'data_pemesanan|data_customer': 'N:1',
      'data_unit|data_pembelian_mobil': '1:N',
      'data_pembelian_mobil|data_unit': 'N:1',
      'data_unit|data_penjualan': '1:N',
      'data_penjualan|data_unit': 'N:1',
      'data_unit|data_pemesanan': '1:N',
      'data_pemesanan|data_unit': 'N:1',
      'data_penjualan|data_pemesanan': '1:N',
      'data_pemesanan|data_penjualan': 'N:1',
      'data_penjualan|data_pembayaran': '1:N',
      'data_pembayaran|data_penjualan': 'N:1',
      'data_penjualan|data_pengiriman': '1:N',
      'data_pengiriman|data_penjualan': 'N:1',
      'data_pembayaran|kwitansi': '1:1',
      'kwitansi|data_pembayaran': '1:1'
    };

    const ringkasanMatriks = [
      ['data_customer', 'id_customer', 'data_penjualan, data_pemesanan', '1:N'],
      ['data_unit', 'kd_unit', 'data_pembelian_mobil, data_penjualan, data_pemesanan', '1:N'],
      ['data_pembelian_mobil', 'id_pembelian', 'data_unit (via kd_unit)', 'N:1'],
      ['data_penjualan', 'id_penjualan', 'data_customer, data_unit, data_pemesanan, data_pembayaran, data_pengiriman', 'N:1 / 1:N'],
      ['data_pemesanan', 'id_pemesanan', 'data_customer, data_unit, data_penjualan', 'N:1'],
      ['data_pembayaran', 'id_pembayaran', 'data_penjualan (N:1), kwitansi (1:1)', 'N:1 / 1:1'],
      ['data_pengiriman', 'id_pengiriman', 'data_penjualan (via id_penjualan)', 'N:1'],
      ['kwitansi', 'id_kwitansi', 'data_pembayaran (via id_pembayaran)', '1:1']
    ];

    const erdEntities = [
      {
        entity: 'data_customer',
        attrs: [
          { name: 'id_customer', key: true },
          { name: 'nama_customer', key: false },
          { name: 'alamat', key: false },
          { name: 'no_rek', key: false },
          { name: 'no_telp', key: false },
          { name: 'email', key: false }
        ]
      },
      {
        entity: 'data_unit',
        attrs: [
          { name: 'kd_unit', key: true },
          { name: 'nama_mobil', key: false },
          { name: 'merk', key: false },
          { name: 'model', key: false },
          { name: 'tahun', key: false },
          { name: 'harga_jual', key: false }
        ]
      },
      {
        entity: 'data_pembelian_mobil',
        attrs: [
          { name: 'id_pembelian', key: true },
          { name: 'kd_unit', key: false },
          { name: 'nama_penjual', key: false },
          { name: 'alamat_penjual', key: false },
          { name: 'no_telp', key: false },
          { name: 'tanggal_pembelian', key: false },
          { name: 'harga_beli', key: false },
          { name: 'kondisi_mobil', key: false },
          { name: 'status_pembelian', key: false }
        ]
      },
      {
        entity: 'data_penjualan',
        attrs: [
          { name: 'id_penjualan', key: true },
          { name: 'id_customer', key: false },
          { name: 'kd_unit', key: false },
          { name: 'tanggal_penjualan', key: false },
          { name: 'harga_jual', key: false },
          { name: 'status_penjualan', key: false }
        ]
      },
      {
        entity: 'data_pemesanan',
        attrs: [
          { name: 'id_pemesanan', key: true },
          { name: 'id_customer', key: false },
          { name: 'kd_unit', key: false },
          { name: 'tanggal_pemesanan', key: false },
          { name: 'uang_muka', key: false },
          { name: 'status_pemesanan', key: false },
          { name: 'id_penjualan', key: false },
          { name: 'harga_pemesanan', key: false }
        ]
      },
      {
        entity: 'data_pembayaran',
        attrs: [
          { name: 'id_pembayaran', key: true },
          { name: 'id_penjualan', key: false },
          { name: 'tanggal_pembayaran', key: false },
          { name: 'metode_pembayaran', key: false },
          { name: 'jumlah_bayar', key: false },
          { name: 'status_pembayaran', key: false }
        ]
      },
      {
        entity: 'data_pengiriman',
        attrs: [
          { name: 'id_pengiriman', key: true },
          { name: 'id_penjualan', key: false },
          { name: 'tanggal_pengiriman', key: false },
          { name: 'alamat_pengiriman', key: false },
          { name: 'nama_penerima', key: false },
          { name: 'no_telp_penerima', key: false },
          { name: 'status_pengiriman', key: false }
        ]
      },
      {
        entity: 'kwitansi',
        attrs: [
          { name: 'id_kwitansi', key: true },
          { name: 'id_pembayaran', key: false },
          { name: 'no_kwitansi', key: false },
          { name: 'tanggal_kwitansi', key: false },
          { name: 'nama_pembayar', key: false },
          { name: 'jumlah_bayar', key: false },
          { name: 'keterangan', key: false }
        ]
      }
    ];

    const erdRelasi = [
      ['data_customer', 'melakukan', 'data_penjualan', 'one to many'],
      ['data_unit', 'dijual', 'data_penjualan', 'one to many'],
      ['data_unit', 'dibeli dari', 'data_pembelian_mobil', 'one to many'],
      ['data_penjualan', 'terkait', 'data_pemesanan', 'one to many'],
      ['data_penjualan', 'memiliki', 'data_pembayaran', 'one to many'],
      ['data_penjualan', 'dikirim melalui', 'data_pengiriman', 'one to many'],
      ['data_pembayaran', 'menghasilkan', 'kwitansi', 'one to one']
    ];

    const lrsEntities = [
      {
        table: 'data_customer',
        fields: [
          '<span class="pk">PK</span> id_customer : char(6)',
          'nama_customer : char(200)',
          'alamat : char(250)',
          'no_rek : int(8)',
          'no_telp : int(12)',
          'email : char(50)'
        ]
      },
      {
        table: 'data_unit',
        fields: [
          '<span class="pk">PK</span> kd_unit : char(6)',
          'nama_mobil : char(25)',
          'merk : char(25)',
          'model : char(10)',
          'tahun : int(4)',
          'harga_jual : decimal(15,2)'
        ]
      },
      {
        table: 'data_pembelian_mobil',
        fields: [
          '<span class="pk">PK</span> id_pembelian : char(6)',
          '<span class="fk">FK</span> kd_unit : char(6)',
          'nama_penjual : char(100)',
          'alamat_penjual : char(250)',
          'no_telp : varchar(15)',
          'tanggal_pembelian : date',
          'harga_beli : decimal(15,2)',
          'kondisi_mobil : char(50)',
          'status_pembelian : char(30)'
        ]
      },
      {
        table: 'data_penjualan',
        fields: [
          '<span class="pk">PK</span> id_penjualan : char(6)',
          '<span class="fk">FK</span> id_customer : char(6)',
          '<span class="fk">FK</span> kd_unit : char(6)',
          'tanggal_penjualan : date',
          'harga_jual : decimal(15,2)',
          'status_pembjualan : char(30)'
        ]
      },
      {
        table: 'data_pemesanan',
        fields: [
          '<span class="pk">PK</span> id_pemesanan : char(6)',
          '<span class="fk">FK</span> id_customer : char(6)',
          '<span class="fk">FK</span> kd_unit : char(6)',
          'tanggal_pemesanan : date',
          'uang_muka : decimal(15,2)',
          'status_pemesanan : char(30)',
          '<span class="fk">FK</span> id_penjualan : char(6)'
        ]
      },
      {
        table: 'data_pembayaran',
        fields: [
          '<span class="pk">PK</span> id_pembayaran : char(6)',
          '<span class="fk">FK</span> id_penjualan : char(6)',
          'tanggal_pembayaran : date',
          'metode_pembayaran : char(30)',
          'jumlah_bayar : decimal(15,2)',
          'status_pembayaran : char(30)'
        ]
      },
      {
        table: 'data_pengiriman',
        fields: [
          '<span class="pk">PK</span> id_pengiriman : char(6)',
          '<span class="fk">FK</span> id_penjualan : char(6)',
          'tanggal_pengiriman : date',
          'alamat_pengiriman : char(250)',
          'nama_penerima : char(100)',
          'no_telp_penerima : varchar(15)',
          'status_pengiriman : char(30)'
        ]
      },
      {
        table: 'kwitansi',
        fields: [
          '<span class="pk">PK</span> id_kwitansi : char(6)',
          '<span class="fk">FK</span> id_pembayaran : char(6)',
          'no_kwitansi : char(15)',
          'tanggal_kwitansi : date',
          'nama_pembayar : char(100)',
          'keterangan : char(250)',
          'jumlah_bayar : decimal(15,2)'
        ]
      }
    ];

    const lrsRelasi = [
      ['data_customer.id_customer', 'data_penjualan.id_customer', 'Customer melakukan penjualan'],
      ['data_customer.id_customer', 'data_pemesanan.id_customer', 'Customer membuat pemesanan'],
      ['data_unit.kd_unit', 'data_pembelian_mobil.kd_unit', 'Unit dibeli dari pemilik sebelumnya'],
      ['data_unit.kd_unit', 'data_penjualan.kd_unit', 'Unit dijual dalam transaksi penjualan'],
      ['data_unit.kd_unit', 'data_pemesanan.kd_unit', 'Unit terkait pada pemesanan'],
      ['data_penjualan.id_penjualan', 'data_pemesanan.id_penjualan', 'Pemesanan terkait dengan penjualan'],
      ['data_penjualan.id_penjualan', 'data_pembayaran.id_penjualan', 'Penjualan memiliki pembayaran'],
      ['data_penjualan.id_penjualan', 'data_pengiriman.id_penjualan', 'Penjualan dikirim melalui pengiriman'],
      ['data_pembayaran.id_pembayaran', 'kwitansi.id_pembayaran', 'Pembayaran menghasilkan kwitansi']
    ];

    const nf1Sebelum = [
      ['PJ001', 'Andi', 'Honda Civic', 'Transfer, Tunai'],
      ['PJ002', 'Budi', 'Toyota Avanza', 'Transfer'],
      ['PJ003', 'Citra', 'Toyota Innova', 'Transfer, Tunai'],
      ['PJ004', 'Dedi', 'Suzuki Ertiga', 'Tunai'],
      ['PJ005', 'Eka', 'Mitsubishi Xpander', 'Transfer, Tunai'],
      ['PJ006', 'Fajar', 'Daihatsu Xenia', 'Transfer'],
      ['PJ007', 'Gina', 'Honda Jazz', 'Transfer'],
      ['PJ008', 'Hadi', 'Toyota Rush', 'Transfer, Tunai'],
      ['PJ009', 'Indra', 'Mazda 2', 'Tunai'],
      ['PJ010', 'Joko', 'Nissan Livina', 'Transfer, Tunai']
    ];

    const nf1Sesudah = [
      ['PJ001', 'Andi', 'Honda Civic', 'Transfer'],
      ['PJ002', 'Budi', 'Toyota Avanza', 'Tunai'],
      ['PJ003', 'Citra', 'Toyota Innova', 'Transfer'],
      ['PJ004', 'Dedi', 'Suzuki Ertiga', 'Tunai'],
      ['PJ005', 'Eka', 'Mitsubishi Xpander', 'Transfer'],
      ['PJ006', 'Fajar', 'Daihatsu Xenia', 'Tunai'],
      ['PJ007', 'Gina', 'Honda Jazz', 'Transfer'],
      ['PJ008', 'Hadi', 'Toyota Rush', 'Tunai'],
      ['PJ009', 'Indra', 'Mazda 2', 'Transfer'],
      ['PJ010', 'Joko', 'Nissan Livina', 'Tunai']
    ];

    const nf2Sebelum = [
      ['PJ001', 'C001', 'Andi', 'U001', 'Honda Civic', '250000000'],
      ['PJ002', 'C002', 'Budi', 'U002', 'Toyota Avanza', '180000000'],
      ['PJ003', 'C003', 'Citra', 'U003', 'Toyota Innova', '220000000'],
      ['PJ004', 'C004', 'Dedi', 'U004', 'Suzuki Ertiga', '165000000'],
      ['PJ005', 'C005', 'Eka', 'U005', 'Mitsubishi Xpander', '210000000'],
      ['PJ006', 'C006', 'Fajar', 'U006', 'Daihatsu Xenia', '155000000'],
      ['PJ007', 'C007', 'Gina', 'U007', 'Honda Jazz', '195000000'],
      ['PJ008', 'C008', 'Hadi', 'U008', 'Toyota Rush', '205000000'],
      ['PJ009', 'C009', 'Indra', 'U009', 'Mazda 2', '175000000'],
      ['PJ010', 'C010', 'Joko', 'U010', 'Nissan Livina', '160000000']
    ];

    const nf2Customer = [
      ['C001', 'Andi'],
      ['C002', 'Budi'],
      ['C003', 'Citra'],
      ['C004', 'Dedi'],
      ['C005', 'Eka'],
      ['C006', 'Fajar'],
      ['C007', 'Gina'],
      ['C008', 'Hadi'],
      ['C009', 'Indra'],
      ['C010', 'Joko']
    ];

    const nf2Unit = [
      ['U001', 'Honda Civic', '250000000'],
      ['U002', 'Toyota Avanza', '180000000'],
      ['U003', 'Toyota Innova', '220000000'],
      ['U004', 'Suzuki Ertiga', '165000000'],
      ['U005', 'Mitsubishi Xpander', '210000000'],
      ['U006', 'Daihatsu Xenia', '155000000'],
      ['U007', 'Honda Jazz', '195000000'],
      ['U008', 'Toyota Rush', '205000000'],
      ['U009', 'Mazda 2', '175000000'],
      ['U010', 'Nissan Livina', '160000000']
    ];

    const nf2Penjualan = [
      ['PJ001', 'C001', 'U001'],
      ['PJ002', 'C002', 'U002'],
      ['PJ003', 'C003', 'U003'],
      ['PJ004', 'C004', 'U004'],
      ['PJ005', 'C005', 'U005'],
      ['PJ006', 'C006', 'U006'],
      ['PJ007', 'C007', 'U007'],
      ['PJ008', 'C008', 'U008'],
      ['PJ009', 'C009', 'U009'],
      ['PJ010', 'C010', 'U010']
    ];

    const nf3Sebelum = [
      ['PB001', 'PJ001', '10/11/2026', 'Transfer', '250000000', 'K001', '10/11/2026'],
      ['PB002', 'PJ002', '11/11/2026', 'Tunai', '180000000', 'K002', '11/11/2026'],
      ['PB003', 'PJ003', '12/11/2026', 'Transfer', '220000000', 'K003', '12/11/2026'],
      ['PB004', 'PJ004', '13/11/2026', 'Tunai', '165000000', 'K004', '13/11/2026'],
      ['PB005', 'PJ005', '14/11/2026', 'Transfer', '210000000', 'K005', '14/11/2026'],
      ['PB006', 'PJ006', '15/11/2026', 'Tunai', '155000000', 'K006', '15/11/2026'],
      ['PB007', 'PJ007', '16/11/2026', 'Transfer', '195000000', 'K007', '16/11/2026'],
      ['PB008', 'PJ008', '17/11/2026', 'Tunai', '205000000', 'K008', '17/11/2026'],
      ['PB009', 'PJ009', '18/11/2026', 'Transfer', '175000000', 'K009', '18/11/2026'],
      ['PB010', 'PJ010', '19/11/2026', 'Tunai', '160000000', 'K010', '19/11/2026']
    ];

    const nf3Pembayaran = [
      ['PB001', 'PJ001', '10/11/2026', 'Transfer', '250000000'],
      ['PB002', 'PJ002', '11/11/2026', 'Tunai', '180000000'],
      ['PB003', 'PJ003', '12/11/2026', 'Transfer', '220000000'],
      ['PB004', 'PJ004', '13/11/2026', 'Tunai', '165000000'],
      ['PB005', 'PJ005', '14/11/2026', 'Transfer', '210000000'],
      ['PB006', 'PJ006', '15/11/2026', 'Tunai', '155000000'],
      ['PB007', 'PJ007', '16/11/2026', 'Transfer', '195000000'],
      ['PB008', 'PJ008', '17/11/2026', 'Tunai', '205000000'],
      ['PB009', 'PJ009', '18/11/2026', 'Transfer', '175000000'],
      ['PB010', 'PJ010', '19/11/2026', 'Tunai', '160000000']
    ];

    const nf3Kwitansi = [
      ['K001', 'PB001', 'KW001', '10/11/2026'],
      ['K002', 'PB002', 'KW002', '11/11/2026'],
      ['K003', 'PB003', 'KW003', '12/11/2026'],
      ['K004', 'PB004', 'KW004', '13/11/2026'],
      ['K005', 'PB005', 'KW005', '14/11/2026'],
      ['K006', 'PB006', 'KW006', '15/11/2026'],
      ['K007', 'PB007', 'KW007', '16/11/2026'],
      ['K008', 'PB008', 'KW008', '17/11/2026'],
      ['K009', 'PB009', 'KW009', '18/11/2026'],
      ['K010', 'PB010', 'KW010', '19/11/2026']
    ];

    function showPage(page) {
      state.page = page;
      render();
    }

    function setDocFilter(filter) {
      state.docFilter = filter;
      render();
    }

    function addRow(table, row) {
      state[table].push(row);
      render();
    }

    function openLightbox(src) {
      const lb = document.getElementById('lightbox');
      const img = document.getElementById('lightbox-img');
      img.src = src;
      lb.classList.add('open');
    }

    function closeLightbox() {
      document.getElementById('lightbox').classList.remove('open');
    }

    function handleDiagramUpload(targetKey, input) {
      const file = input.files && input.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        state[targetKey] = e.target.result;
        render();
      };
      reader.readAsDataURL(file);
    }

    function updateNavActive() {
      document.querySelectorAll('#nav-bar button').forEach(btn => {
        btn.classList.toggle('active', btn.dataset.page === state.page);
      });
    }

    function renderTable(headers, rows) {
      return `
        <table>
          <thead><tr>${headers.map(h => `<th>${h}</th>`).join('')}</tr></thead>
          <tbody>
            ${rows.length
              ? rows.map(r => `<tr>${r.map(c => `<td>${c ?? ''}</td>`).join('')}</tr>`).join('')
              : `<tr><td colspan="${headers.length}">Belum ada data</td></tr>`}
          </tbody>
        </table>
      `;
    }

    function renderMatriks() {
      const headerCells = daftarTabel8.map(t => `<th>${t}</th>`).join('');
      const bodyRows = daftarTabel8.map(rowEntity => {
        const cells = daftarTabel8.map(colEntity => {
          if (rowEntity === colEntity) {
            return `<td class="cell-self">-</td>`;
          }
          const rel = relasiMatriksMap[`${rowEntity}|${colEntity}`];
          if (rel) {
            return `<td class="cell-rel">${rel}</td>`;
          }
          return `<td>·</td>`;
        }).join('');
        return `<tr><th>${rowEntity}</th>${cells}</tr>`;
      }).join('');

      return `
        <div class="box">
          <h2>Tabel Utama &amp; Matriks Relasi Basis Data AMBATUCAR</h2>

          <h3>Tabel Utama</h3>
          ${renderTable(['No.', 'Nama Tabel', 'Fungsi'], tabelUtama)}

          <h3>Matriks Relasi &amp; Kardinalitas (8x8)</h3>
          <p>Keterangan kardinalitas: 1:1 = one to one, 1:N = one to many, N:1 = many to one.</p>
          <div class="matrix-wrap">
            <table class="matrix-table">
              <thead>
                <tr><th>Tabel \\ Relasi</th>${headerCells}</tr>
              </thead>
              <tbody>${bodyRows}</tbody>
            </table>
          </div>

          <h3>Ringkasan Kunci &amp; Keterhubungan Tabel</h3>
          ${renderTable(['Nama Tabel', 'Primary Key', 'Terhubung Dengan', 'Pola Kardinalitas'], ringkasanMatriks)}
        </div>
      `;
    }

    function renderERD() {
      return `
        <div class="box">
          <h2>ERD (Entity Relationship Diagram) AMBATUCAR</h2>
          <div class="diagram-showcase">
            <div class="diagram-toolbar">
              <span>Klik gambar untuk memperbesar</span>
              <label style="flex-direction:row;align-items:center;gap:6px;margin:0;cursor:pointer;">
                <span>Ganti / Muat File Lokal:</span>
                <input type="file" accept="image/*" onchange="handleDiagramUpload('erdImageSrc', this)" style="margin:0;padding:3px;font-size:11px;max-width:190px;" />
              </label>
            </div>
            <div class="diagram-frame">
              <img src="${state.erdImageSrc}" alt="Diagram ERD AMBATUCAR" onclick="openLightbox(this.src)" />
            </div>
          </div>

          <h3>Entitas &amp; Atribut</h3>
          <div class="erd-grid">
            ${erdEntities.map(e => `
              <div class="erd-card">
                <div class="erd-card-title">${e.entity}</div>
                <div class="erd-attrs">
                  ${e.attrs.map(a => `<span class="attr-pill ${a.key ? 'attr-key' : ''}">${a.name}</span>`).join('')}
                </div>
              </div>
            `).join('')}
          </div>

          <h3>Relasi &amp; Kardinalitas Entitas</h3>
          ${renderTable(['Entitas 1', 'Relasi', 'Entitas 2', 'Kardinalitas'], erdRelasi)}
        </div>
      `;
    }

    function renderLRS() {
      return `
        <div class="box">
          <h2>LRS (Logical Record Structure) AMBATUCAR</h2>
          <div class="diagram-showcase">
            <div class="diagram-toolbar">
              <span>Klik gambar untuk memperbesar</span>
              <label style="flex-direction:row;align-items:center;gap:6px;margin:0;cursor:pointer;">
                <span>Ganti / Muat File Lokal:</span>
                <input type="file" accept="image/*" onchange="handleDiagramUpload('lrsImageSrc', this)" style="margin:0;padding:3px;font-size:11px;max-width:190px;" />
              </label>
            </div>
            <div class="diagram-frame">
              <img src="${state.lrsImageSrc}" alt="Diagram LRS AMBATUCAR" onclick="openLightbox(this.src)" />
            </div>
          </div>

          <h3>Struktur Record &amp; Tipe Data</h3>
          <div class="lrs-grid">
            ${lrsEntities.map(e => `
              <div class="lrs-card">
                <div class="lrs-card-title">${e.table}</div>
                <ul>${e.fields.map(f => `<li>${f}</li>`).join('')}</ul>
              </div>
            `).join('')}
          </div>

          <h3>Relasi Kunci (Primary Key &amp; Foreign Key)</h3>
          ${renderTable(['Sumber (PK)', 'Tujuan (FK)', 'Keterangan Relasi'], lrsRelasi)}
        </div>
      `;
    }

    function renderDokumenPendukung() {
      const f = state.docFilter;
      const show = (key) => f === 'semua' || f === key;

      return `
        <div class="box">
          <h2>Dokumen Pendukung</h2>
          <div class="sub-tabs">
            <button class="${f === 'semua' ? 'active' : ''}" onclick="setDocFilter('semua')">Semua</button>
            <button class="${f === 'data_customer' ? 'active' : ''}" onclick="setDocFilter('data_customer')">data_customer</button>
            <button class="${f === 'data_unit' ? 'active' : ''}" onclick="setDocFilter('data_unit')">data_unit</button>
            <button class="${f === 'data_pembelian_mobil' ? 'active' : ''}" onclick="setDocFilter('data_pembelian_mobil')">data_pembelian_mobil</button>
            <button class="${f === 'data_penjualan' ? 'active' : ''}" onclick="setDocFilter('data_penjualan')">data_penjualan</button>
            <button class="${f === 'data_pembayaran' ? 'active' : ''}" onclick="setDocFilter('data_pembayaran')">data_pembayaran</button>
            <button class="${f === 'data_pemesanan' ? 'active' : ''}" onclick="setDocFilter('data_pemesanan')">data_pemesanan</button>
            <button class="${f === 'data_pengiriman' ? 'active' : ''}" onclick="setDocFilter('data_pengiriman')">data_pengiriman</button>
            <button class="${f === 'kwitansi' ? 'active' : ''}" onclick="setDocFilter('kwitansi')">kwitansi</button>
          </div>

          ${show('data_customer') ? `
            <div class="doc-section">
              <h3>data_customer</h3>
              <form onsubmit="event.preventDefault(); addRow('data_customer', {
                id_customer: this.id_customer.value,
                nama_customer: this.nama_customer.value,
                alamat: this.alamat.value,
                no_telp: this.no_telp.value,
                no_rek: this.no_rek.value,
                email: this.email.value
              }); this.reset();">
                <label>id_customer <input name="id_customer" required /></label>
                <label>nama_customer <input name="nama_customer" required /></label>
                <label>alamat <input name="alamat" required /></label>
                <label>no_telp <input name="no_telp" required /></label>
                <label>no_rek <input name="no_rek" required /></label>
                <label>email <input name="email" required /></label>
                <button type="submit">Simpan</button>
              </form>
              ${renderTable(
                ['id_customer', 'nama_customer', 'alamat', 'no_telp', 'no_rek', 'email'],
                state.data_customer.map(r => [r.id_customer, r.nama_customer, r.alamat, r.no_telp, r.no_rek, r.email])
              )}
            </div>
          ` : ''}

          ${show('data_unit') ? `
            <div class="doc-section">
              <h3>data_unit</h3>
              <form onsubmit="event.preventDefault(); addRow('data_unit', {
                kd_unit: this.kd_unit.value,
                nama_mobil: this.nama_mobil.value,
                merk: this.merk.value,
                model: this.model.value,
                tahun: this.tahun.value,
                harga_jual: this.harga_jual.value
              }); this.reset();">
                <label>kd_unit <input name="kd_unit" required /></label>
                <label>nama_mobil <input name="nama_mobil" required /></label>
                <label>merk <input name="merk" required /></label>
                <label>model <input name="model" required /></label>
                <label>tahun <input name="tahun" required /></label>
                <label>harga_jual <input name="harga_jual" required /></label>
                <button type="submit">Simpan</button>
              </form>
              ${renderTable(
                ['kd_unit', 'nama_mobil', 'merk', 'model', 'tahun', 'harga_jual'],
                state.data_unit.map(r => [r.kd_unit, r.nama_mobil, r.merk, r.model, r.tahun, r.harga_jual])
              )}
            </div>
          ` : ''}

          ${show('data_pembelian_mobil') ? `
            <div class="doc-section">
              <h3>data_pembelian_mobil</h3>
              <form onsubmit="event.preventDefault(); addRow('data_pembelian_mobil', {
                id_pembelian: this.id_pembelian.value,
                kd_unit: this.kd_unit.value,
                nama_penjual: this.nama_penjual.value,
                alamat_penjual: this.alamat_penjual.value,
                no_telp: this.no_telp.value,
                tanggal_pembelian: this.tanggal_pembelian.value,
                harga_beli: this.harga_beli.value,
                kondisi_mobil: this.kondisi_mobil.value,
                status_pembelian: this.status_pembelian.value
              }); this.reset();">
                <label>id_pembelian <input name="id_pembelian" required /></label>
                <label>kd_unit <input name="kd_unit" required /></label>
                <label>nama_penjual <input name="nama_penjual" required /></label>
                <label>alamat_penjual <input name="alamat_penjual" required /></label>
                <label>no_telp <input name="no_telp" required /></label>
                <label>tanggal_pembelian <input name="tanggal_pembelian" required /></label>
                <label>harga_beli <input name="harga_beli" required /></label>
                <label>kondisi_mobil <input name="kondisi_mobil" required /></label>
                <label>status_pembelian <input name="status_pembelian" required /></label>
                <button type="submit">Simpan</button>
              </form>
              ${renderTable(
                ['id_pembelian', 'kd_unit', 'nama_penjual', 'alamat_penjual', 'no_telp', 'tanggal_pembelian', 'harga_beli', 'kondisi_mobil', 'status_pembelian'],
                state.data_pembelian_mobil.map(r => [r.id_pembelian, r.kd_unit, r.nama_penjual, r.alamat_penjual, r.no_telp, r.tanggal_pembelian, r.harga_beli, r.kondisi_mobil, r.status_pembelian])
              )}
            </div>
          ` : ''}

          ${show('data_penjualan') ? `
            <div class="doc-section">
              <h3>data_penjualan</h3>
              <form onsubmit="event.preventDefault(); addRow('data_penjualan', {
                id_penjualan: this.id_penjualan.value,
                id_customer: this.id_customer.value,
                nama_customer: this.nama_customer.value,
                kd_unit: this.kd_unit.value,
                mobil: this.mobil.value,
                harga_jual: this.harga_jual.value,
                pembayaran: this.pembayaran.value
              }); this.reset();">
                <label>id_penjualan <input name="id_penjualan" required /></label>
                <label>id_customer <input name="id_customer" /></label>
                <label>nama_customer <input name="nama_customer" required /></label>
                <label>kd_unit <input name="kd_unit" /></label>
                <label>mobil <input name="mobil" required /></label>
                <label>harga_jual <input name="harga_jual" /></label>
                <label>pembayaran <input name="pembayaran" /></label>
                <button type="submit">Simpan</button>
              </form>
              ${renderTable(
                ['id_penjualan', 'id_customer', 'nama_customer', 'kd_unit', 'mobil', 'harga_jual', 'pembayaran'],
                state.data_penjualan.map(r => [r.id_penjualan, r.id_customer, r.nama_customer, r.kd_unit, r.mobil, r.harga_jual, r.pembayaran])
              )}
            </div>
          ` : ''}

          ${show('data_pembayaran') ? `
            <div class="doc-section">
              <h3>data_pembayaran</h3>
              <form onsubmit="event.preventDefault(); addRow('data_pembayaran', {
                id_pembayaran: this.id_pembayaran.value,
                id_penjualan: this.id_penjualan.value,
                tanggal_pembayaran: this.tanggal_pembayaran.value,
                metode_pembayaran: this.metode_pembayaran.value,
                jumlah_bayar: this.jumlah_bayar.value,
                no_kwitansi: this.no_kwitansi.value,
                tanggal_kwitansi: this.tanggal_kwitansi.value
              }); this.reset();">
                <label>id_pembayaran <input name="id_pembayaran" required /></label>
                <label>id_penjualan <input name="id_penjualan" required /></label>
                <label>tanggal_pembayaran <input name="tanggal_pembayaran" required /></label>
                <label>metode_pembayaran <input name="metode_pembayaran" required /></label>
                <label>jumlah_bayar <input name="jumlah_bayar" required /></label>
                <label>no_kwitansi <input name="no_kwitansi" /></label>
                <label>tanggal_kwitansi <input name="tanggal_kwitansi" /></label>
                <button type="submit">Simpan</button>
              </form>
              ${renderTable(
                ['id_pembayaran', 'id_penjualan', 'tanggal_pembayaran', 'metode_pembayaran', 'jumlah_bayar', 'no_kwitansi', 'tanggal_kwitansi'],
                state.data_pembayaran.map(r => [r.id_pembayaran, r.id_penjualan, r.tanggal_pembayaran, r.metode_pembayaran, r.jumlah_bayar, r.no_kwitansi, r.tanggal_kwitansi])
              )}
            </div>
          ` : ''}

          ${show('data_pemesanan') ? `
            <div class="doc-section">
              <h3>data_pemesanan</h3>
              <form onsubmit="event.preventDefault(); addRow('data_pemesanan', {
                id_pemesanan: this.id_pemesanan.value,
                id_customer: this.id_customer.value,
                kd_unit: this.kd_unit.value,
                tanggal_pemesanan: this.tanggal_pemesanan.value,
                uang_muka: this.uang_muka.value,
                harga_pemesanan: this.harga_pemesanan.value,
                status_pemesanan: this.status_pemesanan.value,
                id_penjualan: this.id_penjualan.value
              }); this.reset();">
                <label>id_pemesanan <input name="id_pemesanan" required /></label>
                <label>id_customer <input name="id_customer" required /></label>
                <label>kd_unit <input name="kd_unit" required /></label>
                <label>tanggal_pemesanan <input name="tanggal_pemesanan" required /></label>
                <label>uang_muka <input name="uang_muka" required /></label>
                <label>harga_pemesanan <input name="harga_pemesanan" required /></label>
                <label>status_pemesanan <input name="status_pemesanan" required /></label>
                <label>id_penjualan <input name="id_penjualan" /></label>
                <button type="submit">Simpan</button>
              </form>
              ${renderTable(
                ['id_pemesanan', 'id_customer', 'kd_unit', 'tanggal_pemesanan', 'uang_muka', 'harga_pemesanan', 'status_pemesanan', 'id_penjualan'],
                state.data_pemesanan.map(r => [r.id_pemesanan, r.id_customer, r.kd_unit, r.tanggal_pemesanan, r.uang_muka, r.harga_pemesanan, r.status_pemesanan, r.id_penjualan])
              )}
            </div>
          ` : ''}

          ${show('data_pengiriman') ? `
            <div class="doc-section">
              <h3>data_pengiriman</h3>
              <form onsubmit="event.preventDefault(); addRow('data_pengiriman', {
                id_pengiriman: this.id_pengiriman.value,
                id_penjualan: this.id_penjualan.value,
                tanggal_pengiriman: this.tanggal_pengiriman.value,
                alamat_pengiriman: this.alamat_pengiriman.value,
                nama_penerima: this.nama_penerima.value,
                no_telp_penerima: this.no_telp_penerima.value,
                status_pengiriman: this.status_pengiriman.value
              }); this.reset();">
                <label>id_pengiriman <input name="id_pengiriman" required /></label>
                <label>id_penjualan <input name="id_penjualan" required /></label>
                <label>tanggal_pengiriman <input name="tanggal_pengiriman" required /></label>
                <label>alamat_pengiriman <input name="alamat_pengiriman" required /></label>
                <label>nama_penerima <input name="nama_penerima" required /></label>
                <label>no_telp_penerima <input name="no_telp_penerima" required /></label>
                <label>status_pengiriman <input name="status_pengiriman" required /></label>
                <button type="submit">Simpan</button>
              </form>
              ${renderTable(
                ['id_pengiriman', 'id_penjualan', 'tanggal_pengiriman', 'alamat_pengiriman', 'nama_penerima', 'no_telp_penerima', 'status_pengiriman'],
                state.data_pengiriman.map(r => [r.id_pengiriman, r.id_penjualan, r.tanggal_pengiriman, r.alamat_pengiriman, r.nama_penerima, r.no_telp_penerima, r.status_pengiriman])
              )}
            </div>
          ` : ''}

          ${show('kwitansi') ? `
            <div class="doc-section">
              <h3>kwitansi</h3>
              <form onsubmit="event.preventDefault(); addRow('kwitansi', {
                id_kwitansi: this.id_kwitansi.value,
                id_pembayaran: this.id_pembayaran.value,
                no_kwitansi: this.no_kwitansi.value,
                tanggal_kwitansi: this.tanggal_kwitansi.value,
                nama_pembayar: this.nama_pembayar.value,
                jumlah_bayar: this.jumlah_bayar.value,
                keterangan: this.keterangan.value
              }); this.reset();">
                <label>id_kwitansi <input name="id_kwitansi" required /></label>
                <label>id_pembayaran <input name="id_pembayaran" required /></label>
                <label>no_kwitansi <input name="no_kwitansi" required /></label>
                <label>tanggal_kwitansi <input name="tanggal_kwitansi" required /></label>
                <label>nama_pembayar <input name="nama_pembayar" /></label>
                <label>jumlah_bayar <input name="jumlah_bayar" /></label>
                <label>keterangan <input name="keterangan" /></label>
                <button type="submit">Simpan</button>
              </form>
              ${renderTable(
                ['id_kwitansi', 'id_pembayaran', 'no_kwitansi', 'tanggal_kwitansi', 'nama_pembayar', 'jumlah_bayar', 'keterangan'],
                state.kwitansi.map(r => [r.id_kwitansi, r.id_pembayaran, r.no_kwitansi, r.tanggal_kwitansi, r.nama_pembayar, r.jumlah_bayar, r.keterangan])
              )}
            </div>
          ` : ''}
        </div>
      `;
    }

    function render() {
      updateNavActive();
      const el = document.getElementById('content');

      if (state.page === 'profil') {
        el.innerHTML = `
          <div class="box">
            <h2>Profil AMBATUCAR</h2>
            <p>AMBATUCAR merupakan sebuah usaha showroom mobil bekas yang bergerak di bidang jual beli kendaraan roda empat untuk memberikan kemudahan kepada masyarakat yang ingin membeli maupun menjual mobil bekas dengan proses yang lebih mudah, aman, dan terorganisir.</p>
            <p>Kegiatan usaha meliputi pembelian mobil dari pemilik sebelumnya, pencatatan persediaan kendaraan, pendaftaran customer, pemesanan kendaraan (DP), transaksi penjualan, pembayaran (transfer bank maupun tunai), penerbitan kwitansi, serta pengiriman kendaraan ke alamat yang telah ditentukan.</p>
          </div>
        `;
        return;
      }

      if (state.page === 'dokumen_pendukung') {
        el.innerHTML = renderDokumenPendukung();
        return;
      }

      if (state.page === 'erd') {
        el.innerHTML = renderERD();
        return;
      }

      if (state.page === 'lrs') {
        el.innerHTML = renderLRS();
        return;
      }

      if (state.page === 'matriks') {
        el.innerHTML = renderMatriks();
        return;
      }

      if (state.page === 'normalisasi') {
        el.innerHTML = `
          <div class="box">
            <h2>Normalisasi Sistem Basis Data AMBATUCAR</h2>

            <h3>5.1 Pengertian Normalisasi</h3>
            <p>Normalisasi merupakan proses pengorganisasian data dalam database untuk mengurangi pengulangan data (*redundancy*), mencegah terjadinya anomali data (*insert*, *update*, dan *delete* anomaly), serta menjaga struktur data agar lebih teratur dan konsisten. Normalisasi dilakukan secara bertahap melalui tahapan 1NF, 2NF, dan 3NF.</p>

            <h3>5.2 First Normal Form (1NF)</h3>
            <p>First Normal Form (1NF) merupakan tahap normalisasi yang bertujuan memastikan setiap kolom hanya memiliki satu nilai (*atomic value*), tidak terdapat data ganda dalam satu atribut, serta tidak ada pengulangan grup kolom.</p>
            <div class="note-box">
              <strong>Penjelasan 1NF:</strong> Pada contoh sebelum normalisasi, beberapa transaksi memiliki lebih dari satu metode pembayaran dalam satu kolom (seperti <code>Transfer, Tunai</code>). Setelah dilakukan 1NF, setiap kolom hanya berisi satu nilai tunggal per baris sehingga data lebih terstruktur dan mudah diolah.
            </div>
            <p>Contoh tabel sebelum normalisasi (10 baris):</p>
            ${renderTable(['ID Penjualan', 'Nama Customer', 'Mobil', 'Pembayaran'], nf1Sebelum)}
            <p>Setelah dilakukan 1NF (10 baris):</p>
            ${renderTable(['ID Penjualan', 'Nama Customer', 'Mobil', 'Pembayaran'], nf1Sesudah)}
            <p>Setelah dilakukan 1NF, setiap kolom hanya berisi satu nilai dan setiap kode transaksi <code>PJ001</code>–<code>PJ010</code> tercatat unik per baris.</p>

            <h3>5.3 Second Normal Form (2NF)</h3>
            <p>Second Normal Form (2NF) merupakan tahap normalisasi setelah 1NF yang mensyaratkan tabel sudah berbentuk 1NF dan bertujuan menghilangkan ketergantungan sebagian (*partial dependency*) terhadap primary key.</p>
            <div class="note-box">
              <strong>Penjelasan 2NF:</strong> Informasi pelanggan (<code>ID Customer</code>, <code>Nama Customer</code>) dan informasi kendaraan (<code>ID Unit</code>, <code>Nama Mobil</code>, <code>Harga Jual</code>) dipisahkan dari tabel penjualan ke tabel master masing-masing dengan kode unik (<code>C001</code>–<code>C010</code> dan <code>U001</code>–<code>U010</code>) agar tidak terjadi pengulangan data.
            </div>
            <p>Contoh tabel sebelum 2NF (10 baris):</p>
            ${renderTable(['ID Penjualan', 'ID Customer', 'Nama Customer', 'ID Unit', 'Nama Mobil', 'Harga Jual'], nf2Sebelum)}
            <p>Setelah dilakukan 2NF, tabel dibagi menjadi:</p>
            <p><strong>Tabel Data Customer</strong> (10 baris):</p>
            ${renderTable(['ID Customer', 'Nama Customer'], nf2Customer)}
            <p><strong>Tabel Data Unit</strong> (10 baris):</p>
            ${renderTable(['ID Unit', 'Nama Mobil', 'Harga Jual'], nf2Unit)}
            <p><strong>Tabel Data Penjualan</strong> (10 baris):</p>
            ${renderTable(['ID Penjualan', 'ID Customer', 'ID Unit'], nf2Penjualan)}
            <p>Setelah dilakukan 2NF, data customer, unit mobil, dan penjualan dipisahkan ke dalam tabel masing-masing dengan kode yang unik dan terstruktur.</p>

            <h3>5.4 Third Normal Form (3NF)</h3>
            <p>Third Normal Form (3NF) merupakan tahap normalisasi setelah 2NF yang mensyaratkan tabel sudah memenuhi 2NF dan bertujuan menghilangkan ketergantungan transitif (*transitive dependency*), yaitu ketergantungan atribut non-key terhadap atribut non-key lainnya.</p>
            <div class="note-box">
              <strong>Penjelasan 3NF:</strong> Informasi dokumen kwitansi (<code>ID Kwitansi</code>, <code>No. Kwitansi</code>, <code>Tanggal Kwitansi</code>) dipisahkan ke tabel <code>Kwitansi</code> yang merujuk ke <code>ID Pembayaran</code>, sehingga setiap kode pembayaran (<code>PB001</code>–<code>PB010</code>) dan kwitansi (<code>K001</code>–<code>K010</code> / <code>KW001</code>–<code>KW010</code>) berdiri sendiri tanpa duplikasi.
            </div>
            <p>Contoh tabel sebelum 3NF (10 baris):</p>
            ${renderTable(['ID Pembayaran', 'ID Penjualan', 'Tanggal Pembayaran', 'Metode', 'Jumlah Bayar', 'No. Kwitansi', 'Tanggal Kwitansi'], nf3Sebelum)}
            <p>Setelah dilakukan 3NF, tabel dibagi menjadi:</p>
            <p><strong>Tabel Data Pembayaran</strong> (10 baris):</p>
            ${renderTable(['ID Pembayaran', 'ID Penjualan', 'Tanggal Pembayaran', 'Metode Pembayaran', 'Jumlah Bayar'], nf3Pembayaran)}
            <p><strong>Tabel Kwitansi</strong> (10 baris):</p>
            ${renderTable(['ID Kwitansi', 'ID Pembayaran', 'No. Kwitansi', 'Tanggal Kwitansi'], nf3Kwitansi)}
            <p>Setelah dilakukan 3NF, data pembayaran dan kwitansi dipisahkan sehingga setiap data memiliki struktur yang lebih teratur dan memudahkan pencarian maupun pengelolaan informasi.</p>

            <h3>5.5 Hasil Normalisasi</h3>
            <p>Berdasarkan proses normalisasi dari 1NF, 2NF, hingga 3NF, database AMBATUCAR memiliki struktur tabel yang lebih terorganisir dan saling berhubungan.</p>
            <p>Hasil normalisasi pada sistem AMBATUCAR terdiri dari delapan tabel utama, yaitu:</p>
            ${renderTable(['No.', 'Nama Tabel', 'Fungsi'], tabelUtama)}
            <p>Dengan adanya normalisasi, data pada database AMBATUCAR menjadi lebih terstruktur, mengurangi pengulangan data, serta mempermudah pengelolaan informasi dan transaksi showroom.</p>
          </div>
        `;
      }
    }

    render();
  </script>
</body>
</html>
](https://github.com/wiryasyahputra/ambatucarrr/blob/main/ambatucar.html)
