# 📡 Actividad: Fundamentos de Redes 

### 1. ¿Qué es cada dispositivo?

| Concepto | ¿Qué es? (en palabras fáciles) | ¿Cómo funciona técnicamente? (lo justo) | Ejemplo de la vida real |
|---|---|---|---|
| **Router** | Es como el **portero de un edificio**. Conecta tu casa (tu red) con la calle (Internet). Sabe a dónde enviar los datos para que salgan o entren. | Usa direcciones IP. Cuando un dato quiere salir de tu red, él lo dirige hacia afuera. | El aparato que te da el internet en tu casa, al que conectas el cable de fibra o el teléfono. |
| **Switch** | Es como el **recepcionista de una oficina**. Conecta muchas computadoras entre ellas, pero solo envía la información a la persona que le toca, no a todos. | Usa direcciones MAC (como un número de identificación único de cada dispositivo). Si "Juan" le manda un mensaje a "María", solo se lo da a María. | El aparato que está en una oficina y tiene muchos cables conectados para que todas las computadoras compartan archivos rápido. |
| **Hub** | Es como un **altavoz que grita a todo el mundo**. Cuando alguien habla, todos escuchan. Si varios hablan a la vez, se hace un lío y no se entiende nada. | Es tonto: recibe un dato y lo copia a todos los puertos. | Es tecnología muy vieja. Ya casi no se usa. |

---

### 2. ¿Cómo funcionan en la práctica?

**¿Qué hace el router?**
Imagina que quieres enviar una carta a un amigo en otra ciudad. El router es la **oficina de correos**: mira la dirección (IP) y decide si la carta se queda en tu ciudad o la manda a otra.

**¿Cómo decide el switch?**
El switch es como un **organizador con memoria**. La primera vez que alguien le habla, aprende dónde está. La próxima vez, ya sabe exactamente a quién entregarle el mensaje sin molestar a los demás.

**¿Por qué el hub es viejo?**
Porque no aprende nada. Si tienes 5 personas conectadas a un hub, cada vez que una habla, las otras 4 escuchan aunque no sea para ellas. Si dos hablan al mismo tiempo, se arma un "ruido" y nadie entiende nada.

---

### 3. ¿Por qué me importa esto si soy desarrollador?

**El router en una petición a una API**
Cuando haces `fetch("https://api.miapp.com")`, tu código no viaja solo. El **router** es el que le dice: "Ok, este dato tiene que salir de tu computadora, ir por Internet, y llegar al servidor de la API". Sin router, no hay Internet.

**El switch en un backend**
Imagina que tienes 10 servidores trabajando juntos. El **switch** es el que hace que se comuniquen entre ellos rápidamente. Sin un switch bueno, aunque tu código esté perfecto, la base de datos y el servidor web no se pueden hablar y todo se traba.

**Problemas de red que rompen tu app (aunque tu código esté bien)**
- Si el **router** se sobrecalienta o se cae, nadie puede entrar a tu app.
- Si el **switch** se satura (mucho tráfico), tus servidores se vuelven lentos o dejan de hablar entre ellos.
- Si un cable está mal conectado, la app va a fallar de forma intermitente y no sabrás por qué.

---

### 4. Caso práctico: "Los usuarios no pueden entrar a mi app"

**¿Podría ser el router?**
Sí. Si el router que conecta tu empresa con Internet está fallando, tus usuarios no pueden llegar hasta tus servidores. Es como si la carretera principal estuviera cortada.

**¿Podría ser el switch?**
Sí. Si el switch que conecta tu base de datos con tu servidor web está dañado, aunque el servidor web esté funcionando, no puede pedirle datos a la base de datos. Tu app se ve "caída" pero el código está bien.

**¿Cómo saber si es red o código?**
1.  **Prueba desde otro lugar:** si desde tu casa funciona y desde tu oficina no, es problema de red de tu oficina.
2.  **Pregunta a otros usuarios:** si nadie puede entrar, es probable que sea un problema de red general (router caído).
3.  **Mira los servidores:** si los servidores están encendidos, sin errores raros, pero no reciben peticiones, el problema es de red antes de llegar a ellos.

---

### 5. La analogía para que quede claro

| Dispositivo | Analogía simple |
|-------------|----------------|
| **Router** | **La oficina de correos de tu ciudad.** Recibe las cartas (datos) y decide si van a otra ciudad (Internet) o se quedan en la misma (tu red local). |
| **Switch** | **El recepcionista de un edificio.** Sabe exactamente en qué oficina está cada persona. Cuando llega un mensaje, lo entrega directo sin molestar a los demás. |
| **Hub** | **Un tipo con un megáfono en una plaza.** Cada vez que alguien quiere decir algo, él lo grita para que todos escuchen. Si dos hablan al mismo tiempo, no se entiende nada. |

---

### 🎁 Bonus (extra)

**¿Y el balanceador de carga?**
Es como un **repartidor inteligente**. Cuando muchos usuarios entran a tu app, él decide a qué servidor enviar cada uno para que ninguno se sobrecargue. Está después del router y antes de los switches.

**¿Y esto en la nube (AWS, Azure)?**
En la nube, todo esto es virtual, pero funciona igual:
- El **router** se llama "Internet Gateway" o "Tabla de enrutamiento".
- El **switch** está implícito en las "subredes virtuales".
- El **balanceador de carga** es un servicio que contratas aparte.

Como desarrollador, en la nube configuras estos elementos con código (por ejemplo, con Terraform), pero la idea es la misma.

---

### 🗣️ Para cerrar tu presentación (dicho simple)

> "Entender redes no es solo para los de sistemas.  
> Nos ayuda a nosotros, los desarrolladores, a saber por qué nuestra app se cae aunque el código esté bien.  
> Nos permite encontrar el problema más rápido, hablar con los de infraestructura, y construir apps que realmente funcionan cuando hay muchos usuarios.  
> **Un programador que sabe de redes es un programador que resuelve problemas de verdad."**

