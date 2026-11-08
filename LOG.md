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
- Problem: first tried a for loop over the events, and counted with == instead of !=, which gave the same-charge count (117,965); switched to a mask (mu.nMuon == 2, then charge[:, 0] != charge[:, 1]) and summed it with ak.sum

## Nov 8
- Did: dimuon mass of the 371,508 opposite-charge pairs (first 1M events) with both formulas: B = from pt, eta, phi (m² ≈ 2·pt1·pt2·[cosh(Δη) − cos(Δφ)]) and A = through px, py, pz, E (converted to float64 first)
- Result: first five masses agree (A: 27.92, 113.65, 1.59, 23.72, 0.74 GeV; B: 27.9, 114, 1.57, 23.7, 0.696 GeV); in the J/ψ region (2.9–3.3 GeV) B comes out lower than A by a median of 7.74 MeV; over all pairs the median |A − B| is 0.0012 GeV
- Did: spectrum with 400 log-spaced bins from 0.25 to 300 GeV, log axes: 369,794 of the 371,508 pairs are inside the range; peaks labelled and saved as plots/spectrum_1M.png. Visible: ρ/ω, φ, J/ψ, ψ(2S), Υ (as one peak) and Z, plus the broad hump near 30 GeV; η only barely visible
- Did: J/ψ window zoom, 2.9 to 3.3 GeV in 5 MeV bins: 35,885 pairs, peak near 3.1 GeV (highest bin about 2000 events), saved as plots/jpsi_zoom_1M.png
- Did: saved pairs_1M.npz (mass, pt1, pt2, eta1, eta2) so the fits can use it
- Next: J/ψ fit (Gaussian + line, 2.9–3.3 GeV, 5 MeV bins), Z fit, central vs forward, then the chunked loop on the full file
