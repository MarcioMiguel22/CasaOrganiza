<template>
  <Card class="casa-surface flex min-w-0 flex-col items-start gap-3 bg-card p-4 text-card-foreground sm:p-5">
    <div
      v-if="$slots.icon"
      class="flex size-10 items-center justify-center rounded-xl bg-accent text-accent-foreground"
    >
      <slot name="icon" />
    </div>
    <CardHeader class="p-0">
      <CardTitle class="text-sm font-medium text-muted-foreground">{{ title }}</CardTitle>
    </CardHeader>
    <CardContent class="max-w-full break-words p-0 text-xl font-bold tracking-tight sm:text-2xl">
      <Currency v-if="type === 'currency'" :amount="value" />
      <template v-if="type === 'number'">{{ value }}</template>
    </CardContent>
    <CardFooter v-if="subtitle">{{ subtitle }}</CardFooter>
  </Card>
</template>

<script setup lang="ts">
  import Currency from "../Currency.vue";
  import type { StatsFormat } from "./types";
  import { Card, CardContent, CardFooter, CardHeader, CardTitle } from "@/components/ui/card";

  type Props = {
    title: string;
    value: number;
    subtitle?: string;
    type?: StatsFormat;
  };

  withDefaults(defineProps<Props>(), {
    type: "number",
    subtitle: undefined,
  });
</script>

<style></style>
