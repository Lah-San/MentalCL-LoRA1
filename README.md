---
library_name: peft
license: other
base_model: Qwen/Qwen1.5-0.5B-Chat
tags:
- llama-factory
- lora
- generated_from_trainer
model-index:
- name: train_2025-09-12
  results: []
---

<!-- This model card has been generated automatically according to the information the Trainer had access to. You
should probably proofread and complete it, then remove this comment. -->

# train_2025-09-12

This model is a fine-tuned version of [Qwen/Qwen1.5-0.5B-Chat](https://huggingface.co/Qwen/Qwen1.5-0.5B-Chat) on the mental_selected_list_24676 dataset.

## Model description

More information needed

## Intended uses & limitations

More information needed

## Training and evaluation data

More information needed

## Training procedure

### Training hyperparameters

The following hyperparameters were used during training:
- learning_rate: 5e-05
- train_batch_size: 16
- eval_batch_size: 8
- seed: 42
- optimizer: Use OptimizerNames.ADAMW_TORCH with betas=(0.9,0.999) and epsilon=1e-08 and optimizer_args=No additional optimizer arguments
- lr_scheduler_type: cosine
- num_epochs: 15.0

### Training results



### Framework versions

- PEFT 0.15.2
- Transformers 4.55.0
- Pytorch 2.9.0.dev20250828+cu128
- Datasets 3.6.0
- Tokenizers 0.21.1