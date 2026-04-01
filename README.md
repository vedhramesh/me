# Vedh — Photography Portfolio

A clean, minimal photography portfolio site built for GitHub Pages.

---

## 📁 File Structure

```
portfolio/
├── index.html       ← Main page (name, bio, gallery grid)
├── photo.html       ← Individual photo detail page
├── style.css        ← All styles
├── photos/          ← Your photo folder (create this)
│   ├── photo-01.jpg
│   ├── photo-02.jpg
│   ├── ...
│   └── photo-13.jpg
└── README.md
```

---

## 🚀 Setup Instructions

### 1. Add Your Photos

Create a `photos/` folder and add your 13 images named exactly:

| File | Type |
|---|---|
| `photo-01.jpg` | Landscape |
| `photo-02.jpg` | Portrait |
| `photo-03.jpg` | Portrait |
| `photo-04.jpg` | Landscape |
| `photo-05.jpg` | Portrait |
| `photo-06.jpg` | Landscape |
| `photo-07.jpg` | Landscape |
| `photo-08.jpg` | Square |
| `photo-09.jpg` | Landscape |
| `photo-10.jpg` | Portrait |
| `photo-11.jpg` | Landscape |
| `photo-12.jpg` | Portrait |
| `photo-13.jpg` | Landscape (full-width) |

Photos can be `.jpg`, `.jpeg`, `.png`, or `.webp` — just update the `src` paths in both HTML files if using a different format.

---

### 2. Update Your Links

In **both** `index.html` and `photo.html`, find and replace:

```
https://www.linkedin.com/in/yourprofile  →  your actual LinkedIn URL
https://www.youtube.com/@yourchannel     →  your actual YouTube URL
```

---

### 3. Add Your Photo Blurbs

Open `photo.html` and find the `photos` object in the `<script>` tag. Fill in the `blurb` text for each photo:

```js
const photos = {
  1:  { src: "photos/photo-01.jpg", blurb: "Your story about this photo..." },
  2:  { src: "photos/photo-02.jpg", blurb: "Your story about this photo..." },
  // ...
};
```

---

### 4. Deploy to GitHub Pages

1. Create a new GitHub repository (e.g., `yourusername.github.io` for a personal site, or any name for a project site)
2. Push all files to the `main` branch:

```bash
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/yourusername/your-repo.git
git push -u origin main
```

3. Go to your repo on GitHub → **Settings** → **Pages**
4. Under "Source", select **Deploy from a branch** → `main` → `/ (root)`
5. Click Save — your site will be live at `https://yourusername.github.io/your-repo/`

> If your repo is named exactly `yourusername.github.io`, it will be live at `https://yourusername.github.io`

---

## 🎨 Customization

- **Fonts**: Edit the Google Fonts import in both HTML files
- **Colors**: All colors are CSS variables at the top of `style.css` — change `--accent`, `--bg`, `--text`, etc.
- **Name**: Change "Vedh" in `index.html` inside `.hero-name`
- **Bio**: Edit the `<p class="hero-bio">` paragraph in `index.html`
