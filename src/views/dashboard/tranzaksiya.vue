<script setup>
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogHeader,
  DialogTitle,
  DialogFooter,
  DialogTrigger,
} from '@/components/ui/dialog'
import { Button } from '@/components/ui/button'
import { Spinner } from '@/components/ui/spinner'

import { ref, onMounted } from 'vue'
import { storeToRefs } from 'pinia'
import { convertDate } from '@/func/date'
import { useApiStore } from '@/stores/api/api'
import { useUrlStore } from '@/stores/api/url'
import { useStateStore } from '@/stores/state'
const api = useApiStore()
const { url } = storeToRefs(useUrlStore())
const { expenses } = storeToRefs(useStateStore())

const limit = ref(5)
const loading = ref(false)
const finished = ref(false)
const stateImage = ref('')
const showImg = (val) => (stateImage.value = val)

const moreExpenses = () => {
  loading.value = true
  limit.value += 5
  api
    .getAxios({
      url: `expenses/getAll?limit=${limit.value}`,
    })
    .then((res) => {
      expenses.value = [...res.data]
      loading.value = false
      finished.value = limit.value > expenses.value.length
    })
}

onMounted(() => {
  api
    .getAxios({
      url: `expenses/getAll?limit=${limit.value}`,
    })
    .then((res) => {
      expenses.value = [...res.data]
    })
})
</script>

<template>
  <div v-if="Array.isArray(expenses) && expenses.length > 0" class="pt-5">
    <div class="pb-2 font-light">Oxirgi tranzaksiyalar</div>
    <div
      v-for="item in expenses"
      class="mb-6 p-2 flex justify-between items-center rounded-lg bg-slate-800"
    >
      <div class="flex items-center gap-5 cursor-pointer">
        <Dialog v-if="item.picture.length > 0">
          <DialogTrigger>
            <div
              @click="showImg(`${url}/image/${item.picture[0]}`)"
              class="w-10 h-10 rounded-xl flex justify-center items-center overflow-hidden"
            >
              <img
                class="w-full h-full object-cover"
                :src="`${url}/image/${item.picture[0]}`"
                alt="image"
              /></div
          ></DialogTrigger>
          <DialogContent>
            <DialogHeader>
              <DialogTitle>{{ item.title }}</DialogTitle>
              <DialogDescription>
                {{ item.body }}
              </DialogDescription>
            </DialogHeader>
            <DialogFooter>
              <div class="w-full">
                <div class="pb-2 flex gap-3">
                  <img
                    v-for="elem in item.picture"
                    @click="showImg(`${url}/image/${elem}`)"
                    class="w-15 h-15 object-cover rounded-xl"
                    :src="`${url}/image/${elem}`"
                    alt="image"
                  />
                </div>
                <div class="w-full flex justify-center">
                  <img class="rounded-lg sm:w-[400px]" :src="stateImage" alt="" />
                </div>
              </div>
            </DialogFooter>
          </DialogContent>
        </Dialog>
        <div v-else class="w-10 h-10 bg-white/20 rounded-xl flex justify-center items-center">
          <i class="fa-solid fa-tags text-2xl text-sky-400"></i>
        </div>
        <div>
          <div class="text-sm font-light">{{ item.title }}</div>
          <div class="pt-1 font-medium text-red-400">
            -{{ item.pay.amount.toLocaleString() }}
            <span class="text-white text-xs font-light">so'm</span>
          </div>
        </div>
      </div>
      <div class="text-sm text-[#bec3c8]">{{ convertDate(item.createdAt) }}</div>
    </div>
    <div class="mb-5 text-center">
      <Button v-if="finished" class="bg-pink-500 hover:bg-pink-400 cursor-pointer"> tugadi </Button>
      <Button
        v-else
        @click="moreExpenses()"
        :disabled="loading"
        class="bg-violet-500 hover:bg-violet-400 cursor-pointer"
      >
        <Spinner v-if="loading" />
        yana
      </Button>
    </div>
  </div>
</template>
