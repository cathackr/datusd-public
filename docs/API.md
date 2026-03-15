# DatUSD API Reference

Base URL: `https://datusd.vercel.app/api`

Todas las rutas protegidas requieren header:
```
Authorization: Bearer <jwt_token>
```

---

## Auth

### POST /api/auth/registro

Crea un nuevo usuario con wallet USDC.

**Request:**
```json
{
  "email": "usuario@email.com",
  "password": "mipassword123",
  "nombre": "Juan"
}
```

**Response (201):**
```json
{
  "token": "eyJhbGciOi...",
  "user": {
    "id": "d96d3ac8-4cc9-478a-b948-c6e25a8c3412",
    "email": "usuario@email.com",
    "nombre": "Juan"
  },
  "wallet": {
    "address": "0x1234...abcd",
    "blockchain": "ETH-SEPOLIA"
  }
}
```

**Errores:**
- `400` - Email y password requeridos / Password < 6 chars
- `409` - Email ya registrado

---

### POST /api/auth/login

**Request:**
```json
{
  "email": "usuario@email.com",
  "password": "mipassword123"
}
```

**Response (200):**
```json
{
  "token": "eyJhbGciOi...",
  "user": {
    "id": "d96d3ac8-...",
    "email": "usuario@email.com",
    "nombre": "Juan"
  }
}
```

**Errores:**
- `400` - Campos requeridos
- `401` - Credenciales invalidas

---

### GET /api/auth/me

Retorna el usuario autenticado.

**Response (200):**
```json
{
  "user": {
    "id": "d96d3ac8-...",
    "email": "usuario@email.com",
    "nombre": "Juan",
    "created_at": "2026-03-15T09:00:00.000Z"
  }
}
```

---

## Perfil

### GET /api/perfil

Retorna el perfil del usuario con su valoracion.

**Response (200):**
```json
{
  "perfil": {
    "edad": 28,
    "genero": "masculino",
    "zona": "CABA",
    "idioma": "es",
    "apps_frecuentes": ["Instagram", "MercadoLibre", "Spotify"],
    "compras_online": 3,
    "delivery": 2,
    "intereses": ["tecnologia", "musica", "deportes"],
    "comparte_ubicacion": true,
    "comparte_rutinas": false,
    "tier_demografia": 3,
    "tier_habitos": 2,
    "tier_intereses": 2,
    "tier_ubicacion": 1
  },
  "valoracion": {
    "total": 8.50,
    "categorias": [
      { "nombre": "Demografia", "valor": 2.00, "activa": true },
      { "nombre": "Habitos digitales", "valor": 3.50, "activa": true },
      { "nombre": "Intereses", "valor": 2.00, "activa": true },
      { "nombre": "Ubicacion", "valor": 1.00, "activa": false }
    ]
  }
}
```

---

### PUT /api/perfil

Actualiza campos del perfil. Todos los campos son opcionales (COALESCE).

**Request:**
```json
{
  "edad": 28,
  "genero": "masculino",
  "zona": "CABA",
  "apps_frecuentes": ["Instagram", "TikTok"],
  "comparte_ubicacion": true,
  "tier_ubicacion": 3
}
```

**Response (200):** Mismo formato que GET con perfil actualizado y nueva valoracion.

---

## Ofertas (Marketplace)

### GET /api/ofertas

Lista todas las ofertas del usuario.

**Response (200):**
```json
{
  "ofertas": [
    {
      "id": "abc-123",
      "comprador": "AdTech Corp",
      "categoria": "Habitos digitales",
      "precio_ofrecido": 4.25,
      "precio_minimo": 3.50,
      "estado": "pendiente",
      "created_at": "2026-03-15T10:00:00.000Z"
    }
  ]
}
```

---

### POST /api/ofertas/generar

Genera ofertas simuladas basadas en el perfil del usuario.

**Response (200):**
```json
{
  "ofertas": [
    {
      "id": "def-456",
      "comprador": "RetailMetrics",
      "categoria": "Demografia",
      "precio_ofrecido": 2.15,
      "precio_minimo": 2.00,
      "estado": "pendiente"
    }
  ]
}
```

---

### POST /api/ofertas/:id/resolver

Acepta o rechaza una oferta individual.

**Request:**
```json
{
  "accion": "aceptar"
}
```

**Response (200):**
```json
{
  "oferta": {
    "id": "abc-123",
    "comprador": "AdTech Corp",
    "categoria": "Habitos digitales",
    "precio_ofrecido": 4.25,
    "estado": "aceptada"
  }
}
```

