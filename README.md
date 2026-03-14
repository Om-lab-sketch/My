# My
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Om Kumar Dubey | Portfolio</title>
    
    <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/typed.js@2.0.12"></script>
    <script src="https://kit.fontawesome.com/a076d05399.js" crossorigin="anonymous"></script>
    
    <style>
        :root {
            --primary-color: #55198b;
            --bg-color: #ffffff;
            --text-color: #1c1c1c;
            --sub-text: #868e96;
            --card-bg: #f8f9fa;
            /* Exact Animation Variables */
            --really-green: oklch(88.14% 0.203 158.82);
            --speed: 1200ms;
        }

        [data-theme="dark"] {
            --primary-color: #a672ff;
            --bg-color: #171c28;
            --text-color: #ffffff;
            --sub-text: #a7a7a7;
            --card-bg: #1d2533;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', sans-serif;
            transition: background 0.3s ease, color 0.3s ease;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* --- NAVBAR --- */
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 10%;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            background: var(--bg-color);
        }

        .logo { font-weight: bold; font-size: 1.5rem; color: var(--primary-color); }
        .nav-links { display: flex; list-style: none; gap: 30px; }
        .nav-links li { cursor: pointer; font-weight: 500; }

        /* --- HERO SECTION & BREATH ANIMATION --- */
        .hero {
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 10%;
        }

        .hero-text h1 { 
            font-size: 4.5rem; 
            margin-bottom: 10px; 
            display: flex;
            flex-wrap: wrap;
        }

        /* The Exact Breath Logic */
        [letter-animation="breath"] span {
            display: inline-block;
            animation: breath var(--speed) ease-in-out infinite alternate;
            animation-delay: calc(var(--index) * 120ms);
            will-change: transform, filter, opacity;
            color: var(--primary-color);
        }

        @keyframes breath {
            0% { transform: scale(0.85); filter: blur(4px); opacity: 0.5; }
            100% { 
                transform: scale(1.1); 
                filter: blur(0px); 
                opacity: 1; 
                text-shadow: 0 0 15px var(--primary-color);
            }
        }

        .controls {
            margin-top: 20px;
            display: flex;
            align-items: center;
            gap: 15px;
            font-size: 0.8rem;
        }

        input[type="range"] { accent-color: var(--primary-color); cursor: pointer; }

        /* --- SKILLS & PROJECTS --- */
        section { padding: 100px 10%; }
        .section-title { font-size: 2.5rem; text-align: center; margin-bottom: 50px; }

        .skills-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 20px;
        }

        .skill-card {
            background: var(--card-bg);
            padding: 30px;
            border-radius: 12px;
            text-align: center;
        }

        .skill-card:hover { transform: translateY(-10px); border-bottom: 4px solid var(--primary-color); }
        .skill-card i { font-size: 3rem; color: var(--primary-color); margin-bottom: 10px; }

        .project-card {
            background: var(--card-bg);
            border-radius: 15px;
            padding: 25px;
            margin-bottom: 20px;
        }

        #theme-toggle {
            background: var(--primary-color);
            color: white;
            border: none;
            padding: 8px 18px;
            border-radius: 20px;
            cursor: pointer;
        }

        @media (max-width: 768px) {
            .hero { flex-direction: column; text-align: center; padding-top: 150px; }
            .hero-text h1 { font-size: 2.8rem; justify-content: center; }
            .hero-img img { width: 300px; }
        }
    </style>
</head>
<body data-theme="dark">

    <nav>
        <div class="logo">OKD.DEV</div>
        <ul class="nav-links">
            <li>Skills</li>
            <li>Projects</li>
            <li><button id="theme-toggle">Light Mode</button></li>
        </ul>
    </nav>

    <section class="hero">
        <div class="hero-text" data-aos="fade-right">
            <h1 split-by="letter" letter-animation="breath">Om Kumar Dubey</h1>
            <h2>I am a <span id="typed"></span></h2>
            
            <div class="controls">
                <span>Relaxed</span>
                <input id="range" min="400" max="2400" type="range" value="1200" />
                <span>Intense</span>
            </div>
            
            <p style="color: var(--sub-text); margin-top: 30px; max-width: 500px;">
                Specializing in Python development and high-end CSS animations. Class VIII Student with a passion for building interactive web experiences.
            </p>
        </div>
        <div class="hero-img" data-aos="fade-left">
            <img src="https://raw.githubusercontent.com/saadpasta/developerFolio/master/src/assets/images/manOnTable.svg" alt="developer" width="450">
        </div>
    </section>

    <section id="skills">
        <h2 class="section-title" data-aos="zoom-in">What I do</h2>
        <div class="skills-container">
            <div class="skill-card" data-aos="flip-left">
                <i class="fab fa-python"></i>
                <p>Python (Pydroid 3)</p>
            </div>
            <div class="skill-card" data-aos="flip-left" data-aos-delay="100">
                <i class="fas fa-bolt"></i>
                <p>CSS Animations</p>
            </div>
            <div class="skill-card" data-aos="flip-left" data-aos-delay="200">
                <i class="fas fa-robot"></i>
                <p>AI Prompting</p>
            </div>
            <div class="skill-card" data-aos="flip-left" data-aos-delay="300">
                <i class="fab fa-js"></i>
                <p>Web Development</p>
            </div>
        </div>
    </section>

    <script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
    <script>
        // 1. Initialize AOS
        AOS.init({ duration: 1000, once: true });

        // 2. Typed.js Logic
        new Typed('#typed', {
            strings: ['Python Developer', 'CSS Specialist', 'Class VIII Topper'],
            typeSpeed: 50,
            backSpeed: 30,
            loop: true
        });

        // 3. EXACT BREATH SPLITTING LOGIC
        const breathTarget = document.querySelector('[split-by="letter"]');
        const text = breathTarget.innerText;
        breathTarget.innerText = '';

        [...text].forEach((char, i) => {
            const span = document.createElement('span');
            span.innerText = char === ' ' ? '\u00A0' : char; // Handle spaces
            span.style.setProperty('--index', i);
            breathTarget.appendChild(span);
        });

        // 4. SPEED CONTROL
        const slider = document.querySelector('#range');
        slider.addEventListener('input', (e) => {
            const duration = 2800 - e.target.value;
            document.documentElement.style.setProperty('--speed', `${duration}ms`);
        });

        // 5. DARK MODE TOGGLE
        const toggleBtn = document.getElementById('theme-toggle');
        const body = document.body;

        toggleBtn.addEventListener('click', () => {
            if (body.getAttribute('data-theme') === 'light') {
                body.setAttribute('data-theme', 'dark');
                toggleBtn.innerText = 'Light Mode';
            } else {
                body.setAttribute('data-theme', 'light');
                toggleBtn.innerText = 'Dark Mode';
            }
        });
    </script>
</body>
</html>
