# KubeManager

Aplicação web para gerir um cluster **Kubernetes** (MicroK8s) e as máquinas virtuais **Proxmox** onde corre, a partir de um único painel. Desenvolvida no Trabalho Laboratorial nº 2 da unidade curricular de Laboratório de Tecnologias de Informação (LTI), por Martim Ribeiro e Fábio Nunes.

Relatório completo: [RELATORIO.md](RELATORIO.md). Enunciado: [LTI 2526 TL2 - Kubernetes.pdf](LTI%202526%20TL2%20-%20Kubernetes.pdf).

## Funcionalidades

- Login no Proxmox com utilizador e palavra-passe (autenticação por ticket).
- Dashboard com métricas de nós e pods em tempo real (Metrics Server).
- Gestão de Namespaces, Pods (incluindo logs), Deployments (com escalonamento), Services, Ingresses e Secrets.
- Geração de certificados autoassinados para Ingresses TLS.
- Editor YAML para consultar e alterar recursos diretamente.
- Listagem de eventos e nós do cluster, e gestão de vários clusters.
- Máquinas virtuais Proxmox: listagem, arranque e encerramento. A API também suporta clonagem e remoção.

## Tecnologias

- **Backend**: .NET 9 Web API, KubernetesClient, YamlDotNet, Swagger.
- **Frontend**: página única em `wwwroot/index.html` com Tailwind CSS.
- **Infraestrutura**: MicroK8s em VMs Proxmox.

## Configuração

Em `appsettings.json`:

- `Proxmox:BaseUrl`: endereço da API do Proxmox (`https://<host>:8006/api2/json/`).
- `Kubernetes:ConfigPath`: caminho do kubeconfig do cluster (por defeito `k8s-config.yaml`).
- `Kubernetes:CurrentContext`: contexto a usar (por defeito `microk8s`).

## Executar

```bash
dotnet run
```

A aplicação fica em `http://localhost:5185`. Em desenvolvimento, a documentação Swagger está em `/swagger`.

## API

Todos os endpoints estão em `/api/<controller>`: `auth`, `cluster`, `config`, `deployments`, `events`, `ingresses`, `namespaces`, `nodes`, `pods`, `services`, `k8ssecrets`, `vms` e `yaml`.

## Estrutura

```text
Controllers/   Endpoints REST
Services/      AuthService, KubernetesService, ProxmoxService
Models/        DTOs
wwwroot/       Frontend
```
