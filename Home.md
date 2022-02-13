 // Santiago Andres E
// 000422314
// santiago.escandon@upb.edu.co



int K // es el contador
[RAM=16]=K 
int Screen
[RAM]=16384 = Screen
scanner J //Leer el teclado
[RAM]=24576 = KBD

if (J=70){
K=-1
while(i<8192){
K=K+1
[RAM+1]=Screen
Screen=-1
}
}

if (J=67){
K=-1
while(i<8192){
K=K+1
[RAM+1]=Screen
Screen=0
}
}

# Codigo de alto nivel
@24576 //la posicion 24576 es la que registra el teclado: J
D=M
@70 //Al presionar F se registra 70 en la posición dicha anteriormente 
D=D-A
@14 //se pinta la pantalla en negro
D;JEQ
@24576 //J
D=M
@67 //Al presionar c se registra 67 en la posición dicha anteriormente 
D=D-A
@28 //Se limpia la pantalla
D;JEQ
@0
0;JMP
@16 //se registra k en la posicion 16 de la ram: [RAM=16]=K, comienza ciclo para pintar la pantalla
M=-1 //K=-1 while(K<8192)
@16 //K = [RAM=16] | K=K+1, mientras k sea menor que 8192 la pantalla se seguira pintando
M=M+1 //[RAM+1]=Screen
D=M
@16384 //Screen = [RAM]=16384
A=D+A
M=-1 //Screen=-1
@8192
D=D-A
@16 //K = [RAM=16]
D;JNE
@0
0;JMP
@16 //K = [RAM=16]        //Comienza ciclo para limpiar la pantalla
M=-1 //K=-1 | //while(K<8192)  
@16 //K = [RAM=16] | K=K+1
M=M+1 //[RAM+1]=Screen
D=M
@16384 //Screen = [RAM]=16384
A=D+A
M=0
@8192
D=D-A
@30
D;JNE
@0
0;JMP
