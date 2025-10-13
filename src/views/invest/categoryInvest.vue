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
const date = new Date()
const year = date.getFullYear()
const month = date.getMonth()

import { ref, reactive, onMounted } from 'vue'
import router from '@/router'
import { convertDate } from '@/func/date'
import { storeToRefs } from 'pinia'
import { useApiStore } from '@/stores/api/api'
import { useStateStore } from '@/stores/state'
const api = useApiStore()
const { invest } = storeToRefs(useStateStore())

const state = reactive({
  name: '',
})
const open = ref(false)
const openModal = () => {
  open.value = true
  router.push('/invest')
}

const update = (id) => {
  api
    .patchAxios({
      url: `categoryInvest/${id}`,
      data: state,
    })
    .then((res) => {
      invest.value = invest.value.map((e) => {
        if (e._id == res.data._id) {
          return res.data
        } else {
          return e
        }
      })
    })
  open.value = false
}

onMounted(() => {
  api
    .getAxios({
      url: `categoryInvest/getAll?year=${year}&month=${month}`,
    })
    .then((res) => {
      invest.value = [...res.data]
    })
})
</script>

<template>
  <div v-if="Array.isArray(invest) && invest.length > 0" class="pt-5">
    <div
      v-for="item in invest"
      class="mb-6 p-2 flex justify-between items-center rounded-lg bg-slate-800"
    >
      <div
        @click="router.push(`/invest/${item._id}`)"
        class="flex items-center gap-5 cursor-pointer"
      >
        <div class="w-10 h-10 bg-white/20 rounded-xl flex justify-center items-center">
          <i class="fa-solid fa-money-bill-transfer text-xl text-green-400"></i>
        </div>
        <div>
          <div class="text-md font-light capitalize text-white">{{ item.name }}</div>
          <div class="pt-1 font-medium text-green-400">
            +{{ item.monthAmount.toLocaleString() }}
            <span class="text-white text-xs font-light">so'm</span>
          </div>
        </div>
      </div>
      <div class="text-sm text-[#bec3c8]">
        {{ convertDate(item.createdAt) }}
      </div>
      <div>
        <AlertDialog>
          <AlertDialogTrigger>
            <i
              @click="state.name = item.name"
              class="fa-solid fa-pen-to-square text-xl text-white cursor-pointer"
            ></i>
          </AlertDialogTrigger>
          <AlertDialogContent>
            <AlertDialogHeader>
              <AlertDialogTitle>Investitsiya, yangilash</AlertDialogTitle>
              <AlertDialogDescription>
                <FormField name="price">
                  <FormItem class="mt-5">
                    <FormLabel>Nomi</FormLabel>
                    <FormControl>
                      <Input type="text" autocomplete="off" v-model="state.name" />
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
                :disabled="state.name ? false : true"
                @click="update(item._id)"
                >Davom etish</AlertDialogAction
              >
            </AlertDialogFooter>
          </AlertDialogContent>
        </AlertDialog>
      </div>
    </div>
  </div>
</template>
