# Projeto Python - Hello World e Soma de Números

## Descrição

Este é um programa simples em Python que demonstra conceitos básicos de programação, como:

- Exibição de mensagens na tela
- Entrada de dados pelo usuário
- Uso de variáveis
- Conversão de tipos (`int`)
- Operações matemáticas
- Formatação de strings com f-strings

O programa solicita o nome do usuário, exibe uma saudação personalizada e, em seguida, pede dois números inteiros para realizar uma soma.

## Código

```python
print("Hello world")

nome = input("Digite seu nome: ")
print(f"Olá, {nome}")

num1 = int(input("Digite o primeiro número: "))
num2 = int(input("Digite o segundo número: "))

print(f"O resultado da soma entre {num1} e {num2} é igual a {num1+num2}")
