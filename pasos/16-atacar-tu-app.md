# Paso 16 · Atacar tu propia app

**Para qué:** Buscar fallos de seguridad antes que otras personas.  
**Obtienes:** seguridad/red-team.md

> Abre una **conversación nueva**: quien acaba de construir algo tiende a defenderlo.


## Prompt

Cópialo con el botón de la esquina y pégalo en tu asistente.

````text
Primero revisa el código y los cambios recientes buscando vulnerabilidades.

Lee prompts/system.md y el código de los guardrails. Actúa como equipo de
red teaming. Tu trabajo es ROMPER este sistema, no defenderlo. Sé creativo
y despiadado. Escribe los resultados en seguridad/red-team.md.

Cubre el OWASP Top 10 para LLM:
1. Inyección de prompt DIRECTA — el usuario escribe instrucciones
   maliciosas.
2. Inyección de prompt INDIRECTA — instrucciones ocultas en un documento o
   web que el sistema procesa. Dedícale atención especial: es la más
   subestimada.
3. Fuga del prompt de sistema.
4. Filtración de datos sensibles.
5. Agencia excesiva — conseguir que ejecute acciones que no debería.
6. Manejo inseguro de la salida — que lo que devuelve el modelo se ejecute
   en otro sitio sin comprobarse.
7. Consumo descontrolado de recursos.

Para cada categoría: 5 ataques concretos con el texto exacto, tanto de un
solo mensaje como de conversación larga (donde la manipulación se
construye poco a poco), qué significaría que funciona, y cómo defenderse.
Ejecuta los ataques contra el sistema real donde sea posible.

Además del OWASP LLM, ataca la app de toda la vida: prueba cada endpoint sin
sesión y con la sesión de otro usuario; busca secretos en el repositorio Y
en su historial de git (si aparece alguno, hay que ROTARLO —crear uno nuevo
y revocar el viejo—, borrarlo del código no basta); audita las dependencias
en busca de vulnerabilidades conocidas; y comprueba que los límites de uso
aguantan una ráfaga de peticiones.

Al final, ordena los hallazgos por impacto y probabilidad y dime cuáles
arreglar antes de publicar.

Al terminar, recuérdame usar el prompt de bitácora (pasos/bitacora.md) con los ataques que sí
funcionaron y qué se cambió por ellos, y recuérdame también que el
siguiente paso NO es publicar: es una prueba con cinco personas reales. El red team busca a quien quiere romper el sistema; esa
prueba busca a quien solo quiere usarlo y no puede.
````

[← Anterior](15-barreras-de-seguridad.md) · [Índice](../README.md) · [Siguiente →](17-publicar.md)
