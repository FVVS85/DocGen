# Documentación de Software: DocGen

## 🎯 1. Visión del Producto

**DocGen** es una solución de software de escritorio de alto rendimiento diseñada para automatizar y profesionalizar la elaboración de reportes fotográficos técnicos de mantenimiento, inspección de campo y control de obras.

La visión del producto es **eliminar la carga operativa manual** que enfrentan ingenieros, técnicos y supervisores al estructurar informes de "Antes" y "Después", transformando un proceso que tradicionalmente toma horas en una tarea de **pocos segundos**, garantizando consistencia estética, rapidez extrema y portabilidad sin dependencias complejas.

---

## 📐 2. Alcance del Proyecto

### 2.1 Incluido en el Alcance (In-Scope)
- **Generación Automatizada de Documentos**: Creación nativa de archivos Microsoft Word (`.docx`) formateados profesionalmente.
- **Procesamiento de Fotografías**: Clasificación e inserción de evidencia fotográfica agrupada en secciones de "Antes" y "Después".
- **Formatos de Imagen Extensivos**: Compatibilidad completa con imágenes `.jpg`, `.jpeg`, `.png`, `.jfif` y `.webp`.
- **Modos de Selección Flexibles**: Capacidad de seleccionar carpetas enteras de trabajo o selección manual de archivos individuales.
- **Configuración Dinámica de Maquetación**: Distribución personalizable en retículas cuadradas (filas de 4x1 o 5x1) con ajuste automático de dimensiones de celda y aspecto.
- **Internacionalización (i18n)**: Soporte bilingüe en tiempo real (Español e Inglés) tanto en la interfaz de usuario como en los encabezados generados en el documento Word.
- **Gestión de Licenciamiento & Trial**: Sistema de prueba gratuita (*Time Trial*) de 30 días acumulativos con protección contra la manipulación del reloj del sistema (*Anti-Rollback*).
- **Ejecutable Standalone**: Empaquetado binario portátil nativo para Windows (`.exe` e instalador `.msi`), sin necesidad de configurar entornos de desarrollo o ejecutables de consola visibles.

### 2.2 Fuera del Alcance (Out-of-Scope para v1.0)
- **Edición en tiempo real del Word**: La edición del texto se realiza directamente en Microsoft Word posterior a la exportación.
- **Almacenamiento en la Nube**: Funcionamiento 100% offline y local para máxima privacidad e independencia de conexión a internet.

---

## 🧩 3. Módulos de Negocio

El sistema está estructurado modularmente para garantizar separación de responsabilidades y facilidad de mantenimiento:

```mermaid
graph TD
    UI[Módulo 1: Interfaz de Usuario y UX] --> CORE[Módulo 2: Core Orchestrator - Rust]
    CORE --> TRIAL[Módulo 4: Seguridad & Control de Licencias]
    CORE --> ENGINE[Módulo 3: Motor de Documentación Python]
    ENGINE --> OUTPUT[Generación de Reporte .docx]
```

### Módulo 1: Interfaz de Usuario y Experiencia de Usuario (UI/UX)
- **Componente**: React + TypeScript + Vanilla CSS.
- **Función**: Proporciona una interfaz oscura neumórfica responsiva con controles intuitivos de selección de archivos, alternador de idioma instantáneo, selecciones de distribución reticular y previsualización rápida de imágenes.

### Módulo 2: Orquestador Core y Manejo de Sistema (Bridge)
- **Componente**: Tauri (Rust Engine).
- **Función**: Actúa como el puente nativo de alto rendimiento entre la interfaz web y el sistema operativo Windows. Administra el sistema de archivos local, invoca procesos de forma silenciosa (`CREATE_NO_WINDOW`) y resuelve la ruta de guardado en el Escritorio.

### Módulo 3: Motor de Generación de Documentos (Report Engine)
- **Componente**: Python (`python-docx`).
- **Función**: Procesa el lote de imágenes, calcula las proporciones de aspecto en pulgadas (`Inches`), construye la jerarquía del documento Word, inserta títulos formateados con paletas de color institucionales y compila el resultado final.

### Módulo 4: Control de Licencias y Periodo de Prueba (Trial & Security)
- **Componente**: Lógica híbrida Rust / Python + Registro cifrado `.sys_state.dat`.
- **Función**: Garantiza un periodo de evaluación transparente de 30 días. Monitorea el tiempo acumulado de ejecución y bloquea el motor si se detecta un intento de atrasar la hora del sistema (*Clock Rollback*).

---

## 🛠️ 4. Stack Tecnológico

La arquitectura de **DocGen** sigue un enfoque híbrido de última generación que combina la fluidez visual del desarrollo web con la velocidad y eficiencia de sistemas nativos:

| Capa / Componente | Tecnología | Razón de Elección |
| :--- | :--- | :--- |
| **Frontend Framework** | **React 18 + TypeScript** | Reactividad fluida, tipado estático seguro y mantenibilidad a largo plazo. |
| **Desktop Shell** | **Tauri 2.0** | Reemplazo ultra-ligero para Electron. Menor consumo de RAM (~30MB) y ejecutables pequeños. |
| **Backend Nativo** | **Rust** | Velocidad de ejecución nativa, seguridad de memoria sin Garbage Collector y bajo nivel. |
| **Estilos & UI** | **Vanilla CSS + Material Symbols** | Estética neumórfica premium personalizada y respuesta gráfica inmediata. |
| **Motor de Documentación**| **Python 3.13 + `python-docx`** | Librería madura e hiper-optimizada para la manipulación y creación estructurada de archivos `.docx`. |
| **Empaquetado Windows** | **NSIS / WiX Toolset** | Generación de instaladores estándar `.exe` y `.msi` compatibles con Windows 10/11 x64. |

---

## 📌 5. Arquitectura del Flujo de Datos

```mermaid
sequenceDiagram
    autonumber
    actor Usuario
    participant UI as React UI (Frontend)
    participant Rust as Tauri Core (Rust)
    participant Py as Python Engine (.py)
    participant FS as Sistema de Archivos

    Usuario->>UI: Selecciona imágenes Antes/Después y Distribución (4x1 o 5x1)
    UI->>Rust: invoke('procesar_imagenes', args)
    Rust->>Py: Ejecuta engine.py silenciosamente (CREATE_NO_WINDOW)
    Py->>Py: verificar_trial() -> (Valida tiempo y Anti-Rollback)
    alt Trial Expirado o Fecha Alterada
        Py-->>Rust: Error: Expirado / Mensaje de contacto
        Rust-->>UI: Retorna mensaje de expiración
        UI-->>Usuario: Muestra pantalla de bloqueo y contacto
    else Trial Válido
        Py->>FS: Lee imágenes y genera documento .docx
        Py-->>Rust: Éxito (Ruta del archivo guardado en el Escritorio)
        Rust-->>UI: Notifica éxito al frontend
        UI-->>Usuario: Confirma documento generado
    end
```
