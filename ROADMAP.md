# Hoja de Ruta: Tienda de Ropa + Laboratorio de Rendimiento con Redis

Esta guía es tu bitácora para construir **100% a mano** una tienda de ropa full-stack diseñada para practicar **TypeScript, Node.js, Express, Prisma, PostgreSQL, Better Auth, Next.js y, sobre todo, Redis**.

El objetivo no es copiar y pegar soluciones hechas, sino saber **qué pieza toca construir en cada momento**, **por qué existe** y **qué conceptos buscar en la documentación oficial** mientras escribes cada línea por tu cuenta.

---

## 1. Visión General y Arquitectura

Construirás un e-commerce de ropa que incluye un **"Panel Laboratorio Redis"** visible en la interfaz. Desde ese panel podrás activar o desactivar un **Switch (Redis ON / OFF)** en tiempo real para comprobar cuánto tardan las respuestas yendo directo a PostgreSQL frente a servirlas desde memoria con Redis.

```mermaid
flowchart LR
    UI["Frontend: Next.js (App Router + TS)"]
    Lab["Panel UI: Switch Redis ON/OFF + Métricas ms"]
    API["Backend: Express + Node.js + TS"]
    Auth["Better Auth (Montado en Express)"]
    Redis[("Redis: Caché, Sesiones, Carrito, Tendencias")]
    PG[("PostgreSQL + Prisma ORM")]

    UI --> Lab
    Lab -- "HTTP Request + Señal de modo" --> API
    API --> Auth
    Auth -- "Secondary Storage (Sesiones)" --> Redis
    Auth -- "Usuarios y Cuentas" --> PG
    API -- "HIT / Escritura en memoria" --> Redis
    API -- "MISS o Modo Redis OFF" --> PG
```

### Organización sugerida del directorio raíz (`clothing-redis/`)
- Archivo de orquestación de contenedores en la raíz (`docker-compose.yml`) y variables de entorno locales ignoradas en Git.
- Carpeta `backend/`: API REST en Express + TypeScript, Prisma ORM, Better Auth y cliente de Redis.
- Carpeta `frontend/`: Aplicación web en Next.js + TypeScript con catálogo, carrito, autenticación y el comparador visual de tiempos.

---

## 2. Mapa Mental de Datos

Antes de escribir esquemas, ten claro qué vive en cada motor de almacenamiento y por qué:

### En PostgreSQL (Fuente de verdad persistente vía Prisma)
- **Autenticación (Better Auth):** Usuarios (incluyendo un campo de rol como `user` o `admin`), sesiones base, cuentas vinculadas y tokens de verificación.
- **Categorías:** Nombre y `slug` único para filtrar por URL (ej. camisetas, pantalones, abrigos, calzado).
- **Prendas (Productos):** Título, descripción, marca, precio base, URLs de imágenes, estado activo y fecha de creación.
- **Variantes de Inventario:** Relación con cada prenda para definir talla, color, código SKU y unidades disponibles en stock.
- **Órdenes (Opcional de cierre):** Cabecera de pedido y líneas compradas cuando el carrito temporal se convierte en venta real.

### En Redis (Capa de velocidad en memoria)
Practicarás **cuatro casos de uso reales** con estructuras distintas de Redis:
1. **Sesiones de Better Auth (`Strings` con expiración):** Evita consultar PostgreSQL en cada petición autenticada para saber quién es el usuario.
2. **Caché de Catálogo y Detalle (`Strings` serializando JSON + TTL):** Guarda resultados de filtros, paginación y fichas de prendas.
3. **Carrito de Compras Rápido (`Hashes` + TTL):** Guarda pares `variante -> cantidad` por usuario o sesión anónima con caducidad automática.
4. **Ranking de Prendas en Tendencia (`Sorted Sets`):** Suma puntos o vistas cada vez que alguien entra a una prenda y obtiene el Top más visto al instante.

---

## 3. Plan de Construcción Paso a Paso

Ve marcando cada casilla (`[x]`) a medida que avances. No pases de fase hasta cumplir el criterio de validación de la fase actual.

