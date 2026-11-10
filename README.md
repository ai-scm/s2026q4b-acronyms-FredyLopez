# Acronyms – Micro-assignment

## 1. KISS, CQRS, SOLID, JWT y XSS

### 1.1. KISS – Keep It Simple, Stupid
Es un principio de diseño de software que establece que las soluciones deben mantenerse tan simples como sea posible, evitando complejidad innecesaria.

Puntos clave:
- Priorizar soluciones sencillas y fáciles de entender.
- Evitar código excesivamente complejo.
- Facilitar el mantenimiento y la modificación del software.

Ejemplo: Utilizar una función sencilla para validar un correo electrónico en lugar de desarrollar un sistema complejo para realizar esa misma tarea.

### 1.2. CQRS – Command Query Responsibility Segregation
Es un patrón arquitectónico que separa las operaciones que modifican información (Commands) de las operaciones que únicamente consultan información (Queries).

Puntos clave:
- Commands: realizan operaciones que modifican el estado del sistema.
- Queries: permiten consultar información sin modificarla.
- Facilita la optimización independiente de las operaciones de lectura y escritura.

Ejemplo: En una aplicación bancaria, realizar una transferencia es un Command porque modifica los saldos, mientras que consultar el saldo es un Query porque únicamente obtiene información.

### 1.3. SOLID
Es un conjunto de cinco principios de diseño orientado a objetos que buscan desarrollar software más organizado, flexible, mantenible y fácil de extender.

Sus cinco principios son:
- **S** – *Single Responsibility Principle*: Establece que una clase debe tener una única responsabilidad principal y una sola razón para cambiar, evitando mezclar diferentes funcionalidades.
- **O** – *Open/Closed Principle*: Establece que el software debe estar abierto para extender sus funcionalidades, pero cerrado para modificar constantemente el código existente. Esto significa que podemos agregar nuevas características sin alterar innecesariamente lo que ya funciona..
- **L** – *Liskov Substitution Principle*: Establece que una clase derivada debe poder reemplazar a su clase base sin alterar el comportamiento esperado del programa. En otras palabras, las clases que heredan de otra deben respetar las funcionalidades y condiciones establecidas por la clase original..
- **I** – *Interface Segregation Principle*: Establece que es mejor tener interfaces pequeñas y específicas que obliguen a las clases a implementar únicamente los métodos que realmente necesitan.
- **D** – *Dependency Inversion Principle*: Establece que los componentes principales de una aplicación deben depender de abstracciones y no directamente de implementaciones específicas. Esto permite cambiar herramientas o servicios sin modificar la lógica principal del sistema..

### 1.4. JWT – JSON Web Token

Es un estándar que permite transmitir información entre dos partes mediante un token en formato JSON. Se utiliza principalmente en mecanismos de autenticación y autorización.

Puntos clave:
- Permite transmitir información mediante tokens.
- Está compuesto por tres partes: Header, Payload y Signature.
- Se utiliza frecuentemente para gestionar la autenticación de usuarios.
- Su contenido está codificado, pero no necesariamente cifrado.

Ejemplo: Cuando un usuario inicia sesión, el servidor puede generar un JWT que el cliente utiliza posteriormente para identificarse en nuevas solicitudes.

### 1.5. XSS – Cross-Site Scripting

Es una vulnerabilidad de seguridad web que ocurre cuando una aplicación permite ejecutar scripts maliciosos en el navegador de otros usuarios. Afecta principalmente a aplicaciones web, porque puede permitir ejecutar código JavaScript no autorizado y comprometer información o sesiones de usuarios. Se previene mediante validación, sanitización y codificación adecuada del contenido.

Ejemplo: Una aplicación permite publicar comentarios sin tratar correctamente su contenido, permitiendo que un atacante introduzca código JavaScript que se ejecute cuando otros usuarios visualicen el comentario.

## 2. LLM, GRASP y SoC + SRP + DRY + YAGNI

### 2.1. LLM – Large Language Model

Es un modelo de inteligencia artificial entrenado con grandes cantidades de datos textuales para aprender patrones, relaciones y estructuras del lenguaje humano. Utiliza redes neuronales, principalmente arquitecturas Transformer, para comprender el contexto y generar respuestas en lenguaje natural. Se utiliza en tareas como responder preguntas, generar textos, resumir documentos, traducir idiomas y asistir en programación.

Ejemplo: ChatGPT utiliza modelos de lenguaje de gran tamaño para responder preguntas, explicar conceptos y generar código.

### 2.2. GRASP – General Responsibility Assignment Software Patterns
Es un conjunto de nueve patrones de diseño que ayudan a decidir qué clase u objeto debe encargarse de cada responsabilidad dentro de una aplicación. Su objetivo es organizar mejor el código, evitar que una clase concentre demasiadas tareas y reducir las dependencias innecesarias entre componentes.
En otras palabras, GRASP proporciona criterios para distribuir correctamente las responsabilidades de un sistema, buscando que sus componentes sean fáciles de entender, modificar y mantener.

Sus nueve patrones principales son:

1. Information Expert (Experto en información)
Establece que una responsabilidad debe asignarse a la clase que posee la información necesaria para realizarla. La idea es evitar que una clase tenga que solicitar información constantemente a otras para cumplir una tarea.

2. Creator (Creador)
Ayuda a determinar qué clase debe encargarse de crear los objetos de otras clases. Generalmente, una clase debe crear objetos que contiene, utiliza frecuentemente o tiene la información necesaria para inicializar.

