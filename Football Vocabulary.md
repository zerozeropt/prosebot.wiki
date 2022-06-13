# Football Vocabulary

## Entities

### Competition

```
Example usage:
1. In a match relating {template.stage} of {competition.name}.
```

|Entities|Description|
|--------|-----------|
|competition|Competition|

|Property|Description|
|--------|-----------|
|name|Name of the competition|


### Player

```
Example usage:
1. {scorer.name} scored the last goal of the match.
2. With this goal, {#arg.name} reached the {ORDINAL%#arg.season_goals} goal of the season.
```

|Entities|Description|
|--------|-----------|
|assist_maker|Player that makes an assist|
|best_player|Player with the greatest impact in the match (assists, goals and decisive goals)|
|decisive_player|Player with a decisive goal (that gives the victory to the team in the last minutes of the match)|
|goalkeeper|Goalkeeper player|
|player|Generic player|
|scorer|Player that scores goals|

|Property|Description|
|--------|-----------|
|assists|Number of assists|
|consecutive_matches_scoring|Number of consecutive matches in which the player scores|
|goals|Number of goals scored by the player in the match|
|minute_in|Minute in which the player left the bench and entered the match|
|name|Player's name or position (depending on the variation algorithm)|
|name_gender|Player's name with gender assigned|
|position|Position of the player in the field|
|season_goals|Number of goals in the season|


### Statistics

```
Example usage:
1. !#arg.is_positive
2. {#arg.name} attempted the highest number of shots on target this season, with {#arg.value} shots.
```

|Entities|Description|
|--------|-----------|
|away_team_stat|Record beaten by the away team|
|home_team_stat|Record beaten by the home team|
|loser_stat|Record beaten by the losing team|
|match_stat|Record beaten for a match|
|winner_stat|Record beaten by the winning team|

|Property|Description|
|--------|-----------|
|value|Value of a statistic in the context of the sentence|


### Team

```
Example usage:
1. Both  {home_team.name} and {away_team.name} held their first game in the competition.
2. {#arg.name} finished the game with {#arg.final_players} players.
```

|Entities|Description|
|--------|-----------|
|away_team|Team playing away|
|home_team|Team playing home|
|knockouts_loser|Team losing in knockouts phase|
|knockouts_winner|Team winning in knockouts phase|
|loser|Team losing|
|other_curiosity_team|Other team with a curiosity|
|pen_loser|Team losing in penalties|
|pen_winner|Team winning in penalties|
|prev_match_loser|Team that lost the previous match against the same opponent and for the same competition as the current match|
|prev_match_winner|Team that won the previous match against the same opponent and for the same competition as the current match|
|stat_team|Team with the statistic|
|team|Generic team|
|team_best_after|Best classified team after|
|team_worst_after|Worst classified team after|
|winner|Team winning|

|Properties|Description|
|----------|-----------|
|coach|Team's coach name|
|competition_form_sequence|The number of a sequence of  winning, losing or drawing matches of a team in the competition|
|final_players|Number of players of the team in the field when match ends (max 11)|
|global_form_sequence|The number of a sequence of  winning, losing or drawing matches of a team (does not need to be the same competition)|
|goals|Number of goals scored by the team in the match|
|goals_scored_streak|Number of consecutive matches in which the team scored goals|
|lossless_streak|Number of consecutive matches without losing|
|name|Team's name or nickname|
|next_competition_match_id|Id of the next match of the team in the competition|
|next_global_match_id|Id of the next match of the team (does not need to be the same competition)|
|next_opponent_competition|Name of the next opponent of the team in the competition|
|next_opponent_global|Name of the next opponent of the team (does not need to be the same competition)|
|no_goals_conceded_streak|Number of consecutive matches without conceding goals|
|points|Number of points of the team in the classification|
|pos_classification|Position of the team in the classification after the match|
|pre_classification|Position of the team in the classification before the match|
|prev_match_goals|Number of goals scored by the team in the previous match against the same opponent and for the same competition as the current match|
|stat_val|Value of a statistic of the team in the context of the sentence|
|winningless_streak|Number of consecutive matches without winning|

|Links|Description|
|-----|-----------|
|@next_competition_match_link|Hyperlink to the next match of the team in the competition|
|@next_global_match_link|Hyperlink to the next match of the team in any competition|


