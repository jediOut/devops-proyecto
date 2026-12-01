# Postmortem: OOM (Out of Memory) en devops-app

**Fecha:** 30/11/2026  
**Duración:** 95 minutos (10:00 - 11:35)  
**Impacto:** Usuarios experimentaron 2 minutos de latencia alta mientras el nuevo pod arrancaba.  
**SLO impacto:** 2 minutos de degradación del servicio.

## Resumen Ejecutivo

A las 10:00, el consumo de memoria de los pods de devops-app comenzó a crecer progresivamente. A las 11:30, el pod alcanzó el 100% de su límite de memoria y Kubernetes lo terminó. Kubernetes creó automáticamente un nuevo pod y el servicio recuperó su funcionamiento normal a las 11:32. Durante el reinicio, los usuarios experimentaron 2 minutos de latencia alta.

## Timeline

| Hora | Evento |
|---|---|
| 10:00 | Comienza el crecimiento progresivo del consumo de memoria. |
| 10:30 | El consumo de memoria continúa aumentando. |
| 11:00 | El pod presenta un consumo elevado de memoria. |
| 11:15 | El consumo se aproxima al límite configurado. |
| 11:30 | El pod alcanza el 100% de su límite y es terminado por Kubernetes. |
| 11:30 | Kubernetes inicia la creación de un nuevo pod. |
| 11:31 | El nuevo pod comienza a arrancar y los usuarios experimentan latencia alta. |
| 11:32 | El nuevo pod está listo y el servicio recupera su funcionamiento normal. |
| 11:35 | Se verifica la recuperación y se cierra el incidente. |

## Causa Raíz (5 Whys)

1. ¿Por qué falló el servicio? Porque el pod alcanzó su límite de memoria y fue terminado por Kubernetes.
2. ¿Por qué alcanzó el límite de memoria? Porque el consumo de memoria aumentó progresivamente.
3. ¿Por qué no se detectó el crecimiento del consumo de memoria antes de alcanzar el límite? Porque no existía una alerta que notificara cuando los pods superaban un porcentaje determinado de uso de memoria.
4. ¿Por qué no existía esa alerta? Porque no se habían definido umbrales de consumo de memoria en Prometheus y Grafana.
5. ¿Por qué no se habían definido esos umbrales? Porque no existía una configuración de monitoreo preventivo para detectar riesgos de saturación de recursos.

**Causa raíz:** Falta de alertas preventivas y umbrales de monitoreo para detectar el consumo elevado de memoria en los pods antes de que alcanzaran su límite.


## Acciones Correctivas

| Acción | Responsable | Fecha límite |
|---|---|---|
| Configurar una alerta en Prometheus cuando el consumo de memoria de los pods supere el 80% durante 5 minutos. | @devops | 03 Dic |
| Crear un dashboard en Grafana para visualizar el consumo de memoria de los pods devops-app. | @devops | 05 Dic |
| Investigar y corregir la posible fuga de memoria en la aplicación, agregando pruebas para evitar regresiones. | @developer | 10 Dic |

## Aprendizajes

- **Lo que funcionó bien:** Kubernetes detectó el problema y creó automáticamente un nuevo pod. El servicio recuperó su funcionamiento normal en 2 minutos.

- **Lo que podría mejorar:** No existían alertas preventivas de consumo elevado de memoria ni pruebas de larga duración para detectar posibles fugas antes de que afectaran el servicio.