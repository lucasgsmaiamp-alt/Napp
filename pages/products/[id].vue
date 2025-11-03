<template>
    <div>
        <p>the especifications for {{ id }} is:</p>
        <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Provident voluptates et, deleniti doloremque ipsa magnam sed facere quia. Blanditiis totam odit vitae eum? Ut delectus commodi ad earum eveniet similique!</p>
    </div>
</template>

<script setup>
definePageMeta({
    layout: "loducts"
})
const { id } = useRoute().params
</script>

<style scoped>

</style>