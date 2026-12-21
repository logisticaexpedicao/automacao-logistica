**Documento de implementação da automação para Logística Inversa**

* **Responsável técnico:** Brian Teixeira de Faria Gonçalves (Analista de Sistemas)

* **Princípios:** agendamento semiautomático, gestão, visualização e operação multiusuário segura.

* **Ferramentas:** Google Sheets, Google Apps Script (`HtmlService` e JavaScript), Visual Studio Code (`clasp`) e Git.

**1. Visão Geral**

**1.1 Objetivo do Sistema**

Substituir a análise manual de agenda, cubagem de veículos, zoneamento geográfico e cálculo de fretes de transferência por um sistema operacional diário e contínuo, equipado com uma interface Front-end própria (`HtmlService`) para uso simultâneo por **dois ou mais operadores** da Logística ao longo de todo o expediente.

**1.2 Regras de Negócio**

**1.2.1 Tipos de OS**

* **Retiradas padrão:** retorno de equipamentos à empresa.

* **Retiradas por inadimplência:** criada por falta de pagamento. Tentativa de retorno de equipamentos à empresa. Pode ser realizada ou não, dependendo do pagamento ou vontade do cliente.

* **Transferência de equipamento:** coletar o equipamento em um local e transferir a outro.

**1.2.2 Quantidade máxima de serviços de retirada por região**

* **São Paulo (`MLTA`):** 9

* **Rio de Janeiro (`GRR`):** 8

* **Campinas (`LCRA`) e Vale do Paraíba (`RPA`):** 4

*Obs.: Transferências contam como 2, pois há uma parada para coletar e outra para entregar.*

**1.2.3 Capacidade dos carros**

* **Modelo padrão da frota:** VW Saveiro Robust em todas as unidades (Vale do Paraíba/`RPA` possui **extensor de caçamba**).

* **Teto de cubagem (Escala A Oficial):**

  * **Filiais padrão (`MLTA`, `GRR`, `LCRA`):** **6,0 pontos** por veículo/saída.

  * **Vale do Paraíba (`RPA` com extensor):** **8,0 pontos** por veículo/saída.

* **Trava física de camas:** *[PENDENTE DE CONFIRMAÇÃO COM EXPEDIÇÃO ANTES DE CODIFICAR]*

  * A documentação técnica oficial (`DOC-SYS-RET-01` e `Documentação do Projeto` no Drive) estabelece **trava rígida de no máximo 2 camas** por veículo (3 camas nunca cabem, mesmo com extensor).

  * Já o `Estrutura curricular - Formação Logística Inversa.docx` lista combinações com extensor de até `3 camas + 2 cadeiras` (10 pts na Escala A) e `4 camas` (12 pts na Escala A), além de `4 poltronas` sem extensor (8 pts).

  * **Ação obrigatória antes da Fase 1:** validar fisicamente com os líderes de expedição qual lista representa a capacidade real de segurança da Saveiro Robust com e sem extensor e gravar uma única versão na aba `3_PARAMETROS_REGRAS`.

| Categoria | Equipamentos Abrangidos | Pontos (Escala A) | Porte para Taxa (`E`) |
| :--- | :--- | :---: | :---: |
| **Pesado / Cama** | Cama hospitalar (2 manivelas, Fowler elétrica, Hill-Rom) | **3,0 pts** | **R$ 40,00** |
| **Médio** | Poltrona reclinável (manual/automática), cadeira de rodas motorizada/obeso/reclinável, concentrador de oxigênio | **2,0 pts** | **R$ 20,00** |
| **Leve / Itens de mão** | Andador, muleta, bengala, cadeira de banho simples, cadeira de rodas dobrável comum, colchão pneumático, suporte de soro, BIPAP, CPM, joelho | **0,5 pt** | **R$ 0,00** |

* **Referências validadas pela Escala A (teto 6,0 / 8,0 pts):** até 2 camas (6,0 pts); 2 camas + 1 poltrona no Vale com extensor (8,0 pts); 1 cama + 2 poltronas no Vale (7,0 pts); até 3 poltronas isoladas (6,0 pts); 1 cama + até 5 itens de mão (5,5 pts); 2 poltronas + 4 cadeiras simples (6,0 pts).

