<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Professional Portfolio</title>
    <style>
        :root {
            --primary: #2c3e50;
            --accent: #3498db;
            --text: #333;
            --bg: #f4f7f6;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            line-height: 1.6;
            color: var(--text);
            background-color: var(--bg);
        }

        header {
            background: var(--primary);
            color: white;
            padding: 4rem 2rem;
            text-align: center;
        }

        .container {
            max-width: 900px;
            margin: auto;
            padding: 2rem;
        }

        .section {
            background: white;
            padding: 2rem;
            margin-bottom: 2rem;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        h2 {
            color: var(--accent);
            border-bottom: 2px solid var(--accent);
            padding-bottom: 0.5rem;
        }

        .skill-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1.5rem;
        }

        .skill-card {
            padding: 1rem;
            background: #eef2f3;
            border-radius: 4px;
            text-align: center;
            font-weight: bold;
        }

        footer {
            text-align: center;
            padding: 2rem;
            font-size: 0.9rem;
            color: #777;
        }
    </style>
</head>
<body>

    <header>
        <h1>Professional Portfolio</h1>
        <p>Specializing in Technical Analysis, Data Visualization, and Strategic Documentation</p>
    </header>

    <div class="container">
        
        <section class="section">
            <h2>About</h2>
            <p>I am a detail-oriented professional focused on bridging the gap between raw data and actionable insights. My work emphasizes clarity, accuracy, and the use of modern technical tools to streamline complex workflows.</p>
        </section>

        <section class="section">
            <h2>Expertise & Skills</h2>
            <div class="skill-grid">
                <div class="skill-card">Dynamic Excel Dashboards</div>
                <div class="skill-card">Data Visualization</div>
                <div class="skill-card">Technical Analysis</div>
                <div class="skill-card">Project Documentation</div>
                <div class="skill-card">AI-Driven Workflows</div>
                <div class="skill-card">Strategic Reporting</div>
            </div>
        </section>

        <section class="section">
            <h2>Key Projects</h2>
            <ul style="list-style: none; padding: 0;">
                <li style="margin-bottom: 1.5rem;">
                    <strong>Dynamic Analysis Systems:</strong> Developed interactive dashboards to visualize complex datasets, allowing for real-time decision-making.
                </li>
                <li>
                    <strong>Strategic Documentation Management:</strong> Lead the synthesis and organization of high-level meeting records and cluster sessions, ensuring precision and accessibility.
                </li>
            </ul>
        </section>

        <section class="section">
            <h2>Contact</h2>
            <p>Interested in collaborating on data projects or technical documentation? Let’s connect.</p>
            <p><strong>Email:</strong> your-email@example.com</p>
        </div>

    </div>

    <footer>
        &copy; 2026 | Built with a focus on precision and design.
    </footer>

</body>
</html>
