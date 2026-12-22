# The Locked House

**Three human detectives race an AI to solve a murder.** The AI may only accuse someone once the evidence logically proves it.

*Rumah Terkunci* is a deduction game in Python. One suspect lies, the police may have arrested the wrong person, and the body may have been moved.

![The game board in round 2: nine rooms, three detectives and the AI, and the actions available to detective 3](docs/images/game.png)

## Two AI detectives, one answer

| | v1 | v2 |
|---|---|---|
| Knowledge | Propositional, evidence hand-coded | First-order logic, 18 general rules |
| Inference | Model checking over 64 worlds | Resolution |
| Movement | BFS | A* |
| Time per knowledge update | **0.005 ms** | 61 ms |
| Wrong accusations, playing alone | 0% | 0% |

The two versions reached the same conclusion in all **4,257** knowledge updates we compared. v2 is much slower. What it buys is generality: a new kind of evidence is a new fact, not a new hand-written function.

## Is it a fair opponent?

Results over 300 generated cases, against a team of three bots:

| Team strategy | Team wins | Team accuses wrongly | AI wins | Goes to trial |
|---|---|---|---|---|
| Careful: accuse when one answer is left | 51.3% | 8.7% | 14.0% | 26.0% |
| Rash: guess when two are left | 45.7% | 19.0% | 9.3% | 26.0% |

Our early bots could see where clues were hidden, which inflated the team's win rate. The bots above only know what a human player would know.

Never guessing has a cost. Playing alone, the AI solves 24.7% of cases before the trial and accuses nobody wrongly. A version that guesses solves 32.0%, but accuses the wrong answer 36.7% of the time.

## Run it

```bash
pip install -r requirements.txt
streamlit run app.py          # play
python simulasi.py 50         # quick comparison; leave out 50 for all 300 cases
python uji_konsistensi.py     # check that v1 and v2 agree
python uji_planning.py        # check A* against BFS
```

The engine and both agents use only the Python standard library. Streamlit is needed for the interface.

## Limits

- The win rates come from bots, not people. Bots share notes perfectly and never misread a clue.
- The house, suspects and weapons are fixed: 4 × 4 × 4 = 64 possible answers.

The rules, a file-by-file guide and how to add your own detective are in the [Indonesian guide](docs/panduan.id.md).

## Team

Artificial Intelligence (AFL 2), Universitas Ciputra Surabaya.

- **Dharma** ([@HDSH-Dharma](https://github.com/HDSH-Dharma)): team lead, AI detectives, logic and planning
- **Alvaro Grevi Kumesan** ([@grevikumesan](https://github.com/grevikumesan)): game engine and interface
- **Jason Christopher**: baselines, replay and evaluation
