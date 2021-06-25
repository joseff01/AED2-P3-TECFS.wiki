## Huffman

## BubbleSort

## Calculo de Paridad:

ControllerNode se encarga de realizar cálculos de paridad para generar el bloque de paridad al guardar los archivos y también al cargar los archivos si falta uno de los bloques igual puede cargar sus contenidos gracias al cálculo de paridad. Además una parte importante del algoritmo es distribuir los datos en los discos correctos dependiendo del bloque con el que se esté trabajando, ya que como se utilizó RAID5 para este proyecto no es un solo disco de paridad fijo, sino que varía cuál se utiliza para paridad dependiendo del bloque.