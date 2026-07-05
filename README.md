# ⚽ GoalAPI — Centro de Prensa del Mundial (Semana 2: El VAR)
 
Seguimos sobre el mismo proyecto de la semana pasada. Hoy tu API
aprende a **corregir** y **eliminar** goles.
 
Tu trabajo sigue estando en `routes/goles.js`. No hace falta volver a
correr `pnpm init` ni reinstalar nada — el proyecto ya está listo.
 
---
 
## 🚀 Paso 1 — Levanta el servidor
 
```bash
pnpm dev
```
 
Si ves esto en la terminal, vas bien:
 
```text
GoalAPI corriendo en http://localhost:3000
```
 
---
 
## 📋 Paso 2 — Tus tickets de hoy
 
Todo lo que tienes que completar está en `routes/goles.js`. Cada ticket
tiene un comentario que explica qué debe hacer la ruta.
 
| Ticket | Método | Ruta | Qué debe hacer |
| :--- | :--- | :--- | :--- |
| **1** | `PUT` | `/goles/:id` | Corregir los datos de un gol existente |
| **2** | `DELETE` | `/goles/:id` | Anular (eliminar) un gol existente |
 
> [!IMPORTANT]
> Antes de reemplazar o eliminar, siempre hay que verificar que el gol
> exista. Si no existe, la ruta responde `404` — no se puede corregir
> ni anular algo que no está en el sistema.
 
---
 
## 🔥 Paso 3 — ¿Terminaste rápido? Rondas extra
 
Estas dos son opcionales, para quien termine los dos tickets
principales con tiempo de sobra. Usan métodos que ya conoces de
Fase 1 (`sort`, `reduce`) — nada nuevo, solo aplicarlos aquí.
 
| Extra | Método | Ruta | Qué debe hacer |
| :--- | :--- | :--- | :--- |
| **🔥 Extra 1** | `GET` | `/goles/ordenados` | Devolver los goles ordenados por minuto (menor a mayor) |
| **🔥 Extra 2** | `GET` | `/goles/estadisticas` | Devolver un objeto con el total de goles y el minuto del gol más tardío |
 
---
 
## 🧪 Paso 4 — Prueba cada ticket
 
Abre `test.http` y presiona **Send Request** encima de cada petición.
Si la ruta está bien hecha, verás el JSON en el panel de la derecha.
 
---
 
## 📁 Estructura del proyecto (sin cambios)
 
```text
goalapi/
├── server.js               # Levanta el servidor (no tocar)
├── routes/
│   └── goles.js           # Aquí están tus tickets de hoy ✏️
├── data/
│   └── registros.js       # Los datos (no tocar)
├── test.http               # Peticiones para probar (actualizado)
└── package.json
```
 
> [!IMPORTANT]
> Solo necesitas editar `routes/goles.js`. El resto ya está listo.