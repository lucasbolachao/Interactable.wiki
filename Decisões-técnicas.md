## Introdução

Durante o desenvolvimento do Interactable, foram tomadas decisões técnicas considerando fatores como acessibilidade, desempenho, facilidade de desenvolvimento, manutenção, distribuição e adequação às necessidades do público-alvo.

As principais decisões são registradas nesta documentação com o objetivo de apresentar suas justificativas e os impactos sobre a estrutura e o funcionamento da aplicação.

## DT01 — Utilização da engine Godot

A Godot foi escolhida como engine de desenvolvimento por ser gratuita, de código aberto e possuir recursos adequados para a criação de jogos bidimensionais. Seu sistema de cenas e nós permite organizar os componentes da aplicação de maneira modular, além de disponibilizar ferramentas nativas para física, colisões, animações, partículas e interfaces gráficas.

A ausência de custos de licenciamento da engine também contribui para a viabilidade do projeto acadêmico e sua futura distribuição para outras instituições.

## DT02 — Utilização da linguagem GDScript

O GDScript foi escolhido como linguagem de programação por possuir integração nativa com a Godot, sintaxe simplificada e recursos voltados ao desenvolvimento de jogos.

Sua utilização facilita a implementação das regras de interação, manipulação dos objetos, gerenciamento de eventos e comunicação entre os componentes da aplicação.

## DT03 — Adoção do gênero sandbox 2D

A escolha do gênero sandbox bidimensional foi motivada pela necessidade de oferecer uma experiência de exploração livre, sem objetivos obrigatórios, limites de tempo ou penalidades.

Essa abordagem permite que os jogadores experimentem diferentes combinações de objetos, observem relações de causa e efeito e desenvolvam suas próprias descobertas, respeitando o ritmo individual de aprendizagem.

## DT04 — Utilização de cenas herdadas

Os objetos interativos foram desenvolvidos utilizando uma cena base compartilhada, denominada InteractableObject.

Essa decisão permite reutilizar componentes e comportamentos comuns, como movimentação, colisões, arraste e efeitos visuais. As características individuais são configuradas nas cenas específicas de cada objeto, reduzindo a duplicação de código e facilitando a expansão do jogo.

## DT05 — Centralização das regras de interação

As regras de interação entre os objetos foram concentradas no script base dos objetos interativos, permitindo identificar os tipos envolvidos em uma colisão e executar os comportamentos correspondentes.

Essa abordagem facilita a manutenção das regras existentes e contribui para que as interações funcionem independentemente da ordem em que os objetos são adicionados à arena.

Entretanto, o crescimento da quantidade de objetos poderá exigir uma futura reorganização dessas regras em componentes especializados, evitando o aumento excessivo da complexidade do script principal.

## DT06 — Interface orientada à acessibilidade

A interface foi desenvolvida priorizando imagens, ícones e elementos visuais em substituição a menus predominantemente textuais.

Essa decisão considera que parte do público-alvo apresenta dificuldades de leitura. Dessa forma, foram utilizados botões com representações visuais dos objetos, controles simplificados e um tutorial com ilustrações dos botões do mouse.

## DT07 — Utilização de respostas visuais

Foram implementadas animações e sistemas de partículas para representar acontecimentos como combustão, destruição, corte, atração magnética e contato com a água.

Esses recursos permitem que o jogador identifique visualmente as consequências de suas ações, contribuindo para a compreensão das relações de causa e efeito e para uma experiência mais interativa.

## DT08 — Funcionamento local e offline

Optou-se pelo desenvolvimento de uma aplicação independente, sem necessidade de servidores externos, bancos de dados ou conexão com a internet.

Essa decisão reduz a complexidade da infraestrutura, elimina a necessidade de autenticação dos jogadores e facilita a utilização do jogo em ambientes educacionais com diferentes condições de conectividade.

## DT09 — Versionamento com Git e GitHub

O Git foi adotado como sistema de controle de versão, enquanto o GitHub é utilizado para armazenamento, documentação e distribuição da aplicação.

Foram estabelecidos dois repositórios distintos: um privado, destinado ao armazenamento do código-fonte e dos arquivos de desenvolvimento, e outro público, destinado à apresentação do projeto e à distribuição das versões executáveis.

Essa separação permite disponibilizar o jogo gratuitamente aos usuários sem expor publicamente seu código-fonte.

## DT10 — Distribuição por meio de versões executáveis

O jogo é distribuído por meio de arquivos executáveis para Windows de 64 bits, disponibilizados através do GitHub Releases.

Essa estratégia simplifica a instalação e permite que os usuários executem a aplicação sem precisar instalar a Godot ou possuir conhecimentos técnicos de programação.

O versionamento das releases também permite acompanhar a evolução do projeto e manter um histórico das funcionalidades, melhorias e correções implementadas.