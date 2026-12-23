<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#08271f">

<title>Dr. Muhammad Baba Nguru | Biography</title>

<style>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    --green: #08271f;
    --green2: #104638;
    --gold: #d8b56d;
    --white: #ffffff;
    --cream: #f6f1e7;
}

body {
    font-family: Georgia, serif;
    background: var(--green);
    color: white;
    overflow: hidden;
}

#app {
    width: 100%;
    height: 100vh;
    height: 100dvh;
    position: relative;
    overflow: hidden;
    background:
    radial-gradient(circle at 80% 10%, #1b5845, transparent 40%),
    linear-gradient(135deg, #061b16, #0b3025);
}

.screen {
    position: absolute;
    inset: 0;
    padding: 90px 7% 85px;
    display: flex;
    align-items: center;
    justify-content: center;
    opacity: 0;
    visibility: hidden;
    transform: translateX(40px);
    transition: .6s ease;
}

.screen.active {
    opacity: 1;
    visibility: visible;
    transform: translateX(0);
}

.inner {
    width: 100%;
    max-width: 1100px;
}

.topbar {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    padding: 22px 5%;
    display: flex;
    justify-content: space-between;
    z-index: 10;
}

.brand {
    color: var(--gold);
    font: 12px Arial;
    letter-spacing: 3px;
}

.counter {
    color: #ccc;
    font: 12px Arial;
}

.progress {
    position: absolute;
    top: 0;
    left: 0;
    height: 3px;
    background: var(--gold);
    z-index: 20;
    transition: .5s;
}

h1 {
    font-size: clamp(40px, 7vw, 85px);
    line-height: 1;
    margin-bottom: 25px;
}

h2 {
    font-size: clamp(35px, 5vw, 60px);
    margin-bottom: 25px;
}

h3 {
    color: var(--gold);
    margin-bottom: 12px;
}

.gold {
    color: var(--gold);
}

.eyebrow {
    color: var(--gold);
    font: 12px Arial;
    letter-spacing: 4px;
    margin-bottom: 20px;
    text-transform: uppercase;
}

.lead {
    font: 16px/1.8 Arial;
    color: #d5e0d9;
    max-width: 650px;
    margin-bottom: 25px;
}

button {
    cursor: pointer;
}

.btn {
    background: var(--gold);
    color: var(--green);
    border: 1px solid var(--gold);
    padding: 15px 25px;
    font: bold 12px Arial;
    letter-spacing: 2px;
    text-transform: uppercase;
    transition: .3s;
}

.btn:hover {
    background: transparent;
    color: var(--gold);
}

.ghost {
    background: transparent;
    color: var(--gold);
}

.welcome {
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center;
    gap: 50px;
}

.portrait-wrap {
    width: 100%;
    max-width: 400px;
    height: 550px;
    justify-self: end;
    position: relative;
}

.portrait-wrap::before {
    content: "";
    position: absolute;
    inset: 15px -15px -15px 15px;
    border: 1px solid var(--gold);
}

.portrait {
    width: 100%;
    height: 100%;
    object-fit: cover;
    position: relative;
}

.grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 15px;
    max-height: 55vh;
    overflow-y: auto;
}

.card {
    padding: 22px;
    background: rgba(255,255,255,.07);
    border: 1px solid rgba(216,181,109,.3);
    backdrop-filter: blur(10px);
}

.card p,
.card li {
    font: 14px/1.8 Arial;
    color: #d5e0d9;
}

.card ul {
    padding-left: 20px;
}

.split {
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center;
    gap: 40px;
}

.side-image {
    width: 100%;
    height: 400px;
    object-fit: cover;
    border: 1px solid var(--gold);
}

.actions {
    position: absolute;
    bottom: 20px;
    left: 0;
    right: 0;
    padding: 0 5%;
    display: flex;
    justify-content: space-between;
    z-index: 15;
}

.gallery {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
}

.gallery img {
    width: 100%;
    height: 350px;
    object-fit: cover;
    border: 1px solid var(--gold);
    cursor: pointer;
    transition: .4s;
}

.gallery img:hover {
    transform: scale(1.02);
}

.final {
    text-align: center;
}

.final .lead {
    margin: auto auto 30px;
}

