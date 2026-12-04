# Como contribuir

Este arquivo vale para os repositórios da organização SARU Motorsport Technologies (saru-mtr) que não
tiverem regras próprias. Onde o repositório tiver `AGENTS.md` ou `CONTRIBUTING.md`, vale o dele.
O fluxo abaixo é o do `saru-box`, que é a referência da organização.

## Passo a passo

1. Abra uma issue nova ou pegue uma existente. Requisito de produto leva o prefixo de família no
   título e no rótulo (`E`, `PIL`, `CAM`, `ENG`, `EQP`, `ALU`).
2. Crie a branch a partir da `develop`, no padrão `<tipo>/<issue>-<tema>`, em português, minúsculas,
   `kebab-case` e sem acento, com o tipo do commit (exemplo: `feat/42-corte-de-volta-por-gps`).
   Repositório que ainda não tem `develop` parte da branch padrão.
3. Confira com `git branch --show-current` que está na branch certa antes do primeiro commit.
4. Faça commits em Conventional Commits, em português, com assunto de até 72 caracteres, em minúscula
   e sem ponto final, um propósito por commit (exemplo: `feat(leitores): adiciona corte de volta por gps`).
5. Abra o pull request contra a `develop`, pequeno (até 400 linhas alteradas), com `Closes #<numero>`
   ou `Refs #<numero>`.
6. O PR passa pela verificação do repositório no SHA final e pela revisão do mantenedor técnico.
   Só o mantenedor técnico mescla. O merge é por rebase, sem merge commit, e cada commit fica verde sozinho.
7. Se a `develop` andar, atualize a branch por rebase, nunca por merge da `develop` na branch.
8. Apague a branch após o merge.

A `main` só recebe a promoção da `develop` por fast-forward e o release; a produção sai da `main`.
Ninguém faz push direto na `develop` nem na `main`, e a `develop` publicada não se reescreve.

## Definition of Ready

Uma issue entra em desenvolvimento quando, nesta ordem:

1. Tem id com prefixo, se for requisito, e está no catálogo da família ou da empresa.
2. Tem fonte registrada.
3. Diz para quem e para quê, e aponta um objetivo claro.
4. Tem pelo menos um critério de aceitação em Dado, Quando, Então.
5. As dependências estão listadas e nenhuma está bloqueada.
6. Quem vai fazer entendeu o escopo; dúvida bloqueante vira pergunta ao responsável de produto antes de começar.
7. Se toca física, calibração ou validação, a regra segue E-RN-02 (número de física só com tabela de
   medição comprovada contra o acervo; sem ela, fica marcado como estimativa).

## Definition of Done

Um item está pronto quando:

1. Cada critério de aceitação foi verificado por teste automatizado ou demonstração registrada.
2. A verificação do repositório passou no SHA final do PR.
3. A documentação (`decisions.md`, ADR ou matriz de rastreabilidade) foi atualizada no mesmo PR.
4. O PR foi mesclado na `develop` pelo mantenedor técnico.

## Uso de IA

Agente de IA segue as mesmas regras de quem é pessoa: branch, issue, PR pequeno e revisão do
mantenedor técnico. Agente não mescla o próprio PR.
O commit sai em nome de quem assina o trabalho, sem coautoria, rodapé de ferramenta ou link de sessão.
Ações destrutivas, exclusões em massa ou alterações de permissões continuam exigindo aprovação
humana prévia.

## Dados

Telemetria bruta (`.xrk`, `.ld`, `.mf4`, `.pds` e afins) nunca entra no git; fixture de teste é
sintética ou recorte mínimo autorizado. Dado com nome de piloto não sai do repositório privado onde está.

## Segredo

Cada repositório lista suas variáveis de ambiente num arquivo de exemplo (`.env.example` ou
`.env.exemplo`), sem valores reais. O arquivo `.env` nunca é commitado (fica sempre em `.gitignore`).
Segredos de produção ficam no cofre do ambiente de deploy ou nos GitHub Secrets da organização.
