# Playce

Sistema web de gerenciamento de arena esportiva, feito em Django. Reúne reserva de quadras, partidas públicas, loja com carrinho, controle de estoque e contas de usuário.

> **Status:** projeto com foco educacional e de aprendizado, com pagamentos apenas simulados.

## Funcionalidades

| Área | Rota | O que faz |
|---|---|---|
| Home | `/` | Mostra as modalidades cadastradas |
| Quadras | `/quadras/` | Lista e filtra quadras, permite reservar e entrar ou sair de partidas públicas |
| Minhas reservas | `/quadras/minhas-reservas/` | Histórico e cancelamento (requer login) |
| Lojas | `/lojas/` | Lojas, categorias, produtos, carrinho e checkout simulado |
| Gerenciamento | `/gerenciamento/` | Cadastro e exclusão de quadras e artigos, edição de itens, agenda e métricas |
| Usuários | `/usuarios/` | Cadastro, login, logout, perfil e edição de perfil |
| Comunidade | `/comunidade/` | Página ainda sem conteúdo |
| Admin | `/admin/` | Painel administrativo do Django |

## Como funciona

### Reservas
1. A pessoa escolhe uma quadra disponível, informa nome, contato, data e horário. Login não é obrigatório.
2. O sistema recusa horário final menor ou igual ao inicial e conflito com outra reserva pendente ou confirmada da mesma quadra.
3. Reserva **privada** nasce como *Pendente*.
4. Reserva **pública** nasce como *Confirmada* e abre vagas: futebol 10, vôlei 12, basquete 10, tênis 2. Quem reservou já entra como participante.
5. Outras pessoas entram informando o nome. A sessão do navegador identifica cada participante e evita entrada duplicada.

```mermaid
flowchart LR
    A[Escolher quadra] --> B[Preencher dados]
    B --> C{Horário válido e livre?}
    C -- Não --> B
    C -- Sim --> D{Visibilidade}
    D -- Privada --> E[Pendente]
    D -- Pública --> F[Confirmada e aberta]
    F --> G[Jogadores entram até lotar]
```

### Loja
O carrinho fica na sessão do usuário. O checkout oferece formulário de cartão ou seleção de pagamento (débito, crédito ou PIX com QR Code), conforme a página. Nenhum pagamento é processado: o carrinho é apenas esvaziado.

### Estoque
Cada **Artigo** possui várias **unidades**, com etiqueta gerada a partir do código base (ex.: `BOL001-01`). O painel mostra as reservas do dia e os artigos com menos de 5 unidades.

## Arquitetura

Monólito Django no padrão **MTV** (Model, Template, View), com HTML renderizado no servidor. Não há API REST.

### Estrutura de pastas

```text
Playce/
├── core/            # settings, rotas raiz, WSGI e ASGI
├── home/            # página inicial, navbar e mensagens
├── usuarios/        # autenticação, perfil e serviço de reservas do usuário
├── quadras/         # quadras, reservas e participantes
├── lojas/           # lojas, produtos, categorias e carrinho
├── gerenciamento/   # painel e estoque
├── comunidade/      # página em construção
├── api/             # app vazio, reservado para uso futuro
├── static/          # CSS e JavaScript
├── db.sqlite3       # banco local
└── manage.py
```

Notas:
- As contas usam o `User` padrão do Django. A ligação entre conta e reserva é feita por nome de usuário, nome completo ou e-mail, não por chave estrangeira.
- `home.Usuarios` e `home.Quadra` são modelos antigos que ainda existem.
- `ItemCarrinho` está definido, mas o carrinho atual usa a sessão.

## Stack completa

| Tecnologia | Camada | Responsabilidade no projeto |
|---|---|---|
| Python 3.12+ | Linguagem | Toda a lógica de servidor |
| Django 6.0.5 | Framework web | Rotas, views, formulários e configuração |
| Django ORM e Migrations | Persistência | Modelagem, consultas e evolução do esquema |
| SQLite | Banco de dados | Armazenamento local em `db.sqlite3` |
| HTML5 | Front-end | Estrutura das páginas |
| CSS3 | Front-end | Estilos globais e por módulo |
| JavaScript puro | Front-end | Menu de perfil, abas, modais e edição de itens |

Não há dependências de Node.js nem etapa de build.

## Como iniciar

Pré-requisitos: Git e Python 3.12 ou superior.

```bash
git clone https://github.com/HenriqueMiyahira/Playce.git
cd Playce

python -m venv venv
source venv/bin/activate        # Linux e macOS
# venv\Scripts\activate         # Windows

pip install "Django==6.0.5"

python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Acesse <http://127.0.0.1:8000/>. Os ícones e o QR Code precisam de internet.

Para popular o sistema, cadastre quadras e artigos em `/gerenciamento/` e lojas, categorias e produtos em `/admin/`.
