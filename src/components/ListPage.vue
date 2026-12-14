<template>
  <div
    class="mx-auto w-full max-w-[1600px] flex-1 px-4 pb-12 pt-4 sm:px-6 sm:pt-6"
  >
    <div ref="listPageRef" class="relative">
      <div
        v-if="relevantAds.length"
        class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4"
      >
        <CardItem
          v-for="ad of relevantAds"
          :key="ad._id"
          :ad="ad"
          :isLoading="isLoading"
        />
      </div>

      <div
        v-else-if="isLoading"
        class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4"
      >
        <div
          v-for="index in 8"
          :key="index"
          class="overflow-hidden rounded-xl border bg-card p-4 shadow-sm"
        >
          <div class="flex items-center justify-between">
            <Skeleton class="h-8 w-24" />
            <Skeleton class="h-4 w-4 rounded-full" />
          </div>
          <div class="mt-4 space-y-3">
            <Skeleton class="h-7 w-28" />
            <div class="flex gap-2">
              <Skeleton class="h-5 w-20 rounded-md" />
              <Skeleton class="h-5 w-20 rounded-md" />
            </div>
            <Skeleton class="h-4 w-44" />
          </div>
          <div class="mt-6 border-t pt-3">
            <Skeleton class="h-3.5 w-36" />
          </div>
        </div>
      </div>

      <div
        v-else
        class="flex flex-col items-center justify-center gap-3 rounded-xl border border-dashed py-24 text-center"
      >
        <ListFilter class="h-10 w-10 text-muted-foreground/60" />
        <p class="text-lg font-semibold">Aucune annonce</p>
        <p class="max-w-sm text-sm text-muted-foreground">
          Aucune annonce ne correspond à ces critères. Essaie d'élargir les
          filtres.
        </p>
      </div>

      <div
        v-if="isLoading && relevantAds.length"
        class="flex justify-center py-8"
      >
        <bounce-loader
          class="spinner"
          :loading="isLoading"
          color="#fdcd56"
          :size="'60px'"
        ></bounce-loader>
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
  import { RelevantAdActionTypes } from "@/store/modules/relevantAd/action-types";
  import CardItem from "@/components/CardItem.vue";
  import { Skeleton } from "@/shadcn/ui/skeleton";
  import { ListFilter } from "@lucide/vue";
  import {
    computed,
    onMounted,
    onUnmounted,
    Ref,
    ref,
  } from "vue";
  import BounceLoader from "vue-spinner/src/BounceLoader.vue";
  import { useStore } from "vuex";

  const namespace = "relevantAd";

  const store = useStore();
  const listPageRef: Ref<HTMLDivElement | null> = ref(null);

  const page = computed(() => store.getters[`${namespace}/getCurrentPage`]);
  const totalPages = computed<number | null>(
    () => store.getters[`${namespace}/getTotalPages`]
  );

  const isLoading = computed(
    () => store.getters[`${namespace}/getIsLoading`]
  );

  const relevantAds = computed(
    () => store.getters[`${namespace}/getRelevantAds`]
  );

  const isFetchingNextPage = ref(false);

  const handleScroll = () => {
    const totalPagesCount = totalPages.value;

    if (
      isLoading.value ||
      isFetchingNextPage.value ||
      totalPagesCount === null ||
      page.value + 1 >= totalPagesCount
    ) {
      return;
    }

    const { scrollTop, scrollHeight, clientHeight } = document.documentElement;

    if (scrollTop + clientHeight < scrollHeight - 200) return;

    isFetchingNextPage.value = true;
    store
      .dispatch(`${namespace}/${RelevantAdActionTypes.SetNewPage}`, {
        page: page.value + 1,
      })
      .finally(() => {
        isFetchingNextPage.value = false;
      });
  };

  onMounted(() => {
    window.addEventListener("scroll", handleScroll, { passive: true });
  });

  onUnmounted(() => {
    window.removeEventListener("scroll", handleScroll);
  });
</script>

