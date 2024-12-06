# VR Fobia

## Breve Descrição

A principal função desse programa é criar uma experiência de realidade virtual responsiva que, por meio de biofeedback, adapta dinamicamente o ambiente virtual.

A partir de um sensor de batimento cardíaco conectado a uma placa de Arduino, o programa realiza o monitoramento contínuo dos batimentos do usuário. Cada uma das quatro cenas de fobias (acrofobia, nictofobia, talassofobia e claustrofobia) possui uma responsividade única, ativada quando o batimento cardíaco ultrapassa 100 bpm, permitindo que o ambiente virtual seja ajustado em tempo real com base nas respostas fisiológicas do usuário.

O programa é uma prova de conceito que tem como público-alvo pessoas com fobias específicas (Acrofobia, Nictofobia, Talassofobia e/ou Claustrofobia), estudantes de psicologia, estudantes de neurociência e profissionais na área de saúde mental. Embora esteja funcional, ele ainda está em desenvolvimento e pode ser aprimorado em termos de personalização, expansão das cenas e integração com diferentes dispositivos de biofeedback. Não se trata de uma ferramenta utilitária totalmente acabada, mas de uma plataforma experimental para testar e explorar a viabilidade dessa abordagem.

## Visão do Projeto

### Cenário Positivo 1
Joana, uma estudante de psicologia, decide explorar o programa de realidade virtual para entender melhor como diferentes ambientes podem afetar as reações emocionais de uma pessoa. Ela escolhe a cena de nictofobia, onde é colocada em uma floresta escura com sons misteriosos ao redor. A falta de visibilidade e os ruídos incomodam rapidamente, e seu batimento cardíaco começa a subir. Quando ultrapassa 100 bpm, o programa aumenta a intensidade, fazendo a escuridão parecer ainda mais densa e os sons mais intensos. Surpresa, Joana sente o aumento da ansiedade, mas, em vez de desistir, decide continuar explorando. Ela percebe que, ao manter o foco na respiração, consegue gerenciar a situação e controlar seu corpo, experimentando uma sensação de realização.

### Cenário Positivo 2
Lucas, um estudante de neurociência, tem o objetivo de entender como diferentes estímulos imersivos afetam o sistema nervoso. Ao acessar o programa de realidade virtual, ele escolhe a cena de claustrofobia, onde é colocado em um pequeno quarto que possui uma cabine acústica ainda menor. À medida que começa a explorar o ambiente, Lucas nota que seu batimento cardíaco começa a subir. Quando ele atinge 100 bpm, o sistema o joga para dentro da cabine e a tranca, intensificando a sensação de confinamento. Surpreendido pela reação do sistema, Lucas se concentra em controlar sua respiração, mantendo a calma e decidindo não deixar seus batimentos ultrapassarem o limite. Ao conseguir manter sua frequência cardíaca sob controle, ele se sente mais confiante e continua a explorar a cena, observando a reação do ambiente sem se sentir sobrecarregado.

### Cenário Negativo 1
Fernanda, uma profissional da área de saúde mental, decide testar o programa para entender sua aplicabilidade no estudo do medo. Ela escolhe a cena de talassofobia, em que é colocada no fundo do mar. Conforme se movimenta na cena, o medo de estar em águas profundas começa a aumentar. Quando o sistema detecta que o batimento cardíaco de Fernanda ultrapassa 100 bpm, o cenário se torna mais hostil, com a adição de um tubarão gigante. A sensação de pânico de Fernanda aumenta rapidamente, e ela se assusta tanto com a intensificação do ambiente que decide interromper a experiência, retirando o headset imediatamente. Embora tenha ficado com medo, ela reconhece que o programa pode ser útil para outros fins, mas opta por não continuar a experiência naquele momento.

