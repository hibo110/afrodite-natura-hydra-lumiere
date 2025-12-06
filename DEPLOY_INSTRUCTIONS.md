# GUIDA COMPLETA: DEPLOY SU GITHUB PAGES

Ti guiderò passo-passo per creare il repository GitHub e deployare la landing page.

---

## **⚠️ IMPORTANTE: HTML STATICO vs JEKYLL**

### **Il tuo sito usa HTML statico (NON Jekyll)**

Il tuo sito **Hydra-Lumière** è già configurato come **sito HTML statico puro**, che è perfetto per:

- ✅ Landing page singola con contenuto fisso
- ✅ Massima velocità di caricamento
- ✅ Nessuna dipendenza o build process
- ✅ Facile manutenzione e modifica diretta dell'HTML

**Non hai bisogno di Jekyll** per questo progetto. GitHub Pages supporta nativamente sia:
- **Siti HTML statici** (come il tuo) - funzionano immediatamente
- **Siti Jekyll** - richiedono configurazione aggiuntiva (`_config.yml`, `_posts/`, etc.)

### **Quando considerare Jekyll?**

Considera Jekyll solo se in futuro vorrai:
- Blog con post multipli
- Template riutilizzabili per più pagine
- Sistema di categorie/tag automatico
- Generazione automatica di navigazione

**Per ora, il tuo HTML statico è la scelta migliore!** 🚀

---

## **STEP 1: PREPARAZIONE LOCALE**

### **1.1 Crea la cartella del progetto sul tuo computer**

```bash
# Apri Terminal/Prompt dei comandi
mkdir afrodite-natura-hydra-lumiere

cd afrodite-natura-hydra-lumiere
```

### **1.2 Crea i file di base**

Crea i seguenti file nella cartella (puoi usare VS Code, Notepad++, o un editor di testo):

#### **File 1: `index.html`** (la landing page)

Copia il codice HTML completo che ho fornito sopra e incollalo in questo file. Salva come `index.html`.

#### **File 2: `README.md`** (documentazione repository)

Il file README.md è già presente nel progetto.

#### **File 3: `.gitignore`**

Il file `.gitignore` è già presente e configurato correttamente.

---

## **STEP 2: INIZIALIZZA REPOSITORY GIT LOCALE**

### **2.1 Apri Terminal nella cartella del progetto**

```bash
cd afrodite-natura-hydra-lumiere
```

### **2.2 Inizializza Git**

```bash
git init
```

Output atteso:

```
Initialized empty Git repository in /Users/tuonome/afrodite-natura-hydra-lumiere/.git/
```

### **2.3 Aggiungi i file**

```bash
git add .
```

### **2.4 Crea il primo commit**

```bash
git commit -m "Initial commit: Hydra-Lumière landing page + documentation hub"
```

---

## **STEP 3: CREA REPOSITORY SU GITHUB**

### **3.1 Vai su GitHub e accedi**

