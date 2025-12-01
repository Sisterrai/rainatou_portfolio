<template>
  <section class="relative py-20 overflow-hidden" id="skills">
    <div class="relative z-10 max-w-6xl m-auto px-4 sm:px-6 lg:px-8">
    
      <div class="text-center mb-16">
        <h2 class="text-4xl md:text-5xl font-bold text-white mb-4">
          Mes <span class="text-transparent bg-clip-text bg-linear-to-r from-blue-400 to-cyan-400">
            domaines de compétences
          </span>
        </h2>
        <p class="text-blue-200 text-lg max-w-2xl mx-auto">
          Je m'adapte et j'apprends constamment pour rester à la pointe des nouvelles technologies.
        </p>
      </div>

     
      <div class="grid lg:grid-cols-3 gap-8">
        <div v-for="domain in domains" :key="domain.id" 
             class="bg-gray-800/50 backdrop-blur-md rounded-xl p-6 hover:scale-105 transition-transform duration-300">
          <h3 class="text-2xl font-bold text-white mb-4 flex items-center gap-2">
            <component :is="domain.icon" class="w-6 h-6 text-blue-400" :class="domain.iconColor" />
           
            {{ domain.title }}
          </h3>
          <div class="flex flex-wrap gap-2">
            <span v-for="tech in domain.technos" :key="tech"
                  class="bg-blue-400/20 text-blue-200 text-sm px-3 py-1 rounded-full">
              {{ tech }}
            </span>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
import { CodeBracketIcon, CpuChipIcon, ServerIcon } from '@heroicons/vue/24/solid'

const domains = [
  {
    id: 1,
    title: 'Machine Learning',
    icon: CpuChipIcon,
    technos: ['Scikit-Learn', 'TensorFlow', 'Keras', 'Regression', 'Classification', 'Clustering']
  },
  {
    id: 2,
    title: 'Data Science',
    icon: ServerIcon,
    technos: ['Python', 'Pandas', 'NumPy', 'Matplotlib', 'Seaborn', 'SQL', 'Scikit-Learn']
  },
  {
    id: 3,
    title: 'Développement Web',
    icon: CodeBracketIcon,
    technos: ['Vue.js', 'WordPress', 'HTML/CSS', 'JavaScript', 'Tailwind CSS', 'REST APIs', 'Git']
  }
]
</script>
