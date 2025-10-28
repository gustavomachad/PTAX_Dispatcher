# Dispatcher – PTAX

Processo responsável por coletar as cotações do dólar (via API Olinda BACEN) e do euro (via web scraping no site do BACEN).  
Os valores obtidos são organizados em um DataTable e adicionados como itens em uma fila do Orchestrator.  
Inclui tratamento de erros, controle de duplicados e encerramento automático de processos abertos.

## Requisitos
- UiPath Studio / Assistant
- Conexão com Orchestrator e fila criada
- Acesso à internet para API e site do BACEN

## Execução
1. Abrir o projeto no UiPath Studio
2. Configurar `Config.xlsx` conforme necessário
3. Rodar o Dispatcher
4. Verificar no Orchestrator se os itens USD e EUR foram adicionados à fila
