<template>
  <q-page padding>

  <div class="q-pa-md">
  <div class="q-gutter-md" style="max-width: 300px">
    <q-input v-model="ime" label="Unesite ime" />
  </div>
  </div>

  <div class="q-pa-md">
  <div class="q-gutter-md" style="max-width: 300px">
    <q-input v-model="prezime" label="Unesite Prezime" />
  </div>
  </div>

  <div class="q-pa-md q-gutter-sm">
  <q-btn color="white" text-color="black" label="Spremi", @click="spremi()" />
  </div>

  </q-page>
</template>

<script setup>
import { ref } from 'vue'
const ime = ref('')
const prezime = ref('')

function spremi() {
  console.log(ime.value)
  console.log(prezime.value)
}
</script>
