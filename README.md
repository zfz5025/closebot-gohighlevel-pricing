# CloseBot GoHighLevel español: cómo conectarlos en 6 pasos, qué plan necesitas y cuánto cuesta al mes (tabla de precios y límites de la billetera)

CloseBot se conecta a GoHighLevel por OAuth desde la página **Sources**, y el proceso completo son seis pasos que se resuelven en menos de cinco minutos si ya tienes la sesión de HighLevel abierta. El plan Business arranca en **$64/mes** y el Agency en **$397/mes**, con una versión gratuita de 100 respuestas de IA al mes para probar la conexión sin pagar.

Aquí tienes los seis pasos exactos, qué se configura después, qué incluye cada plan y en qué se va el dinero cuando empiezas a mandar mensajes de verdad.

## Qué plan te toca antes de tocar nada

La regla es sencilla: una sola cuenta o un negocio local se apaña con el plan gratuito y sube a Business cuando pase de 100 respuestas al mes. Una agencia que revende o pone su marca necesita Agency, porque es el único con re-facturación y portal white-label.

> **Resumen rápido:** empieza gratis si solo quieres comprobar que el OAuth funciona y que el bot responde como esperas. Business para una empresa con una o varias subcuentas propias. Agency si vas a cobrarle a clientes por el servicio.

