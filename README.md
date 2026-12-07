**RetailPro**

**📌 Descripción del proyecto**

**RetailPro** es un proyecto para analizar y explotar datos de un negocio retail mediante **consultas SQL**.  
Permite integrar información de varias tablas (por ejemplo: ventas, productos, clientes y categorías) y obtener reportes clave para el negocio, como:

- Facturación mensual (total facturado, cantidad de pedidos y ticket promedio)
- Ranking de productos (Top por total facturado, con unidades vendidas)
- Consolidación de datos mediante JOIN entre entidades del modelo

**🧱 Estructura de datos (modelo conceptual)**

El repositorio trabaja con un modelo relacional compuesto por tablas como:

- **ventas** (id_venta, fecha_venta, id_cliente, id_producto, cantidad, precio_unitario…)
- **clientes** (id_cliente, nombre, ciudad…)
- **productos** (id_producto, id_categoria, nombre_producto…)
- **categorías** (id_categoria, nombre_categoria…)

**🛠️ Herramientas usadas**

Este proyecto utiliza:

- **SQL** (consultas JOIN, agregaciones, ordenamientos y cálculos)
- Un motor SQL para ejecutar scripts (ej. **MySQL / PostgreSQL / SQL Server**)
- (Opcional) **IDE** para ejecutar consultas:
  - DBeaver / DataGrip / pgAdmin / MySQL Workbench (según tu caso)

*✅ Si me confirmas qué motor SQL usas (MySQL, PostgreSQL, SQL Server, etc.), puedo ajustar el README con comandos exactos.*

**▶️ Cómo ejecutar los scripts SQL**

**Requisitos**

1. Tener un motor SQL instalado/configurado.
2. Contar con una base de datos creada (por ejemplo: retailpro).
3. Tener las tablas cargadas (ventas, productos, clientes, categorías).

**Paso 1: Crear la base de datos (ejemplo)**

Depende del motor. Ejemplo genérico (ajustar según tu DB):

CREATE DATABASE retailpro;

**Paso 2: Seleccionar la base de datos**

**MySQL:**

USE retailpro;

**PostgreSQL:**

-- Conectarse a la DB y ejecutar en el contexto correcto

**Paso 3: Ejecutar el script SQL**

- Ubica el/los archivos .sql dentro del repositorio (por ejemplo en una carpeta como sql/ o scripts/).
- Ejecuta cada script en el orden indicado (si aplica).

**Opción A: Ejecutar desde una herramienta (recomendado)**

- Abrir el archivo .sql
- Click en “Run / Execute”
- Verificar que las tablas y vistas se creen correctamente

**Opción B: Ejecutar desde consola (según motor)**

**Ejemplo MySQL (si corresponde):**

mysql -u usuario -p retailpro < scripts/consulta.sql

**Ejemplo PostgreSQL (si corresponde):**

psql -U usuario -d retailpro -f scripts/consulta.sql

*✅ Para dejarlo perfecto, dime:*

- *Motor SQL (MySQL/PostgreSQL/SQL Server)*
- *Nombre de carpeta de scripts (si existe)*
- *Nombre de los archivos .sql principales*

**📈 Reportes / Consultas incluidas**

Algunas de las consultas que el proyecto soporta (según el modelo del repositorio):

- ✅ Consolidación de datos con INNER JOIN entre ventas, clientes, productos y categorías
- ✅ Cálculo de **total por venta**:
  - cantidad * precio_unitario AS total
- ✅ Agregaciones por mes:
  - SUM(total_facturado), COUNT(*), y cálculo de ticket promedio
- ✅ Ranking Top productos:
  - por total_facturado y con unidades_vendidas

**🤝 Contribuciones**

Las mejoras y contribuciones son bienvenidas.  
Si quieres proponer cambios, crea un **Pull Request** o abre un **Issue**.

**🔗 Links**

- Repositorio: https://github.com/SilvinaPampin
