<script setup lang="ts">
import DemoPathfinding from '@/components/DemoPathfinding.vue'
import DemoFluid from '@/components/DemoFluid.vue'
import { ref } from 'vue'

const baseUrl = import.meta.env.BASE_URL

const pathCtrl = ref(false)
const fluidCtrl = ref(false)
</script>

<template>
    <div class="page">
        <header class="site-hero">
            <span class="header-name">Trygve Jørgensen</span>
            <img :src="`${baseUrl}images/KvadratProfilbilde.jpeg`" alt="Profilbilde" class="header-photo" />
            <p class="tagline">
                Masterstudent i Datateknologi ved NTNU med spesialisering i effektive
                datasystemer.<br />
                Kan fullstack, liker backend, <em>elsker utfordringer</em>
            </p>
        </header>

        <main class="flex flex-col gap-20">
            <!-- Experience -->
            <section>
                <p class="eyebrow">Erfaring</p>
                <div class="exp-list">
                    <div class="exp-row">
                        <span class="exp-company">Bekk</span>
                        <div class="exp-right">
                            <span class="exp-period">Sommer 2026</span>
                            <span class="exp-role">Sommerjobb · Utvikler hos Møller Mobility Group</span>
                        </div>
                    </div>
                    <div class="exp-row">
                        <span class="exp-company">Bekk</span>
                        <div class="exp-right">
                            <span class="exp-period">Sommer 2025</span>
                            <span class="exp-role">Sommerjobb · Utvikler hos NOKUT</span>
                        </div>
                    </div>
                    <div class="exp-row">
                        <span class="exp-company">TIHLDE</span>
                        <div class="exp-right">
                            <span class="exp-period">2024–25</span>
                            <span class="exp-role">Leder for linjeforening · 700+ studenter</span>
                        </div>
                    </div>
                </div>
            </section>

            <!-- Project -->
            <section>
                <p class="eyebrow">Prosjekter</p>
                <div class="project-list">
                    <a href="https://pindex.no" target="_blank" class="project-card">
                        <div class="project-header">
                            <span class="project-name">Pindex.no</span>
                            <span class="project-arrow">↗</span>
                        </div>
                        <p class="project-desc">
                            Digital plattform for studenfrivillighetens pinkultur.
                            Lar brukere se sin egen samling, utføre bildsøk, registrere nye pins og se hvor de ligger an på ledertavlen.
                        </p>
                        <div class="project-tags">
                            
                            <span class="tag">End-to-End</span>
                            <span class="tag">Vektor Embedding</span>
                            <span class="tag">Brukerrettet</span>
                        </div>
                    </a>                 
                    <a href="https://troytyggis55.github.io/SkiVMPublicTransport/" target="_blank" class="project-card">
                        <div class="project-header">
                            <span class="project-name">Ski-VM og Trondheims kollektiv</span>
                            <span class="project-arrow">↗</span>
                        </div>
                        <p class="project-desc">
                            Visualisering av EnTur data som viser hvordan den ekstreme trafikken under Ski-VM 2025 påvirket kollektivsystemet i Trondheim.
                            Se et nettverk av busser bevege seg mellom stopp og hvilket som ble størst utsatt for traffikstopp og forsinkelser.
                        </p>
                        <div class="project-tags">
                            
                            <span class="tag">Data og Analyse</span>
                            <span class="tag">Visualisering</span>
                            <span class="tag">Entur Data</span>
                        </div>
                    </a>
                    <a href="https://chatssb.no" target="_blank" class="project-card">
                        <div class="project-header">
                            <span class="project-name">ChatSSB.no</span>
                            <span class="project-arrow">↗</span>
                        </div>
                        <p class="project-desc">
                            Agentisk chatgrensesnitt som gjør SSBs åpne data dramatisk mer
                            tilgjengelig. Hvem som helst kan nå raskt utforske norsk statistikk uten
                            tekniske forkunnskaper.
                        </p>
                        <div class="project-tags">
                            <span class="tag">Harness Engineering</span>
                            <span class="tag">LLM evaluering</span>
                            <span class="tag">Fullstack</span>
                        </div>
                    </a>
                </div>
            </section>

            <!-- Demos -->
            <section>
                <p class="eyebrow">"Håndlaget" kode anno 2023</p>
                <div class="demos-wrap">
                    <div class="demo-block">
                        <div class="demo-inner">
                            <div class="demo-hd">
                                <span class="demo-name">Pathfinding</span>
                            </div>
                            <DemoPathfinding :show-controls="pathCtrl" />
                            <button
                                class="ctrl-toggle"
                                @click="pathCtrl = !pathCtrl"
                                :aria-expanded="pathCtrl"
                            >
                                {{ pathCtrl ? 'skjul' : 'innstillinger' }}
                            </button>
                        </div>
                    </div>

                    <div class="demo-block">
                        <div class="demo-inner">
                            <div class="demo-hd">
                                <span class="demo-name">Fluid simulations</span>
                            </div>
                            <DemoFluid :show-controls="fluidCtrl" />
                            <button
                                class="ctrl-toggle"
                                @click="fluidCtrl = !fluidCtrl"
                                :aria-expanded="fluidCtrl"
                            >
                                {{ fluidCtrl ? 'skjul' : 'innstillinger' }}
                            </button>
                        </div>
                    </div>
                </div>
            </section>
        </main>

        <footer class="site-footer">
            <div class="footer-contact">
                <p>+47 94 05 05 56</p>
                <a href="mailto:trygveabjo@gmail.com">trygveabjo@gmail.com</a>
            </div>
            <div class="footer-icons">
                <a
                    href="https://github.com/troytyggis55"
                    target="_blank"
                    class="footer-link hover-glow"
                >
                    <img src="/src/svg/github.svg" alt="" class="footer-icon" />
                    <span>GitHub</span>
                </a>
                <a
                    href="https://www.linkedin.com/in/trygve-j%C3%B8rgensen-80b1b9259/"
                    target="_blank"
                    class="footer-link hover-glow"
                >
                    <img src="/src/svg/linkedin.svg" alt="" class="footer-icon" />
                    <span>LinkedIn</span>
                </a>
            </div>
        </footer>
    </div>
