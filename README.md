# Arquitetura e Contrato Técnico: OAT (Open API Tester)

## 1. Visão Geral
O **OAT (Open API Tester)** é uma Plataforma de Governança e Automação de Testes de API baseada em *Configuration as Code*. Ele orquestra testes consumindo contratos oficiais (OpenAPI/Swagger), unificando-os com cenários comportamentais descritos em YAML e compilando o resultado para múltiplos motores de execução (Postman, Newman, Bruno, k6).

---

## 2. Compilação e Governança de Contratos (Reproducibility & Fail-Fast)
Para garantir que a esteira de CI/CD seja previsível, o OAT aplica regras estritas de governança.

* **Fixação de Versão (Pinning):** O OAT não busca "a versão mais recente" do OpenAPI de forma cega, o que quebraria a reprodutibilidade. A versão do contrato é ancorada via *hash* ou *tag* no arquivo de configuração do projeto (`.y2p/config.yaml`). Atualizações de contrato exigem um comando explícito (`oat update`).
* **Validação em Duas Fases:**
  * **Compile-Time:** Mutações com valores *literais* no YAML são validadas estaticamente contra o OpenAPI (ex: enviar `age: "vinte"` num campo `integer` aborta a compilação).
  * **Runtime (JIT Validation):** Campos que utilizam variáveis (`{{client_id}}`) são ignorados na validação estática e validados de forma *Just-In-Time* logo após a resolução da variável em memória.
* **Escape Hatch (Testes Negativos):** Para permitir fluxos focados em garantir o tratamento de erros da API (ex: forçar o envio de um dado inválido para validar um HTTP 400), qualquer requisição suporta a diretiva `skip_validation: true`, desativando a trava de tipagem.

---

## 3. O Modelo Canônico (Contrato de Entidades)
O núcleo da plataforma é a Árvore Sintática Abstrata (AST).

| Entidade | Responsabilidade Arquitetural |
| :--- | :--- |
| **TestSuite** | Agrupador lógico raiz (amarrado a um domínio ou arquivo YAML). |
| **Scenario** | Sequência lógica de negócio. Pode ser executado isoladamente ou incluído por outro. |
| **Step** | Instância de execução que une uma `Operation` a dados dinâmicos. |
| **Operation** | Contrato HTTP estático e imutável, derivado estritamente do OpenAPI. |
| **Mutation** | Modificador JIT. Sobrescreve *headers*, *path params* ou payload dinâmico. |
| **Assertion** | Regra de avaliação funcional pós-execução (ex: validação de status ou JSONPath). |
| **Extractor** | Mecanismo de captura de dados da resposta para retroalimentar o `DataState`. |
| **DataState** | Gerenciador de estado em memória (isolado ou compartilhado) e precedência de variáveis. |

---

## 4. O Pipeline de Execução (Ciclo de Vida do Step)
A ordem de operações é estrita e linear:

1. **Carregamento:** A `Operation` base é carregada do OpenAPI.
2. **Mutação:** As `Mutations` literais e marcações de variáveis descritas no YAML são aplicadas à estrutura da requisição.
3. **Resolução de Variáveis:** Busca de chaves (`{{token}}`) no `DataState` (hierarquia: `Step` > `Local` > `Global`).
4. **Validação JIT (Step 3.5):** O motor valida os dados dinâmicos recém-resolvidos contra o JSON Schema do OpenAPI (a menos que `skip_validation: true` esteja ativo).
5. **Dispatch:** A requisição HTTP é disparada.
6. **Asserção:** As `Assertions` validam o *Response*.
7. **Extração:** Os `Extractors` capturam dados via JSONPath (Fail-fast: se falhar, aborta o `Scenario`).
8. **Atualização de Estado:** O `DataState` recebe os dados.

---

## 5. Hierarquia de Estado, Precedência e Segurança
A precedência prioriza sempre o escopo mais interno para o externo (**Step > Local > Global**).

* **Global (TestSuite):** Imutável durante a execução. Armazena segredos e URLs.
* **Local (Scenario):** Nasce e morre com o Scenario. Armazena dados de negócio extraídos.
* **Step (Transitório):** Nasce e morre com a requisição (ex: timestamps calculados na hora).

**Política de Observabilidade e Segurança:**
* **`--dump-state`:** A flag de *debug* de CLI exporta para arquivo local **exclusivamente** os escopos `Step` e `Local`. O estado `Global` nunca toca o disco durante o dump.
* **Logs de Execução (Console):** Durante execuções em CI/CD, qualquer variável originada do escopo `Global` sofre redação automática (ex: `Bearer ***`) antes de ser impressa no *stdout*.

---

## 6. Composição (Includes) e Teardown
O OAT prevê composição segura via Grafo Acíclico Direcionado (DAG) validado em tempo de compilação, impedindo *loops* infinitos (A inclui B que inclui A).

```yaml
scenarios:
  - name: "Criar Pedido Completo"
    include:
      - scenario: "autenticar_usuario_admin" 
      - scenario: "cadastrar_novo_cliente"   
    steps:
      - name: "Efetivar Compra"
        operation: "POST /orders"
        mutations:
          headers:
            # Prefixo automático de namespace para evitar colisões
            Authorization: "Bearer {{autenticar_usuario_admin.token}}"
          body:
            client_id: "{{cadastrar_novo_cliente.client_id}}"
