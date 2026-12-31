# Origem dos PRs

Em 2026-12-30 o editor passou de `daniyusk/koda-edit` para `koda-editor/koda-edit`. A `main` de lá (`a3b33ac`, com os PRs 1 a 7) veio inteira, com autores, datas e identificadores dos commits. Sobre ela entraram os PRs que ainda estavam abertos.

| PR | Autor | O que traz | Onde está |
| --- | --- | --- | --- |
| [8](https://github.com/daniyusk/koda-edit/pull/8) | `pedrotescaro` | Agents, extensões, opções de abas e idiomas | `main` |
| [9](https://github.com/daniyusk/koda-edit/pull/9) a [14](https://github.com/daniyusk/koda-edit/pull/14) | `pedrotescaro` | Página do projeto e testes de navegador | No histórico daqui; os arquivos seguem em [`koda-site`](https://github.com/koda-editor/koda-site) |
| [15](https://github.com/daniyusk/koda-edit/pull/15) | `daniyusk` | Suporte a computadores fracos e Agents opcionais (ADR-014) | `main`, dentro do 16 |
| [16](https://github.com/daniyusk/koda-edit/pull/16) | `pedrotescaro` | Painel de IA ao lado do código e ferramentas de edição | `main` |

O PR 15 entrou pelo 16 porque os conflitos dele com o PR 8 foram resolvidos lá (`657572c`).

Para ver um PR por linha:

```bash
git log --first-parent --oneline
```

A numeração de issues e PRs recomeça neste repositório. Um número citado em commit antigo se refere ao repositório de origem.
