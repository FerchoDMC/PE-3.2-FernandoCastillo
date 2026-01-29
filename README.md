# PE-3.2: Sistema de Gestión Financiera con RLS y MCP

## 📋 Descripción

Este proyecto es una **API REST segura** para la gestión de registros financieros personales que implementa **Row-Level Security (RLS)** y **auditoria automática** utilizando MySQL 8.0+ y Fastify. Además, incluye un **servidor MCP (Model Context Protocol)** que permite a agentes de IA consultar datos financieros de forma segura respetando las políticas de RLS.

## 🎯 Características Principales

- ✅ **Autenticación JWT** - Sistema de login y registro con tokens seguros
- ✅ **Row-Level Security (RLS)** - Los usuarios solo pueden ver y modificar sus propios registros
- ✅ **Auditoría Automática** - Todos los cambios son registrados mediante triggers de base de datos
- ✅ **Servidor MCP** - Integración con agentes de IA para consultas financieras seguras
- ✅ **Roles de Usuario** - Administradores con acceso completo, usuarios regulares con acceso limitado
- ✅ **Validación de Datos** - Esquemas de validación con Zod
- ✅ **CORS Habilitado** - Configurado para integraciones frontend

## 🏗️ Arquitectura del Sistema

### Componentes Principales

```
├── src/
│   ├── server.js              # Servidor principal de la API REST
│   ├── mcp.server.js         # Servidor MCP para agentes de IA
│   ├── config/
│   │   └── database.js       # Configuración de conexión a MySQL
│   ├── middleware/
│   │   └── rls.js           # Implementación de Row-Level Security
│   ├── plugin/
│   │   └── auth.js          # Plugin de autenticación JWT
│   └── routes/
│       ├── auth.routes.js    # Rutas de autenticación (login/register)
│       ├── record.routes.js  # Rutas CRUD de registros financieros
│       └── audit.routes.js   # Rutas de consulta de auditoría
├── database/
│   ├── schema.sql            # Esquema inicial de base de datos
│   └── update_db_pe32.sql    # Script de actualización para RLS y MCP
└── assets/                   # Capturas de pantalla y documentación visual
```

## 🖼️ Capturas de Pantalla

### Configuración de la Base de Datos
![Script de Configuración](assets/script.png)

### Creación de la Instancia MySQL
![Instancia de Base de Datos](assets/instance.png)

### Resultado de Consultas MCP
![Resultado MCP](assets/result-mcp.png)

## 🔧 Tecnologías Utilizadas

- **Node.js** - Runtime de JavaScript
- **Fastify** (v5.7.1) - Framework web de alto rendimiento
- **MySQL 8.0+** - Sistema de gestión de base de datos
- **JWT** - Autenticación basada en tokens
- **Bcrypt.js** - Hashing de contraseñas
- **Zod** - Validación de esquemas
- **MCP SDK** - Protocol de comunicación con agentes de IA
- **Dotenv** - Gestión de variables de entorno

## 🚀 Instalación y Configuración

### Prerrequisitos

- Node.js v16+ instalado
- MySQL 8.0+ configurado y ejecutándose
- npm o yarn

### Paso 1: Clonar el repositorio

```bash
git clone <url-del-repositorio>
cd PE-3.2-FernandoCastillo
```

### Paso 2: Instalar dependencias


### Paso 3: Configurar variables de entorno

Crear un archivo `.env` en la raíz del proyecto con el siguiente contenido:
DB_USER=root
DB_PASS=tu_contraseña
DB_NAME=pe31_rls


### Paso 5: Iniciar el servidor

**Modo producción:**
npm start
```

**Modo desarrollo:**

### Paso 6: Iniciar servidor MCP (opcional)

```bash
node src/mcp.server.js
```

## 📡 API Endpoints

### Autenticación

#### Registro de Usuario
```http
POST /api/auth/register
Content-Type: application/json

{
  "username": "usuario123",
  "password": "contraseña_segura"
}
```

#### Login
```http
POST /api/auth/login
Content-Type: application/json

{
  "username": "usuario123",
  "password": "contraseña_segura"
}
```

**Respuesta:**
```json
{
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "username": "usuario123",
    "role": "user"
  }
}
```

### Registros Financieros (Requiere autenticación)

Todas las siguientes rutas requieren el header:
```
Authorization: Bearer <token>
```

#### Obtener Registros (con RLS)
```http
GET /api/records
```

**Respuesta:**
```json
{
  "message": "Registros obtenidos con RLS",
  "userId": 1,
  "rlsFilter": "user_id = 1",
  "count": 5,
  "records": [
    {
      "id": 1,
      "user_id": 1,
      "description": "Salario mensual",
      "amount": 3000.00,
      "category": "income",
      "created_at": "2024-01-15T10:30:00.000Z"
    }
  ]
}
```

#### Crear Registro
```http
POST /api/records
Content-Type: application/json

{
  "description": "Compra de comestibles",
  "amount": 150.50,
  "category": "expense"
}
```

#### Actualizar Registro
```http
PUT /api/records/:id
Content-Type: application/json

