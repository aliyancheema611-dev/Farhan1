<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Farhan FF - Ultimate Free Fire Hub</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #ff6b6b, #4ecdc4, #45b7d1, #96ceb4);
            background-size: 400% 400%;
            animation: gradientShift 15s ease infinite;
            color: #333;
            line-height: 1.6;
        }
        @keyframes gradientShift {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }
        header {
            background: rgba(0,0,0,0.9);
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.3);
        }
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }
        .logo {
            font-size: 2rem;
            font-weight: bold;
            color: #ff6b6b;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }
        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }
        .nav-links a {
            color: white;
            text-decoration: none;
            font-weight: bold;
            transition: color 0.3s;
        }
        .nav-links a:hover {
            color: #ff6b6b;
        }
        .hamburger {
            display: none;
            flex-direction: column;
            cursor: pointer;
        }
        .hamburger span {
            width: 25px;
            height: 3px;
            background: white;
            margin: 3px 0;
            transition: 0.3s;
        }
        main {
            margin-top: 80px;
            padding: 2rem;
            max-width: 1200px;
            margin-left: auto;
            margin-right: auto;
        }
        .hero {
            text-align: center;
            background: rgba(255,255,255,0.1);
            backdrop-filter: blur(10px);
            padding: 4rem 2rem;
            border-radius: 20px;
            margin-bottom: 3rem;
            box-shadow: 0 8px 32px rgba(0,0,0,0.3);
        }
        .hero h1 {
            font-size: 4rem;
            color: white;
            text-shadow: 3px 3px 6px rgba(0,0,0,0.5);
            margin-bottom: 1rem;
        }
        .hero p {
            font-size: 1.5rem;
            color: white;
            margin-bottom: 2rem;
        }
        .cta-button {
            display: inline-block;
            background: linear-gradient(45deg, #ff6b6b, #ff8e8e);
            color: white;
            padding: 1rem 2rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: bold;
            font-size: 1.2rem;
            transition: transform 0.3s, box-shadow 0.3s;
            box-shadow: 0 5px 15px rgba(255,107,107,0.4);
        }
        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(255,107,107,0.6);
        }
        .section {
            background: rgba(255,255,255,0.95);
            padding: 3rem;
            border-radius: 20px;
            margin-bottom: 3rem;
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
        }
        .section h2 {
            color: #ff6b6b;
            font-size: 2.5rem;
            margin-bottom: 1.5rem;
            text-align: center;
        }
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }
        .card {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 2rem;
            border-radius: 15px;
            text-align: center;
            transition: transform 0.3s, box-shadow 0.3s;
            box-shadow: 0 5px 20px rgba(0,0,0,0.2);
        }
        .card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 40px rgba(0,0,0,0.3);
        }
        .card h3 {
            font-size: 1.5rem;
            margin-bottom: 1rem;
        }
        .card a {
            color: #ffeb3b;
            text-decoration: none;
            font-weight: bold;
        }
        .card a:hover {
            text-decoration: underline;
        }
        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
        }
        .feature {
            text-align: center;
            padding: 1.5rem;
            background: rgba(255,255,255,0.1);
            border-radius: 15px;
            backdrop-filter: blur(10px);
        }
        .feature i {
            font-size: 3rem;
            color: #ff6b6b;
            margin-bottom: 1rem;
        }
        footer {
            background: rgba(0,0,0,0.9);
            color: white;
            text-align: center;
            padding: 3rem 2rem;
            margin-top: 3rem;
        }
        .social-links {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin: 2rem 0;
        }
        .social-links a {
            display: inline-block;
            width: 50px;
            height: 50px;
            background: #ff6b6b;
            color: white;
            text-align: center;
            line-height: 50px;
            border-radius: 50%;
            transition: transform 0.3s;
        }
        .social-links a:hover {
            transform: scale(1.2);
        }
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }
            .hamburger {
                display: flex;
            }
            .hero h1 {
                font-size: 2.5rem;
            }
            .grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <header>
        <nav>
            <div class="logo">🔥 Farhan FF</div>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#download">Download</a></li>
                <li><a href="#guides">Guides</a></li>
                <li><a href="#community">Community</a></li>
                <li><a href="#tournaments">Tournaments</a></li>
            </ul>
            <div class="hamburger">
                <span></span>
                <span></span>
                <span></span>
            </div>
        </nav>
    </header>

    <main>
        <section id="home" class="hero">
            <h1>🔥 Welcome to Farhan FF 🔥</h1>
            <p>Your Ultimate Destination for Free Fire Gaming!</p>
            <a href="#download" class="cta-button">Download Free Fire Now</a>
        </section>

        <section id="download" class="section">
            <h2>📱 Download Free Fire</h2>
            <div class="grid">
                <div class="card">
                    <h3>Android</h3>
                    <p>Download Free Fire for Android devices</p>
                    <a href="https://play.google.com/store/apps/details?id=com.dts.freefireth" target="_blank">Google Play</a>
                </div>
                <div class="card">
                    <h3>iOS</h3>
                    <p>Download Free Fire for iPhone & iPad</p>
                    <a href="https://apps.apple.com/us/app/garena-free-fire/id1300146617" target="_blank">App Store</a>
                </div>
                <div class="card">
                    <h3>PC Version</h3>
                    <p>Play Free Fire on PC with better graphics</p>
                    <a href="https://ff.garena.com/" target="_blank">Official Website</a>
                </div>
                <div class="card">
                    <h3>APK Direct</h3>
                    <p>Latest Free Fire APK download</p>
                    <a href="https://ff.garena.com/" target="_blank">Download APK</a>
                </div>
            </div>
        </section>

        <section id="guides" class="section">
            <h2>🎮 Guides & Tips</h2>
            <div class="features-grid">
                <div class="feature">
                    <i>🎯</i>
                    <h3>Best Weapons</h3>
                    <p>Top 10 weapons ranking for current season</p>
                </div>
                <div class="feature">
                    <i>🏆</i>
                    <h3>Rank Push Guide</h3>
                    <p>From Bronze to Heroic - Complete guide</p>
                </div>
                <div class="feature">
                    <i>💎</i>
                    <h3>Diamond Tips</h3>
                    <p>Pro strategies for diamond players</p>
                </div>
                <div class="feature">
                    <i>🔥</i>
                    <h3>Sensitivity Settings</h3>
                    <p>Perfect sensitivity for headshots</p>
                </div>
                <div class="feature">
                    <i>⚙️</i>
                    <h3>Best Settings</h3>
                    <p>Optimize your gameplay settings</p>
                </div>
                <div class="feature">
                    <i>👥</i>
                    <h3>Squad Tips</h3>
                    <p>Perfect team coordination strategies</p>
                </div>
            </div>
        </section>

        <section id="community" class="section">
            <h2>👥 Free Fire Community</h2>
            <div class="grid">
                <div class="card">
                    <h3>Discord Server</h3>
                    <p>Join 10K+ players for LFG and tips</p>
                    <a href="https://discord.gg/freefire" target="_blank">Join Discord</a>
                </div>
                <div class="card">
                    <h3>YouTube Channels</h3>
                    <p>Best Free Fire content creators</p>
                    <a href="https://www.youtube.com/results?search_query=free+fire" target="_blank">Watch Now</a>
                </div>
                <div class="card">
                    <h3>Reddit</h3>
                    <p>Free Fire discussions and memes</p>
                    <a href="https://www.reddit.com/r/freefire/" target="_blank">r/freefire</a>
                </div>
                <div class="card">
                    <h3>Instagram</h3>
                    <p>Follow top Free Fire influencers</p>
                    <a href="https://www.instagram.com/explore/tags/freefire/" target="_blank">Follow</a>
                </div>
            </div>
        </section>

        <section id="tournaments" class="section">
            <h2>🏆 Tournaments & Events</h2>
            <div class="grid">
                <div class="card">
                    <h3>Official Tournaments</h3>
                    <p>Free Fire World Series & more</p>
                    <a href="https://ff.garena.com/events/" target="_blank">View Events</a>
                </div>
                <div class="card">
                    <h3>Local Tournaments</h3>
                    <p>Find tournaments in your area</p>
                    <a href="https://ff.garena.com/" target="_blank">Find Tournaments</a>
                </div>
                <div class="card">
                    <h3>Esports News</h3>
                    <p>Latest Free Fire esports updates</p>
                    <a href="https://liquipedia.net/freefire/Main_Page" target="_blank">Liquipedia</a>
                </div>
                <div class="card">
                    <h3>Live Streams</h3>
                    <p>Watch pro players live</p>
                    <a href="https://www.twitch.tv/directory/game/Free%20Fire" target="_blank">Twitch</a>
                </div>
            </div>
        </section>
    </main>

    <footer>
        <div class="social-links">
            <a href="https://www.instagram.com/freefirebgid" target="_blank">📱</a>
            <a href="https://www.youtube.com/c/FreeFireOfficial" target="_blank">🎥</a>
            <a href="https://twitter.com/freefireBGID" target="_blank">🐦</a>
            <a href="https://discord.gg/freefire" target="_blank">💬</a>
            <a href="https://ff.garena.com/" target="_blank">🌐</a>
        </div>
        <p>&copy; 2024 Farhan FF - Your #1 Free Fire Resource. All rights reserved.</p>
        <p><strong>Disclaimer:</strong> This is a fan-made website. All Free Fire trademarks belong to Garena.</p>
    </footer>

    <script>
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });

        // Mobile menu toggle
        const hamburger = document.querySelector('.hamburger');
        const navLinks = document.querySelector('.nav-links');
        
        hamburger.addEventListener('click', () => {
            navLinks.classList.toggle('active');
        });

        // Add active class to nav links
        window.addEventListener('scroll', () => {
            let current = '';
            const sections = document.querySelectorAll('section');
            sections.forEach(section => {
                const sectionTop = section.offsetTop;
                if (scrollY >= sectionTop - 200) {
                    current = section.getAttribute('id');
                }
            });
            
            document.querySelectorAll('.nav-links a').forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('href') === `#${current}`) {
                    link.classList.add('active');
                }
            });
        });

        // Animate cards on scroll
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = '1';
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        });

        document.querySelectorAll('.card, .feature').forEach(el => {
            el.style.opacity = '0';
            el.style.transform = 'translateY(30px)';
            el.style.transition = 'opacity 0.6s ease, transform 0.6s ease';
            observer.observe(el);
        });
    </script>
</body>
</html>
