<template>
    <div>
         <header>
            <nav>
                <nuxt-link to="/products">Napp Merch</nuxt-link>
            </nav>
        </header>

        <div>
            <slot />
        </div>

        <footer>
            <nav>
                <ul>
                    <li><nuxt-link to="/">Home</nuxt-link></li>
                    <li><nuxt-link to="/about">About</nuxt-link></li>
                    <li><nuxt-link to="/products/">Products</nuxt-link>(<nuxt-link to="/products/tecnologics">tecnologics</nuxt-link>)</li>
                </ul>
            </nav>
        </footer>
    </div>
</template>

<script setup>

</script>

<style scoped>
.router-link-exact-active {
    color: rgb(170, 21, 170);
}
</style>