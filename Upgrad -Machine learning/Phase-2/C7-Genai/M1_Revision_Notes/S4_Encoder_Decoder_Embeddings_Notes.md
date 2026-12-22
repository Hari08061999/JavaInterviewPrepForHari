# S4 – Embeddings and Vector Representation: Encoder-Decoder Architecture (Revision Notes)

Notebook: M1S4_Encoder_Decoder_Architecture.ipynb (TensorFlow/Keras). Topics: the encoder-decoder idea, building an encoder and decoder, using pretrained encoders (VGG16/ResNet50), an MNIST autoencoder, and exploring the latent space.

Legend: **[NB]** = taught in the notebook. **[Extra]** = my added background or observation, not stated in the notebook.

---

## 1. Core concept
An **Encoder-Decoder** network has two halves:

| Part | Role | Analogy |
|---|---|---|
| **Encoder** | Compresses the input into a compact representation | Summarising a book into key points |
| **Decoder** | Reconstructs an output from that compact representation | Expanding key points back into a story |

The compact representation in the middle is the **latent space / bottleneck** (also called the **embedding** or **latent vector**).

```
INPUT IMAGE -> ENCODER -> LATENT VECTOR -> DECODER -> OUTPUT IMAGE
[64x64x3]      compress   [128 values]      expand     [64x64x3]
(12,288 values)                                        (12,288 values)
```
**Key insight**: forcing information through a small bottleneck makes the network **keep only what matters**.

**Embedding / vector representation** = a list of numbers (e.g. 128 values) that captures the meaning or content of an image. Similar images should get nearby vectors. That is why this chapter sits under "Embeddings and Vector Representation".

## 2. The encoder
**What it does**: turns a high-dimensional input (an image) into a low-dimensional vector.
- **Feature extraction** (edges, textures, shapes)
- **Dimensionality reduction** (compress spatial information)

**What each depth learns**:
1. Early layers: low-level features (edges, colours)
2. Middle layers: textures, patterns
3. Deep layers: objects, concepts
4. Final layer: the compressed latent vector

### Simple encoder [NB]
```python
def build_encoder(input_shape=(64,64,3), latent_dim=128):
    inputs = layers.Input(shape=input_shape)
    # Each block: Conv2D(stride 2) -> BatchNorm -> ReLU, halving height/width
    x = Conv2D(32, 3, strides=2, padding='same')(inputs)   # 64 -> 32
    x = Conv2D(64, 3, strides=2, padding='same')(x)         # 32 -> 16
    x = Conv2D(128, 3, strides=2, padding='same')(x)        # 16 -> 8
    x = Flatten()(x)                                        # 8*8*128 = 8192 values
    latent = Dense(latent_dim, name='latent_vector')(x)     # 128-d latent vector
```
- **Stride-2 convolutions downsample** (halve the spatial size) while the number of filters grows (32, 64, 128): "smaller maps, more channels".
- **BatchNormalization** stabilises and speeds training. **ReLU** adds non-linearity.
- `Flatten` + `Dense(latent_dim)` projects to the final vector.

### Pretrained encoders (VGG16 / ResNet50) [NB]
```python
base = VGG16(weights='imagenet', include_top=False, input_tensor=inputs)   # or ResNet50
base.trainable = False                       # freeze (transfer learning)
x = GlobalAveragePooling2D()(base.output)
latent = Dense(latent_dim, name='latent_vector')(x)
```
**Benefits**: already learned rich visual features, faster training, better on small datasets, proven architectures. Frozen weights = **transfer learning** (see S3). The notebook prints total vs trainable parameters to show that only the new head is trainable.

## 3. The decoder
The **reverse** of the encoder.
- **Upsampling**: increase spatial size back to the original.
- **Feature reconstruction**: turn abstract features back into pixel values.

### Upsampling techniques
| Method | Description | When to use |
|---|---|---|
| **Transposed convolution** | Learnable upsampling with trainable filters | You want the network to *learn* how to upsample |
| **Bilinear upsampling + Conv** | Resize first, then convolve | Avoids **checkerboard artifacts** |
| **PixelShuffle** | Rearranges channels into spatial dimensions | Efficient for super-resolution |

### Simple decoder [NB]
```python
latent_inputs = Input(shape=(128,))
x = Dense(8*8*128)(latent_inputs)
x = Reshape((8, 8, 128))(x)                    # back to a spatial feature map
x = Conv2DTranspose(128, 3, strides=2, padding='same')(x)   # 8  -> 16
x = Conv2DTranspose(64,  3, strides=2, padding='same')(x)   # 16 -> 32
x = Conv2DTranspose(32,  3, strides=2, padding='same')(x)   # 32 -> 64
outputs = Conv2D(3, 3, padding='same', activation='sigmoid')(x)  # RGB in [0,1]
```
- Mirror image of the encoder: Dense -> Reshape -> three transposed convs (each doubles H and W).
- **Sigmoid** at the end because pixels are normalised to **0 to 1**.