.loading {
    position: fixed;
    inset: 0;
    background: #061b16;
    display: none;
    align-items: center;
    justify-content: center;
    z-index: 50;
}

.loading.show {
    display: flex;
}

.spinner {
    width: 45px;
    height: 45px;
    border: 3px solid #456;
    border-top-color: var(--gold);
    border-radius: 50%;
    animation: spin .8s linear infinite;
}

@keyframes spin {
    to { transform: rotate(360deg); }
}

.modal {
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,.95);
    display: none;
    justify-content: center;
    align-items: center;
    z-index: 100;
}

.modal.open {
    display: flex;
}

.modal img {
    max-width: 90%;
    max-height: 85%;
}

.modal button {
    position: absolute;
    top: 20px;
    right: 25px;
    background: none;
    color: white;
    border: none;
    font-size: 35px;
}

@media(max-width: 700px) {

    .screen {
        padding: 75px 22px 85px;
    }

    .welcome,
    .split {
        grid-template-columns: 1fr;
        gap: 20px;
    }

    .welcome {
        display: flex;
        flex-direction: column;
        justify-content: center;
        text-align: center;
    }

    .welcome-copy {
        order: 2;
    }

    .portrait-wrap {
        order: 1;
        width: 190px;
        height: 210px;
        justify-self: center;
        margin-bottom: 10px;
    }

    h1 {
        font-size: 40px;
    }

    h2 {
        font-size: 34px;
    }

    .lead {
        font-size: 13px;
    }

    .grid {
        grid-template-columns: 1fr;
        max-height: 55vh;
    }

    .card {
        padding: 15px;
    }

    .side-image {
        height: 200px;
    }

    .gallery img {
        height: 220px;
    }

    .btn {
        padding: 12px 15px;
        font-size: 10px;
    }

}

</style>
</head>

<body>

<div id="app">

<div class="progress" id="progress"></div>

<header class="topbar">
    <div class="brand">DIGITAL BIOGRAPHY</div>
    <div class="counter" id="counter">01 / 11</div>
</header>


<!-- 1. WELCOME SCREEN -->

<section class="screen active">

<div class="inner welcome">

<div class="welcome-copy">

<p class="eyebrow">Knowledge • Education • Service</p>

<h1>
Dr. Muhammad<br>
<span class="gold">Baba Nguru</span>
</h1>

<p class="lead">
A distinguished Arabic scholar, educator and contributor to Islamic learning and community development.
</p>

<button class="btn" onclick="goTo(1)">
EXPLORE BIOGRAPHY →
</button>

</div>

<div class="portrait-wrap">

<!-- MAIN PORTRAIT -->
<img src="dr-muhammad-baba.jpg"
class="portrait"
alt="Dr Muhammad Baba Nguru">

</div>

</div>
</section>


<!-- 2. ABOUT HIM -->

<section class="screen">

<div class="inner split">

<div>

<p class="eyebrow">02 / ABOUT HIM</p>

<h2>
About <span class="gold">Him</span>
</h2>

<p class="lead">

Dr. Muhammad Baba is an academic and educator from Nguru, Yobe State, Nigeria.

He has pursued higher education in Arabic studies, obtaining his Ph.D. and M.Sc. from Bayero University, Kano, and his B.A. from the University of Maiduguri.

His academic journey reflects a commitment to knowledge and education.

</p>

</div>

<img src="dr-muhammad-baba-reading.jpg"
class="side-image"
alt="Dr Muhammad Baba reading">

</div>
</section>


<!-- 3. EARLY LIFE -->

<section class="screen">

<div class="inner">

<p class="eyebrow">03 / EARLY LIFE</p>

<h2>Early Life & <span class="gold">Background</span></h2>

<div class="grid">

<div class="card">
<h3>Birth Information</h3>
<p>
Date of Birth: 11 September 1975<br>
Place of Birth: Nguru<br>
State of Origin: Yobe State<br>
Nationality: Nigerian
</p>
</div>

<div class="card">
<h3>Personal Information</h3>
<p>
Sex: Male<br>
Marital Status: Married
</p>
</div>

<div class="card">
<h3>Childhood</h3>
<p>
Further information about his childhood and upbringing will be added here.
</p>
</div>

