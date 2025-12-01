<template >
  <div class="min-h-screen bg-linear-to-br from-gray-900 via-blue-900 to-gray-900">
    <Navbar/>
    <HeroSection/>
    <ExperienceSkills/>
    <Services/>   
    <Projects/>
    <Contact/>
    <Footer/>
  </div>
</template>
<script setup>
import Navbar from './components/Navbar.vue'
import HeroSection from './components/HeroSection.vue'
import Services from './components/Services.vue'
import ExperienceSkills from './components/Skills.vue'
import Projects from './components/Projects.vue'
import Contact from './components/Contact.vue'
import Footer from './components/Footer.vue'

</script>