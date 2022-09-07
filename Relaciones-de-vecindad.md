Para el armado del componente determinístico de los modelos, se disponibilizan distintas formas de tratar relaciones de vecindad.

1. El primero, computa el valor y la etiqueta del `N` vecino más cercano como series adicionales

![image](https://user-images.githubusercontent.com/44501803/188956027-d17356a8-6dc4-480e-a084-b99dba5eb5a7.png)

Esta funcionalidad se encuentra disponible en el módulo `utils` a partir del método `neighbor_fields`.

2. Una segunda forma de computar relaciones de vecindad es a partir del valor promedio de un conjunto `N` de observaciones más cercanas. Esta funcionalidad se encuentra disponible a partir del método `neighbor_means` del mismo módulo. Y el resultado, es un valor medio a partir de un número de vecinos cercanos

![image](https://user-images.githubusercontent.com/44501803/188957178-8a109e45-5b4f-42ac-9bf9-43feeae813b1.png)

Este método usa el [KNNImputer]('https://scikit-learn.org/stable/modules/generated/sklearn.impute.KNNImputer.html') de scikit learn. El mismo se puede utilizar tanto para variables continuas como categóricas.