<script setup>
import {
  Table,
  TableBody,
  TableCaption,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from '@/components/ui/table'
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogHeader,
  DialogTitle,
  DialogFooter,
  DialogTrigger,
} from '@/components/ui/dialog'
import { Popover, PopoverContent, PopoverTrigger } from '@/components/ui/popover'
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
	<div class="pt-20 text-right">Oxirgi tranzaksiyalar</div>
  <Table>
    <TableCaption class="text-white/70">Xarajatlar</TableCaption>
    <TableHeader>
      <TableRow class="hover:bg-white/0">
        <TableHead class="text-white"> So'ngi xarajatlar</TableHead>
        <TableHead class="text-white">Ma'lumot</TableHead>
        <TableHead class="text-white"> Sana </TableHead>
      </TableRow>
    </TableHeader>
    <TableBody v-if="Array.isArray(expenses) && expenses.length > 0">
      <TableRow v-for="item in expenses" class="hover:bg-white/10 border-b-white/40">
        <TableCell>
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
              <div class="text-sm font-light text-white">{{ item.title }}</div>
              <div
                class="my-2 inline-flex items-center rounded-md bg-yellow-400/10 px-2 py-1 font-medium text-yellow-400 inset-ring inset-ring-yellow-500/20"
              >
                - {{ item.pay.amount.toLocaleString() }}
                <span class="text-xs text-white pl-2">so'm</span>
              </div>
            </div>
          </div>
        </TableCell>
        <TableCell>
          <Popover>
            <PopoverTrigger>
              <span
                class="inline-flex items-center rounded-md bg-gray-300/10 px-2 py-1 text-xs font-medium text-gray-200 inset-ring inset-ring-gray-300/20"
                >batafsil</span
              >
            </PopoverTrigger>
            <PopoverContent class="bg-black/40 text-white backdrop-blur border-white/30">
              <div>
                <div class="text-xs text-right">{{ convertDate(item.createdAt) }}</div>
                <div class="text-">
                  {{ item.body }}
                </div>
              </div>
            </PopoverContent>
          </Popover>
        </TableCell>
        <TableCell>
          <span
            v-if="item.date"
            class="inline-flex items-center rounded-md bg-blue-300/10 px-2 py-1 font-medium text-blue-300 inset-ring inset-ring-blue-300/30"
            >{{ convertDate(item.date, 1) }}</span
          >
          <span
            v-else
            class="inline-flex items-center rounded-md bg-blue-300/10 px-2 py-1 font-medium text-blue-300 inset-ring inset-ring-blue-300/30"
            >{{ convertDate(item.createdAt, 1) }}</span
          >
        </TableCell>
      </TableRow>
    </TableBody>
  </Table>
  <div class="mt-10 text-center">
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
</template>
