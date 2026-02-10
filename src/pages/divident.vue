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
import dividentTable from '@/table/dividentTable.vue'

import { ref } from 'vue'
import { storeToRefs } from 'pinia'
import { useApiStore } from '@/stores/api/api'
import { useStateStore } from '@/stores/state'
const api = useApiStore()
const { dividentList } = storeToRefs(useStateStore())

const state = ref({
  text: '',
  date: '',
  amount: 0,
})

const mask = (e) => {
  let value = e.target.value
  value = value.replace(/\s+/g, '').replace(/[^0-9]/gi, '')
  value = new Intl.NumberFormat('ru-RU').format(value)
  state.value.amount = value
}

const add = () => {
  state.value.amount = +state.value.amount
    .split('')
    .filter((e) => e.trim() !== '')
    .join('')
  const date = new Date(
    Date.UTC(state.value.date.year, state.value.date.month - 1, state.value.date.day),
  )
  api
    .postAxios({
      url: 'divident/create',
      data: {
        text: state.value.text,
        date: date,
        amount: state.value.amount,
      },
    })
    .then((res) => {
      state.value.text = ''
      state.value.amount = 0
      state.value.date = ''
      dividentList.value = [res.data, ...dividentList.value]
    })
}
</script>

<template>
  <div>
    <div class="p-4 text-xl font-medium flex justify-between items-center text-white">
      <div class="text-white">Divident</div>
      <div>
        <AlertDialog>
          <AlertDialogTrigger>
            <Button class="bg-white text-black hover:bg-white/80 cursor-pointer">Qo'shish</Button>
          </AlertDialogTrigger>
          <AlertDialogContent>
            <AlertDialogHeader>
              <AlertDialogTitle>Divient olingani haqida</AlertDialogTitle>
              <AlertDialogDescription>
                <FormField name="amount">
                  <FormItem class="mt-5">
                    <FormLabel>Necha pul</FormLabel>
                    <FormControl>
                      <Input type="text" autocomplete="off" v-model="state.amount" @input="mask" />
                    </FormControl>
                  </FormItem>
                </FormField>
                <FormField name="text">
                  <FormItem class="mt-5">
                    <FormLabel>qo'shimcha ma'lumot</FormLabel>
                    <FormControl>
                      <Input type="text" autocomplete="off" v-model="state.text" />
                    </FormControl>
                  </FormItem>
                </FormField>
                <FormField name="date">
                  <FormItem class="mt-5">
                    <FormLabel>Sana</FormLabel>
                    <FormControl>
                      <Calendar class="w-65" v-model="state.date" />
                    </FormControl>
                  </FormItem>
                </FormField>
              </AlertDialogDescription>
            </AlertDialogHeader>
            <AlertDialogFooter>
              <AlertDialogCancel
                class="bg-red-500 text-white hover:bg-red-400 hover:text-white cursor-pointer"
                >Bekor qilish</AlertDialogCancel
              >
              <AlertDialogAction
                class="cursor-pointer"
                :disabled="state.text && state.amount && state.date.day ? false : true"
                @click="add"
                >Davom etish</AlertDialogAction
              >
            </AlertDialogFooter>
          </AlertDialogContent>
        </AlertDialog>
      </div>
    </div>
    <dividentTable />
  </div>
</template>

<style></style>
