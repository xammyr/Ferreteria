# Ferretería Nasca - Guía de Ejecución

Este proyecto contiene el sistema completo de Ferretería Nasca integrado con IA:
- **Backend API**: Node.js + Express + Prisma ORM + PostgreSQL
- **Frontend Web**: React + Vite (Tienda para clientes)
- **Frontend Admin**: React + Vite (Panel de administración)
- **Chatbot WhatsApp**: Node.js + whatsapp-web.js + Claude Haiku + Yape

---

## Estado Actual de la Configuración

1. **Base de Datos PostgreSQL (18)**:
   - Nombre de base de datos: `ferreteria_nasca`
   - Extensión `uuid-ossp`: Instalada y activa.
   - Tablas y datos cargados desde `datos.sql`:
     - 75 Productos
     - 10 Categorías
     - 18 Ventas y sus detalles
     - Usuario Administrador creado: `admin@ferreteria.com` / `password`

2. **Variables de Entorno (`.env`)**:
   - `backend/.env`: Configurado con conexión a PostgreSQL en puerto 5432 y puerto 3001.
   - `chatbot/.env`: Configurado con API Key de Anthropic Claude, teléfono del admin y datos de Yape.

3. **Dependencias**:
   - Todas instaladas y Prisma Client generado (`npx prisma generate`).

---

## Cómo Iniciar el Proyecto

Abre **4 terminales** en VS Code (o PowerShell) y ejecuta un comando en cada una:

### Terminal 1: Backend (Debe iniciarse primero)
```powershell
cd backend
npm run dev
```
> Corre en: `http://localhost:3001`

---

### Terminal 2: Frontend Web (Tienda de Clientes)
```powershell
cd frontend-web
npm run dev
```
> Abre en tu navegador la URL que te indique (por ejemplo `http://localhost:5173`)

---

### Terminal 3: Frontend Admin (Panel de Administración)
```powershell
cd frontend-admin
npm run dev
```
> Abre en tu navegador (por ejemplo `http://localhost:5174` o la que indique)
> **Credenciales de acceso:**
> - **Correo:** `admin@ferreteria.com`
> - **Contraseña:** `password`

---

### Terminal 4: Chatbot de WhatsApp con IA
```powershell
cd chatbot
npm start
```
> 📲 **Vincular WhatsApp:**
> 1. Espera unos segundos a que aparezca el código QR en la consola de la terminal.
> 2. Abre WhatsApp en tu celular -> **Menú (o Ajustes) > Dispositivos vinculados > Vincular un dispositivo**.
> 3. Escanea el código QR que apareció en la pantalla.
> 4. Cuando se vincule, verás el mensaje: *"¡Bot de WhatsApp conectado! Ferri está listo para atender clientes"*.
