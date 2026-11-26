# Selenium-Teste-Software
# Testes E2E com Selenium WebDriver + pytest

Sistema testado: https://www.saucedemo.com

## Cenários
1. Sucesso: login válido → página "Products"
2. Erro: senha errada → mensagem de erro
3. Fluxo completo: adicionar produto → checkout → "Thank you for your order!"

## Como executar
1. Abra o notebook `Selenium_Teste.ipynb` no Google Colab (botão "Open in Colab").
2. Execute as células em ordem: Instalação → Configuração → Testes → Execução → Prints.
3. Resultado esperado: `3 passed`.

## Tecnologias
Python, Selenium WebDriver, pytest, pytest-html, Google Chrome (headless).
