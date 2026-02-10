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
import { Label } from '@/components/ui/label'
import { Input } from '@/components/ui/input'
import { Button } from '@/components/ui/button'
import { Calendar } from '@/components/ui/calendar'
import { Popover, PopoverContent, PopoverTrigger } from '@/components/ui/popover'

import ExpensesTable from '@/table/expensesTable.vue'

import { reactive } from 'vue'
import { useRoute } from 'vue-router'
import { storeToRefs } from 'pinia'
import { useApiStore } from '@/stores/api/api'
import { useStateStore } from '@/stores/state'
const api = useApiStore()
const { expenses } = storeToRefs(useStateStore())

const state = reactive({
  title: '',
  body: '',
  pictures: [],
  amount: '',
  date: '',
})
const images = reactive([])
const mask = (e) => {
  let value = e.target.value
  value = value.replace(/\s+/g, '').replace(/[^0-9]/gi, '')
  value = new Intl.NumberFormat('ru-RU').format(value)
  state.amount = value
}
const handleFiles = (event) => {
  for (let file of event.target.files) {
    state.pictures.push(file)
    images.push(URL.createObjectURL(file))
  }
}
const { categoryId, name } = useRoute().params

let formData = new FormData()
const cancel = () => {
  formData = new FormData()
  state.title = ''
  state.body = ''
  state.pictures = []
  state.amount = ''
}
const add = () => {
  state.amount = +state.amount
    .split('')
    .filter((e) => e.trim() !== '')
    .join('')

  formData = new FormData()
  for (let img of state.pictures) {
    formData.append('pictures', img)
  }
  formData.append('title', state.title)
  formData.append('body', state.body)
  formData.append('amount', state.amount)
  api
    .postFormData({
      url: `expenses/create/${categoryId}?day=${state.date.day}&month=${state.date.month}&year=${state.date.year}`,
      data: formData,
    })
    .then((res) => {
      expenses.value = [res.data, ...expenses.value]
    })
  state.title = ''
  state.body = ''
  state.pictures = []
  state.amount = ''
  state.date = ''
  formData.delete('title')
  formData.delete('body')
  formData.delete('amount')
  formData.delete('pictures')
}
</script>

<template>
  <div class="p-4 text-xl font-medium flex justify-between items-center text-white">
    <div class="text-white">{{ name }}, xarajatlar</div>
    <div>
      <AlertDialog>
        <AlertDialogTrigger>
          <Button class="bg-white text-black hover:bg-white/80 cursor-pointer">Qo'shish</Button>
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
              <FormField name="picture">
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
              @click="add"
              >Davom etish</AlertDialogAction
            >
          </AlertDialogFooter>
        </AlertDialogContent>
      </AlertDialog>
    </div>
  </div>
  <ExpensesTable />
</template>

<style></style>
