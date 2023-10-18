# Arquitectura, conclusiones y consideraciones

| Tecnologías | Justificación​                  |
|---------------------|-------------------------|
|Lenguajes  de programación | Python |
|Plataforma de despliegue | Docker |
|Bases de datos | Mysql|
|Colas | MQ rabit |
|Frameworks de desarrollo | Flask |

| Listado de componentes  | Propósito y comportamiento esperado | Tecnología Asociada |
|---------------------|-------------------------|-------------------------|
|API |  | Python Flask, Mysql |
|Worker |  | Python Flask, Mysql |
|Colas de mensajes | Gestionar los mensajes de las tareas y el procesamiento |Python Flask, RabbitMQ, Docker |

# Vista funcional
## Modelo componente - conector
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/20487f84-2844-44a9-8475-10af3536bd3b)

# Vista información
## Modelo de clases