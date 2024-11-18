### UC-01 Selecionar andar
<table>
  <tr>
    <td width="200">
        Identificação
    </td>
     <td width="800" >
        UC-01 Selecionar andar
    </td>
  </tr>
<tr>
    <td width="200">
        Função
    </td>
     <td width="800">
        Selecionar o andar para qual o elevador irá
    </td>
  </tr>
<tr>
    <td width="200">
        Atores
    </td>
     <td width="800" >
        Usuário
    </td>
  </tr>
<tr>
    <td width="200">
        Pré-condição
    </td>
     <td width="800">
Não há
    </td>
  </tr>
<tr>
    <td width="200">
        Pós-condição
    </td>
     <td width="800" >
        O elevador irá em direção ao andar selecionado
    </td>
</tr>
<tr>
    <td width="200" style="color:'blue'">
         Fluxo Principal
    </td>
    <td width="800">
1. O usuário irá selecionar um andar através da botoeira externa.
<br>
2. O elevador fechará as portas.
<br>
3. O elevador irá em direção ao andar solicitado.
<br>
4. Quando chegar, o elevador irá abrir as portas.
<br>
   </td>
</tr>
<tr>
   <td width="200">
        Fluxo alternativo
   </td>
   <td width="800" >
       Não há
   </td>
</tr>
<tr>
    <td width="200">
        Fluxo de exceção
    </td>
     <td width="800" >
1e1.1. Em caso de emergência ou incêndio, o elevador não irá responder a nenhum comando feito por usuário até que o problema se resolva <br>
3e1.1. Em caso de incêndio, o elevador irá em direção ao térreo e abrirá as portas <br>
3e2.1. Em caso de emergência, o elevador irá em direção ao andar mais próximo <br>
3e2.2. O elevador abrirá as portas e ficará aberto até que todas as pessoas saiam dele <br>
3e2.3. O elevador ficará com as portas fechadas até que o problema se resolva
</td>
  </tr>
</table>

### UC-02 Autenticação VIP
<table>
  <tr>
    <td width="200">
        Identificação
    </td>
     <td width="800" >
        UC-02 Autenticação VIP
    </td>
  </tr>
<tr>
    <td width="200">
        Função
    </td>
     <td width="800">
        Autenticar usuário VIP
    </td>
  </tr>
<tr>
    <td width="200">
        Atores
    </td>
     <td width="800" >
        Usuário
    </td>
  </tr>
<tr>
    <td width="200">
        Pré-condição
    </td>
     <td width="800">
Um andar VIP deve ser selecionado
    </td>
  </tr>
<tr>
    <td width="200">
        Pós-condição
    </td>
     <td width="800" >
        O usuário será autenticado como VIP
    </td>
</tr>
<tr>
    <td width="200" style="color:'blue'">
         Fluxo Principal
    </td>
    <td width="800">
1. O usuário deve olhar em direção à câmera de autenticação <br>
2. O sistema irá checar se o rosto do usuário foi registrado na base de dados como VIP <br>
3. O usuário é autenticado com sucesso
   </td>
</tr>
<tr>
   <td width="200">
        Fluxo alternativo
   </td>
   <td width="800" >
       Não há
   </td>
</tr>
<tr>
    <td width="200">
        Fluxo de exceção
    </td>
     <td width="800" >
1e1.1. Se houver algum problema com a câmera ou com a filmagem do rosto do usuário, o sistema deve soar um aviso de falha de verificação <br>
2e1.1. Caso não tenha sido, o sistema deve soar um aviso de acesso negado 
</td>
  </tr>
</table>

### UC-03 Selecionar andar VIP
<table>
  <tr>
    <td width="200">
        Identificação
    </td>
     <td width="800" >
        UC-03 Selecionar andar VIP
    </td>
  </tr>
<tr>
    <td width="200">
        Função
    </td>
     <td width="800">
        Selecionar o andar VIP para qual o elevador irá
    </td>
  </tr>
<tr>
    <td width="200">
        Atores
    </td>
     <td width="800" >
        Usuário
    </td>
  </tr>
