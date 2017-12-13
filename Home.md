## Welcome to the ProcIno wiki!

## Comatível com Linux.

### Pinagem Arduino:
* Pin13 ULA M
* Pin12 ULA Cn
* Pin11 ULA S3
* Pin10 ULA S2
* Pin9  ULA S1
* Pin8  ULA S0
* Pin7  MemToReg
* Pin6  WriteReg1
* Pin5  WriteReg0
* Pin4  ReadRegA1
* Pin3  ReadRegA0
* Pin2  ReadRegB1
* PinA5 ReadRegB0

### PinA0:

![](https://user-images.githubusercontent.com/34409383/33802012-952d5ac4-dd43-11e7-96ed-6ee97f6fc643.png)

PinA0 será o pino do clock. Conecte o fio verde ao clock do seu processador. Apertar o botão manda uma borda de subida para o banco de registradores e sinaliza a execução de uma instrução para o Arduino, que após 1500ms começa a executar a próxima e fica esperando por um novo sinal.

## Modo de Usar:

### Escreva seu código em assemly usando a seguinte syntaxe

1. ldi X K
2. comando X Y Z
3. not X Y

X, Y e Z podem ser R0, R1, R2 ou R3.

Comando pode ser add, sub, and, or ou xor. É possível adicionar mais facilmente no código fonte usando a tabela verdade da ULA.

Caso esteja trabalhando com binário sem sinal:

* K pode ser um natural menor ou igual a 15. 

Caso esteja trabalhando com complemento de dois:

* K pode ser um inteiro maior ou igual a -8 e menor ou igual a 7.

OBS:
1. Um comando por linha.
2. X, Y e Z correspodem aos endereços. Sendo X o endereço do registrador de destino, Y do registrador que vai para a entrada A da ULA e Z o do registrador que vai para a entrada B da ULA.

### Compile o source.cpp usando:
g++ source.cpp -o ProcIno.out

### E execute-o usando:
./ProcIno.out "ArquivoAssembly"    (sem aspas)

Ele vai gerar um arquivo chamado codigo.ino dentro de uma pasta chamada codigo criada no diretório do programa. Um exemplo de código assembly seguindo a syntaxe foi adicionado na aba <>Code.