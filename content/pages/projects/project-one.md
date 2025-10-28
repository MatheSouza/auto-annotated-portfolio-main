---
type: ProjectLayout
title: Sistema PDV Frutaria Atlanta Logus (Python)
colors: colors-a
backgroundImage:
  type: BackgroundImage
  url: /images/bg1.jpg
  backgroundSize: cover
  backgroundPosition: center
  backgroundRepeat: no-repeat
  opacity: 75
date: '2025-10-27'
client: Varejo de Hortifruti
description: |-
  Sistema de Ponto de Venda (PDV) completo e robusto desenvolvido em Python e Tkinter. O projeto solucionou desafios complexos como integração de hardware (balança serial e leitores de código de barras), gerenciamento de inventário e emissão de relatórios, tudo empacotado para distribuição autônoma no Windows.
featuredImage:
  type: ImageBlock
  url: /images/Frutaria_thumb.png
  altText: Tela de Login do sistema.
media:
  type: ImageBlock
  url: /images/tela_caixa_itens.jpg
  altText: Tela principal do Caixa com itens e total.
---

## Visão Geral do Projeto

Este projeto consiste em um **sistema de caixa (PDV)** desenvolvido sob medida para varejos de hortifruti, com foco em simplicidade operacional e eficiência.  
O objetivo principal foi criar uma solução de **baixo custo**, **autônoma** e **de fácil manutenção**, utilizando o framework **Tkinter** para a interface gráfica e o banco de dados **SQLite3** para armazenamento local.

Durante o desenvolvimento, foram superados diversos desafios de integração entre hardware e software, resultando em uma aplicação _standalone_ para Windows, totalmente funcional em ambiente de produção.

---

## Principais Desafios Técnicos Abordados

1. **Integração de Balança Serial (RS-232):**  
   Implementação de comunicação assíncrona por meio da biblioteca **`pyserial`**, possibilitando a leitura automática do peso em tempo real. Essa integração foi essencial para a venda de produtos a granel, como frutas e legumes.

2. **Lógica de Vendas Rápida (Leitor de Código de Barras):**  
   Desenvolvimento de uma lógica unificada de entrada de dados capaz de distinguir buscas por **Nome/SKU** da leitura direta de **Código de Barras**, otimizando o fluxo de operação e reduzindo o tempo de atendimento.

3. **Arquitetura Modular:**  
   Estruturação do código em módulos independentes:
   - `interface_widgets.py` – componentes da interface gráfica;
   - `gui3.py` – lógica principal da aplicação;
   - `utils.py` – funções auxiliares e de suporte;
   - `database.py` – gerenciamento e persistência de dados.  
     Essa abordagem garante manutenibilidade, escalabilidade e facilidade de depuração.

4. **Empacotamento e Distribuição:**  
   Utilização do **PyInstaller** para criação de um executável Windows (`--onedir`), resolvendo dependências complexas (_hidden imports_ como `win32print`, `serial`, `PIL`) e garantindo a inclusão de todos os recursos estáticos (imagens, ícones, etc.).

---

## Funcionalidades Principais

### Módulo de Caixa

A interface de caixa foi projetada para oferecer **agilidade e praticidade**, permitindo a inserção de produtos tanto por **busca (nome/SKU)** quanto por **leitura de código de barras**.  
Há suporte nativo para unidades de medida em **quilogramas** e **unidades**.

| Imagem                                                            | Descrição                                                                             |
| :---------------------------------------------------------------- | :------------------------------------------------------------------------------------ |
| **`tela_caixa_itens.jpg`**                                        | Tela de Caixa em operação, mostrando múltiplos itens adicionados.                     |
| **`Add_item_caixa_SKU.jpg`**                                      | Demonstração da busca e adição de um item por SKU ou nome, com entrada de quantidade. |
| **`Imagem do WhatsApp de 2025-10-03 à(s) 15.56.56_92015a6b.jpg`** | Exemplo de cupom fiscal gerado pelo sistema.                                          |

---

### Módulo de Gestão e Relatórios

O módulo de gerência centraliza as ferramentas de controle e administração do varejo, oferecendo funcionalidades de cadastro, monitoramento e análise de desempenho.

| Imagem                          | Descrição                                                                      |
| :------------------------------ | :----------------------------------------------------------------------------- |
| **`Lista_de_produtos.jpg`**     | Lista de produtos cadastrados, incluindo SKU, preço e código de barras.        |
| **`Cadastrar_produtos.jpg`**    | Tela de cadastro de novos produtos, com campos de estoque e unidade de medida. |
| **`Lista_de_funcionarios.jpg`** | Painel de gerenciamento de funcionários, cargos e permissões de acesso.        |
| **`Lista_de_vendas.jpg`**       | Relatório de vendas diárias, com detalhamento de transações individuais.       |

---

## Outras Funcionalidades

- **Gestão de Estoque e Produtos:** cadastro e atualização de itens com controle de quantidade e valor.
- **Gestão de Pessoal:** controle de usuários e permissões por cargo (Caixa e Gerente).
- **Controle de Caixa:** abertura e fechamento de turno, com registro de valores iniciais e finais.
- **Relatórios e Impressão:** integração nativa com impressoras via **`win32print`** e geração de relatórios completos.

> “O maior valor do projeto está na forma como ele conecta hardware (a balança) e software (a interface do caixa) de maneira transparente, eliminando a digitação manual de peso e reduzindo erros operacionais.”

---

## Detalhes de Implementação

A aplicação adota um modelo arquitetural baseado no padrão **MVC simplificado**, onde a classe principal `FrutariaApp` atua como _Controller_, separando as lógicas de apresentação e controle de interface (_Views_).

Entre as melhorias implementadas, destacam-se:

- **Centralização dinâmica de janelas** (`tk.Toplevel`);
- **Eliminação do efeito de “flash”** em janelas com `withdraw()` e `deiconify()`;
- **Persistência local confiável** com **SQLite3**, garantindo operação offline.

---

## Tecnologias Utilizadas

- **Linguagem:** Python
- **Interface Gráfica:** Tkinter / `ttk`
- **Banco de Dados:** SQLite3
- **Comunicação Serial:** `pyserial`
- **Manipulação de Imagens:** Pillow (`PIL`)
- **Impressão:** `win32api`, `win32print`
- **Empacotamento:** PyInstaller

---

## Resultado Final

O sistema PDV Frutaria é uma aplicação **eficiente, intuitiva e totalmente autônoma**, projetada para atender às demandas de pequenos e médios varejistas do setor hortifruti.  
Seu desempenho, robustez e facilidade de operação permitem a utilização imediata em ambientes de produção, sem a necessidade de infraestrutura complexa ou dependência de serviços externos.