<tr>
    <td width="200">
        Pré-condição
    </td>
     <td width="800">
Não há
    </td>
  </tr>
<tr>
    <td width="200">
        Pós-condição
    </td>
     <td width="800" >
        O elevador irá em direção ao andar VIP selecionado
    </td>
</tr>
<tr>
    <td width="200" style="color:'blue'">
         Fluxo Principal
    </td>
    <td width="800">
1. O usuário irá selecionar um andar VIP através da botoeira externa.
<br>
2. O sistema irá solicitar autenticação VIP.
<br>
3. Após autenticado o elevador fechará as portas.
<br>
4. O elevador irá em direção ao andar solicitado.
<br>
5. Quando chegar, o elevador irá abrir as portas.
<br>
   </td>
</tr>
<tr>
   <td width="200">
        Fluxo alternativo
   </td>
   <td width="800" >
       Não há
   </td>
</tr>
<tr>
    <td width="200">
        Fluxo de exceção
    </td>
     <td width="800" >
1e1.1. Em caso de emergência ou incêndio, o elevador não irá responder a nenhum comando feito por usuário até que o problema se resolva <br>
3e1.1. Caso a autenticação falhe, o elevador não fará nada e irá aguardar o próximo comando <br> 
4e1.1. Em caso de incêndio, o elevador irá em direção ao térreo e abrirá as portas <br>
4e2.1. Em caso de emergência, o elevador irá em direção ao andar mais próximo <br>
4e2.2. O elevador abrirá as portas e ficará aberto até que todas as pessoas saiam dele <br>
4e2.3. O elevador ficará com as portas fechadas até que o problema se resolva 

</td>
  </tr>
</table>

### UC-04 Autenticação
<table>
  <tr>
    <td width="200">
        Identificação
    </td>
     <td width="800" >
        UC-02 Autenticação
    </td>
  </tr>
<tr>
    <td width="200">
        Função
    </td>
     <td width="800">
        Autenticar usuários de controle e usuário master
    </td>
  </tr>
<tr>
    <td width="200">
        Atores
    </td>
     <td width="800" >
        Usuário de controle e usuário Master
    </td>
  </tr>
<tr>
    <td width="200">
        Pré-condição
    </td>
     <td width="800">
O usuário deve estar cadastrado no sistema
    </td>
  </tr>
<tr>
    <td width="200">
        Pós-condição
    </td>
     <td width="800" >
        O usuário será autenticado como usuário controle/Master
    </td>
</tr>
<tr>
    <td width="200" style="color:'blue'">
         Fluxo Principal
    </td>
    <td width="800">
1. O usuário deverá entrar com o seu username e senha
   </td>
</tr>
<tr>
   <td width="200">
        Fluxo alternativo
   </td>
   <td width="800" >
       Não há
   </td>
</tr>
<tr>
    <td width="200">
        Fluxo de exceção
    </td>
     <td width="800" >
1e1.1. Caso o usuário não tenha sido cadastrado no sistema, será exibido um erro do tipo NotFound <br>
1e2.1. Caso o username ou senha não respeitem as expressões regulares, será lançado um erro de credenciais inválidas
</td>
  </tr>
</table>

### UC-05 Definir limite de carga
<table>
  <tr>
    <td width="200">
        Identificação
    </td>
     <td width="800" >
        UC-05 Definir limite de carga
    </td>
  </tr>
<tr>
    <td width="200">
        Função
    </td>
     <td width="800">
        Definir um limite de carga para os elevadores
    </td>
  </tr>
<tr>
    <td width="200">
        Atores
    </td>
     <td width="800" >
        Usuário de controle
    </td>
  </tr>
<tr>
    <td width="200">
        Pré-condição
    </td>
     <td width="800">
Deve haver ao menos um elevador registrado
    </td>
  </tr>
<tr>
    <td width="200">
        Pós-condição
    </td>
     <td width="800" >
        Haverá um novo limite de carga
    </td>
</tr>
<tr>
    <td width="200" style="color:'blue'">
         Fluxo Principal
    </td>
    <td width="800">