### #Arg

```
#arg: Player | Team | Statistics | Competition

Example usage:
Before this Matchday, {template.team_form%home_team}, and {template.team_form%away_team}.

"team_form": [
    {
        "text": "{#arg.name} held their first game in the competition.",
        "condition": "!#arg.competition_form_sequence_bool"
    }
]
```
_#arg_ is a special case for an entity passed by argument in the template hierarchy. It can represent either one of the previous entities depending on the context, making it possible to reuse the same template definition with different entity types.
In the example above _home_team_ and _away_team_ are passed by argument to the _team_form_ template:

```
Before this Matchday, {template.team_form%home_team}, and {template.team_form%away_team}.

{#arg.name} held their first game in the competition.
=> {#home_team.name} held their first game in the competition.
=> {#away_team.name} held their first game in the competition.

!#arg.competition_form_sequence_bool
=> !#home_team.competition_form_sequence_bool
=> !#away_team.competition_form_sequence_bool
```


## Properties

### Properties for texts

#### List

```
Example usage:
1. {benched_players} did not enter the action.
2. {home_team.name} scored by {home_goals}.
```

|Name|Description|
|----|-----------|
|away_goals|List of players of the _away team_ that scored goals|
|benched_players|List of the relevant benched players|
|home_goals|List of players of the _home team_ that scored goals|
|starter_players|List of starting players of the match that are relevant to the target audience|

#### Number

```
Example usage:
1. In game related to round {fixture}.
```
|Name|Description|
|----|-----------|
|away_team_stat|Value of a record beaten by the away team|
|crowd|Number of fans watching the game at the stadium|
|fixture|Number of the match journey in the competition|
|home_team_stat|Value of a record beaten by the home team|
|loser_stat|Value of a record beaten by the losing team|
|match_id|Id of the match|
|match_goals|Number of goals in a match|
|match_stat|Value of a record beaten for a match|
|minute|Minute in the match|
|post_curiosity_val|Curiosity value of a team after the match (usually a sequence of defeats, a winning streak or a streak of draws)|
|pre_curiosity_val|Curiosity value of a team before the match (usually a sequence of defeats, a winning streak or a streak of draws)|
|stat_val|Value of a statistic in the context of the sentence|
|team_goals_diff|Difference of goals between teams by the time of the event|
|winner_stat|Value of a record beaten by the winning team|

#### String

```
Example usage:
1. Shock result at {stadium} in {local}.
2. Winning {pen_score} on penalties after the game had finished {final_score}.
```

|Name|Description|
|----|-----------|
|assist_maker|Name of the player that makes an assist|
|away_team|Name of the team playing away|
|best_player|Name of the player with the greatest impact in the match (assists, goals and decisive goals)|
|competition|Name of the competition|
|decisive_player|Name of the player with a decisive goal (that gives the victory to the team in the last minutes of the match)|
|edition|Id of the edition of the match|
|final_score|The final score of the match in **NxN** format|
|goalkeeper|Name of the goalkeeper|
|home_team|Name of the team playing home|
|knockouts_loser|Name of the team losing in knockouts phase|
|knockouts_winner|Name of the team winning in knockouts phase|
|league|Name of the league|
|local|Place where the match happened|
|loser|The name of the team that lost the match|
|other_curiosity_team|Name of the other team with a curiosity|
|pen_loser|Name of the team losing in penalties|
|pen_score|The score of the penalties of the match in **NxN** format|
|pen_winner|Name of the team winning in penalties|
|player|Name of a generic player|
|prev_match_loser|The name of the team that lost the previous match against the same opponent and for the same competition as the current match|
|prev_match_score|The final score of the previous match against the same team for the same competition in **NxN** format|
|prev_match_winner|The name of the team that won the previous match against the same opponent and for the same competition as the current match|
|scorer|Name of the player who scores|
|stadium|The stadium in which the match happens|
|stage|Stage in a knockout competition|
|stat_team|Name of the team with the statistic|
|team|Name of a generic team|
|team_best_after|Name of the best classified team after|
|team_worst_after|Name of the worst classified team after|
|weekday|The day of the week of the match|
|winner|The name of the team that won the match|

#### Link

```
Example usage:
1. {@edition_link} table</a>
```

