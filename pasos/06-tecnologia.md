# Paso 6 · Elegir la tecnología

**Para qué:** Decidir con qué se construye y cuánto cuesta.  
**Obtienes:** docs/05-plan-tecnico.md

> Los textos entre `[corchetes]` son huecos: rellénalos o deja que el asistente te pregunte.


## Prompt

Cópialo con el botón de la esquina y pégalo en tu asistente.

````text
Antes de crear o cambiar nada, preséntame tu plan y espera mi aprobación.

Lee docs/04-spec.md. Actúa como arquitecto de software explicándole las
opciones a alguien sin experiencia técnica. Nada de jerga sin explicar.

MI CONTEXTO (pregúntamelo si no lo tienes ya):
- Experiencia programando: [NINGUNA / POCA / DESCRÍBELA]
- Presupuesto mensual máximo: [EJ: 0 € / 20 € / 100 €]
- Usuarios esperados el primer año: [EJ: 10 / 500 / 10.000]
- Manejo datos sensibles: [SÍ, CUÁLES / NO]
- Debe funcionar en: [WEB / MÓVIL / AMBOS]

Escribe docs/05-plan-tecnico.md con:

1. TRES OPCIONES DE STACK comparadas en tabla, con una columna extra: "qué
   pasa cuando algo se rompe y estoy solo".
2. RECOMENDACIÓN y por qué, dado mi nivel concreto.
3. PLAN TÉCNICO de la opción elegida: estructura de carpetas; modelo de
   datos con tablas, campos y relaciones; gestión de usuarios y permisos;
   cómo se publica.
4. GESTIÓN DE SECRETOS — dónde van las claves. Nunca dentro del código:
   siempre en el gestor de secretos o variables de entorno de la
   plataforma. Indica el sitio exacto.
5. COSTES estimados al mes.
6. LO QUE VA A DOLER — las tres partes que más probablemente me compliquen
   la vida, y cómo mitigarlas.

EL PLAN TÉCNICO INCLUYE TAMBIÉN, aunque yo no lo pregunte: tres entornos
(desarrollo, vista previa o «staging», y producción) y cómo se pasa de uno a
otro; dominio propio y certificado SSL (el candado de HTTPS); si la app
envía emails (verificación, restablecer contraseña), el correo del dominio
con SPF, DKIM y DMARC para que no caiga en spam; copias de seguridad de la
base de datos (frecuencia y dónde se guardan); caché y optimización de
imágenes, usando lo que ya ofrece la plataforma; y tope de gasto con alertas
de facturación en cada proveedor, incluido el de IA.

Explica cada término técnico la primera vez que lo uses, con una analogía
cotidiana. Preséntame las opciones antes de escribir el archivo.
````

[← Anterior](05-especificacion.md) · [Índice](../README.md) · [Siguiente →](07-papel-de-la-ia.md)
