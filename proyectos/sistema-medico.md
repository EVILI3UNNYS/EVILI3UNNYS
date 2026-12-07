# Sistema de gestión médica

Desarrollé una aplicación de escritorio para un consultorio donde dos médicos comparten una computadora en horarios distintos. Cada médico ingresa con su cuenta y puede consultar el expediente del paciente aunque el equipo esté sin conexión.

## De una consulta al expediente

1. El médico busca al paciente o crea su expediente.
2. Registra los antecedentes, la valoración y el tratamiento de la consulta.
3. Prepara la receta y genera un PDF para el paciente.
4. Si posteriormente corrige una consulta, el sistema conserva la versión anterior y el motivo del cambio.

## Decisiones de desarrollo

| Necesidad | Implementación |
| --- | --- |
| Trabajar en una sola PC | Interfaz en PySide6 y base de datos SQLite local, con SQLAlchemy para acceder a los registros. |
| Identificar cambios | Cuentas individuales y una bitácora para consultar acciones de creación y edición. |
| Respaldar los expedientes | Copias de la base de datos mediante la API de respaldo de SQLite. |
| Entregar una aplicación para Windows | Generación del instalador mediante GitHub Actions. |

**Estado del proyecto:** instalador de Windows generado. La validación con los médicos y la revisión de seguridad para el uso con datos clínicos reales están pendientes de confirmación.
