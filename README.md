# Desarrollo de un Sistema de Información para el Restaurant "EL DORADO" en la provincia de ESPINAR – CUSCO

El presente proyecto consiste en el desarrollo de un sistema de información web para el Restaurant **“EL DORADO”**, ubicado en la calle Colón s/n, en Espinar – Cusco.

El sistema fue desarrollado utilizando Laravel y MySQL, aplicando la arquitectura MVC (Modelo-Vista-Controlador). Su finalidad es facilitar la administración del restaurante y mejorar el control de sus actividades diarias, dejando atrás los registros manuales que pueden ocasionar pérdidas de información o errores.

A través de esta plataforma, el personal puede registrar pedidos, controlar las ventas, administrar los productos e insumos, gestionar las mesas y consultar reportes de manera más ordenada y sencilla.

## Información Académica

- **Institución:** Instituto de Educación Superior Tecnológico Público “ESPINAR”.
- **Programa de Estudios:** Arquitectura de Plataformas y Servicios de Tecnologías de Información.
- **Docente:** Ing. Juan Carlos Quirita Llasa.
- **Autoras:** Delfina Taco Ancca y Wendy Lupaca Cardenas.

## Módulos y roles del sistema

El sistema cuenta con diferentes módulos, organizados de acuerdo con las funciones que realiza cada trabajador del restaurante.

Los roles considerados son: Administrador, Mozo, Cocina, Cajero y Limpieza.

### Principales módulos

- **Dashboard General:** Permite visualizar un resumen de las actividades del restaurante, como las ventas, pedidos, estado de las mesas y alertas de productos con poco stock.
- **Personal y Roles:** Facilita el registro y administración de los trabajadores, sus cuentas de acceso y los permisos según sus funciones.
- **Plano de Mesas:** Permite conocer el estado de cada mesa, identificando cuáles están disponibles, ocupadas, pendientes de limpieza o en mantenimiento.
- **Pedidos y Comandas:** Ayuda a registrar los pedidos de los clientes, indicando la mesa, los productos, las cantidades y las observaciones necesarias.
- **Cocina (KDS):** Permite que el personal de cocina visualice los pedidos y actualice su estado mientras prepara los platos.
- **Categorías, Productos e Insumos:** Sirve para organizar los productos de la carta, actualizar sus precios y llevar un mejor control de los insumos disponibles.
- **Ventas y Boletas:** Permite registrar los pagos, emitir boletas y actualizar el inventario según los productos vendidos.
- **Limpieza:** Facilita el control de las mesas que necesitan limpieza o desinfección, además del registro de novedades.
- **Reportes:** Permite consultar las ventas según fechas, revisar las boletas emitidas e identificar los productos más solicitados.

## Credenciales de acceso para las pruebas

Para comprobar el funcionamiento del sistema, se han creado cuentas de prueba para cada uno de los roles.

| Rol | Correo electrónico | Contraseña |
|---|---|---|
| Administrador | admin@eldorado.com | admin123 |
| Cajero | cajero@eldorado.com | 123456 |
| Mozo | mozo@eldorado.com | 123456 |
| Cocina | cocina@eldorado.com | 123456 |
| Limpieza | limpieza@eldorado.com | 123456 |

## Entorno y tecnologías utilizadas

- **Sistema operativo:** Windows 11.
- **Servidor local:** XAMPP.
- **Backend:** PHP 8.2 y Laravel.
- **Base de datos:** MySQL (MariaDB).
- **Frontend:** Blade, HTML5, CSS3, Bootstrap y JavaScript.
- **Editor de código:** Visual Studio Code.
- **Arquitectura:** Modelo-Vista-Controlador (MVC).

## Instalación y ejecución del sistema

Para ejecutar el proyecto en otra computadora, se deben seguir los siguientes pasos:

### 1. Descargar el proyecto

Clonar el repositorio desde GitHub y entrar a la carpeta del proyecto.

```bash
git clone https://github.com/delfi_arg/restaurante_el_dorado.git
cd restaurante_el_dorado
```

### 2. Instalar las dependencias

Ejecutar el siguiente comando para instalar los paquetes necesarios de Laravel.

```bash
composer install
```

### 3. Crear el archivo de configuración

Copiar el archivo de ejemplo para generar el archivo `.env`.

```bash
copy .env.example .env
```

### 4. Crear la base de datos

Ingresar a phpMyAdmin y crear una base de datos con el nombre:

```text
sistrst_dorado
```

### 5. Importar la base de datos

Dentro del proyecto, ingresar a la carpeta `database` y localizar el archivo `sistrst_dorado.sql`.

En phpMyAdmin:

1. Seleccionar la base de datos `sistrst_dorado`.
2. Entrar a la pestaña **Importar**.
3. Seleccionar el archivo `database/sistrst_dorado.sql`.
4. Hacer clic en **Importar** o **Continuar**.
5. Esperar a que finalice la importación.

### 6. Configurar la conexión

Abrir el archivo `.env` y verificar los datos de conexión a MySQL. Por ejemplo:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=sistrst_dorado
DB_USERNAME=root
DB_PASSWORD=
```

**Importante:** El puerto debe coincidir con el que tenga configurado MySQL en XAMPP. Si utiliza otro puerto, se debe cambiar el valor de `DB_PORT`.

### 7. Generar la clave de seguridad

Ejecutar el siguiente comando:

```bash
php artisan key:generate
```

### 8. Iniciar el sistema

Finalmente, ejecutar el servidor local de Laravel:

```bash
php artisan serve
```

Abrir el navegador e ingresar a:

http://127.0.0.1:8000

## Autoras

- Delfina Taco Ancca.
- Wendy Lupaca Cardenas.

**Instituto de Educación Superior Tecnológico Público Espinar – Cusco.**

**Proyecto académico – 2026.**
