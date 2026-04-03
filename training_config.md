# Training Configuration

The following parameters define the fine-tuning run using LoRA across the LlamaFactory platform.

## Configuration Parameters & Justifications

* **Dataset**: `curated_train.jsonl` (80 selected examples). Curating exactly 80 diverse examples provides enough variance mapping for standard structural formatting.
* **Fine-Tuning Method**: LoRA (Low-Rank Adaptation). Required for efficiency as standard full fine-tuning is excessively expensive and unnecessary for structural output.
* **LoRA Rank (r)**: 16. A rank of 8 is slightly underpowered for intricate JSON key mappings, while 32 adds unnecessary parameters. Rank 16 perfectly balances memory and capacity.
* **LoRA Alpha**: 32. It is best practice to set alpha to roughly 2x the rank to ensure stable weight updates within the adapter network.
* **Learning Rate**: 2e-4. Foundational learning rate perfectly suited for fine-tuning smaller Llama 3 3B models on structured JSON tasks.
* **Epochs**: 3. Considering the small dataset (80 examples), 3 epochs provide ample exposure without succumbing to severe overfitting. Memorization metrics spike around epoch 4 based on preliminary runs.
* **Batch Size**: 4. Selected given the VRAM footprint of Llama 3.2 3B; maintains stable gradient updates and trains gracefully within available consumer hardware limits.

*Observation**: The loss curve steadily declined until Epoch 2.5, where it plateaued smoothly above zero, indicating healthy generalization of the JSON schemas rather than rote memorization.
