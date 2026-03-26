# Reporte Técnico: Protocolo de Consenso en Stellar (SCP)

## Introducción

El protocolo de consenso es un mecanismo que permite que los nodos de una red blockchain lleguen a un acuerdo sobre qué transacciones son válidas y deben registrarse en el libro mayor. En el caso de Stellar, se utiliza el **Stellar Consensus Protocol (SCP)**, el cual permite validar transacciones de forma rápida y segura sin necesidad de minería.

Este protocolo se basa en un sistema llamado **consenso federado**, donde cada nodo elige en qué otros nodos confiar para validar la información dentro de la red.

---

## Funcionamiento del Stellar Consensus Protocol (SCP)

El Stellar Consensus Protocol es el mecanismo que permite que los nodos de la red Stellar se pongan de acuerdo sobre el estado del **Ledger**. A diferencia de otras redes blockchain, SCP no utiliza minería ni prueba de trabajo.

El proceso funciona de la siguiente manera:

1. Un usuario crea una transacción y la envía a la red.
2. Los nodos validadores reciben la transacción.
3. Cada nodo consulta a otros nodos en los que confía.
4. Si un grupo suficiente de nodos está de acuerdo, se alcanza el consenso.
5. La transacción se agrega al Ledger de la red.

Este proceso permite confirmar transacciones en pocos segundos.

---

## Nodos Validadores y Quorum

Dentro de la red Stellar existen **nodos validadores**, los cuales participan en el proceso de consenso.

Para llegar a un acuerdo, los nodos utilizan el concepto de **Quorum**.  
Un quorum es un conjunto de nodos que deben estar de acuerdo para validar una transacción.

Cada nodo define en qué otros nodos confía, formando así una red de confianza distribuida.

---

## Quorum Slices

Un **Quorum Slice** es un subconjunto de nodos en los que un nodo confía para validar transacciones.

Esto significa que cada nodo puede tener diferentes grupos de confianza.  
Cuando suficientes nodos coinciden en sus decisiones, se forma un **Quorum completo**, lo que permite validar las transacciones.

Este sistema hace que la red sea flexible y descentralizada.

---

## Uso del Simulador Quorum Explorer

El simulador **Quorum Explorer** permite analizar cómo se conectan los nodos dentro de la red Stellar y cómo se forman los quórums.

Mediante esta herramienta se pueden observar:
<img width="1739" height="875" alt="image" src="https://github.com/user-attachments/assets/a101b47f-695f-4e14-ae75-603deadf584f" />


- Las conexiones entre nodos
- Los grupos de confianza
- La forma en que se alcanza el consenso

Esto ayuda a entender mejor cómo la red mantiene su seguridad y estabilidad.
<img width="1730" height="858" alt="image" src="https://github.com/user-attachments/assets/dfada232-d426-400c-8926-42840c4b2136" />



---

## Ventajas del Protocolo SCP

El protocolo de consenso de Stellar tiene varias ventajas:

- Confirmación rápida de transacciones
- Costos de transacción muy bajos
- No requiere minería
- Bajo consumo de energía
- Alta eficiencia en la validación de transacciones

Estas características hacen que Stellar sea una red adecuada para pagos digitales y transferencias internacionales.

---

## Limitaciones del Protocolo SCP

A pesar de sus ventajas, el protocolo también presenta algunas limitaciones:

- Dependencia de nodos confiables dentro de la red
- Posible centralización en algunos quórums
- Requiere una correcta configuración de los nodos

Si muchos nodos dependen de los mismos validadores, podría reducirse el nivel de descentralización.

---

## Conclusión

El Stellar Consensus Protocol es un mecanismo eficiente que permite validar transacciones de forma rápida y segura sin necesidad de minería. Su sistema basado en **quorum y quorum slices** permite que los nodos lleguen a acuerdos dentro de la red de manera distribuida.

Gracias a este modelo, Stellar puede procesar transacciones en pocos segundos y con costos muy bajos. Sin embargo, es importante mantener una buena distribución de nodos para evitar posibles problemas de centralización dentro de la red.