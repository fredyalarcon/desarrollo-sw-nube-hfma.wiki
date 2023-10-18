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
|API | Gestiona la creación de los usuarios, generación del token y gestiona las tareas de conversión de archivos. | Python Flask, Mysql, Docker |
|Worker | Procesa la conversión del archivo. | Python Flask, Mysql, Docker |
|Colas de mensajes | Gestionar los mensajes de las tareas para que puedan ser procesadas |RabbitMQ, Docker |

# Vista funcional
## Modelo componente - conector
![image](https://github.com/fredyalarcon/desarrollo-sw-nube-hfma/assets/124097969/2718be9d-e361-4e1d-9915-d4f29827de58)

# Vista información
## Modelo de clases