# Marketplace com Django

Marketplace desenvolvido com **Python e Django** durante meus estudos de desenvolvimento web e backend.

O projeto foi desenvolvido como parte do meu aprendizado prático, acompanhando conteúdos educacionais e aplicando os conceitos apresentados em uma aplicação web de marketplace.

---

## Sobre o projeto

O projeto consiste em uma plataforma de marketplace onde usuários podem visualizar produtos, pesquisar itens, consultar categorias, cadastrar uma conta e interagir com outros usuários através de um sistema de conversas.

A aplicação foi construída utilizando o framework Django e possui diferentes módulos responsáveis por funcionalidades específicas do sistema.

O projeto representa uma etapa importante da minha evolução nos estudos de **Python, Django e desenvolvimento backend**.

---

## Objetivo

O principal objetivo foi desenvolver uma aplicação mais completa utilizando Django e colocar em prática conceitos de desenvolvimento web e backend.

Durante o desenvolvimento foram trabalhados conceitos como:

- Estrutura de projetos Django
- Aplicações Django
- Models
- Views
- Forms
- Templates
- URLs
- ORM
- Banco de dados
- Autenticação
- Cadastro de usuários
- Sessões
- Busca de produtos
- Categorias
- CRUD
- Upload e exibição de imagens
- Sistema de mensagens
- Organização de aplicações

---

## Funcionalidades

### Cadastro de usuários

A aplicação possui um sistema de cadastro utilizando o sistema de autenticação do Django.

O usuário pode informar:

- Nome de usuário
- E-mail
- Senha
- Confirmação de senha

A criação do usuário utiliza `UserCreationForm`.

---

### Login

O projeto possui autenticação de usuários utilizando os recursos do Django.

O usuário pode realizar login e acessar funcionalidades destinadas a usuários autenticados.

---

### Produtos

A aplicação possui um sistema de produtos.

Os usuários podem visualizar os itens disponíveis no marketplace.

Os produtos possuem informações como:

- Nome
- Descrição
- Preço
- Categoria
- Imagem
- Usuário responsável
- Status de venda

---

### Categorias

Os produtos são organizados por categorias.

A aplicação permite consultar produtos associados a determinadas categorias.

---

### Busca

O marketplace possui funcionalidade de busca para localizar produtos.

A busca permite filtrar os itens cadastrados de acordo com o termo informado pelo usuário.

---

### Produtos vendidos

O sistema diferencia produtos disponíveis de produtos que já foram vendidos.

Na página inicial são priorizados os itens que ainda não foram vendidos.

---

### Sistema de conversas

O projeto possui uma aplicação específica para gerenciamento de conversas entre usuários.

O módulo permite:

- Criar conversas
- Visualizar conversas
- Enviar mensagens
- Consultar a caixa de entrada
- Visualizar detalhes de uma conversa

Essa funcionalidade pode ser utilizada para permitir que compradores e vendedores entrem em contato.

---

## Arquitetura da aplicação

O projeto está dividido em diferentes aplicações Django.

Entre os principais módulos estão:

### `core`

Responsável pelas funcionalidades principais da plataforma.

Entre elas:

- Página inicial
- Cadastro
- Contato
- Formulários
- Navegação principal

### `item`

Responsável pelo gerenciamento dos produtos e categorias do marketplace.

### `conversation`

Responsável pelo sistema de comunicação entre os usuários.

A separação dessas responsabilidades permite organizar o projeto em aplicações independentes dentro do mesmo projeto Django.

---

## Tecnologias utilizadas

- Python
- Django
- SQLite
- HTML
- CSS
- Django Templates
- Django ORM
- Git
- GitHub

---

## Django

O Django é o principal framework utilizado no projeto.

Foram utilizados diversos recursos do framework, incluindo:

- Sistema de autenticação
- Models
- Views
- Forms
- Templates
- URLs
- ORM
- Sessões
- Migrações
- Admin
- Proteção CSRF

---

## Banco de dados

O projeto utiliza o banco de dados configurado pelo Django para armazenar informações da aplicação.

Os models são utilizados para representar entidades como produtos, categorias, usuários e conversas.

O Django ORM é responsável pela comunicação entre a aplicação e o banco de dados.

---

## Models

Os models representam a estrutura dos dados utilizados pela aplicação.

