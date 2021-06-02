* **REST API:** Una API de transferencia de estado representacional (REST), es una interfaz de programación de aplicaciones (API o API web). Una API es un conjunto de definiciones y protocolos que se utiliza para desarrollar e integrar el software de las aplicaciones.

* **¿Cuál es el propósito de una REST API?:** Cuando se envía una solicitud del cliente a través de una API de REST, esta transfiere una representación del estado del recurso requerido a quien lo haya solicitado o al extremo. La información, o representación, se entrega por medio de HTTP en uno de estos formatos: JSON (JavaScript Object Notation), HTML, XLT, Python, PHP o texto sin formato. JSON es el lenguaje de programación más popular, ya que tanto las máquinas como las personas lo pueden comprender y no depende de ningún lenguaje, a pesar de que su nombre indique lo contrario. 

> * Si bien la API de REST debe cumplir todos estos parámetros, resulta más fácil de usar que un protocolo definido previamente, como SOAP (protocolo simple de acceso a objetos), el cual tiene requisitos específicos, como la mensajería XML y la seguridad y el cumplimiento de las operaciones integrados, que lo hacen más lento y pesado. 

> * Por el contrario, REST es un conjunto de pautas que pueden implementarse según sea necesario. Por esta razón, las API de REST son más rápidas y ligeras, cuentan con mayor capacidad de ajuste y, por ende, resultan ideales para el Internet de las cosas (IoT) y el desarrollo de aplicaciones para dispositivos móviles.
***

* **POO - Programación Orientada a Objetos:** La Programación Orientada a Objetos (POO) es un paradigma de programación, es decir, un modelo o un estilo de programación que nos da unas guías sobre cómo trabajar con él. Se basa en el concepto de clases y objetos. Este tipo de programación se utiliza para estructurar un programa de software en piezas simples y reutilizables de planos de código (clases) para crear instancias individuales de objetos. 

* **¿Qué es una Clase?:** Una clase es una plantilla. Define de manera genérica cómo van a ser los objetos de un determinado tipo. Por ejemplo, una clase para representar a animales puede llamarse ‘animal’ y tener una serie de atributos, como ‘nombre’ o ‘edad’ (que normalmente son propiedades), y una serie con los comportamientos que estos pueden tener, como caminar o comer, y que a su vez se implementan como métodos de la clase (funciones).

* **¿Cuáles son los componentes principales de una Clase?:** 
> 1. **Nombre**: Contiene el nombre de la Clase.
> 2. **Atributos**: Representan las propiedades de una clase, tomando como ejemplo la clase humanos, las propiedades podrían ser: nombre, el género, la altura, color de cabello, color de piel, etc.
> 3. **Métodos**: Los métodos son las acciones o comportamiento que una clase puede realizar, siguiendo el mismo ejemplo anterior, estas podrían ser: caminar, comer, dormir, soñar, respirar, nadar, etc. 

* **¿Qué es la Herencia y Polimorfismo?:**
> *  **Herencia**: Nos permite crear nuevas clases a partir de otras. Si tuviéramos una clase “Autos” y quisiéramos crear unas clases “Auto deportivo” o “Auto clásico”, podríamos tomar varias propiedades y métodos de la clase “Autos”. Esto nos da una jerarquía de padre e hijo.
> *  **Polimorfismo**: Proviene de Poli = muchas, morfismo = formas. Se utiliza para crear métodos con el mismo nombre pero con diferente comportamiento.
***

* **¿Por qué usarías TypeScript en lugar de programar en JavaScript?:** TypeScript es un lenguaje de programación construido sobre JavaScript. Este superconjunto de JavaScript dota al lenguaje de varias características adicionales que hacen que podamos escribir código con menos errores, más sencillo, coherente y fácil de probar.
***

* **Describe métodos de autenticación para una REST API:** Es muy importante entender la diferencia entre autentificación y autorización. Empecemos definiendo los términos:

> **Autentificación (authentication):** La autentificación es el proceso o acción de verificar la identidad de un usuario o proceso.
> **Autorización (authorization):** La autorización es una función que especifica los privilegios de acceso del usuario a los recursos de tu servicio.

* **Los 4 métodos principales de autentificación API REST son:**

> * Autentificación básica.
> * Autentificación basada en token.
> * Autentificación basada en clave API.
> * OAuth 2.0 (Autorización abierta).

![Flujo JWT](https://mediaweb.nubentos.com/wp-content/uploads/2019/07/001_Client_API.png)
***

* **Describe los métodos de petición HTTP y para qué se utilizan en una REST API:** HTTP define un conjunto de métodos de petición para indicar la acción que se desea realizar para un recurso determinado. Aunque estos también pueden ser sustantivos, estos métodos de solicitud a veces son llamados HTTP verbs.

>  * **GET:** El método GET  solicita una representación de un recurso específico. Las peticiones que usan el método GET sólo deben recuperar datos.
>  * **POST:** El método POST se utiliza para enviar una entidad a un recurso en específico, causando a menudo un cambio en el estado o efectos secundarios en el servidor.
>  * **PUT:** El modo PUT reemplaza todas las representaciones actuales del recurso de destino con la carga útil de la petición.
>  * **DELETE:** El método DELETE borra un recurso en específico.

![PeticiónHTTP](https://yosoy.dev/wp-content/uploads/2017/12/HTTP.jpg)
***

* **Describe los códigos de estado de respuesta HTTP:** Los códigos de estado de respuesta HTTP indican si se ha completado satisfactoriamente una solicitud HTTP específica. Las respuestas se agrupan en cinco clases:

> * **Respuestas informativas (100–199):**
> > * **100 Continue:** Esta respuesta provisional indica que todo hasta ahora está bien y que el cliente debe continuar con la solicitud o ignorarla si ya está terminada.
> > * **101 Switching Protocol:** Este código se envía en respuesta a un encabezado de solicitud Upgrade (en-US) por el cliente e indica que el servidor acepta el cambio de protocolo propuesto por el agente de usuario.

> * Respuestas satisfactorias (200–299).
> > * **100 Continue:** Esta respuesta provisional indica que todo hasta ahora está bien y que el cliente debe continuar con la solicitud o ignorarla si ya está terminada.
> > * **101 Switching Protocol:** Este código se envía en respuesta a un encabezado de solicitud Upgrade (en-US) por el cliente e indica que el servidor acepta el cambio de protocolo propuesto por el agente de usuario.

> * Redirecciones (300–399).
> * Errores de los clientes (400–499).
> * y errores de los servidores (500–599).

 