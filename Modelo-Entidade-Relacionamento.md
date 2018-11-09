|Data|Versão|Descrição|Autor(es)|
|--|--|---|--|
|06/11/2018|0.1|Criação e elaboração do documento|[Filipe Dias](https://github.com/filypsdias) e [Amanda Pires](https://github.com/pAmanda)|
|08/11/2018|0.2|Criação inical do DER|[Filipe Dias](https://github.com/filypsdias) e [Amanda Pires](https://github.com/pAmanda)|
|08/11/2018|0.3|Criação inical do lógico|[Filipe Dias](https://github.com/filypsdias) e [Amanda Pires](https://github.com/pAmanda)|

## Modelo Entidade Relacionamento

* Entidades:
  * #### USER_TYPE (__idUserType__, description)
  * #### USER (__cpf__, idUserType, email, username, password)
  * #### REQUEST_TABLE (__idRequestTable__, status)
  * #### PRODUCT (__idProduct__, productName, description, price)
    * #### DRINK (drinkType, capacity)
    * #### FOOD (portion)
  * #### REQUEST (__idRequest__, idRequestTable, idProduct, quantity)

* Relacionamentos:
```docker 
Um USER TYPE pode conter vários USER, mas um USER tem somente um único USER TYPE.
```

``` 
Um PRODUCT pode ser DRINK ou FOOD, mas DRINK ou FOOD somente pode ser PRODUCT.
```
## Diagrama Entidade Relacionamento

[![](./image/conceitual.png)](./image/conceitual.png)

## Diagrama Lógico

[![](./image/logico.png)](./image/logico.png)


