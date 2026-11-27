<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>EmTech | Erianne Uriel Legaspi</title>

<style>
:root {
    --green: #81b64c;
    --dark-green: #315b25;
    --light-green: #f3f8ef;
    --white: #ffffff;
    --dark: #262522;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background: var(--white);
    color: var(--dark);
}

header {
    background: white;
    padding: 20px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: sticky;
    top: 0;
    z-index: 100;
    box-shadow: 0 2px 10px #00000010;
}

.logo {
    font-size: 24px;
    font-weight: bold;
    color: var(--dark-green);
}

nav a {
    text-decoration: none;
    color: #444;
    margin-left: 25px;
    font-weight: bold;
}

nav a:hover {
    color: var(--green);
}

.hero {
    min-height: 550px;
    padding: 110px 10%;
    background: linear-gradient(120deg, white, #eaf4e2);
    display: flex;
    align-items: center;
}

.hero-content {
    max-width: 750px;
}

.tag {
    color: var(--dark-green);
    background: #e1efd6;
    padding: 10px 18px;
    border-radius: 30px;
    font-size: 13px;
    font-weight: bold;
}

.hero h1 {
    font-size: clamp(45px, 7vw, 75px);
    margin: 25px 0;
    line-height: 1.1;
}

.hero h1 span {
    color: var(--green);
}

.hero p {
    color: #666;
    font-size: 18px;
    line-height: 1.7;
    margin-bottom: 30px;
}

.button {
    display: inline-block;
    background: var(--green);
    color: white;
    padding: 14px 25px;
    border-radius: 8px;
    text-decoration: none;
    font-weight: bold;
    transition: .3s;
}

.button:hover {
    background: var(--dark-green);
    transform: translateY(-3px);
}

section {
    padding: 80px 8%;
}

.section-title {
    font-size: 38px;
    margin: 10px 0;
}

.section-label {
    color: var(--green);
    font-weight: bold;
    letter-spacing: 2px;
}

.about {
    background: var(--light-green);
}

.about p {
    max-width: 800px;
    color: #666;
    font-size: 17px;
    line-height: 1.8;
    margin-top: 20px;
}

.portfolio-description {
    color: #777;
    margin: 15px 0 30px;
    line-height: 1.6;
}

.portfolio-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 25px;
}

.card {
    border: 1px solid #e5eadd;
    border-radius: 14px;
    overflow: hidden;
    background: white;
    transition: .3s;
}

.card:hover {
    transform: translateY(-6px);
    box-shadow: 0 12px 30px #00000012;
}

