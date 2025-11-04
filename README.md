# porfolio
<!doctype html>
<html lang="en">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>NeuraSpace - Futuristic Tech Portfolio</title>
  <script src="/_sdk/element_sdk.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <style>
        body {
            box-sizing: border-box;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Courier New', monospace;
            background: #0a0a0a;
            color: #eaeaea;
            overflow-x: hidden;
            cursor: none;
        }

        .custom-cursor {
            position: fixed;
            width: 20px;
            height: 20px;
            background: radial-gradient(circle, #00ffff 0%, transparent 70%);
            border-radius: 50%;
            pointer-events: none;
            z-index: 9999;
            mix-blend-mode: screen;
            transition: transform 0.1s ease;
        }

        .cursor-trail {
            position: fixed;
            width: 4px;
            height: 4px;
            background: #00ffff;
            border-radius: 50%;
            pointer-events: none;
            z-index: 9998;
            opacity: 0.6;
        }

        .starfield {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
        }

        .section {
            min-height: 100vh;
            padding: 2rem;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            position: relative;
            border-bottom: 1px solid rgba(0, 255, 255, 0.1);
        }

        .module-title {
            font-size: 1.2rem;
            color: #00ffff;
            text-transform: uppercase;
            letter-spacing: 3px;
            margin-bottom: 2rem;
            text-align: center;
            opacity: 0;
            transform: translateY(20px);
            animation: fadeInUp 1s ease forwards;
        }

        .home-content {
            text-align: center;
            z-index: 2;
        }

        .system-status {
            font-size: 3rem;
            font-weight: bold;
            color: #00ffff;
            text-shadow: 0 0 20px #00ffff;
            margin-bottom: 1rem;
            opacity: 0;
            animation: glowPulse 2s ease-in-out infinite, fadeInUp 1s ease forwards;
        }

        .name-title {
            font-size: 2.5rem;
            color: #eaeaea;
            margin-bottom: 0.5rem;
            opacity: 0;
            animation: fadeInUp 1s ease 0.3s forwards;
        }

        .designation {
            font-size: 1.5rem;
            color: #8a2be2;
            margin-bottom: 2rem;
            opacity: 0;
            animation: fadeInUp 1s ease 0.6s forwards;
        }

        .tagline {
            font-size: 1.1rem;
            color: #eaeaea;
            margin-bottom: 3rem;
            max-width: 600px;
            opacity: 0;
            animation: fadeInUp 1s ease 0.9s forwards;
        }

        .nav-buttons {
            display: flex;
            gap: 2rem;
            flex-wrap: wrap;
            justify-content: center;
        }

        .nav-btn {
            padding: 1rem 2rem;
            background: rgba(0, 255, 255, 0.1);
            border: 2px solid #00ffff;
            color: #00ffff;
            text-decoration: none;
            text-transform: uppercase;
            letter-spacing: 2px;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
            opacity: 0;
            animation: fadeInUp 1s ease 1.2s forwards;
        }

        .nav-btn:hover {
            background: rgba(0, 255, 255, 0.2);
            box-shadow: 0 0 30px rgba(0, 255, 255, 0.5);
            transform: translateY(-2px);
        }

        .nav-btn::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
            transition: left 0.5s;
        }

        .nav-btn:hover::before {
            left: 100%;
        }

        .glass-panel {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(0, 255, 255, 0.2);
            border-radius: 10px;
            padding: 2rem;
            margin: 1rem;
            max-width: 800px;
            position: relative;
            overflow: hidden;
        }

        .glass-panel::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 1px;
            background: linear-gradient(90deg, transparent, #00ffff, transparent);
            animation: scanLine 3s linear infinite;
        }

        .identity-matrix {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1rem;
            width: 100%;
            max-width: 600px;
        }

        .identity-item {
            padding: 1rem;
            border-left: 3px solid #00ffff;
            background: rgba(0, 255, 255, 0.05);
        }

        .identity-label {
            color: #00ffff;
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 0.5rem;
        }

        .identity-value {
            color: #eaeaea;
            font-size: 1.1rem;
        }

        .skills-network {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 2rem;
            max-width: 800px;
            width: 100%;
        }

        .skill-node {
            padding: 1.5rem;
            background: rgba(0, 255, 255, 0.1);
            border: 1px solid rgba(0, 255, 255, 0.3);
            border-radius: 10px;
            text-align: center;
            transition: all 0.3s ease;
            position: relative;
            cursor: pointer;
        }

        .skill-node:hover {
            background: rgba(0, 255, 255, 0.2);
            box-shadow: 0 0 30px rgba(0, 255, 255, 0.3);
            transform: translateY(-5px);
        }

        .skill-node::after {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 0;
            height: 0;
            background: radial-gradient(circle, rgba(0, 255, 255, 0.3) 0%, transparent 70%);
            border-radius: 50%;
            transform: translate(-50%, -50%);
            transition: all 0.3s ease;
        }

        .skill-node:hover::after {
            width: 100px;
            height: 100px;
        }

        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            max-width: 1000px;
            width: 100%;
        }

        .project-card {
            background: rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(0, 255, 255, 0.2);
            border-radius: 10px;
            padding: 2rem;
            transition: all 0.3s ease;
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }

        .project-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0, 255, 255, 0.2);
            border-color: #00ffff;
        }

        .project-card::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: conic-gradient(from 0deg, transparent, rgba(0, 255, 255, 0.1), transparent);
            animation: rotate 4s linear infinite;
            opacity: 0;
            transition: opacity 0.3s ease;
        }

        .project-card:hover::before {
            opacity: 1;
        }

        .achievements-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
            max-width: 800px;
            width: 100%;
        }

        .achievement-badge {
            padding: 1.5rem;
            background: rgba(138, 43, 226, 0.1);
            border: 2px solid #8a2be2;
            border-radius: 10px;
            text-align: center;
            position: relative;
            animation: badgePulse 2s ease-in-out infinite;
        }

        .achievement-badge::before {
            content: '[UNLOCKED]';
            position: absolute;
            top: -10px;
            left: 50%;
            transform: translateX(-50%);
            background: #8a2be2;
            color: #0a0a0a;
            padding: 0.2rem 0.5rem;
            font-size: 0.7rem;
            border-radius: 3px;
        }

        .contact-form {
            max-width: 500px;
            width: 100%;
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            color: #00ffff;
            margin-bottom: 0.5rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-size: 0.9rem;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 1rem;
            background: rgba(0, 255, 255, 0.05);
            border: 1px solid rgba(0, 255, 255, 0.3);
            border-radius: 5px;
            color: #eaeaea;
            font-family: 'Courier New', monospace;
            transition: all 0.3s ease;
        }

        .form-group input:focus,
        .form-group textarea:focus {
            outline: none;
            border-color: #00ffff;
            box-shadow: 0 0 10px rgba(0, 255, 255, 0.3);
            background: rgba(0, 255, 255, 0.1);
        }

        .submit-btn {
            width: 100%;
            padding: 1rem;
            background: rgba(0, 255, 255, 0.1);
            border: 2px solid #00ffff;
            color: #00ffff;
            text-transform: uppercase;
            letter-spacing: 2px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-family: 'Courier New', monospace;
        }

        .submit-btn:hover {
            background: rgba(0, 255, 255, 0.2);
            box-shadow: 0 0 20px rgba(0, 255, 255, 0.5);
        }

        .floating-icons {
            position: absolute;
            width: 100%;
            height: 100%;
            pointer-events: none;
        }

        .floating-icon {
            position: absolute;
            width: 30px;
            height: 30px;
            background: rgba(0, 255, 255, 0.3);
            border-radius: 50%;
            animation: float 6s ease-in-out infinite;
        }

        @keyframes fadeInUp {
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes glowPulse {
            0%, 100% { text-shadow: 0 0 20px #00ffff; }
            50% { text-shadow: 0 0 40px #00ffff, 0 0 60px #00ffff; }
        }

        @keyframes scanLine {
            0% { transform: translateX(-100%); }
            100% { transform: translateX(100%); }
        }

        @keyframes rotate {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        @keyframes badgePulse {
            0%, 100% { box-shadow: 0 0 10px rgba(138, 43, 226, 0.3); }
            50% { box-shadow: 0 0 30px rgba(138, 43, 226, 0.6); }
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            33% { transform: translateY(-20px) rotate(120deg); }
            66% { transform: translateY(10px) rotate(240deg); }
        }

        @media (max-width: 768px) {
            .system-status { font-size: 2rem; }
            .name-title { font-size: 1.8rem; }
            .designation { font-size: 1.2rem; }
            .nav-buttons { flex-direction: column; align-items: center; }
            .section { padding: 1rem; }
        }
    </style>
  <style>@view-transition { navigation: auto; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
  <script src="https://cdn.tailwindcss.com" type="text/javascript"></script>
 </head>
 <body>
  <div class="custom-cursor"></div>
  <canvas class="starfield"></canvas><!-- HOME SECTION -->
  <section class="section" id="home">
   <div class="floating-icons">
    <div class="floating-icon" style="top: 20%; left: 10%; animation-delay: 0s;"></div>
    <div class="floating-icon" style="top: 60%; right: 15%; animation-delay: 2s;"></div>
    <div class="floating-icon" style="bottom: 30%; left: 20%; animation-delay: 4s;"></div>
   </div>
   <div class="home-content">
    <div class="system-status" id="main-title">
     SYSTEM ONLINE
    </div>
    <div class="name-title" id="name">
     Sariga
    </div>
    <div class="designation" id="designation">
     / CYBER SECURITY ENGINEER
    </div>
    <div class="tagline" id="tagline">
     Innovating across networks, data, and AI systems.
    </div>
    <div class="nav-buttons"><a href="#about" class="nav-btn">[ENTER SYSTEM]</a> <a href="#projects" class="nav-btn">[PROJECT DATABASE]</a>
    </div>
   </div>
  </section><!-- ABOUT SECTION -->
  <section class="section" id="about">
   <div class="module-title">
    MODULE 01: Identity Matrix
   </div>
   <div class="glass-panel">
    <div class="identity-matrix">
     <div class="identity-item">
      <div class="identity-label">
       Identity:
      </div>
      <div class="identity-value" id="identity">
       Sariga
      </div>
     </div>
     <div class="identity-item">
      <div class="identity-label">
       Designation:
      </div>
      <div class="identity-value" id="role">
       Cybersecurity &amp; AI Integration Specialist
      </div>
     </div>
     <div class="identity-item">
      <div class="identity-label">
       Core Protocol:
      </div>
      <div class="identity-value" id="protocol">
       Build, Protect, and Innovate
      </div>
     </div>
    </div>
   </div>
  </section><!-- SKILLS SECTION -->
  <section class="section" id="skills">
   <div class="module-title">
    MODULE 02: Neural Capabilities
   </div>
   <div class="skills-network">
    <div class="skill-node">
     <h3>Cyber Defense Systems:</h3>
     <p>Network Security, Threat Analysis, Incident Response</p>
    </div>
    <div class="skill-node">
     <h3>Offensive Security:</h3>
     <p>Penetration Testing, Vulnerability Assessment, Blue Team Operations</p>
    </div>
    <div class="skill-node">
     <h3>Programming Languages:</h3>
     <p>Python, JavaScript, React, C++, SQL</p>
    </div>
    <div class="skill-node">
     <h3>proficient vocal Languages:</h3>
     <p>Tamil, English, Japanese(N5) </p>
    </div>
    </div>
  </section><!-- PROJECTS SECTION -->
  <section class="section" id="projects">
   <div class="module-title">
    MODULE 03: Mission Archives
   </div>
   <div class="projects-grid">
    <div class="project-card">
     <h3>Neural Network Intrusion Detection</h3>
     <p>AI-powered system for real-time threat detection and response using deep learning algorithms.</p>
     <div style="margin-top: 1rem; color: #8a2be2;">
      Tech: Python, TensorFlow, Scikit-learn
     </div>
    </div>
    <div class="project-card">
     <h3>Quantum Encryption Protocol</h3>
     <p>Next-generation encryption system leveraging quantum computing principles for unbreakable security.</p>
     <div style="margin-top: 1rem; color: #8a2be2;">
      Tech: C++, Quantum Computing, Cryptography
     </div>
    </div>
    <div class="project-card">
     <h3>Cyber Threat Intelligence Platform</h3>
     <p>Comprehensive dashboard for monitoring, analyzing, and responding to global cyber threats.</p>
     <div style="margin-top: 1rem; color: #8a2be2;">
      Tech: React, Node.js, MongoDB, D3.js
     </div>
    </div>
   </div>
  </section><!-- ACHIEVEMENTS SECTION -->
  <section class="section" id="achievements">
   <div class="module-title">
    MODULE 05: Access Credentials
   </div>
   <div class="achievements-grid">
    <div class="achievement-badge">
     <h3>CEH - Certified Ethical Hacker</h3>
     <p>Advanced penetration testing and ethical hacking certification</p>
    </div>
    <div class="achievement-badge">
     <h3>Network Defense Certificate</h3>
     <p>Specialized in network security and defense strategies</p>
    </div>
    <div class="achievement-badge">
     <h3>AI System Innovator</h3>
     <p>Recognition for breakthrough AI security implementations</p>
    </div>
   </div>
  </section><!-- CONTACT SECTION -->
  <section class="section" id="contact">
   <div class="module-title" id="contact-title">
    MODULE 06: COMM LINK
   </div>
   <div class="glass-panel">
    <form class="contact-form" id="contactForm">
     <div class="form-group"><label for="name">Identification:</label> <input type="text" id="contactName" name="name" required>
     </div>
     <div class="form-group"><label for="email">Communication Channel:</label> <input type="email" id="email" name="email" required>
     </div>
     <div class="form-group"><label for="message">Transmission Data:</label> <textarea id="message" name="message" rows="5" required></textarea>
     </div><button type="submit" class="submit-btn" id="submitBtn">INITIATING TRANSMISSION...</button>
    </form>
   </div>
  </section>
  <script>
        // Configuration object
        const defaultConfig = {
            main_title: "SYSTEM ONLINE",
            name: "Sariga",
            designation: "/ CYBERSPACE ENGINEER",
            tagline: "Innovating across networks, data, and AI systems.",
            identity: "Sariga",
            role: "Cybersecurity & AI Integration Specialist",
            protocol: "Build, Protect, and Innovate",
            contact_title: "MODULE 06: COMM LINK"
        };

        // Starfield background
        function initStarfield() {
            const canvas = document.querySelector('.starfield');
            const ctx = canvas.getContext('2d');
            
            function resizeCanvas() {
                canvas.width = window.innerWidth;
                canvas.height = window.innerHeight;
            }
            
            resizeCanvas();
            window.addEventListener('resize', resizeCanvas);
            
            const stars = [];
            const numStars = 200;
            
            for (let i = 0; i < numStars; i++) {
                stars.push({
                    x: Math.random() * canvas.width,
                    y: Math.random() * canvas.height,
                    size: Math.random() * 2,
                    speed: Math.random() * 0.5 + 0.1,
                    opacity: Math.random()
                });
            }
            
            function animate() {
                ctx.clearRect(0, 0, canvas.width, canvas.height);
                
                stars.forEach(star => {
                    star.y += star.speed;
                    if (star.y > canvas.height) {
                        star.y = 0;
                        star.x = Math.random() * canvas.width;
                    }
                    
                    ctx.beginPath();
                    ctx.arc(star.x, star.y, star.size, 0, Math.PI * 2);
                    ctx.fillStyle = `rgba(0, 255, 255, ${star.opacity})`;
                    ctx.fill();
                });
                
                requestAnimationFrame(animate);
            }
            
            animate();
        }

        // Custom cursor
        function initCursor() {
            const cursor = document.querySelector('.custom-cursor');
            const trails = [];
            
            document.addEventListener('mousemove', (e) => {
                cursor.style.left = e.clientX - 10 + 'px';
                cursor.style.top = e.clientY - 10 + 'px';
                
                // Create trail effect
                const trail = document.createElement('div');
                trail.className = 'cursor-trail';
                trail.style.left = e.clientX - 2 + 'px';
                trail.style.top = e.clientY - 2 + 'px';
                document.body.appendChild(trail);
                
                trails.push(trail);
                
                setTimeout(() => {
                    trail.style.opacity = '0';
                    setTimeout(() => {
                        if (trail.parentNode) {
                            trail.parentNode.removeChild(trail);
                        }
                        trails.splice(trails.indexOf(trail), 1);
                    }, 300);
                }, 50);
            });
        }

        // Smooth scrolling
        function initSmoothScroll() {
            document.querySelectorAll('a[href^="#"]').forEach(anchor => {
                anchor.addEventListener('click', function (e) {
                    e.preventDefault();
                    const target = document.querySelector(this.getAttribute('href'));
                    if (target) {
                        target.scrollIntoView({
                            behavior: 'smooth',
                            block: 'start'
                        });
                    }
                });
            });
        }

        // Contact form
        function initContactForm() {
            const form = document.getElementById('contactForm');
            const submitBtn = document.getElementById('submitBtn');
            
            form.addEventListener('submit', function(e) {
                e.preventDefault();
                
                submitBtn.textContent = 'TRANSMITTING...';
                submitBtn.style.background = 'rgba(138, 43, 226, 0.2)';
                submitBtn.style.borderColor = '#8a2be2';
                
                setTimeout(() => {
                    submitBtn.textContent = 'MESSAGE SENT SUCCESSFULLY ✓';
                    submitBtn.style.background = 'rgba(0, 255, 0, 0.2)';
                    submitBtn.style.borderColor = '#00ff00';
                    submitBtn.style.color = '#00ff00';
                    
                    setTimeout(() => {
                        form.reset();
                        submitBtn.textContent = 'INITIATING TRANSMISSION...';
                        submitBtn.style.background = 'rgba(0, 255, 255, 0.1)';
                        submitBtn.style.borderColor = '#00ffff';
                        submitBtn.style.color = '#00ffff';
                    }, 2000);
                }, 1500);
            });
        }

        // Element SDK integration
        async function onConfigChange(config) {
            document.getElementById('main-title').textContent = config.main_title || defaultConfig.main_title;
            document.getElementById('name').textContent = config.name || defaultConfig.name;
            document.getElementById('designation').textContent = config.designation || defaultConfig.designation;
            document.getElementById('tagline').textContent = config.tagline || defaultConfig.tagline;
            document.getElementById('identity').textContent = config.identity || defaultConfig.identity;
            document.getElementById('role').textContent = config.role || defaultConfig.role;
            document.getElementById('protocol').textContent = config.protocol || defaultConfig.protocol;
            document.getElementById('contact-title').textContent = config.contact_title || defaultConfig.contact_title;
        }

        function mapToCapabilities(config) {
            return {
                recolorables: [],
                borderables: [],
                fontEditable: undefined,
                fontSizeable: undefined
            };
        }

        function mapToEditPanelValues(config) {
            return new Map([
                ["main_title", config.main_title || defaultConfig.main_title],
                ["name", config.name || defaultConfig.name],
                ["designation", config.designation || defaultConfig.designation],
                ["tagline", config.tagline || defaultConfig.tagline],
                ["identity", config.identity || defaultConfig.identity],
                ["role", config.role || defaultConfig.role],
                ["protocol", config.protocol || defaultConfig.protocol],
                ["contact_title", config.contact_title || defaultConfig.contact_title]
            ]);
        }

        // Initialize everything
        document.addEventListener('DOMContentLoaded', function() {
            initStarfield();
            initCursor();
            initSmoothScroll();
            initContactForm();

            // Initialize Element SDK
            if (window.elementSdk) {
                window.elementSdk.init({
                    defaultConfig,
                    onConfigChange,
                    mapToCapabilities,
                    mapToEditPanelValues
                });
            }
        });
    </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9938592a677c54a9',t:'MTc2MTI5NzEwMi4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
