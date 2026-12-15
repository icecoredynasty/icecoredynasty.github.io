---
categories:
- league
date: 2026-12-06
excerpt: "IceCore is entering a new phase of development. Automated data, new management tools and a roadmap for IceCore 2 are all part of a bigger ambition: building a more realistic, transparent and sustainable dynasty league."
featured: false
label: LEAGUE UPDATE
league: League 1
image: /assets/images/journal/one-month-in.jpg
season: 2026--27
section: League News
title: "The IceCore Technical Boom: Building the Future of Our Dynasty"
---

IceCore is still in its first season, but this season has always been about more than competition. It has also been a testing ground — a chance to learn how Yahoo works, identify its limitations and build the processes needed to support a long-term dynasty league.

We are now entering a new phase of development.

Our goal is to make IceCore increasingly automated, improve the accuracy and availability of league data, and bring the overall experience closer to the way professional hockey franchises operate. Until now, many updates required manual work or AI-assisted processing. That was time-consuming, and handling larger datasets could occasionally lead to inconsistencies. We have therefore started moving these processes to dedicated scripts and automated data collection.

This is not just about convenience. It is about building reliable systems that can support IceCore for years to come — and preparing the foundations for **IceCore 2**.

## 1. New Technology — Already Taking Shape

### The IceCore Value Board

