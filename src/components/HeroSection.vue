<template>
    <section id="intro" class="intro-section" data-aos="fade-right" data-aos-duration="1000">
        <img class="intro-bg-img" src="@/assets/image1.png" alt="formal picture">
        <div class="information">
            <div class="info-detail">
                <h3>Welcome,</h3>
                <h1>My name is <b>Sor Sonit</b></h1>
                <h3>Web Developer</h3>
                <p class="intro-text">
                    A curious mind driven to solve problems and support communities through creativity and action.
                </p>
                <div class="info-btn-group">
                    <a href="#about"><button class="btn btn-primary">Explore more</button></a>
                    <button class="btn btn-secondary" @click="downloadCV">Download CV</button>
                    <a href="#contact"><button class="btn btn-primary">Contact Me</button></a>
                </div>
            </div>
        </div>
    </section>
</template>

<script setup>
function downloadCV() {
    window.open('@/assets/Sor_Sonit_CV.pdf');
}
</script>

<style scoped>
.intro-section {
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 100px 20px;
    position: relative;
    text-align: center;
    background-color: #fdfdfd;
}

.intro-bg-img {
    position: absolute;
    top: 0;
    right: 0;
    width: 250px;
    opacity: 0.05;
    pointer-events: none;
}

.information {
    max-width: 800px;
    z-index: 2;
}

.info-detail h1 {
    font-size: 42px;
    margin: 10px 0;
    color: #222;
}

.info-detail h3 {
    font-size: 22px;
    color: #555;
    margin-bottom: 15px;
}

.intro-text {
    font-size: 16px;
    color: #666;
    margin-bottom: 25px;
    line-height: 1.6;
}

.info-btn-group {
    display: flex;
    flex-wrap: wrap;
    gap: 15px;
    justify-content: center;
}

.btn {
    padding: 10px 25px;
    font-size: 15px;
    border-radius: 50px;
    border: none;
    cursor: pointer;
    transition: 0.3s;
}

.btn-primary {
    background-color: #222;
    color: white;
}

.btn-primary:hover {
    background-color: #555;
}

.btn-secondary {
    background-color: #fff;
    border: 2px solid #222;
    color: #222;
}

.btn-secondary:hover {
    background-color: #222;
    color: white;
}

/* Responsive */
@media (max-width: 768px) {
    .intro-section {
        padding: 60px 15px;
    }

    .info-detail h1 {
        font-size: 32px;
    }

    .info-detail h3 {
        font-size: 18px;
    }

    .intro-bg-img {
        width: 150px;
    }
}
</style>
