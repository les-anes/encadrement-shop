<template>
  <div
    class="flex min-h-[100dvh] flex-col items-center justify-center gap-5 bg-background px-4 text-center"
  >
    <p class="text-7xl font-bold tracking-tight text-foreground sm:text-9xl">
      404
    </p>
    <div class="space-y-1">
      <h1 class="text-xl font-semibold tracking-tight">Page introuvable</h1>
      <p class="text-sm text-muted-foreground">
        La page que tu cherches n'existe pas ou a été déplacée.
      </p>
    </div>
    <Button as-child>
      <router-link to="/">
        <House class="h-4 w-4" />
        Retour à l'accueil
      </router-link>
    </Button>
  </div>
</template>

<script lang="ts" setup>
  import { House } from "@lucide/vue";
  import { Button } from "@/shadcn/ui/button";
</script>
