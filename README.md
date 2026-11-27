# app-macedo (MACEDO / Gamastore)

Aplicación móvil y web desarrollada con **Expo + React Native** que permite a un usuario registrarse, iniciar sesión y **gestionar su propio catálogo de productos** (crear, listar, buscar, editar y eliminar). Consume una API REST externa y mantiene la sesión mediante tokens con renovación automática.

> La app se muestra como **MACEDO** ("Tu espacio, en orden") en las pantallas y se llama **Gamastore** en la configuración de Expo (`app.json`).

## Funcionalidades

- **Registro** de usuarios con correo y contraseña (8 a 72 caracteres).
- **Inicio y cierre de sesión**, con saludo según la hora del día (Buenos días / tardes / noches) y el correo del usuario autenticado.
- **Sesión persistente y segura**: los tokens se guardan en `expo-secure-store` en móvil, en `localStorage` en web, y en memoria como respaldo si el módulo nativo no está disponible.
- **Renovación automática del token**: si la API responde `invalid_token`, la app usa el `refresh_token` para obtener uno nuevo y repite la petición una sola vez; si falla, limpia la sesión.
- **CRUD de productos**:
  - Listado paginado (10 por página).
  - Búsqueda por nombre o descripción.
  - Crear y editar mediante un formulario con validaciones (nombre de 2 a 160 caracteres, descripción de hasta 5000, precio con máximo 2 decimales, stock entero ≥ 0).
  - La edición envía por `PATCH` solo los campos que cambiaron.
  - Eliminación con confirmación en la propia tarjeta.
  - Indicador de producto activo / inactivo.
- **Mensajes de error claros** en español, traducidos a partir de los códigos de error del backend.
- Tema claro/oscuro automático (`userInterfaceStyle: automatic`) y diseño responsivo con ancho máximo en pantallas grandes.

## Tecnologías

| Área | Herramientas |
| --- | --- |
| Framework | Expo SDK 54, React 19, React Native 0.81 (nueva arquitectura activada) |
| Navegación | Expo Router (rutas tipadas) |
| Estilos | NativeWind 4 + Tailwind CSS 3 |
| Íconos y fuentes | lucide-react-native, Inter (`@expo-google-fonts/inter`) |
| Almacenamiento | expo-secure-store, AsyncStorage |
| Lenguaje | TypeScript |
| Builds | EAS (Expo Application Services) |

## Estructura del proyecto

```
app-macedo/
└── macedo/
    ├── app/                  # Pantallas (Expo Router)
    │   ├── _layout.tsx       # Layout raíz: fuentes, splash y stack
    │   ├── index.tsx         # Login
    │   ├── signup.tsx        # Registro
    │   ├── home.tsx          # Inicio con saludo y acceso a productos
    │   └── products.tsx      # Listado, búsqueda y CRUD de productos
    ├── components/
    │   └── ProductCard.tsx   # Tarjeta de producto (editar / eliminar)
    ├── services/
    │   ├── api.ts            # Cliente HTTP, manejo de errores y refresh de token
    │   ├── auth.ts           # login, signup, getMe, logout
    │   └── products.ts       # listProducts, createProduct, updateProduct, deleteProduct
    ├── lib/
    │   ├── session.ts        # Guardado de tokens según plataforma
    │   └── greeting.ts       # Saludo según la hora
    ├── types/product.ts      # Tipos Product y ProductInput
    ├── hooks/                # useFrameworkReady
    ├── app.json              # Configuración de Expo
    └── eas.json              # Perfiles de build (development, preview, production)
```

## Backend / API

La app se conecta a una API REST. La URL base se toma de la variable de entorno `EXPO_PUBLIC_API_URL`; si no está definida, usa por defecto `https://backend-proyecto.n7softwares.com`.

Endpoints que utiliza:

| Método | Ruta | Uso |
| --- | --- | --- |
| `GET` | `/health` | Comprobar que el backend está activo |
| `POST` | `/api/v1/auth/signup` | Registro |
| `POST` | `/api/v1/auth/login` | Inicio de sesión |
| `POST` | `/api/v1/auth/refresh` | Renovar tokens |
| `GET` | `/api/v1/auth/me` | Datos del usuario autenticado |
| `POST` | `/api/v1/auth/logout` | Cerrar sesión |
| `GET` | `/api/v1/products` | Listar productos (`page`, `limit`, `search`, `active`) |
| `POST` | `/api/v1/products` | Crear producto |
| `PATCH` | `/api/v1/products/:id` | Editar producto |
| `DELETE` | `/api/v1/products/:id` | Eliminar producto |

Las rutas de productos y de sesión requieren el header `Authorization: Bearer <access_token>`.

## Cómo ejecutarlo

Requisitos: Node.js y npm. Para probar en celular, la app Expo Go o un development build.

```bash
# 1. Clonar e ingresar al proyecto
git clone https://github.com/hectorvillalba12/app-macedo.git
cd app-macedo/macedo

# 2. Instalar dependencias
npm install

# 3. (Opcional) Apuntar a otra API
export EXPO_PUBLIC_API_URL="https://tu-backend.com"

# 4. Iniciar en modo desarrollo
npm run dev
```

Desde la terminal de Expo puedes abrir la app en Android, iOS o web.

### Otros scripts

| Comando | Descripción |
| --- | --- |
| `npm run build:web` | Exporta la versión web |
| `npm run lint` | Ejecuta el linter de Expo |
| `npm run typecheck` | Verifica los tipos con TypeScript |

## Estado actual

Proyecto en desarrollo (inicialmente generado a partir de un starter de Bolt + Expo). Algunos elementos de la interfaz todavía no tienen funcionalidad conectada:

- El botón **Continuar con Google** del login.
- El enlace **¿Olvidaste tu contraseña?**
