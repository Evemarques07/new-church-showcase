<div align="center">

# ⛪ New Church — Sistema de Gestão Eclesiástica

### Plataforma PWA completa para administração de igrejas

![React](https://img.shields.io/badge/React_19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Vite](https://img.shields.io/badge/Vite_7-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)

</div>

---

## 📋 Sobre o Projeto

**New Church** é uma plataforma PWA de gestão eclesiástica com mais de **51 componentes React**, **23 serviços** e **Cloud Functions em Python**. Construído com Firebase (Auth, Firestore, Storage, Functions, Messaging e Hosting), o sistema oferece uma solução completa para administração de igrejas — desde o financeiro até devocionais diários com push notifications.

> ⚠️ Este repositório é uma vitrine do projeto. O código-fonte é mantido em repositório privado.

---

## 🏗️ Arquitetura

```
┌──────────────────────────────────────────────┐
│              PWA (React 19 + Vite 7)         │
│        51 Componentes · 23 Services          │
│     Lazy Loading · Code Splitting · PWA      │
├──────────────────────────────────────────────┤
│              Firebase Platform               │
│  ┌──────────┐ ┌──────────┐ ┌──────────────┐ │
│  │   Auth   │ │Firestore │ │   Storage    │ │
│  │Google+CPF│ │ 15 cols  │ │ Files/Images │ │
│  └──────────┘ └──────────┘ └──────────────┘ │
│  ┌──────────────────┐ ┌───────────────────┐  │
│  │ Cloud Functions  │ │  Cloud Messaging  │  │
│  │   Python 3.10    │ │   FCM Push Notif  │  │
│  └──────────────────┘ └───────────────────┘  │
├──────────────────────────────────────────────┤
│         CI/CD · GitHub Actions               │
│     Firebase Hosting · Auto Deploy           │
└──────────────────────────────────────────────┘
```

---

## 🚀 Módulos

### 🔐 Autenticação & Autorização
- Login com **Google OAuth** e autenticação customizada por **CPF + Senha** (BCrypt)
- **10 níveis de acesso** hierárquicos: Membro → Diácono → Tesoureiro → Secretário → Presbítero → Pastor → Desenvolvedor
- **RBAC** com guards em rotas (PrivateRoute, AdminRoute, DeveloperRoute)
- Regras de segurança no Firestore e Storage por role

### 👥 Gestão de Membros
- Cadastro completo: dados pessoais, contato, família, classificação, batismo
- Importação/exportação em massa via **Excel (XLSX)**
- Busca por nome, CPF, status · Paginação configurável
- Audit trail (created_by, updated_by, timestamps)
- Auto-incremento de IDs via Firestore counters

### 💰 Módulo Financeiro
- Entradas: dízimos, ofertas, doações, eventos — com múltiplos caixas (Geral, Missões, Construção)
- Saídas: categorizadas (água, luz, manutenção, salários)
- Relatórios em **PDF** (ReportLab server-side) e **Excel**
- Dashboard com balanço em tempo real
- "Minhas Contribuições" — histórico pessoal por membro
- Relatório público (read-only) para transparência

### 🏛️ Patrimônio
- Cadastro de bens: móveis, imóveis, equipamentos, veículos, instrumentos, tecnologia
- Métodos de depreciação: linear, soma de dígitos, saldo decrescente
- **Sistema de irregularidades**: membros reportam problemas com prioridade (baixa → urgente)
- Fluxo de resolução: Pendente → Análise → Em andamento → Resolvido
- Notificação automática aos diretores via FCM

### 📅 Eventos & Escalas
- Criação de eventos com recorrência e inscrições
- Escalas de louvor, som, portaria, limpeza
- Visualização pessoal "Minhas Escalas"
- Lembretes automáticos por push notification

### 📖 Devocionais Diários
- Criação por presbíteros: texto bíblico, reflexão, aplicação
- Suporte a imagem e áudio
- Push notification diário agendado (6h via Cloud Function)
- Interações: curtidas e favoritos
- Integração com API bíblica (YouVersion)

### 📁 Gestão de Arquivos
- Upload de atas, documentos e fotos (até 50MB)
- Organização por categorias · Controle de acesso por role
- Firebase Storage com regras de segurança

### 🌐 Área do Visitante (Pública)
- Carousel de imagens, horários de culto, informações da igreja
- Acesso sem autenticação · Design responsivo

### 🔔 Notificações Push (FCM)
- Notificações individuais, em massa e por tópico
- Triggers automáticos: nova irregularidade, evento, escala, devocional
- Gerenciamento de tokens por dispositivo

### 📊 Sistema de Logs
- Captura centralizada de erros: tipo, stack, componente, rota
- Informações de dispositivo e usuário · Níveis de severidade
- Dashboard de erros para desenvolvedores

---

## 🛠️ Stack Completa

| Camada | Tecnologia |
|--------|-----------|
| **Frontend** | React 19 · Vite 7 · React Router 7 · Lucide Icons |
| **Backend** | Firebase Cloud Functions (Python 3.10) · Flask-CORS |
| **Database** | Cloud Firestore (15 collections) |
| **Auth** | Firebase Auth · Google OAuth · CPF/BCrypt |
| **Storage** | Firebase Storage · Regras por role |
| **Push** | Firebase Cloud Messaging (FCM) · VAPID |
| **PDF/Excel** | jsPDF + ReportLab (server) · XLSX · ExcelJS |
| **Animações** | Lottie React |
| **PWA** | Service Worker · Web Manifest · Offline-first |
| **CI/CD** | GitHub Actions → Firebase Hosting |
| **Temas** | 5 temas (Light, Dark, Blue, Green, Purple) |

---

## 📱 PWA — Progressive Web App

- Instalável em **mobile e desktop**
- **Offline-first**: Service Worker com cache strategies
- Push notifications via FCM
- Code splitting automático (vendor-react, vendor-firebase, vendor-ui)
- Cache: assets imutáveis (1 ano), index.html sem cache

---

## 📐 Banco de Dados — 15 Collections Firestore

`users` · `membros` · `entradas_financeiras` · `saidas_financeiras` · `patrimonio` · `irregularidades` · `eventos` · `escalas` · `devocionais` · `devocionais_interacoes` · `convites` · `arquivos` · `fcm_tokens` · `role_history` · `error_logs`

---

## 👨‍💻 Autor

Desenvolvido por [Everton Marques](https://github.com/Evemarques07)

---

<div align="center">

*Projeto privado — código-fonte não disponível para clone.*

</div>
