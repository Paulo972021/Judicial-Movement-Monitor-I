<div align="center">

# Judicial Movement Monitor I

### Automação web resiliente para consulta, triagem textual e exportação estruturada de movimentações

<br>

<img src="https://img.shields.io/badge/Python-Automation-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/Selenium-Web%20Automation-43B02A?style=for-the-badge&logo=selenium&logoColor=white" />
<img src="https://img.shields.io/badge/pandas-Data%20Processing-150458?style=for-the-badge&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/Excel-Structured%20Output-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" />

<br><br>

**Python • RPA • Automação Web • Processamento em Lote • Logs • Rastreabilidade**

<br>

> Case técnico apresentado de forma anonimizada.  
> A demonstração pública utiliza somente dados fictícios e não acessa o ambiente operacional original.

</div>

---

## Visão geral

O **Judicial Movement Monitor I** é um case de automação Python desenvolvido para estruturar um fluxo recorrente de consulta, coleta e triagem de movimentações exibidas em uma interface web.

A solução interna analisada recebe uma lista de registros por arquivo Excel, executa consultas automatizadas, coleta movimentações disponíveis, padroniza os textos retornados, identifica termos configuráveis, seleciona ocorrências mais recentes e produz arquivos consolidados para revisão posterior.

Além da automação principal, o projeto incorpora mecanismos voltados à operação real, como:

- tratamento de falhas;
- retentativas;
- reinício controlado do navegador;
- execução paralela moderada;
- logging;
- interrupção segura;
- coordenação entre automações por arquivos de lock.

A versão pública deste repositório foi planejada como uma demonstração segura, desacoplada da integração original e baseada exclusivamente em dados fictícios.

---

## Problema

Fluxos de consulta recorrente em interfaces web podem exigir:

- navegação repetitiva;
- processamento de múltiplos registros;
- revisão manual de textos extensos;
- identificação de ocorrências relevantes;
- consolidação dos resultados em planilhas;
- acompanhamento de falhas durante a execução.

Quando esse processo é realizado manualmente, há maior esforço operacional, menor rastreabilidade e risco de perder informações já coletadas caso a atividade seja interrompida.

---

## Solução desenvolvida

Foi desenvolvida uma automação em Python para executar consultas em lote, capturar movimentações apresentadas em interface web e transformar os resultados em informações estruturadas para análise posterior.

A solução realiza:

1. leitura de uma lista de registros a partir de Excel;
2. execução automatizada das consultas em navegador;
3. coleta das movimentações retornadas;
4. padronização textual;
5. localização de termos configuráveis e seus contextos;
6. seleção das ocorrências mais recentes;
7. exportação dos resultados para Excel;
8. registro da execução em logs;
9. preservação dos dados já coletados após interrupção;
10. coordenação com outras automações por arquivos de lock.

---

## Funcionalidades comprovadas na versão analisada

| Capacidade | Implementação identificada |
|---|---|
| Entrada estruturada | Leitura de lista de registros a partir de planilha Excel |
| Automação web | Navegação e interação com interface utilizando Selenium |
| Processamento em lote | Execução de múltiplas consultas com paralelismo moderado |
| Recuperação de falhas | Retentativas e reinício controlado do navegador |
| Extração de movimentações | Coleta de data e descrição dos registros retornados |
| Padronização textual | Normalização de textos antes da aplicação dos filtros |
| Triagem configurável | Identificação de termos definidos e captura de contexto textual |
| Seleção temporal | Escolha da ocorrência mais recente por registro consultado |
| Exportação | Geração de arquivos Excel com dados consolidados |
| Logging | Registro da execução e de exceções |
| Interrupção segura | Preservação dos dados já coletados após solicitação de parada |
| Coordenação operacional | Uso de locks para reduzir conflito entre automações simultâneas |

---

## Fluxo da solução

<div align="center">

<img src="./assets/architecture.svg" alt="Fluxo do Judicial Movement Monitor" width="100%" />

</div>

```text
Arquivo Excel de entrada
        ↓
Preparação da lista de consultas
        ↓
Controle de execução e locks
        ↓
Navegação automatizada
        ↓
Coleta das movimentações
        ↓
Padronização textual
        ↓
Localização de termos configuráveis
        ↓
Seleção dos registros mais recentes
        ↓
Exportação Excel e logs
```

---

## Fluxo de robustez operacional

Além do caminho principal, a solução foi construída considerando falhas e interrupções:

```text
Falha ao carregar a página
        → nova tentativa

Falha durante a consulta
        → reinício controlado do navegador

Solicitação de parada
        → interrupção de novas consultas
        → preservação dos dados já coletados
        → execução do pós-processamento possível

Outra automação em execução
        → verificação de lock
        → espera controlada
        → tratamento de lock órfão, quando aplicável
```

---

## Diferenciais técnicos

### Automação orientada à operação real

O projeto não se limita a automatizar interações em uma página. A solução considera cenários de falha, interrupção, execução simultânea e necessidade de rastreabilidade.

### Preservação dos resultados coletados

Quando a execução precisa ser interrompida, os dados já obtidos podem seguir para pós-processamento e geração de saída, reduzindo perda de trabalho realizado.

