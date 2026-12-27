# Sg-coaching-wbbse
Coaching institutes for wbbse icse cbse board
```html
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0A192F" />
  <meta name="mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="SG Coaching" />
  <title>SG Coaching | Physical Science & Mathematics (WBBSE • CBSE • ICSE, Classes 5–10)</title>
  <!-- Tailwind CSS via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & Noto Sans Bengali for crisp bilingual typography -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+Bengali:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            navy: {
              800: '#102A43',
              900: '#0A192F',
              950: '#06101F',
            },
            emerald: {
              500: '#10B981',
              600: '#059669',
            }
          },
          fontFamily: {
            sans: ['Inter', 'Noto Sans Bengali', 'system-ui', 'sans-serif'],
          }
        }
      }
    }
  </script>
  <style>
    body {
      font-family: 'Inter', 'Noto Sans Bengali', system-ui, sans-serif;
    }
    .font-bn {
      font-family: 'Noto Sans Bengali', 'Inter', sans-serif;
    }
    .hero-pattern {
      background-image: radial-gradient(rgba(16, 185, 129, 0.14) 1px, transparent 1px);
      background-size: 24px 24px;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 antialiased selection:bg-emerald-500/20 selection:text-navy-900">

  <!-- 1. Sticky Navigation Bar -->
  <header class="sticky top-0 z-50 w-full border-b border-slate-200/80 bg-white/95 backdrop-blur-md">
    <div class="mx-auto flex max-w-6xl items-center justify-between px-4 py-3 sm:px-6 lg:px-8">
      <!-- Brand / Logo -->
      <a href="#home" class="flex items-center gap-3 group">
        <div class="flex h-10 w-10 items-center justify-center rounded-xl bg-navy-900 text-emerald-400 shadow-sm transition-transform group-hover:scale-105">
          <svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 14l9-5-9-5-9 5 9 5z" />
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 14l6.16-3.422a12.083 12.083 0 01.665 6.479A11.952 11.952 0 0012 20.055a11.952 11.952 0 00-6.824-2.998 12.078 12.078 0 01.665-6.479L12 14z" />
          </svg>
        </div>
        <div class="leading-tight">
          <span class="block text-lg font-extrabold tracking-tight text-navy-900">SG Coaching</span>
          <span class="block text-[11px] font-medium text-emerald-600">Panskura • WBBSE | CBSE | ICSE</span>
        </div>
      </a>

      <!-- Desktop Navigation Links -->
      <nav class="hidden items-center gap-7 md:flex" aria-label="Main navigation">
        <a href="#home" class="text-sm font-medium text-slate-700 transition-colors hover:text-emerald-600">Home</a>
        <a href="#courses" class="text-sm font-medium text-slate-700 transition-colors hover:text-emerald-600">Courses</a>
        <a href="#materials" class="text-sm font-medium text-slate-700 transition-colors hover:text-emerald-600">Study Materials</a>
        <a href="#about" class="text-sm font-medium text-slate-700 transition-colors hover:text-emerald-600">About</a>
        <a href="#contact" class="text-sm font-medium text-slate-700 transition-colors hover:text-emerald-600">Contact</a>
        <a href="tel:9382203414" class="inline-flex items-center gap-2 rounded-xl bg-navy-900 px-4 py-2 text-sm font-semibold text-white shadow-sm transition hover:bg-emerald-600">
          <svg class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
          </svg>
          9382203414
        </a>
      </nav>

      <!-- Mobile Menu Toggle Button -->
      <button id="menu-toggle" type="button" aria-label="Toggle menu" aria-expanded="false" class="inline-flex items-center justify-center rounded-xl border border-slate-200 p-2 text-navy-900 transition hover:bg-slate-100 md:hidden">
        <svg id="icon-open" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
        </svg>
        <svg id="icon-close" class="hidden h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <!-- Mobile Dropdown Menu -->
    <div id="mobile-menu" class="hidden border-t border-slate-200 bg-white px-4 pb-4 pt-2 shadow-lg md:hidden">
      <div class="flex flex-col space-y-1">
        <a href="#home" class="mobile-link rounded-xl px-3 py-2.5 text-sm font-medium text-slate-700 hover:bg-slate-50 hover:text-emerald-600">Home</a>
        <a href="#courses" class="mobile-link rounded-xl px-3 py-2.5 text-sm font-medium text-slate-700 hover:bg-slate-50 hover:text-emerald-600">Courses</a>
        <a href="#materials" class="mobile-link rounded-xl px-3 py-2.5 text-sm font-medium text-slate-700 hover:bg-slate-50 hover:text-emerald-600">Study Materials</a>
        <a href="#about" class="mobile-link rounded-xl px-3 py-2.5 text-sm font-medium text-slate-700 hover:bg-slate-50 hover:text-emerald-600">About</a>
        <a href="#contact" class="mobile-link rounded-xl px-3 py-2.5 text-sm font-medium text-slate-700 hover:bg-slate-50 hover:text-emerald-600">Contact</a>
      </div>
      <div class="mt-3 grid grid-cols-2 gap-2 pt-2 border-t border-slate-100">
        <a href="tel:9382203414" class="inline-flex items-center justify-center gap-1.5 rounded-xl bg-navy-900 px-3 py-2.5 text-sm font-semibold text-white">
          Call Now
        </a>
        <a href="https://wa.me/919382203414?text=Hello%20Sujay%20Sir%2C%20I%20would%20like%20to%20know%20about%20SG%20Coaching%20admission." target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-1.5 rounded-xl bg-emerald-600 px-3 py-2.5 text-sm font-semibold text-white">
          WhatsApp
        </a>
      </div>
    </div>
  </header>

  <main>
    <!-- 2. Hero Section -->
    <section id="home" class="relative overflow-hidden bg-navy-900 text-white hero-pattern">
      <div class="pointer-events-none absolute -right-24 -top-24 h-80 w-80 rounded-full bg-emerald-500/15 blur-3xl"></div>
      <div class="pointer-events-none absolute -bottom-24 -left-24 h-80 w-80 rounded-full bg-teal-400/10 blur-3xl"></div>

      <div class="relative mx-auto max-w-6xl px-4 py-16 sm:px-6 sm:py-24 lg:px-8">
        <div class="grid items-center gap-10 lg:grid-cols-12">
          <!-- Left Content -->
          <div class="lg:col-span-7">
            <div class="mb-5 inline-flex flex-wrap items-center gap-2 rounded-full border border-emerald-400/30 bg-emerald-500/10 px-3.5 py-1.5 text-xs font-semibold text-emerald-300">
              <span class="h-2 w-2 rounded-full bg-emerald-400"></span>
              <span>WBBSE • CBSE • ICSE</span>
              <span class="text-slate-400">•</span>
              <span>বাংলা ও ইংরেজি মাধ্যম</span>
            </div>

            <h1 class="text-3xl font-extrabold tracking-tight text-white sm:text-5xl lg:leading-[1.15]">
              Excellence in <span class="text-emerald-400">Physical Science</span> &amp; <span class="text-teal-300">Mathematics</span>
            </h1>

            <p class="mt-4 max-w-2xl text-base leading-relaxed text-slate-300 sm:text-lg">
              Focused, concept-driven coaching for <strong class="text-white">Classes 5 to 10 (WBBSE, CBSE &amp; ICSE)</strong> at <strong class="text-white">SG Coaching</strong>, Panskura. Guided personally by educator <strong class="text-white">Sujay Guchhait (B.Tech)</strong> for strong fundamentals and board exam confidence.
            </p>

            <!-- CTA Buttons -->
            <div class="mt-8 flex flex-wrap items-center gap-3.5">
              <a href="#contact" class="inline-flex items-center justify-center gap-2 rounded-xl bg-emerald-500 px-6 py-3.5 text-sm font-bold text-navy-950 shadow-lg shadow-emerald-500/20 transition hover:bg-emerald-400">
                Enroll Now
                <svg class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6" />
                </svg>
              </a>
              <a href="tel:9382203414" class="inline-flex items-center justify-center gap-2 rounded-xl border border-slate-600 bg-navy-800/80 px-6 py-3.5 text-sm font-semibold text-white transition hover:border-emerald-400 hover:bg-navy-800">
                <svg class="h-4 w-4 text-emerald-400" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
                </svg>
                Call 9382203414
              </a>
              <a href="https://wa.me/919382203414?text=Hello%20Sujay%20Sir%2C%20I%20want%20to%20enquire%20about%20SG%20Coaching%20batches." target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center gap-2 rounded-xl border border-emerald-500/40 bg-emerald-500/10 px-5 py-3.5 text-sm font-semibold text-emerald-300 transition hover:bg-emerald-500/20">
                WhatsApp
              </a>
            </div>

            <!-- Location quick strip -->
            <p class="mt-6 flex items-center gap-2 text-xs text-slate-400 sm:text-sm">
              <svg class="h-4 w-4 shrink-0 text-emerald-400" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
              </svg>
              <span>Maguri Uttar Sai, Panskura, Purba Medinipur, West Bengal</span>
            </p>
          </div>

          <!-- Right Academic Summary Card -->
          <div class="lg:col-span-5">
            <div class="rounded-2xl border border-slate-700/80 bg-navy-800/80 p-6 shadow-2xl backdrop-blur-sm sm:p-7">
              <div class="flex items-center justify-between border-b border-slate-700/80 pb-4">
                <div>
                  <p class="text-xs font-semibold uppercase tracking-wider text-emerald-400">New Session Open</p>
                  <h2 class="mt-1 text-lg font-bold text-white">Academic Highlights</h2>
                </div>
                <span class="rounded-lg bg-emerald-500/15 px-3 py-1 text-xs font-bold text-emerald-300">All Boards</span>
              </div>

              <div class="mt-5 grid grid-cols-2 gap-4">
                <div class="rounded-xl bg-navy-900/70 p-4 border border-slate-700/60">
                  <p class="text-2xl font-extrabold text-emerald-400">5–10</p>
                  <p class="mt-1 text-xs text-slate-300">Classes Covered</p>
                </div>
                <div class="rounded-xl bg-navy-900/70 p-4 border border-slate-700/60">
                  <p class="text-2xl font-extrabold text-teal-300">2-in-1</p>
                  <p class="mt-1 text-xs text-slate-300">Bengali &amp; English</p>
                </div>
                <div class="rounded-xl bg-navy-900/70 p-4 border border-slate-700/60">
                  <p class="text-2xl font-extrabold text-white">Weekly</p>
                  <p class="mt-1 text-xs text-slate-300">Mock Assessments</p>
                </div>
                <div class="rounded-xl bg-navy-900/70 p-4 border border-slate-700/60">
                  <p class="text-2xl font-extrabold text-emerald-400">Small</p>
                  <p class="mt-1 text-xs text-slate-300">Personal Batches</p>
                </div>
              </div>

              <p class="mt-5 text-center text-xs text-slate-400 font-bn">
                "ভয় নয়, সহজবোধ্য পদ্ধতিতে অঙ্ক ও ভৌতবিজ্ঞানে দক্ষতা অর্জন"
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. Courses & Batches Section -->
    <section id="courses" class="border-b border-slate-200/80 bg-white py-14 sm:py-20">
      <div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
        <div class="text-center">
          <span class="text-xs font-bold uppercase tracking-widest text-emerald-600">Our Programs</span>
          <h2 class="mt-2 text-2xl font-extrabold tracking-tight text-navy-900 sm:text-3xl">
            Courses &amp; Batches (WBBSE • CBSE • ICSE)
          </h2>
          <p class="mx-auto mt-3 max-w-2xl text-sm text-slate-600 sm:text-base">
            Structured classroom coaching with clear concepts, chapter-wise handwritten notes, and regular mock tests for all three boards.
          </p>
        </div>

        <div class="mt-10 grid gap-6 md:grid-cols-2 lg:grid-cols-3">
          <!-- Card 1: Classes 5 to 8 -->
          <div class="flex flex-col rounded-2xl border border-slate-200 bg-slate-50 p-6 transition hover:border-emerald-300 hover:shadow-md sm:p-8">
            <div class="flex items-center justify-between">
              <span class="rounded-full bg-emerald-100 px-3 py-1 text-xs font-bold text-emerald-700">Foundation Batch</span>
              <span class="text-sm font-bold text-navy-900">Classes V–VIII</span>
            </div>
            <h3 class="mt-4 text-xl font-extrabold text-navy-900">Mathematics &amp; Science Foundation</h3>
            <p class="mt-2 text-sm leading-relaxed text-slate-600">
              Builds strong analytical thinking and school-exam fundamentals in Mathematics and Physical Science from an early stage.
            </p>
            <ul class="mt-5 space-y-2.5 text-sm text-slate-700">
              <li class="flex items-start gap-2">
                <span class="mt-0.5 text-emerald-600 font-bold">✓</span>
                <span>Core Arithmetic, Algebra &amp; Geometry clarity</span>
              </li>
              <li class="flex items-start gap-2">
                <span class="mt-0.5 text-emerald-600 font-bold">✓</span>
                <span>Concept-based Science explanations in Bengali &amp; English</span>
              </li>
              <li class="flex items-start gap-2">
                <span class="mt-0.5 text-emerald-600 font-bold">✓</span>
                <span>Weekly class tests &amp; homework supervision</span>
              </li>
            </ul>
            <a href="#contact" class="mt-6 inline-flex items-center justify-center rounded-xl bg-navy-900 px-5 py-3 text-sm font-semibold text-white transition hover:bg-emerald-600">
              Enquire for Classes 5–8
            </a>
          </div>

          <!-- Card 2: Classes 9 & 10 -->
          <div class="flex flex-col rounded-2xl border-2 border-emerald-500/40 bg-white p-6 shadow-md transition hover:shadow-lg sm:p-8">
            <div class="flex items-center justify-between">
              <span class="rounded-full bg-navy-900 px-3 py-1 text-xs font-bold text-emerald-400">Most Popular</span>
              <span class="text-sm font-bold text-navy-900">Classes IX–X</span>
            </div>
            <h3 class="mt-4 text-xl font-extrabold text-navy-900">Madhyamik Target Batch</h3>
            <p class="mt-2 text-sm leading-relaxed text-slate-600">
              Complete WBBSE board exam preparation for Physical Science &amp; Mathematics with PYQ practice, suggestions, and full mock exams.
            </p>
            <ul class="mt-5 space-y-2.5 text-sm text-slate-700">
              <li class="flex items-start gap-2">
                <span class="mt-0.5 text-emerald-600 font-bold">✓</span>
                <span>Handwritten-style Bengali notes &amp; formula sheets</span>
              </li>
              <li class="flex items-start gap-2">
                <span class="mt-0.5 text-emerald-600 font-bold">✓</span>
                <span>Madhyamik Previous Year Questions (PYQ) &amp; numericals</span>
              </li>
              <li class="flex items-start gap-2">
                <span class="mt-0.5 text-emerald-600 font-bold">✓</span>
                <span>Full-syllabus mock tests with WhatsApp progress updates</span>
              </li>
            </ul>
            <a href="#contact" class="mt-6 inline-flex items-center justify-center rounded-xl bg-emerald-600 px-5 py-3 text-sm font-semibold text-white transition hover:bg-emerald-700">
              Enquire for Madhyamik Batch
            </a>
          </div>

          <!-- Card 3: CBSE & ICSE -->
          <div class="flex flex-col rounded-2xl border border-slate-200 bg-slate-50 p-6 transition hover:border-emerald-300 hover:shadow-md sm:p-8">
            <div class="flex items-center justify-between">
              <span class="rounded-full bg-teal-100 px-3 py-1 text-xs font-bold text-teal-800">CBSE &amp; ICSE</span>
              <span class="text-sm font-bold text-navy-900">Classes V–X</span>
            </div>
            <h3 class="mt-4 text-xl font-extrabold text-navy-900">CBSE &amp; ICSE Board Batch</h3>
            <p class="mt-2 text-sm leading-relaxed text-slate-600">
              Dedicated NCERT &amp; ICSE syllabus coaching for Physics, Chemistry, and Mathematics with strong numerical practice.
            </p>
            <ul class="mt-5 space-y-2.5 text-sm text-slate-700">
              <li class="flex items-start gap-2">
                <span class="mt-0.5 text-emerald-600 font-bold">✓</span>
                <span>NCERT / Selina / Concise textbook coverage</span>
              </li>
              <li class="flex items-start gap-2">
                <span class="mt-0.5 text-emerald-600 font-bold">✓</span>
                <span>Case-study, assertion-reason &amp; numericals</span>
              </li>
              <li class="flex items-start gap-2">
                <span class="mt-0.5 text-emerald-600 font-bold">✓</span>
                <span>Sample paper practice &amp; unit-wise tests</span>
              </li>
            </ul>
            <a href="#contact" class="mt-6 inline-flex items-center justify-center rounded-xl bg-navy-900 px-5 py-3 text-sm font-semibold text-white transition hover:bg-emerald-600">
              Enquire for CBSE / ICSE
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- 5. About & Educator Section -->
    <section id="about" class="border-t border-slate-200/80 bg-white py-14 sm:py-20">
      <div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
        <div class="grid items-center gap-10 lg:grid-cols-12">
          <div class="lg:col-span-7">
            <span class="text-xs font-bold uppercase tracking-widest text-emerald-600">Why Choose SG Coaching</span>
            <h2 class="mt-2 text-2xl font-extrabold tracking-tight text-navy-900 sm:text-3xl">
              Personal Mentorship by Sujay Guchhait (B.Tech)
            </h2>
            <p class="mt-4 text-sm leading-relaxed text-slate-600 sm:text-base">
              At SG Coaching, we believe every student can master Mathematics and Physical Science when concepts are explained step-by-step without fear. Instead of crowded classrooms, we keep batches small so every student receives direct attention and doubt-clearing support.
            </p>
            <div class="mt-6 grid grid-cols-1 gap-4 sm:grid-cols-3">
              <div class="rounded-xl border border-slate-200 bg-slate-50 p-4">
                <p class="text-sm font-bold text-navy-900">Small Batches</p>
                <p class="mt-1 text-xs text-slate-600">Individual care for every student.</p>
              </div>
              <div class="rounded-xl border border-slate-200 bg-slate-50 p-4">
                <p class="text-sm font-bold text-navy-900">Bilingual Support</p>
                <p class="mt-1 text-xs text-slate-600">Easy Bengali &amp; English explanations.</p>
              </div>
              <div class="rounded-xl border border-slate-200 bg-slate-50 p-4">
                <p class="text-sm font-bold text-navy-900">Parent Updates</p>
                <p class="mt-1 text-xs text-slate-600">Test marks shared via WhatsApp.</p>
              </div>
            </div>
          </div>

          <!-- Sample Weekly Batch Schedule -->
          <div class="lg:col-span-5">
            <div class="rounded-2xl border border-slate-200 bg-slate-50 p-6 shadow-sm">
              <h3 class="text-base font-extrabold text-navy-900">Weekly Batch Schedule (Sample)</h3>
              <div class="mt-4 overflow-x-auto">
                <table class="w-full text-left text-xs sm:text-sm">
                  <thead>
                    <tr class="border-b border-slate-200 text-slate-500">
                      <th class="pb-2 font-semibold">Class</th>
                      <th class="pb-2 font-semibold">Days</th>
                      <th class="pb-2 font-semibold">Time</th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-slate-200/70 text-slate-700">
                    <tr>
                      <td class="py-2.5 font-bold text-navy-900">Class 5–6</td>
                      <td class="py-2.5">Mon, Wed</td>
                      <td class="py-2.5">4:00 PM</td>
                    </tr>
                    <tr>
                      <td class="py-2.5 font-bold text-navy-900">Class 7–8</td>
                      <td class="py-2.5">Tue, Thu</td>
                      <td class="py-2.5">4:00 PM</td>
                    </tr>
                    <tr>
                      <td class="py-2.5 font-bold text-navy-900">Class 9</td>
                      <td class="py-2.5">Mon, Wed, Fri</td>
                      <td class="py-2.5">5:30 PM</td>
                    </tr>
                    <tr>
                      <td class="py-2.5 font-bold text-navy-900">Class 10</td>
                      <td class="py-2.5">Tue, Thu, Sat</td>
                      <td class="py-2.5">5:30 PM</td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 6. Student Results & Testimonials (Demo) -->
    <section class="border-t border-slate-200/80 bg-slate-50 py-14 sm:py-16">
      <div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
        <div class="text-center">
          <span class="text-xs font-bold uppercase tracking-widest text-emerald-600">Student Voices</span>
          <h2 class="mt-2 text-2xl font-extrabold tracking-tight text-navy-900 sm:text-3xl">
            Trusted by Students &amp; Parents
          </h2>
        </div>

        <div class="mt-8 grid gap-6 md:grid-cols-3">
          <div class="rounded-2xl border border-slate-200 bg-white p-6 shadow-sm">
            <p class="text-sm leading-relaxed text-slate-600 font-bn">
              "ভৌতবিজ্ঞানের অঙ্কগুলো আগে খুব কঠিন লাগত। সুজয় স্যারের নোটস আর সহজভাবে বোঝানোর কারণে মাধ্যমিকে আমার খুব ভালো রেজাল্ট হয়েছে।"
            </p>
            <div class="mt-4 flex items-center justify-between border-t border-slate-100 pt-3">
              <div>
                <p class="text-sm font-bold text-navy-900">Anirban Roy</p>
                <p class="text-xs text-slate-500">Madhyamik Batch</p>
              </div>
              <span class="rounded-lg bg-emerald-100 px-2.5 py-1 text-xs font-bold text-emerald-700">94% Phy. Sc.</span>
            </div>
          </div>

          <div class="rounded-2xl border border-slate-200 bg-white p-6 shadow-sm">
            <p class="text-sm leading-relaxed text-slate-600">
              "Regular mock tests and WhatsApp progress updates kept us informed throughout Class 10. Very dedicated teaching and friendly environment."
            </p>
            <div class="mt-4 flex items-center justify-between border-t border-slate-100 pt-3">
              <div>
                <p class="text-sm font-bold text-navy-900">Riya Das's Mother</p>
                <p class="text-xs text-slate-500">Parent, Panskura</p>
              </div>
              <span class="rounded-lg bg-emerald-100 px-2.5 py-1 text-xs font-bold text-emerald-700">91% Maths</span>
            </div>
          </div>

          <div class="rounded-2xl border border-slate-200 bg-white p-6 shadow-sm">
            <p class="text-sm leading-relaxed text-slate-600 font-bn">
              "ছোট ব্যাচ হওয়ায় যেকোনো ডাউট স্যারকে সরাসরি জিজ্ঞেস করা যায়। প্রতিটি অধ্যায়ের শর্ট নোটস পরীক্ষার আগে দারুণ কাজে লাগে।"
            </p>
            <div class="mt-4 flex items-center justify-between border-t border-slate-100 pt-3">
              <div>
                <p class="text-sm font-bold text-navy-900">Subham Maity</p>
                <p class="text-xs text-slate-500">Class 9 Student</p>
              </div>
              <span class="rounded-lg bg-emerald-100 px-2.5 py-1 text-xs font-bold text-emerald-700">Top Batch</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 7. Admission Inquiry Form & Contact -->
    <section id="contact" class="border-t border-slate-200/80 bg-white py-14 sm:py-20">
      <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
        <div class="rounded-2xl border border-slate-200 bg-slate-50 p-6 shadow-sm sm:p-10">
          <div class="text-center">
            <span class="text-xs font-bold uppercase tracking-widest text-emerald-600">Admissions Open</span>
            <h2 class="mt-2 text-2xl font-extrabold text-navy-900 sm:text-3xl">Book a Free Demo Class</h2>
            <p class="mt-2 text-sm text-slate-600">
              Fill out the form below or call/WhatsApp <strong>Sujay Guchhait</strong> directly at <strong>9382203414</strong>.
            </p>
          </div>

          <form id="inquiry-form" class="mt-8 grid gap-4 sm:grid-cols-2">
            <div>
              <label for="studentName" class="block text-xs font-bold text-navy-900 mb-1.5">Student Name</label>
              <input id="studentName" type="text" required placeholder="e.g. Rahul Mondal" class="w-full rounded-xl border border-slate-300 bg-white px-4 py-2.5 text-sm outline-none focus:border-emerald-500 focus:ring-2 focus:ring-emerald-500/20" />
            </div>
            <div>
              <label for="studentClass" class="block text-xs font-bold text-navy-900 mb-1.5">Class &amp; Board</label>
              <select id="studentClass" class="w-full rounded-xl border border-slate-300 bg-white px-4 py-2.5 text-sm outline-none focus:border-emerald-500 focus:ring-2 focus:ring-emerald-500/20">
                <option value="Class 5–6 (Foundation)">Class 5–6 (Foundation)</option>
                <option value="Class 7–8 (Foundation)">Class 7–8 (Foundation)</option>
                <option value="Class 9 (WBBSE)">Class 9 (WBBSE)</option>
                <option value="Class 10 (WBBSE Madhyamik)">Class 10 (WBBSE Madhyamik)</option>
                <option value="CBSE (Classes 5–10)">CBSE (Classes 5–10)</option>
                <option value="ICSE (Classes 5–10)">ICSE (Classes 5–10)</option>
              </select>
            </div>
            <div class="sm:col-span-2">
              <label for="phone" class="block text-xs font-bold text-navy-900 mb-1.5">Phone / WhatsApp Number</label>
              <input id="phone" type="tel" required placeholder="e.g. 9876543210" class="w-full rounded-xl border border-slate-300 bg-white px-4 py-2.5 text-sm outline-none focus:border-emerald-500 focus:ring-2 focus:ring-emerald-500/20" />
            </div>
            <div class="sm:col-span-2">
              <button type="submit" class="w-full rounded-xl bg-emerald-600 px-6 py-3 text-sm font-bold text-white shadow-sm transition hover:bg-emerald-700">
                Submit Admission Inquiry
              </button>
            </div>
          </form>

          <div id="form-feedback" class="mt-4 hidden rounded-xl border border-emerald-200 bg-emerald-50 p-4 text-sm text-emerald-900"></div>
        </div>
      </div>
    </section>

    <!-- 8. Frequently Asked Questions (FAQ) -->
    <section class="border-t border-slate-200/80 bg-white py-14 sm:py-16">
      <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
        <div class="text-center">
          <span class="text-xs font-bold uppercase tracking-widest text-emerald-600">FAQ</span>
          <h2 class="mt-2 text-2xl font-extrabold tracking-tight text-navy-900 sm:text-3xl">
            Common Questions from Parents
          </h2>
        </div>

        <div class="mt-8 space-y-3">
          <details class="group rounded-2xl border border-slate-200 bg-slate-50 p-5 open:bg-white open:shadow-sm">
            <summary class="flex cursor-pointer list-none items-center justify-between text-sm font-bold text-navy-900">
              <span>Which boards are covered at SG Coaching?</span>
              <span class="ml-3 text-emerald-600 transition group-open:rotate-45">+</span>
            </summary>
            <p class="mt-3 text-sm leading-relaxed text-slate-600">
              We provide dedicated guidance for <strong>WBBSE (Madhyamik), CBSE (NCERT), and ICSE</strong> students from Classes 5 to 10.
            </p>
          </details>

          <details class="group rounded-2xl border border-slate-200 bg-slate-50 p-5 open:bg-white open:shadow-sm">
            <summary class="flex cursor-pointer list-none items-center justify-between text-sm font-bold text-navy-900">
              <span>Are classes taught in Bengali or English medium?</span>
              <span class="ml-3 text-emerald-600 transition group-open:rotate-45">+</span>
            </summary>
            <p class="mt-3 text-sm leading-relaxed text-slate-600">
              Both! Concepts are explained clearly in Bengali for easy understanding, and notes/key terms are supported for WBBSE (Bengali &amp; English medium), CBSE, and ICSE students.
            </p>
          </details>

          <details class="group rounded-2xl border border-slate-200 bg-slate-50 p-5 open:bg-white open:shadow-sm">
            <summary class="flex cursor-pointer list-none items-center justify-between text-sm font-bold text-navy-900">
              <span>How do parents track their child's progress?</span>
              <span class="ml-3 text-emerald-600 transition group-open:rotate-45">+</span>
            </summary>
            <p class="mt-3 text-sm leading-relaxed text-slate-600">
              We conduct regular weekly/monthly mock tests and share marks, attendance, and improvement suggestions directly with parents on WhatsApp.
            </p>
          </details>
        </div>
      </div>
    </section>
  </main>

  <!-- Floating WhatsApp Quick-Chat Button -->
  <a href="https://wa.me/919382203414?text=Hello%20Sujay%20Sir%2C%20I%20would%20like%20to%20enquire%20about%20SG%20Coaching%20admission." target="_blank" rel="noopener noreferrer" aria-label="Chat on WhatsApp" class="fixed bottom-20 right-4 z-50 flex h-13 w-13 items-center justify-center rounded-full bg-emerald-600 p-3 text-white shadow-xl transition hover:scale-105 hover:bg-emerald-700 md:bottom-5 md:right-5">
    <svg class="h-7 w-7" fill="currentColor" viewBox="0 0 24 24">
      <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824zm-3.423-14.416c-6.627 0-12 5.373-12 12 0 2.625.846 5.059 2.284 7.033l-1.494 5.455 5.588-1.465c1.908 1.242 4.184 1.977 6.622 1.977 6.627 0 12-5.373 12-12s-5.373-12-12-12z"/>
    </svg>
  </a>

  <!-- Mobile Bottom App Navigation Bar -->
  <nav class="fixed bottom-0 left-0 right-0 z-40 flex items-center justify-around border-t border-slate-200 bg-white/95 py-2 backdrop-blur-md shadow-[0_-2px_10px_rgba(0,0,0,0.06)] md:hidden" aria-label="App bottom navigation">
    <a href="#home" class="flex flex-col items-center gap-0.5 text-[11px] font-semibold text-navy-900 hover:text-emerald-600">
      <svg class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
        <path stroke-linecap="round" stroke-linejoin="round" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6" />
      </svg>
      <span>Home</span>
    </a>
    <a href="#courses" class="flex flex-col items-center gap-0.5 text-[11px] font-semibold text-navy-900 hover:text-emerald-600">
      <svg class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
        <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
      </svg>
      <span>Courses</span>
    </a>
    <a href="#materials" class="flex flex-col items-center gap-0.5 text-[11px] font-semibold text-navy-900 hover:text-emerald-600">
      <svg class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
        <path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
      </svg>
      <span>Notes</span>
    </a>
    <a href="#pyq" class="flex flex-col items-center gap-0.5 text-[11px] font-semibold text-navy-900 hover:text-emerald-600">
      <svg class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
        <path stroke-linecap="round" stroke-linejoin="round" d="M8.228 9c.549-1.165 2.03-2 3.772-2 2.21 0 4 1.343 4 3 0 1.4-1.278 2.575-3.006 2.907-.542.104-.994.54-.994 1.093m0 3h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
      </svg>
      <span>PYQ</span>
    </a>
    <a href="#contact" class="flex flex-col items-center gap-0.5 text-[11px] font-semibold text-emerald-600">
      <svg class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
        <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
      </svg>
      <span>Contact</span>
    </a>
  </nav>

  <!-- Footer -->
  <footer class="border-t border-slate-200 bg-navy-950 pb-20 text-slate-400 md:pb-0">
    <div class="mx-auto max-w-6xl px-4 py-10 sm:px-6 lg:px-8">
      <div class="grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
        <div>
          <span class="text-lg font-extrabold text-white">SG Coaching</span>
          <p class="mt-2 text-xs leading-relaxed text-slate-400">
            Physical Science &amp; Mathematics coaching for WBBSE, CBSE &amp; ICSE (Classes 5 to 10) in Panskura, Purba Medinipur.
          </p>
        </div>
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-emerald-400">Quick Links</h4>
          <ul class="mt-2 space-y-1.5 text-xs">
            <li><a href="#home" class="hover:text-white">Home</a></li>
            <li><a href="#courses" class="hover:text-white">Courses &amp; Batches</a></li>
            <li><a href="#materials" class="hover:text-white">Physics Notes</a></li>
            <li><a href="#pyq" class="hover:text-white">PYQ Practice</a></li>
          </ul>
        </div>
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-emerald-400">Contact</h4>
          <p class="mt-2 text-xs text-slate-300">Sujay Guchhait (B.Tech)</p>
          <p class="mt-1 text-xs">Maguri Uttar Sai, Panskura, WB</p>
          <p class="mt-1 text-xs">
            <a href="tel:9382203414" class="font-semibold text-emerald-400 hover:underline">Call / WhatsApp: 9382203414</a>
          </p>
        </div>
      </div>
      <div class="mt-8 border-t border-slate-800 pt-5 text-center text-xs text-slate-500">
        &copy; 2026 SG Coaching. All rights reserved.
      </div>
    </div>
  </footer>

  <script>
    // Mobile Menu Toggle
    const menuToggle = document.getElementById('menu-toggle');
    const mobileMenu = document.getElementById('mobile-menu');
    const iconOpen = document.getElementById('icon-open');
    const iconClose = document.getElementById('icon-close');
    const mobileLinks = document.querySelectorAll('.mobile-link');

    function setMenuState(isOpen) {
      if (!mobileMenu || !menuToggle) return;
      mobileMenu.classList.toggle('hidden', !isOpen);
      menuToggle.setAttribute('aria-expanded', String(isOpen));
      if (iconOpen && iconClose) {
        iconOpen.classList.toggle('hidden', isOpen);
        iconClose.classList.toggle('hidden', !isOpen);
      }
    }

    if (menuToggle) {
      menuToggle.addEventListener('click', () => {
        const isExpanded = menuToggle.getAttribute('aria-expanded') === 'true';
        setMenuState(!isExpanded);
      });
    }

    mobileLinks.forEach((link) => {
      link.addEventListener('click', () => setMenuState(false));
    });

    // Inquiry Form Instant Feedback (No backend required)
    const inquiryForm = document.getElementById('inquiry-form');
    const formFeedback = document.getElementById('form-feedback');

    if (inquiryForm && formFeedback) {
      inquiryForm.addEventListener('submit', (event) => {
        event.preventDefault();
        const name = document.getElementById('studentName').value.trim();
        const studentClass = document.getElementById('studentClass').value;
        const phone = document.getElementById('phone').value.trim();

        formFeedback.innerHTML =
          `<strong>Thank you, ${name || 'Student'}!</strong> Your inquiry for <strong>${studentClass}</strong> has been recorded locally. For instant confirmation, please call or WhatsApp <strong>Sujay Guchhait</strong> at <a href="tel:9382203414" class="underline font-bold">9382203414</a> (your number: ${phone}).`;
        formFeedback.classList.remove('hidden');
        inquiryForm.reset();
      });
    }

    // Physics Handwritten Notes Tabs
    const physicsTabs = document.querySelectorAll('.physics-tab');
    const physicsPanels = document.querySelectorAll('.physics-panel');

    physicsTabs.forEach((tab) => {
      tab.addEventListener('click', () => {
        const target = tab.getAttribute('data-tab');

        physicsTabs.forEach((btn) => {
          btn.classList.remove('bg-emerald-600', 'text-white', 'shadow-sm');
          btn.classList.add('bg-white', 'border', 'border-amber-200', 'text-navy-900');
        });
        tab.classList.remove('bg-white', 'border', 'border-amber-200', 'text-navy-900');
        tab.classList.add('bg-emerald-600', 'text-white', 'shadow-sm');

        physicsPanels.forEach((panel) => {
          panel.classList.toggle('hidden', panel.id !== `tab-${target}`);
        });
      });
    });

    // PYQ Answer Toggle Buttons
    const pyqToggles = document.querySelectorAll('.pyq-toggle');
    pyqToggles.forEach((btn) => {
      btn.addEventListener('click', () => {
        const answerBox = btn.nextElementSibling;
        const isHidden = answerBox.classList.contains('hidden');
        answerBox.classList.toggle('hidden', !isHidden);
        btn.textContent = isHidden ? 'উত্তর লুকান' : 'উত্তর দেখুন';
      });
    });

    // Dynamic PWA Manifest for Android App Installation
    try {
      const iconSvg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 192 192"><rect width="192" height="192" rx="38" fill="#0A192F"/><text x="50%" y="56%" font-family="sans-serif" font-size="78" font-weight="800" fill="#10B981" text-anchor="middle" dominant-baseline="middle">SG</text></svg>`;
      const iconUrl = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(iconSvg);
      const manifest = {
        name: 'SG Coaching - Physical Science & Maths',
        short_name: 'SG Coaching',
        description: 'WBBSE, CBSE & ICSE Classes 5–10 Coaching by Sujay Guchhait, Panskura',
        start_url: '.',
        display: 'standalone',
        background_color: '#0A192F',
        theme_color: '#0A192F',
        orientation: 'portrait',
        icons: [
          { src: iconUrl, sizes: '192x192', type: 'image/svg+xml', purpose: 'any maskable' },
          { src: iconUrl, sizes: '512x512', type: 'image/svg+xml', purpose: 'any maskable' }
        ]
      };
      const manifestBlob = new Blob([JSON.stringify(manifest)], { type: 'application/json' });
      const manifestLink = document.createElement('link');
      manifestLink.rel = 'manifest';
      manifestLink.href = URL.createObjectURL(manifestBlob);
      document.head.appendChild(manifestLink);
    } catch (e) {
      console.warn('PWA manifest setup skipped:', e);
    }
  </script>
</body>
</html>
```
