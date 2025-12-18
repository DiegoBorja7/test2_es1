<template>
    <div>
        <img :src="src" alt="Imagen">
        <p>{{ texto }}</p>
    </div>
</template>
<script>
export default {
    props: {
        src: {
            type: String,
            required: true
        },
        texto: {
            type: String,
            required: true
        }
    }
}
</script>
<style>
img {
    width: 300px;
    height: 300px;
    object-fit: contain;
}
</style>