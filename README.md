# IAM para Todos — Simulador v0.1

Protótipo educacional de um laboratório fictício de IAM/IGA. O estudante atua como analista IAM, recebe chamados simulados, realiza alterações de acesso e consulta o registro de auditoria.

## Tecnologias

- **HTML5** — estrutura da aplicação (`index.html`).
- **CSS3** — apresentação e temas claro/escuro (`css/styles.css`).
- **JavaScript** — navegação, regras didáticas e interações (`js/app.js`).
- **JSON** — dados fictícios iniciais, permissões e modelos de missão (`data/seed.json`).

## Como executar

O projeto carrega os dados por `fetch()`. Por isso, não abra `index.html` diretamente com `file://`. Execute por um servidor HTTP local:

### Python

```bash
python -m http.server 8000
```

Depois acesse: <http://localhost:8000>

### Node.js (opcional)

Se tiver `http-server` instalado:

```bash
npx http-server -p 8000
```

## Acesso demonstrativo

- Usuário: `aluno`
- Senha: `iam123`

> **Atenção:** o login é apenas demonstrativo, não é autenticação segura. Não utilize credenciais reais.

## Estrutura

```text
iam-para-todos-v0.1/
├── assets/          # Recursos visuais do projeto
├── css/
│   └── styles.css   # Estilos e temas
├── data/
│   └── seed.json    # Identidades, permissões e missões fictícias
├── js/
│   └── app.js       # Lógica e interações
├── index.html       # Página principal
├── .gitignore
└── README.md
```

## Funcionalidades presentes

- Login demonstrativo.
- Tema claro e escuro.
- Painel geral e central de missões aleatórias.
- Consulta de identidades e diretório simulado.
- Alteração de função, senioridade e permissões RBAC com protocolo.
- Inativação e reativação de identidades.
- Visão básica de governança e relatório.
- Log de auditoria com informações anteriores e posteriores à alteração.
- Base de conhecimento com conceitos de IAM/IGA.

## Limitações conhecidas da versão 0.1

- Dados mantidos apenas em memória durante a sessão; atualizar a página reinicia o estado.
- Não há backend, banco de dados ou integração com Active Directory/IdP real.
- Login e dados são exclusivamente demonstrativos.
- O conjunto de missões e as validações são didáticos e ainda serão ampliados.
- A pasta `assets/` está reservada para recursos visuais futuros.

## Git — primeiro envio

Na raiz do projeto:

```bash
git init
git add .
git commit -m "chore: adiciona prototipo inicial do IAM para Todos v0.1"
git branch -M main
git remote add origin <URL_DO_SEU_REPOSITORIO>
git push -u origin main
```

Substitua `<URL_DO_SEU_REPOSITORIO>` pela URL do repositório criado no GitHub, GitLab ou outro provedor.

## Dados e privacidade

O protótipo utiliza exclusivamente identidades fictícias. Não inclua dados pessoais reais no arquivo `data/seed.json`.

# iam_para_todos
Este é um simulador de gerenciamento de identidade e acessos, tendo como objetivo apenas uso pedagógico
