## Welcome to the ProcIno wiki!

## Comatível com Linux.

### A pinagem do seu Arduino deve serguir o seguinte esquema:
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

### PinA0 deverá seguir o seguinte esquema fritzing:

![](https://user-images.githubusercontent.com/34409383/33802012-952d5ac4-dd43-11e7-96ed-6ee97f6fc643.png)

Ele vai ser o pino do clock. Conecte o fio verde ao clock do seu processador. Apertar o botão manda uma borda de subida para o banco de registradores e sinaliza a execução de uma instrução para o Arduino, que após 2000ms começa a executar a próxima e fica esperando por um novo sinal.

## Modo de Usar:

### Escreva seu código em assemly usando a seguinte syntaxe

1. comando x y z (onde x, y e z podem ser R0, R1, R2 ou R3 e comando pode ser add, sub, and, or, xor)
2. not x y       (onde x, y podem ser R0, R1, R2 ou R3)
3. ldi x k       (onde x pode ser R0, R1, R2 ou R3 e k E N, k <= 15 || k E Z, k >= -8 e k <= 7)

Obs1: Um comando por linha.
Obs2: x é o registrador de destino, y é o registrador que vai para a entrada A da ULA e z é o registrador que vai para a         entrada B da ULA.**

# O restante deve ser feito como está na especificação do trabalho.

### Compile o source.cpp usando:
g++ source.cpp -o ProcIno.out

### E execute-o usando:
./ProcIno.out "ArquivoAssembly"    (sem aspas)

Ele vai gerar um arquivo chamado codigo.ino dentro de uma pasta chamada codigo criada no diretório do programa.