| Pros |
|------|
| **Implementación del patrón Given-When-Then:** Kraken implementa de forma predeterminada el patrón de diseño de pruebas Given-When-Then, lo que facilita el diseño estructurado de las pruebas y fomenta buenas prácticas. |
| **Facilidad de uso con Cucumber:** Kraken permite ejecutar pruebas con la sintaxis de Cucumber, lo cual mejora la claridad y comprensión de los pasos de prueba, ya que cada paso es explícito y fácil de seguir. |
| **Estabilidad en la ejecución de pruebas:** Kraken demuestra gran estabilidad al ejecutar escenarios de prueba. Una vez que las pruebas pasan, su ejecución es consistente y sin problemas en cada intento. |
| **Generación de reportes claros:** Kraken genera reportes en HTML cuando las ejecuciones son exitosas. Estos reportes son detallados y facilitan el análisis de las pruebas realizadas. |

| Cons |
|------|
| **Limitaciones al usar un único archivo de pruebas:** Al agrupar todas las pruebas en un solo archivo .feature, las pruebas no se ejecutaban correctamente. Esto parecía deberse a que se abrían demasiadas ventanas de Chrome simultáneamente, lo cual impedía que Ghost cargara de forma adecuada. |
| **Requisitos de instalación de Kraken:** Aunque Kraken puede instalarse a través de npm, requiere Android Studio como prerequisito. Esto puede ser un inconveniente, ya que Android Studio es una herramienta pesada y, si solo se planea realizar pruebas web, la necesidad de tener el SDK y demás componentes resulta innecesaria. |
| **Carga de trabajo adicional en comparación con otras herramientas:** Kraken requiere escribir tanto el archivo .feature como los pasos (steps.js), lo que representa una carga de trabajo mayor en comparación con herramientas que permiten escribir pruebas únicamente en código. |