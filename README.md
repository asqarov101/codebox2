<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8">
    <title>CodeBox - Full Page</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.1/font/bootstrap-icons.css">
    <link rel="stylesheet" href="../static/style.css">
</head>
<body>

<nav class="navbar navbar-expand-lg sticky-top">
    <div class="container">
        <a class="navbar-brand" href="#">CodeBox</a>
        <div class="collapse navbar-collapse">
            <ul class="navbar-nav ms-auto align-items-center">
                <li class="nav-item"><a class="nav-link" href="#">Kurslar</a></li>
                <li class="nav-item"><a class="nav-link" href="#">Biz haqimizda</a></li>
                <li class="nav-item"><a class="nav-link" href="#"><i class="bi bi-telephone"></i> 90 123 45 67</a></li>
                <li class="nav-item"><a class="nav-link text-lowercase" href="#">Sign in</a></li>
                <li class="nav-item"><button class="btn-signup">Sign up</button></li>
            </ul>
        </div>
    </div>
</nav>

<section class="hero-section">
    <div class="container">
        <div class="row align-items-center">
            <div class="col-lg-6">
                <h1 class="hero-title">Lorem ipsum dolor sit <br> amet, consectetur <span>adipiscing</span> elit.</h1>
                <p class="hero-text">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Eu convallis pellentesque non.</p>
                <div class="input-group search-box">
                    <input type="text" class="form-control" placeholder="Kurslarni izlash...">
                    <button class="btn">Izlash</button>
                </div>
            </div>
            <div class="col-lg-6 text-end">
                <img src="2c22a3b2e1e0a9943cbab6687dd12e0947e6774b%20(1).jpg" class="img-fluid" alt="Hero Image">
            </div>
        </div>
    </div>
</section>

<section class="directions-section">
    <h1 class="dir-title">O'zingizga mos <br> IT yo'nalishini tanlang</h1>

    <div class="krujochki-wrapper">
        <div class="krug k1"></div>
        <div class="krug k2"></div>
        <div class="krug k3"></div>
    </div>

    <div class="python-card">
        <h4 style="color: var(--main-green)">Python</h4>
<!--        <div class="progress-dots">-->
<!--            <div class="dot" style="width: 80%; background: #ccc;"></div>-->
<!--        </div>-->
<!--        <div class="progress-dots">-->
<!--            <div class="dot" style="width: 40%; background: #ccc;"></div>-->
<!--        </div>-->
        <div class="d-flex gap-2 mt-3">
            <div style="width: 40px; height: 8px; background: var(--main-green); border-radius: 5px;"></div>
            <div style="width: 40px; height: 8px; background: var(--yellow); border-radius: 5px;"></div>
            <div style="width: 40px; height: 8px; background: var(--orange); border-radius: 5px;"></div>
        </div>
    </div>

    <div class="lang-node java"><div class="lang-inner">Java</div></div>
    <div class="lang-node sql"><div class="lang-inner">SQL</div></div>
    <div class="lang-node go"><div class="lang-inner">Go</div></div>
    <div class="lang-node ruby"><div class="lang-inner">Ruby</div></div>
    <div class="lang-node cpp"><div class="lang-inner">C++</div></div>
    <div class="lang-node php"><div class="lang-inner">PHP</div></div>
</section>

<section class="selection-page">
    <div class="dark-green-bg"></div>

    <div class="selection-container">

        <div class="text-content">
            <h1>Dasturlash<br>tillarini tanlang</h1>
            <p>
                Lorem ipsum dolor sit amet, consectetur adipiscing elit. A, quis lectus sit urna augue egestas condimentum. Maecenas tincidunt eget facilisis a porttitor vivamus in enim nibh ornare.
            </p>
        </div>

        <div class="arc-system">
            <div class="dashed-circle">
                <div class="node-sub" style="left: -50px; top: 300px;">
                    <div class="node-badge badge-warn">!</div>
                    Array
                </div>

                <div class="node-sub" style="left: 53px; top: 53px;">
                    <div class="node-badge badge-success">✓</div>
                    Logic
                </div>

                <div class="node-sub" style="left: 300px; top: -50px;">
                    <div class="node-badge badge-success">✓</div>
                    Array
                </div>

                <div class="node-sub" style="left: 547px; top: 53px;">
                    <div class="node-badge badge-warn">!</div>
                    Logic
                </div>

                <div class="node-sub" style="left: 650px; top: 300px;">
                    <div class="node-badge badge-success">✓</div>
                    Array
                </div>
            </div>

            <div class="node-main">
                String
                <div class="dots-icon">&#8942;</div>
            </div>

            <div class="nav-arrows">
                <button class="arrow-btn"><i class="bi bi-chevron-up"></i></button>
                <button class="arrow-btn"><i class="bi bi-chevron-up"></i></button>
            </div>
        </div>

    </div>
