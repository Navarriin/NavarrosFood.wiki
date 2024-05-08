## Menu Restaurant

Este projeto visa desenvolver um aplicativo de cardápio completo, oferecendo uma interface intuitiva que apresenta todas as opções de comidas, bebidas e seus respectivos preços.   
Os clientes terão a liberdade de escolher seus itens preferidos e adicioná-los ao seu pedido personalizado. A seção "Seu Pedido" funcionará como um espaço centralizado para visualização, exibindo todos os itens selecionados juntamente com o total acumulado. Dentro desta aba, os usuários poderão facilmente adicionar novos itens, remover aqueles que não desejam mais e até mesmo incluir observações específicas, como solicitações de personalização. 

### Principais Funcionalidades:

- Interface com todas as comidas, bebidas e seus valores.
- Capacidade de adicionar itens ao pedido.
- Aba "Seu Pedido" para visualizar itens adicionados e a soma de seus valores.
- Capacidade de adicionar descrições personalizadas aos itens do pedido.
- Capacidade de adicionar mais itens ou remover itens do pedido.
- Botão "Solicitar Pedido" para enviar o pedido para a cozinha.
 
---

## Objetivos do Projeto

Você deve estar se perguntando qual é o propósito deste projeto e como ele poderia beneficiá-lo.   
Este projeto surge da necessidade de oferecer aos clientes uma experiência mais autônoma e conveniente. Ao utilizar o aplicativo de cardápio, os clientes não precisarão mais depender exclusivamente dos garçons para realizar novos pedidos sempre que desejarem. Isso não apenas proporciona mais liberdade e controle aos clientes, mas também pode reduzir os custos operacionais do restaurante, uma vez que a necessidade de um grande número de garçons pode ser significativamente reduzida.   
Assim, o projeto busca otimizar a eficiência e a satisfação do cliente, ao mesmo tempo em que oferece benefícios tangíveis para o restaurante.

### Detalhamento de alguns objetivos

- Benefícios para o Cliente: 
   - Uma experiência de pedido mais rápida e conveniente. 
   - A capacidade de personalizar pedidos de acordo com suas preferências individuais.
   - A oportunidade de explorar todo o cardápio sem pressa. 
- Melhoria da Eficiência Operacional: 
   - Redução de custos com pessoal.
   - Otimização do fluxo de pedidos.
   - Redução de erros de comunicação.
   - Permite que a equipe da cozinha se prepare melhor para atender à demanda.
- Fidelização de Clientes: 
   - Proporciona uma experiência mais personalizada, memorável e agradável. 

---

## Funcionamento
Para facilitar a compreensão do processo, vamos visualizar como as interações serão conduzidas:

- Cliente: O cliente se comunicará exclusivamente com o caixa.
- Caixa: Será o intermediário principal, encarregado de se comunicar tanto com a cozinha quanto com o garçom.   
Essa abordagem simplifica a dinâmica e clarifica os papéis de cada participante no processo de atendimento ao cliente.

#### Visualização do Funcionamento

``` mermaid
classDiagram
    class Cliente {
        solicitarPedido()
        chamarGarçom()
    }
    class Caixa {
        receberPedido()
        chamarGarçom()
        encaminharPedidoParaCozinha()
    }
    class Cozinha {
        receberPedido()
        pedidoFinalizado()
    }
    class Garcom {
        entregarPedido()
        locomoverParaMesa()
    }
    Cliente --> Caixa: solicitarPedido, chamarGarçom
    Caixa --> Garcom: chamarGarçom
    Caixa --> Cozinha: encaminharPedidoParaCozinha
    Cozinha --> Caixa: pedidoFinalizado
    Caixa --> Garcom: pedidoFinalizado
    Garcom --> Cliente: entregaPedido, atendeChamada
```
---
## Linguagens e Frameworks

