## Tabela de decisões/condições

| DECISÃO | CONDIÇÃO | SITUAÇÃO TRUE | SITUAÇÃO FALSE |
| :-------: | -------- | ------------- | -------------- |
| 19 | text.isEmpty | texto vazio | texto possui no mínimo 1 caracter |
| 27 | charAtIndex == '{' | charAtIndex == '{' | charAtIndex != '{' |
| 29 | charAtIndex == '}' | charAtIndex == '}' | charAtIndex != '}' |
| 35 | index < text.length() | index < text.length() | index >= text.length() |
| 35 | level >= 0 | level >= 0 | level < 0 |
| 36 | level != 0 | level != 0 | level == 0 |


***


## Tabela de casos de teste
| CASO DE TESTES | DECISÃO | ENTRADA ESPERADA | SAÍDA ESPERADA |
| :------------: | :-----: | ---------------- | -------------- | 
| 1 | 19 | text =  | text =  |
| 2 | 19 | text = ABC | text = ABC |
| 3 | 27 | Text = {Aline e Davi}<br> index = 0<br> charAtIndex = {<br> level = 0<br> *as outras entradas são irrelevantes* | level = 1<br> result = <br> *as outras variáveis não são alteradas* |
| 4 | 27 | Text = Aline e Davi<br>index = 0<br>charAtIndex = A<br>level = 0<br>*as outras entradas são irrelevantes* | level = 0<br>result = A<br>*as outras variáveis não são alteradas* |
| 5 | 29 | Text = {Aline e Davi}<br>index = 13<br>charAtIndex = }<br>level = 1<br>*as outras entradas são irrelevantes* | level = 0<br>result = Aline e Davi<br> *as outras variáveis não são alteradas* |
| 6 | 29 | Text = {Aline e Davi}<br>index = 1<br>charAtIndex = A<br>level = 1<br>*as outras entradas são irrelevantes* | level = 1<br>result = A<br>*as outras variáveis não são alteradas* |
| 7 | 35 | text = {Aline e Davi}<br>index = 9<br>charAtIndex = D<br>level = 1 | result = Aline e D |
| 8 | 35 | text = {Aline e Davi}<br>index = 14<br>level = 0<br>*as outras entradas são irrelevantes* | result = Aline e Davi |
| 9 | 35 | text = }Aline e Davi}<br>index = 0<br>charAtIndex = }<br>level = -1 | result = <br>text = }Aline e Davi} |
| 10 | 35 | text = {Aline} e Davi}<br>index = 14<br>level = -1 | result = <br>text = {Aline} e Davi} |
| 11 | 36 | text = {Aline{ e Davi}<br>level = 1<br>*as outras entradas são irrelevantes* | Text = {Aline{ e Davi} |
| 12 | 36 | text = {Aline e Davi}<br>level = 0<br>*as outras entradas são irrelevantes* | result =  Aline e Davi |