</section>

<section class="learning-section">
    <div class="container">
        <h2 class="learning-title">O’rganishda nimalarga e’tibor berish kerak?</h2>

        <div class="row">
            <div class="col-md-6 timeline-col">
                <div class="timeline-item">
                    <div class="dot dot-green"></div>
                    <h4 class="item-title">Lorem ipsum</h4>
                    <p class="item-desc">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sagittis in volutpat sed sit neque eu. Scelerisque bibendum tempor, scelerisque et feugiat viverra lacus ullamcorper. Volutpat nisi, bibendum nisi varius lectus pulvinar laoreet</p>
                </div>

                <div class="timeline-item">
                    <div class="dot dot-yellow"></div>
                    <h4 class="item-title">Lorem ipsum</h4>
                    <p class="item-desc">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sagittis in volutpat sed sit neque eu. Scelerisque bibendum tempor, scelerisque et feugiat viverra lacus ullamcorper. Volutpat nisi, bibendum nisi varius lectus pulvinar laoreet</p>
                </div>

                <div class="timeline-item">
                    <div class="dot dot-orange"></div>
                    <h4 class="item-title">Lorem ipsum</h4>
                    <p class="item-desc">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sagittis in volutpat sed sit neque eu. Scelerisque bibendum tempor, scelerisque et feugiat viverra lacus ullamcorper. Volutpat nisi, bibendum nisi varius lectus pulvinar laoreet</p>
                </div>
            </div>

            <div class="col-md-6 timeline-col">
                <div class="timeline-item">
                    <div class="dot dot-green"></div>
                    <h4 class="item-title">Lorem ipsum</h4>
                    <p class="item-desc">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sagittis in volutpat sed sit neque eu. Scelerisque bibendum tempor, scelerisque et feugiat viverra lacus ullamcorper. Volutpat nisi, bibendum nisi varius lectus pulvinar laoreet</p>
                </div>

                <div class="timeline-item">
                    <div class="dot dot-yellow"></div>
                    <h4 class="item-title">Lorem ipsum</h4>
                    <p class="item-desc">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sagittis in volutpat sed sit neque eu. Scelerisque bibendum tempor, scelerisque et feugiat viverra lacus ullamcorper. Volutpat nisi, bibendum nisi varius lectus pulvinar laoreet</p>
                </div>

                <div class="timeline-item">
                    <div class="dot dot-orange"></div>
                    <h4 class="item-title">Lorem ipsum</h4>
                    <p class="item-desc">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sagittis in volutpat sed sit neque eu. Scelerisque bibendum tempor, scelerisque et feugiat viverra lacus ullamcorper. Volutpat nisi, bibendum nisi varius lectus pulvinar laoreet</p>
                </div>
            </div>
        </div>
    </div>
</section>


