## Huffman
Mediante este algoritmo se puede realizar la compresion o descompresion se un dato. Este algoritmo tiene como parametro un string,  al string se le calclula la frecuencia de apracicion de los caracteres dentro del string y luego es ordenado de menos frecuencia a mayor frecuencia. Por ultimo, mediante esta lista de frecuencia se crea el arbol binario de huffman que mediante este se relaciona el caracter con un codigo binario. Para Codificar y decodificar se utiliza el arbol de huffman. Para realizar este arbol binario, se itera sobre una lista ordenada con frecuencias de menor a mayor, y conforme se va iterando el tamaño de la lista se va disminuyendo. 
```c++
while (root.length() != 1) {            // Final length = 1
        LeafNode *left = root[0];
        root.erase(0);
        LeafNode *right = root[0];
        root.erase(0);
        int freq = left->frequency + right->frequency;

        LeafNode *temp = new LeafNode(freq, '\0', left, right);
        root.push_back(temp);

    }
```

## BubbleSort
BubbleSort es un algoritmo que ordena numeros de menor a mayor con respecto a como se ingresan los valores. Se utiliza este algoritmo ya que ademas de ser de los algoritmos más faciles de implementar tiene ciertas caracteristicas vitales para el programa. Como BubbleSort unicamente acomoda los numeros de menor a mayor y conforme ingresan los valores este algorimto ordena correctamente la lista de caracteres de acuerdo a lo necesario para el algoritmo de Huffman. 
```c++
ProcessNode* arr[len]; //arr[] = {3,1,2}

while(n!= nullptr)
{
    arr[counter] = n;
    n= n->next;
    counter++;
}

bubbleSort(arr,len); // arr[] = {1,2,3}
```

## Calculo de Paridad

ControllerNode se encarga de realizar cálculos de paridad para generar el bloque de paridad al guardar los archivos y también al cargar los archivos si falta uno de los bloques igual puede cargar sus contenidos gracias al cálculo de paridad. Además una parte importante del algoritmo es distribuir los datos en los discos correctos dependiendo del bloque con el que se esté trabajando, ya que como se utilizó RAID5 para este proyecto no es un solo disco de paridad fijo, sino que varía cuál se utiliza para paridad dependiendo del bloque.