---
type: PageLayout
title: Certificações
colors: colors-a
backgroundImage:
  type: BackgroundImage
  url: /images/bg4.jpg
  backgroundSize: cover
  backgroundPosition: center
  backgroundRepeat: no-repeat
  opacity: 75

sections:
  - elementId: hero-certificacoes
    type: HeroSection
    colors: colors-f
    backgroundSize: full
    title: 'O Meu Caminho de Aprendizado'
    subtitle: 'Certificações e Cursos Complementares'
    text: >-
      A tecnologia exige curiosidade e atualização constante.<br><br>
      Aqui estão os marcos do meu desenvolvimento profissional, evidenciando o
      compromisso com novas habilidades e tendências do mercado de TI,
      desde o desenvolvimento até a liderança.
    media:
      type: ImageBlock
      url: /images/mycarrer.png
      altText: Foto de Matheus Souza Benini
    styles:
      self:
        height: auto
        width: wide
        padding:
          - pt-4
          - pb-4
          - pl-4
          - pr-4
        titleAlign: left
        textAlign: justify
        justifyContent: flex-start

  # 2. Seção de Lista de Certificados
  - elementId: lista-certificados
    type: FeaturedItemsSection
    title: 'Certificados Recentes e Relevantes'
    #colors: colors-a # MUDANÇA: Garante um fundo claro para a seção (cor da página)
    columns: 2
    spacingX: 60
    spacingY: 40
    styles:
      self:
        width: wide
        padding:
          - pt-8
          - pb-8
          - pl-4
          - pr-4
      subtitle:
        textAlign: center

    items:
      # --- CERTIFICADO 1: IMERSÃO IA ALURA/GOOGLE ---
      - type: FeaturedItem
        title: 'Imersão IA - 2ª Edição'
        subtitle: 'Alura e Google'
        # colors: colors-a REMOVIDO: A classe 'cert-card' define a cor do item.
        text: 'Finalização de 5 aulas focadas em conceitos e aplicações práticas de IA, com carga horária estimada em 6 horas.'
        actions:
          - type: Link
            label: 'Ver Certificado'
            url: '/images/IMERSÃO IA - ALURA & GOOGLE.jpeg'
            target: '_blank'
            styles:
              self: {}
        styles:
          self:
            textAlign: left
            class: 'cert-card' # CLASSE DE ESTILO DO CARD

      # --- CERTIFICADO 2: CLOUD DEVOPS ---
      - type: FeaturedItem
        title: 'IMERSÃO CLOUD DEVOPS'
        subtitle: 'Alura'
        text: 'Integrar e automatizar os processos entre o Desenvolvimento(Dev) e a Operações(Ops). com carga horária estimada em 2 horas.'
        actions:
          - type: Link
            label: 'Ver Certificado'
            url: '/images/devops.jpg'
            target: '_blank'
            styles:
              self: {}
        styles:
          self:
            textAlign: left
            class: 'cert-card' # CLASSE DE ESTILO DO CARD

      # --- CERTIFICADO 3: SITE HTML/CSS/JS ---
      - type: FeaturedItem
        title: 'DEV Site - (HTML, CSS e JS)'
        subtitle: 'Fundação Bradesco - Escola Virtual'
        text: 'Conclusão do curso prático de desenvolvimento web front-end básico, com carga horária de 2 horas.'
        actions:
          - type: Link
            label: 'Ver Certificado'
            url: '/images/SITE EM HTML, CSS E JAVASCRIPT.jpeg'
            target: '_blank'
            styles:
              self:
                class: 'cert-button'
        styles:
          self:
            textAlign: left
            class: 'cert-card'

      # --- CERTIFICADO 4: GESTÃO DE PROJETOS ---
      - type: FeaturedItem
        title: 'Gestão de Projetos'
        subtitle: 'Fundação Bradesco - Escola Virtual'
        text: 'Curso introdutório aos conceitos de Gestão de Projetos, planejamento e execução, com carga horária de 10 horas.'
        actions:
          - type: Link
            label: 'Ver Certificado'
            url: '/images/GESTÃO DE PROJETOS.jpeg'
            target: '_blank'
            styles:
              self:
                class: 'cert-button'
        styles:
          self:
            textAlign: left
            class: 'cert-card'

      # --- CERTIFICADO 5: EXCEL NA PRÁTICA ---
      - type: FeaturedItem
        title: 'Excel na Prática'
        subtitle: 'Fundação Bradesco - Escola Virtual'
        text: 'Treinamento focado em funcionalidades práticas do Excel para otimização de tarefas e análise de dados, com 16 horas.'
        actions:
          - type: Link
            label: 'Ver Certificado'
            url: '/images/EXCEL NA PRÁTICA.jpeg'
            target: '_blank'
            styles:
              self:
                class: 'cert-button'
        styles:
          self:
            textAlign: left
            class: 'cert-card'

      # --- CERTIFICADO 6: APLICAÇÕES MOBILE ---
      - type: FeaturedItem
        title: 'App Mobile - Android Studio'
        subtitle: 'Fundação Bradesco - Escola Virtual'
        text: 'Curso focado em desenvolvimento de aplicativos Android, abordando o ambiente do Android Studio e conceitos essenciais, com 15 horas.'
        actions:
          - type: Link
            label: 'Ver Certificado'
            url: '/images/APLICAÇÕES MOBILE COM ANDROID STUDIO.jpeg'
            target: '_blank'
            styles:
              self:
                class: 'cert-button'
        styles:
          self:
            textAlign: left
            class: 'cert-card'

      # --- CERTIFICADO 7: LIDERANÇA (HABITUDES) ---
      - type: FeaturedItem
        title: 'Habitudes - Autoliderança'
        subtitle: 'Growing Leaders e Universidade da Família'
        text: 'Foco em desenvolvimento de liderança, hábitos e atitudes essenciais para autogestão e crescimento pessoal/profissional.'
        actions:
          - type: Link
            label: 'Ver Certificado'
            url: '/images/HABITUDES - A ARTE DA AUTOLIDERANÇA.jpeg'
            target: '_blank'
            styles:
              self:
                class: 'cert-button'
        styles:
          self:
            textAlign: left
            class: 'cert-card'

      # --- CERTIFICADO 8: FORMAÇÃO DE LÍDERES ---
      - type: FeaturedItem
        title: 'Formação de Líderes'
        subtitle: 'Escola de Líderes - Terceira Igreja'
        text: 'Curso de 28 horas focado em princípios de liderança, comunicação e gestão de equipes.'
        actions:
          - type: Link
            label: 'Ver Certificado'
            url: '/images/FORMAÇÃO DE LÍDERES.jpeg'
            target: '_blank'
            styles:
              self:
                class: 'cert-button'
        styles:
          self:
            textAlign: left
            class: 'cert-card'
---
