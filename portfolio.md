<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mariyam Khan - E-Portfolio | AIML Student</title>
    <meta name="description"
        content="E-Portfolio of Mariyam Khan, B.Tech Artificial Intelligence and Machine Learning (AIML) Student.">
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link
        href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800&family=Outfit:wght@400;700;900&display=swap"
        rel="stylesheet">
    <!-- Custom CSS -->
    <link rel="stylesheet" href="style.css">
</head>

<body>
    <!-- Background Animation Element -->
    <div class="blob-bg"></div>

    <nav class="navbar">
        <div class="logo">MK<span class="dot">.</span></div>
        <ul class="nav-links">
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#skills">Skills</a></li>
            <li><a href="#projects">Projects</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
        <div class="hamburger">
            <span></span>
            <span></span>
            <span></span>
        </div>
    </nav>

    <main>
        <!-- Hero Section -->
        <section id="home" class="hero">
            <div class="hero-content">
                <p class="greeting">Hi, my name is</p>
                <h1 class="name">Mariyam Khan</h1>
                <h2 class="title">B.Tech <span class="highlight">AIML</span> Student.</h2>
                <p class="subtitle">Exploring the frontiers of Artificial Intelligence and Machine Learning to build
                    intelligent solutions.</p>
                <div class="cta-buttons">
                    <a href="#projects" class="btn primary-btn">View My Work</a>
                    <a href="https://github.com/MariyamKhan" target="_blank" class="btn secondary-btn">GitHub
                        Profile</a>
                </div>
            </div>
            <div class="hero-image">
                <div class="image-container">
                    <!-- Placeholder avatar using UI Faces or similar for demo -->
                    <img src="https://ui-avatars.com/api/?name=Mariyam+Khan&background=6c63ff&color=fff&size=300"
                        alt="Mariyam Khan" class="avatar">
                </div>
            </div>
        </section>

        <!-- About Section -->
        <section id="about" class="about">
            <h2 class="section-title">About Me</h2>
            <div class="about-content glass-card">
                <p>Hello! I'm <strong>Mariyam Khan</strong>, an enthusiastic Artificial Intelligence and Machine
                    Learning (AIML) student currently pursuing my B.Tech degree. My passion lies in deciphering complex
                    data, understanding algorithms, and training models to solve real-world problems.</p>
                <p>I enjoy learning new technologies and implementing them through practical projects. From deep
                    learning architectures to data analysis, I am constantly expanding my technical repertoire.</p>
            </div>
        </section>

        <!-- Skills Section -->
        <section id="skills" class="skills">
            <h2 class="section-title">Technical Skills</h2>
            <div class="skills-grid">
                <div class="skill-category glass-card">
                    <h3>Programming</h3>
                    <div class="skill-tags">
                        <span>Python</span>
                        <span>C++</span>
                        <span>Java</span>
                        <span>JavaScript</span>
                    </div>
                </div>
                <div class="skill-category glass-card">
                    <h3>AI & ML</h3>
                    <div class="skill-tags">
                        <span>Machine Learning</span>
                        <span>Deep Learning</span>
                        <span>TensorFlow</span>
                        <span>PyTorch</span>
                        <span>Scikit-Learn</span>
                        <span>NLP</span>
                    </div>
                </div>
                <div class="skill-category glass-card">
                    <h3>Data & Tools</h3>
                    <div class="skill-tags">
                        <span>SQL</span>
                        <span>Pandas</span>
                        <span>Git & GitHub</span>
                        <span>Jupyter</span>
                    </div>
                </div>
            </div>
        </section>

        <!-- Projects Section -->
        <section id="projects" class="projects">
            <h2 class="section-title">Featured Projects</h2>
            <div class="projects-grid">
                <!-- Project 1 -->
                <div class="project-card glass-card">
                    <div class="project-content">
                        <h3>Image Classification Model</h3>
                        <p>A deep learning model trained to classify images into different categories using
                            Convolutional Neural Networks (CNNs).</p>
                        <div class="project-tech">
                            <span>Python</span>
                            <span>TensorFlow</span>
                            <span>OpenCV</span>
                        </div>
                        <a href="https://github.com/MariyamKhan" target="_blank" class="project-link">View Source
                            &rarr;</a>
                    </div>
                </div>
                <!-- Project 2 -->
                <div class="project-card glass-card">
                    <div class="project-content">
                        <h3>Predictive Analytics Dashboard</h3>
                        <p>A web-based dashboard that visualizes data trends and predicts future metrics using
                            regression analysis algorithms.</p>
                        <div class="project-tech">
                            <span>Python</span>
                            <span>Pandas</span>
                            <span>Streamlit</span>
                        </div>
                        <a href="https://github.com/MariyamKhan" target="_blank" class="project-link">View Source
                            &rarr;</a>
                    </div>
                </div>
                <!-- Project 3 -->
                <div class="project-card glass-card">
                    <div class="project-content">
                        <h3>Sentiment Analysis Bot</h3>
                        <p>An NLP-based application that analyzes user reviews and categorizes them as positive,
                            negative, or neutral.</p>
                        <div class="project-tech">
                            <span>Python</span>
                            <span>NLTK</span>
                            <span>Scikit-Learn</span>
                        </div>
                        <a href="https://github.com/MariyamKhan" target="_blank" class="project-link">View Source
                            &rarr;</a>
                    </div>
                </div>
            </div>
        </section>

        <!-- Contact Section -->
        <section id="contact" class="contact">
            <h2 class="section-title">Get In Touch</h2>
            <div class="contact-content glass-card">
                <p>I'm currently looking for new opportunities and collaborations. Whether you have a question, a
                    project idea, or just want to say hi, I'll try my best to get back to you!</p>
                <div class="contact-links">
                    <a href="mailto:mariyam.khan@example.com" class="btn primary-btn">Say Hello</a>
                </div>
                <div class="social-links">
                    <a href="https:mariyamsiri10@gmail.com" aria-label="Email">
                        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none"
                            stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"
                            class="feather feather-mail">
                            <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z">
                            </path>
                            <polyline points="22,6 12,13 2,6"></polyline>
                        </svg>
                    </a>
                    <a href="https://github.com/MariyamKhan" target="_blank" aria-label="GitHub">
                        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none"
                            stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"
                            class="feather feather-github">
                            <path
                                d="M9 19c-5 1.5-5-2.5-7-3m14 6v-3.87a3.37 3.37 0 0 0-.94-2.61c3.14-.35 6.44-1.54 6.44-7A5.44 5.44 0 0 0 20 4.77 5.07 5.07 0 0 0 19.91 1S18.73.65 16 2.48a13.38 13.38 0 0 0-7 0C6.27.65 5.09 1 5.09 1A5.07 5.07 0 0 0 5 4.77a5.44 5.44 0 0 0-1.5 3.78c0 5.42 3.3 6.61 6.44 7A3.37 3.37 0 0 0 9 18.13V22">
                            </path>
                        </svg>
                    </a>
                    <a href="https://linkedin.com/in/MariyamKhan" target="_blank" aria-label="LinkedIn">
                        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none"
                            stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"
                            class="feather feather-linkedin">
                            <path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z">
                            </path>
                            <rect x="2" y="9" width="4" height="12"></rect>
                            <circle cx="4" cy="4" r="2"></circle>
                        </svg>
                    </a>
                </div>
            </div>
        </section>
    </main>

    <footer>
        <p>Designed & Built by Mariyam Khan</p>
    </footer>

    <!-- Custom Script -->
    <script src="script.js"></script>
</body>

</html>
