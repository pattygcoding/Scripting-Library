<script setup lang="ts">
import { computed } from "vue";
import { goHome, homeUrl, intercept, languageCards, languageUrl, openLanguage, repoHomeUrl, state } from "../store/session";
import { toggleTheme } from "../store/theme";

// The banner across the top of every screen: the home mark back to pattygcoding.com,
// the way home inside the site, the six language types as links, and the repository
// on GitHub.  It replaces the sidebar the first version had, so the same navigation
// is one tap away from the home page, a language page and a script page alike.
//
// Every entry is a real <a href> built from the same address helpers the cards use, so
// it can be copied, bookmarked or opened in a new tab; a plain left click moves the
// view instead of reloading.
const homeActive = computed<boolean>(() => state.view === "home");

function goHomeClick(event: MouseEvent): void {
    intercept(event, goHome);
}

function goLanguage(event: MouseEvent, slug: string): void {
    intercept(event, () => openLanguage(slug));
}
</script>

<template>
    <header class="shrink-0 bg-ink-900/90 backdrop-blur border-b border-line/5">
        <div class="px-3 sm:px-5 py-2.5 flex flex-wrap items-center gap-3">
            <!-- The home mark on the left: the same house icon, pointed at the same
                 place, as the Turing Machines and Connect Four showcases carry, so
                 every pattygcoding.com project returns to the portfolio from the
                 same corner.  It opens the main site in a new tab, because leaving
                 this dashboard is not what the visitor came for. -->
            <a href="https://pattygcoding.com" target="_blank" rel="noopener" title="pattygcoding.com"
               aria-label="Back to pattygcoding.com"
               class="flex items-center justify-center w-8 h-8 shrink-0 rounded-md bg-ink-950 border border-line/10 text-fg-muted hover:text-accent hover:border-accent/40 transition">
                <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 12l-2 0l9 -9l9 9l-2 0" /> <path d="M5 12v7a2 2 0 0 0 2 2h10a2 2 0 0 0 2 -2v-7" /> <path d="M9 21v-6a2 2 0 0 1 2 -2h2a2 2 0 0 1 2 2v6" /></svg>
            </a>

            <!-- The brand is the way home from anywhere in this site. -->
            <a :href="homeUrl()" @click="goHomeClick" title="Scripting Library - home"
               :class="['flex items-center shrink-0 rounded-md px-2 py-1.5 transition',
                        homeActive ? 'text-accent' : 'text-fg-soft hover:text-accent']">
                <span class="text-sm font-semibold tracking-tight whitespace-nowrap">Scripting <span class="text-accent">Library</span></span>
            </a>

            <!-- The language types.  On a phone the links take their own row under the
                 brand rather than clipping behind the GitHub and theme buttons. -->
            <nav aria-label="Languages"
                 class="order-3 flex w-full md:order-none md:w-auto items-center gap-1 min-w-0 overflow-x-auto menu-scroll">
                <a v-for="group in languageCards" :key="group.slug"
                   :href="languageUrl(group.slug)"
                   :aria-current="group.slug === state.languageSlug ? 'page' : undefined"
                   :title="group.description"
                   :class="['shrink-0 rounded-md px-2.5 py-1.5 text-xs font-medium whitespace-nowrap border transition',
                            group.slug === state.languageSlug
                                ? 'text-accent bg-accent/10 border-accent/30'
                                : 'text-fg-muted border-transparent hover:text-fg hover:bg-line/5']"
                   @click="goLanguage($event, group.slug)">{{ group.name }}</a>
            </nav>

            <div class="ml-auto flex items-center gap-2 shrink-0">
                <!-- The library itself, which the README calls the Scripting-Library. -->
                <a :href="repoHomeUrl" :title="repoHomeUrl" target="_blank" rel="noopener"
                   aria-label="Open the Scripting-Library repository on GitHub"
                   class="flex items-center gap-1.5 rounded-md px-2 py-1.5 text-xs font-medium text-fg-muted border border-line/10 hover:text-accent hover:border-accent/40 transition">
                    <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M9 19c-4.3 1.4 -4.3 -2.5 -6 -3m12 5v-3.5c0 -1 .1 -1.4 -.5 -2c2.8 -.3 5.5 -1.4 5.5 -6a4.6 4.6 0 0 0 -1.3 -3.2a4.2 4.2 0 0 0 -.1 -3.2s-1.1 -.3 -3.5 1.3a12.3 12.3 0 0 0 -6.2 0c-2.4 -1.6 -3.5 -1.3 -3.5 -1.3a4.2 4.2 0 0 0 -.1 3.2a4.6 4.6 0 0 0 -1.3 3.2c0 4.6 2.7 5.7 5.5 6c-.6 .6 -.6 1.2 -.5 2v3.5" /></svg>
                    <span class="hidden sm:inline">Scripting-Library</span>
                </a>
                <button type="button" @click="toggleTheme()" title="Switch colour theme" aria-label="Switch colour theme"
                        class="flex items-center justify-center w-8 h-8 rounded-md bg-ink-950 border border-line/10 text-fg-muted hover:text-accent hover:border-accent/40 transition">
                    <span class="theme-icon-sun flex" aria-hidden="true">
                        <svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M8 12a4 4 0 1 0 8 0a4 4 0 1 0 -8 0" /> <path d="M3 12h1m8 -9v1m8 8h1m-9 8v1m-6.4 -15.4l.7 .7m12.1 -.7l-.7 .7m0 11.4l.7 .7m-12.1 -.7l-.7 .7" /></svg>
                    </span>
                    <span class="theme-icon-moon flex" aria-hidden="true">
                        <svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3c.132 0 .263 0 .393 0a7.5 7.5 0 0 0 7.92 12.446a9 9 0 1 1 -8.313 -12.454l0 .008" /></svg>
                    </span>
                </button>
            </div>
        </div>
    </header>
</template>