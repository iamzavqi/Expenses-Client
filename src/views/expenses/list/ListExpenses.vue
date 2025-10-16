<script setup>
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
import { Button } from '@/components/ui/button'
import { Spinner } from '@/components/ui/spinner'

import { ref, reactive, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import { convertDate } from '@/func/date'
import { storeToRefs } from 'pinia'
import { useApiStore } from '@/stores/api/api'
import { useUrlStore } from '@/stores/api/url'
import { useStateStore } from '@/stores/state'
const { categoryId } = useRoute().params

const api = useApiStore()
const { user, expenses } = storeToRefs(useStateStore())
const { urlImg } = storeToRefs(useUrlStore())

const limit = ref(5)
const loading = ref(false)
const finished = ref(false)
const state = reactive({
  title: '',
  body: '',
  pictures: [],
  amount: '',
})
const stateImage = ref('')

const parse = (data) => {
  state.title = data.title
  state.body = data.body
  state.amount = data.pay.amount
}

const showImg = (val) => (stateImage.value = val)
const update = (id) => {
  api
    .patchAxios({
      url: `expenses/${id}`,
      data: state,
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
  state.amount = ''
  state.text = ''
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
  <div class="text-white"></div>
  <div v-if="Array.isArray(expenses) && expenses.length > 0" class="pt-5">
    <div
      v-for="item in expenses"
      class="mb-6 p-2 flex justify-between items-center rounded-lg bg-slate-800"
    >
      <div class="flex items-center gap-5 cursor-pointer">
        <Dialog v-if="item.picture.length > 0">
          <DialogTrigger>
            <div
              @click="showImg(`${urlImg}/static/${item.picture[0]}`)"
              class="w-10 h-10 rounded-xl flex justify-center items-center overflow-hidden"
            >
              <img
                class="w-full h-full object-cover"
                :src="`${urlImg}/static/${item.picture[0]}`"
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
                    @click="showImg(`${urlImg}/static/${elem}`)"
                    class="w-15 h-15 object-cover rounded-xl"
                    :src="`${urlImg}/static/${elem}`"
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
          <div class="pt-1 font-medium text-red-400">
            - {{ item.pay.amount.toLocaleString() }}
            <span class="text-white text-xs font-light">so'm</span>
          </div>
        </div>
      </div>
      <div class="text-sm text-[#bec3c8]">{{ convertDate(item.createdAt) }}</div>
      <div v-if="user.role === 'admin'">
        <AlertDialog>
          <AlertDialogTrigger>
            <i
              @click="parse(item)"
              class="fa-solid fa-pen-to-square pr-8 text-white cursor-pointer"
            ></i>
          </AlertDialogTrigger>
          <AlertDialogContent>
            <AlertDialogHeader>
              <AlertDialogTitle>Xarajat, yangilash</AlertDialogTitle>
              <AlertDialogDescription>
                <FormField name="title">
                  <FormItem class="mt-5">
                    <FormLabel>Nom kiriting</FormLabel>
                    <FormControl>
                      <Input type="text" autocomplete="off" v-model="state.title" />
                    </FormControl>
                  </FormItem>
                </FormField>
                <FormField name="body">
                  <FormItem class="mt-5">
                    <FormLabel>To'liqroq ma'lumot</FormLabel>
                    <FormControl>
                      <Input type="text" autocomplete="off" v-model="state.body" />
                    </FormControl>
                  </FormItem>
                </FormField>
                <FormField name="price">
                  <FormItem class="mt-5">
                    <FormLabel>Narxi</FormLabel>
                    <FormControl>
                      <Input type="number" autocomplete="off" v-model="state.amount" />
                    </FormControl>
                  </FormItem>
                </FormField>
              </AlertDialogDescription>
            </AlertDialogHeader>
            <AlertDialogFooter>
              <AlertDialogCancel
                class="bg-red-500 text-white hover:bg-red-400 hover:text-white cursor-pointer"
                @click="cancel"
                >Bekor qilish</AlertDialogCancel
              >
              <AlertDialogAction
                class="cursor-pointer"
                :disabled="state.title && state.amount ? false : true"
                @click="update(item._id)"
                >Davom etish</AlertDialogAction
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
                Bu harakatni bekor qilib bo'lmaydi. Bu sizning hisobingizni doimiy ravishda o'chirib
                tashlaydi va ma'lumotlaringizni bizning serverlarimizdan olib tashlaydi.
              </AlertDialogDescription>
            </AlertDialogHeader>
            <AlertDialogFooter>
              <AlertDialogCancel>Bekor qilish</AlertDialogCancel>
              <AlertDialogAction @click="deleteItem(item._id)">Davom etish</AlertDialogAction>
            </AlertDialogFooter>
          </AlertDialogContent>
        </AlertDialog>
      </div>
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