O projeto possui modelos relacionados ao marketplace e ao sistema de conversas.

Entre os conceitos trabalhados estão:

- Relacionamentos entre modelos
- ForeignKey
- Campos de texto
- Campos numéricos
- Campos booleanos
- Datas
- Migrações

---

## Forms

O projeto utiliza Django Forms para lidar com entrada e validação de dados.

Entre os formulários existentes estão:

- Login
- Cadastro
- Formulários relacionados aos produtos
- Formulários relacionados às conversas

O uso de Forms permite centralizar parte da validação dos dados recebidos pela aplicação.

---

## Autenticação

O projeto utiliza o sistema de autenticação nativo do Django.

A autenticação permite que usuários:

- Criem contas
- Realizem login
- Acessem funcionalidades autenticadas
- Interajam com outros usuários

O projeto utiliza recursos disponibilizados pelo próprio framework para gerenciamento das contas.

---

## Sistema de conversas

O módulo `conversation` possui sua própria estrutura de aplicação.

A organização inclui:

- `models.py`
- `forms.py`
- `views.py`
- `urls.py`
- Templates
- Migrações

A separação desse módulo permite manter a lógica relacionada às conversas isolada das funcionalidades principais do marketplace.

---

## Estrutura do projeto

A organização principal do projeto é:

- `The-marketplace/`
  - `.gitignore`
  - `README.md`
  - `puddle/`
    - `core/`
      - `admin.py`
      - `apps.py`
      - `forms.py`
      - `models.py`
      - `migrations/`
      - `templates/`
        - `core/`
          - `base.html`
          - `contact.html`
          - `index.html`
          - `login.html`
          - `signup.html`
      - `urls.py`
      - `views.py`
    - `conversation/`
      - `admin.py`
      - `apps.py`
      - `forms.py`
      - `models.py`
      - `migrations/`
      - `templates/`
        - `conversation/`
          - `detail.html`
          - `inbox.html`
          - `new.html`
      - `urls.py`
      - `views.py`
    - `item/`
      - Aplicação responsável pelos produtos e categorias
      - Models
      - Views
      - Forms
      - URLs
      - Templates
      - Migrações

### `core/views.py`

Arquivo responsável por funcionalidades principais da plataforma.

Entre elas:

- Página inicial
- Listagem de produtos
- Listagem de categorias
- Cadastro de usuários
- Página de contato

A página inicial consulta produtos que ainda não foram vendidos e categorias cadastradas no banco de dados.

### `core/forms.py`

Responsável pelos formulários de autenticação e cadastro.

O projeto utiliza:

- `AuthenticationForm`
- `UserCreationForm`

### `conversation/views.py`

Responsável pela lógica do sistema de conversas.

Controla funcionalidades como criação de conversas, visualização da caixa de entrada e acesso às mensagens.

### `conversation/models.py`

Responsável pela estrutura dos dados relacionados às conversas e mensagens.

### `templates/`

Diretório responsável pelas interfaces HTML da aplicação.

Os templates são organizados de acordo com cada aplicação Django.

---

## Fluxo principal

O funcionamento geral do marketplace pode ser representado como:

Usuário
→ Cadastro ou Login
→ Acesso ao Marketplace
→ Visualização dos produtos
→ Busca ou filtro por categoria
→ Visualização do produto
→ Contato com o vendedor
→ Conversa entre usuários

---

## Fluxo de cadastro

Usuário
→ Página de cadastro
→ Preenchimento do formulário
→ Validação
→ Criação do usuário
→ Redirecionamento para login
→ Autenticação

---

## Fluxo de produtos

Produto
→ Cadastro
→ Armazenamento no banco
→ Associação com categoria
→ Exibição no marketplace
→ Consulta pelos usuários
→ Possível venda

---

## Como executar

### Pré-requisitos

Antes de executar o projeto, é necessário ter instalado:

- Python 3
- pip
- Git

---

### Clonar o repositório

    git clone https://github.com/viniciuscba04-hub/The-marketplace.git

---

### Entrar no projeto

    cd The-marketplace

Depois, acessar a pasta principal do projeto Django:

    cd puddle

---

### Criar ambiente virtual

No Windows:

    python -m venv venv

Ativação:

    venv\Scripts\activate

