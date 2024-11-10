| Pros |
|------|
| Patrón Given-When-Then: Una de las ventajas de Kraken es que por default implementa el patrón de Given-When-Then por default, lo que es una buena práctica para el diseño de pruebas. |
| Utilización de Cucumber: El hecho que las pruebas se ejecuten a través de la sintaxis de Cucumber, facilita el entendimiento dado que es muy explicito en el paso de las pruebas. 

| Cons |
|------|
| Limitaciones con un solo archivo de pruebas: Al agrupar todas las pruebas en un solo archivo .feature, las pruebas no se ejecutaban de manera exitosa. Asumimos que la limitación se da ya que abre muchas ventanas de Chrome y sucedía que Ghost no cargaba correctamente. |
| Instalación de Kraken: Si bien Kraken se puede instalar a través de npm, requiere Android Studio como prerequisito. Lo anterior genero complicación dado que Android Studio es una herramienta pesada y si solo se van a realizar pruebas de web, tener SDK y demás pasa a segundo plano. |
| 