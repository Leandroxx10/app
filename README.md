# SNO - Seu Negócio Online 🚀

Site institucional moderno, elegante e responsivo para a SNO - empresa especializada em criação de presença digital.

## ✨ Características

- 🎨 **Design Moderno**: Tema escuro com glassmorphism e animações suaves
- 📱 **Totalmente Responsivo**: Mobile-first design adaptado para todos os dispositivos  
- 🚀 **Performance Otimizada**: React + FastAPI + MongoDB
- 📧 **Formulário Funcional**: Envio real de emails de contato
- 💬 **Integração WhatsApp**: Botões diretos para WhatsApp (+55 11 96329-0107)
- 🛡️ **Segurança**: Rate limiting e validação completa de dados
- 📊 **Analytics**: Armazenamento de dados de contato no MongoDB

## 🛠️ Tecnologias Utilizadas

### Frontend
- **React 19** - Interface moderna e dinâmica
- **Tailwind CSS** - Styling responsivo e consistente
- **Shadcn/ui** - Componentes elegantes e acessíveis
- **Lucide React** - Ícones modernos e limpos
- **React Router** - Navegação entre páginas

### Backend  
- **FastAPI** - API rápida e moderna
- **Python 3.11** - Linguagem robusta e confiável
- **MongoDB** - Banco de dados NoSQL flexível
- **Pydantic** - Validação de dados e serialização
- **Motor** - Driver assíncrono para MongoDB

## 🏗️ Estrutura do Projeto

```
sno-website/
├── frontend/          # Aplicação React
│   ├── src/
│   │   ├── components/    # Componentes React
│   │   │   ├── ui/       # Componentes Shadcn/ui
│   │   │   ├── Header.jsx
│   │   │   ├── Hero.jsx
│   │   │   ├── About.jsx
│   │   │   ├── Services.jsx
│   │   │   ├── Plans.jsx
│   │   │   ├── Team.jsx
│   │   │   ├── Testimonials.jsx
│   │   │   ├── Contact.jsx
│   │   │   ├── Footer.jsx
│   │   │   └── WhatsAppFloat.jsx
│   │   ├── data/         # Dados e configurações
│   │   ├── services/     # Serviços de API
│   │   └── hooks/        # React hooks customizados
│   └── public/        # Arquivos estáticos
├── backend/           # API FastAPI
│   ├── server.py      # Servidor principal
│   ├── models.py      # Modelos Pydantic
│   ├── email_service.py # Serviço de email
│   └── rate_limiter.py  # Sistema de rate limiting
└── README.md          # Este arquivo
```

## 📋 Seções do Site

1. **Header** - Navegação fixa e responsiva
2. **Hero** - Apresentação principal com CTA
3. **Sobre** - História e valores da SNO
4. **Serviços** - Landing pages, cardápios digitais, convites
5. **Planos** - Essencial (R$149), Profissional (R$249), Premium (R$399)
6. **Equipe** - Time de profissionais especializados
7. **Depoimentos** - Avaliações de clientes satisfeitos
8. **Contato** - Formulário funcional + informações
9. **Footer** - Links e informações da empresa

## 🚀 Deploy no Netlify

### Configuração Frontend (Netlify)

1. **Conectar Repositório**:
   - Acesse [Netlify](https://netlify.com)
   - Clique em "New site from Git" 
   - Conecte sua conta GitHub
   - Selecione este repositório

2. **Configurações de Build**:
   - **Base directory**: `frontend`
   - **Build command**: `yarn build` 
   - **Publish directory**: `frontend/build`

3. **Variáveis de Ambiente**:
   ```
   REACT_APP_BACKEND_URL=https://sua-api.herokuapp.com
   ```

### Deploy do Backend (Opcional)

Para deploy completo com backend, considere:
- **Heroku** ou **Railway** para o FastAPI
- **MongoDB Atlas** para o banco de dados
- **SendGrid** ou **Amazon SES** para emails

## 🔧 Desenvolvimento Local

### Pré-requisitos
- Node.js 16+
- Python 3.11+
- MongoDB
- Git

### Instalação Frontend
```bash
cd frontend
npm install
npm start
```

### Instalação Backend
```bash
cd backend
pip install -r requirements.txt
uvicorn server:app --reload --port 8001
```

## 📧 Configuração de Email

Para ativar o envio real de emails, configure as variáveis de ambiente:

```env
SMTP_USERNAME=seu@email.com
SMTP_PASSWORD=sua_senha
SMTP_FROM_EMAIL=noreply@sno.digital
```

## 📞 Contato

- **WhatsApp**: +55 11 96329-0107
- **Email**: contato@sno.digital  
- **Instagram**: @sno.digital

## 📄 Licença

© 2025 SNO - Seu Negócio Online. Todos os direitos reservados.

---

⭐ **Desenvolvido com foco na conversão e experiência do usuário**
