# Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation

<div align="center">

<strong>Xu He</strong><sup>1,†</sup>&ensp;
<strong>Runqi Wang</strong><sup>2,†</sup>&ensp;
<strong>Hejia Chen</strong><sup>2</sup>&ensp;
<strong>Jiaming Zhang</strong><sup>3</sup>&ensp;
<strong>Haoxian Zhang</strong><sup>2,‡</sup>&ensp;
<strong>Songlin Tang</strong><sup>2</sup>
<br>
<strong>Changyuan Zheng</strong><sup>1</sup>&ensp;
<strong>Yifan Xu</strong><sup>3</sup>&ensp;
<strong>Minghong Cai</strong><sup>4</sup>&ensp;
<strong>Liyang Chen</strong><sup>1</sup>&ensp;
<strong>Yiran Qiao</strong><sup>5</sup>&ensp;
<strong>Pengfei Wan</strong><sup>2</sup>&ensp;
<strong>Zhiyong Wu</strong><sup>1,4,✉</sup>

<p>
<sup>1</sup> Tsinghua University &ensp;
<sup>2</sup> KlingAI Research &ensp;
<sup>3</sup> Nanjing University<br>
<sup>4</sup> The Chinese University of Hong Kong &ensp;
<sup>5</sup> Institute of Computing Technology, Chinese Academy of Sciences
</p>

<p><sup>†</sup> Equal contribution &ensp; <sup>‡</sup> Project lead &ensp; <sup>✉</sup> Corresponding author</p>

<p>
  <a href="https://arxiv.org/abs/2611.41909"><img src="https://img.shields.io/badge/arXiv-2611.41909-b31b1b" alt="arXiv: 2611.41909"></a>
  <a href="https://hjrphoebus.github.io/Semantic-Forcing/"><img src="https://img.shields.io/badge/Project-Page-426b9b" alt="Project page"></a>
  <a href="https://github.com/KlingAIResearch/Semantic-Forcing/stargazers"><img src="https://img.shields.io/github/stars/KlingAIResearch/Semantic-Forcing?style=social&amp;v=2" alt="GitHub stars"></a>
</p>

<p>🔥 For more video results, visit our <a href="https://hjrphoebus.github.io/Semantic-Forcing/"><strong>project page</strong></a>.</p>
<p>🙏 If you find our work helpful, please consider giving us a ⭐ star.</p>

</div>

## 💡 TL;DR

**Generate a continuous video stream and guide its evolution with new text instructions at any time.**

Semantic Forcing couples an **autoregressive LM planner** for online visual semantic planning with a **causal diffusion renderer** in a parallel streaming pipeline, enabling coherent cross-event transitions and within-event progression.

## 📰 News

- **[2026.12.01]** We release our [paper](https://arxiv.org/abs/2611.41909) and [project page](https://hjrphoebus.github.io/Semantic-Forcing/).

## 📝 TODO

- [x] Paper and project page
- [ ] Data curation and annotation pipeline
- [ ] EventVid dataset
- [ ] Training and inference code, and model weights

## 🙏 Acknowledgments

We thank [**Wan2.1**](https://github.com/Wan-Video/Wan2.1) and [**Wan2.2**](https://github.com/Wan-Video/Wan2.2) for the open-source model backbones, [**DiffSynth-Studio**](https://github.com/modelscope/DiffSynth-Studio) for the training and inference framework, and [**Self Forcing**](https://github.com/guandeh17/Self-Forcing) and [**LongLive**](https://github.com/NVlabs/LongLive) for their open-source training and inference implementations.

<a id="citation"></a>

## 🔖 Citation

```bibtex
@misc{he2026semanticforcing,
  title={Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation},
  author={Xu He and Runqi Wang and Hejia Chen and Jiaming Zhang and Haoxian Zhang and Songlin Tang and Changyuan Zheng and Yifan Xu and Minghong Cai and Liyang Chen and Yiran Qiao and Pengfei Wan and Zhiyong Wu},
  year={2026},
  eprint={2611.41909},
  archivePrefix={arXiv},
  primaryClass={cs.CV},
  url={https://arxiv.org/abs/2611.41909},
}
```
