# DocGen 🚀

**DocGen** es una aplicación de escritorio moderna y ultra-rápida diseñada para la generación y documentación técnica de reportes fotográficos de mantenimientos (ej. sistemas de refrigeración, inspecciones y obras). 

Organiza automáticamente tus imágenes de **"Antes"** y **"Después"** en documentos formateados de Microsoft Word (`.docx`).

---

## 🌟 Características Principales

- ⚡ **Alto Rendimiento & Cero Lag**: Desarrollado con tecnología nativa (Tauri + Rust + React).
- 📄 **Generación Automatizada de Word**: Formateo limpio en tablas con distribución adaptable (filas de 4x1 o 5x1).
- 🖼️ **Soporte Multiformato**: Compatible con imágenes `.jpg`, `.jpeg`, `.png`, `.jfif` y `.webp`.
- 📁 **Carga Flexible**: Selecciona tanto carpetas completas como lotes de archivos individuales.
- 🌐 **Soporte Multiidioma**: Intercambia entre Español e Inglés con un solo clic en tiempo real.
- 🎨 **Interfaz Neumórfica Oscura**: Diseño moderno y elegante sin distracciones.
- ⏱️ **Modo Prueba Incorporado**: Acceso completo de evaluación por 30 días.

---

## 📊 Flujo de Funcionamiento

```mermaid
flowchart TD
    A[Inicio: Ejecutar DocGen.exe] --> B{¿Periodo de prueba activo?}
    B -- No / Expirado --> C[Mostrar pantalla de expiración & contacto]
    B -- Sí / Válido --> D[Interfaz Principal]
    
    D --> E[Seleccionar Origen: Fotos Antes]
    D --> F[Seleccionar Resultado: Fotos Después]
    D --> G[Elegir Formato: 4x1 o 5x1]
    
    E & F & G --> H[Clic en Generar documento Word]
    H --> I[Procesamiento nativo en segundo plano]
    I --> J[📄 Archivo .docx generado en el Escritorio]
```

---

## 🚀 Instalación y Uso

1. Descarga el ejecutable `DocGen.exe` (o el instalador `DocGen_setup.exe`).
2. Haz doble clic sobre el archivo ejecutable para iniciar **DocGen** al instante (sin necesidad de instalaciones complejas).
3. Selecciona tus carpetas o imágenes de fotos **Antes** y **Después**.
4. Haz clic en **Generar documento Word** y tu archivo `.docx` se guardará automáticamente en tu Escritorio.

---

## 📧 Contacto & Soporte

Si deseas adquirir una licencia completa o solicitar soporte personalizado, ponte en contacto:

- ✉️ **Correo electrónico**: [fabio.2vs@gmail.com](mailto:fabio.2vs@gmail.com)


---

## 📸 Capturas de Pantalla

![DocGen Captura 1](./assets/d1.png)
![DocGen Captura 2](./assets/d2.png)
![DocGen Captura 3](./assets/d3.png)
![DocGen Captura 4](./assets/d4.png)