{
  "description": "Compra de comestibles actualizada",
  "amount": 175.00,
  "category": "expense"
}
```

#### Eliminar Registro
```http
DELETE /api/records/:id
```

### Auditoría

#### Obtener Logs de Auditoría
```http
GET /api/audit
```

## 🔒 Row-Level Security (RLS)

### ¿Cómo funciona?

El sistema implementa RLS en la capa de aplicación mediante middleware:

1. **Usuario Regular**: Solo puede ver y modificar registros donde `user_id` coincide con su ID
2. **Administrador**: Tiene acceso completo a todos los registros

```javascript
// Ejemplo de filter RLS
function buildRLSFilter(user) {
    if (user.role === "admin") {
        return { clause: "1=1", params: [] };  // Sin restricciones
    }
    return { clause: "user_id = ?", params: [user.id] };  // Filtrado por usuario
}
```

### Verificación de Propiedad

Antes de permitir operaciones UPDATE o DELETE, el sistema verifica que el usuario sea propietario del registro:

```javascript
const isOwner = await verifyOwnership(request.user, id, 'financial_records');
if (!isOwner) {
    return reply.status(403).send({ message: 'Acceso denegado' });
}
```

## 🤖 Servidor MCP (Model Context Protocol)

El servidor MCP permite que agentes de IA consulten datos financieros de forma segura respetando RLS mediante una **vista segura** en la base de datos.

### Herramientas Disponibles

#### `db_readonly`
Permite consultas seguras de solo lectura:

**Operaciones:**
- `balance` - Obtener balance total de la cuenta
- `get_last_transactions` - Obtener últimas 5 transacciones

### Seguridad MCP

1. **Usuario dedicado**: `mcp_agent` con permisos limitados
2. **Vista segura**: Solo accede a `financial_records_secure` 
3. **RLS a nivel de DB**: La vista filtra por `@app_current_user_id`
4. **Solo lectura**: El agente NO puede modificar datos

```sql
-- Vista segura con RLS
CREATE OR REPLACE VIEW financial_records_secure AS
SELECT * 
FROM financial_records 
WHERE user_id = get_current_app_user_id();
```

### Uso del Servidor MCP

Antes de cualquier consulta, el servidor establece la identidad del usuario:

```javascript
await connection.execute(
    "SET @app_current_user_id = ?", 
    [account_id]
);
```

Esto asegura que las consultas a través de la vista `financial_records_secure` solo retornen datos del usuario especificado.

## 📊 Sistema de Auditoría

Todos los cambios en `financial_records` son capturados automáticamente mediante **triggers de base de datos**.

### Operaciones Auditadas

- ✅ INSERT - Guarda los nuevos datos
- ✅ UPDATE - Guarda datos anteriores y nuevos
- ✅ DELETE - Guarda los datos eliminados

### Información Capturada

```json
{
  "id": 1,
  "table_name": "financial_records",
  "record_id": 5,
  "operation": "UPDATE",
  "old_data": {
    "user_id": 1,
    "description": "Compra original",
    "amount": 100.00,
    "category": "expense"
  },
  "new_data": {
    "user_id": 1,
    "description": "Compra actualizada",
    "amount": 150.00,
    "category": "expense"
  },
  "db_user": "root@localhost",
  "created_at": "2024-01-15T14:30:00.000Z"
}
```

## 🛡️ Seguridad

### Medidas Implementadas

1. **Hashing de Contraseñas**: Bcrypt con 10 rounds de salt
2. **JWT Tokens**: Firmados con secreto, expiración de 1 hora
3. **RLS en Aplicación**: Filtrado automático por usuario
4. **RLS en Base de Datos**: Vista segura para MCP
5. **Validación de Entrada**: Esquemas Zod y validaciones Fastify
6. **Auditoría Completa**: Logs inmutables de todas las operaciones
7. **Separación de Usuarios DB**: Usuario MCP con permisos mínimos
8. **Verificación de Propiedad**: Validación antes de UPDATE/DELETE

## 📝 Estructura de Base de Datos

### Tabla: `users`
```sql
- id (INT, PK, AUTO_INCREMENT)
- username (VARCHAR(50), UNIQUE)
- password_hash (VARCHAR(255))
- role (ENUM: 'admin', 'user')
- created_at (TIMESTAMP)
- updated_at (TIMESTAMP)
```

### Tabla: `financial_records`
```sql
- id (INT, PK, AUTO_INCREMENT)
- user_id (INT, FK → users.id)
- description (VARCHAR(255))
- amount (DECIMAL(10,2))
- category (ENUM: 'income', 'expense')
- created_at (TIMESTAMP)
- updated_at (TIMESTAMP)
```

### Tabla: `audit_logs`
```sql
- id (INT, PK, AUTO_INCREMENT)
- table_name (VARCHAR(50))
- record_id (INT)
- operation (ENUM: 'INSERT', 'UPDATE', 'DELETE')
- old_data (JSON)
- new_data (JSON)
- db_user (VARCHAR(100))
- app_user_id (INT)
- ip_address (VARCHAR(45))
- created_at (TIMESTAMP)
```

### Vista: `financial_records_secure`
Vista con RLS implementado para acceso seguro del agente MCP.

## 🧪 Testing

### Probar con cURL

**Registrar usuario:**
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","password":"test123"}'
```

**Login:**
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"testuser","password":"test123"}'
```

**Obtener registros (con token):**
```bash
curl -X GET http://localhost:3000/api/records \
  -H "Authorization: Bearer <tu_token>"
```

## 👤 Autor

**Fernando Castillo** (@ferchoDMC)

## 📄 Licencia

ISC License

---

**Nota**: Este proyecto fue desarrollado como parte de una práctica educativa sobre seguridad en bases de datos, implementación de RLS y integración con agentes de IA mediante el protocolo MCP.
