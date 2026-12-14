<template>
  <div
    class="mx-auto flex w-full max-w-[1600px] flex-1 flex-col px-4 pb-10 pt-4 sm:px-6 sm:pt-6"
  >
    <div
      class="map-page relative flex min-h-[440px] flex-1 flex-col overflow-hidden rounded-xl border bg-card shadow-sm"
      :class="{ '-dark': isDarkMode, '-loading': isLoading }"
    >
      <l-map
        :use-global-leaflet="false"
        ref="mapRef"
        class="l-map"
        :zoom="zoom"
        :center="center"
      >
        <l-tile-layer
          url="https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"
          layer-type="base"
          name="OpenStreetMap"
          :max-zoom="15"
        />
        <l-geo-json
          v-for="geojson of geojsons"
          :key="geojson.city"
          :geojson="geojson.data"
        />
        <template v-for="ad of relevantAds" :key="ad._id">
          <l-marker
            v-if="getPosAd(ad)"
            :lat-lng="getPosAd(ad)"
            :draggable="false"
          ><l-popup><MapPopup :ad="ad"></MapPopup></l-popup></l-marker>
        </template>
      </l-map>
      <div
        v-if="isLoading"
        class="absolute inset-0 z-[1100] flex items-center justify-center bg-background/50 backdrop-blur-[2px]"
      >
        <bounce-loader
          class="spinner"
          :loading="isLoading"
          color="#fdcd56"
          :size="'80px'"
        ></bounce-loader>
      </div>
    </div>
  </div>
</template>

<script lang="ts" setup>
  import { computed, Ref, ref, watch, watchEffect } from "vue";
  import { LMap, LGeoJson, LTileLayer, LMarker, LPopup } from "@vue-leaflet/vue-leaflet";
  import BounceLoader from "vue-spinner/src/BounceLoader.vue";
  import MapPopup from "@/components/map/MapPopup.vue";
  import { useStore } from "vuex";
  import "leaflet/dist/leaflet.css";
  import { RelevantAd } from "@/store/modules/relevantAd/interfaces";
  import { domain } from "@/helper/config";

  const namespace = "relevantAd";

  const FRANCE_ZOOM = 6;
  const FRANCE_POSITION = [46.2513662, 4.755835];
  const CITY_ZOOM = 12;

  const store = useStore();
  const geojsons: Ref<{ id: number; data: unknown; city: string }[]> = ref(
    []
  );

  const mapRef = ref(null);

  const center: Ref<number[]> = ref(FRANCE_POSITION);
  const zoom: Ref<number> = ref(FRANCE_ZOOM);

  const isLoading = computed(
    () => store.getters[`${namespace}/getIsLoading`]
  );

  const mainCityList = computed(
    () => store.getters[`relevantAd/getMainCities`]
  );

  const coordinatesByMainCity = computed(
    () => store.getters[`relevantAd/getCoordinatesByMainCity`]
  );

  const isDarkMode = computed(
    () => store.getters[`${namespace}/getIsDarkMode`]
  );

  const relevantAds = computed(
    () => store.getters[`${namespace}/getRelevantAds`]
  );

  const filtersOptions = computed(
    () => store.getters[`${namespace}/getCurrentFilters`]
  );

  const getPosAd = (ad: RelevantAd): [number, number] | null => {
    if (!ad.latitude || !ad.longitude) return null;

    const latitude = Number(ad.latitude);
    const longitude = Number(ad.longitude);

    if (!Number.isFinite(latitude) || !Number.isFinite(longitude)) return null;

    return [latitude, longitude];
  };

  watchEffect(
    () => {
      if (
        filtersOptions.value &&
        mapRef.value &&
        (mapRef.value as typeof LMap).ready
      ) {
        const opt = { ...filtersOptions.value };
        const globalView = (opt.cityValue as string) === "all";
        const cityPosition = globalView
          ? undefined
          : coordinatesByMainCity.value[opt.cityValue as string];

        if (!globalView && !cityPosition) {
          center.value = FRANCE_POSITION;
          zoom.value = FRANCE_ZOOM;
          return;
        }

        center.value = cityPosition ?? FRANCE_POSITION;
        setTimeout(() => {
          zoom.value = globalView ? FRANCE_ZOOM : CITY_ZOOM;
        }, 250);
      }
    },
    {
      flush: "post",
    }
  );

  watch(
    mainCityList,
    async (cities: string[]) => {
      if (!cities?.length) {
        geojsons.value = [];
        return;
      }

      const loadedGeojsons = await Promise.all(
        cities.map(async (mainCity: string, index: number) => {
          try {
            const response = await fetch(
              `${domain}districts/geojson/${encodeURIComponent(mainCity)}`
            );

            if (!response.ok) return null;

            return {
              id: index,
              data: await response.json(),
              city: mainCity,
            };
          } catch (error) {
            console.error(error);

            return null;
          }
        })
      );

      geojsons.value = loadedGeojsons.filter(
        (geojson): geojson is { id: number; data: unknown; city: string } =>
          geojson !== null
      );
    },
    {
      immediate: true,
      flush: "post",
    }
  );
</script>

<style scoped lang="scss">
.l-map {
  flex: 1;
  width: 100%;
  height: auto !important;
  z-index: 2;
}

.map-page {
  &.-dark {
    :deep(.leaflet-tile-pane) {
      filter: invert(1) hue-rotate(180deg) brightness(0.92) contrast(0.9);
    }

    :deep(.leaflet-container) {
      background: hsl(var(--background));
    }
  }

  &.-loading .l-map {
    opacity: 0.6;
  }
}
</style>
