<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Maxime VATBLE | Indie Game Dev</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;700&display=swap');

        /* ===== BASE ===== */
        *, *::before, *::after { box-sizing: border-box; }

        body {
            margin: 0;
            overflow-x: hidden;
            background-color: #080810;
            color: #dde1f0;
            font-family: 'Space Grotesk', sans-serif;
        }

        /* ===== LAVA LAMP BACKGROUND ===== */
        .lava-bg {
            position: fixed;
            inset: 0;
            z-index: -1;
            background: #080810;
            overflow: hidden;
        }

        .blob {
            position: absolute;
            border-radius: 50%;
            will-change: transform;
        }

        .blob-1 {
            width: 650px; height: 650px;
            background: radial-gradient(circle at 40% 40%, #3730a3 0%, transparent 70%);
            top: -180px; left: -200px;
            filter: blur(70px);
            opacity: 0.30;
            animation: drift1 26s ease-in-out infinite alternate;
        }
        .blob-2 {
            width: 500px; height: 500px;
            background: radial-gradient(circle at 50% 50%, #0e7490 0%, transparent 70%);
            top: 35%; right: -120px;
            filter: blur(60px);
            opacity: 0.24;
            animation: drift2 20s ease-in-out infinite alternate;
        }
        .blob-3 {
            width: 580px; height: 580px;
            background: radial-gradient(circle at 50% 50%, #5b21b6 0%, transparent 70%);
            bottom: -150px; left: 15%;
            filter: blur(75px);
            opacity: 0.26;
            animation: drift3 30s ease-in-out infinite alternate;
        }
        .blob-4 {
            width: 380px; height: 380px;
            background: radial-gradient(circle at 50% 50%, #1d4ed8 0%, transparent 70%);
            top: 55%; right: 25%;
            filter: blur(55px);
            opacity: 0.20;
            animation: drift4 22s ease-in-out infinite alternate;
        }
        .blob-5 {
            width: 320px; height: 320px;
            background: radial-gradient(circle at 50% 50%, #6d28d9 0%, transparent 70%);
            top: 18%; left: 38%;
            filter: blur(60px);
            opacity: 0.18;
            animation: drift5 34s ease-in-out infinite alternate;
        }

        @keyframes drift1 {
            0%   { transform: translate(0, 0) scale(1); }
            40%  { transform: translate(90px, 70px) scale(1.08); }
            100% { transform: translate(50px, 180px) scale(0.96); }
        }
        @keyframes drift2 {
            0%   { transform: translate(0, 0) scale(1); }
            50%  { transform: translate(-70px, 110px) scale(1.12); }
            100% { transform: translate(-30px, -70px) scale(0.92); }
        }
        @keyframes drift3 {
            0%   { transform: translate(0, 0) scale(1); }
            45%  { transform: translate(80px, -50px) scale(1.06); }
            100% { transform: translate(-45px, 65px) scale(1.15); }
        }
        @keyframes drift4 {
            0%   { transform: translate(0, 0) scale(1); }
            50%  { transform: translate(-90px, -70px) scale(0.88); }
            100% { transform: translate(70px, 35px) scale(1.08); }
        }
        @keyframes drift5 {
            0%   { transform: translate(0, 0) scale(1); }
            50%  { transform: translate(55px, 90px) scale(1.18); }
            100% { transform: translate(-75px, -50px) scale(0.92); }
        }

        /* ===== WAVE CANVAS ===== */
        #waveCanvas {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            opacity: 0.42;
            pointer-events: none;
            filter: blur(1.2px);
        }

        /* ===== GLASS ===== */
        .glass {
            background: rgba(255, 255, 255, 0.038);
            backdrop-filter: blur(18px);
            -webkit-backdrop-filter: blur(18px);
            border: 1px solid rgba(255, 255, 255, 0.075);
            border-radius: 20px;
        }

        /* ===== NAVBAR ===== */
        .navbar {
            position: fixed;
            top: 0;
            width: 100%;
            z-index: 100;
            background: rgba(8, 8, 18, 0.55);
            backdrop-filter: blur(22px) saturate(1.4);
            -webkit-backdrop-filter: blur(22px) saturate(1.4);
            border-bottom: 1px solid rgba(255, 255, 255, 0.06);
        }

        .nav-inner {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 24px;
            height: 66px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            position: relative;
        }

        .nav-logo {
            font-size: 1.25rem;
            font-weight: 700;
            letter-spacing: -0.05em;
            color: #dde1f0;
            text-decoration: none;
        }

        /* Desktop links */
        .nav-links-desktop {
            display: none;
            align-items: center;
            gap: 2px;
        }
        .nav-link-item {
            padding: 6px 13px;
            border-radius: 8px;
            font-size: 0.83rem;
            font-weight: 500;
            color: #8892b0;
            transition: color 0.2s ease, background 0.2s ease;
            text-decoration: none;
            white-space: nowrap;
        }
        .nav-link-item:hover {
            color: #dde1f0;
            background: rgba(255, 255, 255, 0.07);
        }
        .nav-link-item.cta {
            color: #a5b4fc;
            border: 1px solid rgba(129, 140, 248, 0.28);
            margin-left: 6px;
        }
        .nav-link-item.cta:hover {
            background: rgba(129, 140, 248, 0.12);
            color: #c7d2fe;
        }

        /* Hamburger */
        .nav-hamburger {
            width: 42px; height: 42px;
            border-radius: 10px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            background: rgba(255, 255, 255, 0.05);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 5px;
            cursor: pointer;
            transition: background 0.2s;
            padding: 0;
        }
        .nav-hamburger:hover { background: rgba(255, 255, 255, 0.1); }
        .nav-hamburger span {
            display: block;
            width: 18px; height: 1.8px;
            background: #dde1f0;
            border-radius: 2px;
            transition: transform 0.25s ease, opacity 0.25s ease;
            transform-origin: center;
        }
        .nav-hamburger.is-open span:nth-child(1) { transform: translateY(6.8px) rotate(45deg); }
        .nav-hamburger.is-open span:nth-child(2) { opacity: 0; transform: scaleX(0); }
        .nav-hamburger.is-open span:nth-child(3) { transform: translateY(-6.8px) rotate(-45deg); }

        /* Mobile dropdown */
        .nav-mobile-menu {
            position: absolute;
            top: calc(100% + 10px);
            left: 12px; right: 12px;
            background: rgba(10, 10, 22, 0.88);
            backdrop-filter: blur(30px) saturate(1.5);
            -webkit-backdrop-filter: blur(30px) saturate(1.5);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 16px;
            padding: 8px;
            transform-origin: top center;
            transform: scaleY(0.88) translateY(-8px);
            opacity: 0;
            pointer-events: none;
            transition: transform 0.22s cubic-bezier(0.4,0,0.2,1), opacity 0.22s ease;
            box-shadow: 0 24px 48px rgba(0,0,0,0.55), inset 0 0 0 1px rgba(129,140,248,0.06);
        }
        .nav-mobile-menu.is-open {
            transform: scaleY(1) translateY(0);
            opacity: 1;
            pointer-events: auto;
        }
        .mobile-nav-link {
            display: block;
            padding: 10px 16px;
            border-radius: 10px;
            color: #8892b0;
            font-size: 0.88rem;
            font-weight: 500;
            text-decoration: none;
            transition: background 0.15s, color 0.15s;
        }
        .mobile-nav-link:hover {
            background: rgba(255,255,255,0.07);
            color: #dde1f0;
        }
        .mobile-nav-link.cta {
            color: #a5b4fc;
            border-top: 1px solid rgba(255,255,255,0.07);
            margin-top: 4px;
            padding-top: 14px;
        }

        /* Responsive */
        @media (min-width: 768px) {
            .nav-links-desktop { display: flex; }
            .nav-hamburger { display: none; }
            .nav-mobile-menu { display: none !important; }
        }

        /* ===== HERO ===== */
        .hero-title {
            text-shadow: 0 0 50px rgba(129, 140, 248, 0.25);
        }

        /* ===== SECTIONS ===== */
        section {
            min-height: 100vh;
            padding: 120px 20px 80px;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        /* ===== CARDS ===== */
        .project-card {
            transition: transform 0.35s ease, border-color 0.3s ease, background 0.3s ease;
        }
        .project-card:hover {
            transform: translateY(-7px);
            border-color: rgba(129,140,248,0.35);
            background: rgba(129,140,248,0.03);
        }

        /* ===== SECTION HEADING BAR ===== */
        .section-bar {
            display: inline-block;
            width: 44px; height: 2px;
            background: linear-gradient(90deg, #818cf8, #38bdf8);
            border-radius: 2px;
            flex-shrink: 0;
        }

        /* ===== SCROLLBAR ===== */
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: #080810; }
        ::-webkit-scrollbar-thumb { background: #1e1b4b; border-radius: 3px; }
        ::-webkit-scrollbar-thumb:hover { background: #818cf8; }

        /* ===== HELPERS ===== */
        .accent     { color: #a5b4fc; }
        .accent-sky { color: #7dd3fc; }
        .text-muted { color: #8892b0; }
    </style>

</head>
<body>

<!-- ===== LAVA LAMP BACKGROUND ===== -->
<div class="lava-bg">
    <div class="blob blob-1"></div>
    <div class="blob blob-2"></div>
    <div class="blob blob-3"></div>
    <div class="blob blob-4"></div>
    <div class="blob blob-5"></div>
    <canvas id="waveCanvas"></canvas>
</div>

<!-- ===== NAVBAR ===== -->
<nav class="navbar">
    <div class="nav-inner">
        <a href="#home" class="nav-logo">M.VATBLE</a>

        <!-- Desktop links -->
        <div class="nav-links-desktop">
            <a href="#home"           class="nav-link-item">Home</a>
            <a href="#experience"     class="nav-link-item">Expériences</a>
            <a href="#education"      class="nav-link-item">Formation</a>
            <a href="#certifications" class="nav-link-item">Certifications</a>
            <a href="#skills"         class="nav-link-item">Compétences</a>
            <a href="#projects"       class="nav-link-item">Projets</a>
            <a href="#contact"        class="nav-link-item cta">Contact</a>
        </div>

        <!-- Mobile hamburger -->
        <button class="nav-hamburger" id="menuBtn" aria-label="Ouvrir le menu" aria-expanded="false">
            <span></span>
            <span></span>
            <span></span>
        </button>

        <!-- Mobile dropdown -->
        <div class="nav-mobile-menu" id="navMenu" role="menu">
            <a href="#home"           class="mobile-nav-link nav-link-custom">Home</a>
            <a href="#experience"     class="mobile-nav-link nav-link-custom">Expériences</a>
            <a href="#education"      class="mobile-nav-link nav-link-custom">Formation</a>
            <a href="#certifications" class="mobile-nav-link nav-link-custom">Certifications</a>
            <a href="#skills"         class="mobile-nav-link nav-link-custom">Compétences</a>
            <a href="#projects"       class="mobile-nav-link nav-link-custom">Projets</a>
            <a href="#contact"        class="mobile-nav-link cta nav-link-custom">Contact</a>
        </div>
    </div>
</nav>

<!-- ===== PAGE CONTENT ===== -->
<div class="max-w-5xl mx-auto px-4">

    <!-- HERO -->
    <section id="home" class="text-center md:text-left">
        <div class="grid grid-cols-1 md:grid-cols-2 gap-12 items-center">
            <div class="space-y-5">
                <span class="accent font-bold tracking-[0.3em] uppercase text-xs">Future Indie Developer</span>
                <h1 class="text-6xl md:text-8xl font-black leading-none hero-title">
                    MAXIME<br><span class="accent">VATBLE</span>
                </h1>
                <p class="text-muted max-w-xl text-lg font-light leading-relaxed">
                    Passion fuels performance. I build worlds where everyone finds fun.
                    With a blend of creativity and code, I'm crafting the next generation of indie games.
                </p>
                <div class="flex flex-wrap gap-4 pt-4 justify-center md:justify-start">
                    <a href="#projects" class="px-8 py-3.5 bg-indigo-700 hover:bg-indigo-600 rounded-full font-bold transition-all hover:scale-105 text-sm text-white">
                        View My Worlds
                    </a>
                </div>
            </div>
            <div class="mx-auto md:ml-auto md:mr-0">
                <div class="glass p-2 border border-white/10 rounded-3xl max-w-sm">
                    <img src="CVPFP.png" alt="Maxime VATBLE" class="w-full h-auto object-cover rounded-3xl shadow-lg" />
                </div>
            </div>
        </div>
    </section>

    <!-- FORMATION -->
    <section id="education">
        <h2 class="text-4xl font-bold mb-12 flex items-center gap-4">
            <span class="section-bar"></span> Études &amp; Formation
        </h2>
        <div class="grid md:grid-cols-2 gap-8">

            <div class="glass p-8 border-l-4 border-indigo-500">
                <span class="accent text-sm font-bold">2026 — Aujourd'hui</span>
                <h3 class="text-2xl font-bold mt-2">IUT Nice Côte d'Azur</h3>
                <p class="accent-sky text-sm font-medium mt-1 italic">Site de Sophia Antipolis · BUT Informatique (3e année)</p>
                <p class="text-muted mt-3 text-sm leading-relaxed">
                    Parcours Réalisation d'applications : conception, développement, validation. Approfondissement du développement logiciel, de la modélisation mathématique, des systèmes distribués et de la virtualisation.
                </p>
                <div class="flex flex-wrap gap-2 mt-4">
                    <span class="px-3 py-1 bg-indigo-500/10 text-indigo-300 text-xs rounded border border-indigo-500/20 italic">Conception &amp; Développement</span>
                    <span class="px-3 py-1 bg-indigo-500/10 text-indigo-300 text-xs rounded border border-indigo-500/20 italic">Systèmes &amp; Modélisation</span>
                </div>
            </div>

            <div class="glass p-8 border-l-4 border-indigo-400/35">
                <span class="accent text-sm font-bold">2024 — 2026</span>
                <h3 class="text-2xl font-bold mt-2">Association Martiniquaise de l'Education Populaire</h3>
                <p class="text-muted mt-2">Formation spécialisée en technologies Web.</p>
                <div class="flex flex-wrap gap-2 mt-4">
                    <span class="px-3 py-1 bg-indigo-500/10 text-indigo-300 text-xs rounded border border-indigo-500/20 italic">Méthodes de Planification</span>
                    <span class="px-3 py-1 bg-indigo-500/10 text-indigo-300 text-xs rounded border border-indigo-500/20 italic">Quasi-totalité de mes langages</span>
                </div>
            </div>

            <div class="glass p-8 border-l-4 border-slate-600">
                <span class="text-muted text-sm font-bold">Septembre 2021 — Juin 2024</span>
                <h3 class="text-2xl font-bold mt-2">Collège/Lycée Saint-Joseph De Cluny</h3>
                <p class="accent-sky text-sm font-medium mt-1 italic">Antenne De Sainte-Luce</p>
                <div class="mt-4 space-y-2">
                    <p class="text-white font-bold text-lg">Baccalauréat général</p>
                    <p class="text-indigo-300/80 text-sm font-medium uppercase tracking-wider">Spécialités : Mathématiques, Physiques</p>
                    <p class="text-slate-300 text-sm">Niveau : <span class="text-indigo-300 font-bold">Mention Assez-Bien</span></p>
                </div>
                <div class="flex flex-wrap gap-2 mt-4">
                    <span class="px-3 py-1 bg-white/5 text-muted text-[10px] uppercase rounded border border-white/10 font-bold">Sérieux</span>
                    <span class="px-3 py-1 bg-white/5 text-muted text-[10px] uppercase rounded border border-white/10 font-bold">Détermination</span>
                </div>
            </div>

        </div>
    </section>

    <!-- EXPÉRIENCE -->
    <section id="experience">
        <h2 class="text-4xl font-bold mb-12 flex items-center gap-4">
            <span class="section-bar"></span> Expérience Professionnelle
        </h2>
        <div class="space-y-8">

            <!-- Stage 2 — SAMAC -->
            <div class="glass p-8 border-l-4 border-indigo-500 relative overflow-hidden">
                <div class="flex items-center gap-4 mb-6">
                    <div class="w-12 h-12 bg-white rounded-lg flex items-center justify-center border border-black/10 shrink-0">
                        <span class="text-indigo-600 font-bold text-xs text-center leading-tight">SAMAC</span>
                    </div>
                    <div>
                        <h3 class="text-2xl font-bold text-white">Aéroport de Martinique Aimé Césaire</h3>
                        <p class="text-muted text-sm italic">Stage · Seconde Année (2023 — 2024)</p>
                    </div>
                </div>
                <div class="relative pl-6 border-l border-white/10">
                    <div class="absolute w-3 h-3 bg-indigo-500 rounded-full -left-[6.5px] top-2 shadow-[0_0_10px_rgba(129,140,248,0.6)]"></div>
                    <h4 class="text-xl font-semibold text-white">Administrateur Systèmes &amp; Web</h4>
                    <p class="text-muted text-sm mt-2 leading-relaxed">
                        Mise à jour majeure de l'application Passbolt (v5.1 vers v5.9) et montée de version du parc serveur Debian (v9 vers v13). Gestion du cycle de vie logiciel via la migration d'environnements de pré-production vers la production. Maintenance technique WordPress et développement de plugins (interfaçage CSV vers WSDL).
                    </p>
                    <div class="flex flex-wrap gap-2 mt-4">
                        <span class="px-2 py-1 bg-indigo-500/10 rounded text-[10px] text-indigo-400 uppercase font-bold border border-indigo-500/20">Passbolt</span>
                        <span class="px-2 py-1 bg-indigo-500/10 rounded text-[10px] text-indigo-400 uppercase font-bold border border-indigo-500/20">Debian</span>
                        <span class="px-2 py-1 bg-indigo-500/10 rounded text-[10px] text-indigo-400 uppercase font-bold border border-indigo-500/20">WordPress</span>
                        <span class="px-2 py-1 bg-indigo-500/10 rounded text-[10px] text-indigo-400 uppercase font-bold border border-indigo-500/20">WSDL</span>
                    </div>
                </div>
            </div>

            <!-- Stage 1 — SAMAC -->
            <div class="glass p-8 border-l-4 border-indigo-400/35 relative overflow-hidden">
                <div class="flex items-center gap-4 mb-6">
                    <div class="w-12 h-12 bg-white rounded-lg flex items-center justify-center border border-black/10 shrink-0">
                        <span class="text-indigo-400 font-bold text-xs text-center leading-tight">SAMAC</span>
                    </div>
                    <div>
                        <h3 class="text-2xl font-bold text-white">Aéroport de Martinique Aimé Césaire</h3>
                        <p class="text-muted text-sm italic">Stage · Première Année (2022 — 2023)</p>
                    </div>
                </div>
                <div class="relative pl-6 border-l border-white/10">
                    <div class="absolute w-3 h-3 bg-indigo-400/45 rounded-full -left-[6.5px] top-2"></div>
                    <h4 class="text-xl font-semibold text-white">Technicien Systèmes et Réseaux</h4>
                    <p class="text-muted text-sm mt-2 leading-relaxed">
                        Déploiement et mise à jour de la solution de gestion de mots de passe Passbolt. Sécurisation critique et automatisation des sauvegardes de l'environnement d'impression centralisé via PaperCut. Support à la mise en place d'environnements de test (Préproduction).
                    </p>
                    <div class="flex flex-wrap gap-2 mt-4">
                        <span class="px-2 py-1 bg-white/5 rounded text-[10px] text-muted uppercase font-bold border border-white/10">Passbolt</span>
                        <span class="px-2 py-1 bg-white/5 rounded text-[10px] text-muted uppercase font-bold border border-white/10">PaperCut</span>
                        <span class="px-2 py-1 bg-white/5 rounded text-[10px] text-muted uppercase font-bold border border-white/10">Administration</span>
                    </div>
                </div>
            </div>

            <!-- BeeCee -->
            <div class="glass p-8 border-l-4 border-slate-600 relative overflow-hidden">
                <div class="flex items-center gap-4 mb-6">
                    <div class="w-12 h-12 bg-white rounded-lg flex items-center justify-center border border-black/10 shrink-0">
                        <span class="text-slate-500 font-bold text-xs">BC</span>
                    </div>
                    <div>
                        <h3 class="text-2xl font-bold text-white">BeeCee</h3>
                        <p class="text-muted text-sm italic">Stage · 1 mois (Mars 2022 — Avril 2022)</p>
                    </div>
                </div>
                <div class="relative pl-6 border-l border-white/10">
                    <div class="absolute w-3 h-3 bg-slate-600 rounded-full -left-[6.5px] top-2"></div>
                    <h4 class="text-lg font-semibold text-white">Développeur Web &amp; Graphiste</h4>
                    <p class="text-muted text-sm mt-2 leading-relaxed">
                        Optimisation de l'expérience utilisateur (UX) via l'intégration CSS personnalisée. Création de supports visuels marketing pour la promotion de marques et refonte de menus digitaux.
                    </p>
                    <div class="flex flex-wrap gap-2 mt-3">
                        <span class="text-[10px] accent uppercase font-bold">HTML5 / CSS3</span>
                        <span class="text-[10px] text-muted uppercase font-bold">·</span>
                        <span class="text-[10px] accent uppercase font-bold">Design Graphique</span>
                    </div>
                </div>
            </div>

        </div>
    </section>

    <!-- CERTIFICATIONS -->
    <section id="certifications">
        <h2 class="text-4xl font-bold mb-12 flex items-center gap-4">
            <span class="section-bar"></span> Certifications
        </h2>

        <div class="grid md:grid-cols-2 gap-8">
            <div class="glass p-8 border-l-4 border-indigo-500">
                <span class="accent text-sm font-bold">2025</span>
                <h3 class="text-2xl font-bold mt-2">PIX — Certification Informatique</h3>
                <p class="text-muted mt-2">Maîtrise des compétences numériques et professionnelles.</p>
                <p class="text-sm text-slate-500 mt-4">Résultat : Certifié</p>
            </div>
            <div class="glass p-8 border-l-4 border-sky-500/70">
                <span class="accent-sky text-sm font-bold">2024</span>
                <h3 class="text-2xl font-bold mt-2">Formation Développement Web</h3>
                <p class="text-muted mt-2">Acquis en HTML, CSS, JavaScript et PHP.</p>
                <p class="text-sm text-slate-500 mt-4">Organisme : Association Martiniquaise de l'Education Populaire</p>
            </div>
        </div>

        <h3 class="text-2xl font-bold mt-12 mb-6">Documents PDF</h3>
        <div class="glass p-6 border border-white/10">
            <p class="text-muted mb-4 text-sm">Si l'aperçu est bloqué, ouvrez le PDF directement dans un nouvel onglet.</p>
            <div class="flex flex-wrap gap-4 mb-5">
                <a href="certification-pix-20260106.pdf" target="_blank" rel="noopener"
                   class="accent hover:text-indigo-200 font-bold transition-colors text-sm">
                    ↗ PIX 2026
                </a>
                <a href="certification-pix-20240129.pdf" target="_blank" rel="noopener"
                   class="accent hover:text-indigo-200 font-bold transition-colors text-sm">
                    ↗ PIX 2024
                </a>
            </div>
            <object data="certification-pix-20260106.pdf" type="application/pdf" width="100%" height="520" class="rounded-lg overflow-hidden">
                <p class="text-muted text-sm">Votre navigateur ne peut pas afficher les PDFs.
                    <a href="certification-pix-20260106.pdf" target="_blank" class="accent">Ouvrir en plein écran →</a>
                </p>
            </object>
        </div>
    </section>

    <!-- COMPÉTENCES -->
    <section id="skills" class="items-center text-center">
        <h2 class="text-4xl font-bold mb-16">Affaires Tech : Mes compétences principales</h2>

        <h3 class="text-sm font-bold uppercase tracking-[0.25em] accent mb-8">Coding Languages</h3>
        <div class="grid grid-cols-2 md:grid-cols-4 gap-6 w-full mb-16">
            <div class="glass p-6">
                <div class="h-16 mb-4 flex items-center justify-center">
                    <img src="HTML5_Logo.png" alt="HTML5" class="h-full object-contain">
                </div>
                <h4 class="font-bold">HTML</h4>
                <p class="text-sm text-muted mt-1">Structuring</p>
            </div>
            <div class="glass p-6">
                <div class="h-16 mb-4 flex items-center justify-center">
                    <img src="Css3Logo.png" alt="CSS3" class="h-full object-contain">
                </div>
                <h4 class="font-bold">CSS</h4>
                <p class="text-sm text-muted mt-1">Styling</p>
            </div>
            <div class="glass p-6">
                <div class="h-16 mb-4 flex items-center justify-center">
                    <img src="php_logo.png" alt="PHP" class="h-full object-contain">
                </div>
                <h4 class="font-bold">PHP</h4>
                <p class="text-sm text-muted mt-1">Server-side</p>
            </div>
            <div class="glass p-6">
                <div class="h-16 mb-4 flex items-center justify-center">
                    <img src="JS_LOGO.png" alt="JavaScript" class="h-full object-contain">
                </div>
                <h4 class="font-bold">JavaScript</h4>
                <p class="text-sm text-muted mt-1">Core-tech</p>
            </div>
        </div>

        <h3 class="text-sm font-bold uppercase tracking-[0.25em] accent mb-8">Frameworks</h3>
        <div class="flex flex-wrap justify-center gap-6 w-full">
            <div class="glass p-6 w-full md:w-60">
                <div class="h-16 mb-4 flex items-center justify-center">
                    <img src="logotype.min.svg" alt="Laravel" class="h-full object-contain">
                </div>
                <h4 class="font-bold">Laravel</h4>
                <p class="text-sm text-muted mt-1">Sampling</p>
            </div>
            <div class="glass p-6 w-full md:w-60" style="border-color: rgba(129,140,248,0.2); box-shadow: 0 0 24px rgba(129,140,248,0.07);">
                <div class="h-16 mb-4 flex items-center justify-center">
                    <img src="Tailwind_Logo.png" alt="Tailwind CSS" class="h-full object-contain">
                </div>
                <h4 class="font-bold">Tailwind CSS</h4>
                <p class="text-sm accent mt-1 font-medium italic">Currently used for this website</p>
            </div>
        </div>
    </section>

    <!-- PROJETS -->
    <section id="projects">
        <h2 class="text-4xl font-bold mb-12 flex items-center gap-4">
            <span class="section-bar"></span> Portfolio
        </h2>
        <div class="grid md:grid-cols-2 gap-8">

                <div class="glass p-8 project-card cursor-pointer h-full">
                    <div class="aspect-video overflow-hidden rounded-xl mb-6 border border-white/5 relative">
                        <img src="alpha-project.jpg" alt="Galactic Drift"
                             class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110">
                        <div class="absolute inset-0 flex items-center justify-center">
                            <span class="font-bold opacity-0 group-hover:opacity-100 transition-opacity duration-300 italic bg-black/55 text-indigo-300 px-4 py-2 rounded-full backdrop-blur-sm text-sm">
                                VOIR LE PROJET
                            </span>
                        </div>
                    </div>
                    <h3 class="text-2xl font-bold mb-2 text-slate-200">Galactic Drift</h3>
                    <p class="text-muted mb-4 font-light text-sm">Enter this space platformer game where every star system holds a new adventure.</p>
                    <div class="flex flex-wrap gap-2">
                        <span class="px-3 py-1 bg-white/5 rounded-md text-xs border border-white/10 uppercase text-muted">html / css / php</span>
                        <span class="px-3 py-1 bg-white/5 rounded-md text-xs border border-white/10 uppercase text-muted">javascript</span>
                        <span class="px-3 py-1 bg-white/5 rounded-md text-xs border border-white/10 uppercase text-muted">No mobile support</span>
                    </div>
                </div>



                <div class="glass p-8 project-card cursor-pointer h-full">
                    <div class="aspect-video overflow-hidden rounded-xl mb-6 border border-white/5 relative">
                        <img src="SIOCORE.png" alt="SIO.CORE"
                             class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110">
                        <div class="absolute inset-0 flex items-center justify-center">
                            <span class="font-bold opacity-0 group-hover:opacity-100 transition-opacity duration-300 italic bg-black/55 text-indigo-300 px-4 py-2 rounded-full backdrop-blur-sm text-sm">
                                VOIR LE PROJET
                            </span>
                        </div>
                    </div>
                    <h3 class="text-2xl font-bold mb-2 text-slate-200">SIO.CORE</h3>
                    <p class="text-muted mb-4 font-light text-sm">A 2D Shooting Game with strategy and speed needed to excel.</p>
                    <div class="flex flex-wrap gap-2">
                        <span class="px-3 py-1 bg-white/5 rounded-md text-xs border border-white/10 uppercase text-muted">html / css / php</span>
                        <span class="px-3 py-1 bg-white/5 rounded-md text-xs border border-white/10 uppercase text-muted">Mobile support</span>
                    </div>
                </div>


        </div>
    </section>

    <!-- CONTACT -->
    <section id="contact" class="pb-24">
        <div class="glass p-10 md:p-14 relative overflow-hidden">
            <div class="absolute top-0 left-0 w-full h-px bg-gradient-to-r from-transparent via-indigo-500/60 to-transparent"></div>

            <div class="grid md:grid-cols-2 gap-12 items-start">

                <!-- Left — intro + liens -->
                <div>
                    <h2 class="text-4xl font-bold mb-4">Mission Control</h2>
                    <p class="text-muted mb-8 text-sm leading-relaxed">
                        Prêt à collaborer sur un projet de jeu ou une application web ? Discutons-en.
                    </p>

                    <div class="flex flex-col gap-3">
                        <button id="copyEmailBtn"
                                class="flex items-center gap-3 px-6 py-3 bg-white/5 hover:bg-white/10 border border-white/10 rounded-2xl transition-all group justify-start">
                            <svg class="w-5 h-5 text-white group-hover:text-indigo-400 transition-colors shrink-0"
                                 fill="none" stroke="currentColor" viewBox="0 0 24 24" stroke-width="2">
                                <path stroke-linecap="round" stroke-linejoin="round"
                                      d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/>
                            </svg>
                            <span id="mailText" class="font-medium text-sm">Messagerie</span>
                        </button>

                        <a href="https://github.com/MaximeVTB" target="_blank" rel="noopener"
                           class="flex items-center gap-3 px-6 py-3 bg-white/5 hover:bg-white/10 border border-white/10 rounded-2xl transition-all group justify-start">
                            <svg class="w-5 h-5 text-white group-hover:text-indigo-400 transition-colors shrink-0" fill="currentColor" viewBox="0 0 24 24">
                                <path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.041-1.416-4.041-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/>
                            </svg>
                            <span class="font-medium text-sm">GitHub</span>
                        </a>

                        <a href="https://www.linkedin.com/in/maxime-vatble-53b66434a" target="_blank" rel="noopener"
                           class="flex items-center gap-3 px-6 py-3 bg-white/5 hover:bg-white/10 border border-white/10 rounded-2xl transition-all group justify-start">
                            <svg class="w-5 h-5 text-white group-hover:text-sky-400 transition-colors shrink-0" fill="currentColor" viewBox="0 0 24 24">
                                <path d="M19 0h-14c-2.761 0-5 2.239-5 5v14c0 2.761 2.239 5 5 5h14c2.761 0 5-2.239 5-5v-14c0-2.761-2.239-5-5-5zm-11 19h-3v-11h3v11zm-1.5-12.268c-.966 0-1.75-.79-1.75-1.764s.784-1.764 1.75-1.764 1.75.79 1.75 1.764-.783 1.764-1.75 1.764zm13.5 12.268h-3v-5.604c0-3.368-4-3.113-4 0v5.604h-3v-11h3v1.765c1.396-2.586 7-2.777 7 2.476v6.759z"/>
                            </svg>
                            <span class="font-medium text-sm">LinkedIn</span>
                        </a>
                    </div>
                </div>

                <!-- Right — form -->
                <div>
                    <form id="contactForm" class="space-y-5" novalidate>

                        <div class="space-y-1.5">
                            <label for="cf_name" class="text-xs font-semibold uppercase tracking-widest text-muted">
                                Comment voulez-vous que je vous appelle ?
                            </label>
                            <input
                                id="cf_name" name="name" type="text"
                                placeholder="Votre prénom ou pseudo…"
                                class="w-full bg-white/5 border border-white/10 rounded-xl px-4 py-3 text-sm text-white placeholder-white/25
                                       focus:outline-none focus:border-indigo-500/60 focus:bg-white/8 transition-all"
                                required
                            />
                        </div>

                        <div class="space-y-1.5">
                            <label for="cf_email" class="text-xs font-semibold uppercase tracking-widest text-muted">
                                Adresse mail (pour vous recontacter)
                            </label>
                            <input
                                id="cf_email" name="email" type="email"
                                placeholder="vous@exemple.com"
                                class="w-full bg-white/5 border border-white/10 rounded-xl px-4 py-3 text-sm text-white placeholder-white/25
                                       focus:outline-none focus:border-indigo-500/60 focus:bg-white/8 transition-all"
                                required
                            />
                        </div>

                        <div class="space-y-1.5">
                            <label for="cf_message" class="text-xs font-semibold uppercase tracking-widest text-muted">
                                Dites-moi tout ! :)
                            </label>
                            <textarea
                                id="cf_message" name="message" rows="5"
                                placeholder="Votre message…"
                                class="w-full bg-white/5 border border-white/10 rounded-xl px-4 py-3 text-sm text-white placeholder-white/25
                                       focus:outline-none focus:border-indigo-500/60 focus:bg-white/8 transition-all resize-none"
                                required
                            ></textarea>
                        </div>

                        <button type="submit"
                                class="w-full py-3.5 bg-indigo-700 hover:bg-indigo-600 active:scale-95 rounded-xl font-bold text-sm text-white
                                       transition-all flex items-center justify-center gap-2 group">
                            <span id="cfBtnText">Envoyer le message</span>
                            <svg class="w-4 h-4 group-hover:translate-x-1 transition-transform" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M6 12h12M13 7l5 5-5 5"/>
                            </svg>
                        </button>

                        <p id="cfFeedback" class="text-xs text-center text-indigo-300 hidden"></p>

                    </form>
                </div>

            </div>
        </div>
    </section>

</div><!-- end max-w-5xl -->

<footer class="py-8 text-center text-slate-600 text-sm border-t border-white/5">
    &copy; 2024 Maxime VATBLE. All rights reserved. | Built for the stars.
</footer>

<script>
    // ===== MARCHING SQUARES TOPO =====
    const waveCanvas = document.getElementById('waveCanvas');
    const wctx = waveCanvas.getContext('2d');

    function resizeWaveCanvas() {
        waveCanvas.width  = window.innerWidth;
        waveCanvas.height = window.innerHeight;
    }
    resizeWaveCanvas();
    window.addEventListener('resize', resizeWaveCanvas);

    let topoTime = 0;
    const CS = 10; // grid cell size in pixels

    // Fractal noise field (same approach as the reference snippet)
    function field(x, y, t) {
        let v = 0;
        v += Math.sin(x * 0.006  + t * 0.8)  * 25;
        v += Math.cos(y * 0.007  - t * 0.6)  * 25;
        v += Math.sin((x + y) * 0.004 + t * 0.5) * 35;
        v += Math.cos(Math.sqrt(x * x + y * y) * 0.008 - t * 0.7) * 30;
        v += Math.sin(x * 0.0015 + y * 0.003 + t) * 55;
        return v;
    }

    // Marching squares lookup table
    // Corners: TL*8 + TR*4 + BR*2 + BL*1
    // Edges  : 0=top, 1=right, 2=bottom, 3=left
    const MS_TABLE = [
        [],           //  0 — all out
        [2, 3],       //  1 — BL
        [1, 2],       //  2 — BR
        [1, 3],       //  3 — BR+BL
        [0, 1],       //  4 — TR
        [0, 3, 1, 2], //  5 — TR+BL (saddle)
        [0, 2],       //  6 — TR+BR
        [0, 3],       //  7 — TR+BR+BL
        [0, 3],       //  8 — TL
        [0, 2],       //  9 — TL+BL
        [0, 1, 2, 3], // 10 — TL+BR (saddle)
        [0, 1],       // 11 — TL+BR+BL
        [1, 3],       // 12 — TL+TR
        [1, 2],       // 13 — TL+TR+BL
        [2, 3],       // 14 — TL+TR+BR
        [],           // 15 — all in
    ];

    function lerpEdge(v1, v2, thr) {
        const d = v2 - v1;
        return Math.abs(d) < 1e-9 ? 0.5 : (thr - v1) / d;
    }

    // Portfolio color palette for contour levels
    const PALETTE = [
        [99,  102, 241],
        [129, 140, 248],
        [165, 180, 252],
        [91,  33,  182],
        [109, 40,  217],
        [56,  189, 248],
        [99,  102, 241],
    ];

    // Build contour levels spanning the field's full value range
    const FIELD_MIN = -170, FIELD_MAX = 170, SPACING = 12;
    const LEVELS = [];
    for (let v = FIELD_MIN; v <= FIELD_MAX; v += SPACING) {
        const t  = (v - FIELD_MIN) / (FIELD_MAX - FIELD_MIN);
        const ci = Math.min(Math.floor(t * (PALETTE.length - 1)), PALETTE.length - 2);
        const [r, g, b] = PALETTE[ci];
        LEVELS.push({ thr: v, r, g, b });
    }

    function drawContourLevel(grid, cols, rows, thr, r, g, b) {
        wctx.strokeStyle = `rgba(${r},${g},${b},0.58)`;
        wctx.lineWidth   = 1.0;
        wctx.beginPath();

        for (let row = 0; row < rows - 1; row++) {
            for (let col = 0; col < cols - 1; col++) {
                const x   = col * CS;
                const y   = row * CS;
                const vTL = grid[row][col];
                const vTR = grid[row][col + 1];
                const vBR = grid[row + 1][col + 1];
                const vBL = grid[row + 1][col];

                const idx = (vTL >= thr ? 8 : 0)
                          | (vTR >= thr ? 4 : 0)
                          | (vBR >= thr ? 2 : 0)
                          | (vBL >= thr ? 1 : 0);

                const segs = MS_TABLE[idx];
                if (!segs.length) continue;

                const pts = [
                    { x: x + lerpEdge(vTL, vTR, thr) * CS, y },           // 0 top
                    { x: x + CS, y: y + lerpEdge(vTR, vBR, thr) * CS },   // 1 right
                    { x: x + lerpEdge(vBL, vBR, thr) * CS, y: y + CS },   // 2 bottom
                    { x, y: y + lerpEdge(vTL, vBL, thr) * CS },           // 3 left
                ];

                for (let i = 0; i < segs.length; i += 2) {
                    wctx.moveTo(pts[segs[i]].x, pts[segs[i]].y);
                    wctx.lineTo(pts[segs[i + 1]].x, pts[segs[i + 1]].y);
                }
            }
        }
        wctx.stroke();
    }

    function animateWaves() {
        wctx.clearRect(0, 0, waveCanvas.width, waveCanvas.height);
        topoTime += 0.00065;

        const cols = Math.ceil(waveCanvas.width  / CS) + 2;
        const rows = Math.ceil(waveCanvas.height / CS) + 2;

        // Build scalar field grid once per frame (shared across all levels)
        const grid = [];
        for (let r = 0; r < rows; r++) {
            grid[r] = new Float32Array(cols);
            for (let c = 0; c < cols; c++) {
                grid[r][c] = field(c * CS, r * CS, topoTime);
            }
        }

        // Draw each contour level
        for (let i = 0; i < LEVELS.length; i++) {
            const { thr, r, g, b } = LEVELS[i];
            drawContourLevel(grid, cols, rows, thr, r, g, b);
        }

        requestAnimationFrame(animateWaves);
    }

    requestAnimationFrame(animateWaves);

    // ===== CONTACT FORM =====
    const contactForm = document.getElementById('contactForm');
    const cfFeedback  = document.getElementById('cfFeedback');
    const cfBtnText   = document.getElementById('cfBtnText');

    contactForm.addEventListener('submit', async (e) => {
        e.preventDefault();

        const name    = document.getElementById('cf_name').value.trim();
        const email   = document.getElementById('cf_email').value.trim();
        const message = document.getElementById('cf_message').value.trim();

        // Validation côté client
        const emailRe = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
        if (!name || !email || !message) {
            showFeedback('Merci de remplir tous les champs.', 'error');
            return;
        }
        if (!emailRe.test(email)) {
            showFeedback('Adresse mail invalide.', 'error');
            return;
        }

        // Envoi
        const submitBtn = contactForm.querySelector('button[type="submit"]');
        submitBtn.disabled = true;
        cfBtnText.textContent = 'Envoi en cours…';

        try {
            const formData = new FormData();
            formData.append('name',    name);
            formData.append('email',   email);
            formData.append('message', message);

            const res  = await fetch('contact_submit.php', { method: 'POST', body: formData });
            const data = await res.json();

            if (data.success) {
                cfBtnText.textContent = 'Message envoyé ✓';
                contactForm.querySelectorAll('input, textarea').forEach(el => el.disabled = true);
                showFeedback('Merci ' + name + ' ! Je vous recontacte très vite.', 'success');
            } else {
                cfBtnText.textContent = 'Envoyer le message';
                submitBtn.disabled = false;
                showFeedback(data.error || 'Une erreur est survenue.', 'error');
            }
        } catch (err) {
            cfBtnText.textContent = 'Envoyer le message';
            submitBtn.disabled = false;
            showFeedback('Impossible de joindre le serveur.', 'error');
        }
    });

    function showFeedback(msg, type) {
        cfFeedback.textContent = msg;
        cfFeedback.classList.remove('hidden', 'text-indigo-300', 'text-red-400');
        cfFeedback.classList.add(type === 'success' ? 'text-indigo-300' : 'text-red-400');
    }

    // ===== NAVBAR =====
    const menuBtn = document.getElementById('menuBtn');
    const navMenu = document.getElementById('navMenu');

    function toggleMenu(force) {
        const open = (force !== undefined) ? force : !navMenu.classList.contains('is-open');
        navMenu.classList.toggle('is-open', open);
        menuBtn.classList.toggle('is-open', open);
        menuBtn.setAttribute('aria-expanded', String(open));
    }

    menuBtn.addEventListener('click', (e) => {
        e.stopPropagation();
        toggleMenu();
    });

    document.querySelectorAll('.nav-link-custom').forEach(link => {
        link.addEventListener('click', () => toggleMenu(false));
    });

    document.addEventListener('click', (e) => {
        if (!menuBtn.contains(e.target) && !navMenu.contains(e.target)) {
            toggleMenu(false);
        }
    });

    document.addEventListener('keydown', (e) => {
        if (e.key === 'Escape') toggleMenu(false);
    });

    // ===== SMOOTH SCROLL =====
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
        anchor.addEventListener('click', function (e) {
            const target = document.querySelector(this.getAttribute('href'));
            if (target) {
                e.preventDefault();
                target.scrollIntoView({ behavior: 'smooth' });
            }
        });
    });

    // ===== COPY EMAIL =====
    const copyBtn      = document.getElementById('copyEmailBtn');
    const mailText     = document.getElementById('mailText');
    const emailAddress = 'vatblemaxime@gmail.com';

    copyBtn.addEventListener('click', () => {
        navigator.clipboard.writeText(emailAddress).then(() => {
            copyBtn.style.background  = 'rgba(34,197,94,0.12)';
            copyBtn.style.borderColor = 'rgba(34,197,94,0.35)';
            mailText.textContent      = 'Copié !';
            setTimeout(() => {
                copyBtn.style.background  = '';
                copyBtn.style.borderColor = '';
                mailText.textContent      = 'Messagerie';
            }, 1600);
        });
    });
</script>
</body>
</html>
