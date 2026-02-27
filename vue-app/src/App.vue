<template>
  <div class="min-h-screen bg-gray-100 dark:bg-gray-900 text-gray-900 dark:text-gray-100">
    <header class="max-w-5xl mx-auto p-4 flex items-center justify-between">
      <h1 class="text-xl font-semibold">Vue App</h1>
      <nav class="space-x-4">
        <router-link to="/" class="text-blue-600 hover:underline">Home</router-link>
        <router-link to="/about" class="text-blue-600 hover:underline">About</router-link>
      </nav>
    </header>

    <main class="max-w-5xl mx-auto p-4">
      <router-view />
    </main>
  </div>
</template>

<style>
/* keep global styles in src/index.css (Tailwind) */
</style>
