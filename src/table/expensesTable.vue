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
import { FormControl, FormField, FormItem, FormLabel } from '@/components/ui/form'
import { Input } from '@/components/ui/input'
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
import { Calendar } from '@/components/ui/calendar'
import { Spinner } from '@/components/ui/spinner'

import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import { convertDate } from '@/func/date'
import { storeToRefs } from 'pinia'
import { useApiStore } from '@/stores/api/api'
import { useUrlStore } from '@/stores/api/url'
import { useStateStore } from '@/stores/state'
const { categoryId } = useRoute().params

const api = useApiStore()
const { user, expenses } = storeToRefs(useStateStore())
const { url } = storeToRefs(useUrlStore())

const limit = ref(5)
const loading = ref(false)
const finished = ref(false)
const state = ref({
  title: '',
  body: '',
  pictures: [],
  amount: '',
  date: '',
})
const stateImage = ref('')

const mask = (e) => {
  let value = e.target.value
  value = value.replace(/\s+/g, '').replace(/[^0-9]/gi, '')
  value = new Intl.NumberFormat('ru-RU').format(value)
  state.value.amount = value
}
const parse = (data) => {
  state.value.title = data.title
  state.value.body = data.body
  state.value.amount = String(data.pay.amount)
}

const showImg = (val) => (stateImage.value = val)
const update = (id) => {
  state.value.amount = +state.value.amount
    .split('')
    .filter((e) => e.trim() !== '')
    .join('')
  api
    .patchAxios({
      url: `expenses/${id}?day=${state.value.date.day}&month=${state.value.date.month}&year=${state.value.date.year}`,
      data: state.value,
    })
    .then((res) => {
      expenses.value = expenses.value.map((e) => {
        if (e._id == res.data._id) {
          return res.data
        } else {
          return e
        }
      })
    })
    state.value.date = ''
}
const deleteItem = (id) => {
  api.deleteAxios({ url: `expenses/${id}` }).then((res) => {
    expenses.value = expenses.value.filter((e) => e._id !== res.data._id)
  })
}

const moreExpenses = () => {
  loading.value = true
  limit.value += 5
  api
    .getAxios({
      url: `expenses/getByCategory/${categoryId}?limit=${limit.value}`,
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
      url: `expenses/getByCategory/${categoryId}?limit=${limit.value}`,
    })
    .then((res) => {
      expenses.value = [...res.data]
    })
})
</script>

<template>
  <Table>
    <TableCaption class="text-white/70">Xarajatlar</TableCaption>
    <TableHeader>
      <TableRow class="hover:bg-white/0">
        <TableHead class="text-white"> Xarajat nomi </TableHead>
        <TableHead class="text-white">Ma'lumot</TableHead>
        <TableHead class="text-white"> Sana </TableHead>
        <TableHead v-if="user.role === 'admin'" class="text-white text-right"> edit </TableHead>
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
          <span v-if="item.date"
            class="inline-flex items-center rounded-md bg-blue-300/10 px-2 py-1 font-medium text-blue-300 inset-ring inset-ring-blue-300/30"
            >{{ convertDate(item.date, 1) }}</span
          >
          <span v-else
            class="inline-flex items-center rounded-md bg-red-300/10 px-2 py-1 font-medium text-red-300 inset-ring inset-ring-red-300/30"
            >{{ convertDate(item.createdAt, 1) }}</span
          >
        </TableCell>
        <TableCell v-if="user.role === 'admin'" class="text-right">
          <AlertDialog>
            <AlertDialogTrigger>
              <i
                @click="parse(item)"
                class="fa-solid fa-pen-to-square pr-8 text-white cursor-pointer"
              ></i>
            </AlertDialogTrigger>
            <AlertDialogContent>
          <AlertDialogHeader>
            <AlertDialogTitle>Xarajat haqida</AlertDialogTitle>
            <AlertDialogDescription>
              <FormField name="title">
                <FormItem class="mt-5">
                  <FormLabel>Nom kiriting</FormLabel>
                  <FormControl>
                    <Input type="text" autocomplete="off" v-model="state.title" />
                  </FormControl>
                </FormItem>
              </FormField>
              <FormField name="date">
                <FormItem class="mt-5">
                  <FormLabel>To'liqroq ma'lumot</FormLabel>
                  <FormControl>
                    <Input type="text" autocomplete="off" v-model="state.body" />
                  </FormControl>
                </FormItem>
              </FormField>
              <FormField name="date">
                <FormItem class="mt-5">
                  <FormLabel>Sanani tanlang</FormLabel>
                  <FormControl>
                    <div class="flex items-center gap-5">
                      <div class="text-lg">{{ state.date }}</div>
                      <div>
                        <Popover>
                          <PopoverTrigger>
                            <div>
                              <Button class="bg-violet-600"
                                >Date <i class="fa-solid fa-calendar-days text-xl"></i
                              ></Button>
                            </div>
                          </PopoverTrigger>
                          <PopoverContent class="bg-white/30 border-0 backdrop-blur-lg">
                            <Calendar v-model="state.date" />
                          </PopoverContent>
                        </Popover>
                      </div>
                    </div>
                  </FormControl>
                </FormItem>
              </FormField>
              <FormField name="price">
                <FormItem class="mt-5">
                  <FormLabel>Narxi</FormLabel>
                  <FormControl>
                    <Input type="text" autocomplete="off" v-model="state.amount" @input="mask" />
                  </FormControl>
                </FormItem>
              </FormField>
             <!--  <FormField name="picture">
                <div class="pt-3 flex gap-5 flex-wrap">
                  <img
                    v-for="(image, index) in images"
                    :key="index"
                    :src="image"
                    alt="Preview Image"
                    class="w-30 h-30 mt-5 object-cover rounded-2xl shadow-xl shadow-sky-300/50"
                  />
                </div>
                <FormItem class="mt-5">
                  <FormControl>
                    <Label for="picture" class="w-35">
                      <div
                        class="p-3 border-2 border-dotted border-sky-300 rounded-xl cursor-pointer"
                      >
                        Rasm yuklash
                      </div>
                    </Label>
                    <Input id="picture" type="file" multiple @change="handleFiles" class="hidden" />
                  </FormControl>
                </FormItem>
              </FormField> -->
            </AlertDialogDescription>
          </AlertDialogHeader>
          <AlertDialogFooter>
            <AlertDialogCancel
              class="bg-red-500 text-white hover:bg-red-400 hover:text-white cursor-pointer"
              >Bekor qilish</AlertDialogCancel
            >
            <AlertDialogAction
              class="cursor-pointer"
              :disabled="state.title && state.amount ? false : true"
              @click="update(item._id)"
              >Yangilash</AlertDialogAction
            >
          </AlertDialogFooter>
        </AlertDialogContent>
          </AlertDialog>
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
