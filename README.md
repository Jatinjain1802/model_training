# Qwen3.5 Vision Fine-Tuning Notebook

This repository contains a Google Colab notebook for experimenting with vision-language model fine-tuning using **Unsloth** and **Qwen3.5-0.8B**.

The notebook's example task is handwritten mathematical formula recognition: given an image of a formula, the model is trained to produce a machine-readable LaTeX representation.

## Repository contents

```text
.
├── README.md
└── nb/
    └── Qwen3_5_(0_8B)_Vision.ipynb
```

## Notebook workflow

The notebook walks through the following stages:

1. **Environment setup** — installs the notebook's pinned/selected training dependencies, including PyTorch, Transformers, TRL and Unsloth.
2. **Model loading** — loads `unsloth/Qwen3.5-0.8B` with Unsloth's vision model interface.
3. **Parameter-efficient adaptation** — configures LoRA adapters, including vision and language components.
4. **Dataset preparation** — uses the Unsloth sample of the LaTeX OCR dataset. The source notebook links to the larger `linxy/LaTeX_OCR` dataset.
5. **Fine-tuning** — prepares and trains the vision-language model on image-to-LaTeX examples.
6. **Inference and saving** — demonstrates running the adapted model and exporting the trained adapter/model artifacts.

## Run in Google Colab

1. Open [Qwen3_5_(0_8B)_Vision.ipynb](nb/Qwen3_5_(0_8B)_Vision.ipynb) in GitHub.
2. Choose **Open in Colab** (or upload the notebook to Google Colab).
3. Select a GPU runtime. The notebook introduction recommends a free Tesla T4 instance; availability and memory limits depend on Colab.
4. Run the cells in order, reviewing the dataset and training configuration before starting a training run.

The notebook installs its own dependencies. A local environment is possible, but should follow the current [Unsloth installation guide](https://unsloth.ai/docs/get-started/install) and the versions used in the notebook.

## Dataset and model references

- Model: [unsloth/Qwen3.5-0.8B](https://huggingface.co/unsloth/Qwen3.5-0.8B)
- Sample dataset: [unsloth/LaTeX_OCR](https://huggingface.co/datasets/unsloth/LaTeX_OCR)
- Full dataset: [linxy/LaTeX_OCR](https://huggingface.co/datasets/linxy/LaTeX_OCR)
- Training framework: [Unsloth](https://github.com/unslothai/unsloth)

## Notes and limitations

- This repository currently contains a notebook-based experiment, not a packaged inference API or deployed application.
- GPU-backed execution is required for practical fine-tuning; runtime type, VRAM, package compatibility and training time can vary.
- Review dataset licensing and usage terms before redistributing data or resulting model weights.
- Training output and metrics should be taken from an actual completed notebook run. The presence of a notebook does not by itself establish a benchmark or production-ready model.
- The notebook includes third-party Unsloth material and references. Retain the upstream license and attribution notices when reusing or distributing that material.

## License

No separate repository-level license is declared here. Check the notebook's upstream licensing notices and the relevant model and dataset terms before reuse.
