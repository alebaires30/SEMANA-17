<template>
  <div class="app-layout">
    <header class="navbar">
      <div class="logo">Sistema de Inventario - Librería</div>
    </header>

    <div class="main-content">

      <main class="content-cards">
        <h2>Libros en Inventario ({{ listaLibros.length }})</h2>

        <div v-if="listaLibros.length === 0" class="empty-state">
          No hay libros registrados en este momento. ¡Usa el formulario para agregar uno!
        </div>

        <div class="grid-books">
          <div v-for="l in listaLibros" :key="l.id" class="book-card">
            <div class="badge-category" v-if="l.categoria">
              {{ l.categoria.nombre }}
            </div>

            <div class="card-image-wrapper">
              <img
                :src="l.imagen"
                :alt="l.nombre"
                class="book-cover"
                @error="l.imagen = 'https://placehold.co/150x220?text=Sin+Portada'"
              />
            </div>

            <div class="card-body">
              <h4 class="book-title">{{ l.nombre }}</h4>
              <p class="book-info">
                <strong>Autor:</strong> {{ l.autor }}
              </p>
              <p class="book-info">
                <strong>Editorial:</strong> {{ l.editorial }} ({{ l.edicion }})
              </p>
              <p class="book-date">
                {{ l.fecha_lanzamiento }}
              </p>
            </div>
          </div>
        </div>
      </main>

      <aside class="sidebar">

        <div class="form-section">
          <h3>Nueva Categoría</h3>
          <div class="form-group">
            <input
              v-model="formCategoria.nombre"
              placeholder="Nombre de categoría"
            />

            <input
              v-model="formCategoria.descripcion"
              placeholder="Descripción breve"
            />

            <button
              @click="guardarCategoria"
              class="btn btn-secondary"
            >
              Registrar Categoría
            </button>
          </div>
        </div>

        <div class="form-section">
          <h3>Registrar Nuevo Libro</h3>
          <div class="form-group">

            <input
              v-model="formLibro.nombre"
              placeholder="Título del libro"
            />

            <input
              v-model="formLibro.autor"
              placeholder="Autor"
            />

            <input
              v-model="formLibro.editorial"
              placeholder="Editorial"
            />

            <input
              v-model="formLibro.edicion"
              placeholder="Edición (ej: 3ra Ed.)"
            />

            <label class="input-label">
              Fecha de lanzamiento:
            </label>

            <input
              type="date"
              v-model="formLibro.fecha_lanzamiento"
            />

            <input
              v-model="formLibro.imagen"
              placeholder="URL de la imagen de portada"
            />

            <select v-model="formLibro.categoria_id">
              <option disabled value="">
                Seleccione una categoría
              </option>

              <option
                v-for="c in listaCategorias"
                :key="c.id"
                :value="c.id"
              >
                {{ c.nombre }}
              </option>
            </select>

            <button
              @click="guardarLibro"
              class="btn btn-primary"
            >
              Guardar Libro
            </button>

          </div>
        </div>

      </aside>

    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'


const listaCategorias = ref([])
const listaLibros = ref([])

const formCategoria = ref({ nombre: '', descripcion: '' })
const formLibro = ref({
  nombre: '',
  autor: '',
  editorial: '',
  edicion: '',
  fecha_lanzamiento: '',
  imagen: '',
  categoria_id: ''
})


const obtenerCategorias = async () => {
  try {
    const res = await axios.get('/api/categorias')
    listaCategorias.value = res.data
  } catch (error) {
    console.error("Error al obtener categorías", error)
  }
}

const obtenerLibros = async () => {
  try {
    const res = await axios.get('/api/libros')
    listaLibros.value = res.data
  } catch (error) {
    console.error("Error al obtener libros", error)
  }
}

const guardarCategoria = async () => {
  if (!formCategoria.value.nombre || !formCategoria.value.descripcion) {
    alert("Por favor rellene todos los campos de la categoría")
    return
  }
  await axios.post('/api/categorias', formCategoria.value)
  formCategoria.value = { nombre: '', descripcion: '' } // Limpiar formulario
  await obtenerCategorias()
}

