# Objetivo

Criar uma arquitetura de rede convolucional para treinar e classificar o dataset **cifar10** inspirando-se **no tutorial fornecido pelo tensorflow**, realizando as alterações necessárias. A partir desta rede criada, realizar experimentos com quantidades de dados diferentes e comparar a acurácia obtida com a nova arquitetura proposta.

# Introdução
A partir do tutorial fornecido pelo tensorflow, foi construída uma rede neural convoluta (CNN) relativamente pequena para reconhecimento de imagens. Oferece uma estrutura de rede com duas camadas convolutivas, duas camadas totalmente conectadas e a ultima camada com o classificador softmax.

O software compartilhado pelo github, oferece uma opção de treino via gpu para minimizar o tempo de execução. No treino realizado na gpu tesla, obteve a acurácia de 86% em poucas horas de treinamento, com 50.000 imagens para treino e 10.000 para teste, realizando 10k, 20k, e 30k de iterações (steps), para o projeto em questão. Assim em algumas horas de treino conseguiu atingir um desempenho desejável. Para o projeto que foi desenvolvido, devido a gpu ter um poder menor
para processamento, optou-se por menos iterações, 1k e 10k.

# Arquitetura

A proposta da arquitetura é diminuir o tempo de treinamento devido a retirada das camadas convolucionais obtendo uma acurácia relativamente interessante. 

## Arquitetura do tutorial x Arquitetura proposta

![](https://github.com/alef123vinicius/RedeConvolucionalCifar/blob/master/conv_new.png)