## 4. Practical example: MNIST autoencoder
- Data: MNIST digits, scaled to **[0, 1]** (`/255.0`) and resized to **64x64** with `tf.image.resize`.
- An **autoencoder** is an encoder-decoder trained to reproduce its own input. The loss compares input vs reconstruction (**MSE** here, with the `adam` optimiser). No labels are needed (**unsupervised**).
- Architecture [NB]:
  - Encoder: `Conv2D(32) -> MaxPool(2) -> Conv2D(64) -> MaxPool(2)`
  - Decoder: `Conv2D(64) -> UpSampling2D(2) -> Conv2D(32) -> UpSampling2D(2) -> Conv2D(3, sigmoid)`
  - MaxPooling downsamples and UpSampling2D upsamples (fixed, non-learned, unlike transposed conv).

### Evaluating reconstructions
- Loss values alone aren't enough, so **visually compare original vs reconstruction** side by side.
- Good reconstruction means spatial structure and important visual patterns survive the bottleneck and the decoder has learned a meaningful inverse mapping.
- Notebook's observation: plain encoder-decoder output is **blurry and faint**. Explanation given: spatial detail is lost while downsampling and can't be perfectly recovered, so the decoder learns only an **approximate inverse**. More depth or filters improves capacity but does not restore precise localisation.
- This motivates **skip connections** (as in **U-Net**), which pass fine detail directly from encoder to decoder.

### Exploring the latent space
- The encoder outputs a representation, **not a label**. It captures shape, stroke structure and high-level patterns. Similar images tend to land in nearby regions of latent space.
- To visualise it: extract encoder outputs (`keras.Model(autoencoder.input, encoded)`), flatten, reduce to 2D with **PCA** (`PCA(n_components=2)`), and scatter-plot. Colouring points by true digit label is for interpretation only.
- **Latent interpolation**: blend two latent vectors and decode them to see smooth transitions between images. The notebook mentions this, but the code cell for it is not included.

## 5. Applications [NB]
| Application | Description |
|---|---|
| Image reconstruction | Denoising, inpainting, compression |
| Image generation | Creating new images from random samples |
| Feature learning | Unsupervised representation learning |
| Anomaly detection | Unusual inputs have a high **reconstruction error** |
| Data augmentation | Generate synthetic training data |

The architecture generalises to **U-Net** (skip connections), **Seq2Seq** models, and **image-to-image translation**.

**[Extra]** This idea leads on to **VAEs** (variational autoencoders) and diffusion/generative models. It is the bridge between classical CV (S1 to S3) and the generative AI part of the course.

## 6. Observations on this notebook [Extra: things to be aware of when re-running]
- **The MNIST autoencoder is never trained.** There is no `.fit()` call, and the reconstruction (`predict`) and PCA plot cells run on randomly initialised weights. So the "blurry, faint" reconstructions are at least partly just an untrained model, not only the downsampling effect the text describes. Add `autoencoder.fit(x_train, x_train, epochs=..., batch_size=..., validation_data=(x_test, x_test))` to see real reconstructions.
- **Channel mismatch**: the autoencoder input is 1-channel `(64,64,1)` but the final layer outputs 3 channels. Training with MSE would fail on that shape mismatch. Use `Conv2D(1, ...)` for the last layer.
- **Bottleneck size**: after two max-pools the latent map is `16x16x64 = 16,384` values, which is **larger** than the 4,096-pixel input, so it isn't actually compressing. A real bottleneck needs more downsampling or a Dense layer.
- Section numbering skips section 4, and the ASCII diagram shows a `1x1x128` latent while the code's encoder ends in a flat 128-d Dense vector. Both are cosmetic.

## Quick revision
- Encoder compresses -> latent vector (embedding). Decoder expands back.
- Encoder tools: strided convs / pooling; decoder tools: transposed conv / upsampling.
- Autoencoder = encoder-decoder trained to reconstruct its input (unsupervised, MSE loss).
- Pretrained encoders (VGG16/ResNet50) via transfer learning give strong features out of the box.
- Plain encoder-decoder gives blurry output, and skip connections (U-Net) fix that.
- Uses: denoising, anomaly detection (high reconstruction error), feature learning, generation.

## Self-test questions
1. What are the encoder, decoder, and latent space/bottleneck?
2. Why does a bottleneck force useful learning?
3. Transposed convolution vs bilinear upsampling + conv: what is the trade-off?
4. Why does a sigmoid sit on the decoder's output layer?
5. Why are plain autoencoder reconstructions blurry, and how does U-Net address it?
6. How can an autoencoder detect anomalies?
7. Why reduce the latent vectors with PCA before plotting?
8. What is the benefit of freezing a pretrained VGG/ResNet encoder?
