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
![image](![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/bd4f26b5-f2e6-49b6-afb0-595b2f678080))

# Vista información
## Modelo de clases