## Conclusiones SonarQube
SonarQube junto a su versión en la nube SonarCloud son unas grandes herramientas de análisis de código y de la calidad de este. 
Ambas son capaces de adaptarse a una gran diversidad de proyecto gracias a sus múltiples posibilidades de configuración, permitiendo aplicar varias reglas junto con rangos y valores límites. Además, gracias a que da soporte a bastantes lenguajes de programación (27) y que permite utilizar 8 métodos distintos de autenticación (HTTP header, LDAP, SAML with: Azure, ADKeycloak,Okta, GitHub, Bitbucket Cloud, GitLab) tenemos una cobertura muy completa.

El hecho de ofrecer tanto una aplicación en la nube como una en la nube da una gran versatilidad a SonarQube. Su versión on-cloud ofrece la conveniencia de realizar análisis de código en la nube, lo que simplifica la configuración y el mantenimiento, y es especialmente útil para proyectos alojados en repositorios online. Por otra parte, su versión en escritorio brinda un mayor control sobre la infraestructura y los datos del análisis, lo que puede ser preferible en entornos donde la seguridad o la privacidad son preocupaciones principales. Esta flexibilidad permite a los equipos aprovechar lo mejor de ambos mundos, adaptando SonarQube a sus necesidades específicas de desarrollo y calidad de código.


Para concluir hay que destacar que, a pesar de que enlazar SonarCloud con un repositorio no se hace de una manea muy intuitiva ni sencilla para el usuario medio, una vez hecho su interfaz si que será gratamente intuitiva, contando con diversos gráficos, un visor de código y hasta 11 distintivos para ver fácilmente los resultados obtenidos del análisis, ofreciendo además una posible solución a los errores encontrados según las reglas que hayamos configurado, permitiendo al desarrollador ahorrarse tiempo al simplificar sus tareas de de control de calidad.

Cabe destacar que las medidas usadas para carecterizar para estas aplicaciones hacen que SonarCloud parezca la mejor herramientas y más versátil, pero no se ha tenido en cuenta en ningún momento que muchas de las características que nos provee son en sus versiones premium (de pago) que además solo estarán disponibles en su versión local. Tampoco se han carecterizado ni la velocidad de ejecución de cada aplicación ni si los análisis que hacen son correctos o no, o si son incompletos.

## Conclusiones Codebeat
Codebeat es una plataforma de análisis de código estático que ayuda a los desarrolladores a mejorar la calidad de su código. Ofrece análisis automatizados para identificar problemas comunes en el código, como errores, vulnerabilidades y duplicaciones. 

Puede calcular la complejidad ciclomática y la profundidad de anidamiento del código, lo que te ayudará a identificar las áreas que son más difíciles de entender y mantener. Además, genera informes detallados que te ayudarán a comprender los problemas de tu código y a tomar medidas para corregirlos.

El único inconveniente que le veo es la opción de pago para poder subir repositorios privados, y puede no ser accesible para todos los equipos.

En general, Codebeat es una herramienta valiosa que puede ayudarte a mejorar la calidad de tu código y si buscas una herramienta que te ayude a identificar y corregir los problemas de tu código, es una buena opción a considerar.


## Conclusiones Codacy
Codacy es una herramienta fundamental para equipos de desarrollo de software, ya que permite identificar y corregir una amplia gama de problemas en el código (errores, vulnerabilidades, duplicidades, etc.). Además, proporciona métricas claras y comprensibles sobre la calidad del código.

Al ofrecer información precisa y detallada, Codacy permite a los equipos evaluar rápidamente el estado del código y tomar medidas para mejorarlo, lo que fomenta la colaboración y mejora en el trabajo en equipo, resultando en la entrega de productos de alta calidad.

La capacidad de Codacy para integrarse con otras herramientas y sistemas de desarrollo facilita su adopción en cualquier entorno de desarrollo.

En resumen, Codacy es una herramienta esencial para la evaluación y mejora de la calidad del código. Su uso puede marcar una diferencia significativa en términos de calidad, seguridad y confiabilidad del software desarrollado.


## Conclusiones Code Climate



## Conclusión de general 

Por general todas las aplicaciones tratadas son interesantes y nos ayudarán en nuestras tareas de control de calidad, pero dependiendo del contexto podremos necesitar usar unas u otras.

Para empezar SonarQube es la aplicación más completa de todas y la que más opciones nos proporciona, pero el hecho de que sea de pago puede hacerla inaccesible para algunos usuarios, pero aún así su uso en la versión gratuita es muy sencillo y puede ayudar al desarrollador a mejorar su código ahorrando tiempo.

En cuanto a Codebeat es muy sencilla de utilizar y da una nota a cada clase y se puede ver como va mejorando tu código. Al igual que SonarQube es de pago si quieres subir repositorios privados pero si trabajas con repositorios públicos es una buena opción a considerar. 
