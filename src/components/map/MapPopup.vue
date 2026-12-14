<template>
  <Card :ad="ad" :isFromMap="true"></Card>
</template>

<script lang="ts" setup>
  import { toRefs } from "vue";
  import { RelevantAd } from "@/store/modules/relevantAd/interfaces";
  import Card from "@/components/CardItem.vue";

  const props = defineProps({
    ad: {
      type: Object as () => RelevantAd,
      required: true,
      default: null,
    },
  });

  const {
    ad,
  } = toRefs(props);
</script>

<style lang="scss">
.leaflet-popup-content-wrapper {
  border-radius: 0.75rem;
  padding: 0;
  overflow: hidden;
  background: hsl(var(--card));
  color: hsl(var(--card-foreground));
  border: 1px solid hsl(var(--border));
  box-shadow: 0 10px 30px -12px rgb(0 0 0 / 0.35);
}

.leaflet-popup-content {
  margin: 0 !important;
  width: 260px !important;
}

.leaflet-popup-tip {
  background: hsl(var(--card));
  border: 1px solid hsl(var(--border));
}

.leaflet-popup-close-button {
  color: hsl(var(--muted-foreground)) !important;
}
</style>