👉 [Ver los tres planes con precios actualizados](https://closebot.com/plans?fpr=li87)

| Plan | Para quién | Precio de partida | Respuestas incluidas | Entrar |
| --- | --- | --- | --- | --- |
| **Free** | Probar la conexión con GHL y un negocio pequeño | $0 | 100 respuestas de IA al mes | [Empezar gratis](https://closebot.com/plans?fpr=li87) |
| **Business** | Una empresa, una o varias subcuentas propias | desde **$64/mes** | Desde 500/mes, ampliable hasta 100.000 según configuración | [Ver plan Business](https://closebot.com/plans?fpr=li87) |
| **Agency** | Agencias que revenden, white-label y varios clientes | desde **$397/mes** | Pago por uso, alrededor de $0.012 por mensaje re-facturable | [Ver plan Agency](https://closebot.com/plans?fpr=li87) |

Los importes son los que muestra la página oficial de CloseBot. En G2 aparece otra referencia, **desde $53/mes** para Business y **desde $331/mes** para Agency, con datos que la propia CloseBot proporcionó a la plataforma. Esa diferencia viene de la fecha del dato y de la configuración que se toma como base, así que el número que manda es el que veas en el checkout antes de pagar.

## Cómo conectar CloseBot a GoHighLevel en seis pasos

El flujo oficial está documentado por CloseBot y no requiere API key ni configuración en el lado de HighLevel. Todo se hace desde el panel de CloseBot.

1. Entra en **Sources** y pulsa para añadir una fuente nueva.
2. Elige **HighLevel Sub-Account** y pulsa **Connect**. Se abre una ventana emergente de OAuth.
3. Selecciona el workspace o la cuenta que quieres autorizar. Si no tienes sesión iniciada en HighLevel, te pedirá usuario y contraseña primero.
4. Ve a la pestaña que se abrió con los permisos de la app CloseBot y baja hasta el final para aprobarlos.
5. En HighLevel elige la subcuenta concreta que quieres conectar y vuelve a la pestaña de CloseBot.
6. De vuelta en CloseBot, pulsa **Add Source**. Llegas a la lista de Sources y ahí confirmas que la conexión quedó registrada.

Los tres tropiezos habituales son el bloqueador de ventanas emergentes, que corta el OAuth antes de que aparezca la pantalla de permisos; no tener la sesión de HighLevel iniciada en el mismo navegador; y elegir la subcuenta equivocada en el paso 5. Si te pasa lo último, no hay que deshacer nada: repites el flujo y seleccionas la correcta.

## Qué configurar después de conectar la subcuenta

La conexión solo abre la puerta. El bot no hace nada útil hasta que le digas qué vender, cómo hablar y cuándo pasar la conversación a una persona. Estas son las piezas que se tocan en la configuración:

- **Proveedor de IA y clave.** CloseBot trabaja con OpenAI, Claude y Gemini. Necesitas la clave del proveedor que elijas antes de crear el agente.
- **Persona e instrucciones de respuesta.** Aquí defines el papel del bot, qué puede decir y qué no, y el tono de voz. Es la parte que más impacta en la calidad de las conversaciones.
- **Job Flow.** El flujo de trabajo del agente: qué objetivo persigue en cada conversación, qué preguntas hace y en qué momento ofrece una cita.
- **Reglas por etiquetas y canales.** Controlas qué contactos atiende el bot según la etiqueta que traigan y por qué canal llegan. Sirve para que no conteste a clientes que ya están en manos de un comercial.
- **Plantilla de agendamiento.** Se arranca con una plantilla y se ajusta al calendario real. Sin esto el bot puede detectar intención de cita pero no cerrarla.
- **Base de conocimiento.** Subes documentos o pasas una URL del sitio para que la IA consulte información concreta de tu negocio, productos o servicios durante la conversación.
- **Seguimiento automático.** CloseBot envía mensajes de seguimiento según el contexto de la conversación, no con una secuencia fija.
- **Panel de depuración.** Puedes probar el flujo antes de desplegarlo, algo que varios usuarios de G2 mencionan como una de las funciones que más usan.

La integración con GHL hace tres cosas por debajo: etiqueta contactos automáticamente, mapea la información recogida a campos personalizados y dispara automatizaciones dentro de GoHighLevel a partir de lo que ocurrió en la conversación. Eso significa que el bot puede dejar el CRM actualizado sin que nadie copie y pegue datos.

Hay una advertencia que se repite en las reseñas: si configuras demasiado, el bot empeora. Un fundador lo resume así en G2, "no es algo que puedas simplemente encender y esperar resultados perfectos". La recomendación es empezar con un objetivo claro (agendar o calificar) y añadir complejidad después.

## Cuánto cuesta de verdad: planes, billetera y excedentes

El precio del plan no es el coste final si mandas volumen. CloseBot cobra por uso y el mecanismo cambia según el tipo de cuenta.

**Business** prepaga el uso dentro de la suscripción. Eliges una configuración según tus mensajes estimados, asientos y almacenamiento de conocimiento. Si te pasas del límite, el excedente se cobra desde la billetera a **2x la tarifa estándar**. El ejemplo que da la documentación oficial: un plan de 1.000 mensajes sale a $0.04 por mensaje si los usas todos; si te pasas y tienes activada la protección de excedentes, esos mensajes extra se cobran a $0.08.

**Agency** paga según consume y puede repercutir ese coste al cliente. La página de precios indica **$0.012 por mensaje enviado**, re-facturable. Cada hora se calcula el uso de mensajes, asientos y almacenamiento de conocimiento, y se descuenta de la billetera de la agencia y de la de sus clientes.

Hay un detalle de facturación que casi nadie menciona y que puede cambiar la cuenta: **1 mensaje equivale a 1 segmento**, salvo que uses el Agent Node con la opción de potencial ilimitado activada. En ese caso se factura por tokens, no por segmentos, y el coste por mensaje puede subir. Si tu flujo depende de instrucciones largas y muchas herramientas dentro del Agent Node, haz números antes de escalar.

El precio de CloseBot se suma a lo que ya pagas por GoHighLevel. Son dos suscripciones distintas y CloseBot no incluye tu plan de GHL.

Sobre el control del gasto, un usuario de G2 señaló que desde el cambio a la billetera prepaga el panel de facturación requiere investigar para entender qué consume créditos y cuándo baja el saldo, y pidió avisos más claros de saldo bajo. La respuesta oficial recomienda crear un dashboard en **Reports** para ver el historial de uso y activar la recarga automática, que una vez configurada funciona sin intervención.

👉 [Empezar con el plan gratuito y decidir después](https://app.closebot.com/a?fpr=li87)

## Lo que dicen los usuarios de G2 (y lo que no)

Estas valoraciones están recogidas en G2, no son una prueba propia. Sirven para ver patrones, no para tomarlas como verdad absoluta.

**Lo que funciona bien.** Varios usuarios describen respuestas que suenan humanas y no robóticas, y destacan la calificación y la reserva de citas. Un COO de una empresa pequeña calcula que su equipo de soporte ahorra **entre 2 y 3 horas al día** delegando consultas en CloseBot, y que solo alrededor del **2% de las respuestas** necesita revisión, en su caso por problemas en su propia documentación. Un consultor de tecnología vio una **tasa de reserva del 4%** en leads que llevaban meses sin responder. Un systems engineer menciona que puede usar **un solo bot en varias subcuentas** sin desplegar instancias separadas, y que el panel de depuración le permite probar antes de publicar. Un fundador valora el nodo de agente porque sustituye la configuración paso a paso por un único nodo de IA.

**Lo que falla o incomoda.** El mismo usuario que ahorra horas de soporte reconoce que las limitaciones iniciales vinieron de su propio desconocimiento, no del sistema. Un lead tech de una empresa pequeña reporta dos problemas concretos: los informes no distinguen con precisión las reservas que genera el bot de las que genera el equipo humano, lo que le creó resistencia interna, y sufrió **desconexiones por actualizaciones de la API de GoHighLevel**. Un usuario de Ghana considera que el precio es alto para mercados no estadounidenses y pide tarifas por región. Y el panel de facturación, como ya vimos, no es intuitivo tras el cambio a la billetera prepaga.

## ¿Te conviene CloseBot o la IA nativa de GoHighLevel?

CloseBot tiene sentido si ya vives dentro de GoHighLevel y necesitas una capa conversacional que califique y agende sin que un humano esté pendiente del inbox. La integración nativa con GHL es su ventaja real: etiquetas, campos personalizados y automatizaciones se mueven solos.

La alternativa gratuita es la Conversation AI nativa de GoHighLevel. Un consultor de tecnología que comparó ambas en G2 afirma que la nativa "a menudo da respuestas incorrectas y falla en las citas", y que CloseBot le parece una mejora clara. Es la opinión de un usuario, no un veredicto: si tu volumen es bajo y solo necesitas respuestas simples, la opción incluida en GHL puede bastarte y ahorrarte la suscripción.

**Te conviene CloseBot si:** ya usas GHL, recibes leads fuera de horario, quieres agendar sin intervención y estás dispuesto a dedicar una tarde a la persona y al Job Flow.

**No te conviene si:** no usas GHL, necesitas algo que funcione sin configurar nada, o tu presupuesto es muy ajustado y solo quieres responder preguntas frecuentes.

## Preguntas frecuentes

**¿Necesito un plan de pago para conectar GoHighLevel?**
No. El plan Free incluye 100 respuestas de IA al mes, conexiones de cuenta ilimitadas, subidas ilimitadas, un asiento de equipo y agentes ilimitados. No incluye re-facturación ni white-label. Los límites exactos de cada plan conviene confirmarlos en la página oficial antes de decidir.

**¿Puedo usar un solo bot en varias subcuentas?**
Sí. Un usuario de G2 lo confirma y la orientación del producto apunta a eso: un agente puede atender varias subcuentas de HighLevel sin duplicar instancias. El plan Agency está pensado precisamente para gestionar varios clientes desde un mismo panel.

**¿CloseBot sustituye a GoHighLevel?**
No. GoHighLevel sigue siendo el CRM y el sistema de calendarios y automatizaciones. CloseBot es la capa de conversación que se conecta a él.

**¿Qué pasa si me paso de mensajes en Business?**
El excedente se cobra desde la billetera a 2x la tarifa estándar, siempre que tengas activada la protección de excedentes. Si el volumen es alto y variable, el modelo de pago por uso de Agency puede salir mejor.

## Cómo elegir en dos minutos

Una sola subcuenta o un negocio local: empieza en Free y pasa a Business cuando las 100 respuestas se te queden cortas. Varias subcuentas propias con volumen: Business con el tramo de mensajes que corresponda. Agencia que cobra a clientes, revende o pone su marca: Agency, sin discusión.

Antes de pagar, confirma dos cosas. Primera, el importe exacto y el tramo de mensajes en el checkout, porque las referencias de terceros y la página oficial no siempre coinciden. Segunda, que la subcuenta de GHL que vas a conectar es la correcta y que tienes permisos para autorizar la app.

👉 [Elegir plan en CloseBot y conectar tu subcuenta de GoHighLevel](https://app.closebot.com/a?fpr=li87)