1. O usuário de controle deve selecionar uma unidade e acessar a janela de definição de limite de carga de elevadores <br>
2. O usuário de controle irá definir um valor que será o novo limite <br>
3. O usuário de controle irá selecionar todos os elevadores que irão receber esse limite dentro de uma unidade específica <br>
4. O usuário de controle irá concluir o processo e o valor será atualizado 
   </td>
</tr>
<tr>
   <td width="200">
        Fluxo alternativo
   </td>
   <td width="800" >
       Não há
   </td>
</tr>
<tr>
    <td width="200">
        Fluxo de exceção
    </td>
     <td width="800" >
1e1.1. Caso nenhum elevador tenha sido registrado naquela unidade, essa janela não estará disponível
</td>
  </tr>
</table>

### UC-06 Definir quantos andares existem em uma unidade
<table>
  <tr>
    <td width="200">
        Identificação
    </td>
     <td width="800" >
        UC-06 Definir quantos andares existem em uma unidade
    </td>
  </tr>
<tr>
    <td width="200">
        Função
    </td>
     <td width="800">
        Definir quantos andares existem em uma unidade
    </td>
  </tr>
<tr>
    <td width="200">
        Atores
    </td>
     <td width="800" >
        Usuário de controle
    </td>
  </tr>
<tr>
    <td width="200">
        Pré-condição
    </td>
     <td width="800">
Não há
    </td>
  </tr>
<tr>
    <td width="200">
        Pós-condição
    </td>
     <td width="800" >
        Haverá uma nova quantidade de andares
    </td>
</tr>
<tr>
    <td width="200" style="color:'blue'">
         Fluxo Principal
    </td>
    <td width="800">
1. O usuário de controle deve selecionar uma unidade e acessar a janela de definição de andares <br>
2. O usuário de controle irá definir a quantidade de andares que a unidade tem <br>
3. O usuário de controle irá concluir o processo e o valor será atualizado 
   </td>
</tr>
<tr>
   <td width="200">
        Fluxo alternativo
   </td>
   <td width="800" >
       Não há
   </td>
</tr>
<tr>
    <td width="200">
        Fluxo de exceção
    </td>
     <td width="800" >
Não há
</td>
  </tr>
</table>


### UC-07 Definir quantos andares cada elevador pode acessar
<table>
  <tr>
    <td width="200">
        Identificação
    </td>
     <td width="800" >
        UC-07 Definir quantos andares cada elevador pode acessar
    </td>
  </tr>
<tr>
    <td width="200">
        Função
    </td>
     <td width="800">
        Definir quantos andares cada elevador pode acessar
    </td>
  </tr>
<tr>
    <td width="200">
        Atores
    </td>
     <td width="800" >
        Usuário de controle
    </td>
  </tr>
<tr>
    <td width="200">
        Pré-condição
    </td>
     <td width="800">
Não há
    </td>
  </tr>
<tr>
    <td width="200">
        Pós-condição
    </td>
     <td width="800" >
        Não há
    </td>
</tr>
<tr>
    <td width="200" style="color:'blue'">
         Fluxo Principal
    </td>
    <td width="800">
1. O usuário de controle deve selecionar uma unidade e acessar a janela de definição de andares <br>
2. O usuário de controle irá selecionar um intervalo de andares e irá associar com um elevador <br>
3. O usuário de controle irá concluir o processo e o valor será atualizado 
   </td>
</tr>
<tr>
   <td width="200">
        Fluxo alternativo
   </td>
   <td width="800" >
       Não há
   </td>
</tr>
<tr>
    <td width="200">
        Fluxo de exceção
    </td>
     <td width="800" >
1e1.1. Caso a quantidade de elevadores seja zero, essa opção estará indiponível
</td>
  </tr>
</table>

### UC-08 Definir andares VIP
<table>
  <tr>
    <td width="200">
        Identificação
    </td>
     <td width="800" >
        UC-08 Definir andares VIP
    </td>
  </tr>
