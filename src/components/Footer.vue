<template>
  <footer class="relative bg-gray-900/80 border-t border-blue-500/20">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-12 text-center">
      <!-- Titre -->
      <h4 class="text-lg font-bold text-white mb-6">Retrouvez-moi</h4>

      <!-- Icônes réseaux sociaux -->
      <div class="flex justify-center gap-6">
        <!-- LinkedIn -->
        <a href="https://www.linkedin.com/in/tonprofil" target="_blank" 
           class="p-4 bg-blue-500/20 border border-blue-400/30 rounded-xl text-blue-400 hover:bg-blue-500/30 transition-all">
          <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
            <path d="M19 0h-14c-2.762 0-5 2.238-5 5v14c0 2.762 2.238 5 5 5h14c2.762 0 5-2.238 5-5v-14c0-2.762-2.238-5-5-5zm-11 19h-3v-10h3v10zm-1.5-11.268c-.966 0-1.75-.789-1.75-1.764s.784-1.764 1.75-1.764 1.75.789 1.75 1.764-.784 1.764-1.75 1.764zm13.5 11.268h-3v-5.604c0-1.337-.027-3.064-1.867-3.064-1.868 0-2.155 1.46-2.155 2.968v5.7h-3v-10h2.881v1.367h.041c.401-.757 1.379-1.555 2.841-1.555 3.038 0 3.601 2 3.601 4.599v5.589z"/>
          </svg>
        </a>

        <!-- GitHub -->
        <a href="https://github.com/tonprofil" target="_blank" 
           class="p-4 bg-blue-500/20 border border-blue-400/30 rounded-xl text-blue-400 hover:bg-blue-500/30 transition-all">
          <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
            <path d="M12 .297c-6.63 0-12 5.373-12 12 0 5.303 3.438 9.8 8.205 11.385.6.113.82-.258.82-.577v-2.234c-3.338.724-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.744.084-.729.084-.729 1.205.084 1.839 1.236 1.839 1.236 1.07 1.834 2.809 1.304 3.495.997.108-.775.418-1.304.762-1.604-2.665-.305-5.466-1.332-5.466-5.931 0-1.31.468-2.381 1.236-3.221-.124-.303-.536-1.523.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.655 1.653.243 2.873.119 3.176.77.84 1.234 1.911 1.234 3.221 0 4.61-2.804 5.624-5.475 5.921.43.372.823 1.102.823 2.222v3.293c0 .321.218.694.825.576 4.765-1.586 8.2-6.083 8.2-11.384 0-6.627-5.373-12-12-12z"/>
          </svg>
        </a>

        <!-- Email -->
        <a href="mailto:bawahraina@gmail.com" 
           class="p-4 bg-blue-500/20 border border-blue-400/30 rounded-xl text-blue-400 hover:bg-blue-500/30 transition-all">
          <EnvelopeIcon class="w-6 h-6"/>
        </a>
      </div>
    </div>
  </footer>
</template>

<script setup>
import { EnvelopeIcon } from '@heroicons/vue/16/solid';
</script>
