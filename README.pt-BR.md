<div align="center">

# Nathan Ferreira de Lima

**Analista de Sistemas · Técnico em Mecatrônica**

Sistemas elétricos · Sistemas embarcados · IA industrial · Software de engenharia

*Desenvolvo software que entende o mundo físico.*

[English](https://github.com/nathanflima99) · [Código público](https://github.com/nathanflima99/ai-sales-agent-challenge)

</div>

Na **E&S Sistemas Elétricos**, em Guarulhos (SP), trabalho com proteção, ensaios e comissionamento de instalações de média e baixa tensão. Também desenvolvo ferramentas para quem prepara o orçamento, planeja o serviço e executa os ensaios em campo.

## Cabin Builder · Sistemas elétricos

**Projeto piloto com o AI Training Lab.** Estou testando como aproveitar um único levantamento de uma cabine elétrica para desenhar o diagrama unifilar, verificar a rede com o **pandapower** e gerar um modelo **IFC** editável.

![Projeto piloto do Cabin Builder. O levantamento de campo alimenta um modelo de rede para gerar o unifilar, verificar a rede e criar o modelo BIM.](assets/cabin-builder-pt.svg)

Em um teste com dados simulados, o modelo **Qwen** rodando localmente reproduziu as ligações entre cinco componentes compatíveis. Na verificação da rede, o sistema identificou um transformador sem dados de potência, tensões e impedância e bloqueou o estudo. Assim, a equipe de campo saberia exatamente quais dados de placa ainda faltavam.

## Volt · Agente de IA para serviços de engenharia

Desenvolvo o **Volt** na E&S para ajudar a equipe desde o orçamento até a execução em campo. Volt é o nome interno do projeto. O agente consegue localizar orçamentos semelhantes e consultar o quadro Kanban de cada ordem de serviço na **ES-Platform**.

![O Volt consulta as pendências de um serviço. Para atualizar uma tarefa, é preciso que uma pessoa aprove a mudança.](assets/volt-pt.svg)

> “Quais ensaios ainda estão pendentes neste serviço?”

O Volt consulta o quadro para responder. Se o técnico pedir para mover o ensaio de um relé para *Em andamento*, o Volt propõe a alteração e aguarda aprovação. As permissões do técnico continuam valendo.

### ES-Platform · Gestão de serviços de campo

Estou migrando o ERP da E&S de Streamlit e SQLite para FastAPI, Next.js e PostgreSQL. Um dos desafios é preservar as regras de formação de preços, acompanhamento de propostas, sincronização de vendas com o Conta Azul e agendamento das equipes. Cada serviço tem seu próprio quadro de tarefas, equipamentos e prazos.

## FleetBox · Sistemas embarcados

**Protótipo.** O motorista aproxima o cartão NFC. A partir daí, a ideia é que o ESP32 registre a viagem usando GNSS, guarde os dados quando faltar sinal e sincronize tudo via 4G assim que a conexão voltar. Também trabalho no projeto da placa no **KiCad** e do gabinete no **FreeCAD**.

![Projeto do FleetBox. O ESP32 combina identificação do motorista por NFC e localização por GNSS para sincronizar os registros com a gestão de frota via 4G.](assets/fleetbox-pt.svg)

## Na bancada

- **Equipamentos de ensaio** — Modernização de malas de injeção de corrente e desenvolvimento de instrumentos com PIC e STM32 para ensaios de relés e disjuntores.
- **PCB Factory** — Testes de conversão de arquivos Gerber e Excellon em instruções para máquinas a laser e CNC com GRBL.
- **TV-2000** — Projeto de uma máquina de tratamento a termovácuo de óleo isolante de transformadores.

## Projeto público

### [AI Sales Agent](https://github.com/nathanflima99/ai-sales-agent-challenge)

Faça uma pergunta sobre **203.635 registros de vendas** e confira o SQL por trás da resposta. O modelo de linguagem interpreta a pergunta, o DuckDB calcula os valores e a API devolve a consulta junto com o resultado.

---

**Software** · Python, TypeScript, C/C++, FastAPI, Next.js, PostgreSQL, PySide6  
**IA e automação** · Ollama, Qwen, MCP, n8n, Docker, Linux, GitHub Actions  
**Hardware e engenharia** · ESP-IDF, PIC, STM32, KiCad, FreeCAD, pandapower, IfcOpenShell
