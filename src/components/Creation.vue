<script setup>
const creations = [
  {
    name: 'Deep Earth',
    desktopImg: new URL('@/assets/desktop/image-deep-earth.jpg', import.meta.url).href,
    mobileImg: new URL('@/assets/mobile/image-deep-earth.jpg', import.meta.url).href,
  },
  {
    name: 'Night Arcade',
    desktopImg: new URL('@/assets/desktop/image-night-arcade.jpg', import.meta.url).href,
    mobileImg: new URL('@/assets/mobile/image-night-arcade.jpg', import.meta.url).href,
  },
  {
    name: 'Soccer Team VR',
    desktopImg: new URL('@/assets/desktop/image-soccer-team.jpg', import.meta.url).href,
    mobileImg: new URL('@/assets/mobile/image-soccer-team.jpg', import.meta.url).href,
  },
  {
    name: 'The Grid',
    desktopImg: new URL('@/assets/desktop/image-grid.jpg', import.meta.url).href,
    mobileImg: new URL('@/assets/mobile/image-grid.jpg', import.meta.url).href,
  },
  {
    name: 'From Up Above VR',
    desktopImg: new URL('@/assets/desktop/image-from-above.jpg', import.meta.url).href,
    mobileImg: new URL('@/assets/mobile/image-from-above.jpg', import.meta.url).href,
  },
  {
    name: 'Pocket Borealis',
    desktopImg: new URL('@/assets/desktop/image-pocket-borealis.jpg', import.meta.url).href,
    mobileImg: new URL('@/assets/mobile/image-pocket-borealis.jpg', import.meta.url).href,
  },
  {
    name: 'The Curiosity',
    desktopImg: new URL('@/assets/desktop/image-curiosity.jpg', import.meta.url).href,
    mobileImg: new URL('@/assets/mobile/image-curiosity.jpg', import.meta.url).href,
  },
  {
    name: 'Make It Fisheye',
    desktopImg: new URL('@/assets/desktop/image-fisheye.jpg', import.meta.url).href,
    mobileImg: new URL('@/assets/mobile/image-fisheye.jpg', import.meta.url).href,
  },
];
</script>

<template>
  <section class="max-w-6xl mx-auto my-24 px-6 md:px-0 md:my-32">
    
    <div class="flex flex-col items-center mb-12 md:flex-row md:justify-between md:mb-20">
      <h2 class="text-4xl uppercase text-center md:text-5xl md:text-left">
        Our Creations
      </h2>

      <button class="hidden md:block px-10 py-2 border-2 border-black font-bold uppercase tracking-[0.3em] hover:bg-black hover:text-white transition-colors duration-300">
        See All
      </button>
    </div>

    <div class="grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-4 lg:gap-8">
      
      <div 
        v-for="item in creations" 
        :key="item.name" 
        class="group relative overflow-hidden cursor-pointer aspect-[2.5/1] md:aspect-[1.5/1] lg:aspect-[1/2.2]"
      >
        <img 
          :src="item.desktopImg" 
          :alt="item.name" 
          class="hidden lg:block w-full h-full object-cover transition duration-500 group-hover:scale-110" 
        />
        <img 
          :src="item.mobileImg" 
          :alt="item.name" 
          class="block lg:hidden w-full h-full object-cover transition duration-500 group-hover:scale-110" 
        />

        <div class="absolute inset-0 bg-gradient-to-b from-transparent to-black/60 group-hover:from-white/30 group-hover:to-white/60 transition-all duration-300"></div>

        <h5 class="absolute bottom-6 left-6 pr-10 text-2xl text-white uppercase leading-none transition duration-300 group-hover:text-black md:bottom-8 md:left-8 md:text-3xl lg:w-40">
          {{ item.name }}
        </h5>
      </div>
    </div>

    <div class="mt-8 md:mt-12 lg:hidden">
      <button class="w-full px-10 py-2 border-2 border-black font-bold uppercase tracking-[0.3em] hover:bg-black hover:text-white transition-colors duration-300">
        See All
      </button>
    </div>
  </section>
</template>