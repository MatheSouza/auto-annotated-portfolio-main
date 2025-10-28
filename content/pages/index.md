---
type: PageLayout
title: 'Início'
colors: colors-a
backgroundImage:
  type: BackgroundImage
  url: /images/bg1.jpg
  backgroundSize: cover
  backgroundPosition: center
  backgroundRepeat: no-repeat
  opacity: 80

sections:
  - elementId: hero
    type: HeroSection
    colors: colors-f
    backgroundSize: full
    title: 'Matheus Souza'
    subtitle: 'Desenvolvedor & Prestador de Serviços de TI'
    text: >+
      Sou **profissional de Tecnologia da Informação**, atuando com **desenvolvimento de sistemas, manutenção e suporte técnico remoto**.  
      Busco transformar ideias em soluções digitais que **simplificam processos** e **otimizam o dia a dia** de pessoas e empresas.  
      <br><br>
      **curiosidade, aprendizado constante e paixão por tecnologia** são as chaves para entregar resultados de qualidade.**
      <br><br>
      🚀 *Tecnologia é mais do que código — é sobre criar experiências que fazem sentido.*
      <br><br>
    media:
      type: ImageBlock
      url: /images/home-thumb4.jpg
      altText: Foto de Matheus Souza Benini
    styles:
      self:
        height: auto
        width: wide
        padding:
          - pt-8
          - pb-8
          - pl-4
          - pr-4
        titleAlign: left
        textAlign: justify
        justifyContent: flex-start

  - elementId: about
    type: TextSection
    colors: colors-f
    title: 'Sobre Mim'
    text: >+
      Trabalho de forma **independente (home office)** oferecendo soluções completas em TI.  
      Acredito que **curiosidade, aprendizado constante e paixão por tecnologia** são as chaves para entregar resultados de qualidade.  
      <br><br>
      Já desenvolvi **aplicativos administrativos**, **sistemas personalizados** e **sites modernos**, sempre com foco em **eficiência e design funcional**.
    styles:
      self:
        height: auto
        width: wide
        padding:
          - pt-8
          - pb-8
          - pl-4
          - pr-4
        titleAlign: left
        textAlign: justify

  - elementId: services
    type: FeaturedItemsSection
    colors: colors-f
    title: 'Serviços Oferecidos'
    subtitle: 'Soluções completas e sob medida para o seu negócio'
    items:
      - type: FeaturedItem
        title: '💻 Software e manutenção'
        text: 'Instalação, atualização e suporte em sistemas, aplicativos e plataformas administrativas.'
      - type: FeaturedItem
        title: '🌐 Criação e edição de sites'
        text: 'Desenvolvimento de sites modernos, responsivos e otimizados para SEO.'
      - type: FeaturedItem
        title: '🔧 Configuração de domínios e hospedagem'
        text: 'Conexão de domínios, gerenciamento de DNS e e-mails profissionais.'
      - type: FeaturedItem
        title: '⚙️ Programação e automação'
        text: 'Criação de sistemas sob medida e automações para otimizar processos.'
      - type: FeaturedItem
        title: '🖥️ Suporte e manutenção técnica'
        text: 'Atendimento remoto e manutenção preventiva em computadores e redes.'
    columns: 2
    spacingX: 80
    spacingY: 40
    styles:
      self:
        height: auto
        width: wide
        padding:
          - pt-8
          - pb-8
          - pl-4
          - pr-4
        titleAlign: left
        textAlign: justify

  - elementId: portfolio
    type: FeaturedItemsSection
    colors: colors-f
    title: 'Projetos Recentes 🚧'
    subtitle: 'Alguns dos trabalhos que refletem meu estilo e aprendizado'
    items:
      - type: FeaturedItem
        title: '📱 CHURCH APP (Flutter)'
        text: 'Aplicativo administrativo para igrejas, com gestão de membros, eventos e finanças.'
        url: '/posts/post-six'
      - type: FeaturedItem
        title: '🌎 Sites e Painéis de Controle'
        text: 'Criação de interfaces modernas para web, com foco em usabilidade e performance.'
        url: '/blog'
      - type: FeaturedItem
        title: '🧠 Projetos Educacionais'
        text: 'Aplicações voltadas ao ensino e à gestão acadêmica, com foco em automação e design intuitivo.'
    columns: 3
    spacingX: 60
    spacingY: 40
    styles:
      self:
        height: auto
        width: wide
        padding:
          - pt-24
          - pb-24
          - pl-4
          - pr-4
        titleAlign: left
        textAlign: justify

  - elementId: experience
    type: FeaturedItemsSection
    title: 'Formação e Experiência 🎓'
    colors: colors-f
    items:
      - type: FeaturedItem
        subtitle: 'Formação Acadêmica'
        text: >-
          🎓 **Ensino Superior em Tecnologia da Informação - Completo**<br> 
          Foco em redes, manutenção e programação de sistemas.  
          <br><br>
          🎓 **Ensino Superior em Engenharia de Software - Cursando**  
          <br><br>
          📘 **Cursos complementares:**<br> 
          - Desenvolvimento Web (HTML, CSS, JS)<br>  
          - Python para automação e backend<br>
          - Administração e manutenção de redes locais<br>
        styles:
          self:
            titleAlign: left
        textAlign: justify

      - type: FeaturedItem
        subtitle: 'Experiência Profissional'
        text: >-
          💼 **Prestador de Serviços de TI (Home Office)**  
          Atuação em suporte, manutenção e gestão de sistemas acadêmicos para instituições de ensino.  
          Responsável por cadastros, manutenção de dados, questionários e integração de disciplinas.
        styles:
          self:
            titleAlign: left
            textAlign: justify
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

  - elementId: contact
    type: ContactSection
    colors: colors-f
    title: 'Entre em Contato 📞'
    text: >-
      Vamos conversar sobre seu projeto, site ou necessidade técnica.  
      <br><br>
      📱 WhatsApp: [41 99637-0717](https://wa.me/5541996370717)  
      📧 E-mail: [mf38092@gmail.com](mailto:mf38092@gmail.com)  
      🔗 LinkedIn: [Acesse meu perfil](https://www.linkedin.com/in/matheus-souza-benini-997326268)
    form:
      type: FormBlock
      elementId: contact-form
      fields:
        - name: name
          label: 'Nome'
          hideLabel: true
          placeholder: 'Nome completo'
          isRequired: true
          width: full
          type: TextFormControl
        - name: email
          label: 'Email'
          hideLabel: true
          placeholder: 'Email'
          isRequired: true
          width: full
          type: EmailFormControl
        - name: message
          label: 'Mensagem'
          hideLabel: true
          placeholder: 'Escreva sua mensagem aqui...'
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
        padding:
          - pt-24
          - pb-24
          - pl-4
          - pr-4
        textAlign: left
---
