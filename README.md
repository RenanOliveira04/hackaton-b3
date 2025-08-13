### hackaton-b3 — Demo: RAG in n8n (Docker)

Projeto para executar localmente o n8n com o workflow “Demo: RAG in n8n” importado automaticamente via Docker.

### Visão geral

- Container n8n exposto em `http://localhost:5678`
- Import automático do workflow `workflows/Demo_RAG in n8n.json`
- Instalação do pacote comunitário `n8n-nodes-oracle-cloud` no boot

### Pré-requisitos

- Docker e Docker Compose instalados

### Como subir

No PowerShell (Windows):

```powershell
cd "C:\Users\Usuário\Desktop\projeto"
docker compose pull
docker compose up -d
```

Abra o n8n: `http://localhost:5678`

### Após subir o container

1) No n8n, abra o workflow importado “Demo: RAG in n8n”.
2) Reconfigure as credenciais da Oracle em cada nó que usa OCI:
   - `OCI Generative AI Chat Model`
   - `Embeddings OCI Generative AI`
   Crie/seleciona a credencial “Oracle Cloud Infrastructure account” com seu tenancy/keys.
3) Execute o fluxo de “Load Data” (upload do arquivo) e depois use o “Retriever” (chat) para perguntar sobre o conteúdo.

### Estrutura do projeto

- `docker-compose.yml`: Serviço do n8n com import automático do workflow e instalação de pacotes comunitários.
- `workflows/Demo_RAG in n8n.json`: Workflow de exemplo (RAG) a ser importado no boot.
- `n8n_data/`: Volume persistente (será criado ao subir) para dados do n8n.

### Variáveis de ambiente (compose)

- `N8N_HOST=localhost`
- `N8N_PORT=5678`
- `N8N_PROTOCOL=http`
- `WEBHOOK_URL=http://localhost:5678/`
- `GENERIC_TIMEZONE=America/Sao_Paulo`
- `N8N_EDITOR_BASE_URL=http://localhost:5678/`
- `N8N_PERSONALIZATION_ENABLED=false`
- `N8N_DIAGNOSTICS_ENABLED=false`
- `N8N_COMMUNITY_PACKAGES=n8n-nodes-oracle-cloud`
- `N8N_IMPORT_DIR=/home/node/.n8n/workflows`
- `N8N_IMPORT_ACTION=overwrite`

Opcional (recomendado pelo n8n):
- `N8N_RUNNERS_ENABLED=true`

Se precisar customizar, edite `docker-compose.yml`. Para ambientes, considere usar um `.env` (não incluído por padrão).

### Comandos úteis

```powershell
# Subir em background
docker compose up -d

# Ver logs
docker compose logs -f

# Parar
docker compose down
```

### Dicas e troubleshooting

- Porta 5678 ocupada: altere a porta mapeada em `docker-compose.yml` (ex.: `8080:5678`).
- Reimportar workflow: com o serviço parado (`docker compose down`), remova `n8n_data/` para forçar reimport na próxima subida. Cuidado: isso apaga dados locais do n8n.
- Community Nodes (OCI): habilite em Settings > Community nodes. Após habilitar, reinicie o container e dê hard refresh (Ctrl+F5). Se necessário, importe o workflow manualmente:
  ```powershell
  docker compose exec -T -u node n8n n8n import:workflow --input "/home/node/.n8n/workflows/Demo_RAG in n8n.json" --overwrite
  ```

### Licença

Uso interno para o hackaton. Ajuste conforme a necessidade do time.


