<script setup>
import { ref, computed } from 'vue'

const numero1 = ref(0)
const numero2 = ref(0)
const operacao = ref('+')

const resultado = computed(() => {
  switch (operacao.value) {
    case '+':
      return numero1.value + numero2.value

    case '-':
      return numero1.value - numero2.value

    case '*':
      return numero1.value * numero2.value

    case '/':
      return numero2.value !== 0
        ? numero1.value / numero2.value
        : 'Não é possível dividir por zero'

    default:
      return 0
  }
})
</script>

<template>
  <div class="fundo-calculadora">
  <div class="container mt-5">
    <div class="col-lg-8 mx-auto">
      <div class="card shadow p-4"> 
    <h1>Calculadora Aritmética</h1>

    <div class="mb-3">
  <label>Primeiro número</label>
  <input
    type="number"
    class="form-control"
    v-model="numero1"
    placeholder="Digite o primeiro número"
  >
  </div>

    <div class="mb-3">
  <label>Segundo número</label>
  <input
    type="number"
    class="form-control"
    v-model="numero2"
    placeholder="Digite o segundo número"
  >
  </div>

    <div class="mb-3">
  <label>Operação</label>
  <select v-model="operacao" class="form-select">
    <option value="+">Somar (+)</option>
    <option value="-">Subtrair (-)</option>
    <option value="*">Multiplicar (×)</option>
    <option value="/">Dividir (÷)</option>
  </select>
  </div>

    <div class="alert alert-primary mt-4">
  <h2 class="mb-0">Resultado: {{ resultado }}</h2>
      </div>
     </div>
    </div>
   </div>
  </div>
</template>

<style scoped>
.fundo-calculadora {
  min-height: 100vh;
  background-color: #f3e8ff;
  padding-top: 1px;
}
</style>