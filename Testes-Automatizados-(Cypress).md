Testes Automatizados (Cypress)
Este documento contém os testes automatizados End-to-End (E2E) para a aplicação, criados com Cypress. O objetivo é validar os principais fluxos de uso da aplicação e garantir que as funcionalidades operem conforme o esperado.

1. Funcionalidade Principal (Acesso e Exibição)
describe('Funcionalidade Principal', () => {
    beforeEach(() => {
        cy.visit('[http://127.0.0.1:5500/index.html](http://127.0.0.1:5500/index.html)');
    });

    it('CT01: Deve exibir a tela inicial corretamente', () => {
        cy.get('h1').should('contain', 'Pet Shop Inteligente');
        cy.get('#enter-btn').should('be.visible').and('be.enabled');
    });

    it('CT02: Deve acessar a aplicação principal ao clicar em "Entrar"', () => {
        cy.get('#enter-btn').click();
        cy.get('#main-app').should('not.have.class', 'hidden');
        cy.get('#user-name').should('contain', 'Pai/Mãe de Pet');
    });
});

2. Gerenciamento de Pets e Carrinho
describe('Gerenciamento de Pets e Carrinho', () => {
    beforeEach(() => {
        cy.visit('[http://127.0.0.1:5500/index.html](http://127.0.0.1:5500/index.html)');
        cy.get('#enter-btn').click();
    });

    it('CT03: Deve cadastrar um pet com dados válidos', () => {
        cy.get('#pet-name').type('Rex');
        cy.get('#pet-age').type('3');
        cy.get('#pet-species').select('cachorro');
        cy.get('#pet-form').submit();
        cy.get('.pet-card').should('have.length', 1).and('contain', 'Rex');
    });

    it('CT05: Deve remover um pet da lista', () => {
        cy.get('#pet-name').type('Bartolomeu');
        cy.get('#pet-species').select('gato');
        cy.get('#pet-form').submit();
        cy.get('.pet-card').should('contain', 'Bartolomeu');
        cy.get('.pet-card .remove-pet-btn').click();
        cy.get('.pet-card').should('not.exist');
    });

    it('CT12: Deve lidar com a remoção de pet limpando o carrinho', () => {
        // Primeiro, cadastra um pet e adiciona um produto ao carrinho
        cy.get('#pet-name').type('Rex');
        cy.get('#pet-species').select('cachorro');
        cy.get('#pet-form').submit();
        cy.get('.get-recommendations-btn').click();
        cy.get('.recommendation-card').first().click();
        cy.get('#cart-count').should('contain', '1');

        // Remove o pet, esperando que o carrinho seja limpo
        cy.get('.remove-pet-btn').click();

        // O teste irá falhar aqui, pois o carrinho não é limpo
        cy.get('#cart-count').should('contain', '0');
        cy.get('.empty-cart').should('be.visible');
        cy.get('#checkout-btn').should('be.disabled');
    });
});

Nota: O teste CT12 falha intencionalmente para demonstrar um [bug conhecido](https://www.google.com/search?q=https://github.com/Gilsonbrs/pet-shop-web/issues) na aplicação.