<tr>
    <td width="200">
        Função
    </td>
     <td width="800">
         Definir andares VIP
    </td>
  </tr>
<tr>
    <td width="200">
        Atores
    </td>
     <td width="800" >
        Usuário de controle
    </td>
  </tr>
<tr>
    <td width="200">
        Pré-condição
    </td>
     <td width="800">
Não há
    </td>
  </tr>
<tr>
    <td width="200">
        Pós-condição
    </td>
     <td width="800" >
        O andar passará a ser classificado como VIP
    </td>
</tr>
<tr>
    <td width="200" style="color:'blue'">
         Fluxo Principal
    </td>
    <td width="800">
1. O usuário de controle deve selecionar uma unidade e acessar a janela de definição de andares <br>
2. O usuário de controle irá selecionar um intervalo de andares e irá atribuir a classificação VIP a eles <br>
3. O usuário de controle irá concluir o processo e os andares serão atualizados
   </td>
</tr>
<tr>
   <td width="200">
        Fluxo alternativo
   </td>
   <td width="800" >
       Não há
   </td>
</tr>
<tr>
    <td width="200">
        Fluxo de exceção
    </td>
     <td width="800" >
Não há
</td>
  </tr>
</table>

### UC-09 Definir som de aviso
<table>
  <tr>
    <td width="200">
        Identificação
    </td>
     <td width="800" >
        UC-09 Definir som de aviso
    </td>
  </tr>
<tr>
    <td width="200">
        Função
    </td>
     <td width="800">
         Definir som de aviso
    </td>
  </tr>
<tr>
    <td width="200">
        Atores
    </td>
     <td width="800" >
        Usuário de controle
    </td>
  </tr>
<tr>
    <td width="200">
        Pré-condição
    </td>
     <td width="800">
Não há
    </td>
  </tr>
<tr>
    <td width="200">
        Pós-condição
    </td>
     <td width="800" >
        haverá um novo som de aviso
    </td>
</tr>
<tr>
    <td width="200" style="color:'blue'">
         Fluxo Principal
    </td>
    <td width="800">
1. O usuário de controle deve selecionar uma unidade e acessar a janela de definição de sons de aviso <br>
2. O usuário de controle poderá escolher atribuir um som para casos de incêndio, casos de emergência e sobrepeso nos elevadores <br>
3. O usuário de controle irá concluir o processo e os sons serão atualizados
   </td>
</tr>
<tr>
   <td width="200">
        Fluxo alternativo
   </td>
   <td width="800" >
       Não há
   </td>
</tr>
<tr>
    <td width="200">
        Fluxo de exceção
    </td>
     <td width="800" >
Não há
</td>
  </tr>
</table>

### UC-10 Gerenciar usuários de controle
<table>
  <tr>
    <td width="200">
        Identificação
    </td>
     <td width="800" >
        UC-10 Gerenciar usuários de controle
    </td>
  </tr>
<tr>
    <td width="200">
        Função
    </td>
     <td width="800">
         Gerenciar usuários de controle
    </td>
  </tr>
<tr>
    <td width="200">
        Atores
    </td>
     <td width="800" >
        Usuário Master
    </td>
  </tr>
<tr>
    <td width="200">
        Pré-condição
    </td>
     <td width="800">
Não há
    </td>
  </tr>
<tr>
    <td width="200">
        Pós-condição
    </td>
     <td width="800" >
        Não há
    </td>
</tr>
<tr>
    <td width="200" style="color:'blue'">
         Fluxo Principal
    </td>
    <td width="800">
1. O usuário Master poderá acessar qualquer usuário de controle <br>
2. Ao acessar um usuário de controle, o usuário Master poderá monitorar as ultimas mudanças realizadas por aquele usuário, além de poder deixar sugestões e ordens para aquele usuário específico.
   </td>
</tr>
<tr>
   <td width="200">
        Fluxo alternativo
   </td>
   <td width="800" >
       Não há
   </td>
</tr>
<tr>
    <td width="200">
        Fluxo de exceção
    </td>
     <td width="800" >
Não há
</td>
  </tr>
</table>