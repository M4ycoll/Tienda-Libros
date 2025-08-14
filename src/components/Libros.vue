<script>
import libros from '../data/libros.js'

export default {
    name: "Libros",
    props: ['agregarAlCarrito'],
    data() {
        return {
        listaLibros: libros
        }
    }
}
</script>

<template>
    <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6 p-6">
        <div 
        v-for="libro in listaLibros" 
        :key="libro.id" 
        class="bg-white rounded-xl shadow-md p-4 flex flex-col items-center"
        >
        <img :src="libro.imagen" alt="" class="w-32 h-48 object-cover rounded-md mb-3">
        <h3 class="text-lg font-semibold text-center">{{ libro.nombre }}</h3>
        <p class="text-sm text-gray-600 text-center">{{ libro.descripcion }}</p>
        <p class="text-sm mt-1 text-center">📖 {{ libro.autor }} - {{ libro.editorial }}</p>
        <p class="text-lg font-bold mt-2">L. {{ libro.precio }}</p>
        <button 
            @click="agregarAlCarrito(libro)" 
            class="mt-3 bg-purple-700 hover:bg-purple-900 text-white px-4 py-2 rounded-lg transition"
        >
            Agregar al carrito
        </button>
        </div>
    </div>
</template>


