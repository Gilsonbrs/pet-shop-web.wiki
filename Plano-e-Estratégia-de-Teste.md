Plano e Estratégia de Teste
Este documento descreve o plano de teste para a aplicação, baseado nos princípios da ISO-29119-3. O objetivo é garantir que o sistema funcione conforme o esperado e atenda aos requisitos especificados.

1. Funcionalidade Principal (Exibição e Acesso)
CT01 - Exibição da Tela Inicial: Verificar se a URL da aplicação exibe a tela inicial, o nome do sistema, o slogan e o botão "Entrar" visível e habilitado.

CT02 - Acesso à Aplicação: Garantir que, ao clicar no botão "Entrar", o usuário seja direcionado para a tela principal, onde o nome "Pai/mãe de Pet", o ícone e contador do carrinho, e o botão "Sair" estejam visíveis.

2. Gerenciamento de Pets
CT03 - Cadastro de Pet com Dados Válidos: Testar o cadastro de um pet com todos os campos obrigatórios preenchidos corretamente. O teste deve verificar se a mensagem de sucesso é exibida e se o pet aparece na lista.

CT04 - Cadastro de Pet com Campos Vazios: Verificar se o sistema impede o cadastro quando um ou mais campos obrigatórios não são preenchidos. Uma mensagem de erro deve ser exibida.

CT05 - Remoção de Pet da Lista: Confirmar que um pet pode ser removido da lista.

3. Funcionalidade de Recomendações
CT06 - Recomendações Personalizadas sem Pets: Assegurar que uma mensagem seja exibida informando ao usuário sobre a necessidade de cadastrar um pet para receber recomendações.

CT07 - Recomendações Personalizadas com Pet: Testar se, após a seleção de um pet cadastrado, a aplicação exibe produtos recomendados com base no perfil do pet.

4. Carrinho de Compras
CT08 - Adicionar Produtos ao Carrinho: Validar a funcionalidade de adicionar um produto ao carrinho, verificando se há feedback visual, o contador é atualizado e o produto é adicionado.

CT09 - Alterar Quantidade e Remover Produto: Testar a capacidade de alterar a quantidade de um produto, o que deve recalcular o valor total, e de remover um produto do carrinho.

CT10 - Limpar Carrinho: Garantir que o botão "Limpar Carrinho" remova todos os produtos e exiba uma mensagem de carrinho vazio.

CT11 - Finalizar Compra: Validar o processo de finalização de compra, que deve ser possível apenas se o carrinho tiver produtos. O sistema deve exibir uma mensagem de sucesso e esvaziar o carrinho após a finalização.

5. Cenários de Consistência e Logout
CT12 - Consistência após Remoção de Pet com Produtos no Carrinho: Este é um cenário de teste de regressão. Deve-se verificar se, ao remover um pet, os produtos no carrinho relacionados a ele também são removidos, e se não é possível finalizar a compra. 
CT13 - Logout: Assegurar que, ao clicar em "Sair", a sessão do usuário seja encerrada e ele seja redirecionado para a tela inicial.