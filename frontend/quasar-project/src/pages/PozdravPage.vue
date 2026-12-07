<template>
  <div class="q-pa-md" style="max-width: 300px">
    <form
      @submit.prevent.stop="onSubmit"
      @reset.prevent.stop="onReset"
      class="q-gutter-md"
    >
      <q-input
        ref="imeRef"
        filled
        v-model="ime"
        label="Your name *"
        hint="Name and surname"
        lazy-rules
        :rules="imeRules"
      />
    </form>
    <q-btn color="orange" text-color="black" label="Pozdrav" @onclick="onSubmit()" />
  </div>
</template>

<script setup>
import { ref, useTemplateRef } from 'vue'

const ime = ref(null)
const imeRef = useTemplateRef('imeRef')
const imeRules = [val => (val && val.length !== 0) || 'Please type something']

function onSubmit() {
  imeRef.value.validate()

  if (imeRef.value.hasError) {
    // form has error
  } else {
    $q.notify({
      icon: 'done',
      color: 'positive',
      message: 'Submitted'
    })
  }
}

function onReset() {
  ime.value = null

  imeRef.value.resetValidation()
}
</script>
