# Django, etapa 3: CRUD completo

Aplicação de cadastro de funcionários em Django, com listagem, inclusão, edição e exclusão. É a continuação da [etapa 2](https://github.com/rodrygofesantos/helloworld-model2).

## O que você vai aprender

- Usar views genéricas: `ListView`, `CreateView`, `UpdateView` e `DeleteView`
- Organizar rotas com `app_name` e nomes de URL
- Construir formulários com base em um model
- Reaproveitar páginas com templates

## Como executar

**Requisito:** Python 3.10 ou superior.

```bash
git clone https://github.com/rodrygofesantos/projeto_modelo.git
cd projeto_modelo
python -m venv .venv
```

Ative o ambiente virtual: `.venv\Scripts\activate` no Windows ou `source .venv/bin/activate` no Linux e no macOS. Em seguida:

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Acesse http://localhost:8000

## Rotas

| Rota | Função |
|---|---|
| `/` | Página inicial |
| `/funcionarios/` | Lista de funcionários |
| `/funcionario/cadastrar` | Cadastro |
| `/funcionario/<pk>` | Edição |
| `/funcionario/excluir/<pk>` | Exclusão |
| `/admin/` | Painel administrativo |

## Branches

- `main`: CRUD completo
- `authentication`: mesma aplicação com as rotas de autenticação do Django

## Desafio

Acrescente à listagem um campo de busca por nome.

## Continue na trilha

Veja todas as trilhas no [perfil](https://github.com/rodrygofesantos).

**Prof. Rodrigo Fernandes dos Santos**
