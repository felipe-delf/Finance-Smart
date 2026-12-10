# Finance-Smart

Plataforma de gestão financeira construída com arquitetura de microsserviços em **Python (FastAPI)**, banco de dados **Microsoft SQL Server** com triggers **T-SQL** e frontend em **React + TypeScript**, orquestrados via **Docker Compose**.

## Arquitetura

- **Frontend (`Front/financesmart/`)**: aplicação web desenvolvida com **React**, **TypeScript**, **React Router** e **Vite** (exposta na porta `5173`).
- **`auth_service` (`backend/auth_service/` — porta `8001`)**: microsserviço FastAPI para autenticação e gestão de usuários (PyJWT, Argon2 via `argon2-cffi`, PyODBC e integração com o `email_service`).
- **`transacoes_service` (`backend/transacoes_service/` — porta `8002`)**: microsserviço FastAPI responsável pelo registro e consulta de transações financeiras (PyODBC, PyJWT).
- **`email_service` (`backend/email_service/` — porta `8003`)**: microsserviço FastAPI para disparo de e-mails via SMTP (`python-dotenv`).
- **SQL Server & Inicialização (`sqlserver` / `db-init`)**: container Microsoft SQL Server 2022 inicializado pelo script `backend/import-data.sh` com os arquivos T-SQL em `backend/queries/`:
  - `backend/queries/tabelas_e_banco/CRIACAO_DB_E_TABELAS.sql` — criação do banco `FINANCE_SMART` e tabelas.
  - `backend/queries/triggers/TR_GERENCIA_SALDO.sql` — trigger T-SQL para gerenciamento de saldo.

## Estrutura do Projeto

```text
├── Documentacao/
├── Front/
│   ├── financesmart/          # Aplicação React + TypeScript + Vite
│   └── Dockerfile
├── backend/
│   ├── auth_service/          # Microsserviço de autenticação (FastAPI)
│   ├── transacoes_service/    # Microsserviço de transações (FastAPI)
│   ├── email_service/         # Microsserviço de envio de e-mails (FastAPI)
│   ├── queries/               # Scripts SQL Server / T-SQL (tabelas e triggers)
│   ├── import-data.sh         # Script de inicialização do banco no Docker
│   └── .env.example           # Modelo de variáveis de ambiente
├── .gitignore
└── docker-compose.yml
```

## Configuração e Execução com Docker

### 1. Configurar variáveis de ambiente

Copie o arquivo de exemplo e preencha com as suas credenciais antes de subir os containers:

```bash
cp backend/.env.example backend/.env
```

Variáveis definidas em `backend/.env.example`:
- `SECRET_KEY` — chave secreta para assinatura dos tokens JWT
- `DB_PASSWORD` — senha de acesso ao SQL Server
- `EMAIL_SERVICE_URL` — URL interna do serviço de e-mail (ex.: `http://email_service:8003/send-email`)
- `EMAIL_USER`, `EMAIL_PASS`, `EMAIL_HOST`, `EMAIL_PORT` — configurações SMTP

### 2. Subir os containers

```bash
docker compose up -d --build
```

### Serviços disponíveis

| Serviço | Porta |
| --- | --- |
| Frontend | `http://localhost:5173` |
| `auth_service` | `http://localhost:8001` |
| `transacoes_service` | `http://localhost:8002` |
| `email_service` | `http://localhost:8003` |
| SQL Server | `localhost:1434` |
