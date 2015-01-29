## Diagnosis: 
Users should work project basis not module basis.

(GMASSARD) At first, when logging on the platform, a user (consultant) should select an existing project or create a new one. Then he can invite companies to join his project. Company can then register and enter data only in relation with a specific project. Then all module access is restricted to this specific project. All module will only display the list of companies invited in this project 

While in scoping modules consultant should know what project they are working on.

(GMASSARD) I would write it the other way around: modules are assessible on a project basis. You can enter a module once you have entered one project. Then all modules only display the list of companies invited in this project. The access to the project information’s and management should be restricted. Their should be assigned administrators of one project (consultant level), such as there is for linkedin project group/page or a private facebook group/page. Those administrators should have the possibility to add members and companies, and assign their level of access to the project information and management (eg. in a Facebook photo album, you can choose who is allowed to view the album, and who is allowed to add pictures).

IS scoping module should work in 1 selected project and shouldn't show every company or project.    
CP scoping module should work in 1 selected project and shouldn't show every company or project.    
KPI calculation module should work in 1 selected project and shouldn't show every company or project.

(GMASSARD) Yes, this is right!    

## Solution:
We will create a new simple page that users choose a **project** to work on then directed to CP scoping, KPI calculation, IS scoping pages and Cost-Benefit Analysis pages. So users only work on projects they choose in first place and only see the companies and data about this project. We think this will solve the issues causing confusion.

(GMASSARD) Yes, the solution suggested in good! 

We will also add a new column which we will use as "project type" to decide rather project is IS project or CP project. After 1.0 version we will add a new feature that users can work only CP scoping basis or IS scoping basis on a project.

(GMASSARD) Ok, but this is not really needed according to me. Both CP and IS module can be available at all time. But user will focus on CP or IS depending on there interest.

We will also add country and zone fields to project management and creation pages so users can easily select one zone or one country to work in project so you will able to work project in an industrial organization. You will also be able to add new companies with the zones and countries you selected.

(GMASSARD) Ok, but this not urgent. I would rather add a button on the project page (for exemple: http://88.249.18.205:8090/ecoman/project/19) to invite new companies to join a project. The consultant should then add the email address of the targeted company manager and the tool send an invitation email... Is this feasible?

### CP scoping, KPI Calculation, Dataset Management, Cost-Benefit Analysis changes
For this implementation i will delete project select field in Cp scoping section and add it to another page and save the selected project id in a session so that coders can easily detect which project they should use in all of the modules. I will also list companies which belongs the selected project. CP allocation creation button will be put next to the "view and edit cp potentials identification" button.
In KPI calculation pages i will list only project companies and also in CBA i will list only "best practices" that belongs selected project.