<template>
  <DropdownMenu :open="isOpen" @update:open="isOpen = $event">
    <DropdownMenuTrigger as-child>
      <Button variant="outline" class="gap-2">
        <SlidersHorizontal class="h-4 w-4" />
        Filtres
        <Badge
          v-if="filtersCount > 0"
          variant="default"
          class="ml-0.5 h-5 min-w-5 justify-center px-1.5"
        >
          {{ filtersCount }}
        </Badge>
      </Button>
    </DropdownMenuTrigger>
    <DropdownMenuContent
      align="start"
      class="w-[calc(100vw-2rem)] max-w-[400px] p-0 sm:w-[380px]"
    >
      <form
        class="flex max-h-[calc(100dvh-15rem)] flex-col"
        @submit="onSubmit"
      >
        <div class="min-h-0 flex-1 space-y-5 overflow-y-auto p-5">
          <FormField name="city">
            <FormItem class="space-y-2.5">
              <FormLabel>Ville</FormLabel>
              <Popover v-model:open="isCityPopoverOpen">
                <PopoverTrigger as-child>
                  <Button
                    variant="outline"
                    role="combobox"
                    :aria-expanded="isCityPopoverOpen"
                    class="w-full justify-between font-normal"
                  >
                    <span class="truncate">
                      {{
                        form.values.city
                          ? cityDropdownOptions
                              .flatMap((group) => group.options)
                              .find(
                                (option) =>
                                  option.value === form.values.city
                              )?.label
                          : "Entre ta ville"
                      }}
                    </span>
                    <ChevronDown class="h-4 w-4 shrink-0 opacity-50" />
                  </Button>
                </PopoverTrigger>
                <PopoverContent
                  class="p-0"
                  :style="{
                    width: 'var(--reka-popover-trigger-width)',
                  }"
                >
                  <Command>
                    <CommandInput
                      class="h-9"
                      placeholder="Rechercher une ville..."
                    />
                    <CommandEmpty>Pas de ville trouvée.</CommandEmpty>
                    <CommandList>
                      <CommandGroup
                        v-for="group in cityDropdownOptions"
                        :key="group.groupBy"
                      >
                        <SelectLabel>{{ group.groupBy }}</SelectLabel>
                        <CommandItem
                          v-for="option in group.options"
                          :key="option.value"
                          :value="option.value"
                          @select="
                            (ev) => {
                              if (typeof ev.detail.value === 'string') {
                                form.setFieldValue(
                                  'city',
                                  ev.detail.value
                                );
                              }
                              isCityPopoverOpen = false;
                            }
                          "
                        >
                          <CheckIcon
                            :class="
                              cn(
                                'mr-2 h-4 w-4',
                                form.values.city === option.value
                                  ? 'opacity-100'
                                  : 'opacity-0'
                              )
                            "
                          />
                          {{ option.label }}
                        </CommandItem>
                      </CommandGroup>
                    </CommandList>
                  </Command>
                </PopoverContent>
              </Popover>
            </FormItem>
          </FormField>

          <FormField v-slot="{ componentField }" name="price">
            <FormItem class="space-y-4 pb-4">
              <FormLabel class="flex items-center justify-between gap-2">
                <span>Loyer (€)</span>
                <span
                  v-if="isFullRange(form.values.price, RANGE_LIMITS.priceValue)"
                  class="text-xs font-normal text-muted-foreground"
                >
                  Tous les loyers
                </span>
              </FormLabel>
              <FormControl>
                <DualRangeSlider
                  v-bind="componentField"
                  :label="(value: string) => value"
                  label-position="bottom"
                  :min="RANGE_LIMITS.priceValue[0]"
                  :max="RANGE_LIMITS.priceValue[1]"
                  :step="1"
                  :default-value="RANGE_LIMITS.priceValue"
                />
              </FormControl>
            </FormItem>
          </FormField>

          <div v-show="isDarkMode">
            <FormField v-slot="{ componentField }" name="exceeding">
              <FormItem class="space-y-4 pb-4">
                <FormLabel class="flex items-center justify-between gap-2">
                  <span>Dépassement (€)</span>
                  <span
                    v-if="isFullRange(form.values.exceeding, RANGE_LIMITS.exceedingValue)"
                    class="text-xs font-normal text-muted-foreground"
                  >
                    Tous les dépassements
                  </span>
                </FormLabel>
                <FormControl>
                  <DualRangeSlider
                    v-bind="componentField"
                    :label="(value: string) => value"
                    label-position="bottom"
                    :min="RANGE_LIMITS.exceedingValue[0]"
                    :max="RANGE_LIMITS.exceedingValue[1]"
                    :step="1"
                    :default-value="RANGE_LIMITS.exceedingValue"
                  />
                </FormControl>
              </FormItem>
            </FormField>
          </div>

          <FormField v-slot="{ componentField }" name="surface">
            <FormItem class="space-y-4 pb-4">
              <FormLabel class="flex items-center justify-between gap-2">
                <span>Surface (m²)</span>
                <span
                  v-if="isFullRange(form.values.surface, RANGE_LIMITS.surfaceValue)"
                  class="text-xs font-normal text-muted-foreground"
                >
                  Toutes les surfaces
                </span>
              </FormLabel>
              <FormControl>
                <DualRangeSlider
                  v-bind="componentField"
                  :label="(value: string) => value"
                  label-position="bottom"
                  :min="RANGE_LIMITS.surfaceValue[0]"
                  :max="RANGE_LIMITS.surfaceValue[1]"
                  :step="1"
                  :default-value="RANGE_LIMITS.surfaceValue"
                />
              </FormControl>
            </FormItem>
          </FormField>

          <FormField v-slot="{ componentField }" name="rooms">
            <FormItem class="space-y-4 pb-4">
              <FormLabel class="flex items-center justify-between gap-2">
                <span>Nombre de pièce(s)</span>
                <span
                  v-if="isFullRange(form.values.rooms, RANGE_LIMITS.roomValue)"
                  class="text-xs font-normal text-muted-foreground"
                >
                  Toutes les pièces
                </span>
              </FormLabel>
              <FormControl>
                <DualRangeSlider
                  v-bind="componentField"
                  :label="(value: string) => value"
                  label-position="bottom"
                  :min="RANGE_LIMITS.roomValue[0]"
                  :max="RANGE_LIMITS.roomValue[1]"
                  :step="1"
                  :default-value="RANGE_LIMITS.roomValue"
                />
              </FormControl>
            </FormItem>
          </FormField>

          <div class="grid grid-cols-2 gap-3">
            <FormField v-slot="{ componentField }" name="furnished">
              <FormItem class="space-y-2.5">
                <FormLabel>Meublé</FormLabel>
                <Select v-bind="componentField">
                  <SelectTrigger>
                    <SelectValue placeholder="Sélectionner..." />
                  </SelectTrigger>
                  <SelectContent>
                    <SelectItem
                      v-for="option in furnishedDropdownOptions"
                      :key="option.value"
                      :value="option.value"
                    >
                      {{ option.label }}
                    </SelectItem>
                  </SelectContent>
                </Select>
              </FormItem>
            </FormField>

            <div v-show="hasHouse">
              <FormField v-slot="{ componentField }" name="house">
                <FormItem class="space-y-2.5">
                  <FormLabel>Type</FormLabel>

                  <Select
                    v-bind="componentField"
                    :open="isHasHouseSelectOpen"
                    @update:open="isHasHouseSelectOpen = $event"
                  >
                    <SelectTrigger :open="isHasHouseSelectOpen">
                      <SelectValue />
                    </SelectTrigger>
                    <SelectContent>
                      <SelectGroup>
                        <SelectItem
                          v-for="option in isHouseValueDropdownOptions"
                          :key="option.value"
                          :value="option.value"
                        >
                          {{ option.label }}
                        </SelectItem>
                      </SelectGroup>
                    </SelectContent>
                  </Select>
                </FormItem>
              </FormField>
            </div>
          </div>
        </div>

        <div
          class="flex items-center justify-between gap-2 border-t bg-muted/40 px-5 py-3"
        >
          <Button type="button" variant="outline" size="sm" @click="onReset">
            <RotateCcw class="h-4 w-4" />
            Réinitialiser
          </Button>
          <Button type="submit" size="sm">
            <Check class="h-4 w-4" />
            Appliquer
          </Button>
        </div>
      </form>
    </DropdownMenuContent>
  </DropdownMenu>
