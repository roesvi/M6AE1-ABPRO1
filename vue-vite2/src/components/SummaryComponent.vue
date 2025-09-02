<template>
  <div v-if="showSummary" class="card p-4 summary-card">
    <h2 class="h4 mb-3">Resumen de tu información</h2>
    <div class="mb-2"><strong>Nombre:</strong> {{ user.name }}</div>
    <div class="mb-2"><strong>Correo electrónico:</strong> {{ user.email }}</div>
    <div class="mb-2"><strong>Edad:</strong> {{ user.age }} años</div>
  </div>
</template>

<script>
export default {
  name: 'SummaryComponent',
  props: {
    user: {
      type: Object,
      required: true
    },
    showSummary: {
      type: Boolean,
      required: true
    }
  }
}
</script>

<style scoped>
.summary-card {
  background-color: #f8f9fa;
}
</style>
