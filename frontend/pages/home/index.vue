<script setup lang="ts">
  import { useI18n } from "vue-i18n";
  import { statCardData } from "./statistics";
  import { itemsTable } from "./table";
  import { useTagStore } from "~/stores/tags";
  import { useLocationStore } from "~~/stores/locations";
  import BaseContainer from "@/components/Base/Container.vue";
  import BaseCard from "@/components/Base/Card.vue";
  import Subtitle from "~/components/global/Subtitle.vue";
  import StatCard from "~/components/global/StatCard/StatCard.vue";
  import ItemCard from "~/components/Item/Card.vue";
  import LocationCard from "~/components/Location/Card.vue";
  import TagChip from "~/components/Tag/Chip.vue";
  import Table from "~/components/Item/View/Table.vue";
  import { Wallet, Package, MapPin, Tags, Plus, Search, Wrench, ChevronRight } from "lucide-vue-next";
  import { Button } from "~/components/ui/button";
  import { useDialog } from "~/components/ui/dialog-provider";
  import { DialogID } from "~/components/ui/dialog-provider/utils";

  const { t } = useI18n();

  definePageMeta({
    middleware: ["auth"],
  });
  useHead({
    title: "CasaOrganiza | " + t("menu.home"),
  });

  const api = useUserApi();
  const breakpoints = useBreakpoints();

  const locationStore = useLocationStore();
  const locations = computed(() => locationStore.parentLocations);

  const tagsStore = useTagStore();
  const tags = computed(() => tagsStore.tags);

  const itemTable = itemsTable(api);
  const stats = statCardData(api);
  const auth = useAuthContext();
  const username = computed(() => auth.user?.name?.trim().split(/\s+/)[0] || "");
  const { openDialog } = useDialog();
  const statIcons = [Wallet, Package, MapPin, Tags];
</script>

<template>
  <div class="casa-dashboard">
    <BaseContainer class="flex flex-col gap-6 py-2 sm:gap-8">
      <section class="casa-surface rounded-2xl border bg-card p-5 text-card-foreground sm:p-8">
        <div class="flex flex-wrap items-center justify-between gap-4">
          <div class="min-w-0">
            <p class="mb-1 text-xs font-semibold uppercase tracking-widest text-primary">CasaOrganiza</p>
            <h1 class="text-2xl font-bold tracking-tight sm:text-3xl">{{ $t("global.welcome", { username }) }}</h1>
            <p class="mt-1 text-sm text-muted-foreground">{{ $t("index.tagline") }}</p>
          </div>
          <Button class="gap-2" @click="openDialog(DialogID.CreateEntity, { params: { baseType: 'item' } })">
            <Plus class="size-5" />
            {{ $t("menu.create_item") }}
          </Button>
        </div>
        <div class="mt-5 grid grid-cols-2 gap-2 sm:grid-cols-4">
          <Button variant="outline" class="h-auto min-h-12 justify-start gap-2 whitespace-normal text-left" as-child>
            <NuxtLink to="/search"><Search class="size-4 shrink-0" />{{ $t("menu.search") }}</NuxtLink>
          </Button>
          <Button variant="outline" class="h-auto min-h-12 justify-start gap-2 whitespace-normal text-left" as-child>
            <NuxtLink to="/locations"><MapPin class="size-4 shrink-0" />{{ $t("menu.locations") }}</NuxtLink>
          </Button>
          <Button variant="outline" class="h-auto min-h-12 justify-start gap-2 whitespace-normal text-left" as-child>
            <NuxtLink to="/pantry"><Package class="size-4 shrink-0" />{{ $t("menu.pantry") }}</NuxtLink>
          </Button>
          <Button variant="outline" class="h-auto min-h-12 justify-start gap-2 whitespace-normal text-left" as-child>
            <NuxtLink to="/maintenance"><Wrench class="size-4 shrink-0" />{{ $t("menu.maintenance") }}</NuxtLink>
          </Button>
        </div>
      </section>

      <section>
        <Subtitle>{{ $t("home.quick_statistics") }}</Subtitle>
        <div class="grid grid-cols-2 gap-3 md:grid-cols-4 md:gap-5">
          <StatCard v-for="(stat, i) in stats" :key="i" :title="stat.label" :value="stat.value" :type="stat.type">
            <template #icon><component :is="statIcons[i]" class="size-5" /></template>
          </StatCard>
        </div>
      </section>

      <section>
        <div class="mb-2 flex items-center justify-between gap-2">
          <Subtitle>{{ $t("home.storage_locations") }}</Subtitle>
          <NuxtLink
            to="/locations"
            class="flex shrink-0 items-center gap-1 text-sm font-medium text-primary hover:underline"
          >
            {{ $t("menu.locations") }} <ChevronRight class="size-4" />
          </NuxtLink>
        </div>
        <p
          v-if="locations.length === 0"
          class="rounded-xl border border-dashed bg-card p-5 text-sm text-muted-foreground"
        >
          {{ $t("locations.no_results") }}
        </p>
        <div v-else class="grid grid-cols-1 gap-3 sm:grid-cols-2 md:grid-cols-3">
          <LocationCard v-for="location in locations" :key="location.id" :location="location" />
        </div>
      </section>

      <section>
        <div class="mb-2 flex items-center justify-between gap-2">
          <Subtitle>{{ $t("home.recently_added") }}</Subtitle>
          <NuxtLink
            to="/search"
            class="flex shrink-0 items-center gap-1 text-sm font-medium text-primary hover:underline"
          >
            {{ $t("menu.search") }} <ChevronRight class="size-4" />
          </NuxtLink>
        </div>
        <p
          v-if="itemTable.items.length === 0"
          class="rounded-xl border border-dashed bg-card p-5 text-sm text-muted-foreground"
        >
          {{ $t("items.no_results") }}
        </p>
        <BaseCard v-else-if="breakpoints.lg">
          <Table :items="itemTable.items" />
        </BaseCard>
        <div v-else class="grid grid-cols-1 gap-4 sm:grid-cols-2">
          <ItemCard v-for="item in itemTable.items" :key="item.id" :item="item" />
        </div>
      </section>

      <section>
        <Subtitle>{{ $t("home.tags") }}</Subtitle>
        <p v-if="tags.length === 0" class="rounded-xl border border-dashed bg-card p-5 text-sm text-muted-foreground">
          {{ $t("tags.no_results") }}
        </p>
        <div v-else class="flex flex-wrap gap-2">
          <TagChip v-for="tag in tags" :key="tag.id" size="lg" :tag="tag" />
        </div>
      </section>
    </BaseContainer>
  </div>
</template>
