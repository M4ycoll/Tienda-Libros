<script>
import Header from './components/Header.vue'
import Footer from './components/Footer.vue'
import Libros from './components/Libros.vue'
import Carrito from './components/Carrito.vue'

export default {
  name: "App",
  components: {
    Header,
    Footer,
    Libros,
    Carrito
  },
  data() {
    return {
      carrito: []
    }
  },
  methods: {
    agregarAlCarrito(libro) {
      // Si ya está en el carrito, aumenta la cantidad
      const item = this.carrito.find(i => i.id === libro.id)
      if (item) {
        item.cantidad++
      } else {
        // Sino lo agrega con cantidad 1
        this.carrito.push({ ...libro, cantidad: 1 })
      }
    },
    aumentarCantidad(item) {
      item.cantidad++
    },
    disminuirCantidad(item) {
      if (item.cantidad > 1) {
        item.cantidad--
      } else {
        // eliminar del carrito si cantidad llega a 0
        this.carrito = this.carrito.filter(i => i.id !== item.id)
      }
    }
  }
}
</script>

<template>
  <div class="min-h-screen flex flex-col bg-gray-100 text-gray-800">
    <!-- Header -->
    <Header />

    <!-- Contenido principal -->
    <main class="flex-1">
      <!-- Listado de libros -->
      <Libros :agregarAlCarrito="agregarAlCarrito" />

      <!-- Carrito de compras -->
      <Carrito 
        :items="carrito" 
        :aumentarCantidad="aumentarCantidad" 
        :disminuirCantidad="disminuirCantidad" 
      />
    </main>

    <!-- Footer -->
    <Footer />
  </div>
</template>

<style>

</style>