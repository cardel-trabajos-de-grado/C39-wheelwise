# Wheel Wise: primer frontend

Página de inicio y pantalla de ingreso de Wheel Wise, el recomendador de motocicletas.

| | |
|---|---|
| Trabajo de grado | Prototipo web de un sistema de recomendación de compras de motocicletas |
| Autor | Robinson López Sanclemente |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2024 |
| Repositorios del trabajo | [C39-wheel-wise--](https://github.com/cardel-trabajos-de-grado/C39-wheel-wise--): prototipo final y versión más completa, con cliente y servidor<br>[C39-wheel-whise-db-util-master](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise-db-util-master): extracción y carga del catálogo de motocicletas<br>[C39-wheelwiseDemo-backend](https://github.com/cardel-trabajos-de-grado/C39-wheelwiseDemo-backend): demostración inicial del backend<br>[C39-wheelwise](https://github.com/cardel-trabajos-de-grado/C39-wheelwise): primer frontend (este repositorio)<br>[C39-wheel-whise](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise): variante del primer frontend, con redirección tras el ingreso<br>[C39-wheel-whise-back](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise-back): plantilla de backend sin desarrollar<br>[C39-wheel-whise-](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise-): interfaz alterna en Remix |
| Repositorio original | https://github.com/RobinsonJr017/wheelwise |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C39-wheelwise-web/ |

## De qué trata

El trabajo de grado construyó un prototipo web que recomienda motocicletas según las necesidades del comprador. La versión más completa es [C39-wheel-wise--](https://github.com/cardel-trabajos-de-grado/C39-wheel-wise--), donde se describe el trabajo entero.

Este repositorio corresponde a la etapa inicial del cliente web, entre el 9 de enero y el 16 de febrero de 2024. Empezó con Next.js y pasó a Vite con Mantine. [C39-wheel-whise](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise) contiene casi el mismo código, con un cambio posterior en el ingreso.

## Cómo funciona

La página de inicio presenta el servicio con un encabezado, una sección sobre el funcionamiento y tarjetas de características. La pantalla de ingreso muestra el formulario de Supabase.

| Ruta | Contenido |
|---|---|
| `/` | Página de inicio |
| `/auth` | Ingreso y registro |
| `/about`, `/contact` | Solo un título |

## Tecnologías

React 18, TypeScript, Vite, Mantine 7, React Router y Supabase para la autenticación.

## Estructura del repositorio

```text
src/main.tsx             arranque y conexión con Supabase
src/router.tsx           rutas
src/views/               inicio, ingreso y distribución general
src/components/          encabezado y logotipo
public/                  imágenes
```

## Cómo ejecutarlo

Los pasos salen del código y de los manifiestos; no se volvieron a probar. Hacen falta Node.js con pnpm y un proyecto de Supabase, cuya conexión se define en `src/main.tsx`.

```bash
pnpm install
pnpm run dev
```

## Limitaciones

- No incluye recomendaciones ni consulta de motocicletas. El encabezado enlaza a `/recommender`, una ruta que no existe en esta versión.
- Después de ingresar, la aplicación permanece en la pantalla del formulario.
- No hay pruebas automatizadas.

## Licencia

El repositorio no declara licencia.
