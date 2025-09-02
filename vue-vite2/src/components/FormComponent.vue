<template>
  <div class="card p-4 mb-4">
    <h2 class="h4 mb-3">Ingresa tus datos</h2>
    <div class="mb-3">
      <label for="name" class="form-label">Nombre</label>
      <input 
        type="text" 
        class="form-control" 
        id="name" 
        v-model="user.name" 
        placeholder="Tu nombre completo"
        required>
    </div>
    <div class="mb-3">
      <label for="email" class="form-label">Correo electrónico</label>
      <input 
        type="email" 
        class="form-control" 
        id="email" 
        v-model="user.email" 
        @input="validateEmail"
        :class="{ 'is-invalid': emailError }"
        placeholder="tu.email@ejemplo.com"
        required>
      <div v-if="emailError" class="invalid-feedback">
        Por favor ingresa un correo electrónico válido (debe contener @ y .)
      </div>
    </div>
    <div class="mb-4">
      <label for="age" class="form-label">Edad</label>
      <input 
        type="number" 
        class="form-control" 
        id="age" 
        v-model.number="user.age" 
        min="1" 
        placeholder="Tu edad">
    </div>
    <div class="d-flex gap-2">
      <button 
        type="button" 
        class="btn btn-primary flex-grow-1" 
        @click="submitForm">
        Enviar
      </button>
      <button 
        type="button" 
        class="btn btn-outline-secondary" 
        @click="$emit('clearForm')">
        Limpiar
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'FormComponent',
  data() {
    return {
      emailError: false
    }
  },
  props: {
    user: {
      type: Object,
      required: true
    }
  },
  methods: {
    validateEmail() {
      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      this.emailError = !emailRegex.test(this.user.email) && this.user.email !== '';
    },
    submitForm() {
      this.validateEmail();
      if (!this.emailError && this.user.email) {
        this.$emit('updateUser');
      }
    }
  },
  emits: ['updateUser', 'clearForm']
}
</script>
