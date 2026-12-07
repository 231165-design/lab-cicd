# ADR-0003: Qué es arquitectura y qué es infraestructura en lab-fallas

Estado: propuesto · Autores: 231165-design, charlie-1-9 · Fecha: 2026-12-07

## Contexto

Tenemos un servicio pequeño (FastAPI) que corre en AWS detrás de un balanceador. Antes lo subíamos a mano (docker push y clics en la consola). Ahora la infraestructura está descrita en una plantilla de CloudFormation (infra/servicio.yaml) y el despliegue lo hace un pipeline de GitHub Actions al unir un PR a main, sin claves de AWS guardadas (OIDC). Este ADR separa qué decisiones son de arquitectura (A), cuáles de infraestructura (I) y cuáles son ambas, y dice quién puede revertir cada una.

## Tabla de decisiones

### Del sistema

| # | Decisión | Tipo | Puerta | Quién decide | Qué costaría cambiarla |
|---|---|---|---|---|---|
| 1 | Servicio HTTP sin estado propio, replicable (varias réplicas iguales) | A | Dos vías al inicio; una vía cuando hay clientes que dependen del contrato | Equipo | Medio: hay que mover el estado fuera de la réplica |
| 2 | El contador vive en la memoria de cada réplica; con REDIS_URL pasa a un almacén compartido | Ambas | Dos vías | Equipo | Bajo: es una variable de entorno, pero hay que desplegar un Redis |
| 3 | Contrato de la API: GET / y GET /health devuelven JSON con la versión | A | Una vía (los clientes y el balanceador dependen de él) | Equipo | Alto: rompe a quien consuma la API |
| 4 | Contenedor Docker (Python slim, usuario no administrador) | Ambas | Dos vías | Equipo | Bajo: cambiar el Dockerfile y reconstruir |
| 5 | Cómputo: ECS Fargate con 2 tareas (sin servidores propios) | I | Dos vías | Equipo | Medio: reescribir la plantilla de infra/ |
| 6 | Balanceador ALB con health check en /health | Ambas | Dos vías | Equipo | Bajo: cambiar la plantilla |
| 7 | Región us-east-2 (Ohio) | I | Dos vías, con costo si hay datos | Equipo y política de la cuenta | Medio: cambia la URL y hay que recrear todo |
| 8 | Red: VPC sin NAT Gateway, tareas con IP pública | I | Dos vías | Equipo | Bajo en código; un NAT cuesta US$ 0.045 por hora |
| 9 | Despliegue gradual con DeploymentCircuitBreaker (vuelve a la versión anterior si la nueva no arranca sana) | Ambas | Dos vías | Equipo | Bajo |

### Del pipeline

| # | Decisión | Tipo | Puerta | Quién decide | Qué costaría cambiarla |
|---|---|---|---|---|---|
| 10 | CI en cada PR: cfn-lint, docker build y prueba de humo en /health | Ambas | Dos vías | Equipo | Bajo: editar despliegue.yml |
| 11 | CD solo con push a main y solo si el CI pasó | Ambas | Dos vías | Equipo | Bajo |
| 12 | Credenciales con OIDC (sin claves de larga duración) y 2 roles: RolPipeline y RolCloudFormation | I | Dos vías, pero es la decisión de seguridad más difícil de deshacer sin riesgo | Equipo y quien administra la cuenta AWS | Medio: usar claves implicaría guardar un secreto que no vence |
| 13 | main protegida: PR obligatorio, 1 aprobación de otra persona y check revisar | I | Dos vías | Dueño del repositorio | Bajo |
| 14 | Etiqueta de imagen = 7 primeros caracteres del commit | Ambas | Dos vías | Equipo | Bajo: permite volver a una versión exacta |
| 15 | Repositorio público (para que las reglas de main funcionen en la cuenta gratuita) | I | Dos vías, con riesgo: lo publicado queda visible | Dueño del repositorio | Bajo, pero nada que dé acceso debe estar en el repositorio |

## Las «ambas», partidas

