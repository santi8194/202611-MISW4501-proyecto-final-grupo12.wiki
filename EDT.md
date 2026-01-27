---
config:
  theme: redux
  layout: dagre
---
flowchart LR
    C@{ label: "<span style=\"--tw-scale-x:\">Plataforma Moderna de Reservas Hoteleras Escalable y Segura</span><span style=\"--tw-scale-x:\"><br style=\"--tw-scale-x:\"></span><span style=\"--tw-scale-x:\">TravelHub 2.0</span>" } --> D["1. Gerencia del Proyecto"] & n1["2. Arquitectura del sistema"] & n2["3. Experiencia de usuario"] & n3["4. Desarrollo del software"] & n4["5. Despliegue"] & n5["6. Monitoreo"]
    D --> n6["1.1 Acta de constitución del proyecto"] & n7["1.2 Matriz de interezados"] & n8["1.3 Plan del proyecto"]

    C@{ shape: rect}
    n1@{ shape: rect}
    n2@{ shape: rect}
    n3@{ shape: rect}
    n4@{ shape: rect}
    n5@{ shape: rect}
    n6@{ shape: rect}
    n7@{ shape: rect}
    n8@{ shape: rect}