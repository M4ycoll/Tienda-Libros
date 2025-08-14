<script>
export default {
    name: "Carrito",
    props: ['items', 'aumentarCantidad', 'disminuirCantidad'],
    computed: {
        total() {
        return this.items.reduce(
            (sum, item) => sum + item.precio * item.cantidad,
            0
        )
        }
    }
}
</script>

<template>
    <div id="carrito" class="p-6 bg-gray-50 border-t border-gray-200">
        <h2 class="text-2xl font-bold mb-4">🛒 Carrito de compras</h2>

        <!-- Mensaje si el carrito está vacío -->
        <div v-if="items.length === 0" class="text-gray-500">El carrito está vacío</div>

        <!-- Lista de libros en el carrito -->
        <div 
        v-for="item in items" 
        :key="item.id" 
        class="flex items-center justify-between bg-white p-4 rounded-lg shadow mb-3"
        >
        <!-- Imagen y detalles del libro -->
        <div class="flex items-center space-x-4">
            <img :src="item.imagen" alt="" class="w-20 h-28 object-cover rounded">
            <div>
            <h4 class="font-semibold">{{ item.nombre }}</h4>
            <p class="text-sm">Precio: L. {{ item.precio }}</p>
            </div>
        </div>

        <!-- Control de cantidad -->
        <div class="flex items-center space-x-2">
            <button 
            @click="disminuirCantidad(item)" 
            class="bg-gray-200 px-3 py-1 rounded hover:bg-gray-300"
            >-</button>
            <span class="px-2 font-semibold">{{ item.cantidad }}</span>
            <button 
            @click="aumentarCantidad(item)" 
            class="bg-gray-200 px-3 py-1 rounded hover:bg-gray-300"
            >+</button>
        </div>
        </div>

        <!-- Total a pagar -->
        <h3 class="text-xl font-bold mt-4">Total a pagar: L. {{ total }}</h3>
    </div>
</template>


