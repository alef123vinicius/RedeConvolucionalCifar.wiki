# Objetivo

Criar uma arquitetura de rede convolucional para treinar e classificar o dataset **cifar10** inspirando-se **no tutorial fornecido pelo tensorflow**, realizando as alterações necessárias. A partir desta rede criada, realizar experimentos com quantidades de dados diferentes e comparar a acurácia obtida com a nova arquitetura proposta.

# Introdução
A partir do tutorial fornecido pelo tensorflow, foi construída uma rede neural convoluta (CNN) relativamente pequena para reconhecimento de imagens. Oferece uma estrutura de rede com duas camadas convolutivas, duas camadas totalmente conectadas e a ultima camada com o classificador softmax.

O software compartilhado pelo github, oferece uma opção de treino via gpu para minimizar o tempo de execução. No treino realizado na gpu tesla, obteve a acurácia de 86% em poucas horas de treinamento, com 50.000 imagens para treino e 10.000 para teste, realizando 10k, 20k, e 30k de iterações (steps), para o projeto em questão. Assim em algumas horas de treino conseguiu atingir um desempenho desejável. Para o projeto que foi desenvolvido, devido a gpu ter um poder menor
para processamento, optou-se por menos iterações, 1k e 10k.

# Arquitetura

A proposta da arquitetura é diminuir o tempo de treinamento devido a retirada das camadas convolucionais obtendo uma acurácia relativamente interessante. 

## Arquitetura do tutorial x Arquitetura proposta

![](https://github.com/alef123vinicius/RedeConvolucionalCifar/blob/master/conv_new.PNG)

Resultados
Treinamento:
Tempo de execução: 1k – 40 minutos e 5k – 1:45 hras

1k de iterações:
step 0, loss = 2.30 (108.4 examples/sec; 1.181 sec/batch)
step 50, loss = 1.94 (303.2 examples/sec; 0.422 sec/batch)
step 100, loss = 1.66 (320.8 examples/sec; 0.399 sec/batch)
step 150, loss = 1.71 (339.5 examples/sec; 0.377 sec/batch)
step 200, loss = 1.62 (343.2 examples/sec; 0.373 sec/batch)
step 250, loss = 1.62 (322.8 examples/sec; 0.397 sec/batch)
step 300, loss = 1.61 (325.2 examples/sec; 0.394 sec/batch)
step 350, loss = 1.52 (339.1 examples/sec; 0.378 sec/batch)
step 400, loss = 1.39 (341.6 examples/sec; 0.375 sec/batch)
step 450, loss = 1.33 (332.0 examples/sec; 0.386 sec/batch)
step 500, loss = 1.38 (293.1 examples/sec; 0.437 sec/batch)
step 550, loss = 1.26 (343.6 examples/sec; 0.372 sec/batch)
step 600, loss = 1.55 (318.4 examples/sec; 0.402 sec/batch)
step 650, loss = 1.44 (332.9 examples/sec; 0.385 sec/batch)
step 700, loss = 1.40 (343.6 examples/sec; 0.372 sec/batch)
step 750, loss = 1.38 (344.6 examples/sec; 0.371 sec/batch)
step 800, loss = 1.21 (326.1 examples/sec; 0.393 sec/batch)
step 850, loss = 1.33 (346.0 examples/sec; 0.370 sec/batch)
step 900, loss = 1.31 (322.0 examples/sec; 0.398 sec/batch)
step 950, loss = 1.27 (320.4 examples/sec; 0.400 sec/batch)
step 1000, loss = 1.21 (320.4 examples/sec; 0.370 sec/batch)

### Acurácia
* precision @ 1 = 0.642
* precision @ 1 = 0.642
* precision @ 1 = 0.642

5k de iterações:
step 1000, loss = 1.58 (345.5 examples/sec; 0.370 sec/batch)
step 1100, loss = 1.17 (342.3 examples/sec; 0.374 sec/batch)
step 1200, loss = 1.13 (340.4 examples/sec; 0.376 sec/batch)
step 1300, loss = 1.15 (287.2 examples/sec; 0.446 sec/batch)
step 1400, loss = 1.16 (316.4 examples/sec; 0.405 sec/batch)
step 1500, loss = 1.23 (305.0 examples/sec; 0.420 sec/batch)
step 1600, loss = 1.07 (347.4 examples/sec; 0.368 sec/batch)
step 2700, loss = 1.07 (338.6 examples/sec; 0.378 sec/batch)
step 3000, loss = 1.20 (345.5 examples/sec; 0.370 sec/batch)
step 3200, loss = 0.97 (323.6 examples/sec; 0.396 sec/batch)
step 3500, loss = 1.06 (347.4 examples/sec; 0.368 sec/batch)
step 3600, loss = 1.19 (342.7 examples/sec; 0.373 sec/batch)
step 3800, loss = 0.85 (324.8 examples/sec; 0.394 sec/batch)
step 4200, loss = 0.93 (342.3 examples/sec; 0.374 sec/batch)
step 4500, loss = 0.88 (346.4 examples/sec; 0.369 sec/batch)
step 5000, loss = 0.90 (344.6 examples/sec; 0.371 sec/batch)
step 5010, loss = 1.12 (310.2 examples/sec; 0.413 sec/batch)
step 5300, loss = 0.98 (291.8 examples/sec; 0.439 sec/batch)
step 5500, loss = 0.86 (317.6 examples/sec; 0.403 sec/batch)

### Acurácia
* precision @ 1 = 0.732
* precision @ 1 = 0.732
* precision @ 1 = 0.732


# Conclusão

A partir dos resultados obtidos é possível notar que em pouco tempo de execução a rede obteve uma acurácia significativa, mostrando que com 1k de iterações já obteve uma acurácia de 64%. O tempo de execução mostra que se for colocado a mesma rede para 50.000 imagens como no tutorial, será executado em menor tempo, devido ter menos pesos a serem atualizados e ainda sim obterá uma acurácia bem próxima de rede proposta original.