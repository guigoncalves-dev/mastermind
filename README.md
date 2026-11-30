# Jogo da Senha (Mastermind)

Jogo em Java, executado no terminal, em que o jogador precisa descobrir uma senha
secreta de 4 números (de 1 a 6) com base em dicas até 10 tentativas.

## Como funciona

1. O programa gera uma senha aleatória de 4 números entre 1 e 6.
2. O jogador digita uma tentativa com 4 números separados por espaço.
3. O programa informa:
   - quantos números estão **na posição correta**;
   - quantos números existem na senha, mas estão em **posição errada**.
4. O jogo termina quando o jogador acerta os 4 números ou as 10 tentativas acabam, levando a vitória do computador.

### Exemplo

```
Digite 4 números de 1 a 6 separados por espaco: 1 2 3 4
Digitos corretos: 1 
Digitos deslocados: 2

Digite 4 números de 1 a 6 separados por espaco: 1 3 2 5
Digitos corretos: 2 
Digitos deslocados: 1
...
Parabéns, você descobriu a senha correta!
```

## Estrutura do código

| Método | Função |
|--------|--------|
| `generatePassword()` | Gera a senha aleatória de 4 números |
| `readAttempt(Scanner)` | Lê e valida a tentativa do jogador |
| `checkPassword(int[], int[])` | Compara a tentativa com a senha e retorna os acertos |
| `main(String[])` | Conduz o fluxo do jogo |

## Como executar

**Pré-requisito:** JDK 11 ou superior instalado. (Desenvolvido e testado no JDK 21)

```bash ou qualquer CLI
git clone https://github.com/guigoncalves-dev/mastermind.git
cd Mastermind
javac src/Mastermind.java
java -cp src Mastermind
```

Ou abra o projeto no IntelliJ e execute a classe `Mastermind`.

## Padrões do projeto

- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/), por exemplo `feat: add main method with game flow`.
- **Branches:** `tipo/descricao-curta`, por exemplo `feat/main-game`.
- Alterações entram na `main` apenas via Pull Request.

## Autores

- Guilherme Gonçalves Batista ([@guigoncalves-dev](https://github.com/guigoncalves-dev))
