# AxisCANDB - Conexión Sequelize 7 a SQL Server

Este proyecto implementa una conexión básica de Sequelize 7 a SQL Server 2022.

## Configuración

### Datos de conexión
- **Servidor**: `SINFOEC09\MSSQLSERVER01`
- **Puerto**: `1433`
- **Base de datos**: `AXISCAN`
- **Usuario**: `node_user`
- **Contraseña**: `12345`

## Instalación

```bash
npm install
```

## Uso

### Ejecutar la aplicación
```bash
npm start
```

### Modo desarrollo (con watch)
```bash
npm run dev
```

## Solución para certificados SSL autofirmados

Si encuentras el error `self-signed certificate`, puedes resolverlo de las siguientes maneras:

### Opción 1: Configurar SQL Server para aceptar conexiones sin SSL
En SQL Server Management Studio, ejecuta:

```sql
-- Habilitar conexiones TCP/IP sin SSL
EXEC sp_configure 'remote access', 1;
RECONFIGURE;
```

### Opción 2: Usar variables de entorno
Crea un archivo `.env` en la raíz del proyecto:

```env
DB_SERVER=SINFOEC09\MSSQLSERVER01
DB_PORT=1433
DB_NAME=AXISCAN
DB_USER=node_user
DB_PASSWORD=12345
NODE_ENV=development
```

### Opción 3: Configurar el certificado SSL en SQL Server
1. Abre SQL Server Configuration Manager
2. Ve a SQL Server Network Configuration
3. Habilita TCP/IP
4. Configura el certificado SSL apropiado

## Estructura del proyecto

```
AxisCANDB/
├── database/
│   └── connection.ts    # Configuración de Sequelize
├── models/
│   └── User.ts         # Modelos de datos
├── index.ts            # Archivo principal
├── package.json        # Dependencias
└── tsconfig.json       # Configuración de TypeScript
```

## Dependencias principales

- `@sequelize/core`: ^7.0.0-alpha.46
- `@sequelize/mssql`: ^7.0.0-alpha.46
- `mssql`: ^11.0.1
- `express`: ^4.18.2

## Notas importantes

- Este proyecto usa Sequelize 7 (versión alpha)
- La configuración está optimizada para desarrollo
- Para producción, considera habilitar SSL y usar certificados válidos # AxisCANDB
