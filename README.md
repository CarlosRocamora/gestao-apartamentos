1) Funcionalidade: Registro de Corretor de Imóveis
Como um Corretor de Imóveis,
Eu quero me registrar na plataforma,
Para que eu possa acessar o sistema e gerenciar meus apartamentos.

Regras de Negócio:

- Não pode haver duplicidade de corretores (e-mails e CPFs devem ser únicos).
- Todos os campos obrigatórios (nome, e-mail, CPF, senha) devem ser preenchidos.
- A senha deve ter no mínimo 8 caracteres, contendo letras e números.

2) Funcionalidade: Login de Corretor de Imóveis
Como um Corretor de Imóveis,
Eu quero fazer login na plataforma,
Para que eu possa acessar meu painel e gerenciar meus apartamentos com segurança.

Regras de Negócio:

- O login deve ser feito com e-mail e senha válidos.
- O corretor só poderá logar se o cadastro estiver ativo e verificado.

3) Funcionalidade: Listagem dos Apartamentos
Como um Corretor de Imóveis,
Eu quero visualizar uma lista com todos os meus apartamentos cadastrados,
Para que eu possa ter uma visão geral dos imóveis disponíveis para venda.

Regras de Negócio:

- A listagem deve exibir apenas apartamentos cadastrados pelo corretor logado.
- Deve ser possível filtrar apartamentos por status (vendido, disponível, em negociação).
- Deve ser possível ordenar por preço, localização e data de cadastro.
- A listagem deve paginar os resultados para melhor desempenho.

4) Funcionalidade: Registro, Edição e Exclusão de Apartamentos
Como um Corretor de Imóveis,
Eu quero cadastrar, editar e deletar apartamentos,
Para que eu possa manter as informações dos meus imóveis sempre atualizadas.

Regras de Negócio:

- Todos os campos obrigatórios do imóvel (endereço, valor, número de quartos, área, status) devem ser preenchidos.
- Apenas o corretor que cadastrou o apartamento pode editá-lo ou deletá-lo.
- Não deve ser possível excluir um apartamento marcado como “vendido” sem confirmação adicional.
- O sistema deve manter registro da data de criação e da última atualização do imóvel.
