# Rationale
It does occur that titles and/or descriptions for visualisations need to be changed. This wiki page explains the steps that need to be taken to change titles and descriptions for visualisations. 

# Method
## While on **github online**
1. Create a issue listing the changes you intend to do (this helps reviewing)
2. Create a branch 

## After switching to **github desktop**
1. Make sure you are in the correct repository `reporting-rshiny-grofwildjacht`
2. `Fetch & pull` the `uat`-branch
3. Switch to the branch you created 
4. `Fetch & pull` the your branch
5. Click `show in explorer` or `crtl` + `shift` + `f`

## In **explorer**
1. Open `reporting-rshiny-grofwildjacht.Rproj`

## In **R-studio**
1. Use the files tab to navigate to `./scripts/`
2. Open `uiText_editor.R`
3. Click `Run App`

## In the **uiText_editor app** 
1. Lookup the `plotFunction` (a function used to generate the visualisation) and select it.
2. Choose which description you want to change, options are:
   1. public: The description as displayed on the publicly accessible page faunabeheer.inbo.be
   2. private: The description as displayed on the password accessible page wbe.inbo.be
   3. summary: The short description as displayed on tiles on the publicly accessible page faunabeheer.inbo.be. 
> ### NOTE: Only relevant for category or subcategory plotfunctions
3. Implement the changes related to the selected plotFunction. 
> ### NOTE: changing the plotFunction without saving will reset the changes
> #### NOTE: the values in uiText are rendered to html. Styling in html will thus be rendered correctly. A cheatsheet can be found [here](https://htmlcheatsheet.com/) 
> #### NOTE: info about special syntax (calculated values, maxDate highlights, hovers, ...) can be found [here](https://github.com/inbo/reporting-rshiny-grofwildjacht/wiki/uiText-Special-Syntax)
4. Click `Save to CSV` 

## After (some or all) changes, in **github desktop**
1. commit changes to `reporting-grofwild/inst/extdata/uiText.csv`
   - referencing the issue you created
2. push these changes

## After all changes, in **github online**
1. Create a pull request from you branch to the uat-branch
   - Set @Sanderdevisscher, @soriadelva and any other relevant user as reviewers

## After approval of the PR, in **github online** 
1. Merge the branch
