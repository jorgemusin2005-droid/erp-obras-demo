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

## Validación

La demo se ejecutó en local con una base de datos de ejemplo. Pasaron 13 pruebas que cubren el acceso por rol y flujos de edición de presupuestos, albaranes, proveedores y empleados.
