# Tables
* player(id: Int, name: String, biography: String, currentTeam: String)
* team(id: Int, name: String, description: String)
* teamPlayer(id: Int, startDate: Date, endDate: Date, player: player, team: team)
* championship(id: Int, name: String, description)
* championshipRow(id: Int, championship: championship, startDate: Date, endDate: Date)
* teamChampionshipRow(id: Int, championshipRow: championshipRow, team: team, subDate: Date, points: Int)
* match(id: Int, teamA: team, teamA: team, date: Date, teamAGoals: Int, teamBGoals)
