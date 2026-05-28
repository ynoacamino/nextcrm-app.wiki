# Estrategia de pruebas unitarias

## Enfoque general

La estrategia de pruebas unitarias consistirá en seleccionar módulos específicos del sistema NextCRM y validar su comportamiento esperado mediante casos de prueba controlados.

Cada prueba buscará comprobar una unidad concreta del sistema, evitando depender de componentes externos cuando sea posible.

## Tipos de casos considerados

Se considerarán los siguientes tipos de casos:

- Casos válidos.
- Casos inválidos.
- Casos límite.
- Validaciones de campos obligatorios.
- Validaciones de formato.
- Comportamiento esperado ante entradas incorrectas.
- Manejo de errores o respuestas inesperadas.

## Priorización

Se priorizarán los componentes que tengan mayor impacto en el funcionamiento del sistema o que presenten mayor posibilidad de errores por lógica condicional, validaciones o manejo de datos.

## Flujo de trabajo

El flujo de trabajo será el siguiente:

1. Revisar la estructura del repositorio.
2. Identificar módulos candidatos.
3. Seleccionar funciones o servicios a evaluar.
4. Diseñar casos de prueba.
5. Implementar pruebas unitarias.
6. Ejecutar pruebas.
7. Registrar resultados y evidencias.
8. Documentar errores encontrados.