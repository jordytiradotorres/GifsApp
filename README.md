# Gifs App

Buscador de GIFs con React y TypeScript que consume la API de Giphy. Incluye historial de búsquedas, hooks personalizados y pruebas automatizadas de acciones, hooks y componentes.

[Ver demo](https://proyecto-react-gifs.netlify.app/) · [Repositorio](https://github.com/jordytiradotorres/GifsApp)

## Funcionalidades

- Buscar GIFs por palabra clave.
- Consultar y reutilizar búsquedas anteriores durante la sesión.
- Mostrar resultados mediante componentes reutilizables.
- Separar consultas HTTP, tipos, lógica de estado y presentación.

## Stack

React · TypeScript · Vite · Axios · Vitest · Testing Library · CSS

## Ejecutar localmente

Requiere Node.js y pnpm.

```sh
git clone https://github.com/jordytiradotorres/GifsApp.git
cd GifsApp
pnpm install
```

Copia `.env-template` a `.env` y configura tu clave de Giphy en la variable que utiliza el código:

```env
VITE_GHIPY_APY_KEY=tu_clave_de_giphy
```

El nombre conserva la escritura actual del proyecto. Las variables `VITE_` se incorporan al frontend; utiliza una clave apropiada para uso desde navegador.

```sh
pnpm dev
```

## Pruebas y build

```sh
pnpm test:only  # Pruebas en una sola ejecución
pnpm test       # Pruebas en modo watch
pnpm coverage   # Reporte de cobertura
pnpm lint       # Análisis estático
pnpm build      # Ejecuta pruebas y genera la versión de producción
pnpm preview    # Sirve el build localmente
```

Las pruebas cubren consultas a Giphy, hooks y componentes utilizando Vitest, Testing Library y respuestas HTTP simuladas.

## Organización

- `src/gifs/actions/` y `src/gifs/api/`: consultas y cliente HTTP.
- `src/gifs/hooks/`: lógica de búsqueda y estado.
- `src/gifs/components/`: listado e historial de consultas.
- `src/gifs/interfaces/`: contratos y tipos.
- `src/shared/components/`: componentes compartidos.

Proyecto de práctica de React y testing frontend.

## Autor

[Jordy Tirado Torres](https://www.linkedin.com/in/jordytiradotorres-developer/)
