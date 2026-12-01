<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=2b6cb0&height=200&section=header&text=Personal%20Portfolio&fontSize=50&fontColor=ffffff&fontAlignY=38&desc=Showcase%20%E2%80%A2%20Connect%20%E2%80%A2%20Grow&descAlignY=58&descSize=20&animation=fadeIn" width="100%" />

<br/>

<p>
  <img src="https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Express-4.19-000000?style=for-the-badge&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/JWT-Auth-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" />
</p>
<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" />
</p>

> A responsive, fully static personal portfolio — no backend, deploys to Cloudflare Pages.

</div>

---

## ✨ Features

- **Public Portfolio** — About, Skills, Projects, Contact; dark/light theme, animations, responsive layout
- **Projects from `frontend/projects/projects.json`** — add a project by editing that file and dropping a screenshot in `frontend/screenshots/`
- **Contact form** — sends through EmailJS if you fill `EMAILJS_CONFIG` in `frontend/js/main.js` (service ID, template ID, public key); until then it opens the visitor's email app with the message pre-filled. No backend required

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, vanilla JavaScript |
| Libraries | particles.js, typed.js, ScrollReveal, VanillaTilt, Devicon, Font Awesome |

---

## 🗂️ Project Structure

```
Portfolio/
├── frontend/
│   ├── index.html            # Public site
│   ├── css/  js/  images/
│   ├── projects/projects.json   # Project cards data
│   ├── screenshots/             # Project thumbnails (16:10)
│   └── resume.pdf
```

---

## 🚀 Run locally

```bash
cd frontend
npx http-server -p 5500
```
Visit `http://localhost:5500`.

### Adding a project
1. Add a 1200×750 screenshot (WebP preferred) to `frontend/screenshots/`.
2. Append an object to `frontend/projects/projects.json` (`title`, `description`, `techStack`, `githubUrl`, `liveUrl`, `imageUrl`, `featured`). Leave a URL as `""` to hide its button.

---

## 👤 Author

**Pranav Reddy** — [GitHub](https://github.com/pranavreddy1721) · [LinkedIn](https://linkedin.com/in/pranavreddy1721)

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=2b6cb0&height=100&section=footer" width="100%" />
</div>