const guardarLibro = async () => {
  if (!formLibro.value.categoria_id) {
    alert("Debe seleccionar una categoría obligatoriamente")
    return
  }
  await axios.post('/api/libros', formLibro.value)
  formLibro.value = {
    nombre: '',
    autor: '',
    editorial: '',
    edicion: '',
    fecha_lanzamiento: '',
    imagen: '',
    categoria_id: ''
  } 
  await obtenerLibros()
}


onMounted(() => {
  obtenerCategorias()
  obtenerLibros()
})
</script>

<style scoped>
.app-layout {
  font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
  background-color: #FCEEF5;
  min-height: 100vh;
  color: #4A2C3A;
}

.navbar {
  background-color: #8B3A62;
  color: #ffffff;
  padding: 1rem 2rem;
  box-shadow: 0 4px 6px -1px rgba(139, 58, 98, 0.3);
}

.logo {
  font-size: 1.25rem;
  font-weight: bold;
}

.main-content {
  display: flex;
  flex-direction: column;
  gap: 30px;
  padding: 25px;
}

.sidebar {
  width: 100%;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.form-section {
  background: white;
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 3px 8px rgba(199, 107, 152, 0.15);
  border: 1px solid #F4D4E2;

}

.form-section h3 {
  margin-top: 0;
  margin-bottom: 1rem;
  font-size: 1.1rem;
  color: #8B3A62;
  border-bottom: 2px solid #F4D4E2;
  padding-bottom: 0.5rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

input,
select {
  padding: 0.7rem;
  border: 1px solid #E8BFD0;
  border-radius: 8px;
  font-size: 0.9rem;
  width: 100%;
  box-sizing: border-box;
  transition: all 0.3s ease;
}

input:focus,
select:focus {
  outline: none;
  border-color: #C76B98;
  box-shadow: 0 0 6px rgba(199, 107, 152, 0.4);
}

.input-label {
  font-size: 0.8rem;
  font-weight: bold;
  color: #8B3A62;
  margin-bottom: -0.4rem;
}

.btn {
  padding: 0.75rem;
  border: none;
  border-radius: 8px;
  font-weight: bold;
  cursor: pointer;
  transition: 0.3s;
}

.btn-primary {
  background-color: #C76B98;
  color: white;
}

.btn-primary:hover {
  background-color: #A64D79;
}

.btn-secondary {
  background-color: #8B3A62;
  color: white;
}

.btn-secondary:hover {
  background-color: #6F294D;
}

.content-cards {
 width: 100%;
}

.content-cards h2 {
  margin-top: 0;
  font-size: 1.6rem;
  color: #8B3A62;
}

.empty-state {
  background: #F8DDE9;
  padding: 2rem;
  text-align: center;
  border-radius: 10px;
  color: #8B3A62;
  font-style: italic;
}

.grid-books {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 25px;
}

.book-card {
  background: white;
  border-radius: 15px;
  overflow: hidden;
  border: 1px solid #F4D4E2;
  box-shadow: 0 4px 10px rgba(199, 107, 152, 0.15);
  position: relative;
  display: flex;
  flex-direction: column;
  transition: all 0.3s ease;
}

.book-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 18px rgba(139, 58, 98, 0.25);
}

.badge-category {
  position: absolute;
  top: 10px;
  right: 10px;
  background-color: rgba(139, 58, 98, 0.9);
  color: white;
  padding: 0.3rem 0.7rem;
  border-radius: 20px;
  font-size: 0.75rem;
  font-weight: bold;
  z-index: 10;
}

.card-image-wrapper {
  background-color: #FCEEF5;
  height: 260px;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
}

.book-cover {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.card-body {
  padding: 1rem;
  display: flex;
  flex-direction: column;
  flex-grow: 1;
}

.book-title {
  margin: 0 0 0.5rem 0;
  font-size: 1.05rem;
  color: #8B3A62;
  font-weight: 700;
}

.book-info {
  margin: 0;
  font-size: 0.85rem;
  color: #5B4350;
}

.book-date {
  margin-top: auto;
  padding-top: 0.6rem;
  font-size: 0.8rem;
  color: #A64D79;
  font-weight: 500;
}

@media (max-width: 768px) {
  .main-content {
    flex-direction: column;
  }

  .sidebar {
    width: 100%;
  }
}
</style>