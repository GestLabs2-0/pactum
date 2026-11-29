# Guión de Pitch — Pactum (3 minutos)

> **Duración estimada:** ~3:00 min (~420 palabras a un ritmo de ~140 palabras/minuto).

---

## 1. El problema (0:00 – 0:30)

Cuando dos partes que no se conocen cierran un trato —un flete, una renta temporal, un servicio freelance o una tarea entre agentes autónomos— siempre enfrentan el mismo dilema: o pagan comisiones altas a un intermediario centralizado que custodia el dinero de forma opaca, o asumen el riesgo de que la otra parte no cumpla. Hoy, la confianza digital sigue dependiendo de terceros.

---

## 2. La solución: Pactum (0:30 – 1:05)

Para resolver esto construimos **Pactum**: un protocolo programable de escrow, marketplaces y resolución de disputas sobre **Solana**, liquidado en **USDC**.

En Pactum nadie custodia tu dinero de forma discrecional. Los fondos del acuerdo y los bonos de garantía se bloquean en bóvedas PDA auditables en la blockchain, y solo se liberan cuando se cumplen las reglas pactadas.

---

## 3. Cómo funciona (1:05 – 1:50)

El protocolo se adapta a cualquier vertical mediante dos modelos de acuerdo:

- **Acuerdos por hitos (`Fixed`):** ideales para desarrollo, diseño o logística, donde cada pago se libera contra entregables verificables.
- **Reservas por rango de fechas (`DateRange`):** pensadas para rentas, espacios o equipos, con control de ocupación on-chain por día.

Además, cada participante —cliente, proveedor, juez o integrador— opera con reputación verificable e identidad privada mediante **Solana Attestation Service (SAS)**.

---

## 4. Resolución de disputas en 3 niveles (1:50 – 2:35)

¿Y qué pasa si algo sale mal? Ahí está nuestro mayor diferencial: un motor de disputas en tres capas:

1. **Negociación P2P:** ambas partes aportan evidencia y pueden resolver el conflicto directamente sin costos arbitrales.
2. **Jurado descentralizado con VRF:** si escala, el protocolo sortea aleatoriamente a 5 jueces con stake en USDC. Votan mediante **commit-reveal** para evitar sesgos: los jueces alineados con el consenso reciben recompensa, y los atípicos son penalizados mediante *slashing*.
3. **Modo Integrador o Híbrido:** si un marketplace prefiere arbitraje propio o no se forma jurado, el integrador resuelve y el fee de jurado se reembolsa.

---

## 5. Estado actual y cierre (2:35 – 3:00)

Pactum no es solo una idea: ya contamos con **cinco programas Anchor coordinados vía CPI desplegados en Solana Devnet**, SDKs TypeScript generados automáticamente con Codama, un backend indexador en NestJS y una aplicación web en Next.js con onboarding vía Privy.

Pactum convierte la confianza en infraestructura verificable para personas, plataformas y la nueva economía agéntica. Muchas gracias.