.card-header {
    background: linear-gradient(135deg, #eaf4e2, #d7e9c9);
    height: 130px;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 35px;
    font-weight: bold;
    color: var(--dark-green);
}

.card-content {
    padding: 22px;
}

.card-content h3 {
    margin: 10px 0;
    font-size: 19px;
}

.card-content p {
    color: #777;
    font-size: 14px;
    line-height: 1.6;
    margin-bottom: 20px;
}

.category {
    color: var(--green);
    font-size: 12px;
    font-weight: bold;
    text-transform: uppercase;
}

.card-buttons {
    display: flex;
    gap: 10px;
    flex-wrap: wrap;
}

.card-buttons a {
    background: var(--green);
    color: white;
    text-decoration: none;
    padding: 10px 14px;
    border-radius: 7px;
    font-size: 13px;
    font-weight: bold;
}

.card-buttons a:hover {
    background: var(--dark-green);
}

.card-buttons .secondary {
    background: #edf4e8;
    color: var(--dark-green);
}

.video-card video {
    width: 100%;
    background: black;
    display: block;
}

footer {
    background: var(--dark-green);
    color: white;
    text-align: center;
    padding: 30px;
    line-height: 2;
}

@media(max-width:600px) {
    header {
        flex-direction: column;
        gap: 15px;
    }

    nav a {
        margin: 0 7px;
        font-size: 13px;
    }

    .hero {
        padding: 80px 7%;
    }

    section {
        padding: 60px 7%;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">ERIANNE.</div>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#portfolio">My Portfolio</a>
    </nav>
</header>

<main>

<section class="hero" id="home">
    <div class="hero-content">

        <span class="tag">EMPOWERMENT TECHNOLOGIES | GRADE 12</span>

        <h1>
            Welcome to<br>
            <span>My Portfolio.</span>
        </h1>

        <p>
            Hello! I am Erianne Uriel Legaspi.
            Welcome to my digital portfolio, where I showcase
            my creativity, skills, performance tasks, and
            learning experiences in Empowerment Technologies.
        </p>

        <a href="#portfolio" class="button">
            Explore My Works →
        </a>

    </div>
</section>

<section class="about" id="about">

    <span class="section-label">ABOUT ME</span>

    <h2 class="section-title">About My Portfolio</h2>

    <p>
        This website serves as a compilation of my academic
        activities, creative outputs, presentations, and
        digital projects. It demonstrates my knowledge,
        creativity, and skills in using different digital
        tools and technologies. Through this portfolio,
        I present my achievements and learning experiences
        throughout the subject Empowerment Technologies.
    </p>

</section>

<section id="portfolio">

    <span class="section-label">MY COLLECTION OF WORKS</span>

    <h2 class="section-title">My Portfolio</h2>

    <p class="portfolio-description">
        Explore my performance tasks and projects.
        Click the view buttons to access my outputs or
        download the original files.
    </p>

    <div class="portfolio-grid">

        <!-- FINANCIAL DASHBOARD -->

        <div class="card">
            <div class="card-header">XLSX</div>

            <div class="card-content">
                <span class="category">Spreadsheet</span>

                <h3>Financial Dashboard</h3>

                <p>
                    My financial dashboard project created
                    using Microsoft Excel.
                </p>

                <div class="card-buttons">
                    <a href="assets/FinancialDashboard_ErianneUrielLegaspi(1).xlsx" download>
                        Download File
                    </a>
                </div>
            </div>
        </div>

        <!-- INFOGRAPHICS EXCEL -->

        <div class="card">
            <div class="card-header">XLSX</div>

            <div class="card-content">
                <span class="category">Spreadsheet</span>

                <h3>Infographics Workbook</h3>

                <p>
                    My infographic-related Excel workbook
                    and digital output.
                </p>

                <div class="card-buttons">
                    <a href="assets/Infographics_ErianneUrielLegaspi(1).xlsx" download>
                        Download File
                    </a>
                </div>
            </div>
        </div>

        <!-- POWERPOINT -->

        <div class="card">
            <div class="card-header">PPTX</div>

            <div class="card-content">
                <span class="category">Presentation</span>

                <h3>Chess Presentation</h3>

                <p>
                    A presentation discussing the history
                    of chess, chess pieces, rules, strategies,
                    and benefits of playing chess.
                </p>

                <div class="card-buttons">
                    <a href="assets/Powerpoint_ErianneUrielLegaspi.pptx" download>
                        Download File
                    </a>
                </div>
            </div>
        </div>

        <!-- GRAPHIC DESIGN -->

        <div class="card">
            <div class="card-header">PDF</div>

            <div class="card-content">
                <span class="category">Graphic Design</span>

                <h3>Graphic Design Project</h3>

                <p>
                    My graphic design performance task
                    presented in PDF format.
                </p>

                <div class="card-buttons">
                    <a href="assets/GraphicDesign_ErianneUrielLegaspi(1).pdf" target="_blank">
                        View PDF
                    </a>

                    <a class="secondary"
                       href="assets/GraphicDesign_ErianneUrielLegaspi(1).pdf"
                       download>
                        Download
                    </a>
                </div>
            </div>
        </div>

        <!-- INFOGRAPHICS PDF -->

        <div class="card">
            <div class="card-header">PDF</div>

            <div class="card-content">
                <span class="category">Infographic</span>

                <h3>Cyberbullying Infographic</h3>

                <p>
                    An infographic discussing the effects,
                    common forms, and examples of cyberbullying.
                </p>

                <div class="card-buttons">
                    <a href="assets/Infographics_ErianneUrielLegaspi(1).pdf" target="_blank">
                        View PDF
                    </a>

                    <a class="secondary"
                       href="assets/Infographics_ErianneUrielLegaspi(1).pdf"
                       download>
                        Download
                    </a>
                </div>
            </div>
        </div>

        <!-- SOCIAL ADVOCACY VIDEO -->

        <div class="card video-card">

            <video controls preload="metadata">
                <source
                    src="assets/SocialAdvocacyVideo_ErianneUrielLegaspi.mp4"
                    type="video/mp4">

                Your browser does not support video playback.
            </video>

            <div class="card-content">

                <span class="category">Video Project</span>

                <h3>Social Advocacy Video</h3>

                <p>
                    Watch my social advocacy video directly
                    on this portfolio website.
                </p>

                <div class="card-buttons">
                    <a href="assets/SocialAdvocacyVideo_ErianneUrielLegaspi.mp4" download>
                        Download Video
                    </a>
                </div>

            </div>
        </div>

    </div>

</section>

</main>

<footer>
    <h3>ERIANNE URIEL LEGASPI</h3>
    <p>Empowerment Technologies | My Digital Portfolio</p>
    <p>© 2026 All Rights Reserved.</p>
</footer>

</body>
</html>