</template>

<style scoped>
/* ── Page wrapper ────────────────────────────── */
.page {
    flex: 1;
    display: flex;
    flex-direction: column;
}

.page > main {
    flex: 1;
}

/* ── Hero ────────────────────────────────────── */
.site-hero {
    display: grid;
    grid-template-areas:
        'name'
        'photo'
        'tagline';
    gap: 1.75rem;
    margin-bottom: 5rem;
    margin-top: 5rem;
    padding-bottom: 2rem;
    justify-items: center;
}

.header-name {
    grid-area: name;
    font-family: 'Playfair Display', serif;
    font-size: clamp(3rem, 8vw, 3.2rem);
    font-weight: 900;
    color: var(--color-fg);
    letter-spacing: -0.02em;
    line-height: 1;
}

.header-photo {
    grid-area: photo;
    width: 15rem;
    height: 15rem;
    border-radius: 50%;
    border: 1px solid var(--color-border);
    object-fit: cover;
}

.tagline {
    grid-area: tagline;
    font-family: 'Lora', serif;
    font-size: clamp(1.4rem, 2.5vw, 1.6rem);
    color: rgba(230, 226, 217, 0.8);
    line-height: 1.75;
    max-width: 48ch;
}

@media (min-width: 640px) {
    .site-hero {
        grid-template-areas:
            'name  photo'
            'tagline photo';
        grid-template-columns: 1fr auto;
        align-items: center;
        column-gap: 3rem;
        row-gap: 1.5rem;
        justify-items: left;
    }

    .header-photo {
        width: 17rem;
        height: 17rem;
        align-self: center;
    }
}

/* ── Footer ──────────────────────────────────── */
.site-footer {
    margin-top: 8rem;
    width: 100vw;
    position: relative;
    left: 50%;
    transform: translateX(-50%);
    padding: 1.75rem 2.5rem 4rem;
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center;
    background: rgba(255, 255, 255, 0.03);
    border-top: 1px solid var(--color-border);
}

.footer-contact {
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    gap: 0.1rem;
    font-size: 0.9rem;
    color: rgba(230, 226, 217, 0.59);
    padding-right: 1.5rem;
    justify-self: end;
}

.footer-contact a:hover {
    color: var(--color-fg);
}

.footer-icons {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
    padding-left: 1.5rem;
    border-left: 1px solid var(--color-border);
}

.footer-link {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    font-size: 0.9rem;
    color: rgba(230, 226, 217, 0.59);
    transition: color 0.2s;
}

.footer-link:hover {
    color: var(--color-fg);
}

.footer-icon {
    height: 1.1rem;
    opacity: 0.5;
    transition: opacity 0.2s;
}

.footer-link:hover .footer-icon {
    opacity: 0.9;
}

