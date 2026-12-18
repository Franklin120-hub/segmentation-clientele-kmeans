# Exporter le notebook en PDF

Depuis la racine du dépôt, avec l'environnement virtuel activé et le notebook déjà exécuté (pour inclure les sorties), choisir l'une des méthodes ci-dessous. Le notebook charge `marketing_campaign.xls` depuis le répertoire courant.

## Option 1 — PDF direct avec nbconvert et Chromium

Installation des prérequis :

```bash
pip install "nbconvert[webpdf]"
playwright install chromium
```

Exporter :

```bash
jupyter nbconvert --to webpdf --allow-chromium-download \
  Projet_final_Segmentation_marketing.ipynb
```

Le fichier PDF est créé dans le répertoire courant. Sur certains Linux, Chromium peut nécessiter des bibliothèques système supplémentaires. Si le téléchargement Chromium par nbconvert est bloqué ou échoue, installer Chromium avec `playwright install chromium` puis relancer la commande sans `--allow-chromium-download`.

## Option 2 — HTML puis impression depuis un navigateur

```bash
jupyter nbconvert --to html Projet_final_Segmentation_marketing.ipynb
```

Ouvrir `Projet_final_Segmentation_marketing.html` dans Chrome, Chromium ou Firefox, puis choisir **Imprimer → Enregistrer au format PDF**. Ajuster les marges et activer l'impression des arrière-plans si souhaité.

Cette solution est une alternative si LaTeX n'est pas installé : elle ne dépend pas de `pdflatex`/XeLaTeX. C'est aussi l'option de repli la plus simple si `webpdf` ne peut pas lancer Chromium.

## Option 3 — Cellule Python : HTML puis PDF via Playwright

Prérequis :

```bash
pip install "nbconvert[webpdf]" playwright
playwright install chromium
```

Dans une cellule du notebook, exécuter le code suivant. Il crée d'abord une exportation HTML puis utilise Chromium de Playwright pour imprimer cette page en PDF.

```python
from pathlib import Path
import asyncio
from nbconvert import HTMLExporter
from nbconvert.writers import FilesWriter
from playwright.async_api import async_playwright

notebook = Path("Projet_final_Segmentation_marketing.ipynb").resolve()
html_path = notebook.with_suffix(".html")
pdf_path = notebook.with_suffix(".pdf")

# Les cellules et sorties déjà enregistrées dans le notebook sont exportées.
exporter = HTMLExporter()
body, resources = exporter.from_filename(str(notebook))
FilesWriter(build_directory=str(notebook.parent)).write(body, resources, notebook.stem + ".html")

async def html_vers_pdf():
    async with async_playwright() as p:
        navigateur = await p.chromium.launch()
        page = await navigateur.new_page()
        await page.goto(html_path.as_uri(), wait_until="networkidle")
        await page.pdf(path=str(pdf_path), format="A4", print_background=True)
        await navigateur.close()

asyncio.run(html_vers_pdf())
print(f"PDF créé : {pdf_path}")
```

Si l'environnement Jupyter possède déjà une boucle asyncio active et que `asyncio.run()` échoue, exécuter l'export dans un script Python séparé ou adapter la cellule à l'outil de gestion asyncio de l'environnement. Aucun des trois choix ne nécessite LaTeX ; la première et la troisième méthode nécessitent Chromium.
