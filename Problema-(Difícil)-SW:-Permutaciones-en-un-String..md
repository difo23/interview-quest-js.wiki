## Estrategia #1 Sliding Windows 
#### Por Lizandro Ramírez.

## Problema (Difícil): Permutaciones en un String.

### Descripción :

Dada una cadena(st) y un patrón(pt), averigüe si la cadena contiene alguna permutación del patrón.

### Detalles: 
La permutación se define como la reorganización de los caracteres de la cadena. Por ejemplo, "abc" tiene las siguientes seis permutaciones:

abc
acb
bac
bca
cab
cba
¡Si una cadena tiene 'n' caracteres distintos, tendrá n! Permutaciones. Del ejemplo anterior podemos decir que una cadena de 3 caracteres tiene un total de  3! = 3 *2*1 = 6 permutaciones.






### Escenarios de prueba: 
#### Escenario #1: 
Entrada: st="oidbcaf", pt="abc" (Strings).

Salida:  true (Boolean).

Explicación: La cadena contiene "bca", que es una permutación del patrón dado.

#### Escenario #2: 
Entrada: st="odicf", pt="dc" (Strings).

Salida:  false (Boolean).

Explicación: No hay permutación del patrón presente en la cadena dada como una subcadena..

#### Escenario #3: 
Entrada: st="bcdxabcdy", pt="bcdyabcdx" (Strings).

Salida:  true (Boolean).

Explicación:Tanto la cadena como el patrón son una permutación el uno del otro.

#### Escenario #4: 
Entrada: st="aaac", pt="abc" (Strings).

Salida:  false (Boolean).

Explicación:No posee el st los caracteres necesarios para ser una permutación de pt.


### Estrategia de solución:

1- Para definir si alguna permutación del patrón (pt) se encuentra dentro del string (st), solo es necesario  encontrar cada caracter del patrón en forma consecutiva en el string como podemos ver en el escenario #1. Para esto contaremos la ocurrencia de los caracteres del pt en el st, y compararemos hasta que el número de coincidencias sea igual al número de caracteres distintos en el pt.

La imagen siguiente muestra dos variables que son vitales para la condición de fin que hemos establecido, la primera es countMatch que lleva la cuenta de las veces que un caracter del patrón aparece en string. La otra variable importante es ptSet como su nombre lo indica es un objeto Set que contiene la cantidad de caracteres distintos dentro del patrón. La propiedad size me dice el tamaño del objeto Set.

##### Creación del objeto ptSet:	 Debe ser un objeto Set() de javascript buscar documentación al respecto.
	
