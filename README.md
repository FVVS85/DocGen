# DocGen 🚀

**DocGen** is a modern, ultra-fast desktop application designed for technical documentation and photographic reporting of maintenance tasks (e.g., refrigeration systems, inspections, and field work).

It automatically organizes your **"Before"** and **"After"** images into beautifully formatted Microsoft Word documents (`.docx`).

---

## 🌟 Key Features

- ⚡ **High Performance & Zero Lag**: Built with native desktop technology (Tauri + Rust + React).
- 📄 **Automated Word Generation**: Clean table formatting with flexible layouts (4x1 or 5x1 grid rows).
- 🖼️ **Multi-format Image Support**: Works with `.jpg`, `.jpeg`, `.png`, `.jfif`, and `.webp` images.
- 📁 **Flexible Upload Options**: Select entire folders or pick individual image files.
- 🌐 **Multilingual Support**: Instant real-time toggle between English and Spanish.
- 🎨 **Dark Neumorphic UI**: Sleek, modern, and distraction-free user interface.
- ⏱️ **Built-in Trial Period**: 30-day full evaluation period.

---

## 📊 Application Workflow

```mermaid
flowchart TD
    A[Launch DocGen.exe] --> B{Is 30-day trial active?}
    B -- No / Expired --> C[Display Expired Screen & Contact Info]
    B -- Yes / Active --> D[Main Interface]
    
    D --> E[Select Source: Before Photos]
    D --> F[Select Result: After Photos]
    D --> G[Choose Layout: 4x1 or 5x1]
    
    E & F & G --> H[Click Generate Word Document]
    H --> I[Background Processing]
    I --> J[📄 .docx File saved directly to Desktop]
```

---

## 🚀 Installation & Usage

1. Download the `DocGen.exe` executable (or `DocGen_setup.exe` installer).
2. Double-click the executable to launch **DocGen** immediately (no environment setup required).
3. Select your **Before** and **After** image folders or files.
4. Click **Generate Word Document** and your `.docx` report will automatically be saved to your Desktop.

---

## 📧 Contact & Support

To purchase a full commercial license or request technical support, please get in touch:

- ✉️ **Email**: [fabio.2vs@gmail.com](mailto:fabio.2vs@gmail.com)


---

## 📸 Screenshots

![DocGen Screenshot 1](./assets/d1.png)
![DocGen Screenshot 2](./assets/d2.png)
![DocGen Screenshot 3](./assets/d3.png)
![DocGen Screenshot 4](./assets/d4.png)
