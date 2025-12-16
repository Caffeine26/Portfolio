<template>
    <div id="experiences" class="experience-section">
        <h2 data-aos="fade-up" data-aos-duration="1000">Volunteer Experiences</h2>
        <div class="ex-card-list">
            <div class="ex-card" data-aos="fade-right" data-aos-duration="1000">
                <img src="@/assets/image1.png" alt="">
                <!-- Add optional text under image if needed -->
                <!-- <h3>Cambodia 2023</h3>
        <ul>
          <li>32th SEAGAME: Team leader of Food and Accommodation at Hotel Cambodiana</li>
          <li>12th PARAGAME: Transportation Officer at Phnom Penh Airport</li>
        </ul> -->
            </div>
            <!-- Add more experience cards as needed -->
        </div>
    </div>
</template>

<script setup>
</script>

<style scoped>
.experience-section {
    padding: 80px 60px;
    display: flex;
    flex-direction: column;
    gap: 40px;
}

.experience-section h2 {
    font-size: 28px;
    text-align: center;
    color: #222;
    margin-bottom: 30px;
}

.ex-card-list {
    display: flex;
    gap: 20px;
    flex-wrap: wrap;
    justify-content: center;
}

.ex-card {
    background-color: #f5f5f5;
    border-radius: 20px;
    padding: 15px;
    width: 250px;
    display: flex;
    flex-direction: column;
    align-items: center;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.ex-card img {
    width: 100%;
    border-radius: 15px;
    object-fit: cover;
    margin-bottom: 10px;
}

.ex-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
}

.ex-card h3 {
    font-size: 18px;
    margin-bottom: 10px;
    text-align: center;
}

.ex-card ul {
    list-style: disc;
    padding-left: 20px;
    font-size: 14px;
}

/* Responsive */
@media (max-width: 768px) {
    .ex-card-list {
        flex-direction: column;
        align-items: center;
    }

    .ex-card {
        width: 90%;
    }
}
</style>
