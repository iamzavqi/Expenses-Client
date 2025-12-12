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
const date = new Date()
const year = date.getFullYear()
const month = date.getMonth()



import { reactive, onMounted } from 'vue'
import router from '@/router'
import { useRoute } from 'vue-router'
import { storeToRefs } from 'pinia'
import { useApiStore } from '@/stores/api/api'
import { useStateStore } from '@/stores/state'
const api = useApiStore()
const { user, categoryExpenses } = storeToRefs(useStateStore())

const { departmentId } = useRoute().params

const state = reactive({
  name: '',
})
const parse = (name) => {
  state.name = name
}

const update = (id) => {
  api
    .patchAxios({
      url: `categoryExpenses/${id}`,
      data: state,
    })
    .then((res) => {
      categoryExpenses.value = categoryExpenses.value.map((e) => {
        if (e._id == res.data._id) {
          return res.data
        } else {
          return e
        }
      })
    })
}

onMounted(() => {
  api
    .getAxios({
      url: `categoryExpenses/getAll/${departmentId}?year=${year}&month=${month}`,
    })
    .then((res) => {
      categoryExpenses.value = [...res.data]
    })
})
</script>

<template>
  <div v-if="Array.isArray(categoryExpenses) && categoryExpenses.length > 0" class="pt-5 xl:flex xl:flex-wrap">
    <div
      v-for="item in categoryExpenses"
      class="p-5 w-full xl:w-4/12"
    >
     <div class="p-4 bg-slate-600/70 rounded-xl">
        <div class="font-extralight capitalize">{{ item.name }}</div>
        <div class="pt-3 pb-2">
          <span
            class="inline-flex items-center rounded-md bg-yellow-400/10 px-2 py-1 text-xs font-medium text-yellow-400 inset-ring inset-ring-yellow-500/20"
            >shu oyda</span
          >
        </div>
        <div class="text-xl">
          {{ item.monthAmount.toLocaleString() }} <span class="text-sm">sum</span>
        </div>
        <div class="pt-5 text-right">
          <Button @click="router.push(`/expenses/category/${item._id}/${item.name}`)" class="w-30 xl:w-50 bg-yellow-500 hover:bg-yellow-400"
            >Kirish <i class="fa-solid fa-arrow-right-long"></i
          ></Button>
        </div>
      </div> 
      <!-- <div v-if="user.role === 'admin'">
        <AlertDialog>
          <AlertDialogTrigger>
            <i
              @click="parse(item.name)"
              class="fa-solid fa-pen-to-square text-xl text-white cursor-pointer"
            ></i>
          </AlertDialogTrigger>
          <AlertDialogContent>
            <AlertDialogHeader>
              <AlertDialogTitle>Xarajat bo'lim nomi, yangilash</AlertDialogTitle>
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
      </div> -->
    </div>
  </div>
</template>
