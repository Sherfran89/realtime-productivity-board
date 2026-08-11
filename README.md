# Real-Time Productivity App (Trello/Notion Clone)

Una aplicación de gestión de tareas de alto rendimiento construida con React, diseñada para ofrecer una experiencia de usuario (UX) fluida y herramientas de productividad avanzadas. Este proyecto destaca por su manipulación avanzada del DOM, estado global optimizado y una interfaz premium.

## 🚀 Características Principales

*   **Drag & Drop Avanzado:** Implementado con `dnd-kit`, ofrece una experiencia táctil fluida con animaciones físicas, rotación de tarjetas y retroalimentación visual al arrastrar.
*   **Gestión de Estado Robusta:** Utiliza `Zustand` para el manejo de estado global con un enfoque de "Optimistic UI", garantizando que las interacciones se sientan instantáneas.
*   **Indexación Fraccional (Fractional Indexing):** Resuelve la complejidad computacional del reordenamiento de tarjetas. En lugar de actualizar los índices de toda la lista al mover una tarjeta, se genera una clave lexicográfica entre los elementos adyacentes (ej. entre `a0` y `a1` se genera `a0V`), logrando un rendimiento O(1) en bases de datos.
*   **Persistencia Local (Offline-First):** Integración nativa con `localStorage` mediante middlewares. El tablero, las configuraciones y las preferencias sobreviven a la recarga de la página, funcionando como una PWA.
*   **Productividad Avanzada:**
    *   Buscador instantáneo en tiempo real.
    *   Soporte Markdown en la descripción de las tarjetas (`react-markdown` + `@tailwindcss/typography`).
    *   Etiquetas de color (Labels) personalizadas.
    *   Fechas de vencimiento (Due Dates) con alertas visuales dinámicas.
*   **Internacionalización (i18n):** Cambio de idioma instantáneo (Inglés/Español) sin recarga de componentes.
*   **Diseño Premium (UI/UX):** Arquitectura CSS moderna basada en variables CSS y Tailwind CSS v4. Implementa un sistema de temas (Dark/Light mode) con toques de Glassmorphism, sombras profundas y bordes sutiles.

## 🛠️ Stack Tecnológico

*   **Frontend:** React 19, TypeScript, Vite
*   **Estilos:** Tailwind CSS v4 (CSS variables architecture), clsx, tailwind-merge
*   **Estado:** Zustand (con middleware `persist`)
*   **Drag & Drop:** `@dnd-kit/core`, `@dnd-kit/sortable`, `@dnd-kit/utilities`
*   **Iconografía:** Lucide React
*   **Algoritmos:** `fractional-indexing` para ordenamiento eficiente.

## 🧠 Desafíos Técnicos Resueltos

1.  **Prevención de Renderizados Innecesarios:** El estado global está estructurado de manera que mover una tarjeta entre columnas no desencadena el renderizado de columnas no afectadas, manteniendo 60 FPS consistentes.
2.  **Colisiones en el Reordenamiento:** La implementación matemática de *Fractional Indexing* evita el típico problema donde mover un elemento al inicio de una lista de 10,000 elementos requiere actualizar 10,000 registros en la base de datos.
3.  **Type Safety Estricto:** Configurado bajo la bandera `verbatimModuleSyntax` de TypeScript para forzar la separación explícita de importaciones de tipos (`import type`), optimizando drásticamente el proceso de transpilación y el tamaño final del *bundle*.

## 📦 Instalación y Uso Local

1. Clona el repositorio:
   ```bash
   git clone https://github.com/tu-usuario/productivity-app.git
   ```
2. Instala las dependencias:
   ```bash
   npm install
   ```
3. Inicia el servidor de desarrollo:
   ```bash
   npm run dev
   ```
4. Abre tu navegador en `http://localhost:4000` (o el puerto que indique la terminal).
