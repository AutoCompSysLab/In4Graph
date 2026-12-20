<div align="center">

# In4Graph: Incremental Global-Temporal 4D Scene Graph Generation for Dynamic Human Environments

### AAAI 2027

**[Jaewon Bae](https://jaewonbae.github.io/)<sup>1</sup>, [Ue-Hwan Kim](https://uehwan.github.io/people/Ue-Hwan-Kim/)<sup>1,&dagger;</sup>**  
<sup>1</sup>Gwangju Institute of Science and Technology (GIST)  
<sup>&dagger;</sup>Corresponding author

</div>

<div align="center">
<img src="https://img.shields.io/badge/AAAI-2027-4b44ce">
<a href="https://autocompsyslab.github.io/In4Graph/">
<img src="https://img.shields.io/badge/Project-Page-2ea44f">
</a>
<a href="https://arxiv.org/abs/2612.04994">
<img src="https://img.shields.io/badge/arXiv-PDF-b31b1b">
</a>
<a href="https://huggingface.co/datasets/jaewonbae/Virtual4DSG">
<img src="https://img.shields.io/badge/Dataset-Hugging%20Face-FFD21E">
</a>

</div>

---
<p align="center">
  <img src="image/teaser.svg" width="90%">
</p>

**In4Graph** is a dual-branch framework for **incremental global-temporal 4D scene graph generation**: from streaming 3D observations, it updates a persistent **global scene graph** while predicting frame-wise **temporal human-object relations**.

We also introduce **Virtual4DSG**, a benchmark with paired global and temporal relation annotations in dynamic human environments.

---

## Demo

https://github.com/user-attachments/assets/68e43e7c-a865-4a46-a64c-f77491a68669

---

## News

- **[2026/12]** Virtual4DSG dataset released on [Hugging Face](https://huggingface.co/datasets/jaewonbae/Virtual4DSG).
- **[2026/12]** In4Graph is accepted to **AAAI 2027** 🎉

---

## Code

The code for dataset preprocessing and for training and evaluating In4Graph will be released soon.

---

## Acknowledgements

Parts of our code are adapted from [3DSSG](https://github.com/ShunChengWu/3DSSG) and [continual-skeletons](https://github.com/LukasHedegaard/continual-skeletons). We thank the authors for their excellent work.

## License

The code is licensed under [CC BY-NC-SA 4.0](LICENSE). It includes code adapted from [3DSSG](https://github.com/ShunChengWu/3DSSG) (CC BY-NC-SA 4.0) and [continual-skeletons](https://github.com/LukasHedegaard/continual-skeletons) (Apache 2.0). The Virtual4DSG dataset is licensed separately under CC BY 4.0.

## Citation

If you find our work useful, please cite:

```bibtex
@misc{bae2026in4graph,
  title         = {{In4Graph}: Incremental Global-Temporal {4D} Scene Graph Generation for Dynamic Human Environments},
  author        = {Bae, Jaewon and Kim, Ue-Hwan},
  year          = {2026},
  eprint        = {2612.04994},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2612.04994},
  note          = {Accepted to AAAI 2027}
}
```
