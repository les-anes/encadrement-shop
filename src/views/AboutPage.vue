<template>
  <div class="flex min-h-[100dvh] flex-col bg-background">
    <Menu></Menu>
    <main
      class="mx-auto flex w-full max-w-3xl flex-1 flex-col justify-center px-4 py-10 sm:px-6"
    >
      <Card class="w-full">
        <CardHeader>
          <CardTitle class="text-2xl">À propos</CardTitle>
          <CardDescription>
            Sélection d'annonces et encadrement des loyers.
          </CardDescription>
        </CardHeader>
        <CardContent>
          <div class="section space-y-4 text-sm leading-relaxed text-muted-foreground"></div>
        </CardContent>
      </Card>
    </main>
  </div>
</template>

<script lang="ts" setup>
  import Menu from "@/components/menu/Menu.vue";
  import {
    Card,
    CardContent,
    CardDescription,
    CardHeader,
    CardTitle,
  } from "@/shadcn/ui/card";
</script>
