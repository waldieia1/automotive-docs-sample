# Driver Assistance Systems Documentation Sample

**Live Site:** [Driver Assistance Systems Documentation Sample](https://waldieia1.github.io/automotive-docs-sample/)

A technical documentation portfolio project covering automotive driver assistance features, including sensor, radar, and camera overviews and surround-view camera systems. Built using a docs-as-code workflow to demonstrate structured authoring, static site generation, and automated deployment.

## Tech Stack & Tools
* **Static Site Generator:** MkDocs (default theme)
* **Authoring:** Markdown (`admonition`, `pymdownx.details`, `pymdownx.superfences`) & custom HTML/CSS/JS
* **CI/CD & Hosting:** GitHub Actions & GitHub Pages

## Repository Structure
```text
├── .github/workflows/           # Automated GitHub Actions deployment workflow
├── docs/
│   ├── index.md                 # Documentation home page
│   ├── sensors-radars-cameras.md # Sensor, radar, and camera overview
│   ├── surround-view-cameras.md # Surround-view camera guide
│   └── ...                      # Visual diagrams and image assets
├── mkdocs.yml                   # Site navigation and Markdown extension configuration
└── README.md                    # Project overview and local setup instructions
```

## Local Setup & Preview
To run this documentation site locally:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/waldieia1/automotive-docs-sample.git
   cd automotive-docs-sample
   ```

2. **Install MkDocs and Markdown extensions:**
   ```bash
   pip install mkdocs pymdown-extensions
   ```

3. **Start the local server:**
   ```bash
   mkdocs serve
   ```
   Open `http://127.0.0.1:8000` in your browser to preview changes in real time.

## Deployment
This repository uses **GitHub Actions** for continuous deployment. Any commit pushed or merged to the `main` branch automatically builds the static site and deploys it to the `gh-pages` branch, updating the live GitHub Pages site.

## Author
**[Ian Waldie]**  
Technical Writer | [www.linkedin.com/in/ianwaldie]



