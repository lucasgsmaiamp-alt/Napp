<template>
    <div>
         <header>
            <nav>
                <nuxt-link to="/">Napp</nuxt-link>
                <ul>
                    <li><nuxt-link to="/">Home</nuxt-link></li>
                    <li><nuxt-link to="/about">About</nuxt-link></li>
                    <li><nuxt-link to="/products/">Products</nuxt-link>(<nuxt-link to="/products/tecnologics">tecnologics</nuxt-link>)</li>
                </ul>
            </nav>
        </header>

        <div>
            <slot />
        </div>
    </div>
</template>

<script setup>

</script>

<style scoped>
.router-link-exact-active {
    color: green;
}
</style>