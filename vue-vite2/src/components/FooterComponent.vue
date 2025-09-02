<template>
  <footer class="footer mt-5 py-3 bg-light">
    <div class="container">
      <div class="row">
        <div class="col-12 text-center">
          <span class="text-muted">
            © {{ currentYear }} Formulario de Registro - Todos los derechos reservados
          </span>
        </div>
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'FooterComponent',
  data() {
    return {
      currentYear: new Date().getFullYear()
    }
  }
}
</script>

<style scoped>
.footer {
  box-shadow: 0 -2px 4px rgba(0,0,0,0.1);
  margin-top: auto;
}
</style>
