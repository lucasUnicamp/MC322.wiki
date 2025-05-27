### **Movimentação do Robô**<br/>
Em razão da implementação de sensores, houve uma pequena mudança na movimentação do Robô Genérico. Agora, dado um `deltaX` e um `deltaY`, o robô irá sempre tentar percorrer todo o `deltaX` primeiro e depois o `deltaY`, parando de se mover:
- caso chegue ao seu destino.
- caso colida com algum obstáculo.
- caso chegue em um dos limites do ambiente.

Nota-se que agora o robô genérico faz os cheques de viabilidade de movimento *durante* essa movimentação. Ademais, o Robô Aéreo e seus filhos não conseguem mais se mover caso não tenham um sensor de obstáculo.

### **Tipos de Robô**<br/>
Novamente em razão dos sensores, um dos robôs foi mudado:
- *Robô Aéreo Satélite*
    - pode ser carregado com uma carga que o permite ser lançado verticalmente. Se tiver carga suficiente, entra em órbita e pode se movimentar como um robô aéreo normalmente nessa região.

Os outros tipos de robôs permanecem inalterados.

### **Ambiente**<br/>
O Ambiente agora conta com um novo atributo, a *Temperatura*, para que possamos monitorá-la com um sensor. Um ponto aleatório é escolhido e lhe é atribuído uma temperatura, também aleatória, a partir da qual todas as posições em seu arredor serão progressivamente menores, seguindo uma [Função Gaussiana](https://en.wikipedia.org/wiki/Gaussian_function#Two-dimensional_Gaussian_function).

### **Tipos de Sensores**<br/>
Os 2 tipos de sensores que criamos são:
- *Sensor de Obstáculo*
    - consegue checar se determinada posição dentro de seu alcance é um obstáculo ou não.
    - consegue avaliar se há obstáculos impedindo a movimentação do robô até certo ponto antes mesmo dele se movimentar.
- *Sensor de Temperatura*
    - consegue checar a temperatura de um ponto específico dentro de seu alcance.
    - exibe a maior temperatura, junto de suas coordenadas, dentro do alcance.

 Assim, um robô que tenha o sensor de obstáculo testa se há caminhos livres antes de se movimentar, tal como um robô do Lab02, ao invés de mover-se até bater em algo.

### **Menu Interativo**<br/>
[[https://github.com/lucasUnicamp/MC322/blob/main/assets/artePromocional.png|alt:Arte promocional do Menu Interativo]]
 
 O Menu Interativo criado é bastante simples, recebendo apenas entradas de valores inteiros[^1] que agem como opções do menu. O programa inicia-se nesse menu, a partir do qual o usuário poderá escolher um dos robôs para controlar digitando seu número específico. Isso exibirá o submenu do robô, que listará as ações específicas desse. Ao escolher uma, basta digitar os parâmetros que serão pedidos para que o robô realize a ação desejada.<br/>

 É possível realizar quantas ações quiser e também voltar ao menu principal para trocar de robô, imprimir o ambiente ou encerrar o programa.

### **Diagrama de Classes**<br/>
[[https://github.com/lucasUnicamp/MC322/blob/main/assets/diagramaLab03.png|alt:Diagrama de Classes Lab03]]

Seguindo o que foi explicado em aula, o diagrama foi construido com foco em relacionar as classes e apresentar seus principais métodos. Nota-se a relação de herança entre os diferentes tipos de robôs e também a de composição entre o sensor e o robô, uma vez que aquele só existe dentro deste.