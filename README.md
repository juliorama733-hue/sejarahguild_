<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Guild Free Fire</title>

<style>
body{
    margin:0;
    font-family:Arial, sans-serif;
    background:linear-gradient(to right,#141e30,#243b55);
    color:white;
}

header{
    background:black;
    text-align:center;
    padding:20px;
}

header h1{
    color:orange;
    margin:0;
}

nav{
    background:#111;
    text-align:center;
    padding:12px;
}

nav a{
    color:white;
    margin:0 15px;
    text-decoration:none;
    font-weight:bold;
}

nav a:hover{
    color:orange;
}

/* SLIDER */
.slider{
    width:90%;
    max-width:800px;
    margin:30px auto;
    position:relative;
    overflow:hidden;
    border-radius:15px;
}

.slides{
    display:flex;
    transition:transform 0.5s ease-in-out;
}

.slides img{
    width:100%;
    flex-shrink:0;
}

.prev, .next{
    position:absolute;
    top:50%;
    transform:translateY(-50%);
    background:rgba(0,0,0,0.6);
    color:white;
    border:none;
    padding:10px;
    cursor:pointer;
}

.prev{ left:10px; }
.next{ right:10px; }

/* SECTION */
section{
    max-width:900px;
    margin:30px auto;
    padding:25px;
    background:rgba(0,0,0,0.6);
    border-radius:15px;
}

h2{
    color:orange;
}

/* PROFIL CARD */
.profile-box{
    display:flex;
    flex-wrap:wrap;
    gap:20px;
}

.card{
    background:#1c1c1c;
    padding:15px;
    border-radius:10px;
    flex:1 1 250px;
    text-align:center;
}

footer{
    background:black;
    text-align:center;
    padding:15px;
    margin-top:20px;
}
</style>
</head>
<body>

<header>
    <h1>Guild 桜HDRP Gankたま</h1>
    <p>Sejarah & Profil Guild</p>
</header>

<nav>
    <a href="#sejarah">Sejarah</a>
    <a href="#profil">Profil Guild</a>
</nav>

<!-- SLIDER GAMBAR -->
<div class="slider">
    <div class="slides" id="slideContainer">
        <img src="guild1.jpg">
        <img src="guild2.jpg">
        <img src="guild3.jpg">
    </div>
    <button class="prev" onclick="prevSlide()">❮</button>
    <button class="next" onclick="nextSlide()">❯</button>
</div>

<section id="sejarah">
    <h2>Sejarah Guild</h2>
    <p>
        Guild di Free Fire menjadi tempat berkumpulnya pemain untuk push rank,
        mengikuti Guild War, dan membangun tim solid.
        Banyak tim besar berawal dari guild kecil yang kompak dan aktif.awalnya saya dengan teman teman hengky,danis,pras,rama membuat tidak ada niatan untuk membuat guild ini,ternya setelah kami publish atau open member banyak yang maauk,terimakasih teman teman yang sudah masuk semoga guild ini bertahan lama,aminnn."HDRP TEAM"
    </p>
</section>

<section id="profil">
    <h2>Profil Guild</h2>

    <div class="profile-box">
        <div class="card">
            <h3>桜HDRP Gankたま</h3>
            <p></p>
        </div>

        <div class="card">
            <h3>Guild ID</h3>
            <p>3089251723</p>
        </div>

        <div class="card">
            <h3>Leader</h3>
            <p>hngzz</p>
            <p>dnx++</p>
            <p>rmzy</p>
            <p>prx_tzy</p>
        </div>

        <div class="card">
            <h3>Total Member</h3>
            <p>11 / 40</p>
        </div>
    </div>
</section>

<footer>
    <p>&copy; 2026 Website Guild FF | Dibuat oleh Rmzy</p>
</footer>

<script>
let currentIndex = 0;
const slides = document.getElementById("slideContainer");
const totalSlides = slides.children.length;

function updateSlide(){
    slides.style.transform = "translateX(" + (-currentIndex * 100) + "%)";
}

function nextSlide(){
    currentIndex = (currentIndex + 1) % totalSlides;
    updateSlide();
}

function prevSlide(){
    currentIndex = (currentIndex - 1 + totalSlides) % totalSlides;
    updateSlide();
}

setInterval(nextSlide, 4000);
</script>

</body>
</html>
