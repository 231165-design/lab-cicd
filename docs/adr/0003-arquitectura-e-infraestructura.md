# ADR-0003: Qué es arquitectura y qué es infraestructura en lab-fallas

Estado: propuesto · Autores: 231165-design, charlie-1-9 · Fecha: 2026-12-07

## Contexto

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

## Dónde corre cada pieza

## Cómo se lo pedimos a la IA

## Consecuencias

## Evidencia