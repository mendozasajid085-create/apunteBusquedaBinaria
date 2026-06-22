Código recursivo para la búsqueda binaria.
```
BusquedaBinaria(A[],ini, fin, buscado){
//Caso base	
	if (ini==fin){
		if (A[ini]==buscado){
			return ini;
		}else
			return -1;
	}else
//Caso Recursivo
		mitad=(fin-ini+1)/2
		if(A[mitad]==buscado){
			regresa mitad;
		}else if(A[]>buscado){
			return BusquedaBinaria(A[], ini, mitad-1, buscado);
		}else{
			return BusquedaBinaria(A[], mitad+1, fin, buscado);
		}
}
```

---
## Conteo de celdas
##### En el peor de los casos que se utilice llamadas recursivas se usaran osea (tam>1):
	5 de variables (A[],ini, fin, buscado, mitad)
	1 de llamado BusquedaBinaria () en el return
		6+Celdas (tam/2)
##### En el caso en que tam=1, (el mejor caso) se usaran solo:
	5 de variables (A[],ini, fin, buscado, mitad)

##### Complejidad
##### En este caso se denominaría:
$$
	6_i+Celdas(\frac{tam}{2^i})=1
$$
##### O también: 
$$
6Log_2(tam)+5
$$
---
### Conteo de operaciones:
* Cuando tam=1  -----> 1 operacion.
* Cuando tam>1:
	1+Operaciones (tam/2)
		1+1+Operaciones(tam/4)
	Osea: $$ Log_2(tam)+1 $$
---
#### BusquedaSecuencial
```
BusqSecual(A,tam,buscado){
//Caso Base
	if(tam==1){
		if(A[0]==buscado){
			return 0;
		}else
			return -1;	
//Caso Recursivo
	}else if(A[tam-1]==buscado){
		return tam-1;
	}else
		return BusqSecual(A[], tam-1, buscado);
}
```
Conteo de operaciones en BuscSecual:
* Cuando tam=1 ------> 1
* Cuando tam>1:
	1+Operaciones(tam-1)
		1+Operaciones(tam-2)
	Osea: $$ $$
En este caso no es necesario pre-ordenar el arreglo.
---
La complejidad nos ayuda a decidir de cual algoritmo usaremos para realizar cierta acción, dependiendo de el numero de datos.


---
# Tarea Búsqueda Terciaria
Y analizar la busqueda terciaria comparandola con la binaria.

---
## Algoritmo recursivo
Palindormo;
```
Palindromo(A[], ini, fin){
	if (ini==fin)||(A[fin]<A[ini]){
		return True;
	}else if(A[ini]==A[fin]){
		return Palindromo(A[], ini+1, fin-1)
	}else
		return False;
}
```
#### Conteo de Celdas:
* Cuando tamPalabra=1-------->1,0
	3 celdas de variables.
* Cuando tamPalabra>1:
	3 celdas de variables y 1 de la llamada a Palindromo()
Osea:
	4 + celdas(tamPalabra-2)
		4+4+celdas(tamPalabra-4)
			4+4+4+celdas(tamPalabra-6)
Osea:
	$$4_1+celdas(tamPalabra-2i)$$
Cuando tamPalabra es 0 o 1:
Cuando es 0: 2 tamPalabra+3
Cuando es 1: 2 tamPalabra

### Conteo de operaciones:
