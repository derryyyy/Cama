# Figma Landing Page

Una landing page moderna e responsive che mostra un progetto Figma tramite iframe embed.

## 🚀 Caratteristiche

- Design moderno con gradiente di sfondo
- Completamente responsive per tutti i dispositivi
- Effetti glassmorphism e animazioni
- Iframe Figma ottimizzato per occupare la maggior parte dello spazio
- Animazione di caricamento per migliorare l'UX

## 📱 Responsive Design

La pagina si adatta perfettamente a:
- Desktop (1200px+)
- Tablet (768px - 1199px)
- Mobile (320px - 767px)

## 🛠️ Tecnologie Utilizzate

- HTML5
- CSS3 (Flexbox, Grid, Animazioni)
- JavaScript Vanilla
- Figma Embed

## 🌐 Deployment su Render

Questo progetto è configurato per essere deployato su Render come sito statico.

### Setup GitHub

1. Inizializza il repository Git:
```bash
git init
git add .
git commit -m "Initial commit: Figma landing page"
```

2. Crea un nuovo repository su GitHub

3. Collega il repository locale a GitHub:
```bash
git remote add origin https://github.com/TUO_USERNAME/NOME_REPOSITORY.git
git branch -M main
git push -u origin main
```

### Deployment su Render

1. Vai su [render.com](https://render.com) e crea un account
2. Clicca su "New +" e seleziona "Static Site"
3. Connetti il tuo repository GitHub
4. Configura il deployment:
   - **Name**: `figma-landing-page` (o il nome che preferisci)
   - **Branch**: `main`
   - **Build Command**: Lascia vuoto (non necessario per siti statici)
   - **Publish Directory**: Lascia vuoto (Render userà la root)
5. Clicca "Create Static Site"

Il sito sarà disponibile su un URL come `https://figma-landing-page.onrender.com`

## 📁 Struttura del Progetto

```
├── index.html          # Pagina principale
├── .gitignore          # File da ignorare in Git
└── README.md           # Documentazione
```

## 🎨 Personalizzazione

Per modificare l'iframe Figma, aggiorna l'URL in `index.html`:

```html
<iframe 
    class="figma-iframe"
    src="NUOVO_URL_FIGMA" 
    allowfullscreen>
</iframe>
```

## 📄 Licenza

Questo progetto è open source e disponibile sotto licenza MIT.
