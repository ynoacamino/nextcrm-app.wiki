# Módulos seleccionados

## Criterios de selección

Los módulos serán seleccionados considerando los siguientes criterios:

- Presencia de lógica de negocio.
- Posibilidad de ser probados de forma aislada.
- Importancia dentro del funcionamiento del sistema.
- Existencia de validaciones o transformación de datos.
- Complejidad adecuada para aplicar pruebas unitarias.
- Relación con funcionalidades principales del sistema.

## Módulos candidatos

De manera inicial, se consideran los siguientes módulos candidatos:

| Módulo | Motivo de selección | Estado |
|---|---|---|
| Autenticación | Puede incluir validaciones de acceso, sesiones o credenciales | Por revisar |
| Clientes / contactos | Es parte central de un CRM y puede incluir validación de datos | Por revisar |
| Oportunidades / gestión comercial | Puede contener reglas internas del negocio | Por revisar |
| Validaciones de formularios | Permite probar entradas válidas, inválidas y casos límite | Por revisar |
| Servicios internos o funciones auxiliares | Son adecuados para pruebas unitarias aisladas | Por revisar |

## Observación

La selección final de módulos será ajustada luego de revisar con mayor detalle la estructura interna del repositorio y las funcionalidades disponibles para prueba.