/* ── Shared ─────────────────────────────────── */
.eyebrow {
    font-family: 'Lora', serif;
    font-size: 1rem;
    font-weight: 400;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--color-amber);
    opacity: 0.8;
    margin-bottom: 1.25rem;
}

.tagline em {
    font-style: italic;
    color: var(--color-fg);
}

/* ── Experience ──────────────────────────────── */
.exp-list {
    border-top: 1px solid var(--color-border);
}

.exp-row {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 1rem;
    padding: 2rem 0;
    border-bottom: 1px solid var(--color-border);
}

.exp-company {
    font-family: 'Playfair Display', serif;
    font-size: clamp(1.3rem, 2.5vw, 2rem);
    font-weight: 700;
    color: var(--color-fg);
    letter-spacing: -0.01em;
}

.exp-right {
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    gap: 0.15rem;
    min-width: 0;
    text-align: right;
}

.exp-company {
    flex-shrink: 0;
}

@media (max-width: 639px) {
    .exp-row {
        flex-direction: column;
        gap: 0.5rem;
    }

    .exp-right {
        align-items: flex-start;
        text-align: left;
    }
}

.exp-period {
    font-family: 'Lora', serif;
    font-size: 1rem;
    color: var(--color-amber);
    opacity: 0.75;
    letter-spacing: 0.05em;
}

.exp-role {
    font-size: 1rem;
    color: rgba(230, 226, 217, 0.65);
    font-style: italic;
}

/* ── Projects ──────────────────────────────────── */
.project-list {
    display: flex;
    flex-direction: column;
    gap: 1.5rem;
}

.project-card {
    display: flex;
    flex-direction: column;
    text-decoration: none;
    padding: 2rem 2.25rem;
    border: 1px solid var(--color-border);
    background: rgba(255, 255, 255, 0.02);
    transition:
        background 0.25s,
        border-color 0.25s;
    min-height: 16rem;
}

.project-card:hover {
    background: rgba(255, 255, 255, 0.04);
    border-color: rgba(66, 184, 131, 0.35);
}

.project-header {
    display: flex;
    align-items: baseline;
    gap: 0.5rem;
    margin-bottom: 0.9rem;
}

.project-name {
    font-family: 'Playfair Display', serif;
    font-size: clamp(1.6rem, 3.5vw, 2.4rem);
    font-weight: 700;
    color: var(--color-fg);
    letter-spacing: -0.02em;
}

.project-arrow {
    font-size: 1.3rem;
    color: var(--color-amber);
    transition: transform 0.2s;
}

.project-card:hover .project-arrow {
    transform: translate(3px, -3px);
}

.project-desc {
    font-size: 0.95rem;
    color: rgba(230, 226, 217, 0.55);
    line-height: 1.7;
    max-width: 58ch;
}

.project-tags {
    display: flex;
    gap: 0.5rem;
    flex-wrap: wrap;
    margin-top: auto;
    padding-top: 1.25rem;
}

.tag {
    font-family: 'Lora', serif;
    font-size: 0.62rem;
    font-weight: 400;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    padding: 0.2rem 0.6rem;
    color: var(--color-amber);
    border: 1px solid rgba(66, 184, 131, 0.2);
}

/* ── Demos ───────────────────────────────────── */
.demos-wrap {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1.5rem;
}

@media (min-width: 1280px) {
    .demos-wrap {
        grid-template-columns: 1fr 1fr;
        gap: 2rem;
    }
}

.demo-block {
    display: flex;
    flex-direction: column;
    border: 1px solid var(--color-border);
    padding: 1.5rem;
}

.demo-inner {
    max-width: 448px;
    display: flex;
    flex-direction: column;
    gap: 1.25rem;
    align-self: center;
}

.demo-hd {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.demo-name {
    font-family: 'Playfair Display', serif;
    font-size: 1.5rem;
    font-weight: 700;
    color: var(--color-fg);
    letter-spacing: -0.01em;
}

.ctrl-toggle {
    font-family: 'Lora', serif;
    font-size: 0.8rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--color-amber);
    border: 1px solid var(--color-border);
    opacity: 0.8;
    background: none;
    cursor: pointer;
    padding: 1em;
    transition: opacity 0.2s;
    align-self: center;
}

.ctrl-toggle:hover {
    opacity: 1;
}
</style>

<style>
.hover-glow {
    transition: filter 0.2s;
}

.hover-glow:hover {
    filter: drop-shadow(0 0 8px rgba(230, 226, 217, 0.6));
}
</style>
