## Helpful Links
[Lab Instructions](https://docs.google.com/document/d/1x9crY4B8ykKc1JTd3JYN8G-cKPt9YJsb_GH1wrTxhoo/edit?usp=sharing)

[Lab Submission](https://docs.google.com/document/d/12JZFRPUiYmnACC7qrqFjicUiWMmZlNr55sX1Lft9FQs/edit?usp=sharing)

[Lecture Slides](https://docs.google.com/presentation/d/1p-NM7EuKLU_7NeiPFjR7KakBP2CBDBbdTOec2u93M2Q/edit?usp=sharing)

## Notes from today
**Schema**
* contains formal definitions of every object class that can be created in an Active Directory forest
* A map of AD domain - every account, every _object_(definition), _class_(the fields) of the _attributes_
> * Attribute: dog
> * Class: dalmation, brown eyes (these are what define the attributes)
* Object orienting

**OU: Organizational Unit**
* Secure IDS
* Default SIDS
> * Admin = 500
> * Guest = 501
* Can change the attribute (name) of the Amin or Guest but the class (SID) will always be the same

**Group Policy**
* Group Policy Objects (GPOs) are assigned to the OUs that contain users or computers in them


## Useful notes/commands from the lab
* To get to the Group Policy Management Editor - right click on the Group Policy and go to Edit. This is used when removing the recycle bin icon from the desktop of the sys255-desktop. Don't forget to click apply and THEN ok.

* To disable the last login (great for security purposes) create a new GPO within the Computers file in Group Policy Management, name accordingly, and then right click:edit to get into the Management Editor; go to windows settings, security settings, local policies, security options, Interactive logon:Dont display last signed-in properties, enable. 

## Preparation plan for assessment
I will be going through my GitHub to better organize it as well as refresh my memory as to how to do some of the tasks. I would like to add screenshots from my lab submissions & go back into vcenter to practice some of the things we did earlier on in the semester (especially since my memory is comparable to a squirrel's). I will also try to get all the tears out of my system so my eyes can't tear up from frustration so I don't lose time.  