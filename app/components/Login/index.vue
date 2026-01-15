<template>
  <div
    class="min-h-screen flex items-center justify-center bg-gradient-to-br from-indigo-600 to-cyan-500"
  >
    <div class="bg-white p-8 rounded-xl shadow-xl w-full max-w-sm">
      <h1 class="text-2xl font-bold text-center mb-6 text-gray-800">Login</h1>

      <input
        type="text"
        placeholder="Usuário"
        class="w-full mb-4 px-4 py-2 border rounded-lg focus:ring-2 focus:ring-indigo-500"
      />

      <input
        type="password"
        placeholder="Senha"
        class="w-full mb-6 px-4 py-2 border rounded-lg focus:ring-2 focus:ring-indigo-500"
      />

      <button
        class="w-full bg-indigo-600 text-white py-2 rounded-lg hover:bg-indigo-700 transition"
      >
        Entrar
      </button>
    </div>
  </div>
</template>
