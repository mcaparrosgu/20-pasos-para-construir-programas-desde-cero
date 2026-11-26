# Paso 5 · Especificación

**Para qué:** Escribir qué hará el producto, sin hablar de tecnología.  
**Obtienes:** docs/04-spec.md

## Prompt

Cópialo con el botón de la esquina y pégalo en tu asistente.

````text
Antes de crear o cambiar nada, preséntame tu plan y espera mi aprobación.

Lee docs/00-problema.md, docs/01-historias.md, docs/02-mvp.md y
docs/03-legal.md. Vas a escribir docs/04-spec.md siguiendo la metodología spec-driven development.

REGLA ABSOLUTA: no menciones ninguna tecnología, lenguaje, framework ni
base de datos. Esta spec describe QUÉ y POR QUÉ, nunca CÓMO.

Estructura:

1. OBJETIVO — qué construimos y por qué existe. Máximo 5 frases.
2. USUARIOS Y PERMISOS — tipos de usuario y qué puede hacer cada uno.
3. RECORRIDOS — cada recorrido del MVP paso a paso, con qué ve el usuario
   en cada pantalla.
4. DATOS — qué guarda el sistema, qué campos, qué relaciones. En lenguaje
   natural.
5. REGLAS DE NEGOCIO — condiciones que el sistema siempre debe respetar.
6. CASOS LÍMITE — qué pasa si: no hay datos, falla la conexión, entran
   datos inválidos, hay dos acciones a la vez.
7. REQUISITOS NO FUNCIONALES — privacidad, tiempos de respuesta,
   accesibilidad, idiomas.
8. FUERA DE ALCANCE.
9. PREGUNTAS ABIERTAS — todo lo que no puedas decidir sin mí.

REQUISITOS QUE SIEMPRE SE OLVIDAN — si hay cuentas de usuario, entran en la
spec sin que yo los pida. En RECORRIDOS: registro con verificación de email,
restablecer contraseña y borrar cuenta y datos. También los estados de
pantalla —página 404, error 500, estado vacío y estado de carga— cada uno
con su texto. En REQUISITOS NO FUNCIONALES: accesibilidad (teclado,
contraste, lectores de pantalla), uso en móvil, tableta y escritorio,
conexión lenta, límite de uso por usuario contra abusos, y qué ve la persona
si el modelo de IA no responde o la conversación se hace demasiado larga.

OBLIGACIONES LEGALES: las obligaciones que docs/03-legal.md marcó como
aplicables entran aquí como requisitos verificables, no como anexo
decorativo. Los avisos y textos que el usuario debe ver van en la sección 3
(recorridos), las condiciones que el sistema siempre debe cumplir en la 5
(reglas de negocio), y la retención y el tratamiento de datos en la 7
(requisitos no funcionales). Cada obligación tiene que poder comprobarse
mirando la pantalla o los datos; si no puedes redactarla así, dilo.

Preséntame el plan y las preguntas abiertas ANTES de escribir el archivo.
No lo des por cerrado hasta que yo responda.

Al terminar, recuérdame usar el prompt de bitácora (pasos/bitacora.md) para registrar las decisiones de
esta fase mientras siguen frescas.
````

[← Anterior](04-legal.md) · [Índice](../README.md) · [Siguiente →](06-tecnologia.md)
