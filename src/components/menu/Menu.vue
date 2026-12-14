<template>
  <header
    class="sticky top-0 z-40 w-full border-b border-border/70 bg-background/80 backdrop-blur supports-[backdrop-filter]:bg-background/60"
  >
    <div
      class="mx-auto flex h-16 w-full max-w-[1600px] items-center gap-3 px-4 sm:px-6"
    >
      <Sheet :open="isPanelOpen" @update:open="isPanelOpen = $event">
        <SheetTrigger as-child>
          <Button
            variant="ghost"
            size="icon"
            class="-ml-2"
            aria-label="Ouvrir le menu"
          >
            <MenuIcon class="h-5 w-5" />
          </Button>
        </SheetTrigger>
        <SheetContent
          side="left"
          class="flex w-[300px] flex-col gap-0 p-0 sm:max-w-[320px]"
        >
          <SheetHeader class="border-b px-6 py-5 pr-12 text-left">
            <SheetTitle class="text-base font-bold tracking-tight">
              SélectionEncadrement
            </SheetTitle>
            <SheetDescription>
              Annonces de location et encadrement des loyers
            </SheetDescription>
          </SheetHeader>
          <nav class="flex flex-col gap-1 p-4">
            <router-link
              to="/"
              class="flex items-center gap-3 rounded-lg px-3 py-2.5 text-sm font-medium transition-colors hover:bg-accent"
              :class="isHomeActive ? 'bg-accent text-foreground' : 'text-muted-foreground'"
              @click="isPanelOpen = false"
            >
              <LayoutList class="h-4 w-4" />
              Sélection d'annonces
            </router-link>
            <a
              href="https://encadrement-loyers.fr"
              target="_blank"
              rel="noopener noreferrer"
              class="flex items-center gap-3 rounded-lg px-3 py-2.5 text-sm font-medium text-muted-foreground transition-colors hover:bg-primary/15 hover:text-foreground"
              @click="isPanelOpen = false"
            >
              <ExternalLink class="h-4 w-4" />
              Encadrement
            </a>
          </nav>
        </SheetContent>
      </Sheet>

      <router-link
        to="/"
        class="text-lg font-bold tracking-tight transition-opacity hover:opacity-80 sm:text-xl"
      >
        SélectionEncadrement
      </router-link>

      <nav class="ml-auto hidden items-center gap-1 md:flex">
        <Button
          as-child
          variant="ghost"
          size="sm"
          :class="isHomeActive ? 'bg-accent text-foreground' : 'text-muted-foreground'"
        >
          <router-link to="/">
            <LayoutList class="h-4 w-4" />
            Annonces
          </router-link>
        </Button>
        <Button
          as-child
          variant="outline"
          size="sm"
          class="border-primary/60 bg-primary/10 hover:bg-primary/20"
        >
          <a
            href="https://encadrement-loyers.fr"
            target="_blank"
            rel="noopener noreferrer"
          >
            <ExternalLink class="h-4 w-4" />
            Encadrement
          </a>
        </Button>
      </nav>
    </div>
  </header>
</template>

<script lang="ts" setup>
  import { computed, ref } from "vue";
  import { useRoute } from "vue-router";
  import { ExternalLink, LayoutList, Menu as MenuIcon } from "@lucide/vue";
  import { Button } from "@/shadcn/ui/button";
  import {
    Sheet,
    SheetContent,
    SheetDescription,
    SheetHeader,
    SheetTitle,
    SheetTrigger,
  } from "@/shadcn/ui/sheet";

  const route = useRoute();
  const isPanelOpen = ref(false);
  const isHomeActive = computed(() => route.name !== "About");
</script>

