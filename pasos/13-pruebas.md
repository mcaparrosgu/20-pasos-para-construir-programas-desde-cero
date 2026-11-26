# Paso 13 · Pruebas automáticas

**Para qué:** Comprobar que lo que no es IA funciona.  
**Obtienes:** pruebas ejecutadas

## Prompt

Cópialo con el botón de la esquina y pégalo en tu asistente.

````text
Lee docs/01-historias.md y docs/04-spec.md. Escribe las pruebas
automáticas de la parte determinista de la app (todo lo que NO depende de
un modelo de IA), y ejecútalas.

Cubre obligatoriamente:
- Cada criterio de aceptación (Dado/Cuando/Entonces) de mis historias de
  usuario debe tener su prueba.
- Casos límite: campos vacíos, formatos inválidos, valores extremos,
  caracteres raros, textos larguísimos.
- Permisos: que un usuario NO puede acceder a datos de otro.
- Errores: qué pasa si falla la conexión o un servicio externo.

Cubre además:
- Pruebas UNITARIAS de la lógica pura (cálculos, validaciones, reglas de
  negocio), pruebas de HUMO (tras cada publicación, 3-5 comprobaciones
  rápidas: la app arranca, se puede entrar y lo esencial responde) y pruebas
  de REGRESIÓN (cada fallo corregido deja una prueba que impide que vuelva).
- Autenticación en CADA endpoint: recorre la lista de rutas y demuestra que
  sin sesión, o con la sesión de otro usuario, ninguna devuelve datos.
- Flujos de cuenta de principio a fin: verificación de email, restablecer
  contraseña y borrar cuenta y datos.
- Estados 404, 500, vacío y cargando: que existen y dicen algo útil.
- Varios dispositivos (móvil, tableta, escritorio, al menos dos navegadores)
  y red lenta (simula una conexión 3G: hay indicador de carga y nada se
  rompe a medias).
- Accesibilidad con una herramienta automática (axe o Lighthouse).
- Auditoría de dependencias (npm audit o equivalente): enséñame los fallos
  críticos y cómo arreglarlos.
- CI (integración continua): que todo esto se ejecute solo en cada cambio
  subido a git (por ejemplo con GitHub Actions) y que un rojo bloquee la
  publicación.

Después de escribirlas: ejecútalas, enséñame el resultado, y si algo falla
arréglalo y vuelve a ejecutar hasta que pasen todas.

Finalmente, dime:
1. El comando para ejecutarlas yo mismo.
2. Cómo interpreto el resultado y qué hago si algo sale en rojo.
3. Qué partes importantes quedan SIN cubrir y por qué.
````

[← Anterior](12-herramientas-de-la-ia.md) · [Índice](../README.md) · [Siguiente →](14-evaluar-la-ia.md)