1. Apri [https://github.com](https://github.com)
2. Accedi con il tuo account (o crea uno se non lo hai)

### **3.2 Crea nuovo repository**

1. **Clicca** il pulsante **`+`** (alto a destra) → **`New repository`**

   ![Screenshot: GitHub New Repository](https://imgur.com/image.png)

2. **Compila il form:**

| Campo | Valore |
|-------|--------|
| **Repository name** | `afrodite-natura-hydra-lumiere` |
| **Description** | `Hydra-Lumière Sérum Réparateur Nuit – Landing Page & Documentation Hub` |
| **Public / Private** | 🔴 **Public** (necessario per GitHub Pages) |
| **Add README.md** | ☐ Deseleziona (abbiamo già creato il nostro) |
| **.gitignore** | Seleziona "None" |
| **License** | Seleziona "MIT License" (opzionale) |

3. **Clicca** `Create repository`

### **3.3 Copia l'URL repository**

Vedrai una schermata con un URL simile:

```
https://github.com/tuousername/afrodite-natura-hydra-lumiere.git
```

Copia questo URL (lo userai nel prossimo step).

---

## **STEP 4: CONNETTI REPO LOCALE A GITHUB**

### **4.1 Nel tuo Terminal, aggiungi il remote**

```bash
git remote add origin https://github.com/tuousername/afrodite-natura-hydra-lumiere.git
```

**Sostituisci:**

- `tuousername` con il tuo username GitHub

### **4.2 Rinomina il branch principale a "main" (se necessario)**

```bash
git branch -M main
```

### **4.3 Fai il push al repository**

```bash
git push -u origin main
```

Output atteso:

```
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Writing objects: 100% (3/3), 2.50 KiB | 2.50 MiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/tuousername/afrodite-natura-hydra-lumiere.git
 * [new branch]      main -> main
 branch 'main' set to track 'origin/main'.
```

✅ **Perfetto!** I tuoi file sono ora su GitHub.

---

## **STEP 5: ABILITA GITHUB PAGES**

### **5.1 Vai nelle impostazioni del repository**

1. Su GitHub, apri il tuo repository
2. Clicca su **`Settings`** (tab in alto a destra)
3. Nel menu a sinistra, scorri fino a trovare **`Pages`**

### **5.2 Configura GitHub Pages**

| Campo | Valore |
|-------|--------|
| **Source** | Deploy from a branch |
| **Branch** | Seleziona `main` |
| **Folder** | `/ (root)` |

3. **Clicca** `Save`

GitHub Pages comincerà a deployare automaticamente in pochi secondi.

### **5.3 Attendi il deployment**

Vedrai una notifica:

```
Your site is live at https://tuousername.github.io/afrodite-natura-hydra-lumiere/
```

---

## **STEP 6: VERIFICA IL SITO**

Apri il browser e visita:

```
https://tuousername.github.io/afrodite-natura-hydra-lumiere/
```

Dovresti vedere la landing page completa con:

- ✅ Hero section
- ✅ Product showcase
- ✅ Documentation tabs
- ✅ FAQ accordions
- ✅ Download buttons
- ✅ Footer

---

## **STEP 7 (OPZIONALE): CUSTOM DOMAIN**

Se hai un dominio Afrodite Natura (es. `hydra-lumiere.afrodite-natura.it`):

### **7.1 Configura il DNS**

1. Nel tuo registrar DNS (GoDaddy, NameCheap, etc.), aggiungi un **CNAME record:**

```
Host: hydra-lumiere
Points to: tuousername.github.io
```

2. Oppure, se usi il dominio apex (`afrodite-natura.it`), aggiungi **A records:**

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

### **7.2 Configura GitHub Pages con il custom domain**

1. In **Settings → Pages**
2. In "Custom domain", inserisci: `hydra-lumiere.afrodite-natura.it`
3. Clicca `Save`
4. Attendi che GitHub verifica il dominio (5-10 minuti)

✅ Il sito sarà accessibile a:

```
https://hydra-lumiere.afrodite-natura.it/
```

---

## **STEP 8: AGGIORNA I DOCUMENTI PDF**

### **Opzione A: Links a Google Drive / Dropbox**

Se i PDF sono già online, modifica l'`index.html` nei `<a href>`:

```html
<!-- Prima -->
<a href="./docs/PIF_UNICO_Carbomer_Xanthan_REV1.pdf" class="doc-link" download>📥 Scarica PDF</a>

<!-- Dopo -->
<a href="https://drive.google.com/uc?export=download&id=YOUR_FILE_ID" class="doc-link" target="_blank">📥 Scarica PDF</a>
```

### **Opzione B: Caricare i PDF su GitHub (max 100 MB per file)**

1. Crea una cartella `docs/` nel tuo repository:

```bash
mkdir docs
```

2. Carica i PDF nella cartella:

```bash
git add docs/
git commit -m "Add PDF documentation files"
git push
```

3. I link funzioneranno automaticamente:

```html
<a href="./docs/PIF_UNICO_Carbomer_Xanthan_REV1.pdf" class="doc-link" download>📥 Scarica PDF</a>
```

### **Opzione C: Soluzione Ibrida (Consigliata)**

- **Documenti pubblici** (marketing, sintesi) → GitHub `/docs`
- **Documenti confidenziali** (PIF completo, CPSR) → Google Drive con link protetto
- **Link interno** al landing page per accesso controllato

---

## **STEP 8.5: AGGIUNGERE ALTRE PAGINE HTML (OPZIONALE)**

Se in futuro vuoi aggiungere altre pagine al tuo sito (es. `contatti.html`, `storia.html`), puoi farlo facilmente **senza Jekyll**:

### **Metodo 1: Aggiungi file HTML semplici**

1. Crea un nuovo file HTML nella root (es. `contatti.html`)
2. Copia la struttura base da `index.html` e modifica il contenuto
3. Aggiungi link nella navbar di `index.html`:

```html
<li><a href="./contatti.html">Contatti</a></li>
```

4. Commit e push:

```bash
git add contatti.html index.html
git commit -m "Add contacts page"
git push
```

### **Metodo 2: Se vuoi usare Jekyll in futuro**

Se in futuro decidi di passare a Jekyll per gestire molte pagine/blog, puoi:
1. Aggiungere `_config.yml` nella root
2. Creare directory `_posts/` per i post del blog
3. Convertire `index.html` in `index.md` con frontmatter YAML

**Ma per ora, HTML statico è perfetto!** ✨

---

## **STEP 9: MANTIENI IL REPOSITORY AGGIORNATO**

### **9.1 Ogni volta che apporti modifiche:**

```bash
# 1. Apporta cambiamenti al file (es. index.html)

# 2. Aggiungi i cambiamenti
git add .

# 3. Crea un commit
git commit -m "Update: [descrizione del cambiamento]"

# 4. Fai il push
git push origin main
```

### **9.2 Esempi di commit messages:**

```bash
git commit -m "Update: Fix pH messaging 5.4 → 4.2–4.5"
git commit -m "Add: Clinical data tables to metrics section"
git commit -m "Update: CSRD language harmonization"
git commit -m "Add: PDF files to docs folder"
git commit -m "Fix: Accordion functionality on mobile"
```

---

## **STEP 10: CONDIVIDI IL SITO**

### **Link pubblico da condividere:**

```
Audit Team:        https://tuousername.github.io/afrodite-natura-hydra-lumiere/#audit
Investitori:       https://tuousername.github.io/afrodite-natura-hydra-lumiere/#download
Partner Industriali: https://tuousername.github.io/afrodite-natura-hydra-lumiere/#documentation
Marketing:         https://tuousername.github.io/afrodite-natura-hydra-lumiere/#product
```

### **QR Code (per print/email)**

Usa un generatore QR (es. https://qr-code-generator.com/):

```
Url: https://tuousername.github.io/afrodite-natura-hydra-lumiere/
```

Stampa il QR code nelle comunicazioni ufficiali per un accesso rapido.

---

## **TROUBLESHOOTING**

### **Problema: "404 - Page not found"**

**Soluzione:**

- Verifica che il file sia nominato `index.html` (sensibile a maiuscole)
- Attendi 2-3 minuti dal push (GitHub Pages ha un lag di deployment)
- Svuota la cache del browser (Ctrl+Shift+Delete)

### **Problema: "CNAME error" con custom domain**

**Soluzione:**

- Verifica il DNS record nel tuo registrar (può impiegare fino a 48 ore)
- Assicurati che il CNAME punti a `tuousername.github.io` (con il punto)

### **Problema: File CSS non carica**

**Soluzione:**

- Ho incluso tutto il CSS **inline** nell'HTML, quindi non ci dovrebbero essere problemi
- Se usi risorse esterne, verifica il percorso relativo

### **Problema: Immagini non si visualizzano**

**Soluzione:**

- Le immagini nel landing page usano URL diretti (genspark.ai)
- Se le vuoi hosted su GitHub, scaricale e caricale in `/images/`:

```bash
mkdir images

# Incolla le immagini qui
git add images/
git commit -m "Add product images"
git push
```

Poi modifica l'HTML:

```html
<!-- Prima -->
<img src="https://www.genspark.ai/api/files/s/Q1XaXAR8" alt="...">

<!-- Dopo -->
<img src="./images/hydra-lumiere-serum.jpg" alt="...">
```

### **Problema: GitHub Pages cerca di processare con Jekyll (non necessario)**

**Soluzione:**

Se GitHub Pages tenta di processare il tuo sito con Jekyll (cosa non necessaria per HTML statico), puoi disabilitare Jekyll creando un file `.nojekyll` nella root:

```bash
# Crea file .nojekyll nella root del repository
touch .nojekyll

git add .nojekyll
git commit -m "Disable Jekyll processing for static HTML site"
git push
```

**Nota:** In realtà, GitHub Pages riconosce automaticamente i siti HTML statici, quindi questo file è opzionale. Ma se noti problemi di rendering, aggiungilo per sicurezza.

---

## **STEP 11: ANALYTICS (OPZIONALE)**

Aggiungi Google Analytics per tracciare i visitatori:

### **11.1 Registrati su Google Analytics**

1. Vai a [https://analytics.google.com](https://analytics.google.com)
2. Crea una proprietà: "Hydra-Lumière Landing Page"
3. Copia il **GA Measurement ID** (formato: `G-XXXXXXXXXX`)

### **11.2 Aggiungi il tracking code all'HTML**

Prima della chiusura tag `</head>`, aggiungi:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

Sostituisci `G-XXXXXXXXXX` con il tuo ID.

---

## **STEP 12: CONDIVIDI IL REPOSITORY (OPTIONAL)**

Se vuoi che il team Afrodite Natura possa contribuire:

### **12.1 Aggiungi collaboratori**

1. **Settings** → **Collaborators**
2. Clicca **Add people**
3. Inserisci username GitHub / email dei team members
4. Seleziona il permesso (**Write** per editing, **Maintain** per responsabili)

---

## **✅ CHECKLIST FINALE**

Verifica che tutto sia configurato:

- [ ] Repository creato su GitHub: `afrodite-natura-hydra-lumiere`
- [ ] File `index.html`, `README.md`, `.gitignore` pushati
- [ ] GitHub Pages abilitato (Settings → Pages)
- [ ] Sito accessible a `https://tuousername.github.io/afrodite-natura-hydra-lumiere/`
- [ ] Landing page carica correttamente (hero, tabs, documentazione)
- [ ] Link download PDF funzionano (o reindirizzano a Google Drive)
- [ ] Mobile responsive testato
- [ ] Custom domain configurato (opzionale)
- [ ] Analytics setup (opzionale)
- [ ] README.md visibile nel repository

---

## **📊 STRUTTURA REPOSITORY FINALE**

```
afrodite-natura-hydra-lumiere/
├── index.html                          # Landing page principale
├── README.md                           # Documentazione repository
├── .gitignore                          # File da ignorare
├── .nojekyll                           # (Opzionale) Disabilita Jekyll per HTML statico
├── DEPLOY_INSTRUCTIONS.md              # Questa guida
├── docs/                               # (Opzionale) PDF files
│   ├── PIF_UNICO_Carbomer_Xanthan_REV1.pdf
│   ├── Hydra-Lumiere_Rapporto_Esperti_Esterni_PIF_Audit.pdf
│   ├── Hydra-Lumiere_Report_Esecutivo_REV1.pdf
│   └── ... (altri 10 PDF)
└── images/                             # (Opzionale) Product images
    ├── hydra-lumiere-serum.jpg
    ├── packaging-main.jpg
    └── logo-afrodite-natura.png
```

**Nota:** Il file `.nojekyll` è opzionale. GitHub Pages riconosce automaticamente i siti HTML statici, ma puoi aggiungerlo per sicurezza se noti problemi.

---

## **🎯 RISULTATO FINALE**

Una landing page **professionale, audit-ready e SEO-optimized** accessibile da:

### **URL Principale**

```
https://tuousername.github.io/afrodite-natura-hydra-lumiere/
```

### **URL Personalizzato (con custom domain)**

```
https://hydra-lumiere.afrodite-natura.it/
```

**Accessibile 24/7** con hosting **gratuito, affidabile e scalabile**.

---

## **DOMANDE O PROBLEMI?**

Se hai difficoltà durante il setup, contattami o rileggi questi section:

1. **Git non riconosciuto?** → Installa [Git](https://git-scm.com/)
2. **Account GitHub?** → Registrati su [github.com](https://github.com)
3. **Terminal comandi?** → Usa PowerShell (Windows), Terminal (Mac), o bash (Linux)

**Buon deployment! 🚀**

