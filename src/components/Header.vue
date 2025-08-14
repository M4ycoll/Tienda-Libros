<script>
export default {
    name: "Header"
}
</script>

<template>
    <header class="bg-purple-800 text-white py-4 shadow-md">
        <div class="container mx-auto flex justify-between items-center px-4">
        <h1 class="text-2xl font-bold">📚 Tienda de Libros</h1>
        <nav>
            <ul class="flex space-x-4">
            <li><a href="#" class="hover:underline">Inicio</a></li>
            <li><a href="#carrito" class="hover:underline">Carrito</a></li>
            </ul>
        </nav>
        </div>
    </header>
</template>


