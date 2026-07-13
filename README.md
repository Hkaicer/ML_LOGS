# ML_LOGS

Notebooks where I try to teach a model the difference between normal network traffic and someone poking at your ports. All of it runs on public datasets, so you can clone this and follow along without needing my data or anyone else's.

The question underneath every notebook here is the same one. You have a huge pile of network flows, almost all of it boring, and somewhere in there a tiny fraction is an attack. How do you find it? I go at it two ways, with labels and without.

![Pipeline diagram. Public datasets feed a preprocessing step, which splits into two tracks. An unsupervised track uses Isolation Forest and an ensemble of outlier scorers. A supervised track uses XGBoost. Both feed an evaluation step measuring precision, recall and the confusion matrix.](docs/pipeline.svg)

## The notebooks

| Notebook | What happens in it |
|---|---|
| `Cysec-Data_Isolation-Forest(Unsuppervised).ipynb` | Isolation Forest on a Kaggle threat detection log set. No labels, the model flags whatever looks weird and I check if it was right afterward |
| `IF-CIC_FlowMeter.ipynb` | Same idea on CICFlowMeter network flows, with feature cleaning and model persistence so you can reuse the trained detector |
| `IF-Ensemble_Cybersecurity_Dataset.ipynb` | Instead of trusting one detector, I combine several and let them vote. One weird opinion is noise, three is a signal |
| `XGBoost-CICFlowMeter_out.ipynb` | The supervised counterpart. XGBoost sorts flows into ten classes, from Benign to Worms, with class weights so the rare attacks do not get drowned out |

## Two ways to catch an attack

### Without labels

Real life rarely hands you a neatly labelled dataset. Usually you just have traffic and a hunch that something is off. That is where Isolation Forest earns its keep. It learns what normal looks like and scores everything by how far it strays. The catch is that weird does not always mean hostile, so a good chunk of the work is separating true anomalies from things that are merely unusual.

The ensemble notebook takes this further. One outlier detector on its own is twitchy. Put a few of them in a room and only act when they agree, and the false alarms drop.

### With labels

When you do have labels, you can be far more precise about it. The XGBoost notebook treats detection as a ten class sorting problem on the UNSW style attack categories. The interesting part is not the accuracy number, which is easy to inflate. It is the split. I group flows by source IP so the test set contains machines the model has never seen, otherwise you are just measuring how well it memorised. There is also a label shuffle check sitting in the code for when a score looks too good to be true.

## Running them

You need the datasets first. They are public but too big to live in git, so grab them and drop them in a `data` folder next to the notebooks.

- CICFlowMeter output, the network flow CSVs used by the CIC and XGBoost notebooks
- A cybersecurity threat detection log set from Kaggle for the Cysec notebook

Then set up the environment.

```bash
python -m venv .venv
.venv\Scripts\activate        # source .venv/bin/activate on Linux
pip install -r requirements.txt
jupyter lab
```

Each notebook points at `data/your_file.csv` at the top. Change that one line to match where you put things and run the cells in order.

## A word on the data

Everything here is public. No production traffic, no internal hosts, nothing that belongs to anyone I have worked with. If you fork this and point it at real logs, keep that data out of the notebook outputs before you ever push. Cleared outputs are your friend.
