# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.



##  Flujo de trabajo Git

1. Actualizar develop
git checkout develop
git pull origin develop

2. Crear rama nueva
git checkout -b feature/nombre-rama

3. Hacer cambios

4. Guardar cambios
git add .
git commit -m "feat: descripción del cambio"

5. Subir rama
git push origin feature/nombre-rama

6. Crear Pull Request a develop


   
##  Setup rápido del proyecto

### 1. Clonar repositorio
git clone https://github.com/MrRoboot1399/Proyecto-Scrumm.git
cd proyecto-scrum

### 2. Backend
cd scrum-backend
npm install
npm run dev

Servidor: http://localhost:3000

### 3. Frontend
cd scrum-frontend
npm install
npm run dev

Frontend: http://localhost:5173