<template>
  <div
    class="min-h-screen flex items-center justify-center bg-gradient-to-br from-indigo-600 to-cyan-500"
  >
    <div class="bg-white w-full max-w-md p-8 rounded-2xl shadow-2xl">
      <h1 class="text-2xl font-bold text-center text-gray-800 mb-2">
        Criar conta
      </h1>
      <p class="text-center text-gray-500 mb-6">Preencha os dados abaixo</p>

      <form class="space-y-4">
        <div>
          <label class="block text-sm font-medium text-gray-600 mb-1">
            Nome completo
          </label>
          <input
            type="text"
            placeholder="Seu nome"
            class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500"
          />
        </div>

        <div>
          <label class="block text-sm font-medium text-gray-600 mb-1">
            Email
          </label>
          <input
            type="email"
            placeholder="seu@email.com"
            class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500"
          />
        </div>

        <div>
          <label class="block text-sm font-medium text-gray-600 mb-1">
            Senha
          </label>
          <input
            type="password"
            placeholder="********"
            class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500"
          />
        </div>

        <div>
          <label class="block text-sm font-medium text-gray-600 mb-1">
            Confirmar senha
          </label>
          <input
            type="password"
            placeholder="********"
            class="w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 focus:ring-indigo-500"
          />
        </div>

        <button
          type="submit"
          class="w-full bg-indigo-600 hover:bg-indigo-700 text-white py-2 rounded-lg font-semibold transition"
        >
          Cadastrar
        </button>
      </form>

      <p class="text-center text-sm text-gray-500 mt-6">
        Já tem conta?
        <NuxtLink
          to="/login"
          class="text-indigo-600 font-medium hover:underline"
        >
          Entrar
        </NuxtLink>
      </p>
    </div>
  </div>
</template>
