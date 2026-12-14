<template>
  <article
    v-if="!!ad?.url?.length"
    class="group h-full"
    :class="{ 'opacity-50': isLoading }"
  >
    <a
      :href="ad.url"
      target="_blank"
      rel="noopener noreferrer"
      class="block h-full rounded-xl focus:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2"
    >
      <div
        class="flex h-full flex-col overflow-hidden rounded-xl border bg-card text-card-foreground shadow-sm transition-all duration-200 group-hover:-translate-y-0.5 group-hover:border-primary/70 group-hover:shadow-md"
      >
        <div
          class="flex items-center justify-between gap-2 border-b bg-muted/40 px-4 py-3"
        >
          <img
            class="h-8 w-auto max-w-[130px] object-contain"
            :src="imagePath"
            :alt="ad?.website"
          />
          <ExternalLink
            class="h-4 w-4 shrink-0 text-muted-foreground opacity-0 transition-opacity group-hover:opacity-100"
          />
        </div>

        <div class="flex flex-1 flex-col gap-3 p-4">
          <div class="flex items-start justify-between gap-2">
            <div class="flex items-baseline gap-1">
              <span class="text-2xl font-bold tracking-tight">{{
                ad?.price
              }}</span>
              <span class="text-sm font-medium text-muted-foreground">€</span>
            </div>
            <Badge v-if="ad?.exceeding" variant="destructive" class="shrink-0">
              +{{ ad?.exceeding }}€
            </Badge>
          </div>

          <div class="flex flex-wrap items-center gap-2">
            <Badge
              v-if="ad?.roomCount"
              variant="secondary"
              class="font-medium"
            >
              <BedDouble class="h-3.5 w-3.5" />
              {{ ad?.roomCount }} pièce{{ ad?.roomCount > 1 ? "s" : "" }}
            </Badge>
            <Badge v-if="ad?.surface" variant="secondary" class="font-medium">
              <Ruler class="h-3.5 w-3.5" />
              {{ ad?.surface }} m²
            </Badge>
          </div>

          <div class="flex items-center gap-1.5 text-sm text-muted-foreground">
            <MapPin class="h-4 w-4 shrink-0" />
            <span class="truncate">
              <span class="font-medium capitalize text-foreground">{{
                ad?.city
              }}</span>
              <template v-if="ad?.district"> · {{ ad?.district }}</template>
            </span>
          </div>

          <div
            v-if="isFromMap && ad?.blurry"
            class="rounded-md bg-muted px-2.5 py-1.5 text-xs italic text-muted-foreground"
          >
            La localisation par coordonnées de cette annonce est imprécise.
          </div>

          <div
            class="mt-auto flex items-center gap-1.5 border-t pt-3 text-xs text-muted-foreground"
          >
            <Clock class="h-3.5 w-3.5 shrink-0" />
            <span>{{ getDisplayableDate(ad?.createdAt) }}</span>
          </div>
        </div>
      </div>
    </a>
  </article>
</template>

<script lang="ts" setup>
  import { computed, toRefs } from "vue";
  import { RelevantAd } from "@/store/modules/relevantAd/interfaces";
  import { Badge } from "@/shadcn/ui/badge";
  import { BedDouble, Clock, ExternalLink, MapPin, Ruler } from "@lucide/vue";

  const glob = import.meta.glob<{ default: string }>('@/assets/images/*-img.png', { eager: true })
  const images = Object.values(glob).map((image) => image.default)

  const props = defineProps({
    ad: {
      type: Object as () => RelevantAd,
      required: true,
      default: null,
    },
    isLoading: {
      type: Boolean,
      default: false,
    },
    isFromMap: {
      type: Boolean,
      default: false,
    },
  });

  const {
    ad,
    isLoading,
    isFromMap,
  } = toRefs(props);

  const imagePath = computed(() => {
    const website = ad.value?.website;

    if (website) {
      const matchingWebsite = images.find((image) => image.includes(website));

      if (matchingWebsite) return matchingWebsite;
    }

    return images.find((image) => image.includes('default-img')) ?? '';
  });

  const getDisplayableDate = (date?: string): string => {
    if (!date) return "";
    const d = new Date(date);

    const todayDate = new Date();
    const todayDateFormatted = todayDate.toLocaleDateString();
    const yesterdayDate = new Date();
    yesterdayDate.setDate(todayDate.getDate() - 1);
    const yesterdayDateFormatted = yesterdayDate.toLocaleDateString();
    const dayBeforeYesterdayDate = new Date();
    dayBeforeYesterdayDate.setDate(todayDate.getDate() - 2);
    const dayBeforeYesterdayDateFormatted =
      dayBeforeYesterdayDate.toLocaleDateString();

    const dateFormat = d.toLocaleDateString();
    const timeFormat = d.toLocaleTimeString(navigator.language, {
      hour: "2-digit",
      minute: "2-digit",
    });

    return `Vu ${
      dateFormat === todayDateFormatted
        ? "aujourd'hui"
        : dateFormat === yesterdayDateFormatted
        ? "hier"
        : dateFormat === dayBeforeYesterdayDateFormatted
        ? "avant-hier"
        : "le " + dateFormat
    } à ${timeFormat}`;
  };
</script>

