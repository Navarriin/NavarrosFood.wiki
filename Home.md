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

## Como Funcionará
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
