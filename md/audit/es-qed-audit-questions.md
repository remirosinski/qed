# Auditar con el DCE

La plantilla de auditoría que sigue somete un proyecto digital al examen de las 8+1 Leyes. Cada Ley plantea algunas preguntas de diagnóstico y propone sus palancas, vías de acción y no los ajustes del puesto de pilotaje. 2 usos, según el tiempo del que dispongas: la lectura de las preguntas solas, que basta para hacer aparecer lo que nadie había mirado, y la puntuación de 0 a 5 en cada Ley, que da el perfil del proyecto y permite compararlo consigo mismo, 6 meses después.

También se presta al uso que este libro reivindica: confía su texto a un asistente, con lo que sabes de tu proyecto, y, después de haber respondido tú mismo, pídele que responda a su vez para ver lo que encuentra. Tú conservarás la decisión, él llevará la lista. Antes de confiarle tu proyecto, quítale los nombres: la sección «[Interrogar este libro con una IA](https://github.com/remirosinski/qed/blob/main/md/es-quantum-expansive-design-qed.md#passage-interroger_ce_livre_avec_une_ia)» dice qué guardar en tu entorno.

## Ley 0: primero la intención
*Todo parte de una intención, antes de la menor pantalla. La confianza se concibe desde el origen.*

Preguntas
- ¿Está escrita la intención antes de la primera maqueta?
- ¿Se sabe por qué existe el producto, y para quién, antes de elegir la solución?
- ¿Se diseña la confianza desde el principio?

Palancas
- Formular la intención y el problema antes de cualquier interfaz.
- Distinguir lo que se sabe de lo que se supone.

## Ley 1: el fondo y la forma, juntos
*El fondo y la forma son inseparables. El diseño y el código también.*

Preguntas
- ¿Se piensan juntos el diseño y el código?
- ¿Conoce una decisión de interfaz su coste de fabricación, y una elección de código su efecto en la interfaz?
- ¿Se nombra y se elige la deuda de experiencia?

Palancas
- Lenguaje común diseño ↔ desarrollo (tokens, sistema compartido).
- Decidir la deuda con conocimiento de causa, saldarla en cada iteración.
- Hacer que rechazar, darse de baja y cancelar sean tan simples como aceptar, registrarse y suscribirse.

## Ley 2: la influencia del contexto
*El contexto cambia todo lo que se vive de una interfaz. Una buena experiencia se adapta, y sigue siendo utilizable cuando las condiciones se degradan.*

Preguntas
- ¿Responde la experiencia al contexto observable (lugar, momento, dispositivo, red, cultura) en lugar de a un usuario medio?
- ¿Sigue siendo utilizable el producto cuando la red es lenta o la atención está en otra parte?
- ¿Se atiene el producto al contexto que puede observar, sin adivinar un estado interior?

Palancas
- Concebir los casos degradados como casos principales.
- Apoyarse en lo observable, no en la inferencia frágil.

## Ley 3: la coherencia a todas las escalas
*Los mismos motivos se repiten del detalle al sistema. Algunas capas evolucionan rápido, otras despacio.*

Preguntas
- ¿Son coherentes los patrones del componente al sistema entero?
- ¿Se sabe qué puede cambiar rápido y qué debe permanecer estable?
- ¿Respeta un cambio local el sistema entero?

Palancas
- Coherencia mediante motivos reutilizables.
- Separar las capas rápidas de las capas lentas, respetar cada ritmo.

## Ley 4: el acceso para todos
*La experiencia se dirige a humanos muy diversos, y ahora también a máquinas. Los humanos primero.*

Preguntas
- ¿Se sabe a quién excluye este diseño (discapacidad, contexto, cultura)?
- ¿Pueden los motores de búsqueda, asistentes y agentes leer, citar y usar el producto?
- Cuando una IA actúa, ¿se sabe quién decide y quién responde de ello?

Palancas
- Haz primero el producto accesible a las personas. Lo que hagas después para las máquinas también les beneficiará.
- Arquitectura de responsabilidad: reversibilidad, trazabilidad, permisos según el rol de la IA.

## Ley 5: el recuerdo
*Se recuerda el pico y el final. La emoción hace la memoria.*

Preguntas
- ¿Están diseñados el pico y el final de la experiencia?
- ¿Sirve la resonancia buscada al usuario, sin retenerlo en contra de su interés?
- ¿Confiesa la máquina lo que no sabe, en lugar de halagar o inventar?

Palancas
- Cuidar los momentos de transición (onboarding, final, éxito).
- Asumir sus límites, prever pausas, invitar a ir a ver a otra parte.
- Someter cada procedimiento de persuasión a la prueba del cristal: ¿seguiría funcionando si la persona lo viera, y podría ella entonces resistirse?

## Ley 6: la adaptación continua
*Un producto vivo permanece abierto. Aprende y se renueva, sin desorientar nunca a quien lo usa.*

Preguntas
- ¿Aprende el producto sin desorientar a quien lo usa?
- ¿Sigue la adaptación reglas que el equipo domina?
- ¿Conserva el usuario sus referencias cuando todo cambia a su alrededor?

Palancas
- Adaptación gobernada: reglas explícitas, referencias estables.
- Hacer evolucionar sin romper el mapa mental del usuario.

## Ley 7: la Red Viva
*Ningún producto existe solo. La sobriedad es un acto de diseño.*

Preguntas
- ¿Se conocen los efectos del producto en su ecosistema y en los demás productos?
- ¿Se sopesa el coste energético, en particular para los procesos agénticos?
- ¿Se contrasta lo que se gana en ciclos de trabajo con la energía que cuesta?

Palancas
- Pensar los efectos de red y las externalidades como parte del entregable.
- Arbitrar explícitamente el coste energético.

## Ley 8: la interfaz que se desvanece
*En la cima de su arte, la interfaz se borra. Pero lo invisible debe seguir siendo comprensible y estar bajo control.*

Preguntas
- ¿Sigue siendo comprensible para el usuario lo que se desvanece?
- ¿Conserva el usuario el control sobre lo que se decide sin él?
- ¿Aligera el desvanecimiento la ejecución sin ocultar la decisión?

Palancas
- Hacer visible lo esencial de lo que actúa entre bastidores.
- Preservar el control y la posibilidad de retomar el mando.

---

## El gráfico de radar de las 8+1 Leyes

Puntuar una Ley es situarla en una escala de 0 a 5, la misma para las 8+1 Leyes. Cada puntuación describe lo que el equipo hace realmente:

- 0: nadie ha pensado en ello.
- 1: se habla de ello, no se hace nada.
- 2: se hace, a veces.
- 3: se hace, y se ha verificado una vez.
- 4: se mantiene en el tiempo.
- 5: se mantiene, se mide, y la medida ya ha cambiado una decisión.

La puntuación no dice si la respuesta es buena. Dice hasta dónde se ha ocupado el equipo de la pregunta. Para puntuar una Ley, toma sus 3 preguntas una por una. Para cada una, busca quién se la ha planteado, lo que se ha hecho, y lo que lo prueba, un documento, una pantalla, una cifra. Sitúala después en la escala. La Ley toma la puntuación de su pregunta más débil. No se hace media: una pregunta en 1 no se compensa con 2 preguntas en 5. Una pregunta que plantea varias toma la puntuación de su parte más débil. Una pregunta sin objeto para tu producto se tacha, y no cuenta.

**Un ejemplo, la Ley 0 del portal de reserva de salas** (el ejemplo del radar y de la página de decisión). ¿Está escrita la intención antes de la primera maqueta? Sí, una nota de encuadre fechada, releída en cada versión: se mantiene en el tiempo, 4. ¿Se sabe por qué existe el producto, y para quién, antes de elegir la solución? Las quejas de la recepción se cuentan cada mes, y esa cifra ya ha hecho abandonar una función: 5. ¿Se diseña la confianza desde el principio? Los datos conservados están listados desde el principio, y la lista se revisa en cada versión: 4. La Ley 0 vale por tanto 4, la puntuación de su pregunta más débil. Se traslada al eje de la Ley 0 del radar.

Un segundo ejemplo, la Ley 4 del mismo portal. ¿Se sabe a quién excluye el portal? Una reserva ha fallado con el teclado, se habla de ello, no se corrige nada, así que 1. ¿Pueden los asistentes leer el portal? Las etiquetas están limpias, verificadas una vez, así que 3. Ninguna IA actúa en el portal, y la tercera pregunta se tacha. La Ley 4 vale 1.

Una última regla mantiene honesta la escala. Lo que supones sin poder mostrarlo sigue siendo una suposición, y la puntuación se detiene ahí. Una puntuación sin observación no supera 2.

**¿Auditas desde fuera?** Lo que puedes hacer y ver tú mismo en la aplicación cuenta como una observación: un gesto logrado o fallido, una espera cronometrada, una pantalla capturada. Lo que requiere al equipo sigue siendo supuesto, y no supera 2. El radar dice entonces lo que vive el usuario, no lo que el equipo ha querido. Los 9 pasos de «[Auditar sin el equipo (desde fuera)](https://github.com/remirosinski/qed/blob/main/md/es-quantum-expansive-design-qed.md#auditar-sin-el-equipo-desde-fuera)» dan una prueba por Ley, y la manera de leer la escala sin el equipo.

Traslada después las 9 puntuaciones. En el radar, cada Ley tiene su eje: marca la puntuación en el eje, y después une los 9 puntos. La forma dibuja la firma del proyecto, y los huecos muestran dónde actuar primero. Si una IA ha abierto el proyecto y ha puntuado por su lado, traza su línea de otro color: un desfase de 2 puntos o más se discute, y se toma la más baja de las 2 puntuaciones mientras nadie haya ido a comprobarlo. Si solo ha tenido tu descripción, quédate con sus objeciones, no con su línea. En el ejemplo de las páginas para imprimir, la IA es un agente que ha abierto el código y las pantallas del portal.

El radar no es una puntuación global: 2 proyectos con un total parecido pueden tener fuerzas y debilidades opuestas. Se leen los huecos, no la media. Apuntar a 5 en todas partes no es un objetivo. Un producto elige las Leyes que cuentan para él, según su público, su coste, sus plazos o la normativa: una herramienta interna utilizada por 10 expertos no tiene las exigencias de un servicio público. Lo que cuenta es saber por qué una puntuación se queda baja, y haberlo elegido. Las demás escalas del libro no se confunden con esta. Las palancas del puesto de pilotaje, como tu práctica de una IA agéntica, se sitúan en un nivel con nombre: se clasifican, no se puntúan. El Índice de Virtud, sobre 100, es un indicador que se mide, no un ajuste.

### **Este libro, en todos sus formatos**

Esta edición en español está disponible libremente, tanto para los humanos como para sus asistentes. El más ligero es el Markdown. Estos son los 3 formatos:

* **PDF** (18 MB): https://github.com/remirosinski/qed/blob/main/pdf/es-quantum-expansive-design-qed.pdf

* **EPUB** (3 MB): https://github.com/remirosinski/qed/blob/main/epub/es-quantum-expansive-design-qed.epub

* **Markdown** (0,7 MB), para la lectura y la consulta por una IA: https://github.com/remirosinski/qed/blob/main/md/es-quantum-expansive-design-qed.md

Referencia cuántica del libro: **ECU-R-202612292005-DCE**

Es el número de esta versión: la sigla de la ecuación del libro, la fecha y la hora, y luego la sigla del método.
