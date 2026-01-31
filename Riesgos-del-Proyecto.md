### Lista de Riesgos

#### Riesgos del Equipo y la Organización

- **R1. Equipo de desarrollo nuevo y sin experiencia previa conjunta**  
  El equipo no ha trabajado previamente como unidad, lo que puede generar tiempos de acoplamiento, dificultades de coordinación y menor velocidad inicial durante las primeras iteraciones.

- **R2. Falta de habilidades técnicas en tecnologías seleccionadas**  
  La adopción de nuevas tecnologías, patrones arquitectónicos o herramientas cloud puede incrementar la curva de aprendizaje y afectar los tiempos de implementación.

- **R3. Problemas de comunicación con stakeholders**  
  La limitada disponibilidad o falta de claridad de los stakeholders puede retrasar decisiones clave relacionadas con requerimientos y arquitectura.

---

#### Riesgos de Gestión y Alcance

- **R4. Sobreestimación del alcance del MVP**  
  Existe el riesgo de intentar implementar más funcionalidades de las que pueden desarrollarse dentro de las 16 semanas, comprometiendo la entrega del MVP.

- **R5. Cambios en los requerimientos durante el desarrollo**  
  Solicitudes de cambio durante la ejecución del proyecto pueden generar retrabajo, incremento de complejidad y retrasos en el cronograma.

- **R6. Retrasos en la entrega de funcionalidades clave**  
  Dependencias técnicas, subestimación de tareas o problemas de integración pueden retrasar hitos críticos del proyecto.

---

#### Riesgos Técnicos y de Arquitectura

- **R7. Selección de tecnologías inadecuadas o excesivamente complejas**  
  Elegir tecnologías poco maduras o no alineadas con los objetivos del MVP puede aumentar el riesgo técnico y dificultar la implementación.

- **R8. Complejidad en la integración con sistemas externos**  
  La integración con pasarelas de pago y sistemas PMS puede presentar dificultades técnicas o depender de simulaciones, limitando la validación end-to-end.

- **R9. Incumplimiento de requisitos de rendimiento y escalabilidad**  
  El MVP podría no demostrar los niveles de desempeño, concurrencia y escalabilidad esperados, afectando la validación de la arquitectura propuesta.

- **R10. Riesgos de seguridad y cumplimiento no mitigados en el MVP**  
  El prototipo puede no cubrir completamente los requisitos de seguridad y cumplimiento normativo, reduciendo la confianza en la solución.

---

#### Riesgos Financieros y de Infraestructura

- **R11. Sobrecostos por uso de infraestructura en la nube**  
  Un diseño no optimizado de recursos cloud puede generar costos superiores a los previstos durante el desarrollo y las pruebas.

- **R12. Dependencia excesiva de un proveedor cloud (lock-in tecnológico)**  
  Decisiones tempranas pueden comprometer el objetivo de una arquitectura cloud-agnostic y dificultar la portabilidad futura.

---

### Tabla de Análisis de Riesgos

| ID  | Riesgo | Impacto | Probabilidad |
|-----|--------|---------|--------------|
| R1  | Equipo de desarrollo nuevo y sin experiencia previa conjunta | Medio | Alto |
| R2  | Falta de habilidades técnicas en tecnologías seleccionadas | Alto | Medio |
| R3  | Problemas de comunicación con stakeholders | Medio | Medio |
| R4  | Sobreestimación del alcance del MVP | Alto | Alto |
| R5  | Cambios en los requerimientos durante el desarrollo | Alto | Medio |
| R6  | Retrasos en la entrega de funcionalidades clave | Alto | Medio |
| R7  | Selección de tecnologías inadecuadas o excesivamente complejas | Alto | Medio |
| R8  | Complejidad en la integración con sistemas externos | Alto | Alto |
| R9  | Incumplimiento de requisitos de rendimiento y escalabilidad | Alto | Medio |
| R10 | Riesgos de seguridad y cumplimiento no mitigados en el MVP | Alto | Bajo |
| R11 | Sobrecostos por uso de infraestructura en la nube | Medio | Medio |
| R12 | Dependencia excesiva de un proveedor cloud (lock-in tecnológico) | Medio | Bajo |

---

### Matriz de Impacto y Probabilidad

| Probabilidad \\ Impacto | Bajo | Medio | Alto |
|-------------------------|------|-------|------|
| **Alta** | — | R1 | R4, R8 |
| **Media** | — | R3, R11, R12 | R2, R5, R6, R7, R9 |
| **Baja** | — | — | R10 |
