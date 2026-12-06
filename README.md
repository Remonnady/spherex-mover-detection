# SPHEREx Sky Time Machine — moving-object detection

My contribution to Team Null Point’s NASA Space Apps Cairo project was building and evaluating a moving-object detection workflow for SPHEREx difference images.

I generated aligned FITS stacks with the team’s pipeline, tested a 5σ peak detector on synthetic data, and evaluated recovery of two known movers on real images from detectors D5 and D6. I matched positive detections within two pixels of each target’s predicted position.

| Known target | Images matched | Mean unmatched peaks per image |
|---|---:|---:|
| Barnard’s Star | 6/6 | 214.0 |
| Epsilon Indi B | 8/8 | 132.6 |

Unmatched peaks include potential artifacts and other sources. The evaluation measures recovery of known objects in these images. The included prototype exports peak candidates, and the evaluated outputs include the additional position matching step.

![Recovery results](spherex-detection-results.png)

## Run the prototype

In the team repository, install its Python dependencies, place `mover_finder.py` in `science/`, and run these commands from the repository root:

```sh
python science/fetch_cutouts.py --target barnards-star
python science/mover_finder.py --target barnards-star --threshold 5
```

The detector reads `science/output/barnards-star/stacks.fits` and writes `detections.json` in the same directory.

## Credits and links

- [Team Null Point’s original repository](https://github.com/Ahmed-Wael-01/SPHEREx-sky-time-machine)
- [My two evaluated detection outputs on the team repository](https://github.com/Ahmed-Wael-01/SPHEREx-sky-time-machine/compare/main...remon/known-mover-detections)
- Data source: [NASA/IPAC IRSA SPHEREx Archive](https://irsa.ipac.caltech.edu/Missions/spherex.html).
