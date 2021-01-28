In the briefest overview, ShenjingCat consists of three main part:
1. PyTorch Native CNN - CNN training and inference using native PyTorch
2. SNN - SNN Inference using catSNN package
3. CQ Training - The near-lossless transfer learning algorithm for rate encoded SNN. 

## CNN
CNN is supported natively by PyTorch.

## SNN
The SNN currently supports the following layers:

* Dense Layer
* 2D Convolutional Layer
* 2D Average Pooling Layer

## Transfer weights from CNN to SNN
Weights from a trained CNN can be transferred to the SNN. The built-in transfer function `transfer_model(src, dst, quantize_bit=32)` in `src/transfer.py` only provides basic transferring based on the state_dict of two models  with **same** network structure. For models with different and more complex structures, you may need to write your own transfer function.

