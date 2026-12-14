<template>
  <div class="home flex min-h-[100dvh] flex-col bg-background">
    <Menu></Menu>
    <section
      class="mx-auto w-full max-w-[1600px] px-4 pt-6 sm:px-6 sm:pt-8"
    >
      <div class="flex flex-col gap-2">
        <h1 class="text-2xl font-bold tracking-tight sm:text-3xl">
          La sélection d'annonces
          <span v-if="isDarkMode" class="text-destructive">non </span>conformes
          de l'extension
          <a
            class="rounded-sm bg-primary/40 px-1 underline decoration-primary decoration-2 underline-offset-4 transition-colors hover:bg-primary/70"
            href="https://encadrement-loyers.fr"
            target="_blank"
            rel="noopener noreferrer"
          >
            Encadrement
          </a>
        </h1>
        <p class="text-sm text-muted-foreground sm:text-base">
          {{
            isDarkMode
              ? "Les annonces qui dépassent l'encadrement des loyers."
              : "Les annonces qui respectent l'encadrement des loyers."
          }}
        </p>
      </div>

      <div
        v-if="isMounted"
        class="menu-filters mt-5 flex flex-wrap items-center gap-3"
      >
        <Dropfilters
          :options="filtersOptions"
          :filtersCount="filtersCount"
          @on-submit="changeFilters($event)"
          @on-reset="changeFilters(null)"
        />
        <div class="flex flex-wrap items-center gap-3 sm:ml-auto">
          <label
            class="flex cursor-pointer items-center gap-3 rounded-lg border bg-card px-3 py-2 shadow-xs transition-colors hover:bg-accent/50"
          >
            <span class="flex items-center gap-1.5 text-sm font-medium">
              <ShieldAlert
                v-if="isDarkMode"
                class="h-4 w-4 text-destructive"
              />
              <ShieldCheck v-else class="h-4 w-4 text-muted-foreground" />
              Non conforme
            </span>
            <Switch
              :model-value="isDarkMode"
              class="data-[state=checked]:bg-destructive"
              @update:model-value="handleDarkToggle"
            />
          </label>

          <div
            class="flex items-center rounded-lg border bg-card p-1 shadow-xs"
            role="tablist"
            aria-label="Mode d'affichage"
          >
            <button
              type="button"
              role="tab"
              :aria-selected="!isMapMode"
              class="inline-flex items-center gap-1.5 rounded-md px-3 py-1.5 text-sm font-medium transition-all focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring"
              :class="
                !isMapMode
                  ? 'bg-muted text-foreground shadow-sm'
                  : 'text-muted-foreground hover:text-foreground'
              "
              @click="handleMapToggle(false)"
            >
              <List class="h-4 w-4" />
              Liste
            </button>
            <button
              type="button"
              role="tab"
              :aria-selected="isMapMode"
              class="inline-flex items-center gap-1.5 rounded-md px-3 py-1.5 text-sm font-medium transition-all focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring"
              :class="
                isMapMode
                  ? 'bg-muted text-foreground shadow-sm'
                  : 'text-muted-foreground hover:text-foreground'
              "
              @click="handleMapToggle(true)"
            >
              <MapIcon class="h-4 w-4" />
              Carte
            </button>
          </div>
        </div>
      </div>
    </section>
    <router-view />
  </div>
</template>

