<script setup>
import { ref, computed, onMounted } from "vue";

const lines = ref([]);
const loading = ref(true);
const error = ref(null);

const selectedType = ref("all");
const searchQuery = ref("");
const expandedLineId = ref(null);
const selectedDirections = ref({});

onMounted(async () => {
  try {
    const response = await fetch("/api/v1/lines");
    if (!response.ok) {
      throw new Error(`Chyba při načítání linek (${response.status})`);
    }
    const baseLines = await response.json();

    const detailedLines = await Promise.all(
      baseLines.map(async (line) => {
        try {
          const detailRes = await fetch(`/api/v1/lines/${line.id}`);
          if (detailRes.ok) {
            return await detailRes.json();
          }
        } catch {
          // Fallback na základní údaje linky
        }
        return { ...line, trips: [] };
      })
    );

    lines.value = detailedLines;

    for (const line of detailedLines) {
      selectedDirections.value[line.id] = "outbound";
    }
  } catch (err) {
    error.value =
      err instanceof Error ? err.message : "Nepodařilo se načíst seznam linek.";
  } finally {
    loading.value = false;
  }
});

function formatLineType(type) {
  if (!type) return "";
  const map = {
    metro: "Metro",
    tram: "Tramvaj",
    bus: "Autobus",
    trolleybus: "Trolejbus",
    train: "Vlak",
  };
  return map[type.toLowerCase()] ?? type;
}

function getContrastTextColor(hexColor) {
  if (!hexColor) return "#ffffff";
  const clean = hexColor.replace("#", "");
  if (clean.length !== 6) return "#ffffff";
  const r = parseInt(clean.substring(0, 2), 16);
  const g = parseInt(clean.substring(2, 4), 16);
  const b = parseInt(clean.substring(4, 6), 16);
  const brightness = (r * 299 + g * 587 + b * 114) / 1000;
  return brightness > 155 ? "#111827" : "#ffffff";
}

function getActiveTrip(line) {
  if (!Array.isArray(line.trips) || line.trips.length === 0) return null;
  const dir = selectedDirections.value[line.id] || "outbound";
  return line.trips.find((t) => t.direction === dir) ?? line.trips[0];
}

function getPrimaryStops(line) {
  if (!Array.isArray(line.trips) || line.trips.length === 0) return [];
  const outbound =
    line.trips.find((t) => t.direction === "outbound") ?? line.trips[0];
  return Array.isArray(outbound.stops) ? outbound.stops : [];
}

const availableTypes = computed(() => {
  const types = new Set(
    lines.value.map((l) => (l.type ? l.type.toLowerCase() : "")).filter(Boolean)
  );
  return Array.from(types);
});

const filteredLines = computed(() => {
  return lines.value.filter((line) => {
    const lineType = line.type ? line.type.toLowerCase() : "";
    const matchesType =
      selectedType.value === "all" || lineType === selectedType.value;

    const q = searchQuery.value.trim().toLowerCase();
    const primaryStops = getPrimaryStops(line);

    const matchesSearch =
      q === "" ||
      String(line.number ?? "").toLowerCase().includes(q) ||
      String(line.name ?? "").toLowerCase().includes(q) ||
      primaryStops.some((s) => String(s.name ?? "").toLowerCase().includes(q));

    return matchesType && matchesSearch;
  });
});

function toggleExpand(lineId) {
  expandedLineId.value = expandedLineId.value === lineId ? null : lineId;
}

function setDirection(lineId, direction) {
  selectedDirections.value[lineId] = direction;
}
</script>

