# Indentação e Comentários em Python
## Descrição
Este repositório contém o trabalho sobre boas práticas de indentação e comentários em Python, elaborado pelo Grupo 2 da Turma ATT do curso de Desenvolvimento de Sistemas na escola técnica Proz Educação.
## 📋 Sumário
1. [Introdução](https://github.com/Riquelme213/Trabalho-Indentacao-e-Comentario/wiki/Home/_edit#-sum%C3%A1rio)
2. [Indentação de Código](https://github.com/Riquelme213/Trabalho-Indentacao-e-Comentario/wiki/Home/_edit#-sum%C3%A1rio)
3. [Comentários em Programação](https://github.com/Riquelme213/Trabalho-Indentacao-e-Comentario/wiki/Home/_edit#-sum%C3%A1rio)
4. [Exemplos Práticos](https://github.com/Riquelme213/Trabalho-Indentacao-e-Comentario/wiki/Home/_edit#-sum%C3%A1rio)
5. [Conclusão](https://github.com/Riquelme213/Trabalho-Indentacao-e-Comentario/wiki/Home/_edit#-sum%C3%A1rio)
### 1. Introdução

- **Apresentação do Tema:** 

A importância da indentação de código e dos comentários em programação se dar ao fato de que a indentação organiza visualmente o código, tornando mais fácil para os desenvolvedores compreenderem a estrutura e a lógica do programa.
 Ela ajuda a delinear claramente as diferentes seções de código, como loops, condições e funções, facilitando a compreensão da hierarquia e do fluxo do programa e, outro ponto é que um código bem indentado é mais fácil de modificar, pois a estrutura lógica é evidente, reduzindo o risco de introduzir erros ao alterar o código.

E já os comentários explicam partes específicas do código, tornando mais fácil para outros desenvolvedores entenderem a lógica e a finalidade de certas implementações, além de facilitar nossas revisões pois eles nos ajudam na revisão de código, fornecendo contexto e explicações adicionais para os revisores.
Os comentários são bem comum para ser usados para registrar o histórico de alterações e as razões para determinadas mudanças no código, em projetos colaborativos, os comentários servem como um meio de comunicação entre os desenvolvedores, ajudando a coordenar esforços e esclarecer dúvidas e eles também ajudam a lembrar os desenvolvedores das funcionalidades e propósitos do código, facilitando a atualização e a manutenção do software.



- **Objetivo Geral:** 

Compreender boas práticas de indentação e comentários para melhorar a legibilidade e manutenção do código.

### 2. Indentação de Código
#### 2.1 Conceito de Indentação

A indentação em Python é a maneira de agrupar comandos em blocos, no console interativo padrão você terá que digitar tab ou espaços para indentar cada linha. 


A maioria dos editores de texto tem facilidades de indentação automática. Quando um comando composto é digitado interativamente, deve ser finalizado por uma linha em branco (já que o interpretador não tem como adivinhar qual é a última linha do comando). Observe que toda linha de um mesmo bloco de comandos deve ter a mesma indentação.
Basicamente indentar é um termo utilizado para escrever o código do programa de forma hierárquica, facilitando assim a visualização e o entendimento do programa. 

O exemplo abaixo mostra um código indentado:

![Screenshot_1](https://github.com/Riquelme213/Trabalho-Indentacao-e-Comentario/assets/172221396/34b906ca-388f-4aef-b890-6225a96e1bad)

#### 2.2 Qual a sua importância?


A indentação é bastante importante. Para pessoas que seguem profissões de programação há que ter em conta que não estamos a trabalhar sozinhos e que outras pessoas poderão ter de via a pegar no nosso trabalho. Quem diz a indentação diz o uso de comentários.

Algumas empresas grandes como a Google/Microsoft têm até regras de organização de código ara diferentes projectos. Estas regras incluem indentação/comentários/organização do código em geral etc.

NOTA: A indentação na maioria das linguagem de desenvolvimento é apenas uma questão de estética do código, isto é, caso você optar por não realização a indentação e o código estiver correto, o mesmo será compilado/executado sem problemas.

##### “Qualquer idiota pode escrever código que um computador entenda. Bons programadores escrevem código que humanos podem entender.” MARTIN FOWLER

### 2.3 Boas Práticas de Indentação

- **Consistência:** A consistêcia na indentação é muito importate pois garante a legibilidade e a manutenção do código. Quando nós desenvolvedores seguimos as mesmas regras de indentação, o código torna-se mais fácil de ler e entender. Isso é especialmente importante em projetos colaborativos, pois lá é onde múltiplos desenvolvedores trabalham no mesmo código.


- **Espaços vs. Tabs:** Existem duas principais maneiras de fazer a indentação do código: usando espaços ou tabs. A escolha entre espaços e tabs pode afetar a maneira como o código é exibido em diferentes editores de texto e pode ser fonte de conflitos em equipes de desenvolvimento.


**Espaços**
Usar espaços pode garantir que a indentação seja exibida da mesma forma em qualquer editor ou IDE, já que o número de espaços é fixo.


**Tabs**
Tabs: Usar tabs permite que cada desenvolvedor configure o editor para exibir o código com a largura de tabulação que preferir. No entanto, pode levar a inconsistências se os editores não estiverem configurados corretamente.


A seguir um exemplo de como você poder configurar a quantidade de espaços você dar utilizando a tecla TAB no Visual Studio Code.

## File > Preferences > Settings
![Print Tab Size](https://github.com/Riquelme213/Trabalho-Indentacao-e-Comentario/assets/172221396/1e918972-c47e-4c14-b328-ea3ee5ef2557)




- **Níveis de Indentação:** Exemplos de como e quando aumentar ou diminuir os níveis de indentação.




#### 2.6 Padrões de Indentações em Diferentes Linguagens
