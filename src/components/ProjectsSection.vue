<template>
    <div id="projects" class="project-section">
        <h2 data-aos="fade-right" data-aos-duration="1000">School Projects</h2>

        <div class="pro-card" data-aos="fade-right" data-aos-duration="1000">
            <h3><b>Green Bites</b></h3>
            <div class="pro-card-section">
                <div class="description">
                    <p>
                        Promote sustainability habits by repurposing leftover food. Users can input ingredients, and the
                        app filters recipes.
                    </p>
                    <a href="https://github.com/Caffeine26/GreenBite.git" target="_blank">
                        <button class="btn btn-primary">View GitHub Repository</button>
                    </a>
                </div>
                <div class="video-wrapper">
                    <iframe src="https://www.youtube.com/embed/fYZVqavtRkk" allowfullscreen></iframe>
                </div>
            </div>
        </div>

        <!-- Add other project cards here in the same style -->
    </div>
</template>

<script setup>
</script>

<style scoped>
.project-section {
    padding: 80px 20px;
    max-width: 1100px;
    margin: 0 auto;
    text-align: center;
}

.project-section h2 {
    font-size: 36px;
    margin-bottom: 50px;
    color: #222;
}

.pro-card {
    margin-bottom: 50px;
    padding: 25px;
    border-radius: 12px;
    background-color: #f9f9f9;
    box-shadow: 0px 5px 15px rgba(0, 0, 0, 0.05);
    transition: transform 0.3s, box-shadow 0.3s;
}

.pro-card:hover {
    transform: translateY(-5px);
    box-shadow: 0px 10px 20px rgba(0, 0, 0, 0.1);
}

.pro-card h3 {
    font-size: 28px;
    margin-bottom: 20px;
    color: #222;
}

.pro-card-section {
    display: flex;
    gap: 30px;
    flex-wrap: wrap;
    justify-content: center;
    align-items: flex-start;
}

.description {
    flex: 1 1 300px;
    text-align: left;
}

.description p {
    font-size: 16px;
    line-height: 1.6;
    color: #555;
    margin-bottom: 15px;
}

.description button {
    padding: 10px 20px;
    border-radius: 50px;
    border: none;
    cursor: pointer;
    transition: 0.3s;
    background-color: #222;
    color: white;
}

.description button:hover {
    background-color: #555;
}

.video-wrapper {
    flex: 1 1 400px;
}

.video-wrapper iframe {
    width: 100%;
    height: 250px;
    border-radius: 12px;
    border: none;
}

/* Responsive */
@media (max-width: 768px) {
    .pro-card-section {
        flex-direction: column;
    }

    .video-wrapper iframe {
        height: 200px;
    }

    .description p {
        font-size: 15px;
    }
}
</style>
