# Markov Chain Number Predictor

After watching Kiddy Kene's YouTube video: [Creating an AI to Predict People's Thoughts](https://youtu.be/cZe-WCyCflM), I was curious how Markov chains would fare against other approaches to predict human-generated pseudo-randomness. How effectively would Markov chains tell patterns in the numbers that humans type in when they try to be random?

## Results:

| Strategy  | Accuracy |
|----------|-------|
| Random numbers | ~1% |
| 1-gram Markov chain | ~1.2% |
| 2-gram Markov chain | ~1.3% |
| Most common number | ~2.4% |
| YouTuber's strategy | ~11% |

While both Markov models comfortably beat random guessing (~1%), both were a far cry from the baseline of always guessing the most common number (~2.4%) and the YouTuber's approach (~11%).
With only ~20,000 numbers across 101 possible values, the 2-gram model is very sparse, (most two-number pairs occur only once) so it often falls back to the 1-gram model.

## How it works:
- Most common number: picks the most frequent number in the training set (in this case 12) and guesses this every time.
- 1-gram model: given the last number, predict the most frequent number that followed it in training.
- 2-gram model: given the last two numbers, predict the most frequent successor of that pair. If the pair was never seen in training, it falls back to the 1-gram model.

## GUI
An interactive guessing game where the goal is to make the model's accuracy as low as possible.
Limitation: the model is deterministic, so a user who understands this can systematically avoid the model's predicted number.
