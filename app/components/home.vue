<template>
  <div
    class="min-h-screen bg-gradient-to-br from-indigo-600 to-cyan-500 text-white"
  >
    <!-- Header -->
    <header class="flex items-center justify-between px-6 py-4">
      <h1 class="text-2xl font-bold">MinhaApp</h1>

      <nav class="space-x-4">
        <NuxtLink to="/login" class="hover:underline"> Login </NuxtLink>
        <NuxtLink
          to="/cadastro"
          class="bg-white text-indigo-600 px-4 py-2 rounded-lg font-semibold hover:bg-gray-100 transition"
        >
          Começar
        </NuxtLink>
      </nav>
    </header>

    <!-- Hero -->
    <main
      class="flex flex-col items-center justify-center text-center px-6 mt-20"
    >
      <h2 class="text-4xl md:text-5xl font-extrabold leading-tight mb-6">
        Conecte pessoas, <br class="hidden md:block" />
        simplifique sua ideia
      </h2>

      <p class="max-w-xl text-lg text-indigo-100 mb-8">
        Uma plataforma moderna para você criar, gerenciar e evoluir seus
        projetos com rapidez e segurança.
      </p>

      <div class="flex gap-4">
        <NuxtLink
          to="/cadastro"
          class="bg-white text-indigo-600 px-6 py-3 rounded-xl font-semibold hover:bg-gray-100 transition"
        >
          Criar conta
        </NuxtLink>

        <NuxtLink
          to="/login"
          class="border border-white px-6 py-3 rounded-xl font-semibold hover:bg-white hover:text-indigo-600 transition"
        >
          Entrar
        </NuxtLink>
      </div>
    </main>

    <!-- Features -->
    <section class="mt-32 px-6 pb-20">
      <div class="max-w-6xl mx-auto grid md:grid-cols-3 gap-8">
        <div class="bg-white/10 backdrop-blur rounded-2xl p-6">
          <h3 class="text-xl font-bold mb-2">🚀 Rápido</h3>
          <p class="text-indigo-100">
            Interface otimizada para performance e experiência do usuário.
          </p>
        </div>

        <div class="bg-white/10 backdrop-blur rounded-2xl p-6">
          <h3 class="text-xl font-bold mb-2">🔒 Seguro</h3>
          <p class="text-indigo-100">
            Autenticação moderna e proteção dos seus dados.
          </p>
        </div>

        <div class="bg-white/10 backdrop-blur rounded-2xl p-6">
          <h3 class="text-xl font-bold mb-2">🎯 Simples</h3>
          <p class="text-indigo-100">
            Design intuitivo para qualquer pessoa usar.
          </p>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="text-center py-6 text-indigo-100">
      © 2026 MinhaApp. Todos os direitos reservados.
    </footer>
  </div>
</template>
