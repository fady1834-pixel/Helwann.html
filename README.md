# Helwann.html```html
<!DOCTYPE html>
<html lang="ar" dir="rtl" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>مشروع تخرج جامعة حلوان - كلية علوم | منصة العلوم التفاعلية للصف الخامس الابتدائي</title>

    <!-- Google Fonts: Cairo & Tajawal for clear, cheerful modern Arabic typography -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Tailwind Custom Theme Configuration -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        cairo: ['Cairo', 'sans-serif'],
                        tajawal: ['Tajawal', 'sans-serif'],
                    },
                    colors: {
                        skybrand: '#0EA5E9',
                        sunny: '#FACC15',
                        emeraldbrand: '#10B981',
                        coral: '#F97316',
                        playful: '#8B5CF6',
                        softbg: '#F0F9FF',
                    }
                }
            }
        }
    </script>

    <!-- Custom Animations & Interactive Styles -->
    <style>
        body {
            font-family: 'Cairo', 'Tajawal', sans-serif;
            background-color: #F0F9FF;
            color: #0F172A;
            overflow-x: hidden;
        }

        /* Cheerful floating animations for hero & decorative elements */
        @keyframes floatSlow {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }
        @keyframes floatReverse {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(8px) rotate(3deg); }
        }
        @keyframes spinSlow {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
        @keyframes pulseGlow {
            0%, 100% { filter: drop-shadow(0 0 6px rgba(250, 204, 21, 0.55)); }
            50% { filter: drop-shadow(0 0 18px rgba(250, 204, 21, 0.95)); }
        }
        @keyframes bubbleRise {
            0% { transform: translateY(0) scale(0.8); opacity: 0; }
            25% { opacity: 1; }
            100% { transform: translateY(-65px) scale(1.15); opacity: 0; }
        }
        @keyframes waterRise {
            0% { transform: translateY(35px); opacity: 0; }
            30% { opacity: 1; }
            100% { transform: translateY(-40px); opacity: 0; }
        }
        @keyframes popIn {
            0% { transform: scale(0.92); opacity: 0; }
            100% { transform: scale(1); opacity: 1; }
        }

        .animate-float { animation: floatSlow 4s ease-in-out infinite; }
        .animate-float-rev { animation: floatReverse 5s ease-in-out infinite; }
        .animate-spin-slow { animation: spinSlow 18s linear infinite; }
        .animate-sun-glow { animation: pulseGlow 2.8s ease-in-out infinite; }
        .animate-pop { animation: popIn 0.28s cubic-bezier(0.16, 1, 0.3, 1) forwards; }

        .o2-bubble-1 { animation: bubbleRise 2.4s ease-out infinite; }
        .o2-bubble-2 { animation: bubbleRise 2.8s ease-out 0.8s infinite; }
        .o2-bubble-3 { animation: bubbleRise 2.2s ease-out 1.4s infinite; }

        .water-drop-1 { animation: waterRise 1.8s linear infinite; }
        .water-drop-2 { animation: waterRise 1.8s linear 0.6s infinite; }
        .water-drop-3 { animation: waterRise 1.8s linear 1.2s infinite; }

        /* Tactile 3D-like cheerful buttons */
        .btn-cheerful {
            transition: transform 0.16s ease, box-shadow 0.16s ease, background-color 0.2s ease;
        }
        .btn-cheerful:active {
            transform: translateY(2px) scale(0.98);
        }

        /* Custom Range Slider for Temperature Simulator */
        input[type="range"].temp-slider {
            -webkit-appearance: none;
            appearance: none;
            height: 14px;
            border-radius: 999px;
            background: linear-gradient(to left, #38BDF8 0%, #34D399 45%, #FACC15 70%, #F97316 88%, #EF4444 100%);
            outline: none;
            box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.15);
        }
        input[type="range"].temp-slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 28px;
            height: 28px;
            border-radius: 50%;
            background: #FFFFFF;
            border: 4px solid #0EA5E9;
            cursor: pointer;
            box-shadow: 0 4px 10px rgba(14, 165, 233, 0.4);
            transition: transform 0.15s ease;
        }
        input[type="range"].temp-slider::-webkit-slider-thumb:hover {
            transform: scale(1.15);
        }

        /* Subtle polka science background pattern */
        .science-dots {
            background-image: radial-gradient(#BAE6FD 1.5px, transparent 1.5px);
            background-size: 26px 26px;
        }

        /* Custom scrollbar for lesson reader */
        .custom-scroll::-webkit-scrollbar {
            width: 8px;
        }
        .custom-scroll::-webkit-scrollbar-track {
            background: #F1F5F9;
            border-radius: 10px;
        }
        .custom-scroll::-webkit-scrollbar-thumb {
            background: #7DD3FC;
            border-radius: 10px;
        }
        .custom-scroll::-webkit-scrollbar-thumb:hover {
            background: #0EA5E9;
        }
    </style>
</head>
<body class="antialiased selection:bg-sky-200 selection:text-sky-900">

    <!-- ==================== CONFETTI CELEBRATION OVERLAY CANVAS ==================== -->
    <canvas id="confetti-canvas" class="fixed inset-0 pointer-events-none z-[100] w-full h-full"></canvas>

    <!-- ==================== TOAST NOTIFICATION CONTAINER ==================== -->
    <div id="toast-container" class="fixed bottom-5 left-5 z-[90] flex flex-col gap-2 max-w-xs sm:max-w-sm pointer-events-none"></div>

    <!-- ==================== STICKY NAVIGATION BAR ==================== -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md border-b-2 border-sky-100 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20 gap-3">
                <!-- Brand Logo & Graduation Project Title -->
                <a href="#home" class="flex items-center gap-3 group shrink-0">
                    <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-sky-500 via-cyan-500 to-emerald-400 p-2 shadow-md shadow-sky-200 group-hover:scale-105 transition-transform flex items-center justify-center">
                        <!-- Custom Science Flask & Atom SVG Logo -->
                        <svg viewBox="0 0 64 64" class="w-full h-full" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <ellipse cx="32" cy="32" rx="26" ry="10" stroke="#FEF08A" stroke-width="2.8" transform="rotate(30 32 32)" opacity="0.9"/>
                            <ellipse cx="32" cy="32" rx="26" ry="10" stroke="#FFFFFF" stroke-width="2.8" transform="rotate(-30 32 32)" opacity="0.9"/>
                            <path d="M26 14H38V23L47 43C48.2 45.6 46.3 48.5 43.4 48.5H20.6C17.7 48.5 15.8 45.6 17 43L26 23V14Z" fill="#FFFFFF" stroke="#0369A1" stroke-width="2.5" stroke-linejoin="round"/>
                            <path d="M21 38H43L45.5 43.5C46.1 44.8 45.1 46 43.7 46H20.3C18.9 46 17.9 44.8 18.5 43.5L21 38Z" fill="#10B981"/>
                            <circle cx="30" cy="41.5" r="2" fill="#FEF08A"/>
                            <circle cx="36" cy="43" r="1.5" fill="#FFFFFF"/>
                            <line x1="23" y1="14" x2="41" y2="14" stroke="#0369A1" stroke-width="3" stroke-linecap="round"/>
                        </svg>
                    </div>
                    <div class="leading-tight">
                        <h1 class="text-sm sm:text-base md:text-lg font-black text-sky-900 tracking-tight">
                            مشروع تخرج جامعة حلوان - كلية علوم
                        </h1>
                        <p class="text-[11px] sm:text-xs font-bold text-emerald-600">
                            منصة العلوم التفاعلية - الصف الخامس الابتدائي
                        </p>
                    </div>
                </a>

                <!-- Desktop Navigation Links -->
                <nav class="hidden lg:flex items-center gap-1 bg-sky-50/80 p-1.5 rounded-2xl border border-sky-100">
                    <a href="#home" class="nav-link px-3.5 py-2 rounded-xl text-sm font-bold text-sky-900 hover:bg-white hover:text-sky-600 transition">الرئيسية</a>
                    <a href="#lessons" class="nav-link px-3.5 py-2 rounded-xl text-sm font-bold text-slate-700 hover:bg-white hover:text-sky-600 transition">الدروس</a>
                    <a href="#lab" class="nav-link px-3.5 py-2 rounded-xl text-sm font-bold text-slate-700 hover:bg-white hover:text-emerald-600 transition">المختبر التفاعلي</a>
                    <a href="#quizzes" class="nav-link px-3.5 py-2 rounded-xl text-sm font-bold text-slate-700 hover:bg-white hover:text-orange-500 transition">التحديات والاختبارات</a>
                    <a href="#achievements" class="nav-link px-3.5 py-2 rounded-xl text-sm font-bold text-slate-700 hover:bg-white hover:text-purple-600 transition">إنجازاتي</a>
                </nav>

                <!-- Student Progress Pill, Sound Toggle & Mobile Menu Button -->
                <div class="flex items-center gap-2">
                    <!-- Student Dashboard Pill -->
                    <a href="#achievements" title="عرض إنجازاتك" class="flex items-center gap-2.5 bg-gradient-to-l from-amber-50 to-sky-50 border-2 border-amber-200 px-3 py-1.5 rounded-2xl shadow-sm hover:shadow transition">
                        <div class="flex items-center gap-1 font-extrabold text-amber-600 text-sm sm:text-base">
                            <span class="text-lg leading-none">⭐</span>
                            <span id="header-stars">0</span>
                        </div>
                        <div class="h-4 w-[1.5px] bg-amber-200 hidden sm:block"></div>
                        <div class="hidden sm:flex items-center gap-1.5">
                            <div class="w-16 h-2.5 bg-sky-100 rounded-full overflow-hidden">
                                <div id="header-progress-bar" class="h-full bg-gradient-to-l from-emerald-400 to-sky-500 rounded-full transition-all duration-500" style="width: 0%"></div>
                            </div>
                            <span id="header-progress-text" class="text-xs font-extrabold text-sky-800">0%</span>
                        </div>
                    </a>

                    <!-- Sound Effect Toggle Button -->
                    <button id="sound-toggle-btn" onclick="toggleSound()" aria-label="تشغيل أو كتم الصوت" title="تشغيل / كتم المؤثرات الصوتية"
                        class="btn-cheerful w-10 h-10 rounded-xl bg-sky-100 text-sky-700 hover:bg-sky-200 flex items-center justify-center text-lg shadow-sm border border-sky-200">
                        🔊
                    </button>

                    <!-- Mobile Menu Toggle -->
                    <button id="mobile-menu-btn" onclick="toggleMobileMenu()" aria-label="القائمة"
                        class="lg:hidden btn-cheerful w-10 h-10 rounded-xl bg-purple-100 text-purple-700 hover:bg-purple-200 flex items-center justify-center border border-purple-200">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
                        </svg>
                    </button>
                </div>
            </div>

            <!-- Mobile Dropdown Navigation -->
            <div id="mobile-menu" class="hidden lg:hidden pb-4 pt-2 border-t border-sky-100 animate-pop">
                <div class="grid grid-cols-2 sm:grid-cols-3 gap-2">
                    <a href="#home" onclick="closeMobileMenu()" class="px-4 py-3 rounded-xl bg-sky-50 text-sky-900 font-bold text-sm text-center hover:bg-sky-100">🏠 الرئيسية</a>
                    <a href="#lessons" onclick="closeMobileMenu()" class="px-4 py-3 rounded-xl bg-emerald-50 text-emerald-900 font-bold text-sm text-center hover:bg-emerald-100">📚 الدروس</a>
                    <a href="#lab" onclick="closeMobileMenu()" class="px-4 py-3 rounded-xl bg-amber-50 text-amber-900 font-bold text-sm text-center hover:bg-amber-100">🧪 المختبر التفاعلي</a>
                    <a href="#quizzes" onclick="closeMobileMenu()" class="px-4 py-3 rounded-xl bg-orange-50 text-orange-900 font-bold text-sm text-center hover:bg-orange-100">🎯 التحديات</a>
                    <a href="#achievements" onclick="closeMobileMenu()" class="px-4 py-3 rounded-xl bg-purple-50 text-purple-900 font-bold text-sm text-center hover:bg-purple-100 col-span-2 sm:col-span-1">🏆 إنجازاتي</a>
                </div>
            </div>
        </div>
    </header>

    <main>
        <!-- ==================== 1. HERO SECTION (الرئيسية) ==================== -->
        <section id="home" class="relative overflow-hidden science-dots pt-8 pb-16 sm:pt-12 sm:pb-20">
            <!-- Soft glowing background blobs -->
            <div class="absolute -top-20 -right-20 w-72 h-72 bg-sky-300/25 rounded-full blur-3xl pointer-events-none"></div>
            <div class="absolute top-32 -left-24 w-80 h-80 bg-yellow-300/25 rounded-full blur-3xl pointer-events-none"></div>
            <div class="absolute bottom-0 right-1/3 w-72 h-72 bg-emerald-300/20 rounded-full blur-3xl pointer-events-none"></div>

            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
                    <!-- Text Column -->
                    <div class="lg:col-span-7 text-center lg:text-right">
                        <div class="inline-flex items-center gap-2 bg-white border-2 border-sky-200 px-4 py-1.5 rounded-full shadow-sm mb-5">
                            <span class="w-2.5 h-2.5 rounded-full bg-emerald-500 animate-ping"></span>
                            <span class="text-xs sm:text-sm font-extrabold text-sky-800">مشروع تخرج جامعة حلوان • كلية العلوم 🎓</span>
                        </div>

                        <h2 class="text-3xl sm:text-5xl font-black text-slate-900 leading-tight mb-5">
                            مرحباً بك يا
                            <span class="text-transparent bg-clip-text bg-gradient-to-l from-sky-600 via-purple-600 to-emerald-500">
                                عالم المستقبل!
                            </span>
                            🚀
                        </h2>

                        <p class="text-base sm:text-lg text-slate-600 font-medium leading-relaxed max-w-2xl mx-auto lg:mx-0 mb-8">
                            منصة تعليمية تفاعلية حديثة لتبسيط <strong class="text-sky-700">منهج علوم الصف الخامس الابتدائي</strong> بأسلوب بصري ممتع، تجارب حية داخل المختبر الافتراضي، وألعاب ذكية تجعل تعلم العلوم مغامرة شيقة وممتعة.
                        </p>

                        <!-- CTA Buttons -->
                        <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 mb-10">
                            <a href="#lessons" onclick="playSound('click')"
                               class="btn-cheerful px-7 py-4 rounded-2xl bg-gradient-to-l from-sky-500 to-blue-600 text-white font-extrabold text-base sm:text-lg shadow-lg shadow-sky-200 hover:shadow-xl hover:from-sky-600 hover:to-blue-700 flex items-center gap-2">
                                <span>استكشف الدروس</span>
                                <span class="text-xl">📚</span>
                            </a>
                            <a href="#lab" onclick="playSound('click')"
                               class="btn-cheerful px-7 py-4 rounded-2xl bg-gradient-to-l from-emerald-500 to-teal-500 text-white font-extrabold text-base sm:text-lg shadow-lg shadow-emerald-200 hover:shadow-xl hover:from-emerald-600 hover:to-teal-600 flex items-center gap-2">
                                <span>ادخل المختبر التفاعلي</span>
                                <span class="text-xl">🧪</span>
                            </a>
                        </div>

                        <!-- Quick Stats Cards -->
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3.5 max-w-2xl mx-auto lg:mx-0">
                            <div class="bg-white/95 rounded-2xl p-4 border-2 border-sky-100 shadow-sm flex items-center gap-3.5">
                                <div class="w-12 h-12 rounded-xl bg-sky-100 text-2xl flex items-center justify-center shrink-0">📖</div>
                                <div class="text-right">
                                    <div class="font-black text-sky-900 text-lg">6 دروس شاملة</div>
                                    <div class="text-xs font-bold text-slate-500">ملخصات + رسوم + فحص سريع</div>
                                </div>
                            </div>
                            <div class="bg-white/95 rounded-2xl p-4 border-2 border-emerald-100 shadow-sm flex items-center gap-3.5">
                                <div class="w-12 h-12 rounded-xl bg-emerald-100 text-2xl flex items-center justify-center shrink-0">🔬</div>
                                <div class="text-right">
                                    <div class="font-black text-emerald-900 text-lg">3 تجارب تفاعلية</div>
                                    <div class="text-xs font-bold text-slate-500">محاكاة حية بيدك</div>
                                </div>
                            </div>
                            <div class="bg-white/95 rounded-2xl p-4 border-2 border-amber-100 shadow-sm flex items-center gap-3.5">
                                <div class="w-12 h-12 rounded-xl bg-amber-100 text-2xl flex items-center justify-center shrink-0">🏆</div>
                                <div class="text-right">
                                    <div class="font-black text-amber-800 text-lg">ألعاب واختبارات</div>
                                    <div class="text-xs font-bold text-slate-500">نجوم وأوسمة وشهادات</div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Animated Hero Science Illustration SVG -->
                    <div class="lg:col-span-5 flex justify-center">
                        <div class="relative w-full max-w-md">
                            <div class="bg-gradient-to-br from-sky-100 via-white to-purple-100 rounded-[2.5rem] p-6 border-4 border-white shadow-xl">
                                <svg viewBox="0 0 420 360" class="w-full h-auto" fill="none" xmlns="http://www.w3.org/2000/svg">
                                    <!-- Background Sky Halo -->
                                    <circle cx="210" cy="180" r="145" fill="url(#heroGlow)" opacity="0.7"/>
                                    <defs>
                                        <radialGradient id="heroGlow" cx="0.5" cy="0.5" r="0.5">
                                            <stop offset="0%" stop-color="#BAE6FD"/>
                                            <stop offset="100%" stop-color="#F0F9FF" stop-opacity="0"/>
                                        </radialGradient>
                                    </defs>

                                    <!-- Orbiting Planet Top Left -->
                                    <g class="animate-float-rev">
                                        <circle cx="78" cy="74" r="24" fill="#8B5CF6"/>
                                        <ellipse cx="78" cy="74" rx="40" ry="11" stroke="#FACC15" stroke-width="4" transform="rotate(-18 78 74)"/>
                                        <circle cx="70" cy="66" r="5" fill="#A78BFA"/>
                                        <circle cx="88" cy="80" r="3" fill="#C4B5FD"/>
                                    </g>

                                    <!-- Glowing Sun Top Right -->
                                    <g class="animate-sun-glow">
                                        <circle cx="342" cy="72" r="26" fill="#FACC15"/>
                                        <circle cx="342" cy="72" r="18" fill="#FEF08A"/>
                                        <g stroke="#F59E0B" stroke-width="3.5" stroke-linecap="round">
                                            <line x1="342" y1="34" x2="342" y2="41"/>
                                            <line x1="342" y1="103" x2="342" y2="110"/>
                                            <line x1="304" y1="72" x2="311" y2="72"/>
                                            <line x1="373" y1="72" x2="380" y2="72"/>
                                            <line x1="316" y1="46" x2="321" y2="51"/>
                                            <line x1="363" y1="93" x2="368" y2="98"/>
                                            <line x1="368" y1="46" x2="363" y2="51"/>
                                            <line x1="321" y1="93" x2="316" y2="98"/>
                                        </g>
                                    </g>

                                    <!-- Center Rotating Atom -->
                                    <g transform="translate(210, 145)">
                                        <g class="animate-spin-slow">
                                            <ellipse cx="0" cy="0" rx="68" ry="24" stroke="#0EA5E9" stroke-width="3.5"/>
                                            <ellipse cx="0" cy="0" rx="68" ry="24" stroke="#10B981" stroke-width="3.5" transform="rotate(60)"/>
                                            <ellipse cx="0" cy="0" rx="68" ry="24" stroke="#F97316" stroke-width="3.5" transform="rotate(120)"/>
                                            <circle cx="68" cy="0" r="6" fill="#0EA5E9"/>
                                            <circle cx="-34" cy="59" r="6" fill="#10B981"/>
                                            <circle cx="-34" cy="-59" r="6" fill="#F97316"/>
                                        </g>
                                        <circle cx="0" cy="0" r="16" fill="#0284C7"/>
                                        <circle cx="-5" cy="-4" r="5" fill="#7DD3FC"/>
                                        <circle cx="6" cy="5" r="4" fill="#FACC15"/>
                                    </g>

                                    <!-- Bottom Lab Table -->
                                    <rect x="35" y="305" width="350" height="18" rx="9" fill="#CBD5E1"/>
                                    <rect x="55" y="305" width="310" height="8" rx="4" fill="#E2E8F0"/>

                                    <!-- Cute Lab Microscope (Right Side) -->
                                    <g transform="translate(260, 185)" class="animate-float">
                                        <rect x="20" y="106" width="68" height="14" rx="7" fill="#1E293B"/>
                                        <path d="M56 106 C85 106, 92 65, 68 42" stroke="#0EA5E9" stroke-width="11" stroke-linecap="round"/>
                                        <rect x="35" y="20" width="22" height="58" rx="8" fill="#38BDF8" transform="rotate(24 46 49)"/>
                                        <rect x="48" y="8" width="16" height="14" rx="4" fill="#0F172A" transform="rotate(24 56 15)"/>
                                        <rect x="18" y="80" width="42" height="7" rx="3.5" fill="#F97316"/>
                                        <circle cx="70" cy="58" r="8" fill="#FACC15" stroke="#FFFFFF" stroke-width="3"/>
                                    </g>

                                    <!-- Blooming Plant in Pot (Left Side) -->
                                    <g transform="translate(55, 200)" class="animate-float">
                                        <!-- Pot -->
                                        <path d="M18 72H76L68 106H26L18 72Z" fill="#F97316"/>
                                        <rect x="13" y="64" width="68" height="11" rx="5.5" fill="#FB923C"/>
                                        <!-- Stem & Leaves -->
                                        <path d="M47 64V18" stroke="#10B981" stroke-width="6" stroke-linecap="round"/>
                                        <path d="M47 45 C25 42, 16 25, 28 18 C40 16, 46 32, 47 45Z" fill="#34D399"/>
                                        <path d="M47 38 C69 35, 78 18, 66 11 C54 9, 48 25, 47 38Z" fill="#10B981"/>
                                        <!-- Flower -->
                                        <circle cx="47" cy="14" r="9" fill="#FACC15"/>
                                        <circle cx="38" cy="12" r="6" fill="#F472B6"/>
                                        <circle cx="56" cy="12" r="6" fill="#F472B6"/>
                                        <circle cx="47" cy="4" r="6" fill="#F472B6"/>
                                        <circle cx="47" cy="14" r="5" fill="#F59E0B"/>
                                    </g>

                                    <!-- Sparkling Science Stars -->
                                    <text x="165" y="55" font-size="22">✨</text>
                                    <text x="355" y="165" font-size="20">⚡</text>
                                    <text x="175" y="290" font-size="24">🧪</text>
                                </svg>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== 2. CURRICULUM LESSONS SECTION (الدروس) ==================== -->
        <section id="lessons" class="py-16 bg-white border-y-2 border-sky-100">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <!-- Section Header -->
                <div class="text-center max-w-3xl mx-auto mb-10">
                    <span class="inline-block px-4 py-1.5 rounded-full bg-sky-100 text-sky-800 font-extrabold text-sm mb-3">📚 المنهج الدراسي الكامل</span>
                    <h2 class="text-3xl sm:text-4xl font-black text-slate-900 mb-3">دروس الصف الخامس الابتدائي</h2>
                    <p class="text-slate-600 font-medium">اختر الدرس الذي تريد استكشافه، اقرأ الشرح المبسط والرسوم التوضيحية، وأجب عن الفحص السريع لتربح النجوم ⭐</p>
                </div>

                <!-- Unit Filter Buttons -->
                <div class="flex flex-wrap justify-center gap-2.5 mb-10">
                    <button onclick="filterLessons('all')" id="filter-all"
                        class="lesson-filter-btn btn-cheerful px-5 py-2.5 rounded-2xl font-extrabold text-sm bg-sky-600 text-white shadow-md shadow-sky-200">
                        الكل (6 دروس)
                    </button>
                    <button onclick="filterLessons(1)" id="filter-1"
                        class="lesson-filter-btn btn-cheerful px-5 py-2.5 rounded-2xl font-extrabold text-sm bg-emerald-50 text-emerald-800 border-2 border-emerald-200 hover:bg-emerald-100">
                        🌿 الوحدة الأولى: العلاقات الغذائية
                    </button>
                    <button onclick="filterLessons(2)" id="filter-2"
                        class="lesson-filter-btn btn-cheerful px-5 py-2.5 rounded-2xl font-extrabold text-sm bg-purple-50 text-purple-800 border-2 border-purple-200 hover:bg-purple-100">
                        ⚛️ الوحدة الثانية: حركة الجسيمات والمادة
                    </button>
                </div>

                <!-- Dynamic 6 Lesson Cards Grid -->
                <div id="lessons-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                    <!-- Populated via JavaScript -->
                </div>
            </div>
        </section>

        <!-- ==================== 3. INTERACTIVE SCIENCE LAB (المختبر التفاعلي) ==================== -->
        <section id="lab" class="py-16 bg-gradient-to-b from-sky-50 via-cyan-50/40 to-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <!-- Section Header -->
                <div class="text-center max-w-3xl mx-auto mb-10">
                    <span class="inline-block px-4 py-1.5 rounded-full bg-emerald-100 text-emerald-800 font-extrabold text-sm mb-3">🧪 جرب بنفسك وتفاعل</span>
                    <h2 class="text-3xl sm:text-4xl font-black text-slate-900 mb-3">المختبر العلمي التفاعلي</h2>
                    <p class="text-slate-600 font-medium">أجرِ التجارب العلمية بأمان ومتعة، ولاحظ كيف تتفاعل الجسيمات والنباتات والكائنات الحية أمام عينيك!</p>
                </div>

                <!-- Lab Experiment Tabs -->
                <div class="flex flex-wrap justify-center gap-3 mb-8">
                    <button onclick="switchLabTab('states')" id="lab-tab-states"
                        class="lab-tab-btn btn-cheerful px-5 py-3.5 rounded-2xl font-extrabold text-sm sm:text-base bg-sky-600 text-white shadow-lg shadow-sky-200 flex items-center gap-2">
                        <span>🧊</span>
                        <span>1. محاكي حالات المادة</span>
                        <span id="lab-done-states" class="hidden text-xs bg-white/25 px-2 py-0.5 rounded-full">✅</span>
                    </button>
                    <button onclick="switchLabTab('photosynthesis')" id="lab-tab-photosynthesis"
                        class="lab-tab-btn btn-cheerful px-5 py-3.5 rounded-2xl font-extrabold text-sm sm:text-base bg-white text-slate-700 border-2 border-slate-200 hover:border-emerald-300 flex items-center gap-2">
                        <span>🌱</span>
                        <span>2. مختبر البناء الضوئي</span>
                        <span id="lab-done-photosynthesis" class="hidden text-xs bg-emerald-100 text-emerald-700 px-2 py-0.5 rounded-full">✅</span>
                    </button>
                    <button onclick="switchLabTab('foodchain')" id="lab-tab-foodchain"
                        class="lab-tab-btn btn-cheerful px-5 py-3.5 rounded-2xl font-extrabold text-sm sm:text-base bg-white text-slate-700 border-2 border-slate-200 hover:border-orange-300 flex items-center gap-2">
                        <span>🦅</span>
                        <span>3. بناء السلسلة الغذائية</span>
                        <span id="lab-done-foodchain" class="hidden text-xs bg-orange-100 text-orange-700 px-2 py-0.5 rounded-full">✅</span>
                    </button>
                </div>

                <!-- ===== EXPERIMENT 1: STATES OF MATTER CANVAS SIMULATOR ===== -->
                <div id="lab-panel-states" class="lab-panel bg-white rounded-3xl p-5 sm:p-8 border-2 border-sky-200 shadow-xl">
                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-7 items-center">
                        <!-- Canvas Container -->
                        <div class="lg:col-span-7">
                            <div class="flex items-center justify-between mb-3 flex-wrap gap-2">
                                <h3 class="text-xl font-black text-sky-900">⚛️ حركة جسيمات الماء (36 جسيماً)</h3>
                                <span id="matter-state-badge" class="px-4 py-1.5 rounded-full text-sm font-black bg-sky-100 text-sky-800 border border-sky-200">
                                    💧 حالة سائلة (ماء)
                                </span>
                            </div>
                            <div id="matter-canvas-wrapper" class="relative w-full h-72 sm:h-80 rounded-3xl overflow-hidden border-4 border-sky-200 bg-gradient-to-b from-slate-900 to-sky-950 shadow-inner">
                                <canvas id="matter-canvas" class="block w-full h-full"></canvas>
                                <!-- Transition Pill Overlay -->
                                <div id="transition-badge" class="hidden absolute top-3 right-3 px-3.5 py-1.5 rounded-xl bg-amber-400 text-slate-900 font-black text-xs sm:text-sm shadow-lg animate-bounce">
                                    🔥 عملية انصهار!
                                </div>
                                <!-- Thermometer Visual Overlay -->
                                <div class="absolute top-3 left-3 bg-white/95 backdrop-blur px-3.5 py-1.5 rounded-xl shadow font-black text-base text-slate-900 border border-sky-200" dir="ltr">
                                    <span id="temp-display-badge">25°C</span>
                                </div>
                            </div>
                            <!-- Explored States Progress Tracker -->
                            <div class="mt-3 flex flex-wrap items-center justify-between gap-2 bg-sky-50 rounded-2xl px-4 py-2.5 border border-sky-100 text-xs sm:text-sm font-bold text-slate-700">
                                <span>🎯 استكشف الحالات الثلاث لتحصل على +25 نجمة:</span>
                                <div class="flex items-center gap-2">
                                    <span id="explored-solid" class="px-2.5 py-1 rounded-lg bg-slate-200 text-slate-500">🧊 صلبة</span>
                                    <span id="explored-liquid" class="px-2.5 py-1 rounded-lg bg-emerald-100 text-emerald-700">💧 سائلة ✅</span>
                                    <span id="explored-gas" class="px-2.5 py-1 rounded-lg bg-slate-200 text-slate-500">💨 غازية</span>
                                </div>
                            </div>
                        </div>

                        <!-- Controls & Scientific Explanation -->
                        <div class="lg:col-span-5 flex flex-col gap-5">
                            <div class="bg-gradient-to-br from-sky-50 to-indigo-50 rounded-2xl p-5 border border-sky-100">
                                <label for="temp-slider" class="flex items-center justify-between font-black text-slate-800 mb-3">
                                    <span>🌡️ تحكم في درجة الحرارة:</span>
                                    <span id="temp-label-value" class="text-sky-700 text-xl" dir="ltr">25 °C</span>
                                </label>
                                <input type="range" id="temp-slider" min="-20" max="120" value="25" class="temp-slider w-full mb-3">
                                <div class="flex justify-between text-xs font-extrabold text-slate-500" dir="ltr">
                                    <span>-20°C (ثلج)</span>
                                    <span>0°C</span>
                                    <span>100°C</span>
                                    <span>120°C (بخار)</span>
                                </div>

                                <!-- Quick Preset Buttons -->
                                <div class="grid grid-cols-3 gap-2.5 mt-5">
                                    <button onclick="setTemperature(-12)" class="btn-cheerful py-2.5 px-2 rounded-xl bg-cyan-100 hover:bg-cyan-200 text-cyan-900 font-extrabold text-xs sm:text-sm border border-cyan-300">
                                        🧊 ثلج صلب
                                    </button>
                                    <button onclick="setTemperature(25)" class="btn-cheerful py-2.5 px-2 rounded-xl bg-sky-100 hover:bg-sky-200 text-sky-900 font-extrabold text-xs sm:text-sm border border-sky-300">
                                        💧 ماء سائل
                                    </button>
                                    <button onclick="setTemperature(112)" class="btn-cheerful py-2.5 px-2 rounded-xl bg-orange-100 hover:bg-orange-200 text-orange-900 font-extrabold text-xs sm:text-sm border border-orange-300">
                                        💨 بخار غاز
                                    </button>
                                </div>
                            </div>

                            <!-- Dynamic Scientific Explanation Card -->
                            <div class="bg-amber-50/90 rounded-2xl p-5 border-2 border-amber-200">
                                <h4 class="font-black text-amber-900 mb-2 flex items-center gap-2">
                                    <span>🔬</span>
                                    <span>التفسير العلمي لحركة الجسيمات:</span>
                                </h4>
                                <p id="matter-explanation" class="text-sm sm:text-base text-slate-700 font-semibold leading-relaxed">
                                    في الحالة <span class="text-sky-700 font-black">السائلة</span>، تكون المسافات البينية بين الجسيمات متوسطة، وتتحرك الجسيمات بحرية أكبر وتنزلق فوق بعضها؛ لذلك يأخذ السائل شكل الإناء الذي يوضع فيه.
                                </p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- ===== EXPERIMENT 2: INTERACTIVE PHOTOSYNTHESIS LAB ===== -->
                <div id="lab-panel-photosynthesis" class="lab-panel hidden bg-white rounded-3xl p-5 sm:p-8 border-2 border-emerald-200 shadow-xl">
                    <div class="grid grid-cols-1 lg:grid-cols-12 gap-7 items-center">
                        <!-- Animated SVG Plant Scene -->
                        <div class="lg:col-span-7">
                            <div class="relative rounded-3xl overflow-hidden border-4 border-emerald-200 bg-gradient-to-b from-sky-200 via-sky-100 to-emerald-100 p-4">
                                <svg id="photo-svg" viewBox="0 0 520 330" class="w-full h-auto" fill="none" xmlns="http://www.w3.org/2000/svg">
                                    <!-- Sky & Ground -->
                                    <rect x="0" y="255" width="520" height="75" fill="#92400E" rx="12"/>
                                    <rect x="0" y="245" width="520" height="22" fill="#22C55E" rx="8"/>

                                    <!-- Sun & Sunbeams (Toggleable) -->
                                    <g id="svg-sun-group" class="transition-opacity duration-500">
                                        <circle cx="80" cy="65" r="34" fill="#FACC15" class="animate-sun-glow"/>
                                        <circle cx="80" cy="65" r="24" fill="#FEF08A"/>
                                        <!-- Golden Sunbeams towards leaves -->
                                        <line x1="115" y1="88" x2="215" y2="145" stroke="#FDE047" stroke-width="5" stroke-dasharray="9 6" stroke-linecap="round"/>
                                        <line x1="100" y1="104" x2="190" y2="175" stroke="#FDE047" stroke-width="4" stroke-dasharray="9 6" stroke-linecap="round"/>
                                        <line x1="122" y1="72" x2="245" y2="115" stroke="#FDE047" stroke-width="4" stroke-dasharray="9 6" stroke-linecap="round"/>
                                    </g>

                                    <!-- CO2 Entering Leaves (Toggleable) -->
                                    <g id="svg-co2-group" class="transition-opacity duration-500">
                                        <rect x="370" y="90" width="90" height="32" rx="16" fill="#E0E7FF" stroke="#6366F1" stroke-width="2"/>
                                        <text x="415" y="111" text-anchor="middle" fill="#3730A3" font-size="14" font-weight="800">CO₂ 💨</text>
                                        <path d="M365 110 C340 120, 325 135, 310 148" stroke="#6366F1" stroke-width="3.5" stroke-dasharray="6 5" marker-end="url(#arrowCo2)"/>
                                        <defs>
                                            <marker id="arrowCo2" markerWidth="8" markerHeight="8" refX="6" refY="4" orient="auto">
                                                <path d="M0,0 L8,4 L0,8 Z" fill="#6366F1"/>
                                            </marker>
                                        </defs>
                                    </g>

                                    <!-- Roots inside soil -->
                                    <g stroke="#FDE68A" stroke-width="4" stroke-linecap="round">
                                        <path d="M260 255 C255 275, 235 288, 215 298"/>
                                        <path d="M260 255 C262 280, 258 295, 250 310"/>
                                        <path d="M260 255 C268 275, 290 288, 308 300"/>
                                    </g>

                                    <!-- Water Absorption & Xylem Droplets (Toggleable) -->
                                    <g id="svg-water-group" class="transition-opacity duration-500">
                                        <ellipse cx="260" cy="295" rx="75" ry="18" fill="#38BDF8" opacity="0.35"/>
                                        <circle cx="260" cy="240" r="6" fill="#0EA5E9" class="water-drop-1"/>
                                        <circle cx="255" cy="215" r="5" fill="#38BDF8" class="water-drop-2"/>
                                        <circle cx="265" cy="195" r="5" fill="#0284C7" class="water-drop-3"/>
                                        <rect x="35" y="274" width="95" height="30" rx="15" fill="#E0F2FE" stroke="#0284C7" stroke-width="2"/>
                                        <text x="82" y="294" text-anchor="middle" fill="#0369A1" font-size="13" font-weight="800">💧 ماء وأملاح</text>
                                    </g>

                                    <!-- Plant Stem, Leaves & Flower (Reacts to active state) -->
                                    <g id="svg-plant-body" style="transform-origin: 260px 255px; transition: transform 0.6s ease, filter 0.6s ease;">
                                        <!-- Main Stem -->
                                        <path d="M260 255 V125" stroke="#15803D" stroke-width="11" stroke-linecap="round"/>
                                        <!-- Xylem inner line -->
                                        <path d="M260 250 V135" stroke="#86EFAC" stroke-width="3" stroke-dasharray="5 5"/>
                                        <!-- Left Leaf -->
                                        <path d="M256 185 C200 185, 175 145, 200 130 C225 118, 252 150, 256 185Z" fill="#22C55E" stroke="#15803D" stroke-width="3"/>
                                        <!-- Right Leaf -->
                                        <path d="M264 168 C320 168, 345 128, 320 113 C295 101, 268 133, 264 168Z" fill="#16A34A" stroke="#15803D" stroke-width="3"/>
                                        <!-- Blooming Flower -->
                                        <g id="svg-flower">
                                            <circle cx="260" cy="94" r="14" fill="#F472B6"/>
                                            <circle cx="238" cy="108" r="14" fill="#F472B6"/>
                                            <circle cx="282" cy="108" r="14" fill="#F472B6"/>
                                            <circle cx="246" cy="128" r="14" fill="#F472B6"/>
                                            <circle cx="274" cy="128" r="14" fill="#F472B6"/>
                                            <circle cx="260" cy="112" r="16" fill="#FACC15" stroke="#F59E0B" stroke-width="3"/>
                                            <!-- Happy Face on Flower when thriving -->
                                            <circle cx="254" cy="109" r="2.2" fill="#78350F"/>
                                            <circle cx="266" cy="109" r="2.2" fill="#78350F"/>
                                            <path id="flower-mouth" d="M254 117 Q260 123 266 117" stroke="#78350F" stroke-width="2.5" stroke-linecap="round" fill="none"/>
                                        </g>
                                    </g>

                                    <!-- Outputs: Oxygen O2 Bubbles & Glucose (Only visible when all 3 are ON) -->
                                    <g id="svg-outputs-group" class="transition-opacity duration-500">
                                        <g class="o2-bubble-1">
                                            <circle cx="200" cy="115" r="16" fill="#FFFFFF" fill-opacity="0.9" stroke="#0EA5E9" stroke-width="2.5"/>
                                            <text x="200" y="120" text-anchor="middle" fill="#0369A1" font-size="12" font-weight="900">O₂</text>
                                        </g>
                                        <g class="o2-bubble-2">
                                            <circle cx="325" cy="95" r="16" fill="#FFFFFF" fill-opacity="0.9" stroke="#0EA5E9" stroke-width="2.5"/>
                                            <text x="325" y="100" text-anchor="middle" fill="#0369A1" font-size="12" font-weight="900">O₂</text>
                                        </g>
                                        <g class="o2-bubble-3">
                                            <circle cx="260" cy="60" r="15" fill="#FFFFFF" fill-opacity="0.9" stroke="#0EA5E9" stroke-width="2.5"/>
                                            <text x="260" y="65" text-anchor="middle" fill="#0369A1" font-size="11" font-weight="900">O₂</text>
                                        </g>
                                        <!-- Glucose badge -->
                                        <rect x="345" y="185" width="155" height="36" rx="18" fill="#FEF08A" stroke="#EAB308" stroke-width="2.5"/>
                                        <text x="422" y="208" text-anchor="middle" fill="#854D0E" font-size="13" font-weight="900">✨ سكر الجلوكوز (غذاء)</text>
                                    </g>
                                </svg>
                            </div>
                        </div>

                        <!-- Interactive Factor Toggles & Feedback -->
                        <div class="lg:col-span-5 flex flex-col gap-4">
                            <h3 class="text-xl font-black text-emerald-900">🌿 تحكم في احتياجات النبات:</h3>
                            <p class="text-sm text-slate-600 font-semibold">قم بتشغيل أو إيقاف العوامل الثلاثة لتكتشف متى تتم عملية البناء الضوئي بنجاح!</p>

                            <!-- Toggle 1: Sunlight -->
                            <button onclick="togglePhotoFactor('sun')" id="btn-photo-sun"
                                class="btn-cheerful flex items-center justify-between p-4 rounded-2xl border-2 border-amber-300 bg-amber-50 text-right">
                                <div class="flex items-center gap-3">
                                    <span class="text-3xl">☀️</span>
                                    <div>
                                        <div class="font-black text-slate-900">ضوء الشمس</div>
                                        <div class="text-xs font-bold text-slate-500">مصدر الطاقة الضوئية للأوراق</div>
                                    </div>
                                </div>
                                <span id="status-photo-sun" class="px-3.5 py-1 rounded-full text-xs font-black bg-amber-400 text-slate-900">مُفعّل ✅</span>
                            </button>

                            <!-- Toggle 2: Water -->
                            <button onclick="togglePhotoFactor('water')" id="btn-photo-water"
                                class="btn-cheerful flex items-center justify-between p-4 rounded-2xl border-2 border-sky-300 bg-sky-50 text-right">
                                <div class="flex items-center gap-3">
                                    <span class="text-3xl">💧</span>
                                    <div>
                                        <div class="font-black text-slate-900">الماء والأملاح</div>
                                        <div class="text-xs font-bold text-slate-500">تمتصه الجذور وتنقله أوعية الخشب</div>
                                    </div>
                                </div>
                                <span id="status-photo-water" class="px-3.5 py-1 rounded-full text-xs font-black bg-sky-500 text-white">مُفعّل ✅</span>
                            </button>

                            <!-- Toggle 3: CO2 -->
                            <button onclick="togglePhotoFactor('co2')" id="btn-photo-co2"
                                class="btn-cheerful flex items-center justify-between p-4 rounded-2xl border-2 border-indigo-200 bg-slate-50 text-right">
                                <div class="flex items-center gap-3">
                                    <span class="text-3xl">💨</span>
                                    <div>
                                        <div class="font-black text-slate-900">غاز ثاني أكسيد الكربون (CO₂)</div>
                                        <div class="text-xs font-bold text-slate-500">يدخل الأوراق عبر فتحات الثغور</div>
                                    </div>
                                </div>
                                <span id="status-photo-co2" class="px-3.5 py-1 rounded-full text-xs font-black bg-slate-300 text-slate-700">مُتوقف ❌</span>
                            </button>

                            <!-- Live Scientific Result Box -->
                            <div id="photo-feedback-box" class="p-4 rounded-2xl border-2 border-orange-200 bg-orange-50 text-sm font-bold text-orange-900 leading-relaxed">
                                ⚠️ عملية البناء الضوئي متوقفة! ينقص النبات غاز ثاني أكسيد الكربون (CO₂) لتصنيع غذائه.
                            </div>
                        </div>
                    </div>
                </div>

                <!-- ===== EXPERIMENT 3: INTERACTIVE FOOD CHAIN BUILDER ===== -->
                <div id="lab-panel-foodchain" class="lab-panel hidden bg-white rounded-3xl p-5 sm:p-8 border-2 border-orange-200 shadow-xl">
                    <div class="text-center max-w-2xl mx-auto mb-6">
                        <h3 class="text-2xl font-black text-orange-900 mb-2">🦅 لعبة بناء السلسلة الغذائية</h3>
                        <p class="text-sm sm:text-base text-slate-600 font-semibold">
                            اضغط على بطاقات الكائنات بالترتيب الصحيح لانتقال الطاقة من <strong class="text-amber-600">مصدر الطاقة</strong> وحتى <strong class="text-purple-700">الكائنات المحللة</strong>! (اضغط على أي خانة لإفراغها).
                        </p>
                    </div>

                    <!-- 6 Food Chain Slots -->
                    <div id="foodchain-slots" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-3 mb-7">
                        <!-- Dynamically rendered -->
                    </div>

                    <!-- Organism Cards Bank -->
                    <div class="bg-orange-50/70 rounded-2xl p-4 sm:p-5 border-2 border-dashed border-orange-200 mb-6">
                        <div class="text-xs sm:text-sm font-extrabold text-orange-800 mb-3 text-center">👇 اختر البطاقات بالترتيب الصحيح:</div>
                        <div id="foodchain-bank" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-3">
                            <!-- Dynamically rendered -->
                        </div>
                    </div>

                    <!-- Feedback & Action Buttons -->
                    <div id="foodchain-feedback" class="hidden mb-5 p-4 rounded-2xl text-center font-extrabold text-sm sm:text-base"></div>

                    <div class="flex flex-wrap justify-center gap-3">
                        <button onclick="checkFoodChain()" class="btn-cheerful px-7 py-3.5 rounded-2xl bg-gradient-to-l from-emerald-500 to-green-600 text-white font-black shadow-lg shadow-emerald-200 hover:from-emerald-600 hover:to-green-700">
                            تحقق من السلسلة ✅
                        </button>
                        <button onclick="resetFoodChain()" class="btn-cheerful px-6 py-3.5 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-800 font-extrabold border border-slate-300">
                            إعادة المحاولة 🔄
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== 4. QUIZZES & EDUCATIONAL GAMES (التحديات والاختبارات) ==================== -->
        <section id="quizzes" class="py-16 bg-white border-t-2 border-sky-100">
            <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
                <!-- Section Header -->
                <div class="text-center max-w-3xl mx-auto mb-10">
                    <span class="inline-block px-4 py-1.5 rounded-full bg-orange-100 text-orange-800 font-extrabold text-sm mb-3">🎯 اختبر ذكاءك واربح الأوسمة</span>
                    <h2 class="text-3xl sm:text-4xl font-black text-slate-900 mb-3">التحديات والاختبارات الذكية</h2>
                    <p class="text-slate-600 font-medium">اختر بين الاختبار الشامل للحصول على شهادة التقدير أو لعبة التصنيف السريع للتغيرات الفيزيائية والكيميائية!</p>
                </div>

                <!-- Mode Switcher -->
                <div class="flex flex-wrap justify-center gap-3 mb-8">
                    <button onclick="switchQuizMode('smart')" id="quiz-mode-smart"
                        class="btn-cheerful px-6 py-3.5 rounded-2xl font-black text-sm sm:text-base bg-purple-600 text-white shadow-lg shadow-purple-200">
                        📝 الاختبار الذكي الشامل (10 أسئلة)
                    </button>
                    <button onclick="switchQuizMode('sorting')" id="quiz-mode-sorting"
                        class="btn-cheerful px-6 py-3.5 rounded-2xl font-black text-sm sm:text-base bg-white text-slate-700 border-2 border-slate-200 hover:border-orange-300">
                        ⚡ تحدي التصنيف: فيزيائي أم كيميائي؟
                    </button>
                </div>

                <!-- ===== MODE 1: SMART 10-QUESTION SCIENCE QUIZ ===== -->
                <div id="quiz-panel-smart" class="bg-gradient-to-br from-purple-50/70 via-white to-sky-50/70 rounded-3xl p-6 sm:p-8 border-2 border-purple-200 shadow-xl">
                    <!-- Quiz Active Container -->
                    <div id="smart-quiz-body">
                        <!-- Top Progress Header -->
                        <div class="flex items-center justify-between gap-4 mb-4 flex-wrap">
                            <span id="quiz-q-counter" class="px-4 py-1.5 rounded-full bg-purple-100 text-purple-900 font-black text-sm">السؤال 1 من 10</span>
                            <span id="quiz-live-score" class="px-4 py-1.5 rounded-full bg-amber-100 text-amber-800 font-black text-sm">النقاط: 0 ⭐</span>
                        </div>
                        <div class="w-full h-3 bg-purple-100 rounded-full overflow-hidden mb-7">
                            <div id="quiz-progress-fill" class="h-full bg-gradient-to-l from-purple-600 to-sky-500 rounded-full transition-all duration-300" style="width: 10%"></div>
                        </div>

                        <!-- Question Text -->
                        <h3 id="quiz-question-text" class="text-xl sm:text-2xl font-black text-slate-900 mb-6 leading-snug"></h3>

                        <!-- Options List -->
                        <div id="quiz-options-container" class="grid grid-cols-1 sm:grid-cols-2 gap-3.5 mb-6"></div>

                        <!-- Immediate Explanation Box -->
                        <div id="quiz-explanation-box" class="hidden p-4 rounded-2xl mb-6 font-bold text-sm sm:text-base leading-relaxed"></div>

                        <!-- Next Question Button -->
                        <div class="flex justify-end">
                            <button id="quiz-next-btn" onclick="nextQuizQuestion()" class="hidden btn-cheerful px-7 py-3 rounded-2xl bg-sky-600 hover:bg-sky-700 text-white font-black shadow-md">
                                السؤال التالي ⬅️
                            </button>
                        </div>
                    </div>

                    <!-- Quiz Final Certificate Screen -->
                    <div id="smart-quiz-result" class="hidden text-center animate-pop">
                        <div class="max-w-xl mx-auto bg-white rounded-3xl p-6 sm:p-8 border-4 border-amber-300 shadow-lg relative overflow-hidden">
                            <div class="text-5xl mb-3">🏆</div>
                            <div class="inline-block px-4 py-1 rounded-full bg-amber-100 text-amber-900 font-extrabold text-xs mb-2">
                                شهادة تقدير • مشروع تخرج جامعة حلوان - كلية علوم
                            </div>
                            <h3 id="cert-rank-title" class="text-2xl sm:text-3xl font-black text-purple-900 mb-2">عالم المستقبل العبقري!</h3>
                            <p id="cert-score-summary" class="text-lg font-extrabold text-emerald-600 mb-4"></p>
                            <p class="text-sm text-slate-600 font-semibold mb-6">
                                أحسنت في اجتياز الاختبار الشامل لمنهج علوم الصف الخامس الابتدائي. استمر في شغفك بالعلم والتجارب!
                            </p>
                            <button onclick="restartSmartQuiz()" class="btn-cheerful px-7 py-3.5 rounded-2xl bg-gradient-to-l from-purple-600 to-sky-600 text-white font-black shadow-md">
                                أعد الاختبار من جديد 🔄
                            </button>
                        </div>
                    </div>
                </div>

                <!-- ===== MODE 2: PHYSICAL VS CHEMICAL FAST SORTING GAME ===== -->
                <div id="quiz-panel-sorting" class="hidden bg-gradient-to-br from-orange-50/70 via-white to-amber-50/70 rounded-3xl p-6 sm:p-8 border-2 border-orange-200 shadow-xl">
                    <div id="sorting-game-body">
                        <!-- Score & Streak Header -->
                        <div class="flex flex-wrap items-center justify-between gap-3 mb-6">
                            <span id="sorting-counter" class="px-4 py-1.5 rounded-full bg-orange-100 text-orange-900 font-black text-sm">البطاقة 1 من 8</span>
                            <div class="flex items-center gap-2.5">
                                <span id="sorting-streak" class="px-3.5 py-1.5 rounded-full bg-rose-100 text-rose-700 font-black text-sm">🔥 سلسلة: 0</span>
                                <span id="sorting-score" class="px-3.5 py-1.5 rounded-full bg-emerald-100 text-emerald-800 font-black text-sm">النقاط: 0</span>
                            </div>
                        </div>

                        <!-- Phenomenon Card -->
                        <div class="max-w-lg mx-auto bg-white rounded-3xl p-7 border-4 border-orange-200 shadow-md text-center mb-6">
                            <div id="sorting-card-emoji" class="text-6xl mb-4 animate-float">🕯️</div>
                            <h3 id="sorting-card-title" class="text-2xl sm:text-3xl font-black text-slate-900 mb-2">انصهار الشمع</h3>
                            <p class="text-sm font-bold text-slate-500">هل هذا تغير فيزيائي أم تغير كيميائي؟</p>
                        </div>

                        <!-- Tactile Choice Buttons -->
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 max-w-xl mx-auto mb-5">
                            <button id="btn-sort-physical" onclick="answerSorting('physical')"
                                class="btn-cheerful py-4 px-6 rounded-2xl bg-gradient-to-l from-sky-500 to-cyan-500 hover:from-sky-600 hover:to-cyan-600 text-white font-black text-lg shadow-lg shadow-sky-200">
                                تغير فيزيائي 🧊
                            </button>
                            <button id="btn-sort-chemical" onclick="answerSorting('chemical')"
                                class="btn-cheerful py-4 px-6 rounded-2xl bg-gradient-to-l from-orange-500 to-rose-500 hover:from-orange-600 hover:to-rose-600 text-white font-black text-lg shadow-lg shadow-orange-200">
                                تغير كيميائي 🔥
                            </button>
                        </div>

                        <!-- Instant Feedback -->
                        <div id="sorting-feedback" class="hidden max-w-xl mx-auto p-4 rounded-2xl text-center font-bold text-sm sm:text-base mb-4"></div>

                        <div class="text-center">
                            <button id="sorting-next-btn" onclick="nextSortingCard()" class="hidden btn-cheerful px-7 py-3 rounded-2xl bg-slate-900 text-white font-black">
                                البطاقة التالية ⬅️
                            </button>
                        </div>
                    </div>

                    <!-- Sorting Result Screen -->
                    <div id="sorting-game-result" class="hidden text-center animate-pop max-w-lg mx-auto py-4">
                        <div class="text-6xl mb-3">🎉</div>
                        <h3 class="text-2xl sm:text-3xl font-black text-orange-900 mb-2">أنهيت تحدي التصنيف!</h3>
                        <p id="sorting-final-text" class="text-lg font-extrabold text-emerald-600 mb-6"></p>
                        <button onclick="restartSortingGame()" class="btn-cheerful px-7 py-3.5 rounded-2xl bg-gradient-to-l from-orange-500 to-amber-500 text-white font-black shadow-lg">
                            العب مجدداً 🔄
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== 5. ACHIEVEMENTS & BADGES SECTION (إنجازاتي) ==================== -->
        <section id="achievements" class="py-16 bg-gradient-to-b from-purple-50/50 to-sky-50/70 border-t-2 border-purple-100">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex flex-col sm:flex-row items-center justify-between gap-4 mb-10">
                    <div class="text-center sm:text-right">
                        <span class="inline-block px-4 py-1.5 rounded-full bg-purple-100 text-purple-800 font-extrabold text-sm mb-2">🏅 لوحة الشرف والأوسمة</span>
                        <h2 class="text-3xl sm:text-4xl font-black text-slate-900">إنجازاتي العلمية</h2>
                    </div>

                    <!-- Reset Progress Button (opens custom modal, never uses confirm()) -->
                    <button onclick="openResetModal()" class="btn-cheerful px-4 py-2.5 rounded-xl bg-white border-2 border-rose-200 text-rose-600 hover:bg-rose-50 font-extrabold text-sm shadow-sm">
                        🗑️ إعادة ضبط التقدم
                    </button>
                </div>

                <!-- Summary Stats Banner -->
                <div class="grid grid-cols-2 lg:grid-cols-4 gap-4 mb-8">
                    <div class="bg-white rounded-2xl p-5 border-2 border-amber-200 shadow-sm text-center">
                        <div class="text-3xl mb-1">⭐</div>
                        <div id="stat-total-stars" class="text-2xl sm:text-3xl font-black text-amber-600">0</div>
                        <div class="text-xs sm:text-sm font-bold text-slate-500">إجمالي النجوم</div>
                    </div>
                    <div class="bg-white rounded-2xl p-5 border-2 border-sky-200 shadow-sm text-center">
                        <div class="text-3xl mb-1">📚</div>
                        <div id="stat-lessons-done" class="text-2xl sm:text-3xl font-black text-sky-600">0 / 6</div>
                        <div class="text-xs sm:text-sm font-bold text-slate-500">الدروس المكتملة</div>
                    </div>
                    <div class="bg-white rounded-2xl p-5 border-2 border-emerald-200 shadow-sm text-center">
                        <div class="text-3xl mb-1">🧪</div>
                        <div id="stat-labs-done" class="text-2xl sm:text-3xl font-black text-emerald-600">0 / 3</div>
                        <div class="text-xs sm:text-sm font-bold text-slate-500">تجارب المختبر</div>
                    </div>
                    <div class="bg-white rounded-2xl p-5 border-2 border-purple-200 shadow-sm text-center">
                        <div class="text-3xl mb-1">🎯</div>
                        <div id="stat-best-quiz" class="text-2xl sm:text-3xl font-black text-purple-600">0 / 10</div>
                        <div class="text-xs sm:text-sm font-bold text-slate-500">أعلى درجة بالاختبار</div>
                    </div>
                </div>

                <!-- Unlockable Badges Grid -->
                <div id="badges-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-4">
                    <!-- Populated via JavaScript -->
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== 6. ACADEMIC GRADUATION PROJECT FOOTER ==================== -->
    <footer class="bg-gradient-to-br from-slate-900 via-sky-950 to-indigo-950 text-white pt-14 pb-8 border-t-4 border-sky-400">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 md:grid-cols-12 gap-8 pb-10 border-b border-white/15">
                <!-- Graduation Project Identity -->
                <div class="md:col-span-6">
                    <div class="flex items-center gap-3 mb-4">
                        <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-sky-400 to-emerald-400 flex items-center justify-center text-2xl shadow-lg">
                            🎓
                        </div>
                        <div>
                            <h3 class="text-lg sm:text-xl font-black text-white">مشروع تخرج - جامعة حلوان - كلية العلوم</h3>
                            <p class="text-xs sm:text-sm font-bold text-sky-300">Helwan University • Faculty of Science Graduation Project</p>
                        </div>
                    </div>
                    <p class="text-slate-300 text-sm sm:text-base leading-relaxed font-medium max-w-xl">
                        رؤية المشروع: <strong class="text-amber-300">توظيف التكنولوجيا والتعلم التفاعلي لتبسيط مادة العلوم للصف الخامس الابتدائي</strong>، وبناء جيل محب للبحث العلمي والاستكشاف عبر المحاكاة الرقمية والألعاب التعليمية الهادفة.
                    </p>
                </div>

                <!-- Quick Links -->
                <div class="md:col-span-3">
                    <h4 class="font-black text-amber-300 mb-3">روابط سريعة</h4>
                    <ul class="space-y-2 text-sm font-bold text-slate-300">
                        <li><a href="#home" class="hover:text-white transition">🏠 الصفحة الرئيسية</a></li>
                        <li><a href="#lessons" class="hover:text-white transition">📚 دروس الصف الخامس</a></li>
                        <li><a href="#lab" class="hover:text-white transition">🧪 المختبر العلمي التفاعلي</a></li>
                        <li><a href="#quizzes" class="hover:text-white transition">🎯 الاختبارات والألعاب</a></li>
                        <li><a href="#achievements" class="hover:text-white transition">🏆 لوحة الإنجازات</a></li>
                    </ul>
                </div>

                <!-- Units Summary -->
                <div class="md:col-span-3">
                    <h4 class="font-black text-emerald-300 mb-3">محتوى المنهج</h4>
                    <ul class="space-y-2 text-sm font-bold text-slate-300">
                        <li>🌱 الوحدة الأولى: العلاقات الغذائية بين الكائنات الحية</li>
                        <li>⚛️ الوحدة الثانية: حركة الجسيمات والمادة</li>
                        <li>🔬 تجارب افتراضية متوافقة مع المنهج المصري</li>
                    </ul>
                </div>
            </div>

            <div class="pt-6 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs sm:text-sm text-slate-400 font-bold">
                <p>© جميع الحقوق محفوظة — مشروع تخرج كلية العلوم، جامعة حلوان</p>
                <p class="text-sky-300">صُمم بشغف لتعليم ممتع وتفاعلي 🧪✨</p>
            </div>
        </div>
    </footer>

    <!-- ==================== INTERACTIVE LESSON READER MODAL (سبورة الدرس) ==================== -->
    <div id="lesson-modal" class="fixed inset-0 z-[80] hidden items-center justify-center bg-slate-900/65 backdrop-blur-sm p-3 sm:p-6">
        <div class="bg-white w-full max-w-4xl max-h-[92vh] rounded-3xl border-4 border-sky-200 shadow-2xl flex flex-col overflow-hidden animate-pop">
            <!-- Whiteboard Header -->
            <div id="modal-header-bg" class="px-5 sm:px-7 py-4 bg-gradient-to-l from-sky-600 to-blue-600 text-white flex items-center justify-between gap-3 shrink-0">
                <div>
                    <span id="modal-unit-badge" class="inline-block text-xs font-extrabold bg-white/20 px-3 py-0.5 rounded-full mb-1">الوحدة الأولى</span>
                    <h3 id="modal-lesson-title" class="text-lg sm:text-2xl font-black">عنوان الدرس</h3>
                </div>
                <button onclick="closeLessonModal()" aria-label="إغلاق الدرس"
                    class="btn-cheerful w-10 h-10 rounded-xl bg-white/20 hover:bg-white/30 text-white font-black text-xl flex items-center justify-center shrink-0">
                    ✕
                </button>
            </div>

            <!-- Scrollable Whiteboard Body -->
            <div class="p-5 sm:p-7 overflow-y-auto custom-scroll space-y-6">
                <!-- Educational SVG Diagram -->
                <div class="bg-gradient-to-br from-sky-50 to-indigo-50/50 rounded-2xl p-4 border-2 border-sky-100 flex flex-col items-center">
                    <span class="text-xs font-extrabold text-sky-700 mb-2">🎨 رسم توضيحي مبسط للدرس</span>
                    <div id="modal-lesson-svg" class="w-full max-w-lg"></div>
                </div>

                <!-- Structured Lesson Notes (Blue Headings & Red Keyword Highlights) -->
                <div id="modal-lesson-content" class="space-y-4 text-slate-800 leading-relaxed"></div>

                <!-- Fun Fact Box -->
                <div class="bg-amber-50 border-2 border-amber-300 rounded-2xl p-4 sm:p-5 flex items-start gap-3">
                    <span class="text-2xl shrink-0">💡</span>
                    <div>
                        <h4 class="font-black text-amber-900 mb-1">معلومة تهمك!</h4>
                        <p id="modal-fun-fact" class="text-sm sm:text-base font-bold text-amber-800 leading-relaxed"></p>
                    </div>
                </div>

                <!-- 2-Question Quick Check -->
                <div class="bg-emerald-50/70 border-2 border-emerald-200 rounded-2xl p-5">
                    <div class="flex items-center justify-between flex-wrap gap-2 mb-4">
                        <h4 class="text-lg font-black text-emerald-900">✅ اختبر فهمك السريع (سؤالان لربح +20 نجمة ⭐)</h4>
                        <span id="modal-check-status" class="text-xs font-black px-3 py-1 rounded-full bg-white text-emerald-700 border border-emerald-200">أجب عن السؤالين لإكمال الدرس</span>
                    </div>
                    <div id="modal-quick-check" class="space-y-4"></div>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== CUSTOM RESET PROGRESS CONFIRMATION MODAL ==================== -->
    <div id="reset-modal" class="fixed inset-0 z-[85] hidden items-center justify-center bg-slate-900/60 backdrop-blur-sm p-4">
        <div class="bg-white w-full max-w-md rounded-3xl p-6 border-4 border-rose-200 shadow-2xl text-center animate-pop">
            <div class="text-5xl mb-3">⚠️</div>
            <h3 class="text-xl font-black text-slate-900 mb-2">إعادة ضبط التقدم؟</h3>
            <p class="text-sm font-bold text-slate-600 mb-6">سيتم مسح النجوم والدروس المكتملة والأوسمة للبدء من جديد. هل أنت متأكد؟</p>
            <div class="flex justify-center gap-3">
                <button onclick="confirmResetProgress()" class="btn-cheerful px-6 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-black">نعم، ابدأ من جديد</button>
                <button onclick="closeResetModal()" class="btn-cheerful px-6 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 font-black">إلغاء</button>
            </div>
        </div>
    </div>

    <!-- ==================== APPLICATION JAVASCRIPT ==================== -->
    <script>
        /* =========================================================================
           1. PERSISTENT STUDENT STATE & SOUND SYNTHESIZER (Web Audio API)
        ========================================================================= */
        const STORAGE_KEY = 'helwan_science_g5_state_v1';

        const defaultState = {
            stars: 0,
            completedLessons: [],
            completedExperiments: [],
            bestQuizScore: 0,
            sortingHighScore: 0,
            unlockedBadges: [],
            soundEnabled: true
        };

        let appState = loadState();
        let audioCtx = null;

        function loadState() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (raw) return { ...defaultState, ...JSON.parse(raw) };
            } catch (err) {
                console.warn('LocalStorage unavailable:', err);
            }
            return { ...defaultState };
        }

        function saveState() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
            } catch (err) {
                console.warn('Unable to save state:', err);
            }
            updateDashboardUI();
        }

        // Gentle Web Audio API Synthesizer (No external sound URLs needed)
        function playSound(type) {
            if (!appState.soundEnabled) return;
            try {
                if (!audioCtx) {
                    const AudioContextClass = window.AudioContext || window.webkitAudioContext;
                    audioCtx = new AudioContextClass();
                }
                if (audioCtx.state === 'suspended') audioCtx.resume();

                const now = audioCtx.currentTime;
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.connect(gain);
                gain.connect(audioCtx.destination);

                if (type === 'click') {
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(520, now);
                    osc.frequency.exponentialRampToValueAtTime(760, now + 0.07);
                    gain.gain.setValueAtTime(0.08, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.08);
                    osc.start(now);
                    osc.stop(now + 0.08);
                } else if (type === 'correct') {
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(523.25, now); // C5
                    osc.frequency.setValueAtTime(659.25, now + 0.09); // E5
                    osc.frequency.setValueAtTime(783.99, now + 0.18); // G5
                    gain.gain.setValueAtTime(0.12, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.36);
                    osc.start(now);
                    osc.stop(now + 0.36);
                } else if (type === 'wrong') {
                    osc.type = 'sawtooth';
                    osc.frequency.setValueAtTime(240, now);
                    osc.frequency.exponentialRampToValueAtTime(160, now + 0.22);
                    gain.gain.setValueAtTime(0.08, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.24);
                    osc.start(now);
                    osc.stop(now + 0.24);
                } else if (type === 'fanfare') {
                    const notes = [523.25, 659.25, 783.99, 1046.5];
                    notes.forEach((freq, idx) => {
                        const o = audioCtx.createOscillator();
                        const g = audioCtx.createGain();
                        o.type = 'triangle';
                        o.connect(g);
                        g.connect(audioCtx.destination);
                        o.frequency.setValueAtTime(freq, now + idx * 0.11);
                        g.gain.setValueAtTime(0.12, now + idx * 0.11);
                        g.gain.exponentialRampToValueAtTime(0.001, now + idx * 0.11 + 0.28);
                        o.start(now + idx * 0.11);
                        o.stop(now + idx * 0.11 + 0.3);
                    });
                }
            } catch (e) {
                // Fail silently if audio is blocked
            }
        }

        function toggleSound() {
            appState.soundEnabled = !appState.soundEnabled;
            saveState();
            if (appState.soundEnabled) playSound('click');
            showToast(appState.soundEnabled ? '🔊 تم تشغيل المؤثرات الصوتية' : '🔇 تم كتم المؤثرات الصوتية', 'sky');
        }

        // Toast Notification System (Replaces alert)
        function showToast(message, color = 'emerald') {
            const container = document.getElementById('toast-container');
            const colors = {
                emerald: 'bg-emerald-600 text-white border-emerald-400',
                amber: 'bg-amber-400 text-slate-900 border-amber-300',
                sky: 'bg-sky-600 text-white border-sky-400',
                purple: 'bg-purple-600 text-white border-purple-400',
                rose: 'bg-rose-600 text-white border-rose-400'
            };
            const toast = document.createElement('div');
            toast.className = `pointer-events-auto px-4 py-3 rounded-2xl border-2 shadow-xl font-extrabold text-sm animate-pop ${colors[color] || colors.emerald}`;
            toast.textContent = message;
            container.appendChild(toast);
            setTimeout(() => {
                toast.style.transition = 'opacity 0.4s ease, transform 0.4s ease';
                toast.style.opacity = '0';
                toast.style.transform = 'translateY(10px)';
                setTimeout(() => toast.remove(), 420);
            }, 3200);
        }

        /* =========================================================================
           2. CONFETTI CELEBRATION ENGINE (HTML5 Canvas)
        ========================================================================= */
        const confettiCanvas = document.getElementById('confetti-canvas');
        const confettiCtx = confettiCanvas.getContext('2d');
        let confettiParticles = [];
        let confettiAnimating = false;

        function resizeConfettiCanvas() {
            confettiCanvas.width = window.innerWidth;
            confettiCanvas.height = window.innerHeight;
        }

        function launchConfetti(count = 75) {
            const palette = ['#0EA5E9', '#FACC15', '#10B981', '#F97316', '#8B5CF6', '#EC4899'];
            for (let i = 0; i < count; i++) {
                confettiParticles.push({
                    x: Math.random() * confettiCanvas.width,
                    y: -20 - Math.random() * 140,
                    w: 7 + Math.random() * 7,
                    h: 5 + Math.random() * 6,
                    vx: (Math.random() - 0.5) * 5,
                    vy: 2.5 + Math.random() * 4.5,
                    rot: Math.random() * 360,
                    vrot: (Math.random() - 0.5) * 10,
                    color: palette[Math.floor(Math.random() * palette.length)],
                    alpha: 1
                });
            }
            if (!confettiAnimating) {
                confettiAnimating = true;
                animateConfetti();
            }
        }

        function animateConfetti() {
            confettiCtx.clearRect(0, 0, confettiCanvas.width, confettiCanvas.height);
            confettiParticles.forEach(p => {
                p.x += p.vx;
                p.y += p.vy;
                p.rot += p.vrot;
                p.vy += 0.05;
                if (p.y > confettiCanvas.height - 80) p.alpha -= 0.03;

                confettiCtx.save();
                confettiCtx.translate(p.x, p.y);
                confettiCtx.rotate((p.rot * Math.PI) / 180);
                confettiCtx.globalAlpha = Math.max(0, p.alpha);
                confettiCtx.fillStyle = p.color;
                confettiCtx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h);
                confettiCtx.restore();
            });

            confettiParticles = confettiParticles.filter(p => p.alpha > 0 && p.y < confettiCanvas.height + 40);
            if (confettiParticles.length > 0) {
                requestAnimationFrame(animateConfetti);
            } else {
                confettiAnimating = false;
                confettiCtx.clearRect(0, 0, confettiCanvas.width, confettiCanvas.height);
            }
        }

        /* =========================================================================
           3. GRADE 5 SCIENCE CURRICULUM DATA (6 LESSONS + CUSTOM SVGs)
        ========================================================================= */
        const lessonsData = [
            {
                id: 1,
                unit: 1,
                unitLabel: 'الوحدة الأولى: العلاقات الغذائية',
                title: 'احتياجات النبات والبناء الضوئي',
                subtitle: 'أجزاء النبات، أوعية الخشب واللحاء، وطرق انتشار البذور',
                icon: '🌱',
                colorScheme: {
                    border: 'border-emerald-200',
                    bg: 'from-emerald-500 to-teal-500',
                    pill: 'bg-emerald-100 text-emerald-800',
                    btn: 'bg-emerald-600 hover:bg-emerald-700'
                },
                svg: `<svg viewBox="0 0 420 180" class="w-full h-auto" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <rect width="420" height="180" rx="18" fill="#ECFDF5"/>
                    <rect x="0" y="138" width="420" height="42" rx="12" fill="#92400E" opacity="0.85"/>
                    <circle cx="58" cy="44" r="24" fill="#FACC15"/>
                    <line x1="88" y1="54" x2="175" y2="85" stroke="#F59E0B" stroke-width="3" stroke-dasharray="6 4"/>
                    <text x="58" y="88" text-anchor="middle" fill="#B45309" font-size="12" font-weight="800">ضوء الشمس</text>
                    <path d="M210 142 V58" stroke="#15803D" stroke-width="8" stroke-linecap="round"/>
                    <path d="M210 105 C165 105, 148 75, 172 64 C192 55, 206 82, 210 105Z" fill="#22C55E"/>
                    <path d="M210 92 C255 92, 272 62, 248 51 C228 42, 214 69, 210 92Z" fill="#16A34A"/>
                    <circle cx="210" cy="44" r="14" fill="#F472B6"/>
                    <circle cx="210" cy="44" r="7" fill="#FACC15"/>
                    <path d="M210 142 C200 156, 185 162, 170 168 M210 142 C220 156, 235 162, 250 168" stroke="#FDE68A" stroke-width="3.5" stroke-linecap="round"/>
                    <text x="330" y="55" text-anchor="middle" fill="#0369A1" font-size="12" font-weight="800">ينتج الأكسجين (O₂)</text>
                    <text x="330" y="80" text-anchor="middle" fill="#B91C1C" font-size="12" font-weight="800">+ سكر الجلوكوز</text>
                    <text x="330" y="128" text-anchor="middle" fill="#15803D" font-size="11" font-weight="800">أوعية الخشب ⬆️ | اللحاء ⬇️</text>
                    <text x="210" y="172" text-anchor="middle" fill="#FEF3C7" font-size="12" font-weight="800">الجذور تمتص الماء والأملاح</text>
                </svg>`,
                sections: [
                    {
                        heading: '1. الاحتياجات الأساسية للنبات',
                        body: 'يحتاج النبات لكي ينمو ويصنع غذاءه إلى ثلاثة احتياجات أساسية هي: <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">ضوء الشمس</span> و<span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">الماء</span> و<span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">غاز ثاني أكسيد الكربون</span>. أما التربة فليست من الاحتياجات الأساسية لجميع النباتات (حيث تنمو بعض النباتات في الماء أو على نباتات أخرى).'
                    },
                    {
                        heading: '2. نظام النقل داخل النبات (الخشب واللحاء)',
                        body: 'تمتص <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">الجذور</span> الماء والأملاح من التربة، ثم تنقلها <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">أوعية الخشب</span> من الجذور إلى الساق والأوراق. وبعد تصنيع سكر الجلوكوز في الأوراق بعملية <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">البناء الضوئي</span>، تنقل <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">أوعية اللحاء</span> الغذاء إلى باقي أجزاء النبات.'
                    },
                    {
                        heading: '3. طرق انتشار البذور',
                        body: 'تنتشر البذور من مكان لآخر عبر: <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">الرياح</span> (مثل بذور الهندباء الخفيفة)، و<span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">الماء</span> (مثل بذور جوز الهند المجوفة)، والالتصاق بـ<span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">فراء الحيوانات</span> أو داخل غذائها.'
                    }
                ],
                funFact: 'تمتلك أوراق النبات فتحات صغيرة جداً تُسمى «الثغور» تسمح بدخول غاز ثاني أكسيد الكربون وخروج غاز الأكسجين الذي نتنفسه!',
                quickCheck: [
                    {
                        q: 'ما الأوعية المسؤولة عن نقل الماء والأملاح من الجذور إلى الأوراق؟',
                        options: ['أوعية اللحاء', 'أوعية الخشب', 'الثغور'],
                        correct: 1
                    },
                    {
                        q: 'أي من الغازات التالية ينتجه النبات أثناء عملية البناء الضوئي؟',
                        options: ['الأكسجين', 'النيتروجين', 'الهيليوم'],
                        correct: 0
                    }
                ]
            },
            {
                id: 2,
                unit: 1,
                unitLabel: 'الوحدة الأولى: العلاقات الغذائية',
                title: 'انتقال الطاقة في النظام البيئي',
                subtitle: 'السلاسل والشبكات الغذائية والكائنات المنتجة والمستهلكة والمحللة',
                icon: '🦁',
                colorScheme: {
                    border: 'border-amber-200',
                    bg: 'from-amber-500 to-orange-500',
                    pill: 'bg-amber-100 text-amber-800',
                    btn: 'bg-amber-500 hover:bg-amber-600'
                },
                svg: `<svg viewBox="0 0 420 170" class="w-full h-auto" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <rect width="420" height="170" rx="18" fill="#FFFBEB"/>
                    <g font-size="28" text-anchor="middle">
                        <circle cx="52" cy="76" r="28" fill="#FEF08A" stroke="#F59E0B" stroke-width="2.5"/>
                        <text x="52" y="86">☀️</text>
                        <text x="52" y="128" font-size="11" font-weight="800" fill="#B45309">مصدر الطاقة</text>

                        <text x="97" y="82" font-size="18" fill="#F97316">⬅</text>

                        <circle cx="142" cy="76" r="28" fill="#DCFCE7" stroke="#22C55E" stroke-width="2.5"/>
                        <text x="142" y="86">🌿</text>
                        <text x="142" y="128" font-size="11" font-weight="800" fill="#15803D">كائن منتج</text>

                        <text x="187" y="82" font-size="18" fill="#F97316">⬅</text>

                        <circle cx="232" cy="76" r="28" fill="#E0F2FE" stroke="#0EA5E9" stroke-width="2.5"/>
                        <text x="232" y="86">🐇</text>
                        <text x="232" y="128" font-size="11" font-weight="800" fill="#0369A1">مستهلك أولي</text>

                        <text x="277" y="82" font-size="18" fill="#F97316">⬅</text>

                        <circle cx="322" cy="76" r="28" fill="#FFEDD5" stroke="#F97316" stroke-width="2.5"/>
                        <text x="322" y="86">🦅</text>
                        <text x="322" y="128" font-size="11" font-weight="800" fill="#C2410C">مستهلك مفترس</text>

                        <rect x="115" y="142" width="190" height="22" rx="11" fill="#EDE9FE"/>
                        <text x="210" y="157" font-size="11" font-weight="800" fill="#6D28D9">🍄 الكائنات المحللة تعيد العناصر للتربة</text>
                    </g>
                </svg>`,
                sections: [
                    {
                        heading: '1. الشمس هي المصدر الرئيسي للطاقة',
                        body: 'تمد <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">الشمس</span> جميع الكائنات الحية على سطح الأرض بالطاقة. وتُسمى النباتات <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">كائنات منتجة</span> لأنها تصنع غذاءها بنفسها باستخدام طاقة الشمس.'
                    },
                    {
                        heading: '2. الكائنات المستهلكة والمحللة',
                        body: 'تعتمد <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">الكائنات المستهلكة</span> على غيرها في الغذاء (مستهلك أولي يأكل النبات، ومستهلك ثانوي وثالث يتغذى على الحيوانات). أما <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">الكائنات المحللة</span> مثل الفطريات والبكتيريا وديدان الأرض فتعيد العناصر الغذائية إلى التربة.'
                    },
                    {
                        heading: '3. السلسلة الغذائية والشبكة الغذائية',
                        body: '<span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">السلسلة الغذائية</span> هي مسار انتقال الطاقة من كائن حي إلى آخر، وعندما تتداخل عدة سلاسل غذائية معاً في النظام البيئي تتكون <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">الشبكة الغذائية</span>.'
                    }
                ],
                funFact: 'لولا وجود الكائنات المحللة (مثل البكتيريا والفطريات) لتراكمت بقايا الكائنات الميتة على سطح الأرض وفقدت التربة خصوبتها!',
                quickCheck: [
                    {
                        q: 'تُصنّف النباتات الخضراء في السلسلة الغذائية ضمن:',
                        options: ['الكائنات المنتجة', 'الكائنات المحللة', 'المستهلك الثالث'],
                        correct: 0
                    },
                    {
                        q: 'أي مما يلي يُعد من الكائنات المحللة التي تزيد خصوبة التربة؟',
                        options: ['الصقر', 'الأرنب', 'الفطريات والبكتيريا'],
                        correct: 2
                    }
                ]
            },
            {
                id: 3,
                unit: 1,
                unitLabel: 'الوحدة الأولى: العلاقات الغذائية',
                title: 'التغيرات في الشبكات الغذائية والمحميات',
                subtitle: 'التوازن البيئي، خطر التلوث البلاستيكي، والمحميات الطبيعية في مصر',
                icon: '🐢',
                colorScheme: {
                    border: 'border-cyan-200',
                    bg: 'from-cyan-500 to-sky-600',
                    pill: 'bg-cyan-100 text-cyan-800',
                    btn: 'bg-cyan-600 hover:bg-cyan-700'
                },
                svg: `<svg viewBox="0 0 420 175" class="w-full h-auto" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <rect width="420" height="175" rx="18" fill="#ECFEFF"/>
                    <path d="M0 115 Q105 95 210 115 T420 115 V175 H0 Z" fill="#38BDF8" opacity="0.35"/>
                    <path d="M0 135 Q105 120 210 135 T420 135 V175 H0 Z" fill="#0EA5E9" opacity="0.45"/>
                    <text x="95" y="95" font-size="38">🐢</text>
                    <text x="200" y="92" font-size="34">🪸</text>
                    <text x="295" y="95" font-size="36">🐠</text>
                    <rect x="65" y="18" width="290" height="32" rx="16" fill="#FFFFFF" stroke="#06B6D4" stroke-width="2"/>
                    <text x="210" y="39" text-anchor="middle" fill="#0E7490" font-size="13" font-weight="800">🌊 نحمي الشعاب المرجانية والمحميات الطبيعية</text>
                    <text x="210" y="160" text-anchor="middle" fill="#0369A1" font-size="12" font-weight="800">محمية رأس محمد (جنوب سيناء) • محمية وادي الريان (الفيوم)</text>
                </svg>`,
                sections: [
                    {
                        heading: '1. كيف يحدث اختلال التوازن البيئي؟',
                        body: 'يتأثر النظام البيئي بأي تغير مثل <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">الجفاف</span> أو <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">الصيد الجائر</span> أو <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">ارتفاع حرارة المياه</span>، مما يسبب ظاهرة <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">ابيضاض الشعاب المرجانية</span> وهجرة الكائنات البحرية.'
                    },
                    {
                        heading: '2. خطر التلوث البلاستيكي في البحار',
                        body: 'تتفكك المخلفات البلاستيكية بفعل الأشعة فوق البنفسجية إلى قطع صغيرة تُسمى <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">الجسيمات البلاستيكية</span>. ولا تستطيع السلاحف البحرية التمييز بين <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">قنديل البحر</span> والأكياس البلاستيكية فتأكلها وتتضرر بشدة.'
                    },
                    {
                        heading: '3. المحميات الطبيعية في مصر',
                        body: 'لحماية الكائنات المهددة بالانقراض، أنشأت مصر محميات طبيعية رائعة مثل <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">محمية رأس محمد</span> بجنوب سيناء لحماية الشعاب المرجانية، و<span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">محمية وادي الريان</span> بالفيوم.'
                    }
                ],
                funFact: 'الشعاب المرجانية ليست صخوراً بل هي كائنات حية توفر المأوى والغذاء لملايين الأسماك والكائنات البحرية!',
                quickCheck: [
                    {
                        q: 'لماذا تبتلع السلاحف البحرية الأكياس البلاستيكية في البحر؟',
                        options: ['لأنها تشبه قنديل البحر', 'لأن طعمها حلو', 'لأنها تشبه الأعشاب'],
                        correct: 0
                    },
                    {
                        q: 'يحدث ابيضاض الشعاب المرجانية عندما:',
                        options: ['ترتفع درجة حرارة المياه جداً', 'تنخفض ملوحة البحر قليلاً', 'تزداد الأسماك الملونة'],
                        correct: 0
                    }
                ]
            },
            {
                id: 4,
                unit: 2,
                unitLabel: 'الوحدة الثانية: حركة الجسيمات والمادة',
                title: 'حالات المادة وحركة الجسيمات',
                subtitle: 'الصلبة والسائلة والغازية، مقارنة المسافات البينية وحركة الجسيمات',
                icon: '🧊',
                colorScheme: {
                    border: 'border-sky-200',
                    bg: 'from-sky-500 to-blue-600',
                    pill: 'bg-sky-100 text-sky-800',
                    btn: 'bg-sky-600 hover:bg-sky-700'
                },
                svg: `<svg viewBox="0 0 420 170" class="w-full h-auto" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <rect width="420" height="170" rx="18" fill="#F0F9FF"/>
                    <!-- Solid Box -->
                    <rect x="20" y="25" width="110" height="105" rx="14" fill="#FFFFFF" stroke="#0EA5E9" stroke-width="2.5"/>
                    <g fill="#0284C7">
                        <circle cx="52" cy="55" r="9"/><circle cx="75" cy="55" r="9"/><circle cx="98" cy="55" r="9"/>
                        <circle cx="52" cy="78" r="9"/><circle cx="75" cy="78" r="9"/><circle cx="98" cy="78" r="9"/>
                        <circle cx="52" cy="101" r="9"/><circle cx="75" cy="101" r="9"/><circle cx="98" cy="101" r="9"/>
                    </g>
                    <text x="75" y="152" text-anchor="middle" fill="#0369A1" font-size="13" font-weight="800">🧊 صلبة (متراصة)</text>
                    <!-- Liquid Box -->
                    <rect x="155" y="25" width="110" height="105" rx="14" fill="#FFFFFF" stroke="#10B981" stroke-width="2.5"/>
                    <g fill="#10B981">
                        <circle cx="182" cy="74" r="9"/><circle cx="212" cy="68" r="9"/><circle cx="240" cy="78" r="9"/>
                        <circle cx="176" cy="102" r="9"/><circle cx="204" cy="96" r="9"/><circle cx="232" cy="104" r="9"/>
                        <circle cx="218" cy="116" r="9"/>
                    </g>
                    <text x="210" y="152" text-anchor="middle" fill="#047857" font-size="13" font-weight="800">💧 سائلة (منزلقة)</text>
                    <!-- Gas Box -->
                    <rect x="290" y="25" width="110" height="105" rx="14" fill="#FFFFFF" stroke="#F97316" stroke-width="2.5"/>
                    <g fill="#F97316">
                        <circle cx="315" cy="48" r="8"/><circle cx="375" cy="44" r="8"/>
                        <circle cx="345" cy="78" r="8"/><circle cx="312" cy="108" r="8"/>
                        <circle cx="380" cy="105" r="8"/>
                    </g>
                    <text x="345" y="152" text-anchor="middle" fill="#C2410C" font-size="13" font-weight="800">💨 غازية (حرة وسريعة)</text>
                </svg>`,
                sections: [
                    {
                        heading: '1. ما هي المادة؟',
                        body: '<span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">المادة</span> هي كل ما له كتلة ويشغل حيزاً من الفراغ، وتتكون جميع المواد من وحدات بنائية متناهية الصغر تُسمى <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">الجسيمات</span> تكون في حالة حركة مستمرة.'
                    },
                    {
                        heading: '2. مقارنة حالات المادة الثلاث',
                        body: '• <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">المادة الصلبة</span>: جسيماتها مترابطة جداً وتهتز في مواضعها، ولها شكل وحجم ثابتان (مثل الثلج والحديد).<br>• <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">المادة السائلة</span>: مسافاتها متوسطة وتنزلق جسيماتها، لها حجم ثابت وتأخذ شكل الإناء (مثل الماء).<br>• <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">المادة الغازية</span>: جسيماتها متباعدة وتتحرك بسرعة وحرية تامة، وليس لها شكل أو حجم ثابتان (مثل الهواء وبخار الماء).'
                    }
                ],
                funFact: 'يمكنك تجربة حركة الجسيمات بنفسك الآن في «محاكي حالات المادة» داخل المختبر التفاعلي في هذه المنصة!',
                quickCheck: [
                    {
                        q: 'أي حالات المادة لها حجم ثابت وشكل متغير حسب الإناء؟',
                        options: ['الصلبة', 'السائلة', 'الغازية'],
                        correct: 1
                    },
                    {
                        q: 'كيف تتحرك جسيمات المادة الصلبة؟',
                        options: ['تهتز في مواضعها ببطء', 'تنتشر بسرعة في كل اتجاه', 'لا تتحرك أبداً'],
                        correct: 0
                    }
                ]
            },
            {
                id: 5,
                unit: 2,
                unitLabel: 'الوحدة الثانية: حركة الجسيمات والمادة',
                title: 'وصف وقياس المادة',
                subtitle: 'الخصائص الفيزيائية والكيميائية وأدوات القياس العلمية',
                icon: '⚖️',
                colorScheme: {
                    border: 'border-purple-200',
                    bg: 'from-purple-500 to-indigo-600',
                    pill: 'bg-purple-100 text-purple-800',
                    btn: 'bg-purple-600 hover:bg-purple-700'
                },
                svg: `<svg viewBox="0 0 420 165" class="w-full h-auto" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <rect width="420" height="165" rx="18" fill="#F5F3FF"/>
                    <g text-anchor="middle">
                        <rect x="20" y="24" width="85" height="115" rx="14" fill="#FFFFFF" stroke="#8B5CF6" stroke-width="2"/>
                        <text x="62" y="75" font-size="34">⚖️</text>
                        <text x="62" y="108" fill="#5B21B6" font-size="12" font-weight="800">الميزان</text>
                        <text x="62" y="126" fill="#64748B" font-size="10" font-weight="700">لقياس الكتلة</text>

                        <rect x="118" y="24" width="85" height="115" rx="14" fill="#FFFFFF" stroke="#0EA5E9" stroke-width="2"/>
                        <text x="160" y="75" font-size="34">🧪</text>
                        <text x="160" y="108" fill="#0369A1" font-size="12" font-weight="800">المخبار المدرج</text>
                        <text x="160" y="126" fill="#64748B" font-size="10" font-weight="700">لقياس الحجم</text>

                        <rect x="216" y="24" width="85" height="115" rx="14" fill="#FFFFFF" stroke="#F97316" stroke-width="2"/>
                        <text x="258" y="75" font-size="34">🌡️</text>
                        <text x="258" y="108" fill="#C2410C" font-size="12" font-weight="800">الترمومتر</text>
                        <text x="258" y="126" fill="#64748B" font-size="10" font-weight="700">لقياس الحرارة</text>

                        <rect x="314" y="24" width="85" height="115" rx="14" fill="#FFFFFF" stroke="#10B981" stroke-width="2"/>
                        <text x="356" y="75" font-size="34">📏</text>
                        <text x="356" y="108" fill="#047857" font-size="12" font-weight="800">شريط القياس</text>
                        <text x="356" y="126" fill="#64748B" font-size="10" font-weight="700">لقياس الطول</text>
                    </g>
                </svg>`,
                sections: [
                    {
                        heading: '1. الخصائص الفيزيائية والكيميائية',
                        body: '• <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">الخصائص الفيزيائية</span>: يمكن ملاحظتها وقياسها دون تغيير تركيب المادة مثل اللون والرائحة والملمس والكتلة والحجم والطفو.<br>• <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">الخصائص الكيميائية</span>: تظهر عند تفاعل المادة مع غيرها مثل القابلية للصدأ أو القابلية للاشتعال.'
                    },
                    {
                        heading: '2. أدوات القياس العلمية',
                        body: 'نستخدم <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">الميزان</span> لقياس الكتلة (بالجرام أو الكيلوجرام)، و<span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">المخبار المدرج</span> لقياس حجم السوائل، و<span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">الترمومتر</span> لقياس درجة الحرارة، و<span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">شريط القياس</span> لقياس الطول.'
                    }
                ],
                funFact: 'تطفو قطعة الخشب فوق الماء بينما يغوص المسمار الحديدي بسبب اختلاف خاصية فيزيائية مهمة تُسمى «الكثافة»!',
                quickCheck: [
                    {
                        q: 'ما الأداة المناسبة لقياس حجم كمية من الماء بدقة؟',
                        options: ['شريط القياس', 'المخبار المدرج', 'الترمومتر'],
                        correct: 1
                    },
                    {
                        q: 'تُعد القابلية للصدأ والاشتعال من الخصائص:',
                        options: ['الكيميائية للمادة', 'الفيزيائية للمادة', 'الضوئية للمادة'],
                        correct: 0
                    }
                ]
            },
            {
                id: 6,
                unit: 2,
                unitLabel: 'الوحدة الثانية: حركة الجسيمات والمادة',
                title: 'التغيرات في المادة والمخاليط',
                subtitle: 'الانصهار والتجمد والتبخر والتكثف، والمخلوط مقابل المركب',
                icon: '⚗️',
                colorScheme: {
                    border: 'border-rose-200',
                    bg: 'from-rose-500 to-orange-500',
                    pill: 'bg-rose-100 text-rose-800',
                    btn: 'bg-rose-600 hover:bg-rose-700'
                },
                svg: `<svg viewBox="0 0 420 170" class="w-full h-auto" fill="none" xmlns="http://www.w3.org/2000/svg">
                    <rect width="420" height="170" rx="18" fill="#FFF1F2"/>
                    <rect x="22" y="54" width="90" height="60" rx="14" fill="#E0F2FE" stroke="#0284C7" stroke-width="2.5"/>
                    <text x="67" y="88" text-anchor="middle" fill="#0369A1" font-size="15" font-weight="900">🧊 صلب</text>

                    <rect x="165" y="54" width="90" height="60" rx="14" fill="#DCFCE7" stroke="#16A34A" stroke-width="2.5"/>
                    <text x="210" y="88" text-anchor="middle" fill="#15803D" font-size="15" font-weight="900">💧 سائل</text>

                    <rect x="308" y="54" width="90" height="60" rx="14" fill="#FFEDD5" stroke="#EA580C" stroke-width="2.5"/>
                    <text x="353" y="88" text-anchor="middle" fill="#C2410C" font-size="15" font-weight="900">💨 غاز</text>

                    <!-- Heating Arrows (Top) -->
                    <text x="138" y="42" text-anchor="middle" fill="#DC2626" font-size="11" font-weight="800">انصهار 🔥</text>
                    <path d="M114 66 H160" stroke="#EF4444" stroke-width="3" stroke-linecap="round"/>
                    <text x="281" y="42" text-anchor="middle" fill="#DC2626" font-size="11" font-weight="800">تبخر 🔥</text>
                    <path d="M258 66 H303" stroke="#EF4444" stroke-width="3" stroke-linecap="round"/>

                    <!-- Cooling Arrows (Bottom) -->
                    <text x="138" y="138" text-anchor="middle" fill="#0284C7" font-size="11" font-weight="800">❄️ تجمد</text>
                    <path d="M160 102 H114" stroke="#0EA5E9" stroke-width="3" stroke-linecap="round"/>
                    <text x="281" y="138" text-anchor="middle" fill="#0284C7" font-size="11" font-weight="800">❄️ تكثف</text>
                    <path d="M303 102 H258" stroke="#0EA5E9" stroke-width="3" stroke-linecap="round"/>
                </svg>`,
                sections: [
                    {
                        heading: '1. تحولات المادة بالتسخين والتبريد',
                        body: 'بالتسخين (اكتساب طاقة حرارية) يحدث <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">الانصهار</span> (صلب ← سائل) و<span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">التبخر</span> (سائل ← غاز). وبالتبريد (فقد طاقة حرارية) يحدث <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">التكثف</span> (غاز ← سائل) و<span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">التجمد</span> (سائل ← صلب).'
                    },
                    {
                        heading: '2. الفرق بين المخلوط والمركب',
                        body: '<span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">المخلوط</span> يتكون من مادتين أو أكثر دون اتحاد كيميائي ويمكن فصل مكوناته بسهولة (مثل سلطة الخضروات أو الماء والملح بالتبخير). أما <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">المركب</span> فتتحد فيه المواد كيميائياً لتكوّن مادة جديدة تماماً (مثل صدأ الحديد أو الماء).'
                    },
                    {
                        heading: '3. التغير الفيزيائي والتغير الكيميائي',
                        body: '<span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">التغير الفيزيائي</span> يغير الشكل أو الحالة فقط دون إنتاج مادة جديدة (مثل تقطيع الورق وانصهار الثلج). أما <span class="text-rose-600 font-black bg-rose-50 px-1.5 rounded">التغير الكيميائي</span> فينتج عنه مادة جديدة بخصائص مختلفة (مثل احتراق الخشب وخبز العجين).'
                    }
                ],
                funFact: 'يمكن فصل الملح الذائب في الماء عن طريق عملية «التبخير»، حيث يتبخر الماء ويبقى الملح في الإناء!',
                quickCheck: [
                    {
                        q: 'تحول بخار الماء إلى قطرات ماء سائل عند ملامسة سطح بارد يُسمى:',
                        options: ['الانصهار', 'التكثف', 'التجمد'],
                        correct: 1
                    },
                    {
                        q: 'أي مما يلي يُعد تغيراً كيميائياً ينتج عنه مادة جديدة؟',
                        options: ['صدأ الحديد', 'ذوبان السكر في الماء', 'تقطيع الورق'],
                        correct: 0
                    }
                ]
            }
        ];

        let activeFilter = 'all';
        let activeLessonId = null;
        let lessonCheckAnswers = {};

        function renderLessonsGrid() {
            const grid = document.getElementById('lessons-grid');
            const filtered = activeFilter === 'all' ? lessonsData : lessonsData.filter(l => l.unit === activeFilter);

            grid.innerHTML = filtered.map(lesson => {
                const isDone = appState.completedLessons.includes(lesson.id);
                return `
                    <article class="bg-white rounded-3xl border-2 ${lesson.colorScheme.border} shadow-md hover:shadow-xl transition-all duration-300 hover:-translate-y-1 flex flex-col overflow-hidden">
                        <div class="bg-gradient-to-l ${lesson.colorScheme.bg} p-5 text-white flex items-center justify-between">
                            <span class="text-4xl bg-white/20 w-14 h-14 rounded-2xl flex items-center justify-center backdrop-blur-sm">${lesson.icon}</span>
                            ${isDone
                                ? '<span class="px-3 py-1 rounded-full bg-white text-emerald-700 font-black text-xs shadow">✅ مكتمل</span>'
                                : '<span class="px-3 py-1 rounded-full bg-white/25 text-white font-extrabold text-xs">الدرس ' + lesson.id + '</span>'
                            }
                        </div>
                        <div class="p-5 flex-1 flex flex-col">
                            <span class="inline-block self-start px-3 py-1 rounded-full text-xs font-extrabold ${lesson.colorScheme.pill} mb-3">
                                ${lesson.unitLabel}
                            </span>
                            <h3 class="text-lg sm:text-xl font-black text-slate-900 mb-2 leading-snug">${lesson.title}</h3>
                            <p class="text-sm text-slate-600 font-medium mb-5 flex-1">${lesson.subtitle}</p>
                            <button onclick="openLessonModal(${lesson.id})"
                                class="btn-cheerful w-full py-3 rounded-2xl text-white font-extrabold text-sm ${lesson.colorScheme.btn} shadow-md flex items-center justify-center gap-2">
                                <span>${isDone ? 'مراجعة الدرس' : 'ابدأ الدرس'}</span>
                                <span>📖</span>
                            </button>
                        </div>
                    </article>
                `;
            }).join('');
        }

        function filterLessons(unit) {
            playSound('click');
            activeFilter = unit;
            document.querySelectorAll('.lesson-filter-btn').forEach(btn => {
                btn.className = 'lesson-filter-btn btn-cheerful px-5 py-2.5 rounded-2xl font-extrabold text-sm bg-slate-100 text-slate-700 border-2 border-slate-200 hover:bg-slate-200';
            });
            const activeBtn = document.getElementById(`filter-${unit}`);
            if (activeBtn) {
                activeBtn.className = 'lesson-filter-btn btn-cheerful px-5 py-2.5 rounded-2xl font-extrabold text-sm bg-sky-600 text-white shadow-md shadow-sky-200 border-2 border-sky-600';
            }
            renderLessonsGrid();
        }

        function openLessonModal(lessonId) {
            playSound('click');
            const lesson = lessonsData.find(l => l.id === lessonId);
            if (!lesson) return;
            activeLessonId = lessonId;
            lessonCheckAnswers = {};

            document.getElementById('modal-header-bg').className = `px-5 sm:px-7 py-4 bg-gradient-to-l ${lesson.colorScheme.bg} text-white flex items-center justify-between gap-3 shrink-0`;
            document.getElementById('modal-unit-badge').textContent = lesson.unitLabel;
            document.getElementById('modal-lesson-title').textContent = `${lesson.icon} ${lesson.title}`;
            document.getElementById('modal-lesson-svg').innerHTML = lesson.svg;
            document.getElementById('modal-fun-fact').textContent = lesson.funFact;

            document.getElementById('modal-lesson-content').innerHTML = lesson.sections.map(sec => `
                <div class="bg-slate-50 rounded-2xl p-4 sm:p-5 border border-slate-200/80">
                    <h4 class="text-base sm:text-lg font-black text-sky-700 mb-2">${sec.heading}</h4>
                    <p class="text-sm sm:text-base text-slate-700 font-semibold leading-loose">${sec.body}</p>
                </div>
            `).join('');

            const isAlreadyDone = appState.completedLessons.includes(lessonId);
            const statusPill = document.getElementById('modal-check-status');
            statusPill.textContent = isAlreadyDone ? '✅ هذا الدرس مكتمل!' : 'أجب عن السؤالين لإكمال الدرس';
            statusPill.className = isAlreadyDone
                ? 'text-xs font-black px-3 py-1 rounded-full bg-emerald-600 text-white'
                : 'text-xs font-black px-3 py-1 rounded-full bg-white text-emerald-700 border border-emerald-200';

            renderLessonQuickCheck(lesson);

            const modal = document.getElementById('lesson-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            document.body.style.overflow = 'hidden';
        }

        function renderLessonQuickCheck(lesson) {
            const container = document.getElementById('modal-quick-check');
            container.innerHTML = lesson.quickCheck.map((item, qIdx) => `
                <div class="bg-white rounded-2xl p-4 border border-emerald-200">
                    <p class="font-black text-slate-800 text-sm sm:text-base mb-3">${qIdx + 1}) ${item.q}</p>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
                        ${item.options.map((opt, optIdx) => `
                            <button onclick="answerLessonCheck(${lesson.id}, ${qIdx}, ${optIdx})" id="lc-${qIdx}-${optIdx}"
                                class="btn-cheerful px-3.5 py-2.5 rounded-xl border-2 border-slate-200 bg-slate-50 hover:bg-sky-50 hover:border-sky-300 font-bold text-sm text-slate-800 text-center">
                                ${opt}
                            </button>
                        `).join('')}
                    </div>
                </div>
            `).join('');
        }

        function answerLessonCheck(lessonId, qIdx, optIdx) {
            const lesson = lessonsData.find(l => l.id === lessonId);
            if (!lesson) return;
            const correctIdx = lesson.quickCheck[qIdx].correct;
            const btn = document.getElementById(`lc-${qIdx}-${optIdx}`);

            // Reset styling on sibling buttons in this question
            lesson.quickCheck[qIdx].options.forEach((_, idx) => {
                const el = document.getElementById(`lc-${qIdx}-${idx}`);
                el.className = 'btn-cheerful px-3.5 py-2.5 rounded-xl border-2 border-slate-200 bg-slate-50 font-bold text-sm text-slate-800 text-center';
            });

            if (optIdx === correctIdx) {
                playSound('correct');
                btn.className = 'btn-cheerful px-3.5 py-2.5 rounded-xl border-2 border-emerald-500 bg-emerald-100 text-emerald-900 font-black text-sm text-center';
                lessonCheckAnswers[qIdx] = true;

                // Check if both questions answered correctly
                if (lessonCheckAnswers[0] && lessonCheckAnswers[1]) {
                    const statusPill = document.getElementById('modal-check-status');
                    statusPill.textContent = '🎉 ممتاز! تم إكمال الدرس بنجاح';
                    statusPill.className = 'text-xs font-black px-3 py-1 rounded-full bg-emerald-600 text-white';

                    if (!appState.completedLessons.includes(lessonId)) {
                        appState.completedLessons.push(lessonId);
                        appState.stars += 20;
                        playSound('fanfare');
                        launchConfetti(60);
                        showToast(`🌟 أحسنت! ربحت +20 نجمة لإكمال درس "${lesson.title}"`, 'emerald');
                        checkAndUnlockBadges();
                        saveState();
                        renderLessonsGrid();
                    }
                }
            } else {
                playSound('wrong');
                btn.className = 'btn-cheerful px-3.5 py-2.5 rounded-xl border-2 border-rose-400 bg-rose-100 text-rose-800 font-black text-sm text-center';
                lessonCheckAnswers[qIdx] = false;
                showToast('💡 حاول مرة أخرى يا بطل! راجع الشرح بالأعلى.', 'rose');
            }
        }

        function closeLessonModal() {
            playSound('click');
            const modal = document.getElementById('lesson-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            document.body.style.overflow = '';
        }

        /* =========================================================================
           4. INTERACTIVE SCIENCE LAB (3 EXPERIMENTS)
        ========================================================================= */
        function switchLabTab(tabName) {
            playSound('click');
            document.querySelectorAll('.lab-panel').forEach(p => p.classList.add('hidden'));
            document.getElementById(`lab-panel-${tabName}`).classList.remove('hidden');

            const tabColors = {
                states: 'bg-sky-600 text-white shadow-lg shadow-sky-200',
                photosynthesis: 'bg-emerald-600 text-white shadow-lg shadow-emerald-200',
                foodchain: 'bg-orange-500 text-white shadow-lg shadow-orange-200'
            };

            ['states', 'photosynthesis', 'foodchain'].forEach(t => {
                const btn = document.getElementById(`lab-tab-${t}`);
                btn.className = t === tabName
                    ? `lab-tab-btn btn-cheerful px-5 py-3.5 rounded-2xl font-extrabold text-sm sm:text-base flex items-center gap-2 ${tabColors[t]}`
                    : 'lab-tab-btn btn-cheerful px-5 py-3.5 rounded-2xl font-extrabold text-sm sm:text-base bg-white text-slate-700 border-2 border-slate-200 hover:border-sky-300 flex items-center gap-2';
            });

            if (tabName === 'states') {
                resizeMatterCanvas();
            }
        }

        function markExperimentComplete(expId, label) {
            if (!appState.completedExperiments.includes(expId)) {
                appState.completedExperiments.push(expId);
                appState.stars += 25;
                playSound('fanfare');
                launchConfetti(65);
                showToast(`🧪 رائع! أكملت "${label}" وربحت +25 نجمة ⭐`, 'emerald');
                checkAndUnlockBadges();
                saveState();
            }
        }

        /* ----- EXPERIMENT 1: STATES OF MATTER CANVAS SIMULATOR ----- */
        const matterCanvas = document.getElementById('matter-canvas');
        const matterCtx = matterCanvas.getContext('2d');
        const PARTICLE_COUNT = 36;
        let currentTemp = 25;
        let previousState = 'liquid';
        let transitionTimer = null;
        let exploredStates = { solid: false, liquid: true, gas: false };
        let particles = [];

        function resizeMatterCanvas() {
            const wrapper = document.getElementById('matter-canvas-wrapper');
            if (!wrapper) return;
            const rect = wrapper.getBoundingClientRect();
            if (rect.width > 0 && rect.height > 0) {
                matterCanvas.width = rect.width;
                matterCanvas.height = rect.height;
                if (particles.length === 0) initMatterParticles();
            }
        }

        function initMatterParticles() {
            particles = [];
            const cols = 6;
            const rows = 6;
            for (let i = 0; i < PARTICLE_COUNT; i++) {
                const col = i % cols;
                const row = Math.floor(i / cols);
                particles.push({
                    x: 60 + col * 36,
                    y: 60 + row * 28,
                    vx: (Math.random() - 0.5) * 2.5,
                    vy: (Math.random() - 0.5) * 2.5,
                    col,
                    row,
                    radius: 10,
                    phase: Math.random() * Math.PI * 2
                });
            }
        }

        function getMatterState(temp) {
            if (temp < 0) return 'solid';
            if (temp < 100) return 'liquid';
            return 'gas';
        }

        function setTemperature(val) {
            playSound('click');
            document.getElementById('temp-slider').value = val;
            handleTemperatureChange(val);
        }

        function handleTemperatureChange(tempVal) {
            const newTemp = parseInt(tempVal, 10);
            const newState = getMatterState(newTemp);
            const oldState = previousState;

            currentTemp = newTemp;
            document.getElementById('temp-label-value').textContent = `${newTemp} °C`;
            document.getElementById('temp-display-badge').textContent = `${newTemp}°C`;

            // Detect phase transition names
            if (oldState !== newState) {
                let transText = '';
                if (oldState === 'solid' && newState === 'liquid') transText = '🔥 عملية انصهار (صلب ← سائل)';
                else if (oldState === 'liquid' && newState === 'solid') transText = '❄️ عملية تجمد (سائل ← صلب)';
                else if (oldState === 'liquid' && newState === 'gas') transText = '💨 عملية تبخر (سائل ← غاز)';
                else if (oldState === 'gas' && newState === 'liquid') transText = '💧 عملية تكثف (غاز ← سائل)';
                else if (oldState === 'solid' && newState === 'gas') transText = '⚡ تسخين سريع إلى غاز!';
                else if (oldState === 'gas' && newState === 'solid') transText = '❄️ تبريد سريع إلى ثلج!';

                if (transText) {
                    const badge = document.getElementById('transition-badge');
                    badge.textContent = transText;
                    badge.classList.remove('hidden');
                    clearTimeout(transitionTimer);
                    transitionTimer = setTimeout(() => badge.classList.add('hidden'), 2600);
                }

                // Kick gas velocities when transitioning to gas
                if (newState === 'gas') {
                    particles.forEach(p => {
                        p.vx = (Math.random() - 0.5) * 9;
                        p.vy = (Math.random() - 0.5) * 9;
                    });
                }
            }

            previousState = newState;

            // Update state badge & explanation
            const stateBadge = document.getElementById('matter-state-badge');
            const explanation = document.getElementById('matter-explanation');

            if (newState === 'solid') {
                stateBadge.textContent = '🧊 حالة صلبة (ثلج)';
                stateBadge.className = 'px-4 py-1.5 rounded-full text-sm font-black bg-cyan-100 text-cyan-900 border border-cyan-300';
                explanation.innerHTML = 'في الحالة <span class="text-cyan-700 font-black">الصلبة</span> (أقل من 0°C)، تكون الجسيمات متقاربة جداً ومرتبة في نمط منتظم وتهتز في مواضعها فقط، وطاقتها الحرارية منخفضة؛ لذلك يحتفظ الثلج بشكل وحجم ثابتين.';
            } else if (newState === 'liquid') {
                stateBadge.textContent = '💧 حالة سائلة (ماء)';
                stateBadge.className = 'px-4 py-1.5 rounded-full text-sm font-black bg-sky-100 text-sky-900 border border-sky-300';
                explanation.innerHTML = 'في الحالة <span class="text-sky-700 font-black">السائلة</span> (من 0°C إلى 99°C)، تكتسب الجسيمات طاقة أكبر فتتباعد قليلاً وتنزلق فوق بعضها في قاع الإناء؛ لذلك يأخذ الماء شكل الإناء الذي يوضع فيه.';
            } else {
                stateBadge.textContent = '💨 حالة غازية (بخار ماء)';
                stateBadge.className = 'px-4 py-1.5 rounded-full text-sm font-black bg-orange-100 text-orange-900 border border-orange-300';
                explanation.innerHTML = 'في الحالة <span class="text-orange-700 font-black">الغازية</span> (100°C فأكثر)، تمتلك الجسيمات طاقة حركية عالية جداً، فتتباعد وتتحرك بسرعة وحرية تامة لتملأ كامل الإناء وتتصادم مع جدرانه!';
            }

            // Track explored states for star reward
            exploredStates[newState] = true;
            updateExploredStateChips();
        }

        function updateExploredStateChips() {
            const labels = { solid: '🧊 صلبة', liquid: '💧 سائلة', gas: '💨 غازية' };
            ['solid', 'liquid', 'gas'].forEach(st => {
                const el = document.getElementById(`explored-${st}`);
                if (exploredStates[st]) {
                    el.textContent = `${labels[st]} ✅`;
                    el.className = 'px-2.5 py-1 rounded-lg bg-emerald-100 text-emerald-700';
                }
            });
            if (exploredStates.solid && exploredStates.liquid && exploredStates.gas) {
                markExperimentComplete('states', 'محاكي حالات المادة');
            }
        }

        function animateMatterCanvas() {
            const w = matterCanvas.width;
            const h = matterCanvas.height;
            if (w > 0 && h > 0) {
                const state = getMatterState(currentTemp);

                // Background tint according to temperature
                const grad = matterCtx.createLinearGradient(0, 0, 0, h);
                if (state === 'solid') {
                    grad.addColorStop(0, '#0C4A6E');
                    grad.addColorStop(1, '#164E63');
                } else if (state === 'liquid') {
                    grad.addColorStop(0, '#0F172A');
                    grad.addColorStop(1, '#075985');
                } else {
                    grad.addColorStop(0, '#1E1B4B');
                    grad.addColorStop(1, '#7C2D12');
                }
                matterCtx.fillStyle = grad;
                matterCtx.fillRect(0, 0, w, h);

                const cols = 6;
                const rows = 6;
                const spacing = Math.min(w, h) * 0.095;
                const latticeW = (cols - 1) * spacing;
                const latticeH = (rows - 1) * spacing;
                const originX = (w - latticeW) / 2;
                const originY = h - latticeH - 28;
                const time = performance.now() * 0.015;

                // Update positions & draw particles
                for (let i = 0; i < particles.length; i++) {
                    const p = particles[i];
                    const r = Math.max(7, Math.min(11, w * 0.02));
                    p.radius = r;

                    if (state === 'solid') {
                        const targetX = originX + p.col * spacing;
                        const targetY = originY + p.row * spacing;
                        const vib = 0.9 + ((currentTemp + 20) / 20) * 1.4;
                        p.x += (targetX - p.x) * 0.14 + Math.sin(time + p.phase) * vib * 0.45;
                        p.y += (targetY - p.y) * 0.14 + Math.cos(time * 1.2 + p.phase) * vib * 0.45;
                    } else if (state === 'liquid') {
                        const speedFactor = 0.8 + (currentTemp / 100) * 1.6;
                        p.vy += 0.18; // soft gravity
                        p.vx += (Math.random() - 0.5) * 0.35 * speedFactor;
                        p.vx *= 0.96;
                        p.vy *= 0.96;
                        p.x += p.vx * speedFactor;
                        p.y += p.vy * speedFactor;

                        // Keep liquid mostly in lower 62% of container
                        const liquidCeiling = h * 0.36;
                        if (p.y < liquidCeiling) { p.y = liquidCeiling; p.vy = Math.abs(p.vy) * 0.5; }
                        if (p.y > h - r - 6) { p.y = h - r - 6; p.vy *= -0.55; }
                        if (p.x < r + 8) { p.x = r + 8; p.vx *= -0.7; }
                        if (p.x > w - r - 8) { p.x = w - r - 8; p.vx *= -0.7; }
                    } else {
                        // Gas: fast free energetic movement across entire container
                        const gasBoost = 1 + ((currentTemp - 100) / 20) * 0.55;
                        if (Math.hypot(p.vx, p.vy) < 3.2) {
                            p.vx = (Math.random() - 0.5) * 7.5;
                            p.vy = (Math.random() - 0.5) * 7.5;
                        }
                        p.x += p.vx * gasBoost;
                        p.y += p.vy * gasBoost;

                        if (p.x < r + 4) { p.x = r + 4; p.vx = Math.abs(p.vx); }
                        if (p.x > w - r - 4) { p.x = w - r - 4; p.vx = -Math.abs(p.vx); }
                        if (p.y < r + 4) { p.y = r + 4; p.vy = Math.abs(p.vy); }
                        if (p.y > h - r - 4) { p.y = h - r - 4; p.vy = -Math.abs(p.vy); }
                    }
                }

                // Simple elastic separation for liquid & gas particles
                if (state !== 'solid') {
                    for (let i = 0; i < particles.length; i++) {
                        for (let j = i + 1; j < particles.length; j++) {
                            const a = particles[i];
                            const b = particles[j];
                            const dx = b.x - a.x;
                            const dy = b.y - a.y;
                            const dist = Math.hypot(dx, dy);
                            const minDist = a.radius + b.radius + (state === 'liquid' ? 4 : 2);
                            if (dist > 0 && dist < minDist) {
                                const overlap = (minDist - dist) * 0.5;
                                const nx = dx / dist;
                                const ny = dy / dist;
                                a.x -= nx * overlap;
                                a.y -= ny * overlap;
                                b.x += nx * overlap;
                                b.y += ny * overlap;
                            }
                        }
                    }
                }

                // Draw lattice bonds in solid state
                if (state === 'solid') {
                    matterCtx.strokeStyle = 'rgba(125, 211, 252, 0.35)';
                    matterCtx.lineWidth = 2;
                    for (let i = 0; i < particles.length; i++) {
                        const a = particles[i];
                        if (a.col < cols - 1) {
                            const right = particles[i + 1];
                            matterCtx.beginPath();
                            matterCtx.moveTo(a.x, a.y);
                            matterCtx.lineTo(right.x, right.y);
                            matterCtx.stroke();
                        }
                        if (a.row < rows - 1) {
                            const down = particles[i + cols];
                            matterCtx.beginPath();
                            matterCtx.moveTo(a.x, a.y);
                            matterCtx.lineTo(down.x, down.y);
                            matterCtx.stroke();
                        }
                    }
                }

                // Draw glowing spheres
                for (let i = 0; i < particles.length; i++) {
                    const p = particles[i];
                    matterCtx.beginPath();
                    matterCtx.arc(p.x, p.y, p.radius, 0, Math.PI * 2);
                    const sphereGrad = matterCtx.createRadialGradient(p.x - 3, p.y - 3, 1, p.x, p.y, p.radius);
                    if (state === 'solid') {
                        sphereGrad.addColorStop(0, '#E0F2FE');
                        sphereGrad.addColorStop(1, '#38BDF8');
                    } else if (state === 'liquid') {
                        sphereGrad.addColorStop(0, '#A7F3D0');
                        sphereGrad.addColorStop(1, '#0EA5E9');
                    } else {
                        sphereGrad.addColorStop(0, '#FEF08A');
                        sphereGrad.addColorStop(1, '#F97316');
                    }
                    matterCtx.fillStyle = sphereGrad;
                    matterCtx.fill();
                }
            }
            requestAnimationFrame(animateMatterCanvas);
        }

        /* ----- EXPERIMENT 2: INTERACTIVE PHOTOSYNTHESIS LAB ----- */
        let photoState = { sun: true, water: true, co2: false };

        function togglePhotoFactor(factor) {
            playSound('click');
            photoState[factor] = !photoState[factor];
            updatePhotosynthesisLab();
        }

        function updatePhotosynthesisLab() {
            const { sun, water, co2 } = photoState;
            const allOn = sun && water && co2;

            // Update toggle buttons UI
            const configs = [
                { key: 'sun', onClass: 'border-amber-300 bg-amber-50', pillOn: 'bg-amber-400 text-slate-900' },
                { key: 'water', onClass: 'border-sky-300 bg-sky-50', pillOn: 'bg-sky-500 text-white' },
                { key: 'co2', onClass: 'border-indigo-300 bg-indigo-50', pillOn: 'bg-indigo-600 text-white' }
            ];

            configs.forEach(c => {
                const isOn = photoState[c.key];
                const btn = document.getElementById(`btn-photo-${c.key}`);
                const status = document.getElementById(`status-photo-${c.key}`);
                btn.className = `btn-cheerful flex items-center justify-between p-4 rounded-2xl border-2 text-right ${isOn ? c.onClass : 'border-slate-200 bg-slate-50 opacity-80'}`;
                status.textContent = isOn ? 'مُفعّل ✅' : 'مُتوقف ❌';
                status.className = `px-3.5 py-1 rounded-full text-xs font-black ${isOn ? c.pillOn : 'bg-slate-300 text-slate-700'}`;
            });

            // Update Animated SVG elements
            document.getElementById('svg-sun-group').style.opacity = sun ? '1' : '0.12';
            document.getElementById('svg-water-group').style.opacity = water ? '1' : '0.12';
            document.getElementById('svg-co2-group').style.opacity = co2 ? '1' : '0.12';
            document.getElementById('svg-outputs-group').style.opacity = allOn ? '1' : '0';

            const plantBody = document.getElementById('svg-plant-body');
            const flowerMouth = document.getElementById('flower-mouth');
            const feedbackBox = document.getElementById('photo-feedback-box');

            if (allOn) {
                plantBody.style.transform = 'rotate(0deg) scale(1.03)';
                plantBody.style.filter = 'saturate(1.2)';
                flowerMouth.setAttribute('d', 'M254 116 Q260 124 266 116'); // happy smile
                feedbackBox.className = 'p-4 rounded-2xl border-2 border-emerald-300 bg-emerald-50 text-sm sm:text-base font-black text-emerald-900 leading-relaxed';
                feedbackBox.innerHTML = '🎉 نجحت عملية البناء الضوئي! ينمو النبات بنشاط ويُنتج <span class="text-sky-700">غاز الأكسجين (O₂)</span> و<span class="text-amber-700">سكر الجلوكوز</span> كمصدر للطاقة!';
                markExperimentComplete('photosynthesis', 'مختبر البناء الضوئي');
            } else {
                plantBody.style.transform = 'rotate(9deg) scale(0.95)';
                plantBody.style.filter = 'saturate(0.65)';
                flowerMouth.setAttribute('d', 'M254 121 Q260 115 266 121'); // sad curve
                const missing = [];
                if (!sun) missing.push('ضوء الشمس (مصدر الطاقة)');
                if (!water) missing.push('الماء والأملاح');
                if (!co2) missing.push('غاز ثاني أكسيد الكربون (CO₂)');

                feedbackBox.className = 'p-4 rounded-2xl border-2 border-orange-200 bg-orange-50 text-sm font-bold text-orange-900 leading-relaxed';
                feedbackBox.innerHTML = `⚠️ عملية البناء الضوئي متوقفة! النبات يذبل لأنه يفتقد إلى: <span class="text-rose-700 font-black">${missing.join(' و ')}</span>.`;
            }
        }

        /* ----- EXPERIMENT 3: INTERACTIVE FOOD CHAIN BUILDER ----- */
        const foodChainCorrectOrder = [
            { id: 'sun', name: 'الشمس', role: 'مصدر الطاقة', emoji: '☀️', color: 'bg-amber-50 border-amber-300 text-amber-900' },
            { id: 'plant', name: 'نبات أخضر', role: 'كائن منتج', emoji: '🌿', color: 'bg-emerald-50 border-emerald-300 text-emerald-900' },
            { id: 'grasshopper', name: 'جرادة', role: 'مستهلك أولي', emoji: '🦗', color: 'bg-lime-50 border-lime-300 text-lime-900' },
            { id: 'snake', name: 'ثعبان', role: 'مستهلك ثانوي', emoji: '🐍', color: 'bg-sky-50 border-sky-300 text-sky-900' },
            { id: 'hawk', name: 'صقر', role: 'مستهلك ثالث', emoji: '🦅', color: 'bg-orange-50 border-orange-300 text-orange-900' },
            { id: 'fungi', name: 'فطريات', role: 'كائنات محللة', emoji: '🍄', color: 'bg-purple-50 border-purple-300 text-purple-900' }
        ];

        let foodChainSlots = [null, null, null, null, null, null];
        let foodChainBankItems = [];
        let foodChainVerified = false;

        function initFoodChain() {
            foodChainSlots = [null, null, null, null, null, null];
            foodChainVerified = false;
            // Deterministic playful shuffle
            foodChainBankItems = [...foodChainCorrectOrder].sort(() => Math.random() - 0.5);
            document.getElementById('foodchain-feedback').classList.add('hidden');
            renderFoodChainUI();
        }

        function renderFoodChainUI() {
            const slotsContainer = document.getElementById('foodchain-slots');
            const bankContainer = document.getElementById('foodchain-bank');
            const stepHints = ['1. مصدر الطاقة', '2. كائن منتج', '3. مستهلك أولي', '4. مستهلك ثانوي', '5. مستهلك ثالث', '6. كائن محلل'];

            slotsContainer.innerHTML = foodChainSlots.map((item, idx) => {
                if (item) {
                    return `
                        <button onclick="removeFromFoodChain(${idx})" title="اضغط لإزالة البطاقة"
                            class="relative btn-cheerful p-3.5 rounded-2xl border-2 ${item.color} shadow-sm text-center flex flex-col items-center justify-center min-h-[120px] ${foodChainVerified ? 'ring-4 ring-emerald-400 animate-pulse' : ''}">
                            <span class="text-xs font-extrabold opacity-75 mb-1">${stepHints[idx]}</span>
                            <span class="text-3xl mb-1">${item.emoji}</span>
                            <span class="font-black text-sm">${item.name}</span>
                            ${idx < 5 ? '<span class="hidden lg:flex absolute -left-3.5 top-1/2 -translate-y-1/2 z-10 w-6 h-6 rounded-full bg-orange-500 text-white text-xs font-black items-center justify-center shadow">⬅</span>' : ''}
                        </button>
                    `;
                }
                return `
                    <div class="relative p-3.5 rounded-2xl border-2 border-dashed border-slate-300 bg-slate-50 text-center flex flex-col items-center justify-center min-h-[120px]">
                        <span class="text-xs font-extrabold text-slate-400 mb-1">${stepHints[idx]}</span>
                        <span class="text-2xl opacity-30">❓</span>
                        ${idx < 5 ? '<span class="hidden lg:flex absolute -left-3.5 top-1/2 -translate-y-1/2 z-10 w-6 h-6 rounded-full bg-slate-300 text-white text-xs font-black items-center justify-center">⬅</span>' : ''}
                    </div>
                `;
            }).join('');

            const placedIds = foodChainSlots.filter(Boolean).map(i => i.id);
            bankContainer.innerHTML = foodChainBankItems.map(item => {
                const isPlaced = placedIds.includes(item.id);
                return `
                    <button onclick="placeInFoodChain('${item.id}')" ${isPlaced ? 'disabled' : ''}
                        class="btn-cheerful p-3 rounded-2xl border-2 text-center flex flex-col items-center justify-center transition ${isPlaced ? 'opacity-30 bg-slate-100 border-slate-200 cursor-not-allowed' : `${item.color} bg-white hover:scale-105 shadow-sm`}">
                        <span class="text-3xl mb-1">${item.emoji}</span>
                        <span class="font-black text-sm">${item.name}</span>
                        <span class="text-[11px] font-bold opacity-75">${item.role}</span>
                    </button>
                `;
            }).join('');
        }

        function placeInFoodChain(itemId) {
            const emptyIdx = foodChainSlots.indexOf(null);
            if (emptyIdx === -1) return;
            const item = foodChainCorrectOrder.find(i => i.id === itemId);
            if (!item) return;
            playSound('click');
            foodChainSlots[emptyIdx] = item;
            foodChainVerified = false;
            document.getElementById('foodchain-feedback').classList.add('hidden');
            renderFoodChainUI();
        }

        function removeFromFoodChain(slotIdx) {
            if (!foodChainSlots[slotIdx]) return;
            playSound('click');
            foodChainSlots[slotIdx] = null;
            foodChainVerified = false;
            document.getElementById('foodchain-feedback').classList.add('hidden');
            renderFoodChainUI();
        }

        function checkFoodChain() {
            const fb = document.getElementById('foodchain-feedback');
            fb.classList.remove('hidden');

            if (foodChainSlots.includes(null)) {
                playSound('wrong');
                fb.className = 'mb-5 p-4 rounded-2xl text-center font-extrabold text-sm sm:text-base bg-amber-100 text-amber-900 border-2 border-amber-300';
                fb.textContent = '⚠️ من فضلك أكمل جميع الخانات الست أولاً قبل التحقق!';
                return;
            }

            let wrongPositions = [];
            foodChainSlots.forEach((slot, idx) => {
                if (slot.id !== foodChainCorrectOrder[idx].id) wrongPositions.push(idx + 1);
            });

            if (wrongPositions.length === 0) {
                foodChainVerified = true;
                renderFoodChainUI();
                fb.className = 'mb-5 p-4 rounded-2xl text-center font-black text-sm sm:text-base bg-emerald-100 text-emerald-900 border-2 border-emerald-400';
                fb.textContent = '🎉 أحسنت يا عالم المستقبل! ترتيب انتقال الطاقة صحيح 100%: الشمس ← نبات ← جرادة ← ثعبان ← صقر ← فطريات!';
                markExperimentComplete('foodchain', 'بناء السلسلة الغذائية');
            } else {
                playSound('wrong');
                fb.className = 'mb-5 p-4 rounded-2xl text-center font-extrabold text-sm sm:text-base bg-rose-100 text-rose-900 border-2 border-rose-300';
                fb.textContent = `💡 هناك خطأ في الخانة رقم (${wrongPositions.join('، ')}). تذكر: تبدأ السلسلة بالشمس ثم الكائن المنتج ثم المستهلكات وتنتهي بالمحللات! اضغط على الخانة لتبديلها.`;
            }
        }

        function resetFoodChain() {
            playSound('click');
            initFoodChain();
        }

        /* =========================================================================
           5. SMART 10-QUESTION QUIZ & FAST PHYSICAL/CHEMICAL SORTING GAME
        ========================================================================= */
        const smartQuizQuestions = [
            {
                q: 'أي مما يلي ليس من الاحتياجات الأساسية لنمو جميع النباتات؟',
                options: ['الماء', 'ضوء الشمس', 'التربة', 'غاز ثاني أكسيد الكربون'],
                correct: 2,
                exp: 'التربة ليست احتياجاً أساسياً لجميع النباتات؛ فبعض النباتات تنمو في الماء أو فوق نباتات أخرى.'
            },
            {
                q: 'تقوم أوعية اللحاء في النبات بـ:',
                options: ['نقل الغذاء (الجلوكوز) من الأوراق لباقي أجزاء النبات', 'امتصاص الماء من التربة', 'إدخال ثاني أكسيد الكربون للأوراق', 'تثبيت النبات في الأرض'],
                correct: 0,
                exp: 'أوعية الخشب تنقل الماء للأعلى، بينما أوعية اللحاء تنقل الغذاء المصنوع في الأوراق إلى باقي أجزاء النبات.'
            },
            {
                q: 'تنتشر بذور جوز الهند غالباً عن طريق:',
                options: ['الرياح', 'الماء', 'فراء الحيوانات', 'الانفجار الذاتي'],
                correct: 1,
                exp: 'بذور جوز الهند مجوفة وخفيفة على سطح الماء، فتنتقل عبر تيارات المياه إلى شواطئ بعيدة.'
            },
            {
                q: 'صح أم خطأ: تعتبر الكائنات المحللة الحلقة الأخيرة التي تعيد العناصر الغذائية إلى التربة.',
                options: ['صحيح ✅', 'خطأ ❌'],
                correct: 0,
                exp: 'صحيح! تقوم الفطريات والبكتيريا بتحليل بقايا الكائنات الميتة وإعادة العناصر الغذائية للتربة لزيادة خصوبتها.'
            },
            {
                q: 'تقع محمية رأس محمد التي تشتهر بالشعاب المرجانية في:',
                options: ['جنوب سيناء', 'أسوان', 'الإسكندرية', 'الوادي الجديد'],
                correct: 0,
                exp: 'محمية رأس محمد تقع في جنوب سيناء وتُعد من أجمل المحميات البحرية في مصر والعالم.'
            },
            {
                q: 'أي حالات المادة تكون جسيماتها مترابطة جداً وتهتز في مواضعها؟',
                options: ['الحالة الصلبة', 'الحالة السائلة', 'الحالة الغازية', 'البخار'],
                correct: 0,
                exp: 'في المادة الصلبة تكون المسافات البينية صغيرة جداً وتهتز الجسيمات في مواضعها فقط.'
            },
            {
                q: 'لقياس كتلة قطعة من الفاكهة نستخدم:',
                options: ['المخبار المدرج', 'الميزان', 'شريط القياس', 'الترمومتر'],
                correct: 1,
                exp: 'الميزان هو الأداة العلمية المستخدمة لقياس كتلة المواد بوحدة الجرام أو الكيلوجرام.'
            },
            {
                q: 'عند تسخين قطعة من الثلج فوق درجة الصفر المئوي يحدث لها:',
                options: ['تجمد', 'تكثف', 'انصهار', 'ترسب'],
                correct: 2,
                exp: 'الانصهار هو تحول المادة من الحالة الصلبة إلى الحالة السائلة باكتساب الطاقة الحرارية.'
            },
            {
                q: 'صح أم خطأ: سلطة الخضروات تُعد مثالاً على المركب الكيميائي.',
                options: ['صحيح ✅', 'خطأ ❌'],
                correct: 1,
                exp: 'خطأ! سلطة الخضروات «مخلوط» لأن مكوناتها لا تتحد كيميائياً ويمكن فصلها بسهولة.'
            },
            {
                q: 'أي من التغيرات الآتية يُعد تغيراً كيميائياً؟',
                options: ['انصهار الزبدة', 'احتراق قطعة خشب', 'ذوبان الملح في الماء', 'تقطيع قطعة قماش'],
                correct: 1,
                exp: 'احتراق الخشب تغير كيميائي لأنه ينتج مواد جديدة تماماً (الرماد والدخان) ولا يمكن إرجاعه لخشب مرة أخرى.'
            }
        ];

        let quizIdx = 0;
        let quizScore = 0;
        let quizAnswered = false;

        function switchQuizMode(mode) {
            playSound('click');
            const isSmart = mode === 'smart';
            document.getElementById('quiz-panel-smart').classList.toggle('hidden', !isSmart);
            document.getElementById('quiz-panel-sorting').classList.toggle('hidden', isSmart);

            document.getElementById('quiz-mode-smart').className = isSmart
                ? 'btn-cheerful px-6 py-3.5 rounded-2xl font-black text-sm sm:text-base bg-purple-600 text-white shadow-lg shadow-purple-200'
                : 'btn-cheerful px-6 py-3.5 rounded-2xl font-black text-sm sm:text-base bg-white text-slate-700 border-2 border-slate-200 hover:border-purple-300';

            document.getElementById('quiz-mode-sorting').className = !isSmart
                ? 'btn-cheerful px-6 py-3.5 rounded-2xl font-black text-sm sm:text-base bg-orange-500 text-white shadow-lg shadow-orange-200'
                : 'btn-cheerful px-6 py-3.5 rounded-2xl font-black text-sm sm:text-base bg-white text-slate-700 border-2 border-slate-200 hover:border-orange-300';
        }

        function renderSmartQuizQuestion() {
            const item = smartQuizQuestions[quizIdx];
            quizAnswered = false;
            document.getElementById('quiz-q-counter').textContent = `السؤال ${quizIdx + 1} من ${smartQuizQuestions.length}`;
            document.getElementById('quiz-live-score').textContent = `النقاط: ${quizScore} ⭐`;
            document.getElementById('quiz-progress-fill').style.width = `${((quizIdx + 1) / smartQuizQuestions.length) * 100}%`;
            document.getElementById('quiz-question-text').textContent = item.q;
            document.getElementById('quiz-explanation-box').classList.add('hidden');
            document.getElementById('quiz-next-btn').classList.add('hidden');

            const container = document.getElementById('quiz-options-container');
            container.innerHTML = item.options.map((opt, idx) => `
                <button onclick="selectQuizOption(${idx})" id="q-opt-${idx}"
                    class="btn-cheerful p-4 rounded-2xl border-2 border-slate-200 bg-white hover:bg-purple-50 hover:border-purple-300 font-extrabold text-slate-800 text-right shadow-sm transition">
                    ${opt}
                </button>
            `).join('');
        }

        function selectQuizOption(selectedIdx) {
            if (quizAnswered) return;
            quizAnswered = true;
            const item = smartQuizQuestions[quizIdx];
            const isCorrect = selectedIdx === item.correct;
            const expBox = document.getElementById('quiz-explanation-box');

            item.options.forEach((_, idx) => {
                const btn = document.getElementById(`q-opt-${idx}`);
                btn.disabled = true;
                if (idx === item.correct) {
                    btn.className = 'p-4 rounded-2xl border-2 border-emerald-500 bg-emerald-100 text-emerald-900 font-black text-right';
                } else if (idx === selectedIdx && !isCorrect) {
                    btn.className = 'p-4 rounded-2xl border-2 border-rose-500 bg-rose-100 text-rose-900 font-black text-right';
                } else {
                    btn.className = 'p-4 rounded-2xl border-2 border-slate-100 bg-slate-50 text-slate-400 font-bold text-right';
                }
            });

            expBox.classList.remove('hidden');
            if (isCorrect) {
                quizScore++;
                playSound('correct');
                expBox.className = 'p-4 rounded-2xl mb-6 font-bold text-sm sm:text-base bg-emerald-50 border-2 border-emerald-200 text-emerald-900';
                expBox.innerHTML = `✅ إجابة صحيحة! ${item.exp}`;
            } else {
                playSound('wrong');
                expBox.className = 'p-4 rounded-2xl mb-6 font-bold text-sm sm:text-base bg-rose-50 border-2 border-rose-200 text-rose-900';
                expBox.innerHTML = `❌ ليست الإجابة الصحيحة. <span class="text-slate-800">${item.exp}</span>`;
            }

            document.getElementById('quiz-live-score').textContent = `النقاط: ${quizScore} ⭐`;
            const nextBtn = document.getElementById('quiz-next-btn');
            nextBtn.textContent = quizIdx === smartQuizQuestions.length - 1 ? 'عرض النتيجة والشهادة 🏆' : 'السؤال التالي ⬅️';
            nextBtn.classList.remove('hidden');
        }

        function nextQuizQuestion() {
            playSound('click');
            if (quizIdx < smartQuizQuestions.length - 1) {
                quizIdx++;
                renderSmartQuizQuestion();
            } else {
                finishSmartQuiz();
            }
        }

        function finishSmartQuiz() {
            document.getElementById('smart-quiz-body').classList.add('hidden');
            document.getElementById('smart-quiz-result').classList.remove('hidden');

            const pct = Math.round((quizScore / smartQuizQuestions.length) * 100);
            let rank = 'باحث مجتهد 🌟';
            if (pct >= 90) rank = 'عالم المستقبل العبقري! 🎓✨';
            else if (pct >= 70) rank = 'عالم متميز وبطل العلوم! 🏆';
            else if (pct >= 50) rank = 'مستكشف رائع، واصل التقدم! 🚀';

            document.getElementById('cert-rank-title').textContent = rank;
            document.getElementById('cert-score-summary').textContent = `حصلت على ${quizScore} من ${smartQuizQuestions.length} (${pct}%)`;

            const earnedStars = quizScore * 5;
            if (quizScore > appState.bestQuizScore) {
                appState.stars += earnedStars;
                appState.bestQuizScore = quizScore;
                showToast(`🏆 رائع! سجلت رقماً قياسياً جديداً وربحت +${earnedStars} نجمة!`, 'purple');
            } else {
                appState.stars += 10;
                showToast(`⭐ أحسنت في المراجعة! ربحت +10 نجوم إضافية`, 'sky');
            }

            if (pct >= 60) {
                playSound('fanfare');
                launchConfetti(95);
            }
            checkAndUnlockBadges();
            saveState();
        }

        function restartSmartQuiz() {
            playSound('click');
            quizIdx = 0;
            quizScore = 0;
            document.getElementById('smart-quiz-result').classList.add('hidden');
            document.getElementById('smart-quiz-body').classList.remove('hidden');
            renderSmartQuizQuestion();
        }

        /* ----- MODE 2: PHYSICAL VS CHEMICAL SORTING GAME ----- */
        const sortingCardsData = [
            { title: 'انصهار الشمع', emoji: '🕯️', type: 'physical', exp: 'تغير فيزيائي لأنه يتغير من صلب إلى سائل فقط ويعود صلباً عند التبريد.' },
            { title: 'صدأ الحديد', emoji: '⛓️', type: 'chemical', exp: 'تغير كيميائي لأن الحديد يتفاعل مع الأكسجين والماء مكوناً طبقة الصدأ الجديدة.' },
            { title: 'تقطيع الورق', emoji: '✂️', type: 'physical', exp: 'تغير فيزيائي لأنه يغير الشكل والحجم فقط وتظل المادة ورقاً.' },
            { title: 'احتراق الخشب', emoji: '🔥', type: 'chemical', exp: 'تغير كيميائي ينتج عنه رماد ودخان ولا يمكن استعادة الخشب.' },
            { title: 'ذوبان الملح في الماء', emoji: '🧂', type: 'physical', exp: 'تغير فيزيائي لأنه يمكن استعادة الملح مرة أخرى بتبخير الماء.' },
            { title: 'خبز العجين في الفرن', emoji: '🍞', type: 'chemical', exp: 'تغير كيميائي ينتج عنه خبز برائحة وطعم وتركيب جديد تماماً.' },
            { title: 'تجمد الماء إلى ثلج', emoji: '🧊', type: 'physical', exp: 'تغير فيزيائي لحالة المادة فقط (من سائل إلى صلب).' },
            { title: 'تعفن الفاكهة', emoji: '🍎', type: 'chemical', exp: 'تغير كيميائي يتغير فيه لون وطعم ورائحة الفاكهة وتظهر مواد جديدة.' }
        ];

        let sortIdx = 0;
        let sortScore = 0;
        let sortStreak = 0;
        let sortAnswered = false;

        function renderSortingCard() {
            const card = sortingCardsData[sortIdx];
            sortAnswered = false;
            document.getElementById('sorting-counter').textContent = `البطاقة ${sortIdx + 1} من ${sortingCardsData.length}`;
            document.getElementById('sorting-streak').textContent = `🔥 سلسلة: ${sortStreak}`;
            document.getElementById('sorting-score').textContent = `النقاط: ${sortScore}`;
            document.getElementById('sorting-card-emoji').textContent = card.emoji;
            document.getElementById('sorting-card-title').textContent = card.title;
            document.getElementById('sorting-feedback').classList.add('hidden');
            document.getElementById('sorting-next-btn').classList.add('hidden');
            document.getElementById('btn-sort-physical').disabled = false;
            document.getElementById('btn-sort-chemical').disabled = false;
        }

        function answerSorting(choice) {
            if (sortAnswered) return;
            sortAnswered = true;
            const card = sortingCardsData[sortIdx];
            const isCorrect = choice === card.type;
            const fb = document.getElementById('sorting-feedback');
            document.getElementById('btn-sort-physical').disabled = true;
            document.getElementById('btn-sort-chemical').disabled = true;

            fb.classList.remove('hidden');
            if (isCorrect) {
                sortScore++;
                sortStreak++;
                playSound('correct');
                fb.className = 'max-w-xl mx-auto p-4 rounded-2xl text-center font-extrabold text-sm sm:text-base mb-4 bg-emerald-100 text-emerald-900 border-2 border-emerald-300';
                fb.textContent = `✅ برافو! ${card.exp}`;
            } else {
                sortStreak = 0;
                playSound('wrong');
                fb.className = 'max-w-xl mx-auto p-4 rounded-2xl text-center font-extrabold text-sm sm:text-base mb-4 bg-rose-100 text-rose-900 border-2 border-rose-300';
                fb.textContent = `❌ انتبه! ${card.exp}`;
            }

            document.getElementById('sorting-streak').textContent = `🔥 سلسلة: ${sortStreak}`;
            document.getElementById('sorting-score').textContent = `النقاط: ${sortScore}`;

            const nextBtn = document.getElementById('sorting-next-btn');
            nextBtn.textContent = sortIdx === sortingCardsData.length - 1 ? 'عرض النتيجة النهائية 🎉' : 'البطاقة التالية ⬅️';
            nextBtn.classList.remove('hidden');
        }

        function nextSortingCard() {
            playSound('click');
            if (sortIdx < sortingCardsData.length - 1) {
                sortIdx++;
                renderSortingCard();
            } else {
                document.getElementById('sorting-game-body').classList.add('hidden');
                document.getElementById('sorting-game-result').classList.remove('hidden');
                document.getElementById('sorting-final-text').textContent = `صنّفت ${sortScore} من ${sortingCardsData.length} ظواهر علمية بشكل صحيح!`;

                const reward = sortScore * 4;
                if (sortScore > appState.sortingHighScore) {
                    appState.sortingHighScore = sortScore;
                    appState.stars += reward;
                    showToast(`⚡ مذهل! ربحت +${reward} نجمة في تحدي التصنيف!`, 'amber');
                }
                if (sortScore >= 6) {
                    playSound('fanfare');
                    launchConfetti(70);
                }
                checkAndUnlockBadges();
                saveState();
            }
        }

        function restartSortingGame() {
            playSound('click');
            sortIdx = 0;
            sortScore = 0;
            sortStreak = 0;
            document.getElementById('sorting-game-result').classList.add('hidden');
            document.getElementById('sorting-game-body').classList.remove('hidden');
            renderSortingCard();
        }

        /* =========================================================================
           6. ACHIEVEMENTS, BADGES & PROGRESS DASHBOARD
        ========================================================================= */
        const badgesConfig = [
            {
                id: 'plant_explorer',
                title: 'مستكشف النبات',
                icon: '🌱',
                desc: 'أكمل درس أو مختبر البناء الضوئي',
                gradient: 'from-emerald-400 to-green-600',
                check: (s) => s.completedLessons.includes(1) || s.completedExperiments.includes('photosynthesis')
            },
            {
                id: 'particle_expert',
                title: 'خبير الجسيمات',
                icon: '⚛️',
                desc: 'أكمل تجربة محاكي حالات المادة',
                gradient: 'from-sky-400 to-blue-600',
                check: (s) => s.completedExperiments.includes('states')
            },
            {
                id: 'lab_scientist',
                title: 'عالم المختبر',
                icon: '🔬',
                desc: 'أكمل التجارب التفاعلية الثلاث',
                gradient: 'from-cyan-400 to-teal-600',
                check: (s) => s.completedExperiments.length >= 3
            },
            {
                id: 'quiz_champion',
                title: 'بطل الاختبارات',
                icon: '🏆',
                desc: 'احصل على 8/10 في الاختبار الذكي',
                gradient: 'from-amber-400 to-orange-500',
                check: (s) => s.bestQuizScore >= 8
            },
            {
                id: 'grade5_star',
                title: 'نجم الصف الخامس',
                icon: '⭐',
                desc: 'اجمع 120 نجمة علمية أو أكثر',
                gradient: 'from-purple-500 to-pink-500',
                check: (s) => s.stars >= 120
            }
        ];

        function checkAndUnlockBadges() {
            badgesConfig.forEach(badge => {
                if (badge.check(appState) && !appState.unlockedBadges.includes(badge.id)) {
                    appState.unlockedBadges.push(badge.id);
                    showToast(`🏅 وسام جديد! حصلت على وسام "${badge.title}" ${badge.icon}`, 'purple');
                }
            });
        }

        function updateDashboardUI() {
            // Calculate overall progress across 6 lessons + 3 experiments + quiz passed (10 milestones)
            const completedMilestones =
                appState.completedLessons.length +
                appState.completedExperiments.length +
                (appState.bestQuizScore >= 6 ? 1 : 0);
            const pct = Math.min(100, Math.round((completedMilestones / 10) * 100));

            document.getElementById('header-stars').textContent = appState.stars;
            document.getElementById('header-progress-bar').style.width = `${pct}%`;
            document.getElementById('header-progress-text').textContent = `${pct}%`;
            document.getElementById('sound-toggle-btn').textContent = appState.soundEnabled ? '🔊' : '🔇';

            // Update Lab Completed Checkmarks
            ['states', 'photosynthesis', 'foodchain'].forEach(expId => {
                const badgeEl = document.getElementById(`lab-done-${expId}`);
                if (badgeEl) badgeEl.classList.toggle('hidden', !appState.completedExperiments.includes(expId));
            });

            // Update Achievement Stats
            document.getElementById('stat-total-stars').textContent = appState.stars;
            document.getElementById('stat-lessons-done').textContent = `${appState.completedLessons.length} / 6`;
            document.getElementById('stat-labs-done').textContent = `${appState.completedExperiments.length} / 3`;
            document.getElementById('stat-best-quiz').textContent = `${appState.bestQuizScore} / 10`;

            // Render Badges Grid
            const badgesGrid = document.getElementById('badges-grid');
            badgesGrid.innerHTML = badgesConfig.map(b => {
                const unlocked = appState.unlockedBadges.includes(b.id) || b.check(appState);
                return `
                    <div class="rounded-3xl p-5 border-2 text-center transition-all duration-300 ${unlocked ? 'bg-white border-amber-300 shadow-lg scale-[1.01]' : 'bg-slate-100/80 border-slate-200 opacity-70 grayscale'}">
                        <div class="w-16 h-16 mx-auto mb-3 rounded-2xl bg-gradient-to-br ${unlocked ? b.gradient : 'from-slate-300 to-slate-400'} flex items-center justify-center text-3xl shadow-md">
                            ${b.icon}
                        </div>
                        <h4 class="font-black text-slate-900 text-base mb-1">${b.title}</h4>
                        <p class="text-xs font-bold text-slate-500 mb-3">${b.desc}</p>
                        <span class="inline-block px-3 py-1 rounded-full text-xs font-black ${unlocked ? 'bg-emerald-100 text-emerald-700' : 'bg-slate-200 text-slate-500'}">
                            ${unlocked ? '✅ مفتوح' : '🔒 مقفل'}
                        </span>
                    </div>
                `;
            }).join('');
        }

        // Custom Reset Modal Handlers
        function openResetModal() {
            playSound('click');
            const m = document.getElementById('reset-modal');
            m.classList.remove('hidden');
            m.classList.add('flex');
        }
        function closeResetModal() {
            playSound('click');
            const m = document.getElementById('reset-modal');
            m.classList.add('hidden');
            m.classList.remove('flex');
        }
        function confirmResetProgress() {
            appState = { ...defaultState, soundEnabled: appState.soundEnabled };
            exploredStates = { solid: false, liquid: true, gas: false };
            ['solid', 'gas'].forEach(st => {
                const el = document.getElementById(`explored-${st}`);
                el.textContent = st === 'solid' ? '🧊 صلبة' : '💨 غازية';
                el.className = 'px-2.5 py-1 rounded-lg bg-slate-200 text-slate-500';
            });
            saveState();
            renderLessonsGrid();
            initFoodChain();
            restartSmartQuiz();
            restartSortingGame();
            closeResetModal();
            showToast('🔄 تم إعادة ضبط التقدم بنجاح، رحلة سعيدة جديدة!', 'sky');
        }

        // Mobile Navigation Menu Toggle
        function toggleMobileMenu() {
            playSound('click');
            document.getElementById('mobile-menu').classList.toggle('hidden');
        }
        function closeMobileMenu() {
            document.getElementById('mobile-menu').classList.add('hidden');
        }

        /* =========================================================================
           7. APPLICATION BOOTSTRAP ON WINDOW LOAD
        ========================================================================= */
        window.onload = function () {
            // Attach temperature slider listener
            const tempSlider = document.getElementById('temp-slider');
            tempSlider.addEventListener('input', (e) => handleTemperatureChange(e.target.value));

            // Close modals on backdrop click
            document.getElementById('lesson-modal').addEventListener('click', (e) => {
                if (e.target.id === 'lesson-modal') closeLessonModal();
            });
            document.getElementById('reset-modal').addEventListener('click', (e) => {
                if (e.target.id === 'reset-modal') closeResetModal();
            });

            // Initialize UI components
            resizeConfettiCanvas();
            resizeMatterCanvas();
            initMatterParticles();
            updatePhotosynthesisLab();
            initFoodChain();
            renderLessonsGrid();
            renderSmartQuizQuestion();
            renderSortingCard();
            checkAndUnlockBadges();
            updateDashboardUI();

            // Start states-of-matter particle simulation loop
            animateMatterCanvas();

            // Keep canvases responsive on resize
            window.addEventListener('resize', () => {
                resizeConfettiCanvas();
                resizeMatterCanvas();
            });
        };
    </script>
</body>
</html>
```