</template>

<script lang="ts" setup>
import { Button } from "@/shadcn/ui/button";
import { Badge } from "@/shadcn/ui/badge";
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuTrigger,
} from "@/shadcn/ui/dropdown-menu";
import { cn } from "@/lib/utils";
import { CheckIcon } from "@radix-icons/vue";
import { Check, ChevronDown, RotateCcw, SlidersHorizontal } from "@lucide/vue";
import { DualRangeSlider } from "@/shadcn/ui/dual-range-slider";
import { FormControl, FormField, FormItem, FormLabel } from "@/shadcn/ui/form";
import { Popover, PopoverContent, PopoverTrigger } from "@/shadcn/ui/popover";
import {
  Command,
  CommandEmpty,
  CommandGroup,
  CommandInput,
  CommandItem,
  CommandList,
} from "@/shadcn/ui/command";
import { toTypedSchema } from "@vee-validate/zod";
import * as z from "zod";

interface FiltersOptionsFormInterface {
  surface: [number, number],
  rooms: [number, number],
  price: [number, number],
  exceeding: [number, number],
  furnished: string,
  city: string,
  house: string,
}

import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/shadcn/ui/select";
import { useForm } from "vee-validate";
import { computed, ref, toRefs, watch } from "vue";

import store from "@/store";
import { CityElement } from "@/store/modules/relevantAd/state-types";
import { isFullRange, RANGE_LIMITS } from "@/store/modules/relevantAd/range-filters";