<section class="courses-section">
    <div class="container">
        <div class="courses-header">
            <h2 class="courses-title">Bizda mavjud kurslar</h2>
            <a href="#" class="btn-all">Barchasi</a>
        </div>

        <div class="row g-4">
            <div class="col col-staggered">
                <div class="course-card">
                    <div class="card-dots"><i class="bi bi-three-dots-vertical"></i></div>
                    <img src="87dac7c3d5b8948c433b6b96476c2f1956f692e0.jpg" class="course-avatar" alt="Teacher">
                    <h4 class="course-category">Beck-END<br>Developer</h4>
                    <div class="mt-auto">
                        <p class="course-teacher">Ashraf Hakimi</p>
                        <p class="course-subtitle">O'qituvchi</p>
                    </div>
                </div>
            </div>

            <div class="col col-staggered">
                <div class="course-card">
                    <div class="card-dots"><i class="bi bi-three-dots-vertical"></i></div>
                    <img src="d5d221055e56aacf6d93af2704260a5fd96c0658.jpg" class="course-avatar" alt="Teacher">
                    <h4 class="course-category">UI & UX<br>Designer</h4>
                    <div class="mt-auto">
                        <p class="course-teacher">Lalita Ergasheva Salima</p>
                        <p class="course-subtitle">O'qituvchi</p>
                    </div>
                </div>
            </div>

            <div class="col col-staggered">
                <div class="course-card">
                    <div class="card-dots"><i class="bi bi-three-dots-vertical"></i></div>
                    <img src="726d2ed65c93fe240d944ede014c4c85d9c4955f.jpg" class="course-avatar" alt="Teacher">
                    <h4 class="course-category">Front-END<br>Developer</h4>
                    <div class="mt-auto">
                        <p class="course-teacher">Smit Row</p>
                        <p class="course-subtitle">O'qituvchi</p>
                    </div>
                </div>
            </div>

            <div class="col col-staggered">
                <div class="course-card">
                    <div class="card-dots"><i class="bi bi-three-dots-vertical"></i></div>
                    <img src="fe411bac0455bf91a5621e1c63a76db48ef7f55a.jpg" class="course-avatar" alt="Teacher">
                    <h4 class="course-category">UI & UX<br>Designer</h4>
                    <div class="mt-auto">
                        <p class="course-teacher">Katrina</p>
                        <p class="course-subtitle">O'qituvchi</p>
                    </div>
                </div>
            </div>

            <div class="col col-staggered">
                <div class="course-card">
                    <div class="card-dots"><i class="bi bi-three-dots-vertical"></i></div>
                    <img src="2b100ed1370a59db7326919ad9a478cab6e0ea1e.jpg" class="course-avatar" alt="Teacher">
                    <h4 class="course-category">Graphic<br>Designer</h4>
                    <div class="mt-auto">
                        <p class="course-teacher">Jung Li</p>
                        <p class="course-subtitle">O'qituvchi</p>
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>
<section class="why-us-section">
    <div class="container">
        <h2 class="why-us-title">Nega aynan BIZ?</h2>

        <div class="benefits-row">
            <div class="benefit-card bg-green text-top">
                <div class="card-text">
                    <h4>Kurslar haqida</h4>
                    <p>Bizning kurslarimiz Yuqori tajribaga ega bo'lgan dasturchilar tomonidan tayyorlangan.</p>
                </div>
                <div class="benefit-img-circle">
                    <img src="https://cdn-icons-png.flaticon.com/512/1063/1063376.png" alt="icon">
                </div>
            </div>

            <div class="benefit-card bg-yellow image-top">
                <div class="card-text">
                    <h4>Amaliy ko'mak</h4>
                    <p>Bizning kurslarimizda siz tajribali dasturchilardan yordam olishingiz mumkin. Bu mutloqa tekin.</p>
                </div>
                <div class="benefit-img-circle">
                    <img src="https://cdn-icons-png.flaticon.com/512/3062/3062634.png" alt="icon">
                </div>
            </div>

            <div class="benefit-card bg-orange text-top">
                <div class="card-text">
                    <h4>Bandlikka yordam</h4>
                    <p>Eng yaxshi tugatgan va testlardan yuqori natijaga erishgan talabalarga ish topishda yordamlashiladi.</p>
                </div>
                <div class="benefit-img-circle">
                    <img src="https://cdn-icons-png.flaticon.com/512/3850/3850285.png" alt="icon">
                </div>
            </div>

            <div class="benefit-card bg-green image-top">
                <div class="card-text">
                    <h4>Interview savollar</h4>
                    <p>Kurslarni tugatganingizdan so'ng sizga tekin interview savollari va maslahatlar beriladi.</p>
                </div>
                <div class="benefit-img-circle">
                    <img src="https://cdn-icons-png.flaticon.com/512/942/942748.png" alt="icon">
                </div>
            </div>

            <div class="benefit-card bg-yellow text-top">
                <div class="card-text">
                    <h4>Testlar</h4>
                    <p>Bizning tizim mutloqa tekin testlarni taqdim etadi, bu bilimingizni oshirishga xizmat qiladi.</p>
                </div>
                <div class="benefit-img-circle">
                    <img src="https://cdn-icons-png.flaticon.com/512/2641/2641457.png" alt="icon">
                </div>
            </div>


        </div>
    </div>
