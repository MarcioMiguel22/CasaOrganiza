<template>
  <Card class="overflow-hidden transition-shadow hover:shadow-md">
    <NuxtLink
      :to="`/location/${location.id}`"
      class="group/location-card flex min-w-0 items-center gap-3"
      :class="dense ? 'px-3 py-2' : 'p-4'"
    >
      <div
        class="flex shrink-0 items-center justify-center rounded-xl bg-accent text-accent-foreground"
        :class="dense ? 'size-9' : 'size-12'"
      >
        <MapPin class="size-5" />
      </div>
      <div class="min-w-0 flex-1">
        <h2 class="break-words font-semibold">{{ location.name }}</h2>
        <p v-if="hasCount" class="mt-1 text-xs text-muted-foreground">{{ $t("home.total_items") }}: {{ count }}</p>
      </div>
      <ChevronRight
        class="size-5 shrink-0 text-muted-foreground transition-transform group-hover/location-card:translate-x-0.5"
      />
    </NuxtLink>
  </Card>
</template>

<script lang="ts" setup>
  import type { EntityOut, EntitySummary } from "~~/lib/api/types/data-contracts";
  import { MapPin, ChevronRight } from "lucide-vue-next";
  import { Card } from "@/components/ui/card";

  const props = defineProps({
    location: {
      type: Object as () => EntitySummary | EntityOut,
      required: true,
    },
    dense: {
      type: Boolean,
      default: false,
    },
  });

  const hasCount = computed(() => {
    return typeof (props.location as EntitySummary).itemCount === "number";
  });

  const count = computed(() => {
    return hasCount.value ? (props.location as EntitySummary).itemCount : undefined;
  });
</script>
