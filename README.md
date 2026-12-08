# SisTopos · Plataforma para la Cooperativa Totoperas del Istmo

Proyecto de Ingeniería de Software I · Equipo A

## Datos institucionales

| Dato | Valor |
|---|---|
| Universidad | Universidad del Istmo, Campus Ixtepec |
| Carrera | Ingeniería en Desarrollo de Software y Sistemas Inteligentes |
| Materia | Ingeniería de Software I (IDSSI-27) |
| Semestre y grupo | Quinto semestre · grupo 517 |
| Profesor | Florentino Ruiz Aquino |

## Integrantes

| Nombre completo | Matrícula | Usuario de GitHub | Rol |
|---|---|---|---|
| Cruz Guzmán Karla Yaneli | 0224170026 | [Nelycruzz](https://github.com/Nelycruzz) | Product Owner |
| Enriquez Rodriguez Jacqueline | 0224170027 | [enriquezrodriguezjacqueline-prog](https://github.com/enriquezrodriguezjacqueline-prog) | Arquitecta |
| Hernández Cabrera Jesús Manuel | 0224170031 | [jesushc117](https://github.com/jesushc117) | Scrum Master |
| Hernández Vásquez David | 0224170034 | [David1810d](https://github.com/David1810d) | Analista |
| Ojeda Carrasquedo Alexis | 0224170038 | [Alexis-Ojeda-Carrasquedo](https://github.com/Alexis-Ojeda-Carrasquedo) | Project Manager |
| López Espinosa Carlos Yozik | 0224170035 | [lopezespinosacarlosyozik-prog](https://github.com/lopezespinosacarlosyozik-prog) | Analista |

## Descripción

La Cooperativa Totoperas del Istmo produce totopos y los vende a tiendas, restaurantes y distribuidores. Hoy los pedidos llegan por WhatsApp o por llamada y se anotan a mano, por lo que algunos se pierden, se duplican o se entregan incompletos, y no hay información ordenada para planear la producción de cada socia, conocer el saldo de cada cliente ni comprobar las entregas.

SisTopos es una aplicación web responsiva que centraliza los pedidos, calcula los totales con el precio de cada tipo de cliente y la producción requerida por fecha, y en fases posteriores asigna la producción a las socias, las entregas a los repartidores, la cobranza y los reportes.

## Objetivos

**Objetivo general:** centralizar la información de pedidos, producción, entregas, cobros y liquidaciones para reducir errores y facilitar su seguimiento.

**Objetivos específicos** (con su indicador y meta en la sección 3.2 del documento):

- Reducir errores en la gestión de pedidos: menos de 2 pedidos con error, incompletos o no entregados al mes.
- Reducir el tiempo de cálculo de las liquidaciones semanales a menos de 30 minutos.
- Facilitar la consulta del saldo de cada cliente: disponible en cualquier momento.
- Aumentar la evidencia de las entregas: 95 % o más con comprobante registrado.

## Tecnologías previstas

El proyecto está en la Fase 1 (análisis y diseño); todavía no hay código. Según la sección 4.3.2 del documento:

- Aplicación web responsiva para computadora y celulares Android de gama baja.
- Base de datos MySQL (diseño preliminar; el modelo está en la sección 6.2).
- Solo herramientas gratuitas, de código abierto o con plan educativo.
- La pila tecnológica definitiva se documentará en los ADR de la sección 7.3.

Diagramas: PlantUML y Graphviz (fuentes en `docs/diagramas/`).

## Requisitos previos, instalación y uso

Pendiente para el Release v0.1.0 (Fase 2), cuando exista el código.

## Estructura del repositorio

```
.
├── README.md
├── .gitignore
└── docs/
    ├── entregas/      Documento del proyecto (SRS) por versión, en .docx y .pdf, y entregables de las Reviews
    ├── diagramas/     Fuentes editables de los diagramas (.puml y .dot) y sus imágenes
    ├── prototipos/    Prototipos de media fidelidad (31 ventanas)
    ├── pruebas/       Casos de prueba de aceptación
    ├── individuales/  Tareas individuales de cada integrante
    └── antecedentes/  Borradores y documentos de las primeras semanas
```

## Versión y fecha de entrega

| Versión del documento | Fecha | Corte |
|---|---|---|
| v1.1 | 07/12/2026 | Review 3 (segundo parcial) |

El historial completo de versiones está en el control de versiones del documento (`docs/entregas/`).

## Forma de trabajo

Cada tarea tiene su issue con responsable. Se trabaja en una rama creada desde el issue y se entrega con un pull request que lo cierra (`Closes #n`); otro integrante revisa y aprueba antes del merge.