|Name|Description|
|-----|-----------|
|@edition_link|Hyperlink to the competition's edition|


### Properties for conditions

#### Boolean

```
Example usage:
1. Both teams scored during the match:
    match_goals!=0 && home_team_goal && away_team_goal
2. Favorite team lost:
    has_suprise
```

|Name|Description|
|----|-----------|
|away_team_goal|**true** if the _away team_ scored, **false** otherwise|
|away_win|**true** if the _away team_ wins the match, **false** otherwise|
|benched|**true** if there is at least one relevant player in the bench, **false** otherwise|
|decisive_goal_stoppage_time|**true** if the team scored a tie or a winning goal past minute 90 (> 90), **false** otherwise|
|dominance|**true** if the winning team had more than 65% of ball possession and more shots than the losing team, **false** otherwise|
|goal_type|**true**|
|has_assist|**true** if match event has an assist player, **false** otherwise|
|has_away_stat|**true** if there is a relevant statistic of the _away team_ of the match, **false** otherwise|
|has_away_team_next_match|**true** if the _away team_ has a new match coming next in the competition, **false** otherwise|
|has_best_player|**true** if match has a _best player_, **false** otherwise|
|has_classification|**true** if both _home team_ and _away team_ have classification after the match of the competition, **false** otherwise|
|has_decisive_player|**true** if match has a _decisive player_, **false** otherwise|
|has_home_stat|**true** if there is a relevant statistic of the _home team_ of the match, **false** otherwise|
|has_home_team_next_match|**true** if the _home team_ has a new match coming next in the competition, **false** otherwise|
|has_loser_stat|**true** if there is a relevant statistic of the losing team of the match, **false** otherwise|
|has_match_stat|**true** if there is a relevant statistic of the match, **false** otherwise|
|has_next_competition_game|**true** if the teams play again in the next round of the competition, **false** otherwise|
|has_previous_match|**true** if there was a match before between the two teams for the same competition, **false** otherwise|
|has_stat_team|**true** if the statistic concerns a team, **false** otherwise|
|has_suprise|**true** if the _away team_ wins and before the match it was more than 3 positions below in the classification to the _home team_, **false** otherwise|
|has_turn_around|**true** if a team is able to score a tie goal at any moment of the game, **false** otherwise|
|has_two_hans|**true** if the phase of the competition has two hands, **false** otherwise|
|has_winner_stat|**true** if there is a relevant statistic of the winning team of the match, **false** otherwise|
|home_team_goal|**true** if the _home team_ scored, **false** otherwise|
|home_win|**true** if the _home team_ wins the match, **false** otherwise|
|is_coach|**true** if the coach is the focus of the event, **false** otherwise|
|is_corner_goal|**true** if the goal resulted from a corner, **false** otherwise|
|is_direct_corner_goal|**true** if the player took the corner and scored the goal directly, **false** otherwise|
|is_direct_freekick_goal|**true** if the player scored a freekick goal directly, **false** otherwise|
|is_elim_game|**true** if it is a knockout match, **false** otherwise|
|is_final|**true** if it is the big finale of a competition, **false** otherwise|
|is_gamechanger|**true** if the event has a positive impact in the match and after that the team goes from losing to winning, **false** otherwise|
|is_group_stage|**true** if it is the group stage of a competition, **false** otherwise|
|is_head_goal|**true** if the goal is scored with the head, **false** otherwise|
|is_indirect_freekick_goal|**true** if the goal came from an indirect freekick, **false** otherwise|
|is_inside_box_goal|**true** if the goal was scored from inside the box, **false** otherwise|
|is_last_match_day|**true** if it is the last match day of a competition, **false** otherwise|
|is_league|**true** if it is a league match, **false** otherwise|
|is_left_foot_goal|**true** if the goal is scored with the left foot, **false** otherwise|
|is_mens|**true** if it is a masculine match, **false** if is a feminine match|
|is_next_match_day|**true** if it refers to the next match of a team in a competition, **false** otherwise|
|is_outside_box_goal|**true** if the goal was scored from outside the box, **false** otherwise|
|is_own_goal|**true** if the goal is an own goal, **false** otherwise|
|is_penalty_goal|**true** if the goal is scored from a penalty, **false** otherwise|
|is_penalty_rebound_goal|**true** if the goal is scored from a rebound of a penalty, **false** otherwise|
|is_quarter_final|**true** if it is a quarter-final match, **false** otherwise|
|is_relevant_player|**true** if the player is relevant to the target audience, **false** otherwise|
|is_right_foot_goal|**true** if the goal is scored with the right foot, **false** otherwise|
|is_round_of_16|**true** if it is a round of 16 match, **false** otherwise|
|is_running_ball_goal|**true** if goal occurs during a running ball situation, **false** otherwise|
|is_second_yellow|**true** if player receives a second yellow card, **false** otherwise|
|is_semi_final|**true** if it is a semi-final match, **false** otherwise|
|is_senior|**true** if is a seniors match, **false** otherwise|
|is_stat_global|**true** if the record achieved was for the entire competition, **false** otherwise|
|is_stat_positive|**true** if is a good record, **false** otherwise|
|is_throw_in_goal|**true** if the goal originates from a throw in, **false** otherwise|
|last_goal_stoppage_time|**true** if the last goal was scored past minute 90 (> 90), **false** otherwise|
|loser_moves_on|**true** if the team loses the match but wins the knockout, **false** otherwise|
|neutral_ground|**true** if both teams are not playing home, **false** otherwise|
|next_game_same_teams|**true** if the teams are going to play against each other again in the next match of the competition, **false** otherwise|
|penalty_defend|**true** if goalkeeper defends a penalty, **false** if the player misses|
|same_competition_form_sequence|**true** if both teams come from the same type of sequence of matches (winning, losing or drawing) in the competition, **false** otherwise|
|starters|**true** if the team has at least one relevant starting player, **false** otherwise|
|winner_moves_on|**true** if the team wins the match and wins the knockout, **false** otherwise|
|zone_goal|**true**|