![Texto alternativo](https://lh5.googleusercontent.com/ajoYmofsSIzI80C2f_ncUCFSX1nVg_5IROA5monLfD5OBF4MKH0BpXww8pT37kurysMDqzUkngKEH93vmTf2-M-xo6p99qsj_k8y9gI)
	

##### Creación del countMatch: Este llevará el conteo de los matchs encontrados.

![Countmatch](https://lh5.googleusercontent.com/ajoYmofsSIzI80C2f_ncUCFSX1nVg_5IROA5monLfD5OBF4MKH0BpXww8pT37kurysMDqzUkngKEH93vmTf2-M-xo6p99qsj_k8y9gI)

##### Condición de fin, si esta condición llega a cumplirse quiere decir que la permutación existe dentro del string:

![Condiciones](https://lh3.googleusercontent.com/mLyMB_hPqNIqRbfkdvtohb_J_nyQhXK3TU9klpr9vgxp62om17-Rdd33_sLMqvZ96NrJCHkoi03DxOMpTBS4DuJ28GicFMoZLFLTzTw)

2- Debemos crear una forma rápida de comprobar si un caracter seleccionado se encuentra dentro del patrón a buscar, para esto crear un Objeto que sirva como tabla  hash o diccionario con clave-valor, en donde valor seria la ocurrencia del caracter dentro de patrón.

![Counter](https://lh4.googleusercontent.com/hMFIhnRVJ6fWKpg5dv6jBLldiC8VRx4gj7AkfszMmu8uGRbI2tuo_lPzbSeZamX7Qq8oMIgS1cCSRO4Aoj8u3fv0LAhZj98iGvNXkZ2kdyaO-bN6DUg3kVGT4sNPh64urR5nxivl)


#### Creación del objeto frecuenciaCharPt a partir del string pt, esto nos permite tener una tabla hash con cada caracter y su frecuencia:


![Img](https://lh4.googleusercontent.com/4OVFHcKgFS67WjcCA-VKREWGi4T4r8PdDZGryf8tAV87SdygG_pjnH-nNqw3Ceynz-2CEf_1bxamAXdQ-ppdYGZkewFfLFgewzy3jVSmsyWZwqHndyMrEOsNPnFBkzbr4cdQmHiR)

3- Creamos la estrategia de solución Sliding Windows con un tamaño variable nunca mayor al número de caracteres en pt, la condición es ir modificando el tamaño de la ventana por todo el string  para buscar los caracteres consecutivos que coincidan con pt.

![img](https://lh3.googleusercontent.com/PZI-564NyJqOV4HVX45cszicACIToWdq2jB5qDfkjLHbF0IhRhzZREHC6P3TvJjPv5aKmT4YBq3qwIif1zYPDqjt_xoQ1KWHzO87TaGGNBjtJ5YSYdep4aExiTLGX_hfwEH1iWUG)

Las variables start y end nos permiten llevar el tamaño de nuestra ventana (window) imaginaria, estas dos variables son índices de caracteres en el string st.  Para poder tener comparaciones con los caracteres usamos las variables endChar y startChar.

El índice end sirve para aumentar el tamaño de nuestra ventana mientras crece su valor empezando en 0 hasta el tamaño máximo st. Por otra parte el índice start reduce el tamaño de la ventana mientras aumenta de valor, solo debe incrementar su valor cuando la window length sea mayor al tamaño de pt.

## El  Sliding Window de este problema tiene cuatro partes principales que son:

1. Donde llevamos el conteo de los caracteres coincidentes entre el pt y  st. La idea es que cuando el caracter se encuentre dentro del patrón se le reste 1 a la frecuencia del mismo, si esta frecuencia luego de restarle coincide con el valor 0 quiere decir que ha ocurrido un match e incrementamos el valor del contador countMatch.

![img](https://lh3.googleusercontent.com/yLR7AH2KGinddRMUx_kz53KdxmGyP7Fk4zLLQnRsknZEYuhOMnP1jx0Ekd5g8GS_T9we7Z2N67NxL_fCAg9cWOnx4uus3AiFp9-hOoE6)

2. Lo siguiente es establecer inmediatamente la condición para comprobar si realmente el número de countMatch coincide con el número de caracteres distintos en pt y se deba retornar el valor true, en caso contrario seguimos buscando.

![img](https://lh3.googleusercontent.com/mrRD9fwU-B71D7NFqzaelOHrwfwqF1HyTjbKXcuQOOUy56_g1D71rrHYmUrts8AaOxNL5BJ614jevMb_QhQSR7OdtfVl9GpMX9OuM2bumpT_H9cjF12dagVJKHIojYa1kyHqphwo)


3. La última parte son las condiciones para incrementar el start de nuestra ventana, si nuestra ventana ya es mayor que el tamaño de nuestro pt es necesario hacer esta operación en donde retiramos un caracter de la venta. Al retirar el caracter debemos observar si su frecuencia ya es cero, en caso de ser cero debemos aumentar su frecuencia en uno y reducir nuestro countMatch en 1 para mantener nuestro conteo coherente mientras trasladamos la ventana.

![img](https://lh6.googleusercontent.com/2DJp3qLddeKIbb0b_Z8GApdepBmhx_hGQsUd5k7VMm2IDNBvcnukcIuCuQzF6NEqL-5KGxvqFnXaCpcjBBliDq1g1EJnrylHYBjYKqzv5bobI6XFZMkuDoiWdlLPrl1Ib3ErvPiA)

4. El ciclo principal del algoritmo debe recorrer el st entero tomando en consideración el ‘Sliding Window’. Si el recorrido de st termina sin que se cumpla la condición de fin donde se encuentra alguna permutación de los caracteres de pt, al final del recorrido se debe retornar el valor false.

![img](https://lh5.googleusercontent.com/klpX0Hd1r8KTqP1kCrKFosdnhbE5n93rEyZMLRCAto6ntJNrl79nhHs2Z-kPFWnSSaOLbnRoVvsYPmJTaPHH-QrIb8mPaLaxf33aYQNFG0j3XwPjKjM_PDOzib10Tydi2_Wy99cv)

### Código completo de la solución:

![img](https://lh4.googleusercontent.com/yqPXbb_17Q79GtY_3tmlb1ZCgDCOsuN0buoZGi_ChpLq8TLr9__N86crO8zF8bS6UIhT4WM2VqKyJEAaOkdiMPS39Y-144sJNDtbTD9-Llcce4fjxLLsUE47GHp--rt7-0nc3uHW)




### Big O del algoritmo:

Se puede notar que es un algoritmo O(m+n), donde tenemos que m es la cantidad de caracteres de st y n la cantidad de caracteres en pt. Posee dos ciclos que no están anidados.  En definitiva la O(n) lo representa para resumir.
Realizar pruebas del algoritmo usando los escenarios:

El objetivo de esta parte es que el estudiante ejecute el algoritmo según los escenarios de pruebas que presentamos al inicio. La depuración del algoritmo paso a paso es vital para entender la estrategia que se utilizó en el mismo.
