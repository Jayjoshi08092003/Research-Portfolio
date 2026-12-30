# Research-Portfolio
this is for research portfolio
# Jay Joshi research portfolio

A one-page website that presents my research in AI safety and interpretability to recruiters, fellowship panels and PhD supervisors.

**Live site:** https://jayjoshi08092003.github.io

[![First screen of the website: the name Jay Joshi beside a glowing 3D model with a yellow monitor frame](preview.jpg)](https://jayjoshi08092003.github.io)

## What's on the page

| Section | What visitors see | What they can do |
| --- | --- | --- |
| **First screen** | A 3D model with a yellow monitor sliding through its layers, plus who I am and what I'm looking for | Move the mouse to turn the model, or tap to send a signal through it |
| **Detector** | Where my web-attack detector put its attention, and its recall, precision and accuracy | Point at a request field to highlight its band |
| **Research** | R-GRASP, DynAegis, the Alzheimer's MRI thesis and the anti-hallucination coding system, each with an animated picture and its status | Move over a card to tilt it |
| **Reviewing and writing** | Reviewer roles for AAAI-27, ICDSSA'27 and INCSTIC-2027, and my Medium series on transformers | Change a number in Q and watch the attention weights update |
| **Experience** | A timeline of AuraDev.IO and two machine learning internships | Open the internship code |
| **Skills** | The tools I use | Pick a project to light up the tools used in it |
| **Background** | Education, GATE 2025 result and certificates | |
| **Contact** | Email, LinkedIn, GitHub and Medium | Copy the email address |

![Four sections of the website: the detector chart, two research cards, reviewing and writing, and the skills map](sections.jpg)

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: text, styles, charts and the 3D model |
| `Jay_Joshi_CV.pdf` | The file behind the Download CV button |
| `preview.jpg`, `sections.jpg` | Screenshots used in this README |

## Put it online

The site runs on GitHub Pages, which is free.

1. Create a public repository named `jayjoshi08092003.github.io`, all in lowercase.
2. Upload every file in the table above, plus this README.
3. Open **Settings**, then **Pages**. Choose **Deploy from a branch** and pick `main`.
4. Wait up to 10 minutes, then open https://jayjoshi08092003.github.io.

## Run it on your computer

There is nothing to install or build. In this folder, run:

```bash
python3 -m http.server
```

On Windows, type `python` instead of `python3`. Then open http://localhost:8000.

If you open `index.html` directly instead, the page works but the Download CV button stays hidden, because the browser can't check that the PDF is there.

## Edit it

Everything is in `index.html`. After you commit a change, the live site updates within a few minutes.

| To change | Look for |
| --- | --- |
| Text in a section | The section's id: `detector`, `research`, `reviewing`, `experience`, `skills`, `background` or `contact` |
| Colours | The variables in `:root`, near the top |
| Skills, and the projects they belong to | The `used` list in the script |
| The CV | Upload a new PDF with the same name, `Jay_Joshi_CV.pdf` |
| The date in the footer | "Last updated" |

The bands in the detector chart are drawn to scale. If you change a percentage there, its band has to be redrawn too.

## How it's built

- **Plain HTML, CSS and JavaScript** in one file, with no framework or library.
- **The 3D model** is written directly in WebGL: 8 layers and 1,352 points on a laptop, or 800 on a phone.
- **The attention example** is calculated live in the browser as softmax(QKᵀ/√3).
- **The colours** come from viridis, the colour map used for the chart in the detector notebook.
- **The fonts** are Archivo, IBM Plex Sans and IBM Plex Mono, loaded from Google Fonts.

## What is real data and what is illustration

- **Real:** the attention percentages and the test scores. They come from the saved output of the [detector notebook](https://github.com/Jayjoshi08092003/adaptive-_firewall/blob/main/model-csic-2010.ipynb).
- **Illustration:** the 3D model, the project pictures and the numbers in the small attention example.

## Accessibility

- It works from 360-pixel phones up to laptops, with no sideways scrolling.
- Keyboard users get a skip link and a visible focus outline, and every chart value is also written as text.
- If a visitor has turned motion off on their device, the animations stay still.
- If a browser has no WebGL, the 3D model is left out and the rest of the page works as usual.

## Contact

Jay Joshi, [jayjj6272@gmail.com](mailto:jayjj6272@gmail.com), [LinkedIn](https://www.linkedin.com/in/jay-joshi-7b4961232/)
