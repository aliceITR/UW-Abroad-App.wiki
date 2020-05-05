# Outgoing
The outgoing section has 4 sub-pages on the incoming home page. Those the sections are Virtual Information, Explore Your Options, How to prepare, and the Education Abroad handbook. <br><br>
<p align="center">
<img src = "https://github.com/cosc495x2019/sd-project-study-abroad-app/blob/master/docs/picture_assets/outgoing_home_page.png?raw=true" width = "200">
</p>
<br>
## Virtual Information:
This page uses a HTML viewer and loads the virtual information session provided by the Abroad Office. The page is loaded by an HTML link that is hardcoded in the fragment transaction section. This is in the outgoing home page fragment code. Due to unknown reasons it would not work if it referenced the a string from the strings file. It has a default of the University of Wyoming homepage. <br>
ie. [uwyo.edu](https://www.uwyo.edu/)<br><br>
<p align="center">
<img src = "https://github.com/cosc495x2019/sd-project-study-abroad-app/blob/master/docs/picture_assets/virtual_info.png?raw=true" width = "200">
</p>
<br>
## Explore your options: 
This page reads from the back-end database Exchange Programs table. This has some code from Microsoft and Google and is possible because we imported the OkHTTP3 into the gradle. The source code for that is located at [https://github.com/square/okhttp](https://github.com/square/okhttp). The schoolFragment pulls the information from the database and feeds it into the schoolAdapter Fragment which handles putting the data into a recycler view. The process involves incrementally going through data passed and making a card-view.<br><br>
<p align="center">
<img src = "https://github.com/cosc495x2019/sd-project-study-abroad-app/blob/master/docs/picture_assets/exchange_universities.png?raw=true" width = "200">
</p>
<br>
## How to prepare: 
This page uses a HTML viewer and loads the steps provided by the Abroad Office. The page is loaded by an HTML link that is hardcoded in the fragment transaction section. This is in the outgoing home page fragment code. Due to unknown reasons it would not work if it referenced the a string from the strings file. It has a default of the University of Wyoming homepage. <br>
ie. [uwyo.edu](https://www.uwyo.edu/)<br><br>
<p align="center">
<img src = "https://github.com/cosc495x2019/sd-project-study-abroad-app/blob/master/docs/picture_assets/steps_to_study_abroad.png?raw=true" width = "200">
</p>
<br>
## Education Abroad Handbook: 
This page is generated in the PDF viewer fragment. The pdf viewer code is imported from [https://github.com/barteksc/AndroidPdfViewer](https://github.com/barteksc/AndroidPdfViewer). This code handles all of the background handling of a PDF. In the PDF viewer fragment, the Education Abroad Handbook is loaded when passed a 0 or nothing during creation. There is a switch statement that loads a different PDF depending on what is passed and this is the default PDF that will be loaded upon encountering an error.<br><br>
<p align="center">
<img src = "https://github.com/cosc495x2019/sd-project-study-abroad-app/blob/master/docs/picture_assets/education_abroad_handbook.png?raw=true" width = "200">
</p>
<br>