<div class="card">
<h3>Family Background</h3>
<p>
Verified information about his family background will be added here.
</p>
</div>

</div>
</div>
</section>


<!-- 4. EDUCATIONAL BACKGROUND -->

<section class="screen">

<div class="inner">

<p class="eyebrow">04 / EDUCATION</p>

<h2>Educational <span class="gold">Journey</span></h2>

<div class="grid">

<div class="card">
<h3>Ph.D. Arabic</h3>
<p>Bayero University, Kano (BUK)</p>
</div>

<div class="card">
<h3>M.Sc. Arabic</h3>
<p>Bayero University, Kano (BUK)</p>
</div>

<div class="card">
<h3>B.A. Arabic</h3>
<p>University of Maiduguri</p>
</div>

<div class="card">
<h3>Senior Islamic Studies Certificate</h3>
<p>
Government Higher Islamic College, Nguru<br>
Grade: Merit
</p>
</div>

<div class="card">
<h3>Primary Education</h3>
<p>
Institute of Anwaril Islam Primary School, Nguru<br>
First School Leaving Certificate
</p>
</div>

</div>
</div>
</section>


<!-- 5. ISLAMIC KNOWLEDGE -->

<section class="screen">

<div class="inner">

<p class="eyebrow">05 / ISLAMIC KNOWLEDGE</p>

<h2>Islamic <span class="gold">Scholarship</span></h2>

<div class="grid">

<div class="card">
<h3>Islamic Studies</h3>
<p>
Information about his Islamic education and studies will be added here.
</p>
</div>

<div class="card">
<h3>Teachers and Scholars</h3>
<p>
Verified names of his teachers and mentors will be added here.
</p>
</div>

<div class="card">
<h3>Areas of Specialisation</h3>
<p>
His areas of Islamic specialisation will be presented here.
</p>
</div>

</div>
</div>
</section>


<!-- 6. PROFESSIONAL CAREER -->

<section class="screen">

<div class="inner">

<p class="eyebrow">06 / PROFESSIONAL CAREER</p>

<h2>Professional <span class="gold">Journey</span></h2>

<div class="grid">

<div class="card">
<h3>Educational Career</h3>
<ul>
<li>Class Teacher</li>
<li>Assistant Headmaster</li>
<li>Headmaster</li>
</ul>
</div>

<div class="card">
<h3>Academic Career</h3>
<ul>
<li>Assistant Lecturer</li>
<li>Lecturer I</li>
<li>Lecturer II</li>
<li>Senior Lecturer</li>
</ul>
</div>

</div>

</div>
</section>


<!-- 7. DA'AWAH ACTIVITIES -->

<section class="screen">

<div class="inner">

<p class="eyebrow">07 / DA'AWAH</p>

<h2>Da'awah & <span class="gold">Community Service</span></h2>

<div class="grid">

<div class="card">
<h3>Islamic Propagation</h3>
<p>
His Islamic propagation activities and contributions will be documented here.
</p>
</div>

<div class="card">
<h3>Community Development</h3>
<p>
His contributions towards community development will be added here.
</p>
</div>

</div>

</div>
</section>


<!-- 8. LEADERSHIP -->

<section class="screen">

<div class="inner">

<p class="eyebrow">08 / LEADERSHIP</p>

<h2>Leadership & <span class="gold">Achievements</span></h2>

<div class="grid">

<div class="card">
<h3>Leadership Positions</h3>
<p>
Verified leadership positions and appointments will be added here.
</p>
</div>

<div class="card">
<h3>Achievements</h3>
<p>
Awards, honours and accomplishments will be documented here.
</p>
</div>

</div>

</div>
</section>


<!-- 9. PUBLICATIONS -->

<section class="screen">

<div class="inner">

<p class="eyebrow">09 / CONTRIBUTIONS</p>

<h2>Research & <span class="gold">Publications</span></h2>

<div class="grid">

<div class="card">
<h3>Project Work</h3>
<p>
Role of Institute of Anwarul Islam in the Development of Arabic Language in Nguru.
</p>
</div>

<div class="card">
<h3>Books and Publications</h3>
<p>
Additional publications will
