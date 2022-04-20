# Rationale
The list of species one can select from at the beginning of the wildschade-page is ever changing. Therefore it is necessary to know how to change this list.

_This how to is based on the fix provided for issue [#254](https://github.com/inbo/reporting-rshiny-grofwildjacht/issues/254) by @mvarewyck_
# Method
## while on github online
1. go to [./reporting-grofwild/inst/extdata](https://github.com/inbo/reporting-rshiny-grofwildjacht/blob/master/reporting-grofwild/inst/extdata) and open [meta_schade.csv](https://github.com/inbo/reporting-rshiny-grofwildjacht/tree/master/reporting-grofwild/inst/extdata/meta_schade.csv)
2. click on edit this file 

![image](https://user-images.githubusercontent.com/16779320/139852896-7700f52b-3e7d-429d-90ea-39f7232e72ce.png)

3. Add/remove/edit the relevant rows in the data. Do not edit the columns or their names. The data should always contain following 5 columns:
* variable: type of choice list. Possible values are `wildsoort`, `type` or `source`. 
* group and name: define the value names in the data for each group and members of the group. Leave the group empty if not relevant (e.g. for `source`)
* group_display and name_display: defines translation of the original value in the data for the web application. Leave empty if no such translation needed (e.g. for `wildsoort`). 

4. Commit these changes to a new branch and start a pull request. 
   - select @sanderdevisscher and/or @jimcasaer as reviewers
5. Create the pull request
6. The reviewer(s) check the pull request 
   - After approval the reviewer(s) merge the branch with the master and remove the branch

## Example screenshots

| ![Example for `wildsoort` and `type` group_display and name_display choices in the web application](https://user-images.githubusercontent.com/22143743/164234685-23a1f237-d746-4304-9db3-c32fb25ddfc4.png) |
|:--:| 
| ![Screenshot from 2022-04-20 15-00-52](https://user-images.githubusercontent.com/22143743/164236206-c4543f3d-492d-47c9-b248-7259aee20dfc.png) |
| *Example for `wildsoort` and `type` group, group_display, name and name_display choices* |



| ![Example for `source` name_display choices in the web application](https://user-images.githubusercontent.com/22143743/164234677-8dd2ce11-7677-4292-b4c1-9766713c8dfd.png) |
|:--:| 
![Screenshot from 2022-04-20 15-04-18](https://user-images.githubusercontent.com/22143743/164236774-f86f9414-0d61-40c0-8b28-f13ff403a237.png)
| *Example for `source` name and name_display choices* |
