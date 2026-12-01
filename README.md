# 🚀 GDG OnCampus LIMU — GitHub Fundamentals Guestbook

![GDG OnCampus LIMU](https://img.shields.io/badge/GDG%20OnCampus-LIMU-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Workshop](https://img.shields.io/badge/Workshop-GitHub%20Fundamentals-238636?style=for-the-badge&logo=github&logoColor=white)
![Date](https://img.shields.io/badge/Date-Dec%202%2C%202026-FBBC05?style=for-the-badge)

Welcome to the official hands-on repository for the **GDG OnCampus — LIMU GitHub Fundamentals Workshop**!  
By the end of today's session, your name and developer profile will be merged into this codebase live on screen.

---

## ✅ Before You Start

Make sure you have completed the two prerequisites:
1. You are signed in to your **GitHub account** (and accepted the collaborator invite if added).
2. **Git** is installed and configured on your laptop:
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "you@email.com"
   ```

---

## 🛠️ Your Live Mission (Step-by-Step)

### 1. Clone the repository & enter the folder
```bash
git clone [https://github.com/Ramadan-Swedik/gdg-limu-guestbook.git](https://github.com/Ramadan-Swedik/gdg-limu-guestbook.git)
cd gdg-limu-guestbook
```

### 2. Create your own branch
Replace `your-name` with your actual name (lowercase, no spaces):
```bash
git switch -c add/your-name
```
*(Using an older Git version? Run `git checkout -b add/your-name` instead.)*

### 3. Add your attendee file
Create a **new** Markdown file inside the `attendees/` folder named `your-name.md` (for example: `attendees/ahmed-ali.md`).

**Quick terminal way:**
```bash
echo "# Your Name - Favorite Tech Stack" > attendees/your-name.md
```

**Or open `attendees/your-name.md` in VS Code and paste this template:**
```markdown
# 👋 Hi, I'm [Your Name]

- **Major / Year:** Software Engineering — Year X
- **Favorite Tech Stack:** Python, React, Flutter, etc.
- **GitHub:** [@your-username](https://github.com/your-username)
- **What I want to build next:** ...
```

### 4. Stage, commit, and push your branch
```bash
git status
git add .
git commit -m "feat: add my profile to guestbook"
git push -u origin add/your-name
```

### 5. Open a Pull Request (The Final Boss 🏆)
1. Refresh this GitHub page in your browser.
2. Click the green **Compare & pull request** button at the top.
3. Title your PR `Add [Your Name] to Guestbook` and click **Create pull request**.
4. Watch the projector as we merge your code live!

---

## ⚠️ Workshop Rules (Zero Merge Conflicts!)
- **Always create your own branch**—do not push directly to `main`.
- **Only add your own file** inside `attendees/`—do not edit `README.md` or anyone else's file.

---

*Led by **Ramadan Swedik** • Co-Lead & Developer, GDG OnCampus — LIMU (Benghazi, Libya)*
