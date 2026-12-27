<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
  <title>Công Ty TNHH Quảng Cáo A Tân | Thi Công Bảng Hiệu Chuyên Nghiệp Đà Nẵng - quangcaoatan.com</title>
  <meta name="description" content="Công Ty TNHH Quảng Cáo A Tân (quangcaoatan.com) chuyên thiết kế, thi công bảng hiệu chữ nổi Mica, Inox, mặt dựng Alu, hộp đèn, LED ma trận, Neon Sign tại Đà Nẵng. Hotline: 0905.111.638.">

  <!-- Favicon & Thumbnail (Open Graph) sử dụng Logo trang web khi chia sẻ link -->
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1sKvt7slCzq6yxQxpsrEAM7KFLcciSZl2=w400">
  <meta property="og:type" content="website">
  <meta property="og:url" content="https://quangcaoatan.com/">
  <meta property="og:site_name" content="Công Ty TNHH Quảng Cáo A Tân">
  <meta property="og:title" content="Công Ty TNHH QUẢNG CÁO A TÂN - Thiết Kế & Thi Công Bảng Hiệu Đà Nẵng">
  <meta property="og:description" content="Chuyên bảng hiệu chữ nổi, hộp đèn, mặt dựng Alu, đèn LED, Neon Sign, vách CNC. Địa chỉ: 225 Chu Huy Mân, Phường Sơn Trà, TP Đà Nẵng. Hotline: 0905.111.638.">
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1sKvt7slCzq6yxQxpsrEAM7KFLcciSZl2=w800">
  <meta property="og:image:width" content="800">
  <meta property="og:image:height" content="800">
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="Công Ty TNHH QUẢNG CÁO A TÂN - quangcaoatan.com">
  <meta name="twitter:description" content="Thi công bảng hiệu quảng cáo chuyên nghiệp tại Đà Nẵng - Hotline: 0905.111.638">
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1sKvt7slCzq6yxQxpsrEAM7KFLcciSZl2=w800">

  <!-- Google Fonts: Inter (Chuẩn hiển thị tiếng Việt sắc nét) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <style>
    /* =========================================================================
       BIẾN MÀU THƯƠNG HIỆU (ĐỒNG BỘ THEO TÔNG LOGO QUẢNG CÁO A TÂN)
       Dễ dàng chỉnh sửa 1 dòng khi dựng lại trên Flatsome -> Customize -> Colors
       ========================================================================= */
    :root {
      --brand-primary: #c81e1e;       /* Đỏ thương hiệu nổi bật */
      --brand-primary-dark: #991b1b;  /* Đỏ đậm khi hover */
      --brand-secondary: #1e293b;     /* Xanh than kiến trúc */
      --brand-accent: #f59e0b;        /* Vàng kim loại điểm nhấn */
      --bg-light: #f7f8fa;            /* Nền xám sáng chuẩn Flatsome */
      --text-main: #222222;           /* Màu chữ chính */
      --text-muted: #666666;          /* Màu chữ phụ */
      --border-soft: #e5e7eb;         /* Đường viền mảnh */
    }

    /* Chống tràn viền ngang tuyệt đối trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      overflow-x: hidden;
      width: 100%;
      max-width: 100%;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      color: var(--text-main);
      background-color: #ffffff;
      margin: 0;
      padding: 0;
      overflow-x: hidden;
      width: 100%;
      max-width: 100%;
      -webkit-font-smoothing: antialiased;
    }

    /* Khung bao chính: Chiều ngang máy tính = 98% màn hình, điện thoại = 100% không lệch */
    .site-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }

    @media (min-width: 1024px) {
      .site-container {
        width: 98%;
        max-width: 98%;
        padding-left: 16px;
        padding-right: 16px;
      }
    }

    /* =========================================================================
       BANNER SLIDER CHUẨN KÍCH THƯỚC TỶ LỆ
       - Điện thoại: Tỷ lệ 300 x 250 px (6/5)
       - Máy tính: Tỷ lệ 1920 x 1000 px
       ========================================================================= */
    .hero-slider-box {
      position: relative;
      width: 100%;
      overflow: hidden;
      background-color: #111827;
      border-radius: 10px;
      aspect-ratio: 300 / 250;
    }

    @media (min-width: 768px) {
      .hero-slider-box {
        aspect-ratio: 1920 / 1000;
      }
    }

    .hero-track {
      display: flex;
      width: 100%;
      height: 100%;
      transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
    }

    .hero-slide {
      flex: 0 0 100%;
      width: 100%;
      height: 100%;
      position: relative;
      overflow: hidden;
    }

    /* Nội dung chữ trong banner cách xa mọi viền, không bao giờ thiếu chữ */
    .hero-content-safe {
      position: relative;
      z-index: 10;
      width: 100%;
      height: 100%;
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 24px 36px;
    }

    @media (min-width: 640px) {
      .hero-content-safe {
        padding: 36px 56px;
      }
    }

    @media (min-width: 1024px) {
      .hero-content-safe {
        padding: 64px 110px;
      }
    }

    /* =========================================================================
       DANH MỤC THANH ĐIỀU HƯỚNG (MÁY TÍNH 1 HÀNG KHÔNG XUỐNG DÒNG TÊN DANH MỤC)
       ========================================================================= */
    .desktop-nav-link {
      white-space: nowrap;
      display: inline-flex;
      align-items: center;
      gap: 4px;
      font-size: 12px;
      font-weight: 700;
      letter-spacing: 0.02em;
      padding: 11px 10px;
      color: #ffffff;
      transition: background-color 0.2s ease, color 0.2s ease;
      text-transform: uppercase;
      flex-shrink: 0;
    }

    @media (min-width: 1280px) {
      .desktop-nav-link {
        font-size: 13px;
        padding: 12px 14px;
      }
    }

    .desktop-nav-link:hover {
      background-color: var(--brand-primary-dark);
      color: #fde68a;
    }

    /* Dropdown menu chuẩn Flatsome */
    .nav-dropdown-wrapper {
      position: relative;
    }

    .nav-dropdown-panel {
      opacity: 0;
      visibility: hidden;
      transform: translateY(8px);
      transition: all 0.2s ease;
      position: absolute;
      top: 100%;
      left: 0;
      z-index: 60;
      background: #ffffff;
      border: 1px solid #e5e7eb;
      border-top: 3px solid var(--brand-accent);
      border-radius: 0 0 10px 10px;
      box-shadow: 0 16px 32px rgba(0, 0, 0, 0.14);
    }

    .nav-dropdown-wrapper:hover .nav-dropdown-panel,
    .nav-dropdown-wrapper:focus-within .nav-dropdown-panel {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* Thanh cuộn danh mục nhanh trên điện thoại */
    .hide-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .hide-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* =========================================================================
       TIÊU ĐỀ DANH MỤC & THẺ SẢN PHẨM CHUẨN FLATSOME
       ========================================================================= */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #ececec;
      margin-bottom: 16px;
      padding-bottom: 8px;
      gap: 8px;
    }

    .flatsome-section-title h2 {
      position: relative;
      font-size: 14px;
      font-weight: 800;
      text-transform: uppercase;
      color: var(--brand-secondary);
      margin: 0;
      padding-bottom: 8px;
      margin-bottom: -10px;
      border-bottom: 2px solid var(--brand-primary);
      line-height: 1.3;
    }

    @media (min-width: 768px) {
      .flatsome-section-title h2 {
        font-size: 16px;
      }
    }

    /* Thẻ sản phẩm Flatsome: chữ nhỏ gọn, không tràn viền, không cắt chữ */
    .fl-product-card {
      background: #ffffff;
      border: 1px solid #ececec;
      border-radius: 8px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      height: 100%;
      transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
    }

    .fl-product-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 22px rgba(0, 0, 0, 0.08);
      border-color: #d1d5db;
    }

    /* Nhãn % giảm giá góc trái trên chuẩn Flatsome */
    .fl-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      background-color: var(--brand-primary);
      color: #ffffff;
      font-size: 11px;
      font-weight: 700;
      width: 38px;
      height: 38px;
      border-radius: 9999px;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 6px rgba(200, 30, 30, 0.35);
      line-height: 1;
    }

    @media (min-width: 768px) {
      .fl-sale-badge {
        width: 42px;
        height: 42px;
        font-size: 12px;
      }
    }

    /* Tên sản phẩm chuẩn Flatsome: chữ nhỏ, hiển thị ĐẦY ĐỦ không cắt thiếu chữ */
    .fl-product-title {
      font-size: 12.5px;
      line-height: 1.4;
      font-weight: 600;
      color: #1f2937;
      word-break: break-word;
      overflow-wrap: anywhere;
    }

    @media (min-width: 768px) {
      .fl-product-title {
        font-size: 13.5px;
      }
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
    @keyframes pulseRing {
      0% { box-shadow: 0 0 0 0 rgba(200, 30, 30, 0.55); }
      70% { box-shadow: 0 0 0 12px rgba(200, 30, 30, 0); }
      100% { box-shadow: 0 0 0 0 rgba(200, 30, 30, 0); }
    }
    .hotline-pulse {
      animation: pulseRing 2s infinite;
    }
  </style>
</head>

<body class="bg-white text-gray-800">

  <!-- =========================================================================
       HEADER CHUẨN FLATSOME
       - Hàng trên: Logo (nhỏ gọn) + Thanh tìm kiếm + Giỏ hàng (KHÔNG để nút Gọi ngay)
       - Hàng dưới: Thanh danh mục viết liền 1 hàng trên máy tính
       ========================================================================= -->
  <header class="sticky top-0 z-50 bg-white shadow-sm w-full">

    <!-- HÀNG 1: LOGO - TÌM KIẾM - GIỎ HÀNG -->
    <div class="border-b border-gray-100 bg-white">
      <div class="site-container py-2.5 flex items-center justify-between gap-2 md:gap-6">

        <!-- Nút mở menu trên điện thoại -->
        <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục"
          class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-gray-200 text-gray-700 hover:bg-gray-50 flex-shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
          </svg>
        </button>

        <!-- Logo công ty (chỉnh gọn nhỏ tinh tế) -->
        <a href="#trang-chu" class="flex items-center gap-2.5 flex-shrink-0 min-w-0">
          <img
            src="https://lh3.googleusercontent.com/d/1sKvt7slCzq6yxQxpsrEAM7KFLcciSZl2=w400"
            data-drive-id="1sKvt7slCzq6yxQxpsrEAM7KFLcciSZl2"
            alt="Logo Công Ty TNHH Quảng Cáo A Tân"
            onerror="handleDriveImgError(this, 'A TAN')"
            class="h-9 sm:h-10 md:h-11 w-auto max-w-[110px] sm:max-w-[130px] object-contain rounded"
          >
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-[13px] md:text-[14px] font-extrabold tracking-tight" style="color: var(--brand-primary);">QUẢNG CÁO A TÂN</span>
            <span class="text-[10.5px] text-gray-500 font-medium">quangcaoatan.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm (Hiển thị trực tiếp trên máy tính, gọn trên tablet) -->
        <form id="desktopSearchForm" class="hidden md:flex flex-1 max-w-xl items-center">
          <div class="relative w-full flex">
            <input
              id="desktopSearchInput"
              type="text"
              placeholder="Tìm bảng hiệu chữ nổi, hộp đèn, mặt dựng Alu, Neon Sign..."
              class="w-full pl-4 pr-12 py-2 text-[13px] bg-gray-50 border border-gray-300 rounded-l-lg focus:outline-none focus:bg-white focus:border-red-600 transition"
            >
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="px-4 py-2 text-white rounded-r-lg font-semibold text-[13px] flex items-center gap-1.5 transition hover:opacity-90 flex-shrink-0"
              style="background-color: var(--brand-primary);"
            >
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z"/>
              </svg>
              <span class="hidden lg:inline">Tìm</span>
            </button>
          </div>
        </form>

        <!-- Cụm nút bên phải: Nút tìm kiếm (mobile) + Giỏ hàng -->
        <div class="flex items-center gap-2 flex-shrink-0">
          <!-- Nút bật ô tìm kiếm trên điện thoại -->
          <button id="mobileSearchToggle" type="button" aria-label="Tìm kiếm sản phẩm"
            class="md:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-gray-200 text-gray-700 hover:bg-gray-50">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z"/>
            </svg>
          </button>

          <!-- Nút Giỏ hàng chuẩn Flatsome -->
          <button id="openCartBtn" type="button"
            class="relative flex items-center gap-2 px-3 py-2 rounded-lg border border-gray-200 hover:border-red-500 hover:bg-red-50/40 transition text-gray-800">
            <span class="hidden sm:inline text-[12.5px] font-bold uppercase tracking-tight">Giỏ hàng</span>
            <div class="relative">
              <svg class="w-5 h-5" style="color: var(--brand-primary);" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
              </svg>
              <span id="cartBadge"
                class="absolute -top-2 -right-2.5 min-w-[18px] h-[18px] px-1 text-[10px] font-bold text-white rounded-full flex items-center justify-center"
                style="background-color: var(--brand-primary);">0</span>
            </div>
          </button>
        </div>
      </div>

      <!-- Ô tìm kiếm xổ xuống trên điện thoại -->
      <div id="mobileSearchBar" class="hidden md:hidden px-3 pb-2.5">
        <form id="mobileSearchForm" class="flex w-full">
          <input
            id="mobileSearchInput"
            type="text"
            placeholder="Tìm bảng hiệu, hộp đèn, chữ nổi..."
            class="w-full px-3 py-2 text-[13px] bg-gray-50 border border-gray-300 rounded-l-lg focus:outline-none focus:border-red-600"
          >
          <button type="submit"
            class="px-4 py-2 text-white text-[13px] font-semibold rounded-r-lg flex-shrink-0"
            style="background-color: var(--brand-primary);">
            Tìm
          </button>
        </form>
      </div>
    </div>

    <!-- HÀNG 2: THANH DANH MỤC TRÊN MÁY TÍNH (VIẾT LIỀN 1 HÀNG, KHÔNG XUỐNG DÒNG) -->
    <nav class="hidden lg:block w-full" style="background-color: var(--brand-primary);">
      <div class="site-container">
        <ul class="flex items-center justify-center flex-nowrap gap-1 xl:gap-3 m-0 p-0 list-none">
          <li>
            <a href="#trang-chu" class="desktop-nav-link">TRANG CHỦ</a>
          </li>
          <li>
            <a href="#gioi-thieu" class="desktop-nav-link">GIỚI THIỆU</a>
          </li>

          <!-- Danh mục xổ xuống: DỊCH VỤ / LOẠI BẢNG HIỆU -->
          <li class="nav-dropdown-wrapper">
            <a href="#dich-vu" class="desktop-nav-link">
              <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
              <svg class="w-3.5 h-3.5 opacity-90" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
              </svg>
            </a>
            <!-- Mega Menu 3 cột gọn đẹp dễ bấm -->
            <div class="nav-dropdown-panel w-[760px] p-5 left-1/2 -translate-x-1/2">
              <div class="grid grid-cols-3 gap-5 text-[12.5px]">
                <div>
                  <a href="#cat-chu-noi" class="block font-extrabold uppercase text-[12px] mb-2 pb-1 border-b border-gray-100" style="color: var(--brand-primary);">Bảng hiệu chữ nổi</a>
                  <ul class="space-y-1.5 text-gray-700">
                    <li><a href="#cat-chu-noi" class="hover:text-red-600 block">• Chữ nổi Mica (có đèn / không đèn)</a></li>
                    <li><a href="#cat-chu-noi" class="hover:text-red-600 block">• Chữ nổi Inox (vàng gương, xước, đồng)</a></li>
                    <li><a href="#cat-chu-noi" class="hover:text-red-600 block">• Chữ nổi Tôn sơn tĩnh điện</a></li>
                    <li><a href="#cat-chu-noi" class="hover:text-red-600 block">• Chữ nổi Alu</a></li>
                  </ul>

                  <a href="#cat-hop-den" class="block font-extrabold uppercase text-[12px] mt-4 mb-2 pb-1 border-b border-gray-100" style="color: var(--brand-primary);">Bảng hiệu hộp đèn</a>
                  <ul class="space-y-1.5 text-gray-700">
                    <li><a href="#cat-hop-den" class="hover:text-red-600 block">• Hộp đèn bạt Hiflex / bạt 3M</a></li>
                    <li><a href="#cat-hop-den" class="hover:text-red-600 block">• Hộp đèn Mica hút nổi</a></li>
                    <li><a href="#cat-hop-den" class="hover:text-red-600 block">• Hộp đèn siêu mỏng (tranh điện)</a></li>
                    <li><a href="#cat-hop-den" class="hover:text-red-600 block">• Hộp đèn LED vẫy</a></li>
                  </ul>
                </div>

                <div>
                  <a href="#cat-led" class="block font-extrabold uppercase text-[12px] mb-2 pb-1 border-b border-gray-100" style="color: var(--brand-primary);">Bảng hiệu đèn LED & Điện tử</a>
                  <ul class="space-y-1.5 text-gray-700">
                    <li><a href="#cat-led" class="hover:text-red-600 block">• Bảng hiệu LED ma trận (chạy chữ)</a></li>
                    <li><a href="#cat-led" class="hover:text-red-600 block">• Đèn LED Neon Sign nghệ thuật</a></li>
                    <li><a href="#cat-led" class="hover:text-red-600 block">• Màn hình LED quảng cáo</a></li>
                  </ul>

                  <a href="#cat-mat-dung" class="block font-extrabold uppercase text-[12px] mt-4 mb-2 pb-1 border-b border-gray-100" style="color: var(--brand-primary);">Mặt dựng & Nội ngoại thất</a>
                  <ul class="space-y-1.5 text-gray-700">
                    <li><a href="#cat-mat-dung" class="hover:text-red-600 block">• Ốp mặt dựng Alu (Aluminium)</a></li>
                    <li><a href="#cat-mat-dung" class="hover:text-red-600 block">• Vách ngăn CNC / Cắt khắc Laser</a></li>
                    <li><a href="#cat-mat-dung" class="hover:text-red-600 block">• Tranh dán tường, decal kính</a></li>
                  </ul>
                </div>

                <div class="bg-gray-50 p-3.5 rounded-lg">
                  <a href="#cat-nganh-nghe" class="block font-extrabold uppercase text-[12px] mb-2 pb-1 border-b border-gray-200" style="color: var(--brand-primary);">Dịch vụ theo ngành nghề</a>
                  <ul class="space-y-2 text-gray-700">
                    <li><a href="#cat-nganh-nghe" class="hover:text-red-600 block">• Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                    <li><a href="#cat-nganh-nghe" class="hover:text-red-600 block">• Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a></li>
                    <li><a href="#cat-nganh-nghe" class="hover:text-red-600 block">• Bảng hiệu Shop thời trang / Showroom</a></li>
                    <li><a href="#cat-nganh-nghe" class="hover:text-red-600 block">• Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a></li>
                  </ul>
                </div>
              </div>
            </div>
          </li>

          <!-- Danh mục xổ xuống: DỰ ÁN ĐÃ LÀM -->
          <li class="nav-dropdown-wrapper">
            <a href="#du-an" class="desktop-nav-link">
              <span>DỰ ÁN ĐÃ LÀM</span>
              <svg class="w-3.5 h-3.5 opacity-90" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
              </svg>
            </a>
            <div class="nav-dropdown-panel w-64 py-2">
              <a href="#du-an" class="block px-4 py-2 text-[12.5px] text-gray-700 hover:bg-red-50 hover:text-red-700 font-medium">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
              <a href="#du-an" class="block px-4 py-2 text-[12.5px] text-gray-700 hover:bg-red-50 hover:text-red-700 font-medium">Hộp đèn / LED vẫy</a>
              <a href="#du-an" class="block px-4 py-2 text-[12.5px] text-gray-700 hover:bg-red-50 hover:text-red-700 font-medium">Backdrop lễ tân / Văn phòng</a>
              <a href="#du-an" class="block px-4 py-2 text-[12.5px] text-gray-700 hover:bg-red-50 hover:text-red-700 font-medium">Chữ nổi nghệ thuật / Neon Sign</a>
            </div>
          </li>

          <li>
            <a href="#bang-gia" class="desktop-nav-link">BẢNG GIÁ</a>
          </li>
          <li>
            <a href="#tin-tuc" class="desktop-nav-link">TIN TỨC</a>
          </li>
          <li>
            <a href="#lien-he" class="desktop-nav-link">LIÊN HỆ</a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- THANH DANH MỤC CUỘN NGANG NHANH TRÊN ĐIỆN THOẠI (GỌN ĐẸP, KHÔNG XUỐNG DÒNG) -->
    <div class="lg:hidden w-full border-t border-red-800/20" style="background-color: var(--brand-primary);">
      <div class="flex items-center overflow-x-auto hide-scrollbar px-2 py-1.5 gap-1">
        <a href="#trang-chu" class="whitespace-nowrap px-2.5 py-1 text-[11.5px] font-bold text-white rounded hover:bg-red-800">TRANG CHỦ</a>
        <a href="#gioi-thieu" class="whitespace-nowrap px-2.5 py-1 text-[11.5px] font-bold text-white rounded hover:bg-red-800">GIỚI THIỆU</a>
        <a href="#dich-vu" class="whitespace-nowrap px-2.5 py-1 text-[11.5px] font-bold text-white rounded hover:bg-red-800">DỊCH VỤ</a>
        <a href="#du-an" class="whitespace-nowrap px-2.5 py-1 text-[11.5px] font-bold text-white rounded hover:bg-red-800">DỰ ÁN</a>
        <a href="#bang-gia" class="whitespace-nowrap px-2.5 py-1 text-[11.5px] font-bold text-white rounded hover:bg-red-800">BẢNG GIÁ</a>
        <a href="#tin-tuc" class="whitespace-nowrap px-2.5 py-1 text-[11.5px] font-bold text-white rounded hover:bg-red-800">TIN TỨC</a>
        <a href="#lien-he" class="whitespace-nowrap px-2.5 py-1 text-[11.5px] font-bold text-white rounded hover:bg-red-800">LIÊN HỆ</a>
      </div>
    </div>
  </header>

  <!-- =========================================================================
       MENU NGĂN KÉO TRÊN ĐIỆN THOẠI (MOBILE DRAWER)
       ========================================================================= -->
  <div id="mobileDrawerOverlay" class="fixed inset-0 bg-black/50 z-[70] hidden"></div>
  <aside id="mobileDrawer"
    class="fixed top-0 left-0 h-full w-[82%] max-w-[320px] bg-white z-[80] shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between px-4 py-3 border-b border-gray-100" style="background-color: var(--brand-primary);">
      <span class="text-white font-bold text-[13.5px] uppercase tracking-wide">Danh mục trang web</span>
      <button id="closeMobileDrawer" type="button" class="text-white p-1 rounded hover:bg-white/10" aria-label="Đóng menu">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
        </svg>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto py-2">
      <a href="#trang-chu" class="mobile-nav-item block px-4 py-2.5 text-[13px] font-bold text-gray-800 border-b border-gray-100">TRANG CHỦ</a>
      <a href="#gioi-thieu" class="mobile-nav-item block px-4 py-2.5 text-[13px] font-bold text-gray-800 border-b border-gray-100">GIỚI THIỆU</a>

      <!-- Accordion Dịch vụ -->
      <div class="border-b border-gray-100">
        <button type="button" class="mobile-accordion-btn w-full flex items-center justify-between px-4 py-2.5 text-[13px] font-bold text-gray-800">
          <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
          <svg class="w-4 h-4 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
          </svg>
        </button>
        <div class="hidden bg-gray-50 px-4 py-2 space-y-2 text-[12.5px] text-gray-700">
          <a href="#cat-chu-noi" class="mobile-nav-item block py-1 font-medium hover:text-red-600">• Bảng hiệu chữ nổi (Mica, Inox, Tôn, Alu)</a>
          <a href="#cat-hop-den" class="mobile-nav-item block py-1 font-medium hover:text-red-600">• Bảng hiệu hộp đèn (Hiflex, Hút nổi, LED vẫy)</a>
          <a href="#cat-led" class="mobile-nav-item block py-1 font-medium hover:text-red-600">• Bảng hiệu đèn LED & Điện tử</a>
          <a href="#cat-mat-dung" class="mobile-nav-item block py-1 font-medium hover:text-red-600">• Mặt dựng Alu & Trang trí nội ngoại thất</a>
          <a href="#cat-nganh-nghe" class="mobile-nav-item block py-1 font-medium hover:text-red-600">• Dịch vụ theo ngành nghề (Spa, Cafe, Shop, Cty)</a>
        </div>
      </div>

      <!-- Accordion Dự án -->
      <div class="border-b border-gray-100">
        <button type="button" class="mobile-accordion-btn w-full flex items-center justify-between px-4 py-2.5 text-[13px] font-bold text-gray-800">
          <span>DỰ ÁN ĐÃ LÀM</span>
          <svg class="w-4 h-4 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
          </svg>
        </button>
        <div class="hidden bg-gray-50 px-4 py-2 space-y-2 text-[12.5px] text-gray-700">
          <a href="#du-an" class="mobile-nav-item block py-1 hover:text-red-600">• Bảng hiệu mặt tiền / Mặt dựng Alu</a>
          <a href="#du-an" class="mobile-nav-item block py-1 hover:text-red-600">• Hộp đèn / LED vẫy</a>
          <a href="#du-an" class="mobile-nav-item block py-1 hover:text-red-600">• Backdrop lễ tân / Văn phòng</a>
          <a href="#du-an" class="mobile-nav-item block py-1 hover:text-red-600">• Chữ nổi nghệ thuật / Neon Sign</a>
        </div>
      </div>

      <a href="#bang-gia" class="mobile-nav-item block px-4 py-2.5 text-[13px] font-bold text-gray-800 border-b border-gray-100">BẢNG GIÁ</a>
      <a href="#tin-tuc" class="mobile-nav-item block px-4 py-2.5 text-[13px] font-bold text-gray-800 border-b border-gray-100">TIN TỨC</a>
      <a href="#lien-he" class="mobile-nav-item block px-4 py-2.5 text-[13px] font-bold text-gray-800 border-b border-gray-100">LIÊN HỆ</a>
    </div>

    <div class="p-4 border-t border-gray-100 bg-gray-50 text-[12px] text-gray-600 space-y-1">
      <div class="font-bold text-gray-800">CÔNG TY TNHH QUẢNG CÁO A TÂN</div>
      <div>225 Chu Huy Mân, Phường Sơn Trà, TP Đà Nẵng</div>
      <div class="font-semibold" style="color: var(--brand-primary);">Hotline / Zalo: 0905.111.638</div>
    </div>
  </aside>

  <!-- =========================================================================
       KHU VỰC KẾT QUẢ TÌM KIẾM (CHỈ HIỂN THỊ KHI NGƯỜI DÙNG TÌM KIẾM)
       ========================================================================= -->
  <section id="searchResultsSection" class="hidden py-6 bg-gray-50 border-b border-gray-200">
    <div class="site-container">
      <div class="flex items-center justify-between mb-4">
        <h2 id="searchResultsHeading" class="text-[15px] font-bold text-gray-800">Kết quả tìm kiếm</h2>
        <button id="clearSearchBtn" type="button"
          class="text-[12.5px] font-semibold px-3 py-1.5 rounded-lg bg-white border border-gray-300 hover:bg-gray-100">
          Đóng tìm kiếm
        </button>
      </div>
      <div id="searchResultsGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 md:gap-4"></div>
    </div>
  </section>

  <!-- =========================================================================
       MAIN CONTENT (CHUẨN CẤU TRÚC SECTION -> ROW -> COL CỦA FLATSOME UX BUILDER)
       ========================================================================= -->
  <main id="trang-chu" class="w-full">

    <!-- 1. BANNER TỰ TRƯỢT 2 ẢNH (TỰ ĐỘNG TRƯỢT 3 GIÂY)
         - Desktop: tỷ lệ 1920 x 1000 px
         - Mobile: tỷ lệ 300 x 250 px
         - Hình ảnh & chữ nằm trọn bên trong, chữ nổi bật và cách xa viền -->
    <section class="py-3 md:py-4">
      <div class="site-container">
        <div class="hero-slider-box shadow-md" id="heroSlider">
          <div class="hero-track" id="heroTrack">

            <!-- BANNER 1 -->
            <div class="hero-slide">
              <img
                src="https://lh3.googleusercontent.com/d/1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN=w1920"
                data-drive-id="1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN"
                alt="Thi công bảng hiệu quảng cáo chuyên nghiệp Đà Nẵng - Quảng Cáo A Tân"
                onerror="handleDriveImgError(this, 'QUANG CAO A TAN DA NANG')"
                class="absolute inset-0 w-full h-full object-cover object-center"
              >
              <!-- Lớp phủ tương phản cao giúp chữ nổi bật tuyệt đối -->
              <div class="absolute inset-0 bg-gradient-to-r from-slate-950/90 via-slate-900/75 to-slate-900/45"></div>

              <div class="hero-content-safe">
                <div class="max-w-full md:max-w-2xl space-y-2 sm:space-y-3 md:space-y-5">
                  <div class="inline-block px-2.5 py-1 rounded text-[10px] sm:text-[11px] md:text-[12px] font-bold uppercase tracking-wider text-slate-950"
                    style="background-color: var(--brand-accent);">
                    Công Ty TNHH Quảng Cáo A Tân • Đà Nẵng
                  </div>
                  <h1 class="text-[16px] sm:text-[22px] md:text-[34px] lg:text-[44px] font-extrabold text-white leading-tight drop-shadow">
                    THI CÔNG BẢNG HIỆU QUẢNG CÁO CHUYÊN NGHIỆP
                  </h1>
                  <p class="text-[11px] sm:text-[13px] md:text-[16px] lg:text-[18px] text-gray-100 leading-relaxed font-normal">
                    Chữ nổi Mica, Inox 304, Mặt dựng Alu, Hộp đèn LED sắc nét. Khảo sát tận nơi miễn phí, bảo hành bền đẹp lên đến 5 năm.
                  </p>
                  <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                    <a href="#form-bao-gia"
                      class="px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg text-[11px] sm:text-[12.5px] md:text-[14px] font-bold text-white shadow transition hover:opacity-95"
                      style="background-color: var(--brand-primary);">
                      NHẬN BÁO GIÁ NGAY
                    </a>
                    <a href="#dich-vu"
                      class="px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg text-[11px] sm:text-[12.5px] md:text-[14px] font-bold text-white border border-white/70 hover:bg-white/15 transition">
                      XEM DỊCH VỤ
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <!-- BANNER 2 -->
            <div class="hero-slide">
              <img
                src="https://lh3.googleusercontent.com/d/1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z=w1920"
                data-drive-id="1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z"
                alt="Xưởng gia công chữ nổi CNC Laser Neon Sign tại Đà Nẵng"
                onerror="handleDriveImgError(this, 'XUONG GIA CONG CNC - LED')"
                class="absolute inset-0 w-full h-full object-cover object-center"
              >
              <div class="absolute inset-0 bg-gradient-to-r from-red-950/90 via-slate-950/80 to-slate-900/50"></div>

              <div class="hero-content-safe">
                <div class="max-w-full md:max-w-2xl space-y-2 sm:space-y-3 md:space-y-5">
                  <div class="inline-block px-2.5 py-1 rounded text-[10px] sm:text-[11px] md:text-[12px] font-bold uppercase tracking-wider text-white"
                    style="background-color: var(--brand-primary);">
                    Xưởng Sản Xuất Trực Tiếp • Giá Tận Gốc
                  </div>
                  <h2 class="text-[16px] sm:text-[22px] md:text-[34px] lg:text-[44px] font-extrabold text-white leading-tight drop-shadow">
                    GIA CÔNG CHỮ NỔI CNC - LASER &amp; ĐÈN NEON SIGN
                  </h2>
                  <p class="text-[11px] sm:text-[13px] md:text-[16px] lg:text-[18px] text-gray-100 leading-relaxed font-normal">
                    Giải pháp bảng hiệu trọn gói cho Spa, Quán Cafe, Showroom, Văn phòng. Thi công chuẩn kỹ thuật, chịu nắng gió biển Đà Nẵng.
                  </p>
                  <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                    <a href="#du-an"
                      class="px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg text-[11px] sm:text-[12.5px] md:text-[14px] font-bold text-slate-950 shadow transition hover:opacity-95"
                      style="background-color: var(--brand-accent);">
                      XEM DỰ ÁN THỰC TẾ
                    </a>
                    <a href="#bang-gia"
                      class="px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg text-[11px] sm:text-[12.5px] md:text-[14px] font-bold text-white border border-white/70 hover:bg-white/15 transition">
                      BẢNG GIÁ ƯU ĐÃI
                    </a>
                  </div>
                </div>
              </div>
            </div>

          </div>

          <!-- Nút chuyển slide trái/phải gọn ở sát mép (không đè lên chữ) -->
          <button id="prevSlideBtn" type="button" aria-label="Banner trước"
            class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/40 hover:bg-black/70 text-white flex items-center justify-center transition">
            <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/>
            </svg>
          </button>
          <button id="nextSlideBtn" type="button" aria-label="Banner tiếp theo"
            class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/40 hover:bg-black/70 text-white flex items-center justify-center transition">
            <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/>
            </svg>
          </button>

          <!-- Chấm chỉ báo slide -->
          <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
            <button type="button" data-slide="0" aria-label="Banner 1" class="hero-dot w-6 h-2 rounded-full bg-white transition-all"></button>
            <button type="button" data-slide="1" aria-label="Banner 2" class="hero-dot w-2.5 h-2 rounded-full bg-white/50 transition-all"></button>
          </div>
        </div>
      </div>
    </section>

    <!-- 2. GIỚI THIỆU NGẮN CÔNG TY (UX BUILDER 2 CỘT ĐƠN GIẢN) -->
    <section id="gioi-thieu" class="py-6 md:py-9 bg-gray-50 border-y border-gray-100">
      <div class="site-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-7 space-y-3">
            <div class="flatsome-section-title">
              <h2>GIỚI THIỆU CÔNG TY TNHH QUẢNG CÁO A TÂN</h2>
            </div>
            <p class="text-[13.5px] md:text-[14px] text-gray-700 leading-relaxed">
              <strong>Công Ty TNHH Quảng Cáo A Tân</strong> (Mã số thuế: <strong>0402142533</strong>) là đơn vị chuyên thiết kế, gia công và thi công bảng hiệu quảng cáo, ốp mặt dựng Alu, chữ nổi Mica – Inox, hộp đèn, đèn LED và trang trí nội ngoại thất hàng đầu tại TP. Đà Nẵng.
            </p>
            <p class="text-[13.5px] md:text-[14px] text-gray-700 leading-relaxed">
              Với đội ngũ kỹ thuật tay nghề cao cùng hệ thống máy cắt CNC, Laser hiện đại đặt trực tiếp tại <strong>225 Chu Huy Mân, Phường Sơn Trà, TP Đà Nẵng</strong>, chúng tôi cam kết mang đến công trình sắc nét, bền vững trước khí hậu biển với chi phí tối ưu tận xưởng.
            </p>
          </div>

          <div class="lg:col-span-5 grid grid-cols-2 gap-3">
            <div class="bg-white p-4 rounded-lg border border-gray-200 shadow-sm">
              <div class="text-[18px] md:text-[22px] font-extrabold" style="color: var(--brand-primary);">10+ Năm</div>
              <div class="text-[12px] text-gray-600 mt-0.5 font-medium">Kinh nghiệm thi công tại Đà Nẵng</div>
            </div>
            <div class="bg-white p-4 rounded-lg border border-gray-200 shadow-sm">
              <div class="text-[18px] md:text-[22px] font-extrabold" style="color: var(--brand-primary);">100%</div>
              <div class="text-[12px] text-gray-600 mt-0.5 font-medium">Vật liệu chính hãng, bền đẹp</div>
            </div>
            <div class="bg-white p-4 rounded-lg border border-gray-200 shadow-sm">
              <div class="text-[18px] md:text-[22px] font-extrabold" style="color: var(--brand-primary);">Miễn Phí</div>
              <div class="text-[12px] text-gray-600 mt-0.5 font-medium">Khảo sát đo đạc &amp; lên thiết kế</div>
            </div>
            <div class="bg-white p-4 rounded-lg border border-gray-200 shadow-sm">
              <div class="text-[18px] md:text-[22px] font-extrabold" style="color: var(--brand-primary);">Bảo Hành</div>
              <div class="text-[12px] text-gray-600 mt-0.5 font-medium">Dài hạn lên đến 5 năm uy tín</div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. KHU VỰC DỊCH VỤ / LOẠI BẢNG HIỆU (5 NHÓM SẢN PHẨM CHUẨN FLATSOME)
         - Điện thoại: 2 cột
         - Máy tính: 3-4 cột gọn gàng
         - Được render tự động từ dữ liệu sản phẩm chuẩn bên dưới -->
    <section id="dich-vu" class="py-7 md:py-10 bg-white">
      <div class="site-container space-y-10">

        <!-- Nhóm 1: Bảng hiệu chữ nổi -->
        <div id="cat-chu-noi">
          <div class="flatsome-section-title">
            <h2>BẢNG HIỆU CHỮ NỔI</h2>
            <a href="#form-bao-gia" class="text-[12px] font-semibold hover:underline whitespace-nowrap" style="color: var(--brand-primary);">Báo giá nhanh &rarr;</a>
          </div>
          <div id="grid-chu-noi" class="grid grid-cols-2 lg:grid-cols-4 gap-3 md:gap-4"></div>
        </div>

        <!-- Nhóm 2: Bảng hiệu hộp đèn -->
        <div id="cat-hop-den">
          <div class="flatsome-section-title">
            <h2>BẢNG HIỆU HỘP ĐÈN</h2>
            <a href="#form-bao-gia" class="text-[12px] font-semibold hover:underline whitespace-nowrap" style="color: var(--brand-primary);">Báo giá nhanh &rarr;</a>
          </div>
          <div id="grid-hop-den" class="grid grid-cols-2 lg:grid-cols-4 gap-3 md:gap-4"></div>
        </div>

        <!-- Nhóm 3: Bảng hiệu đèn LED & Điện tử -->
        <div id="cat-led">
          <div class="flatsome-section-title">
            <h2>BẢNG HIỆU ĐÈN LED &amp; ĐIỆN TỬ</h2>
            <a href="#form-bao-gia" class="text-[12px] font-semibold hover:underline whitespace-nowrap" style="color: var(--brand-primary);">Báo giá nhanh &rarr;</a>
          </div>
          <div id="grid-led" class="grid grid-cols-2 md:grid-cols-3 gap-3 md:gap-4"></div>
        </div>

        <!-- Nhóm 4: Mặt dựng & Trang trí nội ngoại thất -->
        <div id="cat-mat-dung">
          <div class="flatsome-section-title">
            <h2>MẶT DỰNG &amp; TRANG TRÍ NỘI NGOẠI THẤT</h2>
            <a href="#form-bao-gia" class="text-[12px] font-semibold hover:underline whitespace-nowrap" style="color: var(--brand-primary);">Báo giá nhanh &rarr;</a>
          </div>
          <div id="grid-mat-dung" class="grid grid-cols-2 md:grid-cols-3 gap-3 md:gap-4"></div>
        </div>

        <!-- Nhóm 5: Dịch vụ theo ngành nghề -->
        <div id="cat-nganh-nghe">
          <div class="flatsome-section-title">
            <h2>DỊCH VỤ THEO NGÀNH NGHỀ</h2>
            <a href="#form-bao-gia" class="text-[12px] font-semibold hover:underline whitespace-nowrap" style="color: var(--brand-primary);">Báo giá nhanh &rarr;</a>
          </div>
          <div id="grid-nganh-nghe" class="grid grid-cols-2 lg:grid-cols-4 gap-3 md:gap-4"></div>
        </div>

      </div>
    </section>

    <!-- 4. DỰ ÁN ĐÃ LÀM (CÔNG TRÌNH THỰC TẾ QUẢNG CÁO A TÂN) -->
    <section id="du-an" class="py-8 md:py-10 bg-gray-50 border-t border-gray-100">
      <div class="site-container">
        <div class="flatsome-section-title">
          <h2>DỰ ÁN ĐÃ LÀM TIÊU BIỂU</h2>
          <a href="#form-bao-gia" class="text-[12px] font-semibold hover:underline whitespace-nowrap" style="color: var(--brand-primary);">Tư vấn dự án &rarr;</a>
        </div>
        <div id="grid-du-an" class="grid grid-cols-2 lg:grid-cols-4 gap-3 md:gap-4"></div>
      </div>
    </section>

    <!-- 5. BẢNG GIÁ THAM KHẢO THI CÔNG BẢNG HIỆU -->
    <section id="bang-gia" class="py-8 md:py-10 bg-white border-t border-gray-100">
      <div class="site-container">
        <div class="flatsome-section-title">
          <h2>BẢNG GIÁ THI CÔNG THAM KHẢO</h2>
          <span class="text-[11.5px] text-gray-500 hidden sm:inline">Báo giá chính xác sau khi khảo sát thực tế miễn phí</span>
        </div>

        <div class="overflow-x-auto rounded-lg border border-gray-200 shadow-sm">
          <table class="w-full text-left border-collapse text-[12.5px] md:text-[13.5px]">
            <thead>
              <tr class="text-white" style="background-color: var(--brand-secondary);">
                <th class="py-3 px-3 md:px-4 font-bold">Hạng mục thi công</th>
                <th class="py-3 px-3 md:px-4 font-bold">Quy cách vật liệu</th>
                <th class="py-3 px-3 md:px-4 font-bold text-right">Đơn giá ưu đãi</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-gray-200 bg-white">
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-3 md:px-4 font-semibold text-gray-800">Ốp mặt dựng Alu ngoài trời</td>
                <td class="py-3 px-3 md:px-4 text-gray-600">Khung sắt mạ kẽm, tấm Alu Alcorest / Trieuchen dày 3mm</td>
                <td class="py-3 px-3 md:px-4 text-right font-bold whitespace-nowrap" style="color: var(--brand-primary);">550.000đ – 750.000đ / m²</td>
              </tr>
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-3 md:px-4 font-semibold text-gray-800">Chữ nổi Mica viền Inox có đèn LED</td>
                <td class="py-3 px-3 md:px-4 text-gray-600">Mặt Mica Đài Loan, hông Inox 304 vàng gương, LED Hàn Quốc</td>
                <td class="py-3 px-3 md:px-4 text-right font-bold whitespace-nowrap" style="color: var(--brand-primary);">1.850.000đ – 2.600.000đ / m²</td>
              </tr>
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-3 md:px-4 font-semibold text-gray-800">Chữ nổi Inox vàng đồng 304</td>
                <td class="py-3 px-3 md:px-4 text-gray-600">Inox 304 không gỉ, uốn nổi 3D sắc nét, chống oxy hóa gió biển</td>
                <td class="py-3 px-3 md:px-4 text-right font-bold whitespace-nowrap" style="color: var(--brand-primary);">2.400.000đ – 3.500.000đ / m²</td>
              </tr>
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-3 md:px-4 font-semibold text-gray-800">Hộp đèn Mica hút nổi (40x60cm)</td>
                <td class="py-3 px-3 md:px-4 text-gray-600">Khung nhôm định hình, in UV 2 mặt, đèn LED chiếu sáng</td>
                <td class="py-3 px-3 md:px-4 text-right font-bold whitespace-nowrap" style="color: var(--brand-primary);">950.000đ – 1.250.000đ / bộ</td>
              </tr>
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-3 md:px-4 font-semibold text-gray-800">Hộp đèn in bạt Hiflex / Hộp đèn LED vẫy</td>
                <td class="py-3 px-3 md:px-4 text-gray-600">Khung sắt hộp chống gỉ, bạt dày xuyên sáng hoặc bóng LED siêu sáng</td>
                <td class="py-3 px-3 md:px-4 text-right font-bold whitespace-nowrap" style="color: var(--brand-primary);">420.000đ – 1.650.000đ</td>
              </tr>
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-3 md:px-4 font-semibold text-gray-800">Đèn LED Neon Sign &amp; Vách ngăn CNC</td>
                <td class="py-3 px-3 md:px-4 text-gray-600">Thiết kế theo yêu cầu, gia công cắt Laser / CNC trực tiếp tại xưởng</td>
                <td class="py-3 px-3 md:px-4 text-right font-bold whitespace-nowrap" style="color: var(--brand-primary);">Từ 650.000đ</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- 6. DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC CHUẨN FLATSOME BLOG POSTS) -->
    <section id="tin-tuc" class="py-8 md:py-10 bg-gray-50 border-t border-gray-100">
      <div class="site-container">
        <div class="flatsome-section-title">
          <h2>TIN TỨC &amp; KINH NGHIỆM LÀM BẢNG HIỆU</h2>
        </div>
        <div id="grid-tin-tuc" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
      </div>
    </section>

    <!-- 7. FORM YÊU CẦU TƯ VẤN & BÁO GIÁ TRANG CHỦ -->
    <section id="form-bao-gia" class="py-8 md:py-10 bg-white border-t border-gray-100">
      <div class="site-container">
        <div class="rounded-xl border border-gray-200 overflow-hidden shadow-sm grid grid-cols-1 lg:grid-cols-12">

          <!-- Cột thông tin hỗ trợ -->
          <div class="lg:col-span-5 p-6 md:p-8 text-white flex flex-col justify-between" style="background-color: var(--brand-secondary);">
            <div class="space-y-4">
              <div class="text-[12px] font-bold uppercase tracking-wider" style="color: var(--brand-accent);">Hỗ trợ tư vấn 24/7</div>
              <h2 class="text-[20px] md:text-[24px] font-extrabold leading-snug">YÊU CẦU KHẢO SÁT &amp; BÁO GIÁ MIỄN PHÍ</h2>
              <p class="text-[13.5px] text-gray-300 leading-relaxed">
                Để lại thông tin loại bảng hiệu và kích thước dự kiến, kỹ thuật viên Quảng Cáo A Tân sẽ liên hệ tư vấn vật liệu phù hợp và gửi báo giá chi tiết trong vòng 15 phút.
              </p>
              <div class="pt-2 space-y-2.5 text-[13px] text-gray-200">
                <div class="flex items-start gap-2.5">
                  <span class="font-bold text-amber-400">Địa chỉ:</span>
                  <span>225 Chu Huy Mân, Phường Sơn Trà, TP Đà Nẵng</span>
                </div>
                <div class="flex items-center gap-2.5">
                  <span class="font-bold text-amber-400">Hotline / Zalo:</span>
                  <a href="tel:0905111638" class="font-bold text-white hover:underline">0905.111.638</a>
                </div>
                <div class="flex items-center gap-2.5">
                  <span class="font-bold text-amber-400">Website:</span>
                  <span>quangcaoatan.com</span>
                </div>
                <div class="flex items-center gap-2.5">
                  <span class="font-bold text-amber-400">Giờ làm việc:</span>
                  <span>Thứ 2 – Thứ 7 (7:30 – 17:30)</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Cột Form nhập liệu -->
          <div class="lg:col-span-7 p-6 md:p-8 bg-white">
            <form id="quoteForm" class="space-y-4">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="qName" class="block text-[12.5px] font-semibold text-gray-700 mb-1">Họ và tên *</label>
                  <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                    class="w-full px-3.5 py-2.5 text-[13.5px] border border-gray-300 rounded-lg focus:outline-none focus:border-red-600">
                </div>
                <div>
                  <label for="qPhone" class="block text-[12.5px] font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                  <input id="qPhone" type="tel" required placeholder="Ví dụ: 0905.xxx.xxx"
                    class="w-full px-3.5 py-2.5 text-[13.5px] border border-gray-300 rounded-lg focus:outline-none focus:border-red-600">
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="qService" class="block text-[12.5px] font-semibold text-gray-700 mb-1">Loại bảng hiệu cần làm</label>
                  <select id="qService"
                    class="w-full px-3.5 py-2.5 text-[13.5px] border border-gray-300 rounded-lg bg-white focus:outline-none focus:border-red-600">
                    <option value="Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)">Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)</option>
                    <option value="Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Hút nổi / LED vẫy)</option>
                    <option value="Bảng hiệu đèn LED ma trận / Neon Sign / Màn hình LED">Đèn LED ma trận / Neon Sign / Màn hình LED</option>
                    <option value="Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D">Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D</option>
                    <option value="Bảng hiệu trọn gói (Spa / Cafe / Shop / Công ty)">Bảng hiệu trọn gói (Spa / Cafe / Shop / Công ty)</option>
                  </select>
                </div>
                <div>
                  <label for="qSize" class="block text-[12.5px] font-semibold text-gray-700 mb-1">Kích thước dự kiến / Địa điểm</label>
                  <input id="qSize" type="text" placeholder="Ví dụ: Ngang 4m x Cao 1.2m tại Sơn Trà"
                    class="w-full px-3.5 py-2.5 text-[13.5px] border border-gray-300 rounded-lg focus:outline-none focus:border-red-600">
                </div>
              </div>

              <div>
                <label for="qNote" class="block text-[12.5px] font-semibold text-gray-700 mb-1">Nội dung yêu cầu chi tiết</label>
                <textarea id="qNote" rows="3" placeholder="Mô tả ý tưởng, màu sắc hoặc yêu cầu tiến độ thi công..."
                  class="w-full px-3.5 py-2.5 text-[13.5px] border border-gray-300 rounded-lg focus:outline-none focus:border-red-600"></textarea>
              </div>

              <button type="submit"
                class="w-full sm:w-auto px-7 py-3 rounded-lg text-white text-[13.5px] font-bold uppercase tracking-wide shadow transition hover:opacity-95"
                style="background-color: var(--brand-primary);">
                GỬI YÊU CẦU BÁO GIÁ
              </button>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- 8. BẢN ĐỒ GOOGLE MAP & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ -->
    <section id="lien-he" class="py-8 md:py-10 bg-gray-50 border-t border-gray-100">
      <div class="site-container">
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">

          <!-- Google Map -->
          <div class="bg-white p-4 rounded-xl border border-gray-200 shadow-sm flex flex-col">
            <div class="flatsome-section-title">
              <h2>BẢN ĐỒ ĐƯỜNG ĐI - 225 CHU HUY MÂN</h2>
              <a href="https://www.google.com/maps/search/?api=1&query=225+Chu+Huy+Mân+Phường+Sơn+Trà+Đà+Nẵng" target="_blank" rel="noopener noreferrer"
                class="text-[12px] font-semibold hover:underline whitespace-nowrap" style="color: var(--brand-primary);">Mở Google Maps</a>
            </div>
            <div class="w-full h-[320px] md:h-[360px] rounded-lg overflow-hidden border border-gray-200 bg-gray-100">
              <iframe
                title="Bản đồ Công Ty TNHH Quảng Cáo A Tân - 225 Chu Huy Mân, Sơn Trà, Đà Nẵng"
                src="https://maps.google.com/maps?q=225%20Chu%20Huy%20M%C3%A2n,%20S%C6%A1n%20Tr%C3%A0,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                width="100%"
                height="100%"
                style="border:0;"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade">
              </iframe>
            </div>
          </div>

          <!-- Fanpage Facebook Quảng Cáo A Tân -->
          <div class="bg-white p-4 rounded-xl border border-gray-200 shadow-sm flex flex-col">
            <div class="flatsome-section-title">
              <h2>FANPAGE FACEBOOK QUẢNG CÁO A TÂN</h2>
              <a href="https://www.facebook.com/quangcaoatan/" target="_blank" rel="noopener noreferrer"
                class="text-[12px] font-semibold hover:underline whitespace-nowrap" style="color: var(--brand-primary);">Truy cập Fanpage</a>
            </div>

            <!-- Khung nhúng Fanpage chính thức Facebook -->
            <div class="w-full h-[320px] md:h-[360px] rounded-lg overflow-hidden border border-gray-200 bg-gray-50 flex flex-col items-center justify-center relative">
              <iframe
                title="Fanpage Facebook Công Ty TNHH Quảng Cáo A Tân"
                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fquangcaoatan%2F&tabs=timeline&width=500&height=360&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                class="w-full h-full border-0 relative z-10"
                scrolling="no"
                frameborder="0"
                allowfullscreen="true"
                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
              </iframe>
              <!-- Nút dự phòng phía dưới nếu trình duyệt chặn cookie bên thứ 3 -->
              <div class="absolute inset-0 flex flex-col items-center justify-center p-6 text-center z-0">
                <img
                  src="https://lh3.googleusercontent.com/d/1sKvt7slCzq6yxQxpsrEAM7KFLcciSZl2=w300"
                  alt="Logo Quảng Cáo A Tân"
                  onerror="handleDriveImgError(this, 'A TAN')"
                  class="h-14 w-auto object-contain mb-3"
                >
                <div class="font-bold text-gray-800 text-[15px]">Quảng Cáo A Tân - Đà Nẵng</div>
                <p class="text-[12.5px] text-gray-500 mt-1 mb-3">Theo dõi các công trình bảng hiệu thực tế mới nhất trên Facebook.</p>
                <a href="https://www.facebook.com/quangcaoatan/" target="_blank" rel="noopener noreferrer"
                  class="px-4 py-2 rounded-lg bg-[#1877F2] text-white text-[13px] font-semibold hover:opacity-90">
                  Xem Fanpage facebook.com/quangcaoatan
                </a>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

  </main>

  <!-- =========================================================================
       FOOTER CHUẨN FLATSOME (GỌN GÀNG, ĐẦY ĐỦ THÔNG TIN PHÁP LÝ)
       ========================================================================= -->
  <footer class="text-gray-300 pt-10 pb-6" style="background-color: var(--brand-secondary);">
    <div class="site-container">
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-slate-700/80 text-[13px]">

        <!-- Cột 1: Thông tin công ty -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://lh3.googleusercontent.com/d/1sKvt7slCzq6yxQxpsrEAM7KFLcciSZl2=w300"
              alt="Logo Công Ty TNHH Quảng Cáo A Tân"
              onerror="handleDriveImgError(this, 'A TAN')"
              class="h-10 w-auto object-contain bg-white rounded p-1"
            >
            <div class="font-extrabold text-white text-[14px] leading-tight">CÔNG TY TNHH<br>QUẢNG CÁO A TÂN</div>
          </div>
          <p class="text-gray-400 leading-relaxed text-[12.5px]">
            Chuyên thiết kế, sản xuất và thi công bảng hiệu quảng cáo, chữ nổi, hộp đèn, mặt dựng Alu và nội ngoại thất uy tín tại Đà Nẵng.
          </p>
          <div class="text-[12.5px] space-y-1">
            <div><strong class="text-white">MST:</strong> 0402142533</div>
            <div><strong class="text-white">Địa chỉ:</strong> 225 Chu Huy Mân, Phường Sơn Trà, TP Đà Nẵng</div>
            <div><strong class="text-white">Hotline / Zalo:</strong> <a href="tel:0905111638" class="text-amber-400 font-bold hover:underline">0905.111.638</a></div>
            <div><strong class="text-white">Website:</strong> quangcaoatan.com</div>
          </div>
        </div>

        <!-- Cột 2: Dịch vụ chính -->
        <div>
          <h3 class="text-white font-bold uppercase text-[13px] mb-3 pb-1.5 border-b border-slate-700">Dịch vụ bảng hiệu</h3>
          <ul class="space-y-2 text-[12.5px]">
            <li><a href="#cat-chu-noi" class="hover:text-amber-400 transition">Bảng hiệu chữ nổi Mica, Inox, Tôn, Alu</a></li>
            <li><a href="#cat-hop-den" class="hover:text-amber-400 transition">Bảng hiệu hộp đèn Hiflex, Hút nổi, LED vẫy</a></li>
            <li><a href="#cat-led" class="hover:text-amber-400 transition">Biển LED ma trận, Neon Sign, Màn hình LED</a></li>
            <li><a href="#cat-mat-dung" class="hover:text-amber-400 transition">Ốp mặt dựng Alu, Vách CNC, Tranh 3D</a></li>
            <li><a href="#cat-nganh-nghe" class="hover:text-amber-400 transition">Bảng hiệu Spa, Cafe, Shop, Công ty</a></li>
          </ul>
        </div>

        <!-- Cột 3: Hỗ trợ khách hàng -->
        <div>
          <h3 class="text-white font-bold uppercase text-[13px] mb-3 pb-1.5 border-b border-slate-700">Liên kết nhanh</h3>
          <ul class="space-y-2 text-[12.5px]">
            <li><a href="#gioi-thieu" class="hover:text-amber-400 transition">Giới thiệu Quảng Cáo A Tân</a></li>
            <li><a href="#du-an" class="hover:text-amber-400 transition">Dự án đã thi công thực tế</a></li>
            <li><a href="#bang-gia" class="hover:text-amber-400 transition">Bảng giá thi công tham khảo</a></li>
            <li><a href="#tin-tuc" class="hover:text-amber-400 transition">Tin tức &amp; Kinh nghiệm chọn bảng hiệu</a></li>
            <li><a href="#form-bao-gia" class="hover:text-amber-400 transition">Gửi yêu cầu khảo sát miễn phí</a></li>
          </ul>
        </div>

        <!-- Cột 4: Kết nối mạng xã hội -->
        <div>
          <h3 class="text-white font-bold uppercase text-[13px] mb-3 pb-1.5 border-b border-slate-700">Kết nối với chúng tôi</h3>
          <p class="text-[12.5px] text-gray-400 mb-3">
            Liên hệ trực tiếp qua Zalo, Facebook hoặc Hotline để xem thêm hàng trăm mẫu bảng hiệu thực tế đã bàn giao.
          </p>
          <div class="flex flex-wrap gap-2">
            <a href="tel:0905111638" class="px-3.5 py-2 rounded-lg text-white text-[12px] font-bold hover:opacity-90 transition" style="background-color: var(--brand-primary);">
              Hotline: 0905.111.638
            </a>
            <a href="https://zalo.me/0905111638" target="_blank" rel="noopener noreferrer" class="px-3.5 py-2 rounded-lg bg-[#0068FF] text-white text-[12px] font-bold hover:opacity-90 transition">
              Chat Zalo
            </a>
            <a href="https://www.facebook.com/quangcaoatan/" target="_blank" rel="noopener noreferrer" class="px-3.5 py-2 rounded-lg bg-[#1877F2] text-white text-[12px] font-bold hover:opacity-90 transition">
              Fanpage Facebook
            </a>
          </div>
        </div>

      </div>

      <div class="pt-5 text-center text-[12px] text-gray-400">
        &copy; 2026 Công Ty TNHH QUẢNG CÁO A TÂN (quangcaoatan.com). Bảo lưu mọi quyền.
      </div>
    </div>
  </footer>

  <!-- =========================================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE)
       Tương thích hoàn hảo trên cả máy tính và điện thoại, không tràn viền
       ========================================================================= -->
  <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-50 flex flex-col items-end gap-2.5">

    <!-- Nút Facebook -->
    <a href="https://www.facebook.com/quangcaoatan/" target="_blank" rel="noopener noreferrer"
      aria-label="Fanpage Facebook Quảng Cáo A Tân"
      class="group flex items-center gap-2 bg-[#1877F2] text-white rounded-full shadow-lg hover:scale-105 transition p-2.5 sm:px-3.5 sm:py-2.5">
      <svg class="w-5 h-5 flex-shrink-0" fill="currentColor" viewBox="0 0 24 24">
        <path d="M22 12.06C22 6.5 17.52 2 12 2S2 6.5 2 12.06c0 5.02 3.66 9.18 8.44 9.94v-7.03H7.9v-2.91h2.54V9.85c0-2.52 1.49-3.91 3.78-3.91 1.09 0 2.24.2 2.24.2v2.47h-1.26c-1.24 0-1.63.78-1.63 1.57v1.88h2.78l-.44 2.91h-2.34V22c4.78-.76 8.43-4.92 8.43-9.94z"/>
      </svg>
      <span class="hidden sm:inline text-[12.5px] font-bold pr-1">Facebook</span>
    </a>

    <!-- Nút Zalo -->
    <a href="https://zalo.me/0905111638" target="_blank" rel="noopener noreferrer"
      aria-label="Chat Zalo Quảng Cáo A Tân"
      class="group flex items-center gap-2 bg-[#0068FF] text-white rounded-full shadow-lg hover:scale-105 transition p-2.5 sm:px-3.5 sm:py-2.5">
      <span class="w-5 h-5 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center flex-shrink-0">Zalo</span>
      <span class="hidden sm:inline text-[12.5px] font-bold pr-1">Zalo Tư Vấn</span>
    </a>

    <!-- Nút Hotline -->
    <a href="tel:0905111638"
      aria-label="Gọi Hotline 0905.111.638"
      class="hotline-pulse flex items-center gap-2 text-white rounded-full shadow-xl hover:scale-105 transition p-2.5 sm:px-4 sm:py-2.5"
      style="background-color: var(--brand-primary);">
      <svg class="w-5 h-5 flex-shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
      </svg>
      <span class="hidden sm:inline text-[12.5px] font-extrabold tracking-tight">0905.111.638</span>
    </a>
  </div>

  <!-- =========================================================================
       MODAL XEM NHANH SẢN PHẨM / DỰ ÁN (FLATSOME QUICK VIEW)
       ========================================================================= -->
  <div id="quickViewModal" class="fixed inset-0 z-[90] hidden items-center justify-center bg-black/60 p-3 sm:p-4">
    <div class="bg-white rounded-xl max-w-2xl w-full overflow-hidden shadow-2xl relative max-h-[90vh] flex flex-col">
      <button id="closeQuickView" type="button" aria-label="Đóng"
        class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-white/90 border border-gray-200 text-gray-700 hover:bg-gray-100 flex items-center justify-center">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
        </svg>
      </button>
      <div id="quickViewBody" class="overflow-y-auto p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- =========================================================================
       MODAL ĐỌC BÀI VIẾT TIN TỨC
       ========================================================================= -->
  <div id="articleModal" class="fixed inset-0 z-[90] hidden items-center justify-center bg-black/60 p-3 sm:p-4">
    <div class="bg-white rounded-xl max-w-2xl w-full overflow-hidden shadow-2xl relative max-h-[88vh] flex flex-col">
      <div class="flex items-center justify-between px-5 py-3.5 border-b border-gray-100">
        <span class="text-[12px] font-bold uppercase" style="color: var(--brand-primary);">Tin tức Quảng Cáo A Tân</span>
        <button id="closeArticleModal" type="button" aria-label="Đóng bài viết"
          class="w-8 h-8 rounded-full bg-gray-100 text-gray-700 hover:bg-gray-200 flex items-center justify-center">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
          </svg>
        </button>
      </div>
      <div id="articleModalBody" class="overflow-y-auto p-5 sm:p-6 space-y-4 text-[14px] leading-relaxed text-gray-700"></div>
    </div>
  </div>

  <!-- =========================================================================
       NGĂN KÉO GIỎ HÀNG CHUẨN FLATSOME (CART DRAWER)
       ========================================================================= -->
  <div id="cartOverlay" class="fixed inset-0 bg-black/50 z-[85] hidden"></div>
  <aside id="cartDrawer"
    class="fixed top-0 right-0 h-full w-[90%] max-w-[380px] bg-white z-[95] shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between px-4 py-3.5 border-b border-gray-200">
      <h3 class="font-extrabold text-[14px] uppercase text-gray-800">Giỏ hàng dự toán</h3>
      <button id="closeCartBtn" type="button" aria-label="Đóng giỏ hàng" class="p-1.5 rounded hover:bg-gray-100 text-gray-600">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
        </svg>
      </button>
    </div>

    <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

    <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
      <div class="flex items-center justify-between text-[14px] font-bold">
        <span class="text-gray-700">Tạm tính:</span>
        <span id="cartSubtotal" style="color: var(--brand-primary);">0đ</span>
      </div>
      <button id="checkoutCartBtn" type="button"
        class="w-full py-2.5 rounded-lg text-white text-[13px] font-bold uppercase shadow transition hover:opacity-95"
        style="background-color: var(--brand-primary);">
        Gửi đơn yêu cầu báo giá
      </button>
    </div>
  </aside>

  <!-- HỘP THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) -->
  <div id="toastBox"
    class="fixed bottom-20 left-1/2 -translate-x-1/2 z-[100] hidden px-4 py-2.5 rounded-lg bg-slate-900 text-white text-[13px] font-medium shadow-xl max-w-[92vw] text-center">
  </div>

  <!-- =========================================================================
       JAVASCRIPT: DỮ LIỆU SẢN PHẨM, DỰ ÁN, TIN TỨC, SLIDER 3 GIÂY, GIỎ HÀNG
       ========================================================================= -->
  <script>
    /**
     * Hàm xử lý fallback thông minh cho ảnh Google Drive
     * Tầng 1: lh3.googleusercontent.com/d/{id}=w800
     * Tầng 2: drive.google.com/thumbnail?id={id}&sz=w800
     * Tầng 3: placeholder an toàn nếu link bị giới hạn quyền truy cập
     */
    function handleDriveImgError(imgEl, fallbackLabel) {
      const stage = imgEl.getAttribute('data-err-stage') || '0';
      const driveId = imgEl.getAttribute('data-drive-id');
      if (stage === '0' && driveId) {
        imgEl.setAttribute('data-err-stage', '1');
        imgEl.src = 'https://drive.google.com/thumbnail?id=' + driveId + '&sz=w800';
      } else {
        imgEl.onerror = null;
        const text = encodeURIComponent(fallbackLabel || 'Quang Cao A Tan');
        imgEl.src = 'https://placehold.co/600x600/f3f4f6/991b1b?text=' + text;
      }
    }

    function driveUrl(id, width) {
      return 'https://lh3.googleusercontent.com/d/' + id + '=w' + (width || 800);
    }

    function formatVND(num) {
      return num.toLocaleString('vi-VN') + 'đ';
    }

    /* =========================================================================
       DỮ LIỆU 18 SẢN PHẨM DỊCH VỤ CHUẨN THEO DANH MỤC YÊU CẦU
       ========================================================================= */
    const PRODUCTS = [
      // 1. Bảng hiệu chữ nổi
      {
        id: 'sp-01',
        categoryKey: 'chu-noi',
        categoryLabel: 'Chữ nổi Mica',
        name: 'Chữ nổi mica vàng, viền inox vàng gương',
        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
        oldPrice: 2450000,
        price: 1950000,
        unit: '/m²',
        desc: 'Mặt chữ nổi Mica Đài Loan màu vàng sang trọng kết hợp viền hông Inox 304 vàng gương sáng bóng, tích hợp LED hắt sáng mặt cực kỳ nổi bật ban đêm.'
      },
      {
        id: 'sp-02',
        categoryKey: 'chu-noi',
        categoryLabel: 'Chữ nổi Inox',
        name: 'Chữ nổi inox vàng đồng 304',
        driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
        oldPrice: 3200000,
        price: 2650000,
        unit: '/m²',
        desc: 'Gia công từ Inox 304 chống gỉ tuyệt đối với khí hậu biển Đà Nẵng. Có tùy chọn vàng gương, trắng xước, vàng đồng sắc nét, bền đẹp trên 10 năm.'
      },
      {
        id: 'sp-03',
        categoryKey: 'chu-noi',
        categoryLabel: 'Chữ nổi Tôn',
        name: 'Chữ Tôn Sơn Tĩnh Điện',
        driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
        oldPrice: 1800000,
        price: 1450000,
        unit: '/m²',
        desc: 'Chữ nổi tôn mạ kẽm phủ sơn tĩnh điện chịu lực cao, chống bong tróc, chuyên dùng cho bảng hiệu kích thước lớn, nóc tòa nhà, nhà xưởng.'
      },
      {
        id: 'sp-04',
        categoryKey: 'chu-noi',
        categoryLabel: 'Chữ nổi Alu',
        name: 'Chữ nổi Alu',
        driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
        oldPrice: 1350000,
        price: 1080000,
        unit: '/m²',
        desc: 'Chữ nổi cắt CNC từ tấm hợp kim nhôm Aluminium nhẹ, bền màu, dễ lắp đặt trên nhiều bề mặt mặt tiền cửa hàng và công ty.'
      },

      // 2. Bảng hiệu hộp đèn
      {
        id: 'sp-05',
        categoryKey: 'hop-den',
        categoryLabel: 'Hộp đèn bạt Hiflex / 3M',
        name: 'Hộp đèn in bạt Hiflex',
        driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
        oldPrice: 680000,
        price: 550000,
        unit: '/m²',
        desc: 'Hộp đèn khung sắt mạ kẽm chắc chắn, in bạt Hiflex xuyên sáng hoặc bạt 3M cao cấp, tiết kiệm chi phí, thi công nhanh trong ngày.'
      },
      {
        id: 'sp-06',
        categoryKey: 'hop-den',
        categoryLabel: 'Hộp đèn Mica hút nổi',
        name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
        oldPrice: 1250000,
        price: 980000,
        unit: '/bộ',
        desc: 'Hộp đèn Mica hút nổi định hình nhiệt (tròn, vuông, chữ nhật, elip), khung nhôm sơn tĩnh điện, in UV 2 mặt sắc nét, thu hút tầm nhìn từ xa.'
      },
      {
        id: 'sp-07',
        categoryKey: 'hop-den',
        categoryLabel: 'Hộp đèn siêu mỏng',
        name: 'Hộp đèn siêu mỏng',
        driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
        oldPrice: 1900000,
        price: 1550000,
        unit: '/m²',
        desc: 'Tranh điện hộp đèn siêu mỏng nắp bật hoặc nắp hít nam châm, dễ dàng thay đổi nội dung menu/poster cho quán trà sữa, nhà hàng, thang máy.'
      },
      {
        id: 'sp-08',
        categoryKey: 'hop-den',
        categoryLabel: 'Hộp đèn LED vẫy',
        name: 'Hộp Đèn LED Vẫy',
        driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
        oldPrice: 1850000,
        price: 1490000,
        unit: '/bộ',
        desc: 'Bảng LED vẫy 2 mặt chạy hiệu ứng nhấp nháy bắt mắt, tiết kiệm điện năng, siêu sáng vào ban đêm giúp thu hút khách qua đường hiệu quả.'
      },

      // 3. Bảng hiệu đèn LED & Điện tử
      {
        id: 'sp-09',
        categoryKey: 'led',
        categoryLabel: 'LED ma trận chạy chữ',
        name: 'Biển LED ma trận',
        driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
        oldPrice: 5200000,
        price: 4350000,
        unit: '/m²',
        desc: 'Biển LED ma trận P10 full color / 3 màu, dễ dàng thay đổi nội dung quảng cáo qua điện thoại Wi-Fi, độ sáng cao hiển thị rõ cả ban ngày.'
      },
      {
        id: 'sp-10',
        categoryKey: 'led',
        categoryLabel: 'Đèn LED Neon Sign',
        name: 'Thi công đèn Neon Sign LED',
        driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
        oldPrice: 1450000,
        price: 1150000,
        unit: '/bộ',
        desc: 'Uốn chữ nghệ thuật bằng dây LED Neon Silicon 12V an toàn, không tỏa nhiệt, màu sắc rực rỡ trang trí quán cafe, studio, shop thời trang.'
      },
      {
        id: 'sp-11',
        categoryKey: 'led',
        categoryLabel: 'Màn hình LED điện tử',
        name: 'Màn hình LED quảng cáo',
        driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
        oldPrice: 14500000,
        price: 12200000,
        unit: '/m²',
        desc: 'Màn hình LED P3, P4, P5 trong nhà và ngoài trời độ phân giải sắc nét, trình chiếu video quảng cáo sống động cho trung tâm, hội trường, mặt tiền.'
      },

      // 4. Mặt dựng & Trang trí nội ngoại thất
      {
        id: 'sp-12',
        categoryKey: 'mat-dung',
        categoryLabel: 'Ốp mặt dựng Alu',
        name: 'Thi công tấm ALu',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        oldPrice: 720000,
        price: 590000,
        unit: '/m²',
        desc: 'Ốp mặt dựng tấm nhôm nhựa Aluminium chính hãng kết cấu khung sắt chịu lực, soi rãnh gấp cạnh chuẩn xác, thẩm mỹ hiện đại và bền thời tiết.'
      },
      {
        id: 'sp-13',
        categoryKey: 'mat-dung',
        categoryLabel: 'Vách ngăn CNC / Laser',
        name: 'Vách ngăn CNC',
        driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
        oldPrice: 1150000,
        price: 890000,
        unit: '/m²',
        desc: 'Gia công cắt khắc CNC, Laser họa tiết tinh xảo trên gỗ MDF, nhựa Pima, Alu, Mica trang trí phòng khách, spa, showroom và văn phòng.'
      },
      {
        id: 'sp-14',
        categoryKey: 'mat-dung',
        categoryLabel: 'Tranh dán tường & Decal kính',
        name: 'Tranh Dán Tường 3D',
        driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
        oldPrice: 380000,
        price: 295000,
        unit: '/m²',
        desc: 'In tranh dán tường 3D khổ lớn mực UV sắc nét và thi công decal mờ, decal dán kính văn phòng chuyên nghiệp, sạch đẹp, bền màu.'
      },

      // 5. Dịch vụ theo ngành nghề
      {
        id: 'sp-15',
        categoryKey: 'nganh-nghe',
        categoryLabel: 'Spa / Thẩm mỹ viện',
        name: 'Bảng Quảng Cáo Spa',
        driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
        oldPrice: 8900000,
        price: 7450000,
        unit: '/trọn gói',
        desc: 'Thiết kế & thi công bảng hiệu Spa, Thẩm mỹ viện phong cách sang trọng kết hợp mặt dựng Alu, chữ nổi Inox vàng gương và đèn chiếu sáng tinh tế.'
      },
      {
        id: 'sp-16',
        categoryKey: 'nganh-nghe',
        categoryLabel: 'Cafe / Trà sữa / Nhà hàng',
        name: 'Bảng hiệu Quán Cafe',
        driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
        oldPrice: 6800000,
        price: 5600000,
        unit: '/trọn gói',
        desc: 'Thi công bảng hiệu quán Cafe, trà sữa, nhà hàng phong cách trẻ trung ấn tượng kết hợp chữ nổi sáng chân, hộp đèn hút nổi và Neon Sign.'
      },
      {
        id: 'sp-17',
        categoryKey: 'nganh-nghe',
        categoryLabel: 'Shop thời trang / Showroom',
        name: 'Bảng hiệu Shop thời trang',
        driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
        oldPrice: 7500000,
        price: 6250000,
        unit: '/trọn gói',
        desc: 'Bảng hiệu mặt tiền shop thời trang, showroom thiết kế chuẩn nhận diện thương hiệu, ánh sáng nổi bật thu hút khách hàng ngay từ cái nhìn đầu tiên.'
      },
      {
        id: 'sp-18',
        categoryKey: 'nganh-nghe',
        categoryLabel: 'Công ty / Văn phòng / Nhà xưởng',
        name: 'Bảng hiệu Công ty',
        driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
        oldPrice: 5500000,
        price: 4550000,
        unit: '/trọn gói',
        desc: 'Thi công bảng hiệu công ty, văn phòng đại diện, nhà xưởng chuyên nghiệp, bền bỉ, đầy đủ biển tên công ty Inox ăn mòn và backdrop lễ tân.'
      }
    ];

    /* =========================================================================
       DỮ LIỆU 4 DỰ ÁN ĐÃ LÀM THỰC TẾ
       ========================================================================= */
    const PROJECTS = [
      {
        id: 'da-01',
        categoryLabel: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
        name: 'Quán sữa chua cô Tây',
        driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
        desc: 'Thi công trọn gói mặt dựng Alu và bảng hiệu mặt tiền chữ nổi sáng đèn nổi bật cho Quán sữa chua cô Tây tại Đà Nẵng.'
      },
      {
        id: 'da-02',
        categoryLabel: 'Hộp đèn / LED vẫy',
        name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
        driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
        desc: 'Hạng mục hộp đèn quảng cáo và hệ thống biển hiệu nhận diện thương hiệu chuẩn sắc nét cho văn phòng bảo hiểm nhân thọ Hàn Quốc.'
      },
      {
        id: 'da-03',
        categoryLabel: 'Backdrop lễ tân / Văn phòng',
        name: 'Backdrop Quầy Lễ Tân',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        desc: 'Thiết kế và lắp đặt vách Backdrop quầy lễ tân kết hợp logo chữ nổi sang trọng, nâng tầm chuyên nghiệp cho không gian văn phòng.'
      },
      {
        id: 'da-04',
        categoryLabel: 'Chữ nổi nghệ thuật / Neon Sign',
        name: 'Chữ nổi nghệ thuật',
        driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
        desc: 'Gia công và lắp đặt chữ nổi nghệ thuật uốn đèn LED tinh xảo, tạo điểm nhấn không gian check-in ấn tượng cho khách hàng.'
      }
    ];

    /* =========================================================================
       DỮ LIỆU BÀI VIẾT TIN TỨC TRANG CHỦ
       ========================================================================= */
    const ARTICLES = [
      {
        id: 'tt-01',
        date: '18/12/2026',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        title: 'Kinh nghiệm chọn vật liệu làm bảng hiệu bền đẹp trước gió biển Đà Nẵng',
        excerpt: 'Khí hậu nắng nóng và hơi muối biển tại Đà Nẵng đòi hỏi kết cấu khung sắt mạ kẽm, tấm Alu ngoài trời và Inox 304 chuẩn chất lượng.',
        content: [
          'Đà Nẵng là thành phố biển có độ ẩm cao và thường xuyên chịu ảnh hưởng của gió bão vào mùa mưa. Do đó, khi làm bảng hiệu quảng cáo ngoài trời, việc chọn vật liệu đạt chuẩn quyết định trực tiếp đến tuổi thọ công trình.',
          'Quảng Cáo A Tân khuyên khách hàng nên sử dụng khung sắt hộp mạ kẽm sơn chống gỉ mối hàn, tấm Alu ngoài trời độ dày nhôm từ 0.21mm trở lên và chữ nổi Inox 304 thay vì Inox 201 để tránh ố vàng.',
          'Ngoài ra, hệ thống đèn LED chiếu sáng cần sử dụng module LED chống nước chuẩn IP65 kết hợp nguồn chống mưa giúp bảng hiệu vận hành ổn định quanh năm.'
        ]
      },
      {
        id: 'tt-02',
        date: '10/12/2026',
        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
        title: 'So sánh chữ nổi Mica viền Inox và chữ nổi Inox 304 nguyên khối',
        excerpt: 'Nên chọn chữ nổi mặt Mica sáng đèn hay Inox vàng đồng? Cùng Quảng Cáo A Tân phân tích ưu điểm và chi phí từng loại.',
        content: [
          'Chữ nổi Mica viền Inox vàng gương là lựa chọn hàng đầu cho các cửa hàng, Spa và showroom hoạt động buổi tối nhờ khả năng phát sáng rực rỡ xuyên qua mặt Mica Đài Loan.',
          'Trong khi đó, chữ nổi Inox 304 nguyên khối (vàng gương, trắng xước, đồng) mang vẻ đẹp sang trọng, đẳng cấp, phù hợp cho trụ sở công ty, khách sạn và backdrop quầy lễ tân.',
          'Tại xưởng Quảng Cáo A Tân, cả hai dòng chữ đều được cắt Laser tự động sắc nét từng milimet và uốn chân bằng máy chuyên dụng giúp đường keo kín khít tuyệt đối.'
        ]
      },
      {
        id: 'tt-03',
        date: '02/12/2026',
        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
        title: 'Bí quyết dùng hộp đèn hút nổi Mica giúp quán Cafe tăng 40% khách ghé',
        excerpt: 'Hộp đèn hút nổi 2 mặt kích thước 40x60cm gắn vuông góc mặt tiền giúp khách đi đường dễ dàng nhận diện thương hiệu từ hai chiều.',
        content: [
          'Đối với các quán Cafe, trà sữa hoặc tiệm nail nằm trên tuyến phố đông xe cộ, bảng hiệu chính đôi khi bị che khuất tầm nhìn bởi cây xanh hoặc xe đậu phía trước.',
          'Lắp đặt thêm 1 bộ hộp đèn hút nổi Mica 2 mặt 40x60cm vuông góc với tường giúp khách di chuyển từ cả hai hướng dễ dàng nhìn thấy logo quán từ khoảng cách 30–50m.',
          'Chi phí đầu tư rất hợp lý chỉ dưới 1 triệu đồng nhưng mang lại hiệu quả nhận diện 24/24 cực kỳ ấn tượng.'
        ]
      },
      {
        id: 'tt-04',
        date: '25/11/2026',
        driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
        title: 'Quy trình thiết kế và thi công bảng hiệu trọn gói tại Quảng Cáo A Tân',
        excerpt: 'Minh bạch từ khâu khảo sát đo đạc miễn phí, dựng phối cảnh 3D trực quan đến sản xuất tại xưởng và bàn giao bảo hành.',
        content: [
          'Bước 1: Tiếp nhận yêu cầu qua Hotline/Zalo 0905.111.638 và cử kỹ thuật đến khảo sát mặt bằng miễn phí tại Đà Nẵng.',
          'Bước 2: Tư vấn phương án vật liệu tối ưu ngân sách, gửi bản vẽ thiết kế phối cảnh 3D cùng báo giá chi tiết không phát sinh.',
          'Bước 3: Gia công trực tiếp tại xưởng 225 Chu Huy Mân bằng máy CNC/Laser hiện đại, lắp đặt an toàn đúng tiến độ cam kết và kích hoạt bảo hành dài hạn.'
        ]
      }
    ];

    /* =========================================================================
       RENDER THẺ SẢN PHẨM CHUẨN FLATSOME (CÓ % GIẢM GIÁ GÓC TRÁI TRÊN)
       ========================================================================= */
    function createProductCardHTML(p) {
      const discountPercent = Math.round(((p.oldPrice - p.price) / p.oldPrice) * 100);
      return `
        <article class="fl-product-card group">
          <div class="relative aspect-square w-full bg-gray-100 overflow-hidden cursor-pointer" onclick="openQuickView('${p.id}')">
            <span class="fl-sale-badge">-${discountPercent}%</span>
            <img
              src="${driveUrl(p.driveId, 600)}"
              data-drive-id="${p.driveId}"
              alt="${p.name}"
              loading="lazy"
              onerror="handleDriveImgError(this, '${p.name.replace(/'/g, '')}')"
              class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-105"
            >
          </div>
          <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between gap-2">
            <div>
              <div class="text-[10px] sm:text-[10.5px] uppercase tracking-wide text-gray-400 font-semibold mb-1">${p.categoryLabel}</div>
              <h3 class="fl-product-title cursor-pointer hover:text-red-700 transition" onclick="openQuickView('${p.id}')">
                ${p.name}
              </h3>
            </div>
            <div class="pt-1 border-t border-gray-100 space-y-2">
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                <span class="text-[11px] text-gray-400 line-through">${formatVND(p.oldPrice)}</span>
                <span class="text-[12.5px] sm:text-[13.5px] font-extrabold" style="color: var(--brand-primary);">${formatVND(p.price)}<span class="text-[10.5px] font-medium text-gray-500">${p.unit}</span></span>
              </div>
              <button type="button" onclick="addToCart('${p.id}')"
                class="w-full py-1.5 px-2 rounded text-[11.5px] sm:text-[12px] font-semibold border border-gray-200 text-gray-700 hover:text-white hover:border-transparent transition"
                onmouseover="this.style.backgroundColor='var(--brand-primary)'"
                onmouseout="this.style.backgroundColor=''">
                + Thêm vào giỏ
              </button>
            </div>
          </div>
        </article>
      `;
    }

    function renderAllCatalogs() {
      const mapping = {
        'chu-noi': document.getElementById('grid-chu-noi'),
        'hop-den': document.getElementById('grid-hop-den'),
        'led': document.getElementById('grid-led'),
        'mat-dung': document.getElementById('grid-mat-dung'),
        'nganh-nghe': document.getElementById('grid-nganh-nghe')
      };

      Object.keys(mapping).forEach(key => {
        const container = mapping[key];
        if (!container) return;
        const items = PRODUCTS.filter(p => p.categoryKey === key);
        container.innerHTML = items.map(createProductCardHTML).join('');
      });

      // Render Dự án đã làm
      const projectGrid = document.getElementById('grid-du-an');
      if (projectGrid) {
        projectGrid.innerHTML = PROJECTS.map(pr => `
          <article class="fl-product-card group cursor-pointer" onclick="openProjectView('${pr.id}')">
            <div class="relative aspect-[4/3] w-full bg-gray-100 overflow-hidden">
              <img
                src="${driveUrl(pr.driveId, 700)}"
                data-drive-id="${pr.driveId}"
                alt="${pr.name}"
                loading="lazy"
                onerror="handleDriveImgError(this, '${pr.name.replace(/'/g, '')}')"
                class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-105"
              >
            </div>
            <div class="p-3 flex flex-col flex-1 justify-between">
              <div>
                <div class="text-[10.5px] font-semibold uppercase tracking-wide mb-1" style="color: var(--brand-primary);">${pr.categoryLabel}</div>
                <h3 class="fl-product-title">${pr.name}</h3>
              </div>
              <div class="mt-2 pt-2 border-t border-gray-100 text-[11.5px] font-semibold text-gray-500 group-hover:text-red-600 transition">
                Xem chi tiết công trình &rarr;
              </div>
            </div>
          </article>
        `).join('');
      }

      // Render Tin tức trang chủ
      const newsGrid = document.getElementById('grid-tin-tuc');
      if (newsGrid) {
        newsGrid.innerHTML = ARTICLES.map(art => `
          <article class="fl-product-card group cursor-pointer" onclick="openArticle('${art.id}')">
            <div class="relative aspect-[16/10] w-full bg-gray-100 overflow-hidden">
              <img
                src="${driveUrl(art.driveId, 600)}"
                data-drive-id="${art.driveId}"
                alt="${art.title}"
                loading="lazy"
                onerror="handleDriveImgError(this, 'Tin tuc A Tan')"
                class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-105"
              >
            </div>
            <div class="p-3.5 flex flex-col flex-1 justify-between space-y-2">
              <div>
                <div class="text-[11px] text-gray-400 font-medium mb-1">${art.date}</div>
                <h3 class="text-[13.5px] font-bold text-gray-800 leading-snug group-hover:text-red-700 transition mb-1.5">${art.title}</h3>
                <p class="text-[12px] text-gray-600 leading-relaxed">${art.excerpt}</p>
              </div>
              <div class="text-[12px] font-bold pt-1" style="color: var(--brand-primary);">Đọc tiếp &rarr;</div>
            </div>
          </article>
        `).join('');
      }
    }

    /* =========================================================================
       SLIDER 2 BANNER TỰ TRƯỢT 3 GIÂY
       ========================================================================= */
    let currentSlide = 0;
    const totalSlides = 2;
    let slideTimer = null;

    function goToSlide(index) {
      currentSlide = (index + totalSlides) % totalSlides;
      const track = document.getElementById('heroTrack');
      if (track) {
        track.style.transform = 'translateX(-' + (currentSlide * 100) + '%)';
      }
      document.querySelectorAll('.hero-dot').forEach((dot, i) => {
        if (i === currentSlide) {
          dot.classList.remove('w-2.5', 'bg-white/50');
          dot.classList.add('w-6', 'bg-white');
        } else {
          dot.classList.remove('w-6', 'bg-white');
          dot.classList.add('w-2.5', 'bg-white/50');
        }
      });
    }

    function startSliderAuto() {
      stopSliderAuto();
      slideTimer = setInterval(() => {
        goToSlide(currentSlide + 1);
      }, 3000); // Tự trượt đúng 3 giây
    }

    function stopSliderAuto() {
      if (slideTimer) clearInterval(slideTimer);
    }

    /* =========================================================================
       GIỎ HÀNG DỰ TOÁN & THÔNG BÁO TOAST
       ========================================================================= */
    let cart = [];

    function showToast(msg) {
      const box = document.getElementById('toastBox');
      if (!box) return;
      box.textContent = msg;
      box.classList.remove('hidden');
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 2800);
    }

    function addToCart(productId) {
      const product = PRODUCTS.find(p => p.id === productId);
      if (!product) return;
      const existing = cart.find(item => item.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...product, qty: 1 });
      }
      updateCartUI();
      showToast('Đã thêm "' + product.name + '" vào giỏ dự toán');
    }

    function changeCartQty(productId, delta) {
      const idx = cart.findIndex(i => i.id === productId);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) {
        cart.splice(idx, 1);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const totalItems = cart.reduce((sum, item) => sum + item.qty, 0);
      const subtotal = cart.reduce((sum, item) => sum + (item.price * item.qty), 0);

      const badge = document.getElementById('cartBadge');
      const list = document.getElementById('cartItemsList');
      const subtotalEl = document.getElementById('cartSubtotal');

      if (badge) badge.textContent = totalItems;
      if (subtotalEl) subtotalEl.textContent = formatVND(subtotal);

      if (!list) return;
      if (cart.length === 0) {
        list.innerHTML = `
          <div class="text-center py-12 text-gray-400 text-[13px]">
            Chưa có sản phẩm nào trong giỏ hàng dự toán.
          </div>
        `;
        return;
      }

      list.innerHTML = cart.map(item => `
        <div class="flex gap-3 p-2.5 bg-white border border-gray-200 rounded-lg">
          <img src="${driveUrl(item.driveId, 200)}" data-drive-id="${item.driveId}" alt="${item.name}"
            onerror="handleDriveImgError(this, 'SP')"
            class="w-14 h-14 object-cover rounded flex-shrink-0 bg-gray-100">
          <div class="flex-1 min-w-0">
            <div class="text-[12.5px] font-semibold text-gray-800 leading-snug">${item.name}</div>
            <div class="text-[12px] font-bold mt-1" style="color: var(--brand-primary);">${formatVND(item.price)} <span class="text-gray-400 font-normal">${item.unit}</span></div>
            <div class="flex items-center gap-2 mt-1.5">
              <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">-</button>
              <span class="text-[12.5px] font-semibold">${item.qty}</span>
              <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCart() {
      document.getElementById('cartOverlay').classList.remove('hidden');
      document.getElementById('cartDrawer').classList.remove('translate-x-full');
    }

    function closeCart() {
      document.getElementById('cartOverlay').classList.add('hidden');
      document.getElementById('cartDrawer').classList.add('translate-x-full');
    }

    /* =========================================================================
       MODAL XEM NHANH SẢN PHẨM, DỰ ÁN & BÀI VIẾT
       ========================================================================= */
    function openQuickView(productId) {
      const p = PRODUCTS.find(x => x.id === productId);
      if (!p) return;
      const discountPercent = Math.round(((p.oldPrice - p.price) / p.oldPrice) * 100);
      const modal = document.getElementById('quickViewModal');
      const body = document.getElementById('quickViewBody');

      body.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
          <div class="relative aspect-square rounded-lg overflow-hidden bg-gray-100 border border-gray-200">
            <span class="fl-sale-badge">-${discountPercent}%</span>
            <img src="${driveUrl(p.driveId, 800)}" data-drive-id="${p.driveId}" alt="${p.name}"
              onerror="handleDriveImgError(this, '${p.name.replace(/'/g, '')}')"
              class="w-full h-full object-cover">
          </div>
          <div class="space-y-3">
            <div class="text-[11px] font-bold uppercase tracking-wider text-gray-400">${p.categoryLabel}</div>
            <h3 class="text-[17px] font-extrabold text-gray-900 leading-snug">${p.name}</h3>
            <div class="flex items-baseline gap-2">
              <span class="text-[13px] text-gray-400 line-through">${formatVND(p.oldPrice)}</span>
              <span class="text-[18px] font-extrabold" style="color: var(--brand-primary);">${formatVND(p.price)}${p.unit}</span>
            </div>
            <p class="text-[13px] text-gray-600 leading-relaxed">${p.desc}</p>
            <div class="text-[12px] bg-gray-50 p-3 rounded-lg border border-gray-200 space-y-1 text-gray-700">
              <div>• Gia công trực tiếp tại xưởng 225 Chu Huy Mân, Sơn Trà, Đà Nẵng</div>
              <div>• Hỗ trợ khảo sát đo đạc &amp; tư vấn mẫu miễn phí</div>
              <div>• Bảo hành kỹ thuật &amp; ánh sáng dài hạn</div>
            </div>
            <div class="flex flex-wrap gap-2 pt-2">
              <button type="button" onclick="addToCart('${p.id}'); closeQuickViewModal();"
                class="flex-1 py-2.5 px-4 rounded-lg text-white text-[13px] font-bold shadow hover:opacity-95"
                style="background-color: var(--brand-primary);">
                Thêm vào giỏ
              </button>
              <a href="https://zalo.me/0905111638" target="_blank" rel="noopener noreferrer"
                class="py-2.5 px-4 rounded-lg bg-[#0068FF] text-white text-[13px] font-bold hover:opacity-95">
                Zalo báo giá
              </a>
            </div>
          </div>
        </div>
      `;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function openProjectView(projectId) {
      const pr = PROJECTS.find(x => x.id === projectId);
      if (!pr) return;
      const modal = document.getElementById('quickViewModal');
      const body = document.getElementById('quickViewBody');

      body.innerHTML = `
        <div class="space-y-4">
          <div class="aspect-[16/10] w-full rounded-lg overflow-hidden bg-gray-100 border border-gray-200">
            <img src="${driveUrl(pr.driveId, 1000)}" data-drive-id="${pr.driveId}" alt="${pr.name}"
              onerror="handleDriveImgError(this, '${pr.name.replace(/'/g, '')}')"
              class="w-full h-full object-cover">
          </div>
          <div class="space-y-2">
            <div class="text-[11.5px] font-bold uppercase" style="color: var(--brand-primary);">${pr.categoryLabel}</div>
            <h3 class="text-[18px] font-extrabold text-gray-900">${pr.name}</h3>
            <p class="text-[13.5px] text-gray-600 leading-relaxed">${pr.desc}</p>
            <div class="pt-2 flex flex-wrap gap-2">
              <a href="#form-bao-gia" onclick="closeQuickViewModal()"
                class="px-5 py-2.5 rounded-lg text-white text-[13px] font-bold hover:opacity-95"
                style="background-color: var(--brand-primary);">
                Đặt làm mẫu tương tự
              </a>
              <a href="tel:0905111638"
                class="px-5 py-2.5 rounded-lg border border-gray-300 text-gray-800 text-[13px] font-bold hover:bg-gray-50">
                Gọi 0905.111.638
              </a>
            </div>
          </div>
        </div>
      `;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeQuickViewModal() {
      const modal = document.getElementById('quickViewModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openArticle(articleId) {
      const art = ARTICLES.find(a => a.id === articleId);
      if (!art) return;
      const modal = document.getElementById('articleModal');
      const body = document.getElementById('articleModalBody');

      body.innerHTML = `
        <h2 class="text-[18px] sm:text-[20px] font-extrabold text-gray-900 leading-snug">${art.title}</h2>
        <div class="text-[12px] text-gray-400">Ngày đăng: ${art.date} • Công Ty TNHH Quảng Cáo A Tân</div>
        <img src="${driveUrl(art.driveId, 900)}" data-drive-id="${art.driveId}" alt="${art.title}"
          onerror="handleDriveImgError(this, 'Quang Cao A Tan')"
          class="w-full max-h-72 object-cover rounded-lg border border-gray-200">
        <div class="space-y-3">
          ${art.content.map(p => '<p>' + p + '</p>').join('')}
        </div>
        <div class="pt-3 border-t border-gray-100 flex flex-wrap gap-2">
          <a href="#form-bao-gia" onclick="closeArticle()"
            class="px-5 py-2.5 rounded-lg text-white text-[13px] font-bold"
            style="background-color: var(--brand-primary);">
            Liên hệ tư vấn miễn phí
          </a>
        </div>
      `;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeArticle() {
      const modal = document.getElementById('articleModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /* =========================================================================
       CHỨC NĂNG TÌM KIẾM SẢN PHẨM TRỰC TIẾP
       ========================================================================= */
    function executeSearch(query) {
      const q = (query || '').trim().toLowerCase();
      const section = document.getElementById('searchResultsSection');
      const grid = document.getElementById('searchResultsGrid');
      const heading = document.getElementById('searchResultsHeading');

      if (!q) {
        section.classList.add('hidden');
        return;
      }

      const matches = PRODUCTS.filter(p =>
        p.name.toLowerCase().includes(q) ||
        p.categoryLabel.toLowerCase().includes(q) ||
        p.desc.toLowerCase().includes(q)
      );

      heading.textContent = 'Tìm thấy ' + matches.length + ' sản phẩm cho "' + query.trim() + '"';
      if (matches.length === 0) {
        grid.innerHTML = '<div class="col-span-full text-[13.5px] text-gray-500 py-4">Không tìm thấy sản phẩm phù hợp. Vui lòng thử từ khóa khác như: Mica, Inox, Alu, Hộp đèn, LED, Spa, Cafe...</div>';
      } else {
        grid.innerHTML = matches.map(createProductCardHTML).join('');
      }

      section.classList.remove('hidden');
      section.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    /* =========================================================================
       KHỞI TẠO SỰ KIỆN KHI TRANG TẢI XONG
       ========================================================================= */
    window.onload = function () {
      try {
        renderAllCatalogs();
        updateCartUI();
        startSliderAuto();

        // Nút điều khiển banner
        document.getElementById('prevSlideBtn').addEventListener('click', () => {
          goToSlide(currentSlide - 1);
          startSliderAuto();
        });
        document.getElementById('nextSlideBtn').addEventListener('click', () => {
          goToSlide(currentSlide + 1);
          startSliderAuto();
        });
        document.querySelectorAll('.hero-dot').forEach(dot => {
          dot.addEventListener('click', () => {
            goToSlide(parseInt(dot.getAttribute('data-slide'), 10));
            startSliderAuto();
          });
        });

        // Hỗ trợ vuốt cảm ứng banner trên điện thoại
        const sliderBox = document.getElementById('heroSlider');
        let touchStartX = 0;
        sliderBox.addEventListener('touchstart', e => {
          touchStartX = e.changedTouches[0].screenX;
          stopSliderAuto();
        }, { passive: true });
        sliderBox.addEventListener('touchend', e => {
          const diff = e.changedTouches[0].screenX - touchStartX;
          if (diff < -40) goToSlide(currentSlide + 1);
          else if (diff > 40) goToSlide(currentSlide - 1);
          startSliderAuto();
        }, { passive: true });

        // Mobile Drawer
        const drawer = document.getElementById('mobileDrawer');
        const overlay = document.getElementById('mobileDrawerOverlay');
        function openMobileMenu() {
          overlay.classList.remove('hidden');
          drawer.classList.remove('-translate-x-full');
        }
        function closeMobileMenu() {
          overlay.classList.add('hidden');
          drawer.classList.add('-translate-x-full');
        }
        document.getElementById('mobileMenuBtn').addEventListener('click', openMobileMenu);
        document.getElementById('closeMobileDrawer').addEventListener('click', closeMobileMenu);
        overlay.addEventListener('click', closeMobileMenu);
        document.querySelectorAll('.mobile-nav-item').forEach(el => el.addEventListener('click', closeMobileMenu));

        // Accordion trong menu mobile
        document.querySelectorAll('.mobile-accordion-btn').forEach(btn => {
          btn.addEventListener('click', () => {
            const panel = btn.nextElementSibling;
            const icon = btn.querySelector('svg');
            panel.classList.toggle('hidden');
            icon.classList.toggle('rotate-180');
          });
        });

        // Tìm kiếm Desktop & Mobile
        document.getElementById('desktopSearchForm').addEventListener('submit', e => {
          e.preventDefault();
          executeSearch(document.getElementById('desktopSearchInput').value);
        });
        document.getElementById('mobileSearchToggle').addEventListener('click', () => {
          const bar = document.getElementById('mobileSearchBar');
          bar.classList.toggle('hidden');
          if (!bar.classList.contains('hidden')) {
            document.getElementById('mobileSearchInput').focus();
          }
        });
        document.getElementById('mobileSearchForm').addEventListener('submit', e => {
          e.preventDefault();
          executeSearch(document.getElementById('mobileSearchInput').value);
        });
        document.getElementById('clearSearchBtn').addEventListener('click', () => {
          document.getElementById('searchResultsSection').classList.add('hidden');
          document.getElementById('desktopSearchInput').value = '';
          document.getElementById('mobileSearchInput').value = '';
        });

        // Giỏ hàng
        document.getElementById('openCartBtn').addEventListener('click', openCart);
        document.getElementById('closeCartBtn').addEventListener('click', closeCart);
        document.getElementById('cartOverlay').addEventListener('click', closeCart);
        document.getElementById('checkoutCartBtn').addEventListener('click', () => {
          if (cart.length === 0) {
            showToast('Giỏ hàng dự toán đang trống!');
            return;
          }
          const summaryText = cart.map(i => i.name + ' (x' + i.qty + ')').join(', ');
          document.getElementById('qNote').value = 'Yêu cầu báo giá các sản phẩm trong giỏ: ' + summaryText;
          closeCart();
          document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
          showToast('Đã chuyển danh sách sản phẩm sang form báo giá!');
        });

        // Đóng các modal
        document.getElementById('closeQuickView').addEventListener('click', closeQuickViewModal);
        document.getElementById('quickViewModal').addEventListener('click', e => {
          if (e.target.id === 'quickViewModal') closeQuickViewModal();
        });
        document.getElementById('closeArticleModal').addEventListener('click', closeArticle);
        document.getElementById('articleModal').addEventListener('click', e => {
          if (e.target.id === 'articleModal') closeArticle();
        });

        // Form yêu cầu báo giá
        document.getElementById('quoteForm').addEventListener('submit', e => {
          e.preventDefault();
          const name = document.getElementById('qName').value.trim();
          const phone = document.getElementById('qPhone').value.trim();
          if (!name || !phone) {
            showToast('Vui lòng nhập họ tên và số điện thoại.');
            return;
          }
          e.target.reset();
          showToast('Cảm ơn ' + name + '! Quảng Cáo A Tân sẽ gọi tư vấn qua số ' + phone + ' trong 15 phút.');
        });

      } catch (err) {
        console.error('Lỗi khởi tạo giao diện:', err);
      }
    };
  </script>
</body>
</html>
