

- Activity
- Cuenta con varios scopes para poder encadenar los filtrados sencillos.
- Para filtrar por rango de tiempo he utilizado Arel para generar dos metodos de clase que también pueden ser encadenados, uno para búsquedas en el mismo día y otro para búsquedas en rangos de varíos días. Me da que podrían fusionarse en un solo método pero no he encontrado aún la forma.
- Para que un evento sea elegible en un mismo día tiene que cumplir AND que:
- La última entrada posible (hora de fin menos duración) sea posterior o igual a la hora de llegada, para garantizar que se puede entrar una vez llegado.
- La primera salida posible (hora de llegada más duración) sea inferior a la hora de salida, para garantizar que podemos salir antes de tener que irnos.
- La duración del mismo ha de ser igual o inferior al tiempo que tenemos.
- En el caso de los eventos de varios días:
- El primer día basta con que la última entrada sea posterior a la llegada.
- En los días intermedios todos los eventos son posibles.
- El último día basta con que la primera salida sea anterior a la salida.