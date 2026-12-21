<script setup lang="ts">
import { computed } from "vue";
import { renderMarkdown } from "../markdown";
import { currentLanguage, goHome, homeUrl, intercept, languageDocs, repoLanguageUrl, searchPlaceholder, setQuery, state, visibleScripts } from "../store/session";
import ScriptCard from "./ScriptCard.vue";

// One language's page: everything its folder holds, as cards, with the folder's own
// README available underneath.  The search box here filters just this folder.
const group = computed(() => currentLanguage.value);
const renderedLanguageDocs = computed<string>(() => renderMarkdown(languageDocs.value));

function homeClick(event: MouseEvent): void {
    intercept(event, goHome);
}
</script>

<template>
    <main class="flex-1 min-h-0 overflow-y-auto">
        <div class="mx-auto w-full max-w-6xl px-3 sm:px-6 py-6 sm:py-8">
            <nav aria-label="Breadcrumb" class="micro text-fg-dim flex items-center gap-2">
                <a :href="homeUrl()" class="hover:text-accent transition" @click="homeClick">Home</a>
                <span aria-hidden="true">/</span>
                <span class="text-fg-soft">{{ group?.name ?? "" }}</span>
            </nav>

            <header class="mt-4 flex items-start gap-4">
                <span class="mt-1 w-1 self-stretch rounded-full shrink-0" :style="{ backgroundColor: group?.color }" aria-hidden="true"></span>
                <div class="min-w-0">
                    <div class="flex items-center gap-3 flex-wrap">
                        <h1 class="text-2xl sm:text-3xl font-semibold tracking-tight text-fg-strong">{{ group?.name }}</h1>
                        <span v-if="group" class="lang-tag" :title="group.name + ' scripts'">{{ group.extension }}</span>
                        <span class="micro text-fg-dim">{{ group?.count }} script{{ group?.count === 1 ? "" : "s" }}</span>
                    </div>
                    <p class="mt-2 text-sm leading-relaxed text-fg-soft max-w-3xl">{{ group?.description }}</p>
                    <a v-if="repoLanguageUrl" :href="repoLanguageUrl" :title="repoLanguageUrl" target="_blank" rel="noopener"
                       class="mt-2 inline-flex items-center gap-1.5 text-[11px] font-mono text-fg-dim hover:text-accent transition">
                        <span class="flex shrink-0" aria-hidden="true">
                            <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 19c-4.3 1.4 -4.3 -2.5 -6 -3m12 5v-3.5c0 -1 .1 -1.4 -.5 -2c2.8 -.3 5.5 -1.4 5.5 -6a4.6 4.6 0 0 0 -1.3 -3.2a4.2 4.2 0 0 0 -.1 -3.2s-1.1 -.3 -3.5 1.3a12.3 12.3 0 0 0 -6.2 0c-2.4 -1.6 -3.5 -1.3 -3.5 -1.3a4.2 4.2 0 0 0 -.1 3.2a4.6 4.6 0 0 0 -1.3 3.2c0 4.6 2.7 5.7 5.5 6c-.6 .6 -.6 1.2 -.5 2v3.5" /></svg>
                        </span>
                        <span class="truncate min-w-0">View {{ group?.folder }} on GitHub</span>
                    </a>
                </div>
            </header>

            <div class="mt-6">
                <input type="search" :placeholder="searchPlaceholder" :value="state.query"
                       :aria-label="'Search ' + (group?.name ?? '') + ' scripts'"
                       @input="setQuery(($event.target as HTMLInputElement).value)"
                       class="w-full sm:max-w-md bg-ink-900 border border-line/10 rounded-md px-3 py-2.5 text-sm text-fg
                              placeholder:text-hint focus:outline-none focus:border-accent/60 focus:ring-1 focus:ring-accent/20 transition" />
            </div>

            <div v-if="visibleScripts.length" class="mt-4 grid gap-3 sm:grid-cols-2 lg:grid-cols-3">
                <ScriptCard v-for="item in visibleScripts" :key="item.id" :item="item" />
            </div>
            <p v-else class="mt-6 text-sm text-fg-muted">
                {{ state.query.trim() ? "No scripts in this folder match that search." : "This folder holds no scripts yet." }}
            </p>

            <!-- The folder's own README: the overview that sits above the individual
                 scripts on GitHub, kept behind a toggle so the cards lead the page. -->
            <details v-if="languageDocs" class="mt-8 rounded-lg bg-ink-900 border border-line/5 overflow-hidden">
                <summary class="px-4 py-3 cursor-pointer text-sm font-medium text-fg-soft hover:text-accent transition">
                    Read the {{ group?.name }} folder README
                </summary>
                <div class="doc-markdown max-h-[32rem] overflow-auto border-t border-line/5 bg-ink-850 p-4 text-[12.5px] leading-relaxed text-fg-soft" v-html="renderedLanguageDocs"></div>
            </details>
        </div>
    </main>
</template>