* **Integração com o limite de serviços (1.2.2):** além da cubagem, o motor respeita o teto de paradas/serviços por região (`MLTA`: 9 | `GRR`: 8 | `LCRA` e `RPA`: 4), contabilizando **transferência como 2 serviços** (coleta + entrega).

**1.2.4 Setorização Geográfica Dinâmica (Zero Dias Fixos)**

As regiões **não seguem dias fixos da semana**. O agrupamento é dinâmico por demanda real e utiliza **arquitetura híbrida de geolocalização** para resposta rápida e baixo consumo de cota:

1. **Prefixos de CEP (DNE — 5 primeiros dígitos, custo zero / 0 ms):** tabela local na aba `3_PARAMETROS_REGRAS` para classificar automaticamente agendamentos comuns (exemplos iniciais: `01000–01599` Centro SP | `04000–04999` Zona Sul SP | `12000–12199` Vale Central Taubaté/Tremembé | `12200–12399` Alto Vale SJC/Jacareí | `20000–20999` Centro/Zona Norte RJ | `22000–22799` Zona Sul/Barra RJ).

2. **Corredores de referência (`RPA`):**

   * *Corredor 1 (Vale Central/Base):* Taubaté, Tremembé, Caçapava, Pindamonhangaba.

   * *Corredor 2 (Alto Vale/Oeste):* São José dos Campos, Jacareí (e extensão Mogi das Cruzes quando aplicável).

   * *Corredor 3 (Vale Histórico/Leste):* Aparecida, Guaratinguetá, Lorena.

   * *Corredor 4 (Extremos / Janela Programada):* Campos do Jordão e Litoral Norte (não misturar Serra/Litoral com eixo Dutra no mesmo dia).

3. **Google Maps nativo (`Maps.newDirectionFinder()`) sob demanda:** acionado **somente** quando for necessário calcular a distância rodoviária real (`D` em km) em **transferência** ou **retirada em outro local** (2 CEPs), sempre com **cache persistente** na aba `4_LOGS_SISTEMA` para nunca reconsultar o mesmo par de CEPs.

4. **Dicionário de cobertura:** cidades fora da lista oficial atendida geram alerta `FORA DE COBERTURA — CONFERIR` e bloqueiam confirmação automática.

**1.2.5 Expediente, Prioridade de Entregas (3 Modos) e Congelamento FIFO**

* **Janela oficial ao cliente:** segunda a sexta-feira, das **08h00 às 17h00** (zero atendimento aos sábados e domingos).

* **Jornada interna de campo:** saída da base entre 08h15 e 08h30; jornada base até 17h24; margem estendida (retorno de rua até ~18h20 / teto de ponto 19h00) aplicável **exclusivamente a dias com entregas**. Retiradas seguem 08h00–17h00 sem penalizar o cliente por excedente.

* **Calendário especial:** bloquear feriados e datas marcadas como `SOMENTE ENTREGA` (ex.: 24/12 e 31/12 sem retiradas; 24/12 exclusivo de entregas).

* **Prazo de atendimento (agenda) e cancelamento:** SLA de agendamento/retorno humano de até **24h úteis** (prazo operacional de janela entre 24h e 48h úteis). Cancelamento sem taxa deve ser avisado com **24h úteis de antecedência** (ou antes do início da rota).

* **Prioridade absoluta das entregas comerciais (3 modos automáticos após extração das 16h30):**

  1. **Dia de Pico Comercial (`SOMENTE ENTREGA`):** bloqueia novas retiradas pesadas na data e lista eventuais coletas afetadas para reagendamento gratuito em lote.

  2. **Dia Moderado (`Backhaul` / Carona de Retorno):** abate o volume entregue no mesmo corredor e encaixa retiradas no caminho de volta.

  3. **Dia de Baixa Venda (Mutirão de Recuperação):** preenche 100% da caçamba priorizando (1) equipamentos críticos em falta na loja, (2) inadimplentes do ROF e (3) contratos encerrados.

* **Congelamento estrito (FIFO):** ao confirmar um agendamento, o GAS grava data e carimbo de hora (`timestamp`) como valores **estáticos** em `1_SOLICITACOES`. Novos agendamentos nunca recalculam datas já prometidas a clientes anteriores.

**1.2.6 Taxas Administrativas e Cálculo de Transferência / Outro Local (2 CEPs)**

