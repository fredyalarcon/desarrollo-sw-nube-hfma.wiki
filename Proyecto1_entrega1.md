# Arquitectura, conclusiones y consideraciones

### Tecnologías utilizadas
| Funcionalidad | Nombre              |
|---------------------|-------------------------|
|Lenguajes  de programación | Python |
|Plataforma de despliegue | Docker |
|Bases de datos | Mysql|
|Colas | RabbitMQ |
|Frameworks de desarrollo | Flask |

### Componentes
| Listado de componentes  | Propósito y comportamiento esperado | Tecnología Asociada |
|---------------------|-------------------------|-------------------------|
|API |  | Python Flask, Mysql, Docker |
|Worker |  | Python Flask, Mysql, Docker |
|Colas de mensajes | Gestionar los mensajes de las tareas y el procesamiento |RabbitMQ, Docker |

# Vista funcional
## Modelo componente - conector
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/20487f84-2844-44a9-8475-10af3536bd3b)

# Vista información
## Modelo de clases