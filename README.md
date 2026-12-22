# Plan de estudios de Relaciones Internacionales — UCSF

Herramienta web para organizar el avance de la carrera: registrar el estado de las materias, cargar notas y consultar el promedio general.

**Autor:** [Andrés Lottersberger](https://github.com/andreslottersberger)

## Funcionalidades

- Materias organizadas por año.
- Tres estados por materia: **no cursada**, **en curso** y **aprobada**.
- Carga de notas para materias aprobadas.
- Contador de materias aprobadas.
- Promedio calculado con las notas de materias aprobadas que sean mayores o iguales a 4.
- Persistencia de estados y notas en el navegador mediante `localStorage`.

## Probar la herramienta

**[Abrir la demo](https://andreslottersberger.github.io/Plan-de-estudios-ucsf/plancitodeestudio.html)**. El avance queda guardado en el navegador desde el que la uses.

## Cómo usarlo

1. Descargá o cloná este repositorio.
2. Abrí [plancitodeestudio.html](plancitodeestudio.html) en un navegador.
3. Usá **Cambiar estado** para recorrer los tres estados de cada materia.
4. Al marcar una materia como aprobada, ingresá la nota.

El contador y el promedio se actualizan a medida que modificás el registro.

## Tecnologías y estructura

**HTML, CSS y JavaScript**, integrados en un único archivo. No requiere instalación de dependencias ni un servidor.

| Archivo | Contenido |
| --- | --- |
| [plancitodeestudio.html](plancitodeestudio.html) | Interfaz, estilos y lógica de la aplicación. |
| README.md | Presentación y guía de uso. |

## Almacenamiento y alcance

Los registros se guardan localmente en el navegador y origen desde el que se abre la herramienta. No se sincronizan entre dispositivos. Borrar los datos del navegador puede eliminar el avance guardado.

Es un proyecto personal para seguimiento académico. El listado refleja la versión del plan incorporada al código y debe contrastarse con el plan vigente y el historial oficial de la universidad. El promedio es orientativo.

## Sobre el proyecto

Nació de una necesidad propia como estudiante de Relaciones Internacionales: visualizar y organizar el progreso de la carrera con una herramienta sencilla.

[Ver otros proyectos de Andrés](https://github.com/andreslottersberger)
