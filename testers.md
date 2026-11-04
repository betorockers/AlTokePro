# Cuentas de Prueba / Testers - AlToke Pro

Este documento lista las 5 cuentas oficiales de prueba (testers) configuradas para validar y ensayar el flujo completo de la aplicación, definiendo planes específicos (Planes Pro ilimitados y Trials de 30 días).

---

## 👥 Lista de Cuentas de Prueba Oficiales y Planes Asignados

| N° | Cuenta / Email | Rol | Contraseña Sugerida | Tipo de Plan Asignado | Estado del Plan |
|---|---|---|---|---|---|
| **1** | `test@stockmaster.dev` | Tester QA 1 | `TestPass123!` | 💎 **Plan Pro Completo (Ilimitado)** | ✅ Activo (Full) |
| **2** | `test2@stockmaster.dev` | Tester QA 2 | `TestPass456!` | 🎁 **Plan Trial de 30 días** | ⏳ Pendiente (Comienza al 1er uso) |
| **3** | `test3@stockmaster.dev` | Tester QA 3 | `TestPass789!` | 🎁 **Plan Trial de 30 días** | ⏳ Pendiente (Comienza al 1er uso) |
| **4** | `test4@stockmaster.dev` | Tester QA 4 | `TestPass101!` | 🎁 **Plan Trial de 30 días** | ⏳ Pendiente (Comienza al 1er uso) |
| **5** | `soporte@betograf.cl` | Soporte / Admin | `SoportePass2026!` | 💎 **Plan Pro Completo (Ilimitado)** | ✅ Activo (Full) |

---

## 🔑 Script de Creación y Activación Completa (SQL Editor)

Si quieres limpiar la base de datos y recrear/activar todas las cuentas de prueba con un solo clic, copia y ejecuta el siguiente script en el **SQL Editor de Supabase**. Este script elimina registros previos si existieran, crea las cuentas de forma segura en el sistema de autenticación de Supabase (sin validación por email externa) y asigna sus planes correspondientes de forma limpia.

