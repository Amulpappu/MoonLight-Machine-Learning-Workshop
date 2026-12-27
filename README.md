<p align="center"><img src=".github/readme/banner.webp" width="100%" alt="Image Classifier: Your webcam names what it sees, live"></p>

A web app that recognises objects through your **webcam in real time**, using a custom image model I trained with Google Teachable Machine.

Built while learning during the **Moonlight Machine Learning Workshop** (trainer: Naveen).

## Demo

Watch **`Image Project.mp4`** in this repo to see it running live.

## How it works

The webcam feed is sent to a Teachable Machine image model every frame. The model returns the most likely class and a confidence score, which are shown live on the canvas.

## Tech Stack

[Google Teachable Machine](https://teachablemachine.withgoogle.com/) (model training) · [ml5.js](https://ml5js.org/) (`imageClassifier`) · [p5.js](https://p5js.org/) (canvas, webcam, sound) · JavaScript

<details>
<summary><b>Run it</b></summary>

1. Download or clone this repo
2. Serve the folder with any local server (browsers block webcam/mic on plain files), for example:
   ```bash
   python -m http.server 8000
   ```
3. Open **http://localhost:8000** and allow camera/microphone access
4. Click once on the page to enable sound

Or publish it free with **GitHub Pages**: *Settings → Pages → Deploy from branch → `main`*.

</details>

## What I learned

- Training a custom ML model without code using Teachable Machine
- Loading a trained model in the browser and running predictions in real time
- Turning predictions into interactive output (visuals and sound)

---

<p align="center">
  <a href="https://github.com/Amulpappu"><img src=".github/readme/more.webp" width="290" alt="More projects by Lohith"></a>
  <a href="https://lohith-portfolio-ten.vercel.app"><img src=".github/readme/portfolio.webp" width="290" alt="See my portfolio"></a>
</p>

<p align="center">Built by <b>Lohith K</b>, B.E. CSE (Cyber Security) student at Rathinam Technical Campus. <a href="https://www.linkedin.com/in/lohith-k-b1331a3a8">LinkedIn</a></p>
