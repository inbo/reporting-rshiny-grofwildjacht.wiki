# Calculated values
* `{wildsoort}`: The selected species. 
* `{wildsoorten}`: The plural of the selected species.
* `{type}`: The selected type. 
* `{regio-schaal}`: The selected region-scale (ea province).
* `{isRee}` & `{!isRee}`: Whether the selected species is Roedeer 
* `{{maxDate}}`: The `max()` of the most relevant data used on a page. This is hardcoded in the category functions (example, see: [app_category_verspreiding.R](https://github.com/inbo/reporting-rshiny-grofwildjacht/blob/a37609d370d236468de72abb15d22c9fa77287f8/reporting-grofwild/R/app_category_verspreiding.R#L69-L93))  
* `{{statsMap}}`: ??

# maxDate highlight ([v0.4.1](https://github.com/inbo/reporting-rshiny-grofwildjacht/pull/637) onwards)
A textbox at the top of a subcategory page that can be filled with relevant info about the maxDate of the data used 
## The default

* plotFunction: "maxDateHighlight"
* title: ""
* summary: ""
* description: "Onderstaande figuren en tabellen zijn gebaseerd op de beschikbare gegevens op datum van <b>{{maxDate}}</b>."
* wbe: ""

## Custom maxDate highlight for a specific species-subcategory combo

* plotFunction: "species_subcategory_maxDateHighlight" example: "wild-zwijn_verspreiding-toekomstig_maxDateHighlight"
* title: ""
* summary: ""
* description: "%the custom text%" example: "This is a different maxDate highlight <b>{{maxDate}}</b>."
  > _Leave the description empty ("") when no maxDate highlight needs to be shown._
* wbe: ""

## How to add a new custom maxDate highlight
In `uiText_editor`-app:
1. Write the name of the new plotFunction in `New plotFunction name`
   - use the "%species%_%subcategory%_maxDateHighlight" naming structure
2. Click `Add New plotFunction`
3. fill the `public` Description with the custom maxDate highlight
 
# Hover text
To give extra explanation for some terms a hover can be added to any description.

## Create a new hover text
In `uiText_editor`-app:
1. Write the name of the new plotFunction in `New plotFunction name`
   - use the "hover_%term to explain%" naming structure
2. Click `Add New plotFunction`
3. fill the `public` Description with the explanation

## Use a hover text
In `uiText_editor`-app:
1. Lookup the `plotFunction` containing the term to explain.
2. Replace the %term to explain% with: 
   > \<span class='tooltip-wrapper'>%term to explain%\<span class='tooltip-box'>{{{hover_%term to explain%}}}\</span>\</span>"

  