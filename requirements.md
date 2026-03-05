# Requisitos y Backlog — MediTrack

## 🔗 Tablero de Backlog

> **GitHub Projects:** [https://github.com/tu-usuario/meditrack/projects/1](https://github.com/users/MarialuisaAngel0/projects/3/views/1)

El backlog se gestiona en **GitHub Projects** con columnas: `To Do · In Progress · Done` y etiquetas de prioridad MoSCoW.

---

## 📋 Historias de Usuario — Backlog Completo

| ID | Historia de Usuario | Prioridad | Estado |
|----|---------------------|-----------|--------|
| US-01 | Como **paciente**, quiero registrarme con mi correo y contraseña para acceder al sistema | **Must** | To Do |
| US-02 | Como **paciente**, quiero agendar una cita seleccionando médico, fecha y hora disponibles para asegurar mi atención | **Must** | To Do |
| US-03 | Como **paciente**, quiero recibir un recordatorio automático 24h antes de mi cita para no olvidarla | **Must** | To Do |
| US-04 | Como **médico**, quiero ver mi agenda diaria/semanal para organizar mis consultas | **Must** | To Do |
| US-05 | Como **médico**, quiero registrar notas clínicas al finalizar cada consulta para mantener el expediente actualizado | **Should** | To Do |
| US-06 | Como **recepcionista**, quiero cancelar o reprogramar citas desde el panel para gestionar cambios de último momento | **Should** | To Do |
| US-07 | Como **administrador**, quiero ver reportes de asistencia y cancelaciones mensuales para tomar decisiones operativas | **Could** | To Do |
| US-08 | Como **paciente**, quiero consultar mi historial de citas pasadas y futuras para llevar seguimiento de mi atención | **Could** | To Do |

---

## ✅ Criterios de Aceptación Detallados

---

### US-01 · Registro de Paciente *(Must)*

**Historia:** Como paciente, quiero registrarme con mi correo y contraseña para acceder al sistema.

**Criterios de Aceptación:**

**Given** que soy un usuario nuevo sin cuenta,  
**When** ingreso un correo válido, una contraseña de mínimo 8 caracteres y confirmo mi contraseña,  
**Then** el sistema crea mi cuenta, me envía un correo de verificación y me redirige a la pantalla de confirmación.

**Given** que intento registrarme con un correo ya existente,  
**When** envío el formulario de registro,  
**Then** el sistema muestra el mensaje "Este correo ya está registrado" y no crea una cuenta duplicada.

**Criterios adicionales:**
- El campo de contraseña debe enmascararse por defecto con opción de mostrar
- El correo de verificación debe llegar en menos de 2 minutos

---

### US-02 · Agendamiento de Cita *(Must)*

**Historia:** Como paciente, quiero agendar una cita seleccionando médico, fecha y hora disponibles.

**Criterios de Aceptación:**

**Given** que estoy autenticado como paciente y selecciono un médico y especialidad,  
**When** elijo una fecha y hora disponible en el calendario y confirmo la cita,  
**Then** el sistema registra la cita, bloquea ese horario para otros pacientes y me muestra una confirmación con código de reserva.

**Given** que intento seleccionar un horario ya ocupado,  
**When** hago clic en ese bloque de tiempo,  
**Then** el sistema muestra ese horario como no disponible y no permite completar el agendamiento.

**Criterios adicionales:**
- El calendario debe mostrar solo horarios dentro de la jornada configurada por el médico
- La confirmación debe enviarse por correo en menos de 1 minuto tras el agendamiento

---

### US-03 · Recordatorio Automático *(Must)*

**Historia:** Como paciente, quiero recibir un recordatorio automático 24h antes de mi cita.

**Criterios de Aceptación:**

- El recordatorio debe enviarse exactamente 24 horas antes de la hora de la cita (± 5 min)
- El correo debe incluir: nombre del médico, fecha, hora, dirección de la sede y enlace para cancelar
- Si el paciente cancela desde el correo antes de 12h, se libera el horario automáticamente

---

### US-04 · Agenda del Médico *(Must)*

**Historia:** Como médico, quiero ver mi agenda diaria/semanal para organizar mis consultas.

**Criterios de Aceptación:**

**Given** que estoy autenticado como médico,  
**When** accedo a mi panel de agenda y selecciono la vista diaria o semanal,  
**Then** veo todas mis citas confirmadas con nombre del paciente, hora de inicio/fin y tipo de consulta.

**Given** que una cita es cancelada por el paciente,  
**When** el paciente confirma la cancelación,  
**Then** ese bloque desaparece de mi agenda en tiempo real sin necesidad de refrescar la página.

**Criterios adicionales:**
- La agenda debe actualizarse en tiempo real o con un máximo de 30 segundos de latencia
- El médico puede bloquear franjas horarias para reuniones o descanso

---

### US-05 · Expediente Clínico *(Should)*

**Historia:** Como médico, quiero registrar notas clínicas al finalizar cada consulta.

**Criterios de Aceptación:**
- El formulario de nota clínica incluye: motivo de consulta, diagnóstico (con código CIE-10), tratamiento y seguimiento
- La nota se guarda automáticamente cada 30 segundos mientras se edita
- Solo el médico tratante y médicos autorizados por el admin pueden ver el expediente

---

### US-06 · Gestión de Citas por Recepcionista *(Should)*

**Historia:** Como recepcionista, quiero cancelar o reprogramar citas desde el panel.

**Criterios de Aceptación:**
- Al cancelar, el sistema envía notificación automática al paciente
- Al reprogramar, se muestra la disponibilidad actualizada del médico
- La acción queda registrada en el log de auditoría con fecha, hora y usuario que realizó el cambio

---

### US-07 · Reportes Administrativos *(Could)*

**Historia:** Como administrador, quiero ver reportes de asistencia y cancelaciones mensuales.

**Criterios de Aceptación:**
- El reporte muestra: total de citas, asistidas, canceladas y no-shows por mes
- Se puede filtrar por médico, sede o especialidad
- Exportable en formato CSV y PDF

---

### US-08 · Historial del Paciente *(Could)*

**Historia:** Como paciente, quiero consultar mi historial de citas pasadas y futuras.

**Criterios de Aceptación:**
- El historial muestra fecha, médico, especialidad y estado (asistida / cancelada / pendiente)
- Las citas futuras tienen opción de cancelar (hasta 12h antes)
- El historial está paginado (máx. 20 registros por página)

---

## 🎯 MVP Rationale

El MVP de MediTrack prioriza las historias **Must** (US-01 a US-04) porque representan el flujo mínimo que entrega valor real al negocio: un paciente puede registrarse, agendar una cita, recibir un recordatorio y el médico puede ver su agenda actualizada. Sin este ciclo completo, el sistema no resuelve el problema central (agendamiento caótico y pérdida de citas). Las historias **Should** (US-05, US-06) se incluirán en el segundo sprint porque agregan valor operativo significativo pero no bloquean el uso básico del sistema. Las historias **Could** (US-07, US-08) son mejoras de conveniencia que no son críticas para la adopción inicial y se abordarán solo si el equipo tiene capacidad disponible tras completar el núcleo funcional.
