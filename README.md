<p align="center">
  <img src="assets/hero-banner.svg" alt="Burak Kutlu — Frontend Web Developer" width="100%">
</p>

Burak Kutlu — Frontend web developer building web apps with React, Next.js, TypeScript and Supabase. [burakkutlu.com](https://www.burakkutlu.com)

I also build browser tools, Python desktop apps (NovaStream, PixVault, LeRename) and, with a three-person indie team, a Unity game (Night Shift Diner). I have a Linux and networking background from my IT internship at ISKI and I study graphic design. **Open to full-time frontend / full-stack roles (Istanbul, hybrid or remote, open to relocation).**

<p align="center">
  <b>English</b> · <a href="#türkçe">Türkçe</a>
</p>

## <img src="assets/pill-about.svg" alt="About" height="32">

I'm a computer engineering graduate (Istanbul Gelisim University, 2026) based in Istanbul. I build real-time web apps, in-browser tools and desktop software, and I care about the parts users never see, like race conditions, session security and performance, as much as the interface itself.

From February 2025 to October 2026 I worked part-time and remotely as a frontend developer at **Solviba**, building client products with React/Next.js, TypeScript and Supabase. I'm also studying graphic design at Istanbul University, so I can take a Figma file to production without losing the details.

<br>

## <img src="assets/pill-featured.svg" alt="Featured Projects" height="32">

### 🎭 WhoDat (KimBu)
![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs) ![React](https://img.shields.io/badge/React_19-000000?style=flat-square&logo=react) ![TypeScript](https://img.shields.io/badge/TypeScript-000000?style=flat-square&logo=typescript) ![Supabase](https://img.shields.io/badge/Supabase_Realtime-000000?style=flat-square&logo=supabase)

A real-time multiplayer "Who Am I?" party game: 2–6 players join a room with a 6-character alphanumeric code and guess their secret identity with yes/no questions. 4 game modes, bots and a 7,450+ name pool.

- **Server-authoritative engine** on the Next.js App Router: dealing, turns, voting and scoring are validated server-side
- **Optimistic locking:** on serverless, room state is loaded per request and written back under a version lock so round transitions never race
- **HMAC-signed httpOnly session cookie;** Realtime only carries a "changed" signal, secret names sit in tables closed to anonymous access
- 582 Vitest tests plus Playwright E2E on desktop and mobile browsers; Android app packaged with Capacitor

**Status:** completed · live on the web and Google Play · repo private<br>
[Play on the web](https://whodat.burakkutlu.com) · [Google Play](https://play.google.com/store/apps/details?id=com.burakkutlu.kimbu) · [Case study](https://www.burakkutlu.com/en/projects/whodat/)

### 🎬 BurakBox
![Python](https://img.shields.io/badge/Python-000000?style=flat-square&logo=python) ![FastAPI](https://img.shields.io/badge/FastAPI-000000?style=flat-square&logo=fastapi) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-000000?style=flat-square&logo=postgresql)

A film, series, anime and book tracker that shows how much of 12 canonical film lists (IMDb Top 250, Best Picture winners, Sight & Sound 2022…) you've watched, from your Letterboxd history.

- Matches films by Letterboxd identity, then title + year, then fuzzy matching (RapidFuzz), without merging remakes from different years
- One items table for every media type, external IDs (Letterboxd, TMDB, TVmaze, OpenLibrary, Wikidata) in a separate table; Alembic migrations
- Decides by date which rating wins when an import and a later manual rating disagree
- Google OAuth with HMAC-signed cookies; TR / EN interface, installable as a PWA

**Status:** in development · repo private<br>
[Live preview](https://burakbox.burakkutlu.com) · [Case study](https://www.burakkutlu.com/en/projects/burakbox/)

### 🍳 Night Shift Diner
![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity) ![C#](https://img.shields.io/badge/C%23-000000?style=flat-square&logo=csharp)

A first-person psychological horror game: you run a quiet diner alone during the night shift while a stranger watches you and tries to get inside. Made in Unity by a three-person indie team on zero budget.

- Gameplay systems and interaction flows in C#
- UI, menus and HUD, including the objective tracker and interaction / cooking indicators
- Level design, lighting and atmosphere; sound design, narrative and QA

**Status:** in development · Steam store page coming soon<br>
[Case study](https://www.burakkutlu.com/en/projects/night-shift-diner/)

### 🐧 LinuxOmnibus
![JavaScript](https://img.shields.io/badge/JavaScript-000000?style=flat-square&logo=javascript) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-000000?style=flat-square&logo=tailwindcss) ![PWA](https://img.shields.io/badge/PWA-000000?style=flat-square&logo=pwa)

A Turkish Linux, DevOps and security curriculum in the browser: 35 chapters, 9 career tracks, a ~570-command encyclopedia, quizzes and interview questions.

- No-build vanilla JS SPA; content lives in plain JS data structures, so a new lesson is just a new field
- Moved to `?p=` query routing for SEO with a hash fallback, so old bookmarks keep working
- Account-free progress in localStorage and offline reading via a service worker

**Status:** completed<br>
[Live](https://linuxomnibus.burakkutlu.com/) · [Case study](https://www.burakkutlu.com/en/projects/linux-omnibus/) · [Repo](https://github.com/burakkutlu27/LinuxOmnibus)

### 📥 NovaStream
![Python](https://img.shields.io/badge/Python-000000?style=flat-square&logo=python) ![Qt](https://img.shields.io/badge/PyQt6-000000?style=flat-square&logo=qt) ![FFmpeg](https://img.shields.io/badge/FFmpeg-000000?style=flat-square&logo=ffmpeg)

A multi-connection download manager for Windows and Linux, with a browser extension for 6 browsers that captures video streams and subtitles.

- Downloads in 1–32 parallel chunks over HTTP Range; honours Retry-After on 429/503 and lowers the connection count on its own
- Extension catches YouTube, HLS, DASH and embedded iframe streams and hands them to the desktop app over Native Messaging; the local bridge only accepts extension origins
- Chrome (Manifest V3) build is the source, the Firefox build is generated from it by a sync script
- CI on Windows and Ubuntu; tag-triggered GitHub Release with installer, Linux archive and extension packages

**Status:** completed<br>
[Case study](https://www.burakkutlu.com/en/projects/novastream/) · [Repo](https://github.com/burakkutlu27/NovaStream)

<br>

## <img src="assets/pill-tools.svg" alt="Tools & Experiments" height="32">

| Project | What it does | Links |
|---|---|---|
| **CSS2Image** | Turns CSS gradient code into PNG/JPG files up to 8K in the browser, validated by the browser's own CSSOM | [live](https://css2img.burakkutlu.com/) · [case study](https://www.burakkutlu.com/en/projects/css2img/) · [repo](https://github.com/burakkutlu27/css2img) |
| **NegaToPos** | Converts negative film scans to positives with Canvas + Web Worker; images never leave your device | [live](https://negatopos.burakkutlu.com/) · [case study](https://www.burakkutlu.com/en/projects/negatopos/) · [repo](https://github.com/burakkutlu27/NegaToPos) |
| **PixVault** | Local dataset vault: harvests images from Unsplash, Bing and Pexels, removes duplicates with perceptual hashing (FastAPI + React/Vite) | [case study](https://www.burakkutlu.com/en/projects/pixvault/) · [repo](https://github.com/burakkutlu27/PixVault) |
| **LeRename** | Batch-renames images after the PDF they belong to in invoice/receipt folders, with preview and undo (Tkinter GUI + CLI) | [case study](https://www.burakkutlu.com/en/projects/lerename/) · [repo](https://github.com/burakkutlu27/LeRename) |

### Client work at Solviba (frontend)

| Project | What it does | Links |
|---|---|---|
| **Cordelia** | AI-assisted medical management dashboard for clinical documentation | [live](https://cordelia.app/) · [case study](https://www.burakkutlu.com/en/projects/cordelia/) |
| **Keeva** | Note-taking app that turns notes into AI summaries, flashcards and quizzes | [live](https://www.keevanotes.com/) · [case study](https://www.burakkutlu.com/en/projects/keeva/) |
| **Keyboard.gg** | Controller-to-keyboard mapping wizard, built from Figma to React 19 | [live](https://keyboard.gg/wizard/) · [case study](https://www.burakkutlu.com/en/projects/keyboard-gg/) |
| **Creyate** | SaaS platform for discovering DTC ad templates and editing them in Canva/Figma | [case study](https://www.burakkutlu.com/en/projects/creyate/) |

<br>

## <img src="assets/pill-stack.svg" alt="Tech Stack" height="32">

**Frontend**
![TypeScript](https://img.shields.io/badge/-TypeScript-000000?style=for-the-badge&logo=typescript&logoColor=3178C6)
![JavaScript](https://img.shields.io/badge/-JavaScript-000000?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![React](https://img.shields.io/badge/-React-000000?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/-Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=FFFFFF)
![Tailwind CSS](https://img.shields.io/badge/-Tailwind_CSS-000000?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8)
![HTML5](https://img.shields.io/badge/-HTML5-000000?style=for-the-badge&logo=html5&logoColor=E34F26)
![CSS3](https://img.shields.io/badge/-CSS3-000000?style=for-the-badge&logo=css&logoColor=1572B6)

**Backend & Data**
![Supabase](https://img.shields.io/badge/-Supabase-000000?style=for-the-badge&logo=supabase&logoColor=3ECF8E)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-000000?style=for-the-badge&logo=postgresql&logoColor=4169E1)
![Python](https://img.shields.io/badge/-Python-000000?style=for-the-badge&logo=python&logoColor=3776AB)
![FastAPI](https://img.shields.io/badge/-FastAPI-000000?style=for-the-badge&logo=fastapi&logoColor=009688)

**Games & Design**
![Unity](https://img.shields.io/badge/-Unity-000000?style=for-the-badge&logo=unity&logoColor=FFFFFF)
![C#](https://img.shields.io/badge/-C%23-000000?style=for-the-badge&logo=csharp&logoColor=239120)
![Blender](https://img.shields.io/badge/-Blender-000000?style=for-the-badge&logo=blender&logoColor=E87D0D)
![Figma](https://img.shields.io/badge/-Figma-000000?style=for-the-badge&logo=figma&logoColor=F24E1E)

**Tooling**
![Git](https://img.shields.io/badge/-Git-000000?style=for-the-badge&logo=git&logoColor=F05032)
![Vite](https://img.shields.io/badge/-Vite-000000?style=for-the-badge&logo=vite&logoColor=646CFF)
![Vitest](https://img.shields.io/badge/-Vitest-000000?style=for-the-badge&logo=vitest&logoColor=6E9F18)
![Vercel](https://img.shields.io/badge/-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=FFFFFF)

Also comfortable with C/C++, Linux, and networking (FortiGate, Cisco VLAN/trunk, Wireshark) from my internship at ISKI's IT department.

<br>

## <img src="assets/pill-now.svg" alt="Right Now" height="32">

- 📱 Growing WhoDat on Google Play
- 🎬 Building BurakBox
- 🍳 Preparing Night Shift Diner's Steam page
- 💼 Open to full-time frontend / full-stack roles: Istanbul, hybrid or remote, open to relocation

<br>

## <img src="assets/pill-links.svg" alt="Links" height="32">

<p>
  <a href="https://www.burakkutlu.com"><img alt="Portfolio: burakkutlu.com" src="https://img.shields.io/badge/portfolio-burakkutlu.com-000000?style=for-the-badge"></a>
  <a href="https://www.linkedin.com/in/brkktl/"><img alt="LinkedIn: brkktl" src="https://img.shields.io/badge/LinkedIn-brkktl-000000?style=for-the-badge&logo=linkedin&logoColor=0A66C2"></a>
  <a href="https://letterboxd.com/burak_kutlu/"><img alt="Letterboxd: burak_kutlu" src="https://img.shields.io/badge/Letterboxd-burak__kutlu-000000?style=for-the-badge&logo=letterboxd&logoColor=00E054"></a>
  <a href="mailto:bkutlu2003@gmail.com"><img alt="E-mail: bkutlu2003@gmail.com" src="https://img.shields.io/badge/e--mail-bkutlu2003@gmail.com-000000?style=for-the-badge&logo=gmail&logoColor=EA4335"></a>
  <a href="https://www.burakkutlu.com/cv/Burak_Kutlu_CV_EN.pdf"><img alt="CV (English, PDF)" src="https://img.shields.io/badge/CV-English-000000?style=for-the-badge"></a>
  <a href="https://www.burakkutlu.com/cv/Burak_Kutlu_CV_TR.pdf"><img alt="CV (Turkish, PDF)" src="https://img.shields.io/badge/CV-Türkçe-000000?style=for-the-badge"></a>
</p>

<br>

---

## Türkçe

### <img src="assets/pill-hakkimda.svg" alt="Hakkımda" height="32">

İstanbul'da yaşayan bir frontend web geliştiriciyim; İstanbul Gelişim Üniversitesi Bilgisayar Mühendisliği mezunuyum (2026). React, Next.js, TypeScript ve Supabase ile gerçek zamanlı web uygulamaları, tarayıcıda çalışan araçlar ve masaüstü yazılımlar geliştiriyorum. Arayüz kadar kullanıcının hiç görmediği kısımları da önemsiyorum: race condition'lar, oturum güvenliği ve performans.

Şubat 2025 – Ekim 2026 arasında **Solviba**'da yarı zamanlı, uzaktan frontend geliştirici olarak çalıştım. Python ile masaüstü uygulamaları (NovaStream, PixVault, LeRename) yazıyorum, 3 kişilik bağımsız bir ekiple Unity'de oyun geliştiriyorum (Night Shift Diner). İSKİ Bilgi İşlem stajımdan Linux ve ağ deneyimim var; İstanbul Üniversitesi'nde Grafik Tasarım okuyorum.

**Tam zamanlı frontend / full-stack pozisyonlarına açığım (İstanbul, hibrit veya uzaktan, taşınmaya açık).**

### <img src="assets/pill-projelerim.svg" alt="Projelerim" height="32">

- **🎭 WhoDat (KimBu):** "Ben Kimim?" parti oyununun gerçek zamanlı, çok oyunculu sürümü; 2–6 oyuncu 6 karakterlik harf+rakam kodla aynı odaya katılır. Sunucu yetkili oyun motoru, serverless'ta optimistic locking, HMAC imzalı oturum çerezi, 582 Vitest testi + Playwright E2E. Tamamlandı, webde ve Google Play'de yayında; repo private.
  [Webde oyna](https://whodat.burakkutlu.com) · [Google Play](https://play.google.com/store/apps/details?id=com.burakkutlu.kimbu) · [Proje sayfası](https://www.burakkutlu.com/projeler/whodat/)
- **🎬 BurakBox:** Letterboxd geçmişinle 12 bilinen film listesinden ne kadarını izlediğini gösteren film, dizi, anime ve kitap takip platformu (FastAPI, PostgreSQL). Geliştiriliyor; repo private.
  [Önizleme](https://burakbox.burakkutlu.com) · [Proje sayfası](https://www.burakkutlu.com/projeler/burakbox/)
- **🍳 Night Shift Diner:** Gece vardiyasında bir restoranda geçen birinci şahıs psikolojik korku oyunu (Unity, C#). Oynanış sistemleri, arayüz/HUD, level tasarımı, ışık, ses ve QA. Geliştiriliyor; Steam sayfası yolda.
  [Proje sayfası](https://www.burakkutlu.com/projeler/night-shift-diner/)
- **🐧 LinuxOmnibus:** Sıfırdan iş hazırlığına Türkçe Linux, DevOps ve güvenlik müfredatı: 35 bölüm, 9 kariyer yolu, ~570 komutluk ansiklopedi. Build'siz vanilla JS SPA, service worker ile çevrimdışı. Tamamlandı.
  [Canlı](https://linuxomnibus.burakkutlu.com/) · [Proje sayfası](https://www.burakkutlu.com/projeler/linux-omnibus/) · [Repo](https://github.com/burakkutlu27/LinuxOmnibus)
- **📥 NovaStream:** Windows ve Linux için 1–32 bağlantılı indirme yöneticisi; 6 tarayıcıya eklentiyle video akışı ve altyazı yakalama, Native Messaging köprüsü (Python, PyQt6). Tamamlandı.
  [Proje sayfası](https://www.burakkutlu.com/projeler/novastream/) · [Repo](https://github.com/burakkutlu27/NovaStream)

### Araçlar ve Deneyler

| Proje | Ne yapar | Bağlantılar |
|---|---|---|
| **CSS2Image** | CSS gradyan kodunu tarayıcıda 8K'ya kadar PNG/JPG görsele dönüştürür | [canlı](https://css2img.burakkutlu.com/) · [proje sayfası](https://www.burakkutlu.com/projeler/css2img/) · [repo](https://github.com/burakkutlu27/css2img) |
| **NegaToPos** | Negatif film taramalarını tarayıcıda, sunucuya göndermeden pozitife çevirir | [canlı](https://negatopos.burakkutlu.com/) · [proje sayfası](https://www.burakkutlu.com/projeler/negatopos/) · [repo](https://github.com/burakkutlu27/NegaToPos) |
| **PixVault** | Unsplash / Bing / Pexels'ten görsel toplayan, tekrarları eleyen yerel veri seti kasası | [proje sayfası](https://www.burakkutlu.com/projeler/pixvault/) · [repo](https://github.com/burakkutlu27/PixVault) |
| **LeRename** | Fatura/makbuz klasörlerinde görselleri ait oldukları PDF'in adıyla toplu yeniden adlandırır | [proje sayfası](https://www.burakkutlu.com/projeler/lerename/) · [repo](https://github.com/burakkutlu27/LeRename) |

### Solviba Müşteri Projeleri (frontend)

| Proje | Ne yapar | Bağlantılar |
|---|---|---|
| **Cordelia** | Klinik dokümantasyon için yapay zekâ asistanlı tıbbi yönetim paneli | [canlı](https://cordelia.app/) · [proje sayfası](https://www.burakkutlu.com/projeler/cordelia/) |
| **Keeva** | Notları yapay zekâyla özet, çalışma kartı ve teste dönüştüren not uygulaması | [canlı](https://www.keevanotes.com/) · [proje sayfası](https://www.burakkutlu.com/projeler/keeva/) |
| **Keyboard.gg** | Oyun kontrolcüsü tuşlarını klavyeye eşleyen sihirbaz; Figma'dan React 19'a | [canlı](https://keyboard.gg/wizard/) · [proje sayfası](https://www.burakkutlu.com/projeler/keyboard-gg/) |
| **Creyate** | DTC reklam şablonlarını keşfetme ve Canva/Figma'da düzenlemeye açan SaaS | [proje sayfası](https://www.burakkutlu.com/projeler/creyate/) |

### <img src="assets/pill-teknolojiler.svg" alt="Teknolojiler ve Araçlar" height="32">

- **Frontend:** TypeScript, JavaScript, React, Next.js, Tailwind CSS, HTML5, CSS3
- **Backend ve veri:** Supabase, PostgreSQL, Python, FastAPI
- **Oyun ve tasarım:** Unity, C#, Blender, Figma
- **Araçlar:** Git, Vite, Vitest, Vercel
- **Diğer:** C/C++, Linux ve ağ (FortiGate, Cisco VLAN/trunk, Wireshark), İSKİ Bilgi İşlem stajından

### <img src="assets/pill-ugrasiyorum.svg" alt="Nelerle Uğraşıyorum" height="32">

- 📱 WhoDat'ı Google Play'de büyütüyorum
- 🎬 BurakBox'ı geliştiriyorum
- 🍳 Night Shift Diner'ın Steam sayfasını hazırlıyoruz
- 💼 Tam zamanlı frontend / full-stack pozisyonlarına açığım

### <img src="assets/pill-baglantilar.svg" alt="Bağlantılar" height="32">

[Portföy](https://www.burakkutlu.com/hakkinda/) · [LinkedIn](https://www.linkedin.com/in/brkktl/) · [Letterboxd](https://letterboxd.com/burak_kutlu/) · [E-posta](mailto:bkutlu2003@gmail.com) · [CV (TR)](https://www.burakkutlu.com/cv/Burak_Kutlu_CV_TR.pdf) · [CV (EN)](https://www.burakkutlu.com/cv/Burak_Kutlu_CV_EN.pdf)
