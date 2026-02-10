<script setup>
import Hero from '@/components/layout/hero.vue';
import Balans from '@/views/dashboard/balans.vue'
import DashMain from '@/views/dashboard/dashMain.vue'
import ExpensesMontly from '@/views/dashboard/expensesMontly.vue';
import TranzactionsTable from '@/table/tranzactionsTable.vue';
</script>

<template>
  <div>
    <Hero />
    <div class="mt-5 mb-5 p-5 text-white rounded-4xl bg-white/20 backdrop-blur-xs">
      <Balans />
    </div>
    <!-- body -->
    <DashMain />
    <ExpensesMontly />
    <TranzactionsTable />
  </div>
</template>

<style></style>
