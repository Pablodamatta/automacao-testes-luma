# Automação de Testes Web - LUMA

Projeto de automação de testes web no site [LUMA](https://magento.softwaretestingboard.com/) desenvolvido com Python, Selenium e Behave.

O objetivo deste projeto é validar funcionalidades importantes do sistema por meio de testes automatizados com abordagem BDD, simulando interações reais do usuário no navegador.

## Tecnologias utilizadas

- Python 3
- Selenium WebDriver
- Behave
- BDD
- Ambiente virtual com venv

## Funcionalidades automatizadas

- Login de usuário
- Carrinho de compras
- Página de ofertas
- Página de produtos
- Minha conta

## Instalação

### 1. Clone o repositório
```bash
git clone https://github.com/Pablodamatta/automacao-luma-selenium-behave.git
cd automacao-luma-selenium-behave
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

Para executar todos os cenários:
```bash
behave
```

Para executar uma feature específica:
```bash
behave features/carrinho.feature
```

## Estrutura do projeto

```bash
features/
pages/
steps/
drivers/
helpers/
```

## Boas práticas aplicadas

- Estrutura organizada por responsabilidades
- Reutilização de código com Page Objects
- Escrita de cenários em BDD
- Automação voltada para validação funcional

## Autor

Pablo Da Matta  
[LinkedIn](https://linkedin.com/in/pablo-damatta)  
[GitHub](https://github.com/Pablodamatta)
