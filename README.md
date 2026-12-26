[valentine.html](https://github.com/user-attachments/files/36855565/valentine.html)
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CANDLE CASTLE 燭堡手作香氛｜情人節塔羅香氣祝福</title>

  <!-- Google Fonts: Noto Serif TC & Noto Sans TC -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500&family=Noto+Serif+TC:wght@400;600;700&display=swap"
    rel="stylesheet"
  />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            brandPink: '#F3BDB7',
            brandApricot: '#FAD7C3',
            brandBg: '#FFF9F7',
            brandWhite: '#FFFFFF',
            brandBlack: '#1A1A1A',
          },
          fontFamily: {
            serif: ['"Noto Serif TC"', 'serif'],
            sans: ['"Noto Sans TC"', 'sans-serif'],
          },
        },
      },
    };
  </script>

  <style>
    /* 基礎背景與字體抗鋸齒 */
    body {
      background-color: #FFF9F7;
      color: #1A1A1A;
      font-family: 'Noto Sans TC', sans-serif;
      -webkit-font-smoothing: antialiased;
    }

    /* 塔羅牌背輕柔懸浮動畫 */
    @keyframes gentleFloat {
      0%, 100% {
        transform: translateY(0px);
      }
      50% {
        transform: translateY(-8px);
      }
    }

    .animate-float {
      animation: gentleFloat 4s ease-in-out infinite;
    }

    /* 3D 翻牌容器與過場動畫 */
    .perspective-1000 {
      perspective: 1000px;
    }

    .card-flipping {
      animation: flipRevealOut 0.68s cubic-bezier(0.4, 0, 0.2, 1) forwards;
    }

    @keyframes flipRevealOut {
      0% {
        transform: rotateY(0deg) scale(1);
        opacity: 1;
      }
      50% {
        transform: rotateY(90deg) scale(1.05);
        opacity: 0.75;
      }
      100% {
        transform: rotateY(180deg) scale(0.95);
        opacity: 0;
      }
    }

    /* 結果卡片浮現動畫 */
    .result-reveal {
      animation: cardFadeUp 0.7s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    @keyframes cardFadeUp {
      0% {
        opacity: 0;
        transform: translateY(18px) scale(0.98);
      }
      100% {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }
  </style>
</head>

<body class="min-h-screen flex flex-col justify-between bg-brandBg text-brandBlack selection:bg-brandPink/40">

  <!-- ==================== 頂部品牌識別 Header ==================== -->
  <header class="w-full pt-8 pb-3 px-6 text-center">
    <div class="inline-flex flex-col items-center">
      <span class="font-serif text-xs tracking-[0.34em] text-brandBlack uppercase">
        CANDLE CASTLE
      </span>
      <span class="font-serif text-base font-semibold tracking-[0.24em] text-brandBlack mt-1">
        燭堡手作香氛
      </span>
      <span class="mt-2 inline-block px-3.5 py-1 rounded-full bg-brandApricot/45 border border-brandPink/60 text-[11px] tracking-[0.16em] text-brandBlack/80">
        Valentine's Day Limited · 情人節塔羅祝福
      </span>
    </div>
  </header>

  <!-- ==================== 主要互動內容區 ==================== -->
  <main class="flex-1 w-full max-w-md mx-auto px-5 py-4 flex flex-col items-center justify-center">

    <!-- 狀態一：首頁抽牌畫面 -->
    <section id="draw-section" class="w-full flex flex-col items-center text-center">
      <p class="text-[13.5px] leading-[1.85] text-brandBlack/80 max-w-[300px] mb-8 font-light">
        擺好寶石擴香石與粉紅玫瑰後，靜下心默念彼此的名字，點擊下方抽出屬於你們的香氣指引牌。
      </p>

      <!-- 互動式塔羅牌背（玫瑰與寶石極簡線稿） -->
      <div class="perspective-1000 mb-9">
        <button
          id="tarot-card-back"
          type="button"
          aria-label="抽取情人節塔羅祝福牌"
          class="group relative w-[212px] h-[344px] rounded-2xl p-3 bg-gradient-to-br from-[#F3BDB7] via-[#F7CCBF] to-[#FAD7C3] shadow-[0_16px_36px_-12px_rgba(243,189,183,0.85)] hover:shadow-[0_20px_42px_-10px_rgba(243,189,183,1)] transition-all duration-300 active:scale-95 focus:outline-none animate-float cursor-pointer"
        >
          <!-- 外層細線框 -->
          <div class="w-full h-full rounded-xl border border-brandBlack/25 bg-brandWhite/30 p-2 flex items-center justify-center">
            <!-- 內層細線框 -->
            <div class="w-full h-full rounded-lg border border-brandBlack/40 flex flex-col items-center justify-between py-5 px-3 relative">
              <!-- 四角星芒 -->
              <span class="absolute top-2 left-2.5 text-brandBlack/60 text-[10px]">✦</span>
              <span class="absolute top-2 right-2.5 text-brandBlack/60 text-[10px]">✦</span>
              <span class="absolute bottom-2 left-2.5 text-brandBlack/60 text-[10px]">✦</span>
              <span class="absolute bottom-2 right-2.5 text-brandBlack/60 text-[10px]">✦</span>

              <span class="font-serif text-[9px] tracking-[0.28em] text-brandBlack/75 uppercase">
                CANDLE CASTLE
              </span>

              <!-- 中央玫瑰與寶石極簡線稿 SVG -->
              <div class="my-auto transition-transform duration-500 group-hover:scale-105">
                <svg class="w-28 h-28" viewBox="0 0 120 120" fill="none" xmlns="http://www.w3.org/2000/svg">
                  <!-- 外圍虛線光環 -->
                  <circle cx="60" cy="60" r="48" stroke="#1A1A1A" stroke-width="0.75" stroke-dasharray="2 3" opacity="0.45" />
                  <!-- 寶石多邊形外框 -->
                  <polygon points="60,12 96,36 96,84 60,108 24,84 24,36" stroke="#1A1A1A" stroke-width="0.9" fill="#FFFFFF" fill-opacity="0.35" />
                  <!-- 寶石切面線條 -->
                  <path d="M60 12 L60 28 M96 36 L82 44 M96 84 L82 76 M60 108 L60 92 M24 84 L38 76 M24 36 L38 44" stroke="#1A1A1A" stroke-width="0.65" opacity="0.4" />
                  <!-- 內層玫瑰線稿 -->
                  <path d="M60 40 C66 40 70 45 68 51 C66 56 59 58 55 54 C51 50 53 43 59 42" stroke="#1A1A1A" stroke-width="1.25" stroke-linecap="round" />
                  <path d="M60 34 C71 34 78 43 75 54 C72 64 60 69 50 63 C42 58 42 45 50 38" stroke="#1A1A1A" stroke-width="1.15" stroke-linecap="round" />
                  <path d="M47 61 C52 71 68 71 73 61" stroke="#1A1A1A" stroke-width="1.05" stroke-linecap="round" />
                  <!-- 花莖與葉片 -->
                  <path d="M60 68 L60 88" stroke="#1A1A1A" stroke-width="1.05" stroke-linecap="round" />
                  <path d="M60 79 C55 77 52 74 51 71 C55 71 58 74 60 79 Z" stroke="#1A1A1A" stroke-width="0.95" fill="#F3BDB7" fill-opacity="0.6" />
                  <path d="M60 82 C65 80 68 77 69 74 C65 74 62 77 60 82 Z" stroke="#1A1A1A" stroke-width="0.95" fill="#FAD7C3" fill-opacity="0.7" />
                  <!-- 頂部星芒 -->
                  <path d="M60 20 L61.5 24.5 L66 26 L61.5 27.5 L60 32 L58.5 27.5 L54 26 L58.5 24.5 Z" fill="#1A1A1A" opacity="0.75" />
                </svg>
              </div>

              <span class="font-serif text-[9px] tracking-[0.24em] text-brandBlack/75 uppercase">
                TAROT BLESSING
              </span>
            </div>
          </div>
        </button>
      </div>

      <!-- 主行動按鈕 -->
      <button
        id="draw-btn"
        type="button"
        class="w-full max-w-[264px] py-3.5 px-7 rounded-full bg-brandBlack text-brandWhite text-sm tracking-[0.14em] shadow-[0_10px_24px_-8px_rgba(26,26,26,0.4)] hover:bg-brandBlack/90 active:scale-[0.98] transition-all duration-200 cursor-pointer"
      >
        抽取你們的情人節祝福
      </button>
    </section>

    <!-- 狀態二：抽牌結果畫面（IG 限動截圖友善白色相框） -->
    <section id="result-section" class="w-full hidden flex-col items-center">
      <article
        id="result-card"
        class="w-full bg-brandWhite rounded-3xl border border-brandPink shadow-[0_14px_38px_-14px_rgba(243,189,183,0.55)] px-6 pt-6 pb-5 flex flex-col items-center text-center"
      >
        <!-- 相框頂部微標 -->
        <p class="font-serif text-[10px] tracking-[0.26em] text-brandBlack/50 uppercase mb-4">
          VALENTINE'S TAROT BLESSING
        </p>

        <!-- 塔羅牌圖片區（自動抓取 GitHub 圖片，讀取失敗時切換為優雅線稿替代牌面） -->
        <div class="w-[178px] aspect-[2/3.2] rounded-2xl overflow-hidden border border-brandPink/60 bg-brandBg shadow-sm mb-4 relative flex items-center justify-center">
          <img
            id="card-image"
            src=""
            alt="塔羅牌面"
            class="w-full h-full object-cover"
          />

          <!-- Fallback 極簡線稿牌面 -->
          <div
            id="card-fallback"
            class="hidden absolute inset-0 w-full h-full bg-gradient-to-b from-[#FFF9F7] via-[#FFF4F0] to-[#FCEBE4] p-2.5 flex flex-col items-center justify-between"
          >
            <div class="w-full h-full rounded-xl border border-brandPink p-2.5 flex flex-col items-center justify-between">
              <span id="fallback-roman" class="font-serif text-xs tracking-[0.22em] text-brandBlack/75 pt-1">
                0
              </span>

              <!-- 玫瑰與星芒線稿裝飾 -->
              <svg class="w-20 h-20" viewBox="0 0 100 100" fill="none" xmlns="http://www.w3.org/2000/svg">
                <circle cx="50" cy="50" r="36" stroke="#F3BDB7" stroke-width="1" stroke-dasharray="2 3" />
                <path d="M50 18 L52.5 26.5 L61 29 L52.5 31.5 L50 40 L47.5 31.5 L39 29 L47.5 26.5 Z" fill="#F3BDB7" />
                <path d="M50 44 C55 44 58 48 56 53 C54 57 48 58 45 54 C42 50 44 45 49 44" stroke="#1A1A1A" stroke-width="1" stroke-linecap="round" opacity="0.7" />
                <path d="M50 58 L50 80" stroke="#1A1A1A" stroke-width="0.9" stroke-linecap="round" opacity="0.55" />
                <path d="M50 70 C44 68 41 64 41 60 C46 61 49 65 50 70 Z" stroke="#1A1A1A" stroke-width="0.85" fill="#FAD7C3" fill-opacity="0.7" opacity="0.7" />
                <path d="M50 73 C56 71 59 67 59 63 C54 64 51 68 50 73 Z" stroke="#1A1A1A" stroke-width="0.85" fill="#F3BDB7" fill-opacity="0.6" opacity="0.7" />
              </svg>

              <div class="pb-1 text-center">
                <p id="fallback-zh" class="font-serif text-base font-semibold tracking-[0.15em] text-brandBlack">
                  愚者
                </p>
                <p id="fallback-en" class="text-[8.5px] tracking-[0.16em] text-brandBlack/55 uppercase mt-0.5">
                  The Fool
                </p>
              </div>
            </div>
          </div>
        </div>

        <!-- 牌號與中英文牌名 -->
        <h2 id="card-title" class="font-serif text-lg sm:text-xl font-semibold tracking-[0.08em] text-brandBlack mb-3">
          0. 愚者 · The Fool
        </h2>

        <!-- 細緻分隔線 -->
        <div class="w-12 h-[1px] bg-brandPink/80 mb-4"></div>

        <!-- 區塊一：情人節祝福 -->
        <div class="w-full text-left mb-4 px-1">
          <h3 class="text-xs font-medium tracking-[0.12em] text-brandBlack mb-1.5">
            <span class="text-brandPink mr-1">✦</span>情人節祝福
          </h3>
          <p id="card-blessing" class="text-[13.5px] leading-[1.82] text-brandBlack/85 font-light">
            <!-- JS 動態填入 -->
          </p>
        </div>

        <!-- 區塊二：專屬用香儀式 -->
        <div class="w-full text-left bg-brandBg rounded-2xl border border-brandApricot/70 p-4 mb-5">
          <h3 class="text-xs font-medium tracking-[0.12em] text-brandBlack mb-1.5">
            <span class="text-brandPink mr-1">✦</span>專屬用香儀式
          </h3>
          <p id="card-ritual" class="text-[13px] leading-[1.8] text-brandBlack/80 font-light">
            <!-- JS 動態填入 -->
          </p>
        </div>

        <!-- 品牌截圖浮水印 -->
        <p class="font-serif text-[10.5px] tracking-[0.16em] text-brandBlack/45">
          CANDLE CASTLE 燭堡手作香氛 · 2027 Valentine's Edition
        </p>
      </article>

      <!-- 截圖提示與重新抽取按鈕 -->
      <p class="text-xs text-brandBlack/55 tracking-wider mt-5 mb-4 text-center">
        ✧ 歡迎截圖保存這張祝福卡，分享你們的香氣時刻 ✧
      </p>

      <button
        id="redraw-btn"
        type="button"
        class="py-2.5 px-7 rounded-full border border-brandBlack/80 text-brandBlack text-xs tracking-[0.16em] hover:bg-brandBlack hover:text-brandWhite active:scale-[0.98] transition-all duration-200 cursor-pointer"
      >
        重新抽取一張祝福
      </button>
    </section>
  </main>

  <!-- ==================== 頁尾品牌導流連結 Footer ==================== -->
  <footer class="w-full max-w-md mx-auto px-5 pt-4 pb-8 text-center">
    <div class="w-full h-[1px] bg-brandPink/40 mb-5"></div>
    <nav aria-label="燭堡手作香氛官方連結" class="grid grid-cols-3 gap-2.5">
      <a
        id="link-official"
        href="#"
        target="_blank"
        rel="noopener noreferrer"
        class="py-2.5 px-2 rounded-full bg-brandWhite border border-brandPink/60 text-xs tracking-[0.1em] text-brandBlack/85 hover:bg-brandPink/20 transition-colors"
      >
        官方網站
      </a>
      <a
        id="link-ig"
        href="#"
        target="_blank"
        rel="noopener noreferrer"
        class="py-2.5 px-2 rounded-full bg-brandWhite border border-brandPink/60 text-xs tracking-[0.1em] text-brandBlack/85 hover:bg-brandPink/20 transition-colors"
      >
        Instagram
      </a>
      <a
        id="link-line"
        href="#"
        target="_blank"
        rel="noopener noreferrer"
        class="py-2.5 px-2 rounded-full bg-brandWhite border border-brandPink/60 text-xs tracking-[0.1em] text-brandBlack/85 hover:bg-brandPink/20 transition-colors"
      >
        官方 LINE@
      </a>
    </nav>
    <p class="text-[10px] tracking-[0.15em] text-brandBlack/40 mt-4">
      © CANDLE CASTLE 燭堡手作香氛
    </p>
  </footer>

  <script>
    /* =========================================================================
       【CANDLE CASTLE 燭堡手作香氛｜專案設定常數】
       圖片路徑與品牌社群連結設定（直接對應 GitHub Pages 專案結構）
       ========================================================================= */
    const IMAGE_BASE_PATH = 'images/';
    const IMAGE_EXT = '.jpg';
    const OFFICIAL_SITE_URL = 'https://carspctsai-crypto.github.io/candle-castle/';
    const IG_URL = 'https://www.instagram.com/cc.candle.tw/';
    const LINE_URL = 'https://line.me/R/ti/p/@sbu7379w';

    /* =========================================================================
       22 張大阿爾克那｜情人節限定祝福與專屬用香儀式資料
       ========================================================================= */
    const TAROT_CARDS = [
      {
        id: '00',
        num: 0,
        roman: '0',
        zh: '愚者',
        en: 'The Fool',
        blessing: '願你們永遠保有初見時的心動與好奇，把平凡的日子過成一場浪漫冒險。',
        ritual: '隨手挑 2 顆喜歡的寶石放進融蠟燈，今晚一起聊聊一個還沒實現的小旅行計畫。',
      },
      {
        id: '01',
        num: 1,
        roman: 'I',
        zh: '魔術師',
        en: 'The Magician',
        blessing: '你們的相遇本身就是一場魔法，把最單純的心意，變成彼此最珍貴的日常。',
        ritual: '親手將所有寶石倒入玻璃杯、放上粉紅玫瑰，把這份親手完成的風景擺在書桌最顯眼的位置。',
      },
      {
        id: '02',
        num: 2,
        roman: 'II',
        zh: '女祭司',
        en: 'The High Priestess',
        blessing: '有些溫柔不需要太多言語，一個眼神、一陣香氣，就能懂彼此心裡最柔軟的角落。',
        ritual: '睡前將玻璃杯放在床頭常溫擴香，在靜謐的香氣裡，好好擁抱彼此或給自己一段獨處時光。',
      },
      {
        id: '03',
        num: 3,
        roman: 'III',
        zh: '皇后',
        en: 'The Empress',
        blessing: '願你的生活被豐盛的愛與美好包圍，像盛開的玫瑰一樣，從容而迷人。',
        ritual: '將粉紅玫瑰取出放在耐熱盤上點燃，倒一杯喜歡的飲品，享受被花香與燭光包圍的儀式感。',
      },
      {
        id: '04',
        num: 4,
        roman: 'IV',
        zh: '皇帝',
        en: 'The Emperor',
        blessing: '最長情的浪漫，是給彼此穩穩的安全感，做對方最安心的靠山。',
        ritual: '挑選 3 顆寶石放上融蠟燈，讓溫潤穩定的香氣充滿客廳，一起看部老電影。',
      },
      {
        id: '05',
        num: 5,
        roman: 'V',
        zh: '教皇',
        en: 'The Hierophant',
        blessing: '感謝這段關係裡的默契與包容，願你們在彼此的陪伴下，成為更溫柔的大人。',
        ritual: '將玻璃杯擺在玄關或餐桌，讓每天回家推開門的第一秒，都能聞到屬於你們的熟悉香氣。',
      },
      {
        id: '06',
        num: 6,
        roman: 'VI',
        zh: '戀人',
        en: 'The Lovers',
        blessing: '茫茫人海中選擇了彼此，願這份雙向奔赴的默契，在未來的每個季節持續升溫。',
        ritual: '今晚取出粉紅玫瑰置於耐熱盤點燃，在搖曳的燭光下，說出一句平常害羞說出口的感謝。',
      },
      {
        id: '07',
        num: 7,
        roman: 'VII',
        zh: '戰車',
        en: 'The Chariot',
        blessing: '帶著勇氣與熱愛並肩前行吧！只要方向一致，前方的風景都會因你們而閃亮。',
        ritual: '早上出門前輕聞一下杯中的寶石擴香，為今天即將展開的忙碌行程注入滿滿元氣。',
      },
      {
        id: '08',
        num: 8,
        roman: 'VIII',
        zh: '力量',
        en: 'Strength',
        blessing: '真正的溫柔本身就充滿力量，願你們總能用耐心與善意，接住彼此所有的情緒。',
        ritual: '開啟融蠟燈融化 2 顆透粉寶石，在柔和的微光與香氣中，替對方（或自己）按按肩膀放鬆。',
      },
      {
        id: '09',
        num: 9,
        roman: 'IX',
        zh: '隱者',
        en: 'The Hermit',
        blessing: '在喧囂的世界裡，願這份香氣成為你的避風港，讓心靈安靜下來，聽見最真實的愛。',
        ritual: '關掉大燈，單獨將粉紅玫瑰放上耐熱盤點燃，靜靜看著燭火 5 分鐘，清空腦中的煩惱。',
      },
      {
        id: '10',
        num: 10,
        roman: 'X',
        zh: '命運之輪',
        en: 'Wheel of Fortune',
        blessing: '所有的遇見都是最好的安排，好運與甜蜜正在向你們靠近，準備迎接新驚喜吧！',
        ritual: '閉上眼睛從杯中隨機抽出 1 顆寶石放進融蠟燈，讓今天的香氣為你開啟好運氣。',
      },
      {
        id: '11',
        num: 11,
        roman: 'XI',
        zh: '正義',
        en: 'Justice',
        blessing: '願你們的愛永遠保持最舒服的平衡，付出都被珍惜，真心都被溫柔回應。',
        ritual: '將透粉、透香檳、透奶白三色寶石各取 1 顆放上融蠟燈，享受恰到好處的香氣層次。',
      },
      {
        id: '12',
        num: 12,
        roman: 'XII',
        zh: '倒吊人',
        en: 'The Hanged Man',
        blessing: '偶爾放慢腳步、換個角度看世界，會發現原來幸福一直悄悄藏在日常細節裡。',
        ritual: '先不急著點燃，把整杯寶石與玫瑰擺在窗邊，欣賞陽光穿過半透明寶石的折射光影。',
      },
      {
        id: '13',
        num: 13,
        roman: 'XIII',
        zh: '死神',
        en: 'Death',
        blessing: '告別過去的疲憊與小遺憾，今天起，你們的感情將迎來更輕盈、嶄新的篇章。',
        ritual: '整理一下房間角落，擺上這杯全新的寶石玫瑰擴香，用清爽的香氣迎接新的開始。',
      },
      {
        id: '14',
        num: 14,
        roman: 'XIV',
        zh: '節制',
        en: 'Temperance',
        blessing: '就像兩種香氣完美融合，願你們在彼此的節奏裡，調配出最耐人尋味的甜蜜。',
        ritual: '今晚用融蠟燈慢慢加熱寶石，泡個熱水澡或敷片面膜，讓身心徹底慢下來。',
      },
      {
        id: '15',
        num: 15,
        roman: 'XV',
        zh: '惡魔',
        en: 'The Devil',
        blessing: '無法抗拒的吸引力正在發酵！今晚就盡情沉醉在微醺的氛圍與彼此的魅力裡吧。',
        ritual: '將粉紅玫瑰取出放上耐熱盤點燃，搭配微醺音樂，把今晚留給最親密的兩人世界。',
      },
      {
        id: '16',
        num: 16,
        roman: 'XVI',
        zh: '高塔',
        en: 'The Tower',
        blessing: '打破平淡日常的小火花即將降臨！卸下防備，準備迎接一場意想不到的心動時刻。',
        ritual: '把寶石換到平常不會放香氛的空間（如浴室洗手台旁或衣櫃附近），製造不經意的香氣驚喜。',
      },
      {
        id: '17',
        num: 17,
        roman: 'XVII',
        zh: '星星',
        en: 'The Star',
        blessing: '你就是對方眼裡最溫柔的星光，願你們對未來的所有期待，都在香氣中慢慢成真。',
        ritual: '睡前將 2 顆帶金箔的香檳寶石放上融蠟燈，許下一個關於今年的小願望。',
      },
      {
        id: '18',
        num: 18,
        roman: 'XVIII',
        zh: '月亮',
        en: 'The Moon',
        blessing: '那些細膩敏感的心思都值得被溫柔對待，在微光與香氣裡，安心做最真實的自己。',
        ritual: '夜晚時將玻璃杯放在床邊常溫擴香，讓淡淡的香氣陪伴你安穩入眠。',
      },
      {
        id: '19',
        num: 19,
        roman: 'XIX',
        zh: '太陽',
        en: 'The Sun',
        blessing: '願你們的愛像冬日暖陽一樣明亮坦率，把所有的快樂與笑容都大方分享給彼此。',
        ritual: '白天將玫瑰蠟燭取出放在耐熱盤上，搭配早晨咖啡與陽光，享受暖洋洋的午後時光。',
      },
      {
        id: '20',
        num: 20,
        roman: 'XX',
        zh: '審判',
        en: 'Judgement',
        blessing: '聽見內心的聲音了嗎？這是一份來自宇宙的肯定，你們正走在最對的幸福路上。',
        ritual: '輕輕拿起粉紅玫瑰聞一聞，回想一個你們之間最難忘的快樂回憶，把這份感動記在心裡。',
      },
      {
        id: '21',
        num: 21,
        roman: 'XXI',
        zh: '世界',
        en: 'The World',
        blessing: '圓滿與幸福此刻就在你手中，願這份美好的心意，陪你們走向下一個更棒的里程碑。',
        ritual: '將最喜歡的寶石放進融蠟燈，再把粉紅玫瑰置於耐熱盤點燃，為今天畫下最完美的句點。',
      },
    ];

    /* =========================================================================
       DOM 元素與狀態控制
       ========================================================================= */
    const drawSection = document.getElementById('draw-section');
    const resultSection = document.getElementById('result-section');
    const tarotCardBack = document.getElementById('tarot-card-back');
    const drawBtn = document.getElementById('draw-btn');
    const redrawBtn = document.getElementById('redraw-btn');

    const cardImage = document.getElementById('card-image');
    const cardFallback = document.getElementById('card-fallback');
    const fallbackRoman = document.getElementById('fallback-roman');
    const fallbackZh = document.getElementById('fallback-zh');
    const fallbackEn = document.getElementById('fallback-en');

    const cardTitle = document.getElementById('card-title');
    const cardBlessing = document.getElementById('card-blessing');
    const cardRitual = document.getElementById('card-ritual');

    const linkOfficial = document.getElementById('link-official');
    const linkIg = document.getElementById('link-ig');
    const linkLine = document.getElementById('link-line');

    let isAnimating = false;
    let lastCardIndex = -1;

    /**
     * 初始化頁尾品牌連結
     */
    function initBrandLinks() {
      linkOfficial.href = OFFICIAL_SITE_URL;
      linkIg.href = IG_URL;
      linkLine.href = LINE_URL;
    }

    /**
     * 隨機抽取一張塔羅牌（避免連續兩次抽到同一張）
     */
    function getRandomCard() {
      let nextIndex = Math.floor(Math.random() * TAROT_CARDS.length);
      if (TAROT_CARDS.length > 1 && nextIndex === lastCardIndex) {
        nextIndex = (nextIndex + 1) % TAROT_CARDS.length;
      }
      lastCardIndex = nextIndex;
      return TAROT_CARDS[nextIndex];
    }

    /**
     * 將抽中的牌渲染至結果相框卡片，並處理圖片載入失敗的替代顯示
     */
    function renderCardResult(card) {
      // 更新標題與文案
      cardTitle.textContent = `${card.num}. ${card.zh} · ${card.en}`;
      cardBlessing.textContent = card.blessing;
      cardRitual.textContent = card.ritual;

      // 更新替代牌面文字
      fallbackRoman.textContent = card.roman;
      fallbackZh.textContent = card.zh;
      fallbackEn.textContent = card.en;

      // 重置圖片顯示狀態並嘗試載入 GitHub 圖片
      cardImage.classList.remove('hidden');
      cardFallback.classList.add('hidden');

      cardImage.onerror = function () {
        cardImage.classList.add('hidden');
        cardFallback.classList.remove('hidden');
      };

      cardImage.alt = `${card.num}. ${card.zh} ${card.en}`;
      cardImage.src = `${IMAGE_BASE_PATH}${card.id}${IMAGE_EXT}`;
    }

    /**
     * 執行 3D 翻牌過場並顯示結果畫面
     */
    function handleDrawCard() {
      if (isAnimating) return;
      isAnimating = true;

      const selectedCard = getRandomCard();

      // 啟動牌背 3D 翻轉動畫
      tarotCardBack.classList.remove('animate-float');
      tarotCardBack.classList.add('card-flipping');
      drawBtn.disabled = true;

      setTimeout(() => {
        renderCardResult(selectedCard);

        // 切換至結果畫面
        drawSection.classList.add('hidden');
        resultSection.classList.remove('hidden');
        resultSection.classList.add('flex', 'result-reveal');

        // 恢復牌背狀態供下次抽取使用
        tarotCardBack.classList.remove('card-flipping');
        tarotCardBack.classList.add('animate-float');
        drawBtn.disabled = false;
        isAnimating = false;

        window.scrollTo({ top: 0, behavior: 'smooth' });
      }, 650);
    }

    /**
     * 返回首頁重新抽取
     */
    function handleRedraw() {
      if (isAnimating) return;
      resultSection.classList.remove('flex', 'result-reveal');
      resultSection.classList.add('hidden');
      drawSection.classList.remove('hidden');
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // 綁定互動事件
    tarotCardBack.addEventListener('click', handleDrawCard);
    drawBtn.addEventListener('click', handleDrawCard);
    redrawBtn.addEventListener('click', handleRedraw);

    // 啟動初始化
    initBrandLinks();
  </script>
</body>
</html>
