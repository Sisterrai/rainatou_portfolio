<template>
  <section class="relative py-20 overflow-hidden" id="projects">
        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-4xl md:text-5xl font-bold text-white mb-4"> 
                    Mes <span class="text-transparent bg-clip-text bg-linear-to-r from-blue-400 to-cyan-400">
                        Réalisations
                    </span>
                </h2>
                <!-- <p class="text-blue-200 text-lg max-w-2xl mx-auto">
                    A collection of my recent work
                </p> -->
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-2 gap-8">
                <div v-for="(project,index) in projects" :key="(project.id)" class="group relative bg-linear-to-br from-gray-800/50 to-blue-900/30 rounded-3xl overflow-hidden border backdrop-blur-sm hover:border-blue-400/40 transition-all duration-500 hover:transform hover:-translate-y-2" 
                :class="project.boardColor">
                    <div class="relative overflow-hidden">
                        <img :src="project.image" :alt="project.title"
                        class="w-full h-48 object-cover group-hover:scale-110 transition-transform duration-500">
                        <div class="absolute inset-0 bg-linear-to-t from-gray-900 via-transparent to-transparent">
                        </div>
                        <div class="absolute top-4 right-4">
                            <span class="px-3 py-1 text-white text-xs rounded-full font-semibold"
                            :class="project.badgColor">
                                {{ project.category }}
                            </span>
                        </div>
                    </div>
                  
                    <div class="p-6">
                        <h3 class="text-xl font-bold text-white group-hover:text-blue-400 transition-colors duration-300">
                            {{ project.title }}
                        </h3>
                        <p class="text-blue-100 text-sm leading-relaxed mb-4">
                            {{ project.desc }}
                        </p>

                        <div class="flex flex-wrap gap-2 mb-4">
                            <span v-for="techno in project.technos" :key="techno" class="px-2 py-1 border rounded text-xs" :class="techno.class">
                                {{ techno.name }}
                            </span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
  </section>
</template>

<script setup>
import {ref} from 'vue'

const projects = ref([
    {
        id: 1,
        title : "Analyse de sentiments",
        desc:'Analyse des sentiments des avis de films récupérés sur Reddit',
        image: "../../public/data_1.jpg",
        category: 'Data / IA',
        boardColor:'border-blue-500/20',
        badgColor:"bg-blue-500",
        technos: [ 
            {
                name:"Pandas", class:'bg-blue-500/20 border-blue-400/30 text-blue-200'
            },
            {
                name:"Kafka", class:'bg-blue-500/20 border-blue-400/30 text-blue-200'
            },
            {
                name:"ScickitLearn", class:'bg-blue-500/20 border-blue-400/30 text-blue-200'
            },
            {
                name:"PowerBI", class:'bg-blue-500/20 border-blue-400/30 text-blue-200'
            },
            
        ]
    },
     {
        id: 2,
        title : "Analyse Exploratoire de Données",
        desc:'Analyse des données issues d’un site web de livraison de courses',
        image: "../../public/data_2.jpg",
        category: 'Data / IA',
        boardColor:'border-blue-500/20',
        badgColor:"bg-blue-500",
        technos: [
            {
                name:"Pandas", class:'bg-blue-500/20 border-blue-400/30 text-blue-200'
            },
            {
                name:"Numpy", class:'bg-blue-500/20 border-blue-400/30 text-blue-200'
            },
            {
                name:"Seaborn", class:'bg-blue-500/20 border-blue-400/30 text-blue-200'
            },
            {
                name:"ScikotLearn", class:'bg-blue-500/20 border-blue-400/30 text-blue-200'
            },
            {
                name:"Matplotlib", class:'bg-blue-500/20 border-blue-400/30 text-blue-200'
            },
            {
                name:"PLotly", class:'bg-blue-500/20 border-blue-400/30 text-blue-200'
            },
        ]
    },
     {
        id: 3,
        title : "YOWL",
        desc:'Conception d’une plateforme d’appréciation des contenus d’internet',
        image: "../../public/dev_1.jpg",
        category: 'Devéloppement web',
        boardColor:'border-blue-500/20',
        badgColor:"bg-blue-500",
        technos: [
            {
                name:"Laravel", class:'bg-blue-500/20 border-blue-400/30 text-blue-200'
            },
            {
                name:"Vue.js", class:'bg-blue-500/20 border-blue-400/30 text-blue-200'
            },
            {
                name:"API", class:'bg-blue-500/20 border-blue-400/30 text-blue-200'
            },
        ]
    },
     {
        id: 4,
        title : "Freeads",
        desc:'Conception d’une plateforme de publicité en ligne',
        image: "../../public/dev_2.jpg",
        category: 'Développement web',
        boardColor:'border-blue-500/20',
        badgColor:"bg-blue-500",
        technos: [
            {
                name:"Laravel", class:'bg-blue-500/20 border-blue-400/30 text-blue-200'
            },
        ]
    }
])
</script>