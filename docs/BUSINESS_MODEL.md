# Modelo de negocio de DatUSD

## Propuesta de valor

### Para usuarios
Las personas generan datos valiosos todos los dias pero no reciben nada a cambio. DatUSD les devuelve el control: deciden que compartir, ven el precio, y cobran directamente en USDC.

### Para compradores
Acceso a datos de primera mano (first-party) con consentimiento explicito del usuario. Mejor calidad que data brokers tradicionales, compliance con regulaciones de privacidad, y precios transparentes.

---

## Revenue model

### Comision por transaccion: 15%

```
Ejemplo: comprador ofrece $10 por datos de un usuario

  Usuario recibe:    $8.50  (85%)
  DatUSD retiene:    $1.50  (15%)
```

### Comisiones de retiro

| Metodo | Comision | Notas |
|--------|----------|-------|
| Crypto (Polygon) | $0.01 | Gas fee minimo |
| Crypto (Ethereum) | $0.50 | Gas fee promedio |
| MercadoPago | $0.25 | Fee de procesamiento |
| Banco | $0.50 | Transferencia bancaria |

---

## Unit economics

### Por usuario (mensual)

| Metrica | Valor estimado |
|---------|---------------|
| Valor promedio de datos | $5 - $15/mes |
| Transacciones por mes | 2 - 5 |
| Revenue por usuario | $0.75 - $2.25/mes |
| Costo de infra por usuario | ~$0.02/mes |
| Margen bruto | ~95% |

### Proyeccion

| Usuarios activos | Revenue mensual | Revenue anual |
|----------------:|----------------:|--------------:|
| 1,000 | $1,500 | $18,000 |
| 10,000 | $15,000 | $180,000 |
| 100,000 | $150,000 | $1,800,000 |

---

## Categorias de datos y pricing

### Tier 0 - Gratis (valor para el ecosistema)
- Rango de edad (18-24, 25-34, etc.)
- Idioma
- Se usa para matching basico con compradores

### Tier 1 - Basico ($0.50 - $2/mes)
- Edad exacta
- Genero
- Zona/ciudad
- Ideal para segmentacion demografica

### Tier 2 - Intermedio ($2 - $5/mes)
- Apps que usa frecuentemente
- Frecuencia de compras online
- Uso de delivery
- Intereses y hobbies
- Ideal para targeting de ads y recomendaciones

### Tier 3 - Premium ($5 - $15/mes)
- Ubicacion en tiempo real
- Rutinas diarias
- Ideal para movilidad urbana, retail analytics, smart cities

---

## Compradores target

### Fase 1 - Piloto
- Agencias de marketing digital (LATAM)
- Startups de analytics y BI
- Retailers con programas de fidelizacion

### Fase 2 - Expansion
- Plataformas de publicidad programatica
- Empresas de movilidad (Uber, Cabify)
- Aseguradoras (datos de habitos)
- Inmobiliarias (datos de ubicacion)

### Fase 3 - Escala
- Data brokers tradicionales (como alternativa etica)
- Gobiernos (datos anonimizados para politicas publicas)
- Investigacion academica

---

## Ventajas competitivas

1. **Consentimiento explicito**: Cada venta requiere aprobacion del usuario
2. **Transparencia total**: El usuario ve quien compra, que dato, y a que precio
3. **Pagos en USDC**: Sin friccion bancaria, sin fronteras, sin inflacion
4. **LATAM first**: Disenado para mercados donde cada dolar importa
5. **Open source**: Auditabilidad y confianza

---

## Costos operativos

| Item | Costo mensual estimado |
|------|----------------------|
| Railway (PostgreSQL) | $5 - $20 |
| Vercel (hosting) | $0 - $20 |
| Circle API | Gratis (sandbox) / Variable (produccion) |
| Dominio | ~$1 |
| **Total** | **$6 - $41/mes** |

El modelo es capital-efficient: costos fijos bajos y margenes altos por transaccion.

---

## Riesgos y mitigacion

| Riesgo | Mitigacion |
|--------|-----------|
| Pocos compradores iniciales | Simulacion de marketplace + compradores piloto manuales |
| Regulaciones de datos | Consentimiento explicito + compliance by design |
| Competencia (Ocean Protocol, etc.) | Foco LATAM + UX simple + USDC vs tokens propios |
| Fraude (datos falsos) | Verificacion progresiva + reputation system |
| Volatilidad crypto | USDC es stablecoin 1:1 USD, sin volatilidad |
