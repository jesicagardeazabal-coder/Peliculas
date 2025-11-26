
# Buscador de Películas (Vue 3 + Vite)

Aplicación web para buscar, filtrar y guardar películas favoritas usando la API de The Movie Database (TMDb).

## Funcionalidades principales
- Mostrar películas populares en la página de inicio
- Buscar películas por título
- Ver detalles de cada película (título, descripción, año, póster, popularidad)
- Filtrar por género
- Agregar películas a favoritos (almacenados en localStorage)
- Interfaz mobile first
- Uso de SweetAlert2 para alertas visuales
- Consumo de la API de TMDb mediante fetch y access token

## Requisitos previos
- Node.js y npm instalados
- Access Token de TMDb (https://developer.themoviedb.org/docs/authentication)

## Instalación y ejecución
1. Clona este repositorio
2. Instala dependencias:
	```bash
	npm install
	```
3. Reemplaza `'AQUÍ_TU_ACCESS_TOKEN_TMDB'` en `src/App.vue` por tu access token personal de TMDb
4. Inicia el servidor de desarrollo:
	```bash
	npm run dev
	```
5. Abre la app en tu navegador en `http://localhost:5173`

## Dependencias principales
- [Vue 3](https://vuejs.org/)
- [Vite](https://vitejs.dev/)
- [SweetAlert2](https://sweetalert2.github.io/)

## Créditos
Desarrollado para la consigna de aplicación web de películas.
# Peliculas
