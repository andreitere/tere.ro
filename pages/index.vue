<script setup lang="ts">
import MaterialSymbolsGlobe from "~icons/material-symbols/globe";
import GithubIcon from "~icons/mdi/github";
import InstagramIcon from "~icons/uim/instagram";
import FacebookIcon from "~icons/ic/baseline-facebook";
import LinkedinIcon from "~icons/ph/linkedin-logo-bold";
import ArrowRight from "~icons/material-symbols/arrow-right-alt";

const { data: resumeEntry } = await useAsyncData("resume", () =>
  queryCollection("other").where("stem", "=", "other/resume").first()
);
const resume = computed(() => resumeEntry.value?.meta);

const [{ data: latestArticle }, { data: latestProject }] = await Promise.all([
  useAsyncData("home-latest-article", () =>
    queryCollection("blog")
      .where("draft", "=", false)
      .where("category", "<>", "travel")
      .order("date", "DESC")
      .first()
      .then((entry) => ({ entry }))
  ),
  useAsyncData("home-featured-project", () =>
    queryCollection("projects")
      .order("date", "DESC")
      .first()
      .then((entry) => ({ entry }))
  ),
]);

const article = computed(() => latestArticle.value?.entry);
const project = computed(() => latestProject.value?.entry);

const socials = [
  { href: "https://github.com/andreitere", icon: GithubIcon, label: "GitHub" },
  { href: "https://www.instagram.com/andreiterecoasa/", icon: InstagramIcon, label: "Instagram" },
  { href: "https://www.facebook.com/andreiterecoasa/", icon: FacebookIcon, label: "Facebook" },
  { href: "https://www.linkedin.com/in/andrei-terecoasa", icon: LinkedinIcon, label: "LinkedIn" },
  { href: "https://teamcoding.eu/", label: "TeamCoding" },
];

useArticleMeta("resume", resume.value);

// Add WebSite schema for sitelinks search box in Google
useWebsiteSchema();

defineOgImageComponent("tere", {
  headline: "Andrei Terecoasa",
  title: resume.value?.basics.name,
  description: resume.value?.basics.summary,
  theme: "#E67B2E",
  colorMode: "dark",
});
</script>

<template>
  <div class="mx-auto w-full max-w-5xl px-2 pb-12 md:px-4 md:pb-20">
    <Menu />

    <header class="mt-4 grid items-start gap-4 md:mt-12 md:grid-cols-[1fr_auto] md:gap-10">
      <div>
        <h1 class="text-4xl font-bold tracking-tight sm:text-5xl lg:text-6xl" itemprop="name">
          {{ resume?.basics.name }}
        </h1>
        <p class="mt-3 flex flex-wrap items-center gap-x-3 gap-y-1 font-mono text-xs text-muted-foreground sm:text-sm">
          <span class="font-bold text-foreground">Software Engineer</span>
          <span class="inline-flex items-center gap-1.5" itemprop="address">
            <MaterialSymbolsGlobe class="size-4 text-primary" aria-hidden="true" />
            {{ resume?.basics.location.city }}, {{ resume?.basics.location.country }}
          </span>
        </p>
        <p class="mt-4 max-w-[55ch] text-base leading-relaxed text-foreground/90 md:mt-5 md:text-lg" itemprop="description">
          I build software that works. By day, I write JavaScript and Python to solve real problems.
          By night, I break things in my homelab and occasionally put them back together.
        </p>
      </div>
      <img
        src="https://avatars.githubusercontent.com/u/3197966?v=4"
        alt="Andrei Terecoasa"
        width="160"
        height="160"
        class="row-start-1 size-16 rounded-xl border border-border object-cover md:col-start-2 md:size-40"
        itemprop="image"
      />
    </header>

    <div class="mt-7 grid border-y border-border md:mt-12 md:grid-cols-[1.2fr_1fr]">
      <section class="py-5 md:py-7 md:pr-8">
        <h2 class="font-mono text-xs font-bold uppercase tracking-wider text-muted-foreground">Latest writing</h2>
        <NuxtLink
          :to="article ? `/${article.category}/${article.path.split('/').at(-1)}` : '/blog'"
          class="home-link group mt-2 flex items-start justify-between gap-4 text-xl font-semibold leading-snug md:text-2xl"
        >
          {{ article?.title ?? "Blog" }}
          <ArrowRight class="mt-0.5 size-6 shrink-0 text-primary transition-transform motion-safe:group-hover:translate-x-1" aria-hidden="true" />
        </NuxtLink>
        <p v-if="article" class="mt-2 max-w-[65ch] leading-relaxed text-muted-foreground">
          {{ article.description }}
        </p>
      </section>

      <section class="border-t border-border py-5 md:border-l md:border-t-0 md:py-7 md:pl-8">
        <h2 class="font-mono text-xs font-bold uppercase tracking-wider text-muted-foreground">Featured project</h2>
        <NuxtLink
          :to="project?.path ?? '/projects'"
          class="home-link group mt-2 flex items-start justify-between gap-4 text-xl font-semibold leading-snug md:text-2xl"
        >
          {{ project?.title ?? "Projects" }}
          <ArrowRight class="mt-0.5 size-6 shrink-0 text-primary transition-transform motion-safe:group-hover:translate-x-1" aria-hidden="true" />
        </NuxtLink>
        <p v-if="project" class="mt-2 max-w-[65ch] leading-relaxed text-muted-foreground">
          {{ project.description }}
        </p>
      </section>
    </div>

    <section class="mt-9 md:mt-12">
      <h2 class="font-mono text-xs font-bold uppercase tracking-wider text-muted-foreground">About</h2>
      <div class="mt-3 max-w-[68ch] space-y-3 leading-relaxed text-muted-foreground">
        <p>Here you'll find technical deep-dives, debugging war stories, and notes-to-self that might save you a few hours of head-scratching.</p>
        <p>When I'm not staring at a terminal, I'm either chasing light with a camera or watching cars go very fast in circles (F1, specifically).</p>
      </div>
      <ul class="mt-5 flex flex-wrap items-center gap-x-5 gap-y-1">
        <li v-for="social in socials" :key="social.href">
          <a
            :href="social.href"
            target="_blank"
            rel="noopener noreferrer"
            class="home-link inline-flex min-h-11 items-center gap-1.5 text-sm font-medium text-muted-foreground"
            itemprop="sameAs"
          >
            <component :is="social.icon" v-if="social.icon" class="size-4" aria-hidden="true" />
            {{ social.label }}
          </a>
        </li>
      </ul>
    </section>
  </div>
</template>

<style scoped>
.home-link:hover {
  text-decoration: underline;
  text-underline-offset: 0.2em;
}

.home-link:focus-visible {
  outline: 2px solid hsl(var(--foreground));
  outline-offset: 4px;
  border-radius: 2px;
}
</style>
