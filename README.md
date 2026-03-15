<div align="center">

# DatUSD

### Tus datos, tu precio, tu dinero

*Your data, your price, your money*

[![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://postgresql.org)
[![Vite](https://img.shields.io/badge/Vite_8-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev)
[![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white)](#)
[![Circle](https://img.shields.io/badge/Circle_API-00D395?style=flat-square&logo=circle&logoColor=white)](https://developers.circle.com)
[![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://vercel.com)
[![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)](https://railway.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

---

### [Probar la app en vivo](https://datusd.vercel.app)

---

[Documentacion API](docs/API.md) | [Arquitectura](docs/ARCHITECTURE.md) | [Modelo de negocio](docs/BUSINESS_MODEL.md)

</div>

---

## Que es DatUSD

DatUSD es un marketplace donde las personas toman el control de sus datos personales y los monetizan directamente. En vez de que las big tech vendan tu informacion sin que veas un centavo, DatUSD te permite decidir que datos compartir, a quien, y a que precio. Cobras en USDC (stablecoin 1:1 con el dolar) directamente en tu wallet.

El modelo es simple: completas tu perfil con datos demograficos, habitos digitales e intereses. El sistema calcula cuanto valen tus datos usando un modelo de tiers (T0 a T3) y los compradores (empresas de marketing, analytics, retail) te hacen ofertas. Vos decidis cuales aceptar. Cada venta se acredita en tu wallet y podes retirar a crypto, MercadoPago o cuenta bancaria.

DatUSD is a marketplace where people take control of their personal data and monetize it directly. Instead of big tech selling your information without you seeing a cent, DatUSD lets you decide what data to share, with whom, and at what price. You get paid in USDC (stablecoin pegged 1:1 to the dollar) directly to your wallet.

---

## Pantallas

| Dashboard | Mis Datos | Marketplace | Wallet |
|:---------:|:---------:|:-----------:|:------:|
| Motivador con valor estimado mensual/semanal/diario de tus datos | Editor de perfil con chips para apps, intereses, ubicacion y rutinas | Ofertas de compradores con seleccion batch, ordenamiento y badge "Mejor oferta" | Saldo USDC, historial de transacciones y retiros a crypto/MP/banco |

---

## Como funciona

```
1. REGISTRATE      Crea tu cuenta y obtene tu wallet USDC automaticamente
        |
2. COMPLETA        Llena tu perfil: edad, zona, apps, intereses, habitos
        |
3. VENDE           Recibe ofertas de compradores y acepta las que quieras
        |
4. COBRA           Retira tus USDC a crypto, MercadoPago o banco
```

---

## Stack tecnologico

| Capa | Tecnologia |
|------|-----------|
| **Frontend** | React 19 + Vite 8 + Tailwind CSS 4 |
| **Backend** | Express 5 (Node.js) |
| **Base de datos** | PostgreSQL (Railway) |
| **Pagos** | Circle Programmable Wallets (USDC en Sepolia) |
| **Auth** | JWT + bcrypt |
| **Deploy** | Vercel (frontend + serverless API) + Railway (DB) |
| **PWA** | vite-plugin-pwa con service worker |

---

## Modelo de datos y tiers

Cada dato que el usuario comparte tiene un **tier** que determina su valor:

| Tier | Datos | Valor base | Ejemplo |
|------|-------|-----------|---------|
| **T0 - Gratis** | Datos anonimos agregados | $0 | Rango de edad, idioma |
| **T1 - Basico** | Datos demograficos | $0.50 - $2/mes | Zona, genero, edad exacta |
| **T2 - Intermedio** | Habitos digitales | $2 - $5/mes | Apps frecuentes, compras online, delivery |
| **T3 - Premium** | Ubicacion y rutinas | $5 - $15/mes | Ubicacion en tiempo real, rutinas diarias |

El valor total del perfil se calcula sumando los tiers activos. Los compradores pueden ofertar por encima o por debajo del precio minimo — el usuario siempre decide.

---

## Modelo de negocio

DatUSD cobra una **comision del 15%** sobre cada transaccion exitosa entre comprador y usuario.

- El usuario recibe el **85%** del precio acordado
- DatUSD retiene el **15%** como fee de plataforma
- Los retiros tienen comisiones segun el metodo (crypto: $0.01-$0.50, MercadoPago: $0.25, banco: $0.50)

Ver [modelo de negocio completo](docs/BUSINESS_MODEL.md) para proyecciones y unit economics.

---

## Variables de entorno necesarias

Para correr tu propia instancia necesitas estas variables (ver [.env.example](.env.example)):

```env
DATABASE_URL=postgresql://user:password@host:port/database
CIRCLE_API_KEY=TEST_API_KEY:...
CIRCLE_WALLET_SET_ID=tu-wallet-set-id
CIRCLE_USDC_TOKEN_ID=tu-token-id
CIRCLE_ENTITY_SECRET=tu-entity-secret-hex
JWT_SECRET=tu-secret-seguro
PORT=3001
FRONTEND_URL=http://localhost:5173
```

---

## Roadmap

- [ ] KYC simplificado para compradores verificados
- [ ] Marketplace real con compradores piloto (agencias, retailers)
- [ ] Dashboard de analytics para compradores
- [ ] Contratos inteligentes para automatizar pagos
- [ ] Soporte para mas stablecoins (USDT, DAI)
- [ ] App nativa (React Native)
- [ ] Sistema de reputacion para compradores
- [ ] Datos de wearables (salud, fitness) como T4
- [ ] Integracion con data brokers existentes
- [ ] Expansion a LATAM: Mexico, Colombia, Chile

---

## Documentacion

| Documento | Descripcion |
|-----------|-------------|
| [API Reference](docs/API.md) | Todos los endpoints con ejemplos de request y response |
| [Arquitectura](docs/ARCHITECTURE.md) | Diagrama de stack, flujo de datos y decisiones tecnicas |
| [Modelo de negocio](docs/BUSINESS_MODEL.md) | Unit economics, tiers y proyecciones |
| [Seguridad](SECURITY.md) | Politica de seguridad y reporte de vulnerabilidades |
| [Contribuir](CONTRIBUTING.md) | Guia para contribuidores |

---

## Licencia

[MIT](LICENSE) - Usa, modifica y distribuye libremente.

---

## Contacto / Compradores piloto

Si sos una empresa interesada en comprar datos de usuarios con consentimiento explicito y transparente:

- **GitHub**: [@cathackr](https://github.com/cathackr)

DatUSD busca compradores piloto en las categorias de marketing digital, retail analytics y movilidad urbana. El modelo garantiza consentimiento del usuario, transparencia total y precios justos.

---

<div align="center">

**DatUSD** - Porque tus datos valen, y vos deberias cobrar por ellos.

[Probar la app](https://datusd.vercel.app)

</div>
