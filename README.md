# KubeManager

Aplicação web para gerir um cluster **Kubernetes** (MicroK8s) e as máquinas virtuais **Proxmox** a partir de um único painel.

Trabalho Laboratorial nº 2 (TL2) da unidade curricular de **Laboratório de Tecnologias de Informação (LTI)**, Engenharia Informática, Politécnico de Leiria, 2025/26. Grupo 7.

| Autor | Número |
| :--- | :--- |
| Martim Ribeiro | 2231018 |
| Fábio Nunes | 2231014 |

Documentos:

- Relatório: [RELATORIO.md](RELATORIO.md)
- Enunciado: [LTI 2526 TL2 - Kubernetes.pdf](LTI%202526%20TL2%20-%20Kubernetes.pdf) ([versão Markdown](LTI%202526%20TL2%20-%20Kubernetes.md))
- Ficha de apoio: [LTI 2526 L5 Kubernetes.pdf](LTI%202526%20L5%20Kubernetes.pdf)

---

## Índice

- [Funcionalidades](#funcionalidades)
- [Arquitetura](#arquitetura)
- [Tecnologias](#tecnologias)
- [Requisitos](#requisitos)
- [Preparar o cluster MicroK8s](#preparar-o-cluster-microk8s)
- [Configuração](#configuração)
- [Executar](#executar)
- [Utilização](#utilização)
- [API REST](#api-rest)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Segurança](#segurança)

---

## Funcionalidades

**Kubernetes**

- **Dashboard** com métricas de CPU e memória de nós e pods em tempo real (Metrics Server), com cache de 5 segundos.
- **Vários clusters**: guardar, escolher e remover kubeconfigs. O kubeconfig pode ser colado ou obtido diretamente a partir de um IP e porta.
- **Nós**: listagem e alteração do papel (role) de cada nó.
- **Namespaces**: listar, criar e remover.
- **Pods**: listar, criar, remover e consultar logs.
- **Deployments**: listar, criar, remover e escalar (alterar o número de réplicas).
- **Services**: listar, criar e remover.
- **Ingresses**: listar, criar e remover, incluindo Ingresses TLS.
- **Secrets**: listar, criar, remover e gerar certificados TLS autoassinados.
- **Eventos** do cluster.
- **Editor YAML** para consultar e alterar qualquer recurso diretamente.

**Proxmox**

- Login com utilizador e palavra-passe (autenticação por ticket e token CSRF).
- Máquinas virtuais: listagem, arranque e encerramento.
- A API também suporta clonagem e remoção de VMs (ainda sem botão na interface).

---

## Arquitetura

```text
  Browser (wwwroot/index.html)
        │  fetch /api/...   cabeçalhos: X-K8s-Cluster, X-PVE-Ticket, X-PVE-CSRF, X-PVE-Url
        ▼
  KubeManager.API (.NET 9 Web API)
        ├── KubernetesService ──► API do Kubernetes (MicroK8s), via kubeconfig do cluster escolhido
        ├── AuthService ────────► Proxmox /access/ticket
        └── ProxmoxService ─────► API do Proxmox (/api2/json)
```

- O frontend envia o cluster ativo no cabeçalho `X-K8s-Cluster`. O backend carrega o kubeconfig correspondente da pasta `clusters/` e guarda o cliente em cache.
- Depois do login, o frontend envia o ticket do Proxmox nos cabeçalhos `X-PVE-*`. O backend reencaminha-o como cookie `PVEAuthCookie` e cabeçalho `CSRFPreventionToken`.
- Um middleware global converte exceções numa resposta `400` com `{ "message": "..." }`.

---

## Tecnologias

| Camada | Tecnologia |
| :--- | :--- |
| Backend | .NET 9 Web API, [KubernetesClient](https://github.com/kubernetes-client/csharp) 15, YamlDotNet 16, Swashbuckle (Swagger) |
| Frontend | Página única em HTML e JavaScript com Tailwind CSS |
| Infraestrutura | MicroK8s em Ubuntu 24.04 LTS, Proxmox VE |

---

## Requisitos

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- Cluster MicroK8s acessível a partir da máquina onde corre a aplicação
- (Opcional) Servidor Proxmox VE, para a gestão de VMs

---

## Preparar o cluster MicroK8s

Infraestrutura usada no trabalho:

| Máquina | vCPUs | RAM | Disco | Hostname |
| :--- | :---: | :---: | :---: | :--- |
| Master | 2 | 4 GB | 50 GB | kmaster |
| Worker 1 | 2 | 2 GB | 50 GB | kworker1 |
| Worker 2 | 2 | 2 GB | 50 GB | kworker2 |

1. Instalar o MicroK8s em cada máquina:

   ```bash
   sudo snap install microk8s --classic
   ```

2. No master, gerar o comando de junção e executá-lo em cada worker:

   ```bash
   microk8s add-node
   ```

3. No master, ativar os addons:

   ```bash
   microk8s enable metrics-server ingress dns hostpath-storage
   ```

4. Exportar o kubeconfig:

   ```bash
   microk8s config > k8s-config.yaml
   ```

---

## Configuração

Ficheiro `appsettings.json`:

| Chave | Descrição |
| :--- | :--- |
| `Proxmox:BaseUrl` | Endereço da API do Proxmox, por exemplo `https://<host>:8006/api2/json/` |
| `Kubernetes:ConfigPath` | Caminho do kubeconfig por defeito (`k8s-config.yaml`) |
| `Kubernetes:CurrentContext` | Contexto a usar (`microk8s`) |

Os clusters adicionados pela interface ficam guardados em `clusters/<nome>.yaml`, junto ao executável.

---

## Executar

```bash
git clone https://github.com/MartimRibeir0/KubeManager.git
cd KubeManager
dotnet run
```

- Aplicação: `http://localhost:5185`
- Swagger (apenas em Development): `http://localhost:5185/swagger`

Também se pode abrir `KubeManager.API.csproj` no Visual Studio e executar.

---

## Utilização

1. Abrir `http://localhost:5185`.
2. Adicionar um cluster: colar o conteúdo de `k8s-config.yaml`, ou indicar o IP e a porta de onde o kubeconfig é servido.
3. Escolher o cluster ativo. O dashboard e as restantes páginas passam a usar esse cluster.
4. Para gerir VMs, fazer login com as credenciais do Proxmox (por exemplo `root@pam`).

---

## API REST

Todos os endpoints estão em `/api`. Os pedidos ao Kubernetes aceitam o parâmetro `ns` (namespace) quando se aplica.

| Recurso | Método | Endpoint | Descrição |
| :--- | :--- | :--- | :--- |
| Auth | POST | `/api/auth/login` | Login no Proxmox, devolve ticket e token CSRF |
| Cluster | GET | `/api/cluster` | Dados do dashboard (nós, pods, métricas) |
| Config | GET | `/api/config/fetch-yaml?ip=&port=` | Obter kubeconfig por HTTP |
| | GET | `/api/config/clusters` | Listar clusters guardados |
| | POST | `/api/config/clusters` | Guardar cluster (`name`, `yaml`) |
| | DELETE | `/api/config/clusters/{name}` | Remover cluster |
| Nodes | GET | `/api/nodes` | Listar nós |
| | PUT | `/api/nodes/{name}/role` | Alterar papel do nó |
| Namespaces | GET, POST | `/api/namespaces` | Listar e criar |
| | DELETE | `/api/namespaces/{name}` | Remover |
| Pods | GET, POST | `/api/pods` | Listar e criar |
| | DELETE | `/api/pods/{name}` | Remover |
| | GET | `/api/pods/{name}/logs` | Logs do pod |
| Deployments | GET, POST | `/api/deployments` | Listar e criar |
| | DELETE | `/api/deployments/{name}` | Remover |
| | PATCH | `/api/deployments/scale` | Escalar réplicas |
| Services | GET, POST | `/api/services` | Listar e criar |
| | DELETE | `/api/services/{name}` | Remover |
| Ingresses | GET, POST | `/api/ingresses` | Listar e criar |
| | DELETE | `/api/ingresses/{name}` | Remover |
| Secrets | GET, POST | `/api/k8ssecrets` | Listar e criar |
| | DELETE | `/api/k8ssecrets/{name}` | Remover |
| | POST | `/api/k8ssecrets/generate-self-signed` | Gerar certificado TLS autoassinado |
| Events | GET | `/api/events` | Eventos do cluster |
| YAML | GET | `/api/yaml/{resource}/{name}` | Obter YAML de um recurso |
| | PUT | `/api/yaml/{resource}/{name}` | Aplicar YAML alterado |
| VMs | GET | `/api/vms` | Listar VMs do Proxmox |
| | POST | `/api/vms/{node}/{vmid}/action` | Arrancar ou encerrar |
| | POST | `/api/vms/{node}/{vmid}/clone` | Clonar VM |
| | DELETE | `/api/vms/{node}/{vmid}` | Remover VM |

Documentação completa e testes no Swagger (`/swagger`).

---

## Estrutura do projeto

```text
Controllers/        Endpoints REST, um controller por recurso
Models/             DTOs (AuthDtos, KubernetesDtos, ProxmoxDtos)
Services/
  AuthService.cs        Login no Proxmox por ticket
  KubernetesService.cs  Operações no cluster, cache de clientes e métricas
  ProxmoxService.cs     Operações nas VMs
wwwroot/index.html  Frontend (SPA)
Program.cs          Registo de serviços e middleware
appsettings.json    Configuração
```

---

## Segurança

Projeto académico, pensado para uma rede de laboratório.

- A aplicação aceita qualquer certificado HTTPS do Proxmox, para funcionar com certificados autoassinados.
- A API não tem autenticação própria. Qualquer pessoa com acesso à porta pode usar o cluster configurado.
- Os kubeconfigs ficam guardados em texto simples na pasta `clusters/`.
- Não colocar credenciais reais em `appsettings.json` num repositório público.