Para o desenvolvimento deste projeto, optei por utilizar Java com Spring para o back-end, Angular para o front-end, Docker para a virtualização de contêineres e PostgreSQL como banco de dados. Além de refletir minha familiaridade e afinidade com essas tecnologias, essa escolha considera a sinergia excepcional que elas oferecem em conjunto. O Java com Spring proporciona uma base robusta e confiável para a lógica de negócios, enquanto o Angular oferece uma experiência de usuário dinâmica e responsiva.   
 O Docker simplifica a implantação e o gerenciamento de aplicativos por meio de contêineres isolados, garantindo consistência entre ambientes de desenvolvimento, teste e produção. Por fim, o PostgreSQL, conhecido por sua confiabilidade e desempenho, atende às necessidades de armazenamento de dados do projeto. Combinadas, essas tecnologias fornecem uma solução poderosa e eficiente para atender aos requisitos do projeto de forma eficaz e escalável.

---
## Arquitetura

Optei por adotar a arquitetura MVC (Model-View-Controller) para este projeto, pois acredito que suas características se alinham de forma ideal com o que eu preciso. A divisão clara de responsabilidades entre Modelo, Visão e Controlador oferece uma estrutura organizada e flexível, que promove a escalabilidade e a manutenibilidade do código. Além disso, a separação de preocupações proporcionada pelo MVC facilita a implementação de testes automatizados robustos, garantindo a qualidade do software. Considerando minha experiência prévia com essa arquitetura e as demandas deste projeto, sei que o uso do MVC será uma ótima escolha para alcançar meu objetivo.

#### Algumas de suas vantagens
- Separação de Preocupações: Uma das maiores vantagens do MVC é a clara separação de responsabilidades entre os componentes Model, View e Controller. Isso facilita a manutenção do código, melhora a legibilidade e permite que diferentes partes da aplicação evoluam independentemente umas das outras.
- Reutilização de Componentes: Com a divisão clara entre Model, View e Controller, é mais fácil reutilizar cada componente em diferentes partes da aplicação ou mesmo em diferentes projetos.
- Facilidade de Teste: Como cada componente do MVC pode ser testado de forma independente, isso facilita a criação de testes automatizados robustos para garantir a qualidade do código.
- Flexibilidade na Interface do Usuário: A separação da lógica de apresentação (View) e da lógica de negócios (Model e Controller) permite que diferentes interfaces do usuário sejam facilmente desenvolvidas sem afetar o restante da aplicação.

#### Visualização 

``` mermaid
graph TD
    subgraph Controller
        C(Controller)
    end
    subgraph View
        V(View)
    end
    subgraph Model
        M(Modelo)
    end
    C --> M
    M --> C
    C --> V
    V --> C
```

---

## Infraestrutura e Custos

### Infraestrutura do Funcionamento 

Neste projeto, usaremos Websockets para manter uma comunicação stateful. Que seria um tipo de comunicação em que o estado (state) da conexão entre os participantes é mantido ao longo do tempo. Em outras palavras, o sistema ou protocolo que suporta comunicação stateful é capaz de lembrar o contexto ou a condição atual da interação entre os participantes, permitindo que eles continuem de onde pararam, mesmo após intervalos ou interrupções na comunicação.

#### visualização 

![Fluxo de comunicação](https://github.com/Navarriin/MenuRestaurant/assets/139160874/6136527a-9470-45ee-ac37-2dabf49adc94)

#### Plataformas e Custos

A seleção das plataformas para implantação foi cuidadosamente realizada, considerando tanto as vantagens oferecidas quanto os custos associados. Optamos por utilizar as versões gratuitas tanto do Vercel quanto do Render, pois atendem perfeitamente às nossas necessidades. Além disso, para facilitar a visualização e compreensão dos custos envolvidos, apresentamos uma tabela detalhando essas informações.

| **Plataforma** | **Gratuito** | **Pago** |
|:-------------:|-------------|-------------|
| Vercel | Até 1 milhão de requisições | Após 1 milhão, $20,00 por mês |
| Render | Até 100GB <br> Até 500 minutos de pipeline por mês | $30 a cada 100GB a mais <br> Após 500 minutos, $5 a cada 1000 minutos |
             
