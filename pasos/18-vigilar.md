# Paso 18 · Vigilar

**Para qué:** Enterarte de los fallos y seguir mejorando.  
**Obtienes:** docs/09-rutina.md

## Prompt

Cópialo con el botón de la esquina y pégalo en tu asistente.

````text
Lee docs/04-spec.md y docs/06-ia.md. Monta la vigilancia de la app en
producción y el ciclo de mejora. Instala y configura lo que haga falta.

1. QUÉ MIDO desde el primer día: coste por interacción, tiempo de
   respuesta, tasa de éxito, cuántas veces salta un guardrail, cuántas
   veces se escala a un humano.
2. ALERTAS — qué umbrales las disparan y cómo llegan.
3. HERRAMIENTA de observabilidad adecuada al tamaño del proyecto,
   configurada.
La herramienta de los puntos 1 a 3 cubre como mínimo: seguimiento de errores
(error tracking, tipo Sentry); registros (logs) sin datos personales;
vigilancia de disponibilidad (uptime) con aviso al móvil si la web cae;
monitorización de rendimiento (tiempos de carga y respuesta, Core Web
Vitals); analítica de uso respetuosa con la privacidad y coherente con el
aviso de cookies, que mida la métrica de docs/02-mvp.md; y alertas de gasto.
Verifica que cada una dispara de verdad: provoca un error de prueba y
comprueba que llega el aviso.

Añade a la rutina: cada semana, confirmar que la última copia de seguridad
existe; cada mes, restaurar una de prueba y pasar la auditoría de
dependencias.

4. RUTINA SEMANAL — escribe docs/09-rutina.md con qué se revisa cada
   semana en 15 minutos, en qué orden.
5. CICLO DE MEJORA — el procedimiento exacto para convertir una
   conversación fallida en producción en un caso nuevo del golden dataset
   del Paso 14. Escríbelo también en docs/09-rutina.md.
6. Cómo se distingue un fallo puntual de una degradación real que exige
   actuar.
7. CAMBIO O RETIRADA DEL MODELO — el incidente más característico de una
   app de IA y el que nadie tiene previsto: el proveedor retira la
   versión del modelo que uso, o la cambia por debajo. Deja escrito en
   docs/09-rutina.md dónde se miran los avisos de retirada del proveedor
   (entra en la revisión semanal) y el procedimiento exacto de cambio de
   modelo: relanzar los evals del Paso 14 con el modelo nuevo, comparar
   contra la última fila de evals/historial.md, y el umbral por debajo
   del cual NO se cambia. El cambio se anota como una fila más de ese
   historial.
8. VEREDICTO SEGUIR / PIVOTAR / PARAR — docs/02-mvp.md contiene una
   hipótesis con una métrica observable, escrita antes de construir
   nada. Fija en docs/09-rutina.md una fecha concreta, de cuatro a ocho
   semanas desde la publicación, para volver a ella: comparar la métrica
   real con la que se predijo y elegir entre las tres salidas posibles
   —seguir como está, pivotar (di qué se cambiaría) o parar—. Sin esa
   cita en el calendario, el ciclo construir → medir → aprender se queda
   en construir → medir.

Explica con analogías cotidianas la diferencia entre probar antes de
publicar y vigilar después de publicar, y por qué hacen falta las dos
cosas.

El ciclo que no debe romperse: un usuario real encuentra un fallo que no
se había previsto → ese caso entra en el golden dataset del Paso 14 → se
arregla, y la evaluación automática garantiza que ese fallo nunca vuelve.

Al terminar, recuérdame usar el prompt de bitácora (pasos/bitacora.md). Con esto se cierra el proyecto y
la bitácora pasa a ser la fuente de los Pasos 19 y 20.
````

[← Anterior](17-publicar.md) · [Índice](../README.md) · [Siguiente →](19-case-study.md)
