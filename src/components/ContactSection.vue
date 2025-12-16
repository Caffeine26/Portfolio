<template>
    <div id="contact" class="contact-section" data-aos="fade-up" data-aos-duration="1000">
        <h2>Get in touch</h2>
        <div class="split-contact">
            <img src="@/assets/image1.png" alt="celebrate">
            <div class="contact-info">
                <h2>Contact Information</h2>
                <div class="icon-text">
                    <a href="tel:+855977429389">
                        <iconify-icon icon="mdi:phone" width="32" height="32"></iconify-icon>
                        (+855) 97 742 938 9
                    </a>
                </div>
                <div class="icon-text">
                    <a href="mailto:sorsonit06@gmail.com">
                        <iconify-icon icon="mdi:email" width="32" height="32"></iconify-icon>
                        sorsonit06@gmail.com
                    </a>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup>
</script>

<style scoped>
.contact-section {
    padding: 80px 60px;
    display: flex;
    flex-direction: column;
    gap: 40px;
}

.split-contact {
    display: flex;
    align-items: center;
    gap: 40px;
    flex-wrap: wrap;
}

.split-contact img {
    width: 300px;
    border-radius: 20px;
    object-fit: cover;
}

.contact-info h2 {
    font-size: 24px;
    margin-bottom: 20px;
    color: #222;
}

.icon-text {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 10px;
    font-size: 16px;
    color: #555;
}

.icon-text a {
    text-decoration: none;
    color: #555;
    display: flex;
    align-items: center;
    gap: 10px;
}

.icon-text a:hover {
    color: #000;
}

/* Responsive */
@media (max-width: 768px) {
    .split-contact {
        flex-direction: column;
        align-items: center;
    }

    .split-contact img {
        width: 250px;
    }
}
</style>
