<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Đại Hoàn Mỹ Auto - Nội Thất & Đồ Chơi Ô Tô Chính Hãng Đà Nẵng | daihoanmy.com</title>
    <meta name="description" content="Đại Hoàn Mỹ Auto - 260 Nguyễn Hữu Thọ, Hòa Cường, Đà Nẵng. Chuyên màn hình Android ô tô, Camera 360, độ loa, bọc ghế da Nappa, độ đèn Bi Laser, phim cách nhiệt 3M chính hãng. Hotline: 0906.056.466">

    <!-- Open Graph / Thumbnail chia sẻ link trang web (lấy logo trang web) -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://daihoanmy.com/">
    <meta property="og:title" content="Đại Hoàn Mỹ Auto - Nội Thất & Đồ Chơi Ô Tô Đà Nẵng">
    <meta property="og:description" content="Trung tâm nâng cấp nội thất & phụ kiện ô tô chuyên nghiệp tại 260 Nguyễn Hữu Thọ, Hòa Cường, Đà Nẵng. Hotline: 0906.056.466">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1CoILUL0qQmYnEoL7lXk75i52x3aLxLjI=w1200">
    <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1CoILUL0qQmYnEoL7lXk75i52x3aLxLjI=w1200">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="630">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Đại Hoàn Mỹ Auto - daihoanmy.com">
    <meta name="twitter:description" content="Nội thất, Màn hình Android, Camera 360, Độ đèn, Phim cách nhiệt ô tô chính hãng tại Đà Nẵng.">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1CoILUL0qQmYnEoL7lXk75i52x3aLxLjI=w1200">
    <link rel="icon" href="https://lh3.googleusercontent.com/d/1CoILUL0qQmYnEoL7lXk75i52x3aLxLjI=w128" type="image/png">

    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Cấu hình màu sắc theo nhận diện logo Đại Hoàn Mỹ Auto & chuẩn Flatsome -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            DEFAULT: '#C4161C',
                            dark: '#9E1116',
                            light: '#FEF2F2',
                            navy: '#141A26',
                            gold: '#D4A017',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Reset chống tràn viền, chống lệch phải tuyệt đối */
        *, *::before, *::after {
            box-sizing: border-box;
        }

        html, body {
            width: 100%;
            max-width: 100%;
            margin: 0;
            padding: 0;
            overflow-x: hidden;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background-color: #F7F8FA;
            color: #1F2937;
            scroll-behavior: smooth;
        }

        /* Biến màu đồng bộ logo - dễ dàng chỉnh sửa lại trên Flatsome Theme Options */
        :root {
            --brand-primary: #C4161C;
            --brand-primary-hover: #9E1116;
            --brand-dark: #141A26;
            --brand-gold: #D4A017;
            --border-light: #E5E7EB;
        }

        /* Khung chuẩn 98% màn hình máy tính, 100% gọn gàng trên điện thoại */
        .ux-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }

        @media (min-width: 1024px) {
            .ux-container {
                width: 98%;
                max-width: 98%;
                padding-left: 0;
                padding-right: 0;
            }
        }

        /* Header Navigation Dropdown chuẩn Flatsome */
        .nav-item {
            position: relative;
        }

        .nav-link-main {
            white-space: nowrap;
            display: inline-flex;
            align-items: center;
            gap: 3px;
            transition: background-color 0.2s ease, color 0.2s ease;
        }

        .nav-dropdown {
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 245px;
            background: #FFFFFF;
            border: 1px solid #E5E7EB;
            border-top: 2px solid var(--brand-primary);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.12);
            border-radius: 0 0 8px 8px;
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
            z-index: 60;
        }

        .nav-item:hover .nav-dropdown,
        .nav-item:focus-within .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        /* Đảm bảo dropdown các mục bên phải không bị tràn lề phải */
        .nav-item.dropdown-right .nav-dropdown {
            left: auto;
            right: 0;
        }

        /* Banner Slider chuẩn kích thước Desktop 1920x1000 & Mobile 300x250 */
        .hero-slider-box {
            position: relative;
            width: 100%;
            overflow: hidden;
            border-radius: 10px;
            background-color: #111827;
            /* Tỷ lệ Mobile chuẩn 300 x 250 (6:5) */
            aspect-ratio: 300 / 250;
        }

        @media (min-width: 768px) {
            .hero-slider-box {
                /* Tỷ lệ Máy tính chuẩn 1920 x 1000 */
                aspect-ratio: 1920 / 1000;
                max-height: 78vh;
            }
        }

        .hero-slide {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.65s ease-in-out, visibility 0.65s ease-in-out;
        }

        .hero-slide.active {
            opacity: 1;
            visibility: visible;
            z-index: 2;
        }

        /* Tiêu đề Section chuẩn Flatsome UX Builder */
        .flatsome-section-title {
            position: relative;
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
            border-bottom: 2px solid #E5E7EB;
            padding-bottom: 10px;
            margin-bottom: 16px;
        }

        .flatsome-section-title h2 {
            position: relative;
            margin: 0;
            padding-bottom: 10px;
            margin-bottom: -12px;
            border-bottom: 2px solid var(--brand-primary);
            color: #141A26;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.01em;
        }

        /* Card Sản phẩm chuẩn theme Flatsome */
        .flatsome-product-card {
            background: #FFFFFF;
            border: 1px solid #EBECEF;
            border-radius: 8px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
            height: 100%;
        }

        .flatsome-product-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.07);
            border-color: #D1D5DB;
        }

        /* Badge % giảm giá chuẩn Flatsome góc trái bên trên */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            width: 38px;
            height: 38px;
            border-radius: 9999px;
            background-color: var(--brand-primary);
            color: #FFFFFF;
            font-size: 11px;
            font-weight: 700;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(196, 22, 28, 0.35);
            line-height: 1;
        }

        /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn, không mất chữ */
        .flatsome-product-title {
            font-size: 12.5px;
            line-height: 1.4;
            font-weight: 500;
            color: #1F2937;
            word-break: break-word;
            overflow-wrap: break-word;
            transition: color 0.15s ease;
        }

        @media (min-width: 768px) {
            .flatsome-product-title {
                font-size: 13px;
            }
        }

        .flatsome-product-card:hover .flatsome-product-title {
            color: var(--brand-primary);
        }

        /* Nút liên hệ nổi bật Zalo, Facebook, Hotline */
        .floating-contact-bar {
            position: fixed;
            right: 12px;
            bottom: 18px;
            z-index: 80;
            display: flex;
            flex-direction: column;
            gap: 10px;
            align-items: flex-end;
        }

        @media (min-width: 768px) {
            .floating-contact-bar {
                right: 18px;
                bottom: 24px;
                gap: 12px;
            }
        }

        .float-btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            border-radius: 9999px;
            color: #FFFFFF;
            font-weight: 600;
            box-shadow: 0 4px 14px rgba(0, 0, 0, 0.22);
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            text-decoration: none;
        }

        .float-btn:hover {
            transform: scale(1.06);
            box-shadow: 0 6px 18px rgba(0, 0, 0, 0.28);
        }

        @keyframes pulse-ring {
            0% {
                box-shadow: 0 0 0 0 rgba(196, 22, 28, 0.55);
            }
            70% {
                box-shadow: 0 0 0 12px rgba(196, 22, 28, 0);
            }
            100% {
                box-shadow: 0 0 0 0 rgba(196, 22, 28, 0);
            }
        }

        .pulse-hotline {
            animation: pulse-ring 2s infinite;
        }

        /* Ẩn thanh cuộn phụ nhưng vẫn cuộn mượt trên mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="antialiased">

    <!-- ==================== HEADER CHUẨN FLATSOME (2 HÀNG) ==================== -->
    <header id="site-header" class="bg-white sticky top-0 z-50 shadow-sm border-b border-gray-200 w-full">
        <!-- Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (KHÔNG để nút gọi ngay tránh tràn viền) -->
        <div class="ux-container py-2 md:py-2.5">
            <div class="flex items-center justify-between gap-2 md:gap-4 w-full min-w-0">
                <!-- Nút menu mobile + Logo -->
                <div class="flex items-center gap-2 shrink-0">
                    <button id="open-mobile-menu" type="button" aria-label="Mở danh mục"
                        class="lg:hidden p-2 rounded-lg text-gray-700 hover:bg-gray-100 active:bg-gray-200 transition">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
                        </svg>
                    </button>

                    <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
                        <img
                            data-gdrive="1CoILUL0qQmYnEoL7lXk75i52x3aLxLjI"
                            src="https://lh3.googleusercontent.com/d/1CoILUL0qQmYnEoL7lXk75i52x3aLxLjI=w400"
                            alt="Logo Đại Hoàn Mỹ Auto"
                            class="h-9 sm:h-10 md:h-11 w-auto max-w-[130px] sm:max-w-[165px] object-contain rounded"
                        >
                        <div class="hidden sm:flex flex-col leading-tight">
                            <span class="text-sm md:text-[15px] font-extrabold text-brand-navy tracking-tight group-hover:text-brand transition">ĐẠI HOÀN MỸ AUTO</span>
                            <span class="text-[10.5px] text-gray-500 font-medium">daihoanmy.com</span>
                        </div>
                    </a>
                </div>

                <!-- Ô Tìm kiếm sản phẩm -->
                <div class="flex-1 max-w-2xl relative min-w-0">
                    <form id="header-search-form" class="relative flex items-center w-full">
                        <input
                            id="header-search-input"
                            type="text"
                            autocomplete="off"
                            placeholder="Tìm màn hình Zestech, Teyes, camera 360, bọc ghế da..."
                            class="w-full h-9 md:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-gray-50 border border-gray-300 rounded-full focus:outline-none focus:bg-white focus:border-brand focus:ring-2 focus:ring-brand/15 transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm"
                            class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 md:w-8 md:h-8 rounded-full bg-brand hover:bg-brand-dark text-white flex items-center justify-center transition">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M10.5 18a7.5 7.5 0 100-15 7.5 7.5 0 000 15z"/>
                            </svg>
                        </button>
                    </form>
                    <!-- Kết quả tìm kiếm nhanh -->
                    <div id="search-results-dropdown"
                        class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-gray-200 rounded-xl shadow-xl z-50 max-h-80 overflow-y-auto divide-y divide-gray-100">
                    </div>
                </div>

                <!-- Nút Giỏ hàng -->
                <div class="flex items-center shrink-0">
                    <button id="open-cart-btn" type="button"
                        class="relative inline-flex items-center gap-1.5 px-2.5 sm:px-3.5 py-2 rounded-full border border-gray-200 bg-gray-50 hover:border-brand hover:bg-brand-light text-gray-800 hover:text-brand transition">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.9" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
                        </svg>
                        <span class="hidden md:inline text-xs font-semibold">Giỏ hàng</span>
                        <span id="cart-count-badge"
                            class="min-w-[18px] h-[18px] px-1 rounded-full bg-brand text-white text-[10px] font-bold flex items-center justify-center">0</span>
                    </button>
                </div>
            </div>
        </div>

        <!-- Hàng dưới (Máy tính): Thanh danh mục viết liền 1 hàng gọn đẹp, không bao giờ xuống dòng tên danh mục -->
        <nav aria-label="Danh mục chính" class="hidden lg:block bg-brand-navy text-white border-t border-white/10 w-full">
            <div class="ux-container">
                <ul class="flex flex-wrap items-center justify-between gap-x-1 gap-y-0 text-[11.5px] xl:text-[12px] font-semibold uppercase tracking-tight">
                    <li class="nav-item">
                        <a href="#trang-chu" class="nav-link-main px-2 py-2.5 hover:bg-brand text-white">Trang chủ</a>
                    </li>
                    <li class="nav-item">
                        <a href="#gioi-thieu" class="nav-link-main px-2 py-2.5 hover:bg-brand text-white">Giới thiệu</a>
                    </li>
                    <li class="nav-item">
                        <a href="#san-pham" class="nav-link-main px-2 py-2.5 hover:bg-brand text-white">
                            <span>Sản phẩm</span>
                            <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown py-1.5 text-gray-700 normal-case font-medium text-[12.5px]">
                            <a href="#man-hinh-am-thanh" class="block px-4 py-2 hover:bg-brand-light hover:text-brand">Màn hình & Âm thanh</a>
                            <a href="#camera-an-toan" class="block px-4 py-2 hover:bg-brand-light hover:text-brand">Camera & Thiết bị an toàn</a>
                            <a href="#noi-that-tien-nghi" class="block px-4 py-2 hover:bg-brand-light hover:text-brand">Nội thất & Tiện nghi trong xe</a>
                            <a href="#do-den-ngoai-that" class="block px-4 py-2 hover:bg-brand-light hover:text-brand">Độ đèn & Ngoại thất</a>
                        </div>
                    </li>
                    <li class="nav-item">
                        <a href="#man-hinh-am-thanh" class="nav-link-main px-2 py-2.5 hover:bg-brand text-white">
                            <span>Màn hình & Âm thanh</span>
                            <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown py-1.5 text-gray-700 normal-case font-medium text-[12.5px]">
                            <a href="#man-hinh-am-thanh" onclick="selectSubFilter('man-hinh-am-thanh','man-hinh-android')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand">Màn hình Android ô tô (Zestech, OledPro, Gotech, Teyes...)</a>
                            <a href="#man-hinh-am-thanh" onclick="selectSubFilter('man-hinh-am-thanh','android-box')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand">Android Box ô tô</a>
                            <a href="#man-hinh-am-thanh" onclick="selectSubFilter('man-hinh-am-thanh','do-loa-am-thanh')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand">Độ loa & Âm thanh (Loa Sub, loa cánh, amply, cách âm)</a>
                        </div>
                    </li>
                    <li class="nav-item">
                        <a href="#camera-an-toan" class="nav-link-main px-2 py-2.5 hover:bg-brand text-white">
                            <span>Camera & Thiết bị an toàn</span>
                            <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown py-1.5 text-gray-700 normal-case font-medium text-[12.5px]">
                            <a href="#camera-an-toan" onclick="selectSubFilter('camera-an-toan','camera-hanh-trinh')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand">Camera hành trình (Vietmap, 70mai...)</a>
                            <a href="#camera-an-toan" onclick="selectSubFilter('camera-an-toan','camera-360')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand">Camera 360 độ ô tô</a>
                            <a href="#camera-an-toan" onclick="selectSubFilter('camera-an-toan','cam-bien-ap-suat-lop')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand">Cảm biến áp suất lốp (TPMS)</a>
                            <a href="#camera-an-toan" onclick="selectSubFilter('camera-an-toan','cam-bien-va-cham')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand">Cảm biến va chạm / Cảnh báo điểm mù</a>
                        </div>
                    </li>
                    <li class="nav-item">
                        <a href="#noi-that-tien-nghi" class="nav-link-main px-2 py-2.5 hover:bg-brand text-white">
                            <span>Nội thất & Tiện nghi trong xe</span>
                            <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown py-1.5 text-gray-700 normal-case font-medium text-[12.5px]">
                            <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi','boc-ghe-da')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand">Bọc ghế da ô tô (Da Nappa, da công nghiệp, simili)</a>
                            <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi','tham-lot-san')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand">Thảm lót sàn (Thảm 360, thảm đúc TPE, thảm 5D/6D)</a>
                            <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi','do-tran-sao')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand">Độ trần sao / Bọc trần da lộn</a>
                            <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi','cua-hit-cop-dien')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand">Cửa hít tự động / Cốp điện tự động</a>
                            <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi','smartkey')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand">Đề nổ từ xa Smartkey</a>
                        </div>
                    </li>
                    <li class="nav-item dropdown-right">
                        <a href="#do-den-ngoai-that" class="nav-link-main px-2 py-2.5 hover:bg-brand text-white">
                            <span>Độ đèn & Ngoại thất</span>
                            <svg class="w-3 h-3 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="nav-dropdown py-1.5 text-gray-700 normal-case font-medium text-[12.5px]">
                            <a href="#do-den-ngoai-that" onclick="selectSubFilter('do-den-ngoai-that','do-den-tang-sang')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand">Độ đèn tăng sáng (Bi Laser, Bi LED, Bi gầm)</a>
                            <a href="#do-den-ngoai-that" onclick="selectSubFilter('do-den-ngoai-that','den-led-noi-that')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand">Đèn LED nội thất (Ambient Light)</a>
                            <a href="#do-den-ngoai-that" onclick="selectSubFilter('do-den-ngoai-that','phim-cach-nhiet')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand">Dán phim cách nhiệt (3M, Llumar, Xpel, Ceramax...)</a>
                            <a href="#do-den-ngoai-that" onclick="selectSubFilter('do-den-ngoai-that','phu-kien-trang-tri')" class="block px-4 py-2 hover:bg-brand-light hover:text-brand">Phụ kiện trang trí (Vè che mưa, bệ bước, ốp chống trầy...)</a>
                        </div>
                    </li>
                    <li class="nav-item">
                        <a href="#dich-vu-lap-dat" class="nav-link-main px-2 py-2.5 hover:bg-brand text-white">Dịch vụ lắp đặt & Độ xe</a>
                    </li>
                    <li class="nav-item">
                        <a href="#tin-tuc" class="nav-link-main px-2 py-2.5 hover:bg-brand text-white">Tin tức</a>
                    </li>
                    <li class="nav-item">
                        <a href="#lien-he" class="nav-link-main px-2 py-2.5 hover:bg-brand text-white">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục vuốt ngang gọn đẹp dành cho Điện thoại -->
        <div class="lg:hidden bg-brand-navy text-white border-t border-white/10 w-full">
            <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar px-2.5 py-2 text-[11px] font-semibold">
                <a href="#trang-chu" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded bg-white/10 hover:bg-brand">Trang chủ</a>
                <a href="#man-hinh-am-thanh" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded bg-white/10 hover:bg-brand">Màn hình & Âm thanh</a>
                <a href="#camera-an-toan" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded bg-white/10 hover:bg-brand">Camera & An toàn</a>
                <a href="#noi-that-tien-nghi" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded bg-white/10 hover:bg-brand">Nội thất & Tiện nghi</a>
                <a href="#do-den-ngoai-that" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded bg-white/10 hover:bg-brand">Độ đèn & Ngoại thất</a>
                <a href="#dich-vu-lap-dat" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded bg-white/10 hover:bg-brand">Dịch vụ độ xe</a>
                <a href="#tin-tuc" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded bg-white/10 hover:bg-brand">Tin tức</a>
                <a href="#lien-he" class="shrink-0 whitespace-nowrap px-2.5 py-1 rounded bg-white/10 hover:bg-brand">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ==================== MOBILE OFF-CANVAS MENU (FLATSOME STYLE) ==================== -->
    <div id="mobile-menu-overlay" class="fixed inset-0 bg-black/50 z-50 hidden transition-opacity"></div>
    <aside id="mobile-menu-drawer"
        class="fixed top-0 left-0 bottom-0 w-[85%] max-w-[320px] bg-white z-50 transform -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3 bg-brand-navy text-white">
            <div class="flex items-center gap-2">
                <img data-gdrive="1CoILUL0qQmYnEoL7lXk75i52x3aLxLjI"
                    src="https://lh3.googleusercontent.com/d/1CoILUL0qQmYnEoL7lXk75i52x3aLxLjI=w200"
                    alt="Đại Hoàn Mỹ Auto" class="h-8 w-auto object-contain bg-white rounded p-0.5">
                <span class="text-xs font-bold uppercase tracking-wide">Danh Mục</span>
            </div>
            <button id="close-mobile-menu" type="button" aria-label="Đóng menu" class="p-1.5 rounded hover:bg-white/15">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
        </div>

        <div class="flex-1 overflow-y-auto divide-y divide-gray-100 text-[13px] font-medium text-gray-800">
            <a href="#trang-chu" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand font-semibold">TRANG CHỦ</a>
            <a href="#gioi-thieu" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand font-semibold">GIỚI THIỆU</a>

            <!-- Accordion: Màn hình & Âm thanh -->
            <div class="mobile-acc">
                <button type="button" class="mobile-acc-btn w-full flex items-center justify-between px-4 py-3 font-semibold text-left hover:bg-gray-50">
                    <span>MÀN HÌNH & ÂM THANH</span>
                    <svg class="w-4 h-4 text-gray-500 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div class="mobile-acc-panel hidden bg-gray-50 pl-6 pr-4 py-1.5 space-y-2 text-xs text-gray-600">
                    <a href="#man-hinh-am-thanh" onclick="selectSubFilter('man-hinh-am-thanh','man-hinh-android')" class="mobile-nav-link block py-1.5 hover:text-brand">+ Màn hình Android ô tô (Zestech, OledPro, Gotech, Teyes...)</a>
                    <a href="#man-hinh-am-thanh" onclick="selectSubFilter('man-hinh-am-thanh','android-box')" class="mobile-nav-link block py-1.5 hover:text-brand">+ Android Box ô tô</a>
                    <a href="#man-hinh-am-thanh" onclick="selectSubFilter('man-hinh-am-thanh','do-loa-am-thanh')" class="mobile-nav-link block py-1.5 hover:text-brand">+ Độ loa & Âm thanh (Loa Sub, loa cánh, amply, cách âm)</a>
                </div>
            </div>

            <!-- Accordion: Camera & Thiết bị an toàn -->
            <div class="mobile-acc">
                <button type="button" class="mobile-acc-btn w-full flex items-center justify-between px-4 py-3 font-semibold text-left hover:bg-gray-50">
                    <span>CAMERA & THIẾT BỊ AN TOÀN</span>
                    <svg class="w-4 h-4 text-gray-500 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div class="mobile-acc-panel hidden bg-gray-50 pl-6 pr-4 py-1.5 space-y-2 text-xs text-gray-600">
                    <a href="#camera-an-toan" onclick="selectSubFilter('camera-an-toan','camera-hanh-trinh')" class="mobile-nav-link block py-1.5 hover:text-brand">+ Camera hành trình (Vietmap, 70mai...)</a>
                    <a href="#camera-an-toan" onclick="selectSubFilter('camera-an-toan','camera-360')" class="mobile-nav-link block py-1.5 hover:text-brand">+ Camera 360 độ ô tô</a>
                    <a href="#camera-an-toan" onclick="selectSubFilter('camera-an-toan','cam-bien-ap-suat-lop')" class="mobile-nav-link block py-1.5 hover:text-brand">+ Cảm biến áp suất lốp (TPMS)</a>
                    <a href="#camera-an-toan" onclick="selectSubFilter('camera-an-toan','cam-bien-va-cham')" class="mobile-nav-link block py-1.5 hover:text-brand">+ Cảm biến va chạm / Cảnh báo điểm mù</a>
                </div>
            </div>

            <!-- Accordion: Nội thất & Tiện nghi trong xe -->
            <div class="mobile-acc">
                <button type="button" class="mobile-acc-btn w-full flex items-center justify-between px-4 py-3 font-semibold text-left hover:bg-gray-50">
                    <span>NỘI THẤT & TIỆN NGHI TRONG XE</span>
                    <svg class="w-4 h-4 text-gray-500 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div class="mobile-acc-panel hidden bg-gray-50 pl-6 pr-4 py-1.5 space-y-2 text-xs text-gray-600">
                    <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi','boc-ghe-da')" class="mobile-nav-link block py-1.5 hover:text-brand">+ Bọc ghế da ô tô (Da Nappa, da công nghiệp, simili)</a>
                    <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi','tham-lot-san')" class="mobile-nav-link block py-1.5 hover:text-brand">+ Thảm lót sàn (Thảm 360, thảm đúc TPE, thảm 5D/6D)</a>
                    <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi','do-tran-sao')" class="mobile-nav-link block py-1.5 hover:bg-brand-light hover:text-brand">+ Độ trần sao / Bọc trần da lộn</a>
                    <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi','cua-hit-cop-dien')" class="mobile-nav-link block py-1.5 hover:text-brand">+ Cửa hít tự động / Cốp điện tự động</a>
                    <a href="#noi-that-tien-nghi" onclick="selectSubFilter('noi-that-tien-nghi','smartkey')" class="mobile-nav-link block py-1.5 hover:text-brand">+ Đề nổ từ xa Smartkey</a>
                </div>
            </div>

            <!-- Accordion: Độ đèn & Ngoại thất -->
            <div class="mobile-acc">
                <button type="button" class="mobile-acc-btn w-full flex items-center justify-between px-4 py-3 font-semibold text-left hover:bg-gray-50">
                    <span>ĐỘ ĐÈN & NGOẠI THẤT</span>
                    <svg class="w-4 h-4 text-gray-500 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div class="mobile-acc-panel hidden bg-gray-50 pl-6 pr-4 py-1.5 space-y-2 text-xs text-gray-600">
                    <a href="#do-den-ngoai-that" onclick="selectSubFilter('do-den-ngoai-that','do-den-tang-sang')" class="mobile-nav-link block py-1.5 hover:text-brand">+ Độ đèn tăng sáng (Bi Laser, Bi LED, Bi gầm)</a>
                    <a href="#do-den-ngoai-that" onclick="selectSubFilter('do-den-ngoai-that','den-led-noi-that')" class="mobile-nav-link block py-1.5 hover:text-brand">+ Đèn LED nội thất (Ambient Light)</a>
                    <a href="#do-den-ngoai-that" onclick="selectSubFilter('do-den-ngoai-that','phim-cach-nhiet')" class="mobile-nav-link block py-1.5 hover:text-brand">+ Dán phim cách nhiệt (3M, Llumar, Xpel, Ceramax...)</a>
                    <a href="#do-den-ngoai-that" onclick="selectSubFilter('do-den-ngoai-that','phu-kien-trang-tri')" class="mobile-nav-link block py-1.5 hover:text-brand">+ Phụ kiện trang trí (Vè che mưa, bệ bước chân...)</a>
                </div>
            </div>

            <a href="#dich-vu-lap-dat" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand font-semibold">DỊCH VỤ LẮP ĐẶT & ĐỘ XE</a>
            <a href="#tin-tuc" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand font-semibold">TIN TỨC</a>
            <a href="#lien-he" class="mobile-nav-link block px-4 py-3 hover:bg-brand-light hover:text-brand font-semibold">LIÊN HỆ</a>
        </div>

        <div class="p-4 bg-gray-50 border-t border-gray-200 text-xs text-gray-600 space-y-1">
            <p class="font-bold text-brand-navy">ĐẠI HOÀN MỸ AUTO ĐÀ NẴNG</p>
            <p>260 Nguyễn Hữu Thọ, Hòa Cường, Đà Nẵng</p>
            <p>Hotline: <a href="tel:0906056466" class="text-brand font-bold">0906.056.466</a></p>
        </div>
    </aside>

    <!-- ==================== NỘI DUNG TRANG CHỦ ==================== -->
    <main id="trang-chu" class="w-full">

        <!-- ==================== BANNER SLIDER 2 ẢNH (TỰ TRƯỢT 3 GIÂY) ==================== -->
        <!-- Desktop: 1920x1000 px ratio | Mobile: 300x250 px ratio | Chữ cách xa viền, không bị cắt chữ -->
        <section class="ux-container pt-2.5 md:pt-3 pb-4 md:pb-6">
            <div id="hero-slider" class="hero-slider-box shadow-md select-none">

                <!-- SLIDE 1 -->
                <div class="hero-slide active">
                    <!-- Ảnh nền thực tế làm tối dịu để chữ nổi bật hoàn toàn -->
                    <img
                        data-gdrive="1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F"
                        src="https://lh3.googleusercontent.com/d/1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F=w1600"
                        alt="Đại Hoàn Mỹ Auto - Nâng cấp Màn Hình Android & Camera 360"
                        class="w-full h-full object-cover object-center"
                    >
                    <div class="absolute inset-0 bg-gradient-to-r from-[#0E131F]/92 via-[#0E131F]/80 to-[#0E131F]/45"></div>

                    <!-- Vùng nội dung an toàn, cách xa viền banner ở cả mobile (300x250) và máy tính (1920x1000) -->
                    <div class="absolute inset-0 flex items-center">
                        <div class="w-full h-full px-8 py-6 sm:px-14 sm:py-10 md:px-20 md:py-12 lg:px-28 lg:py-16 flex items-center justify-between gap-4 md:gap-10">
                            <div class="w-full md:w-[62%] flex flex-col justify-center text-white space-y-2 sm:space-y-3 md:space-y-5">
                                <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-amber-400">
                                    Đại Hoàn Mỹ Auto • 260 Nguyễn Hữu Thọ, Đà Nẵng
                                </p>
                                <h1 class="text-[17px] leading-snug sm:text-2xl md:text-4xl lg:text-5xl font-extrabold tracking-tight text-white">
                                    NÂNG CẤP MÀN HÌNH ANDROID &amp; CAMERA 360 CHÍNH HÃNG
                                </h1>
                                <p class="text-[11px] leading-relaxed sm:text-sm md:text-base lg:text-lg text-gray-200 max-w-2xl">
                                    Phân phối &amp; lắp đặt chuẩn zin Zestech, Teyes, Gotech, OledPro, Vietmap. Bảo hành điện tử chính hãng, kỹ thuật viên giàu kinh nghiệm.
                                </p>
                                <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                    <a href="#man-hinh-am-thanh"
                                        class="inline-flex items-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand hover:bg-brand-dark text-white text-[11px] sm:text-xs md:text-sm font-bold shadow-lg transition">
                                        Xem sản phẩm ngay
                                    </a>
                                    <a href="#form-bao-gia"
                                        class="inline-flex items-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold backdrop-blur-sm transition">
                                        Nhận báo giá
                                    </a>
                                </div>
                            </div>

                            <!-- Khung ảnh sản phẩm minh họa trên máy tính (nằm trọn trong banner, cách xa viền) -->
                            <div class="hidden md:flex w-[34%] items-center justify-end">
                                <div class="w-full max-w-[380px] aspect-[4/3] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-white/10 backdrop-blur-sm p-2">
                                    <img
                                        data-gdrive="1TaiIihAQVy2N-zHEvZw99XhYloiNvsxv"
                                        src="https://lh3.googleusercontent.com/d/1TaiIihAQVy2N-zHEvZw99XhYloiNvsxv=w800"
                                        alt="Màn hình Android ô tô cao cấp tại Đại Hoàn Mỹ Auto"
                                        class="w-full h-full object-cover rounded-lg"
                                    >
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- SLIDE 2 -->
                <div class="hero-slide">
                    <img
                        data-gdrive="14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz"
                        src="https://lh3.googleusercontent.com/d/14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz=w1600"
                        alt="Đại Hoàn Mỹ Auto - Độ Đèn Bi Laser, Bọc Ghế Da Nappa & Phim 3M"
                        class="w-full h-full object-cover object-center"
                    >
                    <div class="absolute inset-0 bg-gradient-to-r from-[#141A26]/92 via-[#141A26]/82 to-[#7F1D1D]/55"></div>

                    <!-- Vùng nội dung an toàn, cách xa viền banner ở cả mobile (300x250) và máy tính (1920x1000) -->
                    <div class="absolute inset-0 flex items-center">
                        <div class="w-full h-full px-8 py-6 sm:px-14 sm:py-10 md:px-20 md:py-12 lg:px-28 lg:py-16 flex items-center justify-between gap-4 md:gap-10">
                            <div class="w-full md:w-[62%] flex flex-col justify-center text-white space-y-2 sm:space-y-3 md:space-y-5">
                                <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-amber-400">
                                    Chăm Sóc &amp; Nâng Cấp Xe Chuyên Nghiệp • Hotline 0906.056.466
                                </p>
                                <h2 class="text-[17px] leading-snug sm:text-2xl md:text-4xl lg:text-5xl font-extrabold tracking-tight text-white">
                                    ĐỘ ĐÈN TĂNG SÁNG, BỌC GHẾ DA NAPPA &amp; PHIM CÁCH NHIỆT 3M
                                </h2>
                                <p class="text-[11px] leading-relaxed sm:text-sm md:text-base lg:text-lg text-gray-200 max-w-2xl">
                                    Thi công thẩm mỹ tỉ mỉ, không cắt chích dây zin. Ưu đãi giảm giá trực tiếp khi đặt lịch lắp đặt tại xưởng Đại Hoàn Mỹ Auto.
                                </p>
                                <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                    <a href="#do-den-ngoai-that"
                                        class="inline-flex items-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand hover:bg-brand-dark text-white text-[11px] sm:text-xs md:text-sm font-bold shadow-lg transition">
                                        Khám phá dịch vụ
                                    </a>
                                    <a href="#hinh-anh-thuc-te"
                                        class="inline-flex items-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold backdrop-blur-sm transition">
                                        Ảnh thi công thực tế
                                    </a>
                                </div>
                            </div>

                            <!-- Khung ảnh minh họa trên máy tính -->
                            <div class="hidden md:flex w-[34%] items-center justify-end">
                                <div class="w-full max-w-[380px] aspect-[4/3] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-white/10 backdrop-blur-sm p-2">
                                    <img
                                        data-gdrive="1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc"
                                        src="https://lh3.googleusercontent.com/d/1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc=w800"
                                        alt="Bọc ghế da Nappa & nâng cấp nội thất ô tô"
                                        class="w-full h-full object-cover rounded-lg"
                                    >
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Nút chuyển slide trái/phải gọn gàng sát mép ngoài vùng chữ -->
                <button id="banner-prev" type="button" aria-label="Banner trước"
                    class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-10 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-brand text-white flex items-center justify-center transition">
                    <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/>
                    </svg>
                </button>
                <button id="banner-next" type="button" aria-label="Banner tiếp theo"
                    class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-10 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-brand text-white flex items-center justify-center transition">
                    <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/>
                    </svg>
                </button>

                <!-- Chỉ báo chấm tròn dưới cùng -->
                <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-10 flex items-center gap-2">
                    <button type="button" class="banner-dot w-6 h-2 rounded-full bg-brand transition-all" data-index="0" aria-label="Slide 1"></button>
                    <button type="button" class="banner-dot w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all" data-index="1" aria-label="Slide 2"></button>
                </div>
            </div>
        </section>

        <!-- ==================== DANH MỤC SẢN PHẨM CHÍNH (UX BUILDER ROWS) ==================== -->
        <div id="san-pham" class="ux-container space-y-8 md:space-y-10 pb-8">

            <!-- SECTION 1: MÀN HÌNH & ÂM THANH -->
            <section id="man-hinh-am-thanh" class="bg-white rounded-xl p-3 sm:p-5 border border-gray-200/80 shadow-sm">
                <div class="flatsome-section-title">
                    <h2 class="text-[13px] sm:text-base md:text-lg">Màn hình &amp; Âm thanh</h2>
                    <div class="flex flex-wrap items-center gap-1.5" data-filter-group="man-hinh-am-thanh">
                        <button type="button" onclick="selectSubFilter('man-hinh-am-thanh','all')" data-sub="all"
                            class="sub-filter-btn active px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-brand text-white transition">Tất cả</button>
                        <button type="button" onclick="selectSubFilter('man-hinh-am-thanh','man-hinh-android')" data-sub="man-hinh-android"
                            class="sub-filter-btn px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Màn hình Android ô tô</button>
                        <button type="button" onclick="selectSubFilter('man-hinh-am-thanh','android-box')" data-sub="android-box"
                            class="sub-filter-btn px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Android Box ô tô</button>
                        <button type="button" onclick="selectSubFilter('man-hinh-am-thanh','do-loa-am-thanh')" data-sub="do-loa-am-thanh"
                            class="sub-filter-btn px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Độ loa &amp; Âm thanh</button>
                    </div>
                </div>
                <div id="grid-man-hinh-am-thanh" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- SECTION 2: CAMERA & THIẾT BỊ AN TOÀN -->
            <section id="camera-an-toan" class="bg-white rounded-xl p-3 sm:p-5 border border-gray-200/80 shadow-sm">
                <div class="flatsome-section-title">
                    <h2 class="text-[13px] sm:text-base md:text-lg">Camera &amp; Thiết bị an toàn</h2>
                    <div class="flex flex-wrap items-center gap-1.5" data-filter-group="camera-an-toan">
                        <button type="button" onclick="selectSubFilter('camera-an-toan','all')" data-sub="all"
                            class="sub-filter-btn active px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-brand text-white transition">Tất cả</button>
                        <button type="button" onclick="selectSubFilter('camera-an-toan','camera-hanh-trinh')" data-sub="camera-hanh-trinh"
                            class="sub-filter-btn px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Camera hành trình</button>
                        <button type="button" onclick="selectSubFilter('camera-an-toan','camera-360')" data-sub="camera-360"
                            class="sub-filter-btn px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Camera 360 độ</button>
                        <button type="button" onclick="selectSubFilter('camera-an-toan','cam-bien-ap-suat-lop')" data-sub="cam-bien-ap-suat-lop"
                            class="sub-filter-btn px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Cảm biến áp suất lốp</button>
                        <button type="button" onclick="selectSubFilter('camera-an-toan','cam-bien-va-cham')" data-sub="cam-bien-va-cham"
                            class="sub-filter-btn px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Cảm biến va chạm</button>
                    </div>
                </div>
                <div id="grid-camera-an-toan" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- SECTION 3: NỘI THẤT & TIỆN NGHI TRONG XE -->
            <section id="noi-that-tien-nghi" class="bg-white rounded-xl p-3 sm:p-5 border border-gray-200/80 shadow-sm">
                <div class="flatsome-section-title">
                    <h2 class="text-[13px] sm:text-base md:text-lg">Nội thất &amp; Tiện nghi trong xe</h2>
                    <div class="flex flex-wrap items-center gap-1.5" data-filter-group="noi-that-tien-nghi">
                        <button type="button" onclick="selectSubFilter('noi-that-tien-nghi','all')" data-sub="all"
                            class="sub-filter-btn active px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-brand text-white transition">Tất cả</button>
                        <button type="button" onclick="selectSubFilter('noi-that-tien-nghi','boc-ghe-da')" data-sub="boc-ghe-da"
                            class="sub-filter-btn px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Bọc ghế da</button>
                        <button type="button" onclick="selectSubFilter('noi-that-tien-nghi','tham-lot-san')" data-sub="tham-lot-san"
                            class="sub-filter-btn px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Thảm lót sàn</button>
                        <button type="button" onclick="selectSubFilter('noi-that-tien-nghi','do-tran-sao')" data-sub="do-tran-sao"
                            class="sub-filter-btn px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Độ trần sao</button>
                        <button type="button" onclick="selectSubFilter('noi-that-tien-nghi','cua-hit-cop-dien')" data-sub="cua-hit-cop-dien"
                            class="sub-filter-btn px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Cửa hít / Cốp điện</button>
                        <button type="button" onclick="selectSubFilter('noi-that-tien-nghi','smartkey')" data-sub="smartkey"
                            class="sub-filter-btn px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Đề nổ Smartkey</button>
                    </div>
                </div>
                <div id="grid-noi-that-tien-nghi" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- SECTION 4: ĐỘ ĐÈN & NGOẠI THẤT -->
            <section id="do-den-ngoai-that" class="bg-white rounded-xl p-3 sm:p-5 border border-gray-200/80 shadow-sm">
                <div class="flatsome-section-title">
                    <h2 class="text-[13px] sm:text-base md:text-lg">Độ đèn &amp; Ngoại thất</h2>
                    <div class="flex flex-wrap items-center gap-1.5" data-filter-group="do-den-ngoai-that">
                        <button type="button" onclick="selectSubFilter('do-den-ngoai-that','all')" data-sub="all"
                            class="sub-filter-btn active px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-brand text-white transition">Tất cả</button>
                        <button type="button" onclick="selectSubFilter('do-den-ngoai-that','do-den-tang-sang')" data-sub="do-den-tang-sang"
                            class="sub-filter-btn px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Độ đèn tăng sáng</button>
                        <button type="button" onclick="selectSubFilter('do-den-ngoai-that','den-led-noi-that')" data-sub="den-led-noi-that"
                            class="sub-filter-btn px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Đèn LED nội thất</button>
                        <button type="button" onclick="selectSubFilter('do-den-ngoai-that','phim-cach-nhiet')" data-sub="phim-cach-nhiet"
                            class="sub-filter-btn px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Phim cách nhiệt</button>
                        <button type="button" onclick="selectSubFilter('do-den-ngoai-that','phu-kien-trang-tri')" data-sub="phu-kien-trang-tri"
                            class="sub-filter-btn px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Phụ kiện trang trí</button>
                    </div>
                </div>
                <div id="grid-do-den-ngoai-that" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- ==================== GIỚI THIỆU & DỊCH VỤ LẮP ĐẶT ĐỘ XE ==================== -->
            <section id="gioi-thieu" class="bg-white rounded-xl p-4 sm:p-6 border border-gray-200/80 shadow-sm">
                <div id="dich-vu-lap-dat" class="flatsome-section-title">
                    <h2 class="text-[13px] sm:text-base md:text-lg">Giới thiệu &amp; Dịch vụ lắp đặt - Độ xe chuyên nghiệp</h2>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-8 items-center">
                    <div class="lg:col-span-5">
                        <div class="rounded-xl overflow-hidden border border-gray-200 shadow-sm aspect-[16/10]">
                            <img
                                data-gdrive="14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz"
                                src="https://lh3.googleusercontent.com/d/14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz=w1000"
                                alt="Dịch vụ lắp đặt và độ xe tại Đại Hoàn Mỹ Auto Đà Nẵng"
                                class="w-full h-full object-cover"
                            >
                        </div>
                    </div>

                    <div class="lg:col-span-7 space-y-3.5 text-sm text-gray-700 leading-relaxed">
                        <h3 class="text-lg sm:text-xl font-bold text-brand-navy">
                            CÔNG TY TNHH ĐẠI HOÀN MỸ AUTO — ĐÀ NẴNG
                        </h3>
                        <p>
                            Tọa lạc tại <strong>260 Nguyễn Hữu Thọ, Hòa Cường, Đà Nẵng</strong>, <strong>Đại Hoàn Mỹ Auto</strong> là trung tâm chăm sóc, nâng cấp nội thất và đồ chơi ô tô uy tín hàng đầu khu vực Miền Trung. Chúng tôi là đại lý phân phối và lắp đặt chính hãng các thương hiệu nổi tiếng: <em>Zestech, Teyes, Gotech, OledPro, TexPad, Vietmap, 70mai, 3M, CeraMAX, X-Light, Audison, Rainbow, Kata, Kardo...</em>
                        </p>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1">
                            <div class="flex items-start gap-2.5 p-3 rounded-lg bg-gray-50 border border-gray-100">
                                <span class="w-6 h-6 rounded-full bg-brand/10 text-brand flex items-center justify-center shrink-0 mt-0.5 font-bold text-xs">1</span>
                                <div>
                                    <p class="font-semibold text-gray-900 text-[13px]">Lắp đặt giắc cắm zin 100%</p>
                                    <p class="text-xs text-gray-500">An toàn tuyệt đối hệ thống điện, giữ nguyên bảo hành hãng xe.</p>
                                </div>
                            </div>
                            <div class="flex items-start gap-2.5 p-3 rounded-lg bg-gray-50 border border-gray-100">
                                <span class="w-6 h-6 rounded-full bg-brand/10 text-brand flex items-center justify-center shrink-0 mt-0.5 font-bold text-xs">2</span>
                                <div>
                                    <p class="font-semibold text-gray-900 text-[13px]">Kỹ thuật viên chuyên sâu</p>
                                    <p class="text-xs text-gray-500">Thi công cẩn thận, căn chỉnh chuẩn xác từng chi tiết nội ngoại thất.</p>
                                </div>
                            </div>
                            <div class="flex items-start gap-2.5 p-3 rounded-lg bg-gray-50 border border-gray-100">
                                <span class="w-6 h-6 rounded-full bg-brand/10 text-brand flex items-center justify-center shrink-0 mt-0.5 font-bold text-xs">3</span>
                                <div>
                                    <p class="font-semibold text-gray-900 text-[13px]">Sản phẩm chính hãng, giá niêm yết</p>
                                    <p class="text-xs text-gray-500">Tem bảo hành điện tử minh bạch, đổi mới theo tiêu chuẩn hãng.</p>
                                </div>
                            </div>
                            <div class="flex items-start gap-2.5 p-3 rounded-lg bg-gray-50 border border-gray-100">
                                <span class="w-6 h-6 rounded-full bg-brand/10 text-brand flex items-center justify-center shrink-0 mt-0.5 font-bold text-xs">4</span>
                                <div>
                                    <p class="font-semibold text-gray-900 text-[13px]">Hỗ trợ tư vấn &amp; lắp đặt tận tâm</p>
                                    <p class="text-xs text-gray-500">Tư vấn đúng nhu cầu và dòng xe, hậu mãi lâu dài tại Đà Nẵng.</p>
                                </div>
                            </div>
                        </div>

                        <div class="pt-2 flex flex-wrap gap-2.5">
                            <a href="#form-bao-gia" class="inline-flex items-center px-5 py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs sm:text-sm font-semibold transition">
                                Đăng ký tư vấn &amp; đặt lịch lắp đặt
                            </a>
                            <a href="tel:0906056466" class="inline-flex items-center px-5 py-2.5 rounded-lg border border-brand text-brand hover:bg-brand-light text-xs sm:text-sm font-semibold transition">
                                Hotline: 0906.056.466
                            </a>
                        </div>
                    </div>
                </div>
            </section>

            <!-- ==================== HÌNH ẢNH THI CÔNG THỰC TẾ (10 ẢNH) ==================== -->
            <section id="hinh-anh-thuc-te" class="bg-white rounded-xl p-3 sm:p-5 border border-gray-200/80 shadow-sm">
                <div class="flatsome-section-title">
                    <h2 class="text-[13px] sm:text-base md:text-lg">Hình ảnh thi công thực tế tại Đại Hoàn Mỹ Auto</h2>
                    <span class="text-xs text-gray-500">Nhấn vào ảnh để xem kích thước lớn</span>
                </div>
                <div id="real-gallery-grid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-2.5 sm:gap-3"></div>
            </section>

            <!-- ==================== DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ ==================== -->
            <section id="tin-tuc" class="bg-white rounded-xl p-3 sm:p-5 border border-gray-200/80 shadow-sm">
                <div class="flatsome-section-title">
                    <h2 class="text-[13px] sm:text-base md:text-lg">Tin tức &amp; Kinh nghiệm độ xe</h2>
                    <div class="flex flex-wrap items-center gap-1.5" id="blog-filter-bar">
                        <button type="button" onclick="filterBlog('all')" data-blog-cat="all"
                            class="blog-cat-btn px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-brand text-white transition">Tất cả bài viết</button>
                        <button type="button" onclick="filterBlog('man-hinh')" data-blog-cat="man-hinh"
                            class="blog-cat-btn px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Màn hình &amp; Camera</button>
                        <button type="button" onclick="filterBlog('noi-that')" data-blog-cat="noi-that"
                            class="blog-cat-btn px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Nội thất &amp; Bọc da</button>
                        <button type="button" onclick="filterBlog('do-den')" data-blog-cat="do-den"
                            class="blog-cat-btn px-2.5 py-1 rounded-full text-[11px] sm:text-xs font-medium bg-gray-100 text-gray-700 hover:bg-gray-200 transition">Độ đèn &amp; Phim cách nhiệt</button>
                    </div>
                </div>
                <div id="blog-posts-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5 sm:gap-4"></div>
            </section>

            <!-- ==================== FORM YÊU CẦU BÁO GIÁ + GOOGLE MAP + FANPAGE FACEBOOK ==================== -->
            <section id="lien-he" class="space-y-6">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">

                    <!-- Cột trái: Form Yêu cầu & Báo giá -->
                    <div id="form-bao-gia" class="lg:col-span-5 bg-white rounded-xl p-4 sm:p-6 border border-gray-200/80 shadow-sm flex flex-col justify-between">
                        <div>
                            <div class="flatsome-section-title">
                                <h2 class="text-[13px] sm:text-base">Yêu cầu tư vấn &amp; Báo giá</h2>
                            </div>
                            <p class="text-xs sm:text-[13px] text-gray-600 mb-4">
                                Để lại thông tin dòng xe và hạng mục cần nâng cấp, kỹ thuật viên <strong>Đại Hoàn Mỹ Auto</strong> sẽ liên hệ tư vấn và gửi báo giá chi tiết trong 5 phút.
                            </p>

                            <form id="quote-form" class="space-y-3">
                                <div>
                                    <label for="q-name" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                                    <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn"
                                        class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand focus:ring-2 focus:ring-brand/15">
                                </div>
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                    <div>
                                        <label for="q-phone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                        <input id="q-phone" type="tel" required placeholder="0906.xxx.xxx"
                                            class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand focus:ring-2 focus:ring-brand/15">
                                    </div>
                                    <div>
                                        <label for="q-car" class="block text-xs font-semibold text-gray-700 mb-1">Dòng xe &amp; Đời xe</label>
                                        <input id="q-car" type="text" placeholder="VD: Mazda CX-5 2024"
                                            class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand focus:ring-2 focus:ring-brand/15">
                                    </div>
                                </div>
                                <div>
                                    <label for="q-service" class="block text-xs font-semibold text-gray-700 mb-1">Danh mục sản phẩm / dịch vụ quan tâm</label>
                                    <select id="q-service"
                                        class="w-full px-3.5 py-2.5 text-sm border border-gray-300 rounded-lg bg-white focus:outline-none focus:border-brand focus:ring-2 focus:ring-brand/15">
                                        <option value="Màn hình Android / Android Box">Màn hình Android ô tô / Android Box</option>
                                        <option value="Độ loa & Âm thanh">Độ loa &amp; Âm thanh / Cách âm</option>
                                        <option value="Camera hành trình / Camera 360 / Cảm biến">Camera hành trình / Camera 360 / Cảm biến TPMS</option>
                                        <option value="Bọc ghế da / Thảm lót sàn / Độ trần sao">Bọc ghế da Nappa / Thảm lót sàn / Độ trần sao</option>
                                        <option value="Cửa hít / Cốp điện / Smartkey">Cửa hít tự động / Cốp điện / Smartkey</option>
                                        <option value="Độ đèn Bi Laser / LED nội thất / Phim cách nhiệt">Độ đèn Bi Laser / LED nội thất / Phim cách nhiệt 3M</option>
                                        <option value="Tư vấn tổng thể theo xe">Tư vấn nâng cấp tổng thể theo xe</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="q-note" class="block text-xs font-semibold text-gray-700 mb-1">Ghi chú yêu cầu thêm</label>
                                    <textarea id="q-note" rows="3" placeholder="Ghi rõ sản phẩm muốn lắp hoặc thời gian dự kiến ghé xưởng..."
                                        class="w-full px-3.5 py-2 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-brand focus:ring-2 focus:ring-brand/15"></textarea>
                                </div>
                                <button type="submit"
                                    class="w-full py-2.5 px-4 rounded-lg bg-brand hover:bg-brand-dark text-white font-bold text-sm shadow transition">
                                    GỬI YÊU CẦU BÁO GIÁ NGAY
                                </button>
                            </form>
                        </div>
                    </div>

                    <!-- Cột giữa: Bản đồ Google Map 260 Nguyễn Hữu Thọ, Hòa Cường, Đà Nẵng -->
                    <div class="lg:col-span-4 bg-white rounded-xl p-4 sm:p-5 border border-gray-200/80 shadow-sm flex flex-col">
                        <div class="flatsome-section-title">
                            <h2 class="text-[13px] sm:text-base">Bản đồ chỉ đường</h2>
                        </div>
                        <p class="text-xs text-gray-600 mb-3">
                            <strong>Địa chỉ:</strong> 260 Nguyễn Hữu Thọ, Hòa Cường, Đà Nẵng • <strong>SĐT:</strong> <a href="tel:0906056466" class="text-brand font-bold">0906.056.466</a>
                        </p>
                        <div class="flex-1 min-h-[290px] w-full rounded-lg overflow-hidden border border-gray-200 bg-gray-100">
                            <iframe
                                title="Bản đồ Đại Hoàn Mỹ Auto - 260 Nguyễn Hữu Thọ, Hòa Cường, Đà Nẵng"
                                src="https://maps.google.com/maps?q=260%20Nguy%E1%BB%85n%20H%E1%BB%AFu%20Th%E1%BB%8D,%20H%C3%B2a%20C%C6%B0%E1%BB%9Dng,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full min-h-[290px] border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                                allowfullscreen>
                            </iframe>
                        </div>
                        <a href="https://www.google.com/maps/search/?api=1&query=Đại+Hoàn+Mỹ+Auto+260+Nguyễn+Hữu+Thọ+Hòa+Cường+Đà+Nẵng"
                            target="_blank" rel="noopener noreferrer"
                            class="mt-3 w-full inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-gray-100 hover:bg-brand hover:text-white text-gray-800 text-xs font-semibold transition">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a2 2 0 01-2.828 0l-4.243-4.243a8 8 0 1111.314 0z"/>
                                <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
                            </svg>
                            Mở trên Google Maps
                        </a>
                    </div>

                    <!-- Cột phải: Fanpage Facebook Đại Hoàn Mỹ Auto -->
                    <div class="lg:col-span-3 bg-white rounded-xl p-4 sm:p-5 border border-gray-200/80 shadow-sm flex flex-col">
                        <div class="flatsome-section-title">
                            <h2 class="text-[13px] sm:text-base">Fanpage Facebook</h2>
                        </div>
                        <!-- Thẻ Fanpage trực quan kết hợp khung nhúng chính thức -->
                        <div class="rounded-lg border border-gray-200 overflow-hidden bg-gray-50 flex-1 flex flex-col">
                            <div class="p-3 bg-gradient-to-r from-[#1877F2] to-[#0D5AC0] text-white flex items-center gap-2.5">
                                <img
                                    data-gdrive="1CoILUL0qQmYnEoL7lXk75i52x3aLxLjI"
                                    src="https://lh3.googleusercontent.com/d/1CoILUL0qQmYnEoL7lXk75i52x3aLxLjI=w200"
                                    alt="Fanpage Đại Hoàn Mỹ Auto"
                                    class="w-11 h-11 rounded-full object-contain bg-white p-1 shrink-0 border-2 border-white/80"
                                >
                                <div class="min-w-0">
                                    <p class="font-bold text-xs sm:text-sm truncate">Đại Hoàn Mỹ Auto</p>
                                    <p class="text-[11px] text-blue-100 truncate">facebook.com/hoanmyauto</p>
                                </div>
                            </div>
                            <div class="w-full flex-1 min-h-[230px] bg-white overflow-hidden">
                                <iframe
                                    title="Fanpage Facebook Đại Hoàn Mỹ Auto"
                                    src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fhoanmyauto&tabs=timeline&width=340&height=300&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                    class="w-full h-full min-h-[250px] border-0 overflow-hidden"
                                    scrolling="no"
                                    frameborder="0"
                                    allowfullscreen="true"
                                    allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                                </iframe>
                            </div>
                        </div>
                        <a href="https://www.facebook.com/hoanmyauto" target="_blank" rel="noopener noreferrer"
                            class="mt-3 w-full inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-[#1877F2] hover:bg-[#1464CC] text-white text-xs font-semibold transition">
                            <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24">
                                <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/>
                            </svg>
                            Theo dõi Fanpage Đại Hoàn Mỹ Auto
                        </a>
                    </div>
                </div>
            </section>
        </div>
    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="bg-brand-navy text-gray-300 border-t-4 border-brand w-full">
        <div class="ux-container py-8 md:py-10">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 md:gap-8 text-xs sm:text-[13px]">
                <!-- Cột 1: Thông tin doanh nghiệp -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img
                            data-gdrive="1CoILUL0qQmYnEoL7lXk75i52x3aLxLjI"
                            src="https://lh3.googleusercontent.com/d/1CoILUL0qQmYnEoL7lXk75i52x3aLxLjI=w300"
                            alt="Logo Đại Hoàn Mỹ Auto"
                            class="h-10 w-auto object-contain bg-white rounded p-1"
                        >
                        <div>
                            <h3 class="text-white font-bold text-sm">ĐẠI HOÀN MỸ AUTO</h3>
                            <p class="text-[11px] text-amber-400">daihoanmy.com</p>
                        </div>
                    </div>
                    <p class="text-gray-400 leading-relaxed">
                        Trung tâm nâng cấp nội thất, màn hình Android, camera 360, độ đèn tăng sáng, dán phim cách nhiệt và phụ kiện ô tô chính hãng tại Đà Nẵng.
                    </p>
                    <ul class="space-y-1.5 text-gray-300">
                        <li><strong>Địa chỉ:</strong> 260 Nguyễn Hữu Thọ, Hòa Cường, Đà Nẵng</li>
                        <li><strong>Hotline / Zalo:</strong> <a href="tel:0906056466" class="text-amber-400 font-bold hover:underline">0906.056.466</a></li>
                        <li><strong>Website:</strong> <a href="https://daihoanmy.com" class="hover:text-white">daihoanmy.com</a></li>
                        <li><strong>Giờ làm việc:</strong> 08:00 – 17:30 (Tất cả các ngày trong tuần)</li>
                    </ul>
                </div>

                <!-- Cột 2: Danh mục sản phẩm -->
                <div>
                    <h4 class="text-white font-bold uppercase text-xs tracking-wider pb-2 mb-3 border-b border-white/15">Danh mục sản phẩm</h4>
                    <ul class="space-y-2">
                        <li><a href="#man-hinh-am-thanh" class="hover:text-white transition">Màn hình &amp; Âm thanh ô tô</a></li>
                        <li><a href="#camera-an-toan" class="hover:text-white transition">Camera &amp; Thiết bị an toàn</a></li>
                        <li><a href="#noi-that-tien-nghi" class="hover:text-white transition">Nội thất &amp; Tiện nghi trong xe</a></li>
                        <li><a href="#do-den-ngoai-that" class="hover:text-white transition">Độ đèn &amp; Ngoại thất</a></li>
                        <li><a href="#dich-vu-lap-dat" class="hover:text-white transition">Dịch vụ lắp đặt &amp; Độ xe</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Cam kết & Hỗ trợ -->
                <div>
                    <h4 class="text-white font-bold uppercase text-xs tracking-wider pb-2 mb-3 border-b border-white/15">Chính sách khách hàng</h4>
                    <ul class="space-y-2">
                        <li><a href="#gioi-thieu" class="hover:text-white transition">Cam kết hàng chính hãng 100%</a></li>
                        <li><a href="#dich-vu-lap-dat" class="hover:text-white transition">Bảo hành điện tử toàn quốc</a></li>
                        <li><a href="#hinh-anh-thuc-te" class="hover:text-white transition">Hình ảnh lắp đặt thực tế</a></li>
                        <li><a href="#tin-tuc" class="hover:text-white transition">Tin tức &amp; Kinh nghiệm chăm sóc xe</a></li>
                        <li><a href="#form-bao-gia" class="hover:text-white transition">Đăng ký nhận báo giá ưu đãi</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Kết nối nhanh -->
                <div class="space-y-3">
                    <h4 class="text-white font-bold uppercase text-xs tracking-wider pb-2 mb-3 border-b border-white/15">Kết nối với chúng tôi</h4>
                    <p class="text-gray-400">Cập nhật khuyến mãi và các dự án độ xe mới nhất tại Fanpage Đại Hoàn Mỹ Auto.</p>
                    <div class="flex flex-wrap gap-2">
                        <a href="https://www.facebook.com/hoanmyauto" target="_blank" rel="noopener noreferrer"
                            class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-[#1877F2] hover:bg-[#1464CC] text-white text-xs font-semibold transition">
                            Facebook
                        </a>
                        <a href="https://zalo.me/0906056466" target="_blank" rel="noopener noreferrer"
                            class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-[#0068FF] hover:bg-[#0054CC] text-white text-xs font-semibold transition">
                            Chat Zalo
                        </a>
                        <a href="tel:0906056466"
                            class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs font-semibold transition">
                            0906.056.466
                        </a>
                    </div>
                </div>
            </div>
        </div>
        <div class="bg-black/30 py-3 border-t border-white/10">
            <div class="ux-container flex flex-col sm:flex-row items-center justify-between gap-2 text-[11.5px] text-gray-400">
                <p>&copy; 2026 <strong>Đại Hoàn Mỹ Auto (daihoanmy.com)</strong>. Tất cả quyền được bảo lưu.</p>
                <p>260 Nguyễn Hữu Thọ, Hòa Cường, Đà Nẵng</p>
            </div>
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
    <div class="floating-contact-bar" aria-label="Liên hệ nhanh">
        <!-- Facebook -->
        <a href="https://www.facebook.com/hoanmyauto" target="_blank" rel="noopener noreferrer" title="Fanpage Facebook Đại Hoàn Mỹ Auto"
            class="float-btn bg-[#1877F2] h-11 w-11 md:w-auto md:px-4 gap-2">
            <svg class="w-5 h-5 fill-current shrink-0" viewBox="0 0 24 24">
                <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/>
            </svg>
            <span class="hidden md:inline text-xs">Facebook</span>
        </a>

        <!-- Zalo -->
        <a href="https://zalo.me/0906056466" target="_blank" rel="noopener noreferrer" title="Nhắn tin Zalo 0906.056.466"
            class="float-btn bg-[#0068FF] h-11 w-11 md:w-auto md:px-4 gap-2">
            <span class="font-extrabold text-[11px] tracking-tighter border-2 border-white rounded-full w-6 h-6 flex items-center justify-center shrink-0">Zalo</span>
            <span class="hidden md:inline text-xs">Chat Zalo</span>
        </a>

        <!-- Hotline -->
        <a href="tel:0906056466" title="Gọi Hotline 0906.056.466"
            class="float-btn pulse-hotline bg-brand h-11 w-11 md:w-auto md:px-4 gap-2">
            <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
            </svg>
            <span class="hidden md:inline text-xs">0906.056.466</span>
        </a>

        <!-- Nút Lên đầu trang -->
        <button id="back-to-top" type="button" aria-label="Lên đầu trang"
            class="hidden float-btn bg-brand-navy/90 hover:bg-brand-navy w-10 h-10">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M5 15l7-7 7 7"/>
            </svg>
        </button>
    </div>

    <!-- ==================== MODAL CHI TIẾT SẢN PHẨM ==================== -->
    <div id="product-modal" class="fixed inset-0 z-[90] hidden items-center justify-center bg-black/60 p-3 sm:p-5">
        <div class="bg-white rounded-xl max-w-3xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button id="close-product-modal" type="button" aria-label="Đóng"
                class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-brand hover:text-white flex items-center justify-center transition">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
            <div id="product-modal-body" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- ==================== DRAWER GIỎ HÀNG ==================== -->
    <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-[85] hidden"></div>
    <aside id="cart-drawer"
        class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-[90] transform translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3.5 bg-brand-navy text-white">
            <h3 class="text-sm font-bold uppercase tracking-wide">Giỏ hàng của bạn</h3>
            <button id="close-cart-btn" type="button" aria-label="Đóng giỏ hàng" class="p-1 rounded hover:bg-white/15">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
        </div>
        <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm font-bold">
                <span>Tạm tính:</span>
                <span id="cart-total-price" class="text-brand text-base">0₫</span>
            </div>
            <button id="checkout-cart-btn" type="button"
                class="w-full py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white font-bold text-sm transition">
                ĐẶT HÀNG / ĐẶT LỊCH LẮP ĐẶT
            </button>
        </div>
    </aside>

    <!-- ==================== MODAL XEM ẢNH THỰC TẾ (LIGHTBOX) ==================== -->
    <div id="lightbox-modal" class="fixed inset-0 z-[95] hidden items-center justify-center bg-black/85 p-3 sm:p-6">
        <button id="lightbox-close" type="button" aria-label="Đóng ảnh"
            class="absolute top-4 right-4 w-10 h-10 rounded-full bg-white/15 hover:bg-brand text-white flex items-center justify-center transition">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
        </button>
        <button id="lightbox-prev" type="button" aria-label="Ảnh trước"
            class="absolute left-2 sm:left-5 top-1/2 -translate-y-1/2 w-10 h-10 rounded-full bg-white/15 hover:bg-brand text-white flex items-center justify-center transition">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
        </button>
        <img id="lightbox-img" src="" alt="Hình ảnh thực tế Đại Hoàn Mỹ Auto" class="max-w-full max-h-[85vh] rounded-lg object-contain shadow-2xl">
        <button id="lightbox-next" type="button" aria-label="Ảnh sau"
            class="absolute right-2 sm:right-5 top-1/2 -translate-y-1/2 w-10 h-10 rounded-full bg-white/15 hover:bg-brand text-white flex items-center justify-center transition">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
        </button>
    </div>

    <!-- ==================== MODAL ĐỌC BÀI VIẾT TIN TỨC ==================== -->
    <div id="article-modal" class="fixed inset-0 z-[92] hidden items-center justify-center bg-black/60 p-3 sm:p-5">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl relative p-5 sm:p-6">
            <button id="close-article-modal" type="button" aria-label="Đóng bài viết"
                class="absolute top-3 right-3 w-8 h-8 rounded-full bg-gray-100 hover:bg-brand hover:text-white flex items-center justify-center transition">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
            <div id="article-modal-body"></div>
        </div>
    </div>

    <!-- ==================== THÔNG BÁO TOAST THAY CHO ALERT ==================== -->
    <div id="toast-box"
        class="fixed bottom-4 left-1/2 -translate-x-1/2 z-[100] hidden items-center gap-2 px-4 py-2.5 rounded-lg bg-brand-navy text-white text-xs sm:text-sm font-medium shadow-xl max-w-[92vw]">
        <span id="toast-message"></span>
    </div>

    <!-- ==================== JAVASCRIPT DỮ LIỆU & TƯƠNG TÁC ==================== -->
    <script>
        /**
         * Hàm tạo URL ảnh từ Google Drive ID có cơ chế dự phòng đa tầng
         * giúp ảnh luôn hiển thị mượt mà trên mọi trình duyệt.
         */
        function getDriveImgUrl(fileId, width = 800) {
            return `https://lh3.googleusercontent.com/d/${fileId}=w${width}`;
        }

        function handleImgError(imgEl) {
            const fileId = imgEl.getAttribute('data-gdrive');
            const step = parseInt(imgEl.getAttribute('data-err-step') || '0', 10);
            if (fileId && step === 0) {
                imgEl.setAttribute('data-err-step', '1');
                imgEl.src = `https://drive.google.com/thumbnail?id=${fileId}&sz=w800`;
            } else if (step <= 1) {
                imgEl.setAttribute('data-err-step', '2');
                const label = encodeURIComponent(imgEl.alt || 'Dai Hoan My Auto');
                imgEl.src = `https://placehold.co/600x600/f3f4f6/1f2937?text=${label}`;
            }
        }

        // Gắn fallback tự động cho toàn bộ ảnh tĩnh có data-gdrive
        document.querySelectorAll('img[data-gdrive]').forEach(img => {
            img.addEventListener('error', function () {
                handleImgError(this);
            });
        });

        /**
         * Danh sách đầy đủ sản phẩm của Đại Hoàn Mỹ Auto theo đúng danh mục & hình ảnh thực tế
         */
        const PRODUCTS = [
            // === 1. MÀN HÌNH & ÂM THANH ===
            {
                id: 'sp-1',
                category: 'man-hinh-am-thanh',
                subCategory: 'man-hinh-android',
                subLabel: 'Màn hình Android ô tô',
                name: 'Màn Hình Z100 Zestech',
                driveId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
                originalPrice: 8400000,
                salePrice: 7400000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                desc: 'Màn hình Android Zestech Z100 chính hãng tích hợp bản đồ cảnh báo tốc độ, điều khiển giọng nói Kiki thông minh, lắp đặt giắc zin 100% theo xe.'
            },
            {
                id: 'sp-2',
                category: 'man-hinh-am-thanh',
                subCategory: 'man-hinh-android',
                subLabel: 'Màn hình Android ô tô',
                name: 'Màn Hình DVD Android OledPro A3 PlaTinum',
                driveId: '1tZC9e54fy_V52g31HKq3MqvNLmComkRC',
                originalPrice: 4500000,
                salePrice: 2990000,
                warranty: 'Bảo hành chính hãng 18 tháng',
                desc: 'Màn hình QLED sắc nét trong tầm giá quốc dân, hỗ trợ Apple CarPlay, kết nối 4G/Wi-Fi, giải trí đa phương tiện mượt mà.'
            },
            {
                id: 'sp-3',
                category: 'man-hinh-am-thanh',
                subCategory: 'man-hinh-android',
                subLabel: 'Màn hình Android ô tô',
                name: 'Màn hình ô tô thông minh Gotech G3',
                driveId: '14rvKFzdePxGGwnTkt-nEpg1_Q_9NoPvF',
                originalPrice: 6500000,
                salePrice: 5800000,
                warranty: 'Bảo hành chính hãng 24 tháng (1 đổi 1)',
                desc: 'Màn hình thông minh Gotech G3 giao diện mượt mà, trợ lý giọng nói tiếng Việt nhạy bén, tích hợp cảnh báo tốc độ và định vị xe.'
            },
            {
                id: 'sp-4',
                category: 'man-hinh-am-thanh',
                subCategory: 'man-hinh-android',
                subLabel: 'Màn hình Android ô tô',
                name: 'Màn Hình Teyes CC4 Pro',
                driveId: '1TaiIihAQVy2N-zHEvZw99XhYloiNvsxv',
                originalPrice: 26990000,
                salePrice: 23990000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                desc: 'Siêu phẩm màn hình Android cao cấp Teyes CC4 Pro hiệu năng đỉnh cao, âm thanh DSP chuyên nghiệp, màn hình sắc nét cùng giao diện 3D đẳng cấp.'
            },
            {
                id: 'sp-5',
                category: 'man-hinh-am-thanh',
                subCategory: 'android-box',
                subLabel: 'Android Box ô tô',
                name: 'Android Box Texpad TP650 Plus',
                driveId: '1lzzCpPziESmFucaObp6M-ZVho3eYKE8q',
                originalPrice: 7800000,
                salePrice: 6500000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                desc: 'Biến màn hình zin có Apple CarPlay thành màn hình Android chỉ trong 30 giây, không tháo lắp màn hình, giữ nguyên zin 100%.'
            },
            {
                id: 'sp-6',
                category: 'man-hinh-am-thanh',
                subCategory: 'do-loa-am-thanh',
                subLabel: 'Độ loa & Âm thanh',
                name: 'Loa Sub ô tô Audison APBX 10DS',
                driveId: '1H3diUFgbZoVctUdN1hFFoMQdDNXvrvdT',
                originalPrice: 10000000,
                salePrice: 8500000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                desc: 'Loa siêu trầm thương hiệu Ý Audison APBX 10DS cho dải âm trầm sâu lắng, uy lực, thiết kế thùng mỏng gọn gàng tối ưu không gian xe.'
            },
            {
                id: 'sp-7',
                category: 'man-hinh-am-thanh',
                subCategory: 'do-loa-am-thanh',
                subLabel: 'Độ loa & Âm thanh',
                name: 'Loa cánh Rainbow SL C6.2',
                driveId: '1lFGu32Ejw8_AWZ4Ip2LHSZwxm7kz-GNt',
                originalPrice: 7500000,
                salePrice: 6600000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                desc: 'Loa cánh 2-way thương hiệu Đức Rainbow SL C6.2 tái tạo trung âm trong trẻo, âm treble chi tiết, nâng tầm không gian âm nhạc trên xe.'
            },

            // === 2. CAMERA & THIẾT BỊ AN TOÀN ===
            {
                id: 'sp-8',
                category: 'camera-an-toan',
                subCategory: 'camera-hanh-trinh',
                subLabel: 'Camera hành trình',
                name: 'Camera hành trình Vietmap S720',
                driveId: '1rJTqf-IudE7Z-I9PNF_d9SloT7XOeYuR',
                originalPrice: 3990000,
                salePrice: 3490000,
                warranty: 'Bảo hành chính hãng 12 tháng',
                desc: 'Ghi hình siêu nét 4K trước sau, tích hợp cảnh báo biển báo giao thông, tốc độ giới hạn và camera phạt nguội bằng giọng nói.'
            },
            {
                id: 'sp-9',
                category: 'camera-an-toan',
                subCategory: 'camera-hanh-trinh',
                subLabel: 'Camera hành trình',
                name: 'Camera hành trình 70mai A800SE SpeedEye',
                driveId: '1y7tzFaEj9B0_47ZOA7vFBUIIRW_DzdW-',
                originalPrice: 3990000,
                salePrice: 3190000,
                warranty: 'Bảo hành chính hãng 12 tháng',
                desc: 'Camera hành trình 4K UHD sắc nét ngày và đêm, góc quay rộng, hỗ trợ ADAS cảnh báo lệch làn và va chạm phía trước.'
            },
            {
                id: 'sp-10',
                category: 'camera-an-toan',
                subCategory: 'camera-360',
                subLabel: 'Camera 360 độ ô tô',
                name: 'Camera 360 ô tô TexPad Zone 4 Plus',
                driveId: '1cVhdCOBPo1PBcysohPNzWues-typv640',
                originalPrice: 16560000,
                salePrice: 13800000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                desc: 'Hệ thống 4 mắt camera Sony siêu nét toàn cảnh quanh xe, xóa bỏ điểm mù, ghi hình hành trình 4 hướng và hỗ trợ đánh lái theo vô lăng.'
            },
            {
                id: 'sp-11',
                category: 'camera-an-toan',
                subCategory: 'cam-bien-ap-suat-lop',
                subLabel: 'Cảm biến áp suất lốp (TPMS)',
                name: 'Cảm Biến Áp Suất Lốp Ô Tô TexPad TX900',
                driveId: '1grVSNuxtImpuFVIvnDrUikuaaJ00GA2Q',
                originalPrice: 2800000,
                salePrice: 2350000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                desc: 'Theo dõi liên tục áp suất và nhiệt độ 4 lốp theo thời gian thực, cảnh báo tức thì khi lốp non hơi hoặc quá áp, nâng cao an toàn lái xe.'
            },
            {
                id: 'sp-12',
                category: 'camera-an-toan',
                subCategory: 'cam-bien-va-cham',
                subLabel: 'Cảm biến va chạm',
                name: 'Cảm biến lùi TexPad Zone 3 Sensor',
                driveId: '1QrWiXWd-GC15sU3o5Y8jpiheFbtMyVTp',
                originalPrice: 1500000,
                salePrice: 1200000,
                warranty: 'Bảo hành chính hãng 18 tháng',
                desc: 'Phát hiện chướng ngại vật phía sau nhanh chóng và chính xác bằng âm thanh & vạch khoảng cách, hỗ trợ lùi đỗ xe dễ dàng trong không gian hẹp.'
            },

            // === 3. NỘI THẤT & TIỆN NGHI TRONG XE ===
            {
                id: 'sp-13',
                category: 'noi-that-tien-nghi',
                subCategory: 'boc-ghe-da',
                subLabel: 'Bọc ghế da ô tô',
                name: 'Bọc Ghế Da Ô Tô Nappa',
                driveId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
                originalPrice: 9500000,
                salePrice: 7800000,
                warranty: 'Bảo hành đường may & bề mặt da 36 tháng',
                desc: 'Chất liệu da Nappa mềm mịn, thoáng khí, không mùi, may đo ôm form chuẩn từng dòng xe, tăng vẻ sang trọng vượt trội cho khoang nội thất.'
            },
            {
                id: 'sp-14',
                category: 'noi-that-tien-nghi',
                subCategory: 'boc-ghe-da',
                subLabel: 'Bọc ghế da ô tô',
                name: 'Bọc ghế da công nghiệp cho ô tô',
                driveId: '1Nb5-cO3brIj2ezYl0DM2FeToraLmQPUN',
                originalPrice: 6500000,
                salePrice: 5200000,
                warranty: 'Bảo hành 24 tháng',
                desc: 'Da công nghiệp cao cấp chống bám bẩn, dễ vệ sinh, đa dạng màu sắc phối theo sở thích, độ bền cao và chi phí tối ưu.'
            },
            {
                id: 'sp-15',
                category: 'noi-that-tien-nghi',
                subCategory: 'tham-lot-san',
                subLabel: 'Thảm lót sàn ô tô',
                name: 'Thảm Lót Sàn ô tô Kata',
                driveId: '1lg3cEcllr-CQMEXT4vCo3EIiejl74Ip2',
                originalPrice: 2490000,
                salePrice: 1990000,
                warranty: 'Bảo hành chính hãng 18 tháng',
                desc: 'Thảm lót sàn Kata cắt CNC chuẩn form xe, chất liệu PVC nguyên sinh an toàn không mùi, chống trơn trượt, dễ xịt rửa vệ sinh.'
            },
            {
                id: 'sp-16',
                category: 'noi-that-tien-nghi',
                subCategory: 'tham-lot-san',
                subLabel: 'Thảm lót sàn ô tô',
                name: 'Thảm lót sàn ô tô Kardo',
                driveId: '1AWSosI9HzvhRmlz5FkRY0CCtgurHa-A6',
                originalPrice: 2500000,
                salePrice: 2000000,
                warranty: 'Bảo hành chính hãng 18 tháng',
                desc: 'Thảm nhựa đúc TPE khuôn 3D Kardo thành cao ngăn nước và bụi bẩn tràn ra sàn nỉ, siêu bền bỉ và sang trọng.'
            },
            {
                id: 'sp-17',
                category: 'noi-that-tien-nghi',
                subCategory: 'do-tran-sao',
                subLabel: 'Độ trần sao / Bọc trần',
                name: 'Led trần sao rơi (360 bóng)',
                driveId: '1DG7Gt4dP9Zhkc4D1NexfMX48CtneVjOA',
                originalPrice: 7500000,
                salePrice: 6200000,
                warranty: 'Bảo hành 24 tháng',
                desc: 'Hiệu ứng bầu trời sao rơi 360 sợi quang tinh tế, đổi 64 màu qua app điện thoại, biến khoang cabin thành không gian hạng sang.'
            },
            {
                id: 'sp-18',
                category: 'noi-that-tien-nghi',
                subCategory: 'cua-hit-cop-dien',
                subLabel: 'Cửa hít tự động',
                name: 'Cửa hít ô tô tự động Master Door',
                driveId: '1Yu_EACTGqjhRSOd1hFlC5PZKncWrW1nW',
                originalPrice: 16500000,
                salePrice: 14000000,
                warranty: 'Bảo hành chính hãng 36 tháng',
                desc: 'Đóng cửa nhẹ nhàng êm ái không tiếng ồn, tự động hút chặt an toàn, lắp đặt Plug & Play chuẩn zin 100% theo từng dòng xe.'
            },
            {
                id: 'sp-19',
                category: 'noi-that-tien-nghi',
                subCategory: 'smartkey',
                subLabel: 'Đề nổ từ xa Smartkey',
                name: 'Smartkey Ô Tô DSmart - Chìa Khóa Thông Minh Thế Hệ Mới',
                driveId: '16-iOHohmiLJS43Rglte04zGcrSRyZvlT',
                originalPrice: 6500000,
                salePrice: 5500000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                desc: 'Đề nổ từ xa làm mát cabin trước khi lên xe, tự động lock/unlock cửa khi lại gần hoặc rời xa, tích hợp điều khiển trên điện thoại.'
            },

            // === 4. ĐỘ ĐÈN & NGOẠI THẤT ===
            {
                id: 'sp-20',
                category: 'do-den-ngoai-that',
                subCategory: 'do-den-tang-sang',
                subLabel: 'Độ đèn tăng sáng',
                name: 'Đèn bi Laser Mini Xlight F+ Ultra',
                driveId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
                originalPrice: 12000000,
                salePrice: 10500000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                desc: 'Bi Laser kích thước 1.8 inch nhỏ gọn lắp đẹp cho chóa hẹp, ánh sáng cos mịn, pha laser chiếu xa vượt trội, mặt cắt sắc nét không gây chói.'
            },
            {
                id: 'sp-21',
                category: 'do-den-ngoai-that',
                subCategory: 'den-led-noi-that',
                subLabel: 'Đèn LED nội thất',
                name: 'Bộ đèn LED khoang nội thất Ambient light V3 cao cấp',
                driveId: '1RyV6gmXqICgSLpfOFsGL2SHiPeZ6agkx',
                originalPrice: 4500000,
                salePrice: 3600000,
                warranty: 'Bảo hành 18 tháng',
                desc: 'Bộ LED viền nội thất 18 chi tiết 64 màu chạy đuổi theo nhạc, điều chỉnh độ sáng linh hoạt qua app điện thoại, tăng trải nghiệm lái xe ban đêm.'
            },
            {
                id: 'sp-22',
                category: 'do-den-ngoai-that',
                subCategory: 'phim-cach-nhiet',
                subLabel: 'Dán phim cách nhiệt',
                name: 'Phim Cách Nhiệt 3M CR20 Cho Kính Sườn Giữa Xe Ô Tô',
                driveId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
                originalPrice: 3200000,
                salePrice: 2700000,
                warranty: 'Bảo hành điện tử 3M 10 năm',
                desc: 'Phim cách nhiệt quang học 3M Crystalline CR20 cản tia UV 99.9%, cách nhiệt vượt trội, tạo không gian riêng tư mà không cản sóng GPS/ETC.'
            },
            {
                id: 'sp-23',
                category: 'do-den-ngoai-that',
                subCategory: 'phu-kien-trang-tri',
                subLabel: 'Phụ kiện trang trí',
                name: 'Vè che mưa xe Chevrolet Aveo (2011-2025) ABS cao cấp viền Inox',
                driveId: '1ulCe8i9-TnMJLsFirqc7Wa8p4zA3Q61I',
                originalPrice: 550000,
                salePrice: 420000,
                warranty: 'Bảo hành keo dán 12 tháng',
                desc: 'Nhựa ABS cao cấp viền Inox sáng bóng ôm khít thân xe Chevrolet Aveo, chống tạt mưa khi hé kính và tăng điểm nhấn ngoại thất.'
            }
        ];

        /**
         * 10 Hình ảnh thi công thực tế tại Đại Hoàn Mỹ Auto
         */
        const REAL_GALLERY = [
            { id: '1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F', caption: 'Thi công nâng cấp nội thất & phụ kiện tại Đại Hoàn Mỹ Auto' },
            { id: '1-cOVeygdnAjZKZh9qKAqkYu9_A0Oq5ZG', caption: 'Lắp đặt hoàn thiện chuẩn zin tại xưởng 260 Nguyễn Hữu Thọ' },
            { id: '1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8', caption: 'Kiểm tra kỹ thuật chi tiết trước khi bàn giao xe cho khách' },
            { id: '1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3', caption: 'Nâng cấp tiện nghi khoang lái thẩm mỹ, gọn gàng' },
            { id: '1rkxNAaXAOtlq8cc2EfadGJZhEwicVsaQ', caption: 'Hoàn thiện lắp đặt phụ kiện chính hãng tại Đà Nẵng' },
            { id: '1k6BtZB1YwuObW0aXq4DTPIi4OwntG4rv', caption: 'Kỹ thuật viên Đại Hoàn Mỹ Auto thi công chuyên nghiệp' },
            { id: '1n8yc-U7EmXg2r21HtTsMaFVM1-jthRQx', caption: 'Nâng cấp ánh sáng & ngoại thất xe ô tô' },
            { id: '1joDyCJEgLyoIp4Sofge_dGFmTln2Y1V-', caption: 'Chăm sóc và nâng cấp nội thất ô tô tỉ mỉ từng chi tiết' },
            { id: '1dVHP6XVChVjierGMDZE3IwHHKs0Kh0Jm', caption: 'Trải nghiệm thực tế sau khi nâng cấp tại Đại Hoàn Mỹ Auto' },
            { id: '152EvEMm724f4NKb5hm0b65odkey_FCYX', caption: 'Bàn giao xe hoàn thiện cho khách hàng tại Đà Nẵng' }
        ];

        /**
         * Danh mục các bài viết Tin tức hiển thị trên trang chủ
         */
        const BLOG_POSTS = [
            {
                id: 'blog-1',
                cat: 'man-hinh',
                catLabel: 'Màn hình & Camera',
                date: '10/12/2026',
                driveId: '1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F',
                title: 'Kinh nghiệm chọn màn hình Android ô tô chuẩn theo nhu cầu 2026',
                excerpt: 'Nên lắp màn hình Zestech, OledPro, Gotech hay Teyes? Hoặc giữ màn zin và dùng Android Box Texpad? Cùng tìm hiểu chi tiết.',
                content: `
                    <p>Khi nâng cấp giải trí cho xe hơi, chủ xe thường phân vân giữa việc thay <strong>màn hình Android nguyên khối</strong> (như Zestech Z100, OledPro A3 Platinum, Gotech G3, Teyes CC4 Pro) hoặc sử dụng <strong>Android Box Texpad TP650 Plus</strong>.</p>
                    <p class="mt-3"><strong>1. Trường hợp nên dùng Android Box:</strong> Xe đời mới đã có màn hình trung tâm lớn, sắc nét và hỗ trợ sẵn Apple CarPlay/Android Auto. Chỉ cần cắm cổng USB là có đủ YouTube, bản đồ Vietmap Live, điều khiển giọng nói.</p>
                    <p class="mt-3"><strong>2. Trường hợp nên thay màn hình Android:</strong> Xe có màn hình zin nhỏ, cảm ứng chậm hoặc muốn tích hợp thêm Camera 360 độ siêu nét và tinh chỉnh âm thanh DSP chuyên sâu.</p>
                    <p class="mt-3">Tại <strong>Đại Hoàn Mỹ Auto (260 Nguyễn Hữu Thọ, Đà Nẵng)</strong>, toàn bộ sản phẩm đều lắp đặt qua giắc cắm zin 100%, không cắt nối dây điện và kích hoạt bảo hành điện tử chính hãng.</p>
                `
            },
            {
                id: 'blog-2',
                cat: 'noi-that',
                catLabel: 'Nội thất & Bọc da',
                date: '05/12/2026',
                driveId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
                title: 'So sánh bọc ghế da Nappa và da công nghiệp: Nên chọn loại nào?',
                excerpt: 'Phân biệt độ mềm mịn, khả năng thoáng khí, độ bền và mức chi phí khi bọc lại ghế da ô tô tại Đà Nẵng.',
                content: `
                    <p>Ghế nỉ nguyên bản rất dễ bám bụi, thấm mồ hôi và gây mùi ẩm mốc trong điều kiện khí hậu miền Trung. Việc nâng cấp bọc ghế da giúp khoang xe sạch sẽ và sang trọng hơn hẳn.</p>
                    <p class="mt-3"><strong>• Da Nappa cao cấp:</strong> Bề mặt mịn mướt như da thật, ngồi cực êm, thoáng khí tốt, không bong tróc nứt gãy sau nhiều năm sử dụng. Phù hợp với xe gia đình muốn trải nghiệm tiện nghi cao cấp.</p>
                    <p class="mt-3"><strong>• Da công nghiệp:</strong> Độ bền tốt, chống thấm nước, dễ lau chùi với mức chi phí tiết kiệm hơn, rất phù hợp cho xe chạy dịch vụ hoặc sử dụng hàng ngày.</p>
                    <p class="mt-3">Liên hệ <strong>0906.056.466</strong> để xem trực tiếp mẫu da và phối màu miễn phí tại Đại Hoàn Mỹ Auto.</p>
                `
            },
            {
                id: 'blog-3',
                cat: 'do-den',
                catLabel: 'Độ đèn & Phim cách nhiệt',
                date: '28/11/2026',
                driveId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
                title: 'Độ đèn Bi Laser Mini Xlight F+ Ultra có đăng kiểm được không?',
                excerpt: 'Những lưu ý quan trọng về mặt cắt ánh sáng, đường kính bi và lắp đặt chuẩn kỹ thuật giúp tăng sáng an toàn tuyệt đối.',
                content: `
                    <p>Đèn pha nguyên bản trên nhiều dòng xe phổ thông thường bị yếu sáng khi di chuyển trời mưa hoặc đường đèo đêm. Dòng <strong>Bi Laser Mini Xlight F+ Ultra</strong> với kích thước 1.8 inch nhỏ gọn là giải pháp nâng sáng tối ưu mà vẫn giữ thẩm mỹ chóa đèn zin.</p>
                    <p class="mt-3">Tại Đại Hoàn Mỹ Auto, quá trình nâng cấp đèn sử dụng <strong>pát chuyên dụng theo từng dòng xe</strong>, căn chỉnh tâm sáng bằng bảng chuẩn kỹ thuật đảm bảo đường cắt Cos sắc nét, không gây chói mắt xe đối diện và an tâm vận hành lâu dài.</p>
                `
            },
            {
                id: 'blog-4',
                cat: 'do-den',
                catLabel: 'Độ đèn & Phim cách nhiệt',
                date: '20/11/2026',
                driveId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
                title: 'Cách nhận biết phim cách nhiệt 3M Crystalline chính hãng khi dán xe',
                excerpt: 'Hướng dẫn kiểm tra thông số cách nhiệt, tem phản quang và phiếu bảo hành điện tử 10 năm của phim 3M.',
                content: `
                    <p>Với nắng nóng gay gắt tại Đà Nẵng, dán phim cách nhiệt <strong>3M Crystalline (như mã CR20, CR60)</strong> giúp giảm tới hơn 60% tổng năng lượng mặt trời và cản 99.9% tia UV bảo vệ da cùng nội thất xe.</p>
                    <p class="mt-3">Khi dán phim 3M tại Đại Hoàn Mỹ Auto, khách hàng luôn được đo test thông số thực tế bằng máy chuyên dụng trước khi thi công trong phòng kín sạch bụi và nhận <strong>bảo hành điện tử 10 năm</strong> trực tiếp trên hệ thống 3M Việt Nam.</p>
                `
            }
        ];

        // Định dạng tiền tệ VNĐ chuẩn Flatsome
        function formatVND(amount) {
            return Number(amount).toLocaleString('vi-VN') + '₫';
        }

        // Tính phần trăm giảm giá
        function calcDiscountPercent(orig, sale) {
            if (!orig || orig <= sale) return 0;
            return Math.round(((orig - sale) / orig) * 100);
        }

        // Tạo HTML cho 1 Product Card chuẩn theme Flatsome (chữ nhỏ gọn, % giảm giá góc trái bên trên, không cắt chữ)
        function createProductCardHTML(p) {
            const discount = calcDiscountPercent(p.originalPrice, p.salePrice);
            return `
                <article class="flatsome-product-card group">
                    <div class="relative aspect-square w-full overflow-hidden bg-white border-b border-gray-100 cursor-pointer" onclick="openProductModal('${p.id}')">
                        ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
                        <img
                            data-gdrive="${p.driveId}"
                            src="${getDriveImgUrl(p.driveId, 600)}"
                            alt="${p.name}"
                            loading="lazy"
                            onerror="handleImgError(this)"
                            class="w-full h-full object-contain p-2 sm:p-2.5 group-hover:scale-105 transition-transform duration-300"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between gap-2">
                        <div>
                            <p class="text-[10px] uppercase tracking-wide text-gray-400 mb-0.5">${p.subLabel}</p>
                            <h3 onclick="openProductModal('${p.id}')" class="flatsome-product-title cursor-pointer">
                                ${p.name}
                            </h3>
                        </div>
                        <div class="space-y-2 pt-1">
                            <div class="flex flex-wrap items-baseline gap-x-2 gap-y-0.5">
                                <span class="text-[13px] sm:text-[14px] font-bold text-brand">${formatVND(p.salePrice)}</span>
                                ${p.originalPrice > p.salePrice ? `<span class="text-[11px] sm:text-[12px] text-gray-400 line-through">${formatVND(p.originalPrice)}</span>` : ''}
                            </div>
                            <div class="flex items-center gap-1.5">
                                <button type="button" onclick="addToCart('${p.id}')"
                                    class="flex-1 py-1.5 px-2 rounded bg-brand hover:bg-brand-dark text-white text-[11px] font-semibold transition text-center">
                                    Thêm vào giỏ
                                </button>
                                <button type="button" onclick="openProductModal('${p.id}')"
                                    class="py-1.5 px-2 rounded border border-gray-200 hover:border-brand hover:text-brand text-gray-600 text-[11px] font-medium transition">
                                    Chi tiết
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `;
        }

        // Render danh sách sản phẩm theo từng danh mục chính
        function renderCategoryGrid(categoryKey, subFilter = 'all') {
            const container = document.getElementById(`grid-${categoryKey}`);
            if (!container) return;
            const list = PRODUCTS.filter(p => p.category === categoryKey && (subFilter === 'all' || p.subCategory === subFilter));
            container.innerHTML = list.map(createProductCardHTML).join('');
        }

        // Xử lý chọn tab danh mục con
        function selectSubFilter(categoryKey, subKey) {
            const group = document.querySelector(`[data-filter-group="${categoryKey}"]`);
            if (group) {
                group.querySelectorAll('.sub-filter-btn').forEach(btn => {
                    const isActive = btn.getAttribute('data-sub') === subKey;
                    btn.classList.toggle('bg-brand', isActive);
                    btn.classList.toggle('text-white', isActive);
                    btn.classList.toggle('bg-gray-100', !isActive);
                    btn.classList.toggle('text-gray-700', !isActive);
                });
            }
            renderCategoryGrid(categoryKey, subKey);
        }

        // Render 10 hình ảnh thi công thực tế
        function renderRealGallery() {
            const grid = document.getElementById('real-gallery-grid');
            if (!grid) return;
            grid.innerHTML = REAL_GALLERY.map((item, idx) => `
                <button type="button" onclick="openLightbox(${idx})"
                    class="group relative aspect-[4/3] rounded-lg overflow-hidden border border-gray-200 bg-gray-100 focus:outline-none focus:ring-2 focus:ring-brand">
                    <img
                        data-gdrive="${item.id}"
                        src="${getDriveImgUrl(item.id, 600)}"
                        alt="${item.caption}"
                        loading="lazy"
                        onerror="handleImgError(this)"
                        class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                    >
                </button>
            `).join('');
        }

        // Render danh mục bài viết Tin tức trang chủ
        function renderBlogPosts(cat = 'all') {
            const grid = document.getElementById('blog-posts-grid');
            if (!grid) return;
            const filtered = BLOG_POSTS.filter(b => cat === 'all' || b.cat === cat);
            grid.innerHTML = filtered.map(post => `
                <article onclick="openArticleModal('${post.id}')"
                    class="bg-white border border-gray-200 rounded-lg overflow-hidden hover:shadow-md hover:border-gray-300 transition cursor-pointer flex flex-col">
                    <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
                        <img
                            data-gdrive="${post.driveId}"
                            src="${getDriveImgUrl(post.driveId, 600)}"
                            alt="${post.title}"
                            loading="lazy"
                            onerror="handleImgError(this)"
                            class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                        >
                    </div>
                    <div class="p-3.5 flex flex-col flex-1 justify-between gap-2">
                        <div>
                            <div class="flex items-center justify-between text-[11px] text-gray-400 mb-1">
                                <span class="text-brand font-semibold">${post.catLabel}</span>
                                <span>${post.date}</span>
                            </div>
                            <h3 class="text-[13.5px] font-bold text-gray-900 leading-snug hover:text-brand transition">
                                ${post.title}
                            </h3>
                            <p class="mt-1.5 text-xs text-gray-600 leading-relaxed">
                                ${post.excerpt}
                            </p>
                        </div>
                        <span class="text-xs font-semibold text-brand inline-flex items-center gap-1 pt-1">
                            Đọc tiếp &rarr;
                        </span>
                    </div>
                </article>
            `).join('');
        }

        function filterBlog(cat) {
            document.querySelectorAll('.blog-cat-btn').forEach(btn => {
                const isActive = btn.getAttribute('data-blog-cat') === cat;
                btn.classList.toggle('bg-brand', isActive);
                btn.classList.toggle('text-white', isActive);
                btn.classList.toggle('bg-gray-100', !isActive);
                btn.classList.toggle('text-gray-700', !isActive);
            });
            renderBlogPosts(cat);
        }

        // ==================== BANNER SLIDER TỰ TRƯỢT 3 GIÂY ====================
        let currentSlide = 0;
        let bannerInterval = null;
        const slides = document.querySelectorAll('.hero-slide');
        const dots = document.querySelectorAll('.banner-dot');

        function showSlide(index) {
            currentSlide = (index + slides.length) % slides.length;
            slides.forEach((s, i) => s.classList.toggle('active', i === currentSlide));
            dots.forEach((d, i) => {
                if (i === currentSlide) {
                    d.classList.add('w-6', 'bg-brand');
                    d.classList.remove('w-2.5', 'bg-white/60');
                } else {
                    d.classList.remove('w-6', 'bg-brand');
                    d.classList.add('w-2.5', 'bg-white/60');
                }
            });
        }

        function startBannerAutoPlay() {
            stopBannerAutoPlay();
            bannerInterval = setInterval(() => {
                showSlide(currentSlide + 1);
            }, 3000); // Tự trượt sau mỗi 3 giây
        }

        function stopBannerAutoPlay() {
            if (bannerInterval) clearInterval(bannerInterval);
        }

        document.getElementById('banner-prev').addEventListener('click', () => {
            showSlide(currentSlide - 1);
            startBannerAutoPlay();
        });
        document.getElementById('banner-next').addEventListener('click', () => {
            showSlide(currentSlide + 1);
            startBannerAutoPlay();
        });
        dots.forEach(dot => {
            dot.addEventListener('click', () => {
                showSlide(parseInt(dot.getAttribute('data-index'), 10));
                startBannerAutoPlay();
            });
        });

        // Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner
        let touchStartX = 0;
        const sliderEl = document.getElementById('hero-slider');
        sliderEl.addEventListener('touchstart', (e) => {
            touchStartX = e.changedTouches[0].screenX;
            stopBannerAutoPlay();
        }, { passive: true });
        sliderEl.addEventListener('touchend', (e) => {
            const diff = e.changedTouches[0].screenX - touchStartX;
            if (Math.abs(diff) > 40) {
                showSlide(diff > 0 ? currentSlide - 1 : currentSlide + 1);
            }
            startBannerAutoPlay();
        }, { passive: true });

        // ==================== GIỎ HÀNG (CART DRAWER) ====================
        let cart = [];

        function addToCart(productId) {
            const prod = PRODUCTS.find(p => p.id === productId);
            if (!prod) return;
            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...prod, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${prod.name}" vào giỏ hàng`);
        }

        function changeCartQty(productId, delta) {
            const item = cart.find(i => i.id === productId);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter(i => i.id !== productId);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
            const totalMoney = cart.reduce((sum, i) => sum + i.salePrice * i.qty, 0);
            document.getElementById('cart-count-badge').textContent = totalQty;
            document.getElementById('cart-total-price').textContent = formatVND(totalMoney);

            const container = document.getElementById('cart-items-container');
            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-10 text-gray-400 text-sm">
                        <p>Giỏ hàng hiện đang trống.</p>
                        <p class="text-xs mt-1">Chọn sản phẩm để nhận báo giá &amp; đặt lịch lắp đặt.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 rounded-lg border border-gray-200 bg-white">
                    <img data-gdrive="${item.driveId}" src="${getDriveImgUrl(item.driveId, 200)}" alt="${item.name}" onerror="handleImgError(this)"
                        class="w-16 h-16 object-contain rounded bg-gray-50 border border-gray-100 shrink-0">
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-semibold text-gray-800 leading-snug">${item.name}</p>
                        <p class="text-xs font-bold text-brand mt-1">${formatVND(item.salePrice)}</p>
                        <div class="flex items-center gap-2 mt-2">
                            <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">-</button>
                            <span class="text-xs font-semibold w-5 text-center">${item.qty}</span>
                            <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openCart() {
            document.getElementById('cart-overlay').classList.remove('hidden');
            document.getElementById('cart-drawer').classList.remove('translate-x-full');
        }
        function closeCart() {
            document.getElementById('cart-overlay').classList.add('hidden');
            document.getElementById('cart-drawer').classList.add('translate-x-full');
        }

        document.getElementById('open-cart-btn').addEventListener('click', openCart);
        document.getElementById('close-cart-btn').addEventListener('click', closeCart);
        document.getElementById('cart-overlay').addEventListener('click', closeCart);
        document.getElementById('checkout-cart-btn').addEventListener('click', () => {
            if (cart.length === 0) {
                showToast('Vui lòng chọn ít nhất 1 sản phẩm trước khi đặt hàng!');
                return;
            }
            const summary = cart.map(i => `${i.name} (x${i.qty})`).join(', ');
            closeCart();
            document.getElementById('q-note').value = `Đặt mua / lắp đặt: ${summary}`;
            document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã điền danh sách giỏ hàng vào Form đặt lịch bên dưới!');
        });

        // ==================== MODAL CHI TIẾT SẢN PHẨM ====================
        function openProductModal(productId) {
            const p = PRODUCTS.find(x => x.id === productId);
            if (!p) return;
            const discount = calcDiscountPercent(p.originalPrice, p.salePrice);
            const body = document.getElementById('product-modal-body');
            body.innerHTML = `
                <div class="grid grid-cols-1 md:grid-cols-2 gap-5 items-start">
                    <div class="relative aspect-square rounded-lg border border-gray-200 bg-white overflow-hidden flex items-center justify-center p-3">
                        ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
                        <img data-gdrive="${p.driveId}" src="${getDriveImgUrl(p.driveId, 900)}" alt="${p.name}" onerror="handleImgError(this)" class="w-full h-full object-contain">
                    </div>
                    <div class="space-y-3">
                        <p class="text-xs font-semibold uppercase tracking-wide text-brand">${p.subLabel}</p>
                        <h3 class="text-lg font-bold text-gray-900 leading-snug">${p.name}</h3>
                        <div class="flex items-baseline gap-2.5 py-2 border-y border-gray-100">
                            <span class="text-xl font-extrabold text-brand">${formatVND(p.salePrice)}</span>
                            ${p.originalPrice > p.salePrice ? `<span class="text-sm text-gray-400 line-through">${formatVND(p.originalPrice)}</span>` : ''}
                        </div>
                        <p class="text-sm text-gray-700 leading-relaxed">${p.desc}</p>
                        <ul class="text-xs text-gray-600 space-y-1.5 bg-gray-50 p-3 rounded-lg border border-gray-100">
                            <li>&bull; <strong>Chính sách:</strong> ${p.warranty}</li>
                            <li>&bull; <strong>Lắp đặt:</strong> Miễn phí công lắp đặt tại 260 Nguyễn Hữu Thọ, Đà Nẵng</li>
                            <li>&bull; <strong>Hỗ trợ nhanh:</strong> Hotline / Zalo <a href="tel:0906056466" class="text-brand font-bold">0906.056.466</a></li>
                        </ul>
                        <div class="flex flex-wrap gap-2 pt-2">
                            <button type="button" onclick="addToCart('${p.id}'); closeProductModal();"
                                class="flex-1 py-2.5 px-4 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs sm:text-sm font-bold transition">
                                Thêm vào giỏ hàng
                            </button>
                            <button type="button" onclick="requestQuoteForProduct('${p.name.replace(/'/g, "\\'")}')"
                                class="flex-1 py-2.5 px-4 rounded-lg bg-brand-navy hover:bg-gray-800 text-white text-xs sm:text-sm font-bold transition">
                                Đặt lịch lắp ngay
                            </button>
                        </div>
                    </div>
                </div>
            `;
            const modal = document.getElementById('product-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeProductModal() {
            const modal = document.getElementById('product-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function requestQuoteForProduct(prodName) {
            closeProductModal();
            document.getElementById('q-note').value = `Tư vấn & báo giá lắp đặt sản phẩm: ${prodName}`;
            document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
            showToast('Vui lòng nhập SĐT để kỹ thuật viên gọi báo giá ngay!');
        }

        document.getElementById('close-product-modal').addEventListener('click', closeProductModal);
        document.getElementById('product-modal').addEventListener('click', (e) => {
            if (e.target.id === 'product-modal') closeProductModal();
        });

        // ==================== LIGHTBOX 10 ẢNH THỰC TẾ ====================
        let lightboxIndex = 0;

        function openLightbox(idx) {
            lightboxIndex = idx;
            updateLightboxImg();
            const lb = document.getElementById('lightbox-modal');
            lb.classList.remove('hidden');
            lb.classList.add('flex');
        }

        function updateLightboxImg() {
            const item = REAL_GALLERY[lightboxIndex];
            const img = document.getElementById('lightbox-img');
            img.setAttribute('data-gdrive', item.id);
            img.setAttribute('data-err-step', '0');
            img.alt = item.caption;
            img.src = getDriveImgUrl(item.id, 1400);
            img.onerror = function () { handleImgError(this); };
        }

        function closeLightbox() {
            const lb = document.getElementById('lightbox-modal');
            lb.classList.add('hidden');
            lb.classList.remove('flex');
        }

        document.getElementById('lightbox-close').addEventListener('click', closeLightbox);
        document.getElementById('lightbox-prev').addEventListener('click', () => {
            lightboxIndex = (lightboxIndex - 1 + REAL_GALLERY.length) % REAL_GALLERY.length;
            updateLightboxImg();
        });
        document.getElementById('lightbox-next').addEventListener('click', () => {
            lightboxIndex = (lightboxIndex + 1) % REAL_GALLERY.length;
            updateLightboxImg();
        });
        document.getElementById('lightbox-modal').addEventListener('click', (e) => {
            if (e.target.id === 'lightbox-modal') closeLightbox();
        });

        // ==================== MODAL BÀI VIẾT TIN TỨC ====================
        function openArticleModal(articleId) {
            const post = BLOG_POSTS.find(b => b.id === articleId);
            if (!post) return;
            document.getElementById('article-modal-body').innerHTML = `
                <p class="text-xs font-semibold text-brand uppercase mb-1">${post.catLabel} &bull; ${post.date}</p>
                <h3 class="text-lg sm:text-xl font-bold text-gray-900 mb-3">${post.title}</h3>
                <div class="aspect-[16/9] rounded-lg overflow-hidden mb-4 bg-gray-100">
                    <img data-gdrive="${post.driveId}" src="${getDriveImgUrl(post.driveId, 900)}" alt="${post.title}" onerror="handleImgError(this)" class="w-full h-full object-cover">
                </div>
                <div class="text-sm text-gray-700 leading-relaxed">${post.content}</div>
            `;
            const modal = document.getElementById('article-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeArticleModal() {
            const modal = document.getElementById('article-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        document.getElementById('close-article-modal').addEventListener('click', closeArticleModal);
        document.getElementById('article-modal').addEventListener('click', (e) => {
            if (e.target.id === 'article-modal') closeArticleModal();
        });

        // ==================== TÌM KIẾM NHANH TRÊN HEADER ====================
        const searchInput = document.getElementById('header-search-input');
        const searchDropdown = document.getElementById('search-results-dropdown');

        function renderSearchDropdown(keyword) {
            const q = keyword.trim().toLowerCase();
            if (!q) {
                searchDropdown.classList.add('hidden');
                return;
            }
            const matches = PRODUCTS.filter(p =>
                p.name.toLowerCase().includes(q) ||
                p.subLabel.toLowerCase().includes(q)
            );
            if (matches.length === 0) {
                searchDropdown.innerHTML = `<div class="p-3.5 text-xs text-gray-500 text-center">Không tìm thấy sản phẩm phù hợp với "${keyword}"</div>`;
            } else {
                searchDropdown.innerHTML = matches.slice(0, 8).map(p => `
                    <button type="button" onclick="openProductModal('${p.id}'); searchDropdown.classList.add('hidden');"
                        class="w-full flex items-center gap-3 p-2.5 hover:bg-gray-50 text-left transition">
                        <img data-gdrive="${p.driveId}" src="${getDriveImgUrl(p.driveId, 150)}" alt="${p.name}" onerror="handleImgError(this)"
                            class="w-11 h-11 object-contain rounded border border-gray-100 bg-white shrink-0">
                        <div class="min-w-0 flex-1">
                            <p class="text-xs font-semibold text-gray-800 leading-snug">${p.name}</p>
                            <div class="flex items-center gap-2 mt-0.5">
                                <span class="text-xs font-bold text-brand">${formatVND(p.salePrice)}</span>
                                <span class="text-[10.5px] text-gray-400 line-through">${formatVND(p.originalPrice)}</span>
                            </div>
                        </div>
                    </button>
                `).join('');
            }
            searchDropdown.classList.remove('hidden');
        }

        searchInput.addEventListener('input', (e) => renderSearchDropdown(e.target.value));
        document.getElementById('header-search-form').addEventListener('submit', (e) => {
            e.preventDefault();
            renderSearchDropdown(searchInput.value);
        });
        document.addEventListener('click', (e) => {
            if (!e.target.closest('#header-search-form') && !e.target.closest('#search-results-dropdown')) {
                searchDropdown.classList.add('hidden');
            }
        });

        // ==================== MOBILE MENU DRAWER ====================
        const mobileOverlay = document.getElementById('mobile-menu-overlay');
        const mobileDrawer = document.getElementById('mobile-menu-drawer');

        function openMobileMenu() {
            mobileOverlay.classList.remove('hidden');
            mobileDrawer.classList.remove('-translate-x-full');
        }
        function closeMobileMenu() {
            mobileOverlay.classList.add('hidden');
            mobileDrawer.classList.add('-translate-x-full');
        }

        document.getElementById('open-mobile-menu').addEventListener('click', openMobileMenu);
        document.getElementById('close-mobile-menu').addEventListener('click', closeMobileMenu);
        mobileOverlay.addEventListener('click', closeMobileMenu);

        document.querySelectorAll('.mobile-nav-link').forEach(link => {
            link.addEventListener('click', closeMobileMenu);
        });

        document.querySelectorAll('.mobile-acc-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                const panel = btn.nextElementSibling;
                const icon = btn.querySelector('svg');
                panel.classList.toggle('hidden');
                icon.classList.toggle('rotate-180');
            });
        });

        // ==================== FORM BÁO GIÁ TRANG CHỦ ====================
        document.getElementById('quote-form').addEventListener('submit', function (e) {
            e.preventDefault();
            const name = document.getElementById('q-name').value.trim();
            const phone = document.getElementById('q-phone').value.trim();
            if (!name || !phone) {
                showToast('Vui lòng nhập họ tên và số điện thoại!');
                return;
            }
            showToast(`Cảm ơn ${name}! Đại Hoàn Mỹ Auto sẽ gọi lại số ${phone} để báo giá ngay.`);
            this.reset();
        });

        // ==================== TOAST & BACK TO TOP ====================
        let toastTimer = null;
        function showToast(msg) {
            const box = document.getElementById('toast-box');
            document.getElementById('toast-message').textContent = msg;
            box.classList.remove('hidden');
            box.classList.add('flex');
            if (toastTimer) clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                box.classList.add('hidden');
                box.classList.remove('flex');
            }, 3500);
        }

        const backToTopBtn = document.getElementById('back-to-top');
        window.addEventListener('scroll', () => {
            if (window.scrollY > 360) {
                backToTopBtn.classList.remove('hidden');
            } else {
                backToTopBtn.classList.add('hidden');
            }
        });
        backToTopBtn.addEventListener('click', () => {
            window.scrollTo({ top: 0, behavior: 'smooth' });
        });

        // ==================== KHỞI TẠO TOÀN BỘ GIAO DIỆN KHI TẢI TRANG ====================
        window.onload = function () {
            renderCategoryGrid('man-hinh-am-thanh', 'all');
            renderCategoryGrid('camera-an-toan', 'all');
            renderCategoryGrid('noi-that-tien-nghi', 'all');
            renderCategoryGrid('do-den-ngoai-that', 'all');
            renderRealGallery();
            renderBlogPosts('all');
            updateCartUI();
            startBannerAutoPlay();
        };
    </script>
</body>
</html>