### Coordenação entre automações

O controle por arquivos de lock demonstra preocupação com rotinas executadas em ambiente compartilhado, evitando conflitos entre processos simultâneos.

### Processamento estruturado dos resultados

Os registros coletados são normalizados, filtrados e organizados em arquivos tabulares, tornando a saída utilizável em revisão operacional e análises posteriores.

### Concorrência controlada

A automação implementa processamento paralelo moderado, equilibrando velocidade de execução e estabilidade dos recursos utilizados.

---

## Tecnologias utilizadas

### Automação e execução

<div>

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white" />
<img src="https://img.shields.io/badge/ThreadPoolExecutor-Parallel%20Processing-6C63FF?style=flat-square" />

</div>

<br>

### Dados e exportação

<div>

<img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" />
<img src="https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white" />

</div>

<br>

### Rastreabilidade e controle operacional

<div>

<img src="https://img.shields.io/badge/Logging-Execution%20Traceability-1F6FEB?style=flat-square" />
<img src="https://img.shields.io/badge/Locks-Process%20Coordination-30363D?style=flat-square" />
<img src="https://img.shields.io/badge/Retry-Failure%20Recovery-F1B64B?style=flat-square" />

</div>

<br>

### Componente complementar identificado na versão interna

<div>

<img src="https://img.shields.io/badge/Whisper-Audio%20Recognition-412991?style=flat-square" />
<img src="https://img.shields.io/badge/librosa-Audio%20Processing-FF6F00?style=flat-square" />
<img src="https://img.shields.io/badge/FFmpeg-Media%20Processing-007808?style=flat-square&logo=ffmpeg&logoColor=white" />

</div>

O componente de reconhecimento de áudio identificado na automação interna atua como apoio em uma etapa da interação web. Ele **não representa transcrição de audiências, análise jurídica de áudio ou processamento semântico de conteúdo judicial falado** e não integra a demonstração pública.

---

## Arquitetura identificada na versão interna

A análise da versão vigente identificou a seguinte organização funcional:

```text
Projeto interno analisado
│
├── main.py
│   └── Orquestração principal, navegador, execução em lote,
│       processamento, exportação e parada controlada
│
├── config.py
│   └── Configurações e caminhos de execução
│
├── filter.py
│   └── Localização de termos e seleção temporal
│
├── format.py
│   └── Padronização e transformação tabular
│
├── logger_utils.py
│   └── Registro da execução e exceções
│
└── sinal_vermelho.py
    └── Coordenação entre automações por arquivos de lock
```

### Regra de versionamento considerada

Na análise original do projeto, arquivos com sufixo numérico ou marcados como antigos foram tratados exclusivamente como histórico.

Por esse motivo, funcionalidades identificadas apenas em versões anteriores não são apresentadas neste README como capacidades atuais.

---

## Funcionalidades históricas não declaradas como atuais

Os seguintes recursos foram identificados somente em versões anteriores do projeto e, portanto, **não fazem parte da apresentação da versão vigente**:

- persistência em SQLite;
- histórico cumulativo de consultas;
- painel Tkinter de acompanhamento;
- pausa e retomada por interface visual;
- exportações adicionais de status;
- watchdog com tempo máximo por registro.

Essa separação é importante para garantir que o portfólio represente apenas funcionalidades efetivamente sustentadas pela versão atual analisada.

---

## O que o projeto não declara realizar

Este case não declara possuir:

- transcrição de audiências;
- análise de depoimentos;
- NLP jurídico;
- classificação jurídica automática;
- extração semântica de decisões;
- geração de resumos jurídicos por IA;
- métricas comprovadas de produtividade;
- taxa real de sucesso;
- economia de tempo mensurada;
- execução pública conectada ao ambiente original.

---

## Demonstração pública

A pasta [`demo/`](./demo/) contém uma apresentação visual segura do fluxo do projeto.

### Conteúdo demonstrativo

```text
demo/
├── index.html
├── execution_log_fake.txt
└── data/
    ├── input_processes.csv
    ├── movements.csv
    └── expected_output.csv
```

### O que a demonstração ilustra

- recebimento de itens fictícios;
- processamento simulado das consultas;
- localização de termos demonstrativos;
- geração de saída consolidada;
- painel de logs fictícios.

### Como executar

Abra localmente o arquivo:

```text
demo/index.html
```

Depois clique em:

```text
Executar demonstração
```

A tela apresentará uma simulação visual do fluxo, sem consultar páginas externas, sem executar integrações reais e sem utilizar dados operacionais.

---

## Exemplo de dados fictícios

### Entrada

| Item | Referência | Descrição |
|---|---|---|
| DEMO-001 | ITEM-DEMO-001 | Consulta fictícia A |
| DEMO-002 | ITEM-DEMO-002 | Consulta fictícia B |
| DEMO-003 | ITEM-DEMO-003 | Consulta fictícia C |

### Saída consolidada

