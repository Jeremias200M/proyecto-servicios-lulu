# Internet LULU — Laravel 11

## Instalación en Windows con WampServer y VS Code
1. Extraiga la carpeta proyecto_sistemas en C:\wamp64\www (o en otra carpeta local). No sobrescriba el proyecto anterior.
2. Inicie WampServer y compruebe que MySQL está activo. Seleccione PHP 8.2 o 8.3. En la terminal de VS Code, `php -v` y `php --ini` deben apuntar al PHP correcto. Si no, agregue la carpeta de PHP de Wamp al PATH de Windows y reinicie VS Code.
3. Habilite las extensiones PHP pdo_mysql, mbstring, openssl, fileinfo, curl, dom, xml, ctype, tokenizer y zip. Compruebe con `php -m`.
4. Abra phpMyAdmin (http://localhost/phpmyadmin), importe database/crear_base.sql o ejecute su contenido en SQL. Las tablas se crean con las migraciones de Laravel.
5. Abra la carpeta proyecto_sistemas en VS Code. El archivo .env ya está configurado para MySQL local, puerto 3306, usuario root sin contraseña. Ajuste DB_PORT, DB_USERNAME y DB_PASSWORD según su instalación.
6. En la terminal, desde la carpeta que contiene artisan, ejecute:

```bash
php artisan key:generate
php artisan config:clear
php artisan migrate --seed
php artisan serve
```

7. Abra http://127.0.0.1:8000. Correo: admin@lulu.local. Contraseña inicial: Lulu2026!Cambiar. Cambie la contraseña en Mi cuenta inmediatamente.
8. Cree primero un plan, luego un cliente y finalmente un pago. No se necesita npm: CSS local. Se incluye vendor del ZIP original. Si necesita reinstalar dependencias, instale Composer y ejecute `composer install` (no composer update).

## Alcance y decisiones
- Se reutiliza la estructura Laravel 11 del ZIP original; los módulos de eventos, estudiantes, operarios y asignaciones se sustituyen por los del negocio de internet. No se migra la base SQLite de la aplicación anterior.
- RF-001 a RF-005: registro, edición, eliminación confirmada, búsqueda y detalle de clientes. Los cinco campos del documento son obligatorios. Se añade relación con plan.
- RF-006 y REP-001: descarga PDF del cliente y servicio, sin dependencia externa.
- Pagos: una mensualidad completa por cliente y mes, en quetzales; el monto coincide con la tarifa vigente. No incluye pagos parciales. Recordatorios internos muestran clientes sin pago del mes actual, no envían SMS ni WhatsApp y no representan una fecha de mora pactada. Eliminar un cliente elimina sus pagos; eliminar un plan con clientes está bloqueado.
- Solo hay cuentas administrativas, sin registro público. Los criterios sobre formación y aprendizaje parecen corresponder a otro proyecto y no se implementan. El registro certificado se interpreta como registro validado, no certificación externa.
- No se garantiza disponibilidad 99% ni latencia inferior a 3 segundos sin pruebas en el servidor real. Laravel 11 se conserva por compatibilidad con el ZIP original; para producción debe actualizarse a una versión con soporte de seguridad.

## Verificación manual
Pruebe inicio de sesión incorrecto y correcto, acceso sin sesión, crear plan, cliente con campos vacíos, cliente válido, buscar nombre, editar, ver detalle, descargar PDF, registrar pago, intentar duplicar mes, consultar recordatorios, bloquear eliminación de plan asociado, eliminar cliente con confirmación y cerrar sesión.

No use migrate:fresh en una base con datos reales: elimina las tablas.
