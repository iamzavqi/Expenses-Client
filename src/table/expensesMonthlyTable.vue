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
import { Popover, PopoverContent, PopoverTrigger } from '@/components/ui/popover'
const date = [
  'Yanvar',
  'Fevral',
  'Mart',
  'Aprel',
  'May',
  'Iyun',
  'Iyul',
  'Avgust',
  'Sentyabr',
  'Oktyabr',
  'Noyabr',
  'Dekabr',
]

import { storeToRefs } from 'pinia'
import { useStateStore } from '@/stores/state'
const { expensesMonthly } = storeToRefs(useStateStore())
</script>

<template>
  <Table>
    <TableCaption class="text-white/70">Shu oyda bo'lgan xarajatlar</TableCaption>
    <TableHeader>
      <TableRow class="hover:bg-white/0">
        <TableHead class="text-white"> Necha pul </TableHead>
        <TableHead class="text-white">Bo'lim</TableHead>
        <TableHead class="text-white"> Sana </TableHead>
      </TableRow>
    </TableHeader>
    <TableBody v-if="Array.isArray(expensesMonthly.result) && expensesMonthly.result.length > 0">
      <TableRow v-for="item in expensesMonthly.result" class="hover:bg-white/10 border-b-white/40">
        <TableCell>
          <span
            class="my-2 inline-flex items-center rounded-md bg-yellow-400/10 px-2 py-1 text-lg font-medium text-yellow-400 inset-ring inset-ring-yellow-500/20"
            >{{ item.total.toLocaleString() }}
            <span class="text-xs text-white pl-2">so'm</span></span
          >
        </TableCell>
        <TableCell>
          <Popover>
            <PopoverTrigger>
              <span
                class="inline-flex items-center rounded-md bg-green-400/10 px-2 py-1 text-lg font-medium text-green-400 inset-ring inset-ring-green-300/20 capitalize"
                >{{ item.department }}</span
              >
            </PopoverTrigger>
            <PopoverContent class="w-90 bg-black/40 text-white backdrop-blur border-0">
              <div v-if="Array.isArray(item.categories) && item.categories.length > 0">
                <div v-for="elem in item.categories" class="py-2">
                  <Popover>
                    <PopoverTrigger>
                      <span class="pr-3 capitalize">{{ elem.category }}:</span>
                      <span>{{ elem.total.toLocaleString() }} so'm</span>
                    </PopoverTrigger>
                    <PopoverContent class="w-90 h-100 overflow-y-scroll bg-black/50 text-white backdrop-blur border-0">
                      <div class="pb-5 text-center uppercase">{{ elem.category }}</div>
                      <Table>
                        <TableCaption class="text-white/70"
                          >Shu kategoriyada bo'lgan xarajatlar</TableCaption
                        >
                        <TableHeader>
                          <TableRow class="hover:bg-white/0">
                            <TableHead class="text-white">Nomi</TableHead>
                            <TableHead class="text-white text-right">Necha pul</TableHead>
                          </TableRow>
                        </TableHeader>
                        <TableBody v-if="Array.isArray(elem.history) && elem.history.length > 0">
                          <TableRow v-for="el in elem.history" class="hover:bg-white/10 border-b-white/40">
                            <TableCell>
                              <span>{{ el.title }}</span>
                            </TableCell>
                            <TableCell class="text-right">
                              <span>{{ el.pay.amount.toLocaleString() }}</span>
                            </TableCell>
                          </TableRow>
                        </TableBody>
                      </Table>
                    </PopoverContent>
                  </Popover>
                </div>
              </div>
            </PopoverContent>
          </Popover>
        </TableCell>
        <TableCell>
          <span
            class="inline-flex items-center rounded-md bg-blue-400/10 px-2 py-1 font-medium inset-ring inset-ring-blue-400/30"
            >{{ date[expensesMonthly.month] }}, {{ expensesMonthly.year }}</span
          >
        </TableCell>
      </TableRow>
    </TableBody>
  </Table>
</template>
