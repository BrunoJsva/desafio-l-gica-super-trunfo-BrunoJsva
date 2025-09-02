# 🃏 Super Trunfo - Cidades 🌆🌍

Bem-vindo ao **Super Trunfo das Cidades**, um jogo em **C** onde cada carta representa uma cidade com seus atributos, como população, área, PIB e até número de pontos turísticos.  
O objetivo é comparar os atributos e descobrir qual cidade é a vencedora! 🏆

---

## 🚀 Como rodar o projeto

### 1️⃣ Compile o código:
```bash
gcc super_trunfo.c -o super_trunfo
```

### 2️⃣ Execute o programa:
```bash
./super_trunfo
```

---

## 📋 Menu Principal

Ao iniciar, o programa mostra o seguinte menu:

```
******************************
* Bem-vindo ao Super Trunfo! *
******************************
Menu de opções:
1. Iniciar Jogo
2. Instruções
3. Sair
Escolha uma opcao:
```

---

## 🎮 Como jogar

- Você cadastra **duas cartas** com informações sobre cidades 🏙️.  
- Pode escolher atributos como:  
  🔹 População  
  🔹 Área  
  🔹 PIB  
  🔹 Pontos Turísticos  
  🔹 Densidade Populacional  
  🔹 Super Poder (soma de todos os atributos)  
- Depois escolhe **2 atributos para comparar** e descobre a vencedora!  

⚠️ Atenção:  
- Para quase todos os atributos vence o **maior valor**.  
- Mas na **densidade populacional** vence o **menor valor** (cidade menos apertada 😉).

---

## 📝 Exemplo de execução

### Cadastro das cartas

```
Vamos começar cadastrando a primeira carta. 

Digite uma letra de 'A' a 'H': A
Escolha um número de 01 a 04: A01
Nome da cidade: SaoPaulo
O numero de habitantes: 12000000
A área em km²: 1521
O PIB em bilhões: 750
O número de pontos turísticos: 50
```

Segunda carta:

```
Digite uma letra de 'A' a 'H': B
Escolha um número de 01 a 04: B02
Nome da cidade: Rio
O numero de habitantes: 6500000
A área em km²: 1200
O PIB em bilhões: 400
O número de pontos turísticos: 30
```

---

### Visualização dos dados cadastrados

```
Carta 1:
Estado: A
Código: A01
Nome da Cidade: SaoPaulo
População: 12000000.00
Área: 1521.00 km²
PIB: 750.00 bilhões
Número de Pontos Turísticos: 50
Densidade Populacional: 7889.55 hab/km²
PIB per Capita: 62500.00 reais

Carta 2:
Estado: B
Código: B02
Nome da Cidade: Rio
População: 6500000.00
Área: 1200.00 km²
PIB: 400.00 bilhões
Número de Pontos Turísticos: 30
Densidade Populacional: 5416.67 hab/km²
PIB per Capita: 61538.46 reais
```

---

### Comparando atributos

Escolhendo **População (1)** e **PIB (3)**:  

```
*******************************************************
O vencedor do primeiro atributo é: SaoPaulo
Carta 1: SaoPaulo - População: 12000000
*******************************************************

*******************************************************
O vencedor do segundo atributo é: SaoPaulo
Carta 1: SaoPaulo - PIB: 750.00 bilhões
*******************************************************
```

🏆 Resultado: **São Paulo venceu nos dois atributos!**

---

## 📖 Instruções dentro do jogo

- **Como jogar:** Preencha duas cartas e compare dois atributos.
- **Quem ganha:**  
  - A maior carta vence em **População, Área, PIB, Pontos Turísticos e Super Poder**.  
  - A menor carta vence em **Densidade Populacional**.  

---

## 📂 Estrutura do código

- `Menu Principal` → Iniciar jogo, Instruções ou Sair  
- `Cadastro de cartas` → Entrada dos atributos  
- `Cálculo automático` → Densidade populacional, PIB per capita e Super Poder  
- `Comparação` → Exibe vencedora de cada atributo escolhido  

---

## ✨ Tecnologias usadas

- Linguagem: **C** 💻  
- Compilador: **GCC** 🔧  
- Execução: **Terminal / Console** ⌨️  

---

## 🎉 Contribuições

Esse projeto é ótimo para **quem está aprendendo C** e quer praticar:  
- Entrada e saída de dados (`scanf`, `printf`)  
- Estruturas de controle (`switch`, `if/else`)  
- Manipulação de strings  
- Operações matemáticas  

---

💡 Dica: Quer deixar mais divertido? Adicione mais cartas e transforme em um **modo campeonato** 🔥  

---


---

## 👨‍💻 Autor

Feito por [BrunoJsva](https://github.com/BrunoJsva) 🚀