**Taxas fixas padrão:**

* Retirada total no mesmo endereço (solicitada até o vencimento): **R$ 0,00**.

* Retirada após o vencimento (a partir de D+1): encaminhar ao **Financeiro** para apuração/alinhamento.

* Retirada parcial (permanência de item no contrato): **R$ 80,00**.

* Reagendamento por insucesso do cliente (08h–17h) ou cancelamento `< 24h`: **R$ 80,00**.

* Insucesso operacional da empresa (imprevisto/chuva/trânsito/atraso): **R$ 0,00** (priorizar remarcação).

* Janela específica (só Manhã ou só Tarde) ou encaixe de urgência: **R$ 200,00**.

* Devolução presencial na unidade: **R$ 0,00**.

* Transferência interna (mesmo endereço / mudança de cômodo — `D = 0 km`): cama/guincho **R$ 80,00** na rota normal (**R$ 200,00** urgência); itens leves móveis podem ser movidos pelo responsável sem custo.

**Fórmula oficial para Transferência e Retirada em Outro Local (2 CEPs):**

Calibrada pela VW Saveiro Robust (`R$ 0,85/km` por trecho → `R$ 1,70/km` ida e volta), com franquia de `10 km` e adicional `E` do item de maior porte:

* **Se `D < 10 km`:** `V_bruto = 80 + E`

* **Se `D ≥ 10 km`:** `V_bruto = 80 + E + (1,70 × D)`

O valor final `V_final` é sempre arredondado **para cima** nos 5 degraus oficiais: **R$ 80 | R$ 100 | R$ 120 | R$ 150 | R$ 200**.

**Tabela oficial auditada pela fórmula:**

| Distância entre CEPs (`D`) | Leve (`E = R$ 0`) | Médio (`E = R$ 20`) | Pesado / Cama (`E = R$ 40`) |
| :--- | :---: | :---: | :---: |
| `< 10 km` | R$ 80,00 | R$ 100,00 | R$ 120,00 |
| `10 km a 11 km` | R$ 100,00 | R$ 120,00 | R$ 150,00 |
| `12 km a 17 km` | R$ 120,00 | R$ 150,00 | R$ 150,00 |
| `18 km a 23 km` | R$ 120,00 | R$ 150,00 | R$ 200,00 |
| `24 km a 29 km` | R$ 150,00 | R$ 150,00 | R$ 200,00 |
| `30 km a 41 km` | R$ 150,00 | R$ 200,00 | R$ 200,00 |
| `> 41 km` (a partir de 42 km) | R$ 200,00 | R$ 200,00 | R$ 200,00 |

* **Condição de confirmação (taxas/transferências):** envio prévio de comprovante **Pix** no WhatsApp (`< 5 MB`).

**Dados Bancários e Chaves Pix Oficiais por Filial (gravar em `3_PARAMETROS_REGRAS`):**

| Filial | Chave Pix / CNPJ | Banco | Agência | Conta Corrente | Razão Social |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **GRR** | `27.459.354/0001-55` | 077 - Banco Inter | `0001` | `11145053-5` | GRR Produtos e Equipamentos Ortopédicos Ltda. |
| **RPA** | `20.258.952/0001-17` | 077 - Banco Inter | `0001` | `11174573-0` | RPA Produtos e Equipamentos Ortopédicos Ltda. |
| **MLTA** | `34.191.121/0001-80` | 077 - Banco Inter | `0001` | `11292235-0` | MLTA Produtos e Equipamentos Ortopédicos Ltda. |
| **LCRA** | `53.437.202/0001-61` | 077 - Banco Inter | `0001` | `33396932-4` | LCRA Produtos e Equipamentos Ortopédicos Ltda. |

*Obs.: o `GeradorMensagens.gs` deve selecionar automaticamente a chave Pix e os dados TED/DOC correspondentes à **Filial** escolhida no formulário, evitando envio de conta de outra unidade.*

**1.2.7 Regras de Comunicação (CRM Acrescente / WhatsApp) e Classificação de Insucesso**

* **Separador invisível Braille (`U+2800` — `"⠀"`):** obrigatório em linhas em branco de todos os templates gerados para evitar que o WhatsApp cole os parágrafos.