| Decisión | La promesa (queda en el ADR) | El número o la configuración (queda en infra/ o en el workflow) |
|---|---|---|
| Disponibilidad | El servicio sigue respondiendo aunque una réplica caiga o una versión nueva falle | 2 tareas en infra/servicio.yaml; DeploymentCircuitBreaker activado; health check de /health en el ALB |
| Estado compartido | El contador no debe depender de una sola réplica | Variable REDIS_URL (hoy sin Redis desplegado) |
| Calidad antes de desplegar | Un cambio que rompe el servicio no llega a producción | Prueba de humo en .github/workflows/despliegue.yml y regla de main en el ruleset |
| Trazabilidad | Siempre sabemos qué código corre | Etiqueta del commit en ECR y versión en la respuesta de GET / |

## Dónde corre cada pieza

| Pieza | Dónde corre | Por qué |
|---|---|---|
| Código y pipeline | GitHub (repositorio y runners de GitHub Actions) | Evita construir en la laptop y en la red del aula |
| Imagen del servicio | Amazon ECR, repositorio lab-fallas, us-east-2 | Fuera del stack: sobrevive al borrado del entorno |
| Servicio | ECS Fargate (2 tareas) detrás de un ALB, us-east-2 | Sin administrar servidores |
| Permisos de despliegue | IAM (stack github-oidc), us-east-2 | Se crea una vez a mano y se reutiliza |
| Lo que corre fuera de AWS | GitHub (repositorio, Actions, Projects) | Es parte del proceso, no del servicio |

## Cómo se lo pedimos a la IA

Pedido que usamos: Le pedimos a la IA que nos armara en orden el plan de lo que faltaba del Hito 3, qué hacía cada integrante y los comandos de rama y PR para cada tarjeta del ADR. La IA redactó el contenido de las tablas a partir del borrador del curso y de los archivos del repositorio; nosotros ejecutamos los comandos, revisamos cada PR y lo aprobó la otra persona.

Una cosa que corregimos de su respuesta: Un bloque de la IA subió texto de ejemplo al ADR y se unió a main antes de revisarlo (PR 15); lo detectamos con una búsqueda de texto y lo corregimos en un PR nuevo. Además, la IA mencionó un script que nunca nos llegó y lo reemplazamos por bloques de comandos para pegar.

Revisión de la plantilla con la lista de la guía: no hay NAT Gateway; no hay región fija (usa la del stack); infra/servicio.yaml no tiene comodines en IAM; lo único abierto a 0.0.0.0/0 es el puerto 80 del ALB, y las tareas solo aceptan el puerto 8000 desde el ALB. Lo que anotamos: el RolCloudFormation usa ec2:*, elasticloadbalancing:*, ecs:* y logs:* sobre todos los recursos; es aceptable en el laboratorio, pero en producción habría que acotarlo.

## Consecuencias

- Todo lo que define el sistema está en git, así que el entorno se puede borrar y recrear sin miedo.
- La URL del ALB cambia al recrear el stack: si un frontend o un envío apunta a esa URL, el enlace se rompe. Si hace falta una URL estable, hay que decidirlo ahora.
- El contador en memoria se pierde al recrear o al cambiar de réplica; para sobrevivir necesita un almacén externo (dónde vive el dato es decisión de arquitectura; desplegarlo es de infraestructura).
- Un PR roto lo detiene primero el CI, que es más barato; el circuit breaker de ECS es la segunda red de seguridad.
- Costo aproximado con el stack encendido: US$ 0.075 por hora; olvidado 30 días, unos US$ 55.

## Evidencia

- Plantilla: https://github.com/231165-design/lab-cicd/blob/main/infra/servicio.yaml
- Workflow: https://github.com/231165-design/lab-cicd/blob/main/.github/workflows/despliegue.yml
- Tablero del proyecto: https://github.com/users/231165-design/projects/3
- PR 3: CI en verde, aprobado y unido. https://github.com/231165-design/lab-cicd/pull/3
- PR 4: /health roto a propósito; el CI lo detuvo en la prueba de humo y no se unió. https://github.com/231165-design/lab-cicd/pull/4
- PR del ADR: 11 (esqueleto), 12 (tabla del pipeline), 13 (tabla del sistema), 14 (ambas y dónde corre), 15 (contexto y consecuencias), 16 (pedido a la IA y revisión).
- Recrear desde git: al unir el PR 11 a main, el pipeline volvió a crear todo el stack lab-iac sin pasos manuales. Tiempo medido: 5m28s.