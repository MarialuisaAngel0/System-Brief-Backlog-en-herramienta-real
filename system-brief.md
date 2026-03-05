# System Brief — MediTrack

## 1. Visión del Sistema

**MediTrack** es una plataforma web SaaS para clínicas privadas medianas que centraliza la gestión de citas médicas, expedientes clínicos electrónicos y comunicación interna. Su objetivo es eliminar la fragmentación de herramientas (papel, WhatsApp, Excel) que genera errores operativos, pérdida de datos clínicos y mala experiencia del paciente.

---

## 2. Declaración del Problema

> Las clínicas privadas medianas operan con procesos manuales o herramientas no integradas que provocan cancelaciones sin aviso, pérdida de historial clínico, errores de agendamiento y exposición de datos sensibles. No existe una solución asequible, en español y adaptada al contexto latinoamericano que resuelva estos problemas de forma integral.

---

## 3. Stakeholders

| Stakeholder | Interés principal | Nivel de influencia |
|-------------|-------------------|---------------------|
| Paciente | Agendar fácil, ver historial, recibir recordatorios | Alto |
| Médico/Especialista | Gestionar agenda, registrar consultas, acceder a expedientes | Alto |
| Recepcionista | Administrar citas, confirmar asistencia, cobros | Medio |
| Administrador de clínica | Reportes, configuración, gestión de usuarios | Alto |
| Equipo de TI interno | Seguridad, integraciones, mantenimiento | Medio |

---

## 4. Alcance del Sistema (Scope)

### ✅ EN ALCANCE

- Registro y autenticación de pacientes, médicos y personal administrativo
- Agenda médica con visualización diaria/semanal/mensual
- Agendamiento de citas por paciente (autoservicio) y por recepcionista
- Notificaciones automáticas por correo/SMS (confirmación y recordatorio)
- Expediente clínico electrónico (notas de consulta, diagnósticos, recetas)
- Búsqueda de historial del paciente por médico autorizado
- Panel administrativo con reportes básicos (asistencia, cancelaciones)
- Soporte multi-sede (una clínica, varias sucursales)

### ❌ FUERA DE ALCANCE (Won't Have — por ahora)

- Telemedicina / videoconsultas integradas
- Facturación electrónica fiscal (integración SAT/SRI)
- App móvil nativa (iOS/Android) — solo web responsiva
- Integración con laboratorios o farmacias externas
- Inteligencia artificial para diagnóstico asistido
- Marketplace de médicos público

---

## 5. Diagrama de Contexto del Sistema

```mermaid
C4Context
    title Diagrama de Contexto — MediTrack

    Person(paciente, "Paciente", "Agenda citas y consulta su historial clínico")
    Person(medico, "Médico", "Gestiona agenda y registra expedientes")
    Person(recep, "Recepcionista", "Administra citas y confirmaciones")
    Person(admin, "Administrador", "Configura el sistema y revisa reportes")

    System(meditrack, "MediTrack", "Plataforma web de gestión de citas y expedientes médicos")

    System_Ext(email, "Servicio de Email\n(SendGrid)", "Envío de confirmaciones y recordatorios")
    System_Ext(sms, "Servicio SMS\n(Twilio)", "Notificaciones SMS a pacientes")
    System_Ext(auth, "Proveedor OAuth\n(Google)", "Autenticación social opcional")

    Rel(paciente, meditrack, "Agenda citas, ve historial", "HTTPS")
    Rel(medico, meditrack, "Gestiona agenda, registra consultas", "HTTPS")
    Rel(recep, meditrack, "Administra citas y pagos", "HTTPS")
    Rel(admin, meditrack, "Configura y reporta", "HTTPS")

    Rel(meditrack, email, "Envía notificaciones", "SMTP/API")
    Rel(meditrack, sms, "Envía recordatorios", "REST API")
    Rel(meditrack, auth, "Delega autenticación", "OAuth 2.0")
```

---

## 6. Restricciones y Supuestos

| Tipo | Descripción |
|------|-------------|
| **Restricción técnica** | Debe funcionar correctamente en navegadores modernos (Chrome, Firefox, Safari) |
| **Restricción legal** | Los datos médicos deben almacenarse en servidores con cifrado en reposo (AES-256) |
| **Supuesto** | Las clínicas disponen de conexión a internet estable en recepción |
| **Supuesto** | El MVP se desarrollará en un equipo de 3–5 desarrolladores durante 3 meses |

---

## 7. Criterios de Éxito del MVP

1. Un paciente puede registrarse y agendar una cita en menos de 3 minutos
2. El médico puede acceder al expediente completo de un paciente desde cualquier sede
3. El sistema envía recordatorio automático 24h antes de cada cita
4. Tasa de doble-agendamiento = 0% en pruebas de carga básicas
