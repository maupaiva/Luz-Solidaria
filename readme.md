# ⚡ Luz Solidária — Plataforma CitizenTech para Gestão Comunitária de Apagões







> **Conectando solidariedade e tecnologia onde a rede elétrica não chega.**  
> Projeto desenvolvido para a **Global Solution (1º Semestre — Análise e Desenvolvimento de Sistemas | FIAP)**.

📺 **[Assista ao Pitch Oficial no YouTube](https://youtu.be/KV1pO_Yn_OI)**

---

## 📌 Visão Geral e Problema

Tempestades intensas em metrópoles como São Paulo têm provocado apagões prolongados que deixam milhões de cidadãos sem energia elétrica por dias. Em cenários de crise, a falta de comunicação e de infraestrutura básica gera impactos severos:

- **Risco à saúde:** pessoas dependentes de medicamentos termolábeis (como insulina) perdem doses vitais por falta de refrigeração.
- **Isolamento e perda de renda:** celulares descarregados e ausência de internet impedem contato com familiares, atendimento médico e trabalho remoto.
- **Desperdício em pequenos comércios:** estabelecimentos perdem estoques refrigerados sem conseguir acionar redes de apoio a tempo.

A **Luz Solidária** nasce como uma plataforma web **CitizenTech** leve e resiliente, projetada para operar em redes 3G/4G instáveis (com *Modo Economia de Dados Ativo*), conectando cidadãos em situação de vulnerabilidade a pontos de apoio comunitários com geradores ou energia restabelecida.

---

## 🚀 Principais Funcionalidades

### 1. Mapa & Apoio Comunitário
- Busca geolocalizada de **Pontos de Apoio** próximos (padarias, farmácias, coworkings e moradores voluntários).
- Filtros rápidos por necessidade crítica: **Tomadas**, **Insulina (Refrigeração)** e **Wi-Fi**.
- Visualização de distância, horário de funcionamento, vagas disponíveis e rota até o local.

### 2. Dashboard & Risco IA (Análise Preditiva)
- **Mapa de Risco de Apagão:** camada preditiva que classifica bairros em risco **Baixo**, **Moderado** ou **Crítico** antes da chegada da tempestade.
- **Alertas Preventivos:** notificações antecipadas (ex.: ventos de 70 km/h previstos pelo CGE-SP em 2h) para que anfitriões verifiquem combustível de geradores e reservem espaço para medicamentos.
- **Painel de Impacto:** acompanhamento de conexões realizadas, doses de medicamentos preservadas e tempo médio de busca por ajuda.

### 3. Cadastro Rápido de Pontos ("Oferecer Apoio")
- Fluxo em etapa única para estabelecimentos e voluntários cadastrarem endereço, recursos compartilháveis (tomadas, Wi-Fi, geladeira para remédios) e limite de vagas.
- Atualização instantânea de **Status do Gerador** (gerador ligado e combustível verificado) durante alertas ativos.

---

## 🎨 UX/UI Design e Acessibilidade sob Pressão

As interfaces foram prototipadas no **Figma** (versões Desktop e Mobile) com foco em cenários de emergência e baixa visibilidade:

| Princípio Aplicado | Decisão de Design | Impacto para o Usuário |
| :--- | :--- | :--- |
| **Dark Mode Funcional** | Interface escura como padrão | Reduz o consumo de bateria do smartphone durante apagões prolongados. |
| **Lei da Proximidade (Gestalt)** | Agrupamento de filtros e ações vitais com alto contraste | Reduz a carga cognitiva e permite toque rápido em momentos de pânico. |
| **Acessibilidade Visual** | Tipografia sem serifa e contraste elevado | Garante legibilidade imediata em ambientes com baixa iluminação física. |
| **Resiliência de Rede** | Portal web leve sem necessidade de instalação | Funciona diretamente no navegador mesmo em conexões 3G/4G instáveis. |

### Protótipos das Telas

🎨 **[Abrir projeto completo no Figma](https://www.figma.com/design/dZ2dqwKwwoM8Oq49UCRt1N/Global-Solution---Luz-Solid%C3%A1ria?t=Tbt5iKKko8kUfaef-1)**

- **Mapa & Apoio (Tela Inicial):** visualização de pontos próximos, filtros de emergência e camada de risco integrada.  
  
<img width="956" height="598" alt="Tela Inicial" src="https://github.com/user-attachments/assets/1a6f0aeb-734b-4051-a828-39e9a3916242" />


- **Mapa Preditivo de Risco de Apagão:** monitoramento em tempo real por bairro com legenda de criticidade.  
  
  <img width="781" height="396" alt="Mapa Risco" src="https://github.com/user-attachments/assets/5db14c1f-24b7-427d-8662-abd52e01ecfb" />


---

## 🤖 Inteligência Artificial Aplicada

O módulo de IA atua de forma preventiva para antecipar gargalos de energia antes que o apagão aconteça:

1. **Entrada de Dados:** integração de previsões meteorológicas do **CGE-SP** (índice pluviométrico e velocidade dos ventos) com o histórico de ocorrências e densidade arbórea por bairro.
2. **Processamento:** modelo de análise preditiva com cruzamento espacial para calcular a probabilidade de queda de energia e a duração estimada do evento.
3. **Saída Acionável:** geração automática do **Mapa de Risco de Apagão** e recomendações preventivas no dashboard dos pontos parceiros.

---

## 🗄️ Modelagem de Dados (Oracle SQL Developer Data Modeler)

A arquitetura de dados foi projetada nos modelos **Lógico** e **Físico (Relacional)** para Oracle Database, contemplando integridade referencial, chaves únicas e índices compostos para consultas geoespaciais e de disponibilidade em tempo real.

| Tabela | Responsabilidade Principal | Destaques Técnicos |
| :--- | :--- | :--- |
| `TB_USUARIO` | Cadastro de cidadãos solicitantes e anfitriões | `UK_USUARIO_EMAIL`, `UK_USUARIO_DOCUMENTO`, flag `grupo_vulneravel` e `senha_hash` |
| `TB_BAIRRO` | Mapeamento territorial e arborização | `UK_BAIRRO_NOME`, `zona_cidade`, `qtd_arvores_cadastradas` |
| `TB_PONTO_APOIO` | Locais com energia/gerador disponíveis | Coordenadas (`latitude`, `longitude`), `IDX_PONTO_BAIRRO_STATUS`, `IDX_PONTO_COORDENADAS` |
| `TB_RECURSO_OFERTADO` | Catálogo de recursos (Tomadas, Wi-Fi, Refrigeração) | `UK_RECURSO_NOME`, identificador visual de ícone |
| `TB_PONTO_RECURSO` | Controle de capacidade por recurso em cada ponto | Chave primária composta `(id_ponto, id_recurso)` e `vagas_disponiveis` |
| `TB_CONEXAO_APOIO` | Registro de atendimentos, check-in/out e impacto | `IDX_CONEXAO_STATUS_MED` e indicador `medicamento_salvo` |
| `TB_HISTORICO_INCIDENTE_BAIRRO` | Base histórica para treinamento da IA | Pluviometria (mm), vento (km/h), quedas de árvores e duração média |
| `TB_PREVISAO_RISCO_IA` | Previsões geradas pelo modelo preditivo | `probabilidade_apagao_pct`, `nivel_alerta`, `recomendacao_preventiva` (`CLOB`) e `IDX_PREVISAO_BAIRRO_VAL` |

Os diagramas completos (`Logical.pdf` e `Relational.pdf`) e o projeto fonte do Data Modeler (`luz_solidaria.dmd`) estão disponíveis na pasta `SQL/`.

---

## 🌍 Alinhamento com os ODS da ONU (Agenda 2030) e Métricas de Impacto

### Objetivos de Desenvolvimento Sustentável
- **ODS 3 — Saúde e Bem-estar:** prevenção do descarte de medicamentos termolábeis por meio de refrigeração colaborativa comunitária.
- **ODS 9 — Indústria, Inovação e Infraestrutura:** provisão de infraestrutura digital leve capaz de operar quando a infraestrutura física colapsa.
- **ODS 11 — Cidades e Comunidades Sustentáveis:** fortalecimento da resiliência urbana e da coesão comunitária diante de eventos climáticos extremos.

### Indicadores de Sucesso (KPIs)
- **Tempo Médio de Localização:** meta de `< 2 min` para o cidadão encontrar um ponto de apoio ativo.
- **Conexões de Ajuda Realizadas:** meta de `500+` interações bem-sucedidas por evento crítico.
- **Medicamentos Preservados:** meta de `> 200 litros` em capacidade de refrigeração salva do descarte.

---

## 📂 Estrutura do Repositório

```text
luz-solidaria-citizentech/
├── README.md
├── docs/
│   ├── Global Solution (CitizenTech) - Luz Solidária.pdf
│   ├── slides_GS.pdf
│   └── telas_GS.pdf
│   
├── assets/
│   ├── Tela Inicial.PNG
│   └── Mapa Risco.PNG
└── sql/
    ├── Logical.pdf
    ├── Relational.pdf
    ├── luz_solidaria.dmd
    └── luz_solidaria/
```

---

## 👨‍💻 Autor

**Mauricio Paiva Barbosa**  
Estudante de Análise e Desenvolvimento de Sistemas — **FIAP**  
[LinkedIn](https://www.linkedin.com/in/mauricio-paiva-/)
