Welcome to the documentation-template wiki!


`mixin advertiseYourCompanyFeatures(obj)
  section(class="#{obj.className}")
    div(class="#{obj.className}--wrapper")
      h3(class="#{obj.className}--title")= obj.title
      p(class="#{obj.className}--description")= obj.description

      div(class="#{obj.className}--features")
        ul(class="#{obj.className}--features-items", data-js="js__facts-slider")
          each item in obj.features
            li(class="#{obj.className}--features-item")
              div(class="#{obj.className}--feature-#{item.iconClass}") !{item.label}`