# Sistema de Pedidos para Garçom

Aplicação web responsiva para anotar e gerenciar pedidos em restaurantes, desenvolvida com HTML, CSS e JavaScript puro, sem frameworks.

---

## Funcionalidades

- Criar novos pedidos com:
  - Nome do cliente (opcional)
  - Número ou nome da mesa
  - Itens do pedido (nome, quantidade, observação)
- Adicionar e remover itens antes de salvar o pedido
- Listar pedidos com resumo dos itens e status (Aberto, Entregue, Pago)
- Botões para:
  - Marcar pedido como Entregue
  - Marcar pedido como Pago
  - Editar pedido
  - Excluir pedido
- Filtrar pedidos por status: Todos, Abertos, Entregues, Pagos
- Persistência dos dados usando `localStorage` para funcionamento offline
- Design simples, mobile-first e responsivo

---

## Como usar

1. Faça o download ou clone o repositório.
2. Abra o arquivo `index.html` em um navegador moderno (Chrome, Firefox, Edge, Safari).
3. Na tela inicial, clique em **Novo Pedido** para adicionar um pedido.
4. Preencha os campos da mesa, nome do cliente (opcional) e adicione os itens.
5. Use os botões para gerenciar o status dos pedidos e aplicar filtros.
6. Os dados são salvos automaticamente no navegador e permanecem após fechar e abrir.

---

## Requisitos

- Navegador moderno com suporte a `localStorage`
- Não requer conexão com internet após o carregamento inicial

---

## Estrutura dos arquivos

- `index.html` — arquivo principal da aplicação
- `style.css` — estilos CSS responsivos
- `script.js` — lógica JavaScript para manipulação dos pedidos e armazenamento

---

## Observações

- A aplicação funciona totalmente offline após o primeiro carregamento.
- Para limpar os dados, limpe o armazenamento local do navegador (localStorage).
- Desenvolvido para ser simples e fácil de usar em dispositivos móveis.