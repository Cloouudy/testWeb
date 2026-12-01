<script setup>
import { ref, onMounted } from 'vue'
import academyLogo from './assets/icons/Think-different-Academy_LOGO_bily.svg'
import RoutesView from './views/LinesView.vue'

const mobileMenuOpen = ref(false)
const teamInfo = ref({ team_name: 'Načítám...', members: 'Načítám...' })
const status = ref('Načítám...')

onMounted(async () => {
  try {
    const response = await fetch('/api/v1/health')
    const data = await response.json()

    status.value = data.status.toUpperCase()

    const teamRes = await fetch('/api/v1/team')
    const teamData = await teamRes.json()
    teamInfo.value = teamData
  } catch (error) {
    status.value = 'Chyba'
    console.error('Chyba při načítání dat o týmu:', error)
  }
})
</script>

<template>
  <div class="min-h-screen flex flex-col bg-gray-50 text-[#1A1A1A] font-['Dosis']">
<header class="bg-[#0070BB] text-white shadow-md sticky top-0 z-20">
  <nav class="max-w-screen-xl flex flex-wrap items-center justify-between mx-auto p-4">
    <!-- Logo a název -->
    <RouterLink to="/" class="flex items-center gap-3">
      <img :src="academyLogo" alt="Think different Academy Logo" class="h-8 object-contain" />
      <span class="self-center text-xl sm:text-2xl font-bold whitespace-nowrap">
        Think different Academy
      </span>
    </RouterLink>

    <!-- Pravá část: Status + hamburger tlačítko na mobilu -->
    <div class="flex items-center gap-3 md:order-2">
      <div class="text-sm bg-white/15 px-3 py-1.5 rounded-lg">
        Status: <span class="font-semibold">{{ status }}</span>
      </div>

      <button
        @click="mobileMenuOpen = !mobileMenuOpen"
        type="button"
        class="inline-flex items-center p-2 w-10 h-10 justify-center text-sm text-white rounded-lg md:hidden hover:bg-white/15 focus:outline-none focus:ring-2 focus:ring-white/40"
        aria-controls="navbar-default"
        :aria-expanded="mobileMenuOpen"
      >
        <span class="sr-only">Otevřít hlavní menu</span>
        <svg
          class="w-6 h-6"
          aria-hidden="true"
          xmlns="http://www.w3.org/2000/svg"
          fill="none"
          viewBox="0 0 24 24"
        >
          <path
            stroke="currentColor"
            stroke-linecap="round"
            stroke-width="2"
            d="M5 7h14M5 12h14M5 17h14"
          />
        </svg>
      </button>
    </div>

    <!-- Navigační odkazy -->
    <div
      :class="[mobileMenuOpen ? 'block' : 'hidden', 'w-full md:block md:w-auto md:order-1']"
      id="navbar-default"
    >
      <ul class="font-medium flex flex-col p-4 md:p-0 mt-4 rounded-lg bg-[#005a96] md:bg-transparent md:flex-row md:space-x-8 md:mt-0">
        <li>
          <RouterLink
            to="/"
            @click="mobileMenuOpen = false"
            active-class="bg-white/20 md:bg-transparent md:underline md:underline-offset-4 font-bold"
            class="block py-2 px-3 text-white rounded hover:bg-white/15 md:hover:bg-transparent md:hover:text-white/80 md:p-0"
          >
            Domů
          </RouterLink>
        </li>
        <li>
          <RouterLink
            to="/stops"
            @click="mobileMenuOpen = false"
            active-class="bg-white/20 md:bg-transparent md:underline md:underline-offset-4 font-bold"
            class="block py-2 px-3 text-white rounded hover:bg-white/15 md:hover:bg-transparent md:hover:text-white/80 md:p-0"
          >
            Zastávky
          </RouterLink>
        </li>
        <li>
          <RouterLink
            to="/lines"
            @click="mobileMenuOpen = false"
            active-class="bg-white/20 md:bg-transparent md:underline md:underline-offset-4 font-bold"
            class="block py-2 px-3 text-white rounded hover:bg-white/15 md:hover:bg-transparent md:hover:text-white/80 md:p-0"
          >
            Linky
          </RouterLink>
        </li>
      </ul>
    </div>
  </nav>
</header>


    <main class="flex-1 flex flex-col">
      <router-view />
    </main>

    <footer class="mt-auto border-t border-gray-200 bg-white py-4 px-6 text-sm text-gray-600 flex justify-between items-center">
      <p><strong>Název týmu:</strong> {{ teamInfo.team_name }}</p>
      <p><strong>Členové:</strong> {{ teamInfo.members }}</p>
    </footer>
  </div>
</template>