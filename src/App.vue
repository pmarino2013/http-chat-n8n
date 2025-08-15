<script setup>
import { n8nFetch } from "./helpers/n8nFetch.js";
import {ref} from "vue";
const prompt=ref('')

const enviarPrompt=async()=>{
  const response=await n8nFetch(prompt.value)
  console.log(response)
}


</script>

<template>
  <section class="container">
    <section class="text-2xl mb-4 font-bold">
      <h1><i class="fa fa-telegram" aria-hidden="true"></i> Mini chat con n8n</h1>

    </section>
    <article class="card">
      <form @submit.prevent="enviarPrompt(prompt)">
        <textarea
          name="prompt"
          id="prompt"
          v-model="prompt"
          placeholder="Escribe tu prompt aquí..."
        ></textarea>
        <div class="flex justify-end mt-2">

          <button><i class="fa fa-telegram fa-2x" aria-hidden="true"></i></button>
        </div>
      </form>
    </article>
  </section>
</template>

<style scoped></style>
