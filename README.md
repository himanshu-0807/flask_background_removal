# 🖼️ AI Image Background Removal API

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Framework-Flask-black?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![rembg](https://img.shields.io/badge/AI%20Model-U--2--Net%20(rembg)-orange)](https://github.com/danielgatis/rembg)
[![Pillow](https://img.shields.io/badge/Image%20Processing-Pillow%20(PIL)-green)](https://python-pillow.org/)
[![Vercel](https://img.shields.io/badge/Deployment-Vercel%20Serverless-black?logo=vercel&logoColor=white)](https://vercel.com/)

A small REST API that takes a photo, removes its background with a deep-learning segmentation model (**U-2-Net**, via the `rembg` library) and returns the subject on a clean white background as a PNG. It is built with **Flask** and **Pillow**, and the whole pipeline runs in memory.

---

## 🌟 Why this project

Cutting a product or a person out of a photo by hand in a photo editor is slow and does not scale to a catalogue of hundreds of images. This service does it with one HTTP call:

1. A client uploads an image as `multipart/form-data`.
2. A pre-trained **U-2-Net** salient-object-detection network finds the foreground subject and produces an alpha mask.
3. The cut-out subject is composited onto a white canvas, which suits e-commerce product listings and ID-style photos.
4. The result is streamed back as `output.png`; nothing is written to disk.

---

## 🧠 How it works

All of the logic lives in [`app.py`](app.py) (68 lines):

| Step | Code | What happens |
| :--- | :--- | :--- |
| 1 | `request.files['file']` | Flask reads the uploaded file. If the `file` field is missing or empty, it returns **400** with a JSON error. |
| 2 | `file.read()` | The image is read into memory as raw bytes. |
| 3 | `rembg.remove(input_image)` | `rembg` runs the U-2-Net model (ONNX Runtime) and returns a PNG whose background pixels are fully transparent. |
| 4 | `Image.open(...).convert("RGBA")` | Pillow opens the cut-out as an RGBA image so the alpha channel is available. |
| 5 | `Image.new("RGBA", size, white)` + `Image.alpha_composite(...)` | A white canvas of the same size is created and the subject is blended on top using its alpha mask. |
| 6 | `.convert("RGB")` → `save(BytesIO, "PNG")` | The alpha channel is flattened and the PNG is encoded into an in-memory buffer. |
| 7 | `send_file(...)` | The buffer is returned as a download named `output.png`, with `X-Status` and `X-Message` headers. Any exception returns **500**. |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    Client([Client: web app, mobile app, cURL, Postman])

    subgraph Flask_Server [Flask background-removal service]
        A[POST /remove-background] --> V{file field present?}
        V -- no --> E400[400 JSON error]
        V -- yes --> B[Read bytes in memory]
        B --> C[rembg: U-2-Net segmentation]
        C --> D[RGBA cut-out with alpha mask]
        D --> F[Alpha-composite onto white canvas]
        F --> G[Encode PNG into BytesIO]
    end

    Model[(u2net.onnx weights<br/>~170 MB, cached in ~/.u2net)]
    C -. loads .-> Model

    Client -->|multipart/form-data image| A
    G -->|output.png| Client
    E400 --> Client
```

---

## 🔁 Request lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant F as Flask app.py
    participant R as rembg (U-2-Net / ONNX Runtime)
    participant P as Pillow

    C->>F: POST /remove-background (file=photo.jpg)
    alt no file / empty filename
        F-->>C: 400 {"error": "No file part in the request"}
    else valid upload
        F->>F: input_image = file.read()
        F->>R: remove(input_image)
        R-->>F: PNG bytes with transparent background
        F->>P: open as RGBA, create white canvas
        P-->>F: alpha_composite → RGB image
        F->>F: save PNG into BytesIO
        F-->>C: 200 image/png (output.png) + X-Status, X-Message
    end
    Note over F: Any exception during processing → 500 {"error": "An error occurred during processing"}
```

---

## 🎨 Image processing pipeline

```mermaid
flowchart LR
    I[Input image<br/>JPG / PNG / WebP] --> M[U-2-Net predicts<br/>foreground mask]
    M --> A[RGBA cut-out<br/>background alpha = 0]
    A --> W[White RGBA canvas<br/>same width × height]
    W --> AC[alpha_composite]
    A --> AC
    AC --> O[RGB PNG<br/>subject on white]
```

U-2-Net is a nested U-structure network trained for salient object detection. It predicts, for every pixel, how likely that pixel belongs to the main subject. `rembg` turns that prediction into the alpha channel, which is why fine edges such as hair are kept instead of being cut with a hard outline.

---

## 🛠️ Tech Stack

| Component | Technology | Role |
| :--- | :--- | :--- |
| Language | Python 3.8+ | Runtime |
| Web framework | [Flask](https://flask.palletsprojects.com/) | HTTP routing, file upload handling, `send_file` streaming |
| AI model | [rembg](https://github.com/danielgatis/rembg) (U-2-Net on ONNX Runtime) | Foreground segmentation |
| Image processing | [Pillow](https://python-pillow.org/) | RGBA conversion, alpha compositing, PNG encoding |
| Deployment config | [Vercel](https://vercel.com/) (`@vercel/python`) | Serverless build and routing via `vercel.json` |

---

## 📁 Repository Structure

```
flask_background_removal/
├── app.py              # Flask app: routes + background-removal pipeline
├── requirements.txt    # Python dependencies
├── vercel.json         # Vercel build (@vercel/python) and catch-all route
├── .env.example        # Example environment settings (port, upload size)
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- pip

### 1. Clone the repository

```bash
git clone https://github.com/himanshu-0807/flask_background_removal.git
cd flask_background_removal
```

### 2. Create a virtual environment

```bash
# macOS / Linux
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install --upgrade pip
pip install flask pillow "rembg[cpu]"
```

`rembg[cpu]` installs `rembg` together with ONNX Runtime, which runs the model.

> **Note:** On the first request, `rembg` downloads the pre-trained `u2net.onnx` weights (~170 MB) to `~/.u2net/`. Later requests reuse the cached file.

### 4. Run the server

```bash
python app.py
```

The API starts on `http://localhost:5000`.

---

## 📡 API Reference

### `GET /`

Returns a short HTML page explaining how to call the API.

### `POST /remove-background`

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `file` | file (`multipart/form-data`) | Yes | Image to process (`.jpg`, `.jpeg`, `.png`, `.webp`) |

**Success: `200 OK`**

- `Content-Type: image/png`
- `Content-Disposition: attachment; filename=output.png`
- `X-Status: API running successfully`
- `X-Message: Background removed successfully`

**Errors**

| Status | Body | When |
| :--- | :--- | :--- |
| 400 | `{"error": "No file part in the request"}` | No `file` field in the form |
| 400 | `{"error": "No file selected for uploading"}` | `file` field present but empty |
| 500 | `{"error": "An error occurred during processing"}` | Model or image processing failed |

---

## 💻 Usage Examples

### cURL

```bash
curl -X POST "http://localhost:5000/remove-background" \
  -F "file=@/path/to/photo.jpg" \
  --output output.png
```

### Python (`requests`)

```python
import requests

with open("photo.jpg", "rb") as f:
    response = requests.post(
        "http://localhost:5000/remove-background",
        files={"file": f},
    )

if response.ok:
    with open("output.png", "wb") as out:
        out.write(response.content)
else:
    print(response.json())
```

### JavaScript (`fetch`)

```javascript
const formData = new FormData();
formData.append("file", fileInput.files[0]);

const res = await fetch("http://localhost:5000/remove-background", {
  method: "POST",
  body: formData,
});
const blob = await res.blob();
document.querySelector("img").src = URL.createObjectURL(blob);
```

---

## ☁️ Deployment

`vercel.json` builds `app.py` with `@vercel/python` and routes every path to the Flask app:

```bash
npm i -g vercel
vercel
```

> **Heads-up:** `rembg` pulls in ONNX Runtime and downloads a ~170 MB model, which can exceed the size and cold-start limits of serverless functions. For production traffic, a container host (for example Render, Railway or Google Cloud Run) with the model baked into the image is the more reliable option.

---

## 🗺️ Roadmap

- Create the `rembg` model session once at startup (`new_session()`) so each request does not pay the model-load cost.
- Validate file type and size before running the model (the `.env.example` already defines a 16 MB limit).
- Add an option to return a transparent PNG or a custom background colour instead of always white.
- Add a Dockerfile with the U-2-Net weights pre-downloaded.
