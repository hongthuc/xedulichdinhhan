<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Xe du lịch Đình Hân | Thuê xe tự lái & có tài xế Đà Nẵng - xedulichdinhhan.com</title>
  <meta name="description" content="Xe du lịch Đình Hân Đà Nẵng - Chuyên cho thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, thuê xe có tài xế 4-29 chỗ, Limousine, đưa đón sân bay Đà Nẵng, Hội An, Bà Nà, Huế. Hotline: 0905.683.316" />

  <!-- Thumbnail logo khi chia sẻ đường link website lên Zalo, Facebook, Messenger -->
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1nMgDUmQuz7gi3QR2hd0rDD3HQ0ATa7_g&sz=w256" />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://xedulichdinhhan.com/" />
  <meta property="og:title" content="Xe du lịch Đình Hân - Thuê xe tự lái & Du lịch Đà Nẵng" />
  <meta property="og:description" content="Cho thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, xe có tài xế 4-29 chỗ & Limousine uy tín tại Đà Nẵng. Hotline: 0905.683.316" />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1nMgDUmQuz7gi3QR2hd0rDD3HQ0ATa7_g&sz=w1000" />
  <meta property="og:image:alt" content="Logo Xe du lịch Đình Hân" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1nMgDUmQuz7gi3QR2hd0rDD3HQ0ATa7_g&sz=w1000" />

  <!-- Google Font: Inter chuẩn giao diện hiện đại, gọn chữ tiếng Việt -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Font Awesome cho icon danh mục, xe và nút liên hệ -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              DEFAULT: '#0B3D6B', // Xanh navy đậm đồng bộ nhận diện logo Xe du lịch
              dark: '#072A4B',
              light: '#145896',
              soft: '#EEF5FC',
              accent: '#E07A00', // Vàng cam nổi bật
              sale: '#D26E4B',   // Màu badge giảm giá chuẩn Flatsome
              price: '#C81E1E',  // Màu giá khuyến mãi nổi bật
            }
          }
        }
      }
    }
  </script>

  <style>
    /* Thiết lập cơ bản chống tràn viền ngang và chống lệch sang phải trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      color: #1e293b;
      background-color: #ffffff;
      scroll-behavior: smooth;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình máy tính */
    .flatsome-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }

    @media (min-width: 1024px) {
      .flatsome-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* Banner tự trượt: Mobile chuẩn tỷ lệ 300x250, Desktop chuẩn tỷ lệ 1920x1000 */
    .hero-slider-frame {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
      border-radius: 10px;
    }

    @media (min-width: 768px) {
      .hero-slider-frame {
        aspect-ratio: 1920 / 1000;
        max-height: 78vh;
        border-radius: 12px;
      }
    }

    .hero-slide {
      position: absolute;
      inset: 0;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.65s ease-in-out, visibility 0.65s ease-in-out;
    }

    .hero-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 10;
    }

    /* Menu dropdown chuẩn Flatsome trên máy tính */
    .nav-item {
      position: relative;
    }

    .nav-dropdown {
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 245px;
      background: #ffffff;
      border: 1px solid #e2e8f0;
      border-top: 2px solid #0B3D6B;
      border-radius: 0 0 8px 8px;
      box-shadow: 0 12px 28px rgba(15, 23, 42, 0.12);
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
      z-index: 60;
      padding: 6px 0;
    }

    .nav-item:hover .nav-dropdown,
    .nav-item:focus-within .nav-dropdown {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* Tiêu đề danh mục chuẩn Flatsome: nhỏ gọn, gạch chân thanh lịch */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #e2e8f0;
      padding-bottom: 8px;
      margin-bottom: 14px;
      gap: 8px;
    }

    .flatsome-section-title h2 {
      position: relative;
      font-size: 14px;
      font-weight: 700;
      text-transform: uppercase;
      color: #0B3D6B;
      letter-spacing: 0.02em;
      margin: 0;
      padding-bottom: 2px;
    }

    @media (min-width: 768px) {
      .flatsome-section-title h2 {
        font-size: 16px;
      }
    }

    .flatsome-section-title h2::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: -10px;
      width: 100%;
      height: 2px;
      background-color: #0B3D6B;
    }

    /* Card sản phẩm chuẩn Flatsome */
    .flatsome-product-card {
      background: #ffffff;
      border: 1px solid #edf2f7;
      border-radius: 8px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: transform 0.22s ease, box-shadow 0.22s ease, border-color 0.22s ease;
    }

    .flatsome-product-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 20px rgba(11, 61, 107, 0.09);
      border-color: #cbd5e1;
    }

    .flatsome-product-card:hover .product-img {
      transform: scale(1.04);
    }

    .product-img {
      transition: transform 0.35s ease;
    }

    /* Badge giảm giá % góc trái trên chuẩn Flatsome */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 5;
      background-color: #D26E4B;
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      width: 36px;
      height: 36px;
      border-radius: 9999px;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.16);
      line-height: 1;
    }

    @media (min-width: 640px) {
      .flatsome-sale-badge {
        width: 40px;
        height: 40px;
        font-size: 12px;
      }
    }

    /* Nút liên hệ nổi Zalo, Facebook, Hotline */
    .floating-contact {
      position: fixed;
      right: 12px;
      bottom: 16px;
      z-index: 50;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    @media (min-width: 768px) {
      .floating-contact {
        right: 20px;
        bottom: 24px;
        gap: 12px;
      }
    }

    .contact-fab {
      width: 44px;
      height: 44px;
      border-radius: 9999px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #ffffff;
      box-shadow: 0 4px 14px rgba(15, 23, 42, 0.25);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
      position: relative;
      text-decoration: none;
    }

    @media (min-width: 768px) {
      .contact-fab {
        width: 48px;
        height: 48px;
      }
    }

    .contact-fab:hover {
      transform: scale(1.08);
    }

    @keyframes pulseRing {
      0% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0.55); }
      70% { box-shadow: 0 0 0 11px rgba(220, 38, 38, 0); }
      100% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0); }
    }

    .hotline-pulse {
      animation: pulseRing 2s infinite;
    }

    /* Thanh cuộn ngang ẩn cho thanh danh mục phụ trên điện thoại */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>

