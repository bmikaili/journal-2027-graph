- How this works: the daily template has a Habits block with `sleep::`, `move::`, `read::` and `no-phone-morning::`. Fill them with `yes` (or a number for sleep, like `7.5`). The queries below pick them up. Rename or add your own, then change the property names here too.
- ## Moved today (last 30 days)
	- {{query (and (property move yes) (between -30d today))}}
- ## Read today (last 30 days)
	- {{query (and (property read yes) (between -30d today))}}
- ## Mornings without the phone (last 30 days)
	- {{query (and (property no-phone-morning yes) (between -30d today))}}
- ## Every Habits block this week, as a table
	- {{query (and (property move) (between -7d today))}}
	  query-table:: true
	  query-properties:: [:page :sleep :move :read :no-phone-morning]
- ## Open tasks from the last 14 days
	- #+BEGIN_QUERY
	  {:title "Open tasks from the last 14 days"
	   :query [:find (pull ?b [*])
	           :in $ ?start ?today
	           :where
	           [?b :block/marker ?m]
	           [(contains? #{"TODO" "DOING" "LATER" "NOW"} ?m)]
	           [?b :block/page ?p]
	           [?p :block/journal-day ?d]
	           [(>= ?d ?start)]
	           [(<= ?d ?today)]]
	   :inputs [:-14d :today]}
	  #+END_QUERY
- ## Done this month
	- {{query (and (task DONE) (between -30d today))}}
