| Pros |
|------|
| **Implementación del patrón Given-When-Then:** Kraken implementa de forma predeterminada el patrón de diseño de pruebas Given-When-Then, lo que facilita el diseño estructurado de las pruebas y fomenta buenas prácticas. |
| **Facilidad de uso con Cucumber:** Kraken permite ejecutar pruebas con la sintaxis de Cucumber, lo cual mejora la claridad y comprensión de los pasos de prueba, ya que cada paso es explícito y fácil de seguir. |
| **Estabilidad en la ejecución de pruebas:** Kraken demuestra gran estabilidad al ejecutar escenarios de prueba. Una vez que las pruebas pasan, su ejecución es consistente y sin problemas en cada intento. |
| **Generación de reportes claros:** Kraken genera reportes en HTML cuando las ejecuciones son exitosas. Estos reportes son detallados y facilitan el análisis de las pruebas realizadas. |

| Cons |
|------|
| Limitaciones con un solo archivo de pruebas: Al agrupar todas las pruebas en un solo archivo .feature, las pruebas no se ejecutaban de manera exitosa. Asumimos que la limitación se da ya que abre muchas ventanas de Chrome y sucedía que Ghost no cargaba correctamente. |
| Instalación de Kraken: Si bien Kraken se puede instalar a través de npm, requiere Android Studio como prerequisito. Lo anterior genero complicación dado que Android Studio es una herramienta pesada y si solo se van a realizar pruebas de web, tener SDK y demás pasa a segundo plano. |
| Presenta más trabajo que otras herramientas: El hecho de tener que escribir el .feature y aparte tener que escribir los steps, hace que presente mucho más trabajo que otras herramientas que solo se enfocan en código. |