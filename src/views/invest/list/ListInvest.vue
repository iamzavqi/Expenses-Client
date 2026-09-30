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
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Calendar } from '@/components/ui/calendar'
import { Popover, PopoverContent, PopoverTrigger } from '@/components/ui/popover'

import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import { convertDate } from '@/func/date'
import { storeToRefs } from 'pinia'
import { useApiStore } from '@/stores/api/api'
import { useStateStore } from '@/stores/state'

const { id } = useRoute().params
const api = useApiStore()
const { oneInvest } = storeToRefs(useStateStore())

const state = ref({
  text: '',
  amount: '',
  date: ''
})
const parse = (text, amount, date) => {
  state.value.text = text
  state.value.amount = amount
}

const update = (payId) => {
  api
    .patchAxios({
      url: `invest/${id}/${payId}?day=${state.value.date.day}&month=${state.value.date.month}&year=${state.value.date.year}`,
      data: state.value,
    })
    .then((res) => {
      oneInvest.value = oneInvest.value.map((e) => {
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

onMounted(() => {
  api
    .getAxios({
      url: `categoryInvest/getOne/${id}`,
    })
    .then((res) => {
      oneInvest.value = [...res.data.history]
    })
})
</script>

<template>
  <div class="text-white"></div>
  <div v-if="Array.isArray(oneInvest) && oneInvest.length > 0" class="pt-5">
    <div
      v-for="item in oneInvest"
      class="mb-6 p-2 flex justify-between items-center rounded-lg bg-slate-800"
    >
      <div class="flex items-center gap-5 cursor-pointer">
        <div class="w-10 h-10 bg-white/20 rounded-xl flex justify-center items-center">
          <i class="fa-solid fa-circle-check text-2xl text-green-400"></i>
        </div>
        <div>
          <div class="text-sm font-light text-white">{{ item.text }}</div>
          <div class="pt-1 font-medium text-green-400">
            + {{ item.amount.toLocaleString() }}
            <span class="text-white text-xs font-light">so'm</span>
          </div>
        </div>
      </div>
      <div v-if="item.date" class="text-sm text-[#bec3c8]">{{ convertDate(item.date, 1) }}</div>
      <div v-else class="text-sm text-[#bec3c8]">{{ convertDate(item.createdAt, 1) }}</div>
      <div>
        <AlertDialog>
          <AlertDialogTrigger>
            <i
              @click="parse(item.text, item.amount, item.date)"
              class="fa-solid fa-pen-to-square text-xl text-white cursor-pointer"
            ></i>
          </AlertDialogTrigger>
          <AlertDialogContent>
            <AlertDialogHeader>
              <AlertDialogTitle>Investitsiya, yangilash</AlertDialogTitle>
              <AlertDialogDescription>
                <FormField name="price">
                  <FormItem class="mt-5">
                    <FormLabel>Necha pul</FormLabel>
                    <FormControl>
                      <Input type="number" autocomplete="off" v-model="state.amount" />
                    </FormControl>
                  </FormItem>
                </FormField>
                <FormField name="price">
                  <FormItem class="mt-5">
                    <FormLabel>Ma'lumot</FormLabel>
                    <FormControl>
                      <Input type="text" autocomplete="off" v-model="state.text" />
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
                :disabled="state.amount && state.text ? false : true"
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
