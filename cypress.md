| Pros |
|------|
| **Visualización simultanea:** Cypress permite observar en tiempo real la prueba en ejecución junto con los elementos del DOM de HTML con los que interactúa. Esto facilita una identificación rápida de fallos, ya que se puede ver exactamente en qué paso ocurrió el error. |
| **Instalación sencilla:** La instalación de Cypress es muy simple; solo se requiere tener npm instalado. Con unos pocos comandos, se descargan todas las dependencias necesarias para que funcione correctamente. |
| **Ejecución sin GUI:** Cypress permite ejecutar pruebas en modo headless, es decir, sin interfaz gráfica, lo que reduce el consumo de recursos del sistema durante las pruebas. |
| **Múltiples navegadores:** Cypress soporta la ejecución de pruebas en diversos navegadores, como Chromium, Firefox y WebKit, usando una única base de código. Esto asegura que las aplicaciones funcionen correctamente en diferentes entornos. |

| Cons |
|------|
| **Variación en la velocidad de ejecución:** La velocidad de las pruebas en Cypress depende del rendimiento de la máquina en la que se ejecutan, variando según los recursos disponibles. |
| **Errores en la primera ejecución:** Al iniciar las pruebas por primera vez, Cypress suele mostrar errores inesperados, como problemas para cargar Ghost a tiempo. En nuestras ejecuciones, fue necesario iniciar Cypress dos veces para que las pruebas se ejecutaran correctamente. |
| **Limitaciones con un solo archivo de pruebas:** Al agrupar todas las pruebas en un solo archivo .cy.js, las pruebas no se ejecutaban de manera exitosa. A partir de la tercera prueba, Ghost dejaba de cargar, lo que impedía la continuidad de las pruebas. |
| **Inconsistencias en sistemas operativos diferentes:** Al ejecutar las pruebas en distintos sistemas operativos, se detectaron errores específicos de ciertos sistemas que no ocurrían en otros, afectando la consistencia de los resultados. |