## Visão geral

O Interactable utiliza uma arquitetura modular, orientada a objetos e baseada no sistema de cenas e nós da engine Godot. Essa arquitetura permite organizar os diferentes componentes do jogo de maneira independente, facilitando a manutenção, a reutilização de código e a implementação de novas funcionalidades.

A aplicação é executada localmente, sem a necessidade de comunicação com servidores externos ou bancos de dados. Todo o processamento das interações, movimentações, colisões e efeitos visuais ocorre no próprio dispositivo do usuário.

## Organização dos componentes

O sistema é dividido em quatro componentes principais: gerenciamento do jogo, objetos interativos, interface do usuário e efeitos visuais.

O gerenciamento do jogo é realizado pela cena principal, responsável pela organização da arena, criação e remoção dos objetos, gerenciamento dos controles do usuário e controle do estado de execução da aplicação.

Os objetos interativos são desenvolvidos a partir de uma cena base compartilhada, utilizando os conceitos de herança e reutilização de código. Essa estrutura permite que diferentes objetos compartilhem comportamentos fundamentais, como movimentação, colisão e arraste, enquanto possuem características e interações específicas.

A interface do usuário é responsável pela apresentação dos objetos disponíveis, controles de pausa, limpeza da arena e acesso ao tutorial. Sua organização prioriza elementos visuais, considerando as necessidades de acessibilidade do público-alvo.

Os efeitos visuais são responsáveis por fornecer respostas às ações realizadas pelo jogador, utilizando animações, partículas e alterações nas características visuais dos objetos.

## Comunicação entre componentes

A comunicação entre os componentes ocorre por meio de sinais, chamadas de métodos, detecção de colisões e referências entre nós da Godot. As regras de interação são concentradas no script base dos objetos interativos, permitindo que os comportamentos sejam executados de acordo com os tipos de objetos envolvidos.

## Escalabilidade e manutenção

A arquitetura adotada facilita a inclusão de novos objetos, interações e efeitos visuais sem a necessidade de reconstruir os componentes existentes. A separação de responsabilidades também contribui para a identificação de erros, realização de testes e manutenção do código-fonte.