| Item | Data | Movimentação | Termo | Status |
|---|---|---|---|---|
| DEMO-001 | 10/05/2026 | Registro fictício contendo TERMO_A para demonstração | TERMO_A | Encontrado |
| DEMO-002 | 12/05/2026 | Registro fictício sem ocorrência relevante | - | Sem ocorrência |
| DEMO-003 | 13/05/2026 | Registro fictício contendo TERMO_B em contexto demonstrativo | TERMO_B | Encontrado |

Todos os registros acima são fictícios e existem exclusivamente para apresentação do fluxo da solução.

---

## Exemplo de log demonstrativo

```text
[DEMONSTRAÇÃO] INFO  | Início da execução local fictícia
[DEMONSTRAÇÃO] INFO  | 3 itens carregados para processamento
[DEMONSTRAÇÃO] INFO  | DEMO-001 processado | TERMO_A identificado
[DEMONSTRAÇÃO] INFO  | DEMO-002 processado | nenhuma ocorrência
[DEMONSTRAÇÃO] INFO  | DEMO-003 processado | TERMO_B identificado
[DEMONSTRAÇÃO] INFO  | Saída fictícia consolidada gerada
[DEMONSTRAÇÃO] INFO  | Fim da execução demonstrativa
```

---

## Segurança e confidencialidade

Este projeto é apresentado como um case técnico anonimizado.

A versão pública **não disponibiliza**:

- números processuais reais;
- movimentações reais;
- URLs do ambiente original;
- seletores utilizados na automação operacional;
- caminhos locais ou corporativos;
- arquivos de configuração produtivos;
- logs de execução real;
- planilhas reais de entrada ou saída;
- arquivos de áudio reais;
- mecanismos operacionais de verificação;
- credenciais, tokens ou cookies;
- código conectado ao ambiente original.

Todo material demonstrativo utiliza dados artificiais e tem finalidade exclusivamente profissional.

---

## Publicação segura

Antes de qualquer publicação futura de código relacionado a este case, devem ser verificados:

- arquivos `.env`;
- arquivos de configuração;
- tokens, cookies ou credenciais;
- URLs e seletores;
- planilhas reais;
- arquivos de áudio;
- screenshots;
- logs;
- downloads;
- caminhos pessoais ou corporativos;
- arquivos históricos ou compilados.

A eventual implementação pública deverá utilizar somente:

- página mockada;
- dados fictícios;
- filtros genéricos;
- exportações locais;
- exemplos sem relação com o ambiente real.

---

## Estrutura pública recomendada

```text
judicial-movement-monitor/
│
├── README.md
├── PORTFOLIO_CARD.md
├── REPO_SETUP.md
├── .gitignore
│
├── assets/
│   ├── architecture.svg
│   └── demo.gif
│
├── docs/
│   ├── architecture.md
│   ├── security.md
│   └── publication-roadmap.md
│
└── demo/
    ├── README.md
    ├── index.html
    ├── execution_log_fake.txt
    └── data/
        ├── input_processes.csv
        ├── movements.csv
        └── expected_output.csv
```

---

## Roadmap de evolução pública

### Apresentação visual

- [x] Definir o posicionamento profissional do case.
- [x] Criar documentação inicial segura.
- [x] Preparar interface demonstrativa fictícia.
- [x] Criar dados fictícios de entrada e saída.
- [x] Criar diagrama inicial da arquitetura.
- [ ] Gravar GIF da execução da demonstração.
- [ ] Inserir preview visual do GIF neste README.

### Implementação pública segura

- [ ] Criar módulo Python que leia apenas os dados fictícios.
- [ ] Implementar normalização textual demonstrativa.
- [ ] Implementar busca por termos genéricos.
- [ ] Implementar seleção de ocorrência mais recente.
- [ ] Gerar exportação local demonstrativa.
- [ ] Criar logging estruturado.
- [ ] Criar testes unitários dos componentes públicos.

### Evolução técnica interna não publicada

- [ ] Revisar separação de responsabilidades atualmente concentradas no orquestrador.
- [ ] Criar configuração externa segura.
- [ ] Estruturar testes automatizados.
- [ ] Melhorar observabilidade da execução.
- [ ] Manter integrações operacionais e dados reais fora do repositório público.

---

## Valor profissional demonstrado

O **Judicial Movement Monitor** evidencia experiência em:

- desenvolvimento de automações web com Python;
- interação controlada com interfaces dinâmicas;
- execução em lote;
- tratamento e recuperação de falhas;
- extração e transformação de dados textuais;
- exportação estruturada para Excel;
- logging e rastreabilidade;
- interrupção segura;
- coordenação entre rotinas automatizadas;
- proteção de dados e publicação responsável de cases técnicos.

O diferencial do projeto está na preocupação com confiabilidade operacional: a solução foi construída não apenas para executar consultas, mas também para lidar com falhas, preservar resultados e produzir saídas utilizáveis para análise posterior.


---

<div align="center">

### Automação web resiliente para processos rastreáveis e resultados estruturados

<br>

<img src="https://img.shields.io/badge/Python-Developer-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/RPA-Automation-6C63FF?style=for-the-badge" />
<img src="https://img.shields.io/badge/Data-Processing-1F6FEB?style=for-the-badge" />

<br><br>

**Python • Selenium • Dados • Logs • Confiabilidade Operacional**

</div>
