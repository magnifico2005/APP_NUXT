<template>
  <div class="container">
    <h1>APP-CEP</h1>

    <input
      v-model="cep"
      type="text"
      placeholder="Digite o CEP"
      @keyup.enter="buscarCep"
    />

    <button @click="buscarCep">Buscar</button>
    <button @click="limpar">Limpar</button>

    <div v-if="resultado">
      <h2>Resultado</h2>
      <p><b>Logradouro:</b> {{ resultado.logradouro }}</p>
      <p><b>Bairro:</b> {{ resultado.bairro }}</p>
      <p><b>Cidade:</b> {{ resultado.localidade }}</p>
      <p><b>UF:</b> {{ resultado.uf }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useCepService } from '~/services/useCepService'

const cep = ref('')
const resultado = ref(null)

const { buscar } = useCepService()

function buscarCep() {
  buscar(cep.value).then(res => {
    resultado.value = res
  })
}

function limpar() {
  cep.value = ''
  resultado.value = null
}
</script>
