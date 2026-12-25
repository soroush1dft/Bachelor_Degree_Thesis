# Bachelor_Degree_Thesis

The notebook from my bachelor's thesis: forecasting the price of one stock with a stacked LSTM network in Keras. Four small notebooks from later courses are stored here as well.

## What is inside

| Notebook | What it does |
|---|---|
| `Daftarian_IR_stockmarket-Khalij.Fars_acs-tadilshode.ipynb` | The thesis notebook: stock price forecasting with stacked LSTMs. See the next section. |
| `Birthday_Paradox.ipynb` | Chance that at least two of n people share a birthday, with the approximation 1 − e^(−n(n−1)/(2·365)). Cryptography coursework. |
| `DifferentialsFinder_third_attempt.ipynb` | Searches for differential characteristics of a small substitution-permutation cipher, using the difference distribution table of its S-box. Cryptography coursework. The search over five rounds was too slow and is not finished. |
| `THE_CHINESE_REMAINDER_THEOREM.ipynb` | Unfinished draft. The finished notebook is in [Discrete-Mathematics-Number-Theory-and-Cryptography](https://github.com/soroush1dft/Discrete-Mathematics-Number-Theory-and-Cryptography). |
| `Untitled9.ipynb` | Counts the most frequent words in *Alice's Adventures in Wonderland* and *Through the Looking-Glass* and uses cosine similarity to decide which of the two books a given text is closer to. The two book files are not in this repository. |

## The thesis notebook

**Data.** Daily prices of the ticker `Khalij.Fars` on the Iranian stock market, from 16 April 2013 to 9 February 2021 (1,769 trading days). The notebook reads them from the file `Khalij.Fars_acs.csv`, which is not in this repository.

**Steps.**

1. Take the closing price of every day and scale it to the range 0 to 1.
2. Use the first 65% of the days for training and the rest for testing.
3. Cut the series into windows of 100 days. The model sees one window and has to predict the next day.
4. Train a network with two stacked LSTM layers (128 and 64 units) and two dense layers (16 units and 1 unit), with mean squared error as the loss and the Adam optimiser.
5. Predict the training and the test days and plot them against the real prices.
6. Forecast the 30 days after the end of the data by feeding each prediction back into the model.

The output saved in the notebook comes from several runs. For example, the printed model summary still shows an older version of the network (three LSTM layers with 50 units each). The notebook is kept as it was and is not a careful evaluation of the model.

## What you need to run it

- Python 3 with TensorFlow and Keras (the notebook ran on TensorFlow 2.4.1), pandas, NumPy, scikit-learn and matplotlib.
- The notebook was written for Google Colab and loads the data file with Colab's upload dialog. To run it elsewhere, replace that cell with a normal file path.
- A CSV file with daily prices in the same format (columns such as `<DTYYYYMMDD>` and `<CLOSE>`).
- `Untitled9.ipynb` also needs NLTK and the two book text files. `DifferentialsFinder_third_attempt.ipynb` needs NumPy, and its last part tries CuPy on a GPU.

## Status

This is student work, kept for reference and not maintained. The forecast is a study exercise and not a trading tool.
