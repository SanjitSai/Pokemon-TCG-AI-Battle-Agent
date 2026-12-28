# Pokémon TCG AI Battle Agent
 
An autonomous agent that plays the Pokémon Trading Card Game, built for Kaggle's [The Pokémon Company - PTCG AI Battle Challenge Playground](https://www.kaggle.com/competitions/the-pokemon-company-ptcg-ai-battle-challenge-playground).
 
## Results
 
| Metric | Result |
| --- | --- |
| Highest leaderboard score | **1052** |
| Best rank | **95 of 2,238** (top 5%) |
 
The leaderboard is a live skill rating. New agents start at 600, and the score moves as they play other entrants, so these figures are my peak rather than a fixed final score.
 
## The problem
 
Each entry pairs a 60-card deck with a Python agent. Kaggle runs it in best-of-three matches against other participants' agents.
 
What makes it hard:
 
- **Hidden information:** the opponent's hand and both players' prize cards are unknown.
- **Randomness:** card draws and coin flips mean a good decision can still lose.
- **Long action sequences:** one turn can combine playing cards, attaching Energy, evolving, retreating and attacking, and the order matters.
- **Strict legality:** an invalid move, exception or timeout forfeits the match.
- **Noisy feedback:** a rating reflects the opponents drawn as well as the agent's strength.
 
<!--
## Approach
Fill in, then delete the comment markers so this section shows on GitHub.
 
- **Decision policy:** (rule-based / search / learned / hybrid, and how it picks a move)
- **Hidden information:** (how the agent handles the unseen hand and prizes)
- **Local evaluation:** (opponents used, number of games, win rate)
- **What moved the score:** (for example, the change that took it from 930 to 1052)
 
## Repository structure
(list the files you actually push)
-->
 
## Running the agent
 
1. Join the competition on Kaggle and accept its rules.
2. Download the competition files, which include the simulator:
 
   ```bash
   kaggle competitions download -c the-pokemon-company-ptcg-ai-battle-challenge-playground
   ```
 
3. Place the simulator files alongside the agent code, following Kaggle's sample submission.
 
## Data and trademarks
 
The simulator, card data and deck list are not included here, because competition materials are covered by Kaggle's competition rules.
 
This is an independent competition entry. It is not affiliated with or endorsed by The Pokémon Company. Pokémon and related names are trademarks of their respective owners.
 
## Author
 
**Sanjit Sai Kolla** · [Portfolio](https://sanjitsai.github.io/) · [GitHub](https://github.com/SanjitSai) · [LinkedIn](https://linkedin.com/in/saisanjit)