---

### Fase 1: Entorno Base e Infraestructura en Docker
**Meta:** Tener PostgreSQL y Redis corriendo aislados y accesibles desde tu máquina, y tu repositorio Git inicializado.

- [x] Inicializar repositorio Git en la raíz y configurar un `.gitignore` adecuado para Node, entornos `.env` y artefactos de compilación.
- [x] Crear la estructura vacía de carpetas `backend/` y `frontend/`.
- [x] Escribir desde cero tu archivo de Docker Compose en la raíz con dos servicios: **PostgreSQL** y **Redis**.
- [x] Configurar volúmenes persistentes en Docker para no perder tus datos al apagar contenedores y exponer sus puertos locales estándar.
- [x] Levantar los contenedores y conectarte a Redis desde tu terminal para lanzar tu primer `PING` manual.

**Qué investigar por tu cuenta:**
- Sintaxis básica de servicios, puertos, variables de entorno y `volumes` en [Docker Compose Docs](https://docs.docker.com/compose/).
- Imágenes oficiales ligeras (`postgres` y `redis`, por ejemplo variantes `alpine`).
- Uso de `redis-cli` dentro del contenedor (`docker exec -it ...`) para inspeccionar llaves en vivo mientras desarrollas (`KEYS *`, `TTL`, `GET`, `FLUSHALL`).

**Sabrás que terminaste cuando:** Ambos contenedores estén arriba, sobrevivan a un reinicio y puedas entrar por consola tanto a PostgreSQL como a `redis-cli`.

---

### Fase 2: Backend desde Cero con Express, TypeScript y Prisma
**Meta:** Construir los cimientos de tu API tipada y poblar PostgreSQL con suficientes prendas como para que las consultas tengan peso real.

- [ ] Inicializar `package.json` en `backend/`, instalar TypeScript, Express y sus tipos (`@types/...`), y configurar `tsconfig.json` entendiendo las opciones principales que activas.
- [ ] Configurar un ejecutor de desarrollo con recarga automática al guardar archivos `.ts`, manejo de variables `.env` y middleware de CORS y parseo JSON.
- [ ] Instalar e inicializar **Prisma ORM** apuntando a tu PostgreSQL de Docker.
- [ ] Diseñar a mano en el esquema de Prisma los modelos de **Categorías**, **Productos** y **Variantes** con sus relaciones e índices básicos.
- [ ] Ejecutar tu primera migración para crear las tablas reales en PostgreSQL.
- [ ] Escribir un **script de Seed** que inserte entre **2.000 y 10.000 prendas** con múltiples variantes de talla y color (apoyándote en una librería generadora de datos falsos). *Esto es clave para notar la diferencia real de tiempos frente a Redis.*

**Qué investigar por tu cuenta:**
- Ejecución moderna de TypeScript en desarrollo en Node.js (por ejemplo con `tsx`).
- Relaciones uno-a-muchos (`1:N`), claves foráneas y comando de seeding en [Prisma Docs](https://www.prisma.io/docs).
- Generación de datos de prueba realistas (por ejemplo con `@faker-js/faker`).

**Sabrás que terminaste cuando:** Tengas una ruta `/health` respondiendo en Express y puedas abrir Prisma Studio (o consultar por SQL) viendo miles de prendas y variantes creadas.

---

### Fase 3: API REST del Catálogo (Sin Redis) + Telemetría de Tiempos
**Meta:** Tener tus rutas funcionando exclusivamente contra PostgreSQL y midiendo cuántos milisegundos tarda cada respuesta.

- [ ] Crear un **middleware de medición de tiempo** en Express que calcule con precisión de decimales cuánto tarda cada petición desde que entra hasta que sale.
- [ ] Exponer esa medición y el origen del dato en cabeceras HTTP de respuesta (por ejemplo, tiempo en `ms` y origen `POSTGRES`) y asegurarte en CORS de exponer esas cabeceras para que el navegador pueda leerlas desde el frontend (`exposedHeaders`).
- [ ] Construir los endpoints públicos de lectura:
  - Listado paginado de prendas con filtros combinables (categoría, rango de precio, talla disponible, texto de búsqueda y ordenamiento).
  - Detalle completo de una prenda por su `slug` o `id` incluyendo sus variantes y stock.
- [ ] Construir los endpoints de administración de prendas: crear prenda, actualizar precio/stock y eliminar/desactivar.
- [ ] *(Opcional recomendado)* Añadir una variable o parámetro opcional para simular latencia de base de datos remota (ej. +60ms cuando se consulta Postgres) si tu disco NVMe local responde demasiado rápido y quieres simular un entorno cloud realista.

**Qué investigar por tu cuenta:**
- Medición de alta resolución en Node.js (`performance.now()` o `process.hrtime.bigint()`).
- Uso de `Access-Control-Expose-Headers` en CORS para que `fetch` en el navegador pueda leer cabeceras personalizadas.
- Paginación (`skip` / `take` o cursores) y filtros condicionales anidados (`some` en variantes) en Prisma.

**Sabrás que terminaste cuando:** Puedas filtrar y paginar prendas desde un cliente HTTP (Postman, Bruno, Insomnia o `curl`) y veas en los headers de respuesta el tiempo exacto en milisegundos.

---

### Fase 4: Cliente Redis + Better Auth en Express
**Meta:** Conectar tu backend a Redis por primera vez e implementar autenticación moderna usando PostgreSQL como base principal y Redis como memoria ultrarrápida de sesiones.

- [ ] Instalar un cliente oficial de Redis para Node/TypeScript en `backend/` y crear un módulo singleton de conexión con manejo de errores y reconexión.
- [ ] Instalar **Better Auth** en `backend/` y configurar su instancia conectada a tu base de datos mediante el adaptador de Prisma.
- [ ] Generar o añadir al esquema de Prisma las tablas requeridas por Better Auth (incluyendo un campo extra de `role` para distinguir clientes de administradores) y correr la migración.
- [ ] Configurar la propiedad **`secondaryStorage`** de Better Auth conectándola a tu cliente de Redis (implementando lectura `get`, escritura `set` con tiempo de expiración TTL y borrado `delete`).
- [ ] Montar el manejador de rutas de Better Auth dentro de Express (cuidando el orden respecto al middleware `express.json()` según indique su documentación) y configurar `trustedOrigins` y CORS con `credentials: true`.
- [ ] Crear un middleware propio en Express que verifique la sesión actual (y otro que exija rol `admin` para las rutas de edición del catálogo).

**Qué investigar por tu cuenta:**
- Librería cliente de Redis en Node (`redis` oficial / node-redis o `ioredis`) y comandos `GET`, `SET` con opción `EX` (segundos), y `DEL` en [Redis Docs](https://redis.io/docs/latest/commands/).
- Integración con Express, adaptador de Prisma, campos adicionales de usuario y `secondaryStorage` en [Better Auth Docs](https://www.better-auth.com/docs).

**Sabrás que terminaste cuando:** Puedas registrar un usuario, iniciar sesión, ver en `redis-cli` cómo aparece automáticamente la llave de sesión con su cuenta regresiva (`TTL`), y proteger las rutas de edición de productos solo para administradores.

---

### Fase 5: El Corazón del Proyecto — Cache-Aside, Switch ON/OFF e Invalidación
**Meta:** Implementar caché inteligente en las rutas del catálogo gobernada por el interruptor del usuario, resolviendo también el problema clásico de los datos desactualizados.

- [ ] Diseñar una **convención limpia de nombres de llaves** en Redis usando prefijos separados por dos puntos (por ejemplo, separando llaves de detalle de producto y llaves de listados/filtros deterministas ordenando los query params alfabéticamente).
- [ ] Definir cómo el cliente indicará si quiere usar Redis o saltárselo en una petición (por ejemplo, leyendo una cabecera como `X-Use-Redis: true | false` o un query param).
- [ ] Implementar el patrón **Cache-Aside** en listado y detalle de productos:
  - Si el switch viene en **OFF**: consultar directo a PostgreSQL y marcar el origen de respuesta como `BYPASS (PostgreSQL)`.
  - Si el switch viene en **ON**: buscar primero la llave en Redis.
    - Si existe (**Cache HIT**): devolver el JSON al instante sin tocar Prisma y marcar origen como `REDIS_HIT`.
    - Si no existe (**Cache MISS**): consultar Prisma, guardar el resultado en Redis con un TTL razonable (ej. 5 a 15 minutos) y marcar origen como `REDIS_MISS (PostgreSQL -> Guardado en caché)`.
- [ ] Implementar **invalidación de caché**: cuando un `admin` edite el precio, stock o datos de una prenda (o cree una nueva), borrar la llave de detalle de esa prenda e invalidar las listas cacheadas afectadas para no mostrar precios viejos.
- [ ] Crear un endpoint administrativo o de laboratorio para vaciar únicamente las llaves de caché del catálogo (sin borrar las sesiones de Better Auth ni los carritos) para facilitar tus pruebas desde el frontend.

**Qué investigar por tu cuenta:**
- Patrón **Cache-Aside** (Lazy Loading) y elección de tiempos de vida (`TTL`).
- Por qué el comando `KEYS` es peligroso en producción cuando hay millones de llaves y cómo usar iteración con **`SCAN`** (o versionado de prefijos) para invalidar grupos de llaves de listado sin bloquear Redis.

**Sabrás que terminaste cuando:** Con Redis en `ON`, la primera consulta devuelva `REDIS_MISS`, la segunda idéntica devuelva `REDIS_HIT` bajando drásticamente los milisegundos, al apagar el switch vuelva a consultar Postgres, y al editar un precio como admin el cambio se refleje sin quedarse atascado en caché viejo.

---

### Fase 6: Más Allá del Caché — Carrito y Tendencias con Estructuras Nativas de Redis
**Meta:** Descubrir el verdadero poder de Redis usando estructuras de datos especializadas en lugar de guardar únicamente cadenas JSON.

- [ ] **Ranking de Prendas en Tendencia (`Sorted Sets`):**
  - Cada vez que alguien consulte el detalle de una prenda, incrementar en `1` su puntuación dentro de un conjunto ordenado en Redis.
  - Crear un endpoint `GET` de "Tendencias / Más vistas" que consulte a Redis los IDs del Top 10 con mayor puntuación y traiga sus datos básicos para mostrarlos en portada.
- [ ] **Carrito de Compras en Memoria (`Hashes`):**
  - Crear endpoints para ver carrito, agregar/modificar cantidad de una variante y quitar un ítem.
  - Almacenar cada carrito en un **Hash de Redis** identificado por el ID del usuario autenticado (o un ID de carrito invitado), donde cada campo interno sea el ID de la variante y su valor la cantidad, renovando un `TTL` (ej. 7 días) en cada interacción.
  - *(Reto extra)* Si un invitado llena el carrito y luego inicia sesión con Better Auth, fusionar su carrito temporal de invitado con su carrito de usuario en Redis.

**Qué investigar por tu cuenta:**
- Comandos de conjuntos ordenados en Redis: `ZINCRBY` y `ZREVRANGE` (o `ZRANGE` con `REV` y `WITHSCORES`).
- Comandos de tablas Hash en Redis: `HSET`, `HINCRBY`, `HDEL`, `HGETALL` y `EXPIRE`.

**Sabrás que terminaste cuando:** Puedas manipular cantidades del carrito a velocidad instantánea y ver cómo el ranking de prendas más vistas cambia en vivo en `redis-cli` conforme visitas fichas de ropa.

---

### Fase 7: Frontend en Next.js + Panel "Laboratorio Redis"
**Meta:** Construir la experiencia visual de la tienda de ropa y hacer tangible la velocidad de Redis en pantalla.

- [ ] Inicializar tu proyecto **Next.js con TypeScript** en `frontend/` (usando App Router) y elegir cómo quieres estilizarlo (CSS Modules, Tailwind CSS, etc.).
- [ ] Configurar el cliente de **Better Auth** en el frontend apuntando a la URL de tu servidor Express y construir las pantallas o modales de Registro, Login y perfil/rol actual.
- [ ] Crear un gestor centralizado para tus llamadas a la API (un wrapper sobre `fetch` o similar) que:
  1. Inyecte automáticamente el estado actual del **Switch Redis (`ON` / `OFF`)** en cada petición.
  2. Intercepte las cabeceras de telemetría devueltas por Express (tiempo en `ms` y estado `HIT` / `MISS` / `BYPASS`).
  3. Guarde un pequeño historial de las últimas peticiones para compararlas visualmente.
- [ ] Diseñar y montar una **Barra o Panel Flotante "Redis Lab"** siempre accesible que muestre:
  - El interruptor **Usar Redis ON / OFF**.
  - Etiqueta de color de la última petición (`HIT` en verde, `MISS` en ámbar, `POSTGRES DIRECTO` en azul/gris).
  - Comparativa directa de latencia (por ejemplo: cuánto tardó sin caché vs cuánto tardó con caché y el factor de mejora `Xx más rápido`).
  - Un botón **"Limpiar Caché de Catálogo"** para repetir el experimento con un clic cuando quieras.
- [ ] Construir las vistas principales de la tienda de ropa:
  - **Portada:** Sección de "Tendencias en tiempo real" (alimentada por tu Sorted Set de Redis) y accesos a categorías.
  - **Catálogo con filtros interactivos:** Talla, categoría, búsqueda y paginación (ideal para ver cómo cada combinación genera su `MISS` inicial y luego vuela en `HIT`).
  - **Detalle de prenda:** Selector de talla/color, stock disponible y botón de añadir al carrito.
  - **Drawer o página de Carrito:** Conectado al Hash de Redis.
  - **Mini-vista Admin:** Un formulario sencillo para editar el precio o stock de una prenda y comprobar en vivo que la invalidación de caché actualiza la tienda al instante.

**Qué investigar por tu cuenta:**
- Diferencia entre Server Components y Client Components en [Next.js Docs](https://nextjs.org/docs) (especialmente al enviar cookies de sesión cruzadas y al leer estado interactivo del switch desde el cliente).
- Configuración de `createAuthClient` en Better Auth apuntando a un `baseURL` distinto al puerto del frontend.
- Manejo de estado global ligero en React (React Context + `localStorage` o Zustand) para mantener el switch y el historial de métricas del laboratorio.

**Sabrás que terminaste cuando:** Puedas navegar por tu tienda filtrando miles de prendas, alternar el switch de Redis en vivo, ver caer los tiempos de respuesta en tu panel de telemetría, editar un precio como administrador viendo cómo se invalida el caché correctamente y gestionar tu carrito y sesión sin fricciones.

---

## 4. Retos Extra (Por si te quedas con ganas de más Redis)

Cuando completes las 7 fases, si quieres llevar tu dominio de Redis un escalón más arriba en este mismo proyecto, investiga cómo añadir cualquiera de estos tres retos:

1. **Rate Limiting hecho a mano:** Proteger la ruta de login o la API pública limitando cuántas peticiones por minuto puede hacer una misma IP usando contadores atómicos (`INCR` + `EXPIRE`) o ventanas deslizantes en Redis.
2. **Protección contra Cache Stampede:** ¿Qué pasa si expira la llave de portada justo cuando entran 500 usuarios a la vez? Investigar cómo usar bloqueos ligeros (`SET ... NX EX`) para que solo una petición recalcule en PostgreSQL en vez de las 500 al mismo tiempo.
3. **Checkout Atómico y Reservas de Stock:** Al pasar del carrito en Redis a una orden real en PostgreSQL, usar transacciones de Prisma para descontar stock real y limpiar el Hash del carrito en Redis solo si el pago/orden tuvo éxito.
