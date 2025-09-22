# 🛡️ API de Análise de Ameaças com FastAPI, Python e Azure OpenAI

## 📌 Introdução

Este projeto foi desenvolvido como parte de um desafio da **DIO (Digital Innovation One)**.
O objetivo foi aprender a construir e documentar uma **API** utilizando **Python**, **FastAPI** e **Azure OpenAI**, aplicando conceitos de **Prompt Engineering** e da metodologia **STRIDE** para análise de ameaças em arquiteturas de software.

O desafio me ajudou a consolidar conhecimentos em:

* Criação de APIs modernas com **FastAPI**.
* Integração com **Azure OpenAI** para processamento inteligente de dados.
* Documentação de projetos técnicos no **GitHub**.
* Organização de estudos e exemplos de código para portfólio.

---

## 🎯 Objetivo do Projeto

A API recebe como **entrada uma imagem contendo o desenho de arquitetura de uma aplicação** e retorna uma **análise automática de ameaças** baseada na metodologia STRIDE:

* **S**poofing (falsificação de identidade)
* **T**ampering (alteração de dados)
* **R**epudiation (negação de ações)
* **I**nformation Disclosure (exposição de informações)
* **D**enial of Service (negação de serviço)
* **E**levation of Privilege (elevação de privilégios)

---

## 🧑‍💻 Tecnologias Utilizadas

* **Python 3.10+**
* **FastAPI** → para criação da API REST.
* **Uvicorn** → servidor de aplicação para rodar a API.
* **Azure OpenAI** → processamento da imagem e análise com LLMs.
* **Pydantic** → validação de dados.
* **Git/GitHub** → versionamento e documentação do projeto.

---

## 📂 Estrutura do Projeto

```
📦 stride-threat-analysis
 ┣ 📂 app
 ┃ ┣ 📜 main.py           # Arquivo principal da API
 ┃ ┣ 📜 models.py         # Definições de dados (Pydantic)
 ┃ ┣ 📜 stride_analysis.py # Função de análise via Azure OpenAI
 ┣ 📂 images              # Capturas de tela e exemplos
 ┣ 📜 requirements.txt    # Dependências do projeto
 ┣ 📜 README.md           # Documentação
```
---

## 📚 Recursos Úteis

* [FastAPI Docs](https://fastapi.tiangolo.com/)
* [Azure OpenAI Docs](https://learn.microsoft.com/azure/ai-services/openai/)
* [Metodologia STRIDE - Microsoft](https://learn.microsoft.com/security/engineering/threat-modeling-tool-threats)
* [GitHub Markdown Guide](https://guides.github.com/features/mastering-markdown/)

---

## 🚀 Próximos Passos

* Melhorar o processamento de imagens de arquitetura.
* Integrar banco de dados para armazenar análises anteriores.
* Criar frontend simples para interação com a API.

---

## 📌 Conclusão

Este projeto faz parte da minha jornada como aluno e le demonstra como é possível aplicar conceitos de **seegurança da informação (STRIDE)** junto com ferramentas modernas como **FastAPI** e **Azure OpenAI**.