* **Limites técnicos da Meta:** texto livre fora da janela de 24h falha com **Erro `131047`** (exige Template Oficial HSM aprovado); mídia/comprovantes acima de **5 MB** (5.242.880 bytes) falham com **Erro `131053`**.

* **Classificação Obrigatória de Retirada / Insucesso (no Painel `HtmlService`):**

  * Sempre que for um reagendamento/tratativa de coleta não concluída, o operador seleciona a **Classificação da Retirada**: `Normal (1ª tentativa)`, `Insucesso do Cliente` ou `Insucesso da Empresa`.

  * A tela exibe automaticamente a **mensagem respectiva já preenchida** com **Nome do Cliente**, **Nova Data Agendada** e — **exclusivamente quando houver cobrança aplicável** — o **valor** e os **dados Pix/bancários da filial correspondente** (lidos de `3_PARAMETROS_REGRAS`).

  * No **`Insucesso da Empresa`** (atraso operacional, manutenção de veículo, chuva/trânsito), o sistema **omite qualquer cobrança/Pix** (evita atrito) e gera um texto acolhedor pedindo desculpas e reafirmando a nova data sem custo extra.

| Classificação no Painel | Taxa Aplicada | Exibe Chave Pix? | Dados Injetados Automaticamente na Mensagem |
| :--- | :--- | :---: | :--- |
| **`Normal (1ª tentativa)`** | R$ 0,00 *(ou R$ 80 se parcial / R$ 200 se janela)* | Somente se taxa > R$ 0 | Nome do Cliente, Data, Endereço, Horário (08h–17h) e Valor/Pix da filial se aplicável. |
| **`Insucesso do Cliente`** | **R$ 80,00** *(ou R$ 200 se pedir janela específica)* | **Sim** | Nome do Cliente, Nova Data, motivo objetivo (ausência/falta de aviso em 08h–17h), Valor e **Chave Pix da filial**. |
| **`Insucesso da Empresa`** | **R$ 0,00** *(isento)* | **Não** | Nome do Cliente, Nova Data, pedido de desculpas pelo imprevisto operacional e garantia de custo zero. |
| **`Transferência / Outro local`** | **R$ 80 a R$ 200** | **Sim** | Nome do Cliente, 2 Endereços, Equipamento(s), `km`, Nova Data, Valor e **Chave Pix da filial**. |

* **Diretriz para a IA do CRM (Cíntia):** quando o cliente informar outro endereço, **não passar valor automático** — explicar que o frete cobria o endereço original e transferir para cálculo humano com retorno em até 24h úteis.

**2. Arquitetura Técnica e Estrutura da Planilha (`GERENCIAMENTO DE RETIRADAS`)**

**2.1 Abas da Planilha Base (Banco Operacional no Google Sheets)**

| Aba | Papel | Colunas / Campos Principais | Quem Manipula |
| :--- | :--- | :--- | :--- |
| **`1_SOLICITACOES`** | Fila mestre **FIFO congelada** de retiradas e transferências. | `ID_Solicitacao` (estável), `Timestamp_FIFO`, `Filial`, `Cliente`, `Contrato`, `Numero_OS_Eloca`, `Chave_Unica` (`Filial+OS`), `Tipo_Operacao`, `Modalidade` (Total/Parcial), `Equipamentos`, `Pontos_Cubagem`, `Qtd_Camas`, `Qtd_Servicos` (1 ou 2), `CEP_Origem`, `Endereco_Origem`, `CEP_Destino`, `Endereco_Destino`, `Corredor`, `Distancia_KM`, `Janela`, `Classificacao_Retirada` (`Normal` / `Insucesso Cliente` / `Insucesso Empresa`), `Data_Original_Relatorio`, `Data_Agendada_Congelada`, `Valor_Taxa`, `Status_Pix`, `Status_OS`, `Operador`, `Obs`. | **Exclusivamente** Front-end GAS (gravação via trava) e Logística (atualização controlada de `Numero_OS`, `Status_OS` e `Status_Pix`). |
| **`2_CARGA_DIARIA`** | Saldo dinâmico por `Data + Filial + Corredor` e *backhaul*. | `Data`, `Filial`, `Corredor`, `Modo_Dia` (`PICO`/`MODERADO`/`BAIXA`), `Entregas_Qtd`, `Entregas_Pts`, `Retiradas_Agendadas_Qtd`, `Retiradas_Pts`, `Camas_Agendadas`, `Servicos_Contabilizados` (transf.=2), `Saldo_Pts`, `Flag_Dia_Bloqueado`. | **Somente leitura** para operadores; escrita exclusiva pelo Motor GAS e importação das 16h30. |
| **`3_PARAMETROS_REGRAS`** | Parametrização sem editar código. | (a) `cubagem_porte`; (b) `frota_limites` (`9/8/4`); (c) `faixas_dne`; (d) `calendario_bloqueios`; (e) `tarifas_transferencia`; (f) `templates_msg` e **`dados_bancarios_pix`** por filial (`GRR`, `RPA`, `MLTA`, `LCRA`). | Analista de Sistemas (Brian). |
| **`4_LOGS_SISTEMA`** | Cache persistente e auditoria. | `Timestamp`, `Tipo_Evento` (`SIMULACAO`/`CONFIRMACAO`/`CACHE_MAPS`/`IMPORT_16H30`/`CONFLITO_VAGA`/`ERRO`), `Chave_Cache` (`CEP_A|CEP_B`), `Distancia_KM`, `Duracao_Min`, `Resumo_Tecnico`, `Usuario`. | Motor GAS (automático). |

