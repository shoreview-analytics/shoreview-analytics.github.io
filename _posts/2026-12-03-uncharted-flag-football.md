---
layout: post
title: "Uncharted: Flag Football's Road to LA28"
date: 2026-12-03
author: Shoreview Sports Analytics
categories: research
description: "What 2,810 international flag football games tell us about the road to LA 2028: Elo + margin ratings, a look back at the 2026 World Championships, and Olympic qualification and medal chances."
image: /assets/images/uncharted-flag-football/la28_chances_men.png
---

<p class="sv-series"><em>Uncharted</em> is a new series about sports that haven’t had much analytics attention. I’ll walk through what data is available, dig into what it tells us and explore where the sport could go next. I am open to suggestions so feel free to send me a sport request!</p>

There will be a few new sports at the LA 2028 Summer Olympics including cricket, squash and lacrosse. I’m really excited about **Flag Football** as this will be the first time any gridiron football will be competed for medals at the Olympics. You *may* remember one demonstration game of seniors in a classic East Coast vs. West Coast game in the 1932 Olympics in LA (The West, coached by Pop Warner, won 7-6).

<div class="sv-takeaways" markdown="1">
**Key takeaways**

- The US men are clear favourites for LA28 gold (58% in our simulations).
- The women’s gold is a three-way race between Canada (35%), the US (27%) and Mexico (26%).
- American Samoa were the surprise of the 2026 World Championships – our model rated them 24th going in, and they beat the US on their way to 5th.
</div>

## The Sport

