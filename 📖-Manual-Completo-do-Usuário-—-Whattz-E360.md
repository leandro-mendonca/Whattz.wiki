Bem-vindo à Wiki oficial do **Whattz E360**!  
O **Whattz E360** é um aplicativo desktop multiplataforma (**Windows** e **Linux**) criado para o controle diário de consumo de energia elétrica residencial e comercial, com motor de cálculo especializado nas regras tarifárias da **ANEEL**, da concessionária **Enel Distribuição Rio** e da legislação tributária do **Estado do Rio de Janeiro (ICMS + FECP)** e do município de **Maricá - RJ (COSIP)**.

---

## 📑 Índice

1. [Visão Geral e Conceito de Funcionamento](#-1-visão-geral-e-conceito-de-funcionamento)
2. [Instalação no Windows e no Linux](#-2-instalação-no-windows-e-no-linux)
3. [Gerenciamento de Períodos (Ciclos de Faturamento)](#-3-gerenciamento-de-períodos-ciclos-de-faturamento)
4. [Painel Principal (Visão Geral & Medidor)](#-4-painel-principal-visão-geral--medidor)
5. [Como Registrar Leituras Diárias e o Dia do Corte](#-5-como-registrar-leituras-diárias-e-o-dia-do-corte)
6. [Grid Diário do Período (Edição e Correção de Dias)](#-6-grid-diário-do-período-edição-e-correção-de-dias)
7. [Gráficos & Analytics (Consumo em kWh)](#-7-gráficos--analytics-consumo-em-kwh)
8. [Configuração de Tributos, Tarifas e COSIP Maricá](#-8-configuração-de-tributos-tarifas-e-cosip-maricá)
9. [Entendendo a Fórmula de Cálculo da Conta](#-9-entendendo-a-fórmula-de-cálculo-da-conta)
10. [Armazenamento Local, Backup e Restauração](#-10-armazenamento-local-backup-e-restauração)
11. [Perguntas Frequentes (FAQ) e Solução de Problemas](#-11-perguntas-frequentes-faq-e-solução-de-problemas)
12. [Créditos e Licença](#-12-créditos-e-licença)

---

## ⚡ 1. Visão Geral e Conceito de Funcionamento

Diferente de planilhas comuns onde você precisa calcular manualmente quantos kWh gastou por dia, o **Whattz E360** trabalha exatamente como o leiturista da concessionária:

1. **Você anota apenas o número exato que aparece no visor do medidor (relógio de luz)** da sua casa.
2. O aplicativo subtrai automaticamente a leitura atual da leitura anterior (ou da **Leitura Base Inicial** do ciclo) para descobrir:
   - O **consumo do dia ($\Delta\text{ kWh}$)**;
   - O **consumo acumulado no mês ($\text{kWh}$)**;
   - A **média diária de consumo ($\text{kWh/dia}$)**;
   - O **valor gasto em Reais (`R$`) até o momento** e a **projeção do valor da fatura para o dia do vencimento**.
3. **Previsibilidade desde o 1º dia do mês**: No início do período, o aplicativo já parte do **Valor Mínimo (Custo de Disponibilidade)** da sua rede (30, 50 ou 100 kWh) e atualiza o valor da fatura em tempo real assim que as marcações do medidor ultrapassam a franquia mínima.

---

## 💻 2. Instalação no Windows e no Linux

Você pode baixar os instaladores prontos na página de **[Releases](../../releases)** do repositório no GitHub.

### 🪟 No Windows (Windows 10 e Windows 11 - 64 bits)
- **Opção 1 — Instalador Completo (`Whattz-E360-Setup-X.X.X-win-x64.exe`)**:
  1. Baixe o arquivo `.exe` na seção *Assets* da Release mais recente.
  2. Dê um duplo clique para iniciar o assistente de instalação em Português.
  3. Caso o Windows exiba o aviso do SmartScreen (*"O Windows protegeu o computador"* por ser um software independente de código aberto), clique em **Mais informações** e depois em **Executar assim mesmo**.
  4. Conclua o assistente. O atalho **Whattz E360 - Controle de Energia** será criado automaticamente na sua **Área de Trabalho** e no **Menu Iniciar**.
- **Opção 2 — Versão Portátil (`Whattz-E360-Portable-X.X.X-win-x64.zip`)**:
  1. Extraia o arquivo `.zip` em qualquer pasta ou pen drive e execute `Whattz - Controle de Energia.exe` sem precisar instalar.

### 🐧 No Linux (Ubuntu, Debian, Linux Mint, Pop!_OS e derivados)
- **Opção 1 — Pacote Debian/Ubuntu (`Whattz-E360-X.X.X-linux-amd64.deb`)**:
  1. Baixe o arquivo `.deb` na página de Releases.
  2. Abra o terminal na pasta onde baixou o arquivo e execute:
     ```bash
     sudo dpkg -i ./Whattz-E360-*-linux-amd64.deb
     ```
  3. O aplicativo ficará disponível no seu **Menu de Aplicativos** com o ícone oficial do **Whattz**.
- **Opção 2 — AppImage Universal (`Whattz-E360-X.X.X-linux-x86_64.AppImage`)**:
  1. Funciona em qualquer distribuição Linux (Fedora, Arch, Manjaro, openSUSE, Ubuntu):
     ```bash
     chmod +x Whattz-E360-*-linux-x86_64.AppImage
     ./Whattz-E360-*-linux-x86_64.AppImage
     ```

---

## 🗓️ 3. Gerenciamento de Períodos (Ciclos de Faturamento)

Na barra superior do aplicativo ficam os controles do ciclo de faturamento:

- **Seletor `Período:`**: Permite alternar entre o mês vigente e qualquer mês anterior já fechado.
  - *Nota importante*: O sistema **não permite dois períodos com o mesmo Mês/Ano** (ex: dois `Dezembro/2026`). Caso o arquivo de dados contenha duplicatas acidentais, o aplicativo consolida automaticamente preservando o período ativo.
- **Botão `+ Novo Ciclo`**: Abre a janela para criar um novo período de faturamento manualmente, informando:
  - **Identificação do Período** (ex: `Janeiro/2027`);
  - **Data Inicial**, **Data Prevista do Corte** e **Data de Vencimento**;
  - **Leitura Base do Medidor no Início do Ciclo (kWh)**: O número que estava no medidor no dia do corte do mês anterior.
- **Botão `✏️ Base & Datas` (e atalho `✏️ Editar` no 1º card)**:
  - Permite corrigir a qualquer momento a **Leitura Base Inicial (kWh)** do período caso você tenha digitado errado, além de ajustar as datas de início, corte previsto e vencimento. Ao salvar, todo o consumo acumulado e a fatura do mês são recalculados na hora.
- **Botão `🗑️ Apagar Período`**:
  - Exclui o período atualmente selecionado (após confirmação de segurança) junto com suas leituras.

---

## 📊 4. Painel Principal (Visão Geral & Medidor)

A tela inicial (**Visão Geral & Medidor**) reúne os indicadores essenciais em tempo real:

### Os 5 Cards Superiores (KPIs)
1. **⚡ Consumo Acumulado (kWh)**: Mostra o total de kWh consumidos no ciclo até o momento, calculado pela diferença sobre a **Base Inicial** (com botão rápido `✏️ Editar` ao lado da base).
2. **📟 Última Leitura Medidor (kWh)**: Exibe o último valor registrado no visor do medidor, a média de consumo diário (`kWh/dia`) e a quantidade de dias decorridos no ciclo.
3. **💵 Gasto até o Momento (R$)**:
   - Enquanto o consumo medido estiver abaixo da franquia mínima da rede (ex: `50 kWh` para padrão Bifásico), exibe o valor da **Taxa Mínima** e quantos kWh ainda restam da franquia (`Mínimo (50 kWh) • Restam X,XX kWh`).
   - Assim que o consumo ultrapassa o mínimo, passa a exibir o valor real atualizado a cada nova leitura e a tarifa efetiva por kWh com impostos.
4. **🎯 Estimativa no Corte / Venc.**: Projeta automaticamente quanto virá a sua conta no final do ciclo caso você mantenha a média diária atual de consumo.
5. **🏛️ Tributos RJ + COSIP Maricá**: Exibe a soma exata do que você está pagando de impostos estaduais/federais ("por dentro") mais a taxa de iluminação pública municipal.

### Gráfico Principal de Evolução Diária
- Exibe no centro da tela três curvas sincronizadas:
  - **Verde-Escuro**: Consumo diário medido em `kWh` (eixo esquerdo);
  - **Verde-Claro**: Linha de referência de média / geração solar em `kWh`;
  - **Bordô**: Custo diário estimado em `R$` (eixo direito).

### Painéis Inferiores do Dashboard
1. **⚡ Registrar Leitura do Medidor** (à esquerda): Formulário rápido com simulação em tempo real enquanto você digita.
2. **📅 Mapa de Consumo & Semanas** (ao centro):
   - **Calendário de Intensidade (Heatmap)**: Mostra todos os dias do ciclo atual. Dias com maior consumo ficam com tom de verde mais intenso. Clicar em qualquer quadradinho carrega aquele dia imediatamente no formulário ao lado para edição.
   - **Leituras no Medidor & Consumo ($\Delta\text{ kWh}$)**: Gráfico de mini-barras com as últimas 7 marcações, exibindo em **negrito o valor exato do medidor** e entre parênteses a diferença consumida `(+Δ kWh)`.
3. **🧾 Composição da Conta (Maricá / RJ)** (à direita):
   - Barras horizontais proporcionais detalhando exatamente quanto do valor total corresponde a: **Tarifa TUSD (Enel)**, **Tarifa Energia (TE)**, **ICMS + FECP (RJ)**, **PIS + COFINS (Fed.)**, **COSIP (Maricá)**, **Bandeira ANEEL** e **Eventuais / Solar**.

---

## ✍️ 5. Como Registrar Leituras Diárias e o Dia do Corte

No card **⚡ Registrar Leitura do Medidor**:

1. **Data da Leitura**: Por padrão já vem preenchida com a data de hoje (ou você pode escolher qualquer dia do ciclo).
2. **Leitura no Medidor (kWh)**: Digite o número exato do seu medidor.
   - *Simulação Instantânea*: Ao digitar os números neste campo, observe que os cards de **Gasto até o Momento (R$)** e **Composição da Conta** já mostram o novo valor em tempo real antes mesmo de salvar!
3. **Solar Injetada (kWh)** e **Observação**: Campos opcionais (ex: *"Dia muito quente, ar-condicionado ligado"*).
4. **Opção `Marcar como DIA DO CORTE do Período`**:
   - Quando chegar o dia em que a Enel faz a leitura oficial do seu relógio, marque esta caixa!
   - Isso trava o cálculo oficial daquele mês na leitura do dia do corte e exibe uma segunda opção:
     - **`Iniciar próximo período automaticamente com esta leitura como base`**: Se marcada, ao clicar em **Salvar Leitura**, o aplicativo fecha o mês atual e já abre o mês seguinte colocando a leitura de hoje como **Base Inicial** do novo ciclo.

---

## 📅 6. Grid Diário do Período (Edição e Correção de Dias)

Acessando o menu lateral **📅 Grid Diário do Período** (ou a aba **Marcações do Mês**):

- Você visualiza uma tabela completa com **todos os dias do período vigente** (desde a data inicial até a data prevista do corte).
- Para cada dia, a tabela mostra:
  - **Data** e **Status** (`✓ Registrado`, `Pendente`, `Corte Previsto` ou `✂️ DIA DO CORTE`);
  - **Leitura no Medidor (kWh)**;
  - **Diferença / Consumo ($\Delta\text{ kWh}$)** em relação à leitura anterior;
  - **Acumulado no Ciclo (kWh)**;
  - **Custo Estimado do Dia (R$)** e **Observações**.
- **Esqueceu de marcar um dia ou digitou errado?**
  - Basta clicar no botão **`✏️ Editar`** (ou **`➕ Registrar`**) na linha do dia desejado para carregá-lo no formulário, ou clicar no botão **`🗑️`** para apagar a leitura daquele dia.
- Você também pode marcar a caixa **"Mostrar apenas dias com leitura registrada"** no topo da tabela para filtrar apenas os dias preenchidos.

---

## 📈 7. Gráficos & Analytics (Consumo em kWh)

Acessando o menu lateral **📊 Gráficos & Analytics** (ou a aba **Curvas & Gráficos (kWh)**):

- Todos os gráficos exibem os valores em **quilowatt-hora (`kWh`)** e possuem 4 cartões estatísticos no topo: **Consumo Total na Visão**, **Média por Ponto**, **Pico de Consumo** e **Menor Consumo (> 0)**.
- Você pode alternar entre 4 modos de visualização:
  1. **Diário (kWh)**: Curva detalhada dia a dia do período selecionado.
  2. **Semanal (kWh)**: Agrupa o consumo nas semanas de 7 dias do período selecionado (`Sem 1`, `Sem 2`, `Sem 3`, `Sem 4`, `Sem 5`), mostrando o total de kWh consumidos em cada semana do ciclo atual e a última leitura do medidor na semana.
  3. **Mensal (kWh)**: Compara o consumo total em kWh entre todos os meses/ciclos cadastrados no seu histórico.
  4. **Anual (kWh)**: Soma o consumo acumulado em kWh agrupado por ano.

---

## ⚙️ 8. Configuração de Tributos, Tarifas e COSIP Maricá

Acessando o menu lateral **⚙️ Tributos & Tarifas**:

> **Cálculo Retroativo Garantido**: Todas as configurações salvas nesta tela ficam guardadas dentro do período selecionado. Assim, quando a ANEEL reajustar as tarifas da Enel RJ em março do ano seguinte, você pode atualizar as tarifas do mês novo sem alterar nenhum centavo do cálculo dos meses anteriores!

A tela é dividida nos **5 blocos oficiais da fatura**:

### Bloco 1: Consumo, Classe e Tarifas Base (ANEEL / Enel RJ)
- **Classe do Imóvel**: *Residencial B1*, *Residencial Baixa Renda (Desconto Social)*, *Comercial*, *Industrial* ou *Rural*.
- **Modalidade Tarifária**: *Convencional* ou *Tarifa Branca*.
- **Padrão de Ligação (Taxa Mínima)**:
  - *Monofásico* (`30 kWh`), *Bifásico* (`50 kWh`) ou *Trifásico* (`100 kWh`).
- **Aplicar Valor Mínimo (Custo de Disponibilidade)?**: Permite escolher se a fatura já inicia no valor mínimo e atualiza ao ultrapassar, ou se calcula a partir de zero kWh.
- **Tarifa de Energia — TE (`R$/kWh`)** e **Tarifa de Distribuição — TUSD (`R$/kWh`)**: Valores unitários sem impostos homologados pela ANEEL.
- **Dia de Corte Padrão** e **Dia de Vencimento da Conta**.

### Bloco 2: Bandeiras Tarifárias (Sinalizador Mensal ANEEL)
- Seleção da bandeira vigente no mês:
  - 🟢 **Bandeira Verde** (Sem acréscimo)
  - 🟡 **Bandeira Amarela**
  - 🔴 **Bandeira Vermelha — Patamar 1**
  - 🔴 **Bandeira Vermelha — Patamar 2**
- Campos abertos para editar o valor exato em `R$/kWh` de cada bandeira.

### Bloco 3: Tributos Federais e Estaduais ("Cálculo Por Dentro")
- **Alíquota PIS (%)** e **Alíquota COFINS (%)**: Percentuais mensais informados na nota fiscal da Enel.
- **Modo de Cálculo do ICMS + FECP (Estado do Rio de Janeiro)**:
  - **Escalonado RJ (Automático)**:
    - Até `50 kWh`: **Isento (`0%`)**;
    - De `51 a 300 kWh`: **`18%`** (sem FECP);
    - Acima de `300 kWh`: **`20% ICMS + 4% FECP = 24%`**.
  - **Alíquota Fixa / Manual**: Permite definir um percentual fixo manual de ICMS e FECP.

### Bloco 4: Contribuição Municipal (COSIP — Maricá)
- Regida pela Lei Municipal de Maricá nº 2.039-G/2002:
  - **Modo Tabela Municipal por Faixa de Consumo (kWh)**: Aplica automaticamente o valor da taxa de iluminação pública de acordo com a faixa de kWh atingida no mês (com todas as 7 faixas abertas na tela para você editar os valores em `R$`).
  - **Modo Valor Fixo da Fatura (R$)**: Permite definir um valor único fixo em Reais.

### Bloco 5: Parâmetros Específicos e Eventuais
- **☀️ Geração Distribuída (Solar / Lei 14.300)**: Energia injetada no mês, saldo de créditos acumulados e percentual não compensado do Fio B (TUSD).
- **⏱️ Encargos por Atraso e Serviços**: Dias de atraso, Multa (até 2%), Juros de mora (1% a.m. *pro rata die*), correção monetária e taxas eventuais/parcelamentos.
- **🏭 Alta Tensão (Grupo A)**: Demanda contratada/medida (kW), tarifa de demanda e energia reativa excedente.

---

## 🧮 9. Entendendo a Fórmula de Cálculo da Conta

No setor elétrico brasileiro, os tributos federais (**PIS/COFINS**) e estaduais (**ICMS + FECP**) são calculados **"por dentro"** (eles compõem a própria base de cálculo por meio do divisor $1 - \text{Alíquotas}$). Já a **COSIP municipal** e eventuais taxas extras são somadas por fora:

$$\text{Valor Total} = \left[ \frac{\text{Consumo Faturado (kWh)} \times (\text{TE} + \text{TUSD} + \text{Bandeira})}{1 - (\text{PIS} + \text{COFINS} + \text{ICMS}_{\text{RJ}} + \text{FECP}_{\text{RJ}})} \right] + \text{COSIP}_{\text{Maricá}} + \text{Eventuais}$$

---

## 💾 10. Armazenamento Local, Backup e Restauração

O **Whattz E360** foi projetado para não depender de nenhum servidor de banco de dados externo:

- **Onde os dados ficam salvos**:
  - **No Linux**: `~/.config/whattz/data/whattz-data.json`
  - **No Windows**: `%APPDATA%\whattz\data\whattz-data.json`
- **Proteção contra Corrupção (Escrita Atômica)**:
  - Toda alteração é gravada primeiro em um arquivo temporário (`.tmp`), um backup automático (`.bak`) é atualizado e só então o arquivo principal é substituído atomicamente.
- **Botões no Rodapé da Barra Lateral**:
  - **`Exportar`**: Salva uma cópia completa de segurança (`.json`) de todos os seus períodos, leituras e configurações tarifárias onde você escolher.
  - **`Importar`**: Restaura um arquivo de backup `.json` exportado anteriormente (ideal ao trocar de computador ou formatar a máquina).
  - **`Dados Exemplo`**: Carrega um conjunto de dados demonstrativos de Maricá/Enel RJ para testar gráficos e simulações.

---

## ❓ 11. Perguntas Frequentes (FAQ) e Solução de Problemas

**1. Comecei um período novo ou marquei apenas 1 leitura baixa e o valor da fatura já aparece em torno de R$ 55,00. Por quê?**  
Porque nas configurações do período está ativo o **Custo de Disponibilidade (Valor Mínimo)** da Enel (30 kWh Monofásico, 50 kWh Bifásico ou 100 kWh Trifásico). Mesmo que o consumo medido ainda seja menor que 50 kWh, a concessionária fatura no mínimo a franquia da rede. Assim que as suas leituras ultrapassarem 50 kWh, o valor passará a subir automaticamente a cada novo kWh registrado.

**2. Defini o valor inicial (Base Inicial) do período errado. Preciso apagar as leituras?**  
Não! Basta clicar no botão **`✏️ Editar`** dentro do primeiro card (**Consumo Acumulado**) ou no botão **`✏️ Base & Datas`** no topo da tela, alterar o campo **Leitura Base do Medidor no Início do Ciclo (kWh)** e clicar em **Salvar Período**. Todas as leituras do mês serão recalculadas instantaneamente.

**3. Minha primeira leitura do mês ficou com consumo `0,00 kWh`. Como corrigir?**  
Isso acontece quando você cria um período deixando o campo **Leitura Base do Medidor no Início do Ciclo** em branco — nesse caso, o sistema usa a sua 1ª leitura registrada como ponto de partida (base zero). Se você já sabia qual era a leitura do medidor no corte anterior, clique em **`✏️ Base & Datas`** e preencha a **Leitura Base do Medidor no Início do Ciclo**.

---

## 👨‍💻 12. Créditos e Licença

- **Autor e Desenvolvedor**: **Leandro Mendonça**
- **Ano de Criação**: **2026**
- **Licença**: Distribuído sob a licença **MIT** (Código Aberto).
- **Aviso Legal**: O *Whattz E360* é uma ferramenta independente criada para controle pessoal e estimativa de consumo, não possuindo vínculo institucional com a *Enel Distribuição Rio*, *ANEEL* ou *Prefeitura Municipal de Maricá*.