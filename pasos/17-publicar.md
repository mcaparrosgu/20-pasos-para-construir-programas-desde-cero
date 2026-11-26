# Paso 17 · Publicar

**Para qué:** Ponerlo en internet sabiendo cómo deshacerlo.  
**Obtienes:** tu app publicada y docs/08-emergencia.md

> Los textos entre `[corchetes]` son huecos: rellénalos o deja que el asistente te pregunte.


## Prompt

Cópialo con el botón de la esquina y pégalo en tu asistente.

````text
Antes de publicar nada, enséñame qué ha cambiado y revisa el código buscando errores. Es la última red antes de que lo vea un usuario.

Lee docs/05-plan-tecnico.md. Guíame para publicar la app, paso a paso,
asumiendo que nunca he desplegado nada. Ejecuta lo que puedas y explícame
lo que tengo que hacer yo en el navegador.

DÓNDE QUIERO PUBLICARLO: [PLATAFORMA, o pide que se la recomienden]

1. Pasos exactos para publicar, con qué debería ver en pantalla en cada
   uno.
2. Cómo se configuran las variables de entorno y las claves EN LA
   PLATAFORMA, nunca en el código. Indica el sitio exacto.
3. Deja montado que cada cambio guardado en git se publique
   automáticamente.
4. Añade una PUERTA DE CALIDAD que impida publicar si las evaluaciones del
   Paso 14 bajan del umbral.
5. Cómo se prueba la app en un entorno de vista previa antes de que la vea
   nadie.
6. CÓMO SE DESHACE UNA PUBLICACIÓN MALA — los comandos o clics exactos
   para volver atrás. Esto tiene que quedar claro ANTES de necesitarlo.
   Escríbelo en docs/08-emergencia.md.
7. Lista de comprobación previa al lanzamiento, en docs/08-emergencia.md
   también. Incluye obligatoriamente dos comprobaciones sacadas de
   docs/03-legal.md:
   - Los avisos de transparencia comprometidos allí están DE VERDAD
     visibles en pantalla: que el usuario sabe que habla con una IA, y que
     el contenido generado está identificado como tal donde corresponda.
     Compruébalo abriendo la app, no leyendo el código.
   - Política de privacidad publicada y enlazada, plazo de conservación de
     datos configurado tal y como se definió, y registro de actividad
     funcionando.
   Si algo de esto no está, no se publica. Dímelo claramente en vez de
   dejarlo como advertencia menor al final.

8. PROTOCOLO DE INCIDENTES — en docs/08-emergencia.md también. El punto
   6 cubre el incidente técnico, la publicación que sale mal. Faltan los
   dos que dan miedo de verdad, y hay que escribirlos ANTES de
   necesitarlos:
   - BRECHA DE DATOS PERSONALES — partiendo de lo que docs/03-legal.md
     dice que se trata: cómo se detecta, quién decide que esto es una
     brecha, a qué autoridad de control hay que notificar y con qué
     datos, y el plazo de 72 horas del RGPD desde que se tiene
     conocimiento. Deja escrito también cuándo hay que avisar a las
     personas afectadas y con qué texto. Si no está claro si aplica,
     dilo y déjalo como pregunta para un abogado; no lo adivines.
   - LA IA LE DICE ALGO DAÑINO A UN USUARIO — cómo se congela esa función
     concreta sin tirar la app entera, qué se le responde a esa persona,
     dónde queda registrada la conversación para poder analizarla
     después, y cómo entra ese caso en el golden dataset del Paso 14
     para que no vuelva a ocurrir.
   Termina con la lista de a quién se avisa y en qué orden, con el dato
   de contacto al lado. Un protocolo sin teléfonos no sirve a las tres de
   la madrugada.

9. ENTORNOS Y DOMINIO — monta el entorno de vista previa (staging), igual
   que producción pero con datos falsos, y ensaya ahí cada publicación.
   Configura dominio propio y certificado SSL con redirección de http a
   https, y comprueba que el certificado se renueva solo.
10. CORREO — si la app envía emails, configura SPF, DKIM y DMARC en el
   dominio y demuestra con una herramienta de prueba (mail-tester o similar)
   que llegan a la bandeja de entrada y no a spam.
11. COPIAS DE SEGURIDAD — copias automáticas de la base de datos:
   frecuencia, dónde y cuánto tiempo se guardan. Y PRUEBA DE RESTAURACIÓN
   real: restaura una copia en un entorno aparte y comprueba que los datos
   están. Una copia que nunca se ha restaurado no es una copia. Escribe el
   procedimiento en docs/08-emergencia.md.
12. VISIBILIDAD Y RENDIMIENTO — valida SEO y AEO: sitemap.xml, robots.txt,
   títulos y descripciones, datos estructurados (JSON-LD) y que buscadores y
   asistentes de IA pueden leer las páginas públicas. Comprueba favicon e
   imagen para compartir (OG), imágenes optimizadas, caché configurada y los
   estados 404, 500, vacío y cargando abriendo la app. Pasa Lighthouse en
   móvil y apunta el resultado.
13. SECRETOS — comprueba que no hay claves en el repositorio ni en su
   historial; si alguna se filtró alguna vez, rótala.

Todo lo anterior entra en la lista de comprobación del punto 7: si falla
algo, no se publica.

Configura además límites de gasto para que un error o un uso masivo no
genere una factura inesperada. Pon además alertas de facturación al 50 %,
80 % y 100 % del tope.
````

[← Anterior](16-atacar-tu-app.md) · [Índice](../README.md) · [Siguiente →](18-vigilar.md)
