# Portfólio — Rhuan Lucas Dos Santos Pinto

Site pessoal com meus projetos, stack, experiência e um formulário de contato que envia e-mail.

## Funcionalidades

- Página única com seções Sobre, Skills, Projetos, Experiência e Contato
- Cases com prints dos projetos (Sistema da Escola, Smmarts)
- Tema claro/escuro e layout responsivo
- Formulário de contato com envio por SMTP

## Tecnologias

Python 3.12 · Flask · Gunicorn · HTML · CSS · JavaScript

## Como rodar

```bash
git clone https://github.com/RhuAlS123/portfolio.git
cd portfolio
python -m venv venv
venv\Scripts\activate        # Windows  (Linux/Mac: source venv/bin/activate)
pip install -r requirements.txt
python main.py
```

Acesse `http://localhost:5000`.

### Variáveis de ambiente

| Variável | Uso | Padrão |
|---|---|---|
| `MAIL_USERNAME` / `MAIL_PASSWORD` | conta SMTP que envia o formulário | — (obrigatório para o contato funcionar) |
| `MAIL_SERVER` / `MAIL_PORT` | servidor SMTP | `smtp.gmail.com` / `587` |
| `MAIL_TO` | quem recebe as mensagens | e-mail do autor |
| `FLASK_SECRET_KEY` | chave de sessão | valor de desenvolvimento |
| `FLASK_DEBUG` | `1` liga o modo debug | `1` |

No Gmail, use uma [senha de app](https://myaccount.google.com/apppasswords), não a senha da conta.

## Deploy

O projeto já tem `Procfile` e `runtime.txt`, então sobe direto em plataformas como Render, Railway ou Heroku:

```
web: gunicorn main:app --bind 0.0.0.0:$PORT
```

Lembre de definir `FLASK_DEBUG=0` e um `FLASK_SECRET_KEY` próprio em produção.
