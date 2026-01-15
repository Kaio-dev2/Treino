<template>
  <div class="min-h-screen bg-gray-100 p-6">
    <!-- Header -->
    <header class="mb-6">
      <h1 class="text-2xl font-bold text-gray-800">Dashboard Contábil</h1>
      <p class="text-gray-500">Visão geral financeira da empresa</p>
    </header>

    <!-- Cards principais -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
      <div class="bg-white rounded-2xl shadow p-5">
        <p class="text-sm text-gray-500">Faturamento Mensal</p>
        <h2 class="text-2xl font-semibold text-green-600">R$ 85.400</h2>
      </div>
      <div class="bg-white rounded-2xl shadow p-5">
        <p class="text-sm text-gray-500">Despesas</p>
        <h2 class="text-2xl font-semibold text-red-500">R$ 42.150</h2>
      </div>
      <div class="bg-white rounded-2xl shadow p-5">
        <p class="text-sm text-gray-500">Lucro Líquido</p>
        <h2 class="text-2xl font-semibold text-blue-600">R$ 43.250</h2>
      </div>
      <div class="bg-white rounded-2xl shadow p-5">
        <p class="text-sm text-gray-500">Impostos a Pagar</p>
        <h2 class="text-2xl font-semibold text-yellow-500">R$ 12.300</h2>
      </div>
    </div>

    <!-- Tabela -->
    <div class="bg-white rounded-2xl shadow p-6">
      <h3 class="text-lg font-semibold text-gray-700 mb-4">Últimos Lançamentos</h3>
      <table class="w-full text-left border-collapse">
        <thead>
          <tr class="text-gray-500 border-b">
            <th class="py-2">Data</th>
            <th class="py-2">Descrição</th>
            <th class="py-2">Tipo</th>
            <th class="py-2">Valor</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="item in lancamentos" :key="item.id" class="border-b last:border-0">
            <td class="py-2">{{ item.data }}</td>
            <td class="py-2">{{ item.descricao }}</td>
            <td class="py-2" :class="item.tipo === 'Entrada' ? 'text-green-600' : 'text-red-500'">
              {{ item.tipo }}
            </td>
            <td class="py-2">R$ {{ item.valor }}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script>
export default {
  name: 'DashboardContabil',
  data() {
    return {
      lancamentos: [
        { id: 1, data: '10/01/2026', descricao: 'Venda de Serviços', tipo: 'Entrada', valor: '5.200' },
        { id: 2, data: '12/01/2026', descricao: 'Aluguel', tipo: 'Saída', valor: '2.000' },
        { id: 3, data: '14/01/2026', descricao: 'Energia Elétrica', tipo: 'Saída', valor: '850' },
        { id: 4, data: '15/01/2026', descricao: 'Contrato Mensal', tipo: 'Entrada', valor: '7.300' }
      ]
    }
  }
}
</script>

<style scoped>
/* Estilos adicionais opcionais */
</style>
