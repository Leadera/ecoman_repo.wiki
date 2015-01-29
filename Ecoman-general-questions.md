## ECOMAN Project Issues:

(GMASSARD) This page is highly related to the other wiki page "project management changes"

**1- Companies are related to one project. When connecting, one company should be integrated within one project. One project is located in one country or industrial areas, but they can be several projects on the same area.**
    
We have created a wiki page for it to show you our decision to solve this problem.  Please check it and share your thoughts. I think this will solve the problem really well.

(GMASSARD) The "project management changes" wiki page answer the question from the project perspective. From the company perspective: a company that is entering the platform for the first time, should be either invited by a project manager or the first question should be: which project would you like to join?
    
**2- Does ECOMAN users have a project information and interface (to manage, create and delete projects) and how will users be determined to include a project, create a project or close a project by country?**

We will add a new field to projects for country and zone information. Users can already create and edit projects in project pages.

(GMASSARD) One company user should be able to manage its own flow and do CP scoping (only for its own processes and flow) and IS scoping (only with companies that are in the same project). One consultant user should be able to create, manage and delete projects. The consultant should also be able to invite companies to one project. For me, there is no specific need for a country selection. A project can be location in one country but can also be international.  
     
**3- Does ECOMAN project have an infrastructure to manage users roles, rights and accessibility to resources?**
          
For now we are making changes in database directly in user role changes. This feature belongs to admin pages and should be finished after all declared modules has been finished. If we try to start admin pages before version 1.0 it will cause us to change lots of things if we have a problem in not completed modules. Also standard modules are in testing phases right now. We are making changes on them every week and it can cause admin pages to also change. That why admin pages should start after version 1.0 to save time and development costs. 
     
We have also control for rights and accessibility on CP scoping, dataset management, KPI calculation pages. If a user try to access a dataset module in company we are checking if this user a consultant to a project with this company. So if users are not a consultant to a company they cant edit dataset of the company. Same process are included in CP scoping and KPI calculation pages. We have also controlling the users session to create accessibility changes. We can always add new rights to users with a little changes in database but we should talk and decide it together since it has very variable solutions.

(GMASSARD) Yes, this is right. This is actually the case for all module. "Company users" level can only make changes on there own company profile. "Consultant users" level can make change on all company profile and data that are in a project he has rights to manage.
     
Answer by  Zeynel : This issue is not only in software interface issue, This infrastructure should be added to ECOMAN as soon as possible  in my opinion. Some how I dont think only tree type users and without roles, and permissions information on users rights. So this is the simplest form of premature control on many issues and not feasible at least lets say from software development approach.So I will open an issue on wiki on this topic and  if we dont even implement this issue for now, we have to think about this issue amd make at least a proof concept  and a library coding for this issue has to start somehow.

(GMASSARD) I agree with Zeynel, we need to deal with this issue right now! Has this is changing modules that are still under development. Let's do it now! 
      
**4- Does any user inreaction with ecoman software being logged to gain control on users and their processes on software?**
      
User logging database tables are already created but we are not logging anything right now since it has the same reasons why we are not coding admin pages right now. There were lots of jobs in cp scoping, is scoping, cba, ecotracking, reporting and portal modules. If we try to implement a logging functions in every module we have coded. It can cause us to recode all of the logging functions when we made a change in main modules. I think we should focus on the main module to work perfectly and start logging, language supporting and admin pages after that. Cross-module implementation can cause lots of problem when main modules are changing everyweek.
      
Answer by  Zeynel : There can be lots of work to do but I think we should think about detailed logging activities for IS, CP and other v1.0 modules too. So I will open wiki issue and  neccessity work load and what has to be done and when questions has to be determined together with our  logging strategies.

(GMASSARD) I agree with Zeynel, we need to do this right now to adapt module v1.0 as soon as possible. Doing it later will be more complicated
      
**5- Does system delete or updates all projects, companies or flow information forever or taking any back up about deleted or updated information for further use ( for reports, detailed progress ecoman issues by years, or to revert any wrong delete or update process vs)**
      
We are backing and logging every code changes. But we aren’t backing up databases since it has meaningless test value in it. It can cause our database to turn to a junk before we begin to real case studies. So we don’t back up data right now but we will change it in version 1.1 to backup database regularly and change delete functions to make passive function so users and consultants can delete anything just they can make it passive.  
    
Answer by  Zeynel : I think Guillame does not mentioning database backups, he tries to mention any data in the system is being deletede permanently. Because in the system users can use old data, old projects, old IS, cp scenario maybe. So I will open wiki issue, these have to be worked on from now on , I think (maybe not full implementation but strategies, proof of conceptts)   

Answer by Tuna : Yes i was talking about it. I was mentioning any data while i was talking about database. Our database is now full of test values and permanent deletion of these values is not a problem.
      
**6- Does Ecoman project will have any Administration pages on software?**
  
Please look at third question answer.
  

	