The [Value Board](https://icecoredynasty.com/bonus/) now updates automatically every 10 minutes. Player values and related calculations are refreshed regularly, making the information much more accessible throughout the season.

This is currently running in **test mode**. If you notice an incorrect value or anything that does not look right, please let the commissioners know.

### Automated Salary Cap Monitoring

The [Salary Cap page](https://icecoredynasty.com/cap/) is also updated every 10 minutes.

Alongside payroll information, we are testing a new roster-compliance feature that checks whether a team has an occupied technical BN slot. This is a **BETA function**, and its purpose is to help identify roster issues before they become bigger problems.

If a team exceeds the salary cap or occupies the restricted technical slot, the commissioners receive an email notification so they can contact the GM and allow time for the issue to be addressed. In the future, we may also introduce direct notifications to the affected GM.

### IceCore Statistics

The new [IceCore Stats](https://icecoredynasty.com/stats/) section brings player performances, fantasy lineups, team rankings and waiver-watch information directly to the website.

The data is pulled from Yahoo and NHL and presented in one place, making it easier to follow the best individual performances and the teams leading the way. This is only the beginning — additional statistical features and league insights will follow.

### Online Keeper & GM Portal

One of the biggest practical improvements is the new [IceCore Login](https://icecoredynasty.com/login/) portal.

The process is deliberately simple: each GM will receive an individual password from the commissioners and can use it to log in. Inside the portal, GMs can:

- Select their keepers directly from their team.
- Check whether their selections comply with the league rules.
- See the calculated keeper budget, including applicable bonuses.
- Add or update GM highlights and other team information.
- Submit their selections and information directly to the IceCore website.
- Change their password whenever needed.

Keeper selections remain private and editable until the deadline. Once the deadline passes, the confirmed keepers will be published on the website in the individual team cards. GM highlights and other profile information will also be saved to the relevant team card.

Managers who prefer the existing method can still submit their keepers through Yahoo PM. However, they will remain responsible for checking eligibility and calculating the correct salaries themselves.

## 2. Preparing for future — Proposals for Discussion

The current season will be completed **without any changes to the existing rules**. Everything below is being presented early so that managers have enough time to discuss the ideas, understand their implications and provide feedback before any decisions are made for the next season.

The objective is to improve gameplay, increase flexibility and make the league more closely resemble NHL roster management — while preserving fair competition and respecting the decisions managers have already made when building their franchises.

### 1. Additional Injury Reserve Slots

The proposal is to add **two IR slots** alongside the existing three IR+ slots.

The new IR slots would be intended for short-term injuries, not as a way to accumulate long-term injured players. Players placed in these IR slots would continue to count against the IceCore salary cap. This would follow the treatment of regular IR rather than the cap relief associated with IR-LT.

This would give managers more flexibility when dealing with injuries without creating unlimited salary relief.

### 2. A Technical BN Slot

A dedicated technical BN slot could significantly improve roster management and gameplay.

It would be used temporarily for transactions where Yahoo's roster restrictions make normal moves difficult. For example:

- A GM could replace an injured player with an NA prospect without having to drop another rostered player immediately.
- During a 3-for-2 trade, the slot could temporarily accommodate the additional player while the roster is being reorganised.
- If a player gets injured during a game and is already locked, the GM could claim a replacement from waivers. Once Yahoo updates the injured player's status, the injured player could be moved to IR+ and the replacement moved from BN into the active lineup.

The intention is to give managers a practical way to maintain a full 20-player active roster while transactions are being processed.

A script would monitor the technical slot and immediately flag any violation, both on the website and through an email alert to the commissioners. The slot would have to be cleared once the transaction is completed and the roster correctly organised. In the event of a rule violation, a warning will be issued, and the commissioner may remove a player who was added and exceeds the limit, or a temporary ban on roster changes.

The additional technical slot would also free up one place during the draft. After the draft, managers would still need to organise their rosters within the required 20-player structure.

### 3. Minimum Player Salary — 1 Coin

The current minimum salary in IceCore is zero. We propose introducing a **minimum salary of 1 Coin**, following the NHL principle that players are not entirely free to carry.

A rookie would still enter the league with a salary of zero immediately after the draft. However, if a GM signs that player to the NA farm, the player would receive the minimum salary of 1 Coin.

This would also make it slightly more difficult to accumulate large numbers of players in injury reserve slots without considering their salary impact.

### 4. A More Structured Rookie Draft

The rookie draft still needs a clearly defined process. The proposal is to begin it the day after the real NHL Rookie Draft, with each GM receiving **one full day to make their selection**.

This should give everyone enough time to make an informed choice, especially during the summer holiday period.

The draft order would follow the existing IceCore rules. Each GM would announce their selection in the Yahoo league chat, and the commissioner would add the selected player to the GM's protected-player list on the IceCore website.

**A separate approach is proposed for rookies who are not yet available in Yahoo at the beginning of the season.**

Instead of forcing these players into the regular keeper list during the preseason draft, they would remain protected rights belonging to the GM who selected them. This makes more sense because keepers are intended to be players retained from the previous season, and several newly drafted NHL rookies may not even be available in Yahoo yet.

The selected rookie would not occupy a regular keeper or draft roster slot. The GM could decide whether to keep the player, trade him after the draft or use the freed-up draft spot to acquire another player, for example for the NA farm.

The protected rookie would then need to be added to the GM's Yahoo team by the first Yahoo matchup. Otherwise, the protection rights would expire. If the player has not yet been added to Yahoo, the rights would remain valid, with the website script monitoring his availability.

To avoid accidental autodraft selections, the proposed approach is to set protected rookies' pre-draft values to zero. If a protected player nevertheless ends up on another team's roster, the commissioner would remove him without compensation.

**The key principle is flexibility:** managers should decide for themselves how to handle their rookies, rather than being forced to carry a player on their roster during the draft. A GM could keep the rookie, trade him or use the extra draft opportunity to strengthen another part of the franchise.

With the additional draft flexibility, the proposal would also allow managers to protect **one to four players from their current farm**.

### 5. In-Season Salary Cap

The introduction of an in-season salary cap is already largely agreed in principle. With the technical architecture now completed, there is no major obstacle to introducing it from the next season.

The current proposal is a cap of **550 Coins**, which is 10% above the 500-Coin draft cap.

Players in IR+ and NA would not count towards the in-season cap. Once an NA player is promoted to the active roster, his salary would count as normal. In the event of a rule violation, a warning will be issued, and the commissioner may remove a player who was added and exceeds the limit, or a temporary ban on roster changes.

The cap needs to strike a balance: too low a limit would make trades difficult, while a very high limit would make the restriction practically meaningless. For context, the current average in-season payroll among teams occupying playoff positions is approximately **477 Coins**.

## 3. What Stays the Same?

Some things do not need to be changed.

- **The current season remains untouched.** All existing rules remain in force until the season is completed.
- **Scoring will not change.** No adjustments to fantasy points awarded for on-ice events are planned.
- **Fair play remains the priority.** Any future improvements must respect existing team-building decisions and maintain a level playing field.

During the season, we will also continue developing the individual team cards on the IceCore website. The long-term idea is to give GMs the ability to update parts of their own franchise profiles, including additional information, jerseys, franchise history and other details that make each team feel more like a real organisation.

## 4. Your Feedback Matters

IceCore is being built for its managers, not just for the sake of adding features. We want to make the league more engaging, more transparent and more realistic — but the people playing it should have a say in how it develops.

These proposals are being presented now so there is enough time to consider them properly before the next season. No proposal should be treated as an automatic decision.

Please take a moment to share your thoughts through the feedback form below. Your opinions will help shape the next chapter of IceCore Dynasty.

**The first season is teaching us how to build the league. The next one should show what we can make of it together.**

<div data-seagit-form="g-1796550520254-8n70xd"></div>
<script src="https://votense.com/embed.js" async></script>
