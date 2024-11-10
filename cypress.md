| Pros |
|------|
| **Visualización simultanea:** Cypress permite observar en tiempo real la prueba en ejecución junto con los elementos del DOM de HTML con los que interactúa. Esto facilita una identificación rápida de fallos, ya que se puede ver exactamente en qué paso ocurrió el error. |
| **Instalación sencilla:** La instalación de Cypress es muy simple; solo se requiere tener npm instalado. Con unos pocos comandos, se descargan todas las dependencias necesarias para que funcione correctamente. |
| **Ejecución sin GUI:** Cypress permite ejecutar pruebas en modo headless, es decir, sin interfaz gráfica, lo que reduce el consumo de recursos del sistema durante las pruebas. |
| **Múltiples navegadores:** Cypress soporta la ejecución de pruebas en diversos navegadores, como Chromium, Firefox y WebKit, usando una única base de código. Esto asegura que las aplicaciones funcionen correctamente en diferentes entornos. |

| Cons |
|------|
| **Velocidad de las pruebas:** Dependiendo de la máquina donde se ejecuten las pruebas, la velocidad varía dependiendo del recurso donde se ejecute. |
| **Ejecución inicial:** Cuando se empiezan a correr las pruebas por primera vez, Cypress da errores inesperados como que no carga Ghost a tiempo. Por lo cual, en nuestras corridas siempre fue necesario desplegar Cypress dos veces para que las pruebas ejecutaran exitosamente. |
| **Un solo archivo de pruebas:** Cuando las pruebas programadas se pusieron en el mismo archivo .cy.js, las pruebas no ejecutaban exitosamente. A partir de la tercera prueba, Ghost ya no cargaba y las pruebas no ejecutaban. |
|