<script lang="ts" setup>
  import { computed, onMounted, onUnmounted, ref, watch, watchEffect } from "vue";
  import Menu from "@/components/menu/Menu.vue";
  import Dropfilters from "@/components/DropfiltersItem.vue";
  import { initialFilters } from "@/store/modules/relevantAd/state";
  import { RelevantAdActionTypes } from "@/store/modules/relevantAd/action-types";
  import type { FilterState } from "@/store/modules/relevantAd/state-types";
  import { useStore } from "vuex";
  import { useRoute } from "vue-router";
  import type { LocationQuery } from "vue-router";
  import router from "@/router";
  import { List, Map as MapIcon, ShieldAlert, ShieldCheck } from "@lucide/vue";
  import { Switch } from "@/shadcn/ui/switch";

  const namespace = "relevantAd";

  const RANGE_QUERY_KEYS = ["surfaceValue", "roomValue", "priceValue", "exceedingValue"] as const;

  const store = useStore();
  const route = useRoute();

  const isMounted = ref(false);

  const isDarkMode = computed(
    () => store.getters[`relevantAd/getIsDarkMode`]
  );

  watch(
    isDarkMode,
    (isDark) => {
      document.documentElement.classList.toggle("dark", isDark);
    },
    { immediate: true }
  );

  onUnmounted(() => {
    document.documentElement.classList.remove("dark");
  });

  const isMapMode = computed(() => store.getters[`relevantAd/getIsMapMode`]);

  const filtersOptions = computed<FilterState>(
    () => store.getters[`${namespace}/getCurrentFilters`]
  );

  const filtersCount = computed(
    () => store.getters[`${namespace}/getFiltersCount`]
  );

  const normalizedQuery = (query: Record<string, unknown>): string =>
    JSON.stringify(
      Object.entries(query)
        .flatMap(([key, value]) => {
          if (value === null || value === undefined || value === "") return [];

          const values = (Array.isArray(value) ? value : [value]).map(String);

          return values.length ? [[key, values.join(",")] as [string, string]] : [];
        })
        .sort(([a], [b]) => a.localeCompare(b))
    );

  watchEffect(
    () => {
      if (!isMounted.value) return;

      const { isLegal, ...query } = filtersOptions.value;
      const isDark = isLegal === false;
      const name = isDark
        ? (isMapMode.value ? "DarkMap" : "DarkList")
        : (isMapMode.value ? "HomeMap" : "HomeList");

      // évite les navigations redondantes et ne pollue pas l'historique
      if (
        route.name?.toString() === name &&
        normalizedQuery(route.query) === normalizedQuery(query)
      ) {
        return;
      }

      router.replace({ name, query });
    },
    {
      flush: "post",
    }
  );

  const parseQueryFilters = (query: LocationQuery): Partial<FilterState> =>
    Object.entries(query).reduce<Partial<FilterState>>((filters, [key, value]) => {
      if (value === null || value === undefined) return filters;

      if ((RANGE_QUERY_KEYS as readonly string[]).includes(key)) {
        const values = (Array.isArray(value) ? value : [value])
          .map((item) => Number(item))
          .filter((item) => Number.isFinite(item));

        filters[key as (typeof RANGE_QUERY_KEYS)[number]] = values;
      } else if (key === "isHouseValue") {
        const isHouse = Number(value);
        filters.isHouseValue = Number.isFinite(isHouse) ? isHouse : null;
      } else if (key === "furnishedValue" || key === "cityValue") {
        filters[key] = String(value);
      }

      return filters;
    }, {});

  onMounted(() => {
    store.dispatch(`${namespace}/${RelevantAdActionTypes.FetchingCities}`);

    if (Object.keys(route.query).length > 0) {
      store.dispatch(
        `${namespace}/${RelevantAdActionTypes.SetDefaultFilter}`,
        parseQueryFilters(route.query),
      );
    }

    if (route.name?.toString().includes("Dark")) {
      store.dispatch(`${namespace}/${RelevantAdActionTypes.SetDarkMode}`);
    } else {
      store.dispatch(`${namespace}/${RelevantAdActionTypes.SetLegalMode}`);
    }

    if (route.name === "HomeMap" || route.name === "DarkMap") {
      store.dispatch(
        `${namespace}/${RelevantAdActionTypes.SetMapMode}`,
        true
      );
    }

    isMounted.value = true;
  });

  const handleDarkToggle = (event: boolean) => {
    if (event) {
      store.dispatch(`${namespace}/${RelevantAdActionTypes.SetDarkMode}`);
    } else {
      store.dispatch(`${namespace}/${RelevantAdActionTypes.SetLegalMode}`);
    }
  };

  const handleMapToggle = (event: boolean) => {
    store.dispatch(`${namespace}/${RelevantAdActionTypes.SetMapMode}`, event);
  };

  const changeFilters = (
    filtersOptions: Partial<FilterState> | null
  ) => {
    if (filtersOptions) {
      store.dispatch(`${namespace}/${RelevantAdActionTypes.SetNewFilters}`, {
        filters: {
          ...filtersOptions,
          isLegal: !isDarkMode.value,
        },
      });
    } else {
      store.dispatch(`${namespace}/${RelevantAdActionTypes.SetNewFilters}`, {
        filters: initialFilters,
      });
    }
  };
</script>

