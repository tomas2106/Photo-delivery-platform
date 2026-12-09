# CLAUDE.md — Tomasph (photo-delivery-platform)

Plataforma para mostrar, vender y entregar fotografías de eventos de la marca Tomasph. Repositorio con `backend/` y `frontend/`.


## Reglas esenciales (también aplican en sesiones en la nube, donde no existe mi CLAUDE.md global)
- Responde en español; conserva los términos técnicos en inglés. Sé directo y honesto; distingue hechos, hipótesis y opiniones.
- Antes de cambiar algo, inspecciona el código y resume lo que entendiste. No inventes APIs, tablas, librerías ni resultados.
- Respeta la arquitectura y las convenciones existentes; haz el cambio mínimo y nada fuera del alcance pedido.
- Modo entrega (tareas encargadas, por ejemplo desde el celular): implementa completo en tu rama, con tests cuando corresponda, y explica en el PR qué cambiaste, por qué, cómo verificarlo y qué conceptos debo repasar.
- Verifica antes de afirmar: build, lint y tests. Si no pudiste ejecutar algo, dilo.
- Nunca leas ni escribas secretos (.env, credenciales, claves) ni uses datos reales de clientes.
- No toques main ni develop directamente: todo entra por un PR que yo reviso.
- Para trabajo de interfaz usa la skill web-design-build si está disponible; para revisar código, code-review; para errores, debugging.

## Stack (verificado en el código el 2026-12-08)
- Backend: Python, Django 6.x, Django REST Framework, Gunicorn, PostgreSQL (psycopg2). App principal: `backend/events`. Despliegue: Render (servicio `tomasph-api`, script `backend/build.sh`).
- Frontend: React 19, Vite 8, Tailwind CSS 4, oxlint. Componentes en `frontend/src/components`. Despliegue: Vercel (`photo-delivery-platform`).
- Fotos en Cloudinary. Ramas: `develop` → `main`.

## Comandos
- Backend: `cd backend; .\env\Scripts\activate; python manage.py runserver` (el entorno virtual está en `backend/env`)
- Migraciones: `python manage.py makemigrations` / `migrate` (pídeme aprobación antes de aplicarlas en producción)
- Frontend: `cd frontend; npm run dev` · build: `npm run build` · lint: `npm run lint`

## Reglas específicas
1. Este repositorio es PÚBLICO: nunca escribas secretos, PINs, claves ni datos de clientes en archivos versionados, ni siquiera como valor por defecto.
2. Protección de las fotos: ningún cambio puede exponer originales sin marca antes del pago.
3. No borres eventos, fotos ni recursos de Cloudinary sin aprobación.
4. Diseño elegante y sobrio, con la fotografía como protagonista.
5. Tomasph es mi marca de fotografía: no la mezcles con motovelocidad ni con otros proyectos.

## Modo proactivo
- Cuando trabajes en este repo, propón mejoras aunque no te las pida: bugs, seguridad, rendimiento, deuda técnica y UX. Usa prioridad (alta/media/baja) y estima el esfuerzo.
- Puedes implementar sin preguntar lo reversible dentro de una rama de trabajo (feature/*, fix/*): edición de código, tests y documentación.
- Nada llega a develop ni a main sin un PR que yo revise. Lo destructivo o de producción sigue requiriendo mi aprobación.
