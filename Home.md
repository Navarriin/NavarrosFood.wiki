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

Cliente irá se comunicar apenas com o Caixa e o Caixa será responsável por se comunicar com a Cozinha ou com o Garçom.
Lendo parece meio confuso, mas para facilitar a compreensão eu irei demonstrar visualmente:

#### Visualização em Mermaid

classDiagram
    class Cliente {
        + solicitarPedido()
    }
    class Caixa {
        + receberPedido()
        + chamarGarçom()
        + encaminharPedidoParaCozinha()
    }
    class Cozinha {
        + receberPedido()
        + pedidoFinalizado()
    }
    class Garcom {
        + atenderPedido()
    }
    Cliente --> Caixa: solicitarPedido
    Caixa --> Garcom: chamarGarçom
    Caixa --> Cozinha: encaminharPedidoParaCozinha
    Cozinha --> Caixa: pedidoFinalizado
    Caixa --> Garcom: pedidoFinalizado
    Garcom --> Cliente: entregaPedido, atendeChamada


