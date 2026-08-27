# Automação de Testes Web E2E - LUMA

Projeto de automação de testes web (end-to-end) do e-commerce [LUMA](https://magento.softwaretestingboard.com/) (Magento), desenvolvido com **Python**, **Selenium WebDriver** e **Behave**, aplicando a abordagem **BDD/Gherkin**.

O objetivo é validar funcionalidades do sistema por meio de testes automatizados que simulam interações reais do usuário no navegador, com uma arquitetura organizada em **Page Object Model (POM)** para facilitar manutenção e reuso.

## Tecnologias utilizadas

- Python 3
- Selenium WebDriver 4
- Behave (BDD)
- Gherkin (cenários em português)
- Page Object Model (POM)
- webdriver-manager
- Ambiente virtual com venv

## Funcionalidades

Cobertura atual e próximos passos:

- ✅ Cadastro e login de usuário (cenários de smoke test)
- ✅ Página de ofertas (Sale) — validação base
- 🚧 Carrinho de compras — em desenvolvimento
- 🚧 Minha conta — em desenvolvimento
- 🚧 Página de produtos — em desenvolvimento

## Estrutura do projeto

```bash
features/
├── feature_files/      # Cenários em Gherkin (.feature)
├── steps/              # Implementação dos steps
├── pages/              # Page Objects (POM)
├── helpers/            # Driver e utilitários
└── environment.py      # Hooks do Behave (setup/teardown, screenshots)
screenshots/            # Evidências de execução
behave.ini              # Configuração (idioma, paths, browser)
requirements.txt        # Dependências
```

## Instalação

### 1. Clone o repositório
```bash
git clone https://github.com/Pablodamatta/automacao-testes-luma.git
cd automacao-testes-luma
```

### 2. Crie e ative o ambiente virtual

#### No Windows (PowerShell)
```bash
python -m venv venv
.\venv\Scripts\activate
```

#### No Git Bash
```bash
python -m venv venv
source venv/Scripts/activate
```

### 3. Instale as dependências
```bash
pip install -r requirements.txt
```

## Execução dos testes

Executar todos os cenários:
```bash
behave
```

Executar uma feature específica:
```bash
behave features/feature_files/login.feature
```

Executar por tag (ex.: apenas smoke tests):
```bash
behave --tags=@Smoke
```

## Boas práticas aplicadas

- Estrutura organizada por responsabilidades (features, steps, pages)
- Reutilização de código com Page Objects
- Cenários escritos em BDD/Gherkin, aproximando time técnico e negócio
- Captura automática de screenshots como evidência de execução
- Uso de tags para organização e execução seletiva de cenários

## Autor

Pablo Da Matta
[LinkedIn](https://linkedin.com/in/pablo-damatta) · [GitHub](https://github.com/Pablodamatta)
