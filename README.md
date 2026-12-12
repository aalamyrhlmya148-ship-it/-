```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>مؤسسة الوليد الإنسانية</title>
    <!-- استيراد خط تجوال العربي الأنيق من جوجل -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">
    <!-- استيراد مكتبة Tailwind CSS للتصميم العصري -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Tajawal', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            gold: '#C59B27',
                            goldLight: '#E5C158',
                            navy: '#0F2942',
                            navyLight: '#1B436B',
                            teal: '#008080',
                            bg: '#F8FAFC'
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-brand-bg text-slate-800 font-sans antialiased selection:bg-brand-gold selection:text-white overflow-x-hidden">

    <!-- ===================================================================== -->
    <!-- رأس التطبيق (Header)                                                  -->
    <!-- ===================================================================== -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-sm transition-all duration-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                
                <!-- الجهة اليمنى: شعار مؤسسة الوليد الإنسانية -->
                <a href="#" onclick="navigateTo('home')" class="flex items-center gap-3 group focus:outline-none">
                    <!-- أيقونة الشعار (SVG مخصص يعكس العطاء والانفتاح العالمي) -->
                    <div class="w-12 h-12 rounded-2xl bg-gradient-to-br from-brand-navy to-brand-navyLight flex items-center justify-center shadow-md group-hover:scale-105 transition-transform duration-300 border border-brand-gold/30">
                        <svg class="w-7 h-7 text-brand-gold" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                            <circle cx="12" cy="12" r="10"></circle>
                            <path d="M12 2a14.5 14.5 0 0 0 0 20 14.5 14.5 0 0 0 0-20"></path>
                            <path d="M2 12h20"></path>
                            <path d="M12 7c2.5 0 4.5 2 4.5 4.5 0 3.5-4.5 6.5-4.5 6.5s-4.5-3-4.5-6.5C7.5 9 9.5 7 12 7z" fill="currentColor" fill-opacity="0.2"></path>
                        </svg>
                    </div>
                    <!-- نص الشعار -->
                    <div class="flex flex-col">
                        <span class="text-lg sm:text-xl font-extrabold text-brand-navy tracking-tight leading-none">
                            مؤسسة الوليد الإنسانية
                        </span>
                        <span class="text-xs font-medium text-brand-gold tracking-wider mt-1">
                            ALWALEED PHILANTHROPIES
                        </span>
                    </div>
                </a>

                <!-- الجهة اليسرى: زر القائمة (ثلاث شرطات) -->
                <div class="flex items-center">
                    <button 
                        id="menu-toggle-btn" 
                        onclick="toggleSidebar()" 
                        aria-label="فتح القائمة الرئيسية"
                        class="p-3 rounded-xl text-brand-navy hover:bg-slate-100 active:bg-slate-200 focus:outline-none focus:ring-2 focus:ring-brand-gold transition-colors duration-200 flex flex-col justify-center items-center gap-1.5 w-12 h-12 shadow-sm border border-slate-200/60 bg-white">
                        <!-- الشرطات الثلاث بتصميم أنيق -->
                        <span class="w-6 h-0.5 bg-brand-navy rounded-full transition-all duration-300"></span>
                        <span class="w-6 h-0.5 bg-brand-gold rounded-full transition-all duration-300"></span>
                        <span class="w-6 h-0.5 bg-brand-navy rounded-full transition-all duration-300"></span>
                    </button>
                </div>

            </div>
        </div>
    </header>

    <!-- ===================================================================== -->
    <!-- القائمة الجانبية المنزلقة من اليسار (Sidebar Drawer)                 -->
    <!-- ===================================================================== -->
    <!-- خلفية معتمة عند فتح القائمة -->
    <div id="sidebar-backdrop" onclick="toggleSidebar()" class="fixed inset-0 bg-brand-navy/60 backdrop-blur-sm z-40 hidden opacity-0 transition-opacity duration-300"></div>

    <!-- جسم القائمة الجانبية -->
    <aside id="sidebar-drawer" class="fixed top-0 left-0 h-full w-80 max-w-[85vw] bg-white shadow-2xl z-50 transform -translate-x-full transition-transform duration-300 ease-in-out flex flex-col justify-between border-r border-slate-200">
        
        <div>
            <!-- رأس القائمة الجانبية -->
            <div class="flex items-center justify-between p-6 border-b border-slate-100 bg-slate-50/50">
                <span class="font-bold text-lg text-brand-navy">القائمة الرئيسية</span>
                <button onclick="toggleSidebar()" aria-label="إغلاق القائمة" class="p-2 rounded-xl text-slate-500 hover:text-brand-navy hover:bg-slate-200/70 transition-colors">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
                    </svg>
                </button>
            </div>

            <!-- روابط التنقل -->
            <nav class="p-4 space-y-2">
                <button onclick="navigateTo('home')" class="nav-item w-full flex items-center gap-3 px-4 py-3.5 rounded-xl text-right font-bold text-brand-navy bg-brand-gold/10 border border-brand-gold/20 transition-all">
                    <svg class="w-5 h-5 text-brand-gold" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path></svg>
                    <span>الرئيسية</span>
                </button>

                <button onclick="navigateTo('initiatives')" class="nav-item w-full flex items-center gap-3 px-4 py-3.5 rounded-xl text-right font-medium text-slate-700 hover:bg-slate-100 hover:text-brand-navy transition-all">
                    <svg class="w-5 h-5 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9m-9 9a9 9 0 019-9"></path></svg>
                    <span>مبادراتنا الإنسانية</span>
                </button>

                <button onclick="navigateTo('impact')" class="nav-item w-full flex items-center gap-3 px-4 py-3.5 rounded-xl text-right font-medium text-slate-700 hover:bg-slate-100 hover:text-brand-navy transition-all">
                    <svg class="w-5 h-5 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z"></path></svg>
                    <span>أثرنا حول العالم</span>
                </button>

                <button onclick="navigateTo('apply')" class="nav-item w-full flex items-center gap-3 px-4 py-3.5 rounded-xl text-right font-medium text-slate-700 hover:bg-slate-100 hover:text-brand-navy transition-all">
                    <svg class="w-5 h-5 text-slate-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"></path></svg>
                    <span>تقديم طلب دعم</span>
                </button>
            </nav>
        </div>

        <!-- تذييل القائمة الجانبية -->
        <div class="p-6 border-t border-slate-100 bg-slate-50">
            <div class="bg-brand-navy rounded-2xl p-4 text-white text-center shadow-md">
                <p class="text-sm font-medium text-slate-200 mb-2">معاً نصنع مستقبلاً أكثر إشراقاً</p>
                <span class="inline-block text-xs text-brand-gold font-bold">بلا حدود • لجميع البشر</span>
            </div>
        </div>
    </aside>

    <!-- ===================================================================== -->
    <!-- المحتوى الرئيسي للتطبيق (Main Content)                                -->
    <!-- ===================================================================== -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 sm:py-12">
        
        <!-- قسم الترحيب الرئيسي (Hero Section) -->
        <section id="section-home" class="space-y-12">
            <div class="relative rounded-3xl overflow-hidden bg-gradient-to-l from-brand-navy via-brand-navyLight to-brand-navy text-white shadow-xl border border-slate-700/50">
                <!-- زخرفة خلفية خفيفة -->
                <div class="absolute inset-0 opacity-10 pointer-events-none">
                    <svg class="w-full h-full" viewBox="0 0 100 100" preserveAspectRatio="none">
                        <circle cx="80" cy="20" r="40" fill="#C59B27" />
                        <circle cx="15" cy="85" r="30" fill="#FFFFFF" />
                    </svg>
                </div>

                <div class="relative z-10 px-6 py-12 sm:px-12 sm:py-16 lg:py-20 flex flex-col lg:flex-row items-center justify-between gap-10">
                    <div class="max-w-2xl text-center lg:text-right space-y-6">
                        <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white/10 border border-white/20 text-brand-goldLight text-sm font-medium">
                            <span class="w-2 h-2 rounded-full bg-brand-gold animate-pulse"></span>
                            <span>أكثر من 4 عقود من العطاء الإنساني</span>
                        </div>
                        <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold leading-tight">
                            نعمل لبناء عالم يسوده <span class="text-brand-gold">التسامح والتمكين</span> والتنمية المستدامة
                        </h1>
                        <p class="text-base sm:text-lg text-slate-200 leading-relaxed">
                            تلتزم مؤسسة الوليد الإنسانية بدعم المبادرات التي تساهم في تنمية المجتمعات، وتمكين المرأة والشباب، وإغاثة المنكوبين حول العالم دون تمييز.
                        </p>
                        <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                            <button onclick="navigateTo('initiatives')" class="px-7 py-3.5 rounded-xl bg-brand-gold hover:bg-brand-goldLight text-brand-navy font-bold shadow-lg shadow-brand-gold/20 transition-all transform hover:-translate-y-0.5">
                                استكشف المبادرات
                            </button>
                            <button onclick="navigateTo('apply')" class="px-7 py-3.5 rounded-xl bg-white/10 hover:bg-white/20 text-white font-semibold border border-white/25 transition-all">
                                قدم طلب مشروع
                            </button>
                        </div>
                    </div>

                    <!-- بطاقة إحصائية سريعة -->
                    <div class="w-full max-w-sm bg-white/10 backdrop-blur-md rounded-2xl p-6 border border-white/15 space-y-5">
                        <h3 class="text-lg font-bold text-brand-gold border-b border-white/10 pb-3">أبرز الأرقام والإنجازات</h3>
                        <div class="grid grid-cols-2 gap-4">
                            <div class="bg-brand-navy/50 p-4 rounded-xl border border-white/5">
                                <div class="text-2xl sm:text-3xl font-extrabold text-white">+190</div>
                                <div class="text-xs text-slate-300 mt-1">دولة حول العالم</div>
                            </div>
                            <div class="bg-brand-navy/50 p-4 rounded-xl border border-white/5">
                                <div class="text-2xl sm:text-3xl font-extrabold text-brand-gold">+1 مليار</div>
                                <div class="text-xs text-slate-300 mt-1">مستفيد ومستفيدة</div>
                            </div>
                            <div class="bg-brand-navy/50 p-4 rounded-xl border border-white/5 col-span-2">
                                <div class="text-2xl font-extrabold text-white">4 محاور رئيسية</div>
                                <div class="text-xs text-slate-300 mt-1">تنمية المجتمعات • التمكين • الإغاثة • التفاهم الثقافي</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- محاور العمل الأربعة (Pillars) -->
            <div id="section-initiatives" class="space-y-6 pt-4">
                <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4">
                    <div>
                        <h2 class="text-2xl sm:text-3xl font-extrabold text-brand-navy">محاور عمل المؤسسة</h2>
                        <p class="text-slate-600 mt-1">نركز جهودنا في أربعة مجالات حيوية لتحقيق أثر مستدام</p>
                    </div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
                    <!-- بطاقة 1 -->
                    <div class="bg-white rounded-2xl p-6 shadow-sm hover:shadow-md border border-slate-200/80 transition-all group">
                        <div class="w-12 h-12 rounded-xl bg-amber-50 text-brand-gold flex items-center justify-center mb-5 group-hover:scale-110 transition-transform">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                        </div>
                        <h3 class="text-lg font-bold text-brand-navy mb-2">التفاهم بين الثقافات</h3>
                        <p class="text-sm text-slate-600 leading-relaxed">بناء جسور التواصل والحوار الحضاري لتعزيز التعايش السلمي والاحترام المتبادل بين الشعوب.</p>
                    </div>

                    <!-- بطاقة 2 -->
                    <div class="bg-white rounded-2xl p-6 shadow-sm hover:shadow-md border border-slate-200/80 transition-all group">
                        <div class="w-12 h-12 rounded-xl bg-blue-50 text-brand-navy flex items-center justify-center mb-5 group-hover:scale-110 transition-transform">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4"></path></svg>
                        </div>
                        <h3 class="text-lg font-bold text-brand-navy mb-2">تنمية المجتمعات</h3>
                        <p class="text-sm text-slate-600 leading-relaxed">توفير المسكن الملائم، ودعم البنية التحتية، وتحسين جودة الحياة للفئات الأكثر احتياجاً.</p>
                    </div>

                    <!-- بطاقة 3 -->
                    <div class="bg-white rounded-2xl p-6 shadow-sm hover:shadow-md border border-slate-200/80 transition-all group">
                        <div class="w-12 h-12 rounded-xl bg-teal-50 text-brand-teal flex items-center justify-center mb-5 group-hover:scale-110 transition-transform">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z"></path></svg>
                        </div>
                        <h3 class="text-lg font-bold text-brand-navy mb-2">تمكين المرأة والشباب</h3>
                        <p class="text-sm text-slate-600 leading-relaxed">تطوير المهارات القيادية والاقتصادية وتوفير الفرص التعليمية لتمكين الأجيال الصاعدة.</p>
                    </div>

                    <!-- بطاقة 4 -->
                    <div class="bg-white rounded-2xl p-6 shadow-sm hover:shadow-md border border-slate-200/80 transition-all group">
                        <div class="w-12 h-12 rounded-xl bg-rose-50 text-rose-600 flex items-center justify-center mb-5 group-hover:scale-110 transition-transform">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"></path></svg>
                        </div>
                        <h3 class="text-lg font-bold text-brand-navy mb-2">الإغاثة في الكوارث</h3>
                        <p class="text-sm text-slate-600 leading-relaxed">الاستجابة السريعة والفعالة لتقديم المساعدات الإنسانية العاجلة للمتضررين من الأزمات.</p>
                    </div>
                </div>
            </div>

            <!-- نموذج تفاعلي لتقديم طلب دعم أو تواصل -->
            <div id="section-apply" class="bg-white rounded-3xl p-6 sm:p-10 shadow-sm border border-slate-200/80">
                <div class="max-w-2xl mx-auto">
                    <div class="text-center mb-8">
                        <h2 class="text-2xl font-extrabold text-brand-navy">بوابة المبادرات والطلبات</h2>
                        <p class="text-slate-600 mt-2 text-sm sm:text-base">أرسل مقترح مشروعك التنموي أو استفسارك وسيتواصل معك فريق المؤسسة</p>
                    </div>

                    <form id="support-form" onsubmit="handleFormSubmit(event)" class="space-y-5">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                            <div>
                                <label class="block text-sm font-bold text-slate-700 mb-1.5">الاسم الكامل / الجهة</label>
                                <input type="text" required placeholder="أدخل الاسم هنا" class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-brand-gold focus:ring-2 focus:ring-brand-gold/20 outline-none transition-all">
                            </div>
                            <div>
                                <label class="block text-sm font-bold text-slate-700 mb-1.5">البريد الإلكتروني</label>
                                <input type="email" required placeholder="example@domain.com" class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-brand-gold focus:ring-2 focus:ring-brand-gold/20 outline-none transition-all">
                            </div>
                        </div>

                        <div>
                            <label class="block text-sm font-bold text-slate-700 mb-1.5">محور المبادرة</label>
                            <select class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-brand-gold focus:ring-2 focus:ring-brand-gold/20 outline-none transition-all bg-white">
                                <option>تنمية المجتمعات</option>
                                <option>تمكين المرأة والشباب</option>
                                <option>التفاهم بين الثقافات</option>
                                <option>الإغاثة في الكوارث</option>
                            </select>
                        </div>

                        <div>
                            <label class="block text-sm font-bold text-slate-700 mb-1.5">نبذة عن الطلب أو المشروع</label>
                            <textarea rows="4" required placeholder="اكتب تفاصيل المبادرة والأثر المتوقع..." class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-brand-gold focus:ring-2 focus:ring-brand-gold/20 outline-none transition-all"></textarea>
                        </div>

                        <button type="submit" class="w-full py-3.5 rounded-xl bg-brand-navy hover:bg-brand-navyLight text-white font-bold shadow-md transition-all">
                            إرسال الطلب
                        </button>
                    </form>

                    <!-- رسالة تأكيد مخصصة -->
                    <div id="form-feedback" class="hidden mt-6 p-4 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-center font-medium">
                        تم استلام رسالتك بنجاح! شكراً لتواصلك مع مؤسسة الوليد الإنسانية.
                    </div>
                </div>
            </div>

        </section>
    </main>

    <!-- ===================================================================== -->
    <!-- تذييل التطبيق (Footer)                                                -->
    <!-- ===================================================================== -->
    <footer class="bg-brand-navy text-slate-300 py-10 mt-12 border-t border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4">
            <div class="flex items-center gap-2">
                <span class="font-bold text-white">مؤسسة الوليد الإنسانية</span>
                <span class="text-brand-gold">•</span>
                <span class="text-sm text-slate-400">نعمل للإنسانية بلا حدود</span>
            </div>
            <div class="text-xs text-slate-400">
                جميع الحقوق محفوظة &copy; 2026
            </div>
        </div>
    </footer>

    <!-- ===================================================================== -->
    <!-- الأكواد التفاعلية (JavaScript)                                        -->
    <!-- ===================================================================== -->
    <script>
        let isSidebarOpen = false;

        /**
         * فتح وإغلاق القائمة الجانبية المنزلقة من الجهة اليسرى
         */
        function toggleSidebar() {
            const drawer = document.getElementById('sidebar-drawer');
            const backdrop = document.getElementById('sidebar-backdrop');
            
            isSidebarOpen = !isSidebarOpen;

            if (isSidebarOpen) {
                backdrop.classList.remove('hidden');
                setTimeout(() => {
                    backdrop.classList.remove('opacity-0');
                }, 10);
                drawer.classList.remove('-translate-x-full');
                document.body.style.overflow = 'hidden';
            } else {
                drawer.classList.add('-translate-x-full');
                backdrop.classList.add('opacity-0');
                setTimeout(() => {
                    backdrop.classList.add('hidden');
                }, 300);
                document.body.style.overflow = '';
            }
        }

        /**
         * التنقل السلس بين أقسام التطبيق وإغلاق القائمة الجانبية تلقائياً
         */
        function navigateTo(sectionKey) {
            if (isSidebarOpen) {
                toggleSidebar();
            }

            const targetMap = {
                'home': 'section-home',
                'initiatives': 'section-initiatives',
                'impact': 'section-home',
                'apply': 'section-apply'
            };

            const targetElement = document.getElementById(targetMap[sectionKey]);
            if (targetElement) {
                targetElement.scrollIntoView({ behavior: 'smooth', block: 'start' });
            }
        }

        /**
         * معالجة إرسال النموذج وعرض رسالة تأكيد أنيقة
         */
        function handleFormSubmit(event) {
            event.preventDefault();
            const form = document.getElementById('support-form');
            const feedback = document.getElementById('form-feedback');
            
            form.reset();
            feedback.classList.remove('hidden');
            
            setTimeout(() => {
                feedback.classList.add('hidden');
            }, 5000);
        }
    </script>
</body>
</html>
```