**2.2 Operação Multiusuário Simultânea (2 ou Mais Pessoas Marcando Retiradas)**

Quando duas ou mais pessoas agendam retiradas ao mesmo tempo (ex.: Sabrina e um colega de apoio), **editar linhas diretamente na planilha causa risco real de sobrescrita, duplicidade de `ID` e estouro da última vaga do carro**. Para resolver isso, a planilha passa a funcionar como **banco de dados protegido**, e toda marcação entra pela interface `HtmlService` com 4 camadas de proteção:

1. **Bloqueio Atômico de Escrita (`LockService` — fila de segundos):**

   * Toda confirmação chama `LockService.getScriptLock().waitLock(15000)`. Se o Operador A e o Operador B clicarem em **"Confirmar e Agendar"** no mesmo segundo, o servidor coloca o Operador B em fila invisível até o Operador A terminar de gravar (1–2 s).

   * **Revalidação obrigatória dentro da trava:** antes de gravar, o backend relê `2_CARGA_DIARIA` dentro do `LockService` para confirmar que a última vaga/cubagem do dia não foi tomada segundos antes pelo outro operador.

   * **Se a vaga acabou nesse intervalo:** a gravação é cancelada sem quebrar o limite do carro; o sistema grava o evento `CONFLITO_VAGA` em `4_LOGS_SISTEMA` e devolve na tela do Operador B a **próxima data útil disponível**, pronta para confirmação em 1 clique.

2. **Gravação Sempre no Final (`appendRow` / próxima linha livre) + `ID` Único:**

   * A gravação de novas retiradas nunca usa número de linha fixo calculado fora da trava.

   * Cada registro recebe um `ID_Solicitacao` sequencial/único gerado dentro do `LockService` + coluna `Operador` preenchida automaticamente com `Session.getActiveUser().getEmail()` para rastreabilidade completa.

3. **Trava Anti-Duplicidade (Mesmo Cliente / Mesmo Contrato):**

   * Dentro da trava, o script verifica se já existe uma solicitação ativa (`Status_OS ≠ Cancelado/Concluído`) para o mesmo `Contrato` ou `Numero_OS_Eloca` naquela janela, alertando o segundo operador: *"Já existe retirada agendada para este contrato por [Operador] em [Data]"*.

4. **Proteção de Abas e Uso da Planilha (`Sheet Protection`):**

   * **Não criar cópias separadas da planilha** (ex.: uma planilha para cada pessoa), pois isso quebra a visão única de vagas e o FIFO.

   * **Usar uma única planilha central** com abas protegidas: operadores comuns acessam via **Painel (`HtmlService`)** (sem editar células de `2_CARGA_DIARIA`, `3_PARAMETROS_REGRAS` ou `4_LOGS_SISTEMA` diretamente). Em `1_SOLICITACOES`, apenas as colunas operacionais (`Numero_OS_Eloca`, `Status_Pix`, `Status_OS`, `Obs`) ficam editáveis manualmente.

   * **Visualização simultânea sem atrito:** se dois operadores quiserem filtrar a aba `1_SOLICITACOES` ao mesmo tempo para consultar suas respectivas filiais, devem usar **Visualizações de Filtro (*Filter Views*)** — nunca o filtro padrão da planilha, que oculta linhas na tela do outro colega.

