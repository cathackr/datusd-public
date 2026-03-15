# Arquitectura tecnica de DatUSD

## Diagrama general

```
                          INTERNET
                             |
                     +--------------+
                     |    Vercel    |
                     |   (CDN/Edge) |
                     +--------------+
                      /            \
                     /              \
          +----------+          +-----------+
          | Frontend |          | Serverless|
          | React 19 |          |  Express  |
          | Vite 8   |          |  API      |
          | Tailwind |          |  /api/*   |
          +----------+          +-----------+
               |                     |
               |                     |
          HashRouter             JWT Auth
          PWA + SW              Middleware
                                     |
                          +----------+-----------+
                          |                      |
                  +-------+------+     +---------+--------+
                  |  PostgreSQL  |     |   Circle API     |
                  |   Railway    |     |   (Sandbox)      |
                  |              |     |                  |
                  | - users      |     | - Wallets        |
                  | - perfiles   |     | - Balances       |
                  | - wallets    |     | - Transfers      |
                  | - ofertas    |     | - USDC Sepolia   |
                  | - transacc.  |     |                  |
                  | - metodos    |     +------------------+
                  | - retiros    |
                  +--------------+
```

## Flujo de datos

### Registro de usuario

```
Cliente                API                    DB              Circle
  |                     |                      |                 |
  |-- POST /auth/reg -->|                      |                 |
  |                     |-- INSERT user ------->|                 |
  |                     |-- INSERT perfil ----->|                 |
  |                     |-- crearWallet() -------------------->|
  |                     |<---- wallet data --------------------|
  |                     |-- INSERT wallet ----->|                 |
  |                     |-- generarToken() --->|                 |
  |<-- { token, user, wallet } --              |                 |
```

### Aceptar oferta (marketplace)

```
Cliente                API                    DB
  |                     |                      |
  |-- POST /resolver -->|                      |
  |                     |-- SELECT oferta ---->|
  |                     |<---- oferta data ----|
  |                     |-- UPDATE estado ---->|
  |                     |-- INSERT transacc -->|
  |                     |-- UPDATE saldo ----->|
  |<-- { oferta } ------                      |
```

### Retiro de fondos

```
Cliente                API                    DB
  |                     |                      |
  |-- POST /retiro ---->|                      |
  |                     |-- SELECT wallet ---->|
  |                     |-- validar saldo      |
  |                     |-- INSERT retiro ---->|
  |                     |-- INSERT tx (-) ---->|
  |                     |-- UPDATE saldo ----->|
  |                     |-- UPDATE retiro ---->|
  |<-- { retiro, saldo }                      |
```

## Componentes del frontend

```
App.jsx
  |
  +-- HashRouter
       |
       +-- / .............. Dashboard.jsx    (valor estimado, motivador)
       +-- /datos ......... MisDatos.jsx     (editor de perfil con chips)
       +-- /marketplace ... Marketplace.jsx  (ofertas, batch, sort)
       +-- /wallet ........ Wallet.jsx       (saldo, transacciones, retiros)
       +-- /login ......... Login.jsx
       +-- /registro ...... Registro.jsx
```

## Estructura del backend

```
server/src/
  |
  +-- index.js              Express app + rutas
  |
  +-- db/schema.js          Pool PostgreSQL + CREATE TABLE + helpers
  |
  +-- middleware/
  |     +-- auth.js          JWT verify + generarToken()
  |
  +-- routes/
  |     +-- auth.js          /registro, /login, /me
  |     +-- perfil.js        GET/PUT perfil del usuario
  |     +-- ofertas.js       CRUD ofertas + batch + resolver
  |     +-- wallet.js        Saldo, transacciones, metodos, retiros
  |
  +-- services/
        +-- circle.js        Circle API: wallets, balances, transfers
        +-- valorPerfil.js   Calculo de valor por tiers
```

## Base de datos

### Tablas y relaciones

```
users (1) -----> (1) perfiles
  |
  +------------> (1) wallets
  |
  +------------> (N) transacciones
  |
  +------------> (N) ofertas
  |
  +------------> (N) metodos_cobro
  |
  +------------> (N) retiros
```

### Tipos de datos clave

- **IDs**: UUID v4 como TEXT
- **Timestamps**: TIMESTAMPTZ con default NOW()
- **Montos**: DOUBLE PRECISION
- **Booleans**: INTEGER (0/1) para compatibilidad
- **Arrays**: TEXT con JSON.stringify (apps_frecuentes, intereses)

## Decisiones tecnicas

| Decision | Razon |
|----------|-------|
| HashRouter | Vercel SPA: evita 404 en rutas directas |
| Express como serverless | Unica funcion /api que maneja todas las rutas |
| UUID v4 para IDs | Sin autoincrement, evita colisiones distribuidas |
| JWT sin refresh token | MVP simple, sesiones cortas |
| PostgreSQL en Railway | Persistencia real vs SQLite efimero en Vercel |
| USDC en Sepolia | Testnet gratuita para desarrollo |
| PWA | Experiencia nativa en mobile sin app store |

## Seguridad

- Passwords: bcrypt con 10 rounds de salt
- Auth: JWT Bearer token en header Authorization
- SQL: Queries parametrizadas con $N (sin concatenacion)
- CORS: Origen configurado por variable de entorno
- Secrets: Solo en .env, nunca en el codigo
- Circle: Entity secret cifrado con RSA-OAEP antes de cada request
