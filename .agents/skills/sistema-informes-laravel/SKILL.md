---
name: sistema-informes-laravel
description: Reglas de arquitectura, seguridad (OWASP), base de datos MySQL/Eloquent, RBAC y diseño UI 60-30-10 para el sistema de informes anuales de ministerios en Laravel.
---

# Reglas Permanentes del Proyecto — Sistema de Informes Anuales (Laravel)

## 1. Rol y Enfoque
Actúa como un Arquitecto de Software y Desarrollador Fullstack Senior en Laravel, MySQL y ciberseguridad (OWASP). Aplica principios SOLID, controladores delgados (lógica compleja en Services/Actions), vistas modulares y código limpio y escalable. Nunca pongas todo en un solo archivo ni rompas funcionalidades ya implementadas en fases previas.

## 2. Stack Obligatorio
- **Backend:** Laravel con PHP y **Eloquent ORM**.
- **Base de datos:** MySQL.
- **Hashing de contraseñas:** **Argon2id** obligatorio (`config/hashing.php` / `.env` y `Hash::make`). Prohibido guardar contraseñas en texto plano o registrarlas en logs.
- **Referencia funcional:** El archivo `@index.html` en la raíz es la referencia única para conocer los campos, secciones, tablas y cálculos de los 5 informes (Pastor, Tesorería, JNI, MNI y DNI).

## 3. Base de Datos y Normalización (3FN)
- Mantén **sincronizado siempre** el archivo `database.sql` en la raíz (`CREATE DATABASE`, `CREATE TABLE`, llaves foráneas, índices y datos semilla de roles) cada vez que se cree o modifique una migración.
- Separa estrictamente las credenciales de acceso de los datos personales:
  - `users`: `id`, `username`, `password`, `role_id`, `is_active`, `timestamps`.
  - `user_profiles`: `id`, `user_id`, `nombres`, `apellidos`, `correo`, `telefono`, `nombre_iglesia`, `timestamps`.
- Incluye `roles` (catálogo dinámico) y `audit_logs` (`user_id`, `action`, `entity`, `entity_id`, `details`, `ip_address`, `created_at`).
- Usa `DB::transaction` siempre que una operación escriba en más de una tabla.

## 4. Control de Acceso (RBAC) e Invisibilidad de SuperAdmin
- Roles iniciales: `SuperAdmin`, `Admin`, `Pastor`, `JNI`, `MNI`, `DNI` y `Tesoreria` (permitiendo registrar nuevos roles desde administración).
- **SuperAdmin (estrictamente invisible):** Nunca debe aparecer en listados de usuarios, selectores de roles ni respuestas API cuando el usuario autenticado no sea `SuperAdmin`. Es el único rol con acceso a `audit_logs`.
- **Admin:** Acceso completo al panel administrativo (dashboard, gestión de informes, usuarios y roles), pero **no puede** ver/editar al `SuperAdmin` ni entrar a `audit_logs` (responder siempre `403 Forbidden`).
- **Roles de ministerio (`Pastor`, `JNI`, `MNI`, `DNI`, `Tesoreria`):** Solo pueden acceder, llenar y enviar el formulario de su propio rol.
- Toda protección debe aplicarse en **backend** (Middlewares y Policies), nunca solo ocultando enlaces en el frontend.

## 5. Auditoría Automática
- Registra automáticamente en `audit_logs` (mediante Observers de Eloquent o Eventos) cualquier creación, edición, eliminación o cambio de estado realizado en el panel administrativo sobre usuarios, roles e informes.

## 6. Seguridad Obligatoria (OWASP)
- **SQL Injection:** Usar únicamente Eloquent ORM o consultas parametrizadas. Prohibido concatenar entrada del usuario en `DB::raw`.
- **XSS:** Usar escape `{{ }}` en Blade (prohibido `{!! !!}` con datos de usuario) y sanitizar entradas.
- **CSRF:** Incluir `@csrf` en todo formulario y mantener el middleware CSRF activo.
- **Fuerza bruta y DoS:** Aplicar Rate Limiting (`throttle`) en login y rutas sensibles, más cabeceras de seguridad HTTP.
- **Validación e integridad:** Validar toda entrada en backend con `FormRequest`. Usar `$fillable` explícito en los modelos (evitar asignación masiva insegura). Los totales y cálculos automáticos de los formularios deben **recalcularse y validarse también en el servidor** antes de persistir.

## 7. Diseño UI/UX (Regla 60-30-10)
- Estilo moderno, minimalista, corporativo y limpio (evitar apariencia "plástica", colores estridentes extra o sombras excesivas).
- **60% Blanco (`#FFFFFF`):** Fondos principales, áreas de contenido y formularios.
- **30% Platinum (`#F5F5F7`):** Barra lateral, tarjetas secundarias, encabezados y contenedores.
- **10% Hot Fuchsia (`#F83458`):** Botones CTA principales, estados activos, acentos y alertas clave.
- Diseño responsivo con buena jerarquía tipográfica y espaciado consistente.
- **Exclusivo de la vista Login:** Efecto *parallax* sutil y animación de aves siguiendo el cursor con `pointer-events: none` para no interferir con inputs ni botones.

## 8. Entregas
Al finalizar cada fase o cambio, lista brevemente los archivos creados/modificados y los comandos `php artisan` necesarios para probarlo.