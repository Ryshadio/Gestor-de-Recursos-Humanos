# 💼 HRMS Prototipo – Sistema de Gestión de Recursos Humanos

Un **prototipo interactivo de dashboard HRMS (Human Resource Management System)** desarrollado con **HTML, Tailwind CSS y JavaScript**, que integra múltiples módulos de administración de talento, nómina, desempeño y bienestar organizacional.

---

## 🧭 Descripción General

Este proyecto presenta una interfaz moderna, responsiva y modular para la **gestión de recursos humanos**. Está diseñado como un **prototipo funcional front-end** que simula las principales operaciones de un sistema HRMS, sin depender de un backend o base de datos real.

Incluye un panel lateral de navegación (sidebar) y cinco módulos funcionales:

* **Contratación**
* **Nómina**
* **Evaluación de Desempeño**
* **Analítica de Bienestar**
* **Asistencia (nuevo módulo)**

Cada módulo cuenta con componentes dinámicos, tarjetas informativas, tablas, indicadores y elementos simulados de interacción.

---

## 🧩 Tecnologías Utilizadas

| Tecnología                   | Uso Principal                                        |
| ---------------------------- | ---------------------------------------------------- |
| **HTML5**                    | Estructura semántica del contenido                   |
| **Tailwind CSS (CDN)**       | Estilos responsivos y modernos sin CSS adicional     |
| **JavaScript Vanilla (ES6)** | Control de navegación, render dinámico y animaciones |
| **Google Fonts – Inter**     | Tipografía base del diseño                           |
| **SVG Icons**                | Íconos vectoriales escalables y ligeros              |

---

## 📂 Estructura del Proyecto

```
📁 HRMS-Prototipo
│
├── index.html        # Archivo principal (contiene toda la lógica y vistas)
├── README.md         # Este archivo
└── assets/           # (Opcional) Carpeta para imágenes, íconos o recursos futuros
```

> 💡 Todo el código está contenido en un solo archivo `index.html` para facilitar la demostración del prototipo sin dependencias externas.

---

## ⚙️ Instalación y Ejecución

No se requieren dependencias ni instalación de paquetes.
Solo sigue estos pasos:

### 🔹 Opción 1: Abrir directamente

1. Descarga o clona este repositorio.
2. Abre el archivo `index.html` en tu navegador web preferido.

### 🔹 Opción 2: Servidor local (opcional)

Si deseas probarlo con un servidor local:

```bash
# Usando Python
python -m http.server 5500
```

Luego abre en tu navegador:
👉 `http://localhost:5500`

---

## 🧱 Módulos Principales

### 1. **Contratación**

* Vista tipo *kanban* con etapas del proceso de reclutamiento.
* Tabla de candidatos filtrable por cargo.
* Botón de acción para “Nueva Vacante”.

### 2. **Nómina**

* Indicadores de estado de nómina y fecha de pago.
* Botones simulados para tareas críticas (cierre, desembolsos, impuestos).
* Tabla resumen de transacciones recientes.

### 3. **Evaluación de Desempeño**

* Tarjeta con progreso de OKRs.
* Heatmap dinámico de calificaciones por departamento.
* Simulación de avance trimestral.

### 4. **Analítica de Bienestar**

* Gráficos simulados de retención, rotación y satisfacción laboral.
* Historial de encuestas de clima organizacional.
* Botón para programar nuevas encuestas.

### 5. **Asistencia**

* Tabla de registros de asistencia con campos simulados.
* Filtros superiores para búsqueda por colaborador, fecha o recinto.
* Colores dinámicos según puntualidad o tipo de ausencia.

---

## 📱 Responsividad

* **Modo escritorio y móvil** totalmente funcional.
* **Sidebar adaptable:** se oculta automáticamente en dispositivos pequeños.
* Animaciones de entrada y salida suaves entre módulos.

---

## 🧠 Lógica de Funcionamiento

* Se utiliza **JavaScript** para cambiar dinámicamente el contenido del panel principal según el módulo seleccionado.
* Los módulos están definidos como **plantillas HTML dentro de variables JS**.
* Se incluye una animación de *fade-in/fade-out* al cambiar de módulo.
* No existe conexión a una base de datos ni API: todas las acciones son **simuladas mediante `alert()` o contenido estático.**

---

## 🎨 Diseño y Experiencia de Usuario

* Paleta basada en **azul primario Tailwind (`#1D4ED8`)**.
* Sombras, transiciones y tipografía **Inter** para una experiencia moderna.
* Componentes reutilizables con estilo consistente en toda la interfaz.

---

## 🚀 Futuras Mejoras (Sugerencias)

* Integración con **API REST** real para CRUD de empleados y nómina.
* Uso de **frameworks front-end** como React o Vue.js.
* Implementación de **gráficos reales con Chart.js o D3.js**.
* Panel de configuración de usuario y control de roles.
* Internacionalización (i18n) y temas oscuros.

---

## 📄 Licencia

Este proyecto se distribuye bajo la licencia **MIT**.
Puedes usarlo, modificarlo y distribuirlo libremente con atribución.

---

## 👨‍💻 Autor

**Desarrollado por:** [Rodrigo Ignacio Flores Lobos]
📧 Contacto: diego.floresac@usm.cl
🌐 Portafolio / GitHub: [https://github.com/tuusuario](https://github.com/whxnil7)

---
