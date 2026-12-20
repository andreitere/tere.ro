<script setup lang="ts">
defineProps<{
  centered?: boolean
}>()

const navItems = [
  { to: '/about', label: 'About' },
  { to: '/blog', label: 'Blog' },
  { to: '/projects', label: 'Projects' },
]
</script>

<template>
  <nav
    aria-label="Main navigation"
    class="flex py-3"
    :class="{ 'justify-center': centered }"
  >
    <div class="flex max-w-full items-center gap-0.5 sm:gap-1">
      <NuxtLink
        to="/"
        aria-label="tere.ro home"
        exact-active-class="bg-primary/10"
        class="mr-1 inline-flex min-h-11 min-w-11 shrink-0 items-center justify-center gap-2 rounded-md px-2 font-mono text-sm font-bold text-foreground hover:bg-primary/10 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-foreground sm:mr-2 sm:px-2.5"
      >
        <img src="/favicon.svg" alt="" width="28" height="28" class="size-7" />
        <span class="hidden sm:inline">tere.ro</span>
      </NuxtLink>
      <NuxtLink
        v-for="item in navItems"
        :key="item.to"
        :to="item.to"
        exact-active-class="bg-primary/10 font-bold"
        class="inline-flex min-h-11 items-center whitespace-nowrap rounded-md px-2.5 font-mono text-xs text-foreground hover:bg-primary/10 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-foreground sm:px-3.5 sm:text-sm"
      >
        {{ item.label }}
      </NuxtLink>
    </div>
  </nav>
</template>
