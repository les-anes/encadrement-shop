<script setup lang="ts">
import { DialogTrigger, type DialogTriggerProps, useForwardProps } from 'reka-ui'
import { computed } from 'vue'

const props = defineProps<DialogTriggerProps>()

const delegatedProps = computed(() => {
  const { asChild, ...delegated } = props

  return { ...delegated, asChild }
})

const forwarded = useForwardProps(delegatedProps)
</script>

<template>
  <DialogTrigger v-bind="forwarded">
    <slot />
  </DialogTrigger>
</template>
