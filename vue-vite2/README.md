# Formulario de Registro con Vue.js

Este es un formulario de registro simple construido con Vue.js que permite a los usuarios ingresar su información personal y ver un resumen de los datos ingresados.

## Características

- Campos para nombre, correo electrónico y edad
- Validación de campos completos
- Resumen de información ingresada
- Botón para limpiar el formulario
- Diseño responsive con Bootstrap

## Tecnologías utilizadas

- Vue.js (CDN)
- Bootstrap 5 (CDN)

## Estructura del proyecto

El proyecto consta de un único archivo HTML que contiene:

1. **Componente de formulario**: Maneja la entrada de datos del usuario
2. **Componente de resumen**: Muestra la información ingresada
3. **Instancia de Vue**: Gestiona el estado de la aplicación y los métodos

## Instalación y uso

1. Clona o descarga este proyecto
2. Abre el archivo `index.html` en tu navegador
3. Completa el formulario con tus datos
4. Haz clic en "Enviar" para ver el resumen
5. Usa "Limpiar" para resetear el formulario

## Requisitos cumplidos

- [x] Vue.js instalado via CDN
- [x] Bootstrap para estilos
- [x] v-model para enlazar campos del formulario
- [x] v-if para mostrar el resumen solo cuando todos los campos estén completos
- [x] Botón para limpiar el formulario

## Personalización

Puedes personalizar los estilos modificando las clases de Bootstrap o añadiendo reglas CSS personalizadas en la sección `<style>` del documento.