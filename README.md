# CLP Inteligente para Automação de Ambiente de Ordenha

### Controlador Lógico Programável Embarcado com IHM Local, Conectividade Ethernet, API REST e Supervisório Web em Tempo Real

![Atuação](https://img.shields.io/badge/Sa%C3%ADdas-9%20Rel%C3%A9s%20Independentes-1F3A5F?style=flat-square)
![Sensores](https://img.shields.io/badge/Sensores-6%20Canais%20(Temp%20%7C%20Umid%20%7C%20N%C3%ADvel)-2B4C7E?style=flat-square)
![IHM](https://img.shields.io/badge/IHM-LCD%2020x4%20%2B%20Teclado%204x4-2B4C7E?style=flat-square)
![Conectividade](https://img.shields.io/badge/Rede-Ethernet%20%2B%20API%20REST%20%2B%20Web-334E68?style=flat-square)
![Entrega](https://img.shields.io/badge/Status-Produto%20Entregue%20a%20Cliente-1B6B52?style=flat-square)

---

Solução completa de automação agroindustrial desenvolvida sob demanda para um cliente real, unificando um **CLP (Controlador Lógico Programável) customizado**, **painel IHM local (LCD 20×4 + teclado matricial 4×4)**, **gabinete técnico dedicado com alimentação bivolt automática**, **API REST própria** e **plataforma supervisória web em React.js** com dashboards em tempo real, agendamentos por janela horária e gráficos históricos de desempenho.

Projetado para operar de forma contínua em salas de ordenha leiteira, o equipamento centraliza o controle automatizado e manual de **reservatório de água, boiler de aquecimento, ventiladores, aspersores de conforto térmico, resfriador de leite e cargas auxiliares**, mantendo plena autonomia local mesmo sem conexão externa.

<p align="center">
  <img src="https://github.com/pkaislan123/Ordenha/assets/19216392/acf1372c-57dd-4893-9291-157e5608382b" alt="CLP Inteligente para Ambiente de Ordenha com painel IHM ativo e conectividade Ethernet" width="780">
  <br>
  <em>Unidade física do CLP em operação: gabinete dedicado com porta articulada, display LCD 20×4 com data/hora ao vivo, teclado matricial 4×4, porta Ethernet RJ45 lateral e prensa-cabos inferiores.</em>
</p>

---

## Sumário

1. [Objetivo](#objetivo)
2. [Justificativa Técnica](#justificativa-técnica)
3. [Cenários de Uso](#cenários-de-uso)
4. [Arquitetura do Sistema](#arquitetura-do-sistema)
5. [Especificações de Hardware e Construção do Painel](#especificações-de-hardware-e-construção-do-painel)
6. [Subsistemas Controlados e Lógica de Automação](#subsistemas-controlados-e-lógica-de-automação)
7. [Interface Homem-Máquina Local](#interface-homem-máquina-local)
8. [Plataforma Web Supervisória e API REST](#plataforma-web-supervisória-e-api-rest)
9. [Contato](#contato)
10. [Stack Técnica e Tecnologias Utilizadas](#stack-técnica-e-tecnologias-utilizadas)

---

## Objetivo

O objetivo deste projeto foi projetar, construir e entregar um **controlador agroindustrial completo ponta a ponta** para automatizar e supervisionar todas as utilidades críticas de uma sala de ordenha leiteira — integrando controle local determinístico, conectividade de rede cabeada e gestão remota via navegador.

Em termos operacionais, o sistema foi desenvolvido para:

- **Centralizar a automação do ambiente de ordenha:** controlar simultaneamente até **9 cargas independentes** a partir de **6 canais de sensoriamento** (temperatura/umidade ambiente, temperatura de líquidos e nível de líquidos).
- **Garantir operação híbrida (Manual e Automática):** permitir que o operador alterne individualmente cada carga entre modo automático (por setpoints, histerese e janelas horárias) e comando manual direto, tanto no painel físico quanto pela interface web.
- **Oferecer rastreabilidade e inteligência operacional:** registrar medições e estados de acionamento ao longo do tempo, disponibilizando gráficos históricos (`Tempo Real`, `Por Hora` e `Por Dia`) e relatórios para auditoria de processo e eficiência energética.

---

## Justificativa Técnica

Ambientes de ordenha leiteira reúnem processos térmicos, hidráulicos e de bem-estar animal que exigem precisão contínua: água quente no boiler apenas nos horários certos de higienização, nível garantido no reservatório, climatização da sala de espera para reduzir estresse térmico do rebanho e vigilância rigorosa da temperatura do resfriador para preservar a qualidade do leite.

Em propriedades rurais, soluções comerciais tradicionais costumam exigir CLPs industriais fechados de alto custo, módulos proprietários de expansão e licenças caras de supervisório SCADA — frequentemente sem conectividade web nativa ou com manutenção dependente de integradores externos.

A arquitetura deste projeto responde diretamente a essas limitações com decisões de engenharia orientadas a produto:

- **Hardware Embarcado Modular de Baixo Custo de Manutenção:** construído sobre o ecossistema Arduino com componentes padronizados, alimentação **bivolt automática** e interface **Ethernet** cabeada (muito mais estável que Wi-Fi em galpões metálicos com motores e umidade).
- **Autonomia Local por IHM Física Dedicada:** a combinação de **LCD 20×4 + teclado matricial 4×4** garante controle integral de modos, setpoints e status diretamente no painel da sala de ordenha, independentemente de acesso à internet ou computador.
- **Proteção Mecânica para Ambiente Rural:** gabinete customizado impresso em 3D com porta articulada por dobradiças metálicas (protegendo a IHM contra poeira e respingos), compartimentos laterais isolados e **prensa-cabos** para alívio de tensão e vedação das entradas de cabos.
- **Arquitetura Aberta com API REST e Supervisório Web Próprio:** substitui softwares SCADA fechados por um painel web moderno em **React.js** (com *gauges*, termômetros visuais, CRUD de agendamentos e gráficos históricos), acessível de qualquer dispositivo autorizado.

---

## Cenários de Uso

| Cenário Operacional | Como o CLP e a Plataforma Atuam | Benefício Direto |
| :--- | :--- | :--- |
| **Aquecimento Programado de Boiler (Higienização)** | Controla automaticamente nível mínimo de água e resistência elétrica por histerese térmica (ex.: `60 °C–80 °C`) apenas dentro das janelas horárias cadastradas (ex.: `06:00–07:00`). | Água na temperatura ideal na hora da lavagem dos equipamentos com redução direta do desperdício de energia elétrica. |
| **Conforto Térmico Animal (Ventilação e Aspersão)** | Aciona ventiladores internos/externos e ciclos de aspersão conforme temperatura ambiente medida em tempo real (`Min / Max` e tempos ligado/desligado). | Redução do estresse calórico das vacas na sala de espera e ordenha, preservando produtividade e bem-estar. |
| **Monitoramento da Cadeia de Frio (Resfriador)** | Acompanha continuamente a temperatura do leite no tanque resfriador, comparando com o limite máximo configurado e janelas horárias de alerta. | Proteção contra perda de carga de leite por falhas de refrigeração ou queda de desempenho do compressor. |
| **Gestão Hidráulica do Reservatório** | Supervisiona o nível em tempo real (`0–100%`) e aciona bombas d'água automaticamente ao atingir o limiar mínimo configurado (ex.: `60%`). | Garantia de abastecimento contínuo durante os picos de consumo da ordenha sem risco de operação a seco. |

---

## Arquitetura do Sistema

O diagrama abaixo representa o fluxo completo entre o sensoriamento e a atuação em campo, o núcleo embarcado com IHM física, a camada de API REST e o supervisório web:

```mermaid
flowchart TB
    subgraph CAMPO_IN["Instrumentação de Campo (6 Canais)"]
        AMB["2x Temp. e Umidade Ambiente"]
        LIQ["2x Temperatura de Líquidos (Boiler / Resfriador)"]
        NIV["2x Nível de Líquidos (Reservatório / Boiler)"]
    end

    subgraph CLP["CLP Inteligente Embarcado (Bivolt Automático)"]
        CTRL["Controlador Embarcado (Controle Auto/Manual, Histerese e Agendamentos)"]
        IHM["Painel IHM Local (LCD 20×4 + Teclado Matricial 4×4)"]
        ETH["Interface de Rede Ethernet (RJ45)"]
        IHM <--> CTRL
        CTRL <--> ETH
    end

    subgraph CAMPO_OUT["Estágio de Potência (9 Saídas a Relé)"]
        LOADS["Bombas d'Água | Resistência Boiler | Ventiladores | Aspersores | Resfriador | Relés Auxiliares"]
    end

    subgraph BACKEND["Serviço de Integração e Persistência"]
        API["API REST Própria (/v1/componentes, /v1/horario, /v1/registro)"]
    end

    subgraph WEB["Plataforma Supervisória Web (React.js)"]
        DASH["Dashboard Tempo Real (Gauges, Termômetros e Switches Auto/Manual)"]
        SCHED["Gestão de Horários e Setpoints (Escopo Min/Max)"]
        CHARTS["Gráficos Históricos Recharts (Tempo Real / Por Hora / Por Dia)"]
    end

    AMB --> CTRL
    LIQ --> CTRL
    NIV --> CTRL
    CTRL --> LOADS
    ETH <-->|TCP/IP HTTP| API
    API <--> DASH
    API <--> SCHED
    API <--> CHARTS
```

---

## Especificações de Hardware e Construção do Painel

### Capacidades de Entrada, Saída e Conectividade

| Recurso | Quantidade / Especificação | Aplicação no Ambiente de Ordenha |
| :--- | :--- | :--- |
| **Saídas de Potência** | **9 relés independentes** | Acionamento de ventiladores, bombas d'água, resistência do boiler, aspersores, resfriador e cargas auxiliares de uso geral |
| **Sensores de Clima** | **2 sensores de temperatura e umidade ambiente** | Controle térmico automatizado da sala de ordenha e área de espera |
| **Sensores Térmicos de Líquidos** | **2 sondas de temperatura para líquidos** | Monitoramento da água quente do **Boiler** e da temperatura do leite no **Resfriador** |
| **Sensores de Nível** | **2 sensores de nível de líquidos** | Medição contínua do **Reservatório de Água** e do tanque interno do **Boiler** |
| **Interface Local (IHM)** | **Display LCD 20×4 + Teclado Matricial 4×4** | Operação completa no painel: seleção de carga, modo `AUTO/MANUAL`, setpoints e visualização ao vivo |
| **Conectividade de Rede** | **Módulo Ethernet (RJ45)** | Integração cabeada estável à rede local e à API REST do supervisório web |
| **Alimentação Elétrica** | **Bivolt automática (`110/220 VAC`)** | Flexibilidade de instalação direta em quadros rurais sem necessidade de fonte externa avulsa |
| **Gabinete Mecânico** | **Invólucro 3D customizado + prensa-cabos** | Porta frontal articulada por dobradiças metálicas, compartimento lateral RJ45 e passagem vedada de cabos |

### Construção Física e Acabamento de Painel

<table>
  <tr>
    <td align="center" width="33%">
      <img src="https://github.com/pkaislan123/Ordenha/assets/19216392/4d3fa7d0-2901-4a45-9f4f-6a68469e893a" alt="Vista frontal do painel do CLP com porta articulada aberta" width="100%">
      <br>
      <em>Vista frontal do gabinete com porta protetora aberta, exibindo a IHM (LCD 20×4 + teclado 4×4) e dobradiças metálicas.</em>
    </td>
    <td align="center" width="33%">
      <img src="https://github.com/pkaislan123/Ordenha/assets/19216392/0596acf8-c20f-471a-8e77-e7b6a9f3ac55" alt="Detalhe lateral do gabinete com saída segregada de chicotes" width="100%">
      <br>
      <em>Lateral do invólucro com compartimento dedicado de passagem de cabos e organização dos chicotes de campo.</em>
    </td>
    <td align="center" width="33%">
      <img src="https://github.com/pkaislan123/Ordenha/assets/19216392/1804f17d-6573-4100-a9b0-b726a0cdc310" alt="Prensa-cabos inferiores para entrada segura de sensores e cargas" width="100%">
      <br>
      <em>Detalhe inferior dos prensa-cabos garantindo alívio de tração e proteção mecânica na entrada dos condutores.</em>
    </td>
  </tr>
</table>

---

## Subsistemas Controlados e Lógica de Automação

Cada subsistema suporta alternância instantânea entre **modo Manual** (acionamento direto pelo operador) e **modo Automático** (malha fechada por setpoint, histerese e programação horária):

| Subsistema | Variáveis Monitoradas | Parâmetros Configuráveis | Estratégia de Controle |
| :--- | :--- | :--- | :--- |
| **Reservatório de Água** | Nível percentual (`0–100%`) | `Escopo Min` (ex.: `60%`), modo `Manual / Auto` | Aciona a bomba de recalque automaticamente abaixo do nível mínimo e exibe *gauge* em 5 faixas (`Vazio` a `Cheio`) |
| **Boiler — Nível** | Nível do tanque de água quente | `Escopo Min` (ex.: `100%`), modo `Manual / Auto` | Mantém o volume de água seguro antes do acionamento da resistência elétrica |
| **Boiler — Temperatura** | Temperatura do líquido (`°C`) | Histerese `Max / Min` (ex.: `80 °C / 60 °C`) + janelas horárias | Liga/desliga a resistência mantendo a água dentro da banda térmica apenas nos horários programados |
| **Ventiladores (Internos/Externos)** | Temperatura e umidade ambiente | Faixa térmica `Min / Max` (ex.: `20 °C–25 °C`), modo `Manual / Auto` | Ativa a ventilação automaticamente quando a temperatura excede o limiar configurado |
| **Aspersão / Refrescamento** | Temperatura ambiente | `Max / Min`, `Tempo Ligado`, `Tempo Desligado`, `Tempo Intervalo` e horários | Controla ciclos intermitentes de aspersão para conforto térmico sem encharcamento |
| **Resfriador (Tanque de Leite)** | Temperatura do leite (`°C`) | Limiar máximo (`Max`) e horários de alerta | Monitora continuamente a refrigeração e registra eventos de desvio térmico |
| **Relés Auxiliares** | Estado lógico (`ON / OFF`) | Acionamento individual | Canais extras dentre os 9 relés disponíveis para expansão de cargas diversas da propriedade |

---

## Interface Homem-Máquina Local

A IHM embarcada no painel frontal permite operar e parametrizar o CLP integralmente sem computador. Cada tela apresenta o nome do subsistema, o modo atual (`AUTO` ou `MANUAL`), os setpoints/leituras ao vivo e o estado instantâneo do relé (`ON` ou `OFF`):

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/pkaislan123/Ordenha/assets/19216392/97daf45d-5d3d-4f83-a96c-b8c286215f25" alt="Tela IHM do nível do Boiler em modo automático" width="100%">
      <br>
      <em><strong>Boiler (Nível):</strong> modo <code>AUTO</code>, setpoint de enchimento em <code>100%</code> e saída ativa (<code>ON</code>).</em>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/pkaislan123/Ordenha/assets/19216392/bc376c15-2b54-4185-b58d-c5d20e23c01a" alt="Tela IHM da temperatura do Boiler com histerese configurável" width="100%">
      <br>
      <em><strong>Boiler (Temperatura):</strong> modo <code>MANUAL</code> com banda de histerese configurável (<code>80°C–60°C</code>) e status <code>OFF</code>.</em>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/pkaislan123/Ordenha/assets/19216392/afc7e72e-be18-4f36-acdd-ed45a17beaae" alt="Tela IHM do Reservatório de Água" width="100%">
      <br>
      <em><strong>Reservatório de Água:</strong> setpoint mínimo em <code>60%</code>, leitura atual em <code>100%</code> e bomba desligada (<code>OFF</code>).</em>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/pkaislan123/Ordenha/assets/19216392/3972db38-a5cb-4647-9d1e-7e798945aa9c" alt="Tela IHM dos Ventiladores com leitura térmica em tempo real" width="100%">
      <br>
      <em><strong>Ventiladores:</strong> modo <code>AUTO</code>, faixa <code>20°C–25°C</code>, leitura ao vivo de <code>26,20°C</code> e ventilação acionada (<code>ON</code>).</em>
    </td>
  </tr>
</table>

---

## Plataforma Web Supervisória e API REST

Em complemento ao painel físico, o sistema dispõe de uma **API REST dedicada** e de um **supervisório web desenvolvido em React.js** (branch [`master`](https://github.com/pkaislan123/Ordenha/tree/master)), integrando Material UI, medidores *gauge* (`react-d3-speedometer`), termômetros visuais (`react-thermometer-component`), gráficos responsivos (`Recharts`) e atualizações em segundo plano via Web Workers.

### Endpoints Principais da API REST

| Grupo | Rotas | Finalidade |
| :--- | :--- | :--- |
| **Componentes e Setpoints** | `/v1/componentes/web`, `/v1/componentes/{id}`, `/v1/componentes/atualizarEscopoTemp/{id}`, `/v1/componentes/atualizarEscopoCompleto/{id}` | Leitura em tempo real de todos os módulos, comando remoto Manual/Automático, acionamento de relés e ajuste de limites `Min / Max` e temporizações |
| **Agendamentos Horários** | `/v1/horario/{id}`, `/v1/horario/inserir/{id}`, `/v1/horario/atualizar/{id}`, `/v1/horario/excluir/{id}` | Gestão completa (CRUD) de janelas de funcionamento (`HH:MM`) com ativação/desativação individual |
| **Histórico e Gráficos** | `/v1/registro/listarPorComponente/{id}`, `/v1/registro/listarPorComponenteStatus/{id}`, `/v1/registro/listarRegistrosBoiler`, `/v1/registro/listarTodosComponenteStatus` | Séries temporais por período (`Data de Início` / `Data Final`) com agregação **`Tempo Real`**, **`Por Hora`** e **`Por Dia`**, além do histórico de ciclos `ON/OFF` |

### Telas do Supervisório Web — Controle em Tempo Real

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/pkaislan123/Ordenha/assets/19216392/7e925843-2e45-42ea-94e2-9fc02af606e9" alt="Dashboard Web do Boiler com gauge de nível, termômetro e setpoints" width="100%">
      <br>
      <em><strong>Módulo Boiler:</strong> chave Manual/Automático, controle independente de nível (gauge) e temperatura (<code>60–80 °C</code> com termômetro), além do registro de último acionamento.</em>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/pkaislan123/Ordenha/assets/19216392/d6392922-0ae1-42e3-96fa-5433610f8d3a" alt="Dashboard Web do Reservatório de Água" width="100%">
      <br>
      <em><strong>Módulo Reservatório de Água:</strong> monitoramento em 5 faixas de nível, ajuste do limite mínimo (<code>60%</code>), status da bomba e filtros de consulta histórica.</em>
    </td>
  </tr>
</table>

<p align="center">
  <img src="https://github.com/pkaislan123/Ordenha/assets/19216392/6e3fbf87-0b2d-4802-820e-e166cae1a691" alt="Dashboard Web do módulo de Ventilação" width="760">
  <br>
  <em><strong>Módulo Ventilação:</strong> controle de operação Manual/Automático, faixa térmica configurável, status ativo em tempo real e termômetros visuais dedicados.</em>
</p>

### Agendamentos Horários, Curvas Históricas e Análise de Acionamentos

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/pkaislan123/Ordenha/assets/19216392/ca4d0192-393e-4696-9c9c-caf4e3ebe740" alt="Tabela de programação horária e curva histórica de temperatura por hora" width="100%">
      <br>
      <em><strong>Programação Horária e Curva Térmica:</strong> cadastro de janelas (<code>06:00–07:00</code>) e gráfico histórico de aquecimento (<code>73 °C → 80 °C</code>) agregado por hora.</em>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/pkaislan123/Ordenha/assets/19216392/85b57419-266a-4f95-bad4-85a57e38df9d" alt="Gráfico histórico de nível correlacionado ao status ON/OFF da carga" width="100%">
      <br>
      <em><strong>Correlação Processo × Atuador:</strong> curva de nível percentual (<code>60% → 0%</code>) exibida em conjunto com o gráfico de ciclo de trabalho (<code>Status ON/OFF</code>) da carga.</em>
    </td>
  </tr>
</table>

---

## Contato

- **Autor:** Aislan Silva Costa — Engenharia de Hardware, Sistemas Embarcados e Automação Agroindustrial
- **E-mail:** [comprasaislan@gmail.com](mailto:comprasaislan@gmail.com)
- **LinkedIn:** [linkedin.com/in/aislan-silva-costa-660814341](https://www.linkedin.com/in/aislan-silva-costa-660814341/)

---

## Stack Técnica e Tecnologias Utilizadas

| Categoria | Itens |
| :--- | :--- |
| **Hardware** | `CLP Customizado (Ecossistema Arduino)` `9 Relés de Potência` `2x Sensores Temp./Umidade Ambiente` `2x Sondas de Temperatura de Líquidos` `2x Sensores de Nível` `Módulo Ethernet (RJ45)` `Display LCD 20x4` `Teclado Matricial 4x4` `Fonte Bivolt Automática` `Gabinete Impresso em 3D` `Prensa-Cabos` |
| **Protocolos** | `Ethernet (TCP/IP)` `HTTP / HTTPS` `API REST` `JSON` `I2C / Digital I/O` |
| **Tecnologias** | `C++` `Arduino Framework` `React.js` `JavaScript` `Material UI (MUI)` `Recharts` `D3 Speedometer` `Axios` `Web Workers` `Moment.js` `Automação Agroindustrial` `IHM / SCADA` `IoT` `Impressão 3D` |
