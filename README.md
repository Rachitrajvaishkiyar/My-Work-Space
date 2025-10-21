<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Rachit Raj Developer</title>
    <link rel="stylesheet" href="style.css">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&family=Roboto+Mono:wght@400;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">
</head>
<body>

    <header>
        <nav class="navbar">
            <div class="container">
                <a href="#" class="nav-logo">Rachit.dev</a>
                <ul class="nav-menu">
                    <li class="nav-item">
                        <a href="#about" class="nav-link">About</a>
                    </li>
                    <li class="nav-item">
                        <a href="#projects" class="nav-link">Projects</a>
                    </li>
                    <li class="nav-item">
                        <a href="#contact" class="nav-link btn-primary">Contact</a>
                    </li>
                </ul>
                <div class="hamburger">
                    <span class="bar"></span>
                    <span class="bar"></span>
                    <span class="bar"></span>
                </div>
            </div>
        </nav>
    </header>

    <main>
        <section class="hero">
            <div class="hero-grid-background"></div>
            <div class="container">
                <h1>
                    Hi, I'm <span id="typewriter"></span>
                </h1>
                <p class="hero-subtitle">Building digital solutions from endpoint to endpoint.</p>
                <a href="#projects" class="btn-primary">Load Projects</a>
            </div>
        </section>

        <section id="about" class="about fade-in">
            <div class="container">
                <h2>[ About Me ]</h2>
                <p>
                    I am a full-stack architect passionate about creating robust and efficient web systems. 
                    I thrive on the terminal line, bridging the gap between elegant user interfaces and powerful backend logic. 
                    My expertise lies in the React, Django, and MySQL stack, engineering digital experiences that are both functional and futuristic.
                </pre>
            </div>
        </section>
        <section id="projects" class="projects fade-in">
            <div class="container">
                <h2>[ Projects ]</h2>
                <div class="project-grid">
                    
                    <article class="project-card">
                        <div class="project-header">
                            <h3> Interactive Blogging Platform</h3>
                            <span class="project-tag">[ACADEMIC_PROJECT]</span>
                        </div>
                        <div class="project-content">
                            <p>
                                A full-stack blog application built with React.js (frontend) and Django (backend). 
                                Uses a MySQL database for all dynamic post and user data management.
                            </p>
                            
                            <ul class="project-features">
                                <li><span>[SYSTEM_CHECK]</span> Login Authentication</li>
                                <li><span>[DATA_STREAM]</span> Dynamic Post Management</li>
                                <li><span>[SEO_BOT]</span> SEO Optimization</li>
                            </ul>
                            
                            <div class="project-stack">
                                <span class="stack-item">React.js</span>
                                <span class="stack-item">Django</span>
                                <span class="stack-item">MySQL</span>
                                <span class="stack-item">Python</span>
                            </div>
                            
                            <div class="project-links">
                                <a href="#" class="btn-secondary" target="_blank" rel="noopener noreferrer">
                                    <i class="fas fa-external-link-alt"></i> View Deployment
                                </a>
                                <a href="#" class="btn-secondary" target="_blank" rel="noopener noreferrer">
                                    <i class="fab fa-github"></i> Access Source
                                </a>
                            </div>
                        </div>
                    </article>
                    
                    <article class="project-card">
                        <div class="project-header">
                            <h3> Cyber-Mart Inventory System</h3>
                            <span class="project-tag">[PERSONAL_PROJECT]</span>
                        </div>
                        <div class="project-content">
                            <p>
                                Full-stack e-commerce API and frontend using the MERN stack. Integrates Stripe for secure payment processing and uses JWT for auth.
                            </p>
                            
                            <ul class="project-features">
                                <li><span>[SECURE_API]</span> Stripe Payment Gateway</li>
                                <li><span>[INVENTORY_GRID]</span> Admin Dashboard</li>
                                <li><span>[JWT_AUTH]</span> User Auth Module</li>
                            </ul>
                            
                            <div class="project-stack">
                                <span class="stack-item">React.js</span>
                                <span class="stack-item">Node.js</span>
                                <span class="stack-item">Express.js</span>
                                <span class="stack-item">MongoDB</span>
                                <span class="stack-item">Stripe API</span>
                            </div>
                            
                            <div class="project-links">
                                <a href="#" class="btn-secondary" target="_blank" rel="noopener noreferrer">
                                    <i class="fas fa-external-link-alt"></i> View Deployment
                                </a>
                                <a href="#" class="btn-secondary" target="_blank" rel="noopener noreferrer">
                                    <i class="fab fa-github"></i> Access Source
                                </a>
                            </div>
                        </div>
                    </article>

                    <article class="project-card">
                        <div class="project-header">
                            <h3> Real-Time Data Viz Core</h3>
                            <span class="project-tag">[DATA_PROJECT]</span>
                        </div>
                        <div class="project-content">
                            <p>
                                A frontend dashboard that visualizes real-time data streams (e.g., server logs or market data) using WebSockets and D3.js.
                            </p>
                            
                            <ul class="project-features">
                                <li><span>[LIVE_FEED]</span> WebSocket Protocol</li>
                                <li><span>[RENDER_ENGINE]</span> D3.js Charts</li>
                                <li><span>[UI_GRID]</span> Responsive Interface</li>
                            </ul>
                            
                            <div class="project-stack">
                                <span class="stack-item">React.js</span>
                                <span class="stack-item">D3.js</span>
                                <span class="stack-item">WebSocket</span>
                                <span class="stack-item">Node.js</span>
                            </div>
                            
                            <div class="project-links">
                                <a href="#" class="btn-secondary" target="_blank" rel="noopener noreferrer">
                                    <i class="fas fa-external-link-alt"></i> View Deployment
                                </a>
                                <a href="#" class="btn-secondary" target="_blank" rel="noopener noreferrer">
                                    <i class="fab fa-github"></i> Access Source
                                </a>
                            </div>
                        </div>
                    </article>

                </div>
            </div>
        </section>
           
    </main>

    <footer class="footer">
        <div class="container">
            <p>&copy; 2025 [Rachit] All systems operational.</p>
        </div>
    </footer>

    <script src="script.js"></script>
</body>
</html>