Flag football started as a sport to keep soldiers fit in the 1940s although the original name of Touch and Tail Football didn’t quite stick. Many of the rules are similar to standard tackle football but with tackling replaced by the safer act of flag-pulling. The major international level is played on 5-on-5 with many athletes playing both offense and defense. Drives start on the 5 yard line – the team in possession has 4 downs to reach mid-field and then 3 downs to score a touchdown. If a team reaches fourth down, they can “punt” (give the ball to the other team at their 5 yard line) or go for it. If they fail to reach a first down, possession is turned over at the spot of the ball. See the official international rules [here](https://www.americanfootball.sport/football-operations/rules-of-the-game/)!

## Data

In order to learn more about what to expect at the LA Olympics, I scraped all of the available head to head results available for the history of Flag Football for tournaments run through the International Federation of American Football. From 2002-2026, this captured 2,810 games played, which includes 1,230 senior men’s games and 875 senior women’s games.

To measure team strength, I’ve calculated [Elo ratings](https://en.wikipedia.org/wiki/Elo_rating_system) for each team. This is a tried and true method for evaluating team skill levels as it re-calculates after each game taking into account the winner and loser as well as the relative strength of each team. If you beat a team you were expected to beat, you get a small increase. If you upset a team ranked higher than you, you get a large increase.

To add predictive power to the Elo ratings, the margin of victory is also considered. Larger wins get more credits than small ones. Tested on 947 games from 2019–2026 that the model hadn’t seen, the Elo model on its own predicted the winner correctly in 78.8% of games while the Elo + Margin model predicted 80.8% of winners so we will use that.

Here are the current top 15 teams by Elo + Margin ratings with a year by year chart for the top 5.

<figure class="sv-figure">
  <a href="{{ '/assets/images/uncharted-flag-football/rating_history_men.png' | relative_url }}"><img src="{{ '/assets/images/uncharted-flag-football/rating_history_men.png' | relative_url }}" alt="Line chart of the year-end Elo + Margin rating of the current top five men's teams, 2006 to 2026" loading="lazy"></a>
  <a href="{{ '/assets/images/uncharted-flag-football/rating_history_women.png' | relative_url }}"><img src="{{ '/assets/images/uncharted-flag-football/rating_history_women.png' | relative_url }}" alt="Line chart of the year-end Elo + Margin rating of the current top five women's teams, 2006 to 2026" loading="lazy"></a>
  <figcaption>Year-end Elo + Margin rating of the current top five teams, 2006–2026.</figcaption>
</figure>

<figure class="sv-figure">
  <a href="{{ '/assets/images/uncharted-flag-football/top15_men.png' | relative_url }}"><img src="{{ '/assets/images/uncharted-flag-football/top15_men.png' | relative_url }}" alt="Table of the current top 15 men's teams by Elo + Margin rating" loading="lazy"></a>
  <a href="{{ '/assets/images/uncharted-flag-football/top15_women.png' | relative_url }}"><img src="{{ '/assets/images/uncharted-flag-football/top15_women.png' | relative_url }}" alt="Table of the current top 15 women's teams by Elo + Margin rating" loading="lazy"></a>
  <figcaption>Current top 15 by Elo + Margin rating (senior 5-on-5, active in the last four years).</figcaption>
</figure>

Unsurprisingly, the American men’s flag football team is well ahead of the pack as they won the 2026 World Championship. The Canadian women’s team jumped over the US and Mexico after winning their first World Championship in 12 years. The [new official IFAF rankings](https://www.americanfootball.sport/2026/12/01/new-ifaf-flag-football-world-rankings-released-ahead-of-a-crucial-year-of-continental-competition/), released this week, still have the Canadian women’s team in 3rd place.

## 2026 IFAF Flag Football World Championships

To test out the predictive power of the Elo model, I simulated the 2026 World Championships 20,000 times using the Elo + Margin ratings for each team going into the tournament.

<figure class="sv-figure">
  <a href="{{ '/assets/images/uncharted-flag-football/worlds2026_forecast_men.png' | relative_url }}"><img src="{{ '/assets/images/uncharted-flag-football/worlds2026_forecast_men.png' | relative_url }}" alt="Table of each men's team's pre-tournament chances of reaching the semifinals, winning a medal and winning gold at the 2026 World Championships, next to their actual finish" loading="lazy"></a>
  <a href="{{ '/assets/images/uncharted-flag-football/worlds2026_forecast_women.png' | relative_url }}"><img src="{{ '/assets/images/uncharted-flag-football/worlds2026_forecast_women.png' | relative_url }}" alt="Table of each women's team's pre-tournament chances of reaching the semifinals, winning a medal and winning gold at the 2026 World Championships, next to their actual finish" loading="lazy"></a>
  <figcaption>Pre-tournament chances from 20,000 simulations of the 2026 World Championships, against each team’s actual finish.</figcaption>
</figure>

The results are pretty good – predicting 62% of the men’s games and 71% of women’s games correctly. The men’s were thrown off by the super strong performance of American Samoa – who beat Australia, the US, Germany and Japan throughout the tournament. New teams that enter late into the sport are given a lower starting rating which works well in most cases, but not for this team from American Samoa! They had only played five international games before the Worlds (going 3-2 at the 2025 Asia-Oceania Championship), so the model had very little to go on. They entered ranked 24th in the world and jumped to 11th, no other team picked up more than 4 spots.

## Predicting LA28

Going into LA28, three teams of each gender (US and Canada for both + Italy in men’s and Mexico in women’s) have qualified with 3 places left through the 2028 Olympic Qualifier Series. The two best teams from each 2027 continental championship (Americas, Europe, Asia, Oceania and Africa) not already qualified will play a 10-team tournament, and the top three earn the last Olympic spots. Using the current Elo + Margin ratings, I have simulated the qualification process as well as the Olympic tournament.

<figure class="sv-figure">
  <a href="{{ '/assets/images/uncharted-flag-football/la28_chances_men.png' | relative_url }}"><img src="{{ '/assets/images/uncharted-flag-football/la28_chances_men.png' | relative_url }}" alt="Table of each men's team's chance of qualifying for LA28 and of winning gold or a medal" loading="lazy"></a>
  <a href="{{ '/assets/images/uncharted-flag-football/la28_chances_women.png' | relative_url }}"><img src="{{ '/assets/images/uncharted-flag-football/la28_chances_women.png' | relative_url }}" alt="Table of each women's team's chance of qualifying for LA28 and of winning gold or a medal" loading="lazy"></a>
  <figcaption>Chances of qualifying for LA28 and of winning a medal, from 20,000 simulations of the qualification pathway and Olympic tournament.</figcaption>
</figure>

Lots of teams still with a chance to qualify – the men’s tournament has a clear favourite but the women’s has a tightly packed top 3 of North American teams that all have a good chance at winning gold.

## What’s Next

The consistent question everyone asks around the LA28 Olympics – will NFL players participate? That would obviously change everything that is built above on the men’s side in ways that would be nearly impossible to estimate. We don’t know what Patrick Mahomes throwing the ball to Justin Jefferson would look like in the context of flag football. In my uneducated opinion, I feel that there won’t be NFL players in the Olympics as nations will stick with their athletes that have trained hard to compete in flag football.

There is very limited play-by-play data available for flag football at this point (only the most recent Worlds) which really restricts the ability to do any sort of player-level analytics. We’ve gathered that play-by-play from the 2026 World Championships – about 6,800 plays across 84 games – so stay tuned for a closer look. A natural next step would be to track each play in detail so that there could be player evaluation and strategic decision-making, like when to go for it on 4th down. A lot of the work that has been done in the NFL could be translated over to flag football.

*Thanks for reading! Got a sport you’d like to see in Uncharted, or a hot take on NFL players at LA28? Get in touch at [info@shoreview-analytics.ca](mailto:info@shoreview-analytics.ca).*
