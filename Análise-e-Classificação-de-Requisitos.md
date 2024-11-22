# Requisitos Funcionais
* O sistema deve ser capaz de emitir logs de auditoria
* O sistema deve permitir que o usuário master gerencie usuários de controle com nível de autorização restrita.
* O sistema será capaz de registrar qual andar foi selecionado pelo usuário.
* O sistema será capaz de direcionar o elevador conforme a entrada dos usuários.
* Os usuários de controle poderão definir quantos andares existem em cada unidade.
* Os usuários de controle poderão configurar quantos andares cada elevador atende.
* Os usuários de controle poderão definir quais andares são classificados como "VIP".
* Os usuários de controle poderão definir a carga máxima de um ou mais elevadores de uma vez.
* Os usuários de controle poderão definir um som de aviso para o controle de cargas.
* O sistema será capaz de identificar rostos de pessoas.
* O sistema exigirá reconhecimento facial de usuários que quiserem acessar andares VIP.
* O sistema será capaz de mostrar em que andar cada elevador está e qual o andar de destino.
* O sistema será capaz de mostrar o sentido em que o elevador está indo.
* Em caso de incêndio, o sistema deve enviar todos elevadores da unidade para o térreo e manter suas portas abertas.
* Em outras emergências, o sistema deve direcionar o elevador ao andar mais próximo e parar, abrindo as portas. Assim que todos os passageiros saírem as portas devem ser fechadas e o elevador permanecer parado.
* O sistema deve ser capaz de capturar a carga de cada elevador.
* Caso a carga capturada em um elevador pelo sistema seja superior a carga máxima definida, o sistema deve emitir um aviso e interromper o seu funcionamento até que a carga se regularize.
* O sistema deve disponibilizar a Data/hora do último login dos usuários controladores

# Requisitos Não Funcionais
* Todo o controle deve ser realizado a partir de uma sala de comando.
* O acesso ao sistema de controle deve ser individualizado.
* Cada elevador deve possuir uma botoeira externa.
* Cada elevador deve possuir uma câmera.
* Cada elevador possui um display interno, indicando o andar em que está e os andares em que vai parar.
* Cada elevador possui um display externo indicando sentido (subindo ou descendo) e o andar em que ele está.
* O elevador de estar integrado a todos os sistemas de emergência.
* O elevador deve possuir um detector de carga.
* Cada elevador deve possuir um sistema de som.
* O sistema será desenvolvido em C e terá um banco de dados mySql