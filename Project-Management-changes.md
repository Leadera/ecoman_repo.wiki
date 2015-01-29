## Diagnosis: 
Users should work project basis not module basis.

At first, when logging on the platform, a user (consultant) should select an existing project or create a new one. Then he can invite companies to join his project. Company can then register and enter data only in relation with a specific project. Then all funcionalities access is restricted to this specific project (GMASSARD)

While in scoping modules consultant should know what project they are working on.   
IS scoping module should work in 1 selected project and shouldn't show every company or project.    
CP scoping module should work in 1 selected project and shouldn't show every company or project.    
KPI calculation module should work in 1 selected project and shouldn't show every company or project.    

## Solution:
We will create a new simple page that users choose a **project** to work on then directed to CP scoping, KPI calculation, IS scoping pages and Cost-Benefit Analysis pages. So users only work on projects they choose in first place and only see the companies and data about this project. We think this will solve the issues causing confusion.

We will also add a new column which we will use as "project type" to decide rather project is IS project or CP project. After 1.0 version we will add a new feature that users can work only CP scoping basis or IS scoping basis on a project.

We will also add country and zone fields to project management and creation pages so users can easily select one zone or one country to work in project so you will able to work project in an industrial organization. You will also be able to add new companies with the zones and countries you selected.

### CP scoping, KPI Calculation, Dataset Management, Cost-Benefit Analysis changes
For this implementation i will delete project select field in Cp scoping section and add it to another page and save the selected project id in a session so that coders can easily detect which project they should use in all of the modules. I will also list companies which belongs the selected project. CP allocation creation button will be put next to the "view and edit cp potentials identification" button.
In KPI calculation pages i will list only project companies and also in CBA i will list only "best practices" that belongs selected project.