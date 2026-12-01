<script setup>
import { ref, computed, onMounted } from "vue";

const routes = ref([]);
const loading = ref(true);
const error = ref(null);

const selectedType = ref("all");
const searchQuery = ref("");
const expandedRouteId = ref(null);

// Načtení dat z REST API při otevření stránky
onMounted(async () => {
  try {
    const response = await fetch("/api/v1/routes");
    if (!response.ok) {
      throw new Error(`Chyba serveru (${response.status})`);
    }
    routes.value = await response.json();
  } catch (err) {
    error.value =
      err instanceof Error ? err.message : "Nepodařilo se načíst linky.";
  } finally {
    loading.value = false;
  }
});

// Převod technického typu z API na srozumitelný český popisek
function formatRouteType(type) {
  if (!type) return "";
  const map = {
    tram: "Tramvaj",
    bus: "Autobus",
    trolleybus: "Trolejbus",
    metro: "Metro",
    train: "Vlak",
  };
  return map[type.toLowerCase()] ?? type;
}

// Výpočet kontrastní barvy textu (černá/bílá) podle barvy pozadí linky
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

// Dostupné typy dopravy pro filtrovací tlačítka
const availableTypes = computed(() => {
  const types = new Set(
    routes.value.map((r) => (r.type ? r.type.toLowerCase() : "")).filter(Boolean)
  );
  return Array.from(types);
});

// Vyfiltrované linky podle typu a vyhledávání
const filteredRoutes = computed(() => {
  return routes.value.filter((route) => {
    const routeType = route.type ? route.type.toLowerCase() : "";
    const matchesType =
      selectedType.value === "all" || routeType === selectedType.value;

    const q = searchQuery.value.trim().toLowerCase();
    const numberStr = String(route.number ?? "").toLowerCase();
    const nameStr = String(route.name ?? "").toLowerCase();

    const matchesSearch =
      q === "" ||
      numberStr.includes(q) ||
      nameStr.includes(q) ||
      (Array.isArray(route.stops) &&
        route.stops.some((s) => String(s.name ?? "").toLowerCase().includes(q)));

    return matchesType && matchesSearch;
  });
});

function toggleExpand(id) {
  expandedRouteId.value = expandedRouteId.value === id ? null : id;
}
</script>

<template>
  <main class="routes-page">
    <header class="page-header">
      <h1>Linky MHD</h1>
      <p class="subtitle">
        Přehled všech dopravních linek, jejich tras a barevného značení.
      </p>
    </header>

    <section class="filters-bar" v-if="!loading && !error">
      <input
        v-model="searchQuery"
        type="search"
        placeholder="Hledat číslo linky, název nebo zastávku..."
        class="search-input"
      />

      <div class="type-buttons">
        <button
          :class="['filter-btn', { active: selectedType === 'all' }]"
          @click="selectedType = 'all'"
        >
          Vše ({{ routes.length }})
        </button>
        <button
          v-for="type in availableTypes"
          :key="type"
          :class="['filter-btn', { active: selectedType === type }]"
          @click="selectedType = type"
        >
          {{ formatRouteType(type) }}
        </button>
      </div>
    </section>

    <div v-if="loading" class="state-box">Načítám seznam linek...</div>
    <div v-else-if="error" class="state-box error">{{ error }}</div>
    <div v-else-if="filteredRoutes.length === 0" class="state-box">
      Žádná linka neodpovídá zadanému filtru.
    </div>

    <section v-else class="routes-grid">
      <article
        v-for="route in filteredRoutes"
        :key="route.id"
        class="route-card"
        :style="{ borderLeftColor: route.color || '#3b82f6' }"
      >
        <div class="route-main">
          <div
            class="line-badge"
            :style="{
              backgroundColor: route.color || '#3b82f6',
              color: getContrastTextColor(route.color || '#3b82f6'),
            }"
          >
            {{ route.number }}
          </div>

          <div class="route-info">
            <div class="route-top-row">
              <h2 class="route-name">{{ route.name }}</h2>
              <span class="route-type-tag">{{ formatRouteType(route.type) }}</span>
            </div>

            <p v-if="route.stops && route.stops.length > 0" class="route-endpoints">
              <strong>Trasa:</strong>
              {{ route.stops[0].name }}
              <span v-if="route.stops.length > 1">
                → {{ route.stops[route.stops.length - 1].name }}
              </span>
              <span class="stops-count">({{ route.stops.length }} zastávek)</span>
            </p>
          </div>
        </div>

        <div v-if="route.stops && route.stops.length > 0" class="route-stops-section">
          <button class="toggle-stops-btn" @click="toggleExpand(route.id)">
            {{
              expandedRouteId === route.id
                ? "Skrýt zastávky ▲"
                : "Zobrazit všechny zastávky ▼"
            }}
          </button>

          <ol v-if="expandedRouteId === route.id" class="stops-timeline">
            <li v-for="stop in route.stops" :key="stop.id">
              <RouterLink :to="`/stops/${stop.id}`" class="stop-link">
                {{ stop.name }}
              </RouterLink>
            </li>
          </ol>
        </div>
      </article>
    </section>
  </main>
