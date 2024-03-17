
| Nombre medida 1      | Autenticación de usuarios |
|----------------------|--------------------------|
| Propósito            | ¿De cuántos métodos de autenticación dispone la herramienta? |
| Método de aplicación | Contar el número de métodos de autenticación que provee la herramienta. |
| Medición fórmula     | X = número de métodos de autenticación aceptados en la herramienta a evaluar. |
| Interpretación       | 0 <= X. Mejor cuanto mayor. |
| Tipo escala          | Ratio |
| Tipo medida          | X = count |
| Fuente de medición   | Documentación oficial de cada herramienta. |



| Nombre medida 2      | Número de lenguajes soportados |
|----------------------|--------------------------|
| Propósito            | ¿Cuántos lenguajes de programación soporta la herramienta? |
| Método de aplicación | Contar el número de lenguajes soportados.|
| Medición fórmula     | X = número de lenguajes de programación soportados. |
| Interpretación       | 0 <= X. Mejor cuanto mayor. |
| Tipo escala          | Ratio |
| Tipo medida          | X = count |
| Fuente de medición   | Documentación oficial de cada herramienta. |


| Nombre medida 3      | Número de métricas |
|----------------------|--------------------------|
| Propósito            | ¿Cuántas métricas de calidad de código soporta la herramienta? |
| Método de aplicación | Contar el número de métricas soportadas. |
| Medición fórmula     | X = número de métricas soportadas. |
| Interpretación       | 0 <= X. Mejor cuanto mayor. |
| Tipo escala          | Ratio |
| Tipo medida          | X = count |
| Fuente de medición   | Documentación oficial de cada herramienta. |


| Nombre medida 4      | Número de características |
|----------------------|--------------------------|
| Propósito            | ¿Cuántas características de calidad del software de las indicadas en la ISO9126 soporta la herramienta? |
| Método de aplicación | Contar el número de características soportadas. |
| Medición fórmula     | X = número de características soportadas. |
| Interpretación       | 0 <= X. Mejor cuanto mayor. |
| Tipo escala          | Ratio |
| Tipo medida          | X = count |
| Fuente de medición   | Documentación oficial de cada herramienta. |


| Nombre medida 5       | Tipo de servicio |
|----------------------|--------------------------|
| Propósito            | ¿Qué modelo de servicio ofrece la herramienta? |
| Método de aplicación | Comprobar si la herramienta ofrece servicios en local (aplicación de escritorio) o on Cloud (en la nube) o ambas. |
| Medición fórmula     | Local/on Cloud |
| Interpretación       | Si ofrece ambos servicios mejor. |
| Tipo escala          | Nominal |
| Tipo medida          | Tres posibles valores: Local, on cloud, ambos |
| Fuente de medición   | Documentación oficial de cada herramienta. |



| Nombre medida 6       | Badges |
|----------------------|--------------------------|
| Propósito            | ¿Permite generar badges para los repositorios? |
| Método de aplicación | Comprobar si la herramienta soporta la creación de uno o más badges. |
| Medición fórmula     | X = número de badges que la herramienta permite exportar. |
| Interpretación       | 0 <= X. Mejor cuanto mayor. |
| Tipo escala          | Ratio |
| Tipo medida          | X = count |
| Fuente de medición   | Documentación oficial de cada herramienta. |



| Nombre medida 7       | Exportación de reportes (pdf/html/csv/xml) |
|----------------------|--------------------------|
| Propósito            | ¿Permite la exportación de los resultados del análisis? |
| Método de aplicación | Comprobar si la herramienta soporta la exportación de los resultados en uno o más formatos. |
| Medición fórmula     | X = Verdadero o Falso. |
| Interpretación       | X = Verdadero, si permite la exportación. - X = Falso, si no lo permite. |
| Tipo escala          | 2 Valores: Verdadero y Falso. |
| Tipo medida          | Nominal |
| Fuente de medición   | Documentación oficial de cada herramienta. |




Esta medida no va a ser usada en el análisis de las aplicaciones, pero la añado para que todos los miembros del grupo hayamos hecho 2 medidas distintas.

| Nombre medida 8      | Soporte de integración de control de versiones |
|----------------------|--------------------------|
| Propósito            | ¿La herramienta es compatible con sistemas de control de versiones? |
| Método de aplicación | Comprobar si la herramienta ofrece integración con al menos un sistema de control de versiones como Git, SVN, Mercurial,etc. |
| Medición fórmula     | X = Verdadero o Falso. |
| Interpretación       | X = Verdadero, si permite al menos un sistema de control de versiones. - X = Falso, si no la permite. |
| Tipo escala          | 2 Valores: Verdadero y Falso. |
| Tipo medida          | Nominal |
| Fuente de medición   | Documentación oficial de cada herramienta. |