**2.3 Regras Gerais de Segurança e Performance (Apps Script)**

* **Idempotência na importação das 16h30:** usar `Filial + NúmeroOS` como chave única (sem notas de célula) para impedir duplicação e preservar `Data_Agendada_Congelada` e `Status_OS` editados manualmente.

* **Leitura/escrita em lote:** operar exclusivamente via `getValues()` / `setValues()` (nunca `getValue()` em loop).

* **Backup automático:** salvar cópia datada da planilha em pasta `03 - Backups/` antes de cargas críticas ou migrações de regra.

* **Organização no Drive:** `AVATTI - GERENCIAMENTO DE RETIRADAS/` → `01 - Produção/` | `02 - Dados brutos/` (`Entrada/`, `Processados/`, `Erros/`) | `03 - Backups/` | `04 - Desenvolvimento/` (cópia `- TESTE`) | `05 - Documentação/`.

**3. Front-End em `HtmlService` e Estrutura Modular (`clasp` + Git)**

**3.1 Experiência Operacional (Fluxo de 3 Cliques)**

Menu customizado no Google Sheets: **`Avatti Logística > Abrir Painel de Atendimento`** (Modal Dialog ou Sidebar; opção futura de Web App interno).

1. **Preencher (Formulário Dinâmico Condicional):**

   * *Campos base:* **Nome do Cliente**, Contrato, **Filial** (`GRR`, `RPA`, `MLTA` ou `LCRA`), CEP e seleção de equipamentos (soma pontos/camas ao vivo).

   * *Classificação da Retirada (novo campo obrigatório):* seletor entre **`Normal (1ª tentativa)`**, **`Insucesso do Cliente`** (aplica R$ 80,00 e habilita bloco Pix da filial) ou **`Insucesso da Empresa`** (isenta taxa e oculta Pix).

   * *Retirada no mesmo endereço:* exibe **1 CEP**, modalidade (Total ou Parcial — R$ 80) e janela (Padrão ou Específica/Urgência — R$ 200).

   * *Transferência ou Retirada em outro local:* expande **2 CEPs** (Origem e Destino), mostra os endereços resolvidos para conferência visual e dispara consulta cache-first de `km`.

2. **Simular (`Calcular Data e Valor`):** executa os 5 filtros (seção 4) via `google.script.run` e exibe cartão resumo: corredor(es), distância `km` (quando 2 CEPs), ocupação da caçamba vs. saldo, serviços usados vs. limite da filial (`9/8/4`), **Data Sugerida**, **Valor da Taxa** e prévia da **mensagem pronta (`U+2800`) já preenchida com Nome do Cliente, Data e Chave Pix / dados bancários da filial (se aplicável)**. *(A simulação não reserva vaga — a reserva atômica ocorre apenas ao confirmar.)*

3. **Confirmar e Copiar (`Confirmar e Agendar`):** adquire `LockService`, revalida a vaga e duplicidade de contrato, grava o registro FIFO estático em `1_SOLICITACOES` (com a `Classificacao_Retirada` e o e-mail do operador), atualiza `2_CARGA_DIARIA` e copia o texto para a área de transferência em 1 clique para colar no CRM Acrescente.

**3.2 Estrutura Modular do Repositório (`Avatti-Sistemas` via VS Code + `clasp`)**