|Name|Type|Description|
|----|----|-----------|
|#arg.competition_form_sequence_bool|Team|**true** if there is a sequence of  winning, losing or drawing matches of a team in the competition (>1), **false** otherwise|
|#arg.first_loss|Team|**true** if it is the first loss of the team in the competition, **false** otherwise|
|#arg.first_non_win|Team|**true** if it is the first time the team does not win in the competition, **false** otherwise|
|#arg.has_next_competition_game|Team|**true** if the team plays again in the next round of the competition, **false** otherwise|
|#arg.has_red_card|Team|**true** if at least one player of the team has received a red card, **false** otherwise|
|#arg.is_away_team|Team|**true** if the team is playing at the opponent's home, **false** otherwise|
|#arg.is_coach|Player|**true** if the player is a coach, **false** otherwise|
|#arg.is_competition_drawing_sequence|Team|**true** if the team is on a drawing streak in the competition, **false** otherwise|
|#arg.is_competition_losing_sequence|Team|**true** if the team is on a losing streak in the competition, **false** otherwise|
|#arg.is_competition_winning_sequence|Team|**true** if the team is on a winning streak in the competition, **false** otherwise|
|#arg.is_first_mention|Player, Team|**true** if the player/team is being mentioned for the first time, **false** otherwise|
|#arg.is_global_drawing_sequence|Team|**true** if the team is on a drawing streak (does not need to be the same competition), **false** otherwise|
|#arg.is_global_losing_sequence|Team|**true** if the team is on a losing streak (does not need to be the same competition), **false** otherwise|
|#arg.is_global_winning_sequence|Team|**true** if the team is on a winning streak (does not need to be the same competition), **false** otherwise|
|#arg.is_next_competition_away|Team|**true** if the team is going to play at the opponent's home in the next match of the competition, **false** otherwise|
|#arg.is_next_competition_home|Team|**true** if the team is going to play at home in the next match of the competition, **false** otherwise|
|#arg.is_next_competition_neutral|Team|**true** if the team is going to play at a neutral field in the next match of the competition, **false** otherwise|
|#arg.is_next_global_away|Team|**true** if the team is going to play at the opponent's home in the next match, **false** otherwise (does not need to be the same competition)|
|#arg.is_next_global_home|Team|**true** if the team is going to play at home in the next match, **false** otherwise (does not need to be the same competition)|
|#arg.is_positive|Stat|**true** if the statistic is good, **false** otherwise|
|#arg.is_stat_ball_po|Stat|**true** if the statistic is about ball possession, **false** otherwise|
|#arg.is_stat_shots|Stat|**true** if the statistic is about shots, **false** otherwise|
|#arg.report_num_goals|Player|**true** if the player scores more than 2 goals in the match and the expression is about the last goal, or if the player scores a goal multiple of 5 in the season (e.g. 5th goal, 10th goal...), **false** otherwise|

