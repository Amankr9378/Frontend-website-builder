# 🧱 Website Builder (React + TypeScript + Vite)

A simple **Website Builder tool** that allows users to create, edit, and preview multi-page websites in real time — with local saving and one-click export.

🌐 **Live Demo:** [https://frontend-website-builder-two.vercel.app/builder](https://frontend-website-builder-two.vercel.app/builder)

---

## 🚀 Run Instructions

### 1️⃣ Clone the repository
```bash
git clone https://github.com/Amankr9378/Frontend-website-builder.git
cd <Frontend-website-builder>
2️⃣ Install dependencies
npm install

3️⃣ Start the development server
npm run dev

4️⃣ Build for production
npm run build

5️⃣ Preview the production build (optional)
npm run preview
💾 LocalStorage Schema

Each project is stored locally with a unique key format:
project_<timestamp>

Example:

{
  "id": "project_1731200923",
  "name": "My Website",
  "theme": "light",
  "pages": [
    {
      "id": "home",
      "sections": [
        {
          "type": "HeadingSection",
          "content": "Welcome to my site!"
        },
        {
          "type": "ParagraphSection",
          "content": "This is a sample paragraph section."
        }
      ]
    }
  ]
}


📌 Notes:

Automatically saved on every change

Supports multiple projects

Fully restorable via “Load Project” option

📦 Export Format

When you export your project, it generates a .zip file containing:

/index.html
/style.css
/project.json

Example project.json
{
  "name": "My Portfolio",
  "theme": "dark",
  "pages": [
    {
      "id": "home",
      "sections": [
        { "type": "HeadingSection", "content": "Welcome!" },
        { "type": "ParagraphSection", "content": "Built with React + Vite" }
      ]
    }
  ]
}

🔐 .env.example

If you plan to use environment variables in the future (like API keys or endpoints), add them here:

# Example environment variables
# VITE_API_URL=https://api.example.com


Currently, this project does not require any environment variables.

✨ Features

✅ Create and edit sections (Heading, Paragraph, Image, Button, etc.)
✅ Drag & drop section reordering
✅ Live theme switching (Light / Dark)
✅ Auto-save projects to LocalStorage
✅ Load and manage multiple projects
✅ Export project as .zip (static HTML/CSS/JSON)
✅ Real-time preview

Acknowledgments
Special thanks to:

React & Vite community for excellent documentation

Tailwind CSS for clean UI workflow

JSZip for simplifying export functionality
