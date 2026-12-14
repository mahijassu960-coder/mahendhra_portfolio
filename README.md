# M. Mahendra — Personal Portfolio Website

A modern, responsive personal portfolio website built exclusively with **HTML5** and **CSS3** for **M. Mahendra**, a B.Tech Artificial Intelligence and Machine Learning student and Aspiring AI/ML Engineer.

## Features

- **Pure HTML5 & CSS3**: Built with semantic HTML5 and modern CSS3 animations, glassmorphism, and responsive layouts—with zero external scripting.
- **Premium Dark Theme**: Deep obsidian surfaces paired with electric blue and purple gradients.
- **Responsive Design**: Adapts seamlessly across desktop, tablet, and mobile viewports, including a CSS-only mobile navigation menu.
- **Smooth Animations**: Keyframe entrance transitions, floating ambient glows, hover elevation, and `prefers-reduced-motion` support.

## Folder Structure

```text
mahendhra_portfolio/
├── index.html                    # Main semantic HTML5 structure
├── style.css                     # Dark theme & responsive CSS3 styling
├── README.md                     # Documentation, preview, and deployment guide
└── assets/
    ├── profile-placeholder.svg   # Profile portrait placeholder
    └── M_Mahendra_Resume.pdf     # Resume PDF placeholder
```

## Included Sections

1. **Home** — Introduction (`Hello, I'm M. Mahendra`, `Aspiring AI/ML Engineer`), profile portrait, and quick actions.
2. **About Me** — Academic focus in B.Tech AI & ML and core engineering interests.
3. **Projects** — AI Resume Analyzer, Portfolio Website, Student Management System, and Weather Application.
4. **Education** — B.Tech in Artificial Intelligence & Machine Learning timeline and coursework.
5. **Contact** — Direct links for Email, GitHub, LinkedIn, and Instagram.

## Customizing Your Details

Before publishing, replace the placeholder assets and profile URLs in `index.html`:

- **Profile Photo**: Replace `assets/profile-placeholder.svg` with your own photo (for example `assets/profile.jpg`) and update the `src` attribute in `index.html`.
- **Resume**: Replace `assets/M_Mahendra_Resume.pdf` with your actual PDF resume.
- **Links & Email**: Update `mailto:mahendra.aiml@example.com`, GitHub (`mahendra-aiml`), LinkedIn, and Instagram links inside `index.html`.

## How to Preview Locally

1. **Open Directly in a Browser**:
   - Navigate to the `mahendhra_portfolio` folder.
   - Double-click `index.html` to open it in Chrome, Edge, Firefox, or Safari.
2. **Using VS Code Live Server** (recommended for live reload while editing):
   - Open the `mahendhra_portfolio` folder in Visual Studio Code.
   - Install the **Live Server** extension by Ritwick Dey.
   - Right-click `index.html` and select **Open with Live Server**.

## How to Deploy for Free on GitHub Pages

1. Create a free account (or sign in) at [github.com](https://github.com).
2. Click **New** to create a public repository (e.g., `portfolio` or `<your-username>.github.io`).
3. Upload `index.html`, `style.css`, `README.md`, and the `assets/` folder (or push them using Git):
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio website"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo-name>.git
   git push -u origin main
   ```
4. Open your repository on GitHub and go to **Settings** → **Pages**.
5. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
6. Select the `main` branch and `/ (root)` folder, then click **Save**.
7. Wait 1–2 minutes and refresh the **Pages** settings page—your live site URL (`https://<your-username>.github.io/<your-repo-name>/`) will appear at the top.