<body class="bg-white text-slate-800">

  <!-- ==================== HEADER 2 HÀNG CHUẨN FLATSOME ==================== -->
  <!-- Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (Không để nút gọi ngay để tránh tràn viền) -->
  <!-- Hàng dưới: Danh mục viết liền trên 1 hàng chữ nhỏ trên máy tính, tối ưu đẹp trên điện thoại -->
  <header class="sticky top-0 z-40 bg-white border-b border-slate-200 shadow-sm w-full">

    <!-- HÀNG 1: Logo + Tìm kiếm + Giỏ hàng -->
    <div class="flatsome-container py-2 sm:py-2.5">
      <div class="flex items-center justify-between gap-2 sm:gap-4">

        <!-- Nút mở menu trên điện thoại -->
        <button id="mobile-menu-btn" type="button" aria-label="Mở danh mục"
          class="lg:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-brand hover:bg-brand-soft shrink-0">
          <i class="fa-solid fa-bars text-base"></i>
        </button>

        <!-- Logo chỉnh gọn nhỏ lại -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
          <img
            src="https://drive.google.com/thumbnail?id=1nMgDUmQuz7gi3QR2hd0rDD3HQ0ATa7_g&sz=w400"
            onerror="if(!this.dataset.f){this.dataset.f=1;this.src='https://lh3.googleusercontent.com/d/1nMgDUmQuz7gi3QR2hd0rDD3HQ0ATa7_g';}else{this.src='https://placehold.co/160x52/0B3D6B/FFFFFF?text=DINH+HAN';}"
            alt="Logo Xe du lịch Đình Hân"
            class="h-9 sm:h-11 w-auto max-w-[125px] sm:max-w-[165px] object-contain rounded"
          />
          <div class="hidden xl:flex flex-col leading-tight">
            <span class="text-[13px] font-extrabold text-brand tracking-tight uppercase">Xe du lịch Đình Hân</span>
            <span class="text-[11px] text-slate-500">xedulichdinhhan.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm (Desktop & Mobile) -->
        <div class="flex-1 max-w-xl mx-1 sm:mx-4 min-w-0">
          <form id="search-form" class="relative flex items-center w-full">
            <input
              id="search-input"
              type="text"
              placeholder="Tìm tên xe (Vios, Carnival, VF5, 16 chỗ...)"
              class="w-full h-9 sm:h-10 pl-3 pr-9 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand focus:bg-white transition"
            />
            <button type="submit" aria-label="Tìm kiếm xe"
              class="absolute right-1 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-brand text-white flex items-center justify-center hover:bg-brand-dark transition">
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </form>
        </div>

        <!-- Giỏ hàng (Danh sách xe đã chọn) -->
        <button id="cart-open-btn" type="button"
          class="flex items-center gap-1.5 sm:gap-2 px-2.5 sm:px-3.5 h-9 sm:h-10 rounded-full border border-brand/25 bg-brand-soft text-brand hover:bg-brand hover:text-white transition shrink-0">
          <i class="fa-solid fa-cart-shopping text-sm"></i>
          <span class="hidden sm:inline text-xs font-semibold whitespace-nowrap">Giỏ đặt xe</span>
          <span id="cart-count" class="min-w-[20px] h-5 px-1.5 rounded-full bg-brand-accent text-white text-[11px] font-bold flex items-center justify-center">0</span>
        </button>

      </div>
    </div>

    <!-- HÀNG 2: Thanh danh mục trên máy tính (1 hàng gọn gàng, không xuống dòng tên danh mục) -->
    <nav class="hidden lg:block bg-brand text-white border-t border-brand-dark/30">
      <div class="flatsome-container">
        <ul class="flex items-center justify-center flex-wrap gap-x-1 xl:gap-x-3 py-0.5 text-[12px] xl:text-[12.5px] font-semibold uppercase tracking-wide">

          <li>
            <a href="#trang-chu" class="block px-2.5 py-2.5 whitespace-nowrap hover:text-amber-300 transition">Trang chủ</a>
          </li>

          <li>
            <a href="#gioi-thieu" class="block px-2.5 py-2.5 whitespace-nowrap hover:text-amber-300 transition">Giới thiệu</a>
          </li>

          <!-- Dropdown: Thuê xe tự lái -->
          <li class="nav-item">
            <a href="#thue-xe-4-cho" class="flex items-center gap-1 px-2.5 py-2.5 whitespace-nowrap hover:text-amber-300 transition">
              <span>Thuê xe tự lái</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown normal-case font-medium text-[13px] text-slate-700">
              <a href="#thue-xe-4-cho" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe 4 chỗ tự lái</a>
              <a href="#thue-xe-5-cho" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe 5 chỗ tự lái</a>
              <a href="#thue-xe-7-cho" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe 7 chỗ tự lái</a>
              <a href="#thue-xe-dien" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe điện (VinFast VF5, VF6, VF7...)</a>
              <a href="#bo-loc-hop-so" onclick="filterTransmission('all')" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe số sàn / Số tự động</a>
            </div>
          </li>

          <!-- Dropdown: Thuê xe có tài xế -->
          <li class="nav-item">
            <a href="#thue-xe-co-tai" class="flex items-center gap-1 px-2.5 py-2.5 whitespace-nowrap hover:text-amber-300 transition">
              <span>Thuê xe có tài xế</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown normal-case font-medium text-[13px] text-slate-700">
              <a href="#thue-xe-co-tai" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe 4 chỗ có tài</a>
              <a href="#thue-xe-co-tai" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe 7 chỗ có tài</a>
              <a href="#thue-xe-co-tai" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe 16 chỗ</a>
              <a href="#thue-xe-co-tai" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe 29 chỗ</a>
              <a href="#thue-xe-co-tai" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe Limousine cao cấp</a>
            </div>
          </li>

          <!-- Dropdown: Dịch vụ & Tuyến điểm -->
          <li class="nav-item">
            <a href="#dich-vu-tuyen-diem" class="flex items-center gap-1 px-2.5 py-2.5 whitespace-nowrap hover:text-amber-300 transition">
              <span>Dịch vụ &amp; Tuyến điểm</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown normal-case font-medium text-[13px] text-slate-700">
              <a href="#dich-vu-tuyen-diem" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand whitespace-nowrap">Đưa đón sân bay Đà Nẵng</a>
              <a href="#dich-vu-tuyen-diem" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe đi Hội An – Cù Lao Chàm</a>
              <a href="#dich-vu-tuyen-diem" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
              <a href="#dich-vu-tuyen-diem" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe đi Huế – Lăng Cô</a>
              <a href="#dich-vu-tuyen-diem" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe cưới hỏi / Sự kiện</a>
              <a href="#dich-vu-tuyen-diem" class="block px-4 py-2 hover:bg-brand-soft hover:text-brand whitespace-nowrap">Thuê xe theo tháng</a>
            </div>
          </li>

          <li>
            <a href="#bang-gia" class="block px-2.5 py-2.5 whitespace-nowrap hover:text-amber-300 transition">Bảng giá</a>
          </li>

          <li>
            <a href="#tin-tuc" class="block px-2.5 py-2.5 whitespace-nowrap hover:text-amber-300 transition">Tin tức</a>
          </li>

          <li>
            <a href="#lien-he" class="block px-2.5 py-2.5 whitespace-nowrap hover:text-amber-300 transition">Liên hệ</a>
          </li>

        </ul>
      </div>
    </nav>

    <!-- Thanh danh mục cuộn ngang gọn đẹp trên điện thoại -->
    <div class="lg:hidden bg-brand text-white border-t border-brand-dark/20">
      <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar px-2.5 py-2 text-[11.5px] font-semibold">
        <a href="#thue-xe-4-cho" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded-full bg-white/15 hover:bg-white/25">Xe 4 chỗ</a>
        <a href="#thue-xe-5-cho" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded-full bg-white/15 hover:bg-white/25">Xe 5 chỗ</a>
        <a href="#thue-xe-7-cho" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded-full bg-white/15 hover:bg-white/25">Xe 7 chỗ</a>
        <a href="#thue-xe-dien" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded-full bg-white/15 hover:bg-white/25">Xe điện VinFast</a>
        <a href="#thue-xe-co-tai" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded-full bg-white/15 hover:bg-white/25">Xe có tài xế</a>
        <a href="#dich-vu-tuyen-diem" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded-full bg-white/15 hover:bg-white/25">Dịch vụ &amp; Tuyến</a>
        <a href="#bang-gia" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded-full bg-white/15 hover:bg-white/25">Bảng giá</a>
        <a href="#tin-tuc" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded-full bg-white/15 hover:bg-white/25">Tin tức</a>
        <a href="#lien-he" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded-full bg-white/15 hover:bg-white/25">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ==================== DRAWER MENU TRÊN ĐIỆN THOẠI ==================== -->
  <div id="mobile-drawer-overlay" class="fixed inset-0 bg-slate-900/50 z-50 hidden transition-opacity"></div>
  <aside id="mobile-drawer" class="fixed top-0 left-0 bottom-0 w-[82%] max-w-[310px] bg-white z-50 transform -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
    <div class="flex items-center justify-between px-4 py-3 bg-brand text-white">
      <span class="text-sm font-bold uppercase tracking-wide">Danh mục Xe Đình Hân</span>
      <button id="mobile-drawer-close" type="button" aria-label="Đóng menu" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>
    <div class="flex-1 overflow-y-auto p-3 space-y-1 text-sm">
      <a href="#trang-chu" class="mobile-nav-link block px-3 py-2 rounded-lg font-semibold text-brand bg-brand-soft">Trang chủ</a>
      <a href="#gioi-thieu" class="mobile-nav-link block px-3 py-2 rounded-lg font-medium text-slate-700 hover:bg-slate-100">Giới thiệu</a>

      <div class="pt-1">
        <div class="px-3 py-1.5 text-xs font-bold uppercase text-brand">Thuê xe tự lái</div>
        <div class="pl-3 space-y-0.5 border-l-2 border-brand/20 ml-3 text-[13px]">
          <a href="#thue-xe-4-cho" class="mobile-nav-link block px-3 py-1.5 text-slate-700 hover:text-brand">Thuê xe 4 chỗ tự lái</a>
          <a href="#thue-xe-5-cho" class="mobile-nav-link block px-3 py-1.5 text-slate-700 hover:text-brand">Thuê xe 5 chỗ tự lái</a>
          <a href="#thue-xe-7-cho" class="mobile-nav-link block px-3 py-1.5 text-slate-700 hover:text-brand">Thuê xe 7 chỗ tự lái</a>
          <a href="#thue-xe-dien" class="mobile-nav-link block px-3 py-1.5 text-slate-700 hover:text-brand">Thuê xe điện (VinFast VF5, VF6, VF7...)</a>
          <a href="#bo-loc-hop-so" class="mobile-nav-link block px-3 py-1.5 text-slate-700 hover:text-brand">Thuê xe số sàn / Số tự động</a>
        </div>
      </div>

      <div class="pt-1">
        <div class="px-3 py-1.5 text-xs font-bold uppercase text-brand">Thuê xe có tài xế</div>
        <div class="pl-3 space-y-0.5 border-l-2 border-brand/20 ml-3 text-[13px]">
          <a href="#thue-xe-co-tai" class="mobile-nav-link block px-3 py-1.5 text-slate-700 hover:text-brand">Thuê xe 4 chỗ có tài</a>
          <a href="#thue-xe-co-tai" class="mobile-nav-link block px-3 py-1.5 text-slate-700 hover:text-brand">Thuê xe 7 chỗ có tài</a>
          <a href="#thue-xe-co-tai" class="mobile-nav-link block px-3 py-1.5 text-slate-700 hover:text-brand">Thuê xe 16 chỗ</a>
          <a href="#thue-xe-co-tai" class="mobile-nav-link block px-3 py-1.5 text-slate-700 hover:text-brand">Thuê xe 29 chỗ</a>
          <a href="#thue-xe-co-tai" class="mobile-nav-link block px-3 py-1.5 text-slate-700 hover:text-brand">Thuê xe Limousine cao cấp</a>
        </div>
      </div>

      <div class="pt-1">
        <div class="px-3 py-1.5 text-xs font-bold uppercase text-brand">Dịch vụ &amp; Tuyến điểm</div>
        <div class="pl-3 space-y-0.5 border-l-2 border-brand/20 ml-3 text-[13px]">
          <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block px-3 py-1.5 text-slate-700 hover:text-brand">Đưa đón sân bay Đà Nẵng</a>
          <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block px-3 py-1.5 text-slate-700 hover:text-brand">Thuê xe đi Hội An – Cù Lao Chàm</a>
          <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block px-3 py-1.5 text-slate-700 hover:text-brand">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
          <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block px-3 py-1.5 text-slate-700 hover:text-brand">Thuê xe đi Huế – Lăng Cô</a>
          <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block px-3 py-1.5 text-slate-700 hover:text-brand">Thuê xe cưới hỏi / Sự kiện</a>
          <a href="#dich-vu-tuyen-diem" class="mobile-nav-link block px-3 py-1.5 text-slate-700 hover:text-brand">Thuê xe theo tháng</a>
        </div>
      </div>

      <a href="#bang-gia" class="mobile-nav-link block px-3 py-2 rounded-lg font-medium text-slate-700 hover:bg-slate-100">Bảng giá</a>
      <a href="#tin-tuc" class="mobile-nav-link block px-3 py-2 rounded-lg font-medium text-slate-700 hover:bg-slate-100">Tin tức</a>
      <a href="#lien-he" class="mobile-nav-link block px-3 py-2 rounded-lg font-medium text-slate-700 hover:bg-slate-100">Liên hệ</a>
    </div>
    <div class="p-3 border-t border-slate-200 bg-slate-50 text-xs text-slate-600">
      <p class="font-semibold text-brand">Hotline: 0905.683.316</p>
      <p>Địa chỉ: TP. Đà Nẵng</p>
    </div>
  </aside>

  <!-- ==================== MAIN CONTENT ==================== -->
  <main id="trang-chu" class="w-full">

    <!-- ==================== BANNER TỰ TRƯỢT 2 ẢNH (3 GIÂY) ==================== -->
    <!-- Kích thước máy tính: 1920x1000 px | Kích thước điện thoại: 300x250 px -->
    <!-- Hình ảnh và chữ nằm trọn bên trong, cách xa viền, không bị thiếu chữ -->
    <section class="flatsome-container pt-3 pb-4 sm:pt-4 sm:pb-6">
      <div id="hero-slider" class="hero-slider-frame bg-brand shadow-md select-none">

        <!-- SLIDE 1: Thuê xe tự lái & Xe điện VinFast Đà Nẵng -->
        <div class="hero-slide active" data-slide="0">
          <!-- Nền gradient đồng bộ màu logo + hình nền mờ chiều sâu -->
          <div class="absolute inset-0 bg-gradient-to-r from-[#072644] via-[#0B3D6B] to-[#125692]"></div>
          <!-- Chi tiết trang trí nhẹ không gây rối -->
          <div class="absolute -right-24 -top-24 w-72 h-72 md:w-[520px] md:h-[520px] rounded-full bg-white/5 pointer-events-none"></div>
          <div class="absolute right-8 bottom-6 w-40 h-40 md:w-80 md:h-80 rounded-full bg-amber-400/10 blur-2xl pointer-events-none"></div>

          <!-- Nội dung nằm trong vùng an toàn cách xa 4 viền -->
          <div class="relative z-10 w-full h-full flex items-center px-6 py-5 sm:px-12 md:px-16 lg:px-24">
            <div class="grid grid-cols-12 items-center gap-3 md:gap-8 w-full">
              <!-- Khối chữ bên trái -->
              <div class="col-span-7 md:col-span-7 text-white space-y-1.5 sm:space-y-3 md:space-y-4">
                <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-amber-300">
                  XE DU LỊCH ĐÌNH HÂN • ĐÀ NẴNG
                </p>
                <h1 class="text-[16px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight">
                  Thuê Xe Tự Lái &amp; Xe Điện VinFast Đời Mới
                </h1>
                <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-slate-200 leading-snug max-w-xl">
                  Giao xe tận nơi sân bay &amp; khách sạn Đà Nẵng. Thủ tục nhanh gọn, xe sạch đẹp từ 4 – 5 – 7 chỗ.
                </p>
                <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                  <a href="#thue-xe-4-cho" class="inline-flex items-center gap-1.5 px-3 py-1.5 sm:px-5 sm:py-2.5 rounded-lg bg-brand-accent hover:bg-amber-600 text-white text-[11px] sm:text-sm font-bold shadow transition">
                    <span>Xem dòng xe</span>
                    <i class="fa-solid fa-arrow-right text-[10px]"></i>
                  </a>
                  <a href="#form-bao-gia" class="inline-flex items-center px-3 py-1.5 sm:px-5 sm:py-2.5 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/30 text-[11px] sm:text-sm font-semibold transition">
                    Nhận báo giá
                  </a>
                </div>
              </div>

              <!-- Khối hình ảnh xe nằm gọn trong khung banner bên phải -->
              <div class="col-span-5 md:col-span-5 flex items-center justify-center">
                <div class="w-full max-w-[140px] sm:max-w-[260px] md:max-w-[440px] lg:max-w-[540px] aspect-[4/3] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-white/10">
                  <img
                    src="https://drive.google.com/thumbnail?id=1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T&sz=w1000"
                    onerror="if(!this.dataset.f){this.dataset.f=1;this.src='https://lh3.googleusercontent.com/d/1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T';}else{this.src='https://placehold.co/600x450/0B3D6B/FFFFFF?text=KIA+CARNIVAL';}"
                    alt="Thuê xe tự lái Đà Nẵng - Xe du lịch Đình Hân"
                    class="w-full h-full object-cover"
                  />
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- SLIDE 2: Thuê xe có tài xế, Đưa đón sân bay & Tour Đà Nẵng - Hội An - Bà Nà - Huế -->
        <div class="hero-slide" data-slide="1">
          <div class="absolute inset-0 bg-gradient-to-r from-[#092C4E] via-[#0F497E] to-[#0B3D6B]"></div>
          <div class="absolute -left-20 -bottom-24 w-72 h-72 md:w-[460px] md:h-[460px] rounded-full bg-white/5 pointer-events-none"></div>
          <div class="absolute right-12 top-6 w-40 h-40 md:w-72 md:h-72 rounded-full bg-sky-300/10 blur-2xl pointer-events-none"></div>

          <!-- Nội dung nằm gọn trong vùng an toàn cách xa viền -->
          <div class="relative z-10 w-full h-full flex items-center px-6 py-5 sm:px-12 md:px-16 lg:px-24">
            <div class="grid grid-cols-12 items-center gap-3 md:gap-8 w-full">
              <!-- Khối chữ bên trái -->
              <div class="col-span-7 md:col-span-7 text-white space-y-1.5 sm:space-y-3 md:space-y-4">
                <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-amber-300">
                  DỊCH VỤ XE DU LỊCH TRỌN GÓI
                </p>
                <h2 class="text-[16px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight">
                  Xe Có Tài 4 – 29 Chỗ &amp; Limousine Cao Cấp
                </h2>
                <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-slate-200 leading-snug max-w-xl">
                  Đưa đón sân bay Đà Nẵng, tour Hội An, Bà Nà Hills, Huế, xe cưới hỏi &amp; hợp đồng tháng giá tốt.
                </p>
                <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                  <a href="#thue-xe-co-tai" class="inline-flex items-center gap-1.5 px-3 py-1.5 sm:px-5 sm:py-2.5 rounded-lg bg-brand-accent hover:bg-amber-600 text-white text-[11px] sm:text-sm font-bold shadow transition">
                    <span>Đặt xe có tài</span>
                    <i class="fa-solid fa-arrow-right text-[10px]"></i>
                  </a>
                  <a href="#bang-gia" class="inline-flex items-center px-3 py-1.5 sm:px-5 sm:py-2.5 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/30 text-[11px] sm:text-sm font-semibold transition">
                    Xem bảng giá
                  </a>
                </div>
              </div>

              <!-- Khối hình ảnh xe nằm gọn trong banner bên phải -->
              <div class="col-span-5 md:col-span-5 flex items-center justify-center">
                <div class="w-full max-w-[140px] sm:max-w-[260px] md:max-w-[440px] lg:max-w-[540px] aspect-[4/3] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-white/10">
                  <img
                    src="https://drive.google.com/thumbnail?id=1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG&sz=w1000"
                    onerror="if(!this.dataset.f){this.dataset.f=1;this.src='https://lh3.googleusercontent.com/d/1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG';}else{this.src='https://placehold.co/600x450/0B3D6B/FFFFFF?text=LIMOUSINE+VIP';}"
                    alt="Thuê xe Limousine và xe du lịch có tài Đà Nẵng"
                    class="w-full h-full object-cover"
                  />
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Nút chuyển slide trái / phải tinh gọn -->
        <button id="slide-prev" type="button" aria-label="Banner trước"
          class="hidden sm:flex absolute left-3 top-1/2 -translate-y-1/2 z-20 w-9 h-9 rounded-full bg-black/25 hover:bg-black/45 text-white items-center justify-center transition">
          <i class="fa-solid fa-chevron-left text-xs"></i>
        </button>
        <button id="slide-next" type="button" aria-label="Banner tiếp theo"
          class="hidden sm:flex absolute right-3 top-1/2 -translate-y-1/2 z-20 w-9 h-9 rounded-full bg-black/25 hover:bg-black/45 text-white items-center justify-center transition">
          <i class="fa-solid fa-chevron-right text-xs"></i>
        </button>

        <!-- Dấu chấm chỉ báo slide -->
        <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" class="slider-dot w-6 h-1.5 rounded-full bg-amber-400 transition-all" data-index="0" aria-label="Slide 1"></button>
          <button type="button" class="slider-dot w-2.5 h-1.5 rounded-full bg-white/50 transition-all" data-index="1" aria-label="Slide 2"></button>
        </div>
      </div>
    </section>

    <!-- ==================== THÔNG BÁO KẾT QUẢ TÌM KIẾM (ẨN MẶC ĐỊNH) ==================== -->
    <section id="search-results-section" class="flatsome-container hidden pb-6">
      <div class="bg-brand-soft border border-brand/15 rounded-xl p-4">
        <div class="flex items-center justify-between gap-2 mb-3">
          <h2 id="search-results-title" class="text-sm sm:text-base font-bold text-brand">Kết quả tìm kiếm</h2>
          <button id="clear-search-btn" type="button" class="text-xs font-semibold text-brand hover:underline">
            Xóa bộ lọc
          </button>
        </div>
        <div id="search-results-grid" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- ==================== GIỚI THIỆU NGẮN GỌN CHUẨN UX BUILDER ==================== -->
    <section id="gioi-thieu" class="flatsome-container pb-6 sm:pb-8">
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4">
        <div class="flex items-center gap-2.5 sm:gap-3 p-3 sm:p-4 rounded-xl bg-slate-50 border border-slate-200/80">
          <div class="w-9 h-9 sm:w-11 sm:h-11 rounded-lg bg-brand text-white flex items-center justify-center shrink-0">
            <i class="fa-solid fa-car-side text-sm sm:text-lg"></i>
          </div>
          <div class="min-w-0">
            <h3 class="text-xs sm:text-sm font-bold text-slate-800 leading-tight">100% Xe Đời Mới</h3>
            <p class="text-[11px] sm:text-xs text-slate-500 mt-0.5">Bảo dưỡng định kỳ, sạch đẹp</p>
          </div>
        </div>
        <div class="flex items-center gap-2.5 sm:gap-3 p-3 sm:p-4 rounded-xl bg-slate-50 border border-slate-200/80">
          <div class="w-9 h-9 sm:w-11 sm:h-11 rounded-lg bg-brand text-white flex items-center justify-center shrink-0">
            <i class="fa-solid fa-plane-arrival text-sm sm:text-lg"></i>
          </div>
          <div class="min-w-0">
            <h3 class="text-xs sm:text-sm font-bold text-slate-800 leading-tight">Giao Xe Tận Nơi</h3>
            <p class="text-[11px] sm:text-xs text-slate-500 mt-0.5">Sân bay &amp; khách sạn Đà Nẵng</p>
          </div>
        </div>
        <div class="flex items-center gap-2.5 sm:gap-3 p-3 sm:p-4 rounded-xl bg-slate-50 border border-slate-200/80">
          <div class="w-9 h-9 sm:w-11 sm:h-11 rounded-lg bg-brand text-white flex items-center justify-center shrink-0">
            <i class="fa-solid fa-file-signature text-sm sm:text-lg"></i>
          </div>
          <div class="min-w-0">
            <h3 class="text-xs sm:text-sm font-bold text-slate-800 leading-tight">Thủ Tục Đơn Giản</h3>
            <p class="text-[11px] sm:text-xs text-slate-500 mt-0.5">Nhận xe nhanh trong 5 phút</p>
          </div>
        </div>
        <div class="flex items-center gap-2.5 sm:gap-3 p-3 sm:p-4 rounded-xl bg-slate-50 border border-slate-200/80">
          <div class="w-9 h-9 sm:w-11 sm:h-11 rounded-lg bg-brand text-white flex items-center justify-center shrink-0">
            <i class="fa-solid fa-headset text-sm sm:text-lg"></i>
          </div>
          <div class="min-w-0">
            <h3 class="text-xs sm:text-sm font-bold text-slate-800 leading-tight">Hỗ Trợ 24/7</h3>
            <p class="text-[11px] sm:text-xs text-slate-500 mt-0.5">Tư vấn nhiệt tình: 0905.683.316</p>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== BỘ LỌC NHANH SỐ TỰ ĐỘNG / SỐ SÀN (THUÊ XE TỰ LÁI) ==================== -->
    <section id="bo-loc-hop-so" class="flatsome-container pb-4">
      <div class="flex flex-wrap items-center justify-between gap-2 px-3 py-2.5 bg-slate-50 border border-slate-200 rounded-xl">
        <span class="text-xs sm:text-sm font-bold text-brand">Lọc nhanh xe tự lái theo hộp số:</span>
        <div class="flex flex-wrap items-center gap-1.5 sm:gap-2">
          <button type="button" onclick="filterTransmission('all')" data-trans="all"
            class="trans-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand text-white transition">Tất cả xe tự lái</button>
          <button type="button" onclick="filterTransmission('AT')" data-trans="AT"
            class="trans-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-white border border-slate-300 text-slate-700 hover:border-brand hover:text-brand transition">Số tự động (AT)</button>
          <button type="button" onclick="filterTransmission('EV')" data-trans="EV"
            class="trans-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-white border border-slate-300 text-slate-700 hover:border-brand hover:text-brand transition">Xe điện VinFast</button>
          <button type="button" onclick="filterTransmission('MT')" data-trans="MT"
            class="trans-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-white border border-slate-300 text-slate-700 hover:border-brand hover:text-brand transition">Có hỗ trợ số sàn (MT)</button>
        </div>
      </div>
    </section>

    <!-- ==================== DANH MỤC 1: THUÊ XE 4 CHỖ TỰ LÁI ==================== -->
    <section id="thue-xe-4-cho" class="flatsome-container py-4 sm:py-6">
      <div class="flatsome-section-title">
        <h2>Thuê xe 4 chỗ tự lái</h2>
        <a href="#form-bao-gia" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap">Đặt xe nhanh &rsaquo;</a>
      </div>
      <div id="grid-4-cho" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
    </section>

    <!-- ==================== DANH MỤC 2: THUÊ XE 5 CHỖ TỰ LÁI ==================== -->
    <section id="thue-xe-5-cho" class="flatsome-container py-4 sm:py-6">
      <div class="flatsome-section-title">
        <h2>Thuê xe 5 chỗ tự lái</h2>
        <a href="#form-bao-gia" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap">Đặt xe nhanh &rsaquo;</a>
      </div>
      <div id="grid-5-cho" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
    </section>

    <!-- ==================== DANH MỤC 3: THUÊ XE 7 CHỖ TỰ LÁI ==================== -->
    <section id="thue-xe-7-cho" class="flatsome-container py-4 sm:py-6">
      <div class="flatsome-section-title">
        <h2>Thuê xe 7 chỗ tự lái</h2>
        <a href="#form-bao-gia" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap">Đặt xe nhanh &rsaquo;</a>
      </div>
      <div id="grid-7-cho" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
    </section>

    <!-- ==================== DANH MỤC 4: THUÊ XE ĐIỆN VINFAST ==================== -->
    <section id="thue-xe-dien" class="flatsome-container py-4 sm:py-6">
      <div class="flatsome-section-title">
        <h2>Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</h2>
        <a href="#form-bao-gia" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap">Đặt xe nhanh &rsaquo;</a>
      </div>
      <div id="grid-xe-dien" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
    </section>

    <!-- ==================== DANH MỤC 5: THUÊ XE CÓ TÀI XẾ ==================== -->
    <section id="thue-xe-co-tai" class="bg-slate-50 py-6 sm:py-8 my-2 border-y border-slate-200/70">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2>Thuê xe có tài xế</h2>
          <a href="#form-bao-gia" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap">Nhận báo giá &rsaquo;</a>
        </div>
        <div id="grid-co-tai" class="grid grid-cols-2 md:grid-cols-5 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- ==================== DANH MỤC 6: DỊCH VỤ & TUYẾN ĐIỂM ==================== -->
    <section id="dich-vu-tuyen-diem" class="flatsome-container py-5 sm:py-7">
      <div class="flatsome-section-title">
        <h2>Dịch vụ &amp; Tuyến điểm</h2>
        <a href="#form-bao-gia" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap">Tư vấn lịch trình &rsaquo;</a>
      </div>
      <div id="grid-dich-vu" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-2.5 sm:gap-4"></div>
    </section>

    <!-- ==================== BẢNG GIÁ THAM KHẢO CHUẨN FLATSOME ==================== -->
    <section id="bang-gia" class="bg-slate-50 py-6 sm:py-8 border-y border-slate-200/70">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2>Bảng giá tham khảo tại Đà Nẵng</h2>
          <span class="text-xs text-slate-500 hidden sm:inline">Giá ưu đãi khi đặt sớm</span>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-4 sm:gap-6">
          <!-- Bảng 1: Thuê xe tự lái -->
          <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm">
            <div class="px-4 py-3 bg-brand text-white text-xs sm:text-sm font-bold uppercase">
              Bảng giá thuê xe tự lái theo ngày (24h)
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-left text-xs sm:text-sm border-collapse">
                <thead>
                  <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                    <th class="py-2.5 px-3 font-semibold">Phân khúc xe</th>
                    <th class="py-2.5 px-3 font-semibold">Dòng xe tiêu biểu</th>
                    <th class="py-2.5 px-3 font-semibold text-right">Giá từ</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-100">
                  <tr>
                    <td class="py-2.5 px-3 font-medium">Xe 4 chỗ tự lái</td>
                    <td class="py-2.5 px-3 text-slate-600">Vios, Cerato, Mazda 3, Elantra</td>
                    <td class="py-2.5 px-3 text-right font-bold text-brand-price whitespace-nowrap">700.000đ</td>
                  </tr>
                  <tr>
                    <td class="py-2.5 px-3 font-medium">Xe 5 chỗ gầm cao</td>
                    <td class="py-2.5 px-3 text-slate-600">Sonet, CX-3, CX-5, Peugeot 3008</td>
                    <td class="py-2.5 px-3 text-right font-bold text-brand-price whitespace-nowrap">850.000đ</td>
                  </tr>
                  <tr>
                    <td class="py-2.5 px-3 font-medium">Xe 7 chỗ gia đình</td>
                    <td class="py-2.5 px-3 text-slate-600">Xpander, Sorento, Sedona, Carnival</td>
                    <td class="py-2.5 px-3 text-right font-bold text-brand-price whitespace-nowrap">900.000đ</td>
                  </tr>
                  <tr>
                    <td class="py-2.5 px-3 font-medium">Xe điện VinFast</td>
                    <td class="py-2.5 px-3 text-slate-600">VinFast VF5, VF6, VF7, VF8</td>
                    <td class="py-2.5 px-3 text-right font-bold text-brand-price whitespace-nowrap">650.000đ</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <!-- Bảng 2: Thuê xe có tài & Tuyến điểm -->
          <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm">
            <div class="px-4 py-3 bg-brand text-white text-xs sm:text-sm font-bold uppercase">
              Bảng giá xe có tài xế &amp; tuyến du lịch phổ biến
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-left text-xs sm:text-sm border-collapse">
                <thead>
                  <tr class="bg-slate-100 text-slate-700 border-b border-slate-200">
                    <th class="py-2.5 px-3 font-semibold">Tuyến điểm / Dịch vụ</th>
                    <th class="py-2.5 px-3 font-semibold text-right">4 chỗ</th>
                    <th class="py-2.5 px-3 font-semibold text-right">7 chỗ</th>
                    <th class="py-2.5 px-3 font-semibold text-right">16 chỗ</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-100">
                  <tr>
                    <td class="py-2.5 px-3 font-medium">Đưa đón sân bay Đà Nẵng</td>
                    <td class="py-2.5 px-3 text-right font-bold text-brand-price">250k</td>
                    <td class="py-2.5 px-3 text-right font-bold text-brand-price">300k</td>
                    <td class="py-2.5 px-3 text-right font-bold text-brand-price">450k</td>
                  </tr>
                  <tr>
                    <td class="py-2.5 px-3 font-medium">Đà Nẵng – Hội An / Cù Lao Chàm</td>
                    <td class="py-2.5 px-3 text-right font-bold text-brand-price">750k</td>
                    <td class="py-2.5 px-3 text-right font-bold text-brand-price">850k</td>
                    <td class="py-2.5 px-3 text-right font-bold text-brand-price">1.100k</td>
                  </tr>
                  <tr>
                    <td class="py-2.5 px-3 font-medium">Đà Nẵng – Bà Nà Hills / Núi Thần Tài</td>
                    <td class="py-2.5 px-3 text-right font-bold text-brand-price">800k</td>
                    <td class="py-2.5 px-3 text-right font-bold text-brand-price">950k</td>
                    <td class="py-2.5 px-3 text-right font-bold text-brand-price">1.200k</td>
                  </tr>
                  <tr>
                    <td class="py-2.5 px-3 font-medium">Đà Nẵng – Huế / Lăng Cô (1 ngày)</td>
                    <td class="py-2.5 px-3 text-right font-bold text-brand-price">1.550k</td>
                    <td class="py-2.5 px-3 text-right font-bold text-brand-price">1.750k</td>
                    <td class="py-2.5 px-3 text-right font-bold text-brand-price">2.100k</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ ==================== -->
    <section id="form-bao-gia" class="flatsome-container py-6 sm:py-8">
      <div class="bg-brand rounded-2xl p-4 sm:p-7 text-white shadow-md">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 sm:gap-8 items-center">
          <!-- Thông tin tư vấn bên trái -->
          <div class="lg:col-span-5 space-y-3">
            <h2 class="text-lg sm:text-2xl font-extrabold uppercase tracking-tight">
              Đăng Ký Yêu Cầu &amp; Nhận Báo Giá Nhanh
            </h2>
            <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">
              Quý khách chỉ cần để lại thông tin lịch trình hoặc dòng xe mong muốn, đội ngũ <strong>Xe du lịch Đình Hân</strong> sẽ gọi lại báo giá tốt nhất trong vòng 5 phút.
            </p>
            <div class="space-y-2 pt-1 text-xs sm:text-sm">
              <div class="flex items-center gap-2.5">
                <i class="fa-solid fa-phone text-amber-300 w-4"></i>
                <span>Hotline / Zalo: <strong class="text-amber-300">0905.683.316</strong></span>
              </div>
              <div class="flex items-center gap-2.5">
                <i class="fa-solid fa-location-dot text-amber-300 w-4"></i>
                <span>Địa chỉ: Thành phố Đà Nẵng (Giao xe tận nơi)</span>
              </div>
              <div class="flex items-center gap-2.5">
                <i class="fa-solid fa-globe text-amber-300 w-4"></i>
                <span>Website: xedulichdinhhan.com</span>
              </div>
            </div>
          </div>

          <!-- Form nhập yêu cầu bên phải -->
          <div class="lg:col-span-7 bg-white text-slate-800 rounded-xl p-4 sm:p-5 shadow">
            <form id="quote-form" class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label for="q-name" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn"
                  class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand" />
              </div>
              <div>
                <label for="q-phone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                <input id="q-phone" type="tel" required placeholder="VD: 0905.683.316"
                  class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand" />
              </div>
              <div>
                <label for="q-service" class="block text-xs font-semibold text-slate-700 mb-1">Dịch vụ / Dòng xe quan tâm</label>
                <select id="q-service"
                  class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand bg-white">
                  <option value="Thuê xe 4 chỗ tự lái">Thuê xe 4 chỗ tự lái (Vios, Cerato, Mazda 3, Elantra)</option>
                  <option value="Thuê xe 5 chỗ tự lái">Thuê xe 5 chỗ tự lái (Peugeot 3008, CX5, CX-3, Sonet)</option>
                  <option value="Thuê xe 7 chỗ tự lái">Thuê xe 7 chỗ tự lái (Sedona, Xpander, Carnival, Sorento)</option>
                  <option value="Thuê xe điện VinFast">Thuê xe điện VinFast (VF5, VF6, VF7, VF8...)</option>
                  <option value="Thuê xe có tài xế">Thuê xe có tài xế (4 - 7 - 16 - 29 chỗ / Limousine)</option>
                  <option value="Đưa đón sân bay Đà Nẵng">Đưa đón sân bay Đà Nẵng</option>
                  <option value="Thuê xe đi Hội An - Bà Nà - Huế">Thuê xe đi Hội An – Bà Nà – Huế</option>
                  <option value="Thuê xe cưới hỏi / theo tháng">Thuê xe cưới hỏi / Sự kiện / Theo tháng</option>
                </select>
              </div>
              <div>
                <label for="q-date" class="block text-xs font-semibold text-slate-700 mb-1">Ngày dự kiến nhận xe</label>
                <input id="q-date" type="date"
                  class="w-full h-10 px-3 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand" />
              </div>
              <div class="sm:col-span-2">
                <label for="q-note" class="block text-xs font-semibold text-slate-700 mb-1">Lịch trình hoặc ghi chú thêm</label>
                <textarea id="q-note" rows="2" placeholder="Nhập địa điểm nhận xe (Sân bay Đà Nẵng, khách sạn...), số ngày thuê hoặc yêu cầu số tự động/số sàn..."
                  class="w-full p-3 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand"></textarea>
              </div>
              <div class="sm:col-span-2 flex flex-col sm:flex-row sm:items-center justify-between gap-2 pt-1">
                <span class="text-[11px] text-slate-500">Cam kết bảo mật thông tin &amp; báo giá minh bạch.</span>
                <button type="submit"
                  class="px-5 py-2.5 rounded-lg bg-brand-accent hover:bg-amber-600 text-white text-xs sm:text-sm font-bold uppercase tracking-wide shadow transition">
                  Gửi yêu cầu báo giá
                </button>
              </div>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC) ==================== -->
    <section id="tin-tuc" class="flatsome-container py-4 sm:py-6">
      <div class="flatsome-section-title">
        <h2>Tin tức &amp; Cẩm nang du lịch Đà Nẵng</h2>
        <a href="#form-bao-gia" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap">Tư vấn hành trình &rsaquo;</a>
      </div>

      <div class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4">
        <!-- Bài viết 1 -->
        <article class="bg-white border border-slate-200 rounded-xl overflow-hidden flex flex-col hover:shadow-md transition cursor-pointer" onclick="openArticle(0)">
          <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="https://drive.google.com/thumbnail?id=1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs&sz=w600"
              onerror="this.src='https://placehold.co/480x300/0B3D6B/FFFFFF?text=Kinh+Nghiem+Thue+Xe'"
              alt="Kinh nghiệm thuê xe tự lái Đà Nẵng"
              class="w-full h-full object-cover"
            />
          </div>
          <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col">
            <span class="text-[10.5px] text-slate-400 mb-1">Cẩm nang thuê xe</span>
            <h3 class="text-xs sm:text-[13.5px] font-bold text-slate-800 leading-snug mb-1.5">
              Kinh nghiệm thuê xe tự lái nhận ngay tại sân bay Đà Nẵng
            </h3>
            <p class="text-[11px] sm:text-xs text-slate-500 leading-relaxed line-clamp-2 mt-auto">
              Hướng dẫn chuẩn bị giấy tờ, kiểm tra xe nhanh gọn và cách chọn dòng xe tiết kiệm cho gia đình.
            </p>
          </div>
        </article>

        <!-- Bài viết 2 -->
        <article class="bg-white border border-slate-200 rounded-xl overflow-hidden flex flex-col hover:shadow-md transition cursor-pointer" onclick="openArticle(1)">
          <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="https://drive.google.com/thumbnail?id=1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo&sz=w600"
              onerror="this.src='https://placehold.co/480x300/0B3D6B/FFFFFF?text=Hoi+An+Ba+Na'"
              alt="Lịch trình Đà Nẵng Hội An Bà Nà"
              class="w-full h-full object-cover"
            />
          </div>
          <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col">
            <span class="text-[10.5px] text-slate-400 mb-1">Lịch trình du lịch</span>
            <h3 class="text-xs sm:text-[13.5px] font-bold text-slate-800 leading-snug mb-1.5">
              Gợi ý lịch trình thuê xe đi Hội An – Bà Nà Hills – Huế trọn gói
            </h3>
            <p class="text-[11px] sm:text-xs text-slate-500 leading-relaxed line-clamp-2 mt-auto">
              Lên kế hoạch tham quan các điểm nổi tiếng miền Trung thuận tiện và tiết kiệm chi phí di chuyển.
            </p>
          </div>
        </article>

        <!-- Bài viết 3 -->
        <article class="bg-white border border-slate-200 rounded-xl overflow-hidden flex flex-col hover:shadow-md transition cursor-pointer" onclick="openArticle(2)">
          <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="https://drive.google.com/thumbnail?id=1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM&sz=w600"
              onerror="this.src='https://placehold.co/480x300/0B3D6B/FFFFFF?text=VinFast+VF7'"
              alt="Thuê xe điện VinFast tại Đà Nẵng"
              class="w-full h-full object-cover"
            />
          </div>
          <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col">
            <span class="text-[10.5px] text-slate-400 mb-1">Xe điện VinFast</span>
            <h3 class="text-xs sm:text-[13.5px] font-bold text-slate-800 leading-snug mb-1.5">
              Trải nghiệm thuê xe điện VinFast VF5, VF6, VF7 chạy êm tại Đà Nẵng
            </h3>
            <p class="text-[11px] sm:text-xs text-slate-500 leading-relaxed line-clamp-2 mt-auto">
              Danh sách trạm sạc thuận tiện khắp Đà Nẵng – Hội An giúp chuyến đi xe điện thoải mái tuyệt đối.
            </p>
          </div>
        </article>

        <!-- Bài viết 4 -->
        <article class="bg-white border border-slate-200 rounded-xl overflow-hidden flex flex-col hover:shadow-md transition cursor-pointer" onclick="openArticle(3)">
          <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="https://drive.google.com/thumbnail?id=1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb&sz=w600"
              onerror="this.src='https://placehold.co/480x300/0B3D6B/FFFFFF?text=Xe+Cuoi+Hoi'"
              alt="Dịch vụ xe cưới hỏi và hợp đồng tháng"
              class="w-full h-full object-cover"
            />
          </div>
          <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col">
            <span class="text-[10.5px] text-slate-400 mb-1">Dịch vụ sự kiện</span>
            <h3 class="text-xs sm:text-[13.5px] font-bold text-slate-800 leading-snug mb-1.5">
              Lưu ý khi đặt xe cưới hỏi &amp; xe hợp đồng doanh nghiệp theo tháng
            </h3>
            <p class="text-[11px] sm:text-xs text-slate-500 leading-relaxed line-clamp-2 mt-auto">
              Bí quyết chọn dòng xe sang trọng, đúng giờ và chính sách xuất hóa đơn VAT nhanh chóng.
            </p>
          </div>
        </article>
      </div>
    </section>

    <!-- ==================== GOOGLE MAPS & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ ==================== -->
    <section id="lien-he" class="bg-slate-50 py-6 sm:py-8 mt-4 border-t border-slate-200">
      <div class="flatsome-container">
        <div class="flatsome-section-title">
          <h2>Bản đồ chỉ đường &amp; Kết nối Fanpage</h2>
          <span class="text-xs font-semibold text-brand">TP. Đà Nẵng</span>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 sm:gap-6">
          <!-- Google Map nhúng trực tiếp ra ngoài trang chủ -->
          <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm flex flex-col">
            <div class="px-4 py-2.5 border-b border-slate-100 flex items-center justify-between">
              <span class="text-xs sm:text-sm font-bold text-brand">
                <i class="fa-solid fa-map-location-dot mr-1.5"></i>Vị trí Xe du lịch Đình Hân – Đà Nẵng
              </span>
              <a href="https://maps.google.com/?q=Da+Nang+Vietnam" target="_blank" rel="noopener"
                class="text-xs font-semibold text-brand hover:underline">Mở Google Maps</a>
            </div>
            <div class="w-full h-[270px] sm:h-[320px] bg-slate-100">
              <iframe
                title="Bản đồ Xe du lịch Đình Hân Đà Nẵng"
                src="https://www.google.com/maps?q=Đà+Nẵng,+Việt+Nam&output=embed"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>

          <!-- Fanpage Facebook đưa ra ngoài trang chủ -->
          <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm flex flex-col">
            <div class="px-4 py-2.5 border-b border-slate-100 flex items-center justify-between">
              <span class="text-xs sm:text-sm font-bold text-[#1877F2]">
                <i class="fa-brands fa-facebook mr-1.5"></i>Fanpage Xe du lịch Đình Hân
              </span>
              <a href="https://www.facebook.com/" target="_blank" rel="noopener"
                class="text-xs font-semibold text-[#1877F2] hover:underline">Theo dõi trang</a>
            </div>

            <!-- Giao diện thẻ Fanpage chuẩn Facebook hiển thị rõ ràng trên mọi thiết bị -->
            <div class="p-4 flex-1 flex flex-col justify-between bg-gradient-to-b from-slate-50 to-white">
              <div class="rounded-xl overflow-hidden border border-slate-200 bg-white shadow-sm">
                <!-- Ảnh bìa Fanpage -->
                <div class="relative h-28 sm:h-32 bg-brand overflow-hidden">
                  <img
                    src="https://drive.google.com/thumbnail?id=1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T&sz=w800"
                    onerror="this.src='https://placehold.co/600x240/0B3D6B/FFFFFF?text=Xe+Du+Lich+Dinh+Han'"
                    alt="Ảnh bìa Fanpage Xe du lịch Đình Hân"
                    class="w-full h-full object-cover opacity-75"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/25 to-transparent"></div>
                  <div class="absolute bottom-2.5 left-3 right-3 flex items-end gap-2.5">
                    <div class="w-12 h-12 rounded-lg bg-white p-1 border border-slate-200 shadow shrink-0 flex items-center justify-center">
                      <img
                        src="https://drive.google.com/thumbnail?id=1nMgDUmQuz7gi3QR2hd0rDD3HQ0ATa7_g&sz=w200"
                        onerror="this.src='https://placehold.co/80x80/0B3D6B/FFFFFF?text=DH'"
                        alt="Avatar Fanpage"
                        class="w-full h-full object-contain"
                      />
                    </div>
                    <div class="text-white min-w-0">
                      <h3 class="text-sm font-bold leading-tight truncate">Xe Du Lịch Đình Hân - Đà Nẵng</h3>
                      <p class="text-[11px] text-slate-200">Cho thuê xe tự lái &amp; có tài xế uy tín</p>
                    </div>
                  </div>
                </div>

                <!-- Nội dung hoạt động mới nhất của Fanpage -->
                <div class="p-3 space-y-2.5 text-xs text-slate-600">
                  <p class="leading-relaxed">
                    Cập nhật liên tục các dòng xe đời mới 4 – 5 – 7 – 16 – 29 chỗ, xe điện VinFast và ưu đãi đưa đón sân bay Đà Nẵng mỗi ngày.
                  </p>
                  <div class="flex items-center justify-between pt-1 border-t border-slate-100">
                    <div class="flex items-center gap-3 text-[11px] text-slate-500">
                      <span><i class="fa-solid fa-thumbs-up text-[#1877F2] mr-1"></i>5.8K lượt thích</span>
                      <span><i class="fa-solid fa-star text-amber-400 mr-1"></i>5.0/5 đánh giá</span>
                    </div>
                    <a href="https://www.facebook.com/" target="_blank" rel="noopener"
                      class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-md bg-[#1877F2] hover:bg-blue-700 text-white font-semibold text-xs transition">
                      <i class="fa-brands fa-facebook-f"></i>
                      <span>Nhắn tin Fanpage</span>
                    </a>
                  </div>
                </div>
              </div>

              <!-- Thông tin liên hệ bổ sung dưới Fanpage -->
              <div class="mt-3 grid grid-cols-2 gap-2 text-xs">
                <a href="tel:0905683316" class="flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-brand text-white font-semibold hover:bg-brand-dark transition">
                  <i class="fa-solid fa-phone"></i>
                  <span>0905.683.316</span>
                </a>
                <a href="https://zalo.me/0905683316" target="_blank" rel="noopener" class="flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-[#0068FF] text-white font-semibold hover:bg-blue-700 transition">
                  <i class="fa-solid fa-comment-dots"></i>
                  <span>Chat Zalo ngay</span>
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
  <footer class="bg-brand-dark text-slate-200 pt-8 pb-6 text-xs sm:text-sm">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-6 border-b border-white/10">

        <!-- Cột 1: Thông tin thương hiệu -->
        <div class="space-y-3">
          <div class="inline-block bg-white px-2.5 py-1.5 rounded-lg">
            <img
              src="https://drive.google.com/thumbnail?id=1nMgDUmQuz7gi3QR2hd0rDD3HQ0ATa7_g&sz=w300"
              onerror="this.src='https://placehold.co/150x46/0B3D6B/FFFFFF?text=DINH+HAN'"
              alt="Xe du lịch Đình Hân"
              class="h-8 w-auto object-contain"
            />
          </div>
          <p class="text-xs text-slate-300 leading-relaxed">
            <strong>Xe du lịch Đình Hân</strong> chuyên dịch vụ thuê xe tự lái 4 – 5 – 7 chỗ, xe điện VinFast và xe du lịch có tài xế từ 4 – 29 chỗ, Limousine cao cấp tại Đà Nẵng.
          </p>
        </div>

        <!-- Cột 2: Liên hệ -->
        <div class="space-y-2">
          <h3 class="text-white font-bold uppercase text-xs tracking-wider pb-1 border-b border-white/15 inline-block">Thông tin liên hệ</h3>
          <ul class="space-y-2 text-xs text-slate-300">
            <li><i class="fa-solid fa-location-dot text-amber-400 mr-2 w-3.5"></i>Địa chỉ: Thành phố Đà Nẵng</li>
            <li><i class="fa-solid fa-phone text-amber-400 mr-2 w-3.5"></i>Hotline: <a href="tel:0905683316" class="text-white font-semibold hover:text-amber-300">0905.683.316</a></li>
            <li><i class="fa-solid fa-globe text-amber-400 mr-2 w-3.5"></i>Website: <a href="#trang-chu" class="hover:text-amber-300">xedulichdinhhan.com</a></li>
            <li><i class="fa-solid fa-clock text-amber-400 mr-2 w-3.5"></i>Phục vụ: 24/7 kể cả Lễ, Tết</li>
          </ul>
        </div>

        <!-- Cột 3: Thuê xe tự lái -->
        <div class="space-y-2">
          <h3 class="text-white font-bold uppercase text-xs tracking-wider pb-1 border-b border-white/15 inline-block">Thuê xe tự lái</h3>
          <ul class="space-y-1.5 text-xs text-slate-300">
            <li><a href="#thue-xe-4-cho" class="hover:text-amber-300">Thuê xe 4 chỗ tự lái</a></li>
            <li><a href="#thue-xe-5-cho" class="hover:text-amber-300">Thuê xe 5 chỗ tự lái</a></li>
            <li><a href="#thue-xe-7-cho" class="hover:text-amber-300">Thuê xe 7 chỗ tự lái</a></li>
            <li><a href="#thue-xe-dien" class="hover:text-amber-300">Thuê xe điện VinFast</a></li>
            <li><a href="#bo-loc-hop-so" class="hover:text-amber-300">Thuê xe số sàn / Số tự động</a></li>
          </ul>
        </div>

        <!-- Cột 4: Thuê xe có tài & Tuyến điểm -->
        <div class="space-y-2">
          <h3 class="text-white font-bold uppercase text-xs tracking-wider pb-1 border-b border-white/15 inline-block">Dịch vụ &amp; Tuyến điểm</h3>
          <ul class="space-y-1.5 text-xs text-slate-300">
            <li><a href="#thue-xe-co-tai" class="hover:text-amber-300">Thuê xe có tài 4 – 29 chỗ &amp; Limousine</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300">Đưa đón sân bay Đà Nẵng</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300">Thuê xe đi Hội An – Cù Lao Chàm</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300">Thuê xe đi Bà Nà Hills – Huế</a></li>
            <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300">Thuê xe cưới hỏi / Theo tháng</a></li>
          </ul>
        </div>
      </div>

      <div class="pt-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] sm:text-xs text-slate-400">
        <p>&copy; 2026 <strong>Xe du lịch Đình Hân</strong> (xedulichdinhhan.com). Bảo lưu mọi quyền.</p>
        <p>Thiết kế tối ưu theo bố cục chuẩn Flatsome UX Builder.</p>
      </div>
    </div>
  </footer>

  <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
  <div class="floating-contact">
    <!-- Zalo -->
    <a href="https://zalo.me/0905683316" target="_blank" rel="noopener" title="Chat Zalo: 0905.683.316" aria-label="Chat Zalo"
      class="contact-fab bg-[#0068FF]">
      <span class="text-[11px] font-extrabold tracking-tight">Zalo</span>
    </a>
    <!-- Facebook -->
    <a href="https://www.facebook.com/" target="_blank" rel="noopener" title="Fanpage Xe du lịch Đình Hân" aria-label="Facebook Fanpage"
      class="contact-fab bg-[#1877F2]">
      <i class="fa-brands fa-facebook-f text-lg"></i>
    </a>
    <!-- Hotline -->
    <a href="tel:0905683316" title="Gọi Hotline: 0905.683.316" aria-label="Gọi Hotline 0905.683.316"
      class="contact-fab bg-red-600 hotline-pulse">
      <i class="fa-solid fa-phone text-base"></i>
    </a>
  </div>

  <!-- ==================== MODAL XEM CHI TIẾT SẢN PHẨM / BÀI VIẾT ==================== -->
  <div id="detail-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 p-3">
    <div class="bg-white rounded-2xl max-w-lg w-full overflow-hidden shadow-2xl animate-fade-in">
      <div class="flex items-center justify-between px-4 py-3 bg-brand text-white">
        <h3 id="modal-title" class="text-sm font-bold uppercase pr-2">Chi tiết xe</h3>
        <button id="modal-close" type="button" aria-label="Đóng" class="w-7 h-7 rounded-full bg-white/15 hover:bg-white/25 flex items-center justify-center">
          <i class="fa-solid fa-xmark text-sm"></i>
        </button>
      </div>
      <div id="modal-body" class="p-4 max-h-[80vh] overflow-y-auto"></div>
    </div>
  </div>

  <!-- ==================== NGĂN KÉO GIỎ ĐẶT XE (CART DRAWER) ==================== -->
  <div id="cart-overlay" class="fixed inset-0 bg-slate-900/50 z-50 hidden"></div>
  <aside id="cart-drawer" class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[360px] bg-white z-50 transform translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
    <div class="flex items-center justify-between px-4 py-3 bg-brand text-white">
      <span class="text-sm font-bold uppercase">Giỏ đặt xe của bạn</span>
      <button id="cart-close-btn" type="button" aria-label="Đóng giỏ xe" class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>
    <div id="cart-items-list" class="flex-1 overflow-y-auto p-3 space-y-2.5"></div>
    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-2.5">
      <div class="flex items-center justify-between text-sm">
        <span class="font-medium text-slate-600">Tạm tính:</span>
        <span id="cart-total" class="font-extrabold text-brand-price text-base">0₫</span>
      </div>
      <button id="cart-checkout-btn" type="button"
        class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-amber-600 text-white text-xs sm:text-sm font-bold uppercase transition">
        Gửi yêu cầu đặt các xe này
      </button>
    </div>
  </aside>

  <!-- ==================== HỘP THÔNG BÁO TOAST (THAY THẾ ALERT) ==================== -->
  <div id="toast-box" class="fixed bottom-4 left-1/2 -translate-x-1/2 z-[60] hidden max-w-[92vw]">
    <div class="bg-slate-900 text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-xl shadow-xl flex items-center gap-2">
      <i class="fa-solid fa-circle-check text-emerald-400"></i>
      <span id="toast-message"></span>
    </div>
  </div>

  <!-- ==================== JAVASCRIPT XỬ LÝ DỮ LIỆU, BANNER, TÌM KIẾM & GIỎ XE ==================== -->
  <script>
    /**
     * Hàm chuyển đổi Google Drive File ID sang đường dẫn ảnh hiển thị ổn định
     */
    function driveImg(id, size = 'w800') {
      return `https://drive.google.com/thumbnail?id=${id}&sz=${size}`;
    }

    /**
     * Danh sách toàn bộ xe và dịch vụ đúng theo danh mục & hình ảnh Google Drive cung cấp
     */
    const PRODUCTS = [
      // 1. Thuê xe 4 chỗ tự lái
      { id: 'vios-2021', category: '4-cho', catLabel: 'Thuê xe 4 chỗ tự lái', name: 'XE VIOS 2021 AT', driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0', oldPrice: 850000, price: 700000, unit: '/ngày', trans: 'AT', desc: 'Toyota Vios 2021 số tự động, tiết kiệm nhiên liệu, nội thất rộng rãi phù hợp đi gia đình và công tác tại Đà Nẵng.' },
      { id: 'cerato-2020', category: '4-cho', catLabel: 'Thuê xe 4 chỗ tự lái', name: 'XE KIA CERATO 2020 AT', driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y', oldPrice: 950000, price: 800000, unit: '/ngày', trans: 'AT', desc: 'Kia Cerato 2020 AT sedan hạng C thể thao, đầy đủ camera lùi, cảm biến, màn hình giải trí sắc nét.' },
      { id: 'mazda3-2019', category: '4-cho', catLabel: 'Thuê xe 4 chỗ tự lái', name: 'XE MAZDA 3 2019', driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng', oldPrice: 950000, price: 800000, unit: '/ngày', trans: 'AT', desc: 'Mazda 3 2019 thiết kế sang trọng, vận hành êm ái, cách âm tốt, thích hợp du lịch Đà Nẵng – Hội An.' },
      { id: 'elantra-2020', category: '4-cho', catLabel: 'Thuê xe 4 chỗ tự lái', name: 'XE ELANTRA 2020 AT', driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3', oldPrice: 950000, price: 800000, unit: '/ngày', trans: 'AT', desc: 'Hyundai Elantra 2020 AT đầm chắc, điều hòa mát sâu, có hỗ trợ dòng số sàn theo yêu cầu khách hàng.' },

      // 2. Thuê xe 5 chỗ tự lái
      { id: 'peugeot-3008', category: '5-cho', catLabel: 'Thuê xe 5 chỗ tự lái', name: 'XE PEUGEOT 3008 2020', driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ', oldPrice: 1400000, price: 1200000, unit: '/ngày', trans: 'AT', desc: 'Peugeot 3008 2020 chuẩn châu Âu đẳng cấp, gầm cao, cửa sổ trời toàn cảnh, trải nghiệm lái vượt trội.' },
      { id: 'cx5-2021', category: '5-cho', catLabel: 'Thuê xe 5 chỗ tự lái', name: 'XE CX5 2021', driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05', oldPrice: 1350000, price: 1150000, unit: '/ngày', trans: 'AT', desc: 'Mazda CX-5 2021 SUV 5 chỗ gầm cao rộng rãi, cốp lớn đựng nhiều hành lý, an toàn trên mọi cung đường.' },
      { id: 'cx3-2023', category: '5-cho', catLabel: 'Thuê xe 5 chỗ tự lái', name: 'XE MAZDA CX-3 2023', driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ', oldPrice: 1100000, price: 950000, unit: '/ngày', trans: 'AT', desc: 'Mazda CX-3 đời mới 2023 nhỏ gọn linh hoạt trong phố, gầm cao dễ di chuyển leo đèo Hải Vân, Sơn Trà.' },
      { id: 'sonet-2023', category: '5-cho', catLabel: 'Thuê xe 5 chỗ tự lái', name: 'XE KIA SONET 2023', driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca', oldPrice: 1000000, price: 850000, unit: '/ngày', trans: 'AT', desc: 'Kia Sonet 2023 trẻ trung, gầm cao thoáng, tiết kiệm xăng, rất được ưa chuộng khi du lịch tự túc Đà Nẵng.' },

      // 3. Thuê xe 7 chỗ tự lái
      { id: 'sedona-2019', category: '7-cho', catLabel: 'Thuê xe 7 chỗ tự lái', name: 'XE SEDONA 2019', driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO', oldPrice: 1600000, price: 1350000, unit: '/ngày', trans: 'AT', desc: 'Kia Sedona 2019 MPV cỡ lớn 7 chỗ siêu rộng, cửa trượt điện tiện lợi, khoang hành lý cực lớn cho đại gia đình.' },
      { id: 'xpander-2022', category: '7-cho', catLabel: 'Thuê xe 7 chỗ tự lái', name: 'XE XPANDER 2022 AT', driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B', oldPrice: 1050000, price: 900000, unit: '/ngày', trans: 'MT', desc: 'Mitsubishi Xpander 2022 7 chỗ thực dụng, tiết kiệm nhiên liệu, có sẵn bản số tự động AT và số sàn MT.' },
      { id: 'carnival-2022', category: '7-cho', catLabel: 'Thuê xe 7 chỗ tự lái', name: 'XE CARNIVAL 2022', driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T', oldPrice: 2200000, price: 1900000, unit: '/ngày', trans: 'AT', desc: 'Kia Carnival 2022 hạng thương gia, ghế ngồi êm ái sang trọng, phù hợp đón đối tác VIP và du lịch gia đình cao cấp.' },
      { id: 'sorento-2021', category: '7-cho', catLabel: 'Thuê xe 7 chỗ tự lái', name: 'XE KIA SORENTO 2021', driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1', oldPrice: 1500000, price: 1300000, unit: '/ngày', trans: 'AT', desc: 'Kia Sorento 2021 SUV 7 chỗ mạnh mẽ, khung gầm vững chắc, nhiều công nghệ hỗ trợ lái an toàn.' },

      // 4. Thuê xe điện VinFast
      { id: 'vf5', category: 'xe-dien', catLabel: 'Thuê xe điện VinFast', name: 'Vinfast VF5', driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX', oldPrice: 800000, price: 650000, unit: '/ngày', trans: 'EV', desc: 'VinFast VF5 xe điện đô thị 5 chỗ nhỏ gọn, chi phí vận hành cực thấp, chạy êm không mùi xăng.' },
      { id: 'vf6', category: 'xe-dien', catLabel: 'Thuê xe điện VinFast', name: 'Vinfast VF6', driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU', oldPrice: 1100000, price: 950000, unit: '/ngày', trans: 'EV', desc: 'VinFast VF6 SUV điện hạng B thiết kế tinh tế, tăng tốc mượt mà, màn hình trung tâm lớn hiện đại.' },
      { id: 'vf7', category: 'xe-dien', catLabel: 'Thuê xe điện VinFast', name: 'Vinfast VF7', driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM', oldPrice: 1450000, price: 1250000, unit: '/ngày', trans: 'EV', desc: 'VinFast VF7 thiết kế thể thao cá tính, khoang lái rộng rãi, quãng đường di chuyển dài cho hành trình Đà Nẵng – Huế.' },

      // 5. Thuê xe có tài xế
      { id: 'co-tai-4', category: 'co-tai', catLabel: 'Thuê xe có tài xế', name: 'Thuê xe 4 chỗ có tài', driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq', oldPrice: 1100000, price: 900000, unit: '/ngày', trans: 'DRIVER', desc: 'Dịch vụ xe 4 chỗ kèm tài xế bản địa thông thạo đường Đà Nẵng – Hội An – Huế, đúng giờ và lịch sự.' },
      { id: 'co-tai-7', category: 'co-tai', catLabel: 'Thuê xe có tài xế', name: 'Thuê xe 7 chỗ có tài', driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8', oldPrice: 1250000, price: 1050000, unit: '/ngày', trans: 'DRIVER', desc: 'Xe 7 chỗ đời mới kèm tài xế chuyên nghiệp, phục vụ gia đình và nhóm bạn tham quan du lịch thoải mái.' },
      { id: 'co-tai-16', category: 'co-tai', catLabel: 'Thuê xe có tài xế', name: 'Thuê xe 16 chỗ', driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP', oldPrice: 1500000, price: 1300000, unit: '/ngày', trans: 'DRIVER', desc: 'Xe 16 chỗ Ford Transit / Hyundai Solati đời mới, điều hòa mát lạnh, ghế ngả êm ái cho đoàn du lịch.' },
      { id: 'co-tai-29', category: 'co-tai', catLabel: 'Thuê xe có tài xế', name: 'Thuê xe 29 chỗ', driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A', oldPrice: 2300000, price: 2000000, unit: '/ngày', trans: 'DRIVER', desc: 'Xe 29 chỗ Thaco / Samco bầu hơi êm ái, hầm hành lý rộng, chuyên phục vụ tour công ty và đoàn thể.' },
      { id: 'limousine', category: 'co-tai', catLabel: 'Thuê xe có tài xế', name: 'Thuê xe Limousine cao cấp', driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG', oldPrice: 2600000, price: 2200000, unit: '/ngày', trans: 'DRIVER', desc: 'Dòng Limousine VIP ghế massage bọc da cao cấp, Wifi tốc độ cao, nước suối khăn lạnh phục vụ tận tâm.' },

      // 6. Dịch vụ & Tuyến điểm
      { id: 'san-bay', category: 'dich-vu', catLabel: 'Dịch vụ & Tuyến điểm', name: 'Đưa đón sân bay Đà Nẵng', driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs', oldPrice: 300000, price: 250000, unit: '/lượt', trans: 'SERVICE', desc: 'Đón tiễn sân bay Quốc tế Đà Nẵng về khách sạn trung tâm, biển Mỹ Khê hoặc Hội An đúng giờ, trọn gói không phát sinh.' },
      { id: 'hoi-an', category: 'dich-vu', catLabel: 'Dịch vụ & Tuyến điểm', name: 'Thuê xe đi Hội An – Cù Lao Chàm', driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo', oldPrice: 900000, price: 750000, unit: '/chuyến', trans: 'SERVICE', desc: 'Xe riêng đưa đón tham quan Phố cổ Hội An, Rừng Dừa Bảy Mẫu và cảng Cửa Đại đi Cù Lao Chàm linh hoạt giờ giấc.' },
      { id: 'ba-na', category: 'dich-vu', catLabel: 'Dịch vụ & Tuyến điểm', name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài', driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5', oldPrice: 950000, price: 800000, unit: '/chuyến', trans: 'SERVICE', desc: 'Xe đời mới đưa đón tận cổng khu du lịch Bà Nà Hills hoặc Công viên Suối khoáng nóng Núi Thần Tài.' },
      { id: 'hue-lang-co', category: 'dich-vu', catLabel: 'Dịch vụ & Tuyến điểm', name: 'Thuê xe đi Huế – Lăng Cô', driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy', oldPrice: 1800000, price: 1550000, unit: '/chuyến', trans: 'SERVICE', desc: 'Hành trình khám phá Đèo Hải Vân, Vịnh Lăng Cô, Đại Nội Huế, Chùa Thiên Mụ và các lăng tẩm trọn ngày.' },
      { id: 'cuoi-hoi', category: 'dich-vu', catLabel: 'Dịch vụ & Tuyến điểm', name: 'Thuê xe cưới hỏi / Sự kiện', driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb', oldPrice: 1800000, price: 1500000, unit: '/gói', trans: 'SERVICE', desc: 'Cho thuê xe hoa đời mới sang trọng và đoàn xe đưa đón họ hàng 7-16-29 chỗ phục vụ cưới hỏi, hội nghị.' },
      { id: 'theo-thang', category: 'dich-vu', catLabel: 'Dịch vụ & Tuyến điểm', name: 'Thuê xe theo tháng', driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy', oldPrice: 16000000, price: 13500000, unit: '/tháng', trans: 'SERVICE', desc: 'Gói thuê xe hợp đồng tháng tự lái hoặc có tài xế dành cho chuyên gia, doanh nghiệp với mức giá tối ưu.' },
    ];

    /**
     * Dữ liệu nội dung chi tiết cho 4 bài viết tin tức trang chủ
     */
    const ARTICLES = [
      {
        title: 'Kinh nghiệm thuê xe tự lái nhận ngay tại sân bay Đà Nẵng',
        date: 'Cập nhật mới nhất',
        content: 'Để nhận xe nhanh trong 5 phút ngay khi hạ cánh tại sân bay Đà Nẵng, quý khách chỉ cần chuẩn bị CCCD gắn chip và GPLX hạng B1/B2 còn hạn. Đội ngũ Xe du lịch Đình Hân sẽ giao xe trực tiếp tại sảnh đến, hướng dẫn kiểm tra xe kỹ lưỡng và ký hợp đồng minh bạch.'
      },
      {
        title: 'Gợi ý lịch trình thuê xe đi Hội An – Bà Nà Hills – Huế trọn gói',
        date: 'Cẩm nang miền Trung',
        content: 'Ngày 1: Khám phá Ngũ Hành Sơn – Phố cổ Hội An buổi chiều tối. Ngày 2: Đi Bà Nà Hills cả ngày check-in Cầu Vàng. Ngày 3: Vượt Đèo Hải Vân ngắm Vịnh Lăng Cô và tham quan Cố đô Huế. Đặt xe riêng giúp gia đình chủ động hoàn toàn thời gian.'
      },
      {
        title: 'Trải nghiệm thuê xe điện VinFast VF5, VF6, VF7 chạy êm tại Đà Nẵng',
        date: 'Xu hướng xe xanh',
        content: 'Các dòng xe điện VinFast VF5, VF6, VF7 tại Đình Hân luôn được sạc đầy pin trước khi bàn giao. Hệ thống trạm sạc phủ kín nội thành Đà Nẵng, tuyến biển Võ Nguyên Giáp và Hội An giúp hành trình di chuyển cực kỳ tiết kiệm và thân thiện môi trường.'
      },
      {
        title: 'Lưu ý khi đặt xe cưới hỏi & xe hợp đồng doanh nghiệp theo tháng',
        date: 'Dịch vụ chuyên nghiệp',
        content: 'Quý khách nên đặt lịch sớm từ 1–2 tuần đối với mùa cưới để chọn được màu xe ưng ý nhất. Với khách hàng doanh nghiệp thuê xe theo tháng, Xe du lịch Đình Hân hỗ trợ hợp đồng rõ ràng, bảo dưỡng định kỳ miễn phí và đổi xe dự phòng ngay khi cần.'
      }
    ];

    // Trạng thái giỏ hàng
    let cart = [];

    /**
     * Định dạng tiền tệ Việt Nam chuẩn Flatsome
     */
    function formatVND(amount) {
      return amount.toLocaleString('vi-VN') + '₫';
    }

    /**
     * Tính phần trăm giảm giá (hiển thị ở góc trái bên trên ảnh sản phẩm)
     */
    function calcDiscountPercent(oldPrice, price) {
      if (!oldPrice || oldPrice <= price) return 0;
      return Math.round(((oldPrice - price) / oldPrice) * 100);
    }

    /**
     * Tạo mã HTML cho 1 thẻ sản phẩm chuẩn theme Flatsome:
     * - % giảm giá ở góc trái bên trên
     * - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền hay cắt mất chữ
     * - Giá gốc gạch ngang + giá khuyến mãi chuẩn Flatsome
     */
    function createProductCardHTML(item) {
      const discount = calcDiscountPercent(item.oldPrice, item.price);
      const fallbackText = encodeURIComponent(item.name);

      return `
        <div class="flatsome-product-card">
          <div class="relative aspect-[4/3] bg-slate-100 overflow-hidden cursor-pointer" onclick="openProductDetail('${item.id}')">
            ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
            <img
              src="${driveImg(item.driveId, 'w800')}"
              onerror="if(!this.dataset.f){this.dataset.f=1;this.src='https://lh3.googleusercontent.com/d/${item.driveId}';}else{this.src='https://placehold.co/480x360/EEF5FC/0B3D6B?text=${fallbackText}';}"
              alt="${item.name}"
              loading="lazy"
              class="product-img w-full h-full object-cover"
            />
          </div>

          <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between text-center">
            <div>
              <p class="text-[10px] text-slate-400 uppercase tracking-wide mb-0.5 truncate">${item.catLabel}</p>
              <h3 onclick="openProductDetail('${item.id}')"
                class="text-[12px] sm:text-[13px] font-semibold text-slate-800 hover:text-brand leading-snug break-words cursor-pointer">
                ${item.name}
              </h3>
            </div>

            <div class="mt-2 space-y-2">
              <!-- Giá và giảm giá chuẩn Flatsome -->
              <div class="flex flex-wrap items-baseline justify-center gap-x-1.5 gap-y-0.5 leading-tight">
                <del class="text-[10.5px] sm:text-[11.5px] text-slate-400 font-normal">${formatVND(item.oldPrice)}</del>
                <span class="text-[12.5px] sm:text-[14px] font-bold text-brand-price">${formatVND(item.price)}<span class="text-[10px] font-normal text-slate-500">${item.unit}</span></span>
              </div>

              <!-- Nút thao tác gọn gàng chuẩn Flatsome -->
              <div class="flex items-center justify-center gap-1.5 pt-0.5">
                <button type="button" onclick="addToCart('${item.id}')"
                  class="flex-1 py-1.5 px-2 rounded-md bg-brand hover:bg-brand-dark text-white text-[11px] sm:text-xs font-semibold transition">
                  Đặt xe
                </button>
                <button type="button" onclick="openProductDetail('${item.id}')"
                  class="py-1.5 px-2 rounded-md border border-slate-300 hover:border-brand text-slate-700 hover:text-brand text-[11px] sm:text-xs font-medium transition">
                  Xem
                </button>
              </div>
            </div>
          </div>
        </div>
      `;
    }

    /**
     * Render các danh mục sản phẩm ra trang chủ
     */
    function renderAllCategories(transFilter = 'all') {
      const mapping = {
        '4-cho': 'grid-4-cho',
        '5-cho': 'grid-5-cho',
        '7-cho': 'grid-7-cho',
        'xe-dien': 'grid-xe-dien',
        'co-tai': 'grid-co-tai',
        'dich-vu': 'grid-dich-vu',
      };

      Object.entries(mapping).forEach(([catKey, containerId]) => {
        const el = document.getElementById(containerId);
        if (!el) return;

        let list = PRODUCTS.filter(p => p.category === catKey);

        // Áp dụng bộ lọc hộp số cho các nhóm xe tự lái
        if (transFilter !== 'all' && ['4-cho', '5-cho', '7-cho', 'xe-dien'].includes(catKey)) {
          if (transFilter === 'MT') {
            list = list.filter(p => p.trans === 'MT' || p.id === 'elantra-2020' || p.id === 'vios-2021');
          } else {
            list = list.filter(p => p.trans === transFilter);
          }
        }

        if (list.length === 0) {
          el.innerHTML = `<div class="col-span-full py-4 text-center text-xs text-slate-500 bg-slate-50 rounded-lg border border-dashed border-slate-200">Không có dòng xe thuộc bộ lọc này trong danh mục. Vui lòng chọn "Tất cả xe tự lái".</div>`;
        } else {
          el.innerHTML = list.map(createProductCardHTML).join('');
        }
      });
    }

    /**
     * Bộ lọc số tự động / số sàn / xe điện
     */
    function filterTransmission(type) {
      document.querySelectorAll('.trans-btn').forEach(btn => {
        const isActive = btn.dataset.trans === type;
        btn.className = isActive
          ? 'trans-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand text-white transition'
          : 'trans-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-white border border-slate-300 text-slate-700 hover:border-brand hover:text-brand transition';
      });
      renderAllCategories(type);
    }

    /**
     * Hiển thị hộp thông báo Toast thay thế alert()
     */
    let toastTimer = null;
    function showToast(msg) {
      const box = document.getElementById('toast-box');
      const text = document.getElementById('toast-message');
      text.textContent = msg;
      box.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 3000);
    }

    /**
     * Mở modal xem chi tiết sản phẩm
     */
    function openProductDetail(productId) {
      const item = PRODUCTS.find(p => p.id === productId);
      if (!item) return;

      const discount = calcDiscountPercent(item.oldPrice, item.price);
      document.getElementById('modal-title').textContent = item.name;
      document.getElementById('modal-body').innerHTML = `
        <div class="space-y-3">
          <div class="relative aspect-[16/10] rounded-xl overflow-hidden bg-slate-100">
            ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
            <img
              src="${driveImg(item.driveId, 'w1000')}"
              onerror="this.src='https://placehold.co/600x400/EEF5FC/0B3D6B?text=${encodeURIComponent(item.name)}'"
              alt="${item.name}"
              class="w-full h-full object-cover"
            />
          </div>
          <div class="flex items-center justify-between flex-wrap gap-2">
            <span class="text-xs font-semibold text-brand bg-brand-soft px-2.5 py-1 rounded-md">${item.catLabel}</span>
            <div class="flex items-baseline gap-2">
              <del class="text-xs text-slate-400">${formatVND(item.oldPrice)}</del>
              <span class="text-lg font-extrabold text-brand-price">${formatVND(item.price)}<span class="text-xs font-normal text-slate-500">${item.unit}</span></span>
            </div>
          </div>
          <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${item.desc}</p>
          <ul class="text-xs text-slate-600 space-y-1 bg-slate-50 p-3 rounded-lg border border-slate-200">
            <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Giao nhận xe tận nơi tại sân bay và nội thành Đà Nẵng.</li>
            <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Xe được vệ sinh, khử mùi sạch sẽ trước khi giao khách.</li>
            <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Hỗ trợ tư vấn &amp; báo giá nhanh qua Hotline/Zalo: <strong>0905.683.316</strong>.</li>
          </ul>
          <div class="grid grid-cols-2 gap-2 pt-1">
            <button type="button" onclick="addToCart('${item.id}'); closeDetailModal();"
              class="py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs sm:text-sm font-bold transition">
              Thêm vào giỏ đặt xe
            </button>
            <a href="https://zalo.me/0905683316" target="_blank" rel="noopener"
              class="py-2.5 rounded-lg bg-[#0068FF] hover:bg-blue-700 text-white text-xs sm:text-sm font-bold text-center transition">
              Đặt nhanh qua Zalo
            </a>
          </div>
        </div>
      `;

      const modal = document.getElementById('detail-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    /**
     * Mở modal đọc nhanh bài viết tin tức
     */
    function openArticle(index) {
      const art = ARTICLES[index];
      if (!art) return;
      document.getElementById('modal-title').textContent = 'Cẩm nang du lịch Đà Nẵng';
      document.getElementById('modal-body').innerHTML = `
        <div class="space-y-3">
          <span class="text-xs text-brand font-semibold">${art.date}</span>
          <h4 class="text-base font-bold text-slate-800 leading-snug">${art.title}</h4>
          <p class="text-sm text-slate-600 leading-relaxed">${art.content}</p>
          <div class="pt-2 border-t border-slate-100 flex items-center justify-between gap-2">
            <span class="text-xs text-slate-500">Hotline tư vấn: <strong>0905.683.316</strong></span>
            <a href="#form-bao-gia" onclick="closeDetailModal()" class="px-4 py-2 rounded-lg bg-brand text-white text-xs font-bold">Nhận báo giá</a>
          </div>
        </div>
      `;
      const modal = document.getElementById('detail-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detail-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /**
     * Quản lý giỏ hàng (Thêm, xóa, cập nhật số lượng & tổng tạm tính)
     */
    function addToCart(productId) {
      const item = PRODUCTS.find(p => p.id === productId);
      if (!item) return;

      const existing = cart.find(c => c.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...item, qty: 1 });
      }
      updateCartUI();
      showToast(`Đã thêm "${item.name}" vào giỏ đặt xe!`);
    }

    function removeFromCart(productId) {
      cart = cart.filter(c => c.id !== productId);
      updateCartUI();
    }

    function changeCartQty(productId, delta) {
      const found = cart.find(c => c.id === productId);
      if (!found) return;
      found.qty += delta;
      if (found.qty <= 0) {
        removeFromCart(productId);
      } else {
        updateCartUI();
      }
    }

    function updateCartUI() {
      const countEl = document.getElementById('cart-count');
      const listEl = document.getElementById('cart-items-list');
      const totalEl = document.getElementById('cart-total');

      const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
      const totalPrice = cart.reduce((sum, i) => sum + i.price * i.qty, 0);

      countEl.textContent = totalQty;
      totalEl.textContent = formatVND(totalPrice);

      if (cart.length === 0) {
        listEl.innerHTML = `
          <div class="text-center py-10 text-slate-400 text-xs sm:text-sm space-y-2">
            <i class="fa-solid fa-car text-3xl text-slate-300"></i>
            <p>Chưa có xe nào trong giỏ đặt xe.</p>
          </div>
        `;
        return;
      }

      listEl.innerHTML = cart.map(item => `
        <div class="flex items-center gap-2.5 p-2 rounded-lg border border-slate-200 bg-white">
          <img src="${driveImg(item.driveId, 'w200')}" alt="${item.name}" class="w-16 h-12 object-cover rounded shrink-0 bg-slate-100" />
          <div class="flex-1 min-w-0">
            <h4 class="text-xs font-bold text-slate-800 leading-snug break-words">${item.name}</h4>
            <p class="text-xs font-bold text-brand-price">${formatVND(item.price)} <span class="text-[10px] font-normal text-slate-500">${item.unit}</span></p>
            <div class="flex items-center gap-2 mt-1">
              <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-5 h-5 rounded border border-slate-300 text-xs flex items-center justify-center">-</button>
              <span class="text-xs font-semibold">${item.qty}</span>
              <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-5 h-5 rounded border border-slate-300 text-xs flex items-center justify-center">+</button>
            </div>
          </div>
          <button type="button" onclick="removeFromCart('${item.id}')" aria-label="Xóa" class="text-slate-400 hover:text-red-500 px-1">
            <i class="fa-solid fa-trash-can text-xs"></i>
          </button>
        </div>
      `).join('');
    }

    /**
     * Điều khiển Banner tự trượt chuyên nghiệp mỗi 3 giây (3000ms)
     */
    let currentSlide = 0;
    let slideInterval = null;

    function goToSlide(index) {
      const slides = document.querySelectorAll('.hero-slide');
      const dots = document.querySelectorAll('.slider-dot');
      if (!slides.length) return;

      currentSlide = (index + slides.length) % slides.length;
      slides.forEach((s, i) => s.classList.toggle('active', i === currentSlide));
      dots.forEach((d, i) => {
        if (i === currentSlide) {
          d.classList.remove('w-2.5', 'bg-white/50');
          d.classList.add('w-6', 'bg-amber-400');
        } else {
          d.classList.remove('w-6', 'bg-amber-400');
          d.classList.add('w-2.5', 'bg-white/50');
        }
      });
    }

    function startAutoSlide() {
      stopAutoSlide();
      slideInterval = setInterval(() => {
        goToSlide(currentSlide + 1);
      }, 3000); // Tự trượt đúng 3 giây
    }

    function stopAutoSlide() {
      if (slideInterval) clearInterval(slideInterval);
    }

    /**
     * Khởi tạo toàn bộ sự kiện khi tải trang
     */
    document.addEventListener('DOMContentLoaded', () => {
      // 1. Render sản phẩm & giỏ hàng
      renderAllCategories('all');
      updateCartUI();

      // 2. Banner tự trượt 3 giây + hỗ trợ vuốt cảm ứng trên điện thoại
      startAutoSlide();
      const sliderEl = document.getElementById('hero-slider');
      document.getElementById('slide-prev').addEventListener('click', () => { goToSlide(currentSlide - 1); startAutoSlide(); });
      document.getElementById('slide-next').addEventListener('click', () => { goToSlide(currentSlide + 1); startAutoSlide(); });
      document.querySelectorAll('.slider-dot').forEach(dot => {
        dot.addEventListener('click', () => {
          goToSlide(Number(dot.dataset.index));
          startAutoSlide();
        });
      });

      let touchStartX = 0;
      sliderEl.addEventListener('touchstart', (e) => { touchStartX = e.changedTouches[0].screenX; }, { passive: true });
      sliderEl.addEventListener('touchend', (e) => {
        const diff = e.changedTouches[0].screenX - touchStartX;
        if (Math.abs(diff) > 40) {
          goToSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
          startAutoSlide();
        }
      }, { passive: true });

      // 3. Menu điện thoại (Drawer)
      const drawer = document.getElementById('mobile-drawer');
      const drawerOverlay = document.getElementById('mobile-drawer-overlay');
      const openDrawer = () => {
        drawer.classList.remove('-translate-x-full');
        drawerOverlay.classList.remove('hidden');
      };
      const closeDrawer = () => {
        drawer.classList.add('-translate-x-full');
        drawerOverlay.classList.add('hidden');
      };
      document.getElementById('mobile-menu-btn').addEventListener('click', openDrawer);
      document.getElementById('mobile-drawer-close').addEventListener('click', closeDrawer);
      drawerOverlay.addEventListener('click', closeDrawer);
      document.querySelectorAll('.mobile-nav-link').forEach(link => link.addEventListener('click', closeDrawer));

      // 4. Ngăn kéo Giỏ đặt xe
      const cartDrawer = document.getElementById('cart-drawer');
      const cartOverlay = document.getElementById('cart-overlay');
      const openCart = () => {
        cartDrawer.classList.remove('translate-x-full');
        cartOverlay.classList.remove('hidden');
      };
      const closeCart = () => {
        cartDrawer.classList.add('translate-x-full');
        cartOverlay.classList.add('hidden');
      };
      document.getElementById('cart-open-btn').addEventListener('click', openCart);
      document.getElementById('cart-close-btn').addEventListener('click', closeCart);
      cartOverlay.addEventListener('click', closeCart);

      document.getElementById('cart-checkout-btn').addEventListener('click', () => {
        if (cart.length === 0) {
          showToast('Vui lòng chọn ít nhất 1 xe trước khi gửi yêu cầu.');
          return;
        }
        const summary = cart.map(i => `${i.name} (x${i.qty})`).join(', ');
        document.getElementById('q-note').value = `Tôi muốn đặt các xe: ${summary}`;
        closeCart();
        document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
        showToast('Đã điền danh sách xe vào form báo giá. Vui lòng nhập SĐT để hoàn tất!');
      });

      // 5. Đóng modal chi tiết
      document.getElementById('modal-close').addEventListener('click', closeDetailModal);
      document.getElementById('detail-modal').addEventListener('click', (e) => {
        if (e.target.id === 'detail-modal') closeDetailModal();
      });

      // 6. Tìm kiếm sản phẩm trực tiếp trên Header
      const searchForm = document.getElementById('search-form');
      const searchInput = document.getElementById('search-input');
      const resultsSection = document.getElementById('search-results-section');
      const resultsGrid = document.getElementById('search-results-grid');
      const resultsTitle = document.getElementById('search-results-title');

      function executeSearch() {
        const keyword = searchInput.value.trim().toLowerCase();
        if (!keyword) {
          resultsSection.classList.add('hidden');
          return;
        }
        const matched = PRODUCTS.filter(p =>
          p.name.toLowerCase().includes(keyword) ||
          p.catLabel.toLowerCase().includes(keyword) ||
          p.desc.toLowerCase().includes(keyword)
        );
        resultsSection.classList.remove('hidden');
        resultsTitle.textContent = `Kết quả tìm kiếm cho "${searchInput.value.trim()}" (${matched.length} xe/dịch vụ)`;
        if (matched.length === 0) {
          resultsGrid.innerHTML = `<div class="col-span-full py-6 text-center text-xs sm:text-sm text-slate-500">Không tìm thấy dòng xe phù hợp. Vui lòng gọi <strong>0905.683.316</strong> để được kiểm tra xe trống nhanh nhất.</div>`;
        } else {
          resultsGrid.innerHTML = matched.map(createProductCardHTML).join('');
        }
        resultsSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }

      searchForm.addEventListener('submit', (e) => {
        e.preventDefault();
        executeSearch();
      });

      document.getElementById('clear-search-btn').addEventListener('click', () => {
        searchInput.value = '';
        resultsSection.classList.add('hidden');
      });

      // 7. Gửi form yêu cầu và báo giá trang chủ
      document.getElementById('quote-form').addEventListener('submit', (e) => {
        e.preventDefault();
        const name = document.getElementById('q-name').value.trim();
        const phone = document.getElementById('q-phone').value.trim();
        const service = document.getElementById('q-service').value;
        if (!name || !phone) {
          showToast('Vui lòng nhập đầy đủ họ tên và số điện thoại.');
          return;
        }
        showToast(`Cảm ơn ${name}! Yêu cầu báo giá "${service}" đã được gửi. Hotline 0905.683.316 sẽ liên hệ sớm!`);
        e.target.reset();
      });
    });
  </script>
</body>
</html>
