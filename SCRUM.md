# Definition of Ready

![Nice pants!](https://newfolddigital-my.sharepoint.com/:p:/g/personal/lisi_senabre_newfold_com/EdoHSIkuRMlDox1PMRc3nHMBtCnY6hyrkMq7xb2ywsa2QA?e=RhNSdL)

### Purpose: a team-generated set of guidelines for PBIs to be considered or accepted into the sprint backlog

### Who Participates:  Whole Team

Newly formed teams may use the first refinement session to outline what information would be useful to be able to work on an increment
For subsequent refinements, the team uses their Definition of Ready guideline to assess the content of the ticket 
Add or modify the team definition of ready as needed
Teams may take some time in their retro when it's timely, to assess their definition of ready.
> * Is it working for us?
> * How did the guideline help our team?
> * Did the guideline harm or hinder the sprint?
> * Were we still able to practice concurrent engineering?
> * Is the content in our sprint backlog items "just enough"?
> * Evaluate recently completed stories by asking, is this statement true? "I had just enough information to begin the work and anymore would have been wasteful."
Adjust your Definition of Ready accordingly
It's up to the team's discretion if a certain guideline is not needful to have prior to pulling it into a sprint. If they were wrong, then use that as a learning opportunity for the team to carefully consider the Definition of Ready next time.  

## Common Definition of Ready guidelines:
* User story or description of business value
* Acceptance criteria or conditions of satisfaction
* UX/UI prototypes
* Assumptions
* Technical comments
* Relative sizing estimates or Story Points
* Testing guidance
* Generally follows the INVEST criteria
* Replication steps (for bugs/defects)
* Expected outcome (usually for bugs/defects)
Keep it simple and select a few things (e.g. understood by team, has acceptance criteria, has been sized)

# Definition of Done

### Purpose: The team agrees on, and displays prominently somewhere in the team room, a list of criteria which must be met before a product increment “often a user story” is considered “done”. Failure to meet these criteria at the end of a sprint normally implies that the work should not be counted toward that sprint’s velocity.

### Who Participates:  Whole Team

The best way to come up with a Definition of Done for your team is to sit together as a team and come up with a checklist that the whole team agrees upon.

1. Ask the questions, "What tasks would we always want to do?" and "What kind of checks would we always make?" before pushing code to real customers ("pushing to production").
2. Consider any previous times that some team members referred to work as "done" but other team members felt that it was "not done." What were the differences? Are those items that should be added to your Definition of Done?
3. If you have a dedicated Quality Assurance (QA) team that does all the testing of your products before release, what do they consider as important?
4. Many teams write automated checks (or tests) on their codebase so that they know if some new code breaks any of the logic of the old code. If you have automated tests that run on your codebase, you will probably want to include that "no new code breaks any old code." All tests should pass!
5. Do you have any automated systems that run on your code? Some tools like Code Climate can even provide you with a quality score and can scan your code for bad practices, such as repeated chunks of code! If you have such tools, they can be incorporated into your Definition of Done.

* The Definition of Done provides a checklist which usefully guides pre-implementation activities: discussion, estimation, design
* The Definition of Done limits the cost of rework once a feature has been accepted as “done”
* having an explicit contract limits the risk of misunderstanding and conflict between the development team and the customer or product owner