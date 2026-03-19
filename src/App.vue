<template>
  <div class="contenedor">
    <h1>Lista de Usuarios desde una API REST 🚀</h1>

    <!-- Mostrar texto de "Cargando..." mientras esperamos los datos -->
    <p v-if="cargando" class="cargando">Cargando usuarios, por favor espera...</p>

    <!-- Mostrar la lista si ya llegaron los datos -->
    <ul v-else-if="usuarios.length > 0">
      <!-- Iteramos la lista de usuarios con v-for -->
      <li v-for="usuario in usuarios" :key="usuario.id">
        <strong>{{ usuario.name }}</strong> 
        <br> 
        📧 {{ usuario.email }}
      </li>
    </ul>

    <!-- Mensaje de error si algo sale mal -->
    <p v-if="error" class="error">{{ error }}</p>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';

// VARIABLES REACTIVAS
const usuarios = ref([]); 
const cargando = ref(true); 
const error = ref(null); 

// FUNCIÓN PARA LLAMAR A LA API REST
const obtenerUsuarios = async () => {
  try {
    const respuesta = await fetch('https://jsonplaceholder.typicode.com/users');
    
    if (!respuesta.ok) {
      throw new Error('Error al conectar con la API');
    }
    
    const datos = await respuesta.json();
    usuarios.value = datos;
    
  } catch (err) {
    error.value = 'Lo sentimos, hubo un problema: ' + err.message;
  } finally {
    cargando.value = false;
  }
};

onMounted(() => {
  obtenerUsuarios(); 
});
</script>

<style scoped>
.contenedor {
  font-family: Arial, sans-serif;
  max-width: 600px;
  margin: 0 auto;
  text-align: center;
}
ul {
  list-style: none;
  padding: 0;
}
li {
  margin-bottom: 15px;
  background-color: #f4f4f4;
  padding: 15px;
  border-radius: 8px;
  text-align: left;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  color: #333;
}
.cargando {
  font-size: 1.2rem;
  color: #555;
}
.error {
  color: red;
  font-weight: bold;
}
h1 {
  color: #42b883;
}
</style>
