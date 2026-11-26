# Paso 9 · Preparar el proyecto

**Para qué:** Crear carpetas, git y protección de claves.  
**Obtienes:** la base del proyecto

## Prompt

Cópialo con el botón de la esquina y pégalo en tu asistente.

````text
Empieza creando un archivo AGENTS.md (las instrucciones del proyecto para asistentes de IA). Si tu herramienta usa otro nombre para ese archivo, usa el suyo.

Lee docs/05-plan-tecnico.md. Soy principiante total. Prepara el proyecto,
explicándome qué hace cada comando ANTES de ejecutarlo y esperando mi
confirmación:

1. Crea la estructura de carpetas del plan técnico.
2. Comprueba que git está inicializado. Explícame qué es un commit con una
   analogía.
3. Crea el .gitignore correcto, para que las claves y archivos temporales
   NUNCA se suban por accidente.
4. Crea .env.example documentando qué variables hacen falta, SIN valores
   reales. Dime dónde pongo los valores de verdad en mi plataforma.
5. Revisa el AGENTS.md que acabamos de crear y añádele: la
   restricción principal del proyecto, consideraciones de seguridad y
   datos sensibles, y qué NO debe hacer nunca un agente en este
   repositorio. Mantenlo breve.
6. Escribe un README.md aparte, dirigido a personas.

Después de cada comando, dime qué debería ver si ha salido bien y qué
hacer si veo un error.

El README.md del punto 6 tiene que poder leerlo dentro de un año alguien sin
memoria del proyecto (yo): qué es, cómo se arranca en local, qué variables
hacen falta (sin valores), cómo se publica, cómo se restaura una copia de
seguridad y dónde están las decisiones (docs/ y la bitácora).
7. Instala un escáner de secretos (por ejemplo gitleaks) que avise antes de
   cada commit si hay una clave en el código.

NUNCA, BAJO NINGÚN CONCEPTO: ninguna clave, contraseña, token ni
credencial se escribe dentro del código, ni en una URL, ni en un archivo
que se suba al repositorio. Van siempre en el gestor de secretos o
variables de entorno de la plataforma.
````

[← Anterior](08-tareas.md) · [Índice](../README.md) · [Siguiente →](10-construir.md)