No Linux ou macOS:

    python3 -m venv venv

    source venv/bin/activate

---

### Instalar o Django

Caso exista um arquivo de dependências no projeto, instale as dependências através dele.

Caso contrário:

    pip install django

---

### Executar as migrações

    python manage.py migrate

---

### Iniciar o servidor

    python manage.py runserver

Depois, acesse a aplicação através do endereço local disponibilizado pelo Django.

---

## Limitações atuais

Este projeto foi desenvolvido durante meus estudos e ainda possui pontos que podem ser aprimorados.

Entre eles:

- Ausência de testes automatizados completos.
- Arquitetura ainda pode ser refinada.
- Interface pode receber melhorias de responsividade e experiência do usuário.
- Algumas funcionalidades ainda podem ser simplificadas ou reorganizadas.
- Banco de dados pode ser migrado para PostgreSQL em uma versão de produção.
- Configurações de produção ainda precisam ser implementadas.
- Não existe deploy configurado.
- Não existe API REST.
- O frontend está integrado diretamente aos templates do Django.

Essas limitações fazem parte do estágio atual do projeto.

---

## Possíveis melhorias

### Curto prazo

- [ ] Criar `requirements.txt`
- [ ] Melhorar organização do código
- [ ] Criar testes automatizados
- [ ] Melhorar validações dos formulários
- [ ] Melhorar mensagens de erro
- [ ] Revisar arquivos desnecessários do repositório
- [ ] Melhorar responsividade

### Médio prazo

- [ ] Migrar para PostgreSQL
- [ ] Implementar paginação de produtos
- [ ] Melhorar sistema de busca
- [ ] Criar filtros avançados
- [ ] Melhorar sistema de mensagens
- [ ] Implementar notificações
- [ ] Criar avaliações de vendedores
- [ ] Criar histórico de compras

### Longo prazo

- [ ] Criar API REST com Django REST Framework
- [ ] Separar frontend e backend
- [ ] Implementar autenticação via JWT
- [ ] Criar Dockerfile
- [ ] Criar Docker Compose
- [ ] Configurar CI/CD
- [ ] Realizar deploy
- [ ] Implementar monitoramento e logs
- [ ] Integrar sistema de pagamentos

---

## Aprendizados

Este projeto foi uma etapa importante no meu aprendizado de desenvolvimento backend.

Durante o desenvolvimento foram trabalhados conceitos como:

### Python

- Funções
- Estruturas condicionais
- Manipulação de dados
- Classes
- Organização de código
- Programação orientada a objetos

### Django

- Projetos
- Aplicações
- Models
- Views
- Forms
- Templates
- URLs
- ORM
- Migrações
- Autenticação
- Sessões
- Admin

### Banco de dados

- Modelagem de dados
- Relacionamentos
- Consultas utilizando ORM
- Persistência de informações
- Migrações

### Desenvolvimento Web

- Arquitetura de aplicações web
- Formulários
- Autenticação
- CRUD
- Templates
- Navegação
- Separação de responsabilidades

---

## Evolução do projeto

O Marketplace representa uma evolução em relação aos meus projetos iniciais.

Enquanto projetos anteriores tiveram como foco páginas estáticas, automações ou funcionalidades específicas de autenticação, este projeto reúne diferentes conceitos em uma aplicação web mais completa.

A aplicação combina:

- Backend
- Banco de dados
- Autenticação
- Produtos
- Categorias
- Busca
- Formulários
- Comunicação entre usuários

O projeto faz parte do meu processo de aprendizado e serve como registro da evolução dos meus conhecimentos em Python e Django.

---

## Status

**Concluído — projeto de estudos**

O projeto possui uma estrutura funcional de marketplace desenvolvida com Django e continua sendo uma base para futuras melhorias e experimentações.

---

## Referência de estudo

Este projeto foi desenvolvido durante meus estudos utilizando conteúdos educacionais relacionados ao Django e desenvolvimento web.

O objetivo do repositório é registrar a aplicação prática dos conhecimentos adquiridos e demonstrar minha evolução técnica.

---

## Autor

**Marcos Vinicius Santos Santa**

GitHub: https://github.com/viniciuscba04-hub

---

## Licença

Este projeto foi desenvolvido para fins de estudo e portfólio.