| Arquivo | Camada | Responsabilidade |
| :--- | :--- | :--- |
| `Code.gs` | Controlador / API interna | Menu `onOpen()`, abertura do `HtmlService`, wrappers públicos para `google.script.run`, `LockService` (fila multiusuário) e logs. |
| `MotorAgenda.gs` | Regra de negócio (Agenda) | Classificação por prefixos DNE, leitura/revalidação de `2_CARGA_DIARIA`, anti-duplicidade de contrato, cubagem + trava de camas + teto de serviços (`9/8/4`), bloqueio de fins de semana/feriados/`SOMENTE ENTREGA`, colchão útil e gravação FIFO. |
| `CalculoTransferencia.gs` | Regra de negócio (2 CEPs) | Cache de rotas em `4_LOGS_SISTEMA`, chamada `Maps.newDirectionFinder()`, equação `80 + E + 1,70 × D` e arredondamento nos 5 degraus fixos. |
| `Sincronizador1630.gs` | ETL de entrada (Eloca) | Higienização (`U+200C`, texto em códigos/CEPs), leitura de `OS.xlsx` + `EQUIPAMENTOS.xlsx` (regra do descarte zero), atualização de entregas em `2_CARGA_DIARIA` e lista de retiradas afetadas por pico comercial. |
| `GeradorMensagens.gs` | Comunicação | Montagem dinâmica dos templates oficiais com caractere invisível `U+2800`, injetando **Nome do Cliente**, **Data** e **Chave Pix / dados bancários da filial** (apenas quando `Valor_Taxa > 0`). |
| `PainelAtendimento.html` | Front-end (Estrutura) | Abas: *Novo Agendamento* (com seletor `Classificação da Retirada`), *Consulta de Vagas/Corredores* e *Sincronização 16h30*. |
| `Styles.html` | Front-end (Visual) | CSS limpo (identidade verde AVATTI), badges de taxa/insucesso/inadimplência (roxo `#7029A5`) e barra de lotação de caçamba. |
| `ClientScript.html` | Front-end (Interatividade) | Máscara de CEP, alternância 1 CEP ↔ 2 CEPs, troca instantânea da prévia de mensagem conforme `Classificação da Retirada` e `Filial`, feedback de fila (`"Conferindo vaga..."`) e botão "Copiar para WhatsApp". |

**4. Os 5 Filtros Sequenciais do Motor de Agendamento**

1. **Filtro 1 — Exceções Comerciais, Classificação e Duplicidade:** lê `Classificacao_Retirada` (`Normal` / `Insucesso Cliente` / `Insucesso Empresa`); exige 2º CEP válido em *Outro Endereço/Transferência*; verifica retirada já ativa para o mesmo contrato; aplica R$ 80 (Parcial ou Insucesso cliente), R$ 200 (Janela específica/Urgência) ou isenção prioritária (Insucesso empresa); sinaliza D+1 para o Financeiro.

2. **Filtro 2 — Classificação Geográfica Híbrida:** consulta prefixo de 5 dígitos em `faixas_dne` (0 ms); em *miss* ou 2 CEPs, usa cache → `Maps.newDirectionFinder()`; prioriza agrupar com atendimento já marcado no mesmo corredor com folga de caçamba.

3. **Filtro 3 — Capacidade Física e Limite de Serviços:** soma pontos na Escala A, valida trava de camas, teto de serviços (`MLTA` 9, `GRR` 8, `LCRA`/`RPA` 4 — transferência conta como 2) e abate volume de entregas do mesmo corredor (*backhaul*).

4. **Filtro 4 — Prioridade, Calendário e FIFO (com trava atômica):** bloqueia sábados, domingos, feriados e `SOMENTE ENTREGA`; inicia busca a partir do colchão mínimo configurável; ao confirmar dentro do `LockService`, revalida a vaga e congela a data com `timestamp` + `Operador`.

5. **Filtro 5 — Mensagem Oficial Condicional:** devolve o template respectivo (`Normal`, `Insucesso Cliente`, `Insucesso Empresa` ou `Transferência`) preenchido com **Nome do Cliente**, **Data**, separadores `U+2800` e **Chave Pix / dados bancários da filial (somente se aplicável)**.

**5. Rotina Diária Integrada e Matriz de Contingências**

* **08h00:** conferência de pendências/notificações pós-16h30 do dia anterior e fila do CRM (FIFO).

* **08h00–17h00:** atendimento contínuo por 1 ou mais operadores simultaneamente via *Painel de Atendimento* → Classificar e Simular → Confirmar/Copiar → colar no CRM → emitir OS no Eloca com a data congelada e preencher `Numero_OS_Eloca` na linha.

* **16h00–16h30 (Virada):** exportar `OS.xlsx` + `EQUIPAMENTOS.xlsx` → rodar `Sincronizador1630.gs` (também protegido por `LockService`) → checar alertas vermelhos de pico comercial (reagendamento sem custo) → alimentar o Módulo 2 (Roteirizador).

