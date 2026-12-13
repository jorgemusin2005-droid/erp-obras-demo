# ERP de Obras

Demo de portfolio de una aplicación web para empresas de instalaciones eléctricas. Reúne presupuestos, costes y cobros por obra en un mismo lugar, y cruza albaranes con facturas de proveedor para detectar diferencias.

**Tecnologías** · PHP 8.3, Laravel 13, Blade, SQLite, Vite, Tailwind CSS y PHPUnit.

## Recorrido de la demo

1. **Panel de operaciones.** Consulta la liquidez, los compromisos de pago y la evolución de ingresos y gastos en seis meses.
2. **Centro Cultural Horizonte.** Abre la obra `DEMO-104`, revisa su presupuesto por partidas y sigue los materiales, las horas, los gastos fijos prorrateados y los cobros hasta el margen neto.
3. **Facturas de proveedor.** Compara los estados de pago y localiza `FAC-DEMO-221`, que tiene una diferencia intencionada respecto a su albarán.

Las obras, clientes, proveedores, importes y documentos de las capturas son ficticios.

### Panel de operaciones

![Panel con indicadores de liquidez y gráficas de ingresos y gastos](docs/capturas/01-panel.jpg)

### Presupuesto por partidas

![Presupuesto del Centro Cultural Horizonte con sus tres partidas](docs/capturas/02-presupuesto.jpg)

### Seguimiento de una obra

![Ficha del Centro Cultural Horizonte con coste, margen y cobros](docs/capturas/03-obra.jpg)

### Facturas de proveedor

![Cinco facturas de ejemplo con sus estados, incluida una con descuadre](docs/capturas/04-facturas.jpg)

## Código para revisar

- [CostEngineeringService](app/Services/CostEngineeringService.php) calcula costes y margen por obra y distribuye los gastos fijos según presupuesto y duración.
- [FacturaProveedor](app/Models/FacturaProveedor.php) calcula la diferencia entre el importe de factura y sus albaranes, devoluciones y abonos.
- [PortfolioDemoSeeder](database/seeders/PortfolioDemoSeeder.php) genera el escenario de demostración en una SQLite local.
- [Pruebas funcionales](tests/Feature/) cubren el acceso por rol y flujos de edición de presupuestos, albaranes, proveedores y empleados.

## Ejecutar en local

Requisitos de la demo en Windows. PowerShell 7, PHP 8.3 actualizado con `pdo_sqlite`, Composer 2 y Node.js 24 LTS con npm. Composer comprueba las extensiones PHP adicionales.

Ejecuta estos comandos desde una extracción nueva o un clon.

```powershell
Copy-Item -LiteralPath .env.example -Destination .env
New-Item -ItemType File -Path database/database.sqlite | Out-Null
composer install
php artisan key:generate
php artisan migrate
php artisan db:seed --class=PortfolioDemoSeeder
npm ci
npm run build
```

En tu archivo `.env` local, asigna una clave propia y aleatoria a `ERP_ACCESS_KEY_ADMINISTRADOR`. A continuación, inicia el servidor local.

```powershell
php artisan serve --host=127.0.0.1 --port=8000
```

Abre [127.0.0.1:8000](http://127.0.0.1:8000), introduce tu clave y registra una cuenta ficticia, por ejemplo con `visita@example.com` y una contraseña nueva. Después podrás acceder con esa cuenta desde «Iniciar sesión».

```powershell
php artisan test
```

Esta versión está pensada para evaluación técnica en local con datos ficticios.
