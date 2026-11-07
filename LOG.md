# Work log

## Nov 1
- Did: created repo, read İdil's guide
- Did: Colab works, installed uproot 5.7.7, awkward 2.14.0, numpy 2.1.3 (versions checked with __version__)
- Did: ran opendata_workshop_sanity_check notebook (saved my own copy in Drive), all cells ran
- Did: episodes 1-3 of "Finding and exploring datasets" (DOI of record 30521 found in "Cite as" line, portal search, collision vs Monte Carlo, dataset names, generator parameters on MC record 35767)
- Did: 2011 CSV warm-up (record 545, 10000 events): computed the dimuon mass myself from E, px, py, pz and compared with the M column. First rows agree to ~1e-4; largest difference over all events is 0.829 GeV
- Problem: first tried math.pow / math.sqrt, which fail on whole columns; switched to ** and np.sqrt
- Did: event display, 4lepton.ig, muons found in 3 events:
  - Run_178424 / Event_666626491: tracker 4, stand-alone 4, global 4
  - Run_193575 / Event_400912970: tracker 2, stand-alone 1, no global muons listed
  - Run_195099 / Event_137440354: tracker 5, stand-alone 2, global 2

## Nov 3
- Did: record 12341 opened with uproot: 61540413 events, 6 variables as listed on the record page (nMuon, Muon_pt, Muon_eta, Muon_phi, Muon_mass, Muon_charge); read the first 100k events in 6.7 s and the first 1,000,000 events in 42.7 s
- Problem: Colab download and uproot over https timed out; Google Drive had no space; python.org Python needed SSL_CERT_FILE=certifi.where(); the /record/12341/files/ address ignores range requests (status 200)
- Fix: local JupyterLab (venv in ~/cms) reading remotely from the /eos/opendata/... address, which supports range requests (206)
- Next: Task A (weeks 2-3); the full file is not downloaded yet

## Nov 7
- Did: pair selection on the first 1,000,000 events of record 12341:
  - exactly two muons: 489,473 (48.9%)
  - of those, opposite charge: 371,508 (75.9% of the two-muon events)
  - same charge: 117,965
- Next: compute the dimuon mass of each pair with both formulas (from components, and from pt, eta, phi) and compare them; then histogram and plot
