# Tables
* player(id: Int, name: String, biography: String, currentTeam: String)
* team(id: Int, name: String, description: String)
* championship(id: Int, name: String, description)
* championshipRow(id: Int, championshipId: Int, startDate: Date, endDate: Date)
* teamChampionshipRow(teamChampionshipRow: Int, teamId: Int, subDate: Date, points: Int)
* match(matchId: Int, teamAId: Int, teamAId: Int, date: Date, teamAGoals: Int, teamBGoals)
