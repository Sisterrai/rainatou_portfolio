<template>
  <section class="relative py-20 overflow-hidden" id="contact">
    <div class="relative z-10 max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
     
      <div class="mb-16">
        <h2 class="text-4xl md:text-5xl font-bold text-white mb-4">Discutons</h2>
        <p class="text-blue-200 text-lg">Travaillons ensemble sur vos différents projets</p>
      </div>

     
      <div class="flex flex-col sm:flex-row justify-center items-center gap-16">
     
        <a href="mailto:bawahraina@gmail.com" class="flex flex-col items-center text-center hover:underline">
          <EnvelopeIcon class="w-12 h-12 text-blue-400"/>
          <span class="text-white font-bold text-lg mt-3">Email</span>
          <span class="text-blue-200 text-md mt-1">bawahraina@gmail.com</span>
        </a>

       
        <a href="tel:+2290166314661" class="flex flex-col items-center text-center hover:underline">
          <PhoneIcon class="w-12 h-12 text-blue-400"/>
          <span class="text-white font-bold text-lg mt-3">Téléphone</span>
          <span class="text-blue-200 text-md mt-1">+229 0166314661</span>
        </a>

        <a href="https://wa.me/22966314661?text=Bonjour%20Raïnatou,%20je%20souhaite%20vous%20contacter" 
           target="_blank" 
           class="flex flex-col items-center text-center hover:underline">
          <ChatBubbleLeftRightIcon class="w-12 h-12 text-blue-400"/>
          <span class="text-white font-bold text-lg mt-3">WhatsApp</span>
          <span class="text-blue-200 text-md mt-1">Discutons</span>
        </a>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ChatBubbleLeftRightIcon, EnvelopeIcon, PhoneIcon } from '@heroicons/vue/16/solid';
</script>
