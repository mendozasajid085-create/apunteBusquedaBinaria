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
### Conteo de celdas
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
