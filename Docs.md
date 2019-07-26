Welcome to the roguelike wiki!

# Network
## LOBBIES (sessions)

action	| arguments	 | description							 | result
--------|------------|---------------------------------------|-------------------------------------------------------
get-all	|			 | Gets all existing sessions			 | [id, dungeon_id, [player.name]]
get		| dungeon_id | Gets all existing sessions for dungeon| [id, dungeon_id, [player.name]]
host	| dungeon_id | Host sessions for dungeon			 |	
join	| id		 | Join session, response with map		 | (all in session) message
leave	| id		 | Leave session						 | (all in session) message
ready	| id, value	 | Ready session, value = True, False	 | (all in session) message, (if all ready) start

## MAP

attributes	| description
------------|---------------------------------------------------------------
tiles		| 2d array of tiles in map
dungeon_id	| the dungeon id