Para este proyecto se reutilizó una versión actualizada de la lista enlazada llamada _**List**_ creada para el proyecto 2.

# List

## Aspectos técnicos

### Tipo de lista enlazada
List es una lista doblemente enlazada lo cual facilita operaciones de acceso, inserción y de borrar elementos al final de la lista. De esta manera puede ser utilizada como stack, aunque igual permite cualquier uso que se le desee darle (como queue o sin estructura específica).

### Copy constructor y operator=
Se le hizo overload al copy constructor y al operador de asignación '=' de manera que si estos son utilizados para asignar una lista a otra lista se genera un **deep copy**. Esto hace que sea más sencillo para el usuario no solo crear copias de la lista sino evita errores donde se tengan varios punteros accesando la misma dirección de memoria y cambiándola por lados diferentes.

### Conversión a JSON
Se definieron los métodos `to_json(json &j, const List<U> &l)` y `from_json(const json &j, List<U> &l)` en la clase, estos son una característica de la librería nlohmann/json que permite realizar conversiones implícitas entre la lista y objetos json. Al realizar estas conversiones lo que se genera es un json array sin llave donde los elementos son el valor de cada nodo en la lista enlazada. Esto simplifica todos los procesos para transmitir información guardada en una lista a través del medio de json.

### Deconstructor
El deconstructor de la lista llama el método _clear_ de esta, este método vacía la lista completamente dealocando toda la memoria de cada nodo, de esta manera al utilizar la lista no hay que preocuparse del manejo de memoria y se asegura de que esta sea segura en términos de memoria.

## Ejemplos de uso

El ControllerNode emplea el uso de Lists ampliamente para realizar operaciones como la división de los datos en los diferentes discos y luego los contenidos divididos son guardados temporalmente como se muestra en el siguiente ejemplo de código.
```cpp
// Convert contents to binary
std::string binContents = letters2bin(fileContents);

List<std::string> stringDivs;

// Dividir en 4
int lengthFourth = binContents.length() / 4;
for (int i = 0; i < 4; i++)
{
    stringDivs.push_back(binContents.substr(i * lengthFourth, lengthFourth));
}
```

# Huffman Tree
### Tipo de Arbol Binario
Huffman tree es un tipo de arbol binario que funciona para comprimir y descomprimir un string de datos. Este se crea con base a un string original y es capaz de descomrpimir el mensaje comprimido previamente. 

### Conversión a JSON
También se definieron los métodos `to_json(json &j, const List<U> &l)` y `from_json(const json &j, List<U> &l)` en esta clase. Esto para fácil manejo de los árboles en formato json para ser enviado a través de los sockets y que los diferentes elementos del sistema puedan descomprimir la información comprimida que reciben.

## Ejemplos de uso
Para obtener el árbol y utilizarlo para descomprimir datos, siempre se sigue un procedimiento parecido al ejemplificado aquí:
```cpp
// Se comprime el string de ejemplo "abcdefaaaa"
Huffman huff("abcdefaaaa");

// Se obtiene la raíz del árbol
LeafNode *root = huff.getDecodeTree();

// Se obtiene el mensaje codificado
std::string encodedMsg = huff.getEncodedMsg();

// El árbol se convierte a json recursivamente
json j = *root;

// Se inicializa la variable deco para la decodificación
string x = "";
string *deco = &x;

// Se obtiene el árbol del json
LeafNode tree = j.get<LeafNode>();

Huffman::decode(&tree, encodedMsg, deco);

std::cout << *deco; // "abcdefaaaa"
```