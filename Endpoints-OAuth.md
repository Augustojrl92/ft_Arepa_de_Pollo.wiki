# OAuth 42 + JWT API Wiki

Esta página documenta los endpoints de autenticación disponibles en el backend.

Base URL (dev):
- `http://localhost:8000`

Prefijo de auth:
- `/api/auth/`

---

## Resumen de Endpoints

- `GET /api/auth/42/login-url/`
- `GET /api/auth/42/login/`
- `GET /api/auth/42/callback/`
- `GET /api/auth/profile/`
- `POST /api/auth/token/refresh/`
- `POST /api/auth/logout/`

---

## 1) GET /api/auth/42/login-url/

Devuelve la URL de autorización de 42 para que el frontend controle la redirección.

### Auth
- Pública (`AllowAny`)

### Request
- Sin body

### Response 200
```json
{
  "authorize_url": "https://api.intra.42.fr/oauth/authorize?..."
}
```

### Errores
- `500` si falta configuración OAuth (`FT_CLIENT_ID` o `FT_REDIRECT_URI`).

---

## 2) GET /api/auth/42/login/

Redirige directamente al usuario a 42 OAuth.

### Auth
- Pública (`AllowAny`)

### Request
- Sin body

### Response
- `302 Redirect` a `https://api.intra.42.fr/oauth/authorize?...`

### Errores
- `500` si falta configuración OAuth.

---

## 3) GET /api/auth/42/callback/

Endpoint de retorno de 42. Intercambia `code` por token de 42, consulta `/v2/me`, sincroniza usuario y perfil local, y emite JWT.

### Auth
- Pública (`AllowAny`)

### Query Params
- `code` (required)
- `state` (required)

### Response 200
```json
{
  "access": "<jwt_access>",
  "refresh": "<jwt_refresh>",
  "user": {
    "id": 1,
    "username": "login42",
    "email": "user@example.com"
  },
  "profile_id": 1
}
```

### Errores comunes
- `400` `Authorization code not provided`
- `400` `Invalid OAuth state`
- `400` `Failed to obtain access token`
- `400` `Access token not found in response`
- `400` `Failed to fetch user data`
- `400` `Missing login in 42 payload`

Notas:
- El `code` OAuth es de un solo uso. Repetir la misma URL de callback suele fallar.
- El perfil `FortyTwoProfile` se crea o sincroniza en cada login.

---

## 4) GET /api/auth/profile/

Devuelve datos del perfil del usuario autenticado.

### Auth
- Requiere JWT (`IsAuthenticated`)
- Header:
  - `Authorization: Bearer <access_token>`

### Response 200
```json
{
  "intra_id": 123456,
  "intra_level": "8.42",
  "intra_wallet": 120,
  "login": "login42",
  "display_name": "User Name",
  "email": "user@example.com",
  "avatar_url": "https://...",
  "coalition": "..."
}
```

### Errores
- `401` si falta token o es inválido/expirado.
- `404` `Profile not found`.

---

## 5) POST /api/auth/token/refresh/

Renueva el `access` token usando `refresh` token.

### Auth
- Pública (`AllowAny`) pero requiere `refresh` válido en body.

### Request Body
```json
{
  "refresh": "<jwt_refresh>"
}
```

### Response 200
```json
{
  "access": "<new_jwt_access>"
}
```

### Errores
- `401` o `400` si el refresh es inválido/expirado.

---

## 6) POST /api/auth/logout/

Logout lógico para frontend.

### Auth
- Requiere JWT (`IsAuthenticated`)

### Request
- Sin body

### Response 200
```json
{
  "detail": "Logout successful. Remove tokens client-side."
}
```

### Nota importante
- En el estado actual, el backend no hace blacklist de refresh tokens.
- El frontend debe borrar `access` y `refresh` almacenados.

---

## Variables de Entorno Requeridas

En backend:
- `FT_CLIENT_ID`
- `FT_CLIENT_SECRET`
- `FT_REDIRECT_URI` (recomendado en dev: `http://localhost:8000/api/auth/42/callback/`)
- `FT_API_BASE_URL` (default: `https://api.intra.42.fr`)
- `SECRET_KEY` (recomendado >= 32 bytes)

---

## Ejemplos cURL

### Obtener login-url
```bash
curl -X GET http://localhost:8000/api/auth/42/login-url/
```

### Ver perfil (con access token)
```bash
curl -X GET http://localhost:8000/api/auth/profile/ \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

### Refrescar access token
```bash
curl -X POST http://localhost:8000/api/auth/token/refresh/ \
  -H "Content-Type: application/json" \
  -d '{"refresh":"<REFRESH_TOKEN>"}'
```

### Logout
```bash
curl -X POST http://localhost:8000/api/auth/logout/ \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

---

## Checklist de Integración Frontend

- Botón login redirige usando `login-url` o `login`.
- Callback procesa tokens solo una vez (no recargar URL con `code`).
- Guardar `access` y `refresh` en cliente (según estrategia de seguridad elegida).
- Interceptor para refrescar access cuando haya `401` por expiración.
- Logout borra tokens y limpia estado de sesión en UI.
