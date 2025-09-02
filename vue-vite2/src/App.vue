<script>
import FormComponent from './components/FormComponent.vue'
import SummaryComponent from './components/SummaryComponent.vue'
import FooterComponent from './components/FooterComponent.vue'

export default {
  components: {
    FormComponent,
    SummaryComponent,
    FooterComponent
  },
  data() {
    return {
      user: {
        name: '',
        email: '',
        age: ''
      },
      showSummary: false
    }
  },
  methods: {
    updateUser() {
      if (this.user.name && this.user.email && this.user.age) {
        this.showSummary = true;
      } else {
        alert('Por favor completa todos los campos');
      }
    },
    clearForm() {
      this.user.name = '';
      this.user.email = '';
      this.user.age = '';
      this.showSummary = false;
    }
  }
}
</script>

<style>
#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.container {
  flex: 1;
}
</style>

<template>
  <div class="container py-5">
    <h1 class="text-center mb-4">Formulario de Registro</h1>
    
    <form-component 
      :user="user" 
      @updateUser="updateUser"
      @clearForm="clearForm">
    </form-component>
    
    <summary-component 
      :user="user" 
      :show-summary="showSummary">
    </summary-component>
    
    <footer-component></footer-component>
  </div>
</template>
