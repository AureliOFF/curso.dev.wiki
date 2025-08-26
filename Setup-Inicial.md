## 🏗️ Setup Inicial

### Estrutura do projeto
```
.
├── .git/
├── .github/
│   └── workflows/
│       ├── ci-cd.yml
│       └── release.yml
├── .pre-commit-config.yaml
├── .flake8
├── .isort.cfg
├── .pre-commit-ignore
├── pyproject.toml
├── CHANGELOG.md
├── README.md
└── src/
    └── seu_pacote/
        ├── __init__.py
        └── (módulos)
```

### Versionamento e Branches

- Versão inicial: 1.0.0
- Branch principal: `main` (produção)
- Branch de desenvolvimento: `dev` (homologação)
- Branches de trabalho: `feature/*`, `fix/*`, `hotfix/*`, `release/*`

### Versionamento (A.B.X)
Segundo o documento 2-PROC-05R
- **A (Major)**: Inicia em 1, incrementado em mudanças não retrocompatíveis
- **B (Minor)**: Inicia em 0, incrementado em novas funcionalidades retrocompatíveis
- **X (Patch)**: Inicia em 0, incrementado em correções retrocompatíveis

#### Definição:
- O dígito Maior (A) deve iniciar em 1 e será incrementado sempre que: não for possível atualizar o software para uma nova versão em uma aplicação que utilize a versão imediatamente anterior (ou seja, quando a nova versão não for retrocompatível);
- O dígito Menor (B) deve iniciar em 0 e será incrementado sempre que houver adição ou remoção de funcionalidades na aplicação que impactem o modo de uso da aplicação pelo usuário final, mantendo a retro compatibilidade;
- O dígito de Correção (X) deve iniciar em 0 e será incrementado sempre que houver alterações no software que não afetem os requisitos do usuário final e sejam retrocompatíveis, como mudanças nos nomes de funções e variáveis, alteração nos comentários internos, correções de falhas (bugs), adição ou remoção de funcionalidades. Caso o valor de X seja zero, o dígito pode ser omitido, ficando apenas "A.B".
