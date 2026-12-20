# Galería Web — Consumo de API con React

Aplicación web interactiva construida con React y Vite que consume la API pública [Dog CEO API](https://dog.ceo/dog-api/) para explorar fotografías de perros con filtro por razas y carga progresiva sin duplicados.

## Stack Tecnológico

- **Frontend:** React 19, JavaScript (JSX), Vite
- **Estilos:** CSS (`App.css`, `index.css`)
- **Consumo de datos:** `fetch` API con `async/await` y hooks (`useState`, `useEffect`)

## Funcionalidades

- **Listado dinámico de razas y subrazas:** obtenido desde `GET /api/breeds/list/all`.
- **Filtrado por raza:** actualiza la galería en tiempo real según la selección del usuario (`Filtro.jsx`).
- **Carga adicional sin duplicados:** botón para traer 5 nuevas imágenes filtrando URLs repetidas (`traerCincoMas`).
- **Estados de carga y error:** retroalimentación visual y opción de reintento (`Mensaje.jsx`).

## Ejecución local

1. Instala las dependencias:
   ```bash
   npm install
   ```
2. Inicia el servidor de desarrollo:
   ```bash
   npm run dev
   ```
3. Abre la dirección que muestre Vite en tu navegador.
