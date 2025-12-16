🧑‍💻 Suporte | API de Gerenciamento de Tickets
Esta é uma API RESTful simples desenvolvida utilizando apenas Node.js nativo (sem frameworks como Express) para gerenciar um sistema básico de tickets de suporte técnico. O projeto implementa um CRUD (Create, Read, Update, Delete) completo para a entidade tickets, utilizando persistência em arquivo (db.json) para simular o banco de dados.

✨ Funcionalidades
O projeto oferece as seguintes operações de gerenciamento de tickets:

Criar Ticket (POST /tickets): Abre um novo chamado com status inicial "open".

Listar Tickets (GET /tickets): Retorna todos os tickets, com a possibilidade de filtrar por status usando query parameters (ex: /tickets?status=open).

Atualizar Ticket (PUT /tickets/:id): Permite modificar as informações como equipment e description de um ticket existente.

Fechar Ticket (PATCH /tickets/:id/close): Altera o status do ticket para "closed" e permite adicionar um campo solution.

Remover Ticket (DELETE /tickets/:id): Exclui permanentemente um ticket pelo seu id.

🛠️ Tecnologias e Implementação
A arquitetura se baseia em Node.js puro e inclui implementações manuais de:

Servidor HTTP: Utiliza o módulo node:http.

Roteamento: Implementação própria de um sistema de roteamento que encontra o controlador correto com base no método e na URL da requisição.

Middlewares: Funções como jsonHandler e routeHandler são usadas para processar a requisição antes de chegar ao controlador.

Banco de Dados Simulado: A classe Database gerencia a leitura e escrita de dados no arquivo db.json.

UUIDs: IDs únicos são gerados usando node:crypto para identificar cada ticket.

🚀 Como Executar
Instale as dependências: O projeto usa apenas recursos nativos do Node.js.

Inicie o servidor: Use o script de desenvolvimento para iniciar o servidor com watch mode.

Bash:
npm run dev

O servidor estará disponível em http://localhost:3333.