Al aceptar: se crea una transaccion y se acredita el monto en la wallet.

---

### POST /api/ofertas/batch

Acepta multiples ofertas en una sola operacion.

**Request:**
```json
{
  "ids": ["abc-123", "def-456", "ghi-789"],
  "accion": "aceptar"
}
```

**Response (200):**
```json
{
  "resultados": [
    { "id": "abc-123", "estado": "aceptada", "monto": 4.25 },
    { "id": "def-456", "estado": "aceptada", "monto": 2.15 }
  ],
  "totalAcreditado": 6.40
}
```

---

## Wallet

### GET /api/wallet

Retorna saldo y totales de la wallet.

**Response (200):**
```json
{
  "wallet": {
    "address": "0x1234...abcd",
    "blockchain": "ETH-SEPOLIA",
    "saldo": 20.07,
    "total_ganado": 25.07,
    "total_retirado": 5.00
  }
}
```

---

### GET /api/wallet/transacciones

Ultimas 50 transacciones.

**Response (200):**
```json
{
  "transacciones": [
    {
      "id": "tx-001",
      "tipo": "venta",
      "descripcion": "Habitos digitales -> AdTech Corp",
      "monto": 4.25,
      "comprador": "AdTech Corp",
      "categoria": "Habitos digitales",
      "estado": "completada",
      "created_at": "2026-03-15T10:05:00.000Z"
    }
  ]
}
```

---

### POST /api/wallet/simular-pago

Simula un pago de un comprador (desarrollo).

**Request:**
```json
{
  "comprador": "TestCorp",
  "categoria": "Demografia",
  "monto": 5.00
}
```

**Response (200):**
```json
{
  "transaccion": {
    "id": "tx-002",
    "tipo": "venta",
    "monto": 5.00,
    "comprador": "TestCorp",
    "categoria": "Demografia"
  },
  "nuevo_saldo": 25.07
}
```

---

### GET /api/wallet/metodos

Lista metodos de cobro guardados.

**Response (200):**
```json
{
  "metodos": [
    {
      "id": "met-001",
      "tipo": "mercadopago",
      "nombre": "Mi MP",
      "destino": "usuario.mp",
      "red": null
    }
  ]
}
```

---

### POST /api/wallet/metodos

Guarda un nuevo metodo de cobro.

**Request:**
```json
{
  "tipo": "mercadopago",
  "nombre": "Mi MercadoPago",
  "destino": "mi.alias.mp"
}
```

Tipos validos: `crypto`, `mercadopago`, `banco`

Para crypto, `destino` debe ser una direccion EVM valida (0x + 40 hex chars).

**Response (201):**
```json
{
  "metodo": {
    "id": "met-002",
    "tipo": "mercadopago",
    "nombre": "Mi MercadoPago",
    "destino": "mi.alias.mp",
    "red": null
  }
}
```

---

### DELETE /api/wallet/metodos/:id

Elimina un metodo de cobro.

**Response (200):**
```json
{ "ok": true }
```

---

### GET /api/wallet/retiros

Historial de retiros.

**Response (200):**
```json
{
  "retiros": [
    {
      "id": "ret-001",
      "metodo": "mercadopago",
      "destino": "mi.alias.mp",
      "monto": 10.00,
      "comision": 0.25,
      "monto_neto": 9.75,
      "estado": "procesado",
      "created_at": "2026-03-15T11:00:00.000Z"
    }
  ]
}
```

---

### POST /api/wallet/retiro

Solicita un retiro de fondos.

**Request:**
```json
{
  "metodo": "mercadopago",
  "destino": "mi.alias.mp",
  "monto": 10.00
}
```

**Comisiones:**
| Metodo | Red | Comision |
|--------|-----|----------|
| crypto | Polygon | $0.01 |
| crypto | Otras | $0.50 |
| mercadopago | - | $0.25 |
| banco | - | $0.50 |

Monto minimo: $5 USDC

**Response (200):**
```json
{
  "retiro": {
    "id": "ret-002",
    "metodo": "mercadopago",
    "destino": "mi.alias.mp",
    "monto": 10.00,
    "comision": 0.25,
    "monto_neto": 9.75,
    "estado": "procesado"
  },
  "nuevo_saldo": 10.07
}
```

**Errores:**
- `400` - Campos requeridos / Metodo invalido / Monto < $5 / Saldo insuficiente / Direccion crypto invalida
- `404` - Wallet no encontrada

---

## Health Check

### GET /api/health

**Response (200):**
```json
{
  "status": "ok",
  "circle": {
    "conectado": true,
    "modo": "sandbox"
  }
}
```