3. Controller (Controlador)
Establece que las solicitudes o acciones que recibe el sistema deben ser gestionadas por un objeto controlador, que coordina las operaciones necesarias sin concentrar toda la lógica del negocio.

4. Low Coupling (Bajo acoplamiento)
Busca reducir las dependencias entre las clases. El acoplamiento representa el grado de dependencia que tiene una clase respecto a otras. Cuanto menor sea, más fácil será modificar una parte del sistema sin afectar las demás.

5. High Cohesion (Alta cohesión)
Establece que una clase debe tener responsabilidades relacionadas entre sí y enfocadas en un propósito específico. La cohesión representa qué tan relacionadas están las tareas que realiza un componente

6. Polymorphism (Polimorfismo)
Propone utilizar el polimorfismo para manejar comportamientos diferentes mediante una misma interfaz o clase base. Esto permite que distintos objetos respondan a una misma operación de acuerdo con su propia implementación.

7. Pure Fabrication (Fabricación pura)
Consiste en crear una clase que no representa necesariamente un elemento del mundo real, pero que permite organizar mejor las responsabilidades y evitar dependencias innecesarias.

8. Indirection (Indirección)
Consiste en introducir un intermediario entre dos componentes para evitar que dependan directamente uno del otro. Esto facilita reemplazar o modificar componentes sin afectar al resto del sistema.

9. Protected Variations (Variaciones protegidas)
Busca proteger los componentes del sistema frente a cambios en otros componentes o tecnologías. Para conseguirlo, utiliza interfaces y abstracciones que permiten mantener estable la comunicación entre ellos.

### 2.3. SoC + SRP + DRY + YAGNI (Principios de diseño y desarrollo de software)
Son cuatro principios que se complementan para desarrollar software organizado, fácil de mantener y sin complejidad innecesaria. Aunque cada uno aborda un aspecto diferente, todos buscan mejorar la estructura del código y evitar problemas durante su desarrollo y evolución.

1. SoC – Separation of Concerns (Separación de preocupaciones)
Consiste en dividir un sistema en diferentes componentes, donde cada uno se encarga de una responsabilidad o preocupación específica. Esto evita mezclar funcionalidades que deberían estar separadas y facilita modificar una parte del sistema sin afectar las demás.

2. SRP – Single Responsibility Principle (Principio de responsabilidad única)
Establece que una clase o módulo debe tener una única responsabilidad principal y una sola razón para cambiar. Busca evitar que un mismo componente realice tareas que no están directamente relacionadas.

3. DRY – Don't Repeat Yourself (No te repitas)
Establece que debemos evitar duplicar código o lógica dentro de una aplicación. Cuando una misma funcionalidad se necesita en diferentes partes del sistema, es preferible centralizarla y reutilizarla.

4. YAGNI – You Aren't Gonna Need It (No lo vas a necesitar)
Establece que no debemos desarrollar funcionalidades anticipadamente si todavía no existe una necesidad real de implementarlas. Busca evitar código innecesario, complejidad adicional y tiempo invertido en características que posiblemente nunca se utilicen.

En conjunto: estos cuatro principios buscan que el software tenga una estructura clara, responsabilidades bien distribuidas, código reutilizable y únicamente las funcionalidades necesarias. Su aplicación facilita el mantenimiento y evita complejidad innecesaria a medida que el proyecto crece.

## 3. RAG y CAP

### 3.1. RAG – Retrieval-Augmented Generation
Es una arquitectura de inteligencia artificial que combina la recuperación de información externa (Retrieval) con la generación de respuestas mediante un modelo de lenguaje (Generation).

Su objetivo es proporcionar información relevante al modelo para generar respuestas más contextualizadas y fundamentadas en fuentes específicas.
Puntos clave:
- Combina modelos de lenguaje con fuentes externas de información.
- Permite consultar documentos y bases de conocimiento propias.
- Enriquece el contexto que recibe el modelo.
- Puede reducir respuestas incorrectas, aunque no garantiza eliminarlas.
  
¿Cómo funciona?
1. El usuario realiza una pregunta.
2. El sistema busca información relevante en documentos o bases de conocimiento.
3. La información recuperada se incorpora al contexto de la pregunta.
4. El modelo de lenguaje utiliza ese contexto para generar una respuesta.

Ejemplo: Una universidad puede implementar un asistente virtual que consulte reglamentos, calendarios académicos y documentos institucionales para responder preguntas de los estudiantes.

### 3.2. CAP – CAP Theorem

Es un teorema relacionado con los sistemas distribuidos que establece que, ante una partición de red, un sistema distribuido debe elegir entre garantizar consistencia (Consistency) o disponibilidad (Availability).

Sus tres propiedades son:
- Consistency (Consistencia): todos los nodos muestran los mismos datos después de una operación de escritura completada.
- Availability (Disponibilidad): cada solicitud recibida obtiene una respuesta, aunque los datos no necesariamente estén actualizados.
- Partition Tolerance (Tolerancia a particiones): el sistema continúa operando a pesar de interrupciones en la comunicación entre sus nodos.

Ejemplo: Se tiene una aplicación bancaria que distribuye su información entre dos servidores. Si ambos pierden la comunicación por un problema de red, el sistema puede priorizar la consistencia, rechazando temporalmente algunas operaciones para evitar entregar información desactualizada, o priorizar la disponibilidad, permitiendo continuar respondiendo solicitudes aunque exista el riesgo de utilizar datos temporalmente inconsistentes.

Importante: CAP no significa que siempre se deban abandonar dos propiedades. Establece que, cuando ocurre una partición de red, no es posible garantizar simultáneamente consistencia y disponibilidad en los términos definidos por el teorema.