#### Enum

```
Example usage:
1. Match ended in penalties:
    extra_time=="PEN"
2. Each team had already played for the competition:
    first_competition_game == 0
```

|Name|Description|
|----|-----------|
|extra_time|One of the following values: **"ET"** (match ends in extra time) or **"PEN"** (match ends in penalties)|
|first_competition_game|**0** if it is not the first match of the teams in the competition, **1** if it is|

|Name|Type|Description|
|----|----|-----------|
|#arg.key|Stat|Type of a statistic. One of the following values: **"shot"**, **"shotgo"** (shot towards the goal), **"corner"**, **"gksave"** (goalkeeper save), **"ballpo"** (ball possession)|

#### Number

```
Example usage:
1. Statistics is positive and match did not end in a draw:
    #arg.is_positive && final_score_diff > 0
2. There was a turn around in the score of the match:
    has_turn_around
```

|Name|Description|
|----|-----------|
|crowd|Number of fans watching the game at the stadium|
|crowd_ratio|Relative frequency of fans watching the game in respect to the capacity of the stadium (crowd / capacity)|
|final_score_diff|The difference bewteen scores, in absolute value (e.g. diff(2-1)=1; diff(1-2)=1|
|fixture|Number of the match journey in the competition|
|match_goal|Index of the goal of a match (starting in 1)|
|match_goals|Number of goals in a match|
|minute|Minute in the match|
|minute_extra|Minute extra in the match (either after minute 45 in the first half or after minute 90 in the second half)|
|minute_ratio|Relative frequency between the event's minute and the duration of the match (minute / duration)|
|player_assist|Index of the assist of a player in a match (starting in 1)|
|player_goal|Index of the goal of a player in a match (starting in 1)|
|player_goals|Number of goals of a player|
|post_curiosity_val|Curiosity value of a team after the match (usually a sequence of defeats, a winning streak or a streak of draws)|
|pre_curiosity_val|Curiosity value of a team before the match (usually a sequence of defeats, a winning streak or a streak of draws)|
|prev_match_final_score_diff|The difference bewteen scores, in absolute value, for the previous match against the same opponent for the same competition|
|team_goal|Index of a goal of a team (starting in 1)|
|team_goals|Number of goals scored by the team in the match|
|team_goals_diff|Difference of goals between teams by the time of the event|
|total_goals|Total number of goals in the match|

|Name|Type|Description|
|----|----|-----------|
|#arg.consecutive_matches_scoring|Player|Number of consecutive matches scoring|
|#arg.competition_form_sequence|Team|Number of matches in a competition sequence of winnings, drawings or defeats|
|#arg.global_form_sequence|Team|Number of matches in a global sequence of winnings, drawings or defeats|
|#arg.goals_scored_streak|Team|Number of consecutive matches scoring goals|
|#arg.lossless_streak|Team|Number of consecutive matches without losing|
|#arg.minute_in|Player|Minute in which the player left the bench and entered the match|
|#arg.no_goals_conceded_streak|Team|Number of consecutive matches without conceding goals|
|#arg.player_assists|Player|Number of assists|
|#arg.player_goal|Player|Index of a goal of a player (starting in 1)|
|#arg.player_goals|Player|Number of goals scored by the player in the match|
|#arg.pos_classification|Team|Position in the classification after the match|
|#arg.pre_classification|Team|Position in the classification before the match|
|#arg.winningless_streak|Team|Number of consecutive matches without winning|

#### String

```
Example usage:
1. A match of the 29th journey of the league: 
    stage=="J29"
2. FC Porto team playing home:
    home_team==9
```

|Name|Description|
|----|-----------|
|away_team|Id of the away team|
|home_team|Id of the home team|
|loser|Name of the losing team|
|stage|Stage in a knockout competition|
|winner|Name of the winning team|
