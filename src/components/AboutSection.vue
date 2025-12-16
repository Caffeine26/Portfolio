<template>
    <div id="about" class="about-section">
        <div data-aos="fade-up" data-aos-duration="1000" class="edu-about">
            <div class="about">
                <h2>About Me</h2>
                <p>
                    Hi! I'm Sor Sonit, a 21-year-old Information and Communication Engineering student
                    at the Institute of Technology of Cambodia. I'm currently in my 4th year, passionate
                    about web development, especially front-end work. People often describe me as friendly,
                    hard-working, and flexible. My goal is to become a creative front-end developer who
                    builds user-friendly and meaningful digital experiences.
                </p>
            </div>

            <div class="edu">
                <h2>Educational Background</h2>
                <div class="edu-detail">
                    <div class="vl"></div>
                    <div class="school">
                        <p><b>2021-Present:</b> Institute of Technology of Cambodia</p>
                    </div>
                </div>
                <h2>Soft Skills</h2>
                <ul>
                    <li>Strong Communicator</li>
                    <li>Problem Solver</li>
                    <li>Adaptable</li>
                    <li>Team Player</li>
                </ul>
            </div>
        </div>

        <div data-aos="fade-up" data-aos-duration="1000" class="tech-head">
            <div class="hl"></div>
            <h2>Technical Skills and Hobbies</h2>
            <div class="hl"></div>
        </div>

        <div data-aos="fade-up" data-aos-duration="1000" class="technical">
            <div class="card">
                <b>Programming Languages</b>
                <h4>Intermediate</h4>
                <p>HTML/CSS</p>
                <p>JavaScript</p>
                <h4>Beginner-Intermediate</h4>
                <p>C/C++</p>
                <p>Java</p>
                <p>Python</p>
                <h4>Beginner</h4>
                <p>TypeScript</p>
                <p>Dart</p>
            </div>

            <div class="card">
                <b>Frameworks</b>
                <p>Vue.js</p>
                <p>Pinia</p>
                <p>NestJS</p>
                <p>Flutter</p>
            </div>

            <div class="card">
                <b>Tools</b>
                <p>Git</p>
                <p>Docker</p>
                <p>Postman</p>
                <p>Bruno</p>
                <p>MySQL</p>
                <p>Figma</p>
            </div>

            <div class="card">
                <b>Languages</b>
                <p><b>Khmer:</b> Native</p>
                <p><b>English:</b> Intermediate</p>
                <p><b>French:</b> B1</p>
            </div>

            <div class="card">
                <b>Hobbies</b>
                <h4>Entertainment</h4>
                <p>Dance and listen to K-Pop</p>
                <h4>Sport</h4>
                <p>Badminton</p>
                <h4>Movie</h4>
                <p>Rom-com, Animated, Horror, Sci-fi</p>
            </div>
        </div>
    </div>
</template>

<script setup>
</script>

<style scoped>
.about-section {
    padding: 80px 60px;
    display: flex;
    flex-direction: column;
    gap: 50px;
}

.edu-about {
    display: flex;
    gap: 50px;
    flex-wrap: wrap;
}

.about,
.edu {
    flex: 1;
    min-width: 280px;
}

.about h2,
.edu h2 {
    font-size: 28px;
    margin-bottom: 20px;
    color: #222;
}

.about p,
.edu p,
.edu li {
    font-size: 16px;
    line-height: 1.6;
    color: #555;
}

.edu-detail {
    display: flex;
    align-items: flex-start;
    gap: 15px;
    margin-bottom: 20px;
}

.vl {
    width: 5px;
    background-color: #000;
    border-radius: 5px;
}

.school p {
    margin: 5px 0;
}

.tech-head {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 15px;
}

.hl {
    flex: 1;
    height: 3px;
    background-color: #000;
    border-radius: 3px;
}

.technical {
    display: flex;
    gap: 20px;
    overflow-x: auto;
    padding: 20px 0;
}

.card {
    flex: 0 0 220px;
    background-color: #DFEDFF;
    border-radius: 20px;
    padding: 25px;
    display: flex;
    flex-direction: column;
    gap: 5px;
}

.card b {
    font-size: 16px;
    margin-bottom: 8px;
}

.card h4 {
    font-size: 14px;
    margin: 8px 0 4px 0;
    color: #333;
}

.card p {
    font-size: 14px;
    color: #444;
    margin: 2px 0;
}

/* Scrollbar for technical cards */
.technical::-webkit-scrollbar {
    height: 6px;
}

.technical::-webkit-scrollbar-thumb {
    background: #aaa;
    border-radius: 3px;
}

.technical::-webkit-scrollbar-track {
    background: #eee;
}

/* Responsive */
@media (max-width: 768px) {
    .edu-about {
        flex-direction: column;
    }

    .technical {
        flex-wrap: nowrap;
    }
}
</style>
