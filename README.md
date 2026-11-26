# Olá, eu sou o Pequeno

Desenvolvedor Python. Transformo tarefas repetitivas em automações robustas, integrações e sistemas que resolvem problemas reais e devolvem tempo às pessoas.

## O que eu faço

- **Automação web:** Selenium para controlar navegadores e Scrapy para extrair dados em escala.
- **Chatbots:** assistentes virtuais que atendem, conversam e simplificam fluxos de trabalho de usuários e empresas.
- **Integração com APIs:** conexão entre plataformas e serviços, com dados trafegando de forma segura e eficiente.
- **Dados:** consultas e tratamento em SQL, PostgreSQL e BigQuery.

## Projetos

### Produtos

- **[Auto Rainjazz](https://github.com/LucasPequenoSterzeck/auto-rainjazz)**: jazz suave gerado em tempo real no próprio dispositivo, sobre ruído de chuva, para foco e relaxamento. Harmonia por regras, melodia com cadeias de Markov e piano por samples.

- **Applicaflow:** torre de controle de ocorrências operacionais, oferecida como SaaS para várias empresas. Cada problema da operação recebe um diagnóstico guiado por árvore de decisão, um responsável e um prazo (SLA) no calendário da filial. Também ganha uma escada de acionamento que sobe sozinha por e-mail, WhatsApp e Telegram. Feito em TypeScript de ponta a ponta: Fastify, React, PostgreSQL com isolamento por empresa (RLS), filas com pg-boss e tempo real por SSE.
- **Hub Applica Data:** vitrine das demonstrações comerciais da empresa. Cada pessoa entra com login ou com um link de acesso rápido e vê só as demos liberadas para ela. Nenhuma demo fica exposta: o gateway nginx consulta a API antes de abrir cada uma. FastAPI, React, Vite e PostgreSQL, tudo em Docker.
- **Applica PMO:** portal do escritório de projetos, com linha de base contratual versionada, medição semanal, SPI, change requests, status report e controle de horas. React, NestJS, Prisma e PostgreSQL.

### Automação, integrações e dados

- **Chatbot comercial no WhatsApp:** os representantes de vendas de uma indústria fazem pedidos, acompanham o status e recebem avisos de pedido aprovado, nota fiscal emitida e resumo da semana pelo WhatsApp. O bot consulta o ERP em SQL Server, grava o pedido no portal do ERP por RPA e roda no servidor do cliente com Docker Compose. FastAPI, SQLAlchemy, PostgreSQL e Airflow.
- **Kanban de Pátio:** quadro das carretas de um pátio industrial em três colunas (no campo, carregadas e vazias), com perfis de acesso e registro de cada movimento. Os dados vêm do BigQuery. Começou como um bot de Telegram para motoristas, líderes e gerentes. FastAPI, Jinja e BigQuery.
- **Monitoramento de operação de campo:** um scraper coleta os dados dos equipamentos numa plataforma de telemetria e leva ao BigQuery em camadas (bronze, prata e ouro) para os painéis em Power BI. Um monitor de regras dispara alertas e relatórios agendados pelo WhatsApp. Python, Google Cloud e Docker.
- **ETA de cargas:** previsão de chegada das cargas em trânsito pela malha viária real, da última posição do rastreador até o cliente. O motor de rotas Valhalla roda local no Docker, sem API paga nem limite de consultas, e um portal web se atualiza sozinho. Python e FastAPI.
- **Integrações de alertas de viagem:** monitores que leem a cada minuto os alertas de viagem de transportadoras e abrem as ocorrências sozinhos, sem duplicar alerta e sem perder alerta novo. Python e PostgreSQL.
- **CRM de cotações por WhatsApp:** CRM instalado no próprio computador da empresa, sem nuvem, com um bot de WhatsApp por vendedor, cada um no seu container. React, FastAPI, PostgreSQL e whatsapp-web.js.

### Áudio e IA local

- **Open Rec Ops:** transcrição de gravações que separa quem fala sem cadastrar ninguém. Roda local no Mac por padrão (Whisper no MLX), com a nuvem como opção. Tem editor de trechos com desfazer, pastas e tags, e gera a ata por IA, com as decisões e os encaminhamentos com responsável e prazo. Python, FastAPI e JavaScript sem etapa de build.
- **Agente de voz local:** conversa por voz em português rodando 100% no Mac, sem nenhum provedor externo. Junta detecção de fala, Whisper, Qwen3 pelo Ollama e a voz do Kokoro, e fala com o navegador

## Conhecimentos

**Linguagens:** Python, Node, SQL, TypeScript

**Backend e dados:** PostgreSQL, BigQuery, APIs REST, Scrapy, Selenium

**Frontend:** Preact, Vite, HTML, CSS

**Infraestrutura e ferramentas:** Git, GitHub Actions, Docker, Linux, Postman

## Contato

[LinkedIn](https://www.linkedin.com/in/lucas-p-a87365108)