</template>

<style scoped>
.routes-page {
  max-width: 960px;
  margin: 0 auto;
  padding: 2rem 1rem;
}

.page-header h1 {
  margin: 0 0 0.25rem;
  font-size: 2rem;
}

.subtitle {
  color: #6b7280;
  margin: 0 0 1.5rem;
}

.filters-bar {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  margin-bottom: 1.5rem;
  align-items: center;
}

.search-input {
  flex: 1 1 260px;
  padding: 0.65rem 0.9rem;
  border: 1px solid #d1d5db;
  border-radius: 8px;
  font-size: 0.95rem;
}

.type-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.filter-btn {
  padding: 0.5rem 0.9rem;
  border: 1px solid #d1d5db;
  background: #ffffff;
  border-radius: 999px;
  cursor: pointer;
  font-weight: 500;
}

.filter-btn.active {
  background: #111827;
  color: #ffffff;
  border-color: #111827;
}

.routes-grid {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.route-card {
  background: #ffffff;
  border: 1px solid #e5e7eb;
  border-left-width: 6px;
  border-radius: 10px;
  padding: 1rem 1.25rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
}

.route-main {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.line-badge {
  min-width: 54px;
  height: 54px;
  padding: 0 0.75rem;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.35rem;
  font-weight: 800;
  flex-shrink: 0;
}

.route-info {
  flex: 1;
}

.route-top-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.route-name {
  margin: 0;
  font-size: 1.2rem;
}

.route-type-tag {
  background: #f3f4f6;
  color: #374151;
  padding: 0.25rem 0.65rem;
  border-radius: 6px;
  font-size: 0.85rem;
  font-weight: 600;
}

.route-endpoints {
  margin: 0.4rem 0 0;
  color: #4b5563;
  font-size: 0.95rem;
}

.stops-count {
  color: #6b7280;
  margin-left: 0.35rem;
}

.route-stops-section {
  margin-top: 0.75rem;
  padding-top: 0.75rem;
  border-top: 1px solid #f3f4f6;
}

.toggle-stops-btn {
  background: none;
  border: none;
  color: #2563eb;
  font-weight: 600;
  cursor: pointer;
  padding: 0;
  font-size: 0.9rem;
}

.stops-timeline {
  margin: 0.75rem 0 0;
  padding-left: 1.5rem;
  display: grid;
  gap: 0.35rem;
}

.stop-link {
  color: #1f2937;
  text-decoration: none;
}

.stop-link:hover {
  text-decoration: underline;
  color: #2563eb;
}

.state-box {
  padding: 2rem;
  text-align: center;
  background: #f9fafb;
  border-radius: 10px;
  color: #4b5563;
}

.state-box.error {
  background: #fef2f2;
  color: #b91c1c;
}
</style>