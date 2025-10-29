<script>
  import { fly, fade } from 'svelte/transition';
  let isMenuOpen = false;
</script>

<!-- 🌈 Navbar -->
<nav class="fixed top-0 left-0 w-full z-50 backdrop-blur-lg bg-white/30 dark:bg-gray-900/30 shadow-lg transition-all duration-500">
  <div class="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">
    <!-- Logo -->
    <h1 class="text-3xl font-extrabold bg-gradient-to-r from-blue-500 to-purple-600 bg-clip-text text-transparent">
      Saqib<span class="text-gray-800 dark:text-gray-200">Dev</span>
    </h1>

    <!-- Desktop Menu -->
    <ul class="hidden md:flex items-center space-x-10 text-gray-800 dark:text-gray-200 text-lg font-medium">
      <li class="relative group cursor-pointer">
        <a>Home</a>
        <span class="absolute left-0 bottom-0 w-0 h-0.5 bg-blue-500 transition-all duration-300 group-hover:w-full"></span>
      </li>
      <li class="relative group cursor-pointer">
        <a>About</a>
        <span class="absolute left-0 bottom-0 w-0 h-0.5 bg-blue-500 transition-all duration-300 group-hover:w-full"></span>
      </li>
      <li class="relative group cursor-pointer">
        <a>Projects</a>
        <span class="absolute left-0 bottom-0 w-0 h-0.5 bg-blue-500 transition-all duration-300 group-hover:w-full"></span>
      </li>
      <li class="relative group cursor-pointer">
        <a>Contact</a>
        <span class="absolute left-0 bottom-0 w-0 h-0.5 bg-blue-500 transition-all duration-300 group-hover:w-full"></span>
      </li>
      <button class="ml-6 px-4 py-2 bg-gradient-to-r from-blue-600 to-purple-600 text-white rounded-full hover:scale-105 active:scale-95 transition-transform duration-300">
        Hire Me
      </button>
    </ul>

    <!-- Hamburger Icon -->
    <button
      class="md:hidden flex flex-col justify-center items-center w-10 h-10 space-y-1 focus:outline-none"
      on:click={() => (isMenuOpen = !isMenuOpen)}
    >
      <div
        class="w-6 h-0.5 bg-gray-800 dark:bg-white transition-all duration-300"
        style:transform={isMenuOpen ? 'rotate(45deg) translateY(6px)' : 'rotate(0)'}
      ></div>
      <div
        class="w-6 h-0.5 bg-gray-800 dark:bg-white transition-all duration-300"
        style:opacity={isMenuOpen ? 0 : 1}
      ></div>
      <div
        class="w-6 h-0.5 bg-gray-800 dark:bg-white transition-all duration-300"
        style:transform={isMenuOpen ? 'rotate(-45deg) translateY(-6px)' : 'rotate(0)'}
      ></div>
    </button>
  </div>

  <!-- Mobile Menu -->
  {#if isMenuOpen}
    <div
      transition:fade={{ duration: 300 }}
      class="md:hidden bg-white/80 dark:bg-gray-900/80 backdrop-blur-xl py-6 shadow-lg"
    >
      <ul transition:fly={{ y: -20, duration: 400 }} class="flex flex-col items-center space-y-5 text-lg font-semibold text-gray-800 dark:text-gray-200">
        <li class="hover:text-blue-500 transition-colors duration-300">Home</li>
        <li class="hover:text-blue-500 transition-colors duration-300">About</li>
        <li class="hover:text-blue-500 transition-colors duration-300">Projects</li>
        <li class="hover:text-blue-500 transition-colors duration-300">Contact</li>
        <button class="px-6 py-2 bg-gradient-to-r from-blue-600 to-purple-600 text-white rounded-full hover:scale-105 transition-transform duration-300">
          Hire Me
        </button>
      </ul>
    </div>
  {/if}
</nav>

<!-- 🌤️ Page Content -->
<main class="min-h-screen bg-gradient-to-b from-gray-50 to-gray-200 dark:from-gray-950 dark:to-gray-900 text-center pt-28 text-gray-800 dark:text-gray-100 transition-all duration-700">
  <h2 class="text-5xl font-extrabold mb-6">Animated Navigation Bar 🌙</h2>
  <p class="text-xl text-gray-600 dark:text-gray-400 max-w-2xl mx-auto">
    A stunning, glassy, and animated navbar — perfect for your modern portfolio website.  
    Includes hover effects, transitions, and mobile-friendly motion!
  </p>
</main>
