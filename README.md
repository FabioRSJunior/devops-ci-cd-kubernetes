# DevOps na prática: do commit ao Kubernetes

![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub_Actions-2088FF)
![Docker](https://img.shields.io/badge/Docker-multi--arch-2496ED)
![Kubernetes](https://img.shields.io/badge/Kubernetes-PostgreSQL_+_PostgREST-326CE5)
![Python](https://img.shields.io/badge/API-FastAPI-009688)

Três projetos que cobrem o caminho completo de uma aplicação até a produção: **testar e verificar a segurança a cada mudança, empacotar em container, publicar a imagem e rodar no cluster com dados persistentes.** Este repositório é o índice: o código e as execuções reais ficam em cada repositório.

## Problema

Sem automação, cada entrega depende de alguém lembrar de rodar os testes, conferir dependências vulneráveis, gerar a imagem certa e subir no servidor. Erro humano vira bug em produção, e não há registro do que foi entregue.

## Solução em três partes

```mermaid
flowchart LR
    A[Pull request] --> B[CI: lint, testes,<br/>segurança]
    B --> C[Build da imagem<br/>Docker]
    C --> D[Testes de integração<br/>e de carga no container]
    C --> E[Docker Hub<br/>tags latest + SHA]
    E -.próximo passo.-> F[Kubernetes:<br/>API + PostgreSQL]
```

| | Projeto | O que resolve | Evidência |
|---|---|---|---|
| 1 | [**pipeline-labs**](https://github.com/FabioRSJunior/pipeline-labs) | Pipeline de 8 etapas para uma API de tarefas (FastAPI + front-end): lint (Black, isort, Flake8), **23 testes** em Python 3.10, 3.11 e 3.12, segurança (Safety + Bandit), imagem Docker **amd64 + arm64**, testes de integração com o container rodando (CRUD completo) e **teste de carga com Locust (50 usuários, 2 min)** | [execução completa com sucesso em 8 min 40 s](https://github.com/FabioRSJunior/pipeline-labs/actions/runs/32579949013) |
| 2 | [**Pipeline CI/CD com GitFlow**](https://github.com/FabioRSJunior/Pipeline-CI-CD-Completo-com-GitHub-Actions) | Fluxo de equipe: `feature → develop → main` só por pull request. O CI roda os testes e a análise estática **Semgrep (SAST)** em cada PR; o CD publica a imagem no Docker Hub com as tags `latest` e SHA do commit, rastreável até o código | [10 execuções, todas verdes](https://github.com/FabioRSJunior/Pipeline-CI-CD-Completo-com-GitHub-Actions/actions) |
| 3 | [**Kubernetes: API + PostgreSQL**](https://github.com/FabioRSJunior/Desafio-Fundamentos-de-Kubernetes-na-Pr-tica) | API REST (PostgREST) sobre PostgreSQL no cluster, em manifests YAML versionados: Namespace, Deployment, Service, ConfigMap, Secret, volume persistente (PVC), probes de liveness/readiness, limites de CPU/memória, 3 réplicas da API e **autoscaling (HPA) de 1 a 5 Pods** conforme o uso de CPU | passo a passo com 41 capturas de tela |

## Resultados

- **Qualidade automática:** toda mudança passa sozinha por lint, testes em três versões do Python e verificação de segurança; no fluxo GitFlow, cada pull request é testado antes do merge.
- **Imagem rastreável:** cada imagem publicada carrega o SHA do commit que a gerou.
- **Teste de verdade, não só unitário:** o pipeline sobe o container e exercita a API inteira (criar, ler, atualizar, apagar, estatísticas) e depois aplica carga de 50 usuários simultâneos.
- **Dados que sobrevivem a falhas:** no Kubernetes, um registro foi gravado pela API, o Pod do banco foi apagado à força, o cluster o recriou sozinho e **o dado continuava lá**, provando que o volume persistente funciona.
- **Escala com critério:** a API (sem estado) roda com 3 réplicas e um HPA cria até 5 Pods sob carga e os remove quando ela cai; o banco ficou com uma, porque o volume `ReadWriteOnce` não pode ser escrito por dois Pods ao mesmo tempo.

## Limitações (o que ainda não está ligado)

- No `pipeline-labs`, as etapas de **deploy em staging e produção são simuladas**: o pipeline chega até elas, mas só registra a imagem que seria implantada.
- O **cluster Kubernetes é local** e montado à parte; ainda não recebe as imagens geradas pelo CD.
- As credenciais do Kubernetes (`admin`/`admin123`) são **didáticas**, de propósito; em produção viriam de um cofre de segredos.

**Próximo passo:** fechar o ciclo, fazendo o CD aplicar os manifests no cluster com a imagem do SHA recém-publicada (por exemplo com `kubectl set image` ou GitOps com Argo CD).

## Tecnologias

GitHub Actions · Docker / Buildx · Docker Hub · Kubernetes · PostgreSQL · PostgREST · FastAPI · pytest · Locust · Semgrep · Bandit · Safety · Black · Flake8 · GitFlow
