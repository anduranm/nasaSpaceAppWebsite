# CLAUDE.md — nasaSpaceAppWebsite (Andromeda Insight)

> Sitio del equipo para el **NASA Space Apps Challenge**: página con texturas y modelos 3D servida
> por **Express**, más un formulario de contacto que manda correo por Gmail y guarda el mensaje en
> **MongoDB**.

**Resumen en el vault:** `Projects/nasaSpaceAppWebsite.md` en
`E:/OnWork/Obsidian Voult/Software Engineer enterprise-voult-obsidian`.

---

## 🧱 Stack

Express 4 · Mongoose 8 · Nodemailer 9 · dotenv · nodemon. Node **>= 24** por `engines`, pero el
`dockerfile` fija **`node:20.5.1`**.

## 🚀 Arranque

```bash
docker compose up --build     # -> http://localhost:8211
```

Sin Docker: `npm run dev`. El contenedor se llama `AndromedaInsightProject`.

- **Puerto 8211**, no 3000. El rango 8000-8099 está reservado para AISTRAEN, por eso lo propio vive
  en 82xx — igual que `personajes-magicos` en 8206.

## 🔑 Variables

Copiar `.env.example` a `.env`: `SMTP_USER`, `SMTP_PASS`, `CONTACT_TO`.
El `.env.example` va versionado **vacío a propósito** y lo dice adentro.

## 🧩 Cómo está armado

| Archivo | Qué hace |
|---|---|
| `src/index.js` | Sirve `src/public/` y monta la API |
| `src/api/sendEMail.js` | El formulario: nodemailer contra `smtp.gmail.com:587` |
| `src/schemas/emailSchema.js` | El mensaje también queda guardado en Mongo |
| `src/public/` | La página, con `.obj` y texturas |

## ⚠️ Trampas

- **Sin `SMTP_USER`/`SMTP_PASS` el endpoint devuelve 503**, no revienta. Está bien hecho, pero
  significa que un formulario «que no hace nada» casi siempre es el `.env`, no el código. Mirá los
  logs del contenedor antes de tocar `sendEMail.js`.
- **Gmail en el puerto 587 exige contraseña de aplicación**, no la del correo. Con la normal, la
  autenticación falla sin explicar por qué.
- El `dockerfile` monta `.` como volumen y corre `npm run dev`: es un compose **de desarrollo**.
  Para publicarlo hay que quitar el bind-mount y usar `npm start`.
- `node:20.5.1` está fijado (bien, nunca `latest`) pero es viejo. Si se sube de versión, revisar
  antes: en el ecosistema ya hubo un caso de una versión mayor rompiendo builds.
- `restart: no` en el compose, como manda la casa: este proyecto no arranca solo con Docker.

## 📌 Estado

**Pausado.** Último trabajo: 2026-08-25.