| Falha / Cenário | Fallback Operacional |
| :--- | :--- |
| 2 operadores clicam na última vaga no mesmo instante | `LockService` grava o 1º e avisa o 2º com `CONFLITO_VAGA`, sugerindo automaticamente a próxima data útil. |
| Timeout de fila (`waitLock` excedido > 15 s) | Front-end exibe *"Sistema ocupado salvando outro agendamento, clique em Confirmar novamente"*, sem duplicar registro. |
| Prefixos DNE não cobrem o CEP | Consultar `Maps.newGeocoder()` / `Maps.newDirectionFinder()` e registrar o novo prefixo em `faixas_dne`. |
| Estouro de cota diária do Google Maps | Reaproveitar cache em `4_LOGS_SISTEMA`; se par inédito, exibir aviso para estimativa manual e liberar agendamento. |
| Dia de pico comercial (`SOMENTE ENTREGA`) | Travar novas retiradas pesadas e exportar lista das coletas afetadas para disparo em lote sem custo no CRM. |
| Imagem de comprovante Pix > 5 MB | Comprimir print/imagem antes de anexar no WhatsApp (evitar Erro `131053`). |
| Espera em campo / ausência do cliente | Ligar a caminho, aguardar tempo padrão (`15 min` ou `20 min` — padronizar!), foto comprovante, laudo objetivo na OS e classificar como `Insucesso do Cliente` (R$ 80 + Pix da filial). |

**6. Roadmap de Construção e Critérios de Homologação (Go-Live)**

1. **Fase 1 — Planilha Base & Parâmetros (Semanas 1–2):** criar pastas no Drive, as 4 abas protegidas, cadastrar a tabela de dados Pix/bancários (`GRR`, `RPA`, `MLTA`, `LCRA`) em `3_PARAMETROS_REGRAS`, configurar Visualizações de Filtro e validar as pendências da Seção 7.

2. **Fase 2 — Backend Core (`MotorAgenda.gs` + `CalculoTransferencia.gs`):** implementar Escala A, teto `9/8/4`, fórmula 2 CEPs, `LockService` + revalidação atômica + anti-duplicidade de contrato e cache.

3. **Fase 3 — Front-End `HtmlService` + `GeradorMensagens.gs`:** interface 1 CEP ↔ 2 CEPs, seletor `Classificação da Retirada` (`Insucesso Cliente` vs. `Insucesso Empresa`), exibição automática de Nome/Data/Pix da filial condicional, badge de inadimplência (`#7029A5`) e cópia em 1 clique.

4. **Fase 4 — `Sincronizador1630.gs` + Testes `T01–T16` (cópia `- TESTE`):** rodar casos reais incluindo `Insucesso Cliente` (exige R$ 80 + Pix correto da filial), `Insucesso Empresa` (zero cobrança e sem Pix) e **teste simultâneo com 2 contas** disputando a última vaga/cubagem do dia (`T16`).

5. **Fase 5 — Piloto em Paralelo (Q2/2027):** Sabrina e apoio operam método manual + sistema em paralelo por 1–2 semanas; após 0 divergências de data/taxa/Pix/duplicidade, desativar controle manual antigo e aplicar reciclagem rápida.

**7. Pendências para Fechar Antes da Fase 1**

* ☐ **Capacidade real de camas no extensor (Vale/RPA):** confirmar trava de **máx. 2 camas** vs. combinações de **3–4 camas** do currículo manual.

* ☐ **Regra de arredondamento de km decimal:** definir se `D` em km (ex.: `17,8 km`) arredonda para inteiro antes da faixa ou entra exato na equação.

* ☐ **Tempo de espera em campo (ausência):** padronizar `15 min` (currículo) ou `20 min` (fluxograma/contingências).

* ☐ **Endereços das bases (`MLTA`, `GRR`, `LCRA`) e lista fechada de placas/municípios atendidos.**

* ☑ ~~**Chaves Pix oficiais das 4 filiais (`GRR`, `RPA`, `MLTA`, `LCRA`)**~~ — *Concluído e cadastrado na seção 1.2.6.*

* ☐ **Colchão mínimo de agenda** (`D+1`/`D+2` conforme currículo `24h–48h úteis` vs. `D+3`/`D+4` de segurança).

* ☐ **Cobertura de funções:** definir quem assume a fila de Suporte Administrativo enquanto a Sabrina migra para Logística Inversa.