<template>
  <main class="mx-auto max-w-4xl px-4 py-8">
    <header class="mb-6">
      <h1 class="text-3xl font-bold tracking-tight text-gray-900">
        Linky dopravního systému
      </h1>
      <p class="mt-1 text-gray-600">
        Přehled všech linek, jejich barevného značení, typu dopravy a zastávek na trase.
      </p>
    </header>

    <!-- Vyhledávání a filtr podle typu dopravy -->
    <section
      v-if="!loading && !error"
      class="mb-6 flex flex-wrap items-center gap-3"
    >
      <input
        v-model="searchQuery"
        type="search"
        placeholder="Hledat označení (A, B...), název linky nebo zastávku..."
        class="min-w-[260px] flex-1 rounded-lg border border-gray-300 bg-white px-3.5 py-2.5 text-sm text-gray-900 shadow-sm focus:border-blue-500 focus:outline-none focus:ring-2 focus:ring-blue-500/20"
      />

      <div class="flex flex-wrap gap-2">
        <button
          @click="selectedType = 'all'"
          :class="[
            'rounded-full border px-3.5 py-1.5 text-sm font-medium transition',
            selectedType === 'all'
              ? 'border-gray-900 bg-gray-900 text-white'
              : 'border-gray-300 bg-white text-gray-700 hover:bg-gray-50',
          ]"
        >
          Vše ({{ lines.length }})
        </button>
        <button
          v-for="type in availableTypes"
          :key="type"
          @click="selectedType = type"
          :class="[
            'rounded-full border px-3.5 py-1.5 text-sm font-medium transition',
            selectedType === type
              ? 'border-gray-900 bg-gray-900 text-white'
              : 'border-gray-300 bg-white text-gray-700 hover:bg-gray-50',
          ]"
        >
          {{ formatLineType(type) }}
        </button>
      </div>
    </section>

    <!-- Stavy načítání / chyby -->
    <div
      v-if="loading"
      class="rounded-xl border border-gray-200 bg-gray-50 p-8 text-center text-gray-600"
    >
      Načítám přehled linek...
    </div>
    <div
      v-else-if="error"
      class="rounded-xl border border-red-200 bg-red-50 p-8 text-center text-red-700"
    >
      {{ error }}
    </div>
    <div
      v-else-if="filteredLines.length === 0"
      class="rounded-xl border border-gray-200 bg-gray-50 p-8 text-center text-gray-600"
    >
      Žádná linka neodpovídá zadanému hledání.
    </div>

    <!-- Seznam karet jednotlivých linek -->
    <section v-else class="flex flex-col gap-4">
      <article
        v-for="line in filteredLines"
        :key="line.id"
        class="rounded-xl border border-gray-200 border-l-[7px] bg-white p-5 shadow-sm transition hover:shadow-md"
        :style="{ borderLeftColor: line.color || '#3b82f6' }"
      >
        <div class="flex items-center gap-4">
          <!-- Barevné označení linky -->
          <div
            class="flex h-14 min-w-[3.5rem] shrink-0 items-center justify-center rounded-xl px-3 text-2xl font-extrabold shadow-sm"
            :style="{
              backgroundColor: line.color || '#3b82f6',
              color: getContrastTextColor(line.color || '#3b82f6'),
            }"
          >
            {{ line.number }}
          </div>

          <div class="min-w-0 flex-1">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <h2 class="text-xl font-bold text-gray-900">
                {{ line.name }}
              </h2>

              <div class="flex items-center gap-2">
                <span
                  class="rounded-md bg-gray-100 px-2.5 py-1 text-xs font-semibold text-gray-700"
                >
                  {{ formatLineType(line.type) }}
                </span>
                <span
                  class="inline-flex items-center gap-1.5 rounded-md border border-gray-200 bg-gray-50 px-2 py-1 font-mono text-xs text-gray-600"
                >
                  <span
                    class="h-2.5 w-2.5 rounded-full"
                    :style="{ backgroundColor: line.color }"
                  ></span>
                  {{ line.color }}
                </span>
              </div>
            </div>

            <!-- Konečné stanice trasy -->
            <p
              v-if="getPrimaryStops(line).length > 0"
              class="mt-1.5 text-sm text-gray-700"
            >
              <span class="font-semibold text-gray-900">Trasa:</span>
              {{ getPrimaryStops(line)[0].name }}
              <span v-if="getPrimaryStops(line).length > 1">
                ↔ {{ getPrimaryStops(line)[getPrimaryStops(line).length - 1].name }}
              </span>
              <span class="ml-1 text-gray-500">
                ({{ getPrimaryStops(line).length }} zastávek)
              </span>
            </p>
            <p v-else class="mt-1.5 text-sm text-gray-400">
              Tato linka zatím nemá přiřazené žádné zastávky.
            </p>
          </div>
        </div>

        <!-- Rozbalovací detail trasy se směry a zastávkami -->
        <div
          v-if="getPrimaryStops(line).length > 0"
          class="mt-4 border-t border-gray-100 pt-3"
        >
          <button
            @click="toggleExpand(line.id)"
            class="text-sm font-semibold text-blue-600 transition hover:text-blue-800"
          >
            {{
              expandedLineId === line.id
                ? "Skrýt zastávky na trase ▲"
                : "Zobrazit zastávky na trase ▼"
            }}
          </button>

          <div v-if="expandedLineId === line.id" class="mt-4">
            <!-- Přepínač směru jízdy (outbound / inbound) -->
            <div
              v-if="line.trips && line.trips.length > 1"
              class="mb-4 flex flex-wrap items-center gap-2"
            >
              <span class="text-xs font-semibold uppercase tracking-wide text-gray-500">
                Směr jízdy:
              </span>
              <button
                v-for="trip in line.trips"
                :key="trip.id"
                @click="setDirection(line.id, trip.direction)"
                :class="[
                  'rounded-lg border px-3 py-1.5 text-xs font-medium transition',
                  (selectedDirections[line.id] || 'outbound') === trip.direction
                    ? 'border-gray-800 bg-gray-800 text-white'
                    : 'border-gray-300 bg-gray-50 text-gray-700 hover:bg-gray-100',
                ]"
              >
                {{
                  trip.stops && trip.stops.length > 0
                    ? `→ ${trip.stops[trip.stops.length - 1].name}`
                    : trip.direction === "outbound"
                    ? "Tam"
                    : "Zpět"
                }}
              </button>
            </div>

            <!-- Seřazený seznam zastávek na trase -->
            <ol
              v-if="getActiveTrip(line)"
              class="ml-2 flex flex-col gap-2.5 border-l-2 border-gray-200 pl-4"
            >
              <li
                v-for="stop in getActiveTrip(line).stops"
                :key="`${getActiveTrip(line).id}-${stop.id}`"
                class="relative flex items-center"
              >
                <span
                  class="absolute -left-[22px] h-3 w-3 rounded-full border-[3px] bg-white"
                  :style="{ borderColor: line.color || '#3b82f6' }"
                ></span>

                <div class="flex flex-wrap items-center gap-2">
                  <RouterLink
                    :to="`/stops/${stop.id}`"
                    class="text-sm font-medium text-gray-900 hover:text-blue-600 hover:underline"
                  >
                    {{ stop.name }}
                  </RouterLink>

                  <span
                    v-if="stop.is_transfer"
                    class="rounded bg-amber-100 px-2 py-0.5 text-xs font-semibold text-amber-800"
                  >
                    Přestup {{ stop.transfer_lines ? `(${stop.transfer_lines})` : "" }}
                  </span>

                  <span
                    v-if="stop.wheelchair_accessible"
                    title="Bezbariérový přístup"
                    class="rounded bg-blue-100 px-1.5 py-0.5 text-xs font-semibold text-blue-800"
                  >
                    ♿
                  </span>
                </div>
              </li>
            </ol>
          </div>
        </div>
      </article>
    </section>
  </main>
</template>