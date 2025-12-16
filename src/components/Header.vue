<template>
    <div class="header">
        <a href="#hero" class="logo">
            <img src="@/assets/image2.jpg" alt="pfp" />
            <p>Sor Sonit</p>
        </a>
        <div class="header-btn-group">
            <router-link to="/">Home</router-link>
            <router-link to="/about">About</router-link>
            <router-link to="/projects">Projects</router-link>
            <router-link to="/experience">Experience</router-link>
            <router-link to="/contact">Contact</router-link>
        </div>
    </div>
</template>

<script setup>
</script>

<style scoped>
.header {
    position: sticky;
    top: 0;
    padding-inline: 30px;
    height: 70px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background-color: #fff;
    border-bottom: 1px solid #eee;
    z-index: 1000;
    box-shadow: 0 2px 6px rgba(0, 0, 0, 0.05);
}

.logo {
    display: flex;
    align-items: center;
    gap: 10px;
    font-weight: bold;
    color: #222;
    text-decoration: none;
}

.logo img {
    width: 45px;
    border-radius: 50%;
}

.header-btn-group {
    display: flex;
    gap: 15px;
}

.header-btn-group a {
    padding: 10px 15px;
    border-radius: 50px;
    transition: 0.3s;
    color: #222;
    text-decoration: none;
    font-weight: 500;
}

.header-btn-group a:hover {
    background-color: #222;
    color: #fff;
}

/* Responsive */
@media (max-width: 768px) {
    .header {
        flex-direction: column;
        height: auto;
        padding: 15px 20px;
    }

    .header-btn-group {
        flex-wrap: wrap;
        justify-content: center;
        gap: 10px;
        margin-top: 10px;
    }
}
</style>
