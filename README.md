**PROGRAMACIÓN ORIENTADA A OBJETOS II**

1er Parcial — Comisiones 1 y 2

**⚙️ Completar antes del primer push:**

|  |  |
| --- | --- |
| **APELLIDO y NOMBRE** |  |
| **COMISIÓN** |  |
| **DNI** |  |

📝 Leer el enunciado completo antes de comenzar a resolver.

## **Criterio de evaluación**

Cada solución será evaluada prestando especial atención a:

* Aplicación correcta de los patrones de diseño estudiados: Strategy, Template Method, Singleton y Decorator.
* El uso inadecuado o forzado de un patrón descalifica el examen automáticamente.
* Manejo adecuado de excepciones según lo especificado.
* Tests unitarios con metodologías GWT y AAA. Cobertura esperada: 75 % o más.
* Prolijidad y legibilidad del código.
* Las soluciones serán sometidas a herramientas de análisis estático para detectar copias, incluyendo el uso de IA.
* No se aceptan entregas fuera de plazo ni mal subidas al repositorio.

⚠️ El código entregado debe compilar. Una entrega que no compila queda desaprobada automáticamente.

## **Pautas de entrega — Checkpoints obligatorios**

Se exige un mínimo de tres commits/push identificables en el repositorio remoto:

| **Checkpoint** | **Acción requerida** | **Obligatorio** |
| --- | --- | --- |
| **CP-1** | Clonar el repositorio, completar los datos de alumno en este archivo y hacer el primer push. | **✔** |
| **CP-2** | Push antes de escribir el primer test. | **✔** |
| **CP-3** | Push final al terminar todos los tests. | **✔** |

Se recomienda hacer commits parciales adicionales durante toda la resolución. El último push en plazo es el que se corrige, pero se revisa el flujo completo de trabajo. Entregas con un único commit serán desaprobadas.

⚠️ El incumplimiento de cualquiera de los checkpoints, aunque la solución técnica sea correcta, implica la desaprobación del examen.

**🎧 Plataforma de Curación Musical 🎵**

SoundCurator — Sistema de Recomendación de Listas de Reproducción

Una startup de tecnología musical nos encargó modelar el núcleo de su plataforma de recomendación. La plataforma conecta a suscriptores con listas de reproducción curadas por DJs y productores, personalizando cada sugerencia según el perfil del oyente.

Nota: En ese contexto, "curación musical" no tiene relación con "curar" una enfermedad. Proviene del concepto de curaduría, similar a lo que hace un curador de un museo cuando selecciona cuidadosamente qué obras se exhiben.

# **🎼 1. Pistas Musicales**

Cada pista musical tiene definido:

* nombre
* artista principal
* género musical (ej.: "Jazz", "Electrónica", "Folklore")
* duración en segundos
* año de lanzamiento

Una pista se considera clásica si fue lanzada hace 30 años o más respecto al año actual.

Por ahora solo existen pistas estándar (llamémoslas simplemente Pista), aunque en el futuro podrían incorporarse nuevos tipos.

⚠️ No se puede crear una pista con duración negativa o cero, nombre vacío, o año de lanzamiento inválido (menor a 1900 o mayor al año actual). En cualquiera de esos casos debe lanzarse PistaInvalidaException.

# **📋 2. Listas de Reproducción**

Una lista de reproducción agrupa pistas y tiene definido:

* nombre
* DJ o productor curador (su nombre como String)
* sello discográfico que la publica
* pistas que la componen (colección ordenada)

La duración total de una lista equivale a la suma de las duraciones de todas sus pistas.

Una lista se considera de culto si su curador pertenece a un conjunto predefinido de curadores destacados de la plataforma.

ℹ️ Más adelante podrían surgir otros tipos de listas de reproducción (p. ej. listas de radio, listas de concierto en vivo, etc.). El diseño debe anticiparlo.

# **✨ 3. Personalización de Listas**

La plataforma puede enriquecer dinámicamente una lista antes de entregarla al suscriptor, añadiéndole uno o más extras. Los extras actuales son:

* Intro de podcast: añade 180 segundos a la duración total.
* Sesión de preguntas al artista: añade 600 segundos a la duración total.
* Mix extendido de cierre: añade 420 segundos a la duración total.
* Separadores de jingle: añade 90 segundos a la duración total.

El sistema debe soportar la incorporación de nuevos extras en el futuro sin modificar el código existente.

⚠️ Algunos extras pueden ser incompatibles con ciertas listas. Por ejemplo: el mix extendido de cierre no está disponible para listas de menos de 5 pistas; el intro de podcast no aplica a listas de género único. Cuando se intente aplicar un extra incompatible, debe lanzarse ExtraIncompatibleException.

