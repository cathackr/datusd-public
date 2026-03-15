# Contribuir a DatUSD

Gracias por tu interes en contribuir. DatUSD es un proyecto open source y toda ayuda es bienvenida.

## Como contribuir

### Reportar bugs

1. Verifica que el bug no fue reportado antes en [Issues](https://github.com/cathackr/datusd/issues)
2. Crea un issue nuevo con:
   - Descripcion clara del problema
   - Pasos para reproducirlo
   - Comportamiento esperado vs actual
   - Screenshots si aplica
   - Entorno (navegador, OS, version de Node)

### Proponer features

1. Abre un issue con el tag `feature-request`
2. Describe el caso de uso y por que seria util
3. Si podes, incluye mockups o diagramas

### Enviar codigo

1. Fork del repositorio
2. Crea una branch descriptiva: `fix/wallet-balance` o `feat/notifications`
3. Hace tus cambios siguiendo las convenciones del proyecto
4. Testa localmente con `npm run dev:full`
5. Commit con mensajes descriptivos en espanol o ingles
6. Abre un Pull Request contra `main`

## Convenciones de codigo

- **Frontend**: React funcional con hooks, Tailwind para estilos
- **Backend**: Express con async/await, PostgreSQL con parametros `$N`
- **Idioma del codigo**: Variables y funciones en espanol (camelCase), comentarios en espanol
- **Commits**: Descriptivos, presentes ("Agrega filtro de ofertas", no "Agregado filtro")

## Setup de desarrollo

```bash
git clone https://github.com/cathackr/datusd.git
cd datusd
npm install
cp .env.example .env
# Configurar .env con tu PostgreSQL y Circle API keys
npm run dev:full
```

## Estructura del proyecto

```
datusd/
  src/                  # Frontend React
    pages/              # Dashboard, MisDatos, Marketplace, Wallet
    lib/api.js          # Cliente API centralizado
  server/src/           # Backend Express
    routes/             # auth, perfil, ofertas, wallet
    services/           # Circle API, valoracion
    middleware/          # JWT auth
    db/schema.js        # PostgreSQL schema + helpers
  api/index.js          # Wrapper Vercel serverless
```

## Areas donde se necesita ayuda

- Tests unitarios y de integracion
- Internacionalizacion (i18n) para otros idiomas
- Accesibilidad (a11y)
- Documentacion
- Integracion con mas metodos de pago

## Codigo de conducta

Se profesional, respetuoso e inclusivo. Cualquier forma de acoso o discriminacion no sera tolerada.