</section>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>





:root {
    --main-green: #0b6e68;
    --dark-green: #065048;
    --yellow: #f9a825;
    --orange: #f26644;
    --bg-light: #F8F7F1;
}

body { font-family: 'Montserrat', sans-serif; overflow-x: hidden; }

/* 1. NAVBAR */
.navbar { padding: 1rem 2rem; background: white; }
.navbar-brand { font-weight: 800; color: var(--main-green); font-size: 1.5rem; }
.nav-link { color: #333; font-weight: 600; margin-right: 20px; text-transform: uppercase; font-size: 0.9rem; }
.btn-signup { background-color: var(--main-green); color: white; border-radius: 8px; padding: 8px 25px; border: none; }

/* 2. HERO SECTION */
.hero-section { padding: 100px 0; background: white; min-height: 80vh; }
.hero-title { font-size: 3.5rem; font-weight: 800; line-height: 1.2; }
.hero-title span { color: var(--yellow); }
.hero-text { font-size: 1.2rem; color: #666; margin: 25px 0; max-width: 500px; }
.search-box { max-width: 500px; box-shadow: 0 10px 30px rgba(0,0,0,0.05); }
.search-box input { border-radius: 12px 0 0 12px; border: 1px solid #eee; padding: 15px; }
.search-box button { border-radius: 0 12px 12px 0; background: var(--main-green); color: white; width: 100px; border: none; }

/* 3. YO'NALISHLAR SECTION (Pufakchalar) */
.directions-section { background-color: var(--bg-light); padding: 100px 0; position: relative; min-height: 900px; }
.dir-title { font-size: 3rem; font-weight: 800; margin-left: 5%; }

/* Markaziy chiziqlar */
.krujochki-wrapper { position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%); width: 500px; height: 500px; }
.krug { border: 2px dashed #ccc; border-radius: 50%; position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%); }
.k1 { width: 500px; height: 500px; }
.k2 { width: 350px; height: 350px; }
.k3 { width: 200px; height: 200px; }

/* Til pufakchalari (Java, SQL...) */
.lang-node {
    position: absolute;
    width: 100px;
    height: 100px;
    background: white;
    border: 3px solid var(--main-green);
    border-radius: 50%;
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 5;
}
.lang-inner {
    width: 85px;
    height: 85px;
    background: var(--yellow);
    border-radius: 50%;
    display: flex;
    justify-content: center;
    align-items: center;
    color: var(--main-green);
    font-weight: 700;
}

/* Har bir tilning joylashuvi va shakli (Border-radius bilan) */
.java { top: 400px; left: 35%; border-radius: 50% 50% 0 50%; }
.sql { top: 320px; left: 45%; border-radius: 50% 50% 0 50%; }
.go { top: 250px; left: 55%; border-radius: 50% 50% 50% 0; }
.ruby { top: 380px; left: 65%; border-radius: 50% 50% 50% 0; }
.cpp { top: 480px; left: 52%; border-radius: 50% 50% 50% 0; }
.php { top: 520px; left: 62%; border-radius: 0 50% 50% 50%; }

/* Python Kartochkasi */
.python-card {
    position: absolute;
    right: 10%;
    top: 200px;
    width: 320px;
    background: white;
    border: 3px solid var(--main-green);
    border-radius: 30px 30px 30px 0;
    padding: 20px;
    box-shadow: 10px 10px 0px rgba(11, 110, 104, 0.1);
}
.progress-dots { display: flex; gap: 5px; margin-top: 10px; }
.dot { height: 8px; border-radius: 10px; background: #ddd; }

/* 4. SELECTION SECTION (Siz xohlagan yashil yoyli qism) */
.selection-page { background: white; padding: 100px 0; height: 100vh; position: relative; overflow: hidden; }
.dark-green-bg {
    position: absolute; width: 1400px; height: 1400px;
    background-color: var(--main-green); border-radius: 50%;
    right: -300px; top: 50%; transform: translateY(-50%); z-index: 1;
}
.node-main {
    position: absolute; bottom: 50px; left: 50%; transform: translateX(-50%);
    width: 200px; height: 200px; background: var(--yellow); border-radius: 50%;
    z-index: 10; display: flex; justify-content: center; align-items: center; color: white;
}
.node-sub {
    position: absolute; width: 100px; height: 100px; background: var(--orange);
    border-radius: 50%; z-index: 5; display: flex; justify-content: center; align-items: center; color: white;
}

:root {
    --bg-color: #0d6e64;      /* Rasm foni */
    --btn-orange: #f26644;    /* Kichik tugmalar */
    --btn-yellow: #ffb11a;    /* Markaziy sariq tugma */
    --nav-btn-dark: #005a4e;  /* Strelka tugmalari */
}

.selection-page {
    background-color: #ffffff;
    height: 100vh;
    overflow: hidden;
    position: relative;
}

/* O'ng tarafdagi ulkan yashil fon */
.dark-green-bg {
    position: absolute;
    width: 1400px;
    height: 1400px;
    background-color: var(--bg-color);
    border-radius: 50%;
    right: -300px;
    top: 50%;
    transform: translateY(-50%);
    z-index: 1;
}


/* Markaziy sariq tugma (String) */
.node-main {
    position: absolute;
    bottom: 50px;
    left: 50%;
    transform: translateX(-50%);
    width: 200px;
    height: 200px;
    background-color: var(--btn-yellow);
    border-radius: 50%;
    z-index: 10;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    color: white;
    box-shadow: 0 10px 25px rgba(0,0,0,0.2);
}

/* Kichik qizil tugmalar */
.node-sub {
    position: absolute;
    width: 100px;
    height: 100px;
    background-color: var(--btn-orange);
    border-radius: 50%;
    z-index: 5;
    display: flex;
    justify-content: center;
    align-items: center;
    color: white;
    font-weight: 600;
    text-align: center;
}


.badge-warn { background-color: var(--btn-yellow); color: white; }
.badge-success { background-color: white; color: var(--bg-color); }



/* 4. SELECTION SECTION (To'g'rilangan variant) */
.selection-page {
    position: relative;
    background: white;
    height: 100vh;
    min-height: 800px;
    overflow: hidden;
    display: flex;
    align-items: center;
}

/* O'ng tarafdagi ulkan yashil aylana fon */
.dark-green-bg {
    position: absolute;
    width: 1500px;
    height: 1500px;
    background-color: var(--main-green);
    border-radius: 50%;
    right: -300px;
    top: 50%;
    transform: translateY(-50%);
    z-index: 1;
}

.selection-container {
    position: relative;
    z-index: 2;
    width: 100%;
    max-width: 1300px;
    margin: 0 auto;
    padding: 0 15px;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

/* Chap tarafdagi matn bloki */
.text-content {
    width: 35%;
    padding-right: 40px;
}

.text-content h1 {
    font-size: 3.5rem;
    font-weight: 800;
    color: #111;
    line-height: 1.2;
    margin-bottom: 25px;
}

.text-content p {
    color: #444;
    font-size: 1.1rem;
    line-height: 1.6;
}

/* O'ng tarafdagi interaktiv aylanma menyu */
.arc-system {
    width: 65%;
    height: 700px;
    position: relative;
    display: flex;
    justify-content: center;
}

.dashed-circle {
    position: absolute;
    width: 700px;
    height: 700px;
    border: 4px dashed rgba(255, 255, 255, 0.9);
    border-radius: 50%;
    top: 80px;
}

/* Kichik qizil tugmalar */
.node-sub {
    position: absolute;
    width: 100px;
    height: 100px;
    background-color: var(--orange);
    border-radius: 50%;
    display: flex;
    justify-content: center;
    align-items: center;
    color: white;
    font-weight: 600;
    font-size: 1.1rem;
    box-shadow: 0 5px 15px rgba(0,0,0,0.1);
}

/* Tugma ustidagi holat belgilari (! va ✓) */
.node-badge {
    position: absolute;
    top: -2px;
    right: -2px;
    width: 26px;
    height: 26px;
    border-radius: 50%;
    border: 2px solid white;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 14px;
    font-weight: bold;
}

.badge-warn {
    background-color: var(--yellow);
    color: white;
}

.badge-success {
    background-color: var(--main-green);
    color: white;
}

/* Markaziy sariq tugma (String) */
.node-main {
    position: absolute;
    width: 180px;
    height: 180px;
    background-color: var(--yellow);
    border-radius: 50%;
    display: flex;
    justify-content: center;
    align-items: center;
    color: white;
    font-size: 2.2rem;
    font-weight: bold;
    bottom: 20px;
    box-shadow: 0 10px 25px rgba(249, 168, 37, 0.4);
}

.dots-icon {
    position: absolute;
    top: 30px;
    right: 45px;
    font-size: 1.5rem;
    line-height: 1;
    color: white;
}

/* Strelka tugmalari guruhi */
.nav-arrows {
    position: absolute;
    bottom: 80px;
    width: 550px;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    justify-content: space-between;
}

.arrow-btn {
    width: 55px;
    height: 55px;
    border-radius: 50%;
    background-color: var(--dark-green);
    color: white;
    border: none;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 1.5rem;
    cursor: pointer;
    transition: background-color 0.3s ease;
}

.arrow-btn:hover {
    background-color: #043d37;
}

.comemment-text{
    width: 1440px;
    height: 859px;
    top: 2238px;
    angle: 0 deg;
    opacity: 1;
    border-width: 1px;
}

.a-text{
    font-family: 'Montserrat', sans-serif;
    font-weight: 600;       /* SemiBold */
    font-size: 48px;        /* 48px */
    line-height: 100%;      /* Yoki 1 deb yozish ham mumkin */
    letter-spacing: normal; /* 0% */

    /* Avvalgi kodda bor bo'lgan qo'shimcha parametrlar */
    color: #000;            /* R2asmga ko'ra qora/to'q rang */
    margin-bottom: 25px;
}
/* Asosiy bo'lim foni */
.learning-section {
    background-color: #F9F8F3; /* Rasm fonidagi och rang */
    padding: 100px 0;
    font-family: 'Montserrat', sans-serif;
}

.learning-title {
    font-weight: 700;
    font-size: 42px;
    color: #000;
    margin-bottom: 70px;
    text-align: center; /* Sarlavha markazda */
}

/* Timeline ustuni */
.timeline-col {
    position: relative;
    padding-left: 60px; /* Chiziq va matn orasidagi masofa */
}

/* Vertikal nuqtali chiziq */
.timeline-col::before {
    content: '';
    position: absolute;
    left: 30px; /* Doira markaziga moslash */
    top: 10px;
    bottom: 10px;
    width: 1px;
    border-left: 1.5px dashed #999;
    z-index: 1;
}

/* Har bir element bloki */
.timeline-item {
    position: relative;
    margin-bottom: 60px; /* Elementlar orasidagi masofa */
    z-index: 2;
}

/* Rangli doiralar */
.dot {
    position: absolute;
    left: -41px; /* Chiziq ustiga qo'yish */
    top: 5px;
    width: 22px;
    height: 22px;
    border-radius: 50%;
    border: 3px solid #F9F8F3; /* Fon bilan bir xil chegara (ustma-ust tushmasligi uchun) */
}

.dot-green { background-color: #0b6e68; }
.dot-yellow { background-color: #f9a825; }
.dot-orange { background-color: #f26644; }

/* Matn stillari */
.item-title {
    font-weight: 700;
    font-size: 24px;
    color: #000;
    margin-bottom: 15px;
}

.item-desc {
    font-weight: 400;
    font-size: 16px;
    line-height: 1.6;
    color: #333;
    max-width: 450px; /* Rasmda matn eni cheklangan */
}

/* Kurslar bo'limi */
.courses-section {
    height: 100vh;
    padding: 100px 0;
    background-color: #fff;
}

.courses-header {
    display: flex;
    justify-content: center;
    align-items: center;
    position: relative;
    margin-bottom: 120px; /* Kartochkalar tepaga chiqishi uchun joy */
}

.courses-title {
    font-size: 48px;
    font-weight: 800;
    color: #000;
}

.btn-all {
    position: absolute;
    right: 0;
    border: 1px solid var(--main-green);
    color: var(--main-green);
    padding: 8px 30px;
    border-radius: 8px;
    text-decoration: none;
    font-weight: 600;
    transition: 0.3s;
}

.btn-all:hover {
    background: var(--main-green);
    color: #fff;
}

/* Kurs kartochkalari dizayni */
.course-card {
    background-color: #F9F8F3;
    border-radius: 20px;
    padding: 40px 20px 30px;
    text-align: center;
    position: relative;
    box-shadow: 0 10px 30px rgba(0,0,0,0.03);
    margin-top: 50px; /* Avatar uchun joy */
    transition: transform 0.3s ease;
    min-height: 320px;
    display: flex;
    flex-direction: column;
    justify-content: center;
}

.course-card:hover {
    transform: translateY(-10px);
}

.course-avatar {
    width: 90px;
    height: 90px;
    border-radius: 50%;
    object-fit: cover;
    position: absolute;
    top: -45px;
    left: 50%;
    transform: translateX(-50%);
    border: 5px solid #fff;
}

.course-category {
    color: var(--main-green);
    font-weight: 700;
    font-size: 20px;
    margin-bottom: 25px;
    line-height: 1.2;
}

.course-teacher {
    font-weight: 700;
    font-size: 18px;
    color: #000;
    margin-bottom: 5px;
}

.course-subtitle {
    font-size: 14px;
    color: #888;
}

.card-dots {
    position: absolute;
    top: 20px;
    right: 20px;
    color: #ccc;
    font-size: 20px;
}

/* Kartochkalarning pog'onali joylashishi (Staggered effect) */
.col-staggered:nth-child(1) { margin-top: 100px; }
.col-staggered:nth-child(2) { margin-top: 50px; }
.col-staggered:nth-child(3) { margin-top: 0px; }
.col-staggered:nth-child(4) { margin-top: 50px; }
.col-staggered:nth-child(5) { margin-top: 100px; }
/* Kurs kartochkalari dizayni */
.course-card {
    background-color: #F9F8F3;
    border-radius: 20px;
    padding: 40px 20px 30px;
    text-align: center;
    position: relative;

    /* 1. Yumshoq soya (Shadow) qo'shildi */
    box-shadow: 0 10px 40px rgba(0, 0, 0, 0.05),
    0 4px 10px rgba(0, 0, 0, 0.02);

    margin-top: 50px;
    transition: all 0.4s cubic-bezier(0.165, 0.84, 0.44, 1);
    min-height: 320px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    border: 1px solid rgba(0,0,0,0.01); /* Juda nafis chegara */
}

/* Sichqoncha ustiga kelganda soya kuchayishi */
.course-card:hover {
    transform: translateY(-12px);
    box-shadow: 0 20px 50px rgba(0, 0, 0, 0.1);
}

.course-avatar {
    width: 90px;
    height: 90px;
    border-radius: 50%;
    object-fit: cover;
    position: absolute;
    top: -45px;
    left: 50%;
    transform: translateX(-50%);
    border: 5px solid #fff;

    /* 2. Rasm uchun alohida soya */
    box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
}

.card-dots {
    position: absolute;
    top: 25px;
    right: 20px;
    color: #d1d1d1;
    font-size: 20px;
    cursor: pointer;
}
/* "Nega aynan BIZ?" bo'limi */
.why-us-section {
    padding: 100px 0;
    background-color: #fff;
    text-align: center;
}

.why-us-title {
    font-size: 48px;
    font-weight: 800;
    margin-bottom: 80px;
    color: #000;
}

.benefits-row {
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
}

/* Kapsula shaklidagi kartochkalar */
.benefit-card {
    width: 200px;
    height: 500px;
    border-radius: 100px;
    padding: 30px 20px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    align-items: center;
    color: white;
    text-align: center;
    position: relative;
}

.benefit-card h4 {
    font-size: 18px;
    font-weight: 700;
    margin-bottom: 10px;
}

.benefit-card p {
    font-size: 13px;
    line-height: 1.4;
    font-weight: 500;
}

/* Rasmlar uchun doira */
.benefit-img-circle {
    width: 140px;
    height: 140px;
    background: white;
    border-radius: 50%;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 15px;
    overflow: hidden;
}

.benefit-img-circle img {
    width: 100%;
    height: auto;
    object-fit: contain;
}

/* Ranglar va tartib (Yuqori/Past) */
.bg-green  { background-color: var(--main-green); }
.bg-yellow { background-color: var(--yellow); }
.bg-orange { background-color: var(--orange); }

/* Rasm pastda bo'lgan kartalar uchun (1, 3, 5) */
.text-top { flex-direction: column; }

/* Rasm tepada bo'lgan kartalar uchun (2, 4, 6) */
.image-top { flex-direction: column-reverse; }

/* Mobil moslashuvchanlik */
@media (max-width: 1200px) {
    .benefit-card { height: 450px; width: 180px; }
}
