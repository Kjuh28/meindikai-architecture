# 🚀 MeIndikai — Estudo de Caso & Arquitetura

Bem-vindo! Este repositório foi criado para documentar a minha atuação técnica, decisões de arquitetura e contribuições no desenvolvimento da plataforma **MeIndikai**. 

> ⚠️ **Nota de Confidencialidade:** O código-fonte original desta aplicação é privado devido a direitos de propriedade intelectual da empresa. Este espaço serve como um portfólio técnico detalhando a engenharia por trás do produto.

---

## 📋 Sobre o Projeto
O MeIndikai é uma plataforma voltada para prestação de serviços de forma geral, seja por profissionais formais ou informais. O ecossistema é composto por um aplicativo mobile robusto, APIs de alta performance no backend e uma camada web especializada para onboarding e engajamento.

## 🛠️ Minhas Contribuições Técnicas

### 🽪 1. Engenharia de Backend & Arquitetura de Dados
No core do ecossistema backend, atuei ativamente no design e na implementação das regras de negócio, com foco em escalabilidade e consistência:
* **Desenvolvimento de APIs:** Criação e manutenção de rotas RESTful otimizadas utilizando **FastAPI**, garantindo baixo tempo de resposta.
* **Validação e Modelagem:** Implementação de schemas rígidos para validação de dados de entrada e saída com **Pydantic**, mitigando erros em produção e garantindo a integridade do banco de dados.
* **Persistência:** Modelagem do banco de dados relacional e mapeamento objeto-relacional (ORM) com **SQLAlchemy**, garantindo consultas eficientes e transações seguras no banco de dados.

### 🌐 2. Integração Frontend Web & Fluxo de Usuários (Callbacks)
Recentemente, liderei a frente de desenvolvimento web com foco em growth e experiência do usuário (UX):
* **Tratamento de Callbacks & Redirecionamento:** Arquitetura do sistema web responsável por capturar dados externos, processar callbacks de forma segura e redirecionar os usuários de maneira inteligente para o aplicativo (Deep Linking / Web-to-App).
* **Performance:** Otimização da interface web para garantir carregamento instantâneo, vital para manter a taxa de conversão dos usuários que chegam via links externos.

---

## ⚙️ Stack Tecnológica Utilizada
* **Backend:** Python / FastAPI / Pydantic / SQLAlchemy
* **Frontend Web:** React.js / Next.js / TypeScript / Tailwind CSS
* **Banco de Dados & Infra:** PostgreSQL / Docker

---

## 💡 Desafios Solucionados
* **Desafio:** Garantir que o usuário vindo de campanhas externas ou links de indicação fosse redirecionado para o lugar correto dentro do app sem fricção.
* **Solução:** Implementação de uma camada leve de tratamento de rotas no front-end web, que valida o estado do callback e dispara o deep link correspondente, melhorando a experiência do usuário final.
