<template>
    <section class="relative py-20 overflow-hidden" id="services">
        <div class="w-full px-5 sm:px-8 md:px-12 lg:px-8 max-w-5xl lg:max-w-7xl mx-auto relative z-10">
            <div class="text-center mx-16 " >
                <h2 class="text-4xl md:text-5xl font-bold text-white mb-4">
                    Mes <span class="text-transparent bg-clip-text bg-linear-to-r from-blue-400 to-cyan-400">Services</span>
                </h2>
               
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-2 gap-10 ">
                <div v-for="(service, index) in services" :key="service.id"
                class="group relatuve p-8 rounded-2xl bg-linear-to-r from-gray-800/50 to-blue-900/30 backdrop-blur-sm border border-blue-500/20 hover:border-blue-400/40 transition-all duration-500 hover:transform hover:-translate-y-2">
                    <div class="absolute inset-0 bg-linear-to-r from-blue-500/5 to-cyan-500/5 rounded-2xl opacity-0 duration-500 group-hover:opacity-100 transition-opacity">

                    </div>
                    <div class="relative z-10 mb-6">
                        <div class="inline-flex items-center justify-center w-16 h-16 rounded-xl bg-linear-to-r from-blue-500/20 to-cyan-500/20 border border-blue-400/30 group-hover:scale-110 transition-transform duration-300">
                            <component :is="service.icon" class="w-8 h-8 text-blue-400"></component>
                        </div>
                    </div>

                    <div class="relative z-10">
                        <h3 class="text-xl font-bold text-white mb-3 group-hover:text-blue-400 transition-colors duration-300">
                            {{ service.name }}
                        </h3>
                        <p class="text-blue-100 leading-relaxed">
                            {{ service.desc }}
                        </p>
                    </div>

                    <div class="absolute bottom-6 right-6 opacity-0 group-hover:opacity-100 translate-x-4 group-hover:translate-x-0 transition-all duration-300">
                        <ArrowRightIcon class="w-6 h-6 text-cyan-400"/>
                       
                    </div>
                </div>
            </div>
          
            <div class="text-center mt-16">
                <div class="inline-flex flex-col sm:flex-row gap-4 items-center">
                    <a 
                        href="https://wa.me/22966314661?text=Bonjour%20Raïnatou,%20je%20souhaite%20vous%20contacter"
                        target="_blank"
                        class="px-8 py-4 rounded-xl border-2 border-blue-400 text-blue-400 font-semibold hover:bg-blue-400/10 transition-all duration-300 flex items-center">
                            Entrons en contact
                        <ChatBubbleOvalLeftIcon class="w-5 h-5 ml-2"/>
                    </a>
                </div>
            </div>

        </div>
    </section>
</template>
<script setup>
import { ref } from 'vue' 
import { ChartBarIcon,ChatBubbleOvalLeftIcon, CircleStackIcon, CodeBracketIcon, CpuChipIcon } from '@heroicons/vue/16/solid';
import { ArrowRightIcon } from '@heroicons/vue/24/outline';

const services = ref([
    {
        id: 1,
        icon: ChartBarIcon,
        name: 'Analyse de données',
        desc: 'Je collecte, nettoie et explore les données pour en extraire des informations claires et pertinentes. Je transforme des données brutes en informations claires et exploitables pour aider à la prise de décision.'
    },
    {
        id: 2,
        icon: CpuChipIcon,
        name: 'Machine Learning',
        desc: 'Je construis des modèles capables de tirer des enseignements des données, d’anticiper des résultats et de proposer des recommandations  pour guider les décisions.'
    },
    {
        id: 3,
        icon: CircleStackIcon,
        name: 'Web scrapping & API',
        desc: "Je développe des scripts et pipelines pour collecter, nettoyer et organiser les données depuis des sites web et APIs pour garantir l'utilisation d'informations fiables."
    },
    {
        id: 4,
        icon: CodeBracketIcon,
        name: 'Développement web',
        desc: 'Je conçois des sites et applications web modernes, performants et responsive, alliant design, expérience utilisateur et fonctionnalités robustes.'
    }
])
</script>