### Cenário Negativo 2
Rodrigo possui acrofobia e decide testar a cena dessa fobia, onde ele é colocado no topo de um prédio alto no meio de uma cidade movimentada. O objetivo é atravessar para outro prédio de mesma altura, por uma estreita tábua de madeira. Ao dar seus primeiros passos sobre a tábua, seu batimento cardíaco começa a aumentar rapidamente. Quando ultrapassa 100 bpm, o programa remove a tábua de madeira, deixando Rodrigo em queda livre entre os dois prédios. Surpreendido pela resposta do sistema, Rodrigo não consegue gerenciar sua ansiedade. Ele tenta voltar a outra cena para retomar o controle, mas sente-se tão afetado pela experiência que não consegue superar o medo e decide não testar mais o programa naquele dia. Rodrigo, embora interessado, sente que a intensidade do cenário foi além do que ele estava preparado para lidar.

## Documentação Técnica do Projeto

### Requisitos funcionais

* O sistema deve ser capaz de capturar os dados de frequência cardíaca do usuário através de um sensor conectado a uma placa Arduino.
* O ambiente virtual deve reagir dinamicamente com base nos batimentos cardíacos, ajustando-se quando a frequência ultrapassa 100 bpm.
* O software deve conter ao menos quatro cenas virtuais diferentes que representam fobias específicas: Acrofobia, Nictofobia, Talassofobia e Claustrofobia.

### Requisitos não-funcionais

* O software deve ser capaz de realizar as alterações no ambiente virtual sem atrasos perceptíveis ao usuário, garantindo uma taxa de atualização mínima de 60 quadros por segundo (fps).
* O sistema deve permitir a inclusão de novas fobias sem comprometer a estabilidade.
* O sistema deve ser fácil de usar tanto para profissionais quanto para usuários com fobias, fornecendo uma experiência de usuário agradável e intuitiva.

### Modelo de arquitetura

O sistema é dividido em três camadas principais:

1. **Camada de Entrada (Hardware):**

* Sensor de batimento cardíaco: Coleta os dados de frequência cardíaca do usuário.
* Arduino: Recebe os dados do sensor, processa e envia os valores via porta serial para o computador.

2. **Camada de Processamento (Lógica de Biofeedback):**

* Recebe os dados da placa Arduino.
* Analisa se o batimento cardíaco ultrapassa o limite de 100 bpm.
* Quando o limite é excedido, ativa alterações nas variáveis das cenas.

3. **Camada de Apresentação (Ambiente Virtual):**

* Renderiza as cenas de fobias (acrofobia, nictofobia, talassofobia e claustrofobia) em um ambiente de realidade virtual.
* As mudanças nas cenas são feitas em tempo real com base nos dados de biofeedback, criando uma experiência responsiva e imersiva.

### Modelo funcional do software

1. O sensor de batimento cardíaco coleta dados do usuário em tempo real.
2. O Arduino processa e transmite esses dados para o software.
3. O software recebe os dados e verifica se a frequência cardíaca ultrapassa 100 bpm.
4. Se o limite for atingido, o software aciona as mudanças no ambiente virtual de acordo com a cena em exibição.
5. As alterações na cena são renderizadas em tempo real, ajustando-se com base nas respostas fisiológicas.
6. O ciclo de monitoramento e ajuste se repete até que a sessão seja encerrada.

### Sobre o código

Linguagem e técnicas utilizadas: O software foi desenvolvido utilizando Unity (para criação e gerenciamento do ambiente virtual) em combinação com C# (para a lógica de manipulação do ambiente e integração com o hardware). A interface entre o Arduino e o Unity foi feita utilizando SerialPort para comunicação via porta serial.

Diretivas de Compilação: A compilação do código foi configurada exclusivamente para plataformas VR (Meta, HTC Vive, etc.), com otimizações específicas, como o uso de XR Plugin Management.

## Manual de Utilização para Usuários Contemplados

### Guia de instruções

**Para clonar e executar o projeto:**

* Passo 1: Instale o Unity Hub (se ainda não estiver instalado) e a versão do Unity usada no projeto (verifique o arquivo README do repositório para saber a versão correta).
* Passo 2: Acesse o repositório do projeto no GitHub.
* Passo 3: Copie o link de clonagem HTTPS ou SSH do repositório.
* Passo 4: Abra o Git Bash (ou um terminal de sua preferência) e navegue até a pasta onde deseja clonar o projeto.
* Passo 5: No terminal, execute o comando git clone <URL do repositório>.
* Passo 6: Após o clone ser concluído, abra o Unity Hub e clique em “Add” para adicionar o projeto clonado.
* Passo 7: Navegue até a pasta do projeto clonado e selecione-a. O projeto será carregado no Unity.
* Passo 8: Certifique-se de que todos os pacotes necessários estão instalados (como o XR Plugin Management). O Unity pode solicitar a instalação de dependências adicionais; aceite essas solicitações.
* Passo 9: Clique em "Play" no editor do Unity para iniciar o projeto e testar as cenas de realidade virtual.

