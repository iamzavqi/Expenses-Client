<script setup>
import {
  Select,
  SelectContent,
  SelectGroup,
  SelectItem,
  SelectLabel,
  SelectTrigger,
  SelectValue,
} from '@/components/ui/select'
import { Input } from '@/components/ui/input'
import { Button } from '@/components/ui/button'
import { Spinner } from '@/components/ui/spinner'
import ExpensesMonthlyTable from '@/table/expensesMonthlyTable.vue'
import InvestsMonthlyTable from '@/table/investsMonthlyTable.vue'
const date = [
  'Yanvar',
  'Fevral',
  'Mart',
  'Aprel',
  'May',
  'Iyun',
  'Iyul',
  'Avgust',
  'Sentyabr',
  'Oktyabr',
  'Noyabr',
  'Dekabr',
]

import { ref, reactive, onMounted } from 'vue'
import { storeToRefs } from 'pinia'
import { useApiStore } from '@/stores/api/api'
import { useStateStore } from '@/stores/state'


const api = useApiStore()
const { monthly } = storeToRefs(useStateStore())

const loading = ref(false)
const toggle = ref(false)
const state = reactive({
  year: new Date().getFullYear(),
  month: new Date().getMonth(),
  amount: 0,
  method: '1',
})

const add = () => {
  loading.value = true
  toggle.value = true
  state.amount = 0
  api
    .getAxios({
      url: `report/monthly?year=${state.year}&month=${state.month}&method=${state.method}`,
    })
    .then((res) => {
      monthly.value = { ...res.data }
      console.log(res.data)
      loading.value = false
      if (monthly.value.expensesResult.length > 0) {
        for (let el of monthly.value.expensesResult) {
          state.amount += el.total
        }
      } else {
        for (let el of monthly.value.investsResult) {
        state.amount += el.total
      }
      }
    })
}

const onReset = () => {
  state.amount = 0
  monthly.value = {}
}
onMounted(() => {
  monthly.value = {}
})
</script>

<template>
  <div class="pt-8 pb-2 text-xl">Oylik hisobotni olish</div>
  <div class="mb-5 flex gap-10 flex-wrap">
    <div class="w-50">
      <Select v-model="state.method" @update:model-value="onReset">
        <SelectTrigger class="w-full">
          <SelectValue placeholder="Kategoriyani tanlang" />
        </SelectTrigger>
        <SelectContent>
          <SelectGroup>
            <SelectLabel>Kategoriyalar</SelectLabel>
            <SelectItem value="1">Xarajatlar</SelectItem>
            <SelectItem value="0">Sarmoyalar</SelectItem>
          </SelectGroup>
        </SelectContent>
      </Select>
    </div>
    <div class="w-50">
      <Select v-model="state.month">
        <SelectTrigger class="w-full">
          <SelectValue placeholder="Oyni tanlang" />
        </SelectTrigger>
        <SelectContent>
          <SelectGroup>
            <SelectLabel>Oylar ro'yxati</SelectLabel>
            <SelectItem v-for="(item, index) in date" :key="index" :value="index">{{
              item
            }}</SelectItem>
          </SelectGroup>
        </SelectContent>
      </Select>
    </div>
    <div class="w-50">
      <Input v-model="state.year" />
    </div>
    <Button
      @click="add()"
      :disabled="loading"
      class="bg-yellow-500 hover:bg-yellow-400 cursor-pointer"
    >
      <Spinner v-if="loading" />
      Yuborish
    </Button>
  </div>
  <div v-if="toggle" class="text-center text-3xl font-bold text-yellow-400">
    {{ state.amount.toLocaleString() }} so'm
  </div>

  <ExpensesMonthlyTable v-if="state.method == '1'"/>
  <InvestsMonthlyTable v-else />
</template>
