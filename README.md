Dharani | Portfolio

MCA student aiming for Software Developer and Data Engineer roles

I turn data into clear answers and ideas into working apps, one project at a time.

Live Site LinkedIn GitHub

Show Image Show Image Show Image Show Image

🌐 Live Demo

👉portfolio: https://portfolio-gold-five-49.vercel.app

📖 About This Project

This is my personal portfolio website. It introduces who I am, what I know, what I am building next, and how to reach me. I built it as a single-page static site and deployed it with a Git-based workflow, so every change I push to GitHub goes live automatically.

I am an MCA student who enjoys building web apps and working with data. I am looking for internships and entry-level roles where I can learn from a team and ship real work.

✨ Features
🎨 Glassmorphism design with frosted glass cards and an animated neon gradient background
⌨️ Typing headline animation in the hero section
🧊 3D tilt effect on cards (desktop, with pointer hover)
📱 Fully responsive layout for mobile, tablet and desktop
🧭 Smooth-scroll navigation with a scroll progress bar
🌀 Reveal-on-scroll animations for sections
✉️ Working contact form that delivers messages straight to my inbox (no email app needed)
♿ Focus outlines and semantic HTML for better accessibility
🧱 Sections
Section	What it shows
Home	Introduction and call-to-action buttons
About	Short bio, education and career goals
Skills	Languages, frameworks and tools
Services	Web development, data and databases
Projects	Planned projects (links added as each is built)
Contact	Social links and the contact form
🛠️ Tech Stack
Area	Tools
Markup and style	HTML5, CSS3 (custom properties, grid, flexbox, backdrop-filter)
Logic	Vanilla JavaScript (IntersectionObserver, Fetch API)
Fonts	Google Fonts (Bricolage Grotesque, Figtree)
Contact form	Web3Forms API
Hosting and CI/CD	Vercel, auto-deploys from the main branch
Version control	Git and GitHub
📬 How the Contact Form Works

The site is static, so it has no server of its own. The form sends the visitor's message to the Web3Forms API, which emails it to me.

Visitor fills form  →  JavaScript fetch() POST  →  Web3Forms API  →  My Gmail inbox

Earlier I used a mailto: link, but it only works if the visitor has an email app set up. Switching to an API made the form work on every device.

🚀 Run It Locally

No build step is needed.

bash
# 1. Clone the repository
git clone https://github.com/dharanidhara448-star/Portfolio.git

# 2. Open the folder
cd Portfolio

# 3. Open index.html in your browser

To make the contact form work on your own copy, get a free access key from web3forms.com and replace the key inside the fetch() call in index.html.

📂 Project Structure
Portfolio/
├── index.html    # The whole site: markup, styles and scripts
└── README.md     # You are here
🎯 What I Learned
Deploying a site with GitHub + Vercel, including how a one-letter file name mistake (Index.html.html) causes a 404
Debugging with deployment logs and commit history
Connecting a static site to a third-party REST API using fetch()
Handling loading, success and error states in a form
Keeping secrets and keys in mind when building front-end only apps
🗺️ Roadmap
[ ] Student marks dashboard (Python, SQL, Jupyter Notebook): store marks in a SQL database, analyse with Python and show charts
[ ] Expense tracker (React, JavaScript): add income and expenses and see a monthly summary
[ ] CSV to SQL data pipeline (Python, SQL): read raw CSV files, clean the data and load it into a database
[ ] Add project cards with live links and GitHub repos
[ ] Add a downloadable resume
[ ] Add a custom domain
🎓 Education
MCA, NPR College of Engineering and Technology, Natham
B.Com (CA), The American College, Madurai
🤝 Let's Connect

I would love to hear about internships, entry-level roles or project ideas.

📧 Email: dharanidhara448@gmail.com
💼 LinkedIn: linkedin.com/in/dharanidhara05
🐙 GitHub: dharanidhara448-star
🌐 Portfolio: portfolio-gold-five-49.vercel.app

⭐ If you like this portfolio, a star on the repo means a lot!

© Dharani
