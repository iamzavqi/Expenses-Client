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
import { Button } from '@/components/ui/button'
import { Calendar } from '@/components/ui/calendar'
import { Popover, PopoverContent, PopoverTrigger } from '@/components/ui/popover'
import ListInvest from './list/ListInvest.vue'

import { ref, reactive, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import { storeToRefs } from 'pinia'
import { useApiStore } from '@/stores/api/api'
import { useStateStore } from '@/stores/state'
const api = useApiStore()
const { oneInvest } = storeToRefs(useStateStore())

const { id } = useRoute().params
const name = ref('')
const state = reactive({
  amount: '',
  text: '',
  date: '',
})

const mask = (e) => {
  let value = e.target.value
  value = value.replace(/\s+/g, '').replace(/[^0-9]/gi, '')
  value = new Intl.NumberFormat('ru-RU').format(value)
  state.amount = value
}
const cancel = () => {
  state.amount = ''
  state.text = ''
  state.date = ''
}
const add = () => {
  console.log(state.date)
  state.amount = +state.amount
    .split('')
    .filter((e) => e.trim() !== '')
    .join('')
  api
    .postAxios({
      url: `invest/create/${id}?day=${state.date.day}&month=${state.date.month}&year=${state.date.year}`,
      data: { ...state },
    })
    .then((res) => {
      oneInvest.value = [res.data.pay, ...oneInvest.value]
    })
}
onMounted(() => {
  api
    .getAxios({
      url: `categoryInvest/getOne/${id}`,
    })
    .then((res) => {
      name.value = res.data.name
    })
})
</script>

<template>
  <div class="p-4 text-xl font-medium flex justify-between items-center text-white">
    <div class="capitalize text-white">{{ name }}</div>
    <div>
      <AlertDialog>
        <AlertDialogTrigger>
          <Button class="bg-white text-black hover:bg-white/80 cursor-pointer">Qo'shish</Button>
        </AlertDialogTrigger>
        <AlertDialogContent>
          <AlertDialogHeader>
            <AlertDialogTitle>Investitsiya qilish</AlertDialogTitle>
            <AlertDialogDescription>
              <FormField name="price">
                <FormItem class="mt-5">
                  <FormLabel>Necha pul</FormLabel>
                  <FormControl>
                    <Input type="text" autocomplete="off" v-model="state.amount" @input="mask" />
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
              @click="add"
              >Davom etish</AlertDialogAction
            >
          </AlertDialogFooter>
        </AlertDialogContent>
      </AlertDialog>
    </div>
  </div>
  <ListInvest />
</template>

<style></style>
