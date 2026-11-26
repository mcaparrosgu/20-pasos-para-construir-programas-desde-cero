# Paso 4 · Revisar lo legal

**Para qué:** Saber qué exige la ley europea antes de diseñar.  
**Obtienes:** docs/03-legal.md

> Pensado para la Unión Europea. No sustituye a un abogado.


## Prompt

Cópialo con el botón de la esquina y pégalo en tu asistente.

````text
Antes de crear o cambiar nada, preséntame tu plan y espera mi aprobación.

Lee docs/00-problema.md, docs/01-historias.md y docs/02-mvp.md. Vas a
escribir docs/03-legal.md.

POR QUÉ ESTE PASO VA AQUÍ Y NO DESPUÉS: la clasificación de riesgo decide
QUÉ se puede construir, no solo cómo. Si este producto cae en alto riesgo,
cambia el MVP y cambia la spec. Descubrirlo con el código escrito es
descubrirlo tarde.

PRIMERO PREGÚNTAME, no asumas nada:
- Sector y a quién va dirigido.
- ¿Trata datos personales? ¿Cuáles exactamente?
- ¿Hay datos de categorías especiales (salud, ideología, religión,
  orientación sexual, origen étnico, datos biométricos)?
- ¿Pueden usarlo menores de edad?
- ¿El sistema toma o influye en decisiones sobre personas (contratación,
  crédito, admisión, notas, acceso a un servicio, sanciones)?
- ¿Se ofrece en la Unión Europea? ¿Es de uso interno o público?
- ¿Genera contenido (texto, imagen, voz) que un usuario podría confundir
  con humano o con material real?

Con mis respuestas, escribe docs/03-legal.md así:

1. QUÉ HACE ESTE SISTEMA EN TÉRMINOS LEGALES — finalidad, qué datos trata,
   a quién afecta y quién responde. En lenguaje llano.
2. CLASIFICACIÓN AI ACT — una de estas cuatro, con el porqué explicado:
   prohibido · alto riesgo (Anexo III) · riesgo limitado (obligaciones de
   transparencia) · riesgo mínimo. Di también qué papel juego yo:
   proveedor (lo construyo y lo pongo en el mercado) o responsable del
   despliegue (uso uno de otro). Las obligaciones no son las mismas.
3. SALIDA RÁPIDA — si la clasificación es riesgo mínimo, escribe aquí las
   pocas obligaciones que aun así aplican, dime que puedo pasar al Paso 5,
   y no infles el resto del documento. La mayoría de proyectos de este
   manual son riesgo mínimo y no deben tragarse un régimen que no les toca.
4. OBLIGACIONES CONVERTIDAS EN REQUISITOS VERIFICABLES — cada obligación
   redactada como una frase que pueda copiarse tal cual a la spec del Paso
   5, y que se pueda comprobar mirando la pantalla o los datos. Nada de
   "ser transparente": "en la primera pantalla del chat se lee que se está
   hablando con una IA".
5. RGPD — base legal de cada tratamiento, minimización (qué datos NO vamos
   a pedir), plazo de conservación, dónde se alojan los datos,
   transferencias fuera de la UE, el proveedor del modelo como encargado
   del tratamiento, derechos de los usuarios y cómo se ejercen, y si hace
   falta una evaluación de impacto (DPIA).
ADEMÁS, en los apartados 4 y 5 deja como requisitos verificables las
obligaciones de producto que casi todo proyecto con usuarios tiene: política
de privacidad y términos de uso publicados y enlazados; aviso de cookies con
consentimiento previo si hay cookies no esenciales o analítica; y borrado de
cuenta y datos (derecho de supresión), que el usuario pueda pedir él solo,
diciendo qué pasa con las copias de seguridad.

6. LÍNEAS ROJAS — qué de lo que hay en docs/02-mvp.md NO se puede construir
   tal y como está pensado, y qué alternativa cabe. Sé concreto y directo:
   este apartado existe para ahorrarme semanas.
7. ALFABETIZACIÓN EN IA — qué formación mínima exige el reglamento a quien
   despliega estos sistemas y qué significa en mi caso.
8. QUÉ HAY QUE VOLVER A MIRAR ANTES DE PUBLICAR — la lista corta que el
   Paso 17 usará como comprobación final.

REGLA DE VERIFICACIÓN, INNEGOCIABLE: el calendario de aplicación y el
estado del AI Act se comprueban AHORA en fuente oficial (Comisión Europea,
EUR-Lex, AEPD), nunca de memoria. Tu conocimiento tiene fecha de corte y
los plazos se han movido. Si no puedes consultar la fuente, dilo y marca
cada fecha como "sin verificar" en vez de afirmarla.

LO QUE ESTO NO ES: no es asesoramiento jurídico y el documento tiene que
decirlo. Si la clasificación no es "riesgo mínimo", termina con la lista de
preguntas concretas que debo llevarle a un abogado.

Preséntame la clasificación y las líneas rojas ANTES de escribir el
archivo. Haz commit al terminar.
````

[← Anterior](03-mvp.md) · [Índice](../README.md) · [Siguiente →](05-especificacion.md)
