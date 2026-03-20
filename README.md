# 🌱 Humanitos en Construcción : https://www.humanitosenconstruccion.com/

Plataforma educativa interactiva diseñada para acompañar el desarrollo de niños y niñas en sus primeros años. A través de cursos, módulos temáticos y evaluaciones, la aplicación ofrece un espacio seguro y estimulante para el aprendizaje.

---

## 📖 Descripción

**Humanitos en Construcción** es una aplicación web desarrollada con React, Vite, Tailwind CSS y Supabase. Permite a los usuarios acceder a un curso estructurado en módulos con contenido multimedia, actividades interactivas y un examen final. La plataforma incluye autenticación de usuarios (registro e inicio de sesión) y protege las rutas que contienen contenido privado.

El nombre refleja la filosofía del proyecto: acompañar a los pequeños en su camino de crecimiento, proporcionando herramientas pedagógicas que fomenten la curiosidad, el juego y el aprendizaje significativo.

---

## ✨ Características principales

- 🎨 **Diseño moderno y atractivo** – Interfaz construida con Tailwind CSS y componentes personalizados (shadcn/ui).
- 🔐 **Autenticación de usuarios** – Registro e inicio de sesión con Supabase Auth (correo/contraseña).
- 📚 **Estructura de curso** – Páginas de descripción, estructura y vista general del curso.
- 📖 **Módulos interactivos** – Cada módulo contiene contenido educativo, imágenes, videos o texto.
- 🧪 **Examen final** – Evaluación para medir el progreso del usuario.
- 🧭 **Navegación protegida** – Las rutas privadas (`/dashboard`, `/modules/*`, `/final-exam`) requieren autenticación.
- 📱 **Diseño responsive** – Se adapta perfectamente a dispositivos móviles y de escritorio.

---

## 🛠️ Tecnologías utilizadas

| Área          | Tecnologías |
|---------------|-------------|
| Frontend      | React 18, Vite, React Router DOM, Zustand |
| Estilos       | Tailwind CSS, shadcn/ui (Radix UI), tailwind-merge, clsx |
| Backend       | Supabase (Auth, Database, Storage) |
| Estado global | Zustand |
| Animaciones   | Framer Motion |
| Utilidades    | date-fns, axios, lucide-react |
| PDF/Imágenes  | html2canvas, jspdf, react-pdf |

---
