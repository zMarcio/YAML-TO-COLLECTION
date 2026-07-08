A governança do projeto segue a estrutura de Vault do Obsidian para garantir que a IA e os engenheiros possuam contexto isolado e verificável. É necessário atualizar TODOS esses arquivos quando finalizar as implementações

multimedia-converter-vault/  
│  
├── 00-project-charter/      \# Visão da Plataforma, Tech Stack (Next.js, Redis, FFmpeg)  
├── 01-product/              \# PRD, User Stories (Upload drag & drop, download de PNG)  
├── 02-domain/               \# DDD: MediaFile, ConversionJob, Aggregates  
├── 03-specifications/       \# Epics (EPIC-PDF, EPIC-VIDEO), Tasks, RFCs de filas  
├── 04-architecture/         \# Next.js App Router BFF, Worker Nodes Dockerizados  
├── 05-data/                 \# Schemas do Redis, Storage (S3/Vercel Blob)  
├── 06-security/             \# Assinatura de URLs, Rate Limiting, Prevenção de DDoS  
├── 07-quality/              \# Definições de E2E (Cypress/Playwright), Unitários (Vitest)  
├── 08-observability/        \# Logs de conversão, Métricas de Worker via Datadog/Prometheus  
├── 09-infra/                \# CI/CD (GitHub Actions), K8s/ECS para Workers pesados  
├── 10-implementation/       \# Diários de dev, logs de rastreabilidade  
├── 11-ai-context/           \# Prompts de contexto para IA, System Instructions  
└── 99-templates/            \# Templates para ADRs, Tasks e Bug Reports

## **3\. Fases Obrigatórias (SDD Flow Aplicado)**

### **FASE 1 e 2 — Produto e Domain Model (DDD)**

A plataforma é modelada através de *Bounded Contexts* para separar as preocupações:

* **Ingestion Context:** Lida com a recepção do arquivo. *Entidade:* UploadSession.  
* **Processing Context:** Gerencia as filas assíncronas (BullMQ/Redis). *Aggregate Root:* ConversionJob (Estado: Pending, Processing, Completed, Failed).  
* **Delivery Context:** Responsável por empacotar (ZIP) e gerar URLs assinadas. *Value Object:* SignedDownloadLink.

### **FASE 3 e 4 — Especificação e Arquitetura**

| Módulo | Arquitetura / Ferramenta | Restrições e Contratos (Spec)   |
| :---- | :---- | :---- |
| Frontend (UI) | Next.js, TailwindCSS, React Hook Form | Gerenciamento de estado otimizado, sem invenção de componentes (usar sistema de design aprovado). |
| Backend (BFF) | Next.js Route Handlers (API) | Apenas validação e enfileiramento. NUNCA processar arquivos pesados na thread do Next.js. |
| Workers (Processamento) | Node.js \+ BullMQ \+ FFmpeg / Sharp / pdf2pic | Isolamento total. O worker deve reportar progresso via Redis/PubSub. |

## **4\. Regras Obrigatórias de Execução**

### **Rastreabilidade de Código (Rule 6 & 7\)**

Nenhum arquivo ou função principal pode ser criado sem a assinatura de especificação. Exemplo para um Route Handler no Next.js:

/\*\*  
 \* @spec: TASK-402 (Upload Session Init)  
 \* @epic: EPIC-01 (Core Ingestion)  
 \* @phase: PHASE-4 (Arquitetura & API)  
 \* @description: Inicializa a sessão de upload e retorna URL assinada do S3.  
 \*/  
export async function POST(request: Request) {  
    // Implementação obrigatoriamente validada no PRD e ADRs  
}

**Padrão de Commit Exigido:** \[TASK-402\] feat: implementa endpoint de inicializacao de upload via s3

### **Tooling e Qualidade (Rule 4 & 5\)**

* **Linting & Formatting:** Validação estrita via CLI utilizando ESLint e Prettier integrados ao Next.js e aos Workers.  
* **Definition of Ready (DoR):** A task de conversão de vídeo, por exemplo, só pode ser iniciada se a API do FFmpeg, os tipos de entrada esperados e o Bounded Context estiverem definidos no Vault.  
* **Definition of Done (DoD):** Pipeline CI/CD aprovada, testes unitários para os conversores (ex: testar conversão Sharp de SVG para PNG) rodando com sucesso no terminal (npm run test), sem alucinações de schema.

## **5\. AI Context Rules Aplicadas**

Agentes de IA interagindo com este repositório devem respeitar estritamente as restrições arquiteturais. Não é permitido sugerir a instalação de dependências não previstas (ex: não sugerir bibliotecas de processamento em Python se a stack definida for Node.js/FFmpeg). Todas as interações devem ler os arquivos do Vault (01-product até 04-architecture) antes de propor qualquer código de componente React ou rota de API.

## **6\. Infraestrutura e Observabilidade (Fase 7 e 8\)**

Para garantir a estabilidade do *Engineering OS*, a infraestrutura da plataforma será dividida:

1. **Frontend & API (Vercel):** Deploy contínuo com rollback facilitado.  
2. **Workers (Docker/Kubernetes):** Processamento pesado isolado.  
3. **Observabilidade:** Tracing distribuído entre o Next.js e os Workers para rastrear o ciclo de vida completo do ConversionJob (Logs estruturados associados ao JobID).

*Nenhuma implantação deve ocorrer fora das automações estabelecidas no diretório 09-infra.*
