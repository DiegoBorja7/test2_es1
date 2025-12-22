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
<style scoped>
div {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 12px;
}

img {
    width: 120px;
    height: 120px;
    object-fit: contain;
    transition: transform 0.3s ease;
    filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.1));
}

img:hover {
    transform: scale(1.05);
}

p {
    font-size: 13px;
    font-weight: 600;
    color: #4a5568;
    margin: 0;
    padding: 8px 12px;
    background: white;
    border-radius: 6px;
    box-shadow: 0 2px 6px rgba(0, 0, 0, 0.08);
    letter-spacing: 0.3px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    max-width: 140px;
}
</style>