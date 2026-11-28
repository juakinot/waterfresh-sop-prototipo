# WaterFresh S&OP · prototipo

Prototipo navegable de la plataforma web propuesta para WaterFresh (CAICORT HNOS S.A.C.), trabajo final de Gestión de la Cadena de Suministro (UCSUR, 2026).

Implementa la propuesta del informe: un proceso S&OP con un registro común de pedidos, producción, stock, despachos y retornos de bidones.

## Vistas
- **Ventas:** registra pedidos llegados por WhatsApp, correo, teléfono o retiro (lectura del mensaje con IA simulada) y ve la carga de camiones de mañana.
- **Planta:** control de 10 minutos al inicio del turno (qué llenar y si alcanzan los insumos) y cierre del día.
- **Almacén:** kárdex automático, punto de pedido, stock de seguridad y cantidad económica de compra.
- **Gerencia:** alertas, ciclo S&OP (diario, semanal, mensual), indicadores, caja y base de datos.

## Uso
Abrir `index.html` en el navegador. No necesita servidor ni instalación.

## Aviso
Todos los datos son de ejemplo. La IA está simulada con reglas simples. Consumos, plazos, costos y capacidades son supuestos hasta medirlos en el piloto.
