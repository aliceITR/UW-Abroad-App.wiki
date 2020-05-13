# Incoming
The incoming section has 4 sub-pages on the incoming home page. Those the sections are University Information, Laramie Facts, Areas of Study, and a map of the University of Wyoming Laramie Campus. <br><br>
<img src ="https://github.com/cosc495x2019/sd-project-study-abroad-app/blob/master/docs/picture_assets/app_incoming_home_page.png?raw=true" width="200"><br>
## University of Wyoming Facts:
This page is loaded by a hard-coded XML page through the XML Resource Fragment. The switch statement for this class loads the University of Wyoming Facts page if passed a 1 when the XML resource fragment is created.<br><br>
<img src ="https://github.com/cosc495x2019/sd-project-study-abroad-app/blob/master/docs/picture_assets/app_uwyo_facts.png?raw=true" width = "200"><br>
## Laramie Facts: 
This page is loaded by a hard-coded XML page through the XML Resource Fragment. The switch statement for this class loads the Laramie Facts page if passed a 0 or nothing. This page is the default page that will load if no parameters are passed in the generation of the XML resource fragment.<br><br>
<img src = "https://github.com/cosc495x2019/sd-project-study-abroad-app/blob/master/docs/picture_assets/app_laramie_facts.png?raw=true" width = "200"><br>
## Areas of Study: 
This page reads from the back-end database Major table. This has some code from Microsoft and Google and is possible because we imported the OkHTTP3 into the gradle. The source code for that is located at [https://github.com/square/okhttp](https://github.com/square/okhttp). The Major fragment pulls the information from the database and feeds it into the Major Adapter Fragment which handles putting the data into a recycler view. The process involves incrementally going through data passed and making a card-view and checking the checkbox if the corresponding degree is offered. <br>
<img src="https://github.com/cosc495x2019/sd-project-study-abroad-app/blob/master/docs/picture_assets/app_areas_of_study.png?raw=true" width = "200"><br>
## Campus Map: 
This page is generated in the PDF viewer fragment. The pdf viewer code is imported from [https://github.com/barteksc/AndroidPdfViewer](https://github.com/barteksc/AndroidPdfViewer). This code handles all of the background handling of a PDF. In the PDF viewer fragment, the Campus Map is loaded when passed a 1 during creation. There is a switch statement that loads a different PDF depending on what is passed. <br><br>
<img src = "https://github.com/cosc495x2019/sd-project-study-abroad-app/blob/master/docs/picture_assets/app_campus_map.png?raw=true" width = "200">