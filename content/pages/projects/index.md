---
type: ProjectFeedLayout
title: Projetos
colors: colors-a
backgroundImage:
  type: BackgroundImage
  url: /images/bg1.jpg
  backgroundSize: cover
  backgroundPosition: center
  backgroundRepeat: no-repeat
  opacity: 75
projectFeed:
  type: ProjectFeedSection
  colors: colors-f
  showDate: false
  showDescription: true
  showReadMoreLink: true
  showFeaturedImage: true
  variant: variant-a
  styles:
    self:
      width: narrow
      padding:
        - pt-0
        - pl-4
        - pr-4
        - pb-12
  projects:
    - type: ProjectLayout
      title: Sistema PDV Frutaria (Python/Tkinter)
      date: '2025-10-27'
      client: Varejo de Hortifruti
      description: >-
        Sistema de Ponto de Venda completo desenvolvido em Python e Tkinter, com integração de balança serial, controle de estoque e relatórios. Projeto empacotado para execução autônoma no Windows.
      featuredImage:
        type: ImageBlock
        url: /images/Frutaria_thumb.png
        altText: Tela de login do sistema PDV Frutaria.

    - type: ProjectLayout
      title: Lista de Compras Inteligente (Flutter)
      date: '2025-10-27'
      client: Projeto Pessoal
      description: >-
        Aplicativo Flutter para Android e iOS que gerencia listas de compras com persistência de dados, cálculo automático de total e interface otimizada. Inclui temas customizados e ícones personalizados.
      featuredImage:
        type: ImageBlock
        url: /images/Listy_thumb.png
        altText: Tela principal do app Lista de Compras Inteligente.

    - type: ProjectLayout
      title: E-commerce de Pós-Graduação (Cursos Livres)
      date: '2025-10-27'
      client: Instituição de Ensino Superior
      description: >-
        Plataforma de e-commerce educacional desenvolvida em WordPress e WooCommerce para venda de cursos de pós-graduação. Estrutura organizada por área de conhecimento e design voltado à conversão.
      featuredImage:
        type: ImageBlock
        url: /images/Uniensino_thumb.png
        altText: Tela inicial do e-commerce de cursos de pós-graduação.

    - type: ProjectLayout
      title: Aplicativo de Gestão de Igreja - Tela Inicial
      date: '2025-10-27'
      client: Projeto Pessoal
      description: >-
        Aplicativo de gestão de igreja, desenvolvido em Flutter. Interface moderna e intuitiva com botões de navegação e acesso rápido às principais funções administrativas.
      featuredImage:
        type: ImageBlock
        url: /images/church_thumb.png
        altText: Tela inicial do aplicativo de gestão de igreja.

topSections:
  - type: HeroSection
    title: Projetos
    subtitle: 'Aplicações práticas em Python, Flutter e Web — desenvolvidas com foco em eficiência, integração e usabilidade.'
    actions: []
    colors: colors-f
    backgroundSize: full
    elementId: ''
    styles:
      self:
        height: auto
        width: narrow
        padding:
          - pt-16
          - pb-16
          - pl-4
          - pr-4
        flexDirection: row
        textAlign: left

bottomSections:
  - type: ContactSection
    backgroundSize: full
    title: 'Entre em contato 💬'
    colors: colors-f
    form:
      type: FormBlock
      elementId: sign-up-form
      fields:
        - name: firstName
          label: Nome
          hideLabel: true
          placeholder: Nome
          isRequired: true
          width: 1/2
          type: TextFormControl
        - name: lastName
          label: Sobrenome
          hideLabel: true
          placeholder: Sobrenome
          isRequired: false
          width: 1/2
          type: TextFormControl
        - name: email
          label: E-mail
          hideLabel: true
          placeholder: E-mail
          isRequired: true
          width: full
          type: EmailFormControl
        - name: message
          label: Mensagem
          hideLabel: true
          placeholder: Conte sobre o seu projeto
          isRequired: true
          width: full
          type: TextareaFormControl
      submitLabel: 'Enviar 🚀'
      styles:
        self:
          textAlign: center
    styles:
      self:
        height: auto
        width: narrow
        margin:
          - mt-0
          - mb-0
          - ml-4
          - mr-4
        padding:
          - pt-24
          - pb-24
          - pr-4
          - pl-4
        flexDirection: row
        textAlign: left
---
