# JD-Oficina
Sistema voltado a autimatizar oficinas mecânicas de motos e veiculos[Readme JD-OficinaPro.txt](https://github.com/user-attachments/files/35591847/Readme.JD-OficinaPro.txt)
[Readme JD-OficinaPro.md](https://github.com/user-attachments/files/35591778/Readme.JD-OficinaPro.md)

# 🔧 JD OficinaPro — Sistema de Gestão para Oficinas Mecânicas

O **JD OficinaPro** é um sistema completo de gestão desenvolvido para oficinas mecânicas e centros automotivos, focado em agilizar o atendimento no balcão, organizar ordens de serviço (OS), controlar o estoque com importação de XML de NF-e e facilitar a comunicação direta com o cliente via WhatsApp[cite: 1, 5, 7, 9].

---

## ✨ Principais Funcionalidades

* **📊 Painel Gerencial (Visão Geral da Oficina)**
  * Acompanhamento em tempo real de veículos no pátio, faturamento recebido no dia, contas a receber e alertas de peças em estoque crítico.
  * Listagem rápida das Ordens de Serviço em andamento com acesso direto para gerenciamento.

* **🚗 Entrada de Veículos & Balcão Rápido**
  * Abertura ágil de OS para veículos já cadastrados (com filtro rápido por placa ou nome do proprietário) ou cadastro integrado de **Novo Cliente + Veículo** na mesma tela.
  * Registro de defeito relatado/solicitação do cliente e pré-orçamento estimado.

* **📋 Gestão Completa de Ordens de Serviço (OS)**
  * Controle de fluxo por status: *Em Orçamento*, *Em Execução*, *Pronto Entrega* e *Entregue*.
  * Adição de serviços/mão de obra (com tempo estimado e valor) e peças/produtos com **baixa automática no estoque**.
  * Controle financeiro dentro da OS: registro de sinais/adiantamentos (PIX, cartão, dinheiro), cálculo automático de saldo a receber e aprovação digital do orçamento pelo cliente.
  * **Atalhos de Comunicação e Documentos:**
    * Envio de orçamento e aviso de veículo pronto via **WhatsApp**;
    * Solicitação de avaliação ao cliente;
    * Impressão/geração de PDF da OS, emissão de recibo e integração para **NF-e / NFS-e**.

* **📦 Movimentação de Estoque & Importação de NF-e**
  * **Importação de XML de Nota Fiscal (NF-e)** para entrada automatizada de peças e atualização de estoque.
  * Lançamento de entrada manual com número de nota/observação.
  * Histórico completo de movimentações rastreando entradas e saídas vinculadas a cada OS.

* **👥 Cadastros Centralizados**
  * Gestão de Clientes (CPF/CNPJ, WhatsApp, e-mail, endereço), Veículos (Carros/Motos, placa, marca, modelo, ano), Produtos/Peças e Serviços/Mão de Obra[cite: 1, 2, 4, 5, 7, 8, 9, 10].

---

## 🛠️ Tecnologias Utilizadas

* **Back-end:** Python & Flask
* **Banco de Dados:** SQLite (configurado em modo WAL para alta integridade e desempenho local)
* **Front-end:** HTML5, CSS3, Bootstrap & JavaScript
* **Empacotamento:** Aplicação desktop local com suporte a instalador Windows e controle de licenciamento

---

## 🚀 Como Executar o Projeto (Ambiente de Desenvolvimento)

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/seu-usuario/jd-oficinapro.git](https://github.com/seu-usuario/jd-oficinapro.git)
   cd jd-oficinapro
