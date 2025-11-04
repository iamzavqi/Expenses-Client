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
  AlertDialog,
  AlertDialogAction,
  AlertDialogCancel,
  AlertDialogContent,
  AlertDialogDescription,
  AlertDialogFooter,
  AlertDialogHeader,
  AlertDialogTitle,
  AlertDialogTrigger,
} from '@/components/ui/alert-dialog'
import { Popover, PopoverContent, PopoverTrigger } from '@/components/ui/popover'

import { onMounted } from 'vue'
import { storeToRefs } from 'pinia'
import { useRoute } from 'vue-router'
import { convertDate } from '@/func/date'
import { useApiStore } from '@/stores/api/api'
import { useStateStore } from '@/stores/state'
const api = useApiStore()
const { user, ListRentPayment } = storeToRefs(useStateStore())

const { clientId } = useRoute().params

const date = [
  'yanvar',
  'fevral',
  'mart',
  'aprel',
  'may',
  'iyun',
  'iyul',
  'avgust',
  'sentyabr',
  'oktyabr',
  'noyabr',
  'dekabr',
]

const deleteItem = (id) => {
  alert('Bu funksional hozircha o\'chirilgan')
  /* api.deleteAxios({
    url: `rentpayment/${id}`
  }).then(res => {
    ListRentPayment.value = ListRentPayment.value.filter(e => e._id !== id)
  }) */
}

onMounted(() => {
  api
    .getAxios({
      url: `rentpayment/getAll/${clientId}`,
    })
    .then((res) => {
      ListRentPayment.value = [...res.data]
    })
})
</script>

<template>
  <Table>
    <TableCaption class="text-white/70"
      >kommunaldan yig'ilgan pullarni chiqarib olingani</TableCaption
    >
    <TableHeader>
      <TableRow class="hover:bg-white/0">
        <TableHead class="text-white"> Necha pul </TableHead>
        <TableHead class="text-white">Ma'lumot</TableHead>
        <TableHead class="text-white"> Sana </TableHead>
        <TableHead v-if="user.role === 'admin'" class="text-white text-right"> edit </TableHead>
      </TableRow>
    </TableHeader>
    <TableBody v-if="Array.isArray(ListRentPayment) && ListRentPayment.length > 0">
      <TableRow v-for="item in ListRentPayment" class="hover:bg-white/10 border-b-white/40">
        <TableCell>
          <div v-if="item.method == 0">
            <div
              class="my-2 inline-flex items-center rounded-md bg-green-400/10 px-2 py-1 font-medium text-green-400 inset-ring inset-ring-green-500/20"
            >
              + {{ item.amount.toLocaleString() }}
              <span class="text-xs text-white pl-2">so'm</span>
            </div>
            <div class="text-green-300">{{ date[item.month] }}, {{ item.year }}</div>
          </div>
          <div v-else>
            <div
              class="my-2 inline-flex items-center rounded-md bg-pink-400/10 px-2 py-1 font-medium text-pink-400 inset-ring inset-ring-green-500/20"
            >
              - {{ item.amount.toLocaleString() }}
              <span class="text-xs text-white pl-2">so'm</span>
            </div>
            <div class="text-pink-300">{{ date[item.month] }}, {{ item.year }}</div>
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
                <div v-if="item.title" class="mb-3 pb-1 text-center capitalize border-b">{{ item.title }}</div>
                <div v-if="item.text" class="text-xs">
                  {{ item.text }}
                </div>
              </div>
            </PopoverContent>
          </Popover>
        </TableCell>
        <TableCell>
          <span
            class="inline-flex items-center rounded-md bg-blue-300/10 px-2 py-1 font-medium text-blue-300 inset-ring inset-ring-blue-300/30"
            >{{ convertDate(item.createdAt, 1) }}</span
          >
        </TableCell>
        <TableCell v-if="user.role === 'admin'" class="text-right">
          <AlertDialog>
            <AlertDialogTrigger>
              <i class="fa-solid fa-trash cursor-pointer"></i>
            </AlertDialogTrigger>
            <AlertDialogContent>
              <AlertDialogHeader>
                <AlertDialogTitle>Bu ma'lumotni o'chirib yubormoqchimisiz?</AlertDialogTitle>
                <AlertDialogDescription>
                  Bu harakatni bekor qilib bo'lmaydi. Bu sizning hisobingizni doimiy ravishda
                  o'chirib tashlaydi va ma'lumotlaringizni bizning serverlarimizdan olib tashlaydi.
                </AlertDialogDescription>
              </AlertDialogHeader>
              <AlertDialogFooter>
                <AlertDialogCancel>Bekor qilish</AlertDialogCancel>
                <AlertDialogAction @click="deleteItem(item._id)">Davom etish</AlertDialogAction>
              </AlertDialogFooter>
            </AlertDialogContent>
          </AlertDialog>
        </TableCell>
      </TableRow>
    </TableBody>
  </Table>
</template>
