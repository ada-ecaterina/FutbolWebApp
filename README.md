# FutbolWebApp

Aplicación web móvil desarrollada en **DataFlex 25.0** y conectada a **MySQL 8.4** (esquema `futbol`) para la gestión de ligas, equipos, entrenadores, jugadores y posiciones.

## Módulos y vistas

| Entidad | Vistas | Descripción |
| :--- | :--- | :--- |
| **Ligas** | `Selectliga` / `Zoomliga` | Gestión de ligas y consulta de sus equipos asociados |
| **Equipos** | `Selectequipo` / `Zoomequipo` | Alta/edición de equipos con selección de liga |
| **Entrenadores** | `Selectentrenador` / `Zoomentrenador` | Ficha de entrenadores vinculados a un equipo |
| **Jugadores** | `Selectjugador` / `Zoomjugador` | Ficha de jugadores, equipo y acceso a posiciones |
| **Posiciones** | `Selectposicion` / `Zoomposicion` | Catálogo de posiciones en el campo |

El acceso principal se realiza desde `Dashboard.wo` mediante tarjetas para cada entidad y desde el menú superior (`oViewMenu`).

## Navegación implementada

- **Desde listas (`Select*`)**: apertura del formulario `Zoom` correspondiente en modo solo lectura y sincronización de título y migas de pan (*breadcrumb*).
- **Padre → Hijo**: desde `Zoomliga` se muestra el listado filtrado de equipos de la liga y el acceso directo al detalle.
- **Hijo → Padre**: botón de búsqueda (*prompt*) en `Zoomequipo` (liga) y en `Zoomentrenador` / `Zoomjugador` (equipo).
- **Relación N:M (`jugadorposicion`)**: navegación `Undefined` desde `Zoomjugador` hacia `Selectposicion`.

## Reglas de negocio y Data Dictionaries

- **Integridad de campos**: claves primarias protegidas (`Key_Field_State`), campos `NOT NULL` marcados como `DD_REQUIRED` y protección `DD_DISPLAYONLY` en campos no editables.
- **Validación de nacionalidades**: tabla de códigos `CodeType` / `CodeMast` (`NAC`) asociada a `entrenador.Nacionalidad` y `jugador.Nacionalidad` mediante `cWebCombo`.
- **Gestión de entrenador sin equipo (`NULL`)**: soporte de padre nulo (`ParentNullAllowed` + `DF_FIELD_IS_NULL` en `Attach_Main_File`) y botón **Despedir** en `Zoomentrenador`.
- **Control de cupo por liga**: actualización automática de `liga.Equipos` en `Backout` / `Update` de `cequipoDataDictionary` validando `liga.EquiposMax`.

## Requisitos y puesta en marcha

- **DataFlex 25.0** (Web Application Server).
- **MySQL 8.4** con la base de datos `futbol` importada y conector **MySQL ODBC 8.4**.

1. Configurar el origen ODBC `futbol` y comprobar la cadena en `Data/DFConnId.ini`.
2. Abrir `FutbolWebApp.sws` en DataFlex 25.0 Studio.
3. Compilar `WebApp.src` y ejecutar la aplicación web.