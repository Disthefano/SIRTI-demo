# SIRTI · Versión alfa de demostración

**Sistema Integral de Respuesta Técnica a Incidencias**

> **Esta es una versión alfa, solo para demostración.** Usa una base de datos portátil y datos ficticios para que puedas probar sus funciones. No es la versión completa del sistema.

SIRTI es una aplicación web que reúne en un solo lugar las incidencias informáticas de una organización: las registra, las clasifica con un modelo de machine learning y acompaña su atención hasta resolverlas.

Está pensada para cualquier entidad con un equipo de soporte, sea una empresa, una institución educativa o un organismo público. Las áreas, las categorías, los plazos y el horario de atención se configuran según cada una.

## Tecnologías

| Parte | Tecnología |
| --- | --- |
| Web | Angular 21, TypeScript |
| API | Python 3.14, FastAPI, SQLAlchemy |
| Machine learning | scikit-learn: TF-IDF + Regresión Logística |
| Base de datos | SQL Server (versión completa), SQLite (demo) |

## Sobre el proyecto

En muchas organizaciones, los pedidos de soporte llegan en persona, por llamada o por mensaje. Sin un canal central, cuesta saber qué está pendiente, quién lo atiende y cuánto se demora.

SIRTI nació para ordenar ese proceso. Quien tiene un problema lo cuenta con sus propias palabras; el sistema sugiere de qué tipo es y el equipo de soporte decide, atiende y deja registro de cada paso. Así, el tiempo se dedica a resolver y no a buscar mensajes o armar reportes a mano.

Es un proyecto académico en desarrollo, hecho en equipo y programado con el apoyo de Claude Code.

## ¿Qué hace SIRTI?

- **Un solo canal:** cada persona reporta su problema y sigue su avance.
- **Categoría sugerida:** el modelo clasifica el texto en una de 8 categorías. El técnico la confirma o la corrige, y la sugerencia original se conserva aparte.
- **Prioridad y plazos:** la prioridad sale de la urgencia y el impacto. Los plazos se cuentan en horario de atención.
- **Trazabilidad:** cada caso guarda quién hizo qué y cuándo.
- **Indicadores automáticos:** tiempo medio de resolución, cumplimiento de plazos, precisión del modelo y otros cuatro, con reportes en PDF.
- **Permisos por perfil:** trabajador, técnico, supervisor y administrador ven solo lo que les corresponde.

## ¿Cómo funciona?

Las capturas muestran el sistema con datos ficticios.

### 1. El trabajador reporta el problema

![Formulario para reportar una incidencia](capturas/reportar.png)

### 2. El modelo sugiere la categoría y el supervisor asigna

El supervisor ve la categoría sugerida con su nivel de confianza, valida el impacto y asigna a un técnico.

![Incidencia con la categoría sugerida por el modelo](capturas/categoria_sugerida.png)

### 3. El técnico confirma o corrige

![El técnico confirma o corrige la categoría](capturas/tecnico_confirma.png)

### 4. Todo queda registrado

En este ejemplo, el modelo sugirió «Software» y el técnico corrigió la categoría a «Impresoras». Se conservan las dos.

![Incidencia corregida por el técnico](capturas/categoria_corregida.png)

El historial guarda cada paso, con fecha y responsable.

![Historial de la incidencia](capturas/historial.png)

### 5. Los indicadores se calculan solos

![Panel de indicadores](capturas/indicadores.png)

<details>
<summary><b>Ver más pantallas</b></summary>

**Inicio de sesión**

![Inicio de sesión](capturas/inicio_de_sesion.png)

**Panel del supervisor**

![Panel del supervisor](capturas/panel_supervisor.png)

**Parámetros: plazos, horario y matriz de prioridad**

![Parámetros](capturas/parametros.png)

</details>

## Descargar la demo

### [Descargar SIRTI-Demo-Alfa-0.1.zip](https://github.com/Disthefano/SIRTI-demo/releases/download/v0.1.0-alfa/SIRTI-Demo-Alfa-0.1.zip) (122 MB)

## Probar la demo

### Requisitos

- Windows 10 u 11 de 64 bits
- Navegador web (Edge, Firefox o Chrome)
- Unos 500 MB libres

### Pasos

1. Descarga el archivo ZIP.
2. Haz clic derecho en él y elige **Extraer todo**. Tarda unos minutos.
3. Abre la carpeta extraída y haz doble clic en **Abrir SIRTI Demo.exe**.
4. Espera a que se abra SIRTI. La primera vez puede tardar cerca de un minuto, porque crea los datos de ejemplo.
5. Entra con una de las cuentas de prueba.

> [!IMPORTANT]
> **Si aparece «Windows protegió su PC»:** es un aviso de Windows para los programas sin firma digital, como esta demo. Si confías en la descarga, elige *Más información* → *Ejecutar de todas formas*.

> [!NOTE]
> **También se abre una ventana negra:** es el sistema funcionando. Déjala abierta y ciérrala cuando termines.

### Cuentas de prueba

> [!TIP]
> ### Contraseña para todas las cuentas: `Demo2026`

| Usuario | Perfil | Qué puedes probar |
| --- | --- | --- |
| `DEMO-TRA` | Trabajador | Reportar un problema y confirmar la solución |
| `DEMO-SUP` | Supervisor | Validar el impacto, asignar y ver indicadores |
| `DEMO-TEC` | Técnico | Atender, confirmar o corregir la categoría y resolver |
| `DEMO-ADM` | Administrador | Usuarios, categorías, parámetros y auditoría |