> Alternativa:

* Caso prefira, é possível baixar o projeto como um arquivo .zip diretamente do GitHub, descompactá-lo e seguir os passos a partir do Passo 6.

> Melhor opção:

* Clonar o repositório via Git garante que você tenha acesso às atualizações mais recentes e facilita o controle de versões.

**Para configurar o equipamento de realidade virtual, faça:**

* Passo 1: Conecte o dispositivo de VR (por exemplo, Oculus Rift, HTC Vive) ao seu computador.
* Passo 2: Verifique se os drivers e softwares necessários estão instalados.
* Passo 3: No Unity, verifique se o XR Plugin Management está ativado. Vá até o menu Edit > Project Settings > XR Plugin Management e ative o suporte para o seu dispositivo VR.
* Passo 4: Com o dispositivo conectado e o projeto carregado no Unity, clique em "Play" para iniciar a simulação de VR.

> Melhor opção:

* Utilizar o dispositivo VR configurado corretamente proporcionará uma experiência completa e imersiva, especialmente para os testes de biofeedback.

**Para conectar e configurar o sensor de batimentos cardíacos com a placa Arduino, faça:**

* Passo 1: Conecte o sensor de batimentos cardíacos e oxímetro (modelo MAX30102) ao Arduino (modelo Uno R3) e conecte a placa ao computador via cabo USB.
* Passo 2: Abra o Arduino IDE e carregue o código necessário para capturar os batimentos cardíacos e enviar os dados para o Unity. Esse código pode ser encontrado no repositório do projeto.
* Passo 3: No Unity, certifique-se de que o script que recebe os dados do Arduino está funcionando corretamente.
* Passo 5: Após garantir que o sensor está capturando os batimentos corretamente, inicie a simulação no Unity clicando em "Play".

> Alternativa:

* Se você estiver usando um sensor diferente, será necessário ajustar o código do Arduino e o script no Unity para que os dados do novo sensor sejam interpretados corretamente.

> Melhor opção:

* Teste o sensor e a placa Arduino em uma aplicação simples antes de rodar o projeto no Unity, para evitar problemas de conexão durante a execução do programa.

### Exceções ou Potenciais Problemas:

**Caso o Unity não consiga carregar o projeto ou trava ao abrir, faça:**

* Passo 1: Verifique se você está utilizando a versão correta do Unity. A versão usada para o desenvolvimento do projeto está especificada no arquivo README do repositório GitHub.
* Passo 2: Se o projeto foi clonado recentemente, verifique se todos os pacotes e dependências estão instalados corretamente no Unity (o sistema pode pedir para instalar pacotes adicionais).
* Passo 3: Tente reabrir o Unity e o projeto ou reiniciar o computador. Caso o problema persista, pode ser necessário reinstalar o Unity ou verificar a compatibilidade dos pacotes.

**Caso o sensor não esteja capturando os dados corretamente, faça:"**

* Passo 1: Verifique a conexão do sensor ao Arduino e ao computador.
* Passo 2: Teste o sensor diretamente no Arduino IDE (sem o Unity) para verificar se os dados de batimento cardíaco estão sendo lidos corretamente.
* Passo 3: Se os dados estiverem corretos no Arduino, verifique o script no Unity que está recebendo esses dados e certifique-se de que a porta serial está configurada corretamente.

**Caso o projeto trave ou apresente baixa performance, faça:**

* Passo 1: Reduza a qualidade gráfica no Unity, ajustando as configurações de renderização nas opções de Edit > Project Settings > Quality.
* Passo 2: Feche outros programas e processos que estejam consumindo recursos do sistema.