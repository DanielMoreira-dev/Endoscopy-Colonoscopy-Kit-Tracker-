# Controle de Caixas EDA / Colonoscopia

> [Read in English](README.md)

Aplicação web desenvolvida para apoiar a montagem diária, o controle de lacres, o fluxo de consumo/reposição de medicamentos e a passagem de plantão de **25 caixas padronizadas (01 a 25)** de Endoscopia Digestiva Alta (EDA) e Colonoscopia.

> **Acesso ao sistema:** [https://danielmoreira-dev.github.io/Endoscopy-Colonoscopy-Kit-Tracker-/](https://danielmoreira-dev.github.io/Endoscopy-Colonoscopy-Kit-Tracker-/)

---

## 🎯 Origem e Problema Operacional

Este projeto surgiu diretamente de uma necessidade real que eu e outros farmacêuticos enfrentamos todos os dias como parte da nossa rotina de trabalho. Quando precisamos montar e conferir essas caixas no dia a dia, faltava uma rastreabilidade clara e um histórico confiável do que acontecia em cada uma — como trocas de lacre, consumo de itens e pendências de reposição.

Em rotinas que envolvem medicamentos controlados (Portaria 344) e medicações gerais entre turnos e postos de trabalho, anotações soltas ou controles manuais dificultam o acompanhamento completo. A aplicação organiza esse fluxo em uma interface prática, exige o registro de lacres e a confirmação de reposição antes de marcar a caixa como pronta, mantém um histórico consultável para passagem de plantão e gera fichas de débito em A4 com código de barras.

---

## ⚙️ Principais Funcionalidades

* **Painel das 25 Caixas (`01` a `25`):** Visualização rápida do status de cada caixa (**Pronta** ou **Com Pendências**), lacres anteriores e atuais (amarelo e vermelho), último registro, filtros por status e busca instantânea.
* **Consumo / Reposição:** Controle de medicamentos controlados (Portaria 344) e medicações gerais com quantidades padrão, resumo dos itens utilizados e bloqueio do status **Pronta** enquanto houver consumo sem reposição confirmada.
* **Troca de Lacre / Conferência Mensal:** Modo específico para caixas abertas sem consumo de medicação (como conferência de validade, rompimento acidental ou inspeção), com registro do motivo e atualização dos lacres de fechamento.
* **Validação de Lacres:** Exige o preenchimento dos novos lacres de fechamento antes de salvar.
* **Histórico e Passagem de Plantão:** Registro filtrável por período, caixa, tipo de movimentação e busca por palavra-chave, exibindo data/hora, responsável, lacres e medicamentos utilizados.
* **Resiliência e Sincronização:** Armazenamento local no navegador (`localStorage`), sincronização com Planilhas Google via Google Apps Script, aviso de **Pendente de envio** em caso de falha de conexão e botão para reenviar pendências.
* **Exportação CSV e Impressão A4:** Exportação do histórico de consumo para **CSV** (compatível com Excel) e impressão de **Ficha de Débito A4** (ficha em branco para caixa lacrada ou cópia de conferência com códigos de barras Code 128).
* **Modo Criador:** Controles protegidos por chave para backup/restauração em JSON e limpeza do histórico local com dupla confirmação.

---

## 🛠️ Tecnologias Utilizadas

* **Frontend:** HTML5, JavaScript (Vanilla) e Tailwind CSS
* **Códigos de barras:** JsBarcode (Code 128)
* **Sincronização:** Google Apps Script e Planilhas Google
* **Hospedagem:** GitHub Pages

---

## 🔒 Privacidade e Escopo

Este repositório contém **apenas o código-fonte da aplicação web**. Nenhum dado de pacientes, informações clínicas, nomes de instituições ou registros operacionais ficam salvos no GitHub. A sincronização remota utiliza um endpoint configurado no aplicativo, devendo a planilha utilizada permanecer restrita às pessoas autorizadas.

---

## 📌 Autor

Desenvolvido por **Daniel Jardim Moreira** — Farmacêutico Hospitalar e Engenheiro de Software.