💡 Restricción de diseño: no se permite modificar la lista original cada vez que se le agregan extras. El sistema debe quedar preparado para agregar nuevos extras sin romper código existente.

# **🎯 4. Criterios de Interés del Suscriptor**

Cada suscriptor conoce el criterio que define qué listas le resultan interesantes. Existen los siguientes criterios:

**🎵 Oyente Abierto**

Cualquier lista le parece interesante. Es el criterio predeterminado de todos los suscriptores nuevos.

**⏱️ Escucha Rápida**

Solo le interesan las listas cuya duración total (sin extras) sea inferior a un umbral configurable en minutos.

**🏆 Fan de Culto**

Solo le interesan las listas de culto (curador destacado) y también aquellas que cumplan el criterio de Escucha Rápida. Ambas condiciones de forma independiente son suficientes.

Pista de diseño: ¿qué relación existe entre este criterio y los anteriores?

**⭐ Sellos Preferidos**

Solo le interesan las listas publicadas por sellos discográficos que el suscriptor ha marcado como preferidos. El criterio debe permitir configurar varios sellos (ej.: "Blue Note", "ECM Records", "Nacional Records").

**📜 Géneros Clásicos**

Solo le interesan las listas en las que al menos la mitad de las pistas son clásicas.

# **👤 5. Suscriptores**

De cada suscriptor interesa conocer:

* alias (nombre de usuario): no puede modificarse una vez creado.
* criterio de interés: puede cambiarse en cualquier momento.
* historial de listas recibidas.

Cada suscriptor debe poder informar su historial completo de listas recibidas, incluyendo la duración total de cada una (con los extras incorporados).

# **🖥️ 6. La Plataforma SoundCurator**

La plataforma es la entidad central del sistema y administra el catálogo de listas disponibles. Se permite agregar nuevas listas al catálogo.

## **6.1 Proceso de Recomendación**

Cuando la plataforma ejecuta la acción de atender a un suscriptor, siempre ocurre la siguiente secuencia de pasos:

1. Seleccionar la primera lista del catálogo que resulte interesante para el suscriptor según su criterio.
2. Personalizar esa lista incorporándole extras, según la estrategia de personalización activa en la plataforma.
3. Registrar la lista personalizada en el historial del suscriptor.

La secuencia de pasos es siempre la misma, pero la forma en que se realiza la personalización (paso 2) puede variar. El diseño debe reflejar esto.

## **6.2 Estrategias de Personalización**

La plataforma puede operar con distintas estrategias para decidir qué extras incorporar a una lista antes de entregarla. Las estrategias actuales son:

**Sin personalización**

La lista se entrega tal como está, sin agregar ningún extra.

**Enriquecimiento estándar**

Se agrega siempre un intro de podcast y separadores de jingle.

**Experiencia premium**

Se agrega una sesión de preguntas al artista y un mix extendido de cierre, siempre que sean compatibles con la lista. Si alguno no lo es, se omite sin interrumpir el proceso.

La plataforma puede cambiar su estrategia de personalización en cualquier momento.

# **⚠️ 7. Situaciones Excepcionales**

## **Suscriptor sin criterio configurado**

Si se intenta atender a un suscriptor que no tiene criterio configurado, debe lanzarse:

**SuscriptorSinCriterioException**

## **Lista inválida**

No se puede crear una lista de reproducción con nombre vacío, sin pistas, o con un curador vacío. Debe lanzarse:

**ListaInvalidaException**

## **Extra incompatible**

Al intentar aplicar un extra que no es compatible con la lista destino, debe lanzarse:

**ExtraIncompatibleException**

# **🏗️ 8. Restricciones de Diseño**

* No se permite modificar las listas originales al agregar extras; las listas base deben permanecer inalteradas.
* El sistema debe quedar preparado para incorporar nuevos extras y nuevas estrategias de personalización sin modificar código existente.
* El flujo de atención a un suscriptor tiene una estructura fija de pasos; solo varía la forma de personalizar. El diseño debe reflejar esto con el patrón adecuado.
* Los criterios de interés son intercambiables en tiempo de ejecución. El diseño debe reflejar esto con el patrón adecuado.
* Las responsabilidades deben estar correctamente distribuidas entre los objetos del sistema.
* No se permite el uso de estructuras condicionales (if/switch) para despachar comportamiento polimórfico.

🔴 Recordatorio final: compilación obligatoria, tres checkpoints mínimos, cobertura de tests ≥ 75 %, y commits periódicos que reflejen el proceso de resolución.