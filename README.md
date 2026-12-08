# Plantfolio

App web instalable para identificar plantas con la cámara del celular y armar tu propio álbum de flora, con foco en la flora chilena.

**[Ver la demo](https://plantfolio-web.vercel.app)**

## Qué se puede hacer

- **Identificar una planta** a partir de una foto.
- **Guardar tus hallazgos en un álbum** y exportarlo a CSV.
- **Verlos en un mapa** y recorrer el catálogo y la galería.
- **Recordar el riego**, con alertas según el clima.
- **Cumplir desafíos de temporada** y desbloquear logros.
- **Instalarla como app** (PWA), con aviso cuando no hay conexión.

## Tecnologías

| Parte | Tecnologías |
|---|---|
| Aplicación | Next.js 16 (App Router), React 19, TypeScript |
| Interfaz | Tailwind CSS 3, Leaflet, PWA |
| Estado y datos en cliente | Zustand, TanStack Query |
| Datos | PostgreSQL en Neon, Prisma 7, validación con Zod |
| Servicios | Pl@ntNet (identificación), OpenWeather (clima), Cloudinary (fotos), Resend (correo) |
| Calidad y despliegue | Pruebas con el ejecutor de Node, GitHub Actions, Vercel |

## Decisiones técnicas

- **De app nativa a PWA.** Plantfolio nació en Expo. Pasarlo a la web evita depender de una tienda de aplicaciones.
- **Todo en un solo proyecto.** La API vive en los *route handlers* de Next.js, sin un backend aparte.
- **Límites de uso** en la identificación y en las cuentas, para cuidar las cuotas de los servicios externos y frenar abusos.
- **Cuentas con verificación por correo y aprobación manual**, y recuperación de contraseña.
- **Integración continua** que revisa el código, corre las pruebas y compila.

## Ejecutar en local

Necesitas Node.js 24, una base PostgreSQL en [Neon](https://neon.tech) y claves de los servicios listados en `.env.example`.

```bash
npm install
cp .env.example .env
npx prisma migrate deploy
npx prisma db seed
npm run dev
```

Completa el `.env` antes de preparar la base. La app queda en `http://localhost:3001`.

```bash
npm test
npm run lint
```

## Estructura

```
app/       pantallas y API
lib/       reglas de riego, logros, desafíos y acceso a servicios
prisma/    modelo de datos y carga inicial
tests/     pruebas
```

## Autor

**Iván Solís** · [Portafolio](https://dev.iasmtech.com) · [GitHub](https://github.com/IvanSolis2003)
