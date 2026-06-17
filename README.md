# 🏖️ Guia Guarapari — Chatbot Turístico

Chatbot inteligente de turismo para a cidade de **Guarapari (ES)**, capaz de responder dúvidas e recomendar pontos turísticos, praias, restaurantes e serviços com base em dados reais da região.

> Projeto desenvolvido como Trabalho de Conclusão de Curso (TCC) do curso de Ciência da Computação da **UVV – Universidade de Vila Velha**.

> ⚠️ **Sobre o código:** este repositório é uma vitrine do projeto. O código-fonte é mantido privado, pois o projeto está em desenvolvimento como produto.

---

## 💡 Sobre o projeto

O Guia Guarapari funciona como um assistente virtual de turismo: o usuário conversa em linguagem natural e o chatbot entende a intenção da pergunta, consulta uma base de dados estruturada da cidade e devolve respostas personalizadas com recomendações relevantes.

A proposta é facilitar a experiência de turistas e visitantes, centralizando informações sobre a cidade em uma conversa simples e direta.

---

## 🛠️ Tecnologias e técnicas utilizadas

**Backend**
- **Python** com **Flask** — API e lógica do chatbot
- **Máquina de estados finitos (FSM)** de seis estados para controlar o fluxo da conversa
- **Detecção de intenção** para interpretar as perguntas do usuário

**Inteligência Artificial**
- Integração com **modelo de linguagem (LLM)** via API — **Groq + Llama 3.1 8B Instant**

**Banco de dados**
- **PostgreSQL** — modelagem e armazenamento dos dados da cidade
- Consultas **SQL** com **JOINs**, filtros por região e paginação
- **ETL** com a **API Overpass (OpenStreetMap)** para coleta e tratamento de dados geográficos

**Frontend**
- **HTML, CSS e JavaScript** (vanilla)

---

## 🧩 Principais funcionalidades

- Conversa em linguagem natural sobre turismo em Guarapari
- Recomendação de pontos turísticos, praias e serviços
- Busca de informações filtradas por região
- Paginação de resultados para grandes volumes de dados
- Respostas geradas com apoio de IA

---

## 📸 Demonstração

> _Capturas de tela do chatbot em funcionamento serão adicionadas em breve._



---

## ⚙️ Como funciona (arquitetura)

```
Usuário → Frontend (HTML/CSS/JS)
            ↓
        API Flask (Python)
            ↓
   Detecção de intenção + FSM
            ↓
   ┌─────────────┴─────────────┐
   ↓                           ↓
PostgreSQL                LLM (Groq + Llama)
(dados da cidade)         (geração de resposta)
```

O projeto roda em ambiente local. Os dados geográficos foram coletados e tratados via ETL a partir da API Overpass e estruturados em um banco PostgreSQL.

---

## 👩‍💻 Autoria

Projeto desenvolvido por:
- **Sthefany Sobrinho** — [LinkedIn](https://www.linkedin.com/in/sthefany-sobrinho/) · [GitHub](https://github.com/sthefanysfa)
- **Michela** — parceira de TCC

Universidade de Vila Velha (UVV) · Ciência da Computação · 2026