const props = defineProps({
  filtersCount: {
    type: Number,
    required: true,
    default: 0,
  },
  options: {
    type: Object,
    required: true,
    default: null,
  }
});

const emits = defineEmits(["onReset", "onSubmit"]);

const { options, filtersCount } = toRefs(props);

const cityList = computed(() => store.getters[`relevantAd/getCities`]);

const isDarkMode = computed(
  () => store.getters[`relevantAd/getIsDarkMode`]
);

const formSchema = toTypedSchema(
  z.object({
    surface: z.number().array(),
    rooms: z.number().array(),
    price: z.number().array(),
    exceeding: z.number().array().optional(),
    furnished: z.string(),
    city: z.string(),
    house: z.string(),
  })
);

const initialValues: FiltersOptionsFormInterface = {
  surface: options.value.surfaceValue?.length ? options.value.surfaceValue : [...RANGE_LIMITS.surfaceValue],
  rooms: options.value.roomValue?.length ? options.value.roomValue : [...RANGE_LIMITS.roomValue],
  price: options.value.priceValue?.length ? options.value.priceValue : [...RANGE_LIMITS.priceValue],
  exceeding: options.value.exceedingValue?.length ? options.value.exceedingValue : [...RANGE_LIMITS.exceedingValue],
  furnished: options.value.furnishedValue,
  city: options.value.cityValue,
  house: options.value.isHouseValue === 1 ? '1' : '0',
};

const form = useForm({
  initialValues,
  validationSchema: formSchema,
});

const hasHouse = computed(() => {
  const city = form.values.city;

  if (!city || city === "all") return true;

  return Boolean(cityList.value?.[city]?.hasHouse);
});

const cityDropdownOptions = ref<{ groupBy: string; options: { value: string, label: string }[] }[]>([]);
const currentFormValues = ref<FiltersOptionsFormInterface>({ ...initialValues });

const isOpen = ref(false);
const isHasHouseSelectOpen = ref(false);
const isCityPopoverOpen = ref(false);
const furnishedDropdownOptions = ref([
  {
    value: "all",
    label: "Tout",
  },
  {
    value: "furnished",
    label: "Meublé",
  },
  {
    value: "nonFurnished",
    label: "Non meublé",
  },
]);

const isHouseValueDropdownOptions = [
  {
    value: "1",
    label: "Maison",
  },
  {
    value: "0",
    label: "Appartement",
  },
];

watch(
  () => isOpen.value,
  (newValue) => {
    if (newValue) {
      form.setValues({
        ...currentFormValues.value,
      });
    }
  }
);

watch(
  () => cityList.value,
  (newValue) => {
    if (newValue) {
      setCityDropdownOptions(newValue)
    }
  }
);

const setCityDropdownOptions = (currentCityList: { [city: string]: CityElement }) => {
  cityDropdownOptions.value = Object.keys(currentCityList).reduce((prev, city: string, index: number) => {
    if (index === 0) {
      prev.push({ options: [{
        value: "all",
        label: "Tout",
      }], groupBy: 'Tout' });
    }

    const cityElement: CityElement = currentCityList[city];
    const groupAlreadyThere = prev.find(
      ({ groupBy }) => groupBy === cityElement.displayName.mainCity
    );

    if (groupAlreadyThere) {
      groupAlreadyThere.options.push({
        value: city,
        label: cityElement.displayName.city,
      });
    } else {
      prev.push({ options: [{
        value: city,
        label: cityElement.displayName.city,
      }], groupBy: cityElement.displayName.mainCity });
    }

    return prev;
  }, [] as { groupBy: string; options: { value: string, label: string }[] }[]);
};

const onReset = () => {
  isOpen.value = false;
  isCityPopoverOpen.value = false;
  currentFormValues.value = { ...initialValues };

  emits("onReset");
};

const onSubmit = form.handleSubmit((values) => {
  isOpen.value = false;
  currentFormValues.value = { ...values } as FiltersOptionsFormInterface;

  emits("onSubmit", {
    furnishedValue: values.furnished,
    surfaceValue: values.surface,
    roomValue: values.rooms,
    priceValue: values.price,
    exceedingValue: values.exceeding,
    cityValue: values.city,
    isHouseValue:
      values.house === null || values.house === undefined
        ? null
        : Number(values.house),
  });
});
</script>

