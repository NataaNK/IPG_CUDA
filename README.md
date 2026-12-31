> ### About this copy
>
> **This is not my code.** It is a snapshot of
> [huawei-noah/Efficient-Computing](https://github.com/huawei-noah/Efficient-Computing),
> by Huawei Noah's Ark Lab, kept under its original licences — the upstream README follows
> below unchanged.
>
> I copied it to run **IPG** (*Image Processing GNN: Breaking Rigidity in Super-Resolution*,
> Tian et al., CVPR 2024), which lives in `LowLevel/IPG/`, as one of the nine architectures
> evaluated in my paper on domain-specific super-resolution of film cover art.
>
> My own contribution here is small and confined to `LowLevel/IPG/`:
>
> - `exec_NATALIA.py` — a CUDA inference runner taking the test set and scale as arguments
> - `options/test_NATALIA_x4.yml` — the ×4 configuration for my cover-art test set
> - `results/` — IPG's outputs on that set
>
> The benchmark itself, the datasets and the comparison against the other eight models are in
> **[CoverSR-Optimization](https://github.com/NataaNK/CoverSR-Optimization)**.
> Paper: [doi.org/10.2139/ssrn.7075310](https://doi.org/10.2139/ssrn.7075310)

---

# Efficient Computing

This repo is a collection of Efficient-Computing methods developed by Huawei Noah's Ark Lab. 

- [Data-Efficient-Model-Compression](https://github.com/huawei-noah/Efficient-Computing/tree/master/Data-Efficient-Model-Compression) is a series of compression methods with no or little training data.
- [BinaryNetworks](https://github.com/huawei-noah/Efficient-Computing/tree/master/BinaryNetworks): Binary neural networks including [AdaBin (ECCV22)](https://arxiv.org/abs/2208.08084).
- [Distillation](https://github.com/huawei-noah/Efficient-Computing/tree/master/Distillation): Knowledge distillation methods including [ManifoldKD (NeurIPS22)](https://arxiv.org/pdf/2107.01378.pdf) and [VanillaKD (NeurIPS23)](https://arxiv.org/abs/2305.15781).
- [Pruning](https://github.com/huawei-noah/Efficient-Computing/tree/master/Pruning): Network pruning methods including [GAN-pruning (ICCV19)](https://arxiv.org/abs/1907.10804), [SCOP (NeurIPS20)](https://arxiv.org/abs/2010.10732), [ManiDP (CVPR21)](https://openaccess.thecvf.com/content/CVPR2021/papers/Tang_Manifold_Regularized_Dynamic_Network_Pruning_CVPR_2021_paper.pdf), and [RPG (NeurIPS23)](https://proceedings.neurips.cc/paper_files/paper/2023/hash/040ace837dd270a87055bb10dd7c0392-Abstract-Conference.html).
- [Quantization](https://github.com/huawei-noah/Efficient-Computing/tree/master/Quantization): Model quantization methods including [DynamicQuant (CVPR22)](https://openaccess.thecvf.com/content/CVPR2022/html/Liu_Instance-Aware_Dynamic_Neural_Network_Quantization_CVPR_2022_paper.html).
- [Self-supervised](https://github.com/huawei-noah/Efficient-Computing/tree/master/Self-supervised): self-supervised learning including [FastMIM](https://arxiv.org/pdf/2212.06593.pdf) and [LocalMIM (CVPR23)](https://arxiv.org/abs/2303.05251).
- [TrainingAcceleration](https://github.com/huawei-noah/Efficient-Computing/tree/master/TrainingAcceleration): Accelerating neural network training via [NetworkExpansion (CVPR23)](https://openaccess.thecvf.com/content/CVPR2023/papers/Ding_Network_Expansion_for_Practical_Training_Acceleration_CVPR_2023_paper.pdf).
- [Detection](https://github.com/huawei-noah/Efficient-Computing/tree/master/Detection): Efficient object detectors including [Gold-YOLO (NeurIPS23)](https://arxiv.org/abs/2309.11331).
- [LowLevel](https://github.com/huawei-noah/Efficient-Computing/tree/master/LowLevel): Efficient low level vision models including [IPG (CVPR24)](https://openaccess.thecvf.com/content/CVPR2024/papers/Tian_Image_Processing_GNN_Breaking_Rigidity_in_Super-Resolution_CVPR_2024_paper.pdf).
