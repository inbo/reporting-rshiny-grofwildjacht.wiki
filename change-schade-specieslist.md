# Rationale
The list of species one can select from at the beginning of the wildschade-page is ever changing. Therefor it is necessary to know how to change this list.

_This how to is based on the fix provided for issue [#246](https://github.com/inbo/reporting-rshiny-grofwildjacht/issues/246) by @mvarewyck_
# Method
## while on github online
1. go to [./reporting-grofwild/inst/ui/](https://github.com/inbo/reporting-rshiny-grofwildjacht/tree/master/reporting-grofwild/inst/ui) and open [global.R](https://github.com/inbo/reporting-rshiny-grofwildjacht/blob/master/reporting-grofwild/inst/ui/global.R)
2. click on edit this file 

![image](https://user-images.githubusercontent.com/16779320/139852896-7700f52b-3e7d-429d-90ea-39f7232e72ce.png)

3. go to the following code:
```
# Specify currently used wildsoorten
schadeWildsoorten <- list("Grof wild" = c("wild zwijn", "edelhert", "ree"),
                      "Klein wild" = c("haas", "fazant", "konijn"),
                      "Waterwild" = c("wilde eend", "smient", "grauwe gans", "Canadese gans", "kievit"),
                      "Overig" = c("houtduif", "vos", "wolf", "verwilderde kat"))
```
[L30-L34](https://github.com/inbo/reporting-rshiny-grofwildjacht/blob/e110f55d76eeada202423c3f6d95110cf6a0633c/reporting-grofwild/inst/ui/global.R#L30-L34)

4. Add or remove species from their respective lists
5. Commit these changes to a new branch and start a pull request. 
   - select @sanderdevisscher and/or @jimcasaer as reviewers
6. Create the pull request
7. The reviewer(s) check the pull request 
   - After approval the reviewer(s) merge the branch with the master and remove the branch