```sql
-- =========================================================================
-- SCRIPT DE INICIALIZACIÓN LIMPIA PARA TODOS LOS TESTERS / SOPORTE
-- =========================================================================

-- 1. LIMPIEZA: Eliminar movimientos de inventario primero (tabla sin cascada en user_id)
DELETE FROM public.inventory_movements 
WHERE user_id IN (
    SELECT id FROM auth.users 
    WHERE email IN (
        'test@stockmaster.dev',
        'test2@stockmaster.dev',
        'test3@stockmaster.dev',
        'test4@stockmaster.dev',
        'soporte@betograf.cl'
    )
);

-- Eliminar suscripciones (aunque tiene cascade, lo hacemos explícito para asegurar orden)
DELETE FROM public.user_subscriptions 
WHERE user_id IN (
    SELECT id FROM auth.users 
    WHERE email IN (
        'test@stockmaster.dev',
        'test2@stockmaster.dev',
        'test3@stockmaster.dev',
        'test4@stockmaster.dev',
        'soporte@betograf.cl'
    )
);

-- Eliminar usuarios de auth.users (cascadeará a stores, categories, products, etc.)
DELETE FROM auth.users 
WHERE email IN (
    'test@stockmaster.dev',
    'test2@stockmaster.dev',
    'test3@stockmaster.dev',
    'test4@stockmaster.dev',
    'soporte@betograf.cl'
);

-- Asegura que la extensión pgcrypto esté cargada para encriptar contraseñas
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- 2. CREACIÓN DE USUARIOS: Insertar las cuentas en auth.users
INSERT INTO auth.users (
    id, instance_id, email, encrypted_password, email_confirmed_at,
    created_at, updated_at, raw_app_meta_data, raw_user_meta_data,
    is_super_admin, role, aud
) VALUES 
    -- 1. test@stockmaster.dev (TestPass123!) - Tester QA 1
    (gen_random_uuid(), '00000000-0000-0000-0000-000000000000', 'test@stockmaster.dev', crypt('TestPass123!', gen_salt('bf')), NOW(), NOW(), NOW(), '{"provider": "email", "providers": ["email"]}', '{"full_name": "Tester QA 1"}', false, 'authenticated', 'authenticated'),
    
    -- 2. test2@stockmaster.dev (TestPass456!) - Tester QA 2
    (gen_random_uuid(), '00000000-0000-0000-0000-000000000000', 'test2@stockmaster.dev', crypt('TestPass456!', gen_salt('bf')), NOW(), NOW(), NOW(), '{"provider": "email", "providers": ["email"]}', '{"full_name": "Tester QA 2"}', false, 'authenticated', 'authenticated'),
    
    -- 3. test3@stockmaster.dev (TestPass789!) - Tester QA 3
    (gen_random_uuid(), '00000000-0000-0000-0000-000000000000', 'test3@stockmaster.dev', crypt('TestPass789!', gen_salt('bf')), NOW(), NOW(), NOW(), '{"provider": "email", "providers": ["email"]}', '{"full_name": "Tester QA 3"}', false, 'authenticated', 'authenticated'),
    
    -- 4. test4@stockmaster.dev (TestPass101!) - Tester QA 4
    (gen_random_uuid(), '00000000-0000-0000-0000-000000000000', 'test4@stockmaster.dev', crypt('TestPass101!', gen_salt('bf')), NOW(), NOW(), NOW(), '{"provider": "email", "providers": ["email"]}', '{"full_name": "Tester QA 4"}', false, 'authenticated', 'authenticated'),
    
    -- 5. soporte@betograf.cl (SoportePass2026!) - Soporte Técnico / Admin
    (gen_random_uuid(), '00000000-0000-0000-0000-000000000000', 'soporte@betograf.cl', crypt('SoportePass2026!', gen_salt('bf')), NOW(), NOW(), NOW(), '{"provider": "email", "providers": ["email"]}', '{"full_name": "Soporte Técnico"}', false, 'authenticated', 'authenticated');


-- 3. ASIGNACIÓN DE PLANES Y SUSCRIPCIONES (Usa ON CONFLICT DO UPDATE porque el trigger automático handle_new_user_trial se ejecuta inmediatamente al crear el usuario)
-- A. Planes Pro Ilimitados (test@stockmaster.dev y soporte@betograf.cl)
INSERT INTO public.user_subscriptions (user_id, status, plan_id, current_period_end)
SELECT id, 'active', 'pro_multi', '2030-12-31 23:59:59+00'
FROM auth.users 
WHERE email IN ('test@stockmaster.dev', 'soporte@betograf.cl')
ON CONFLICT (user_id) DO UPDATE 
SET status = 'active', 
    plan_id = 'pro_multi', 
    current_period_end = '2030-12-31 23:59:59+00';

-- B. Planes Trial 30 días diferidos (test2, test3, test4)
-- Quedan con NULL en current_period_end para iniciar automáticamente con su primer inicio de sesión.
INSERT INTO public.user_subscriptions (user_id, status, plan_id, current_period_end)
SELECT id, 'trial', 'trial_30d', NULL
FROM auth.users 
WHERE email IN ('test2@stockmaster.dev', 'test3@stockmaster.dev', 'test4@stockmaster.dev')
ON CONFLICT (user_id) DO UPDATE 
SET status = 'trial', 
    plan_id = 'trial_30d', 
    current_period_end = NULL;
```

---

## 🔎 Sentencia SQL para Verificar los Planes

Una vez que ejecutes el script anterior, puedes correr esta consulta rápida para corroborar que todos los testers tienen sus suscripciones correctamente asignadas:

```sql
SELECT u.email, s.status, s.plan_id, s.current_period_end 
FROM auth.users u
JOIN public.user_subscriptions s ON u.id = s.user_id
WHERE u.email IN (
    'test@stockmaster.dev',
    'test2@stockmaster.dev',
    'test3@stockmaster.dev',
    'test4@stockmaster.dev',
    'soporte@betograf.cl'
);
```
