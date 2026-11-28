

\# Arquitectura del portal de análisis comercial



\## Infraestructura propuesta con Kubernetes



La plataforma se desplegaría en un clúster de Kubernetes compuesto por un plano de control y dos nodos de trabajo.



\### Componentes



\- \*\*Plano de control:\*\* administra el clúster y supervisa los nodos y las réplicas.

\- \*\*Nodo de trabajo 1:\*\* ejecuta dos réplicas del portal.

\- \*\*Nodo de trabajo 2:\*\* ejecuta una réplica del portal.

\- \*\*Servicio:\*\* distribuye las solicitudes de los usuarios entre las réplicas disponibles.

\- \*\*Tres réplicas:\*\* mantienen disponible el portal de análisis comercial.



\### Esquema de arquitectura



```text

&#x20;                USUARIOS

&#x20;                   |

&#x20;                   v

&#x20;         +---------------------+

&#x20;         |  Servicio Kubernetes|

&#x20;         |   (Load Balancer)    |

&#x20;         +---------------------+

&#x20;                   |

&#x20;         +---------+---------+

&#x20;         |                   |

&#x20;         v                   v

+------------------+  +------------------+

|   PLANO DE       |  |                  |

|   CONTROL        |  |                  |

|                  |  |                  |

| Administra y     |  |                  |

| supervisa el     |  |                  |

| clúster          |  |                  |

+------------------+  +------------------+



&#x20;         NODOS DE TRABAJO

&#x20;         

+------------------+  +------------------+

|    NODO 1        |  |    NODO 2        |

|                  |  |                  |

|  +------------+  |  |  +------------+  |

|  | Réplica 1  |  |  |  | Réplica 3  |  |

|  +------------+  |  |  +------------+  |

|  +------------+  |  |                  |

|  | Réplica 2  |  |  |                  |

|  +------------+  |  |                  |

+------------------+  +------------------+



\### Escenario de recuperación



Si el nodo 1 falla, Kubernetes detectaría que las dos réplicas

dejaron de estar disponibles y, si existe capacidad suficiente,

el planificador reubicaría esas réplicas en el nodo 2.



+------------------+  +------------------+

|    NODO 1        |  |    NODO 2        |

|   NO DISPONIBLE  |  |                  |

|                  |  |  +------------+  |

|                  |  |  | Réplica 1  |  |

|                  |  |  +------------+  |

|                  |  |  +------------+  |

|                  |  |  | Réplica 2  |  |

|                  |  |  +------------+  |

|                  |  |  +------------+  |

|                  |  |  | Réplica 3  |  |

|                  |  |  +------------+  |

+------------------+  +------------------+



\### Conclusión



Esta arquitectura permite distribuir el tráfico entre varias

réplicas del portal. Si un nodo deja de funcionar, Kubernetes

puede reubicar las réplicas afectadas en otro nodo con capacidad

disponible, ayudando a mantener la continuidad del servicio.



