Welcome to the Age-Calculator wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Chronos Age Calculator | Modern Age Calculation Platform</title>
    <meta name="description" content="Experience the next generation of age calculation with Chronos. Get precise age results with beautiful visualizations and detailed time breakdowns.">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        :root {
            --primary: #6366f1;
            --secondary: #4f46e5;
            --accent: #8b5cf6;
            --background: #ffffff;
            --text: #0f172a;
            --glass: rgba(255, 255, 255, 0.1);
        }

        [data-theme="dark"] {
            --background: #0f172a;
            --text: #f8fafc;
            --glass: rgba(15, 23, 42, 0.3);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }

        body {
            background: radial-gradient(circle at top right, #6366f1 0%, #8b5cf6 100%);
            color: var(--text);
            font-family: 'Inter', sans-serif;
            min-height: 100vh;
        }

        .glass-panel {
            background: var(--glass);
            backdrop-filter: blur(16px);
            border-radius: 24px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
        }

        .navbar {
            padding: 1.5rem 2rem;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .hero {
            padding: 8rem 2rem;
            text-align: center;
        }

        .calculator-card {
            max-width: 640px;
            margin: 0 auto;
            padding: 3rem;
        }

        .date-input {
            position: relative;
            max-width: 400px;
            margin: 0 auto;
        }

        .date-input-field {
            width: 100%;
            padding: 1.25rem;
            border: 2px solid var(--accent);
            border-radius: 12px;
            background: rgba(255, 255, 255, 0.1);
            color: var(--text);
            font-size: 1.1rem;
            backdrop-filter: blur(4px);
        }

        .preview-results {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 1.5rem;
            margin-top: 3rem;
        }

        .preview-card {
            padding: 1.5rem;
            border-radius: 16px;
            background: var(--glass);
            text-align: center;
            cursor: pointer;
            transition: transform 0.3s ease;
        }

        .preview-card:hover {
            transform: translateY(-8px);
        }

        .features {
            padding: 6rem 2rem;
        }

        .feature-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .feature-card {
            padding: 2rem;
            border-radius: 16px;
            background: var(--glass);
            position: relative;
            overflow: hidden;
        }

        .feature-card::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: linear-gradient(45deg, transparent, var(--accent), transparent);
            animation: rotate 4s linear infinite;
        }

        @keyframes rotate {
            100% { transform: rotate(360deg); }
        }

        @media (max-width: 768px) {
            .preview-results {
                grid-template-columns: 1fr 1fr;
            }

            .calculator-card {
                padding: 2rem;
            }
        }
    </style>
</head>
<body>
    <nav class="navbar glass-panel">
        <div class="flex justify-between items-center">
            <div class="text-xl font-bold">Chronos</div>
            <div class="space-x-6">
                <a href="#features" class="hover:text-accent">Features</a>
                <a href="#about" class="hover:text-accent">About</a>
                <button class="theme-toggle">🌓</button>
            </div>
        </div>
    </nav>

    <section class="hero">
        <div class="calculator-card glass-panel">
            <h1 class="text-4xl font-bold mb-4">Discover Your Digital Age</h1>
            <p class="text-lg opacity-90 mb-8">Precision age calculation meets modern design</p>
            
            <div class="date-input">
                <input type="date" class="date-input-field" id="birthdate">
                <div class="preview-results">
                    <div class="preview-card">
                        <div class="text-sm opacity-75">Years</div>
                        <div class="text-2xl font-bold" id="preview-years">0</div>
                    </div>
                    <div class="preview-card">
                        <div class="text-sm opacity-75">Months</div>
                        <div class="text-2xl font-bold" id="preview-months">0</div>
                    </div>
                    <div class="preview-card">
                        <div class="text-sm opacity-75">Days</div>
                        <div class="text-2xl font-bold" id="preview-days">0</div>
                    </div>
                    <div class="preview-card">
                        <div class="text-sm opacity-75">Hours</div>
                        <div class="text-2xl font-bold" id="preview-hours">0</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section class="features" id="features">
        <div class="feature-grid">
            <div class="feature-card glass-panel">
                <div class="relative z-10">
                    <h3 class="text-xl font-bold mb-2">Real-time Calculation</h3>
                    <p class="opacity-90">Watch your age update as you select dates</p>
                </div>
            </div>
            <div class="feature-card glass-panel">
                <div class="relative z-10">
                    <h3 class="text-xl font-bold mb-2">Multi-format Export</h3>
                    <p class="opacity-90">Save results as PDF, CSV, or image</p>
                </div>
            </div>
            <div class="feature-card glass-panel">
                <div class="relative z-10">
                    <h3 class="text-xl font-bold mb-2">API Access</h3>
                    <p class="opacity-90">Integrate our calculator into your apps</p>
                </div>
            </div>
        </div>
    </section>

    <script>
        // Real-time Age Preview
        const birthdateInput = document.getElementById('birthdate');
        birthdateInput.max = new Date().toISOString().split('T')[0];
        
        birthdateInput.addEventListener('input', () => {
            const birthDate = new Date(birthdateInput.value);
            const now = new Date();
            
            if (birthDate > now) return;

            const diff = now - birthDate;
            const years = diff / (1000 * 60 * 60 * 24 * 365.25);
            const months = years * 12;
            const days = diff / (1000 * 60 * 60 * 24);
            const hours = days * 24;

            document.getElementById('preview-years').textContent = Math.floor(years);
            document.getElementById('preview-months').textContent = Math.floor(months);
            document.getElementById('preview-days').textContent = Math.floor(days);
            document.getElementById('preview-hours').textContent = Math.floor(hours);
        });

        // Theme Toggle
        document.querySelector('.theme-toggle').addEventListener('click', () => {
            document.body.setAttribute('data-theme',
                document.body.getAttribute('data-theme') === 'dark' ? 'light' : 'dark'
            );
        });
    </script>
</body>
</html>