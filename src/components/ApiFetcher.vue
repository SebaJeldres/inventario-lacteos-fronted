<script setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';

// La URL de tu endpoint de Laravel API (ajusta la ruta según tu API)
const API_URL = 'http://127.0.0.1:8000/api/productos'; 

const data = ref([]);
const loading = ref(true);
const error = ref(null);

onMounted(async () => {
  try {
    // Realiza la petición GET a la API de Laravel
    const response = await axios.get(API_URL);
    
    // Almacena los datos en la variable reactiva
    data.value = response.data;

  } catch (err) {
    // Si hay un error (ej. CORS, servidor caído, 404, etc.)
    console.error('Error al obtener datos de la API:', err);
    error.value = 'No se pudo conectar con la API o hubo un error al obtener datos.';

  } finally {
    // Siempre termina el estado de carga
    loading.value = false;
  }
});
</script>

<template>
  <div class="api-status">
    <h3>Estado de la Conexión API (Laravel)</h3>

    <p v-if="loading">Cargando...</p>
    
    <div v-else-if="error">
      <p style="color: red;">❌ **Error de Conexión:** {{ error }}</p>
      <p>Asegúrate de que la URL `{{ API_URL }}` está correcta y que CORS está habilitado en Laravel.</p>
    </div>

    <div v-else>
      <p style="color: green;">✅ **Conexión Exitosa.** Datos recibidos:</p>
      <pre>{{ data }}</pre>
      
      <p v-if="Array.isArray(data) && data.length > 0">Recibidos **{{ data.length }}** registros.</p>
    </div>
  </div>
</template>

<style scoped>
.api-status {
  padding: 20px;
  border: 1px solid #ccc;
  margin-top: 20px;
  border-radius: 8px;
  background-color: #f9f9f9;
}
pre {
  background-color: #eee;
  padding: 10px;
  border-radius: 4px;
  overflow-x: auto;
}
</style>