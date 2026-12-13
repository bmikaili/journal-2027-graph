- Daily
  template:: Daily
  template-including-parent:: false
	- ## Today
		- TODO
	- ## Habits
	  sleep:: 
	  move:: 
	  read:: 
	  no-phone-morning:: 
	- ## Notes
		-
	- ## One line about today
		-
- Weekly review
  template:: Weekly review
  template-including-parent:: false
	- type:: [[weekly review]]
	- ## What happened
		-
	- ## What went well
		-
	- ## What didn't
		-
	- ## Open tasks I'm carrying over
		- {{query (and (task TODO DOING LATER NOW) (between -7d today))}}
	- ## Habits this week
		- {{query (and (property move yes) (between -7d today))}}
	- ## Next week, the one thing
		-
- Year review
  template:: Year review
  template-including-parent:: false
	- type:: [[year review]]
	- ## The year in one paragraph
		-
	- ## Best moments
		-
	- ## What I learned
		-
	- ## What I want to stop doing
		-
	- ## Goals from [[2027]] and how they went
		- {{embed [[2027]]}}
	- ## Next year
		-
