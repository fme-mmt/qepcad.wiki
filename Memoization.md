Més endavant potser  necessitarem un sistema per a "recordar" un valor que ja havíem calculat abans.
Estic pensat en `cell.sample` que podria recordar el valor del _sample point_ en lloc de tornar-lo a calcular.
O els coeficients de la subresultant (podríem calcular la subresultant només un cop i recuperar-ne els coeficients a partir del valor recordat)

## A `sympy`

Només he trobat aquesta referència: http://docs.sympy.org/latest/_modules/sympy/utilities/memoization.html#recurrence_memo
que no sembla que s'usi enlloc (`specfun/combinatorial` no el trobo)

## Altres estratègies

* http://www.python-course.eu/python3_memoization.php
* http://stackoverflow.com/questions/1988804/what-is-memoization-and-how-can-i-use-it-in-python
* https://wiki.python.org/moin/PythonDecoratorLibrary#Memoize

